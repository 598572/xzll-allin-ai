# XZLL · AI 开发工具中文指南

<div align="center">

**All in AI**  ·  Claude Code · OpenCode · Codex · Hermes · OpenClaw · Obsidian · Loop · 开源项目

一套**中文工具指南**：安装、组件、命令速查、配置、踩坑。每条命令/参数/配置字段都对照官方文档核实并标注核实日期——**无废话，源自官网**。

</div>

## 本仓库是什么

面向 AI 开发工具的中文速查与深度指南。覆盖：

| 目录 | 内容 |
|---|---|
| [`claude-code/`](./claude-code/) | Claude Code 安装 + 组件总览 + 18 篇详解 + 命令速查（对照 [code.claude.com/docs](https://code.claude.com/docs) 核实） |
| [`opencode/`](./opencode/) | OpenCode 安装 + 组件 + 配置 + 快捷键 + CLI/SDK + 从 CC 迁移（对照 [opencode.ai/docs](https://opencode.ai/docs) 核实） |
| [`codex/`](./codex/) | OpenAI Codex（编程 Agent）：安装 + 命令速查 + 与 CC/OC 对比选型 |
| [`hermes/`](./hermes/) | Hermes Agent（自我改进型）+ OpenClaw（消息平台 AI 助手） |
| [`obsidian/`](./obsidian/) | Obsidian：AI 时代本地知识库（本体 + AI 插件 + MCP/RAG） |
| [`loop工程/`](./loop工程/) | `/loop` + cron + Routines 长期自动化工程 |
| [`推荐开源项目/`](./推荐开源项目/) | AI Agent 方向 38 个开源项目 + GitHub 月榜盘点 |

### 本仓库不重复官网

教程是地基：安装、组件、命令——这些官网都有，这里给你中文速查。

对比、精选、踩坑才是特色：

| 官网给不了你的 | 在这里 |
|---|---|
| **工具横向选型**（"按任务选模型"） | [Codex 与 CC/OC 对比](./codex/03-与CC-OpenCode对比.md) |
| **中文聚合**（一个地方看 CC/OC/Codex/Hermes/OpenClaw/Obsidian/Loop） | 本页全局导航 |
| **亲测精选**（实操过的 Skill + MCP） | [CC Skills 与 MCP 精选](./claude-code/13-Skills与MCP精选.md) |
| **开源生态趋势**（月榜盘点） | [GitHub 月榜](./推荐开源项目/02-GitHub月榜盘点.md) |

## 怎么用

![工具选型决策树](./assets/tool-picker.png)

图：工具选型决策树——从「你想干嘛」出发，六条路径各通向一个工具：终端编程主力选 Claude Code，开源自托管选 OpenCode，OpenAI 生态绑定选 Codex，消息平台 AI 助手选 OpenClaw，个人知识库 AI 化选 Obsidian，想升级成长期自动化就进 loop工程。

| 你是谁 / 想干嘛 | 走这条路 |
|---|---|
| 🆕 第一次接触 | [CC 安装](./claude-code/01-安装与配置.md) → [组件总览](./claude-code/02-组件总览.md) → 按需看组件 → [命令速查](./claude-code/12-命令速查表.md) |
| 🔍 查命令 | [CC 命令速查](./claude-code/12-命令速查表.md) 或 [OC 命令速查](./opencode/12-命令速查表.md) |
| 🧩 装精选 Skill/MCP | [CC Skills 与 MCP 精选](./claude-code/13-Skills与MCP精选.md) |
| 🏗️ 搭工作台 | 从各工具组件详解组装你自己的配置 |
| ⚖️ 工具选型 | [Codex 与 CC/OC 对比](./codex/03-与CC-OpenCode对比.md) |
| 🧠 挖 AI 硬核 | 按需进 [`codex/`](./codex/) / [`hermes/`](./hermes/) / [`obsidian/`](./obsidian/) / [`loop工程/`](./loop工程/) / [`推荐开源项目/`](./推荐开源项目/) |

## 质量红线

每条命令 / 参数 / 配置字段 / 文件路径**对照官方文档核实并标注核实日期**。工具更新较快，本仓库尽量跟随，但**以官方文档为最终权威**。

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
