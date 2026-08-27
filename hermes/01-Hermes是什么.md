# Hermes 是什么：一个会自我进化的 AI Agent

> 🔍 **核实声明**：本文定位与特性综合自作者博客《小孩儿才做选择！Hermes 和 OpenClaw 我都要！》（蝎子莱莱爱打怪，2026-04-30）与 Hermes Agent 官方文档 `hermes-agent.nousresearch.com/docs/`（WebFetch 核实，2026-07-06）。安装命令、特性表均与官方一致；Star 数、版本等动态数据以官方 GitHub 为准，本文标注为撰写时点的快照（2026-07-06 GitHub API 实测 210K+ Star，仍持续增长）。

---

## 一句话定位

**Hermes Agent** 是 [Nous Research](https://nousresearch.com/) 开源的**自我改进型（self-improving）AI Agent 框架**，核心卖点是"用得越久越聪明"——它会在完成任务后自动提炼可复用技能，在跨会话中持久化记忆，并逐步构建对你的深度理解。

官方一句话：*The open-source agent that grows with you.*（与你一起成长的开源 Agent）

- **GitHub**：`github.com/NousResearch/hermes-agent`（MIT License，2026-07-06 GitHub API 实测约 210K+ Star，仍持续增长）
- **官方文档**：`hermes-agent.nousresearch.com/docs/`
- **技能市场**：`agentskills.io`（Hermes 与 OpenClaw 共用的开放标准）

## 它和"普通 AI 助手"的区别

传统 AI 助手（包括大多数聊天机器人）每次对话都从零开始。Hermes 不一样，它内置了一套**闭环学习系统**，官方文档原话是："*The only agent with a built-in learning loop — it creates skills from experience, improves them during use, nudges itself to persist knowledge, and builds a deepening model of who you are across sessions.*"

| 维度 | 传统 AI 助手 | Hermes Agent |
|------|-------------|--------------|
| 起点 | 每次对话从零 | 跨会话持久记忆 |
| 学习 | 不学习 | 完成任务→自动提炼技能→技能在用中改进 |
| 用户理解 | 无 | Honcho 辩证式建模，逐步构建对你的理解 |
| 部署形态 | 多为云端 SaaS | 本地优先，可跑在 \$5 VPS / GPU 集群 / Daytona / Modal 等无服务器后端 |
| Star（2026-07-06 实测） | — | Hermes 210K+ / OpenClaw 380K+（动态值，持续增长） |
| 归属 | 厂商锁定 | 开源 MIT，模型不锁定（一条命令切换厂商） |

## 核心特性一览

| 特性 | 说明 |
|------|------|
| **闭环学习** | 完成复杂任务后自动提炼出可复用 Skill，下次类似任务直接调用 |
| **技能自我优化** | 技能在使用过程中被不断改进，越用越精准 |
| **持久化记忆** | 跨会话记忆，FTS5 全文搜索历史对话 |
| **用户建模** | 通过 Honcho 辩证式建模，逐步构建对你的深度理解 |
| **多平台接入** | CLI、Telegram、Discord、Slack、WhatsApp、Signal、飞书、微信、Email |
| **多模型支持** | Nous Portal、OpenRouter（200+ 模型）、GLM、Kimi、MiniMax、OpenAI、Anthropic、自定义端点 |
| **定时任务** | 内置 Cron 调度器，自然语言定义定时任务 |
| **子代理并行** | 支持生成隔离子代理，并行处理多任务 |
| **MCP 集成** | 支持连接任意 MCP Server 扩展能力（60+ 内置工具） |
| **皮肤系统** | 可自定义 CLI 主题风格 |
| **多实例隔离** | Profile 机制，多套配置互不干扰 |
| **服务器部署** | 支持 Docker、SSH、Daytona、Modal 等无服务器后端 |
| **语音模式** | CLI / Telegram / Discord 中实时语音交互 |

## 为什么作者选它（一句话）

博客原话很直白：作者一直是 OpenClaw 重度用户，最近深度体验了 Hermes，**结论是"两个都要"**——OpenClaw 负责广泛的平台集成和现成工具调用，Hermes 负责深度个人化工作和长期技能沉淀。两者都兼容 `agentskills.io` 开放标准，技能可以互通，而且 Hermes 提供一键迁移工具，从 OpenClaw 切换几乎没有成本。

> 💡 作者还补了一句很真实的使用动机：*"有时候某个坏了，可以让另一个修复，哈哈，这个我觉得比较爽。"*——双框架互为备份，是社区主流趋势。

## Hermes vs OpenClaw：核心对比

这两款虽然都是开源 AI Agent，但走的是完全不同的技术路线：

| 维度 | OpenClaw | Hermes Agent |
|------|----------|--------------|
| **核心定位** | AI 自动化中枢 / 企业级调度网关 | 个人长期陪伴型智能体 |
| **架构理念** | 生态优先——先把平台接好 | 学习优先——先让 Agent 变聪明 |
| **技术路线** | 本地优先（Local-First） | 自我进化（Self-Evolving） |
| **技能来源** | 社区市场（ClawHub），5700+ 现成技能 | 使用中自动生成和优化技能 |
| **记忆系统** | 基础持久化 | 深度用户建模 + 跨会话记忆搜索 |
| **平台支持** | 50+ 消息平台集成 | 6 个核心平台 + MCP 扩展 |
| **部署方式** | 本地运行 | 本地 + Docker + 无服务器（Daytona/Modal） |
| **许可证** | MIT | MIT |

## 什么时候选 Hermes？

适合你，如果：

- 想要一个**能越用越懂你**的 AI 伙伴
- 重视**长期记忆**和上下文积累
- 需要**无服务器部署**，降低闲置成本
- 愿意花时间**培养**，换取更个性化的体验

可能不适合你，如果：

- 想要**开箱即用**、大量现成技能和平台集成 → 选 OpenClaw
- 需要**企业级稳定性**和团队协作 → 选 OpenClaw

## 参考链接

- Hermes Agent 官方文档：`hermes-agent.nousresearch.com/docs/`
- Hermes Agent GitHub：`github.com/NousResearch/hermes-agent`
- Skills Hub（技能市场）：`agentskills.io`
- Nous Research 官网：`nousresearch.com`
- 作者博客原文：《小孩儿才做选择！Hermes 和 OpenClaw 我都要！》

---

**下一篇** → [`02-安装与配置.md`](./02-安装与配置.md)：从零跑通 Hermes（一键安装 / OpenClaw 迁移 / 模型与 IM 通道配置）。
