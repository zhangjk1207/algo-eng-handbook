# 测试、配置管理与结构化日志

## 算法同学常见踩坑

1. **用“我手动跑过一次”代替自动化测试**：每次改特征或重构推理代码，都要人工找几条样本点运行看结果；稍微没覆盖到某个分支，上线就出现边界崩溃或静默掉点。
2. **用 `except Exception: pass` 吞掉异常，用 `print()` 打日志**：线上出事时日志里没有时间戳、没有请求 ID、没有堆栈，多并发下日志内容互相交织，完全无法检索定位。
3. **重度依赖外部模型权重或线上数据库才能跑测试**：结果 CI 根本跑不起来，测试形同虚设。

---

## 核心原理与心智模型

算法代码不是“因为有随机性就无法测试”。把代码拆成**确定性工程壳（数据校验、特征变换、后处理、API 协议）**和**概率性模型核**，你会发现 80% 的线上故障都出在确定性工程层：

| 测试层次 | 测什么 | 执行速度 | 依赖要求 |
|---|---|---|---|
| **单元测试（Unit Test）** | 纯函数特征计算、前后处理逻辑、边界值 | 毫秒级 | 无外部依赖（Mock DB/模型） |
| **契约与回归测试（Regression）** | 接口输入输出 Schema、固定黄金测试集指标底线 | 秒级 | 轻量测试夹具 / 黄金样本 |
| **集成测试（Integration）** | 真实容器、DB/Redis 连接、端到端推理链路 | 分钟级 | `docker compose` 测试环境 |

---

## 生产最佳实践与示例

### 1. 用 `pytest` 写高性价比的算法测试（Mock + 黄金样本防掉点）

```python
# tests/test_features_and_regression.py
import math
import pytest
from unittest.mock import MagicMock
from my_ml_service.features.text import clean_query, build_prompt
from my_ml_service.serving.predictor import Predictor


@pytest.mark.parametrize(
    "raw,expected",
    [
        ("  Hello   World \n", "hello world"),
        ("", ""),
        ("价格：¥199.00", "价格:¥199.00"),
    ],
)
def test_clean_query_edge_cases(raw: str, expected: str) -> None:
    assert clean_query(raw) == expected


def test_predictor_handles_model_timeout_gracefully() -> None:
    # 用 Mock 隔离重型模型或外部 RPC，专注验证工程容错逻辑
    fake_client = MagicMock()
    fake_client.score.side_effect = TimeoutError("inference timeout")

    predictor = Predictor(client=fake_client, fallback_score=0.5)
    result = predictor.predict(user_id="u_123", items=["item_1"])

    assert result.is_fallback is True
    assert math.isclose(result.scores["item_1"], 0.5)
```

针对模型更新，建立一个 50–200 条覆盖高频与棘手 Badcase 的**黄金回归集（Golden Dataset）**：新模型权重导出后，CI 自动对比新旧输出差异，例如关键指标不得低于基线或核心 Case 不允许发生预期外翻转。

### 2. 异常处理边界与配置校验

- **Fail Fast（启动即报错）**：配置缺字段、模型文件不存在、连接串格式不对，必须在进程启动阶段（`lifespan`）直接抛错退出，绝不允许带病启动后等第一条用户流量进来才爆。
- **不吞异常**：捕获异常要么能明确降级（并打 `warning/error` 日志 + 计数器加一），要么保留完整上下文重新抛出。

### 3. 结构化 JSON 日志（附带 `trace_id`）

线上环境应统一输出单行 JSON 日志，方便 Loki / ELK / 云日志平台直接按字段过滤统计：

```python
# src/my_ml_service/logging_conf.py
import contextvars
import json
import logging
from datetime import datetime, timezone

trace_id_var: contextvars.ContextVar[str] = contextvars.ContextVar("trace_id", default="-")


class JsonFormatter(logging.Formatter):
    def format(self, record: logging.LogRecord) -> str:
        payload = {
            "ts": datetime.now(timezone.utc).isoformat(),
            "level": record.levelname,
            "logger": record.name,
            "trace_id": trace_id_var.get(),
            "msg": record.getMessage(),
        }
        if hasattr(record, "extra_fields"):
            payload.update(record.extra_fields)
        if record.exc_info:
            payload["exc"] = self.formatException(record.exc_info)
        return json.dumps(payload, ensure_ascii=False)
```

每次请求在网关或中间件生成一个 `trace_id` 写入 `contextvars`，这样同一个请求经过“预处理 → 向量检索 → 重排模型 → 异常降级”的所有日志都能用一条 `trace_id == "xxx"` 一键串起来。

---

## 避坑 Checklist

- [ ] 业务代码里是否已彻底消灭用于调试的 `print()`，统一改为带等级（INFO/WARNING/ERROR）的结构化日志？
- [ ] 每条在线请求日志是否都携带 `trace_id` / `request_id` 以及关键耗时（ms）？
- [ ] 是否为特征转换、后处理及空输入/异常超时路径编写了不依赖 GPU 即可秒级运行的 `pytest` 用例？
- [ ] 日志中是否已屏蔽用户手机号、身份证、Prompt 敏感原文以及 API Secret？
