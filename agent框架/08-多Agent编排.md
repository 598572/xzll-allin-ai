# 08 多 Agent 编排

> 对照本篇各官方来源核实于 2026-08-28；框架迭代较快，遇不一致以官方为准。

[agent开发](../agent开发/) 目录把单 Agent 造到了能跑，这篇回答下一个自然会被问的问题：一个不够用时，要不要拆成多个？立场先放在最前面——**默认单 Agent 多工具，拆分的正当理由是上下文隔离**。其余理由，多半是被教程带出来的节奏。

## 这一篇解决什么问题

「要不要拆多 Agent」是被问最多也最容易做过头的问题。市面上的多 Agent 内容大多直接教你怎么拆，很少先问你为什么要拆；官方反而把话挑明了——LangChain 多 Agent 文档的核心主张原话是「At the heart of multi-agent design is context engineering」：多 Agent 设计的核心是上下文工程。翻译成人话：拆分动的是上下文，不是「人数」。你的问题如果不是上下文问题，多 Agent 就不是答案。

这篇先立判断标准（什么时候不拆），再把四种拓扑各摆一遍——supervisor、swarm 与 handoff、子图，每种配最小代码形状与「什么时候才用」，最后给一份反面清单。类名、参数全部对照官方文档与 API 参考核实；官方没给完整形状的地方，宁写清晰伪代码也不编。

## 一、默认答案：单 Agent 多工具

**默认答案永远是单 Agent 多工具，因为拆分有三笔真实成本，每一笔都在暗处记账。** 状态同步——多一个 Agent 就多一份要维护一致的状态；上下文交接——每一次交接都是有损压缩，A 知道的细节 B 未必知道；调试翻倍——两个模型各自发挥，失败组合数是相乘不是相加。LangGraph 自己的定位也说得克制：GitHub README 原话是「Low-level orchestration framework for building stateful agents」——低层编排框架，是你手里的编排工具，不是「拆了就变强」的承诺书。

怎么做：先给单 Agent 满配，再谈拆分。满配清单就四条——工具列表给全、每个工具的 description 写到「模型不用猜」、系统提示里把分工写清、上下文预算控住。验收标准也直白：一个没读过你代码的人，只看工具描述能不能猜对每个工具的用途；猜不对，先修描述。多数「单 Agent 不行」的案例，复盘下来是工具描述太烂或提示词没写清，不是数量不够。

**怎么验证**：把失败案例摊开自查——失败原因是「上下文被无关工具与历史污染」，还是「单循环能力不足」？前者才有资格谈拆分；后者先回去修提示词和工具。这一步能拦下大多数不该发生的拆分。

## 二、拆分的正当理由：上下文隔离

**拆分唯一站得住的理由是上下文隔离，判据很具体：不同 Agent 需要不同的工具集、不同的系统提示、不同的上下文预算。** 检索员不需要执行器的工具——工具列表越短，模型选错的概率越低，上下文越干净，这就是隔离的全部收益来源。

怎么做，官方就给了两大模式（LangChain 多 Agent 文档表格原文）：

| 模式 | 官方定义（逐字） | 控制流 |
|---|---|---|
| Tool Calling | A supervisor agent calls other agents as tools（调度 Agent 把其他 Agent 当工具调） | Centralized（中心化） |
| Handoffs | The current agent decides to transfer control to another agent（当前 Agent 自己决定移交控制权） | Decentralized（去中心化） |

两种模式可以混用：handoffs 负责切换 Agent，每个 Agent 内部再把 subagent 当 tools 调；Agent 之间的通信靠 shared state 与 handoff 两件东西。

拆之前还要算一笔性能账。官方总览页给了对比（同一页还列了 Subagents、Skills、Router 等形态）：

| 形态 | 官方对比 | 代价 |
|---|---|---|
| Subagents | 无状态，每轮成本恒定 | 重复请求一点不省 |
| Handoffs / Skills 等有状态模式 | 重复请求省 40-50% 的调用 | Handoffs 跨专长领域的任务只能串行 |

表里的形态名先补一句定义，别靠名字猜：Subagents——主 Agent 把子代理当工具协调，路由全过主 Agent，天生无状态；Skills——单个 Agent 按需加载专项提示词与知识，控制权不外出；Router——先用一步路由把输入分类，再分给专门的 Agent。

40-50% 省的是模型调用次数，不是 token：Handoffs、Skills 这类有状态模式，对话史与已加载的上下文由框架续着，重复请求不用从头重新交底；无状态的 Subagents、Router 每轮从零再来，一点不省。所以「并行跨领域」是 Subagents、Router 的长处，「跨领域只能串行」是 Handoffs 的短处——官方对同一场景给过两边的调用量对比，差距正是这么来的。

三笔账摆在一起，够你否掉一半拆分方案：要恒定成本还是要省重复调用，要并行跨领域还是要控制权自由流转，先想清楚再画架构图。

**怎么验证**：两个「Agent」如果共享同一份提示词和工具列表，那不叫拆分，叫复制——成本翻倍、收益为零。拆完逐个自查：每个 Agent 的系统提示、工具列表、能看见的历史，是否至少有一处实质不同；答不上不同在哪，就合回去。

![图：四种拓扑一屏看清——默认单 Agent 多工具、supervisor 中心调度、swarm 控制权流转、子图分层](../assets/multi-agent-topology.png)

图解：四块小面板就是四种取舍。没上下文冲突就停在第一块，加工具不加 Agent；分工能画成流水线，上 supervisor 中心调度；对话式角色轮换走 swarm，控制权按专长直接移交；单个 Agent 内部复杂到要自己的节点和条件边了，才嵌成子图。每块下方那句「适用」就是选型判断的入口，后三节逐个展开。

## 三、supervisor：中心调度

判断标准立住了，下面逐个过拓扑。**supervisor 是中心化拓扑：一个调度 Agent 决定把任务派给谁、把结果汇总回来**，控制流 Centralized，适合分工明确的流水线型任务——A 的产出就是 B 的输入，调度席看全局，专家只看自己的一亩三分地。

怎么做有两条路，选择依据一句话：要快用库，要懂就手写。**库版**分三步看。

先装先建：`pip install langgraph-supervisor`（要求 Python >= 3.10），官方自述是「A Python library for creating hierarchical multi-agent systems using LangGraph」，核心是一个 central supervisor agent 控制通信流与任务委派。专家用 `langgraph.prebuilt.create_react_agent(model, tools=..., name=..., prompt=...)` 创建——07 篇摊开过它的签名：name、prompt 都是星号后的关键字参数，只能按名传；也是 07 篇说过，这个函数已被官方弃用，本篇沿用只为对照，新项目请用 `langchain.agents.create_agent`。`name` 就是调度席喊它用的名字。

再管交接话术。消息历史管理是它的一等公民（官方 Features 原话：Flexible message history management），交接相关的参数一张表看清：

| 参数 | 作用 |
|---|---|
| `output_mode` | 在 `"full_history"` 与 `"last_message"` 之间切换，决定交接时给专家带多少历史 |
| `supervisor_name` / `add_handoff_messages` / `handoff_tool_prefix` | 管交接消息的样式与前后缀 |

最后搭多级层级：supervisor 管 supervisor，就能层层向上汇报；`.compile()` 还能接 checkpointer（InMemorySaver）与 store（InMemoryStore）：

```python
# pip install langgraph-supervisor   # 要求 Python >= 3.10，版本以官方参考为准
from langgraph_supervisor import create_supervisor
from langgraph.prebuilt import create_react_agent

researcher = create_react_agent(model, tools=[web_search], name="researcher", prompt="...")
coder      = create_react_agent(model, tools=[run_python], name="coder", prompt="...")
app = create_supervisor([researcher, coder], model=model).compile()   # 其余参数以官方参考为准
# 预期效果：调度 Agent 把 researcher / coder 当工具调，派活、收结果、汇总，全程一个中心
```

**手写版**：注意 langgraph-supervisor 参考页顶部已经加了注——官方现在更推荐直接用 tool-calling 方式手写 supervisor 模式。思路不复杂：给调度 Agent 绑两个「派工工具」（transfer_to_researcher、transfer_to_coder），模型调哪个就是派给谁，条件边照 tool_calls 路由。第六节的 demo 就是这个手写版的完整骨架。

什么时候才用：任务能画成清晰的分工流水线、需要一个可审计的调度席位、或者要多级层级向上汇报。反例是对话式角色轮换——硬套 supervisor 会把每一步都绕回中心，平添延迟。

**怎么验证**：把 `output_mode` 在 full_history 与 last_message 之间切一遍，对比专家各自能看到多少历史。这一眼就能看清「交接时带多少上下文」是 supervisor 模式最真实的旋钮，也是反面清单里「交接协议」的伏笔。

## 四、swarm 与 handoff：控制权流转

supervisor 把决策权收在中心，swarm 正好相反——**swarm 是去中心化拓扑：控制权在 Agent 之间直接移交，没有总指挥。** 官方定义逐字是「A swarm is a type of multi-agent architecture where agents dynamically hand off control to one another based on their specializations. The system remembers which agent was last active」——按专长动态移交控制权，系统记住上次活跃的是谁。适合对话式场景里的角色轮换：客服接单转专家，专家干完直接交棒，不必每步都回中心。

怎么做：库是 langgraph-swarm（`pip install langgraph-swarm`），核心 API 一眼可数——`create_swarm`、`create_handoff_tool`、`add_active_agent_router`、`SwarmState`。最短形状——先把两个专家按 name 建出来，再注册进 swarm：

```python
from langgraph_swarm import create_swarm
from langgraph.prebuilt import create_react_agent

model = ...  # 待接入点：任何支持工具调用的模型实例（同第六节）
alice = create_react_agent(model, tools=[...], name="Alice", prompt="客服：先接单答疑")
bob   = create_react_agent(model, tools=[...], name="Bob",   prompt="技术专家：接手升级问题")
# default_active_agent 传的是创建时声明的 name 字符串（"Alice"），不是 Python 变量名
app = create_swarm([alice, bob], default_active_agent="Alice").compile(checkpointer=...)  # checkpointer 见下
# 预期效果：alice 干完按专长把控制权移交给 bob（或反之），返回的是 StateGraph，编译后才能跑
```

这里有个官方专门加 Important 提醒的坑：**不加 checkpointer，多轮对话会「forget」which agent was last active**——「记住谁在岗」靠的是 checkpointer 的持久化，不是框架魔法。checkpointer 是什么、怎么接，见 [09 持久化与人机协同](./09-持久化与人机协同.md)。

再往下钻一层，handoff 工具的底层形状官方给了逐字形状：

```python
from langgraph.types import Command
# 自定义 handoff tool 的返回形状（官方逐字）：
Command(goto=agent_name, graph=Command.PARENT,
        update={"messages": ..., "active_agent": agent_name})
# graph=Command.PARENT：跳转目标登记在上一层图（父图），不是当前子图——父图/子图的分工下一节展开
# active_agent 就是「谁在岗」的记账字段
```

默认的 `create_handoff_tool` 会把全量消息历史带过去，想精简就得自己写；自己写的前提是 Agent 的 tool-calling 节点能处理「返回 Command 的工具」，prebuilt 的 ToolNode 就支持。顺带一个版本口径：docs 的 multi-agent 页里 Handoffs 一节标注 Implementation「Coming soon」——那是 langchain.agents 里的新封装，今天能直接跑的是 langgraph-swarm 这个库。同一件事新旧两套封装并存，抄错教程就会 import 报错，这正是每篇都让你对照官方核实的理由。

什么时候才用：轮次之间没有天然的总指挥、角色切换逻辑本身就是业务（转接、会诊、接力审稿）。分工能画成流水线的，回上一节用 supervisor。

**怎么验证**：故意不传 checkpointer 跑两轮，亲眼看到第二轮忘了上次是谁在岗——这个坑读十遍文档不如亲手踩一次。

## 五、子图分层：Agent 本身是张图

前两节接的是 Agent 之间的线，这一节往下钻一层。**复杂系统里每个 Agent 常常自己也是一张图，嵌进父图当节点——这是复杂系统的组织方式，与微服务分层同构。** 父图管编排（谁接谁的班），子图管自己的内政（检索节点、审核节点、自己的条件边），两层各自演化。上层看拓扑、下层看实现，接口（状态）定清楚就行。

怎么做，三个官方形状。其一，子图可扩展自己的状态字段，官方示例原形是 `class CustomState(AgentState)`。其二，工具里要更新外层状态时，不是直接返回 dict，而是包一层 `langgraph.types.Command(update={...})`，并把调用 ID 声明成 `Annotated[str, InjectedToolCallId]` 参数——框架调用工具时自动把本次调用的 ID 填进这个参数，靠它对上「这次更新对应哪次工具调用」，私有字段就不会错挂到外层（完整签名以官方文档为准）：

```python
from typing import Annotated
from langgraph.types import Command, InjectedToolCallId

# 意图示意（完整签名以官方文档为准）：子图工具向父图回传状态的标准姿势
def record_finding(finding: str,
                   tool_call_id: Annotated[str, InjectedToolCallId]):
    # tool_call_id 不用传值：框架调用工具时自动填入本次调用的 ID
    return Command(update={"findings": finding})
```

其三，不想手搓嵌套的，生态里有现成的上层封装——GitHub README 原话，Deep Agents 是「a higher-level package built on LangGraph for agents that can plan, use subagents, and leverage file systems」，要「规划 + 子代理 + 文件系统」全家桶，先看它再决定要不要自己搭。

什么时候才用：单个 Agent 的内部流程已经复杂到需要自己的节点和条件边；或者要把一张现成的图（比如官方 Agentic RAG 教程里那张「模型自己决定何时检索」的图——`generate_query_or_respond`、`grade_documents`、`rewrite_question`、`generate_answer` 四个节点，用 `add_conditional_edges` 分支）整体嵌进你的系统。代价也说清楚：嵌套之后调试要跨两层看状态，观测面变大。

**怎么验证**：单独 invoke 子图节点，确认它的私有状态字段不外泄、该回传的字段正常回传。层与层之间只有声明过的状态是合法通道，边界测试在图嵌图的结构里比单体图里更重要。

## 六、supervisor 最小骨架

三种形状过完，拼一张能跑的。demo 用手写版——一个调度节点 + 两个专家 + 条件边路由，每根骨头都对应前文一个概念（专家创建照 langgraph-supervisor 参考、图组装照官方 Agentic RAG 教程的 `StateGraph` / `add_conditional_edges` 形状）：

```python
# supervisor_min.py —— 手写 supervisor 最小骨架：调度节点 + 两个专家 + 条件边路由
# 2026-08-28 核实；具体参数以官方文档为准。模型接入方式见本仓 02 篇。
from langgraph.graph import END, START, MessagesState, StateGraph
from langgraph.prebuilt import create_react_agent
from pydantic import BaseModel, Field

model = ...  # 待接入点：跑之前必须定义，否则整段抛 NameError
#   最短定义见 02 篇：from langchain.chat_models import init_chat_model
#                    model = init_chat_model("openai:gpt-4o-mini", temperature=0)

def web_search(query: str) -> str:              # 演示桩：换成你的真检索工具
    return "（检索结果）"

def run_python(code: str) -> str:               # 演示桩：换成你的真执行工具
    return "（执行结果）"

# 两个专家：工具集与提示词互不重叠——拆分的全部意义就在这两处隔离
researcher = create_react_agent(model, tools=[web_search],
                                name="researcher", prompt="只负责检索汇总资料，不写代码")
coder = create_react_agent(model, tools=[run_python],
                           name="coder", prompt="只负责写代码执行验证，不上网")

class TeamState(MessagesState):                 # 扩状态的写法同官方 class CustomState(AgentState)
    next: str                                   # 调度席的派工决定：researcher / coder / FINISH

class NextDecision(BaseModel):                  # 调度员的裁决契约：三选一
    next: str = Field(description="researcher、coder、FINISH 之一")

def decide_next(messages):
    # 最小实现：把对话再递给一次模型当调度员，用结构化输出把裁决钉死成三选一
    plan = model.with_structured_output(NextDecision).invoke([
        {"role": "system",
         "content": "你是调度员。根据对话决定下一步交给谁，只准三选一。"},
        messages[-1],
    ])
    return plan.next

def supervisor(state: TeamState):
    # 调度入口。官方更推荐 tool-calling 写法——给调度者绑
    # transfer_to_researcher / transfer_to_coder 两个移交工具，模型调谁就是派谁；
    # 上面的三选一是最容易跑通的最小版，骨架跑通后再换。
    return {"next": decide_next(state["messages"])}

def route(state: TeamState):
    return state["next"] if state["next"] != "FINISH" else END

g = StateGraph(TeamState)
g.add_node("supervisor", supervisor)
g.add_node("researcher", researcher)            # 专家本身是子图，直接当父图节点挂进去
g.add_node("coder", coder)
g.add_edge(START, "supervisor")
g.add_conditional_edges("supervisor", route,
                        {"researcher": "researcher", "coder": "coder", END: END})
g.add_edge("researcher", "supervisor")          # 干完回调度席：收工还是再派，由它说了算
g.add_edge("coder", "supervisor")
app = g.compile()

result = app.invoke({"messages": [{"role": "user",
                                   "content": "先查清 LangGraph 是什么，再写段代码打印验证"}]})
print(result["messages"][-1].content)
# 预期效果：接上真实模型后运行——调度席先派 researcher 检索汇总，再派 coder 写代码验证，
# 最后 FINISH 收工；专家子图的 messages 自动汇入共享状态（Agent 间通信靠 shared state 与 handoff）。
```

这副骨架是三种拓扑的交集：专家是子图（第五节），调度走条件边（supervisor 的 Centralized），想把「回调度席」的边换成移交工具，它就成了 swarm。改造都是两行的事——先跑通骨架，再谈拓扑选型。

**怎么验证**：把两个专家的工具列表对调再跑一遍，观察调度席开始派错活——你会立刻理解为什么「工具隔离」是拆分的核心收益。

## 七、不为分而分的三个信号

**拆分是手术，不是装饰。** 三个信号出现任何一个，先把拆分方案搁下：

**信号一：说不出隔离了什么。** 问每个 Agent 的提示词、工具集、上下文预算各有什么不同，答不上来就是复制不是拆分。官方把 multi-agent 的核心定为 context engineering，反着读就是：没有上下文差异的拆分毫无意义。

**信号二：失败原因在质量，药方却开成了数量。** 复盘发现是工具描述含糊、提示词没写清，却选择再加一个 Agent——数量治不了质量的病，只会把同一个问题复制到更多地方。

**信号三：画不出交接协议。** 谁在什么时候把什么交给谁、交接时历史带多少——官方把 full_history / last_message 做成了 supervisor 的参数、把 `Command(update={...})` 做成了 handoff 的形状，说明交接是这门手艺最难的部分；交接图都画不出来就拆，拆完调试面直接翻倍。

最后补一句分工：这套「哪些拆、哪些绝不拆」的判断落到真实工程的动态工作流与批量并行里怎么用，作者在新书里拿真实项目走过一遍，本篇只管框架本身。回到开头那句话——默认单 Agent 多工具，拆分的正当理由是上下文隔离。而拆完之后你要的三件事：断点续跑（Durable execution）、人审卡点（Human-in-the-loop）、全程可观测（Debugging with LangSmith），正好是 LangGraph 官方能力清单的后半段，分别去 09、10 两篇接上。

## 官方源

- LangChain · Multi-agent 文档：https://docs.langchain.com/oss/python/langchain/multi-agent （两大模式定义、context engineering 主张、性能对比、CustomState / Command 形状）
- langgraph-supervisor 参考手册：https://reference.langchain.com/python/langgraph-supervisor/ （库定位、create_supervisor 与参数、多级层级、官方「更推荐手写」注记）
- langgraph-swarm 参考手册：https://reference.langchain.com/python/langgraph-swarm/ （swarm 定义、create_swarm 与 checkpointer 警告、handoff 的 Command 形状）
- LangGraph GitHub：https://github.com/langchain-ai/langgraph （「Low-level orchestration framework」定位、Why use 清单、Deep Agents 与生态）
- LangGraph · Agentic RAG 教程：https://docs.langchain.com/oss/python/langgraph/agentic-rag （StateGraph / MessagesState / ToolNode / add_conditional_edges 组装形状）
- 旧文档域名 langchain-ai.github.io/langgraph 已整体重定向至 docs.langchain.com；API 参考在 reference.langchain.com/python/langgraph；LangChain 主站 https://python.langchain.com ，GitHub https://github.com/langchain-ai/langchain

## 关联篇目

- [07 用 LangGraph 造 Agent](./07-用LangGraph造Agent.md)：单 Agent 造扎实了，才轮到谈编队。
- [09 持久化与人机协同](./09-持久化与人机协同.md)：让图停下来等人——swarm 记住「谁在岗」靠的正是 checkpointer。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
