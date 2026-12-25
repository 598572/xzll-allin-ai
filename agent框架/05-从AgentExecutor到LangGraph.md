# 05 从 AgentExecutor 到 LangGraph

> 对照本篇各官方来源核实于 2026-08-28；2026-11-24 复核：按 LangChain 新站现行文档重写「官方口径」一节（`create_react_agent` 自 LangGraph v1 起弃用，现行主入口是 `create_agent`），并更新心智迁移表与对比 demo；v0.3 代际引文、PyPI 版本记录与 recursion_limit 的具体默认值沿用上一轮核实结果，本轮未重核。框架迭代较快，遇不一致以官方为准。

## 这一篇解决什么问题

前四篇讲组件与链（模型、工具、LCEL、RAG——LCEL 即 LangChain Expression Language，用 `|` 把组件串成链的那套语法），从下一篇起上图编排，中间这座桥就是本篇：AgentExecutor 曾是 LangChain 里跑 Agent 的默认方式，如今官方的主入口是 `create_agent`——而它自己就建在 LangGraph 上。

讲它的资料几乎全在旧代文档里，但这个概念值得专门过一遍——不是为了让你写它，而是它是理解「为什么要图编排」的最短路径：旧方案把整个 ReAct 循环封进黑盒，黑盒上那几条预留窄门，正好反衬图上的四张正门。

本轮复核把中间一站补上了：`create_react_agent`。不少存量教程教你的「用 LangGraph 做 Agent」其实是它，而它在 LangGraph v1 已经进了弃用表。所以这条路现在是三站：AgentExecutor → `create_react_agent`（已弃用）→ `create_agent` 或 Graph API。

本篇按这条线走：先看黑盒怎么用、好在哪（第一节）；再逐条拆局限，每条在图上找到正门（第二节）；然后把三个站的官方口径分开钉死（第三节）；接着给一张心智迁移表（第四节）；最后用同一个任务把几版写法摆在一起验收（第五节）。读完的自测标准：能说出黑盒循环替你转了哪几步、`create_react_agent` 该换成什么、四条定制需求各自在图上的落点叫什么。

## 一、三行快跑：黑盒循环的全部优点

**为什么**。v0.3 文档给 Agent 的定义（上一轮核实）：“Agents are systems that take a high-level task and use an LLM as a reasoning engine to decide what actions to take and execute those actions.”——高层任务进，模型当推理引擎决定下一步干什么。现行 LangGraph 文档的说法是：Agent 是动态的，自己决定流程与工具用法；通常实现为一个 LLM 用工具执行动作，跑在持续的反馈循环里，适合问题与解法都不可预测的场景。两种说法一回事。把它跑起来需要三样东西：模型、工具，外加一个负责转循环的运行时。AgentExecutor 就是官方当年配好的那个运行时（v0.3 原话：a runtime for agents）。

**怎么做**。老教程里的「三行快跑」，形状大致如下（伪代码——现行文档已无此入口，签名以 v0.3 官方文档为准）：

```python
llm, tools = ..., [...]                                  # 模型与工具的准备，见 02、03 篇
agent = <用 llm 和 tools 组装一个 ReAct agent>            # 构造入口以 v0.3 文档为准
executor = AgentExecutor(agent=agent, tools=tools, ...)  # 官方为 Agent 配的运行时
executor.invoke({"input": "上海今天适合穿什么？"})         # 一口气跑完整个循环
```

黑盒里转的是一套标准 ReAct 循环：模型出调用意图 → 框架执行工具 → 结果回填 → 再问模型 → 直到不再要工具才交卷。五步里你只提供了两样事实（模型、工具清单），其余全在框里——这既是它上手快的原因，也是问题的根：循环的每一环你都碰不到。

**怎么验证**。跑通即优点，坏在验证：除了最后那句回答，过程对你基本不可读。想知道中间发生了什么，只能在框架预留的出口里翻事后记录，拿到的是日志而非活状态——这条不满意，正好引出下一节的四条局限。

## 二、四条局限，在图里都是一等公民

**为什么**。定制需求的本质多半是改控制流：在流程中间加一步、让某一步换个走法、把过程存下来、让多个角色配合。黑盒的控制流不归你管，这四类需求在 AgentExecutor 里只能在框架预留的窄门里挤。LangGraph 现行概览的定语是：你把工作流定义成「共享 state、节点与边」组成的图，确定性的步骤与模型驱动的步骤可以混在同一张图里。四条窄门于是在图上各有一张正门：

| 定制需求 | AgentExecutor 里 | LangGraph 里（一等公民） |
|---|---|---|
| 循环中间插一步（自检 / 过滤 / 人审） | 没有正门，挤预留窄门 | 就是一个节点：`add_node` 挂进去，模型与工具之间随你插 |
| 改控制流（失败走另一条路） | 循环路径写死在运行时里 | 一条条件边：`add_conditional_edges(来源节点, 路由函数, 去向表)`，路由函数读当前 state，返回下一个节点名 |
| 持久化与断点恢复 | 运行时不管存档，得自己造 | 官方能力清单：Persistence（存检查点，失败或暂停后恢复）、Human-in-the-loop（暂停执行，查看或改 state，再继续）——机制见 09 篇 |
| 多角色协调 | 单循环视角，装不下编队 | Parallel（扇出到多个节点再汇合，通常配 reducer）、`Send`（每个条目起一份 worker，条目数运行时才知道）——08 篇主场 |

图的三个组件，按现行官方教程的说法一句话钉死：

- **State**：共享数据，节点读它、更新它。
- **节点**：函数。接收当前 state，执行一步（比如调模型或调工具），返回 state 更新。
- **边**：决定下一个跑哪个节点；条件边按当前 state 分支。

合起来一句：节点干活，边定下一步。于是「插一步」等于加一个函数，「改路径」等于换一条边，控制流从框架内部搬到了你手边。

节点上还能挂运行期选项。官方构建清单列了四样：重试与超时、错误处理与全图默认值、缓存、不属于 state 的运行期上下文。手艺糙的工具调用挂个重试，在图上也就是一个参数：

```python
from langgraph.types import RetryPolicy

builder.add_node("node_name", node_function, retry_policy=RetryPolicy())
```

[agent开发/02 死循环三板斧](../agent开发/02-ReAct循环与工具编排.md)那类自定义护栏（指纹熔断、预算闸）同理：黑盒时代得从窄门挤，图上它们就是普通节点与条件边——07 篇已逐一安放，这里不重复。

**怎么验证**。拿你手头被 AgentExecutor 卡住的那个定制需求对照上表，去 06、07 篇找右列正门的代码形状——需求能在右列找到落点，就是该上图的信号。

![从 AgentExecutor 到 LangGraph：左侧黑盒循环封装，右侧节点与条件边可见，中间箭头标注四条迁移动机](../assets/executor-to-graph.png)

图解：左边循环封装在框里，想插节点、改控制流只能挤预留窄门；右边节点是你写的函数、条件边由你声明，循环分支一目了然——持久化、断点续跑、多角色协调在图里都是一等公民。

## 三、官方口径：按现行文档重写

**为什么**。上一节的落点都在图上，可真去查资料，十有八九撞进旧代文档。更要命的是，新旧之间还夹着一代：`create_react_agent`。先认清自己读的是哪一站，再读。

**怎么做**。先看站牌：

| 站 | 入口 | 导入路径 | 现状 |
|---|---|---|---|
| 第一站 | AgentExecutor | v0.3 代际文档 | legacy，官方逐步淘汰（v0.3 口径，见下） |
| 第二站 | `create_react_agent` | `from langgraph.prebuilt import create_react_agent` | LangGraph v1 起弃用 |
| 现行主入口 | `create_agent` | `from langchain.agents import create_agent` | 建在 LangGraph 上，带 middleware |
| 更深定制 | Graph API | `from langgraph.graph import StateGraph` | v1 定性为稳定的核心 API |

### AgentExecutor：现行文档里已没有它的位置

v0.3 代际的 Agents 概念页（上一轮核实，本轮资料未含该页）把它标为 legacy，原话是 “LangChain previously introduced the AgentExecutor as a runtime for agents ... we're gradually phasing out AgentExecutor in favor of more flexible solutions in LangGraph.” 同页的推荐是 “We recommend that you use LangGraph for building agents.”

本轮逐页核对了六页现行文档：LangGraph 概览、Graph API 构建清单、Workflows and agents、LangGraph v1 迁移指南、LangGraph v1 发布说明、LangChain 概览。六页无一提到 AgentExecutor；v1 迁移指南那张弃用表十行，全部是 `langgraph.prebuilt` 的东西。换句话说，官方现行文档没有为它留迁移专页。上一轮还观察到旧迁移指南页 301 跳到新站总览，这一条本轮没重核，但结论不受影响：新站现在有正式的迁移页，只是表里没有它。

读法结论不变：认识 AgentExecutor 是为了读懂存量教程与存量代码。存量代码要么留在 v0.3，要么直接迁到 `create_agent` 或 Graph API。

### create_react_agent：v1 起弃用，替代品是 create_agent

LangGraph v1 迁移指南写得很直接：`create_react_agent` 这个 prebuilt 已弃用，改用 LangChain 的 `create_agent`——它跑在 LangGraph 上，并加了一套灵活的 middleware 体系。理由也给了：接口更简单，定制空间更大。

```python
# v1（现行）
from langchain.agents import create_agent

agent = create_agent(
    model,
    tools,
    system_prompt="You are a helpful assistant.",
)
```

```python
# v0（旧）
from langgraph.prebuilt import create_react_agent

agent = create_react_agent(
    model,
    tools,
    prompt="You are a helpful assistant.",
)
```

两处改动：导入路径从 `langgraph.prebuilt` 换到 `langchain.agents`；关键字参数 `prompt` 改名 `system_prompt`。

同一次迁移里跟着弃用的还有九项，一张表钉死：

| 弃用项 | 替代 |
|---|---|
| `create_react_agent` | `langchain.agents.create_agent` |
| `AgentState` | `langchain.agents.AgentState` |
| `AgentStatePydantic` | `langchain.agents.AgentState`（不再提供 pydantic state） |
| `AgentStateWithStructuredResponse` | `langchain.agents.AgentState` |
| `AgentStateWithStructuredResponsePydantic` | `langchain.agents.AgentState`（不再提供 pydantic state） |
| `HumanInterruptConfig` | `langchain.agents.middleware.human_in_the_loop.InterruptOnConfig` |
| `ActionRequest` | `langchain.agents.middleware.human_in_the_loop.InterruptOnConfig` |
| `HumanInterrupt` | `langchain.agents.middleware.human_in_the_loop.HITLRequest` |
| `ValidationNode` | 删掉；`create_agent` 会自动校验工具输入 |
| `MessageGraph` | 带 `messages` key 的 `StateGraph`，或直接用 `create_agent` |

升级本身很轻：

```bash
pip install -U langgraph langchain-core   # 或 uv add langgraph langchain-core
```

- 版本要求：`langgraph>=1.0.0`、`langchain-core>=0.3.0`。
- v1 的定性：面向 Agent 运行时的稳定性版本，核心图 API 与执行模型不变。
- 向后兼容：你自己写的 `StateGraph` 图、checkpointer、`interrupt()`、`Command`、`Send`、`MemorySaver` 原样可用。破坏性变更只有一条——不再支持 Python 3.9，全部 LangChain 包要求 3.10 及以上。

迁移动作一句话：全仓搜索 `from langgraph.prebuilt import`，逐个对照上表；迁不动的先做标记。

### create_agent：现行主入口，自己就建在图上

LangChain 概览页的第一句就是口径：“Agent = Model + Harness.”——Agent 等于模型加脚手架。`create_agent` 是官方给的脚手架，定位是 a minimal, highly configurable harness；脚手架指模型循环周围的一切：提示词、工具，以及塑造行为的 middleware。

三条要点：

- **建在图上**。官方原话：“LangChain's agents are built on top of LangGraph. This allows us to take advantage of LangGraph's durable execution, human-in-the-loop support, persistence, and more.”
- **靠 middleware 长本事**。从最小脚手架起步，按需增量加能力：护栏、重试、路由、自定义工具策略，用到什么拼什么。
- **不用先学图**。v1 发布说明给的使用姿势是一句话：用 LangChain 快速起步，要定制编排时再下到 LangGraph。

换句话说，接替 AgentExecutor 的新运行时，本身就建在图上。旧的黑盒没有消失，只是换了个位置：它现在是一层薄薄的、你可以随时拆开的封装。

### LangGraph 自身的口径：也分两代

旧代文档的原话是 building stateful, multi-actor applications with LLMs（上一轮核实，第二节表格里没有再用这句；存量教程里还会遇到）。现行概览的口径是：low-level orchestration framework and runtime for long-running, stateful agents——面向长时、有状态 Agent 的低层编排框架与运行时。两句配套的边界也要记：

- 它只管编排能力：durable execution、streaming、human-in-the-loop。它不规定提示词，也不规定 Agent 架构。
- 它不依赖 LangChain：文档示例常拿 LangChain 做模型与工具的集成，但 LangGraph does not require LangChain。
- 什么时候下到这一层：你需要显式控制 state 与控制流的时候。

引旧话没问题，别把它当现行定义。

### 三档分工（现行）

| 入口 | 官方定位（现行原话） | 适合 |
|---|---|---|
| Deep Agents（或托管的 Managed Deep Agents） | agent harness：planning, subagents, filesystem tools, and context management on top of LangGraph | 想先要一个更高层的 agent loop，常见模式直接上手 |
| LangChain `create_agent` | a minimal, highly configurable harness | 要一个自己说了算的脚手架，按需加 middleware |
| LangGraph | low-level orchestration framework | 确定性流程与 agentic 流程要混着编排 |
| LangSmith | the platform for tracing, evaluation, prompts, and deployment across frameworks | 追踪、评测、部署，横跨以上三者 |

版本时间线：上一轮的 PyPI 记录（2026-08-28 核实，本轮未重核）是 1.0.0 于 2025-10-18 发布、0.3 末版 0.3.30 于 2026-05-07、当时最新 1.3.16；文档站上 v0.3 / v0.2 / v0.1 版本选择器与新站并存。AgentExecutor 的正式表述，在 v0.3 代际里。

**怎么验证**。三步：打开 LangGraph v1 迁移指南，弃用表第一行就是 `create_react_agent`；打开 LangChain 概览，第一段是 Agent = Model + Harness；在上面那六页里搜 AgentExecutor，零命中。

## 四、心智迁移表：旧概念直通新图

**为什么**。口径钉死了，接下来解决搬家。学新不弃旧：AgentExecutor 时代的概念没有作废，只是搬了家。多数搬进了 `create_agent`，剩下的在图上。搬完家，你的存量理解照常工作：

| AgentExecutor 里 | `create_agent` 里（现行主入口） | LangGraph 图里（自己画） |
|---|---|---|
| 工具列表 `tools` | `tools=[...]` 传进去，循环由框架跑 | 工具节点 + 条件边组成的环（手写，或用预构建的 `ToolNode`） |
| 隐藏的循环 | 框架内置的模型-工具循环，middleware 可插手 | 一条回边 + recursion_limit |
| 中间步骤 | state 里的消息轨迹（`messages`） | 节点只返回 state 更新，reducer 负责合并 |
| 输入形状 | `{"messages": [{"role": "user", "content": ...}]}` | 你自己定的 State schema |
| 人审与中断 | middleware：`InterruptOnConfig`、`HITLRequest` | `interrupt()`；中断后恢复用 `Command` |
| 结构化响应状态 | `langchain.agents.AgentState` | 你自己的 State 字段 |
| 提示词 | `system_prompt=` | 自己拼 messages |

三件核心家当各补一句。

**第一件：工具还是那份工具，从清单变成图上一条看得见的回路。** 03 篇说过模型只出意图、执行权在你手里。图上这份执行权落成一个工具节点，谁前谁后全看边怎么连。第五节会把它拆给你看。

**第二件：循环从黑盒内部搬到图上一条回边，圈数有护栏。** 手造循环里的 max_steps，在图上对应 recursion limit——官方构建清单的原话：循环跑到终止条件为止，或者用 recursion limit 封顶。上一轮核实的两条细节沿用：它是 config 的顶层 key，别塞进 `configurable`（那是 config 里留给用户自定义参数的子字典，框架级开关塞进去会被无视）；自 1.0.6 版起默认 1000 步，超限抛 `GraphRecursionError`。

**第三件最值钱：中间步骤成了 state 的一部分。** 节点每步只返回更新，reducer 负责合并。官方构建清单的规则就一条：只要有一个 key 被多个节点写，就给它挂 reducer。没挂的默认覆盖：

```python
import operator
from typing import Annotated

from typing_extensions import TypedDict


class State(TypedDict):
    foo: int
    bar: Annotated[list[str], operator.add]
```

这段里 `foo` 覆盖，`bar` 用 `operator.add` 追加。并行扇出时多个 worker 同时写一个 key，靠的就是这个追加。reducer 的完整规则在 06 篇正式展开；超级步的定义（图执行一步的计量单位，这一拍里被激活的节点各执行一遍）沿用上一轮的讲法，本轮资料未重复。

跑一遍就能逐段核对节点吐了什么更新——接上持久化后，这就是可回放的历史，09 篇的正题。

**怎么验证**。拿本篇第五节的工具循环图逐行对表：三件家当都能在图上指认出来（工具节点、回边、更新并进 state），迁移就完成了。

## 五、同一任务几版对比

表搬完了，上一个真任务验收：查一个城市的天气，再给一句穿衣建议。

**AgentExecutor 版**（伪代码，理由同第一节）：

```python
llm, tools = ..., [get_weather]                          # 天气工具用 @tool 声明，见 03 篇
agent = <用 llm 和 tools 组装一个 ReAct agent>
executor = AgentExecutor(agent=agent, tools=tools, ...)
executor.invoke({"input": "上海今天适合穿什么？"})         # 查天气与总结都在黑盒里完成
```

**create_agent 版**（现行主入口；写法照官方概览页示例）：

```python
# create_agent 版
# pip install -qU langchain "langchain[openai]"
from langchain.agents import create_agent


def get_weather(city: str) -> str:
    """Get weather for a given city."""
    return f"It's always sunny in {city}!"


agent = create_agent(
    model="openai:gpt-6.1-sol",  # 模型名照官方示例；换厂商、换模型见 02 篇
    tools=[get_weather],
    system_prompt="你是天气助手，查到天气后给一句穿衣建议。",
)

result = agent.invoke(
    {"messages": [{"role": "user", "content": "上海今天适合穿什么？"}]}
)
print(result["messages"][-1].content_blocks)
```

三行有效代码：模型、工具、提示词。工具就是普通函数，docstring 即工具描述，`@tool` 都不用手写——要自定义返回格式时再上 `@tool`，写法见 04 篇。

**Graph API 版 A：固定序列。** 流程确定（先查天气、再总结），不需要模型决定走哪条路，就画一条直线：

```python
# graph_sequence.py —— 「查天气再总结」的图版：两个节点三条边
# 依赖：pip install -U langgraph langchain langchain-openai
from typing import TypedDict

from langchain.chat_models import init_chat_model
from langgraph.graph import END, START, StateGraph

model = init_chat_model("openai:gpt-5.4-mini", temperature=0)  # 厂商前缀写法；换模型见 02 篇


class State(TypedDict):
    city: str     # 不挂 reducer，默认覆盖
    weather: str  # 覆盖：最新工具结果
    summary: str  # 覆盖：最终建议


def get_weather(state: State):
    return {"weather": f"{state['city']}：晴 26°C"}  # 演示桩；接真 API 不影响结构


def summarize(state: State):
    reply = model.invoke(f"天气是「{state['weather']}」，给一句穿衣建议")
    return {"summary": reply.content}


workflow = StateGraph(State)
workflow.add_node("get_weather", get_weather)
workflow.add_node("summarize", summarize)
workflow.add_edge(START, "get_weather")      # 入口
workflow.add_edge("get_weather", "summarize")  # 固定边：查完必总结
workflow.add_edge("summarize", END)
graph = workflow.compile()                   # 必须 compile 才能调用

result = graph.invoke({"city": "上海"})
print(result["summary"])

for update in graph.stream({"city": "上海"}):
    print(update)
```

预期效果：`invoke` 打印模型根据工具结果给出的一句穿衣建议；`stream` 逐步吐出 state 更新，工具结果与最终建议分属两拍，肉眼可见。逐节点的输出形状以 06 篇与官方 streaming 页为准。

**Graph API 版 B：把黑盒拆开。** 要让模型自己决定调不调工具，就得把循环画出来。下面这段的 API 形状照官方 Workflows and agents 页：

```python
# graph_loop.py —— 模型节点 + 工具节点 + 一条回边
# 依赖：pip install -U langgraph langchain langchain-openai
from typing import Literal

from langchain.chat_models import init_chat_model
from langchain.messages import HumanMessage, SystemMessage, ToolMessage
from langchain.tools import tool
from langgraph.graph import END, START, MessagesState, StateGraph


@tool
def get_weather(city: str) -> str:
    """Get weather for a given city."""
    return f"It's always sunny in {city}!"


tools = [get_weather]
tools_by_name = {tool.name: tool for tool in tools}
llm_with_tools = init_chat_model("openai:gpt-5.4-mini", temperature=0).bind_tools(tools)


def llm_call(state: MessagesState):
    """LLM decides whether to call a tool or not"""
    return {
        "messages": [
            llm_with_tools.invoke(
                [SystemMessage(content="你是天气助手，查到天气后给一句穿衣建议。")]
                + state["messages"]
            )
        ]
    }


def tool_node(state: MessagesState):
    """Performs the tool call"""
    result = []
    for tool_call in state["messages"][-1].tool_calls:
        tool = tools_by_name[tool_call["name"]]
        observation = tool.invoke(tool_call["args"])
        result.append(ToolMessage(content=observation, tool_call_id=tool_call["id"]))
    return {"messages": result}


def should_continue(state: MessagesState) -> Literal["tool_node", END]:
    """Decide if we should continue the loop or stop based upon whether the LLM made a tool call"""
    last_message = state["messages"][-1]
    if last_message.tool_calls:
        return "tool_node"
    return END


agent_builder = StateGraph(MessagesState)
agent_builder.add_node("llm_call", llm_call)
agent_builder.add_node("tool_node", tool_node)
agent_builder.add_edge(START, "llm_call")
agent_builder.add_conditional_edges("llm_call", should_continue, ["tool_node", END])
agent_builder.add_edge("tool_node", "llm_call")  # 回边：工具结果送回模型

agent = agent_builder.compile()
messages = agent.invoke({"messages": [HumanMessage(content="上海今天适合穿什么？")]})
for m in messages["messages"]:
    m.pretty_print()
```

这份代码就是第一节那份自测卷的答案——黑盒里的五步，各自落在哪一行：

| 黑盒里的步骤 | 图上对应的代码 |
|---|---|
| 模型出调用意图 | `llm_call`：`bind_tools` 之后 `invoke` |
| 框架执行工具 | `tool_node`：按名字查表，`tool.invoke(tool_call["args"])` |
| 结果回填 | 包成 `ToolMessage`，带 `tool_call_id` 并进 `messages` |
| 再问模型 | `add_edge("tool_node", "llm_call")` 这条回边 |
| 不再要工具才交卷 | `should_continue` 看最后一条消息有没有 `tool_calls`，没有就回 `END` |

两个省力的点：

- `MessagesState` 自带 `messages` 这个 key，节点只管往里追加消息，不用自己写 State。
- `tool_node` 那七行，官方有预构建的 `ToolNode` 替你写好了，自动处理并行工具执行、错误处理与 state 注入。用法一行：

```python
from langgraph.prebuilt import ToolNode

builder.add_node("tools", ToolNode(tools))
```

用了 `ToolNode`，条件边的去向表里把 `tool_node` 换成 `tools` 即可。

几版摆一张表：

| 对照点 | AgentExecutor 版 | `create_agent` 版 | Graph API 版 |
|---|---|---|---|
| 代码量 | 最少 | 三行：模型、工具、提示词 | 最多：State、节点、边都要写 |
| 查天气这一步在哪 | 黑盒循环里的一次工具调用 | 传进 `tools` 的一个函数 | 名叫 `get_weather` 的节点，或工具节点 |
| 谁决定流程走向 | 运行时内置的 ReAct 循环 | 框架内置循环，middleware 可插手 | 边画在明面上：固定流程用普通边，拐弯用条件边 |
| 中间插一步（如先过滤再总结） | 没有正门 | 先试 middleware，不够再下图 | `add_node` 插进两条边之间即可 |
| 过程怎么观测 | 事后翻记录 | state 里的 `messages` 轨迹 | 节点返回 state 更新，可流式看 |
| 定位 | legacy | 现行主入口 | 需要显式控制 state 与控制流时 |

说破不公平之处：就这个任务而言，黑盒版代码最少——所以它才流行过。但今天「代码最少」这顶帽子已经不归它：`create_agent` 同样三行，还多了 middleware、校验、持久化这些正门。分水岭在第二个月：定制需求一来，`create_agent` 版是加一个 middleware，图版是加几行（加节点、加边），黑盒版是换方案。取舍一句话：**三行能写完且不打算再改的需求，用 `create_agent`；要改控制流的需求上图。**

Graph API 的全部家当不止这些：`Send`（每个条目起一份 worker）、`Command`（一步里既更新 state 又决定下一站，或在中断后恢复、在工具里更新 state）、私有 state 与输入输出 schema，都在 06 篇展开。框架之外的动态编排与批量并行工程怎么在存量项目里落地，是另一本书的主线，本系列只负责 LangChain 与 LangGraph 本身。

## 六、踩坑：症状 → 原因 → 解法

| 症状 | 原因 | 解法 |
|---|---|---|
| 升到 LangGraph v1，`create_react_agent` 报弃用 | v1 起弃用，替代品是 `langchain.agents.create_agent` | 改导入路径 |
| `create_agent(..., prompt=...)` 参数不认 | 关键字参数改了名 | 用 `system_prompt=` |
| `AgentStatePydantic`、`AgentStateWithStructuredResponse` 找不到了 | 四个旧 state 类型全部弃用 | 换 `langchain.agents.AgentState`；不再提供 pydantic state |
| 图里还挂着 `ValidationNode` | `create_agent` 会自动校验工具输入 | 删掉 |
| 人审代码里的 `HumanInterruptConfig`、`ActionRequest`、`HumanInterrupt` 失效 | 三个类型都迁走了 | 换 `langchain.agents.middleware.human_in_the_loop` 下的 `InterruptOnConfig` 与 `HITLRequest` |
| 工具里读不到自定义的 state 字段 | 工具只能看到传给工具节点的 state；从别的节点手动调用时只传了 `{"messages": ...}` | 把 `ToolNode` 直接挂成图节点（拿到完整 state），或手动调用时传完整 state，如 `tool_node.invoke(state)` |
| 并行节点同时写一个 key，结果互相覆盖 | 那个 key 没挂 reducer，默认覆盖 | 给它挂 reducer，如 `Annotated[list, operator.add]` |
| Python 3.9 的环境装不上 v1 | 全部 LangChain 包要求 3.10 及以上 | 升 Python |
| 还在用 `MessageGraph` | 已弃用 | 换成带 `messages` key 的 `StateGraph`，或直接用 `create_agent` |
| 以为用 LangGraph 必须先装 LangChain | 两者是独立产品 | LangGraph does not require LangChain；模型与工具的集成可自备 |

## 七、决策指引：入口怎么选

| 你的情况 | 选 | 依据 |
|---|---|---|
| 想先要一个更高层的 agent loop：规划、子 Agent、文件系统工具、上下文管理 | Deep Agents（或托管的 Managed Deep Agents） | 官方定位是建在 LangGraph 上的 agent harness |
| 要一个可裁剪的脚手架：按需加护栏、重试、路由、工具策略 | LangChain `create_agent` | minimal, highly configurable harness，靠 middleware 增量加能力 |
| 要显式控制 state 与控制流；确定性步骤与模型驱动步骤混排 | LangGraph | Use LangGraph when you need explicit control over state and control flow |
| 流程单向、不需要拐弯 | 链（03 篇） | 单向用链，拐弯上图 |
| 存量 `create_react_agent` 代码 | 迁到 `create_agent` | v1 弃用表第一行 |
| 存量 `StateGraph` 图、checkpointer、`interrupt()`、`Command`、`Send` | 不动 | v1 向后兼容，原样可用 |
| 存量 AgentExecutor 代码 | 别为了迁而迁；先补测试再迁 | 官方无专页；迁到 `create_agent`，定制需求落图 |

## 关联篇目

- [06 LangGraph 核心概念](./06-LangGraph核心概念.md)：图编排的地基，本篇四张正门的概念底座。
- [07 用 LangGraph 造 Agent](./07-用LangGraph造Agent.md)：两点一环的工具循环与三板斧落位。
- [12 Agent 与中间件](./12-Agent与中间件.md)：`create_agent` 的 middleware 体系。
- [09 持久化与人机协同](./09-持久化与人机协同.md)：局限表第三条正门的深水区。
- [13 Deep Agents](./13-Deep-Agents.md)：更高一层的 agent harness。
- [03 工具调用与 LCEL 链](./03-工具调用与LCEL链.md)：「单向用链，拐弯上图」口诀的出处。

## 参考来源

- LangChain 概览（Agent = Model + Harness、三档分工、`create_agent` 示例出处）：https://docs.langchain.com/oss/python/langchain/overview （2026-11-24 核实）
- LangGraph 概览（low-level orchestration framework and runtime for long-running, stateful agents 出处）：https://docs.langchain.com/oss/python/langgraph/overview （2026-11-24 核实）
- Build checklist for the Graph API（State、reducer、控制流、`Send`、`Command`、`RetryPolicy` 出处）：https://docs.langchain.com/oss/python/langgraph/use-graph-api （2026-11-24 核实）
- Workflows and agents（手搓工具循环、`ToolNode`、`ToolRuntime` 出处）：https://docs.langchain.com/oss/python/langgraph/workflows-agents （2026-11-24 核实）
- LangGraph v1 迁移指南（弃用表出处）：https://docs.langchain.com/oss/python/migrate/langgraph-v1 （2026-11-24 核实）
- What's new in LangGraph v1：https://docs.langchain.com/oss/python/releases/langgraph-v1 （2026-11-24 核实）
- LangChain v1 迁移指南（迁到 `create_agent`；本轮只见链接，未读正文）：https://docs.langchain.com/oss/python/migrate/langchain-v1
- Graph API 低层概念（recursion_limit；上一轮 2026-08-28 核实，本轮未重核）：https://docs.langchain.com/oss/python/langgraph/graph-api
- Agents 概念页（v0.3 代际；Agent 定义与 AgentExecutor legacy 表述出处；上一轮核实）：https://python.langchain.com/docs/concepts/agents/
- PyPI · langchain（版本时间线；上一轮核实日最新 1.3.16，本轮未重核）：https://pypi.org/project/langchain/
- LangChain GitHub：https://github.com/langchain-ai/langchain
- LangGraph GitHub：https://github.com/langchain-ai/langgraph

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
