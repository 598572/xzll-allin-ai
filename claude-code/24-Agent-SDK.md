# Claude Agent SDK：把 Claude Code 当库用

> 对照 Claude Code 官方文档 Agent SDK 章节（overview、quickstart、configuration、agent loop、sessions、session storage、user input、streaming output、structured outputs、custom tools、MCP、hooks、subagents、skills、permissions、cost tracking、hosting、secure deployment、troubleshooting 及 TypeScript / Python reference，[入口](https://code.claude.com/docs/en/agent-sdk/overview)）核实，核实日期 **2026-11-24**；版本以官方为准。

## 先定位：它到底是什么

一句话：Agent SDK 是一个库，启动的是 Claude Code 的原生二进制。你拿到的是 Claude Code 的工具、agent 循环和上下文管理，用 Python 或 TypeScript 编程驱动。

| 你想做什么 | 用什么 | 你得到什么 |
| --- | --- | --- |
| 把 Claude Code 的 agent 嵌进自己的 Python / TypeScript 应用 | **Agent SDK** | 一个驱动 Claude Code 二进制的库，自带内置工具、权限、会话、hooks |
| 在终端里交互式开发，或跑一次性任务 | **Claude Code CLI** | 面向日常交互的终端界面 |
| 直接调 Claude API | **Client SDK** | 直接访问 Claude API，工具循环自己写 |
| 让 Anthropic 托管 agent | **Managed Agents** | 托管的 agent harness，会话跑在 Anthropic 管理的云沙箱或自托管沙箱里 |

这张表比的是同一件事：**agent 循环跑在谁的进程里**。Agent SDK 那一行写的是「在你自己运维的进程里」，子进程由你的应用拉起、由你的应用看着。Managed Agents 反过来：agent 循环由 Anthropic 托管，你的应用只负责发事件、收流式结果，工具执行跑在 Anthropic 管理的云沙箱，或者你自建基础设施上的自托管沙箱。所以选哪个，先问的是运维责任：想自己掌握子进程、网络和磁盘，用 Agent SDK；连 agent 循环都不想自己跑，换 Managed Agents。

进到 SDK 里的能力，和 Claude Code 是同一套：内置工具（读写编辑文件、跑命令、搜网页）、hooks、subagents、MCP、权限、会话，以及 skills、commands、记忆。后三样从项目的 `.claude/` 和 `~/.claude/` 自动加载，规则和 Claude Code 一样。插件也能用：把 skills、agents、hooks、MCP server 打成一个包，按本地路径加载，见 [Plugins](./11-Plugins.md)。本篇的结构就照这个来：前面几节讲 SDK 自己的东西（配置对象、消息流、会话），后面每一节对应一项具体能力，讲它在 SDK 里怎么配。

### 底层怎么运转

调用 `query()` 时，SDK 另起一个 `claude` CLI 子进程，走 stdio 通信。一个会话对应一个子进程，子进程持有 shell、工作目录和磁盘上的会话转录。由此推出三件事，后面所有章节都建在它上面：

1. **SDK 不是无状态的 API 封装。** 每个 agent 都是长寿命进程，绑着本地状态。托管、扩缩容、多租户都得围着它设计。
2. **升级 SDK 就是升级 CLI。** 两种 SDK 都自带原生 Claude Code 二进制，版本钉在 SDK 包版本上。TypeScript SDK 的版本号跟着内置的 Claude Code 走：SDK v0.3.191 内置 Claude Code v2.1.191，文档里写了「需要某个 Claude Code 版本」的功能，SDK 补丁号不能比它低。
3. **SDK 跑在隔离边界里面。** 沙箱、容器、VM 限制的是 agent 从边界内能摸到什么。

### 与手写循环、无头 `claude -p` 的分工

手写循环是用 Client SDK 直接调 API，每一步自己解析工具调用、执行、拼回结果、再发下一轮。灵活，但工具、权限、上下文压缩、会话落盘全要自己造。Agent SDK 把这些做成现成的，代价是接手一个完整 harness：系统提示、工具集、权限流都是 Claude Code 那一套，能配置，改不到根上。我的判断：任务只需要两三个固定函数调用，手写更轻；任务是「读代码、改文件、跑命令」，用 Agent SDK。

无头 CLI 是官方给的另一条路：别的语言要跑同一个 agent 循环，把 CLI 当子进程跑，加 `-p` 和 `--output-format json`，见 [非交互与 CI](./10-非交互CI.md)。要进程内回调、类型化消息、结构化输出、会话外置，才值得上 SDK。

### 三条边界

- **认证**：未经事先批准，第三方开发者不能在自己的产品里提供 claude.ai 登录或沿用其速率限制，基于 Agent SDK 的 agent 也算。用 API key。
- **品牌**：可以写 "Claude Agent"、"{YourAgentName} Powered by Claude"；不能写 "Claude Code" 或 "Claude Code Agent"，也不能用模仿 Claude Code 的 ASCII 艺术字。
- **条款**：受 Anthropic Commercial Terms of Service 约束，拿它做给自己客户用的产品也算。

三条边界的来历：SDK 跑的是 Claude Code，但你的产品不是 Claude Code。品牌那条官方的完整口径是，允许写 "Claude Agent"（下拉菜单里优先用它），允许写 "{YourAgentName} Powered by Claude"；菜单本身已经标了 "Agents" 时，里面的条目可以直接写 "Claude"。产品要有自己的品牌，不能看起来像 Claude Code 或任何 Anthropic 产品。条款那条还有半句：某个组件或依赖的 LICENSE 文件里标了别的许可证，那一部分按它标的算。认证那条管的是产品怎么登录：面向客户的产品不能拿 claude.ai 登录当入口，官方给的替代是「快速上手」里的 API key，以及那几家第三方 provider。

## 快速上手：一个会修 Bug 的 Agent

目标：让 agent 读 `utils.py`，找出会导致崩溃的 Bug 并改掉。前置条件：Node.js 18.14+ 或 Python 3.10+，一个 Anthropic 账号。

```bash
mkdir my-agent
cd my-agent

# TypeScript 新项目
npm init -y
npm pkg set type=module
npm install @anthropic-ai/claude-agent-sdk
npm install --save-dev tsx

# Python，uv
uv init
uv add claude-agent-sdk

# Python，pip（macOS / Linux）
python3 -m venv .venv
source .venv/bin/activate
pip install claude-agent-sdk

export ANTHROPIC_API_KEY=your-api-key
```

`"type": "module"` 让脚本能用顶层 `await`，`tsx` 直接跑 `.ts`；已有项目是 CommonJS，把脚本命名为 `agent.mts`。SDK 从运行 agent 的进程的环境变量里读 key，**不会自动加载 `.env`**。也可以走第三方 provider，靠环境变量切换并配上对应云凭据：Amazon Bedrock 设 `CLAUDE_CODE_USE_BEDROCK=1`，Claude Platform on AWS 设 `CLAUDE_CODE_USE_ANTHROPIC_AWS=1` 和 `ANTHROPIC_AWS_WORKSPACE_ID`，Google Cloud 的 Agent Platform 设 `CLAUDE_CODE_USE_VERTEX=1`，Microsoft Foundry 设 `CLAUDE_CODE_USE_FOUNDRY=1`。

几个安装细节，出问题时先想到它们。

- **目录随便选，但可触达范围跟着目录走。** SDK 可以从任何目录跑，默认能访问的是那个目录及其子目录里的文件。随手在 home 目录下建项目，agent 默认够得着的就是整个 home。
- **Windows 上 pip 这条路的命令不一样。** 建虚拟环境用 `py -m venv .venv`，激活是 `.venv\Scripts\Activate.ps1`；PowerShell 如果拿执行策略拦住 `Activate.ps1`，先执行 `Set-ExecutionPolicy -Scope Process RemoteSigned`。设 key 用 `$env:ANTHROPIC_API_KEY = "your-api-key"`。
- **key 确实想放在 `.env` 里也能用，但要自己加载。** 官方给的做法是调 SDK 之前用 `dotenv` 这类包把它读进环境。
- **TypeScript 接进已有项目**，只需要 `npm install @anthropic-ai/claude-agent-sdk` 和 `npm install --save-dev tsx` 两条。

新建 `utils.py`，两个会崩的地方：`calculate_average([])` 除零，`get_user_name(None)` 抛 `TypeError`。

```python
def calculate_average(numbers):
    total = 0
    for num in numbers:
        total += num
    return total / len(numbers)


def get_user_name(user):
    return user["name"].upper()
```

Python 存成 `agent.py`：

```python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, AssistantMessage, ResultMessage


async def main():
    async for message in query(
        prompt="Review utils.py for bugs that would cause crashes. Fix any issues you find.",
        options=ClaudeAgentOptions(
            allowed_tools=["Read", "Edit", "Glob"],
            permission_mode="acceptEdits",
        ),
    ):
        if isinstance(message, AssistantMessage):
            for block in message.content:
                if hasattr(block, "text"):
                    print(block.text)
                elif hasattr(block, "name"):
                    print(f"Tool: {block.name}")
        elif isinstance(message, ResultMessage):
            print(f"Done: {message.subtype}")


asyncio.run(main())
```

TypeScript 存成 `agent.ts`。字段名换成 camelCase，判消息用 `type` 字符串，内容块在 `message.message.content`：

```typescript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "Review utils.py for bugs that would cause crashes. Fix any issues you find.",
  options: {
    allowedTools: ["Read", "Edit", "Glob"],
    permissionMode: "acceptEdits"
  }
})) {
  if (message.type === "assistant" && message.message?.content) {
    for (const block of message.message.content) {
      if ("text" in block) console.log(block.text);
      else if ("name" in block) console.log(`Tool: ${block.name}`);
    }
  } else if (message.type === "result") {
    console.log(`Done: ${message.subtype}`);
  }
}
```

```bash
npx tsx agent.ts    # TypeScript
uv run agent.py     # Python (uv)
python agent.py     # Python (pip)，先激活虚拟环境
```

最后一行输出是 `Done: success`，`utils.py` 里多了对空列表和空用户的防御代码。这就是和手写循环最大的不同：**Claude 直接执行工具，不用你实现。** 三部分各管一件事：`query` 创建 agent 循环、返回异步迭代器；`prompt` 说清要做什么，工具由 Claude 自己选；`options` 里 `allowedTools` 预批 `Read`、`Edit`、`Glob`，`permissionMode: "acceptEdits"` 自动批准改文件。

回放一遍刚才发生的事。`async for` 循环一直在跑：Claude 思考、调工具、看结果、决定下一步，每一步产出一条消息，可能是它的文字、一次工具调用、一条工具结果，或最后的结局。编排、执行工具、管理上下文、出错重试都归 SDK，你只消费这个流；循环在 Claude 完成任务或出错时结束。终端里先是它的分析文字，中间夹着 `Tool: ...` 这样的行。对 `utils.py` 的那处改动是它自己分三步做的：读了文件，分析了逻辑，改了文件。

循环里那两个判断是在做过滤。不过滤的话，你会看到原始消息对象，包括系统初始化和内部状态；调试时有用，平时是噪音。不需要实时输出的，就在循环里把消息攒起来，循环结束后再读。

换几个 prompt 再跑，体会「工具由 Claude 自己选」：`"Add docstrings to all functions in utils.py"`、`"Add type hints to all functions in utils.py"`、`"Create a README.md documenting the functions in utils.py"`。第三个会用到 `Write`，它不在预批名单里。名单外的工具照样可用，调用时由权限模式裁决——这就是下一节配置对象要讲的事。

| 症状 | 原因 | 解法 |
| --- | --- | --- |
| `Not logged in` 或 `Invalid API key` | key 不在跑 agent 的那个 shell 里，或只写在 `.env` | 在那个环境里 `export ANTHROPIC_API_KEY=...` |
| `Native CLI binary for <platform>-<arch> not found` | 包管理器跳过了 npm 可选依赖，如 `npm ci --omit=optional` | 不跳过重装，或原生安装后用 `pathToClaudeCodeExecutable` 指过去 |
| Python 找不到 `claude` | pip 装的是源码分发而非平台 wheel（如 ARM64 Windows），不带二进制 | 原生安装 Claude Code，SDK 会到 `PATH` 上找 |
| pip 报 `error: externally-managed-environment` | 往系统 Python 里装 | 先建虚拟环境 |

四条里第二、第三条指向同一个机制：**二进制随 SDK 包进来**。TypeScript SDK 把各平台的二进制拆成 npm 可选依赖（比如 `@anthropic-ai/claude-agent-sdk-darwin-arm64`），Python SDK 把它放进平台 wheel。所以「装了 SDK 却找不到 `claude`」几乎总是包装形态出了问题，不是你没装对命令。两种少见的情况：

- **Yarn 1.x 这类不认 npm `libc` 字段的包管理器**，在 Linux 上会把 glibc 和 musl 两个平台包都装上，体积大约翻倍。Agent SDK v0.2.141 起照样能启动正确的那个；镜像里想省空间，删掉不匹配的那个，glibc 运行时的 x64 上是 `rm -rf node_modules/@anthropic-ai/claude-agent-sdk-linux-x64-musl`。
- **用 `bun build --compile` 打成单文件可执行程序**，SDK 在运行时解析不到内置二进制，同样报 `Native CLI binary for <platform>-<arch> not found`。办法是把平台二进制当文件资源嵌进去，启动时用 `extractFromBunfs()` 解到一个真实路径，再交给 `pathToClaudeCodeExecutable`。

## 配置对象：`Options` 与 `ClaudeAgentOptions`

每次 `query()` 收一个配置对象，TypeScript 叫 `Options`，Python 叫 `ClaudeAgentOptions`，字段都可省。命名规律是 camelCase 对 snake_case（`maxTurns` 对 `max_turns`），唯一例外是 Python 的 `AgentDefinition`，多词字段保留 camelCase。只写一个名字的字段，两种语言同名。

一个会话的配置有三个来源：设置文件、环境变量、启动时传的配置对象。这张表管的是第三个，也是最常改的那个：每个字段都可省，什么都不传就按 SDK 的默认值跑。表里挑的是会用到的字段，完整的类型和默认值以两种语言的参考页为准。读表时记住两件事：标了适用语言的字段，另一种语言要么没有，要么做法不同，照表里写的来；「何时用」一列只是最常见的理由，不是唯一理由。

| 字段 | 取值 | 默认 | 何时用 |
| --- | --- | --- | --- |
| `model` | 别名或完整模型名 | Claude Code 的默认模型 | 钉死模型，或换小模型 |
| `fallbackModel` / `fallback_model` | 单个模型或逗号分隔的备份列表 | — | 主模型过载或不可用时切备份 |
| `cwd` | 路径 | 进程工作目录 | 每个会话一个目录。没有 setter，换目录就新开会话 |
| `env` | 字典 | 继承父进程环境 | 走网关。TS 替换子进程环境，Python 合并 |
| `allowedTools` / `allowed_tools` | 工具名数组 | — | 预批。名单外的仍可用，由权限模式决定 |
| `disallowedTools` / `disallowed_tools` | 工具名数组 | — | 拒绝规则，`bypassPermissions` 下也生效 |
| `permissionMode` / `permission_mode` | `default`、`acceptEdits`、`plan`、`dontAsk`、`auto`、`bypassPermissions` | — | 见「权限策略」 |
| `settingSources` / `setting_sources` | `"user"`、`"project"`、`"local"` | user 和 project | `[]` 关掉文件系统配置 |
| `settings` | 文件路径或内联 JSON，TS 还收对象 | — | 注入权限规则 |
| `systemPrompt` / `system_prompt` | 字符串 | — | 换掉系统提示 |
| `maxTurns` / `max_turns` | 整数 | 不限 | 封顶轮数，`0` 等同不限 |
| `maxBudgetUsd` / `max_budget_usd` | 数值 | 不限 | 封顶花费，`0` 非法 |
| `skills` | 技能名数组、`"all"`、`[]` | 已发现的全启用 | 限制可调的技能 |
| `canUseTool` / `can_use_tool` | 异步回调 | — | 需要审批时问用户 |
| `includePartialMessages` / `include_partial_messages` | 布尔 | 关 | 逐字流式输出 |
| `outputFormat` / `output_format` | `{ type: "json_schema", schema }` | — | 要校验过的 JSON |
| `continue` / `continue_conversation`、`resume`、`forkSession`（仅 TS） | 布尔 / 会话 ID | — | 见「会话」 |
| `persistSession`（仅 TS） | 布尔 | 写盘 | `false` 时只在内存。Python 在 `env` 里设 `CLAUDE_CODE_SKIP_PROMPT_HISTORY` |
| `sessionStore` / `session_store` | `SessionStore` 实现 | — | 会话外置存储 |
| `additionalDirectories` / `add_dirs` | 路径数组 | — | 够到工作目录外的文件 |

「—」表示资料没给默认值，以官方为准。

**工具名单。** 表里有三个长得很像的字段，管的不是一件事。`allowedTools` / `allowed_tools` 是预批：名单里的工具，调用时不用停下来等审批。名单外的工具照样可用，Claude 调到它们时由权限模式裁决。`disallowedTools` / `disallowed_tools` 是拒绝规则，命中就拦。`tools` 数组是圈定工具集：只列你要的内置工具。别把 `allowedTools` 当白名单用，那样想当然的代价是 `bypassPermissions` 下名单外的工具会直接跑。

**设置文件。** `settingSources` 管从文件系统加载哪些来源，settings 文件和 `CLAUDE.md` 都从这些来源进来。合并规则：你传的权限规则和大多数列表是**追加**到文件里的同名列表；多数单值以你传的为准；只有托管策略 settings 优先级更高。

**模型。** `model`、settings、环境变量都没指定时用 Claude Code 的默认模型。`fallbackModel` 是备份：主模型过载或不可用时切过去，每个用户轮次开头重试主模型，故障过去自动切回。

```typescript
const options = { model: "claude-fable-5", fallbackModel: "claude-opus-5,claude-sonnet-5" };
```

TypeScript 里备份等于主模型，启动即报错。Messages API 的 `temperature`、`top_p`、`max_tokens` 在配置对象上没有对应字段；要控输出，设 effort level 或花费上限。

**环境变量。** 这一步最容易踩：TypeScript 的 `env` **替换**整个子进程环境，要保留 `PATH`、`HOME`、`ANTHROPIC_API_KEY` 就展开 `process.env`；Python 的 `env` 是**合并**，你的值覆盖继承来的。

```typescript
const options = { env: { ...process.env, ANTHROPIC_BASE_URL: "https://gateway.example.com" } };
```

Python 写 `ClaudeAgentOptions(env={"ANTHROPIC_BASE_URL": "https://gateway.example.com"})`。不传 `env` 时两种语言都继承父进程环境。

**工作目录。** Claude Code 由 `cwd` 决定加载哪个项目的 settings 和 hooks、到哪里发现 skills、会话归属哪个项目。`additionalDirectories` / `add_dirs` 给的是目录外的文件访问权，不是配置来源。

**两个上限。** 它们管的是两种失控：轮数封住「转圈不停」，预算封住「越干越贵」。单次调用和流式输入下的表现不一样，因为流式输入下会话在限额触发后还活着：

| | `maxTurns` / `max_turns` | `maxBudgetUsd` / `max_budget_usd` |
| --- | --- | --- |
| 触发后的结果 subtype | `error_max_turns` | `error_max_budget_usd` |
| 传 `0` | 不限 | CLI 启动时判为非法金额，会话不跑 |
| 单次 `query()` | 产出这条结果后抛异常 | 同左 |
| 流式输入 | 会话不结束，每条排队消息重新计数 | 跨消息累计，`/clear` 重新开始 |
| 流式输入（TS） | 最后一条响应是错误结果时，循环抛异常 | 同左 |

结论：单次 `query()` 外面永远包一层 `try`。

两个上限对 `0` 的态度不同，原因在单位。轮数是计数，`0` 轮没有意义，官方就把它定义成「不设限」，和不传一样。预算是金额，`0` 美元只能理解成「一分不许花」，所以启动时直接被拒。想关掉上限，别传 `0`，不传就行。再补两处容易算错的地方。`max_budget_usd` 只算这一次调用自己的花费，用 `resume` 恢复会话时带回来的历史花费不占额度。subagent 的花费会把 `total_cost_usd` 顶上去，要给它设边界，用查询上的深度、并发数和花费上限。

配置对象最稳的用法是「只读 + 封顶」。官方给的例子是一个汇总仓库里待办事项的会话：

```python
import asyncio

from claude_agent_sdk import ClaudeAgentOptions, ResultMessage, query


async def main():
    options = ClaudeAgentOptions(
        model="claude-sonnet-5",
        allowed_tools=["Read", "Glob", "Grep"],
        max_turns=8,
        cwd="/path/to/repo",
    )

    async for message in query(
        prompt="Summarize the open TODOs in this repo",
        options=options,
    ):
        if isinstance(message, ResultMessage) and not message.is_error:
            print(message.result)


asyncio.run(main())
```

把 `cwd` 指向你自己的一个项目再跑，结果消息到了就打印那个项目的待办汇总。四个字段各挡一类风险：模型钉死，不随默认模型漂移；预批的三个工具都是只读的，改不了东西；8 轮封顶，开放式任务跑不飞；工作目录显式给出，加载哪个项目的设置和 hooks、到哪里发现 skills、会话归哪个项目，全都确定了。

## agent 循环：五步、五种消息

每次会话都走同一个循环：

1. **收到 prompt。** 连同系统提示、工具定义、对话历史交给 Claude。SDK 先产出一条 `SystemMessage`，subtype 是 `"init"`，带会话元数据。
2. **评估并响应。** Claude 回文字、请求工具调用，或两者都有。每个内容块产出一条 `AssistantMessage`。
3. **执行工具。** SDK 跑工具、收集结果，hooks 可在执行前拦截、修改、阻断。
4. **重复。** 直到 Claude 的回复里没有工具调用。
5. **返回结果。** 一条纯文字的 `AssistantMessage`，再一条 `ResultMessage`，带最终文字、token 用量、费用、会话 ID。

**轮（turn）** 是循环走一遍：Claude 产出输出，里面有工具调用，SDK 执行，结果自动喂回去，这中间不把控制权交还你的代码。修 `auth.ts` 失败测试的例子要走四轮：跑 `npm test`、读两个文件、改完重跑、最后回一句纯文字。`maxTurns` 就照这个数：带工具调用的每轮算一轮，最后那条纯文字响应再算一轮。`max_turns=2` 会停在编辑之前，以 `error_max_turns` 收场、没有最终回复。没有上限时循环跑到 Claude 自己觉得完成为止，开放式 prompt（「改进这个代码库」）会跑很久。**生产 agent 默认设上限。**

定 `maxTurns` 之前先估任务的轮数。官方举了两个极端：问「这里有哪些文件」这类小问题，两三轮就完，一两轮调 `Glob`，最后一轮汇报结果；「重构 auth 模块并更新测试」这种复杂任务，Claude 每看完一轮结果就调整，几十次工具调用散在很多轮里。

下面这张表是消息流的图例。SDK 产出的消息不止这五类，另外还有一些可观测性事件，比如限流状态、任务通知，它们不参与驱动循环。驱动循环只需要这五类，每类对应循环里的一个位置：

| 类型 | 什么时候来 | 关键点 |
| --- | --- | --- |
| `SystemMessage` | 会话生命周期事件 | `subtype`：`init`、`compact_boundary`（压缩之后）、`informational`（状态条）、`worker_shutting_down`（宿主要退出） |
| `AssistantMessage` | Claude 回复的每个内容块各一条 | 同一次回复的多条共享一个 message ID |
| `UserMessage` | 每次工具执行后，带工具结果 | 你中途流式喂进去的输入也算 |
| `StreamEvent` | 只有开了部分消息才有 | 原始 API 流事件 |
| `ResultMessage` | 循环结束 | `subtype`、`result`、`session_id`、`usage`、`total_cost_usd` |

- TypeScript 里，`init` 之外的 system subtype 在 `SDKMessage` 联合类型里都是独立类型。
- `ResultMessage` 之后还可能跟少量尾部系统事件，比如 `prompt_suggestion`。**把流走完，别一见到 result 就 `break`。**
- 判类型：Python 用 `isinstance()`，TypeScript 判 `type` 字符串字段。`AssistantMessage` 和 `UserMessage` 把原始 API 消息包在 `.message` 里，内容块的路径是 `message.message.content`。

### 错误契约

单次 `query()` 遇到错误结果，先把这条结果产出给你，再抛异常；连接失败、进程崩溃这类不产出结果消息，直接抛。所以循环里按 `subtype` 分支（`success` 取 `result`，其余打印 `Stopped` 加 subtype），外面再包一层 `try`。只要结果，处理 `ResultMessage`；要进度，处理 `AssistantMessage`。

把这段契约写成能跑的代码，就是官方的那对示例。Python 版：

```python
import asyncio
from claude_agent_sdk import query, AssistantMessage, ResultMessage, TextBlock, ToolUseBlock


async def main():
    try:
        async for message in query(prompt="Summarize this project"):
            if isinstance(message, AssistantMessage):
                # Each AssistantMessage carries one content block
                for block in message.content:
                    if isinstance(block, TextBlock):
                        print(f"Claude: {block.text}")
                    elif isinstance(block, ToolUseBlock):
                        print(f"Tool call: {block.name}")
            if isinstance(message, ResultMessage):
                if message.subtype == "success":
                    print(message.result)
                else:
                    print(f"Stopped: {message.subtype}")
    except Exception as error:
        print(f"Session ended with an error: {error}")


asyncio.run(main())
```

两处写法各有原因。要按 `subtype` 分支，是因为撞上限和正常完成长得很像，都是一条结果消息，只有 `subtype` 分得清。要有 `try`，是因为单次 `query()` 产出错误结果之后还会抛，而连接失败、进程崩溃这类干脆不产结果消息，`except` 是你唯一能知道它们的地方。

三档处理方式，按需要选。只读 `ResultMessage` 最省事，拿到输出、费用和任务是成功还是撞了限额，代价是过程是黑箱。处理 `AssistantMessage` 能看到它每一轮做了什么、调了哪个工具。再开部分消息才有逐字输出，代价是文本要自己攒，见「流式输出」。

## 会话：continue、resume、fork

会话是 SDK 攒下的对话历史，自动写到磁盘。回到一个会话，agent 就有之前的完整上下文。先记住一条：**会话持久化的是对话，不是文件系统**，要给 agent 改过的文件做快照和回滚，用 file checkpointing。

| 你要做的东西 | 用什么 |
| --- | --- |
| 一次性任务 | 什么都不用加，一次 `query()` |
| 同一进程多轮对话 | Python 用 `ClaudeSDKClient`，TypeScript 每次传 `continue: true` |
| 进程重启后接着干 | `continue_conversation=True`（Python）/ `continue: true`（TypeScript），恢复当前目录最近的会话 |
| 恢复指定会话 | 存下会话 ID，传给 `resume` |
| 换个思路试，又不想丢原会话 | fork：新建一个以原会话历史的副本开头的会话，原会话不动 |
| 无状态，不想落盘 | TypeScript 设 `persistSession: false`；Python 在 `env` 里设 `CLAUDE_CODE_SKIP_PROMPT_HISTORY` |

continue 找的是目录下最近的会话，多用户应用别用它，两个用户会串；存下各自的会话 ID 走 `resume`。ID 在结果消息的 `session_id` 上，成功、出错都有；TypeScript 在 `init` 消息上能更早拿到，Python 里它嵌在 `SystemMessage.data` 里。

什么时候根本不用管会话？只发一个 prompt 的时候。一次 `query()` 内部本来就会走任意多轮，权限提示和 `AskUserQuestion` 也在循环里就地处理，不会结束这次调用。会话管理只在「多次发 prompt，且它们要共享上下文」时才进场。所以别因为任务要调很多次工具就把它拆成多次 `query()`，那样每段都要重新拉起子进程，还得自己把会话接上。

continue、resume、fork 选错的代价各不相同。continue 什么都不用记，代价是只能一次跑一段对话。resume 要多写一段存 ID 的逻辑，换来的是每个用户各找各的，还能回到不是最近的那一个。fork 多占一份历史，换来的是原会话原封不动，换个思路试砸了还能回去。

### Python：`ClaudeSDKClient`

它内部管会话 ID，每次 `client.query()` 自动接同一个会话，`client.receive_response()` 迭代这一次的消息。当异步上下文管理器用，连接自动建立和拆除。

```python
import asyncio
from claude_agent_sdk import ClaudeSDKClient, ClaudeAgentOptions


async def main():
    options = ClaudeAgentOptions(allowed_tools=["Read", "Edit", "Glob", "Grep"])
    async with ClaudeSDKClient(options=options) as client:
        await client.query("Analyze the auth module")
        async for message in client.receive_response():
            print(message)
        # 第二次查询自动接同一个会话
        await client.query("Now refactor it to use JWT")
        async for message in client.receive_response():
            print(message)


asyncio.run(main())
```

`query()` 默认每次新建会话、只做单次交互、不支持中断；`ClaudeSDKClient` 复用会话、支持多轮交互和中断、连接手动控制。连续对话用它。

Python 参考页把两者的差别列成了一张表：

| 能力 | `query()` | `ClaudeSDKClient` |
| --- | --- | --- |
| 会话 | 默认每次新建 | 复用同一个会话 |
| 对话 | 单次交互 | 同一上下文里的多次交互 |
| 连接 | 自动管理 | 手动控制 |
| 流式输入 | 支持 | 支持 |
| 中断 | 不支持 | 支持 |
| hooks、自定义工具 | 支持 | 支持 |
| 接着聊 | 靠 `continue_conversation` 或 `resume` 手动指定 | 自动 |
| 适用场景 | 一次性任务 | 连续对话 |

两处容易想反。流式输入两边都支持，不是 `ClaudeSDKClient` 的专利；真正只有它有的是中断。连接那行的「手动控制」指的是：用异步上下文管理器打开，进入和退出时自动建连、拆连；不走 `async with`，就自己调 `connect()` 和 `disconnect()`。漏了 `connect()` 会拿到 `CLIConnectionError`，报 `Not connected. Call connect() first.`，见「排障与踩坑」。交互式应用，比如聊天界面，或者「下一步做什么取决于 Claude 刚回什么」的流程，用 `ClaudeSDKClient`。

### TypeScript：`continue: true`

TypeScript SDK 没有持有会话的 client 对象。第一次 `query()` 建新会话，后续每次传 `continue: true`，SDK 到磁盘上找当前目录最近的会话接上。实验性的 V2 session API（`createSession()` 配 `send` / `stream`）已在 TypeScript Agent SDK 0.3.142 移除，旧项目里见到它，换成 `query()` 加会话选项。

TypeScript 这边把两段接起来是这样写的：

```typescript
import { query } from "@anthropic-ai/claude-agent-sdk";

// First query: creates a new session
try {
  for await (const message of query({
    prompt: "Analyze the auth module",
    options: { allowedTools: ["Read", "Glob", "Grep"] }
  })) {
    if (message.type === "result" && message.subtype === "success") {
      console.log(message.result);
    }
  }
} catch (error) {
  // A single-shot query() throws after yielding an error result,
  // so the follow-up query below still runs.
  console.error(`Session ended with an error: ${error}`);
}

// Second query: continue: true resumes the most recent session
for await (const message of query({
  prompt: "Now refactor it to use JWT",
  options: {
    continue: true,
    allowedTools: ["Read", "Edit", "Write", "Glob", "Grep"]
  }
})) {
  if (message.type === "result" && message.subtype === "success") {
    console.log(message.result);
  }
}
```

第一段的 `try` 不是为了好看：不包的话第一段出错就退出，第二段永远跑不到。示例里第二次调用把自己的 `allowedTools` 写全了，比第一次多了 `Edit`、`Write`，因为「重构成 JWT」要改文件。会话历史接上了，配置对象却是一次调用一份。

### 落盘到外部存储：`SessionStore`

默认转录是 `~/.claude/projects/` 下的 JSONL 文件，换机器就没了。`SessionStore` 适配器把它镜像到你的对象存储、KV 或数据库，解决三类问题：多机部署（Serverless、自动扩缩的 worker 不共享文件系统）、持久性、合规审计。

| 方法 | 必需 | 说明 |
| --- | --- | --- |
| `append(key, entries)` | 是 | 每批转录条目写到本地后被调 |
| `load(key)` | 是 | `resume` 或 `continue: true` 时在子进程启动前被调，会话不存在返回空 |
| `listSessions(projectKey)` | 否 | 不实现时 `continue: true` 直接抛异常 |
| `listSessionSummaries(projectKey)` | 否 | 不实现时回退到逐会话 `load` |
| `delete(key)` | 否 | 不实现时删除是空操作 |
| `listSubkeys(key)` | 否 | 不实现时只恢复主转录 |

`key` 的 `projectKey` 是工作目录的编码，所以**恢复时要工作目录一致**；`subpath` 标记 subagent 转录，比如 `subagents/agent-<id>`。开发和测试用 SDK 自带的 `InMemorySessionStore`，传 `sessionStore` / `session_store` 选项，恢复时再加 `resume`。写自己的适配器有四条规矩：

1. 条目当不透明的 JSON 值，按顺序存、按同顺序返回，深度相等即可。
2. 每批在 `append` 里调 `foldSessionSummary`（Python 是 `fold_session_summary`）维护摘要；带 `subpath` 的批次跳过。
3. `mtime` 持久化时自己打，和 `listSessions` 用同一个时钟。
4. 同一会话的读、折、写要串行，用事务、compare-and-swap 或锁。

四条规矩各有原因。条目当不透明值，是因为里面的格式归 SDK 所有；还回去的字节不必完全一样，后端重排了对象键（比如二进制 JSON 列类型）也没关系，深度相等即可。摘要放在 `append` 里顺带维护，是因为列出会话时要靠它一次读回全部元数据。跳过带 `subpath` 的批次，是因为 subagent 的转录不能算进主会话的摘要。`mtime` 要和 `listSessions` 用同一个时钟，否则「哪个会话最新」排不出来。读、折、写要串行，是因为同一会话的并发 `append` 会在摘要这个边车文件上打架。摘要条目里的 `data` 是 SDK 自己的状态，原样存，别去解释它。

先拿 SDK 自带的 `InMemorySessionStore` 把流程走通，再换成真后端。Python 版：

```python
import asyncio
from claude_agent_sdk import (
    ClaudeAgentOptions,
    InMemorySessionStore,
    ResultMessage,
    query,
)

store = InMemorySessionStore()


async def main():
    session_id = None
    try:
        async for message in query(
            prompt="List the Python files under src/",
            options=ClaudeAgentOptions(session_store=store),
        ):
            if isinstance(message, ResultMessage):
                session_id = message.session_id
    except Exception as error:
        print(f"Session ended with an error: {error}")

    # Resume from the store. The agent has full context from the first call.
    async for message in query(
        prompt="Summarize what those files do",
        options=ClaudeAgentOptions(session_store=store, resume=session_id),
    ):
        if isinstance(message, ResultMessage) and message.subtype == "success":
            print(message.result)


asyncio.run(main())
```

第一次调用挂上 store，从结果消息上记下会话 ID；第二次调用传同一个 store 实例加 `resume`，SDK 就从 store 而不是本地文件系统加载转录，agent 接着答出这些文件是干什么的。换成你的对象存储时，接口的调用序列不变，变的只是 `append`、`load` 背后的实现。

键还能换个算法。TypeScript 里如果在 `env` 里把 `CLAUDE_CODE_PROJECT_DIR_NAME` 和 `CLAUDE_CONFIG_DIR` 一起设上，SDK 就改用这个名字给条目建键，`resume` 和 `continue` 的查找也按它来（Agent SDK v0.3.234 起）。`listSessions`、`deleteSession` 这类独立 helper 不收 `env`、读的是进程环境，所以宿主进程的环境里要把这两个变量也设一遍。

## 流式输入与中断

单次输入的 `prompt` 是字符串。流式输入把它换成异步可迭代对象（Python `AsyncIterable[dict[str, Any]]`，TypeScript 同理），往正在跑的会话里继续喂用户消息：一次 `query()` 承载多个用户轮次，**每轮各出一条结果消息**。

| 你要的 | 用什么 |
| --- | --- |
| 给活跃会话加轮次（TypeScript） | `streamInput()` |
| 运行中打断当前这轮 | 只有 `ClaudeSDKClient` 支持，`query()` 不支持 |

先分清两件事，名字像，机制不同。「流式输出」是 SDK 把 Claude 正在生成的字往你这里送；「流式输入」是你往正在跑的会话里继续送用户消息。后者解决的是「一次任务里人要多次插话」：不用每插一句就结束一次 `query()`、再想办法接回会话。

官方的示例把流式输入和审批回调放在了一起，正好一次看两样东西。Python 版：

```python
import asyncio

from claude_agent_sdk import ClaudeAgentOptions, ResultMessage, query
from claude_agent_sdk.types import (
    HookMatcher,
    PermissionResultAllow,
    PermissionResultDeny,
    ToolPermissionContext,
)


async def can_use_tool(
    tool_name: str, input_data: dict, context: ToolPermissionContext
) -> PermissionResultAllow | PermissionResultDeny:
    # Display the tool request
    print(f"\nTool: {tool_name}")
    if tool_name == "Bash":
        print(f"Command: {input_data.get('command')}")
        if input_data.get("description"):
            print(f"Description: {input_data.get('description')}")
    else:
        print(f"Input: {input_data}")

    # Get user approval
    response = input("Allow this action? (y/n): ")

    # Return allow or deny based on user's response
    if response.lower() == "y":
        # Allow: tool executes with the original (or modified) input
        return PermissionResultAllow(updated_input=input_data)
    else:
        # Deny: tool doesn't execute, Claude sees the message
        return PermissionResultDeny(message="User denied this action")


# Required workaround: dummy hook keeps the stream open for can_use_tool
async def dummy_hook(input_data, tool_use_id, context):
    return {"continue_": True}


async def prompt_stream():
    yield {
        "type": "user",
        "message": {
            "role": "user",
            "content": "Create a test file in /tmp and then delete it",
        },
    }


async def main():
    async for message in query(
        prompt=prompt_stream(),
        options=ClaudeAgentOptions(
            can_use_tool=can_use_tool,
            hooks={"PreToolUse": [HookMatcher(matcher=None, hooks=[dummy_hook])]},
        ),
    ):
        if isinstance(message, ResultMessage) and message.subtype == "success":
            print(message.result)


asyncio.run(main())
```

三段代码各管一件事。`prompt_stream()` 是一个异步生成器，`yield` 出去的每一项就是一条用户消息：`type` 是 `"user"`，内容放在 `message.content`；把它交给 `prompt`，一次 `query()` 就承载了多个用户轮次。`can_use_tool` 是审批回调：任务是在 `/tmp` 下建一个测试文件再删掉，Claude 每要做其中一步，回调就把工具名和参数打到终端，等用户回答 `y` / `n`，除了 `y` 都当拒绝。`dummy_hook` 是官方注释里写明的必需 workaround：哑 hook 让流为 `can_use_tool` 保持打开。

TypeScript 这边对应的类型是 `AsyncIterable<SDKUserMessage>`；已经有活跃会话、要往里加轮次时用 `streamInput()`。Python 这边的操作都在 `ClaudeSDKClient` 上：`client.query()` 发一轮，`client.receive_response()` 迭代这一轮的消息，再 `client.query()` 就是下一轮。

两端的差别在中断。中断是把正在跑的这一轮打断，Python 参考页写得很直接：`query()` 不支持，只有 `ClaudeSDKClient` 支持。所以「用户点一下停止」这类需求，从第一天起就用 `ClaudeSDKClient`，别先用 `query()` 写，后面改不动。打断之后流里能看到什么，见后面「流式输出」里关于截断的那段。

流式输入下，限额和费用的规则都会变，「两个上限」那张表里列过，根子是同一个：会话一直活着。所以限额触发后会话不结束，费用也要按整次调用去读，见「费用追踪与上下文管理」。排障上认这几种报错：`Operation aborted`、`Claude Code process aborted by user`、`Prompt stream failed; closing stdin`，以及 Python `query()` 的循环没抛异常、没答完就停，官方把它们都归到排障页的流式输入一节；最后这种的原因和解法在「排障与踩坑」里。

## 审批与用户输入回调：`canUseTool`

Claude 要人介入只有两种情况：调用需要授权的工具，用 `AskUserQuestion` 问澄清问题。两种都触发 `canUseTool` 回调（Python `can_use_tool`），执行停住，直到你返回决定。这里是停在循环中间，`query()` 不结束，和「Claude 说完等你下一条」的普通轮不是一回事。回调收工具名、工具参数和上下文（建议的 `suggestions`，免得反复问；取消信号在 TS 是 `AbortSignal`，Python 的信号字段预留未用）。

```python
from claude_agent_sdk import ClaudeAgentOptions
from claude_agent_sdk.types import PermissionResultAllow, PermissionResultDeny


async def can_use_tool(tool_name, input_data, context):
    if input(f"Allow {tool_name}? (y/n): ").lower() == "y":
        return PermissionResultAllow(updated_input=input_data)
    return PermissionResultDeny(message="User denied this action")


options = ClaudeAgentOptions(can_use_tool=can_use_tool)
```

- 放行时用 `updated_input` 交回改过的参数。TypeScript 返回 `{ behavior: "allow", updatedInput: input }` 或 `{ behavior: "deny", message: "..." }`。
- **回调不是第一道关。** 拒绝规则、权限模式、放行规则都排在它前面，工作目录里的文件读取根本不经过它。要检查这些调用，用 `PreToolUse` hook。
- `dontAsk` 模式下不调回调。显式传了 `tools` 数组的话，里面要有 `AskUserQuestion`。
- 回调可以无限期挂着。用户可能很久才回，就别死等：让 `PreToolUse` hook 返回 `defer`，进程先退出，之后从持久化的会话恢复。

两种请求要分开处理，看 `tool_name`。是 `"AskUserQuestion"` 就是澄清问题：Claude 自己出题、出选项，你负责把它们呈现给用户、把选择传回去；这段流程里加不了你自己的问题，想问用户别的，在应用逻辑里另开一路。其余的工具名（比如 `"Bash"`、`"Write"`）是授权请求。

给用户看什么，决定审批有没有用。只弹一个「是否允许」，用户只能盲签。回调收到的 `input` 是工具参数，常见的几个：

| 工具 | 参数字段 |
| --- | --- |
| `Bash` | `command`、`description`、`timeout` |
| `Write` | `file_path`、`content` |
| `Edit` | `file_path`、`old_string`、`new_string` |
| `Read` | `file_path`、`offset`、`limit` |

把命令、目标文件、改动的先后内容摆出来，用户才判断得了。上下文里的 `suggestions` 是一组建议的 `PermissionUpdate`，用户点了「以后都允许」就靠它。

为什么它不是第一道关？因为位置在裁决链的最后：前面任何一步拍了板，回调就看不到这次调用。要审计每一次调用，包括那些根本到不了回调的，把检查挂在 `PreToolUse` hook 上，它在第 1 步。

`PermissionRequest` hook 是个不冲突的补充：Claude 在等审批时触发，拿它发外部通知，用户不必盯着终端。

## 权限策略：六步裁决

一次工具调用按六步走，前一步定了就不往下：

1. **hooks。** `PreToolUse` hook 可直接拒绝或放过；返回 `allow` 跳不过后面的拒绝规则和询问规则。
2. **拒绝规则。** `disallowedTools` 或设置文件里的 deny 规则。命中即拒，`bypassPermissions` 下照样拒，也不调 `canUseTool`。
3. **询问规则。** 设置文件里的 `ask` 规则。命中就落到 `canUseTool`，`bypassPermissions` 下也一样；`AskUserQuestion` 同理。
4. **权限模式。** 见下表。
5. **放行规则。** `allowedTools` 和设置文件里的 allow 规则。工作目录内的文件读取、只读 Bash 命令不用规则，这一步自己就放行。
6. **`canUseTool` 回调。** `dontAsk` 下跳过这一步，直接拒绝。

| `permissionMode` | 到了第 4 步 |
| --- | --- |
| `bypassPermissions` | 到这一步的一律放行，除「任何模式都不会自动放行」的动作 |
| `acceptEdits` | 自动批准文件编辑 |
| `plan` | 一部分调用落到你的回调，其余在 auto 模式可用时交给分类器 |
| `default` | 继续走放行规则 |
| `dontAsk` | 每个询问都当拒绝：继续走放行规则，放行不了就拒 |
| `auto` | 关键路径的删除（如 `rm -rf ~`）默认直接拒绝，不调回调 |

两处容易漏。关键路径删除放行规则批不了，`default` 模式下要审批，它是权限闸门，不是沙箱。TypeScript 里 `permissionMode: 'bypassPermissions'`、或 `allowedTools` 只写工具名（如 `"Read"`），调用会在 `canUseTool` 之前就放行，SDK 发一次 `CLAUDE_SDK_CAN_USE_TOOL_SHADOWED` 警告；要查就用 `PreToolUse` hook。

六步里有几条细则，分开「以为拦住了」和「真拦住了」。

- **hook 说放行，不等于放行关键路径。** `PreToolUse` hook 返回 `allow`，批不了目标被认成关键路径的 `rm`、`rmdir`（比如 `rm -rf ~`）。放行规则同样批不了；标了 `Dangerous rm operation not ruled out` 的命令，`Bash` 或 `Bash(*)` 规则也批不了。之后到不到你的回调，看权限模式：SDK 会话用 `auto` 模式时默认直接拒，不调回调。
- **有的调用绕过放行规则，直接落到回调。** `AskUserQuestion`，以及 server 标了 `_meta["anthropic/requiresUserInteraction"]` 的 MCP 工具（Claude Code v2.1.199 起），即使放行规则命中也要问人；`dontAsk` 下两者都直接拒。
- **TypeScript 独有的两个开关。** 自定义工具的 `permission_policy` 设成 `always_ask`，任何放行规则都批不了它，连 `allowedTools` 里的条目也不行。`permissionPrompts: 'none'`（Claude Code v2.1.259 起）让第 6 步不调回调，`PermissionRequest` hook 还有一次机会裁决，它也不管就拒绝。

那条 `CLAUDE_SDK_CAN_USE_TOOL_SHADOWED` 警告再补三点。它是 Node.js 进程警告，构造查询时发一次，不拦任何调用、不改任何选项。触发它的两种配置，警告文字能分清：`permissionMode: 'bypassPermissions'` 的以 `canUseTool will not be invoked: permissionMode 'bypassPermissions'` 开头；`allowedTools` 里只写工具名的条目（如 `"Read"`），以 `canUseTool will not be invoked for:` 开头，后面逐个列出这些工具。想让这些工具里需要审批的调用也走到回调，把它的条目从 `allowedTools` 里拿掉。设置文件里的放行规则，这个检查看不到，所以没警告不代表回调每次都被调到。要记录它，用 `process.on('warning', ...)` 匹配这个 code。

模式怎么选，按「有没有人在」来推。有界面、有人值守，用 `default`，该问的问到你的回调。没人值守，别靠回调：回调可以无限期挂着，没人答，循环就一直停在那儿。`dontAsk` 把每个询问都当成拒绝，任务该失败就失败，失败得可预期。

## 流式输出：逐字拿到增量

默认每生成完一个内容块，才产出一条完整的 `AssistantMessage`。要逐字输出，设 `include_partial_messages` / `includePartialMessages: true`，流里多出 `StreamEvent`，装的是原始 API 流事件，**文本要自己攒**。

```python
from claude_agent_sdk.types import StreamEvent

if isinstance(message, StreamEvent):
    event = message.event
    if event.get("type") == "content_block_delta":
        delta = event.get("delta", {})
        if delta.get("type") == "text_delta":
            print(delta.get("text", ""), end="", flush=True)
```

TypeScript 判 `message.type === "stream_event"`，文本在 `event.delta.text`。`StreamEvent` 只管主会话，subagent 的 token 级增量不转发。流被截断（打断、断线）时 `message_stop` 仍会到，`message_delta` 可能缺，别等它；回复在轮次结束后还显示「进行中」，就升级 SDK，Claude Code v2.1.290 起截断的流才保证带 `message_stop`。

## 结构化输出：校验过的 JSON

输出要进程序、进库、进界面，就别去解析自由文本。传 `output_format` / `outputFormat: { type: "json_schema", schema }`，agent 照常用工具，最后在结果消息的 `structured_output` 上给出校验过的 JSON。不合 schema 就重新提示；重试到上限仍不合，结果是错误 `error_max_structured_output_retries`。取值前先判断 `isinstance(message, ResultMessage) and not message.is_error and message.structured_output`。

| 事项 | 规矩 |
| --- | --- |
| Schema 版本 | 按 draft-07 校验，声明更新版本的被拒。Zod 默认产出 draft 2020-12，转换时写 `z.toJSONSchema(schema, { target: "draft-7" })`；Pydantic 用 `.model_json_schema()` |
| 不合法的 schema | 启动即失败并指出问题；v2.1.205 之前被静默忽略，agent 回普通文本。`format`（如 `"format": "email"`）只当注解，校验器不强制 |

为什么不让模型「按 JSON 格式回答」就算了？自由文本里标题、时长、原料、步骤混在一起，每次格式还不一样，你得写解析、做容错。官方那个菜谱应用的例子说的就是这个：要的是 `prep_time_minutes` 这样的数字字段，不是一句 "Prep time: 15 minutes"。结构化输出把形状提前用 schema 定死：agent 照常调工具干活，最后一步交出的是校验过的数据，直接进你的应用逻辑、数据库或界面。

schema 里能用这些：基本类型（object、array、string、number、boolean、null）、`enum`、`const`、`required`、嵌套对象、`$ref` 定义。手写 JSON Schema 可以，用 Pydantic 或 Zod 定义更省事：schema 由库生成，拿回来的数据还能再解析成带类型的对象——Pydantic 用 `FeaturePlan.model_validate(message.structured_output)`，Zod 用 `FeaturePlan.safeParse(message.structured_output)`。

## 自定义工具：进程内 MCP server

Python 用 `@tool`，TypeScript 用 `tool()`，把函数交给 Claude，都是四样：名字、描述、输入 schema、handler。包进 `create_sdk_mcp_server` / `createSdkMcpServer`，它跑在你的应用进程里，不另起进程。

```python
from claude_agent_sdk import ClaudeAgentOptions, tool, create_sdk_mcp_server


@tool("add", "Add two numbers", {"a": float, "b": float})
async def add(args):
    return {"content": [{"type": "text", "text": f"Sum: {args['a'] + args['b']}"}]}


calculator = create_sdk_mcp_server(name="calculator", version="2.0.0", tools=[add])

options = ClaudeAgentOptions(mcp_servers={"calc": calculator}, allowed_tools=["mcp__calc__add"])
```

| 事项 | 做法 |
| --- | --- |
| schema | TS 用 Zod，字段上 `.describe()` 给描述。Python 用 `{"latitude": float}`，`Annotated[float, "Latitude coordinate"]` 给描述；要枚举、可选字段、嵌套对象，直接传 JSON Schema |
| 返回值 | `content` 必填（块类型 `"text"`、`"image"`、`"audio"`、`"resource"`、`"resource_link"`），`structuredContent` 可选，`isError: true` 表示工具失败。无副作用的工具设 `readOnlyHint: true`，Claude 能并行调 |

TypeScript 这边 schema 用 Zod 写，字段上 `.describe()` 给的描述 Claude 看得见，handler 的 `args` 类型直接从 schema 推出来，不用再写一遍。注册和授权的步骤与前面的计算器相同：server 交给 `mcpServers`，`allowedTools` 里写全名；server 上工具多了，逐个列，或者用通配一次预批，比如 `mcp__weather__*` 覆盖这个 server 暴露的所有工具。

定义完只是第一步，剩下几件事决定 Claude 用得对不对。参数可选：TypeScript 给 Zod 字段加 `.optional()`；Python 的字典 schema 要求每个键都在，改传 JSON Schema 形式，把它从 `required` 里拿掉，handler 里用 `args.get()` 读；想要类型化又带可选键，Python 用 `TypedDict` 类，`NotRequired` 的键不进 `required`。报错：返回 `isError: true`，自己组织 Claude 读到的提示，不把原始异常直接抛给它。返回图片或文件用 `image`、`resource` 块；要机器可读的结果就设 `structuredContent`。工具多到上下文装不下，用 tool search 按需加载；反过来只想要一部分内置工具，传 `tools` 数组只列要的。

Python 的 `ToolAnnotations` 还有几个字段，都可省：`readOnlyHint`（默认 `False`）、`destructiveHint`（默认 `True`）、`idempotentHint`（默认 `False`）、`openWorldHint`（默认 `True`），以及 `maxResultSizeChars`（默认 `None`，上限 500,000，超过的文本结果会被存成文件而不留在对话里）。这些只是行为提示，官方明说别拿它们做安全决策：`readOnlyHint` 是你声明的，不是 SDK 验证过的。

## MCP：接外部工具

server 有三种形态：本地进程（stdio，写 `command` 和 `args`）、HTTP、进程内 SDK server。用 `mcp_servers` / `mcpServers` 在代码里配，或放项目根的 `.mcp.json`，后者要 `setting_sources` 里有 `"project"`。

```python
from claude_agent_sdk import ClaudeAgentOptions

options = ClaudeAgentOptions(
    mcp_servers={"claude-code-docs": {"type": "http", "url": "https://code.claude.com/docs/mcp"}},
    allowed_tools=["mcp__claude-code-docs__*"],
)
```

工具全名 `mcp__<server 名>__<工具名>`，server 名里的 `.` 和空格换成 `_`。**MCP 工具必须显式授权**，不授权时 Claude 看得见、调不了。

第一轮会等 stdio、没有缓存工具列表的 HTTP / SSE、进程内 SDK server 连上，上限 `MCP_TIMEOUT`（默认 30 秒）；想自己定等待时长，在 `env` 里设 `CLAUDE_CODE_MCP_STARTUP_WAIT_MS`（Claude Code v2.1.274+）。协议本身见 [MCP](./06-MCP.md)。

## hooks：在 agent 事件上挂回调

hook 是挂在 agent 事件上的回调：拦危险操作、审计、改输入输出、跟踪会话生命周期。在 `options.hooks` 里按事件名注册，`matcher` 过滤目标，回调返回决定；空对象 `{}` 表示不干预。

```python
from claude_agent_sdk import ClaudeAgentOptions, HookMatcher


async def protect_env_files(input_data, tool_use_id, context):
    file_name = input_data["tool_input"].get("file_path", "").split("/")[-1]
    if file_name.lower() == ".env":
        return {"hookSpecificOutput": {
            "hookEventName": input_data["hook_event_name"],
            "permissionDecision": "deny",
            "permissionDecisionReason": "Cannot modify .env files",
        }}
    return {}


options = ClaudeAgentOptions(hooks={"PreToolUse": [HookMatcher(matcher="Write|Edit", hooks=[protect_env_files])]})
```

两种语言都有的事件：`PreToolUse`（工具调用请求，可拦截、可改）、`PostToolUse`、`PostToolUseFailure`、`UserPromptSubmit`、`Stop`、`SubagentStart` / `SubagentStop`、`PreCompact`（请求压缩对话）、`PermissionRequest`、`Notification`。另有 23 个事件只在 TypeScript 里提供，机制细节见 [Hooks](./07-Hooks.md)。

这个示例有个盲区：matcher 只匹配 `Write` 和 `Edit`，Claude 改用 Bash 写 `.env` 就拦不住，要拦得靠沙箱。

hook 每次触发都走五步，拿上面的 `.env` 示例对一遍。第一步，事件发生，示例注册的是 `PreToolUse`。第二步，SDK 收集注册在这个事件上的 hook：既包括你放在 `options.hooks` 里的回调，也包括设置文件里的 shell 命令 hook，前提是对应的 `settingSources` / `setting_sources` 条目开着，默认的 `query()` 选项就是开的。第三步，`matcher` 过滤，示例里的 `"Write|Edit"` 拿去和事件的目标（工具名）比，不带 matcher 的 hook 对这一类事件每次都跑。第四步，回调执行，拿到工具名、参数、会话 ID 等细节，示例里取的是 `file_path`。第五步，回调返回一个决定：放行、拦下、改输入，或往对话里注入内容，示例返回的是拒绝。

第二步值得多想一层。默认配置下，工作目录所在项目的设置文件里注册了 hook，它就会在你的 SDK 会话里照常执行。产品不想让仓库自带的 hook 生效，把 `setting_sources` / `settingSources` 设成 `[]`，或者不放 `"project"`。

这个示例除了 Bash 那个盲区，还有一个：它按 `/` 切路径取文件名。Windows 上 `file_path` 用反斜杠，比如 `C:\project\.env`，这个 hook 就拦不住对它的 Write 或 Edit。

两种语言都有的 10 个事件里，`UserPromptSubmit` 有个容易忽略的触发条件：Claude Code 自己发起的轮次也会触发，不只是你提交的 prompt。

只在 TypeScript 里提供的事件共 23 个，Python SDK 没有：

| 事件 | 触发时机 | 典型用途 |
| --- | --- | --- |
| `PostToolBatch` | 一整批工具调用都返回了，每批一次，在下一次模型调用之前 | 给整批一次性注入约定 |
| `UserPromptExpansion` | 用户输入的命令或 MCP prompt 在到达 Claude 之前展开成提示词；Claude 自己调用 skill 时不触发 | 拦住某个命令被直接调用，或在该命令被输入时加上下文 |
| `MessageDisplay` | 带文字的 assistant 消息完成，每条消息一次，带完整文字 | 改显示的文字，不动转录 |
| `StopFailure` | 这一轮以 API 错误结束，而不是正常停止 | 记录失败、发告警 |
| `PostCompact` | 对话压缩完成 | 记录生成的摘要 |
| `PreModelSwitch` | 请求切换模型，发生在切换之前（可拦） | 阻止切到某个模型 |
| `PostModelSwitch` | 会话的模型变了，包括自动回落 | 针对新模型给 Claude 专门的指引 |
| `PermissionDenied` | auto 模式拒绝了一次工具调用，包括没有分类器裁决的拒绝 | 记录拒绝，或告诉模型可以重试；对无裁决的拒绝，Claude Code 会忽略 `retry: true` |
| `SessionStart` | 会话初始化 | 初始化日志和遥测 |
| `SessionEnd` | 会话终止 | 清理临时资源 |
| `Setup` | 会话的建立与维护 | 跑初始化任务 |
| `TeammateIdle` | 队友 agent 空闲下来 | 重新分派任务或通知 |
| `TaskCreated` | 通过 `TaskCreate` 工具创建了任务 | 强制任务的命名规范 |
| `TaskCompleted` | 任务被标记完成 | 任务关闭前要求测试通过 |
| `Elicitation` | MCP server 在任务中途请求用户输入 | 用程序回应 MCP 的输入请求 |
| `ElicitationResult` | 用户回应了 MCP 的 elicitation | 在回应回到 server 之前修改或拦下 |
| `ConfigChange` | 配置文件变化 | 动态重载设置 |
| `InstructionsLoaded` | `CLAUDE.md` 或规则文件被加载进上下文 | 审计哪些指令文件被加载 |
| `WorktreeCreate` | Claude Code 需要 worktree，由 hook 而不是 git 来建 | 建 worktree，把路径放进 `hookSpecificOutput.worktreePath` 返回 |
| `WorktreeRemove` | `WorktreeCreate` hook 建的 worktree 正在被移除 | 清理工作区资源 |
| `CwdChanged` | 会话中工作目录变了 | 按目录重载环境变量 |
| `FileChanged` | 被监视的文件被修改、创建或删除 | 项目文件变了就重载配置 |
| `DirectoryAdded` | 会话中添加了工作目录 | 给中途加进来的仓库装依赖 |

事件多不等于该多用。Python 项目用不到这 23 个；两种语言都有的那 10 个，已经覆盖了官方列的五类用途：拦危险操作、审计、改输入输出、要求人工审批、跟会话生命周期。事件的字段和 shell 命令 hook 的写法见 [Hooks](./07-Hooks.md)。

## subagents：派子 agent 干活

subagent 是主 agent 派出去干子活的独立 agent 实例，换来上下文隔离（中间的工具调用留在它那儿，只交回最后一条消息）、并行、专属指令和工具限制。来源三种：`agents` 选项里编程定义（官方推荐，同名时优先于文件）、`.claude/agents/` 下的 markdown 文件、内置的 `general-purpose`。Claude 通过 `Agent` 工具调它们，`allowed_tools` 里要放行 `Agent`。

| 字段 | 说明 |
| --- | --- |
| `description`、`prompt` | 必填：什么时候用它（Claude 据此选）、它的系统提示 |
| `tools`、`disallowedTools` | 允许的工具名，列了不等于预批，省略则继承全部可用工具；要去掉的可写 `mcp__server`、`mcp__server__*`、`mcp__*` |
| `model` | 别名 `'fable'`、`'opus'`、`'sonnet'`、`'haiku'`、`'inherit'`，或完整模型 ID |
| `skills`、`maxTurns` | 预载的技能名，最多前 32 个；到上限时输出标为 partial，可恢复它接着跑 |
| `autoCompactWindow`、`omitClaudeMd` | 仅 TS 有：调低自动压缩窗口；不加载 `CLAUDE.md` |

默认在后台跑，`Agent` 工具结果带 `status: "async_launched"`，报告后面某一轮才到；Claude 下一步要用报告时会等，返回 `status: "completed"`。文件式定义见 [Subagent](./08-Subagent.md)。

`AgentDefinition` 余下的字段：

| 字段 | 取值 | 说明 |
| --- | --- | --- |
| `memory` | `'user'`、`'project'`、`'local'` | 这个 agent 的记忆来源 |
| `mcpServers` | 字符串或对象的数组 | 它能用的 MCP server，写名字或内联配置 |
| `initialPrompt` | 字符串 | 它作为主线程 agent 运行时，自动作为第一个用户轮次提交；被当 subagent 调用时忽略 |
| `background` | 布尔 | 被调用时作为不阻塞的后台任务跑 |
| `effort` | `'low'`、`'medium'`、`'high'`、`'xhigh'`、`'max'` 或数字 | 它的推理投入级别 |
| `permissionMode` | `PermissionMode` | 它内部执行工具的权限模式，何时生效按 subagent 的继承规则 |

`description` 是给主 agent 看的「什么时候找我」，写得含糊，Claude 就不知道该派谁。`prompt` 是它的系统提示，专属知识放这里，不占主 agent 的上下文。`model` 省略时按 Claude Code 的 subagent 模型顺序来选；写 `'inherit'` 就用派生它的那个 agent 的模型。留白不等于「保守默认」：模型交给默认顺序定，工具继承全部。

等不等报告，默认由 Claude 判断：下一步要用报告就等。想自己定，两条路：在 prompt 里写明，比如 "run the test-runner agent and wait for it"；或者在定义里把 `background` 设为 `true`，让它留在后台。

不定义任何 agent，Claude 也能通过 `Agent` 工具调内置的 `general-purpose`。不想要这个默认行为，设 `CLAUDE_AGENT_SDK_DISABLE_BUILTIN_AGENTS=1`，之后不带 `subagent_type` 的调用会以 `subagent_type is required` 失败。

## skills 与斜杠命令

skills 只能是磁盘上的文件（`.claude/skills/<name>/SKILL.md`），没有编程注册的 API，默认从用户目录、项目目录到仓库根的各级父目录、以及 `add_dirs` 里的各目录发现。`skills` 选项收技能名列表、`"all"`、`[]`；设了之后 SDK 自动把启用的技能加进 `allowed_tools`，另传 `tools` 数组的话里面要含 `"Skill"`。

- 确认加载：看 `init` 消息的 `skills` 数组。
- 名字只认精确匹配：自己的写目录名，插件的写 `plugin:skill`。没列出的技能模型看不见、Skill 工具拒绝，但文件仍在盘上，Read 和 Bash 够得着。
- 按名字派发：prompt 里直接发 `/<name>`，不看 `skills` 选项。v2.1.274 起没匹配上的不报错，当普通消息发给 Claude，白花一轮模型调用。

写法见 [Skills](./05-Skills.md)。

`skills` 名单还管不到两处：subagent，和按名字派发。想彻底禁掉一个技能，只改名单不够。名单只认精确名字，某一项当不了精确名字，`query()` 在会话开始前就拒绝整个名单；`add_dirs` 里多个目录的技能重名时，后加目录里的带前缀名，比如 `../api` 和 `../web` 里都有 `verify`、按这个顺序加的，就写 `verify` 和 `web:verify`（Claude Code v2.1.309 起）。

SDK 里能派的命令不止技能一种，`/<name>` 背后有四类东西：内置命令，逻辑写死在 Claude Code 进程里，比如 `/compact`；自带的技能，随 Claude Code 打包，比如 `/code-review`；你自己的技能，只要能被用户调用，名字就自动进了命令面；自定义命令文件，较老的形态，是 `.claude/commands/` 下的扁平 Markdown 文件，文件名就是命令名，官方推荐的后继者是技能。

当前会话里有哪些能派，看 `init` 消息的 `slash_commands` 字段（Python 里是 `message.data["slash_commands"]`）。需要交互终端的命令，比如 `/theme`、`/terminal-setup`，不在里面。

还有两种结果要会认。没匹配上的 `/<name>`，v2.1.274 之前是直接返回 `Unknown command: /<name>` 作为结果，不调模型。`/<name>` 是内置命令但当前环境不可用，比如 `/theme`：返回 `/theme isn't available in this environment.` 作为结果，同样不调模型。

## 费用追踪与上下文管理

先记住：结果消息上的 `total_cost_usd` 是**客户端估算，不是账单**。SDK 用打包时内置的价目表在本地算，价格变了、SDK 不认识某个模型、有它算不了的计费规则，就会偏。别拿它给终端用户计费或触发财务动作。

| 字段 | 含 subagent |
| --- | --- |
| `usage` | 不含，只算顶层循环 |
| `total_cost_usd` | 含 |
| `model_usage` / `modelUsage` | 含，按模型拆 |

- 用 `resume` 恢复的调用，结果报的是**整个会话**的花费。Python 的 `total_cost_usd` 是可选值，读之前判 `None`。
- 流式输入下每轮各有一条结果：`usage` 只管这一轮，`total_cost_usd` 是整次调用的累计，读最新一条，别逐轮相加。

算账之前先定清楚三个范围。**一次调用**是调一次 `query()`，里面可能有多个步骤；**一步**是调用里的一次请求加响应，每步产出带用量的 assistant 消息；**会话**是由会话 ID 通过 `resume` 串起来的一串调用。结果消息上的数属于哪个范围，决定了能不能相加。

逐条的 assistant 消息别直接加。Claude 一轮里用多个工具时，这一轮的多条消息共享同一个 message ID、同一份用量，按 ID 去重才算得对。所以要做整棵 agent 树的 token 统计，用 `model_usage` / `modelUsage`，`usage` 一旦有嵌套就少算。

「别逐轮相加」还有一层原因。你发 `/clear`、`/reset`、`/new` 中的任何一个，累计就从头开始，而在一次 `query()` 内部没有别的东西会重置它。算总账时只有三类结果有用：每次 `/clear` 之前最后一条结果，存着上一次重置以来的总数；之后每条结果，从那次重置接着算；最后一条结果。把每次 `/clear` 前的最后一条和调用的最后一条相加就是整次调用，其余的都被后面的覆盖了。TypeScript 每次重置时产出一条 `SDKConversationResetMessage`，Python 对应 `ConversationResetMessage`；Python SDK v0.2.137 之前迭代器会丢掉这条消息，那些版本得自己数发出去的 `/clear`。

估算为什么会偏，除了价目表打包在 SDK 里，还有一条它算得了、但你可能没料到的规则：数据驻留定价。一次响应的 `usage` 报 `inference_geo: "us"` 时，SDK 把这次响应 token 的牌价乘 1.1，网页搜索这类按请求计的费用不乘（TypeScript Agent SDK v0.3.239 起、Python Agent SDK v0.2.144 起）。设置了 `modelPricing` 表，估算就按那张表算。还有一处别拿去对账：会话崩溃时的最后一条结果，`total_cost_usd` 可能是清过零的。

上下文压缩自动发生，不用触发；压缩之后会来一条系统消息（TypeScript 是 `SDKCompactBoundaryMessage`）。想在摘要前留住完整转录，挂 `PreCompact` hook。

## 托管与云厂商

容器重启、缩容、换节点，本地磁盘上的三样东西就没了：会话转录（`~/.claude/projects/`）、`CLAUDE.md` 记忆文件（用户层在 `~/.claude/CLAUDE.md`，项目层在工作目录）、工作目录产物。转录靠 `SessionStore` 外置，后两样得自己想办法，比如挂卷。

| 会话形态 | 适合 | 要点 |
| --- | --- | --- |
| 临时会话 | 一次性任务 | 每个任务一个容器，入口脚本从 `TASK_PROMPT` 环境变量读任务，做完销毁 |
| 长驻会话 | 自主行动、高吞吐消息流 | 暴露 HTTP 或 WebSocket 端点；TS 用 `streamInput()`，Python 用 `ClaudeSDKClient` |
| 混合会话 | 多次交互、中间长时间空闲 | 临时容器启动时从 `SessionStore` 取、更新写回，store 是必需项 |
| 多 agent 容器 | 需要紧密协作的多个 agent，比如在共享环境里互相交互的多 agent 模拟 | 一个容器里跑多个 SDK 子进程；每个 agent 一个工作目录，别互相覆盖文件；隔离设置加载，别让各自的 `CLAUDE.md` 串到别的 agent |

- 一个并发会话一个子进程。资源起点是每个 agent 1 GiB 内存、5 GiB 磁盘、1 CPU。
- 预热：TypeScript 的 `startup()` 在拿到 prompt 前就起子进程、完成初始化握手，之后 `.query("...")` 直接用；`prewarm()`（alpha）在工作目录还不知道时先备一个。
- 选沙箱 provider 看五点：谁运营、冷启动、持久存储、计费方式、网络。第三方 provider 见「快速上手」；不想自己跑 agent 循环，换 Managed Agents。

## 安全

威胁有两种：prompt injection（agent 处理的文件、网页、用户输入里带的指令）和模型出错。内置四道防线：权限系统；关键路径删除要审批；网页搜索先摘要再进上下文；沙箱模式限制 Bash 的文件系统和网络访问，见 [沙箱](./15-沙箱.md)。

| 隔离技术 | 强度 | 性能开销 | 复杂度 |
| --- | --- | --- | --- |
| 沙箱运行时（sandbox-runtime） | 好，默认即安全 | 很低 | 低 |
| 容器（Docker） | 取决于配置 | 低 | 中 |
| gVisor | 极好（配置正确时） | 中到高 | 中 |
| 虚拟机（Firecracker、QEMU） | 极好（配置正确时） | 高 | 中到高 |

铁律：SDK 应用连同 Claude Code 跑在隔离边界**里面**，上表限制的是 agent 从里面能摸到什么。API key 别放进 agent 环境，由边界外的代理注入。沙箱运行时和宿主共享内核，代理默认不做 TLS 检查，域名前置可能绕过白名单。容器加固常用 `--cap-drop ALL`、`--read-only` 配 `--tmpfs`、`--network none`、`--user 1000:1000`，别挂 `~/.ssh`、`~/.aws`、`~/.config`。白名单只放 agent 需要的域名：白名单内的域名，它都能把数据发过去。

## 排障与踩坑

下面的症状都来自官方排障页和各功能页的说明。先按症状找到行，表后面是每条的因果：

| 症状 | 原因 | 解法 |
| --- | --- | --- |
| Python 报 `Claude Code not found at: ...`，你的 shell 里 `claude` 明明能跑 | `cli_path` 指向了不存在的文件，或应用进程的 `PATH` 和你的 shell 不同（IDE、服务管理器起的进程常见） | 确认 `cli_path` 指向 `claude` 本体；在应用实际运行的环境里验证 `claude --version` |
| Python `ProcessError`，`Error output` 只是句固定文案 | CLI 非零退出，那行不是真实的 stderr | 退出码在 `exit_code` 属性；要真实 stderr，在 `ClaudeAgentOptions` 里传 `stderr` 回调 |
| Python 流式输入的循环没抛异常、没答完就停 | 流没为 `can_use_tool` 留住 | 照官方示例挂一个哑 hook：`hooks={"PreToolUse": [HookMatcher(matcher=None, hooks=[dummy_hook])]}`，`dummy_hook` 返回 `{"continue_": True}` |
| Python `CLIConnectionError`：`Refusing to execute batch script '...claude.cmd'` | Windows 上 SDK 要执行的 CLI 路径是 `.bat` / `.cmd` 批处理脚本，npm 安装生成的 `claude.cmd` shim 就是 | 有意的安全加固，不是装坏了。换成原生可执行文件：`cli_path` 指向 `claude.exe`，或者去掉这个选项；PowerShell 里原生安装 `irm https://claude.ai/install.ps1 \| iex`；x64 Windows 装 `claude-agent-sdk` 的 wheel，自带 `claude.exe` |
| Python `CLIConnectionError`：`Not connected. Call connect() first.` | 在 `ClaudeSDKClient` 连接之前、或断开之后调用了它的方法 | 先 `await client.connect()`，或者用 `async with ClaudeSDKClient() as client:` 打开，进入时自动连接 |
| 连接时报 `Failed to start Claude Code: <detail>`（Python 抛 `CLIConnectionError`），或 TypeScript 的 `Claude Code native binary at <path> exists but failed to launch` | 路径上有文件但跑不起来：文本文件、目录、没有执行权限的文件。镜像里常见的是内置二进制和容器的架构或 libc 不匹配，或者构建时丢了执行权限 | 确认路径指向 `claude` 本体且有执行权限；不需要自定义路径就去掉 `cli_path` / `pathToClaudeCodeExecutable`，让 SDK 用内置的那份；在镜像构建阶段重装 SDK，或按实际运行的架构重建镜像 |

逐条说因果。

**Windows 批处理那条是 SDK 主动拒绝，不是装坏了。** Windows 执行批处理脚本，是把启动改写成 `cmd.exe /c` 调用；`cmd.exe` 在执行时会重新解析整条命令行，参数值里就能夹带命令被执行，又没有可靠的转义办法。大多数 Windows 安装碰不到它：`claude-agent-sdk` 的 Windows x64 wheel 自带 `claude.exe`，SDK 优先用内置的 CLI，其次是自己发现的原生 `claude.exe`，最后才落到批处理 shim。碰到的只有两种情况：你把 `cli_path` 指到了 `.bat` / `.cmd` 文件；或者安装里既没有内置的、也没有原生的 `claude.exe`，比如 ARM64 Windows 上从源码装，`PATH` 上只有 npm 的 shim。设了 `cli_path`，SDK 就跳过自动发现，所以光装原生版不够，还得把这个选项指过去或者删掉。`claude-agent-sdk` 0.2.124 之前没有这道检查，直接经 `cmd.exe` 拉起批处理。

**`Not connected` 那条是生命周期问题。** 照报错做：上下文管理器在进入时就连接，所以用 `async with` 的代码碰不到它；自己管连接的代码，每个方法之前都得有一次成功的 `connect()`。

**`ProcessError` 那条还有后半截。** Python 里 CLI 报了错误结果再退出，抛的是 `ResultError`；没报错误结果就退出，才是裸的 `ProcessError`。`ResultError` 是 `ProcessError` 的子类，`except ProcessError` 两种都接得住；要分开处理，把 `except ResultError` 写在前面。`claude-agent-sdk` 0.2.140 之前，错误结果的退出只是一个普通的 `Exception`。TypeScript 这边，CLI 非零退出是一个普通的 `Error`，没有 SDK 的错误类可接，只能把循环包进 `try` / `catch`、按消息匹配：`Claude Code process exited with code 1. stderr: <tail of the CLI's stderr>`，末尾带一段 stderr；被信号杀掉时报 `Claude Code process terminated by signal <name>`。想拿到完整的 stderr，同样在选项里传 `stderr` 回调。

**启动失败那条，在容器镜像里另有原因。** 镜像里跑不起来的，通常是内置二进制和容器的架构或 libc 不匹配，或者在镜像构建时丢了执行权限。TypeScript 的 native binary 报错后面会附一条 libc 方面的提示，当成一个可能的原因去查。

**流式输入那条**，官方示例的注释写得很直白：这是必需的 workaround，哑 hook 是为了让流为 `can_use_tool` 保持打开。别把它当成可有可无的优化删掉。

## 与手造 Agent、Codex SDK 的对照

和手写循环的取舍见开头「先定位」，再补一条：要自己从头定系统提示和工具集，Agent SDK 改不到根上，回到手写循环，见 [ReAct 循环与工具编排](../agent开发/02-ReAct循环与工具编排.md)。

Codex SDK 的逐项字段以 [Codex SDK 与非交互](../codex/11-SDK与非交互.md) 为准，本篇不替它下结论。对照时按同一张清单去问：进程模型、会话持久化、审批回调、流式输入与中断。

这四个维度各自落到具体问题：

| 维度 | 要问的问题 | 本篇对应的小节 |
| --- | --- | --- |
| 进程模型 | agent 跑在谁的进程里，一个会话占几个进程，怎么扩缩 | 先定位、托管与云厂商 |
| 会话持久化 | 对话历史落在哪，换机器还能不能接上，能不能分叉 | 会话 |
| 审批回调 | 裁决有几步，回调排在第几步，哪些调用根本到不了回调 | 审批与用户输入回调、权限策略 |
| 流式输入与中断 | 一次调用能不能承载多个用户轮次，正在跑的一轮能不能停 | 流式输入与中断 |

读完这篇，按你接下来要做的事挑下一篇：

- 要在 agent 里挂审计、拦截、生命周期逻辑，看 [Hooks](./07-Hooks.md)。本篇只讲了在 SDK 里怎么注册，每个事件的细节在那边。
- subagent 的文件式写法，看 [Subagent](./08-Subagent.md)；MCP server 的配置细节，看 [MCP](./06-MCP.md)；自己写工具时 schema 和 handler 该怎么设计，看 [工具设计](../agent开发/09-工具设计.md)。
- 技能和命令怎么写，看 [Skills](./05-Skills.md)；想把它们打包分发，看 [Plugins](./11-Plugins.md)。
- 设置文件和权限规则，看 [设置与权限](./14-设置与权限.md)；沙箱，看 [沙箱](./15-沙箱.md)。
- 会话的恢复与分叉，看 [会话管理](./20-会话管理.md)；上下文和成本，看 [上下文与成本](./19-上下文与成本.md)。
- 结构化输出和流式的通用原理，看 [结构化输出与流式](../agent开发/08-结构化输出与流式.md)；会话外置背后的持久化思路，看 [长时任务与持久化](../agent开发/13-长时任务与持久化.md)。
- 上生产后的隔离、凭据、网络管控，看 [企业部署与管控](./25-企业部署与管控.md)；token 和费用怎么监控，看 [监控成本与数据合规](./26-监控成本与数据合规.md)。

## 参考来源

- Claude Code 官方文档 [Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview)，本篇核实的各页都在同一目录下；核实日期 2026-11-24
- 逐页清单（官方原题）：[Quickstart](https://code.claude.com/docs/en/agent-sdk/quickstart)、[Configure your agent](https://code.claude.com/docs/en/agent-sdk/configuration)、[How the agent loop works](https://code.claude.com/docs/en/agent-sdk/agent-loop)、[Work with sessions](https://code.claude.com/docs/en/agent-sdk/sessions)、[Persist sessions to external storage](https://code.claude.com/docs/en/agent-sdk/session-storage)、[Handle approvals and user input](https://code.claude.com/docs/en/agent-sdk/user-input)、[Stream responses in real-time](https://code.claude.com/docs/en/agent-sdk/streaming-output)、[Get structured output from agents](https://code.claude.com/docs/en/agent-sdk/structured-outputs)、[Give Claude custom tools](https://code.claude.com/docs/en/agent-sdk/custom-tools)、[Connect to external tools with MCP](https://code.claude.com/docs/en/agent-sdk/mcp)、[Intercept and control agent behavior with hooks](https://code.claude.com/docs/en/agent-sdk/hooks)、[Subagents in the SDK](https://code.claude.com/docs/en/agent-sdk/subagents)、[Extend agents with skills](https://code.claude.com/docs/en/agent-sdk/skills)、[Configure permissions](https://code.claude.com/docs/en/agent-sdk/permissions)、[Track cost and usage](https://code.claude.com/docs/en/agent-sdk/cost-tracking)、[Hosting the Agent SDK](https://code.claude.com/docs/en/agent-sdk/hosting)、[Securely deploying AI agents](https://code.claude.com/docs/en/agent-sdk/secure-deployment)、[Troubleshoot the Agent SDK](https://code.claude.com/docs/en/agent-sdk/troubleshooting)、[TypeScript SDK reference](https://code.claude.com/docs/en/agent-sdk/typescript)、[Python SDK reference](https://code.claude.com/docs/en/agent-sdk/python)
- 更新日志：[TypeScript SDK CHANGELOG](https://github.com/anthropics/claude-agent-sdk-typescript/blob/main/CHANGELOG.md)、[Python SDK CHANGELOG](https://github.com/anthropics/claude-agent-sdk-python/blob/main/CHANGELOG.md)

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
