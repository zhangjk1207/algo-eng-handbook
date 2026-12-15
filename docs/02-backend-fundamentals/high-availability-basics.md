# 高可用基础：负载均衡、限流熔断与压测指标

## 三个常见盲区

1. **只看平均耗时，不看尾延迟（P99）**：汇报说“模型平均耗时 35ms”，但线上 1% 的长文本或冷启动请求要跑 8 秒；微服务串联调用时，一次页面渲染要调 5 个下游，用户遇到卡顿的概率会被放大。
2. **上线前不做压测，靠感觉估机器数**：单条请求跑通就以为能扛住业务流量，一到早上 9 点高峰期，并发上来就内存溢出、排队积压。
3. **没有限流和降级兜底**：某个非核心的推荐/LLM 总结模块挂了，把整个主站交易或对话接口拖垮；或者一个异常客户端刷接口，把 GPU 卡全占满。

---

## 单点会坏、流量会爆，系统要能活下来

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

### 四个要对齐的性能指标

1. QPS / RPS（Queries / Requests Per Second）：系统每秒能处理的请求数。
2. RT / Latency（P50 / P95 / P99）：把请求耗时从小到大排，第 99% 位置的耗时是 P99。工程上优先看 P95 和 P99，而不是平均值。
3. 并发数（Concurrency）与 Little 定律：$\text{并发数} \approx \text{QPS} \times \text{平均耗时（秒）}$。比如 QPS=100、耗时 0.5s，系统内同时在跑的请求有 50 个；若阻塞使耗时变成 5s，并发就会涨到 500，把资源吃满。
4. SLA / 可用性：`99.9%`（三个 9）意味着全年不可用时间少于 8.76 小时，`99.99%` 少于 52.6 分钟。

---

## 网关、限流与压测

### 负载均衡与健康检查

不要在网关里把所有节点写死。给服务暴露两个端点：

- `GET /healthz`（Liveness 存活探针）：进程是否活着（没死锁）。
- `GET /readyz`（Readiness 就绪探针）：模型权重是否加载完、Redis/DB 是否连通。只有 `/readyz` 返回 `200` 时负载均衡才把流量切进来，可以避免启动加载大模型期间出现 502。

### 限流、熔断与降级

- 限流（Rate Limiting）：防止突发流量或单个租户打垮集群。常用令牌桶（Token Bucket，允许适度突发）或滑动窗口（Sliding Window，平滑计数）。超限直接返回 `429 Too Many Requests` 和 `Retry-After` 头。
- 熔断（Circuit Breaker）：下游连续报错或超时比例超过阈值（如 10 秒内失败率 > 50%）时熔断器跳开，接下来 30 秒直接走降级逻辑、不再打向濒死的下游，给下游留出恢复时间，之后放少量探测流量试探是否半开恢复。
- 降级（Graceful Degradation）：保主流程、舍弃锦上添花的部分——精排挂了退回粗排/规则打分，个性化推荐挂了返回热门榜单缓存，大模型总结超时返回原文摘要。

### 上线前用 Locust 压测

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

- 服务是否提供了真正检查“模型加载完毕 + 核心依赖就绪”的 `/readyz` 探针，而不只是返回一个空壳 200？
- 核心算法接口是否明确了可接受的 P99 延迟和兜底降级方案（超时后返回什么不报错）？
- 外部调用方和高消耗的大模型接口，有没有按用户/租户维度做限流？
- 重大版本上线前，是否用贴近真实长度分布的样本压过测，测出过单机安全 QPS 拐点？
