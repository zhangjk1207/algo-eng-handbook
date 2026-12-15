# 从 Notebook 到工程化项目目录规范

## 常见的三种状态

1. **一锅炖的脚本和 Notebook**：数据清洗、特征拼接、模型训练、API 启动全写在一个 `train_v3_final_fixed.ipynb` 里，并且要靠 Cell 的手动跳转顺序才能跑；三个月后原作者自己都跑不出相同结果。
2. **满屏硬编码路径与密钥**：代码里到处出现 `/home/alice/data/raw.csv`、`http://10.0.x.x:8000` 甚至数据库密码，换台机器或推上 Git 就报错、泄露凭据。
3. **训练逻辑与在线服务重复拷贝**：线下 `preprocess.py` 写一套逻辑，上线给后端时又复制粘贴改一遍 `app.py`，两边行为慢慢分叉。

---

## 关注点分离：做什么、用什么参数、怎么触发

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

## 目录结构、配置与门禁

### 目录结构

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

### 配置分层与强类型校验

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

### 用 ruff 和 pre-commit 收掉低级问题

在 `pyproject.toml` 里统一团队规范，不用记格式细节：

```toml
[tool.ruff]
line-length = 100
target-version = "py311"

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B"]  # 语法错误、未用导入、导入排序、现代写法、常见Bug
```

配合 `pre-commit`（`.pre-commit-config.yaml`），每次 `git commit` 前自动跑 `ruff` 和基础检查（大文件拦截、私钥扫描），把低级问题挡在推送之前。

---

## 自查

- 项目是否采用 `src/` 布局并通过 `pyproject.toml` 安装为可编辑包（`uv sync`），不再需要 `sys.path.append("../..")`？
- 仓库里是否已经清掉了绝对路径（如 `/Users/xxx/...`）和真实的密钥、Token？
- 是否只把 `.env.example` 放进 Git，`.env` 和大体积数据集/模型权重都写进了 `.gitignore`？
- 离线预处理和在线服务调用的预处理逻辑，是不是来自同一个 `src/` 模块？
