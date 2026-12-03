# 关系型数据库（MySQL / PG）与 Redis 缓存实战

## 算法同学常见踩坑

1. **把数据库当无底洞全表扫**：几百万行的业务表不加索引或条件写成 `WHERE DATE(created_at) = '2026-12-01'`（对索引列做函数运算导致索引失效），直接把线上数据库 CPU 打满 100%。
2. **用循环发 SQL（N+1 查询）且不复用连接池**：遍历 1000 个 `user_id` 在 `for` 循环里建 1000 次数据库连接查表，延迟直接飙升到数秒。
3. **Redis 乱用 `KEYS *` 和无过期时间的 Key**：在生产执行 `KEYS *` 阻塞主线程导致全站抖动，或者往 Redis 塞海量永久缓存最终触发 OOM 驱逐线上关键状态。

---

## 核心原理与心智模型

- **MySQL / PostgreSQL（真相源 System of Record）**：强一致性、支持事务（ACID），适合存储用户信息、订单、任务状态、模型注册元数据、审计记录。
- **Redis（内存高速缓存与状态协同）**：亚毫秒级读写（内存单线程事件循环），适合特征缓存、热点配置、分布式锁、限流计数、会话上下文。**原则：Redis 丢了可以重建，数据库丢了会要命。**

### 必须理解的 B+ 树索引与最左前缀

关系型数据库索引底层主要是 **B+ 树**：数据按索引键有序存放在多叉平衡树中，查询无需扫描全表。创建联合索引 `INDEX idx_user_time (user_id, created_at)` 时，相当于先按 `user_id` 排序，相同再按 `created_at` 排序：
- `WHERE user_id = 10 AND created_at > '2026-01-01'` → **命中索引**
- `WHERE user_id = 10` → **命中索引**
- `WHERE created_at > '2026-01-01'` → **无法命中**（跳过了最左列 `user_id`）

---

## 生产最佳实践与示例

### 1. 慢 SQL 定位与常见索引失效避坑

排查任何慢查询，先在语句前加 `EXPLAIN`（PG 可用 `EXPLAIN ANALYZE`），重点看是否出现 `ALL` / `Seq Scan`（全表扫描）以及 `rows` 预估扫描行数：

```sql
-- ❌ 坏写法：对索引列使用函数/隐式类型转换，索引失效
SELECT id, status FROM inference_jobs WHERE DATE(created_at) = '2026-12-01';

-- ✅ 好写法：保持索引列“干净”，用范围查询命中索引
SELECT id, status
FROM inference_jobs
WHERE created_at >= '2026-12-01 00:00:00'
  AND created_at <  '2026-12-02 00:00:00';
```

**日常三条铁律**：
1. **批量代替循环**：用 `WHERE id IN (...)` 或批量 `INSERT`，消灭循环内查库。
2. **事务短小精悍**：绝不要在数据库事务 `BEGIN ... COMMIT` 中间去调大模型 API 或外部 HTTP 接口（长时间持锁会把别人全堵死）。
3. **必须用连接池 + 参数化查询**：防止 SQL 注入并复用 TCP 连接（Python 常用 `SQLAlchemy` Async + `asyncpg`）。

### 2. Redis 缓存高频模式与三大经典故障防护

标准 **Cache-Aside（旁路缓存）** 读取流程：先查 Redis → 未命中查 DB → 回填 Redis（必须带 TTL 过期时间）→ 返回。

| 缓存故障 | 现象与成因 | 工程防线 |
|---|---|---|
| **缓存穿透** | 恶意或异常请求大量查询**根本不存在的 ID**，每次都绕过缓存直击 DB | 对不存在的结果也缓存一个短 TTL 的空值（如 `30s`）；超大规模可用布隆过滤器（Bloom Filter）前置拦截 |
| **缓存击穿** | 某个**超高并发热点 Key** 过期瞬间，成千上万请求同时冲向 DB 重建 | 使用 Redis 分布式锁（Singleflight 互斥重建），只放一个请求回源 DB，其余等待或读旧值 |
| **缓存雪崩** | 大量 Key **同一秒同时过期**，或 Redis 实例宕机，DB 瞬间被压垮 | TTL 加上随机抖动（如 `3600 + random(0, 300)` 秒）；关键业务配本地内存短缓存兜底 |

```python
import json
import random
import redis.asyncio as aioredis


async def get_user_features(r: aioredis.Redis, db, user_id: str) -> dict | None:
    cache_key = f"feat:user:{user_id}"
    cached = await r.get(cache_key)
    if cached is not None:
        return None if cached == "__NULL__" else json.loads(cached)

    row = await db.fetch_user_features(user_id)
    if row is None:
        # 防穿透：短 TTL 缓存空占位符
        await r.set(cache_key, "__NULL__", ex=30)
        return None

    # 防雪崩：基础 TTL + 随机抖动
    ttl = 3600 + random.randint(0, 300)
    await r.set(cache_key, json.dumps(row), ex=ttl)
    return row
```

---

## 避坑 Checklist

- [ ] 核心查询语句是否用 `EXPLAIN` 验证过命中索引，未出现无索引条件全表扫描或对索引列套函数？
- [ ] 数据库事务中是否已剔除一切耗时外部网络/模型调用？
- [ ] 写入 Redis 的业务 Key 是否都有明确的命名空间前缀和随机抖动 TTL？
- [ ] 线上代码是否严禁使用 `KEYS *`（改用增量游标 `SCAN`）及单 Value 过大的 BigKey（建议单 Key < 100KB）？
