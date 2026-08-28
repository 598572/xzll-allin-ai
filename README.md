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

## 🧰 十一武器库

| | 目录 | 一句话介绍 |
|---|---|---|
| 🤖 | [**Claude Code**](./claude-code/) | 终端编程主力：安装 → 18 篇组件详解 → 662 行命令速查 |
| 🔓 | [**OpenCode**](./opencode/) | 开源自托管首选：16 篇详解 + 从 Claude Code 平滑迁移 |
| 🦾 | [**Codex**](./codex/) | OpenAI 官方编程 Agent：速查 + 三工具选型横评 |
| 🧬 | [**Hermes & OpenClaw**](./hermes/) | 自我改进型 Agent + 消息平台 AI 助手 |
| 🧠 | [**Obsidian**](./obsidian/) | 本地知识库 AI 化：插件全景 / MCP+RAG / 本地零云端 |
| ♾️ | [**Loop 工程**](./loop工程/) | 把一次性任务升级成长期自动化 |
| 📝 | [**Prompt 工程**](./prompt工程/) | 从咒语到上下文工程：记忆设计 / 结构化模式 / 预算管理 / 反模式 |
| 🦙 | [**本地模型**](./本地模型/) | Ollama 到 vLLM 生产级部署，国产模型横评，接回编码工具 |
| 🏗️ | [**Agent 开发**](./agent开发/) | 亲手造一个真 Agent：循环 / 工具编排 / RAG 工程 / 评测上线 |
| 🕸️ | [**Agent 框架**](./agent框架/) | LangChain 与 LangGraph 实战：组件 / 图编排 / 多 Agent / 持久化 |
| 🌟 | [**推荐开源项目**](./推荐开源项目/) | AI Agent 方向 42 个开源项目 + GitHub 月榜盘点 |

> 📝 Prompt 工程、🦙 本地模型、🏗️ Agent 开发三个目录正文已齐全，均对照官方来源核实于 2026-08-27；🕸️ Agent 框架目录正文已齐全，对照官方来源核实于 2026-08-28；工具更新较快，遇不一致以官方为准。

<div align="center">

<img src="./assets/tool-picker.png" width="700" alt="工具选型决策树"/>

<sub>不知道从哪个开始？从「你想干嘛」出发，一图定工具。</sub>

</div>

## 🧭 按身份选路线

不知道从哪下手？先对号入座——不同身份，第一站不同：

| 你是谁 | 先解决什么问题 | 从这里进 |
|---|---|---|
| 🆕 **刚接触 AI 编程工具** | 装一个能用的，跑通第一个任务 | [Claude Code 安装与配置](./claude-code/01-安装与配置.md) → [组件总览](./claude-code/02-组件总览.md) |
| 💻 **已在用 Claude Code** | 想更高效、少踩坑、多模型/国产模型 | [设置与权限](./claude-code/14-设置与权限.md) · [命令速查](./claude-code/12-命令速查表.md) · [Skills 精选](./claude-code/13-Skills与MCP精选.md) |
| 🔓 **想脱离闭源，自托管** | 开源替代 + 从 CC 平滑迁移 | [OpenCode 目录](./opencode/) → [从 CC 迁移](./opencode/11-从CC迁移.md) |
| 👥 **团队负责人 / 想建规范** | 权限、沙箱、事件门禁、CI 自动化 | [设置与权限](./claude-code/14-设置与权限.md) · [Hooks](./claude-code/07-Hooks.md) · [非交互 CI](./claude-code/10-非交互CI.md) |
| 🏗️ **想亲手造 Agent** | 不满足于「用」，想懂原理 | [Agent 开发目录](./agent开发/) → [00 全景总纲](./agent开发/00-Agent全景总纲.md) |
| 🧠 **想管好知识库 + RAG** | 本地笔记 + 让 AI 可问答 | [Obsidian 目录](./obsidian/) → [MCP+RAG 知识库](./obsidian/03-MCP与RAG知识库.md) |
| 🦙 **想本地跑模型** | 数据不出内网、断网照常干活 | [本地模型目录](./本地模型/) → [为什么要本地化](./本地模型/01-为什么要本地化.md) |

> 上方的「工具选型决策树」从「你想干嘛」出发一图定工具；这张表从「你是谁」出发直达入口——一张图管选型，一张表管入门。

## 💎 这里和官网的区别

官网教你「怎么装」，这里还告诉你「怎么选、别踩什么坑」：

| 官网不会给你的 | 直达 |
|---|---|
| **三工具横评选型**（该用哪个？何时混用？） | [Codex 与 CC/OC 对比](./codex/03-与CC-OpenCode对比.md) |
| **亲测精选**（真正好用的 Skill + MCP 清单） | [Skills 与 MCP 精选](./claude-code/13-Skills与MCP精选.md) |
| **中文聚合直达**（十一个目录一个仓库看全） | 上方「十一武器库」按需进入 |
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
| [AI Agent 扫盲：16 个概念 + 11 张图 + 38 个开源项目推荐](https://juejin.cn/post/7652201148236283923) | 与「推荐开源项目」目录同源（仓库已扩至 42 个） |
| [从 8 年 Java 开发到 AI 工程师的进阶规划 💪🏻](https://juejin.cn/post/7597989474971238450) | 转型路线图 |

**全栈 & IM 硬核**

| 文章 | 热度 |
|---|---|
| [nginx 一把梭！（超详细讲解+实操）](https://juejin.cn/post/7306041273822527514) | 1079 赞 · 5.8w 阅读 |
| [我花两年业余时间做了个 IM 系统，然后呢 😂？？](https://juejin.cn/post/7641229739895357486) | XZLL-IM 的起点 |

👉 **[还有 97 篇，去掘金主页继续逛 →](https://juejin.cn/user/1239904847403927/posts)**

<details>
<summary><b>🖼️ 先看看里面的内容长什么样</b></summary>
<br/>

<img src="./assets/cc-components.png" width="720" alt="Claude Code 组件全景"/>

<sub>↑ Claude Code 组件全景——全仓 60+ 张这种手绘彩图，处处是这种一眼抓住重点的图。</sub>

<br/>

<img src="./assets/codex-sandbox-matrix.png" width="720" alt="审批模式×沙箱档位九宫格"/>

<sub>↑ Codex 审批×沙箱九宫格——四个推荐落点直接标好命令，照抄就能用。</sub>

</details>

## 📖 质量红线

每条命令 / 参数 / 配置字段 / 文件路径**对照官方文档核实并标注核实日期**。工具更新较快，本仓库尽量跟随，但**以官方文档为最终权威**。

## 🛠️ 环境要求总览

想跑哪一个，先看它对系统 / 账号的要求——一眼决定要不要装：

| 工具 | 系统 | 装什么 | 要什么账号 |
|---|---|---|---|
| **Claude Code** | macOS / Linux / WSL / Windows | 原生二进制（无需 Node），一条命令装 | Claude 账号登录一次 |
| **OpenCode** | macOS / Linux / Windows | npm 包 + Node 18+ | 各家模型 API key（可选本地模型） |
| **Codex** | macOS / Windows / Linux | 桌面应用 或 CLI | OpenAI 账号 |
| **Obsidian** | macOS / Windows / Linux / 移动端 | 本体免费安装 | 无（纯本地） |
| **Ollama / vLLM** | macOS / Linux / Windows | 各自安装包 | 无（模型本地跑，需 GPU 选配） |

> 每篇正文都有对应安装篇（如 [Claude Code 安装](./claude-code/01-安装与配置.md)），这里是「要不要装」的快速判断，详细步骤以正文为准。

## 📊 仓库规模

| 指标 | 数值 |
|---|---|
| 正文篇目 | **82 篇** |
| 手绘配图 | **70 张**（drawio 源码 70 个，可改可重导） |
| 覆盖工具 | 11 个目录：CC / OC / Codex / Hermes / OpenClaw / Obsidian / Loop / Prompt / 本地模型 / Agent 开发 / Agent 框架 |
| 官方核实 | 每篇头部标注核实日期，以官方文档为最终权威 |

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

本仓库全部内容由作者实操验证 + 对照官方文档核实。

## 贡献

欢迎 Issue / PR 修正命令、补充新的官方变化、或新增工具指南。
