# 数仓分层建模与避免 Training-Serving Skew

## 三个常见问题

1. **直接连着线上业务库（MySQL/PG）抽训练样本**：拿生产订单表直接 `SELECT *` 做重统计 Join，把线上核心业务库拖慢甚至锁死；而且业务表会原地 `UPDATE` 状态，今天抽一个月前的数据已经是“未来的最终状态”（严重的未来信息泄漏）。
2. **离线训练特征和在线推理特征两套实现**：数仓团队用 Hive/Spark SQL 算了一版“近 7 天点击率”，后端用 Java/Redis 自己写了一版，两边在时区、NULL 值填充、窗口开闭区间（含不含当天）上有微小差异，模型离线 AUC 0.85、上线跌到 0.62。
3. **指标与数据血缘没人说得清**：业务问“为什么特征空值率突然涨到 30%”，查了一圈发现是上游某个日志埋点表上周改了枚举值，没人知道谁在消费它。

---

## 分层、口径与 Training-Serving Skew

### 数仓分层：ODS → DWD → DWS → ADS

分层不是为了把简单事情搞复杂，而是为了复用中间清洗结果、隔离业务库变化、让错误能定位：

```mermaid
flowchart LR
    Biz["业务DB / 埋点日志"] --> ODS["ODS / Bronze 原始层<br/>(原样保留历史快照，不破坏原文)"]
    ODS --> DWD["DWD / Silver 明细清洗层<br/>(去重、统一类型/时区、关联维表)"]
    DWD --> DWS["DWS / Gold 公共汇总层<br/>(按用户/商品沉淀可复用统计宽表)"]
    DWS --> ADS["ADS 特征与样本集市<br/>(专供训练样本拼接 & 在线特征同步)"]
```

- 算法建模最常对接 DWD 和 DWS：不要越过 DWD/DWS 直接基于原始脏埋点（ODS）各自重复清洗、写一堆黑盒脚本，一旦口径微调全组都要跟着改。

### Training-Serving Skew 的三种成因

Training-Serving Skew（训练-推理偏斜）指离线训练时喂给模型的特征分布，和线上真实预测时喂给模型的特征分布不一致。常见的三个原因：

1. 时间穿越（Data Leakage / Point-in-Time 不对齐）：训练样本取了用户在某次点击之后才发生的汇总统计（例如用整天结束后的总点击数去预测中午 12 点那次点击）。
2. 代码实现双份分裂：离线用 Spark SQL `ROUND` + `COALESCE(x, 0)`，线上 Python 用 `round` + `x or -1`。
3. 时区与边界不统一：离线按 `UTC` 切日分区，线上按 `Asia/Shanghai (UTC+8)` 滑窗。

---

## Point-in-Time Join 与口径治理

### 避免未来信息泄漏：ASOF Join

构造带时序的行为样本时，特征要严格对齐到“样本发生时刻 $t_{\text{event}}$ 之前最近一次已产出的特征快照”。在 DuckDB / Spark 里可以直接用 `ASOF JOIN`（时间点关联）：

```sql
-- 为每一条发生在 event_ts 的曝光样本，匹配该时刻之前最新一条用户画像特征（不要读到未来特征）
SELECT
    s.sample_id,
    s.user_id,
    s.event_ts,
    s.label,
    COALESCE(f.click_7d_cnt, 0) AS click_7d_cnt,
    COALESCE(f.user_tier, 'unknown') AS user_tier
FROM samples AS s
ASOF LEFT JOIN user_features_history AS f
    ON s.user_id = f.user_id
   AND s.event_ts >= f.feature_updated_at;
```

### 消除口径分裂的三个层次

不必一上来就买昂贵的 Feature Store，按团队成熟度选：

| 成熟度 | 落地做法 | 适用团队 |
|---|---|---|
| 轻量级（中小团队首选） | 单一特征计算包 + 线上回流落盘（Log-and-Wait）：在线推理时顺手把当时真实拿到的特征向量记进日志流，离线训练直接用“线上实时记录的特征”拼上延迟回来的 Label | 几乎所有算法团队，线上线下零偏差 |
| 工程规范级 | 离线与在线共享同一份轻量转换库（例如复杂后处理/分箱写成同一份 SQL / Python / ONNX 预处理节点），并用同一批黄金用例做双端一致性测试 | 有一定跨团队协作基础 |
| 平台级（Feature Store） | 引入 Feast 等特征平台统一注册特征定义，同一份定义同时物化到离线湖仓与在线 Redis | 特征数量超过数百个、多条业务线共享的中大型团队 |

---

## 自查

- 离线抽取训练样本是从数仓（ODS/DWD/DWS）读，还是直接扫线上核心业务库？
- 构造样本关联历史特征时，是否校验了时间戳对齐（不使用事件发生之后的统计值）？
- 缺失值填充、字符串大小写/全半角清洗、时区基准，在离线脚本与在线服务之间是否做过一致性对照？
- 是否考虑过在在线推理日志里直接落盘当时喂给模型的特征快照，从根源消除 Training-Serving Skew？
