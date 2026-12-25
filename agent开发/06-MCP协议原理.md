# 06 MCP 协议原理：把工具接进 Agent 的开放标准

> 对照 MCP 官方文档与规范核实于 2026-11-17，协议版本以 **2026-07-28**（现行最新修订版）口径为主，并标注与 2025 旧版的兼容行为；规范迭代快，以官方为最终权威。
>
> **2026-11-24 复核**：现行修订版仍为 **2026-07-28**（上一版 2025-11-25）。本轮逐页对照规范页（版本协商与兼容矩阵、`server/discover`、Tools / Prompts / Resources、stdio、Streamable HTTP、订阅、缓存、授权安全）重核全文，纠正六处漂移：① 旧版边界是「2025-11-25 及更早」，不是「2025-06-18 及更早」；② 现行版 server 不再向 client 发 JSON-RPC request，elicitation / sampling / roots 改走多轮往返请求；③ Logging 没有被整体弃用，移除的是 `logging/setLevel` 与 `ping`；④ 订阅通知靠 `_meta` 里的 `io.modelcontextprotocol/subscriptionId` 关联；⑤ 清单保鲜靠 `ttlMs` 加通知失效，规范明确说不把 TTL 当轮询间隔；⑥ 传输层鉴权只保留规范里有原文的 OAuth 2.1 要求。SDK 代码与 Inspector 用法沿用 2026-11-17 对官方 build-server 教程的核实结果，本轮资料未含该页。
>
> ← 回 [00-Agent全景总纲](./00-Agent全景总纲.md) | 在 Claude Code 里**配置** MCP（不写代码）见 [claude-code/06-MCP](../claude-code/06-MCP.md)——那篇是使用视角，本篇是协议视角：造 Agent 的人需要知道线上跑的是什么。

## 这一篇解决什么问题

[01 最小可用 Agent](./01-最小可用Agent.md) 里你把工具函数硬编码进了循环；[02 ReAct](./02-ReAct循环与工具编排.md) 里工具清单是写死的。但真实世界是：今天接数据库、明天接飞书、后天接一套内部系统——每个都手写一遍接入层？MCP（Model Context Protocol）解决的就是这个：**一份开放协议，让任何 Agent（协议里叫 host/client）能接任何工具服务（server）**。读完你能回答：

1. MCP 在协议层到底定义了什么（消息、版本发现、原语、传输）；
2. 2026-07-28 版的无状态重构改了什么、旧教程里的 `initialize` 握手还能不能用、新旧两端相遇会发生什么；
3. 怎么用官方 SDK 把一个工具暴露成 MCP server，以及怎么在你的 Agent 里接一个 MCP client；
4. 哪些旧特性已被弃用或移除——用旧教程照抄会踩哪些坑。

读之前记一条：规范里的 **MUST / MUST NOT / SHOULD / MAY** 是 BCP 14（RFC 2119、RFC 8174）定义的关键词，本篇照搬、不降级。MUST 是硬要求，SHOULD 是「没有明确理由就照做」，MAY 是纯可选。规范的权威定义是仓库里的 `schema/2026-07-28/schema.ts` 这份 TypeScript schema，文档页是它的解说。

## 一、为什么需要 MCP：M×N 集成问题

没有协议时，M 个 AI 应用 × N 个外部系统 = M×N 套私有集成代码，每套都要处理连接、描述能力、序列化、错误处理。MCP 把它变成 M+N：应用实现一次 client，系统实现一次 server，两边按同一份协议说话。官方的类比是「AI 应用的 USB-C 口」——接口标准化之后，生态按组合数增长。

三个角色分清楚（后面全部用这套称呼）：

| 角色 | 是什么 | 例子 |
|---|---|---|
| **Host** | AI 应用本体，发起连接，管理一到多个 client | Claude Code、Claude Desktop、VS Code、你自己写的 Agent |
| **Client** | host 内部为**每个 server** 维护的连接器 | host 连 3 个 server 就有 3 个 client |
| **Server** | 提供上下文与能力的服务程序 | 文件系统 server、Sentry server、你自己写的数据库 server |

server 在哪跑不决定它的角色：stdio 传输的「本地 server」是 host 拉起的子进程（一个 server 通常只伺候一个 client），Streamable HTTP 的「远程 server」是独立进程，可以伺候很多 client。

顺带一句来历：规范自己写明沿用了 LSP 的思路（Language Server Protocol）。LSP 把「给每种编辑器加每门语言」的 M×N 问题变成 M+N，MCP 把「给每个 AI 应用接每类工具与数据」做成了同样的形状。

## 二、协议分两层：数据层 + 传输层

- **数据层**：基于 JSON-RPC 2.0 的消息协议——每请求自带的版本与能力、三大原语、通知、缓存提示。本篇三到六节。
- **传输层**：消息怎么送到对面——stdio 或 Streamable HTTP，含消息成帧、取消、关闭与鉴权。本篇第七节。

两层解耦：同一套 JSON-RPC 消息，跑在任何传输上形状不变；差别只在元数据放哪（stdio 全在消息体，HTTP 另有一层头）。

## 三、数据层：JSON-RPC 2.0 的三种消息

MCP 的每条消息都是标准 JSON-RPC 2.0，只有三种形状。下面第一条是现行版 `tools/list` 的完整写法（`_meta` 的每个键见 4.1）。后文为了不淹没重点，示例一律省略 `_meta`——规范页也是这么做的，但它每个示例旁都提醒了一句：**每个请求 MUST 带上必需的 `_meta` 字段**。

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/list",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": { "name": "my-agent", "version": "1.0.0" },
      "io.modelcontextprotocol/clientCapabilities": {}
    }
  }
}
```

```jsonc
// ① Response：result 与 error 二选一，靠 id 对回请求
{ "jsonrpc": "2.0", "id": 1, "result": { "resultType": "complete", "…": "各方法自己的结果字段" } }
{ "jsonrpc": "2.0", "id": 1, "error": { "code": -32601, "message": "Method not found" } }

// ② Notification：没有 id，不等回包
{ "jsonrpc": "2.0", "method": "notifications/tools/list_changed" }
```

| 形状 | 标志 | 谁等谁 |
|---|---|---|
| Request | 有 `id` | 发送方等同一 `id` 的 Response |
| Response | `result` 或 `error` 二选一 | 回应某个 Request。现行版所有 `result` 都带 `resultType`：`"complete"` 是普通结果，`"input_required"` 是「还需要你补输入」的中间结果（见 5.4） |
| Notification | **没有 `id`** | 单向，收方不回包 |

四个细节：

- **`resultType` 是必填的**。遇到早期协议 server 省略这个字段，client MUST 按 `"complete"` 处理——别把它当非法响应。
- **request 只能 client → server**。现行版里 server 不能向 client 发 JSON-RPC request：stdio 上 server MUST NOT 往 stdout 写 request，HTTP 上 server MUST NOT 在流上发独立 request。「双向」在现行版的含义是：响应流里可以带通知、`result` 里可以带「反向要输入」的请求（MRTR），而不是两个方向都能发 request。2025-03-26 到 2025-11-25 之间的 Streamable HTTP 允许 server 在 SSE 流上发这类请求，这是新旧版最容易混淆的一处。
- **错误码分段**。JSON-RPC 标准码照用（`-32601` 方法不存在、`-32602` 参数非法、`-32700` 解析错误）。`-32000` 到 `-32019` 留给实现自定义（现有 SDK 的用法被保留），`-32020` 到 `-32099` 保留给 MCP 规范自己：`HeaderMismatch` 是 `-32020`，`MissingRequiredClientCapability` 是 `-32021`，`UnsupportedProtocolVersion` 是 `-32022`。
- **资源找不到改报 `-32602`**。旧版用 `-32002`，2026-07-28 起对齐 JSON-RPC 的 Invalid Params；按旧错误码写分支的 client 要改。

## 四、版本与能力：从「握手」到「每请求自带」

这是 2026 年读 MCP 教程最容易翻车的地方——**2026-07-28 版把协议从「有状态握手」重构成了「无状态、每请求自带」**。两代都讲，先讲新的。

### 4.1 现行版（2026-07-28）：无状态，`_meta` 每请求自带

现行协议是**无状态**的：没有协商握手，每个请求自带协议版本，server 逐个请求独立接受或拒绝。协议版本、客户端身份、客户端能力都放在 `params._meta` 里：

| `_meta` 键 | 谁写 | 级别 | 含义 |
|---|---|---|---|
| `io.modelcontextprotocol/protocolVersion` | client | 每个请求必带 | 本请求使用的协议版本。HTTP 上同时由 `MCP-Protocol-Version` 头携带 |
| `io.modelcontextprotocol/clientCapabilities` | client | 每个请求必带 | 本请求声明的客户端能力，如 `elicitation`、`roots`、`sampling`、`extensions` |
| `io.modelcontextprotocol/clientInfo` | client | SHOULD 每请求带 | 客户端身份 `{ name, version }` |
| `io.modelcontextprotocol/serverInfo` | server | SHOULD 写进每个 result 的 `_meta` | 服务端身份 `{ name, version }`；自报，协议不校验 |
| `io.modelcontextprotocol/logLevel` | client | 可选 | 本请求想要的日志级别。没带，server 就 MUST NOT 为这个请求发 `notifications/message` |
| `io.modelcontextprotocol/subscriptionId` | server | 订阅通知必带 | 等于打开该订阅的 `subscriptions/listen` 请求的 JSON-RPC `id` |
| `traceparent` / `tracestate` / `baggage` | 双方 | 约定 | OpenTelemetry trace context 的传播约定，接法见 [11 可观测性与追踪](./11-可观测性与追踪.md) |

无状态带来三个连带后果，写 server 时要遵守：

1. **需要跨调用状态的，用显式 handle**。server 签发一个 handle，client 当普通工具参数传回来。别再把它藏在「连接」里。
2. **列表端点不随连接变化**。`tools/list`、`resources/list`、`prompts/list` 返回的集合 MUST NOT 因连接不同而不同，也不能是同一条连接上其它请求的副作用。它可以随请求携带的授权而变（比如只返回调用方 scope 允许的工具），因为凭据是每请求的输入，不是连接状态。
3. **断线即丢**。HTTP 上响应流断了，在途请求就丢了，client MUST 用新的请求 ID 重发；stdio 上进程意外退出，在途请求同样丢失，client SHOULD 重启进程后重试。

### 4.2 `server/discover`：发现，不是握手

发现机制是 `server/discover` 请求。注意分工：**server MUST 实现**它；**client MAY 调用**——不调也能直接发业务请求，版本对不上再处理错误。请求除标准 `_meta` 外没有别的参数：

```json
{
  "jsonrpc": "2.0",
  "id": "discover-1",
  "method": "server/discover",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": { "name": "ExampleClient", "version": "1.0.0" },
      "io.modelcontextprotocol/clientCapabilities": {}
    }
  }
}
```

响应：

```json
{
  "jsonrpc": "2.0",
  "id": "discover-1",
  "result": {
    "resultType": "complete",
    "supportedVersions": ["2026-07-28"],
    "capabilities": { "tools": {}, "resources": {} },
    "_meta": {
      "io.modelcontextprotocol/serverInfo": { "name": "ExampleServer", "version": "1.0.0" }
    },
    "instructions": "This server provides weather and resource utilities.",
    "ttlMs": 3600000,
    "cacheScope": "public"
  }
}
```

| 字段 | 类型 | 级别 | 含义 |
|---|---|---|---|
| `supportedVersions` | `string[]` | 有 | server 支持的协议版本，后续请求从中选一个 |
| `capabilities` | object | 有 | server 支持的能力：`tools` / `resources` / `prompts` 各自带 `listChanged` 等开关，`extensions` 列扩展（见 5.5） |
| `_meta["io.modelcontextprotocol/serverInfo"]` | `{ name, version }` | SHOULD | server 软件名与版本 |
| `instructions` | `string` | 可选 | 给 LLM 看的自然语言使用说明 |
| `ttlMs` / `cacheScope` | `integer` / `"public"` 或 `"private"` | 有 | 缓存提示，语义见 6.1 |
| `resultType` | `"complete"` | 有 | 现行版 result 的统一字段 |

两种场景值得调它：

- **一次性展示 server 信息**。身份、能力、支持的版本一个请求拿全，不用分别去探 `tools/list`、`prompts/list`、`resources/list`。
- **stdio 上的向后兼容探针**。stdio 没有 HTTP 状态码可以驱动回退，支持两代的 client SHOULD 先发 `server/discover`，规则见 4.5。

规范在这里有一条 NOTE 值得抄下来：`serverInfo` 是 server 自报的，协议不校验，只用于展示、日志、调试。**client 不该拿它改变自己的行为，更不该拿它做安全判断。** 同理，`instructions` 是 server 写给你的模型看的文本——接第三方 server 时，它和工具 `description` 一样属于要审的内容（展开见 [07-Agent 安全](./07-Agent安全.md)）。

### 4.3 版本对不上：`UnsupportedProtocolVersionError`

server 没实现请求的版本（版本号不认识，或者认识但选择不支持）时，MUST 回这个错误，并列出自己支持的版本：

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32022,
    "message": "Unsupported protocol version",
    "data": { "supported": ["2026-07-28", "2025-11-25"], "requested": "1900-01-01" }
  }
}
```

client SHOULD 从 `supported` 里挑一个双方都支持的版本重试；一个都没有，就把错误交给用户。**不要把这个错误当成「对面是旧 server」的信号去回退握手**——它恰恰说明对面是现代 server。

### 4.4 旧版（2025-11-25 及更早）：有状态 + `initialize`

规范把这一代称为 legacy：`2025-11-25` 及更早的版本，靠 `initialize` 握手建立会话。连接建立后 client 必须先发 `initialize` 请求（带 `protocolVersion` / `capabilities` / `clientInfo`），server 回自己的版本与能力，client 再发 `notifications/initialized` 通知，此后整个连接（HTTP 上还有一个 `Mcp-Session-Id`）共享握手时协商出的状态。你见过的大多数 MCP 中文教程写的是这一代。

旧版 client 没有任何「向前兼容」机制。所以只支持现代版的 server 在拒绝 `initialize` 时，SHOULD 在错误里写明自己支持哪些版本——这可能是旧 client 能给用户看的唯一线索。

### 4.5 新旧相遇：兼容矩阵与探针

规范给每一种组合都定了结果：

| client | server | 结果 |
|---|---|---|
| 现代 | 现代 | 通。`server/discover` 可选；版本不匹配回 `UnsupportedProtocolVersionError`，client 换版本重试 |
| 现代 | 旧 | **不通**。旧 server 可能回一个实现自定义的错误、可能不吭声、甚至把「两代都有的方法」（如 `tools/call`）按旧语义处理掉。stdio 上 client SHOULD 先发 `server/discover`，让它确定性地失败，再给用户可操作的报错 |
| 两代都支持 | 现代 | 通。stdio 探针返回 `DiscoverResult`（或 `UnsupportedProtocolVersionError`）；HTTP 上第一个现代请求要么成功、要么回现代错误。client 保持现代 |
| 两代都支持 | 旧 | 通。stdio：探针返回非现代错误或超时，client 回退到 `initialize`。HTTP：现代请求得到 `4xx` 且响应体里没有可识别的现代错误，client 回退到 `initialize`（还可能进一步退到已弃用的 HTTP+SSE 传输） |
| 旧 | 现代 | **不通**。stdio：server 用 JSON-RPC 错误拒绝 `initialize`（`initialize` 是未知方法，请求还缺必需的 `_meta`），具体错误码由实现定。HTTP：缺必需的请求头，按 server 校验规则回 `400 Bad Request`（走已弃用 HTTP+SSE 的 client 则在开头的 `GET` 上失败） |
| 旧 | 两代都支持 | 通。server 应答 `initialize`，按协商出的旧版本伺候 |
| 旧 | 旧 | 按旧版本正常工作 |

三条实现规则：

- **探针看「是不是可识别的现代错误」，不看具体错误码**。stdio 上发 `server/discover` 有三种结果：拿到 `DiscoverResult` → 现代 server，从 `supportedVersions` 选版本继续；拿到可识别的现代错误（如 `UnsupportedProtocolVersionError`）→ 现代 server 但不支持你要的版本，用它 `supported` 里的版本，**不要**回退；其它任何错误或超时 → 旧 server，回退 `initialize`。回退逻辑 MUST NOT 绑死某一个错误码——旧 server 对 `initialize` 之前的未知请求回什么是实现自定义的，常见 `-32601` 或 `-32602`，也可能根本不回。
- **「代」是 server 的属性，不是单个请求的属性**。client SHOULD 在 server 进程（stdio）或源站（HTTP）的生命周期内缓存判定结果，MAY 跨重启持久化，缓存假设后来失效就重新探。
- **两代都支持的 server 按 client 怎么开场来选行为**。请求带现代 `_meta`，就按本修订版无状态地伺候；来的是 `initialize`，就按协商出的旧版本伺候（stdio 限定在该进程，HTTP 限定在该会话）。同一个端点或进程 MAY 同时伺候两代。

只支持现代版的 client 本来不需要探针，但规范仍 RECOMMENDED 探一下：有些旧 server 不校验请求是否在 `initialize` 之后到达，会把 `tools/call` 这类「两代语义不同」的方法直接按旧语义执行。探针换来的是一个确定的失败。

### 4.6 弃用与移除清单

用旧教程照抄之前先对这张表。左列是**弃用**（规范页标了 Deprecated：按特性生命周期政策，至少保留到本修订版发布满十二个月才可能被移除；新实现 SHOULD NOT 采用）；右列是 2026-07-28 已经**移除**的：

| 已弃用 | 官方替代 | 已移除 | 替代 |
|---|---|---|---|
| Roots（client 告诉 server 可操作的目录范围） | 目录/文件走工具参数、资源 URI 或 server 配置 | `initialize` / `notifications/initialized` 握手、协议级会话、`Mcp-Session-Id` 头 | 每请求 `_meta`；跨调用状态用显式 handle |
| Sampling（server 反向请求 client 的模型做补全） | server 直接对接 LLM provider API。Sampling 的 `includeContext` 取值 `"thisServer"` / `"allServers"` 另行弃用，直接省略（默认 `"none"`） | server 发起的 `roots/list`、`sampling/createMessage`、`elicitation/create` 请求 | MRTR：返回 `InputRequiredResult`，client 重发原请求 |
| Dynamic Client Registration | 替代方案以官方授权规范为准 | `resources/subscribe` / `resources/unsubscribe`、HTTP GET 端点 | `subscriptions/listen` |
| HTTP+SSE 传输（2024-11-05 版引入） | Streamable HTTP（2025-03-26 版引入） | `ping`、`logging/setLevel`、`notifications/roots/list_changed` | 日志级别走 `_meta` 的 `io.modelcontextprotocol/logLevel`；stdio server 写 `stderr` |
| | | SSE 续传（`Last-Event-ID` 头与 SSE event ID） | 断流即丢，用新请求 ID 重发 |
| | | `notifications/elicitation/complete` 与 URL 模式 elicitation 的 `elicitationId` | 重发原请求获知结果；要跨重试关联就自己把标识写进 `requestState` |
| | | 阻塞式的 `tasks/result`、`tasks/list` | Tasks 扩展：`tasks/get` 轮询、`tasks/update` 送输入 |

本文上一版把 Logging 列进了弃用清单，这里更正：**Logging 特性没有被整体弃用，变的是机制**。`logging/setLevel` 被移除，日志级别改为每请求用 `io.modelcontextprotocol/logLevel` 指定；`notifications/message` 仍然存在，但只走所属请求的响应流，而且只对带了 `logLevel` 的请求发。

## 五、三大原语：server 能给出什么

规范把控制权分得很清楚：

| 原语 | 控制方 | 一句话 | 发现 / 使用 | 例子 |
|---|---|---|---|---|
| **Tools** | 模型控制（model-controlled） | 可执行的函数，模型自主调用 | `tools/list` → `tools/call` | API POST 请求、写文件 |
| **Resources** | 应用控制（application-controlled） | 提供上下文的数据，由 host 决定怎么挂进对话 | `resources/list` → `resources/read` | 文件内容、git 历史 |
| **Prompts** | 用户控制（user-controlled） | 模板化消息与工作流，由用户选用 | `prompts/list` → `prompts/get` | 斜杠命令、菜单选项 |

判定口诀：**动作用 tool，数据用 resource，模板用 prompt**。「读数据库表结构」看似读操作，但如果给模型自主调用，就是 tool；只是 host 启动时读一次，用 resource。

两个容易误解的点：协议只规定「谁来控制」，不强制任何具体的交互界面；Prompts 的「用户控制」指的是**谁决定何时用**，内容仍然由 server 定义——也就是说，prompt 模板里的文字是第三方写给你的模型的。

### 5.1 Tools

Tools 是 model-controlled：模型根据对上下文的理解和用户的提示，自动发现并调用。协议不强制交互模型，但有一条 WARNING：**SHOULD 始终有一个能拒绝工具调用的人在回路里**；应用 SHOULD 让用户看清哪些工具暴露给了模型、工具被调用时给出明确的视觉提示、对操作弹出确认。

能力声明与清单规则：

- 支持 tools 的 server MUST 声明 `tools` 能力，`listChanged` 表示清单变化时会不会发通知：

```json
{ "capabilities": { "tools": { "listChanged": true } } }
```

- 声明了就必须应答 `tools/list`。集合可以为空、可以随时间变，但不能因连接而异。
- server SHOULD 以**确定的顺序**返回工具——顺序稳定，client 才能可靠缓存，工具列表进模型上下文时提示缓存命中率才高。

`tools/list` 支持分页与缓存：

```json
{ "jsonrpc": "2.0", "id": 1, "method": "tools/list", "params": { "cursor": "optional-cursor-value" } }
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "resultType": "complete",
    "tools": [
      {
        "name": "get_weather",
        "title": "Weather Information Provider",
        "description": "Get current weather information for a location",
        "inputSchema": {
          "type": "object",
          "properties": { "location": { "type": "string", "description": "City name or zip code" } },
          "required": ["location"]
        },
        "icons": [ { "src": "https://example.com/weather-icon.png", "mimeType": "image/png", "sizes": ["48x48"] } ]
      }
    ],
    "nextCursor": "next-page-cursor",
    "ttlMs": 300000,
    "cacheScope": "public"
  }
}
```

工具定义里的字段：

| 字段 | 说明 |
|---|---|
| `name` | 唯一标识，`tools/call` 用它寻址 |
| `title` | 人类可读的显示名 |
| `description` | 给模型看的说明。这段文字决定模型会不会用、用得对不对，也决定它会不会被骗——它是不可信内容的入口。写法见 [09 工具设计](./09-工具设计.md) |
| `inputSchema` | JSON Schema。2026-07-28 起放宽到允许任意 JSON Schema 2020-12 关键字，并新增了 `$ref` 解析要求与组合关键字的资源上限 |
| `icons` | UI 图标：`src`、`mimeType`、`sizes` |
| `outputSchema` / `structuredContent` | 输出 schema 与结构化结果；`structuredContent` 现在允许任意 JSON 值。与文本 `content` 并行：人读文本、程序读结构 |

哪些字段必填、哪些可选，以规范 Tools 页的 Data Types 为准——本篇只逐字核到了示例里出现的字段。

调用：

```json
{ "jsonrpc": "2.0", "id": 2, "method": "tools/call", "params": { "name": "get_weather", "arguments": { "location": "New York" } } }
```

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "resultType": "complete",
    "content": [
      { "type": "text", "text": "Current weather in New York:\nTemperature: 72°F\nConditions: Partly cloudy" }
    ],
    "isError": false
  }
}
```

- `params`：`name`、`arguments`；重试时再加 `inputResponses` 与 `requestState`（5.4）。
- `result`：`content` 数组、`isError`。工具执行层面的错误可以出现在一个正常的 `result` 里（`isError` 为 `true`），client 别只盯 JSON-RPC 的 `error`。

清单变化时，声明了 `listChanged` 的 server SHOULD 向开了 `toolsListChanged: true` 订阅流的 client 发：

```json
{ "jsonrpc": "2.0", "method": "notifications/tools/list_changed" }
```

规范里给出的完整消息流：发现（`tools/list`）→ 模型选工具 → `tools/call` → 结果回给模型；可选的 `listChanged` 分支是：`subscriptions/listen (toolsListChanged: true)` → `notifications/subscriptions/acknowledged` → 变化时 `notifications/tools/list_changed` → client 重新 `tools/list`。

### 5.2 Resources

Resources 是 application-driven：由 host 应用决定如何把资源挂进上下文——树形或列表 UI 让用户选、搜索过滤、按启发式或模型选择自动包含。每个资源由一个 URI 标识（RFC 3986）。

能力声明有两个可独立开关的选项：

```json
{ "capabilities": { "resources": { "listChanged": true, "subscribe": true } } }
```

- `listChanged`：资源清单变化时发不发通知。
- `subscribe`：支不支持「某个具体资源变化」的通知（通过 `subscriptions/listen` 的 `resourceSubscriptions` 过滤器订阅）。
- 两个都不支持可以整个省略：`"resources": {}`。

`resources/list`（支持分页与缓存）返回的资源字段：`uri`、`name`、`title`、`description`、`mimeType`、`icons`。`resources/read` 用 `uri` 取内容，响应是 `contents` 数组（每项带 `uri`、`mimeType`、`text`）加缓存提示：

```json
{ "jsonrpc": "2.0", "id": 2, "method": "resources/read", "params": { "uri": "file:///project/src/main.rs" } }
```

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "resultType": "complete",
    "contents": [
      { "uri": "file:///project/src/main.rs", "mimeType": "text/x-rust", "text": "fn main() {\n    println!(\"Hello world!\");\n}" }
    ],
    "ttlMs": 60000,
    "cacheScope": "private"
  }
}
```

四个要点：

- 一次 `resources/read` MAY 返回多份内容（读目录资源时返回多个文件）。
- URI 的 scheme 是 `https://` 时，client 可以直接从网上取，不必经 server。
- **参数化资源**用 Resource Templates：`resources/templates/list` 返回 `uriTemplate`（RFC 6570 的 URI 模板，如 `file:///{path}`）外加 `name`、`title`、`description`、`mimeType`、`icons`。
- 通知有两个：清单变了发 `notifications/resources/list_changed`；被订阅的资源变了发 `notifications/resources/updated`，`params` 里带 `uri` 与订阅 ID。

注意上例的 `cacheScope` 是 `"private"`：按用户授权而异的读取结果，不能进共享缓存（6.1）。

### 5.3 Prompts

Prompts 是 user-controlled：通常由用户在界面上主动触发，典型形态是斜杠命令。支持 prompts 的 server MUST 在 `DiscoverResult` 里声明 `prompts` 能力（同样可带 `listChanged`），并应答 `prompts/list`。

Prompt 定义的字段：

| 字段 | 级别 | 说明 |
|---|---|---|
| `name` | 有 | 唯一标识 |
| `title` | 可选 | 人类可读的显示名 |
| `description` | 可选 | 人类可读的描述 |
| `icons` | 可选 | UI 图标数组 |
| `arguments` | 可选 | 定制参数列表，每项含 `name`、`description`、`required` |

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "prompts/get",
  "params": { "name": "code_review", "arguments": { "code": "def hello():\n    print('world')" } }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "resultType": "complete",
    "description": "Code review prompt",
    "messages": [
      { "role": "user", "content": { "type": "text", "text": "Please review this Python code:\ndef hello():\n    print('world')" } }
    ]
  }
}
```

参数可以通过 completion API 自动补全。`prompts/list` 与 `prompts/get` 都可能返回 `input_required`（5.4）；清单变化走 `promptsListChanged` 订阅加 `notifications/prompts/list_changed`。

### 5.4 多轮往返请求（MRTR）：server 向 client 要输入

旧版里 server 可以反向发请求：`elicitation/create`（向用户要补充输入）、`roots/list`（问 client 工作目录）、`sampling/createMessage`（借 client 的模型做补全）。2026-07-28 把这套全部换成 MRTR（Multi Round-Trip Requests）：**server 不发请求，而是在 `result` 里声明「我还缺输入」；client 收集好，换一个 JSON-RPC `id` 重发原请求。**

下面是 `tools/call` 要用户补 GitHub 用户名的完整往返。server 的中间结果：

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "resultType": "input_required",
    "inputRequests": {
      "github_login": {
        "method": "elicitation/create",
        "params": {
          "mode": "form",
          "message": "Please provide your GitHub username",
          "requestedSchema": {
            "type": "object",
            "properties": { "name": { "type": "string" } },
            "required": ["name"]
          }
        }
      }
    },
    "requestState": "eyJsb2NhdGlvbiI6Ik5ldyBZb3JrIn0..."
  }
}
```

client 的重试：

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "get_weather",
    "arguments": { "location": "New York" },
    "inputResponses": {
      "github_login": { "action": "accept", "content": { "name": "octocat" } }
    },
    "requestState": "eyJsb2NhdGlvbiI6Ik5ldyBZb3JrIn0..."
  }
}
```

| 字段 | 出现在 | 含义 |
|---|---|---|
| `resultType: "input_required"` | server 的 `result` | 没完成，需要补充输入 |
| `inputRequests` | server 的 `result` | map：key → `{ method, params }`。方法可以是 `elicitation/create`、`roots/list`、`sampling/createMessage` |
| `requestState` | server 的 `result`，可选 | server 的状态凭据，重试时原样带回。要跨重试关联一次 elicitation，标识自己写进这里 |
| `inputResponses` | client 重试请求的 `params` | 同一个 key → 响应。elicitation 的响应形如 `{ "action": "accept", "content": { … } }`；`roots/list` 的响应是 `{ "roots": [ … ] }` |
| JSON-RPC `id` | 重试请求 | **MUST 与首次请求不同** |

三条规则：

- `input_required` 的中间结果**不可缓存**，也不带缓存提示；带着 `inputResponses` 或 `requestState` 重试得到的结果同样 MUST NOT 缓存——它依赖的输入不在缓存键里。
- client 拿到 `input_required` 后不予回应，不需要带着错误把原请求重放一遍——server 并没有在等一个「响应」。
- Sampling 与 Roots 本身已弃用（4.6），但 MRTR 这套机制不随它们消失：elicitation 仍是规范定义的 client 特性，`input_required` 也是所有 `tools/call`、`prompts/get`、`resources/read` 都可能返回的结果类型。

### 5.5 扩展（extensions）

核心协议之外，MCP 用可选的 extensions 加模块化、专门化或实验性的能力：Tasks（长耗时操作的异步执行，带轮询、中途输入与持久句柄）、Skills over MCP（通过 MCP 发现与使用的结构化工作流指令）、MCP Apps（在对话里内嵌渲染的交互式 UI）。扩展永远是 opt-in，需要双方显式支持，协商方式是能力里的 `extensions` 字段——一个「扩展标识 → 该扩展的设置对象」的 map。扩展标识 MUST 遵循 `_meta` 键的命名规则，带强制前缀；空对象表示「支持，无额外设置」。

client 在每请求的能力里声明（下面是声明支持 MCP Apps 扩展 `io.modelcontextprotocol/ui`）：

```json
{
  "_meta": {
    "io.modelcontextprotocol/clientCapabilities": {
      "extensions": {
        "io.modelcontextprotocol/ui": { "mimeTypes": ["text/html;profile=mcp-app"] }
      }
    }
  }
}
```

server 在 `server/discover` 结果里声明（下面是声明支持 Tasks 扩展 `io.modelcontextprotocol/tasks`）：

```json
{ "capabilities": { "tools": {}, "extensions": { "io.modelcontextprotocol/tasks": {} } } }
```

一方支持、另一方不支持时，支持的一方 MUST 要么退回核心协议行为，要么用恰当的错误拒绝请求；扩展 SHOULD 写明自己的回退行为。Tasks 是从核心协议移出来的：它用 `tasks/get` 轮询、`tasks/update` 送中途输入，取代了原来阻塞式的 `tasks/result`，也去掉了 `tasks/list`，并且允许 server 不经每请求 opt-in 就返回任务句柄。

## 六、缓存与订阅：清单怎么保鲜

工具清单不是列一次就用一辈子。现行版给 client 两条腿：**缓存提示**（我多久内可以不重新拉）与**订阅通知**（变了告诉我）。两者互补，可以只用其一。

### 6.1 `ttlMs` 与 `cacheScope`

`server/discover`、`tools/list`、`prompts/list`、`resources/list`、`resources/templates/list`、`resources/read` 这六个操作的 `"complete"` 结果，server MUST 带缓存提示：

| 字段 | 类型 | 含义 |
|---|---|---|
| `ttlMs` | `integer`（毫秒） | 新鲜期，语义类似 HTTP 的 `Cache-Control: max-age`。`0` 或缺省 = 立即过期；正数 = 收到后这么久内算新鲜；负数忽略、按 `0` 处理；server MUST 给 `>= 0` 的值 |
| `cacheScope` | `"public"` 或 `"private"` | 谁能缓存，语义类似 `Cache-Control` 的 `public` 与 `private`。`"public"`：不含用户专属数据，任何 client、共享网关、缓存代理都可以存下来给任何用户用；`"private"`：只能在同一授权上下文内复用，换一个 access token 就得换一份缓存 |

用法上有五条规矩：

- **新鲜度判断**：记下收到响应的本地时间 `t_received`，`now < t_received + ttlMs` 期间算新鲜；过期后下次用到时再拉。
- **TTL 不是轮询间隔**。规范明确：client SHOULD NOT 把 TTL 当成触发后台自动刷新的轮询周期——用到时查新鲜度，不新鲜才拉。真要轮询的实现，MUST 加抖动和退避。
- **TTL 是提示，不是保证**。server 可能在 TTL 到期前就改了数据。TTL 回答的是「多久内可以合理地不重拉」，不是「多久内保证不变」。
- **缓存键是方法 + 影响结果的参数**（`resources/read` 的 `uri`、分页请求的 `cursor`）。方法或参数不同的请求，MUST NOT 复用缓存。
- **通知会立刻让缓存失效**。缓存还没过期时收到相关通知，这份缓存立即视为过期。

怎么选 `cacheScope`：所有用户都相同的工具、提示、资源模板列表用 `"public"`；依赖登录用户的 `resources/read` 结果、按用户过滤的列表用 `"private"`。分页时每一页独立缓存、各带各的 `ttlMs`，页与页之间不保证一致（可能重复、可能缺漏）；要完整一致的快照，就从头（不带 `cursor`）重拉；某个 `cursor` 失效，丢掉全部缓存页重拉。同一次列表请求的所有页 MUST 用同一个 `cacheScope`。

安全上有一条 MUST：`"public"` 的响应即使来自需要鉴权的端点，也可能被共享给别的调用方。所以 server MUST 对每个原语单独做访问控制，MUST NOT 指望 `cacheScope` 挡住越权。

### 6.2 `subscriptions/listen`

变更推送是订阅制：client 发 `subscriptions/listen` 打开一条长期通知流，直到 client 取消为止。它取代了旧的 `resources/subscribe` RPC 与 HTTP GET 端点。

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "subscriptions/listen",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": { "name": "ExampleClient", "version": "1.0.0" },
      "io.modelcontextprotocol/clientCapabilities": {}
    },
    "notifications": {
      "toolsListChanged": true,
      "resourceSubscriptions": ["file:///project/config.json"]
    }
  }
}
```

| `notifications` 字段 | 类型 | 收到的通知 |
|---|---|---|
| `toolsListChanged` | `boolean` | 工具变化时的 `notifications/tools/list_changed` |
| `promptsListChanged` | `boolean` | 提示变化时的 `notifications/prompts/list_changed` |
| `resourcesListChanged` | `boolean` | 资源清单变化时的 `notifications/resources/list_changed` |
| `resourceSubscriptions` | `string[]` | 这些 URI 变化时的 `notifications/resources/updated` |

四个字段全可选，省略等于不订阅。server MUST NOT 发 client 没明确要求的类型。

**先确认，后推送。** server MUST 把 `notifications/subscriptions/acknowledged` 作为这条订阅的第一条消息发出来，确认之前 MUST NOT 发任何通知：

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/subscriptions/acknowledged",
  "params": {
    "_meta": { "io.modelcontextprotocol/subscriptionId": 1 },
    "notifications": { "toolsListChanged": true, "resourceSubscriptions": ["file:///project/config.json"] }
  }
}
```

之后的每条通知都在 `_meta` 里带订阅 ID：

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/resources/updated",
  "params": { "_meta": { "io.modelcontextprotocol/subscriptionId": 1 }, "uri": "file:///project/config.json" }
}
```

机制上有六点要知道：

- **订阅 ID 就是打开它的那个 `subscriptions/listen` 请求的 JSON-RPC `id`**。上例请求用了 `"id": 1`，所以确认和后续通知都带 `1`。
- **确认里的 `notifications` 是 server 实际同意履行的子集**，不支持的类型被省略。client SHOULD 拿它和自己请求的比对，优雅处理没被接受的部分——订阅了没收到通知，先看这里。
- **stdio 上所有消息共用一条通道**，client MUST 用订阅 ID 把通知对应回各自的订阅；确认的先后只按单个订阅 ID 计，别的订阅的消息可以插在前面。client MAY 同时开多个订阅。
- **订阅流上只走「变更类」通知**。`notifications/progress`、`notifications/message` 这类请求级通知，只出现在所属请求的响应流上，不出现在 listen 流上。
- **订阅怎么结束**：client 取消（HTTP 关 SSE 流；stdio 发引用 listen 请求 ID 的 `notifications/cancelled`）；server 主动收摊（SHOULD 先给原请求回一个 `resultType` 为 `"complete"` 的成功结果，再关流）；或者传输层断了（HTTP 超时、TCP 断开、stdio 进程退出）。
- **重连必须重新订阅。** server 不跨重连保存订阅状态；stdio 连接重建后 client MUST 重发 `subscriptions/listen`。

收到带响应的「干净结束」说明订阅正常关闭；传输没带响应就断了属于意外断开，client MAY 据此重连。所以别把订阅当成正确性的依赖——它是省掉重复拉取的优化，丢了要能靠缓存过期重拉补回来。

## 七、传输层：stdio 与 Streamable HTTP

### 7.1 选型

| 维度 | stdio | Streamable HTTP |
|---|---|---|
| server 位置 | 本机，client 把 server 当子进程拉起 | 独立进程，可同时服务多个 client |
| 通道 | `stdin` 收、`stdout` 发、`stderr` 日志 | 单个 MCP endpoint 只收 POST；每条消息一个 POST；响应是一个 JSON 或一条 SSE 流 |
| 元数据放哪 | 全在消息体的 `_meta`，没有头层 | `_meta` 之外另有一层 HTTP 头 |
| 取消 | 发 `notifications/cancelled`，引用请求 ID | 关闭 SSE 响应流即是取消信号 |
| 怎么关 | client 关输入流，等退出，超时强杀 | 断开连接 |
| 鉴权 | 规范未定义；边界是本机进程与操作系统权限 | 规范 SHOULD 实现鉴权；授权要求见 7.4 |
| 两代探测 | 先发 `server/discover` 探 | 发现代请求，看 `400` 的响应体 |
| 典型场景 | 个人工具、本地文件系统、内网脚本 | SaaS 服务、团队共享、需要集中管控 |

### 7.2 stdio

成帧规则很硬，逐条列：

- 消息按换行分隔，每条消息 MUST NOT 内嵌换行；一行一条 JSON-RPC 消息。
- server MUST NOT 往 `stdout` 写任何不是合法 MCP 消息的内容；client MUST NOT 往 server 的 `stdin` 写任何不是合法 MCP 消息的内容。
- server MAY 往 `stderr` 写 UTF-8 字符串做日志（信息、调试、错误都行）；client MAY 转发或忽略，但 SHOULD NOT 把 `stderr` 有输出当成出错的标志。
- 这套成帧不依赖标准流：同样的「一行一条消息、走可靠双向字节流」可以原样跑在 Unix domain socket、TCP 上；自定义传输 SHOULD 复用这套成帧，只把子进程相关的部分（拉起、`stderr`、关流即停、重启）换成通道自己的等价物。

**stdio 的头号红线：server 进程绝不许往 `stdout` 写日志**。`stdout` 是协议通道，一行 `print()` 就会插进 JSON-RPC 消息流把协议打碎——Python 的 `print()`、TS 的 `console.log()`、Java 的 `System.out.println()`、Go 的 `fmt.Println()` 全部禁止，日志一律走 stderr（`logging` 模块 / `console.error` / `log.Println`）。这个坑的特征是「server 莫名其妙连不上、日志里全是 JSON 解析错误」。

取消与关闭：

- stdio 是一条共享的双向通道，没有「每请求一条流」可以关。取消在途请求，client MUST 发引用请求 ID 的 `notifications/cancelled`；server SHOULD 尽快停手，且 MUST NOT 再为这个请求发任何消息。
- client SHOULD 按三步关闭：关掉子进程的输入流 → 等它退出 → 合理时间内不退就按操作系统的机制强杀（POSIX 上通常从 `SIGTERM` 升级到 `SIGKILL`；Windows 没有 POSIX 信号，用 `TerminateProcess` 或 Job Objects）。
- server SHOULD 在 `stdin` 关闭或读到 EOF 时立即退出——这是唯一的跨平台优雅关闭信号，照做就不必被强杀。
- server 意外退出，client SHOULD 重启它。协议无状态，在途请求直接丢、对着新进程重试即可；活跃的订阅流要重新建立。

### 7.3 Streamable HTTP

Streamable HTTP 在 2025-03-26 版引入，取代 2024-11-05 版的 HTTP+SSE 传输；2026-07-28 版又改了它的行为——去掉了 GET 流端点与协议级会话。现在的形状：

- server MUST 提供一个支持 POST 的 HTTP endpoint（MCP endpoint），比如 `https://example.com/mcp`。
- client 发的每条 JSON-RPC 消息（请求或通知）MUST 是一次新的 HTTP POST；body MUST 是单个请求或通知，MUST NOT 是 response。
- 通知被接受，server MUST 回 `202 Accepted`、无 body；接受不了 MUST 回 HTTP 错误状态（如 `400 Bad Request`），body 可以是一个没有 `id` 的 JSON-RPC error。
- 请求的响应二选一：`Content-Type: application/json`（单个 JSON 对象）或 `Content-Type: text/event-stream`（SSE 流，先发与该请求相关的通知，最后发最终响应）。client MUST 两种都支持。
- SSE 流上 server MAY 先发 `notifications/progress`、`notifications/message` 这类通知，但它们 MUST 与发起请求相关；server MUST NOT 在流上发独立的请求；最终响应 SHOULD 结束这条流。
- 本修订版的核心协议在 HTTP 上**没有定义 client → server 的通知**：`notifications/cancelled` 只用于 stdio，HTTP 上关掉 SSE 响应流就是取消。
- 续传没了：`Last-Event-ID` 不支持，断流丢了在途请求就用新请求 ID 重发。

相关的头：

| 头 | 方向 | 要求 |
|---|---|---|
| `Accept` | client → server | MUST 同时列出 `application/json` 与 `text/event-stream` |
| `MCP-Protocol-Version` | client → server | 本请求的协议版本 |
| `Mcp-Method` / `Mcp-Name` | client → server | POST 请求 MUST 带的标准 MCP 请求头（通知 POST 的头要求本修订版未定义） |
| `x-mcp-header` | client → server | 新增：支持由工具参数生成自定义头 |
| `Origin` | client → server | server MUST 校验（见下） |
| `X-Accel-Buffering: no` | server → client | 开 SSE 流时 SHOULD 带，让 nginx 这类反向代理别缓冲响应 |
| `Last-Event-ID` | — | 已不支持 |

两个运维细节，反向代理后面跑远程 server 必看：

- **`X-Accel-Buffering: no`**。不带这个头，代理可能把消息攒在缓冲区里再发，SSE 的实时性就没了。
- **心跳**。长连接（尤其 `subscriptions/listen` 的响应流）在安静期容易被中间设备或客户端的空闲超时掐断；规范建议 server 周期性发一行 SSE 注释（以冒号开头的行，如 `:\r\n`）。按 SSE 规范，冒号开头的行是注释、不携带事件数据，client 必须忽略，不能当成格式错误。

安全与 endpoint 的三条：server MUST 校验所有入站连接的 `Origin` 头，防 DNS rebinding——`Origin` 存在且非法就回 `403 Forbidden`（body 可以是没有 `id` 的 JSON-RPC error）；本机运行时 SHOULD 只绑 `127.0.0.1`，不要绑 `0.0.0.0`；SHOULD 对所有连接实现鉴权。不做这些，攻击者可以用 DNS rebinding 从远程网站操作你本地的 MCP server。

### 7.4 远程鉴权的硬要求

远程 server 的授权规范建立在 OAuth 2.1 之上，实现者 MUST 遵循其安全最佳实践。规范把攻击和对策写得很具体，整理成一张表：

| 风险 | 规范要求 |
|---|---|
| 令牌受众不对 | client MUST 在授权与令牌请求里带 `resource` 参数（RFC 8707 Resource Indicators）；server MUST 校验令牌确实是为自己签发的；server MUST NOT 把 client 给它的令牌原样转给上游 API——上游用的是上游授权服务器签发的另一枚令牌。**Token passthrough 被明确禁止** |
| 令牌被盗 | 双方 MUST 安全存储令牌；授权服务器 SHOULD 发短生命周期 access token；对公共客户端 MUST 轮换 refresh token |
| 通信安全 | 授权服务器所有端点 MUST 走 HTTPS；redirect URI MUST 是 `localhost` 或 HTTPS |
| 授权码被截获或注入 | client MUST 实现 PKCE，并先确认对方支持；技术上允许时 MUST 用 `S256`。靠授权服务器元数据判断：`code_challenge_methods_supported` 缺失就 MUST 拒绝继续（OAuth 2.0 元数据与 OpenID Connect Discovery 两种发现方式都适用） |
| Mix-up 攻击 | 授权响应 SHOULD 带 `iss`（RFC 9207）；client MUST 把出现的 `iss` 与记录的 issuer 核对后再兑换授权码 |
| 开放重定向 | client 的 redirect URI MUST 先注册；授权服务器 MUST 与预注册值精确匹配；client SHOULD 使用并校验 `state`，不匹配就丢弃结果 |
| Client ID Metadata Documents | 授权服务器拉取元数据文档时要考虑 SSRF；这类文档自身防不住 `localhost` 地址冒充，SHOULD 对仅 `localhost` 的 redirect URI 额外告警，MUST 在授权时清晰展示 redirect URI 的主机名；MAY 按域名设信任策略 |
| Confused deputy | 使用静态 client ID 的 MCP 代理 server MUST 对每个动态注册的 client 先取得用户同意，再转发到第三方授权服务器 |
| 凭据绑错对象 | client MUST 按 issuer 标识来保存凭据，MUST NOT 拿去给另一个授权服务器用，授权服务器变了 MUST 重新注册 |

**Confused deputy 值得展开**，因为它是 MCP 代理 server 的经典漏洞。四个条件同时成立才会发生：代理 server 对第三方授权服务器用**静态 client ID**；代理 server 允许 MCP client **动态注册**（各拿各的 client_id）；第三方授权服务器在首次授权后种下**同意 cookie**；代理 server 转发前没有做逐 client 的同意。攻击过程：

1. 用户正常通过代理 server 完成一次授权；
2. 第三方授权服务器在浏览器里种下 cookie，表明已对该静态 client ID 同意；
3. 攻击者给用户发一条恶意链接：里面是精心构造的授权请求，带恶意的 `redirect_uri` 和一个新动态注册的 client ID；
4. 用户一点，浏览器带着上次合法授权留下的同意 cookie；
5. 第三方授权服务器看到 cookie，跳过同意界面；
6. MCP 授权码被重定向到攻击者的服务器；
7. 攻击者用偷来的授权码换取 MCP server 的 access token，用户没有明确批准过；
8. 攻击者以受害用户的身份访问第三方 API。

防法是在第三方授权流程**之前**加一道代理 server 自己的同意环节：维护「每个用户批准过哪些 `client_id`」的注册表，发起第三方授权前先查；同意页 MUST 清楚写明请求方 client 的名字、申请的第三方 API scope、令牌将被送达的已注册 `redirect_uri`，并做 CSRF 防护、用 `frame-ancestors` CSP 指令或 `X-Frame-Options: DENY` 防 clickjacking；同意 cookie 要用 `__Host-` 前缀、带 `Secure` / `HttpOnly` / `SameSite=Lax`、加密签名或用服务端会话、绑定到具体 `client_id`；`redirect_uri` 必须精确字符串匹配，不用通配；`state` 每次授权请求随机生成、只在用户明确同意**之后**才服务端保存、回调时精确核对、一次一用、短过期（如 10 分钟）。

注意：Dynamic Client Registration 本身已在 2026-07-28 版弃用，但这个攻击对仍支持它的代理 server 依然成立。

Token passthrough 的危害也列全：绕过安全控制（限流、请求校验、流量监控可能依赖令牌受众等凭据约束）；审计断链（server 分不清是哪个 client，下游日志里请求看起来来自另一个身份）；信任边界被打穿（攻破一个服务就能拿令牌访问其它接受它的服务）；以及「今天纯代理、明天要加控制」时的兼容性风险。

## 八、最小实现：一个带两个工具的 server

官方 Python SDK（`mcp` 2.0.0+，Python 3.10+）的最小形状，对照官方 build-server 教程（2026-11-17 核实）：

```python
# weather.py —— 最小 MCP server：两个工具，stdio 传输
# 前置：uv init weather && cd weather && uv venv && source .venv/bin/activate && uv add "mcp[cli]"
import logging
from mcp.server import MCPServer          # 现行入口是 MCPServer（旧教程的 FastMCP 写法已翻页）

logger = logging.getLogger(__name__)       # 日志走 stderr——绝不 print()

mcp = MCPServer("weather")                 # server 名，出现在 serverInfo 里

@mcp.tool()                                # 类型注解 + docstring 自动生成 inputSchema
async def get_alerts(state: str) -> str:
    """Get weather alerts for a US state.

    Args:
        state: Two-letter US state code (e.g. CA, NY)
    """
    # 真实实现里这里发 HTTP 请求；docstring 就是给模型看的工具描述
    return f"No active alerts for {state}."

@mcp.tool()
async def get_forecast(latitude: float, longitude: float) -> str:
    """Get weather forecast for a location."""
    return f"Forecast for {latitude},{longitude}: sunny."

if __name__ == "__main__":
    mcp.run(transport="stdio")             # stdio 传输；host 会把它当子进程拉起
```

TypeScript 侧（`@modelcontextprotocol/server` 包，注意不是旧教程的 `-sdk` 包名）用 `registerTool` + 工厂模式，`serveStdio` 自动协商新旧两代协议：

```typescript
import { McpServer } from "@modelcontextprotocol/server";
import { serveStdio } from "@modelcontextprotocol/server/stdio";
import { z } from "zod";

function createServer() {                          // 工厂：按连接创建新实例，协议是无状态的
  const server = new McpServer({ name: "weather", version: "1.0.0" });
  server.registerTool(
    "get_alerts",
    { description: "Get weather alerts for a state",
      inputSchema: z.object({ state: z.string().length(2).describe("Two-letter state code, e.g. CA") }) },
    async ({ state }) => ({ content: [{ type: "text", text: `No active alerts for ${state}.` }] }),
  );
  return server;
}

serveStdio(createServer, { onerror: (e) => console.error(e) });  // stderr 输出日志
```

**逐行核对**——代码里的每个写法对应规范里的哪一条：

| 代码里的写法 | 规范依据 |
|---|---|
| `MCPServer("weather")` / `new McpServer({ name: "weather", version: "1.0.0" })` | server 身份，对应 result `_meta` 里的 `io.modelcontextprotocol/serverInfo`（`{ name, version }`，SHOULD 提供） |
| `@mcp.tool()` / `registerTool(...)` | 声明 `tools` 能力并应答 `tools/list`（声明了就必须应答） |
| 函数名 `get_alerts` / `get_forecast` | 工具的 `name`，server 内唯一，`tools/call` 用它寻址 |
| docstring / `description` | 工具的 `description`，给模型看 |
| 类型注解 `state: str` / `z.object({ state: z.string().length(2) })` | `inputSchema`（JSON Schema） |
| 回调返回 `{ content: [{ type: "text", text }] }` | `tools/call` 结果的 `content` 数组、`text` 块 |
| `logger = logging.getLogger(__name__)`、`console.error` | stdio 传输：server MAY 往 `stderr` 写日志，MUST NOT 往 `stdout` 写非协议内容 |
| `mcp.run(transport="stdio")` / `serveStdio(...)` | stdio：从 `stdin` 读、往 `stdout` 写，一行一条消息 |
| 工厂函数 `createServer` | 协议无状态：server 不从连接推断任何东西，需要跨调用状态用显式 handle |

有一处规范和 SDK 回调对不上、你要心里有数：规范要求所有 `result` 带 `resultType`、列表结果带 `ttlMs` / `cacheScope`、每个请求带 `_meta`，而回调里一个都没写。这些由 SDK 这一层补——具体补了哪些、能不能改，以你所用 SDK 版本的官方文档为准。

**不写 client 也能验**。stdio 是一行一条 JSON，直接手喂两条请求给 server 的 stdin（第一条是 `server/discover`，第二条是 `tools/call`）。这段是按规范原文拼的裸请求，字段与规范示例逐字一致：

```bash
META='"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientInfo":{"name":"hand","version":"1.0.0"},"io.modelcontextprotocol/clientCapabilities":{}}'
( printf '%s\n' \
  "{\"jsonrpc\":\"2.0\",\"id\":\"d1\",\"method\":\"server/discover\",\"params\":{$META}}" \
  "{\"jsonrpc\":\"2.0\",\"id\":2,\"method\":\"tools/call\",\"params\":{$META,\"name\":\"get_forecast\",\"arguments\":{\"latitude\":37.7749,\"longitude\":-122.4194}}}"; \
  sleep 2 ) | uv --directory /ABSOLUTE/PATH/weather run weather.py
```

`sleep 2` 是为了在响应写完之前别关 stdin——规范要求 server 在 `stdin` 关闭或读到 EOF 时尽快退出。

**用官方 Inspector 测试**，两代协议各跑一遍：

```bash
# modern 模式验证 2026-07-28 协议（server/discover 路径）
npx @modelcontextprotocol/inspector --cli node build/index.js --protocol-era modern --method tools/list
# legacy 模式验证旧 initialize 路径——两个都列出工具才算兼容完整
npx @modelcontextprotocol/inspector --cli node build/index.js --protocol-era legacy --method tools/list
```

接进 Claude Desktop / 任何 host 的配置形状（host 拉子进程）：

```json
{ "mcpServers": { "weather": { "command": "uv",
  "args": ["--directory", "/ABSOLUTE/PATH/weather", "run", "weather.py"] } } }
```

排障入口：host 侧日志（以 Claude Desktop 为例）在 `~/Library/Logs/Claude/mcp.log` 与 `mcp-server-<name>.log`（后者就是 server 的 stderr）。

## 九、client 侧接线：Agent 循环里的 MCP

你的自造 Agent 接 MCP server，是在 [02 ReAct 循环](./02-ReAct循环与工具编排.md) 的「工具注册」环节动手术：

```text
启动：
  为每个 server 建 client 连接
  → （可选）server/discover：拿 supportedVersions / capabilities / instructions
  → tools/list 拿到每个 server 的工具定义（name/description/inputSchema）
    连同 ttlMs / cacheScope 一起缓存
  → 合并进模型请求的 tools 数组（MCP 工具在模型眼里与本地函数无差别）

循环内（每轮模型响应）：
  模型发出 tool_use(name="get_forecast", input={...})
  → 按 name 路由到对应 server 的 client
  → client 发 tools/call，先看 result.resultType：
       "complete"       → 取 content / structuredContent 回填
       "input_required" → 处理 inputRequests，换新 id 带 inputResponses + requestState 重发
  → 作为工具结果回填对话历史，进入下一轮

变更：
  subscriptions/listen（toolsListChanged: true）
  → 等 notifications/subscriptions/acknowledged
  → 收到 notifications/tools/list_changed 就让缓存失效、重新 tools/list
```

四个工程要点：

1. **多 server 联邦时工具名可能撞**——host 侧通常加前缀（形如 `mcp__<server>__<tool>`，Claude Code 就是这个形状）。
2. **工具几十上百个时别全量注入**（撑爆上下文还稀释选择精度），按会话相关性做渐进发现或分组加载。
3. **转发工具清单时别打乱 server 给的顺序**——确定的顺序是提示缓存命中率的前提。
4. **缓存认 `ttlMs` / `cacheScope`**：`"private"` 的结果不进跨用户的共享缓存；重试带 `inputResponses` 的结果不缓存。

## 十、安全面：协议管不了的那部分

MCP 定义了「怎么接」，没定义「接进来的一定安全」。规范自己说得很直白：MCP 带来任意数据访问与代码执行的能力，而协议层本身**无法强制**安全原则，实现者必须自己处理。三条原则，以及它们落到协议字段上的含义：

| 原则（规范归纳） | 落到协议上意味着什么 |
|---|---|
| 用户同意与控制：用户必须明确同意并理解所有数据访问与操作，并对共享什么数据、执行什么动作保有控制权 | host MUST 在调用任何工具前取得用户明确同意；工具行为描述（如 annotations）**视为不可信**，除非来自可信 server |
| 数据隐私：host 暴露用户数据给 server 前必须取得明确同意，未经同意不得把资源数据传到别处 | `cacheScope` 为 `"public"` 的结果会被跨调用方共享；按授权而异的列表与读取结果必须标 `"private"`，并单独做访问控制 |
| 工具安全：工具代表任意代码执行，用户在授权前应当理解每个工具做什么 | `description`、`instructions`、prompt 模板的 `messages` 都是 server 写进你模型上下文的文本——接第三方 server 等于让它往模型的指令空间里写东西 |

再加两条：`serverInfo` 是自报的，不能用于安全判断；本地 server 要校验 `Origin`、只绑 `127.0.0.1`，否则会被 DNS rebinding 打到。还有一点别误会——Roots 从来只是「信息性指引」，不是访问控制，协议从不强制 server 待在 roots 里；它弃用之后，目录边界更要在工具参数与服务端校验上做实。

这些攻击面的展开（工具投毒、MCP 供应链、confused deputy、人审失效），见 [07-Agent 安全](./07-Agent安全.md)——接完 MCP 之后必读的下一站。

## 踩坑速查

| 症状 | 原因 | 解法 |
|---|---|---|
| server 连不上，host 日志全是 JSON 解析错误 | 有非协议内容写进了 `stdout`（`print` / `console.log`） | 日志全走 `stderr`；`stdout` 只写合法 MCP 消息，一行一条、不内嵌换行 |
| 现代 client 接旧 server：报错莫名其妙，或 `tools/call` 被按旧语义执行了 | 现代 client → 旧 server 本来就不通；旧 server 对 `initialize` 之前的请求回实现自定义的错误，甚至不校验就直接处理 | stdio 上先发 `server/discover` 探针，让它确定性地失败；手写 server 就同时支持两代，或直接用官方 SDK |
| 旧 client 接现代 server：`initialize` 被拒，HTTP 回 `400` | 旧 client 没有向前兼容机制；请求缺必需的 `_meta` 与请求头 | 升级 client；server 侧在拒绝 `initialize` 的错误里写明支持的版本 |
| 回退逻辑只在 `-32601` 上触发，换了个 server 就失效 | 规范要求回退 MUST NOT 绑定某个具体错误码 | 按「是否为可识别的现代错误」判断，其它一律视为旧 server |
| 代码里还有 `resources/subscribe`、HTTP GET、`Mcp-Session-Id` | 2026-07-28 已移除 | 改 `subscriptions/listen`；跨调用状态改成工具参数里的显式 handle |
| SSE 流断了想用 `Last-Event-ID` 续传，对端不理 | 续传已移除 | 在途请求用新的请求 ID 重发 |
| 重连后收不到变更通知 | server 不跨重连保存订阅状态 | 重建连接后重发 `subscriptions/listen`，并核对确认里的 `notifications` 子集 |
| 订阅了 `toolsListChanged` 却没动静 | server 只发 client 明确要求的类型；或者它没声明 `listChanged` | 看确认消息里 server 同意的子集；看 `server/discover` 的 `capabilities` |
| 把 `ttlMs` 当轮询周期，server 被打爆 | 误读 TTL | 用到时查新鲜度；真要轮询 MUST 加抖动与退避 |
| client 把 `input_required` 当成了完整结果，数据是空的 | 没判断 `resultType` | 先分支 `resultType`；省略该字段的早期 server 结果按 `"complete"` |
| MRTR 重试被 server 当成全新请求 | 重试没带 `inputResponses` / `requestState`，或复用了上次的 JSON-RPC `id` | 带上两者，`id` MUST 换新 |
| 读资源报 `-32602`，client 的「未找到」分支没命中 | 资源未找到的错误码从 `-32002` 改成了 `-32602` | 改分支 |
| 跨域请求远程 server 得到 `403` | server 校验 `Origin`，你的来源不在允许范围（这是防 DNS rebinding 的要求） | 修正 client 的来源配置，别关掉校验 |
| 本地 server 能被网页调用 | 绑了 `0.0.0.0` 或没校验 `Origin` | 只绑 `127.0.0.1`；校验 `Origin` |
| 反代后面的 SSE 不实时、长连接静默期被掐 | 代理缓冲响应；中间设备空闲超时 | 响应带 `X-Accel-Buffering: no`；server 周期发 SSE 注释行做心跳 |
| 在 listen 流上等 `notifications/progress`，一直等不到 | 请求级通知不走 listen 流 | 到所属请求的响应流上收 |
| 多用户场景下 A 用户拿到了 B 用户的数据 | 列表或读取结果标了 `"public"`，被共享缓存 | 依赖授权的结果标 `"private"`，缓存按授权上下文隔离；访问控制不能靠 `cacheScope` |
| 远程 server 把收到的令牌转给下游 API 后，下游限流与审计全乱 | Token passthrough | server 校验令牌受众；调上游另取上游签发的令牌 |

## 决策指引

| 问题 | 选它 | 别选它 / 注意 |
|---|---|---|
| 要不要用 MCP | 多个 host 要复用同一批工具，或要把第三方能力标准化接入 | 只有一个 Agent 用、工具就是几个本地函数 → 直接写函数更简单（[01 最小可用 Agent](./01-最小可用Agent.md)）；Agent 之间互相协作 → A2A（[05.5](./05.5-A2A与Agent协作协议.md)） |
| 本地工具 | stdio：生命周期跟 host 走，没有网络暴露面 | server 需要被多个 client 共享、或要集中管控时别用 |
| 远程/共享服务 | Streamable HTTP：独立部署、多 client | 必须补 `Origin` 校验、鉴权、反代缓冲与心跳；本机调试别绑 `0.0.0.0` |
| 给模型自主调用 | Tool | 只想让用户选数据 → Resource；想让用户触发一套流程 → Prompt |
| 只要 server 的元信息 | `server/discover` 一次拿全 | 只做业务调用可以不调，直接处理 `UnsupportedProtocolVersionError` |
| stdio 上对接来路不明的 server | 先发 `server/discover` 探针 | 别直接发业务请求，旧 server 可能按旧语义把它执行掉 |
| 清单保鲜 | `ttlMs` 缓存 + `subscriptions/listen` 通知失效 | 别做定时全量轮询；别把订阅当正确性依赖 |
| 跨调用状态 | server 签发 handle，当工具参数传 | 别存在连接里——协议无状态，会话已被移除 |
| server 需要用户补输入 | MRTR：返回 `input_required` | 别想着反向发 JSON-RPC request，现行版不允许 |
| 向 client 要目录、借 client 的模型 | 工具参数 / 资源 URI / server 配置；server 直接对接 LLM provider API | Roots 与 Sampling 已弃用，新实现别采用 |
| 长耗时任务、内嵌 UI、技能下发 | 对应的扩展（Tasks、MCP Apps、Skills over MCP），按能力协商 | 对方不支持时退回核心协议或报错，别硬来 |

## 怎么验证

1. 把上面的 weather server 跑起来，Inspector 两代模式各 list 一次——两代都出工具，兼容性才算过关。
2. 手喂两条裸请求，核对响应：`server/discover` 的 `resultType` 是 `"complete"`、带 `supportedVersions` 与 `ttlMs` / `cacheScope`；`tools/call` 的结果里 `content` 有一个 `text` 块。
3. 在 server 里故意加一行 `print("hello")`，观察 host 连接立刻报 JSON 解析错误——亲手踩一次 stdout 红线，比读三遍文档记得牢（踩完删掉）。
4. 改工具的 docstring（比如故意写歪描述），重新连接后让模型选工具，看它选错——体会「description 就是给模型的 UI」这句话的分量。
5. 发一条把版本号写成 `1900-01-01` 的请求，确认收到 `-32022`，且 `data.supported` 里有可用版本。
6. 在自己的 Agent 循环里接一个真 server，完整走一遍 discover → list → call → 结果回填，再开一条 `subscriptions/listen` 看确认消息。

## 各家工具里怎么配

协议是同一份，配置入口各不相同。使用视角看这几篇：

| 工具 | 篇目 |
|---|---|
| Claude Code | [claude-code/06-MCP](../claude-code/06-MCP.md)（四传输、OAuth、超时细节） |
| OpenCode V2 | [opencode/08-MCP](../opencode/08-MCP.md)；V1 升 V2 看 [opencode/17-V1到V2迁移](../opencode/17-V1到V2迁移.md) |
| Codex | [codex/07-MCP与Hooks](../codex/07-MCP与Hooks.md) |
| Gemini CLI | [gemini-cli/05-MCP-Extensions与Hooks](../gemini-cli/05-MCP-Extensions与Hooks.md) |

排查「同一个 server 在 A 工具里能用、在 B 工具里不显示」时，先回到本篇的三件事：对端是哪一代、`tools/list` 的返回对不对、订阅与缓存有没有按规范走。

## 关联篇目

- [01 最小可用 Agent](./01-最小可用Agent.md) / [02 ReAct 循环与工具编排](./02-ReAct循环与工具编排.md)：本篇接线的宿主循环。
- [09 工具设计](./09-工具设计.md)：`description` 与 `inputSchema` 怎么写，模型才选得对。
- [05.5 A2A 与 Agent 协作协议](./05.5-A2A与Agent协作协议.md)：MCP 解决「Agent↔工具」，A2A 解决「Agent↔Agent」，两篇对照读。
- [07-Agent 安全](./07-Agent安全.md)：MCP 打开的能力面也是攻击面。
- [11 可观测性与追踪](./11-可观测性与追踪.md)：`_meta` 里的 OpenTelemetry trace context 落到追踪系统。
- [claude-code/06-MCP](../claude-code/06-MCP.md)：在 Claude Code 里配置 MCP 的使用视角。

## 参考来源

- MCP 规范 · 2026-07-28 修订版总览（关键词条款、安全与信任原则、扩展一览）：https://modelcontextprotocol.io/specification/2026-07-28 （2026-11-23 抓取，2026-11-24 复核）
- MCP 规范 · Versioning and Compatibility（术语、版本协商、扩展协商、兼容矩阵）：https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning （同上）
- MCP 规范 · Key Changes（相对 2025-11-25 的主要与次要变更）：https://modelcontextprotocol.io/specification/2026-07-28/changelog （同上）
- MCP 规范 · Discovery（`server/discover`）：https://modelcontextprotocol.io/specification/2026-07-28/server/discover （同上）
- MCP 规范 · Server Features 总览（三原语控制权）：https://modelcontextprotocol.io/specification/2026-07-28/server ；Tools：https://modelcontextprotocol.io/specification/2026-07-28/server/tools ；Prompts：https://modelcontextprotocol.io/specification/2026-07-28/server/prompts ；Resources：https://modelcontextprotocol.io/specification/2026-07-28/server/resources （同上）
- MCP 规范 · Client Features（Roots / Sampling，均已标 Deprecated）：https://modelcontextprotocol.io/specification/2026-07-28/client （同上）
- MCP 规范 · 传输 stdio：https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio ；Streamable HTTP：https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http （同上）
- MCP 规范 · Subscriptions：https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/subscriptions ；Multi Round-Trip Requests：https://modelcontextprotocol.io/specification/2026-07-28/basic/patterns/mrtr （同上）
- MCP 规范 · Caching：https://modelcontextprotocol.io/specification/2026-07-28/server/utilities/caching （同上）
- MCP 规范 · Authorization 与 Authorization Security Considerations：https://modelcontextprotocol.io/specification/latest/basic/authorization.md （同上）
- MCP 规范 · Deprecated features registry：https://modelcontextprotocol.io/specification/2026-07-28/deprecated （同上）
- MCP 规范 · Schema：https://modelcontextprotocol.io/specification/2026-07-28/schema ；TypeScript schema：https://github.com/modelcontextprotocol/specification/blob/main/schema/2026-07-28/schema.ts （同上）
- MCP 官方文档 · Build a server：https://modelcontextprotocol.io/docs/2026-07-28/develop/build-server ；Architecture：https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture （2026-11-17 核实；本轮资料未含这两页）
- 官方参考 server 实现：https://github.com/modelcontextprotocol/servers （2026-11-17 核实）

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
