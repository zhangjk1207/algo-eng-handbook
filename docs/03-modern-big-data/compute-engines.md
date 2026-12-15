# 按数据量选引擎：DuckDB / Polars vs Spark vs Ray Data

## 三个常见问题

1. **只用 Pandas 硬扛一切**：读 15GB 数据吃掉 64GB 内存把宿主机拖垮，一个 `df.apply(lambda ...)` 把单核跑满，等两个小时才出结果。
2. **盲目上 Spark**：只有 20GB 的数据集也起一个十几台机器的 Spark 集群，资源调度和 JVM 启动花掉 3 分钟，实际算完只用了 10 秒。
3. **Spark 不看执行计划和 Shuffle，遇到数据倾斜只能干等**：某个 `groupBy` / `join` 卡在 `99% (199/200 tasks)` 一整晚不结束，不知道是空值或热门 Key 造成的倾斜。

---

## 按数据量选引擎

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

### 主流引擎定位

| 引擎 | 运行形态 | 擅长场景 | 核心优势 |
|---|---|---|---|
| DuckDB | 嵌入式单机进程（C++ 向量化引擎） | 直接对 Parquet / S3 / CSV 跑复杂 SQL 聚合、Window 函数、ASOF Join | 零运维、可处理超出内存的数据（Out-of-Core） |
| Polars | 单机多线程库（Rust + Arrow） | 替代 Pandas 写链式 DataFrame 特征流水线 | 多核自动并行、惰性求值（Lazy Evaluation）优化查询计划 |
| Apache Spark | 分布式集群（JVM + PySpark） | TB–PB 级海量表关联、企业数仓主链路、超大规模特征生成 | 容错强、资源隔离完善、连接各类湖仓与数仓生态 |
| Ray Data | Python 原生分布式流式执行 | 大模型语料清洗、批量视频抽帧、多卡并发离线推理 | 原生支持 GPU 调度与流水线背压（边读边预处理边推理，不爆内存） |
| ClickHouse / Doris / StarRocks | 分布式 MPP OLAP 数据库 | 秒级交互式多维报表分析、线上实时特征/看板查询 | 亚秒级响应数十亿行聚合查询（区别于做重度多表 Join ETL 的 Spark） |

---

## 三个引擎的用法

### Polars 的惰性执行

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

### Spark 的 Shuffle 与数据倾斜

- 窄依赖（Narrow Transformation），如 `filter`、`map`：数据在本机分区直接算完，很快。
- Shuffle（宽依赖），如 `groupBy`、`join`、`repartition`：所有机器通过网络把相同 Key 的数据重新分发到同一节点，90% 的 Spark 慢任务和 OOM 都发生在 Shuffle 阶段。
- 遇到 `99% 卡住` 的排查办法：
  1. 先查 Join/GroupBy 的 Key 里是不是有大量 `NULL`、空字符串 `""` 或默认占位值 `-1`（亿条空值全涌进同一台机器），Join 前先过滤空值；
  2. Spark 3+ 确认开启了自适应查询执行：`spark.sql.adaptive.enabled=true` 和 `spark.sql.adaptive.skewJoin.enabled=true`，引擎会自动打散倾斜的大分区；
  3. 大表 Join 几十 MB 的小维表时，确认触发了 `BroadcastHashJoin`（广播小表，避免大表网络洗牌）。

### Ray Data 做批量 GPU 推理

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

---

## 自查

- 面对 1GB–100GB 的单机可解问题，是否已经用 DuckDB / Polars 替代了容易 OOM 的 Pandas？
- 数据处理脚本里是否去掉了逐行循环 `df.apply(lambda ...)`，改用向量化表达式或内置 SQL 函数？
- 跑 Spark `join` / `groupBy` 前，是否检查并过滤了由 `NULL` 或默认值引起的倾斜热点 Key？
- 多卡批量离线推理时，是否用了带背压和批处理的流式执行器（如 Ray Data），避免全量加载数据吃满内存？
