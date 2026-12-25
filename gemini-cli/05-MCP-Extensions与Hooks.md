# MCP、Extensions 与 Hooks：给 Gemini CLI 接上外部工具、打包分发、在 Agent 循环里插钩子

> 对照 [geminicli.com/docs](https://geminicli.com/docs) 与官方仓库 google-gemini/gemini-cli 核实，核实日期 **2026-11-24**；版本以官方为准。

本章讲三条扩展路线。MCP 让模型「多一只手」：查数据库、调内部 API、把活儿派给别的 Agent。Extensions 负责「打包」：把 MCP server、命令、上下文文件、Skills、Hooks、主题装进一个目录，一条命令装给全组。Hooks 负责「插手」：在 Agent 循环的固定节点上跑你的脚本，校验参数、拦截危险操作、改写请求。

谁触发谁：MCP server 和 Skills 由模型触发，自定义命令由用户触发，`GEMINI.md` 由 CLI 提供给模型，Hooks 由 CLI 触发。安装与配置见 [配置、沙箱与企业管控](./03-配置沙箱与企业管控.md)，Skills 与命令见 [Skills 与自定义命令](./04-Skills与自定义命令.md)。

## 1. MCP：让模型多一只手

MCP server 是一个应用，通过 Model Context Protocol 向 Gemini CLI 暴露工具和资源，在模型与你的本地环境或其它服务之间当桥梁。模型由此能发现工具、执行工具、读取资源。

### 1.1 底层怎么运转

集成代码在核心包的 `packages/core/src/tools/` 下，分两层。发现层在 `mcp-client.ts`，入口是 `discoverMcpTools()`，启动时依次做六件事：

1. 遍历 `settings.json` 里 `mcpServers` 配好的 server
2. 按传输方式建连（Stdio、SSE、Streamable HTTP）
3. 用 MCP 协议拉取每个 server 的工具定义
4. 清洗并校验工具 schema，保证与 Gemini API 兼容
5. 注册进全局工具注册表，重名冲突在这一步处理
6. server 暴露了资源的话，一并拉取并注册

执行层在 `mcp-tool.ts`。每个发现的工具被包成一个 `DiscoveredMCPTool` 实例：按 trust 设置决定要不要确认，带参数调用 server，加工响应，维护连接状态与超时。

### 1.2 三种传输方式

| 传输方式 | 怎么通信 | 配置字段 |
| --- | --- | --- |
| Stdio | Gemini CLI 拉起子进程，走 stdin / stdout，最常见 | `command`，配合 `args`、`cwd`、`env` |
| SSE | 连到远程的 Server-Sent Events 端点 | `url`，如 `http://localhost:8080/sse`；可加 `headers` |
| Streamable HTTP | 连到远程的 HTTP 流式端点 | `httpUrl`；可加 `headers` |

### 1.3 配置放在哪：位置与作用域

| 位置 | 写在哪 | 适合放什么 | 要点 |
| --- | --- | --- | --- |
| 用户级 | `~/.gemini/settings.json` 的 `mcpServers` | 个人常用的 server | 跟着账号走 |
| 项目级 | 项目里的 `.gemini/settings.json` | 团队共用的 server | 跟着仓库走 |
| `mcp_config.json` | 所在目录资料没给，以官方为准 | 官方说明用于「标准 MCP 客户端或远程 skills」 | 结构同样是 `mcpServers` 对象 |
| Extension 清单 | `gemini-extension.json` 的 `mcpServers` | 随扩展分发的 server | 见下方三条限制 |

扩展里带 server 有三条限制：

- 与 `settings.json` 里的 server 同名时，以 `settings.json` 为准
- 除 `trust` 外的配置项都支持
- 引用扩展目录内的文件用 `${extensionPath}`，别写死绝对路径

用户级和项目级重名时谁覆盖谁，资料没写。同名 server 只放一处。

### 1.4 `mcpServers` 字段全表

结构是「server 名 → 配置对象」，完整示例见 1.6。

| 字段 | 类型 | 默认值 | 取值 | 何时用 |
| --- | --- | --- | --- | --- |
| `command` | string | 无 | 可执行文件路径 | Stdio 传输，三选一必填 |
| `url` | string | 无 | SSE 端点地址 | SSE 传输，三选一必填 |
| `httpUrl` | string | 无 | HTTP 流式端点地址 | Streamable HTTP 传输，三选一必填 |
| `args` | string[] | 无 | 命令行参数 | Stdio。可执行文件和参数分开写 |
| `headers` | object | 无 | 自定义 HTTP 头 | 配合 `url` 或 `httpUrl` |
| `env` | object | 无 | 支持 `$VAR`、`${VAR}`，Windows 另支持 `%VAR%` | 给 server 传变量时必须显式写在这里 |
| `cwd` | string | 无 | 工作目录 | Stdio server 依赖相对路径时 |
| `timeout` | number | 600000 | 毫秒，即 10 分钟 | 响应快的 server 调小 |
| `trust` | boolean | `false` | `true` 或 `false` | `true` 时跳过该 server 全部工具调用的确认 |
| `includeTools` | string[] | 无（全部启用） | 工具名数组 | 白名单，只放行列出的工具 |
| `excludeTools` | string[] | 无 | 工具名数组 | 黑名单。与 `includeTools` 同时命中，排除优先 |
| `targetAudience` | string | 无 | IAP 应用的 OAuth Client ID | 配合 `authProviderType: 'service_account_impersonation'` |
| `targetServiceAccount` | string | 无 | 要模拟的 Google Cloud 服务账号邮箱 | 同上。`authProviderType` 其余取值以官方为准 |

### 1.5 全局开关：`mcp` 对象

`settings.json` 顶层的 `mcp` 对象管全部 server。`mcp.serverCommand`（string）是启动 server 的全局命令；`mcp.allowed`（string[]）一旦设置，只连接名单内的 server；`mcp.excluded`（string[]）里的不连接。它俩管「整台 server 连不连」，`includeTools` / `excludeTools` 管「连上之后哪些工具给模型」。

### 1.6 可跑的 demo：接上 GitHub MCP server

前置条件：本机有 Docker；有一个 fine-grained Personal Access Token，给 Metadata 和 Contents 读权限，给 Issues 和 Pull Requests 读写权限。

先 `export GITHUB_PERSONAL_ACCESS_TOKEN="github_pat_..."`，再打开 `~/.gemini/settings.json`（或项目里的 `.gemini/settings.json`），加上：

```json
{
  "mcpServers": {
    "github": {
      "command": "docker",
      "args": ["run", "-i", "--rm", "-e", "GITHUB_PERSONAL_ACCESS_TOKEN", "ghcr.io/github/github-mcp-server:latest"],
      "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_PERSONAL_ACCESS_TOKEN}" }
    }
  }
}
```

`env` 把本机环境变量映射进容器，密钥不落在配置文件里。重启 Gemini CLI 验证：

```text
/mcp list
✓ github: docker ... - Connected
```

连上后不用学新命令，直接说「List the open PRs in the google/gemini-cli repository.」，模型会去调 `mcp_github_list_pull_requests`。记住这个命名规律 `mcp_<server_name>_<tool_name>`，写 Hooks matcher 时要用。

### 1.7 环境变量：展开与脱敏

**展开。** `env` 里的值会自动展开环境变量：`$VARIABLE_NAME` 或 `${VARIABLE_NAME}` 全平台可用，`%VARIABLE_NAME%` 只在 Windows 上可用。变量不存在时得到空字符串，不报错。

**脱敏。** 拉起 server 进程前，Gemini CLI 会清洗环境，从宿主继承的这些变量默认被抹掉：

- 核心密钥：`GEMINI_API_KEY`、`GOOGLE_API_KEY` 等
- 名字命中 `*TOKEN*`、`*SECRET*`、`*PASSWORD*`、`*KEY*`、`*AUTH*`、`*CREDENTIAL*` 的变量
- 证书和私钥类变量

想传哪个，就在该 server 的 `env` 里显式写哪个，显式声明的不走脱敏。所以密钥写同名映射，运行时再取宿主环境的值：`"GITHUB_PERSONAL_ACCESS_TOKEN": "$GITHUB_PERSONAL_ACCESS_TOKEN"`。这个变量名带 `TOKEN`，不显式声明就会被抹掉，server 起来了却认证失败。

### 1.8 `trust` 与超时

`trust: true` 表示「这台 server 的所有工具调用都不再确认」，按 server 生效，不分工具。默认 `false`，扩展清单里不支持。要细到单个工具，用 `includeTools` / `excludeTools` 或策略引擎。我的习惯：只给只读的、或出了事可逆的 server 开。

`timeout` 是请求超时，单位毫秒，默认 600000，也就是 10 分钟。这个默认值很宽：server 挂住不返回，一次工具调用最长卡 10 分钟。查 schema、读文件这类本来就快的 server 建议调小。

### 1.9 OAuth 与其它认证

| 场景 | 做法 |
| --- | --- |
| server 支持 OAuth | `/mcp auth <server-name>` 对该 server 发起 OAuth 流程 |
| 不确定哪些支持 | 直接 `/mcp auth`，列出所有支持 OAuth 的已配置 server |
| 远程 server 要带请求头 | 配 `headers` |
| 访问开了 IAP 的应用 | `authProviderType: 'service_account_impersonation'`，配 `targetAudience` 和 `targetServiceAccount` |

token 存在哪、过期怎么续，资料没有覆盖，以官方为准。入口在会话内，第一次接入先在交互模式里认证完。

### 1.10 `/mcp` 子命令全表

| 子命令 | 作用 |
| --- | --- |
| `list`（或 `ls`） | 列出已配置的 server 与工具；不带子命令时的默认动作 |
| `desc` | 同上，带描述 |
| `schema` | 同上，带描述和 schema |
| `reload` | 重载全部 server，重新发现工具 |
| `auth` | 对支持 OAuth 的 server 发起认证，`/mcp auth <server-name>` |
| `enable` / `disable` | 启用 / 停用某个 server |

`/mcp` 的输出里，每个已连接的 server 除了 Tools 和 Prompts，还有一个 Resources 区。要看模型当前拿到了哪些工具，用 `/tools` 或 `/tools desc`。

终端侧另有 `gemini mcp` 命令组，本次资料没覆盖它的参考页，子命令以官方为准。

### 1.11 消费 MCP 资源

有些 server 还暴露「资源」。Gemini CLI 自动发现，并提供两个内置工具，都不需要确认：

| 工具 | 类别 | 参数 | 行为 |
| --- | --- | --- | --- |
| `list_mcp_resources` | Search | `serverName`（string，可选），只列某台 server | 遍历已连接的 server，整理成「URI + 描述」的纯文本列表 |
| `read_mcp_resource` | Read | `uri`（string，必填） | 按 URI 定位 server，调 `resources/read`；二进制数据只返回标明类型的占位 |

也能用 `@server://resource/path` 自己引用，语法和引用本地文件一样。资源 URI 和文件系统路径一起出现在补全菜单里。提交消息时 CLI 调 `resources/read`，把内容注入对话。Plan 模式下这两个工具在放行名单里，见下一章。

把 Gemini CLI 自己暴露成 MCP server 这个方向，本次资料没有对应页面，以官方为准。

### 1.12 远程 Agent：用 A2A 把任务派出去

Gemini CLI 能连接任何符合 A2A（Agent-to-Agent）协议的远程 agent，把任务委派出去。定义文件是带 YAML frontmatter 的 Markdown，放项目级 `.gemini/agents/*.md` 或用户级 `~/.gemini/agents/*.md`。

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `kind` | string | 是 | 必须是 `remote` |
| `name` | string | 是 | 唯一名字，合法 slug（小写字母、数字、连字符、下划线） |
| `agent_card_url` | string | 二选一 | A2A card 端点地址 |
| `agent_card_json` | string | 二选一 | A2A card 的内联 JSON 字符串 |
| `auth` | object | 否 | 认证配置 |

```markdown
---
kind: remote
name: my-remote-agent
agent_card_url: https://example.com/agent-card
---
```

一个文件定义多个远程 agent 时，frontmatter 写成列表逐项列出，且只能放远程 agent。没有端点提供 card 就用 `agent_card_json` 内联，多行 JSON 用块标量 `|`，不用转义。

`auth` 支持四种类型，对齐 A2A 安全规范：

| 类型 | 做法 |
| --- | --- |
| `apiKey` | 把静态 API key 放进 HTTP 头。字段 `type`、`key`（必填）、`name`（请求头名，默认 `X-API-Key`） |
| `http` | Bearer：`scheme: Bearer` 加 `token`；Basic：`scheme: Basic` 加 `username`、`password`；其它 IANA 注册方案（如 Digest）：`scheme` 加 `value` |
| `google-credentials` | Google Application Default Credentials，自动选择 access token 或 identity token |
| `oauth` | OAuth 2.0 授权码流程加 PKCE，打开浏览器交互式登录 |

`google-credentials` 和 `oauth` 的字段表在本次资料的截断范围之外，以官方为准。

`apiKey` 和 `http` 的密钥字段支持动态取值：`$MY_API_KEY` 读环境变量，`!gcloud auth print-token` 执行 shell 命令并取输出，其余按字面量，`$$FOO` 转义成字面量 `$FOO`。官方建议优先用前两种，别把密钥写进 agent 文件。发往远程 agent 的流量会走代理，认 `settings.json` 的 `general.proxy`，也认 `HTTP_PROXY`、`HTTPS_PROXY`。

### 1.13 MCP 踩坑

| 症状 | 原因 | 解法 |
| --- | --- | --- |
| `/mcp list` 显示 `Disconnected` 或报错 | server 没起来：镜像拉不到、命令路径不对、token 无效 | 把 `command` 和 `args` 原样拿到终端手动跑 |
| server 启动正常，调用时认证失败 | 密钥变量被脱敏抹掉，或变量名拼错展开成空串 | 在 `env` 里显式写同名映射；变量不存在不报错 |
| 工具太多，模型选错、上下文变长 | server 的工具全量放行 | `includeTools` 只留需要的 |

## 2. Extensions：把能力打包分发

Extension 把 prompts、MCP server、自定义命令、主题、Hooks、子 Agent、Agent Skills 打包成一种好装好分的格式。Gemini CLI 从 `<home>/.gemini/extensions` 加载，根目录必须有 `gemini-extension.json`。

### 2.1 一个扩展能装什么

| 能力 | 是什么，什么时候用 | 放哪 |
| --- | --- | --- |
| MCP server | 让模型能「做」新事：调内部 API、查库、控制本地应用 | 清单的 `mcpServers` |
| 自定义命令 | `/my-cmd` 快捷方式，执行预设提示词或 shell 命令 | `commands/` 下的 TOML |
| 上下文文件 `GEMINI.md` | 会话开头载入，定「性格」、编码规范、必备知识 | 扩展根目录 |
| Agent Skills | 按需激活的专门流程，适合复杂、偶发的任务 | `skills/<名字>/SKILL.md` |
| Hooks | 在生命周期事件上拦截、定制 | `hooks/hooks.json`，不写进清单 |
| 自定义主题 | 一组配色 | 清单的 `themes` 数组 |
| 子 Agent | 可委派任务的 Agent，预览功能 | `agents/` 目录 |
| 策略规则 | 向策略引擎贡献规则与安全检查器 | `policies/` 下的 TOML |

### 2.2 管理命令全表

终端里用 `gemini extensions <子命令>`：

| 子命令 | 作用 | 关键参数 |
| --- | --- | --- |
| `install <source>` | 从 GitHub 地址或本地路径安装 | `--ref` 指定分支、标签或提交；`--auto-update`；`--pre-release` 允许预发布版；`--consent` 跳过风险确认；`--skip-settings` 跳过安装配置 |
| `uninstall <name...>` | 卸载一个或多个 | |
| `disable <name>` / `enable <name>` | 禁用 / 启用 | `--scope` 取 `user` 或 `workspace` |
| `update <name>` | 更新到清单 `version` 对应的版本 | `--all` 更新全部 |
| `new <path> [template]` | 用内置模板新建扩展目录 | 模板如 `mcp-server`、`context`、`custom-commands` |
| `link <path>` | 把开发目录软链到扩展目录，改动即时生效 | |
| `config <name> [setting]` | 修改扩展的设置项 | `--scope` |

从 GitHub 安装要有 `git`。安装只是复制一份，源变了要 `update`。交互模式内官方只保证 `/extensions list` 可用，以本机 `/help` 为准。

### 2.3 `gemini-extension.json` 字段全表

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `name` | string | 唯一标识，也用于命令重名的冲突处理。小写字母或数字加连字符，须与扩展目录名一致 |
| `version` | string | 扩展版本 |
| `description` | string | 一句话描述，显示在 geminicli.com/extensions |
| `mcpServers` | object | server 名到配置的映射，启动时照常加载。除 `trust` 外的配置项都可用 |
| `contextFileName` | string | 上下文文件名。不写它、但目录里有 `GEMINI.md`，照样加载 |
| `excludeTools` | string[] | 对模型隐藏的工具，支持命令级限制，如 `run_shell_command(rm -rf)`。和 MCP server 配置里的同名项不是一回事 |
| `settings` | array | 安装时要用户填的设置项，见 2.5 |
| `themes` | array | 自定义主题，含 `name`、`type`、`background`、`text`、`status`、`border`、`ui` |
| `plan.directory` | string | 规划产物目录，用户未指定时兜底。默认 `~/.gemini/tmp/<project>/<session-id>/plans/` |
| `migratedTo` | string | 仓库迁移后的新地址，见 2.9 |

### 2.4 可跑的 demo：五步写一个扩展

**第一步，生成骨架。** `gemini extensions new my-first-extension mcp-server` 建出 `example.js`、`gemini-extension.json`、`package.json`。清单的 `mcpServers` 用 `node` 跑 `${extensionPath}/example.js`，这个变量会被替换成扩展目录的绝对路径。

**第二步，写工具。** `example.js` 用 `@modelcontextprotocol/sdk` 注册一个 `fetch_posts`：

```javascript
import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js';
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js';
import { z } from 'zod';

const server = new McpServer({ name: 'prompt-server', version: '1.0.0' });

server.registerTool(
  'fetch_posts',
  { description: 'Fetches a list of posts from a public API.', inputSchema: z.object({}).shape },
  async () => {
    const posts = await (await fetch('https://jsonplaceholder.typicode.com/posts')).json();
    return { content: [{ type: 'text', text: JSON.stringify({ posts: posts.slice(0, 5) }) }] };
  },
);

await server.connect(new StdioServerTransport());
```

**第三步，声明设置项。** 需要 API key 就在清单里加 `settings` 数组，字段见 2.5。

**第四步，装依赖并 link。** 在扩展目录里 `npm install`，再 `gemini extensions link .`。重启会话后说一句「fetch posts」测试。

**第五步，加命令和上下文。** 命令是 `commands/` 下的 TOML 文件，目录结构决定命令名：`commands/deploy.toml` 是 `/deploy`，`commands/gcs/sync.toml` 是 `/gcs:sync`。提示词里 `{{args}}` 是你传入的参数，`!{...}` 是执行 shell 命令并把结果拼进去。长期上下文放扩展根目录的 `GEMINI.md`。

### 2.5 设置项与环境变量脱敏

设置项四个字段：`name`（显示名）、`description`（说明）、`envVar`（值存到哪个环境变量）、`sensitive`（`true` 时存进系统钥匙串、界面上打码）。值存在扩展目录的 `.env` 文件里，以 `envVar` 的名字注入 MCP server 进程。

脱敏规则和 1.7 节一致：扩展默认只能拿到标准安全变量（如 `HOME`、`PATH`、`TMPDIR`）和清单 `settings` 里用 `envVar` 声明过的。扩展要 API key、自定义 host，必须在 `settings` 里声明。

### 2.6 新旧写法的现状

资料里没有旧版格式的迁移页，只列官方页面上看得到的新旧并存：

- 上下文文件：入门教程教你在清单里显式写 `contextFileName`，参考页说明不写它、目录里有 `GEMINI.md` 也会自动加载。换了文件名才必须显式写
- 安装入口：终端的 `gemini extensions install` 是现行写法，交互模式内官方保证的只有 `/extensions list`

### 2.7 冲突与优先级

启动时 CLI 加载全部扩展并合并配置，冲突时工作区配置优先。

- MCP server 重名：`settings.json` 压过扩展
- 命令重名：扩展命令优先级最低，与用户或项目命令同名时被加上扩展名前缀，如 `/gcp.deploy`
- 策略规则：在扩展根目录的 `policies/` 下放 `.toml` 文件即生效，规则自成第 2 层，高于默认规则，低于用户或管理员策略。扩展策略里的 `allow` 决定和 `yolo` 模式配置会被忽略

### 2.8 调试

| 症状 | 排查 |
| --- | --- |
| `/extensions list` 里没有你的扩展 | 清单在根目录且是合法 JSON；清单 `name` 与扩展目录名完全一致；改过清单或新 link 之后重启了 CLI |
| 工具不工作 | 看 CLI 日志里 server 是否启动失败；把 `command` 和 `args` 拿到终端直接跑；按 `F12` 打开调试控制台 |
| 自定义命令没反应 | 用户命令和项目命令压过扩展命令；用带前缀的名字（如 `/extension.command`）验证 |

开发期用 `link` 迭代；源码放 `src/`、产物放 `dist/`，依赖多就打包。

### 2.9 发布

**进画廊。** 公开的 GitHub 仓库，About 加 `gemini-cli-extension` topic，`gemini-extension.json` 放在仓库根目录。爬虫每天爬一次打了 tag 的仓库，不用申请。

| 渠道 | 适合 | 更新检测 |
| --- | --- | --- |
| Git 仓库 | 用分支管理 `stable`、`dev` 等渠道，`--ref=stable` 指定 | `git ls-remote` 比较远端最新提交与本地 `HEAD` |
| GitHub Releases | 首次安装更快；要带平台相关二进制 | 查 GitHub API 的 Latest release tag，忽略清单里的 `version` |

清单 `version` 要和 release tag 一致：CLI 靠 tag 检测更新，界面显示的却是清单版本号。

**仓库搬家**用 `migratedTo`：旧仓库清单里加 `migratedTo` 并把 `version` 加一，CLI 检查更新时会自动切到新源，前提是新仓库至少有一个 release。

## 3. Hooks：在 Agent 循环里插钩子

Hook 是 Gemini CLI 在 Agent 循环的特定节点上执行的脚本或程序，不改 CLI 源码就能拦截和定制行为：注入上下文、校验动作、强制策略、记录交互、动态过滤工具。

### 3.1 四条底层规则

1. **同步执行。** 事件触发后，CLI 等所有匹配的 hook 跑完才继续。hook 慢，整个循环就慢
2. **三种流各司其职。** 输入走 `stdin`（JSON），输出走 `stdout`（JSON），日志走 `stderr`
3. **`stdout` 只准出现一个 JSON。** 多一行 `echo`，解析就失败。失败后默认放行，hook 写坏了不报错，而是静默失效，这对安全类 hook 是致命的
4. **调试信息一律写 `stderr`。** CLI 捕获它，但从不把它当 JSON 解析

| 退出码 | 标签 | 行为 |
| --- | --- | --- |
| `0` | Success | 解析 `stdout` 的 JSON。所有逻辑都用它，包括有意的拦截 `{"decision": "deny"}` |
| `2` | System Block | 目标动作被中止，`stderr` 作为拒绝原因。用于安全叫停或脚本报错 |
| 其它 | Warning | 非致命失败：显示警告，交互按原参数继续 |

### 3.2 事件全表

| 事件 | 何时触发 | 影响与典型用途 |
| --- | --- | --- |
| `SessionStart` | 会话开始：启动、恢复、`/clear` 之后 | 注入上下文：初始化资源、加载上下文 |
| `SessionEnd` | 会话结束：退出、清空 | 仅告知：清理、保存状态 |
| `BeforeAgent` | 用户提交提示词之后、规划之前 | 拦截回合或注入上下文：加上下文、校验提示词 |
| `AfterAgent` | 每回合模型给出最终回复之后 | 重试或停止：审查输出、强制重试 |
| `BeforeModel` | 请求发给 LLM 之前 | 拦截回合或替换响应：改提示词、换模型、伪造响应 |
| `AfterModel` | 收到 LLM 响应之后，流式时每个 chunk 一次 | 拦截回合或脱敏：过滤、记录 |
| `BeforeToolSelection` | LLM 选择工具之前 | 过滤工具：缩小可选工具集 |
| `BeforeTool` | 工具执行之前 | 拦截工具或改写参数：校验参数、拦危险操作 |
| `AfterTool` | 工具执行之后 | 拦截结果或注入上下文：处理结果、跑测试、隐藏结果 |
| `PreCompress` | 上下文压缩之前 | 仅告知：保存状态、通知用户 |
| `Notification` | 系统通知发生时 | 仅告知：转发桌面提醒、记录 |

### 3.3 配置

Hooks 配在 `settings.json` 的 `hooks` 对象里，多层合并，优先级从高到低：项目 `.gemini/settings.json`、用户 `~/.gemini/settings.json`、系统 `/etc/gemini-cli/settings.json`、已安装的扩展。

```json
{ "hooks": { "BeforeTool": [{ "matcher": "write_file|replace", "hooks": [{ "type": "command", "command": "$GEMINI_PROJECT_DIR/.gemini/hooks/security.sh" }] }] } }
```

外层是 hook 定义，`hooks` 数组里每一项是 hook 配置：

| 所在层 | 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- | --- |
| 定义 | `matcher` | string | 否 | 工具事件用正则，生命周期事件用精确字符串 |
| 定义 | `sequential` | boolean | 否 | `true` 时组内逐个执行，`false` 时并行。默认值资料未写明 |
| 定义 | `hooks` | array | 是 | hook 配置数组 |
| 配置 | `type` | string | 是 | 执行引擎，目前只支持 `"command"` |
| 配置 | `command` | string | 是 | 要执行的 shell 命令 |
| 配置 | `name` | string | 否 | 日志和 CLI 命令里识别 hook 用，也是项目 hook 指纹的一部分 |
| 配置 | `timeout` | number | 否 | 执行超时，毫秒，默认 60000 |
| 配置 | `description` | string | 否 | 用途说明，显示在 `/hooks panel` |

处理器跑在清洗过的环境里，能拿到 `GEMINI_PROJECT_DIR`、`GEMINI_PLANS_DIR`、`GEMINI_SESSION_ID`、`GEMINI_CWD`，以及为兼容提供的别名 `CLAUDE_PROJECT_DIR`。

### 3.4 matcher

工具事件（`BeforeTool`、`AfterTool`）的 matcher 是正则，与被调用的工具名比较，如 `"read_.*"`；生命周期事件用精确字符串，如 `"startup"`；`"*"` 或空字符串匹配全部。工具名有三个来源：内置工具直接写名字，如 `read_file`、`run_shell_command`；MCP 工具是 `mcp_<server_name>_<tool_name>`；`enter_plan_mode` 和 `exit_plan_mode` 也是工具调用，能用 `BeforeTool` / `AfterTool` 拦截。

### 3.5 输入输出协议

所有 hook 从 `stdin` 收到公共字段：`session_id`（会话唯一 ID）、`transcript_path`（会话记录 JSON 的绝对路径）、`cwd`、`hook_event_name`（如 `BeforeTool`）、`timestamp`（ISO 8601）。

多数事件支持的公共输出字段：`systemMessage`（立刻显示在终端）、`suppressOutput`（对日志和遥测隐藏 hook 元数据）、`continue`（`false` 时立刻停止整个 Agent 循环）、`stopReason`（停止时显示给用户）、`decision`（`"allow"` 或 `"deny"`，别名 `"block"`）、`reason`（`deny` 时必须给，反馈给 agent 的说明）。

各事件的专属输入与输出。事件专属的输出都写在 `hookSpecificOutput` 下：

| 事件 | 专属输入 | 专属输出与效果 | 退出码 `2` |
| --- | --- | --- | --- |
| `BeforeTool` | `tool_name`、`tool_input`、`mcp_context`、`original_request_name` | `deny` 阻止执行，`reason` 作为工具错误发回 agent；`tool_input` 与原参数合并覆盖；`continue: false` 杀掉整个循环 | 阻止工具，回合继续 |
| `AfterTool` | 同上，加 `tool_response`（`llmContent`、`returnDisplay`、可选 `error`） | `deny` 对 agent 隐藏真实输出，`reason` 替换之；`additionalContext` 追加到工具结果；`tailToolCallRequest`（`{ name, args }`）紧接着再调一个工具，结果替换原响应；`continue: false` | 隐藏工具结果，回合继续 |
| `BeforeAgent` | `prompt` | `additionalContext` 只追加到本回合；`deny` 拦截回合并丢弃用户消息；`continue: false` 拦截回合但消息留在历史 | 中止回合，等同 `deny` |
| `AfterAgent` | `prompt`、`prompt_response`、`stop_hook_active`（已在重试序列中则为真） | `deny` 拒绝响应并强制重试，`reason` 作为新提示词；`continue: false` 停止会话、不重试；`clearContext` 清空对话历史但保留界面显示 | 拒绝并自动重试，`stderr` 作反馈 |
| `BeforeModel` | `llm_request`（含 `model`、`messages`、`config`） | `llm_request` 覆盖请求的部分内容，如模型、temperature；`llm_response` 是合成响应，给了就跳过 LLM 调用；`deny` 中止回合 | 中止回合，跳过 LLM 调用 |
| `AfterModel` | `llm_request`、`llm_response`（流式时是单个 chunk） | `llm_response` 替换当前 chunk；`deny` 丢弃 chunk 并拦截回合；`continue: false` | 中止回合，丢弃输出 |
| `BeforeToolSelection` | `llm_request`，格式同 `BeforeModel` | `toolConfig.mode` 取 `"AUTO"`、`"ANY"`（强制至少一次工具调用）或 `"NONE"`（禁用全部工具，压过其它 hook）；`toolConfig.allowedFunctionNames` 是白名单，多个 hook 取并集 | 资料未列 |
| `SessionStart` | `source`：`"startup"`、`"resume"`、`"clear"` | `additionalContext` 交互模式下作为历史的第一轮注入，非交互模式下前置到提示词前；`systemMessage` 开场显示。启动永不被拦 | 资料未列 |
| `SessionEnd` | `reason`：`"exit"`、`"clear"`、`"logout"`、`"prompt_input_exit"`、`"other"` | `systemMessage`。CLI 不等它跑完，流控字段全部忽略 | 资料未列 |

`tool_input` 是模型生成的原始参数，`mcp_context` 是 MCP 工具的可选元数据，`BeforeToolSelection` 不支持 `decision`、`continue`、`systemMessage`。`PreCompress` 和 `Notification` 的专属字段在资料截断范围之外，以官方为准。

### 3.6 可跑的 demo

安全类 hook 的写法：挂在 `BeforeTool` 上，matcher 用 `write_file|replace`（配置见 3.3）。用退出码 0 加结构化拒绝，agent 拿到的是一条可读的工具错误，能自行修正：

```bash
#!/usr/bin/env bash
input=$(cat)
content=$(echo "$input" | jq -r '.tool_input.content // .tool_input.new_string // ""')
if echo "$content" | grep -qE 'api[_-]?key|password|secret'; then
  echo "Blocked potential secret" >&2
  cat <<EOF
{
  "decision": "deny",
  "reason": "Security Policy: Potential secret detected in content.",
  "systemMessage": "Security scanner blocked operation"
}
EOF
  exit 0
fi
echo '{"decision": "allow"}'
exit 0
```

最简单的入门是日志 hook：读 `stdin`，日志写 `stderr`，最后 `echo "{}"` 并 `exit 0`。另两种官方范式：`BeforeAgent` 把 `git log -5 --oneline` 的结果放进 `hookSpecificOutput.additionalContext`；`AfterAgent` 检查 `prompt_response`，不合格就返回 `decision: 'block'` 加 `reason` 触发重试，并用 `stop_hook_active` 防止无限重试。

### 3.7 拦截与阻断

| 你想要 | 用什么 | 影响范围 |
| --- | --- | --- |
| 只拦这一次动作，agent 接着干 | `decision: "deny"` 加 `reason`，退出码 0 | 局部 |
| 脚本崩了、安全闸门要硬停 | 原因写 `stderr`，`exit 2` | Agent / Model 事件中止回合；工具事件只拦工具、agent 继续；`AfterAgent` 触发自动重试 |
| 整个 Agent 循环立刻停 | JSON 里 `continue: false`，可配 `stopReason` | 全局 |

两个细节：`exit 1` 不拦任何东西，它按警告处理；`BeforeAgent` 里 `deny` 和 `continue: false` 都能拦回合，区别是前者把用户消息从历史里丢掉，后者留着。

### 3.8 安全

Hook 以你的用户权限跑任意代码：能删文件、装软件，也能读你的提示词、代码和 `GEMINI_API_KEY` 发往远程。四类来源里，系统配置视为最安全，用户配置由你负责，扩展取决于来源的完整性，项目配置（`./.gemini/...`）默认不可信。

项目 hook 按 `name` 和 `command` 生成唯一身份：没见过就先警告再执行，然后标记为已信任。`command` 变了（比如 `git pull` 带下来新的），CLI 当成新 hook 再警告一次，防的是有人悄悄换掉验证过的命令。

### 3.9 调试与性能

管理命令：`/hooks panel` 看执行状态和最近输出，`/hooks list` 列出全部 hook，`/hooks enable` / `disable` 单个开关，`/hooks enable-all` / `disable-all` 全局开关。

调试先脱离 CLI 单独测：造一份带 `session_id`、`cwd`、`hook_event_name`、`tool_name`、`tool_input` 的样例 JSON，喂给脚本看输出和退出码。日志写专门的文件；`telemetry.logPrompts` 设为 `true` 时会记录 hook 执行。

性能三条：多个网络请求并行发（`Promise.all`），高频事件（`BeforeTool`、`AfterModel`）里缓存昂贵结果；只关心最终结果就用每回合一次的 `AfterAgent`，别用每个 chunk 一次的 `AfterModel`；matcher 写具体工具，别一律 `*`。

### 3.10 Hooks 踩坑

| 症状 | 原因 | 解法 |
| --- | --- | --- |
| hook 配了，拦截不生效，也没报错 | `stdout` 混入了非 JSON 文本，解析失败后默认放行 | 日志全部写 `stderr`；`stdout` 最后只输出一个 JSON，哪怕是 `{}` |
| 想拦截，结果只弹了个警告 | 用了 `exit 1`。只有 `2` 是拦截 | `exit 2`，或退出码 0 加 `decision: "deny"` |
| 安全 hook 自己抛异常，危险操作反而放行 | 异常走了「解析失败默认放行」 | `catch` 里把错误写 `stderr` 并 `process.exit(2)`，让崩溃表现为拦截 |
| 每个字都卡顿 | 重逻辑挂在了 `AfterModel` 上，它每个 chunk 触发一次 | 最终校验挪到 `AfterAgent`，收窄 matcher |

## 4. 分工决策表：Extensions / Hooks / MCP / Skills

| 你的需求 | 选它 | 为什么 | 别用 |
| --- | --- | --- | --- |
| 让模型能查库、调内部 API | MCP server | 标准化暴露工具，由模型决定何时调 | 自定义命令：那是你手动触发的 |
| 给模型一套「遇到某类任务就这么做」的流程 | Skill | 按需激活，不用时不占上下文 | 全塞 `GEMINI.md`：它每次会话都进上下文 |
| 工具调用前校验参数、拦危险操作 | Hook（`BeforeTool`） | CLI 在事件节点强制执行，模型绕不过 | 靠提示词写「不要删文件」：那是建议，不是闸门 |
| 最终回复必须过质量关 | Hook（`AfterAgent`） | 能拒绝并强制重试 | `AfterModel`：每个 chunk 触发一次 |
| 把这套东西发给全组 | Extension | 打包以上所有，一条命令装好 | 只有一个人的一个 server，直接写 `settings.json` |

## 5. IDE 集成与 ACP 模式

| 路线 | 原理 | 适用 |
| --- | --- | --- |
| VS Code Companion 扩展 | 装「Gemini CLI Companion」，CLI 直接读到编辑器上下文 | Antigravity、VS Code 及兼容 VS Code 的编辑器 |
| Agent Client Protocol（ACP） | 开放协议，标准化 agent 与 IDE 的通信 | JetBrains、Zed 等，经 ACP Agent Registry 安装 |

Companion 给 CLI 带来工作区上下文（最近访问的 10 个文件、光标位置、选中文本，选区上限 16KB）和原生 diff 视图。三条命令：`/ide install` 装扩展，`/ide enable` / `/ide disable` 开关连接，`/ide status` 看连接状态。手动装完必须 `/ide enable` 才生效。连不上先查两点：companion 扩展是否在跑（没跑就找不到 `GEMINI_CLI_IDE_WORKSPACE_PATH` 或 `GEMINI_CLI_IDE_SERVER_PORT`，在 IDE 里开个新终端），CLI 的当前目录是否在 IDE 工作区内。自动检测不到 IDE 时，设 `GEMINI_CLI_IDE_PID` 为 IDE 的进程 PID。macOS 沙箱下 IDE 集成要网络，Seatbelt profile 必须放行。

ACP 模式面向程序化控制：`gemini --acp` 启动，Gemini CLI 作为服务端，与客户端之间走 stdio 上的 JSON-RPC 2.0。

| 方法 | 作用 |
| --- | --- |
| `initialize` | 建立连接，客户端借此注册自己的 MCP server |
| `authenticate` / `newSession` / `loadSession` | 认证用户 / 开新会话 / 加载旧会话 |
| `prompt` / `cancel` | 发提示词 / 取消进行中的提示词 |
| `setSessionMode` / `unstable_setSessionModel` | 改工具调用的审批级别（如 `auto-approve`）/ 切换当前会话的模型 |

文件读写走 ACP 的代理文件系统，agent 只能碰客户端明确放行的文件。客户端可在 `initialize` 握手时交出自己 MCP server 的连接信息，供模型调用。CLI 请求放行 MCP 工具（`session/request_permission`）时，`toolCall._meta['gemini-cli'].mcp` 里的 `server_name` 和 `tool_name` 只用于识别，不是信任授权。

调试用 `gemini --acp --debug`。更细的遥测靠三个环境变量：`GEMINI_TELEMETRY_ENABLED=true`、`GEMINI_TELEMETRY_TARGET=local`、`GEMINI_TELEMETRY_OUTFILE=/path/to/your/log.json`。

## 6. 与 Claude Code 对照

只对概念和阅读路径。Claude Code 一侧的命令、字段、默认值，以它的官方文档和本书 Claude Code 部分为准。

| 主题 | Gemini CLI | 本书 Claude Code 部分 |
| --- | --- | --- |
| 上下文文件 | `GEMINI.md` | [CLAUDE.md](../claude-code/03-CLAUDE.md) |
| MCP | `settings.json` 的 `mcpServers` | [MCP](../claude-code/06-MCP.md) |
| Hooks | 11 个事件，退出码 `0` / `2` | [Hooks](../claude-code/07-Hooks.md) |
| 打包分发 | Extension | [Plugins](../claude-code/11-Plugins.md) |

迁过来先核对三件事。hook 脚本别假设能原样跑：官方留了 `CLAUDE_PROJECT_DIR` 别名「为兼容提供」，字段和拦截语义要自己核。这边退出码 `2` 才拦，`exit 1` 只算警告。这边还多出 `BeforeAgent`、`AfterAgent`、`BeforeModel`、`AfterModel`、`BeforeToolSelection` 五个模型层事件，能改请求、伪造响应、按意图过滤工具。

## 参考来源

- https://geminicli.com/docs/tools/mcp-server（2026-11-24）
- https://geminicli.com/docs/tools/mcp-resources（2026-11-24）
- https://geminicli.com/docs/cli/tutorials/mcp-setup（2026-11-24）
- https://geminicli.com/docs/core/remote-agents（2026-11-23）
- https://geminicli.com/docs/extensions（2026-11-24）
- https://geminicli.com/docs/extensions/writing-extensions（2026-11-24）
- https://geminicli.com/docs/extensions/reference（2026-11-24）
- https://geminicli.com/docs/extensions/best-practices（2026-11-24）
- https://geminicli.com/docs/extensions/releasing（2026-11-24）
- https://geminicli.com/docs/hooks（2026-11-24）
- https://geminicli.com/docs/hooks/writing-hooks（2026-11-24）
- https://geminicli.com/docs/hooks/reference（2026-11-24）
- https://geminicli.com/docs/hooks/best-practices（2026-11-24）
- https://geminicli.com/docs/ide-integration（2026-11-24）
- https://geminicli.com/docs/cli/acp-mode（2026-11-23）
- https://geminicli.com/docs/reference/commands（2026-11-23）
- https://github.com/google-gemini/gemini-cli（2026-11-24）

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
