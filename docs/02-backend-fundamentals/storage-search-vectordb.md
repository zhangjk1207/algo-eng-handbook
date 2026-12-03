# 对象存储、全文检索与向量数据库选型边界

## 算法同学常见踩坑

1. **把大图片、音频、模型权重塞进数据库或本地磁盘**：把 Base64 图片存进 MySQL `TEXT` 字段把库撑爆，或者直接写到容器本地路径 `/tmp/uploads`，容器一重启或一扩容文件全丢。
2. **把向量库当万能库用**：不管三七二十一所有查询都用纯 Cosine 向量相似度检索，结果搜精准订单号、人名、专有名词全搜歪（语义漂移），还缺权限过滤。
3. **轻率引入重型分布式组件**：总共只有 20 万条文档向量，一上来就自建一套多节点分布式向量库集群，运维成本远大于收益。

---

## 核心原理与心智模型

现代算法系统（尤其是推荐与 RAG/Agent）几乎都会用到四种存储的组合，**核心原则是“让每种存储干它最擅长的事”**：

```mermaid
flowchart LR
    File["非结构化大文件<br/>(图片/视频/Parquet/权重)"] --> OSS["对象存储 S3 / OSS / MinIO<br/>(低成本无限扩展 + 存URL)"]
    Meta["结构化业务状态与权限<br/>(用户/文档元数据/任务状态)"] --> DB["关系型数据库 PG / MySQL"]
    Text["精确词匹配 / 日志聚合<br/>(BM25 / 正则 / 聚合统计)"] --> ES["全文检索引擎 ES / OpenSearch"]
    Vec["高维语义相似度 Top-K<br/>(Embedding ANN 检索)"] --> VDB["向量库 pgvector / Qdrant / Milvus"]
```

### 一张表看清 5 类存储选型边界

| 存储类型 | 代表组件 | 擅长什么 | 不擅长什么 / 禁忌 |
|---|---|---|---|
| **对象存储** | AWS S3 / 阿里云 OSS / MinIO | 存海量静态文件、样本集、Parquet、模型 Checkpoint；便宜、持久性极高 | 不支持随机字节原地修改、不适合高并发小事务读写 |
| **关系型数据库** | PostgreSQL / MySQL | 强一致事务、多表 Join、复杂权限/条件精确过滤 | 存几十 MB 大二进制文件、做超大规模全文模糊搜索 |
| **内存缓存** | Redis | 热点特征、高频状态、毫秒级 KV 与分布式锁 | 当持久化主库用、存超大二进制对象 |
| **全文检索** | Elasticsearch / OpenSearch | 分词倒排索引、BM25 关键词精准匹配、多维度日志聚合分析 | 频繁高频更新单字段（Update 代价高）、复杂多表事务 Join |
| **向量数据库** | `pgvector` / Qdrant / Milvus | 高维向量近似最近邻（HNSW / IVF）检索 + 标量属性前置过滤 | 替代业务主库、不加筛选做精确关键字检索 |

---

## 生产最佳实践与示例

### 1. 大文件标准处理姿势：对象存储存文件 + 数据库存 URI

切勿让模型网关中转几百 MB 的上传文件！标准方案是**前端/调用方通过预签名 URL（Pre-signed URL）直传对象存储，后端与算法服务之间只传 `s3://bucket/key` 引用**：
1. 后端生成短期有效的 `PUT` 预签名 URL；
2. 客户端直传文件到 S3/OSS；
3. 算法服务异步从 S3 流式拉取文件处理，结果再写回 S3 并更新 DB 状态。

### 2. 向量库选型阶梯（够用就好）

- **< 100 万条向量 + 强业务过滤**：直接用 **PostgreSQL + `pgvector`（HNSW 索引）**。最大红利是**零新增运维组件**，而且向量检索可以直接和权限表、业务字段做同一个 SQL 事务查询，不存在双写不一致！
- **百万 ~ 千万级向量 + 高 QPS 低延迟过滤**：选用轻量独立向量库（如 **Qdrant**），Payload 过滤性能好、部署简单。
- **数亿级以上多租户向量**：考虑 **Milvus** 分布式架构或托管向量云服务。

### 3. RAG / 搜索标配：混合检索（BM25 + 向量 + RRF 融合）

纯向量检索遇到型号（`RTX-4090`）、专有名词或人名经常翻车。生产检索基本都会采用 **双路召回 + RRF（Reciprocal Rank Fusion）重排融合**：

```python
def rrf_fuse(
    bm25_ids: list[str],
    dense_ids: list[str],
    k: int = 60,
    top_n: int = 10,
) -> list[tuple[str, float]]:
    """倒数排序融合：无需调参即可把关键词召回与语义召回排名合并。"""
    scores: dict[str, float] = {}
    for rank, doc_id in enumerate(bm25_ids):
        scores[doc_id] = scores.get(doc_id, 0.0) + 1.0 / (k + rank + 1)
    for rank, doc_id in enumerate(dense_ids):
        scores[doc_id] = scores.get(doc_id, 0.0) + 1.0 / (k + rank + 1)

    return sorted(scores.items(), key=lambda x: x[1], reverse=True)[:top_n]
```

融合出 Top-50 后，再送入轻量 Cross-Encoder Reranker 精排 Top-5/Top-10，效果往往比单纯换更大向量维度更显著。

---

## 避坑 Checklist

- [ ] 图片、音视频、数据集和模型权重是否已全部迁入对象存储（S3/OSS/MinIO），数据库中只存 URI 和元数据？
- [ ] 在引入独立向量库前，是否评估过现有 PostgreSQL + `pgvector` 能否覆盖当前数据规模？
- [ ] 语义搜索/RAG 场景是否结合了关键词/BM25 混合检索以及基于租户/权限的 Metadata 过滤（防越权召回）？
- [ ] 多套存储双写时（例如写 DB 又写向量库）是否有失败重试或异步补偿机制，防止数据分裂？
