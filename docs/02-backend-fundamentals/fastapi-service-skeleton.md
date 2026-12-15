# 一个 FastAPI 服务的最小骨架：分层、校验、中间件与错误处理

上一组文章讲了 `async def` 和 `def` 的区别、`lifespan` 里该放什么（见 [Python 并发模型与 FastAPI 生产避坑](python-concurrency-fastapi.md)）。这篇搭一个骨架：一个 200 行的服务该分成哪几层、请求从进来那一刻到写回响应都经过什么。

## 目录与分层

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

## 请求与响应模型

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

## 依赖注入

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

## 请求生命周期：三层分工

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

## 统一错误响应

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

## 一个最小可跑的 main.py

```python
# app/main.py（engine 见 [数据库入门](database-basics.md) 里的 app/db.py）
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

---

## 自查

- 路由函数里有没有写 SQL 或者复杂的 if 分支？有没有把业务逻辑从 router 抽到 service？
- 请求体是否用 pydantic 模型校验（范围、长度、必填），响应是否声明了 `response_model`？
- 依赖（session、当前用户、配置）通过 `Depends` 拿，而不是在函数里现场 new 吗？
- 启动只做一次的事（建连接池、加载模型）放在 `lifespan`，不是放在模块顶层、也不是每个请求里？
- 每个请求有 `trace_id` 吗？日志和错误响应里带上了吗？
- 业务错误是否都走了统一的 `AppError` 和错误响应格式（`{"error": {"code", "message", "trace_id"}}`）？
