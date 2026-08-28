# OpenCode（开源自托管首选）

> 各篇正文均对照 [opencode.ai/docs](https://opencode.ai/docs) 核实（最近一次 2026-08-27，对应官网 `Last updated: Aug 26, 2026`）；OpenCode 迭代较快，版本以官方为准。

OpenCode（OC）是开源的终端 AI 编程 Agent——**开源、自托管、模型自由**。TUI / Desktop / Web / CLI / SDK 多种形态，底层一个 local server，Provider 层接 75+ 模型（含本地与国产）。本目录 16 篇详解 + 914 行命令速查 + 从 Claude Code 迁移对照，讲清它是 CC 的最强开源自托管替代。

## 第一次怎么读

先 [01-安装与配置](./01-安装与配置.md) 把模型跑通，再回头啃组件。顺序建议：AGENTS.md（03）→ Provider（04）→ Command（06）/ Skill（05）→ 其余按需。**八个组件不用一次学完，先用两块撑起日常，剩下按场景补**。从 CC 迁移的直接看 [11-从CC迁移](./11-从CC迁移.md)。

## 八大组件

| 组件 | 一句话主题 | 详解 |
|---|---|---|
| [AGENTS.md](./03-AGENTS.md) | 项目规则文件，优先于 CLAUDE.md | |
| [Provider](./04-Provider.md) | 模型提供方，模型层开放的载体（75+ provider） | |
| [Skill](./05-Skill.md) | 可复用工作流，按需加载（与 CC 互通） | |
| [Command](./06-Command.md) | 自定义斜杠命令，覆盖内置命令 | |
| [Permission](./07-Permission.md) | 权限控制，allow/ask/deny 三段安全闸 | |
| [MCP](./08-MCP.md) | 外部连接，与 Claude Code 协议互通 | |
| [Agent](./09-Agent.md) | 子代理（主 / 子），内置 Build/Plan/General/Explore/Scout | |
| [Plugin](./10-Plugin.md) | 插件，hook 事件扩展 OpenCode 行为 | |

## 其余正文

| 文件 | 主题 |
|---|---|
| [01 安装与配置](./01-安装与配置.md) | 安装 + 多模型配置 + 第一次跑通 |
| [02 组件总览](./02-组件总览.md) | 八大组件一图看懂全局（含手绘架构图） |
| [11 从 CC 迁移](./11-从CC迁移.md) | 迁移而非翻译——一张对照表平滑切换 |
| [12 命令速查表](./12-命令速查表.md) | 914 行完整命令与配置语法检索 |
| [13 配置详解](./13-配置详解.md) | 8 层优先级 + `OPENCODE_CONFIG_DIR` + 字段总表 |
| [14 内置工具](./14-内置工具.md) | 13 个内置工具 + 权限三态 + `apply_patch` 踩坑 |
| [15 快捷键与 TUI](./15-快捷键与TUI.md) | Leader key + 完整快捷键表 + which-key |
| [16 CLI 与 SDK](./16-CLI与SDK.md) | CLI 子命令 + `opencode serve` + `@opencode-ai/sdk` 编程 |

**配套阅读**：[Claude Code 目录](../claude-code/)（闭源旗舰，含 [命令速查](../claude-code/12-命令速查表.md)）· [Codex 三工具横评](../codex/03-与CC-OpenCode对比.md) · [Loop 工程](../loop工程/)。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
