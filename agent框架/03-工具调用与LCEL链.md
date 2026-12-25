# 03 工具调用与 LCEL 链

> 对照本篇各官方来源核实于 2026-08-28；「@tool 的高级参数」一节增补核实于 2026-11-17；2026-11-24 复核：`@tool` 的参数、`ToolRuntime`、`create_agent` 下的工具执行与错误处理、LCEL 与旧链在 1.x 里的位置按 docs.langchain.com 现行页面重核，示例里的模型名与导入路径同步更新；`tool_choice`、LCEL 组合语义与输出解析器等条目本轮官方页面未覆盖，沿用上一轮核查记录；框架迭代较快，遇不一致以官方为准。

> [agent开发/01 最小可用 Agent](../agent开发/01-最小可用Agent.md) 看的是手法，本目录看的是封装：同样一套流程，框架各替你做了什么、又刻意留下了什么。

## 这一篇解决什么问题

[agent开发/01 最小可用 Agent](../agent开发/01-最小可用Agent.md) 手写过工具循环：四十行以内，四步走——声明工具、绑定模型、解析调用意图、执行回填。当时每一步都是亲手写的：手写 JSON Schema、手拼请求参数、手读各家形状不同的响应块、手维护「名字 → 实现」的注册表。这篇看 LangChain 把这四步各自标准化成了什么；以及工具循环之外，LCEL 这根竖线在 1.x 里还剩多少位置。

先上总账。手造四步与框架对应物一一对照——注意框架现在有两条路径，同一步在两条路径上的答案不一样，本篇每一节都在展开其中一格：

| 手造四步（agent开发/01） | 独立调用路径（`bind_tools`） | agent 路径（`create_agent`） |
|---|---|---|
| ① 声明工具：手写 name / description / input_schema 三字段 | `@tool`：类型注解推参数 schema，docstring 当工具描述 | 同左；带类型注解和 docstring 的普通函数也能直接传 |
| ② 绑定：请求里手工带上 tools 参数 | `model.bind_tools(tools)`，返回能发起调用的模型 | 别自己做：工具通过 `tools=` 交给 `create_agent` |
| ③ 解析意图：读 tool_use 块 / function_call 条目 | 返回 `AIMessage` 上的 `.tool_calls`，统一成 name / args / id | agent 内部处理 |
| ④ 执行回填：REGISTRY 查表执行、结果喂回 | 你执行：`tool.invoke(args)`，结果包成 `ToolMessage` 喂回 | agent 替你执行并回填；出错怎么办由中间件管 |

读法提示：独立调用路径上，前三步是框架做减法（少写代码），第四步它刻意不碰——谁执行、执不执行、结果要不要喂回，全由你的代码说了算；agent 路径上四步全包。手造过的价值就在这儿：一眼分清哪些是便利，哪些是边界。

**怎么验证**：读完本篇回头把表格右两列遮住，凭记忆填一遍，填不出的格子就是还没读懂的地方。

## 核心论点

- **`@tool` 把声明样板变成类型注解加 docstring**：类型注解是必需的，它定义输入 schema；docstring 默认就是工具描述，是提示词不是注释。
- **两条使用路径**：不在 agent 里，`model.bind_tools(...)` → `response.tool_calls` → 你执行 → `ToolMessage` 喂回；在 agent 里，`create_agent(model, tools=[...])` 替你执行并回填。两条路径别混用——`create_agent` 不收预先绑定过工具的模型。
- **`ToolRuntime` 是工具拿运行时信息的统一入口**：state、context、store、stream writer、执行信息都从 `runtime: ToolRuntime` 这个参数取；`config` 与 `runtime` 是保留字，别拿它当业务参数名。
- **在 agent 里，工具报错是中间件的事**：1.0 把工具错误处理挪到了带 `wrap_tool_call` 的中间件。
- **LCEL 的位置**：协议仍在 core，主线已不是它。新项目里，要循环用 `create_agent`，要自己画流程用 LangGraph，单向流水直接写直线代码或一根短链。

## 一、@tool：docstring 即工具描述

**为什么**：手造版最繁琐的是第一步——为一个函数手写一段 JSON Schema，name、description、input_schema 三字段平级，参数类型全靠手敲。这段样板和函数本身是重复信息：签名里明明写着 `a: int, b: int`。`@tool` 装饰器把这个重复干掉了。

**怎么做**：官方工具页的最小形状（来源：[Tools](https://docs.langchain.com/oss/python/langchain/tools)，2026-11-24 复核）：

```python
from langchain.tools import tool

@tool
def search_database(query: str, limit: int = 10) -> str:
    """Search the customer database for records matching the query.

    Args:
        query: Search terms to look for
        limit: Maximum number of results to return
    """
    return f"Found {limit} results for '{query}'"
```

三条约定值得单独点出：

- **类型注解是必需的**，不是建议——工具的输入 schema 就是靠它定义的。
- **docstring 不是注释，是提示词**。默认情况下函数的 docstring 就是工具的 description，模型靠这段话决定要不要调它。官方的要求是：有信息量，且简短。
- **函数体还是普通 Python**，单元测试照写。

工具名的约定：**用 `snake_case`**。官方 WARNING 写得很清楚：有些 provider 对带空格或特殊字符的工具名有问题，甚至直接拒绝；只用字母数字、下划线和连字符，跨 provider 兼容性最好。

被装饰的工具实现了 Runnable 接口，可以脱离模型直接执行（沿用 2026-08-28 的核查记录）：

```python
search_database.invoke({"query": "bob", "limit": 3})
# "Found 3 results for 'bob'"——就是函数的返回值
```

### 参数全表

| 参数 | 写法 | 管什么 | 什么时候用 |
|---|---|---|---|
| （第一个位置参数） | `@tool("web_search")` | 改工具名；默认取函数名 | 函数名对模型不够达意时 |
| `description` | `@tool("calculator", description="...")` | 覆盖自动生成的工具描述 | 要给模型更明确的调用指引时 |
| `args_schema` | `@tool(args_schema=WeatherInput)`；值可以是 Pydantic 模型，也可以是 JSON Schema 字典 | 完全接管输入 schema：字段描述、默认值、枚举 | 输入复杂、要约束时 |

官方的两个例子（来源同上）：

```python
@tool("web_search")  # Custom name
def search(query: str) -> str:
    """Search the web for information."""
    return f"Results for: {query}"

print(search.name)  # web_search
```

```python
@tool("calculator", description="Performs arithmetic calculations. Use this for any math problems.")
def calc(expression: str) -> str:
    """Evaluate mathematical expressions."""
    return str(eval(expression))
```

（第二个例子里把表达式交给 `eval` 只是官方的演示写法，真实项目别照抄——那等于把任意代码的执行权交了出去。）

`args_schema` 用 Pydantic 模型——约束与描述写在 `Field` 上：

```python
from pydantic import BaseModel, Field
from typing import Literal

class WeatherInput(BaseModel):
    """Input for weather queries."""
    location: str = Field(description="City name or coordinates")
    units: Literal["celsius", "fahrenheit"] = Field(
        default="celsius",
        description="Temperature unit preference"
    )
    include_forecast: bool = Field(
        default=False,
        description="Include 5-day forecast"
    )

@tool(args_schema=WeatherInput)
def get_weather(location: str, units: str = "celsius", include_forecast: bool = False) -> str:
    """Get current weather and optional forecast."""
    temp = 22 if units == "celsius" else 72
    result = f"Current weather in {location}: {temp} degrees {units[0].upper()}"
    if include_forecast:
        result += "\nNext 5 days: Sunny"
    return result
```

`args_schema` 用 JSON Schema 字典——不想引 Pydantic 的项目用这种：

```python
weather_schema = {
    "type": "object",
    "properties": {
        "location": {"type": "string"},
        "units": {"type": "string"},
        "include_forecast": {"type": "boolean"}
    },
    "required": ["location", "units", "include_forecast"]
}

@tool(args_schema=weather_schema)
def get_weather(location: str, units: str = "celsius", include_forecast: bool = False) -> str:
    """Get current weather and optional forecast."""
    temp = 22 if units == "celsius" else 72
    result = f"Current weather in {location}: {temp} degrees {units[0].upper()}"
    if include_forecast:
        result += "\nNext 5 days: Sunny"
    return result
```

两种写法的差别一眼可见：Pydantic 版能用 `Literal` 表达「只能是这两个值之一」，字段级描述跟着类型走；JSON Schema 版是手写的字典，官方示例里 `units` 只写了 `string`，枚举要自己补。

### 保留参数名：`config` 与 `runtime`

| 保留名 | 留给谁 | 用错了 |
|---|---|---|
| `config` | 框架内部向工具传 `RunnableConfig` | 运行时报错 |
| `runtime` | `ToolRuntime` 参数（访问 state、context、store） | 运行时报错 |

要拿运行时信息，就在签名里声明 `runtime: ToolRuntime`，别自己起名叫 `config` 或 `runtime` 的业务参数。`ToolRuntime` 的用法见第三节。

### 服务端工具

官方 NOTE 提了一句：有些聊天模型自带内置工具（联网搜索、代码解释器），由服务端执行。它和本篇讲的「你定义、你执行」的工具是两回事，细节以官方工具页为准。

**怎么验证**：单独 invoke 一次，拿到的是函数返回值——说明工具本身就是手造版里 REGISTRY 指向的那个函数，只是多了一层自动生成的 schema。再把 docstring 删掉或改成含糊一句，问模型同一个问题，观察它还知不知道该调它、参数给得对不对——「docstring 即提示词」这句话，一试便知。

## 二、三个待确认的参数：`handle_tool_error`、`return_direct`、`response_format`

本篇 2026-11-17 那轮核查记下的高级参数里，还有三项：`handle_tool_error`（工具抛异常时把异常文本回传给模型）、`return_direct`（工具结果直接作为最终答案）、`response_format="content_and_artifact"`（返回 content 与 artifact 二元组）。**本轮复核的官方工具页里没有它们**，所以这里不给写法，三项都以 reference.langchain.com 的 `@tool` API 参考为准。

能确认的是两件事：

- **工具错误处理的位置变了**。官方工具页现在的口径是：工具由 agent 使用（比如通过 `create_agent`），工具的错误处理通过中间件配置；迁移指南写得更具体——挪到了带 `wrap_tool_call` 的中间件。所以「不设 `handle_tool_error`，工具一抛异常整个链崩掉」这句要按新口径改写成：**在 agent 里，工具报错怎么办要在中间件里定，别指望工具自己兜底。**
- **不在 agent 里的手动循环，错误处理就是普通 Python**。你的代码执行工具、你的代码喂回结果，`try/except` 接住异常，把错误文本当工具结果喂回模型——这就是最朴素的那层兜底，下一节的 demo 里就这么写。

## 三、两条使用路径：手动 bind_tools 与 create_agent

**为什么**：`@tool` 收拾了第一步的声明样板，第二、三步接着磨人。绑定是把工具清单塞进请求；解析要读响应——Anthropic 在 content 里给 tool_use 块，OpenAI 给 function_call 条目，两家形状还不一样（agent开发/01 有张对照表）。LangChain 把这两步统一了，但「谁来执行」分出了两条路径。

### 路径 A：不在 agent 里，手动走完一轮

```python
# tool_round.py —— 声明、绑定、解析、手动执行、喂回，一轮
# 依赖：pip install -U langchain langchain-openai；跑之前 export OPENAI_API_KEY
from langchain.chat_models import init_chat_model
from langchain.messages import HumanMessage, ToolMessage
from langchain.tools import tool

@tool
def multiply(a: int, b: int) -> int:
    """Multiply a and b."""
    return a * b

model = init_chat_model("openai:gpt-6.1-sol")
model_with_tools = model.bind_tools([multiply])          # ② 绑定

messages = [HumanMessage("用工具算一下 2 乘 3")]
response = model_with_tools.invoke(messages)              # ③ 模型出意图

for tool_call in response.tool_calls:
    print(f"Tool: {tool_call['name']}")
    print(f"Args: {tool_call['args']}")
    print(f"ID: {tool_call['id']}")
# Tool: multiply / Args: {'a': 2, 'b': 3} / ID: xxx

call = response.tool_calls[0]                             # ④ 执行仍在你手里
try:
    result = multiply.invoke(call["args"])                # 本地执行，得到 6
except Exception as e:
    result = f"tool error: {e}"                           # 出错也当结果喂回去
print(result)

# ⑤ 喂回：结果包成 ToolMessage，id 对上账，带上原始 human 消息再问一次模型
follow_up = model_with_tools.invoke([
    *messages,
    response,                                             # 模型上一轮的意图原样带上
    ToolMessage(content=str(result), tool_call_id=call["id"]),
])
print(follow_up.text)                                     # 模型拿到 6，能用人话答「2 乘 3 等于 6」
```

> 预期效果：先打印调用意图的三个字段与本地结果 6；最后一行是用上工具结果的自然语言回答。

`response` 仍是 `AIMessage`——模型没有执行任何东西，它只是在消息里留了一段结构化意图：`name` 调哪个工具，`args` 是填好的参数，`id` 是这次调用的编号（回填结果时靠它对账，上面第 ⑤ 步用上了）。上一轮核查记录里这个字典还有第四个字段 `type`（值为 `tool_call`），本轮官方消息页只打印了前三个，以你所用版本的打印结果为准。拿它和手造版逐字段对一眼：这就是 Anthropic 的 tool_use 块与 OpenAI 的 function_call 条目在框架层的合流形态。

**这一步最容易漏**：`ToolMessage` 的 `tool_call_id` 必须和调用 ID 对上——官方示例的注释就写着 Must match the call ID。回填时把原始 human 消息一起带上，保证 human → ai（带 tool_calls）→ tool 的顺序完整。

三个配套细节：

（1）**`tool_choice` 强制出手**（沿用 2026-08-28 的核查记录，本轮未覆盖，以官方 Models 页的 Tool calling 一节为准）。写在 `bind_tools` 的参数里：`model.bind_tools([multiply], tool_choice="multiply")`。取值三档：auto（模型自己决定，默认）、any 或 required（必须调工具但不限定哪个，各厂商叫法不同）、具体工具名（必须调这一个）。调试与评测时很好用——把「模型今天想不想调工具」这个变量从实验里排掉。

（2）**与结构化输出同用有顺序约束**（同为上一轮记录）：先 `bind_tools` 再 `with_structured_output`；反着来会触发工具解析错误。`with_structured_output` 本体见 [02 篇](./02-模型接入与提示词模板.md)。

（3）**手动循环里第四步框架没接管**。工具是 Runnable，`tool.invoke(args)` 直接执行；组织结果、喂回消息列表、循环与护栏，仍然是你的代码。

**怎么验证**：打印 `response.tool_calls` 核对字段；再问一个与工具无关的问题，确认 `tool_calls` 里空空如也——官方消息页写明，没调工具时它为空。「模型出意图、不强制出手」这个心智模型就闭环了。

### 路径 B：在 agent 里，`create_agent` 替你走完循环

**为什么**要第二条路径：手动循环每加一个工具、每多一轮，喂回逻辑就要重写一遍。`create_agent` 的底层就是这条基础循环——调模型、让它选工具执行、直到它不再调工具为止（来源：[LangChain v1 migration guide](https://docs.langchain.com/oss/python/migrate/langchain-v1)，2026-11-24 复核）。

```python
# agent_tools.py —— agent 替你执行工具并回填
# 依赖：pip install -qU langchain "langchain[openai]"；跑之前 export OPENAI_API_KEY
from langchain.agents import create_agent

def get_weather(city: str) -> str:
    """Get weather for a given city."""
    return f"It's always sunny in {city}!"

agent = create_agent(
    model="openai:gpt-6.1-sol",
    tools=[get_weather],
    system_prompt="You are a helpful assistant",
)

result = agent.invoke(
    {"messages": [{"role": "user", "content": "What's the weather in San Francisco?"}]}
)
print(result["messages"][-1].content_blocks)
```

> 预期效果：agent 自行决定调用 `get_weather`，把结果回填进循环，再给出回答；终端打印最后的回复内容块。

官方这个示例传的是带类型注解和 docstring 的**普通函数**，没有加 `@tool`；要改名字、描述、参数 schema 时才用装饰器（第一节）。

**这一步最容易漏**：两条路径别混。`create_agent` 不再接受预先绑定过工具或配置的模型——迁移指南把它明确列为「不再支持」（来源同上）：

```python
# No longer supported
model_with_tools = ChatOpenAI().bind_tools([some_tool])
agent = create_agent(model_with_tools, tools=[])

# Use instead
agent = create_agent("gpt-5.4-mini", tools=[some_tool])
```

两条路径怎么选：

| 你的情况 | 用 |
|---|---|
| 要的就是「模型选工具 → 执行 → 回填 → 再决定」的循环 | 路径 B：`create_agent` |
| 流程由你的代码主导，只在某一步想让模型「填个参数」 | 路径 A：`bind_tools` + 手动执行 |
| 要自己控制每一轮喂什么回去、循环几轮、什么情况下停 | 路径 A；循环的形状本身要改就上 LangGraph |
| 工具执行出错要让模型看到并自己改 | 路径 B 加中间件（`wrap_tool_call`）；路径 A 自己 `try/except` |
| 需要在工具里读会话状态、上下文、长期记忆 | 路径 B：`ToolRuntime` 由框架注入（下一节）；路径 A 里没有 `ToolNode` 替你注入 |

## 四、ToolRuntime：工具拿运行时信息的统一入口

**为什么**：工具最强的形态，是能拿到运行时信息——对话历史、用户身份、跨会话的记忆。但这些东西不能当业务参数写进签名：写进去就会出现在发给模型的 schema 里，变成让模型来「填」用户 ID。官方的做法是把它们统一收进一个 `ToolRuntime` 参数：签名里声明 `runtime: ToolRuntime`，调用时由 `ToolNode` 自动注入，并且**对模型隐藏**。

`ToolRuntime` 上有什么（来源：Tools 页，2026-11-24 复核）：

| 部件 | 是什么 | 典型用法 | 怎么取 |
|---|---|---|---|
| State | 短期记忆：当前对话内可变的数据（消息、计数器、自定义字段） | 读对话历史、统计工具被调了几次 | `runtime.state` |
| Context | 调用时传入的不可变配置（用户 ID、会话信息） | 按用户身份个性化 | `runtime.context` |
| Store | 长期记忆：跨会话保留的数据 | 存用户偏好、维护知识库 | `runtime.store` |
| Stream Writer | 工具执行期间发实时更新 | 长任务给进度 | `runtime.stream_writer` |
| Execution Info | 本次执行的身份与重试信息（thread ID、run ID、第几次尝试） | 取 thread / run ID，按重试状态调整行为 | `runtime.execution_info` |
| Server Info | 跑在 LangSmith Agent Server 上时的服务端元数据（assistant ID、graph ID、已认证用户） | 取 assistant ID、graph ID、用户信息 | `runtime.server_info` |
| Config | 本次执行的 `RunnableConfig` | 取回调、标签、元数据 | 属性名以官方 API 参考为准 |
| Tool Call ID | 本次工具调用的唯一标识 | 给日志和模型调用配对 | `runtime.tool_call_id` |

### 读状态（State）

```python
from langchain.tools import tool, ToolRuntime
from langchain.messages import HumanMessage

@tool
def get_last_user_message(runtime: ToolRuntime) -> str:
    """Get the most recent message from the user."""
    messages = runtime.state["messages"]

    # Find the last human message
    for message in reversed(messages):
        if isinstance(message, HumanMessage):
            return message.content

    return "No user messages found"
```

注意 `runtime` 参数对模型是隐藏的——模型在工具 schema 里只看得到业务参数。再带一个业务参数的例子就清楚了：

```python
@tool
def get_user_preference(
    pref_name: str,
    runtime: ToolRuntime
) -> str:
    """Get a user preference value."""
    preferences = runtime.state.get("user_preferences", {})
    return preferences.get(pref_name, "Not set")
```

官方的 WARNING 写的就是这个例子：模型只看得到 `pref_name`。

### 改状态：返回 `Command`

工具要改 agent 的 state（尤其是自定义字段），返回一个 `Command`，并在更新里带一条 `ToolMessage`，让模型看到工具的结果：

```python
from langchain.agents import AgentState
from langchain.messages import ToolMessage
from langchain.tools import ToolRuntime, tool
from langgraph.types import Command


class CustomState(AgentState):
    user_name: str


@tool
def set_user_name(new_name: str, runtime: ToolRuntime[None, CustomState]) -> Command:
    """Set the user's name in the conversation state."""
    return Command(
        update={
            "user_name": new_name,
            "messages": [
                ToolMessage(
                    content=f"User name set to {new_name}.",
                    tool_call_id=runtime.tool_call_id,
                )
            ],
        }
    )
```

**这一步最容易漏**：工具会更新 state 字段时，给这些字段定义 reducer。官方的理由是：模型可以并行调多个工具，同一个字段被并发的工具调用同时更新时，要靠 reducer 决定怎么解决冲突。

### 读上下文（Context）

Context 是调用时传进来的不可变配置。官方的完整示例（来源同上）：

```python
from dataclasses import dataclass

from langchain.agents import create_agent
from langchain.tools import tool, ToolRuntime
from langchain_core.utils.uuid import uuid7
from langchain_openai import ChatOpenAI
from langgraph.checkpoint.memory import InMemorySaver


USER_DATABASE = {
    "user123": {
        "name": "Alice Johnson",
        "account_type": "Premium",
        "balance": 5000,
        "email": "alice@example.com",
    },
    "user456": {
        "name": "Bob Smith",
        "account_type": "Standard",
        "balance": 1200,
        "email": "bob@example.com",
    },
}


@dataclass
class UserContext:
    user_id: str


@tool
def get_account_info(runtime: ToolRuntime[UserContext]) -> str:
    """Get the current user's account information."""
    user_id = runtime.context.user_id

    if user_id in USER_DATABASE:
        user = USER_DATABASE[user_id]
        return (
            f"Account holder: {user['name']}\n"
            f"Type: {user['account_type']}\n"
            f"Balance: ${user['balance']}"
        )
    return "User not found"


model = ChatOpenAI(model="gpt-6.1-sol")
agent = create_agent(
    model,
    tools=[get_account_info],
    context_schema=UserContext,
    checkpointer=InMemorySaver(),
    system_prompt="You are a financial assistant.",
)

thread_id = str(uuid7())
config = {"configurable": {"thread_id": thread_id}}
context = UserContext(user_id="user123")

result = agent.invoke(
    {"messages": [{"role": "user", "content": "What's my current balance?"}]},
    config=config,
    context=context,
)
print(result["messages"][-1].content_blocks)

result = agent.invoke(
    {"messages": [{"role": "user", "content": "What was my balance again?"}]},
    config=config,
    context=context,
)
print(result["messages"][-1].content_blocks)
```

三样东西各管一段：`context_schema=UserContext` 声明上下文的类型；`checkpointer` 负责持久化；`invoke` 时 `config=` 带 `thread_id`、`context=` 带本次的上下文对象。工具签名里的 `ToolRuntime[UserContext]` 则告诉类型检查器 `runtime.context` 是什么。

**`thread_id` 与 `context` 别混**（官方 NOTE 的口径）：`thread_id`（通过 `config={"configurable": {"thread_id": ...}}` 传）划定的是**会话**——消息历史与 checkpoint；`context` 带的是**每次运行**的数据，供工具和中间件在调用时读取。持久化要有 `checkpointer`。生产里通常是：每个会话一个稳定的 `thread_id`，每次 invoke 都带一个 `context` 对象。

### 长期记忆（Store）

`BaseStore` 提供跨会话的持久存储——存进去的数据在以后的会话里还能取到。按 namespace / key 组织（官方示例）：

```python
from langgraph.store.memory import InMemoryStore
from langchain.agents import create_agent
from langchain.tools import tool, ToolRuntime
from langchain_openai import ChatOpenAI

# Access memory
@tool
def get_user_info(user_id: str, runtime: ToolRuntime) -> str:
    """Look up user info."""
    store = runtime.store
    user_info = store.get(("users",), user_id)
    return str(user_info.value) if user_info else "Unknown user"

# Update memory
@tool
def save_user_info(user_id: str, name: str, age: int, email: str, runtime: ToolRuntime) -> str:
    """Save user info."""
    store = runtime.store
    store.put(("users",), user_id, {"name": name, "age": age, "email": email})
    return "Successfully saved user info."

model = ChatOpenAI(model="gpt-6.1-sol")

store = InMemoryStore()
agent = create_agent(
    model,
    tools=[get_user_info, save_user_info],
    store=store
)

# First session: save user info
agent.invoke({
    "messages": [{"role": "user", "content": "Save the following user: userid: abc123, name: Foo, age: 25, email: foo@langchain.dev"}]
})

# Second session: get user info
agent.invoke({
    "messages": [{"role": "user", "content": "Get user info for user with id 'abc123'"}]
})
```

> 预期效果（官方示例给出的回复）：第二次会话里 agent 答出 ID 为 `abc123` 的用户信息——姓名、年龄、邮箱都对得上。两次调用没有传 `thread_id`，靠的是 store 跨会话保留数据。

生产别用 `InMemoryStore`，换持久化实现（`PostgresStore`、`MongoDBStore`、`RedisStore`）。

### 进度流与执行信息

工具执行期间发实时更新，用 `runtime.stream_writer`：

```python
from langchain.tools import tool, ToolRuntime

@tool
def get_weather(city: str, runtime: ToolRuntime) -> str:
    """Get weather for a given city."""
    writer = runtime.stream_writer

    # Stream custom updates as the tool executes
    writer(f"Looking up data for city: {city}")
    writer(f"Acquired data for city: {city}")

    return f"It's always sunny in {city}!"
```

边界（官方 NOTE）：用了 `runtime.stream_writer` 的工具，必须在 LangGraph 的执行上下文里调用。

执行信息在 `runtime.execution_info`：

```python
from langchain.tools import tool, ToolRuntime

@tool
def log_execution_context(runtime: ToolRuntime) -> str:
    """Log execution identity information."""
    info = runtime.execution_info
    print(f"Thread: {info.thread_id}, Run: {info.run_id}")
    print(f"Attempt: {info.node_attempt}")
    return "done"
```

版本门槛：`execution_info` 与 `server_info` 都要 `deepagents>=0.5.0` 或 `langgraph>=1.1.5`。`server_info` 在工具不跑在 Agent Server 上时（本地开发、测试）是 `None`，取字段前先判空——官方示例里 `server.assistant_id`、`server.graph_id`、`server.user.identity` 都是在判空之后才读的。

### 旧写法：`InjectedState` 那一套

老项目里会见到的注入写法有四种：`InjectedState`、`InjectedStore`、`get_runtime()`、`InjectedToolCallId`。官方现在的建议是统一换成 `ToolRuntime`——一个显式的接口，通向 state、context、store 与执行元数据。对照（官方示例）：

```python
# Previous pattern
from langchain.tools import tool, InjectedState

@tool
def summarize(state: InjectedState) -> str:
    """Summarize the conversation."""
    messages = state["messages"]
    return f"Conversation length: {len(messages)} messages."
```

```python
# Recommended pattern
from langchain.tools import tool, ToolRuntime

@tool
def summarize(runtime: ToolRuntime) -> str:
    """Summarize the conversation."""
    messages = runtime.state["messages"]
    return f"Conversation length: {len(messages)} messages."
```

**怎么验证**：看一眼发给模型的工具 schema——上面几个带 `runtime` 的工具，schema 里都不该出现 `runtime`。再故意把一个业务参数命名成 `config`，看它报错，就记住了保留字。

## 五、LCEL 在现行版本里的位置

**为什么**要专门交代：竖线用顺手的人，容易以为它还是 LangChain 的主线。先说结论，再给依据。

- **协议仍在 core，没有弃用**。`|` 所依赖的 Runnable 协议是 `langchain-core` 的一部分（`RunnableConfig` 至今在 core 的 runnables 模块里）；1.0 迁移指南的搬迁清单里没有它。
- **被搬走的是链类**。`LLMChain`、`ConversationChain` 这些进了 `langchain-classic`；迁移指南让你去代码库里搜的旧模块是 `langchain.chains`、`langchain.retrievers`、`langchain.indexes`、`langchain.hub`——没有一个是 LCEL。
- **官方主线已经不以它为卖点**。1.0 发布说明的三项核心改进是 `create_agent`、标准内容块、精简命名空间；官方哲学页写明，2024-10 起「多于一次 LLM 调用的 AI 应用」首选 LangGraph，2025-10 所有链和 agent 被唯一的高层抽象取代。

一句话：**`|` 没有被弃用，但它从「LangChain 的主语法」退成了「core 里的一种组合手段」。**

哪些项目还在用：

- 0.x 时代用链类（`LLMChain` 等）的老项目——现在靠 `langchain-classic` 续命，或者正在迁；
- 用 `|` 把 prompt、model、parser 串成单向短链的项目——协议还在，代码照跑；
- 以检索流水线为主、用了旧 retriever 实现的项目——旧实现同样搬去了 `langchain-classic`。

新项目拿什么替代（前三行是官方口径，后两行是我的判断）：

| 你的流程 | 现行写法 | 依据 |
|---|---|---|
| 标准的模型—工具循环 | `create_agent` | 官方：1.0 造 agent 的标准方式 |
| 确定性步骤与 agentic 步骤混排、流程要自己画 | LangGraph | 官方：low-level orchestration framework |
| 多于一次模型调用、需要细粒度控制 | LangGraph | 官方哲学页：2024-10 起的首选 |
| 一次调用，输入有几个变量 | 直接 `model.invoke([SystemMessage(...), HumanMessage(...)])`，变量多再上 `ChatPromptTemplate` | 没有流转，不需要链 |
| 模板 → 模型 → 加工，确定性的单向流水，还想白拿 batch / stream | LCEL 短链照写 | 协议仍在 core；但别围着它做架构 |

### 竖线还在的时候怎么用

竖线背后是统一协议——所有组件都是 Runnable，`runnable1 | runnable2` 等价于 `RunnableSequence([runnable1, runnable2])`；不习惯运算符重载，就写 `runnable1.pipe(runnable2)`（沿用 2026-08-28 的 LCEL 概念页核查记录，本小节同）。

统一协议的回报是：链写一遍，几种调用形态全都有，不用为每个组件单独实现一遍：

| 方法 | 语义 |
|---|---|
| invoke | 单输入进，单输出出 |
| batch | 输入列表进，输出列表出，按输入顺序返回；默认线程池并行，`chain.batch(inputs, config={"max_concurrency": 4})` 控并发；另有 batch_as_completed，完成即返、带输入索引 |
| stream | 单输入进，generator 逐段 yield |

![LCEL 管道：prompt | model | parser 三组件竖线串成链，下挂 invoke / batch / stream 三种统一调用形态](../assets/lcel-pipeline.png)

图解：竖线只是语法糖，等价 RunnableSequence，每一段都是 Runnable——所以链写一遍，invoke 单进单出、batch 列表进出保序、stream 逐段吐字三种形态全部白送，异步再加 a 前缀即可。

异步版本全套加 a 前缀：ainvoke、abatch、astream、abatch_as_completed、astream_events。

**怎么做**：一条三组件链，末段放一个普通函数做输出加工——表达式里的函数会被自动转成 RunnableLambda：

```python
# lcel_stream.py —— prompt | model | 加工函数，三组件链 + 流式
# 依赖：pip install -U langchain langchain-openai；跑之前 export OPENAI_API_KEY
from langchain.chat_models import init_chat_model
from langchain_core.prompts import ChatPromptTemplate

prompt = ChatPromptTemplate([
    ("system", "你是一个极简答问助手，回答不超过一句话。"),
    ("user", "{question}"),
])
model = init_chat_model("openai:gpt-6.1-sol")

chain = prompt | model | (lambda msg: msg.text)     # 函数自动转 RunnableLambda

for chunk in chain.stream({"question": "一句话解释什么是工具调用"}):
    print(chunk, end="", flush=True)

print(chain.batch([
    {"question": "什么是 Agent？"},
    {"question": "什么是消息队列？"},
]))                                                  # 批量：按输入顺序返回列表
# 预期效果：答案一截一截蹦出来，而不是等全量返回；batch 一次拿到两个问题的回答列表。
```

有两处要特别说：末段读的是 `msg.text`（02 篇讲过三个内容属性怎么选）；`batch` 的输入是字典列表——链的第一段是模板，每个输入都得是 `{"question": ...}`，传字符串列表会失败。生产里末段更常放现成的输出解析器，有哪些可选以官方文档为准；这里用函数，是为了让「每一段都是 Runnable」看得见摸得着。

分叉也长在竖线语法里。除了构造器写法 `RunnableParallel({"answer": answer_chain, "keywords": keyword_chain})`，字典还可以直接写在表达式末尾：

```python
fanout = prompt | model | {"answer": 解析链, "keywords": 关键词链}  # 末段字典自动转 RunnableParallel
# 输出就是那个字典：{"answer": ..., "keywords": ...}，一次输入同时拿到两路结果
```

段与段为什么接得上？上一轮核查的 runnables 概念页给了输入输出速查：Prompt 吃 dictionary、吐 PromptValue；ChatModel 吐 ChatMessage；OutputParser 吐什么取决于具体 parser。上一段的输出接得上下一段的输入，链就成立。

**怎么验证**：跑上面的脚本，亲眼看 stream 逐段出字；换成 invoke 对比「等全量」与「边出边看」的体感。再给 batch 塞五个问题，确认返回仍是按输入顺序的列表——并行是白送的，顺序也没乱。最后拿速查表逐段检查 fanout：字典两路吃进去的都是 model 吐的 ChatMessage，对得上。

## 六、链与图的边界：单向用链，拐弯先想 agent

**为什么**：竖线用顺手了，容易产生「什么都能拼」的错觉。拼不出来的是控制流：链是流水线，数据直着流；一旦流程要拐弯——工具结果要喂回模型再决定下一步、失败要走另一条路、多个角色要协调、中间要卡住问人——竖线就不够了。

但「拐弯就上图」是旧答案。现在的口诀是 [01 篇](./01-LangChain全景与生态.md)的那句：**单向流水直接调模型；要回头，先用 `create_agent`；回路的形状要自己定，才上 LangGraph。** 展开成自查表：

| 你的流程 | 用什么 |
|---|---|
| 模板 → 模型 → 解析，数据单向流，一次调用 | 直线代码或 LCEL 短链 |
| 一次输入并行出多路结果 | LCEL + `RunnableParallel` |
| 工具循环：结果喂回、模型再决定下一步 | `create_agent`（标准循环）；循环的形状要自己改就上 LangGraph |
| 中间要卡住问人 | 先试 `HumanInTheLoopMiddleware`；审批流程要自己画上 LangGraph |
| 分支、失败换路 | LangGraph |
| 多个 agent 协作 | 先看 LangChain 的多 agent 子 agent 机制（[08 篇](./08-多Agent编排.md)）；交互图要自己画上 LangGraph |

顺手把边界外的事交代一句：不绑框架的动态编排与批量并行工程怎么做，我在新书《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》里各用一章展开，这里不抢戏。框架语境下记住分工就够：LangChain 管组件与 harness，LangGraph 管编排。

**怎么验证**：把流程画成箭头——所有箭头从左到右不回头，是链；有一支箭头绕回模型（「把结果再喂给它」），先问自己：这条回路就是标准的工具循环吗？是，`create_agent`；不是，LangGraph。拿这条口诀去看 [05 篇](./05-从AgentExecutor到LangGraph.md)的 AgentExecutor：它其实是把「回头箭头」封装成了黑盒——`create_agent` 是它的官方继任者。

## 踩坑清单

| 症状 | 原因 | 解法 |
|---|---|---|
| 工具定义就报错，或参数类型对不上 | 类型注解缺失——它是定义输入 schema 的依据，不是可选项 | 每个参数都写类型注解 |
| 换了一家 provider，工具调用莫名失败 | 工具名带空格或特殊字符，部分 provider 会出问题甚至拒绝 | 工具名用 `snake_case`，只用字母数字、下划线、连字符 |
| 模型不知道该不该调这个工具、参数老填错 | docstring 含糊——它就是工具描述，是提示词 | 把 docstring 写得有信息量且简短；要更强的指引用 `description=` |
| 工具一运行就报错，提示参数名被占用 | 业务参数用了保留名 `config` 或 `runtime` | 改名；要运行时信息就声明 `runtime: ToolRuntime` |
| 用户 ID 这类内部字段出现在工具 schema 里，变成让模型来填 | 把运行时信息当业务参数写进了签名 | 改从 `runtime.context` 或 `runtime.state` 取；`runtime` 参数对模型隐藏 |
| 带 `runtime` 参数的工具在 agent 之外手动调用，拿不到运行时信息 | 没有 `ToolNode` 替你注入 | 这类工具放进 agent 里用；单独测试时按官方 API 参考处理 |
| 工具里的 `stream_writer` 调用报错 | 工具不在 LangGraph 执行上下文里 | 放进 agent 或图里执行 |
| 读 `runtime.execution_info` 或 `runtime.server_info` 报属性不存在 | 版本不够 | 升到 `deepagents>=0.5.0` 或 `langgraph>=1.1.5` |
| 在 `runtime.server_info` 上取字段时崩 | 不在 Agent Server 上运行时它是 `None` | 先判空，再取 `assistant_id`、`graph_id`、`user.identity` |
| 多个工具同时改同一个 state 字段，结果互相覆盖 | 没给这个字段定义 reducer，并发更新的冲突没人裁决 | 在图 state 上为该字段定义 reducer |
| 把 `ChatOpenAI().bind_tools([...])` 的结果传给 `create_agent`，报错 | 1.0 的 `create_agent` 不再接受预先绑定的模型 | 工具走 `tools=`，模型传未绑定的模型或字符串 |
| agent 里工具抛异常，模型不知道发生了什么 | 错误处理没在中间件里配 | 用带 `wrap_tool_call` 的中间件决定错误怎么回给模型（[12 篇](./12-Agent与中间件.md)） |
| 手动循环喂回结果后，模型答非所问或报工具结果对不上 | `ToolMessage` 的 `tool_call_id` 与调用 ID 不一致，或消息顺序不完整 | `tool_call_id` 用 `tool_call["id"]`；原始 human 消息、带 tool_calls 的 AIMessage、ToolMessage 按序带上 |
| `chain.batch` 传字符串列表报错 | 链首是模板，输入必须是带槽位名的字典 | 传 `[{"question": ...}, {"question": ...}]` |
| 流式输出拿不到文字 | 末段读了形状不定的 `.content` | 读 `.text` |
| 老代码里的 `InjectedState`、`get_runtime()` 升级后行为变了 | 旧注入写法已被 `ToolRuntime` 取代 | 换成 `runtime: ToolRuntime`，见第四节的对照 |
| 按节点名 `"agent"` 过滤 agent 的流式事件，什么都收不到 | 节点名改成了 `"model"` | 改过滤条件 |

## 关联篇目

- [01 LangChain 全景与生态](./01-LangChain全景与生态.md)：口诀「单向流水直接调模型；要回头，先用 `create_agent`；回路的形状要自己定，才上 LangGraph」的出处。
- [02 模型接入与提示词模板](./02-模型接入与提示词模板.md)：`init_chat_model`、消息类型、`with_structured_output` 与 `response_format` 的正传。
- [12 Agent 与中间件](./12-Agent与中间件.md)：`wrap_tool_call` 等六个钩子的完整用法。
- [09 持久化与人机协同](./09-持久化与人机协同.md)：`checkpointer`、store 与人审的细节。
- [04 RAG 全家桶实战](./04-RAG全家桶实战.md)：组件最大集散地。
- [05 从 AgentExecutor 到 LangGraph](./05-从AgentExecutor到LangGraph.md)：把第四步自动化的两条路——黑盒与图。
- [01 最小可用 Agent](../agent开发/01-最小可用Agent.md)：手造四步原文——本篇对照表的左列。
- [工具设计](../agent开发/09-工具设计.md)：docstring、参数 schema 该怎么设计。

## 参考来源

- Tools（2026-11-24 复核）：https://docs.langchain.com/oss/python/langchain/tools
- Messages（2026-11-24 复核）：https://docs.langchain.com/oss/python/langchain/messages
- LangChain v1 migration guide（2026-11-24 复核）：https://docs.langchain.com/oss/python/migrate/langchain-v1
- What's new in LangChain v1（2026-11-24 复核）：https://docs.langchain.com/oss/python/releases/langchain-v1
- LangChain overview（2026-11-24 复核）：https://docs.langchain.com/oss/python/langchain/overview
- Philosophy（2026-11-24 复核）：https://docs.langchain.com/oss/python/langchain/philosophy
- Component architecture（2026-11-24 复核）：https://docs.langchain.com/oss/python/langchain/component-architecture
- Models · Tool calling 小节（2026-11-24 复核时正文未覆盖）：https://docs.langchain.com/oss/python/langchain/models#tool-calling
- `ToolRuntime` API 参考（2026-11-24 复核）：https://reference.langchain.com/python/langchain/tools/#langchain.tools.ToolRuntime
- LangGraph `ToolNode` API 参考（2026-11-24 复核）：https://reference.langchain.com/python/langgraph/agents/#langgraph.prebuilt.tool_node.ToolNode
- `@tool` API 参考（2026-11-17 核实）：https://reference.langchain.com/python/langchain-core/tools/convert/tool
- `init_chat_model` API 参考（2026-08-28 核实）：https://reference.langchain.com/python/langchain/chat_models/base/init_chat_model
- 旧站概念页（2026-08-28 核实，现已重定向）：Tool calling https://python.langchain.com/docs/concepts/tool_calling/ ；LCEL https://python.langchain.com/docs/concepts/lcel/ ；Runnables https://python.langchain.com/docs/concepts/runnables/ ；Structured outputs https://python.langchain.com/docs/concepts/structured_outputs/
- ChatPromptTemplate API 参考（2026-08-28 核实，旧站链接，现已重定向）：https://python.langchain.com/api_reference/core/prompts/langchain_core.prompts.chat.ChatPromptTemplate.html
- LangChain GitHub（2026-08-28 核实）：https://github.com/langchain-ai/langchain

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
