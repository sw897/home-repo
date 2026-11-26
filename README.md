# home-repo（个人 Agent Home Repo 脱敏示例库）

这是一个基于 [AgentAssetKit（`aak`）](https://github.com/sw897/agent-asset-kit) 构建的**完全脱敏、公开可浏览的个人 Agent Home Repo 示例库**，用于演示跨 Agent、跨设备的个人资产组织方式。

> 本仓库仅包含面向教学与示范的脱敏结构与示例技能，不含任何真实个人隐私、项目源码、客户原件、凭据、Token 或本机绝对路径。

## 目录结构与职责边界

| 目录 / 文件 | 职责 | 是否入 Git |
| --- | --- | --- |
| `AGENTS.md` | Home Repo 维护规则与安全红线（`aak init` 生成） | 是 |
| `USER.md` | 个人画像与跨项目稳定偏好（交付语言、格式、确认习惯） | 是 |
| `MEMORY.md` | 简短的共享核心记忆与查阅入口 | 是 |
| `memory/shared/` | 有来源记录的共享工作约定明细 | 是 |
| `memory/inbox/` | 待核实、待归档的临时备忘 | 是 |
| `agents/` | 跨项目导航索引（`projects.md`）与客户端接入说明 | 是 |
| `skills/` | 已审阅入库的可复用技能包、分类索引与版本清单（`manifest.json` / `releases.json`） | 是 |
| `templates/` | 新项目 `AGENTS.md` 模板与项目索引模板 | 是 |
| `.local/`、`artifacts/` | 本机克隆路径映射、客户端配置、验证产物与备份 | 否（`.gitignore` 屏蔽） |

## 三类数据的归属原则

1. **进个人 Home Repo（本仓库）**：跨项目复用的个人偏好、共享记忆、已验证的通用 Skill、项目模板与公开导航索引。
2. **留在具体项目仓库**：项目专属 `AGENTS.md`、业务代码、客户需求、测试数据与项目内阶段产物。
3. **仅留本机 `.local/`**：设备路径映射（`.local/project-paths.md`）、API Key / 凭据、本地知识库索引文件与原生客户端运行状态。

## 常用 `aak` 命令示例

```sh
# 1. 安装 aak 并查看完整操作指南
uv tool install --reinstall "git+https://github.com/sw897/agent-asset-kit.git@main"
aak guide

# 2. 离线校验本库结构、技能哈希与声明完整性
aak --root . audit --library-only

# 3. 单个技能的试用、回流与跨客户端分享（在日常项目中直接执行）
aak try ./skills/custom/case-doc-intake --to codex
aak save case-doc-intake --from codex --dry-run
aak share case-doc-intake --to claude
```
