# 模型服务化与可观测性

## 模型服务化与推理工程：Batching、量化与显存容量估算

### 三个常见问题

1. **直接用训练框架原生代码 `model.eval()` 单条 `for` 循环跑线上高并发服务**：没有算子融合也没有批处理，一张昂贵的 GPU 卡利用率只有 10%，延迟还很高。
2. **上线前不算显存和 KV Cache 账，盲目开高并发**：模型权重 14GB，以为 24GB 显卡绰绰有余，一上 32 并发长上下文，KV Cache 显存超限直接 OOM。
3. **分不清离线批量推理与在线实时推理**：本来可以半夜跑完存 Redis/ES 的任务，非要挂在高价实时 GPU 实例上。

---

### 吞吐与延迟的平衡

推理工程的核心矛盾是吞吐量（Throughput，省钱）和尾延迟（Latency，体验）之间的平衡。

#### 三种推理架构

| 模式 | 工作方式 | 适用场景 |
|---|---|---|
| 离线批量（Batch Inference） | 定时用 Spark / Ray Data 跑全量用户打分，结果刷入 Redis / 数据库 | 每日推荐召回池、客户流失预测、全库文档离线算 Embedding（成本最低） |
| 常规在线推理（Dynamic Batching） | 服务攒一个很短的窗口（如 5–15ms），把并发的多个小请求自动拼成一个 Batch 送进 GPU（如 Triton / ONNX Runtime） | 图像分类、Embedding、Cross-Encoder Rerank、CTR 深度模型 |
| 大模型在线推理（Continuous Batching） | 按 Iteration（逐 Token 生成步）动态插入和释放已完成的请求，搭配 PagedAttention 消除 KV Cache 显存碎片（如 vLLM / SGLang） | 所有自回归 LLM 对话与生成服务 |

#### Prefill 与 Decode：吞吐差异的来源

```mermaid
flowchart LR
    Req["用户请求 Prompt"] --> Pre["Prefill 首字阶段<br/>(计算密集 Compute-Bound)<br/>决定 TTFT 首Token延迟"]
    Pre --> Dec["Decode 逐字阶段<br/>(访存密集 Memory-Bandwidth-Bound)<br/>决定 TPOT 生成速度与 KV Cache 占用"]
```

- Prefill：并行计算整个输入 Prompt，把算力吃满。长文本时 TTFT 变长，工程上可以开 Chunked Prefill（切块，避免长输入长时间阻塞别人吐字）或 Prefix Caching（复用共享 System Prompt 前缀的 KV Cache）。
- Decode：每吐 1 个 Token 都要把整个模型权重和历史 KV Cache 从显存搬进计算单元，瓶颈在显存带宽和显存容量——这也是 Continuous Batching 和 FP8 / INT4 量化能把吞吐提高几倍的根本原因。

---

### 显存估算、引擎选型与量化

#### 部署前的显存容量估算

部署大模型前用这个公式先口算一遍，防止 OOM（以 BF16 = 2 Bytes / 参数为例）：

1. 权重显存：$\text{参数量(B)} \times \text{每参数字节数}$。例如 7B/8B 模型 BF16 权重 $\approx 14\text{–}16\text{ GB}$；FP8/INT8（1 Byte）$\approx 7\text{–}8\text{ GB}$。
2. 预留框架与激活开销：约 1.5 ~ 3 GB。
3. KV Cache 可用显存 = 单卡总显存（如 80GB） - 权重 - 开销。
4. 单条长请求的 KV Cache 体积（取决于层数、KV Head 数与是否开启 GQA；典型 7B–8B GQA 模型大约每 1k Tokens 占 0.06–0.15 GB，无 GQA 的老模型则到 0.5 GB/1k）。用剩余显存除以单请求所需的 KV Cache，就能估算这台机器同时能扛多少并发上下文。

#### 推理引擎选型

- 传统树模型（XGBoost / LightGBM）：转成 ONNX 或用 `treelite`，单核毫秒级，不需要 GPU。
- 中小深度学习模型（CV / Bert / Embedding / Reranker）：优先导出 ONNX Runtime（GPU）或 TensorRT，配合 Triton Inference Server 开动态 Batching（通常设 `max_queue_delay_microseconds: 5000`）。
- 大语言模型 / 多模态大模型（LLM / VLM）：直接用 vLLM 或 SGLang（提供 OpenAI 兼容 API），不要用原生 HuggingFace `transformers` 的 `model.generate()` 硬扛线上多并发。

```bash
# 使用 vLLM 启动一个带 Prefix Caching 和明确显存上限的生产推理节点
vllm serve /models/Qwen-7B-Instruct \
  --host 0.0.0.0 --port 8000 \
  --tensor-parallel-size 1 \
  --gpu-memory-utilization 0.90 \
  --max-model-len 16384 \
  --enable-prefix-caching
```

#### 量化上线的底线

从 BF16 降到 FP8 / AWQ / GPTQ 通常能省一半显存并提升吞吐，但不要盲信社区基准分——量化后要用自己业务的黄金评测集跑一遍精度回归（数学计算、严格 JSON 格式输出、多语言长尾场景最容易因量化退化）。

## 可观测性三支柱：Metrics、Logs、Tracing 与告警设计

### 三个常见问题

1. **只靠“等业务方或用户反馈慢了/报错了”才知道出事**：线上接口早就在大量返回 `500` 或 `CUDA OOM`，算法团队因为没有大盘和告警完全不知情。
2. **日志、指标、链路各自为战，告警噪音太多**：告警群每天响 300 条“CPU 短暂超过 70%”的假警报，一周后全员把群静音，真挂了反而没人看。
3. **LLM / Agent 应用完全是个黑盒**：一次问答经过“改写 → 检索 → 重排 → 大模型生成 → 工具调用”耗时 8 秒，不知道时间花在了哪一步。

---

### 三支柱与黄金四信号

可观测性（Observability）由三大支柱协同工作，各自回答不同的排障问题：

```mermaid
flowchart LR
    M["Metrics 指标<br/>(Prometheus + Grafana)<br/>回答：现在是不是坏了？有多严重？"] --> T["Tracing 链路追踪<br/>(OpenTelemetry)<br/>回答：慢在哪个下游或哪个 Span？"]
    T --> L["Logs 结构化日志<br/>(Loki / ELK + trace_id)<br/>回答：当时报错上下文是什么？"]
```

#### 黄金四信号 + 算法/LLM 指标

| 维度 | 通用服务端核心指标 | 算法 / 大模型专属指标 |
|---|---|---|
| Traffic（流量） | QPS / RPS | Token 吞吐率（Input/Output Tokens/s）、请求队列长度 |
| Errors（错误） | `5xx` 错误率、`429` 限流率 | 空结果率 / 兜底降级率（Fallback Rate）、JSON 解析失败率、Tool Call 失败率 |
| Latency（延迟） | P50 / P95 / P99 响应时间 | TTFT（首 Token 延迟）、TPOT（每 Token 平均生成耗时）、各阶段拆分耗时 |
| Saturation（饱和度） | CPU / 内存 / 连接池使用率 | GPU 显存占用、KV Cache 使用率、Inference Queue 排队深度 |

---

### 指标、链路与告警

#### 用 Prometheus + OpenTelemetry 暴露指标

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

#### 告警怎么配才不变成“狼来了”

一条原则：只对影响用户的症状直接发 Pager 强告警（Page），对潜在隐患发低优工单或每日摘要（Ticket）。

| 告警级别 | 触发条件示例 | 响应动作 |
|---|---|---|
| P1 强告警（@值班人立刻处理） | `5xx` 错误率连续 3 分钟 > 1%；降级率 > 10%；P99 延迟超 SLA 2 倍；推理服务可用副本为 0 | 立刻止血回滚，查看大盘和关联日志 |
| P2 预警（群通知当天处理） | GPU 显存长期 > 90%；KV Cache 频繁抢占；数据质量检查波动超 20% | 当天扩容或排查隐患，防止演变成故障 |
| 不配直接告警 | 单台机器 CPU 瞬间抖动到 85%，持续 10 秒 | 自动忽略，只在大盘保留曲线供事后分析 |

---

## 自查

- 是否评估过业务能否用离线批量推理 + 缓存替代常驻的实时 GPU 服务？
- 在线深度学习/LLM 服务是否用了专门的推理引擎（ONNX/Triton/vLLM/SGLang）和批处理机制，而不是裸跑 `model.generate()`？
- 部署前是否算过“模型权重 + 运行时激活 + 目标并发长度下的 KV Cache”的总显存，验证过极限并发下不 OOM？
- 开启量化（FP8/INT4）或加速编译后，是否在业务真实黄金数据集上验证过效果退化可以接受？
- 所有在线服务是否都接出了核心大盘，能同时看到 QPS、P95/P99、错误率、降级率四条主曲线？
- Prometheus Metric 的 `label` 里是否避免了 `user_id`、`trace_id` 这类无限基数字段？
- 复杂链路（检索 + 精排 + 生成）是否全程透传了 `trace_id`，能从大盘抖动点直接跳到异常日志？
- 告警规则是否配了持续时间窗口（如 `for: 3m`）和恢复通知，避免“一秒抖动就狂响”的假警报？
