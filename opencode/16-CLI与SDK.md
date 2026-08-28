# CLI 子命令与 SDK（自动化 / 编程）

> OpenCode 的 **CLI 全套子命令（含 headless serve）+ JS/TS SDK（编程控制）**。CI/自动化/构建自定义客户端必看。
>
> 命令速查见 [12-命令速查表](./12-命令速查表.md)。
>
> 对照 [opencode.ai/docs/zh-cn/cli](https://opencode.ai/docs/zh-cn/cli) + [sdk](https://opencode.ai/docs/zh-cn/sdk) 核实，核实日期 2026-08-27。

## 一、CLI 子命令总表

| 子命令 | 作用 |
|---|---|
| `opencode` / `opencode tui` | 启动 TUI（默认）|
| `opencode run` | 非交互执行（`--format json`/`--auto`/`--attach`；还可 `--model`、`--agent`、`-c` 续上次会话、`--file` 带附件、`--variant` 调推理强度）|
| `opencode serve` | 启动 **headless HTTP 服务器**（API/SDK 接入）|
| `opencode web` | 启动带 **Web 界面**的 headless 服务器 |
| `opencode acp` | 启动 **ACP（Agent Client Protocol）**服务器（IDE 集成，nd-JSON over stdin/stdout）|
| `opencode attach <url>` | 连到 serve/web 后端（TUI 配远程后端）|
| `opencode plugin <module>` | 安装插件并更新配置（别名 `plug`，`--global`/`--force`）|
| `opencode pr <number>` | 拉取并 checkout 一个 GitHub PR 分支，然后直接跑 OpenCode |
| `opencode agent` | `create` / `list` 管理代理 |
| `opencode auth` | `login` / `list` / `logout` 管理凭据 |
| `opencode mcp` | `add` / `list` / `auth` / `logout` / `debug` 管理 MCP |
| `opencode models [provider]` | 列模型（`--refresh`/`--verbose`）|
| `opencode session list` | 列会话（`--max-count`/`--format`）|
| `opencode github` | `install` / `run` GitHub 代理（`--event`/`--token`）|
| `opencode stats` | Token 用量与成本（`--days`/`--tools`/`--models`/`--project`）|
| `opencode export [sessionID]` | 导出会话 JSON |
| `opencode import <file\|url>` | 从 JSON 或 opncd.ai 分享链接导入 |
| `opencode db` | 数据库工具（`opencode db path` 打数据库路径，`--format json\|tsv`）|
| `opencode debug` | 调试 / 排障工具入口 |
| `opencode upgrade [target]` | 升级（`--method`：curl/npm/pnpm/bun/brew）|
| `opencode uninstall` | 卸载（`--keep-config`/`--keep-data`/`--dry-run`/`--force`）|

**全局标志**：`--help`/`-h`、`--version`/`-v`、`--print-logs`、`--log-level`（DEBUG/INFO/WARN/ERROR）、`--pure`（不加载外部插件，排插件问题第一步）。

> 官网注明 `--help` 不列全，以 [cli 页](https://opencode.ai/docs/zh-cn/cli) 为准。

## 二、headless 自动化（serve + SDK）

`opencode serve` 启动 HTTP 服务器，SDK / 外部程序通过 API 控 OpenCode（无 TUI）：

```bash
opencode serve --port 4096 --hostname 0.0.0.0 --mdns --cors
# --mdns: 局域网发现  --cors: 允许跨域  认证: OPENCODE_SERVER_PASSWORD（HTTP Basic，用户名默认 opencode）
```

**什么时候用 CLI 不用 TUI**：CI 里跑 lint/单测、定时批量改文件、脚本批量对多会话提问——这些 `opencode run` 一把梭；要当「服务」长期挂后台供别的程序调，用 `serve` + SDK。**我推荐**：写自动化优先 `createOpencodeClient` 连已跑的 serve，比每次起整套 server 省心。

![图：opencode serve + SDK 接入架构](../assets/oc-serve-sdk.png)
*图：`opencode serve` 是 headless 核心，SDK 客户端 / CLI attach / HTTP 请求都挂到这一个服务上——CI 与脚本免冷启动。*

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
// 可传 hostname/port/timeout/config 等；server 地址在 opencode.server.url，用完 opencode.server.close()

// 2. 仅客户端（连已运行的 server）
import { createOpencodeClient } from "@opencode-ai/sdk"
const client = createOpencodeClient({ baseUrl: "http://localhost:4096" })
```

> 脚本选哪种：要跑一次性批处理就 `createOpencode`（server 一起起）；要挂进已有的 `serve` 就 `createOpencodeClient`。

**结构化输出**（让模型返回验证过的 JSON）：

```typescript
const result = await client.session.prompt(sessionId, {
  message: "提取所有 TODO",
  format: { type: "json_schema", schema: { /* JSON Schema */ } }
})
```

- 模型内部走 `StructuredOutput` 工具校验，校验失败会重试（`retryCount` 默认 2）再返回 JSON
- 取结果用 `result.data.info.structured_output`；schema 写得越严（用 `required`、给字段写描述），一次通过的几率越高

**API 命名空间**（全部类型安全，类型由 server 的 OpenAPI 规范生成）：

| 命名空间 | 主要方法 |
|---|---|
| `global` | `health()` |
| `app` | `log()` / `agents()` |
| `project` | `list()` / `current()` |
| `path` | `get()` 取当前路径 |
| `config` | `get()` / `providers()` |
| `session` | `list`/`get`/`children`/`create`/`delete`/`init`（分析项目生成 AGENTS.md）/`abort`/`share`/`summarize`/`messages`/`prompt`/`command`/`shell`/`revert` 等 18+ 个 |
| `find` | `text` / `files` / `symbols` |
| `file` | `read` / `status` |
| `tui` | `appendPrompt` / `submitPrompt` / `executeCommand` / `openModels` 等 |
| `auth` | `set()` |
| `event` | `subscribe()` SSE 事件流 |

## 四、Plugin 里用 SDK

[10-Plugin](./10-Plugin.md) 的 Plugin 函数收到 `client`（就是 OpenCode SDK），可在 hook 里调 SDK 查会话/发 prompt。SDK 是 Plugin 编程能力的底座。

## 参考来源

- [CLI](https://opencode.ai/docs/zh-cn/cli) · [SDK](https://opencode.ai/docs/zh-cn/sdk)

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
