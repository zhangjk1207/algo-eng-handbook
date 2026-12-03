# CI/CD 流水线、不可变镜像与灰度回滚策略

## 算法同学常见踩坑

1. **生产环境全用 `:latest` 标签**：永远推 `my-model:latest`，出了线上 Bug 想回滚上一版时发现“上一版镜像早就被 `:latest` 覆盖掉了”，完全不知道线上一刻前跑的是哪行代码。
2. **靠 SSH 登录服务器 `git pull && supervisorctl restart` 发版**：3 台机器手动登上去拉代码，总有一台忘了拉或者某台冲突报错，导致线上 3 个副本跑着 3 个不同版本的代码。
3. **没有自动化门禁，直接全量切换流量**：新版代码或新微调模型不经过单测、也不做小流量灰度，一把切 100% 流量，出问题影响全站用户。

---

## 核心原理与心智模型

CI/CD 的核心是 **“让每次发布变成无聊、可重复、带安全阀的自动化流水线，而不是靠人肉手速拼心脏”**：

```mermaid
flowchart LR
    PR["提 PR"] --> CI["CI 自动门禁<br/>(ruff检查 + pytest + 契约/回归测试)"]
    CI -- "通过并合并 main" --> Build["构建不可变镜像<br/>(打上 git-sha 标签)"]
    Build --> Staging["自动部署测试环境<br/>(冒烟验证)"]
    Staging --> Canary["生产灰度发布<br/>(5% -> 25% -> 100%)"]
    Canary -- "指标异常" --> Rollback["一键切回旧 ReplicaSet"]
```

### 不可变交付物原则（Immutable Artifact）

每次构建出的 Docker 镜像必须打上**唯一且不可覆盖的版本标签**（例如 Git 短 Commit SHA `v20261203-a1b2c3d` 或语义化版本号 `v1.4.2`）。测试环境验证通过的是哪个 SHA 的镜像，推上生产的就是**完全同一个二进制镜像**——绝不在生产机器上现装依赖或现改文件。

---

## 生产最佳实践与示例

### 1. 一份极简可用的 GitHub Actions CI/CD 流水线模板

```yaml
# .github/workflows/ci-cd.yml
name: CI and Build

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v5
      - run: uv sync --frozen
      - run: uv run ruff check .
      - run: uv run pytest -q

  build-and-push:
    needs: test
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build and push immutable image
        run: |
          TAG="sha-${GITHUB_SHA::7}"
          docker build -t ghcr.io/your-org/algo-svc:${TAG} .
          # docker push ghcr.io/your-org/algo-svc:${TAG}
```

### 2. 三种常见发布与回滚策略怎么选？

| 发布策略 | 工作方式 | 适用算法场景 | 回滚速度 |
|---|---|---|---|
| **滚动发布（Rolling Update）** | K8s 默认模式：逐步拉起新 Pod 就绪后，再逐个下线旧 Pod | 常规无状态 API 迭代、向后兼容的小修补 | 秒级（`kubectl rollout undo`） |
| **蓝绿发布（Blue-Green）** | 并行保留完整新旧两套环境，网关一次性切流量；老环境保留随时切回 | 模型版本跨度大、冷启动加载慢、对新旧版本切换一致性要求极高 | 瞬间切回（改网关路由） |
| **金丝雀 / 灰度发布（Canary）** | 先放 **1%–5%** 真实流量（或特定内部白名单用户）到新版本，盯住延迟、报错与核心业务指标，再分阶段放大至 25% → 100% | **所有重大模型权重替换、Prompt/Agent 策略大改、核心推荐链路** | 瞬间将新版本权重降回 0% |
| **影子流量（Shadow / Mirror）** | 把线上真实流量异步复制一份打给新模型，只记日志和算指标，**结果不返回给用户** | 高风险核心模型全链路压测与真实分布验证（零业务风险） | 无需回滚（不影响用户） |

### 3. 紧急回滚操作（先止血，再查因）

发版后只要观察到错误率飙升、P99 翻倍或核心指标断崖下跌，**5 分钟内查不清原因就先无条件回滚**：

```bash
# 查看历史发布版本
kubectl rollout history deployment/reranker-api -n ml-prod

# 一键回滚到紧邻的上一个稳定版本
kubectl rollout undo deployment/reranker-api -n ml-prod
```

---

## 避坑 Checklist

- [ ] 生产环境 Deployment / Compose 文件中是否已全面禁用 `:latest` 标签，全部绑定具体的 Commit SHA 或 SemVer 版本？
- [ ] PR 合入 `main` 前，CI 是否自动跑通了代码静态检查（`ruff`）与无需人工干预的 `pytest` 测试？
- [ ] 重大模型版本或算法策略上线是否设计了**灰度放量开关 / 流量比例控制**，支持秒级切回旧版？
- [ ] 团队每个值班同学是否都在测试环境实际演练过一次“一键回滚”命令？
