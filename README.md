# Algo-Eng Handbook

> **算法工程师的现代工程化手册（2026）**：从 Jupyter Notebook 到生产系统的后端开发、现代大数据、云原生部署与 MLOps 实战指南。

算法同学最常面临的断层不是“调不出好模型”，而是**写出的代码只敢在自己电脑跑、Pandas 读大表动辄 OOM、服务一上并发就阻塞、出了线上问题只能两眼一抹黑**。

本仓库不是教科书或面试八股汇总，而是面向**算法团队工程能力补课**的实战手册：沿着 **写好代码 → 包成服务 → 管好数据 → 跑上生产 → 盯住线上 → 团队协同** 这条主线，用最小认知成本打通 2026 年主流生产工程栈（兼顾传统机器学习与大模型/AI 应用工程）。

---

## 全局学习路线

```mermaid
flowchart LR
    A["00 全局导读<br/>(路线与技术雷达)"] --> B["01 软件工程基本功<br/>(结构/环境/Git/测试)"]
    B --> C["02 后端核心基础<br/>(API/并发/存储/高可用)"]
    B --> D["03 现代大数据<br/>(Lakehouse/引擎/流/AI数据)"]
    C --> E["04 云原生部署<br/>(Linux/Docker/K8s/CICD)"]
    D --> E
    E --> F["05 可观测与MLOps<br/>(监控/推理/评测/成本)"]
    F --> G["06 工程思维与协同<br/>(RFC/复盘/跨团队)"]
```

---

## 完整目录导航

### 00. 导读与技术选型（Overview）
- [补课路线图（按基础与方向分流）](docs/00-overview/learning-path.md)
- [2026 算法工程技术雷达（该学什么 vs 别再死磕的老技术）](docs/00-overview/tech-radar-2026.md)

### 01. 软件工程基本功（Software Engineering）
- [从 Notebook 到工程化项目目录规范](docs/01-software-engineering/project-structure.md)
- [Python 环境管理与打包：`uv` / `pyproject.toml` / 锁文件](docs/01-software-engineering/python-env-packaging.md)
- [Git 协作流、PR 规范与 Code Review 实战](docs/01-software-engineering/git-workflow-cr.md)
- [测试、配置管理与结构化日志](docs/01-software-engineering/testing-logging-config.md)

### 02. 后端核心基础（Backend Fundamentals）
- [HTTP / REST、gRPC 与流式接口（SSE / WebSocket）](docs/02-backend-fundamentals/http-grpc-streaming.md)
- [Python 并发模型（GIL / Async）与 FastAPI 生产避坑](docs/02-backend-fundamentals/python-concurrency-fastapi.md)
- [关系型数据库（MySQL / PG）与 Redis 缓存实战](docs/02-backend-fundamentals/databases-and-redis.md)
- [对象存储、全文检索与向量数据库选型边界](docs/02-backend-fundamentals/storage-search-vectordb.md)
- [消息队列、异步任务与消费幂等](docs/02-backend-fundamentals/message-queue-async.md)
- [高可用基础：负载均衡、限流熔断与压测指标](docs/02-backend-fundamentals/high-availability-basics.md)

### 03. 现代大数据与数据工程（Modern Big Data）
- [存储格式（Parquet / Arrow）与湖仓一体（Iceberg / Paimon）](docs/03-modern-big-data/formats-and-lakehouse.md)
- [数仓分层建模与避免 Training-Serving Skew](docs/03-modern-big-data/warehouse-modeling.md)
- [按数据量选引擎：DuckDB / Polars vs Spark vs Ray Data](docs/03-modern-big-data/compute-engines.md)
- [实时流计算核心概念：Flink、Watermark 与状态管理](docs/03-modern-big-data/streaming-flink.md)
- [工作流编排（Airflow / Dagster）与数据质量门禁](docs/03-modern-big-data/orchestration-quality.md)
- [AI 与大模型数据工程：清洗、去重、多模态与数据版本化](docs/03-modern-big-data/ai-data-engineering.md)

### 04. Linux、容器化与云原生部署（Linux, Docker & K8s）
- [Linux 与 GPU 生产排障高频命令速查](docs/04-linux-docker-k8s/linux-troubleshooting.md)
- [Docker 生产实践：多阶段构建、非 root 与 GPU 容器](docs/04-linux-docker-k8s/docker-for-ml.md)
- [Kubernetes 核心原语扫盲与排障三板斧](docs/04-linux-docker-k8s/k8s-essentials.md)
- [CI/CD 流水线、不可变镜像与灰度回滚策略](docs/04-linux-docker-k8s/cicd-and-release.md)

### 05. 可观测性与 MLOps / LLMOps（Observability & MLOps）
- [可观测性三支柱：Metrics、Logs、Tracing 与告警设计](docs/05-mlops-observability/observability.md)
- [模型服务化与推理工程：Batching、量化与显存容量估算](docs/05-mlops-observability/model-serving.md)
- [实验追踪、离线评测门禁、漂移监控与 A/B 实验](docs/05-mlops-observability/tracking-and-eval.md)
- [安全合规、PII 脱敏与 GPU / 云成本治理（FinOps）](docs/05-mlops-observability/security-and-cost.md)

### 06. 研发协同与工程思维（Engineering Mindset）
- [技术方案文档（RFC / Design Doc）写作指南](docs/06-engineering-mindset/rfc-design-doc.md)
- [线上故障止血与无指责复盘（Postmortem）](docs/06-engineering-mindset/incident-postmortem.md)
- [算法与后端、数仓、Infra 的高效跨团队协作](docs/06-engineering-mindset/cross-team-collab.md)

### 拿来即用的工程模板（Templates）
- [技术方案模板（RFC Template）](templates/rfc-template.md)
- [线上故障复盘模板（Postmortem Template）](templates/postmortem-template.md)
- [算法工程 Code Review 检查清单](templates/pr-review-checklist.md)
- [模型与服务上线前检查清单（Launch Readiness）](templates/prod-launch-checklist.md)

---

## 团队内训建议节奏

如果你是技术负责人/Mentor，准备把这套内容讲给纯算法背景的同事，可以参考以下两种排期：

### 方案 A：2 次速成工作坊（每次 2 小时，适合时间紧/快速拉齐）
- **第 1 讲（写对代码 + 上得去线）**：模块 01 全讲 + 模块 02（HTTP/FastAPI 并发/存储选型）+ 模块 04（Docker 与 Linux 排障）。
- **第 2 讲（算得动数 + 守得住线）**：模块 03（Parquet/DuckDB/Spark/防口径不一致）+ 模块 05（监控/推理与评测门禁）+ 模块 06（RFC 与上线检查清单）。

### 方案 B：6 次系统训练营（每次 1.5 小时，1 次 1 模块 + 实操点评）
| 场次 | 主题 | 建议课后实操任务 |
|---|---|---|
| 第 1 讲 | 软件工程基本功 | 用 `uv` + `src/` 结构重构一个现有脚本，补 3 个 `pytest` 测试并走通 PR Review |
| 第 2 讲 | 后端核心基础 | 用 FastAPI 封装异步推理接口，连接 Redis 缓存与 PG，跑一次简单压测 |
| 第 3 讲 | 现代大数据 | 把历史 CSV 样本转为 Parquet 分区表，用 DuckDB / Polars 跑出特征统计 |
| 第 4 讲 | 云原生与部署 | 编写多阶段 Dockerfile + `docker compose`，演练一次容器 OOM/日志排查 |
| 第 5 讲 | 可观测与 MLOps | 给服务加上结构化 `trace_id` 日志与 Prometheus 指标，定义一条离线评测门禁 |
| 第 6 讲 | 工程思维与串讲 | 用 `rfc-template.md` 写一份真实改造方案，并做 15 分钟团队评审演练 |

---

## 2025–2026 GitHub 精选延伸资源

本手册负责帮你建立**全局工程框架与避坑直觉**；深入某个细分领域时，推荐直接阅读以下长期活跃的高质量开源仓库：

| 领域 | 仓库 | 说明 |
|---|---|---|
| 现代数据工程 | [DataTalksClub/data-engineering-zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp) | 每年滚动更新的免费数据工程实战课（Docker / Terraform / 数仓 / dbt / Spark / Kafka） |
| 现代数据工程 | [DataExpert-io/data-engineer-handbook](https://github.com/DataExpert-io/data-engineer-handbook) | 涵盖数据建模、Lakehouse 与流批架构的现代数据工程资源全景手册 |
| AI / 大模型数据 | [datascale-ai/data_engineering_book](https://github.com/datascale-ai/data_engineering_book) | 中英双语开源书《大模型数据工程》，聚焦语料清洗、多模态、RAG 数据与 DataOps |
| 开发者路线图 | [kamranahmedse/developer-roadmap](https://github.com/kamranahmedse/developer-roadmap) | `roadmap.sh` 官方仓，包含 Backend / System Design / DevOps / Data / AI Engineer 交互路线图 |
| 系统设计图解 | [ByteByteGoHq/system-design-101](https://github.com/ByteByteGoHq/system-design-101) | 用高信息密度架构图讲解网络、缓存、数据库与分布式系统，极适合视觉化入门 |
| 系统设计教程 | [karanpratapsingh/system-design](https://github.com/karanpratapsingh/system-design) / [ashishps1/awesome-system-design-resources](https://github.com/ashishps1/awesome-system-design-resources) | 结构清晰的现代系统设计教程与实战案例索引 |
| Python 后端 | [zhanymkanov/fastapi-best-practices](https://github.com/zhanymkanov/fastapi-best-practices) | FastAPI 生产级目录结构、异步避坑、依赖注入与测试规范 |
| 中文后端速查 | [Snailclimb/JavaGuide](https://github.com/Snailclimb/JavaGuide) | 虽以 Java 命名，但计算机网络、MySQL、Redis、消息队列与分布式基础非常扎实 |
| ML 工程化 | [GokuMohandas/Made-With-ML](https://github.com/GokuMohandas/Made-With-ML) | 从 Notebook 到生产系统的端到端 ML 工程实战标杆 |
| MLOps / LLMOps | [DataTalksClub/mlops-zoomcamp](https://github.com/DataTalksClub/mlops-zoomcamp) / [DataTalksClub/llm-zoomcamp](https://github.com/DataTalksClub/llm-zoomcamp) | 实战导向的 MLOps 与生产级 LLM 应用（RAG / Agent / 评测 / 监控）课程 |
| AI 应用工程 | [chiphuyen/aie-book](https://github.com/chiphuyen/aie-book) | Chip Huyen 新著《AI Engineering》官方配套资料，覆盖评测、推理与系统架构 |
| 大模型集群与系统 | [stas00/ml-engineering](https://github.com/stas00/ml-engineering) / [harvard-edge/cs249r_book](https://github.com/harvard-edge/cs249r_book) | 分别聚焦大规模 GPU 训练/集群排障实战与系统级机器学习教材 |
| DevOps 实战 | [bregman-arie/devops-exercises](https://github.com/bregman-arie/devops-exercises) / [milanm/DevOps-Roadmap](https://github.com/milanm/DevOps-Roadmap) | Linux、网络、Docker、K8s 与 CI/CD 的题库式自测与学习路线 |

> **选书避坑提示**：搜索开源资料时常见两个经典老仓——`heibaiying/BigData-Notes`（已停更多年，偏早期 Hadoop/HBase 生态，缺少现代湖仓与 DuckDB/Polars 等工具）和 `donnemartin/system-design-primer`（原理部分仍很经典，但近年较少补充云原生与 AI 基础设施）。建议将它们作为历史参考，主线学习以本表活跃仓库为准。

---

## 协议与贡献

- 本仓库采用 [MIT License](LICENSE) 开源，欢迎团队内部直接复用、Fork 改造或提交 PR 补充更多避坑案例。
- 所有内容均基于通用行业最佳实践与脱敏示例编写，不包含任何特定公司内部资产。
