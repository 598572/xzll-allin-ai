# Agent 框架 · LangChain 与 LangGraph 实战

> 对照本目录各篇官方来源核实于 2026-11-24；框架迭代较快，遇不一致以官方为准。

[agent开发](../agent开发/) 教你**不绑框架亲手造**一个真 Agent——造过一遍的人再看框架，看的是「它替我做了什么、藏了什么」。本目录正面回答后者：LangChain 与 LangGraph 的当代架构怎么用、每个概念对应手造时的哪一块、哪些坑官方文档没写。

| 篇目 | 一句话 | 难度 |
|---|---|---|
| [01 LangChain 全景与生态](./01-LangChain全景与生态.md) | 当代定位是 `create_agent` 这个 Agent harness：Runtime / Framework / Harness 三分法、分层架构表、与 LangGraph / Deep Agents 的分工口诀 | 🟢 入门 |
| [02 模型接入与提示词模板](./02-模型接入与提示词模板.md) | `init_chat_model` 一行换厂商、消息与 `content_blocks`、模板与 agent 里的 `system_prompt` / `@dynamic_prompt`、结构化输出两条路径 | 🟡 上手 |
| [03 工具调用与 LCEL 链](./03-工具调用与LCEL链.md) | `@tool` 声明工具，手动 `bind_tools` 与 `create_agent` 两条使用路径、`ToolRuntime` 取运行时信息，LCEL 在 1.x 里的位置 | 🟡 上手 |
| [04 RAG 全家桶实战](./04-RAG全家桶实战.md) | loaders → splitters → embeddings → vectorstores → retrievers 五件套与手造版对照，检索优化与把检索做成工具 | 🔴 进阶 |
| [05 从 AgentExecutor 到 LangGraph](./05-从AgentExecutor到LangGraph.md) | AgentExecutor → `create_react_agent`（已弃用）→ `create_agent` 或 Graph API 三站，黑盒循环的四条局限在图上各有一张正门 | 🟡 上手 |
| [06 LangGraph 核心概念](./06-LangGraph核心概念.md) | StateGraph 的状态 / 节点 / 边与条件边 / Send / Checkpointer，compile 后的 invoke、stream 与步数上限 | 🟡 上手 |
| [07 用 LangGraph 造 Agent](./07-用LangGraph造Agent.md) | `create_agent` 快车道与等价手搓图逐件对照，定制点清单决定选谁，死循环三板斧在图上的落位 | 🟡 上手 |
| [08 多 Agent 编排](./08-多Agent编排.md) | 默认单 Agent 多工具，拆分的正当理由是上下文隔离；subagents / handoffs / skills / router / custom workflow 五种模式与子图分层 | 🔴 进阶 |
| [09 持久化与人机协同](./09-持久化与人机协同.md) | Checkpointer 每个超级步自动存档、thread 四种续跑调法、Store 长期记忆、interrupt 卡点问人与审批粒度 | 🔴 进阶 |
| [10 Agentic RAG 与部署](./10-Agentic-RAG与部署.md) | 让 Agent 决定何时检索：四节点决策循环与 SQL Agent；LangSmith 与部署只给导览，细节在 16、17 篇 | 🔴 进阶 |
| [11 框架全景与选型](./11-框架全景与选型.md) | 运行时 / 框架 / Harness 三层地图，十五个框架与 SDK 的核心抽象横评、选型决策表与迁移成本 | 🔴 进阶 |
| [12 Agent 与中间件](./12-Agent与中间件.md) | `create_agent` 这个 harness 拆开看：六个钩子与官方预置中间件全表、Runtime 注入、护栏、MCP 接入与多 Agent | 🔴 进阶 |
| [13 Deep Agents](./13-Deep-Agents.md) | 开箱即用的 agent harness：规划、虚拟文件系统、子代理与长期记忆，外加权限、沙箱、技能与上生产 | 🔴 进阶 |
| [14 流式与前端集成](./14-流式与前端集成.md) | 三层流式栈：stream modes、event streaming 与 `useStream`，把 LangGraph 的事件流接成 React 界面 | 🔴 进阶 |
| [15 Durable Execution](./15-Durable-Execution.md) | 挂上 checkpointer 不等于持久执行：重试、超时、错误处理、优雅停机，副作用不重复的两条路 | 🔴 进阶 |
| [16 LangSmith 观测与评测](./16-LangSmith观测与评测.md) | 追踪是评测的地基：数据集、四类评测器、实验对比，在线评测与标注队列把线上失败收回来 | 🔴 进阶 |
| [17 Agent Server 部署](./17-Agent-Server部署.md) | 把图变成可运维的服务：Assistant / Thread / Run 三原语、部署形态、`langgraph.json`、CLI 命令、鉴权与多租户 | 🔴 进阶 |

**学习路径**（按水平分四步）：

1. **入门 · 先认清新定位**：[01 LangChain 全景与生态](./01-LangChain全景与生态.md)
2. **上手 · 组件与图的基本功**：[02 模型接入与提示词模板](./02-模型接入与提示词模板.md) → [03 工具调用与 LCEL 链](./03-工具调用与LCEL链.md) → [05 从 AgentExecutor 到 LangGraph](./05-从AgentExecutor到LangGraph.md) → [06 LangGraph 核心概念](./06-LangGraph核心概念.md) → [07 用 LangGraph 造 Agent](./07-用LangGraph造Agent.md)
3. **进阶 · 两条线按目标挑**：标准循环要定制的走 [12 Agent 与中间件](./12-Agent与中间件.md) → [13 Deep Agents](./13-Deep-Agents.md)；流程要自己画的走 [08 多 Agent 编排](./08-多Agent编排.md) → [09 持久化与人机协同](./09-持久化与人机协同.md) → [10 Agentic RAG 与部署](./10-Agentic-RAG与部署.md)；只关心 RAG 的看 [04 RAG 全家桶实战](./04-RAG全家桶实战.md) 再进 10
4. **进阶 · 上生产**：[14 流式与前端集成](./14-流式与前端集成.md) → [15 Durable Execution](./15-Durable-Execution.md)（09 的续篇）→ [16 LangSmith 观测与评测](./16-LangSmith观测与评测.md) → [17 Agent Server 部署](./17-Agent-Server部署.md)；要不要换/混用框架，看 [11 框架全景与选型](./11-框架全景与选型.md)

**配套阅读**：[agent开发/01 最小可用 Agent](../agent开发/01-最小可用Agent.md)——先手造再框架，概念一一对应；[04 RAG 工程大章](../agent开发/04-RAG工程大章.md)——框架之外的工程原理（切片/混合检索/评测）两边通用。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本目录所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
