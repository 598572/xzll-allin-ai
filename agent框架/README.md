# Agent 框架 · LangChain 与 LangGraph 实战

> 对照本目录各篇官方来源核实于 2026-08-28；框架迭代较快，遇不一致以官方为准。

[agent开发](../agent开发/) 教你**不绑框架亲手造**一个真 Agent——造过一遍的人再看框架，看的是「它替我做了什么、藏了什么」。本目录正面回答后者：LangChain 与 LangGraph 的当代架构怎么用、每个概念对应手造时的哪一块、哪些坑官方文档没写。

| 篇目 | 一句话 | 难度 |
|---|---|---|
| [01 LangChain 全景与生态](./01-LangChain全景与生态.md) | 1.0 时代的分层架构：core / partner packages / community | 🟢 入门 |
| [02 模型接入与提示词模板](./02-模型接入与提示词模板.md) | init_chat_model 一行换百模，模板与结构化输出 | 🟡 上手 |
| [03 工具调用与 LCEL 链](./03-工具调用与LCEL链.md) | @tool 声明工具，LCEL 管道把组件串成链 | 🟡 上手 |
| [04 RAG 全家桶实战](./04-RAG全家桶实战.md) | loaders → splitters → embeddings → vectorstores → retrievers | 🔴 进阶 |
| [05 从 AgentExecutor 到 LangGraph](./05-从AgentExecutor到LangGraph.md) | 传统 Agent 的写法与局限，为什么社区转向图编排 | 🟡 上手 |
| [06 LangGraph 核心概念](./06-LangGraph核心概念.md) | StateGraph：状态 / 节点 / 边 / 条件边 / Checkpointer | 🟡 上手 |
| [07 用 LangGraph 造 Agent](./07-用LangGraph造Agent.md) | prebuilt 的 create_react_agent 与手搓图版工具循环 | 🟡 上手 |
| [08 多 Agent 编排](./08-多Agent编排.md) | supervisor / swarm / handoff / 子图四种拓扑 | 🔴 进阶 |
| [09 持久化与人机协同](./09-持久化与人机协同.md) | Checkpointer 断点续跑，interrupt 卡点问人 | 🔴 进阶 |
| [10 Agentic RAG 与部署](./10-Agentic-RAG与部署.md) | 让 Agent 决定何时检索 + LangSmith 可观测 + 上线路径 | 🔴 进阶 |
| [11 框架全景与选型](./11-框架全景与选型.md) | LangGraph / OpenAI Agents SDK / CrewAI / MS Agent Framework 横评与选型 | 🔴 进阶 |

**学习路径**：没用过框架的按 01 → 顺序读；直接想上图编排的从 05 过渡进 06；只关心 RAG 的看 04（组件全家桶）与 10（Agentic RAG）；选型视野（要不要换/混用框架）看 11。

**配套阅读**：[agent开发/01 最小可用 Agent](../agent开发/01-最小可用Agent.md)——先手造再框架，概念一一对应；[04 RAG 工程大章](../agent开发/04-RAG工程大章.md)——框架之外的工程原理（切片/混合检索/评测）两边通用。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本目录所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
