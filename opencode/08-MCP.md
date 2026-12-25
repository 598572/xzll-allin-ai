# MCP（外部连接，与 Claude Code 互通）

> Model Context Protocol——把外部工具 / 服务接给 AI 用的标准协议。**关键**：跨工具标准协议，OpenCode 和 Claude Code 用同一套规范，写一次 MCP server 两边都能用。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md) | CC 的 MCP 见 [../claude-code/06-MCP.md](../claude-code/06-MCP.md)
>
> 基于 [opencode.ai/docs/mcp-servers](https://opencode.ai/docs/mcp-servers/)、[opencode.ai/docs/tools](https://opencode.ai/docs/tools/) 核实（核实日期 2026-08-27，以英文页为准；**2026-11-24 复核**：按 V2 官方文档逐条重核——server 挪到 `mcp.servers` 下、开关改用 `disabled`、超时拆成 `startup` / `catalog` / `execution`、OAuth 字段改 snake_case、工具默认经 Code Mode 暴露，全文按 V2 口径重写），版本以官方为准。

## 先纠正：从 V1 到 V2，MCP 配置变了什么

OpenCode 现行版是 V2（安装 `curl -fsSL https://opencode.ai/v2/install | bash`，npm 包 `@opencode/cli`）。MCP 这一页 V2 几乎重写，本文上一版的配置照抄到 V2 是不行的。逐项对照：

| 项 | V1（本文上一版） | V2（现行） |
|---|---|---|
| server 放哪 | `mcp` 下直接写 server 名 | `mcp.servers` 下；V2 不再把 server 名直接放在 `mcp` 下 |
| 开关 | `enabled: true` / `false` | `disabled: true`；没有 `enabled` 字段 |
| 远程传输 | SSE / Streamable HTTP | Streamable HTTP |
| `timeout` | 数字，默认 5000 | 对象，分 `startup` / `catalog` / `execution`；全局默认写在 `mcp.timeout` |
| OAuth 字段 | `clientId`、`clientSecret`、`scope` | snake_case：`client_id`、`client_secret`、`scope`、`callback_port`、`redirect_uri`、`auth_server_metadata_url` |
| 客户端注册 | 遇到 401 走动态注册（RFC 7591） | 预注册 → CIMD → DCR，取第一个适用的 |
| token 存哪 | `~/.local/share/opencode/mcp-auth.json` | 「存在项目配置之外」，官方页未给路径 |
| 工具怎么暴露 | 直接进工具列表 | 默认经 Code Mode（`execute`）；`codemode: false` 才直接列出 |
| 权限写法 | `permission: { "x_*": "deny" }` | `permissions` 数组，`action` 写 `x_*`，`resource` 写 `*` |
| 新字段 | — | `codemode`、`protocol`、`pool` |
| `opencode mcp auth list`、`opencode mcp debug` | 有 | 2026-11-23 抓取的 V2 页未列；不带名字的 `opencode mcp auth` 可从支持 OAuth 的 server 里挑 |
| 组织级默认 server | `.well-known/opencode` 提供，`enabled: true` 启用 | V2 的 MCP 页未再出现；V2 把 well-known 来源当作集成，由 `integration.connect` / `integration.use` 管，启用写法以官方为准 |

本文上一版另有一条 2026-07-09 的核实记录（`oauth` 字段、`{env:VAR}` 替换、动态客户端注册、`mcp-auth.json` 路径），其中前三项 V2 仍然成立但写法有变，第四项见上表。中文官网当时部分字段漏译，这次仍以英文页为准。

## 是什么，什么时候用

**是什么**：**Model Context Protocol**——把外部工具 / 服务（数据库、API、第三方系统）接给 AI 用的标准协议。OpenCode 连上 MCP server 后，能用它暴露的四类能力：tools、prompts、resources、instructions。官网 mcp-servers 页开篇有一句提醒，值得抄在配置文件顶上：「MCP 工具会消耗模型上下文，只加你需要的 server」。

**什么时候用**：内置工具（read、edit、shell……）是通用的，但你团队可能有内部系统（Jira、内部文档库、私有数据库）想让 AI 直接调——MCP 就是那根管子。**关键**：MCP 是**跨工具标准协议**，OpenCode 和 Claude Code 遵循同一套 MCP 规范，写一次 MCP server 两边都能用；不一样的只是配置写法。**我推荐**：先接 Context7 这类只读文档检索起步（搜库文档巨好用），再上你天天真用的系统——MCP 每多一个 server 就多一份 context 开销，不是越多越好。

## 两种 server，两种传输

| 类型 | 传输 | 适用 |
|---|---|---|
| `local` | stdio，OpenCode 启动的本地进程 | 本地工具、命令行启动的 server |
| `remote` | Streamable HTTP，绝对 URL | 远程服务、SaaS MCP（Sentry、Context7 等） |

![图：两种 MCP 传输对比](../assets/oc-mcp-transport.png)
*图：本地走 stdio 进程管道（`command` 数组启动），远程走 Streamable HTTP（`url` + OAuth）——两种传输共用一套配置键。*

## 三分钟接上第一个 server

官网的起步流程只有两步，在要用这个 server 的项目里执行：

```sh
opencode mcp add context7 --url https://mcp.context7.com/mcp
opencode mcp list
```

第一条把 server 写进项目配置。想让所有项目都能用，加 `--global`：

```sh
opencode mcp add context7 --global --url https://mcp.context7.com/mcp
```

远程 server 默认走 OAuth。列表里显示 `needs authentication`，就打开 OpenCode，运行 `/mcps`，选中它登录。连上之后长这样：

```text
✓ context7  connected
```

命令速查：

| 命令 | 作用 |
|---|---|
| `opencode mcp add <name> --url <地址>` | 添加远程 server |
| `opencode mcp add <name> [--env K=V] -- <命令> [参数...]` | 添加本地 server，`--` 后面是启动命令 |
| `opencode mcp add ... --global` | 写到全局，对每个项目可用 |
| `opencode mcp add ... --header 'K=V'` | 给远程 server 传请求头，可重复 |
| `opencode mcp add ... --env K=V` | 给本地 server 传环境变量，可重复 |
| `opencode mcp list` | 列出 server 和当前连接状态，任何项目下都能跑 |
| `opencode mcp auth <name>` | 启动该 server 的 OAuth 登录 |
| `opencode mcp auth` | 不带名字，从支持 OAuth 的 server 里挑 |
| `opencode mcp logout <name>` | 删除已存的 OAuth 凭据 |
| `/mcps`（OpenCode 内） | 查看、连接、断开、认证 server |

其它选项（工作目录、超时、OAuth 客户端设置）走配置文件。

## 配置结构：`mcp.servers`

手工配置时，在 `mcp.servers` 下给 server 起一个唯一的名字。V2 不再把 server 名直接放在 `mcp` 下面——这是从 V1 升级最容易踩的一处。

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "my-server": {
        "type": "local",
        "command": ["npx", "-y", "example-mcp-server"],
      },
    },
  },
}
```

两条结构性规则：

- **server 自动连接**。想保留配置但不连接，用 `disabled`；没有 `enabled` 字段可用。
- **同名覆盖是整个对象替换**。优先级更高的项目配置里出现同名 server，会把整个 server 对象换掉，不是逐字段合并。要建两条独立连接或两个账号，用不同的名字；非要覆盖，就把所有必填字段重复一遍。比如把全局的本地版 `my-server` 换成远程版，`type` 和 `url` 都得写全：

```jsonc title="opencode.jsonc"
{
  "mcp": {
    "servers": {
      "my-server": {
        "type": "remote",
        "url": "https://mcp.example.com/mcp",
      },
    },
  },
}
```

## 本地 server：字段全表

本地 server 是一条命令，OpenCode 通过 MCP stdio 传输把它启动起来。命令行添加时，启动命令写在 `--` 后面：

```sh
opencode mcp add everything -- npx -y @modelcontextprotocol/server-everything
```

环境变量用重复的 `--env` 传：

```sh
opencode mcp add everything --env LOG_LEVEL=info -- npx -y @modelcontextprotocol/server-everything
```

| 字段 | 类型 | 必需 | 默认 | 说明 |
|---|---|---|---|---|
| `type` | 字符串 | 是 | — | 必须为 `"local"` |
| `command` | 字符串数组 | 是 | — | 可执行文件，后面跟参数 |
| `cwd` | 字符串 | 否 | 工作区 | 进程目录；相对路径从工作区解析 |
| `environment` | 对象 | 否 | — | 字符串变量，追加到 OpenCode 继承到的进程环境上 |
| `disabled` | 布尔 | 否 | `false` | 为 `true` 时不连接 |
| `codemode` | 布尔 | 否 | `true` | 设为 `false` 时工具直接暴露，不走 Code Mode |
| `timeout` | 对象 | 否 | — | 按 server 覆盖超时 |
| `protocol` | 字符串 | 否 | `legacy` | `legacy`、`auto`、`2026-07-28` |
| `pool` | 布尔 | 否 | `false` | 跨目录共享一条连接 |

工作目录这类进程选项，命令行不方便表达，写进配置：

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "everything": {
        "type": "local",
        "command": ["npx", "-y", "@modelcontextprotocol/server-everything"],
        "cwd": ".",
        "environment": {
          "LOG_LEVEL": "info",
          "MCP_API_KEY": "{env:MCP_API_KEY}",
        },
      },
    },
  },
}
```

## 远程 server：字段全表

远程 server 使用 MCP Streamable HTTP 传输，要一个绝对的 URL：

```sh
opencode mcp add context7 --url https://mcp.context7.com/mcp
```

请求头用重复的 `--header` 传。`{env:NAME}` 要加引号，让 shell 原样写入：

```sh
opencode mcp add context7 --url https://mcp.context7.com/mcp --header 'CONTEXT7_API_KEY={env:CONTEXT7_API_KEY}'
```

| 字段 | 类型 | 必需 | 默认 | 说明 |
|---|---|---|---|---|
| `type` | 字符串 | 是 | — | 必须为 `"remote"` |
| `url` | 字符串 | 是 | — | 绝对的 Streamable HTTP 端点 |
| `headers` | 对象 | 否 | — | 发往端点的字符串 HTTP 头 |
| `oauth` | 对象或 `false` | 否 | 启用 | OAuth 设置；`false` 关闭 OAuth |
| `disabled` | 布尔 | 否 | `false` | 为 `true` 时不连接 |
| `codemode` | 布尔 | 否 | `true` | 设为 `false` 时工具直接暴露，不走 Code Mode |
| `timeout` | 对象 | 否 | — | 按 server 覆盖超时 |
| `protocol` | 字符串 | 否 | `legacy` | `legacy`、`auto`、`2026-07-28` |
| `pool` | 布尔 | 否 | `false` | 跨目录共享一条连接 |

密钥放环境变量，别写进文件：

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "context7": {
        "type": "remote",
        "url": "https://mcp.context7.com/mcp",
        "oauth": false,
        "headers": {
          "CONTEXT7_API_KEY": "{env:CONTEXT7_API_KEY}",
        },
      },
    },
  },
}
```

## 环境变量：`{env:NAME}`，不是 `$NAME`

```jsonc
{
  "environment": {
    "MCP_API_KEY": "{env:MCP_API_KEY}",
  },
}
```

两条规则：

- 用 `{env:NAME}` 做环境变量替换。JSON 字符串里的 shell 表达式（如 `$NAME`）**不会**被展开。
- 官方示例里出现过 `{env:NAME}` 的位置：`environment` 的值、`headers` 的值、`oauth.client_id`、`oauth.client_secret`。

## 鉴权之一：OAuth

远程 server 默认启用 OAuth，除非 `oauth` 为 `false`。OpenCode 自己发现授权服务器，用 PKCE 登录，刷新 token。凭据存在项目配置之外。

大多数 server 只需要一个 URL：

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "sentry": {
        "type": "remote",
        "url": "https://mcp.sentry.dev/mcp",
      },
    },
  },
}
```

需要登录时运行 `/mcps`，选中它，在浏览器里完成授权。CLI 能启动同一流程：

```sh
opencode mcp auth sentry
```

### 浏览器在另一台机器上

OpenCode 跑在 SSH、容器或远程服务器上时，登录后浏览器够不到 OpenCode，会停在一个加载不出来的页面。把地址栏里那个页面的 URL 复制下来，粘贴进登录提示框：

```text
http://127.0.0.1:52817/callback?code=...&state=...
```

这个提示框出现在 `/mcps`、`opencode mcp auth`，以及桌面端和 Web 端的登录对话框里——此时 OpenCode 一直在等浏览器。

### 客户端怎么注册

OpenCode 向授权服务器表明身份，取**第一个适用**的方法：

| 方法 | 何时使用 |
|---|---|
| 预注册客户端 | 配置了 `oauth.client_id` |
| 客户端 ID 元数据文档（CIMD） | 授权服务器支持 CIMD 和公共客户端，且没有设置 `oauth.redirect_uri` |
| 动态客户端注册（DCR，RFC 7591） | 以上都不适用；OpenCode 注册一个客户端，之后登录复用它 |

CIMD 的开关在授权服务器的元数据里：

```json
{
  "issuer": "https://auth.example.com",
  "client_id_metadata_document_supported": true,
  "token_endpoint_auth_methods_supported": ["none"]
}
```

走 CIMD 时，OpenCode 把自己的元数据文档 URL 当作 `client_id` 发出去，跳过注册：

```text
https://opencode.ai/oauth/opencode/client.json
```

这份文档允许下面几个不带端口的回环回调地址：

- `http://127.0.0.1/callback`
- `http://localhost/callback`
- `http://127.0.0.1/mcp/oauth/callback`（给旧客户端）

授权服务器接受这些回调的任意回环端口，所以 `callback_port` 能和 CIMD 配合。自定义的 `redirect_uri` 做不到，一旦设置，OpenCode 就退回 DCR。授权服务器既不支持 CIMD 也不支持 DCR 时，只能配预注册客户端。

### 预注册客户端

provider 给了 client 凭据时，用 V2 的 snake_case 字段：

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "company-tools": {
        "type": "remote",
        "url": "https://mcp.example.com/mcp",
        "oauth": {
          "client_id": "{env:MCP_CLIENT_ID}",
          "client_secret": "{env:MCP_CLIENT_SECRET}",
          "scope": "tools:read tools:execute",
          "callback_port": 19876,
          "redirect_uri": "http://127.0.0.1:19876/callback",
        },
      },
    },
  },
}
```

| 字段 | 说明 |
|---|---|
| `client_id` | 预注册的 client ID，优先于 CIMD 和 DCR |
| `client_secret` | 机密客户端的 secret，放在 token 请求体里发送；公共客户端省略它 |
| `scope` | 空格分隔的 scope；默认取 server 拒绝未认证请求时声明的那个 scope |
| `callback_port` | 本地回调端口，`1` 到 `65535`；默认先用 `redirect_uri` 的端口，再用一个可用的临时端口 |
| `redirect_uri` | 预注册的回环 URI，其路径和端口要能到达本地的回调监听；设置它会禁用 CIMD |
| `auth_server_metadata_url` | 授权服务器的 OAuth 或 OpenID Connect 元数据文档 URL；MCP server 没有发布指明授权服务器的受保护资源元数据时才设 |

要重新登录或换账号，先清掉已存的凭据：

```sh
opencode mcp logout sentry
```

## 鉴权之二：API key 与请求头

`oauth: false` 只在 server **完全**使用 API key 或其它请求头凭据时才用：

```jsonc
{
  "type": "remote",
  "url": "https://mcp.example.com/mcp",
  "oauth": false,
  "headers": { "Authorization": "Bearer {env:MCP_API_KEY}" },
}
```

判断方法很简单：server 文档里给的是一个固定的 key，就 `oauth: false` 加 `headers`；给的是「用浏览器登录」，就只填 URL。

## 工具怎么到模型面前：Code Mode 与 `codemode: false`

**名字规范化**。OpenCode 把工具命名为 `<server>_<tool>`，把字母、数字、`_`、`-` 以外的字符都替换成 `_`：

```text
server: context 7
tool:   resolve.library/id
name:   context_7_resolve_library_id
```

所以 server 名取短的，并确保规范化之后仍然唯一。

**默认走 Code Mode**。agent 通过 `execute` 在 server 的命名空间下调用工具：

```text
tools.context_7.resolve_library_id(...)
```

**`codemode: false` 让工具留在原生工具列表**。当一个 server 的工具必须留在 provider 的原生工具列表里时，才这样设：

```jsonc
{
  "mcp": {
    "servers": {
      "context7": {
        "type": "remote",
        "url": "https://mcp.context7.com/mcp",
        "codemode": false,
      },
    },
  },
}
```

两种方式的差别：

| | Code Mode（默认） | `codemode: false` |
|---|---|---|
| agent 怎么调 | 在 `execute` 里按 `tools.<server>.<tool>(...)` 调 | 每个工具作为独立工具直接调用 |
| 工具定义 | 经 Code Mode 到达 | 直接列出，每个工具带着完整定义进每一次请求 |
| 何时用 | 默认 | 工具必须留在 provider 的原生工具列表时 |

**server instructions**。server 在初始化时返回 instructions，OpenCode 把它加进系统提示：

```text
<mcp_instructions>
  <server name="sentry">
    Search for an existing issue before creating a new one.
  </server>
</mcp_instructions>
```

对走 Code Mode 的 server，OpenCode 会多加一行，告诉 agent 去哪找这个 server 的工具。两种情况下这段会变：

- agent 的权限拒掉了该 server 的**全部**工具，instructions 被省略。
- agent 被拒 `execute`，工具改为直接列出，instructions 保留，但不带 Code Mode 那一行。

## 权限：不断开 server，只藏起或拒掉某些工具

用权限动作匹配规范化后的 `<server>_<tool>` 名：

```jsonc
{
  "permissions": [
    {
      "action": "context7_*",
      "resource": "*",
      "effect": "deny",
    },
  ],
}
```

读 MCP 资源走两个内置工具，`list_mcp_resources` 和 `read_mcp_resource`，各有一个权限动作：

| 动作 | 资源 |
|---|---|
| `opencode_list_mcp_resources` | server 名 |
| `opencode_read_mcp_resource` | `<server>:<uri>` |

比如放行 `docs` server 的所有读取：

```jsonc
{
  "permissions": [
    {
      "action": "opencode_read_mcp_resource",
      "resource": "docs:*",
      "effect": "allow",
    },
  ],
}
```

权限规则的完整语法见 [07-Permission](./07-Permission.md)。组织级整体禁用走 `policies` 的 `mcp.use`。

## MCP prompts 当命令用

MCP prompts 变成命令，名字是 `<server>:<prompt>`，规范化规则相同：

```text
/context_7:find_docs react "server components"
```

命令文本按顺序填进 prompt 的参数：空格分隔，含空格的值加引号。

## 超时：三个字段，两级配置

超时是正整数毫秒。全局默认写在 `mcp.timeout`，单个 server 的 `timeout` 对象覆盖其中匹配的项：

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "timeout": {
      "startup": 45000,
      "catalog": 30000,
      "execution": 600000,
    },
    "servers": {
      "slow-tools": {
        "type": "remote",
        "url": "https://mcp.example.com/mcp",
        "timeout": {
          "catalog": 60000,
        },
      },
    },
  },
}
```

| 超时 | 默认 | 管什么 |
|---|---|---|
| `startup` | 30 秒 | 传输连接和 server 初始化 |
| `catalog` | 30 秒 | 列出 tools、prompts、resources、resource templates |
| `execution` | 12 小时 | 工具调用、prompt 获取、资源读取 |

算例：上面这份配置里，`slow-tools` 的 `catalog` 是 60 秒（自己覆盖），`startup` 是 45 秒、`execution` 是 600 秒（继承 `mcp.timeout`）。没写的项回落到出厂默认。

## 协议版本：`protocol`

OpenCode 默认用经典的 MCP `initialize` 握手打开每个 server。要和基于 2026-07-28 修订版的 server 对话，设 `protocol`：

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "modern": {
        "type": "remote",
        "url": "https://mcp.example.com/mcp",
        "protocol": "auto",
      },
    },
  },
}
```

| 取值 | 行为 |
|---|---|
| `legacy` | 默认。发送 `initialize`，支持到 2025-11-25 的协议修订版 |
| `auto` | 用 `server/discover` 探测 2026-07-28 修订版，server 不支持时回落到 `legacy` |
| `2026-07-28` | 要求 2026-07-28 修订版；对更老的 server 连接失败 |

**`auto` 别当默认用**。探测一个本地的 `legacy` server 会多起一个短命的进程；如果这个 server 忽略未知请求，探测可能一直等到 startup 超时。`auto` 只给确实需要的 server。

## 共享连接：`pool`

一个 OpenCode server 可以同时打开多个目录，每个目录各自连一遍每个 MCP server。设 `pool` 为 `true`，设置相同的目录就能共享一条连接和一份工具列表：

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "cloudflare": {
        "type": "remote",
        "url": "https://mcp.cloudflare.com/mcp",
        "pool": true,
      },
    },
  },
}
```

规则有五条：

| 规则 | 说明 |
|---|---|
| 只共享新协议的连接 | 只有 2026-07-28 修订版的连接才共享。设了 `pool` 而没设 `protocol`，等于 `auto`；server 回的是旧修订版，或被设成 `legacy`，就还是每个目录一条 |
| 设置必须一致 | 远程 server 看 URL、headers、OAuth 设置和已登录账号；本地 server 看命令、工作目录、环境变量。超时和 `protocol` 也要一致 |
| 名字可以不同，OAuth 除外 | server 名不需要一致，但登录信息按名字存，所以 OAuth server 只有同名才共享 |
| 本地 server 的边界 | 只在本机的目录之间共享，跨项目共享要有固定的 `cwd`（如 `"~"`）。没有的话它跑在每个项目自己的目录里，各连一条，OpenCode 会记一条警告 |
| 生命周期 | 共享连接没有 roots；工具请求输入时，请求出现在发起调用的目录。最后一个使用它的目录关闭或断开 server 时，连接关闭 |

## 开与关

| 想做什么 | 怎么做 |
|---|---|
| 保留配置但不连接 | `"disabled": true` |
| 只是暂时断开 | `/mcps` 里断开。**不改配置**，下次还会连 |
| 长期保持断开 | 同样用 `"disabled": true` |
| 彻底删除 | 从添加它的项目或全局配置里删掉这个条目 |
| 改 OAuth 客户端设置、超时、工作目录 | 直接改配置，`/mcps` 里改不了 |

## 两个容易忽略的细节

**输入请求**。server 可以在一次调用过程中请求输入（MCP elicitation）。OpenCode 把请求显示成表单，URL 请求则显示成一个可打开的链接：

```text
sentry is requesting input
```

关掉表单，就是取消这个请求。

**session ID**。代表会话发起的调用，OpenCode 会在 `CallToolRequest.params._meta["ai.opencode/sessionID"]` 里带上会话 ID。stdio 和 Streamable HTTP 上的直接工具调用与 Code Mode 调用都适用：

```json
{
  "method": "tools/call",
  "params": {
    "name": "lookup",
    "arguments": { "query": "example" },
    "_meta": { "ai.opencode/sessionID": "ses_..." }
  }
}
```

这个 ID 是请求元数据，不是工具参数，所以模型可见的 schema 里没有它。把它当作不透明的关联值：

| 规则 | 行为 |
|---|---|
| 身份 | 标识发起调用的 OpenCode 会话，不是 MCP 传输会话 |
| 是否存在 | 没有会话上下文的调用里可能没有它 |
| 安全 | 不要单独拿它做认证或授权 |
| 隐私 | 远程 server 收到的是原始 ID，可能记录或保留 |

## 三个可跑示例

**示例 1：Context7，远程 + API key**

```sh
export CONTEXT7_API_KEY=你的key
opencode mcp add context7 --url https://mcp.context7.com/mcp --header 'CONTEXT7_API_KEY={env:CONTEXT7_API_KEY}'
opencode mcp list
```

等价的手写配置：

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "context7": {
        "type": "remote",
        "url": "https://mcp.context7.com/mcp",
        "oauth": false,
        "headers": {
          "CONTEXT7_API_KEY": "{env:CONTEXT7_API_KEY}",
        },
      },
    },
  },
}
```

**示例 2：本地 server，带环境变量和工作目录**

```sh
opencode mcp add everything --env LOG_LEVEL=info -- npx -y @modelcontextprotocol/server-everything
```

等价的手写配置：

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "everything": {
        "type": "local",
        "command": ["npx", "-y", "@modelcontextprotocol/server-everything"],
        "cwd": ".",
        "environment": {
          "LOG_LEVEL": "info",
          "MCP_API_KEY": "{env:MCP_API_KEY}",
        },
      },
    },
  },
}
```

**示例 3：Sentry，远程 + OAuth**

```sh
opencode mcp add sentry --url https://mcp.sentry.dev/mcp
opencode mcp auth sentry
opencode mcp list
```

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "sentry": {
        "type": "remote",
        "url": "https://mcp.sentry.dev/mcp",
      },
    },
  },
}
```

换账号或重新登录：`opencode mcp logout sentry`。

官方文档里出现过的 server 地址：

| 服务 | URL | 用途 |
|---|---|---|
| Context7 | `https://mcp.context7.com/mcp` | 库文档检索 |
| Sentry | `https://mcp.sentry.dev/mcp` | 线上错误追踪 |
| Cloudflare | `https://mcp.cloudflare.com/mcp` | 官方 `pool` 示例用的 server |

本文上一版还列了 Grep by Vercel（`https://mcp.grep.app`，GitHub 代码搜索），2026-11-23 抓取的 V2 页里没有出现，保留备查，以官方为准。

## 踩坑

每条按「症状 → 原因 → 解法」：

**1. 照 V1 写法把 server 直接写在 `mcp` 下，`enabled: false` 也关不掉**
- 原因：V2 要求 `mcp.servers`；开关字段是 `disabled`，没有 `enabled`。
- 解法：挪到 `mcp.servers` 下，用 `"disabled": true`。

**2. `opencode mcp list` 显示 `needs authentication`**
- 原因：远程 server 默认走 OAuth，还没登录。
- 解法：`/mcps` 里选中它登录，或 `opencode mcp auth <name>`。

**3. 在 SSH、容器里登录 OAuth，浏览器页面一直加载不出来**
- 原因：浏览器够不到另一台机器上的 OpenCode 回调。
- 解法：把该页面的 URL 从地址栏复制下来，粘进登录提示框。

**4. 用 API key 的远程 server 也被拉去走 OAuth**
- 原因：远程 server 默认启用 OAuth。
- 解法：`"oauth": false`，key 放 `headers`。

**5. JSON 里写了 `$NAME`，环境变量没进去**
- 原因：JSON 字符串里的 shell 表达式不展开。
- 解法：写 `{env:NAME}`。

**6. 给 server 设了 `protocol: auto`，启动变慢，还多出一个进程**
- 原因：探测本地的 `legacy` server 会多起一个短命进程；server 忽略未知请求时，探测可能等到 startup 超时。
- 解法：`auto` 只给确实需要 2026-07-28 修订版的 server。

**7. 设了 `pool: true`，每个目录还是各连一个**
- 原因：只有 2026-07-28 修订版的连接才共享；而且 URL、headers、OAuth 设置与已登录账号、超时、`protocol` 必须一致，本地 server 还要有固定的 `cwd`。
- 解法：逐项对齐；本地 server 跨项目共享要写死 `cwd`（如 `"~"`）。

**8. 想在子目录覆盖同名 server 的一个字段，结果其它字段没了**
- 原因：高优先级配置替换的是整个 server 对象。
- 解法：用不同的名字，或把必填字段重复一遍。

**9. 给 MCP 工具写了 deny 规则，工具照样在**
- 原因：动作名要用规范化后的 `<server>_<tool>`，原名里的空格、`.`、`/` 都已换成 `_`。
- 解法：按规范化后的名字写，如 `context_7_*`。

**10. 在 `/mcps` 里断了连接，下次启动又连上了**
- 原因：`/mcps` 里断开不改配置。
- 解法：要长期不连，写 `"disabled": true`。

**11. MCP 装多了，上下文吃紧**
- 原因：MCP 工具消耗模型上下文；直接列出的工具每个都带着完整定义进每一次请求。
- 解法：只留真用的 server，其余 `disabled`；个别工具用权限 deny 掉。

**12. 设了 `protocol: "2026-07-28"`，老 server 连不上**
- 原因：这个取值要求 server 支持该修订版，对更老的 server 连接失败。
- 解法：改回 `legacy`，或用 `auto` 让它自己回落。

## 决策指引

| 你的情况 | 怎么配 |
|---|---|
| 只读文档检索起步 | Context7：远程 + API key（示例 1） |
| SaaS，要用个人身份访问 | 远程 + OAuth，只填 URL（示例 3） |
| 本地工具、本地数据库 | `local` + `command`（示例 2） |
| 密钥不能进仓库 | `{env:NAME}`，值放环境变量 |
| 远程机器上登录 OAuth | 复制回调页 URL，粘进登录提示框 |
| provider 给了 client 凭据 | `oauth.client_id` 等预注册字段 |
| 工具必须留在原生工具列表 | `codemode: false` |
| 多目录共用一条连接 | `pool: true`，设置保持一致 |
| 只想禁某几个工具 | `permissions` 里 deny `<server>_<tool>` |
| 临时不用了 | `"disabled": true` |
| 组织统一禁用 | `policies` 的 `mcp.use` |

三条「别」：别把 server 全开着，每个都占上下文；别把 `protocol: auto` 当默认，它有探测开销；别用 `codemode: false` 没事找事，工具直接列出后每个都带完整定义进每次请求。

**最佳实践**：在 `AGENTS.md` 里写清「什么需求找哪个 server」——「需要搜文档时用 `context7`」「线上 bug 先查 `sentry`」。MCP 装上不写规则，agent 可能想不到调用。Context7 那边给的触发话术就是「use context7」。`AGENTS.md` 的写法见 [03-AGENTS](./03-AGENTS.md)。

## 参考来源

- [OpenCode Docs — MCP servers](https://opencode.ai/docs/mcp-servers/)（2026-11-23 抓取，2026-11-24 复核）
- [OpenCode Docs — Tools](https://opencode.ai/docs/tools/)（2026-11-23 抓取，2026-11-24 复核）

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
