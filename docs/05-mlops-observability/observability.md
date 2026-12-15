# 可观测性三支柱：Metrics、Logs、Tracing 与告警设计

## 三个常见问题

1. **只靠“等业务方或用户反馈慢了/报错了”才知道出事**：线上接口早就在大量返回 `500` 或 `CUDA OOM`，算法团队因为没有大盘和告警完全不知情。
2. **日志、指标、链路各自为战，告警噪音太多**：告警群每天响 300 条“CPU 短暂超过 70%”的假警报，一周后全员把群静音，真挂了反而没人看。
3. **LLM / Agent 应用完全是个黑盒**：一次问答经过“改写 → 检索 → 重排 → 大模型生成 → 工具调用”耗时 8 秒，不知道时间花在了哪一步。

---

## 三支柱与黄金四信号

可观测性（Observability）由三大支柱协同工作，各自回答不同的排障问题：

```mermaid
flowchart LR
    M["Metrics 指标<br/>(Prometheus + Grafana)<br/>回答：现在是不是坏了？有多严重？"] --> T["Tracing 链路追踪<br/>(OpenTelemetry)<br/>回答：慢在哪个下游或哪个 Span？"]
    T --> L["Logs 结构化日志<br/>(Loki / ELK + trace_id)<br/>回答：当时报错上下文是什么？"]
```

### 黄金四信号 + 算法/LLM 指标

| 维度 | 通用服务端核心指标 | 算法 / 大模型专属指标 |
|---|---|---|
| Traffic（流量） | QPS / RPS | Token 吞吐率（Input/Output Tokens/s）、请求队列长度 |
| Errors（错误） | `5xx` 错误率、`429` 限流率 | 空结果率 / 兜底降级率（Fallback Rate）、JSON 解析失败率、Tool Call 失败率 |
| Latency（延迟） | P50 / P95 / P99 响应时间 | TTFT（首 Token 延迟）、TPOT（每 Token 平均生成耗时）、各阶段拆分耗时 |
| Saturation（饱和度） | CPU / 内存 / 连接池使用率 | GPU 显存占用、KV Cache 使用率、Inference Queue 排队深度 |

---

## 指标、链路与告警

### 用 Prometheus + OpenTelemetry 暴露指标

不要在 Metric Label 里塞 `user_id`、`request_id` 这类高基数（High Cardinality）值，会把 Prometheus 时序数据库撑爆。Label 只放有限枚举值（如 `model_version`、`route`、`status_code`）。

```python
# 示例：在 FastAPI 中定义关键业务与模型指标
from prometheus_client import Counter, Histogram

INFER_REQUESTS = Counter(
    "ml_infer_requests_total",
    "Total inference requests",
    labelnames=["model_version", "status", "is_fallback"],
)

INFER_LATENCY = Histogram(
    "ml_infer_duration_seconds",
    "Model inference latency in seconds",
    labelnames=["model_version"],
    buckets=[0.02, 0.05, 0.1, 0.25, 0.5, 1.0, 2.5, 5.0],
)
```

多步 RAG / Agent 流水线接入 OpenTelemetry（OTel）或 Langfuse / Phoenix 这类 LLM 观测平台：入口生成一个 `trace_id`，把 `query_rewrite`、`vector_search`、`rerank`、`llm_generate` 包成一个个子 Span，从瀑布图上能看出是向量库慢还是大模型首字卡住。

### 告警怎么配才不变成“狼来了”

一条原则：只对影响用户的症状直接发 Pager 强告警（Page），对潜在隐患发低优工单或每日摘要（Ticket）。

| 告警级别 | 触发条件示例 | 响应动作 |
|---|---|---|
| P1 强告警（@值班人立刻处理） | `5xx` 错误率连续 3 分钟 > 1%；降级率 > 10%；P99 延迟超 SLA 2 倍；推理服务可用副本为 0 | 立刻止血回滚，查看大盘和关联日志 |
| P2 预警（群通知当天处理） | GPU 显存长期 > 90%；KV Cache 频繁抢占；数据质量检查波动超 20% | 当天扩容或排查隐患，防止演变成故障 |
| 不配直接告警 | 单台机器 CPU 瞬间抖动到 85%，持续 10 秒 | 自动忽略，只在大盘保留曲线供事后分析 |

---

## 自查

- 所有在线服务是否都接出了核心大盘，能同时看到 QPS、P95/P99、错误率、降级率四条主曲线？
- Prometheus Metric 的 `label` 里是否避免了 `user_id`、`trace_id` 这类无限基数字段？
- 复杂链路（检索 + 精排 + 生成）是否全程透传了 `trace_id`，能从大盘抖动点直接跳到异常日志？
- 告警规则是否配了持续时间窗口（如 `for: 3m`）和恢复通知，避免“一秒抖动就狂响”的假警报？
