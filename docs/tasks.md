# 工作任务清单（Tasks）

> 最后更新：2026-12-27

## 进行中（In Progress）
- [ ] **本地隐私与数据安全方案讨论**（参考 `docs/discussion.md` 末尾议题）
  - 评估本地加密层级：标准 SQLite（系统保护 + 应用锁） vs SQLCipher 全库加密 + 沙盒媒体独立加密（含双端构建、性能与密钥失效恢复验证）。
  - 细化防窥与展示边界：除照片和数值外，称呼、药名、计时卡片、标签、搜索建议、后台快照如何联动隐藏；是否需要快速锁定与只读就医展示。
  - 设计加密备份与恢复容错：系统自动备份排除、媒体缓存处理、换机迁移、口令与完整性校验、恢复中断时的原数据回滚保护。

## 下一步待办（Next）
- [ ] **开发前低保真交互验证**：验证「记一下」快速记录、补录、同日调药与采血归属、时间卡片分享预览、加密恢复流程。
- [ ] **确认待定产品细节**：
  - 时间卡片分享是否扩展到单条生活小事与里程碑。
  - 采血时点自动估算规则与专业指南对照（成人 E2 / 总睾酮预设来源、版本、时间窗口）临床复核。
- [ ] **合入产品草案 v0.4**：完成隐私安全与上述细节确认后，将 `docs/discussion.md` 与 `docs/product-notes.md` 中确认的结论合并进 `docs/product-draft.md` v0.4（并移除原 v0.3 路线图中的服药提醒项）。
- [ ] **开发前环境检查与 Flutter 工程初始化**：确认本机 Flutter SDK / Xcode / Android Studio 环境，搭建 MVP 工程骨架。

## 已完成（Done）
- [x] 建立 Transtory 产品与技术设计草案 v0.1 → v0.3（`docs/product-draft.md`）（2026-12-24）
- [x] 完成首轮产品体验、主题时间轴、时间卡片分享、检查报告与 HRT 方案联动深度讨论（`docs/product-notes.md`、`docs/discussion.md`）（2026-12-24 ~ 2026-12-25）
- [x] 初始化私有 GitHub 仓库 `sak5ra1/Transtory` 并推送初始文档（2026-12-25）
- [x] 生成多电脑 Git 同步指南文档（`docs/Git多电脑同步Agent指南.docx`）并沉淀为跨 Agent Skill `.agents/skills/repo-sync/`（含方案 A 单写入者跨会话只读汇总）（2026-12-27）
- [x] 初始化仓库共享记忆体系（`AGENTS.md`、`docs/decisions.md`、`docs/tasks.md`、`docs/HANDOFF.md`）（2026-12-27）
