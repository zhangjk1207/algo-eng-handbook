# 总览：学习路线图与技术雷达

## 学习路线图

### 一开始最容易走偏的三件事

1. **一上来追求大而全**：直接啃几百页的底层源码或重型分布式运维书，花几周时间却和日常研发的痛点对不上，很快失去耐心。
2. **只背概念不建心智模型**：记住了若干 Docker 命令或 SQL 语法，却说不清“什么时候该用 Redis 而不是关系型数据库”、“多大的数据量才需要 Spark 而不是 DuckDB”。
3. **过度设计**：几十 QPS 的业务硬套超大规模分布式微服务架构，运维复杂度反过来挤占模型迭代的时间。

---

### 目标：T 型工程认知

算法与 AI 工程师做工程，先守住四条主线：代码规范、服务接口、数据链路、部署与可观测。理解常见组件的能力边界，做到能选对工具、能顺畅联调、能独立定位常见的线上故障。

```mermaid
flowchart TD
    Start["按当前需求切入"] --> Q1{"优先解决哪类问题？"}
    Q1 -- "代码复现、规范与协作" --> P1["路径 A：工程基础<br/>01 -> 04 基础 -> 06"]
    Q1 -- "模型服务化、高并发 API、RAG" --> P2["路径 B：后端与 AI 工程<br/>01 -> 02 -> 04 -> 05"]
    Q1 -- "海量样本清洗、特征口径一致" --> P3["路径 C：数据与特征工程<br/>01 -> 03 -> 05 评测与成本"]
```

---

### 怎么读这个手册

#### 按方向选阅读顺序

| 方向 / 阶段 | 优先阅读 | 进阶阅读 | 按需查阅 |
|---|---|---|---|
| 入门工程化（刚接触生产部署） | `01` 全部 + `04` Linux/Docker + `06` RFC/CR | `02` HTTP/FastAPI 并发 + `03` Parquet/DuckDB | `03` Flink 流处理细节、`04` K8s 进阶 |
| 推荐 / 搜索 / 风控建模 | `03` 湖仓/数仓/口径一致 + `02` Redis/存储选型 | `03` Spark/Flink + `05` 漂移监控/AB 实验 | LLM 专属推理（SSE、KV Cache 等） |
| 大模型 / RAG / Agent 应用 | `02` FastAPI 并发/SSE/向量库 + `03` AI 数据工程 | `05` 推理服务化/评测门禁/安全成本 + `04` GPU 容器 | 传统数仓星型建模、重型 Spark 调优 |
| 架构设计与技术负责人 | `06` 全部 + `02` 高可用 + `05` 可观测与成本 | 结合实际业务制定 RFC、CR 与上线检查规范 | 具体框架 API 细枝末节 |
| **FDE（客户现场交付）** | `07` 全部 + `01` 项目结构/uv/后端接口测试 + `02` 数据库/FastAPI/鉴权 | `04` Linux/Docker + `05` 模型服务与可观测 | `03` 大数据与数仓（按项目选读） |

> `03` 大数据那组偏平台建设，多数客户现场交付用不上，按项目选读。

#### 六个里程碑自检

1. 可复现：别人拉取仓库后，按 README 用一条命令（`uv sync` 或 `docker compose up`）就能在全新环境跑通主流程。
2. 可测试：核心特征转换、后处理与异常边界都有不依赖 GPU 的 `pytest` 测试，重构时不会静默掉点。
3. 可并发：清楚 Python 异步事件循环与 GIL 的边界，服务不会因为同步阻塞或连接未复用而拖垮吞吐。
4. 可扩展数据：面对几十 GB 以上的数据会用 Parquet + DuckDB/Polars/Spark/Ray，不再靠单机 Pandas 硬扛 CSV。
5. 可排障：线上报警时，能独立走完 `监控指标 → trace_id 日志 → 容器/Pod 状态 → 回滚止血` 这条链路。
6. 可协作：复杂改动前能用 1–2 页 RFC 对齐接口契约、降级预案与成本估算，上线前按清单核验。

---

### 动身前自查

- 已经结合手头项目选定一条主路径切入，而不是试图一次通读全部文档？
- 每学完一个模块，至少在真实或 Demo 项目里跑通过一个最小闭环？
- 各章末尾的自查清单已经融入日常 PR 评审和上线核验？

## 现代算法工程技术雷达

### 三处常见的误判

1. **把过时的技术栈当成主流**：不少老教程还在讲 MapReduce 手写 WordCount、Flume + HBase 搭架构、用 `pip freeze` 导出带本地路径的依赖，学完发现和现在的生产环境对不上。
2. **盲目追新、过度设计**：小团队 QPS 只有 20，却照搬超大规模架构上 Kafka + Flink + 微服务网格 + 分布式特征库，运维成本吃掉研发时间。
3. **用旧习惯套新场景**：大模型推理服务沿用同步 WSGI，或者在几十 GB 的单机表上硬起重型分布式集群（调度开销比计算本身还大）。

---

### 选型原则：够用、好维护、不锁死下一步

选型时，在当前数据量与并发规模下，挑维护成本最低、又不把后续演进路径堵死的现成方案。下面把算法工程相关的技术分成三档：

```mermaid
flowchart LR
    A["重点掌握（Adopt）<br/>日常高频主力工具"] --> B["理解原理（Understand）<br/>需与下游对接/按需使用"]
    B --> C["避免深挖（Avoid Deep-Dive）<br/>历史包袱或非算法职责"]
```

---

### 技术雷达与替换示例

#### 技术雷达总览

| 领域 | 重点掌握（主力推荐） | 理解原理即可（按需/协作使用） | 尽量别再死磕（过时或低 ROI） |
|---|---|---|---|
| Python 环境与代码质量 | `uv`、`pyproject.toml`、`ruff`、`pydantic`、`pytest` | `poetry`、`mypy`/`pyright` | 手工 `pip install` 无锁文件、`flake8+black+isort` 多工具拼装 |
| Web 服务与并发 | `FastAPI`（ASGI）、`Uvicorn`/`Gunicorn`、REST + SSE、异步 `httpx` | `gRPC`、WebSocket | 生产直接跑 Flask 内置开发服务器、`requests` 混用进 `async` |
| 数据库与缓存 | `PostgreSQL`（含 `pgvector`）、`MySQL`、`Redis` | 分布式数据库（TiDB/CockroachDB）概念 | 在代码里手拼 SQL 字符串不防注入 |
| 检索与向量库 | 混合检索思路（BM25 + Dense + Rerank）、`Qdrant` / `Milvus` / `pgvector` | `Elasticsearch` / `OpenSearch` 倒排与分词 | 只用纯向量 Cosine 相似度硬扛所有精确匹配场景 |
| 大数据存储与格式 | `Parquet`、`Apache Arrow`、对象存储（S3/OSS/MinIO）、开放表格式（`Iceberg` / `Paimon`） | `ORC`、`Delta Lake`、数仓星型建模 | 用 CSV/JSON 存亿级训练样本、本地 NFS 当分布式存储 |
| 大数据计算引擎 | 单机 `DuckDB` / `Polars`；分布式 `Spark`（PySpark/SQL）与 `Ray Data` | `Flink`（实时特征）、`ClickHouse`/`Doris`（OLAP） | 手写 Java MapReduce、用 Pandas 硬扛 100GB CSV |
| 编排与 MLOps | `Airflow` / `Dagster`、实验追踪（`MLflow`/`W&B`）、离线 Eval 门禁 | `DVC`、`DolphinScheduler` | `crontab` + `nohup` 裸跑几十个互相依赖的训练脚本 |
| 容器与交付 | 多阶段 `Dockerfile`、`docker compose`、GitHub Actions / GitLab CI | `Kubernetes` 核心对象与 `kubectl` 排障、Helm | 直接登录线上宿主机改代码、手工装系统依赖 |
| 模型与 LLM 推理 | `ONNX Runtime`/`TensorRT`；大模型服务（`vLLM` / `SGLang`）、OpenTelemetry 观测 | 量化（AWQ/GPTQ/FP8）、分布式推理（TP/PP） | 用原生 PyTorch `model.generate()` 逐条同步对外提供高并发服务 |

#### 三个可以马上做的替换

```bash
# 1) 环境管理：用 uv 替代慢且易冲突的传统 pip + venv
uv init my-algo-service
uv add fastapi uvicorn pydantic polars duckdb
uv sync --locked

# 2) 单机中大型数据分析：用 DuckDB 直接查询本地或 S3 上的 Parquet，秒级聚合几十 GB 数据
python -c "import duckdb; print(duckdb.sql(\"SELECT label, count(*) FROM 'data/*.parquet' GROUP BY 1\").show())"

# 3) 代码规范与静态检查：一条 ruff 命令替代多个老旧 Lint 工具
uv run ruff check . && uv run ruff format --check .
```

#### 引入新组件前的三个问题

1. 规模匹配吗：单机 DuckDB/Polars 十秒能算完的任务，没必要为了“大数据”去起分布式集群。
2. 有没有人兜底：引入一个新的中间件（比如自建 Kafka 或独立向量库集群）后，凌晨出故障谁来恢复？没有专人维护的话，优先选托管服务，或复用已有的 PostgreSQL/Redis。
3. 契约清晰吗：组件之间是否通过标准协议（Parquet、REST/OpenAPI、Arrow、OpenTelemetry）解耦，替换其中一层会不会牵一发而动全身？

---

## 自查

- 新项目是否已经不再依赖“裸 CSV + 手动 pip + `nohup` 部署”这套老做法？
- 引入大数据或分布式组件前，是否先验证过单机引擎（DuckDB / Polars）几分钟内能否搞定？
- 团队技术栈是否保持精简，避免每个项目各用一套框架组合？
