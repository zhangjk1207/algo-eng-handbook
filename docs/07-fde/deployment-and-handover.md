# 私有化部署、现场排障与运维交接

## 私有化部署与离线交付

客户的内网通常没有外网，机器由客户的 IT 分配，能用的端口有限。FDE 要在这种条件下把服务装上去，并且让客户运维能自己启停、看日志、回滚。所有命令都以 docker compose 为例。

### 部署前要问清楚的现场情况

| 项 | 问什么 | 影响什么 |
|---|---|---|
| 机器与系统 | x86_64 还是 arm64、OS 版本、内核 | 镜像架构要对；老内核可能跑不了新版 docker |
| GPU | 型号、卡数、NVIDIA 驱动版本 | 镜像里的 CUDA 版本不能高于驱动支持的版本 |
| 运行时 | 能不能装 docker、有没有 K8s/AIStation、能不能用 root | 决定用 docker compose，还是走平台上传镜像的流程 |
| 网络 | 有没有外网、有没有内网 pip/npm/apt 源、能开哪些端口、有没有跳板机 | 决定怎么传包、怎么对外暴露服务 |
| 存储 | 数据盘挂在哪、还剩多少、有没有共享存储（NFS） | 模型权重几十 GB，默认 `/` 很容易满 |
| 其他 | 时区、有没有统一的日志平台或监控 | 排障时日志时间对不对得上 |

把这些填进一张表，发给客户 IT 确认过再动手。漏问一项，到现场就可能白跑一趟。

### 交付包长什么样

每次交付一个独立目录，不覆盖历史版本：

```text
deliver-20261215/
├── manifest.txt                 # 每个文件的 sha256，现场 sha256sum -c 校验
├── images/
│   └── app-svc-v1.2.0.tar       # docker save 出来的镜像
├── models/
│   └── qwen2.5-7b-instruct/     # 权重目录（可选，看客户是否自带）
├── config/
│   ├── .env.example
│   └── docker-compose.yml
├── scripts/
│   ├── install.sh               # 首次安装：导入镜像、建目录、生成 .env
│   ├── start.sh / stop.sh
│   ├── healthcheck.sh
│   └── verify.sh                # 冒烟：跑 2~3 条样例，确认返回正常
└── README-安装.md               # 给客户运维看的：步骤、端口、日志在哪
```

- 镜像 tag 写明确的版本号（`v1.2.0`），交付包里不放 `latest`。
- `manifest.txt` 用 `sha256sum` 生成：`find . -type f ! -name manifest.txt -exec sha256sum {} + > manifest.txt`。
- 大文件（权重、镜像）传完之后一定要对一遍 sha256。

### 离线怎么装

```bash
# 1. 镜像：有网机器导出，客户现场导入
docker save app-svc:v1.2.0 -o images/app-svc-v1.2.0.tar
docker load -i images/app-svc-v1.2.0.tar
docker images | grep app-svc

# 2. 配置：从模板拷一份，改客户环境的值（端口、路径、连接串）
cp config/.env.example config/.env

# 3. 启动
docker compose -f config/docker-compose.yml up -d
docker compose -f config/docker-compose.yml ps
```

如果客户环境不能跑容器、要直接在宿主机上跑 Python，就把依赖打成离线包：

```bash
# 有网机器上（要和现场相同的 Python 版本与平台）
pip download -r requirements.txt -d wheelhouse/
# 现场
pip install --no-index --find-links wheelhouse/ -r requirements.txt
```

模型权重通常通过移动硬盘或客户指定的传输方式送进去，拷完对 sha256。

### 启动之后先做一次冒烟

```bash
curl -fsS http://127.0.0.1:8000/healthz
bash scripts/verify.sh | tee deploy-20261215.log
```

`verify.sh` 里放 2~3 条真实样例，打印输入、输出和状态码。把这份日志留在交付目录里，下次出问题时能对照。

### 上线、变更与回滚

- **上线前**：备份 `.env`、`docker-compose.yml` 和数据库（`pg_dump` 或客户指定的方式）。
- **保留上一版**：旧镜像 tar、旧配置放单独的 `previous/` 目录；旧镜像不要从机器上 `docker rmi` 掉。
- **回滚**：把 `docker-compose.yml` 里的镜像 tag 改回上一版，`docker compose up -d` 即可。
- **数据库变更**：迁移脚本要写清楚能不能回滚；尽量只加列，不在线删列改类型。
- **变更记录**：每次动客户环境都记一行（日期、谁、改了什么、为什么、怎么回退）：

| 日期 | 变更 | 操作人 | 回退方式 |
|---|---|---|---|
| 2026-12-15 | 升级 app-svc v1.1.0 → v1.2.0 | 张三 | 改回 v1.1.0 后 `up -d` |

### 现场最常见的坑

| 现象 | 常见原因 |
|---|---|
| `exec format error` | 镜像架构不对（x86 的镜像搬到了 ARM 机器） |
| `CUDA driver version is insufficient` | 宿主机驱动版本低于镜像里 CUDA runtime 的要求 |
| `no space left on device` | `/var/lib/docker` 满了，或数据盘没挂到模型目录 |
| 容器里连不上宿主机服务 | 地址写了 `127.0.0.1`；容器内要用宿主 IP 或 `network_mode: host` |
| 本机 curl 通，别处访问不到 | 服务只绑了 `127.0.0.1`；或防火墙 / 安全组 / 堡垒机没放行端口 |
| 日志时间对不上 | 宿主机时区不是 `Asia/Shanghai` 或时间没同步 |
| HTTPS 调不通 | 客户内网用自签 CA，需要把它加进信任链 |
| 非 root 容器写不了挂载目录 | 宿主机目录的属主/权限（uid）不对 |

## 现场排障与客户运维交接

客户现场的排障和在自己机器上不一样：没有外网、只有跳板机、不能随便重启、有时不能拍照或拷数据出来。这篇是现场常用的排查顺序、命令，以及怎么把服务交接给客户运维。

### 现场排障顺序

从外到内，从上层到底层，不要一上来就翻代码：

```mermaid
flowchart LR
    A["服务报错 / 不通"] --> B["1. 容器 / 进程活着吗"]
    B --> C["2. 端口监听了吗"]
    C --> D["3. 日志里报什么"]
    D --> E["4. 依赖（DB / Redis / 模型）通吗"]
    E --> F["5. 资源：磁盘、内存、显存、GPU"]
    F --> G["6. 网络与证书"]
```

### 常用命令

```bash
docker compose ps                                   # 容器状态、是否重启过
docker compose logs --tail=200 app                  # 看应用日志
docker logs <container> --tail=200 --since 10m      # 单个容器的日志
ss -ltnp | grep 8000                                # 端口有没有监听、绑在哪个地址
curl -fsS http://127.0.0.1:8000/healthz             # 从机器内部探测
df -h; free -h; nvidia-smi                          # 磁盘、内存、显存与 GPU 利用率
dmesg -T | tail -50                                 # 内核日志：OOM、磁盘错误
```

### 现场最常见的故障

| 现象 | 先看什么 | 常见原因 |
|---|---|---|
| 容器 `Exited` | `docker compose logs` | 启动报错：环境变量缺失、挂载路径不对、端口被占 |
| 本机 curl 通，别处访问不到 | `ss -ltnp` | 服务绑了 `127.0.0.1`；防火墙/安全组没放行；堡垒机只转特定端口 |
| `502 / 504` | 后端是否存活、超时设置 | 后端没起来；反代超时太短；nginx 缓冲开着导致流式接口等很久才返 |
| 模型加载 OOM | `nvidia-smi`、日志 | 显存不够；`max-model-len` / 并发设太大；同机还有其他进程占卡 |
| 请求越用越慢 | `nvidia-smi` 的 GPU-Util、队列长度 | 队列堆积；GPU-Util 很低时多半是数据加载或 CPU 预处理跟不上 |
| `no space left on device` | `df -h`、`du -sh /var/lib/docker` | 镜像和日志堆积；模型文件写到了根分区 |
| 时间对不上 | `date`、`timedatectl` | 时区不是 `Asia/Shanghai`；时间没同步，影响日志和证书 |
| HTTPS 不通 | 客户端报错 | 客户内网自签 CA 没加进信任链 |
| 非 root 容器写不了挂载目录 | 宿主机目录权限 | 容器内 uid 和宿主机目录属主不一致 |

### 现场的几条纪律

- **改之前先备份**：要改的 `.env`、配置、数据，先 `cp` 一份带日期的副本。
- **不在客户生产库上跑重查询**：先在从库或小样本上验证。
- **不在现场装全局依赖**：用交付包里的镜像和离线包，别临时 `pip install`。
- **不留临时文件**：调试脚本、日志、导出的数据，走之前清掉。
- **不把客户数据带出内网**：要带走先脱敏、并经客户同意。
- **每次改动记一行**：日期、改了什么、为什么、怎么回退（见 私有化部署与离线交付 的变更记录表）。
- **改动前告诉客户**：重启服务、改配置，提前说一声。

### 交接给客户运维

交接的目标是：**你不在场时，客户运维能自己启停、看日志、重启、回滚，并按清单巡检。** 留三份东西：

#### 1. 服务清单

| 服务 | 容器/进程名 | 端口 | 配置文件 | 日志位置 | 启停命令 | 依赖 |
|---|---|---|---|---|---|---|
| 应用接口 | app | 8000 | `config/.env` | `docker compose logs app` | `scripts/start.sh` / `stop.sh` | MySQL、Redis |
| 模型服务 | vllm | 8001 | `config/.env` | `docker compose logs vllm` | 同上 | GPU |

#### 2. 巡检项

| 检查项 | 命令 | 正常标准 | 异常时 |
|---|---|---|---|
| 服务存活 | `docker compose ps` | 所有容器 `Up` | 看日志 → 重启 → 仍不行联系人 |
| 接口健康 | `curl -fsS http://127.0.0.1:8000/healthz` | 返回 200 | 同上 |
| 磁盘 | `df -h` | 使用率 < 80% | 清日志 / 扩盘 |
| 显存 | `nvidia-smi` | 无异常进程、显存未满 | 看进程占用 |

#### 3. 常见问题表

把这次现场遇到过的故障（现象 → 原因 → 处理）写成几行，让客户运维对照着能自己处理前三种。

#### 培训要注意

- 让客户运维**自己动手操作一遍**（启停、看日志、重启），你只在旁边看，不要全程自己演示。
- 讲清楚“哪些能自己动、哪些必须找你”：改配置、升级、重启模型服务要电话确认。
- 留下联系方式和一个升级路径：什么情况下找谁。

---

## 自查

- 现场调查表填完了吗？架构、驱动、端口、能否装 docker 都确认过？
- 交付包有 manifest 和 sha256 吗？镜像 tag 是具体版本而不是 `latest` 吗？
- 离线安装的步骤写成 `README-安装.md` 了吗？客户运维能照着做吗？
- 冒烟脚本和结果日志留档了吗？
- 上线前备份了吗？上一版镜像还留着、回滚步骤写过一遍吗？
- 这次对客户环境做的每一个改动，都记进变更记录了吗？
- 排障时是从容器/端口/日志/依赖/资源/网络这个顺序走的，还是直接翻代码？
- 现场操作前备份了吗？改动记进变更记录了吗？
- 客户运维拿到服务清单后，能自己启停、看日志、重启、回滚吗？
- 巡检表和常见问题表给了吗？客户实操过一遍吗？
- 走的时候临时文件和客户数据清了吗？
