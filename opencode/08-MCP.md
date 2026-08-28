# MCP（外部连接，与 Claude Code 互通）

> Model Context Protocol——把外部工具 / 服务接给 AI 用的标准协议。**关键**：跨工具标准协议，OpenCode 和 Claude Code 用同一套规范，写一次 MCP server 两边都能用。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md) | CC 的 MCP 见 [../claude-code/06-MCP.md](../claude-code/06-MCP.md)
>
> 基于 [opencode.ai/docs/mcp-servers](https://opencode.ai/docs/mcp-servers/) 核实（核实日期 2026-08-27，以英文页为准），版本以官方为准。

**是什么**：**Model Context Protocol**——一个把外部工具 / 服务（数据库、API、第三方系统）接给 AI 用的标准协议。官网 mcp-servers 页：「OpenCode supports both local and remote servers. Once added, MCP tools are automatically available to the LLM alongside built-in tools」。

**什么时候用**：内置工具（read、edit、bash……）是通用的，但你团队可能有内部系统（Jira、内部文档库、私有数据库）想让 AI 直接调——MCP 就是那根管子。**关键**：MCP 是**跨工具标准协议**，OpenCode 和 Claude Code 用的同一套 MCP 规范，写一次 MCP server 两边都能用。**我推荐**：先接 Context7 这类只读文档检索起步（搜库文档巨好用），再上你天天真用的系统——MCP 每多一个 server 就多一份 context 开销（见文末踩坑），不是越多越好。

**两种传输类型**（官网 mcp-servers 页）：

| 类型 | 协议 | 适用 |
|---|---|---|
| `local` | stdio（本地进程） | 本地工具，命令行启动的 server |
| `remote` | SSE / Streamable HTTP | 远程服务、SaaS MCP（Sentry、Context7 等） |

![图：两种 MCP 传输对比](../assets/oc-mcp-transport.png)
*图：本地走 stdio 进程管道（`command` 数组启动），远程走 Streamable HTTP（`url` + OAuth）——两种传输共用一套配置键。*

**Local（stdio）配置示例**：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "my-local-mcp-server": {
      "type": "local",
      "command": ["npx", "-y", "my-mcp-command"],
      "enabled": true,
      "environment": { "MY_ENV_VAR": "my_env_var_value" },
      "timeout": 5000
    }
  }
}
```

| 选项 | 类型 | 必需 | 说明 |
|---|---|---|---|
| `type` | String | 是 | 必须为 `"local"` |
| `command` | Array | 是 | 启动 MCP server 的命令和参数 |
| `cwd` | String | 否 | 工作目录（相对路径从 workspace 解析） |
| `environment` | Object | 否 | 环境变量 |
| `enabled` | Boolean | 否 | 启动时是否启用 |
| `timeout` | Number | 否 | 拉取工具超时（ms），默认 5000 |

**Remote（HTTP/SSE）配置示例**：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "my-remote-mcp": {
      "type": "remote",
      "url": "https://my-mcp-server.com",
      "enabled": true,
      "headers": { "Authorization": "Bearer MY_API_KEY" }
    }
  }
}
```

| 选项 | 类型 | 必需 | 说明 |
|---|---|---|---|
| `type` | String | 是 | 必须为 `"remote"` |
| `url` | String | 是 | 远程 server 地址 |
| `enabled` | Boolean | 否 | 启动时是否启用 |
| `headers` | Object | 否 | 请求头，支持 `{env:VAR}` 替换（见下） |
| `oauth` | Object \| `false` | 否 | OAuth 认证配置，或 `false` 关闭 OAuth 自动检测（见下） |
| `timeout` | Number | 否 | 拉取工具超时（ms），默认 5000 |

**OAuth（远程 MCP 认证）**：OpenCode 自动处理远程 MCP 的 OAuth 认证——检测到 **401** 响应即自动启动 OAuth 流，若 server 支持**动态客户端注册（RFC 7591）**则自动注册，token 安全存储在 `~/.local/share/opencode/mcp-auth.json`。大多数 OAuth-enabled server（如 Sentry）**无需额外配置**，配好 `url` 即可。`oauth` 字段用于精细控制：

```json
{
  "mcp": {
    "my-oauth-server": {
      "type": "remote",
      "url": "https://my-mcp-server.com",
      "oauth": {
        "clientId": "{env:MY_MCP_CLIENT_ID}",
        "clientSecret": "{env:MY_MCP_CLIENT_SECRET}",
        "scope": "read write"
      }
    },
    "my-api-key-server": {
      "type": "remote",
      "url": "https://api-key-server.com",
      "oauth": false,
      "headers": { "Authorization": "Bearer {env:MY_API_KEY}" }
    }
  }
}
```

| OAuth 选项 | 类型 | 说明 |
|---|---|---|
| `oauth` | Object \| `false` | OAuth 配置对象；设 `false` 禁用 OAuth 自动检测（用于 API key 认证的 server） |
| `clientId` | String | OAuth client ID；**不填**则尝试动态客户端注册（RFC 7591） |
| `clientSecret` | String | 授权服务器要求时的 client secret |
| `scope` | String | 授权时请求的 scope |

**批量控制某 server 的工具**：MCP 工具名前缀就是 server 名，权限键按底层工具名做通配匹配，一条规则关掉整个 server 的工具——

```json
{ "permission": { "mymcpservername_*": "deny" } }
```

想局部放开：全局 `deny`，再在具体 agent 的 `permission` 里对该模式设 `allow`（见 [09-Agent](./09-Agent.md)）。**临时关 server 最省事的是 `enabled: false`**——直接不加载，不用记工具名前缀。

> 对比英文官方页（[opencode.ai/docs/mcp-servers](https://opencode.ai/docs/mcp-servers/)）核实：`oauth` 字段、`{env:VAR}` 替换、动态客户端注册（RFC 7591）、`mcp-auth.json` token 存储路径，均为 2026-07-09 核实。中文官网（docs/zh-cn/mcp-servers）部分字段漏译，以英文页为准。

**`{env:VAR}` 变量替换**：`headers`、`oauth.clientId`、`oauth.clientSecret` 等字段值支持 `{env:VAR}` 语法，从环境变量注入敏感值（API key 不硬编码进配置）。例如 `"Authorization": "Bearer {env:CONTEXT7_API_KEY}"`。

**组织级远程默认值**（企业场景）：组织可通过 `.well-known/opencode` 端点提供默认的远程 MCP server。这些 server **默认禁用**，成员按需在本地配置里加 `enabled: true` 启用（本地配置覆盖组织远程默认）：

```json
{
  "mcp": {
    "org-sentry": { "enabled": true }
  }
}
```

**常用 MCP server 速查**：

| 服务 | url | 用途 |
|---|---|---|
| Sentry | `https://mcp.sentry.dev/mcp` | 线上错误追踪，OAuth 认证 |
| Context7 | `https://mcp.context7.com/mcp` | 库文档检索，付费加 `CONTEXT7_API_KEY` |
| Grep by Vercel | `https://mcp.grep.app` | GitHub 代码搜索 |

**CLI 命令速查**：

| 命令 | 作用 |
|---|---|
| `opencode mcp add` | 交互式添加（写入 `opencode.json` 的 `mcp` 段） |
| `opencode mcp list` | 看已配的 server 和连接状态 |
| `opencode mcp auth <name>` | OAuth 远程 MCP 浏览器授权 |
| `opencode mcp auth list` | 列所有 OAuth-capable server 及认证状态 |
| `opencode mcp logout <name>` | 清除凭据（token 存 `~/.local/share/opencode/mcp-auth.json`） |
| `opencode mcp debug <name>` | 显示认证状态 + 测试 HTTP 连通性 + 尝试 OAuth 发现流（**排错第一步**） |

**第一次接一个 MCP（照着做）**：① 找到启动命令（本地 server 一般是 `npx -y xxx` 这类包）或远程 URL；② 跑 `opencode mcp add`，交互式选 local/remote 把参数填进去；③ `opencode mcp list` 看连接状态，绿了就能在对话里用。不想要了就 `enabled: false`，或直接从配置里删掉 `mcp` 段。

**踩坑 / 注意**：

- **远程 MCP 优先选 Streamable HTTP，慎用 SSE**——官网未对 SSE 兼容性作稳定保证，优先使用官网推荐的 Streamable HTTP。
- **MCP server 会显著增加 context**——GitHub MCP server 特别耗 token，工具多时容易超 context 上限，按需启用而非全开。
- `enabled: false` 可临时禁用 MCP 而不删配置，便于排查。

**最佳实践**：在 `AGENTS.md` 里写「需要搜文档时用 `context7` 工具」「查代码示例搜 `gh_grep`」「线上 bug 先查 `sentry`」让 agent 自动用 MCP——官网也是这么示范的；MCP 装上不写规则，agent 可能想不到调用。Context7 的官方推荐触发话术就是「use context7」。

> 完整 MCP 配置（stdio / SSE / HTTP、local / project / shared scope）见 [12-命令速查表](./12-命令速查表.md) 第 8 节。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
