# 工作流编排、数据质量与 AI 语料

## 工作流编排（Airflow / Dagster）与数据质量门禁

### 三个常见做法

1. **用 `crontab` + `sleep` 串任务**：凌晨 2:00 跑数据清洗，估着 1 小时跑完，于是 3:00 定时起训练脚本；某天数据量涨了，清洗跑到 3:30，训练脚本直接读了半截数据，还安静地把半成品模型推了上去。
2. **脚本写死 `datetime.today()`，没法安全重跑（Backfill）**：上周二上游数据缺了一批，修好想补跑那一天，结果脚本按今天日期算，把今天覆盖了，甚至重复往表里插了两份数据。
3. **没有数据质量门禁，脏数据直接把模型训废**：上游埋点字段突然全变成 `NULL` 或 0 条记录，流水线一路绿灯把空数据集送进训练，最后把新模型推到线上出事故。

---

### 依赖、重试、补数与数据门禁

现代工作流编排器（Airflow / Dagster / Prefect / DolphinScheduler）解决三个问题：依赖触发（DAG）、失败重试与告警、传参补数（Backfill）。数据质量门禁（Data Quality Gate）则是插在 DAG 节点之间的检查点：

```mermaid
flowchart LR
    Ingest["1. 抽取样本数据<br/>(带分区参数 ds)"] --> Gate1{"2. 数据安检门禁<br/>(行数/空值/Schema/分布)"}
    Gate1 -- "不达标: 立即阻断 + 告警" --> Stop["保留线上旧模型不受影响"]
    Gate1 -- "通过" --> Train["3. 特征构建与模型训练"]
    Train --> Gate2{"4. 离线指标评测门禁"}
    Gate2 -- "通过" --> Deploy["5. 推送候选模型待上线"]
```

#### 幂等性与逻辑日期

- 不要在 Task 代码里调 `date.today()`，业务日期必须由编排器传入固定的逻辑业务日期 `ds`（如 `2026-12-01`）。这样哪怕一个月后再补跑 `2026-12-01` 的任务，结果也是确定的。
- 重跑不翻倍（幂等写入）：不要直接向目标表 `APPEND`；按分区先删后写（`INSERT OVERWRITE PARTITION (dt='2026-12-01')`），或者写临时路径、成功后再原子重命名覆盖。

---

### 一个 Airflow 示例与四项门禁

#### Airflow TaskFlow 示例：幂等 + 数据门禁

```python
from datetime import datetime
from airflow.decorators import dag, task


@dag(
    dag_id="daily_ctr_training_pipeline",
    schedule="0 2 * * *",
    start_date=datetime(2026, 11, 1),
    catchup=False,
    max_active_runs=1,  # 防止任务堆积并发互踩
)
def training_pipeline():
    @task(retries=2)
    def build_features(ds: str) -> str:
        # 严格使用注入的逻辑日期 ds，写到确定性分区路径覆盖写入
        output_path = f"s3://ml-lake/features/dt={ds}/data.parquet"
        run_duckdb_feature_job(biz_date=ds, output_path=output_path)
        return output_path

    @task
    def validate_data_quality(parquet_path: str) -> str:
        """数据质量门禁：不合格抛异常，阻断后续训练"""
        import duckdb

        stats = duckdb.sql(f"""
            SELECT
                COUNT(*) AS total_rows,
                AVG(CASE WHEN user_id IS NULL THEN 1.0 ELSE 0.0 END) AS null_rate,
                AVG(CAST(label AS DOUBLE)) AS pos_rate
            FROM read_parquet('{parquet_path}')
        """).fetchone()

        total_rows, null_rate, pos_rate = stats
        if total_rows < 10_000:
            raise ValueError(f"样本量异常过少: {total_rows}")
        if null_rate > 0.01:
            raise ValueError(f"关键列 user_id 空值率超标: {null_rate:.2%}")
        if not (0.005 <= pos_rate <= 0.5):
            raise ValueError(f"正样本率严重漂移: {pos_rate:.2%}")
        return parquet_path

    @task
    def train_model(validated_path: str, ds: str) -> None:
        run_training(data_path=validated_path, model_version=ds)

    path = build_features("{{ ds }}")
    checked = validate_data_quality(path)
    train_model(checked, "{{ ds }}")


training_pipeline()
```

#### 数据质量的四项基本门禁

不用一上来就引入庞大的数据质量平台，在关键下游前用 SQL / Python 卡住这四条，就能拦下大部分数据事故：

1. 体量波动（Row Count Check）：今天的行数相比过去 7 天均值骤降 > 30% 或暴涨 > 200%？
2. 主键与非空（Uniqueness & Null Rate）：`sample_id` 是否唯一？核心特征空值率是否突然突破阈值？
3. 契约与值域（Schema & Range）：列名与类型有没有变？年龄、金额、概率有没有出现负数或超出 `[0, 1]`？
4. 标签分布（Label Drift）：正负样本比例有没有突变（常见于上游归因窗口被截断）？

## AI 与大模型数据工程：清洗、去重、多模态与数据版本化

### 三种常见做法

1. **直接拿没清洗、没去重的原始文档喂微调（SFT）或 RAG**：网页 HTML 标签、页眉页脚、大量重复的模板话术混在语料里，微调后模型爱复读，RAG 检索回来的 Top-5 全是内容一样的重复片段。
2. **亿级文档用暴力 $O(N^2)$ 对比或单机集合去重**：几千万篇文档时内存放不下，也没有用局部敏感哈希（MinHash LSH）分桶做近似去重。
3. **多模态数据（图文/音视频）存成几百万张零散小图片**：训练时 DataLoader 随机读几百万个小文件，磁盘 IOPS 跑满，昂贵的 GPU 集群利用率只有 5%，时间都花在等 IO 上。

---

### 大模型时代的数据流水线

大模型时代的“大数据”，重心从结构化交易表统计扩展到了非结构化文本、代码、图像、音视频的多阶段清洗，以及数据配比（Data Recipe）。标准流水线：

```mermaid
flowchart LR
    Raw["原始多源数据<br/>(网页/PDF/日志/图文)"] --> Parse["1. 解析提取<br/>(PDF转Markdown/正文抽取)"]
    Parse --> Filter["2. 规则与模型过滤<br/>(长度/乱码/PII脱敏/质量打分)"]
    Filter --> Dedup["3. 多级去重<br/>(精确Hash + MinHash LSH语义去重)"]
    Dedup --> Pack["4. 打包与版本化<br/>(Parquet / WebDataset / Lance)"]
    Pack --> Train["训练 / 微调 / RAG 索引构建"]
```

---

### 清洗、打包、去重与版本化

#### 文本与 RAG 语料清洗的五步

1. 格式规范化与噪声剥离：Unicode 规范化（NFKC）、去掉不可见控制字符、剥离 PDF 的页眉页脚/水印/目录页、把表格还原成结构化 Markdown。
2. 启发式规则过滤（低成本筛掉大约 60% 的垃圾）：过短/过长截断、标点或数字比例异常、高重复行比例（连续重复 N-gram）、停用词密度检测。
3. 敏感信息脱敏（PII Scrubbing）：正则 + NER 识别并掩码手机号、邮箱、身份证号、API Key、内网 IP，不要带入预训练/微调语料。
4. 精确与模糊去重（Deduplication）：
   - 精确去重：对规范化文本算 `xxhash64` / `SHA256` 去重。
   - 近似/模糊去重（核心）：对文本抽 N-gram（Shingles）做 MinHash + LSH（局部敏感哈希），以接近线性的复杂度，在大规模语料里抓出“改了几个词、换了个页脚、主体 85% 相同”的重复文档。
5. 基于模型的质量打分与合成数据闭环：用小模型或规则分类器给文档质量分级（如教育价值、推理密度），筛掉低质水文；微调/合成数据还要做去污染（Decontamination），防止把评测集试题混进训练集，导致分数虚高。

#### 多模态数据的打包格式

| 数据形态 | 推荐存储封装 | 为什么 |
|---|---|---|
| 纯文本 / 结构化对话 / 标量特征 | Parquet（单文件 128–512MB） | 压缩比高、可只读需要的列、大数据引擎原生支持 |
| 海量图文 / 音视频顺序训练 | WebDataset（分片 `.tar` 包） | 把数万张图片和 JSON 标签顺序打进一个大 `.tar` 分片，把随机小文件 IO 变成高吞吐的顺序磁盘流 |
| 需要“向量检索 + 随机单条回查 + 多模态列”一体 | Lance 格式 | 兼顾列式扫描、毫秒级随机点查（Random Access）与内置向量索引 |

#### 近似去重：MinHash LSH 示例

```python
# 依赖: pip/uv add datasketch
from datasketch import MinHash, MinHashLSH


def deduplicate_texts(docs: list[tuple[str, str]], threshold: float = 0.85) -> list[str]:
    """对 (doc_id, text) 列表执行 5-gram MinHash LSH 近似去重，返回保留的 doc_id。"""
    lsh = MinHashLSH(threshold=threshold, num_perm=128)
    kept_ids: list[str] = []

    for doc_id, text in docs:
        mh = MinHash(num_perm=128)
        tokens = [text[i : i + 5] for i in range(max(1, len(text) - 4))]
        for gram in set(tokens):
            mh.update(gram.encode("utf-8"))

        if not lsh.query(mh):  # 若无高度相似文档则保留并入库
            lsh.insert(doc_id, mh)
            kept_ids.append(doc_id)

    return kept_ids
```

*（注：千万级以上的语料可以直接在 Spark / Ray / `datatrove` 上分布式分桶执行同样的原理。）*

#### 数据集版本化与可追溯

不要用覆盖式的文件夹名 `dataset_final_v2`。每次用于微调或评测的数据切分定下来后，用 DVC、Lakehouse Snapshot 或带哈希清单的不可变前缀路径（如 `s3://datasets/sft/20261201_sha256_a1b2c3/`）锁定版本，并附一份 `manifest.json` 记录来源分布、过滤规则版本和条数统计。

---

## 自查

- 定时训练与特征脚本是否已迁出裸 `crontab` + `sleep`，改用根据前置任务真实成功状态的 DAG 编排？
- 任务参数是否接收外部注入的业务日期 `ds`，任意重跑某天不会重复插双倍数据，也不会误覆盖今天的数据？
- 模型训练节点之前是否设置了自动化的数据质量门禁（样本量、空值率、标签比例），异常时自动中断并告警？
- 任务失败后是否有明确的通知渠道（群机器人/邮件）和合理的重试次数？
- 语料进入微调或向量入库前，是否经过了格式清洗、乱码过滤、PII 脱敏和精确/近似去重？
- 微调/合成数据流水线是否做了基准评测集的去污染检查（Decontamination），确认没有把测试题泄进训练集？
- 百万级以上的图片/音频样本是否已打包成 WebDataset（`.tar` 分片）或 Parquet/Lance，避免训练时小文件随机 IO 拖慢 GPU？
- 每次上线微调模型时，能否指出它使用的不可变训练数据集版本号和清洗脚本的 Git Commit？
