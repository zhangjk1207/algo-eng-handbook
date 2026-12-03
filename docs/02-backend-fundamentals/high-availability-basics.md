# 高可用基础：负载均衡、限流熔断与压测指标

## 算法同学常见踩坑

1. **只看平均耗时（Mean Latency），不看尾延迟（P99）**：汇报说“模型平均耗时 35ms”，结果线上 1% 的长文本/冷启动请求要跑 8 秒；在微服务串联调用下，只要一次页面渲染调了 5 个下游，用户遇到慢卡顿的概率就会指数放大。
2. **上线前不做压测，靠感觉估机器数**：单条请求跑通就以为能扛住业务流量，一到早上 9 点高峰期，并发一上来内存溢出、排队雪崩。
3. **没有限流和降级兜底**：某个非核心推荐/LLM 总结模块挂了，直接把整个主站交易/对话接口拖死；或者一个异常客户端刷接口把全部 GPU 卡占满。

---

## 核心原理与心智模型

高可用不是指“代码永远不出错”，而是**“单点会坏、流量会爆的前提下，整个系统还能体面地活下来”**。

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

### 必须对齐的 4 个核心性能指标

1. **QPS / RPS（Queries / Requests Per Second）**：系统每秒能处理的请求数（吞吐能力）。
2. **RT / Latency（P50 / P95 / P99）**：把所有请求耗时从小到大排序，第 99% 位置的耗时就是 **P99**。工程上永远优先盯 P95 和 P99，而非平均值。
3. **并发数（Concurrency）与 Little 定律**：$\text{并发数} \approx \text{QPS} \times \text{平均耗时（秒）}$。比如接口 QPS=100、耗时 0.5s，系统内同时在跑的请求就有 50 个；如果突发阻塞耗时变成 5s，瞬间并发就会暴涨到 500 从而耗尽资源。
4. **SLA / 可用性“几个 9”**：`99.9%`（三个 9）意味全年不可用时间必须少于 **8.76 小时**；`99.99%` 少于 **52.6 分钟**。

---

## 生产最佳实践与示例

### 1. 网关负载均衡与健康检查（Health Check）

不要在网关里把所有节点写死。给服务暴露两个端点：
- **`GET /healthz`（Liveness 存活探针）**：进程是否还活着（没死锁）。
- **`GET /readyz`（Readiness 就绪探针）**：**模型权重是否已加载完毕、Redis/DB 是否连通**。只有 `/readyz` 返回 `200` 时，负载均衡才把流量切进来——完美消除启动期间加载大模型导致的 502 报错！

### 2. 限流、熔断与降级三板斧

- **限流（Rate Limiting）**：防止突发流量或单个租户打垮集群。常见算法为**令牌桶（Token Bucket，允许适度突发）**或**滑动窗口（Sliding Window，平滑精确计数）**。超限直接返回 `429 Too Many Requests` + `Retry-After` 头。
- **熔断（Circuit Breaker）**：当下游模型服务连续报错或超时比例超过阈值（如 10 秒内失败率 > 50%），熔断器跳开，接下来 30 秒直接走降级逻辑不再发请求给濒死的下游，给下游留出恢复喘息时间，随后放少量探测流量试探半开恢复。
- **降级（Graceful Degradation）**：核心思想是 **“保主流程、舍弃锦上添花”**——精排挂了退回粗排/规则打分，个性化推荐挂了返回热门榜单缓存，大模型总结超时返回原文摘要。

### 3. 上线前如何用 Locust 跑一次靠谱的压测？

压测**绝不能只拿一条相同输入一直发**（会命中各种缓存导致结果失真），应使用贴近线上长度分布的多样化样本，并同时观察 **QPS 拐点、P99 延迟、错误率和 GPU/CPU 利用率**：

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

看到 **随着并发增加，QPS 不再上涨（触顶）而 P99 延迟开始陡增** 的位置，就是当前单副本的安全上限。线上按峰值的 **2–3 倍冗余** 或配合弹性扩缩容来规划容量。

---

## 避坑 Checklist

- [ ] 服务是否提供了真正检查“模型加载完毕 + 核心依赖就绪”的 `/readyz` 探针，而不仅仅是返回一个空壳 200？
- [ ] 对核心算法接口是否明确了最大可接受的 P99 延迟和兜底降级方案（超时后返回什么不报错）？
- [ ] 是否对外部调用方或高消耗大模型接口设置了按用户/租户维度的限流保护？
- [ ] 重大版本上线前，是否用贴近真实长度分布的样本做过压测，测出了单机安全 QPS 拐点？
