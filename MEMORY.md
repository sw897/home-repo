# Shared Core Memory

仅保留跨 Agent、跨项目高频复用的核心指针与已确认事实；具体业务上下文留在对应项目。

## 入口导航

- [USER.md](USER.md)：个人画像与稳定协作偏好。
- [AGENTS.md](AGENTS.md)：Home Repo 维护规范与 `aak` 资产流转边界。
- [共享工作约定](memory/shared/workflow-conventions.md)：文档交付、Git 检查点与三类数据归属基线。
- [项目导航](agents/projects.md)：常用示例项目与公开工具仓库入口。
- [技能索引](skills/README.md)：已审阅入库的可复用技能清单。
- [来源登记](memory/sources.md)：共享记忆条目的确认来源与日期。

## 核心原则备忘

- 用户当前指令与目标项目 `AGENTS.md` 优先级高于历史共享记忆。
- 凭据、本机绝对路径、原生会话日志与大型本地数据库一律留在 `.local/`，不进入本仓库。
