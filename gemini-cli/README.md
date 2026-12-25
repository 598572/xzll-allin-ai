# Gemini CLI（Google 开源终端 Agent）

> 各篇正文均对照 [geminicli.com/docs](https://geminicli.com/docs) 与官方仓库 [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) 核实（最近一次 2026-11-26），[07](./07-Antigravity-CLI与迁移.md) 另对照 [antigravity.google/docs](https://antigravity.google/docs)；版本以官方为准。

Gemini CLI 是 Google 开源的终端编程 Agent，和 Claude Code / Codex / OpenCode 同类——**开源的是客户端，不是后端**，认证方式决定配额、token caching 和适用条款。先说现状：按官方仓库 README 的公告，它现在面向持 Gemini Code Assist Standard / Enterprise 许可证的组织和 Google Cloud 上的 Code Assist for GitHub，外加付费的 Gemini API / Vertex key；没有免费层，个人免费账号和 Google AI Pro / Ultra 已于 2026-06-18 迁往 Antigravity CLI，个人用户该装什么、怎么迁移见 [07 Antigravity CLI 与迁移](./07-Antigravity-CLI与迁移.md)。本目录 7 篇：前 6 篇讲 Gemini CLI——装好并登录，带上项目记忆，再按需补配置沙箱、技能命令、MCP / Extensions / Hooks，直到把它塞进脚本，一次铺开；第 7 篇讲 Antigravity CLI 与迁移。

## 本目录文件

| 文件 | 主题 | 难度 |
|---|---|---|
| [01 安装与认证](./01-安装与认证.md) | 前置要求 + 安装方式全表与发布通道 + 认证方式全表 + 配额计费与模型 + 隐私条款 + 排障表 | 🟢 入门 |
| [02 GEMINI 与记忆](./02-GEMINI与记忆.md) | 四层记忆与三道闸：`GEMINI.md` 三级来源与合并顺序、写法与上限、`@file` 导入、自动记忆、`.geminiignore` 与受信任文件夹 | 🟡 上手 |
| [03 配置沙箱与企业管控](./03-配置沙箱与企业管控.md) | 配置七层优先级与四个设置文件、`settings.json` 键全表、五种沙箱、权限确认模式、策略引擎、三层管控与遥测 | 🔴 进阶 |
| [04 Skills 与自定义命令](./04-Skills与自定义命令.md) | 技能的五步运转与发现层级、`SKILL.md` 格式、从零做一个技能、自定义命令的写法、技能还是命令怎么选 | 🟡 上手 |
| [05 MCP、Extensions 与 Hooks](./05-MCP-Extensions与Hooks.md) | MCP 三种传输与 `mcpServers` 字段全表、Extension 打包分发与五步写一个、Hooks 事件全表与输入输出协议、IDE 集成与 ACP | 🔴 进阶 |
| [06 会话、计划与 Headless](./06-会话计划与Headless.md) | 内置工具全表、会话保存恢复分叉回退、Plan 模式 / worktree / 子 Agent、无头模式输入输出与退出码、命令与快捷键、从 Claude Code 迁移 | 🟡 上手 |
| [07 Antigravity CLI 与迁移](./07-Antigravity-CLI与迁移.md) | Gemini CLI 的现状、个人用户该装什么、怎么从 Gemini CLI 迁移 | 🟢 入门 |

## 学习路径

个人账号（免费、Google AI Pro / Ultra）先读 [07 Antigravity CLI 与迁移](./07-Antigravity-CLI与迁移.md)。组织账号按水平分三步走，不必一次读完：

1. **🟢 入门 · 装好、登录、跑通**：[01 安装与认证](./01-安装与认证.md)。
2. **🟡 上手 · 让它带着你的规矩干活**：[02 GEMINI 与记忆](./02-GEMINI与记忆.md) → [04 Skills 与自定义命令](./04-Skills与自定义命令.md) → [06 会话、计划与 Headless](./06-会话计划与Headless.md)。
3. **🔴 进阶 · 管住边界、接上外部、打包分发**：[03 配置沙箱与企业管控](./03-配置沙箱与企业管控.md) → [05 MCP、Extensions 与 Hooks](./05-MCP-Extensions与Hooks.md)。

## 先分清你要解决什么

同是七篇，带着不同问题进来，第一站不一样：

| 你的情况 | 先读哪篇 |
|---|---|
| 个人免费账号或 Google AI Pro / Ultra，不知道还能不能用 Gemini CLI、该装什么 | [07 Antigravity CLI 与迁移](./07-Antigravity-CLI与迁移.md) |
| 第一次装，卡在登录、地区或配额 | [01 安装与认证](./01-安装与认证.md) |
| 想让它记住项目约定和编码风格 | [02 GEMINI 与记忆](./02-GEMINI与记忆.md) |
| 同一段提示词每周都在重打 | [04 Skills 与自定义命令](./04-Skills与自定义命令.md) |
| 不放心它改文件、跑命令 | [03 配置沙箱与企业管控](./03-配置沙箱与企业管控.md) |
| 要接内部工具，或把一套配置发给全组 | [05 MCP、Extensions 与 Hooks](./05-MCP-Extensions与Hooks.md) |
| 想放进脚本、CI 或定时任务 | [06 会话、计划与 Headless](./06-会话计划与Headless.md) |

**同类可并存，凭证不互通**：Gemini CLI 与 Claude Code / Codex / OpenCode 可以并装、按项目选用；但它的 OAuth 凭证不能拿给别的 Agent 去访问后端服务——第三方 Agent 想用 Gemini 模型，走 Vertex AI 或 Google AI Studio 的 API key。

**配套阅读**：[Claude Code 目录](../claude-code/) · [Codex 目录](../codex/)（[三工具对比](../codex/03-与CC-OpenCode对比.md)里的「第四个选项：Gemini CLI」）· [OpenCode 目录](../opencode/) · [开源编程 Agent 横评](../推荐开源项目/03-开源编程Agent横评.md)。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
