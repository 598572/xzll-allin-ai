# MCP（外部连接）

> Model Context Protocol——开放协议，让 CC 连外部工具和数据源（数据库、GitHub、Figma、Sentry、Notion），相当于给 AI 装「USB 口」。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md)
>
> 对照 [code.claude.com/docs/zh-CN/mcp](https://code.claude.com/docs/zh-CN/mcp) 核实，核实日期 **2026-08-27**；CC 版本以官方为准。**2026-11-24 复核**：对照官方 [MCP 参考页（英文页）](https://code.claude.com/docs/en/mcp) 与 [MCP quickstart](https://code.claude.com/docs/en/mcp-quickstart)（抓取 2026-11-23），纠正 4 处漂移——`url` 漏写 `type` 是报错不是静默跳过、stdio 服务器在 `-p` / SDK 里会按需重启、重连不必退出 CC、`${VAR}` 缺失是告警后照常加载；补全 `claude mcp add` 全部写法、状态一览、`.mcp.json` 审批与工作区信任、重连策略、客户端运行时、自动后台化与 troubleshooting 速查表。

**① 一句话**：MCP（Model Context Protocol）是一个开放协议，让 CC 能连外部工具和数据源——数据库、GitHub、Figma、Sentry、Notion……相当于给 AI 装「USB 口」，想接什么插什么。（2025 年 12 月 Anthropic 已把 MCP 捐给 Linux 基金会，成行业标准。）

**② 为什么需要**：没 MCP 时，你要把外部数据（issue 内容、监控图表、设计稿）手动复制粘进对话；有 MCP 后，CC 直接读那个系统、甚至往里写（建 issue、改 Figma）。凡是「我老是从 X 工具复制东西到对话里」的场景，就该接 MCP。官方列的典型用法：

| 场景 | 直接对 CC 说 |
|---|---|
| 照 issue 实现功能 | 「实现 JIRA issue ENG-4521 描述的功能，并在 GitHub 建 PR」 |
| 分析监控数据 | 「查 Sentry 和 Statsig，看 ENG-4521 这个功能的用量」 |
| 查数据库 | 「基于我们的 PostgreSQL，随机找 10 个用过 ENG-4521 功能的用户的邮箱」 |
| 结合设计稿 | 「按 Slack 里新发的 Figma 设计稿，更新我们的标准邮件模板」 |
| 自动化流程 | 「给这 10 个用户各建一封 Gmail 草稿，邀请他们参加新功能的反馈会」 |
| 响应外部事件 | MCP 服务器还能当频道（channel）往会话里推消息——你不在时，Claude 也能响应 Telegram 消息、Discord 聊天、webhook 事件 |

**③ 第一次怎么用**——两种接入方式：

**方式 A：CLI 加服务器（跟着官方 quickstart 走）**

示例连的是 Claude Code 文档服务器——托管在云端、免认证、提供文档全文搜索，最适合验证接入流程。

```bash
# 1. 加服务器：在终端跑，不是在 claude 会话里
claude mcp add --transport http claude-code-docs https://code.claude.com/docs/mcp

# 2. 看状态
claude mcp list

# 3. 进会话用
claude
```

第 1 步成功会打印 `Added HTTP MCP server claude-code-docs with URL: https://code.claude.com/docs/mcp to local config`，再跟一行 `File modified:` 指出写了哪个文件。**`Added` 只代表配置写盘了，不代表连得上**，所以第 2 步不能省。第 3 步进去后点名让它用新服务器：

```text
Use the claude-code-docs server to look up what MCP_TIMEOUT does
```

平时不必点名服务器，Claude 自己会挑工具；这里点名是为了保证答案出自新服务器，而不是 web fetch 这类也能回答的内置工具。第一次调用会弹权限，批准即可。输出里的工具调用带着 `claude-code-docs` 这个服务器名——这就是「答案来自 MCP」的凭证。用完想删：

```bash
claude mcp remove claude-code-docs
# Removed MCP server "claude-code-docs" from local config
```

另外两种常见形态，同样是「加 → 查状态 → 用」：

| 形态 | 命令 | 预期 |
|---|---|---|
| 本地 stdio（Playwright） | `claude mcp add playwright -- npx -y @playwright/mcp@latest` | 打印 `Added stdio MCP server playwright with command: npx -y @playwright/mcp@latest to local config`。首次 `claude mcp list` 可能是 `✘ Failed to connect`——`npx` 还在下载包，等一下再查 |
| 需要登录（Sentry） | `claude mcp add --transport http sentry https://mcp.sentry.dev/mcp` | 列表里是 `! Needs authentication`，正常。进 `/mcp` 选 `sentry` → **Authenticate**，浏览器里授权 |
| 静态令牌 | 加的时候带 `--header "Authorization: Bearer <token>"` | 不走 OAuth |

Playwright 需要 Node.js 18 以上，驱动的是本机已装的 Chrome；要换浏览器，在包名后加 `--browser firefox`。工具调用在输出里标成 `playwright` 加动作名（如 `browser_navigate`）。

**方式 B：写 `.mcp.json`（项目共享，进 Git）**

```json
{
  "mcpServers": {
    "claude-code-docs": {
      "type": "http",
      "url": "https://code.claude.com/docs/mcp"
    },
    "playwright": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@playwright/mcp@latest"]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_PERSONAL_ACCESS_TOKEN}" }
    }
  }
}
```

放在项目根，提交进版本库。队友 clone 下来启动 CC 会看到批准提示，批准后服务器对他们也生效。三个作用域用的条目格式都一样，手写最值得写的就是这个 `.mcp.json`——它进仓库，等于团队的配置即代码。

**④ 三种作用域（优先级高 → 低）**：

| 作用域 | 存储位置 | 适用 | 是否进 Git |
|---|---|---|---|
| Local | `~/.claude.json` 项目条目 | 含 API Key、私有配置 | 否 |
| Project | 项目根 `.mcp.json` | 团队共享 | 是 |
| User | `~/.claude.json` 全局 | 个人跨项目常用 | 否 |

> **优先级完整链**：Local → Project → User → 插件提供 → claude.ai connectors（高 → 低）。同名服务器取最高优先级来源的**整条配置**，字段不合并；插件/connector 之间按端点匹配。

**⑤ 踩坑 / 注意**：

- **密钥绝不硬编码进 `.mcp.json`**——用 `${GITHUB_PERSONAL_ACCESS_TOKEN}` 引用环境变量，敏感配置放 Local 作用域。团队共享的 `.mcp.json` 里只放变量名，真值每人各自 export。
- **带 `url` 的条目必须写 `type`**——没写会被 CC 当成 stdio 服务器，直接跳过并报 `MCP server "<name>" has a "url" but no "type"; add "type": "http" (or "sse" / "ws") to this entry`。
- **服务器名别用官方保留名**：`workspace`、`claude-in-chrome`、`computer-use`、`Claude Preview`、`Claude Browser`——配置里写了会在加载时被跳过并提示改名，`claude mcp add` 直接报错拒绝；名字也只允许字母、数字、连字符、下划线。
- **传输类型对包管理器**：Node 服务用 `npx -y`，Python 服务用 `uvx`（如 SQLite MCP）；别串。
- **配大量 MCP 时注意上下文**：让低频的走默认 ToolSearch 懒加载（省 95% 上下文），只有高频核心 MCP 设 `"alwaysLoad": true`。不用的服务器及时删——每个连着的服务器都占上下文，因为它的工具名和服务器说明会进每个会话。
- **调试 MCP** 用 `npx @modelcontextprotocol/inspector node ./dist/index.js`，访问 `http://127.0.0.1:6274` 看每个工具的请求/响应。

> **最佳实践**：含 Key 放 Local，团队必需放 Project，个人常用放 User。配 5 个以上就要开始用懒加载管理上下文预算。

![图：MCP 三种传输方式与三种作用域](../assets/mcp-transport.png)

---

## 去哪找服务器、怎么自建

| 要做的事 | 怎么做 |
|---|---|
| 找现成的 | 官方 Anthropic Directory（<https://claude.ai/directory>）里是审过的连接器，用的是和 CC 同一套 MCP 基础设施——列出的远程服务器都能用 `claude mcp add` 加。官方插件市场（[claude.com/plugins](https://claude.com/plugins)）能一键装 GitHub、Slack、Sentry 等连接器 |
| 让 Claude 帮你搭 | 装官方 `mcp-server-dev` 插件，跑它的构建 skill（见下） |
| 自己从头写 | 协议基础看 MCP 官方的 server 开发指南；认证、测试、提交 Directory 看 Claude 连接器开发文档 |

```text
/plugin install mcp-server-dev@claude-plugins-official
/mcp-server-dev:build-mcp-server
```

第二条会先问你的用途，然后生成一个远程 HTTP 或本地 stdio 服务器。VS Code 扩展和桌面端里走插件的安装入口，不用第一条命令。装不上按报错对号：`Marketplace "claude-plugins-official" not found` → 先 `/plugin marketplace add anthropics/claude-plugins-official` 再重试；`Plugin "<name>" not found in marketplace "claude-plugins-official"` → 本地市场目录可能过期，`/plugin marketplace update claude-plugins-official` 刷新后重试。安装摘要若提示 `Run /reload-plugins to apply.`，CC 会替你跑 reload；reload 提示下一条消息会重读对话时，用 `/reload-plugins --force`。

> **接之前先确认你信任这个服务器。** 会抓外部内容的服务器会把你暴露在 prompt 注入风险之下（官方 WARNING 原话）。插件机制见 [11-Plugins](./11-Plugins.md)。

## `claude mcp add` 全部写法

| 要加的东西 | 写法 |
|---|---|
| 远程 HTTP | `claude mcp add --transport http <name> <url>` |
| HTTP + Bearer 令牌 | `claude mcp add --transport http secure-api https://api.example.com/mcp --header "Authorization: Bearer your-token"` |
| 远程 SSE | `claude mcp add --transport sse <name> <url>`，如 `claude mcp add --transport sse asana https://mcp.asana.com/sse` |
| SSE + 认证头 | `claude mcp add --transport sse private-api https://api.company.com/sse --header "X-API-Key: your-key-here"` |
| 本地 stdio | `claude mcp add [options] <name> -- <command> [args...]`，如 `claude mcp add --env AIRTABLE_API_KEY=YOUR_KEY --transport stdio airtable -- npx -y airtable-mcp-server` |
| WebSocket（及其他 JSON 写法） | `claude mcp add-json events-server '{"type":"ws","url":"wss://mcp.example.com/socket","headers":{"Authorization":"Bearer YOUR_TOKEN"}}'` |
| 从 Claude Desktop 搬 | `claude mcp add-from-claude-desktop`（macOS / WSL） |

短参数对照：

| 参数 | 短写 | 说明 |
|---|---|---|
| `--transport` | `-t` | `http` / `sse` / `stdio`；不接受 `ws` |
| `--header` | `-H` | 请求头 |
| `--env KEY=value` | `-e` | 可重复多对 |
| `--scope` | `-s` | `local`（默认，只有你、只在当前项目）/ `project`（经 `.mcp.json` 共享给全项目）/ `user`（只有你、所有项目） |

**`--` 是 stdio 的生死线**：它把 CC 自己的选项（`--transport`、`--env`、`--scope`）和启动服务器的命令隔开，`--` 之后的一切原样交给服务器。`claude mcp add --transport stdio myserver -- npx server` 跑的是 `npx server`；`claude mcp add --env KEY=value --transport stdio myserver -- python server.py --port 8080` 跑的是 `python server.py --port 8080`，环境里带 `KEY=value`。不写 `--`，CC 会把 `--port` 这类服务器参数当成自己的选项去解析。

还有一个小坑：`--env` 接受多对 `KEY=value`，服务器名紧跟在 `--env` 后面会被当成又一对参数而报错。在 `--env` 和服务器名之间至少隔一个别的选项（如 `--transport stdio`），或者把 `--env` 放到服务器名后面：

```bash
claude mcp add example --env API_KEY=your-key -- npx -y @example/mcp-server
```

每条 `claude mcp add` / `claude mcp add-json` 成功都打印一行 `Added ...`。`claude mcp add` 在 PowerShell 和命令提示符里写法完全一样；进了 `claude` 会话则用 `/mcp` 管已加的服务器。

| 管理命令 | 作用 |
|---|---|
| `claude mcp list` | 列出全部服务器和健康状态 |
| `claude mcp get <name>` | 看单个服务器：状态、失败详情、定义在哪个作用域 |
| `claude mcp remove <name>` | 删除。同名存在于多个作用域时报 `exists in multiple scopes`，加 `--scope <scope>` 指定删哪个 |
| `claude mcp reset-project-choices` | 重置本项目的 `.mcp.json` 审批选择 |
| `claude mcp login <name>` / `claude mcp logout <name>` | 在 shell 里走 OAuth / 清除凭据 |
| `/mcp`（会话内） | 看状态、认证、重连、按项目禁用 |
| `/mcp reconnect all`（会话内，v2.1.284+） | 重试所有失败或需认证的服务器；更早版本打印 `MCP server "all" not found` |

完整管理命令见 [`12-命令速查表.md` 第 6 节](./12-命令速查表.md#6-mcp外部工具接入)。

## 四种传输方式对照

> 对照 [code.claude.com/docs/zh-CN/mcp](https://code.claude.com/docs/zh-CN/mcp) 与 [官方 MCP 参考页（英文页）](https://code.claude.com/docs/en/mcp) 核实，2026-08-27 首核、**2026-11-24 复核**。

| 传输方式 | 命令 | 何时用 | 重连策略 | 备注 |
|---|---|---|---|---|
| **stdio** | `claude mcp add [options] <name> -- <command> [args...]` | 本地进程：要动浏览器、文件系统、数据库 socket | 交互会话里进程挂了就标失败、不自动拉起，去 `/mcp` 选 **Reconnect**；`claude -p` 和 Agent SDK 里下次 Claude 调它的工具时自动重启 | CC 在子进程环境设 `CLAUDE_PROJECT_DIR` 指向项目根；`${CLAUDE_PROJECT_DIR}` 在 `.mcp.json` 里需带默认值 `${CLAUDE_PROJECT_DIR:-.}` |
| **http** | `claude mcp add --transport http <name> <url>` | **远程首选**，云服务支持最广 | 会话中途掉线：指数退避最多 5 次（1 秒起、每次翻倍），之后见下文；首次连接遇瞬时错误再重试 3 次 | 配置文件里别名 `streamable-http`，从服务器文档复制无需改；支持 OAuth、`--header`、`--transport` |
| **sse** | `claude mcp add --transport sse <name> <url>` | **已弃用**，仅当对方只提供 SSE 端点 | 同 http | v2.1.265+ 可以照常写 `--transport http`，CC 先试 HTTP、对方不接受再自动切 SSE |
| **ws**（WebSocket） | 只能 `claude mcp add-json`（`{"type":"ws",...}`） | 远程、且服务器要主动推送事件 | 首次连接失败不重试，`/mcp` 里 **Reconnect** | `--transport` **不**接受 `ws`；**不**支持 OAuth，只能 `headers` 传静态令牌或 `headersHelper` 生成；没有单请求计时器 |

> `type:"ws"` 条目接受和 `http` 一样的 `url` / `headers` / `headersHelper` / `timeout` / `alwaysLoad` 字段。服务器只应答请求的，用 HTTP——它支持 OAuth 和 `claude mcp add --transport`，ws 两者都不支持。

## 作用域：存在哪、怎么改

| 作用域 | 文件 | 谁能用 |
|---|---|---|
| `local`（默认） | `~/.claude.json` 里本项目的条目下 | 只有你、只在当前项目 |
| `project` | 项目根的 `.mcp.json` | 所有 clone 这个项目的人 |
| `user` | `~/.claude.json` 顶层 `mcpServers` 键 | 只有你、所有项目 |

Windows 上 `~/.claude.json` 是 `%USERPROFILE%\.claude.json`（通常是 `C:\Users\YourName\.claude.json`）；设了 `CLAUDE_CONFIG_DIR` 就改从那个目录读 `.claude.json`。`claude mcp get <name>` 能看出定义在哪个作用域。

**作用域在添加时就定死**，改作用域 = 删掉重加：

```bash
claude mcp remove claude-code-docs --scope local
# 自己所有项目可用（仍私有）
claude mcp add --scope user --transport http claude-code-docs https://code.claude.com/docs/mcp
# 共享给团队：写进项目根的 .mcp.json，记得提交
claude mcp add --scope project --transport http claude-code-docs https://code.claude.com/docs/mcp
```

local 作用域绑定的是你添加时所在的仓库根（不在 git 仓库里就是那个目录本身）。

## `.mcp.json` 项目级审批与工作区信任

`.mcp.json` 是唯一进 Git 的作用域，所以 CC 不让仓库自己给自己开绿灯（2026-11-24 核实）：

| 规则 | 内容 |
|---|---|
| 什么时候读 | 会话启动时读 `.mcp.json`，改完要退出重开。之前拒绝过、想重新看到提示，跑 `claude mcp reset-project-choices` 再重启 |
| 批准前 | `.mcp.json` 里的服务器显示 `⏸ Pending approval (run claude to approve)`；交互式跑 `claude` 审批 |
| 批准记在哪 | settings 里的 `enableAllProjectMcpServers`、`enabledMcpjsonServers`（批准）、`disabledMcpjsonServers`（拒绝） |
| 克隆下来的仓库不能自批 | `claude mcp list` / `claude mcp get` 只在**信任工作区之后**才读取「没进仓库的 settings 文件」里的批准。提交到项目 `.claude/settings.json` 的 `enableAllProjectMcpServers` / `enabledMcpjsonServers` 在未信任的目录里被忽略，服务器停在 `⏸ Pending approval`，不会被连上、也不做健康检查 |
| 未信任目录里仍生效的批准 | 你的用户级 `~/.claude/settings.json`、托管 settings、`--settings` 传入的 settings |
| 未跟踪的 `.claude/settings.local.json` | 它的批准也会被采用，但 CC 要跑 git 确认这个文件是否被跟踪，而这一步只在**受信任的目录**里做。从没信任过的目录里，CC 会等你过了信任对话框才应用；例外是你自己的配置主目录（home 目录，或其 `.claude` 被设为 `CLAUDE_CONFIG_DIR` 的目录）。v2.1.207 之前，从未信任的目录里也会直接应用 |
| 拒绝优先 | 任何 settings 文件里的 `disabledMcpjsonServers` 都会让服务器被拒，无论信任与否 |

格式错误的条目会被跳过、其余照常加载——跑 `claude mcp list` 看解析警告，它会点名出错的字段。带 `--mcp-config` 传入、在 `--output-format stream-json` 运行里被跳过的条目，会出现在 `system/init` 事件的 `mcp_server_errors` 字段里，脚本靠它就能发现「服务器压根没加载」（非交互用法见 [10-非交互CI](./10-非交互CI.md)）。

**禁用但不删除**：在 `/mcp` 面板里把服务器关掉，CC 就不再连它，配置保留，列表里标成 disabled。选择按项目记在 `~/.claude.json` 的两个列表里，每个服务器只查其中一个：

| 列表 | 性质 | 管谁 |
|---|---|---|
| `disabledMcpServers` | 选择退出 | 用户自己配的服务器、插件服务器、组织通过托管 settings 提供的服务器、CC 自己拉取的 claude.ai 连接器、默认开启的内置服务器 |
| `enabledMcpServers` | 选择加入 | 默认关闭的内置服务器，如 `computer-use`——只有列进来 CC 才连 |

放错了 CC 就忽略（把普通服务器写进 `enabledMcpServers` 没用）。这两个列表和管 `.mcp.json` 审批的 `enabledMcpjsonServers` / `disabledMcpjsonServers` 无关。

## 服务器状态一览

`claude mcp list` 在每个服务器旁标健康状态，`claude mcp get <name>` 看单个详情。**状态报的是「配置上的决定」，不全是连接尝试**——下表标「不连接」的几项，CC 不连服务器就直接打印。

| 状态 | 含义 | 怎么办 |
|---|---|---|
| `✔ Connected` | 可用 | — |
| `! Connected · tools fetch failed` | 连上了，但列不出工具 | `claude mcp get <name>` 看错误详情 |
| `! Needs authentication` | 能连上，但要浏览器登录，或要用 `--header` 传令牌 | 走 OAuth |
| `✘ Failed to connect` | 服务器没响应。v2.1.219 起状态行后附失败详情：HTTP 状态码或错误码，加服务器返回的错误文本 | 按详情排查 |
| `✘ Connection error` | 连接过程抛了异常。任何版本都不附详情——异常文本可能内嵌带密钥的 URL | 直接 `curl`，或直接跑服务器命令 |
| ``⏸ Pending approval (run `claude` to approve)`` | `.mcp.json` 里的项目级服务器还没批准（不连接） | 交互式跑 `claude` 审批 |
| `✘ Rejected (see disabledMcpjsonServers in settings)` | 被 settings 里的 `disabledMcpjsonServers` 拒了，只在 `claude mcp get <name>` 里显示（不连接） | 改 settings |
| `⊘ Disabled for this project (re-enable via /mcp)` | 被本项目的 `disabledMcpServers` 点名关掉（不连接） | `/mcp` 里重新打开 |
| `✘ Blocked by enterprise managed policy` | 被组织策略拒绝（不连接）。被托管允许清单 / 拒绝清单等限制挡掉的服务器不显示这个状态，而是直接不出现 | 问管理员是哪条策略 |
| `cached 2h ago · connects on first use · 5 tools` | 工具列表来自上次会话留下的发现缓存，首次调用它的工具时才连 | 不用管 |
| `retrying` | 掉线后还在后台重试 | 等，或去 `/mcp` 立即重连 |
| `not configured` | 远程服务器的 `url` 为空（插件常留这种占位条目，等你以后配置）。CC 不尝试连接，也不算错误；详情页显示 `No URL configured for this server` | 填上 `url` |

老式 Windows 控制台（如 Windows 10 默认控制台）不支持这些 Unicode 符号，会用 `√`、`×` 代替 `✔`、`✘`。

两个细节：

- **失败详情会打码**。CC 会抹掉详情里像凭据的文本，且从不输出展开后的服务器 URL（可能带密钥）。在 `/mcp` 里完成认证后仍失败，CC 会在消息里附上状态码和 URL 的 origin（协议 + 主机，有端口就带上，如 `https://mcp.example.com`）——path 和 query 永远不出现；主机名里的 `${VAR}` 按配置原样显示、不展开。
- **`Added ...` 不等于连上了**，它只说明配置写盘了。命令打印 `was not saved` 或 `may not have been saved` 的，见官方 errors 页对应条目。

**四类配置警告**（`claude mcp list` 和 `/mcp` 里都会提示）：

| 警告 | 触发条件 | 清除 |
|---|---|---|
| 隐藏空白 | 配置值首尾有不可见的空白——多半是粘贴令牌时带了换行。CC 检查 `command`、`url`、每个 `args` 元素、`env` 和 `headers` 的键与值，提示形如 `Leading or trailing whitespace in: headers.Authorization`（不回显值）。CC 不做 trim，按原样用 | 手动删掉空白 |
| 同名多作用域 | 同一个服务器名在多个作用域定义了**不同端点**。OAuth 登录按端点存：在一个项目里登录的是这里加载的定义，换到加载另一个定义的项目还得重新登录 | `claude mcp remove <name> --scope <scope>` 只留一个。警告里各作用域的端点按配置原样显示，`${VAR}` 不展开 |
| 保留名 | 见上文 ⑤ | 改名 |
| 环境变量缺失 | `${VAR}` 引用的变量没设、也没有 `:-default`。CC 点名这个变量，并**照常加载**服务器（`${VAR}` 文本原样留着）。例外：远程服务器 `url` / `headers` 里的部分凭据变量会读成空串、不给警告 | 设变量，或加 `${VAR:-default}` |

`/mcp` 面板在每个已连接的服务器旁显示工具数量，并标出「声明了 tools capability 却一个工具都没暴露」的服务器。

## stdio 服务器的项目根：`CLAUDE_PROJECT_DIR`

CC 给生成的 stdio 服务器**进程环境**注入 `CLAUDE_PROJECT_DIR`（指向项目根，和 hooks 收到的是同一个）。在服务器进程里读取：Node `process.env.CLAUDE_PROJECT_DIR`、Python `os.environ["CLAUDE_PROJECT_DIR"]`。

> 注意：这个变量设在**服务器进程**环境，不在 CC 自己的环境里。所以在 `.mcp.json` 的 `command` / `args` 里用 `${CLAUDE_PROJECT_DIR}` 引用要带默认值 `${CLAUDE_PROJECT_DIR:-.}`（local / user 作用域写在 `~/.claude.json` 里的条目同理；**插件提供**的 MCP 配置直接替换、不需要默认值）。

`CLAUDE_PROJECT_DIR` 是稳定的项目根，会话中途增删工作目录也不会变。要限制自身文件访问范围的服务器应该实现 MCP `roots/list`：CC 用「会话启动目录 + 你通过 `--add-dir`、`/add-dir` 或 `additionalDirectories` 设置授予的每个额外工作目录」来回答，并在该集合变化时发 `notifications/roots/list_changed`。

**CC 怎么停掉 stdio 服务器**：断开时（比如会话结束）先发信号、等一小会儿再强杀。服务器要在关停时存状态或删锁文件，就得在这个窗口内处理完：

| 平台 | 顺序 |
|---|---|
| macOS / Linux | `SIGINT` → 100 毫秒后还在跑就发 `SIGTERM` → 再过 400 毫秒发 `SIGKILL` |
| Windows | 关掉服务器的 stdin → 300 毫秒后还在跑就结束整个进程树。v2.1.296 之前是直接结束进程树，不关 stdin 也不等 |

## 环境变量默认值语法

`.mcp.json` 支持环境变量展开，可在 `command` / `args` / `env` / `url` / `headers` 里用：

| 写法 | 行为 |
|---|---|
| `${VAR}` | 展开成 `VAR` 的值。变量没设又没默认值时，CC **告警后照常加载**（`${VAR}` 文本原样留着），`claude mcp list` 和 `/mcp` 里会点名这个变量 |
| `${VAR:-default}` | 设了用 `VAR`，没设用 `default` |

解法：设上变量，或加 `${VAR:-default}` 兜底。`${VAR}` 不生效多半是：变量名大小写错 / 没 `export` / 终端没重启。先在 shell 里 `echo $VAR` 验证。

## 从别的客户端的安装说明接入

MCP 服务器不专属于 CC，对方的安装说明可能是写给 Claude Desktop、Cursor 或别的客户端的，没有 `claude mcp add` 命令。在说明里找三样东西之一，对应转成 CC 的命令（默认写 local 作用域，加 `--scope project` / `--scope user` 换）：

| 说明里给的是 | 说明服务器 | 转成 |
|---|---|---|
| 一个 URL，如 `https://mcp.example.com/mcp` | 远程 | `claude mcp add --transport http example https://mcp.example.com/mcp`。`wss://` 端点走 ws 的 `add-json`；说明写明用 SSE 的走 `--transport sse`；附带 API key 或令牌头就用 `--header` |
| 一条启动命令，如 `npx -y @example/mcp-server` | 跑在本机 | 整条命令放到 `--` 之后，环境变量用 `--env` 放在服务器名之后、`--` 之前：`claude mcp add example --env API_KEY=your-key -- npx -y @example/mcp-server` |
| 一段 `mcpServers` JSON | 写给别的客户端的配置 | 把 `mcpServers` **里面的对象**（不是整个包装）交给 `claude mcp add-json` |

第三种的两处返修：条目有 `url` 没 `type` → 补 `"type": "http"` / `"sse"` / `"ws"`；key 含字母、数字、连字符、下划线以外的字符 → 换个合法的服务器名（否则 key 就是服务器名）。

```json
{
  "mcpServers": {
    "example": {
      "command": "npx",
      "args": ["-y", "@example/mcp-server"]
    }
  }
}
```

```bash
claude mcp add-json example '{"command":"npx","args":["-y","@example/mcp-server"]}'
```

还有一类进不了 `.mcp.json` 的条目：`"type": "sdk"` 的进程内服务器，只有 SDK 宿主应用（Agent SDK 应用、桌面端）能注册。写进 `.mcp.json`、`~/.claude.json` 或 settings 会被跳过，并提示 `Skipped — MCP server "<name>" declares type "sdk", which only an SDK host application can register`（见 [24-Agent-SDK](./24-Agent-SDK.md)）。

## OAuth 登录（远程 HTTP / SSE 服务器必经）

> 对照 [code.claude.com/docs/zh-CN/mcp](https://code.claude.com/docs/zh-CN/mcp) 与 [官方 MCP 参考页（英文页）](https://code.claude.com/docs/en/mcp) 核实，2026-08-27 首核、**2026-11-24 复核**。

很多云 MCP 服务器（Notion、Sentry、Slack 等）要 OAuth。CC 见到 `401` / `403` 就把该服务器标成「需认证」，从 v2.1.193 起启动时也通知。

| 手段 | 作用 | 版本 |
|---|---|---|
| `/mcp` 面板 → 选服务器 → **Authenticate** | 会话内跑 OAuth 流程 | — |
| `claude mcp login <name>` | **从 shell 直接跑 OAuth**，不用进会话 | v2.1.186+ |
| `claude mcp logout <name>` | 清除存储的凭据 | v2.1.186+ |
| `--no-browser`（login） | 无本地浏览器时（SSH / 无显示 Linux）打印授权 URL，手动开 URL 后把重定向地址粘回来；要交互终端用 `ssh -t` | v2.1.191+ |
| `--callback-port <PORT>`（add） | 固定 OAuth 回调端口到 `http://localhost:PORT/callback`，匹配服务器预先注册的重定向 URI（可单独用走动态注册，或配 `--client-id` 用预配置凭据） | — |
| `--client-id` / `--client-secret`（add） | 服务器不支持动态客户端注册（CIMD）时用预配置凭据 | — |
| `MCP_CLIENT_SECRET`（env） | 同上，把 secret 放环境变量 | — |

五条规则：

- 仅对 **HTTP / SSE** 有效（ws 不支持 OAuth）。
- 服务器配了 `headers.Authorization` 被拒 → CC 报 `✘ Failed to connect` / `✘ Connection error`，**不**回退 OAuth；想要令牌而你没配的，才显示 `! Needs authentication`。
- **先 logout 再 remove**。`claude mcp remove` 会删掉 CC 为该服务器存的 OAuth 令牌和客户端注册，但不会去授权服务器吊销。要吊销，先 `claude mcp logout <name>` 再 remove。
- **登录按端点存**。同一服务器名在多个作用域指向不同端点时，在一个项目里登录的那个定义，换到加载另一个定义的项目还得重新登录。
- **v2 运行时更严**：授权响应里出现意外的 issuer → 登录失败；令牌端点不是 HTTPS、也不是 `localhost` / `127.0.0.1` / `::1` → 拒绝发送凭据（比如局域网里明文 `http://` 的设备上会登录失败）。

浏览器没自动弹出时，复制终端里显示的 URL 手动打开。

**OAuth 相关配置字段**（写在 `.mcp.json` 的服务器条目里的 `oauth` 对象）：

| 字段 | 作用 |
|---|---|
| `authServerMetadataUrl` | 覆盖默认元数据发现（默认先查 RFC 9728 `/.well-known/oauth-protected-resource`，回退 RFC 8414 `/.well-known/oauth-authorization-server`）；URL 须 `https://` |
| `scopes` | 固定授权范围（空格分隔字符串，如 `"channels:read chat:write"`）；若服务器公开 `offline_access` 会自动附加以支持令牌刷新 |

## `headersHelper`（企业 SSO / Kerberos / 短期令牌）

> 对照 [code.claude.com/docs/zh-CN/mcp](https://code.claude.com/docs/zh-CN/mcp) 与 [官方 MCP 参考页（英文页）](https://code.claude.com/docs/en/mcp) 核实，2026-08-27 首核、**2026-11-24 复核**。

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
- 工具调用返回 401 / 403 时（v2.1.193+）自动**重跑 helper** 用新头重连、重试一次；仍失败才标「需认证」。
- 首次连接遇认证错误本来不重试（那是要改配置才能解决的一类），但 `headersHelper` 是 `Authorization` 头的**唯一来源**时例外——CC 照样重试，因为每次重试都会重跑 helper、拿到新凭据。
- CC 执行 helper 时注入的环境变量：`CLAUDE_CODE_MCP_SERVER_NAME`、`CLAUDE_CODE_MCP_SERVER_URL`、`CLAUDE_PLUGIN_ROOT`（仅插件服务器）；插件服务器的 helper 工作目录设为插件根目录。

## 超时配置（7 个旋钮）

| 旋钮 | 配置 | 作用 | 默认 / 备注 |
|---|---|---|---|
| 1. 启动超时 | `MCP_TIMEOUT`（env，毫秒） | 服务器**启动**连接超时 | 默认 30 秒；stdio 首次运行要等 `npx` 下载时最容易撞上 |
| 2. 单服务器工具超时 | 服务器条目 `timeout`（毫秒） | 每次工具调用的硬时钟上限；进度通知**不**延长它 | `< 1000` 被忽略，落回 `MCP_TOOL_TIMEOUT`；`"timeout": 600000` 即 10 分钟 |
| 3. 全局工具超时 | `MCP_TOOL_TIMEOUT`（env） | 所有 MCP 工具调用的全局上限，单服务器 `timeout` 盖掉它 | 未设时默认约 28 小时（形同无上限） |
| 4. 单请求计时器 | 自动 | HTTP / SSE / claude.ai connector 服务器每个请求到「首个响应字节」的上限 | 取三者最大：60 秒、作用于该服务器的工具超时、`MCP_TIMEOUT`。未设的 `MCP_TOOL_TIMEOUT` 那 28 小时不参与比较，小于 60 秒的值也不会把它调短；stdio 和 ws 没有这个计时器 |
| 5. 空闲超时 | `CLAUDE_CODE_MCP_TOOL_IDLE_TIMEOUT`（env，毫秒） | 工具调用在空闲窗口内既无响应也无进度通知，就中止报错，而不是干等硬上限 | 默认 HTTP / SSE / ws / connector **5 分钟**，stdio **30 分钟**；设 `0` 关掉；IDE 服务器和 SDK 进程内服务器不适用；≥ 1000 的单服务器 `timeout` 同时是空闲超时的下限 |
| 6. 输出 token 上限 | `MAX_MCP_OUTPUT_TOKENS`（env） | 单个工具输出最大 token 数 | **默认 25000**；超 10000 会给警告；声明 `anthropic/maxResultSizeChars` 的工具走自己的上限（文本内容不受此变量约束） |
| 7. 自动后台化 | `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS`（env，毫秒） | 主对话里跑过阈值的调用自动挪后台 | 默认 2 分钟；设 `0` 关掉 |

可跑的例子——给慢服务器单独放宽，再把启动超时调到 60 秒：

```json
{
  "mcpServers": {
    "slow-report": {
      "type": "http",
      "url": "https://mcp.internal.example.com/mcp",
      "timeout": 600000
    }
  }
}
```

```bash
MCP_TIMEOUT=60000 claude
```

PowerShell 里同一行先设再跑：`$env:MCP_TIMEOUT = "60000"; claude`。

## 自动后台化：长调用不卡对话

主对话里的 MCP 工具调用跑过 2 分钟还没完，会挪成后台任务，不再阻塞会话：Claude 立刻拿到任务 ID 继续干活，调用结束时结果以任务通知的形式回来。

- 任务出现在 `/tasks` 里，可以停；**退出会话任务不保留**。任务条目显示服务器最近上报的进度。
- 停掉任务 = CC 取消这次调用并告诉 Claude「不会有结果了」。但停任务**不保证服务器停**——它可能已经做了一部分，甚至仍会做完。
- 挪到后台后，各项上限照常生效：单服务器 `timeout` / `MCP_TOOL_TIMEOUT` 的硬时钟，和 `CLAUDE_CODE_MCP_TOOL_IDLE_TIMEOUT` 的空闲超时。
- 调阈值或关掉：`CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS`（毫秒），`0` 关闭——关掉后，交互会话里 Claude 会等 MCP 任务跑完；`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1` 会连同后台命令一起关掉。

**永远不会挪后台的调用**：subagent 发起的（只后台化主对话的调用）；调 IDE 服务器的；非交互模式（`-p`）下的——一次性运行可能在结果回来前就结束了，除非设 `CLAUDE_AUTO_BACKGROUND_TASKS=1`。还有一类会推迟：调用正等着一个打开的 elicitation 对话框时不挪，因为服务器是在等你输入、不是慢，CC 等对话框关了再说。

## 连接、重连与运行时

### 远程服务器掉线

CC 先重连最多 5 次，指数退避，1 秒起每次翻倍。

| 运行方式 | 5 次都失败之后 |
|---|---|
| 交互会话 | 标成失败，或（需要重新授权时）标成需认证。看通知：`MCP server "<name>" disconnected · still retrying · open /mcp to reconnect now` → 还在后台重试（最长约一天），`/mcp` 里显示 `retrying`——可以等，可以去 `/mcp` 立即重连，也可以在 `/mcp` 里把服务器对本项目禁用来停止重试；`MCP server "<name>" disconnected · open /mcp to reconnect` → 不再后台重试，只能去 `/mcp` 手动重连 |
| `claude -p` 与 Agent SDK | 同样 5 次，只是没有面板可看。都失败后，本次运行在没有该服务器工具的情况下继续。若是瞬时错误（5xx 响应、超时），CC 仍在后台重试，短则约半小时、部分服务器约一天，连上后工具恢复。此时 Agent SDK 会话报 `failed`，你的代码可以主动重连；`claude -p` 只能重跑。需要重新登录时 SDK 报 `needs-auth`——`claude mcp list` 里能看到它的话，在 shell 里 `claude mcp login <name>`，然后重跑或从 SDK 代码重连 |

**首次连接失败**：HTTP / SSE 首次连接遇瞬时错误（5xx、连接被拒、超时）重试最多 3 次，仍失败就标 `✘ Failed to connect`。三种情况不重试——stdio 首次连接；WebSocket 首次连接（交互会话里去 `/mcp` 选 **Reconnect**）；认证错误和 404 这类要改配置才能解决的。例外：`headersHelper` 是 `Authorization` 头的唯一来源时，认证错误也重试。

**发现请求失败**：连上后 CC 发 `tools/list`、`prompts/list`、`resources/list`。瞬时网络或服务器错误重试最多 3 次（短退避）；认证错误、4xx、请求超时不重试。

### stdio 退出或起不来

| 运行方式 | 进程会话中途退出 | 首次连接就失败 |
|---|---|---|
| 交互会话 | 标成失败；`/mcp` 里该服务器菜单选 **Reconnect** | 同左 |
| `claude -p` | 下次 Claude 调它的工具时自动重启，连上后那次调用照跑 | 本次运行在没有它的工具的情况下继续；想再试连接就重跑。插件提供的服务器失败后，15 分钟内的新运行会跳过连接 |
| Agent SDK | 下次 Claude 调它的工具时自动重启 | 会话继续、没有它的工具；你的代码可以主动重连 |

### Claude 怎么知道服务器挂了、还在连

- **挂了**：默认（ToolSearch 开着）CC 会告诉 Claude 哪个服务器失败、错误是什么，Claude 会在回复里报告连接失败；`ToolSearch` 搜不到匹配工具时也会带上同样的信息。**没开 tool search 的配置下，CC 不向 Claude 报告连接失败。**
- **还在连**：请求正好要用它的工具时，Claude 会等——开着 tool search 时等在 `ToolSearch` 调用内部；没开时改用 `WaitForMcpServers` 工具（没开的配置包括 `ENABLE_TOOL_SEARCH=false`，以及 Google Cloud 的 Agent Platform 上早于 Claude Opus 4.5 / Sonnet 4.5 / Haiku 4.5 的模型）。
- **恢复会话后**：Claude 可能调用保存的对话里的工具，而服务器还在首次连接。CC 最多扣住这次调用 10 秒，连上就跑；没连上则报 `No such tool available`。开着 tool search 时，服务器在 Claude 工作期间连上，CC 会在同一轮的下一次请求里把工具名列给 Claude，不用等你发下一条消息。

### 客户端运行时 v1 与 v2

CC 通过两套客户端运行时之一连 MCP：v1 基于 MCP TypeScript SDK 1.x；v2 是同一份代码跑在 MCP TypeScript SDK 2.0 上，多了协议修订版 2026-07-28。每次启动选定、退出前不变。

| 场景 | 默认运行时 |
|---|---|
| 能拉到 feature flag 的会话 | v2.1.232 起用 v2 |
| 拉不到 feature flag 的会话：Bedrock、Claude Platform on AWS、Google Cloud 的 Agent Platform、Microsoft Foundry（除非宿主平台设了 `CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST`）；经 Claude apps gateway 登录；关了遥测或 feature flag 拉取（如 `DISABLE_TELEMETRY`） | v2.1.274 起默认用 v2 |

自己指定：`MCP_SDK_GENERATION=v1` 或 `v2`。v2 上多出来的行为：

- 问 HTTP、stdio、claude.ai connector 服务器是否支持新修订版，支持的才用；其余照 v1 连。云会话和 Remote Control 会话的连接器也算在内。
- 新修订版服务器的 `list_changed` 通知走一条常开的流（见下文「工具列表热更新」）。
- 按新修订版连上的频道服务器不会被注册为频道——该修订版带不了频道消息。
- OAuth 的两条严格校验（见上文 OAuth 节）。

`MCP_PROTOCOL_NEGOTIATION` 决定要不要问服务器新修订版：设 `auto` 或 `legacy`。未设时 CC 可能对某个 stdio 服务器 7 天不问（例如它被要求退出之后）；升级了服务器想早点被问到，设 `auto`。

### 发现缓存

`/mcp` 里用过的远程 HTTP / SSE 服务器可能显示 `cached 2h ago · connects on first use · 5 tools`：CC 从上次会话保存的发现缓存里读了工具列表，启动时不连，第一次调用它的工具时才连。工具从你的第一条消息起就可用，不用管。需 v2.1.221+；**默认关闭**，除非灰度给你的账号开了——`MCP_DISCOVERY_CACHE=1` 打开，`0` 保持关闭（v2.1.238 之前是默认开启）。在 `/mcp` 里对服务器选 **Disable** 或 **Clear authentication** 会丢弃它的缓存条目；**Reconnect** 在已连接 / 失败的服务器上也丢弃，在 `cached` 服务器上则立即连接并保留条目。

### 工具列表热更新

服务器连着的时候可以增删它提供的工具、提示、资源，并发 `list_changed` 通知：

| 运行方式 | 收到通知后 |
|---|---|
| 交互终端会话 | CC 向服务器拉新列表，不用重连 |
| `claude -p` 与 Agent SDK | 只刷新工具列表 |

刷新失败就保留上次发现的工具、提示、资源，直到某次刷新成功。v2 运行时上，新修订版服务器的通知走常开的流，流断了 CC 会重开，有两个限制：10 秒内又断 → 最多重开 3 次，然后放弃本次连接；开了超过 10 秒才断（serverless 宿主常见）→ 一小时内重开 5 次后，等约 6 小时再试。重开之前你用的是上次拉到的内容；想早点拿到变更，去 `/mcp` 重连。

## ToolSearch（懒加载，默认开启）

> 对照 [code.claude.com/docs/zh-CN/mcp](https://code.claude.com/docs/zh-CN/mcp) 核实，核实日期 **2026-08-27**。2026-11-24 复核确认 ToolSearch 仍是默认、`ENABLE_TOOL_SEARCH=false` 即关闭；取值表细节以官方为准。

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

**禁用 ToolSearch 工具本身**：`{"permissions":{"deny":["ToolSearch"]}}`。权限规则怎么写见 [14-设置与权限](./14-设置与权限.md)——云会话里看到 `3 of 13 tools available` 这种「工具数不满」，第一嫌疑就是仓库 `.claude/settings.json` 里的 deny 规则点名了某个工具或整个服务器；另外两种可能是工具全名超过 128 个字符，或服务器只在给自己的界面上列了这个工具（维护者给工具的 `_meta.ui.visibility` 加上 `model` 即可给 Claude）。

> 工具描述和服务器说明会被截断到每个 2KB——写服务器说明要说清「处理的任务类别 / Claude 何时搜我的工具 / 关键功能」，开头放关键信息。

## 连接器与频道

| 连接器来源 | 怎么进 CC | 备注 |
|---|---|---|
| Anthropic Directory 里的连接器 | `claude mcp add` 加它的远程地址 | 与 CC 同一套 MCP 基础设施 |
| 你在 claude.ai 上添加的连接器（claude.ai/customize/connectors） | 用该账号登录 CLI 后**自动加载** | 位于优先级链最低一档；在 `/mcp` 里按项目关掉时，CC 按显示名（如 `claude.ai Slack`）写进 `disabledMcpServers` |
| 组织通过托管 settings 下发 | 管理员配置 | 见 [25-企业部署与管控](./25-企业部署与管控.md) |
| 插件自带的 MCP 服务器 | 装插件即有 | 可能带空 `url` 的占位条目，等你配置 |

云会话里：不属于某个 project 的 thread 靠仓库里提交的 `.mcp.json`；project 里的 cloud thread 改用你的 claude.ai 连接器。连接器服务器的空闲超时默认也是 5 分钟，同样有单请求计时器。

**频道（channels）**：MCP 服务器还能反过来往会话里推消息，让 Claude 响应 CI 结果、监控告警、聊天消息。服务器声明 `claude/channel` capability，你启动时加 `--channels` 选择加入。v2 运行时上，按新修订版连上的频道服务器注册不了；不支持该修订版的照旧注册。stdio 频道服务器默认会被问新修订版，要让它留在旧握手，把 `MCP_PROTOCOL_NEGOTIATION` 设成 `legacy`（所有服务器都留在旧握手）。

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

反过来，Claude Desktop 聊天应用里配好的服务器可以用 `claude mcp add-from-claude-desktop` 搬进 CLI（macOS / WSL）。桌面端走 Connectors UI，VS Code 扩展走它自己的 MCP 入口。

## MCP 资源与提示

- **MCP 资源**用 `@` 提及引用，语法 `@<server>:<protocol>://<path>`（和引用文件一样）。
- **MCP 提示**当命令用：从 `/` 菜单里选，调用形式 `/mcp__<server>__<prompt>`。斜杠命令展开成 prompt 之前会触发 `UserPromptExpansion` hook（MCP 提示对应的 `expansion_type` 是 `mcp_prompt`），可以在那里拦截或注入上下文，见 [07-Hooks](./07-Hooks.md)。
- 连上后 CC 向服务器发三个发现请求：`tools/list`、`prompts/list`、`resources/list`；服务器中途增删工具、提示、资源并发 `list_changed` 通知即可热更新。

> 工具输出 schema、资源与提示的更多细节，以官方 MCP 页为准。

## 踩坑速查（症状 → 原因 → 解法）

| 症状 | 原因 | 解法 |
|---|---|---|
| `/mcp` 显示 No MCP servers | 在别的项目目录跑的 `claude mcp add`（local 作用域绑定添加时的目录）；或配置写错路径——CC 只读 `~/.claude.json` 和 `<project>/.mcp.json`，不读 `~/.claude/.mcp.json`、`~/.claude/config/mcp.json`、`~/.claude/mcp.json`、`%APPDATA%\Claude\mcp.json`；或 `.mcp.json` 里有格式错误的条目 | 在当前项目重加，或改用 `--scope user`；改回正确路径；跑 `claude mcp list` 看解析警告 |
| `✘ Failed to connect` / `✘ Connection error` | 服务器没起来或 URL 没响应；也可能是 HTTP 服务器拒了你配在 `headers.Authorization` 里的令牌 | `Failed to connect` 先看状态行上的详情；`Connection error` 直接验证：HTTP 用 `curl -I https://mcp.sentry.dev/mcp`（PowerShell 里用 `curl.exe`，否则跑到 `Invoke-WebRequest` 别名上），stdio 直接在终端跑那条命令 |
| curl 的结果怎么看 | `404` / `405` = 服务器活着（很多 MCP 端点只应 POST）；`401` / `403` = 活着但要认证；完全没响应 = 查 URL 和网络 | 要认证的走 OAuth，或加的时候 `--header "Authorization: Bearer <token>"` |
| HTTP 返回 404 | 端点路径不对 | `/mcp` 里选它会提示 `MCP endpoint not found at <origin>. Check the URL in your MCP config.`（只给 origin 不给 path）；`claude mcp get <name>` 看完整 URL，对照官方文档的端点路径，删了重加 |
| stdio 命令直接跑没问题，CC 里显示的命令却不一样 | 漏了 `--`，服务器参数被 CC 当成自己的选项吃了 | 删了重加，带上 `--`。v2.1.285 之前，`claude mcp get` 对没写 `type` 的 stdio 条目不打印 `Command` 行，改看 `claude mcp list` |
| Connection timed out at startup | 超过默认 30 秒启动超时，`npx` 首次下载最常见 | `MCP_TIMEOUT=60000 claude`；PowerShell：`$env:MCP_TIMEOUT = "60000"; claude`。v2.1.299 之前，部分在线的 HTTP 服务器无论怎么调都会启动超时——升级 |
| Server already exists | 同作用域已有同名 | 先 `claude mcp remove <name>`；提示 `exists in multiple scopes` 就加 `--scope` |
| 连上了但没工具 | 服务器起来了但一个工具都没注册，通常是缺 API key 这类必需的环境变量 | `--env KEY=value`，或 `.mcp.json` 条目的 `env` 字段。v2.1.302 之前，用 2026-07-28 修订版却漏回 `resultType` / `ttlMs` / `cacheScope` 的服务器会显示 `tools fetch failed`——升级 |
| 改了 `.mcp.json` 不生效 | 只在会话启动时读 | 退出重启；还不出现就 `claude mcp list` 看解析警告；之前拒绝过就 `claude mcp reset-project-choices` |
| 带 `url` 的条目不加载 | 没写 `type`，被当成 stdio 读 | 补 `"type": "http"`（或 `"sse"` / `"ws"`） |
| 令牌明明对了还是认证失败 | 粘贴时带了尾随换行 | `claude mcp list` 会提示 `Leading or trailing whitespace in: headers.Authorization`，手动删空白 |
| OAuth 浏览器没弹 | — | `/mcp` 选服务器再点 **Authenticate**；复制终端里的 URL 手动打开 |
| 删了服务器，授权还在 | `remove` 会删本地存的令牌和客户端注册，但不去授权服务器吊销 | 先 `claude mcp logout <name>` 再 `remove` |
| `"timeout": 500` 不生效 | 小于 1000 的值被忽略 | 写 ≥ 1000 的毫秒数 |
| 设了 `alwaysLoad` 后启动变慢 | 该服务器会阻塞启动直到连上（上限 5 秒） | 只给高频核心服务器设，其余走懒加载 |

## 决策指引

**该不该接**

| 情况 | 判断 |
|---|---|
| 你老是从某个工具复制内容进对话 | 接。这是官方给的判断标准 |
| 偶尔查一次、内置工具（如 web fetch）也能答 | 先别接。每个连着的服务器都占上下文，不用的及时删 |
| 不信任来源的服务器 | 别接。会抓外部内容的服务器会带来 prompt 注入风险 |
| 进程内、要和 Agent SDK 应用共享代码 | 在 SDK 宿主应用里注册 `"type": "sdk"` 的进程内服务器；别写进 `.mcp.json` |

**传输方式**

| 场景 | 选 | 别选 |
|---|---|---|
| 远程托管服务 | `http` | `sse`（已弃用） |
| 对方只提供 SSE 端点 | v2.1.265+ 照常 `--transport http`；更早版本 `--transport sse` | — |
| 远程且服务器要主动推事件 | `ws` | 需要登录的（ws 不支持 OAuth） |
| 要动本机资源（浏览器、文件系统、数据库 socket） | `stdio` | — |

**认证方式**

| 服务器的认证方式 | 用 | 限制 |
|---|---|---|
| 标准 OAuth | `/mcp` → Authenticate，或 `claude mcp login <name>` | 仅 HTTP / SSE |
| 静态令牌 | `--header "Authorization: Bearer <token>"` | 被拒时报连接失败，不回退 OAuth |
| Kerberos / 短期令牌 / 内部 SSO | `headersHelper` | 所有传输类型 |

**超时该拧哪个旋钮**

| 现象 | 拧 |
|---|---|
| 启动时报 Connection timed out | `MCP_TIMEOUT` |
| 某个服务器的工具跑得久、被掐 | 该服务器条目的 `timeout` |
| 所有服务器统一放宽 | `MCP_TOOL_TIMEOUT` |
| 服务器长时间不回话也不报进度 | `CLAUDE_CODE_MCP_TOOL_IDLE_TIMEOUT` |
| 长调用卡住对话 | 默认 2 分钟自动后台化；`CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` 调阈值 |
| 工具输出被截 | `MAX_MCP_OUTPUT_TOKENS` |

## 参考来源

- [Claude Code 文档 · MCP（中文页）](https://code.claude.com/docs/zh-CN/mcp) — 2026-08-27 核实
- [Claude Code docs · MCP reference（英文页）](https://code.claude.com/docs/en/mcp) — 2026-11-23 抓取，2026-11-24 复核
- [Claude Code docs · MCP quickstart](https://code.claude.com/docs/en/mcp-quickstart) — 2026-11-23 抓取，2026-11-24 复核
- [Anthropic Directory](https://claude.ai/directory) — 官方连接器目录

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
