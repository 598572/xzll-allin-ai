# 🧠 Obsidian：AI 时代的本地知识库

> 配合 [obsidian.md](https://obsidian.md) 官方文档核实，核实日期 2026-11-24。Obsidian 与插件生态更新快，stars/版本/价格均为撰写时点快照（本体公共版功能清单已含到 Desktop v1.15.1）。

Obsidian 是一款**本地优先、纯 Markdown、完全离线可用**的知识库软件——笔记就是磁盘上的 `.md` 文件，不锁定、不依赖云、不绑定任何 AI 厂商。本目录讲怎么把它变成 AI 时代你的**个人知识中枢**，并和 Claude Code / OpenCode 打通。本目录 9 篇：从认识本体、挑插件，到 MCP / CLI / Bases 三条通道，再到 RAG 调优与插件开发。

## 为什么 Obsidian 是 AI 时代知识库首选

1. **数据主权不可让渡**：纯 Markdown 落盘，AI 厂商倒闭 / 涨价 / 换代，你的知识库毫发无损
2. **零迁移成本，天然 RAG 友好**：`.md` 是大模型预训练高频格式，向量化、上下文注入不需预处理
3. **链接即上下文**：`[[]]` 双向链接 + YAML properties 提供现成的「知识图谱 + 元数据」，精准检索 / 子图召回的理想底座
4. **端到端加密 + 本地优先**：Obsidian Sync 的 E2EE 可独立验证，敏感知识放心积累
5. **插件系统 = 无限 AI 扩展面**：官方注册表 10,816 个社区插件（2026-11-24 快照），Copilot / Smart Connections / MCP server 都能接，Obsidian 本体不用动

## 本目录内容

| 文件 | 讲什么 | 难度 |
|---|---|---|
| 📦 [01-Obsidian是什么](./01-Obsidian是什么.md) | 本体：定位、核心概念、功能、商业模式、为什么 AI 时代需要它 | 🟢 入门 |
| 🧩 [02-AI插件全景](./02-AI插件全景.md) | Copilot / Smart Connections / Text Generator 等插件大表（官方下载量快照）+ 本地模型接入 + 工作流 + 选型 | 🟢 入门 |
| 🔌 [03-MCP与RAG知识库](./03-MCP与RAG知识库.md) | MCP server 对比 + Claude Code / OpenCode / Codex / Gemini CLI 四家接法 + 方案级 RAG 问答 | 🟡 上手 |
| 🔌 [04-本地AI零云端](./04-本地AI零云端.md) | Ollama 端到端：对话/embedding 模型选型 + 各插件配置（CORS/num_ctx）+ 显式关掉云能力 + 踩坑 | 🟡 上手 |
| 📦 [05-RAG深度](./05-RAG深度.md) | chunking 源码级 + embedding 选型大表 + 召回调优 + 索引存储 + Vault QA 实配 + 排错 | 🔴 进阶 |
| 🔧 [06-Local-REST-API实战与Agent-Client](./06-Local-REST-API实战与Agent-Client.md) | Local REST API 端到端踩坑（CC Bun 不读 keychain 证书链）+ Agent Client vs Copilot v4 | 🔴 进阶 |
| ⌨️ [07-Obsidian-CLI与URI](./07-Obsidian-CLI与URI.md) | 官方命令行入口：安装、子命令全表、`format=json`、Headless 无头模式与 `obsidian://` URI，让 Agent 不碰界面就操作 vault | 🟡 上手 |
| 🧪 [08-插件开发入门](./08-插件开发入门.md) | 从官方示例插件到第一个本地 AI 摘要插件：环境搭建、骨架逐行、调试、版本兼容与发布社区目录 | 🔴 进阶 |
| 🗂️ [09-Bases与Canvas](./09-Bases与Canvas.md) | `.base` 声明式 YAML 视图与 `.canvas` 开放 JSON：语法、函数、视图，以及 Agent 怎么读写这两类文件 | 🟡 上手 |

## 学习路径

按水平分三步，不必一次读完：

1. **🟢 入门 · 认识它、给笔记加上 AI**：[01 是什么](./01-Obsidian是什么.md) → [02 AI 插件全景](./02-AI插件全景.md)。
2. **🟡 上手 · 和终端 Agent 打通、全本地跑**：[03 MCP 与 RAG](./03-MCP与RAG知识库.md) → [07 CLI 与 URI](./07-Obsidian-CLI与URI.md) → [04 本地 AI 零云端](./04-本地AI零云端.md) → [09 Bases 与 Canvas](./09-Bases与Canvas.md)。
3. **🔴 进阶 · 问答不准就下探一层**：[05 RAG 深度](./05-RAG深度.md) → [06 REST API 实战](./06-Local-REST-API实战与Agent-Client.md) → [08 插件开发入门](./08-插件开发入门.md)。

## 和 Claude Code / OpenCode 的连接（重点）

Claude Code + OpenCode 是终端侧主力 AI 工具。Obsidian 通过 **MCP** 和它们打通——把你的 vault 变成 CC/OC 的**外挂知识库**：

- **CC + MCP 直读 vault**：让 Claude Code 在做项目时 `@obsidian` 拉你的笔记当上下文（个人知识库 = 项目长期记忆）
- **Copilot v4 反向集成**：Obsidian Copilot **v4.0.0（2026-08-11）已正式发布**，agent 能力进了免费开源核心——把 **Claude Code / Codex / OpenCode** 当 agent 直接跑在 vault 里，不用再买 Plus 才有 agent
- **Obsidian CLI 正面打通**：官方命令行入口（需 1.12.7 及以上安装器），`obsidian search query="..." format=json`、`obsidian read`、`obsidian create` 都能被终端 agent（CC/OC 的 Bash 工具）直接调，连 MCP 都不用配——这是和本仓库终端工作流耦合度最低的一条路；子命令全表、Headless 无头模式与限权见 [07-Obsidian-CLI与URI](./07-Obsidian-CLI与URI.md)
- **Bases 与 Canvas 当结构化接口**：`.base` 是声明式 YAML，`.canvas` 是开放 JSON，查询条件和画布结构直接读写文件即可，不必塞进提示词，见 [09-Bases与Canvas](./09-Bases与Canvas.md)

详见 [03-MCP与RAG知识库](./03-MCP与RAG知识库.md)。

## 从哪篇开始（30 秒定位）

| 你的情况 | 直接看 |
|---|---|
| 从没用过 Obsidian，想搞清它到底行不行 | [01 是什么](./01-Obsidian是什么.md) |
| 已经装好 Obsidian，想给笔记加 AI | [02 AI 插件全景](./02-AI插件全景.md) |
| 想让 Claude Code / OpenCode 直接读你的笔记 | [03 MCP 与 RAG](./03-MCP与RAG知识库.md) 或 [06 REST API 实战](./06-Local-REST-API实战与Agent-Client.md) |
| 一条云都不想碰，全本地跑 | [04 本地 AI 零云端](./04-本地AI零云端.md) |
| 笔记上千条，问答老不准，想调 RAG | [05 RAG 深度](./05-RAG深度.md) |
| 想让 Agent 用命令行或 `obsidian://` 直接操作 vault | [07 CLI 与 URI](./07-Obsidian-CLI与URI.md) |
| 现成插件都不合用，想自己写一个 | [08 插件开发入门](./08-插件开发入门.md) |
| 想按属性做表格 / 看板视图，或让 Agent 读写画布 | [09 Bases 与 Canvas](./09-Bases与Canvas.md) |

## 持续更新

随 Obsidian 与 AI 插件生态演进持续更新。欢迎 Issue / PR 推荐好插件、好工作流。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
