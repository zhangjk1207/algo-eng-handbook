# 数据库、Redis 与存储选型

## 数据库入门：建表、SQL、事务与连接池

算法背景的人第一次写后端，通常直接面对的就是数据库：存任务状态、存元数据、存特征缓存。这篇只讲写业务服务绕不开的最小集合，索引和 Redis 在 关系型数据库与 Redis 缓存。

### 表怎么设计

```sql
CREATE TABLE jobs (
    id          BIGSERIAL PRIMARY KEY,
    user_id     VARCHAR(64)  NOT NULL,
    request_id  VARCHAR(64)  NOT NULL,      -- 调用方传的幂等键
    status      VARCHAR(16)  NOT NULL DEFAULT 'PENDING',
    payload     JSONB        NOT NULL,
    created_at  TIMESTAMPTZ  NOT NULL DEFAULT now(),
    updated_at  TIMESTAMPTZ  NOT NULL DEFAULT now()
);

CREATE INDEX idx_jobs_user_created ON jobs (user_id, created_at DESC);
CREATE UNIQUE INDEX uq_jobs_user_req ON jobs (user_id, request_id);
```

几条建表时的约定：

- 主键：自增整型（`BIGSERIAL` / `BIGINT AUTO_INCREMENT`）写入简单、索引小；要在外部分发或合并数据时再用 UUID。
- 时间列统一用带时区的 `TIMESTAMPTZ`（MySQL 用 `DATETIME(6)` 并约定存 UTC），不要用 `TIMESTAMP` 存本地时间，也别用字符串。
- 金额、分数这类要比较的数值不要用 `FLOAT`，用 `NUMERIC`/`DECIMAL` 或整数最小单位。
- 给“按某维度查、并按时间排”的查询建联合索引，列顺序按最左前缀来：`(user_id, created_at)`。
- 唯一索引不只是防重，也是幂等写入的落点（见下文 `ON CONFLICT`）。
- 状态这类枚举字段用 `VARCHAR` 加应用层校验，别用数据库 enum 类型，改起来麻烦。

#### Schema 变更走迁移工具

不要手工连库执行 `ALTER TABLE`。用 Alembic 管理迁移脚本，脚本进 Git，和代码同一个 PR：

```bash
alembic init -t async migrations      # async 模板，配合 SQLAlchemy Async
alembic revision --autogenerate -m "add jobs.status"
alembic upgrade head
```

每个迁移脚本都要能在别人的库上按顺序重放，所以不要修改已经合入的迁移，只往上加新的。

### 常用 SQL 写法

```sql
-- 每个用户最近一次成功的任务
SELECT DISTINCT ON (user_id) user_id, id, finished_at
FROM jobs
WHERE status = 'SUCCEEDED'
ORDER BY user_id, finished_at DESC;

-- 按用户统计（没有成功的用户也要保留）
SELECT u.id AS user_id, COUNT(j.id) AS done_cnt
FROM users AS u
LEFT JOIN jobs AS j ON j.user_id = u.id AND j.status = 'SUCCEEDED'
GROUP BY u.id;
```

### NULL 与聚合的两个坑

- `NULL` 表示“未知”，比较结果是“未知”而不是真：`WHERE status != 'FAILED'` 会漏掉 `status IS NULL` 的行。
- `NOT IN (子查询)` 里只要子查询返回一个 `NULL`，整个条件永远不成立；改用 `NOT EXISTS`，或者先把 `NULL` 过滤掉。
- `COUNT(col)` 不计 `NULL`，`COUNT(*)` 计所有行；求和后要显示 0 时用 `COALESCE(SUM(x), 0)`。
- 聚合后过滤分组用 `HAVING`，不是 `WHERE`。

### 分页

小数据量用 `LIMIT / OFFSET` 就够；`OFFSET` 很大时（比如第 10 万条）数据库要先扫过前面所有行再丢掉，会越来越慢。列表接口推荐游标分页：

```sql
SELECT id, status, created_at
FROM jobs
WHERE user_id = $1 AND id < $2       -- 上一页最后一条的 id
ORDER BY id DESC
LIMIT 20;
```

返回里带上 `next_cursor`（这一页最后一条的 `id`），下一页用它当 `$2`。按时间排序时，游标用 `(created_at, id)` 组合，避免同一秒多条记录漏读。

### 事务与隔离级别

事务把多条语句包成一步成功或一步失败。四个隔离级别解决不同的问题：

| 隔离级别 | 脏读 | 不可重复读 | 幻读 | 典型默认 |
|---|---|---|---|---|
| READ UNCOMMITTED | 可能 | 可能 | 可能 | 基本没人用 |
| READ COMMITTED | 无 | 可能 | 可能 | PostgreSQL 默认 |
| REPEATABLE READ | 无 | 无 | 标准允许，InnoDB 通过 MVCC 基本避免 | MySQL InnoDB 默认 |
| SERIALIZABLE | 无 | 无 | 无 | 要求强一致时用，冲突会报错重试 |

写事务时的习惯：

- 事务要短：拿到锁后做的活越少越好，不要在 `BEGIN ... COMMIT` 里调模型 API 或外部 HTTP。
- 固定加锁顺序：两个事务按不同顺序更新同两行会死锁（数据库会杀掉其中一个并报 `deadlock detected`），统一按主键或业务键排序后更新。
- 读改写用行锁：`SELECT ... FOR UPDATE`，或者用乐观锁版本号：

```sql
UPDATE jobs
SET status = 'RUNNING', version = version + 1, updated_at = now()
WHERE id = $1 AND status = 'PENDING' AND version = $2;
-- 影响行数为 0 说明别人已经改过，按冲突处理
```

- 幂等写入用唯一索引兜底：

```sql
-- PostgreSQL
INSERT INTO jobs (user_id, request_id, payload)
VALUES ($1, $2, $3)
ON CONFLICT (user_id, request_id) DO NOTHING
RETURNING id;

-- MySQL
INSERT INTO jobs (user_id, request_id, payload) VALUES (?, ?, ?)
ON DUPLICATE KEY UPDATE id = id;
```

`RETURNING id` 为空说明这次请求是重复的，直接返回已有记录即可。

### 连接池与 session 生命周期

数据库连接是稀缺资源。每个请求新建连接、或者用完不关，很快就会看到 `QueuePool limit of size 10 overflow 5 reached` 或 `TimeoutError`。

```python
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine

engine = create_async_engine(
    "postgresql+asyncpg://app:pwd@db:5432/ml",
    pool_size=10,
    max_overflow=5,
    pool_timeout=3,       # 等不到连接 3 秒就报错，而不是无限等
    pool_pre_ping=True,   # 取连接前先 ping，避免拿到已被服务端断开的连接
)
SessionLocal = async_sessionmaker(engine, expire_on_commit=False, class_=AsyncSession)


async def get_session():
    async with SessionLocal() as session:
        yield session
        # FastAPI 依赖退出时回到这里：session 关闭，连接归还连接池
```

配合 FastAPI 的用法：

```python
from fastapi import Depends


@app.post("/v1/jobs")
async def create_job(body: JobCreate, session: AsyncSession = Depends(get_session)):
    job = Job(user_id=body.user_id, request_id=body.request_id, payload=body.payload)
    session.add(job)
    try:
        await session.commit()
    except IntegrityError:              # 唯一索引冲突 = 重复请求
        await session.rollback()
        job = await get_job_by_request(session, body.user_id, body.request_id)
    return job
```

- `commit()` 之后对象默认会过期，再访问属性会触发新的查询；`expire_on_commit=False` 可以省掉这一步。
- 异常时要 `rollback()`，否则 session 停在一个坏掉的事务里，后续查询都会失败。
- 不要在一个请求里为查询方便反复新建 `AsyncSession`；一个请求一个 session，由依赖注入传下去。

#### 别让 ORM 偷偷变成 N+1

```python
# 坏：先查 20 条任务，再为每条单独查一次用户 → 21 条 SQL
jobs = (await session.execute(select(Job).limit(20))).scalars().all()
for j in jobs:
    print(j.user.name)

# 好：一次 JOIN 把关联数据带回来
jobs = (await session.execute(select(Job).options(selectinload(Job.user)).limit(20))).scalars().all()
```

在测试环境开 `echo=True` 或 SQL 日志，看一眼列表接口是不是把一条 SQL 变成了几十条。

## 关系型数据库（MySQL / PG）与 Redis 缓存实战

### 三个高频事故

1. **把数据库当无底洞全表扫**：几百万行的业务表不加索引，或条件写成 `WHERE DATE(created_at) = '2026-12-01'`（对索引列做函数运算导致索引失效），线上数据库 CPU 被打满。
2. **用循环发 SQL（N+1 查询）且不复用连接池**：遍历 1000 个 `user_id`，在 `for` 循环里建 1000 次数据库连接查表，延迟能到秒级。
3. **Redis 乱用 `KEYS *` 和无过期时间的 Key**：生产上执行 `KEYS *` 阻塞主线程引起全站抖动；或者往 Redis 塞大量永久缓存，最后触发 OOM 驱逐线上关键状态。

---

### 两种存储各自的位置

- MySQL / PostgreSQL（真相源 System of Record）：强一致、支持事务（ACID），放用户信息、订单、任务状态、模型注册元数据、审计记录。
- Redis（内存中的缓存与状态协同）：内存单线程事件循环，亚毫秒级读写，放特征缓存、热点配置、分布式锁、限流计数、会话上下文。判断标准：Redis 丢了可以重建，数据库丢了会要命。

#### B+ 树索引与最左前缀

关系型数据库索引底层主要是 B+ 树：数据按索引键有序存放在多叉平衡树里，查询不用扫全表。建联合索引 `INDEX idx_user_time (user_id, created_at)`，相当于先按 `user_id` 排序，相同再按 `created_at` 排序：

- `WHERE user_id = 10 AND created_at > '2026-01-01'` → 命中索引
- `WHERE user_id = 10` → 命中索引
- `WHERE created_at > '2026-01-01'` → 命中不了（跳过了最左列 `user_id`）

---

### 慢查询排查与 Redis 三个经典故障

#### 慢 SQL 定位与索引失效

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

#### Redis 缓存与三类经典故障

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

## 对象存储、全文检索与向量数据库选型边界

### 三个常见做法

1. **把大图片、音频、模型权重塞进数据库或本地磁盘**：把 Base64 图片存进 MySQL `TEXT` 字段，库被撑得很大；或者直接写到容器本地路径 `/tmp/uploads`，容器一重启或一扩容文件全丢。
2. **把向量库当万能库用**：所有查询都用纯 Cosine 向量相似度检索，搜精准订单号、人名、专有名词时搜不准（语义漂移），还缺权限过滤。
3. **轻率引入重型分布式组件**：总共只有 20 万条文档向量，一上来就自建一套多节点分布式向量库集群，运维成本远大于收益。

---

### 四种存储，各干擅长的事

现代算法系统（尤其是推荐与 RAG/Agent）基本都会同时用到几种存储，原则是让每种存储干它最擅长的事：

```mermaid
flowchart LR
    File["非结构化大文件<br/>(图片/视频/Parquet/权重)"] --> OSS["对象存储 S3 / OSS / MinIO<br/>(低成本无限扩展 + 存URL)"]
    Meta["结构化业务状态与权限<br/>(用户/文档元数据/任务状态)"] --> DB["关系型数据库 PG / MySQL"]
    Text["精确词匹配 / 日志聚合<br/>(BM25 / 正则 / 聚合统计)"] --> ES["全文检索引擎 ES / OpenSearch"]
    Vec["高维语义相似度 Top-K<br/>(Embedding ANN 检索)"] --> VDB["向量库 pgvector / Qdrant / Milvus"]
```

#### 五类存储的选型边界

| 存储类型 | 代表组件 | 擅长什么 | 不擅长什么 / 禁忌 |
|---|---|---|---|
| 对象存储 | AWS S3 / 阿里云 OSS / MinIO | 存海量静态文件、样本集、Parquet、模型 Checkpoint；便宜、持久性高 | 不支持随机字节原地修改、不适合高并发小事务读写 |
| 关系型数据库 | PostgreSQL / MySQL | 强一致事务、多表 Join、复杂权限/条件精确过滤 | 存几十 MB 的大二进制文件、做超大规模全文模糊搜索 |
| 内存缓存 | Redis | 热点特征、高频状态、毫秒级 KV 与分布式锁 | 当持久化主库用、存超大二进制对象 |
| 全文检索 | Elasticsearch / OpenSearch | 分词倒排索引、BM25 关键词精准匹配、多维度日志聚合分析 | 频繁高频更新单字段（Update 代价高）、复杂多表事务 Join |
| 向量数据库 | `pgvector` / Qdrant / Milvus | 高维向量近似最近邻（HNSW / IVF）检索 + 标量属性前置过滤 | 替代业务主库、不加筛选做精确关键字检索 |

---

### 大文件、向量库与混合检索

#### 大文件：对象存储存文件，数据库存 URI

不要让模型网关中转几百 MB 的上传文件。常见方案是前端/调用方通过预签名 URL（Pre-signed URL）直传对象存储，后端与算法服务之间只传 `s3://bucket/key` 引用：

1. 后端生成短期有效的 `PUT` 预签名 URL；
2. 客户端直传文件到 S3/OSS；
3. 算法服务异步从 S3 流式拉取文件处理，结果写回 S3 并更新 DB 状态。

#### 向量库选型阶梯

- 少于 100 万条向量 + 强业务过滤：直接用 PostgreSQL + `pgvector`（HNSW 索引）。好处是不用多维护一个组件，向量检索还能和权限表、业务字段放在同一个 SQL 事务里查，不存在双写不一致。
- 百万到千万级向量 + 高 QPS 低延迟过滤：用轻量独立向量库（如 Qdrant），Payload 过滤性能好，部署也简单。
- 数亿级以上多租户向量：考虑 Milvus 分布式架构或托管向量云服务。

#### 混合检索：BM25 + 向量 + RRF

纯向量检索遇到型号（`RTX-4090`）、专有名词或人名时经常搜不准。生产检索基本都会用双路召回 + RRF（Reciprocal Rank Fusion）融合：

```python
def rrf_fuse(
    bm25_ids: list[str],
    dense_ids: list[str],
    k: int = 60,
    top_n: int = 10,
) -> list[tuple[str, float]]:
    """倒数排序融合：无需调参即可把关键词召回与语义召回排名合并。"""
    scores: dict[str, float] = {}
    for rank, doc_id in enumerate(bm25_ids):
        scores[doc_id] = scores.get(doc_id, 0.0) + 1.0 / (k + rank + 1)
    for rank, doc_id in enumerate(dense_ids):
        scores[doc_id] = scores.get(doc_id, 0.0) + 1.0 / (k + rank + 1)

    return sorted(scores.items(), key=lambda x: x[1], reverse=True)[:top_n]
```

融合出 Top-50 之后，再送进轻量 Cross-Encoder Reranker 精排 Top-5/Top-10，效果通常比单纯加大向量维度更明显。

---

## 自查

- 表结构里有没有主键、唯一索引（幂等）、`created_at` 和 `updated_at`？时间列是带时区类型吗？
- 列表接口用的是游标分页还是 `OFFSET`，排序键有没有唯一性兜底？
- 事务里有没有调外部 HTTP、模型推理或 `sleep`？会并发写同一行的地方有没有加锁或版本号？
- 数据库连接池的 `pool_size`、`pool_timeout` 定了吗？有没有在日志里看到过连接池等待超时？
- 有没有给“带关联数据”的 ORM 查询加上预加载，避免 N+1？
- schema 的每次修改是否都走 Alembic 迁移脚本，并且迁移脚本进了同一个 PR？
- 核心查询语句是否用 `EXPLAIN` 验证过命中索引，没有无索引全表扫描、也没有对索引列套函数？
- 数据库事务里是否剔除了耗时的外部网络、模型调用？
- 写入 Redis 的业务 Key 是否都有命名空间前缀和带随机抖动的 TTL？
- 线上代码是否不用 `KEYS *`（改用增量游标 `SCAN`），也避免过大的 BigKey（建议单 Key < 100KB）？
- 图片、音视频、数据集和模型权重是否都在对象存储（S3/OSS/MinIO）里，数据库只存 URI 和元数据？
- 引入独立向量库之前，是否评估过现有 PostgreSQL + `pgvector` 能不能覆盖当前数据规模？
- 语义搜索/RAG 场景是否结合了关键词/BM25 混合检索和基于租户/权限的 Metadata 过滤（防越权召回）？
- 多套存储双写时（例如同时写 DB 和向量库）是否有失败重试或异步补偿机制，防止数据分裂？
