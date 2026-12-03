# Git 协作流、PR 规范与 Code Review 实战

## 算法同学常见踩坑

1. **全员直推 `main` 分支**：改完直接 `git push origin main`，或者一次 Commit 叫 `"update"` / `"fix bug"` 并一口气改了 40 个文件、夹带几百 MB 的 `.ipynb` 输出和权重文件。
2. **不敢用分支，出了问题靠手动复制文件夹备份**：目录里出现 `project_bak`、`project_0912`，一旦冲突就强行 `git push -f` 覆盖别人代码。
3. **Code Review 流于形式或变成“挑格式毛病”**：要么直接点 Approve 走过场，要么全在争论换行缩进，真正致命的空指针、数据泄漏、阻塞并发一个没看出来。

---

## 核心原理与心智模型

Git 协作的本质不是背命令，而是**建立“可追溯、可评审、可随时安全回滚”的改动单元**：

```mermaid
gitGraph
    commit id: "init"
    branch feat/add-rerank
    checkout feat/add-rerank
    commit id: "feat: add cross-encoder reranker"
    commit id: "test: cover empty candidates"
    checkout main
    merge feat/add-rerank id: "PR #12 (Squash)"
    commit id: "chore: bump v0.2.0"
```

- **`main` 分支永远处于可发布状态**：通过分支保护规则禁止直接 push，所有改动走 Pull Request / Merge Request。
- **小步提交、聚焦目的**：一个 PR 只解决一件事（例如“接入新特征”和“顺手重构旧接口”拆成两个 PR），Review 效率提升数倍。

---

## 生产最佳实践与示例

### 1. 日常分支协作六步法（Feature Branch Workflow）

```bash
# 1. 永远从最新的 main 拉新分支，命名体现类型与主题
git checkout main && git pull --rebase origin main
git checkout -b feat/hybrid-search

# 2. 小步提交，遵循 Conventional Commits（类型: 简述）
git add src/search/hybrid.py tests/test_hybrid.py
git commit -m "feat(search): add BM25 + dense RRF fusion"

# 3. 推送前同步上游最新改动（个人开发分支可用 rebase 保持历史整洁）
git fetch origin
git rebase origin/main

# 4. 推送并提 PR（不要对已多人协作的公共分支执行 force push）
git push -u origin feat/hybrid-search
```

**常用提交前缀规范**：`feat:`（新功能）、`fix:`（修缺陷）、`refactor:`（重构不改行为）、`perf:`（性能优化）、`test:`（补测试）、`docs:`（文档）、`chore:`（构建/依赖杂项）。

### 2. Merge vs Rebase vs Squash，以及出事怎么回滚？

| 策略 | 适用场景 | 核心注意事项 |
|---|---|---|
| **Squash & Merge**（推荐 PR 合入方式） | 个人开发分支合入 `main` | 开发期几十次 `"wip"` 提交压成 `main` 上干净的 1 条提交，回滚极其方便 |
| **Rebase** | 更新个人未合入的本地分支 | 线性历史干净；**严禁对已经推到共享公共分支（如 `main`）的提交执行 `rebase`** |
| **`git revert <sha>`**（线上安全回滚） | 已合入 `main` 的改动线上出故障 | **生成一条反向提交**来抵消问题代码，保留完整审计记录，绝不用 `reset --hard` 改写公共历史 |

### 3. 算法团队做 Code Review 重点看什么？（把格式交给工具）

格式、缩进、导入顺序全交给 CI 里的 `ruff`，人工 Review 集中精力看 **5 个高危点**：
1. **正确性与数据泄漏**：训练特征是否误用了未来信息（Label Leakage）？线上线下预处理口径是否一致？
2. **边界条件**：输入为空列表、None、超长文本、除零、NaN/Inf 时会不会直接崩？
3. **性能与并发**：循环里有没有重复加载模型或重复发 DB/HTTP 请求（N+1 问题）？`async` 函数里有没有同步阻塞调用？
4. **可观测与可回滚**：新策略有没有开关/配置能瞬间切回旧版本？关键异常有没有打日志而不是 `except: pass` 吞掉？
5. **仓库洁癖**：有没有误提交大文件、测试临时 CSV、带庞大 Base64 图片输出未清理的 Notebook？

---

## 避坑 Checklist

- [ ] 主分支（`main`）是否开启了“禁止直接 Push + 至少 1 人 Approve + CI 通过才可合并”的保护规则？
- [ ] 是否启用了 Git pre-commit 或工具清理 Notebook Cell 输出（如 `nbstripout`），避免无意义 Diff 刷屏？
- [ ] 团队成员是否都清楚线上回滚优先使用 `git revert` 而不是强推回退历史？
- [ ] 提交 PR 前作者是否先自己过一遍 Diff（参考 [Code Review 检查清单](../../templates/pr-review-checklist.md)）？
