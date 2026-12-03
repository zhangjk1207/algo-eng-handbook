# Python 环境管理与打包：`uv` / `pyproject.toml` / 锁文件

## 算法同学常见踩坑

1. **只用裸 `pip` 或全局 `base` 环境**：所有项目装在同一个 Python 里，今天为了 A 项目升了 `transformers`，明天 B 项目直接崩掉。
2. **用 `pip freeze > requirements.txt` 敷衍交差**：里面夹杂了本地 `.whl` 路径、Linux 专属系统包、或只列顶层包却不锁传递依赖（如 `numpy` / `pydantic` 小版本升级直接炸 API）。
3. **重装环境耗时半小时且无法复现**：换台机器或打 Docker 镜像时，`conda` 解依赖卡死十几分钟，最后装出来的包版本和开发机根本不一致。

---

## 核心原理与心智模型

2026 年 Python 工程已经高度收敛到一个核心标准：**`pyproject.toml`（声明要什么） + `uv.lock`（锁定确切装什么） + `uv`（极速构建隔离环境）**。

| 工具方案 | 依赖解析速度 | 跨平台锁文件 | 管理 Python 解释器 | 2026 推荐定位 |
|---|---|---|---|---|
| `uv`（Astral 出品） | 极快（Rust 实现，秒级） | 原生 `uv.lock` | 支持（`uv python install`） | **新项目首选标准** |
| `Poetry` | 中等 | `poetry.lock` | 需配合 pyenv | 存量项目继续稳妥维护 |
| `Conda` / `Mamba` | 较慢（Mamba 较快） | 需额外插件 | 支持（含非 Python 库） | 仅在强依赖复杂 C++/CUDA 底层二进制时保留 |
| 裸 `pip` + `requirements.txt` | 慢且易冲突 | 需手动 `pip-compile` | 不支持 | 仅用于极简脚本或受限内网兜底 |

**核心认知**：区分 **声明文件（`pyproject.toml`）** 与 **锁定文件（`uv.lock`）**。前者写宽泛范围（如 `fastapi>=0.115,<1.0`），后者记录经过完整图解析后的每一个直接与间接依赖的精确版本和哈希值，保证任何时间、任何机器装出来**一模一样**。

---

## 生产最佳实践与示例

### 1. 标准 `uv` 日常开发工作流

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

### 2. 算法项目最痛点：PyTorch / CUDA 版本精确控制

算法团队常遇到 CPU 开发机（macOS / Windows）与 GPU 生产机（Linux + CUDA 12.x）需要不同 PyTorch Wheel 的问题。用 `uv` 可以在 `pyproject.toml` 里声明独立索引，实现零手工命令切换：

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

这样做的好处是：在本地笔记本跑单测时不强行拉几个 G 的 CUDA 包，而在 Linux GPU 镜像构建时自动命中对应的 CUDA Wheel，且全部受 `uv.lock` 校验保护。

### 3. 内部公共库（SDK）复用

如果团队有多个项目共用一套特征工具或评测指标，不要互相复制代码，直接建一个轻量 Python 包通过 Git 或私有 PyPI 引用：

```bash
uv add "team-ml-core @ git+https://github.com/your-org/team-ml-core.git@v0.4.2"
```

---

## 避坑 Checklist

- [ ] 仓库根目录是否同时存在 `pyproject.toml` 和 `uv.lock`（或同类锁文件），并且都已提交 Git？
- [ ] Docker 构建与 CI 流程中是否使用 `uv sync --frozen --no-dev`（严格按锁文件安装，不安装测试/Lint 依赖）？
- [ ] 是否为 `torch` 等带 CUDA 变体的重型库显式锁定了兼容版本区间与镜像源？
- [ ] 业务代码与模型脚本是否能通过 `uv run` 在全新虚拟环境中一次跑通，不依赖宿主机全局包？
