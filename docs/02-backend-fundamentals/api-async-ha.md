# 接口协议、消息队列与高可用

## HTTP / REST、gRPC 与流式接口（SSE / WebSocket）

### 三种常见写法

1. **接口全部返回 `200 OK`**：哪怕模型报错、参数缺字段、权限不对，HTTP 状态码也永远给 200，只在 JSON 里塞一个 `{"code": -1}`，网关和监控就统计不到真实错误率。
2. **调下游永远不设超时（Timeout）**：用 `requests.post(url)` 或 `httpx` 不传 `timeout`，下游卡死时当前服务的线程/协程全部挂起，最后雪崩。
3. **LLM 流式输出乱选协议**：单向吐 Token 的场景硬上双向 WebSocket；或者反向代理没关缓冲，前端还是等完 10 秒才一次性收到全部内容。

---

### 四种协议的取舍

接口协议选择本质是在易调试性、传输性能、实时双工能力之间做权衡：

| 协议 | 序列化与传输 | 典型适用场景 | 优缺点 |
|---|---|---|---|
| HTTP/REST + JSON | 文本 JSON，HTTP/1.1 或 HTTP/2 | 对外业务 API、管理后台、低频/常规算法接口 | 通用性最好，浏览器和 `curl` 能直接调试；传输冗余略高 |
| gRPC + Protobuf | 二进制 Protobuf，基于 HTTP/2 多路复用 | 内部微服务高频 RPC、特征服务/推理引擎（Triton）间通信 | 性能高、强类型契约、支持双向流；调试不如 JSON 直观 |
| SSE（Server-Sent Events） | 标准 HTTP 长连接、`text/event-stream` | 大模型对话打字机流式输出、服务端单向进度推送 | 协议简单、天然走 HTTP 网关、自带断线重连；只支持服务端向客户端单向推 |
| WebSocket | 升级为全双工长连接帧协议 | 实时语音/视频流、协同编辑、高频双向交互 | 双向低延迟；有状态连接对负载均衡、重连和扩容的复杂度更高 |

---

### REST 规范、SSE 示例与 gRPC 时机

#### RESTful API 的五条约定

- 语义化状态码：`200` 成功、`400/422` 参数校验失败（客户端问题，别重试）、`401/403` 认证鉴权失败、`429` 触发限流、`500/502/503/504` 服务端故障或超时。
- 请求都设超时，并区分连接超时与读取超时：例如 `timeout=httpx.Timeout(connect=2.0, read=15.0, write=5.0, pool=2.0)`。
- 重试只对幂等请求和瞬态错误生效：只对 `502/503/504` 或网络超时做带随机抖动的指数退避重试（Exponential Backoff + Jitter）；写操作（扣费、生成任务）必须带 `Idempotency-Key` 幂等键，防重复执行。
- 契约先行、版本控制：路径带版本号（`/v1/rank`），只增量加可选字段，不随意改已有字段的类型或删字段。

#### FastAPI 的 SSE 流式接口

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

#### 什么时候切到 gRPC

当算法服务位于核心调用链的内网深处（例如搜索/推荐每次请求要拉上千个候选商品的 Embedding 或实时打分），JSON 序列化和 HTTP/1.1 建连开销占到总耗时 20% 以上时，改用 gRPC（如对接 Triton Inference Server，或 Go/Rust 上游网关）能降低 CPU 和尾延迟。外部接口保持 REST + OpenAPI 文档即可。

## 消息队列、异步任务与消费幂等

### 三种常见写法

1. **把耗时 30 秒的重模型任务放在同步 HTTP 请求里**：用户点完按钮页面转圈 30 秒，网关 10 秒就报 `504 Gateway Timeout` 断开，用户反复重试，后台同时跑了 5 遍重推理把 GPU 占满。
2. **消费消息不防重复（无幂等性）**：队列因为网络抖动重投了一次同一条任务，消费端直接重跑，往数据库重复插两条结果记录。
3. **异常消息无限重试堵住队列（毒丸消息）**：遇到一条格式坏掉的数据，Consumer 报错后直接 Nack 放回队头，同一条坏消息每秒重试上万次，正常消息全被堵住。

---

### 同步转异步，队列削峰

遇到慢任务（> 1~2 秒）、突发流量尖峰或者需要通知多个下游的场景，做法是同步转异步、用队列削峰填谷：

```mermaid
flowchart LR
    Client["调用方"] -- "1. 提交任务(秒回 job_id)" --> API["FastAPI 网关"]
    API -- "2. 写入待处理状态 + 入队" --> MQ["消息队列 / 任务队列<br/>(Kafka / RabbitMQ / Redis)"]
    API -- "3. 202 Accepted + job_id" --> Client
    MQ --> Worker["GPU / 算法 Worker 集群<br/>(按消费能力匀速拉取)"]
    Worker -- "4. 失败超限转入" --> DLQ["死信队列 DLQ<br/>(人工/脚本排查)"]
    Worker -- "5. 写回结果/状态" --> DB["DB / S3 + Webhook回调"]
```

#### 常见异步组件的选型

| 组件 | 定位 | 典型使用场景 |
|---|---|---|
| Redis / Celery / ARQ | 轻量任务队列 | 中小规模异步推理任务（视频抽帧、文档解析、批量打分），上手快 |
| RabbitMQ | 通用可靠消息中间件 | 需要灵活路由、延迟队列、明确 ACK/死信队列的业务解耦 |
| Apache Kafka | 高吞吐分布式事件流 | 百万级埋点日志、用户行为事件流、需要多组消费和历史消息回溯（配合 Flink/数仓） |
| Temporal | 持久化工作流引擎 | 长时间运行、多步骤编排的复杂 Agent 或训练流水线，进程崩溃可断点续跑 |

---

### 任务接口、幂等消费与背压

#### 异步任务接口的三步

1. 提交任务：`POST /v1/jobs/ocr` 立即写入任务表（状态 `PENDING`）并入队，秒回 `202 Accepted` 和 `job_id`。
2. 状态查询或回调：提供 `GET /v1/jobs/{job_id}` 让前端轮询，或者任务完成后回调调用方的 Webhook URL。
3. 带心跳与超时：长任务允许设置 `max_retries` 和执行超时，避免 Worker 崩溃后任务永远卡在 `RUNNING`。

#### 消费端：至少一次投递 + 幂等 + 死信队列

分布式队列很难零成本做到严格的“恰好一次（Exactly-Once）”，通行做法是“至少一次投递（At-Least-Once） + 消费端幂等（Idempotent）”：

```python
# 示例：基于数据库唯一键或状态机实现幂等消费
def process_embedding_task(db, vector_db, event: dict) -> None:
    job_id = event["job_id"]
    doc_version = event["doc_version"]

    # 1) 幂等检查：若该版本的 job 已处理完成，直接 ACK 跳过
    job = db.get_job(job_id)
    if job and job.status == "SUCCEEDED" and job.doc_version == doc_version:
        return

    # 2) 原子抢占状态：防止两个 Worker 同时消费同一条重投消息
    claimed = db.compare_and_set_status(job_id, expected="PENDING", target="RUNNING")
    if not claimed:
        return

    try:
        vectors = compute_embeddings(event["chunks"])
        # Upsert 按固定 doc_id 覆盖写入，保证重试不产生重复向量
        vector_db.upsert(ids=event["chunk_ids"], vectors=vectors)
        db.mark_succeeded(job_id, doc_version=doc_version)
    except ValueError as err:
        # 3) 不可恢复的数据格式错误（毒丸消息）：标记失败并投递 DLQ，不要无限重试
        db.mark_failed(job_id, reason=str(err))
        send_to_dlq(event, reason=str(err))
```

#### 背压与优雅下线

上游突然涌入 10 万条请求时，队列先把请求接在磁盘/内存里，GPU Worker 按自己的 `prefetch_count = 1~4` 匀速拉取处理，不会被直接冲垮。另外，发版重启 Worker 时先停止拉取新消息，等手头正在跑的那条任务做完并 ACK 后再退出进程。

## 高可用基础：负载均衡、限流熔断与压测指标

### 三个常见盲区

1. **只看平均耗时，不看尾延迟（P99）**：汇报说“模型平均耗时 35ms”，但线上 1% 的长文本或冷启动请求要跑 8 秒；微服务串联调用时，一次页面渲染要调 5 个下游，用户遇到卡顿的概率会被放大。
2. **上线前不做压测，靠感觉估机器数**：单条请求跑通就以为能扛住业务流量，一到早上 9 点高峰期，并发上来就内存溢出、排队积压。
3. **没有限流和降级兜底**：某个非核心的推荐/LLM 总结模块挂了，把整个主站交易或对话接口拖垮；或者一个异常客户端刷接口，把 GPU 卡全占满。

---

### 单点会坏、流量会爆，系统要能活下来

高可用不是“代码永远不出错”，而是单点会坏、流量会爆的前提下，整个系统还能继续服务。

```mermaid
flowchart LR
    User["用户请求"] --> LB["负载均衡 / 网关<br/>(Nginx / Envoy)"]
    LB --> RL{"限流器<br/>(令牌桶/滑动窗口)"}
    RL -- "超额快速拒绝 429" --> Reject["Fast Fail 保护系统"]
    RL -- "正常放行" --> Svc["业务服务"]
    Svc --> CB{"熔断器<br/>(失败率过高断开)"}
    CB -- "正常" --> Model["模型推理服务"]
    CB -- "熔断打开" --> Fallback["降级兜底<br/>(热榜/规则/缓存)"]
```

#### 四个要对齐的性能指标

1. QPS / RPS（Queries / Requests Per Second）：系统每秒能处理的请求数。
2. RT / Latency（P50 / P95 / P99）：把请求耗时从小到大排，第 99% 位置的耗时是 P99。工程上优先看 P95 和 P99，而不是平均值。
3. 并发数（Concurrency）与 Little 定律：$\text{并发数} \approx \text{QPS} \times \text{平均耗时（秒）}$。比如 QPS=100、耗时 0.5s，系统内同时在跑的请求有 50 个；若阻塞使耗时变成 5s，并发就会涨到 500，把资源吃满。
4. SLA / 可用性：`99.9%`（三个 9）意味着全年不可用时间少于 8.76 小时，`99.99%` 少于 52.6 分钟。

---

### 网关、限流与压测

#### 负载均衡与健康检查

不要在网关里把所有节点写死。给服务暴露两个端点：

- `GET /healthz`（Liveness 存活探针）：进程是否活着（没死锁）。
- `GET /readyz`（Readiness 就绪探针）：模型权重是否加载完、Redis/DB 是否连通。只有 `/readyz` 返回 `200` 时负载均衡才把流量切进来，可以避免启动加载大模型期间出现 502。

#### 限流、熔断与降级

- 限流（Rate Limiting）：防止突发流量或单个租户打垮集群。常用令牌桶（Token Bucket，允许适度突发）或滑动窗口（Sliding Window，平滑计数）。超限直接返回 `429 Too Many Requests` 和 `Retry-After` 头。
- 熔断（Circuit Breaker）：下游连续报错或超时比例超过阈值（如 10 秒内失败率 > 50%）时熔断器跳开，接下来 30 秒直接走降级逻辑、不再打向濒死的下游，给下游留出恢复时间，之后放少量探测流量试探是否半开恢复。
- 降级（Graceful Degradation）：保主流程、舍弃锦上添花的部分——精排挂了退回粗排/规则打分，个性化推荐挂了返回热门榜单缓存，大模型总结超时返回原文摘要。

#### 上线前用 Locust 压测

压测不要只拿一条相同输入一直发（会命中缓存导致结果失真），要用贴近线上长度分布的多样化样本，同时看 QPS 拐点、P99 延迟、错误率和 GPU/CPU 利用率：

```python
# locustfile.py — 启动命令: uv run locust -f locustfile.py --host http://localhost:8000
import random
from locust import HttpUser, task, between

SAMPLE_QUERIES = [
    "如何排查线上容器 OOM 问题",
    "推荐系统粗排和精排特征不一致怎么定位",
    "DuckDB 读取 Parquet 分区表的性能参数",
]


class ModelUser(HttpUser):
    wait_time = between(0.1, 0.5)

    @task
    def predict(self) -> None:
        payload = {"query": random.choice(SAMPLE_QUERIES), "top_k": 5}
        with self.client.post("/v1/rerank", json=payload, timeout=5.0, catch_response=True) as resp:
            if resp.status_code != 200:
                resp.failure(f"unexpected status: {resp.status_code}")
```

随着并发增加，QPS 不再上涨（触顶）而 P99 延迟开始陡增的位置，就是单副本的安全上限。线上按峰值的 2–3 倍冗余，或者配合弹性扩缩容来规划容量。

---

## 自查

- 对外暴露的 HTTP 接口是否区分了 `4xx`（调用方问题）和 `5xx`（服务端问题）状态码？
- 每次调用外部 HTTP / gRPC / 数据库服务时，是否都显式配置了合理的 Timeout？
- 需要重试的外部调用是否实现了指数退避 + Jitter，并确认上下游具备幂等保护？
- SSE 流式接口的响应头是否带了 `Cache-Control: no-cache` 和 `X-Accel-Buffering: no`？
- 预计耗时超过 2 秒的离线分析、文档解析、大批量推理任务，是否已经改成“立即返回 `job_id` + 异步队列处理”？
- 消费端逻辑是否具备幂等性（同一条消息重投 2 次以上，结果不变、不产生脏数据）？
- 是否区分了可重试的瞬态异常（网络抖动）和不可恢复的坏消息（格式错误），并配置了最大重试次数与死信队列（DLQ）？
- 消费服务是否在确认业务落库成功之后才发送 `ACK`（避免先 ACK 后处理失败丢消息）？
- 服务是否提供了真正检查“模型加载完毕 + 核心依赖就绪”的 `/readyz` 探针，而不只是返回一个空壳 200？
- 核心算法接口是否明确了可接受的 P99 延迟和兜底降级方案（超时后返回什么不报错）？
- 外部调用方和高消耗的大模型接口，有没有按用户/租户维度做限流？
- 重大版本上线前，是否用贴近真实长度分布的样本压过测，测出过单机安全 QPS 拐点？
