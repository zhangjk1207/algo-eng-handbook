# 关系型数据库（MySQL / PG）与 Redis 缓存实战

## 三个高频事故

1. **把数据库当无底洞全表扫**：几百万行的业务表不加索引，或条件写成 `WHERE DATE(created_at) = '2026-12-01'`（对索引列做函数运算导致索引失效），线上数据库 CPU 被打满。
2. **用循环发 SQL（N+1 查询）且不复用连接池**：遍历 1000 个 `user_id`，在 `for` 循环里建 1000 次数据库连接查表，延迟能到秒级。
3. **Redis 乱用 `KEYS *` 和无过期时间的 Key**：生产上执行 `KEYS *` 阻塞主线程引起全站抖动；或者往 Redis 塞大量永久缓存，最后触发 OOM 驱逐线上关键状态。

---

## 两种存储各自的位置

- MySQL / PostgreSQL（真相源 System of Record）：强一致、支持事务（ACID），放用户信息、订单、任务状态、模型注册元数据、审计记录。
- Redis（内存中的缓存与状态协同）：内存单线程事件循环，亚毫秒级读写，放特征缓存、热点配置、分布式锁、限流计数、会话上下文。判断标准：Redis 丢了可以重建，数据库丢了会要命。

### B+ 树索引与最左前缀

关系型数据库索引底层主要是 B+ 树：数据按索引键有序存放在多叉平衡树里，查询不用扫全表。建联合索引 `INDEX idx_user_time (user_id, created_at)`，相当于先按 `user_id` 排序，相同再按 `created_at` 排序：

- `WHERE user_id = 10 AND created_at > '2026-01-01'` → 命中索引
- `WHERE user_id = 10` → 命中索引
- `WHERE created_at > '2026-01-01'` → 命中不了（跳过了最左列 `user_id`）

---

## 慢查询排查与 Redis 三个经典故障

### 慢 SQL 定位与索引失效

排查慢查询先加 `EXPLAIN`（PG 可用 `EXPLAIN ANALYZE`），重点看是否出现 `ALL` / `Seq Scan`（全表扫描）以及 `rows` 预估值：

```sql
-- 坏写法：对索引列使用函数/隐式类型转换，索引失效
SELECT id, status FROM inference_jobs WHERE DATE(created_at) = '2026-12-01';

-- 好写法：索引列保持“干净”，用范围查询命中索引
SELECT id, status
FROM inference_jobs
WHERE created_at >= '2026-12-01 00:00:00'
  AND created_at <  '2026-12-02 00:00:00';
```

日常三条约定：

1. 批量代替循环：用 `WHERE id IN (...)` 或批量 `INSERT`，不要在循环里查库。
2. 事务短小：不要在 `BEGIN ... COMMIT` 中间调大模型 API 或外部 HTTP 接口，长时间持锁会把其他请求全堵住。
3. 用连接池 + 参数化查询：防止 SQL 注入，也复用 TCP 连接（Python 常用 `SQLAlchemy` Async + `asyncpg`）。

### Redis 缓存与三类经典故障

标准 Cache-Aside（旁路缓存）读取流程：先查 Redis → 未命中查 DB → 回填 Redis（必须带 TTL）→ 返回。

| 缓存故障 | 现象与成因 | 工程防线 |
|---|---|---|
| 缓存穿透 | 大量请求查询根本不存在的 ID，每次都绕过缓存直击 DB | 对不存在的结果也缓存一个短 TTL 的空值（如 `30s`）；规模大的可以前置布隆过滤器（Bloom Filter） |
| 缓存击穿 | 某个高并发热点 Key 过期瞬间，大量请求同时冲向 DB 重建 | 用 Redis 分布式锁（Singleflight 互斥重建），只放一个请求回源 DB，其余等待或读旧值 |
| 缓存雪崩 | 大量 Key 同一秒同时过期，或 Redis 实例宕机，DB 被瞬间打满 | TTL 加随机抖动（如 `3600 + random(0, 300)` 秒）；关键业务配一层本地内存短缓存兜底 |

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

## 自查

- 核心查询语句是否用 `EXPLAIN` 验证过命中索引，没有无索引全表扫描、也没有对索引列套函数？
- 数据库事务里是否剔除了耗时的外部网络、模型调用？
- 写入 Redis 的业务 Key 是否都有命名空间前缀和带随机抖动的 TTL？
- 线上代码是否不用 `KEYS *`（改用增量游标 `SCAN`），也避免过大的 BigKey（建议单 Key < 100KB）？
