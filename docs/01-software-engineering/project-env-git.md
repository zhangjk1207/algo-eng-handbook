# 项目结构、Python 环境与 Git 协作

## 从 Notebook 到工程化项目目录规范

### 常见的三种状态

1. **一锅炖的脚本和 Notebook**：数据清洗、特征拼接、模型训练、API 启动全写在一个 `train_v3_final_fixed.ipynb` 里，并且要靠 Cell 的手动跳转顺序才能跑；三个月后原作者自己都跑不出相同结果。
2. **满屏硬编码路径与密钥**：代码里到处出现 `/home/alice/data/raw.csv`、`http://10.0.x.x:8000` 甚至数据库密码，换台机器或推上 Git 就报错、泄露凭据。
3. **训练逻辑与在线服务重复拷贝**：线下 `preprocess.py` 写一套逻辑，上线给后端时又复制粘贴改一遍 `app.py`，两边行为慢慢分叉。

---

### 关注点分离：做什么、用什么参数、怎么触发

Jupyter Notebook 适合探索性数据分析（EDA）和交互式验证，但不适合当交付物。工程化改造的思路是关注点分离（Separation of Concerns）：

```mermaid
flowchart LR
    NB["notebooks/<br/>(仅做EDA与可视化探索)"] -. "沉淀通用逻辑" .-> SRC["src/<br/>(可复用的纯业务包)"]
    CFG["configs/ + .env<br/>(参数与密钥外置)"] --> SRC
    SRC --> SCRIPTS["scripts/<br/>(离线训练/批处理入口)"]
    SRC --> SERVE["src/serving/<br/>(在线API服务入口)"]
    TESTS["tests/<br/>(自动化测试)"] --> SRC
```

把“做什么（算法/特征核心库 `src/`）”、“用什么参数做（`configs/` 和 `.env`）”、“怎么触发（`scripts/` 与 `serving/`）”拆开，线下训练和线上推理才能复用同一套代码。

---

### 目录结构、配置与门禁

#### 目录结构

```text
my-ml-service/
├── pyproject.toml            # 依赖、打包信息与 ruff/pytest 工具配置
├── uv.lock                   # 锁定精确依赖版本（必提交到 Git）
├── .env.example              # 环境变量模板（提交 Git，不含真实密码）
├── .gitignore                # 忽略 .env、__pycache__、data/、checkpoints/
├── README.md                 # 3 分钟本地启动命令与目录说明
├── configs/
│   ├── base.yaml             # 公共默认配置（特征列表、超参）
│   └── prod.yaml             # 生产环境覆盖配置
├── notebooks/                # 仅用于 EDA 与实验汇报，不作为生产导入源
│   └── 01_eda_baseline.ipynb
├── src/
│   └── my_ml_service/        # 使用 src layout，防止隐式当前目录导包污染
│       ├── __init__.py
│       ├── settings.py       # Pydantic Settings 强类型配置加载
│       ├── features/         # 离线与在线共用的纯函数特征逻辑
│       ├── models/           # 训练、加载与推理封装
│       └── serving/          # FastAPI 路由与生命周期管理
├── scripts/                  # CLI 入口（数据准备、训练、离线评测）
│   ├── train.py
│   └── evaluate.py
└── tests/                    # 单元测试与回归测试
    ├── test_features.py
    └── test_api.py
```

#### 配置分层与强类型校验

配置优先级：命令行/环境变量 > `.env` 本地文件 > YAML 默认配置。不要在代码里写死环境差异：

```python
# src/my_ml_service/settings.py
from functools import lru_cache
from pathlib import Path
from pydantic import Field
from pydantic_settings import BaseSettings, SettingsConfigDict


class AppSettings(BaseSettings):
    model_config = SettingsConfigDict(
        env_file=".env",
        env_prefix="APP_",
        extra="ignore",
    )

    env: str = "dev"
    model_path: Path = Field(..., description="模型权重目录，如 /models/v1")
    redis_url: str = "redis://localhost:6379/0"
    api_key: str = Field(..., repr=False)  # 防止日志误打印密钥
    batch_size: int = Field(default=32, ge=1, le=512)


@lru_cache
def get_settings() -> AppSettings:
    return AppSettings()
```

#### 用 ruff 和 pre-commit 收掉低级问题

在 `pyproject.toml` 里统一团队规范，不用记格式细节：

```toml
[tool.ruff]
line-length = 100
target-version = "py311"

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B"]  # 语法错误、未用导入、导入排序、现代写法、常见Bug
```

配合 `pre-commit`（`.pre-commit-config.yaml`），每次 `git commit` 前自动跑 `ruff` 和基础检查（大文件拦截、私钥扫描），把低级问题挡在推送之前。

## Python 环境管理与打包：`uv` / `pyproject.toml` / 锁文件

### 常见的三种环境问题

1. **只用裸 `pip` 或全局 `base` 环境**：所有项目装在同一个 Python 里，今天为了 A 项目升了 `transformers`，明天 B 项目直接报错。
2. **用 `pip freeze > requirements.txt` 敷衍交差**：里面夹着本地 `.whl` 路径、Linux 专属系统包，或者只列顶层包不锁传递依赖（`numpy` / `pydantic` 小版本升级就可能炸 API）。
3. **重装环境要半小时，还复现不了**：换台机器或打 Docker 镜像时，`conda` 解依赖卡十几分钟，最后装出来的包版本和开发机不一致。

---

### 声明与锁定：`pyproject.toml` + `uv.lock`

现在 Python 工程基本收敛到一个组合：`pyproject.toml`（声明要什么） + `uv.lock`（锁定确切装什么） + `uv`（快速建隔离环境）。

| 工具方案 | 依赖解析速度 | 跨平台锁文件 | 管理 Python 解释器 | 推荐定位 |
|---|---|---|---|---|
| `uv`（Astral 出品） | 快（Rust 实现） | 原生 `uv.lock` | 支持（`uv python install`） | 新项目首选 |
| `Poetry` | 中等 | `poetry.lock` | 需配合 pyenv | 存量项目继续维护 |
| `Conda` / `Mamba` | 较慢（Mamba 快一些） | 需额外插件 | 支持（含非 Python 库） | 只在强依赖复杂 C++/CUDA 底层二进制时保留 |
| 裸 `pip` + `requirements.txt` | 慢且易冲突 | 需手动 `pip-compile` | 不支持 | 仅用于极简脚本或受限内网兜底 |

区分声明文件（`pyproject.toml`）和锁定文件（`uv.lock`）：前者写宽泛范围（如 `fastapi>=0.115,<1.0`），后者记录完整依赖图解析之后每个直接、间接依赖的精确版本和哈希，保证任何时间、任何机器装出来都一样。

---

### 日常用法

#### uv 日常流程

```bash
# 1. 初始化项目与指定 Python 版本
uv init algo-service --python 3.11
cd algo-service

# 2. 添加运行依赖与开发依赖（会自动更新 pyproject.toml 和 uv.lock）
uv add fastapi uvicorn pydantic-settings httpx
uv add --dev pytest ruff httpx

# 3. 团队成员拉取代码后，一键复现完全一致的隔离环境
uv sync --locked

# 4. 在隔离环境中执行脚本或测试，无需手动 source activate
uv run pytest
uv run python scripts/train.py
```

#### PyTorch / CUDA 版本控制

算法项目常遇到的情况是：CPU 开发机（macOS / Windows）和 GPU 生产机（Linux + CUDA 12.x）需要的 PyTorch Wheel 不一样。可以在 `pyproject.toml` 里声明独立索引，不用手工切命令：

```toml
[project]
name = "algo-service"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = [
    "torch>=2.5,<2.7",
    "fastapi>=0.115",
]

[[tool.uv.index]]
name = "pytorch-cu124"
url = "https://download.pytorch.org/whl/cu124"
explicit = true

[tool.uv.sources]
torch = [
    { index = "pytorch-cu124", marker = "sys_platform == 'linux'" },
]
```

这样做的好处是：在本地笔记本跑单测时不用拉几个 G 的 CUDA 包，Linux GPU 镜像构建时自动命中对应的 CUDA Wheel，并且都在 `uv.lock` 的保护下。

#### 内部公共库复用

团队多个项目共用一套特征工具或评测指标时，不要互相复制代码，建一个轻量 Python 包，通过 Git 或私有 PyPI 引用：

```bash
uv add "team-ml-core @ git+https://github.com/your-org/team-ml-core.git@v0.4.2"
```

## Git 协作流、PR 规范与 Code Review 实战

### 三种最常见的乱象

1. **全员直推 `main` 分支**：改完直接 `git push origin main`，或者一次 Commit 叫 `"update"` / `"fix bug"` 并一口气改了 40 个文件、夹带几百 MB 的 `.ipynb` 输出和权重文件。
2. **不敢用分支，出了问题靠手动复制文件夹备份**：目录里出现 `project_bak`、`project_0912`，一旦冲突就强行 `git push -f` 覆盖别人代码。
3. **Code Review 流于形式，或者变成挑格式毛病**：要么直接点 Approve 走过场，要么全在争论换行缩进，真正致命的空指针、数据泄漏、阻塞并发一个没看出来。

---

### 目标：可追溯、可评审、可回滚的改动单元

Git 协作的要点不在背命令，而在于让每一次改动都是一个能追溯、能评审、出事能安全回滚的单元：

```mermaid
gitGraph
    commit id: "init"
    branch feat/add-rerank
    checkout feat/add-rerank
    commit id: "feat: add cross-encoder reranker"
    commit id: "test: cover empty candidates"
    checkout main
    merge feat/add-rerank id: "PR #12 (Squash)"
    commit id: "chore: bump v0.2.0"
```

- `main` 分支始终保持可发布状态：用分支保护规则禁止直接 push，所有改动走 Pull Request / Merge Request。
- 小步提交、聚焦目的：一个 PR 只解决一件事（比如“接入新特征”和“顺手重构旧接口”拆成两个 PR），Review 效率会高很多。

---

### 日常怎么用

#### 一次改动的标准流程（Feature Branch）

```bash
# 1. 永远从最新的 main 拉新分支，命名体现类型与主题
git checkout main && git pull --rebase origin main
git checkout -b feat/hybrid-search

# 2. 小步提交，遵循 Conventional Commits（类型: 简述）
git add src/search/hybrid.py tests/test_hybrid.py
git commit -m "feat(search): add BM25 + dense RRF fusion"

# 3. 推送前同步上游最新改动（个人开发分支可用 rebase 保持历史整洁）
git fetch origin
git rebase origin/main

# 4. 推送并提 PR（不要对已多人协作的公共分支执行 force push）
git push -u origin feat/hybrid-search
```

常用提交前缀：`feat:`（新功能）、`fix:`（修缺陷）、`refactor:`（重构不改行为）、`perf:`（性能优化）、`test:`（补测试）、`docs:`（文档）、`chore:`（构建/依赖杂项）。

#### 合并策略与回滚

| 策略 | 适用场景 | 注意事项 |
|---|---|---|
| Squash & Merge（推荐 PR 合入方式） | 个人开发分支合入 `main` | 开发期几十次 `"wip"` 提交压成 `main` 上干净的 1 条提交，回滚方便 |
| Rebase | 更新个人未合入的本地分支 | 线性历史干净；不要对已经推到共享分支（如 `main`）的提交做 `rebase` |
| `git revert <sha>`（线上安全回滚） | 已合入 `main` 的改动线上出故障 | 生成一条反向提交来抵消问题代码，保留完整审计记录；不要用 `reset --hard` 改写公共历史 |

#### Code Review 只看五个高危点

格式、缩进、导入顺序全交给 CI 里的 `ruff`，人工 Review 集中看这五处：

1. 正确性与数据泄漏：训练特征有没有误用未来信息（Label Leakage）？线上线下预处理口径一致吗？
2. 边界条件：输入为空列表、None、超长文本、除零、NaN/Inf 时会报错吗？
3. 性能与并发：循环里有没有重复加载模型或重复发 DB/HTTP 请求（N+1 问题）？`async` 函数里有没有同步阻塞调用？
4. 可观测与可回滚：新策略有没有开关或配置能立刻切回旧版本？关键异常有没有打日志，而不是用 `except: pass` 吞掉？
5. 仓库清洁：有没有误提交大文件、测试临时 CSV、带大量 Base64 图片输出没清理的 Notebook？

---

## 自查

- 项目是否采用 `src/` 布局并通过 `pyproject.toml` 安装为可编辑包（`uv sync`），不再需要 `sys.path.append("../..")`？
- 仓库里是否已经清掉了绝对路径（如 `/Users/xxx/...`）和真实的密钥、Token？
- 是否只把 `.env.example` 放进 Git，`.env` 和大体积数据集/模型权重都写进了 `.gitignore`？
- 离线预处理和在线服务调用的预处理逻辑，是不是来自同一个 `src/` 模块？
- 仓库根目录是否同时存在 `pyproject.toml` 和 `uv.lock`（或同类锁文件），并且都已提交 Git？
- Docker 构建与 CI 里是否用 `uv sync --frozen --no-dev`（严格按锁文件安装，不装测试/Lint 依赖）？
- 是否为 `torch` 这类带 CUDA 变体的重型库锁定了兼容版本区间和镜像源？
- 业务代码与模型脚本能否通过 `uv run` 在全新的虚拟环境里一次跑通，不依赖宿主机全局包？
- 主分支（`main`）是否开启了“禁止直接 Push + 至少 1 人 Approve + CI 通过才可合并”的保护规则？
- 是否启用了 Git pre-commit 或工具清理 Notebook Cell 输出（如 `nbstripout`），避免无意义 Diff 刷屏？
- 团队成员是否都知道线上回滚优先用 `git revert`，而不是强推回退历史？
- 提 PR 前作者是否先通读一遍自己的完整 Diff，确认没有遗留调试代码或敏感文件？
