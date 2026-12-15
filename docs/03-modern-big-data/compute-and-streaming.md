# 计算引擎与实时流处理

## 按数据量选引擎：DuckDB / Polars vs Spark vs Ray Data

### 三个常见问题

1. **只用 Pandas 硬扛一切**：读 15GB 数据吃掉 64GB 内存把宿主机拖垮，一个 `df.apply(lambda ...)` 把单核跑满，等两个小时才出结果。
2. **盲目上 Spark**：只有 20GB 的数据集也起一个十几台机器的 Spark 集群，资源调度和 JVM 启动花掉 3 分钟，实际算完只用了 10 秒。
3. **Spark 不看执行计划和 Shuffle，遇到数据倾斜只能干等**：某个 `groupBy` / `join` 卡在 `99% (199/200 tasks)` 一整晚不结束，不知道是空值或热门 Key 造成的倾斜。

---

### 按数据量选引擎

算法数据处理的第一原则是按真实数据体积选引擎：优先用足单机（Scale-Up），超出单机上限再上分布式（Scale-Out）：

```mermaid
flowchart TD
    Data["需要处理的数据体量"] --> S1{"< 1 GB<br/>交互探索"}
    Data --> S2{"1 GB ~ 200 GB<br/>(单机可放磁盘/高核CPU)"}
    Data --> S3{"TB ~ PB 级<br/>海量结构化ETL/Join"}
    Data --> S4{"TB 级多模态/GPU推理/大模型数据<br/>(图文视频/Embedding批算)"}
    S1 --> E1["Pandas / Polars"]
    S2 --> E2["DuckDB (SQL分析首选)<br/>Polars (DataFrame流式首选)"]
    S3 --> E3["Apache Spark<br/>(分布式SQL/ETL工业标准)"]
    S4 --> E4["Ray Data<br/>(CPU预处理与GPU推理流水线重叠)"]
```

#### 主流引擎定位

| 引擎 | 运行形态 | 擅长场景 | 核心优势 |
|---|---|---|---|
| DuckDB | 嵌入式单机进程（C++ 向量化引擎） | 直接对 Parquet / S3 / CSV 跑复杂 SQL 聚合、Window 函数、ASOF Join | 零运维、可处理超出内存的数据（Out-of-Core） |
| Polars | 单机多线程库（Rust + Arrow） | 替代 Pandas 写链式 DataFrame 特征流水线 | 多核自动并行、惰性求值（Lazy Evaluation）优化查询计划 |
| Apache Spark | 分布式集群（JVM + PySpark） | TB–PB 级海量表关联、企业数仓主链路、超大规模特征生成 | 容错强、资源隔离完善、连接各类湖仓与数仓生态 |
| Ray Data | Python 原生分布式流式执行 | 大模型语料清洗、批量视频抽帧、多卡并发离线推理 | 原生支持 GPU 调度与流水线背压（边读边预处理边推理，不爆内存） |
| ClickHouse / Doris / StarRocks | 分布式 MPP OLAP 数据库 | 秒级交互式多维报表分析、线上实时特征/看板查询 | 亚秒级响应数十亿行聚合查询（区别于做重度多表 Join ETL 的 Spark） |

---

### 三个引擎的用法

#### Polars 的惰性执行

`Polars` 的 `scan_parquet` + `.collect(engine="streaming")` 会在执行前自动做列裁剪与谓词下推，不会一次性把整张表读进内存：

```python
import polars as pl

# 惰性构建查询计划：只读需要的 3 列，过滤后再聚合，多核流式跑完几十 GB Parquet
q = (
    pl.scan_parquet("lake/events/*.parquet")
    .filter(pl.col("dt") >= "2026-11-01")
    .group_by("user_id")
    .agg(
        pl.len().alias("pv_cnt"),
        pl.col("is_click").sum().alias("click_cnt"),
    )
    .with_columns((pl.col("click_cnt") / pl.col("pv_cnt")).alias("ctr"))
)

result_df = q.collect(streaming=True)
result_df.write_parquet("output/user_ctr.parquet")
```

#### Spark 的 Shuffle 与数据倾斜

- 窄依赖（Narrow Transformation），如 `filter`、`map`：数据在本机分区直接算完，很快。
- Shuffle（宽依赖），如 `groupBy`、`join`、`repartition`：所有机器通过网络把相同 Key 的数据重新分发到同一节点，90% 的 Spark 慢任务和 OOM 都发生在 Shuffle 阶段。
- 遇到 `99% 卡住` 的排查办法：
  1. 先查 Join/GroupBy 的 Key 里是不是有大量 `NULL`、空字符串 `""` 或默认占位值 `-1`（亿条空值全涌进同一台机器），Join 前先过滤空值；
  2. Spark 3+ 确认开启了自适应查询执行：`spark.sql.adaptive.enabled=true` 和 `spark.sql.adaptive.skewJoin.enabled=true`，引擎会自动打散倾斜的大分区；
  3. 大表 Join 几十 MB 的小维表时，确认触发了 `BroadcastHashJoin`（广播小表，避免大表网络洗牌）。

#### Ray Data 做批量 GPU 推理

不要自己写多进程去拉 S3 图片再送 GPU，Ray Data 可以把 CPU 解码和 GPU 推理做成流水线并发：

```python
import ray

ds = ray.data.read_parquet("s3://my-bucket/docs/")
# CPU 预处理与 GPU 推理自动流水线调度，支持批大小与并发数精准控制
preds = ds.map_batches(
    BatchEmbedder,           # 带 __init__ 加载模型的 Callable 类
    batch_size=64,
    num_gpus=1,
    concurrency=4,           # 同时起 4 个 GPU Actor 消费分片
)
preds.write_parquet("s3://my-bucket/doc_embeddings/")
```

## 实时流计算核心概念：Flink、Watermark 与状态管理

### 三个常见问题

1. **分不清“离线批处理思维”和“流计算思维”**：拿处理静态全量表的习惯写实时任务，以为数据都按顺序到达，遇到移动网络延迟几分钟才上报的埋点，窗口计数就全错了。
2. **把无限状态塞进内存不设过期（State TTL）**：流任务里按 `user_id` 累加历史点击，跑一个月状态膨胀到几百 GB，把任务撑垮。
3. **凡事都要上实时流**：业务每天只推一次离线推荐榜单，或者能容忍 5–15 分钟延迟的统计，却硬要自己维护一套 Kafka + Flink + Redis 实时链路，开发和排障的复杂度成倍增加。

---

### 照片与水流：批处理和流计算

批处理是对已经拍好的照片做分析，流计算是对着永不停止的水流边流边算。Apache Flink 是目前实时流计算和实时特征工程里事实上的工业标准。

```mermaid
flowchart LR
    Src["事件源 Kafka<br/>(乱序到达的用户行为)"] --> WM["Watermark 水位线<br/>(衡量事件时间进度)"]
    WM --> Win["时间窗口计算<br/>(滚动/滑动/会话窗口)"]
    Win --> State["RocksDB 托管状态 +<br/>异步 Checkpoint 快照"]
    State --> Sink["下游实时写入<br/>(Redis / Paimon / ClickHouse)"]
```

#### 四个核心概念

1. Event Time vs Processing Time：
   - Event Time（事件时间）：用户真正点击那一刻的时间（业务真实时间）。
   - Processing Time（处理时间）：Flink 节点收到这条消息时服务器上的时间。网络断网重连时，两条消息完全可能乱序迟到，所以算法实时特征要基于 Event Time 计算。
2. Watermark（水位线）：数据会乱序迟到，引擎怎么知道“10:00–10:05 这个窗口的数据基本收齐了，可以触发计算输出”？Watermark 就是随数据流推进的逻辑时钟，比如 `Watermark = 当前见到的最大事件时间 - 5秒`（允许的最大乱序容忍度）。
3. Window（窗口）：把无限流切成有限块来聚合：
   - 滚动窗口（Tumbling）：固定长度不重叠（如每 1 分钟统计一次）。
   - 滑动窗口（Sliding）：固定步长往前滑（如“每 1 分钟算一次过去 15 分钟的点击数”，实时特征最常用）。
   - 会话窗口（Session）：用户连续操作间隔不超过 N 分钟算同一次会话。
4. State & Checkpoint（状态与检查点）：流任务要记住过去几分钟的累计值，这些中间记忆就是 State（通常存在 RocksDB）。Flink 定期把所有算子状态做一致性快照存到 S3/HDFS，叫 Checkpoint；机器挂掉重启时，从最近的 Checkpoint 恢复状态，回退 Kafka 位移重算，保证一致性。

---

### 选型、Flink SQL 与避坑

#### 什么时候需要 Flink，什么时候微批就够

| 实时性要求 | 推荐方案 | 典型算法场景 |
|---|---|---|
| 秒级（< 5 秒） | Kafka + Flink → Redis / 在线特征库 | 实时风控反欺诈、用户刚点完上一条立即影响下一跳推荐重排、实时会话序列特征 |
| 分钟级（1–15 分钟） | 准实时微批（Spark Streaming / Paimon / ClickHouse 定时增量 SQL） | 实时热门榜单、模型线上效果近实时看板、运营监控告警 |
| 小时级 / 天级（T+1） | 普通定时批处理（DuckDB / Spark / Airflow） | 绝大多数模型训练样本构造、离线全量评分 |

#### 用 Flink SQL 写滑动窗口实时特征

现在大多数流计算特征可以直接用 Flink SQL 声明，同时要给状态配置 TTL（生存时间），防止内存膨胀：

```sql
-- 1) 声明带 Event Time 和 5 秒乱序容忍（Watermark）的 Kafka 源表
CREATE TABLE user_clicks (
    user_id STRING,
    item_id STRING,
    event_ts TIMESTAMP(3),
    WATERMARK FOR event_ts AS event_ts - INTERVAL '5' SECOND
) WITH (
    'connector' = 'kafka',
    'topic' = 'user_click_events',
    'properties.bootstrap.servers' = 'kafka:9092',
    'format' = 'json'
);

-- 2) 使用 HOP 滑动窗口：每 1 分钟输出一次各用户过去 10 分钟的点击次数
SELECT
    user_id,
    HOP_END(event_ts, INTERVAL '1' MINUTE, INTERVAL '10' MINUTE) AS window_end,
    COUNT(*) AS click_10m_cnt
FROM user_clicks
GROUP BY
    user_id,
    HOP(event_ts, INTERVAL '1' MINUTE, INTERVAL '10' MINUTE);
```

#### 流任务的生产注意事项

1. 一定配置 `table.exec.state.ttl`：只要做了无窗口的 `GROUP BY` 或双流 `JOIN`，不设状态过期时间，作业跑几周后会因状态无限膨胀而崩溃。
2. 明确晚到数据策略：超过 Watermark 迟到的少量数据，是直接丢弃，还是走旁路输出（Side Output）补录？提前和业务/风控对齐。
3. 把复杂统计聚合留在 Flink，把模型推理放在异步服务或批推理里：不要在流算子里同步调重型 HTTP 模型接口，否则下游接口抖动 1 秒，整条流就会出现反压和积压。

---

## 自查

- 面对 1GB–100GB 的单机可解问题，是否已经用 DuckDB / Polars 替代了容易 OOM 的 Pandas？
- 数据处理脚本里是否去掉了逐行循环 `df.apply(lambda ...)`，改用向量化表达式或内置 SQL 函数？
- 跑 Spark `join` / `groupBy` 前，是否检查并过滤了由 `NULL` 或默认值引起的倾斜热点 Key？
- 多卡批量离线推理时，是否用了带背压和批处理的流式执行器（如 Ray Data），避免全量加载数据吃满内存？
- 引入实时流之前，是否确认过业务能容忍的延迟（分钟级微批往往比秒级流维护成本低得多）？
- 实时特征逻辑是否采用 Event Time + Watermark 而不是服务器处理时间，避免重跑历史数据时算出不一样的时间戳？
- 有状态聚合或双流 Join 是否设置了合理的 State TTL，防止磁盘/内存被写满？
- 任务是否开启了定期 Checkpoint 并持久化到可靠的分布式存储（S3/HDFS），验证过重启恢复链路？
