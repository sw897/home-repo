# 项目入口索引（脱敏示例）

跨项目协作时按任务查阅相关条目；本机实际克隆路径记录在被 Git 忽略的 `.local/project-paths.md` 中，不在此写入真实本机路径或凭据。

| 项目 | 用途 | 仓库地址 | 约定入口 | 关联项目 |
| --- | --- | --- | --- | --- |
| agent-asset-kit | 个人 Agent 资产管理 CLI（`aak`） | `https://github.com/sw897/agent-asset-kit` | `README.md` | home-repo |
| mcplink | 多 MCP Server 聚合与 MCP 转 CLI 网关 | `https://github.com/sw897/mcplink` | `README.md` | agent-asset-kit |
| CognexWork（示例本地项目） | 案例资料解包、需求核对与本地知识库实操 | 本地项目（路径见 `.local/project-paths.md`） | `AGENTS.md` | VisionProLab |
| VisionProLab（示例本地项目） | VisionPro VPP 诊断、构建 CLI 与验证实操 | 本地项目（路径见 `.local/project-paths.md`） | `AGENTS.md` | CognexWork |
