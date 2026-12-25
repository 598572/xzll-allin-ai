# Hermes 架构与 Agent 循环：拆开 AIAgent，看清一次请求怎么走完全程

> 对照 Hermes Agent 官方文档的 [Architecture](https://hermes-agent.nousresearch.com/docs/developer-guide/architecture)、[Agent Loop Internals](https://hermes-agent.nousresearch.com/docs/developer-guide/agent-loop)、[Provider Runtime Resolution](https://hermes-agent.nousresearch.com/docs/developer-guide/provider-runtime)、[Tools Runtime](https://hermes-agent.nousresearch.com/docs/developer-guide/tools-runtime)、[Prompt Assembly](https://hermes-agent.nousresearch.com/docs/developer-guide/prompt-assembly)、[Context Compression and Caching](https://hermes-agent.nousresearch.com/docs/developer-guide/context-compression-and-caching) 等页面核实，核实日期 **2026-11-24**；版本以官方为准。

前几章讲 Hermes 能做什么，这一章讲它怎么做到：一条消息从进来到出去，路过哪些模块，每个模块在哪个源码文件里，出了问题先看哪里。

读完你应该能做三件事：拿到一段卡住的会话，判断它卡在提示、Provider、工具还是压缩；想收窄或放宽 Agent 的能力时，知道改哪个配置；想写插件或接新 Provider 时，知道入口在哪。

## 1. 子系统地图

CLI、Gateway、ACP、Batch Runner、API Server、Python Library 六个入口，最终都汇到 `AIAgent`。它下面挂着提示组装、Provider 解析、工具分发、压缩与缓存、工具注册表，再往下是会话存储和各种工具后端。

| 子系统 | 关键文件 | 职责 | 出问题先看这里 |
|---|---|---|---|
| 入口 | `cli.py`、`gateway/run.py`、`acp_adapter/`、`batch_runner.py` | 接入各渠道，都汇到 `AIAgent` | 入口决定接哪套回调 |
| 循环核心 | `agent/conversation_loop.py`、`agent/turn_*.py`、`agent/agent_init.py` | 迭代准备、API 调用、API 报错、溢出、截断、恢复各阶段 | 卡住、报错、不退出 |
| 提示组装 | `agent/prompt_builder.py`、`agent/system_prompt.py` | 分层组装系统提示 | 没按我的规则来 |
| Provider 解析 | `hermes_cli/runtime_provider.py`、`hermes_cli/auth.py` | 选 Provider、API 模式、凭据 | 401、403、key 串了 |
| 压缩 | `agent/context_engine.py`、`agent/context_compressor.py`、`gateway/run_turn_hygiene.py` | 两层压缩，引擎可插拔 | 溢出、压得太早 |
| 缓存 | `agent/prompt_caching.py` | Anthropic prompt caching | 每轮全额计费 |
| 辅助模型 | `agent/auxiliary_client.py` | 视觉、摘要等旁路任务 | 摘要质量差 |
| 工具 | `tools/registry.py`、`model_tools.py`、`toolsets.py`、`agent/tool_executor.py` | 注册、发现、分组、分发 | 工具不出现、调不动 |
| 审批 | `tools/approval.py` | 危险命令识别 | 该拦没拦 |
| 终端 | `tools/terminal_tool.py`、`tools/environments/` | 终端编排与执行后端 | 命令超时、环境不对 |
| 持久化 | `persistence/`、`persistence_assembly.py` | 会话与状态存储 | 会话丢了 |
| 轨迹 | `agent/trajectory.py` | 导出 ShareGPT 格式轨迹 | 复盘模型看到了什么 |

三个陷阱先记住。

- `run_agent.py` 只是门面。循环本体在 `agent/conversation_loop.py`，各阶段拆在 `agent/turn_*.py`，构造时的接线在 `agent/agent_init.py`。按老习惯去 `run_agent.py` 找循环，找不到东西。
- `cli.py` 同理，是 `HermesCLI` 的门面，实现在 `hermes_cli/cli_*_mixin.py`。
- 数量别当硬约束。总览图写 70+ 工具、28 个 toolset，工具参考页写约 85 个工具。终端后端三个地方三个数：`tools/environments/` 里 6 个，总览图说 7 个，工具页的表里 8 个（含 2 个插件）。以官方为准。

### 1.1 AIAgent 的八项职责

入口不同，`AIAgent` 干的活是同一套，一共八项：

- 经 `prompt_builder.py` 组装生效的系统提示和工具 schema。
- 选对 Provider 和 API 模式，三选一。
- 发起可取消、可中断的模型调用。
- 执行工具调用，串行，或经线程池并发。
- 用 OpenAI 消息格式维护对话历史。
- 处理压缩、重试和回退模型切换。
- 跟踪父代理和子代理各自的迭代预算。
- 在上下文丢失之前把持久记忆刷出去。

最后一条解释了压缩的第一步为什么是刷记忆：上下文一压，旧内容只剩摘要，没落盘的东西等于丢了。

### 1.2 目录速查

上表是主干，其余目录按「干什么」记：

| 目录或文件 | 干什么 |
|---|---|
| `persistence_assembly.py` | `open_persistence()`，打开一个 profile 的存储的唯一入口 |
| `hermes_constants.py` | `HERMES_HOME`，以及按 profile 解析的各项路径 |
| `agent/model_metadata.py`、`agent/models_dev.py` | 模型上下文窗口与 token 估算；接入 models.dev 注册表 |
| `tools/process_registry.py` | 后台进程管理 |
| `tools/credential_files.py`、`tools/env_passthrough.py` | 基于文件的凭据透传；给沙箱透传环境变量 |
| `tools/ansi_strip.py` | 剥掉 ANSI 转义序列 |
| `gateway/delivery.py`、`gateway/pairing.py` | 出站消息投递；私聊配对授权 |
| `gateway/hooks.py`、`gateway/mirror.py`、`gateway/status.py` | 钩子发现与生命周期事件；跨会话消息镜像；token 锁与进程追踪 |
| `gateway/platforms/` | 核心入站适配器：`api_server`、`webhook`、`msgraph_webhook` |
| `plugins/platforms/` | 随包的平台插件，Telegram、Discord、Slack、飞书、钉钉、企业微信、微信等 |
| `hermes_cli/config.py`、`hermes_cli/commands.py` | `DEFAULT_CONFIG`、`OPTIONAL_ENV_VARS`、配置迁移；`COMMAND_REGISTRY`，斜杠命令的集中定义 |
| `hermes_cli/plugins.py`、`hermes_cli/callbacks.py` | 插件管理器：发现、加载、钩子；终端回调：clarify、sudo、审批 |
| `acp_adapter/`、`cron/` | ACP 服务端，对接 VS Code、Zed、JetBrains；调度器 |
| `plugins/memory/`、`plugins/context_engine/` | 记忆 provider 插件；上下文引擎插件 |
| `skills/`、`optional-skills/` | 前者随包始终可用；后者是官方的可选 skill，要显式安装 |

## 2. 一次请求的完整路径

### 2.1 两个入口

```python
# 简单接口：只返回最终回复字符串
response = agent.chat("Fix the bug in main.py")

# 完整接口：返回 dict，含 messages、metadata、usage 统计
result = agent.run_conversation(
    user_message="Fix the bug in main.py",
    system_message=None,           # 省略则自动组装
    conversation_history=None,     # 省略则从会话自动加载
    task_id="task_abc123"
)
```

`chat()` 是 `run_conversation()` 的薄封装，只取结果里的 `final_response`。要自己接管历史或拿统计，用后者。

### 2.2 一轮的九步

1. 没给 `task_id` 就生成一个。
2. 把用户消息追加进对话历史。
3. 组装系统提示，或复用缓存的那份（`prompt_builder.py`）。
4. 预检：对话超过上下文窗口 50% 就先压缩。
5. 由对话历史构造 API 消息，三种 API 模式在这里分叉。
6. 注入临时提示层：预算警告、上下文压力。
7. 走 Anthropic 时打 prompt caching 标记。
8. 发起可中断的 API 调用（`_interruptible_api_call`）。
9. 解析响应。带 `tool_calls` 就执行工具、追加结果、回到第 5 步；是纯文本就落盘、按需刷写记忆、返回。

工具调用完回到的是第 5 步，不是第 3 步：系统提示复用，不重新组装。提示缓存能命中就靠这一点。

### 2.3 三种 API 模式

| API 模式 | 用在哪 | 客户端 | 第 5 步怎么转 |
|---|---|---|---|
| `chat_completions` | OpenAI 兼容端点（OpenRouter、自定义、多数 Provider） | `openai.OpenAI` | OpenAI 格式原样发 |
| `codex_responses` | OpenAI Codex / Responses API | `openai.OpenAI`，Responses 格式 | 转成 Responses API 的 input items |
| `anthropic_messages` | Anthropic 原生 Messages API | `anthropic.Anthropic`，经适配器 | 经 `agent/anthropic_adapter.py` 转换 |

三种模式只管「怎么发、怎么收」。前后都收敛到同一种内部消息格式，换 Provider 不用动对话历史。通用 ReAct 循环的来龙去脉见 [ReAct 循环与工具编排](../agent开发/02-ReAct循环与工具编排.md)，这里只讲 Hermes 的实现。模式决定四件事：消息怎么格式化、工具调用怎么组织、响应怎么解析、缓存和流式怎么工作。

模式按这个顺序判定，命中即停：

1. 构造参数里显式传的 `api_mode`。
2. 按 Provider 判定，如 `anthropic` 对应 `anthropic_messages`。
3. 按 base URL 猜，如 `api.anthropic.com` 对应 `anthropic_messages`。
4. 都没命中，落到 `chat_completions`。

### 2.4 消息格式与交替规则

内部消息统一用 OpenAI 格式的四种角色：`system`、`user`、`assistant`（可带 `tool_calls`）、`tool`（带 `tool_call_id`）。支持扩展思考的模型，推理内容存在 `assistant_msg["reasoning"]`，要展示时经 `reasoning_callback` 送出。

角色交替有四条硬规则：系统消息之后严格 `User → Assistant → User → Assistant`；工具调用期间是 `Assistant (with tool_calls) → Tool → Tool → … → Assistant`；不许连续两条 assistant；不许连续两条 user。只有 `tool` 角色可以连续出现，因为并行工具的结果要挨着放。

Provider 会校验这些序列，格式不对直接拒。所以你自己通过 `conversation_history` 塞历史时，别连着放两条 user 消息，先合并成一条。

### 2.5 可中断的 API 调用

API 请求包在 `_interruptible_api_call()` 里：真正的 HTTP 调用跑在后台线程，主线程同时盯三件事。

```text
主线程                                 API 线程
  等待：响应就绪 / 中断事件 / 超时 ──▶  HTTP POST 到 Provider
```

中断来源有三个：用户发来新消息、`/stop` 命令、信号。中断后的处理是固定的：API 线程被放弃，响应丢弃；Agent 接着处理新输入或干净退出；半截响应不会写进对话历史。

最后一条最重要。中断不会留下残缺的 assistant 消息，也就不会破坏 2.4 节的交替规则。

### 2.6 工具执行

模型一次返回的 `tool_calls` 有几个，决定执行方式：

- 一个：主线程直接执行。
- 多个：丢进 `ThreadPoolExecutor` 并发执行。例外是标了交互式的工具（如 `clarify`），强制串行。
- 不管谁先跑完，结果都按原始 `tool_calls` 的顺序插回历史。

每个工具调用走六步：

```text
1. 在 tools/registry.py 里解析 handler
2. 触发 pre_tool_call 插件钩子
3. tools/approval.py 判断是否危险命令；危险则调 approval_callback，等用户
4. 带 args + task_id 执行 handler
5. 触发 post_tool_call 插件钩子
6. 把 {"role": "tool", "content": result} 追加进历史
```

第 3 步的审批策略见 [安全与权限](./10-安全与权限.md)。

有四个工具到不了第 1 步。它们在 `agent/tool_executor.py` 里就被 Agent 循环截下，因为要动 Agent 级状态，不走注册表，直接返回合成结果：

| 工具 | 为什么被截下 |
|---|---|
| `todo_list` | 读写 Agent 本地的任务状态 |
| `memory` | 带字符上限地写持久记忆文件 |
| `session_search` | 查 Agent 自己的会话库 |
| `delegate_task` | 派生隔离子上下文的子代理 |

它们的 schema 仍然注册在注册表里，模型要看到；handler 只是个桩，真被分发到会返回错误。`memory` 的写法见 [Hermes 记忆系统](./05-记忆系统.md)。

### 2.7 回调面

同一套 `AIAgent` 要服务 CLI、消息网关、ACP 编辑器，靠的是回调。入口不同，接的回调不同。

| 回调 | 何时触发 | 谁在用 |
|---|---|---|
| `tool_progress_callback` | 每个工具执行前后 | CLI 转圈提示、网关进度消息 |
| `thinking_callback` | 模型开始、停止思考 | CLI 的 "thinking..." 指示 |
| `reasoning_callback` | 模型返回推理内容 | CLI 推理展示、网关推理块 |
| `clarify_callback` | `clarify` 工具被调用 | CLI 输入框、网关交互消息 |
| `step_callback` | 每个完整 Agent 轮次之后 | 网关步骤追踪、ACP 进度 |
| `stream_delta_callback` | 每个流式 token，开启时 | CLI 流式显示 |
| `tool_gen_callback` | 从流里解析出工具调用 | CLI 转圈里的工具预览 |
| `status_callback` | 状态变化，如思考中、执行中 | ACP 状态更新 |

用 Python 库嵌 Hermes 时，这八个就是你能拿到的全部进度信号。

### 2.8 迭代预算

迭代数由 `IterationBudget` 跟踪。默认 500 次，用 `agent.max_turns` 改。到 100% 时 Agent 停下，返回一份「做到哪了」的摘要，不是报错。

每个 Agent 各有一份预算。子代理的预算独立，上限是 `delegation.max_iterations`，默认 50。所以父代理加所有子代理的总迭代数可以超过父代理自己的上限。任务被截断时先看是不是撞了这两个数。

### 2.9 跟着一条请求走一遍

拿一句「把 `tests/` 下失败的用例修好」走一遍，方便对号入座。下表是按九步推演的，不是真实日志。

| 步 | 内部发生了什么 | 你在外部看到什么 |
|---|---|---|
| 1–2 | 生成 `task_id`，这句话作为 user 消息进历史 | 无 |
| 3–4 | 复用或组装系统提示；历史很短，不触发预检压缩 | 无 |
| 5–7 | 历史转成当前 API 模式的格式，打上缓存标记 | 无 |
| 8 | 发请求 | `thinking_callback` 触发，界面显示思考中 |
| 9 | 模型返回三个 `tool_calls`：跑测试、读两个文件 | `tool_gen_callback` 触发，转圈里出现工具预览 |
| 执行 | 三个调用并发跑，结果按原顺序插回历史 | 每个工具前后各一次 `tool_progress_callback` |
| 回到 5 | 历史多了三条 tool 消息，再发一次请求 | 又一轮思考中 |
| 若干轮后 | 模型返回纯文本 | `step_callback` 触发，会话落盘 |

一次用户请求在外部看是「思考 → 一串工具 → 再思考 → … → 回答」，在内部是若干遍完整的第 5 到第 9 步。每个「思考」都是一次真实的 API 调用，都要花一次输入 token，而且输入里带着此前所有的工具结果。第 6 节的压缩和第 7 节的两种省上下文手段，解决的都是这件事。

### 2.10 轮次结束之后

每个轮次结束后固定做三件事：消息经 `persistence/` 的存储接口写进会话库，底层是 SQLite；记忆的改动刷进 `MEMORY.md` / `USER.md`；之后可以用 `/resume` 或 `hermes chat --resume` 接着聊。

### 2.11 卡住了先查哪一段

下面是按机制推出来的排查表，「多半」不是绝对：

| 现象 | 多半卡在 | 先看 |
|---|---|---|
| 发出去很久没反应 | 第 8 步，API 调用 | Provider 是否可达，是否在重试 429 或 5xx，是否已经回退 |
| 回答到一半停了，没报错 | 第 8 步被中断 | 是否有新消息、`/stop` 或信号 |
| 工具调了，结果不对 | 工具执行 | 返回里是 `error` 字段还是正常结果 |
| 回答与项目规则相悖 | 第 3 步，系统提示 | 上下文文件是否被扫描拦下，是否被截断 |
| 跑到一半冒出一大段摘要 | 第 4 步，压缩 | 是否过了 50% |
| 干到一半停下，给了一段总结 | 迭代预算 | `agent.max_turns` 或 `delegation.max_iterations` |

### 2.12 clarify：强制串行的那个工具

`clarify` 让 Agent 向用户提问，是并发规则里唯一的例外。它要等真人回答，所以被标成交互式，强制串行。

参数是 `questions` 数组，一次 1 到 5 个问题。每个问题三种模式：单选，最多 4 个选项，第 5 个固定是自定义输入；多选，`multi_select=true`，返回选中的列表；开放题，不给选项。选项按优劣排序，第一个在各端都标成推荐项。这个标签只用于展示，Agent 读到的答案里没有它。

返回是 `{responses, outcome}`。`responses` 与提问同序，每项带 `status`，取值 `answered`、`skipped`、`unanswered`。`outcome` 取值 `submitted`、`cancelled`、`timed_out`、`undelivered`。

后两个值的区分很关键。超时时已经锁定的答案保留，其余标成 `unanswered`，Agent 能分清「用户故意跳过」和「用户不在」。提示根本没送到时是 `undelivered`；消息平台上结果里还带一句 `notice` 说明原因，投递失败不会被误报成用户不响应。

各端的交互方式不同：桌面端把所有问题放在一张卡上，一次确认提交；TUI 和 CLI 只展开当前问题，Enter 锁定并跳到下一题，Tab 在问题间切换，空提交跳过，Esc 取消整批；消息平台一次只问一道，回复 `skip` 跳过。

## 3. Provider 运行时解析

Provider 解析只有一份实现，五处共用：CLI、网关、cron 任务、ACP、辅助模型调用。改一次，五处同时生效。关键文件是 `hermes_cli/runtime_provider.py`（凭据与自定义端点）、`hermes_cli/auth.py`（`resolve_provider()`）、`agent/auxiliary_client.py`（辅助模型路由）。

### 3.1 判定优先级

1. 命令行或运行时的显式请求。
2. `config.yaml` 里的模型与 Provider 配置。
3. 环境变量。
4. Provider 自己的默认值或自动判定。

第 2 条排在环境变量之前是刻意的。Hermes 把你保存的模型选择当事实来源，shell 里一个过期的 `export` 不会悄悄盖掉你上次在 `hermes model` 里选的端点。

解析结果是 `provider`、`api_mode`、`base_url`、`api_key`、`source`，外加过期、刷新之类的元数据。

Provider 家族覆盖面很广：OpenRouter、Nous Portal、OpenAI Codex、Anthropic、Gemini、DashScope、DeepSeek、Z.AI、Kimi、MiniMax、Bedrock、Azure Foundry、NVIDIA NIM、xAI、Ollama Cloud、LM Studio 等，完整清单在 `plugins/model-providers/`。任意 OpenAI 兼容端点用 `provider: custom`；`providers:` 字典可以定义具名自定义 provider，旧的 `custom_providers` 列表仍被读取。接新 Provider 不用改编译器：在 `plugins/model-providers/<name>/`（或 `$HERMES_HOME/plugins/model-providers/<name>/`）下调 `register_provider()` 声明 `api_mode`、`base_url`、`env_vars`、`fallback_models`，解析器首次访问时自动拾取。用户目录下的同名插件覆盖内置的。

### 3.2 key 不串门

同时配了多个 key 时，Hermes 把每个 key 绑在它自己的域名上：

| 环境变量 | 只发给 |
|---|---|
| `OPENROUTER_API_KEY` | `openrouter.ai` |
| `AI_GATEWAY_API_KEY` | `ai-gateway.vercel.sh` |
| `OPENAI_API_KEY` | `*.openai.com`、`*.openai.azure.com`，或与它配对的那个 `OPENAI_BASE_URL` |

它还区分「你选定的自定义端点」和「没配自定义端点时的 OpenRouter 回退」。本地模型服务、保存在配置里的自定义端点，靠这个区分才不会被发错 key。

### 3.3 两条原生路径

Anthropic 不再只经 OpenRouter。选 `anthropic` 即 `api_mode = anthropic_messages`，由 `agent/anthropic_adapter.py` 转格式。凭据上，可刷新的 Claude Code 凭据优先于手抄的 env token；`ANTHROPIC_TOKEN`、`CLAUDE_CODE_OAUTH_TOKEN` 仍可作显式覆盖。调用前预检刷新，401 时重建客户端后再重试一次。

Codex 走 `api_mode = codex_responses`。恢复的会话里残留的 reasoning item（`encrypted_content`）被拒，报 400 `invalid_encrypted_content` 或 401 `token_expired` 时，先剥掉缓存项重放一次，然后才轮到刷新凭据。同一会话第二次被拒才关掉重放。

### 3.4 辅助模型与回退

视觉、压缩摘要、MCP 辅助操作、记忆刷写可以各自指定模型，不必跟主对话模型走；配成 `main` 就走上面那条共享路径。

主模型失败时按回退链切换，链是一组 `(provider, model)`，顺序尝试。三类情况触发：无效响应重试到上限（choices 为空或缺 content）、不可重试的客户端错误（401、403、404）、瞬时错误重试到上限（429、500、502、503）。401、403 先尝试刷新凭据再切。激活时原地换掉 `model`、`provider`、`base_url`、`api_mode`、`client`，重新评估提示缓存，重置重试计数，然后置 `_fallback_activated = True`。

这个标志意味着回退只触发一次。链上第一个成功的 Provider 用到底，它再挂也不会继续往后切。

Codex Responses 另有一类回退：连续三次续写只有 reasoning、没有可见文本或工具调用，以 `incomplete_response` 为由切下一个；这次卡顿若已耗尽迭代预算，回退只拿到一次有界调用。

视觉、压缩、标题生成各有独立回退链，配在 `auxiliary.*` 下。主链的配置键，循环页写作 `fallback_providers`，Provider 页说旧的单对 `fallback_model` dict 仍被接受并在首次写入时迁移。确切写法以官方配置页为准。

### 3.5 回退激活时具体做了什么

`_try_activate_fallback()` 从轮次的三个阶段被调用，文件是 `agent/turn_api_error.py`、`agent/turn_response_check.py`、`agent/turn_recovery.py`。它自己的流程固定：

1. 已经激活过或没配回退，直接返回 `False`。
2. 调 `resolve_provider_client()`，在 `auxiliary_client.py`，用正确的凭据建新客户端。
3. 定 `api_mode`：`openai-codex` 用 `codex_responses`，`anthropic` 用 `anthropic_messages`，其余 `chat_completions`。
4. 原地换掉六个字段：`model`、`provider`、`base_url`、`api_mode`、`client`、`_client_kwargs`。回退到 Anthropic 时建的是原生客户端。
5. 重新评估提示缓存，OpenRouter 上的 Claude 模型会启用。
6. 置 `_fallback_activated = True`，重试计数归零，循环继续。

配这条链时，每一项的 `provider` 和 `model` 都必须非空，否则回退被当作没配。CLI 经 `hermes_cli/fallback_config.get_fallback_chain()` 读链，网关经 `gateway/run_config_loaders.py` 里的 `_load_fallback_model()` 读 `config.yaml`。

### 3.6 中转站返回的 reasoning 长什么样

OpenAI 兼容的中转站，`reasoning` 或 `reasoning_content` 字段可能是字符串、文本片段字典、文本片段和字符串碎片的列表。Hermes 在主流、Relay 记录、同步和异步辅助流、完整响应的推理提取这些地方，都先把它们拍平再做字符串操作。碎片保留自己显式的空白，拍平不额外加分隔符；完整推理标题之间的段落换行保留。推理始终和可见回答分开。

`delta.reasoning_details` 是一组不透明的 Provider 记录。主流和 Relay 记录按到达顺序原样追加，不拍平、不合并、不改写。Provider 可以在最后一个 delta 一次性给全，也可以分散在多个 delta 里，没有新记录的块省略这个字段。收集到的记录经响应归一化和 assistant 消息存储进入会话回放，包括嵌套的签名载荷。

### 3.7 接一个新 Provider 的两条路

| 路线 | 怎么做 | 适合 |
|---|---|---|
| 自定义端点 | `provider: custom`，或在 `providers:` 里起个名字，指向任意 OpenAI 兼容端点 | 自己只是要用一个端点 |
| Provider 插件 | 在 `plugins/model-providers/<name>/` 下调 `register_provider()`，声明 `api_mode`、`base_url`、`env_vars`、`fallback_models` | 要让别人也能用，或需要 `chat_completions` 之外的模式 |

`env_vars` 在这里是凭据的优先级列表。`get_provider_profile()` 按 provider id 返回一个 `ProviderProfile`，里面是规范的 `base_url`、`env_vars`、`api_mode`、`fallback_models`，解析器不必在多个文件里重复这些数据。相关的抽象基类和注册入口 `ProviderProfile`、`register_provider`、`get_provider_profile`、`list_providers` 都在 `providers/` 目录下。

AI Gateway 单独说一句：把 `AI_GATEWAY_API_KEY` 写进 `~/.hermes/.env`，运行时加 `--provider ai-gateway`。Hermes 从网关的 `/models` 端点拉模型列表，只留支持工具调用的语言模型。

### 3.8 排查顺序

| 症状 | 先查 |
|---|---|
| 401、403 | 当前 profile 的 `.env` 里有没有对应的 key；key 是否发给了错误的域名，见 3.2 |
| 404 | `base_url` 对不对；自定义端点是否被当成了 OpenRouter 回退 |
| 明明选了 A，请求却打到 B | 环境变量里有没有过期的导出，保存的模型选择优先 |
| 恢复的 Codex 会话报 400 或 401 | 第一次会自愈，看第二次是否还被拒 |
| 回退之后模型变了 | 回退只触发一次，确认链上第一个是谁 |

## 4. 工具注册、toolset 分组与终端环境

### 4.1 注册

`tools/` 下每个工具文件在模块顶层调一次 `registry.register()`：

```python
registry.register(
    name="terminal",               # 唯一工具名，进 API schema
    toolset="terminal",            # 所属 toolset
    schema={...},                  # 给模型看的 schema
    handler=handle_terminal,       # 真正执行的函数
    check_fn=check_terminal,       # 可选：返回 True/False 表示可用
    requires_env=["SOME_VAR"],     # 可选：需要的环境变量，供界面显示
    is_async=False,                # handler 是否为协程
    description="Run commands",    # 可选：只填注册表元数据
    emoji="💻",                    # 进度显示用
)
```

| 参数 | 类型 | 默认值 | 取值 | 何时用 |
|---|---|---|---|---|
| `name` | string | 必填 | 全局唯一 | API schema 里的工具名 |
| `toolset` | string | 必填 | 已有或新的 toolset 名 | 决定工具进哪个分组 |
| `schema` | dict | 必填 | OpenAI function schema 格式 | 描述和参数都写在这里 |
| `handler` | callable | 必填 | 同步函数或协程 | 真正干活的地方 |
| `check_fn` | callable | 无 | 返回真值或假值的函数 | 工具依赖 key、服务或依赖时 |
| `requires_env` | list | 无 | 环境变量名 | 只为界面显示，不参与检查 |
| `is_async` | bool | `False` | `True`、`False` | handler 是协程时设 `True` |
| `description` | string | 无 | 任意文本 | 注册表的使用方需要不同的元数据时 |
| `emoji` | string | 无 | 一个 emoji | 进度显示 |

`description=` 这一项最容易漏。`get_definitions()` 用 `entry.schema` 构造模型看到的定义，不会把 `entry.description` 拷进去；省略 `description=` 时注册表元数据回退到 schema 的描述。所以只写 `description=` 不写 `schema["description"]`，模型看到的是一个没有描述的工具。描述写一处，写在 schema 里。

重名：不同 toolset 的工具想盖掉已有的同名工具，会被拒绝并记错误日志，除非传 `override=True`。插件要盖内置工具，还得在 `config.yaml` 里显式开 `plugins.entries.<plugin_id>.allow_tool_override: true`。

### 4.2 发现与可用性

`model_tools.py` 被导入时调 `discover_builtin_tools()`，用 AST 扫 `tools/*.py`，只认模块顶层的 `registry.register()`，命中才导入。函数内部的注册不算，辅助模块不会被误加载。可选工具缺依赖（如图像生成缺 `fal_client`）只记日志，不影响其它工具。之后依次发现 MCP 工具和插件工具。

`check_fn` 是可用性开关，常见三种检查：key 在不在（如 `SERP_API_KEY`）、服务配没配、依赖装没装。构造 schema 列表时逐个跑，返回假的工具整个跳过；抛异常按不可用处理；多个工具共用同一个 `check_fn` 时每次构造只跑一次。

```python
# registry.get_definitions() 里的逻辑，官方简化版
if entry.check_fn:
    try:
        available = bool(entry.check_fn())
    except Exception:
        available = False   # 抛异常等于不可用
    if not available:
        continue            # 整个工具跳过
```

### 4.3 toolset 分组

每个工具只属于一个 toolset。toolset 分三种：核心包是单一逻辑组，如 `file` 装着 `read_file`、`write_file`、`patch`、`search_files`；复合包组合多个核心包，如 `debugging` 等于 `file` + `terminal` + `web`，`coding` 由 13 个包组成；平台包是一整套部署配置，如 `hermes-cli`、`hermes-telegram`。

| 想怎么控 | 怎么写 |
|---|---|
| 单次会话 | `hermes chat --toolsets "web,terminal"`、`--toolsets debugging`、`--toolsets all` |
| 按平台 | `config.yaml` 里 `toolsets:` 列表 |
| 交互式 | `hermes tools`，或会话内 `/tools list`、`/tools disable browser` |
| 全局禁用 | `agent.disabled_toolsets: [catalog]` |

`get_tool_definitions()` 的过滤逻辑：给了启用列表就只留这些，名称经 `resolve_toolset()` 展开成具体工具；给了禁用列表就从全集里减；都不给就是全集；最后过一遍 `check_fn`。过滤完还会动态改写 `execute_code`、`browser_cdp`、`delegate_task` 的 schema，只引用真正可用的工具，防模型幻觉出不存在的能力。带 `_tools` 后缀的旧名（如 `web_tools`）由 `_LEGACY_TOOLSET_MAP` 映射到新名。

四个特例：`catalog` 只在桌面会话出现，`all` 不含它；`kanban` 要显式启用，`all` 和 `*` 通配都不带；`web_search` 故意不放进 `browser`，禁用 `browser` 不会连搜索一起禁掉；`browser_exec` 只在同时有 `terminal` 的会话里提供。

常用 toolset 一览：

| toolset | 工具 | 用途 |
|---|---|---|
| `web` | `web_search`、`web_extract` | 搜索，抓正文 |
| `search` | `web_search` | 只搜索 |
| `terminal` | `terminal`、`process_manage` | 执行命令，管理后台进程 |
| `file` | `patch`、`read_file`、`search_files`、`write_file` | 读写、搜索、改文件 |
| `browser` | `browser_exec`、`browser_cdp`、`browser_dialog`、`browser_vault` | 浏览器自动化 |
| `delegation` | `delegate_task` | 派子代理 |
| `code_execution` | `execute_code` | 脚本里调工具 |
| `memory` | `memory` | 持久记忆 |
| `session_search` | `session_search` | 搜历史会话 |
| `todo` | `todo_list` | 会话内任务清单 |
| `skills` | `skill_manage`、`skill_view`、`skills_list` | skill 的增删改查 |
| `clarify` | `clarify` | 向用户提问 |
| `vision`、`image_gen`、`tts` | `vision_analyze`、`image_generate`、`text_to_speech` | 看图、生图、语音合成 |
| `cronjob` | `cronjob_manage` | 定时任务 |
| `safe` | `image_generate`、`vision_analyze`、`web_extract`、`web_search` | 只读调研加媒体生成：不写文件、无终端、无代码执行 |
| `video` | `video_analyze` | 默认工具集里没有，要用 `--toolsets` 显式加 |
| `x_search` | `x_search` | 默认关，用 `hermes tools` 开；配了 xAI 凭据才注册 schema |

四个工具集只在特定条件下出现，到处找不到时先看这里：

- `desktop_ui`、`project`、`catalog`：只在来源是桌面应用的会话里出现，不管它连的是本地、SSH、URL 还是 Hermes Cloud。CLI、TUI、消息平台、cron 会话里永远没有。
- `connections`：`manage_connections`，把用户接到外部应用，只在 Nous Portal 给当前账号开了连接器时出现。
- `kanban`：14 个 `kanban_*` 工具，看板调度器派生的 worker 才有。`delegate_task` 的子代理不是看板任务的主人，schema 里这个工具集被剥掉，直接改看板会被运行时守卫拒绝。
- `context_engine`：当前上下文引擎插件暴露的运行时工具，没装插件就是空的。

MCP 工具带前缀进来，形如 `mcp__<server>__`，比如 `mcp__github__create_issue`；对应的动态 toolset 叫 `mcp-<server>`。

加一个自己的工具，三步：

1. 在 `tools/` 下新建文件，模块顶层调 `registry.register()`，描述写进 `schema`。
2. 依赖外部条件就配 `check_fn`，条件不满足时工具自动消失，而不是调用后才报错。
3. 重启 Hermes。发现靠导入时的 AST 扫描，不用登记到任何清单，正在跑的进程也不会自动重新导入。

### 4.4 分发与错误包装

```text
模型返回 tool_call
  → Agent 循环（agent/conversation_loop.py）
  → model_tools.handle_function_call(name, args, task_id, user_task)
  → 是 Agent 级工具？直接处理（todo_list、memory、session_search、delegate_task）
  → 插件钩子 pre_tool_call
  → registry.dispatch(name, args, **kwargs)
  → 按名查 ToolEntry → 异步走 _run_async()，同步直接调
  → 返回结果字符串或 JSON 错误
  → 插件钩子 post_tool_call
```

错误包两层。`registry.dispatch()` 兜住 handler 的任何异常，返回 `{"error": "Tool execution failed: …"}`；`handle_function_call()` 再兜一层，返回 `{"error": "Error executing tool_name: message"}`。模型永远拿到格式正确的 JSON 字符串，不会收到未捕获的堆栈。

异步 handler 由 `_run_async()` 桥接到同步分发路径，三种环境三套做法：CLI 没有运行中的事件循环，用一个常驻循环保住缓存的异步客户端；网关有运行中的循环，开一次性线程跑 `asyncio.run()`；并行工具在工作线程里，用线程局部存储里的常驻循环。

三类工具在这条链上的走法不同：

| 情形 | 走到哪一步 |
|---|---|
| 普通内置工具 | 六步全走，`registry.dispatch()` 查到 `ToolEntry` 后调 handler |
| Agent 级工具，如 `memory` | 进 `registry.dispatch()` 之前就被循环截下，直接读写 Agent 状态，返回合成结果 |
| 插件盖掉的内置工具 | 前提是 `override=True` 加 `allow_tool_override: true`，之后走法同内置工具 |

handler 抛异常时，你在外部看到的是工具结果里一个 `error` 字段，不是堆栈。模型看到错误后要靠这段文字决定重试还是换路，所以自己写工具时，错误信息写得具体一点。

### 4.5 终端环境

| 后端 | 类型 | 适用 |
|---|---|---|
| `local` | 内置，默认 | 开发、可信任务 |
| `docker` | 内置 | 隔离、可复现 |
| `ssh` | 内置 | 安全要求高，Agent 碰不到自己的代码 |
| `modal` | 内置 | 无服务器、弹性 |
| `daytona` | 内置 | 持久远程开发环境 |
| `vercel_sandbox` | 内置 | 带快照持久化的云 microVM |
| `singularity` | 插件 | HPC 容器 |
| `sprites` | 插件 | Fly.io 有状态云沙箱 |

```yaml
# ~/.hermes/config.yaml
terminal:
  backend: local    # 或 docker、ssh、modal、daytona、vercel_sandbox，或插件后端
  cwd: "."          # 工作目录
  timeout: 180      # 单条命令超时，秒
```

Docker 后端要单独说。它在首次使用时起一个常驻容器（`docker run -d … sleep infinity`），之后所有终端、文件、`execute_code` 调用都经 `docker exec` 进同一个容器。工作目录切换、装的包、写到 `/workspace` 的文件，在整个 Hermes 进程生命周期内都保留，跨 `/new`、`/reset` 和 `delegate_task` 子代理也保留，退出时才停止并删除。`/workspace` 与 `/root` 能否跨 Hermes 重启保留，由 `container_persistent` 开关控制。它是一台持久沙箱机，不是每条命令一个新容器。

```yaml
terminal:
  backend: docker
  docker_image: python:3.11-slim
```

SSH 后端的凭据放 `~/.hermes/.env`：`TERMINAL_SSH_HOST`、`TERMINAL_SSH_USER`、`TERMINAL_SSH_KEY`。各后端的细节见 [执行后端](./08-执行后端.md)。

插件和云后端的开通方式：

```bash
# Singularity，HPC 容器
hermes plugins install singularity
apptainer build ~/python.sif docker://python:3.11-slim   # 预构建 SIF，给并行 worker 用
hermes config set terminal.backend singularity
hermes config set terminal.singularity_image ~/python.sif

# Sprites，Fly.io 上的有状态沙箱
hermes plugins install NousResearch/hermes-plugin-sprites --enable
hermes config set terminal.backend sprites
# 再把 SPRITES_TOKEN 写进 ~/.hermes/.env

# Modal，无服务器
python -c "import pm; pm.sync_venv(['modal'], explicit=True)"
modal setup
hermes config set terminal.backend modal
```

Singularity 以前是内置的，现在是官方插件。已经在用的 profile，跑 `hermes update` 时会自动装上。

怎么选：

| 后端 | 何时用 | 何时别用 |
|---|---|---|
| `local` | 日常开发，任务可信 | 要跑不可信的代码 |
| `docker` | 要隔离又要可复现，希望整个进程共用一个持久环境 | 宿主机没有 Docker |
| `ssh` | 不想让 Agent 改到自己的代码 | 没有可用的远程机 |
| `modal`、`daytona`、`vercel_sandbox` | 云上执行，要弹性或持久 | 网络不稳，数据不能出本地 |
| `singularity`、`sprites` | HPC 集群；需要带检查点恢复的持久云环境 | 没有对应平台 |

读工具结果时留意两个标注。命令被信号杀死时，结果里有人话解释，退出码 `-9` / `137` 会标成 "terminated by signal 9: SIGKILL" 并提示常见原因是内核 OOM。UTF-16 文件会被转成 UTF-8 而不是当二进制拒掉，结果里带一句转换提示。

## 5. 系统提示的组装与缓存稳定性

Hermes 把提示切成两半，这是全项目最重要的设计之一：一半是**缓存的系统提示**，一轮轮复用；另一半是**发请求时临时加的东西**。切得好不好，直接决定 token 花多少、提示缓存能不能命中、会话能不能续上、记忆准不准。

### 5.1 常驻层：三个 tier

缓存的系统提示按固定顺序拼成三层，实现在 `agent/system_prompt.py`：

| tier | 装什么 | 什么时候变 |
|---|---|---|
| stable | 身份（`SOUL.md` 或内置回退）、工具与模型行为指引、编码操作简报 | 改 `SOUL.md`、压缩重建提示时 |
| context | 调用方传入的 `system_message`、项目上下文文件（`.hermes.md` / `AGENTS.md` / `CLAUDE.md` / `.cursorrules`）、依赖 worktree 的 git 工作区快照、操作者指令、平台提示 | 换项目、换 worktree |
| volatile | skills 索引、`MEMORY.md` 快照、`USER.md` 快照、外部记忆 provider 的块、时间戳与会话、模型、Provider 行、运行环境提示（host、home、当前目录） | 每次新会话 |

最终顺序是 stable → context → volatile。记忆快照和外部 provider 的块都在缓存的系统提示里，不是会话中途临时叠上去的覆盖层。

把易变的东西全压到最后，是为了让前缀尽可能长。同一项目的多个会话跑在不同 git worktree 里时，context 层里共享的项目文件排在所有提到当前 worktree 的内容之前，于是它们共享整个 context 块的前缀，缓存按最长前缀复用。运行环境块永远收在 volatile 的末尾，边界是渲染出来的 `# Hermes runtime environment` 标题；`_stored_prompt_matches_runtime()` 只读这个边界之后的第一段主机信息，判断存下来的提示和当前运行时是否一致。

### 5.2 临时层：走单次通知通道

有些信息每轮都可能不同，又不能动缓存前缀。Hermes 不把它写进系统提示，而是走每轮用户消息上的单次通知：

- **平台提示**。`Platform:` 被刻意排除在身份字段之外。桌面和 TUI 之间切换时，存下来的提示字节不变，当前平台的指引作为一条单次通知下发，实现在 `agent/surface_switch.py`，缓存前缀得以保留。
- **skills 索引**。每轮把会话存下的 `<available_skills>` 和现在会生成的索引比一次，实现在 `agent/skills_index_delta.py`，有增有减才发通知。索引缓存按 skill 文件的签名做键，别的进程改了也能看到。索引本体在下一个重建边界，也就是压缩时才收敛。

发请求前还会注入预算警告和上下文压力提示，也属于临时层。

为什么不直接改系统提示？改一个字节，从那一位起的后缀就全变了，Provider 的前缀缓存从那里开始失效。走单次通知，通知挂在当轮的用户消息上，系统提示一个字节不动。代价是这条指引只活一轮，所以它只适合「本轮的展示环境是什么」这类信息，不适合长期规则。

### 5.3 平台提示可以改

内置平台提示在 `PLATFORM_HINTS`（`agent/system_prompt.py`）。管理员可以在 `config.yaml` 顶层按平台追加或替换：

```yaml
platform_hints:
  whatsapp:
    append: >
      When tabular output would be useful, invoke the table_formatting
      skill instead of emitting a Markdown table.
  slack:
    replace: "You are on Slack. Keep responses tight and avoid wide tables."
  telegram: "Prefer short messages; split long answers."   # 裸字符串等于 append
```

| 写法 | 效果 |
|---|---|
| `append` | 保留内置提示，在其后追加 |
| `replace` | 整体替换内置提示 |
| 裸字符串 | `append` 的简写 |
| 两者同时写 | `replace` 赢 |
| 写坏了 | 这一条被忽略，退回默认，不影响提示组装 |

cron 任务以 `cron` 平台身份运行，结果却投递到任务 `deliver` 指定的渠道，所以它的提示里还带投递渠道的提示，放在 `Delivery destination (<channel>):` 之后。`platform_hints.slack.append` 因此对投递到 Slack 的定时任务同样生效。覆盖在提示构建时解析，即会话启动和压缩重建两处；固定配置下字节稳定，不破坏缓存。

### 5.4 SOUL.md 只出现一次

```python
# 摘自 agent/prompt_builder.py，官方简化版
def load_soul_md() -> Optional[str]:
    soul_path = get_hermes_home() / "SOUL.md"
    if not soul_path.exists():
        return None
    content = soul_path.read_text(encoding="utf-8").strip()
    content = _scan_context_content(content, "SOUL.md", user_authored=True)  # 安全扫描：只警告，不拦截
    content = _truncate_content(content, "SOUL.md")  # 上限随模型窗口缩放，下限 20k 字符；配置可覆盖
    return content
```

有内容就替换硬编码的 `DEFAULT_AGENT_IDENTITY`，同时给 `build_context_files_prompt()` 传 `skip_soul=True`，防止它作为上下文文件再出现一次。文件不存在、为空或读不出来，回退到内置身份。设了 `skip_context_files`，比如子代理委派时，不加载 `SOUL.md`，直接用内置身份。

### 5.5 组装出来的样子

官方给过一个简化视图，所有层都摆上时大致如下。中文部分是意译，省略号代表略去的内容，注释标了每段的来源：

```text
# 第 1 层：身份，来自 ~/.hermes/SOUL.md
You are Hermes, an AI assistant created by Nous Research.
...

# 第 2 层：懂工具的行为指引
任务里学到的流程、坑和偏好放 skills。记忆是窄例外，只放每个会话都用得上的事实。
用户提到过去的对话时，先用 session_search 找回来，别让它重讲一遍。
（仅 GPT / Codex 模型）必须用工具去行动，不要只描述打算做什么。
...

# 第 3 层：Honcho 静态块，启用时才有

# 第 4 层：可选的系统消息，来自配置或 API

# 第 5 层：冻结的 MEMORY 快照
## Persistent Memory
- User prefers Python 3.12, uses pyproject.toml
...

# 第 6 层：冻结的 USER 画像快照
## User Profile
- Name: Alice
...

# 第 7 层：skills 索引
## Skills (mandatory)
回复前先扫一遍下面的 skills，对上就用 skill_view(name) 加载并照做。
<available_skills>
  software-development:
    - code-review: Structured code review workflow
    - test-driven-development: TDD methodology
  research:
    - arxiv: Search and summarize arXiv papers
</available_skills>

# 第 8 层：项目上下文文件
# Project Context
## AGENTS.md
This is the atlas project. Use pytest for testing. ...

# 第 9 层：时间戳与会话
Current time: 2026-03-30T14:30:00-07:00
Session: abc123

# 第 10 层：平台提示
You are a CLI AI Agent. Try not to use markdown but simple text renderable inside a terminal.
```

两点值得注意。第 2 层把分工写得很直白：流程、坑、任务偏好属于 skills，记忆是窄例外，skill 管理指令只在 `skill_manage` 可用时才出现，它不在也不会放宽记忆的范围。第 8 层把项目文件包在 `# Project Context` 标题下，每份文件再带自己的来源标题。这个视图的层序和三层模型不完全一致，见 5.7。

### 5.6 改了东西之后，缓存还在不在

| 你改了什么 | 当前会话 | 下一个会话 | 为什么 |
|---|---|---|---|
| `MEMORY.md` 或 `USER.md` | 系统提示不变，工具返回里能看到新内容 | 新快照进提示 | 快照在会话启动时冻结 |
| `SOUL.md` | 不变 | 新身份进 stable 层 | 提示不中途重建 |
| `AGENTS.md` | 不变 | 重新加载 | 同上；不想重置的长网关会话用 `hermes sessions refresh-prompts` |
| skill 文件 | 索引差异走单次通知 | 重建索引 | 保住缓存前缀 |
| 桌面与 TUI 之间切换 | 提示字节不变，平台指引走单次通知 | 同左 | `Platform:` 不是身份字段 |
| `platform_hints` 配置 | 不变 | 会话启动或压缩重建时解析 | 固定配置下字节稳定 |

一句话：常驻层主要在两个时刻重建，会话启动和压缩。其它时间它尽量不动，变化从临时层和单次通知走。

### 5.7 三处存疑

官方这一页自身有三处对不上，以官方为准：

- skills 索引归哪一层：tier 清单里写在 volatile，紧接着的说明又写它是 stable 的一部分。
- 平台提示归哪一层：tier 清单写在 context，平台提示一节说内置提示和覆盖都算 stable。
- 「十层示例」的顺序：示例里上下文文件排在记忆快照和 skills 索引之后，与三层模型的 context 先于 volatile 不一致。示例标注为简化视图，判断优先级时按三层模型走。

## 6. 上下文压缩与缓存

### 6.1 两层压缩

Hermes 有两套互不相同的压缩，一前一后：

```text
消息进来 → [Gateway 会话清理]  85%，粗估，安全网
              ↓
           [Agent 压缩器]     50%，真实 token，主力
```

| 维度 | Gateway 会话清理 | Agent 压缩器 |
|---|---|---|
| 位置 | `gateway/run_turn_hygiene.py` | `agent/context_compressor.py` |
| 时机 | 消息进 Agent 之前，轮与轮之间 | Agent 工具循环内部 |
| 阈值 | 固定 85% | 50%，默认，可配置 |
| token 来源 | 上一轮 API 实际用量 → 会话行上的 usage anchor → 字符粗估 | API 回报的真实 token |
| 附加条件 | `len(history) >= 4` 且压缩已启用 | 无 |
| 定位 | 兜住逃过 Agent 压缩器的会话 | 正常的上下文管理 |

网关这一层设在 85% 而不是 50%，是踩过坑的。设成和 Agent 一样的 50%，会让长网关会话每轮都过早压缩。它防的是 Telegram、Discord 里攒了一夜的会话涨到 API 直接拒。网关一侧的全貌见 [Cron 与消息网关](./07-Cron与消息网关.md)。

压缩时做五件事，顺序固定：先把记忆刷盘防丢；把中段的对话轮总结成一段紧凑摘要；末尾 N 条原样保留，`compression.protect_last_n` 默认 20；工具调用与结果成对保留，不拆开；生成新的会话血脉 ID，压缩会产生一个「子会话」。

算例，示意：一段 40 条消息的对话，中间夹着 6 组工具调用与结果。压缩后剩三部分：一段覆盖前 20 条的摘要；最后 20 条原文，条数由 `protect_last_n` 决定；分界线如果切在一组工具调用与结果中间，这一组不会被拆开。子会话通过 `parent_session_id` 指向压缩前的那个，血统不断。

### 6.2 token 怎么数

每个压缩闸口，即轮首预检、空闲、API 前压力、工具调用后，都先问 usage anchor，实现在 `agent/usage_anchor.py`：Provider 上次报的 prompt 与 completion token 数，加上此后新追加消息的粗估。anchor 用内容指纹认出被计过费的那段记录，所以网关每轮从库里重读历史也不会丢；它存在会话行上，`--resume` 或桌面端逐轮 `serve` 起的新进程也能恢复。压缩、会话重置、Codex 原生压缩会清掉它。

没有 anchor 时，比如首次请求、rewind 或改写重发，内置引擎的轮首与 API 前阈值闸口不会凭粗估就压缩，而是等一个请求拿到真实用量。代价说清楚：确实超大的请求可能先被拒一次，再走反应式恢复。切换模型后旧用量被清空，同样由新 Provider 裁决第一个请求。

三个容易算错的地方：

- 不透明的大块从不按字节计价，一个原生压缩检查点就能有 500 万字符。
- 回放的 reasoning 按 Provider 当初报的 reasoning token 数计，存在每条 assistant 行的 `display_metadata.reasoning_tokens`。官方给过一组 A/B：同一请求带与不带 reasoning，gpt-5.6-sol 报 2,765、实际多计 2,767，grok-4.7 报 73、多计 76，claude-opus-5.5 报 3,959、多计 3,959，而它可读的摘要只有约 1,016。
- 图片按从 Provider 用量里学到的单图成本计，实现在 `agent/image_token_cost.py`，不用厂商公式。

还有几处仍然靠本地估算，报的数不精确是有意为之：

- anchor 只含 Provider 的 prompt 与 completion token，加一段新追加消息的粗估。第一条追加的 assistant 已被 completion 用量覆盖。一个很大的新工具结果仍然可能靠估算的增量越过阈值。边界指纹不覆盖整个前缀、模型、工具和系统提示。
- 可选的空闲压缩有自己的下限和冷却，能凭没有 anchor 的压力触发，不遵守阈值闸口的「等一个请求」。
- 工具调用后的无用量回退、micro-compaction、摘要与尾部的尺寸计算、剪枝、溢出恢复的进度检查，都用本地估算。原生压缩仍由各自的 Provider 负责，并带检查点闩锁。

所以这不是「只认精确计数」的策略。Hermes 保留了这些保活用的回退，代价是边界附近的数字不精确。

算例：模型窗口 200,000 tokens，Agent 压缩器大约在 100,000 触发，网关清理要到 170,000 才兜底。两个阈值之间 70,000 tokens 的缓冲带，就是安全网不抢主力的原因。

### 6.3 引擎可插拔

压缩建在 `ContextEngine` 抽象基类上，文件是 `agent/context_engine.py`，内置实现是 `ContextCompressor`，做有损摘要。引擎负责四件事：判断该不该压，`should_compress()`；执行压缩，`compress()`；可选地暴露工具给模型，如 `lcm_grep`；跟踪 API 回报的 token。

```yaml
context:
  engine: "compressor"   # 默认：内置有损摘要
  # engine: "lcm"        # 例：提供无损上下文的插件
```

解析顺序：先查 `plugins/context_engine/<name>/` 目录，再查通用插件系统的 `register_context_engine()`，都没有就回退内置。插件引擎从不自动启用，必须显式写 `context.engine`。也可以走 `hermes plugins` → Provider Plugins → Context Engine 配置。

### 6.4 micro-compaction：把压缩的账分期付

批量压缩是一次性结账：过线、停下、一大段中段一次总结完，一次可见的停顿。micro-compaction 把同一笔账分期：每个正常结束的轮次之后，把最老的一个还没吸收的 exchange 并进滚动摘要。

默认关闭，`compression.micro_compact: true` 打开。

```yaml
compression:
  micro_compact: true
  protect_last_n: 20
```

一个 **exchange** 指一个完整的 Agent 轮次：一条 assistant 消息、它的工具结果、直到下一条用户消息之前的后续 assistant 迭代。工具密集的任务里大头都在这。摘要标记是 assistant 角色，整轮两侧都是用户消息，所以交替规则仍然成立。

| 得到 | 付出 |
|---|---|
| 不再有一次性长停顿 | 每轮结束多一次真实的压缩模型调用，轮次要等它结束才关闭 |
| 上下文窗口稳定偏小，不再锯齿式涨落 | 每轮都改写已发送的历史，破坏 Provider 的提示缓存前缀 |
| 更少撞上批量压缩 | 旧内容更早变成摘要，细节更早变成「二手」 |

对某些配置，缓存那一项的代价会超过收益。官方在同一页专门有一节讲怎么选压缩模型，那个选择比这里任何开关都重要。

三条保护规则：你输入的消息永远不会被总结，exchange 从 assistant 消息才开始；头部，即系统提示和开头的消息，不动；尾部，即按 token 预算的最近消息窗口，不动。它只动中间。代价是中间有一个下限，用户消息会累积。习惯性贴 10–20K token 提示的话，这部分按设计会一直留在上下文里。

内部机制四点：

- **游标**。压缩器记着第一个未吸收消息的下标。进程重启或恢复会话后游标丢失，靠扫描记录里最后一个摘要标记恢复，不会重复总结。
- **滚动摘要**。始终只有一份，每次把新 exchange 的决定、要求、文件路径、未决问题并进去，并被告知把凭据替换成 `[REDACTED]`。旧标记被新标记取代后删除。删标记会让两侧的用户消息相邻，它们被合并成一条只给模型看的消息，标记为 `display_metadata.model_only`，显示时各显示各的。
- **Defrag**。滚动摘要超过阈值，默认 2000 tokens 时，下一轮多一次辅助调用，把摘要自身重新总结一遍。它不碰记录结构。
- **落库**。每轮调 `archive_and_compact`，原子地把旧行软归档并插入压缩后的集合。这一步失败只记日志，恢复会话会重复加载，直到下一次批量压缩清掉。

摘要模型失败时记录不动，只计失败次数。同一个 exchange 连续失败三次，游标直接跳过它，这些消息留给下一次批量压缩。

### 6.5 压缩阈值从哪来：模型窗口怎么定

阈值是窗口的百分比，窗口数错了阈值就全错。Bedrock 上的窗口解析有四条优先级：

1. 显式配置优先。配置里写了上下文长度，就压过缓存、探测和静态表。
2. Provider 确认过的限制会留下来。探测成功，或从 Provider 报错里学到的限制，就算比静态表小也算数，压缩器重启后用同一个值。
3. 旧条目要重新验证。老的标量条目没有来源信息，分不清是探测结果还是回退值，数值大小说明不了什么。
4. 探测失败时用当前的静态表，但不落盘。失败后有 5 分钟的内存内冷却，按 Hermes home、端点、模型、区域分别计。冷却到期或显式清缓存之后才能再探。

缓存文件是当前 Hermes home 下的 `context_length_cache.yaml`。`context_lengths` 保留标量值给旧的读取方；另有一个附加的 `bedrock_confirmed_v1` 映射，把每个确认过的键绑到它的确切值，同一次原子写入里落盘。通用写入会清掉该键的来源信息；旧的写入方可能丢掉这个附加映射，再升级一次就要重新验证。降级后仍可读，但恢复的是旧版本的解析规则。

算例：Bedrock 上 `xai.grok-4.6` 的静态回退值是 500,000 tokens，含 `global.` 和 `us.` 两种推理 profile。这是 Bedrock 上的数，不是 xAI 直连 API 的窗口。没有输出预留、也没设显式 token 上限时，文档说「小窗口 75% 阈值下限」在这个窗口下对应 375,000 tokens 触发。75% 这条下限的完整规则，本文依据的页面没有展开，以官方为准。

### 6.6 micro-compaction 走六轮

设 micro-compaction 已开启，一个会话 6 个用户轮次，每轮一个 exchange。`U` 是用户消息，`A` 是 assistant 轮，`[S]` 是滚动摘要标记：

```text
第 1 轮结束：U1 A1                        尾部保护，不吸收
第 2 轮结束：U1 A1 U2 A2                  仍在尾部
第 3 轮结束：U1 A1 U2 A2 U3 A3            最老的 exchange 出了保护范围
第 4 轮结束：U1 [S] U2 A2 U3 A3 U4 A4     A1 被吸收
第 5 轮结束：U1 U2 [S] U3 A3 U4 A4 U5 A5  A2 并入摘要；旧标记删除后 U1、U2 相邻，合并成一条只给模型看的消息
第 6 轮结束：U1 U2 U3 [S] U4 A4 U5 A5 U6 A6
```

这条推演按文档的规则来：游标每次前进一个 exchange，用户消息从不吸收，记录里只留最新的标记。头部和尾部的具体大小文档没有给数值，图里的「保护范围」是示意。

按这个示意，六轮之后上下文里是最近两个 exchange 的原文、一段滚动摘要，加全部 6 条用户消息。批量压缩则要等到过线才动手，之前全是原文，过线后中段一次性变成摘要。

### 6.7 怎么选

| 手段 | 何时用 | 何时别用 |
|---|---|---|
| 批量压缩，默认 | 多数场景。过线才压，之前的原文全保留 | 很在意那次长停顿 |
| micro-compaction | 长会话，在意停顿，能接受每轮多一次压缩模型调用 | 靠提示缓存压成本的配置；经常贴大段提示 |
| 插件引擎 | 需要无损上下文，或想自己控制压缩策略 | 不想多装插件、多维护一样东西 |

micro-compaction 不取代批量压缩，只是推迟它。通用的上下文预算思路见 [上下文工程](../agent开发/10-上下文工程.md)。

## 7. 委派与代码执行

两者都是「少占主上下文」的手段，路线不同。`delegate_task` 把活分出去，只收回一份摘要；`execute_code` 把多次工具调用折进一段脚本，只收回 `print()` 的输出。

### 7.1 delegate_task

`delegate_task` 派生带独立上下文的子 `AIAgent`，继承父代理的工具访问权，有自己的终端会话。

| 参数 | 类型 | 何时用 |
|---|---|---|
| `goal` | string | 必给，子代理要完成什么 |
| `context` | string | 强烈建议给。子代理对父会话一无所知，这是它唯一的背景 |
| `tasks` | array | 并行批量。每项含 `goal`、`context`，可选 `output_schema`、`images` |
| `output_schema` | JSON Schema | 要结构化结果时给 |
| `images` | array | 任务本身是视觉性的。最多 8 项：本地路径、`http(s)` URL 或 `data:image/…` |

```json
{"tasks": [
  {"goal": "Research topic A", "context": "Focus on recent primary sources"},
  {"goal": "Research topic B", "context": "Compare the leading explanations"},
  {"goal": "Fix the build", "context": "Project root: /home/user/project"}
]}
```

默认最多 10 个并发子代理，可配置，没有硬上限。

子代理的上下文规则：

- 全新会话，对父代理的历史、工具调用一无所知。`context` 和 `goal` 是它的首条用户消息，`context` 在前。
- 系统提示里没有任何任务相关内容，所以同一个父代理的子代理发送相同的前缀，能读到彼此的提示缓存。首条消息在压缩时原样保留。
- 例外是项目上下文文件：父代理有确定的工作区时，每个子代理的系统提示会嵌入该工作区的 `.hermes.md`、`AGENTS.md` 链、`CLAUDE.md`、`.cursorrules`，发现规则、优先级、大小上限与主代理相同；`SOUL.md` 不带。

所以 `goal="Fix the error"` 这种调用等于让子代理瞎猜。把报错、文件、路径、技术栈全写进 `context`。

`output_schema` 的流程：子代理一开始就看到 schema，被告知只返回 JSON；父代理校验，不过就把校验错误原样发回，给恰好一次有界纠正。重试后仍不合约，工作不丢：结果保留 `status: completed`，原文在 `summary`，并标 `schema_valid: false`，附 `schema_errors` 和一句 `schema_note`。JSON 外面裹了散文或代码围栏能被容忍。schema 写宽松点，只要求你真会读的字段。

```json
{"tasks": [{
  "goal": "Check which of these three endpoints return 200",
  "context": "https://a.example, https://b.example, https://c.example",
  "output_schema": {
    "type": "object",
    "properties": {
      "healthy": {"type": "array", "items": {"type": "string"}},
      "failing": {"type": "array", "items": {"type": "string"}}
    },
    "required": ["healthy", "failing"]
  }
}]}
```

三条运行期规则：

- 顶层模型调用自动在后台跑，Hermes 立即返回一个句柄，结果回来后作为新消息投递。编排型子代理会等自己的 worker，综合后再返回。
- 后台进程属于启动它的那个 Agent。子代理在委派收尾时被关闭，它剩下的进程一并终止，包括它早先几轮起的。让 CI 监控或服务器在子代理之后继续活，就在父会话里起；返回一个进程 ID 不会转移所有权。
- 父代理本轮已结束后，后台子代理要审批危险命令，仍在父代理所在的聊天里问。没有聊天可显示时，如 API server、webhook、本地 viewer，命令被明确拒绝，结果是 "no approval channel"，不会报成 pending。`/stop`、`/new` 或子代理结束，会撤回它未决的审批提示。

**图片怎么带给子代理。** 文字上下文对视觉型任务不够用，比如用户发的截图、设计稿、渲染出的图表。每个任务可以带 `images`，投递方式跟随 `agent.image_input_mode`：

| 子代理模型 | 图片怎么到它手里 |
|---|---|
| 支持视觉 | 作为原生多模态内容进它第一轮。本地文件嵌成 data URL，受与其它文件读取相同的读取守卫约束；远程 URL 和 `data:` URL 原样通过 |
| 不支持视觉 | `goal` 里追加 `[Image attached at: <path>]` 提示行，并告诉它用 `vision_analyze` 去看 |

转发是尽力而为：读不了的路径跳过并记日志，图片链路任何环节失败都回退到纯文字的 `goal`，不会让派生失败。图片留给子代理必须「看」的东西，文本文件的路径照常写在 `context` 里。

```json
{"tasks": [{
  "goal": "Compare the rendered dashboard against the design mock and list layout deviations",
  "context": "The app runs at http://localhost:3000; the repo is at /home/user/dash.",
  "images": ["/home/user/mocks/dashboard-v2.png", "https://cdn.example.com/current-render.png"]
}]}
```

**完成之后怎么送达。** 模型调用在后台跑，完成通知按入口各有规则，共同点是先被接收才算送达：

| 入口 | 送达语义 |
|---|---|
| 消息网关 | 适配器真的把事件排进会话队列之后才确认。缺处理器、会话路由对不上、队列满，通知挂着等重试，这类拒收不消耗持久的投递尝试预算 |
| API server | 异步委派完成只落一条持久的 timeline 投递记录，下一轮模型调用由客户端发起 |

崩溃重启后的送达至少一次，受已有的回放时限约束；真正的传输失败仍走有界的重试。进程通知设成 `off` 仍然会静默排空模式监视事件。

三个可以直接照抄的用法：

| 场景 | 怎么派 |
|---|---|
| 并行调研 | `tasks` 里每个主题一项，`context` 写明各自关注点 |
| 审查加修复 | 单任务，`context` 给项目路径、涉及的文件、技术栈和重点关注的安全面，并要求跑测试 |
| 结构化巡检 | 每项带 `output_schema`，只要你会读的字段 |

### 7.2 execute_code

`execute_code` 让模型写一段 Python，在脚本里直接调 Hermes 工具。脚本跑在 Agent 主机上的子进程里，经 Unix domain socket RPC 与 Hermes 通信。

```text
1. 模型写脚本：from hermes_tools import …
2. Hermes 生成 hermes_tools.py 桩模块
3. Hermes 打开 Unix domain socket，起 RPC 监听线程
4. 脚本在子进程运行，工具调用经 socket 回到 Hermes
5. 只有脚本的 print() 输出回到模型，中间的工具结果不进上下文
```

```python
from hermes_tools import search_files, read_file
import json

matches = search_files("database", path=".", file_glob="*.yaml", limit=20)
configs = []
for match in matches.get("matches", []):
    content = read_file(match["path"])
    configs.append({"file": match["path"], "preview": content["content"][:200]})

print(json.dumps(configs, indent=2))
```

脚本里能调的只有七个：`web_search`、`web_extract`、`read_file`、`write_file`、`search_files`、`patch`、`terminal`，且 `terminal` 仅限前台。不能递归调 `execute_code`，不能调 `delegate_task` 和 MCP 工具。

```yaml
# ~/.hermes/config.yaml
code_execution:
  mode: project              # project（默认）| strict
  timeout: 300               # 单个脚本最长秒数
  max_tool_calls: 50         # 单次执行的工具调用上限
  kernel_idle_timeout: 1800  # kernel 空闲多久被回收，秒
  max_session_kernels: 4     # 同时存活的顶层会话 kernel 数，超过淘汰最旧的
```

| 配置项 | 类型 | 默认值 | 取值 | 何时改 |
|---|---|---|---|---|
| `code_execution.mode` | string | `project` | `project`、`strict` | 要可复现、要把脚本和项目树隔离时改 `strict` |
| `code_execution.timeout` | int | `300` | 秒 | 脚本要跑更久 |
| `code_execution.max_tool_calls` | int | `50` | 每次执行的上限 | 脚本要批量调很多次工具 |
| `code_execution.kernel_idle_timeout` | int | `1800` | 秒 | 想让 kernel 空闲得更久 |
| `code_execution.max_session_kernels` | int | `4` | 同时存活的 kernel 数 | 多会话并行 |

| 限制 | 值 | 说明 |
|---|---|---|
| 超时 | 5 分钟 | 先 SIGTERM，5 秒宽限后 SIGKILL |
| stdout | 50 KB | 内联只显示头尾，全文存 `~/.hermes/cache/exec/`，结果里带路径 |
| stderr | 10 KB | 非零退出时附上 |
| 工具调用 | 每次执行 50 次 | 到顶返回错误 |

`mode` 的两种取值：`project` 在会话工作目录跑，用激活的 `VIRTUAL_ENV` / `CONDA_PREFIX` 里的 Python，`import pandas`、相对路径和 `terminal()` 一样能用，这是多数情况想要的；`strict` 在隔离的临时目录跑，用 Hermes 自己的 `sys.executable`。`project` 下如果虚拟环境没设、坏了或 Python 低于 3.8，回退到 `sys.executable`。两种模式的安全约束完全相同：环境清洗，API key 和凭据会被剥掉；工具白名单；资源限制。

本地后端上 `execute_code` 不必每次起新解释器。同一会话、执行模式、解释器、工作目录、工具集合复用一个常驻 kernel，变量和已加载的数据能跨调用保留。子代理有自己的 kernel，互不共享。旧的 `code_execution.kernel_mode` 不再是独立开关。

kernel 的生命周期由四件事决定：超时或中断会杀掉它，状态刻意丢弃；传 `reset: true` 主动清空；空闲超过 `kernel_idle_timeout`；存活数超过 `max_session_kernels` 时淘汰最旧的，运行中的子代理不占名额。kernel 启动时环境就冻结了，新放行的环境变量要 `reset` 之后才可见。

再给一个把构建、测试、汇报串起来的例子：

```python
from hermes_tools import terminal
import json

result = terminal("cd /project && python -m pytest --tb=short -q 2>&1", timeout=120)
output = result.get("output", "")

report = {
    "passed": output.count(" passed"),
    "failed": output.count(" failed"),
    "errors": output.count(" error"),
    "exit_code": result.get("exit_code", -1),
    "summary": output[-500:] if len(output) > 500 else output
}

print(json.dumps(report, indent=2))
```

同样的活直接调工具要做三步：跑测试，整段输出进上下文；模型读一遍；再写汇报。用脚本，进上下文的只有最后那个 JSON。

kernel 还有三个细节：

- **改过的模块**。kernel 保留已导入的模块，项目文件改了之后，下一格跑的还是先前加载的代码。这时结果里带一条警告，点名被改的模块，本地 kernel 上字段是 `warning`，远程后端上是 `kernel.warning`。要么 `importlib.reload()`，要么 `reset: true`。标准库和已安装的包不监视。
- **远程后端**。Docker、SSH、Modal 上跑的是同一套契约的远程 kernel。后端上起不了 kernel，就退回每次调用跑一个独立脚本，并在结果里说明。
- **大输出**。stdout 超过 50 KB 时内联只给头尾，全文存在 `~/.hermes/cache/exec/`，路径在结果里。用 `read_file` 翻页，别重跑脚本。

安全上每个 cell 都和一次性脚本一样：环境清洗、工具白名单、每次调用的工具预算都生效；工具调用权限，包括审批、会话、允许列表，每个 cell 重新绑定一次。

### 7.3 怎么选

| 场景 | 用 | 理由 |
|---|---|---|
| 一两次工具调用，结果马上要用 | 直接调 | 最简单 |
| 3 次以上工具调用，中间有过滤、循环、分支 | `execute_code` | 中间结果不进上下文 |
| 需要独立上下文、可并行、只要一份结论 | `delegate_task` | 上下文隔离，只回传摘要 |
| 进程要在任务结束后继续 | 父会话的 `terminal` | 子代理收尾时回收它的进程 |
| 脚本里要委派或调 MCP | 做不到 | 白名单不含这两类 |

其它工具的子代理对比见 [Subagent](../claude-code/08-Subagent.md)。

算一笔账，数字是假设的：十次工具调用，每次结果 2,000 tokens。直接调，约 20,000 tokens 进上下文，此后每一轮请求都带着它们重发。用 `execute_code`，进上下文的只有最后几百 tokens 的输出，中间结果在子进程里就消化掉了。委派同理，子代理烧掉的 token 不进父代理的上下文，父代理只为最终摘要付费。

## 8. 轨迹格式：调试时看什么

Hermes 把对话轨迹存成 ShareGPT 兼容的 JSONL，写在当前工作目录：

| 文件 | 什么时候写 |
|---|---|
| `trajectory_samples.jsonl` | 正常完成的对话，`completed=true` |
| `failed_trajectories.jsonl` | 失败或被中断的对话，`completed=false` |
| `batch_001_output.jsonl` 这类 | 批量运行器，每批一个 |

`hermes` CLI 没有对应的配置项或开关，它是库级别的：

```bash
python run_agent.py --save_trajectories --query='your question here'
```

或编程方式 `AIAgent(..., save_trajectories=True)`、`initialize_agent(..., save_trajectories=True)`。批量运行器总是保存，并自动丢弃全程零 reasoning 的样本。

每行一个自包含的 JSON。交互格式是 `conversations`、`timestamp`、`model`、`completed`；批量格式多出 `prompt_index`、`metadata`、`partial`、`api_calls`、`toolsets_used`、`tool_stats`、`tool_error_counts`。后两个字典会把所有工具都补齐成零值，保证每条记录 schema 一致。

`conversations` 用 ShareGPT 的角色名：system、human、gpt、tool。归一化规则：所有推理都转成 `<think>` 块，没有推理的 `gpt` 轮也会插一个空块；工具调用转成 `<tool_call>` 包着的 JSON，参数是对象而不是二次编码的字符串；一条 assistant 消息之后的全部工具结果并成一条 `tool` 消息，包在 `<tool_response>` 里。

| 你在查什么 | 看哪里 |
|---|---|
| 任务成没成 | `completed`，以及落在哪个文件 |
| 模型每轮怎么想的 | `gpt` 消息的 `<think>` |
| 工具参数对不对 | `<tool_call>` 块 |
| 工具实际返回了什么 | `tool` 消息的 `<tool_response>` |
| 哪些工具在失败 | `tool_stats`、`tool_error_counts` |
| 调了几次 API、用了哪些 toolset | `api_calls`、`toolsets_used` |

这一步最容易看错：轨迹里的 system 消息不是真实的系统提示。它在保存时按 Hermes 的 function-calling 模板现生成，只有协议说明和工具定义，不含 `SOUL.md`、记忆、上下文文件。查「模型为什么没按我的规则来」，别看轨迹，看会话库里存的系统提示快照，见 [Hermes 记忆系统](./05-记忆系统.md)。

读取就是标准 JSONL，任何按行读 JSON 的工具都能读，也能用 `load_dataset("json", data_files="trajectory_samples.jsonl")` 直接加载成 HuggingFace 数据集。

### 8.1 一条完整记录

官方示例的骨架如下，省略了 system 消息里很长的协议说明：

```json
{
  "conversations": [
    {"from": "system", "value": "You are a function calling AI model. … <tools>[…]</tools> …"},
    {"from": "human", "value": "What Python version is installed?"},
    {"from": "gpt", "value": "<think>\nThe user wants to know the Python version. …\n</think>\n<tool_call>\n{\"name\": \"terminal\", \"arguments\": {\"command\": \"python3 --version\"}}\n</tool_call>"},
    {"from": "tool", "value": "<tool_response>\n{\"tool_call_id\": \"call_abc123\", \"name\": \"terminal\", \"content\": \"Python 3.11.6\"}\n</tool_response>"},
    {"from": "gpt", "value": "<think>\nGot the version. …\n</think>\nPython 3.11.6 is installed on this system."}
  ],
  "timestamp": "2026-03-30T14:22:31.456789",
  "model": "anthropic/claude-sonnet-4.6",
  "completed": true
}
```

读的时候抓三个点。每个 `gpt` 轮都以 `<think>` 开头。`<tool_call>` 和 `<tool_response>` 成对出现，靠 `tool_call_id` 对上。工具名在 `tool` 消息里是按位置对照上一条 assistant 的 `tool_calls` 数组补上的，所以并行调用时顺序不能乱。

两条归一化细则：`<tool_call>` 的参数从 JSON 字符串解析回对象，不是二次编码的字符串；解析失败时用空的 `{}` 并记一条警告，正常情况下不该发生，因为对话期间已经校验过。工具内容看着像 JSON，也就是以 `{` 或 `[` 开头，会被解析，`content` 字段里就是对象或数组而不是字符串。文件名可以用 `save_trajectory()` 的 `filename` 参数改。

### 8.2 轨迹和会话库的分工

| 维度 | 轨迹 JSONL | 会话库 `state.db` |
|---|---|---|
| 为什么存 | 训练数据、调试、强化学习数据集 | 恢复会话、跨会话搜索、完整历史 |
| 默认存不存 | 否，要显式开；批量运行器总是存 | 是，每个会话都存 |
| system 内容 | 保存时按 function-calling 模板现生成 | 会话启动时的系统提示快照 |
| 消息形态 | ShareGPT 格式，工具调用和结果转成 XML 包裹的文本 | 原始的角色消息，含工具调用和结果 |
| 存在哪 | 当前工作目录 | Hermes home 下 |

想看模型真实收到的系统提示，查会话库；要训练数据或复盘工具调用链，用轨迹。两套系统互不相通，批量运行器和 RL 轨迹不进会话库。

## 9. 踩坑清单

| 症状 | 原因 | 解法 |
|---|---|---|
| 在自己终端里好好的命令，Agent 跑就超时或挂死 | Agent 的终端调用是非交互的，没有 TTY。`nvm.sh` 这类重初始化拖慢每次启动；rc 文件里的 `read`、`tmux` attach、菜单会直接挂住 | `.bashrc` 顶部加非交互守卫，重的和交互的放守卫下面。zsh 把登录才需要的放 `.zprofile`，`.zshenv` 保持最小 |
| 子代理起的测试或服务，委派一结束就没了 | 后台进程归启动它的 Agent，子代理收尾时一并终止 | 必须续命的进程在父会话里起；子代理返回前先等自己的构建、测试跑完 |
| 子代理答非所问 | 全新上下文，只有 `goal` 和 `context` | 把报错、路径、技术栈全写进 `context` |
| 开了 micro-compaction 后每轮成本反而涨 | 每轮改写历史，破坏提示缓存前缀 | 关掉它，或先按官方建议选对压缩模型 |
| 后台子代理的命令被拒，结果写着 no approval channel | 父代理本轮已结束，又没有聊天界面可弹审批 | 在有聊天的入口跑，或把这类命令挪到前台 |
| `execute_code` 改了项目文件，下一格还跑旧代码 | kernel 缓存已导入的模块 | `importlib.reload()`，或传 `reset: true` |
| 写了工具描述，模型却像没看见 | 只写了 `description=`，没写 `schema["description"]` | 描述写进 schema |
| 自己拼的历史被 Provider 拒 | 连续两条 user 或 assistant | 合并，或按交替规则补齐 |
| 主模型挂了，回退一次后又挂就不切了 | `_fallback_activated` 只允许触发一次 | 回退链上第一个要选稳的 |
| 输出只剩头尾 | stdout 超 50 KB | 全文在 `~/.hermes/cache/exec/`，用 `read_file` 翻页，别重跑 |
| 工具时有时无 | `check_fn` 依赖的 key 或服务不在；`check_fn` 抛异常按不可用处理 | 查对应的环境变量和服务 |
| 插件盖不掉内置工具 | 没传 `override=True`，或没开 `plugins.entries.<plugin_id>.allow_tool_override: true` | 两处都要满足 |
| Docker 后端 `/new` 之后环境没重置 | 常驻容器跨 `/new`、`/reset` 保留，装的包都还在 | 要干净环境就重启 Hermes |
| 拿轨迹里的 system 消息查提示问题 | 它是保存时现生成的模板，不是真实系统提示 | 查会话库里的系统提示快照 |
| 子代理没看到图片 | 图片转发是尽力而为，路径读不了会跳过 | 路径写对；非视觉模型会改用 `vision_analyze` |

第一条的守卫长这样：

```bash
# ~/.bashrc，守卫放在顶部
case $- in
  *i*) ;;      # 交互式：继续
  *) return;;  # 非交互式：到此为止
esac

# 重的、交互的初始化放在守卫下面
```

zsh 用户同理：工具只有在 rc 文件里才进 `PATH` 的，把 `PATH` 导出挪到守卫上面，导出很便宜；或者把二进制软链到 `~/.local/bin`。

## 参考来源

- Hermes Agent 官方文档，开发者指南：[Architecture](https://hermes-agent.nousresearch.com/docs/developer-guide/architecture)、[Agent Loop Internals](https://hermes-agent.nousresearch.com/docs/developer-guide/agent-loop)、[Provider Runtime Resolution](https://hermes-agent.nousresearch.com/docs/developer-guide/provider-runtime)、[Tools Runtime](https://hermes-agent.nousresearch.com/docs/developer-guide/tools-runtime)、[Prompt Assembly](https://hermes-agent.nousresearch.com/docs/developer-guide/prompt-assembly)、[Context Compression and Caching](https://hermes-agent.nousresearch.com/docs/developer-guide/context-compression-and-caching)、[Micro-compaction](https://hermes-agent.nousresearch.com/docs/developer-guide/micro-compaction)、[Trajectory Format](https://hermes-agent.nousresearch.com/docs/developer-guide/trajectory-format)
- Hermes Agent 官方文档，用户指南与参考：[Subagent Delegation](https://hermes-agent.nousresearch.com/docs/user-guide/features/delegation)、[Code Execution](https://hermes-agent.nousresearch.com/docs/user-guide/features/code-execution)、[Tools & Toolsets](https://hermes-agent.nousresearch.com/docs/user-guide/features/tools)、[Toolsets Reference](https://hermes-agent.nousresearch.com/docs/reference/toolsets-reference)、[Built-in Tools Reference](https://hermes-agent.nousresearch.com/docs/reference/tools-reference)
- 以上页面抓取于 2026-11-23，核实于 2026-11-24。

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。