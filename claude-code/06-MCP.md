# MCP（外部连接）

> Model Context Protocol——开放协议，让 CC 连外部工具和数据源（数据库、GitHub、Figma、Sentry、Notion），相当于给 AI 装「USB 口」。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md) | Skills 与 MCP 精选见 [13-Skills与MCP精选](./13-Skills与MCP精选.md)
>
> 对照 [code.claude.com/docs/zh-CN/mcp](https://code.claude.com/docs/zh-CN/mcp) 核实，核实日期 **2026-08-27**；CC 版本以官方为准。

**① 一句话**：MCP（Model Context Protocol）是一个开放协议，让 CC 能连外部工具和数据源——数据库、GitHub、Figma、Sentry、Notion……相当于给 AI 装「USB 口」，想接什么插什么。（2025 年 12 月 Anthropic 已把 MCP 捐给 Linux 基金会，成行业标准。）

**② 为什么需要**：没 MCP 时，你要把外部数据（issue 内容、监控图表、设计稿）手动复制粘进对话；有 MCP 后，CC 直接读那个系统、甚至往里写（建 issue、改 Figma）。凡是「我老是从 X 工具复制东西到对话里」的场景，就该接 MCP。

**③ 第一次怎么用**——两种接入方式：

**方式 A：CLI 加远程 HTTP 服务（最简单）**

```bash
# 例：接 Notion（远程 HTTP）
claude mcp add --transport http notion https://mcp.notion.com/mcp

# 看已装的
claude mcp list
claude mcp get notion
```

**方式 B：写 `.mcp.json`（项目共享，进 Git）**

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "."]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_PERSONAL_ACCESS_TOKEN}" }
    }
  }
}
```

**④ 三种作用域（优先级高 → 低）**：

| 作用域 | 存储位置 | 适用 | 是否进 Git |
|---|---|---|---|
| Local | `~/.claude.json` 项目条目 | 含 API Key、私有配置 | 否 |
| Project | 项目根 `.mcp.json` | 团队共享 | 是 |
| User | `~/.claude.json` 全局 | 个人跨项目常用 | 否 |

> **优先级完整链**：Local → Project → User → 插件提供 → claude.ai connectors（高 → 低）。同名服务器取最高优先级来源的**整条配置**，字段不合并；插件/connector 之间按端点匹配。

**⑤ 踩坑 / 注意**：

- **密钥绝不硬编码进 `.mcp.json`**——用 `${GITHUB_PERSONAL_ACCESS_TOKEN}` 引用环境变量，敏感配置放 Local 作用域。团队共享的 `.mcp.json` 里只放变量名，真值每人各自 export。
- **`${VAR}` 不生效**多半是：变量名大小写错 / 没 `export` / 终端没重启。先在 shell 里 `echo $VAR` 验证。
- **`claude mcp test` 和 `claude mcp restart` 不存在**——测试用 `claude mcp get <name>`，重启就退出 CC 重开。
- **`.mcp.json` 里 `url` 漏写 `"type"` 会静默跳过**——带 `url` 但没写 `"type": "http"/"sse"/"ws"` 的条目被当成 stdio 服务器读，连不上也不报错、只是跳过；补上 `type` 就好。
- **服务器名别用官方保留名**：`workspace`、`claude-in-chrome`、`computer-use`、`Claude Preview`、`Claude Browser` 注册不上；名字也只允许字母、数字、连字符、下划线。
- **传输类型对包管理器**：Node 服务用 `npx -y`，Python 服务用 `uvx`（如 SQLite MCP）；别串。
- **配大量 MCP 时注意上下文**：让低频的走默认 ToolSearch 懒加载（省 95% 上下文），只有高频核心 MCP 设 `"alwaysLoad": true`。
- **调试 MCP** 用 `npx @modelcontextprotocol/inspector node ./dist/index.js`，访问 `http://127.0.0.1:6274` 看每个工具的请求/响应。

> **最佳实践**：含 Key 放 Local，团队必需放 Project，个人常用放 User。配 5 个以上就要开始用懒加载管理上下文预算。

![图：MCP 三种传输方式与三种作用域](../assets/mcp-transport.png)

---

## 四种传输方式对照

> 对照 [code.claude.com/docs/zh-CN/mcp](https://code.claude.com/docs/zh-CN/mcp) 核实，核实日期 **2026-08-27**。

| 传输方式 | 命令 | 推荐度 | 重连策略 | 备注 |
|---|---|---|---|---|
| **stdio** | `claude mcp add [opts] <name> -- <command> [args...]`（命令和参数用 `--` 分隔） | 本地进程首选 | **不自动重连**（本地进程，崩了就崩了） | CC 在子进程环境设 `CLAUDE_PROJECT_DIR` 指向项目根；`${CLAUDE_PROJECT_DIR}` 在 `.mcp.json` 里需带默认值 `${CLAUDE_PROJECT_DIR:-.}` |
| **http** | `claude mcp add --transport http <name> <url>` | **远程首选（推荐）** | 指数退避，**最多 5 次**（1s 起，每次翻倍）；启动瞬时错误（5xx/拒绝/超时）额外重试 3 次（v2.1.121+） | 配置文件里别名 `streamable-http`，从服务器文档复制无需改；支持 OAuth、`--header`、`--transport` |
| **sse** | `claude mcp add --transport sse <name> <url>` | **已弃用** | 同 http | 能用 http 就别用 sse |
| **ws**（WebSocket） | 只能 `claude mcp add-json` 加（`{"type":"ws",...}`） | 仅需主动推送事件时 | 同 http | `--transport` **不**接受 `ws`；**不**支持 OAuth，只能 `headers` 传静态令牌或 `headersHelper` 生成 |

> `type:"ws"` 条目接受和 `http` 一样的 `url`/`headers`/`headersHelper`/`timeout`/`alwaysLoad` 字段。

## stdio 服务器的项目根：`CLAUDE_PROJECT_DIR`

CC 给生成的 stdio 服务器**进程环境**注入 `CLAUDE_PROJECT_DIR`（指向项目根，和 hooks 收到的是同一个）。在服务器进程里读取：Node `process.env.CLAUDE_PROJECT_DIR`、Python `os.environ["CLAUDE_PROJECT_DIR"]`。服务器也可调 MCP `roots/list` 拿启动 CC 的目录。

> 注意：这个变量设在**服务器进程**环境，不在 CC 自己的环境里。所以在 `.mcp.json` 的 `command`/`args` 里用 `${CLAUDE_PROJECT_DIR}` 引用要带默认值 `${CLAUDE_PROJECT_DIR:-.}`（**插件提供**的 MCP 配置直接替换、不需要默认值）。

## 环境变量默认值语法

`.mcp.json` 支持环境变量展开，可在 `command`/`args`/`env`/`url`/`headers` 里用：

- `${VAR}` —— 展开成 `VAR` 的值（未设且无默认值 → CC 解析失败）
- `${VAR:-default}` —— 设了用 `VAR`，没设用 `default`

## OAuth 登录（远程 HTTP/SSE 服务器必经）

> 对照 [code.claude.com/docs/zh-CN/mcp](https://code.claude.com/docs/zh-CN/mcp) 核实，核实日期 **2026-08-27**。

很多云 MCP 服务器（Notion、Sentry、Slack 等）要 OAuth。CC 见到 `401`/`403` 就把该服务器标成「需认证」，从 v2.1.193 起启动时也通知。

| 手段 | 作用 | 版本 |
|---|---|---|
| `/mcp` 面板 → 选服务器 → **Authenticate** | 会话内跑 OAuth 流程 | — |
| `claude mcp login <name>` | **从 shell 直接跑 OAuth**，不用进会话 | v2.1.186+ |
| `claude mcp logout <name>` | 清除存储的凭据 | v2.1.186+ |
| `--no-browser`（login） | 无本地浏览器时（SSH/无显示 Linux）打印授权 URL，手动开 URL 后把重定向地址粘回来；要交互终端用 `ssh -t` | v2.1.191+ |
| `--callback-port <PORT>`（add） | 固定 OAuth 回调端口到 `http://localhost:PORT/callback`，匹配服务器预先注册的重定向 URI（可单独用走动态注册，或配 `--client-id` 用预配置凭据） | — |
| `--client-id` / `--client-secret`（add） | 服务器不支持动态客户端注册（CIMD）时用预配置凭据 | — |
| `MCP_CLIENT_SECRET`（env） | 同上，把 secret 放环境变量 | — |

仅对 **HTTP / SSE** 有效（ws 不支持 OAuth）。服务器配了 `headers.Authorization` 被拒 → CC 报连接失败，**不**回退 OAuth。

**OAuth 相关配置字段**（写在 `.mcp.json` 的服务器条目里 `oauth` 对象）：

| 字段 | 作用 |
|---|---|
| `authServerMetadataUrl` | 覆盖默认元数据发现（默认先查 RFC 9728 `/.well-known/oauth-protected-resource`，回退 RFC 8414 `/.well-known/oauth-authorization-server`）；URL 须 `https://` |
| `scopes` | 固定授权范围（空格分隔字符串，如 `"channels:read chat:write"`）；若服务器公开 `offline_access` 会自动附加以支持令牌刷新 |

## 超时配置（6 层）

| 层 | 配置 | 作用 | 默认 / 备注 |
|---|---|---|---|
| 1. 启动超时 | `MCP_TIMEOUT`（env） | MCP 服务器**启动**连接超时 | — |
| 2. 单工具超时 | `.mcp.json` 条目 `timeout`（毫秒） | 每个工具调用的硬时钟上限；进度通知**不**延长它 | **< 1000 会被忽略**回退默认；HTTP/SSE 首字节预算至少 60s |
| 3. 全局工具超时 | `MCP_TOOL_TIMEOUT`（env） | 所有 MCP 工具调用的全局上限，单服务器 `timeout` 盖掉它 | 默认约 28 小时（形同无上限）；值 ≥60s 会抬高 HTTP/SSE 首字节预算 |
| 4. 输出 token 上限 | `MAX_MCP_OUTPUT_TOKENS`（env） | 单个工具输出最大 token 数 | **默认 25000**；超 10000 会给警告；声明 `anthropic/maxResultSizeChars` 的工具走自己的上限（文本内容不受此变量约束） |
| 5. 空闲超时 | `CLAUDE_CODE_MCP_TOOL_IDLE_TIMEOUT`（env，毫秒） | 工具调用若 N 分钟没响应/进度就中止 | v2.1.187+，**默认 5 分钟**（HTTP/SSE/ws/connector），**stdio 默认 30 分钟**；设 `0` 关掉 |
| 6. 自动后台化 | `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS`（env，毫秒） | 主会话里长时间跑的 MCP 调用自动挪后台，不卡当前对话 | 默认 2 分钟；设 `0` 关掉（`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1` 一并关） |

## ToolSearch（懒加载，默认开启）

> 对照 [code.claude.com/docs/zh-CN/mcp](https://code.claude.com/docs/zh-CN/mcp) 核实，核实日期 **2026-08-27**。

默认 MCP 工具**懒加载**——启动只加载工具名和服务器说明，Claude 用搜索工具按需发现相关工具（省上下文）。CC 不限工具数，实际限是上下文窗口。

`ENABLE_TOOL_SEARCH` 取值：

| 值 | 行为 |
|---|---|
| **未设置** | 全部懒加载；但 **Vertex AI** 或 `ANTHROPIC_BASE_URL` 指非第一方主机时回退预加载 |
| `true` | 强制全部懒加载（即使在 Vertex AI / 代理后也发 beta 头；不支持 `tool_reference` 的代理或老模型会请求失败） |
| `auto` | 阈值模式：工具 ≤ 上下文窗口 10% 就预加载，否则懒加载 |
| `auto:N` | 阈值模式，自定义百分比（`N` 是 0–100，如 `auto:5`） |
| `false` | 全部预加载，不懒加载 |

**豁免懒加载**：服务器配置里写 `"alwaysLoad": true`，该服务器的**每个工具**启动时就进上下文（v2.1.121+，所有传输类型；MCP 服务器也可在工具 `_meta` 里标 `"anthropic/alwaysLoad": true` 单个豁免）。**代价**：设 `alwaysLoad:true` 会**阻塞启动**直到该服务器连上（上限 5 秒连接超时），其他服务器继续后台连。

**禁用 ToolSearch 工具本身**：`{"permissions":{"deny":["ToolSearch"]}}`。

> 工具描述和服务器说明会被截断到每个 2KB——写服务器说明要说清「处理的任务类别 / Claude 何时搜我的工具 / 关键功能」，开头放关键信息。

## `headersHelper`（企业 SSO / Kerberos / 短期令牌）

> 对照 [code.claude.com/docs/zh-CN/mcp](https://code.claude.com/docs/zh-CN/mcp) 核实，核实日期 **2026-08-27**。

服务器用 OAuth 以外的认证（Kerberos、短期令牌、内部 SSO）时，用 `headersHelper` 在**每次连接**时跑命令生成请求头（v2.1.195+，所有传输类型；插件服务器要求 v2.1.195+）。

```json
{
  "mcpServers": {
    "internal-api": {
      "type": "http",
      "url": "https://mcp.internal.example.com",
      "headersHelper": "/opt/bin/get-mcp-auth-headers.sh"
    }
  }
}
```

- 命令须往 **stdout** 写一个 JSON 对象（字符串键值对），shell 里跑，**10 秒超时**。
- 动态头**覆盖**同名静态 `headers`；**无缓存**（脚本自负令牌重用）。
- 工具调用返回 401/403 时（v2.1.193+）自动**重跑 helper** 用新头重连、重试一次；仍失败才标「需认证」。
- CC 执行 helper 时注入的环境变量：`CLAUDE_CODE_MCP_SERVER_NAME`、`CLAUDE_CODE_MCP_SERVER_URL`、`CLAUDE_PLUGIN_ROOT`（仅插件服务器）；插件服务器的 helper 工作目录设为插件根目录。

## CC 当 MCP 服务器（`claude mcp serve`）

把 CC 自己当 stdio MCP 服务器，让别的应用（如 Claude Desktop）连：

```bash
# 启动 CC 作为 stdio MCP 服务器
claude mcp serve
```

Claude Desktop 配置（`claude_desktop_config.json`）：

```json
{
  "mcpServers": {
    "claude-code": {
      "type": "stdio",
      "command": "claude",
      "args": ["mcp", "serve"],
      "env": {}
    }
  }
}
```

## MCP 资源与提示

- **MCP 资源**用 `@` 提及引用，语法 `@<server>:<protocol>://<path>`（和引用文件一样）。
- **MCP 提示**当命令用，调用形式 `/mcp__<server>__<prompt>`。
- **从 Claude Desktop 导入**（macOS / WSL）：`claude mcp add-from-claude-desktop`。

> MCP 有四种传输类型：**stdio**（本地进程）、**http**（远程，推荐，配置里别名 `streamable-http`）、**sse**（已弃用，能用 http 就别用）、**ws**（WebSocket，只能用 `claude mcp add-json` 加）。官方插件市场（[claude.com/plugins](https://claude.com/plugins) 一键装 GitHub、Slack、Sentry 等连接器）。完整管理命令见 [`12-命令速查表.md` 第 6 节](./12-命令速查表.md#6-mcp外部工具接入)。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
