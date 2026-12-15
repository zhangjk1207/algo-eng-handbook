# 接口鉴权入门：API Key、JWT 与会话

算法转后端最先碰到的“安全”问题通常只有两个：**这个请求是谁发的**（认证 authentication），**他能改这条数据吗**（授权 authorization）。这篇把最常见的三种方式和一个最小的 FastAPI 写法说清楚。

## 三种方式怎么选

| 方式 | 放在哪 | 适合 | 要注意 |
|---|---|---|---|
| API Key | 请求头，如 `X-API-Key: ...` | 服务之间调用、内部工具、脚本 | 可随时吊销；数据库存哈希而不是明文；定期轮换 |
| Bearer JWT | `Authorization: Bearer <token>` | 用户登录后调接口、微服务间传身份 | 无状态但难吊销，`exp` 设短一点；只签名不加密 |
| Session Cookie | Cookie 里的 `session_id` | 浏览器网页 | 服务端存会话；跨站请求要防 CSRF |

一个服务只选一种会省很多事；需要同时支持用户和机器时，通常是用户走 JWT、服务间走 API Key。

## API Key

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

## JWT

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

## 会话（Cookie + Session）

浏览器场景：登录成功后服务端在 Redis 等存储里建一条 `session_id -> user_id`，把 `session_id` 写进 `HttpOnly; Secure; SameSite=Lax` 的 Cookie。好处是踢人简单（删 session 即可）、不暴露 token；代价是要额外存会话，还要防 CSRF。

## 认证和授权不是一回事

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

## 服务间调用

- 内网服务之间用 API Key 或 mTLS 就够了；云上有服务账号 / workload identity 更好。
- 如果要在网关外转发敏感回调，可用 HMAC 签名 + 时间戳，防重放（校验 `timestamp` 在 5 分钟内）。

## CORS 是什么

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

## 常见错误

- token、API Key 写进了日志或错误信息（`logger.info("headers=%s", request.headers)`）。
- 密钥硬编码在代码或示例里，被 Git 历史永久记住。
- 业务接口只看 `body.user_id`，没有校验它和登录用户一致。
- JWT 过期时间设成一年，或者没有 `exp`。
- 把 API Key 放在 URL 里：`GET /v1/jobs?apikey=...`。
- 生产环境和测试环境共用一套密钥，测试环境一泄漏就是生产事故。

---

## 自查

- 这个接口调用方是谁？走了哪种认证方式（API Key / JWT / Session），文档里写清楚了吗？
- 服务端有没有从 token 里取 `user_id`，而不是信请求体里的 `user_id`？
- Key / JWT_SECRET 是从环境变量或密钥服务读的，还是写死在代码里？
- 日志和错误响应里会不会把 token、API Key 打出来？
- JWT 有没有 `exp`，过期时间是否合理？要踢人时有什么手段？
- 浏览器直连的接口配了 CORS 吗？`allow_origins` 是明确的域名列表吗？
