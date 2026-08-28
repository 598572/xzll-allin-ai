# Plugin（插件，进阶）

> 用 JS/TS 模块扩展 OpenCode 行为的机制，能 hook 进各种事件改默认行为。对应 Claude Code 的 Hooks，但 OpenCode 是独立 npm 包，更工程化。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md) | CC 的 Hooks 见 [../claude-code/07-Hooks.md](../claude-code/07-Hooks.md)
>
> 基于 [opencode.ai/docs/plugins](https://opencode.ai/docs/plugins/) 核实（核实日期 2026-08-27），版本以官方为准。

**是什么**：用 JS/TS 模块（npm 包或本地文件）**扩展 OpenCode 行为**的机制，能 hook 进各种事件（chat 开始、工具调用前后、permission 判断等）改默认行为。官网 plugins 页：「Plugins allow you to extend OpenCode by hooking into various events and customizing behavior」。

**什么时候用**：想在每次会话结束弹个系统通知、想把工具调用日志全量记到公司监控、想在 AI 碰到 `.env` 前拦一道——这些 MCP 干不了（MCP 是「给 AI 加工具」），Plugin 干（「给 OpenCode 这个程序本身加行为」）。对应 Claude Code 的 Hooks，但 OpenCode 的 Plugin 是独立 npm 包，更工程化。

**两种加载方式**：

1. **本地文件**（放插件目录，启动时自动加载）：
   - `.opencode/plugins/` — 项目级
   - `~/.config/opencode/plugins/` — 全局级

2. **npm 包**（`opencode.json` 的 `plugin` 数组）：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "plugin": ["opencode-helicone-session", "opencode-wakatime", "@my-org/custom-plugin"]
}
```

不想手改配置，直接 `opencode plugin <module>`（别名 `opencode plug`）装现成插件，它会自动更新 `opencode.json`。

**npm 包安装与缓存**：启动时用 Bun 自动装，缓存在 `~/.cache/opencode/node_modules/`。本地插件要用外部包时，在配置目录加 `package.json`，OpenCode 启动跑 `bun install`：

```json
{ "dependencies": { "shescape": "^2.1.0" } }
```

**加载顺序**（所有来源都加载，钩子按序执行）：

1. 全局配置 `~/.config/opencode/opencode.json`
2. 项目配置 `opencode.json`
3. 全局插件目录 `~/.config/opencode/plugins/`
4. 项目插件目录 `.opencode/plugins/`

**最小插件示例**（macOS 会话完成通知，用 Bun Shell）：

```typescript
import type { Plugin } from "@opencode-ai/plugin"

export const NotificationPlugin: Plugin = async ({ $ }) => {
  return {
    event: async ({ event }) => {
      if (event.type === "session.idle") {
        await $`osascript -e 'display notification "Session completed!" with title "opencode"'`
      }
    },
  }
}
```

**自定义工具示例**（用 `@opencode-ai/plugin` SDK 的 `tool` 函数 + Zod schema）：

```typescript
import { type Plugin, tool } from "@opencode-ai/plugin"

export const CustomToolsPlugin: Plugin = async (ctx) => {
  return {
    tool: {
      mytool: tool({
        description: "This is a custom tool",
        args: { foo: tool.schema.string() },
        async execute(args, context) {
          const { directory, worktree } = context
          return `Hello ${args.foo} from ${directory} (worktree: ${worktree})`
        },
      }),
    },
  }
}
```

> **重名优先级**：插件自定义工具若与内置工具同名，**插件工具优先**（覆盖内置）。想给某个工具加前/后处理，用同名包装是个省事套路。

![图：OpenCode 插件 hooks 数据流](../assets/plugin-hooks-flow.png)

**hook 事件类型速查**（按类别，官网 plugins 页 Events 段）：

| 类别 | 事件 |
|---|---|
| 工具 | `tool.execute.before`、`tool.execute.after` |
| 会话 | `session.created`、`session.compacted`、`session.deleted`、`session.diff`、`session.error`、`session.idle`、`session.status`、`session.updated` |
| 消息 | `message.updated`、`message.part.updated`、`message.part.removed`、`message.removed` |
| 文件 | `file.edited`、`file.watcher.updated` |
| 权限 | `permission.asked`、`permission.replied` |
| TUI | `tui.prompt.append`、`tui.command.execute`、`tui.toast.show` |
| Shell | `shell.env` |
| LSP | `lsp.client.diagnostics`、`lsp.updated` |
| 命令 | `command.executed` |
| 安装 | `installation.updated` |
| 服务端 | `server.connected` |
| TODO | `todo.updated` |
| 实验性 | `experimental.session.compacting`（压缩前触发，可注入 context） |

**SDK 上下文参数**（插件函数收到的对象）：`project`（项目信息）、`directory`（工作目录）、`worktree`（git 工作树路径）、`client`（OpenCode SDK 客户端，与 AI 交互）、`$`（Bun Shell API，执行命令）。

**踩坑 / 注意**：

- 日志**用 `client.app.log({ body: { service, level, message, extra } })`** 代替 `console.log`——后者在 plugin 进程里不可见，调试会怀疑插件没加载。
- `tool.execute.before` 抛错会**阻止该工具执行**——这是写「.env 保护」「敏感路径拦截」类安全插件的入口，但也要小心别误伤合法调用。
- 同名同版本 npm 包只装一次；本地与名称相似的 npm 插件**分别独立加载**（不会去重）。

**最佳实践**：Plugin 是 OpenCode 的「进阶出口」——MCP / Skill / Command 能解决的需求，优先用这三个；只有需要 hook OpenCode 内部事件（如 session.idle、permission.asked）才上 Plugin，避免把团队约定锁死在代码里。

**按深浅抄作业**：小白先装现成 npm 插件（`opencode plugin opencode-wakatime` 这类）；进阶写一个 `tool()` 自定义工具（上面示例复制改改）；资深才去 hook `tool.execute.before` 做权限拦截——注意它抛错会直接阻止该工具执行，拦截逻辑别误伤正常调用。

> 完整 plugin 安装 / 开发 / hook 事件清单见 [12-命令速查表](./12-命令速查表.md) 第 9 节。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
