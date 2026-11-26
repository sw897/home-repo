# Agent Integration Notes（脱敏示例）

记录当前选择接入 Home Repo 的客户端类型与管理约定；本机安装路径、实例别名与认证状态保留在忽略的 `.local/config.json`，不写入本仓库。

| 客户端 | 角色定位 | 技能接入方式 | 备注 |
| --- | --- | --- | --- |
| Codex | 工程项目、终端脚本与代码验证 | 原生自动发现 `.agents/skills/` 或经 `aak deploy` 同步独立副本 | 全局指令入口经 `aak attach` 关联 |
| WorkBuddy | 桌面办公文档与资料整理 | 通过独立技能目录导入或 `aak share` 分发 | 与项目工作空间配合使用 |
| Claude Code | 复杂代码审阅与长程推理 | 独立技能副本与 `aak` 同步 | 按需分发所需技能子集 |
