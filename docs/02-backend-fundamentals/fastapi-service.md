# FastAPI 服务：Python 并发、服务骨架与接口鉴权

## Python 并发模型（GIL / Async）与 FastAPI 生产避坑

### 三种常见写法

1. **在 `async def` 里调用同步阻塞代码**：用 FastAPI 写了 `async def predict()`，里面却直接调 `requests.get()`、`time.sleep()` 或同步 `torch` 模型前向推理，会把整个事件循环卡住，QPS 掉到 1。
2. **在每个接口或 Worker 内部重复加载模型**：或者启动命令随手写 `--workers 16`，结果 16 个进程各自加载一份 4GB 模型权重，机器内存/显存直接 OOM。
3. **分不清 IO 密集与 CPU 密集**：给纯计算任务开几十个 Python 线程，受 GIL 限制没提速，上下文切换反而让接口更慢。

---

### 三类任务，两种机制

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

### 路由怎么写、进程开几个、怎么停

#### FastAPI 路由签名：def 和 async def 的区别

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

#### Worker 进程数怎么配

- 纯异步转发/IO 代理型服务（如 RAG 编排、Agent 网关）：`workers = CPU核数` 或 `2 ~ 4` 个 Uvicorn Worker 就够，每个 Worker 靠事件循环能撑很高并发。
- 本地重模型推理服务（PyTorch / ONNX）：不要按 `2 * CPU核数 + 1` 开 Worker。应该按单副本的内存/显存占用决定 Worker 数（GPU 服务通常每张卡只跑 1 个独立推理进程 + 内部 Batching）。

#### 启动参数与优雅停机

生产环境不要用 `uvicorn app:app --reload`（`--reload` 会监控文件，也有性能损耗）。用多进程托管并开启资源限制：

```bash
gunicorn my_ml_service.serving.app:app \
  --worker-class uvicorn.workers.UvicornWorker \
  --workers 2 \
  --bind 0.0.0.0:8000 \
  --timeout 60 \
  --graceful-timeout 30
```

## 一个 FastAPI 服务的最小骨架：分层、校验、中间件与错误处理

上一组文章讲了 `async def` 和 `def` 的区别、`lifespan` 里该放什么（见 Python 并发模型与 FastAPI 生产避坑）。这篇搭一个骨架：一个 200 行的服务该分成哪几层、请求从进来那一刻到写回响应都经过什么。

### 目录与分层

```text
app/
├── main.py              # FastAPI 实例、装载路由、lifespan
├── deps.py              # FastAPI 依赖：get_session、get_current_user
├── schemas.py           # 请求/响应模型（pydantic）
├── errors.py            # 业务异常 + 异常处理器
├── routers/
│   └── jobs.py          # HTTP 层：参数、状态码、调用 service
├── services/
│   └── jobs.py          # 业务逻辑：事务边界、编排 DB 和队列
└── repos/
    └── jobs.py          # 数据访问：SQL / ORM 查询
```

| 层 | 只做 | 不做 |
|---|---|---|
| router | 读请求参数、校验权限、返回状态码、调 service | 写 SQL、写业务分支 |
| service | 业务规则、事务边界、调用 repo 和外部依赖 | 直接碰 `Request`/`Response` |
| repo | 单表或一组查询，返回 ORM 对象或简单结构 | 拼业务逻辑 |
| schema | 字段校验与序列化 | 任何业务 |

分层的实际好处：接口测试只测 router + service（用假 repo 或临时库）；service 可以脱离 HTTP 复用；查 bug 时知道该翻哪一层。

### 请求与响应模型

用 pydantic 定义输入输出，把能拦的脏数据拦在进业务之前：

```python
# app/schemas.py
from pydantic import BaseModel, ConfigDict, Field


class JobCreate(BaseModel):
    user_id: str = Field(min_length=1, max_length=64)
    request_id: str = Field(min_length=8, max_length=64)   # 幂等键
    payload: dict
    top_k: int = Field(default=5, ge=1, le=50)             # 取值范围在入口卡住


class JobOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)        # 允许直接返回 ORM 对象

    id: int
    status: str
    top_k: int
```

- 校验失败时 FastAPI 自动返回 `422`，不用在业务代码里写 if 判断。
- 响应模型只暴露该给的字段，别把 ORM 对象整个 `JSON` 出去（密码哈希、内部字段）。
- 在接口签名里写 `response_model=JobOut`，字段多了会被裁掉、少了会报错。

### 依赖注入

`Depends` 解决“每个接口都要拿到 session、当前用户、配置”这件事，而且同一请求内会缓存结果：

```python
# app/deps.py
from fastapi import Depends, Header, HTTPException
from sqlalchemy.ext.asyncio import AsyncSession

from app.db import SessionLocal
from app.services.auth import decode_token


async def get_session() -> AsyncSession:
    async with SessionLocal() as session:
        yield session


async def get_current_user(authorization: str = Header(...)) -> CurrentUser:
    if not authorization.startswith("Bearer "):
        raise HTTPException(status_code=401, detail="missing bearer token")
    try:
        return decode_token(authorization.removeprefix("Bearer "))
    except ValueError:
        raise HTTPException(status_code=401, detail="invalid token")
```

```python
# app/routers/jobs.py
from fastapi import APIRouter, Depends, status
from sqlalchemy.ext.asyncio import AsyncSession

from app.deps import CurrentUser, get_current_user, get_session
from app.errors import AppError
from app.schemas import JobCreate, JobOut
from app.services import jobs as job_service

router = APIRouter(prefix="/v1/jobs", tags=["jobs"])


@router.post("", response_model=JobOut, status_code=status.HTTP_202_ACCEPTED)
async def create_job(
    body: JobCreate,
    session: AsyncSession = Depends(get_session),
    user: CurrentUser = Depends(get_current_user),
):
    if body.user_id != user.id:
        raise AppError("FORBIDDEN", "user_id 与登录用户不一致", 403)
    return await job_service.submit(session, body)
```

测试里可以用 `app.dependency_overrides[get_current_user] = lambda: fake_user` 换掉鉴权，不用真的去签 token。依赖里做了 IO 或查询，同一个请求里被多个接口函数用到时也只会执行一次。

### 请求生命周期：三层分工

| 时机 | 放什么 | 例子 |
|---|---|---|
| 进程启动 / 关闭（`lifespan`） | 只做一次的初始化 | 建数据库连接池、HTTP 客户端、加载模型 |
| 每个请求进入（`middleware` 或 `Depends`） | 每请求一份的东西 | 数据库 session、trace_id、计时 |
| 路由函数里 | 这一次业务 | 查库、调下游、拼响应 |

`app/middleware` 的写法（trace_id 贯穿日志与响应头）：

```python
import time
import uuid

from fastapi import FastAPI, Request

app = FastAPI()


@app.middleware("http")
async def trace_and_timing(request: Request, call_next):
    trace_id = request.headers.get("x-trace-id") or uuid.uuid4().hex
    request.state.trace_id = trace_id
    start = time.perf_counter()
    try:
        response = await call_next(request)
    except Exception:
        logger.exception("unhandled error trace_id=%s path=%s", trace_id, request.url.path)
        raise
    elapsed_ms = (time.perf_counter() - start) * 1000
    response.headers["x-trace-id"] = trace_id
    logger.info("trace_id=%s %s %s %.1fms", trace_id, request.method, request.url.path, elapsed_ms)
    return response
```

注意中间件里不能用 `yield` 拿到的依赖（数据库 session 在依赖里，不在中间件里）。

### 统一错误响应

不要让异常裸奔成 `500 Internal Server Error` 的默认页面，也不要每个接口各自拼不同的 JSON 结构。定义一种业务异常和一种响应格式：

```python
# app/errors.py
from fastapi import Request
from fastapi.responses import JSONResponse


class AppError(Exception):
    def __init__(self, code: str, message: str, status_code: int = 400):
        self.code = code
        self.message = message
        self.status_code = status_code


async def app_error_handler(request: Request, exc: AppError) -> JSONResponse:
    trace_id = getattr(request.state, "trace_id", "-")
    return JSONResponse(
        status_code=exc.status_code,
        content={"error": {"code": exc.code, "message": exc.message, "trace_id": trace_id}},
    )


# main.py
app.add_exception_handler(AppError, app_error_handler)
```

```python
# 业务代码里直接抛
raise AppError("JOB_NOT_FOUND", "任务不存在", 404)
```

约定好这三点，前端和调用方会省很多事：错误永远是 `{"error": {"code", "message", "trace_id"}}`；`4xx` 表示调用方的问题（参数、权限、找不到）；`5xx` 才表示服务端出错；日志里用 `trace_id` 能搜到对应那条异常。

### 一个最小可跑的 main.py

```python
# app/main.py（engine 见 [数据库入门](database-and-storage.md) 里的 app/db.py）
from contextlib import asynccontextmanager

from fastapi import FastAPI

from app.db import engine
from app.errors import AppError, app_error_handler
from app.routers import jobs


@asynccontextmanager
async def lifespan(app: FastAPI):
    # 启动：模型/连接池在进程级准备一次
    yield
    # 关闭：释放连接池等资源
    await engine.dispose()


app = FastAPI(title="jobs-api", lifespan=lifespan)
app.add_exception_handler(AppError, app_error_handler)
app.include_router(jobs.router)
```

启动：

```bash
uv run uvicorn app.main:app --host 0.0.0.0 --port 8000
```

## 接口鉴权入门：API Key、JWT 与会话

算法转后端最先碰到的“安全”问题通常只有两个：**这个请求是谁发的**（认证 authentication），**他能改这条数据吗**（授权 authorization）。这篇把最常见的三种方式和一个最小的 FastAPI 写法说清楚。

### 三种方式怎么选

| 方式 | 放在哪 | 适合 | 要注意 |
|---|---|---|---|
| API Key | 请求头，如 `X-API-Key: ...` | 服务之间调用、内部工具、脚本 | 可随时吊销；数据库存哈希而不是明文；定期轮换 |
| Bearer JWT | `Authorization: Bearer <token>` | 用户登录后调接口、微服务间传身份 | 无状态但难吊销，`exp` 设短一点；只签名不加密 |
| Session Cookie | Cookie 里的 `session_id` | 浏览器网页 | 服务端存会话；跨站请求要防 CSRF |

一个服务只选一种会省很多事；需要同时支持用户和机器时，通常是用户走 JWT、服务间走 API Key。

### API Key

发给调用方一串随机字符串（`secrets.token_urlsafe(32)`），调用方每次放在请求头里。

- **只存哈希**：数据库里存 `sha256(key)` 或加盐哈希，明文只在生成时返回一次——数据库泄漏时不会直接把所有 Key 送出去。
- **可以识别前缀**：`sk_live_ab12cd...` 前面的固定前缀用于在库里快速定位，后半段才是校验。
- **不要放在 URL 查询参数里**：URL 会被写进网关日志、浏览器历史和 Referer。
- 校验时用 `hmac.compare_digest` 而不是 `==`，避免时序侧信道；虽然实践中风险不大，但一行的事。

```python
import hashlib
import hmac

from fastapi import Depends, Header, HTTPException


async def get_api_client(x_api_key: str = Header(...)) -> Client:
    key_hash = hashlib.sha256(x_api_key.encode()).hexdigest()
    client = await clients.find_by_hash(key_hash)
    if client is None or not hmac.compare_digest(client.key_hash, key_hash):
        raise HTTPException(status_code=401, detail="invalid api key")
    return client
```

### JWT

JWT 是三段用点连接的字符串：`header.payload.signature`。服务端签发时用一个密钥对前两段做签名，之后每次收到请求只要验签并检查过期时间，不用查库。

```python
import time

import jwt

SECRET = os.environ["JWT_SECRET"]   # 从环境变量/密钥管理取，不要写进代码


def issue_token(user_id: str, ttl_seconds: int = 3600) -> str:
    now = int(time.time())
    payload = {"sub": user_id, "iat": now, "exp": now + ttl_seconds}
    return jwt.encode(payload, SECRET, algorithm="HS256")


def decode_token(token: str) -> CurrentUser:
    try:
        claims = jwt.decode(token, SECRET, algorithms=["HS256"])
    except jwt.PyJWTError as exc:
        raise ValueError(f"invalid token: {exc}") from exc
    return CurrentUser(id=claims["sub"])
```

几个容易踩的点：

- **payload 只是 Base64，不是加密**——任何人都能解出来看，所以不要放手机号、密钥这类敏感内容。
- 签发和验证用同一个算法列表：`algorithms=["HS256"]`，不要把请求里的 `alg` 字段当真（历史上的 `alg: none` 攻击就是这么来的）。
- 给 `exp` 设短过期时间（如 1 小时），配合 refresh token；要立刻踢掉某个人时，只能在服务端维护一张吊销名单，或者干脆用会话方案。
- 多服务共享时，用非对称签名（RS256）：认证服务拿私钥签，其他服务只拿公钥验。
- `SECRET` 必须来自环境变量或密钥管理服务（KMS、K8s Secret），并且不同环境用不同的值。

### 会话（Cookie + Session）

浏览器场景：登录成功后服务端在 Redis 等存储里建一条 `session_id -> user_id`，把 `session_id` 写进 `HttpOnly; Secure; SameSite=Lax` 的 Cookie。好处是踢人简单（删 session 即可）、不暴露 token；代价是要额外存会话，还要防 CSRF。

### 认证和授权不是一回事

验证完 token 只是第一步，还要确认这个人能不能动这条数据：

```python
@router.get("/v1/jobs/{job_id}", response_model=JobOut)
async def get_job(job_id: int, session: AsyncSession = Depends(get_session),
                  user: CurrentUser = Depends(get_current_user)):
    job = await job_service.get(session, job_id)
    if job is None:
        raise AppError("JOB_NOT_FOUND", "任务不存在", 404)
    if job.user_id != user.id:            # 越权检查在服务端做
        raise AppError("FORBIDDEN", "无权访问该任务", 403)
    return job
```

最常见的越权形式是“信任请求体里的 `user_id`”：

```python
# 错误：body.user_id 是调用方自己填的，改成别人的 id 就能读别人数据
# 正确：user_id 一定从 token/会话里取，和请求参数比对或直接覆盖
```

### 服务间调用

- 内网服务之间用 API Key 或 mTLS 就够了；云上有服务账号 / workload identity 更好。
- 如果要在网关外转发敏感回调，可用 HMAC 签名 + 时间戳，防重放（校验 `timestamp` 在 5 分钟内）。

### CORS 是什么

浏览器的同源策略默认禁止页面（`https://web.example.com`）去请求另一个域名的接口（`https://api.example.com`）。CORS 是让服务端在响应里声明“哪些来源可以调用我”：

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://web.example.com"],   # 明确列出，别写成 ["*"]
    allow_credentials=True,
    allow_methods=["GET", "POST"],
    allow_headers=["Authorization", "Content-Type"],
)
```

- `allow_credentials=True` 时不能写 `allow_origins=["*"]`，浏览器会拒绝。
- CORS 只和浏览器有关；脚本、服务之间调用、curl 不涉及 CORS，报 CORS 错就别去改鉴权逻辑。
- 预检请求（OPTIONS）是浏览器发的，网关要放行。

### 常见错误

- token、API Key 写进了日志或错误信息（`logger.info("headers=%s", request.headers)`）。
- 密钥硬编码在代码或示例里，被 Git 历史永久记住。
- 业务接口只看 `body.user_id`，没有校验它和登录用户一致。
- JWT 过期时间设成一年，或者没有 `exp`。
- 把 API Key 放在 URL 里：`GET /v1/jobs?apikey=...`。
- 生产环境和测试环境共用一套密钥，测试环境一泄漏就是生产事故。

---

## 自查

- `async def` 路由里是否还残留 `requests`、`time.sleep`、同步数据库驱动等阻塞调用？
- 模型加载和 HTTP/DB 连接池是否放在 FastAPI `lifespan` 里全局复用，而不是每个请求临时创建？
- `workers` 数量是否按单进程内存/显存占用核算过，确保多进程不会撑爆容器 Limit？
- 是否配置了超时和优雅停机（Graceful Shutdown），发版重启不暴力掐断在途请求？
- 路由函数里有没有写 SQL 或者复杂的 if 分支？有没有把业务逻辑从 router 抽到 service？
- 请求体是否用 pydantic 模型校验（范围、长度、必填），响应是否声明了 `response_model`？
- 依赖（session、当前用户、配置）通过 `Depends` 拿，而不是在函数里现场 new 吗？
- 启动只做一次的事（建连接池、加载模型）放在 `lifespan`，不是放在模块顶层、也不是每个请求里？
- 每个请求有 `trace_id` 吗？日志和错误响应里带上了吗？
- 业务错误是否都走了统一的 `AppError` 和错误响应格式（`{"error": {"code", "message", "trace_id"}}`）？
- 这个接口调用方是谁？走了哪种认证方式（API Key / JWT / Session），文档里写清楚了吗？
- 服务端有没有从 token 里取 `user_id`，而不是信请求体里的 `user_id`？
- Key / JWT_SECRET 是从环境变量或密钥服务读的，还是写死在代码里？
- 日志和错误响应里会不会把 token、API Key 打出来？
- JWT 有没有 `exp`，过期时间是否合理？要踢人时有什么手段？
- 浏览器直连的接口配了 CORS 吗？`allow_origins` 是明确的域名列表吗？
