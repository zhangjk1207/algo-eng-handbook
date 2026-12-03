# 模型服务化与推理工程：Batching、量化与显存容量估算

## 算法同学常见踩坑

1. **直接用训练框架原生代码 `model.eval()` 单条 `for` 循环跑线上高并发服务**：没有算子融合也没有批处理，一张昂贵的 GPU 卡利用率只有 10%，延迟还巨高。
2. **上线前不算显存和 KV Cache 账，盲目开高并发**：模型权重 14GB 以为 24GB 显卡绰绰有余，结果一上 32 并发长上下文，**KV Cache 显存直接飙爆 OOM**。
3. **分不清离线批量推理与在线实时推理**：本来可以半夜跑完存 Redis/ES 的任务非要上线占着高价实时 GPU 实例。

---

## 核心原理与心智模型

推理工程的核心矛盾是 **“吞吐量（Throughput，省钱）”** 与 **“尾延迟（Latency，体验）”** 之间的平衡。

### 1. 三种典型推理架构模式

| 模式 | 工作方式 | 适用场景 |
|---|---|---|
| **离线批量（Batch Inference）** | 定时用 Spark / Ray Data 跑全量用户打分，结果刷入 Redis / 数据库 | 每日推荐召回池、客户流失预测、全库文档离线算 Embedding（成本最低） |
| **常规在线推理（Dynamic Batching）** | 服务攒极短时间窗（如 5–15ms）把并发的多个小请求自动拼成一个 Batch 送进 GPU（如 Triton / ONNX Runtime） | 图像分类、Embedding、Cross-Encoder Rerank、CTR 深度模型 |
| **大模型在线推理（Continuous Batching）** | 按 **Iteration（逐 Token 生成步）** 动态插入和释放已完成的请求，搭配 **PagedAttention** 消除 KV Cache 显存碎片（如 **vLLM / SGLang**） | 所有自回归 LLM 对话与生成服务 |

### 2. 为什么大模型吞吐差一个数量级？—— 记住 Prefill vs Decode

```mermaid
flowchart LR
    Req["用户请求 Prompt"] --> Pre["Prefill 首字阶段<br/>(计算密集 Compute-Bound)<br/>决定 TTFT 首Token延迟"]
    Pre --> Dec["Decode 逐字阶段<br/>(访存密集 Memory-Bandwidth-Bound)<br/>决定 TPOT 生成速度与 KV Cache 占用"]
```

- **Prefill**：并行计算整个输入 Prompt，把算力吃满。长文本时 TTFT 变长，所以工程上可开启 **Chunked Prefill**（切块避免长输入长时间阻塞别人吐字）或 **Prefix Caching**（复用共享 System Prompt 前缀 KV Cache）。
- **Decode**：每吐 1 个 Token 都要把整个模型权重和历史 KV Cache 从显存搬进计算单元，**瓶颈在显存带宽和显存容量**——这也是 **Continuous Batching** 和 **FP8 / INT4 量化** 能把吞吐翻好几倍的根本原因。

---

## 生产最佳实践与示例

### 1. 必会算的一笔账：模型部署显存容量怎么估算？

部署任何大模型前，用这个公式先口算一遍防 OOM（以 **BF16 = 2 Bytes / 参数** 为例）：

1. **权重显存**：$\text{参数量(B)} \times \text{每参数字节数}$。例如 7B/8B 模型 BF16 权重 $\approx 14\text{–}16\text{ GB}$；若使用 FP8/INT8（1 Byte）$\approx 7\text{–}8\text{ GB}$。
2. **预留框架与激活开销**：约 `1.5 ~ 3 GB`。
3. **KV Cache 可用显存** = `单卡总显存（如 80GB） - 权重 - 开销`。
4. **单条长请求的 KV Cache 体积**（取决于层数、KV Head 数与是否开启 GQA，典型 7B–8B GQA 模型大约每 1k Tokens 占 ~0.06–0.15 GB，无 GQA 的老模型则高达 ~0.5 GB/1k）。拿剩余显存除以单请求所需 KV Cache，就能算出**这台机器到底能同时扛住多少并发上下文**！

### 2. 推理引擎选型速查（2026 主流）

- **传统树模型（XGBoost / LightGBM）**：直接转 **ONNX** 或用 `treelite`，单核毫秒级，根本不需要 GPU。
- **中小深度学习模型（CV / Bert / Embedding / Reranker）**：优先导出 **ONNX Runtime（GPU）** 或 **TensorRT**，配合 **Triton Inference Server** 开启动态 Batching（通常设置 `max_queue_delay_microseconds: 5000`）。
- **大语言模型 / 多模态大模型（LLM / VLM）**：直接上 **vLLM** 或 **SGLang**（提供 OpenAI 兼容 API），**绝不用原生 HuggingFace `transformers` 的 `model.generate()` 硬扛线上多并发**！

```bash
# 使用 vLLM 启动一个带 Prefix Caching 和明确显存上限的生产推理节点
vllm serve /models/Qwen-7B-Instruct \
  --host 0.0.0.0 --port 8000 \
  --tensor-parallel-size 1 \
  --gpu-memory-utilization 0.90 \
  --max-model-len 16384 \
  --enable-prefix-caching
```

### 3. 量化（Quantization）上线底线

从 BF16 降到 **FP8 / AWQ / GPTQ** 通常能省一半显存并大幅提升吞吐，但**绝不盲信社区基准分**——量化后必须用自己业务的**黄金评测集**跑一遍精度回归测试（尤其是数学计算、严格 JSON 格式输出、多语言长尾场景最容易因量化退化）。

---

## 避坑 Checklist

- [ ] 是否先评估过业务能否采用**离线批量推理 + 缓存**替代昂贵的实时 GPU 常驻服务？
- [ ] 在线深度学习/LLM 服务是否使用了专门的推理引擎（ONNX/Triton/vLLM/SGLang）与批处理机制，而非裸跑 `model.generate()`？
- [ ] 部署前是否精确算过“模型权重 + 运行时激活 + 目标并发长度下的 KV Cache”总显存，验证过极限并发不 OOM？
- [ ] 开启量化（FP8/INT4）或加速编译后，是否在业务真实黄金数据集上验证过效果无不可接受的退化？
