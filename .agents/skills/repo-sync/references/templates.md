# 共享记忆文件初始化模板

当仓库中尚未创建以下某个文件时，按对应模板初始化，再填入本轮实际内容。切勿覆盖已存在且包含有效内容的文件。

---

## 1. `AGENTS.md`

```markdown
# Project Agent Guidelines

## 核心原则
- 本仓库采用 **Repo-as-Memory**：规矩、任务进度、关键决策与交接状态全部沉淀在仓库 Markdown 文件中，跨电脑与跨 Agent（Antigravity / Codex 等）共享。
- 未经用户明确确认，不擅自推翻 `docs/decisions.md` 中已拍板的决策。
- 不提交敏感信息（`.env`、密钥、个人隐私数据等）到 Git。

## 协作铁律（换电脑 / 换会话接力）
- **开工前**：先阅读 `docs/HANDOFF.md` 与 `docs/tasks.md`；需要背景时再按需阅读 `docs/decisions.md`、`docs/product-draft.md` 与 `docs/discussion.md`。
- **收尾前**：当用户要求同步或结束一轮工作时，使用 `.agents/skills/repo-sync/SKILL.md` 流程更新相关文档与 `docs/HANDOFF.md`，再执行 `git commit` 与 `git push`。

## 关键文档索引
- `docs/product-draft.md`：产品方案主文档（单一事实来源）
- `docs/decisions.md`：已拍板的关键决策与原因
- `docs/discussion.md`：持续讨论与头脑风暴纪要
- `docs/tasks.md`：任务看板（进行中 / 待办 / 已完成）
- `docs/HANDOFF.md`：最新接力交接条
```

---

## 2. `docs/tasks.md`

```markdown
# 工作任务清单（Tasks）

> 最后更新：YYYY-MM-DD

## 进行中（In Progress）
- [ ] （填写当前正在推进的任务、当前进度与卡点）

## 下一步待办（Next）
- [ ] （填写接下来优先要做的事项与验收标准）

## 已完成（Done）
- [x] （填写已完成事项与日期）
```

---

## 3. `docs/decisions.md`

```markdown
# 关键决策记录（Decisions）

> 只记录已经拍板的结论与原因，避免跨电脑或新会话反复推翻旧决定。

## YYYY-MM-DD
- **决策**：（一句话写清结论）
  - **原因**：（核心考量）
  - **影响**：（对产品/架构/后续开发的约束）
```

---

## 4. `docs/HANDOFF.md`

```markdown
# 交接状态（Handoff）

- **更新时间**：YYYY-MM-DD HH:MM
- **当前分支**：`main`
- **本轮完成**：
  - （1~3 条最核心的进展）
- **待确认 / 未决问题**：
  - （如有）
- **下一台电脑第一步**：
  - （明确可立刻执行的下一步）
```
