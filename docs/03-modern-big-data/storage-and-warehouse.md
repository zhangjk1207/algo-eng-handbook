# 存储格式、湖仓与数仓建模

## 存储格式（Parquet / Arrow）与湖仓一体（Iceberg / Paimon）

### 三个常见问题

1. **拿几十 GB 的 CSV / JSONL 直接跑训练分析**：体积膨胀 5–10 倍，数据类型全丢（字符串和数字混在一起）；就算只取其中 2 列特征，也得把整行读进内存再丢掉，容易 OOM。
2. **数据湖里堆出几十万个几 KB 的小文件（Small File Problem）**：每跑一次任务吐出一堆碎文件，下游不管 Spark 还是 PyTorch DataLoader，光是打开文件元数据就要半小时。
3. **重跑历史数据直接覆盖目录，找不到“上周训出最佳模型时的那份数据”**：没有快照和 ACID 事务保护，训练到一半时上游刚好重写分区，任务就读到半截脏数据。

---

### 对象存储 + 列式格式 + 开放表格式

现代数据底座已经从传统的 Hadoop HDFS 演进到“对象存储 + 列式格式 + 开放湖仓表格式（Lakehouse）”：

```mermaid
flowchart TB
    Eng["计算引擎层<br/>(Spark / DuckDB / Polars / Flink / Ray)"] --> Table["开放表格式元数据层<br/>(Apache Iceberg / Delta Lake / Paimon)"]
    Table --> Format["列式文件与内存交换格式<br/>(磁盘 Parquet/ORC · 内存 Apache Arrow)"]
    Format --> Storage["低成本高持久底层存储<br/>(S3 / OSS / MinIO)"]
```

#### Parquet 为什么比 CSV 快

- 列式存储（Columnar）：同一列的数据连续存放，同类型值压缩率高（ZSTD/Snappy 压缩后通常只有 CSV 的 1/5 ~ 1/10）；查询只读 `user_id` 和 `label` 2 列时，其余 200 列不会触发磁盘 IO（列裁剪 Column Pruning）。
- 统计元数据与谓词下推（Predicate Pushdown）：Parquet 每个 Row Group 头部都记录了每列的 `min / max / null_count`。执行 `WHERE dt = '2026-12-01' AND score > 0.9` 时，不满足区间范围的整个数据块直接跳过、不解压。
- Apache Arrow（零拷贝内存标准）：磁盘上用 Parquet，内存里各引擎（DuckDB、Polars、PyArrow、Spark、Ray）之间用 Arrow 列式内存布局直接传指针，省掉反复序列化和反序列化。

#### 湖仓表格式（Iceberg / Delta Lake / Paimon）解决什么

纯对象存储（S3/OSS）上的 Parquet 文件夹有个缺陷：不支持事务，改一行要整目录重覆盖，并发读写会互相污染。开放表格式在文件之上加了一层轻量快照元数据（Manifest），给对象存储补上三项能力：

1. ACID 事务：写失败自动回滚，读端只会看到完整提交后的版本，不会读到半截文件。
2. Time Travel（时间旅行）：按 `snapshot_id` 或时间戳回查历史版本，复现“上个月模型上线那天的训练数据快照”只需一行参数。
3. Schema 演进与流批一体更新：安全地加列改名；配合 Apache Paimon / Iceberg 还能做 Upsert 主键更新与流式写入，打通实时与离线。

---

### 转换、文件粒度与时间旅行

#### 用 DuckDB 把 CSV 转成分区 Parquet

```python
import duckdb

# 流式扫描一堆 CSV，按日期分区写出 ZSTD 压缩的 Parquet 文件，不会爆内存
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

#### 文件粒度

- 单个 Parquet 文件建议控制在 128MB ~ 512MB（太小会产生大量小文件元数据开销，太大不利于多 Worker 并发分片读取）。
- 用 Iceberg / Paimon 时，定期开启后台 Compaction（小文件合并）和 Expire Snapshots（清理过期历史快照），避免存储费用失控。

#### 用时间旅行复现训练集

```python
# 使用 PyIceberg 读取特定历史快照，确保任意时刻都能精确复现历史训练集
from pyiceberg.catalog import load_catalog

catalog = load_catalog("prod")
table = catalog.load_table("ml.user_click_samples")
df = table.scan(snapshot_id=3051729675574597004).to_arrow()
```

## 数仓分层建模与避免 Training-Serving Skew

### 三个常见问题

1. **直接连着线上业务库（MySQL/PG）抽训练样本**：拿生产订单表直接 `SELECT *` 做重统计 Join，把线上核心业务库拖慢甚至锁死；而且业务表会原地 `UPDATE` 状态，今天抽一个月前的数据已经是“未来的最终状态”（严重的未来信息泄漏）。
2. **离线训练特征和在线推理特征两套实现**：数仓团队用 Hive/Spark SQL 算了一版“近 7 天点击率”，后端用 Java/Redis 自己写了一版，两边在时区、NULL 值填充、窗口开闭区间（含不含当天）上有微小差异，模型离线 AUC 0.85、上线跌到 0.62。
3. **指标与数据血缘没人说得清**：业务问“为什么特征空值率突然涨到 30%”，查了一圈发现是上游某个日志埋点表上周改了枚举值，没人知道谁在消费它。

---

### 分层、口径与 Training-Serving Skew

#### 数仓分层：ODS → DWD → DWS → ADS

分层不是为了把简单事情搞复杂，而是为了复用中间清洗结果、隔离业务库变化、让错误能定位：

```mermaid
flowchart LR
    Biz["业务DB / 埋点日志"] --> ODS["ODS / Bronze 原始层<br/>(原样保留历史快照，不破坏原文)"]
    ODS --> DWD["DWD / Silver 明细清洗层<br/>(去重、统一类型/时区、关联维表)"]
    DWD --> DWS["DWS / Gold 公共汇总层<br/>(按用户/商品沉淀可复用统计宽表)"]
    DWS --> ADS["ADS 特征与样本集市<br/>(专供训练样本拼接 & 在线特征同步)"]
```

- 算法建模最常对接 DWD 和 DWS：不要越过 DWD/DWS 直接基于原始脏埋点（ODS）各自重复清洗、写一堆黑盒脚本，一旦口径微调全组都要跟着改。

#### Training-Serving Skew 的三种成因

Training-Serving Skew（训练-推理偏斜）指离线训练时喂给模型的特征分布，和线上真实预测时喂给模型的特征分布不一致。常见的三个原因：

1. 时间穿越（Data Leakage / Point-in-Time 不对齐）：训练样本取了用户在某次点击之后才发生的汇总统计（例如用整天结束后的总点击数去预测中午 12 点那次点击）。
2. 代码实现双份分裂：离线用 Spark SQL `ROUND` + `COALESCE(x, 0)`，线上 Python 用 `round` + `x or -1`。
3. 时区与边界不统一：离线按 `UTC` 切日分区，线上按 `Asia/Shanghai (UTC+8)` 滑窗。

---

### Point-in-Time Join 与口径治理

#### 避免未来信息泄漏：ASOF Join

构造带时序的行为样本时，特征要严格对齐到“样本发生时刻 $t_{\text{event}}$ 之前最近一次已产出的特征快照”。在 DuckDB / Spark 里可以直接用 `ASOF JOIN`（时间点关联）：

```sql
-- 为每一条发生在 event_ts 的曝光样本，匹配该时刻之前最新一条用户画像特征（不要读到未来特征）
SELECT
    s.sample_id,
    s.user_id,
    s.event_ts,
    s.label,
    COALESCE(f.click_7d_cnt, 0) AS click_7d_cnt,
    COALESCE(f.user_tier, 'unknown') AS user_tier
FROM samples AS s
ASOF LEFT JOIN user_features_history AS f
    ON s.user_id = f.user_id
   AND s.event_ts >= f.feature_updated_at;
```

#### 消除口径分裂的三个层次

不必一上来就买昂贵的 Feature Store，按团队成熟度选：

| 成熟度 | 落地做法 | 适用团队 |
|---|---|---|
| 轻量级（中小团队首选） | 单一特征计算包 + 线上回流落盘（Log-and-Wait）：在线推理时顺手把当时真实拿到的特征向量记进日志流，离线训练直接用“线上实时记录的特征”拼上延迟回来的 Label | 几乎所有算法团队，线上线下零偏差 |
| 工程规范级 | 离线与在线共享同一份轻量转换库（例如复杂后处理/分箱写成同一份 SQL / Python / ONNX 预处理节点），并用同一批黄金用例做双端一致性测试 | 有一定跨团队协作基础 |
| 平台级（Feature Store） | 引入 Feast 等特征平台统一注册特征定义，同一份定义同时物化到离线湖仓与在线 Redis | 特征数量超过数百个、多条业务线共享的中大型团队 |

---

## 自查

- 团队是否都用 Parquet 替代了 CSV/JSONL，作为百 MB 以上训练样本与特征的标准落盘格式？
- 分区设计是否合理（优先按 `dt` 日期这类低基数维度分区，不要按 `user_id` 这种高基数维度建出数百万个目录）？
- 是否监控并定期合并小文件，让单文件体积尽量落在 128MB–512MB 区间？
- 关键训练集是否保留了版本快照或时间分区不可变策略，能按版本回溯复现模型实验？
- 离线抽取训练样本是从数仓（ODS/DWD/DWS）读，还是直接扫线上核心业务库？
- 构造样本关联历史特征时，是否校验了时间戳对齐（不使用事件发生之后的统计值）？
- 缺失值填充、字符串大小写/全半角清洗、时区基准，在离线脚本与在线服务之间是否做过一致性对照？
- 是否考虑过在在线推理日志里直接落盘当时喂给模型的特征快照，从根源消除 Training-Serving Skew？
