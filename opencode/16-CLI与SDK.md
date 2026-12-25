# CLI 子命令与 SDK（自动化 / 编程）

> OpenCode 的 **CLI 全套子命令（`run` / `serve` / `service` / `pair` / `api` / `acp`）+ `@opencode/client` 与 `@opencode/sdk`（编程控制）**。CI / 自动化 / 构建自定义客户端必看。
>
> 命令速查见 [12-命令速查表](./12-命令速查表.md)。
>
> 对照 [opencode.ai/docs/zh-cn/cli](https://opencode.ai/docs/zh-cn/cli) + [sdk](https://opencode.ai/docs/zh-cn/sdk) 核实，核实日期 2026-08-27。
>
> 2026-11-24 复核：按 OpenCode **V2** 官方文档逐条重核（文档抓取 2026-11-23）——[CLI commands](https://opencode.ai/docs/cli)、[Web](https://opencode.ai/docs/cli/web)、[ACP](https://opencode.ai/docs/cli/acp)、[JavaScript](https://opencode.ai/docs/build/client)、[Cloudflare](https://opencode.ai/docs/build/sdk/cloudflare)、[Effect SDK](https://opencode.ai/docs/build/sdk/effect)、[API](https://opencode.ai/docs/api)。主要更正：V2 的服务器 API 与客户端换了新契约，`@opencode-ai/sdk` 的 `createOpencode` / `createOpencodeClient` 换成 `@opencode/client` 的 `OpenCode.make`；`opencode attach <url>` 换成 `opencode --server <url>`；顶层 `export` / `import` 并入 `session` 子命令，`opencode db path` 换成 `opencode debug paths db`；新增 `mini`、`pair`、`service`、`reload`、`api`。

## 一、CLI 子命令总表

V2 的命令文档就下面这些。每个命令都接受 `--help` 查完整标志表（例如 `opencode run --help`）；部分依赖服务器的命令还接受 `--standalone`（跑一个私有服务器）或 `--server <url>`（指向某个服务器），哪些支持看该命令的 `--help`。

| 子命令 | 作用 |
|---|---|
| `opencode` | 启动 TUI（默认）；`opencode --server <url>` 连到指定服务器 |
| `opencode run` | 发一条消息、打印回复，不开交互界面 |
| `opencode mini` | 启动极简交互界面，代替全屏 TUI |
| `opencode session` | 管理会话：`list` / `delete` / `export` / `import` |
| `opencode auth` | 管理 provider 与凭据：`list` / `login` / `logout` / `switch` / `export` / `import` |
| `opencode models` | 列出所有可用模型 |
| `opencode mcp` | 管理 MCP 服务器：`list` / `add` / `auth` / `logout` |
| `opencode plugin` | 管理插件：`list` / `add` / `check` / `update` / `remove` |
| `opencode stats` | 可分享的用量统计 |
| `opencode serve` | 前台启动 API + Web 服务器 |
| `opencode pair` | 打印一次性登录链接和二维码 |
| `opencode service` | 管理后台服务器：`start` / `restart` / `status` / `stop` / `get` / `set` / `unset` |
| `opencode reload` | 不重启服务器，重载配置 |
| `opencode api` | 向运行中的服务器发请求 |
| `opencode acp` | 通过 stdin / stdout 启动 ACP 服务器，给编辑器集成用 |
| `opencode debug` | 调试与排障：`agents` / `config` / `heap-dump` / `paths` |
| `opencode upgrade` | 升级到最新或指定版本，别名 `update` |
| `opencode uninstall` | 停后台服务、删全局缓存、卸载；会话数据、配置、状态不删 |

本文上一版是 V1 口径，对着下面这张表改：

| 上一版写法（V1） | V2 写法 |
|---|---|
| `opencode tui` | 直接 `opencode` |
| `opencode web` | 没有独立子命令：Web 界面随服务器自带，`opencode pair` 出登录链接 |
| `opencode attach <url>` | `opencode --server <url>` |
| `opencode export [sessionID]` / `opencode import <file\|url>` | `opencode session export` / `opencode session import` |
| `opencode db path` | `opencode debug paths db` |
| `opencode plugin <module>`（别名 `plug`，`--global` / `--force`） | `opencode plugin add`，配 `list` / `check` / `update` / `remove` |
| `opencode run --attach` | 本次核对的资料里没有对应项；按需用 `--standalone` 或 `--server <url>` |
| `opencode pr`、`opencode agent`、`opencode github` | V2 命令文档未列，以 `opencode --help` 为准 |
| 全局标志 `--version`、`--log-level`、`--pure` | V2 命令文档里只出现 `--help` 和 `--print-logs`，其余以 `opencode --help` 为准 |

上一版还写了一句「官网注明 `--help` 不列全」——V2 反过来了，每个命令的 `--help` 就是完整标志表。

其余子命令的常用形式：

```bash
opencode auth list --format json
opencode auth login anthropic                 # 指定认证方式：--method key
opencode auth switch anthropic work           # 切换某个集成当前使用的账号
opencode auth export anthropic > credentials.json   # 文件里是密钥，妥善保管
opencode auth import credentials.json

opencode models
opencode plugin list                          # 加 --builtin 连内置的服务器插件一起列
opencode plugin add @example/opencode-tui     # 安装并写进全局配置
opencode plugin check                         # 加 plugin update 更新包插件

opencode stats --days 7                       # 另有 --models、--cost、--json、--project .
opencode debug agents                         # 另有 debug config（列配置来源）
opencode debug paths                          # 加 db 只打印数据库路径
opencode upgrade 2.0.21 --method bun          # 升级到指定版本、指定包管理器
opencode uninstall --dry-run                  # 预览会删什么
```

## 二、`opencode run`：非交互执行

```bash
opencode run "Explain this repository"
```

| 标志 | 作用 | 何时用 |
|---|---|---|
| `--model <provider/model>` | 选模型，如 `anthropic/claude-sonnet-5-5` | 结果要可复现时，别靠本机默认值 |
| `--agent <id>` | 用指定 agent 跑，如 `build` | |
| `--continue` | 续最近一个会话 | 多步脚本的第二步起 |
| `--session <id>` | 续指定会话 | 并行跑多个会话时 |
| `--file <path>` | 给消息带附件，可重复 | 审查指定文件 |
| `--format json` | 输出换行分隔的 JSON | 给脚本解析 |
| `--auto` | 自动批准**没有被显式拒绝**的权限请求 | 无人值守 |
| `--archived` | 把会话建为已归档 | 脚本 / CI 的会话别进会话列表和收件箱 |
| `--standalone` | 跑一个私有服务器 | CI 里把 API key 传给它 |

```bash
opencode run --model anthropic/claude-sonnet-5-5 "Refactor parseToken"
opencode run --continue "Now handle the expired case"
opencode run --format json "List the TODO comments"
opencode run --file src/server.ts --file src/client.ts "Review these for bugs"
opencode run --agent build "Fix the failing test"
opencode run --session ses_4f2a1c "Check edge cases"
opencode run --auto "Fix the failing test"
opencode run --archived "Review this diff"
```

### CI：加 `--standalone`

CI 里把 provider 的 API key 放进 secret，用 standalone 模式，私有服务器才拿得到它。官方的 GitHub Actions 示例：

```yaml
name: OpenCode review
on: [pull_request]

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm install --global @opencode/cli
      - run: opencode run --standalone --model anthropic/claude-sonnet-5-5 "Review this repository for correctness and summarize any issues."
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
```

`--auto` 批的是「没被 `deny` 的」，所以无人值守的安全线是配置里的 `deny` 规则和 `policies`，不是 `--auto` 本身。`--archived` 的会话仍然存在：`opencode session list` 能看到，也能按 ID 打开。

### `opencode mini`：极简交互界面

```bash
opencode mini
opencode mini --continue
opencode mini --model anthropic/claude-sonnet-5-5 --prompt "Summarize this repository"
opencode mini --session ses_4f2a1c
```

mini 的显示开关在 `cli.json` 的 `mini` 组里，键位与界面设置见 [15-快捷键与TUI](./15-快捷键与TUI.md)。

### `opencode session`：会话管理

```bash
opencode session list --max-count 20 --format json
opencode session delete ses_9c1b08                 # 连同子会话一起删
opencode session export ses_4f2a1c                 # 加 --sanitize 脱敏对话与文件数据
opencode session import session.json --directory ~/code/project
```

## 三、服务器与 Web 模式：`serve`、`service`、`pair`

OpenCode 自带一个 Web 界面，由给 TUI 供数的**同一个服务器**提供，默认开启、有密码保护。围绕它有几样东西，分工如下：

| 形态 | 跑法 | 适合 |
|---|---|---|
| 共享的后台服务器 | `opencode service …` | 本机日常用：TUI、Web、App 都连它 |
| 前台服务器 | `opencode serve` | 常驻主机或远程主机；systemd、Docker 这类要前台进程的监管环境；要独占一份服务器、自己控制 hostname / 端口 / CORS |
| 一次性私有服务器 | `opencode run --standalone` | CI、脚本 |
| 登录入口 | `opencode pair` | 把浏览器或 App 签入服务器 |

### `opencode pair`：Web 模式的入口

```text
$ opencode pair

  Open a link to connect. Links work once and expire in 5 minutes.

  http://127.0.0.1:49374/auth/connect/...

  █▀▀▀▀▀█ ...
```

链接在浏览器里打开，浏览器凭 session cookie 登录并加载 Web 界面；用 OpenCode App 扫二维码，或把链接粘进 App 的服务器地址栏，效果一样。

- 链接**只能用一次**，5 分钟后过期。
- 登录态保持 30 天；改服务器密码会把所有会话踢下线。
- `opencode pair --url https://dev.example.com`：链接里用外部 URL。
- `opencode pair --remote`：通过 OpenTunnel 远程地址从任何地方配对。这会把服务器暴露到公网，第一次开启时会说明并要求确认：

```text
▲  This will expose your OpenCode server to the internet.
│  Traffic is end-to-end encrypted, and access requires your server password.
│  To pair locally instead, run `opencode pair` without the --remote flag.
│
◆  Expose your server to the internet?
│  ● Yes / ○ No
```

没有交互终端时，这条命令直接失败，要加 `--yes`（`opencode pair --remote --yes`）。接受过一次之后再跑就不再问，即使用 `opencode service set remote false` 关过远程访问。

服务器默认只监听 localhost，端口按平台不同：

| 平台 | 默认端口 |
|---|---|
| macOS、Linux、WSL | `49374` |
| Windows | `28894` |

Windows 从 49152 起保留端口，WSL 镜像网络还在下面保留了另一段，所以两边端口不一样。当前地址用 `opencode service status` 打印。

**服务器在远端、只听 localhost**：把端口转发到本机，再在本地打开它打印的链接。

```bash
ssh -L 49374:127.0.0.1:49374 my-server
```

### `opencode service`：后台服务器

| 子命令 | 作用 |
|---|---|
| `opencode service start` | 启动 |
| `opencode service restart` | 重启 |
| `opencode service status` | 显示状态和地址 |
| `opencode service stop` | 停止 |
| `opencode service get <设置>` | 读一个设置，如 `get hostname` |
| `opencode service set <设置> <值>` | 写一个设置 |
| `opencode service unset <设置>` | 恢复默认，如 `unset hostname` |

能设的项：

```bash
# 监听所有网络接口
opencode service set hostname 0.0.0.0
# 用固定端口，不用平台默认
opencode service set port 49374
# 替换自动生成的密码
opencode service set password "a-long-secret"
# 允许其它源上的 Web 客户端
opencode service set cors https://app.example.com,https://other.example.com
# 给服务器进程传环境变量
opencode service set env OPENCODE_LOG_LEVEL DEBUG
# 关闭远程访问
opencode service set remote false
```

**改设置会停掉后台服务器**，再启动一次才生效：

```bash
opencode service start
```

### `opencode serve`：前台服务器

```text
$ opencode serve --hostname 0.0.0.0 --port 4096
server listening on http://0.0.0.0:4096
server password <password>
```

| 标志 | 作用 |
|---|---|
| `--hostname` | 监听地址，`0.0.0.0` 是所有接口 |
| `--port` | 固定端口 |
| `--cors <origin>` | 允许其它源上的浏览器客户端，如 `--cors https://app.example.com` |

客户端连它：

```bash
opencode --server http://127.0.0.1:4096
```

### 认证

设 `OPENCODE_PASSWORD` 用固定密码，取代自动生成的那个；同一个变量也给 `opencode --server` 提供密码。

```bash
OPENCODE_PASSWORD="a-long-secret" opencode serve --port 4096
OPENCODE_PASSWORD="a-long-secret" opencode --server http://127.0.0.1:4096
```

其它 HTTP 客户端走 Basic auth：用户名固定是 `opencode`，只有密码能改。

```bash
curl -u opencode:a-long-secret http://127.0.0.1:4096/api/info
```

![图：opencode serve + SDK 接入架构](../assets/oc-serve-sdk.png)
*图：`opencode serve` 是无界面核心，`@opencode/client`、`opencode --server`、任意 HTTP 客户端都挂到这一个服务上——CI 与脚本免冷启动。*

**什么时候用 CLI 不用 TUI**：CI 里跑 lint / 单测、定时批量改文件、脚本批量对多会话提问——这些 `opencode run` 一把梭；要当「服务」长期挂后台供别的程序调，用 `serve` + 客户端。**我推荐**：写自动化优先连已经在跑的 server，比每次起整套 server 省心——V2 里就是 `OpenCode.make({ baseUrl })` 指向它的地址。

### `opencode reload`：热重载配置

```bash
opencode reload
```

不重启服务器就重载配置；正在跑的会话到下一个步骤边界时换上新的服务。

## 四、`opencode api`：不写代码也能调服务器

```bash
opencode api GET /api/session                                    # HTTP 方法 + 路径
opencode api session.list --param limit=10                       # operation ID + query 参数
opencode api session.create --data '{"title": "New session"}'    # JSON body
opencode api GET /api/session -H "accept: application/json"      # 请求头
```

两种寻址方式：HTTP 方法加路径，或直接写 operation ID（命名规则是「资源.操作」，如 `session.list`）。shell 脚本里调一两个接口，用它比引 SDK 快；完整标志看 `opencode api --help`。

## 五、ACP：给编辑器当后端

`opencode acp` 把 OpenCode 跑成一个 Agent Client Protocol agent，供 ACP 客户端使用（官方举的例子是 Zed）：

```json
// ~/.config/zed/settings.json
{
  "agent_servers": {
    "OpenCode": {
      "command": "opencode",
      "args": ["acp"]
    }
  }
}
```

其它 ACP 客户端用同样的命令和 `acp` 参数，只是配置文件和字段名可能不同。图形客户端找不到 `opencode` 时，把 `command` 换成 `which opencode` 打印的绝对路径。

### 传输与进程模型

- 客户端把 `opencode acp` 当子进程启动，两边通过 stdin / stdout 交换换行分隔的 JSON-RPC 消息，ACP 协议版本 1。
- `opencode acp` 为自己启动一个**私有** OpenCode 服务器：不连共享的后台服务，也不为 ACP 开网络端口。
- 一个进程可以服务多个 ACP 会话；客户端关掉 stdin 它就退出。

### 认证

OpenCode 用它已有的 provider 凭据，所以先在终端登录：

```bash
opencode auth login
```

它只提供一个认证方法 `opencode-login`，`authenticate` 请求只接受这个方法、不收集凭据。prompt 因为 provider 需要认证而失败时，OpenCode 返回 ACP 的 `auth_required` 错误。

| 客户端声明的能力 | OpenCode 的行为 |
|---|---|
| 没有终端认证能力 | `opencode-login` 是 agent 认证方法 |
| `clientCapabilities.auth.terminal` 为 `true` | 变成终端认证方法，`args` 是 `["--login"]`。客户端**不要**把它发给 `authenticate`，而是在启动命令后加 `--login`（`opencode acp --login`）并放在终端里跑。OpenCode 执行 `opencode auth login` 流程后退出，退出码 0 表示登录成功，客户端重连并重新发 `initialize` |
| `clientCapabilities._meta["terminal-auth"]` 为 `true` | 认证方法里带上登录命令：`{ "command": "opencode", "args": ["auth", "login"], "label": "OpenCode Login" }` |

### 排障

直接在终端里跑 `opencode acp` 会看起来卡死——它在等 stdin 上的 ACP 消息。要从 ACP 客户端启动它。

客户端报「进程已退出」或「写出了非法协议输出」：在客户端参数里把 `--print-logs` 放在 `acp` **前面**。OpenCode 会把 ACP 日志和私有服务器日志写到 stderr，stdout 只走 ACP 消息。

```bash
opencode --print-logs acp
```

### 协议要点（写给 ACP 客户端作者）

**agent 能力**（`initialize` 响应里）：

```json
{
  "loadSession": true,
  "mcpCapabilities": { "http": true, "sse": false },
  "promptCapabilities": { "embeddedContext": true, "image": true },
  "sessionCapabilities": {
    "additionalDirectories": {},
    "close": {},
    "delete": {},
    "fork": {},
    "list": {},
    "resume": {}
  }
}
```

**OpenCode 会读的客户端能力**：

| 能力 | 效果 |
|---|---|
| `auth.terminal` 为 `true` | 认证方法是终端认证方法 |
| `elicitation.form` | 问题以表单形式提问 |
| `session.compaction` | 用 ACP 的更新上报压缩 |
| `_meta["terminal-auth"]` 为 `true` | 认证方法里带登录命令 |

**会话**：

- 客户端建会话时给 `cwd`，OpenCode 用那个目录的配置（模型、agent、命令、skill、指令、插件、MCP 服务器）。
- `cwd` 必须是绝对路径；相对路径按 invalid params 错误拒绝。
- `session/load` 重放已保存的消息；`session/resume`、`session/fork` 不重放。
- load / resume / fork 必须传该会话自己的目录作为 `cwd`，否则拒绝。
- `session/list` 每页最多 100 个，接受 `cwd` 过滤和 `cursor`。
- `session/close` 中断进行中的工作，把会话从 ACP 进程上摘掉；已保存的会话保留。
- `session/delete` 先像 `session/cancel` 一样结束活动 prompt，再删会话；删不存在的会话也算成功。
- 一个会话同时只跑一个 prompt，第二个 `session/prompt` 报错。

**取消**：`session/cancel` 以 `stopReason: "cancelled"` 结束活动 prompt；对该请求发 `$/cancel_request` 效果相同。待处理的权限请求被拒绝；取消后没跑完的工具调用记为 `failed`。

**额外目录**：客户端可以在 `session/new`、`session/load`、`session/resume`、`session/fork` 上传 `additionalDirectories`：

```json
{ "cwd": "/work/app", "additionalDirectories": ["/work/shared"], "mcpServers": [] }
```

- 每项必须是绝对路径，不含 `*` 或 `?`。
- 这些根目录内的外部目录访问被放行；read、edit、shell 的权限规则照常生效。
- 每次请求的列表替换会话之前的列表。
- 授权存在会话上，别的 OpenCode 客户端用这个会话时同样生效；子会话创建时复制一份。`session/list` 会在 `additionalDirectories` 里返回每个会话存着的列表。

**配置项**（`session/new`、`load`、`resume`、`fork` 的响应里）：

| ID | 类别 | 取值 |
|---|---|---|
| `model` | `model` | 启用的模型，写作 `provider/model`；带 `/variant` 后缀还同时设定 effort |
| `effort` | `thought_level` | 模型的各个 variant 和 `default`；只有带 variant 的模型才有 |
| `mode` | `mode` | 可见的主 agent |

`session/set_config_option` 接受字符串值；`session/set_mode` 也会设置 agent。可用的模型或 agent 变了、或别的客户端改了会话的模型 / agent，OpenCode 会发 `config_option_update`。

```json
{ "sessionId": "ses_123", "configId": "model", "value": "anthropic/claude-sonnet-5-5" }
```

**prompt 内容块**：

| 内容块 | OpenCode 的处理 |
|---|---|
| `text` | 发给模型 |
| `text`，audience 只有 `assistant` | 作为单独的上下文发给模型，放在用户消息之外 |
| `text`，audience 只有 `user` | 不进模型输入 |
| `image` 带 `data` | 附到 prompt |
| `image` 只有 `uri` | 当作资源链接处理 |
| `resource` 带 `text` | 把文本内联在资源的路径或 URI 之后 |
| `resource` 带 `blob` | 有 `mimeType` 就附上，否则丢弃 |
| `resource_link` 指向 `file://` | 附上文件；文件不存在或不可读，改发 Markdown 链接 |
| `resource_link` 指向带 `path` 查询的 `zed://` | 附上 `path` 处的文件 |
| `resource_link` 指向其它 URI | 发 Markdown 链接，如 `[spec](https://example.com/spec.md)` |

audience 来自内容块的 `annotations`；既没有 `data` 也没有 `uri` 的 `image` 块被拒绝；audio 块被忽略。

**命令**：会话建立后 OpenCode 发 `available_commands_update`，带该目录的命令和内置的 `compact`。prompt 以 `/` 加某个可用命令名开头，就执行该命令、其余文本当参数；其它以 `/` 开头的文本当普通 prompt。`/compact` 触发压缩。

**MCP 服务器**：客户端可以在建会话 / 恢复 / 分叉时传 stdio 和 HTTP 的 MCP 服务器。OpenCode 把它们加到该会话目录上，存活到 `opencode acp` 进程结束，所以同目录的其它会话也能用。HTTP 头原样透传，不对这些服务器用 OAuth；不广告 MCP over SSE，也不支持 MCP over ACP。与已配置的服务器同名时，客户端的替换该目录里配置的那个；`integration.use` 的 policy 规则仍然生效。

**权限**：权限请求给三个选项——`once`（`allow_once`）、`always`（`allow_always`）、`reject`（`reject_once`）。请求涉及改文件时，能构建预览的话会带上 `diff` 内容。

**提问**：客户端声明了 `elicitation.form`，问题就用 `elicitation/create` 的表单模式，请求里带上 `toolCallId`。OpenCode 从不发可能收集到密钥的表单；用户拒绝或取消表单，问题就取消；问题展示不出来，就取消问题并让模型在没答案的情况下继续。

**压缩**：客户端声明 `session.compaction`，OpenCode 用 `compaction_update` 和 `compaction_summary_chunk` 上报（对应的 ACP 扩展还在 Preview）；其它客户端收到的是下表里的 `opencode/compaction` 标记，子会话的压缩一律用标记。

**用量**：prompt 响应里带 `usage`——本会话这次 prompt 的模型调用汇总，不含子会话（对应的 ACP 扩展还是草案）。响应之前还可能发 `usage_update`，仅当这次用了 token 且 OpenCode 知道模型的上下文大小时才发；`cost` 是会话累计成本，单位美元。

**OpenCode 加在 `_meta` 里的键**：

| 键 | 出现在 | 字段 |
|---|---|---|
| `opencode/child-session` | 子会话的更新（发在 prompt 所在会话上的 `session/update`） | `id` 子会话 ID；`parentID` 父会话 ID；`depth` 层级，prompt 所在会话的直接子会话为 1；`title` 子会话标题，没有就省略 |
| `opencode/retry` | `session_info_update` | `attempt` 第几次重试；`nextRetryAt` 下次尝试的时间（ISO 8601）；`error` 含 `type`、`message`，provider 给了的话还有 `status`、`response.body`。重试开始时该键为 `null`；收到 prompt 响应就该清掉重试状态 |
| `opencode/compaction` | `session_info_update` | `status`：`started` / `completed` / `failed`（被取消的压缩算 `failed`）；`messageId` 把一次压缩的起止配成对，当不透明键用；`reason`：`auto` / `manual`；`error`：`failed` 时出现，形状同重试的 `error` |

子会话的工具调用 ID 带 `<childSessionId>:` 前缀；子会话有标题的话，工具调用标题也带它。子会话的权限请求在 `toolCall._meta` 上带同一个键。prompt 结束后不再发子会话更新，但子会话的权限请求和问题仍会到达客户端。压缩标记不含摘要；自动压缩可能失败而没有 `started` 标记。加载会话时，每一次已完成或失败的压缩会各重放成一条更新 / 标记。

## 六、Client（JavaScript）：`@opencode/client`

`@opencode/client` 是 OpenCode HTTP API 的 TypeScript 客户端——应用通过网络连 OpenCode 服务器时用它。原生类型和方法与 API 参考从同一份契约生成；插件 RPC 的类型来自 import 进来的 RPC 定义。

```sh
bun add @opencode/client
```

### 建客户端、发 prompt

```ts
import { OpenCode } from "@opencode/client"

const client = OpenCode.make({
  baseUrl: "http://localhost:4096",
})

const session = await client.session.create({
  location: { directory: "/workspace" },
})

await client.session.prompt({
  sessionID: session.id,
  text: "Review the current changes",
})
```

方法按 API 资源分组：`client.session.*`、`client.server.*`、`client.event.*`。

### 请求头、超时

```ts
const client = OpenCode.make({
  baseUrl: "https://opencode.example.com",
  headers: {
    authorization: `Bearer ${process.env.OPENCODE_TOKEN}`,
  },
})

await client.session.list(undefined, {
  signal: AbortSignal.timeout(10_000),
})
```

- 默认的认证头或应用头通过 `headers` 传给 `OpenCode.make`；也可以换一个自定义的 `fetch` 实现。
- 每个操作的最后一个参数是请求选项：`AbortSignal` 或单次请求的头。
- 例外是事件订阅：只接受订阅者本地的取消，用的是基础客户端的头。

### 订阅事件

```ts
for await (const event of client.event.subscribe()) {
  console.log(event.type)
}
```

流式端点返回异步可迭代对象。机制上有四条要知道：

- **连接是懒的、共享的**：每个客户端的原生订阅和 RPC 订阅共用一条事件连接；建客户端、拿 handle、建可迭代对象都不开连接，开始消费才开。
- **只影响自己**：中断迭代或 abort 某个订阅者，只结束那个迭代器；最后一个订阅者离开才关连接。
- **只有实时，没有重放**：订阅不重放、不自动重连。源一出错，当前订阅全部结束，恢复之后要重新订阅。晚来的订阅者收到的是当前的 `server.connected` 标记，不是之前的业务事件。
- **慢消费者要自己缓冲**：共享的源会等所有活动订阅者接收每一条事件，再做慢活之前先攒进缓冲区。

只收部分事件类型用 `types`，过滤在客户端内部的共享连接上做：

```ts
for await (const event of client.event.subscribe({ types: ["config.updated"] })) {
  // event.type 是 "config.updated" | "server.connected"
}
```

`server.connected` 永远会送到，被过滤的订阅者也知道什么时候该重新同步。

### 插件 RPC

```ts
import { OpenCode } from "@opencode/client"
import { Acme } from "opencode-acme-plugin/rpc"

const acme = client.rpc(Acme)
const result = await acme.search(
  { query: "hello" },
  { location: { directory: "/workspace" }, signal: AbortSignal.timeout(10_000) },
)

const unsubscribe = acme.events.on("updated", (event) => {
  console.log(event.type, event.location.directory, event.data.text)
})
```

- 第二个可选参数放 `location`、`signal`、`headers`，与插件定义的输入分开。省略 `location` 时按原生请求的默认值走：先是基础 location 头，再是服务器的工作目录；构造子客户端时不选任何 location。
- Promise 客户端接受 Standard Schema 或普通 JSON Schema 定义，但**不在本地跑 schema 解析**——服务器返回的是已解析、已转换的输出。Effect Schema 定义必须用 Effect 客户端。
- 声明的方法错误像其它 Promise 端点的错误一样 reject，catch 到的错误没有类型。
- RPC 订阅用本地名字，收到该 RPC 在**所有** location 上的事件，要自己看 `event.location` 过滤；同样不重放。`events.on` 是同一数据源上的便捷封装，返回取消订阅函数，异步回调按顺序 await；回调或数据源出错会记日志并结束该监听器。
- **import 定义不等于注册**：服务器端的插件必须已配置并实现了这个 RPC。任何 HTTP 客户端也能直接调通用路由 `POST /api/rpc/{rpcID}/{method}`，body 是 `{ "input": ... }`，返回 `{ "output": ... }`；省略的 input / output 字段表示没有值。

### 复用本机后台服务

主入口兼容浏览器，不含本地进程管理。Node 应用里从 `@opencode/client/service` 引入：

| 方法 | 作用 |
|---|---|
| `Service.discover()` | 返回一个健康的已注册端点，不启动进程 |
| `Service.ensure()` | 返回一个兼容的服务，需要时启动一个 |
| `Service.stop()` | 停掉那个确切的已注册服务实例 |
| `Service.headers(endpoint)` | 生成客户端要用的认证头 |

```ts
import { OpenCode } from "@opencode/client"
import { Service } from "@opencode/client/service"

const endpoint = await Service.ensure()
const client = OpenCode.make({
  baseUrl: endpoint.url,
  headers: Service.headers(endpoint),
})

const info = await client.server.info()
```

`Service.ensure()` 接受可选的注册文件、版本、服务命令和 `onStart` 回调；`version` 可以是精确值，也可以是兼容性判断函数：

```ts
const endpoint = await Service.ensure({
  file: "/var/run/opencode/service.json",
  version: (version) => version.startsWith("2."),
  command: ["opencode", "serve", "--service"],
  onStart(reason, previousVersion) {
    console.log(reason, previousVersion)
  },
})
```

都省略，就是标准的注册路径和 `opencode serve --service` 命令。

## 七、SDK 总览：把 OpenCode 嵌进你的进程（`@opencode/sdk`）

`@opencode/client` 是**连**服务器；`@opencode/sdk` 是在你的进程**里**跑一个 OpenCode 宿主。V2 文档给了两个 profile：

| 包 | 场景 | 依赖 |
|---|---|---|
| `@opencode/client` | 连已有的 OpenCode 服务器，浏览器和 Node 都能用 | 无 |
| `@opencode/client/service` | Node 里复用 / 拉起本机后台服务 | Node |
| `@opencode/sdk/workerd` | Cloudflare Durable Object 内 | 对象的 SQLite 存储 |
| `@opencode/sdk/effect` | Effect 应用里嵌入 | Effect |

```sh
bun add @opencode/sdk
```

### Cloudflare：`@opencode/sdk/workerd`

在 Durable Object 里用这个 profile：存储用对象的 SQLite，持久化事件以便被驱逐后恢复，并替换掉不可用的本地文件系统和进程服务。**一个 Durable Object 实例的生命周期内只持有一个宿主**，不要每个请求建一个。

```ts
import { OpenCodeWorkerd } from "@opencode/sdk/workerd"
import myPlugin from "./my-plugin"

export class OpenCodeDO {
  private readonly opencode: Promise<OpenCodeWorkerd.Interface>

  constructor(state: DurableObjectState) {
    this.opencode = state.blockConcurrencyWhile(() =>
      OpenCodeWorkerd.create({
        storage: state.storage,
        config: { default_agent: "build" },
        plugins: [myPlugin],
      }),
    )
  }

  async fetch() {
    const opencode = await this.opencode
    return Response.json(await opencode.server.info())
  }
}
```

- `blockConcurrencyWhile` 在宿主就绪前挡住所有 Durable Object 事件，初始化失败时重置对象；留下来的 Promise 让请求处理器在启动后直接拿到同一个宿主。
- Wrangler 通过 `workerd` 包条件选到 OpenCode 的 Workerd-safe 实现。配置里要开兼容标志：

```jsonc
// wrangler.jsonc
{
  "compatibility_flags": ["nodejs_compat"]
}
```

- Cloudflare 可能不跑清理就把 Durable Object 驱逐掉，所以正确性不能依赖 `close()` 被调用。

**出站请求**：传 `fetch`，把 OpenCode 的出站 HTTP（OpenCode Console 配置、模型请求、web fetch 与搜索、well-known 配置、远程 MCP 服务器）路由到自定义处理器，比如 Service Binding。Code Mode 里的 agent 代码继续用 `globalThis.fetch`。

```ts
OpenCodeWorkerd.create({
  storage: state.storage,
  fetch: (input, init) => {
    const request = new Request(input, init)
    return new URL(request.url).hostname === "console.example.com" ? env.CONSOLE.fetch(request) : fetch(request)
  },
})
```

**定制**：把随 Worker 打包的插件注册进去，改 agent、模型、工具等行为：

```ts
import { Plugin } from "@opencode/plugin"
import { OpenCodeWorkerd } from "@opencode/sdk/workerd"

const plugin = Plugin.define({
  id: "customize-agent",
  async setup(ctx) {
    await ctx.agent.transform((agents) => {
      agents.update("build", (agent) => {
        agent.description = "Builds features and fixes bugs for our team"
      })
    })
  },
})

await OpenCodeWorkerd.create({
  storage: state.storage,
  config: { default_agent: "build" },
  plugins: [plugin],
})
```

### Effect：`@opencode/sdk/effect`

Effect 原生的嵌入式 SDK：操作返回带类型的 Effect 和 Stream，关闭所属的 Scope 会释放 router、Location 服务、fiber 和插件注册。

```sh
bun add @opencode/sdk effect@4.0.1
```

宿主在 `Effect.scoped` 里创建，然后用生成的 API 组或 `sessions` 别名：

```ts
import { AbsolutePath, Location, OpenCode } from "@opencode/sdk/effect"
import { Effect } from "effect"

const program = Effect.scoped(
  Effect.gen(function* () {
    const opencode = yield* OpenCode.create()
    const session = yield* opencode.sessions.create({
      location: Location.Ref.make({ directory: AbsolutePath.make("/workspace") }),
    })
    yield* opencode.sessions.prompt({
      sessionID: session.id,
      text: "Review the current changes",
    })
    return session
  }),
)

const session = await Effect.runPromise(program)
```

嵌入式宿主与 `@opencode/client/effect` 用同一套 schema 值、声明的错误、请求选项和 Stream：

```ts
const info = yield* opencode.server.info()
const sessions = yield* opencode.sessions.list()
```

流式端点返回 Effect `Stream`；要在后台跑的消费者，在宿主 Scope 里 fork：

```ts
import { Effect, Stream } from "effect"

yield* opencode.events.subscribe().pipe(
  Stream.runForEach((event) => Effect.logInfo("OpenCode event", { type: event.type })),
  Effect.forkScoped,
)
```

Effect 插件的写法是 `effect: (ctx) => Effect.gen(...)`，注册用 `opencode.plugin(plugin)`：

```ts
import { Plugin } from "@opencode/plugin/effect"
import { Effect } from "effect"

const plugin = Plugin.define({
  id: "customize-agent",
  effect: (ctx) =>
    Effect.gen(function* () {
      const agent = ctx.agent
      yield* agent.transform((agents) => {
        agents.update("build", (agent) => {
          agent.description = "Builds features and fixes bugs for our team"
        })
      })
    }),
})

yield* opencode.plugin(plugin)
```

要把嵌入式宿主当应用服务，用 `OpenCode.layer()`：

```ts
import { OpenCode } from "@opencode/sdk/effect"
import { Effect } from "effect"

const program = Effect.gen(function* () {
  const opencode = yield* OpenCode.Service
  return yield* opencode.server.info()
})

const health = await Effect.runPromise(program.pipe(Effect.provide(OpenCode.layer())))
```

插件的 hook、transform、工具和完整上下文见 [10-Plugin](./10-Plugin.md)。

### V1 写法留档（别在 V2 上照抄）

本文上一版基于 `@opencode-ai/sdk`：`createOpencode()`（服务器 + 客户端一体，地址在 `opencode.server.url`，用完 `opencode.server.close()`）、`createOpencodeClient({ baseUrl })`（只连已有的 server）、`session.prompt` 的 `format: { type: "json_schema", schema }` 结构化输出，以及 `global` / `app` / `project` / `path` / `config` / `session` / `find` / `file` / `tui` / `auth` / `event` 这组命名空间。当时的经验是：结构化输出内部走 `StructuredOutput` 工具校验，失败会重试（`retryCount` 默认 2）再返回 JSON，结果取 `result.data.info.structured_output`；schema 写得越严（用 `required`、给字段写描述），一次通过的几率越高。

官方把「服务器 API 与客户端换新契约」列为 V2 的不兼容变更，这组接口在 V2 服务器上不能假定可用：`find`、`tui`、`global`、`app`、`path`、`auth` 在第八节的 API 分组里已没有同名项，`session.init`（分析项目生成 `AGENTS.md`）、`share`、`summarize` 这些方法本次核对的资料里也没有出现。结构化输出在 V2 里的字段写法同样未覆盖，以官方 API 文档为准。

## 八、API 总览

官方的定位是「实验性的 HttpApi 面，覆盖选定实例路由」，参考文档收录 **178 个操作、527 个 schema**，来自 OpenAPI 3.1.0 文档。按资源分组：

| 分组 | 分组 | 分组 |
|---|---|---|
| Server | Location | Agent |
| Plugin | Session | Model |
| Generate | Voice | Provider |
| Integration | MCP | Credential |
| Project | Form | Permission |
| Filesystem | Command | Skill |
| RPC | Event | PTY |
| Persistent PTY | Experimental | Shell |
| Reference | Worktree | VCS |
| Debug | Migration | Web search |
| Usage | Config | |

operation ID 的规则是「资源.操作」，`opencode api` 和 `@opencode/client` 用的是同一套。本次核对资料里出现的路由：

| 方法 + 路径 | operation ID | 作用 |
|---|---|---|
| `GET /api/info` | `server.info` | 服务器身份、连接 URL、路径、就绪状态 |
| `POST /api/pair` | `server.pair` | 创建短期、一次性的配对码，拼成 `/auth/connect/:code` 配对链接 |
| `GET /auth/connect/{code}` | `server.connect` | 兑换配对码：浏览器拿到 session cookie 并跳转到 Web App；接受 JSON 的请求拿到一个当密码用的 session token |
| `GET /api/location` | `location.get` | 解析请求的 location 或服务器的默认 location |
| `POST /api/location/reload` | `location.reload` | 关停并重建所有已加载的 location；待处理的权限和表单被取消，运行中的会话在下一个步骤边界换上新服务；发出 `location.shutdown` 供客户端恢复，所有替换构建完成后才响应 |
| `GET /api/agent` | `agent.list` | 当前注册的 agent |
| `GET /api/agent/{agentID}` | `agent.get` | 单个 agent |
| `GET /api/plugin` | `plugin.list` | 已启用的服务器插件及其状态 |
| `GET /api/plugin/gui` | `plugin.gui` | 读插件的 `./gui-experimental` 预构建 CommonJS 包 |
| `POST /api/plugin/check` | `plugin.check` | 检查一个或全部包插件的更新 |
| `POST /api/plugin/update` | `plugin.update` | 并发更新包插件并通知活动 location 重载；全部完成才响应，任一失败则失败 |
| `GET /api/session` | `session.list` | 按请求的顺序列会话，跨页保持顺序，用 `cursor.next` / `cursor.previous` 翻页 |
| `POST /api/session` | `session.create` | 在请求的 location 建会话；带 `parentID` 则在其父会话的 location 上建一个关联的子会话 |
| `GET /api/experimental/session/stats` | `experimental.session.stats` | 按时间范围汇总本地会话活动、用量和工具可靠性 |

`session.list` 的 query 参数：`limit`、`order`（`asc` / `desc`）、`search`、`parentID`、`archived`（`true` / `false`）、`directory`、`project`、`subpath`、`cursor`。

常见的状态码：`400` `InvalidRequestError`、`401` `UnauthorizedError`、`503` `ServiceUnavailableError`；资源不存在是 `404`，如 `LocationNotFoundError`、`AgentNotFoundError`、`PluginNotFoundError`、`SessionNotFoundError`；`session.list` 的游标无效返回 `400` `InvalidCursorError`。其余操作见官方 API 参考，站内梳理见 [20-Server与API](./20-Server与API.md)。

## 九、决策指引：我该用哪一个

| 需求 | 用 | 别用 |
|---|---|---|
| CI 里跑一次审查 / 修复 | `opencode run --standalone` | 为此常驻一个 `serve` |
| 本机日常 TUI，偶尔开 Web | 共享的后台服务 + `opencode pair` | 自己管端口 |
| 远程主机常驻，供多个客户端连 | `opencode serve`（前台）+ `opencode --server <url>` | 依赖共享后台服务（它是本机的） |
| 服务器在远端，只听 localhost | `ssh -L` 转发端口 | 直接把 hostname 改成 `0.0.0.0` |
| 从公网随处访问 | `opencode pair --remote` | 没弄清暴露面就改 hostname |
| shell 里调一两个接口 | `opencode api` | 引 SDK |
| Node / 浏览器程序连服务器 | `@opencode/client` | 自己拼 HTTP |
| Node 里复用本机后台服务 | `Service.ensure()` | 手动找端口和密码 |
| 编辑器里用 | `opencode acp` | `serve` + 自己写编辑器插件 |
| Cloudflare Worker 里跑 | `@opencode/sdk/workerd` | 依赖本地文件系统 / 进程的写法 |
| Effect 应用里嵌入 | `@opencode/sdk/effect` | 用 Promise 客户端跑 Effect Schema |

## 十、踩坑

| 症状 | 原因 | 解法 |
|---|---|---|
| CI 里 provider 报没凭据 | 没加 `--standalone`，API key 没被私有服务器拿到 | `opencode run --standalone ...`，key 放 secret |
| `opencode service set` 之后新设置不生效 | 改设置会停掉后台服务器 | 再跑 `opencode service start` |
| 配对链接打不开 | 链接只能用一次、5 分钟过期；服务器默认只听 localhost | 重新 `opencode pair`；远端先 `ssh -L` 转发端口，再在本地打开 |
| 改了服务器密码后被登出 | 改密码会让所有会话失效 | 重新配对 |
| 无终端的脚本里 `opencode pair --remote` 失败 | 首次开远程访问要确认，没有交互终端就直接失败 | 加 `--yes` |
| `opencode acp` 直接在终端里跑像卡死 | 它在等 stdin 上的 ACP 消息 | 从 ACP 客户端启动 |
| ACP 客户端报进程退出或非法协议输出 | 日志混进了 stdout | `opencode --print-logs acp`：日志走 stderr，stdout 只走 ACP 消息 |
| ACP 里 prompt 报 `auth_required` | provider 需要登录 | 先在终端 `opencode auth login`；支持终端认证的客户端用 `opencode acp --login` |
| 图形 ACP 客户端启动不了 OpenCode | 找不到 `opencode` 可执行文件 | `command` 写 `which opencode` 打印的绝对路径 |
| 事件订阅收不到断线期间的事件，也不重连 | 订阅只有实时，无重放、无自动重连 | 恢复后重新订阅；靠 `server.connected` 判断该重新同步 |
| 一个消费者一慢，别的订阅者也被拖住 | 共享源等所有活动订阅者接收每一条事件 | 先缓冲，再做慢活 |
| 调插件 RPC 报找不到 | 只 import 了定义，服务器端没配置、没实现该 RPC | 配置并实现服务器插件 |
| Effect Schema 定义的 RPC 用 Promise 客户端调不通 | Promise 客户端不在本地跑 schema 解析，不认 Effect Schema | 换 Effect 客户端，或改用 Standard Schema / 普通 JSON Schema |
| V1 的 `@opencode-ai/sdk` 脚本连 V2 服务器出错 | 服务器 API 与客户端换新契约 | 迁到 `@opencode/client` |
| Durable Object 里初始化竞态、内存持续上涨 | 每个请求建一个宿主；没在 `blockConcurrencyWhile` 里创建 | 一个实例只持有一个宿主，在构造函数里创建 |
| Worker 里依赖本地文件或进程的功能不可用 | Workerd 没有本地文件系统和进程服务 | 用 profile 提供的 SQLite 存储；出站请求用 `fetch` 路由 |

## 参考来源

- [CLI commands](https://opencode.ai/docs/cli) · 2026-11-24
- [Web](https://opencode.ai/docs/cli/web) · 2026-11-24
- [ACP](https://opencode.ai/docs/cli/acp) · 2026-11-24
- [JavaScript](https://opencode.ai/docs/build/client) · 2026-11-24
- [Cloudflare](https://opencode.ai/docs/build/sdk/cloudflare) · 2026-11-24
- [Effect SDK](https://opencode.ai/docs/build/sdk/effect) · 2026-11-24
- [API](https://opencode.ai/docs/api) · 2026-11-24

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
