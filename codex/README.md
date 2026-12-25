# Codex（OpenAI 官方编程 Agent）

> 各篇正文均对照 [OpenAI Codex 官方文档](https://learn.chatgpt.com/docs/) 核实（最近一次 2026-11-24，覆盖 Codex CLI `0.159.0` 与桌面应用现行文档；旧地址 developers.openai.com/codex 已 308 重定向至此），版本以官方为准。

Codex 是 OpenAI 官方的编程 Agent——**桌面应用 + CLI + Cloud + SDK + IDE 扩展 五层产品矩阵**，和 Claude Code / OpenCode 构成当下终端编程的「三引擎」。本目录 14 篇（含 727 行命令速查）：装好只是起点，从命令与选型，到项目记忆、配置、技能、MCP 与 Hooks，再到沙箱安全、云端自动化、SDK 与企业管控，一次铺开。想知道「该用哪个、何时混用」直接读第 3 篇。

## 本目录文件

| 文件 | 主题 | 难度 |
|---|---|---|
| [01 安装与配置](./01-安装与配置.md) | 桌面应用 / CLI 全平台安装 + 认证 + 套餐与模型 + 登录排错 | 🟢 入门 |
| [02 命令速查](./02-命令速查.md) | Codex CLI 完整命令手册：主命令、全局与 exec flags、TUI 斜杠命令与快捷键，727 行 | 🟢 入门 |
| [03 与 CC/OpenCode 对比](./03-与CC-OpenCode对比.md) | 三工具能力对照与场景选型：该用哪个、何时混用、怎么迁移，附第四个选项 Gemini CLI | 🟢 入门 |
| [04 AGENTS 与记忆](./04-AGENTS与记忆.md) | 指令链的发现与合并、写法规范、Memories 与 Computer History、从别的 Agent 导入 | 🟡 上手 |
| [05 配置详解](./05-配置详解.md) | `config.toml` 七层优先级 + Profile + 全量键位与环境变量 + permission profiles | 🟡 上手 |
| [06 Skills 与插件](./06-Skills与插件.md) | 技能的写法与发现位置、Record & Replay、插件的安装与构建、与 Claude Code 的对应 | 🟡 上手 |
| [07 MCP 与 Hooks](./07-MCP与Hooks.md) | `mcp_servers` 字段全表与 OAuth、Hooks 生命周期事件与处理器、旧 `mcp-server` 的迁移 | 🟡 上手 |
| [08 沙箱审批与安全](./08-沙箱审批与安全.md) | 威胁模型、沙箱模式 × 审批策略、各平台实现、Rules、Auto-review、网络边界与推荐组合 | 🔴 进阶 |
| [09 Cloud 与自动化](./09-Cloud与自动化.md) | Codex Cloud 环境与任务、Scheduled tasks、GitHub Action、PR 审查、Linear / Slack 入口 | 🟡 上手 |
| [10 桌面应用与 IDE](./10-桌面应用与IDE.md) | Chat / Work / Codex 怎么分工，桌面应用 / IDE 扩展 / 命令行怎么选；设置与快捷键、worktree、长任务 | 🟢 入门 |
| [11 SDK 与非交互](./11-SDK与非交互.md) | `codex exec` 无头模式、TypeScript / Python SDK、App Server、access token 与 service account | 🔴 进阶 |
| [12 企业管控与网关](./12-企业管控与网关.md) | 托管配置、模型出口（网关 / Bedrock / Vertex AI）、合规审计、机器身份、Windows 批量部署 | 🔴 进阶 |
| [13 浏览器与 Computer Use](./13-浏览器与Computer-Use.md) | 内置浏览器、浏览器扩展、Computer Use、Appshots 的分工与权限边界，WebMCP 与企业策略 | 🟡 上手 |
| [14 ChatGPT Work 与 dots](./14-ChatGPT-Work与Dots.md) | Chat / Work / Codex 的委派分工、长任务、dots 常驻 Agent、Team Tasks、模型与套餐 | 🟡 上手 |

## 学习路径

按水平分四步走，不必一次读完：

1. **🟢 入门 · 装好、会用、会选**：[01 安装与配置](./01-安装与配置.md) → [02 命令速查](./02-命令速查.md)。偏好图形界面的加读 [10 桌面应用与 IDE](./10-桌面应用与IDE.md)；还在选工具的直接看 [03 与 CC/OpenCode 对比](./03-与CC-OpenCode对比.md)。
2. **🟡 上手 · 让它按你的规矩干活**：[04 AGENTS 与记忆](./04-AGENTS与记忆.md) → [05 配置详解](./05-配置详解.md) → [06 Skills 与插件](./06-Skills与插件.md) → [07 MCP 与 Hooks](./07-MCP与Hooks.md)。
3. **🟡 上手 · 把活交给云端和桌面**：[09 Cloud 与自动化](./09-Cloud与自动化.md) → [13 浏览器与 Computer Use](./13-浏览器与Computer-Use.md) → [14 ChatGPT Work 与 dots](./14-ChatGPT-Work与Dots.md)。
4. **🔴 进阶 · 上线前与团队化**：[08 沙箱审批与安全](./08-沙箱审批与安全.md) → [11 SDK 与非交互](./11-SDK与非交互.md) → [12 企业管控与网关](./12-企业管控与网关.md)。

## 先分清你要装哪一层

别把 Codex 当单一工具——按你的「工作界面」选层，方向才不错：

| 层级 | 适合谁 | 本仓库 |
|---|---|---|
| 桌面应用（ChatGPT desktop app） | 偏好 GUI、不想先碰终端 | [01 安装](./01-安装与配置.md) + [10 桌面应用与 IDE](./10-桌面应用与IDE.md) |
| Codex CLI | 终端老手、CI/CD、SSH 远程 | [01 安装](./01-安装与配置.md) + [02 命令速查](./02-命令速查.md) |
| Codex Cloud | 云端跑长任务、不想本地装 | [01 认证](./01-安装与配置.md) + [09 Cloud 与自动化](./09-Cloud与自动化.md) |
| SDK / IDE 扩展 | 嵌进产品、IDE 重度用户 | [11 SDK 与非交互](./11-SDK与非交互.md) / [10 桌面应用与 IDE](./10-桌面应用与IDE.md) |

**配置与凭据共用**：桌面应用与 CLI 读同一份 `~/.codex/` 配置与凭据、同一份 `AGENTS.md`，可共存——日常干重活用 CLI（快、可控），看 diff / 管线程切桌面应用（直观）。

**配套阅读**：[Claude Code 目录](../claude-code/) · [OpenCode 目录](../opencode/) · [Gemini CLI 目录](../gemini-cli/) · [三工具对比](./03-与CC-OpenCode对比.md)。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
