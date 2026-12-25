# Hermes Agent 的 TUI、桌面、Web 与程序化入口：一个内核，多个外壳

> 对照 Hermes Agent 官方文档（[hermes-agent.nousresearch.com](https://hermes-agent.nousresearch.com/docs/user-guide/tui) 的 TUI、Desktop、Web Dashboard、ACP、API Server、Plugins、Hooks、Middleware、Skins、Bot Screen、Python Library 等共 14 页，逐页链接见文末）核实，核实日期 **2026-11-24**；版本以官方为准。

终端里敲 `hermes`，只是 Hermes Agent 的一种壳。同一个 `AIAgent` 内核，前面可以挂 Ink 写的 TUI、原生桌面应用、浏览器里的管理面板；也可以被编辑器通过 ACP 驱动、被任意 OpenAI 兼容前端通过 HTTP 驱动；还能直接 `import` 进你的 Python 进程。官方的说法很干脆：三套协议驱动的是同一个 `AIAgent` core，区别只在传输格式和各自暴露的能力。内核怎么转见 [架构与 Agent 循环](./04-架构与Agent循环.md)。

## 0. 先建立全局：壳很多，会话只有一份

八个外壳：Classic CLI（`hermes`）、Ink TUI（`hermes --tui`）、桌面应用（`hermes desktop`）、Web Dashboard（`hermes dashboard`，端口 9119）、Webapp（`hermes webapp`，端口 9120）、ACP（`hermes acp`）、API server（随 `hermes gateway` 启动，端口 8642）、Python 库（`from run_agent import AIAgent`）。

要记住的是一句话。官方插件文档写明：`hermes`、`hermes --tui`、桌面应用、消息平台和 cron 的每一个会话都跑在同一个 gateway 进程里，插件对整个进程只发现一次。所以各壳共享状态，在一个壳里开的会话可以到另一个壳里续上，排进队列的消息也是同一份队列。

这句话是后面每一节的地基，先把它的三个推论摆出来，后面很多「为什么会这样」都从这里来。

**推论一：网关是中心，入口只是门。** API server 不单独起进程，随 `hermes gateway` 一起监听；Ink TUI 连的是该 profile 共享的 gateway；Webapp 里的聊天也跑在同一个 gateway 上，官方的原话是每个界面看到的都是同一段对话、同一个队列。三套程序化入口看起来是三种协议，底下是同一个进程在做工。所以排查任何入口「连不上」，先确认 gateway 在不在：没有可附着的 owner 时，`hermes gateway attach` 直接以非零码退出。

**推论二：队列属于网关，不属于壳。** 消息一提交就进了 gateway 的持久化会话队列，排在当前回合之后。由此可以推出两件事：壳关了，队列不受影响，所以各壳的 `queued (N)` 面板内容一致；受理是网关的决定，壳只负责转述，所以第 1.3 节里流式请求的冲突拒绝藏在流的最后一个 chunk 里，而不是 HTTP 状态码上。

**推论三：进程只发现一次，所以放哪里有讲究。** 插件和 gateway hook 都是在 gateway 进程里加载的。插件不会从你开会话的那个目录发现；gateway hook 只在 gateway 启动时加载一次（多 profile 网关下，每个 profile 的 `hooks/` 在该 profile 第一次触发事件时加载）。放错位置不会报错，只会安静地不生效。第 5 节展开。

## 1. 三套程序化入口：先选对协议

选协议，本质是在回答两个问题：对话的传输归谁管，你要拿到多细的控制。下面这张表用三列来回答，先说清每列在解决什么。

**传输**决定你的程序怎么和 Hermes 说话。stdio 意味着 Hermes 是宿主拉起的子进程，一根管道进、一根管道出，生命周期跟着宿主走；WebSocket 意味着 Hermes 是先跑起来的服务，你是后来拨号的客户端；HTTP 意味着谁都能来，只要有 key。

**最适合**决定能力的边界。编辑器本来就会画 diff、画工具卡片，所以 ACP 只负责把这些事件翻成协议格式。自己写界面的宿主要的是会话、斜杠命令、审批这些细粒度动作，所以 TUI 网关把方法和事件目录整个摆出来。只认 OpenAI 格式的前端没有「审批」这个概念，所以 API server 回的是最终响应，流式时内联工具进度。

**定义在**是你将来要读源码时的入口。协议怎么演进、帧长什么样，以那个文件为准。

官方对三者的关系只有一句定性：都驱动同一个 `AIAgent` 内核，区别只在传输格式和各自暴露的能力集合。所以选错协议不会丢能力，丢的是适配成本。给只会说 OpenAI 协议的前端硬接 TUI 网关，你得自己把 JSON-RPC 帧翻成 Chat Completions；给编辑器硬接 API server，你得自己实现一遍 diff 和审批的渲染，而 ACP 已经把 `patch`、`write_file` 翻成文件 diff，把 `terminal` 翻成命令文本，把过大的结果截成对界面安全的文本块。

| 协议 | 传输 | 最适合 | 定义在 |
|---|---|---|---|
| ACP | stdio 上的 JSON-RPC | 已经会说 Agent Client Protocol 的 IDE 客户端（VS Code、Zed、JetBrains） | `acp_adapter/` |
| TUI 网关 | stdio（或 WebSocket）上的 JSON-RPC | 想细粒度控制会话、斜杠命令、审批、流式事件的自定义宿主 | `tui_gateway/server.py` |
| API server | HTTP + Server-Sent Events | OpenAI 兼容前端（Open WebUI、LobeChat、LibreChat 等） | `gateway/platforms/api_server.py` |

判断只有三条。给编辑器写集成，用 ACP。自己画界面，还要握住审批和斜杠命令，用 TUI 网关。前端只会说 OpenAI 协议，用 API server。第四条路不走网络：Python 进程里直接 `import`，见第 7 节。

### 1.1 ACP：在编辑器里用 Hermes

ACP 模式下，Hermes 是一个 stdio 上的 JSON-RPC 服务端，编辑器负责渲染聊天消息、工具活动、文件 diff、终端命令、审批提示和流式输出。Hermes 保留自己的身份、provider 配置、记忆、技能和工具，只把「对话怎么传」交给另一个应用。协议规范见 [Agent Client Protocol](https://github.com/zed-industries/agent-client-protocol)。

```bash
cd ~/.hermes/hermes-agent && python -c "import pm; pm.sync_venv(['acp'], explicit=True)"
hermes acp --check      # 验证 ACP 依赖与 adapter 导入
hermes acp --setup      # 交互式配置 provider / 模型
hermes acp --setup-browser --yes   # 可选：装固定版本的 Chromium，约 400 MB
```

**从零走一遍。** 上面四行不是清单，是一条有先后依赖的路径：

1. **装依赖。** 第一行必须在安装检出里跑（`~/.hermes/hermes-agent`）。依赖变了之后，官方要求重新激活检出并重启 Hermes。这一步最容易漏。
2. **自检。** `hermes acp --check` 只做两件事：验证 ACP 依赖、验证 adapter 能导入。它和 `hermes acp --version` 一样属于非交互检查，在服务端启动之前就被解析，不会真把 ACP 服务跑起来。所以它通过只说明「装对了」，不说明「连得上」。
3. **配 provider。** ACP 没有自己的凭据存储，它复用 Hermes 的运行时解析器，对外声明和使用的就是你当前配置的 Hermes provider 与凭据。所以凭据走 Hermes 的常规路径：`hermes acp --setup` 的终端认证流程，或者先跑 `hermes model`，或者写进 `~/.hermes/.env`。它还始终声明一个 `hermes-setup` 的终端设置认证方法（参数 `--setup`），让第一次连上来的客户端可以先打开 Hermes 的交互式模型与 provider 配置，再开始正常的 ACP 会话。
4. **（可选）装浏览器。** 只有要用 `browser_exec` 和 CDP 工具（`browser_cdp`、`browser_dialog`、`browser_vault`）才需要。它们依赖一个本地 Chromium，而 Chromium 不在 Python wheel 里。`--setup-browser` 通过包管理器装 Hermes 钉死的那一版（`chromium` 包），不经过 Node.js 或 npm，约 400 MB。它是幂等的，重复跑会跳过已经做过的部分；之后 `browser_exec` 第一次需要浏览器时，由 Hermes 自己把这一版 Chromium 拉起来。`hermes acp --setup` 在选完模型之后也会把浏览器引导作为后续问题问一句，所以多数人不用单独跑 `--setup-browser`。
5. **在编辑器里接上。** 到这一步才是下面三个编辑器的配置。

这一步装上 `agent-client-protocol` 依赖，解锁三种等价的启动方式：`hermes acp`、`hermes-acp`、`python -m acp_adapter`。日志走 stderr，stdout 留给 JSON-RPC 流量。

**启动时发生了什么。** 以任意一种方式启动，入口都是 `acp_adapter.entry.main()`，它按顺序做四件事：解析 `--version`、`--check`、`--setup` 这几个必须在服务启动之前给答复的参数；加载 `~/.hermes/.env`；把日志配置到 stderr；构造 `HermesACPAgent`。最后一步是 `acp.run_agent(agent, use_unstable_protocol=True)`，adapter 从此只在 stdio 上说 JSON-RPC。

日志全走 stderr 不是风格偏好，是协议要求。stdout 上跑的是 JSON-RPC，任何一行人读的文本插进去，客户端的解析就会在这一帧上错位。第 10 节第一条踩坑「输出乱码」的根因在这里。

**工具集。** ACP 会话用精选的 `hermes-acp` 工具集：文件和终端工具（`read_file`、`patch`、`terminal` 等）、网页与浏览器工具、memory、todo、skills、`execute_code`、`delegate_task` 和 vision，刻意不含消息投递和 cron 管理。完整清单是：文件工具 `read_file`、`write_file`、`patch`、`search_files`；终端工具 `terminal`、`process`；网页与浏览器工具；memory、todo、会话搜索；skills；`execute_code` 和 `delegate_task`；vision。剔除消息投递和 cron 管理，官方给的理由是它们不符合典型的编辑器体验。可以这样理解：编辑器里的一次会话是围绕当前工作区的一段对话，往别的聊天平台发消息、改定时任务，都是跳出这个范围的动作。

工具集的解析方式和消息网关在同一份 platform 配置上的解析方式一样，连网关加在列表之上的附加项也算，比如已启用的插件工具集，所以 ACP 会话也拿得到。

想收窄范围，改 `~/.hermes/config.yaml`：

```yaml
platform_toolsets:
  acp: [file, web, skills, github]    # 只带 github 这一个 MCP server
agent:
  disabled_toolsets: [code_execution]  # 对所有 ACP 会话生效
```

`platform_toolsets.acp` 整体替换默认值，`agent.disabled_toolsets` 再减一层。MCP server 默认全带，列了名字就只带那些，写 `no_mcp` 就全不带。`hermes tools` 命令里没有 ACP 这一项，只能直接改 `config.yaml`。

编辑器在 `session/new` 里发的 `mcpServers` 是另一条线，一定会被加进来。它的传输规格只存在内存里，会话持久化的是指纹和选定的 schema，所以网关重启后编辑器必须重发同一份 `mcpServers`，规格或密钥变了就拒绝重新挂载。改服务器配置，开新会话。

再往下一层。在声明了 `acp-session-mcp-v1` 的网关上，编辑器给的这些 server 属于规范会话，不属于 ACP 的那个查看进程。这个归属决定了三条规则：

- **同名不冲突，关一个不影响另一个。** 两个编辑器给了同名的 server，网关用独立的注册表命名空间隔开；关掉一个编辑器，不会取消另一个会话正在跑的 MCP 执行。
- **发现是有界的，schema 冻结。** 发现在第一轮模型调用之前就做完，而且有界；选定的工具 schema 在整个对话里冻结。server 的工具列表变了，要开新会话。
- **用完即放。** MCP 传输在每次执行之后释放，既不停止兄弟会话，也不停止共享的 MCP 循环。

「只存指纹、不存规格」是同一个思路的延伸。规格里有命令参数、环境变量和 HTTP 头，这些是凭据。会话的持久策略只留一份指纹和选定的 schema，不存凭据的副本。所以网关重启后编辑器必须重发同一份 `mcpServers`，缺了凭据就拒绝执行。最后一句别漏：这些 server 的命令和路径都跑在 gateway 主机上，不在编辑器所在的机器上，两者不是同一台时尤其要紧。

**三个编辑器。** 前提是先配好 provider 凭据：跑 `hermes model`，或写进 `~/.hermes/.env`。

| 编辑器 | 接法 |
|---|---|
| VS Code | 装 ACP Client 扩展，从活动栏打开面板，在内置列表里选 Hermes Agent。手工定义写进设置：`{"acp.agents": {"Hermes Agent": {"command": "hermes", "args": ["acp"]}}}` |
| Zed | 设置里加 `{"agent_servers": {"hermes-agent": {"type": "custom", "command": "hermes", "args": ["acp"]}}}`，再开一个新的 Hermes external-agent 线程 |
| JetBrains | 装一个兼容 ACP 的插件，指向 `hermes acp` 或 `hermes-acp` |

**内部怎么转。** adapter 把同步的 `AIAgent` 包进异步的 JSON-RPC 服务，最后一步是 `acp.run_agent(agent, use_unstable_protocol=True)`。三个设计点值得记住。`AIAgent` 跑在工作线程，事件桥靠 `asyncio.run_coroutine_threadsafe(...)` 把回调投递到主事件循环，并给每个工具名维护一条 ID 队列，否则并行发出的同名调用，完成事件会贴到错的那次上。权限映射默认拒绝：`allow_once` 对应 `once`，`allow_always` 对应 `always`，拒绝对应 `deny`，超时和桥接失败都按拒绝处理。

一轮以终态失败收场时，核心循环会补一条 assistant 行，让对话记录不以敞开的 `user` 行结尾；不补的话，下一条 prompt 会被并进那次失败的请求里重放。

上面讲的是桥，下面讲桥两头的东西。adapter 由几个各管一摊的部件组成：

| 部件 | 文件 | 管什么 |
|---|---|---|
| `HermesACPAgent` | `acp_adapter/server.py` | 实现协议本身：初始化与认证，会话的 new / load / resume / fork / list / cancel，提交 prompt，切换会话模型，把同步的 `AIAgent` 回调接成 ACP 的异步通知 |
| `SessionManager` | `acp_adapter/session.py` | 跟踪活着的会话。线程安全，支持 create、get、remove、fork、list、cleanup 和 cwd 更新 |
| 事件桥 | `acp_adapter/events.py` | 把 `AIAgent` 的回调翻成 ACP 的 `session_update` 事件 |
| 权限桥 | `acp_adapter/permissions.py` | 把危险终端命令的审批提示翻成 ACP 权限请求 |
| 渲染辅助 | `acp_adapter/tools.py` | 把 Hermes 工具映射到 ACP 的工具类型，拼出给编辑器看的内容 |

每个活会话里存六样东西：`session_id`、`agent`、`cwd`、`model`、`history`、`cancel_event`。

**一次会话的完整路径。** `new_session(cwd)` 先建一个 `SessionState`，再用 `platform="acp"` 建一个 `AIAgent`。这个 agent 的工具集按 `platform_toolsets.acp`（默认 `hermes-acp`）加上解析器的附加项算出来，比如插件工具集；接纳的 MCP server 以 `mcp-<server>` 为键；再按 `agent.disabled_toolsets` 减掉。最后把 `task_id` 和 `session_id` 绑定到 cwd 覆盖上。`prompt(..., session_id)` 来了以后，从 ACP 的内容块里抽出文本，重置取消事件，装上回调和审批桥，把 `AIAgent` 放进 `ThreadPoolExecutor` 里跑，结束后更新会话历史，再发出最后一段 agent 消息。

路径里有三处设计值得想明白。

**cwd 为什么要绑定。** 编辑器给的会话带一个工作目录。会话管理器用任务级的终端和文件覆盖，把这个目录绑到 ACP 会话 ID 上，文件和终端工具于是相对编辑器的工作区工作，而不是相对 adapter 进程自己的目录。不绑，模型读写的就不是你打开的那个项目。

**审批回调为什么用完就还原。** ACP 在 prompt 执行期间临时给终端工具装一个审批回调，执行完就还原成之前那个。不还原，一个 ACP 会话专用的审批处理器会永久留在全局。

**审批为什么默认拒绝。** 上面说超时和桥接失败都按拒绝处理，这是 fail-closed。它和第 5.3 节 middleware 的 fail-open 刚好相反，原因在后果：改写参数的插件挂了，最多是没有改写；审批桥挂了还放行，等于危险命令无人把关就执行了。

**取消和分叉。** `cancel(session_id)` 做三件事：设置会话的取消事件，有 `agent.interrupt()` 就调，最后让 prompt 的响应以 `stop_reason="cancelled"` 返回。`fork_session()` 把消息历史深拷贝进一个新的活会话，对话状态保留，会话 ID 和 cwd 是新的。

**工具调用一定会走到终态。** 事件桥接的回调是 `tool_progress_callback` 和 `step_callback`；`thinking_callback` 在 ACP 桥里目前设成 `None`，推理内容改由 `step_callback` 转发。每个工具调用要么被 `tool.completed` 用自己的结果（`completed` 或 `failed`）关掉；`step_callback` 的 `prev_tools` 那一趟只是兜底，给那些从不投影完成事件的运行时用。回合结束时还开着的调用——被拒绝的、被阻断的、被打断的——在响应返回前一律标成 `failed`。编辑器的界面上因此不会留着转圈的工具卡片。

渲染辅助负责把这些结果变成编辑器认得的东西：`patch` 和 `write_file` 变成文件 diff，`terminal` 变成 shell 命令文本，`read_file` 和 `search_files` 变成文本预览，过大的结果截成文本块。

**走网关时，终态从哪来。** `acp_adapter/gateway_server.py` 等的是这次提交的那笔受理的完成结果。受理被取消，返回 `stopReason: cancelled`；受理失败，抛一个 ACP 请求错误，而不是报 `end_turn`；正常完成才返回 `end_turn`。等模型响应时被取消，只会压掉本地的 `Operation interrupted: waiting for model response` 状态行，已经出来的部分 assistant 文本照样可见。终态只看网关的结构化执行结果，不看 assistant 的散文，也不看会话级的取消标志。否则模型在回复里写一句「我被打断了」，就会被当成真的取消。

**终态失败那条规则的例外。** 上下文溢出不算在这里：它的修复是轮换会话，不是补一行。

**边界。** ACP 会话持久化在共享的 `~/.hermes/state.db` 里（经 `persistence_assembly.open_persistence`），进程重启后透明恢复，并且出现在 `session_search` 里。非文本的 prompt 内容块，目前在提取请求文本时被忽略。各编辑器的具体体验由各自的 ACP 客户端实现决定。

### 1.2 TUI 网关 JSON-RPC：自己画界面

`tui_gateway/server.py` 是 Ink TUI、桌面应用和 Dashboard 内嵌 PTY 桥共用的方法与事件目录。Ink TUI 通过 WebSocket 连到 profile 共享的 gateway：路径 `/api/ws`，协议 `hermes-gateway-v1`，每条连接一张一次性 ticket。外部宿主走同一套帧，用 stdio（`tui_gateway/entry.py`）或 WebSocket（`tui_gateway/ws.py`）。

Ink 的客户端在 `apps/shared`（包名 `@hermes/shared`），别的 Node 前端可以直接用。它替你拿 ticket 拨号、在 `session.create` 之前先读 `runtime.describe`、翻译请求、带退避重连、发出类型化事件。连接从哪来由调用方决定：

```ts
import { GatewayClient } from '@hermes/shared/gateway-client'

const gw = new GatewayClient({
  connect,                                         // 返回 {url, protocols, profile_id, instance_id}
  source: 'tui',                                   // 默认：终端客户端策略
  client: { name: 'my-client', version: '1.4.0' }  // version 可省
})

gw.start()
const session = await gw.request('session.create', {})
```

`connect(start, recover)` 每次重连都会再跑一遍，因为 ticket 是一次性的；没有可附着的 owner 时 `hermes gateway attach` 以非零码退出，客户端按退避重试。连接信息来自 `hermes gateway attach --json`（首次加 `--start`，恢复加 `--recover`）输出的 `url` 和 `protocols`。`source` 从 `runtime.describe` 的 `session_create.sources` 里另选策略标签；`client` 是你自己的客户端名，只用于归因，Hermes 不会因为它授予任何东西。

**把 `connect` 补全。** 上面的片段把 `connect` 留成了变量。官方的完整写法是用子进程跑 `hermes gateway attach --json`，再解析它输出的 JSON：

```ts
import { execFile } from 'node:child_process'
import { promisify } from 'node:util'

const connect = async (start, recover) => {
  const flags = start ? ['--start'] : recover ? ['--recover'] : []
  const { stdout } = await promisify(execFile)('hermes', ['gateway', 'attach', '--json', ...flags])
  const { url, protocols, endpoint } = JSON.parse(stdout)

  return { url, protocols, profile_id: endpoint.profile_id, instance_id: endpoint.instance_id }
}
```

四个返回字段分两组：`url` 和 `protocols` 用来拨号，`profile_id` 和 `instance_id` 用来认出拨的是哪个 profile 的哪个网关实例。客户端起来以后：

```ts
import type { AnyGatewayEvent } from '@hermes/shared/gateway-types'

gw.on('event', (event: AnyGatewayEvent) => { /* … */ })
gw.start()
gw.drain()
const session = await gw.request('session.create', {})
```

**为什么 ticket 是一次性的。** 一次性 ticket 不能被存下来重放，连接断了就得重新拿。所以 `connect` 被设计成「每次重连都再跑一遍」的回调，而不是一个固定的 `url`。没有可附着的 owner 时，`hermes gateway attach` 以非零码退出，结论打在 stdout 上，`execFile` 因此 reject，客户端按退避重试。客户端自己还会在每分钟限定的次数内重新把消失的 owner 拉起来。

**为什么先读 `runtime.describe`。** 这是能力协商。`source` 默认是 `tui`，也就是网关的终端客户端策略；owner 的 `runtime.describe` 不提供这个 source，`session.create` 就被拒绝。要换别的策略标签，只能从 `session_create.sources` 里选。`client` 字段同理：只有 owner 在 `session_create.parameters` 里列了 `client`，请求才会带上它；老版本的 owner 收到的请求里没有这个字段，也不会因此失败。前端因此可以比网关新，也可以比网关旧。

**`client` 名字的硬约束。** `name` 是 1 到 64 个字符，只能用 `a-z`、`0-9`、`.`、`_`、`-`，并且以字母或数字开头：`my-client` 合法，`My Client` 和 `@acme/client` 都不合法。可选的 `version` 是 1 到 64 个不含空格的可打印 ASCII 字符。不允许带别的键，接受 `client` 的 owner 遇到不合规的写法会直接拒绝 `session.create`。

其余选项（`terminalConnectFailure`、`attachUrl`、`sidecarUrl`、超时、`toolProgress`、`onLifecycle`、`text`、`fallbackWebSocket`）都记在 `GatewayClientOptions` 上。包里的浏览器安全模块在 `apps/shared/src/`，只在 Node 里能用的模块（客户端本身、`prompt-history`）在 `apps/shared/src/node/`。

### 1.3 API server：接任意前端

API server 把 hermes-agent 暴露成 OpenAI 兼容的 HTTP 端点，Open WebUI、LobeChat、LibreChat、NextChat、ChatBox 都能把它当后端。请求由带完整工具集的 agent 处理，返回最终响应；流式输出时工具进度内联出现。

```bash
# ~/.hermes/.env
API_SERVER_ENABLED=true
API_SERVER_KEY=change-me-local-dev
# API_SERVER_CORS_ORIGINS=http://localhost:3000   # 仅当浏览器必须直接调用

hermes gateway
# [API Server] API server listening on http://127.0.0.1:8642
```

不接前端，先用 curl 验一条：

```bash
curl http://localhost:8642/v1/chat/completions \
  -H "Authorization: Bearer change-me-local-dev" \
  -H "Content-Type: application/json" \
  -d '{"model": "hermes-agent", "messages": [{"role": "user", "content": "Hello!"}]}'
```

`API_SERVER_CORS_ORIGINS` 默认不设。它的用途只有一个：浏览器页面直接调 Hermes。服务端对服务端的调用不受浏览器同源检查的约束，用不上它；前端跑在浏览器里、又要直连 8642，才需要把那个页面的来源写进去。

把任意 OpenAI 兼容客户端指到 `http://localhost:8642/v1`，Bearer 填 `API_SERVER_KEY`，模型名填 `hermes-agent`。Hermes 自己得先配好 provider 和工具后端，API server 才有用；省事的路线是 `hermes setup --portal`。

原因很直接：API server 只是入口，干活的是 agent。上面说的「完整工具集」指 terminal、文件操作、网页搜索、memory、skills。`hermes setup --portal` 跑一次，把模型和工具网关一起接上（300 多个模型，外加网页、图片、TTS、浏览器工具），之后 Open WebUI、LobeChat 这类前端拿到的就是一个带全套工具的后端。

**结束原因要看懂**，这是最容易被前端吞掉的一层语义：

| 情形 | Chat Completions | Responses |
|---|---|---|
| 回合被打断 | `finish_reason: "cancelled"` | 终态 `cancelled`，事件 `response.cancelled` |
| 回合失败 | `finish_reason: "error"` | 终态 `failed`，事件 `response.failed` |
| 轮次预算用尽（`agent.max_turns`） | `finish_reason: "length"`，外加 `hermes.error_code: "iteration_budget_exhausted"` | `status: "incomplete"` |
| 正常结束 | `finish_reason: "stop"` | — |

第三行的正文是「任务提前停了但可用」的答案，不是取消。

**为什么要分这四种。** 前端的习惯是把任何 200 都当成功。但「用户点了停止」「provider 拒了」「预算用完了」「真做完了」是四件不同的事，混成一种的代价是误判：把被取消的半截回答当结论，或者把预算用尽的收尾当失败重发。所以 Hermes 把网关的结构化终态翻到 OpenAI 的字段上。Chat Completions 只有 `finish_reason` 一个位置可放，于是借用 `cancelled`、`error`、`length` 三个值；Responses 有独立的 `status` 和终态事件，于是直接给。轮询和 SSE 在 `cancelled` 和 `failed` 上给的结论一致，带诊断文本时也一样。

会话聊天的回复里还带一个 `status`，流里有对应的终态运行事件。官方为此单独提醒了一句：assistant 的收尾帧本身不是执行成功的证据。前端要判成败，看 `status`，别看「模型说话了」。

**会话怎么延续。** `/v1/runs` 和 `/v1/responses` 保留由 `X-Hermes-Session-Key` 声明的会话；显式的会话或响应链优先，不会把它的会话身份转给另一个 header。`/v1/runs` 里非空的 `conversation_history` 是权威的，哪怕同时带了显式的 `session_id`。其余情况下，会话延续要等这一轮真正执行时才加载历史，也就是排在它前面的队列工作做完之后。API 请求走的是 gateway 的持久化受理队列；结构化的图片内容在整个执行过程中保持结构化，不会被当成 gateway 的斜杠命令。

**幂等键：重试会不会再跑一遍。** `POST /v1/chat/completions` 和 `POST /v1/responses` 接受 `Idempotency-Key` 请求头。规范模式下（网关持有会话权威），key 是一份持久化的受理身份：第一个带它的请求只跑一次，从此这个 key 属于那次受理。传统模式下（没有会话权威），非流式请求靠一个 5 分钟的内存缓存去重，流式请求不去重。

带着同一个 key、同样的身份字段和目标再来一次，是重试，会重放原答案。改了任何身份字段，或把 key 发给别的会话，就是冲突：返回 `admission_conflict`，什么都不执行。Responses 和非流式 Chat Completions 的冲突是 HTTP 409；流式 Chat Completions 因为流已经以 HTTP 200 打开，拒绝是流的最后一个 chunk，所以看流式结果要检查它。

流式那一条说全一点：最后一个 chunk 里是 `finish_reason: "error"` 和 `error.message` 的 `"admission_conflict"`，后面跟 `data: [DONE]`。检查的是这个 chunk，不是状态码。

**身份字段是什么。** 「同样的身份字段」在不同端点上指的东西不一样，它决定了你改哪里算冲突：

| 端点 | 参与身份的字段 | 不参与身份的 |
|---|---|---|
| Responses | `input`、`instructions`、`previous_response_id`、`conversation`、`conversation_history`、`model`、`provider`、`model_options`、`tools`，发出去的话还有 `truncation` | 投递方式 |
| Chat Completions | 最后一条 user 消息、更早的消息（带了 `X-Hermes-Session-Id` 时历史来自会话）、system prompt，以及请求的模型、provider、`model_options` 这些回合设置 | `tools`、`tool_choice`、投递方式 |

两个「不参与」是留出来的口子。Chat Completions 的重试只改了 `tools` 或 `tool_choice`，会重放原答案，而不是报冲突。投递方式在两个端点上都不算身份：同一个 key 的重试可以在 JSON 和 `stream: true` 之间切换，拿到同一个答案，只是形式不同。

**key 的作用域。** 规范模式下，key 属于「已认证的 API profile 加凭据」。换一个 profile，或者轮换了 `API_SERVER_KEY` 之后再用同一个客户端 key，都是一个新请求，不会撞上旧的受理。`/v1/runs` 的 key 另有一本账，保留 24 小时。

**重放和防重是两回事。** 精确重试能重放原答案，前提是服务端还留着这个 key 的请求身份，以及重放记录或一个能重建答案的终态受理。重放不可能了，key 也不会再跑一次：只要受理证据还在，重试就按冲突拒绝，什么都不执行。Responses 的重试还可能拿到 HTTP 409 `unknown_execution`：存储里有这个 key 的认领（比如某个老版本记下的），却没有答案，第一次到底跑没跑无从得知。它不是「换个 key 再发一遍」的许可，第一次可能已经跑了。

可以这样理解这条设计：幂等键承诺的是「同一笔工作不被执行两次」，「能重放答案」只是服务端还记得时的附加好处。两者分开，是为了让前端在 409 面前只有一种安全的反应——停下来查第一次的结果，而不是重发。

**会话删掉之后。** `DELETE /api/sessions/{id}` 之后，它的受理留成墓碑，七天后才变成可清理，而且要等清理跑过才真的清掉。在此之前，Chat Completions 的精确重试重放原答案，不重建会话，key 发给别的会话算冲突；Responses 的重放还依赖响应存储保留这个 key 的身份，所以可能撑不到七天：已结算的身份只保留有限数量，`DELETE /v1/responses/{id}` 会立刻删掉一个。身份没了的 key 返回 409 `admission_conflict`，哪怕会话还活着。墓碑清掉之后，key 才能在一个有效的新目标上命名新的工作。

默认每个 profile 只保留最近结算的 1,000 个身份（每个已存响应槽 10 个）。待处理和运行中的身份不计数，也从不丢弃；删掉一个响应会让它的身份提前消失。官方把 1,000 明确为「当前默认，不是重放保证」。

显式的 `X-Hermes-Session-Id` 永远不会被改映射，被删会话的 ID 在清理之后也仍然作废。不带 `X-Hermes-Session-Id` 的 Chat Completions 请求，从 system prompt 和第一条 user 消息推导会话；被删会话的 ID 从不复用，所以一场开头和被删会话一样的新对话会拿到新会话，它后面的回合也都落在这个新会话上，重启后也是。

## 2. Ink TUI：推荐的交互方式

官方把 TUI 定义为「推荐的交互方式」：Ink 写的终端界面，背后是和 Classic CLI 同一个 Python 运行时，同一个 agent、同一批会话、同一套斜杠命令。出厂默认仍是 Classic CLI。

```bash
hermes --tui                                   # 启动
hermes --tui -c                                # 续上最近的 TUI 会话，没有则退到 classic 会话
export HERMES_TUI=1                           # 之后 hermes、hermes chat 都走 TUI
hermes --cli                                   # 临时退回 classic REPL
```

续会话的方式不止 `-c` 一种：

```bash
hermes --tui --continue                        # 同 -c
hermes --tui --resume latest                   # 同上
hermes --tui -r 20260409_000000_aa11bb         # 按 ID 续
hermes --tui --resume "my t0p session"         # 按标题续
hermes --tui --resume latest --in ./my-project # 续某个项目目录下最近的会话
```

`-c` 的回退规则要看清：续的是最近的 TUI 会话，没有才退到最近的 classic 会话。按项目目录续的那一条适合同时开着几个仓库的人：不用在一长串会话里找，Hermes 按目录挑出最近的一个。

永久默认改 `~/.hermes/config.yaml`。优先级只有一条规则：显式参数永远赢。

```yaml
display:
  interface: tui   # "cli"（默认）或 "tui"
```

TUI 相对 classic 的差别在体感：banner 在应用加载完成前就画出来；会话就绪前就能打字排队；模型选择、会话选择、审批提示都是模态面板；差分更新让流式输出不闪烁。

运行要求两条：Node.js ≥ 20（TUI 是 Python CLI 拉起的子进程，`hermes doctor` 会检查），以及一个 TTY，否则退回单次查询模式。

这两条要求各解释了一个现象。第一条解释了第一次启动为什么要等几秒：Hermes 在往 `ui-tui/node_modules` 里装 TUI 的 Node 依赖，一次性；之后启动就快。拉了新版本之后，只要源码比 `dist` 新，TUI 的 bundle 会自动重建。给 TUI 贡献代码的人用 `hermes --tui --dev` 直接跑源码，跳过预构建。发行版（Nix、系统包）自带预构建的 bundle 时，用 `HERMES_TUI_DIR` 指过去，那个目录里必须有 `dist/entry.js`。出厂默认为什么还留在 Classic CLI，多半也在这条要求上：TUI 多了一层 Node 依赖。

第二条解释了「没有 TTY 就没有 TUI」：和 Classic CLI 一样，管道进 stdin 或者在非交互环境里跑，会退回单次查询模式。在脚本里写 `hermes --tui` 不会得到界面，得到的只是一次查询。

上面「差别在体感」只挑了四条，官方一共列了七条。剩下三条是：实时会话面板，工具和技能在初始化时逐个填进来；鼠标拖选，用统一的选区背景而不是 SGR 反色，用终端正常的复制手势就能拷走；输入框的几项便利——长粘贴折叠、`Cmd+V` / `Ctrl+V` 粘贴和剪贴板图片回退、bracketed-paste 安全、图片和文件路径附件的规范化。

**启动横幅的四个折叠区。** 横幅把运行时信息分成四段，每段标题旁有 `▸` / `▾`，点标题的任意位置都能切换：

| 区块 | 默认状态 |
|---|---|
| Tools | 展开 |
| Skills | 折叠 |
| System Prompt | 折叠 |
| MCP Servers | 折叠 |

默认状态不是随手定的。Tools 是会话开始时被查得最多的一段，所以默认展开；另外三段默认折叠，装了几十个技能、接了很多 MCP server 之后横幅也不会变长。状态只属于这一次横幅实例，下次启动回到默认。

按键和 Classic CLI 一致，差别在这里：

| 按键 | 作用 |
|---|---|
| `Ctrl+T` | 把实时工作坞（子 agent 和后台进程）展开成全高的 `/agents` 名单；选中后 `Enter` 看实时记录，`d` 看详情，`e` 改方向，`x` 停止 |
| `Ctrl+R` | 在工作坞的默认预览和单行摘要间切换，只在本次进程内有效。`F7` 是可选别名，macOS 上要按住 Fn 再按 |
| `Ctrl+X` | 打开实时会话切换器 |
| `Esc`、`Esc` | 在空闲且空的输入框上连按，回到之前的某条 prompt（等同 `/rewind`） |

表里只列了四个键，另外几项行为差异值得单独说，因为它们都和「消息已经交给网关了」有关。

**`Ctrl+T` 的 live dock 里有什么。** 子 agent，加上一个 **Processes** 块，装 `terminal(background=true)` 起出来的进程。展开成全高的 `/agents` 名单后，选中一个 worker，按 `Enter` 或 `t` 看它的实时记录。dock 的行数按终端高度来，并且保留你的输入草稿。有一个常驻的 `/goal` 时，它在 dock 上方独占一行（比如 `⊙ goal · 3/20 turns · 2 subgoals`，或者带原因的 `⏳ goal parked`、`⏸ goal paused`），任何改变了 goal 的事情都会让它立刻重绘，回合中间的工具调用也算；goal 完成或清除后这一行消失。排队的后续消息列在它上面。

**排队消息的取消是在网关上发生的。** `Ctrl+X` 打开实时会话切换器。高亮一条排队中的消息（agent 还在跑的时候发出去的那条）再删除，删的是网关上的那条（`prompt.cancel`），所以在每一个查看者那里都消失。选中一条排队消息、改完再发，会取消原来那条，把改过的内容作为新输入提交；如果那时原来那条已经开始执行，就先停掉它，改过的等它停完再跑。`Esc` 取消编辑、取消高亮，但不删除。

**双击 `Esc` 的完整流程。** 第一次 `Esc` 是「上膛」，提示行显示 `esc again to edit previous message`（没有更早的 prompt 时，第二次 `Esc` 只回一句 `No previous message to edit.`）。上膛没有时间限制，但按别的键、点一下、粘贴或者开始新回合都会取消上膛，然后照常执行那个动作。第二次 `Esc` 进入历史浏览，最新的一条 prompt 被选中并反色显示，提示行是 `Browsing transcript · ↑↓/jk scroll · ←→/hl prompts · ↵ edit · f fork · esc back`。`←` / `h` 选更早的 prompt，`→` / `l` 选更新的，到头就停；`↑↓` / `j k` 一行一行滚，`PgUp` / `PgDn` 一页一页滚，都不改变选中项。

**长粘贴和图片。** 粘进来的长文本会折叠成一个片（`[[ … [60 lines] … ]]`），`Ctrl+P` 把它展开成可编辑的文本，再按一次或者直接发送又折回去，模型收到的是改过的文本。发出去的消息保留这个片，下面挂一行 **Pasted text #N**，点它可以打开；在空的输入框上按 `Ctrl+P`，可以打开或关闭所有已发送的粘贴。`Cmd+V` / `Ctrl+V` 依次尝试三件事：普通文本粘贴；OSC52 或原生剪贴板读取；剪贴板或粘贴的内容解析出来是图片时，作为图片附上。

**`Ctrl+R` 只管预览。** 它在 dock 的默认预览和单行摘要之间切换，不打开监控，也不移动输入框的焦点。`F7` 那个别名在 macOS 上如果终端不转发，直接用 `Ctrl+R`。

另外两个小项：`/terminal-setup` 给本地的 VS Code、Cursor、Windsurf 装终端按键绑定，为的是 macOS 上 `Cmd+Enter` 和撤销重做的一致性；斜杠命令的自动补全是一个带描述的浮动面板，不是内联下拉。

队列语义要看清。TUI 默认 `display.busy_input_mode: queue`：agent 忙时你打的字立刻提交给 gateway，由 gateway 的持久化会话队列排在当前回合之后。所以这条消息能扛过 gateway 崩溃或重启，并且出现在每个连到该会话的客户端的 `queued (N)` 面板里，桌面应用看到的是同一份列表。

## 3. 桌面应用与 Webapp

桌面应用是围绕同一个 agent 的原生应用：同一份配置、同一批 API key、同一批会话、技能和记忆。它不是另一个产品。支持 macOS（Apple Silicon）、Windows 和 Linux，已经装了 Hermes 就 `hermes desktop`。

**Webapp 不是 Web Dashboard。** gateway 可以把桌面工作区原样提供给浏览器：会话、profile、Messaging、Artifacts、定时任务、主机文件树、Git review、预览和终端栏。

```bash
hermes config set webapp.enabled true
hermes gateway restart
hermes webapp            # 在 http://127.0.0.1:9120 提供，并打开一次性登录链接
hermes webapp --status   # gateway 现在能不能提供 Webapp
```

登录机制要理解，否则会以为「打不开是坏了」。链接只能用一次，且 60 秒内有效。浏览器用它换来一个登录态，保存在那个标签页里，刷新和 gateway 重启都不掉。新开标签页或直接敲裸 URL，只看到操作说明，再跑一次 `hermes webapp`。

`hermes webapp` 这一条命令做三件事：bundle 过期就重新构建，gateway 没在跑就把它启动起来，然后打开一个一次性登录链接。

这套设计要解决的问题是：一次性链接就是一次性的登录凭据，而凭据一旦留在命令输出、浏览器历史或者日志里，就不再一次性。所以官方在每个平台上各加了一道「链接确实到了本人手里」的检查：

- Linux：gateway 检查浏览器的连接属于你的 OS 用户。
- Windows：链接只出现在浏览器启动器的命令行里，其它标准用户读不到。
- macOS、BSD 和 illumos：上面两条都不成立，所以命令把链接写进一个只有你的 OS 用户能读的页面（在 gateway home 的 `webapp` 文件夹里），再打开这个页面，启动器只看得到页面的路径。

由此带来两个操作上的分支。macOS 上浏览器可能开在一个你看不见的地方（SSH 连进来的时候，或者 Mac 自己的屏幕上），没看到就用 `hermes webapp --no-open` 直接拿链接。在打不开浏览器的地方（`--no-open`、BSD 和 illumos 上的 SSH 会话）以及 WSL 上（Windows 的浏览器通过 WSL 的中继访问 gateway），命令会把一次性链接打印出来让你自己打开。链接在被用掉之前能以你的身份登录浏览器，别外传。

**新窗口和登出。** **New Window**、profile 窗口和会话弹出窗口会用各自的一次性链接把登录态交接过去。`hermes webapp --sign-out` 一次登出所有标签页：它们的连接全部关闭（Bot Desktop 查看器也算），每个页面改成显示登录说明。在登录门后面，它还会登出所有用 dashboard 账号登录的浏览器。自己登录过 gateway 的原生 Hermes 应用不受影响。具名 profile 用 `hermes -p work webapp`；默认 gateway 服务的 profile 共用它的 Webapp，独立 profile 自己的 gateway 在配置打开时服务自己的 Webapp。

**`--status` 会在什么时候说「不能」。** `hermes webapp --status` 显示 gateway 现在能不能提供 Webapp。不能的时候，gateway 照常服务原生客户端，状态里写原因，一共三种：端口被占；要求登录但没配登录 provider；Hermes home 里的浏览器登录文件 `webapp/session-token` 读不了也写不了。gateway 在启动时读这些设置，所以修好原因之后要 `hermes gateway restart`。端口被占的那种情况还有后续：gateway 会换掉 Webapp 的登录态，已经打开的标签页要再跑一次 `hermes webapp`。bundle 还没构建时状态也会直说，`hermes webapp` 负责构建，跑着的 gateway 不用重启就能提供。

要远程访问，先过三关：

1. **地址。** `webapp.host` 设成 `0.0.0.0` 或本机某个 IP。一旦不是回环地址，gateway 就强制要求 Dashboard 登录门：可信局域网用用户名密码，面向公网用 OAuth 或 OIDC。反代在同一台机器上时保持回环 host，改设 `webapp.public_url`。
2. **HTTPS。** 非回环的纯 HTTP 地址上，浏览器会关掉 bot screen 查看器、麦克风、读剪贴板和系统通知；`http://localhost` 和 `http://127.0.0.1` 算安全上下文。要保住这些功能，走 HTTPS 或 SSH 隧道。
3. **权限。** 已登录的 Webapp 用户能以运行 Hermes 的 OS 账号执行任意命令、触及该账号的凭据。优先 SSH 隧道、Tailscale 或其它可信 VPN。

浏览器上传的文件单文件上限 16 MiB。gateway 接管会话之前写的聊天，浏览器里能看不能续，先在主机上跑一次 `hermes sessions adopt`。

**浏览器里的几个边界。** 都来自「这是浏览器」这个前提，原生应用里没有：

- 浏览器选的文件、粘贴或拖进来的图片，先暂存在当前 profile 下，再进入正常的附件流程。主机文件通过浏览器的下载管理器下载；受支持的音频和视频按服务器的文件访问规则内联播放。
- 跨域 URL 的 **Save Image** 需要 CORS，上限 25 MiB，时限 30 秒。
- 网站链接在单独的标签页打开。显式的 URL 预览用的是一个不能弹窗的沙箱 iframe，所以拒绝被嵌入的站点要点 **Open in browser**。
- 全局快捷键、置顶浮层、OS 窗口检查、外部终端启动和更新器，这些只在原生应用里有的功能留在 Electron 里。

**为什么老会话「能看不能续」。** 会话现在归 gateway 所有，浏览器里的续写是往 gateway 的会话队列里提交。gateway 接管之前写的聊天不在它的管辖里，所以要认领一次。两种认领方式：在主机上跑一次 `hermes sessions adopt`（别的 profile 用 `hermes -p <profile> sessions adopt`），或者在原生的 Desktop、TUI、CLI 里把那个会话打开一次。手机应用通过 dashboard 登录、以自己的标签（`mobile`、`ios`）发起的聊天也算在内，认领之后像 Desktop 的聊天一样续。由另一个 WebUI 进程用自己的 agent 写的行，以及老的 cron、子 agent 运行，仍然是只读。

## 4. Web Dashboard：机器级的管理面

`hermes dashboard` 启动并打开 `http://127.0.0.1:9119`，不改编 YAML、不敲 CLI 就能改配置、管 API key、看会话。

Dashboard 完全跑在你自己的机器上，没有数据离开 localhost。下面这张表是启动参数，只管「服务起在哪、管谁」，不管认证：公开绑定一律要认证 provider，表里没有、也不可能有关掉它的开关。

```bash
hermes dashboard --port 8080      # 换端口
hermes dashboard --host 0.0.0.0   # 绑到所有网卡，共享网络上要小心
hermes dashboard --no-open        # 起服务，不自动打开浏览器
```

`--no-open` 表里没列：只起服务、不自动打开浏览器，远程机器上没桌面时用。

| 参数 | 默认值 | 说明 |
|---|---|---|
| `--port` | `9119` | Web 服务端口 |
| `--host` | `127.0.0.1` | 绑定地址 |
| `--insecure` | 关 | 已废弃、空操作。公开绑定一律要求认证 provider（密码或 OAuth） |
| `--isolated` | 关 | 从具名 profile 启动时，跑该 profile 专用的服务 |

Dashboard 是机器级的管理面：一个服务管这台机器上的所有 profile。侧栏的 profile 切换器决定管理页面读写哪个 profile，Config、API Keys、Skills、MCP、Models 和 Chat 标签都跟着走，选择存在 URL 里（`?profile=<name>`），深链接刷新后仍在。

`--isolated` 只是路由上的便利，不是租户隔离。同一个 OS 用户下的每个 profile 都能读到其它 profile 的文件，agent 自己的终端、文件工具都碰得到 `~/.hermes/profiles/*` 下的兄弟 profile。要把数据真正分开，给每个租户用独立的 OS 用户或独立容器。

**为什么它只是路由上的便利。** 隔离的单位是 OS 用户，不是 profile。同一个 OS 用户下的每个 profile 都能读到其它 profile 的文件；在专用服务器上，带 profile 选择器的路由、`/api/fs/*`，以及 agent 自己的终端和文件工具，都还够得到 `~/.hermes/profiles/*` 下的兄弟 profile。给每个 profile 的服务器配不同的认证，也改变不了这一点，因为越过它的不是 HTTP 请求，是同一个用户的文件权限。

**切换器管什么、不管什么。** 侧栏的 profile 切换器有多于一个 profile 时才出现。Config、API Keys、Skills、MCP、Models 和 Chat 标签都跟着它走；选中的不是 dashboard 自己的 profile 时，页面有一条琥珀色横幅写着当前管理的 profile 名，写入目标永远不含糊。Hub 动作（技能的安装、更新、卸载，MCP 安装，工具集设置）用的是目标 profile 自己的 secret 作用域，也就是它的 `.env` 和配置里的 secret 来源，不是 dashboard 进程的环境；从机器级 dashboard 对 `default` profile 做的操作也一样。

不跟着切换器走的，是本来就不属于「管理页面」的三样：gateway 进程（用 `hermes -p <name> gateway …` 管）、每个 profile 自己的会话数据库、cron 调度器。Cron 页本来就跨 profile 聚合，有自己的筛选器。

**Chat 标签怎么跟着走。** 限定到某个 profile 的聊天，会用该 profile 的 `HERMES_HOME` 起一个 PTY 子进程，对话于是带着那个 profile 的模型、技能、记忆和会话历史。切换 profile 会开一个全新的终端会话。

**fallback 作用域。** 从 profile 别名启动（`worker dashboard`）会路由到机器级 dashboard，而不是再起一个服务：已经在跑就打开浏览器并带上 `?profile=worker`；没在跑就启动机器级 dashboard 并预选 `worker`。这样启动的 dashboard 在整个服务生命周期里都把 `worker` 当作 fallback 作用域：省略 `?profile=` 的深链接（比如 `/chat?resume=<id>`）也在 `worker` 下打开，内嵌聊天看到的就是该 profile 的 MCP server、模型和技能。URL 里显式的 `?profile=` 永远优先。所以把深链接发给别人时带上 `?profile=`，否则对方落在哪个 profile，取决于他的 dashboard 是怎么启动的。

**依赖。** FastAPI、Uvicorn 和平台的 PTY 助手是 Hermes 的核心依赖；`web` extra 给 HTTP 栈加了精确约束，`pty` extra 是空的，因为它的依赖已经是核心。标准的 PM 安装通过 `all` 带上了 `web`。依赖坏了，跑 `hermes pm repair` 再重启。缺依赖时直接跑 `hermes dashboard`，它会告诉你装什么；前端没构建过的话，首次启动时用 Hermes 自己准备的 Node 和 pnpm 自动构建。Chat 标签在每次启动里都有，是把 TUI 跑在 PTY/WebSocket 上的内嵌聊天面板，不需要额外的参数。这也就是第 1.2 节说的「Dashboard 内嵌 PTY 桥」。

状态页每 5 秒刷新，显示 agent 版本、gateway 状态、最近 5 分钟的活跃会话数和最近 20 个会话。主机资源吃紧时顶部出横幅：内存可用量低于 128 MiB 或 15% 为 elevated，低于 64 MiB 或 5% 为 critical，由 gateway 每 30 秒的心跳采样；磁盘看 `~/.hermes` 所在卷，剩余低于 512 MB 为 elevated，低于 256 MB 为 critical。8 GB 的机器上 15% 是 1.2 GB，百分比规则远早于 128 MiB 触发；512 MB 的小容器里则是绝对值规则先触发。

横幅一共三类，上面是其中两类。第三类是「你的 agent 意外重启了，很可能是内存用完」：生命周期账本记录到上一次启动有一次不干净的退出，而且当时处在内存压力之下，判定为疑似的 OOM 击杀。

同一时间只显示最严重的一条，顺序是：磁盘 critical、内存 critical、OOM 重启、磁盘 elevated、内存 elevated。关闭一条横幅的作用域是当前这次 gateway 启动：关掉之后下一条活跃的警告会浮上来，gateway 重启或者级别升级（elevated 到 critical）会重新打开它。心跳过期时什么都不显示，而不是弹一条假警报。横幅和状态页共用同一次状态轮询，不多发请求。

状态页的四块里，「gateway 状态」包括在跑还是停了、PID、连着的平台及各自的状态；「最近 20 个会话」每条带模型、消息数、token 用量和一段对话预览。

## 5. 插件系统：类型、hooks、middleware 与公开 API

插件系统用来加自定义工具、hook 和集成，不动核心代码。给自己、团队或单个项目加工具，走这条路；开发者指南里的 Adding Tools 是给 `tools/` 和 `toolsets.py` 里的内置核心工具用的。

### 5.1 怎么建一个插件

一个目录放进 `~/.hermes/plugins/`，带 `plugin.yaml` 和 Python 代码。官方的最小示例加一个 `hello_world` 工具，再用 hook 记录每次工具调用：

```yaml
# ~/.hermes/plugins/hello-world/plugin.yaml
name: hello-world
version: "1.0"
description: A minimal example plugin
provides_tools:
  - hello_world
provides_hooks:
  - post_tool_call
```

```python
# ~/.hermes/plugins/hello-world/__init__.py
import json

def register(ctx):
    schema = {
        "name": "hello_world",
        "description": "Returns a friendly greeting for the given name.",
        "parameters": {
            "type": "object",
            "properties": {"name": {"type": "string", "description": "Name to greet"}},
            "required": ["name"],
        },
    }
    def handle_hello(params, **kwargs):
        return json.dumps({"success": True, "greeting": f"Hello, {params.get('name', 'World')}!"})

    ctx.register_tool(name="hello_world", toolset="hello_world", schema=schema, handler=handle_hello)
    ctx.register_hook("post_tool_call", lambda tool_name, **kw: print(f"[hello-world] {tool_name}"))
```

重启 Hermes，模型就能调用 `hello_world`。模型看的工具描述写在 `schema["description"]` 里，只写一次。

**这个示例怎么读。** 两份文件各管一头。`plugin.yaml` 是清单：`name` 是插件名，`provides_tools` 和 `provides_hooks` 声明它带来什么。`__init__.py` 里的 `register(ctx)` 是插件和 Hermes 之间的全部接缝：Hermes 加载插件时调用它，把 `ctx` 交进来，插件在函数体里用 `ctx.register_tool(...)` 把 schema 接到 handler 上，用 `ctx.register_hook(...)` 把回调挂到事件上。

`register_tool` 的四个参数里，`schema` 是模型看到的，`handler` 是调用时真正执行的。按官方的目录布局，这两样可以分开放：`schemas.py` 放工具 schema，`tools.py` 放 handler。

handler 的签名写成 `(params, **kwargs)`，第一个参数是模型给的参数字典，返回一个字符串交回给模型。hook 那一行，官方完整版的签名是 `on_tool_call(tool_name, args, result, **kwargs)`，工具的参数和结果都拿得到。

**「只写一次」的原因。** `ctx.register_tool(description=...)` 是 `ToolEntry` 注册表里的元数据，和模型看的描述是两处。省略它时默认取 schema 的描述；但 schema 里没有 `description` 时，Hermes 不会把它拷回去。两处都给，模型看的是 schema 里的那个。所以要么只在 schema 里写，要么两边保持同步。

**别把插件放在项目目录里。** gateway 不加载项目本地插件。设了 `HERMES_ENABLE_PROJECT_PLUGINS=true` 再在带 `./.hermes/plugins/` 的目录里开会话，没有任何效果，只会有一条警告写进 `gateway.log`。要用的插件装进 `~/.hermes/plugins/`，再 `hermes plugins enable <name>`。

**为什么做不了，而不是还没做。** 原因就是第 0 节的那句话：每个会话（`hermes`、`hermes --tui`、桌面应用、消息平台和 cron）都跑在同一个 gateway 里，插件对整个进程只发现一次，并且永远不会从你开会话的那个目录去发现。「项目本地插件」要的是「按目录切换插件集」，这和「一个进程、发现一次」直接冲突。`HERMES_ENABLE_PROJECT_PLUGINS=true` 留下的效果只有一个：在网关所在机器上、带着这个变量的 CLI 或 TUI 会话，如果启动目录的 `./.hermes/plugins/` 里有插件，会话开始时显示一条警告，同一行写进 `gateway.log`。

所以「只给自己、团队或单个项目用的工具」照样走插件这条路，官方说这通常就是对的那条路；区别只在装到哪里：用户目录加启用，而不是项目目录。

### 5.2 公开 API 与四套 hook

这张表按「往 Hermes 的哪个扩展点里挂东西」来读，每一行的 `ctx.*` 都在插件的 `register(ctx)` 函数体里调用。前三行是加东西给模型和用户用：工具、hook、命令。中间几行是插件和会话打交道的方式：在命令里调工具、往会话里注入消息、随插件带一个技能、占一个 gateway 平台。最后三行是替换某个后端：记忆、模型 provider、借用宿主的模型做一次性调用。读的时候先问自己要挂的是哪一类，再去那一类里找写法。

| 能力 | 写法 |
|---|---|
| 加工具 | `ctx.register_tool(name=..., toolset=..., schema=..., handler=...)` |
| 加 hook | `ctx.register_hook("post_tool_call", callback)` |
| 加斜杠命令、CLI 命令 | `ctx.register_command(name, handler, description)`，CLI 和 gateway 会话里都有 `/name`；`ctx.register_cli_command(name, help, setup_fn, handler_fn)` |
| 在命令里调工具 | `ctx.dispatch_tool(name, args)`，自动接上父 agent 上下文 |
| 注入消息 | `ctx.inject_message(content, role="user", session_key=...)` |
| 捆绑技能 | `ctx.register_skill(name, path)`，命名空间是 `plugin:skill`；依赖的环境变量在 `plugin.yaml` 里写 `requires_env: [API_KEY]` |
| 注册 gateway 平台 | `ctx.register_platform(name, label, adapter_factory, check_fn, ...)` |
| 记忆后端 | 在 `plugins/memory/<name>/__init__.py` 里继承 `MemoryProvider` |
| 模型 provider | 在 `plugins/model-providers/<name>/__init__.py` 里 `register_provider(ProviderProfile(...))` |
| 借用宿主的模型 | `ctx.llm.complete(...)` 或 `ctx.llm.complete_structured(...)`，后者可带 JSON schema 校验 |

此外还能用 `ctx.register_terminal_environment_provider` 这类方法注册图像、视频、委派、上下文压缩、终端执行环境、computer-use 等各类后端，用 `ctx.post_message(text)` 发可编辑的状态消息，用 `ctx.call_mcp(server, tool, arguments, timeout=30)` 调 MCP 工具。`ctx.call_mcp` 在官方表里标的是「受能力门控」（capability-gated）。

官方表里还有几项上面没展开：发状态消息的完整写法是 `handle = ctx.post_message(text)`，之后 `handle.edit(text)` 改它；数据文件用 `Path(__file__).parent / "data" / "file.yaml"` 随插件带；用 `[project.entry-points."hermes_agent.plugins"]` 通过 pip 分发。后端类注册的完整名单是 `ctx.register_image_gen_provider(provider)`、`ctx.register_video_gen_provider(provider)`、`ctx.register_delegation_provider(provider)`（每个 `delegate_task` 子 agent 怎么路由）、`ctx.register_context_engine(engine)`、`ctx.register_terminal_environment_provider(provider)`、`ctx.register_computer_use_provider(provider)`（由 `computer_use.backend` 选用）、`ctx.register_approval_transport(name, present_fn)`（人工审批提示走哪条路）。记忆后端和模型 provider 用的是另外的发现系统。

斜杠命令的 handler 跑在 gateway 进程里，这一条最容易踩。守三条规矩：返回文本，别 `print()`，打印的输出进了 gateway 的 stdout；读会话工作目录用 `agent.runtime_cwd.resolve_agent_cwd()`，别用 `os.getcwd()`；要调用方会话的信息，就在 handler 的关键字参数里声明 `session_id`、`session_key`、`platform` 或 `source`，Hermes 会传进来。

Hermes 有四套 hook 机制，注册方式和运行位置都不同：

| 系统 | 注册方式 | 运行在 | 用途 |
|---|---|---|---|
| Gateway hooks | `~/.hermes/hooks/` 下的 `HOOK.yaml` 加 `handler.py` | 只在 gateway | 日志、告警、webhook |
| 插件 hooks | 插件里的 `ctx.register_hook()` | CLI 加 gateway | 工具拦截、指标、护栏 |
| Shell hooks | profile `config.yaml` 里的 `hooks:` 块，指向 shell 脚本 | CLI、gateway、桌面、TUI、Dashboard 聊天 | 阻断、自动格式化、注入上下文 |
| 出站 webhook | `~/.hermes/config.yaml` 里的 `hooks.outbound:` 列表 | CLI 加 gateway | 把签名过的生命周期事件推给外部 HTTP 端点 |

Gateway hook 的信任模型叫「放进去就是同意」。目录没有启用清单，`plugins.enabled` 对它不生效。`handler.py` 在进程内导入，以 gateway 进程的身份运行，没有沙箱，没有首次使用确认，`HERMES_SAFE_MODE` 也不会跳过这个加载器。CLI、TUI、桌面应用和 cron 从不加载它。放进去之前先读一遍代码。handler 必须叫 `handle`，接收 `event_type` 和 `context`，可订阅 `gateway:startup`、`session:start`、`session:reset`、`session:compress`、`agent:start`、`agent:step`、`agent:end` 等，以及通配的 `command:*`。

### 5.3 Middleware：会动手的那一半

hook 报告发生了什么，middleware 改变将要发生什么。注册同样在 `register(ctx)` 里：

| 种类 | 收到的载荷 | 返回 | 用途 |
|---|---|---|---|
| `llm_request` | `request`、`original_request` | `{"request": {...}}` | 在 provider 执行前替换 provider 参数 |
| `tool_request` | `tool_name`、`args`、`original_args` | `{"args": {...}}` | 在 hook、护栏、审批和执行之前替换工具参数 |
| `llm_execution` | `request`、`next_call` | 任意 provider 响应 | 包住或替换真正的 provider 调用 |
| `tool_execution` | `tool_name`、`args`、`next_call` | 任意工具结果 | 包住或替换真正的工具调用 |

执行顺序决定了你的改动会被谁看到。一次工具调用：解析模型给的参数，过 `tool_request`，走执行前检查（工具可用性、阻断指令、护栏、审批），经 `tool_execution` 执行，发出 `post_tool_call`，最后过 `transform_tool_result`。`tool_request` 在审批检查之前运行，你改写过的路径、命令或 URL，就是下游策略评估的那个值。

Middleware 失败是 fail-open 的：记一条警告，继续走下一个，所以「middleware 好像没生效」先去日志里找这条 WARNING。它只对已启用的插件生效。

### 5.4 插件目录

`hermes plugins install <name>` 从人工审过的目录里安装，检出的是被审过的那个精确 commit，不是分支头。层级分 `official`、`verified`、`community` 三种，准入 CI 跑安全扫描；被撤下的插件进 `plugin-catalog/removed.yaml`，安装器拒绝安装。

装了不等于启用，要 `hermes plugins enable <name>` 才加载。目录评审是时点评审，不是安全审计；要给凭据的插件，代码自己读一遍。

## 6. 皮肤与语言包

皮肤管 CLI 的外观：banner 配色、spinner 的表情和动词、响应框标签、品牌文字、工具活动的前缀。personality 改 agent 的语气，skin 改界面的样子，两回事。

```bash
/skin            # 看当前皮肤、列出可用皮肤
/skin ares       # 切到内置皮肤
/skin mytheme    # 切到 ~/.hermes/skins/mytheme.yaml
```

默认皮肤写 `~/.hermes/config.yaml` 的 `display.skin`。内置九种：`default` 金色加可爱风，`ares` 深红加青铜，`mono` 纯灰阶（边框 `#555555`，适合录屏），`slate` 宝蓝色边框 `#4169e1`，`daylight` 和 `warm-lightmode` 给亮色终端用，`poseidon`、`sisyphus`、`charizard` 是海洋、巨石、火焰三个主题；其中 `ares`、`poseidon`、`sisyphus`、`charizard` 会把品牌名换成对应的 Agent。

自定义皮肤放在 `~/.hermes/skins/` 下，缺失的值从 `default` 继承，只写要改的键。键分四组：`colors:` 管全部颜色值，如 `banner_border`（默认 `#CD7F32`）、`ui_error`、`selection_bg`；`spinner:` 管表情、动词和两侧装饰；`branding:` 管 `agent_name`、`prompt_symbol`（默认 `❯`）、`help_header` 等文字；顶层还有 `tool_prefix`（默认 `┊`）、`banner_logo` 和 `customCSS`，后者只注入桌面应用和 Web Dashboard，上限 32 KiB。

TUI 遵循其中的 banner 配色、UI 颜色、prompt、会话显示、补全菜单、选中背景、`tool_prefix` 和 `help_header`。桌面端不同：`default` 在桌面端指桌面默认主题 Nous，不会重绘桌面端；经典金色是独立主题 `classic`，可用 `/skin classic` 切换。

**语言包。** 本文对照的官方页面里没有语言包的独立章节，所以这里不写任何字段名和文件路径，写了就是没核实过的。界面语言的配置请直接查官方文档，以官方为准。

## 7. 当 Python 库用

```bash
git clone https://github.com/NousResearch/hermes-agent.git
cd hermes-agent && source ./activate
python your_app.py      # 在这个激活过的检出里跑你的应用
```

Hermes 不发布可用于 `requirements.txt` 安装的受支持 wheel，只能走源码环境。CLI 用的环境变量这里同样需要：至少设 `OPENROUTER_API_KEY`，走直连 provider 的话设 `OPENAI_API_KEY` 或 `ANTHROPIC_API_KEY`。

```python
from run_agent import AIAgent

agent = AIAgent(model="anthropic/claude-sonnet-4.6", quiet_mode=True)
print(agent.chat("What is the capital of France?"))     # 只返回最终文本

result = agent.run_conversation("Explain quicksort", task_id="my-task-1")
print(result["final_response"], len(result["messages"]))  # messages 可作为 conversation_history 传回下一轮
```

| 参数 | 类型 | 何时用 |
|---|---|---|
| `model` | 字符串 | `provider/model` 形式，如 `anthropic/claude-sonnet-4.6` |
| `quiet_mode` | 布尔 | 嵌入自己的代码时一律设 `True`，否则 CLI 的 spinner 会刷满你的日志 |
| `enabled_toolsets` | 列表 | 要一个最小、锁死的 agent，比如 `["web"]` |
| `disabled_toolsets` | 列表 | 要大部分能力、只禁个别项，比如 `["terminal"]` |
| `skip_memory`、`skip_context_files`、`platform` | 布尔、布尔、字符串 | 每个请求新建 agent 的无状态服务里关掉记忆和上下文文件；`platform` 标记来源平台，如 `platform="discord"` |
| `save_trajectories`、`ephemeral_system_prompt` | 布尔、字符串 | 前者以 ShareGPT 格式把对话追加到 `trajectory_samples.jsonl`；后者设一个不写入轨迹文件的系统提示词 |

这些参数的默认值官方页面没有逐项列出，以官方为准。批量跑用自带的 `batch_runner.py --input prompts.jsonl --output results.jsonl`。自己写批量逻辑的话，每个线程或任务必须新建一个 `AIAgent` 实例，agent 内部状态跨线程共享不安全。

把它挂成 FastAPI 端点时注意：官方示例的路由是 `async def`，里面同步调用 `agent.chat()`。照抄之前改成普通的 `def`，阻塞调用放在 `async def` 里会占住事件循环。

## 8. Bot Screen：无人值守的 bot 与它的桌面

在一台无头的 Linux gateway 主机上，每个 bot 都有自己的一块桌面：一块 Xfce 屏幕，bot 的 `computer_use` 和有头浏览器在上面操作，并实时串流到 Hermes Desktop。它在撞上登录、二次验证、验证码或付款时，你接管，再把控制权交回去。关掉笔记本之后 bot 照常工作，因为屏幕在 gateway 主机上。

如果 gateway 的 `terminal` 跑在沙箱里（`terminal.backend` 为 `docker`、`ssh` 或 `singularity` 这类流式插件后端），屏幕就住在沙箱里面，不会越出你画的边界。后端怎么配见 [执行后端](./08-执行后端.md)。

**先划清安全边界。** 屏幕是工作面，不是安全边界：各个 bot 共享主机的用户账号、文件和网络。RFB socket、X display、浏览器 profile 和控制租约文件都属于 gateway 的 OS 用户，以该用户运行的任何进程都能直接够到它们。租约是工具层面的围栏，不是操作系统层面的。要这种隔离，就把 bot 放到不同主机上。

**要什么。** 主机是 Linux，装了 TigerVNC 的 `Xvnc` 和 Xfce 核心组件，给 bot 启用了 Computer Use。缺组件时不会悄悄安装，Desktop 的 Screen 面板显示 Install on host。官方 Docker 镜像 `nousresearch/hermes-agent` 里 gateway 是非特权用户、没有 `sudo`，要自己以 root 进容器执行它打印的命令：

```bash
hermes computer-use screen status    # 打印确切的安装命令
hermes computer-use screen install   # 直接执行
```

**内存要算。** 官方镜像里的实测：gateway 空闲约 300 MB，Xvnc 加 Xfce 再加约 220 MB，接管时打开的有头 Chromium 加 0.5 到 1 GB，所以一块开着浏览器的屏幕按 1.1 到 1.5 GB 规划。启动前 Hermes 检查空闲内存是否达到 `bot_desktop.min_free_memory_mb`（默认 1536，`0` 关闭检查）；官方的建议是 4 GB 能跑桌面，8 GB 做带浏览器的接管才舒服。没人用的屏幕在 `bot_desktop.idle_stop_minutes`（默认 30）后停止。

## 9. 决策指引

| 你要做的事 | 用这个 | 别用 |
|---|---|---|
| 在编辑器里顺手问 | ACP | 另起一个聊天前端 |
| 给 Open WebUI、LobeChat 换后端 | API server | 自己实现一套协议 |
| 自己写界面，要审批和斜杠命令 | TUI 网关 JSON-RPC | API server |
| 在 Python 服务里嵌 agent | `AIAgent` | 起一个 HTTP 服务再自己调 |
| 只看发生了什么 | hook | middleware |
| 要改写请求或包住执行 | middleware | hook |
| 给自己或团队写工具 | `~/.hermes/plugins/` | 项目目录下的 `./.hermes/plugins/` |

桌面应用、Dashboard、Webapp 共享同一批会话，区别在定位：桌面应用管聊天和配置，Dashboard 是机器级的多 profile 管理面，Webapp 是桌面工作区的浏览器版，强制登录门，远程时建议 HTTPS。

## 10. 踩坑

| 症状 | 原因 | 解法 |
|---|---|---|
| 编辑器里 Hermes 连不上或输出乱码 | stdout 被 ACP 的 JSON-RPC 独占，任何东西往 stdout 打印都会污染协议 | 先跑 `hermes acp --check`；排查会往 stdout 写的插件或 hook |
| 改了 MCP server 配置后，ACP 会话拒绝重新挂载 | 网关只持久化规格指纹，规格或密钥变了就拒绝，而不是悄悄改会话 | 开一个新会话 |
| 项目目录里的插件不加载 | gateway 不加载项目本地插件 | 装进 `~/.hermes/plugins/`，再 `hermes plugins enable <name>` |
| 插件装好了，工具没出现 | 安装不等于启用 | `hermes plugins enable <name>` 后重启 Hermes |
| 插件注册的 `/command` 没有输出 | handler 跑在 gateway 进程里，`print()` 进了 gateway 的 stdout | handler 返回文本；读目录用 `agent.runtime_cwd.resolve_agent_cwd()` |
| middleware 好像没生效 | middleware 是 fail-open 的，签名写错字段时只报一次 WARNING | 到日志里找那条 WARNING；回调用 `**kwargs` 收参 |
| 流式请求「成功」却没有结果 | 流已以 HTTP 200 打开，冲突拒绝在最后一个 chunk 里 | 检查最后一个 chunk 的 `finish_reason` |

## 参考来源

以下官方页面均于 2026-11-24 核实，文档源文件在 [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) 仓库的 `website/docs/` 下：

- [TUI](https://hermes-agent.nousresearch.com/docs/user-guide/tui)、[Hermes Desktop](https://hermes-agent.nousresearch.com/docs/user-guide/desktop)、[Web Dashboard](https://hermes-agent.nousresearch.com/docs/user-guide/features/web-dashboard)
- [ACP Host Integration](https://hermes-agent.nousresearch.com/docs/user-guide/features/acp)、[ACP Internals](https://hermes-agent.nousresearch.com/docs/developer-guide/acp-internals)、[API Server](https://hermes-agent.nousresearch.com/docs/user-guide/features/api-server)、[Programmatic Integration](https://hermes-agent.nousresearch.com/docs/developer-guide/programmatic-integration)
- [Plugins](https://hermes-agent.nousresearch.com/docs/user-guide/features/plugins)、[Plugin Catalog](https://hermes-agent.nousresearch.com/docs/user-guide/features/plugin-catalog)、[Event Hooks](https://hermes-agent.nousresearch.com/docs/user-guide/features/hooks)、[Middleware](https://hermes-agent.nousresearch.com/docs/developer-guide/middleware)
- [Skins & Themes](https://hermes-agent.nousresearch.com/docs/user-guide/features/skins)、[Bot Screen](https://hermes-agent.nousresearch.com/docs/user-guide/features/bot-screen)、[Using Hermes as a Python Library](https://hermes-agent.nousresearch.com/docs/guides/python-library)

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
