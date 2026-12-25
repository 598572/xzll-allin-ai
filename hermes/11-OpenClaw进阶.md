# OpenClaw 进阶：Gateway 架构、自动化投递，以及何时迁到 Hermes

> 对照 OpenClaw 官方 [README](https://github.com/openclaw/openclaw) 与官方文档（[Agent runtime architecture](https://docs.openclaw.ai/agent-runtime-architecture)、[Writer admission authority](https://docs.openclaw.ai/architecture/writer-admission-authority)、[Configuration](https://docs.openclaw.ai/gateway/configuration)、[Channels](https://docs.openclaw.ai/channels)、[Agent sandboxing 配置](https://docs.openclaw.ai/gateway/config-agents/sandbox)、[Memory architecture](https://docs.openclaw.ai/concepts/memory-architecture)、[Automations](https://docs.openclaw.ai/automation/cron-jobs)、[Automation delivery](https://docs.openclaw.ai/automation/cron-jobs/delivery)）以及 Hermes Agent 官方文档的 OpenClaw 迁移指南核实，核实日期 **2026-11-24**；版本以官方为准。

[OpenClaw](./03-OpenClaw.md) 一章讲它是什么、怎么跑起来。这一章往下挖：Gateway 里到底有什么；配置、技能、记忆、沙箱各自怎么运转；定时任务的输出是怎么一路送到聊天里的；多 agent 与国内渠道怎么接；以及什么时候该把它换成 Hermes Agent。

先把核实范围说清楚。这一章对照的是 OpenClaw 官方文档里与这几件事直接相关的页面：架构与运行时、配置与 Gateway 的命令行、渠道与路由、记忆、技能、沙箱与安全审计、Automations 与 Hooks，再加上飞书、QQ、微信、企业微信、元宝这几个渠道的专页。Hermes 一侧的事实来自 Hermes Agent 官方文档的 OpenClaw 迁移指南和自动化蓝图。规则不变：官方页面里没有的字段不写；确实要用到、而取到的页面没给全的地方，仍然标「以官方为准」。宁可薄一处，不给你一个查无出处的配置键。

## 1. 定位重述与四块积木

OpenClaw 是跑在你自己电脑上的开源 AI 助手，在你已经在用的聊天渠道里出现。README 点名的渠道有 Discord、iMessage、Slack、Teams、Telegram、WhatsApp，外加二十多个；原生应用覆盖 macOS、iOS、Android、Windows、Linux。同一个 Gateway，在笔记本上跑成个人的 claw，在服务器上跑成多人共享的 claw，区别只在配置。

三条设计取向决定了后面所有行为：

- 状态、记忆、凭据都在你的硬件上。
- 模型和 agent harness（README 点名 Claude、Codex、本地模型）都是插件，换掉它们不影响其它部分。
- 架构主张是三句话：可信的 gateway，不可信的执行，策略由代码强制。

外呼方面，默认情况下 OpenClaw 自己只做一件事：每天一次版本检查。匿名功能统计是 opt-in。`update.checkOnStart: false` 把两者都关掉。

| 积木 | 职责 |
|---|---|
| Gateway | 本地控制面，管会话、工具、事件和渠道连接 |
| Control UI、CLI、TUI | 连接到 Gateway 的三种入口 |
| Channels | 把助手带到 WhatsApp、Telegram、Slack、Discord、Google Chat、Signal、iMessage 等消息服务 |
| Companion apps 与 nodes | 在支持的平台上增加语音、Canvas、相机、屏幕和设备本地动作 |

在此之上还有三类可换的部件：模型 provider（托管和本地都支持）、工具、技能和插件。新能力通常应该做成基于插件 SDK 的插件，再通过 ClawHub 分享。

## 2. 安装与首次启动里的硬数字

```bash
curl -fsSL https://openclaw.ai/install.sh | bash          # macOS / Linux / WSL2
iwr -useb https://openclaw.ai/install.ps1 | iex            # Windows PowerShell
npm install -g openclaw@latest --allow-scripts=openclaw    # 自己管 Node 时

openclaw onboard --install-daemon   # 直接用 npm、pnpm 或 Bun 装包时手动跑
openclaw gateway status
openclaw dashboard                  # 打开 Control UI，发一条消息确认助手在工作
```

安装器支持 macOS、Linux、Windows，需要时会自己准备一个受支持的 Node.js 运行时。自己装 npm 包的话，版本门槛要记牢：Node 24.16.0 以上（24.x）或 26.1.0 以上；出于安全考虑，官方强烈建议 24.22.1 以上或 26.12.1 以上。`--allow-scripts=openclaw` 适用于 npm 12 或 npm 11.16 以上，npm 11.15 及更早版本要去掉它。

全新安装时安装脚本会自动进入 onboarding 向导。Onboarding 做三件事：验证模型访问、创建工作区、配置 Gateway。

## 3. 架构：代码怎么分层

OpenClaw 自己拥有内置的 agent 运行时。运行时代码在 `src/agents/` 下，模型与 provider 的传输在 `src/llm/` 下，`openclaw/plugin-sdk/*` 这些 barrel 暴露面向插件的契约。

| 路径 | 负责什么 |
|---|---|
| `src/agents/embedded-agent-runner/` | 内置的尝试循环、模型选择与 provider 归一化、各 provider 的请求参数、压缩、transcript 与会话接线 |
| `src/agents/sessions/` | 会话持久化（`session-manager.ts`）、资源发现、会话内 `extensions` 加载、prompt 模板、技能、主题 |
| `packages/agent-core/` | 可复用的 agent 核心（`@openclaw/agent-core`）：agent 循环、harness 类型、消息、压缩辅助、prompt 模板、技能、会话存储契约 |
| `src/agents/runtime/` | OpenClaw 的门面，把 `@openclaw/agent-core` 接到插件 SDK 的 LLM 运行时上 |
| `src/agents/agent-tools*.ts` | 工具定义、参数 schema、工具策略、工具调用前后适配器、主机与沙箱两套编辑工具 |
| `src/agents/agent-hooks/` | 内置运行时 hook：压缩保护、压缩指令、上下文裁剪 |
| `src/agents/harness/` | harness 注册表、选择策略与生命周期 |
| `src/llm/` | 模型与 provider 注册表、传输辅助、各 provider 的流式实现 |

两条边界。核心通过 OpenClaw 模块和 SDK barrel 调用内置运行时，仓库里不再有外部 agent 框架包。插件只走文档化的 `openclaw/plugin-sdk/*` 入口，不导入 `src/**` 内部实现。保留的第三方依赖只有终端组件工具包 `@earendil-works/pi-tui`。

流式更新有一条容易写错的规则。由文本 delta 重建出来的 assistant `message_update` 信封是浅冻结的，之后的 delta 会产生新的信封，更早的文本快照得以保留；嵌套的元数据不做深冻结。给插件作者的结论只有一句：监听者要读更新、自己维护派生状态，不要去改拿到手的对象。

资源包在 `package.json` 里声明 OpenClaw 资源，条目是相对包根的文件路径或 glob：

```json
{
  "openclaw": {
    "extensions": ["extensions/index.ts"],
    "skills": ["skills/*.md"],
    "prompts": ["prompts/*.md"],
    "themes": ["themes/*.json"]
  }
}
```

清单里没列的资源类型，回落到按约定目录发现：`extensions/`、`skills/`、`prompts/`、`themes/`。

## 4. 运行时选择：谁在跑这一轮

harness 指真正执行这一轮的东西。内置运行时 id 是 `openclaw`。旧别名 `pi` 归一化为 `openclaw`；别名 `codex-app-server` 归一化为 `codex`。插件 harness 可以注册更多运行时 id，官方举的例子就是 `codex`。

| 配置项 | 作用域 | 规则 |
|---|---|---|
| `agentRuntime.id` | 按模型和 provider 限定 | 模型条目优先于 provider 条目；未设或 `default` 解析为 `auto` |

`auto` 选一个支持当前有效 provider 路由的、已注册的插件 harness；没有就用内置的 OpenClaw 运行时。要紧的一条：单凭 provider 或模型前缀，永远选不中 harness。OpenAI 有一个隐式例外，条件很窄：只有走精确的官方 HTTPS Platform Responses 或 ChatGPT Responses 路由、并且没有任何自定义的请求覆盖时，才可能隐式选 `codex`。明文的官方 HTTP 端点直接拒绝。

**模型运行时的「代」。** Gateway 启动，以及配置、插件或认证的发布，会为每个配置的 agent 构建一个「已备好的模型运行时代」。每一代把认证模板、模型注册表和模型目录作为一个原子快照一起拥有；agent 运行时从快照 fork 出可变的存储。失败的或过期的代，永远不会和一个较新的不完整代一起被提供。执行一旦开始，嵌套的工作就钉在它被受理时的那一代上。认证触发的发布最多允许两次「换到新一代」的重试，这些重试不会重放模型请求或工具。

## 5. 会话与两个看不见的瓶颈

会话持久化由 `src/agents/sessions/` 里的 `session-manager.ts` 负责。会话存储用的是 SQLite，由一个 broker 在两个 writer isolate 上复用独立的数据库 owner；历史也可以放在 PostgreSQL 的 agent store 上。和后面投递关系最深的，是执行上下文的三种形态：

| 执行上下文 | 含义 |
|---|---|
| `isolated` | 不带对话历史启动 |
| `current` | 在创建它的会话的一个子运行里，读取有界的上下文 |
| `session:<key>` | 使用一个持久的执行会话 |

**第一个瓶颈：会话写入的受理。** 一次 `chat.send` 的 ACK 花了 765 毫秒，其中 673 毫秒在等受理，占近九成。前一次测量在 20 个发送者下，ACK 的 p50 和 p99 分别是 1209 和 1693 毫秒。官方的诊断结论是：瓶颈在主机调度，不在「布尔检查」本身的开销。

这份文档的标题下写着 Proposed，它是一份进行中的工程计划，不是一个你能打开的配置项。文档里明确说了「不新增任何用户配置」，也明确说了「本文档没有确立任何数字上的加速」。对使用者有意义的是它的三条不变量：Gateway 崩溃或重启会丢掉共享内存，并从已持久化的状态重建规范状态，没有任何权威能仅凭 token 或路径名活下来；结果未知的写入会被报告为未知，从不自动重放；最终的主机 COMMIT 授权始终保留，所以主机停顿仍然可能拖慢 ACK。

**第二个瓶颈：计算池的准入。** 代码模式执行、压缩规划、文件工具规划共用一个可复用的 `WorkerTaskPool`：

| 池 | 上限 |
|---|---|
| 计算池（三者共用） | CPU 准入上限 `max(1, availableParallelism() - 1)`，尽量给 Gateway 留一个 CPU；同时保留 4 个 worker 的上限 |
| 读池 | 最多 2 个 worker，即使主机有很多 CPU |
| PostgreSQL 上的会话历史 | 每个多于 1 的 CPU 两个 worker，最多 4 个 |

准入把排队、准备和运行中的任务都算进去。每个池默认 128 个待处理任务、256 MiB 的「生产者报告的保留输入」。超出的工作直接失败，`WorkerTaskError.code` 为 `overloaded`。这是有界失败，不是无限排队。

两个算例。4 核机器上，计算池的 CPU 上限是 3，低于 4 个 worker 的上限，所以实际最多 3 个 worker；8 核以上才用得到 4 个。假设每个任务报告的保留输入平均 4 MiB，64 个任务就吃满 256 MiB，远早于 128 个任务的数量上限。

还有一个期限：模型上下文的 transcript 读取有 3 分钟的本地 worker 期限，给慢硬件上的冷启动留余量。本地期限到了会停止模型回退，但不会把 provider 凭据标成不健康，报错文案是「Context preparation timed out locally」。重试即可；持续出现就去查 Gateway 日志里的慢上下文读取。

## 6. 配置体系：一个文件、两个桶、四种改法

先说这一节要解决什么问题。OpenClaw 的行为都从同一个 JSON5 文件里读出来，默认路径是 `~/.openclaw/openclaw.json`，文件不存在就用安全默认值。读的人是你，写的人可能是向导、命令行、Control UI 或你的编辑器。所以配置体系要回答三件事：一个键该放在哪一层，改了之后谁负责让它生效，哪些改法会被拒绝。按这三件事展开，最后给配置点总表，再带着走一遍完整流程。

### 6.1 文件与路径

JSON5 支持注释和尾随逗号，普通 JSON 也行。两条路径规则容易踩：

- 配置写入要求活动配置路径是一个普通文件；快照读取（包括 `backup create`）可以跟随配置文件的符号链接。要把配置放到默认状态目录之外，把 `OPENCLAW_CONFIG_PATH` 直接指向真实文件。
- 设了 `OPENCLAW_CONFIG_READONLY=1` 或 `OPENCLAW_NIX_MODE=1`，OpenClaw 就把 `openclaw.json` 当成不可变。只读命令（`config get`、`config file`、`config schema`、`config validate`）照常工作，写入一律拒绝。

第二条是给「配置由部署系统统一管理」的场景准备的。它是主机环境开关，不是 `openclaw.json` 里的字段：写进 config 的 `env` 或 `env.vars` 会被忽略，只有主机环境里的值 `1` 才生效。只读模式下被挡住的不只是 `config set`，还包括 setup、onboarding、Doctor 的配置修复、插件的安装、更新、卸载、启用、禁用，以及 `openclaw update` 里会改动配置的流程。改配置要走你的部署系统，再让 Gateway 重载或重启。运行时状态仍然需要一个可写的 `OPENCLAW_STATE_DIR`。

### 6.2 两个桶：基础设施归根层，agent 行为归 defaults

官方把它叫 two-bucket rule：根层的兄弟键放基础设施和跨 agent 的默认值，`agents.defaults` 放 agent 循环的行为；`agents.entries` 下的条目，在 schema 支持按 agent 覆盖的地方可以覆盖这两个桶。

这样分是为了多 agent。一个 Gateway 可以挂多个 agent，每个 agent 有自己的工作区、引导文件和会话存储。Gateway 监听哪个端口、怎么认证，是全局的一件事，放根层；用哪个模型、开不开沙箱、记忆怎么搜，是每个 agent 可以不一样的，放 `agents.defaults`，再由 `agents.entries.<id>` 按需覆盖。以后看到 `agents.defaults.sandbox` 这样的路径，就知道它是 agent 循环的行为，不是 Gateway 的。

最小可用的配置只有两行：

```json5
// ~/.openclaw/openclaw.json
{
  agents: { defaults: { workspace: "~/.openclaw/workspace" } },
  channels: { whatsapp: { allowFrom: ["+15555550123"] } },
}
```

`agents.defaults.workspace` 是 agent 的工具和上下文唯一的工作目录，也可以按 agent 写成 `agents.entries.*.workspace`。官方特别提醒：这是给新装环境的完整最小文件；已有环境只把需要的键合并进对应的对象，不要整文件替换，也不要删掉无关的设置。不确定活动配置在哪，跑 `openclaw config file`。

### 6.3 四种改法

下面这张表解决的是「我想改一个键，该走哪条路」。

| 方式 | 怎么做 | 适合 |
|---|---|---|
| 交互向导 | `openclaw onboard`（完整引导）、`openclaw configure`（配置向导）；`openclaw config` 不带子命令，打开的是同一个向导 | 第一次配，或者不确定键名的时候 |
| 命令行 | `openclaw config get`、`set`、`patch`、`unset`，每次只动点名的那个路径 | 脚本化、改单个键 |
| Control UI | 打开 `http://127.0.0.1:18789` 的 Config 页 | 想看着说明填表单 |
| 直接编辑 | 改 `~/.openclaw/openclaw.json`，保留无关设置 | 批量修改、粘贴示例 |

四条路殊途同归，区别只在谁做校验、谁来写文件。向导和 Control UI 是替你查 schema；命令行只碰一个路径，不会误伤别的键；直接编辑最快，但把「合并进已有对象」的责任留给了你。选哪条，取决于你更怕写错键名，还是更怕覆盖掉别的东西。

向导可以只跑某几个分区：`--section <section>` 可重复，分区有 `workspace`、`model`、`web`、`gateway`、`daemon`、`channels`、`plugins`、`skills`、`health`。Control UI 的表单是从实时的配置 schema 渲染出来的，带每个字段的标题和说明，另留了一个 Raw JSON 编辑器兜底。三条一行命令的官方示例：

```bash
openclaw config get agents.defaults.workspace
openclaw config set agents.defaults.userTimezone "Europe/Vienna"
openclaw config unset plugins.entries.brave.config.webSearch.apiKey
```

查字段别靠猜。`openclaw config schema` 打印的是校验和 Control UI 实际使用的那份 JSON Schema；Gateway 也暴露了 `config.schema.lookup`，按路径取一个 schema 节点加直接子项的摘要。官方自己的说法是 code truth beats this page：文档可能滞后，schema 不会。

### 6.4 谁负责让它生效

这一小节是本章最该记住的机制，「我明明改了」这类问题多半出在这里。

**Gateway 是配置的唯一写者。** 本地 Gateway 拥有状态目录时，`config set`、`config patch`、`config unset` 并不直接写文件，而是把这次写入路由给 Gateway：命令行先按离线写入的方式准备变更并校验，再把它作为一个 `config.patch` 发出去，并带上从 `config.get` 拿到的 `hash`。配置在这中间被别人改过，hash 对不上，Gateway 就拒绝这次写入，重跑一遍即可。输出和退出码与离线写入一致。`--dry-run` 从不联系 Gateway。

**热重载默认开着。** 默认是 `gateway.reload.mode="hybrid"`。Gateway 监视活动配置文件的路径；第一次成功加载之后，运行中的进程对外提供的是内存里的配置快照，一次成功的重载会原子地换掉这个快照。所以加渠道、改绑定，命令跑完就生效，不用重启。

**有些变更必须重启，有些必须停机。** `gateway.reload.mode` 设成 `off` 时，写入被保存但不重启，命令会打印 `Restart the gateway to apply.`。还有三类变更要求 Gateway 处于停止状态：`database.*`，因为 Gateway 手里正握着这个状态库；合并补丁表达不了的变更，比如显式写的 `null`；以及 Gateway 看不出命令到底改了哪些路径的变更。最后一类有个具体的坑：在同一条命令里改了 agent 名册或 `session.store`，又顺手设 `agents.defaults.authInheritance` 或 `agents.defaults.sessionStore.agentId`，就会被拒。把 owner 的变更拆成单独一条命令，放在名册或存储变更之后。

**不是所有键都在热重载范围内。** `plugins.entries.*`（包括 `active-memory.config`）属于无需重启的类别，Gateway 会自动重载插件运行时；确实想强制完整重启，跑 `openclaw gateway restart`。绑定在 `hybrid` 下自动生效，`off` 下要重启。而 `gateway.bind` 这类改动会触发一次进程内重启，日志里的关停原因写成 `restart (SIGUSR2: config reload: gateway.bind)`。一个键属于哪一类，以官方 Configuration 页的「What hot applies vs. what needs a restart」为准；拿不准，改完看一眼 `openclaw gateway status --deep`。

### 6.5 配置点总表

下面这张表是本章核实到的配置点。它不是完整的配置参考，完整版见官方的 Configuration reference；这里收的是和后面各节直接相关、且在官方页面里写明了取值或默认值的键。「何时动它」一列是经验判断，不是官方原话。

| 层 | 配置点 | 取值与默认 | 何时动它 |
|---|---|---|---|
| 安装与更新 | `update.checkOnStart` | `false` 同时关闭每日版本检查和匿名功能统计 | 出网受限 |
| Gateway | `gateway.mode` | Gateway 只在它等于 `local` 时启动；文件在而键缺失，会被当成配置损坏 | 手工建过配置文件 |
| Gateway | `gateway.reload.mode` | `hybrid`（默认）、`off` | 想完全自己控制何时生效 |
| Gateway | `gateway.auth.token`、`gateway.auth.password` | 或环境变量 `OPENCLAW_GATEWAY_TOKEN`、`OPENCLAW_GATEWAY_PASSWORD`；非回环的反向代理可设 `gateway.auth.mode: "trusted-proxy"` | 要远程连 Gateway |
| Gateway | `gateway.publicOrigin` | 配置后且 Control UI 启用时，聊天通知里带一个跳进 Control UI 的 Inspect 链接 | 想从通知点进运行记录 |
| Gateway | `commands.restart` | 默认启用；`false` 阻断外部发来的 `SIGUSR2` 重启 | 不想让信号重启 |
| Gateway | `discovery.mdns.mode` | `minimal`（默认）、`full` | `full` 才对外发布 `sshPort` 和 `cliPath` |
| Agent | `agents.defaults.workspace`、`agents.entries.*.workspace` | agent 唯一的工作目录 | 多 agent 各用一个目录 |
| Agent | `agents.defaults.timeoutSeconds` | 每次模型尝试的预算，默认 48 小时 | 工作流确实需要别的预算 |
| Agent | `agents.defaults.skipBootstrap` | `true` 完全不创建引导文件 | 工作区已预置好 |
| Agent | `agents.defaults.contextInjection` | `"never"` 不再自动注入 `AGENTS.md` 这类工作区文件 | 一次性运行不要这份上下文 |
| Agent | `agents.defaults.sandbox` | 见第 8 节；`mode` 默认 `off` | 要隔离执行 |
| Agent 运行时 | `agentRuntime.id` | 按模型和 provider 限定；未设或 `default` 为 `auto` | 要钉死某个 harness |
| 会话 | `session.dmScope` | `main`（默认）、`per-peer`、`per-channel-peer`、`per-account-channel-peer` | 多人共用一个机器人 |
| 会话 | `session.groupScope` | `per-group`（默认）、`main` | 想让群共享主会话上下文 |
| 记忆 | `memory.search.provider`、`memory.search.extraPaths` | embedding 提供方；工作区之外的索引目录 | 换 embedding、扩大召回范围 |
| 记忆 | `agents.entries.<id>.memory.search.rememberAcrossConversations` | `true` 或 `false`，显式值总是赢 | 跨对话回忆 |
| 技能 | `skills.load.extraDirs`、`skills.limits.maxSkillFileBytes` | 额外的技能目录；技能文件的大小上限 | 技能不在约定目录 |
| Hooks | `hooks.internal.enabled`、`hooks.internal.entries` | 总开关与按名启用 | 见第 10 节 |
| 自动化安全 | `cron.webhookSsrfPolicy.allowedHostnames` | 精确主机名或 IP 的豁免列表 | webhook 接收端在内网 |
| 自动化安全 | `cron.webhookSsrfPolicy.dangerouslyAllowPrivateNetwork` | `true` 时放宽；不设保持严格 | 几乎不要用 |
| 每个任务的投递 | `delivery.channel`、`delivery.to`、`delivery.accountId`、`delivery.threadId` | 渠道、目标、账号、话题 | 结果送不到人 |
| 每个任务的访问级别 | `cyberAccessProgram` | `standard`、`daybreak_blue`、`daybreak_red`，`null` 表示清除 | 要钉任务的访问级别 |
| 资源包 | `package.json` 的 `openclaw` 键 | `extensions`、`skills`、`prompts`、`themes` 四类 | 自己打资源包 |

### 6.6 带着走一遍：把单人默认改成多人共用

拿一个真实的变更走完整流程：一个飞书机器人从「只有我自己用」变成「小组里几个人都能私聊它」。默认的 `session.dmScope` 是 `main`，所有人的私信都汇到 agent 的同一个主会话。人多之后，这既是上下文互相污染的问题，也是信任边界的问题。

1. 先看当前值和体检结论：

```bash
openclaw config get session.dmScope
openclaw security audit
```

   审计在「多个私信发送者共享主会话」时会给出警告，并推荐共享收件箱用 `session.dmScope="per-channel-peer"`，多账号的渠道用 `per-account-channel-peer`。

2. 改。官方文档里针对多账号的写法是：

```bash
openclaw config set session.dmScope per-account-channel-peer
```

3. 确认写进去了：

```bash
openclaw config get session.dmScope
```

   这个键要不要重启才生效，对照 6.4 说的那两类判断；拿不准就 `openclaw gateway restart`，再看 `openclaw gateway status --deep`。

4. 回头再跑一次 `openclaw security audit`，看那条警告消失没有。

第 1 步和第 4 步不是装饰。配置体系给了你四种改法，但只有审计会告诉你「改之前问题在哪、改之后问题还在不在」。先看后改、改完复核，是这本指南一以贯之的做法。

## 7. 技能与记忆

技能回答「agent 会做什么」，记忆回答「agent 知道什么」。两者在 OpenClaw 里都不是黑盒：技能是从几个目录里加载的 `SKILL.md`，记忆是写在工作区里的纯 Markdown 文件。官方在记忆架构页的第一条设计原则就是 No hidden state：模型只记得被写到文件里的东西，每一个记忆面都可以用文本编辑器查看和修改。下面分开讲。

### 7.1 技能从哪里来

技能属于「资源」，和 extensions、prompts、themes 并列，由资源包在 `package.json` 里声明，形如 `skills/*.md`；没声明就回落到约定目录 `skills/`。可复用的技能实现和会话存储契约在 `@openclaw/agent-core` 里。落到一个具体的 agent 身上，技能按下面的顺序加载，前面的优先级高：

| 顺序 | 位置 | 说明 |
|---|---|---|
| 1 | `<workspace>/skills` | 这个 agent 的工作区 |
| 2 | `<workspace>/.agents/skills` | 项目级的 agent 技能 |
| 3 | `~/.agents/skills` | 个人的跨项目技能 |
| 4 | `~/.openclaw/skills` | 托管的共享目录 |
| 5 | Bundled | 随安装包自带 |
| 6 | `skills.load.extraDirs` | 额外的技能目录 |

这张表解决的是「同一个名字的技能，哪个说了算」。顺序从「离当前 agent 最近」排到「全局共享」，所以你可以在工作区里放一个同名技能，覆盖掉共享目录里的版本，而不用动全局。

两个细节。技能根目录下可以有分组子目录，比如 `<workspace>/skills/personal/foo/SKILL.md`，对外暴露的名字仍然是 frontmatter 里的 `foo`，不带路径。技能还可以被配置或环境变量门控（见官方 Gateway configuration 里的 `skills` 一节）。加载的时机是每一轮：agent 循环在调用内置运行时之前会先加载一份技能快照。由此可以推出，这一轮中途装上的技能，要到下一轮才可见。

还有一条常被混淆：`AGENTS.md` 里的 `## Tools` 一节不决定有哪些工具，它只是你希望工具怎么被用的说明。决定「有哪些技能」的同样是上面这些目录，不是提示词里的某句话。

### 7.2 用命令行管技能

下面这张表解决的是「技能怎么装、装到哪、怎么确认它真的可用」。先记住一条默认值：`install`、`update`、`verify` 默认作用于当前工作区的 `skills/` 目录，加 `--global` 才作用于共享的托管目录。

| 命令 | 作用 |
|---|---|
| `openclaw skills list` | 列出技能；`--eligible` 只列当前可用的，`--agent <id>` 指定 agent，`--json` 机器可读 |
| `openclaw skills info <name>` | 看一个技能的详情 |
| `openclaw skills check` | 调试缺失的二进制、环境变量、配置 |
| `openclaw skills search "calendar"` | 搜 ClawHub；`--limit 20 --json` |
| `openclaw skills install @owner/<slug>` | 从 ClawHub 装；可带 `--version <version>`、`--force`、`--agent <id>`、`--global` |
| `openclaw skills install git:owner/repo@main` | 克隆一个不受托管的 Git 技能 |
| `openclaw skills install ./path/to/skill --as custom-name` | 复制本地技能目录并改名 |
| `openclaw skills update @owner/<slug>`、`openclaw skills update --all` | 更新 ClawHub 跟踪的安装 |
| `openclaw skills verify @owner/<slug>` | 向 ClawHub 核验；`--json`、`--version`、`--tag`、`--card` |

三种来源的信任模型不一样，选错的代价也不一样。`@owner/<slug>` 是 ClawHub 上的原生技能，装之前有审计结果可看；`git:` 是你自己在管的仓库，没有人替你扫；`./path` 是本地目录。后两种在复制之前会先检查根目录的 `SKILL.md` 能不能按同一套内容规则加载：frontmatter 里要有 `description`，文件不能超过 `skills.limits.maxSkillFileBytes`。检查不过，复制就不会开始。

`list`、`info`、`check` 有一个和直觉相反的行为：它们向选中的 Gateway 请求权威的技能清单，而不是读本机目录。配置了远程 Gateway 或显式的 `OPENCLAW_GATEWAY_URL` 时，不会回落到客户端本地的技能清单，地址缺失、连接失败、认证错误都会原样暴露出来；只有隐式选择的本地 Gateway 不可用时才回落。工作区类的命令解析目标工作区的顺序是：`--agent <id>`，然后是当前工作目录（如果它落在某个已配置的 agent 工作区里），最后是默认 agent。反过来，这三个只读命令在配置有无关错误时仍然可用，方便你一边修配置一边看技能；安装和其它变更则要求配置有效。

装第三方技能之前看一眼审计。ClawHub 给每个发布一个审计状态和一个风险等级，两者回答的是不同的问题。

| 审计状态 | 含义 |
|---|---|
| `Pass` | 没有发现低风险以上的明显问题 |
| `Review` | 安装前先读发现项；发布本身可能仍然正当 |
| `Warn` | 格外小心，发现了高影响的顾虑或警告信号 |
| `Malicious` | 不要安装 |
| `Pending` | 审计还没完成 |
| `Error` | 审计没能完成 |

| 风险等级 | 含义 |
|---|---|
| `Low` | 很少有敏感权限或用户影响 |
| `Medium` | 有实质权限，比如账号访问或数据修改 |
| `High` | 高影响权限、严重发现项，或恶意信号 |

风险等级问的是「这东西有多大权力」，审计状态问的是「我该拿这个结果怎么办」。一个会发内容的技能显示 `Review` 加 `Medium`，不代表它恶意，只代表它的权力和用途相称、但确实能动账号。官方的提醒是：`Pass` 让人安心，但不能替代你自己的判断，尤其是对能发布内容、改数据、执行命令、读文件、碰生产系统的工具。

### 7.3 记忆分层：五个面，信任级别不同

记忆不是一个大文件。OpenClaw 默认的记忆插件 Memory Core 用纯文件加一个 SQLite 索引，分成五层，各层的写入者、信任级别和注入方式都不一样：

| 层 | 载体 | 谁写 | 什么时候进上下文 |
|---|---|---|---|
| 指令 | `AGENTS.md` 和工作区的指令文件 | 只有人 | 总是，会话开始时 |
| 精选核心 | `MEMORY.md`、`USER.md` | dreaming 整理；用户直接要求 | 会话开始时，前提是来源可信；有预算 |
| 情景 | `memory/YYYY-MM-DD.md` 每日笔记、会话 transcript | agent 工作时；记忆刷写；transcript 采集 | 被召回时；不在会话开始时 |
| 预期 | standing intents（SQLite）和 cron 任务 | `intent` 工具；定时任务 | 只在触发条件满足时 |
| 复查 | `DREAMS.md`、dreaming 报告 | dreaming 的各个阶段 | 从不；给人看的 |

这张表解决的是「这件事该写到哪个文件」。最重要的一条边界在精选核心和情景之间：精选文件很小，来源可信时通常就在上下文里，而且只能经过有门槛的整理写进去；情景文件很大、适合追加，靠搜索工具或 Active Memory 取回，不在会话开始时加载。任何内容不经过提升闸门，不能从情景层进入精选层。

为什么要卡这么死？官方的五条设计原则里有三条是直接原因。一是 Writing is the hard part：在笔记文件上做检索，效果比很多重得多的设计并不差，真正让记忆系统退化的是写入时的筛选不可靠，所以 OpenClaw 把整理从忙碌的回复路径上挪到专门的后台过程。二是 The write path is the security boundary：对记忆做内容级扫描，抓不住被投毒的事实，所以它在写入时强制来源检查，用结构性的门槛拦住提升，而不是事后去甄别坏记忆。三是 Failures never block replies：回复路径上的每一步记忆操作都有超时、兜底或两者兼有，记忆子系统挂了只会降低召回质量，不会吃掉一轮对话。

### 7.4 四个记忆文件怎么分工

下面这张表解决的是「打开编辑器，我该往哪个文件里写」。

| 文件 | 放什么 | 怎么加载 |
|---|---|---|
| `USER.md`（可选） | 稳定的偏好、沟通风格、关系、进行中的项目，写成指令 | 会话开始时加载，单独一份小预算 |
| `MEMORY.md` | 长期记忆：持久的非画像事实和决定 | 会话开始时加载 |
| `memory/YYYY-MM-DD.md` 或 `memory/YYYY-MM-DD-<slug>.md` | 每日笔记：运行上下文和观察 | 今天和昨天的日期笔记在裸的 `/new` 或 `/reset` 时自动加载；其余靠搜索 |
| `DREAMS.md`（可选） | 梦境日记和 dreaming 整理的摘要 | 不注入，给人复查 |

写 `USER.md` 的规矩是：写成当前生效的祈使句，不带日期和状态元数据；偏好变了就原地替换，不要留下互相矛盾的指令；有价值的带日期的历史放进每日记忆。`MEMORY.md` 是紧凑、经过筛选的一层，不是原始 transcript、流水账或穷尽的归档。每日笔记才是工作层：详细的记录、观察、会话摘要和以后可能还有用的原始上下文；它们会被 `memory_search` 和 `memory_get` 建索引，但不会每一轮都注入。

想让 agent 记住什么，直接告诉它就行，比如「记住我偏好 TypeScript」，它会写到合适的文件。随时间推移，每日笔记里有用的材料由默认的 dreaming 整理过程提炼进 `MEMORY.md`。有一条容易误解：默认的心跳提示词自己不做任何记忆维护。

三个会咬人的地方：

- 每日记忆的维护要求文件是合法的 UTF-8。解码失败时，操作会在重写该文件之前停下。保留原件，把副本转成 UTF-8 再重试。
- `MEMORY.md` 超过引导文件的预算时，磁盘上的文件原样保留，被截断的是注入到上下文里的那份副本。这是信号，不是故障：该把细节挪进 `memory/*.md`，只在 `MEMORY.md` 里留一份持久的摘要，或者调高引导限额。用 `/context list`、`/context detail` 或 `openclaw doctor` 看原始大小和注入大小。
- 来源不可信的文件会被排除。Gateway 对每个被排除的文件、每个进程只记一条警告，文案是 `excluding MEMORY.md from automatic memory context: memory provenance is untrusted`；`openclaw doctor` 会列出每个被排除的 `MEMORY.md`、`USER.md`，以及它最后一次被记录的写入所在的时间和会话。这条记录只保留最近一次被跟踪的写入，所以它指认的会话可能晚于导致隔离的那一次。

### 7.5 召回怎么发生：两级车道

记忆分两层看。第一层是 README 的承诺：状态、记忆和凭据都在你的硬件上。第二层是会话里实际发生的上下文管理，由内置的运行时 hook 负责，官方点名三个：压缩保护、压缩指令、上下文裁剪。在这一层之下，回复之前的记忆召回走两条车道，先走便宜的，不够再走贵的。

**第一条：规则触发的召回。** 内置的记忆引擎默认把索引存在每个 agent 自己的 SQLite 数据库里，不需要额外依赖。它提供关键词检索（SQLite FTS5，BM25 打分）、向量检索、把两者合起来的混合检索，按相关性、新近程度和写入时的重要性排序，并且默认对混合结果做 MMR 去重。对中文用户有一条很实际：它通过 trigram 分词支持中日韩文字。没有配 embedding 提供方时，只有关键词检索可用。

**第二条：Active Memory 的深度召回。** 当消息在问过去的事，而第一条车道没有找到强匹配的可信触发，才启动一个阻塞的召回子 agent 去搜得更深。默认模式 `escalate` 就是这个意思：普通回复保持快，难的问题才花一次阻塞的模型调用。

```text
用户消息 → 规则触发的召回
  强的可信匹配 → 注入有界的隐藏上下文 → 主回复
  弱或为空 → 判断是不是在回忆
     不是 → 注入一条有界的召回结果说明 → 主回复
     是   → Active Memory 深度召回子 agent
              返回 NONE        → 主回复
              不可用           → 注入召回结果说明 → 主回复
              返回相关摘要     → 注入有界的隐藏上下文 → 主回复
```

子 agent 只能调用配置好的记忆召回工具。查询和可用记忆之间的关联很弱时，它返回 `NONE`，主回复照常进行、不带额外上下文。故意跳过和召回不可用，只加一条固定的、有界的结果说明，不暴露 provider 的错误。

Active Memory 是对话增强，不是平台级的推理能力。它在 Control UI 和 WebChat 的持久会话、以及其它交互式渠道的持久会话上运行；无头的一次性运行、心跳和后台运行、子 agent 和内部辅助执行，都不运行。会话间的消息和子任务的完成投递也不运行，即使它们出现在可见的对话里。官方给的适用判断是：会话是持久的、面向用户的，agent 有值得搜的长期记忆，连续性比提示词的确定性更重要。它不适合自动化、内部 worker、一次性的 API 任务，以及任何「悄悄加上个性化」会让人意外的场合。

**怎么打开。** 个人用的 agent 只需要一个按 agent 的设置：

```json5
{
  agents: {
    entries: {
      personal: {
        memory: {
          search: {
            rememberAcrossConversations: true,
          },
        },
      },
    },
  },
}
```

个人安装上这个设置默认是开的，条件是全局 `session.dmScope` 没设或为 `main`，并且没有绑定覆盖它；任何配置了的私信隔离都会让它默认关闭。显式的 `true` 或 `false` 总是赢。开启后，OpenClaw 给这个 agent 的会话 transcript 建索引，并在符合条件的私信回复之前跑一次 Active Memory 检索，可以读同一个 agent 其它私信对话里的相关片段，但排除正在回答的这一段。

隐私边界是固定的，这四条值得抄下来：

- 私信和持久的显式 UI 会话可以互相回忆。
- 群和频道既不是回忆的来源，也不是回忆的目的地。
- 别的 agent 的 transcript 永远不合格。
- 元数据不足的未知或已归档 transcript 会被拒绝。

它也不会合并 transcript、不改会话 key 或投递路由、不放宽 `tools.sessions.visibility`、不授予更宽的 `sessions_*` 工具权限。

要更细的控制，走插件配置。官方给的高级安全起步配置贴进 `openclaw.json` 即可：插件打开、只作用于 `main`、只在私信会话、模型继承会话。`modelFallback` 只在没有显式或继承的模型解析出来时才用，按你可用的模型填。

```json5
{
  plugins: {
    entries: {
      "active-memory": {
        enabled: true,
        config: {
          enabled: true,
          mode: "escalate",
          agents: ["main"],
          allowedChatTypes: ["direct"],
          modelFallback: "google/gemini-3-flash",
          queryMode: "recent",
          promptStyle: "balanced",
          timeoutMs: 15000,
          maxSummaryChars: 220,
          persistTranscripts: false,
          logging: true,
        },
      },
    },
  },
}
```

下面这张表解决的是「每个旋钮拧到哪」。所有配置都在 `plugins.entries.active-memory` 下。

| 键 | 取值 | 默认 | 何时动它 |
|---|---|---|---|
| `enabled` | `boolean` | — | 插件本身的总开关 |
| `config.mode` | `escalate`、`always`、`off` | `escalate` | `always` 每个符合条件的回合都跑；`off` 只关深度召回，不卸载插件 |
| `config.agents` | `string[]` | — | 哪些 agent id 可以用 |
| `config.allowedChatTypes` | `direct`、`group`、`channel`、`explicit` | `["direct"]` | 想在群里也用，要显式加 |
| `config.allowedChatIds`、`config.deniedChatIds` | `string[]` | — | 按会话放行或拒绝；拒绝名单优先 |
| `config.model` | `string` | 未设则继承当前会话模型 | 给召回单独钉一个模型 |
| `config.queryMode` | `message`、`recent`、`full` | — | 子 agent 能看到多少对话 |
| `config.promptStyle` | `balanced`、`strict`、`contextual`、`recall-heavy`、`precision-heavy`、`preference-only` | `recent` 模式下是 `balanced` | 决定返回记忆时多积极或多严格 |
| `config.toolsAllow` | `string[]` | 内置记忆是 `memory_search`、`memory_get` | 换了记忆 provider |
| `config.thinking` | `off`、`minimal`、`low`、`medium`、`high`、`xhigh`、`adaptive`、`max` | `off` | 召回在回复路径上，多想一秒用户就多等一秒 |
| `config.fastMode` | `boolean` 或 `"auto"` | 未设则继承 | 只改召回子 agent 的快模式 |
| `config.promptOverride`、`config.promptAppend` | `string` | — | 逃生口，不建议常规使用 |

几条边界。`toolsAllow` 是上限，不是授权：召回开始前，这些名字还要过父 agent 最终确定的工具策略。通配符、`group:*` 和核心 agent 工具（`read`、`exec`、`message`、`web_search` 这类）会被静默过滤掉。要放宽一个限制性的 profile，用显式的 `tools.alsoAllow`，但这些授权同时也会给父 agent 这些工具，不是只给召回用的。配置的工具一个都不可用，或者子 agent 运行失败，这一轮就跳过召回，主回复照常继续。

想临时关掉，在会话里发 `/active-memory off`，两条定向路径都对这一段对话暂停。想在对话里看它到底跑没跑，开 `/verbose on` 和 `/trace on`。`config.mode: "always"` 是旧行为；`off` 之后，规则触发的那条车道仍然可用。

### 7.6 记忆的命令行

下面这张表解决的是「记忆出问题时从哪查」。命令由 bundled 的 `memory-core` 插件提供，`plugins.slots.memory` 默认选中它；换了别的记忆插件，它们有自己的命令空间。

| 命令组 | 作用 | 对 Gateway 的要求 |
|---|---|---|
| `openclaw memory status` | 看索引的覆盖情况 | — |
| `openclaw memory search` | 语义检索，走本地 Gateway | Gateway 运行中也可以 |
| `openclaw memory index`、`reset` | 建索引、重置 | 要求本地 Gateway 已停止 |
| `openclaw memory forget` | 按来源删除记忆 | 要求本地 Gateway 已停止 |
| `openclaw memory promote`、`promote-explain` | 把召回的短期记忆提升进 `MEMORY.md` | 要求本地 Gateway 已停止 |
| `openclaw memory session-backfill` | 回填会话 | 走本地 Gateway；带 `--rem` 或 `--archive-files` 时要求停止 |

Gateway 拥有状态目录时，那些要求停止的命令会在打开存储之前拒绝执行。顺序是：通过服务的 owner 停掉 Gateway，跑命令，再启动。不要绕过它，这是在保护状态库的唯一写者。

换 embedding 提供方，只需指明 provider：

```json5
{
  memory: {
    search: {
      provider: "openai",
    },
  },
}
```

默认就是用 OpenAI 的 embedding：只要配了 `OPENAI_API_KEY` 或 `models.providers.openai.apiKey`，向量检索不用任何额外的记忆配置就能用。想完全本地化，装官方的 llama.cpp provider，再把 `local.modelPath` 指到一个 GGUF 文件：

```bash
openclaw plugins install @openclaw/llama-cpp-provider
```

```json5
{
  memory: {
    search: {
      provider: "local",
      fallback: "none",
      local: {
        modelPath: "~/.openclaw/models/llama.cpp/hf_ggml-org_embeddinggemma-300m-qat-Q8_0.gguf",
      },
    },
  },
}
```

语义检索有 30 秒的工具期限。到期时如果记忆文件里的关键词匹配已经就绪，`memory_search` 会带着部分结果返回，并附一条部分结果的警告。

### 7.7 和定时任务直接相关的一条

`announce` 投递成功后，OpenClaw 会往目的聊天的 transcript 里写一条 assistant 消息，让下一次回复能把它当上下文用。所以一个每天跑的巡检任务，前一天的结果会自然进入第二天的对话上下文。反过来，心跳和后台运行不运行 Active Memory，所以别指望一个无人值守的任务自己去「想起」很久以前的偏好；它需要的背景要么在精选层里，要么写在任务的提示词里。

## 8. 安全与沙箱

README 的 Security 一节只有四句话，但每一句都是硬约束：

1. 把入站消息当不可信输入。
2. 支持私信的渠道，默认对未知发送者做配对。批准一个配对请求用 `openclaw pairing approve <channel> <code>`。
3. 主会话的工具直接跑在主机上，除非你配置沙箱。
4. 连接其他用户或把 Gateway 远程暴露之前，先读完安全指南、暴露处置手册和沙箱指南。

第三句最容易漏。装好之后 agent 默认能动你的主机文件，这在「只有我自己用」时是便利，一旦接进群聊或暴露端口就是事故源。

这四句话背后是一个明确的定位：OpenClaw 默认的信任模型是个人助手，一个操作者，不是面向敌意多租户的隔离。安全审计在配置看起来像多人入口时（开放的私信或群策略、配置了群目标、通配的发送者规则）会专门发一条 `security.trust_model.multi_user_heuristic` 提醒这件事。所以这一节的顺序是：先管谁能进来，再管进来的人各自能看到什么，然后是出站和凭据，最后才是工具在哪里执行。

### 8.1 入站的三道闸

一条消息要触发 agent，要过三道互相独立的闸。任何一道没过，后面都轮不到。下面这张表解决的是「消息进不来，该查哪一道」。

| 闸 | 管什么 | 主要的键 |
|---|---|---|
| 访问策略 | 谁能私聊、哪些群能用 | `channels.<channel>.dmPolicy`、`allowFrom`、`groupPolicy`、`groupAllowFrom`、`groups` |
| 提及门控 | 在群里要不要 @ 才响应 | `requireMention`，以及聊天里的 `/activation` |
| 绑定 | 这条消息交给哪个 agent | `bindings[].agentId`、`match` |

绑定要单独说清楚，因为它最容易被误解成授权：绑定只选 agent，不创建渠道账号，也不授予访问。它只在渠道已经按自己的配对、白名单和账号规则接受了消息之后才被查阅。把一个陌生人绑到某个 agent 上，不会让他多任何权限。

以飞书为例看第一道闸。`channels.feishu.dmPolicy` 默认是 `pairing`：

| 值 | 行为 |
|---|---|
| `pairing` | 未知用户收到一个配对码，用命令行批准 |
| `allowlist` | 只有 `allowFrom` 里列出的用户能聊 |
| `open` | 公开私信；配置校验要求 `allowFrom` 里包含 `"*"`，非通配的条目仍然会收窄范围 |

```bash
openclaw pairing list feishu
openclaw pairing approve feishu <CODE>
```

群是另一套。`channels.feishu.groupPolicy` 默认 `allowlist`，取值 `open`、`allowlist`、`disabled`。allowlist 模式下，要么把群的 ID 放进 `groupAllowFrom`，要么在 `groups.<chat_id>` 下显式配一条；显式的条目不能越过 `groupPolicy: "disabled"`；`groups.*` 下的通配默认值只负责配置匹配到的群，本身不放行任何群。

```json5
{
  channels: {
    feishu: {
      groupPolicy: "allowlist",
      // Group IDs look like: oc_xxx
      groupAllowFrom: ["oc_xxx", "oc_yyy"],
    },
  },
}
```

第二道闸的默认值随策略变。飞书的 `requireMention` 默认要求 @，唯一例外是生效的群策略是 `"open"` 时，那里默认是 `false`，为的是让带不了提及的消息（比如图片）也能到达 agent。要显式覆盖就写 `true` 或 `false`；按群覆盖写在 `channels.feishu.groups.<chat_id>.requireMention`。纯广播的 `@all` 和 `@_all` 不算对机器人的提及；一条消息同时 @ 了所有人和机器人，仍然算提及了机器人。机器人自己发起的话题可以单独放开：`requireMentionInBotThreads: false` 接受这些话题里不带 @ 的后续消息。它只对当前机器人真正拥有根消息的话题生效，别人开的话题、普通的引用回复保持原规则。

官方把群消息的处理流程写成五行，照着读就能定位「群里没反应」是卡在哪一行：

```text
groupPolicy? disabled -> drop
groupPolicy? allowlist -> group allowed? no -> drop
requireMention? yes -> mentioned? no -> store for context only
mention/reply/command/DM -> user request
always-on group chatter -> user request, or room event when configured
```

第三行值得多看一眼：没有 @ 的群消息没有被丢掉，而是只存下来当上下文。这解释了一个常见的困惑：机器人「看见了」群里的讨论但不出声，是设计如此。

**同一批人，多个渠道。** 同一组人要在几个渠道里都被允许，不要每个渠道抄一遍名单。用 `accessGroups` 定义一次，再在白名单里用 `accessGroup:<name>` 引用：

```json5
{
  accessGroups: {
    operators: {
      type: "message.senders",
      members: {
        "*": ["global-owner-id"],
        discord: ["discord:123456789012345678"],
        telegram: ["987654321"],
        whatsapp: ["+15551234567"],
      },
    },
  },
  channels: {
    discord: {
      dmPolicy: "allowlist",
      allowFrom: ["accessGroup:operators"],
    },
    telegram: {
      dmPolicy: "allowlist",
      allowFrom: ["accessGroup:operators"],
    },
  },
}
```

`"*"` 下的条目对引用这个组的每个渠道都检查，渠道名下的条目只在该渠道匹配时检查。组本身不授予任何东西，只有白名单字段引用它时才有意义。OpenClaw 不会在渠道之间换算发送者 ID：同一个人在 Telegram 和 Discord 上是两个 ID，就要在对应的渠道键下各列一个。能引用组的路径包括 `channels.<channel>.allowFrom`、`groupAllowFrom`，以及复用同一套发送者匹配规则的按房间白名单。当前接入这套共享助手的渠道里有飞书和 QQ 机器人。

### 8.2 会话作用域就是信任边界

谁能发消息只是第一半。另一半是：进来的消息汇到哪个会话。默认的 `session.dmScope` 是 `main`，所有渠道的私信都汇到 agent 的主会话，会话 key 形如 `agent:<agentId>:main`。一个人自用，这是最顺的配置，`USER.md`、`SOUL.md`、`MEMORY.md` 都会自动加载。几个人共用一个机器人，这就意味着 A 说的话会成为 B 那一轮的上下文。

下面这张表解决的是「私信该按什么粒度分会话」。

| `session.dmScope` | 行为 | 适合 |
|---|---|---|
| `main` | 每个人的私信都映射到 agent 的主会话（默认） | 单用户机器人，要引导文件自动加载 |
| `per-peer` | 每个对方一个会话，不分渠道 | 只按发送者身份隔离 |
| `per-channel-peer` | 每个「渠道 + 用户」一个会话 | 公开的多用户机器人，要更强的隔离 |
| `per-account-channel-peer` | 每个「账号 + 渠道 + 用户」一个会话 | 多账号机器人，要账号级的会话隔离 |

选错的代价可以量化。选 `main` 而实际是多人共用，得到的是「合作式共享收件箱」，所有人的对话互相可见；官方说得很直白，这是共享收件箱的加固，不是给互不信任的操作者做的隔离，那种情况要用分开的 Gateway（或分开的系统用户、主机）来切分信任边界。选细了而实际只有一个人，代价是引导文件不再自动加载，要手工管理。

群默认按群隔离：`session.groupScope` 默认 `per-group`，会话 key 是 `agent:<agentId>:<channel>:group:<id>` 或 `agent:<agentId>:<channel>:channel:<id>`。Slack 和 Discord 的话题在 key 后面加 `:thread:<threadId>`，Telegram 的论坛话题在群的 key 里嵌 `:topic:<topicId>`，比如 `agent:main:telegram:group:-1001234567890:topic:42`。把它设成 `main`，所有非私信的对方都汇进主会话，安全审计会发 `security.trust_model.group_scope_main`：每个匹配到的房间的所有成员共享同一份上下文，只留给可信的房间。

还有一条默认就有的保护。`session.dmScope` 是 `main` 时，如果 `allowFrom` 里恰好只有一个非通配条目、并且能归一化成具体的发送者 ID，OpenClaw 会把它推断成钉住的 owner；不匹配这个 owner 的私信进来，仍然会记录会话元数据，但不会覆盖主会话的 `lastRoute`。否则随便一个人发条私信，主会话的回程路由就被改掉了。

### 8.3 机器人互聊的回环保护

把 OpenClaw 接进有别的机器人的群，要考虑两个机器人互相触发。OpenClaw 可以接受其它机器人写的消息：Discord、Mattermost、Slack 默认在正常的提及和访问规则下接受，显式的 `allowBots: false` 仍然可以关掉由机器人触发的回合。

成对回环保护是一道滑动窗口的限流。核心的入站回复 runner 把每个渠道的入站事件归一成账号或作用域、会话 id、发送方机器人 id、接收方机器人 id 这几项事实，双向追踪同一对参与者（A 到 B 和 B 到 A 算同一对），超预算之后在冷却期内压制这一对。下面这张表解决的是「阈值调到哪」。

| 键 | 默认 | 含义 |
|---|---|---|
| `enabled` | `true` | 对支持它的渠道启用 |
| `maxEventsPerWindow` | `20` | 一对机器人在窗口内最多交换多少事件 |
| `windowSeconds` | `60` | 滑动窗口长度 |
| `cooldownSeconds` | `60` | 超预算后的压制时长 |

它不影响人写的消息、单机器人部署、自发消息的过滤，以及低于预算的机器人回复。慢速的交换只要在预算之内，可以一直继续，所以它是限流，不是「禁止机器人对话」。

在 `channels.defaults.botLoopProtection` 设一次，就是所有支持渠道的共同基线；飞书有意只用这份共享基线。支持逐级覆盖的渠道按「最窄优先」叠在上面：房间或空间级、账号级、渠道级，然后才是共享默认，最后是内置默认。只有当你的渠道策略有意允许机器人之间不受抑制地对话时，才设 `enabled: false`。

### 8.4 出站与凭据

自动化 webhook 另有一道独立的闸。所有出站的自动化 webhook 都走严格的 SSRF 防护，回环、私有、链路本地目标默认一律拒绝。只放行你信任的那一个接收端：

```json5
{
  cron: {
    webhookSsrfPolicy: {
      allowedHostnames: ["127.0.0.1"],
    },
  },
}
```

`dangerouslyAllowPrivateNetwork: true` 只有在「每一个配置了的自动化 webhook 都可以访问可信的内网服务」时才用。

每个任务还可以单独钉访问级别：`openclaw automations add --access standard` 把任务钉在 Standard，`openclaw automations edit <jobId> --access daybreak_blue` 改它，`--clear-access` 清除覆盖。三条边界：保存一个选择不等于授予访问，任务运行时当前的 role、account、model 和 runtime 授权仍然生效；OpenAI 的 CLI 运行时拒绝显式的 Daybreak；带显式访问级别的任务以私有的 `accessAgentTurn` 载荷类型保存，不认识这个类型的旧版本会把它隔离起来，而不是悄悄继承另一个访问级别。

Gateway 自身默认不暴露。默认的绑定模式是 `loopback`，认证默认必需：共享密钥用 `gateway.auth.token` 或 `gateway.auth.password`（或环境变量 `OPENCLAW_GATEWAY_TOKEN`、`OPENCLAW_GATEWAY_PASSWORD`），非回环的反向代理部署可以用 `gateway.auth.mode: "trusted-proxy"`。绑定到回环之外而又没有认证，启动会被拦下。有一条部署时的例外：在检测到的容器环境里，生效的默认值是 `auto`，解析成 `0.0.0.0` 以便端口转发，除非 Tailscale 的 serve 或 funnel 在用，那时始终强制 `loopback`。把 Gateway 放进容器，等于默认换了绑定模式，这是自己要心里有数的。

凭据不要明文写在配置里。渠道的密钥字段接受 SecretRef，比如 Discord 的 token 可以指向一个环境变量：

```json5
{
  channels: {
    discord: {
      enabled: true,
      token: { source: "env", provider: "default", id: "DISCORD_BOT_TOKEN" },
    },
  },
}
```

如果 Gateway 作为托管服务在后台运行，要把这个环境变量放进服务能读到的地方，比如 `~/.openclaw/.env`，服务重启后才能解析这个引用。

入站的 HTTP hooks 另有一组检查：`hooks.token` 不能复用 Gateway 的共享密钥，也不能太短；`hooks.path` 不能是 `/`；`hooks.defaultSessionKey` 要设；`hooks.allowedAgentIds` 不要不设限；请求里的 `sessionKey` 覆盖要么关掉，要么配 `hooks.allowedSessionKeyPrefixes`。复用了的 token 用 `openclaw doctor --fix` 轮换，再通知外部调用方换新 token。

最后是一条容易被当成小事的：内部 hook 是受信任的代码，不是沙箱脚本。它带着 Gateway 进程的文件系统、网络和环境访问权限运行。启用之前读一遍代码，尤其是来自工作区或下载包的。

### 8.5 沙箱：让工具不在主机上跑

沙箱配置全部在 `agents.defaults.sandbox` 下。下面这张表解决的是「沙箱套在谁身上、用什么实现、能碰多少宿主机」。

| 字段 | 取值 | 默认 | 何时动它 |
|---|---|---|---|
| `mode` | `off`、`non-main`、`all` | `off` | `non-main` 只沙箱非主会话；要连主会话一起就 `all` |
| `backend` | `docker`、`openshell`、`podman`、`ssh` | `docker` | 本机没有容器运行时，或想放到另一台机器 |
| `scope` | `session`、`agent`、`shared` | `agent` | 想每个会话一个干净环境就 `session` |
| `workspaceAccess` | `none`、`ro`、`rw` | `none` | 要读真实工作区就 `ro` |
| `workspaceRoot` | 路径 | `~/.openclaw/sandboxes` | 按作用域生成的工作区放在哪 |
| `docker.image` | 镜像 | `openclaw-sandbox:trixie-slim` | 要自己钉镜像 |
| `docker.network` | Docker 的网络模式 | `none` | 沙箱里要出网 |
| `docker.readOnlyRoot` | `boolean` | `true` | — |
| `docker.user`、`docker.capDrop` | 运行身份与能力 | `1000:1000`、`["ALL"]` | — |
| `docker.pidsLimit` | 整数 | `1024` | 进程数不够用 |
| `docker.memory`、`docker.memorySwap`、`docker.cpus` | 资源上限 | `1g`、`2g`、`1` | 任务重 |
| `docker.setupCommand` | 命令 | — | 镜像里缺依赖，比如装 `git`、`curl`、`jq` |
| `docker.binds` | 挂载列表 | — | 要把宿主机的目录挂进去 |
| `ssh.target` | `user@host[:port]` | — | 用 `ssh` 后端 |
| `ssh.workspaceRoot` | 远端的绝对路径 | `/tmp/openclaw-sandboxes` | — |
| `prune.idleHours`、`prune.maxAgeDays` | 整数 | `24`、`7` | 磁盘占用 |

官方特意说明：示例里的这些默认值是 OpenClaw 真正的默认值，不只是示意。也就是说，一个什么都不改的沙箱是没有网络、根文件系统只读、丢掉全部 capability、以 uid `1000` 运行的。这是故意的：默认拿不到的东西，要一样一样显式给回去。

`mode` 默认是 `off`，所以只写 `docker` 那一块不等于开了沙箱。安全审计专门有一条警告：配置了沙箱的 Docker 设置，而沙箱模式是关的。启用之后，非主会话还可以用 `agents.defaults.sandbox.workspaceRoot` 下的按会话工作区，覆盖掉 agent 的默认工作区。

沙箱里能用哪些工具也是一份白名单。官方的配置里，`tools.sandbox.tools.allow` 放行了 `exec`、`process`、`read`、`write`、`edit`、`apply_patch` 和一组 `sessions_*` 工具，`deny` 里挡掉了 `browser`、`canvas`、`nodes`、`cron`、`discord`、`gateway`。注意被挡的有 `gateway`：沙箱里的这一轮不能反过来操控 Gateway。

**带着走一遍：从默认到沙箱生效。**

1. 先确认现状。`openclaw sandbox list` 列出沙箱运行时，带状态、后端、配置是否匹配、存在时长、空闲时长，以及关联的会话或 agent。刚装好的机器上，这张表多半是空的。
2. 打开沙箱。`mode` 从 `off` 改成 `non-main` 或 `all`；要不要动其它的键，看上面的表。
3. 让 agent 跑一轮，运行时会在下一次使用时自动创建。再跑一次 `openclaw sandbox list`，核对后端和作用域。
4. 改了配置、想让运行时按新配置重建，用 `openclaw sandbox recreate`：

```bash
openclaw sandbox recreate --all            # 全部
openclaw sandbox recreate --agent mybot    # 这个 agent 及其子会话
openclaw sandbox recreate --session "agent:main:main"
openclaw sandbox recreate --all --force    # 跳过确认
```

   `--all`、`--session`、`--agent` 三选一，多传少传都不行。

5. 收尾用审计复核：`openclaw security audit`。它的沙箱相关警告还有两条值得看：关了 write、edit 工具却留着 `exec`，而又没有沙箱的文件系统边界；以及开放的私信或群把运行时、文件系统工具暴露在外，却没有沙箱或工作区的保护。

第 4 步有一个硬性前提：重建要求对状态目录的独占离线所有权。Gateway 在运行，命令会在检查或删除任何运行时之前就拒绝。先通过服务的 owner 停掉 Gateway，等所有权释放，再跑。`--force` 只跳过确认，不绕过这项检查。

`ssh` 后端上，重建的分量更重：首次播种之后，远端的工作区就是事实的来源，`recreate` 会删掉所选作用域的远端工作区，下一次运行再从当前的本地工作区重新播种。删之前想清楚远端有没有还没同步回来的东西。

清理是自动的。沙箱裁剪是运行时准备之后的后台整理，最多每五分钟一次；整理循环在回合之间继续，所以空闲时限和最长年龄在一个回合释放运行时之后仍然生效。正被活跃回合或托管的工作区准备持有的运行时和浏览器容器，即使超了时限也会保留。

最后说一条和无头运行有关的默认值。`openclaw agent exec` 在没有配置沙箱时，它的默认值允许在 Gateway 主机上完整执行，只是把文件系统工具限制在 `--cwd` 之内。你配了沙箱，它就继承；`--isolated` 和 `--auth-env-only` 会跳过配置继承、回到上述默认值。所以「在 CI 里用 `agent exec`」不等于「在沙箱里跑」，要沙箱就得配。

## 9. 命令体系

OpenClaw 的命令行按「你要办的事」分组，每组一个顶层子命令。下面这张表解决的是「手头有一件事，该敲哪一组」。后面的章节会反复用到这些命令，这里先给全景。

| 子命令 | 管什么 | 详见 |
|---|---|---|
| `openclaw onboard --install-daemon`、`openclaw configure`、`openclaw setup` | 引导与配置向导 | 第 2、6 节 |
| `openclaw config …` | 按路径读写 `openclaw.json`，打印 schema，校验 | 第 6 节 |
| `openclaw gateway …` | 运行、安装、重启、查询、发现 Gateway | 本节 |
| `openclaw channels …`、`openclaw pairing approve <channel> <code>` | 渠道账号与配对 | 第 8、13 节 |
| `openclaw agents …`、`openclaw agent …` | 多 agent 的增删与绑定；跑一轮 | 第 12 节 |
| `openclaw automations create`、`add`、`edit`、`list`、`get`、`show`、`runs` | 定时与事件触发的任务 | 第 10、11 节 |
| `openclaw hooks …` | 内部 hook 的启用与检查 | 第 10 节 |
| `openclaw skills …`、`openclaw plugins …` | 技能与插件 | 第 7、13 节 |
| `openclaw memory …` | 记忆索引、检索、提升 | 第 7 节 |
| `openclaw sandbox …` | 沙箱运行时 | 第 8 节 |
| `openclaw security audit`、`openclaw doctor` | 安全审计、体检与修复 | 第 6、8 节 |
| `openclaw dashboard`、`openclaw status`、`openclaw logs --follow` | 打开 Control UI，看状态，跟日志 | 本节 |

`openclaw cron` 仍然是 `openclaw automations` 那一组命令的别名，老脚本不用改。`openclaw daemon …` 是服务控制子命令的旧别名。完整的 CLI 参考以官方为准，下面只展开本章用得最多的两组。

### 9.1 Gateway 的命令

Gateway 是 OpenClaw 的 WebSocket 服务器，渠道、节点、会话、hooks 都挂在它上面。它是一个常驻进程，一个复用端口上同时跑着 WebSocket 的控制与 RPC、HTTP API（`/v1/models`、`/v1/embeddings`、`/v1/chat/completions`、`/v1/responses`、`/tools/invoke`）、插件的 HTTP 路由、Control UI 和 hooks。和它相关的命令分四类。

**跑起来。** 前台跑是 `openclaw gateway`，显式写法是 `openclaw gateway run`，两者等价。常用选项：

```bash
openclaw gateway --port 18789            # 指定端口
openclaw gateway --port 18789 --verbose  # debug 和 trace 镜像到标准输出
openclaw gateway --force                 # 先杀掉占用端口的监听，再启动
```

启动失败会打印一行脱敏的 `[openclaw] Reason:`，不需要开 debug；要堆栈就加 `--debug` 或设 `OPENCLAW_DEBUG=1`。

有一条守卫：配置里必须有 `gateway.mode=local`，Gateway 才肯启动。`openclaw onboard --mode local` 和 `openclaw setup` 会写这个键；配置文件在、键却不在，会被当成损坏或被覆盖过的配置，Gateway 不会替你猜。补救有三条路：重跑 onboarding，手工设这个键，或者临时调试时加 `--allow-unconfigured`。

**装成服务。** 关掉终端也不停，官方给的路径是装成后台服务：

```bash
openclaw gateway install
openclaw gateway start
openclaw gateway stop
openclaw gateway restart
openclaw gateway uninstall
```

macOS 上是 LaunchAgent，Linux 和 WSL2 上是 systemd 用户单元，原生 Windows 上是计划任务。这里有一个顺序细节：`install` 注册完服务就返回，不等 Gateway 就绪；下一步需要 Gateway 可用的话，接着跑 `start`，它会等到健康和就绪检查通过，但不会重启一个已经在跑的 Gateway。`--force` 会重装已有的安装，并且可能重启正在运行的 Gateway，所以离线配置和运行时修复要在安装之前做完。

从 `npx`、`pnpm dlx` 这类临时副本执行 `install` 时，服务会改为运行状态目录（默认 `~/.openclaw/npm`）下同一版本的一份副本，因为临时副本可能被清掉。`openclaw update` 原地更新这份副本。

**重启。** 重启有几种写法，语义各不相同。下面这张表解决的是「重启会不会打断正在跑的回合」。

| 命令 | 行为 |
|---|---|
| `openclaw gateway restart` | 普通重启 |
| `openclaw gateway restart --safe` | 让运行中的 Gateway 先预检活跃的工作，等这些工作排空后合并成一次重启；等待有上限 5 分钟，超时就强制重启 |
| `openclaw gateway restart --safe --skip-deferral` | 跳过「等工作排空」这道门；关停一旦提交，记录运行中的根会话并立即中止工作 |
| `openclaw gateway restart --force` | 强制重启 |
| `openclaw gateway restart --wait 30s` | 兼容旧写法的等待；不能和 `--force` 或 `--safe` 同用 |

`--safe` 不能和 `--force` 或 `--wait` 组合。重启如果无法确认一个正在服务的 owner，就不会动这个进程：先跑 `openclaw gateway status --deep`，修好报告的启动失败，再 `openclaw gateway start`。一个已加载的服务或一个活着的 PID，都不能证明 Gateway 在服务。

自己写脚本发信号的话，记新路标：手动重启信号现在是 `SIGUSR2`，`SIGUSR1` 启动的是 Node 的 inspector，不再重启 Gateway。`commands.restart`（默认启用）管的就是外部发来的 `SIGUSR2`，设成 `false` 可以挡住这种信号重启。

**查状态。** 下面这条梯子从粗到细，排障时按顺序走：

```bash
openclaw gateway status              # 服务进程状态与 Gateway 就绪是分开报告的
openclaw gateway status --deep       # 带上最后一次关停的原因和时间等深度信息
openclaw gateway status --require-rpc # 证明读权限的 RPC 真的通，不只是端口可达
openclaw gateway health --url ws://127.0.0.1:18789
openclaw status
openclaw logs --follow
```

健康的基线是：`Runtime: running`、连通性检查成功、`Capability` 一行和你预期的一致。`health` 背后是两个端点：`/healthz` 是存活检查，服务器只要能应答 HTTP 就返回；`/readyz` 更严格，启动期的插件 sidecar、渠道或配置的 hooks 还在就绪时，它一直是红的。本地的或已认证的详细 `/readyz` 响应里有一块 `eventLoop` 诊断，包含延迟、利用率、CPU 核数比和 `degraded` 标志。

`gateway status` 报告连接检查失败时，即使进程在跑也要去看服务日志。日志里的近期错误只是有界尾部里匹配到的证据，可能属于更早的一次运行，不能据此判断当前进程处在启动的哪一步。

**花销与发现。** 看模型花销用 `openclaw gateway usage-cost`，默认 30 天，可以 `--days 7`、按 `--agent work` 或 `--all-agents` 汇总；人可读的输出会在用量缓存刷新中、不完整或过期时提醒总计可能不全，脚本用 `--json` 自己看 `cacheStatus`。`openclaw gateway discover` 通过 Bonjour 扫描 Gateway 的信标（`_openclaw-gw._tcp`），`--timeout` 默认 2000 毫秒；只有开了发现（默认开）的 Gateway 才播信标。`discovery.mdns.mode` 默认 `minimal`，不发布 `sshPort` 和 `cliPath`，要它们就设成 `full`。

### 9.2 渠道、配对与 Agent

渠道的三条命令贯穿第 13 节。`openclaw channels add` 不带参数是从列表里选，带 `--channel <id>` 可以直接配；`openclaw channels login --channel <id>` 走扫码或交互式登录；`openclaw channels status --probe` 在 Gateway 可达时对每个账号做实时的渠道检查和可选的审计，Gateway 不可达时退回到只看配置的摘要。

Agent 分两层。`openclaw agents` 管的是 agent 这个对象：列表、新增、绑定、解绑、删除。`openclaw agent` 跑的是一轮：通过 Gateway 发一条消息。后者至少要带一个会话选择器，`--to`、`--session-key`、`--session-id` 或 `--agent`；显式传了空白值会被直接拒绝，哪怕另一个选择器已经给出了有效目标，不用的选择器就别传。跑完退出码是 `0`，出错、超时和取消是 `1`。

`openclaw agent exec` 是另一条路：不连 Gateway，就地跑一轮。官方把它列为 CI 和编码自动化的推荐无头入口，因为它自己管 setup、清理、输出和进程状态。

```bash
openclaw agent exec "Run the focused tests and fix failures"
openclaw agent exec --message-file task.md --cwd ./repo
cat task.md | openclaw agent exec --message-file - --json
```

它默认建一个临时状态目录，确认清理完成后删掉；用的是你平常的 OpenClaw 配置，所以 provider、凭据和 `agentRuntime` 的 harness 选择照常生效。配置没设的地方用它的默认值：沙箱关、工具 profile 选 `coding`、文件系统工具限制在 `--cwd`、`skipBootstrap: true` 不创建工作区的引导文件。要保留会话和运行状态就加 `--state-dir <dir>`，目录必须已经存在。

### 9.3 聊天里的命令

下面这张表解决的是「不开终端，在聊天里能做什么」。只列本章其它节用到、且在官方页面里出现过的。

| 命令 | 作用 |
|---|---|
| `/new`、`/reset` | 开新会话、重置 |
| `/stop` | 中止当前这一轮 |
| `/loop` | 定时任务的聊天快捷方式 |
| `/verbose on`、`/trace on` | 看这一轮的细节，包括 Active Memory 跑没跑 |
| `/active-memory off` | 只对当前会话暂停深度召回 |
| `/context list`、`/context detail` | 看引导文件的原始大小与注入大小 |
| `/activation` | 群里的提及门控开关 |

完整的命令目录以官方的 Slash commands 页为准。

## 10. 定时与心跳：Automations

Automations 是 OpenClaw 的内置调度器：持久化任务，在合适的时刻唤醒 agent，并把输出发到一个聊天渠道、一个 webhook，或者哪儿都不发。它同时覆盖三类触发：定时任务、webhook、Gmail 的 Pub/Sub 触发。一个一次性提醒长这样：

```bash
openclaw automations create "2027-02-01T16:00:00Z" \
  --name "Reminder" \
  --session main \
  --system-event "Reminder: check the automations docs draft" \
  --wake now \
  --delete-after-run
```

逐个参数看：`--name` 是任务名；`--session main` 指定跑在 `main` 会话里；`--system-event` 是唤醒时注入的事件文本；`--wake now` 立即唤醒；`--delete-after-run` 跑完即删。注意时间戳以 UTC 的 `Z` 结尾，换成北京时间是 2027 年 2 月 2 日 0 点。排障页专门有一节叫 Timezone gotchas，定时任务的时间差了八小时，先查这里。

**心跳正在并入普通定时任务。** 官方索引页把「把心跳监控迁到普通定时任务」列在这页的适用场景里，Related 一节给的是 Heartbeat migration。结论：周期性的监控，现在应该做成可编辑的 Automations 任务，而不是另开一套心跳配置。

索引页把细节拆到了六个子页。How automations work 讲运行时模型和运行对账，Automation schedules 讲调度类型、cron 规则和事件触发，Automation payloads 讲载荷类型和执行风格，Manage automations 讲 CLI 示例、配置键和重试行为，Inbound webhooks 讲 `POST /hooks/wake`、`POST /hooks/agent` 这些入站钩子，Automation troubleshooting 讲排障梯子。载荷参数里，本章能说清语义的是三个：`--message` 给出 agent 回合的提示词，`--model` 覆盖模型，`--thinking` 指定思考级别。`--fallbacks`、`--light-context`、`--tools` 只能确认它们存在，语义以官方为准。

### 10.1 五种调度

下面这张表解决的是「这件事该按什么触发」。

| 类型 | 参数 | 行为 |
|---|---|---|
| `at` | `--at` | 一次性时间点，ISO 8601，或 `20m` 这样的相对时间 |
| `every` | `--every` | 固定间隔，如 `10m`、`1h`、`1d` |
| `cron` | `--cron` | 5 段或 6 段的 cron 表达式，可配 `--tz` |
| `on-exit` | `--on-exit` | 被监视的命令退出时触发一次；可选 `--on-exit-cwd` |
| `stream` | `--stream-command` | 由一个受监督的长驻命令产出的成批行触发 |

这些调度参数对 `openclaw automations add` 和 `openclaw automations edit <job-id>` 都适用。比如 `openclaw automations edit <job-id> --on-exit "./watch.sh" --on-exit-cwd /srv/app`，就把一个已有的任务改成了退出触发。

把 `at` 或 `on-exit` 的任务改成 `every` 或 `cron`，会清掉它继承来的 `deleteAfterRun`；同一次更新里显式写的 `deleteAfterRun` 优先。

### 10.2 时区：差八小时的根源

规则有三句话。不带时区的时间戳按 UTC 处理。`--tz` 加一个 IANA 时区名，用来解释不带偏移的 `--at` 时间，或者用来计算 cron 表达式。不带 `--tz` 的 cron 表达式用 Gateway 主机的时区。`--tz` 对 `--every` 和 `--on-exit` 无效。

所以「差八小时」只有两种来源：写了一个不带时区的时间，却按北京时间在心里换算过；或者 Gateway 主机的时区不是你以为的那个，而 cron 表达式又没带 `--tz`。前者改时间戳，后者加 `--tz`。Control UI 里的 Run at 用的是浏览器本地时区，和命令行的默认值不一样，别拿它的结果去推断命令行。

整点任务还有一个小偏差。按小时循环、分钟为 `0` 而小时是通配的表达式，会被自动错开最多 5 分钟，用来削负载尖峰。要准点就加 `--exact`；要自己定窗口就写 `--stagger 30s`。

### 10.3 运行时模型

Automations 跑在 Gateway 进程里，不是跑在模型里。Gateway 不在，调度就不会触发。任务定义、运行时状态和运行历史都持久化在 OpenClaw 共享的 SQLite 状态库里，重启不丢调度。

下面这几条决定了「到点了为什么没跑」和「跑了一半停了会怎样」：

- **并发有上限。** 最多 8 个任务同时跑。8 个都忙、又有任务到期时，每次队列排空（一个运行结束，或一个任务到期）会在至少有 1 GiB 空闲内存的前提下再起一个，最多到 16。这个读数是 Node 的可用内存，会把容器的内存限额算进去。运行中的任务不会被停，条件检查不占这些名额。
- **启动时不补跑。** Gateway 启动时，过期未跑且需要 agent 执行的任务会被重新排期，而不是立刻重放，为的是把模型和工具执行挡在调度器启动之外。这包括迁移过来的监控任务和主会话的系统事件。改了调度，才重新做一次调度决定。
- **会话忙就等。** 目标是 `session:<key>` 的任务要等那个会话空闲才开始，不管任务是怎么创建的。
- **一轮跑到底，用的是开跑时的配置。** 配置重载对下一次运行生效。执行前若有相关的策略变更，同一次发生最多带着新的授权、退避后重新准入两次；取消和被撤销的任务或来源授权仍然会结束这一轮，也不会被这种重试重放。
- **一次性任务的去留。** `--at` 的任务成功完成后自动删除。投递失败或结果未知的必需投递，会让任务保留下来并处于禁用状态，供检查用，载荷不会重放。想连成功的也留下，加 `--keep-after-run`。
- **运行预算。** 设了 `--timeout-seconds` 就按它。否则，isolated 或 detached 的 agent 回合任务受调度器自己 60 分钟的看门狗约束；命令任务默认 10 分钟，脚本报文默认 5 分钟。这个截止时间独立于每次模型尝试的预算（`agents.defaults.timeoutSeconds`，默认 48 小时），切到 fallback 不会重置它。准备、执行和投递都算在内。

这几条合起来是一个取舍：调度器宁可晚、宁可留现场，也不重复执行。无人值守的任务会动真实的东西，重复一次的代价通常比晚一次高。

### 10.4 四个可以直接改的例子

下面四个例子都是官方给的写法，差别在载荷：`--system-event` 是注入主会话的事件文本，`--message` 是交给 agent 的提示词，`--command` 是跑一个脚本。

```bash
# 20 分钟后提醒一次，跑在主会话里
openclaw automations add \
  --name "Calendar check" \
  --at "20m" \
  --session main \
  --system-event "Check the calendar for upcoming events." \
  --wake now
```

```bash
# 每天早上 7 点，隔离执行，结果发到 Slack 的一个频道
openclaw automations create "0 7 * * *" \
  "Summarize overnight updates." \
  --name "Morning brief" \
  --tz "America/Los_Angeles" \
  --session isolated \
  --announce \
  --channel slack \
  --to "channel:C1234567890"
```

```bash
# 每周一做深度分析：换模型，提高思考级别
openclaw automations add \
  --name "Deep analysis" \
  --cron "0 6 * * 1" \
  --tz "America/Los_Angeles" \
  --session isolated \
  --message "Weekly deep analysis of project progress." \
  --model "opus" \
  --thinking high \
  --announce
```

```bash
# 每 15 分钟跑一个脚本，结果发到 Telegram
openclaw automations create "*/15 * * * *" \
  --name "Queue depth check" \
  --command "scripts/check-queue.sh" \
  --command-cwd "/srv/app" \
  --announce \
  --channel telegram \
  --to "-1001234567890"
```

后三个都带 `--announce`：agent 回合和脚本都会有产出，不指定投递就没人看得到。第一个跑在主会话里，结果回到会话本身，不需要外部路由。第 11 节讲的六条投递规则，在这四个例子之后才真正开始起作用。

### 10.5 心跳迁移的具体做法

心跳并入定时任务不是一句口号，落地靠一条命令：`openclaw doctor --fix`。它把支持的心跳配置、系统拥有的监控任务和结构化的 scratch 任务，转换成普通的、可编辑的 `agentTurn` 任务。Doctor 支持 2026 年 7 月及之后的心跳形态。

转换会保留任务 ID 和历史、scratch 的版本、禁用状态、调度锚点和待执行的发生、工具授权。Doctor 只在确认了目的地之后才退役旧的配置或任务块；导入有歧义或不完整时，它会保留来源并报告需要处理的地方，而不是启动一个只迁了一半的任务。

迁移之后任务就是权威。用 `openclaw automations list`、`get`、`edit`、`remove`，或者 `automations` agent 工具来管它。配置重载、重启和之后的 Doctor 运行，都不会覆盖你的编辑，也不会重建一个被你删掉的迁移监控。运行时不再把 scratch 里的 `tasks:` 块当调度，也不读 `HEARTBEAT.md`。

首次安装时会预备一个禁用状态的 **Proactive check** 任务，归 ambient owner 所有；之后的重载和重启不会动对任务的编辑和删除。周期性监控该用的三个旋钮：`activeHours` 和 `idleOnly` 让检查尊重安静时段和前台工作；小清单放进 scratch；没有需要关注的事就回 `NO_REPLY`。

### 10.6 定时、hook、常设指令、webhook：选哪个

Automations 只是几种自动化机制里的一种。下面这张表解决的是「我该不该用定时任务」。

| 你要的 | 用 | 为什么 |
|---|---|---|
| 每天定点发报告、N 分钟后提醒、每周深度分析、每 30 分钟查收件箱、盯日历、把主会话的动态带到别的会话 | Automations | 时间精确，执行隔离，每个任务有自己的调度、上下文、投递策略和历史 |
| 会话重置时跑个脚本，对 `/new`、`/reset`、`/stop`、压缩、Gateway 启动、消息流转做反应 | Hooks | 内部 hook 是 `HOOK.md` 加一个处理器，对生命周期事件做短的副作用 |
| 让 agent 永远带着某条指令 | Standing Orders | 写在工作区文件（通常是 `AGENTS.md`）里，注入每个会话；要按时强制，就和 Automations 组合 |
| 让外部服务通过 HTTP 触发一个 agent | Webhooks | 带认证的 HTTP 入口，不是内部事件 hook |
| 每次工具调用都执行代码 | 插件 hook | 类型化的 `api.on(...)` 处理器可以拦截工具调用 |

几者是分开的系统，连配置键都不挨着：`hooks.internal` 管内部事件处理器，`hooks.enabled` 管 HTTP 入口；内部事件名是 `message:received` 这种带冒号的，不是插件 hook 那种 `message_received`。

内部 hook 最短的一条路是官方的 `command-logger`，不需要额外的二进制，也不调模型：

```bash
openclaw hooks list
openclaw hooks info command-logger
openclaw hooks enable command-logger
```

在一段可以放心重置的对话里发 `/new` 或 `/reset`，然后在 Gateway 主机上看 `~/.openclaw/logs/commands.log`，找一行带 `"action":"new"` 或 `"action":"reset"` 的 JSON。`openclaw hooks check` 通过了不算数，日志里出现了这一行才算处理器真的跑过。日志里有会话和发送者的标识，试完不想留就 `openclaw hooks disable command-logger`。

启用 hook 时要把三个检查分开：要求满足（操作系统、二进制、环境、配置都过关）、配置启用、已加载（运行中的 Gateway 选中了它、导入了处理器、注册了它的事件）。命令行里的 `ready`、`eligible`、`loadable` 只描述前两个加一个非空的事件列表，不证明 Gateway 导入了处理器。要选得可预测，按名字启用，别打开宽泛的发现：

```json5
{
  "hooks": {
    "internal": {
      "enabled": true,
      "entries": {
        "command-logger": { "enabled": true },
        "session-memory": { "enabled": false }
      }
    }
  }
}
```

加第一条具名条目，可能把原来宽泛的选择收窄，改之前先用 `openclaw hooks list` 看一遍现有的。旧的 `hooks.internal.handlers` 已经退役，通不过正常的配置校验；先手工迁到托管或工作区的 hook 目录（`HOOK.md` 加一个处理器），再跑 `openclaw doctor --fix`，Doctor 只摘掉旧的注册，不会替你生成可执行的文件。

## 11. 投递：最容易出事的一环

一个跑完的任务，结果去哪，有三种模式：

| 模式 | 行为 |
|---|---|
| `announce` | 发送结果，然后在目的地记录「已确认投递」 |
| `webhook` | 把完成事件的载荷 POST 到一个 URL |
| `none` | 不自动产生会话结果，也不发通知 |

`--announce --channel telegram --to "-1001234567890"` 是渠道投递的写法。目标地址的写法按渠道不同：Telegram 论坛话题用 `-1001234567890:topic:123`；Slack、Discord、Mattermost 用显式前缀 `channel:<id>` 或 `user:<id>`；Matrix 的房间 ID 区分大小写。省略 `delivery.accountId` 时，账号的选择顺序是：先记住的会话账号，再是 agent 的渠道绑定，最后是渠道配置的默认账号。

六条规则，每一条都对应一种「任务跑了，消息没到」：

1. **别设 `delivery.channel: "webchat"`。** 内部的会话坐标不是渠道投递目标。想让结果回到创建它的 WebChat 会话，把外部路由留空。
2. **多渠道主机上必须指定渠道。** 用 `automations add` 或 `create` 创建、或用 `edit` 修改的 isolated announce 任务，必须设 `--channel <channel-plugin-id>`，除非带 provider 前缀的 `--to` 或保留的会话路由已经选定了渠道。`--best-effort-deliver` 只在「回退投递失败也无所谓」时用，它不会替你选渠道。
3. **渠道和目标前缀要一致。** `channel: "whatsapp"` 配 `to: "telegram:123"` 会被拒绝，而不是让 WhatsApp 把 Telegram 的 ID 当手机号。
4. **私信要有明确的收件人。** DM 配对库里批准过的人，不是自动化任务的回退收件人。想让任务主动发私信，设 `delivery.to`，或配置渠道的 `allowFrom`。
5. **创建会话被删，投递会可见地失败。** 隐式的、绑定创建者的投递按会话 key 定位，`/new`、每日或空闲重置都不影响；但创建会话被删后，运行记录会标成未投递并写明原因，Gateway 记警告。解法是重建任务，或配一个显式的外部目的地。
6. **给别的 agent 的聊天发消息，结果不进任何一方的对话。** 目的地聊天属于另一个 agent 时，消息照发，但两边都不把它加进对话。

重试的边界也要清楚。渠道公告只重试「确定没有任何载荷到达对方」的瞬时失败；部分送达或有歧义的发送不会被重放。webhook 收到 HTTP 2xx 才算送达；被拒绝记为「未送达」；请求可能到了但响应丢失或超时，记为「未知」。所以接收端自己做幂等，别指望发送端重放。Gateway 重启打断了一个运行中的脚本任务时，默认会照常发一个 `finished` 或 `error` 的 POST，说明脚本没有重跑；这个终态通知在关停期间只有 5 秒的投递预算。

最后一条常被误解：agent 用 `message` 工具往投递目标发了一条消息，并不会结束任务的回合，除非那次发送设了 `final: true`。

## 12. 多 agent 路由

个人 claw 和多人共享的 claw 是同一个 Gateway，只差配置。在这之上，和多 agent 有关的行为，本文能核实到四条：

| 层面 | 已核实的行为 |
|---|---|
| 模型与运行时 | 每个 agent 有自己的「已备好的模型运行时代」；运行时选择在发起请求的 agent 的作用域内解析 |
| 会话 | 每个 agent 有自己的会话存储。恢复一个保存的投递路由时，读的是被选中的那个 agent 的会话存储，即使会话 key 是不带限定的 `global` 别名 |
| 出站 | 多渠道主机上，isolated announce 任务必须显式指定渠道，或靠带 provider 前缀的目标、保留的会话路由 |
| 跨 agent | 目的地聊天属于另一个 agent 时，结果照发，但不加进任何一个 agent 的对话 |

出站时还有一层细节。`delivery.channel` 为 `last` 或省略时，`telegram:123` 这种带 provider 前缀的目标可以先把渠道选定，再轮到调度器回落到会话历史或唯一配置的渠道。只有已加载插件通告过的前缀才算 provider 选择器；`channel:<id>`、`user:<id>` 这些是渠道自己的目标语法。当任务创建者或 agent 上有一个默认目的地适用时，不保存聊天路由，直接用默认目的地；显式的投递目标始终优先。

入站消息怎么在多个 agent 之间分流，不在本轮核对范围内，以官方的 Multiplayer 页为准。

## 13. 国内渠道与接入要点

这一节没有一个字段是凭印象写的。每一条先摆已核实的事实，再往外推一步。

| 要点 | 已核实的事实 | 推论与建议 |
|---|---|---|
| 渠道 | README 点名的渠道是 Discord、iMessage、Slack、Teams、Telegram、WhatsApp、Google Chat、Signal，「外加 20 多个」 | 点名的里面没有国内 IM。「20 多个」里有没有，以官方的 Channels 页和 ClawHub 为准，本文不替它背书 |
| 模型 | 托管和本地的模型 provider 都支持；本地模型是可换的插件 | 托管 provider 不可达时，切到本地 provider 是官方支持的路径，其它部分不用动 |
| 出网 | 默认只做每日版本检查；`update.checkOnStart: false` 把版本检查和匿名统计都关掉 | 出网受限的环境里，这能去掉一个启动期的外呼。安装本身仍然要够得着 `openclaw.ai` 或 npm registry |
| 时区 | 任务时间戳示例以 `Z` 结尾；排障页有 Timezone gotchas 一节 | 按北京时间写任务要自己减 8 小时，或先读官方的时区配置说明 |
| 内网 webhook | 严格的 SSRF 防护默认拒绝回环、私有、链路本地目标 | 内网的接收端要用 `allowedHostnames` 精确放行 |
| 安全基线 | 入站消息不可信；私信默认配对；主会话工具默认跑在主机上 | 「只在内网用」不是省掉配对和沙箱的理由 |

Node 的版本门槛是硬的。机器上常有的旧版 Node 要先升级，或者直接用安装脚本让它自己准备运行时。

## 14. 从 OpenClaw 迁到 Hermes：迁什么、怎么映射

先说结论：本轮核对的 OpenClaw 官方页面里，没有任何迁移工具或导出格式的说明。所以下面是「迁什么」的清单和概念层面的对应关系，不是一键迁移指南。Hermes 一侧的事实来自 Hermes Agent 官方文档，见 [TUI、Web 与 ACP](./09-TUI-Web与ACP.md) 一章。

| 要迁的东西 | OpenClaw 侧 | Hermes 侧 | 怎么迁 |
|---|---|---|---|
| 模型与凭据 | 模型和 harness 是插件；凭据存本地 | `~/.hermes/.env` 和 `~/.hermes/config.yaml`；`hermes model` 交互配置 | 凭据重新填一遍。harness 迁不了，Hermes 用自己的 agent 循环 |
| 渠道 | Channels，各平台一个连接 | gateway 平台，官方文档点名 Telegram、Discord、Slack、WhatsApp、Teams；平台可由插件注册 | 同一个 bot 账号不要两边同时在线 |
| 技能 | 资源包里的 `skills/*.md` | 独立的技能能力；插件可用 `ctx.register_skill` 捆绑 | 正文通常可以搬，开头的元数据字段以两边官方文档为准 |
| 记忆与会话 | 状态和记忆存本地；会话由 `session-manager.ts` 持久化 | 会话在 `~/.hermes/state.db`；记忆后端可换 | 没有导入工具。要带历史，人工摘成上下文再喂 |
| 定时任务 | Automations：时间、会话、载荷、投递 | cron 调度器；Dashboard 的 Cron 页跨 profile 聚合 | 逐条重建：时间换成 Hermes 的 cron 写法，载荷换成提示词，投递换成绑定的消息会话 |
| 无人值守执行 | 主会话工具默认跑在主机上 | `terminal.backend` 可设 `docker`、`ssh` 等；Bot Screen 住进沙箱 | 迁移正是配沙箱的时机 |
| 程序化入口 | Gateway，Control UI、CLI、TUI 连它 | ACP、TUI 网关 JSON-RPC、OpenAI 兼容 API server | Hermes 的入口更明确，迁完可以直接接进编辑器 |

「同一个 bot 账号不要两边同时在线」是经验法则，不是官方文档里的话：两个 gateway 同时连一个账号，要么抢同一条消息流，要么各回一遍。

迁移顺序上我的建议是三步走。先让 Hermes 只读并行跑几天，确认模型和渠道都通。再迁定时任务，这是最不容易出事的一类。最后才切渠道。消息网关和定时任务在 Hermes 里的细节见 [Cron 与消息网关](./07-Cron与消息网关.md)。

## 15. 与 Claude Code、OpenCode 的搭配

先看已核实的事实。README 说模型和 agent harness（Claude、Codex、本地模型）都是插件。运行时 id 有 `openclaw` 和 `codex`。投递页提到「Claude CLI 运行」和「OpenAI CLI 运行时」：前者在偏好最终答案的渠道上，纯文本公告用的是最终那条消息；后者拒绝显式的 Daybreak 访问级别。也就是说，OpenClaw 的一轮可以不是它自己的内置循环在跑，而是交给一个 CLI 形态的 harness。

OpenClaw 与 OpenCode 的集成，本轮核对的页面里没有提到，以官方的 Agent runtimes 页为准。所以这一节给的是分工，不是集成步骤：

| 工作 | 交给谁 | 理由 |
|---|---|---|
| 在仓库里读代码、改代码、跑测试 | Claude Code 或 OpenCode | 权限模型、会话管理、代码审查都围着仓库设计 |
| 值班：接消息、回答「现在什么情况」 | OpenClaw | 常驻的 Gateway 加渠道 |
| 定时巡检、汇总、提醒 | OpenClaw 的 Automations | 调度、投递、重试都有现成契约 |
| 定时任务需要真的改代码 | 让定时任务只做「发现和汇总」，把「改」留给人开着编码工具做 | 无人值守的改码缺少审查环节 |

一条经验：别让两个 harness 同时写同一个工作树。用 OpenCode 自己的命令行和服务端接口时见 [CLI 与 SDK](../opencode/16-CLI与SDK.md)，从 V1 升到 V2 的注意点见 [V1 到 V2 迁移](../opencode/17-V1到V2迁移.md)，Claude Code 在自动化里的用法见 [非交互与 CI](../claude-code/10-非交互CI.md)。

## 16. 决策指引

| 场景 | 用 | 别用 |
|---|---|---|
| 结果要给人看，并且希望下一轮对话能引用它 | `announce` | `none` |
| 结果要进另一个系统，比如工单、监控、CI | `webhook` | 让人再手工搬运 |
| 任务只是维护状态文件，结果没人看 | `none` | `announce` 刷屏 |
| 接收端在内网 | `webhook` 加精确的 `allowedHostnames` | `dangerouslyAllowPrivateNetwork: true` |

| 你需要的执行上下文 | 用 |
|---|---|
| 每次都要干净的开始，不受历史干扰 | `isolated` |
| 要参考当前对话，但不想污染它 | `current` |
| 任务要跨多次运行保持连续 | `session:<key>` |

| | OpenClaw | Hermes Agent |
|---|---|---|
| 定位 | 跑在自己设备上、出现在聊天渠道里的助手 | 同一个 `AIAgent` 内核，配多种外壳 |
| 形态 | 一个 Gateway，个人或多人共享 | 终端、桌面、浏览器、编辑器、HTTP |
| 编辑器集成 | 本轮未核实 | ACP，VS Code、Zed、JetBrains |
| 无人值守的图形操作 | 本轮未核实 | Bot Screen |
| 渠道与定时 | 内置，调度器有成熟的投递契约 | gateway 平台加 cron |

## 17. 踩坑

| 症状 | 原因 | 解法 |
|---|---|---|
| 定时任务跑完了，聊天里没有消息 | 多渠道主机上的 isolated announce 任务没设 `--channel`；或投递模式是 `none`、`webhook`，本来就不写会话结果；或创建会话已被删除 | 设 `--channel <channel-plugin-id>`，或配显式外部目的地；核对投递模式 |
| webhook 指向 `127.0.0.1` 或内网地址，投递不发生 | 严格的 SSRF 防护默认拒绝回环、私有、链路本地目标 | 在 `cron.webhookSsrfPolicy.allowedHostnames` 里精确放行那一个主机 |
| 报错 `Scheduled message actions require the active bound Gateway` | 任务的提示词或模板里带了每次调用的 `gatewayUrl`、`gatewayToken` | 编辑提示词，删掉这两个字段，在拥有该任务的 Gateway 上重跑 |
| 降级之后，带访问级别的定时任务不见了 | 不认识 `accessAgentTurn` 载荷的旧版本把任务隔离了 | 恢复到支持该功能的版本 |
| 报错「Context preparation timed out locally」 | transcript 读取超过了 3 分钟的本地 worker 期限，多见于慢硬件冷启动 | 重试；持续出现就查 Gateway 日志里的慢上下文读取 |
| `WorkerTaskError.code` 为 `overloaded` | 池的待处理任务超过 128 个，或保留输入超过 256 MiB | 降低并发；这是有界失败，不会无限排队 |
| Gateway 重启后脚本任务显示失败，且没有重跑 | 重启打断了运行中的脚本，终态通知在关停期间只有 5 秒投递预算 | 把脚本写成幂等的，不要指望重放 |
| webhook 投递状态是「未知」 | 请求可能到了，但响应丢失或超时；传输层不重试有歧义的发送 | 接收端做幂等，用自己的对账确认 |
| agent 发完消息，任务回合却没结束 | 往投递目标发送不会结束回合，除非设了 `final: true` | 需要结束就在发送上设 `final: true` |
| 想让任务主动发私信，发不出去 | DM 配对库里批准过的人不是自动化的回退收件人 | 设 `delivery.to`，或配置渠道的 `allowFrom` |
| 换了模型前缀，harness 却没换 | `auto` 只选支持有效 provider 路由的已注册插件 harness，单凭前缀选不中 | 显式设 `agentRuntime.id`，或确认插件 harness 已注册 |
| `chat.send` 的 ACK 很慢 | 受理排在主机调度上；诊断数据是 765 毫秒里 673 毫秒在等受理 | 没有用户配置项可调；官方的 writer admission 工作在进行中 |

## 参考来源

以下 OpenClaw 官方页面均于 2026-11-24 核实：

- [OpenClaw 仓库 README](https://github.com/openclaw/openclaw)、[OpenClaw 文档站](https://docs.openclaw.ai)
- [Agent runtime architecture](https://docs.openclaw.ai/agent-runtime-architecture)、[Writer admission authority](https://docs.openclaw.ai/architecture/writer-admission-authority)
- [Automations（索引页）](https://docs.openclaw.ai/automation/cron-jobs)、[Automation delivery](https://docs.openclaw.ai/automation/cron-jobs/delivery)

索引页与 README 指向、本文未取正文的官方页面（文中标「以官方为准」处请查这里）：

- [How automations work](https://docs.openclaw.ai/automation/cron-jobs/how-it-works)、[Schedules](https://docs.openclaw.ai/automation/cron-jobs/schedules)、[Payloads](https://docs.openclaw.ai/automation/cron-jobs/payloads)、[Managing jobs](https://docs.openclaw.ai/automation/cron-jobs/managing-jobs)、[Inbound webhooks](https://docs.openclaw.ai/automation/cron-jobs/webhooks)、[Troubleshooting](https://docs.openclaw.ai/automation/cron-jobs/troubleshooting)
- [Heartbeat](https://docs.openclaw.ai/gateway/heartbeat)、[Timezone](https://docs.openclaw.ai/concepts/timezone)、[Agent runtimes](https://docs.openclaw.ai/concepts/agent-runtimes)、[Multiplayer](https://docs.openclaw.ai/start/multiplayer)
- [Channels](https://docs.openclaw.ai/channels)、[Skills](https://docs.openclaw.ai/tools/skills)、[Configuration](https://docs.openclaw.ai/gateway/configuration)、[Security](https://docs.openclaw.ai/gateway/security)、[Sandboxing](https://docs.openclaw.ai/gateway/sandboxing)

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
