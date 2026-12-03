# Linux 与 GPU 生产排障高频命令速查

## 算法同学常见踩坑

1. **进程突然消失却找不到任何 Python 报错**：其实是触发了 Linux 内核 **OOM Killer** 把进程直接杀掉，只盯着应用日志怎么翻也看不见。
2. **硬盘明明 `df -h` 看到 100% 满了，删完大文件空间却没释放**：因为进程还死抓着已删除文件的文件句柄（deleted open file），不重启或清理句柄根本没释放磁盘。
3. **看到接口卡住就猜“网络断了”，却不会分辨问题出在端口没监听、DNS、防火墙还是进程 CPU 跑满/IO 等死**。

---

## 核心原理与心智模型

线上机器出了异常，不要盲目重启（重启会毁掉现场）。按 **“CPU → 内存/OOM → 磁盘/IO → 网络/端口 → GPU”** 五层漏斗在 2 分钟内定位瓶颈根因：

```mermaid
flowchart TD
    Start["服务异常 / 变慢 / 无响应"] --> L1["1. 看整体负载与进程<br/>(uptime / htop / ps)"]
    L1 --> L2["2. 看内存与是否被OOM强杀<br/>(free -h / dmesg -T)"]
    L2 --> L3["3. 看磁盘空间与IO等待<br/>(df -h / du / iostat)"]
    L3 --> L4["4. 看端口监听与下游连通性<br/>(ss -tulpn / curl / dig)"]
    L4 --> L5["5. 看GPU显存/利用率/通信<br/>(nvidia-smi / 进程PID)"]
```

---

## 生产最佳实践与示例

### 1. 五层高频排障命令工具箱

#### (1) CPU 与进程状态
```bash
uptime                         # 看 1/5/15 分钟平均负载（Load > CPU核数说明队列开始堆积）
htop                           # 直观观察各核心占用；关注 %wa（IO等待）与 %sy（系统态）
ps aux --sort=-%cpu | head -n 10  # 找出最吃 CPU 的前 10 个进程
```

#### (2) 内存泄漏与神秘消失（OOM Killer）
```bash
free -h                        # 重点看 available（真实可用内存），而非 free（缓存可回收）
ps aux --sort=-%mem | head -n 10
dmesg -T | grep -i -E "oom|killed process"   # 进程无故失踪必查！确认是否被内核强杀
```

#### (3) 磁盘爆满与“幽灵空间占用”
```bash
df -h                          # 看各挂载点使用率与剩余空间
df -i                          # 别忘了查 inode！海量小文件会把 inode 耗尽导致写失败
du -sh /* 2>/dev/null | sort -hr | head -n 10  # 逐层定位大目录
lsof +L1 | head -n 20          # 查出“文件已删但进程仍占着句柄”的大文件，重启对应进程释放
iostat -xz 1 3                 # 看磁盘 %util 和 await，判断是不是磁盘 IO 拖慢了程序
```

#### (4) 网络连通性与端口排查
```bash
ss -tulpn | grep 8000          # 看 8000 端口到底有没有进程在监听，绑在 127.0.0.1 还是 0.0.0.0
curl -v http://svc:8000/healthz  # 带详细握手信息发探测，一眼看出卡在 DNS、建连还是 TLS
dig +short your-service.internal # 验证域名解析结果是否符合预期
```
*(经典坑：应用只监听了 `127.0.0.1:8000`，宿主机本地能通，但外部/其他容器死活连不上——服务容器里必须绑定 **`0.0.0.0:8000`**。)*

#### (5) 日志检索速查
```bash
journalctl -u my-service -n 200 --no-pager       # 查看 systemd 托管服务最近日志
grep -C 5 '"trace_id": "abc123"' /var/log/app.log # 按 trace_id 上下文前后 5 行检索
zgrep "ERROR" /var/log/app.log.*.gz | wc -l       # 直接统计压缩历史日志中的错误数
```

### 2. GPU 与分布式训练/推理专属排查

```bash
nvidia-smi                     # 看显存占用、GPU-Util、温度与是否发生硬件降频/ECC错误
nvidia-smi pmon -s mu -d 1     # 每秒刷新各 PID 的 SM 利用率与显存/带宽占用
fuser -v /dev/nvidia*          # 查清是谁的僵尸进程在后台死占着卡没释放
```

- **看到 `GPU-Util` 在 0% 和 100% 之间剧烈锯齿抖动**：大概率是 **CPU 数据预处理 / 磁盘 IO（DataLoader）喂不饱 GPU**，检查 `num_workers`、是否还在读海量零散小文件或开启 `pin_memory`。
- **多机多卡训练/推理突然卡死无进度（Hang）**：优先检查节点间端口与防火墙、IB/RoCE 网卡状态，或临时开启环境变量 `NCCL_DEBUG=INFO` 定位到底卡在哪个节点的哪张卡握手。

---

## 避坑 Checklist

- [ ] 容器或服务启动监听地址是否设置为 `0.0.0.0`，而非仅限本地回环的 `127.0.0.1`？
- [ ] 遇到进程莫名退出时，是否第一时间用 `dmesg -T | grep -i oom` 检查过内存 OOM 强杀？
- [ ] 清理大日志时是否学会用 `: > huge.log` 清空文件而不是直接 `rm`（防止正写日志的进程不释放磁盘空间）？
- [ ] 发现 GPU 利用率长期偏低时，是否先排查了数据加载 IO 和 CPU 预处理瓶颈，再考虑调模型？
