# Linux 排障与 Docker 实践

## Linux 与 GPU 生产排障高频命令速查

### 三个常见问题

1. **进程突然消失却找不到任何 Python 报错**：其实是触发了 Linux 内核的 OOM Killer 把进程杀掉，只看应用日志怎么翻也看不到。
2. **`df -h` 看到磁盘 100% 满了，删完大文件空间却没释放**：因为进程还持有已删除文件的句柄（deleted open file），不重启进程或不清理句柄，磁盘不会释放。
3. **看到接口卡住就猜“网络断了”**：分不清问题出在端口没监听、DNS、防火墙，还是进程 CPU 跑满或 IO 等待。

---

### 五层漏斗：CPU → 内存 → 磁盘 → 网络 → GPU

线上机器出了异常，不要急着重启（重启会毁掉现场）。按 CPU → 内存/OOM → 磁盘/IO → 网络/端口 → GPU 五层漏斗，两分钟内定位瓶颈：

```mermaid
flowchart TD
    Start["服务异常 / 变慢 / 无响应"] --> L1["1. 看整体负载与进程<br/>(uptime / htop / ps)"]
    L1 --> L2["2. 看内存与是否被OOM强杀<br/>(free -h / dmesg -T)"]
    L2 --> L3["3. 看磁盘空间与IO等待<br/>(df -h / du / iostat)"]
    L3 --> L4["4. 看端口监听与下游连通性<br/>(ss -tulpn / curl / dig)"]
    L4 --> L5["5. 看GPU显存/利用率/通信<br/>(nvidia-smi / 进程PID)"]
```

---

### 命令速查与 GPU 排查

#### 五层排障命令

##### (1) CPU 与进程状态
```bash
uptime                         # 看 1/5/15 分钟平均负载（Load > CPU核数说明队列开始堆积）
htop                           # 观察各核心占用；关注 %wa（IO等待）与 %sy（系统态）
ps aux --sort=-%cpu | head -n 10  # 找出最吃 CPU 的前 10 个进程
```

##### (2) 内存泄漏与进程消失（OOM Killer）
```bash
free -h                        # 重点看 available（真实可用内存），而非 free（缓存可回收）
ps aux --sort=-%mem | head -n 10
dmesg -T | grep -i -E "oom|killed process"   # 进程消失时先查这个，确认是否被内核强杀
```

##### (3) 磁盘爆满与空间未释放
```bash
df -h                          # 看各挂载点使用率与剩余空间
df -i                          # 也要查 inode：海量小文件会把 inode 耗尽导致写失败
du -sh /* 2>/dev/null | sort -hr | head -n 10  # 逐层定位大目录
lsof +L1 | head -n 20          # 查“文件已删但进程仍占着句柄”的大文件，重启对应进程释放
iostat -xz 1 3                 # 看磁盘 %util 和 await，判断是否 IO 拖慢了程序
```

##### (4) 网络连通性与端口排查
```bash
ss -tulpn | grep 8000          # 看 8000 端口有没有进程在监听，绑在 127.0.0.1 还是 0.0.0.0
curl -v http://svc:8000/healthz  # 带详细握手信息发探测，看出卡在 DNS、建连还是 TLS
dig +short your-service.internal # 验证域名解析结果是否符合预期
```
*（常见坑：应用只监听了 `127.0.0.1:8000`，宿主机本地能通，但外部或其他容器连不上——服务容器里要绑定 `0.0.0.0:8000`。）*

##### (5) 日志检索速查
```bash
journalctl -u my-service -n 200 --no-pager       # 查看 systemd 托管服务最近的日志
grep -C 5 '"trace_id": "abc123"' /var/log/app.log # 按 trace_id 上下文前后 5 行检索
zgrep "ERROR" /var/log/app.log.*.gz | wc -l       # 统计压缩历史日志中的错误数
```

#### GPU 与分布式训练/推理排查

```bash
nvidia-smi                     # 看显存占用、GPU-Util、温度与是否发生硬件降频/ECC错误
nvidia-smi pmon -s mu -d 1     # 每秒刷新各 PID 的 SM 利用率与显存/带宽占用
fuser -v /dev/nvidia*          # 查清是哪个进程在后台占着卡没释放
```

- 看到 `GPU-Util` 在 0% 和 100% 之间锯齿状抖动：大概率是 CPU 数据预处理或磁盘 IO（DataLoader）供应不上，检查 `num_workers`、是否还在读大量零散小文件、有没有开启 `pin_memory`。
- 多机多卡训练/推理突然卡住没有进度（Hang）：优先检查节点间端口与防火墙、IB/RoCE 网卡状态，或临时设 `NCCL_DEBUG=INFO` 定位卡在哪个节点的哪张卡握手。

## Docker 生产实践：多阶段构建、非 root 与 GPU 容器

### 三个常见做法

1. **打出一个 12GB 巨无霸镜像**：直接拿带全套编译链的 `nvidia/cuda:devel` 当运行镜像，又把几 GB 的训练数据、本地 `.git` 历史、下载缓存全 `COPY . .` 塞进镜像，每次发版拉镜像要等 15 分钟。
2. **每次改一行业务 Python 代码，就得重头 `pip install torch` 半小时**：因为把 `COPY . .` 写在了依赖安装前面，破坏了 Docker 构建缓存层。
3. **默认用 `root` 跑容器，甚至把大模型权重打进镜像**：安全扫描过不了；更麻烦的是，每次微调换权重都得重新打一个十几 GB 的新镜像。

---

### 分层的顺序与权重的分离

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

### Dockerfile、GPU 容器与 compose

#### 多阶段构建 Dockerfile（uv + 非 root）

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

#### GPU 容器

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

#### 用 docker compose 起本地依赖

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

### 客户内网（离线）时怎么办

没有外网时镜像靠 `docker save` / `docker load` 搬，依赖靠离线包，步骤和交付包清单见 [私有化部署与离线交付](../07-fde/deployment-and-handover.md)。这里只强调一点：

- 构建和搬运的镜像要固定 tag（`v1.3.0`），并在目标机 `docker images` 里确认 `Architecture` 和宿主机一致；`docker save` 出来的 tar 可以 `sha256sum` 校验。

---

## 自查

- 容器或服务启动时监听的地址是否设为 `0.0.0.0`，而不是仅限本地回环的 `127.0.0.1`？
- 遇到进程莫名退出时，是否先用 `dmesg -T | grep -i oom` 检查过是否被 OOM 强杀？
- 清理大日志时，是否用 `: > huge.log` 清空文件而不是直接 `rm`（避免正在写日志的进程不释放磁盘空间）？
- 发现 GPU 利用率长期偏低时，是否先排查了数据加载 IO 和 CPU 预处理瓶颈，再考虑动模型？
- 仓库根目录是否配置了 `.dockerignore`，排除了 `.git`、`.venv`、`.env` 和本地大数据集？
- `Dockerfile` 是否先拷贝依赖清单安装依赖、最后再拷贝 `src/` 业务代码，充分利用构建缓存？
- 是否使用非 `root` 用户运行业务进程，并设置了 `PYTHONUNBUFFERED=1` 让日志实时刷出？
- 跑 PyTorch / 多进程推理容器时是否显式扩大了 `--shm-size`（避免默认 64MB 共享内存引发崩溃）？
