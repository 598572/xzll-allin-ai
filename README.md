<div align="center">

<img src="./assets/banner.png" alt="XZLL · AI 开发工具中文指南"/>

**All in AI** —— 把 AI 编程工具一次性讲透的中文仓库

[![口号](https://img.shields.io/badge/无废话-源自官网核实-DC2626)](#-质量红线) [![License](https://img.shields.io/badge/License-MIT-green)](./LICENSE) [![ stars](https://img.shields.io/github/stars/598572/xzll-allin-ai?style=social&label=%E7%82%B9%E4%B8%AAStar)](https://github.com/598572/xzll-allin-ai/stargazers)

每条命令、每个参数都对照官方文档核实并标注日期——查得到出处，用得放心。

</div>

---

## ⚡ 30 秒上手

不想看字？复制这条命令，装完就能干活：

```bash
# macOS / Linux / WSL —— 装 Claude Code（原生二进制，无需 Node）
curl -fsSL https://claude.ai/install.sh | bash

# Windows PowerShell
irm https://claude.ai/install.ps1 | iex
```

进你的项目目录敲 `claude`，浏览器登一次账号即可开始对话。想看完整安装姿势（多系统 / 国产模型配置 / 登录排错）→ [Claude Code 安装与配置](./claude-code/01-安装与配置.md)。

## 🧰 十二武器库

| | 目录 | 一句话介绍 |
|---|---|---|
| 🤖 | [**Claude Code**](./claude-code/) | 终端编程主力：安装 → 28 篇详解 → 906 行命令速查 |
| 🔓 | [**OpenCode**](./opencode/) | 开源自托管首选：21 篇详解 + 从 Claude Code 平滑迁移 |
| 🦾 | [**Codex**](./codex/) | OpenAI 官方编程 Agent：14 篇（含命令速查）+ 三工具选型横评 |
| ✨ | [**Gemini CLI**](./gemini-cli/) | Google 开源终端编程 Agent，现面向持 Code Assist Standard / Enterprise 许可证的组织（个人免费与 Google AI Pro / Ultra 已于 2026-06-18 迁往 Antigravity CLI）：7 篇，从安装认证、项目记忆到沙箱、Skills、MCP、无头模式与 Antigravity CLI 迁移 |
| 🧬 | [**Hermes & OpenClaw**](./hermes/) | 自我改进型 Agent + 消息平台 AI 助手，11 篇 |
| 🧠 | [**Obsidian**](./obsidian/) | 本地知识库 AI 化，9 篇：插件全景 / MCP+RAG / 本地零云端 / CLI 与 Bases |
| ♾️ | [**Loop 工程**](./loop工程/) | 把一次性任务升级成长期自动化，5 篇 |
| 📝 | [**Prompt 工程**](./prompt工程/) | 从咒语到上下文工程，11 篇：记忆设计 / 结构化模式 / 预算管理 / 反模式 |
| 🦙 | [**本地模型**](./本地模型/) | Ollama 到 vLLM 生产级部署，国产模型横评，接回编码工具，12 篇 |
| 🏗️ | [**Agent 开发**](./agent开发/) | 亲手造一个真 Agent，18 篇：循环 / 工具编排 / RAG 工程 / 评测上线 |
| 🕸️ | [**Agent 框架**](./agent框架/) | LangChain 与 LangGraph 实战，17 篇：组件 / 图编排 / 多 Agent / 持久化 |
| 🌟 | [**推荐开源项目**](./推荐开源项目/) | AI Agent 方向 95 个开源项目速查 + GitHub 月榜盘点 + 开源编程 Agent 横评，3 篇 |

> 📝 Prompt 工程、🦙 本地模型、🏗️ Agent 开发三个目录正文已齐全；🕸️ Agent 框架目录正文已齐全。2026-11-24 这一轮按官方文档快照全书重核（作者亲测清单 `claude-code/13` 保持原样），并新增了 Gemini CLI 目录。2026-11-17 完成一轮全仓硬核化增补（协议原理/安全攻防/量化引擎/框架选型等 5 个新篇 + 30 余篇机制层扩容，涉及时效的部分按当日官方文档复核）；工具更新较快，遇不一致以官方为准。

<div align="center">

<img src="./assets/tool-picker.png" width="700" alt="工具选型决策树"/>

<sub>不知道从哪个开始？从「你想干嘛」出发，一图定工具。</sub>

</div>

## 🧭 按场景导航

不知道从哪下手？先看你当前的场景，第一站就不同：

| 场景 | 目标 | 推荐起点 |
|---|---|---|
| 🆕 刚接触 AI 编程工具 | 装一个能跑的，完成第一个任务 | [Claude Code 安装与配置](./claude-code/01-安装与配置.md) → [组件总览](./claude-code/02-组件总览.md) |
| 💻 已在使用 Claude Code | 提升效率、切换模型、避开常见坑 | [设置与权限](./claude-code/14-设置与权限.md) · [Skills 精选](./claude-code/13-Skills与MCP精选.md) |
| 🔓 计划脱离闭源方案 | 采用开源替代，迁移现有习惯 | [OpenCode](./opencode/) → [从 CC 迁移](./opencode/11-从CC迁移.md) |
| 👥 团队需建立规范 | 权限管控、沙箱隔离、自动化流程 | [设置与权限](./claude-code/14-设置与权限.md) · [Hooks](./claude-code/07-Hooks.md) |
| 🏗️ 希望深入 Agent 原理 | 手写 Agent，理解底层运作 | [Agent 开发](./agent开发/) → [全景总纲](./agent开发/00-Agent全景总纲.md) |
| 🧠 需要知识库与 RAG | 本地笔记 + 可问答知识库 | [Obsidian](./obsidian/) → [MCP+RAG](./obsidian/03-MCP与RAG知识库.md) |
| 🦙 需要本地部署模型 | 数据本地化、离线运行 | [本地模型](./本地模型/) → [本地化决策](./本地模型/01-为什么要本地化.md) |

已明确目标？直接使用上方武器库按目录进入。

## 💎 这里和官网的区别

官网教你「怎么装」，这里还告诉你「怎么选、别踩什么坑」：

| 官网不会给你的 | 直达 |
|---|---|
| **三工具横评选型**（该用哪个？何时混用？） | [Codex 与 CC/OC 对比](./codex/03-与CC-OpenCode对比.md) |
| **亲测精选**（真正好用的 Skill + MCP 清单） | [Skills 与 MCP 精选](./claude-code/13-Skills与MCP精选.md) |
| **中文聚合直达**（十二个目录一个仓库看全） | 上方「十二武器库」按需进入 |
| **开源生态雷达**（这个月大家在用什么） | [GitHub 月榜盘点](./推荐开源项目/02-GitHub月榜盘点.md) |

## 🎁 必读五篇

刚进来不知道看啥？先吃这五篇最干的：

1. 🏗️ [Claude Code 组件总览](./claude-code/02-组件总览.md) —— 九大组件一图看懂全局
2. 🔐 [设置与权限](./claude-code/14-设置与权限.md) —— 一次工具调用的三色评估，权限机制彻底讲透
3. 🛡️ [Hooks](./claude-code/07-Hooks.md) —— 让规则变成硬约束，而不是建议
4. 🚪 [从 CC 迁移 OpenCode](./opencode/11-从CC迁移.md) —— 已有 Claude Code 习惯？一张对照表平滑切换
5. ♻️ [Loop 工程实战](./loop工程/01-loop工程实战.md) —— 任务跑完还想让它自己接着跑？从这里开始

## 📝 掘金精选

仓库里的文档是沉淀版，掘金上是持续更新的实战直播——同一套打法，两种形态：

**AI 编程 & Agent**

| 文章 | 热度 |
|---|---|
| 🔥 [别再裸用 Claude Code 了！32 个亲测 Skills + 8 个 MCP，开发效率直接拉满！](https://juejin.cn/post/7620060655607857178) | 836 赞 · 8.7w 阅读 |
| [用好 CC，事半功倍！Claude Code 命令大全：黄金命令、多模型配置、Hooks 与踩坑记录](https://juejin.cn/post/7636949170260328475) | 170 赞 · 1.4w 阅读 |
| [零基础用 AI 写 App？兄弟 😂 醒醒吧，那只是个玩具罢了！](https://juejin.cn/post/7644029980892905518) | 113 赞 · 1w 阅读 |
| [OpenClaw 从零配置指南：接入飞书 + 常用命令 + 原理图解](https://juejin.cn/post/7613330850830843954) | 6.9k 阅读 |
| [AI Agent 扫盲：16 个概念 + 11 张图 + 38 个开源项目推荐](https://juejin.cn/post/7652201148236283923) | 与「推荐开源项目」目录同源（仓库已扩至 95 个） |
| [从 8 年 Java 开发到 AI 工程师的进阶规划 💪🏻](https://juejin.cn/post/7597989474971238450) | 转型路线图 |

**全栈 & IM 硬核**

| 文章 | 热度 |
|---|---|
| [nginx 一把梭！（超详细讲解+实操）](https://juejin.cn/post/7306041273822527514) | 1079 赞 · 5.8w 阅读 |
| [我花两年业余时间做了个 IM 系统，然后呢 😂？？](https://juejin.cn/post/7641229739895357486) | XZLL-IM 的起点 |

👉 **[还有 97 篇，去掘金主页继续逛 →](https://juejin.cn/user/1239904847403927/posts)**

## 🖼️ 里面长什么样

空口无凭，直接看图——全仓 70 张这种手绘彩图，处处是这种一眼抓住重点的图：

<img src="./assets/cc-components.png" width="720" alt="Claude Code 组件全景"/>

<sub>↑ Claude Code 组件全景——九大组件围着 Tool Loop 内核转，入口、权限、能力复用一目了然。</sub>

<br/>

<img src="./assets/codex-sandbox-matrix.png" width="720" alt="审批模式×沙箱档位九宫格"/>

<sub>↑ Codex 审批×沙箱九宫格——四个推荐落点直接标好命令，照抄就能用。</sub>

## 📖 质量红线

每条命令 / 参数 / 配置字段 / 文件路径**对照官方文档核实并标注核实日期**。工具更新较快，本仓库尽量跟随，但**以官方文档为最终权威**。

## 🛠️ 系统与账号要求

每个工具都有独立安装篇，这里先给一张快速判断表——系统、依赖、账号，决定要不要装：

| 工具 | 系统 | 安装方式 | 账号要求 |
|---|---|---|---|
| **Claude Code** | macOS / Linux / WSL / Windows | 原生二进制（无需 Node），一条命令 | Claude 账号，登录一次 |
| **OpenCode** | macOS / Linux / Windows | 安装脚本 `curl -fsSL https://opencode.ai/v2/install \| bash`，或 npm 包 `@opencode/cli` | 模型 API key（或本地模型，无需账号） |
| **Codex** | macOS / Windows / Linux | 桌面应用 或 CLI | OpenAI 账号 |
| **Gemini CLI** | macOS 15+ / Windows 11 24H2+ / Ubuntu 20.04+ | npm 包 `@google/gemini-cli`（Node.js 20+），或 Homebrew | 组织的 Code Assist Standard / Enterprise 许可证，或 Google Cloud 上的 Code Assist for GitHub；或付费的 Gemini API key / Vertex AI。个人免费和 Google AI Pro / Ultra 已于 2026-06-18 迁往 Antigravity CLI |
| **Obsidian** | macOS / Windows / Linux / 移动端 | 本体免费安装 | 无 |
| **Ollama / vLLM** | macOS / Linux / Windows | 各自安装包 | 无（依赖 GPU） |

选择参考：追求零账号、全本地 → Obsidian + Ollama；需要最强编码体验 → Claude Code / Codex。详细安装步骤以各篇正文为准。

## 📊 仓库概览

- **156 篇正文**，12 个目录，覆盖从安装到手写 Agent、协议原理到安全攻防的完整链路
- **70 张手绘配图**，全部为可编辑的 drawio 源文件
- **每篇标注核实日期**，以官方文档为最终权威

正文为沉淀版本，持续更新的实战内容见 [掘金主页](https://juejin.cn/user/1239904847403927/posts)。

## 关于作者

<div align="center">

**蝎子莱莱爱打怪**

![掘金](https://img.shields.io/badge/掘金_优秀作者-juejin.cn-1E80FF) ![公众号](https://img.shields.io/badge/公众号-蝎子莱莱爱打怪-07C160) ![License](https://img.shields.io/badge/License-MIT-green)

</div>

- 💼 **8 年+ 资深全栈开发**（AI、Flutter、Java、运维、数据库），持续学习与分享
- ✍️ **稀土掘金技术社区优秀作者**，掘金主页：[juejin.cn/user/1239904847403927](https://juejin.cn/user/1239904847403927/posts)
- 🚀 **XZLL-IM 即时通讯开源项目**作者
- 📚 **清华大学出版社签约作者**，AI 应用相关新书编写中
- 👋 欢迎关注公众号 **「蝎子莱莱爱打怪」**——AI 编程实战、工具评测与踩坑一手记录
- Telegram: @xzlladg_isme

本仓库全部内容由作者实操验证 + 对照官方文档核实。

## 贡献

欢迎 Issue / PR 修正命令、补充新的官方变化、或新增工具指南。
