# Codex（OpenAI 官方编程 Agent）

> 各篇正文均对照 [OpenAI Codex 官方文档](https://learn.chatgpt.com/docs/) 核实（最近一次 2026-08-27，覆盖 Codex CLI v0.150.x 与桌面应用现行文档；旧地址 developers.openai.com/codex 已 308 重定向至此），版本以官方为准。

Codex 是 OpenAI 官方的编程 Agent——**桌面应用 + CLI + Cloud + SDK 四层产品矩阵**，和 Claude Code / OpenCode 构成当下终端编程的「三引擎」。本目录三篇：全平台安装、命令速查、三工具选型横评。想知道「该用哪个、何时混用」直接读第 3 篇。

## 本目录文件

| 文件 | 主题 |
|---|---|
| [01 安装与配置](./01-安装与配置.md) | 桌面应用 / CLI 全平台安装 + 模型配置 + 登录排错 |
| [02 命令速查](./02-命令速查.md) | Codex CLI 完整命令手册（含 `codex exec` 无头模式） |
| [03 与 CC/OpenCode 对比](./03-与CC-OpenCode对比.md) | 三工具分工选型：该用哪个、何时混用、怎么切换 |

## 先分清你要装哪一层

别把 Codex 当单一工具——按你的「工作界面」选层，方向才不错：

| 层级 | 适合谁 | 本仓库 |
|---|---|---|
| 桌面应用（ChatGPT desktop app） | 偏好 GUI、不想先碰终端 | [01 §安装桌面](./01-安装与配置.md) |
| Codex CLI | 终端老手、CI/CD、SSH 远程 | [01 §CLI](./01-安装与配置.md) + [02 命令速查](./02-命令速查.md) |
| Codex Cloud | 云端跑长任务、不想本地装 | [01 §Cloud 认证](./01-安装与配置.md) |
| SDK / IDE 扩展 | 嵌进产品、IDE 重度用户 | 不在本目录展开 |

**配置与凭据共用**：桌面应用与 CLI 读同一份 `~/.codex/` 配置与凭据、同一份 `AGENTS.md`，可共存——日常干重活用 CLI（快、可控），看 diff / 管线程切桌面应用（直观）。

**配套阅读**：[Claude Code 目录](../claude-code/) · [OpenCode 目录](../opencode/) · [三工具对比](./03-与CC-OpenCode对比.md)。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
