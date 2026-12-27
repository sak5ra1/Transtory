# Transtory Agent Guidelines

## 项目定位与核心原则
- **项目**：Transtory —— 面向跨性别及多元性别群体的、私密且温暖的 Transition 成长记录与健康档案跨平台移动应用（Flutter：iOS + Android）。
- **设计原则**：
  1. **隐私优先（Privacy First）**：纯本地优先（Local-First），零强制账号，媒体隔离，支持应用锁、防窥模糊与加密备份。
  2. **高度包容（Inclusive by Design）**：不预设二元路径或医疗路径，允许按需隐藏医疗/方案模块。
  3. **记录轻、回看顺**：聚焦个人记录与回顾，不做社交广场，不做逐次服药打卡、漏服统计或服药提醒。
  4. **医疗免责边界**：仅提供记录、换算、参考对比与趋势可视化，不提供诊断或调药建议。
- **阶段边界**：当前仍处于**产品草案与隐私/安全方案打磨阶段**，尚未进入 Flutter 编码；在用户明确拍板合入 v0.4 之前，保留 `docs/product-draft.md`（v0.3）作为对照基线，不擅自覆盖。
- **决策尊重**：未经用户明确确认，不擅自推翻 `docs/decisions.md` 中已拍板的决策。
- **仓库卫生**：绝不提交 `.env`、密钥/证书/Token、个人隐私数据或无关构建缓存到 Git。

## 协作铁律（多电脑 / 多 Agent 共享记忆）
本仓库采用 **Repo-as-Memory**，所有规则、任务进度、关键决策与交接状态均以 Markdown 沉淀在仓库内，供不同电脑与不同 Agent（Antigravity、Codex 等）共享：
- **开工前**：先阅读 `docs/HANDOFF.md` 与 `docs/tasks.md`；需要背景时再按需阅读 `docs/decisions.md`、`docs/discussion.md`、`docs/product-notes.md` 与 `docs/product-draft.md`。
- **收尾前**：当用户要求同步、收尾或换电脑交接时，按 `.agents/skills/repo-sync/SKILL.md`（`/repo-sync`）流程执行：**单写入者只读汇总本会话与同工作区其他聊天进展 → 更新共享记忆文档 → 安全检查 → `git commit` 与 `git push`**。

## 关键文档索引
- `docs/product-draft.md`：产品与技术设计主草案（当前基线 v0.3）
- `docs/discussion.md`：产品讨论纪要（精炼取舍与下次议题）
- `docs/product-notes.md`：详细产品设计与页面示例笔记
- `docs/decisions.md`：已拍板的关键决策与原因
- `docs/tasks.md`：工作任务看板（进行中 / 下一步待办 / 已完成）
- `docs/HANDOFF.md`：最新接力交接条（5~10 行）
- `.agents/skills/repo-sync/SKILL.md`：一键同步与跨电脑接力 Skill
