# Obsidian + MCP + RAG：把 vault 变成 AI 知识库

> 配合各 MCP server 的 GitHub README + 官方文档核实，核实日期 2026-08-27。2026-11-24 复核：Claude Code、OpenCode V2、Codex、Gemini CLI 四家的 MCP 写法逐条对照各自官方文档重核（文档缓存抓取于 2026-11-23）；Obsidian 侧各 MCP server 的版本号与能力已于 2026-11-26 按各仓库 README、`manifest.json` / `package.json` 与官方目录页复核。MCP 生态更新极快，配置以仓库 README 最新版为准。

你已经把 Obsidian 用起来了，现在想让 Claude Code / OpenCode 直接读你的笔记，甚至让整库能被问答——这是这篇要解决的。它是 Obsidian 和本仓库 OpenCode/Claude Code 章节的**最强连接点**：通过 MCP，让 CC/OC 直接读写你的 vault；通过 RAG，让 vault 变成可问答的 AI 知识库。

**这篇怎么读**：只想让 CC 读笔记，看 ③ 的 Claude Code 小节抄配置就够（5 分钟跑通）；用 OpenCode / Codex / Gemini CLI 的直接跳到对应小节——四家字段名互不相同，别照搬；要对比所有 MCP server 再选型，看 ②；RAG 的 chunking / embedding 选型 / 索引格式 / 排错细节在 [05-RAG深度](./05-RAG深度.md)，这篇只给方案级结论，不重复展开。

**本轮复核改了什么**：

- 路线 A 原来只有 Claude Code 命令行和 Cursor JSON 两种写法，现在四家客户端各一段，附参数表和验证命令。
- 纠正最容易踩的一处：Gemini CLI 的 Streamable HTTP 字段是 `httpUrl`，`url` 在它那里指 SSE，和另外三家正相反。
- 补两条官方硬规则：Claude Code 里只有 `url` 没有 `type` 的条目会被跳过；OpenCode V2 的 server 必须放在 `mcp.servers` 下。
- 端到端架构补了文字版分层；Obsidian CLI 的导览改指向专篇 [07-Obsidian-CLI与URI](./07-Obsidian-CLI与URI.md)。

## ① 三个关键结论（先记住）

1. **Local REST API 插件自带 MCP 端点**（v4.0 起内置，2026-11-26 核实现版 **v5.5.2**，2026-10-17 发布）——不再需要任何第三方 bridge。这是 2025 年以来的范式转移：过去所有「Obsidian MCP server」本质都是这个 REST API 的桥，现在桥被官方收编进了插件本体（[coddingtonbear/obsidian-local-rest-api](https://github.com/coddingtonbear/obsidian-local-rest-api)）。注意版本配套：5.0.0/5.0.1 曾要求当时还是 catalyst 抢先版的 Obsidian 1.13.1，5.0.2 一度下探到 1.8.7；Obsidian 1.13 全量公开后，5.1.0 要求 ≥1.13.1，直接升本体即可。
2. **Copilot v4 原生集成 OpenCode / Claude Code / Codex**——Obsidian 不再只是「被 CC 读的客体」，而是 CC 的**宿主**。这是本仓库的 OpenCode/Claude Code 章节与 Obsidian 的天然桥梁。
3. **`mark3dlabs/obsidian-mcp` 不存在**——2026-08 多路搜索（GitHub / smithery）查无此仓库，应为记忆错误。真正主流的 MCP server 见 ②。

## ② Obsidian MCP server 对比（存在性 2026-08 核实；版本号与工具数 2026-11-26 复核）

| 仓库 / 形态 | 能力 | 前置 | 链接 |
|---|---|---|---|
| **coddingtonbear/obsidian-local-rest-api**（2026-11-26 核实现版 v5.5.2，**官方 MCP 内置**，需 Obsidian ≥1.13.1） | Streamable HTTP 端点，README「Available tools」列出 20 个内置 tool（其中 3 个依赖签名 URL，默认开启）：列目录/读/写/追加/精改/删除/移动/复制 note、读附件、全文与 JsonLogic 搜索、tag、命令面板、打开文件等（5.x 起：去掉 periodic notes 工具、新增 `vault_copy`）；开放扩展接口供其他插件挂自定义路由和 MCP tools | 无（插件本体，自签证书） | [GitHub](https://github.com/coddingtonbear/obsidian-local-rest-api) |
| **cyanheads/obsidian-mcp-server**（npm/bun，TS，2026-11-26 核实现版 v3.9.0，Apache-2.0） | **14 Tools** + Resources：读/写/精改 note、tag、frontmatter、BM25 Omnisearch、JSONLogic、human-in-the-loop 删确认（需 `OBSIDIAN_DELETE_ELICITATION=true` 开启，默认不询问、首次调用即删）、正则 `replace_in_note`；STDIO + Streamable HTTP + Docker + JWT/OAuth；folder 级读写权限（`OBSIDIAN_READ_PATHS`/`WRITE_PATHS`、`OBSIDIAN_READ_ONLY` 总闸）。⚠️ 命令面板两个工具默认关，要 `OBSIDIAN_ENABLE_COMMANDS=true` 显式开。⚠️ 兼容 Local REST API v4.0.0–v5.x（v6 出来前别盲升前置）；从源码构建要 Bun ≥1.4.4 或 Node.js ≥24 | Local REST API 插件 | [GitHub](https://github.com/cyanheads/obsidian-mcp-server) |
| **MarkusPfundstein/mcp-obsidian**（uvx Python，注意拼写是 **Pfundstein**；Python ≥3.11） | 7 个 tool：`list_files_in_vault/dir`、`get_file_contents`、`search`、`patch_content`、`append_content`、`delete_file`。锁 `mcp` SDK `>=1.1.0,<2.0.0`（用的 1.x low-level Server API，装到 mcp 2.0 会 import 崩） | Local REST API 插件 + API key | [GitHub](https://github.com/MarkusPfundstein/mcp-obsidian) |
| **aaronsb/obsidian-mcp-plugin**（官方目录名 "Semantic Notes Vault MCP"，MIT，2026-11-26 目录页显示下载 3.2 万） | **8 个语义 tool 组**：vault/edit/view/graph/workflow/dataview/bases/system；强调**知识图谱遍历**而非单文件；多 vault 端口隔离 | 无外部进程（插件内嵌 HTTP server，HTTP `:3001` / 自签 HTTPS `:3443`） | [GitHub](https://github.com/aaronsb/obsidian-mcp-plugin) · [目录页](https://community.obsidian.md/plugins/semantic-vault-mcp) |
| **jacksteamdev/obsidian-mcp-tools**（社区插件） | ⚠️ **仓库已归档（archived），停止维护**——仅存量参考，不建议新装 | Local REST API（必）；Smart Connections + Templater（推荐） | [GitHub](https://github.com/jacksteamdev/obsidian-mcp-tools) |

**选型**：
- **最快跑通** → Local REST API 内置 MCP（无 bridge，原生）
- **最全功能 + 企业级权限/审计** → `cyanheads/obsidian-mcp-server`（folder 权限、Omnisearch、Docker）
- **知识图谱语义导航 / 把 Dataview、Bases 当 AI 接口** → `aaronsb/obsidian-mcp-plugin`（graph traversal + dataview/bases 工具组）

> 官方注册表里 MCP 相关新面孔还有一批（2026-08 首查，2026-11-26 按[官方目录](https://community.obsidian.md/plugins/)复核，三个都还在列）：**Vault as MCP**（vault-as-mcp）、**REST and MCP server**（cli-rest-mcp）、**MCP Vault Bridge**（mcp-vault-bridge）等——质量参差，装前看仓库活跃度。

**五种方案差在进程边界**。Local REST API 的内置端点和 aaronsb 的内嵌 server 都在 Obsidian 进程里监听端口，客户端走 HTTP 直连，不依赖别的运行时。cyanheads 和 mcp-obsidian 是 Obsidian 之外的本地进程：客户端用 stdio 把它们拉起来，它们再去调 Local REST API。多一层就多一个要装的运行时（Node/Bun 或 Python），也多一处版本配套要盯。

## ③ 路线 A：Local REST API 内置 MCP（v5.x，推荐，最简）

前置：Obsidian 升到 ≥1.13.1，装 Local REST API 插件，复制 API key。

vault 侧的入口三样东西：Streamable HTTP 端点 `https://127.0.0.1:27124/mcp`、`Authorization: Bearer <API key>` 头、插件自签的证书。下面每个客户端做的都是「把这个 URL 和这个头发出去」，vault 侧不用动。

### 通用形状：Cursor / Claude Desktop

**Cursor**（`~/.cursor/mcp.json`）：

```json
{
  "mcpServers": {
    "obsidian": {
      "url": "https://127.0.0.1:27124/mcp/",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

**Claude Desktop**：不支持原生 HTTP，用 `mcp-remote` 桥接（[README](https://github.com/coddingtonbear/obsidian-local-rest-api) 给了完整 JSON）。

### 自签证书：先过这一关

> ⚠️ **自签证书**：HTTPS 端点用自签证书，**Claude Code 默认只信任自带的 Mozilla CA 和操作系统的证书库**，自签证书必须显式信任（依据 Claude Code 官方文档「企业网络配置」页）：
> ```bash
> export NODE_EXTRA_CA_CERTS=/path/to/vault/.obsidian/plugins/.../certificates/default.crt
> launchctl setenv NODE_EXTRA_CA_CERTS /path/to/vault/.obsidian/plugins/.../certificates/default.crt
> ```
> **别用 `NODE_TLS_REJECT_UNAUTHORIZED=0`**——会全局关掉 TLS 校验。

上面两条 `NODE_EXTRA_CA_CERTS` 命令和「别用 `NODE_TLS_REJECT_UNAUTHORIZED=0`」的写法出自 aaronsb/obsidian-mcp-plugin 的 README（2026-11-26 复核；代码里的证书路径是它自己的）。Local REST API README 现行写法（2026-11-26 复核）是从 `https://127.0.0.1:27124/obsidian-local-rest-api.crt` 下载插件自签的 CA 证书，在系统或 HTTP 客户端里信任（例如 `curl --cacert obsidian-local-rest-api.crt ...`）；信任不了就在插件设置里启用 HTTP server，改走 `http://127.0.0.1:27123/mcp/`。OpenCode、Codex、Gemini CLI 怎么信任自签证书，本轮资料没覆盖，以各自官方文档为准。

### Claude Code

```bash
claude mcp add --transport http obsidian https://127.0.0.1:27124/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

HTTP 是官方推荐的远程 server 传输方式。这条命令默认写进 `local` 作用域：只对你、只在当前项目生效。vault 是个人资产，加 `--scope user` 让所有项目都能用；`--scope project` 写的是项目根的 `.mcp.json`，那是给团队共享用的。

手写 `.mcp.json` 时的等价写法——`type` 不能省：

```json
{
  "mcpServers": {
    "obsidian": {
      "type": "http",
      "url": "https://127.0.0.1:27124/mcp/",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

> ⚠️ **这一步最容易漏**：JSON 条目只有 `url` 没有 `type` 时，Claude Code 按 stdio 去读，然后跳过这台 server，报 `MCP server "obsidian" has a "url" but no "type"; add "type": "http" (or "sse" / "ws") to this entry.` 上面给 Cursor 的那段 JSON 正是这个形状，搬进 Claude Code 必须补 `type`。`streamable-http` 是 `http` 的别名，从 server 文档抄来的配置不用改。

已经有别家的 `mcpServers` 块，可以整块喂给 `add-json`——只收 `mcpServers` 里面的对象，不收外层包装：

```bash
claude mcp add-json obsidian \
  '{"type":"http","url":"https://127.0.0.1:27124/mcp/","headers":{"Authorization":"Bearer YOUR_API_KEY"}}'
```

| 参数 / 字段 | 取值 | 默认 | 何时用 |
|---|---|---|---|
| `--transport`（`-t`） | `http` / `sse` / `stdio` | — | vault 端点用 `http`；SSE 传输已废弃 |
| `--header`（`-H`） | `"名称: 值"` | — | 放 Bearer 头 |
| `--scope`（`-s`） | `local` / `project` / `user` | `local` | 个人 vault 用 `user` |
| `--env`（`-e`） | `KEY=value`，可多个 | — | stdio 路线给桥进程传变量 |
| `--` | 分隔符 | — | 之后的内容原样交给 server 命令 |
| `type` | `http`（别名 `streamable-http`）/ `sse` / `ws` / `sdk` | — | JSON 写法必填；`sdk` 只有 SDK 宿主能注册，写进 `.mcp.json` 会被跳过 |
| `timeout` | 毫秒 | 继承 `MCP_TOOL_TIMEOUT` | 单台 server 工具调用的硬上限；小于 1000 的值被忽略 |
| `MCP_TIMEOUT` | 环境变量 | — | server 启动超时，例 `MCP_TIMEOUT=10000 claude` 是 10 秒 |

验证：

```bash
claude mcp list
claude mcp get obsidian
```

| 状态 | 含义 | 怎么办 |
|---|---|---|
| `✔ Connected` | 已连上 | — |
| `✘ Failed to connect` | 连不上。失败细节附在状态后，`claude mcp get` 显示在 `Issue:` 行 | 细节是 HTTP 状态码或错误码；凭据类文本会被打码 |
| `! Needs authentication` | 需要 OAuth 登录 | vault 端点用的是 API key，不是 OAuth；出现它先确认 Bearer 头带上了 |
| `⏸ Pending approval (run claude to approve)` | `.mcp.json` 里的项目级 server 还没批准 | 在该目录跑交互式 `claude` 批准。克隆的仓库不能给自己批准：写进仓库的 `enableAllProjectMcpServers` / `enabledMcpjsonServers` 在未信任的目录里不生效 |
| `⊘ Disabled for this project` | 在 `/mcp` 面板里被关掉 | 到 `/mcp` 重新打开 |

三条行为提前知道：

- **粘贴 key 的坑**：API key 复制时带了尾部换行，是「配置明明对却连不上」的常见原因。Claude Code 会警告 `Leading or trailing whitespace in: headers.Authorization`，但它不替你 trim，值按原样发出去——手改配置。
- **断了会不会自己好**：会话中途断开的远程 server，先重试 5 次，间隔从 1 秒起每次翻倍。都失败后，提示 `MCP server "obsidian" disconnected · still retrying · open /mcp to reconnect now` 表示后台还在重试（最长约一天）；提示只有 `open /mcp to reconnect` 表示不再重试。交互式终端里 `/mcp reconnect all` 一次重连所有失败的 server（v2.1.284 起）。首次连接遇到认证错误或 404 不重试——那是配置问题，等不好。
- **握手层**：Claude Code 每次启动选一个 MCP 运行时，v2 基于 MCP TypeScript SDK 2.0，多出 2026-07-28 协议修订。`MCP_SDK_GENERATION` 选 `v1` / `v2`，`MCP_PROTOCOL_NEGOTIATION` 选 `auto` / `legacy` 控制是否询问 server 新修订。vault 端点没特别说明时，两个都不用动。

### OpenCode V2

```bash
opencode mcp add obsidian --url https://127.0.0.1:27124/mcp
opencode mcp list
```

命令把 server 写进当前项目的配置；个人 vault 加 `--global` 让所有项目可用。连上的样子是 `✓ obsidian  connected`。

**只加 URL 不够**：远程 server 默认走 OAuth，列表会显示 `needs authentication`。vault 端点用的是 API key，要在配置里关掉 OAuth 并补上头：

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "obsidian": {
        "type": "remote",
        "url": "https://127.0.0.1:27124/mcp",
        "oauth": false,
        "headers": {
          "Authorization": "Bearer {env:OBSIDIAN_API_KEY}"
        }
      }
    }
  }
}
```

`{env:NAME}` 是 OpenCode 的环境变量替换语法，先 `export OBSIDIAN_API_KEY=<key>`；JSON 字符串里的 `$NAME` 这类 shell 写法不会被展开。`oauth: false` 的适用条件是「这台 server 只用 API key 或别的头凭据」——vault 端点正是这种情况。

命令行带头的写法（`{env:…}` 用单引号，让 shell 原样写入）：

```bash
opencode mcp add obsidian --url https://127.0.0.1:27124/mcp \
  --header 'Authorization=Bearer {env:OBSIDIAN_API_KEY}'
```

加完若列表仍是 `needs authentication`，回到配置里补 `"oauth": false`。

**V2 的位置变了**：server 名要放在 `mcp.servers` 下，V2 不再把 server 名直接放在 `mcp` 下。

| 字段 | 必填 | 取值 / 默认 | 何时用 |
|---|---|---|---|
| `type` | 是 | `"remote"` | Streamable HTTP 端点 |
| `url` | 是 | 绝对 URL | — |
| `headers` | 否 | 字符串头，值可用 `{env:NAME}` | 放 Bearer 头 |
| `oauth` | 否 | OAuth 设置对象，或 `false` | 只用 API key 的 server 设 `false` |
| `disabled` | 否 | 默认 `false` | 保留配置但不连接。用 `disabled`，没有 `enabled` 字段 |
| `codemode` | 否 | 默认 `true` | 设 `false` 让工具直接暴露，不走 Code Mode |
| `timeout` | 否 | 覆盖全局同名默认 | 慢 server 单独调 |
| `protocol` | 否 | `legacy`（默认）/ `auto` / `2026-07-28` | server 明确基于 2026-07-28 修订版才改 |
| `pool` | 否 | 默认 `false` | 多个目录共用一条连接，只对 2026-07-28 修订版的连接生效 |

全局超时写在 `mcp.timeout`：`startup` 30 秒（建连与初始化）、`catalog` 30 秒（列工具 / prompts / resources）、`execution` 12 小时（工具调用、取 prompt、读 resource）。

四条行为要知道：

- **覆盖是整体替换**：更高优先级的项目配置遇到同名 server，会把整个对象换掉，不是逐字段合并。想给某个项目换 key，就把 `type`、`url` 等必填字段一起重写；不同账号或不同连接，用不同的名字。
- **工具名是 `<server>_<tool>`**：除了字母、数字、`_`、`-` 以外的字符都替换成 `_`，所以 server 名取短而唯一的。
- **上下文成本**：官方原话是 MCP 工具会占模型上下文，只加需要的 server。
- **按工具名收权限**：权限动作匹配规范化后的 `<server>_<tool>` 名，不断开 server 也能隐藏或拒绝工具。只想让模型读、不让写，就把写类工具名填进 `action`——工具名连上后在 `/mcps` 里看。

```jsonc
{
  "permissions": [
    {
      "action": "obsidian_*",
      "resource": "*",
      "effect": "deny"
    }
  ]
}
```

管理：`/mcps` 里看、连、断开、认证；`opencode mcp list` 看连接状态；`opencode mcp logout <name>` 清 OAuth 凭据；`/mcps` 里断开不改配置；要删除 server，删掉配置里的条目。

### Codex

Codex 的 MCP 配置在 `config.toml`：默认 `~/.codex/config.toml`，也可以放项目级 `.codex/config.toml`（只对受信任的项目生效）。ChatGPT 桌面应用、Codex CLI、IDE 扩展共用这一份，配一次三处可用。每台 server 是一张 `[mcp_servers.<server-name>]` 表。

推荐写法——key 不落盘：

```toml
[mcp_servers.obsidian]
url = "https://127.0.0.1:27124/mcp"
bearer_token_env_var = "OBSIDIAN_API_KEY"
```

`bearer_token_env_var` 填的是环境变量名，Codex 把它的值作为 bearer token 放进 `Authorization` 头，启动前先 `export OBSIDIAN_API_KEY=<key>`。

要和 README 的头一字不差，就用静态头（代价是 key 写进了文件）：

```toml
[mcp_servers.obsidian]
url = "https://127.0.0.1:27124/mcp"
http_headers = { Authorization = "Bearer YOUR_API_KEY" }
```

> ⚠️ 一个凭据来源都没解析出来时，Codex 会**不带认证**去连。vault 端点会拒绝，表现是工具调不通——别误判成证书问题。

| 字段 | 必填 | 默认 | 何时用 |
|---|---|---|---|
| `url` | 是 | — | server 地址 |
| `auth` | 否 | `oauth` | `oauth` 用已存的 MCP OAuth 凭据；`chatgpt` 用当前 ChatGPT 会话（仅受信任的第一方 server），找不到再退回 OAuth |
| `bearer_token_env_var` | 否 | — | 环境变量名，值作为 bearer token |
| `http_headers` | 否 | — | 头名到静态值的映射 |
| `env_http_headers` | 否 | — | 头名到环境变量名的映射，值从环境取 |
| `http_headers_helper` | 否 | — | 本地命令，输出一个头对象 JSON；只支持本地发起的 HTTP 连接 |
| `startup_timeout_sec` | 否 | `10` | server 启动超时 |
| `tool_timeout_sec` | 否 | `60` | 工具执行超时，全库搜索慢时调大 |
| `enabled` | 否 | — | `false` 停用但不删 |
| `required` | 否 | — | `true` 时这台 server 没就绪则启动失败 |
| `startup_readiness` | 否 | `"connection"` | `"catalog"` 允许先用缓存的工具目录启动 |
| `enabled_tools` / `disabled_tools` | 否 | — | 白名单 / 黑名单；黑名单在白名单之后应用 |
| `default_tools_approval_mode` | 否 | — | `auto` / `prompt` / `writes` / `approve`；`writes` 只对没标 read-only 的工具弹确认 |
| `tools.<tool>.approval_mode` | 否 | — | 单个工具的审批覆盖 |
| `tools.<tool>.output_token_limit` | 否 | — | 单个工具输出的 token 预算 |

顶层 `mcp_optional_startup_grace_ms`（默认 `1000`）控制启动时等可选 MCP server 的时间；设成 `0` 就按每台 server 的 `startup_timeout_sec` 等满。

验证与管理：

```bash
codex mcp list
codex mcp --help
```

TUI 里 `/mcp` 看已激活的 server。图形界面：桌面应用是 **Settings → MCP servers → Add server**，选 **STDIO** 或 **Streamable HTTP**，保存后点 **Restart**；IDE 扩展是齿轮菜单 → **MCP servers**，保存后 **Restart extension**。

**边界**：ChatGPT 网页版不读本地 Codex 配置，官方也说明本地 MCP server 和传输在云端可能不可用——`127.0.0.1` 上的 vault 端点只对本机客户端生效。网页版要用远程 MCP 工具，走的是插件。

### Gemini CLI

```bash
gemini mcp add --transport http --header "Authorization: Bearer YOUR_API_KEY" obsidian https://127.0.0.1:27124/mcp/
```

`gemini mcp add` 默认写进项目配置 `.gemini/settings.json`（`--scope` 默认 `project`）。个人 vault 加 `-s user`，写到 `~/.gemini/settings.json`。

手写 JSON 时注意字段名：

```json
{
  "mcpServers": {
    "obsidian": {
      "httpUrl": "https://127.0.0.1:27124/mcp/",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

> ⚠️ **`httpUrl` 不是 `url`**：Gemini CLI 按字段选传输——`httpUrl` 走 Streamable HTTP，`url` 走 SSE，`command` 走 stdio。把 Claude Code / Cursor 那段带 `"url"` 的 JSON 原样贴过来，它会按 SSE 去连 vault 端点。

| 字段 | 必填 | 默认 | 何时用 |
|---|---|---|---|
| `httpUrl` | 三选一 | — | Streamable HTTP 端点 |
| `url` | 三选一 | — | SSE 端点 |
| `command` | 三选一 | — | stdio 命令 |
| `args` | 否 | — | stdio 参数 |
| `headers` | 否 | — | `url` / `httpUrl` 的自定义头 |
| `env` | 否 | — | 支持 `$VAR`、`${VAR}`、`%VAR%`（仅 Windows）；变量不存在时解析成空字符串 |
| `cwd` | 否 | — | stdio 工作目录 |
| `timeout` | 否 | `600000`（10 分钟） | 请求超时，毫秒 |
| `trust` | 否 | `false` | `true` 跳过这台 server 的所有工具确认，只给自己完全可控的 server 用 |
| `includeTools` | 否 | — | 白名单 |
| `excludeTools` | 否 | — | 黑名单，优先于 `includeTools` |

`gemini mcp add` 的对应选项：`-t, --transport`（`stdio` 默认 / `sse` / `http`）、`-H, --header`、`-e, --env`、`--timeout`、`--trust`、`--include-tools`、`--exclude-tools`（逗号分隔）、`--description`。

全局还有一层 `mcp` 对象：`mcp.allowed`（只连名单内的 server）、`mcp.excluded`（不连的）、`mcp.serverCommand`。

四条行为要知道：

- **工具名是 `mcp_{serverName}_{toolName}`，server 名别带下划线**。策略解析器按 `mcp_` 之后的第一个下划线切分；名字里有下划线，通配规则和安全策略会静默失效。超过 63 字符的工具名会被截断。
- **继承的环境会被净化**。默认从子进程环境里抹掉 `GEMINI_API_KEY` 这类项目密钥，以及名字匹配 `*TOKEN*`、`*SECRET*`、`*PASSWORD*`、`*KEY*`、`*AUTH*`、`*CREDENTIAL*` 的变量。`OBSIDIAN_API_KEY` 命中 `*KEY*`——stdio 桥要用的变量必须在 server 的 `env` 里显式写出来，显式写的不受净化影响。
- **每次调用都确认**。`trust` 默认 `false`，工具执行前弹确认：Proceed once / Always allow this tool / Always allow this server / Cancel。
- **错误默认静默**。启动时的连接错误只提示一句 `MCP issues detected. Run /mcp list for status.`；你跑交互命令、或模型真去调这台 server 的工具时，诊断才重新打开。

验证与管理：

```bash
gemini mcp list
gemini mcp disable obsidian
gemini mcp enable obsidian
gemini mcp remove obsidian
```

会话里用 `/mcp` 看状态：`CONNECTED` / `CONNECTING` / `DISCONNECTED`。三点容易误判：

- stdio server 只有在当前文件夹**受信任**时才会被测试并显示 Connected，未信任时一律显示 Disconnected。先 `gemini trust`。这条只针对 stdio server。
- `enable` / `disable` 的状态存在 `~/.gemini/mcp-server-enablement.json`；加 `--session` 只对本次会话生效、不落盘。会话里也有 `/mcp enable <name>`、`/mcp disable <name>`。
- 还连不上就 `gemini --debug`，交互模式下 F12 开调试控制台。

### 四家对照

| 维度 | Claude Code | OpenCode V2 | Codex | Gemini CLI |
|---|---|---|---|---|
| 配置落点 | `~/.claude.json`（`local` / `user`）或项目根 `.mcp.json`（`project`） | 项目配置或全局配置的 `mcp.servers` | `~/.codex/config.toml` 或 `.codex/config.toml` 的 `[mcp_servers.<name>]` | `~/.gemini/settings.json` 或 `.gemini/settings.json` 的 `mcpServers` |
| HTTP 端点字段 | `type: "http"` 加 `url` | `type: "remote"` 加 `url` | `url` | `httpUrl` |
| 认证头写法 | `--header "Authorization: Bearer …"` / `headers` | `--header` / `headers`，另配 `oauth: false` | `bearer_token_env_var` / `http_headers` / `env_http_headers` | `--header "Authorization: Bearer …"` / `headers` |
| 个人 vault 的作用域 | `--scope user` | `--global` | 写在 `~/.codex/config.toml` | `-s user` |
| 配置里引用环境变量 | `${VAR}` | `{env:NAME}` | `env_vars` | `$VAR` / `${VAR}` |
| 停用不删除 | `/mcp` 面板开关 | `disabled: true` | `enabled = false` | `gemini mcp disable <name>` |
| 工具命名 | 以 `/mcp` 面板为准 | `<server>_<tool>` | 以官方文档为准 | `mcp_<server>_<tool>` |
| 工具白 / 黑名单 | deny 规则（见权限文档） | `permissions` 动作 | `enabled_tools` / `disabled_tools` | `includeTools` / `excludeTools` |
| 验证命令 | `claude mcp list` / `/mcp` | `opencode mcp list` / `/mcps` | `codex mcp list` / `/mcp` | `gemini mcp list` / `/mcp` |
| 默认超时 | 启动看 `MCP_TIMEOUT`；HTTP 空闲 5 分钟 | `startup` 30 秒 / `catalog` 30 秒 / `execution` 12 小时 | `startup_timeout_sec` 10 / `tool_timeout_sec` 60 | `timeout` 600000 毫秒 |

vault 是个人的，四家都选用户级作用域，换项目不用重配。

## ④ 路线 B / C：两个 stdio 桥

### 路线 B：cyanheads/obsidian-mcp-server（功能最全，STDIO + npx）

```json
{
  "mcpServers": {
    "obsidian-mcp-server": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "obsidian-mcp-server@latest"],
      "env": {
        "MCP_TRANSPORT_TYPE": "stdio",
        "OBSIDIAN_API_KEY": "your-local-rest-api-key"
      }
    }
  }
}
```

HTTP 模式：`MCP_TRANSPORT_TYPE=http OBSIDIAN_API_KEY=... bun run start:http`（默认 `http://127.0.0.1:3010/mcp`）。

### 路线 C：MarkusPfundstein/mcp-obsidian（uvx，最简 Python）

```json
{
  "mcpServers": {
    "mcp-obsidian": {
      "command": "uvx",
      "args": ["mcp-obsidian"],
      "env": {
        "OBSIDIAN_API_KEY": "<your-key>",
        "OBSIDIAN_HOST": "127.0.0.1",
        "OBSIDIAN_PORT": "27124"
      }
    }
  }
}
```

这两段是 `mcpServers` 的通用形状，Cursor / Claude Desktop 直接用；本仓库讲 `.mcp.json` 的章节也可以拿它当实战案例，改个 key 就能跑。搬进四家客户端时用下面的写法。

### 路线 C 在四家的命令行写法

```bash
# Claude Code
claude mcp add --env OBSIDIAN_API_KEY=your-key --env OBSIDIAN_HOST=127.0.0.1 --env OBSIDIAN_PORT=27124 \
  --transport stdio mcp-obsidian -- uvx mcp-obsidian

# OpenCode
opencode mcp add mcp-obsidian --env OBSIDIAN_API_KEY=your-key -- uvx mcp-obsidian

# Codex
codex mcp add mcp-obsidian --env OBSIDIAN_API_KEY=your-key -- uvx mcp-obsidian

# Gemini CLI
gemini mcp add -e OBSIDIAN_API_KEY=your-key -s user mcp-obsidian uvx mcp-obsidian
```

Claude Code 这里有个讲究：`--env` 后面紧跟 server 名，会被当成又一对变量而报错，所以要把 `--transport stdio` 夹在中间（或者把名字放到 `--env` 前面）。

Codex 手写 TOML 的等价写法，`env_vars` 里的变量从本地环境放行并转发：

```toml
[mcp_servers.mcp-obsidian]
command = "uvx"
args = ["mcp-obsidian"]
env_vars = ["OBSIDIAN_API_KEY"]

[mcp_servers.mcp-obsidian.env]
OBSIDIAN_HOST = "127.0.0.1"
OBSIDIAN_PORT = "27124"
```

OpenCode 手写配置时用 `type: "local"`、`command` 数组和 `environment`（值写 `{env:NAME}`）。示例为了短把 key 直接写在命令里；真实配置一律用各家的环境变量引用。

## ⑤ RAG / 向量方案对比

> 这篇只给**方案级**选型结论；chunking 策略、embedding 选型大表、索引存储格式、召回调优与排错在 [05-RAG深度](./05-RAG深度.md)，两篇分开读、不重复。

| 方案 | embedding 模型 | 本地/云 | 向量存储 | 链接 |
|---|---|---|---|---|
| **Smart Connections** | 默认本地（transformers.js / HuggingFace 经 `smart-embed-model` 适配器；可切 Jina-v2-small-2k） | 本地优先 | vault 内 `.smart-env/` 的 `.ajson`（可直接喂 ChatGPT） | [GitHub](https://github.com/brianpetro/obsidian-smart-connections) |
| **Copilot Vault QA** | Settings 选：OpenAI `text-embedding-3-small`（默认）/ Google / Cohere / **本地 Ollama / LM Studio**（任意兼容端点） | 云或本地 | 本地索引库（LangChain 向量抽象）；**切 embedding 模型必须重建索引**，否则维度不匹配报错 | [Vault QA 文档](https://www.obsidiancopilot.com/docs/vault-qa) |
| **Copilot Plus（付费）** | 同上 + 更强 RAG、agentic tool calling、多模态 | 混合 | Brevilabs 后端（仅 `@` 触发文件转换时上传，处理即弃） | [v4 页](https://www.obsidiancopilot.com/en/v4) |
| **Ollama 本地 embedding**（自建） | `nomic-embed-text`（768 维）/ `mxbai-embed-large`（1024 维，MTEB 更高）/ BGE-M3（中文常用） | 全本地 | 经 OpenAI 兼容 API 喂 Copilot / 自建 | [nomic-embed-text](https://ollama.com/library/nomic-embed-text) · [mxbai-embed-large](https://ollama.com/library/mxbai-embed-large) |

**全量 vault 向量化的权衡**（Vault QA 官方要点）：
- 大 vault 索引耗时，**付费 embedding 会产生费用**——Copilot 提供 "Count total tokens" 命令先估成本
- **本地 embedding（Ollama 等）省成本、护隐私，但更慢、召回质量略低**
- 召回质量上付费 embedding 仍占优，本地换来的是零 API 费——这是取舍，不是免费的升级

Ollama 这一侧怎么装、怎么配，见 [04-本地AI零云端](./04-本地AI零云端.md)。

## ⑥ 端到端架构

> 图里「RAG 增强层」两条路径的具体落地（模型选择、Ollama 命令、完整实配、排错表）见 [05-RAG深度](./05-RAG深度.md)。

![Obsidian + MCP + RAG 四层架构：底层 Vault 到 MCP Server 到 CC/OC 工具调用到上层 LLM 问答，右侧是向量化-检索-注入上下文的 RAG 数据流](../assets/obsidian-mcp-rag.png)

*图：vault 变 AI 知识库的四层架构——MCP 让 CC/OC 直读笔记，RAG 让整库可问答。*

图是按 Claude Code / OpenCode 画的；客户端现在扩到了四家，文字版分层如下：

| 层 | 组成 | 职责 | 这一层的典型故障 |
|---|---|---|---|
| 存储层 | vault：`.md` 笔记 + frontmatter + 附件 | 唯一真相源 | — |
| 通道层 | ① Local REST API 内置 MCP（HTTPS，`/mcp`）② 两个 stdio 桥 ③ aaronsb 插件内嵌 server ④ Obsidian CLI | 把 vault 的读写变成工具调用 | 自签证书、API key、端口 |
| 客户端层 | Claude Code / OpenCode V2 / Codex / Gemini CLI | 模型决定何时调哪个工具 | 配置字段、作用域、审批、工具名 |
| 增强层 | RAG：Copilot Vault QA / Smart Connections / Ollama embedding | 全库语义召回 | 索引重建、维度不匹配 |

**两条数据流**：

1. **精读流（MCP）**：你提问 → 模型决定调 vault 的搜索工具 → 拿回原文片段 → 基于原文作答。按需读，不建索引，拿回来的是文件的真实内容；覆盖面取决于模型搜得准不准。
2. **召回流（RAG）**：离线把笔记切块、embedding、入库 → 提问时把问题也 embedding → 取最相似的几段 → 注入 prompt → 模型作答。能找「意思相近」的笔记，代价是要建索引，换 embedding 模型就得重建。

**实战最小路径**（适合终端工作流读者）：

0. Obsidian 升到 ≥1.13.1，装 Local REST API（v5.5.2），复制 key。
1. 按你用的客户端接入：

| 客户端 | 接入 | 验证 |
|---|---|---|
| Claude Code | `claude mcp add --transport http obsidian https://127.0.0.1:27124/mcp --header "Authorization: Bearer <key>"`（配 `NODE_EXTRA_CA_CERTS` 信自签证书） | `claude mcp list` 出现 `✔ Connected` |
| OpenCode | `opencode mcp add obsidian --url https://127.0.0.1:27124/mcp`，再补 `oauth: false` 与头 | `opencode mcp list` 出现 `✓ obsidian  connected` |
| Codex | 写 `~/.codex/config.toml` 的 `[mcp_servers.obsidian]` | `codex mcp list`，TUI 里 `/mcp` |
| Gemini CLI | `gemini mcp add --transport http --header "Authorization: Bearer <key>" obsidian https://127.0.0.1:27124/mcp/` | `gemini mcp list` 出现 `Connected` |

2. 在客户端里直接说「用 obsidian 工具搜我笔记里关于 X 的内容」→ 模型调搜索工具 → 拿原文当上下文 → 答。

**RAG 升级路径**（笔记上千条时）：
- 在 Obsidian 里装 Copilot（Free），Vault QA 模式用 Ollama `nomic-embed-text` 离线 embedding 全 vault
- 客户端仍走 MCP 读原文，但可以先让它参考 Copilot 的检索结果再深读 → 两段式召回

## ⑦ 不开 MCP 的轻量通道：Obsidian CLI

只要「读笔记当上下文」，还有一条零配置的路：Obsidian CLI（1.12+）。不开任何 MCP、不装插件，CC 的 Bash 工具直接 `obsidian search query="..." format=json` 读 vault。

**和 MCP 的机制差别**：MCP 在连接时把「能做什么」连同参数 schema 交给客户端，模型按清单调工具，参数不对会被拦；CLI 没有这份清单，靠模型自己拼命令，省掉了证书、key、端口、审批这一整串配置。

| | 选 CLI | 选 MCP |
|---|---|---|
| 需求 | 只要读、偶尔写 | 要结构化的工具调用、按工具名做白 / 黑名单 |
| 配置成本 | 零 | 证书 + key + 作用域 |
| 适用客户端 | 有 Bash 类工具的 agent | 任何 MCP 客户端 |

命令全表和 URI 的用法见 [07-Obsidian-CLI与URI](./07-Obsidian-CLI与URI.md)。

## ⑧ 踩坑：症状 → 原因 → 解法

| # | 症状 | 原因 | 解法 |
|---|---|---|---|
| 1 | Claude Code：`claude mcp list` 里没有 obsidian，提示 `has a "url" but no "type"` | JSON 条目只有 `url`，被按 stdio 读后跳过（常见于从 Cursor 配置搬过来） | 补 `"type": "http"`（或别名 `streamable-http`） |
| 2 | Claude Code：`✘ Failed to connect`，`Issue:` 行是认证错误，等一会儿也不好 | key 错，或头部带了多余空白（粘贴时的尾部换行）；认证错误和 404 不在自动重试范围 | `claude mcp get obsidian` 看 `Issue:`；手改配置去掉空白，Claude Code 不 trim |
| 3 | Claude Code：状态 `⏸ Pending approval (run claude to approve)` | `.mcp.json` 的项目级 server 需要交互式批准；克隆的仓库不能给自己批准 | 在该目录跑 `claude` 批准 |
| 4 | Claude Code：同名 server 在多个作用域且端点不同，`claude mcp list` 报冲突 | 各项目加载的定义不一样，OAuth 登录又是按端点存的 | `claude mcp remove obsidian --scope <scope>` 只留一份 |
| 5 | OpenCode：`opencode mcp list` 显示 `needs authentication` | 远程 server 默认 OAuth；vault 端点用的是 API key | 配置里加 `"oauth": false` 和 `headers` |
| 6 | OpenCode：项目配置覆盖后 server 连不上或缺字段 | 高优先级配置**整体替换**同名 server 对象，不是合并 | 覆盖时重写每个必填字段；不同账号用不同名字 |
| 7 | OpenCode V2：配了 server 但不生效 | server 名直接放在了 `mcp` 下 | 挪进 `mcp.servers` |
| 8 | Gemini CLI：同样的端点，用 `url` 连不上 | `url` 走 SSE，Streamable HTTP 要用 `httpUrl` | 改字段名 |
| 9 | Gemini CLI：策略里的通配规则静默不生效 | server 名里有下划线，`mcp_server_tool` 按第一个下划线切分 | 名字只用字母、数字、连字符 |
| 10 | Gemini CLI：stdio 桥拿不到 `OBSIDIAN_API_KEY` | 默认净化继承环境里匹配 `*KEY*` 等模式的变量 | 在 server 的 `env` 里显式写 `"OBSIDIAN_API_KEY": "$OBSIDIAN_API_KEY"` |
| 11 | Gemini CLI：`gemini mcp list` 把 stdio server 显示成 Disconnected | 当前文件夹未受信任，出于安全不测连接 | `gemini trust` |
| 12 | Gemini CLI：启动没报错但工具不可用 | 连接错误默认静默，只提示一句 `MCP issues detected` | `/mcp list` 看状态，`gemini --debug` 看细节 |
| 13 | Codex：项目级 `.codex/config.toml` 里的 server 没加载 | 项目级配置只在受信任项目生效 | 先信任项目，或写到 `~/.codex/config.toml` |
| 14 | Codex：没配凭据时工具调不通 | Codex 会不带认证去连，vault 端点拒绝 | 配 `bearer_token_env_var` 或 `http_headers` |
| 15 | 四家通用：证书错误 | Local REST API 的 HTTPS 端点是自签证书 | Claude Code 用 `NODE_EXTRA_CA_CERTS`；别用 `NODE_TLS_REJECT_UNAUTHORIZED=0`；其余三家以官方文档为准 |

## ⑨ 决策指引：通道怎么选

| 通道 | 什么时候用 | 别用的情况 | 代价 |
|---|---|---|---|
| Local REST API 内置 MCP | 让终端里的 agent 读写 vault | 不想在本机开 HTTPS 服务 | 自签证书 + key |
| cyanheads 桥 | 需要 folder 级权限、审计、Omnisearch | 只想少装东西 | 多一个 Node / Bun 进程，要盯前置版本 |
| mcp-obsidian | 只要最基础的文件读写 | 需要权限或审计 | 依赖 Local REST API 和 Python |
| aaronsb 插件 | 知识图谱遍历、把 Dataview / Bases 当接口 | 只要文件读写 | 多两个本地端口 |
| Obsidian CLI | 只要读笔记当上下文 | 要按工具名控权限、要给别的 MCP 客户端复用 | 依赖模型自己拼命令 |
| RAG（Copilot / Smart Connections） | 笔记上千，要语义召回 | 笔记少，精确查找就够 | 建索引，换模型要重建 |
| Agent Client | 想在 Obsidian 侧边栏里直接跑 agent | 批量、无人值守的任务 | 见 [06](./06-Local-REST-API实战与Agent-Client.md) |

两条搭配建议：先用 MCP 跑通精读流，笔记过千再上 RAG；两段式召回是它们的合流——RAG 找候选，MCP 读全文。

## ⑩ 与本仓库章节的连接（Obsidian 当 CC/OC 外挂知识库）

1. **CC + MCP 直读 vault**（最轻量）：CC 在做项目时能直接搜你的笔记当上下文——**把个人知识库变成项目的「长期记忆」**。例如接手一个存量项目时，CC 能直接搜你过去的项目复盘笔记。MCP 本身的细节见 [Claude Code 的 MCP 篇](../claude-code/06-MCP.md)。

2. **Copilot v4 原生跑 CC/OC**（v4.0.0 于 2026-08-11 正式发布）：Copilot v4 把 **Claude Code、Codex、opencode** 当 agent 内嵌进 Obsidian；**Agent Mode 已进免费开源核心**（BYOK），Plus 只锁 multi-agent 协作和发布等增强。来源：[obsidiancopilot.com/v4](https://www.obsidiancopilot.com/v4)、[v4.0.0 release notes](https://github.com/logancyang/obsidian-copilot/releases/tag/4.0.0)。

3. **Agent Client 插件**（社区，Apache-2.0，官方注册表下载已 24 万+）：把 Claude Code（经适配器）/ Codex / Gemini CLI / **OpenCode**（预设 agent，走 `opencode acp`）/ Qwen Code 等 ACP 兼容 agent 装进 Obsidian 侧边栏——与 OpenCode 终端工作流直接呼应，详见 [06](./06-Local-REST-API实战与Agent-Client.md)。

4. **四家客户端的 MCP 专篇**：本篇只讲了接 vault 这一个场景，各家的完整能力（作用域、OAuth、权限、超时）在 [Claude Code](../claude-code/06-MCP.md)、[OpenCode](../opencode/08-MCP.md)、[Codex](../codex/07-MCP与Hooks.md)、[Gemini CLI](../gemini-cli/05-MCP-Extensions与Hooks.md) 的专篇里；协议本身见 [MCP 协议原理](../agent开发/06-MCP协议原理.md)。

5. **本地模型**：vault 问答走 Ollama 的，见 [04-本地AI零云端](./04-本地AI零云端.md)。

## 存疑

> 存疑：Copilot Vault QA 的具体向量库实现官方未点名（疑为 LangChain 本地 VectorStore，issue #1826 暗示 OpenAI 兼容抽象），本文表述为「本地索引库，基于 LangChain 向量抽象」；v4 重写后语义检索由自家本地引擎 Miyo 承担、内部参数仍未公开。Local REST API 内置 MCP 的 tools 清单随版本变（README「Available tools」在 5.5.2 列了 20 个，扩展插件还能用 `addMcpTool` 追加），连上看 `tools/list` 为准，不写死清单。
>
> 2026-11-24 复核新增三点存疑（第 ① 点 2026-11-26 已核销，第 ② 点补了协议修订版）：① ② 里各 MCP server 的版本号、tool 数、端口已于 2026-11-26 按各仓库 README 与 `manifest.json` / `package.json` 复核；② Local REST API 的 MCP 端点按 README 同时支持 2026-07-28 修订版和 2024-10-07 至 2025-11-25 的有会话修订版（逐请求选择），新旧客户端都能连；但工具有没有标 read-only，README 没写——OpenCode 的 `protocol` 保持 `legacy`，Codex 的 `writes` 审批模式是否生效，以实际为准；③ 信任自签证书的方式：OpenCode 官方 Network 页已写明——把私有 CA 的 PEM 文件路径设给 `NODE_EXTRA_CA_CERTS`（后台服务用 `opencode service set env NODE_EXTRA_CA_CERTS <ca.pem>` 后 `opencode service start`，2026-11-26 补）；Codex、Gemini CLI 的方式本轮资料没覆盖，以官方文档为准。

## 参考来源

**客户端 MCP 官方文档（2026-11-23 抓取，2026-11-24 复核）**
- Claude Code「Connect Claude Code to tools via MCP」：https://code.claude.com/docs/en/mcp
- OpenCode「MCP servers」：https://opencode.ai/docs/mcp-servers/
- OpenAI「Model Context Protocol」（Codex / ChatGPT 共用页，文档索引）：https://learn.chatgpt.com/llms.txt
- Gemini CLI「MCP servers with Gemini CLI」：https://geminicli.com/docs/tools/mcp-server/

**MCP server（2026-08-27 首核，2026-11-26 按各仓库 README 复核）**
- [coddingtonbear/obsidian-local-rest-api](https://github.com/coddingtonbear/obsidian-local-rest-api)（v5.x 原生 MCP）
- [cyanheads/obsidian-mcp-server](https://github.com/cyanheads/obsidian-mcp-server)
- [MarkusPfundstein/mcp-obsidian](https://github.com/MarkusPfundstein/mcp-obsidian)
- [aaronsb/obsidian-mcp-plugin](https://github.com/aaronsb/obsidian-mcp-plugin)
- [jacksteamdev/obsidian-mcp-tools](https://github.com/jacksteamdev/obsidian-mcp-tools)
- [MCP 协议官网](https://modelcontextprotocol.io)

**RAG / 向量（2026-08-27 核实）**
- [Copilot Vault QA 文档](https://www.obsidiancopilot.com/docs/vault-qa) · [Copilot v4](https://www.obsidiancopilot.com/en/v4)
- [Smart Connections](https://github.com/brianpetro/obsidian-smart-connections)
- [Ollama nomic-embed-text](https://ollama.com/library/nomic-embed-text) · [mxbai-embed-large](https://ollama.com/library/mxbai-embed-large)

**Agent 集成（2026-08-27 核实）**
- [Obsidian 论坛：Agent Client 插件](https://forum.obsidian.md/t/new-plugin-agent-client-bring-claude-code-codex-gemini-cli-inside-obsidian/108448)

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
