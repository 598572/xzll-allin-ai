# 06 MCP 协议原理：把工具接进 Agent 的开放标准

> 对照 MCP 官方文档与规范核实于 2026-11-17，协议版本以 **2026-07-28**（现行最新修订版）口径为主，并标注与 2025 旧版的兼容行为；规范迭代快，以官方为最终权威。
>
> ← 回 [00-Agent全景总纲](./00-Agent全景总纲.md) | 在 Claude Code 里**配置** MCP（不写代码）见 [claude-code/06-MCP](../claude-code/06-MCP.md)——那篇是使用视角，本篇是协议视角：造 Agent 的人需要知道线上跑的是什么。

## 这一篇解决什么问题

[01 最小可用 Agent](./01-最小可用Agent.md) 里你把工具函数硬编码进了循环；[02 ReAct](./02-ReAct循环与工具编排.md) 里工具清单是写死的。但真实世界是：今天接数据库、明天接飞书、后天接一套内部系统——每个都手写一遍接入层？MCP（Model Context Protocol）解决的就是这个：**一份开放协议，让任何 Agent（协议里叫 host/client）能接任何工具服务（server）**。读完你能回答：

1. MCP 在协议层到底定义了什么（消息、握手、原语、传输）；
2. 2026-07-28 版的无状态重构改了什么、旧教程里的 `initialize` 握手还能不能用；
3. 怎么用官方 SDK 把一个工具暴露成 MCP server，以及怎么在你的 Agent 里接一个 MCP client；
4. 哪些旧特性已被弃用——用旧教程照抄会踩哪些坑。

## 一、为什么需要 MCP：M×N 集成问题

没有协议时，M 个 AI 应用 × N 个外部系统 = M×N 套私有集成代码，每套都要处理连接、描述能力、序列化、错误处理。MCP 把它变成 M+N：应用实现一次 client，系统实现一次 server，两边按同一份协议说话。官方的类比是「AI 应用的 USB-C 口」——接口标准化之后，生态按组合数增长。

三个角色分清楚（后面全部用这套称呼）：

| 角色 | 是什么 | 例子 |
|---|---|---|
| **Host** | AI 应用本体，管理一到多个 client | Claude Code、Claude Desktop、VS Code、你自己写的 Agent |
| **Client** | host 内部为**每个 server** 维护的连接实例 | host 连 3 个 server 就有 3 个 client |
| **Server** | 提供工具/数据/模板的服务程序 | 文件系统 server、Sentry server、你自己写的数据库 server |

server 在哪跑不决定它的角色：stdio 传输的「本地 server」是 host 拉起的子进程（一个 server 通常只伺候一个 client），Streamable HTTP 的「远程 server」可以伺候很多 client。

## 二、协议分两层：数据层 + 传输层

- **数据层**：基于 JSON-RPC 2.0 的消息协议——能力与版本发现、三大原语、通知。本篇三、四、五节。
- **传输层**：消息怎么送到对面——stdio 或 Streamable HTTP，含连接建立与鉴权。本篇第六节。

两层解耦：同一套 JSON-RPC 消息，跑在任何传输上形状不变。

## 三、数据层：JSON-RPC 2.0 的三种消息

MCP 的每条消息都是标准 JSON-RPC 2.0，只有三种形状：

```json
// ① Request（有 id，等回包）——client 或 server 都能发
{ "jsonrpc": "2.0", "id": 1, "method": "tools/list", "params": { } }

// ② Response（回给 request）——result 与 error 二选一
{ "jsonrpc": "2.0", "id": 1, "result": { "tools": [ ] } }
{ "jsonrpc": "2.0", "id": 1, "error": { "code": -32601, "message": "Method not found" } }

// ③ Notification（无 id，不等回包）
{ "jsonrpc": "2.0", "method": "notifications/tools/list_changed", "params": { } }
```

| 形状 | 标志 | 谁等谁 |
|---|---|---|
| Request | 有 `id` | 发送方等 `id` 对应的 Response |
| Response | `result` 或 `error` | 回应某个 Request；`error.code` 用 JSON-RPC 标准码（如 -32601 方法不存在、-32700 解析错误） |
| Notification | **没有 `id`** | 单向通知，收方不回包 |

注意 MCP 不是「client 问 server 答」的单向 RPC：**server 也可以向 client 发 request**（例如 elicitation——server 需要用户补充输入时反向请求 client，走多轮往返模式）。双向都是 JSON-RPC peer。

## 四、握手与版本协商：两代协议的分水岭

这是 2026 年读 MCP 教程最容易翻车的地方——**2026-07-28 版把协议从「有状态握手」重构成了「无状态自带」**，旧教程的写法没有死，但语义变了。两代都讲，先讲新的。

### 4.1 现行版（2026-07-28）：无状态 + `server/discover`

现行协议是**无状态**的：server 不从连接推断任何东西，**每个请求在 `params._meta` 里自带**协议版本、客户端身份、客户端能力：

```json
{
  "jsonrpc": "2.0", "id": 1, "method": "tools/list",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": { "name": "my-agent", "version": "1.0.0" },
      "io.modelcontextprotocol/clientCapabilities": { "elicitation": {} }
    }
  }
}
```

发现机制是 `server/discover` 请求（**每个 server 必须实现**）：client 一次拿到 server 支持的版本列表、能力声明和身份，响应带 `ttlMs`/`cacheScope` 可缓存提示，不必每次都发现。版本不匹配时 server 回 `UnsupportedProtocolVersionError` 并附上自己支持的版本，client 换版本重试。`server/discover` 是可选的——因为每个请求都自带 `_meta`，client 也可以直接发业务请求、错了再降级。

### 4.2 旧版（2025 系列）：有状态 + `initialize` 握手

2025 系列版本（2025-06-18 及更早）是**有状态**的：连接建立后 client 必须先发 `initialize` 请求（带 `protocolVersion`/`capabilities`/`clientInfo`），server 回自己的版本与能力，client 再发 `notifications/initialized` 通知，此后整个连接共享握手时协商出的状态。你见过的大多数 MCP 中文教程写的是这一代。

### 4.3 兼容现状（官方口径）

两代并存：现行官方 SDK 同时服务两类 client——以 TypeScript SDK 为例，`serveStdio()` 会自动与每个 client 协商协议代际，同一 server 既能答 2026-07-28 的 `server/discover`，也能答旧 client 的 `initialize`；官方 Inspector 工具用 `--protocol-era modern|legacy` 两种模式分别验证。**写新 server 直接用官方 SDK 就自动兼容两代；手撸协议才需要自己处理两套握手。**

## 五、三大原语：server 能给出什么

server 能暴露的原语只有三种，语义边界必须分清——选错原语是新手 server 最常见的设计错误：

| 原语 | 一句话 | 控制方 | 发现 / 使用方法 | 典型内容 |
|---|---|---|---|---|
| **Tools** | 可执行的动作，有副作用 | **模型**决定调用（host 侧通常要用户批准） | `tools/list` → `tools/call` | 查库、发消息、跑脚本 |
| **Resources** | 只读的数据源，无副作用 | **应用**决定读取（模型一般不主动读） | `resources/list` → `resources/read` | 文件内容、schema、配置 |
| **Prompts** | 用户触发的模板 | **用户**主动调用（如斜杠命令） | `prompts/list` → `prompts/get` | 预制工作流提示词 |

判定口诀：**动作用 tool，数据用 resource，模板用 prompt**。「读数据库表结构」看似读操作，但如果给模型自主调用，就是 tool；只是 host 启动时读一次，用 resource。

**Tools 的关键形状**（`tools/list` 返回的每个工具）：

```json
{
  "name": "weather_current",            // server 内唯一，调用的主键
  "title": "Weather Information",        // 人类可读显示名
  "description": "Get current weather…", // 给模型看的——这段话决定模型会不会用、用得对不对
  "inputSchema": {                       // JSON Schema，host 侧做参数校验
    "type": "object",
    "properties": { "location": { "type": "string" } },
    "required": ["location"]
  }
}
```

`tools/call` 的返回是 `content` 数组，元素类型可以是 `text` / `image` / `audio` / `resource_link` / `resource`——**多模态工具结果是一等公民**（截图工具直接回 image 块，与 [01.8 Computer Use](./01.8-ComputerUse与BrowserUse.md) 的截图回传呼应）。工具还可以带 `structuredContent` 字段返回结构化 JSON（机器可读通道），与文本 content 并行——一份数据两个通道：人读文本、程序读结构。

**注意：三个旧特性已在 2026-07-28 版弃用**，旧教程照抄会踩坑：

| 弃用特性 | 原用途 | 官方替代 |
|---|---|---|
| Roots | client 告诉 server 可操作的目录范围 | 目录/文件走工具参数、资源 URI 或 server 配置 |
| Sampling | server 反向请求 client 的模型做补全 | server 直接对接 LLM API，协议不再定义此通道 |
| Logging | server 向 client 推日志 | stdio server 写 stderr；HTTP server 用 OpenTelemetry |

## 六、传输层：stdio 与 Streamable HTTP

现行标准传输两种，按部署位置选：

| 维度 | stdio | Streamable HTTP |
|---|---|---|
| server 位置 | 本机，host 拉起子进程 | 远程，独立部署 |
| 通道 | stdin（收）/ stdout（发）/ stderr（日志） | HTTP POST（客户端→服务端），可选 SSE 流（服务端→客户端推送） |
| 生命周期 | 跟 host 走：host 起、host 停 | 独立存活，多 client 共享 |
| 鉴权 | 不需要（本地进程信任） | OAuth（官方推荐）、bearer token、API key、自定义 header |
| 典型场景 | 个人工具、本地文件系统、内网脚本 | SaaS 服务、团队共享、需要集中管控 |

**stdio 的头号红线：server 进程绝不许写 stdout**。stdout 是协议通道，一行 `print()` 就会插进 JSON-RPC 消息流把协议打碎——Python 的 `print()`、TS 的 `console.log()`、Java 的 `System.out.println()`、Go 的 `fmt.Println()` 全部禁止，日志一律走 stderr（`logging` 模块 / `console.error` / `log.Println`）。这个坑的特征是「server 莫名其妙连不上、日志里全是 JSON 解析错误」。

历史上还有第三种传输「HTTP+SSE」（双端点），已在 2025 系列版本里被 Streamable HTTP 取代弃用——现在看到「sse」字样的旧配置，能迁就迁。

## 七、通知：变更推送是订阅制的

工具清单不是握手后一成不变的。现行机制：client 发 `subscriptions/listen` 请求声明想订阅的事件类型（如 `toolsListChanged: true`），server 先回 `notifications/subscriptions/acknowledged` 确认，之后清单变化时在流上推 `notifications/tools/list_changed`（每条通知带 `subscriptionId` 关联到订阅请求）。client 收到后重新 `tools/list` 刷新。要点：通知是**尽力而为**的，重连可能丢，client 要靠轮询兜底保新鲜——订阅是优化，不是正确性依赖。

## 八、最小实现：一个带两个工具的 server

官方 Python SDK（`mcp` 2.0.0+，Python 3.10+）的最小形状，全部对照官方 build-server 教程（2026-11-17 核实）：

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

function createServer() {                          // 工厂：每个连接一个新实例（无状态协议的要求）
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

**测试**用官方 Inspector CLI，两代协议各跑一遍：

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
  → tools/list 拿到每个 server 的工具定义（name/description/inputSchema）
  → 合并进模型请求的 tools 数组（MCP 工具在模型眼里与本地函数无差别）

循环内（每轮模型响应）：
  模型发出 tool_use(name="weather_current", input={...})
  → 按 name 路由到对应 server 的 client
  → client 发 tools/call，拿回 content / structuredContent
  → 作为工具结果回填对话历史，进入下一轮

变更：
  订阅 tools/list_changed → 收到通知就重新 list，刷新模型的工具面
```

两个工程要点：①多 server 联邦时工具名可能撞——host 侧通常加前缀（形如 `mcp__<server>__<tool>`，Claude Code 就是这个形状）；②工具几十上百个时别全量注入（撑爆上下文还稀释选择精度），按会话相关性做渐进发现或分组加载。

## 十、安全面一句话

MCP 定义了「怎么接」，没定义「接进来的一定安全」——工具描述会被模型当指令读（描述投毒）、工具结果里的外部内容会进上下文（间接注入入口）、远程 server 的 OAuth scope 决定了它的破坏半径。这三条攻击面的展开，见 [07-Agent 安全](./07-Agent安全.md)——那是接完 MCP 之后必读的下一站。

## 怎么验证

1. 把上面的 weather server 跑起来，Inspector 两代模式各 list 一次——两代都出工具，兼容性才算过关。
2. 在 server 里故意加一行 `print("hello")`，观察 host 连接立刻报 JSON 解析错误——亲手踩一次 stdout 红线，比读三遍文档记得牢（踩完删掉）。
3. 改工具的 docstring（比如故意写歪描述），重新连接后让模型选工具，看它选错——体会「description 就是给模型的 UI」这句话的分量。
4. 在自己的 Agent 循环里接一个真 server，完整走一遍 list → call → 结果回填。

## 关联篇目

- [01 最小可用 Agent](./01-最小可用Agent.md) / [02 ReAct 循环与工具编排](./02-ReAct循环与工具编排.md)：本篇接线的宿主循环。
- [05.5 A2A 与 Agent 协作协议](./05.5-A2A与Agent协作协议.md)：MCP 解决「Agent↔工具」，A2A 解决「Agent↔Agent」，两篇对照读。
- [07-Agent 安全](./07-Agent安全.md)：MCP 打开的能力面也是攻击面。
- [claude-code/06-MCP](../claude-code/06-MCP.md)：在 Claude Code 里配置 MCP 的使用视角（四传输、OAuth、超时细节）。

## 官方源

- MCP 官方文档 · Architecture（两层结构 / 三原语 / 无状态与发现 / 弃用清单）：https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture （2026-11-17 核实）
- MCP 官方文档 · Build a server（Python MCPServer / TypeScript registerTool / Inspector 两代验证）：https://modelcontextprotocol.io/docs/2026-07-28/develop/build-server （2026-11-17 核实）
- MCP 规范（版本修订与向后兼容）：https://modelcontextprotocol.io/specification/latest （2026-11-17 核实）
- 官方参考 server 实现：https://github.com/modelcontextprotocol/servers

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
