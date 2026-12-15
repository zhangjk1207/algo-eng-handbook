# Docker 生产实践：多阶段构建、非 root 与 GPU 容器

## 三个常见做法

1. **打出一个 12GB 巨无霸镜像**：直接拿带全套编译链的 `nvidia/cuda:devel` 当运行镜像，又把几 GB 的训练数据、本地 `.git` 历史、下载缓存全 `COPY . .` 塞进镜像，每次发版拉镜像要等 15 分钟。
2. **每次改一行业务 Python 代码，就得重头 `pip install torch` 半小时**：因为把 `COPY . .` 写在了依赖安装前面，破坏了 Docker 构建缓存层。
3. **默认用 `root` 跑容器，甚至把大模型权重打进镜像**：安全扫描过不了；更麻烦的是，每次微调换权重都得重新打一个十几 GB 的新镜像。

---

## 分层的顺序与权重的分离

Docker 镜像由只读分层文件系统叠加而成：如果第 3 层变了，第 4 层及之后的所有层都必须重新构建。

```mermaid
flowchart LR
    B1["1. 基础系统与运行时层<br/>(python-slim / cuda-runtime)"] --> B2["2. 依赖锁定层<br/>(仅 COPY pyproject.toml + uv.lock)"]
    B2 --> B3["3. 业务代码层<br/>(最后再 COPY src/，改代码秒级重编)"]
    B3 --> M["运行时外部挂载<br/>(-v 挂载模型权重 & 注入 .env)"]
```

两条规则：

1. 变化频率越低的层越放前面（系统库 → 第三方依赖 → 业务代码）。
2. “程序镜像”和“大模型权重”分离：小模型（< 200MB）可以酌情内置；GB 级权重通过对象存储启动时拉取，或挂载只读共享卷（PVC/NAS），不要打进 Docker 镜像。

---

## Dockerfile、GPU 容器与 compose

### 多阶段构建 Dockerfile（uv + 非 root）

```dockerfile
# ---------- Stage 1: 构建依赖（可含编译工具，最终会被丢弃） ----------
FROM python:3.11-slim AS builder
COPY --from=ghcr.io/astral-sh/uv:0.6 /uv /bin/uv

WORKDIR /app
# 关键：先仅拷贝锁文件安装第三方依赖，业务代码改动不会让这层缓存失效
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev --no-install-project

# 拷贝源码并安装当前项目自身
COPY src/ ./src/
RUN uv sync --frozen --no-dev


# ---------- Stage 2: 极简安全运行镜像 ----------
FROM python:3.11-slim AS runtime
WORKDIR /app

# 创建非 root 用户，满足生产安全基线
RUN useradd --create-home --shell /bin/bash appuser

COPY --from=builder /app/.venv /app/.venv
COPY --from=builder /app/src /app/src

ENV PATH="/app/.venv/bin:$PATH" \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1

USER appuser
EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=3s --start-period=15s \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/healthz')" || exit 1

CMD ["uvicorn", "my_ml_service.serving.app:app", "--host", "0.0.0.0", "--port", "8000"]
```

记得在根目录加一份 `.dockerignore`（排除 `.git/`、`.venv/`、`notebooks/`、`data/`、`*.log`、`__pycache__/`），防止敏感文件和数据集被打包进构建上下文。

### GPU 容器

- 不要在容器内自己重装 NVIDIA 驱动：容器里只需要 CUDA Runtime 库 + PyTorch/vLLM，宿主机装好驱动和 NVIDIA Container Toolkit 即可。
- 运行时用 `--gpus` 显式挂载显卡资源（多进程共享内存跑 PyTorch DataLoader 或 NCCL 时，要扩大 `--shm-size`，默认只有 64MB，容易报 `Bus error`）：

```bash
docker run --rm --gpus '"device=0,1"' \
  --shm-size=8g \
  -p 8000:8000 \
  -v /data/models:/models:ro \
  --env-file .env.prod \
  my-org/llm-reranker:v0.3.1
```

### 用 docker compose 起本地依赖

本地联调不用自己在电脑上一个个装 PostgreSQL、Redis、MinIO，写一份 `compose.yaml` 团队共享：

```yaml
services:
  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]
  api:
    build: .
    ports: ["8000:8000"]
    environment:
      APP_REDIS_URL: redis://redis:6379/0
    depends_on:
      - redis
```

## 客户内网（离线）时怎么办

没有外网时镜像靠 `docker save` / `docker load` 搬，依赖靠离线包，步骤和交付包清单见 [私有化部署与离线交付](../07-fde/private-deployment.md)。这里只强调一点：

- 构建和搬运的镜像要固定 tag（`v1.3.0`），并在目标机 `docker images` 里确认 `Architecture` 和宿主机一致；`docker save` 出来的 tar 可以 `sha256sum` 校验。

---

## 自查

- 仓库根目录是否配置了 `.dockerignore`，排除了 `.git`、`.venv`、`.env` 和本地大数据集？
- `Dockerfile` 是否先拷贝依赖清单安装依赖、最后再拷贝 `src/` 业务代码，充分利用构建缓存？
- 是否使用非 `root` 用户运行业务进程，并设置了 `PYTHONUNBUFFERED=1` 让日志实时刷出？
- 跑 PyTorch / 多进程推理容器时是否显式扩大了 `--shm-size`（避免默认 64MB 共享内存引发崩溃）？
