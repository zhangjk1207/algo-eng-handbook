# 测试、配置校验、日志与后端接口测试

## 测试、配置管理与结构化日志

### 三个常见的做法

1. **用“我手动跑过一次”代替自动化测试**：每次改特征或重构推理代码，都要人工找几条样本点运行看结果；稍微没覆盖到某个分支，上线就出现边界崩溃或静默掉点。
2. **用 `except Exception: pass` 吞掉异常，用 `print()` 打日志**：线上出事时日志里没有时间戳、没有请求 ID、没有堆栈，多并发下日志互相交织，没法检索定位。
3. **测试重度依赖外部模型权重或线上数据库**：结果 CI 根本跑不起来，测试形同虚设。

---

### 确定性工程壳和概率性模型核

算法代码不是“因为有随机性就没法测”。把代码拆成确定性工程壳（数据校验、特征变换、后处理、API 协议）和概率性模型核，会发现 80% 的线上故障出在确定性工程层：

| 测试层次 | 测什么 | 执行速度 | 依赖要求 |
|---|---|---|---|
| 单元测试（Unit Test） | 纯函数特征计算、前后处理逻辑、边界值 | 毫秒级 | 无外部依赖（Mock DB/模型） |
| 契约与回归测试（Regression） | 接口输入输出 Schema、固定黄金测试集指标底线 | 秒级 | 轻量测试夹具 / 黄金样本 |
| 集成测试（Integration） | 真实容器、DB/Redis 连接、端到端推理链路 | 分钟级 | `docker compose` 测试环境 |

---

### 测试、异常与日志

#### 用 pytest 写算法测试：Mock + 黄金回归集

```python
# tests/test_features_and_regression.py
import math
import pytest
from unittest.mock import MagicMock
from my_ml_service.features.text import clean_query, build_prompt
from my_ml_service.serving.predictor import Predictor


@pytest.mark.parametrize(
    "raw,expected",
    [
        ("  Hello   World \n", "hello world"),
        ("", ""),
        ("价格：¥199.00", "价格:¥199.00"),
    ],
)
def test_clean_query_edge_cases(raw: str, expected: str) -> None:
    assert clean_query(raw) == expected


def test_predictor_handles_model_timeout_gracefully() -> None:
    # 用 Mock 隔离重型模型或外部 RPC，专注验证工程容错逻辑
    fake_client = MagicMock()
    fake_client.score.side_effect = TimeoutError("inference timeout")

    predictor = Predictor(client=fake_client, fallback_score=0.5)
    result = predictor.predict(user_id="u_123", items=["item_1"])

    assert result.is_fallback is True
    assert math.isclose(result.scores["item_1"], 0.5)
```

模型更新时，建一个 50–200 条、覆盖高频与棘手 Badcase 的黄金回归集（Golden Dataset）：新模型权重导出后，CI 自动对比新旧输出差异，例如关键指标不得低于基线，或核心 Case 不允许出现预期外的翻转。

#### 异常处理与配置校验

- Fail Fast（启动即报错）：配置缺字段、模型文件不存在、连接串格式不对，在进程启动阶段（`lifespan`）直接抛错退出，不要带病启动、等第一条用户流量进来才爆。
- 不吞异常：捕获异常要么能明确降级（并打 `warning/error` 日志 + 计数器加一），要么保留完整上下文重新抛出。

#### 结构化 JSON 日志与 trace_id

线上统一输出单行 JSON 日志，Loki / ELK / 云日志平台可以直接按字段过滤统计：

```python
# src/my_ml_service/logging_conf.py
import contextvars
import json
import logging
from datetime import datetime, timezone

trace_id_var: contextvars.ContextVar[str] = contextvars.ContextVar("trace_id", default="-")


class JsonFormatter(logging.Formatter):
    def format(self, record: logging.LogRecord) -> str:
        payload = {
            "ts": datetime.now(timezone.utc).isoformat(),
            "level": record.levelname,
            "logger": record.name,
            "trace_id": trace_id_var.get(),
            "msg": record.getMessage(),
        }
        if hasattr(record, "extra_fields"):
            payload.update(record.extra_fields)
        if record.exc_info:
            payload["exc"] = self.formatException(record.exc_info)
        return json.dumps(payload, ensure_ascii=False)
```

每次请求在网关或中间件里生成一个 `trace_id` 写入 `contextvars`，这样同一个请求经过“预处理 → 向量检索 → 重排模型 → 异常降级”的所有日志，都能用一条 `trace_id == "xxx"` 串起来。

## 后端接口测试：pytest + TestClient + 临时数据库

测试、配置管理与结构化日志 讲的是算法侧的测试（特征函数、黄金回归集）。接口这一层要测的东西不太一样：HTTP 状态码对不对、参数校验拦没拦住、没登录能不能访问、依赖挂了会不会直接 500。这篇给一个能直接跑起来的最小模板。

### 一个接口至少测这几条

| 用例 | 输入 | 期望 |
|---|---|---|
| 正常路径 | 合法请求体 + 合法 token | `200`/`202`，返回体字段齐全 |
| 参数校验 | 缺字段、超范围、类型错 | `422`，错误信息里指出哪个字段 |
| 未认证 | 不带 `Authorization` | `401` |
| 越权 | 登录用户 A 访问 B 的任务 | `403`（或 `404`，看是否要隐藏存在性） |
| 不存在 | 不存在的 `job_id` | `404` |
| 幂等 | 同一个 `request_id` 发两次 | 同一个 `id`，数据库里只有一条 |
| 依赖失败 | mock 下游抛超时 | `503` 或 `500`，不是 200 也不是挂死 |

### 最小示例：TestClient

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

### 用 dependency_overrides 换掉依赖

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

### 临时数据库：每个测试从空表开始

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

### mock 掉外部依赖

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

### 断言什么

- **状态码**：`resp.status_code == 202`，别只判断 `resp.ok`。
- **响应体结构**：关键字段存在、类型对；错误响应走统一的 `{"error": {"code", "message", "trace_id"}}`。
- **副作用**：要验证数据库真的写进去了，就再查一次 `db_session`，而不是只看返回值。
- **幂等**：同一个 `request_id` 发两次，第二次的响应和第一次一致，且 `db_session` 里只有一条记录。

### 在 CI 里跑

```bash
uv run pytest -q
uv run pytest -q --cov=app --cov-report=term-missing   # 需要 pytest-cov
```

每次 PR 都跑一遍；接口回归失败时，CI 报错要能直接告诉人“哪个接口、哪条断言挂了”。

---

## 自查

- 业务代码里用于调试的 `print()` 是否已经都换成了带级别（INFO/WARNING/ERROR）的结构化日志？
- 每条在线请求日志是否都带着 `trace_id` / `request_id` 以及关键耗时（ms）？
- 特征转换、后处理以及空输入/异常超时路径，是否都有不依赖 GPU 的 `pytest` 用例？
- 日志里是否屏蔽了用户手机号、身份证、Prompt 敏感原文和 API Secret？
- 每个接口有正常、参数错、未认证、越权、不存在这五类用例吗？幂等接口有重复请求的用例吗？
- 测试里的数据库是临时库还是连了共享的测试库？跑完会不会留下脏数据？
- 鉴权是在正常用例里被 `dependency_overrides` 替换掉的，还是每一条用例都在真的签 token？
- 外部 HTTP、Redis、模型这些依赖，在测试里是被 mock 掉的，还是真的发请求？
- CI 里跑 `pytest` 了吗？PR 里测试失败会挡住合并吗？
