# Linux 与 GPU 生产排障高频命令速查

## 三个常见问题

1. **进程突然消失却找不到任何 Python 报错**：其实是触发了 Linux 内核的 OOM Killer 把进程杀掉，只看应用日志怎么翻也看不到。
2. **`df -h` 看到磁盘 100% 满了，删完大文件空间却没释放**：因为进程还持有已删除文件的句柄（deleted open file），不重启进程或不清理句柄，磁盘不会释放。
3. **看到接口卡住就猜“网络断了”**：分不清问题出在端口没监听、DNS、防火墙，还是进程 CPU 跑满或 IO 等待。

---

## 五层漏斗：CPU → 内存 → 磁盘 → 网络 → GPU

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

## 命令速查与 GPU 排查

### 五层排障命令

#### (1) CPU 与进程状态
```bash
uptime                         # 看 1/5/15 分钟平均负载（Load > CPU核数说明队列开始堆积）
htop                           # 观察各核心占用；关注 %wa（IO等待）与 %sy（系统态）
ps aux --sort=-%cpu | head -n 10  # 找出最吃 CPU 的前 10 个进程
```

#### (2) 内存泄漏与进程消失（OOM Killer）
```bash
free -h                        # 重点看 available（真实可用内存），而非 free（缓存可回收）
ps aux --sort=-%mem | head -n 10
dmesg -T | grep -i -E "oom|killed process"   # 进程消失时先查这个，确认是否被内核强杀
```

#### (3) 磁盘爆满与空间未释放
```bash
df -h                          # 看各挂载点使用率与剩余空间
df -i                          # 也要查 inode：海量小文件会把 inode 耗尽导致写失败
du -sh /* 2>/dev/null | sort -hr | head -n 10  # 逐层定位大目录
lsof +L1 | head -n 20          # 查“文件已删但进程仍占着句柄”的大文件，重启对应进程释放
iostat -xz 1 3                 # 看磁盘 %util 和 await，判断是否 IO 拖慢了程序
```

#### (4) 网络连通性与端口排查
```bash
ss -tulpn | grep 8000          # 看 8000 端口有没有进程在监听，绑在 127.0.0.1 还是 0.0.0.0
curl -v http://svc:8000/healthz  # 带详细握手信息发探测，看出卡在 DNS、建连还是 TLS
dig +short your-service.internal # 验证域名解析结果是否符合预期
```
*（常见坑：应用只监听了 `127.0.0.1:8000`，宿主机本地能通，但外部或其他容器连不上——服务容器里要绑定 `0.0.0.0:8000`。）*

#### (5) 日志检索速查
```bash
journalctl -u my-service -n 200 --no-pager       # 查看 systemd 托管服务最近的日志
grep -C 5 '"trace_id": "abc123"' /var/log/app.log # 按 trace_id 上下文前后 5 行检索
zgrep "ERROR" /var/log/app.log.*.gz | wc -l       # 统计压缩历史日志中的错误数
```

### GPU 与分布式训练/推理排查

```bash
nvidia-smi                     # 看显存占用、GPU-Util、温度与是否发生硬件降频/ECC错误
nvidia-smi pmon -s mu -d 1     # 每秒刷新各 PID 的 SM 利用率与显存/带宽占用
fuser -v /dev/nvidia*          # 查清是哪个进程在后台占着卡没释放
```

- 看到 `GPU-Util` 在 0% 和 100% 之间锯齿状抖动：大概率是 CPU 数据预处理或磁盘 IO（DataLoader）供应不上，检查 `num_workers`、是否还在读大量零散小文件、有没有开启 `pin_memory`。
- 多机多卡训练/推理突然卡住没有进度（Hang）：优先检查节点间端口与防火墙、IB/RoCE 网卡状态，或临时设 `NCCL_DEBUG=INFO` 定位卡在哪个节点的哪张卡握手。

---

## 自查

- 容器或服务启动时监听的地址是否设为 `0.0.0.0`，而不是仅限本地回环的 `127.0.0.1`？
- 遇到进程莫名退出时，是否先用 `dmesg -T | grep -i oom` 检查过是否被 OOM 强杀？
- 清理大日志时，是否用 `: > huge.log` 清空文件而不是直接 `rm`（避免正在写日志的进程不释放磁盘空间）？
- 发现 GPU 利用率长期偏低时，是否先排查了数据加载 IO 和 CPU 预处理瓶颈，再考虑动模型？
