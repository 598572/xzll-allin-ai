# 07 用 LangGraph 造 Agent

> 对照本篇各官方来源核实于 2026-08-28；框架迭代较快，遇不一致以官方为准。

[agent开发/01 最小可用 Agent](../agent开发/01-最小可用Agent.md) 用四十行跑通了一个真理：Agent = 模型 + 循环 + 工具。这篇做一次翻译——把那个手造循环搬上 LangGraph，两条路都走一遍：prebuilt 的一行省事是怎么省的，等价手搓图的每根骨头长在哪。翻译完，框架在你眼里就没有魔法了：它只是把你写过的 if 和 for，摆到了一张看得见的图上。

## 这一篇解决什么问题

把 [agent开发/01](../agent开发/01-最小可用Agent.md) 那个 40 行手造循环翻译成 LangGraph——既看 prebuilt 的一行省事，也看等价手搓图的每根骨头。翻译完，你对框架的「魔法」就免疫了：以后看到任何「一行出 Agent」的说法，你能拆开说出它替你画了哪两个节点、哪条边；看到任何「框架限制了我」的抱怨，你能指出该在哪个节点下刀。

本文路线：先走 prebuilt 快车道（含一段必须照抄的官方弃用警告），再手搓等价图逐件对照 40 行循环，然后用定制点清单解决「选谁」，最后把 agent开发/02 的死循环三板斧安放到图上。每个小节都按「为什么 → 怎么做 → 怎么验证」走。类名、参数、签名全部对照官方文档与源码核实；官方没给完整形状的地方，宁写清晰占位也不编造。

## 一、prebuilt 快车道：五行一个带工具的 Agent

**为什么**。标准 ReAct 场景——给模型挂几个工具，让它自己决定调不调、调几个——是八成入门需求的原型。这个场景里没有一处值得手写：拓扑固定（模型与工具来回拉扯）、状态就是消息列表、出口只有一个（模型不再要工具）。框架把这套样板封装成 prebuilt 工厂函数，你只出「模型 + 工具」两个事实，其余包办。

**怎么做**。入口是 langgraph.prebuilt 包的 create_react_agent（源码在 langgraph/prebuilt/chat_agent_executor.py，随 PyPI 包 langgraph-prebuilt 发布，撰写时最新版 1.1.0）。五行核心：

```python
# prebuilt_demo.py —— 快车道：模型 + 工具清单，五行出 Agent
# 签名来源：https://raw.githubusercontent.com/langchain-ai/langgraph/main/libs/prebuilt/langgraph/prebuilt/chat_agent_executor.py（2026-08-28 核实）
from langgraph.prebuilt import create_react_agent

def get_weather(city: str) -> str:
    """查询指定城市的实时天气"""
    return f"{city}：晴 26°C"                       # 演示桩函数

tools = [get_weather]                               # 工具清单；声明的完整姿势见 [03 篇](./03-工具调用与LCEL链.md)
agent = create_react_agent(model, tools)            # ① 两个必选参数：模型、工具清单
result = agent.invoke({"messages": messages})       # ② 消息列表进，消息列表出
# model 与 messages 的最短形态（占位不影响循环结构本身；接入细节以官方文档为准，模型构造见 [02 篇](./02-模型接入与提示词模板.md)）：
#   model = init_chat_model("openai:gpt-4o-mini")   # 形态：任何支持工具调用的聊天模型实例
#   messages = [{"role": "user", "content": "上海今天天气怎么样？"}]
# 预期效果：接上真实模型后，模型首轮发起 get_weather，工具结果自动回填再转一圈；
# 模型不再要求调工具时出环，最终回答就在 result 的最后一手消息里。
```

一个参数名陷阱顺带钉死：接记忆的参数叫 checkpointer，不叫 checkpoint——照旧代码手敲写成后者，Python 会直接当未知关键字拒收。

还有一件事实值得先说破：create_react_agent 返回的不是别的东西，就是一个编译好的图对象（类型名叫 CompiledStateGraph）。所以 prebuilt 不是另一种运行时，只是替你画好的一张图——它跟手搓出的图是不是同一种东西，下一节手搓完见分晓，到时两条路的调用形状为什么一模一样，就不用背了。

**先泼一盆官方冷水**。这个函数的 docstring 里带着官方弃用警告：create_react_agent 已被弃用，官方主推 langchain.agents.create_agent。落到现状是两件事：当前官方文档的 agent 主入口已经是 `from langchain.agents import create_agent`（示例形如 `create_agent(model="...", tools=tools)`），workflows-agents 一页里也已不见 create_react_agent 的身影；官方迁移指引在 docs.langchain.com/oss/python/migrate/langgraph-v1。

那这篇为什么还拿它开刀？三个理由：

- 存量教程和在跑的代码里它出镜率极高，你必须认识它；
- 它的参数面就是一张现成的定制点清单，下一节直接拿来做选型表；
- 迁移约等于换个入口，学到的概念一个不浪费。

这也算本仓口号「无废话，源自官网」的现场演示——照抄旧教程之前，先对一眼官网。

**怎么验证**。跑通后把 tools 换成一个必被调用的工具，打印 `len(result["messages"])`：比单轮对话多出「工具调用 + 工具结果」两手，就证明循环真的在框架里转过了；再把工具清单清空跑一遍，消息数应回到最少。两次对照，出环条件（有没有 tool_calls）你自己就摸到了。

## 二、等价手搓图：两个节点一条条件边

**为什么**。prebuilt 省的是样板，藏的是结构。手搓一遍等价图，才知道它替你干了什么、将来想改时从哪里下刀。好消息是这张图小得不像话：两个节点、一条条件边、一条回边——正好是 40 行循环的逐件直译。

**怎么做**。骨架形状照官方 quickstart：

```python
# react_graph.py —— 手搓两节点图：40 行手造循环的图版直译
# 骨架来源：https://docs.langchain.com/oss/python/langgraph/quickstart（2026-08-28 核实）
# model / tools / messages 沿用上一节的占位，初始化以官方文档为准
from langgraph.graph import StateGraph, MessagesState, START, END
from langgraph.prebuilt import ToolNode       # 官方现成的工具执行节点（workflows-agents 页口径）

def llm_call(state: MessagesState):
    # agent 节点：调一次模型；返回增量而非全量，合并进 state 是框架的事（reducer 见 [06 篇](./06-LangGraph核心概念.md)）
    return {"messages": [model.invoke(state["messages"])]}

def should_continue(state: MessagesState):
    # 条件边：路由判据只有一条——最后一手消息带不带 tool_calls（消息字段形状以官方文档为准）
    last = state["messages"][-1]
    return "tool_node" if last.tool_calls else END

builder = StateGraph(MessagesState)                     # 状态就用消息列表
builder.add_node("llm_call", llm_call)                  # 节点一：模型出手
builder.add_node("tool_node", ToolNode(tools))          # 节点二：执行工具并回填，官方代劳
builder.add_edge(START, "llm_call")                     # 入口
builder.add_conditional_edges("llm_call", should_continue, ["tool_node", END])
builder.add_edge("tool_node", "llm_call")               # 回边：观察喂回去，转下一圈

agent = builder.compile()
result = agent.invoke({"messages": messages})
# 预期效果：与 prebuilt 版行为一致——有 tool_calls 进工具节点再回模型，没有就交卷出环。
```

两处细节顺带对齐：add_conditional_edges 的第三参这里给的是候选节点清单，[06 篇](./06-LangGraph核心概念.md) 里见过的映射字典是它的另一种形态，二选一即可；tool_node 不用自己写执行逻辑，ToolNode 是官方 prebuilt 出品——「模型与工具来回拉扯」这半边样板，官方也替你写了。

对照之前，先把左半边补齐——[agent开发/01](../agent开发/01-最小可用Agent.md) 那个 40 行手造循环，剥到骨架就这么几行（完整版见原文）：

```text
for _ in range(MAX_STEPS):                    # 步数硬顶：防失控的强制出口
    resp = call_model(messages)               # 模型推理：答话，或给出调用意图
    if resp["stop_reason"] != "tool_use":     # 模型不再要工具 → 交卷退出
        return resp["content"]
    if name not in ALLOWED: 拒绝              # 工具白名单：不在单内不执行
    result = REGISTRY[name](**args)           # 注册表按名字执行
    messages.append(tool_result(result))      # 结果记账喂回去，转下一圈
```

逐件对照，每一行都有来处：

| agent开发/01 的手造循环 | 图上的落位 |
|---|---|
| `for _ in range(MAX_STEPS)` 大循环 | `tool_node → llm_call` 那条回边：环画在图上，不再写在 for 里 |
| `stop_reason != "tool_use"` 交卷判断 | 条件边 should_continue：无 tool_calls → END |
| `REGISTRY[name](**args)` 动手执行 | tool_node——ToolNode 把执行与回填一起包了 |
| `messages.append(工具结果)` 记账 | 节点返回增量字典，reducer 负责合并 |
| ALLOWED 工具白名单 | 手造时是执行前的一个 if；图里想在模型与工具之间卡一道，就得插一个校验节点——又一条「动结构就手搓」的实证 |
| MAX_STEPS 步数硬顶 | 运行时配置 recursion_limit（形状以官方文档为准，见第四节） |

看懂这张表，prebuilt 就不神秘了：create_react_agent 就是把这张「两点一环」的小图，连同工具执行、消息记账，一次性替你画好。

![prebuilt 与手搓对照：左侧 create_react_agent 收模型与工具吐编译好的图，右侧 llm_call 加 tool_node 成环、条件边出 END，中间标注行为一致、自由度不同](../assets/prebuilt-vs-graph.png)

图解：两条路产出的是同一种东西——编译好的图对象，invoke 形状一模一样，所以说行为一致；差别在自由度。左侧只能改参数面里的东西，签名就是它的能力边界；右侧节点、条件边、回边全部摊开，想插校验节点、想改路由，从哪下刀都看得见——这正是下一节选型清单的判据来源。

补一句方向性的：LangGraph 还有 functional API（from langgraph.func import entrypoint, task），用写函数的思路表达同样逻辑。入门期建议先把图形态钉死——图是官方概念的公共载体，函数形态当语法糖备查即可。

**怎么验证**。两招半。看结构：agent.get_graph(xray=True).draw_mermaid_png() 直接导出整张图的 PNG，肉眼确认「两点一环」——这一步只需要 compile 不需要模型，零成本先做。

看过程：换 `agent.stream({"messages": messages}, stream_mode="updates", version="v2")`，图每跑完一步吐一条增量（官方叫超级步：一个节点执行、状态合并一次，算一轮），你能亲眼看 llm_call 与 tool_node 交替出现、最后一手之后出环——这就是 40 行循环里那行调试 print 的框架版。顺带说破 version：它是流式输出格式的版本号，挂 `version="v2"` 后每条输出统一成形状一致的字典，不再随选项变形状（官方要求 LangGraph ≥ 1.1）。

半招备查：stream_mode 之外还有一条事件流 `graph.stream_events(...)`——它按消息、状态值等类型分开送达，每类各给一路独立输出，不用自己从混合流里挑。官方把它列为新应用的推荐观测面（streaming 页口径；版本号写法以官方文档为准）。看结构零成本、看过程要模型，顺序别反。

## 三、定制点清单决定选谁

**为什么**。两条路都走通了，接下来是选谁的问题。选 prebuilt 还是手搓，不靠口味，靠清单：把定制需求一条条列出来，数哪些塞得进 prebuilt 的参数面——签名就是它的能力边界，签名外的东西强塞，等于绕着框架设计走。所以先把签名整个摊开（2026-08-28 对照源码核实，来源同第一节）：

```python
create_react_agent(
    model, tools, *,
    prompt=None,               # 提示词
    response_format=None,      # 结构化输出
    pre_model_hook=None,       # 模型调用前插一刀
    post_model_hook=None,      # 模型调用后插一刀
    state_schema=None,         # 改状态形状
    context_schema=None,       # 改上下文形状
    checkpointer=None,         # 跨轮记忆
    store=None,                # 长期记忆
    interrupt_before=None,     # 人审卡点（节点前停）
    interrupt_after=None,      # 人审卡点（节点后停）
    debug=False, version="v2", name=None,
) -> CompiledStateGraph
```

**怎么做**。把定制需求按「能不能表达进上面这串参数」分档：

| 你的定制需求 | 参数面内？ | 落点 |
|---|---|---|
| 换模型、改提示词 | 内 | model / prompt 传参即可 |
| 加跨轮记忆 | 内 | checkpointer（内存版当前口径是 InMemorySaver，旧写法 MemorySaver 以当前文档为准；Sqlite/Postgres 选型与 thread_id 语义见 [09 篇](./09-持久化与人机协同.md)） |
| 要求结构化交付 | 内 | response_format |
| 模型调用前/后插一刀 | 内 | pre_model_hook / post_model_hook |
| 节点级人审卡点 | 内（半） | interrupt_before / interrupt_after 能指定停在哪；「问什么、怎么恢复」的完整交互要靠 interrupt 与 Command，见 [09 篇](./09-持久化与人机协同.md) |
| 加检索、评分等新节点 | 外 | 手搓：add_node 加进去 |
| 多角色路由、复杂控制流 | 外 | 手搓：条件边随你画（[08 篇](./08-多Agent编排.md)主场） |

判断准则一句话：**动「配置」用 prebuilt，动「结构」用手搓。** 需求清单里只要出现「中途插一步」「失败走另一条路」，就别犹豫——传参表达不了的要害只有一类：往图里加节点、改路由。中间地带也有经验法：hook 里要塞超过十几行业务，说明那是个节点不是钩子，搬出来自己画。顺带一提，prebuilt 给了 state_schema / context_schema 让你改状态与上下文的形状，但改得了形状改不了拓扑——加不了节点的 prebuilt，终究是那张两点一环的小图。

**怎么验证**。拿两条真需求各走一遍：「换个提示词让回答更简洁」，传 prompt 两分钟完事，说明它留在参数面内；「回答前先检索知识库」，翻遍参数面没有落点，说明 prebuilt 到站了、该手搓。边界感是练出来的，不是背出来的。

## 四、三板斧在图上的落位

**为什么**。图会跑了、选型会做了，还差一道必答题：防失控。[agent开发/02](../agent开发/02-ReAct循环与工具编排.md) 讲过失控的三种形态与对应三道闸：步数硬顶、重复熔断、预算硬顶。搬进框架，失控形态一个没少，三道闸一道不能丢——但落位变了：有的官方直接给，有的还得自己写。这正是手搓一遍的回报：黑盒时代你不知道护栏该放哪，图上它们的位置一目了然。

**怎么做**。落位表（凡本篇未给出具体形状的，一律以官方文档为准）：

| 三道闸（agent开发/02） | 图上的落位 | 要点 |
|---|---|---|
| 步数硬顶 | 运行时配置 recursion_limit | 图把循环圈数叫递归步，超限即停——官方给的现成闸门；传法是 invoke 时挂 config，默认值与触顶行为 [06 篇](./06-LangGraph核心概念.md)已对照官方核实过，不重复 |
| 重复熔断 | 手搓：自定义节点或条件边 | 调用指纹（工具名 + 归一化参数）计数进 state，连续同指纹超阈值就路由到兜底节点——02 篇那段指纹代码原样搬进节点即可 |
| 预算硬顶 | 手搓：自定义节点 + 条件边 | 累计消耗写进 state，条件边见超线即路由 END 或求助节点；记得算累计值——单轮合规、累计烧穿才是常态 |

02 篇表格里还有第四道墙钟硬顶，落位同理：节点里记开始时刻、条件边里判超时，不再单列。落位逻辑一句话：**官方替你挡的是「圈数」这种通用失控，你自己挡的是「业务」这种具体失控。** 用 prebuilt 想装后两道，没有正门，只能从 pre_model_hook / post_model_hook 的窄门挤——又一次验证第三节的分界线：要装的护栏一旦动结构，就该手搓。

**怎么验证**。把手搓图的 recursion_limit 调到很小（比如 2）跑一个需要四步的任务：图应在顶上停住，而不是烧穿账单；再在 should_continue 前面加一个记指纹的节点，喂它 02 篇那个「原地打转」的桩模型，看重复熔断先于步数触顶。每道闸单独演练过，这张图才敢说有底。

## 官方源

- LangGraph 文档总览（新站）：https://docs.langchain.com/oss/python/langgraph/overview （旧域 langchain-ai.github.io/langgraph 已不再承载文档，访问只返回迁移页——旧教程里这个域名的链接会批量失效，是照抄旧代码的第一坑）
- LangGraph · Quickstart：https://docs.langchain.com/oss/python/langgraph/quickstart （StateGraph / START / END 导入、MessagesState 建图、两节点加条件边、compile 与 invoke、get_graph(xray=True).draw_mermaid_png() 出自此处；functional API 的 entrypoint / task 亦见此页）
- LangGraph · Workflows and agents：https://docs.langchain.com/oss/python/langgraph/workflows-agents （ToolNode 出自此处；该页已不出现 create_react_agent）
- create_react_agent 源码（langgraph-prebuilt）：https://raw.githubusercontent.com/langchain-ai/langgraph/main/libs/prebuilt/langgraph/prebuilt/chat_agent_executor.py （完整签名、checkpointer 参数名、弃用警告出自此处）
- LangChain · Agents：https://docs.langchain.com/oss/python/langchain/agents （当前主入口 create_agent 出自此处）
- LangGraph · Add memory：https://docs.langchain.com/oss/python/langgraph/add-memory （InMemorySaver 与 thread_id 调用形状出自此处）
- LangGraph · Checkpointers：https://docs.langchain.com/oss/python/langgraph/checkpointers （SqliteSaver / PostgresSaver 选型与 thread_id 主键语义出自此处）
- LangGraph · Interrupts：https://docs.langchain.com/oss/python/langgraph/interrupts （interrupt 与 Command 恢复形状出自此处）
- LangGraph · Streaming：https://docs.langchain.com/oss/python/langgraph/streaming （stream_mode 取值与 stream_events 事件流出自此处）
- GitHub：https://github.com/langchain-ai/langchain 、https://github.com/langchain-ai/langgraph

## 关联篇目

- [06 LangGraph 核心概念](./06-LangGraph核心概念.md)：state、节点、条件边的地基篇，本文的图就搭在那套词汇之上。
- [08 多 Agent 编排](./08-多Agent编排.md)：从单图到编队。把编排思维搬进真实存量工程（动态工作流、批量并行）是另一本书的主线，本系列只负责框架本身。
- [09 持久化与人机协同](./09-持久化与人机协同.md)：checkpointer、interrupt、thread_id 的深水区。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
