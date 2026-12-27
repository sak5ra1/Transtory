---
name: repo-sync
description: >-
  Sync agent rules, tasks, discussion notes, decisions, and handoff state into
  Git repository Markdown files, then safely commit and push (or pull and resume
  context on another computer). Automatically checks active subagents and reads
  sibling agent chats in the same Orca workspace (Single-Writer synthesis) so
  nothing is missed and no file edits collide. Use when the user asks to
  "一键同步", "同步并 push", "收尾提交", "更新交接文档并 commit push",
  "更新记忆文件", "换电脑同步", "拉取并接力继续", or invokes `repo-sync`.
---

# Repo Sync（多电脑 / 多 Agent 共享记忆同步）

把 Git 仓库作为所有电脑与所有 Agent（Antigravity、Codex 等）的共享大脑（Repo-as-Memory）。将本轮形成的规则、任务状态、讨论纪要、关键决策与交接摘要沉淀为仓库内 Markdown 文件，再执行安全的 `git commit` 与 `git push`。

**单写入者原则（Single Writer）**：谁被触发执行 `repo-sync`，谁就作为本轮同步的**唯一写入者**——先只读收集本会话 subagent 与同工作区其他聊天（如旁边的 Codex）的近期进展，统一去重合并进仓库文档后再提交推送，既不遗漏任何一方的讨论，也避免多 Agent 并发改写同一文件产生冲突。

本 skill 支持两种模式：
- **模式 A：收尾同步并推送（默认）**——跨会话只读收集 → 更新共享记忆文档 → 安全检查 → `git commit` → `git push`。
- **模式 B：换电脑开工恢复**——当用户刚切到另一台电脑说“拉取同步 / 接力继续”时，执行 `git pull` 并读取上下文快速复述进度。

---

## 核心维护文件职责分工

| 文件路径 | 职责 | 更新策略 |
| :--- | :--- | :--- |
| `AGENTS.md` | 给 Agent 定的项目规矩、开发约束与协作铁律 | 仅当新增或修改了规则/约束时更新；缺失时按模板创建 |
| `docs/discussion.md` | 阶段性讨论过程、发散想法与取舍记录 | 合并本会话与同工作区其他聊天的新讨论；过长时提示归档至 `docs/archive/` |
| `docs/decisions.md` | 已拍板的关键决策（结论 + 原因），防止新会话推翻旧结论 | 仅记录已确认拍板的决策；缺失时按模板创建 |
| `docs/product-draft.md` | 产品方案主文档（单一事实来源） | 仅当用户明确拍板合入主草案时更新，不擅自覆盖未定方案 |
| `docs/tasks.md` | 工作任务看板（进行中 / 下一步待办 / 已完成） | 每次收尾同步勾选完成项、更新当前卡点与后续待办 |
| `docs/HANDOFF.md` | 5~10 行最新接力交接条 | **每次收尾必覆写刷新**，供下一台电脑/新会话秒接上下文 |

> 若项目内存在其他与当前任务相关的笔记（如 `docs/product-notes.md`），遵循同样原则：尊重并融合已有改动，不覆盖用户或其他 Agent 尚未拍板的草稿。
> 缺失文件的初始化骨架见 [templates.md](./references/templates.md)。

---

## 模式 A：收尾同步并推送（默认流程）

### 步骤 1：检查仓库状态与缺失文件
1. 在仓库根目录运行：
   ```bash
   git status -sb && git remote -v
   ```
2. 若配置了远端，先运行 `git fetch --prune` 检查当前分支是否落后于远端：
   - 如果远端领先且存在冲突风险，**先告知用户**并确认是 `git pull --rebase` 还是先本地 commit，切勿强推。
3. 检查 `AGENTS.md`、`docs/tasks.md`、`docs/decisions.md`、`docs/discussion.md`、`docs/HANDOFF.md` 是否存在；对于缺失的文件，参考 [templates.md](./references/templates.md) 创建初始内容（不覆盖已有文件）。

### 步骤 2：只读收集本会话 Subagent 与同工作区其他聊天进展（方案 A）
在修改任何共享文档前，先确保没有遗漏其他 Agent 产出的结论，也避免在对方正在改文件时抢写：

1. **检查本会话派出的 Subagent / Worker**
   - 若当前 Agent 支持 subagent 管理工具（如 `manage_subagents` 的 `list`），检查是否有仍在运行的直接 subagent。
   - 若有正在运行中的 subagent：暂停并提醒用户，询问“等它汇报完再同步，还是先按当前状态提交”。
   - 若均已结束：将它们已汇报的结果纳入本次汇总范围。
2. **只读扫描同工作区内的其他平级聊天（Orca 环境）**
   - 仅当处于 Orca 环境（`$ORCA_CLI_COMMAND` 已设置或可执行 `orca`）时执行；非 Orca 环境直接跳过此步。
   - 解析 CLI 路径并列出当前工作区的所有聊天/Agent：
     ```bash
     ORCA="${ORCA_CLI_COMMAND:-orca}"
     "$ORCA" agent list --worktree current --json
     ```
   - 过滤掉当前自身会话，检查其余同工作区会话的 `state`：
     - 若存在 `state == "working"` 的其他会话：先暂停并告知用户（列出其 agent 类型与标题），询问是要等它本轮回复/改文件结束，还是忽略其未完成回合先同步。
     - 对其余已完成/空闲（`done` / `waiting` / `blocked`）且近期有更新的同工作区会话，**只读拉取**近期对话记录（绝不发送消息打断或让对方并行改文件）：
       ```bash
       "$ORCA" agent read orca_session_id:<orcaSessionId> --limit 20
       ```
   - 与仓库中已有的 `docs/` 文件内容对照去重：只提取**尚未落盘**的新增讨论、新达成的决策、新发现的待办或已完成的任务项。

### 步骤 3：由当前 Agent 统一更新共享记忆文档
汇总「当前会话 + 已完成 subagent + 同工作区其他聊天的新增结论 + 工作区实际改动」，按职责写入对应文档：
1. **`AGENTS.md`**：如有新约定的规范、禁区或工作流，补充进去；确保包含“开工先读 `docs/HANDOFF.md` 与 `docs/tasks.md`，收尾更新文档并推送”的铁律。
2. **`docs/discussion.md`**：整理本轮来自各会话的有效讨论与未决问题，避免原样粘贴冗长流水账，可简短注明来源（如“Codex 评审补充”）。
3. **`docs/decisions.md`**：把本轮已经拍板的结论按 `日期 + 决策 + 原因` 记录下来。
4. **`docs/product-draft.md`**：仅当本轮明确要求或已确认合入主草案时更新，并记录迭代版本号。
5. **`docs/tasks.md`**：更新 `进行中`、`下一步待办`、`已完成` 三栏。
6. **`docs/HANDOFF.md`**：覆写为简明的最新交接条（5~10 行），包含：更新时间、当前分支、本轮完成项（含汇总自其他会话的进展）、待确认问题、下一台电脑开工第一步。

### 步骤 4：提交前安全与卫生检查
1. 运行 `git status --short` 与 `git diff --stat` 审阅全部待提交改动。
2. **禁止提交敏感或垃圾文件**：若发现 `.env`、密钥/证书/Token、`*.pem`、`.DS_Store`、临时缓存或大体积无关二进制文件出现在未跟踪列表，不要把它们 `git add`，并提醒用户补充 `.gitignore`。
3. 确认本次只暂存有意义的改动文件（优先明确路径或排除敏感文件后再暂存）。

### 步骤 5：Commit 并 Push
1. 若工作区有改动：
   - 暂存确认后的文件并提交，commit message 简明概括本轮实质变更（例如：`docs(sync): update tasks, decisions, and handoff` 或结合代码变更说明）。
2. 检查是否有待推送的提交：
   - 若远端存在且当前分支已绑定 upstream，执行 `git push`。
   - 若尚未绑定 upstream，执行 `git push -u origin <current-branch>`。
   - **绝不**在未经用户明确授权时执行 `git push --force`。
3. 若没有远端或 push 失败（如网络、权限、远端领先），保留本地提交并如实报告具体错误及恢复命令。

### 步骤 6：输出同步回执
用简洁列表向用户汇报：
- 本次汇总了哪些会话来源（本会话 + 扫描到的同工作区其他聊天，如无则注明）
- 本次新建/更新了哪些文档及核心改动摘要
- Commit hash 与提交说明、Push 状态（分支与远端）
- 附上一句可直接复制到另一台电脑新聊天里的开工提示：
  > 先 `git pull`，然后读 `AGENTS.md`、`docs/HANDOFF.md` 和 `docs/tasks.md`，我们接着上次继续。

---

## 模式 B：换电脑开工恢复（Pull & Resume）

当用户刚切到另一台电脑、要求“拉取并接着上次继续”时执行：

1. 运行 `git status -sb` 检查工作区：
   - 工作区干净时，执行 `git pull --ff-only`。
   - 工作区有未提交改动或无法 fast-forward 时，先暂停并向用户说明，避免覆盖本地进度。
2. 按顺序阅读：`AGENTS.md` → `docs/HANDOFF.md` → `docs/tasks.md`（如接手涉及历史决策或近期讨论，再按需查阅 `docs/decisions.md` 与 `docs/discussion.md`）。
3. 用 3~5 行简短复述：
   - 上次停在哪里
   - 目前未决的关键问题
   - 建议立刻开始的下一步
