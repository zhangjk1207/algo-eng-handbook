# 按数据量选引擎：DuckDB / Polars vs Spark vs Ray Data

## 算法同学常见踩坑

1. **只用 Pandas 硬扛一切**：读 15GB 数据直接吃掉 64GB 内存把宿主机拖死，一个 `df.apply(lambda ...)` 跑满单核等两个小时。
2. **盲目上 Spark（杀鸡用牛刀）**：只有 20GB 的数据集也要起一个十几台机器的 Spark 集群，等资源调度和 JVM 启动花掉 3 分钟，实际算完只用了 10 秒。
3. **Spark 不会看执行计划和 Shuffle，遇到数据倾斜直接死等**：某个 `groupBy` / `join` 卡在 `99% (199/200 tasks)` 一整晚不结束，完全不知道是因为空值或热门 Key 倾斜。

---

## 核心原理与心智模型

2026 年做算法数据处理，**第一原则是按真实数据体积选对引擎——优先发挥单机极限（Scale-Up），超出单机上限再上分布式（Scale-Out）**：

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

### 主流计算引擎定位对比表

| 引擎 | 运行形态 | 擅长场景 | 核心优势 |
|---|---|---|---|
| **DuckDB** | 嵌入式单机进程（C++ 向量化引擎） | 直接对 Parquet / S3 / CSV 跑复杂 SQL 聚合、Window 函数、ASOF Join | **零运维、可处理远超内存的数据（Out-of-Core）**、速度极快 |
| **Polars** | 单机多线程库（Rust + Arrow） | 替代 Pandas 写链式 DataFrame 特征流水线 | 多核自动并行、惰性求值（Lazy Evaluation）优化查询计划 |
| **Apache Spark** | 分布式集群（JVM + PySpark） | TB–PB 级海量表关联、企业数仓主链路、超大规模特征生成 | 容错强、资源隔离完善、连接各类湖仓与数仓生态 |
| **Ray Data** | Python 原生分布式流式执行 | 大模型语料清洗、批量视频抽帧、**多卡并发离线推理** | 原生支持 GPU 调度与流水线背压（边读边预处理边推理，不爆内存） |
| **ClickHouse / Doris / StarRocks** | 分布式 MPP OLAP 数据库 | 秒级交互式多维报表分析、线上实时特征/看板查询 | 亚秒级响应数十亿行聚合查询（区别于做重度多表 Join ETL 的 Spark） |

---

## 生产最佳实践与示例

### 1. 用 Polars Lazy Mode 取代卡顿的 Pandas

`Polars` 的 `scan_parquet` + `.collect(engine="streaming")` 会在执行前自动做列裁剪与谓词下推，不一次性把整张表全读进内存：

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

### 2. Spark 必须看懂的两个概念：Shuffle 与数据倾斜（Data Skew）

- **Narrow Transformation（窄依赖）** 如 `filter`、`map`：数据在本机分区直接算完，极快。
- **Shuffle（宽依赖）** 如 `groupBy`、`join`、`repartition`：所有机器要把相同 Key 的数据通过网络重新洗牌发到同一节点，**90% 的 Spark 慢任务和 OOM 都发生在 Shuffle 阶段**。
- **遇到 `99% 卡死` 的排查三板斧**：
  1. 先查 Join/GroupBy 的 Key 里是不是有大量 **`NULL`、空字符串 `""` 或默认占位值 `-1`**（亿条空值全涌进同一台机器），**Join 前先过滤空值**！
  2. Spark 3+ 确保开启自适应查询执行：`spark.sql.adaptive.enabled=true` 和 `spark.sql.adaptive.skewJoin.enabled=true`，引擎会自动打散倾斜大分区。
  3. 用大表 Join 几十 MB 的小维表时，确认触发了 **`BroadcastHashJoin`**（广播小表避免大表网络洗牌）。

### 3. Ray Data：批量 GPU 推理的标准姿势

不要自己写多进程拼命拉 S3 图片再送 GPU，Ray Data 可以把 CPU 解码和 GPU 推理做成流水线并发：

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

## 避坑 Checklist

- [ ] 面对 1GB–100GB 的单机可解问题，是否已改用 DuckDB / Polars 替代慢且易 OOM 的 Pandas？
- [ ] 写数据处理脚本时是否彻底消灭了逐行循环 `df.apply(lambda ...)`，改用向量化表达式或内置 SQL 函数？
- [ ] 跑 Spark `join` / `groupBy` 前，是否检查并过滤了 `NULL` / 默认值引发的倾斜热点 Key？
- [ ] 在多卡批量离线推理场景下，是否使用了带背压和批处理的流式执行器（如 Ray Data），避免全量加载数据撑爆内存？
