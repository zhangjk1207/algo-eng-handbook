# 消息队列、异步任务与消费幂等

## 算法同学常见踩坑

1. **把耗时 30 秒的重模型任务放在同步 HTTP 请求里**：用户点完按钮页面转圈 30 秒，网关 10 秒就报 `504 Gateway Timeout` 断开，结果用户疯狂重试，后台同时跑了 5 遍重推理直接把 GPU 打爆。
2. **消费消息不防重复（无幂等性）**：消息队列因为网络抖动重投了一次同一条任务，消费端直接重跑并往数据库重复插两条结果记录。
3. **异常消息无限重试卡死队列（毒丸消息）**：遇到一条格式坏掉的数据，Consumer 报错后直接 Nack 重新放回队头，导致同一条坏消息每秒重试一万次、正常消息全被堵死。

---

## 核心原理与心智模型

面对**慢任务（> 1~2 秒）**、**突发流量尖峰**或**需要通知多个下游**的场景，核心思路是 **“同步转异步、队列削峰填谷”**：

```mermaid
flowchart LR
    Client["调用方"] -- "1. 提交任务(秒回 job_id)" --> API["FastAPI 网关"]
    API -- "2. 写入待处理状态 + 入队" --> MQ["消息队列 / 任务队列<br/>(Kafka / RabbitMQ / Redis)"]
    API -- "3. 202 Accepted + job_id" --> Client
    MQ --> Worker["GPU / 算法 Worker 集群<br/>(按消费能力匀速拉取)"]
    Worker -- "4. 失败超限转入" --> DLQ["死信队列 DLQ<br/>(人工/脚本排查)"]
    Worker -- "5. 写回结果/状态" --> DB["DB / S3 + Webhook回调"]
```

### 常见异步组件怎么选？

| 组件 | 定位 | 典型使用场景 |
|---|---|---|
| **Redis / Celery / ARQ** | 轻量任务队列 | 中小规模异步推理任务（视频抽帧、文档解析、批量打分），快速落地 |
| **RabbitMQ** | 通用可靠消息中间件 | 需要灵活路由、延迟队列、明确 ACK/死信队列的业务解耦 |
| **Apache Kafka** | 高吞吐分布式事件流 | 百万级埋点日志、用户行为事件流、需要多组消费和历史消息回溯（配合 Flink/数仓） |
| **Temporal** | 持久化工作流引擎 | 长时间运行且多步骤编排的复杂 Agent / 训练流水线，进程崩溃可断点续跑 |

---

## 生产最佳实践与示例

### 1. 异步任务接口标准三步曲

1. **提交任务**：`POST /v1/jobs/ocr` 立即写入任务表（状态 `PENDING`）并入队，秒回 `202 Accepted` 和 `job_id`。
2. **状态查询或回调**：提供 `GET /v1/jobs/{job_id}` 让前端轮询，或任务完成后主动回调调用方的 Webhook URL。
3. **带心跳与超时**：长任务允许设置 `max_retries` 和执行超时，避免 Worker 崩溃导致任务永远卡在 `RUNNING`。

### 2. 消费端必须守住的两条线：至少一次投递 + 消费幂等 + 死信队列（DLQ）

分布式队列很难零成本做到严格“恰好一次（Exactly-Once）”，行业通行标准是 **“至少一次投递（At-Least-Once） + 消费端幂等（Idempotent）”**：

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
        # 3) 不可恢复的数据格式错误（毒丸消息）：直接标记失败并投递 DLQ，切勿无限重试
        db.mark_failed(job_id, reason=str(err))
        send_to_dlq(event, reason=str(err))
```

### 3. 背压（Backpressure）与优雅下线

当上游突然涌入 10 万条请求时，队列把请求稳稳接在磁盘/内存里，GPU Worker 只需按自己的 `prefetch_count = 1~4` 匀速拉取处理，绝不会被直接冲垮。同时注意：发版重启 Worker 时先停止拉取新消息，等手头正在跑的那条任务做完并 ACK 后再退出进程。

---

## 避坑 Checklist

- [ ] 预计耗时超过 2 秒的离线分析、文档解析、大批量推理任务，是否已改造成“立即返回 `job_id` + 异步队列处理”？
- [ ] 消费端逻辑是否具备幂等性（重投同一条消息 2 次以上结果不变、不产生脏数据）？
- [ ] 是否区分了“可重试瞬态异常（网络抖动）”与“不可恢复坏消息（格式错误）”，并配置了最大重试次数与死信队列（DLQ）？
- [ ] 消费服务是否在确认业务落库成功**之后**再发送 `ACK`（避免先 ACK 后处理失败导致丢消息）？
