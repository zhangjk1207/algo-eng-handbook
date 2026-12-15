# 后端接口测试：pytest + TestClient + 临时数据库

[测试、配置管理与结构化日志](testing-logging-config.md) 讲的是算法侧的测试（特征函数、黄金回归集）。接口这一层要测的东西不太一样：HTTP 状态码对不对、参数校验拦没拦住、没登录能不能访问、依赖挂了会不会直接 500。这篇给一个能直接跑起来的最小模板。

## 一个接口至少测这几条

| 用例 | 输入 | 期望 |
|---|---|---|
| 正常路径 | 合法请求体 + 合法 token | `200`/`202`，返回体字段齐全 |
| 参数校验 | 缺字段、超范围、类型错 | `422`，错误信息里指出哪个字段 |
| 未认证 | 不带 `Authorization` | `401` |
| 越权 | 登录用户 A 访问 B 的任务 | `403`（或 `404`，看是否要隐藏存在性） |
| 不存在 | 不存在的 `job_id` | `404` |
| 幂等 | 同一个 `request_id` 发两次 | 同一个 `id`，数据库里只有一条 |
| 依赖失败 | mock 下游抛超时 | `503` 或 `500`，不是 200 也不是挂死 |

## 最小示例：TestClient

```python
# tests/test_jobs_api.py
from fastapi.testclient import TestClient

from app.main import app

client = TestClient(app)


def test_create_job_returns_202():
    resp = client.post(
        "/v1/jobs",
        json={"user_id": "u_1", "request_id": "req-0001", "payload": {"q": "hi"}, "top_k": 5},
        headers={"Authorization": "Bearer test-token"},
    )
    assert resp.status_code == 202
    body = resp.json()
    assert body["status"] == "PENDING"
    assert isinstance(body["id"], int)


def test_missing_field_returns_422():
    resp = client.post("/v1/jobs", json={"user_id": "u_1"})
    assert resp.status_code == 422
```

`TestClient` 会直接调用 ASGI 应用，不用起 uvicorn，也不用真的开网络端口。默认不带 token 的用例记得在测试里覆盖掉鉴权依赖。

## 用 dependency_overrides 换掉依赖

接口里通过 `Depends` 拿到的 session、当前用户，都可以在测试里替换：

```python
import pytest

from app.deps import get_current_user, get_session
from app.main import app


@pytest.fixture(autouse=True)
def fake_user():
    app.dependency_overrides[get_current_user] = lambda: CurrentUser(id="u_1")
    yield
    app.dependency_overrides.pop(get_current_user, None)
```

这样正常路径测的是业务逻辑，鉴权本身单独写 `test_auth.py` 去测（正确 token / 过期 / 缺失 / 用户不匹配）。`app.dependency_overrides.clear()` 一定要放在 fixture 的收尾，否则会影响后面的测试。

## 临时数据库：每个测试从空表开始

用内存 SQLite 最快，而且和外层数据解耦（生产用 PostgreSQL，SQL 写法上避开方言差异即可）：

```python
import pytest
from sqlalchemy.ext.asyncio import async_sessionmaker, create_async_engine
from sqlalchemy.pool import StaticPool

from app.models import Base


@pytest.fixture
async def db_session():
    engine = create_async_engine(
        "sqlite+aiosqlite:///:memory:",
        poolclass=StaticPool,                      # 内存库需要连接复用，否则每个连接都是新库
        connect_args={"check_same_thread": False},
    )
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.create_all)

    maker = async_sessionmaker(engine, expire_on_commit=False)
    async with maker() as session:
        yield session

    await engine.dispose()
```

测试里把 `get_session` 换成这个 session：

```python
@pytest.fixture
async def api_client(db_session):
    app.dependency_overrides[get_session] = lambda: db_session
    async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as c:
        yield c
    app.dependency_overrides.clear()
```

其中 `AsyncClient` 来自 `httpx`：

```python
from httpx import ASGITransport, AsyncClient
```

异步测试需要 `pytest-asyncio`，在 `pyproject.toml` 里加上：

```toml
[tool.pytest.ini_options]
asyncio_mode = "auto"
```

如果接口是纯同步的，直接用 `TestClient` 就不必引入异步夹具；有异步 session 时用 `AsyncClient` 更省心。

## mock 掉外部依赖

测接口时不希望真的连 Redis、真的调模型。`monkeypatch` 可以替换 module 里的函数：

```python
def test_feature_service_timeout_returns_503(api_client, monkeypatch):
    async def boom(*args, **kwargs):
        raise TimeoutError("feature service timeout")

    monkeypatch.setattr("app.services.jobs.fetch_features", boom)

    resp = api_client.post("/v1/jobs", json={...})
    assert resp.status_code == 503
```

- 对外部 HTTP 的调用也可以用 `respx` 拦截 httpx 的请求、返回固定响应。
- 对 Redis 用 `fakeredis`，不必起一个真的 Redis 容器。
- 测“超时 → 降级”时，重点断言的是状态码和返回结构，不是去打真实的网络。

## 断言什么

- **状态码**：`resp.status_code == 202`，别只判断 `resp.ok`。
- **响应体结构**：关键字段存在、类型对；错误响应走统一的 `{"error": {"code", "message", "trace_id"}}`。
- **副作用**：要验证数据库真的写进去了，就再查一次 `db_session`，而不是只看返回值。
- **幂等**：同一个 `request_id` 发两次，第二次的响应和第一次一致，且 `db_session` 里只有一条记录。

## 在 CI 里跑

```bash
uv run pytest -q
uv run pytest -q --cov=app --cov-report=term-missing   # 需要 pytest-cov
```

每次 PR 都跑一遍；接口回归失败时，CI 报错要能直接告诉人“哪个接口、哪条断言挂了”。

---

## 自查

- 每个接口有正常、参数错、未认证、越权、不存在这五类用例吗？幂等接口有重复请求的用例吗？
- 测试里的数据库是临时库还是连了共享的测试库？跑完会不会留下脏数据？
- 鉴权是在正常用例里被 `dependency_overrides` 替换掉的，还是每一条用例都在真的签 token？
- 外部 HTTP、Redis、模型这些依赖，在测试里是被 mock 掉的，还是真的发请求？
- CI 里跑 `pytest` 了吗？PR 里测试失败会挡住合并吗？
