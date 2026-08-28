# Hermes 是什么：一个会自我进化的 AI Agent

> 🔍 **核实声明**：本文定位与特性对照 Hermes Agent 官方仓库 `github.com/NousResearch/hermes-agent`（README）、官方文档站 `hermes-agent.nousresearch.com/docs/` 的快速上手、Providers、CLI 与 Slash 命令参考页逐条核实（WebFetch，2026-08-27）；Star 数为当日 GitHub 页面实测快照。作者使用视角补充自博客《小孩儿才做选择！Hermes 和 OpenClaw 我都要！》（蝎子莱莱爱打怪，2026-04-30），这类段落是个人使用记录，不代表官方口径。

---

## 先对号入座：你是不是也烦这几件事

- **记性差**：今天教会 AI 的东西，明天新开会话它全忘了，你还得重新解释一遍。
- **越用越笨**：同一类活干了三次，每次都从头来，它一点不长进。
- **换平台就断片**：在网页聊的事，换到 Telegram 接着聊，它像换了个人。

如果你中了一条以上，Hermes 就是冲着你来的——它把“记性”和“进步”做成了内置能力。

## 一句话定位

**Hermes Agent** 是 [Nous Research](https://nousresearch.com/) 开源的**自我改进型（self-improving）AI Agent 框架**，核心卖点是“用得越久越聪明”——它会在完成任务后自动提炼可复用技能，在跨会话中持久化记忆，并逐步构建对你的深度理解。

官方 README 标语：*“The agent that grows with you.”*（与你一起成长的 Agent）

- **GitHub**：`github.com/NousResearch/hermes-agent`（MIT License；2026-08-27 实测 237K+ Star / 47.9K Fork）
- **官方文档**：`hermes-agent.nousresearch.com/docs/`
- **技能标准**：`agentskills.io` —— Skills Hub 市场 + 开放技能标准，官方 README 明确 Hermes 兼容该标准（OpenClaw 自家的市场则是 ClawHub，见 [`03-OpenClaw.md`](./03-OpenClaw.md)）

## 它和“普通 AI 助手”的区别

传统 AI 助手（包括大多数聊天机器人）每次对话都从零开始。Hermes 不一样，它内置了一套**闭环学习系统**，官方文档原话是：“*The only agent with a built-in learning loop — it creates skills from experience, improves them during use, nudges itself to persist knowledge, and builds a deepening model of who you are across sessions.*”

| 维度 | 传统 AI 助手 | Hermes Agent |
|------|-------------|--------------|
| 起点 | 每次对话从零 | 跨会话持久记忆 |
| 学习 | 不学习 | 完成任务→自动提炼技能→技能在用中改进 |
| 用户理解 | 无 | Honcho 辩证式建模，逐步构建对你的理解 |
| 部署形态 | 多为云端 SaaS | 本地优先，执行后端七选一：本地 / Docker / SSH / Singularity / Modal / Daytona / Vercel Sandbox（后两者无服务器、闲置近零成本） |
| Star（2026-08-27 实测） | — | Hermes 237K+ / OpenClaw 388K+（动态值，持续增长） |
| 归属 | 厂商锁定 | 开源 MIT，模型不锁定（一条命令切换厂商） |

**一句话总结**：普通 AI 助手是“用过即忘”，Hermes 是“越用越懂你”——这就是它和聊天机器人的全部区别。

## 核心特性一览

| 特性 | 说明 |
|------|------|
| **闭环学习** | 完成复杂任务后自动提炼出可复用 Skill，下次类似任务直接调用；技能写入要经你审批（`/skills` 里 pending → approve/reject） |
| **技能自我优化** | 技能在使用过程中被不断改进，越用越精准 |
| **持久化记忆** | 跨会话记忆；FTS5 全文搜索历史对话，仓库内置 CJK 分词扩展目录（`native/fts5_cjk`），中文检索有专门处理 |
| **用户建模** | 通过 Honcho（开源记忆层）辩证式建模，逐步构建对你的深度理解 |
| **多平台接入** | CLI + 30 余个消息平台共用一个网关进程：Telegram、Discord、Slack、WhatsApp、Signal、Matrix、Mattermost、Email、SMS、钉钉、飞书、企业微信、微信、QQ Bot、腾讯元宝、Microsoft Teams、Google Chat、LINE、IRC 等 |
| **多模型支持** | 官方 Provider 页约 50 家（40 余家一等 Provider + 十余家自托管端点）：Nous Portal（一次 OAuth 拿 300+ 模型 + 四件工具网关）、OpenRouter、z.ai/GLM、Kimi（国内/国际双 Key）、MiniMax、DeepSeek、Anthropic OAuth、Bedrock/Vertex/Azure、Ollama/vLLM 本地端点等；自定义端点要求上下文 ≥64k |
| **定时任务** | 内置 Cron 调度器，可推送到任意消息平台 |
| **子代理并行** | 隔离子代理并行处理多任务；`execute_code` 支持在一次推理里编排多步工具调用 |
| **工具与 MCP** | 内置 60+ 工具 + toolset 分组管理，另可连接任意 MCP Server 扩展 |
| **皮肤系统** | 可自定义 CLI 主题风格 |
| **多实例隔离** | Profile 机制（`hermes profile create/use`），多套配置互不干扰 |
| **执行后端** | local / Docker / SSH / Singularity / Modal / Daytona / Vercel Sandbox 七种；Daytona/Modal 无服务器休眠，闲置近零成本 |
| **语音模式** | CLI / Telegram / Discord 实时语音交互（含 Discord 语音频道） |

> 💡 这 14 条别都记，先抓住三个最值钱的：**闭环学习、持久化记忆、无服务器部署**。其余（皮肤、多实例）属于锦上添花，用到了再看不迟。

## 核心特性里哪些值得先试（按收益排序）

按“照抄就能用”排个序，别从零铺开：

1. **先开个会话说一句**——安装后直接 `hermes`，体会它记住你上次聊到哪（跨会话记忆）。
2. **让它沉淀一个技能**——重复两次同类任务，然后 `/skills` 看它自动提炼出了什么，approve 一个看看效果（闭环学习的本体）。
3. **接一个 IM 通道**——飞书 / 微信任选其一，日常消息都走它，体验“在聊天软件里指挥 Agent”（多平台接入，具体配置在 [`02-安装与配置.md`](./02-安装与配置.md)）。
4. **定一个定时任务**——`hermes cron` 让 Agent 每天主动给你报一次到（定时任务 + 主通道）。
5. **（进阶）从 OpenClaw 迁移**——`hermes claw migrate --dry-run` 先预览清单，把老伙计的记忆和技能搬过来。

## 为什么作者选它（一句话）

博客原话很直白：作者一直是 OpenClaw 重度用户，最近深度体验了 Hermes，**结论是“两个都要”**——OpenClaw 负责广泛的平台集成和现成工具调用，Hermes 负责深度个人化工作和长期技能沉淀。Hermes 官方兼容 `agentskills.io` 开放技能标准，还提供从 OpenClaw 一键迁移的工具（`hermes claw migrate`，下篇细讲），切过来成本很低。

> 💡 作者还补了一句很真实的使用动机：*“有时候某个坏了，可以让另一个修复，哈哈，这个我觉得比较爽。”*——双框架互为备份，是社区主流趋势。

## Hermes vs OpenClaw：核心对比

这两款虽然都是开源 AI Agent，但走的是完全不同的技术路线：

| 维度 | OpenClaw | Hermes Agent |
|------|----------|--------------|
| **核心定位** | 自托管个人 AI 助手 / 多渠道消息网关 | 个人长期陪伴型智能体 |
| **架构理念** | 生态优先——先把平台接好 | 学习优先——先让 Agent 变聪明 |
| **技术路线** | 本地优先（Self-hosted） | 自我进化（Self-Evolving） |
| **技能来源** | 社区市场（ClawHub 插件市场 `clawhub.ai`），复制粘贴即用 | 使用中自动生成和优化技能 |
| **记忆系统** | 会话按通道隔离持久化 | 深度用户建模 + FTS5 跨会话记忆搜索 |
| **平台支持** | 内置 30+ 渠道（含微信、飞书，走插件/官方适配） | 30+ 平台单网关 + MCP 扩展 |
| **部署方式** | 本地运行 / Docker / 守护进程（`openclaw onboard --install-daemon`） | 本地 + Docker + 无服务器（Daytona/Modal/Vercel Sandbox） |
| **许可证** | MIT | MIT |

![双框架分工：左 OpenClaw 广度（渠道与现成技能），右 Hermes 深度（学习与记忆），hermes claw migrate 一键迁移](../assets/hermes-vs-openclaw.png)

## 深一层：「自我进化」到底是怎么实现的

三个机制各有一条证据链，都可在官方仓翻到原文：

| 机制 | 怎么工作 | 官方出处 |
|------|---------|---------|
| 闭环学习 | 任务完成后提炼 SKILL.md 技能文件，写入前要经你审批；用得多的技能被持续改写 | 官方 README「learning loop」一节 |
| 跨会话检索 | SQLite FTS5 全文索引历史对话，召回后交给 LLM 做摘要融合；中文场景注意仓库里的 `native/fts5_cjk` 分词扩展 | 官方 README 记忆部分 |
| 自动进化研究线 | [hermes-agent-self-evolution](https://github.com/NousResearch/hermes-agent-self-evolution) 用 DSPy + GEPA（Genetic-Pareto 遗传帕累托优化）读执行轨迹、定向变异技能文件；约束很硬：SKILL.md ≤15KB、全量测试通过、只以 PR 形式提交主仓 + 人工审核；单次优化成本约 \$2–10 | 该仓库 README（MIT，2026-08-27 核实） |

![Hermes 闭环学习流程：任务完成 → 提炼技能 → 审批入库 → 复用改进 → 再完成任务，环形闭环](../assets/hermes-learning-loop.png)

*图：Hermes 闭环学习流程——任务完成自动提炼技能，写入前经你审批（pending → approve），入库后在同类任务复用中不断改进，环形闭环「越用越懂我」。*

> 💡 注意分界：主线 hermes-agent 里跑的闭环学习是运行时行为（边用边攒技能）；self-evolution 是研究侧的离线优化管线，产物通过 PR 回流主线。别把两者混成一个东西。

## 什么时候选 Hermes？

适合你，如果：

- 想要一个**能越用越懂你**的 AI 伙伴
- 重视**长期记忆**和上下文积累
- 需要**无服务器部署**，降低闲置成本
- 愿意花时间**培养**，换取更个性化的体验

可能不适合你，如果：

- 想要**开箱即用**、大量现成技能和平台集成 → 选 OpenClaw
- 想把 Agent 编进**自动化流水线**（多 Agent 路由 / Lobster 工作流）→ 选 OpenClaw

## 参考链接

- Hermes Agent 官方文档：`hermes-agent.nousresearch.com/docs/`
- 快速上手：`hermes-agent.nousresearch.com/docs/getting-started/quickstart`
- Provider 全表：`hermes-agent.nousresearch.com/docs/integrations/providers`
- CLI 命令参考：`hermes-agent.nousresearch.com/docs/reference/cli-commands`
- Slash 命令参考：`hermes-agent.nousresearch.com/docs/reference/slash-commands`
- Hermes Agent GitHub：`github.com/NousResearch/hermes-agent`
- 自我进化研究仓：`github.com/NousResearch/hermes-agent-self-evolution`
- Skills Hub（开放技能标准与市场）：`agentskills.io`
- Nous Research 官网：`nousresearch.com`
- 作者博客原文：《小孩儿才做选择！Hermes 和 OpenClaw 我都要！》

---

**下一篇** → [`02-安装与配置.md`](./02-安装与配置.md)：从零跑通 Hermes（一键安装 / OpenClaw 迁移 / 模型与 IM 通道配置）。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
