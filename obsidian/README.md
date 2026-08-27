# 🧠 Obsidian：AI 时代的本地知识库

> 配合 [obsidian.md](https://obsidian.md) 官方文档核实，核实日期 2026-07。Obsidian 与插件生态更新快，stars/版本/价格均为撰写时点快照。

Obsidian 是一款**本地优先、纯 Markdown、完全离线可用**的知识库软件——笔记就是磁盘上的 `.md` 文件，不锁定、不依赖云、不绑定任何 AI 厂商。本目录讲怎么把它变成 AI 时代你的**个人知识中枢**，并和 Claude Code / OpenCode 打通。

## 为什么 Obsidian 是 AI 时代知识库首选

1. **数据主权不可让渡**：纯 Markdown 落盘，AI 厂商倒闭 / 涨价 / 换代，你的知识库毫发无损
2. **零迁移成本，天然 RAG 友好**：`.md` 是大模型预训练高频格式，向量化、上下文注入不需预处理
3. **链接即上下文**：`[[]]` 双向链接 + YAML properties 提供现成的「知识图谱 + 元数据」，精准检索 / 子图召回的理想底座
4. **端到端加密 + 本地优先**：Obsidian Sync 的 E2EE 可独立验证，敏感知识放心积累
5. **插件系统 = 无限 AI 扩展面**：2000+ 社区插件，Copilot / Smart Connections / MCP server 都能接，Obsidian 本体不用动

## 本目录内容

| 文件 | 讲什么 |
|---|---|
| 📦 [01-Obsidian是什么](./01-Obsidian是什么.md) | 本体：定位、核心概念、功能、商业模式、为什么 AI 时代需要它 |
| 🧩 [02-AI插件全景](./02-AI插件全景.md) | Copilot / Smart Connections / Text Generator 等插件大表 + 本地模型接入 + 工作流 + 选型 |
| 🔌 [03-MCP与RAG知识库](./03-MCP与RAG知识库.md) | Obsidian + MCP 接进 CC/OC + 向量 RAG 问答，与 CC/OC 的打通 |
| 📦 [05-RAG深度](./05-RAG深度.md) | chunking 源码级 + embedding 选型大表 + 召回调优 + 索引存储 + Vault QA 实配 + 排错 |
| 🔌 [04-本地AI零云端](./04-本地AI零云端.md) | Ollama 端到端：对话/embedding 模型选型 + 各插件配置（CORS/num_ctx）+ 踩坑 |
| 🔧 [06-Local-REST-API实战与Agent-Client](./06-Local-REST-API实战与Agent-Client.md) | Local REST API 端到端踩坑（CC Bun 不读 keychain 证书链）+ Agent Client vs Copilot v4 |

## 和 Claude Code / OpenCode 的连接（重点）

Claude Code + OpenCode 是终端侧主力 AI 工具。Obsidian 通过 **MCP** 和它们打通——把你的 vault 变成 CC/OC 的**外挂知识库**：

- **CC + MCP 直读 vault**：让 Claude Code 在做项目时 `@obsidian` 拉你的笔记当上下文（个人知识库 = 项目长期记忆）
- **Copilot v4 反向集成**：Obsidian Copilot v4 把 **OpenCode / Claude Code / Codex** 当 agent 内嵌进 vault——Obsidian 从「被 CC 读的客体」变成「CC 的宿主」

详见 [03-MCP与RAG知识库](./03-MCP与RAG知识库.md)。

## 持续更新

随 Obsidian 与 AI 插件生态演进持续更新。欢迎 Issue / PR 推荐好插件、好工作流。
