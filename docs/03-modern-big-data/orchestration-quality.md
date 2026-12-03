# 工作流编排（Airflow / Dagster）与数据质量门禁

## 算法同学常见踩坑

1. **用 `crontab` + `sleep` 串任务**：凌晨 2:00 跑数据清洗、猜它 1 小时跑完，于是 3:00 定时起训练脚本；某天数据量涨了清洗跑到 3:30，结果训练脚本直接读了半截数据还安静地把半成品模型推上去了。
2. **脚本写死了 `datetime.today()`，没法安全重跑（Backfill）**：上周二的某一天上游数据缺了一批，修复后想补跑那一天的数据，结果脚本一跑按今天日期算把今天覆盖掉了，甚至重复往表里插出两份双倍数据。
3. **没有数据质量门禁，脏数据直接把线上模型训废**：上游埋点字段突然全变成 `NULL` 或者 0 条记录，流水线居然一路绿灯把空数据集送进训练，最终把新模型推到线上搞出大事故。

---

## 核心原理与心智模型

现代工作流编排器（**Airflow / Dagster / Prefect / DolphinScheduler**）解决三个问题：**依赖触发（DAG）、失败重试与告警、传参补数（Backfill）**。而 **数据质量门禁（Data Quality Gate）** 就是插在 DAG 节点之间的安检闸机：

```mermaid
flowchart LR
    Ingest["1. 抽取样本数据<br/>(带分区参数 ds)"] --> Gate1{"2. 数据安检门禁<br/>(行数/空值/Schema/分布)"}
    Gate1 -- "不达标: 立即阻断 + 告警" --> Stop["保留线上旧模型不受影响"]
    Gate1 -- "通过" --> Train["3. 特征构建与模型训练"]
    Train --> Gate2{"4. 离线指标评测门禁"}
    Gate2 -- "通过" --> Deploy["5. 推送候选模型待上线"]
```

### 编排核心心智：幂等性（Idempotency）与逻辑日期（Logical Date）

- **永远不要在 Task 代码里调 `date.today()`！** 必须由编排器传入固定的**逻辑业务日期 `ds`（如 `2026-12-01`）**。这样哪怕一个月后再补跑 `2026-12-01` 的任务，结果也完全确定。
- **重跑不翻倍（幂等写入）**：禁止直接向目标表无脑 `APPEND`；必须按分区先删后写（`INSERT OVERWRITE PARTITION (dt='2026-12-01')` 或写临时路径成功后原子重命名覆盖）。

---

## 生产最佳实践与示例

### 1. 一份极简、幂等且带数据安检的 Airflow TaskFlow 示例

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
        """数据质量门禁：不合格直接抛异常熔断后续训练！"""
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

### 2. 数据质量检查（Data Quality）必查的 4 项基本门禁

不必一上来引入庞杂的数据质量平台，用 SQL / Python 在关键下游前卡住这 4 条就能拦截 90% 的数据事故：
1. **体量波动（Row Count Check）**：今天的行数相比过去 7 天均值是否骤降 > 30% 或暴涨 > 200%？
2. **主键与非空（Uniqueness & Null Rate）**：`sample_id` 是否唯一？核心特征空值率是否突然突破阈值？
3. **契约与值域（Schema & Range）**：列名与类型有没有变？年龄、金额、概率等有没有出现负数或超出 `[0, 1]`？
4. **标签分布（Label Drift）**：正负样本比例是否发生突变（常见于上游归因窗口被截断）？

---

## 避坑 Checklist

- [ ] 定时训练与特征脚本是否已迁出裸 `crontab` + `sleep`，改用基于真实前置任务成功状态的 DAG 编排？
- [ ] 任务参数是否接收外部注入的业务日期 `ds`，任意重跑某天任务都不会重复插双倍数据、也不会误覆盖今天的数据？
- [ ] 模型训练节点之前是否设立了自动化数据质量门禁（样本量、空值率、标签比例校验），异常时自动中断并告警？
- [ ] 任务失败后是否有明确的通知通道（群机器人/邮件）及合理的重试次数？
