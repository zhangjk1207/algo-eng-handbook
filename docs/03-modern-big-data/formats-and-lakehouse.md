# 存储格式（Parquet / Arrow）与湖仓一体（Iceberg / Paimon）

## 算法同学常见踩坑

1. **拿几十 GB 的 CSV / JSONL 直接跑训练分析**：不仅体积膨胀 5–10 倍、数据类型全丢（字符串和数字混在一起），就算只取其中 2 列特征，也得把整行全部读进内存再丢掉，直接 OOM。
2. **数据湖里堆出几十万个几 KB 的小文件（Small File Problem）**：每跑一次任务吐出一堆碎文件，结果下游无论是 Spark 还是 PyTorch DataLoader 光打开文件元数据就耗时半小时。
3. **重跑历史数据直接覆盖目录，找不到“上周训出最佳模型时的那份数据”**：没有快照和 ACID 事务保护，训练一半数据时上游刚好重写分区，任务直接读到半截脏数据。

---

## 核心原理与心智模型

现代数据底座已经完成了从“传统 Hadoop HDFS”向 **“对象存储 + 列式格式 + 开放湖仓表格式（Lakehouse）”** 的演进：

```mermaid
flowchart TB
    Eng["计算引擎层<br/>(Spark / DuckDB / Polars / Flink / Ray)"] --> Table["开放表格式元数据层<br/>(Apache Iceberg / Delta Lake / Paimon)"]
    Table --> Format["列式文件与内存交换格式<br/>(磁盘 Parquet/ORC · 内存 Apache Arrow)"]
    Format --> Storage["低成本高持久底层存储<br/>(S3 / OSS / MinIO)"]
```

### 为什么 Parquet 比 CSV 快一个数量级？

- **列式存储（Columnar）**：同一列的数据连续存放在一起，同类型值压缩率极高（ZSTD/Snappy 压缩后通常只有 CSV 的 1/5 ~ 1/10）；查询只读 `user_id` 和 `label` 2 列时，其余 200 列根本不会触发磁盘 IO（**列裁剪 Column Pruning**）。
- **统计元数据与谓词下推（Predicate Pushdown）**：Parquet 每个 Row Group 头部都记录了每列的 `min / max / null_count`。执行 `WHERE dt = '2026-12-01' AND score > 0.9` 时，如果不满足区间范围，整个数据块直接跳过不解压！
- **Apache Arrow（零拷贝内存标准）**：磁盘上用 Parquet，内存里各引擎（DuckDB、Polars、PyArrow、Spark、Ray）之间用 Arrow 列式内存布局直接传指针，免去反复序列化/反序列化开销。

### 为什么需要湖仓表格式（Iceberg / Delta Lake / Paimon）？

纯对象存储（S3/OSS）上的 Parquet 文件夹有个死穴：**不支持事务、改一行要整目录重覆盖、并发读写会互相污染**。开放表格式在文件之上加了一层轻量快照元数据（Manifest），赋予对象存储三大关键能力：
1. **ACID 事务**：写失败自动回滚，读端永远只看到完整提交后的版本，绝不读到半截文件。
2. **Time Travel（时间旅行）**：支持直接按 `snapshot_id` 或时间戳回查历史版本——**“用上个月模型上线那天的训练数据快照复现实验”**从此只需一行参数。
3. **Schema 演进与流批一体更新**：安全加列改名；配合 **Apache Paimon / Iceberg** 还能高效做 Upsert 主键更新与流式写入，彻底打通实时与离线。

---

## 生产最佳实践与示例

### 1. Python 中把散乱 CSV 秒级转存分区 Parquet（PyArrow / DuckDB）

```python
import duckdb

# 零内存爆表：直接流式扫描一堆 CSV，按日期分区写出 ZSTD 压缩的 Parquet 文件
duckdb.sql("""
COPY (
    SELECT
        user_id,
        item_id,
        CAST(label AS INT8) AS label,
        STRFTIME(event_time, '%Y-%m-%d') AS dt
    FROM read_csv_auto('raw_logs/*.csv.gz')
    WHERE user_id IS NOT NULL
)
TO 'lake/training_samples'
(FORMAT PARQUET, PARTITION_BY (dt), COMPRESSION 'ZSTD', ROW_GROUP_SIZE 100000);
""")
```

### 2. 控制文件粒度的黄金区间

- **单个 Parquet 文件建议控制在 `128MB ~ 512MB`**（太小产生海量小文件元数据开销，太大不利于多 Worker 并发分片读取）。
- 使用 Iceberg / Paimon 时，定期开启后台 **Compaction（小文件合并）** 与 **Expire Snapshots（清理过期历史快照）**，避免存储费用失控。

### 3. 基于时间旅行实现可复现训练

```python
# 使用 PyIceberg 读取特定历史快照，确保任意时刻都能精确复现历史训练集
from pyiceberg.catalog import load_catalog

catalog = load_catalog("prod")
table = catalog.load_table("ml.user_click_samples")
df = table.scan(snapshot_id=3051729675574597004).to_arrow()
```

---

## 避坑 Checklist

- [ ] 团队是否已全面用 Parquet 替代 CSV/JSONL 作为百 MB 以上训练样本与特征的标准落盘格式？
- [ ] 分区设计是否合理（优先按 `dt` 日期等低基数维度分区，严禁按 `user_id` 高基数建数百万个目录）？
- [ ] 是否监控并定期合并小文件，使单文件体积尽量落在 128MB–512MB 区间？
- [ ] 关键训练集是否保留版本快照或时间分区不可变策略，支持按版本回溯复现模型实验？
