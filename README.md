# Algo-Eng Handbook

面向算法、机器学习与 AI 工程师的**现代生产工程手册**。

覆盖从 Notebook 原型到生产系统的核心工程基础：软件工程规范、后端开发与高可用、现代大数据与湖仓、Linux/Docker/Kubernetes 部署、可观测性与 MLOps/LLMOps，以及工程协作实践。聚焦现代主流生产实践，按主题分成 18 篇，适合按需查阅或系统阅读。

```mermaid
flowchart LR
    A["00 总览与选型"] --> B["01 软件工程基础"]
    B --> C["02 后端开发基础"]
    B --> D["03 现代大数据"]
    C --> E["04 容器与云原生"]
    D --> E
    E --> F["05 MLOps与可观测"]
    F --> G["06 工程协作"]
    G --> H["07 FDE 交付"]
```

## 目录

### 00. 总览
- [学习路线图与技术雷达](docs/00-overview/overview.md)

### 01. 软件工程基础
- [项目结构、Python 环境与 Git 协作](docs/01-software-engineering/project-env-git.md)
- [测试、配置校验、日志与后端接口测试](docs/01-software-engineering/testing-and-logging.md)

### 02. 后端开发基础
- [数据库、Redis 与存储选型](docs/02-backend-fundamentals/database-and-storage.md)
- [FastAPI 服务：Python 并发、服务骨架与接口鉴权](docs/02-backend-fundamentals/fastapi-service.md)
- [接口协议、消息队列与高可用](docs/02-backend-fundamentals/api-async-ha.md)

### 03. 现代大数据与数据工程
- [存储格式、湖仓与数仓建模](docs/03-modern-big-data/storage-and-warehouse.md)
- [计算引擎与实时流处理](docs/03-modern-big-data/compute-and-streaming.md)
- [工作流编排、数据质量与 AI 语料](docs/03-modern-big-data/pipeline-and-ai-data.md)

### 04. Linux、容器化与云原生部署
- [Linux 排障与 Docker 实践](docs/04-linux-docker-k8s/linux-and-docker.md)
- [Kubernetes 与 CI/CD 发布](docs/04-linux-docker-k8s/k8s-and-cicd.md)

### 05. 可观测性与 MLOps / LLMOps
- [模型服务化与可观测性](docs/05-mlops-observability/serving-and-observability.md)
- [评测、安全与成本治理](docs/05-mlops-observability/eval-and-security.md)

### 06. 工程协作与实践
- [技术方案、故障复盘与跨团队协作](docs/06-engineering-mindset/collaboration-and-process.md)
- [研发流程全景：IPD、敏捷族谱、大厂实践与算法团队落地](docs/06-engineering-mindset/rd-process-models.md)

### 07. FDE 交付方法
- [FDE 方法论与交付工作流](docs/07-fde/fde-methodology.md)
- [从业务口径到可演示的 POC](docs/07-fde/business-to-data-and-poc.md)
- [私有化部署、现场排障与运维交接](docs/07-fde/deployment-and-handover.md)

## 延伸参考

- **路线图**：[kamranahmedse/developer-roadmap](https://github.com/kamranahmedse/developer-roadmap)（Backend / System Design / DevOps / Data / AI）
- **后端与系统设计**：[ByteByteGoHq/system-design-101](https://github.com/ByteByteGoHq/system-design-101)、[karanpratapsingh/system-design](https://github.com/karanpratapsingh/system-design)、[zhanymkanov/fastapi-best-practices](https://github.com/zhanymkanov/fastapi-best-practices)、[Snailclimb/JavaGuide](https://github.com/Snailclimb/JavaGuide)
- **现代数据工程**：[DataTalksClub/data-engineering-zoomcamp](https://github.com/DataTalksClub/data-engineering-zoomcamp)、[DataExpert-io/data-engineer-handbook](https://github.com/DataExpert-io/data-engineer-handbook)、[datascale-ai/data_engineering_book](https://github.com/datascale-ai/data_engineering_book)
- **MLOps / AI 系统**：[GokuMohandas/Made-With-ML](https://github.com/GokuMohandas/Made-With-ML)、[chiphuyen/aie-book](https://github.com/chiphuyen/aie-book)、[stas00/ml-engineering](https://github.com/stas00/ml-engineering)、[harvard-edge/cs249r_book](https://github.com/harvard-edge/cs249r_book)
- **DevOps**：[bregman-arie/devops-exercises](https://github.com/bregman-arie/devops-exercises)、[milanm/DevOps-Roadmap](https://github.com/milanm/DevOps-Roadmap)

## License

[MIT](LICENSE) — 欢迎提 Issue 或 PR 补充实践案例与勘误。
