# 实时流计算核心概念：Flink、Watermark 与状态管理

## 三个常见问题

1. **分不清“离线批处理思维”和“流计算思维”**：拿处理静态全量表的习惯写实时任务，以为数据都按顺序到达，遇到移动网络延迟几分钟才上报的埋点，窗口计数就全错了。
2. **把无限状态塞进内存不设过期（State TTL）**：流任务里按 `user_id` 累加历史点击，跑一个月状态膨胀到几百 GB，把任务撑垮。
3. **凡事都要上实时流**：业务每天只推一次离线推荐榜单，或者能容忍 5–15 分钟延迟的统计，却硬要自己维护一套 Kafka + Flink + Redis 实时链路，开发和排障的复杂度成倍增加。

---

## 照片与水流：批处理和流计算

批处理是对已经拍好的照片做分析，流计算是对着永不停止的水流边流边算。Apache Flink 是目前实时流计算和实时特征工程里事实上的工业标准。

```mermaid
flowchart LR
    Src["事件源 Kafka<br/>(乱序到达的用户行为)"] --> WM["Watermark 水位线<br/>(衡量事件时间进度)"]
    WM --> Win["时间窗口计算<br/>(滚动/滑动/会话窗口)"]
    Win --> State["RocksDB 托管状态 +<br/>异步 Checkpoint 快照"]
    State --> Sink["下游实时写入<br/>(Redis / Paimon / ClickHouse)"]
```

### 四个核心概念

1. Event Time vs Processing Time：
   - Event Time（事件时间）：用户真正点击那一刻的时间（业务真实时间）。
   - Processing Time（处理时间）：Flink 节点收到这条消息时服务器上的时间。网络断网重连时，两条消息完全可能乱序迟到，所以算法实时特征要基于 Event Time 计算。
2. Watermark（水位线）：数据会乱序迟到，引擎怎么知道“10:00–10:05 这个窗口的数据基本收齐了，可以触发计算输出”？Watermark 就是随数据流推进的逻辑时钟，比如 `Watermark = 当前见到的最大事件时间 - 5秒`（允许的最大乱序容忍度）。
3. Window（窗口）：把无限流切成有限块来聚合：
   - 滚动窗口（Tumbling）：固定长度不重叠（如每 1 分钟统计一次）。
   - 滑动窗口（Sliding）：固定步长往前滑（如“每 1 分钟算一次过去 15 分钟的点击数”，实时特征最常用）。
   - 会话窗口（Session）：用户连续操作间隔不超过 N 分钟算同一次会话。
4. State & Checkpoint（状态与检查点）：流任务要记住过去几分钟的累计值，这些中间记忆就是 State（通常存在 RocksDB）。Flink 定期把所有算子状态做一致性快照存到 S3/HDFS，叫 Checkpoint；机器挂掉重启时，从最近的 Checkpoint 恢复状态，回退 Kafka 位移重算，保证一致性。

---

## 选型、Flink SQL 与避坑

### 什么时候需要 Flink，什么时候微批就够

| 实时性要求 | 推荐方案 | 典型算法场景 |
|---|---|---|
| 秒级（< 5 秒） | Kafka + Flink → Redis / 在线特征库 | 实时风控反欺诈、用户刚点完上一条立即影响下一跳推荐重排、实时会话序列特征 |
| 分钟级（1–15 分钟） | 准实时微批（Spark Streaming / Paimon / ClickHouse 定时增量 SQL） | 实时热门榜单、模型线上效果近实时看板、运营监控告警 |
| 小时级 / 天级（T+1） | 普通定时批处理（DuckDB / Spark / Airflow） | 绝大多数模型训练样本构造、离线全量评分 |

### 用 Flink SQL 写滑动窗口实时特征

现在大多数流计算特征可以直接用 Flink SQL 声明，同时要给状态配置 TTL（生存时间），防止内存膨胀：

```sql
-- 1) 声明带 Event Time 和 5 秒乱序容忍（Watermark）的 Kafka 源表
CREATE TABLE user_clicks (
    user_id STRING,
    item_id STRING,
    event_ts TIMESTAMP(3),
    WATERMARK FOR event_ts AS event_ts - INTERVAL '5' SECOND
) WITH (
    'connector' = 'kafka',
    'topic' = 'user_click_events',
    'properties.bootstrap.servers' = 'kafka:9092',
    'format' = 'json'
);

-- 2) 使用 HOP 滑动窗口：每 1 分钟输出一次各用户过去 10 分钟的点击次数
SELECT
    user_id,
    HOP_END(event_ts, INTERVAL '1' MINUTE, INTERVAL '10' MINUTE) AS window_end,
    COUNT(*) AS click_10m_cnt
FROM user_clicks
GROUP BY
    user_id,
    HOP(event_ts, INTERVAL '1' MINUTE, INTERVAL '10' MINUTE);
```

### 流任务的生产注意事项

1. 一定配置 `table.exec.state.ttl`：只要做了无窗口的 `GROUP BY` 或双流 `JOIN`，不设状态过期时间，作业跑几周后会因状态无限膨胀而崩溃。
2. 明确晚到数据策略：超过 Watermark 迟到的少量数据，是直接丢弃，还是走旁路输出（Side Output）补录？提前和业务/风控对齐。
3. 把复杂统计聚合留在 Flink，把模型推理放在异步服务或批推理里：不要在流算子里同步调重型 HTTP 模型接口，否则下游接口抖动 1 秒，整条流就会出现反压和积压。

---

## 自查

- 引入实时流之前，是否确认过业务能容忍的延迟（分钟级微批往往比秒级流维护成本低得多）？
- 实时特征逻辑是否采用 Event Time + Watermark 而不是服务器处理时间，避免重跑历史数据时算出不一样的时间戳？
- 有状态聚合或双流 Join 是否设置了合理的 State TTL，防止磁盘/内存被写满？
- 任务是否开启了定期 Checkpoint 并持久化到可靠的分布式存储（S3/HDFS），验证过重启恢复链路？
