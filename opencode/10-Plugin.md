# Plugin（插件，进阶）

> 用 JS/TS 模块扩展 OpenCode 行为的机制。V2 里一个插件是「带 `id` 的定义 + `setup(ctx)`」，在 Server / TUI / GUI / RPC 各层注册工具、hook、transform 和事件订阅。对应 Claude Code 的插件（Hooks，以及用 JS/TS 写的 Mod），但 OpenCode 的插件是独立 npm 包，更工程化。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md) | CC 的 Hooks 见 [../claude-code/07-Hooks.md](../claude-code/07-Hooks.md)
>
> 基于 [opencode.ai/docs/plugins](https://opencode.ai/docs/plugins/) 核实（核实日期 2026-08-27），版本以官方为准。
>
> **2026-11-24 复核**：现行版已是 V2（安装 `curl -fsSL https://opencode.ai/v2/install | bash`，npm 包 `@opencode/cli`）。本篇对照 V2 文档的 Plugins、Build a plugin（Server / TUI / GUI / RPC）、Migrate plugins from V1 各页整体重写，旧文的 V1 写法只留在「从 V1 迁移」一节。V2 页面下文用站内路径标注，绝对地址以官方为准。

## 一、是什么，什么时候用

**是什么**：给 OpenCode 这个程序本身加行为的机制。MCP 给模型加工具，Skill 加任务说明，Plugin 改的是 OpenCode 的运转方式——拦工具调用、改模型目录、加命令、往终端和桌面界面加面板，都走它。官方对 Server 部分的定义：跑在 OpenCode server 里，修改 OpenCode 的行为并加功能：tools、hooks、integrations、commands、agents。

**什么时候用**：想在每次会话结束弹个系统通知、想把工具调用日志全量记到公司监控、想在 AI 碰到 `.env` 前拦一道——这些 MCP 干不了（MCP 是「给 AI 加工具」），Plugin 干（「给 OpenCode 这个程序本身加行为」）。

**先记住 V1 和 V2 的根本差别**。旧文章、旧包里抄来的代码都卡在这里：

| 维度 | V1 | V2 |
|---|---|---|
| 包名 | `@opencode-ai/plugin` | `@opencode/plugin`（TUI 用 `/tui`，GUI 用 `/gui`，RPC 用 `/rpc` 子路径）|
| 配置键 | `plugin` | `plugins` |
| 导出形状 | 具名导出一个 `async (ctx) => ({ ... })`，返回的对象里放 hooks 和 tools | `export default Plugin.define({ id, setup(ctx) { ... } })` |
| 注册方式 | 返回对象，按字符串键挂 `"tool.execute.before"`、`event`、`tool` | 在 `setup` 里按领域调用：`ctx.tool.hook(...)`、`ctx.tool.transform(...)`、`ctx.event.subscribe(...)` |
| 上下文 | `directory`、`project`、`client`、`$`（Bun Shell）| 上下文本身就是 OpenCode 客户端 + 插件 API：`ctx.location`、`ctx.session`、`ctx.tool`、`ctx.options` |
| 持久化 | 自己找地方放 | `ctx.storage`，按插件 `id` 隔离 |

官方原话：**V1 plugin implementations do not run in V2**。配置能自动规范化，实现代码必须人工移植——挪个文件、改个配置名都不够。

## 二、装与配

### 配置条目

`opencode.json(c)` 的 `plugins` 数组，八种写法：

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "plugins": [
    "opencode-acme-plugin",
    "opencode-acme-plugin@1.2.0",
    "@acme/opencode-plugin",
    "./plugins/local",
    "../shared/plugin",
    "/absolute/path/plugin",
    "file:///home/me/plugins/local",
    {
      "package": "@acme/opencode-plugin",
      "options": {
        "agent": "reviewer",
        "strict": true,
      },
    },
  ],
}
```

三条规则：

- 相对路径从**写这个条目的配置文件所在目录**解析。
- 本地路径必须是**目录**。指向单个文件的路径直接跳过。
- 多份配置里的 `plugins` 数组是**合并不替换**，从低到高依次应用：`~/.config/opencode/opencode.jsonc` → `./opencode.jsonc` → `./.opencode/opencode.jsonc`。

### 自动发现

OpenCode 还会从每个被发现的 `.opencode/plugins/` 目录里，加载直接的 `.ts`、`.js` 文件和直接的插件包目录：

```text
.opencode/
└── plugins/
    ├── concise.ts
    ├── reviewer.js
    └── acme-package/
```

全局用同样的布局：`~/.config/opencode/plugins/`。V2 同时从 `.opencode/plugin/` 和 `.opencode/plugins/` 发现本地插件，V2 的文件请放 `.opencode/plugins/`。

这一步最容易漏：项目根 `opencode.json(c)` **旁边**放一个 `plugins/` 目录，不会被自动发现。要么显式写进配置，要么挪到 `.opencode/` 下：

```jsonc
{ "plugins": ["./plugins/local"] }
```

### 开关

```jsonc
{ "plugins": ["*", "-opencode.provider.*", "opencode.provider.openai", "-acme.reviewer"] }
```

- 条目按顺序处理。ID 或通配符前加 `-` 是禁用，`*` 代表全部插件，`.*` 匹配一个 ID 前缀，后面再写一次 ID 就重新启用。
- 想去掉新 fork 上附加的那条提示，加 `"-opencode.fork-notice"`。
- 两个内置插件**忽略禁用**，仓库关不掉策略执行：`opencode.config.policy`，以及 `opencode.provider.opencode`（负责下发组织策略的 Console 连接）。

### CLI 管理

```sh
opencode plugin add opencode-acme-plugin@1.2.0
opencode plugin list
opencode plugin list --builtin
opencode plugin check
opencode plugin update
opencode plugin update opencode-acme-plugin
opencode plugin remove opencode-acme-plugin@1.2.0
```

- `plugin check` 检查 server、GUI-only、TUI-only 三类包插件有没有更新；`plugin update` 更新所有过期的包，带一个目标就只处理它。本地插件和精确版本的包会被跳过。
- 包来源可以是带版本、tag、范围的 npm 名，也可以是 npm 兼容的 Git 包规格。Git 仓库支持托管快捷写法、HTTPS、SSH，私有仓库走你现成的 Git 凭据。

```sh
opencode plugin add @acme/opencode-plugin@latest
opencode plugin add github:acme/opencode-plugin
opencode plugin add git+ssh://git@github.com/acme/opencode-plugin.git#main
opencode plugin add 'github:acme/plugins#main::path:packages/opencode-plugin'
```

分支、tag、完整 commit hash、npm 的 `::path:` 子目录选择器都支持。tarball 和 npm alias 目标 `plugin add` 不收，本地路径直接写配置。

### 版本策略：跟不跟新版

| 写法 | 行为 |
|---|---|
| `name@latest`；范围 `name@^1.2.0`、`name@~1.2.0`、`name@1.x`、`name@>=1.2.0 <2`；Git 分支 `github:acme/plugin#main`；Git `semver:` 范围 | **自己更新**。启动时检查，之后每 24 小时检查，装上新版并重载。范围只会在范围内移动；新版加载失败，旧版继续运行并保持安装 |
| 裸名 `name`、裸仓库 `github:acme/plugin`、其它 npm tag 如 `name@next`、Git tag | **停在装上的版本**。`plugin check` 仍会报告更新，`plugin update` 才会装 |
| 精确版本、commit hash | 钉死 |

### 重载

受监控的配置目录下的改动自动重载。server 启动时立刻加载已缓存的包插件，后台安装缺失的包，并检查未钉死的 npm / Git 插件有没有更新。精确 npm 版本和完整 Git commit hash 保持钉死。未被监控的本地依赖变了，可能还要重启：

```sh
touch .opencode/plugins/concise/index.ts
opencode service restart
```

### 三个配置位各管一段

| 配置位 | 管哪些插件 |
|---|---|
| `opencode.json(c)`（全局 / 项目 / `.opencode/`）| Server 插件，以及带 GUI 部分的包插件 |
| `cli.json`（全局一个文件）| 只在终端跑的 TUI-only 插件，连到远程 server 时仍然生效 |
| OpenCode Desktop（只读全局 `opencode.json(c)`）| 从 App 自己跑的 server 加载插件，所以配在全局才能在每个窗口用上 |

```jsonc
// ~/.config/opencode/opencode.jsonc —— 桌面端要用，就配在全局
{ "plugins": ["opencode-acme-plugin"] }
```

```json
// cli.json —— 只在终端生效的插件
{ "plugins": ["opencode-acme-cli"] }
```

## 三、五类插件：定位与适用场景

| 类型 | 跑在哪 | 入口 | 能做什么 | 什么时候选它 |
|---|---|---|---|---|
| Server | OpenCode server | `@opencode/plugin` | 工具、hook、集成、命令、agent；改模型目录 | 拦工具、管模型、加命令、对接内部系统 |
| TUI | 终端界面 | `@opencode/plugin/tui` | 命令、路由、slot、Markdown 渲染器、通知、本地状态 | 给终端加面板、斜杠命令、快捷键 |
| GUI | OpenCode Desktop | `@opencode/plugin/gui` | 面板、命令、设置页、原生集成 | 桌面端要可视化面板 |
| RPC | OpenCode server（实现注册在 Server 插件的 `setup` 里）| `@opencode/plugin/rpc` | 自定义方法与事件，供其它插件或客户端调用 | TUI / GUI 要调自己 server 侧的重活 |
| Effect | Server 的另一种入口 | — | Promise 入口之外的 Effect 入口 | 团队本来就用 Effect 写后端 |

一个 npm 包可以同时带 server、TUI、GUI 三部分代码，用户装法完全一样，没有单独的 GUI 安装步骤。GUI 插件 API **实验性**，版本之间可能变——`-experimental` 这个导出名就是在提醒你。Effect 入口本轮资料只确认了它存在，API 细节以官方 `/build/plugins/effect` 为准，这里不展开。

## 四、Server 插件：从最小可跑到常用套路

### 最小可跑

```ts
// .opencode/plugins/example/index.ts
import { Plugin } from "@opencode/plugin"

export default Plugin.define({
  id: "example",
  async setup(ctx) {
    await ctx.storage.set("loaded", true)
  },
})
```

放进 `.opencode/plugins/example/index.ts`，启动即加载，配置一个字都不用改。

### 生命周期与上下文

```ts
import { Plugin } from "@opencode/plugin"

export default Plugin.define({
  id: "example",
  setup(ctx) {
    console.log(`loaded in OpenCode ${ctx.app.version}`)
    return () => console.log("unloaded")
  },
})
```

- `setup` 在插件加载时跑，可以返回一个清理函数，插件卸载时执行。
- 每个 V2 插件都要有稳定的 `id`：插件存储按它隔离，状态和诊断里也靠它认人。发布的插件应依赖与目标 OpenCode 版本兼容的 `@opencode/plugin` 版本。
- 上下文本质上是一个 OpenCode server 客户端，读写方法的入参和响应与客户端一致；另外多出 transform、运行时 hook、reload、注册、插件选项这些插件专属方法。

```ts
setup(ctx) {
  console.log(ctx.location.directory)
  console.log(ctx.location.project.canonical)
}
```

| 字段 | 含义 | 注意 |
|---|---|---|
| `ctx.app` | `name`、`version`、`channel` | — |
| `ctx.location` | `directory`、可选 `workspaceID`、`project`（`id`、`directory`、`canonical`）| 这是**插件实例加载的位置**，不是它能访问的每个会话、收到的每个事件的位置。这个区分要紧时，去读会话或事件自己的数据 |
| `ctx.options` | 配置条目里对象形式的 `options` | 在 `setup` 里读 |
| `ctx.storage` | 插件专属的持久 JSON 存储 | 别再自己发明全局文件 |

```ts
const strict = ctx.options.strict === true
await ctx.storage.set("settings", { strict })
const settings = await ctx.storage.get("settings")
```

### 套路一：订阅事件——会话结束通知

```ts
import { Plugin } from "@opencode/plugin"

export default Plugin.define({
  id: "notifications",
  setup(ctx) {
    const controller = new AbortController()

    void (async () => {
      for await (const event of ctx.event.subscribe({ signal: controller.signal })) {
        if (event.type === "session.idle") console.log("Session completed")
      }
    })()

    return () => controller.abort()
  },
})
```

`ctx.event.subscribe()` 是对公共 server 事件流的异步订阅，用 `AbortController` 的 `signal` 取消。定时器、子进程、socket 这类插件自己持有的资源，都放进 `setup` 返回的清理函数里；hook 和 transform 的注册随插件生命周期走，卸载时自动清理。

### 套路二：守卫——拦 `.env` 读取，给 shell 注入环境变量

```ts
import { Plugin } from "@opencode/plugin"

export default Plugin.define({
  id: "company.guard",
  async setup(ctx) {
    await ctx.tool.hook("execute.before", (event) => {
      const input = event.input as { filePath?: string }
      if (event.tool === "read" && input.filePath?.includes(".env")) {
        throw new Error("Do not read .env files")
      }
    })

    await ctx.shell.hook("create.before", (event) => {
      event.env.COMPANY_ENV = "development"
    })
  },
})
```

V2 的 hook 回调收到的是**一个可变事件**，不再是分开的 `input` 和 `output`：工具名读 `event.tool`，入参读 `event.input`，要改的输出直接改 `event`。`tool.execute.before` 里抛错会阻止该工具执行——这是写「`.env` 保护」「敏感路径拦截」的入口，拦截逻辑别误伤正常调用。

注意上面 `input.filePath` 这个键名：官方迁移页的示例就是这么写的，而官方 tools 页里 `read` 的参数名是 `path`。两处对不上，写断言前先在 hook 里把 `event.input` 整个打一遍日志，按你装的那个版本的真实形状来。

### 套路三：自定义工具

```ts
import { Plugin } from "@opencode/plugin"

export default Plugin.define({
  id: "greeting",
  async setup(ctx) {
    await ctx.tool.transform((editor) => {
      editor.add({
        name: "greeting",
        description: "Create a greeting",
        input: {
          type: "object",
          properties: { name: { type: "string" } },
          required: ["name"],
          additionalProperties: false,
        },
        async execute(input) {
          return { content: `Hello ${(input as { name: string }).name}!` }
        },
      })
    })
  },
})
```

V2 的工具定义走同步的 `ctx.tool.transform` 编辑器：schema 用 JSON Schema，执行返回结构化内容。JSON Schema 的值在 TypeScript 里是 `unknown`，用之前自己收窄。

### 套路四：加命令

```ts
await ctx.command.transform((editor) => {
  editor.add({
    name: "security-review",
    description: "Review changes for security issues",
    execute: async ({ sessionID, prompt, delivery }) => {
      await ctx.session.prompt({
        ...prompt,
        sessionID,
        text: `Review these changes for security issues.\n\n${prompt.text}`,
        delivery,
      })
    },
  })
})
```

执行器收到三样：`sessionID`、`prompt`（含附件）、`delivery`（请求的投递方式，`"steer"` 或 `"queue"`）。

### 套路五：模型预算——砍掉太贵的模型

```ts
import { Plugin } from "@opencode/plugin"

export default Plugin.define({
  id: "company.model-budget",
  async setup(ctx) {
    await ctx.model.transform((editor) => {
      editor
        .list()
        .filter((model) => model.cost.some((tier) => tier.output > 20))
        .forEach((model) => {
          editor.remove(model.providerID, model.id)
        })
    })
  },
})
```

### 套路六：改写模型请求

```ts
import { Plugin } from "@opencode/plugin"

export default Plugin.define({
  id: "review-request",
  async setup(ctx) {
    await ctx.session.hook("context", (event) => {
      event.system.push({ type: "text", text: "Focus on correctness." })
      event.options.temperature = 0.2
      event.options.maxTokens = 8_000
    })

    await ctx.session.hook("model.request", (event) => {
      event.headers["x-plugin"] = "review"
    })
  },
})
```

V2 把请求链拆成四层，选你需要的最窄那一层：prompt 准入（`prompt`）、模型可见的上下文（`context`）、语义化的模型选项（`event.options`）、原生 HTTP（`http.request` / `http.response`）。请求头和原始请求设置放 `model.request`；只有真要动 provider 原生 HTTP 往返时才用 `http.*`。

### Transform 的机制：为什么回调必须「便宜且可重复」

- transform 是对 OpenCode 领域状态的**同步**编辑，每个都叠在同领域更早的注册之上。后注册的插件 transform 能看到先前的改动，可以更新、替换、移除它们。
- 任何注册、移除或 `reload()` 都把注册表标为已变；下一次读取时，把所有活跃 transform **按注册顺序在一个新值上重放一遍**。所以 `ctx.model.list()` 这类读取，在 `setup` 期间就已经能看到目前所有注册。
- 重放意味着回调会被跑很多次：必须便宜、可重复、没有一次性副作用。你已经读到的值，不会被后来的重建改写。
- 回调捕获的外部数据**不会被自动监控**。先把数据加载好再注册，数据变了就调该领域的 `reload()`。

```ts
const source = { models: await loadModels() }
await ctx.provider.transform((editor) => {
  editor.models.set("acme", source.models)
})

source.models = await loadModels()
await ctx.provider.reload()
```

- provider 变了会让整个活跃模型结果失效，所以模型侧的策略仍会作用到刷新后的模型上；只有 model transform 捕获的输入变了，用 `ctx.model.reload()`。
- 启动时的批处理只合并更新通知，不会拖延读取结果。资源状态类 API 报告的仍是运行中资源的状态：注册了定义，不等于它的连接或其它资源工作已经完成。

### 领域 API 速查

| 领域 | 读 | 改 | 刷新 |
|---|---|---|---|
| `ctx.agent` | `list()`、`get({ agentID })` | `transform(editor)`：`list()`、`get(id)`、`default(id)`、`update(id, fn)`、`remove(id)` | `reload()` |
| `ctx.provider` | `list()`、`get({ providerID })` | `transform(editor)`：`list()`、`get()`、`add({ info, models, sourceConnection? })`、`update(id, fn)`、`remove(id)`、`models.set / update / remove` | `reload()` |
| `ctx.model` | `list()`、`default()` | `transform(editor)`：`list(providerID?)`、`get()`、`update()`、`remove()`、`default.get / set`、`provider.list / get` | `reload()` |
| `ctx.command` | `list()` | `transform(editor)`：`add({ name, description?, execute })` | `reload()` |
| `ctx.integration` | `list()`、`get()`、`connection.active()`、`connection.resolve()` | `transform(editor)`：`list()`、`get()`、`update()`、`remove()`、`method.list / update / remove`；连接：`connect.key`、`oauth.connect / status / complete / cancel`、`command.connect / status / cancel` | `reload()` |
| `ctx.credential` | — | `activate({ credentialID })` | — |
| `ctx.tool`、`ctx.mcp`、`ctx.reference`、`ctx.skill`、`ctx.vcs`、`ctx.websearch`、`ctx.worktree` | — | 改动注册到拥有它的领域（各自 `transform(...)`）| — |

`transform(...)` 返回一个 `Registration`，它有 `dispose()`。注册随插件生命周期自动清理；只有需要**提前**摘掉某个 hook 或 transform 时才留这个返回值。

上面只列了本轮资料覆盖到的部分，完整上下文见官方 `/build/plugins/server#api`，HTTP 侧的接口细节见 [20-Server与API](./20-Server与API.md)。

## 五、Hook 与事件清单

### V2 的 hook：挂在「拥有这个操作的领域」上

| 注册方式 | 时机 / 用途 | 备注 |
|---|---|---|
| `ctx.event.subscribe()` | 公共 server 事件流 | 异步订阅，返回可迭代的事件 |
| `ctx.tool.hook("execute.before", fn)` | 工具执行前 | 回调里抛错即阻止 |
| `ctx.tool.hook("execute.after", fn)` | 工具执行后 | — |
| `ctx.tool.transform(...)` | 增删改工具定义 | 替代 V1 的 `tool` map 与 `tool.definition` |
| `ctx.shell.hook("create.before", fn)` | 创建 shell 前，改 `event.env` | 替代 V1 的 `shell.env` |
| `ctx.session.hook("prompt", fn)` | **durable prompt 准入之前** | 改各处提交进来的 prompt |
| `ctx.session.hook("context", fn)` | **紧挨着 agent 模型请求之前** | 改 `event.system`、`event.messages`、`event.options` |
| `ctx.session.hook("model.request", fn)` | 模型请求头与原始请求设置 | — |
| `ctx.session.hook("http.request", fn)` / `"http.response"` | provider 原生 HTTP 往返 | 最重的一层，非必要不用 |
| `ctx.session.hook("compaction", fn)` | 压缩 | 替代 `experimental.session.compacting` |
| `generate`、`title` | 另外几类模型请求 | 要让改写覆盖**每一类**模型请求，`context`、`compaction`、`generate`、`title` 得分别注册 |
| `ctx.permission.hook("evaluate", fn)` | 权限求值 | 替代 V1 的 `permission.ask` |
| 各领域 `transform(...)` | agent、provider、model、command、integration、tool、mcp、reference、skill、vcs、websearch、worktree 的状态 | 替代 V1 的 `config`、`provider`、`auth` |

这些是迁移目的地，不总是精确改名。provider 专属的 hook 可以给 `ctx.session.hook` 传第三个参数 `{ providerID: "..." }`。

![图：OpenCode 插件 hooks 数据流](../assets/plugin-hooks-flow.png)

### V1 → V2 对照

| V1 hook | V2 去处 |
|---|---|
| `event` | `ctx.event.subscribe()` |
| `dispose` | `setup` 返回的清理函数 |
| `config` | 受影响领域的 transform |
| `tool` map | `ctx.tool.transform(...)` |
| `auth` | `ctx.integration.transform(...)` 与 integration API |
| `provider` | `ctx.provider.transform(...)` 与 `ctx.model.transform(...)` |
| `chat.message` | `ctx.session.hook("prompt", ...)` |
| `chat.params` | `ctx.session.hook("context", ...)` |
| `chat.headers` | `ctx.session.hook("model.request", ...)` 或 `"http.request"` |
| `permission.ask` | `ctx.permission.hook("evaluate", ...)` |
| `command.execute.before` | 插件自己的命令用 command transform；意图是改 prompt 就用 prompt hook |
| `tool.execute.before` | `ctx.tool.hook("execute.before", ...)` |
| `tool.execute.after` | `ctx.tool.hook("execute.after", ...)` |
| `shell.env` | `ctx.shell.hook("create.before", ...)` |
| `tool.definition` | `ctx.tool.transform(...)` |
| `experimental.chat.system.transform` | `ctx.session.hook("context", ...)` 改 `event.system` |
| `experimental.chat.messages.transform` | `ctx.session.hook("context", ...)` 改 `event.messages` |
| `experimental.session.compacting` | `ctx.session.hook("compaction", ...)` |

两个没有一对一去处的点，迁移时要重新想：

- `command.execute.before` 没有对应的全局 hook。命令是自己的就用 `ctx.command.transform` 注册，真正的意图是改 prompt 就用 prompt hook。
- `experimental.compaction.autocontinue`、`experimental.provider.small_model`、`experimental.text.complete` 没有直接对应，要拿 V2 的 session、provider、model、event API 重新评估，别守着内部生命周期的旧假设。

### 事件流

本轮资料里能确认的 V2 事件类型是 `session.idle` 和 `permission.asked`。旧文那张大表里的 `session.created`、`session.compacted`、`message.updated`、`file.edited`、`lsp.updated`、`todo.updated` 等是 V1 时代记录的名字，V2 是否原样保留没有逐一核实——**以官方 `/api` 的事件 schema 为准**，别照旧表硬编码。

## 六、RPC：给插件开自定义方法与事件

RPC 让插件在 server 上暴露方法与事件，其它插件或客户端能调。适合「TUI / GUI 只是壳，重活在 server」的结构。

### 定义

```ts
// src/rpc.ts
import { Rpc } from "@opencode/plugin/rpc"

export const Acme = Rpc.define({
  id: "acme",
  methods: {
    search: {
      input: {
        type: "object",
        properties: { query: { type: "string" } },
        required: ["query"],
        additionalProperties: false,
      },
      output: {
        type: "object",
        properties: { text: { type: "string" } },
        required: ["text"],
        additionalProperties: false,
      },
      errors: {
        not_found: {
          type: "object",
          properties: { query: { type: "string" } },
          required: ["query"],
          additionalProperties: false,
        },
      },
    },
  },
  events: {
    updated: {
      schema: {
        type: "object",
        properties: { itemID: { type: "string" }, text: { type: "string" } },
        required: ["itemID", "text"],
        additionalProperties: false,
      },
    },
  },
})
```

- schema 支持两种格式：JSON Schema（零依赖），或任何 Standard Schema 兼容的校验器（Zod、Valibot、ArkType）。JSON Schema 的值在 TypeScript 里是 `unknown`，先收窄；Standard Schema 能推断类型。
- 方法不收或不返回值，就省略 `input` 或 `output`。
- `errors` 里每个键成为该错误的 `type`，它的 schema 定义错误的 `data`。`rpc.` 开头的错误名被 OpenCode 保留。
- 事件数据必须是对象，没数据就写 `{ "type": "object", "additionalProperties": false }`；标量、数组、`null`、`undefined` 都不合法。

### 实现与调用

```ts
// src/index.ts
import { Plugin } from "@opencode/plugin"
import { Acme } from "./rpc.js"

export default Plugin.define({
  id: "acme-plugin",
  async setup(ctx) {
    const registration = await ctx.rpc.register(Acme, {
      search: async (input, context) => {
        const { query } = input as { query: string }
        const text = await findText(query, { signal: context.signal })
        if (!text) return context.error("not_found", "Result not found", { query })
        return { text }
      },
    })

    const acme = ctx.rpc(Acme)
    const result = await acme.search({ query: "hello" })

    await registration.events.emit("updated", { itemID: "item-1", text: "ready" })
  },
})
```

实现函数的第二个参数带 `signal`（取消）和 `context.error(...)`（抛出已声明的错误，返回或 throw 都行）。一个插件可以注册多个 RPC，`dispose` 掉注册就移除。

```ts
import { OpenCode } from "@opencode/client"
import { Acme } from "opencode-acme-plugin/rpc"

const client = OpenCode.make({
  baseUrl: "http://localhost:4096",
})

const acme = client.rpc(Acme)
const result = await acme.search({ query: "hello" })
```

TUI 插件用 `context.client.rpc(Acme)`，GUI 插件用 `ctx.client.rpc(Acme)`，拿的都是现成的客户端。`ctx.client` 要在调用处现读——server 重启后它会变；server 连不上时所有调用都 reject。

### 订阅事件

```ts
const unsubscribe = acme.events.on("updated", (event) => {
  console.log(event.type, event.location.directory, event.data.text)
})

unsubscribe()
```

```ts
for await (const event of acme.events.subscribe("updated")) {
  console.log(event.data.text)
}
```

- 订阅用本地名（`updated`），收到的事件类型带前缀（`rpc.acme.updated`），每个事件带 `data` 和 `location`。
- 订阅只对活着的连接有效：断线的订阅者会漏事件；插件卸载会关掉它的订阅。
- 外部客户端会收到**所有位置**的事件，需要时分 `event.location` 判断。被调的 server 插件必须已配置且在运行。

## 七、TUI 插件

TUI 插件扩展终端界面：命令、路由、slot、Markdown 渲染器、通知、本地状态。它是插件包的 `./tui` 部分，通常和 server 部分放在一起。

```tsx
// src/tui.tsx
import { Plugin } from "@opencode/plugin/tui"

export default Plugin.define({
  id: "acme.cli",
  setup(context) {
    context.ui.toast.show({ message: "TUI plugin loaded", variant: "success" })
  },
})
```

直接 import `@opencode/plugin/tui`，OpenCode 在运行时解析这个导入，本地 TUI 插件不需要指向 OpenCode 源码的绝对路径。

| 上下文 | 内容 |
|---|---|
| `context.options` | 配置里的 `options` |
| `context.app` | `version`、`channel` |
| `context.location`、`context.data` | 当前位置；缓存数据（位置、会话、项目、shell、VCS、各类目录数据）|
| `context.client` | 生成的 OpenCode 客户端，能调连着的 server，**包括远程 server** |
| `context.renderer`、`context.theme` | OpenTUI 渲染器、主题 token |
| `context.ui` | `toast`、`dialog`、`router`、`tabs`、`slot`、`model` |
| `context.keymap`、`context.markdown` | 快捷键层、代码块渲染器 |
| `context.storage` | 持久存储与内存存储 |
| `context.attention` | 系统通知与提示音 |

### 事件

```ts
const stopPermission = context.data.on("permission.asked", (event) => {
  context.ui.toast.show({ message: `Permission ${event.data.id}` })
})
const stopAll = context.data.listen(({ details }) => console.log(details.type))

return () => {
  stopPermission()
  stopAll()
}
```

`data.on` 订阅一个带类型的事件，`data.listen` 收全部 server 事件，都返回取消函数。

### 加命令和快捷键

```ts
context.keymap.layer(() => ({
  mode: "global",
  priority: 10,
  commands: [
    {
      id: "acme.status",
      title: "Show Acme status",
      group: "Acme",
      bind: "ctrl+g",
      palette: true,
      slash: { name: "acme", aliases: ["status"], arguments: true },
      enabled: () => true,
      suggested: true,
      run: async (input) => context.ui.toast.show({ message: input ?? "Ready" }),
    },
  ],
  bindings: ["acme.status"],
}))
```

一个 `layer` 同时注册命令面板、斜杠命令、键盘命令。`layer` 要在 `setup` 里调（`await` 之后也行），或者在组件里调。层在这两个时刻中先到的那个被移除：插件被禁用、重载、`setup` 失败；创建它的组件或响应式计算被销毁。

**层工厂必须是纯函数**。OpenCode 会先不带依赖追踪地求值一次来校验初始命令形状，再响应式地求值。命令形状错误（比如命令面板命令没给 `id`）会在 `layer()` 处抛出；按键绑定解析错误由 OpenTUI 处理；之后响应式更新里的错误走 Solid 的错误处理。

### 对话框与通知

```ts
const confirmed = await context.ui.dialog.confirm({
  title: "Continue?",
  message: "Run the Acme action?",
  label: { confirm: "Run", cancel: "Cancel" },
})
const name = await context.ui.dialog.prompt({ title: "Name", placeholder: "release" })
const mode = await context.ui.dialog.select({
  title: "Mode",
  current: "safe",
  options: [
    { title: "Safe", value: "safe", description: "Ask before changes" },
    { title: "Fast", value: "fast", disabled: false, category: "Advanced" },
  ],
})
```

`select` 的规则：

- `search` 接管匹配和排序，每个查询都会跑（空查询也算），只收到启用的选项。
- `actions` 显示在页脚，默认收到选中的值、没有选中时不可用；不需要选中的动作用 `selection: "none"`。动作不会关闭对话框，也不会让 promise 落定。
- Enter 或点选项落定为选中的值；Escape、`clear()`、或弹出另一个对话框，落定为 `undefined`。
- **别绑 `ctrl+n`、`ctrl+p`**，对话框留着做导航，它自己的绑定优先。

```ts
context.ui.toast.show({
  title: "Acme",
  message: "Saved",
  variant: "success",
  duration: 3000,
})
```

```ts
const result = await context.attention.notify({
  title: "OpenCode",
  message: "Session done",
  notification: { when: "blurred" },
  sound: { name: "done", volume: 0.5, when: "always" },
})
console.log(result.ok, result.notification, result.sound, result.skipped)
```

### 路由、存储

```tsx
const unregister = context.ui.router.register({
  name: "dashboard",
  render: ({ data }) => <text>{String(data?.title ?? "Acme")}</text>,
})
context.ui.router.navigate({ type: "plugin", name: "dashboard", data: { title: "Status" } })
context.ui.router.navigate({ type: "session", sessionID })
context.ui.router.navigate({ type: "home" })
return unregister
```

```ts
// 持久存储：跨重启保留，并在多个 TUI 实例间同步
const [settings, updateSettings] = context.storage.store("settings", {
  initial: { compact: false },
})
await updateSettings((draft) => {
  draft.compact = true
})

// 内存存储：插件重载还在，TUI 退出即丢
const [state, updateState] = context.storage.memory("state", {
  initial: { count: 0 },
})
updateState((draft) => {
  draft.count++
})
```

### 写给 OpenTUI 0.5 的插件要改什么

OpenCode 用自带的 OpenTUI 跑插件。从 OpenTUI 0.6 起：

- `SyntaxStyle.create()`、`SyntaxStyle.fromStyles()`、`SyntaxStyle.fromTheme()`、`TextBuffer.create()`、`EditBuffer.create()` 的最后一个参数是 owner；`OptimizedBuffer.create()` 在 `owner` 选项里传。传 `context.renderer.nativeScene`。OpenTUI 0.5 会忽略这个多余参数，所以插件在旧版 OpenCode 上仍能跑。
- `@opencode/theme/tui` 的 `generateSyntax()` 第二个参数是 owner：`generateSyntax(context.theme, context.renderer.nativeScene)`。旧版 `@opencode/theme` 不带 owner 构建样式，这个包也要更新。
- `getLayoutNode()` 已移除。样式读取改成 renderable 上的同名方法（OpenTUI 0.6.5 及以后）；`getComputedLayout()` 等计算位置与尺寸的读取换成 `getLayout()`，`markDirty()` 换成 `invalidateIntrinsicSize()`。

宿主 renderable 不属于插件 API，它们的结构和样式任何版本都可能变。完整变更见 OpenTUI 0.6.0 发布说明。

## 八、GUI 插件（Desktop，实验性）

GUI 插件给 OpenCode Desktop 加面板、命令、设置页和原生集成，SDK 是 `@opencode/plugin/gui`，是插件包的 `./gui-experimental` 部分，可以单独存在，也可以和 server、TUI 部分并列。

### 一个文件，两个进程

```tsx
// src/gui.tsx
import { shell } from "electron"
import { Plugin } from "@opencode/plugin/gui"

export default Plugin.define({
  setup(ctx) {
    // 窗口代码：Solid 组件、ctx.layout、ctx.add(Command, …)
  },
  main(ctx) {
    // 主进程代码：electron、Node 内建模块、ctx.windows
    ctx.windows.on("open", () => shell.beep())
  },
})
```

- `setup` 在**每个**桌面 App 窗口里跑：贡献面板、命令、设置页、slot、server 来源、链接处理、样式。
- `main` 在 Electron 主进程里跑**一次**：提供带类型的 `Ipc` 契约、原生菜单项、`WebContentsView` 嵌入、Node 与 Electron 集成。
- 两个进程都会求值整个 `./gui-experimental` 文件、读它的默认导出。在另一个进程里用不到的模块会被换成「惰性占位符」：窗口里 `electron` 和 Node 内建模块是占位符；主进程里 Solid 和窗口专属模块是占位符。占位符接受模块作用域里的任何属性读取、调用、构造。所以**各进程的代码写进各自的 setup**——跑错进程的代码拿到的是占位符，不是能用的值。
- GUI 不声明 id：取 server 部分的 `id`，没有 server 部分就取包名（没有 `name` 的本地目录取目录名），读作 `ctx.id`。

### 包与构建

```json
{
  "name": "opencode-acme-plugin",
  "type": "module",
  "exports": {
    ".": "./src/index.ts",
    "./tui": "./src/tui.tsx",
    "./gui-experimental": "./dist/gui-experimental.cjs"
  },
  "dependencies": {
    "@opencode/plugin": "latest"
  },
  "devDependencies": {
    "solid-js": "^1.9.0",
    "vite": "^7.0.0",
    "vite-plugin-solid": "^2.11.0"
  }
}
```

`./gui-experimental` 必须是**一个预构建的 CommonJS 文件**，用 `@opencode/plugin/gui/vite` 的 Vite 预设构建：

```ts
// vite.config.ts
import { defineConfig } from "vite"
import { gui } from "@opencode/plugin/gui/vite"

export default defineConfig({ plugins: [gui()] })
```

```bash
vite build
```

预设做四件事：用 `vite-plugin-solid` 编译 Solid JSX；产出一个 CommonJS 文件并内联所有动态 `import()`（App 加载不了第二个 chunk）；把 App 的共享模块、Electron、Node 内建模块保持 external，其余依赖全部打包；遇到别的 `effect/*`、`solid-js/*`、`@opencode/*` 模块就让构建失败——App 不提供它们，打进去的副本也共享不到 App 的实例。

| 选项 | 默认值 | 含义 |
|---|---|---|
| `entry` | `src/gui.tsx` | 默认导出 `Plugin.define` 的文件 |
| `outFile` | `dist/gui-experimental.cjs` | `./gui-experimental` 导出指向的包 |

依赖只装构建工具：`bun add -d vite vite-plugin-solid solid-js`；`main` 里要用 Electron 和 Node 的类型，再加 `bun add -d electron @types/node`。

| 进程 | 提供给包的模块 |
|---|---|
| 两个进程 | `effect`、`@opencode/plugin/gui`、`@opencode/plugin/gui/main`、`@opencode/plugin/rpc`、`@opencode/schema/rpc`、`@opencode/client`、`@opencode/client/effect` |
| 仅窗口 | `solid-js`、`solid-js/web`、`solid-js/store`、`@opencode/client/solid`、`@opencode/plugin/gui/{file,review,browser}` |
| 仅主进程 | `electron`、`node:fs` 这类 Node 内建模块 |

要求一个两个进程都不提供的模块，插件的 GUI 就失败。

### 在哪加载、怎么重载

- Desktop 从它自己的后台 server 加载 GUI 入口，那个 server 已经加载了你配置里的插件，所以 GUI 不引入新的代码来源。想让每个窗口都能用，把插件配在全局 `opencode.json(c)`。
- TUI 从 `cli.json` 读插件，桌面 App **只读** `opencode.json(c)`。只带 TUI 部分、被用户写在 `cli.json` 里的包，一旦加了 `./gui-experimental`，也得在 `opencode.json(c)` 里列一次。
- 主进程用它独有的凭据列插件、读包，再把同一份集合发给各窗口。窗口无法提供主进程代码。
- **server 部分加载失败的插件没有 GUI。**
- 本地开发用 `vite build --watch`：每次重建会在所有窗口和主进程里重载该插件的 GUI，server 入口不重启。本地目录的 `package.json` 有 `name` 和 `exports` 就按它们解析 `./gui-experimental`；没有就在根目录加载 `gui-experimental.cjs`（或 `.js`），入口必须是这两种后缀。
- 已安装包的 GUI 只随版本变化；改插件 `options` 会重载；`opencode plugin update` 更新完成后替换包的 GUI。
- 整个 `./gui-experimental` 文件在窗口启动时求值，模块作用域和 `setup` 要轻，重活放进组件、`createKeyed` 或 `createLatest`。
- App 自带插件的 id 是保留的：你的 id 与其中某个相同、用 `.` 嵌在它下面、把它嵌在自己下面、或者落在 `opencode` 命名空间里，GUI 都不加载，**Settings > Extensions > Plugins** 里显示为未加载。
- 关插件：设置页里的开关只关它的桌面 UI；整个关掉要在 `plugins` 里加 `-` 和它的 ID（如 `"-acme"`），或从 `opencode.json(c)` 删掉，或 `opencode plugin remove <package>`。

### 声明与契约

```ts
// src/gui/definition.ts
import { Schema } from "effect"
import { Plugin, Store } from "@opencode/plugin/gui"

export const definition = Plugin.define({
  os: ["macos", "linux"],
  stores: {
    prefs: Store.global(Schema.Struct({ enabled: Schema.Boolean }), { enabled: true }),
  },
  i18n: {
    en: { title: "Acme", "command.open": "Open Acme" },
  },
})
```

| 字段 | 含义 |
|---|---|
| `os` | 限定操作系统（`macos`、`windows`、`linux`），省略则全平台；不含当前系统时不运行，设置页保留该行并标「Not available on this system」|
| `stores` | 窗口的持久状态，读作 `ctx.stores.<key>` |
| `icons` | 插件自己的图标（SVG 文本），读作 `ctx.icons.<name>` |
| `i18n` | 按语言的文案，`ctx.t(key, params)`、`ctx.plural(key, count)`；英文补齐其它语言缺的键 |
| `setup` / `main` | 至少定义一个，都没有则加载失败 |

`ctx.options` 是配置条目里的 `options`，和 server 部分拿到的是同一份。`ctx.app` 有 `name`、`version`、`channel`、`platform`（`desktop` 或 `web`）、`packaged`。

跨进程、跨插件通信用 token，全部放进 `contract.ts`。token 只含类型和 id（`Ipc` 再带上 schema），别的插件不用导入你的运行时代码：

- `ctx.provide(token, impl)`：提供自己的 token——窗口 `setup` 里的 `Contract`，或 `main` 里的 `Ipc`。
- `ctx.use(token)`：跟随别的插件提供的 contract 或 `Ipc`，返回一个 `Live` 访问器。
- `ctx.main(ipc)`：拿到自己 `main` 提供的 `Ipc` 的客户端。

一个插件只能提供 id 等于自己 id、或以自己 id 开头（`<id>.<name>`）的 token，`ctx.provide` 对其它 id 直接抛错；`ctx.main` 对自己 id 之外的 `Ipc` 也抛错。契约与 `Live` 的细节超出本轮资料，以官方 `/build/plugins/gui` 为准。

## 九、从 V1 迁移

### 配置

`plugin` 改名 `plugins`；「包名 + 选项」的元组改成对象：

```jsonc
// V1
{
  "plugin": [
    "opencode-example-plugin",
    ["./plugin/local.ts", { "enabled": true }]
  ]
}

// V2
{
  "plugins": [
    "opencode-example-plugin",
    {
      "package": "./plugin/local",
      "options": { "enabled": true }
    }
  ]
}
```

配置的本地路径必须是目录。上例里把移植后的实现挪到 `./plugin/local/index.ts`；配置里写 `./plugin/local.ts` 这个文件会被跳过，并在日志里告警。挪的时候把依赖它的模块一起带走。

### 入口与上下文

| V1 | V2 |
|---|---|
| `directory` | `ctx.location.directory` |
| `project` | `ctx.location.project` |
| `client` | 领域方法，如 `ctx.session`、`ctx.permission`、`ctx.agent` |
| 插件选项参数 | `ctx.options` |
| 返回的 `dispose()` | `setup` 返回的清理函数 |
| 返回的 `event` | `ctx.event.subscribe()` |
| 返回的 config / model / tool 改动 | 对应领域的 `transform(...)` |
| `$` Bun shell 助手 | 自己引入并管理插件用的进程 API |

其余迁移动作（hook、请求 hook、自定义工具、事件与清理、选项与持久化）的写法都在上文第四、五节。

### 旧文里几条 V1 经验，V2 未核实

- V1 的安装命令是 `opencode plugin <module>`（别名 `opencode plug`），会自动更新配置。V2 是 `add` 子命令；别名还在不在，资料没写。
- V1 的包缓存在 `~/.cache/opencode/node_modules/`，本地插件要用外部包就在配置目录放 `package.json`，启动时 `bun install`。V2 资料没再提这两条。
- V1 里与内置工具同名的插件工具优先。V2 只明确了「后注册的 transform 能更新、替换、移除先前的改动」；同名覆盖内置工具这一条别依赖。
- V1 里 `console.log` 在插件进程里不可见，要走日志接口。V2 的官方示例大量直接用 `console.log`，GUI 的 `main` 里用 `ctx.log.write("info", "acme started")`；V2 下 `console.log` 的可见性没有明确结论，以实测为准。

### 一个包暂时同时支持 V1 和 V2

```ts
// src/index.ts
import { Plugin } from "@opencode/plugin"

export default {
  ...Plugin.define({
    id: "example",
    async setup(ctx) {
      await ctx.tool.hook("execute.before", () => {
        console.log("A tool is about to run")
      })
    },
  }),
  async server() {
    return {
      "tool.execute.before": async () => {
        console.log("A tool is about to run")
      },
    }
  },
}
```

V1 调 `server()`，V2 调 `setup()`。两套 API 仍然是分开的，这个形状不会自动翻译 hook。V1 对象入口在 OpenCode `1.18.29` 及以后才支持；要支持更老的 V1 版本，就分开出版本或入口，并测你声称支持的最老版本。支持窗口结束后把 V1 实现删掉。

### 移植完逐项验证

1. 确认插件的 ID 和来源出现在活跃插件列表里。
2. 把每个注册的 hook、transform、工具、命令、事件订阅都跑一遍。
3. 重载或移除插件，验证清理生效。
4. 拿一个干净的项目测插件选项和持久化状态。
5. 发布的包要测**装上去的包**，不能只测 workspace 链接的副本。

## 十、踩坑

**1. 插件配了、没报错、也不干活**
症状：升级到 V2 后旧插件静默失效。原因：V1 的实现在 V2 里不运行，配置被自动规范化了，所以看起来一切正常。解法：按第九节移植，把 `async (...) => ({ ... })` 换成 `export default Plugin.define({ id, setup })`。

**2. 本地插件被跳过**
症状：插件列表里没有它。原因：配置的本地路径指向单个文件。解法：改成目录，入口放 `index.ts`；或者放进 `.opencode/plugins/` 让它自动发现。

**3. 放在项目根的 `plugins/` 没被加载**
原因：只有 `.opencode/plugins/`（和 `.opencode/plugin/`）会被自动发现。解法：显式写进 `plugins` 数组，或挪到 `.opencode/` 下。

**4. 改了外部数据，模型目录没变**
原因：transform 回调捕获的输入不会被自动监控。解法：数据更新后调对应领域的 `reload()`；只有 model transform 的输入变了就用 `ctx.model.reload()`。

**5. 同一个回调跑了很多次，里面的一次性动作重复执行**
原因：transform 是可重放的，注册表每次变化都会重放一遍。解法：回调里只做同步的状态编辑，把加载、定时器、子进程放到回调外面。

**6. 装了带范围的插件，行为突然变了**
原因：`name@latest`、`^`、`~`、Git 分支这类写法会在启动时和之后每 24 小时自动更新。解法：要可复现就钉精确版本或 commit hash；新版加载失败时旧版会继续运行，不用重装。

**7. 事件里拿到的位置不对**
原因：`ctx.location` 是插件实例的位置，不是事件对应会话的位置。解法：要精确就读事件或会话自己的数据。

**8. RPC 事件发不出去，或订阅方收不全**
原因：事件数据不是对象（标量、数组、`null`）；或者订阅者中途断线。解法：没数据就发空对象 schema；订阅只对活着的连接有效，断线期间的事件会丢。

**9. TUI 快捷键和对话框导航打架**
原因：绑了 `ctrl+n` 或 `ctrl+p`，对话框保留这两个键做导航且优先级更高。解法：换键。

**10. 桌面端看不到插件的 GUI**
依次查：插件有没有配在**全局** `opencode.json(c)`（桌面 App 只读它，不读 `cli.json`）；server 部分有没有加载成功（失败则没有 GUI）；`./gui-experimental` 是不是一个预构建的 CommonJS 文件；插件的 id 有没有撞上 App 自带插件的保留 id。加载失败时在 **Settings > Extensions > Plugins** 点 **Reload** 再试。

**11. GUI 里 `electron` 或 Solid 的调用返回了奇怪的空东西**
原因：代码跑在了另一个进程里，拿到的是惰性占位符。解法：窗口代码留在 `setup`，主进程代码留在 `main`；窗口专属的导出（`Command`、`bindPlugin`、`createKeyed`）只在 `setup` 里用。

**12. 想关掉 `opencode.provider.*`，关不掉**
原因：`opencode.config.policy` 和 `opencode.provider.opencode` 这两个内置插件忽略禁用，仓库关不掉策略执行。这是设计如此。

**13. 调试时怀疑插件没加载**
先在 `setup` 第一行打一条日志（V2 官方示例的写法是 `console.log(\`loaded in OpenCode ${ctx.app.version}\`)`），确认加载与否，再查别的。`console.log` 在 V2 各类插件进程里的可见性见第九节的存疑说明。

## 十一、决策指引

| 需求 | 选什么 | 别用什么 |
|---|---|---|
| 给模型加一个新能力（查库、调内部 API）| MCP server（见 [08-MCP](./08-MCP.md)）| Plugin 自定义工具 |
| 让模型按某套流程做事 | Skill（见 [05-Skill](./05-Skill.md)）| Plugin |
| 每类工具调用前后插一道逻辑（审计、拦截）| Server 插件的 `ctx.tool.hook(...)` | 改内置工具 |
| 只允许某些模型 / provider | `permissions`、`policies` 配置（见 [13-配置详解](./13-配置详解.md)）| 写插件——配置层能做就别上代码 |
| 禁用某个插件 | `plugins` 里加 `-`，或 `plugin.use` 策略 | 删文件 |
| 模型目录要按外部数据源动态生成 | `ctx.provider.transform(...)` + `reload()` | 静态配置 |
| 终端里加面板、斜杠命令 | TUI 插件 | Server 插件 |
| 桌面端加可视化面板 | GUI 插件（接受它是实验性）| — |
| 终端 / 桌面要调 server 侧重活 | RPC | 让客户端直连数据库 |
| 一套 V1 插件要继续维护 | 过渡期用 `setup()` + `server()` 双栈，测最老的 V1 版本 | 指望自动翻译 |

原则不变：MCP、Skill、Command 能解决的需求，优先用这三个；只有需要 hook OpenCode 内部事件（如 `session.idle`、`permission.asked`）才上 Plugin，避免把团队约定锁死在代码里。

按深浅抄作业：小白先装现成的包插件（`opencode plugin add <包名>`，用 `opencode plugin list` 确认）；进阶在 `.opencode/plugins/` 下写一个带 `id` 的 `Plugin.define`，用 `ctx.tool.transform` 加自定义工具；资深才去 `ctx.tool.hook("execute.before", ...)` 做权限拦截——回调里抛错会直接阻止该工具执行，拦截逻辑别误伤正常调用。

## 参考来源

- OpenCode 官方文档（V2，2026-11-23 抓取，2026-11-24 复核）：Plugins `/plugins`；Build a plugin · Server `/build/plugins/server`、TUI `/build/plugins/cli`、GUI `/build/plugins/gui`、Effect `/build/plugins/effect`、Plugin RPC `/build/plugins/rpc`；Migrate plugins from V1 `/build/plugins/migrate-v1`。站内路径的前缀以官方站点为准。
- [opencode.ai/docs/plugins](https://opencode.ai/docs/plugins/)（2026-08-27 首次核实，V1 口径）。
- [OpenTUI 0.6.0 发布说明](https://opentui.com/docs/releases/0.6.0)（官方 TUI 插件页引用，2026-11-23）。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
