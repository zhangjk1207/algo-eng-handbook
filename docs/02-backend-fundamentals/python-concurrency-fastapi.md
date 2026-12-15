# Python 并发模型（GIL / Async）与 FastAPI 生产避坑

## 三种常见写法

1. **在 `async def` 里调用同步阻塞代码**：用 FastAPI 写了 `async def predict()`，里面却直接调 `requests.get()`、`time.sleep()` 或同步 `torch` 模型前向推理，会把整个事件循环卡住，QPS 掉到 1。
2. **在每个接口或 Worker 内部重复加载模型**：或者启动命令随手写 `--workers 16`，结果 16 个进程各自加载一份 4GB 模型权重，机器内存/显存直接 OOM。
3. **分不清 IO 密集与 CPU 密集**：给纯计算任务开几十个 Python 线程，受 GIL 限制没提速，上下文切换反而让接口更慢。

---

## 三类任务，两种机制

Python 并发按任务类型分：

```mermaid
flowchart TD
    Task["任务类型判断"] --> IO["IO 密集型<br/>(调大模型API/查DB/Redis/S3)"]
    Task --> CPU["CPU 密集型<br/>(图像编解码/正则/Pandas重计算)"]
    Task --> GPU["GPU 推理型<br/>(PyTorch/ONNX/vLLM)"]
    IO --> IO_Sol["async/await 异步协程<br/>(单线程可扛数千并发等待)"]
    CPU --> CPU_Sol["多进程 ProcessPool<br/>或 C++/Rust 扩展释放 GIL"]
    GPU --> GPU_Sol["异步前端接请求 +<br/>独立推理进程/Dynamic Batching"]
```

- GIL（全局解释器锁）：同一时刻一个 Python 进程里只有一个线程能执行 Python 字节码。所以 `threading` 对纯 Python 的 CPU 计算没法用多核，但对释放了 GIL 的 C 扩展（NumPy/PyTorch 算子）和等待网络的阻塞调用可以并发。
- `async/await`（事件循环）：单线程协作调度。一个协程 `await` 网络 IO 时会把控制权交出去；如果里面出现任何不带 `await` 的同步耗时操作，其他排队的请求就只能一直等。

---

## 路由怎么写、进程开几个、怎么停

### FastAPI 路由签名：def 和 async def 的区别

FastAPI 对 `def` 和 `async def` 的处理方式不同：

- `async def`：直接跑在主事件循环里。内部 IO 必须用异步库（`httpx.AsyncClient`、`redis.asyncio`、`asyncpg`）；如果必须调耗时同步函数（CPU 预处理或小模型推理），用 `await asyncio.to_thread(...)` 丢进线程池或进程池。
- `def`（普通同步函数）：FastAPI 会自动把它放到内部 AnyIO 线程池（默认容量 40）执行，适合包一层简单的同步逻辑；高并发下重计算仍然会打满线程池。

```python
# src/my_ml_service/serving/app.py
import asyncio
from contextlib import asynccontextmanager
import httpx
from fastapi import FastAPI, Request


@asynccontextmanager
async def lifespan(app: FastAPI):
    # 启动时只加载一次模型、初始化共享连接池
    app.state.http = httpx.AsyncClient(timeout=httpx.Timeout(2.0, read=15.0))
    app.state.model = load_heavy_model()
    try:
        yield
    finally:
        # 优雅退出：释放连接池和显存句柄
        await app.state.http.aclose()


app = FastAPI(lifespan=lifespan)


@app.post("/v1/predict")
async def predict(request: Request, text: str):
    # 1) 异步 IO：不阻塞事件循环
    resp = await request.app.state.http.get("http://feature-svc/user", params={"q": text})
    features = resp.json()

    # 2) CPU/同步推理：放到线程池执行，避免卡住整个事件循环
    score = await asyncio.to_thread(request.app.state.model.infer, features)
    return {"score": score}
```

### Worker 进程数怎么配

- 纯异步转发/IO 代理型服务（如 RAG 编排、Agent 网关）：`workers = CPU核数` 或 `2 ~ 4` 个 Uvicorn Worker 就够，每个 Worker 靠事件循环能撑很高并发。
- 本地重模型推理服务（PyTorch / ONNX）：不要按 `2 * CPU核数 + 1` 开 Worker。应该按单副本的内存/显存占用决定 Worker 数（GPU 服务通常每张卡只跑 1 个独立推理进程 + 内部 Batching）。

### 启动参数与优雅停机

生产环境不要用 `uvicorn app:app --reload`（`--reload` 会监控文件，也有性能损耗）。用多进程托管并开启资源限制：

```bash
gunicorn my_ml_service.serving.app:app \
  --worker-class uvicorn.workers.UvicornWorker \
  --workers 2 \
  --bind 0.0.0.0:8000 \
  --timeout 60 \
  --graceful-timeout 30
```

---

## 自查

- `async def` 路由里是否还残留 `requests`、`time.sleep`、同步数据库驱动等阻塞调用？
- 模型加载和 HTTP/DB 连接池是否放在 FastAPI `lifespan` 里全局复用，而不是每个请求临时创建？
- `workers` 数量是否按单进程内存/显存占用核算过，确保多进程不会撑爆容器 Limit？
- 是否配置了超时和优雅停机（Graceful Shutdown），发版重启不暴力掐断在途请求？
