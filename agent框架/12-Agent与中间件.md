# Agent 与中间件：用 `create_agent` 拼一个每一环都插得上手的 Agent

> 对照 LangChain 官方文档 [Agents](https://docs.langchain.com/oss/python/langchain/agents.md)、[Middleware](https://docs.langchain.com/oss/python/langchain/middleware/overview.md)、[Prebuilt middleware](https://docs.langchain.com/oss/python/langchain/middleware/built-in.md)、[Custom middleware](https://docs.langchain.com/oss/python/langchain/middleware/custom.md)、[Runtime](https://docs.langchain.com/oss/python/langchain/runtime.md)、[Human-in-the-loop](https://docs.langchain.com/oss/python/langchain/human-in-the-loop.md)、[MCP](https://docs.langchain.com/oss/python/langchain/mcp.md) 等核实，核实日期 **2026-11-24**；版本以官方为准。

本章讲 LangChain 1.x 里 `create_agent` 这套 harness：由哪几块组成，中间件能在哪些位置插手，官方预置了什么，运行时怎么注入依赖，MCP 怎么接，五种多 Agent 模式怎么选。分工先划清：图本身的结构在 `./06-LangGraph核心概念.md`；开箱即用的规划、文件系统工具、子 Agent 和记忆看 `./13-Deep-Agents.md`；上下文工程的通用原理在 `../agent开发/10-上下文工程.md`，本章只讲它在 `create_agent` 里的落点。

## 一、Agent = Model + Harness

### 1.1 定义与循环

官方的定义只有一句：Agent 是「一个模型在循环里调用工具，直到给定任务完成」。Harness 是循环周围的一切——提示词、工具、以及任何塑造模型行为的中间件。它的职责也只有一句：在合适的时机，为当前任务把合适的上下文交给模型。

循环是两步：**模型调用**（带着提示词和可用工具调 LLM，返回一段回复或一组工具请求）和**工具执行**（执行模型点名的工具，把结果送回去），转到模型不再请求任何工具为止。

```text
before_agent（每次调用 1 次）
   │
   ▼
before_model ──▶ 模型调用 ──▶ after_model
   ▲                              │
   │                响应里还有工具调用？
   │                 是 │           │ 否
   │                   ▼           ▼
   └───────────── 工具执行     after_agent（每次调用 1 次）──▶ 结束
```

`wrap_model_call` 包住「模型调用」这一格，`wrap_tool_call` 包住「工具执行」这一格；四个节点式钩子是线上的固定检查点。

### 1.2 四要素

| 要素 | 参数 | 能传什么 | 什么时候动它 |
|---|---|---|---|
| 模型 | `model=` | 模型标识字符串（`"provider:model"`）或已初始化的模型实例 | 换供应商、换能力档位 |
| 工具 | `tools=` | 任意 Python 可调用对象、LangChain 工具、工具字典 | 增删 Agent 能做的事 |
| 系统提示词 | `system_prompt=` | 字符串或 `SystemMessage` | 定行为基调；要随运行时变化，改走中间件 |
| 中间件 | `middleware=` | 中间件列表 | 日志、重试、审批、护栏、记忆、动态提示词 |

官方「Core components」一节列的是前三项：`model=`、`tools=`、`system_prompt=` 负责「基础配置」，更高级的能力用中间件扩展 harness。前三项决定 Agent「是什么」，中间件决定它「怎么运转」。

```python
from langchain.agents import create_agent
from langchain.tools import tool

@tool
def search(query: str) -> str:
    """Search for information."""
    return f"Results for: {query}"

agent = create_agent(
    model="anthropic:claude-sonnet-5",
    tools=[search],
    system_prompt="You are a helpful assistant. Be concise and accurate.",
)
```

### 1.3 模型标识

| 供应商 | 标识 |
|---|---|
| Google | `google_genai:gemini-4-hydrogen` |
| OpenAI | `openai:gpt-6.1-sol` |
| Anthropic | `anthropic:claude-sonnet-5` |
| OpenRouter | `openrouter:z-ai/glm-5.2` |
| Fireworks | `fireworks:accounts/fireworks/models/glm-5p2` |
| Baseten | `baseten:zai-org/GLM-5.2` |
| Ollama | `ollama:north-mini-code-1.0` |

同一批文档的其它示例里也有不带前缀的写法（`"gpt-6.1-sol"`、`"claude-sonnet-5"`）。模型名更新快，上表只保证「核实时官方文档这么写」。模型的参数与动态选模型见 `./02-模型接入与提示词模板.md`。

### 1.4 本章还会用到的 `create_agent` 参数

| 参数 | 取值示例 | 作用 | 详见 |
|---|---|---|---|
| `checkpointer=` | `InMemorySaver()` | 跨 interrupt 持久化图状态，人机回路必配 | 5.3 |
| `context_schema=` | 一个 dataclass | 声明运行时 `context` 的结构 | 5.2 |
| `store=` | `InMemoryStore()`、`PostgresStore` | 接入长期记忆 | 七 |
| `state_schema=` | `AgentState` 的子类 | 扩展 Agent 状态字段 | 10.4 |
| `response_format=` | `ToolStrategy`、`ProviderStrategy`、schema 类型、`None` | 结构化输出 | 十二 |

### 1.5 什么时候别自己拼

| 你想要 | 用 |
|---|---|
| 规划、文件系统工具、子 Agent、记忆都装好，托管运行 | Managed Deep Agents |
| 同一套 Deep Agents harness，自己部署 | Deep Agents（`./13-Deep-Agents.md`） |
| 一个更小的、每一件都自己配的 harness | `create_agent` |

判断方法：数一数预置 harness 里有多少是你用不上的。用不上的比要自己写的还多，就用 `create_agent`。

## 二、中间件机制

### 2.1 负责什么

| 类别 | 具体能做 | 对应章节 |
|---|---|---|
| 跟踪行为 | 日志、分析、调试 | 四 |
| 做转换 | 提示词、工具选择、输出格式 | 5.4、六 |
| 加韧性 | 重试、回退、提前终止 | 三、四 |
| 施加约束 | 调用限流、护栏、PII 检测 | 八 |

加中间件只有一种方式：传给 `create_agent` 的 `middleware` 参数。预置的从 `langchain.agents.middleware` 导入，例如 `SummarizationMiddleware`、`HumanInTheLoopMiddleware`。

### 2.2 能拦截哪些阶段

中间件分两组钩子。**节点式**在固定检查点上顺序执行；**包裹式**包住每一次模型调用或工具调用。

节点式钩子的签名是 `(state: AgentState, runtime: Runtime)`，返回 `dict` 或 `None`，装饰器写法和类方法写法同形：

| 钩子 | 何时运行 | 适合做什么 |
|---|---|---|
| `before_agent` | Agent 启动前，每次调用一次 | 鉴权、限流、入站内容审查 |
| `before_model` | 每次模型调用前 | 校验、改状态、提前结束 |
| `after_model` | 每次模型响应后 | 记日志、计数、检查模型输出 |
| `after_agent` | Agent 完成后，每次调用一次 | 出站内容审查、质量校验 |

包裹式钩子的关键是 `handler` 由你调用：调零次是短路，调一次是正常流程，调多次是重试。

| 钩子 | 何时运行 | 签名 | 适合做什么 |
|---|---|---|---|
| `wrap_model_call` | 包住每次模型调用 | `(request: ModelRequest, handler: Callable[[ModelRequest], ModelResponse]) -> ModelResponse` | 重试、缓存、改写请求 |
| `wrap_tool_call` | 包住每次工具调用 | 资料未给出完整签名，以官方 API reference 为准 | 重试、缓存、改写工具调用 |

另有一个便捷装饰器 `@dynamic_prompt`：签名 `(request: ModelRequest) -> str`，返回值直接当这次模型调用的系统提示词。

### 2.3 返回值与状态更新

| 钩子 | 返回什么 | 怎么生效 | 落盘？ |
|---|---|---|---|
| 节点式 | `dict`，键对应 state 字段；不改就返回 `None` | 沿图的 reducer 合并进 Agent 状态 | 是 |
| 节点式 + 提前结束 | `{"messages": [...], "jump_to": "end"}` | 跳到 `end`，见 2.4 | 是 |
| `wrap_model_call` | `ModelResponse` | 正常放行 | 否 |
| `wrap_model_call` + 改状态 | `ExtendedModelResponse(model_response=..., command=Command(update={...}))` | `Command` 走 reducer | 是 |
| `wrap_tool_call` + 改状态 | 直接返回 `Command` | 同上 | 是 |
| `@dynamic_prompt` | `str` | 作为本次的系统提示词 | 否 |

自定义状态字段的写法：继承 `AgentState`，字段用 `NotRequired` 标注，装饰器上传 `state_schema`：

```python
from typing import Any
from typing_extensions import NotRequired

from langchain.agents.middleware import AgentState, after_model
from langgraph.runtime import Runtime

class TrackingState(AgentState):
    model_call_count: NotRequired[int]

@after_model(state_schema=TrackingState)
def increment_after_model(state: TrackingState, runtime: Runtime) -> dict[str, Any] | None:
    return {"model_call_count": state.get("model_call_count", 0) + 1}
```

`Command` 会经过图的 reducer：`messages` 是追加，不是整体替换。

### 2.4 `jump_to`：提前终止

`before_model` 里返回带 `"jump_to": "end"` 的字典，Agent 就不再调模型、直接收尾。跳转目标要先声明：装饰器写 `@before_model(can_jump_to=["end"])`，类方法上写 `@hook_config(can_jump_to=["end"])`。

```python
from typing import Any

from langchain.agents.middleware import AgentState, before_model
from langchain.messages import AIMessage
from langgraph.runtime import Runtime

@before_model(can_jump_to=["end"])
def check_message_limit(state: AgentState, runtime: Runtime) -> dict[str, Any] | None:
    if len(state["messages"]) >= 50:
        return {"messages": [AIMessage("Conversation limit reached.")], "jump_to": "end"}
    return None
```

### 2.5 多个中间件的执行顺序

`middleware` 列表从外到里排：排在前面的是外层，排在后面的是内层，内层更贴近模型和工具。官方在讲重试与错误处理的组合时把这一点写死了——重试中间件要放在「inner（`middleware` 列表里更靠后）」。

```text
middleware=[A, B]      A 外层，B 内层
去程   A 的 before_*  →  B 的 before_*  →  handler（模型 / 工具）
回程   A 的 after_*   ←  B 的 after_*   ←  handler
```

「去程外到内、回程内到外」是按包裹式的嵌套结构推出来的；节点式钩子之间的精确先后，以官方文档为准。多个中间件同时返回 `ExtendedModelResponse` 时，官方给出三条规则：

- **各走各的 reducer**：每个 `Command` 是一次独立的状态更新，`messages` 这类字段是追加。
- **冲突时外层赢**：没有 reducer 的普通字段先应用内层、再应用外层，键冲突时最外层的值生效。
- **重试安全**：外层中间件如果让 `handler()` 被调用多次（比如重试），前几次调用产生的 `Command` 会被丢弃。

官方的示例里，内外两个中间件同时写 `trace_layer` 和 `messages`，状态上用 `Annotated[str, _last_wins]` 给 `trace_layer` 配了「后写者赢」的 reducer。跑完之后 `trace_layer` 是外层写的 `"outer"`，两条 `SystemMessage` 都在 `messages` 里。

### 2.6 中间件不是另一个运行时

所有钩子都跑在 `create_agent` 返回的那张编译好的 LangGraph 图里。所以可以把整个 Agent（连同中间件）当成一个节点或子图，塞进一张更大的 `StateGraph`，每个钩子照常生效：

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

人机回路的 interrupt、摘要、PII 脱敏、重试、自定义钩子，全都跟着这个 Agent 节点一起走。

## 三、官方预置中间件全表

`langchain.agents.middleware` 预置了下面 22 个，官方的说法是每一个都「production-ready 且可配置」：

| 中间件 | 解决什么问题 | 本文 |
|---|---|---|
| Tool error | 把工具执行的异常转成模型看得懂、能从中恢复的 error `ToolMessage` | 3.1 |
| Tool retry | 工具调用失败后按指数退避自动重试 | 3.2 |
| Model retry | 模型调用失败后按指数退避自动重试 | — |
| Model fallback | 主模型失败时自动切到备用模型 | — |
| Model refusal | 模型拒答时抛错，而不是把拒绝当成最终答案 | — |
| Summarization | 接近 token 上限时自动摘要对话历史 | — |
| Human-in-the-loop | 暂停执行，等人工批准工具调用 | 5.3 |
| Model call limit | 限制模型调用次数，防止成本失控 | — |
| Tool call limit | 用次数上限控制工具执行 | — |
| PII detection | 检测并处理个人身份信息 | 8.2 |
| To-do list | 给 Agent 装上任务规划与追踪能力 | — |
| LLM tool selector | 调主模型之前，先用一个 LLM 选出相关工具 | — |
| Model router | 用一个决策模型为每次 Agent 运行挑模型 | — |
| Auto mode | 工具执行前，用决策模型拦下高风险调用 | — |
| Provider tool search | 把工具放到供应商的服务端工具搜索后面，按需浮现 | — |
| Shell tool | 给 Agent 一个持久 shell 会话来执行命令 | — |
| Filesystem | 给 Agent 一个文件系统，存放上下文和长期记忆 | — |
| Subagent | 让 Agent 能派生子 Agent | 10.3 |
| Rubric grading | 用 LLM-as-a-judge 打分，让 Agent 自评并迭代到达标 | — |
| File search | 提供对文件的 Glob 与 Grep 搜索工具 | — |
| Context editing | 裁剪或清空工具调用记录来管理对话上下文 | 六 |
| LLM tool emulator | 测试时用 LLM 模拟工具执行 | — |

三点补充：

- 用 Deep Agents（`create_deep_agent`）时，中间件通过它的 customization API 添加，不走这里。
- 「本文」列留空的中间件，类名、参数与版本要求不在本章范围，以官方 Prebuilt middleware 页为准。
- 另有两页官方文档值得顺手看：Middleware integrations（Anthropic、AWS、OpenAI 等供应商专属中间件）和 Testing agents（用 LangSmith 测试 Agent，见 `./16-LangSmith观测与评测.md`）。

### 3.1 Tool error

没有它，工具一抛异常，整次运行就断了。有了它，异常被转成 `ToolMessage(status="error")` 回给模型。三个用处：让模型带着修正后的参数重试；给模型受控、脱敏后的错误信息；防止意外异常把 Agent 搞崩。需要 `langchain>=1.3.14`。

```python
from langchain.agents import create_agent
from langchain.agents.middleware import ToolCallRequest, ToolErrorMiddleware

def on_error(exc: Exception, request: ToolCallRequest) -> str | None:
    if isinstance(exc, ValueError):
        # 只回异常类型名，不回原始异常文本
        return f"`{request.tool_call['name']}` failed with {type(exc).__name__}."
    return None  # 其它异常不处理，原样往外抛

agent = create_agent(model="gpt-6.1-sol", tools=[your_tools], middleware=[ToolErrorMiddleware(on_error)])
```

| 参数 | 默认 | 说明 |
|---|---|---|
| `on_error` | — | 同步函数，入参 `(Exception, ToolCallRequest)`。返回 `str` 或内容块列表，就把异常转成 `ToolMessage(status="error")`；返回 `None` 让异常继续往外抛。同步路径用它；没给 `aon_error` 时异步路径也用它 |
| `aon_error` | — | 可选的异步函数，入参同上。只走异步时单独传它，不要同时传 `on_error` |
| `tools` | `None` | 工具对象或工具名的列表；`None` 表示全部工具 |

两条官方提醒：

- **它不负责重试。** 要重试就和 Tool retry 组合：重试放内层（列表更靠后），并把重试的 `on_failure` 设成 `"error"`，异常在重试耗尽后才到得了它手里。
- **返回内容只写异常类型名。** 原始异常消息可能带着敏感或内部细节；除非你自己写进去，它不会发给模型。

### 3.2 Tool retry

```python
from langchain.agents import create_agent
from langchain.agents.middleware import ToolErrorMiddleware, ToolRetryMiddleware

agent = create_agent(
    model="gpt-6.1-sol",
    tools=[search_tool, database_tool, api_tool],
    middleware=[
        ToolErrorMiddleware(on_error=on_error, tools=["search_tool"]),  # 外层
        ToolRetryMiddleware(  # 内层：重试耗尽后，异常才到达 ToolErrorMiddleware
            max_retries=3, backoff_factor=2.0, initial_delay=1.0, max_delay=60.0, jitter=True,
            tools=["api_tool"], retry_on=(ConnectionError, TimeoutError), on_failure="error",
        ),
    ],
)
```

| 参数 | 类型 | 默认 | 说明 |
|---|---|---|---|
| `max_retries` | 数字 | `2` | 首次调用之后的最大重试次数；默认值下总共 3 次尝试 |
| `tools` | 列表 | `None` | 只重试列出的工具（对象或名字）；`None` 表示全部 |
| `retry_on` | 异常类型元组或函数 | `default_retry_on` | 哪些异常值得重试。`langchain>=1.3.16` 起默认重试「可重试的模型错误」和所有未分类异常，不再重试被标记为不可重试的模型错误 |
| `on_failure` | 字符串或函数 | `continue` | 重试耗尽后：`"continue"` 返回带错误详情的 `ToolMessage`，交给模型处理；`"error"` 重新抛出异常，终止执行；自定义函数接收异常、返回字符串作为 `ToolMessage` 内容 |
| `backoff_factor` | 数字 | `2.0` | 指数退避的底数：每次重试等待 `initial_delay * (backoff_factor ** retry_number)` 秒；设成 `0.0` 就是固定间隔 |
| `initial_delay` | 数字 | `1.0` | 第一次重试前的等待秒数 |
| `max_delay` | 数字 | `60.0` | 重试间隔上限 |
| `jitter` | 布尔 | `true` | 在延迟上加 `±25%` 的随机抖动，避免惊群 |

废弃值别再用：`'return_message'` 改用 `'continue'`，`'raise'` 改用 `'error'`。

算一组数：`initial_delay=1.0`、`backoff_factor=2.0`、`max_delay=60.0`，不计抖动。

| `retry_number` | 计算 | 等待 |
|---|---|---|
| 0 | `1.0 × 2⁰` | 1 s |
| 1 | `1.0 × 2¹` | 2 s |
| 2 | `1.0 × 2²` | 4 s |
| 5 | `1.0 × 2⁵` | 32 s |
| 6 | `1.0 × 2⁶ = 64 s` | 60 s，被 `max_delay` 截断 |

`retry_number` 从 0 还是 1 起算，官方没有写明，以实测为准。带抖动时，1 s 的等待实际落在 0.75 s 到 1.25 s 之间。

## 四、写一个自定义中间件

### 4.1 先选写法

| 选择 | 用装饰器 | 用类 |
|---|---|---|
| 适合 | 只需要一个钩子；没有复杂配置；快速原型 | 多个钩子，或者需要配置 |
| 写法 | `@before_agent`、`@before_model`、`@after_model`、`@after_agent`、`@wrap_model_call`、`@wrap_tool_call`、`@dynamic_prompt` | 继承 `AgentMiddleware`，钩子写成同名方法，`__init__` 里调 `super().__init__()` |

| 选择 | 节点式 | 包裹式 |
|---|---|---|
| 适合 | 日志、校验、更新状态 | 重试、缓存、转换 |
| 你能做的 | 在检查点上读状态、合并更新、跳到 `end` | 决定 `handler` 调不调、调几次，并改写请求 |

### 4.2 可跑的完整示例

三种写法放进同一个 Agent：一个类（模型调用次数到顶就收尾，顺带记日志）、一个 `@wrap_model_call`（模型调用重试）、一个 `@dynamic_prompt`（按运行时上下文生成系统提示词）。

```python
from dataclasses import dataclass
from typing import Any, Callable

from langchain.agents import AgentState, create_agent
from langchain.agents.middleware import (
    AgentMiddleware, ModelRequest, ModelResponse, dynamic_prompt, hook_config, wrap_model_call,
)
from langchain.messages import AIMessage
from langgraph.runtime import Runtime

@dataclass
class Context:
    user_name: str

class TurnCapMiddleware(AgentMiddleware):
    """模型调用次数到顶就收尾，顺带打两行日志。"""

    def __init__(self, max_model_calls: int = 5):
        super().__init__()
        self.max_model_calls = max_model_calls

    @hook_config(can_jump_to=["end"])
    def before_model(self, state: AgentState, runtime: Runtime[Context]) -> dict[str, Any] | None:
        model_calls = sum(1 for m in state["messages"] if isinstance(m, AIMessage))
        print(f"[before_model] 已调用模型 {model_calls} 次，用户：{runtime.context.user_name}")
        if model_calls >= self.max_model_calls:
            return {"messages": [AIMessage("Model call limit reached.")], "jump_to": "end"}
        return None

    def after_model(self, state: AgentState, runtime: Runtime[Context]) -> dict[str, Any] | None:
        print(f"[after_model] 模型返回：{state['messages'][-1].content}")
        return None

@dynamic_prompt
def address_user_by_name(request: ModelRequest) -> str:
    user_name = request.runtime.context.user_name
    return f"You are a helpful assistant. Address the user as {user_name}."

@wrap_model_call
def retry_model(request: ModelRequest, handler: Callable[[ModelRequest], ModelResponse]) -> ModelResponse:
    for attempt in range(3):
        try:
            return handler(request)
        except Exception as e:
            if attempt == 2:
                raise
            print(f"Retry {attempt + 1}/3 after error: {e}")

def get_weather(city: str) -> str:
    """Get weather for a given city."""
    return f"It's always sunny in {city}!"

agent = create_agent(
    model="openai:gpt-6.1-sol",
    tools=[get_weather],
    middleware=[TurnCapMiddleware(max_model_calls=5), retry_model, address_user_by_name],
    context_schema=Context,
)
result = agent.invoke(
    {"messages": [{"role": "user", "content": "What's the weather in SF?"}]},
    context=Context(user_name="John Smith"),
)
print(result["messages"][-1].content)
```

模型调了一次工具的话，会看到两组 `[before_model]` / `[after_model]`，这就是钩子在循环里的位置。

### 4.3 只改这一次调用：`request.override`

`request.state` 是落盘的状态，`request.messages` 是 `request.state["messages"]` 的快捷方式。`request.override(...)` 返回的新请求只对这次 `handler` 调用生效，状态里存的东西不变。官方的例子是把用户本次会话上传过的文件信息，追加到发给模型的消息末尾：

```python
from typing import Callable

from langchain.agents.middleware import ModelRequest, ModelResponse, wrap_model_call

@wrap_model_call
def inject_file_context(request: ModelRequest, handler: Callable[[ModelRequest], ModelResponse]) -> ModelResponse:
    uploaded_files = request.state.get("uploaded_files", [])
    if uploaded_files:
        lines = [f"- {f['name']} ({f['type']}): {f['summary']}" for f in uploaded_files]
        file_context = "Files you have access to in this conversation:\n" + "\n".join(lines)
        request = request.override(messages=[*request.messages, {"role": "user", "content": file_context}])
    return handler(request)
```

同一个 `override` 还能换 `system_prompt` 和 `tools`，见 10.4。

## 五、Runtime：注入、执行信息、人机回路、动态指令

### 5.1 Runtime 里有什么

`create_agent` 底下跑的是 LangGraph 的运行时。钩子和工具里拿到的 `Runtime` 对象带五类信息：

| 信息 | 内容 | 典型用途 |
|---|---|---|
| Context | 本次调用的静态信息：用户 ID、数据库连接、其它依赖 | 依赖注入 |
| Store | 一个 `BaseStore` 实例 | 读写长期记忆 |
| Stream writer | 一个写入器 | 通过 `custom` 流模式向外推信息 |
| Execution info | 当前执行的身份与重试信息：线程 ID、运行 ID、尝试次数 | 日志关联 |
| Server info | 跑在 LangSmith Agent Server 上才有：assistant ID、graph ID、已认证用户 | 鉴权、多租户 |

官方把 Context 明确定位为**依赖注入**：别把数据库连接、用户 ID、配置写死在工具里，也别用全局变量，调用 Agent 时传进去。工具因此更可测试、可复用、更灵活。

### 5.2 怎么访问

| 位置 | 写法 |
|---|---|
| 声明结构 | `create_agent(..., context_schema=Context)` |
| 传入 | `agent.invoke(..., context=Context(user_name="John Smith"))` |
| 工具里 | 参数标注 `runtime: ToolRuntime[Context]`，然后 `runtime.context`、`runtime.store` |
| 节点式钩子里 | 第二个参数 `runtime: Runtime[Context]` |
| 包裹式钩子里 | `request.runtime` |

```python
from dataclasses import dataclass

from langchain.agents import AgentState, create_agent
from langchain.agents.middleware import ModelRequest, before_model, dynamic_prompt
from langgraph.runtime import Runtime

@dataclass
class Context:
    user_name: str

@dynamic_prompt
def dynamic_system_prompt(request: ModelRequest) -> str:  # 包裹式：runtime 挂在 request 上
    user_name = request.runtime.context.user_name
    return f"You are a helpful assistant. Address the user as {user_name}."

@before_model
def log_before_model(state: AgentState, runtime: Runtime[Context]) -> dict | None:  # 节点式
    print(f"Processing request for user: {runtime.context.user_name}")
    return None

agent = create_agent(
    model="gpt-5-nano",
    tools=[...],
    middleware=[dynamic_system_prompt, log_before_model],
    context_schema=Context,
)
agent.invoke(
    {"messages": [{"role": "user", "content": "What's my name?"}]},
    context=Context(user_name="John Smith"),
)
```

执行信息和服务器信息同理：`runtime.execution_info` 上有 `thread_id`、`run_id`；`runtime.server_info` 上有 `assistant_id` 和 `user.identity`，不在 Agent Server 上跑时它是 `None`，用之前先判空。这两个字段需要 `deepagents>=0.5.0`（或 `langgraph>=1.1.5`），钩子里同样能读。

### 5.3 人机回路

中间件拿每个工具调用去比对策略，需要人介入就发一个 `interrupt` 暂停执行。图状态由 LangGraph 的持久化层保存，所以可以安全暂停、之后再恢复。

| 决策 | 做什么 | 典型场景 |
|---|---|---|
| `approve` | 按模型提出的原始参数执行工具 | 邮件草稿照发 |
| `edit` | 先改工具参数，再执行 | 发送前换收件人 |
| `reject` | 跳过这次工具调用，把拒绝的理由反馈给 Agent | 拒绝删文件并说明原因 |
| `respond` | 把人的回复直接当作合成的工具结果，不执行工具 | 回答 `ask_user` 类工具的提问 |

六条规则：

- 每个工具能用哪些决策，由 `interrupt_on` 里的策略决定。
- 同一轮有多个工具调用被暂停时，每个动作各要一个决策。
- 否决动作用 `reject`。`respond` 只在人「充当工具」时用；别拿它否决有副作用的工具，它的消息会被当成成功的工具结果。
- `reject` 和 `respond` 时工具根本没跑，工具消息是中间件自己造的，并带通知元数据：`source` 为 `hitl_interrupt_decision`，`data` 里放 `decision`。`approve` 和 `edit` 之后的工具输出不带这个标记。前端用 `get_notification_metadata` 读它，就能把「人造的」和「真工具产出」区分开。需要 `langchain>=1.5.2`。
- `edit` 时改动要保守。对原始参数做大改，可能让模型重新评估思路，把工具执行多遍或做出意料之外的动作。
- 人机回路必须配 `checkpointer`，调用时要传带 `thread_id` 的 `config`。测试和原型用 `InMemorySaver`；生产用持久化的，比如 `AsyncPostgresSaver` 或 `MongoDBSaver`。

| `HumanInTheLoopMiddleware` 参数 | 类型 | 默认 | 说明 |
|---|---|---|---|
| `interrupt_on` | `dict`，必填 | — | 工具名到审批配置的映射。值是 `True`（按默认配置中断）、`False`（自动放行）或一个 `InterruptOnConfig` |
| `description_prefix` | 字符串 | `Tool execution requires approval` | 动作请求描述的前缀 |
| `interrupt_mode` | 字符串 | `batched` | `"batched"` 或 `"per_call"`，见下表；`per_call` 需 `langchain>=1.4.6` |
| `edit_notice` | 字符串或 `None` | 一句说明「人工复核者替换了这次调用」的提示 | 加在被 `edit` 替换过的调用结果前面，让模型知道调用变了；传 `None` 则不加 |

| `InterruptOnConfig` 字段 | 类型 | 说明 |
|---|---|---|
| `allowed_decisions` | 字符串列表 | 允许的决策：`'approve'`、`'edit'`、`'reject'`、`'respond'` |
| `description` | 字符串或函数 | 自定义描述，覆盖 `description_prefix` |
| `when` | 函数 | 入参 `ToolCallRequest`，返回 `True` 就中断，返回 `False` 就自动放行。需 `langchain>=1.3.3` |

```python
from langchain.agents import create_agent
from langchain.agents.middleware import HumanInTheLoopMiddleware
from langchain.tools import tool
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.types import Command

@tool
def send_email(to: str, subject: str) -> str:
    """Send an email."""
    return f"Sent to {to}"

@tool
def search(query: str) -> str:
    """Search for information."""
    return f"Results for: {query}"

agent = create_agent(
    model="gpt-6.1-sol",
    tools=[send_email, search],
    middleware=[
        HumanInTheLoopMiddleware(
            interrupt_on={"send_email": True, "search": False},  # 四种决策都允许 / 安全操作自动放行
            description_prefix="Tool execution pending approval",
        )
    ],
    checkpointer=InMemorySaver(),  # 生产换成持久化 checkpointer
)
config = {"configurable": {"thread_id": "some_id"}}
agent.invoke({"messages": [{"role": "user", "content": "Send an email to the team"}]}, config=config)
# 模型要发邮件时停在这里，等人工决策；在同一个 thread_id 上恢复并批准：
agent.invoke(Command(resume={"decisions": [{"type": "approve"}]}), config=config)
```

`interrupt_on` 的键是工具的 `.name`。`@tool` 装饰的函数，工具名取自函数名；用 `@tool("名字", ...)` 显式指定时，以指定的为准。

**条件中断。** 默认情况下，`interrupt_on` 里列出的每个工具调用都会暂停。只想拦一部分，给工具的配置加一个 `when` 谓词：

```python
from langchain.agents.middleware import HumanInTheLoopMiddleware, ToolCallRequest

def writes_outside_workspace(request: ToolCallRequest) -> bool:
    """只拦工作区之外的写入。"""
    path = request.tool_call["args"].get("path", "")
    return not path.startswith("/workspace/")

agent = create_agent(
    model="gpt-6.1-sol",
    tools=[write_file, execute_sql, read_data],
    middleware=[
        HumanInTheLoopMiddleware(
            interrupt_on={
                "write_file": {"allowed_decisions": ["approve", "edit", "reject"], "when": writes_outside_workspace},
                "execute_sql": {"allowed_decisions": ["approve", "reject"]},
            },
        )
    ],
    checkpointer=InMemorySaver(),
)
```

省略 `when` 就每次都停；`when` 返回 `False` 就不停，复核者只看得到需要他拍板的动作。有一个坑要记牢：**谓词在 Agent 恢复时会再跑一遍**，所以对同一个调用必须给出同一个结果。恢复时如果返回 `False`，工具会直接执行，复核者的回答（哪怕是 `reject`）被忽略。批量模式下，只有部分调用的结果变了，中间件抛 `ValueError`。谓词要写成纯函数。谓词里读参数的写法是 `request.tool_call["args"]`，比如只拦非 `SELECT` 的 SQL。

| | `batched`（默认） | `per_call` |
|---|---|---|
| interrupt 数量 | 每个模型轮次一个，列出所有需要复核的调用 | 每个需要复核的调用一个，在它开始时触发 |
| 怎么回答 | 一个有序的决策列表，顺序与 interrupt 请求里的动作一致 | 一个决策，按 interrupt ID 对应 |
| 版本 | — | `langchain>=1.4.6` |
| 其它 | — | 每个 interrupt 带一个 `response_schema`，声明它接受哪些回答 |

官方建议新 Agent 用 per-call 模式，并计划在下一个大版本把它设为默认。per-call 模式的 `resume` 结构，以官方 Human-in-the-loop 文档为准。

### 5.4 动态指令

系统提示词是「指令」的载体。静态的用 `system_prompt=`；要随会话、记忆、用户角色变的，用 `@dynamic_prompt`。它能读三个来源：

| 来源 | 读法 | 官方示例里做了什么 |
|---|---|---|
| 状态 | `request.messages` | 消息超过 10 条，追加一句「长对话，请更简洁」 |
| 长期记忆 | `request.runtime.store`，如 `store.get(("preferences",), user_id)` | 读出用户偏好的 `communication_style`，写进提示词 |
| 运行时上下文 | `request.runtime.context` | 管理员给全权限说明，只读用户只引导读操作；`deployment_env` 为 `production` 时追加「改数据要格外小心」 |

读 store 的写法是 `create_agent(..., context_schema=Context, store=InMemoryStore())`，提示词函数里 `request.runtime.context.user_id` 取用户、`request.runtime.store.get(...)` 取偏好。要同时换提示词和工具（按步骤切换配置），用 `wrap_model_call` + `request.override(system_prompt=..., tools=...)`，见 10.4。

## 六、上下文工程要点

### 6.1 Agent 为什么不可靠

LLM 调用没做对事，原因只有两个：模型本身能力不够；没把「对的」上下文传给它。官方的判断是：多数时候是第二个。上下文工程，就是以合适的格式提供合适的信息和工具，让 LLM 能完成任务。通用原理（上下文类型、裁剪、预算）在 `../agent开发/10-上下文工程.md`，这里只讲 LangChain 给了你哪些把手。

### 6.2 三类上下文与三个数据源

| 上下文类型 | 你控制什么 | 瞬态还是持久 |
|---|---|---|
| 模型上下文 | 每次模型调用里装什么：指令、消息历史、工具、响应格式 | 瞬态 |
| 工具上下文 | 工具能读什么、产出什么：对 state、store、运行时上下文的读写 | 持久 |
| 生命周期上下文 | 模型调用与工具调用之间发生什么：摘要、护栏、日志 | 持久 |

瞬态上下文是 LLM 在一次调用里看到的东西，改它不动状态里存的内容；持久上下文是跨轮存进状态的东西，生命周期钩子和工具的写入会永久改变它。

| 数据源 | 又叫 | 作用域 | 例子 |
|---|---|---|---|
| Runtime Context | 静态配置 | 会话级 | 用户 ID、API key、数据库连接、权限、环境设置 |
| State | 短时记忆 | 会话级 | 当前消息、上传的文件、认证状态、工具结果 |
| Store | 长时记忆 | 跨会话 | 用户偏好、抽取的洞察、记忆、历史数据 |

### 6.3 把「想让它动起来」翻译成钩子

模型上下文有五项：系统提示词、消息、工具、模型、响应格式，每一项都能从上面三个数据源取材。中间件是让上下文工程落地的底层机制：它能挂进 Agent 生命周期的任何一步，做两件事——更新上下文；跳到生命周期的另一步。

| 想让哪一项动起来 | 用什么 | 落盘？ |
|---|---|---|
| 系统提示词 | `@dynamic_prompt`（5.4） | 否 |
| 消息 | `wrap_model_call` + `request.override(messages=...)`（4.3） | 否 |
| 工具 | `request.override(tools=...)`，或 handoffs（10.4） | override 不落盘；handoff 落盘 |
| 模型 | Model router 中间件（三） | — |
| 响应格式 | `response_format=`（十二） | — |

官方示例里有两个小技巧：往消息末尾追加上下文，理由是「模型更关注靠后的消息」；工具太多让模型选错时，先用 LLM tool selector 筛出相关工具，或用 Context editing 裁剪旧的工具调用记录。

## 七、长期记忆

### 7.1 存在哪

短时记忆限定在单个线程内；长期记忆跨线程，随时可以召回。底层是 LangGraph store：数据以 JSON 文档保存，按 namespace（类似文件夹）和 key（类似文件名）组织。namespace 里通常放用户 ID、组织 ID 或其它标签，比如 `("my-user", "chitchat")`；这种层级结构支持用内容过滤做跨 namespace 的搜索。

### 7.2 接入

创建一个 store，传给 `create_agent`。`InMemoryStore` 存在内存字典里，只适合开发；生产换数据库-backed 的 store：

```python
from langchain.agents import create_agent
from langgraph.store.memory import InMemoryStore

store = InMemoryStore()
agent = create_agent("claude-sonnet-4-6", tools=[], store=store)
```

Postgres 的写法（先 `pip install -U langgraph-checkpoint-postgres "psycopg[binary]"`；该包默认装的 `psycopg` 不带 extras，官方对多数用户推荐加 `[binary]`）：

```python
from langgraph.store.postgres import PostgresStore

DB_URI = "postgresql://postgres:postgres@localhost:5432/postgres?sslmode=disable"
with PostgresStore.from_conn_string(DB_URI) as store:
    store.setup()
    agent = create_agent("claude-sonnet-4-6", tools=[], store=store)
```

其它后端（Redis、MongoDB 等）见官方的 store 集成列表。

### 7.3 存、取、搜

| 操作 | 写法 | 说明 |
|---|---|---|
| 写 | `store.put(namespace, "a-memory", {...})` | 第三个参数是任意 JSON 文档 |
| 按 ID 取 | `store.get(namespace, "a-memory")` | 返回带 `value` 和 metadata 的 `StoreValue` |
| 搜 | `store.search(namespace, filter={"my-key": "my-value"}, query="language preferences")` | `filter` 按内容等值过滤，`query` 按向量相似度排序 |

要走向量检索，建 store 时传 `index=IndexConfig(embed=embed, dims=2)`（`IndexConfig` 从 `langgraph.store.base` 导入，`embed` 是你的 embedding 函数或 LangChain embeddings 对象，`dims` 是向量维度）。

### 7.4 在工具里读写

工具访问的 store，就是传给 `create_agent` 的那个：

```python
from dataclasses import dataclass

from langchain.agents import create_agent
from langchain.tools import ToolRuntime, tool
from langgraph.store.memory import InMemoryStore

@dataclass
class Context:
    user_id: str

store = InMemoryStore()
store.put(("users",), "user_123", {"name": "John Smith", "language": "English"})

@tool
def get_user_info(runtime: ToolRuntime[Context]) -> str:
    """Look up user info."""
    assert runtime.store is not None
    user_info = runtime.store.get(("users",), runtime.context.user_id)
    return str(user_info.value) if user_info else "Unknown user"

agent = create_agent(model="openai:gpt-6.1-sol", tools=[get_user_info], store=store, context_schema=Context)
agent.invoke(
    {"messages": [{"role": "user", "content": "look up user information"}]},
    context=Context(user_id="user_123"),
)
```

### 7.5 放哪

| 需求 | 放哪 | 理由 |
|---|---|---|
| 只在本轮对话里有意义 | State | 线程结束即丢 |
| 跨对话、跨线程召回 | Store | 持久，按 namespace + key 寻址 |
| 每次调用都一样、属于配置 | Runtime Context | 静态，不该进对话历史 |

## 八、守护栏

### 8.1 两类做法

守护栏在关键点上校验和过滤内容。常见用途：防 PII 泄露；检测并阻断提示词注入；拦截不当或有害内容；落实业务规则与合规要求；校验输出质量与准确性。

| | 确定性守护栏 | 模型守护栏 |
|---|---|---|
| 手段 | 正则、关键词、显式检查 | LLM 或分类器做语义判断 |
| 优点 | 快、可预测、便宜 | 抓得到规则漏掉的细微问题 |
| 缺点 | 会漏掉含蓄的违规 | 慢、贵 |

挂载位置：`before_agent`（开始前）、`after_agent`（结束后）、`wrap_model_call` 与 `wrap_tool_call`（包住调用）。

### 8.2 PII 检测

`PIIMiddleware` 识别常见 PII（邮箱、信用卡号、IP 地址等）。适合有合规要求的医疗、金融应用，需要给日志脱敏的客服 Agent，以及任何处理敏感用户数据的应用。

| 策略 | 效果 | 示例 |
|---|---|---|
| `redact` | 替换成 `[REDACTED_{PII_TYPE}]` | `[REDACTED_EMAIL]` |
| `mask` | 部分遮蔽，比如只留后 4 位 | `****-****-****-1234` |
| `hash` | 替换成确定性哈希 | `a8f5f167...` |
| `block` | 检测到就抛异常 | 抛错 |

内置类型：`email`、`credit_card`（做 Luhn 校验）、`ip`、`mac_address`、`url`。

| 参数 | 说明 | 默认 |
|---|---|---|
| `pii_type` | 要检测的 PII 类型，内置或自定义 | 必填 |
| `strategy` | `"block"`、`"redact"`、`"mask"`、`"hash"` | `"redact"` |
| `detector` | 自定义检测函数或正则 | `None`，用内置 |
| `apply_to_input` | 模型调用前检查用户消息 | `True` |
| `apply_to_output` | 模型调用后检查 AI 消息 | `False` |
| `apply_to_tool_results` | 工具执行后检查工具结果消息 | `False` |

```python
from langchain.agents import create_agent
from langchain.agents.middleware import PIIMiddleware

agent = create_agent(
    model="gpt-6.1-sol",
    tools=[customer_service_tool, email_tool],
    middleware=[
        PIIMiddleware("email", strategy="redact", apply_to_input=True),      # 输入里的邮箱脱敏
        PIIMiddleware("credit_card", strategy="mask", apply_to_input=True),  # 输入里的卡号打码
        PIIMiddleware("api_key", detector=r"sk-[a-zA-Z0-9]{32}", strategy="block", apply_to_input=True),
    ],
)
```

流式输出要单独说。开了 `apply_to_output=True`，`PIIMiddleware` 连流式的线上输出也脱敏——文本增量、工具调用参数、工具输出、状态快照，靠一个注册的流转换器完成，需 `langchain>=1.3.2`。它扣住每个文本块、工具调用参数、工具输出的最后 128 个字符，等更多文本到了或这个块结束了再放行，并对「扣住的部分 + 新增量」跑检测器。跨增量被切开的匹配，只要整段不超过 128 个字符，就能在任何一部分发出去之前被发现。所以自定义检测器的匹配长度要控制在 128 个字符以内：更长的匹配，开头部分可能先被发出去。

### 8.3 人审

对高风险决策，在执行敏感操作前要求人工批准，是最有效的守护栏之一：金融交易与转账、删除或修改生产数据、向外部发送消息、任何有重大业务影响的操作。写法见 5.3。

### 8.4 Agent 之前：确定性检查

`before_agent` 每次调用开头跑一次，适合会话级检查——鉴权、限流、在任何处理开始前拦下不当请求：

```python
from typing import Any

from langchain.agents import create_agent
from langchain.agents.middleware import AgentMiddleware, AgentState, hook_config
from langgraph.runtime import Runtime

class ContentFilterMiddleware(AgentMiddleware):
    """确定性守护栏：拦下含禁用词的请求。"""

    def __init__(self, banned_keywords: list[str]):
        super().__init__()
        self.banned_keywords = [kw.lower() for kw in banned_keywords]

    @hook_config(can_jump_to=["end"])
    def before_agent(self, state: AgentState, runtime: Runtime) -> dict[str, Any] | None:
        if not state["messages"] or state["messages"][0].type != "human":
            return None
        content = state["messages"][0].content.lower()
        for keyword in self.banned_keywords:
            if keyword in content:
                return {
                    "messages": [{"role": "assistant", "content": "I cannot process this request."}],
                    "jump_to": "end",
                }
        return None

agent = create_agent(
    model="gpt-6.1-sol",
    tools=[search_tool, calculator_tool],
    middleware=[ContentFilterMiddleware(banned_keywords=["hack", "exploit", "malware"])],
)
```

装饰器写法等价：`@before_agent(can_jump_to=["end"])`，函数体相同。同一个位置还能当鉴权闸门：在钩子里读 `runtime.server_info`，跑在 Agent Server 上而 `server.user` 是 `None` 时直接 `raise ValueError("Authentication required")`。

### 8.5 Agent 之后：模型检查

`after_agent` 在返回用户之前对最终输出做一次校验，适合基于模型的安全检查、质量校验、对完整回复的合规扫描。官方的写法：中间件用 `init_chat_model("gpt-5.4-mini")` 准备一个评判模型，在 `after_agent` 里把最后一条 `AIMessage` 的内容交给它，只允许回答 `SAFE` 或 `UNSAFE`；判定不安全，就直接改写 `last_message.content`。

### 8.6 摆在哪一层

| 想拦什么 | 挂在哪 | 为什么 |
|---|---|---|
| 不该进来的请求 | `before_agent` | 一次调用只查一次 |
| 不该出去的回复 | `after_agent` | 看得到完整回复 |
| 不该执行的某一次工具调用 | `HumanInTheLoopMiddleware`（人）或 `wrap_tool_call`（代码） | 粒度到单次调用，看得到参数 |
| 敏感信息本身 | `PIIMiddleware` | 输入、输出、工具结果三处都能覆盖 |

## 九、MCP 接入

### 9.1 适配器与安装

`MCPAdapter` 把 MCP 服务器发布的工具发现出来，适配成 LangChain 工具，直接交给 `create_agent`。它建在 FastMCP 之上，传输推断、协议协商、连接管理、鉴权都由 FastMCP 处理。`langchain.mcp` 命名空间需要 `langchain[mcp]>=1.4.0`，目前是 beta：导入时每个进程会抛一次 `LangChainBetaWarning`，API 可能变。

```bash
pip install "langchain[mcp]"
# 或
uv add "langchain[mcp]"
```

### 9.2 目标类型与传输

适配器按你给的目标推断传输方式。进程内服务器、stdio 上的本地脚本、远程 URL，差别只在目标本身：

| 目标 | 传输 | 说明 |
|---|---|---|
| `str` | Streamable HTTP | 必须是 `http` / `https` URL |
| `Path` | stdio | 脚本路径，每个适配器一个子进程，如 `MCPAdapter(Path("weather_server.py"))` |
| `FastMCP` 实例 | 进程内 | 没有子进程、没有 socket，适合测试 |
| `StreamableTransport` | — | 预先配好的传输对象 |
| `MCPConfig` 字典 | 多种 | `{"mcpServers": {...}}`，多个服务器共用一个适配器 |
| `fastmcp.Client` | — | 传输、缓存、协议协商全部自己控制 |

字符串目标有一条硬规矩。FastMCP 解析字符串时先试探它是不是文件系统路径，再试探它是不是 URL，所以一个指向现存 `.py` 或 `.js` 文件的字符串，会被当成子进程启动。字符串又是目标最常来自配置、甚至来自模型的形式，所以 `MCPAdapter` 干脆拒绝不像 URL 的字符串。脚本路径请用 `Path` 包起来。

### 9.3 工具加载

在上下文里 `list_tools()`，把工具交给 `create_agent`。工具持有客户端，所以出了 `async with` 之后 Agent 仍然可用。官方的演示对象是它自己的文档服务器：

```python
from langchain.agents import create_agent
from langchain.mcp import MCPAdapter

async def main():
    async with MCPAdapter("https://docs.langchain.com/mcp") as adapter:
        tools = await adapter.list_tools()
        agent = create_agent("claude-sonnet-5", tools)
        return await agent.ainvoke(
            {"messages": [{"role": "user", "content": "How do I add short-term memory to a LangChain agent?"}]}
        )
```

这个文档 MCP 服务器公开、不需要 API key，暴露三个工具：`search_docs_by_lang_chain`（搜相关的指南、how-to 和示例）、`query_docs_filesystem_docs_by_lang_chain`（通过虚拟文件系统读或搜文档，支持 `rg`、`head`、`cat` 等命令）、`submit_feedback`（反馈文档问题）。不用自己写工具就能把 MCP 这条路跑通。

对 Agent 来说，适配来的工具和普通 LangChain 工具没区别：模型选工具，LangChain 调用它，结果以 `ToolMessage` 回到模型。工具产出分三种：

| 形态 | 到达 LangChain 的样子 | 怎么读 |
|---|---|---|
| 多模态内容 | 标准内容块：`text`、`image`、`file` | 遍历 `message.content_blocks`，按 `block["type"]` 分支；图片有 `base64`、`mime_type` |
| 结构化内容 | 挂在 `ToolMessage` 的 `artifact` 上，不混进给模型看的文本 | `message.artifact["structured_content"]`；类型是 `MCPToolArtifact`；工具没返回结构化内容时 `artifact` 是 `None` |
| 服务器报错（`isError=True`） | `ToolMessage`，`status="error"`，带服务器自己的消息 | 模型能读到并自我纠正 |

第三条有边界：服务器报的错以失败的 `ToolMessage` 到达模型，但传输或会话失败是直接抛异常的——模型没法对这类失败采取行动。

**用注解驱动人审。** 适配来的工具可能在 `metadata` 的 `mcp` 命名空间下带着 MCP 出处：`tool.annotations`（如 `read_only_hint`、`destructive_hint`）、`tool._meta`（服务器给的不透明元数据）、`server`（发布该工具的 MCP 实现的名称与版本）。每个嵌套字段都是可选的，读取要防御。有了注解，就能按服务器对工具的声明来设卡，不用把工具名写死：

```python
from langchain.agents import create_agent
from langchain.agents.middleware import HumanInTheLoopMiddleware
from langchain.agents.middleware.human_in_the_loop import InterruptOnConfig
from langchain.tools import BaseTool
from langchain.tools.tool_node import ToolCallRequest

def is_destructive(tool: BaseTool) -> bool:
    annotations = (tool.metadata or {}).get("mcp", {}).get("tool", {}).get("annotations", {})
    return annotations.get("destructive_hint", False)

async def gate_destructive_tools(server):
    async with MCPAdapter(server) as adapter:
        tools = await adapter.list_tools()
        destructive = {tool.name for tool in tools if is_destructive(tool)}

        def needs_approval(request: ToolCallRequest) -> bool:
            return request.tool_call["name"] in destructive

        gate = InterruptOnConfig(allowed_decisions=["approve", "reject"], when=needs_approval)
        return create_agent(
            "claude-sonnet-5",
            tools,
            middleware=[HumanInTheLoopMiddleware(interrupt_on={tool.name: gate for tool in tools})],
            checkpointer=InMemorySaver(),
        )
```

一份配置覆盖服务器暴露的所有破坏性工具。谓词还能看参数：同一个工具，安全输入直接放行，只有高风险输入才暂停，比如 `delete_file` 指向受保护路径。参数从 `request.tool_call["args"]` 读。恢复执行用 `Command(resume={"decisions": [{"type": "approve"}]})`。服务器在调用中途需要输入时，`MCPAdapter` 把 elicitation 以 LangGraph `interrupt` 的形式暴露出来。

### 9.4 连接管理

先选型。服务器形态和连接生命周期是两件独立的事，任何形态配任何生命周期。

| 需要什么 | 用 |
|---|---|
| 一个服务器 | URL、`Path` 或进程内目标 |
| 多个服务器共用一条连接 | `MCPConfig` 字典 |
| 多个服务器各要独立的鉴权、协议时代或连接池 | `ClientGroup` |

| 场景 | 模式 |
|---|---|
| 脚本、notebook、大多数 Agent | 在 `async with` 里发现工具，然后退出 |
| 一次运行里的多次工具调用共用一个会话 | 把适配器上下文包在 Agent 调用外面 |
| 部署环境里大量并发运行 | 每次运行都发现工具，但复用共享连接池和缓存 |

**生命周期。** `MCPAdapter` 是异步上下文管理器：进入时连接底层客户端，退出时释放连接。适配器返回的工具是可重入的：每次被调用，它自己打开客户端、跑完 MCP 调用、再释放，不管别处是否已经持有连接。所以一次 Agent 运行其实是「每次工具调用一个会话」，长时间运行的 Agent 不会在两次工具调用之间占着空闲连接，这也是工具在发现上下文退出后仍可调用的原因。想让多次调用共用一个会话，就在调 Agent 时保持适配器上下文打开，可重入的客户端会复用现有连接，不会再开一条。默认写法是在上下文里发现完就把 Agent 返回：

```python
async def build_agent(target):
    async with MCPAdapter(target) as adapter:
        tools = await adapter.list_tools()
        return create_agent("claude-sonnet-5", tools)
```

**多服务器。** `MCPConfig` 把多个服务器放在一条聚合连接后面。FastMCP 给每个工具加配置键前缀，两个服务器暴露同名工具也不会混：

```python
CONFIG = {
    "mcpServers": {
        "weather": {"command": "python", "args": ["/path/to/weather_server.py"]},
        "calc": {"command": "python", "args": ["/path/to/calc_server.py"]},
    }
}
# async with MCPAdapter(CONFIG) as adapter: tools = await adapter.list_tools()
# 工具名带前缀：weather_...、calc_...
```

每个后端独立寻址，机队可以混用传输（一个走 stdio，另一个走 HTTP）。但一条 `MCPConfig` 机队里的所有后端共享同一个协商出来的协议时代——塞进一个只支持 legacy 的服务器，整个机队都会降到 legacy 时代。各服务器需要独立的协议时代、鉴权、处理器或连接池时，用 `ClientGroup`：每个成员保有自己的那一份，组把每次调用路由回发布该工具的客户端，legacy 与现代服务器可以并排跑，工具按 `{server}_{tool}` 加命名空间：

```python
from fastmcp.client import Client
from fastmcp.client.group import ClientGroup

group = ClientGroup({
    "weather": Client(legacy_url, mode="legacy"),
    "calc": Client(modern_url, mode="auto"),
})
# async with MCPAdapter(group) as adapter: tools = await adapter.list_tools()
```

**部署扩容。** 服务大量运行的部署，应该每次运行发现工具，底下复用连接，别每个请求重连。在 `langgraph dev` 的 graph factory 里构建 Agent，每次运行都能拿到当前的工具目录，让共享连接池和响应缓存去吸收成本：工厂里用 `MCPConfig` 建适配器，`await adapter.list_tools(cache_mode="use")`，返回 `create_agent("claude-sonnet-5", tools)`。四条细则：

- graph factory 里带注解的参数类型和返回类型必须运行时可导入，不能只在 `TYPE_CHECKING` 下可见。`langgraph-api` 用 `typing.get_type_hints()` 给工厂分类，注解解析不了就注入一个 config 字典，而不是 runtime。
- 在 Agent Server 上，把工厂注册到 `langgraph.json` 里，而不是导出一张静态编译图。需要在运行前后做清理，或想用 `execution_runtime` 跳过 schema 与 state 读取时昂贵的 MCP 工作，用 context manager factory。
- 默认每个 FastMCP 客户端管理自己的 HTTP 连接，机队一大就是很多独立的池。要共用一个池，建一个全局的 `httpx2.AsyncHTTPTransport()`，用 `httpx2.AsyncBaseTransport` 的子类把它借给各客户端且不在 `aclose` 里关掉，再通过 `StreamableHttpTransport(url, httpx_client_factory=...)` 交给 `Client`。
- 缓存响应要按用户隔离，见 9.5。

**缓存。** FastMCP 可以缓存 `list_tools` 的结果，重复发现就不走网络。缓存是 opt-in 的，并且尊重服务器自己的缓存提示，所以只对声明了提示的现代（modern-era）服务器生效。

| `cache_mode` | 行为 |
|---|---|
| `"use"`（默认） | 有缓存且还在服务器的 TTL 提示内就用缓存，否则去取并存下来 |
| `"refresh"` | 向服务器取一份新的，重填缓存 |
| `"bypass"` | 完全跳过缓存 |

缓存本身和它的按主体隔离，配置在客户端上：`Client(cache=...)`。

### 9.5 鉴权

适配器把鉴权委托给 FastMCP，所以 `fastmcp.Client` 认的凭据都能用。凭据放在预构建的客户端上，再把客户端交给适配器。`auth` 接受三种值：bearer token 字符串、字面量 `"oauth"`、或任何 `httpx.Auth`。

| 场景 | 做法 |
|---|---|
| 服务器验证你预先申请的 token | `Client(url, auth=token)`，请求头带 `Authorization: Bearer <token>`，没有发现、浏览器、刷新这些步骤 |
| 服务器自己发凭据 | `Client(url, auth="oauth")`，FastMCP 跑完整的 OAuth 2.1 流程：发现、动态客户端注册、浏览器跳转、换 token |
| 一个 Agent 连多个服务器，各有各的凭据 | `ClientGroup`，每个客户端各设 `auth`，如 `"billing": Client(billing_url, auth="oauth")` 与 `"docs": Client(docs_url, auth=docs_token)` 并列 |
| 部署环境，每次运行以发起者的身份访问 | 在 graph factory 里按用户铸造凭据，见下 |

动态客户端注册的意思是客户端在运行时自己注册，不用你提前申请 client ID。OAuth 的 token 默认只放在内存里，所以每次运行都要重走一遍浏览器那一步。要跨运行持久化，传一个带 token 存储的预构建 `OAuth`：`OAuth(mcp_url="https://example.com/mcp", token_storage=...)`，再 `Client("https://example.com/mcp", auth=oauth)`。`MCPConfig` 机队里，每个服务器用同样的鉴权键。

**按用户。** 部署里，每次运行都应该以发起它的用户身份去访问 MCP 服务器，而不是共用一个凭据。两半：在 LangSmith Agent Server 上，自定义 auth handler 把进来的请求解析成用户身份，每次运行从 runtime 上读它；然后在 graph factory 里读用户身份，用按用户的 token 构建 MCP 客户端：

```python
from fastmcp.client import Client
from fastmcp.client.auth import BearerAuth

async def make_graph(runtime):
    user = runtime.user.identity if runtime.user is not None else "anonymous"
    auth = BearerAuth(token_for(user))  # 换取按用户的 token
    async with MCPAdapter(Client(CONFIG, auth=auth)) as adapter:  # CONFIG 是 mcpServers 配置字典
        tools = await adapter.list_tools()
        return create_agent("claude-sonnet-5", tools)
```

生产里 `token_for` 换成你部署里已有的东西：一个把会话换成按用户 token 的 OAuth 网关，或一个按身份跑授权码流程的 `fastmcp.client.auth` provider。缓存响应要按用户隔离，以验证过的身份为键，别让一个用户看到另一个用户的工具列表。

## 十、多 Agent

### 10.1 先问要不要

官方开篇就说：不是每个复杂任务都需要多 Agent，一个带对了工具（有时是动态工具）和提示词的单 Agent，往往能做到差不多的效果。开发者说「需要多 Agent」时，真正要的通常是三样东西之一：

- **上下文管理**：在不让上下文窗口爆炸的前提下提供专门知识。如果上下文无限大、延迟为零，把所有知识塞进一个提示词就行；正因为不是，才需要有选择地把相关信息浮现出来。
- **分布式开发**：不同团队独立开发维护能力，再按清晰的边界组合。
- **并行**：为子任务派出专门的 worker 并发执行。

特别值得上多 Agent 的三种情况：单 Agent 工具太多，选不对该用哪个；任务需要带大量上下文的专门知识（长提示词加领域专用工具）；要落实顺序约束，满足条件后才解锁某些能力。多 Agent 设计的中心是上下文工程——决定每个 Agent 看到什么信息。

五种模式：

| 模式 | 怎么运转 |
|---|---|
| Subagents | 主 Agent 把子 Agent 当工具调用，所有路由都经过主 Agent |
| Handoffs | 行为随状态变化；工具调用更新一个状态变量，触发路由或配置切换 |
| Skills | 专门的提示词和知识按需加载；单个 Agent 保持控制权 |
| Router | 一个路由步骤对输入分类，转给一个或多个专门 Agent，结果合成 |
| Custom workflow | 用 LangGraph 自定义执行流，混合确定性逻辑与 Agent 行为，把其它模式当节点嵌进来 |

官方选型评分（5/5 最强，`—` 为不支持）：

| 模式 | 分布式开发 | 并行 | 多跳 | 直接与用户交互 |
|---|:-:|:-:|:-:|:-:|
| Subagents | 5/5 | 5/5 | 5/5 | 1/5 |
| Handoffs | — | — | 5/5 | 5/5 |
| Skills | 5/5 | 3/5 | 5/5 | 5/5 |
| Router | 3/5 | 5/5 | — | 3/5 |

四个维度：分布式开发——不同团队能不能各自维护组件；并行——多个 Agent 能不能并发执行；多跳——支不支持连续调用多个子 Agent；直接与用户交互——子 Agent 能不能直接和用户对话。模式可以混用：subagents 架构可以调用「内部跑着自定义 workflow 或 router 的 Agent」的工具，子 Agent 也能用 skills 按需加载上下文。

### 10.2 调用次数对比

两个指标：模型调用次数（越多越慢、越贵，串行时尤甚）和处理掉的 token 总量。官方用「买咖啡」做了拆解，「再买一杯」指同一会话里的重复请求：

| 模式 | 一次性请求 | 「再买一杯」的第 2 轮 | 两轮合计 |
|---|:-:|:-:|:-:|
| Subagents | 4 | 4 | 8 |
| Handoffs | 3 | 2 | 5 |
| Skills | 3 | 2 | 5 |
| Router | 3 | 3 | 6 |

五个结论：

- Subagents 一次性多花一次调用，因为结果要经主 Agent 回流；这笔开销换来的是集中控制。
- Subagents 第 2 轮还是 4 次：它按设计是无状态的，主 Agent 维护对话上下文，子 Agent 每次从零开始。强上下文隔离的代价是重复整套流程。
- Handoffs 第 2 轮只要 2 次：对应的 Agent 从第 1 轮起一直处于激活状态，省掉了交接。
- Skills 第 2 轮也只要 2 次：技能上下文已经在对话历史里，不用重新加载。
- Router 第 2 轮还是 3 次：它无状态，每个请求都要一次 LLM 路由调用。把它包成有状态 Agent 里的一个工具可以优化。

官方的总结：有状态的模式（Handoffs、Skills）在重复请求上省 40% 到 50% 的调用。

### 10.3 Subagents（监督者模式）

主 Agent（常称 supervisor）把子 Agent 当工具调用来协调它们：决定调哪个、给什么输入、怎么合并结果。子 Agent 默认无状态，所有对话记忆由主 Agent 维护。这带来上下文隔离——每次子 Agent 调用都在干净的上下文窗口里工作，主对话不会被撑大。需要时也可以把主 Agent 的对话历史传给子 Agent。

四个特征：集中控制，所有路由经过主 Agent；子 Agent 不直接与用户交互，结果交回主 Agent（但可以在子 Agent 里用 `interrupt` 暂停、向用户收集输入或取得批准，主 Agent 仍是编排者）；子 Agent 即工具；主 Agent 一轮可以并行调多个子 Agent。

```python
from langchain.agents import create_agent
from langchain.tools import tool

subagent = create_agent(model="google_genai:gemini-4-hydrogen", tools=[...])

@tool("research", description="Research a topic and return findings")
def call_research_agent(query: str):
    result = subagent.invoke({"messages": [{"role": "user", "content": query}]})
    return result["messages"][-1].content

main_agent = create_agent(model="google_genai:gemini-4-hydrogen", tools=[call_research_agent])
```

主 Agent 在判断任务匹配工具的 `description` 时调用它，拿到结果继续编排。什么时候用：有多个彼此独立的领域（日历、邮件、CRM、数据库）；子 Agent 不需要直接和用户对话；想要集中控制工作流。只有几个工具的简单情况，用单 Agent。

五个设计决定：

| 决定 | 选项 |
|---|---|
| 同步还是异步 | 同步（阻塞）/ 异步（后台） |
| 工具形态 | 每个 Agent 一个工具 / 单一分发工具 |
| 子 Agent 规格 | 系统提示词 / 枚举约束 / 基于工具的发现（仅单一分发工具） |
| 子 Agent 输入 | 只给 query / 给完整上下文 |
| 子 Agent 输出 | 只要子 Agent 的结果 / 给完整对话历史 |

**监督者不是路由器。** supervisor 是完整的 Agent，维护对话上下文，跨多轮动态决定调哪些子 Agent；router 通常只是一个分类步骤，把请求派出去，自己不维护持续的对话状态。

| 模式 | 主 Agent | 适合 | 代价 |
|---|---|---|---|
| 同步（默认） | 等子 Agent 跑完 | 主 Agent 下一步依赖结果；任务有顺序依赖；子 Agent 失败应该阻断回复 | 简单，但用户在全部完成前看不到响应，长任务会冻结对话 |
| 异步 | 子 Agent 在后台跑，主 Agent 继续 | 任务独立、不该让用户干等、想并行跑多个任务 | 响应快，但更复杂 |

这里的「异步」不是 Python 的 `async` / `await`，而是主 Agent 启动一个后台任务（通常在另一个进程或服务里）后不阻塞地继续。异步要配三件套工具：启动任务（返回 job ID）、查状态（pending、running、completed、failed）、取结果。任务完成后通知用户的一种做法：弹一条通知，用户点它时发出一条 `HumanMessage`，比如「检查 job_123 并总结结果」。

工具形态二选一：**每个 Agent 一个工具**，对每个子 Agent 的输入输出做细粒度控制，代价是配置更多；**单一分发工具**，适合 Agent 很多、分布式团队、约定优于配置，组合更简单，单个 Agent 的可定制性更少。

### 10.4 Handoffs

核心机制：工具更新一个跨轮持久的状态变量（如 `current_step` 或 `active_agent`），系统读它来调整行为——换配置（系统提示词、工具），或者路由到另一个 Agent。既支持不同 Agent 之间的交接，也支持单个 Agent 内部的动态配置切换。四个特征：状态驱动；用工具做转移；每个状态的配置直接处理用户消息；状态跨轮持久。

什么时候用：要落实顺序约束，前置条件满足才解锁能力；Agent 要在不同状态下直接与用户对话；多阶段对话流。客服场景尤其有用，比如必须先收集保修 ID 再处理退款。

核心实现是一个返回 `Command` 的工具：

```python
from langchain.tools import ToolRuntime, tool
from langchain.messages import ToolMessage
from langgraph.types import Command

@tool
def record_warranty_status(status: str, runtime: ToolRuntime[None, SupportState]) -> Command:
    """Record warranty status and transition to next step."""
    return Command(
        update={
            "messages": [
                ToolMessage(content=f"Warranty status recorded: {status}", tool_call_id=runtime.tool_call_id)
            ],
            "warranty_status": status,
            "current_step": "specialist",  # 更新状态，触发转移
        }
    )
```

为什么要带 `ToolMessage`：LLM 调了工具，就在等一个响应。带上匹配 `tool_call_id` 的 `ToolMessage` 才补全这次请求-响应循环；没有它，对话历史就是畸形的。只要交接工具更新了 `messages`，就必须带。

两种实现：单 Agent + 中间件（动态配置），或多个 Agent 子图（不同的 Agent 作为图节点）。前者的完整写法分四步：

| 步骤 | 做什么 | 关键写法 |
|---|---|---|
| 1 | 定义带 `current_step` 的状态 | `class SupportState(AgentState)`，`current_step: str = "triage"` |
| 2 | 工具用 `Command` 更新 `current_step` | 见上面的 `record_warranty_status` |
| 3 | 中间件按 `current_step` 换配置 | `@wrap_model_call` 里读 `request.state.get("current_step", "triage")`，查一张「步骤到提示词和工具」的表，再 `request.override(system_prompt=..., tools=...)` |
| 4 | 跨轮持久化状态 | `create_agent(..., state_schema=SupportState, middleware=[...], checkpointer=InMemorySaver())` |

### 10.5 Router

一个路由步骤对输入分类，转给专门的 Agent。适合有明确的「垂直领域」——各自需要独立 Agent 的独立知识域。三个特征：分解 query；并行调用零个或多个专门 Agent；把结果合成一个连贯的回复。什么时候用：有明确的垂直领域；要并行查多个来源；想把结果合成一个合并的回复。用 `Command` 路由到单个 Agent，用 `Send` 并行扇出到多个 Agent：

```python
from typing import TypedDict
from langgraph.types import Command, Send

def route_query(state: State) -> Command:
    """路由到单个专门 Agent；classify_query 是你的分类逻辑。"""
    return Command(goto=classify_query(state["query"]))

class ClassificationResult(TypedDict):
    query: str
    agent: str

def fan_out(state: State):
    """并行扇出到多个专门 Agent。"""
    return [Send(c["agent"], {"query": c["query"]}) for c in classify_query(state["query"])]
```

无状态与有状态：

- **无状态**：每个请求独立路由，调用之间没有记忆。多轮对话看下面两种。
- **工具包装**（最简单）：把无状态 router 包成一个工具，让一个会话 Agent 来调。会话 Agent 负责记忆和上下文，router 保持无状态，省掉跨多个并行 Agent 管理对话历史的复杂度。写法是工具里 `workflow.invoke({"query": query})` 取回 `result["final_answer"]`，再交给 `create_agent(model, tools=[search_docs], system_prompt=...)`。
- **完整持久化**：要 router 自己维护状态，就用持久化存消息历史。路由到某个 Agent 时，从状态里取回之前的消息，有选择地放进它的上下文。

一条警告：有状态的 router 需要自定义历史管理。跨轮切换 Agent 时，各 Agent 的语气或提示词不同，对话对终端用户可能不流畅；并行调用时，要在 router 这一层维护历史（输入和合成后的输出），并在路由逻辑里利用它。多轮对话优先考虑 handoffs 或 subagents，两者的语义都更清楚。

**路由器 vs 子 Agent**：router 是一个专门的路由步骤（通常是一次 LLM 调用或规则逻辑），分类后派发，自己不维护对话历史、不做多轮编排，属于预处理；subagents 是主 Agent 在持续的对话里动态决定调哪些子 Agent，主 Agent 维护上下文，能跨多轮调多个子 Agent。输入类别清晰、想要确定性或轻量分类，用 router；要灵活的、能感知对话的编排，让 LLM 根据不断变化的上下文决定下一步，用 supervisor。

### 10.6 自定义 workflow

用 LangGraph 自己定义执行流，完全控制图结构：顺序步骤、条件分支、循环、并行，并把其它模式当节点嵌进来。每个节点可以是简单函数、一次 LLM 调用，或一个带工具的完整 Agent。什么时候用：标准模式都不合适；要把确定性逻辑和 Agent 行为混着用；复杂路由或多阶段处理。

```python
from typing import TypedDict
from langchain.agents import create_agent
from langgraph.graph import END, START, StateGraph

class State(TypedDict):
    query: str
    answer: str

agent = create_agent(model="openai:gpt-6.1-sol", tools=[...])

def agent_node(state: State) -> dict:
    result = agent.invoke({"messages": [{"role": "user", "content": state["query"]}]})
    return {"answer": result["messages"][-1].content}

workflow = (
    StateGraph(State)
    .add_node("agent", agent_node)
    .add_edge(START, "agent")
    .add_edge("agent", END)
    .compile()
)
```

官方的 RAG 示例把三类节点串成一条线（Rewrite → Retrieve → Agent），用 LangGraph 的 state 在步骤之间传结构化字段：

| 节点类型 | 做什么 | 关键写法 |
|---|---|---|
| 模型节点（Rewrite） | 用结构化输出改写 query，利于检索 | `model.with_structured_output(RewrittenQuery).invoke([...])` |
| 确定性节点（Retrieve） | 向量相似度检索，不涉及 LLM | `retriever = vector_store.as_retriever(search_kwargs={"k": 5})`，取 `doc.page_content` |
| Agent 节点（Agent） | 基于检索到的上下文推理，可以通过工具再取信息 | `agent.invoke(...)`，取 `result["messages"][-1].content_blocks` |

生产环境别用 `InMemoryVectorStore`，换持久化的向量库。

### 10.7 Skills

专门的提示词和知识按需加载，单个 Agent 保持控制权。技能主要是提示词驱动的专业化，Agent 按需调用。五个特征：提示词驱动；渐进式披露，按上下文或用户需要变得可用；团队分发，不同团队独立开发维护；轻量组合，比完整的子 Agent 简单；引用感知，技能可以引用脚本、模板和其它资源。

什么时候用：想要一个 Agent 带很多可能的专长；不需要在技能之间落实具体约束；不同团队需要独立开发能力。例子：编码助手（不同语言或任务的技能）、知识库（不同领域的技能）、创作助手（不同格式的技能）。

```python
from langchain.agents import create_agent
from langchain.tools import tool

@tool
def load_skill(skill_name: str) -> str:
    """Load a specialized skill prompt.

    Available skills:
    - write_sql: SQL query writing expert
    - review_legal_doc: Legal document reviewer
    """
    ...  # 从文件或数据库加载技能内容，返回技能的提示词和上下文

agent = create_agent(
    model="gpt-6.1-sol",
    tools=[load_skill],
    system_prompt="You are a helpful assistant. You have access to two skills: write_sql and review_legal_doc. Use load_skill to access them.",
)
```

三种扩展：

- **动态工具注册**：把渐进式披露和状态管理结合，技能加载时注册新工具。比如加载「database_admin」技能，既加专门上下文，又注册备份、恢复、迁移这些数据库专用工具。用的就是多 Agent 模式里通用的「工具更新状态，动态改变 Agent 能力」机制。
- **层级技能**：技能定义技能，形成树。加载「data_science」后出现 `pandas_expert`、`visualization`、`statistical_analysis` 三个子技能，各自可独立加载。
- **引用感知**：每个技能只有一个提示词，但提示词可以写明其它资产的位置以及何时该用。等这些资产相关时，Agent 知道它们存在，按需读进内存，同样遵循渐进式披露。

### 10.8 一张表收尾

| 你的处境 | 选 | 别选 |
|---|---|---|
| 工具太多、模型选错；领域彼此独立，子 Agent 不需要和用户对话 | Subagents | — |
| 必须按顺序收集信息，前置条件满足才解锁能力 | Handoffs | 无状态的 Router |
| 一个 Agent 要带很多专长，各团队独立维护 | Skills | Subagents（多一次调用） |
| 输入类别清晰，要并行查多个来源再合成 | Router | — |
| 顺序、分支、循环、并行混在一起，确定性步骤和 Agent 步骤交错 | Custom workflow | — |
| 只有几个工具 | 单 Agent | 任何多 Agent 模式 |
| 多轮对话里要换人接待 | Handoffs 或 Subagents | 有状态的 Router |

## 十一、与 LangGraph 的分工：什么时候不需要图

`create_agent` 返回的本来就是一张编译好的 LangGraph 图，中间件也跑在图里。所以问题不是「用不用图」，而是「要不要自己画图」。

| 情况 | 用 |
|---|---|
| 一个模型在循环里调工具直到做完，要在步骤前后加逻辑 | `create_agent` + 中间件 |
| 外围拓扑超出「循环直到做完」 | 自己画 `StateGraph`，把 Agent 当节点或子图 |

官方点名的三种「该画图」的情况：先对输入分类，再路由到几个 Agent 之一；并行扇出工作；用确定性步骤把多次 Agent 调用串起来。对照 10.1 的五种模式：subagents、skills、handoffs 的单 Agent 写法都不用你画图；router 和 custom workflow 通常要（把 router 包成工具的写法除外）。

判断口诀：控制流是不是一个循环？是，就用中间件；不是，就画图，再把这个循环原样嵌进去。图的部分见 `./06-LangGraph核心概念.md`、`./07-用LangGraph造Agent.md`、`./08-多Agent编排.md`；子图与检查点作用域见 `./09-持久化与人机协同.md`。

## 十二、两个常被漏掉的扩展点

### 12.1 结构化输出

`create_agent` 自动处理结构化输出：设好 schema，模型生成的数据被捕获、校验，放进 Agent 状态的 `structured_response` 键。

| `response_format` 取值 | 含义 |
|---|---|
| `ToolStrategy[Schema]` | 用工具调用实现结构化输出 |
| `ProviderStrategy[Schema]` | 用供应商原生的结构化输出 |
| schema 类型 | 按模型能力自动选策略 |
| `None` | 没有显式要求 |

直接传 schema 类型时：模型和供应商支持原生结构化输出（如 OpenAI、Anthropic、xAI）就用 `ProviderStrategy`，否则用 `ToolStrategy`。是否支持，`langchain>=1.1` 起从模型的 profile 数据动态读取；读不到就自己判断，或用 `init_chat_model("...", profile=custom_profile)` 手动指定。指定了工具时，模型必须支持同时使用工具和结构化输出。JSON Schema 字典必须包在显式的策略里，直接传不会被自动识别。

| | `ProviderStrategy` | `ToolStrategy` |
|---|---|---|
| 原理 | 供应商在 API 层强制 schema | 借用工具调用 |
| 适用 | 模型支持原生结构化输出时，这是可用时最可靠的方法 | 所有支持工具调用的模型 |
| `schema` | Pydantic 模型（返回校验后的实例）、dataclass（返回 dict）、`TypedDict`（返回 dict）、JSON Schema 字典（须含顶层 `title` 与 `description`） | 同左，另支持联合类型（模型按上下文选最合适的一个） |
| 其它参数 | `strict`：开启严格 schema 遵从，部分供应商支持，需 `langchain>=1.2` | `tool_message_content`：生成结构化输出时返回的工具消息内容；`handle_errors`：校验失败的处理，默认 `True` |

`handle_errors` 的取值：`True`，全部捕获并用默认错误模板；字符串，全部捕获并用这条消息；异常类型或其元组，只捕获这些类型；接收异常返回字符串的函数；`False`，不重试，异常直接往外抛。供应商原生不支持时，两种写法都会回落到工具调用策略。

```python
from pydantic import BaseModel, Field
from typing import Literal
from langchain.agents import create_agent
from langchain.agents.structured_output import ToolStrategy

class ProductReview(BaseModel):
    """Analysis of a product review."""
    rating: int | None = Field(description="The rating of the product", ge=1, le=5)
    sentiment: Literal["positive", "negative"] = Field(description="The sentiment of the review")
    key_points: list[str] = Field(description="The key points of the review.")

agent = create_agent(model="gpt-6.1-sol", tools=[], response_format=ToolStrategy(ProductReview))
result = agent.invoke({
    "messages": [{"role": "user", "content": "Analyze this review: 'Great product: 5 out of 5 stars. Fast shipping, but expensive'"}]
})
result["structured_response"]
# ProductReview(rating=5, sentiment='positive', key_points=['fast shipping', 'expensive'])
```

### 12.2 流式

流式能把四类东西送出来：Agent 进度（每步之后的状态更新）、LLM token、推理 token、自定义更新（如「已获取 10/100 条记录」）。三种 `stream_mode`：

| `stream_mode` | 内容 |
|---|---|
| `updates` | 每个 Agent 步骤之后的状态更新；同一步里有多个更新（比如多个节点）会分开流 |
| `messages` | 图里任何调用 LLM 的节点产生的 `(token, metadata)` 元组 |
| `custom` | 节点里用 stream writer 写出的自定义数据 |

官方建议新应用直接用事件流（event streaming）——LangChain v1.3 引入的类型化投影 API，为消息、值、工具调用、子图各给一个独立迭代器，不用再对 `stream_mode` 的分片做分支。调一次工具的 Agent，会依次看到：模型节点带工具调用请求的 `AIMessage`、工具节点的 `ToolMessage`、模型节点的最终回复。

```python
from langchain.agents import create_agent
from langchain_core.utils.uuid import uuid7
from langgraph.checkpoint.memory import InMemorySaver

def get_weather(city: str) -> str:
    """Get weather for a given city."""
    return f"It's always sunny in {city}!"

agent = create_agent(model="openai:gpt-6.1-sol", tools=[get_weather], checkpointer=InMemorySaver())
stream = agent.stream_events(
    {"messages": [{"role": "user", "content": "What is the weather in SF?"}]},
    config={"configurable": {"thread_id": str(uuid7())}},
    version="v3",
)
for kind, item in stream.interleave("messages", "tool_calls"):
    if kind == "messages":
        for token in item.text:
            print(token, end="", flush=True)
    else:
        print(f"\nTool call: {item.tool_name}({item.input})")
        for delta in item.output_deltas:
            print(delta, end="", flush=True)

final_state = stream.output
```

`thread_id` 与 `stream_mode` 无关，可以把 `context` 和它一起传。靠 `thread_id` 持久化对话历史要求 Agent 配了 `checkpointer`：Agent Server 上自动提供，本地要自己传。生产里都应该传 `thread_id`。流式与前端的细节在 `./14-流式与前端集成.md`。

## 十三、与 Claude Agent SDK 对照

本节只做机制层面的对照。Claude Agent SDK 一侧的钩子名、字段和参数，以 `../claude-code/24-Agent-SDK.md`、`../claude-code/07-Hooks.md` 和官方文档为准，这里不展开。

| 维度 | LangChain `create_agent` | Claude Agent SDK |
|---|---|---|
| 循环归属 | 你拿到的就是一张编译好的 LangGraph 图，可以拆开、当子图 | 循环封装在 SDK 里，你通过钩子、权限回调和配置去调它 |
| 介入方式 | 6 个钩子加 `@dynamic_prompt`；钩子能读改状态、改写请求、跳到 `end` | 生命周期钩子在固定事件点上触发，可以放行、阻断或补充上下文 |
| 改写发给模型的内容 | `request.override(messages=..., system_prompt=..., tools=...)` | 通过钩子注入上下文、修改工具输入 |
| 人审 | `HumanInTheLoopMiddleware`，四种决策，靠 interrupt + checkpointer | 权限机制加审批回调 |
| 记忆 | State（线程内）+ Store（跨线程）+ Runtime Context | 会话可持久化、可恢复；长期信息靠指令文件和技能 |
| 多 Agent | 五种模式自己搭 | 内置子 Agent 与技能，跨 Agent 的编排由你写 |
| 工具来源 | Python 可调用对象、LangChain 工具、MCP（`MCPAdapter`） | 内置工具集加 MCP 工具 |
| 出发点 | 一个最小的「模型 + 工具」循环，一切自己配 | 一个带整套内置工具的通用 Agent |

| 你的情况 | 选 |
|---|---|
| 要把 Agent 嵌进自己的图，精确控制状态与路由 | `create_agent` |
| 需要自由更换模型供应商，或在步骤之间换模型 | `create_agent` |
| 要的就是一个能直接干活的通用 Agent，在你的应用里调度它 | Claude Agent SDK |

## 十四、踩坑

| 症状 | 原因 | 解法 |
|---|---|---|
| 人机回路一中断就恢复不回来 | 没配 `checkpointer`，或恢复时没带同一个 `thread_id` | `create_agent(..., checkpointer=...)`，调用和恢复都传同一个 `config={"configurable": {"thread_id": ...}}`；生产用持久化 checkpointer |
| `interrupt_on` 里写了名字，却从不暂停 | 中间件按工具的 `.name` 匹配；`@tool("名字", ...)` 显式指定时，工具名不是函数名 | 核对工具的 `.name` |
| 想拒绝，模型却以为工具成功了 | 用 `respond` 去否决有副作用的工具，它的消息被当成成功的工具结果 | 否决一律用 `reject` |
| 点了 `reject`，工具还是执行了 | `when` 谓词在恢复时被再次求值，这次返回了 `False` | 谓词写成纯函数，对同一个调用永远给同一个结果 |
| 批量审批时抛 `ValueError` | batched 模式下，只有部分调用的 `when` 结果在恢复时变了 | 同上 |
| 改了工具参数后，工具被重复执行 | `edit` 时对原始参数改动太大，模型重新评估了思路 | 编辑要保守 |
| 分不清哪些工具消息是人造的 | `reject` 与 `respond` 的工具消息由中间件生成 | 用 `get_notification_metadata` 读，`source` 为 `hitl_interrupt_decision`（需 `langchain>=1.5.2`） |
| 配了重试和错误处理，重试却没发生 | 重试中间件放在了外层，异常先被转成消息；或重试的 `on_failure` 不是 `"error"` | 重试放内层（列表更靠后），并设 `on_failure="error"` |
| 模型拿到了内部细节 | `on_error` 里把原始异常文本拼了回去 | 只返回异常类型名 |
| 冒出弃用警告 | 用了 `on_failure='return_message'` 或 `'raise'` | 改用 `'continue'` 或 `'error'` |
| 交接后对话历史畸形 | handoff 工具的 `Command` 更新了 `messages`，却没带 `ToolMessage` | 带上 `tool_call_id=runtime.tool_call_id` 的 `ToolMessage` |
| 提前终止不按预期生效 | 钩子上漏了 `can_jump_to=["end"]` 声明 | 装饰器写 `@before_model(can_jump_to=["end"])`，类方法写 `@hook_config(can_jump_to=["end"])` |
| 用 `request.override` 改了消息，状态里却没变 | `override` 是瞬态的，只影响这次模型调用 | 要落盘就用节点式钩子返回 `dict`，或包裹式钩子返回 `Command` |
| 重试后状态更新丢了 | 外层让 `handler()` 跑了多次，前几次的 `Command` 被丢弃 | 别依赖被丢弃的那几次更新 |
| 给 `MCPAdapter` 传脚本路径字符串，被拒 | `str` 目标必须是 `http` / `https` URL | 脚本用 `Path("xxx.py")` |
| MCP 机队加了一个老服务器，新服务器的功能也不对了 | `MCPConfig` 机队共享一个协议时代 | 各服务器需要独立的协议时代、鉴权或连接池时，用 `ClientGroup` |
| 每个请求都要重新 `list_tools` | 缓存只对声明了缓存提示的现代服务器生效 | 用 `list_tools(cache_mode="use")`；缓存和按主体隔离用 `Client(cache=...)` 配 |
| 工具报错时 Agent 直接崩了 | 是传输或会话失败，不是服务器报的 `isError` | 前者直接抛异常，靠重试或回退中间件兜；后者已转成 `ToolMessage(status="error")` 给模型 |
| 每次运行都弹浏览器登录 MCP 服务器 | OAuth 的 token 默认只放在内存里 | 传带 `token_storage` 的预构建 `OAuth` |
| graph factory 里拿到的是 config 字典，不是 runtime | 类型注解只在 `TYPE_CHECKING` 下可导入，`typing.get_type_hints()` 解析不了 | 注解必须在运行时可导入 |
| 用户 A 看到了用户 B 的工具列表 | 按用户鉴权了，但缓存结果没按用户隔离 | 以验证过的身份为键隔离缓存 |
| 流式输出里 PII 漏了一半 | 没开 `apply_to_output=True`；或自定义检测器的匹配超过了 128 个字符 | 开输出检测（需 `langchain>=1.3.2`）；匹配长度控制在 128 字符以内 |
| 带 `thread_id` 流式，历史却存不下 | 没配 `checkpointer` | 本地显式传，如 `create_agent(..., checkpointer=InMemorySaver())` |
| 多 Agent 的调用次数比预期多 | Subagents 的结果要回流主 Agent，一次性请求多一次调用 | 单领域的一次性任务用 Handoffs、Skills 或 Router |

## 参考来源

以下均为 LangChain 官方文档，核实日期 2026-11-24：

- [Agents](https://docs.langchain.com/oss/python/langchain/agents.md)
- [Middleware overview](https://docs.langchain.com/oss/python/langchain/middleware/overview.md)、[Prebuilt middleware](https://docs.langchain.com/oss/python/langchain/middleware/built-in.md)、[Custom middleware](https://docs.langchain.com/oss/python/langchain/middleware/custom.md)
- [Runtime](https://docs.langchain.com/oss/python/langchain/runtime.md)、[Context engineering in agents](https://docs.langchain.com/oss/python/langchain/context-engineering.md)
- [Human-in-the-loop](https://docs.langchain.com/oss/python/langchain/human-in-the-loop.md)、[Long-term memory](https://docs.langchain.com/oss/python/langchain/long-term-memory.md)、[Guardrails](https://docs.langchain.com/oss/python/langchain/guardrails.md)
- [MCP](https://docs.langchain.com/oss/python/langchain/mcp.md)：[Tools](https://docs.langchain.com/oss/python/langchain/mcp/tools.md)、[Connections](https://docs.langchain.com/oss/python/langchain/mcp/connections.md)、[Authentication](https://docs.langchain.com/oss/python/langchain/mcp/auth.md)
- 多 Agent：[Subagents](https://docs.langchain.com/oss/python/langchain/multi-agent/subagents.md)、[Handoffs](https://docs.langchain.com/oss/python/langchain/multi-agent/handoffs.md)、[Router](https://docs.langchain.com/oss/python/langchain/multi-agent/router.md)、[Custom workflow](https://docs.langchain.com/oss/python/langchain/multi-agent/custom-workflow.md)、[Skills](https://docs.langchain.com/oss/python/langchain/multi-agent/skills.md)
- [Streaming](https://docs.langchain.com/oss/python/langchain/streaming.md)、[Structured output](https://docs.langchain.com/oss/python/langchain/structured-output.md)

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。