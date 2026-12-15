# Algo-Eng Handbook

面向算法、机器学习与 AI 工程师的**现代生产工程手册**。

覆盖从 Notebook 原型到生产系统的核心工程基础：软件工程规范、后端开发与高可用、现代大数据与湖仓、Linux/Docker/Kubernetes 部署、可观测性与 MLOps/LLMOps，以及工程协作实践。聚焦现代主流生产实践，按主题拆分为独立短文，适合按需查阅或系统阅读。

```mermaid
flowchart LR
    A["00 总览与选型"] --> B["01 软件工程基础"]
    B --> C["02 后端开发基础"]
    B --> D["03 现代大数据"]
    C --> E["04 容器与云原生"]
    D --> E
    E --> F["05 MLOps与可观测"]
    F --> G["06 工程协作"]
```

## 目录

### 00. 总览与选型
- [学习路线图](docs/00-overview/learning-path.md)
- [现代工程技术雷达](docs/00-overview/tech-radar.md)

### 01. 软件工程基础
- [项目目录规范与配置管理](docs/01-software-engineering/project-structure.md)
- [Python 环境管理与打包：`uv` / `pyproject.toml` / 锁文件](docs/01-software-engineering/python-env-packaging.md)
- [Git 协作流、PR 规范与 Code Review](docs/01-software-engineering/git-workflow-cr.md)
- [测试、配置校验与结构化日志](docs/01-software-engineering/testing-logging-config.md)
- [后端接口测试：pytest + TestClient + 临时数据库](docs/01-software-engineering/backend-testing.md)

### 02. 后端开发基础
- [HTTP / REST、gRPC 与流式接口（SSE / WebSocket）](docs/02-backend-fundamentals/http-grpc-streaming.md)
- [Python 并发模型（GIL / Async）与 FastAPI 生产实践](docs/02-backend-fundamentals/python-concurrency-fastapi.md)
- [数据库入门：建表、SQL、事务与连接池](docs/02-backend-fundamentals/database-basics.md)
- [关系型数据库（MySQL / PG）与 Redis 缓存](docs/02-backend-fundamentals/databases-and-redis.md)
- [一个 FastAPI 服务的最小骨架：分层、校验、中间件与错误处理](docs/02-backend-fundamentals/fastapi-service-skeleton.md)
- [接口鉴权入门：API Key、JWT 与会话](docs/02-backend-fundamentals/api-auth.md)
- [对象存储、全文检索与向量数据库选型边界](docs/02-backend-fundamentals/storage-search-vectordb.md)
- [消息队列、异步任务与消费幂等](docs/02-backend-fundamentals/message-queue-async.md)
- [高可用基础：负载均衡、限流熔断与压测指标](docs/02-backend-fundamentals/high-availability-basics.md)

### 03. 现代大数据与数据工程
- [存储格式（Parquet / Arrow）与湖仓一体（Iceberg / Paimon）](docs/03-modern-big-data/formats-and-lakehouse.md)
- [数仓分层建模与避免 Training-Serving Skew](docs/03-modern-big-data/warehouse-modeling.md)
- [计算引擎选型：DuckDB / Polars vs Spark vs Ray Data](docs/03-modern-big-data/compute-engines.md)
- [实时流计算核心概念：Flink、Watermark 与状态管理](docs/03-modern-big-data/streaming-flink.md)
- [工作流编排（Airflow / Dagster）与数据质量门禁](docs/03-modern-big-data/orchestration-quality.md)
- [AI 与大模型数据工程：清洗、去重、多模态与数据版本化](docs/03-modern-big-data/ai-data-engineering.md)

### 04. Linux、容器化与云原生部署
- [Linux 与 GPU 生产排障高频命令速查](docs/04-linux-docker-k8s/linux-troubleshooting.md)
- [Docker 生产实践：多阶段构建、非 root 与 GPU 容器](docs/04-linux-docker-k8s/docker-for-ml.md)
- [Kubernetes 核心原语与排障三板斧](docs/04-linux-docker-k8s/k8s-essentials.md)
- [CI/CD 流水线、不可变镜像与灰度回滚](docs/04-linux-docker-k8s/cicd-and-release.md)

### 05. 可观测性与 MLOps / LLMOps
- [可观测性三支柱：Metrics、Logs、Tracing 与告警设计](docs/05-mlops-observability/observability.md)
- [模型服务化与推理工程：Batching、量化与显存容量估算](docs/05-mlops-observability/model-serving.md)
- [实验追踪、离线评测门禁、漂移监控与 A/B 实验](docs/05-mlops-observability/tracking-and-eval.md)
- [安全合规、PII 脱敏与 GPU / 云成本治理（FinOps）](docs/05-mlops-observability/security-and-cost.md)

### 06. 工程协作与实践
- [技术方案文档（RFC / Design Doc）写作指南](docs/06-engineering-mindset/rfc-design-doc.md)
- [线上故障止血与无指责复盘（Postmortem）](docs/06-engineering-mindset/incident-postmortem.md)
- [跨团队协作：与后端、数仓、Infra 的契约对齐](docs/06-engineering-mindset/cross-team-collab.md)
- [研发流程全景：IPD、敏捷族谱、大厂实践与算法团队落地](docs/06-engineering-mindset/rd-process-models.md)

### 07. FDE 交付方法
- [FDE 方法论：模型占 10%，工程与数据占 90%](docs/07-fde/fde-methodology.md)
- [FDE 工作流：一个交付从需求到验收要走哪几步](docs/07-fde/fde-workflow.md)
- [把业务问题翻译成数据和口径](docs/07-fde/business-to-data.md)
- [做一个能演示的 POC](docs/07-fde/poc-demo.md)
- [私有化部署与离线交付](docs/07-fde/private-deployment.md)
- [现场排障与客户运维交接](docs/07-fde/field-ops-handover.md)

## 延伸参考

- **路线图**：[kamranahmedse/developer-roadmap](https://github.com/kamranahmedse/developer-roadmap)（Backend / System Design / DevOps / Data / AI）
- **后端与系统设计**：[ByteByteGoHq/system-design-101](https://github.com/ByteByteGoHq/system-design-101)、[karanpratapsingh/system-design](https://github.com/karanpratapsingh/system-design)、[zhanymkanov/fastapi-best-practices](https://github.com/zhanymkanov/fastapi-best-practices)、[Snailclimb/JavaGuide](https://github.com/Snailclimb/JavaGuide)
- **现代数据工程**：[DataTalksClub/data-engineering-zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp)、[DataExpert-io/data-engineer-handbook](https://github.com/DataExpert-io/data-engineer-handbook)、[datascale-ai/data_engineering_book](https://github.com/datascale-ai/data_engineering_book)
- **MLOps / AI 系统**：[GokuMohandas/Made-With-ML](https://github.com/GokuMohandas/Made-With-ML)、[chiphuyen/aie-book](https://github.com/chiphuyen/aie-book)、[stas00/ml-engineering](https://github.com/stas00/ml-engineering)、[harvard-edge/cs249r_book](https://github.com/harvard-edge/cs249r_book)
- **DevOps**：[bregman-arie/devops-exercises](https://github.com/bregman-arie/devops-exercises)、[milanm/DevOps-Roadmap](https://github.com/milanm/DevOps-Roadmap)

## License

[MIT](LICENSE) — 欢迎提 Issue 或 PR 补充实践案例与勘误。
