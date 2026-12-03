# HTTP / REST、gRPC 与流式接口（SSE / WebSocket）

## 算法同学常见踩坑

1. **接口全部返回 `200 OK`**：哪怕模型报错、参数缺字段、权限不对，HTTP 状态码也永远给 200，只在 JSON 里塞一个 `{"code": -1}`，导致网关和监控完全统计不到真实错误率。
2. **调下游永远不设超时（Timeout）**：用 `requests.post(url)` 或 `httpx` 不传 `timeout`，下游卡死时当前服务的线程/协程全部永久挂起，最终雪崩。
3. **LLM 流式输出乱选协议**：简单单向吐 Token 硬上复杂的双向 WebSocket，或者反向代理没关缓冲导致前端还是等完 10 秒才一次性收到全部内容。

---

## 核心原理与心智模型

接口协议选择本质上是在**易调试性、传输性能、实时双工能力**之间做权衡：

| 协议 | 序列化与传输 | 典型适用场景 | 优缺点 |
|---|---|---|---|
| **HTTP/REST + JSON** | 文本 JSON，HTTP/1.1 或 HTTP/2 | 对外业务 API、管理后台、低频/常规算法接口 | **通用性最好**、浏览器和 `curl` 直接调试；传输冗余略高 |
| **gRPC + Protobuf** | 二进制 Protobuf，基于 HTTP/2 多路复用 | 内部微服务高频 RPC、特征服务/推理引擎（Triton）间通信 | **性能高、强类型契约**、支持双向流；调试不如 JSON 直观 |
| **SSE（Server-Sent Events）** | 标准 HTTP 长连接、`text/event-stream` | **大模型对话打字机流式输出**、服务端单向进度推送 | 协议极简、天然走 HTTP 网关、自带断线重连；仅支持服务端向客户端单向推 |
| **WebSocket** | 升级为全双工长连接帧协议 | 实时语音/视频流、协同编辑、高频双向交互 | 双向低延迟；有状态连接对负载均衡、重连和扩容复杂度更高 |

---

## 生产最佳实践与示例

### 1. RESTful API 设计的 5 条硬标准

- **语义化状态码**：`200` 成功、`400/422` 参数校验失败（客户端问题，别重试）、`401/403` 认证鉴权失败、`429` 触发限流、`500/502/503/504` 服务端故障/超时。
- **所有请求必设超时，且区分连接超时与读取超时**：例如 `timeout=httpx.Timeout(connect=2.0, read=15.0, write=5.0, pool=2.0)`。
- **重试只对幂等请求与瞬态错误生效**：只对 `502/503/504` 或网络超时做**带随机抖动的指数退避重试（Exponential Backoff + Jitter）**；写操作（扣费、生成任务）必须带 `Idempotency-Key` 幂等键防重复执行。
- **契约先行与版本控制**：路径带版本号（`/v1/rank`），只增量加可选字段，不随意改或删已有字段类型。

### 2. Python 生产级重试客户端与 FastAPI SSE 流式接口

```python
import asyncio
import json
from collections.abc import AsyncGenerator
from fastapi import FastAPI
from fastapi.responses import StreamingResponse

app = FastAPI()


async def fake_llm_stream(prompt: str) -> AsyncGenerator[str, None]:
    tokens = ["正在", "分析", f"「{prompt}」", "...", "完成。"]
    for tok in tokens:
        await asyncio.sleep(0.1)
        yield f"data: {json.dumps({'token': tok}, ensure_ascii=False)}\n\n"
    yield "data: [DONE]\n\n"


@app.post("/v1/chat/stream")
async def chat_stream(prompt: str) -> StreamingResponse:
    return StreamingResponse(
        fake_llm_stream(prompt),
        media_type="text/event-stream",
        headers={
            "Cache-Control": "no-cache",
            "X-Accel-Buffering": "no",  # 关键：关闭 Nginx 代理缓冲，否则不会逐字实时吐出
        },
    )
```

### 3. 什么时候该从 REST 切换到 gRPC？

当你的算法服务位于核心调用链内网深处（例如搜索/推荐每次请求要拉取上千个候选商品的 Embedding 或实时打分），JSON 序列化和 HTTP/1.1 建连开销占到了总耗时 20% 以上时，改用 gRPC（如对接 Triton Inference Server 或 Go/Rust 上游网关）能显著降 CPU 和尾延迟。否则外部接口保持 REST + OpenAPI 文档即可。

---

## 避坑 Checklist

- [ ] 所有对外暴露的 HTTP 接口是否正确区分 `4xx`（调用方问题）与 `5xx`（服务端问题）状态码？
- [ ] 代码中每一次调用外部 HTTP / gRPC / 数据库服务是否都显式配置了合理 Timeout？
- [ ] 需要重试的外部调用是否实现了指数退避 + Jitter，且确认上游/下游具备幂等保护？
- [ ] SSE 流式接口响应头是否带了 `Cache-Control: no-cache` 和 `X-Accel-Buffering: no`？
