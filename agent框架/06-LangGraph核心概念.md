# 06 LangGraph 核心概念

> 对照本篇各官方来源核实于 2026-08-28；「Send：动态并行分发」一节增补核实于 2026-11-17；2026-11-24 复核：State、Node、边、条件边、Send、Command、compile、递归上限、Checkpointer 逐项对照 docs.langchain.com 的 Graph API overview、Define and update state、Configure nodes、Build sequences, branches, and loops、Use Send and Command、Checkpointers、Interrupts、Persistence、LangGraph runtime 各页重核，纠正 6 处漂移；框架迭代较快，遇不一致以官方为准。

## 这一篇解决什么问题

LangChain 回答“怎么调模型”，LangGraph 回答“怎么把一整个 Agent 流程编排起来”。官方对图的定位一句话说尽：一张图由三样东西拼成——State 是应用的共享快照，节点是「读状态、干活、返回更新」的函数，边是决定下一个节点的固定或条件转移。节点干活、边定去向——“nodes do the work, edges decide what runs next”。

它的学习曲线几乎全压在五个概念上：**状态、节点、边、条件边、检查点**，外加一个把图真正跑起来的执行环节（compile 与步数上限）。本篇逐个过，每个概念都按“为什么、怎么做、怎么验证”三段走。两个高频进阶件跟着讲：**Send（动态并行分发）**排在条件边之后，它是条件边的「动态版」，map-reduce 场景的官方答案；**Command** 跟在边后面，节点既要改状态又要选下一步时用它。

读法只有一个建议：对照着读。读过 [agent开发/03 记忆与状态管理](../agent开发/03-记忆与状态管理.md)，你手上有个手造版“工作记忆”；读过 [02 ReAct 循环与工具编排](../agent开发/02-ReAct循环与工具编排.md)，你手上有那行“有 tool_calls 走工具否则结束”的 if。每个概念一节，节末都有一句“手造对应物”，把这些熟脸一个个钉到框架概念上——框架没有新魔法，只是把你手写过的心智模型产品化了。

读完的自测标准一并给出：不查文档写出“一个带循环和条件分支的多节点图”，并能说清每个字段的合并规则。文末的三节点 demo 就是这份自测卷。

读过旧版的先对一眼这张表，本轮复核动过的口径都在这儿，各节有展开：

| 项 | 旧版口径 | 2026-11-24 复核后 |
|---|---|---|
| 默认递归上限 | 编译一节写「自 1.0.6 起 1000 步」，Send 一节写「万级」，前后矛盾 | 统一为 2026-11-17 核对官方 graph-api 页的数字：1.1.4 起默认 10,007 步，1.0.6–1.1.3 为 10,000 步 |
| State 的 schema | 只提 `TypedDict` 与 Pydantic | 三选一：`TypedDict` / `dataclass` / Pydantic `BaseModel`；性能优先选前两个；`create_agent` 只认 `TypedDict` |
| 节点参数 | `runtime` 写成「新版本另有，签名以官方为准」 | 节点可收 `state`、`config`、`runtime` 三个参数，`runtime` 带 context、store、`stream_writer`、`execution_info` 等 |
| 追加型字段怎么清空 | 未提 | 返回空值清不掉，要用 `Overwrite` 绕过 reducer |
| 多路并行写同一个 key | 写成「三连覆盖，只剩最后一路」 | 是同一超级步内的更新冲突，官方点名的异常是 `InvalidUpdateError`；根治法不变：挂 reducer |
| demo 的 `stream` | 用默认模式，注释写「每个超级步吐一个增量」 | 显式写 `stream_mode="updates"`，chunk 形状照官方示例：`{节点名: 这一步的更新}` |

## State：唯一真相源，两种合并

**为什么**：多个节点协作，总得有块公共黑板。流程状态要是散在各函数的局部变量里，图就“声明式”不起来了——条件边的路由要看状态，检查点要存状态，stream 要吐状态，全都指着这一个结构。官方现行定义分两层：**schema** 声明图里有哪些 **channel**（通道，就是 state 对象的 key），**reducer**（可选）控制每个 channel 的更新怎么并。每个 channel 存一个值，绝大多数走 last-write-wins，挂了 reducer 的才做合并。节点返回的是部分更新，框架按每个 channel 的 reducer 把更新并进去。

**怎么做**：schema 三选一：

| schema 写法 | 运行时校验 | 官方建议 |
|---|---|---|
| `TypedDict` | 无，纯类型注解 | 大多数图的首选 |
| `dataclass` | 无，胜在能写默认值 | 性能优先时与 `TypedDict` 并列 |
| Pydantic `BaseModel` | 有 | 需要对输入做运行时校验时再换 |

一条硬限制先记住：`create_agent` 的 state schema 必须是 `TypedDict`，Pydantic 模型不支持。本篇统一用 `TypedDict` 演示。字段可以挂 reducer；不挂的走默认 reducer——官方口径是用右值（节点返回的新值）替换左值（state 里的当前值）。

```python
from operator import add
from typing import Annotated, TypedDict

from langchain.messages import AnyMessage         # 消息基类型
from langgraph.graph.message import add_messages  # 消息专用 reducer


class State(TypedDict):
    foo: int                                              # 不挂 reducer：覆盖
    bar: Annotated[list[str], add]                        # 挂 operator.add：追加
    messages: Annotated[list[AnyMessage], add_messages]   # 对话历史：追加
```

reducer 是个二元函数：左参数是该 key 在 state 里的当前值，右参数是节点为该 key 返回的更新，`new_value = reducer(left=current_state[key], right=node_update[key])`，用 `Annotated` 挂到字段上。几种合并方式一张表说清：

| 写法 | 合并行为 | 适合放什么 |
|---|---|---|
| `foo: int` | 覆盖：新值直接替换旧值 | 当前阶段、最新裁决、最终稿 |
| `bar: Annotated[list[str], add]` | 追加：`operator.add` 把新列表拼到旧列表后 | 过程日志、每轮产物留痕 |
| `messages: Annotated[list[AnyMessage], add_messages]` | 追加：为消息流定制的 reducer | 对话历史 |
| 更新包一层 `Overwrite(...)` | 旁路：跳过 reducer，直接设成这个值 | 清空或整体替换追加型字段 |

拿官方的算例过一遍默认 reducer：初始 `{"foo": 1, "bar": ["hi"]}`，先来一条 `{"foo": 2}`，状态成 `{"foo": 2, "bar": ["hi"]}`——没被点名的 key 原样保留；再来一条 `{"bar": ["bye"]}`，状态成 `{"foo": 2, "bar": ["bye"]}`——`bar` 没挂 reducer，整个被换掉。同一个初始值换成挂了 `operator.add` 的 `bar`，`{"bar": ["bye"]}` 并进去就是 `["hi", "bye"]`。

add_messages 的“专用”专在哪：官方列了两条——按 ID 更新已有的消息（人机协同改消息时，纯 `operator.add` 只会追加，做不到原地改），以及接受 `{"role": "user", "content": "..."}` 这类简写字典并自动反序列化成消息对象。所以对话历史固定用它，别拿 `add` 代替。消息建好之后用点号取属性，比如 `state["messages"][-1].content`。懒人写法是继承官方预置的 `MessagesState`——一个只带 `messages` key、已挂 `add_messages` 的 state，子类里加自己的字段：

```python
from langgraph.graph import MessagesState


class State(MessagesState):
    documents: list[str]
```

选覆盖还是追加，不是语法偏好，是字段语义问题：这个字段的最新值就是全部真相吗？是，就覆盖；历史本身就是信息——审计留痕、对话轮次、过程产物——就追加。合并方式定错，bug 往往要到第 N 轮循环才浮出来，而且症状是“值莫名其妙丢了”，排查起来极绕。

**踩坑：追加型字段清不掉**

- 症状：错误缓冲、重试计数这类字段挂了 `add`，节点返回 `{"errors": []}` 想清空，结果旧值还在——前一个节点写了 `{"errors": ["bad sql"]}`，后一个节点返回空列表，`state["errors"]` 仍是 `["bad sql"]`。
- 原因：合并型 reducer 的语义是「把右值并进左值」，空列表并进去等于什么都没并，不是「赋值为空」。
- 解法：把更新包一层 `Overwrite`，reducer 被绕过，channel 直接设成这个值；JSON 写法是特殊 key `"__overwrite__"`。

```python
from operator import add
from typing import Annotated

from langgraph.types import Overwrite
from typing_extensions import TypedDict


class State(TypedDict):
    errors: Annotated[list[str], add]


def clear_errors(state: State):
    # 绕过合并型 reducer，直接清空
    return {"errors": Overwrite([])}
```

`Overwrite` 自己有两条边界，官方 WARNING 写得很直白：并行节点里，同一个超级步内只能有一个节点对同一个 key 用 `Overwrite`，多个节点同时覆盖会抛 `InvalidUpdateError`；而且 `Overwrite` 会丢弃同一超级步里其它节点写到这个 key 的常规更新，最后只剩 `Overwrite` 的值。

**输入 / 输出 schema 可以收窄**：默认图的输入、输出 schema 就是完整的 state。有些 key 只供内部节点使用、不想让调用方看见时，可以拆成三份：

```python
from typing_extensions import TypedDict


class InputState(TypedDict):
    question: str


class OutputState(TypedDict):
    answer: str


# 整体 schema：输入与输出的并集，节点之间靠它在内部通信
class OverallState(InputState, OutputState):
    pass
```

官方口径：输入 schema 校验传进来的输入，输出 schema 过滤内部数据、让 `invoke` 只返回输出 schema 里的字段；节点仍然可以写图 state 里的任何 channel，包括它自己声明的输入 schema 之外的。两条容易漏的边界：输入 / 输出 schema 只约束 `invoke` 收什么、还什么，默认**不会**把这些 channel 从 streaming 里藏掉；把 `OverallState` 交给 `StateGraph` 时怎么指定输入 / 输出 schema，参数写法见官方 Define input and output schemas 一节，这里不凭记忆写。官方建图清单的态度是：大多数图一份 schema 就够，需要向调用方隐藏内部 channel 时才拆。

**怎么验证**：两个节点都返回 `{"foo": 1}`，图跑完 `foo` 是 1 不是 2；都返回 `{"bar": ["x"]}`，跑完 `bar` 是 `["x", "x"]`。十行代码就能实证覆盖与追加的分野，建议动手跑一遍再往下读。

手造对应物：State 是手造“工作记忆”那个全局字典的框架化，reducer 则把“这个字段是赋值还是 append”这个每次都要临场决定的问题，固化成了类型声明。

## Node：吃状态，吐增量

**为什么**：State 管住了数据，接下来看谁在数据上干活。官方定义：节点是实现图里一步的同步或异步函数——读 state、干活、返回更新。真正值钱的是后半句的设计：**节点不需要返回完整 State，只返回增量**。增量怎么并、并进哪个字段，由 State 侧的 reducer 全权决定，节点代码因此不用关心“我是第几个写这个字段的”，也不用每次都把整份状态抄写一遍。

**怎么做**：节点能收三个参数，按官方列出的顺序：

| 参数 | 类型 | 何时要 |
|---|---|---|
| `state` | 图状态 | 永远是第一个参数，读当前状态 |
| `config` | `RunnableConfig`，一个字典 | 要读 `thread_id`、`tags` 这类运行配置；后文的 `config["metadata"]["langgraph_step"]`、`config["configurable"]["checkpoint_ns"]` 都从这里取 |
| `runtime` | `Runtime`（`from langgraph.runtime import Runtime`） | 要拿运行时上下文、`store`、`stream_writer`、`execution_info` 等辅助对象 |

```python
def review(state: State) -> dict:
    # 只返回要更新的字段：追加一条意见、覆盖裁决，不碰 draft
    return {"reviews": ["审查：过关。"], "verdict": "pass"}


builder.add_node("review", review)
```

`runtime` 这一位值得单独说。它解决的问题官方叫「运行时配置」：把值传进一次运行（用哪个模型、系统提示是什么），又不放进图状态。接法分三步——先定 schema，再写进节点签名，调用时用 `context=` 传进去。官方示例，无模型也能跑：

```python
from typing_extensions import TypedDict

from langgraph.graph import END, START, StateGraph
from langgraph.runtime import Runtime


# 1. 定义配置 schema
class ContextSchema(TypedDict):
    my_runtime_value: str


class State(TypedDict):
    my_state_value: int


# 2. 节点签名里声明 Runtime[ContextSchema]
def node(state: State, runtime: Runtime[ContextSchema]):
    if runtime.context["my_runtime_value"] == "a":
        return {"my_state_value": 1}
    elif runtime.context["my_runtime_value"] == "b":
        return {"my_state_value": 2}
    else:
        raise ValueError("Unknown values.")


builder = StateGraph(State, context_schema=ContextSchema)
builder.add_node(node)
builder.add_edge(START, "node")
builder.add_edge("node", END)

graph = builder.compile()

# 3. 调用时传配置
print(graph.invoke({}, context={"my_runtime_value": "a"}))  # {'my_state_value': 1}
print(graph.invoke({}, context={"my_runtime_value": "b"}))  # {'my_state_value': 2}
```

schema 换成 `dataclass` 就能写默认值：官方另一个示例把 `model_provider: str = "anthropic"`、`system_message: str | None = None` 写进 dataclass，节点里用 `runtime.context.model_provider` 取值；调用时 `context=ContextSchema()` 走默认模型，`context={"model_provider": "openai", "system_message": "Respond in Italian."}` 临时切换。模型和系统提示在调用那一刻才定，却一个字都不进 state。

挂节点用 `add_node`，不指定名字时节点名默认等于函数名，连边时就用这个名字引用它。背后框架把函数包成 `RunnableLambda`，批量、异步、追踪这些能力是白送的。

**踩坑：节点原地改 state**

- 症状：节点里直接 `state["messages"].append(...)` 改 state，当时看着生效，一接 checkpointer 或一上并行分支，状态就对不上了。
- 原因：官方 WARNING 写得很直白——节点应当直接返回对 state 的更新，而不是去改它。合并是 reducer 在超级步结束时统一做的，原地改绕过了这条通路。
- 解法：只返回增量字典，追加交给 `add_messages` 这类 reducer。

`add_node` 还收四个运行选项，节点要调 API、数据库、LLM 这类可能瞬时失败的东西时用：

| 参数 | 取值 | 版本要求 | 何时用 |
|---|---|---|---|
| `retry_policy` | `RetryPolicy` 具名元组：`RetryPolicy()` 取默认；`RetryPolicy(max_attempts=5)` 限定次数；`RetryPolicy(retry_on=sqlite3.OperationalError)` 只重试指定异常 | — | 依赖会瞬时失败 |
| `timeout` | 数字（秒）、`datetime.timedelta`，或 `TimeoutPolicy(run_timeout=120, idle_timeout=30)` 分开设运行时限与空闲时限 | `langgraph>=1.2`，仅异步节点 | 给单次异步尝试封顶 |
| `error_handler` | 函数 `(state, error: NodeError) -> Command`，节点失败且重试耗尽后运行，可借 `Command` 路由到补偿分支 | `langgraph>=1.2` | 想走补偿分支而不是直接崩 |
| `cache_policy` | 缓存策略，具体字段以官方 API 参考为准 | — | 昂贵且重复的节点计算 |

重试的默认规则要心里有数：默认的 `retry_on` 用 `default_retry_on`，除 `ValueError`、`TypeError`、`ArithmeticError`、`ImportError`、`LookupError`、`NameError`、`SyntaxError`、`RuntimeError`、`ReferenceError`、`StopIteration`、`StopAsyncIteration`、`OSError` 之外都重试；`requests`、`httpx` 这类 HTTP 库抛的异常，只对 5xx 状态码重试。完整清单与各参数默认值以官方 Fault tolerance 页为准。

失败后的兜底有两种挂法。单个节点挂 `error_handler`（官方示例）：

```python
from langgraph.errors import NodeError
from langgraph.types import Command, RetryPolicy


def payment_error_handler(state: State, error: NodeError) -> Command:
    return Command(
        update={"status": f"compensated: {error.error}"},
        goto="finalize",
    )


builder.add_node(
    "charge_payment",
    charge_payment,
    retry_policy=RetryPolicy(max_attempts=3, retry_on=ConnectionError),
    error_handler=payment_error_handler,
)
```

整张图统一默认值用 `set_node_defaults`，省得每个 `add_node` 重复写：

```python
from langgraph.types import RetryPolicy, TimeoutPolicy

graph = (
    StateGraph(State)
    .set_node_defaults(
        retry_policy=RetryPolicy(max_attempts=3),
        timeout=TimeoutPolicy(run_timeout=30),
        error_handler=fallback_handler,
    )
    .add_node("a", node_a)
    .add_node("b", node_b, retry_policy=RetryPolicy(max_attempts=5))  # 覆盖默认值
    .add_edge(START, "a")
    .compile()
)
```

优先级和适用范围，官方给了四条：节点自己传的值永远赢；默认值在 `compile` 时才套上；`retry_policy` 和 `timeout` 的默认值对所有节点生效，包括兜底处理器所在的节点；`cache_policy` 和 `error_handler` 的默认值只对普通节点生效——处理器永远不会捕获自己，缓存处理器结果也不安全；默认值不会被子图继承。

**踩坑：给同步节点设超时**

- 症状：`builder.add_node("model", call_model, timeout=1.0)`，节点是普通 `def`，`compile()` 那一步直接失败。
- 原因：节点超时只对**异步**节点生效——官方给的理由是同步的 Python 执行没法在进程内被安全取消。
- 解法：节点改成 `async def`，用 `ainvoke` 跑。超时抛的是 `NodeTimeoutError`，它不是内置 `TimeoutError`（那是 `OSError` 的子类）的子类，所以挂了 `retry_policy` 时默认重试策略把它当可重试错误——超时和重试会叠加，每次重试的计时器重新开始，算最坏耗时要用「超时 × 尝试次数」。超时的那次尝试不会提交缓冲中的写入。

**怎么验证**：用 `graph.stream(..., stream_mode="updates")` 跑图，每个节点执行完吐出一个 chunk，形如 `{"review": {"verdict": "pass", "reviews": ["审查：过关。"]}}`——外层 key 是节点名，内层就是该节点返回的增量，“只返回 diff”是肉眼可见的。

手造对应物：手造循环里“收上下文、返回改动”的函数约定，在图里升格为框架契约——节点只管返回 diff，合并规则框架兜底。

## 边与条件边：静态路径和路由函数

**为什么**：“nodes do the work, edges decide what runs next” 把分工切得很清楚，而流程里的“下一步”本来就有两种：写完必审是固定的，审完过不过得看内容。固定边声明静态路径；条件边声明“看状态再定”，把控制流显式画在图上。

**怎么做**：先看固定边与两个特殊节点：

```python
from langgraph.graph import END, START

builder.add_edge(START, "draft")       # START：入口，图必须有从 START 出发的边
builder.add_edge("draft", "review")    # 固定边：写完必审
builder.add_edge("rewrite", "review")  # 边可以指回已有节点，循环就这么来
builder.add_edge("review", END)        # END：终点特殊节点
```

`add_edge` 收的是节点名；节点没显式命名时默认名是 `node.__name__`。入口也可以用 `builder.set_entry_point("node")` 指定。没有节点可执行时图就停，所以不是非连到 `END` 不可。纯顺序的链有简写 `add_sequence`（`langgraph>=0.2.46` 起）：

```python
from langgraph.graph import START, StateGraph

builder = StateGraph(State).add_sequence([step_1, step_2, step_3])
builder.add_edge(START, "step_1")
```

一个节点连出多条固定边就是并行（fan-out），再汇到一个节点（fan-in）。官方四节点示例：`a` 同时指向 `b`、`c`，两者都连到 `d`，`aggregate` 字段挂了 `operator.add`。打印结果很说明问题：

```text
Adding "A" to []
Adding "B" to ['A']
Adding "C" to ['A']
Adding "D" to ['A', 'B', 'C']
```

`b` 和 `c` 读到的都是 `['A']`——它们在同一个超级步里并发执行，谁也看不见谁这一拍的写入；`d` 排在两者之后，读到的是三路合并后的结果。并行度想封顶，`max_concurrency` 作为 config 顶层 key 传：`graph.invoke({"value_1": "c"}, {"max_concurrency": 10})`，别放进 `configurable`。

**踩坑：并行分支写 state 的三个坑**

- 症状一：几个并行节点写同一个没挂 reducer 的 key，运行时报更新冲突。原因：默认通道是 last-write-wins，同一超级步多路写入撞在同一个 slot 上。解法：官方建图清单的原话——凡是会被多个节点写入的 key（比如往消息列表里追加）都要加 reducer。官方点名的异常是 `InvalidUpdateError`（见 `Overwrite` 一节的 WARNING；普通并行写的报错文案以官方为准）。
- 症状二：并行结果时而 `[B, C]` 时而 `[C, B]`。原因：官方 NOTE 明说并行超级步的更新顺序可能不一致。解法：要确定的顺序，就把输出写到单独的字段里，并带上一个用来排序的值。
- 症状三：一个分支抛异常，同拍里其它分支已经算完的结果也“没了”。原因：超级步是**事务性**的，任何一个分支抛错，这一拍的更新全部不生效。解法：不稳定的调用在节点里自己 `try` / `except`，或给节点挂 `RetryPolicy`——只有失败的分支重试，成功的兄弟节点不重跑；接了 checkpointer 的话，成功节点的结果会被保存，恢复时不重复执行。

条件边挂一个“路由函数”——这是 Agent 场景最高频的形态。先给 chat 节点补两行最小实现（调模型、返回增量），路由函数才有状态可看：

```python
def chat(state: State) -> dict:
    reply = model.invoke(state["messages"])   # model：已初始化的聊天模型，见 02 篇
    return {"messages": [reply]}              # 由 add_messages 并进 state


def should_continue(state: State) -> str:
    last = state["messages"][-1]             # 刚并进去的那条模型回复
    if last.tool_calls:      # 模型这轮发起了工具调用
        return "tools"
    return END               # 没有工具意图，收工


builder.add_conditional_edges("chat", should_continue)
```

这就是手造 ReAct 循环里那行 if 的框架化。三个细节都值钱：

- 路由函数接收当前 state，返回值默认被当作下一个节点名；返回**节点名列表**，则多个后继节点并行执行。
- `add_conditional_edges` 的第三个参数有两种形态：映射字典，如 `{True: "node_b", False: "node_c"}`，把路由返回值翻译成目标节点；或者候选节点清单，如官方 map-reduce 示例里的 `["generate_joke"]`，把去向报备给图。
- 上一版核对时官方页面有一条提醒：同一个节点上不要同时接静态边和条件边——一个节点出现两个“下一步”来源，图就没法读了。本轮官方缓存没覆盖到这句原文，措辞以官方 Control flow 页为准；实务上照做不亏：要分岔就全走条件边。

（注：消息对象上 `tool_calls` 字段的具体形状以官方文档为准；上面这段 if 的逻辑本身来自手造 ReAct 循环，一个字没变。）

### Command：节点里顺手选下一步

路由写在边上是常态。官方只给了一种换工具的理由：某一步**既要更新状态、又要选下一个节点**。这时节点直接返回一个 `Command`，图上不用连条件边：

```python
from typing_extensions import Literal, TypedDict

from langgraph.graph import START, StateGraph
from langgraph.types import Command


class State(TypedDict):
    foo: str


def node_a(state: State) -> Command[Literal["node_b", "node_c"]]:
    value = "b"  # 实际项目里换成你的判断
    return Command(
        update={"foo": value},   # 状态更新
        goto="node_b",           # 控制流
    )


def node_b(state: State):
    return {"foo": state["foo"] + "b"}


def node_c(state: State):
    return {"foo": state["foo"] + "c"}


builder = StateGraph(State)
builder.add_edge(START, "node_a")
builder.add_node(node_a)
builder.add_node(node_b)
builder.add_node(node_c)
# A、B、C 之间不连边：控制流写在 node_a 的返回值里

graph = builder.compile()
print(graph.invoke({"foo": ""}))  # {'foo': 'bb'}
```

三条边界：

- **返回类型注解必须写全**：`Command[Literal["node_b", "node_c"]]`。官方 WARNING：这个声明是图渲染所必需的，也告诉 LangGraph `node_a` 能跳到哪些节点。
- **子图里想去父图的节点**：加 `graph=Command.PARENT`（相对当前子图最近的父图）。子图节点更新的 key 如果父、子 schema 里都有，父图那个 key 必须挂 reducer；挂了之后节点里直接返回增量，别再手动往 `state["foo"]` 上拼。
- **工具里也能返回 `Command(update=...)`** 写图状态。此时 `update` 必须包含存消息历史的 key（通常叫 `messages`），且列表里要有一条 `ToolMessage`——LLM 提供方要求带 tool calls 的 AI 消息后面必须跟工具结果消息。工具返回 `Command` 的，优先用官方 prebuilt 的 `ToolNode`，它会把这类对象透传进图状态；自己写工具节点就得自己透传。

三种路由原语一张表分清，官方建图清单的态度是：大多数图只需要节点、边和条件边，路由尽量留在边上。

| | 条件边 | `Command` | `Send` |
|---|---|---|---|
| 写在哪 | 路由函数里 | 节点的返回值里 | 路由函数里 |
| 能不能顺手改 state | 不能 | 能，`update=` | 不能，只带本次调用的输入 |
| 去向数量 | 一个节点名，或节点名列表 | 一个 | 同一节点按条目数发 N 份 |
| 官方定位 | 只做路由时首选 | 一步里既更新又选下一步、恢复中断、工具里写状态 | 条目数运行时才知道的 map-reduce |

**怎么验证**：备两条输入——一条会触发工具调用、一条不会，分别跑图并打印实际走过的节点，看同一个节点的后继真的分了岔。用了 `Command` 的图再画一次：`graph.get_graph().draw_mermaid()` 输出的 Mermaid 里，`node_a` 到 `node_b`、`node_c` 的虚线就是 `Command` 的路由；返回类型注解漏了，这两条线就画不出来。

手造对应物：“有 tool_calls 走工具否则结束”那行 if，从函数体里的一行代码，升格为图上一条显式声明的边。控制流从“藏在代码里”变成“画在图上”，一眼可见。`Command` 则是手造循环里「改完上下文顺便定下一站」的写法——手造时这叫顺手，图里它把路由从边上挪进了节点，所以官方才说只做路由时优先用条件边。

## Send：动态并行分发

**为什么**：条件边已经能“看状态再定去向”，但它有个先天限制——路由函数返回的是**节点名**，被选中的节点收到的仍然是**整份共享状态**，且图的拓扑在编译时就定死了：图上有三个节点，路由就只能在三处挑。可真实任务里最常见的并行形状是：**要处理多少份子任务，跑到那一刻才知道**。官方给的场景定义逐字翻译过来：同一个节点每个条目跑一次、每份带自己的输入、条目数只在运行时确定——这就是 map-reduce（官方也叫它 orchestrator-worker，编排者-工人）。静态条件边返回节点名列表做不到：它能“同时去几个节点”，不能“同一个节点按需来几份、每份喂不同的输入”。两种分发一张表分清：

| | 条件边 return 节点名列表 | 条件边 return Send 列表 |
|---|---|---|
| 分发单位 | 节点（编译期拓扑里已有的） | 节点的**一次调用**（运行时按需生成） |
| 对方收到什么 | 整份共享 State | 你指定的任意 state（可以只是子任务那一小块） |
| 份数 | 固定（写了几个节点就几路） | 动态（列表里几个 Send 就几路） |
| 典型场景 | 固定分工并行（检索、改写同时做） | map-reduce：N 份子任务，N 运行时才知 |

**怎么做**：`from langgraph.types import Send`。第一个参数是目标节点名，第二个参数是这次调用的输入——API 参考特别强调：**Send 携带的 state 可以与图的主 state 不同**，工人节点的 schema 里因此可以有主 state 没有的字段。路由函数返回一个 Send 列表，LangGraph 把这些调用并行跑起来；工人节点往共享 key 上写结果，靠 reducer 合并。官方 map-reduce 完整示例（无模型也能跑）：

```python
# send_map_reduce.py —— 官方 map-reduce 示例：fan-out 并行 + reducer 汇总
import operator
from typing import Annotated, TypedDict

from langgraph.graph import END, START, StateGraph
from langgraph.types import Send


class OverallState(TypedDict):
    topic: str
    subjects: list[str]
    jokes: Annotated[list[str], operator.add]   # 汇总 key：所有工人往这儿写，reducer 负责拼接
    best_selected_joke: str


class JokeState(TypedDict):
    subject: str                                # 工人私有 state：主 State 里没有这个字段


def generate_topics(state: OverallState):
    return {"subjects": ["lions", "elephants", "penguins"]}   # 生产版换成一次真实模型调用


def generate_joke(state: JokeState):
    # 工人收到的是 {"subject": s}，不是整份 OverallState——「来路断、去路通」
    joke_map = {"lions": "狮子笑话", "elephants": "大象笑话", "penguins": "企鹅笑话"}
    return {"jokes": [joke_map[state["subject"]]]}


def continue_to_jokes(state: OverallState):
    # fan-out 的心脏：有几个 subject 就发几路 Send，每路只带自己的 subject
    return [Send("generate_joke", {"subject": s}) for s in state["subjects"]]


def best_joke(state: OverallState):
    return {"best_selected_joke": "penguins"}   # reduce 侧：读汇总后的 jokes 挑一个


builder = StateGraph(OverallState)
builder.add_node("generate_topics", generate_topics)
builder.add_node("generate_joke", generate_joke)
builder.add_node("best_joke", best_joke)
builder.add_edge(START, "generate_topics")
builder.add_conditional_edges("generate_topics", continue_to_jokes, ["generate_joke"])
# 第三个参数是路径列表：把 Send 的目标节点报备给图（渲染与校验用）
builder.add_edge("generate_joke", "best_joke")  # 每路工人干完都汇到 best_joke
builder.add_edge("best_joke", END)
graph = builder.compile()

for chunk in graph.stream({"topic": "animals"}, stream_mode="updates"):
    print(chunk)
```

官方给的输出，换成上面的中文笑话就是：

```text
{'generate_topics': {'subjects': ['lions', 'elephants', 'penguins']}}
{'generate_joke': {'jokes': ['狮子笑话']}}
{'generate_joke': {'jokes': ['大象笑话']}}
{'generate_joke': {'jokes': ['企鹅笑话']}}
{'best_joke': {'best_selected_joke': 'penguins'}}
```

三路 `generate_joke` 的增量挨个吐出，随后 `best_joke` 一个增量；最终 `jokes` 里是三条——reducer 把三路工人的写入拼在了一起。

签名口径（对照 reference.langchain.com，langgraph v1.2.20）：`Send(node, arg, *, timeout=None)`——node 是目标节点名，arg 是这次调用的输入，timeout 为可选的单任务超时策略（数值按硬超时处理；较新版本新增的能力，细节以官方参考为准）。**官方现行口径就是“条件边返回 Send 对象”这一种**，见到别的形状先回官方对表。

三个常见的坑，全都出在「工人不共享 channel」这一条上：

- **工人看不到主 State**。Send 的 arg 就是工人能看到的全部——想用主 State 里的字段（比如 topic），要自己拼进 arg：`Send("generate_joke", {"subject": s, "topic": state["topic"]})`。工人的返回值照常走 reducer 进共享 key：去路通，来路断。
- **多路工人写同一个 key，必须有 reducer**。`jokes` 不挂 `operator.add`，三路并行写入就是上一节说的更新冲突——抛 `InvalidUpdateError`，或结果取决于哪路先落笔，两种都不是你要的。
- **与 recursion_limit 的交互**：并行的 Send 共享同一个超级步，“分发 100 路”只记 1 步、不是 100 步；真正吃步数的是“分发→汇总→再分发”的多轮嵌套。超限抛 `GraphRecursionError`，参数放 config 顶层、不进 `configurable`；默认上限的数字见下一节。

**怎么验证**：把 subjects 换成四项再跑，数 stream 的增量——四路 generate_joke 出齐，best_joke 仍是单份；再把 jokes 的 `Annotated[..., operator.add]` 注解删掉重跑，亲眼看并行写同一个 key 出什么错。两个对照跑完，“动态分发 + reducer 汇总”就不再是文档词，是你验证过的行为。

手造对应物：手造循环里“for item in items: results.append(worker(item))”那行 for——Send 把它搬进图里，并行由框架出，汇总交给 reducer，步数与存档粒度都跟超级步对齐。

## compile 之后才能跑：invoke、stream 与步数上限

**为什么**：图定义完只是一张蓝图，官方要求明确——必须 compile 之后才能 invoke 或 stream。编译会做结构检查（比如有没有孤儿节点），也是挂运行时选项的地方：checkpointer、断点都在这儿接。编译产出可执行对象，底层是 `Pregel` 运行时的实例。两种基础跑法：`invoke` 一口气跑完拿最终状态；`stream` 逐步吐出更新，属于白送的调试与可观测能力。

超级步（super-step）是图执行的计量单位：一个节拍，这一拍里被激活的节点——并行的也算同一拍——各执行一遍，就是一个超级步，后文 recursion_limit 与 checkpointer 说的“每步”都指它。官方运行时页把一步拆成三个阶段，记住它，前面几个坑就都能推出来：

| 阶段 | 干什么 | 对你有何影响 |
|---|---|---|
| Plan | 决定这一拍执行哪些 actor（节点）：第一步选订阅输入通道的，之后选订阅了上一步更新通道的 | 并行节点进同一拍 |
| Execution | 并发执行选中的节点，直到全部完成、或一个失败、或超时 | 这期间通道的更新对节点不可见——并行分支互相看不见 |
| Update | 把这一拍各节点写的值更新进通道 | 合并在这一刻统一发生；没有任何节点入选、或达到最大步数，循环结束 |

底层通道有几种类型，`Annotated` 挂 reducer 的字段对应的是带聚合的那类：

| 通道类型 | 行为 | 典型用途 |
|---|---|---|
| `LastValue` | 默认类型，只存最后一次写入的值，覆盖旧值 | 输入输出值、把数据从一步传到下一步 |
| `Topic` | 发布订阅通道，可去重或累积一次运行中写入的所有值 | 在节点之间传多个值、跨步累积输出 |
| `BinaryOperatorAggregate` | 持久值，每个新更新到来时用二元 operator 并进当前值 | 跨步滚动聚合，如 `BinaryOperatorAggregate(int, operator.add)` 累加 |
| `DeltaChannel` | 只存每步的增量而非完整累积值；`langgraph>=1.2`，**beta** | 写入频繁、体量随线程变大的 channel（如长对话的消息列表） |

`DeltaChannel` 属实验性，三条官方 WARNING 记着：传入的 reducer 必须可结合（分批算与一次算结果相同）；reducer 在**重建**值时运行、不在写入时运行，所以必须是纯函数，`uuid.uuid4()`、`datetime.now()` 这类副作用每次重建都会重跑；已持久化的 channel 别来回改类型，线程一旦用过 `DeltaChannel`，回滚到不支持的版本后那些 checkpoint 就读不出来。

**怎么做**：

```python
graph = builder.compile()  # 不编译就调用，框架直接拦下

result = graph.invoke(inputs, config={"recursion_limit": 50})

for chunk in graph.stream(inputs, stream_mode="updates"):
    print(chunk)
```

接上 checkpointer 时，编译那一步顺便把它挂上：

```python
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.store.memory import InMemoryStore

checkpointer = InMemorySaver()
store = InMemoryStore()

graph = builder.compile(checkpointer=checkpointer, store=store)

result = graph.invoke(
    {"messages": [{"role": "user", "content": "Hi, my name is Bob."}]},
    {"configurable": {"thread_id": "thread-1"}},
)
```

顺带把步数上限一次讲透，这是带循环的图最容易踩的雷：

- `recursion_limit` 限定图**单次执行**最多跑多少个超级步，到顶抛 `GraphRecursionError`。
- 默认值以 2026-11-17 核对官方 graph-api 页的数字为准：1.1.4 起默认 10,007 步，1.0.6–1.1.3 为 10,000 步。本轮复核的页面缓存没覆盖这一小节，数字以官方页为准——旧版这一节写的「1000 步」已作废。
- 它是独立的 config key，**不能**塞进 `configurable` 里——官方特别提醒的坑。`configurable` 是 config 里留给用户自定义参数（线程 id、检索配置这类）的子字典，`config={"configurable": {"recursion_limit": 50}}` 会被当作用户参数无视，正确写法是 `config={"recursion_limit": 50}`。同理的还有上一节的 `max_concurrency`。
- 想在节点里主动感知进度：步数计数器在 `config["metadata"]["langgraph_step"]`（上一版核实口径，本轮资料未覆盖，以官方为准）。
- 临近上限想主动降级而不是等报错：State 里声明 `remaining_steps: RemainingSteps`（`from langgraph.managed import RemainingSteps`，框架每个超级步自动填入剩余步数），节点里读它判断——比如剩不到 3 步就返回兜底结果（同为上一版核实口径）。

**怎么验证**：给一个会循环的图把 `recursion_limit` 压到 2 再 invoke，亲眼看着 `GraphRecursionError` 抛出来；换回默认配置再跑一遍，确认正常收尾。默认上限别硬记——在节点里打印 `config["metadata"]["langgraph_step"]` 看当前第几步，比背数字可靠。

手造对应物：手造循环防死循环的 max_steps 计数器，升级成框架级的 recursion_limit，还附赠当前步数元数据——护栏从自管变成标配。

## Checkpointer：每个超级步的存档点

**为什么**：stream 解决“看得见”，checkpointer 解决“存得下”。官方列了四件非它不可的事：人机协同（人要能随时看状态、改状态，图要能在人处理完后接着跑）、记忆（同一个线程的后续消息带着前文）、time travel（回放历史执行、在任意 checkpoint 分叉出另一条轨迹）、容错（某个超级步里有节点失败，从上一次成功的步接着跑）。

**怎么做**：三个动作。编译时挂 `checkpointer`（上一节的示例）；调用时**必须**在 `configurable` 里带 `thread_id`——检查器拿它当存取 checkpoint 的主键，没有它既存不了状态，也恢复不了中断；持久化分两套，各管一段：

| | Checkpointer | Store |
|---|---|---|
| 存什么 | 图状态快照 | 应用自定义的键值数据 |
| 作用范围 | 单个线程 | 跨线程 |
| 记忆类型 | 短期、线程内的记忆 | 长期、跨线程的记忆 |
| 用来做 | 对话延续、人机协同、time travel、容错 | 用户偏好、事实、共享知识 |
| 怎么访问 | 图 config 里传 `thread_id` | 节点或应用代码里读写条目 |

多数应用两个都上：checkpointer 管当前线程，store 管跨线程的持久信息。用 Agent Server 部署的话，这套持久化由服务端自动接管，不用自己配。

存档粒度立住一个等式：**每个超级步边界一份 checkpoint**。官方拿 `START → node_a → node_b → END` 的两节点图做过算例，跑完恰好 4 份：空的那份（下一步是 `START`）、带用户输入的那份（下一步 `node_a`）、`node_a` 输出后的那份（下一步 `node_b`）、`node_b` 输出后的那份（没有下一步了）——输入落定本身算一步。完整状态快照只在超级步边界提交；超级步内部，每个节点一跑完，它的输出就先写进检查器的 `checkpoint_writes` 表，挂在进行中的 checkpoint 上。这就是 **pending writes**：同一拍里另一个节点失败了，成功节点的写入已经落盘，恢复时不用重跑。time travel 只能从超级步边界的完整 checkpoint 恢复，节点级的写入不算。

一个线程怎么接着跑，看你想干什么，官方给了四种调法：

| 目标 | 调用 | 执行行为 |
|---|---|---|
| 提交新输入 | `graph.invoke(input, config)` | 把输入并进已保存的状态，从入口开始跑 |
| 出错后续跑 | `graph.invoke(None, config)` | 加载最新 checkpoint，重试没完成的工作；别带 `checkpoint_id` |
| 回答一次 `interrupt()` | `graph.invoke(Command(resume=answer), config)` | 把值喂给中断点；被中断的节点从头重跑 |
| 回放历史 | `graph.invoke(None, snapshot.config)` | 用 `get_state_history()` 拿到的快照，重跑该 checkpoint 之后的节点 |

两条配套事实：新输入不会清空线程，它按 state 的 reducer 并进去——想从空状态开始，换一个新的 `thread_id`；最新 checkpoint 里没有未完成的工作时，恢复直接返回已保存的结果，一个节点都不跑。

看状态用 `graph.get_state(config)`，返回一个 `StateSnapshot`；带上 `checkpoint_id` 可以取某一份历史快照：

```python
# 取最新快照
config = {"configurable": {"thread_id": "1"}}
graph.get_state(config)

# 取某一份历史快照
config = {"configurable": {"thread_id": "1", "checkpoint_id": "1ef663ba-28fe-6528-8002-5a559208592c"}}
graph.get_state(config)
```

`StateSnapshot` 的字段一张表：

| 字段 | 类型 | 含义 |
|---|---|---|
| `values` | `dict` | 这份 checkpoint 时的状态 channel 值 |
| `next` | `tuple[str, ...]` | 下一步要执行的节点名；空的 `()` 表示图跑完了 |
| `config` | `dict` | 含 `thread_id`、`checkpoint_ns`、`checkpoint_id` |
| `metadata` | `dict` | 执行元数据：`source`（`"input"`、`"loop"` 或 `"update"`）、`writes`（节点输出）、`step`（超级步计数） |
| `created_at` | `str` | checkpoint 创建时间，ISO 8601 |
| `parent_config` | `dict` 或 `None` | 上一份 checkpoint 的 config；第一份为 `None` |
| `tasks` | `tuple[PregelTask, ...]` | 这一步要执行的任务，各有 `id`、`name`、`error`、`interrupts`，可选 `state`（用 `subgraphs=True` 时的子图快照） |

子图各管各的 checkpoint 命名空间：`checkpoint_ns` 为空字符串属于父图，形如 `"node_name:uuid"` 属于被当作该节点调用的子图，嵌套子图用 `|` 连接。节点里这样取：`config["configurable"]["checkpoint_ns"]`。由此带来一条边界——子图更新状态，父图不会立刻看见；要跨图边界共享数据，走 Store，或者把子图配置成往父图 checkpoint 里写。

停下来问人靠 `interrupt()`，三个前提缺一不可：checkpointer、config 里的 `thread_id`、以及一个 JSON 可序列化的载荷。

```python
from typing_extensions import TypedDict

from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import START, StateGraph
from langgraph.types import Command, interrupt


class State(TypedDict):
    approved: bool


def approval_node(state: State):
    approved = interrupt("Do you approve this action?")   # 停下，等外部输入
    return {"approved": approved}                          # 恢复时 interrupt() 返回人给的值


graph = (
    StateGraph(State)
    .add_node("approval", approval_node)
    .add_edge(START, "approval")
    .compile(checkpointer=InMemorySaver())
)
config = {"configurable": {"thread_id": "1"}}

first = graph.invoke({"approved": False}, config)
print(first["__interrupt__"])                    # 中断载荷在这里

done = graph.invoke(Command(resume=True), config)   # 必须用同一个 thread_id
print(done["approved"])                          # True
```

中断后图会无限期等待，直到你带着响应回来；`Command(resume=...)` 的值成为 `interrupt()` 调用的返回值。需要给前端渲染带类型的表单，给 `interrupt` 传 `response_schema`（Pydantic 模型类、`typing_extensions` 的 `TypedDict` 或 dataclass，要求 `langgraph>=1.2.12`）：恢复值会被校验并转成对应对象，非法输入抛 `pydantic.ValidationError`，用同一个 `thread_id` 重发一次修正后的 `Command(resume=...)` 即可；传 JSON Schema 字典的话官方只透传、不校验。

**踩坑：中断恢复后，节点里的副作用跑了第二遍**

- 症状：`interrupt()` 之前有一行发邮件 / 写库，人批准之后恢复，那行又执行了一次。
- 原因：官方明说——恢复时，被中断的节点从**开头**重新执行，`interrupt` 之前的代码会再跑一遍。
- 解法：把副作用挪到 `interrupt()` 之后，或做成幂等。

**踩坑：把 `Command(update=...)` 当输入续聊**

- 症状：多轮对话时想顺手改点状态，传了 `Command(update=...)`，结果图从上一次的 checkpoint 接着跑，而不是从 `START` 跑新的一轮。
- 原因：官方 WARNING——`Command(resume=...)` 是唯一设计给 `invoke()` / `stream()` / `stream_events()` 当输入的 `Command` 用法，其它参数（`update`、`goto`、`graph`）是给节点函数返回值用的；任何 `Command` 作为输入都是从最新 checkpoint 恢复。
- 解法：开新一轮对话，传普通的输入字典。

**踩坑：`thread_id` 太长、内存检查器丢档、checkpoint 无限涨**

- 症状：`PostgresSaver`（或 `AsyncPostgresSaver`）报数据库错误——`thread_id` 存在定长列里，超长就写不进。解法：`thread_id` 控制在 255 个字符以内，要确定性 ID 就用 UUID 或哈希，官方示例 `str(uuid7())[:255]`（`from langchain_core.utils.uuid import uuid7`）。
- 症状：进程重启后对话全忘——`MemorySaver` 和 `InMemorySaver` 把 checkpoint 放在内存里。解法：生产换持久化检查器，`PostgresSaver`（PostgreSQL，带异步支持）或 `SqliteSaver`（本地文件，适合开发）；`PostgresSaver.from_conn_string("postgresql://...")` 之后记得调 `setup()` 建表。
- 症状：长对话越跑越慢、存储账单往上走——checkpoint 只增不减。解法：定期清理旧 checkpoint 或设保留策略，官方建议加一个定时任务删掉 N 天前的记录。

**怎么验证**：把本节两节点算例抄下来——`InMemorySaver`、`thread_id` 为 `"1"`，跑完后 `graph.get_state(config)`，`values` 应是 `{'foo': 'b', 'bar': ['a', 'b']}`（`bar` 挂了 reducer，两个节点的输出都在），`next` 是空元组，`metadata` 里 `step` 是 2。再跑一遍上面那段 `interrupt` 示例，两行输出对上，存档与恢复就钉死了。多轮会话怎么区分标识、怎么停在节点上问人，是 [09 持久化与人机协同](./09-持久化与人机协同.md) 的正题。

手造对应物：手造方案里“每轮对话结束手动落库”，框架把存档粒度细化到了每个超级步——游戏存档点的框架版。

## 三节点小图：一次用全

概念过完，拼一张三节点小图验收。任务：写初稿（draft）→ 审查（review）→ 按裁决决定重写还是收工。State 的合并、节点增量、固定边、条件边、循环、compile、invoke、stream，一个不落。

```python
from operator import add
from typing import Annotated, TypedDict

from langgraph.graph import END, START, StateGraph


class State(TypedDict):
    draft: str                           # 覆盖：只留当前稿
    reviews: Annotated[list[str], add]   # 追加：审查意见全程留痕
    verdict: str                         # 覆盖：最新裁决


def draft(state: State) -> dict:
    return {"draft": "LangGraph 用图来编排 Agent。", "verdict": ""}


def review(state: State) -> dict:
    if "状态机" in state["draft"]:
        return {"verdict": "pass", "reviews": ["审查：过关。"]}
    return {"verdict": "retry", "reviews": ["审查：没点破状态机本质，打回。"]}


def rewrite(state: State) -> dict:
    return {"draft": state["draft"] + "它本质是一台状态机。"}


def route(state: State) -> str:
    return "rewrite" if state["verdict"] == "retry" else "finish"


builder = StateGraph(State)
builder.add_node("draft", draft)
builder.add_node("review", review)
builder.add_node("rewrite", rewrite)

builder.add_edge(START, "draft")
builder.add_edge("draft", "review")      # 固定边：写完必审
builder.add_conditional_edges(           # 条件边：裁决定去向
    "review", route, {"rewrite": "rewrite", "finish": END},
)
builder.add_edge("rewrite", "review")    # 重写完再审，成环

graph = builder.compile()

for chunk in graph.stream({"draft": ""}, stream_mode="updates"):
    print(chunk)                         # 每个超级步吐一个 {节点名: 增量}

result = graph.invoke({"draft": ""})
print(result["draft"])                   # LangGraph 用图来编排 Agent。它本质是一台状态机。
print(result["reviews"])                 # ['审查：没点破状态机本质，打回。', '审查：过关。']
```

`stream` 的预期输出：

```text
{'draft': {'draft': 'LangGraph 用图来编排 Agent。', 'verdict': ''}}
{'review': {'verdict': 'retry', 'reviews': ['审查：没点破状态机本质，打回。']}}
{'rewrite': {'draft': 'LangGraph 用图来编排 Agent。它本质是一台状态机。'}}
{'review': {'verdict': 'pass', 'reviews': ['审查：过关。']}}
```

路径是 draft → review（打回）→ rewrite → review（过关）→ END，节点一共跑了四拍——对着上面四个 chunk 数一遍，draft、review、rewrite、review 各算一拍，这个计量单位就钉死了；`reviews` 留下两条意见（追加），`draft` 与 `verdict` 只保留最终值（覆盖），两种合并一次看全。想顺手验证存档，把 `builder.compile()` 换成 `builder.compile(checkpointer=InMemorySaver())`、调用时带上 `thread_id`，再数 `graph.get_state_history()` 里的快照——按上一节的算例，四拍节点之外还要多出入口那份空存档和输入落定的那一份。

![图：三节点 StateGraph 全景——State 居中合并增量，固定边实线成链，条件边虚线定去向](../assets/langgraph-state.png)

图解：State 坐在正中当唯一真相源，三个节点只往它并增量——draft/verdict 走覆盖、reviews 走追加。实线是固定边：写完必审、重写完再审（成环）；虚线是条件边：review 之后路由函数看 verdict 说话，retry 打回 rewrite，finish 直达 END。

各概念在 demo 里的落位：

| 概念 | 落在哪 |
|---|---|
| 覆盖合并 | `draft`、`verdict` |
| 追加合并 | `reviews` 挂 `operator.add` |
| 节点增量 | 三个节点都只返回改动的字段 |
| 固定边 | START→draft→review，rewrite→review 成环 |
| 条件边 | review 之后的 route 加映射字典 |
| compile / invoke / stream | 末尾三段 |

往下一步走：把 review 节点换成一次真实的模型调用、route 改成解析模型输出，这张图就是 [07 用 LangGraph 造 Agent](./07-用LangGraph造Agent.md) 的雏形——工具循环不过是往图上再加一个 tools 节点和一条条件边。

## 关联篇目

- [07 用 LangGraph 造 Agent](./07-用LangGraph造Agent.md)：图上的工具循环。
- [08 多 Agent 编排](./08-多Agent编排.md)：子图、`Command.PARENT` 与多图协作的主场。
- [09 持久化与人机协同](./09-持久化与人机协同.md)：checkpointer、interrupt、time travel 的深水区。
- [14 流式与前端集成](./14-流式与前端集成.md)：`stream_events` 各路输出怎么接到前端。

## 参考来源

- LangGraph · Graph API overview：https://docs.langchain.com/oss/python/langgraph/graph-api （2026-11-24 复核）
- LangGraph · Define and update state：https://docs.langchain.com/oss/python/langgraph/graph-api-state （2026-11-24 复核）
- LangGraph · Configure nodes：https://docs.langchain.com/oss/python/langgraph/graph-api-nodes （2026-11-24 复核）
- LangGraph · Build sequences, branches, and loops：https://docs.langchain.com/oss/python/langgraph/graph-api-control-flow （2026-11-24 复核）
- LangGraph · Build checklist for the Graph API：https://docs.langchain.com/oss/python/langgraph/use-graph-api （2026-11-24 复核）
- LangGraph · Use Send and Command：https://docs.langchain.com/oss/python/langgraph/graph-api-send-command （2026-11-24 复核）
- LangGraph · Checkpointers：https://docs.langchain.com/oss/python/langgraph/checkpointers （2026-11-24 复核）
- LangGraph · Interrupts：https://docs.langchain.com/oss/python/langgraph/interrupts （2026-11-24 复核）
- LangGraph · Persistence：https://docs.langchain.com/oss/python/langgraph/persistence （2026-11-24 复核）
- LangGraph · LangGraph runtime：https://docs.langchain.com/oss/python/langgraph/pregel （2026-11-24 复核）
- LangGraph · Fault tolerance：https://docs.langchain.com/oss/python/langgraph/fault-tolerance （官方页，本轮未展开，重试与超时的完整规则见此）
- StateGraph · add_node API 参考：https://reference.langchain.com/python/langgraph/graph/state/StateGraph/add_node （2026-11-24 复核链接）
- LangGraph · Workflows and agents：https://docs.langchain.com/oss/python/langgraph/workflows-agents （2026-11-17 核实，本轮资料未覆盖）
- Send API 参考：https://reference.langchain.com/python/langgraph/types/Send （2026-11-17 核实，v1.2.20，本轮资料未覆盖）
- LangChain 文档：https://python.langchain.com
- LangGraph GitHub：https://github.com/langchain-ai/langgraph

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
