# CLI 子命令与 SDK（自动化 / 编程）

> OpenCode 的 **CLI 全套子命令（含 headless serve）+ JS/TS SDK（编程控制）**。CI/自动化/构建自定义客户端必看。
>
> 命令速查见 [12-命令速查表](./12-命令速查表.md)。
>
> 对照 [opencode.ai/docs/zh-cn/cli](https://opencode.ai/docs/zh-cn/cli) + [sdk](https://opencode.ai/docs/zh-cn/sdk) 核实，核实日期 2026-07-09。

## 一、CLI 子命令总表

| 子命令 | 作用 |
|---|---|
| `opencode` / `opencode tui` | 启动 TUI（默认）|
| `opencode run` | 非交互执行（`--attach`/`--format json`/`--auto`）|
| `opencode serve` | 启动 **headless HTTP 服务器**（API/SDK 接入）|
| `opencode web` | 启动带 **Web 界面**的 headless 服务器 |
| `opencode acp` | 启动 **ACP（Agent Client Protocol）**服务器（IDE 集成，nd-JSON over stdin/stdout）|
| `opencode attach <url>` | 连到 serve/web 后端（TUI 配远程后端）|
| `opencode agent` | `create` / `list` 管理代理 |
| `opencode auth` | `login` / `list` / `logout` 管理凭据 |
| `opencode mcp` | `add` / `list` / `auth` / `logout` / `debug` 管理 MCP |
| `opencode models [provider]` | 列模型（`--refresh`/`--verbose`）|
| `opencode session list` | 列会话（`--max-count`/`--format`）|
| `opencode github` | `install` / `run` GitHub 代理（`--event`/`--token`）|
| `opencode stats` | Token 用量与成本（`--days`/`--tools`/`--models`/`--project`）|
| `opencode export [sessionID]` | 导出会话 JSON |
| `opencode import <file\|url>` | 从 JSON 或 opncd.ai 分享链接导入 |
| `opencode upgrade [target]` | 升级（`--method`）|
| `opencode uninstall` | 卸载（`--keep-config`/`--keep-data`/`--dry-run`/`--force`）|

**全局标志**：`--help`/`-h`、`--version`/`-v`、`--print-logs`、`--log-level`。

> 官网注明 `--help` 不列全，以 [cli 页](https://opencode.ai/docs/zh-cn/cli) 为准。

## 二、headless 自动化（serve + SDK）

`opencode serve` 启动 HTTP 服务器，SDK / 外部程序通过 API 控 OpenCode（无 TUI）：

```bash
opencode serve --port 4096 --hostname 0.0.0.0 --mdns --cors
# --mdns: 局域网发现  --cors: 允许跨域  认证: OPENCODE_SERVER_PASSWORD
```

**ACP**（Agent Client Protocol）：`opencode acp` 给 IDE 当后端（nd-JSON over stdin/stdout），VS Code 等扩展用这个。

## 三、SDK（@opencode-ai/sdk）

类型安全的 JS/TS 客户端，编程控制 OpenCode。

```bash
npm install @opencode-ai/sdk
```

**两种客户端**：

```typescript
// 1. 服务器+客户端一体（启动 server 并连接）
import { createOpencode } from "@opencode-ai/sdk"
const opencode = await createOpencode()

// 2. 仅客户端（连已运行的 server）
import { createOpencodeClient } from "@opencode-ai/sdk"
const client = createOpencodeClient({ baseUrl: "http://localhost:4096" })
```

**结构化输出**（让模型返回验证过的 JSON）：

```typescript
const result = await client.session.prompt(sessionId, {
  message: "提取所有 TODO",
  format: { type: "json_schema", schema: { /* JSON Schema */ } }
})
```

**API 命名空间**（全部类型安全）：

| 命名空间 | 主要方法 |
|---|---|
| `global` | `health()` |
| `app` | `log()` / `agents()` |
| `project` | `list()` / `current()` |
| `config` | `get()` / `providers()` |
| `session` | `list`/`get`/`create`/`delete`/`messages`/`prompt`/`command`/`shell`/`revert`/`share`/`summarize` 等 ~17 个 |
| `find` | `text` / `files` / `symbols` |
| `file` | `read` / `status` |
| `tui` | `appendPrompt` / `submitPrompt` / `executeCommand` / `openModels` 等 |
| `auth` | `set()` |
| `event` | `subscribe()` SSE 事件流 |

## 四、Plugin 里用 SDK

[10-Plugin](./10-Plugin.md) 的 Plugin 函数收到 `client`（就是 OpenCode SDK），可在 hook 里调 SDK 查会话/发 prompt。SDK 是 Plugin 编程能力的底座。

## 参考来源

- [CLI](https://opencode.ai/docs/zh-cn/cli) · [SDK](https://opencode.ai/docs/zh-cn/sdk)
