# 05 从 AgentExecutor 到 LangGraph

> 对照本篇各官方来源核实于 2026-08-28；框架迭代较快，遇不一致以官方为准。

## 这一篇解决什么问题

前四篇讲组件与链（模型、工具、LCEL、RAG——LCEL 即 LangChain Expression Language，用 | 把组件串成链的那套语法），从下一篇起上图编排，中间这座桥就是本篇：AgentExecutor 曾是 LangChain 里跑 Agent 的默认方式，如今官方建议新项目用 LangGraph。

讲它的资料几乎全在旧代文档里，但这个概念值得专门过一遍——不是为了让你写它，而是它是理解「为什么要图编排」的最短路径：旧方案把整个 ReAct 循环封进黑盒，黑盒上那几条预留窄门，正好反衬图上的四张正门。

本篇按这条线走：先看黑盒怎么用、好在哪（第一节）；再逐条拆局限，每条在图上找到正门（第二节）；然后把官方两代文档的口径分开钉死（第三节）；最后给一张心智迁移表和同一任务的两版对比 demo（第四、五节）。读完的自测标准：能说出黑盒循环替你转了哪几步、四条定制需求各自在图上的落点叫什么——文末的 demo 就是这份自测卷。

## 一、三行快跑：黑盒循环的全部优点

**为什么**。官方给 Agent 的定义（v0.3 文档原话）：“Agents are systems that take a high-level task and use an LLM as a reasoning engine to decide what actions to take and execute those actions.”——高层任务进，模型当推理引擎决定下一步干什么。把它跑起来需要三样东西：模型、工具，外加一个负责转循环的运行时。AgentExecutor 就是官方当年配好的那个运行时（同一页原话：a runtime for agents）。

**怎么做**。老教程里的「三行快跑」，形状大致如下（伪代码——当前新版文档已无此入口，签名以 v0.3 官方文档为准）：

```python
llm, tools = ..., [...]                                  # 模型与工具的准备，见 02、03 篇
agent = <用 llm 和 tools 组装一个 ReAct agent>            # 构造入口以 v0.3 文档为准
executor = AgentExecutor(agent=agent, tools=tools, ...)  # 官方为 Agent 配的运行时
executor.invoke({"input": "上海今天适合穿什么？"})         # 一口气跑完整个循环
```

黑盒里转的是一套标准 ReAct 循环：模型出调用意图 → 框架执行工具 → 结果回填 → 再问模型 → 直到不再要工具才交卷。五步里你只提供了两样事实（模型、工具清单），其余全在框里——这既是它上手快的原因，也是问题的根：循环的每一环你都碰不到。

**怎么验证**。跑通即优点，坏在验证：除了最后那句回答，过程对你基本不可读。想知道中间发生了什么，只能在框架预留的出口里翻事后记录，拿到的是日志而非活状态——这条不满意，正好引出下一节的四条局限。

## 二、四条局限，在图里都是一等公民

**为什么**。定制需求的本质多半是改控制流：在流程中间加一步、让某一步换个走法、把过程存下来、让多个角色配合。黑盒的控制流不归你管，这四类需求在 AgentExecutor 里只能在框架预留的窄门里挤；而 LangGraph 的官方定义（架构页原话）就是 “modeling steps as edges and nodes in a graph”——把步骤建成图上的节点与边，四条窄门各有一张正门：

| 定制需求 | AgentExecutor 里 | LangGraph 里（一等公民） |
|---|---|---|
| 循环中间插一步（自检 / 过滤 / 人审） | 没有正门，挤预留窄门 | 就是一个节点：add_node 挂进去，模型与工具之间随你插 |
| 改控制流（失败走另一条路） | 循环路径写死在运行时里 | 一条条件边：路由函数接收当前 state，返回下一个节点名 |
| 持久化与断点恢复 | 运行时不管存档，得自己造 | 框架能力（官方口径 durable execution、persistence），执行状态可存可续——机制见 09 篇 |
| 多角色协调 | 单循环视角，装不下编队 | 旧代官方定位原话就是 stateful, multi-actor applications——图上多组节点各管一个角色（08 篇主场；现行口径见第三节） |

图的三个组件一句话钉死：State 是共享数据结构，节点是干活函数（官方原话：“They receive the current state as input, perform some computation or side-effect, and return an updated state”），边决定下一步——合起来就是那句 “nodes do the work, edges tell what to do next”。于是「插一步」等于加一个函数，「改路径」等于换一条边，控制流从框架内部搬到了你手边。

[agent开发/02 死循环三板斧](../agent开发/02-ReAct循环与工具编排.md)那类自定义护栏（指纹熔断、预算闸）同理：黑盒时代得从窄门挤，图上它们就是普通节点与条件边——07 篇已逐一安放，这里不重复。

**怎么验证**。拿你手头被 AgentExecutor 卡住的那个定制需求对照上表，去 06、07 篇找右列正门的代码形状——需求能在右列找到落点，就是该上图的信号。

![从 AgentExecutor 到 LangGraph：左侧黑盒循环封装，右侧节点与条件边可见，中间箭头标注四条迁移动机](../assets/executor-to-graph.png)

图解：左边循环封装在框里，想插节点、改控制流只能挤预留窄门；右边节点是你写的函数、条件边由你声明，循环分支一目了然——持久化、断点续跑、多角色协调在图里都是一等公民。

## 三、官方口径：两代文档分开读

**为什么**。上一节的落点都在图上，可真去查资料，十有八九撞进旧代文档；拿新版文档找不到 AgentExecutor，又是常态。先认代际再读，能省一半困惑。版本时间线一句话（精确到日期的发布记录见文末 PyPI 条目）：1.0 于 2025 年 10 月发布，0.3 旧线并行维护，文档站上 v0.3 / v0.2 / v0.1 版本选择器与新站并存——AgentExecutor 的正式表述，就在 v0.3 代际里。

**怎么做**。两代口径分开记。

v0.3 代际（[Agents 概念页](https://python.langchain.com/docs/concepts/agents/)）：AgentExecutor 被标注为 legacy，原话是 “LangChain previously introduced the AgentExecutor as a runtime for agents ... we're gradually phasing out AgentExecutor in favor of more flexible solutions in LangGraph.” 同页给出推荐：“We recommend that you use LangGraph for building agents.”

新版文档：agent 主入口换成 create_agent（官方定义 “a minimal, highly configurable harness”，参数为 model / tools / system_prompt），而它 built on top of LangGraph——PyPI 页原话：“LangChain agents are built on top of LangGraph in order to provide durable execution, streaming, human-in-the-loop, persistence, and more.” 并安抚新手：“You do not need to know LangGraph for basic LangChain agent usage.”

换句话说，今天连「接替 AgentExecutor 的新运行时」本身就建在图上；要更深的定制，README 的指向是 “check out LangGraph, our framework for building controllable agent workflows”。

官方现在给的三档分工（安装文档口径）：

| 入口 | 官方定位 | 适合 |
|---|---|---|
| Deep Agents | batteries-included，自带规划、子 Agent、文件系统等常备件 | 常见模式直接上手 |
| create_agent | a minimal, highly configurable harness | 要一个自己说了算的 harness |
| LangGraph | low-level orchestration framework | 确定性流程与 agentic 流程要混着编排 |

顺带钉死 LangGraph 自身的口径，它也分两代：旧代文档原话是 building stateful, multi-actor applications with LLMs（第二节表格引的这句出自旧代，存量教程里还会遇到）；现行新站概览的口径是 long-running, stateful agents 与 low-level orchestration framework and runtime。引旧话没问题，别把它当现行定义引用。

还有一个信号：旧的 LangGraph 迁移指南页如今 301 重定向到新站总览，新站迁移索引不再为 AgentExecutor 留专页——官方现行文档已不为它专门留迁移页。读法结论一句话：认识 AgentExecutor 是为了读懂存量教程与存量代码；新代码从 create_agent 或 LangGraph 起步。

**怎么验证**。三步：打开 v0.3 Agents 概念页搜 AgentExecutor，能看到 legacy 与 phasing out 表述；翻新站迁移索引，确认没有它的专页；再对一眼 README 与 PyPI 的定位句，「新定制需求指向图」的口径两边一致。

## 四、心智迁移表：旧概念直通新图

**为什么**。口径钉死了，接下来解决搬家。学新不弃旧：AgentExecutor 时代的概念没有作废，只是搬了家。三件核心家当各有一个图对应物，搬完家，你的存量理解照常工作：

| AgentExecutor 里 | LangGraph 里 | 一句话 |
|---|---|---|
| 工具列表（tools） | 工具节点 + 条件边组成的环 | 工具还是那份工具，从清单变成图上一条看得见的回路 |
| 隐藏的循环 | 超级步循环：回边 + recursion_limit | 循环从黑盒内部搬到图上一条回边，圈数有官方护栏 |
| 中间步骤 | state 里的增量轨迹 | 节点每步只返回增量（官方原话 “just an update”），过程从日志变成活状态 |

表里冒出两个新词，先钉住。超级步（super-step）：图执行一步的计量单位——这一拍里被激活的节点各执行一遍，算一个超级步，普通循环里跑一圈就是一个超级步。reducer：声明 state 某字段的新值来了怎么并的函数，不声明就默认覆盖，06 篇正式展开。

三行各补一句。第一行：03 篇说过模型只出意图、执行权在你手里，图上这份执行权落成一个工具节点，谁前谁后全看边怎么连。第二行：手造循环里的 max_steps 对应 recursion_limit——它是 config 的顶层 key，别塞进 configurable。configurable 是 config 里留给用户自定义参数的子字典（形如 config={"configurable": {...}}），框架级开关塞进去会被无视——这是官方特别提醒的坑。自 1.0.6 版起默认 1000 步，超限抛 GraphRecursionError。

第三行最值钱：中间步骤成了 state 的一部分，节点返回增量、reducer 负责合并，跑一遍（invoke 一口气跑完，stream 逐步吐增量，用法见 06 篇）就能逐段核对——接上持久化后，这就是可回放的历史，09 篇的正题。

**怎么验证**。拿 07 篇那张「两点一环」的手搓工具循环图逐行对表：三行都能在图上指认出来（工具节点、回边、增量并进 state），迁移就完成了。

## 五、同一任务两版对比

表搬完了，上一个真任务验收：查一个城市的天气，再给一句穿衣建议。先看 AgentExecutor 版怎么写（伪代码，理由同第一节）：

```python
llm, tools = ..., [get_weather]                          # 天气工具用 @tool 声明，见 03 篇
agent = <用 llm 和 tools 组装一个 ReAct agent>
executor = AgentExecutor(agent=agent, tools=tools, ...)
executor.invoke({"input": "上海今天适合穿什么？"})         # 查天气与总结都在黑盒里完成
```

再看 LangGraph 版（可直接复制运行；模型名与 Key 配置以官方文档为准）：

```python
# two_versions.py —— 「查天气再总结」的图版：两个节点三条边
# 依赖：pip install -qU "langchain[openai]" langgraph
# 图 API 形状来源：https://docs.langchain.com/oss/python/langgraph/graph-api（2026-08-28 核实）
from typing import TypedDict

from langchain.chat_models import init_chat_model
from langgraph.graph import END, START, StateGraph

model = init_chat_model("openai:gpt-5.5")     # 厂商前缀写法，与 04 篇的 model_provider 参数两种签名等价；换模型见 02 篇


class State(TypedDict):
    city: str      # 不挂 reducer 默认覆盖：进图后不变
    weather: str   # 覆盖合并：最新工具结果
    summary: str   # 覆盖合并：最终建议


def get_weather(state: State) -> dict:
    return {"weather": f"{state['city']}：晴 26°C"}      # 演示桩；接真 API 不影响结构


def summarize(state: State) -> dict:
    reply = model.invoke(f"天气是「{state['weather']}」，给一句穿衣建议")
    return {"summary": reply.content}    # 消息字段形状以官方文档为准


builder = StateGraph(State)                   # 构造入口与导入路径以官方文档为准
builder.add_node("get_weather", get_weather)
builder.add_node("summarize", summarize)
builder.add_edge(START, "get_weather")        # 入口
builder.add_edge("get_weather", "summarize")  # 固定边：查完必总结
builder.add_edge("summarize", END)

graph = builder.compile()                     # 官方要求：必须 compile 才能使用
result = graph.invoke({"city": "上海"})
print(result["summary"])

for chunk in graph.stream({"city": "上海"}):  # stream 用法见 06 篇，以官方文档为准
    print(chunk)
# ↑ 输出形如（每个超级步一个 chunk，键是节点名）：
# {'get_weather': {'weather': '上海：晴 26°C'}}
# {'summarize': {'summary': '26°C 的天气，穿轻薄长袖正合适'}}
```

预期效果：invoke 打印模型根据工具结果给出的一句穿衣建议；下面的 stream 先吐 get_weather 的增量、再吐 summarize 的增量——两个 chunk 对应两个超级步，「工具结果与最终建议分属两拍」肉眼可见。

两版放一张表里比：

| 对照点 | AgentExecutor 版 | LangGraph 版 |
|---|---|---|
| 查天气这一步在哪 | 黑盒循环里的一次工具调用 | 名叫 get_weather 的节点，函数是你写的 |
| 谁决定流程走向 | 运行时内置的 ReAct 循环 | 三条边画在明面上 |
| 中间插一步（如先过滤再总结） | 没有正门 | add_node 插进两条边之间即可 |
| 过程怎么观测 | 事后翻记录 | stream 逐超级步吐增量 |

说破不公平之处：就这个任务而言，黑盒版代码更少——所以它才流行过。分水岭在第二个月：定制需求一来，图版是加几行（加节点、加边），黑盒版是换方案。取舍一句话：**三行能写完且不打算再改的需求用谁都行，要改的需求上图。** 框架之外的动态编排与批量并行工程怎么在存量项目里落地，是另一本书的主线，本系列只负责 LangChain 与 LangGraph 本身。

## 官方源

- LangChain 文档：https://python.langchain.com
- LangChain GitHub：https://github.com/langchain-ai/langchain
- LangGraph 文档：https://langchain-ai.github.io/langgraph （低层概念页已 301 迁移至新站，见下条）
- LangGraph GitHub：https://github.com/langchain-ai/langgraph
- Graph API 低层概念（State / 节点 / 边 / 条件边 / compile / recursion_limit 出处）：https://docs.langchain.com/oss/python/langgraph/graph-api
- Agents 概念页（v0.3 代际；Agent 定义与 AgentExecutor legacy 表述出处）：https://python.langchain.com/docs/concepts/agents/
- LangGraph 新站概览（现行口径 long-running, stateful agents 与 low-level orchestration framework and runtime 出处；旧版 Introduction 页已重定向，stateful multi-actor 为旧代文档口径）：https://docs.langchain.com/oss/python/langgraph/overview
- 架构页（langgraph = modeling steps as edges and nodes in a graph 出处）：https://python.langchain.com/docs/concepts/architecture/
- PyPI · langchain（版本时间线出处：1.0.0 于 2025-10-18 发布，0.3 末版 0.3.30 于 2026-05-07，核实日最新 1.3.16；built on top of LangGraph 口径出处）：https://pypi.org/project/langchain/
- 安装与三框架分工（Agent = Model + Harness、create_agent 出处；canonical 同 https://python.langchain.com/docs/how_to/install_langchain/ ）：https://docs.langchain.com/oss/python/langchain/overview

## 关联篇目

- [06 LangGraph 核心概念](./06-LangGraph核心概念.md)：图编排的地基，本篇四张正门的概念底座。
- [07 用 LangGraph 造 Agent](./07-用LangGraph造Agent.md)：两点一环的工具循环与三板斧落位。
- [09 持久化与人机协同](./09-持久化与人机协同.md)：局限表第三条正门的深水区。
- [03 工具调用与 LCEL 链](./03-工具调用与LCEL链.md)：「单向用链，拐弯上图」口诀的出处。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
