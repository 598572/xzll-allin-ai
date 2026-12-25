# Codex MCP 与 Hooks：把外部工具接进来，在关键节点插上手

> 对照 OpenAI 官方文档 [Model Context Protocol](https://learn.chatgpt.com/docs/extend/mcp)、[Hooks](https://learn.chatgpt.com/docs/hooks)、[Codex App Server](https://learn.chatgpt.com/docs/app-server) 核实，核实日期 **2026-11-24**；版本以官方为准。

MCP 让 Codex 用上别的系统里的工具和信息：MCP 服务器描述自己有哪些工具，并处理这些工具的请求，比如查一张工单、取一段文档。Hooks 做的是另一件事：在 Codex 运行的特定时刻执行你的脚本，比如把对话送去自建的日志分析、拦住误贴的 API key、在一轮结束时跑校验。一个是给模型加工具，一个是给运行时设关卡，都不用改 Codex 本身。

## 1. MCP：配置写在哪，各端怎么看

Codex 把 MCP 配置放在 `config.toml` 里：默认是 `~/.codex/config.toml`，也可以给单个项目写 `.codex/config.toml`，但只对受信任的项目生效。每台服务器是一张 `[mcp_servers.<server-name>]` 表。ChatGPT 桌面应用、Codex CLI、IDE 扩展共用同一台 Codex 宿主的配置；ChatGPT 网页版不读本地配置文件，要用 MCP 工具就得装插件。

| 端 | 怎么配 | 怎么看状态 |
| --- | --- | --- |
| Codex CLI | `codex mcp add …`，或直接改 `config.toml` | TUI 里输入 `/mcp` |
| IDE 扩展 | 齿轮菜单 → **MCP servers** → **Add server**，填名字，选 **STDIO** 或 **Streamable HTTP**，填命令或 URL，保存后点 **Restart extension** | 列表标出已启用和需要 OAuth 的服务器；点 **Authenticate** 登录 |
| 桌面应用 | **Settings** → **MCP servers** → **Add server**，其余同上，保存后点 **Restart** | 同上；输入框里输入 `/mcp` 查看已连接的服务器 |
| ChatGPT 网页版 | 装插件 | **Plugins** 标签页 |

为什么放在 `config.toml` 而不是单独一个文件？因为在这个模型里，MCP 服务器就是 Codex 的一类配置：它和沙箱、审批策略一起决定「这次会话里模型能碰到什么」。放在同一处，才能被同一套配置层级管起来，项目级的 `.codex/config.toml` 也才能按项目覆盖用户级的设置。

「只对受信任的项目生效」不是随手加的限制。仓库里的 `.codex/` 目录是随代码一起来的，任何人 clone 下来就带上了；如果里面的 MCP 配置无条件生效，就等于一个仓库可以替你启动任意命令。所以顺序是先信任、再加载：不受信任的项目会跳过项目级的 `.codex/` 这一层，项目级的 Hooks 和规则也是同样的处理，见第 8 节。

还有一条跨设备和跨环境的边界。在另一台设备上接着聊一个用到了本地电脑访问的对话，并不会替你装插件，也不会授予已连接账号的访问权。任务跑到云端时更是两套环境：企业的 `mcp_servers` 要求只约束本地执行器，云容器沿用 Work Cloud 自己的策略；本地的 MCP 服务器和传输方式在云端可能根本不可用，连接和认证要分开验证。

## 2. `mcp_servers` 字段全表

Codex 宿主支持两类服务器：**STDIO**（由一条命令启动的本地进程，支持环境变量）和 **Streamable HTTP**（通过一个地址访问，支持 bearer token、OAuth，以及面向受信任第一方服务器的 ChatGPT 会话认证）。

这张表按用途分三组读。开头的几个字段决定「怎么连上」：STDIO 用 `command` 那一组，Streamable HTTP 用 `url` 那一组，两边都靠 `environment_id` 决定在哪个环境里连。认证字段决定「连上之后用什么身份」：静态 token、环境变量里的 token、请求头、会刷新的请求头、OAuth。最后的超时、名单和审批字段决定「连上之后放多开」，团队规范最该盯的是这一组。`command`、`args`、`env`、`env_vars`、`cwd` 只对 STDIO 有意义，`url` 和认证字段只对 Streamable HTTP 有意义，别混着填。

| 字段 | 类型 | 默认值 | 何时用 |
| --- | --- | --- | --- |
| `command` | 字符串 | stdio 必填 | 启动服务器的命令 |
| `args` | 字符串数组 | 无 | 传给服务器的参数 |
| `env` | 表 | 无 | 直接写给服务器的环境变量 |
| `env_vars` | 数组 | 无 | 允许并转发的环境变量，如 `["LOCAL_TOKEN", { name = "REMOTE_TOKEN", source = "remote" }]`。字符串项读 Codex 的本地环境，`source = "remote"` 读远程执行器的环境且要求 remote MCP stdio |
| `cwd` | 字符串 | 无 | 服务器的工作目录 |
| `url` | 字符串 | HTTP 必填 | 服务器地址 |
| `auth` | 字符串 | `oauth` | 在 bearer token 和授权头之后再尝试的认证。`oauth` 用已存的 MCP OAuth 凭据；`chatgpt` 用当前 ChatGPT 会话访问受信任的第一方 origin，以已存的 OAuth 兜底 |
| `bearer_token_env_var` | 字符串 | 无 | 存放 bearer token 的环境变量名，token 会放进 `Authorization` |
| `http_headers`、`env_http_headers` | 表 | 无 | 前者是头名到静态值的映射，后者是头名到环境变量名的映射 |
| `http_headers_helper` | 字符串 | 无 | 本地命令，输出头名和字符串值组成的 JSON 对象；只支持从本地发起的 HTTP 连接 |
| `environment_id` | 字符串 | `local` | 服务器所在的环境；经远程执行器连接时填它注册的环境 ID |
| `startup_timeout_sec`、`tool_timeout_sec` | 整数 | `10`、`60` | 服务器启动超时、工具调用超时，单位秒 |
| `enabled` | 布尔 | 不写即启用 | 设 `false` 停用而不删除配置 |
| `required` | 布尔 | 未设置 | 设 `true` 后，这个已启用的服务器没就绪就让启动失败 |
| `startup_readiness` | 字符串 | `"connection"` | 设 `"catalog"` 时，有效的缓存工具目录也能满足启动；工具调用仍需活动连接 |
| `enabled_tools`、`disabled_tools` | 字符串数组 | 无 | 工具允许列表、拒绝列表，拒绝名单在允许名单之后应用 |
| `default_tools_approval_mode` | 字符串 | 未设置 | 本服务器工具的默认审批行为：`auto`、`prompt`、`writes`、`approve` |
| `tools.<tool>.approval_mode` | 字符串 | 无 | 覆盖单个工具的审批行为 |
| `tools.<tool>.output_token_limit` | 正整数 | 模型的默认截断预算 | 单个工具输出的 token 预算，之外还有 20% 的序列化余量 |
| `scopes`、`oauth.client_id`、`oauth.client_secret`、`oauth.callback_url`、`oauth.callback_port` | — | 无 | OAuth 相关，见第 4 节 |

三条补充：

- 四档审批里资料只解释了 `writes`：对没有标记为只读的工具提示确认。`required = true` 要掂量：标记为必需且已启用的服务器初始化失败时，`thread/start` 和 `thread/resume` 会直接失败。
- `http_headers_helper` 适合短期令牌：Codex 缓存它返回的请求头，同一个 origin 的 POST 返回 `401` 或 `403` 后刷新一次，且只在值有变化时重试。显式的 bearer token 和 OAuth 凭据优先。
- 顶层字段 `mcp_optional_startup_grace_ms`（默认 `1000`）是等待可选服务器的宽限，单位毫秒，设为 `0` 则等到各自的启动超时。

配置参考页里还有六个键，上面这张表的来源页没有列，放在一起才叫全表：

| 字段 | 类型 | 默认值 | 何时用 |
| --- | --- | --- | --- |
| `startup_timeout_ms` | 数字 | 无 | `startup_timeout_sec` 的毫秒写法，两者是同一个超时 |
| `supports_parallel_tool_calls` | 布尔 | `false` | 把这台服务器的所有工具标成可以并行调用；只有服务器能同时处理全部工具的并发调用时才开 |
| `tool_input_schema_max_bytes` | 正整数 | 5,000 | 某个普通工具的输入 schema 超过这个字节数（按 UTF-8 算）时压缩它；工具参数特别多、占上下文时调 |
| `omit_tools_from` | 字符串数组 | 无 | 把这台服务器的工具从指定的面向模型的入口里拿掉，取值有三种：direct 是初始工具，deferred 是工具搜索，code_mode 是 Code Mode 脚本。要彻底禁用某个工具用 `disabled_tools`，空列表清除继承来的设置 |
| `oauth_resource` | 字符串 | 无 | MCP 登录时附带的可选 OAuth resource 参数 |
| `mcp_oauth_credentials_store` | 三选一 | 未设置 | MCP OAuth 凭据优先存放的位置：auto、file、keyring |

最后一行顺带回答了第 4 节里「凭据存在哪」的问题：可选的是自动、文件、系统钥匙串三种，而且是「优先使用」而不是强制。它的默认值资料没有单独说明，以官方为准。

上面这张小表里，最容易和已有字段混的是 `omit_tools_from` 和 `disabled_tools` 这一对。前者是「模型在某个入口里看不到」，工具还在，换个入口仍然能调；后者是「禁用」，在哪都调不了。想给模型减负、又不想把路堵死，用前者；出于安全要封掉，用后者。

## 3. 三个可跑示例

**示例一：STDIO 服务器。** Context7 是官方点名的免费开发文档 MCP 服务器，一条命令加上；要传环境变量，在 `--` 之前加 `--env`：

```bash
codex mcp add context7 -- npx -y @upstash/context7-mcp
codex mcp add <server-name> --env VAR1=VALUE1 -- <stdio server-command>
```

这条命令写进 `config.toml` 之后是这样，直接改文件效果相同：

```toml
[mcp_servers.context7]
command = "npx"
args = ["-y", "@upstash/context7-mcp"]
env_vars = ["LOCAL_TOKEN"]

[mcp_servers.context7.env]
MY_ENV_VAR = "MY_ENV_VALUE"
```

`--` 不能省。它告诉命令行「选项到此为止」，后面的内容原样交给服务器进程；不写的话，服务器自己的参数会被当成 `codex mcp add` 的选项来解析。示例里同时出现了 `env` 和 `env_vars`，两者别混：`env` 是把值直接写进配置文件；`env_vars` 只写变量名，值从 Codex 所在的环境里读出来再转发。令牌一类的东西走后者，才不会落进一个可能被提交出去的文件。

加上之后按这个顺序确认。先在终端跑 `codex mcp list`，服务器出现在列表里，说明配置写对了。再进 `codex` 的 TUI 输入 `/mcp`，看这台服务器是不是在里面、工具列没列出来；看不出问题在哪，用 `/mcp verbose` 带上每台服务器的详细诊断。服务器需要 OAuth 的话，先跑一次 `codex mcp login <server-name>`。

**示例二：Streamable HTTP 加 bearer token。**

```toml
[mcp_servers.figma]
url = "https://mcp.figma.com/mcp"
bearer_token_env_var = "FIGMA_OAUTH_TOKEN"
http_headers = { "X-Figma-Region" = "us-east-1" }
```

token 不写进配置文件，只写环境变量名。

**示例三：工具名单、审批与超时。**

```toml
[mcp_servers.chrome_devtools]
url = "http://localhost:3000/mcp"
enabled_tools = ["open", "screenshot"]
disabled_tools = ["screenshot"] # applied after enabled_tools
default_tools_approval_mode = "prompt"
startup_timeout_sec = 20
tool_timeout_sec = 45
enabled = true

[mcp_servers.chrome_devtools.tools.open]
approval_mode = "approve"
output_token_limit = 30000
```

这是官方示例。`screenshot` 同时进了两个名单，而拒绝名单在允许名单之后应用，所以它最终被禁用；`open` 单独放成 `approve`，输出预算提到 30,000 tokens。

不知道先接什么，官方点名的几个常见服务器可以作为起点：OpenAI Docs MCP 用来搜索和阅读 OpenAI 的开发者文档；Context7 接最新的开发文档；Figma 有本地和远程两种装法，用来读你的设计稿；Playwright 和 Chrome Developer Tools 用来控制、检查浏览器；Sentry 取日志；GitHub 的服务器管 `git` 本身管不了的东西，比如 pull request 和 issue。

## 4. OAuth 登录与凭据

```bash
codex mcp login <server-name>
```

终端所在的机器没有浏览器时加 `--no-browser`：在任意浏览器里打开终端打印的授权 URL 并登录，再把完整的 redirect URL 粘回终端，即使回调页面打不开也要粘回来。`--scopes read,write` 和 `--oauth-client-registration cimd` 或 `dcr` 只对这一次登录生效，不存进 `config.toml`。

先把一次登录从头走一遍，后面的几条规则才有地方挂。

1. **确定客户端身份。** 三选一：添加服务器时给过预注册的客户端 ID，就直接用它，后面的自动注册整个跳过；没给，就看授权服务器支持哪种自动注册，默认优先 CIMD，条件不满足再用 DCR；只想对这一次登录指定方式，带上 `--oauth-client-registration`。
2. **打开授权页。** Codex 在本机开一个回调监听，把授权 URL 交给浏览器。终端所在的机器没有浏览器，就按上面说的加 `--no-browser`。
3. **核对授权响应。** 授权服务器把结果重定向回本机回调，Codex 先验证响应里的 `iss`：不匹配一律拒绝；授权服务器声明支持 issuer 时，缺了 `iss` 也拒绝。两种失败都不会拿授权码去换令牌，也不会换一个回调地址重试。回调地址格式不对，或者声明支持 issuer 却没在元数据里给出 issuer，同样是硬失败。
4. **换令牌并保存。** 换到的凭据存起来，之后 `auth` 默认的 `oauth` 用的就是它。

- **scopes 从哪来**：`--scopes`；`config.toml` 里的 `mcp_servers.<server-name>.scopes`；服务器首次 `WWW-Authenticate` 挑战；受保护资源元数据。
- **凭据存在哪**：登录后的凭据由 Codex 保存，`auth = "oauth"`（默认）用的就是它，具体落在哪个文件或钥匙串里资料没有说明，以官方为准。确定会落盘的是预注册客户端的密钥，它存进 `config.toml` 的 `mcp_servers.<server-name>.oauth.client_secret`，所以这个文件要保持私有。
- **预注册客户端**：授权服务器要求时，用 `codex mcp add example --url https://mcp.example.com --oauth-client-id my-client` 添加，机密客户端再加 `--oauth-client-secret`。
- **回调地址**：把 `codex mcp add` 打印的回调地址原样登记到授权服务器上。它不总是被原样使用：授权服务器不支持 issuer 时，Codex 会从服务器 URL 推导一个 callback ID 追加到回调末尾，配置的回调缺这个 ID 就回落到 `mcp_oauth_callback_url`（未设则 `http://127.0.0.1/callback`）。`iss` 不匹配一定拒绝。固定端口用 `mcp_oauth_callback_port`，单个服务器用 `oauth.callback_port` 覆盖。
- **自动注册**：没有预注册客户端时，Codex 自动用 CIMD 或 DCR 注册，默认优先 CIMD。

「默认优先 CIMD」这句要展开，因为它有三个前提。授权服务器的元数据声明 `client_id_metadata_document_supported: true`；它的 `token_endpoint_auth_methods_supported` 里包含 `none`；回调地址用的是受支持的回环地址。三条同时满足才选 CIMD，否则就看 DCR 可不可用。预注册的客户端 ID 永远优先，给了就跳过整个注册环节。

CIMD 用的元数据文档由 ChatGPT 托管，分两种。没有 issuer 绑定响应的服务器，用的是针对这台 MCP 服务器的专用文档，地址是 `https://chatgpt.com/oauth/codex/<callback_id>/client.json`；`<callback_id>` 从 MCP 服务器地址推导出来，也出现在回环重定向地址里，形如 `http://127.0.0.1:<port>/callback/<callback_id>`。这份文档注册的重定向地址不带端口，所以授权服务器必须接受登录时才选定的端口，同时主机和路径要完全一致。自定义的回调主机、路径或查询参数走不了 CIMD，要用 DCR，或者预注册一个客户端 ID。

服务器支持 issuer 绑定的响应时，用的是一份稳定的共享文档 `https://chatgpt.com/oauth/codex/client.json`，配固定的 `/callback` 路径。前提同样有三个：它声明 `authorization_response_iss_parameter_supported: true`，元数据里有有效的 `issuer`，并且授权响应里带着匹配的 `iss`。

**scopes 的两条补充。** 配置里写一个空列表（`scopes = []`），仍然是由 OAuth 库自己来选 scopes，不等于「不申请任何权限」；授权服务器支持的话，这个库还可能额外加上 `offline_access`。所以登录后发现申请到的权限和你写的不完全一样，先想到这两条。

**回调地址到底用哪一个。** 「把打印出来的回调地址原样登记」只对了一半。登录时实际用哪个回调，取决于你配置了什么，以及授权服务器支不支持 issuer，一共六种组合：

| OAuth 配置 | 是否支持 issuer | 实际使用的回调 |
| --- | --- | --- |
| 只有 `callback_url`，没有 `client_id` | 支持 | 用配置的回调做客户端注册 |
| 只有 `callback_url`，没有 `client_id` | 不支持 | 用配置的回调，末尾追加这台服务器专属的 callback ID |
| 有 `client_id` 和 `callback_url` | 支持 | 原样复用配置的回调；授权响应里必须带匹配的 `iss` |
| 有 `client_id`，`callback_url` 以正确的 callback ID 结尾 | 不支持 | 原样复用配置的回调 |
| 有 `client_id`，`callback_url` 缺正确的 callback ID | 不支持 | 忽略配置的回调，改用 `mcp_oauth_callback_url`（未设置时是 `http://127.0.0.1/callback`）并追加 callback ID |
| 有 `client_id`，没有配置 `callback_url` | 支持或不支持 | 用全局或默认的回调，追加这台服务器专属的 callback ID |

三条配套规则先记住：回落不会改写你存下来的回调地址；callback ID 由 MCP 服务器的地址推导，路径和查询串都算进去；自动登录和手动登录走同一套选择规则。需要自定义回调路径，或者在远端 Devbox 上经 ingress 回调，设 `mcp_oauth_callback_url`。

端口是另一半，规则比看上去绕。回环地址不写端口时，Codex 显示和保存的 URL 里不带监听端口，授权时再插入当前监听到的端口。这个替换只对 `http://127.0.0.1` 这种回环地址成立，`localhost`、IPv6 主机、HTTPS 地址和已经写了端口的回调都不适用，所以授权服务器必须接受变化的回环端口。要固定端口有两条路：`mcp_oauth_callback_port` 设全局的，`mcp_servers.<server-name>.oauth.callback_port` 给单台服务器覆盖。

最容易踩的一点是：回调地址里写了端口，并不等于配置了监听端口。直连回环时，要么地址里不写端口，要么地址和监听配成同一个端口。经代理的回调可以故意让外部地址的端口和本地监听端口不同，只要代理转发到配置的监听端口。本地回调地址绑定本地网卡，非本地的回调地址绑定 `0.0.0.0`，后一种要想清楚再配。

## 5. `codex mcp` 子命令

| 命令 | 作用 |
| --- | --- |
| `codex mcp add <server-name> --env KEY=VALUE -- <命令>` | 添加 STDIO 服务器，`--` 后面是启动命令 |
| `codex mcp add <server-name> --url <地址>` | 添加 Streamable HTTP 服务器，可带 `--oauth-client-id`、`--oauth-client-secret` |
| `codex mcp list` | 列出已配置的服务器 |
| `codex mcp login <server-name>` | 对支持 OAuth 的服务器登录，可带 `--no-browser`、`--scopes`、`--oauth-client-registration` |
| `codex mcp --help` | 列出全部可用的 MCP 子命令 |

停用用 `enabled = false`，不依赖删除命令。资料里明确写出的子命令就是上面这几条。

命令行之外，TUI 里有一条不用退出会话的登录方式：`/mcp login <name>`，对一台已配置的 MCP 服务器登录，适合会话中途提示需要认证的时候。自己写客户端的话，app server 把登录、查状态、重载配置也都做成了接口，见第 13 节。

## 6. 几个容易忽略的点

**服务器的 `instructions` 字段。** Codex 读取 MCP 服务器初始化时返回的 `instructions`，作为服务器级别的指引和工具放在一起。自己写服务器时，把跨工具的流程、约束和限流写在这里，并让前 512 个字符自包含。

**插件带来的服务器。** 插件可以在清单里捆绑 MCP 服务器，由插件启动；用户配置不设启动命令，只在 `plugins.<plugin>.mcp_servers.<server>` 下管开关和工具策略。协议原理见 [MCP 协议原理](../agent开发/06-MCP协议原理.md)。

插件提供的 HTTP MCP 服务器可以在自己的 `.mcp.json` 里声明 OAuth 设置，字段名用驼峰写法：`clientId`、`callbackUrl`、`callbackPort`。它们遵循和普通服务器一样的回调选择规则：插件给了 `clientId`，而它的提供商不支持 issuer 绑定的回调，并且 `callbackUrl` 里缺那串服务器专属的 callback ID，那么登录时这个地址会被忽略，改用 `mcp_oauth_callback_url`，未设置时是 `http://127.0.0.1/callback`，并追加 callback ID，配置里的 `callbackUrl` 本身不变。端口同理：`oauth.callbackPort` 覆盖全局的 `mcp_oauth_callback_port`，两个都没设时由 Codex 选一个临时端口；`callbackUrl` 里写的端口不决定监听端口，直连回环又想固定端口的话，两个值要配成一样。

**服务器反过来问你。** MCP 服务器可以在一轮进行中打断模型，向用户要一段结构化的表单输入，或者请用户确认一个 URL 流程，这叫 elicitation。它走的是审批提示那条路，所以受审批策略管：审批策略写成细粒度（granular）形式时，`approval_policy.granular.mcp_elicitations` 这一项为 `true`，这类提示才允许弹出，否则被自动拒绝。无人值守的流水线里这是想要的结果；交互式使用时发现服务器的问题弹不出来，先查这个开关。自己写客户端时，app server 用 `mcpServer/elicitation/request` 把这个请求转给客户端，客户端回 `accept` 并带上内容，或者回 `decline`、`cancel`。

**工具自己声明的副作用。** app 和 MCP 工具调用即使不是 shell 命令、也不是改文件，只要工具声明了副作用，Codex 一样可能要求审批。工具声明了破坏性标注时一定要求审批，除非它同时声明了只读标注，只读标注优先。第 2 节里四档审批的 `writes` 之所以能成立，靠的就是服务器在工具上标清楚了哪些是只读的。

## 7. Hooks：生命周期事件

Hooks 让你在 agent 循环里运行脚本或 MCP 工具。三条运行规则先记住：

- 多个文件里匹配上的钩子都会运行。
- 同一事件的多个匹配命令钩子是并发启动的，一个钩子拦不住另一个匹配的钩子启动。
- 非托管钩子必须先经你审查并信任才会运行。

| 时机 | 事件 | `matcher` 过滤什么 |
| --- | --- | --- |
| 一轮进行中 | `PreToolUse`、`PermissionRequest`、`PostToolUse` | 工具名 |
| 一轮进行中 | `PreCompact`、`PostCompact` | 压缩触发方式：`manual` 或 `auto` |
| 一轮进行中 | `UserPromptSubmit`、`Stop` | 不支持，写了也被忽略 |
| 一轮进行中 | `SubagentStop` | 子代理类型 |
| 每次模型请求尝试 | `PreModelRequest`、`PostModelRequest` | 不支持 |
| 你中断进行中的一轮 | `Interrupt`（子代理不触发） | 不支持 |
| 会话或子代理开始 | `SessionStart` | 开始来源：`startup`、`resume`、`clear`、`compact`、`fork` |
| 会话或子代理开始 | `SubagentStart` | 子代理类型 |
| 主线程结束 | `SessionEnd`（子代理不触发） | 结束原因，目前只有 `other` |

事件表读的时候抓两条线。

第一条是粒度。「一轮进行中」的几个事件围着工具转：调用前、需要审批时、调用后。再往外是整轮的边界：你提交提示词时、模型停下来时、子代理停下来时。围着模型转的那两个事件粒度最细，它们是每次请求尝试各触发一次，同一轮里的重试也算，所以适合做请求日志，不适合做别的：它们的输出只用于诊断，改不了模型上下文，也拦不住请求。

第二条是超时，它透露了每个事件的定位。多数钩子默认 600 秒，因为它们可能在做实质性的检查。`SessionEnd` 和 `Interrupt` 默认只有 1 秒，最多也只能设到 3 秒，因为会话正在关闭，或者你已经按了中断，系统不会停下来等你的脚本。`Interrupt` 的输出阻止不了中断，也不能让这一轮重新开始；`SessionEnd` 的输出同样不会引导 Codex。这两个事件只适合做轻量的记录和清理。

还有一个小字段能看出系统的防呆设计：`Stop` 和 `SubagentStop` 的输入里有 `stop_hook_active`，表示这一轮是不是已经被 `Stop` 钩子续跑过。没有它，一个「测试没过就继续」的钩子可以让模型一直跑下去。写这类钩子时先看这个字段，已经续跑过就放行。

最后把事件表反过来用一次：官方在 Hooks 文档开头给了五个用法，可以当成「Hooks 能干什么」的清单。

| 官方点名的用法 | 靠哪个事件 |
| --- | --- |
| 把对话送进自建的日志或分析系统 | 整轮边界上的 `Stop`、`SessionEnd`，以及每次模型请求前后的两个事件 |
| 扫描团队的提示词，拦住误贴的 API key | `UserPromptSubmit` |
| 自动总结对话，沉淀成持久记忆 | `Stop`、`SessionEnd` |
| 一轮停下来时跑一个自定义校验，强制执行标准 | `Stop` |
| 在某个目录下定制提示词 | `SessionStart` |

右列是我按事件的语义对出来的，官方只给了用法，没给对应关系。第二行的完整示例在第 11 节。

## 8. Hooks：配在哪，谁来信

| 范围 | `hooks.json` 位置 |
| --- | --- |
| 系统（macOS 与 Linux） | `/etc/codex/hooks.json` |
| 系统（Windows） | `%ProgramData%\OpenAI\Codex\hooks.json` |
| 用户 | `$CODEX_HOME/hooks.json`；未设 `CODEX_HOME` 时是 `~/.codex/hooks.json`，Windows 为 `%USERPROFILE%\.codex\hooks.json` |
| 受信任的项目 | `.codex/hooks.json` |

每一层也可以不建 `hooks.json`，直接在 `config.toml` 的 `[hooks]` 下内联声明。加载规则：

- 只从受信任的项目层加载钩子；不受信任的项目里，用户层和系统层的钩子仍然加载。
- 多个来源的匹配钩子会合并：两个文件注册了同一条命令，可能跑两遍；同一层两种格式都用，也是重复加载，启动时会警告。

信任是硬门槛。非托管钩子要由你审查并信任精确的定义，信任记录绑定在钩子当前的哈希上，所以新建或改过的钩子在信任之前一直被跳过。CLI 里用 `/hooks` 查看、审查、信任、停用；来自系统、MDM、云端或 `requirements.toml` 的托管钩子由策略信任，在用户的钩子浏览器里停用不了。

信任绑定在哈希上，这是整套机制里最该理解的一点。Codex 记下的不是「我信任这个文件」，而是「我信任这份定义的当前内容」。钩子是一段会在你机器上执行的命令，它的来源可能是你 clone 下来的仓库、装的插件，或者别人分享的配置；只要有人改了其中一行，哈希就变了，这条钩子立刻回到「待审查」状态，直到你重新看过一遍。启动时如果有待审的钩子，Codex 会打印警告，提醒你打开 `/hooks`。

其余几条加载规则，按场景记：

- **Git worktree**：在 linked worktree 里启动 Codex 时，项目层可以回到主检出里对应的目录去读钩子，所以主检出里配的项目钩子，在 worktree 里也可能生效。
- **系统文件单独存在**：旁边没有 `config.toml`、`requirements.toml` 里也没有引用，独立的 `hooks.json` 照样被发现。相应地，挪走或删掉系统文件，Codex 下次加载时就跳过这个来源，所以要用文件和目录权限管住谁能改它、谁能挪它。
- **一次性的自动化**：钩子来源已经在 Codex 之外审查过，可以给这次调用加 `--dangerously-bypass-hook-trust`，不要求持久的信任记录就运行已启用的钩子。名字里带着 dangerously，只适合脚本化的单次运行，别写进日常配置。

## 9. Hooks：配置与处理器类型

钩子分三层：事件、决定事件何时匹配的 matcher 组、匹配后运行的一个或多个处理器。下面是一份能直接用的仓库级钩子，拦截带 `--force` 的 `git push`：

```json
{
  "description": "仓库级钩子：拦截 force push",
  "hooks": {
    "PreToolUse": [
      { "matcher": "Bash", "hooks": [ { "type": "command",
          "command": "python3 \"$(git rev-parse --show-toplevel)/.codex/hooks/block_force_push.py\"",
          "timeout": 10, "statusMessage": "检查 git push" } ] }
    ]
  }
}
```

```python
#!/usr/bin/env python3
# .codex/hooks/block_force_push.py
import json
import re
import sys

data = json.load(sys.stdin)
cmd = data.get("tool_input", {}).get("command", "")
if data.get("hook_event_name") == "PreToolUse" and re.search(r"git\s+push\b.*--force", cmd):
    print(json.dumps({"hookSpecificOutput": {"hookEventName": "PreToolUse", "permissionDecision": "deny",
                                             "permissionDecisionReason": "仓库钩子：禁止 force push。"}}))
sys.exit(0)
```

把两个文件存进项目的 `.codex/`，再打开 `/hooks` 审查并信任才生效。命中时输出 `permissionDecision: "deny"`；否则不输出、以 `0` 退出，Codex 视为成功并继续。路径从 git 根解析，因为命令的工作目录是会话的 `cwd`，从子目录启动 Codex 时相对路径会指错地方。

字段表之前，先把三层结构怎么落到 JSON 上说清楚。事件名是 `hooks` 对象里的键；它的值是一个数组，每个元素是一个 matcher 组，用 `matcher` 这个正则决定事件发生时要不要匹配；组里的 `hooks` 数组才是真正要跑的处理器。所以同一事件要挂多条规则，就在事件数组里多放几个组，而不是在一个处理器里写分支。处理器的字段如下：

| 字段 | 类型 | 默认值 | 何时用 |
| --- | --- | --- | --- |
| `type` | 字符串 | 必填 | `command` 或 `mcp_tool` |
| `command` | 字符串 | `command` 类型必填 | 要执行的命令 |
| `commandWindows` | 字符串 | 无 | 仅 Windows 生效的命令覆盖；TOML 里写 `command_windows` 或 `commandWindows` |
| `timeout` | 数字 | 多数钩子 600；`SessionEnd` 与 `Interrupt` 为 1 | 超时秒数，这两个事件最多设到 3 |
| `statusMessage` | 字符串 | 无 | 钩子运行时显示的提示 |
| `async` | 布尔 | `false` | 设 `true` 后台运行 |
| `additionalContextLimit` | 整数 | `2500` | `additionalContext` 送进模型前的 token 阈值，`0` 表示完整送入 |

文件顶层的 `description` 是可选的元数据，不影响哪些钩子运行。处理器有四种形态。同步的 `command` 是默认，也是唯一能拒绝、改写、放行、注入上下文的；加 `"async": true` 后只送达信息性输出。`prompt` 和 `agent` 能解析，但被跳过。

第四种是 `mcp_tool`，让事件直接调用一台**已连接**的 MCP 服务器上的工具：必填 `server` 和 `tool`，`input` 是参数模板（默认 `{}`），用 `${field.nested}` 读事件字段，占位符独占一个值时保留 JSON 类型，`timeout` 默认 `600`。它复用已有的连接，不启动也不重连服务器，服务器不存在或工具不可用也不阻断操作，工具返回阻断性决定时才能阻断。

后台钩子不能阻断、批准、改写或控制触发它的操作，这些都要用同步钩子。它的输出在「下一个安全点」送达：一轮进行中就交给这一轮的下一个模型请求，否则等到下一次用户发言。每个会话最多并发 8 个，完成顺序不保证，会话结束时未完成的被取消。

四种形态压成一张表：

| 处理器 | 怎么配 | 能做什么 | 限制 |
| --- | --- | --- | --- |
| `command`，同步（默认） | `type` 设为 `command`，给 `command` | 拒绝、放行、改写调用，注入上下文，决定是否续跑 | 触发它的操作会等脚本结束或超时 |
| `command`，后台 | 再加 `"async": true` | 上报、通知、写日志；输出在下一个安全点送达 | 不能阻断、批准、改写或控制触发它的操作；完成顺序不保证 |
| `mcp_tool` | `type` 设为 `mcp_tool`，给 `server` 和 `tool` | 把事件字段作为参数直接送给已连接的 MCP 服务器上的工具，可以返回阻断性决定 | 不启动、不重连服务器；不触发工具审批，也不触发其它钩子；`SessionEnd` 不支持 |
| `prompt`、`agent` | 能解析 | 无 | 被跳过 |

选型只有一个判断：这段逻辑要不要改变这一轮的走向。要，就用同步的 `command`，并接受它的阻塞；不要，就放后台，或者交给 MCP 工具。

`mcp_tool` 的配置长这样，官方的例子是每次写完文件就让 `scanner` 服务器扫一遍补丁：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "mcp_tool",
            "server": "scanner",
            "tool": "scan_patch",
            "input": { "patch": "${tool_input.command}" },
            "timeout": 30,
            "statusMessage": "Scanning edited files"
          }
        ]
      }
    ]
  }
}
```

`input` 里的值是模板，从钩子事件的 JSON 里取字段。规则有三条：用 `${tool_input.command}` 这种写法读带点的字段；占位符独占一个值时保留原有的 JSON 类型，数字还是数字；嵌在更长的字符串里就按文本渲染。Codex 会递归展开对象和数组。看官方的例子，事件里带着文件路径 `src/main.rs` 和数量 3，模板是：

```json
{
  "path": "${tool_input.file_path}",
  "count": "${tool_input.count}",
  "message": "Scanning ${tool_input.file_path}"
}
```

展开后：

```json
{
  "path": "src/main.rs",
  "count": 3,
  "message": "Scanning src/main.rs"
}
```

`count` 是数字 3，不是字符串。

它的执行约束也要知道：钩子和服务器各自的超时，取较短的那个，等用户回答 elicitation 的时间不计入；`SessionStart` 的钩子可能在 MCP 服务器就绪之前就运行，这时它不阻断会话；出错、服务器不存在、工具不可用，都不阻断操作。

不想另建 `hooks.json`，可以把钩子内联进 `config.toml`。官方示例里的写法：

```toml
[[hooks.SessionStart]]
matcher = "^compact$"

[[hooks.SessionStart.hooks]]
type = "command"
command = '/usr/bin/python3 "$(git rev-parse --show-toplevel)/.codex/hooks/session_start.py"'
additionalContextLimit = 5000

[[hooks.PreToolUse]]
matcher = "^Bash$"

[[hooks.PreToolUse.hooks]]
type = "command"
command = '/usr/bin/python3 "$(git rev-parse --show-toplevel)/.codex/hooks/pre_tool_use_policy.py"'
timeout = 30
statusMessage = "Checking Bash command"
```

TOML 里匹配组是 `[[hooks.SessionStart]]` 这样的数组表，处理器挂在它的 `hooks` 子数组下。`matcher` 写的是带锚点的正则，`^Bash$` 表示精确匹配工具名 `Bash`。

后台运行的写法，JSON 里在处理器上加 `"async": true`，TOML 里写 `async = true`：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "python3 ~/.codex/hooks/post_tool_use.py",
            "async": true,
            "timeout": 120
          }
        ]
      }
    ]
  }
}
```

后台钩子的输入、匹配、信任审查、超时和大输出处理和同步钩子完全一样，`timeout` 一样是秒、默认 `600`；`Interrupt` 即使放后台也是默认 1 秒、最多 3 秒；`SessionEnd` 永远同步运行。为什么后台钩子不许阻断？因为「后台」的意思就是 Codex 不等它，被触发的操作早就执行完了，这时候再谈拦截没有意义，能给的只有信息。它跑完也不会自己开一轮：一轮正在进行，就交给这一轮里接下来的那次模型请求；没有轮次在跑，就等到你下一次发言。

## 10. Hooks：matcher 与工具覆盖

`matcher` 是正则字符串。写 `"*"`、`""` 或不写，就匹配该事件的每一次发生，但不是每个事件都认它，见第 7 节。「钩子没触发」多半出在工具覆盖上：

| 工具路径 | `PreToolUse` / `PostToolUse` | 怎么匹配 |
| --- | --- | --- |
| Shell 命令 | 都支持 | `Bash` |
| 统一执行（`exec_command`） | 都支持 | 同样按 `Bash`；之后的 `write_stdin` 轮询可能在该命令结束时送出它的 `PostToolUse` |
| `apply_patch` | 都支持 | `apply_patch`、`Edit` 或 `Write`，钩子输入里的 `tool_name` 仍是 `apply_patch` |
| MCP 工具 | 都支持 | MCP 工具名，如 `mcp__filesystem__read_file` |
| 其它本地函数工具 | 都支持 | 函数工具名，如 `update_plan`；`spawn_agent` 还能按 `Agent` 匹配 |
| 托管工具，如 `WebSearch` | 都不支持 | 不走本地函数工具的钩子路径 |

个别特殊工具路径可以不走默认钩子路径，所以把工具钩子当作有用的护栏，而不是完整的强制边界。

`matcher` 是正则，写法照官方的例子来：`Bash`、`^apply_patch$`、`Edit|Write`、`mcp__filesystem__read_file`、`mcp__filesystem__.*`；会话类的用 `startup|resume|clear|compact|fork`，压缩类用 `manual|auto`。注意 `Bash` 没加锚点，匹配的是「工具名里包含 Bash」；要精确匹配就写 `^Bash$`。

表里有两行值得解释为什么这么设计。`apply_patch` 那一行：Codex 改文件走的是统一的补丁工具，钩子输入里的 `tool_name` 报的一直是 `apply_patch`，但匹配时额外接受 `Edit` 和 `Write` 两个别名。效果是从别的工具搬过来的钩子配置不用改就能匹配上，而写脚本时只需要认 `tool_name` 这一个值。统一执行那一行同理，`exec_command` 在钩子里按 `Bash` 匹配；后续的 `write_stdin` 只是在已有的会话上发输入或轮询结果，不会再次触发 `PreToolUse`，因为那条命令在启动时已经检查过了。

还有一层：模型用 Code Mode 从 JavaScript 里调用工具时，钩子的决定同样作用于这次嵌套调用。`PreToolUse` 拦截，工具的 promise 在运行前就被拒绝；返回 `updatedInput`，工具按改写后的输入运行，promise 正常返回结果；`PostToolUse` 返回阻断或者以 `2` 退出，工具照常运行，然后 promise 带着钩子给的理由被拒绝；`PostToolUse` 返回 `continue: false`，模型看到的结果换成钩子的反馈，但嵌套的工具 promise 不被拒绝。

## 11. Hooks：输入与输出

每个命令钩子从 `stdin` 收到一个 JSON 对象，公共字段如下：

| 字段 | 类型 | 含义 |
| --- | --- | --- |
| `session_id` | 字符串 | 当前会话 id，子代理钩子用父会话 id |
| `transcript_path` | 字符串或 `null` | 会话转录文件的路径，转录格式不是稳定接口 |
| `cwd`、`hook_event_name` | 字符串 | 会话的工作目录、当前事件名 |
| `model`、`turn_id` | 字符串 | Codex 特有扩展：当前模型的 slug、当前这一轮的 id |
| `permission_mode` | 字符串 | 当前权限模式，取值 `default`、`acceptEdits`、`plan`、`dontAsk`、`bypassPermissions` |

轮次范围的钩子会在各自的字段表里列出 `turn_id`。除了公共字段，每个事件还带自己的字段，写脚本取值全靠它们：

| 事件 | 特有字段 | 说明 |
| --- | --- | --- |
| `SessionStart` | `source` | 会话怎么开始的；带着历史恢复仍然是 `resume`，分叉出来的线程是 `fork` |
| `SessionEnd` | `reason` | 结束原因，目前只有 `other` |
| `SubagentStart`、`SubagentStop` | `agent_id`、`agent_type` | 子代理的标识和类型；`SubagentStop` 还带着子代理的转录路径和最后一条助手消息 |
| `PreToolUse`、`PostToolUse` | `tool_name`、`tool_use_id`、`tool_input` | `Bash` 和 `apply_patch` 的命令在 `tool_input.command`；MCP 和其它函数工具传的是各自的参数。`PostToolUse` 多一个 `tool_response` |
| `PermissionRequest` | `tool_name`、`tool_input`、`tool_input.description` | 最后一个是人可读的审批理由，但不是每个工具都有，别依赖 |
| `UserPromptSubmit` | `prompt` | 即将发送的用户提示词 |
| `PreCompact`、`PostCompact` | `trigger` | `manual` 或 `auto` |
| `PreModelRequest`、`PostModelRequest` | `status`、`error`、`token_usage` | 后三个只在 `PostModelRequest` 里：`status` 取 `completed`、`failed` 或 `cancelled`，另外两个没有时是 `null` |
| `Stop`、`SubagentStop` | `stop_hook_active` | 这一轮是否已被 `Stop` 钩子续跑过；另带最后一条助手消息 |

命令以 `0` 退出且没有输出，算成功，Codex 继续。各事件对输出的处理差别很大，这张表是本章最该收藏的一张：

| 事件 | 纯文本 `stdout` | JSON 输出与效果 |
| --- | --- | --- |
| `SessionStart`、`SubagentStart` | 加入为开发者上下文，后者给子代理 | `hookSpecificOutput.additionalContext` 同样是注入上下文。压缩后触发的 `SessionStart` 返回 `continue: false` 则本轮结束；`SubagentStart` 的 `continue: false` 不阻止子代理启动 |
| `UserPromptSubmit` | 加入为开发者上下文 | `additionalContext` 注入上下文；`decision: "block"` 加 `reason` 拦下这条提示词 |
| `PreToolUse` | 忽略 | `hookSpecificOutput.permissionDecision` 取 `deny` 拒绝调用，取 `allow` 加 `updatedInput` 改写调用；`additionalContext` 给模型加上下文；旧写法 `decision: "block"` 也等于拒绝 |
| `PermissionRequest` | 忽略 | `decision.behavior` 取 `allow` 让请求直接通过，取 `deny` 加 `message` 拒绝。任何 `deny` 胜出，没人表态就走正常审批 |
| `PostToolUse` | 忽略 | `decision: "block"` 加 `reason` 撤销不了已执行的工具，但用反馈替换工具结果，模型从反馈继续；`continue: false` 同理 |
| `Stop`、`SubagentStop` | 无效 | `decision: "block"` 加 `reason` 让本轮或子代理继续，`reason` 成为续跑提示词的正文；任何 `continue: false` 优先 |
| `PreCompact`、`PostCompact` | 忽略 | 公共字段；`continue: false` 在压缩之前、之后停下 |
| `PreModelRequest`、`PostModelRequest` | 仅诊断 | 不能改模型上下文，也不能阻断请求。`PostModelRequest` 多出 `status`、`error`、`token_usage` |
| `Interrupt`、`SessionEnd` | 无效或仅通知性 | 前者只有可选的 `systemMessage`，阻止不了中断；后者的输出不会引导 Codex |

多数事件还接受 `systemMessage`，它在界面里作为警告显示。退出码 `2` 加 `stderr` 在 `UserPromptSubmit`、`PreToolUse`、`PostToolUse`、`Stop`、`SubagentStop` 里就是阻断理由。`continue`、`stopReason`、`systemMessage`、`suppressOutput` 这几个公共字段并非每个事件都全支持，写错不是被忽略，而是钩子失败：

- `PreToolUse` 和 `PermissionRequest` 只支持 `systemMessage`。`PreToolUse` 返回 `continue`、`stopReason`、`suppressOutput`，或用了 `permissionDecision: "ask"`、旧的 `decision: "approve"`，Codex 都标记失败、报错，然后照常执行工具调用。`PostToolUse` 的 `updatedMCPToolOutput` 同理。
- `PermissionRequest` 里的 `updatedInput`、`updatedPermissions`、`interrupt` 是保留字段，今天会直接失败。`suppressOutput` 只解析、尚未实现。

改写调用只有一种合法组合：`permissionDecision: "allow"` 加 `updatedInput`。对 Bash 命令和 `apply_patch`，`updatedInput` 必须包含字符串字段 `command`；对 MCP 和其它本地函数工具，它是替换后的参数对象。

每条模型可见的钩子输出默认限制在约 2,500 tokens，超了就把完整文本存到 `<temp_dir>/hook_outputs/<session_id>/<uuid>.txt`，模型只拿首尾预览，所以钩子输出里别带密钥。`additionalContextLimit` 只管 `additionalContext`，且别轻易设成 `0`：多个钩子和插件的上下文会累加，一个没有输出上限的钩子能吃掉整个上下文窗口。

再走一个完整的例子，这次是官方点名的用例：拦住不小心贴进提示词里的 API key。用的事件是 `UserPromptSubmit`，输入里的 `prompt` 字段就是即将发送的原文。

`.codex/hooks.json`：

```json
{
  "description": "拦截带疑似密钥的提示词",
  "hooks": {
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "python3 \"$(git rev-parse --show-toplevel)/.codex/hooks/block_secrets.py\"",
            "timeout": 10,
            "statusMessage": "检查提示词里有没有密钥"
          }
        ]
      }
    ]
  }
}
```

脚本存成 `.codex/hooks/` 下的 block_secrets.py：

```python
#!/usr/bin/env python3
import json
import re
import sys

data = json.load(sys.stdin)
prompt = data.get("prompt", "")
# 两种常见形态：sk- 开头的一长串；赋值给 XXX_API_KEY / XXX_TOKEN 的值
patterns = [
    r"\bsk-[A-Za-z0-9_-]{20,}",
    r"(?i)(api[_-]?key|secret|token)\s*[:=]\s*['\"]?[A-Za-z0-9_\-]{16,}",
]
found = [m.group(0) for p in patterns for m in re.finditer(p, prompt)]
if found:
    # 退出码 2 + stderr 即阻断，stderr 的内容作为理由回给用户；只回显命中的开头
    head = found[0][:6] + "…"
    sys.stderr.write(f"提示词里疑似带有密钥（{head}，共 {len(found)} 处）。删掉后再发，改用环境变量或 .env 文件。\n")
    sys.exit(2)
sys.exit(0)
```

三个要点。第一，这个事件不认 `matcher`，写了也被忽略，所以 matcher 组里干脆不写它。第二，阻断有两种等价的写法：以 `2` 退出并把理由写进 `stderr`，或者输出一段 JSON，`decision` 写 `block`、`reason` 写理由，然后以 `0` 退出。例子用的是前者，省一次拼 JSON。第三，理由里别把命中的密钥原样写回去，否则它只是从提示词换了个地方出现在界面上。

存好之后同样要打开 `/hooks` 审查并信任。测试时发两条提示词，一条带假的密钥，一条正常：前者被拦下并看到理由，后者照常发送。

## 12. 关闭、托管与插件钩子

钩子默认启用。要关掉，在 `config.toml` 里设：

```toml
[features]
hooks = false
```

键名用 `hooks`，`codex_hooks` 是弃用别名。反过来，在 `requirements.toml` 里钉住 `[features].hooks = true` 并设 `allow_managed_hooks_only = true`，就只保留它的 `[hooks]` 下声明的托管钩子，忽略用户、项目、会话和插件的；脚本放在 `managed_dir` 或 `windows_managed_dir`，Codex 不负责分发。

插件钩子默认放在插件根目录的 `hooks/hooks.json`，清单里的 `hooks` 可以覆盖。钩子命令会拿到指向已安装插件根目录和可写数据目录的 `PLUGIN_ROOT`、`PLUGIN_DATA`，以及为兼容现有插件钩子而设的 `CLAUDE_PLUGIN_ROOT`、`CLAUDE_PLUGIN_DATA`。插件更新改了捆绑的脚本，即使钩子定义没变，也要重新审查。插件的组成见 [Skills 与插件](./06-Skills与插件.md)。

托管的写法照官方的示例：

```toml
allow_managed_hooks_only = true

[features]
hooks = true

[hooks]
managed_dir = "/enterprise/hooks"
windows_managed_dir = 'C:\enterprise\hooks'

[[hooks.PreToolUse]]
matcher = "^Bash$"

[[hooks.PreToolUse.hooks]]
type = "command"
command = "python3 /enterprise/hooks/pre_tool_use_policy.py"
command_windows = 'py -3 C:\enterprise\hooks\pre_tool_use_policy.py'
timeout = 30
statusMessage = "Checking managed Bash command"
```

`managed_dir` 和 `windows_managed_dir` 说明的是脚本装在哪，它们不会给 `hooks.json` 增加一个搜索位置。Codex 也不负责把这些脚本分发下去，得靠企业自己的工具链安装和更新，所以命令里要用托管目录下的绝对路径。

云端编排是另一套规则，容易和本地混。在开启了托管策略和远程 Hooks 的 Workspace 里，Work Cloud with local computer access（带本地电脑访问的 Work Cloud）和 dots 可以在受支持的任务和工具事件上调用一个 MCP 服务，用的是管理员在 Agent Security 里配置的 `mcp_tool` 处理器。它只支持全局的 MCP 钩子，哪怕工具是在连过来的那台电脑上执行的；命令、提示词、agent 处理器，来自本地配置、插件、本地目录的钩子，环境级的钩子，以及 `SessionEnd` 的 MCP 钩子，一概不支持。不带本地电脑访问的 Work Cloud 和个人账号不用这套企业钩子。编排和执行都在本地时，原来支持的钩子照常工作。

为什么云端只认 MCP 钩子？命令钩子跑的是一段脚本，脚本得在执行环境里存在，而云端协调者那里没有你本地的文件；MCP 钩子只是一次回调，够得着就行。也因此它的失效方式要提前测：受支持的钩子可以靠返回明确的拒绝来拦下一个动作，但 `PreToolUse` 的钩子出错、超时或者返回格式不对时，工具可能照常运行。上线前把回调连不上、超时这两种情况都试一遍，再决定能不能靠它来拦。MCP 钩子只提供审计记录的一部分。

## 13. `codex mcp-server` 已移除：怎么迁移

`codex mcp-server` 命令和独立的 `codex-mcp-server` 二进制已被移除。启动这两个命令的集成，必须在升级 Codex 之前迁移，原来那页文档上的 MCP 工具参考和 Agents SDK 示例也不再支持。被移除的是「把 Codex 自己当作 MCP 服务器对外提供」；「Codex 作为客户端去连外部 MCP 服务器」继续支持，用 `codex mcp` 管理。

迁移目标是 Codex app server，它是 Codex 用来驱动富客户端的接口，适合需要认证、对话历史、审批和流式 agent 事件的深度集成：

- 它用自己的 JSON-RPC 协议，不是 MCP 服务器，也不是 MCP 客户端的直接替代，集成要从「MCP 工具调用」改成「app-server 协议」。
- `codex app-server` 是实验性的，不支持生产负载。只是自动化跑任务或在 CI 里跑 Codex，用 Codex SDK，见 [SDK 与非交互](./11-SDK与非交互.md)。
- 传输有 `stdio`（`--listen stdio://`，默认，按行分隔的 JSON）、WebSocket（`--listen ws://IP:PORT`，实验性）、Unix socket（`--listen unix://PATH`）和 `off`。
- 每个连接先发一次 `initialize`（带 `clientInfo`），再发 `initialized` 通知。三个核心原语是 **Thread**（对话）、**Turn**（一次用户请求及其后续的 agent 工作）、**Item**（输入或输出的一个单元）。

```typescript
import { spawn } from "node:child_process";
import readline from "node:readline";

const proc = spawn("codex", ["app-server"], { stdio: ["pipe", "pipe", "inherit"] });
const send = (m: unknown) => proc.stdin.write(`${JSON.stringify(m)}\n`);
readline.createInterface({ input: proc.stdout }).on("line", (line) => {
  const msg = JSON.parse(line);
  if (msg.id === 0 && msg.result) {                  // initialize 已应答
    send({ method: "initialized", params: {} });
    send({ method: "thread/start", id: 1, params: { model: "gpt-6.1-sol" } });
  }
  if (msg.id === 1 && msg.result?.thread?.id)        // 线程已起
    send({ method: "turn/start", id: 2, params: { threadId: msg.result.thread.id,
      input: [{ type: "text", text: "Summarize this repo." }] } });
  if (msg.method === "turn/completed") proc.stdin.end();
});
send({ method: "initialize", id: 0,
  params: { clientInfo: { name: "my_product", title: "My Product", version: "0.1.0" } } });
```

示例里的模型 `gpt-6.1-sol` 需要账号或工作区有相应权限，拿不到就用 `model/list` 选。

把这段代码的时序读一遍，迁移时照着写就不会漏步骤。客户端先发 `initialize`，带上 `clientInfo` 里的名字、标题和版本；服务端应答后，客户端补发 `initialized` 通知。这一来一回每个连接只做一次，握手完成之前发的任何请求都会被拒。接着发 `thread/start` 开一个线程，拿到线程 id 后再发 `turn/start`，把用户输入交给它。之后客户端只管从同一条流上读通知，比如 `item/started`、`item/completed`，直到收到 `turn/completed`。这期间服务端可能反过来发请求要你审批，那是下一段说的那条链路。改过 MCP 配置、想让已加载的线程用上新配置，调 `config/mcpServer/reload`。

审批要自己接：需要时，app-server 向客户端发一个服务器发起的 JSON-RPC 请求，客户端回一个决定（`accept`、`acceptForSession`、`decline`、`cancel`），顺序是 `item/started` → `item/commandExecution/requestApproval` → 客户端回应 → `serverRequest/resolved` → `item/completed`。查 MCP 状态用 `mcpServerStatus/list`，改了配置用 `config/mcpServer/reload` 重载。

和 MCP、Hooks 直接相关的接口还有几个，自己写客户端时用得上：

| 接口 | 作用 |
| --- | --- |
| `mcpServerStatus/list` | 列出 MCP 服务器、工具、资源和认证状态；`detail` 取 `"full"` 或 `"toolsAndAuthOnly"`，带 `threadId` 时复用那个线程的 MCP 连接 |
| `mcpServer/oauth/login` | 对一台已配置的服务器发起 OAuth 登录，打开返回的 `authorizationUrl`，用 `loginId` 对上完成通知 |
| `config/mcpServer/reload` | 从磁盘重载 MCP 配置，并给已加载的线程排队刷新 |
| `mcpServer/tool/call`、`mcpServer/resource/read` | 在线程配置的 MCP 服务器上调工具、读资源 |
| `mcpServer/elicitation/request` | 服务器发起的请求：MCP 服务器要表单输入或 URL 确认时，转给客户端作答 |
| `hooks/list` | 按一组 `cwd` 列出发现的生命周期钩子 |

迁移的难点不在协议本身，而在原来由 MCP 客户端替你做的事现在要自己写。审批要自己接，上面说了。错误也要自己显示：把一台已启用的 MCP 服务器标成必需之后，它初始化失败时 `thread/start` 和 `thread/resume` 会直接失败，而不是带着一套残缺的工具继续，客户端要把这个错误原样呈现给用户，而不是当成「这个线程没有工具」。

## 14. 与 Claude Code Hooks 对照

两边的 hooks 是同一套思路：事件驱动的生命周期钩子，`stdin` 进 JSON，退出码和 JSON 出决定。下表左边是 Codex 的事实，右边是我对 Claude Code 的机制层理解，以 Claude Code 官方文档为准，细节见 [Hooks](../claude-code/07-Hooks.md)。

| 维度 | Codex | Claude Code |
| --- | --- | --- |
| 配置入口 | `hooks.json`，或 `config.toml` 的 `[hooks]` | `settings.json` 里的 `hooks` 字段 |
| 处理器类型 | `command`、`mcp_tool`；`prompt`、`agent` 能解析但跳过 | 命令、HTTP、MCP 工具、提示词、智能体五种 |
| `PreToolUse` 的决定 | `deny`、`allow` 加 `updatedInput`；`ask` 尚不支持 | `allow`、`deny`、`ask` 都支持 |
| 调 MCP 工具 | 有专门的 `mcp_tool` 处理器 | 同样有 `mcp_tool` 处理器，写 `server` 和 `tool` |

最该记住的是第三行：在 Claude Code 里用惯了 `ask`（把决定交还给用户）的钩子，搬到 Codex 会被标记为失败，然后工具照常执行，拦截变成了放行。

遇到这种情况怎么改？把「问用户」交回给审批流程。Codex 的 `PermissionRequest` 钩子可以放行，可以拒绝，也可以什么都不决定，没有钩子表态就走正常审批。所以原来靠 `ask` 实现的效果，在 Codex 里多半不需要钩子：不写它，审批提示自然会弹出来。钩子只留给那些你确定要自动放行或者自动拒绝的情况。

顺带说清两个事件名的差别，免得配错位置。`PreToolUse` 管的是「这次调用能不能这么发出去」，能拒绝也能改写；`PermissionRequest` 管的是「要不要替用户回答这次审批」，只在 Codex 准备弹审批时才运行，不需要审批的命令根本不触发它。

## 15. 踩坑

| 症状 | 原因 | 解法 |
| --- | --- | --- |
| 项目里的 MCP 配置或 `hooks.json` 不生效 | 项目级配置和项目层钩子只对受信任的项目生效 | 先把项目设为受信任 |
| 启动慢的服务器，会话里看不到它的工具 | `startup_timeout_sec` 默认 10 秒，可选服务器还有默认 1000 毫秒的宽限 | 调大超时，或把 `mcp_optional_startup_grace_ms` 设为 `0`；关键的设 `required = true` |
| 同一个工具进了两个名单，结果用不了 | `disabled_tools` 在 `enabled_tools` 之后应用 | 从拒绝名单里去掉 |
| 钩子配好了不运行 | 新建或改过的钩子待审查，信任之前被跳过 | 打开 `/hooks` 审查并信任 |
| 同一条钩子命令跑了两遍 | 两个来源注册了同一条命令，或同一层混用两种格式 | 去重，每层只留一种格式 |
| 钩子跑了，拦截却没生效 | `Stop`、`SubagentStop`、`Interrupt` 要求 JSON，纯文本无效；或返回了该事件不支持的字段，钩子被标记失败后 Codex 照常继续 | 按第 11 节的输出表改输出 |
| 切走会话后 `SessionEnd` 没触发 | 它只在归档或删除仍打开的会话、Codex 正常关闭、或会话空闲 30 分钟且没有已连接客户端打开时运行 | 属于预期行为；它默认只有 1 秒，只做轻量收尾 |
| `WebSearch` 这类工具的钩子不触发 | 托管工具不走本地函数工具的钩子路径 | 当作护栏而非强制边界，另配沙箱与审批，见 [沙箱审批与安全](./08-沙箱审批与安全.md) |
| 升级后 `codex mcp-server` 报命令不存在 | 命令和独立二进制已移除 | 按第 13 节迁到 app server |

再补一批，每条的因果都来自机制：

| 症状 | 原因 | 解法 |
| --- | --- | --- |
| 换了短期令牌，请求还是 `403` | 报「权限范围不足」的 OAuth `403` 不触发 `http_headers_helper` 刷新 | 核对并补 scopes；刷新只对 `401` 和其它 `403` 生效一次 |
| OAuth 登录失败，改了回调地址还是不行 | `iss` 校验没过：不匹配，或者服务器声明支持 issuer 时缺了它；失败后不会换回调重试 | 按第 4 节的六种组合核对回调配置，修正后重新 `codex mcp login` |
| 回调地址里写了端口，监听的却不是那个端口 | 地址里的端口不配置监听器 | 直连回环时两边配成同一个端口，或者都不写 |
| 用了缓存目录，会话起来了，调工具却失败 | `startup_readiness` 设成 `"catalog"` 后，缓存的工具目录只满足启动条件 | 查服务器为什么没连上；工具调用始终需要活动连接 |
| MCP 工具钩子时灵时不灵 | `SessionStart` 时服务器可能还没就绪；服务器或工具不存在、调用出错时，也不阻断 | 关键规则再用一个 `command` 钩子兜底，别只靠 MCP 钩子 |
| 插件更新后，它的钩子不运行了 | 更新改了捆绑的脚本，钩子定义没变也要重新审查 | 打开 `/hooks` 重新审查并信任 |
| 后台钩子的输出很晚才出现，或者没出现 | 输出在下一个安全点才送达；会话结束时没跑完的后台钩子被取消，未送达的输出被丢弃 | 需要及时生效的检查改用同步钩子 |
| 上下文被一个钩子挤满 | `additionalContextLimit` 设成了 `0`，钩子自己又不限制输出长度 | 调回默认的 `2500`，或者让钩子严格限制输出 |
| 升级后解析转录文件的钩子坏了 | `transcript_path` 指向的转录文件，其格式不是稳定接口 | 别依赖转录格式，要用的事件字段从 `stdin` 的 JSON 里取 |
| 服务器写了自己的使用说明，模型却不照做 | MCP 的 `instructions` 里，前 512 个字符之外的内容在 Codex 决定怎么用这台服务器时可能用不上 | 把最重要的指引放进前 512 个字符，并写成自包含的 |
| 用 `PostToolUse` 想阻止一条命令执行 | `PostToolUse` 在工具跑完之后才触发，撤销不了副作用 | 要阻止执行，把规则挪到 `PreToolUse`；`PostToolUse` 只能替换模型看到的结果 |

头两条是 OAuth 里最难查的，因为症状都不指向真正的原因。令牌那一条的根源是 Codex 对状态码分情况处理：`401` 说明凭据过期，换一组请求头可能就好了，所以它会刷新一次；报「权限范围不足」的 `403` 说明凭据没问题、是授权本身不够，刷新请求头解决不了，所以干脆不刷新。`iss` 那一条是安全设计的结果：校验是为了确认授权响应确实来自你要登录的那台服务器，没通过就不拿授权码去换令牌。它换来的是配置稍有出入就整个失败，而且不会自己换一条路走，排查时只能对着规则逐项核对。

## 16. 决策指引

| 需求 | 选 |
| --- | --- |
| 工具在本地进程里，靠命令启动 | STDIO 服务器 |
| 工具在远端，已经有 HTTPS 地址 | Streamable HTTP 服务器 |
| token 会过期，或多个用户各自登录 | `http_headers_helper`，或 OAuth |
| 在工具调用前后强制一条规则 | Hooks 的 `PreToolUse`、`PostToolUse` |
| 把团队的做法教给模型，但不强制 | 技能或 `AGENTS.md`，见 [Skills 与插件](./06-Skills与插件.md)、[AGENTS 与记忆](./04-AGENTS与记忆.md) |
| 要拦截、改写、续跑 | 同步的 `command` 钩子；只做上报和通知才用 `async: true` |

这张表里有三对选择值得把推理写出来。

**MCP 钩子、命令钩子，还是不用钩子。** 先记住钩子的定位：官方自己说的是「有用的护栏，不是完整的强制边界」。个别工具路径可以不走默认的钩子路径，钩子出错的默认结果也常常是照常继续。所以真正不可妥协的规则，比如某条命令绝不允许执行，应该交给管理员写进 `requirements.toml` 的 `[rules]` 表去强制，那里要求的决定只能是 `prompt` 或 `forbidden`；钩子用来做那些「没拦住也不致命」的检查和上报。在两者之间选 MCP 钩子还是命令钩子，看逻辑放在哪：检查能力已经是某个 MCP 服务器上的工具，用 `mcp_tool`，省掉一份脚本；要读本机文件、调内部接口，用 `command`。

**同步还是后台。** 看这段逻辑要不要改变这一轮的走向。要拒绝、要改写、要续跑，只能同步，并且脚本的每一秒都算在等待里，所以 `timeout` 要按真实需要设。只是记录和通知，就放后台，并接受它的输出可能晚一轮才到、会话一结束就可能丢。

**Hook、技能，还是 `AGENTS.md`。** 三者都往模型那里送东西，区别是谁来保证执行。技能和 `AGENTS.md` 是指令，模型读了照做，适合教它团队的流程；Hook 是在固定节点强制执行的代码，适合检查和拦截。用钩子去「教」是错配：每个节点都跑一段脚本，换来的只是一句模型可能不听的提示。

## 17. 读完之后去看哪篇

- MCP 协议本身怎么握手、工具怎么描述和调用，见 [MCP 协议原理](../agent开发/06-MCP协议原理.md)。
- 服务器带进来的工具落在哪一层沙箱和审批策略里，见 [沙箱审批与安全](./08-沙箱审批与安全.md)，那一篇也讲了用规则给单条命令开口子。
- `mcp_servers` 和 `hooks` 这些键在配置层级里的位置，见 [配置详解](./05-配置详解.md)。
- app server 的完整协议、线程和轮次的接口，见 [SDK 与非交互](./11-SDK与非交互.md)。
- 托管配置、插件来源限制和强制托管钩子这些管理员侧的事，见 [企业管控与网关](./12-企业管控与网关.md)。
- 云端环境下的权限、成本和数据边界，见 [Cloud 与自动化](./09-Cloud与自动化.md)。
- 对照另一边：Claude Code 的 Hooks 见 [Hooks](../claude-code/07-Hooks.md)，MCP 的接法见 [MCP](../claude-code/06-MCP.md)。

## 参考来源

- [Model Context Protocol](https://learn.chatgpt.com/docs/extend/mcp) — OpenAI 官方文档，核实日期 2026-11-24
- [Hooks](https://learn.chatgpt.com/docs/hooks) — OpenAI 官方文档，核实日期 2026-11-24
- [Codex App Server](https://learn.chatgpt.com/docs/app-server) — OpenAI 官方文档，核实日期 2026-11-24
- [Configuration Reference](https://learn.chatgpt.com/docs/config-file/config-reference) — OpenAI 官方文档，核实日期 2026-11-24
- Codex MCP server removal（移除说明页）— OpenAI 官方文档，核实日期 2026-11-24
- [Managed configuration](https://learn.chatgpt.com/docs/enterprise/managed-configuration) — OpenAI 官方文档，核实日期 2026-11-24
- [Agent Security](https://learn.chatgpt.com/docs/enterprise/agent-security) — OpenAI 官方文档，核实日期 2026-11-24
- [Agent approvals & security](https://learn.chatgpt.com/docs/agent-approvals-security) — OpenAI 官方文档，核实日期 2026-11-24
- [Slash commands in Codex CLI](https://learn.chatgpt.com/docs/developer-commands?surface=cli) — OpenAI 官方文档，核实日期 2026-11-24

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
