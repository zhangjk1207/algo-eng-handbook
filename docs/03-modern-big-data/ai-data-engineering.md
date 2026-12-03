# AI 与大模型数据工程：清洗、去重、多模态与数据版本化

## 算法同学常见踩坑

1. **直接拿没清洗、没去重的原始文档喂微调（SFT）或 RAG**：网页 HTML 标签、页眉页脚、大量重复模版话术全混在语料里，导致大模型微调后复读机、RAG 检索回来的 Top-5 全是内容一模一样的重复片段。
2. **亿级文档用暴力 $O(N^2)$ 对比或单机集合去重**：一上几千万篇文档内存直接炸穿，不知道局部敏感哈希（MinHash LSH）和分桶近似去重。
3. **多模态数据（图文/音视频）存成几百万张零散小图片**：训练时 DataLoader 随机读几百万个小文件，磁盘 IOPS 直接卡成 100%，昂贵的 GPU 集群利用率为 5% 全在等 IO。

---

## 核心原理与心智模型

大模型时代的“大数据”，重心从“结构化交易表统计”扩展到了 **“非结构化文本、代码、图像、音视频的多阶段清洗与高质量数据配比（Data Recipe）”**。标准流水线如下：

```mermaid
flowchart LR
    Raw["原始多源数据<br/>(网页/PDF/日志/图文)"] --> Parse["1. 解析提取<br/>(PDF转Markdown/正文抽取)"]
    Parse --> Filter["2. 规则与模型过滤<br/>(长度/乱码/PII脱敏/质量打分)"]
    Filter --> Dedup["3. 多级去重<br/>(精确Hash + MinHash LSH语义去重)"]
    Dedup --> Pack["4. 打包与版本化<br/>(Parquet / WebDataset / Lance)"]
    Pack --> Train["训练 / 微调 / RAG 索引构建"]
```

---

## 生产最佳实践与示例

### 1. 文本与 RAG 语料清洗的标准五关

1. **格式规范化与噪声剥离**：Unicode 规范化（NFKC）、去除不可见控制字符、PDF 页眉页脚/水印/目录页剥离、表格还原为结构化 Markdown。
2. **启发式规则过滤（低成本筛掉 60% 垃圾）**：过短/过长截断、标点符号或数字比例异常、高重复行比例（连续重复 N-gram）、停用词密度检测。
3. **敏感信息脱敏（PII Scrubbing）**：正则 + NER 识别并掩码手机号、邮箱、身份证号、API Key、内网 IP，严禁带入预训练/微调语料。
4. **精确与模糊去重（Deduplication）**：
   - **精确去重**：对规范化文本算 `xxhash64` / `SHA256` 去重。
   - **近似/模糊去重（核心）**：对文本抽 N-gram（Shingles）做 **MinHash + LSH（局部敏感哈希）**，以接近线性的复杂度在大规模语料中抓出“改了几个词、换了个页脚但主体 85% 相同的重复文档”。
5. **基于模型的质量打分与合成数据闭环**：用小模型或规则分类器给文档质量分级（如教育价值、推理密度），筛除低质水文；对微调/合成数据必须做**严格去污染（Decontamination）**，防止把评测集试题混进训练集导致“虚高假象”。

### 2. 多模态训练数据怎么打包才不卡死 GPU IO？

| 数据形态 | 推荐存储封装 | 为什么这么选 |
|---|---|---|
| 纯文本 / 结构化对话 / 标量特征 | **Parquet**（单文件 128–512MB） | 极高压缩比、列裁剪读元数据、所有大数据引擎原生直连 |
| 海量图文 / 音视频连续顺序训练 | **WebDataset（分片 `.tar` 包）** | 把数万张图片和 JSON 标签顺序打进一个大 `.tar` 分片，把随机小文件 IO 变成**高吞吐顺序磁盘流** |
| 需要“向量检索 + 随机单条回查 + 多模态列”一体 | **Lance** 格式 | 兼顾列式扫描、毫秒级随机点查（Random Access）与内置向量索引 |

### 3. 轻量近似去重代码示范（MinHash LSH 核心逻辑）

```python
# 依赖: pip/uv add datasketch
from datasketch import MinHash, MinHashLSH


def deduplicate_texts(docs: list[tuple[str, str]], threshold: float = 0.85) -> list[str]:
    """对 (doc_id, text) 列表执行 5-gram MinHash LSH 近似去重，返回保留的 doc_id。"""
    lsh = MinHashLSH(threshold=threshold, num_perm=128)
    kept_ids: list[str] = []

    for doc_id, text in docs:
        mh = MinHash(num_perm=128)
        tokens = [text[i : i + 5] for i in range(max(1, len(text) - 4))]
        for gram in set(tokens):
            mh.update(gram.encode("utf-8"))

        if not lsh.query(mh):  # 若无高度相似文档则保留并入库
            lsh.insert(doc_id, mh)
            kept_ids.append(doc_id)

    return kept_ids
```

*(注：千万级以上语料可直接在 Spark / Ray / `datatrove` 上分布式并行分桶执行相同原理。)*

### 4. 数据集版本化与可追溯

绝不用覆盖式文件夹名 `dataset_final_v2`。每次用于微调或评测的数据切分固定下来后，通过 **DVC / Lakehouse Snapshot / 带哈希清单的不可变前缀路径**（如 `s3://datasets/sft/20261201_sha256_a1b2c3/`）锁定版本，并附带一份 `manifest.json` 记录来源分布、过滤规则版本和条数统计。

---

## 避坑 Checklist

- [ ] 语料进入微调或向量入库前，是否经过了格式清洗、乱码过滤、PII 敏感信息脱敏与精确/近似去重？
- [ ] 微调/合成数据流水线是否执行了**基准评测集去污染检查（Decontamination）**，确保没有把测试题泄进训练集中？
- [ ] 百万级以上图片/音频样本是否已打包成 WebDataset（`.tar` 分片）或 Parquet/Lance，避免训练时小文件随机 IO 饿死 GPU？
- [ ] 每次上线微调模型时，是否能明确指认出它使用的**不可变训练数据集版本号与清洗脚本 Git Commit**？
