# 07 用 LangGraph 造 Agent

> 对照本篇各官方来源核实于 2026-08-28；2026-11-24 复核：快车道入口、手搓图 API、定制点清单与护栏落位逐项对照 docs.langchain.com 的 Agents、Middleware overview、Prebuilt middleware、Custom middleware、Runtime、Graph API overview、Build checklist for the Graph API 各页重核，纠正 6 处漂移；框架迭代较快，遇不一致以官方为准。

[agent开发/01 最小可用 Agent](../agent开发/01-最小可用Agent.md) 用四十行跑通了一个真理：Agent = 模型 + 循环 + 工具。官方现行文档的定义跟它一字不差：“An agent is a model calling tools in a loop until a given task is complete”。这篇做一次翻译——把那个手造循环搬上 LangGraph，两条路都走一遍：快车道的一行省事是怎么省的，等价手搓图的每根骨头长在哪。翻译完，框架在你眼里就没有魔法了：它只是把你写过的 if 和 for，摆到了一张看得见的图上。

## 这一篇解决什么问题

把 [agent开发/01](../agent开发/01-最小可用Agent.md) 那个 40 行手造循环翻译成 LangGraph——既看快车道的一行省事，也看等价手搓图的每根骨头。翻译完，你对框架的「魔法」就免疫了：以后看到任何「一行出 Agent」的说法，你能拆开说出它替你画了哪两个节点、哪条边；看到任何「框架限制了我」的抱怨，你能指出该在哪个节点下刀——或者判断出，这一刀其实该落在中间件上。

本文路线：先走快车道（现行入口 `create_agent`，附旧入口 `create_react_agent` 的对照），再手搓等价图逐件对照 40 行循环，然后用定制点清单解决「选谁」，最后把 agent开发/02 的死循环三板斧安放到图上。每个小节都按「为什么 → 怎么做 → 怎么验证」走。类名、参数、签名全部对照官方文档与源码核实；官方没给完整形状的地方，宁写清晰占位也不编造。

读过旧版的先对表，本轮复核动过的口径都在这儿：

| 项 | 旧版口径 | 2026-11-24 复核后 |
|---|---|---|
| 快车道入口 | 拿 `create_react_agent` 开刀，`create_agent` 只在弃用警告里带了一句 | 主角换成 `from langchain.agents import create_agent`；`create_react_agent` 降为「存量代码认识一下」 |
| 模型与工具 | `model` 变量占位，裸函数直接进工具清单 | `model=` 直接收 `"provider:model"` 字符串；官方示例统一用 `@tool` 装饰 |
| 模型前后插刀 | `pre_model_hook` / `post_model_hook` 两个参数 | 中间件六个钩子：`before_agent` / `before_model` / `after_model` / `after_agent` / `wrap_model_call` / `wrap_tool_call` |
| 「加节点只能手搓」 | prebuilt 改得了形状改不了拓扑 | 结论升级：agent（连同中间件）可以整个当节点或子图塞进更大的 `StateGraph`，钩子照常跑 |
| 事件流 | 只说「版本号写法以官方文档为准」 | 现行写法 `graph.stream_events(..., version="v3")`，中断载荷走 `stream.interrupts` |
| 护栏落点 | 后两道闸「只能从 hook 的窄门挤」 | 中间件是正门：`before_model` 钩子 `jump_to="end"` 可提前收环，官方 built-in 还有按调用次数封顶的中间件 |

## 一、快车道：`create_agent`，五行一个带工具的 Agent

**为什么**。标准 ReAct 场景——给模型挂几个工具，让它自己决定调不调、调几个——是八成入门需求的原型。这个场景里没有一处值得手写：拓扑固定（模型与工具来回拉扯）、状态就是消息列表、出口只有一个（模型不再要工具）。官方把循环周围的全部东西叫 **harness**——提示词、工具，以及塑造模型行为的中间件；harness 的职责一句话：在合适的时机把合适的上下文交给模型。`create_agent` 就是官方那个「高度可配置的 harness」，最简形态只有模型和工具两个参数。

**怎么做**。入口在 `langchain.agents` 包：

```python
# create_agent_demo.py —— 快车道：模型 + 工具，五行出 Agent
from langchain.agents import create_agent
from langchain.tools import tool


@tool
def get_weather(city: str) -> str:
    """查询指定城市的实时天气"""
    return f"{city}：晴 26°C"                       # 演示桩函数


agent = create_agent(model="openai:gpt-6.1-sol", tools=[get_weather])
result = agent.invoke({"messages": [{"role": "user", "content": "上海今天天气怎么样？"}]})
print(result["messages"][-1].content)
```

模型名照抄官方 Agents 页的示例，换成你有权限的任意一个。`model=` 既收 `"provider:model"` 字符串，也收已初始化的模型实例；`tools=` 收任何 Python 可调用对象、LangChain 工具或工具字典——官方示例一律用 `@tool` 装饰，本篇照做，原因见第三节的坑。本轮官方页能确认的参数就这几个：

| 参数 | 取值 | 作用 |
|---|---|---|
| `model` | `"provider:model"` 字符串，或已初始化的模型实例 | 选模型 |
| `tools` | 可调用对象、LangChain 工具、工具字典组成的列表 | 给模型工具 |
| `system_prompt` | 提示词 | 系统提示 |
| `middleware` | 中间件列表 | 扩展 harness，见第三节 |
| `context_schema` | schema 类（如 dataclass） | 定义运行时 `context` 的形状，见第三节 |

其余参数（记忆、结构化输出等）本轮官方缓存没覆盖到，以官方 Agents 页和 API 参考为准。

**它和 `create_react_agent` 是什么关系**。旧读者最关心的一个问题：快车道还叫不叫 `create_react_agent`？现行官方 Agents 页的入口只有一个——`from langchain.agents import create_agent`。`create_react_agent` 住在 `langgraph.prebuilt` 包（源码 `langgraph/prebuilt/chat_agent_executor.py`，随 PyPI 包 `langgraph-prebuilt` 发布），2026-08-28 对照源码核实时它的 docstring 已带官方弃用警告，官方主推 `langchain.agents.create_agent`；本轮复核的 Agents、Middleware 各页里已不见它的身影。官方迁移指引在 docs.langchain.com/oss/python/migrate/langgraph-v1（上一版核实，本轮未重核）。

那这篇为什么还要它？三个理由：

- 存量教程和在跑的代码里它出镜率极高，你必须认识它；
- 它的参数面是一张现成的「定制需求」清单，对着它能把旧代码逐项搬到新落点；
- 迁移约等于换入口，学到的概念一个不浪费。

旧参数在现行 API 里的落点，本轮资料能确认的如下：

| 旧入口的参数（2026-08-28 对照源码） | 现行落点 | 出处 |
|---|---|---|
| `model`、`tools` | 同名参数 `model=` / `tools=` | Agents 页 |
| `prompt` | `system_prompt=` | Agents 页 |
| `pre_model_hook` / `post_model_hook` | 中间件的 `before_model` / `after_model` 钩子 | Custom middleware 页 |
| `state_schema` | `class TrackingState(AgentState)` 这类 `TypedDict` 子类 | `create_agent` 的 state schema 必须是 `TypedDict` |
| `context_schema` | `context_schema=`，调用时再传 `context=` | Runtime 页 |
| `interrupt_before` / `interrupt_after` | `HumanInTheLoopMiddleware(interrupt_on={...})` | Middleware overview 页 |
| `checkpointer`、`store`、`response_format` | 本轮资料未覆盖 `create_agent` 的对应参数，以官方 Agents、Persistence 页为准 | — |

顺带把旧入口的一个参数名陷阱留在案：接记忆的参数叫 `checkpointer`，不叫 `checkpoint`，手敲成后者 Python 会当未知关键字拒收（2026-08-28 对照源码）。

**prebuilt 不是另一种运行时**。官方 Middleware overview 页说得很直白：中间件不是独立的运行时，钩子跑在 `create_agent` 返回的那张编译好的 LangGraph 里面。所以快车道产出的就是一张编译好的图——它跟手搓出的图是不是同一种东西，下一节手搓完见分晓，到时两条路的调用形状为什么一模一样，就不用背了。

这也算本仓口号「无废话，源自官网」的现场演示——照抄旧教程之前，先对一眼官网。

**怎么验证**。跑通后把 tools 换成一个必被调用的工具，打印 `len(result["messages"])`：比单轮对话多出「工具调用 + 工具结果」两手，就证明循环真的在框架里转过了；再把工具清单清空跑一遍，消息数应回到最少。两次对照，出环条件（有没有 tool_calls）你自己就摸到了。

## 二、等价手搓图：两个节点一条条件边

**为什么**。快车道省的是样板，藏的是结构。手搓一遍等价图，才知道它替你干了什么、将来想改时从哪里下刀。好消息是这张图小得不像话：两个节点、一条条件边、一条回边——正好是 40 行循环的逐件直译。

**怎么做**。骨架形状照官方 Graph API，模型节点的写法照官方 Configure nodes 页：

```python
# react_graph.py —— 手搓两节点图：40 行手造循环的图版直译
from langchain.chat_models import init_chat_model
from langchain.tools import tool
from langgraph.graph import END, MessagesState, START, StateGraph
from langgraph.prebuilt import ToolNode       # 官方现成的工具执行节点


@tool
def get_weather(city: str) -> str:
    """查询指定城市的实时天气"""
    return f"{city}：晴 26°C"                   # 演示桩函数


model = init_chat_model("claude-haiku-4-5-20251001")   # 模型名照官方示例，换成你有权限的
tools = [get_weather]


def llm_call(state: MessagesState):
    # agent 节点：调一次模型；返回增量而非全量，合并进 state 是框架的事（reducer 见 06 篇）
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

messages = [{"role": "user", "content": "上海今天天气怎么样？"}]

agent = builder.compile()
result = agent.invoke({"messages": messages})
# 预期效果：与快车道版行为一致——有 tool_calls 进工具节点再回模型，没有就交卷出环。
```

两处细节顺带对齐：`add_conditional_edges` 的第三参这里给的是候选节点清单，[06 篇](./06-LangGraph核心概念.md) 里见过的映射字典是它的另一种形态，二选一即可；`tool_node` 不用自己写执行逻辑，`ToolNode` 是官方 prebuilt 出品——「模型与工具来回拉扯」这半边样板，官方也替你写了。它的官方参考位置是 `langgraph.prebuilt.tool_node.ToolNode`，本轮复核的 Use Send and Command 页仍在推荐它（工具返回 `Command` 时由它透传进图状态）；`from langgraph.prebuilt import ToolNode` 这行导入沿用 2026-08-28 Quickstart 的核实口径。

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

看懂这张表，快车道就不神秘了：`create_agent` 就是把这张「两点一环」的小图，连同工具执行、消息记账，一次性替你画好。

![prebuilt 与手搓对照：左侧 create_react_agent 收模型与工具吐编译好的图，右侧 llm_call 加 tool_node 成环、条件边出 END，中间标注行为一致、自由度不同](../assets/prebuilt-vs-graph.png)

图解：两条路产出的是同一种东西——编译好的图对象，invoke 形状一模一样，所以说行为一致；差别在自由度。左侧只能改参数面和中间件，签名就是它的能力边界；右侧节点、条件边、回边全部摊开，想插校验节点、想改路由，从哪下刀都看得见——这正是下一节选型清单的判据来源。图里标的是旧入口名 `create_react_agent`，换成 `create_agent` 读，结构不变：两者都是「收模型与工具、吐编译好的图」。

补一句方向性的：LangGraph 还有 functional API（`from langgraph.func import entrypoint, task`），用写函数的思路表达同样逻辑（上一版 Quickstart 核实口径，本轮未重核）。入门期建议先把图形态钉死——图是官方概念的公共载体，函数形态当语法糖备查即可。

**怎么验证**。两招半。看结构：`agent.get_graph(xray=True).draw_mermaid_png()` 直接导出整张图的 PNG，肉眼确认「两点一环」——这一步只需要 compile 不需要模型，零成本先做（`xray=True` 为上一版 Quickstart 核实口径；本轮官方 Build checklist 页给的简版是 `graph.get_graph().draw_mermaid()`，直接打印 Mermaid 文本）。

看过程：换 `agent.stream({"messages": messages}, stream_mode="updates")`，图每跑完一步吐一条 `{节点名: 这一步的更新}`，你能亲眼看 llm_call 与 tool_node 交替出现、最后一手之后出环——这就是 40 行循环里那行调试 print 的框架版。上一版提过给 `stream` 挂 `version="v2"` 可统一输出形状，本轮资料没覆盖 Streaming 页，该参数的现行写法以官方为准。

半招备查：`stream_mode` 之外还有一条事件流 `graph.stream_events(..., version="v3")`——官方现行口径里，它是驱动「可能中断的图」的推荐方式：模型消息分块走 `stream.messages`，每步完整状态快照走 `stream.values`，中断与否看 `stream.interrupted`、载荷读 `stream.interrupts`，最终状态是 `stream.output`，不用自己从混合流里挑。看结构零成本、看过程要模型，顺序别反。

## 三、定制点清单决定选谁

**为什么**。两条路都走通了，接下来是选谁的问题。选 `create_agent`、中间件还是手搓，不靠口味，靠清单：把定制需求一条条列出来，数哪些落在参数面上、哪些落在中间件钩子上、哪些只有上图能给。参数面和钩子就是快车道的能力边界，边界外的东西强塞，等于绕着框架设计走。

**怎么做**。参数面上一节的表已经摊开。参数面之外是中间件——官方定位是「更紧地控制 agent 内部发生什么」：记日志做分析、改提示词和输出格式、加重试与降级和提前终止、限流、护栏、PII 检测。它挂在循环的固定点位上：

| 风格 | 钩子 | 何时运行 | 典型用途 |
|---|---|---|---|
| 节点式 | `before_agent` | agent 启动前，每次调用一次 | 鉴权、注入依赖 |
| 节点式 | `before_model` | 每次调模型前 | 校验、改消息、提前收环 |
| 节点式 | `after_model` | 每次模型响应后 | 记账、日志 |
| 节点式 | `after_agent` | agent 结束后，每次调用一次 | 收尾 |
| 包裹式 | `wrap_model_call` | 包住每次模型调用 | 重试、缓存、改写请求 |
| 包裹式 | `wrap_tool_call` | 包住每次工具调用 | 重试、拦截 |

两类钩子都能改状态，机制不同：节点式钩子直接返回一个字典，按图的 reducer 并进 agent 状态；包裹式钩子里，那一次调用调不调由你定——零次是短路，一次是正常，多次就是重试——要在里头改状态，模型调用返回带 `Command` 的 `ExtendedModelResponse`，工具调用直接返回 `Command`。

最常用的一招是提前收环。官方示例，消息数到 50 就补一条收尾消息并跳到 `end`：

```python
from typing import Any

from langchain.agents.middleware import AgentState, before_model
from langchain.messages import AIMessage
from langgraph.runtime import Runtime


@before_model(can_jump_to=["end"])
def check_message_limit(state: AgentState, runtime: Runtime) -> dict[str, Any] | None:
    if len(state["messages"]) >= 50:
        return {
            "messages": [AIMessage("Conversation limit reached.")],
            "jump_to": "end",
        }
    return None
```

能跳到哪，要在装饰器里用 `can_jump_to` 先声明，照抄别省。改成类写法就是继承 `AgentMiddleware`，方法上挂 `@hook_config(can_jump_to=["end"])`，效果相同。

模型调用不稳，用包裹式钩子包一层重试（官方示例）：

```python
from typing import Callable

from langchain.agents.middleware import ModelRequest, ModelResponse, wrap_model_call


@wrap_model_call
def retry_model(
    request: ModelRequest,
    handler: Callable[[ModelRequest], ModelResponse],
) -> ModelResponse:
    for attempt in range(3):
        try:
            return handler(request)
        except Exception as e:
            if attempt == 2:
                raise
            print(f"Retry {attempt + 1}/3 after error: {e}")
```

要按业务字段做判断，得先扩展状态。扩展方式是 `TypedDict` 子类，钩子上用 `state_schema` 声明（官方示例）：

```python
from typing import Any

from langchain.agents.middleware import AgentState, after_model
from langgraph.runtime import Runtime
from typing_extensions import NotRequired


class TrackingState(AgentState):
    model_call_count: NotRequired[int]


@after_model(state_schema=TrackingState)
def increment_after_model(state: TrackingState, runtime: Runtime) -> dict[str, Any] | None:
    return {"model_call_count": state.get("model_call_count", 0) + 1}
```

依赖（用户是谁、连哪个库）不该写死在工具里，也不该进状态，走 `context` 注入——`create_agent` 用 `context_schema` 定形状，调用时用 `context=` 传值：

```python
from dataclasses import dataclass

from langchain.agents import create_agent


@dataclass
class Context:
    user_name: str


agent = create_agent(model="gpt-5-nano", tools=[...], context_schema=Context)

agent.invoke(
    {"messages": [{"role": "user", "content": "What's my name?"}]},
    context=Context(user_name="John Smith"),
)
```

节点式钩子加一个 `runtime: Runtime` 参数就能读到 `runtime.context`；`@dynamic_prompt` 里从 `request.runtime.context` 读，系统提示可以随用户变。工具里对应的入口是 `ToolRuntime` 参数。

常见需求官方已有现成中间件，不必自己写：

| 官方 built-in 中间件 | 干什么 |
|---|---|
| Tool error、Tool retry、Model retry、Model fallback | 工具异常转成模型能看见的错误消息；工具或模型失败时指数退避重试；主模型失败切备用模型 |
| Model refusal | 模型拒答时抛错，而不是当成最终回答 |
| Summarization | 接近 token 上限时自动总结历史 |
| Human-in-the-loop | 工具调用前停下等人批准 |
| Model call limit、Tool call limit | 按模型调用次数、工具调用次数封顶 |
| PII detection、Context editing | 检测并处理个人信息；修剪或清除工具调用，管理上下文 |
| 其余 | To-do list、LLM tool selector、Model router、Auto mode、Subagent、Filesystem、File search、Shell tool、Rubric grading 等 |

第三条路容易漏：**agent 本身可以当节点**。官方示例，先分类再把邮件交给一个带人审的 agent：

```python
from langchain.agents import AgentState, create_agent
from langchain.agents.middleware import HumanInTheLoopMiddleware
from langgraph.graph import START, StateGraph

# 假设 read_email、send_email、classify_node、route 已在别处定义
email_agent = create_agent(
    model="claude-sonnet-4-6",
    tools=[read_email, send_email],
    middleware=[HumanInTheLoopMiddleware(interrupt_on={"send_email": True})],
)

graph = (
    StateGraph(AgentState)
    .add_node("classify", classify_node)
    .add_node("email_agent", email_agent)
    .add_edge(START, "classify")
    .add_conditional_edges("classify", route)
    .compile()
)
```

人审中断、摘要、PII 脱敏、重试和自定义钩子全都跟着这个 agent 节点走。把定制需求按落点分档：

| 你的定制需求 | 落点 | 怎么做 |
|---|---|---|
| 换模型、改提示词、加减工具 | `create_agent` 参数面 | `model=` / `system_prompt=` / `tools=` |
| 循环内部动刀：每次调模型前后记一笔、限次、总结历史、工具人审、重试与降级 | `middleware` | 官方 built-in 够用就直接挂，不够写自定义钩子 |
| 循环外部动刀：先分类再路由到不同 agent、并行 fan-out、agent 与确定性步骤串联 | 上图：`StateGraph` 把 agent 当节点 | `.add_node("email_agent", email_agent)` |
| 循环本身改形状：出口不止一个、模型与工具之间插校验节点、多角色路由 | 手搓图 | `add_node` 加节点、条件边随你画（[08 篇](./08-多Agent编排.md)主场） |
| 跨轮记忆、人审中断与恢复 | checkpointer 加 `interrupt` / `Command(resume=...)` | [09 篇](./09-持久化与人机协同.md)正题 |

判断准则一句话：**动「循环里面」用中间件，动「循环外面」上图，循环本身的形状要改才手搓。** 需求清单里只要出现「中途插一步」「失败走另一条路」，先问这一步在循环里面还是外面：在里面，找钩子；在外面，把 agent 挂进大图；两边都不是，才自己画。中间地带也有经验法：钩子里要塞超过十几行业务，说明那是个节点不是钩子，搬出来。

**与 [12 Agent 与中间件](./12-Agent与中间件.md) 的分工**。中间件的逐个用法、执行顺序、自定义写法归 12 篇；本篇只回答一个问题——什么时候该上图。判据是官方 Middleware overview 页的原话：当外围拓扑不只是标准的「循环到完事为止」时，就该上图。翻成三种典型形状，对上任何一种就别在中间件里硬凑：调用前先分类、再路由到几个 agent 之一；把工作并行 fan-out；用确定性步骤把多次 agent 调用串起来。

**踩坑：照抄旧教程**

- 症状：照旧教程写 `from langgraph.prebuilt import create_react_agent`，代码能跑但带弃用警告；文档链接指向 `langchain-ai.github.io/langgraph`，打开只有迁移页。
- 原因：入口已换成 `langchain.agents.create_agent`，文档已迁到 docs.langchain.com（旧域名的现象为 2026-08-28 核实口径）。
- 解法：新代码直接用新入口；旧代码按第一节的落点表逐项搬。

**踩坑：人审中间件不拦截**

- 症状：挂了 `HumanInTheLoopMiddleware(interrupt_on={"send_email": True})`，`send_email` 却不停下来等人。
- 原因：它按每个工具的 `.name` 匹配；`@tool` 装饰的函数，工具名取自函数名，`interrupt_on` 的 key 必须与它一致。这也是本篇统一用 `@tool` 的原因。
- 解法：key 写函数名。

**踩坑：给 `create_agent` 传 Pydantic 的 state schema**

- 症状：想借 Pydantic 做校验，把 state schema 写成 `BaseModel` 传进去，不被支持。
- 原因：官方 NOTE——`create_agent` 的 state schema 必须是 `TypedDict`。
- 解法：扩展状态一律写 `TypedDict` 子类，校验放到节点或工具里做。

**踩坑：以为 Tool error 会重试；把原始异常喂给模型**

- 症状一：只挂了 `ToolErrorMiddleware`，期望失败的调用自己重试，结果只收到一条错误消息。原因：官方 NOTE——它只把异常转成模型能看见的错误 `ToolMessage`，不负责重试。解法：组合 Tool retry，并把它放在 `middleware` 列表更靠后的位置（inner），设 `on_failure="error"`，异常才能在重试耗尽后穿到 Tool error 那一层。
- 症状二：错误消息里带出了数据库连接串这类内部细节。原因：`on_error` 怎么写就怎么披露——官方说明，原始异常消息不会自动发给模型，除非你自己拼进去。解法：返回里点名异常类型而不是原始 message；`on_error` 返回 `None` 表示不处理，异常继续传播，整个 run 停掉。

```python
from langchain.agents import create_agent
from langchain.agents.middleware import ToolErrorMiddleware, ToolRetryMiddleware


def on_error(exc: Exception, request: ToolCallRequest) -> str | None:
    # ValueError 交给模型，让它改参数重试
    if isinstance(exc, ValueError):
        return f"`{request.tool_call['name']}` failed: {type(exc).__name__}. Fix the input and retry."
    # 其它异常继续传播（run 停掉）
    return None


agent = create_agent(
    model="openai:gpt-6.1-sol",
    tools=[search_tool, database_tool],
    middleware=[
        # retry 放内层：重试耗尽后异常才能到达 ToolErrorMiddleware
        ToolErrorMiddleware(on_error=on_error, tools=["search_tool"]),
        ToolRetryMiddleware(max_retries=3, on_failure="error"),
    ],
)
```

`ToolErrorMiddleware` 要求 `langchain>=1.3.14`；`ToolCallRequest` 的导入路径见官方完整示例。

**踩坑：本地开发读 `runtime.server_info`**

- 症状：本地跑时读 `runtime.server_info.user`，报 `AttributeError`。
- 原因：不在 Agent Server 上运行时 `server_info` 是 `None`。
- 解法：先判空再用；`runtime.execution_info` 与 `runtime.server_info` 需要 `deepagents>=0.5.0`（或 `langgraph>=1.1.5`）。

**怎么验证**。拿三条真需求各走一遍：「换个提示词让回答更简洁」，传 `system_prompt` 两分钟完事，说明它留在参数面内；「每次模型回复后记一行日志」，挂一个 `after_model` 打印钩子，跑一次调用，控制台里每条模型回复后面多出一行，说明它落在中间件；「回答前先检索知识库并按检索结果决定路由」，参数面和钩子都没有落点，说明该上图了。边界感是练出来的，不是背出来的。

## 四、三板斧在图上的落位

**为什么**。图会跑了、选型会做了，还差一道必答题：防失控。[agent开发/02](../agent开发/02-ReAct循环与工具编排.md) 讲过失控的三种形态与对应三道闸：步数硬顶、重复熔断、预算硬顶。搬进框架，失控形态一个没少，三道闸一道不能丢——但落位变了：有的官方直接给，有的还得自己写。这正是手搓一遍的回报：黑盒时代你不知道护栏该放哪，图上它们的位置一目了然；换成 `create_agent`，位置同样一目了然——中间件的钩子点位就是。

**怎么做**。落位表（凡本篇未给出具体形状的，一律以官方文档为准）：

| 三道闸（agent开发/02） | 手搓图上的落位 | `create_agent` + 中间件上的落点 |
|---|---|---|
| 步数硬顶 | 运行时配置 `recursion_limit`：超限抛 `GraphRecursionError`，默认值与传法见 [06 篇](./06-LangGraph核心概念.md) | 官方 built-in 的 Model call limit 与 Tool call limit 两个中间件，按调用次数封顶 |
| 重复熔断 | 手搓：自定义节点或条件边——调用指纹（工具名 + 归一化参数）计数进 state，连续同指纹超阈值就路由到兜底节点 | `before_model` 钩子里数指纹，到阈值返回 `jump_to: "end"` 并补一条收尾消息 |
| 预算硬顶 | 手搓：自定义节点 + 条件边——累计消耗写进 state，条件边见超线即路由 END 或求助节点；记得算累计值，单轮合规、累计烧穿才是常态 | `after_model` 钩子里累加 `model_call_count`，`before_model` 里判线，超线同样 `jump_to` 收环 |

02 篇表格里还有第四道墙钟硬顶，落位同理：手搓图里节点记开始时刻、条件边里判超时；中间件里在 `wrap_model_call` 包一层计时。瞬时失败的自动重试两边也都有正门：手搓图给节点挂 `retry_policy=RetryPolicy()`；`create_agent` 用官方的 Tool retry、Model retry、Model fallback 中间件。

落位逻辑一句话：**官方替你挡的是「圈数」这种通用失控，你自己挡的是「业务」这种具体失控。** 手搓图的护栏写在节点和边里，`create_agent` 的护栏写成中间件——要装的护栏一旦需要改循环的形状（只是多一个提前出口不算，`jump_to` 就够），才轮到手搓。

**怎么验证**。把手搓图的 recursion_limit 调到很小（比如 2）跑一个需要四步的任务：图应在顶上停住，而不是烧穿账单；再在 should_continue 前面加一个记指纹的节点，喂它 02 篇那个「原地打转」的桩模型，看重复熔断先于步数触顶。`create_agent` 这边，挂上面那段 `check_message_limit`，把阈值从 50 改成 3，连聊两轮（第一轮不触发工具调用），第二轮一开工就该收到「Conversation limit reached.」。每道闸单独演练过，这张图才敢说有底。

## 关联篇目

- [06 LangGraph 核心概念](./06-LangGraph核心概念.md)：state、节点、条件边的地基篇，本文的图就搭在那套词汇之上。
- [12 Agent 与中间件](./12-Agent与中间件.md)：中间件的逐个用法与自定义写法，本文只划「什么时候该上图」的线。
- [13 Deep Agents](./13-Deep-Agents.md)：官方在 `create_agent` 之上预先装好规划、文件系统、子 agent 与记忆的 harness。
- [08 多 Agent 编排](./08-多Agent编排.md)：从单图到编队。把编排思维搬进真实存量工程（动态工作流、批量并行）是另一本书的主线，本系列只负责框架本身。
- [09 持久化与人机协同](./09-持久化与人机协同.md)：checkpointer、interrupt、thread_id 的深水区。

## 参考来源

- LangChain · Agents：https://docs.langchain.com/oss/python/langchain/agents （2026-11-24 复核）
- LangChain · Middleware overview：https://docs.langchain.com/oss/python/langchain/middleware/overview （2026-11-24 复核）
- LangChain · Prebuilt middleware：https://docs.langchain.com/oss/python/langchain/middleware/built-in （2026-11-24 复核）
- LangChain · Custom middleware：https://docs.langchain.com/oss/python/langchain/middleware/custom （2026-11-24 复核）
- LangChain · Runtime：https://docs.langchain.com/oss/python/langchain/runtime （2026-11-24 复核）
- LangGraph · Graph API overview：https://docs.langchain.com/oss/python/langgraph/graph-api （2026-11-24 复核）
- LangGraph · Build checklist for the Graph API：https://docs.langchain.com/oss/python/langgraph/use-graph-api （2026-11-24 复核）
- LangGraph · Configure nodes：https://docs.langchain.com/oss/python/langgraph/graph-api-nodes （2026-11-24 复核）
- LangGraph · Use Send and Command：https://docs.langchain.com/oss/python/langgraph/graph-api-send-command （2026-11-24 复核）
- LangGraph · Checkpointers：https://docs.langchain.com/oss/python/langgraph/checkpointers （2026-11-24 复核）
- LangGraph · Interrupts：https://docs.langchain.com/oss/python/langgraph/interrupts （2026-11-24 复核）
- LangGraph · Quickstart：https://docs.langchain.com/oss/python/langgraph/quickstart （2026-08-28 核实，本轮资料未覆盖）
- LangGraph · Workflows and agents：https://docs.langchain.com/oss/python/langgraph/workflows-agents （2026-08-28 核实，本轮资料未覆盖）
- LangGraph · Streaming：https://docs.langchain.com/oss/python/langgraph/streaming （2026-08-28 核实，本轮资料未覆盖）
- create_agent API 参考：https://reference.langchain.com/python/langchain/agents/factory/create_agent （2026-11-24 复核链接）
- create_react_agent 源码（langgraph-prebuilt）：https://raw.githubusercontent.com/langchain-ai/langgraph/main/libs/prebuilt/langgraph/prebuilt/chat_agent_executor.py （2026-08-28 核实，本轮未重核）
- LangChain 迁移指引：https://docs.langchain.com/oss/python/migrate/langgraph-v1 （2026-08-28 核实，本轮未重核）
- GitHub：https://github.com/langchain-ai/langchain 、https://github.com/langchain-ai/langgraph

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
