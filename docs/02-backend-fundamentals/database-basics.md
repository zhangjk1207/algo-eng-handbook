# 数据库入门：建表、SQL、事务与连接池

算法背景的人第一次写后端，通常直接面对的就是数据库：存任务状态、存元数据、存特征缓存。这篇只讲写业务服务绕不开的最小集合，索引和 Redis 在 [关系型数据库与 Redis 缓存](databases-and-redis.md)。

## 表怎么设计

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

### Schema 变更走迁移工具

不要手工连库执行 `ALTER TABLE`。用 Alembic 管理迁移脚本，脚本进 Git，和代码同一个 PR：

```bash
alembic init -t async migrations      # async 模板，配合 SQLAlchemy Async
alembic revision --autogenerate -m "add jobs.status"
alembic upgrade head
```

每个迁移脚本都要能在别人的库上按顺序重放，所以不要修改已经合入的迁移，只往上加新的。

## 常用 SQL 写法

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

## NULL 与聚合的两个坑

- `NULL` 表示“未知”，比较结果是“未知”而不是真：`WHERE status != 'FAILED'` 会漏掉 `status IS NULL` 的行。
- `NOT IN (子查询)` 里只要子查询返回一个 `NULL`，整个条件永远不成立；改用 `NOT EXISTS`，或者先把 `NULL` 过滤掉。
- `COUNT(col)` 不计 `NULL`，`COUNT(*)` 计所有行；求和后要显示 0 时用 `COALESCE(SUM(x), 0)`。
- 聚合后过滤分组用 `HAVING`，不是 `WHERE`。

## 分页

小数据量用 `LIMIT / OFFSET` 就够；`OFFSET` 很大时（比如第 10 万条）数据库要先扫过前面所有行再丢掉，会越来越慢。列表接口推荐游标分页：

```sql
SELECT id, status, created_at
FROM jobs
WHERE user_id = $1 AND id < $2       -- 上一页最后一条的 id
ORDER BY id DESC
LIMIT 20;
```

返回里带上 `next_cursor`（这一页最后一条的 `id`），下一页用它当 `$2`。按时间排序时，游标用 `(created_at, id)` 组合，避免同一秒多条记录漏读。

## 事务与隔离级别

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

## 连接池与 session 生命周期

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

### 别让 ORM 偷偷变成 N+1

```python
# 坏：先查 20 条任务，再为每条单独查一次用户 → 21 条 SQL
jobs = (await session.execute(select(Job).limit(20))).scalars().all()
for j in jobs:
    print(j.user.name)

# 好：一次 JOIN 把关联数据带回来
jobs = (await session.execute(select(Job).options(selectinload(Job.user)).limit(20))).scalars().all()
```

在测试环境开 `echo=True` 或 SQL 日志，看一眼列表接口是不是把一条 SQL 变成了几十条。

---

## 自查

- 表结构里有没有主键、唯一索引（幂等）、`created_at` 和 `updated_at`？时间列是带时区类型吗？
- 列表接口用的是游标分页还是 `OFFSET`，排序键有没有唯一性兜底？
- 事务里有没有调外部 HTTP、模型推理或 `sleep`？会并发写同一行的地方有没有加锁或版本号？
- 数据库连接池的 `pool_size`、`pool_timeout` 定了吗？有没有在日志里看到过连接池等待超时？
- 有没有给“带关联数据”的 ORM 查询加上预加载，避免 N+1？
- schema 的每次修改是否都走 Alembic 迁移脚本，并且迁移脚本进了同一个 PR？
