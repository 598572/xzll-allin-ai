# Deep Agents：把规划、虚拟文件系统、子代理和记忆装进同一个 Agent harness

> 对照 LangChain 官方文档 [Deep Agents overview](https://docs.langchain.com/oss/python/deepagents/overview) 及其子页（Quickstart、Customization、Backends、Permissions、Sandboxes、Browser use、Interpreters、Dynamic subagents、Context engineering、Memory、Skills、Subagents、Async subagents、Human-in-the-loop、Grading rubrics、Fault tolerance、Going to production、Profiles、ACP、AG-UI、Comparison）与 [Managed Deep Agents overview](https://docs.langchain.com/langsmith/python/managed-deep-agents-overview)（含 Quickstart、Deploy）核实，核实日期 **2026-11-24**；版本以官方为准。

## 0. 先划三条边界

- 文中的命令、参数、字段、路径、版本号，都出自文末「参考来源」里的官方页面。
- 标「推导」的段落是按机制做的推演，不是官方原文。
- 官方页面没展开的细节，我直接写「以官方为准」，不替官方补。

## 1. Deep Agents 是什么

Deep Agents 是 LangChain 给「复杂、多步任务」准备的 **agent harness**。官方定义只有一句：在 LangChain 和 LangGraph 之上，加上规划、一个用来装上下文的虚拟文件系统、子代理派发和长期记忆。

先给判断：**它不是让你画流程图的编排框架，而是一个已经会自己拆活、自己记事、自己查资料的 agent。** 你要做的是往里填领域——工具、提示、记忆、技能、后端、权限。

| 跑法 | 谁管运行时 | 选它的理由 |
|---|---|---|
| Managed Deep Agents（MDA） | LangSmith 托管 harness、Agent Server、沙箱、调度 | 不想管基础设施，直接上生产 |
| Deep Agents SDK（开源，自托管） | 你自己：自己的进程或容器，自定义 backend、store、checkpointer，或自己配的 Agent Server | 要最大的灵活性 |

两条路是同一个 harness。

**六项开箱即得的能力**

| 能力 | 落地方式 |
|---|---|
| 在环境里行动 | 通过工具调用、读写文件、执行代码 |
| 接入你的数据 | 在合适的时机加载记忆、技能、领域知识 |
| 管理越跑越大的上下文 | 摘要历史、卸载大结果 |
| 并行 | 派给通用或专用子代理，各自在隔离的上下文窗口里跑 |
| 人在回路 | 在关键决策点暂停，等人批准 |
| 越用越好 | 基于真实使用更新记忆、技能、提示 |

任务规划和技能是可选能力，用得上再叠。`deepagents` 是 PyPI 上的独立库，建在 LangChain 的 agent 核心积木上；运行时是 LangGraph，持久执行、流式、人机回路都是现成的。

### 为什么是 harness，而不是「又一层编排框架」

官方说得很直白：Deep Agents 和别的 agent 框架用的是**同一个核心工具调用循环**，区别在于它内建了一套让 agent 在真实任务上靠得住的能力。

三层各管一件事（推导）：

| 层 | 是谁 | 管什么 |
|---|---|---|
| 框架 | LangChain | 积木：模型、工具、消息、中间件 |
| 运行时 | LangGraph | 怎么跑：图、checkpoint、持久执行、流式、中断 |
| harness | Deep Agents | 怎么把活干好：一整套默认约定 |

harness 的能力分四组：

| 能力组 | 包含什么 |
|---|---|
| 执行环境 | 工具、虚拟文件系统、可选沙箱、REPL（解释器） |
| 上下文管理 | 技能、记忆、摘要、上下文卸载、提示缓存 |
| 委派 | 子代理派发、可选的任务规划 |
| 掌控 | 人机批准与中断 |

撑起「靠得住」的是四个支柱：

1. **规划。** 任务规划是可选能力；规划状态放在图状态里（AG-UI 的共享状态事件里就有 todos），要加自己的状态字段用 `state_schema`。规划工具的具体名称和参数以官方 Overview 的 Task planning 小节为准。
2. **文件系统就是上下文。** agent 用 `ls`、`read_file`、`write_file`、`edit_file`、`delete`、`glob`、`grep` 七个工具操作一套文件系统，背后是可插拔的 backend。中间结果写文件，大块工具输出卸载后再按需读回。
3. **子代理。** 脏活派出去，在隔离的上下文窗口里跑，主 agent 只收最终结果。
4. **详尽的系统提示。** 内建系统提示自带文件系统工具和子代理的使用指引，你写的自定义提示被前置在它前面。

**什么时候别用**：不需要这些内建能力的时候。官方给了两条替代——LangChain 的 `create_agent`，或自己写 LangGraph workflow。图和中间件的基础见 [./07-用LangGraph造Agent.md](./07-用LangGraph造Agent.md) 和 [./12-Agent与中间件.md](./12-Agent与中间件.md)。

## 2. 快速上手

### 2.1 安装

```bash
pip install deepagents
```

```bash
uv init
uv add deepagents
uv sync
```

Deep Agents 要求模型**支持工具调用（tool calling）**。

### 2.2 最小可跑示例

```python
from deepagents import create_deep_agent


def get_weather(city: str) -> str:
    """Get weather for a given city."""
    return f"It's always sunny in {city}!"


agent = create_deep_agent(
    model="openai:gpt-6.1-sol",
    tools=[get_weather],
    system_prompt="You are a helpful assistant",
)

result = agent.invoke(
    {"messages": [{"role": "user", "content": "what is the weather in sf"}]}
)
print(result["messages"][-1].content_blocks)
```

三件事：模型用 `provider:model` 字符串；工具就是普通 Python 函数，docstring 会被模型看到；入口是 `invoke`，入参是 `{"messages": [...]}`。

### 2.3 配 key

| 提供方 | 环境变量 |
|---|---|
| Google | `GOOGLE_API_KEY` |
| OpenAI | `OPENAI_API_KEY` |
| Anthropic | `ANTHROPIC_API_KEY` |
| OpenRouter | `OPENROUTER_API_KEY` + `TAVILY_API_KEY` |
| Fireworks | `FIREWORKS_API_KEY` + `TAVILY_API_KEY` |
| Baseten | `BASETEN_API_KEY` + `TAVILY_API_KEY` |
| Ollama | `OLLAMA_API_KEY` + `TAVILY_API_KEY`（本地跑要求本机 Ollama 在运行；云端推理用 Ollama 的 API key） |
| 其它 | `<PROVIDER>_API_KEY` + `TAVILY_API_KEY` |

Google、OpenAI、Anthropic 都有内建的网页搜索工具，不用额外装包、不用额外申请 key。用别的提供方，或者想用 Tavily 搜索，再装 `pip install tavily-python`。走 LangSmith LLM Gateway 的话，流量先经过 LangSmith 再到提供方，这时直接拿网关的 key 当 API key。

### 2.4 攒一个研究型 agent

官方 Quickstart 的四步：

1. 建搜索工具。优先用提供方的内建搜索；模型不支持再用 Tavily。
2. 调 `create_deep_agent`，传入搜索工具、`provider:model` 字符串（或初始化好的模型对象）和研究型系统提示。
3. （可选）接 LangSmith 追踪。
4. 拿一个示例查询跑一遍，打印最终回复。

第 2 步的骨架：

```python
from deepagents import create_deep_agent

agent = create_deep_agent(
    model="anthropic:claude-sonnet-5",
    system_prompt=(
        "You are a research assistant specializing in scientific literature. "
        "Always cite sources. Use subagents for parallel research on different topics."
    ),
    tools=[search, fetch_url],
    memory=["./AGENTS.md"],
    skills=["./skills/"],
)
```

`search` 和 `fetch_url` 是你的搜索与网页抓取工具，按 Quickstart 页的写法创建。第 3 步要你自己设四个环境变量：`LANGSMITH_AGENT_ID`、`LANGSMITH_AGENT_ENVIRONMENT`、`LANGSMITH_TRACING=true`、`LANGSMITH_API_KEY`。

用 AI 编程助手写 Deep Agents 代码时，官方给了两个提效手段：把 LangChain 文档的 MCP 服务（`docs-langchain`：`https://docs.langchain.com/mcp`；`reference-langchain`：`https://reference.langchain.com/mcp`）接给你的编码 agent；装 LangChain Skills（`npx skills add langchain-ai/langchain-skills --skill '*' --yes`）。

### 2.5 官方示例里出现的模型字符串

| 提供方 | 模型字符串 |
|---|---|
| Google | `google_genai:gemini-4-hydrogen` |
| OpenAI | `openai:gpt-6.1-sol` |
| Anthropic | `anthropic:claude-sonnet-5`、`anthropic:claude-sonnet-4-6`、`anthropic:claude-haiku-4-5` |
| OpenRouter | `openrouter:z-ai/glm-5.2` |
| Fireworks | `fireworks:accounts/fireworks/models/glm-5p2` |
| Baseten | `baseten:zai-org/GLM-5.2` |
| Ollama | `ollama:north-mini-code-1.0` |

模型名跟着官方文档走，别照抄本文。

## 3. 自定义：`create_deep_agent` 全参数

```python
create_deep_agent(
    model: str | BaseChatModel | None = None,
    tools: Sequence[BaseTool | Callable | dict[str, Any]] | None = None,
    *,
    system_prompt: str | SystemMessage | None = None,
    middleware: Sequence[AgentMiddleware[StateT_co, ContextT]] = (),
    subagents: Sequence[SubAgent | CompiledSubAgent | AsyncSubAgent] | None = None,
    skills: list[str] | None = None,
    memory: list[str] | None = None,
    permissions: list[FilesystemPermission] | None = None,
    backend: BackendProtocol | None = None,
    interrupt_on: dict[str, bool | InterruptOnConfig] | None = None,
    response_format: ResponseFormat[ResponseT] | type[ResponseT] | dict[str, Any] | None = None,
    state_schema: type[DeepAgentState] | None = None,
    context_schema: type[ContextT] | None = None,
    checkpointer: Checkpointer | None = None,
    store: BaseStore | None = None,
    debug: bool = False,
    name: str | None = None,
    cache: BaseCache | None = None
) -> CompiledStateGraph[AgentState[ResponseT], ContextT, InputAgentState, OutputAgentState[ResponseT]]
```

只有 `model` 和 `tools` 是位置参数，其余全是关键字参数。

| 参数 | 类型 | 默认值 | 何时用 |
|---|---|---|---|
| `model` | `str` / `BaseChatModel` / `None` | `None` | 必给，且要支持工具调用 |
| `tools` | `Sequence`，元素是 `BaseTool` / `Callable` / `dict` | `None` | 接你的业务能力和数据 |
| `system_prompt` | `str` / `SystemMessage` / `None` | `None` | 定义角色、行为、领域知识 |
| `middleware` | `Sequence[AgentMiddleware]` | `()` | 往栈里加或替换中间件（第 13 节） |
| `subagents` | `Sequence`，元素是 `SubAgent` / `CompiledSubAgent` / `AsyncSubAgent` | `None` | 委派任务（第 4 节） |
| `skills` | `list[str]` / `None` | `None` | 技能目录路径（第 12 节） |
| `memory` | `list[str]` / `None` | `None` | 启动时加载的 `AGENTS.md` 文件（第 11 节） |
| `permissions` | `list[FilesystemPermission]` / `None` | `None` | 文件系统的路径级访问控制（第 6 节） |
| `backend` | `BackendProtocol` / `None` | `StateBackend` | 文件存哪、谁能访问（第 5 节） |
| `interrupt_on` | `dict[str, bool 或 InterruptOnConfig]` / `None` | `None` | 工具调用前暂停等人批准（第 14 节） |
| `response_format` | `ResponseFormat` / `type` / `dict` / `None` | `None` | 结构化输出 schema |
| `state_schema` | `type[DeepAgentState]` / `None` | `None` | 自定义图状态 schema |
| `context_schema` | `type[ContextT]` / `None` | `None` | 每次运行的上下文 schema：用户 ID、API key、特性开关 |
| `checkpointer` | `Checkpointer` / `None` | `None` | 多轮持久化；人机回路和跨轮调用上限都要求它 |
| `store` | `BaseStore` / `None` | `None` | 跨线程的长期存储 |
| `debug` | `bool` | `False` | 语义以 API 参考为准 |
| `name` | `str` / `None` | `None` | 语义以 API 参考为准 |
| `cache` | `BaseCache` / `None` | `None` | 语义以 API 参考为准 |

### 3.1 系统提示

`system_prompt` 是**静态**的，每次调用都一样。三种需求三种做法：

| 需求 | 做法 |
|---|---|
| 固定的角色和行为 | 直接传 `system_prompt` |
| 提示依赖运行时上下文或 `runtime.store`（比如「你有管理员权限」对「你只有只读权限」，或从长期记忆取「用户偏好简洁回复」） | 用 `@dynamic_prompt` 构建上下文感知的指令；中间件里读 `request.runtime.context` 和 `request.runtime.store` |
| 针对某个提供方或模型微调组装后的提示 | 用 harness profile：`base_system_prompt` 整体替换基础提示，`system_prompt_suffix` 在末尾追加 |

一条省事的判断：**只有工具用到 context 或 `runtime.store` 时，不需要中间件。** 工具直接拿到 `ToolRuntime` 对象（含 `runtime.context` 和 `runtime.store`）。只有当工具要和一段更新的系统提示打包时，才加中间件。

### 3.2 模型

Deep Agents 能用任何 LangChain chat model，前提是支持工具调用。三种给法：

| 写法 | 例子 |
|---|---|
| `provider:model` 字符串 | `model="openai:gpt-6.1-sol"` |
| `init_chat_model` | `init_chat_model(model="google_genai:gemini-4-hydrogen", rate_limiter=rate_limiter)` |
| 具体 chat model 类 | `ChatOpenAI(model="gpt-6.1-sol")`、`ChatAnthropic(model="claude-sonnet-4-6")` |

给模型挂限流器见 18.5；按提供方或模型调整 harness 见第 19 节。

### 3.3 工具

| 要点 | 说明 |
|---|---|
| 形态 | `tools=` 接受 `BaseTool`、普通可调用对象、工具字典 |
| 最简写法 | 普通函数，docstring 就是工具描述（见 2.2） |
| 装饰器 | `langchain.tools` 的 `@tool`；`@tool(parse_docstring=True)` 会解析 docstring 里的 `Args:` 作为参数说明 |
| 拿运行时信息 | 工具直接收到 `ToolRuntime`，含 `runtime.context` 和 `runtime.store` |
| 中间结果不想回模型 | 别一次一次调工具，用解释器（第 9 节） |

### 3.4 结构化输出

主 agent 用 `response_format`。子代理字典里的 `response_format` 接受 Pydantic 模型、`ToolStrategy(...)`、`ProviderStrategy(...)` 或原始 schema 类型，设了之后父级收到的是 JSON，不是自由文本。解释器里的 `task()` 对应的是 `responseSchema`。

## 4. 子代理：把脏活隔离出去

子代理解决的是**上下文膨胀**。网页搜索、读文件、查库这类工具输出很大，几十次调用下来主 agent 的上下文就满了。子代理把这段过程关在自己的窗口里跑，主 agent 只收最终结果——不是产生结果的几十次工具调用。

| 该用 | 不该用 |
|---|---|
| 多步任务，过程会把主 agent 上下文搞乱 | 简单的单步任务 |
| 需要专门指令或工具的领域 | 需要保留中间上下文 |
| 需要不同的模型能力 | 开销大于收益 |
| 想让主 agent 只管高层协调 | |

### 4.1 默认子代理

Deep Agents 会自动加一个**同步**的 `general-purpose` 子代理，除非你已经提供了一个同名的同步子代理。它默认带文件系统工具，可以再加工具和中间件。

- 替换：传一个自己定义的、名字叫 `general-purpose` 的子代理。
- 改名或改提示：在当前 harness profile 上设 `general_purpose_subagent=GeneralPurposeSubagentProfile(...)`。
- 关掉：见 4.4。

### 4.2 自定义子代理

多数场景用字典（`SubAgent`），复杂工作流用 `CompiledSubAgent`。字典字段：

| 字段 | 类型 | 必填 | 继承 | 说明 |
|---|---|---|---|---|
| `name` | `str` | 是 | — | 唯一标识；主 agent 用它调 `task()`；会变成 `AIMessage` 和流式事件的元数据 |
| `description` | `str` | 是 | — | 主 agent 靠它决定派给谁，写具体、写动作 |
| `system_prompt` | `str` | isolated 模式必填 | 不继承 | isolated 子代理必须自己写，带上工具使用指引和输出格式要求 |
| `mode` | `"isolated"` / `"fork"` | 否 | — | 默认 `"isolated"`，只看到被派的任务；`"fork"` 继承父级的对话和系统提示 |
| `tools` | `list[Callable]` | 否 | 默认继承 | **一旦指定就整体覆盖**，只放必需的 |
| `model` | `str` / `BaseChatModel` | 否 | 默认继承 | `provider:model` 字符串或模型对象 |
| `middleware` | `list` | 否 | isolated 不继承主 agent 的自定义中间件 | 合并进同步子代理栈。例如放一个带 `tools` 白名单的 `FilesystemMiddleware`，单独收紧子代理的文件工具 |
| `interrupt_on` | `dict[str, bool 或 InterruptOnConfig]` | 否 | 默认继承，子代理的值覆盖父级 | 需要 checkpointer |
| `skills` | `list[str]` | 否 | 不继承；只有 `general-purpose` 继承主 agent 的技能 | 子代理跑自己的 `SkillsMiddleware`，技能状态完全隔离 |
| `response_format` | `ResponseFormat` | 否 | — | 设了之后父级拿到 JSON |
| `permissions` | `list[FilesystemPermission]` | 否 | 默认继承；**一旦设置就整体替换**父级的权限 | — |

isolated 和 fork 的区别：

| | `mode: "isolated"`（默认） | `mode: "fork"` |
|---|---|---|
| 看到的上下文 | 只有被派的任务 | 父级的对话和系统提示 |
| 你写的 `system_prompt` | 就是它的系统提示 | 父级系统提示保持不变；你写的指令随任务消息跟在继承来的对话之后，保住父级已缓存的提示前缀 |
| 自定义中间件 | 不继承 | 继承与覆盖规则以官方 Forked subagents 小节为准 |

fork 的用处（推导）：父级的提示和对话前缀原样复用，提示缓存能命中，适合「接着刚才的上下文再干一段、但别污染主上下文」的活。

```python
from deepagents import create_deep_agent

agent = create_deep_agent(
    model="openai:gpt-6.1-sol",
    subagents=[
        {
            "name": "reviewer",
            "description": "Reviews code for security issues, citing lines and severity",
            "system_prompt": "You are a security-focused code reviewer. Report issues with line numbers and severity.",
            "model": "anthropic:claude-haiku-4-5",
        },
        {
            "name": "researcher",
            "description": "Researches a topic on the web and returns a sourced summary",
            "system_prompt": "You are a web researcher. Always cite sources.",
            "tools": [search, fetch_url],
        },
    ],
)
```

本节讲的是**同步**子代理：supervisor 一直阻塞到子代理跑完，不能中途更新，也不能单独取消（不停掉 supervisor 的话）。

### 4.3 关掉子代理

想跑一个没有 `task` 工具的 agent，做两件事：

1. 在当前 harness profile 上设 `general_purpose_subagent=GeneralPurposeSubagentProfile(enabled=False)`。
2. 调 `create_deep_agent` 时 `subagents=` 不传任何同步子代理。

`SubAgentMiddleware`（和 `task` 工具）只在至少有一个同步子代理时才挂上。默认的和调用方提供的都没有，agent 就不带委派能力。异步子代理不受影响，它们走自己的中间件和工具。

别用 `excluded_middleware` 来做这件事：`SubAgentMiddleware` 是必需的脚手架，列进去会抛 `ValueError`。

### 4.4 异步子代理

supervisor 发起后台任务后立即返回，可以继续和用户交互，子代理并发地跑。supervisor 能随时查状态、追加指令、取消。在 Agent Server 上，子代理跑完、失败或需要输入时还会主动回报，supervisor 不必轮询。

| 维度 | 同步子代理 | 异步子代理 |
|---|---|---|
| 执行模型 | supervisor 阻塞到子代理完成 | 立即返回任务 ID，supervisor 继续 |
| 在哪跑 | supervisor 的运行内部 | 服务器上自己的线程（Agent Server 或其它 Agent Protocol 服务器） |
| 并发 | 并行但阻塞 | 并行且不阻塞 |
| 结果 | 作为工具结果返回 | Agent Server 上由子代理通知 supervisor；否则 supervisor 调 `check_async_task` |
| 任务中途更新 | 不支持 | `update_async_task` |
| 取消 | 不停 supervisor 就做不到 | `cancel_async_task` |
| 状态 | 无状态，调用之间没有持久状态 | 有状态，在自己的线程上跨交互维持 |
| 适合 | agent 应该等结果再继续的任务 | 长时间、复杂、要在聊天里交互式管理的任务 |

异步子代理跑在任何实现了 Agent Protocol 的服务器上，比如 LangSmith Agent Server 或自托管的 Agent Protocol 服务器。每个子代理独立于 supervisor 运行。通知和 webhook 需要 Agent Server。托管 agent 里用 `async: true` 开启。

```python
from deepagents import AsyncSubAgent, create_deep_agent

async_subagents = [
    AsyncSubAgent(
        name="researcher",
        description="Research agent for information gathering and synthesis",
        graph_id="researcher",
        # No url → ASGI transport (co-deployed in the same deployment)
    ),
    AsyncSubAgent(
        name="coder",
        description="Coding agent for code generation and review",
        graph_id="coder",
        # url="https://coder-deployment.langsmith.dev"  # Optional: HTTP transport for remote
    ),
]

agent = create_deep_agent(
    model="openai:gpt-6.1-sol",
    subagents=async_subagents,
)
```

| 字段 | 类型 | 必填 | 默认值 | 说明 |
|---|---|---|---|---|
| `name` | `str` | 是 | — | 唯一标识，supervisor 发起任务时用 |
| `description` | `str` | 是 | — | 它做什么，supervisor 据此决定委派给谁 |
| `graph_id` | `str` | 是 | — | Agent Protocol 服务器上的图 ID（或 assistant ID）。LangGraph 部署里必须与 `langgraph.json` 注册的图一致 |
| `url` | `str` | 否 | 不给 | 不给用 ASGI 传输（进程内）；给了用 HTTP 传输连远程服务器 |
| `headers` | `dict[str, str]` | 否 | — | 发给远程服务器的额外请求头，用于自托管服务器的自定义鉴权 |
| `mode` | `"isolated"` / `"fork"` | 否 | `"isolated"` | 启动时给子代理哪些对话上下文 |
| `update_strategy` | `"interrupt"` / `"enqueue"` | 否 | `"interrupt"` | 运行进行中，`update_async_task` 如何投递追加指令 |
| `webhook` | `str` | 否 | — | 该子代理每次运行结束时 Agent Server 调用的 URL |
| `notify_parent` | `bool` | 否 | `True` | supervisor 空闲时，子代理跑完或失败能否唤醒它 |

同机部署时，把所有图注册在同一个 `langgraph.json` 里：

```json
{
  "graphs": {
    "supervisor": "./src/supervisor.py:graph",
    "researcher": "./src/researcher.py:graph",
    "coder": "./src/coder.py:graph"
  }
}
```

配置了异步子代理后，`AsyncSubAgentMiddleware` 进栈，给 supervisor 五个工具：

| 工具 | 作用 | 返回 |
|---|---|---|
| `start_async_task` | 发起后台任务 | 立即返回任务 ID |
| `check_async_task` | 查任务当前状态 | 状态，加上结果、错误或它正在向用户要的东西 |
| `update_async_task` | 给任务发新指令 | 追加已开始或已入队的确认 |
| `cancel_async_task` | 停止任务 | 确认 |
| `list_async_tasks` | 列出跟踪中的任务，可按状态过滤 | 每个任务的状态（不含结果） |

supervisor 的模型像调普通工具一样调它们。线程创建、运行管理和状态持久化由中间件自动处理。多 agent 编排的通用套路见 [./08-多Agent编排.md](./08-多Agent编排.md)。

## 5. 文件系统后端：文件存在哪

七个文件工具（`ls`、`read_file`、`write_file`、`edit_file`、`delete`、`glob`、`grep`）都经过一个可插拔的 backend。沙箱 backend 和 `LocalShellBackend` 额外给一个 `execute` 工具。

| backend | 一行配置 | 存在哪 | 作用域 | 适合 |
|---|---|---|---|---|
| `StateBackend`（默认） | 不传 `backend` | LangGraph 图状态 | 线程内；靠 checkpoint 跨轮持久，不跨线程共享 | 草稿纸：写中间结果；大块工具输出自动卸载，再按需读回 |
| `FilesystemBackend` | `FilesystemBackend(root_dir="/Users/nh/Desktop/")` | 本地磁盘 | 受 `root_dir` 约束 | 让 agent 读写真实项目文件 |
| `StoreBackend` | `StoreBackend()` | LangGraph store | 跨线程持久 | 长期记忆、跨多次执行都适用的指令 |
| `ContextHubBackend` | `ContextHubBackend("my-agent")` | LangSmith Hub 仓库 | 持久 | 要持久文件，又不想单独配 LangGraph store |
| 沙箱 backend | `backend=sandbox` | 隔离环境 | 按提供方 | 跑代码、跑 shell（第 7 节） |
| `LocalShellBackend` | `LocalShellBackend(root_dir=".", env={"PATH": "/usr/bin:/bin"})` | 宿主机 | 无隔离 | 只在受控的开发环境里用 |
| `CompositeBackend` | 见下 | 按路由分发 | 默认线程内，`/memories/` 跨线程 | 把不同路径导向不同存储 |

**`StateBackend` 的三个细节：**

1. 文件存在当前线程的图状态里，靠 checkpoint 跨多轮持久。
2. 它是 supervisor 和子代理**共用**的：子代理写的文件在子代理跑完后仍留在图状态里，supervisor 和其它子代理都能继续读。
3. 它是为「在图里跑」设计的：在图运行之外直接调 backend 方法（比如 `state_backend.upload_files(...)`）不会立即生效，要等图执行才起作用。

**`CompositeBackend`：按路径路由。** `default` 接住没匹配上路由的路径，`routes` 是路径前缀到 backend 的映射。

```python
from deepagents import create_deep_agent
from deepagents.backends import CompositeBackend, StateBackend, StoreBackend

agent = create_deep_agent(
    model="openai:gpt-6.1-sol",
    memory=["/memories/AGENTS.md"],
    skills=["/skills/"],
    backend=CompositeBackend(
        default=StateBackend(),
        routes={
            "/memories/": StoreBackend(
                namespace=lambda rt: (rt.server_info.assistant_id,),
            ),
            "/skills/": StoreBackend(
                namespace=lambda rt: (rt.server_info.assistant_id,),
            ),
        },
    ),
)
```

`CompositeBackend` 转发前会**先剥掉路由前缀**。往 store 里写种子数据时，key 用 `/AGENTS.md`，不是 agent 看到的 `/memories/AGENTS.md`。

用 `FilesystemBackend` 时，官方建议外面套一层 `CompositeBackend`，把 agent 的内部数据（卸载的工具结果、对话历史）和你的项目文件分开。

**扩展：** 官方给了两条路——实现自定义 backend（要遵守 backend 协议），以及给 backend 加策略钩子（policy hooks）。策略钩子管自定义校验逻辑：限流、审计日志、内容检查，或者管住自定义工具。协议的完整方法清单以官方 Backends 页的 Protocol reference 为准。部署到 LangSmith Agent Server 时，store 会自动配好。

## 6. 权限规则：声明式地管住文件工具

`permissions=` 接一组 `FilesystemPermission` 规则，agent 的**内置文件工具**会遵守。需要 `deepagents>=0.5.2`。

### 6.1 管得到什么，管不到什么

| 管得到 | 管不到 |
|---|---|
| 内置文件工具：`ls`、`read_file`、`glob`、`grep`、`write_file`、`edit_file`、`delete` | 你自己写的工具 |
| | 访问文件系统的 MCP 工具 |
| | 沙箱 backend——它支持通过 `execute` 执行任意命令 |

所以 `permissions` 是「路径级的允许 / 拒绝」，**不是安全边界**。要隔离，上沙箱。要限流、审计、内容检查，或者要管自定义工具，用 backend 策略钩子。

### 6.2 规则结构

| 字段 | 类型 | 默认值 | 取值 |
|---|---|---|---|
| `operations` | `list[str]` | 必填 | `"read"` 覆盖 `ls`、`read_file`、`glob`、`grep`；`"write"` 覆盖 `write_file`、`edit_file`、`delete` |
| `paths` | `list[str]` | 必填 | glob 模式，支持 `**` 递归和 `{a,b}` 选择 |
| `mode` | `str` | `"allow"` | `"allow"`、`"deny"`、`"interrupt"` |

**求值规则：按声明顺序，第一条匹配上 `operations` 和 `paths` 的规则说了算；没有规则匹配，就放行。** 默认是宽松的。

只读 agent，拒绝一切写操作：

```python
from deepagents import FilesystemPermission, create_deep_agent

agent = create_deep_agent(
    model="openai:gpt-6.1-sol",
    permissions=[
        FilesystemPermission(
            operations=["write"],
            paths=["/**"],
            mode="deny",
        ),
    ],
)
```

规则顺序决定成败。具体规则放前面，宽泛规则放后面：

```python
# Correct: deny .env, allow workspace, deny everything else
correct_permissions = [
    FilesystemPermission(
        operations=["read", "write"],
        paths=["/workspace/.env"],
        mode="deny",
    ),
    FilesystemPermission(
        operations=["read", "write"],
        paths=["/workspace/**"],
        mode="allow",
    ),
    FilesystemPermission(
        operations=["read", "write"],
        paths=["/**"],
        mode="deny",
    ),
]

# Bug: /workspace/** matches .env first, so the deny never triggers
incorrect_permissions = [
    FilesystemPermission(
        operations=["read", "write"],
        paths=["/workspace/**"],
        mode="allow",
    ),
    FilesystemPermission(
        operations=["read", "write"],
        paths=["/workspace/.env"],
        mode="deny",  # never reached
    ),
    FilesystemPermission(
        operations=["read", "write"],
        paths=["/**"],
        mode="deny",
    ),
]
```

同一套写法可以举一反三：只放行 `/workspace/**` 就只留后两条；要保护一批文件，把拒绝规则的 `paths` 写成列表，比如 `["/workspace/.env", "/workspace/examples/**"]`。

只读记忆——agent 能读 `/memories/` 和 `/policies/`，但不能改，适合组织级策略和「只该由应用代码更新」的共享知识库：

```python
from deepagents import FilesystemPermission, create_deep_agent
from deepagents.backends import CompositeBackend, StateBackend, StoreBackend

agent = create_deep_agent(
    model="openai:gpt-6.1-sol",
    backend=CompositeBackend(
        default=StateBackend(),
        routes={
            "/memories/": StoreBackend(
                namespace=lambda rt: (rt.server_info.user.identity,),
            ),
            "/policies/": StoreBackend(
                namespace=lambda rt: (rt.context.org_id,),
            ),
        },
    ),
    permissions=[
        FilesystemPermission(
            operations=["write"],
            paths=["/memories/**", "/policies/**"],
            mode="deny",
        ),
    ],
)
```

### 6.3 `interrupt` 模式：写之前先问人

把 `mode` 设成 `"interrupt"`，匹配上的操作不再直接放行或拒绝，而是暂停等人批准。agent 对匹配规则的路径调用内置写工具（`write_file`、`edit_file`、`delete`）时，`create_deep_agent` 抛出人机回路中断，审批人可以批准、修改或拒绝。需要 `deepagents>=0.6.8`，而且**必须传 checkpointer**。

```python
from deepagents import FilesystemPermission, create_deep_agent
from langgraph.checkpoint.memory import InMemorySaver

agent = create_deep_agent(
    model="openai:gpt-6.1-sol",
    permissions=[
        # Pause for approval before writing anything under /secrets.
        FilesystemPermission(
            operations=["write"],
            paths=["/secrets/**"],
            mode="interrupt",
        ),
    ],
    # Interrupt mode requires a checkpointer to pause and resume.
    checkpointer=InMemorySaver(),
)
```

interrupt 规则会自动接进 agent 的人机回路中间件，和你传的 `interrupt_on` 合并，处理和恢复的方式与工具调用中断一样。

**锚定你的模式。** 用一个字面的开头段，比如 `/secrets/**` 或 `/projects/*/secrets/**`。批量工具（`ls`、`glob`、`grep`，以及对目录的 `delete`）只要搜索子树**可能**碰到规则的开头前缀就会触发，所以 `/**/secrets` 这种完全不锚定的模式会过度触发。

### 6.4 删除的两套语义

| 删什么 | 怎么判 |
|---|---|
| 目录（包括已有的空目录） | 全有或全无：检查目标和每一个子孙路径的 `write` 权限，任何一个被拒就整体拒绝，不会删掉半棵树 |
| 普通文件 | 精确匹配：解析方式和 `write_file`、`edit_file` 一样，按首次匹配求值。所以前面更窄的 `allow` 能压过后面的兜底 `deny`。需要 `deepagents>=0.7.3` |

## 7. 沙箱 backend：让 agent 安全地跑代码

在 Deep Agents 里，**沙箱就是一种 backend**。别的 backend 只暴露文件操作，沙箱 backend 多给一个 `execute` 工具。配上之后 agent 拿到三样东西：全部标准文件工具；在沙箱里跑任意 shell 命令的 `execute`；一道保护宿主机的边界。

为什么需要：你没法预测 agent 会做什么。隔离之后，它可以跑代码、碰文件、用网络，而不会动到你的凭据、本地文件和宿主机。agent 自主运行时，这层隔离是必需的。两类 agent 最受益：

- **编码 agent**：自主运行时用 shell、git、克隆仓库（不少提供方有原生 git API），跑 Docker-in-Docker 的构建测试流水线。
- **数据分析 agent**：加载文件、装 pandas / numpy 这类库、做统计计算、产出幻灯片。

Deep Agents Code（LangChain 的终端编码 agent）自带沙箱支持，用 `--sandbox` 标志，相关标志还有 `--sandbox-id`、`--sandbox-setup`。

### 7.1 可跑示例（LangSmith 沙箱）

LangSmith 提供第一方托管沙箱，直接从 LangSmith 界面或 SDK 使用，不需要第三方账号。

```bash
pip install langsmith
```

```python
from deepagents import create_deep_agent
from deepagents.backends import LangSmithSandbox
from langchain_anthropic import ChatAnthropic
from langsmith.sandbox import SandboxClient

client = SandboxClient()
ls_sandbox = client.create_sandbox()
backend = LangSmithSandbox(sandbox=ls_sandbox)

agent = create_deep_agent(
    model=ChatAnthropic(model="claude-sonnet-4-6"),
    system_prompt="You are a Python coding assistant with sandbox access.",
    backend=backend,
)
try:
    result = agent.invoke(
        {
            "messages": [
                {
                    "role": "user",
                    "content": "Create a small Python package and run pytest",
                }
            ]
        }
    )
finally:
    client.delete_sandbox(ls_sandbox.name)
```

模式是固定的：用提供方 SDK 建沙箱 → 包成 backend 类 → 传给 `create_deep_agent` → `try` / `finally` 里跑任务并清理。

### 7.2 提供方一览

| 提供方 | 安装 | backend 类 | 创建 | 清理 |
|---|---|---|---|---|
| LangSmith | `langsmith` | `LangSmithSandbox` | `SandboxClient()` → `client.create_sandbox()` | `client.delete_sandbox(ls_sandbox.name)` |
| Daytona | `langchain-daytona` | `DaytonaSandbox` | `Daytona().create()` | `sandbox.stop()` |
| E2B | `langchain-e2b` | `E2BSandbox` | `Sandbox.create()` | `e2b_sandbox.kill()` |
| Modal | `langchain-modal` | `ModalSandbox` | `modal.App.lookup("your-app")` → `modal.Sandbox.create(app=app)` | `modal_sandbox.terminate()` |
| Runloop | `langchain-runloop` | `RunloopSandbox` | `RunloopSDK(bearer_token=os.environ["RUNLOOP_API_KEY"])` → `client.devbox.create()` | `devbox.shutdown()` |
| Vercel | `langchain-vercel-sandbox` | 以官方为准 | 以官方为准 | 以官方为准 |

Runloop 的 backend 构造参数名是 `devbox`（`RunloopSandbox(devbox=devbox)`），其余都是 `sandbox=`。Backends 页还提到 AgentCore。这些示例假定你已经用提供方 SDK 建好了沙箱 / devbox 并配好了凭据；注册、认证和各家的生命周期细节见官方 Sandboxes 页的 Available providers。

## 8. 浏览器：让 agent 在网页上动手

浏览器能力给 agent 一个由工具操控的浏览器：打开页面、读渲染结果、点击、输入、截图。两类活最需要它：

- **没有公开 API 的操作**：订餐厅、走完结算流程、顺着链接跨站调研。
- **端到端测试**：通过 UI 给 Web 应用做 QA。LangChain 的开源编码 agent Open SWE 在每个线程里都带一个浏览器，改完代码就打开应用，在 UI 里验证。

### 8.1 两个部件

| 部件 | 选项 | 取舍 |
|---|---|---|
| 浏览器 | 本地：你机器上或沙箱里的 Chrome / Chromium | 能访问它自己环境里的 `localhost`，不需要提供方账号；Chrome 要你自己装、自己更新 |
| | 远程：云浏览器（如 Browserbase） | 与你的机器隔离；需要 API key；访问不了你机器或沙箱里的 `localhost` |
| 浏览器工具 | Stagehand v4（官方推荐） | 本地、远程浏览器都能接 |
| | Playwright MCP | 通过 MCP 适配器接入，命令是 `npx @playwright/mcp@latest` |
| | agent-browser CLI | 装在沙箱里，agent 通过 `execute` 跑 `agent-browser open`、`agent-browser snapshot` 这类命令 |

### 8.2 Stagehand 的三个工具

| 工具 | 作用 |
|---|---|
| `snapshot` | 读当前页面的无障碍树（accessibility tree），给可交互元素标上 ID |
| `run` | 对页面执行一批快照动作（`click`、`hover`、`fill`、`type`、`press`、`select`），或执行用了 Playwright 风格 `page`、`context`、`browser` 对象的 JavaScript |
| `screenshot` | 把渲染后的页面截成 PNG 或 JPEG |

元素 ID 只对当前页面的最新一次快照有效，所以 agent 每次导航后都要重新拍快照。

接入方式是 `langchain-stagehand` 的 `StagehandMiddleware`：把配置好的 Stagehand client 传给它，再放进 `middleware`。不需要 MCP server，不需要自定义工具定义，也不需要写浏览器系统提示——浏览器指引放在工具描述里，你的系统提示原样不动。

### 8.3 可跑示例（远程浏览器）

`langchain-stagehand` 需要 Python 3.11 或更高、LangChain 1.4.7 或更高、Stagehand 4.3.0 或更高。

```bash
pip install langchain-stagehand deepagents langchain-openai
export OPENAI_API_KEY="your-openai-api-key"
export BROWSERBASE_API_KEY="your-browserbase-api-key"
```

```python
import asyncio
import os

from deepagents import create_deep_agent
from langchain_stagehand import StagehandMiddleware
from stagehand import Stagehand, browserbase


async def main():
    browser = await browserbase.launch(api_key=os.environ["BROWSERBASE_API_KEY"])
    try:
        stagehand = await Stagehand.create(browser=browser)
        agent = create_deep_agent(
            model="openai:gpt-6.1-sol",
            middleware=[StagehandMiddleware(stagehand=stagehand)],
        )
        result = await agent.ainvoke({
            "messages": [{
                "role": "user",
                "content": (
                    "On opentable.com, find a table for two in San Francisco this Friday "
                    "at 7 PM. Stop before confirming, and report the restaurant, time, and booking link."
                ),
            }]
        })
        print(result["messages"][-1].content_blocks)
    finally:
        await browser.close()


asyncio.run(main())
```

三个要点：

- 必须用 `ainvoke` 或 `astream`，浏览器工具是异步的。
- 浏览器归你的应用管，用完自己关。跨多次运行保持打开，可以复用标签页和登录态。
- 快照可能很长。别让它挤占主 agent 的上下文——把浏览器工具交给一个子代理，主 agent 把浏览器任务委派出去。

### 8.4 浏览器作用域：线程级还是用户级

复用浏览器能保住 cookie 和登录态。选谁来共享这份状态：

| 作用域 | 含义 | 例子 |
|---|---|---|
| 线程级 | 一个对话一个浏览器 | 用测试账号验证一次 Web 改动，在同一对话里迭代时复用标签页和登录；别的对话拿到的是独立的浏览器，没有那些 cookie |
| 用户级 | 同一个已认证用户的多个对话复用登录状态 | 在一个线程里登录订票网站，换一个新线程再订一次 |

- **红线：不要在无关用户之间复用个人的浏览器会话。** 谁能让 agent 访问那个浏览器，谁就能以它已登录的账号行事。身份要用你应用鉴权层验证过的，别用提示词里塞进来的用户 ID。
- `StagehandMiddleware` 自己不选作用域，也不管会话存储，由你的应用决定传哪个 Stagehand client。同一作用域内的顺序运行复用同一个 client；并发的 agent 各给各的 client 和浏览器，免得导航互相打架。
- 浏览器状态**不在** LangGraph checkpoint 里。关闭或替换浏览器可能丢登录，网站也可能自己让登录过期。
- MDA 替你管线程和用户作用域，用户作用域下是每线程独立窗口、共享登录状态。

**用 LangSmith 沙箱里的 Chrome 测应用。** LangSmith 沙箱把应用和 Chrome 放在一起跑，浏览器能在 `localhost` 打开应用；agent 跑在你的机器上，通过 `LangSmithSandbox` backend 访问文件并使用 `execute` 工具。这个做法用的是 `execute` 里的 agent-browser，不是 MCP；每次 CLI 调用复用沙箱里名为 `qa` 的浏览器会话。你不需要 Browserbase 账号，也不需要本机有 Docker daemon。

## 9. 解释器（Interpreters）：用代码编排工具与子代理

解释器给 agent 一个**内存里的可编程工作区**。agent 写代码，运行时执行，只把相关的结果返回给模型；中间结果不进模型上下文。

先分清两个「写代码」的地方：沙箱是面向**环境**的代码优先方式（跑命令、装依赖、改文件）；解释器是面向 **agent 循环内部**的代码优先方式（组合工具、保存状态、决定什么回到模型）。

解释器目前是 **beta**，API 和生命周期可能随版本变化。

### 9.1 为什么需要它

普通工具调用有两个硬限制。第一，模型一轮能发多个工具调用，但这批调用在发出的那一刻就定死了：不能循环、不能按结果分支、不能重试、不能把上一个调用的输出喂给下一个，除非再来一轮。第二，每个结果都会回到模型上下文。让模型「把几百个条目各处理一遍」并不可靠，它倾向于只覆盖一部分样本。

解释器把「怎么编排」交给代码，模型只负责「做什么」。

### 9.2 什么时候用哪个

| 需求 | 用 |
|---|---|
| 一两个简单的外部调用 | 普通工具调用 |
| 纯内存的 JavaScript：循环、分支、重试、数据变换，不碰外部工具 | 解释器 |
| 从代码里编排大量外部工具调用（需要 PTC） | 解释器 + 程序化工具调用（PTC） |
| 大量独立的工作单元、多个视角、对大输入做递归分析 | 解释器 + 动态子代理 |
| shell 命令、装包、跑测试、要完整 OS 文件系统 | 沙箱 |

### 9.3 接入

```bash
pip install -U "deepagents[quickjs]"
```

```python
from deepagents import create_deep_agent
from langchain_quickjs import CodeInterpreterMiddleware

agent = create_deep_agent(
    model="openai:gpt-6.1-sol",
    middleware=[CodeInterpreterMiddleware()],
)
```

### 9.4 怎么运转

中间件给 agent 加一个 `eval` 工具。agent 需要时写一段 JavaScript 调 `eval`，不是你直接调解释器。代码在 QuickJS 里跑，变量可以在多次 `eval` 之间保留（取决于持久化 `mode`，默认 `mode="thread"`，同一线程跨轮保留）。它捕获 `console.log`、`console.warn`、`console.error`，并返回最后一个表达式的值。

```ts
const rows = [
  { team: "alpha", score: 8 },
  { team: "beta", score: 13 },
  { team: "alpha", score: 21 },
];

const totals = rows.reduce((acc, row) => {
  acc[row.team] = (acc[row.team] ?? 0) + row.score;
  console.log(`${row.team} score: ${acc[row.team]}`);
  return acc;
}, {});

totals;
```

默认情况下，解释器代码碰不到宿主的文件系统、网络、shell、包管理器和时钟。它能计算、持有状态、写 console，仅此而已。要往外走，只有三座桥：

| 桥 | 全局名 | 默认 | 作用 |
|---|---|---|---|
| 工具 | `tools` | 关 | 把白名单里的工具以异步函数暴露进解释器（PTC） |
| 子代理 | `task()` | 开（只要 agent 配了子代理） | 从代码里派发子代理 |
| 文件 | `fs` | 需显式开启 | 让解释器代码读写 agent 的 backend |

### 9.5 程序化工具调用（PTC）

PTC 把选定的工具放进解释器的全局 `tools` 命名空间。agent 用 `await` 调用，在代码里处理结果，模型只看到解释器的最终输出。它是模型无关的——由中间件实现，不依赖某家提供方的工具调用 API。工具名转成 camelCase，入参对象仍按工具自己的 schema：

```ts
const result: string = await tools.webSearch({
  query: "deepagents interpreters",
});
```

PTC 默认关闭，要在解释器中间件上给一份显式白名单才开。白名单参数名以官方 Interpreters 页的 Configuration 小节为准。

### 9.6 动态子代理

agent 同时有子代理和解释器中间件时，解释器暴露一个内建全局 `task()`，从代码里派发子代理。「审查 `src/routes/` 下每个文件」变成一个循环，确定性地扇出，不再靠模型一次选一个工具调用。

```python
from deepagents import create_deep_agent
from langchain_quickjs import CodeInterpreterMiddleware

agent = create_deep_agent(
    model="openai:gpt-6.1-sol",
    subagents=[{
        "name": "reviewer",
        "description": "Reviews code for security issues, citing lines and severity",
        "system_prompt": "You are a security-focused code reviewer. Report issues with line numbers and severity.",
    }],
    middleware=[CodeInterpreterMiddleware()],
)

result = agent.invoke({
    "messages": [{
        "role": "user",
        "content": "Run a workflow that reviews every file in src/routes/ and summarizes the top risks.",
    }]
})
```

`task()` 接三个入参：`description`（给子代理的提示）、`subagentType`（跑哪个已配置的子代理）、`responseSchema`（可选，结构化输出）。一次 `task()` 跑完一个完整的 agent 循环，解析为子代理的结果：

```ts
const review = await task({
  description: "Review src/auth/login.ts for auth issues. Cite line numbers.",
  subagentType: "reviewer",
  responseSchema: {
    type: "object",
    properties: {
      issues: { type: "array", items: { type: "object", properties: {
        file: { type: "string" }, line: { type: "number" },
        severity: { type: "string" }, description: { type: "string" },
      }}},
    },
  },
});

// With responseSchema, the result is already a typed value, so no JSON.parse is needed.
const critical = review.issues.filter((issue) => issue.severity === "high");
```

传了 `responseSchema`，拿到的已经是带类型的 JavaScript 对象，不要再 `JSON.parse`。

两个使用要点：

- **「workflow」这个词是个开关。** 解释器的系统提示把它当作信号：通过解释器组织工作，从代码里用 `task()` 扇出。想要动态编排就在请求里带上这个词；只想做一次直接委派，就平铺直叙地写。
- 常和 PTC 搭配：先用 `tools.*` 发现或筛选输入，再用 `task()` 派发。这也支撑递归语言模型（RLM）式的工作流——工作集留在解释器变量里，选取切片，调子代理，再综合结果。

动态子代理同样跑在 beta 的解释器运行时上。LangChain 的终端编码 agent `dcode` 自带代码解释器，动态子代理开箱可用。

## 10. 上下文工程：五类上下文各管什么

上下文工程就是：用对的格式，在对的时机，给 agent 对的信息和工具。Deep Agents 内建了跨长会话管理上下文的机制。

| 上下文类型 | 你控制什么 | 作用域 |
|---|---|---|
| 输入上下文 | 启动时进提示的内容：系统提示、记忆、技能 | 静态，每次运行都应用 |
| 运行时上下文 | 调用时传的配置：用户元数据、API key、连接信息 | 每次运行，会传播到子代理 |
| 上下文压缩 | 内建的卸载和摘要 | 自动，接近窗口上限时触发 |
| 上下文隔离 | 用子代理隔离重活，只把结果带回主 agent | 每个子代理，委派时 |
| 长期记忆 | 跨线程的持久存储（虚拟文件系统） | 跨会话持久 |

**输入上下文由四块拼成**

| 来源 | 加载方式 |
|---|---|
| 系统提示 | 你的自定义指令 + 内建的 agent 指引 |
| 记忆 | 配了就始终加载的 `AGENTS.md` |
| 技能 | 相关时才加载（渐进式披露） |
| 工具提示 | 内置工具和自定义工具的使用说明 |

**运行时上下文。** 用 `context_schema` 定形状，工具和中间件里通过 `runtime.context` 读，写法见 20.4。

**压缩：自动卸载与摘要。** 这部分不用你写代码。卸载：大块工具输出不留在消息历史里，落到文件系统，默认的 `StateBackend` 会自动驱逐，agent 需要时再一块一块读回。摘要：历史对话被摘要掉，对应的 `SummarizationMiddleware` 可以在 profile 里按名字排除。摘要的触发阈值和保留策略以官方为准。

**隔离。** 第三种手段不是「压缩」，是「别让它进来」：把重活委派给子代理，主 agent 只收结果（第 4 节）。

**自定义图状态。** 要往图状态里加字段，传 `state_schema`（类型 `type[DeepAgentState]`）。AG-UI 的共享状态事件（`STATE_SNAPSHOT`、`STATE_DELTA`）会把自定义键一并同步给前端。通用方法见 [../agent开发/10-上下文工程.md](../agent开发/10-上下文工程.md)。

## 11. 记忆：让 agent 跨会话学习

Deep Agents 把记忆做成一等公民，而且是以文件为载体的：agent 把记忆当文件读写，你用 backend 决定这些文件存在哪。

| | 短期记忆 | 长期记忆 |
|---|---|---|
| 范围 | 单次会话内：对话历史、草稿文件 | 跨会话 |
| 谁管 | agent 状态的一部分，自动管理，按线程经 checkpoint 隔离 | 你配：`memory=` + backend，跨线程经 store 持久 |

### 11.1 三步运转

1. **把 agent 指向记忆文件。** 创建 agent 时把路径传给 `memory=`。流程性记忆（告诉 agent「怎么做」某件事的可复用指令）走 `skills=`。backend 决定文件存在哪、谁能访问。
2. **agent 读记忆。** 启动时载入系统提示，或对话中按需读取。技能是按需的：启动时只读技能描述，任务匹配时才读完整文件。
3. **agent 更新记忆（可选）。** 学到新东西时，用内建的 `edit_file` 改记忆文件。更新可以发生在对话中（默认），也可以在两次对话之间通过后台整合（background consolidation）完成。不是所有记忆都可写：开发者定义的技能和组织策略通常是只读的。

### 11.2 两种作用域

| 模式 | 共享范围 | 命名空间 |
|---|---|---|
| agent 级 | 所有用户共享。agent 有自己的持久身份，越用越有经验；有写权限时还能学习和更新技能 | `(rt.server_info.assistant_id,)` |
| 用户级 | 每个用户隔离 | 如 `(rt.server_info.user.identity,)` |

agent 级的关键就是 backend 的命名空间：设成 `(assistant_id,)`，这个 agent 的每次对话都读写同一份记忆文件。配置见第 5 节的 `CompositeBackend` 示例。访问 `rt.server_info` 需要 `deepagents>=0.5.0`。

### 11.3 完整示例：种下记忆，跨两个线程验证

```python
from langchain_core.utils.uuid import uuid7

from deepagents import create_deep_agent
from deepagents.backends import CompositeBackend, StateBackend, StoreBackend
from deepagents.backends.utils import create_file_data
from langgraph.store.memory import InMemoryStore

store = InMemoryStore()  # Use platform store when deploying to LangSmith

# Seed the memory file
store.put(
    ("my-agent",),
    "/AGENTS.md",
    create_file_data("""## Response style
- Keep responses concise
- Use code examples where possible
"""),
)

# Seed a skill
store.put(
    ("my-agent",),
    "/langgraph-docs/SKILL.md",
    create_file_data("""---
name: langgraph-docs
description: Fetch relevant LangGraph documentation to provide accurate guidance.
---

# langgraph-docs

Use the fetch_url tool to read https://docs.langchain.com/llms.txt, then fetch relevant pages.
"""),
)

agent = create_deep_agent(
    model="openai:gpt-6.1-sol",
    memory=["/memories/AGENTS.md"],
    skills=["/skills/"],
    backend=CompositeBackend(
        default=StateBackend(),
        routes={
            "/memories/": StoreBackend(
                namespace=lambda rt: ("my-agent",)
            ),
            "/skills/": StoreBackend(
                namespace=lambda rt: ("my-agent",)
            ),
        },
    ),
    store=store,
)

# Thread 1: the agent learns a new preference and saves it to memory
config1 = {"configurable": {"thread_id": str(uuid7())}}
agent.invoke(
    {"messages": [{"role": "user", "content": "I prefer detailed explanations. Remember that."}]},
    config=config1,
)

# Thread 2: the agent reads memory and applies the preference
config2 = {"configurable": {"thread_id": str(uuid7())}}
agent.invoke(
    {"messages": [{"role": "user", "content": "Explain how transformers work."}]},
    config=config2,
)
```

几件事串起来了：`store.put` 写种子数据（key 是去掉路由前缀的后端相对路径）；`create_file_data` 把文本包装成文件数据；`store=store` 把 store 交给 agent；两个不同的 `thread_id` 模拟两次独立对话。

### 11.4 记忆与技能的分工

| | 记忆 | 技能 |
|---|---|---|
| 加载 | 始终注入，没有渐进式披露 | 渐进式披露 |
| 放什么 | 项目约定、用户偏好、每次对话都要遵守的关键准则 | 详细流程、领域内容 |
| 提醒 | 保持精简，否则上下文过载 | — |

只读记忆用权限规则封死写操作，见 6.2。

## 12. 技能（Skills）：按需加载的领域知识

技能把工作流、最佳实践、脚本、参考文档、模板打包成可复用的目录。agent 启动时只拿到一份摘要，相关时才去发现和读取里面的文件。好处有三个：避免上下文膨胀；跨 agent、跨项目共享；在一个 agent 里组合多个技能，各管一摊。Deep agent 的技能遵循 Agent Skills 规范。

### 12.1 四步接入

**第一步**，建一个顶层技能目录，比如 backend 根目录下的 `skills/`。

**第二步**，每个技能一个子目录，里面有 `SKILL.md`，也可以带脚本、参考文档、模板：

```text
skills/
└── langgraph-docs/
    ├── SKILL.md
    ├── scripts/
    │   └── fetch_docs.py
    ├── references/
    │   ├── api-patterns.md
    │   └── style-guide.md
    └── assets/
        ├── report-template.md
        └── schema.json
```

**第三步**，写 `SKILL.md`：YAML frontmatter（`name` 和 `description`）加 Markdown 指令。

```markdown
---
name: langgraph-docs
description: Use this skill for requests related to LangGraph in order to fetch relevant documentation to provide accurate, up-to-date guidance.
---

# langgraph-docs

## Overview

This skill explains how to access LangGraph documentation to help answer questions and guide implementation.

## Instructions

### 1. Fetch the documentation index

Use the fetch_url tool to read the following URL:
https://docs.langchain.com/llms.txt

This provides a structured list of all available documentation with descriptions.

### 2. Select relevant documentation

Based on the question, identify 2-4 most relevant documentation URLs from the index. Prioritize:

- Specific how-to guides for implementation questions
- Core concept pages for understanding questions
- Tutorials for end-to-end examples
- Reference docs for API details

### 3. Fetch and synthesize

Use the fetch_url tool to read the selected documentation URLs, then answer the user's question. Give a direct answer first, include the minimum necessary context, and link to the source pages rather than quoting long passages.
```

支撑文件（`scripts/`、`references/`、`assets/` 下的）要在 `SKILL.md` 里写清楚每个文件是什么、什么时候用——agent 是靠指令里的引用才发现这些文件的。

**第四步**，把技能目录传进去：

```python
from deepagents import create_deep_agent
from deepagents.backends.filesystem import FilesystemBackend

backend = FilesystemBackend(root_dir="./my-project")

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    backend=backend,
    skills=["./my-project/skills/"],
)
```

这是官方 Skills 页的原样写法。注意 Backends 页明确要求 `root_dir` 必须是绝对路径，两处不一致，实际使用以绝对路径为准、以官方为准。

### 12.2 `skills` 的规则

| 规则 | 说明 |
|---|---|
| 类型 | `list[str]`，技能来源路径 |
| 路径格式 | 必须用正斜杠，相对于 backend 的根 |
| 指向哪 | 指向「包含技能目录的目录」。直接指到带 `SKILL.md` 的那一层，不会加载 |
| 省略 | 不加载任何技能 |
| 默认 `StateBackend` | 用 `invoke(files={...})` 提供技能文件；内容用 `deepagents.backends.utils` 的 `create_file_data()` 包装，不支持原始字符串 |
| `FilesystemBackend` / `StoreBackend` | 先建 backend，调 `backend.upload_files()` 加文件，再传给 `create_deep_agent`。`FilesystemBackend` 用 `virtual_mode=True` 把路径限制在 `root_dir` 下；已经在 `root_dir` 磁盘上的技能不用上传 |
| 同名 | 后面的来源覆盖前面的（last one wins） |

同名覆盖是个有用的分层手段：基础技能放前面，项目专属版本放后面。

### 12.3 三级加载

| 级别 | 加载什么 | 何时 |
|---|---|---|
| 1 元数据 | `SKILL.md` frontmatter 里的 `name` 和 `description` | agent 启动时，每个配置的技能 |
| 2 指令 | 完整的 `SKILL.md` 正文 | 技能被调用时 |
| 3 资源 | `scripts/`、`references/`、`assets/` 下的支撑文件 | 调用后，指令引用到时 |

这就是**渐进式披露**。`SkillsMiddleware`（传了 `skills` 时进栈）负责前两级，第三级由模型完成：

1. **发现**（级别 1）：启动时扫描配置的技能路径，解析每个 `SKILL.md` 的 frontmatter，把 `name` 和 `description` 注入系统提示。
2. **读取**（级别 2）：agent 调用某技能时，通过 `read_file` 读完整的 `SKILL.md`。
3. **执行**（级别 3）：按技能指令行事，只在指令要求时才读支撑文件。

想让 agent 不用自己挑技能就拿到某技能的指令，可以把技能钉住（pin），配置写法以官方 Skills 页为准。

## 13. 中间件：往栈里加东西，或者换掉内置的

`middleware=` 传进来的中间件会合并进 Deep Agents 栈。规则只有一条，分两种情况：

| 你传的实例 | 落在哪 |
|---|---|
| `.name` 与某个内置条目相同 | 原地替换那个内置条目 |
| 其它 | 排在最后一个核心中间件之后、profile / 提示缓存 / 记忆之前 |

子代理栈是同样的合并规则。官方文档里能确认的栈内条目：

| 中间件 | 什么时候在栈里 |
|---|---|
| `FilesystemMiddleware`、内部权限中间件 | 必需的脚手架 |
| `SubAgentMiddleware`（带 `task` 工具） | 至少有一个同步子代理时 |
| `AsyncSubAgentMiddleware` | 配置了异步子代理时 |
| `SkillsMiddleware` | 传了 `skills` 时 |
| `HumanInTheLoopMiddleware` | 设了 `interrupt_on` 时；权限的 interrupt 规则会自动接进来 |
| `PatchToolCallsMiddleware` | 与人机回路同栈 |
| `SummarizationMiddleware` | 内建摘要中间件，可按名字排除 |
| profile、提示缓存、记忆 | 栈的尾部 |

完整的内置顺序以官方 Customization 页的 Full stack 小节为准。

### 13.1 三类常用的自定义中间件

**动态系统提示：`@dynamic_prompt`。** 提示依赖运行时上下文或 `runtime.store` 时用它，见 3.1。

**包住工具调用：`@wrap_tool_call`。**

```python
from collections.abc import Awaitable, Callable

from langchain.agents.middleware import wrap_tool_call
from langchain.messages import ToolMessage
from langchain.tools.tool_node import ToolCallRequest
from langgraph.types import Command


@wrap_tool_call
async def log_tool_calls(
    request: ToolCallRequest,
    handler: Callable[[ToolCallRequest], Awaitable[ToolMessage | Command]],
) -> ToolMessage | Command:
    print(f"Calling tool: {request.tool_call['name']}")
    result = await handler(request)
    print(f"Finished tool: {request.tool_call['name']}")
    return result
```

**容错中间件**：重试、错误转换、回退、调用上限，见第 18 节。

想完全从零攒一套 harness，官方有 Configure the harness 和 from-scratch 指南；中间件本身的机制见 [./12-Agent与中间件.md](./12-Agent与中间件.md)。

## 14. 人机回路：敏感操作先停下

有些工具调用很敏感，执行前得有人点头。Deep Agents 用 LangGraph 的中断能力实现人机回路，`interrupt_on` 决定哪些工具要审批。设了 `interrupt_on`，`HumanInTheLoopMiddleware` 就进栈。

| 审批人的选择 | 结果 |
|---|---|
| approve | 执行工具 |
| edit | 执行工具 |
| reject | 不执行，给模型一条 `ToolMessage` |
| respond | 不执行，给模型一条 `ToolMessage` |

### 14.1 三种配置

`interrupt_on` 是「工具名到配置」的字典，每个工具可以配成：

| 值 | 含义 |
|---|---|
| `True` | 开启中断，默认允许 approve、edit、reject、respond |
| `False` | 这个工具不中断 |
| `InterruptOnConfig` | 自定义配置，用 `allowed_decisions` 控制审批选项；Python 里还可以加一个可选的 `when` 谓词，只对特定调用中断 |

### 14.2 可跑示例

```python
from langchain.tools import tool
from deepagents import create_deep_agent
from langgraph.checkpoint.memory import MemorySaver


@tool
def remove_file(path: str) -> str:
    """Delete a file from the filesystem."""
    return f"Deleted {path}"


@tool
def fetch_file(path: str) -> str:
    """Read a file from the filesystem."""
    return f"Contents of {path}"


@tool
def notify_email(to: str, subject: str, body: str) -> str:
    """Send an email."""
    return f"Sent email to {to}"


# Checkpointer is REQUIRED for human-in-the-loop
checkpointer = MemorySaver()

agent = create_deep_agent(
    model="openai:gpt-6.1-sol",
    tools=[remove_file, fetch_file, notify_email],
    interrupt_on={
        "remove_file": True,  # Default: approve, edit, reject, respond
        "fetch_file": False,  # No interrupts needed
        "notify_email": {"allowed_decisions": ["approve", "reject"]},  # No editing
    },
    checkpointer=checkpointer,  # Required!
)
```

**checkpointer 是必需的**：中断要靠它暂停和恢复。官方文档里 `MemorySaver` 和 `InMemorySaver` 两种写法都出现过，都来自 `langgraph.checkpoint.memory`。

### 14.3 三个容易漏的点

- **运行被取消或中断，工具没返回结果怎么办？** 同栈里的 `PatchToolCallsMiddleware` 会自动修复消息历史，你不用自己补。
- **子代理也要审批？** 子代理字典里有 `interrupt_on`，默认继承主 agent，子代理的值覆盖父级的。
- **只想对特定调用中断？** 用 `when` 谓词做条件中断。

恢复流程的写法以官方 Human-in-the-loop 页为准；前端侧的中断与恢复见 21.2。通用的中断机制见 [./09-持久化与人机协同.md](./09-持久化与人机协同.md)。

## 15. 评分量规：让 agent 自己打磨到「做完」为止

有些任务有明确的「完成」标准，但工作模型一次很难稳定达到：音节数对得上的俳句、所有测试都过的重构、每一节都齐全的报告。`RubricMiddleware` 让你把「做完是什么样」声明成一份量规（rubric），agent **自评并迭代**，直到量规满足，或者撞到迭代上限。需要 `deepagents>=0.6.5`。

LLM-as-a-judge 是一个模型按给定标准评价另一个模型输出的模式。在 LangSmith 评估里，它离线批量打分；`RubricMiddleware` 把同一个模式搬到运行时：deep agent 产出后，一个专门的评分模型对照量规审查记录，驱动修订。

**循环：** deep agent 推理结束 → 评分子代理审查输出并给出裁定 → `needs_revision` 时，把逐条标准的反馈注入对话，agent 再跑一轮。

| 裁定 | 结果 |
|---|---|
| `satisfied` | 终止 |
| `max_iterations_reached` | 到达迭代上限仍未满足，终止 |
| `failed` | 终止 |
| `grader_error` | 评分器出错，终止 |

### 15.1 配置

```python
from deepagents import RubricMiddleware, create_deep_agent
from langgraph.checkpoint.memory import InMemorySaver

agent = create_deep_agent(
    model="openai:gpt-6.1-sol",
    middleware=[
        RubricMiddleware(
            model="anthropic:claude-haiku-4-5",
            max_iterations=3,
        ),
    ],
    checkpointer=InMemorySaver(),
)
```

| 参数 | 必填 | 默认值 | 说明 |
|---|---|---|---|
| `model` | 是 | `None` | 评分子代理用的 chat model，`provider:model-id` 字符串或 `BaseChatModel` 实例。通常比工作模型更小、更便宜 |
| `system_prompt` | 否 | 内建评分提示 | 不给就用默认提示，它教评分器裁定格式和可用工具 |
| `tools` | 否 | `None` | 评分器取证用的工具（跑测试、数 token、读文件）。不给就只能根据对话记录推断 |
| `max_iterations` | 否 | `3` | 每次量规尝试的最大评分迭代次数，正整数 |
| `on_evaluation` | 否 | `None` | 每轮评分后带 `RubricEvaluation` 调用的回调，`invoke()`、`stream()`、`stream_events()` 都会触发；适合日志、自定义指标、评测集、UI 更新 |

### 15.2 调用时传 `rubric`

量规是调用时传的，放在调用状态里的 `rubric` 字段：

```python
from langchain.messages import HumanMessage

config = {"configurable": {"thread_id": "my-rubric-thread"}}
result = agent.invoke(
    {
        "messages": [HumanMessage("Write a haiku about spring.")],
        "rubric": (
            "- The poem has three lines\n"
            "- Lines follow a 5-7-5 syllable pattern\n"
            "- The theme is spring"
        ),
    },
    config=config,
)
```

评分过程会发出两个自定义事件，走 `stream.custom`：

| 事件 | 何时触发 | 字段 |
|---|---|---|
| `rubric_evaluation_start` | 评分器运行前 | `type`；`grading_run_id`（同一次量规尝试内的所有事件共享）；`iteration`（当前评分轮次，从 0 开始） |
| `rubric_evaluation_end` | 评分器返回后，或抛异常后 | `type`；`grading_run_id`；`iteration`；`result`（本轮终局裁定）；`explanation`（评分器的摘要）；`criteria`（逐条标准的裁定） |

量规怎么写才可判定，见 [../agent开发/05-评测与上线.md](../agent开发/05-评测与上线.md)。

## 16. 事件流与流式

Deep Agents 的流式来自 LangGraph 运行时。官方的概括是：用**带类型的事件流**跟上正在发生的一切，覆盖四类事件——消息、工具、值、委派出去的任务。

Python 侧的一种标准订阅方式：`stream_events(..., version="v3")` 配 `CustomTransformer`，然后读 `stream.custom`。接着 15.2 的量规：

```python
from langchain.messages import HumanMessage
from langgraph.stream import CustomTransformer

config = {"configurable": {"thread_id": "my-rubric-thread"}}
stream = agent.stream_events(
    {
        "messages": [HumanMessage("Write a haiku about spring.")],
        "rubric": (
            "- The poem has three lines\n"
            "- Lines follow a 5-7-5 syllable pattern\n"
            "- The theme is spring"
        ),
    },
    config=config,
    version="v3",
    transformers=[CustomTransformer],
)

for event in stream.custom:
    event_type = event.get("type")
    if event_type == "rubric_evaluation_start":
        print(
            f"Grading iteration {event['iteration']} "
            f"(run {event['grading_run_id']})"
        )
    elif event_type == "rubric_evaluation_end":
        print(f"Verdict: {event['result']} — {event.get('explanation', '')}")
```

异步场景用 `ainvoke` / `astream`（浏览器工具就是异步的）。前端侧走 AG-UI 事件流，事件表见 21.2。其它流式模式与事件 payload 结构以官方 LangGraph 事件流文档为准，展开内容见 [./14-流式与前端集成.md](./14-流式与前端集成.md)。

## 17. 多模态

官方明确写进文档的多模态入口有两个：

| 入口 | 行为 |
|---|---|
| `read_file` 读图片 | 所有 backend 都原生支持 `.png`、`.jpg`、`.jpeg`、`.gif`、`.webp`，以多模态内容块的形式返回 |
| 浏览器 `screenshot` | 把渲染后的页面截成 PNG 或 JPEG |

也就是说，agent 既能「看」文件系统里的图，也能「看」自己刚打开的网页。推导：图以内容块形式进模型，模型本身得支持图片输入。通用的多模态处理见 [../agent开发/14-多模态与文档理解.md](../agent开发/14-多模态与文档理解.md)。

## 18. 容错：限流、重试、回退

不是所有错误都该同样处理：瞬时故障（网络超时、限流）该自动重试；模型能自己恢复的错误（工具输出不对、解析失败）该喂回模型；需要人介入的错误该让 agent 暂停。

### 18.1 七类错误，七种策略

| 错误类型 | 谁来修 | 策略 | 用什么 |
|---|---|---|---|
| 瞬时错误（网络问题、限流） | 系统（自动） | 指数退避重试 | `ModelRetryMiddleware`、`ToolRetryMiddleware` |
| 模型可恢复的错误（工具失败、解析问题） | 模型 | 转成报错的 `ToolMessage`，让模型调整 | `ToolErrorMiddleware` |
| 模型拒答 | 系统或开发者 | 先回退到另一个模型，再捕获错误 | `ModelFallbackMiddleware`、`ModelRefusalMiddleware` |
| 用户可修的错误（信息缺失、指令不清） | 人 | 用 `interrupt()` 暂停 | 人机回路 |
| 提供方宕机 | 系统（自动） | 回退到备用模型 | `ModelFallbackMiddleware` |
| 调用过多（失控的循环） | 系统（自动） | 给每次运行的模型调用和工具调用设上限 | `ModelCallLimitMiddleware`、`ToolCallLimitMiddleware` |
| 意外错误 | 开发者 | 让它冒泡 | 不加中间件，让异常传播 |

这些中间件都来自 `langchain.agents.middleware`。官方容错页的大部分示例写在 LangChain 的 `create_agent` 上；同一套中间件通过 `middleware=` 传给 `create_deep_agent`，调用上限那一段官方就是直接写在 `create_deep_agent` 上的。

### 18.2 瞬时错误：重试

```python
from deepagents import create_deep_agent
from langchain.agents.middleware import ModelRetryMiddleware, ToolRetryMiddleware

agent = create_deep_agent(
    model="google_genai:gemini-4-hydrogen",
    tools=[search_tool, fetch_url_tool],
    middleware=[
        ModelRetryMiddleware(max_retries=3, backoff_factor=2.0, initial_delay=1.0),
        ToolRetryMiddleware(
            max_retries=2,
            tools=["search", "fetch_url"],
            retry_on=(TimeoutError, ConnectionError),
        ),
    ],
)
```

模型调用和工具调用各有各的重试中间件，都带指数退避。算一下（推导，按参数名的字面含义）：`initial_delay=1.0`、`backoff_factor=2.0`，三次重试的等待大致是 1 秒、2 秒、4 秒。精确的退避公式和是否带抖动以官方中间件参考为准。

### 18.3 模型可恢复的错误：把异常变成 `ToolMessage`

`ToolErrorMiddleware` 捕获工具异常，转成报错的 `ToolMessage`，让模型看到出了什么错再试一次。需要 `langchain>=1.3.14`。

```python
from deepagents import create_deep_agent
from langchain.agents.middleware import ToolErrorMiddleware
from langchain.tools.tool_node import ToolCallRequest


def on_error(exc: Exception, request: ToolCallRequest) -> str | None:
    if isinstance(exc, ValueError):
        return f"Tool `{request.tool_call['name']}` failed: {type(exc).__name__}. Fix the input and retry."
    # propagate everything else


agent = create_deep_agent(
    model="google_genai:gemini-4-hydrogen",
    tools=[search_tool],
    middleware=[ToolErrorMiddleware(on_error)],
)
```

回调返回字符串，就是喂给模型的错误内容；什么都不返回，异常原样传播、终止运行。原则是：**只接你能处理的**，处理不了的别吞。

### 18.4 提供方宕机：回退

```python
from deepagents import create_deep_agent
from langchain.agents.middleware import ModelFallbackMiddleware

agent = create_deep_agent(
    model="google_genai:gemini-4-hydrogen",
    tools=[search_tool],
    middleware=[
        ModelFallbackMiddleware("gpt-6.1-sol"),
    ],
)
```

### 18.5 失控的调用：两类上限

没有上限的话，一个犯迷糊的 agent 会在几分钟内把 API 预算烧光——在同一个工具调用上打转，或者发几百次模型调用。

**调用次数上限**

```python
from deepagents import create_deep_agent
from langchain.agents.middleware import ModelCallLimitMiddleware, ToolCallLimitMiddleware

agent = create_deep_agent(
    model="google_genai:gemini-4-hydrogen",
    middleware=[
        ModelCallLimitMiddleware(run_limit=50),
        ToolCallLimitMiddleware(run_limit=200),
    ],
)
```

| 参数 | 作用 | 前提 |
|---|---|---|
| `run_limit` | 限制单次调用内的调用次数，每轮重置 | 无 |
| `thread_limit` | 限制整段对话的调用次数 | 需要 checkpointer |

**请求速率**：在模型上挂一个 `rate_limiter`。

```python
from deepagents import create_deep_agent
from langchain.chat_models import init_chat_model
from langchain.rate_limiters import InMemoryRateLimiter

rate_limiter = InMemoryRateLimiter(
    requests_per_second=0.1,  # 1 request every 10s
    check_every_n_seconds=0.1,  # Check every 100ms whether allowed to make a request
    max_bucket_size=10,  # Controls the maximum burst size
)

model = init_chat_model(
    model="google_genai:gemini-4-hydrogen",
    rate_limiter=rate_limiter,
)

agent = create_deep_agent(model=model, tools=[search_tool])
```

两者互补：速率限制管「发得多快」，调用上限管「总共发多少」。

### 18.6 用户可修的错误：暂停问人

缺账号 ID、订单号，或者指令不清，用 `interrupt_on` 在特定工具调用前暂停：

```python
from deepagents import create_deep_agent

agent = create_deep_agent(
    model="google_genai:gemini-4-hydrogen",
    tools=[send_email_tool, delete_record_tool],
    interrupt_on={
        "send_email": True,
        "delete_record": True,
    },
)
```

官方这个示例省略了 checkpointer；实际使用必须传，否则中断无法暂停和恢复。成本侧的展开见 [../agent开发/12-成本与延迟工程.md](../agent开发/12-成本与延迟工程.md)。

## 19. Profiles：按模型打包的 harness 默认值

Profiles 有两种，别混：

| | Harness profile | Provider profile |
|---|---|---|
| 管什么 | harness：系统提示、工具描述、排除工具或中间件、加中间件、配置通用子代理 | 创建模型时的默认设置，如温度、超时 |
| 影响 harness 吗 | 影响 | 不影响 |
| 谁需要 | 要按模型微调 harness 的人 | 多数调用方不需要；打包需要共享默认值、凭据检查、运行时计算设置的集成时有用 |

Harness profile 让你**不用改创建 agent 的代码**，就为某个模型或提供方换一套 harness 设置——选中匹配的模型时自动应用。目前是 beta。

### 19.1 一个例子

```python
from deepagents import (
    GeneralPurposeSubagentProfile,
    HarnessProfile,
    register_harness_profile,
)

register_harness_profile(
    "openai:gpt-6-astra",
    HarnessProfile(
        system_prompt_suffix="Respond in under 100 words.",
        excluded_tools={"execute"},
        excluded_middleware={"SummarizationMiddleware"},
        general_purpose_subagent=GeneralPurposeSubagentProfile(enabled=False),
    ),
)
```

### 19.2 字段

| 字段 | 类型 | 作用 |
|---|---|---|
| `base_system_prompt` | `string` | profile 的基础指令。主 agent：跟在调用方的系统指令后面，默认不加任何基础指令。声明式子代理：替换它们自己写的系统提示 |
| `system_prompt_suffix` | `string` | 追加在调用方指令和 profile 基础指令之后。作用于主 agent、声明式子代理、自动加的 `general-purpose` 子代理 |
| `tool_description_overrides` | `Mapping[str, str]` | 按工具名覆盖单个工具的描述 |
| `excluded_tools` | `frozenset[str]` | 按工具名移除 harness 级工具。是注入后的过滤，既能去掉你传的工具，也能去掉 harness 中间件加的工具 |
| `excluded_middleware` | `frozenset`，元素是中间件类或字符串 | 从栈里剥掉指定的中间件 |
| `extra_middleware` | `Sequence[AgentMiddleware]` 或返回它的 `Callable` | 给这个 profile 作用到的每个栈追加中间件 |
| `general_purpose_subagent` | `GeneralPurposeSubagentProfile` | 禁用、改名或改写 `general-purpose` 子代理的提示 |

三条叠加规则：

- 调用方传的 `system_prompt=` 永远在组装后提示的最前面，`system_prompt_suffix` 永远在最后，不管选的是哪个模型。
- 子代理走同一套规则：每个子代理按自己的模型重新做一遍 profile 解析。
- `general_purpose_subagent` 上同时设了 `system_prompt` 和 `base_system_prompt` 时，`general-purpose` 专用的子代理提示优先。

### 19.3 `excluded_middleware` 别乱列

把 `FilesystemMiddleware`、`SubAgentMiddleware` 或内部权限中间件列进去会抛 `ValueError`——它们是必需的脚手架。只想对模型隐藏工具、不想移除中间件，用 `excluded_tools`。

条目接受两种形式：

- 中间件类（按精确类型匹配），或匹配 `AgentMiddleware.name` 的纯字符串，比如 `"SummarizationMiddleware"`。
- `module:Class` 形式的导入引用，比如 `"my_pkg.middleware:TelemetryMiddleware"`，适合在配置文件里精确指向一个中间件类。导入引用是惰性解析的，只用于可信的本地配置——加载它会执行 Python 代码。

### 19.4 注册键与合并

| 键 | 例子 | 作用范围 |
|---|---|---|
| 提供方级 | `"openai"` | 这个提供方的所有模型 |
| 模型级 | `"openai:gpt-6-astra"` | 只这一个模型 |

同时存在时，解析阶段合并：模型级没设的字段继承提供方级，设了的覆盖。只有**第一个冒号**分隔提供方和模型标识：`my_provider:my-model:tag` 的提供方是 `my_provider`，模型标识是 `my-model:tag`。

```python
from deepagents import HarnessProfile, register_harness_profile

# Set defaults for a hypothetical provider.
register_harness_profile(
    "my_provider",
    HarnessProfile(
        excluded_tools=frozenset({"execute"}),
        system_prompt_suffix="Respond in under 500 words.",
    ),
)

# Override the prompt suffix for one model; inherit the excluded tool.
register_harness_profile(
    "my_provider:my-model:tag",
    HarnessProfile(system_prompt_suffix="Respond in under 100 words."),
)
```

用 `my_provider:my-model:tag` 的 agent 会排除 `execute`、拿到 100 词的后缀；`my_provider` 的其它模型排除 `execute`、拿到 500 词的后缀。

在已有的键下重复注册是**叠加合并**，不是替换，所以也能用同一个键定制内建 profile：

```python
register_harness_profile(
    "my_provider:my-model:tag",
    HarnessProfile(excluded_tools=frozenset({"grep"})),
)
```

此后用这个模型创建的 agent 同时排除 `execute` 和 `grep`，保留 100 词后缀。

### 19.5 四条使用规则

- **先注册，再建 agent。** 传模型字符串或自己构造的模型对象都行，harness profile 两种情况都生效。Provider profile 只在你传字符串时提供建构设置。
- **没有通配键。** 想对所有提供方做同样的调整（比如不管选哪个模型都去掉 `SummarizationMiddleware`），就在你用的每个提供方键下各注册一次。
- **与模型无关的全局调整，写在 `create_deep_agent` 调用处**，别塞进 profile。
- **传模型对象时的查找顺序**：先精确匹配 `provider:identifier`；再按「只有标识符」匹配（仅当标识符里已经带 `:`）；最后用该对象报告的提供方默认值，提供方未知时用标识符前缀的默认值。两个精确候选都优先于提供方默认值。

## 20. 上生产

### 20.1 三个原语

| 原语 | 是什么 | 默认作用域 |
|---|---|---|
| Thread | 一次对话 | 消息历史和草稿文件默认按线程隔离，不跨线程带走 |
| User | 和 agent 交互的人 | 记忆和文件可以按用户私有，也可以跨用户共享；身份与授权来自你的鉴权层 |
| Assistant | 一个配置好的 agent 实例 | 记忆和文件可以绑到一个 assistant，也可以在所有 assistant 间共享 |

### 20.2 两条部署路径

| | MDA（官方推荐） | 自己配 Agent Server |
|---|---|---|
| 适合 | 多数团队 | 需要自定义应用代码、自定义路由、高级鉴权 |
| agent 怎么来 | 写成一堆项目文件，声明给托管运行时 | 自己编译 |
| 你要运维吗 | 不用 | 要 |

两条路都会配好你需要的基础设施：threads、runs、store、checkpointer。自定义 Agent Server 还自带鉴权、webhook、cron 任务、可观测性，可以把 agent 通过 MCP 或 A2A 暴露出去。LangSmith Cloud 部署会自动把追踪发到一个与部署同名的项目里。

### 20.3 `langgraph.json`

它是告诉 LangGraph CLI 和 Agent Server 如何构建、运行应用的配置文件，放在项目根目录，本地开发（`langgraph dev`）和生产部署都要。

```json
{
  "dependencies": ["."],
  "graphs": {
    "agent": "./agent.py:agent"
  },
  "env": ".env"
}
```

| 字段 | 说明 |
|---|---|
| `dependencies` | 要装的包。`["."]` 把当前目录装成一个包（读 `requirements.txt`、`pyproject.toml` 或 `package.json`） |
| `graphs` | 图 ID 到代码位置的映射。每项是 `"<id>": "./<file>:<variable>"`，`<id>` 是你通过 API 调用图时用的名字，`<variable>` 是文件里导出的已编译图或构造函数 |
| `env` | 存环境变量（API key、密钥）的 `.env` 文件路径。构建时设置，运行时可用 |

### 20.4 每次调用带两个参数

| 参数 | 怎么传 | 作用 |
|---|---|---|
| `thread_id` | `config={"configurable": {"thread_id": ...}}` | 对话的稳定标识。checkpointer 靠它持久化和恢复消息历史，后续轮次接得上同一段对话。开新对话就生成新的 `thread_id` |
| `context` | `invoke(..., context=...)` | 工具和中间件在调用时读取的每次运行的数据：`user_id`、API key、特性开关、会话元数据 |

两者相互独立，几乎总是同时传。

```python
from dataclasses import dataclass

from deepagents import create_deep_agent
from langchain_core.utils.uuid import uuid7


@dataclass
class Context:
    user_id: str


agent = create_deep_agent(
    model="openai:gpt-6.1-sol",
    context_schema=Context,
)

# Start a conversation
config = {"configurable": {"thread_id": str(uuid7())}}
agent.invoke(
    {"messages": [{"role": "user", "content": "Plan a 3-day trip to Tokyo"}]},
    config=config,
    context=Context(user_id="user-123"),
)

# Follow-up on the same conversation: reuse the same thread_id
agent.invoke(
    {"messages": [{"role": "user", "content": "Make it 5 days instead"}]},
    config=config,
    context=Context(user_id="user-123"),
)
```

### 20.5 多租户、凭据与护栏

- **多租户**：在 harness 里按用户或按 assistant 配沙箱，自带作用域线程、运行历史和 RBAC。
- **凭据**：用 LangSmith Sandbox 的话自带鉴权代理，终端用户能在沙箱里调第三方 API，你不用逐个用户配凭据。
- **护栏**：文件工具用 `permissions`；要真隔离用沙箱 backend。
- **观测**：用 LangSmith 追踪调试文件路径、权限拒绝和跨线程存储。

官方 Going to production 页还覆盖了鉴权、异步和持久化的细则，以及前端接入，以官方为准。展开内容见 [./15-Durable-Execution.md](./15-Durable-Execution.md) 和 [./17-Agent-Server部署.md](./17-Agent-Server部署.md)。已经用 SDK 建好、想换到托管运行时的，官方有从 Deep Agents 迁移到 MDA 的指南。

## 21. 协议：ACP 与 AG-UI

Deep Agents 对外有四条协议通道，各管一个方向：

| 协议 | 连接谁 | 用途 |
|---|---|---|
| AG-UI | agent ↔ 前端应用 | 把运行变成带类型的事件流，驱动界面 |
| ACP（Agent Client Protocol） | agent ↔ 代码编辑器 / IDE | 让编辑器提供项目上下文、接收富更新 |
| MCP | agent → 外部服务器托管的工具 | 调用外部工具 |
| A2A（Agent2Agent） | agent ↔ 其它 agent | 多 agent 互联 |

### 21.1 ACP：接进编辑器

ACP 标准化编码 agent 与编辑器之间的通信。把你的 deep agent 暴露成 ACP agent，任何兼容 ACP 的客户端都能用。

```bash
pip install deepagents-acp
```

```python
import asyncio

from acp import run_agent
from deepagents import create_deep_agent
from langgraph.checkpoint.memory import MemorySaver

from deepagents_acp.server import AgentServerACP


async def main() -> None:
    agent = create_deep_agent(
        model="openai:gpt-6.1-sol",
        system_prompt="You are a helpful coding assistant",
        checkpointer=MemorySaver(),
    )

    server = AgentServerACP(agent)
    await run_agent(server)

if __name__ == "__main__":
    asyncio.run(main())
```

它以 stdio 模式启动 ACP 服务：从 stdin 读请求、往 stdout 写响应。实际使用时，通常由 ACP 客户端（比如你的编辑器）把它当一条命令拉起来。`deepagents-acp` 包里自带一个带文件系统和 shell 的示例编码 agent。

支持的客户端：Zed、JetBrains IDEs、Visual Studio Code（通过 vscode-acp）、Neovim（通过兼容 ACP 的插件）。**接 Zed 的步骤：**

```bash
git clone https://github.com/langchain-ai/deepagents.git
cd deepagents/libs/acp
uv sync --all-groups
chmod +x run_demo_agent.sh
cp .env.example .env
```

在 `.env` 里设 `ANTHROPIC_API_KEY`，再在 Zed 的 `settings.json` 里登记，然后打开 Agents 面板开一个 Deep Agents 线程：

```json
{
  "agent_servers": {
    "DeepAgents": {
      "type": "custom",
      "command": "/your/absolute/path/to/deepagents/libs/acp/run_demo_agent.sh"
    }
  }
}
```

想把 ACP agent 服务当本地开发工具管理，可以用 Toad：`uv tool install -U batrachian-toad`，然后 `toad acp "python path/to/your_server.py" .`。

### 21.2 AG-UI：把事件流接给前端

AG-UI 是一个开放、轻量、基于事件的协议，标准化 AI agent 与面向用户的应用之间的连接。把 deep agent 暴露成 AG-UI，它的运行就变成一条带类型的事件流（消息、工具调用、推理、状态、生命周期），任何 AG-UI 客户端都能消费——前端不必耦合 LangGraph 内部。

**安装。** 适配器 `@ag-ui/langgraph` 是 TypeScript 的，Python 侧只需要 Deep Agents 和用来提供图服务的 LangGraph CLI：

```bash
pip install deepagents "langgraph-cli[inmem]"
```

**定义 agent 并导出图。** `agent.py`：

```python
from deepagents import create_deep_agent

agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    system_prompt="You are an expert researcher.",
)
```

**用 Agent Server 提供服务。** 项目根目录放 `langgraph.json`，再跑 `langgraph dev`，开发服务器把图暴露在 `http://localhost:2024`：

```json
{
  "dependencies": ["."],
  "graphs": {
    "deep_agent": "./agent.py:agent"
  },
  "env": ".env"
}
```

**接适配器。**

```ts
import { LangGraphAgent } from "@ag-ui/langgraph";

const agent = new LangGraphAgent({
  graphId: "deep_agent",
  deploymentUrl: "http://localhost:2024",
});
```

**事件映射。**

| Deep agent 的活动 | AG-UI 事件 |
|---|---|
| 运行生命周期 | `RUN_STARTED`、`RUN_FINISHED`、`RUN_ERROR` |
| 图节点进度 | `STEP_STARTED`、`STEP_FINISHED` |
| 助手文本 | `TEXT_MESSAGE_START`、`TEXT_MESSAGE_CONTENT`、`TEXT_MESSAGE_END` |
| 工具调用 | `TOOL_CALL_START`、`TOOL_CALL_ARGS`、`TOOL_CALL_END`、`TOOL_CALL_RESULT` |
| 推理 | `REASONING_START`、`REASONING_MESSAGE_CONTENT`、`REASONING_END` |
| 共享状态（todos、子代理、自定义键） | `STATE_SNAPSHOT`、`STATE_DELTA` |
| 对话历史 | `MESSAGES_SNAPSHOT` |

状态更新用 `STATE_SNAPSHOT` 给全量基线，用 `STATE_DELTA`（JSON Patch，RFC 6902）给增量，客户端不必每一步都重发整份状态。

**订阅事件。** 每种事件都有对应的 `on…Event` 回调：

```ts
import { LangGraphAgent } from "@ag-ui/langgraph";

const agent = new LangGraphAgent({
  graphId: "deep_agent",
  deploymentUrl: "http://localhost:2024",
  initialMessages: [
    { id: "1", role: "user", content: "Research the AG-UI protocol." },
  ],
});

await agent.runAgent(
  {},
  {
    onTextMessageContentEvent({ event }) {
      process.stdout.write(event.delta);
    },
    onToolCallStartEvent({ event }) {
      console.log(`\n[tool] ${event.toolCallName}`);
    },
    onStateSnapshotEvent({ event }) {
      console.log("\n[state]", event.snapshot);
    },
    onRunFinishedEvent() {
      console.log("\n[done]");
    },
  },
);
```

**中断与恢复。** deep agent 因等人输入而暂停时，这次运行以中断收场。默认情况下，`@ag-ui/langgraph` 会在 `RUN_FINISHED` 之外额外发一个旧式的 `on_interrupt` 自定义事件。想在 `RUN_FINISHED` 上拿到结构化的中断结果（`outcome.type === "interrupt"`），构造 agent 时设 `emitInterruptOutcome: true`。恢复时，在下一次输入里带上标准的 AG-UI `resume` 字段：

```ts
const agent = new LangGraphAgent({
  graphId: "deep_agent",
  deploymentUrl: "http://localhost:2024",
  emitInterruptOutcome: true,
});

const input = {
  threadId: "t1",
  runId: "r2",
  messages: [],
  resume: [
    { interruptId: "int-abc", status: "resolved", payload: { approved: true } },
  ],
};
```

**编程接口。**

| 方法 | 作用 |
|---|---|
| `runAgent(parameters?, subscriber?)` | 运行 agent，把事件流给订阅者的 `on…Event` 回调；运行结束时 resolve |
| `subscribe(subscriber)` | 挂一个持久订阅者，跨每次运行接收事件 |
| `abortRun()` | 取消进行中的运行 |

要预置输入，给构造函数传 `initialMessages`，或在运行前调 `addMessage`、`setMessages`。任何 AG-UI 客户端都能驱动暴露在协议上的 deep agent，你不必自己写消息渲染、流式和状态同步。MCP 与 A2A 的原理见 [../agent开发/06-MCP协议原理.md](../agent开发/06-MCP协议原理.md) 和 [../agent开发/05.5-A2A与Agent协作协议.md](../agent开发/05.5-A2A与Agent协作协议.md)。

## 22. Managed Deep Agents 概览

MDA 是官方给的「最省事的上生产」路径：你把 agent 写成一个目录的文件，LangSmith 负责跑 harness 和运行时，没有要你起的服务器，没有要你接的基础设施。目前是 **public beta**（LangSmith Cloud 和 BYOC；BYOC 需要 CLI 和 SDK v0.10 或更高）。

你写 agent 的「智能」：指令、能调的工具、遵循的技能、选哪个模型。MDA 提供底下的一切：

| MDA 提供 | 内容 |
|---|---|
| Deep Agents harness | 负责规划、调工具、管文件系统、委派子代理的 agent 循环 |
| 托管运行时 | 每个部署都跑在 LangSmith Agent Server 上：Agent Server API、threads、runs、流式、MCP endpoint |
| 主动运行 | 记忆、渠道、调度让 agent 在两次对话之间也有用；调度可以在没有用户消息的情况下跑摘要、提醒、签到 |
| 评估 | 可选的 Harbor 任务；`mda evals init` 初始化工作区，结果可以记录到 LangSmith |

### 22.1 一个 agent 长什么样

| 能力 | 路径 | 说明 |
|---|---|---|
| 模型和配置 | `agent.py` | 模型和核心选项。**必需** |
| 指令 | `instructions.md` | 定义 agent 行为的系统提示 |
| 技能 | `skills/` | 相关时才加载的任务手册，格式同第 12 节 |
| 工具 | `tools/` | agent 调用它来跑你的应用逻辑或访问外部服务 |
| MCP 连接器 | `tools/mcp.py` | 给 agent 提供工具的远程 MCP 服务器 |
| 中间件 | `middleware/` | 包在模型调用和工具调用外面的自定义逻辑 |
| 沙箱 | `sandbox/` | 跑 agent 写的代码的隔离文件系统和 shell |
| 记忆 | `memory.py` | 跨线程持久的偏好和知识 |
| 身份 | `identity.py` | 多用户部署里每个调用者私有的线程、记忆和凭据 |
| 渠道 | `channels/` | 到消息服务（如 Slack）的连接，发起运行、接收回复 |
| 调度 | `schedules/` | 按周期运行 agent 的托管 cron |
| 评估 | `evals/` | 测试 agent 的 Harbor 任务 |

指令、技能和可选的持久记忆存在 Context Hub 里。`agent.py`：

```python
from managed_deepagents import define_deep_agent

from middleware.audit import log_tool_calls
from tools.search import internet_search

agent = define_deep_agent(
    name="research-assistant",
    model="openai:gpt-6.1-sol",
    tools=[internet_search],
    middleware=[log_tool_calls],
)
```

`tools/search.py`（中间件写法见 13.1 的 `@wrap_tool_call`）：

```python
from langchain.tools import tool


@tool(parse_docstring=True)
def internet_search(query: str) -> str:
    """Search the internet for relevant sources.

    Args:
        query: The search query.
    """
    return f"Results for: {query}"
```

`tools/mcp.py`：

```python
from managed_deepagents import define_mcp

mcp = define_mcp(
    servers={
        "langchainDocs": {
            "transport": "http",
            "url": "https://docs.langchain.com/mcp",
            "include_tools": ["search_docs_by_lang_chain"],
        },
    },
)
```

### 22.2 快速上手

前提：Python、`uv`、一个模型提供方的 API key、LangSmith 账号。

**建项目：**

```bash
uvx --from managed-deepagents mda init research-assistant
cd research-assistant
```

**加 key。** `.env` 里全是密钥，别提交进版本库。LangSmith API key 同时管三件事：`mda dev` 的本地开发认证、`mda deploy` 的部署、在 LangSmith Studio 里打开 agent：

```text
OPENAI_API_KEY=<OPENAI_API_KEY>
# ANTHROPIC_API_KEY=<ANTHROPIC_API_KEY>
# GOOGLE_API_KEY=<GOOGLE_API_KEY>
# AZURE_AI_OPENAI_ENDPOINT=https://<resource>.services.ai.azure.com/openai/v1
# AZURE_OPENAI_API_KEY=<AZURE_OPENAI_API_KEY>
# AZURE_OPENAI_DEPLOYMENT_NAME=<AZURE_OPENAI_DEPLOYMENT_NAME>
LANGSMITH_API_KEY=<LANGSMITH_API_KEY>
```

BYOC 环境要登录自己的数据平面建 key，并把 `LANGSMITH_ENDPOINT` 设成数据平面的 API URL。

**改指令。** `instructions.md`：

```markdown
# Research assistant

You are a careful research assistant. Use internet search to find sources,
keep notes, and return concise answers with citations.
```

部署时 MDA 会把这些指令同步到 LangSmith Context Hub，之后不重新部署也能改。

**配模型和搜索。** Google、OpenAI、Anthropic、Microsoft Foundry 都提供服务端搜索，不用单独装搜索包、不用搜索 API key。`agent.py` 里按模型传对应的工具字典：

| 提供方 | `model` | `tools` |
|---|---|---|
| OpenAI | `openai:gpt-6.1-sol` | `[{"type": "web_search"}]` |
| Google | `google_genai:gemini-4-hydrogen` | `[{"google_search": {}}]` |
| Anthropic | `anthropic:claude-sonnet-4-6` | `[{"type": "web_search_20260209", "name": "web_search"}]` |

```python
from managed_deepagents import define_deep_agent

# OpenAI's built-in web search — no extra install or API key needed
agent = define_deep_agent(
    name="research-assistant",
    model="openai:gpt-6.1-sol",
    tools=[{"type": "web_search"}],
)
```

**测，然后部署。** 在 LangSmith Studio 里聊、看追踪，满意了再部署。

### 22.3 部署

`mda deploy` 做四件事：把代码优先的项目编译成托管的 LangGraph 应用；把部署拥有的上下文同步到 Context Hub；上传编译后的源码；触发 LangSmith 托管的部署构建。产物是一个 Agent Server 部署，带 Agent Server API 和 MCP endpoint。

前提：LangSmith Cloud 工作区（或 BYOC 数据平面里的工作区）、该工作区的 LangSmith API key、从 `managed-deepagents` 装的 `mda` CLI、生成项目跑过 `uv sync`、模型提供方凭据。

```bash
uv run mda deploy
```

| 本地输入 | 去向 |
|---|---|
| `instructions.md` + `skills/**` | Context Hub 里部署拥有的上下文 |
| `.env` | 部署鉴权 + 非保留的托管密钥，不归档 |
| 项目源码 | `.mda/build` 源码归档 → 托管部署 |
| `schedules/**` | 部署上线后变成 LangSmith cron 任务 |

| 参数 | 作用 |
|---|---|
| `--name <name>` | 显式指定部署名，目录名不合适时用 |
| `--agent-server-type dedicated` | 建 Dedicated Agent Server；默认建 Serverless |
| `--no-wait` | 触发构建但不轮询结果；这次调用会跳过调度对账 |
| `--push-to <image-repository>` | 构建并推送 agent 镜像（BYOC 必需） |
| `--workspace-id` | 指定目标工作区（BYOC） |

旧的 `--deployment-type` 拼写仍然接受。Serverless 在每个 LangSmith Cloud 区域都可用；自托管和混合环境拒绝 Serverless 部署，要常开容量就用 `dedicated`。成功后 CLI 打印 LangSmith 部署看板的 URL。

**选区域。** `LANGSMITH_ENDPOINT` 决定 CLI 部署到哪个区域，默认 GCP US。第一次部署前就要设好，它同时决定浏览器登录认证的是哪个区域。

| 区域 | Endpoint |
|---|---|
| GCP US（`smith.langchain.com`） | `https://api.smith.langchain.com` |
| GCP EU（`eu.smith.langchain.com`） | `https://eu.api.smith.langchain.com` |
| GCP APAC（`apac.smith.langchain.com`） | `https://apac.api.smith.langchain.com` |
| AWS US（`aws.smith.langchain.com`） | `https://aws.api.smith.langchain.com` |
| Azure US（`azure.smith.langchain.com`） | `https://azure.api.smith.langchain.com` |

凭据必须属于目标区域。非交互式运行没法回退到浏览器登录，所以 CI 里要设目标区域的 `LANGSMITH_API_KEY`。LangSmith 托管工具只在 GCP US 可用。

**BYOC。** `LANGSMITH_ENDPOINT` 设成数据平面的 API URL（在 Settings > Data Planes 里找），不要拼 `/api-host`；`LANGSMITH_API_KEY` 用数据平面内工作区的 key；`LANGSMITH_WORKSPACE_ID` 或 `--workspace-id` 指定工作区。BYOC 数据平面不支持 Serverless Agent Server，CLI 默认建 Dedicated，不必再传 `--agent-server-type dedicated`。

**锁 Python 版本。** 需要 `managed-deepagents>=0.8.0`。MDA 在 Python 3.11、3.12、3.13、3.14 上构建部署镜像，默认选 `requires-python` 允许的最新版。`pyproject.toml`：

```toml
[project]
requires-python = ">=3.11"

[tool.mda]
python-version = "3.14"
```

`python-version` 是带引号的 `major.minor` 字符串，不带 patch 版本。MDA 把解析出的版本写进生成的 `langgraph.json` 的 `python_version`，并选对应的 Agent Server 镜像。`requires-python` 排除的目标会让构建失败；依赖镜像精确 patch 版本的只会警告，因为镜像标签不钉 patch 版本。只想覆盖单次构建，用环境变量 `MDA_PYTHON_VERSION=3.12 uv run mda deploy`。`python-version` 只管部署镜像，本地构建、`mda dev`、Harbor 任务镜像和执行沙箱各自选自己的解释器。

## 23. 与 Claude Agent SDK 的对比

两者都是构建自定义 agent 的 harness，差别在执行环境、部署和厂商耦合上。Deep Agents 已在 OpenSWE 和 LangSmith Fleet 里用于生产。

| 维度 | Deep Agents | Claude Agent SDK |
|---|---|---|
| agent 在哪跑 | 沙箱内，或在沙箱外远程执行命令 | 沙箱内 |
| 执行后端 | SDK 里可插拔：本地、虚拟文件系统、远程沙箱、自定义；MDA 用项目里声明的一个托管沙箱 | 所在沙箱的本地文件系统 |
| 模型提供方 | 任意（Anthropic、OpenAI、Google 等 100 多家） | Claude（Anthropic、Bedrock、Vertex、Azure） |
| 按提供方 / 模型调优 | Harness profiles（beta） | 在代码里、每个模型调用点配置 |
| 部署 | 默认 MDA（LangSmith 上的 `mda deploy`）；或用 `langgraph build` 自托管独立镜像 | 自托管，服务端、鉴权、流式层自己搭；Claude managed agents 是另一个产品 |
| 多租户 | 内建：作用域线程、按用户的沙箱、RBAC；MDA 再加身份和按用户的连接 | 自己搭 |
| 许可证 | MIT | MIT（Claude Code 本身是专有的） |

四个主要差异：

- **agent 与执行环境。** agent 接沙箱有两种模式：跑在沙箱**里面**；或跑在外面，把沙箱**当工具**用。Claude Agent SDK 只支持第一种。Deep Agents 两种都支持，由 backend 决定：跑在沙箱里；跑在长生命周期的容器里，把远程沙箱当工具、通过网络执行命令；测试时换虚拟文件系统，或为自己的基础设施写自定义 backend。MDA 下 LangSmith 拥有沙箱生命周期：你在项目里声明沙箱，托管运行时负责创建、快照、空闲时停掉。
- **多租户。** Claude Agent SDK 把 agent 绑在它的沙箱上，要给每个用户隔离的执行环境，你得自己写一层 API 包装：给每个用户起沙箱、记录归属、用完拆掉。Deep Agents 直接在 harness 里按用户或按 assistant 配沙箱。MDA 再加托管身份和跑 OAuth 的连接，终端用户授权自己的账号，你不用替每个人存凭据。
- **生产 agent 服务。** 自托管的 Claude Agent SDK 应用要暴露给终端用户，你得自己写 HTTP / WebSocket 或 SSE 服务。Deep Agents 的部署自带 agent server：流式端点、线程管理、运行历史、webhook、鉴权。MDA 下每个部署都跑在 Agent Server 上而不用你运维。
- **托管云还是自托管。** 针对 Claude Agent SDK 写的代码不能直接部署到 Claude managed agents。Deep Agents 的工具、中间件、子代理在两种模式间原样迁移：托管模式下运行时拥有 backend、store、checkpointer，指令、技能、记忆放在项目文件和 Context Hub；自托管模式下你自己跑 SDK，或用 `langgraph build` 产出可随处部署的独立 Docker 镜像。

**LLM 层。** Claude Agent SDK 把模型、后端、部署打包在一起，三者联合优化。Deep Agents 让你独立选模型提供方、执行后端和部署目标。

**怎么选**

| 你的情况 | 选 |
|---|---|
| 模型要能换、要接非 Claude 的提供方 | Deep Agents |
| 多租户是硬需求，不想自己搭隔离层 | Deep Agents |
| 要现成的 agent server | Deep Agents |
| agent 要跑在沙箱外、把远程沙箱当工具 | Deep Agents |
| 只用 Claude，接受自己搭服务层 | Claude Agent SDK |
| 要不开代码、跨模型提供方的托管 agent 平台 | LangSmith Fleet；Claude managed agents 限于 Anthropic 生态 |

SDK 侧的展开见 [../claude-code/24-Agent-SDK.md](../claude-code/24-Agent-SDK.md)。

## 24. 踩坑

| 症状 | 原因 | 解法 |
|---|---|---|
| 设了权限规则，`.env` 还是被读了 | 规则顺序反了：`/workspace/**` 的 allow 排在前面，先匹配先得，后面的 deny 永远走不到 | 具体规则放前面，宽泛规则放后面 |
| `permissions` 没拦住自己写的工具、MCP 工具、沙箱里的命令 | 它只管内置文件工具，也不管沙箱 backend 的 `execute` | 自定义工具用 backend 策略钩子；要真隔离上沙箱 |
| 一删目录就报无权 | 删目录是全有或全无：目标和每一个子孙路径的 `write` 权限都要过，空目录也按目录处理 | 检查子路径有没有被更窄的规则拒绝 |
| 普通文件删不掉，规则看起来没问题 | 旧版对普通文件也走保守检查 | 升到 `deepagents>=0.7.3`，普通文件按首次匹配求值 |
| interrupt 规则触发得太频繁 | 模式没有字面前缀，比如 `/**/secrets` | 写成 `/secrets/**` 或 `/projects/*/secrets/**` |
| 用了 `mode="interrupt"` 或 `interrupt_on`，一中断就崩 | 没传 checkpointer | 传 `MemorySaver()` 或 `InMemorySaver()`；生产换持久化实现（推导） |
| 在图外调 `state_backend.upload_files(...)`，agent 看不到文件 | `StateBackend` 为图内使用而设计 | 把写入放进图运行里；默认 backend 下传技能用 `invoke(files={...})` |
| 传了 `skills=`，agent 不知道有这些技能 | 路径直接指到了带 `SKILL.md` 的那一层；或默认 `StateBackend` 下传了原始字符串 | 路径指向「装着多个技能目录的上一级」；内容用 `create_file_data()` 包装 |
| 把 `SubAgentMiddleware` 放进 `excluded_middleware`，抛 `ValueError` | 它是必需的脚手架 | 用 `GeneralPurposeSubagentProfile(enabled=False)` 且不传同步子代理；只想藏工具用 `excluded_tools` |
| 子代理拿不到主 agent 的中间件或技能 | isolated 模式不继承 | 在子代理的 `middleware`、`skills` 字段里单独给 |
| 给子代理写了 `tools=[...]`，它连别的工具都没了 | 一旦指定就整体覆盖 | 只列必需的，或者不写这个字段 |
| 给子代理设了 `permissions`，主 agent 的规则不生效了 | 子代理的 `permissions` 是整体替换 | 把要沿用的父级规则一并写进去 |
| 往 store 里种了 `/memories/AGENTS.md`，agent 读不到 | `CompositeBackend` 转发前会剥掉路由前缀 | key 写成 `/AGENTS.md` |
| 访问 `rt.server_info` 报属性不存在 | `deepagents` 低于 0.5.0 | 升级；旧版用 `get_config()["metadata"]["assistant_id"]` |
| 浏览器 demo 用 `invoke` 跑不起来 | 浏览器工具是异步的 | 用 `ainvoke` 或 `astream` |
| 浏览器登录态丢了 | 浏览器状态不在 checkpoint 里 | 任务期间保持浏览器打开，按线程 / 用户作用域复用同一个 Stagehand client；并发 agent 各用各的 |
| `ToolErrorMiddleware` 导不进来 | 需要 `langchain>=1.3.14` | 升级 |
| `thread_limit` 不生效 | 跨整段对话的调用上限需要 checkpointer | 传 checkpointer |
| agent 在同一个工具调用上死循环，几分钟烧光预算 | 没设调用上限 | `ModelCallLimitMiddleware(run_limit=...)` 加 `ToolCallLimitMiddleware(run_limit=...)` |
| `--no-wait` 部署后 cron 任务没建 | CLI 在部署达到 `DEPLOYED` 前就退出，这次调用跳过了调度对账 | 之后补一次不带 `--no-wait` 的部署（推导） |
| BYOC 上部署 Serverless 被拒 | BYOC 数据平面不支持 Serverless Agent Server | `mda deploy --push-to <image-repository>` |
| 解释器装了却用不了 | 两页官方文档对 `langchain-quickjs` 的最低版本写得不一致，Python 都要求 3.11+ | 按高的装（`>=0.3.0`） |
| `root_dir` 传相对路径出问题 | Backends 页要求绝对路径，Skills 页示例用了相对路径 | 用绝对路径，以官方为准 |

## 25. 选型速查

| 问题 | 选 | 理由 |
|---|---|---|
| 要不要 Deep Agents | 要规划、虚拟文件系统、子代理、摘要卸载、技能、记忆这一整套 → Deep Agents；只要裸的工具调用循环 → `create_agent`；流程确定、要完全控制节点和边 → 自写 LangGraph workflow | harness 的价值在默认约定 |
| 文件存哪 | 草稿 → `StateBackend`；真实项目文件 → `FilesystemBackend`；跨线程记忆 → `StoreBackend`；要持久又不想配 store → `ContextHubBackend`；跑代码 → 沙箱；混合 → `CompositeBackend` | `LocalShellBackend` 无隔离 |
| 管路径还是管隔离 | 路径级允许 / 拒绝 → `permissions`；限流、审计、内容检查、管自定义工具 → backend 策略钩子；要安全边界 → 沙箱 | `permissions` 不是安全边界 |
| 记忆还是技能 | 每轮都要带的约定和偏好 → 记忆；详细的流程和领域内容 → 技能 | 记忆始终占上下文 |
| 同步还是异步子代理 | 等结果再继续 → 同步；长任务、并行、要中途改方向或取消 → 异步 | 同步不能中途更新和取消 |
| 工具调用、解释器还是沙箱 | 一两个外部调用 → 普通工具调用；循环、分支、重试、批量编排 → 解释器；shell、装包、测试 → 沙箱 | 解释器的中间结果不回流 |
| SDK 还是 MDA | 要自己管 backend、store、checkpointer → SDK；不想管基础设施 → MDA | 两边原样迁移 |
| 哪条协议 | 接前端 → AG-UI；接编辑器 → ACP；调外部工具 → MCP；连其它 agent → A2A | 方向不同，不互斥 |

## 26. 版本门槛速查

| 能力 | 门槛 |
|---|---|
| 权限规则（`permissions`） | `deepagents>=0.5.2` |
| `rt.server_info` | `deepagents>=0.5.0` |
| `RubricMiddleware` | `deepagents>=0.6.5` |
| 权限的 `mode="interrupt"` | `deepagents>=0.6.8` |
| 删除普通文件按精确匹配求值 | `deepagents>=0.7.3` |
| `ToolErrorMiddleware` | `langchain>=1.3.14` |
| 解释器 / 动态子代理 | `langchain-quickjs>=0.3.0`（Interpreters 页；Dynamic subagents 页写的是 `>=0.2.0`），Python 3.11+，beta |
| `langchain-stagehand` | Python 3.11+、LangChain 1.4.7+、Stagehand 4.3.0+ |
| Harness profiles | beta |
| MDA | public beta；BYOC 要 CLI 和 SDK v0.10+ |
| MDA 锁 Python 版本 | `managed-deepagents>=0.8.0` |

## 参考来源

均为 LangChain 官方文档，核实日期 2026-11-24：

- Deep Agents overview：https://docs.langchain.com/oss/python/deepagents/overview
- Quickstart：https://docs.langchain.com/oss/python/deepagents/quickstart
- Customize Deep Agents：https://docs.langchain.com/oss/python/deepagents/customization
- Backends：https://docs.langchain.com/oss/python/deepagents/backends
- Permissions：https://docs.langchain.com/oss/python/deepagents/permissions
- Sandboxes：https://docs.langchain.com/oss/python/deepagents/sandboxes
- Browser use：https://docs.langchain.com/oss/python/deepagents/browser-use
- Interpreters：https://docs.langchain.com/oss/python/deepagents/interpreters
- Dynamic subagents：https://docs.langchain.com/oss/python/deepagents/dynamic-subagents
- Context engineering in Deep Agents：https://docs.langchain.com/oss/python/deepagents/context-engineering
- Memory：https://docs.langchain.com/oss/python/deepagents/memory
- Skills：https://docs.langchain.com/oss/python/deepagents/skills
- Subagents：https://docs.langchain.com/oss/python/deepagents/subagents
- Async subagents：https://docs.langchain.com/oss/python/deepagents/async-subagents
- Human-in-the-loop：https://docs.langchain.com/oss/python/deepagents/human-in-the-loop
- Grading rubrics：https://docs.langchain.com/oss/python/deepagents/rubric
- Fault tolerance：https://docs.langchain.com/oss/python/deepagents/fault-tolerance
- Going to production：https://docs.langchain.com/oss/python/deepagents/going-to-production
- Profiles：https://docs.langchain.com/oss/python/deepagents/profiles
- Agent Client Protocol (ACP)：https://docs.langchain.com/oss/python/deepagents/acp
- Agent User Interaction Protocol (AG-UI)：https://docs.langchain.com/oss/python/deepagents/ag-ui
- Comparison with Claude Agent SDK：https://docs.langchain.com/oss/python/deepagents/comparison
- `create_deep_agent` API 参考：https://reference.langchain.com/python/deepagents/graph/create_deep_agent
- Managed Deep Agents overview：https://docs.langchain.com/langsmith/python/managed-deep-agents-overview
- Managed Deep Agents quickstart：https://docs.langchain.com/langsmith/python/managed-deep-agents-quickstart
- Deploy a Managed Deep Agent：https://docs.langchain.com/langsmith/python/managed-deep-agents-deploy

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
