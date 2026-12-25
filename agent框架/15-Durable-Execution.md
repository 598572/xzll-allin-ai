# Durable Execution：用 LangGraph 把长流程做成崩溃可恢复、副作用不重复

> 对照 LangGraph 官方文档 Persistence（https://docs.langchain.com/oss/python/langgraph/persistence）、Fault tolerance（https://docs.langchain.com/oss/python/langgraph/fault-tolerance）、Interrupts（https://docs.langchain.com/oss/python/langgraph/interrupts）核实，核实日期 **2026-11-24**；版本以官方为准。

官方的 `durable-execution` 地址现在返回的就是 Persistence 页的内容，所以这篇的依据是 Persistence、Fault tolerance、Interrupts 三页。

## 先说结论

- 挂上 checkpointer 不等于持久执行。checkpoint 只在 super-step 边界保存图状态；节点里的支付、邮件、写库都在边界之外，进程一崩会再来一遍。
- LangGraph 把持久执行拆成几个能组合的件：重试 `retry_policy`、超时 `timeout`、错误处理 `error_handler`、暂停 `interrupt()`、协作式停机 `RunControl`。顺序是固定的：节点抛异常后先看重试，重试耗尽才轮到错误处理。
- 副作用不重复只有两条路：幂等键从已经持久的状态推导，或者先把键单独写进 checkpoint。这件事框架不替你做。
- 恢复的最小单位是节点，节点从头重跑。`interrupt()` 之前的代码每次恢复都会再执行一遍。
- 两处资料没有覆盖，先说清楚：本轮核实的官方页面里，没有与通用持久执行引擎集成的说明，也没有独立的 sleep / timer 原语。这两块本文不写 API，只用已有机制推导做法，并标了出来。

## 1. 普通 checkpoint 为什么不等于持久执行

拿一个下单图举例：`扣库存 → 调支付 → 发通知`。`compile()` 时挂上 checkpointer，很多人到这一步就认为流程已经「持久」了。拆开看，差在三处。

### 1.1 checkpoint 记的是什么

官方的定义很窄：checkpointer 把一个线程的图状态按 checkpoint 存下来，用来做对话续接、人机回路、时间旅行、容错。它有两个硬约束：

- 写入时机是 super-step 边界，不是函数中间。
- 节点失败的那次尝试对图的写入会被丢弃。

所以 checkpoint 回答的是「上一轮结束时图长什么样」，不回答「这一轮做到哪一步了」。

### 1.2 崩溃后从哪恢复

从最后一次提交的 checkpoint 恢复，然后把出事的节点**从头**再跑一遍。不是从崩掉的那一行接着跑。

- 恢复粒度是节点，不是语句。
- 节点里跑到一半的局部变量、处理了一半的批次，回到初始状态。
- 重试、`interrupt()` 恢复、崩溃后恢复，用的是同一套重执行模型。
- `interrupt()` 不是停在原地等。它靠抛一个特殊异常让运行时暂停；恢复时整个节点重新开始，`interrupt()` 之前的代码再跑一遍，`Command(resume=...)` 里的值成为那次 `interrupt()` 调用的返回值。

推论：失败点或 `interrupt()` 之前的 LLM 调用，重跑时会再花一遍 token。想省这笔钱，就把 LLM 调用和副作用拆到不同节点。

### 1.3 副作用会不会重复

会。官方给的时序：

```text
attempt 1:  node starts -> call payment API -> payment succeeds -> process crashes
attempt 2:  node starts -> call payment API -> payment succeeds again
```

节点执行是 at-least-once。图内写入有 checkpoint 兜底，图外写入（支付、邮件、写外部系统）在边界之外。要它们不重复，只能靠应用代码写成幂等。

### 1.4 差在哪

| 维度 | 只挂 checkpointer | 持久执行 |
|---|---|---|
| 图状态 | super-step 边界落盘 | 相同 |
| 节点失败 | 异常上抛，这次运行结束 | 按异常类型重试；超时取消；重试耗尽后补偿 |
| 副作用 | 可能重复 | 幂等键去重 |
| 等人、等外部条件 | 没有手段 | `interrupt()` 无限期暂停，`Command(resume=...)` 恢复 |
| 进程要下线 | 运行丢失 | 协作式 drain，在 super-step 边界停下并存可恢复的 checkpoint |
| 恢复粒度 | 节点 | 节点；节点内想更细，把单元包成 task |

最后一行的 task 是官方 graph-api 页里的机制（Using tasks in nodes），作用是让恢复能跳过节点内已经完成的单元。本文资料没有展开它的 API，用法以官方为准。

## 2. LangGraph 持久执行的模型

### 2.1 两套持久化系统

LangGraph 有两套互补的持久化系统，别混用。

| | Checkpointer | Store |
|---|---|---|
| 持久化什么 | 图状态快照 | 应用自定义的键值数据 |
| 作用域 | 单个线程 | 跨线程 |
| 记忆类型 | 短期、线程内 | 长期、跨线程 |
| 用途 | 对话续接、人机回路、时间旅行、容错 | 用户偏好、事实、共享知识 |
| 访问方式 | 在图 config 里传 `thread_id` | 在节点或应用代码里读写 |

多数应用两个都用：checkpointer 跟当前线程，store 跟跨线程要长期保留的信息。两行代码同时挂上：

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

这篇只讲 checkpointer 这一侧，它决定崩溃后从哪恢复。两套系统的基础用法在 `./09-持久化与人机协同.md`，这里不重复。

### 2.2 步骤化：节点是重跑的单位

把上面的约束落到设计上，是三条：

1. **一个节点只做一类事。** 要么算状态，要么调外部，要么等人。混在一起，重跑时就要为每一种副作用操心。
2. **副作用放在 `interrupt()` 之后，或者拆到单独节点。** 审批节点只负责暂停和拿决定，发通知放到下一个节点。
3. **需要在中途落盘的东西，变成图的输出。** 节点函数的返回值才进 checkpoint，函数内的局部状态不进。

第 3 条有个直接后果：在节点里生成一个幂等键，然后立刻去调支付，这个键在节点返回之前并没有落盘。进程在返回前崩了，重试时键已经不在了。2.4 节给解法。

### 2.3 暂停与恢复：`thread_id` 是游标

`interrupt()` 的运转过程，官方拆成五步：

1. 图在调用 `interrupt()` 的位置挂起。
2. checkpointer 保存当前图状态。生产环境要用持久化的 checkpointer。
3. 你传给 `interrupt()` 的值返回给调用方：用事件流 `graph.stream_events(..., version="v3")` 时在 `stream.interrupts` 上；用默认的 `invoke()` 时在结果的 `__interrupt__` 下。值可以是任何能 JSON 序列化的内容。
4. 图无限期等待。
5. 你用 `Command(resume=...)` 再次调用图，这个值回到节点里，成为那次 `interrupt()` 调用的返回值。

用 `interrupt()` 需要三样东西：一个 checkpointer；config 里的 `thread_id`；在要停的地方调用 `interrupt()`，载荷必须能 JSON 序列化。

`thread_id` 就是你手里的游标。复用它，恢复的是同一个 checkpoint；换一个新值，开的是一个空状态的新线程。恢复时的要点：

- 必须用暂停时的同一个 `thread_id`。
- `Command(resume=...)` 的值成为 `interrupt()` 的返回值。
- 节点从 `interrupt()` 所在节点的开头重新开始，之前的代码再跑一遍。
- 恢复值可以是任何能 JSON 序列化的内容；指定了 `response_schema` 时要过校验。

一个容易写错的地方：`Command(resume=...)` 是唯一应该作为输入传给 `invoke()` / `stream()` / `stream_events()` 的 `Command` 用法。`update`、`goto`、`graph` 这几个参数是给节点函数返回值用的。多轮对话要继续，传普通的输入字典，不要传 `Command(update=...)`。

### 2.4 幂等：框架不替你做

重试和恢复都会把节点从头再跑一遍，所以节点里的副作用必须自己保证不重复。官方的要求有两条：

1. **键能从持久状态复现。** 重试或在新进程里恢复，都能重建出同一个键。
2. **外部服务认这个键。** 依赖之前先查服务方的文档。

有稳定业务标识时，直接推导：

```python
def charge_customer(state: State) -> dict:
    # 同一个订单，重试和恢复时永远得到同一个键
    idempotency_key = f"charge:{state['order_id']}"

    provider.charge(
        customer_id=state["customer_id"],
        amount=state["amount"],
        idempotency_key=idempotency_key,
    )

    # 只用于观测。重试不能依赖这个返回值。
    return {"last_payment_key": idempotency_key, "charged": True}
```

没有业务标识时，把生成的键单独放一个节点，让它先落进 checkpoint：

```python
import uuid

def reserve_key(state: State) -> dict:
    # 单独一个节点：外部调用之前，键已经进了 checkpoint
    return {"payment_key": state.get("payment_key") or str(uuid.uuid4())}

def charge_customer(state: State) -> dict:
    provider.charge(..., idempotency_key=state["payment_key"])
    return {"charged": True}
```

这个写法要跨进程崩溃仍然有效，中间那个 checkpoint 必须是持久的，官方要求这里用 sync durability（见 3.4 节）。

反例要记住，因为它看起来没问题：

```text
attempt 1:  node starts -> generate key K1 -> charge succeeds -> process dies before returning
attempt 2:  node starts -> state has no key -> generate key K2 -> charge runs again
```

节点没返回，`K1` 就没进 checkpoint。重试从上一次提交的状态开始，生成了另一个键。

还有一种情况靠幂等键消除不了：服务方已经提交，确认信号丢了。这时本地没有记录，但副作用可能已经发生。官方的要求是把「本地没记录」当作**未知**，不是当作「没发生」；先向服务方查这次操作的状态，再决定补偿还是继续。对于在 API 层面做不成幂等的副作用，把它们移出可重试的节点，比如放到重试耗尽后的 error handler 里执行，或者交给一个按任务 ID 去重的独立 worker。

### 2.5 计时器与休眠：资料里没有专用原语

任务书里列了「计时器与休眠」。本轮核实的三页官方文档里，没有 sleep、timer、定时唤醒一类的独立原语。本文不编 API。能确定的是下面两件事，做法由它们推导：

- `interrupt()` 之后，图**无限期**等待，直到你 resume。
- `thread_id` 是游标，恢复只需要同一个 `thread_id` 加一次 `Command(resume=...)` 或 `invoke(None, config)`。

所以「睡 24 小时再继续」在 LangGraph 里的形态是：在一个节点里 `interrupt()` 停下，把要醒来的时间写进载荷；外部的调度器（cron、定时任务平台）到点后用同一个 `thread_id` resume。等待期间图的状态在 checkpoint 里，不需要进程一直活着（推导）；代价是「什么时候醒」落到了图外面。协作式停机之后的恢复（第 8 节）是同一个道理。

节点上的 `timeout` 不是计时器。它是单次尝试的上限，到点抛 `NodeTimeoutError`，见第 5 节。

## 3. 配置要求

### 3.1 选 checkpointer

| Checkpointer | 存在哪 | 进程重启后 | 用在哪 |
|---|---|---|---|
| `InMemorySaver`、`MemorySaver` | 内存 | 全部丢失 | 本地试验 |
| `SqliteSaver` | 本地文件 | 保留 | 开发环境 |
| `PostgresSaver`、`AsyncPostgresSaver` | PostgreSQL，支持异步 | 保留 | 生产 |

`interrupt()`、静态断点都要 checkpointer 才能用。只挂内存版，暂停状态活不过一次重启。

SQLite：

```python
import sqlite3
from langgraph.checkpoint.sqlite import SqliteSaver

checkpointer = SqliteSaver(sqlite3.connect("tool-approval.db", check_same_thread=False))
graph = builder.compile(checkpointer=checkpointer)
```

PostgreSQL：

```python
from langgraph.checkpoint.postgres import PostgresSaver

checkpointer = PostgresSaver.from_conn_string("postgresql://...")
checkpointer.setup()  # 建表并带索引
```

### 3.2 `thread_id`

- 每次调用都要带：`config = {"configurable": {"thread_id": "..."}}`。
- `PostgresSaver`（含 `AsyncPostgresSaver`）的 `thread_id` 存在定长列里，超了会报数据库错误。官方要求控制在 255 个字符以内；需要确定性的 ID 就用 UUID 或哈希：

```python
from langchain_core.utils.uuid import uuid7
config = {"configurable": {"thread_id": str(uuid7())[:255]}}
```

### 3.3 版本门槛

| 能力 | 版本要求 |
|---|---|
| 节点级超时 | `langgraph>=1.2` |
| 节点级 `error_handler` | `langgraph>=1.2` |
| 图级默认 `set_node_defaults` | `langgraph>=1.2` |
| 协作式停机 `RunControl` | `langgraph>=1.2` |
| `interrupt()` 的 `response_schema` | `langgraph>=1.2.12` |

### 3.4 durability 模式

资料里只给了一个结论：2.4 节「把键单独放一个节点」的写法，要在跨进程崩溃时成立，中间那个 checkpoint 必须是 sync durability。各档模式的名字、取值和对应的配置写法在官方 checkpointers 页的 durability modes 一节，本文资料没有覆盖，以官方为准。

### 3.5 用 Agent Server 时

官方说明：用 Agent Server 时不需要自己实现或配置 checkpointer、store，持久化基础设施由服务端处理。部署那一侧见 `./17-Agent-Server部署.md`。这篇讲的是自己 `compile()`、自己管 checkpointer 的情况。

## 4. 重试：`RetryPolicy`

节点失败有三个来源：外部 API 慢、网络瞬时错误、没处理的异常。LangGraph 给三个能组合的机制：重试、超时、错误处理。

### 4.1 参数全表

`retry_policy=` 加在 `add_node` 上：

```python
from langgraph.types import RetryPolicy

builder.add_node("call_api", call_api, retry_policy=RetryPolicy(max_attempts=3))
```

| 参数 | 类型 | 默认值 | 含义 | 何时改 |
|---|---|---|---|---|
| `max_attempts` | `int` | `3` | 最大尝试次数，含第一次 | 外部服务恢复慢时调大 |
| `initial_interval` | `float` | `0.5` | 第一次重试前等待的秒数 | 想给对端更多恢复时间 |
| `backoff_factor` | `float` | `2.0` | 每次重试后间隔的倍率 | 想让间隔涨得慢一点 |
| `max_interval` | `float` | `128.0` | 两次重试之间的最大秒数 | 想缩短最坏等待 |
| `jitter` | `bool` | `True` | 给间隔加随机抖动 | 大量节点同时重试时保持开启 |
| `retry_on` | 异常类型、异常类型序列或 `Callable[[Exception], bool]` | `default_retry_on` | 哪些异常重试，或返回 `True` 表示可重试的函数 | 默认不重试你要重试的异常时 |

按默认值推算（不计 jitter）：间隔依次是 0.5、1、2、4 秒……第 9 次重试触顶 128 秒。默认 `max_attempts=3` 最多等两轮，0.5 秒加 1 秒。

### 4.2 默认重试什么

默认的 `retry_on` 是 `default_retry_on`：**任何**异常都重试，除了下面这些及其子类。

- `ValueError`
- `TypeError`
- `ArithmeticError`
- `ImportError`
- `LookupError`
- `NameError`
- `SyntaxError`
- `RuntimeError`
- `ReferenceError`
- `StopIteration`
- `StopAsyncIteration`
- `OSError`

两条补充：来自 `requests`、`httpx` 这类常见 HTTP 库的异常，只对 5xx 状态码重试；`NodeTimeoutError` 默认可重试。

这张排除表直接决定你怎么写代码：`ConnectionError` 是 `OSError` 的子类，默认**不重试**；官方示例里抛的 `RuntimeError("payment timeout")` 也在排除表里。连接抖动想自动重试，必须自己写 `retry_on`。

### 4.3 自定义重试条件

`retry_on` 可以传异常类型、异常类型序列或一个函数。想保留默认行为再补充，就导入 `default_retry_on`：

```python
from langgraph.types import RetryPolicy, default_retry_on

def custom_retry_on(exc: BaseException) -> bool:
    if isinstance(exc, MyCustomError):
        return False
    return default_retry_on(exc)

builder.add_node(
    "call_api",
    call_api,
    retry_policy=RetryPolicy(max_attempts=3, retry_on=custom_retry_on),
)
```

换成 `retry_on=ConnectionError` 这种写法时注意：默认判断被整体替换。`NodeTimeoutError` 默认可重试这件事不再成立，超时之后会直接进 error handler。两者都要重试，就写成 `isinstance(exc, ConnectionError) or default_retry_on(exc)`。9.2 节的完整示例用的是这个写法。

### 4.4 在节点里读重试状态

节点可以通过 `runtime` 参数拿到 `execution_info`，按第几次尝试切换行为：

```python
from langgraph.graph import StateGraph, START, END
from langgraph.runtime import Runtime
from langgraph.types import RetryPolicy
from typing_extensions import TypedDict

class State(TypedDict):
    result: str

def my_node(state: State, runtime: Runtime) -> State:
    if runtime.execution_info.node_attempt > 1:
        return {"result": call_fallback_api()}
    return {"result": call_primary_api()}

builder = StateGraph(State)
builder.add_node("my_node", my_node, retry_policy=RetryPolicy(max_attempts=3))
builder.add_edge(START, "my_node")
builder.add_edge("my_node", END)
```

| 属性 | 类型 | 含义 |
|---|---|---|
| `node_attempt` | `int` | 当前是第几次尝试，从 1 开始。第一次是 `1`，第一次重试是 `2` |
| `node_first_attempt_time` | `float` 或 `None` | 第一次尝试开始的 Unix 时间戳。重试之间不变 |
| `thread_id` | `str` 或 `None` | 当前执行的线程 ID。没有 checkpointer 时为 `None` |
| `run_id` | `str` 或 `None` | 当前执行的运行 ID。config 里没给时为 `None` |
| `checkpoint_id` | `str` | 当前执行的 checkpoint ID |
| `task_id` | `str` | 当前执行的任务 ID |

`execution_info` 在没配重试策略时也能用，`node_attempt` 默认是 `1`。

## 5. 超时：`TimeoutPolicy`

需要 `langgraph>=1.2`。`add_node` 的 `timeout=` 限制单次节点尝试最长跑多久，可以传数字（秒）、`timedelta` 或 `TimeoutPolicy`：

```python
from datetime import timedelta
from langgraph.types import TimeoutPolicy

# 简单的墙钟上限
builder.add_node("call_model", call_model, timeout=60)
builder.add_node("call_model", call_model, timeout=timedelta(minutes=2))

# 运行时限和空闲时限分开
builder.add_node(
    "call_model",
    call_model,
    timeout=TimeoutPolicy(run_timeout=120, idle_timeout=30),
)
```

**节点超时只对 async 节点生效。** 同步节点带 `timeout` 会在编译期被拒绝。阻塞 I/O 要包进 async 节点里的 `asyncio.to_thread`。

### 5.1 两种超时

| | `run_timeout` | `idle_timeout` |
|---|---|---|
| 含义 | 单次尝试的墙钟硬上限 | 没有可观测进展的时长上限 |
| 计时 | 不刷新，节点再活跃也不延 | 每出现一个进度信号就重置 |
| 适合 | 给整个节点封顶 | 流式长任务：只要还在出 token 就不断 |
| 到点 | 抛 `NodeTimeoutError`，清掉这次尝试的写入，交给重试策略 | 同左 |

两个可以同时设，谁先到谁取消这次尝试。

### 5.2 进度信号与心跳

默认 `refresh_on="auto"`，下面任何一件事都会重置空闲时钟：

- 通过 `CONFIG_KEY_SEND` 写状态
- 有流式输出（yield 出来的 async stream chunk）
- 调度子任务
- 调用 runtime 的 stream-writer
- 节点或其后代产生的任何 LangChain callback 事件（LLM token、工具调用、chain 开始与结束等）

`refresh_on="heartbeat"` 把刷新来源收窄到显式的 `runtime.heartbeat()`。子调用很啰嗦、你想要严格的空闲定义时用它：

```python
from langgraph.graph import StateGraph, START, END
from langgraph.runtime import Runtime
from langgraph.types import TimeoutPolicy
from typing_extensions import TypedDict

class State(TypedDict):
    result: str

async def long_running_node(state: State, runtime: Runtime) -> State:
    for batch in fetch_batches():
        process(batch)
        runtime.heartbeat()
    return {"result": "done"}

builder = StateGraph(State)
builder.add_node(
    "long_running_node",
    long_running_node,
    timeout=TimeoutPolicy(idle_timeout=30, refresh_on="heartbeat"),
)
builder.add_edge(START, "long_running_node")
builder.add_edge("long_running_node", END)
```

`runtime.heartbeat()` 在没有空闲计时的尝试里是空操作，可以无条件调用。

### 5.3 `NodeTimeoutError`

超时触发时抛 `NodeTimeoutError`，带五个字段：

| 属性 | 类型 | 含义 |
|---|---|---|
| `node` | `str` | 超时的节点名 |
| `elapsed` | `float` | 超时触发前经过的秒数 |
| `kind` | `"idle"` 或 `"run"` | 哪一种超时触发了 |
| `idle_timeout` | `float` 或 `None` | 配置的空闲时限（秒） |
| `run_timeout` | `float` 或 `None` | 配置的运行时限（秒） |

它默认可重试，和重试策略一起用不需要额外配置：每次新尝试重置计时，超时尝试的写入在下一次重试前清掉。

```python
from langgraph.types import RetryPolicy, TimeoutPolicy

builder.add_node(
    "call_model",
    call_model,
    timeout=TimeoutPolicy(idle_timeout=30),
    retry_policy=RetryPolicy(max_attempts=3),
)
```

### 5.4 用 `Send` 动态覆盖超时

map-reduce 这类用 `Send` 动态派发的场景，可以在 `Send` 上直接传 `timeout`，覆盖目标节点在 `add_node` 时设的静态值：

```python
from langgraph.types import Send, TimeoutPolicy

def fan_out(state: OverallState):
    return [
        Send("process_item", {"item": item}, timeout=TimeoutPolicy(idle_timeout=15))
        for item in state["items"]
    ]
```

`Send` 上不传，就用目标节点的静态超时。节点上设一个默认值，个别调用再收紧，是这样实现的。

## 6. 错误处理与补偿：`error_handler`

需要 `langgraph>=1.2`。

### 6.1 三个机制怎么排

节点一次尝试抛出任何异常（包括超时抛的 `NodeTimeoutError`）之后：

1. 重试策略判断要不要重试。要重试，节点从头再跑。
2. 重试耗尽，或者压根没配重试策略，才运行 error handler。
3. 没配 error handler，异常上抛。

```text
尝试开始 → 运行节点 ─成功→ 继续图
                 └任何异常→ 重试策略匹配？─是且还有次数→ 运行节点
                                      └否→ 有 error handler？─是→ 用 NodeError 调用 handler → 更新状态 + Command 改道
                                                              └否→ 异常上抛
```

重试策略和 error handler 是解耦的：什么时候重试、什么时候补偿，分开配。

### 6.2 `NodeError`

handler 通过 `error: NodeError` 参数拿到失败上下文，按类型注解注入，和 `runtime: Runtime` 一个路数。`NodeError` 是 frozen dataclass，两个字段：

| 属性 | 类型 | 含义 |
|---|---|---|
| `node` | `str` | 失败的节点名 |
| `error` | `BaseException` | 节点抛出的异常 |

`error: NodeError` 是可选参数。不需要失败上下文的 handler 可以只写 `(state)` 或 `(state, runtime)`。需要 `thread_id` 这类配置时，可以再加一个 `RunnableConfig` 作为第三个参数：

```python
from langchain_core.runnables import RunnableConfig

def mark_process_failed(state: State, error: NodeError, config: RunnableConfig) -> State:
    thread_id = config["configurable"].get("thread_id")
    return {"status": f"failed on thread {thread_id}: {error.error}"}
```

### 6.3 用 `Command` 改道

handler 收到当前状态，可以更新状态，也可以用 `Command` 跳到另一个节点。Saga 式的补偿靠这个：

```python
from langgraph.errors import NodeError
from langgraph.types import Command, RetryPolicy
from langgraph.graph import StateGraph, START
from typing_extensions import TypedDict

class State(TypedDict):
    status: str

def reserve_inventory(state: State) -> State:
    return {"status": "reserved"}

def charge_payment(state: State) -> State:
    raise RuntimeError("payment timeout")

def payment_error_handler(state: State, error: NodeError) -> Command:
    return Command(
        update={"status": f"compensated_after_{error.node}: {error.error}"},
        goto="finalize",
    )

def finalize(state: State) -> State:
    return state

graph = (
    StateGraph(State)
    .add_node("reserve_inventory", reserve_inventory)
    .add_node(
        "charge_payment",
        charge_payment,
        retry_policy=RetryPolicy(max_attempts=3, retry_on=ConnectionError),
        error_handler=payment_error_handler,
    )
    .add_node("finalize", finalize)
    .add_edge(START, "reserve_inventory")
    .add_edge("reserve_inventory", "charge_payment")
    .compile()
)
```

`charge_payment` 只对 `ConnectionError` 重试，最多 3 次。重试耗尽，或者异常根本不是 `ConnectionError`（这里是 `RuntimeError`），handler 接手：更新状态，跳到 `finalize`，图不会整体失败。

### 6.4 四个边界

- **失败来源会进 checkpoint。** 节点失败之后、handler 跑完之前图被中断或进程崩溃，从 checkpoint 恢复时 handler 看到的是同一份 `NodeError` 上下文。
- **`interrupt()` 不走 error handler。** 节点里抛出的 `interrupt()` 走的是 `GraphBubbleUp` 机制，绕过重试策略和 error handler，图照常暂停。
- **子图的异常会冒到父节点。** 节点包了一个子图，子图抛出未处理异常，父节点如果有 error handler，handler 拿到的 `error.error` 就是子图那个异常。
- **handler 自己抛异常，照常上抛**，等同于这个节点没有 handler。

### 6.5 恢复策略一览

谁来修，决定用哪个机制：

| 错误类型 | 谁来修 | 机制 |
|---|---|---|
| 瞬时错误 | 系统 | 节点上的重试策略 |
| 重试后仍可恢复的失败 | 开发者 | `error_handler`（Saga / 补偿） |
| LLM 能自己改正的错误 | LLM | 把错误写进状态，用 `Command` 路由回 agent |
| 用户能修的错误 | 人 | 用 `interrupt()` 暂停 |
| 意料之外的错误 | 开发者 | 让异常上抛，让这次运行失败 |

LLM 能改正的错误，在节点里自己处理，不用 `error_handler`：

```python
from typing import Literal
from langgraph.types import Command
from typing_extensions import TypedDict

class ToolError(Exception):
    """工具调用失败，且模型能改正。"""

class State(TypedDict):
    tool_call: str
    tool_result: str | None

def run_tool(tool_call: str) -> str:
    if tool_call == "bad":
        raise ToolError("invalid args")
    return f"ok:{tool_call}"

def execute_tool(state: State) -> Command[Literal["agent", "execute_tool"]]:
    try:
        result = run_tool(state["tool_call"])
        return Command(update={"tool_result": result}, goto="agent")
    except ToolError as e:
        # 让模型看到哪里错了，再试一次
        return Command(
            update={"tool_result": f"Tool error: {e}"},
            goto="agent",
        )
```

这是应用层的控制流，不是 `error_handler`。节点处理一个已知的失败模式，让这次运行继续。

处理不了的失败就别接。没有匹配的重试策略或 error handler，异常上抛，这次运行失败，你去修 bug。到处写 `except Exception` 会把这个信号吞掉，还会吞掉 `interrupt()`（见 10.6 节）。

## 7. 图级默认：`set_node_defaults`

需要 `langgraph>=1.2`。同一段 `retry_policy=`、`error_handler=`、`timeout=`、`cache_policy=` 不用在每个 `add_node` 上重复，用 `set_node_defaults` 设一次：

```python
from langgraph.errors import NodeError
from langgraph.types import RetryPolicy, TimeoutPolicy
from langgraph.graph import StateGraph, START
from typing_extensions import TypedDict

class State(TypedDict):
    status: str

def default_error_handler(state: State, error: NodeError) -> State:
    return {"status": f"handled: {error.error}"}

graph = (
    StateGraph(State)
    .set_node_defaults(
        retry_policy=RetryPolicy(max_attempts=3),
        error_handler=default_error_handler,
        timeout=TimeoutPolicy(run_timeout=30),
    )
    .add_node("step_a", step_a)
    .add_node("step_b", step_b)
    .add_edge(START, "step_a")
    .compile()
)
```

**优先级**：直接写在 `add_node()` 上的值永远覆盖默认值。默认值在 `compile()` 时解析，`set_node_defaults()` 放在 `add_node()` 前面或后面都行。

```python
graph = (
    StateGraph(State)
    .set_node_defaults(error_handler=default_error_handler)
    .add_node("step_a", step_a)                                      # 用 default_error_handler
    .add_node("step_b", step_b, error_handler=custom_error_handler)  # 用 custom_error_handler
    .add_edge(START, "step_a")
    .compile()
)
```

默认 error handler 最值钱的场景：每次图运行对应一个外部流程（比如一条后台任务记录），任何节点失败都应该把那条记录标成失败。一个默认 handler 兜底，需要特殊补偿的节点再单独覆盖：

```python
from langgraph.errors import NodeError
from langgraph.graph import StateGraph, START
from langgraph.types import Command, RetryPolicy
from typing_extensions import TypedDict

class State(TypedDict):
    process_id: str
    status: str

def fetch_data(state: State) -> State:
    return {"status": "fetched"}

def charge_payment(state: State) -> State:
    raise RuntimeError("payment timeout")

def finalize(state: State) -> State:
    return state

def mark_process_failed(state: State, error: NodeError) -> State:
    # 把失败写到按 process_id 索引的外部流程记录上
    return {"status": f"failed at {error.node}: {error.error}"}

def refund_payment(state: State, error: NodeError) -> Command:
    return Command(
        update={"status": f"compensated after {error.node}"},
        goto="finalize",
    )

graph = (
    StateGraph(State)
    .set_node_defaults(
        retry_policy=RetryPolicy(max_attempts=3),
        error_handler=mark_process_failed,
    )
    .add_node("fetch_data", fetch_data)  # 用 mark_process_failed
    .add_node(
        "charge_payment",
        charge_payment,
        error_handler=refund_payment,  # 覆盖图级默认
    )
    .add_node("finalize", finalize)
    .add_edge(START, "fetch_data")
    .add_edge("fetch_data", "charge_payment")
    .compile()
)
```

`fetch_data` 重试后仍失败，跑 `mark_process_failed`。`charge_payment` 重试后仍失败，跑的是 `refund_payment`，因为节点上的 handler 覆盖默认值。

**不是每个默认值都对每类节点生效。** 注册时带了 `error_handler=...` 的节点，本身也是节点，有些默认值不能套在它们身上：

| `set_node_defaults` 参数 | 普通节点 | error-handler 节点 | 原因 |
|---|---|---|---|
| `retry_policy` | 生效 | 生效 | handler 遇到瞬时失败也该重试 |
| `timeout` | 生效 | 生效 | 卡住的 handler 该和卡住的普通节点一样被取消 |
| `error_handler` | 生效 | 不生效 | handler 绝不能捕获自己 |
| `cache_policy` | 生效 | 不生效 | 缓存 handler 的结果不安全 |

**作用域**：父图设的默认值不会被子图继承，每张图管自己的。

## 8. 优雅停机：`RunControl`

需要 `langgraph>=1.2`。收到 SIGTERM 或者调度器要回收资源时，你希望当前这次运行在当前 super-step 结束后停下，并存一份可恢复的 checkpoint。这就是协作式停机（drain）。

```python
from langgraph.runtime import RunControl
from langgraph.errors import GraphDrained

control = RunControl()

# 在信号处理器或 supervisor 里：
# control.request_drain("sigterm")

try:
    result = graph.invoke(inputs, config, control=control)
except GraphDrained as e:
    # 图提前停了，checkpoint 已保存
    # 之后用同一个 config 恢复
    print(f"Drained: {e.reason}")
```

### 8.1 语义

drain 是协作式的，只在 super-step 之间生效，不抢占正在跑的工作：

| 场景 | 行为 |
|---|---|
| 节点执行中 | 跑完为止，下一个 super-step 才生效 |
| 带重试策略的节点正在重试 | 重试循环跑到成功或耗尽，之后生效 |
| 图和 drain 在同一个 tick 自然结束 | 正常返回。看 `control.drain_requested` 区分它和一次正常运行 |
| 还有 super-step 没跑 | 抛 `GraphDrained(reason)`，checkpoint 已保存、可恢复 |
| 子图请求 drain | `GraphDrained` 冒到父图，父图在自己的下一个 super-step 边界停 |

### 8.2 恢复

用同一个 `thread_id`：

```python
result = graph.invoke(None, config)
```

### 8.3 在节点里读停机状态

```python
from langgraph.runtime import Runtime

async def my_node(state: State, runtime: Runtime) -> State:
    if runtime.drain_requested:
        # 跳过昂贵的工作，返回一个最小结果
        return {"status": "skipped", "reason": runtime.drain_reason}
    return {"status": await do_work()}
```

### 8.4 SIGTERM 钩子

官方推荐的处理模式：

```python
import signal
from langgraph.runtime import RunControl
from langgraph.errors import GraphDrained

control = RunControl()
signal.signal(signal.SIGTERM, lambda *_: control.request_drain("sigterm"))

try:
    result = graph.invoke(inputs, config, control=control)
except GraphDrained as e:
    log.info("graph drained: %s", e.reason)
    # 下次启动时用同一个 config 恢复
```

`request_drain()` 不会取消正在跑的 asyncio 任务，也不会杀线程。要一个硬上限，把 drain 和优雅超时、任务取消配合使用。

## 9. 把现有图改造成持久执行

### 9.1 改造清单

按顺序做，每一步都能单独验证：

| 步骤 | 做什么 | 验证 |
|---|---|---|
| 1 | `compile()` 挂 checkpointer，调用时带 `thread_id` | 重启进程后用同一个 `thread_id` 还能接着跑 |
| 2 | 把节点里的副作用列出来，挪到 `interrupt()` 之后，或拆成单独节点 | 审批节点里没有任何外部调用 |
| 3 | 每个副作用配幂等键：从持久状态推导，或单独节点先落盘 | 手动让节点抛异常，重试后外部系统只有一条记录 |
| 4 | 给会抖动的外部调用配 `retry_policy` | 默认排除表里的异常要显式写进 `retry_on` |
| 5 | 需要封顶的节点改成 async，加 `timeout` | 同步节点带 `timeout` 编译会报错 |
| 6 | 需要补偿的节点加 `error_handler` | 重试耗尽后走的是补偿，不是整图失败 |
| 7 | 相同的策略用 `set_node_defaults` 收口 | `add_node` 上的值仍然覆盖默认值 |
| 8 | 进程入口接 SIGTERM 到 `RunControl` | 下线时没有丢掉正在跑的 super-step |

### 9.2 完整可跑示例

一个带审批的扣款图：先停下来等人批，批准后调支付。假网关按幂等键去重，并且第一次调用抛连接错误，用来观察重试。

```python
# durable_order.py
import asyncio
import sqlite3
from typing import Literal

from pydantic import BaseModel
from typing_extensions import TypedDict

from langgraph.checkpoint.sqlite import SqliteSaver
from langgraph.errors import NodeError
from langgraph.graph import END, START, StateGraph
from langgraph.types import Command, RetryPolicy, TimeoutPolicy, default_retry_on, interrupt


class Decision(BaseModel):
    approved: bool
    note: str | None = None


class OrderState(TypedDict):
    order_id: str
    customer_id: str
    amount: float
    status: str | None


class FakeGateway:
    """假支付网关：按幂等键去重；前 fail_times 次调用抛连接错误。"""

    def __init__(self, fail_times: int = 1):
        self.fail_times = fail_times
        self.calls = 0
        self.charged_keys: set[str] = set()

    def charge(self, customer_id: str, amount: float, idempotency_key: str) -> None:
        self.calls += 1
        if self.calls <= self.fail_times:
            raise ConnectionError("gateway timeout")
        self.charged_keys.add(idempotency_key)


gateway = FakeGateway(fail_times=1)


def retry_on(exc: BaseException) -> bool:
    # 在默认判断上补一条：连接错误也重试
    return isinstance(exc, ConnectionError) or default_retry_on(exc)


def approval_node(state: OrderState) -> Command[Literal["charge_payment", "cancel"]]:
    # 这个节点只做一件事：暂停，等决定
    decision = interrupt(
        {
            "question": "Approve this charge?",
            "order_id": state["order_id"],
            "amount": state["amount"],
        },
        response_schema=Decision,
    )
    return Command(goto="charge_payment" if decision.approved else "cancel")


def cancel_node(state: OrderState) -> dict:
    return {"status": "rejected"}


async def charge_payment(state: OrderState) -> dict:
    # 幂等键从已经持久的状态推导：同一个订单永远是同一个键
    idempotency_key = f"charge:{state['order_id']}"
    await asyncio.to_thread(
        gateway.charge,
        customer_id=state["customer_id"],
        amount=state["amount"],
        idempotency_key=idempotency_key,
    )
    return {"status": "charged"}


def payment_error_handler(state: OrderState, error: NodeError) -> Command:
    # 重试耗尽后才进来：更新状态并改道，不让整张图失败
    return Command(
        update={"status": f"compensated after {error.node}: {error.error}"},
        goto="finalize",
    )


def finalize(state: OrderState) -> OrderState:
    return state


builder = StateGraph(OrderState)
builder.add_node("approval", approval_node)
builder.add_node("cancel", cancel_node)
builder.add_node(
    "charge_payment",
    charge_payment,
    retry_policy=RetryPolicy(max_attempts=3, retry_on=retry_on),
    timeout=TimeoutPolicy(idle_timeout=30),
    error_handler=payment_error_handler,
)
builder.add_node("finalize", finalize)
builder.add_edge(START, "approval")
builder.add_edge("finalize", END)
builder.add_edge("cancel", END)

checkpointer = SqliteSaver(sqlite3.connect("orders.db", check_same_thread=False))
graph = builder.compile(checkpointer=checkpointer)

config = {"configurable": {"thread_id": "order-42"}}

# 第一次运行：停在审批
first = graph.stream_events(
    {
        "order_id": "o-42",
        "customer_id": "cus_123",
        "amount": 500,
        "status": "pending",
    },
    config=config,
    version="v3",
)
_ = first.output  # 把流驱动到暂停
print(first.interrupted)          # True
print(first.interrupts[0].value)  # 审批载荷

# 第二次运行：带着人的决定恢复
resumed = graph.stream_events(
    Command(resume={"approved": True}), config=config, version="v3"
)
print(resumed.output["status"])   # charged
print(gateway.calls)              # 2：第一次连接错误，被重试了
print(len(gateway.charged_keys))  # 1：重试没有造成重复扣款
```

需要 `langgraph>=1.2.12`（`response_schema`）。暂停状态在 `orders.db` 里；在另一个进程里重建同样的图、用同一个 `thread_id` 发 `Command(resume=...)`，接的是同一份 checkpoint。

### 9.3 每一处为什么这样写

- **`approval_node` 里只有 `interrupt()`。** 节点恢复时从头重跑，这里有任何副作用都会重复执行。
- **`response_schema=Decision`。** 恢复值会被校验并转成 `Decision` 实例，后面直接用 `decision.approved`。
- **幂等键是 `f"charge:{state['order_id']}"`。** `order_id` 在第一次运行时就已经进了 checkpoint，重试和恢复时都能重建同一个键。
- **`retry_on=retry_on`。** 默认策略不重试 `ConnectionError`；自己写函数把它补上，同时保留 `NodeTimeoutError` 可重试。
- **`charge_payment` 是 async。** 它带了 `timeout`，同步节点会被编译器拒绝。
- **`asyncio.to_thread`。** 网关调用是阻塞的，放进线程，节点保持 async。
- **`timeout=TimeoutPolicy(idle_timeout=30)`。** 30 秒没有任何进展就取消这次尝试。
- **`error_handler` 返回 `Command`。** 重试耗尽后不抛异常，更新状态并跳到 `finalize`。
- **`cancel` 直接通到 `END`。** 拒绝时图正常结束，`status` 是 `rejected`。

## 10. 人机回路在持久执行下的写法

### 10.1 推荐写法：事件流循环

官方推荐用事件流驱动可能中断的图：`graph.stream_events(..., version="v3")` 把中断放在 `stream.interrupts` 和 `stream.interrupted` 上，最终状态在 `stream.output`。

```python
from langgraph.types import Command

stream_input: dict | Command = initial_input

while True:
    stream = graph.stream_events(stream_input, config=config, version="v3")

    # LLM 的消息块（含子图里的）到了就推给前端
    for message in stream.messages:
        for token in message.text:
            display_streaming_content(token)

    # 这次运行结束或暂停后，看有没有中断
    if not stream.interrupted:
        final_state = stream.output
        break

    interrupt_info = stream.interrupts[0].value
    user_response = get_user_input(interrupt_info)
    stream_input = Command(resume=user_response)
```

| 成员 | 用途 |
|---|---|
| `stream.messages` | 聊天模型的输出，按内容块给；遍历 `message.text` 拿 token 增量。子图里的消息块从 `stream.subgraphs[*].messages` 读 |
| `stream.values` | 每一步之后的完整状态快照 |
| `stream.interrupted` | 这次运行是否因为等人而暂停 |
| `stream.interrupts` | 暂停时的 `Interrupt` 载荷 |
| `stream.output` | 最终状态 |

默认的 `graph.invoke(...)` 仍然可用，中断放在结果的 `__interrupt__` 下。不需要流式投影时用它；否则优先 `graph.stream_events(..., version="v3")`。

### 10.2 给恢复值定类型：`response_schema`

需要 `langgraph>=1.2.12`。`interrupt()` 的 `response_schema` 参数描述恢复时期望的输入，客户端可以用它渲染带类型的表单。传 Pydantic 模型类、`typing_extensions` 的 `TypedDict` 或 dataclass，LangGraph 把它转成 JSON Schema，放在 `Interrupt.response_schema` 上，和载荷 `value` 分开。Studio 会按它渲染带类型的输入框，而不是一个 JSON 编辑器。

```python
from typing import Any
from pydantic import BaseModel
from typing_extensions import TypedDict

from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import START, StateGraph
from langgraph.types import Command, interrupt


class Decision(BaseModel):
    approved: bool
    note: str | None = None


class State(TypedDict):
    answer: Any


def node(state: State) -> State:
    answer = interrupt({"question": "approve?"}, response_schema=Decision)
    return {"answer": answer}


graph = (
    StateGraph(State)
    .add_node("node", node)
    .add_edge(START, "node")
    .compile(checkpointer=InMemorySaver())
)
config = {"configurable": {"thread_id": "1"}}

result = graph.invoke({"answer": None}, config)
pending = result["__interrupt__"][0]
assert pending.response_schema == Decision.model_json_schema()

result = graph.invoke(Command(resume={"approved": True}), config)
assert result["answer"] == Decision(approved=True)
```

- 带类型时，`interrupt()` 返回校验后的对象：Pydantic 模型实例；`TypedDict` 对应字典；dataclass 对应实例。Pydantic 的校验和强制转换规则生效。
- 输入不合法抛 `pydantic.ValidationError`。用修正后的 `Command(resume=...)`、同一个 `thread_id` 再恢复一次即可。
- `response_schema` 也可以传 JSON Schema 字典。LangGraph 原样暴露它，但**不**用它校验恢复值。
- 不传 `response_schema` 时它是 `None`，恢复值不做 schema 校验，直接透传。

### 10.3 并行分支上的多个 `interrupt()`

并行分支同时暂停（扇出到多个各自调用 `interrupt()` 的节点）时，一次恢复要带上所有答案。把每个中断 ID 映射到它的恢复值，运行时才能把答案配给正确的中断。

```python
from typing import Annotated, TypedDict
import operator

from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import END, START, StateGraph
from langgraph.types import Command, interrupt


class State(TypedDict):
    vals: Annotated[list[str], operator.add]


def node_a(state):
    answer = interrupt("question_a")
    return {"vals": [f"a:{answer}"]}


def node_b(state):
    answer = interrupt("question_b")
    return {"vals": [f"b:{answer}"]}


graph = (
    StateGraph(State)
    .add_node("a", node_a)
    .add_node("b", node_b)
    .add_edge(START, "a")
    .add_edge(START, "b")
    .add_edge("a", END)
    .add_edge("b", END)
    .compile(checkpointer=InMemorySaver())
)

config = {"configurable": {"thread_id": "1"}}

# 第 1 步：两个并行节点都停在 interrupt()
stream = graph.stream_events({"vals": []}, config, version="v3")
_ = stream.output
print(stream.interrupts)
# (Interrupt(value='question_a', id='...'), Interrupt(value='question_b', id='...'))

# 第 2 步：一次恢复全部
resume_map = {i.id: f"answer for {i.value}" for i in stream.interrupts}
resumed = graph.stream_events(Command(resume=resume_map), config, version="v3")
print(resumed.output)
# {'vals': ['a:answer for question_a', 'b:answer for question_b']}
```

### 10.4 把审批放进工具

`interrupt()` 也能直接写在工具函数里。工具本身在被调用时暂停，审批逻辑跟着工具走，图里不同的地方都能复用。

```python
from langchain.tools import tool
from langgraph.types import interrupt

@tool
def send_email(to: str, subject: str, body: str):
    """Send an email to a recipient."""

    response = interrupt({
        "action": "send_email",
        "to": to,
        "subject": subject,
        "body": body,
        "message": "Approve sending this email?"
    })

    if response.get("action") == "approve":
        # 恢复值可以在执行前改掉参数
        final_to = response.get("to", to)
        final_subject = response.get("subject", subject)
        final_body = response.get("body", body)
        return f"Email sent to {final_to} with subject '{final_subject}'"
    return "Email cancelled by user"
```

恢复时带上 `action`，还可以顺便改参数：`Command(resume={"action": "approve", "subject": "Updated subject"})`。

### 10.5 校验人工输入：别在节点里循环

要校验人给的值、不合法就重问时，正确做法是**每次节点调用只调一次 `interrupt()`**，把错误信息写进状态返回，再用**条件边**绕回这个节点。

```python
from typing import TypedDict

from langgraph.graph import END, START, StateGraph
from langgraph.types import interrupt


class FormState(TypedDict):
    age: int | None
    pending_question: str | None


def get_age_node(state: FormState):
    question = state.get("pending_question") or "What is your age?"
    answer = interrupt(question)  # 每次调用只调一次
    if isinstance(answer, int) and answer > 0:
        return {"age": answer, "pending_question": None}
    return {"pending_question": f"'{answer}' is not a valid age. Please enter a positive number."}


def route(state: FormState):
    return END if state.get("age") is not None else "collect_age"


builder = StateGraph(FormState)
builder.add_node("collect_age", get_age_node)
builder.add_edge(START, "collect_age")
builder.add_conditional_edges("collect_age", route)
```

四步：把要重问的问题存进状态（这里是 `pending_question`）；节点里只调一次 `interrupt()`，问题从状态里取；答案不合法就返回更新后的 `pending_question`，下次调用重问；用 `add_conditional_edges` 绕回节点，直到拿到合法值。

在这个例子里，不合法的答案让节点返回新问题；同一次图运行里条件边会再次调用这个节点，新的这次调用停在 `interrupt()`。之后恢复时，节点仍然从头开始。

### 10.6 四条规则

`interrupt()` 靠抛异常让运行时暂停；恢复时节点从头重跑。由此有四条规则。

**规则一：别把 `interrupt()` 包进 `try/except`。** 包进去，这个特殊异常会被你接走，中断传不回图。

```python
def node_a(state: State):
    # 对：先 interrupt，错误处理另起一段
    interrupt("What's your name?")
    try:
        fetch_data()  # 可能失败
    except Exception as e:
        print(e)
    return state
```

```python
def node_a(state: State):
    # 对：只捕获具体的异常类型，接不到中断异常
    try:
        name = interrupt("What's your name?")
        fetch_data()  # 可能失败
    except NetworkException as e:
        print(e)
    return state
```

```python
def node_a(state: State):
    # 错：裸的 try/except 会接走中断异常
    try:
        interrupt("What's your name?")
    except Exception as e:
        print(e)
    return state
```

**规则二：别调换节点里 `interrupt()` 的顺序。** 一个节点有多个 `interrupt()` 时，LangGraph 为执行这个节点的任务保存一份恢复值列表。恢复从节点开头起，每遇到一个 `interrupt()`，就查列表里有没有配对的值。配对**严格按索引**。

```python
def node_a(state: State):
    # 对：每次执行，interrupt 的顺序都一样
    name = interrupt("What's your name?")
    age = interrupt("What's your age?")
    city = interrupt("What's your city?")

    return {"name": name, "age": age, "city": city}
```

- 保持每次执行时 `interrupt()` 的调用顺序一致。
- 别按条件跳过某个 `interrupt()`：第一次跳过了，恢复时没跳，索引就错位。
- 别用跨执行不确定的逻辑循环调用 `interrupt()`，包括 `while True` 校验循环。改用条件边。

```python
def node_a(state: State):
    # 错：按条件跳过。第一次可能跳过 age，恢复时可能没跳，索引错位
    name = interrupt("What's your name?")

    if state.get("needs_age"):
        age = interrupt("What's your age?")

    city = interrupt("What's your city?")

    return {"name": name, "city": city}
```

循环里调 `interrupt()` 做校验还有一层代价：节点每次恢复从头重跑，循环里前面的 `interrupt()` 全部重放。第一次恢复重放 1 轮，第二次重放 2 轮，越往后越慢。

**规则三：别在 `interrupt()` 里传复杂值。** 用哪种 checkpointer 决定了什么能序列化，函数就序列化不了。只传能合理序列化的值：简单类型，或者值简单的字典、列表。

**规则四：`interrupt()` 之前的副作用必须幂等。** 节点每次恢复都重跑，`interrupt()` 之前的调用会再执行一遍，可能覆盖上一次的更新，或者建出重复记录。四种做法：

- `interrupt()` 之前只用幂等操作，比如 upsert。
- 把副作用放到 `interrupt()` 之后。
- 能拆就把副作用拆到单独的节点。
- 长时间暂停之后，在做变更之前重读外部状态（价格、库存、策略）。别假设暂停前的世界还有效。

```python
def node_a(state: State):
    # 对：upsert 是幂等的，跑多少遍结果一样
    db.upsert_user(user_id=state["user_id"], status="pending_approval")

    approved = interrupt("Approve this change?")

    return {"approved": approved}
```

```python
def node_a(state: State):
    # 错：interrupt 之前新建记录，每次恢复都会多一条
    audit_id = db.create_audit_log({
        "user_id": state["user_id"],
        "action": "pending_approval",
        "timestamp": datetime.now()
    })

    approved = interrupt("Approve this change?")

    return {"approved": approved, "audit_id": audit_id}
```

`interrupt()` 之后的副作用也不是高枕无忧：节点在提交副作用之后、完成之前失败，重试会再做一遍。仍然要幂等，或者在外部系统里去重。

### 10.7 审批在图外面

有些流程的审批和任务执行在外部系统里。这时把恢复值当作「操作员回来了」的确认，不是审批结论本身。

- 在一个节点里提交受管控的任务，让它的标识先进入 checkpoint，再在另一个节点里 `interrupt()`。
- 恢复后去外部系统查这个任务的状态。审批还没下来，就再次 `interrupt()`，不要提交一个新任务。
- 授权和修改请求各有各的边界。请求变了，就新建一个受管控的任务，不要用恢复载荷去改原来的。

### 10.8 作为函数调用的子图

节点里把子图当函数调用（`subgraph.invoke(...)`）、子图里有 `interrupt()` 时：父图从调用子图的那个节点的开头恢复，子图从调用 `interrupt()` 的那个节点的开头恢复。两边 `interrupt()` 之前的代码都会重跑。

### 10.9 静态断点：只用来调试

静态中断在节点执行之前或之后触发，用 `interrupt_before` 和 `interrupt_after` 设。**官方不推荐**把它用于人机回路，那是 `interrupt()` 的活。它的用途是把图当成调试器，一个节点一个节点地走。

编译时设：

```python
graph = builder.compile(
    interrupt_before=["node_a"],
    interrupt_after=["node_b", "node_c"],
    checkpointer=checkpointer,
)

config = {"configurable": {"thread_id": "some_thread"}}

graph.invoke(inputs, config=config)  # 跑到第一个断点
graph.invoke(None, config=config)     # 继续到下一个断点
```

运行时设，每次调用可以不同：

```python
graph.invoke(
    inputs,
    interrupt_before=["node_a"],
    interrupt_after=["node_b", "node_c"],
    config=config,
)

graph.invoke(None, config=config)
```

断点需要 checkpointer。`interrupt_before` 指定的节点在执行前暂停，`interrupt_after` 指定的节点在执行后暂停。也可以在 LangSmith Studio 的界面里设静态中断，并在任意执行点查看图状态。

## 11. 与通用持久执行引擎的集成

任务书要求这一节只写官方明确支持的。结论是：本轮核实的官方资料里，没有任何与通用持久执行引擎（工作流引擎、专用的 durable execution 引擎）集成的内容。所以这篇不写集成方案，也不给对接示例。

你要的是 LangGraph 自己的持久执行能力时，第 3 到第 10 节已经够用。确实要把 LangGraph 图挂到别的引擎上，以官方文档当期内容为准，别照着本文推导。

## 12. 限制与陷阱

官方列出的限制：

| 限制 | 含义 | 应对 |
|---|---|---|
| 超时只支持 async | 同步节点带 `timeout` 在编译期被拒绝 | 节点改 async，阻塞 I/O 用 `asyncio.to_thread` |
| 一个节点最多一个 `error_handler` | 不能叠多个 handler | 分支逻辑写进同一个 handler |
| handler 失败照常上抛 | handler 自己抛异常，等同于节点没有 handler | handler 保持简单，别在里面放会失败的外部调用 |
| `set_node_defaults` 不被继承 | 子图要用就得自己设 | 每张图各设一遍 |

由机制推导出的限制，同样要知道：

| 陷阱 | 根源 |
|---|---|
| 重试和恢复之后副作用重复 | 节点执行是 at-least-once，图外写入不在 checkpoint 边界内 |
| 恢复粒度只到节点 | checkpoint 写在 super-step 边界，不写在函数中间 |
| `interrupt()` 之前的代码重复执行 | 恢复时整个节点从头重跑 |
| drain 停不掉正在跑的节点 | 协作式，只在 super-step 之间生效 |
| `request_drain()` 不取消 asyncio 任务、不杀线程 | 需要配合优雅超时和任务取消 |
| 自定义 `retry_on` 后默认判断失效 | `retry_on` 是替换，不是叠加 |
| 长暂停之后外部世界可能已经变了 | 图无限期等待，不保证暂停前的价格、库存、策略仍然有效 |
| 没有专用的 sleep / timer 原语 | 长等待靠 `interrupt()` 暂停加外部调度器 resume |

## 13. 成本

| 成本 | 从哪来 | 怎么压 |
|---|---|---|
| 存储 | checkpoint 随对话累积，拖高延迟和存储费用 | 定期清理旧 checkpoint，或设保留策略 |
| 写入等待 | sync durability 下每个 super-step 都要等 checkpoint 写完（推导） | 只在「键先落盘再调外部」的路径上依赖 sync，其余按官方 durability 模式选 |
| Token | 重试和恢复都从头重跑节点，失败点或 `interrupt()` 之前的 LLM 调用再花一遍（推导） | 把 LLM 调用和副作用拆到不同节点；用 `node_attempt` 在重试时切到便宜的后备 |
| 时间 | 重试的退避等待；等人；重跑 | 收紧 `max_attempts`、`initial_interval`；能并行的审批用并行分支 |
| 改造 | 同步节点改 async；幂等键要外部服务支持；补偿逻辑要写要测 | 先从有副作用的节点改起，纯计算节点不用动 |
| 排障 | 恢复之后行为和第一次不一样 | 用 LangSmith 看中断处的状态，见 `./16-LangSmith观测与评测.md` |

一个带数字的算例。某节点平均耗时 8 秒，默认重试策略（`max_attempts=3`，`initial_interval=0.5`，`backoff_factor=2.0`，不计 jitter）下，最坏情况是三次尝试全失败：3 × 8 + 0.5 + 1.0 = 25.5 秒。给它加 `run_timeout=5`，单次尝试封顶 5 秒，最坏变成 3 × 5 + 1.5 = 16.5 秒。`max_attempts` 从 3 提到 5，同样的节点最坏变成 5 × 8 + (0.5 + 1 + 2 + 4) = 47.5 秒。定 `max_attempts` 之前先算这个数，再对照上游的超时。

## 14. 决策指引

**什么时候该做持久执行：**

| 情况 | 判断 |
|---|---|
| 图里有支付、发信、写外部库这类不可逆副作用 | 该做。先做幂等，再做重试和补偿 |
| 流程要等人批，一等等几小时几天 | 该做。`interrupt()` 加持久 checkpointer |
| 流程里调不稳定的第三方 API | 该做。重试加超时 |
| 跑在会被回收的进程里（容器、Serverless） | 该做。持久 checkpointer 加 `RunControl` |
| 纯计算、无副作用、几秒跑完的图 | 别做。加 checkpointer 只增加延迟和存储 |
| 一次性脚本、离线批处理 | 通常不用。出错重跑整批更省事 |

**出了错交给谁：**

| 情况 | 用 | 不用 |
|---|---|---|
| 网络抖动、5xx、限流 | `retry_policy` | `error_handler` |
| 模型自己能改的参数错误 | 节点内捕获，写进状态，`Command` 路由回 agent | 重试（同样的输入再错一次） |
| 重试也没救，但有补偿动作 | `error_handler` 返回 `Command` | 让整张图失败 |
| 要人来补信息、来拍板 | `interrupt()` | `error_handler`（它接不到 `interrupt()`） |
| 代码 bug | 让异常上抛 | 到处 `except Exception` |

**`run_timeout` 还是 `idle_timeout`：**

| 情况 | `run_timeout` | `idle_timeout` |
|---|---|---|
| 节点在持续出 token，但总时长不确定 | 会误杀 | 合适 |
| 节点卡死，没有任何输出 | 合适 | 合适 |
| 想给整个节点一个硬上限 | 合适 | 不够，两者同设 |

**静态断点还是 `interrupt()`：**

| | 静态断点（`interrupt_before` / `interrupt_after`） | `interrupt()` |
|---|---|---|
| 定位 | 调试，逐节点走图 | 生产中的人机回路 |
| 位置 | 固定在节点前后 | 代码里任意位置，可以带条件 |
| 恢复方式 | `invoke(None, config)` | `Command(resume=...)` |
| 载荷 | 无 | 任意可 JSON 序列化的值，可带 `response_schema` |

## 15. 与《长时任务与持久化》的分工

`../agent开发/13-长时任务与持久化.md` 讲通用问题：长时任务为什么要持久化、有哪些路线、怎么选。这篇只讲 LangGraph 里怎么落地。

| | `../agent开发/13-长时任务与持久化.md` | 本文 |
|---|---|---|
| 视角 | 框架无关 | LangGraph |
| 内容 | 问题、概念、选型对照 | checkpointer、重试、超时、补偿、`interrupt()`、drain 的参数与写法 |
| 读完能做什么 | 判断自己要不要、走哪条路 | 把手上的图改成崩溃可恢复、副作用不重复 |

checkpointer 和 store 的基础、时间旅行，在 `./09-持久化与人机协同.md`，这篇不重复。

## 16. 踩坑

1. **进程重启后，对话和暂停状态全没了。** 原因：`MemorySaver`、`InMemorySaver` 把 checkpoint 存在内存里。解法：生产用 `PostgresSaver`，开发用 `SqliteSaver`。
2. **`PostgresSaver` 报数据库错误。** 原因：`thread_id` 存在定长列里，超长了。解法：`thread_id` 控制在 255 个字符以内，需要确定性 ID 用 UUID 或哈希。
3. **对话越长越慢，存储费用往上涨。** 原因：checkpoint 无上限累积。解法：定期清理旧 checkpoint，或设保留策略，比如用定时任务删除 N 天前的 checkpoint。
4. **父图看不到子图更新的状态。** 原因：每个子图有自己的 checkpoint 命名空间。解法：要跨图共享的数据走 Store，或者把子图配置成写父图的 checkpoint。
5. **给节点加了 `timeout`，编译就报错。** 原因：节点是同步函数，超时只对 async 节点生效。解法：节点改成 `async def`，阻塞 I/O 放进 `asyncio.to_thread`。
6. **网络抖了一下，节点直接失败。** 原因：`ConnectionError` 是 `OSError` 的子类，在默认的排除表里。解法：`retry_on=ConnectionError`，或者写一个在 `default_retry_on` 基础上补充的函数。
7. **加了自定义 `retry_on`，超时不再重试。** 原因：`retry_on` 替换了默认判断，`NodeTimeoutError` 默认可重试不再成立。解法：`isinstance(exc, ConnectionError) or default_retry_on(exc)`。
8. **重试之后用户被扣了两次钱。** 原因：幂等键在节点里生成，节点没返回，键没进 checkpoint。解法：键从已持久的状态推导，或者单独一个节点先把键落盘。
9. **支付成功了但没收到确认，不知道该不该重发。** 原因：把「本地没有记录」当成了「没发生」。解法：当作未知，先查支付方的操作状态，再补偿或继续。
10. **恢复之后审计日志多了一条。** 原因：`interrupt()` 之前新建了记录，节点恢复时从头重跑。解法：副作用放到 `interrupt()` 之后或单独节点；之前的操作用 upsert。
11. **调了 `interrupt()`，图没停，后面的代码照跑。** 原因：`interrupt()` 被裸的 `try/except Exception` 接走了。解法：把 `interrupt()` 移出 `try` 块，或者只捕获具体的异常类型。
12. **恢复之后答案对不上问题。** 原因：节点里有多个 `interrupt()`，按索引严格配对；条件跳过或循环让顺序变了。解法：保持顺序确定；校验循环改成「一次一个 `interrupt()` 加条件边」。
13. **`Command(resume=...)` 传错值，抛 `pydantic.ValidationError`。** 原因：配了 `response_schema`，恢复值要过校验。解法：用修正后的值、同一个 `thread_id` 再恢复一次。
14. **恢复时拿到的是空状态。** 原因：恢复用了新的 `thread_id`。解法：用暂停时的同一个 `thread_id`。
15. **换了 checkpointer 之后，`interrupt()` 的载荷报序列化错误。** 原因：载荷里有函数、类实例这类复杂对象。解法：只传能 JSON 序列化的值。
16. **等了三天审批，恢复之后按旧价格下了单。** 原因：图无限期等待，不保证暂停前的外部状态还有效。解法：在变更之前重读价格、库存、策略。
17. **发了停机信号，节点还在跑。** 原因：drain 是协作式的，正在执行的节点会跑完。解法：接受这一行为，并配上优雅超时和任务取消作为硬上限；节点里可以用 `runtime.drain_requested` 提前跳过昂贵的工作。
18. **error handler 里再出错，整张图失败。** 原因：handler 抛的异常照常上抛。解法：handler 里不要放会失败的外部调用。
19. **子图里的节点没按父图的重试策略重试。** 原因：`set_node_defaults` 不被子图继承。解法：每张图自己设。
20. **用 `while True` 加 `interrupt()` 做输入校验，每次恢复越来越慢。** 原因：节点每次恢复从头重跑，循环里前面的 `interrupt()` 全部重放：第一次恢复重放 1 轮，第二次重放 2 轮。解法：一次调用一个 `interrupt()`，用条件边绕回。
21. **外部审批已经通过了，resume 之后图又提交了一个新任务。** 原因：把恢复值当成了审批结论。解法：恢复值只表示操作员回来了；恢复后先查外部任务状态，审批没下来就再次 `interrupt()`。

## 参考来源

- LangGraph 官方文档 Persistence：<https://docs.langchain.com/oss/python/langgraph/persistence>（2026-11-24）
- LangGraph 官方文档 Fault tolerance：<https://docs.langchain.com/oss/python/langgraph/fault-tolerance>（2026-11-23 抓取，2026-11-24 核对）
- LangGraph 官方文档 Interrupts：<https://docs.langchain.com/oss/python/langgraph/interrupts>（2026-11-23 抓取，2026-11-24 核对）

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。