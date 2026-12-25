# Mods 与动态工作流：给 Claude Code 加界面、加命令、介入工具调用，再用脚本编排大量 subagent

> 对照 Claude Code 官方文档 [Mods overview](https://code.claude.com/docs/en/plugins/mods/overview.md)、[Create a mod](https://code.claude.com/docs/en/plugins/mods/create.md)、[Mods reference](https://code.claude.com/docs/en/plugins/mods/reference.md)、[Draw in the interface with a mod](https://code.claude.com/docs/en/plugins/mods/interface.md)、[React to events with a mod](https://code.claude.com/docs/en/plugins/mods/events.md)、[Use the mods API](https://code.claude.com/docs/en/plugins/mods/api.md)、[Test a mod](https://code.claude.com/docs/en/plugins/mods/test.md)、[Troubleshoot a mod](https://code.claude.com/docs/en/plugins/mods/troubleshoot.md)、[Dynamic workflows](https://code.claude.com/docs/en/workflows.md)、[Code Mode](https://code.claude.com/docs/en/code-mode.md)、[Advisor tool](https://code.claude.com/docs/en/advisor.md)、[Fast mode](https://code.claude.com/docs/en/fast-mode.md) 核实，核实日期 **2026-11-24**；版本以官方为准。

Skill、hooks、MCP 只能给 Claude 文字和工具。想多画一块界面、想在工具调用中间插一句、想让上百个 subagent 按脚本干活，要的是另外几样东西。本章先讲 **Mods**，再讲四个相邻能力：动态工作流、Code Mode、advisor tool、fast mode。

## Mods 是什么，和 Skills、插件、hooks、MCP 怎么分工

一个 mod 就是一个插件，区别只有一处：`hooks/hooks.json` 里有一个 `modules` 键，指向一个叫 **hooks module** 的 JavaScript 或 TypeScript 文件。文件导出 `register` 函数，里面每调一次 `on(事件名, 处理函数)`，就注册了一个事件处理器。不需要 Node.js、打包器或构建步骤，它直接加载 `.js` 和 `.ts`；Claude Code 自己的 `/diff` 就是这么做的。

叫法先统一：官方把 mod 的事件处理器直接叫 **hook**，把设置文件里配的那种叫 **settings hook**，本章照用。根本差别在**运行位置**：settings hook 是设置文件里的 shell 命令、HTTP 请求或 prompt，跑在 Claude Code 外面；mod 的 hook 是跑在 Claude Code 进程里面的函数。Claude Code 在每个「即将动手」的时刻发事件，你的 hook 在它动手之前运行，有三种选择：

| 动作 | 写法 | 效果 |
| :- | :- | :- |
| 观察 | 做完自己的事，`return next(e)` | 事件原样往下传 |
| 改写 | `return next({ ...e, 字段: 新值 })` | 后面的 hook 和 Claude Code 只看得到改过的版本 |
| 应答 | 不调 `next`，直接 `return { ... }` | 链路短路，后面的 hook 和 Claude Code 的默认行为都不跑 |

| 手段 | 运行位置 | 典型用途 |
| :- | :- | :- |
| Settings hook（[Hooks](./07-Hooks.md)） | Claude Code 外 | 在事件点上跑脚本、拦截、发通知 |
| Skill（[Skills](./05-Skills.md)） | 外 | 给 Claude 一套说明 |
| MCP server（[MCP](./06-MCP.md)） | 外 | 给 Claude 工具 |
| **Mod**（插件的一种，见 [Plugins](./11-Plugins.md)） | **Claude Code 内** | 下面五件事 |

mod 在进程内，所以做得到外面几种做不了的事：

1. **画一块你能操作的界面**：transcript 旁边的 pane，或 prompt 上方的 band，带 tab、按钮、文本框。
2. **重绘 Claude Code 自带的界面**：比如工具调用那一行、spinner（加载提示）、提问对话框。
3. **介入一次工具调用或一次请求**：扣住调用问你一句；不跑工具直接替它应答；把某一次请求发给另一个模型。
4. **用命令跑你自己的代码**：`/command` 立刻执行你的函数，不占 Claude 的 turn。
5. **在 hook 之间共享数据**：同一个文件里的变量大家都能读。

官方的态度很直接：settings hook、Skill 或 MCP server 已经能做的事，先别写 mod。

| 你的需求 | 选它 |
| :- | :- |
| 改完文件自动格式化、拦一条命令、完成时响铃 | settings hook |
| 教 Claude 一套排查流程 | Skill |
| 界面上要一块带按钮和 tab 的区域；危险命令弹自定义对话框等用户拍板 | mod |
| 几十上百个 agent 按固定脚本并行跑 | 动态工作流 |

Mods 在 Claude Code CLI、Desktop app 的 Code tab、VS Code 扩展里都能用；`claude -p` 和云会话里的加载行为不同，以官方 overview 的 Where mods run 一节为准。

**为什么偏偏是 mod 能画界面、能改事件**。官方 overview 里有两条设计，解释了上面那张表。第一条：hook 想做任何超出自身代码的事——画界面、加命令、调模型、读文件、起进程、发请求——只有一条路，调 mods API，没有别的办法。第二条：hooks module 没有 Node.js API，没有 `setTimeout` 这类全局定时器，也没有自带的文件和网络访问，能用的只有 `URL`、`TextEncoder`、`AbortController`、`crypto.subtle` 这样的标准 JavaScript 和 Web API。可以这样理解两条合起来的后果：mod 的每个对外动作都走同一个入口，而且每个入口调用本身也是事件，名字就是去掉 `$.` 的「命名空间.方法」，`$.fs.read` 对应 `fs.read`。于是 Claude Code 不运行你的代码，就能列出它监听哪些事件、调了哪些方法，下面 `claude plugin validate` 的输出就是这么来的；排在链路前面的 mod 也能观察、改写或拒绝你的调用，组织限制 mod 能碰什么，靠的就是这一层。settings hook 是 Claude Code 之外的一个进程，给它输入、等它输出，中间它做了什么无从列出。

还有一条边界：mod 能重绘 Claude Code 界面的大部分，但权限提示不是 render site，它给你看的内容 mod 改不了。Claude 提问用的对话框 `AskUserQuestion` 是 render site，可以改。

这几种手段不是四选一的包。一个插件可以同时装 skill、MCP server 和 hooks module，所以要选的是「这件事用哪种机制做」，不是「装哪种插件」。照官方的对比表：

| | 能改什么 | 能不能画界面 | 写什么 | 什么时候选它 |
| :- | :- | :- | :- | :- |
| Mod | 工具调用、prompt、命令、turn，以及界面画什么 | 能 | JavaScript 或 TypeScript | 要 pane、prompt 上方的 band、自定义命令，或要改写一个事件 |
| Settings hook | 一次工具调用或 prompt 走不走、工具调用的参数和结果、加给 Claude 的上下文 | 不能 | 一段脚本加 `settings.json` 里的一条 | 手里已有一段脚本，想拦、放行或记录一个事件 |
| Skill | Claude 知道什么、做什么 | 不能 | Markdown | 总在把同一段说明贴进对话 |
| MCP server | Claude 有哪些工具 | 不能 | 任何语言写的 server | Claude 要接一个外部系统 |

选错的代价两边不一样。该用 settings hook 却写了 mod，等于把一段本可以留在外面的脚本搬进 Claude Code 进程，还带着你的全部权限，沙箱管不到它（下一节细说）。该用 mod 却写了 settings hook 或 Skill，代价是做不成：前两种没有画界面的入口；Skill 是说明，Claude 读了照不照由它判断，hook 则是在 Claude Code 动手之前必然先运行的一段代码。MCP server 和 mod 注册的工具，Claude 用起来一样，区别在前者是外部进程、什么语言都行，后者的工具跟着 mod 跑在进程内。

同一个 mod 放在不同地方跑，结果不一样：

| 在哪里运行 | hook 跑不跑 | mod 画的东西出不出来 |
| :- | :- | :- |
| 终端里的 `claude`，包括编辑器的集成终端和 JetBrains 插件 | 跑 | 出来 |
| Desktop app 的 Code tab，WSL 和 SSH 会话除外 | 跑 | 出来，只限终端的元素除外 |
| Desktop app 的 WSL 会话 | 不跑，WSL 会话里插件不可用 | 不出来 |
| Desktop app 的 SSH 会话，而 mod 只装在你的电脑上 | 不跑，Desktop 不会把 hook 拷到远端机器 | 不出来 |
| VS Code 扩展的聊天面板 | 跑 | 出来，要扩展 2.1.299 或更新；不拉取 feature flag 的会话要 2.1.304 或更新 |
| `claude -p` 和 Agent SDK | 跑 | 不出来 |
| 从 claude.ai 或移动端用 Remote Control | 跑，在你电脑上的那个会话里 | 在你电脑上的终端里 |
| 云会话 | 能进到云会话里的插件才跑 | 不是每个会话都出来 |

hook 不挑提供商，Amazon Bedrock、Google Cloud 的 Agent Platform、Microsoft Foundry 上照样跑。所以会画图的 mod 先在 hook 里看 `e.surface`，弄清自己在哪个 app 里；在什么都不画的地方，退回 transcript 里的一行灰字或命令的文字回复。

## 版本、开关与安全边界

Mods 默认开启。终端里要求 Claude Code v2.1.287 或更新，Desktop app 自带的一份从 v2.1.286 起支持。检查版本：终端里 `claude --version`；Desktop app 在 Code tab 的本地会话里输入 `/status`，看 **Claude Code** 那一行。早期访问时设过的 `CLAUDE_CODE_ENABLE_FUNCTION_HOOKS` 删掉：v2.1.287 起不再读取，设成 `0` 也关不掉 mods。

想关，先定范围：只关一个，在 `/plugin` 的 **Installed** tab 里禁用或卸载它的插件；本次会话全关，启动时加 `--safe-mode`，你其它的定制也一起停；每次会话都关，在 `~/.claude/settings.json` 里设 `"disableAllHooks": true`，settings hook 和自定义 status line 也停，组织管理的部分继续跑。

`disableAllHooks` 和组织侧的 `allowManagedModsOnly` 都只停 mod 这一层：插件还在，它的 skills、commands、agents、MCP servers 照常加载。

**内置的 mod 不受那几个开关管**。Claude Code 自己的一些功能就是 mod。在 `/plugin` 里切到 **Installed** tab，它们列在 **Built-in** 下面；既不能更新也不能卸载，`disableAllHooks`、`--bare`、`--safe-mode` 这些停已安装 mod 的设置和参数对它们也不起作用。`/plugin` 里那行灰字（如 `1 mod active · first-mod`）只数非内置的 mod，想确认自己装的 mod 加载没有，看那一行。

| `/plugin` 里的名字 | 干什么 | 怎么关 |
| :- | :- | :- |
| `cc-plugin-agents-md` | 把 `AGENTS.md` 当项目指令加载 | 在 `/plugin` 里禁用，或改选加载哪些指令文件 |
| `cc-plugin-diff` | 接管 `/diff`，画它的 pane | 在 `/plugin` 里禁用；`/diff` 命令还在，由 Claude Code 内置的版本应答 |
| `cc-plugin-plugin-authoring` | 给 Claude 写 mod 用的 `plugin-authoring` skill，只有 skill、没有 mod 代码 | 在 `/plugin` 里禁用 |
| `cc-plugin-sec-default` | 内置 guard，看住组织管理的东西不被用户装的 mod 动 | 关不了；管理员在托管设置里定它排在哪 |
| `cc-plugin-telemetry` | 发送 Claude Code 和内置 mod 记录的分析数据 | 在 `/plugin` 里禁用，或关掉分析，比如设 `DISABLE_TELEMETRY` |
| `cc-plugin-you-should-know` | 一个旁路 agent 发现你可能漏掉的东西时，在 prompt 上方显示一条提示 | 默认关；开了之后在 `/plugin` 里禁用 |
| `cc-plugin-easel` | 给 Claude 一个画图表的工具，并在 MCP 结果是受支持的时序格式（如 Prometheus range query 的结果）时自动在下面画图 | 在 `/plugin` 里禁用；只想停自动画图，在 `/config` 里关 **Auto charts** |

`cc-plugin-sec-default` 就是下面安全部分要讲的那个 guard：它排在每个人装的 mod 前面运行；托管设置里设了 `prependPlugins` 时，只有那个列表点到它，它才加载。

**装别人的 mod** 走 marketplace：会话里 `/plugin install token-chart@your-org`，或 shell 里 `claude plugin install token-chart@your-org`（插件名、`@`、marketplace 名）。会话开着的时候在 shell 里装了或更新了 mod，要在会话里跑 `/reload-plugins`，否则下次启动 Claude Code 才加载。官方文档列了三个示例 mod：`token-weather` 在 prompt 上方画上下文窗口的预报；`blast-radius` 扣住 `rm -rf`、force push 这类危险 shell 命令，显示它会改什么，给继续和取消两个按钮；`replay-theater` 加一个 `/replay` 命令，逐步回看 Claude 上一轮做的文件编辑。示例 mod 同样以你的权限运行，加载前先用下面的 `claude plugin validate` 看一眼。

影响 mod 的设置和环境变量，官方参考页列了这些：

| 名称 | 在哪里设 | 作用 |
| :- | :- | :- |
| `CLAUDE_CODE_PLUGIN_DIRS` | 环境变量，或 `~/.claude/settings.json` 的 `env` | 像 `--plugin-dir` 那样加载插件目录，给传不了启动参数的 app 用。写绝对路径，用 `:` 分隔，Windows 上用 `;` |
| `CLAUDE_CODE_PLUGIN_DIR_WATCH` | 环境变量 | 保存时 mod 重不重载，默认值和取值见环境变量参考页 |
| `prependPlugins`、`appendPlugins` | 托管设置。没有托管设置也没有 `managed-mcp.json` 的机器上可以放用户设置，前提是会话的凭据不是 Team 或 Enterprise 的 `/login` | 插件 id 列表，如 `acme-guard@acme-tools`。`prependPlugins` 里的 mod 排在用户装的每个 mod 前面跑，`appendPlugins` 里的排在后面，都按列出的顺序 |
| `allowManagedModsOnly` | 托管设置，内置 guard 上的一个选项 | 只算作组织自己的 mod 和 Claude Code 内置的 mod 跑 hook，用户的 settings hook 照常跑 |
| `allowModsToOverrideDenyRules` | 托管设置，内置 guard 上的一个选项 | 允许用户装的 mod 批准一次工具调用，越过默认保持不变的大部分结果，包括 `deny` 规则 |
| `allowManagedHooksOnly` | 托管设置 | 拦掉不是组织自己的 hook 和已安装的 mod |
| `disableAllHooks` | 任何设置文件 | 写在托管设置里：已安装插件的 mod 和 hook 都不跑。写在用户自己的设置里：组织管理的部分继续跑 |
| `disableSideloadFlags` | 托管设置 | 启动时拒绝 `--plugin-dir` 和 `--plugin-url` |
| `pluginConfigs` | 用户设置或托管设置 | 存 mod 的 `userConfig` 值，按插件 id（如 `acme-guard@acme-tools`）或「名字加 `@inline`」（如 `first-mod@inline`，即用 `--plugin-dir` 加载的）索引 |

**安全**上先记住一句话：mod 是以你的权限运行的代码，而且不在沙箱里。沙箱隔离的是 Claude 跑的 Bash 命令，mod 启动的进程跑在沙箱外。它加载后能读写你的文件、启动进程、发网络请求，能读到环境变量和设置文件里的密钥，能看到并改写你的 prompt 和工具调用、给你的其它会话发消息，能在你被问到之前先批准工具调用，能用你的套餐或 API key 调模型。所以只装你信任的作者和 marketplace 的 mod。

还有一条：mod 可以批准很多本该被 `deny` 规则、`ask` 规则或 `PreToolUse` hook 拦下的调用，除非内置的 guard 拦着。本地终端会话里，`/plugin` 的 **Installed** tab 上有 `cc-plugin-sec-default`，说明 guard 在。权限确认弹窗它改不了。装之前先看它干什么：

```bash
claude plugin validate ./some-mod
```

输出里的 `hooks:` 行是它处理的事件，`calls:` 行是它要求 Claude Code 做的事，不用运行它就能看。对 `first-mod` 跑一遍，输出里有这样几行：

```text
  ❯ ./register.js hooks: session.start, tool.call, command.run{command=tally}, ui.render{component=Spinner}
  ❯ ./register.js calls: $.command.register, $.ui.invalidate

✔ Validation passed
```

`hooks:` 行上每个事件后面的大括号是它的 matcher，`calls:` 行是它调用的每个 mods API 方法。mod 读写了环境变量，还会多出 `env reads:` 和 `env writes:` 行；用了 `$.state`，有 `state reads:` 和 `state writes:` 行；每个能拒绝动作的 hook 另有一行，如 `gating hook without .catch: tool.call`，告诉你它有没有配 `.catch` 处理器。想处理的事件没出现在 `hooks:` 行上，Claude Code 也不会调它，常见原因是事件名拼错，命令会报错，如 `"tool.calls" is not an event`。`--strict` 把警告当错误，`--json` 输出机器可读的报告。

**静态分析为什么管得这么细**。`validate` 不执行代码，它对 hooks module 的源码做和加载时一样的静态分析，所以要守几条规矩，否则它找不到你的 hook 和调用：

- 每个 mods API 调用写全：`$`、命名空间、方法，如 `$.store.get('notes')`。`$` 只能传给同一文件顶层声明的函数，比如传给你自己的 `loadNotes`，`calls:` 行会写成 `$.store.get (via loadNotes)`；传给一个方法、hook 内部定义的函数、或从别的文件 import 进来的函数，校验会失败（`$.state` 用的 `read` 和 `update` 是例外）。别把 `$` 或它的命名空间赋给变量、解构，或用计算出来的名字去索引，`const ui = $.ui` 会报 `$.ui is used as a value`。
- `on` 的事件名写成字符串字面量，如 `'tool.call'`。用变量或循环遍历一组名字会报 `the event name passed to on() is not a string literal`。
- `register` 里不要再声明一个叫 `on` 的变量或参数，否则报 `"on" is declared again (shadowed)`。
- 只从插件目录内的文件 import，用相对路径；唯一允许的裸 import 是 `claude-code`，用来取类型和几个辅助函数。
- import 声明写在文件顶部，如 `import { name } from './file.js'`；动态 `import()` 会报 `a dynamic import(); a hooks module imports its own files with an import declaration`。
- 每个文件都写成 ES module，用 `import` 而不是 `require`。

## 让 Claude 替你写一个

在交互会话里用自己的话描述，比如「做一个 mod，在 prompt 上方显示当前 git 分支」，Claude 依据内置的 Skill `plugin-authoring` 来写，文件放在 `~/.claude/dev-mods/<会话 ID>/<mod 名>/`。`default` 和 `acceptEdits` 模式下每个文件都要你批准，第一个文件存盘时还会问要不要开热重载：选 **Turn them on**，本轮结束时加载，之后文件一变就在所在轮结束时重载。`auto` 和 `bypassPermissions` 下它可以不问你就启用热重载。

三个坑。transcript 里出现以 mod 名开头、说改动没加载上的一行时，**把它贴进下一条消息**，否则 Claude 看不到。Claude 写的 mod 只在写出它的会话里加载，mods 目录超过 `cleanupPeriodDays` 会被删，想留住就拷出来用 `--plugin-dir` 加载，或加进 marketplace（见 [Plugins](./11-Plugins.md)）。加载不了通常是没人能批准（`dontAsk` 模式）、工作区未受信，或 mods 被关（`--safe-mode`、`--bare`、`disableAllHooks`）。

**这个流程为什么处处要你点头**。mods 目录是受保护路径，所以 `default` 和 `acceptEdits` 模式下 Claude 每建一个文件都得你批准。热重载那个问题有两个答案：选 **Turn them on**，本次会话一直有效，恢复会话后也算；选 **Not now**，文件留在原地，这个会话下次启动时才加载，想让它永远不加载，删掉它的目录。想让 Claude 先问过你再加载，就在请求这个会话的第一个 mod 之前切到 `default` 或 `acceptEdits`。加载之后运行 `/plugin`，按 Tab 切到 **Installed** tab，mod 列在那里，也可以在那里关掉。

恢复会话时注意：交互式恢复或 `claude -p` 恢复，mods 目录里已有的 mod 可以不问你就加载，不想让它加载，同样删目录。热重载的问题三次没选答案就结束（比如设了 `askUserQuestionTimeout`，时间到了你还没答），之后不再问，热重载保持关闭；你自己关掉的问题不计入三次。这时要让 mod 跑起来，把它的目录拷出 mods 文件夹，用 `claude --plugin-dir ~/mods/git-branch` 启动一个新会话。

`plugin-authoring` 这个 skill 可以在你请求 mod 时由 Claude 自己加载，也可以在提示符下运行 `/plugin-authoring` 手动加载。改一个已有的 mod，同样用 `--plugin-dir` 指向它的目录启动，比如让它「add a /tally-reset command to this mod that sets the tally back to zero」：Claude 改 hooks module，跑 `claude plugin validate`，修掉它报的问题。`--plugin-dir` 加载的目录也是受保护路径，所以 `default` 和 `acceptEdits` 模式下每一处改动都要你批准。

**Claude Code 顺手写下的类型声明**。用 `--plugin-dir` 在交互会话里加载一个 mod，或者加载 Claude 替你写的 mod 时，Claude Code 会往这个 mod 的 `.claude-plugin/types/` 目录里写 TypeScript 声明文件，描述你这个版本里确切的事件、mods API 方法和元素，编辑器据此补全和做类型检查：

| 路径 | 声明什么 |
| :- | :- |
| `claude-code/index.d.ts` | 每个事件及其输入和结果，每个 mods API 命名空间和方法，每个 surface 能画的元素 |
| `claude-code-tools/index.d.ts` | 内置工具的输入和结果，判断 `e.tool === 'Bash'` 之后就能收窄 `e` 的类型 |
| `claude-code-mcp/index.d.ts` | 上次在 mod 里保存文件时连着的 MCP 工具的输入 |
| 以插件名命名的目录里的 `index.d.ts` | 那个插件给 mods API 加的东西；`plugin.json` 的 `dependencies` 里列了几个插件，就有几个这样的目录 |
| `tsconfig.json` | 适合 hooks module 的编译选项 |

mod 自己没有 `tsconfig.json` 时，Claude Code 会在它的根目录加一份继承生成文件的配置，编辑器和 `tsc -p ./first-mod` 不用再设置就能做类型检查。事件和方法会随版本变化，两边对不上时信这些文件，别信任何文档页。`claude-code/index.d.ts` 是你这个版本最全的参考，每个 mods API 方法都带注释和示例，查什么就在文件里搜它的名字，比如 `'tool.call'`。

## 手写一个最小 mod

官方教程的 `first-mod` 数 Claude 调了几次工具、把次数显示在 spinner 旁边、加一个 `/tally` 命令把次数打出来。「监听事件 + 加一个命令」两样都占了。

清单 `first-mod/.claude-plugin/plugin.json`，没有特殊字段：

```json
{
  "name": "first-mod",
  "version": "0.1.0",
  "description": "Counts Claude's tool calls, shows the count beside the spinner, and adds a /tally command",
  "author": { "name": "Your Name" }
}
```

`first-mod/hooks/hooks.json`。`modules` 给出代码文件的路径（相对本文件），**有它，这个插件才是 mod**：

```json
{
  "description": "The first-mod hooks module",
  "modules": ["./register.js"]
}
```

`first-mod/hooks/register.js`：

```javascript
// 计数，下面几个 hook 共享
let calls = 0

// mod 加载时，Claude Code 调用它一次
export function register(on) {
  // 会话启动时运行，早于第一条 prompt；重载后再跑一次
  on('session.start', async ($, e, next) => {
    await $.command.register({ name: 'tally', description: 'Show how many tool calls Claude has made' })
    return next(e)
  })

  // Claude 每次即将使用工具时运行
  on('tool.call', async ($, e, next) => {
    calls += 1
    // 请 Claude Code 重画界面，好显示新的计数
    $.ui.invalidate('ui.render')
    return next(e)
  })

  // 你输入 /tally 时运行；matcher 把它限定在这一个命令上
  on('command.run', { command: 'tally' }, async () => {
    return { text: 'Claude has made ' + calls + ' tool calls since this mod loaded' }
  })

  // Claude Code 每次画 spinner 时运行
  on('ui.render', { component: 'Spinner' }, async ($, e, next) => {
    // 保留原 spinner，在它的词后面加上计数
    return next({ ...e, props: { ...e.props, suffix: ' · tool calls: ' + calls + '…' } })
  })
}
```

四个 hook 里，`session.start` 负责注册（Claude Code 会等它跑完才接第一条 prompt），`command.run` 不调 `next`、直接返回 `{ text }` 就是应答。

启动并验证：

```bash
claude plugin validate ./first-mod
claude --plugin-dir ./first-mod
```

让 Claude 干点活，spinner 旁边会出现 `tool calls: N`；输入 `/tally` 打印计数。

把这一步走细一点。先建目录 `mkdir -p first-mod/.claude-plugin first-mod/hooks`，存好上面三个文件，再按顺序做：

1. 运行 `claude plugin validate ./first-mod`，过了再往下。
2. 运行 `claude --plugin-dir ./first-mod`。这个参数只为这一次会话加载一个插件目录，不算安装。
3. 让 Claude 做一件要调几次工具的事，比如 `list the files here and read the README`。Claude 干活时 spinner 的词后面跟着一个往上涨的计数，如 `Thinking · tool calls: 2…`。
4. Claude 干完后输入 `/tally` 回车。transcript 里是 `first-mod: Claude has made 2 tool calls since this mod loaded`，数字是你的，插件名被放在命令输出的文字前面。不开交互会话也能查这一条：`claude -p "/tally" --plugin-dir ./first-mod`，输出 `first-mod: Claude has made 0 tool calls since this mod loaded`。`/tally` 不在命令列表里，说明模块没加载。
5. 会话别关。把 `ui.render` hook 里的 `' · tool calls: '` 改成 `' · tools used: '` 并保存。transcript 里出现一行说 `first-mod` 重载了并列出它的 hook，下一个 spinner 就用新文字，如 `Thinking · tools used: 1…`。

**这个例子在讲什么**。每个传给 `on` 的函数都是 hook，Claude Code 给它们同样的三个参数：mods API `$`、事件 `e`（纯数据，如一次工具调用的名字和参数）、下一个处理器 `next`（把事件交给其它 mod，再交给 Claude Code 自己的行为，返回结果）。四个 hook 把三种处理方式各用了一遍：`session.start` 注册命令、`tool.call` 计数并请求重绘，都返回 `next(e)`，是观察；`command.run` 返回自己的结果、从不调 `next`，是应答，`on` 的第二个参数 `{ command: 'tally' }` 是 matcher；`ui.render` 把 `e` 的副本改了 `suffix` 再交给 `next`，是改写。

第 5 步里藏着一个后面会反复碰到的事实：`--plugin-dir` 加载的目录有文件变化，Claude Code 就热重载 hooks module，每次重载都重新跑一遍 `register`，所以模块顶层的 `calls` 回到 `0`，`/tally` 从头数。想跨重载保住一个值，用本章「在界面里画东西」一节的 `$.state` 或 `$.store`。

## hooks module 的构成与 hook 的签名

| 文件 | 必需 | 内容 |
| :- | :- | :- |
| `.claude-plugin/plugin.json` | 是 | 插件清单，mod 没有额外的必填字段 |
| `hooks/hooks.json` | 是 | `modules`：一个相对本文件的路径，如 `"modules": ["./register.js"]`；也能同时放 settings hook |
| hooks module，如 `hooks/register.js` | 是 | 入口，导出 `register(on, options)`。后缀可以是 `.js`、`.mjs`、`.cjs`、`.jsx`、`.ts`、`.mts`、`.cts`、`.tsx`，必须是 ES module |
| `types/index.d.ts` | 用到 `$.state` 或给 mods API 加命名空间时必需 | 声明 `PluginState` 的值和新增的命名空间。想在清单里省掉 `types`，需要 v2.1.299+ |
| 以 `.test.ts` 或 `.test.tsx` 结尾的文件 | 否 | `claude plugin test` 跑的测试 |

`options` 是清单里 `userConfig` 各字段的值，默认值已填好。`on` 的完整形式是 `on(事件名, matcher, hook)`，matcher 可选；它返回的注册对象只有一个方法 `.catch(handler)`，用来设错误处理器。

| 参数 | 是什么 |
| :- | :- |
| `$` | mods API。调用时命名空间写全：`$.fs.read('notes.md')` |
| `e` | 事件的输入，深度冻结的纯数据。要改，就把副本传给 `next` |
| `next(e)` | 下一个处理器，写法同中间件：先跑后面的 hook，再跑 Claude Code 自己的行为，返回值是事件的结果 |

| `next` 上的成员 | 含义 |
| :- | :- |
| `signal` | `AbortSignal`，事件被放弃时触发 |
| `origin` | 谁发的事件，`{ plugin, tier }`。Claude Code 自己是 `{ plugin: 'engine', tier: 'core' }`；mod 的 `tier` 是它的优先级组：`prepend`、`user`、`append`、`builtin` |
| `to(e, tier)` | 跳到更靠后的 `append`、`builtin` 或 `core` 层。只有处在 `prependPlugins` 或 `appendPlugins` 里的 mod 能调 |
| `error`、`called` | 仅 `.catch` 处理器里可用。`error.kind` 是 `throw` 或 `timeout`，`error.message` 是错误文本；`called` 表示 hook 之前调过 `next` |

完整的参考是 Claude Code 仓库里给 mods 的 TypeScript 声明（`mods/types/claude-code.d.ts`）。GitHub 上那份可能比你装的版本旧，不一致时以 Claude Code 为**你这个版本**生成的那份为准（见官方 create 页的 Get the types for your build 一节）。

## 事件处理：观察、改写、应答

```javascript
// 观察：先让工具跑完，拿到结果再做自己的事，结果原样交回
on('tool.call', async ($, e, next) => {
  const result = await next(e)
  $.ui.log(e.tool + ' finished')
  return result
})

// 改写：传下去一个只改了文本的事件副本
on('prompt.submit', async ($, e, next) => {
  return next({ ...e, text: e.text.trim() })
})

// 应答：没有调 next，命令永远不会运行
on('tool.call', { tool: 'Bash' }, async () => {
  return { deny: 'Bash is turned off in this project. Use the file tools.' }
})
```

`$.ui.log` 在 transcript 里加一行灰字，Claude 不读。事件是深度冻结的，要改就传副本；结果也能改，`await next(e)` 之后返回替换了字段的副本。应答时 Claude 把 `deny` 的文字当作工具结果读进去，所以写成它能照做的指令。每个事件有自己的结果形状，以参考页为准。

**matcher** 是 `on` 的第二个参数，对象的每个字段都匹配才运行，值可以是单个值、数组或正则。比如 `{ tool: 'Bash' }` 只接 Bash 调用，`{ tool: ['Edit', 'Write'] }` 接两种，`{ tool: /^mcp__github__/ }` 接某个 MCP server 的所有工具。

事件名可以是通配符：`'classic.*'` 匹配所有 settings hook 事件，`'*'` 匹配除遥测事件外的大部分事件。同一个事件、同一个 matcher 只能注册一次，否则模块加载失败，报 `on("session.start") is registered twice without a matcher`。

一次工具调用大致经过 `tool.call` → `PreToolUse`（settings hook）→ `tool.check` → `tool.run`：

| 事件 | 触发时机 | hook 能返回 |
| :- | :- | :- |
| `tool.call` | 工具即将运行，含 subagent 的调用和 MCP 工具 | `next(e)`、`{ deny: reason }`、`{ result }` |
| `tool.check` | 判定调用能否运行 | `next(e)`，或 `{ decision }`，`decision` 取 `allow`、`ask`、`deny`，可带 `reason` |
| `tool.judge` | auto 模式即将交给分类器。v2.1.326+ | `next(e)` 或 `{ decision }` |
| `tool.run` | 已放行的调用即将执行。v2.1.326+ | 同 `tool.call` |
| `tool.describe` | 工具描述第一次发给 Claude 时 | `{ description }`，可带 `isDeferred` 或 `breakPromptCache: true` |

`tool.call` 里 `e.tool` 是工具名，参数是 `e` 的字段（Bash 是 `e.command`）；调了 `next(e)`，Claude Code 才去做权限检查、跑工具。`tool.check` 上有三个字段：`e.agentId`（调用来自 subagent 或进程内 teammate 时有值）、`e.ceiling`（组织设成 `ask` 的 connector 工具为 `ask`）、`e.isReadOnly`（工具自报只读时为 `true`，否则**字段不存在**，别只凭它放行）。前两个要 v2.1.290+，第三个要 v2.1.304+。

拦强推：

```javascript
on('tool.call', { tool: 'Bash' }, async ($, e, next) => {
  if (/git push .*--force/.test(e.command)) {
    return { deny: 'Force pushes are not allowed in this repository. Push to a new branch instead.' }
  }
  return next(e)
})
```

hook 没调 `next`，命令不跑，权限提示也不弹。但 hook 抛错或超时时 Claude Code 会跳过它，命令照常往下走，所以拦截类的 hook 要加 `.catch` 处理器。

围绕 `next` 还有四种玩法：把改过的参数传给 `next` 是改调用；结果带 `isError` 时再调一次 `next(e)` 是重试；不调 `next` 而返回带 `result` 的对象，是替它应答，工具不跑，Claude 对这件事的全部认知就是你返回的内容；`await next(e)` 之后返回 `{ deny: reason }` 是扣住结果，工具已经跑过，**做过的事不会撤销**。

**拿主意的地方是 `tool.check`**。`tool.call` 管调用发不发生，替 Claude Code 决定「这次能不能跑」的地方是 `tool.check`，它在 `tool.call` 和 `PreToolUse` hook 之后、权限提示、auto 模式的分类器和 `PermissionRequest` hook 之前触发。两种写法的分工官方给得很清楚：针对一条固定的命令或路径，用权限规则，如 `Bash(npm test)`，不用写代码；取决于当时的事实——当前在哪个 Git 分支、另一个 hook 记下的值——才处理 `tool.check`。这个 hook 在 `main` 分支上拒绝 `git push`：

```javascript
on('tool.check', { tool: 'Bash' }, async ($, e, next) => {
  // Claude Code 自己的判定
  const decided = await next(e)
  if (!e.input.command.includes('git push')) return decided
  const branch = await $.process.run(['git', 'branch', '--show-current'])
  if (branch.stdout.trim() !== 'main') return decided
  return { decision: 'deny', reason: 'Push from a branch other than main' }
})
```

读法：`e.input` 是工具的参数（Bash 是 `command`）；`await next(e)` 拿到的是 Claude Code 自己的判定，`decision` 取 `allow`、`ask` 或 `deny`，它跑的时候不弹权限提示；想自己拿主意就返回 `{ decision: 'allow' }` 或 `{ decision: 'deny', reason }`。所以它在 `main` 上返回 `deny`，哪怕有规则允许 `git push`；在别的分支上、对别的命令，调用拿到的是没有这个 mod 时会得到的判定。hook 匹配的是命令文本，把它当成给 Claude 的提醒就好；真要拦住所有人往 `main` 推，去 Git 托管端保护分支。plan 模式下，对不是只读的调用（比如改文件），hook 只能收紧 `next(e)` 返回的判定，不能放宽。

`tool.check` 上还有个容易用错的字段 `e.isReadOnly`。Read、Grep、Glob、WebSearch 每次调用都自报只读；Bash 的命令通过 Claude Code 内置的只读命令检查时自报只读；MCP 工具要 server 把工具的 `readOnlyHint` 注解设成 `true`。但它是工具自己的说法，别只凭它放行：WebFetch 和 Agent 的调用也自报只读，而前者会请求一个 URL，后者会起一个 subagent 去跑它自己的工具。官方示例对每个不自报只读、也没被拒绝的 `mcp__github__` 调用返回 `ask`：

```javascript
on('tool.check', { tool: /^mcp__github__/ }, async ($, e, next) => {
  const decided = await next(e)
  // 只读的调用和已被拒绝的调用原样放行
  if (e.isReadOnly || decided.decision === 'deny') return decided
  return { decision: 'ask', reason: 'This tool can change the GitHub repository' }
})
```

想只处理只读调用，把 `isReadOnly: true` 加进 matcher，如 `on('tool.check', { tool: 'Bash', isReadOnly: true }, hook)`；想处理非只读的调用，像上面这样在 hook 体内判断，matcher 里写 `isReadOnly: false` 的话 hook 永远不会运行。

auto 模式下还有一条和改写参数有关的拒绝理由：`a hook changed this call's input after the model wrote it`。意思是 hook 在服务端分类器审完这次调用之后又改了它的输入，那份审查覆盖不到将要运行的东西；hook 可能来自 mod 的 `tool.call`、`turn.step`，也可能是 `PreToolUse` settings hook，消息不说是哪一个。这时 Claude 会按记录再发一次调用；如果又被拒绝，说明 hook 每次都改输入，关掉那个 mod 或 hook，或者离开 auto 模式、自己批准这次调用。给工具调用改参数的 mod 要知道这一点。

组织托管设置里的 hook 排在所有 mod 的 `tool.call` hook 前面，它拦下的调用不再经过任何 mod。

这句话背后是一条链路。同一个事件上的 hook 组成一条中间件链：每个 mod 的 `next` 调下一个 mod 的 hook，最后一个 `next` 到达 Claude Code 自己的行为。排第一的 mod 在最外层：它先于别人看到事件、晚于别人看到结果，由它决定后面的 mod 跑不跑；后面的 mod 拦不住前面的 mod 看到一个事件。链路的顺序按 mod 的来路定：

1. 内置 guard `sec-default@builtin`（`/plugin` 里显示为 `cc-plugin-sec-default`）、组织列在 `prependPlugins` 里的 mod，以及其它算作组织自己的、不在 `appendPlugins` 里的 mod。
2. 你自己装的 mod。
3. 组织列在 `appendPlugins` 里的 mod。
4. 其它内置的 mod。

你自己装的 mod 之间，一个 mod 排在它清单里 `dependencies` 下列出的 mod 前面；同一个模块里，hook 按 `register` 调 `on` 的顺序跑。settings 文件里的 `PreToolUse` hook 也在链路的固定位置上：托管设置的排在第一个 mod 的 `tool.call` hook 之前；其它设置文件和插件 `hooks/hooks.json` 里的，在最后一个 mod 调完 `next` 之后跑，属于 Claude Code 自己的行为。所以不调 `next` 就应答 `tool.call` 的 mod 会把它们挡掉，调了 `next` 的 mod 能在返回的结果里看到它们的决定。

**让拦截类的 hook 失败时也拦**。hook 抛错、超时或返回的形状不对，又没配 `.catch` 处理器时，接下来发生什么看它失败在哪一刻：在调 `next` 之前失败，Claude Code 跳过它，让下一个处理器顶上；在 `next` 已经返回之后失败，那个结果算数，没有东西会再跑一遍。对放行类的 hook 这没问题，对拦截类的就是漏洞。`on` 返回的注册对象上有 `.catch(handler)`，下面的 `guard` 是你的 hook 函数，处理器靠 `next.called` 判断 `guard` 失败前调没调过 `next`：

```javascript
// on 返回一个注册对象，.catch 给这一个 hook 挂上处理器
on('tool.call', { tool: 'Bash' }, guard).catch(async ($, e, next) => {
  // guard 已经调过 next，就返回它拿到的结果
  if (next.called) return next(e)
  // next.error.kind 说明处理器为什么被调用，如 'throw' 或 'timeout'
  return { deny: 'The command guard failed, so this command was not run: ' + next.error.kind }
})
```

`guard` 在一次 Bash 调用上抛错或超时时，Claude Code 用同一个事件调处理器：`guard` 没调过 `next`，命令不跑，Claude 读到的 `deny` 文字末尾带失败类型；`guard` 调过 `next`，处理器里的 `next(e)` 直接得到 `guard` 那次调用产生的结果，命令不会再跑一遍。处理器自己的时间上限更短（1 秒），它自己也抛错或超时的话，Claude Code 像没有处理器一样跳过这个 hook，`guard` 没调过 `next` 时命令照常往下走。同样的写法适用于 `prompt.submit` 和 `config.set` 上的 guard，`next.called` 为假时返回该事件的拒绝形状：`{ drop: 'the reason' }` 和 `{ deny: 'the reason' }`。`tool.check` 和 `plugin.register` 上，`next` 返回之后再给的拒绝依然有效，不用判断 `next.called`，直接返回 `{ decision: 'deny', reason: 'the reason' }` 和 `{ refuse: 'the reason' }`。

要把调用扣住等你拍板，就在 hook 里 `await $.ui.ask`。`tool.call` hook 可以在调 `next` 或返回之前先 `await`，这次工具调用就一直挂着。`$.ui.ask` 在 Claude 向你提问用的那个对话框里显示你的问题，下面是带编号的选项，返回用户选中的标签；在你的选项之后，对话框还会加一行用来输入别的答案，和一个 **Chat about this** 行。官方示例用它拦危险的 Bash 命令：

```javascript
const RISKY = /\brm\s+-rf?\b|\bgit\s+reset\s+--hard\b|\bgit\s+push\b.*--force/

export function register(on) {
  on('tool.call', { tool: 'Bash' }, async ($, e, next) => {
    // 其它命令直接放行，不问
    if (!RISKY.test(e.command)) return next(e)
    // 从安全的答案起步，没人回答就等于拒绝这条命令
    let answer = 'Refuse'
    try {
      // 工具调用在这里等，直到用户选中两个标签之一
      answer = await $.ui.ask('Run this command? ' + e.command, ['Run it', 'Refuse'])
    } catch {
      // 用户关掉了问题，或者这是一次没人可问的 claude -p 运行
    }
    if (answer !== 'Run it') {
      // 不调 next 就返回，命令不会运行
      return { deny: 'The user declined this command. Ask before trying a different approach.' }
    }
    return next(e)
  })
}
```

Claude 要跑 `rm -rf build` 这样的命令时，问题连同命令一起出现，命令等答案：

- 用户选 **Run it**：hook 调 `next(e)`，之后常规的权限检查照常进行，`$.ui.ask` 不替你放行权限。
- 用户选 **Refuse**：命令不跑，Claude 读到 `deny` 的文字。
- 用户自己输入了一段答案：`$.ui.ask` 返回输入的文字，hook 拿它和 `Run it` 比较，所以输入任何别的文字都是拒绝。
- 没人回答：用户关掉问题或选了 **Chat about this**，以及 `claude -p` 运行里，`$.ui.ask` 会 reject，`catch` 块让答案留在 `Refuse`。

这段代码有三处值得照抄的写法。等待要放在 `$.ui.ask` 里，因为这段时间不计入 hook 的时间上限；你自己 `await` 一个 promise 的时间是算的。Claude Code 会跳过超时的 hook，被扣住的命令就会跑，所以想让它失败时也拒绝，还得在 `on` 返回的注册对象上链一个 `.catch` 处理器，它和 hook 内部的 `catch` 块是两回事，写法见下文。`RISKY` 只匹配 `rm -r`、`rm -rf`、`git reset --hard` 和带 `--force` 的 `git push`，漏掉 `git push -f` 这类写法，拿它当防线前先补全。要钩别的 mod 画的界面，matcher 里加 `plugin`，如 `{ plugin: 'other-mod' }`；`{ plugin: '*' }` 需要 v2.1.323+，在那之前不带 `plugin` 的 hook 才对所有 mod 运行。

**prompt 和 turn 上的事件**。`prompt.submit` hook 在 turn 开始前看到每一条 prompt，`e.text` 是你输入的文字。三种返回对应三件事：改写用 `next({ ...e, text: newText })`，transcript 和你的 prompt 历史里显示的是新文字；只在 prompt 后面加一段给 Claude 读的文字，用 `next({ ...e, context: [...(e.context ?? []), extraText] })`；不让它发出去，返回 `{ drop: 'the reason' }`，文字回到你的输入框，你看到 `Prompt dropped by a hook:` 和你的理由，所以理由是写给用户看的。官方示例在 prompt 提到 pull request 时给 Claude 补上当前分支：

```javascript
on('prompt.submit', async ($, e, next) => {
  // 没提到 pull request 的 prompt 原样放行
  if (!/\bPR\b|pull request/i.test(e.text)) return next(e)
  const git = await $.process.run(['git', 'branch', '--show-current'])
  // 不在 git 仓库里时命令失败，也就没有分支可加
  if (git.exitCode !== 0) return next(e)
  // 保留之前的 hook 加的 context，再给 Claude 加一行
  return next({ ...e, context: [...(e.context ?? []), 'Current branch: ' + git.stdout.trim()] })
})
```

你发 `open a PR for this change`，自己的消息在 transcript 里看起来没变，Claude 在它后面多读到一行 `Current branch: feature/auth`；没提 pull request 的 prompt 不变，`git` 也不跑。两条边界：`next(e)` 已经放行之后再返回 `drop`，turn 照样跑，hook 自己失败，消息里带 `a drop after its next() was answered`；hook 抛错或超时，Claude Code 跳过它并把 prompt 发出去，想让它失败时也不发，加 `.catch` 处理器。

一个 turn 是 Claude 回答一条 prompt 做的全部事情，三个事件把它从头跟到尾，包括其中的每一次模型请求：

| 事件 | 何时触发 | hook 能做什么 |
| :- | :- | :- |
| `turn.start` | turn 开始 | 观察。`e.turnId` 在另外两个事件里标识这个 turn |
| `turn.step` | Claude Code 即将向模型发一次请求，带工具调用的 turn 有好几次。subagent 的请求带 `e.agentId` | 读每次请求的 token 用量，用 `next({ ...e, model })` 把它发给另一个模型，或不调模型直接应答 |
| `turn.complete` | turn 结束，包括被用户打断的 turn（`e.isAborted` 为 `true`）。`e.answer` 是 Claude 的最终文字，`e.durationMs` 是耗时，`e.usage` 是这个 turn 的 token 合计 | 观察，或返回带 `text` 的对象，如 `{ text: 'Done in 12 seconds' }`，在回答下面显示一行 |

`turn.step` 要写成 async generator，因为这个事件是流式的，`yield* next(e)` 边到边转发响应，求值结果为完成后的结果。下面的 hook 记录 Claude API 每次请求有多少 token 来自 prompt cache：

```javascript
// function* 让 hook 成为 generator，可以一段一段往下传
on('turn.step', async function* ($, e, next) {
  // 发请求，边到边转发，留下完成后的结果
  const result = yield* next(e)
  // 没有报告 token 数的结果跳过
  if (result.usage) {
    $.ui.log('cache read ' + result.usage.cache_read_input_tokens + ' · wrote ' + result.usage.cache_creation_input_tokens)
  }
  // 原样返回结果，turn 照常继续
  return result
})
```

`result.usage` 是 Claude API 为一次请求报告的 token 数：`input_tokens`、`output_tokens`、`cache_read_input_tokens`、`cache_creation_input_tokens`，外加回答请求的 `model`。这个 hook 对 subagent 的请求也会跑，只要主对话的就判断 `e.agentId`。API 在请求期间自己跑的工具调用（比如调 advisor tool）记在 `result.serverToolUses` 里，Claude Code 不执行它们，所以不会为它们触发 `tool.call` 或 `tool.check`，该字段要 v2.1.290 或更新。要把某一次请求发给别的模型，写 `yield* next({ ...e, model: 'haiku' })`；`model` 是 `haiku` 这样的别名而请求报模型错误时，升到 v2.1.309 或更新，或写完整的模型 id，之前的版本会把别名原样发出去。

**settings hook 的事件在这里也有**。设置文件里配置的每个 hook 事件（`Stop`、`SessionEnd`、`PostToolUse` 等）同时是名为 `classic.` 加事件名的事件，如 `classic.Stop`，`e` 是 settings hook 从 stdin 读到的 JSON，含 `transcript_path`：

```javascript
on('classic.Stop', async ($, e, next) => {
  // e 的字段和设置文件里的 Stop hook 从 stdin 读到的一样
  $.ui.log('Transcript saved at ' + e.transcript_path)
  // 把事件传下去，设置文件里的 Stop hook 照常运行
  return next(e)
})
```

每次 Claude 答完，transcript 里一行灰字给出 transcript 文件的路径。hook 返回 `next(e)`，所以它只是观察，不改变 turn 怎么结束。内置 guard 加载的地方，你装的 mod 里挂在这些事件上的 hook 不跑。

其余事件按关注点分组，下面几张表来自官方参考页。

Claude 读到的文字：

| 事件 | 触发时机 | hook 能返回 |
| :- | :- | :- |
| `prompt.fill`、`prompt.suggest` | 文字即将作为草稿或灰色的建议进入输入框 | `next(e)`，带改过的文字 |
| `prompt.edit` | 用户编辑输入框 | `next(e)` |
| `prompt.autocomplete` | 用户在输入框里打字，光标处一个词刚结束，`e.token` 是那个词。Claude Code 不等这个 hook，自己的自动补全行先出来 | `{ suggestions }`，一组 `{ text, label, description }` 行，显示在 Claude Code 自己的行下面；选中一行就把它的 `text` 写到那个词上 |
| `prompt.compose` | Claude Code 渲染系统提示 | `{ sections }`，按发送顺序排列的 `{ id, text, scope }` |
| `prompt.section` | 系统提示的每个命名 section 一次，`e.name` 是它在 `prompt.compose` 里的 `id` | `{ text }`，或 `{ text: null }` 省略这个 section；加 `breakPromptCache: true` 让改过的 section 下一轮生效 |
| `prompt.context` | 每个对话一次，针对随第一条消息发送的上下文 | `{ blocks }` |
| `prompt.attachment` | Claude Code 自己给 Claude 加一条消息，如提醒。`e.type` 是种类，类型声明里列到的种类还带 `e.detail`，存着写这段文字所依据的事实 | `{ text }`，或 `{ text: null }` 省略它 |
| `prompt.mention` | Claude Code 即将读取 prompt 里 @ 到的文件。v2.1.290+ | `next({ ...e, path })` 改读另一个文件，或 `{ deny: reason }` |
| `skill.prompt` | 一个 skill 的文字被展开给 Claude | `{ text }` |
| `attribution.text` | Claude Code 组装 commit 或 pull request 的 attribution 文字 | `{ text }` |

在跑着的对话里改一个 section 或一段工具描述，先调 `$.ui.invalidate('prompt.section')` 或 `$.ui.invalidate('tool.describe')` 让你的 hook 再跑一遍，返回时带 `breakPromptCache: true`。不带这个字段，Claude 继续读随对话保存的旧文字，直到新开对话或压缩；带了，新文字下一轮到达，prompt cache 从头再来，那一轮更慢也更贵。字段要 v2.1.321 或更新。

命令与配置：

| 事件 | 触发时机 | hook 能返回 |
| :- | :- | :- |
| `command.describe` | 每条命令一次，用于命令列表 | `{ description, argumentHint, isHidden }` |
| `config.set` | `/config` 的一行即将改变 | `next({ ...e, value })` 或 `{ deny: reason }` |
| `config.describe` | `/config` 的每一行一次 | `{ label, description, isHidden }` |
| `settings.read` | mod 调 `$.settings.read`，或 Claude Code 合并会话的设置。Claude Code 自己读、以及 `e.layers` 字段，要 v2.1.304+ | `next(e)`、`{ value }` 或 `{ deny: reason }` |

会话：

| 事件 | 触发时机 | hook 能返回 |
| :- | :- | :- |
| `session.start` | 每个已加载的 mod 一次，在第一条 prompt 之前，mod 重载后再来一次。`/clear`、`/resume`、`/branch` 之后不触发 | `next(e)` |
| `session.end` | 会话结束，或运行了 `/clear`、`/resume`、`/branch`。`e.reason` 取 `clear`、`resume`、`logout`、`prompt_input_exit` 或 `other`，`/branch` 报的是 `resume` | `next(e)` |
| `session.compact` | 对话即将被压缩 | `{ skip: reason }` |
| `session.receive`、`session.send` | 消息从另一个 agent 或会话到达，或即将发往它 | `receive` 返回 `{ consumed: reason }`，`send` 返回 `{ isDelivered: false, reason }` |
| `session.append` | 对话保留的每一行（prompt、回复块、工具结果、通知）存下来之前一次 | `next({ ...e, message })`，改了 `message.content`，用来改写这一行的文字块或其中 `tool_result` 块的 `content` |
| `session.attach`、`session.detach` | 另一个 app 连接到会话或断开 | `next(e)` |
| `session.measure` | 每个 turn 之后，以及套餐限额的已用百分比变化时 | `next(e)` |
| `session.stop` | 用户停掉 Claude，比如 turn 进行中按 Esc。v2.1.326+ | `next(e)` |

Subagent：

| 事件 | 触发时机 | hook 能返回 |
| :- | :- | :- |
| `agent.offer` | 一种 subagent 类型被提供给 Claude | `{ isOffered: false }` 把它藏起来 |
| `agent.spawn` | subagent 或 agent team 的 teammate 即将启动，或一个已结束、已停止的 subagent 即将再跑。teammate 带 `e.isTeammate` 为 `true`；续跑带 `e.resume` | `next({ ...e, model })` 给即将启动的那个选模型，或 `{ deny: reason }` |

数 subagent 的 hook 要跳过带 `e.resume` 的事件，续跑的不重复计数。续跑事件要 v2.1.299 或更新；更早的版本里 subagent 续跑时 `agent.spawn` hook 不跑，想拒绝唤起它的 `SendMessage` 调用，在 `tool.call` hook 里匹配那个工具。

界面（这几个事件只列触发时机）：

| 事件 | 触发时机 |
| :- | :- |
| `ui.resolve` | mod 加载时，每个 app、每个 render site、每个 mod 一次。结果是 `$.ui.resolve(e)` 读的元素表 |
| `ui.press`、`ui.input`、`ui.select` | mod 画的 `Button`、`Input` 或 `Select` 被使用 |
| `ui.focus`、`ui.scroll` | pane 或 band 里获得焦点的控件、滚动位置即将变化 |
| `ui.close` | 一个 pane 即将关闭。`e.id` 是这个 pane，`e.origin.kind` 取 `plugin`、`person` 或 `unload` |
| `ui.message` | 一个 `Client` 元素向它的 mod 发数据 |
| `ui.fault` | 你的 mod 画的一个 `Client` 加载、绘制或运行失败。`e.phase` 取 `load`、`render` 或 `run`，`e.reason` 是错误信息。v2.1.289+ |

其它 mod 与遥测：

| 事件 | 触发时机 | hook 能返回 |
| :- | :- | :- |
| `plugin.register` | 一个 hooks module 即将加载，v2.1.326+ 时没有 hooks module 的插件也算。`e.uses` 列出它的事件、mods API 调用、环境变量和状态，和 `claude plugin validate` 打印的一样，每个调用不带 `$.` 前缀 | `{ refuse: reason }`。v2.1.326+ 拒绝后整个插件都进不来；`next({ ...e, provides: { ...e.provides, modules: [] } })` 只挡掉它的 hooks module。更早的版本忽略 `provides`，照常加载模块 |
| `engine.create` | 正在为这个 mod 构建 mods API | 改过的 mods API，用来加一个命名空间。`prepend` 或 `append` 层的 mod 还能扣掉一个 |
| `telemetry.log`、`telemetry.mark` | 一条遥测记录即将写日志，或某功能的一次使用被标记。你装的 mod 里，遥测 hook 必须带 `{ to: 'collector' }` 过滤器，如 `on('telemetry.log', { to: 'collector' }, hook)`；不带的话过不了 `claude plugin validate`。`*` 不匹配这些事件 | `next(e)` 或 `{ deny: reason }` |

最后，每个 mods API 方法本身也是事件，名字就是命名空间加方法，如 `fs.read`、`model.complete`、`ui.open`。挂在它上面的 hook 能返回 `next(e)`、`{ deny: reason }` 或 `{ value }`。其中有些事件也会因 Claude Code 自己的动作触发，拒绝之前先看 `next.origin.plugin` 是不是 `engine`。

## mods API 能力面

事件决定 hook **什么时候**跑，mods API 决定它**能做什么**。方法按命名空间分组，如 `$.ui`、`$.fs`。

**命令**是给人用的：在 `session.start` 里用 `$.command.register({ name, description, argumentHint })` 注册（`first-mod` 已经用过），再用 matcher 限定到这个命令名的 `command.run` hook 处理，`e.args` 是命令名后面的文字，没带参数时是空字符串。官方的 `/standup` 命令带一个可选的天数参数，注册和处理是两段：

```javascript
on('session.start', async ($, e, next) => {
  // 把 /standup 加进命令列表，description 是用户在那里看到的说明
  await $.command.register({ name: 'standup', description: 'Summarize what changed today', argumentHint: '[days]' })
  return next(e)
})

// matcher 把 hook 限定在 /standup 上，别的命令到不了这里
on('command.run', { command: 'standup' }, async ($, e) => {
  // e.args 是命令名后面输入的文字，没带参数时是空字符串
  return { text: 'Summary for the last ' + (e.args || '1') + ' day(s): ...' }
})
```

会话启动后，输入 `/` 看到的列表里有 `/standup` 和它的说明。输入命令再按一下空格，prompt 里显示 `argumentHint`，即 `/standup [days]`。运行 `/standup 3`，第二个 hook 返回 `Summary for the last 3 day(s): ...`，transcript 里这段文字显示在插件名后面。hook 从不调 `next`，因为这条命令除了你写的行为没有别的行为。命令和工具都注册在 `session.start` 里，Claude Code 会等这个 hook 跑完才接第一条 prompt，所以你注册的东西第一轮就可用。

| 字段 | 作用 |
| :- | :- |
| `name` | 命令名。和内置命令重名会抛错，如 `"/focus" refused: it is the built-in /focus`，而抛错的 hook 整个被跳过，所以注册放在 `session.start` 的最后，或包 `try`/`catch` |
| `description` | 输入 `/` 时列表里的说明 |
| `argumentHint` | 参数提示，如 `/standup [days]` |
| `immediate` | 加上 `true`，Claude 正在工作时也能跑 |

`command.run` 返回 `{ text }` 是打印到 transcript 且 Claude 也读得到；`{}` 什么都不打印；`{ text, isTextDisplayOnly: true }` 只给你看，Claude 读不到（v2.1.326+，且不能带 `immediate`）；调 `next` 则交给后面的处理。

**工具**是给 Claude 用的，注册时要给名字、描述和输入的 JSON Schema。Claude 看到的完整名字是 `mcp__<插件名>__<注册名>`。来自名为 `my-mod` 的插件：

```javascript
on('session.start', async ($, e, next) => {
  await $.tool.register({
    name: 'ticket',
    description: 'Look up a ticket by its id and return its title and status',
    inputSchema: { type: 'object', properties: { id: { type: 'string' } }, required: ['id'] },
  })
  return next(e)
})

on('tool.call', { tool: 'mcp__my-mod__ticket' }, async ($, e) => {
  const response = await $.http.fetch('https://tickets.example.com/api/' + encodeURIComponent(e.id))
  return { result: response.ok ? response.text : 'Lookup failed with status ' + response.status }
})
```

工具的参数是 `e` 的字段（这里是 `e.id`），返回 `{ result }`，失败也返回，Claude 才知道查询没成功。注册时加 `isDeferred: false` 让工具提前完整加载，否则它可能被 MCP tool search 延后，Claude 只看得到名字（v2.1.293+）。`$.http.fetch` 的返回值有 `ok`、`text`、`status`。

**调模型**干点小活，比如分类、总结。`$.model.complete` 单独发你的 prompt：用你传的 `model` 和 `system`，只有一条 `prompt` 消息，不带 CLAUDE.md，也没有工具。`$.model.fork({ prompt })` 发的是当前对话加你的 prompt：用会话的模型和系统提示，含项目上下文；它重复的是对话的上一次请求，所以大部分能走 prompt cache。两者都花你的额度。

比如给 `/triage` 后面的文本打标签，`/triage` 按上面的办法注册：

```javascript
on('command.run', { command: 'triage' }, async ($, e) => {
  const r = await $.model.complete({
    model: 'haiku',
    // system prompt 定任务，prompt 带上要打标签的文本
    system: 'Reply with one word: bug, feature, or question.',
    prompt: e.args,
    // 一个词用不了几个 token，调用 15 秒后放弃
    maxTokens: 20,
    timeoutMs: 15000,
  })
  // 只有模型答了 r.text 才存在，所以先看 r.isAnswered
  const label = r.isAnswered ? r.text.trim() : 'unknown'
  return { text: 'Label: ' + label }
})
```

运行 `/triage the export button does nothing`，mod 把这段文字发给模型，打印它的回答，如 `Label: bug`；模型没答，标签就是 `unknown`。传给 `$.model.complete` 的是 `model` 和 `prompt`，`prompt` 成为 user 消息；要给模型指令（角色、输出格式）再传 `system`，它成为 system prompt。

这一步最容易漏：API 失败**不会** reject，只是 `r.isAnswered` 为 `false`，原因在 `r.reason`；只有 Claude Code 根本不肯发的请求才 reject，比如组织封掉的模型。其它选项（如 `effort`）见类型声明。`maxTokens` 默认 1024，最大 64,000 或模型的输出上限。

两个方法的请求里各有什么，官方列了一张对照表：

| 请求里有什么 | `$.model.complete` | `$.model.fork` |
| :- | :- | :- |
| 模型 | 你传的 `model` | 会话的模型 |
| System prompt | 一段简短的 attribution block，然后是你传的 `system`（如果传了） | 会话的 system prompt |
| 消息 | 一条 user 消息，即你的 `prompt` | 到此为止的对话，然后你的 `prompt` 作为一条 user 消息 |
| CLAUDE.md 和其它项目上下文 | 不含 | 含，和对话上一次请求里的一样 |
| 工具 | 没有 | Claude 的工具，但模型调不了 |

fork 重复的是对话的上一次请求，所以只要对话还在缓存里，Claude API 的大部分内容都走 prompt cache。选哪个看你要不要项目上下文：给一段文字分类、总结，用 `complete`，便宜、不带无关内容；要模型接着当前对话往下想一步，用 `fork`。

**`complete` 也能用 prompt cache**。每次调用的开头都是同一段很长的静态内容（指令、参考资料）时，在这段内容的末尾设一个缓存断点，后面的调用就从缓存读，不必按全价重付输入。写法是把 `prompt` 从字符串改成 `{ text }` 块的数组，给静态内容的最后一块加 `cache: true`，Claude Code 发请求时给那一块带上 API 的 `cache_control` 字段；`system` 也接受同样的数组形式。下面这版 `/triage` 在待标注的文本之前先发一大段标注规则，`RULES` 是你自己的字符串：

```javascript
on('command.run', { command: 'triage' }, async ($, e) => {
  const r = await $.model.complete({
    model: 'haiku',
    prompt: [
      // 每次调用都一样，构成缓存的前缀
      { text: RULES, cache: true },
      // 每次调用都变，所以放在断点之后
      { text: e.args },
    ],
  })
  return { text: 'Label: ' + (r.isAnswered ? r.text.trim() : 'unknown') }
})
```

三条限制：缓存条目在最后一次使用后保留五分钟，TTL 取自用户的 Claude Code 设置而不是这次调用，想要一小时，把 `subagentPromptCacheTtl` 设成 `1h`；每个请求最多四个断点，多一个，`r.reason` 里就是 `api-error`；数组形式要 v2.1.292 或更新，更早的版本里 `prompt` 传数组会报以 `takes { model, prompt } (host check)` 结尾的错，`system` 里的数组则被悄悄丢掉。

静态内容放 `prompt` 还是 `system`，官方的建议是：除非你确定请求直连 Claude API，否则放在 `prompt` 的开头。直连（API key 或 Claude 订阅）时两个字段都行；经 Amazon Bedrock、Claude Platform on AWS、Google Cloud 的 Agent Platform、Microsoft Foundry 或 LLM gateway 时用 `prompt`，因为 Claude Code 会在 system prompt 开头放一段 attribution block，`api.anthropic.com` 端点会在缓存前把它去掉，别的端点把它当成 prompt 的一部分，`prompt` 开头不一样时 `system` 里的断点就可能不命中。给别人用的 mod 一律用 `prompt`，因为你决定不了对方的提供商。`system` 在前缀里排在 `prompt` 之前，所以 `prompt` 里的断点连 `system` 一起覆盖，换了 `system` 的调用不命中缓存。

想知道有没有命中，看结果里的 `usage`：`usage.cache_creation_input_tokens` 是这次调用写进缓存的 token 数，`usage.cache_read_input_tokens` 是从缓存读的。第一次调用应该是写，TTL 内的后续调用应该是读。每次都在写、从来不读，要么两次调用的前缀不同，要么间隔超过了 TTL。模型答了但两个字段一直是零，就是什么都没缓存，原因有四种：前缀太短，不到模型的最小长度，API 不缓存也不报错；对该模型设了 `DISABLE_PROMPT_CACHING`，Claude Code 会去掉断点、按不缓存发；gateway 把 `cache_control` 字段去掉了；另一个 mod 改写了文本的开头，这时 Claude Code 不带断点发送。

其余能力一张表：

| 需求 | 入口 | 说明 |
| :- | :- | :- |
| 定时、后台工作 | `$.clock` | 测试里有 `mock.clock(on)` |
| 跨会话保存数据 | `$.store` 的 `get`、`set`、`delete` | 键值存储，会话之间持久 |
| 进程内状态 | `$.state` | 要在 `types/index.d.ts` 里声明 `PluginState` |
| 读环境变量 | `$.env.get` | 测试里有 `mock.env(on, { ... })` |
| 往对话里追加内容、给其它会话发消息、填 prompt | `$.session.append`、`$.session.send`、`$.prompt.fill` | 签名以你版本的类型声明为准 |
| 读文件、访问网络 | `$.fs.read('notes.md')`、`$.http.fetch(url)` | |
| 写一行灰字、弹问题 | `$.ui.log`、`$.ui.ask` | `$.ui.log` 的内容 Claude 不读 |

这张表是索引，下面几段把最常用的几样展开。

**定时与后台工作**。比一次事件活得久的工作（比如每分钟查一次什么）跑在 `session.start` 里起的定时器上，因为 hook 本身只服务一次事件，还有自己的时间上限。`$.clock.every` 和 `$.clock.after` 代替 `setInterval` 和 `setTimeout`，延迟的毫秒数写在前面：`$.clock.after(5000, fn)` 从现在起五秒后调 `fn` 一次。两者都返回一个带 `cancel()` 方法的定时器，`await $.clock.now()` 得到当前时间的毫秒数。这个 hook 每分钟查一次 pull request 的检查结果，显示在 prompt 下面，`summarize` 是你自己的函数，把命令的 JSON 输出变成几个词：

```javascript
on('session.start', async ($, e, next) => {
  // 每 60,000 毫秒调一次这个函数，一分钟之后开始
  $.clock.every(60_000, async () => {
    const status = await $.process.run(['gh', 'pr', 'checks', '--json', 'state'])
    // 用最新的摘要替换 prompt 下面那一行
    $.ui.status('checks: ' + summarize(status.stdout))
  })
  // 不等定时器就返回，会话立刻启动
  return next(e)
})
```

会话照常启动。一分钟后 prompt 下面出现一行，开头是 `⚠` 和 mod 名，后面是 `checks:` 和你的摘要，之后每分钟换一次。定时器的回调跑在任何事件之外，所以它在 turn 之间也在跑，也不会起一个 turn。回调抛错，错误进 debug log，定时器下一个间隔照常再跑。定时器在模块重载后停掉。hook 里有长时间运行的工作，把 `next.signal` 传给它，那是一个 `AbortSignal`，事件被放弃时（比如用户打断）触发。

后台任务想让人看到点什么，有四个入口，各画在不同的地方：

| 调用 | 用户看到什么 |
| :- | :- |
| `$.ui.status(text)` | prompt 下面的一行，直到你改它才变。以 `⚠` 和 mod 名开头，如 `⚠ my-mod: checks: 3 passing` |
| `$.ui.toast(text)` | 带 mod 名的 toast 通知，几秒后消失。全屏渲染下是右上角的一个框，经典渲染器下是 prompt 下面靠右的一行 |
| `$.ui.log(text)` | transcript 里的一行灰字，Claude 不读。以 `●` 和 mod 名开头，如 `● my-mod: build finished` |
| `$.ui.notify(text)` | 来自终端的通知，在 Claude Code 之外，按用户的 `preferredNotifChannel` 设置发送。mod 名是标题，除非你传一个非空的 `{ title }` |

四个里只有 `$.ui.notify` 有返回值。用户的渠道把通知写到了终端上，它得到 `{ isSent: true, channel }`，`channel` 是实际发送的渠道，如 `kitty` 或 `terminal_bell`；`terminal_bell` 渠道只响铃，既不显示你的文字也不显示标题。否则得到 `{ isSent: false, reason }`：

| `reason` | 含义 |
| :- | :- |
| `disabled` | 用户把 `preferredNotifChannel` 设成了 `notifications_disabled` |
| `no-channel` | 设置是 `auto`，而用户的终端没有 Claude Code 能发的通知 |
| `no-surface` | 会话没有终端，如 `-p` 运行、Agent SDK、Desktop app、VS Code 扩展或云会话。会话开始前（mod 正在加载时）的调用，以及 Claude Code 正在退出时的调用，也是这个答案 |
| `refused` | 另一个 mod 挂在 `ui.notify` 上的 hook 替 Claude Code 应答了，没有发送 |

`text` 不是字符串、另一个 mod 的 `ui.notify` hook 返回 `{ deny }`、或写终端失败时，调用是 reject 而不是 resolve。mod 选不了渠道，Claude Code 也不限制 mod 通知的频率，用户的设置是唯一的开关。终端不会汇报通知有没有显示出来，所以 `isSent: true` 的意思是发出去了，不是用户看到了。

后台任务发现了需要 Claude 注意的事，用 `$.prompt.submit({ text })` 提交一条 prompt 来起一个 turn。Claude 读到的文字前面有一句说明是你的 mod 发的；想让它读起来像用户自己说的话，加 `asUser: true`。这个调用等到会话空闲再起新 turn，在那个 turn 开始时才返回，所以别在 Claude 正在干活时运行的处理器里 `await` 它。用户按 Esc 或 **Stop** 停掉一个 turn 之后，在用户的下一次输入之前，起新工作的调用会被拒绝，结果或错误里带 `the session was stopped and nobody has sent input since`，也没有东西替你排队重发。要重试就在 `turn.complete` hook 里自己做。除 `$.prompt.submit` 和 `$.command.run` 外，这套对中断的处理要 v2.1.304 或更新。被拒绝的调用各返回什么：

| 被拒绝的调用 | 结果 |
| :- | :- |
| `$.prompt.submit` | 得到 `{ drop: '<reason>' }`，不入队任何 prompt |
| `$.command.run` | reject，错误信息以 `<reason>` 结尾 |
| `$.agent.spawn` | 得到 `{ deny: '<reason>' }`，不起 subagent |
| `$.session.send` 发给已结束的 subagent | 得到 `{ isDelivered: false, reason: 'Agent "<id>" was not resumed: <reason>.' }`；还在运行的 subagent 照常收到 |
| `$.session.send` 发给 agent team 的 teammate | 得到 `{ isDelivered: false, reason: 'Teammate "<name>" was not messaged: <reason>.' }` |
| `$.tool.call` 调带 `run_in_background: true` 的 Bash、Monitor 或 CronCreate | 得到 `{ deny: '<tool> was not run: it starts background work, a schedule or a goal, and <reason>' }` |

还有一种只在 `claude -p` 里出现的情况：mod 在每个 turn 结束时都提交 prompt，每个 prompt 又起一个 turn，不带 `--max-turns` 或 `--max-budget-usd` 的运行就一直跑到你手动停。给命令加其中一个参数，如 `claude -p "find the TODOs" --max-turns 5`，到了上限，mod 的下一个 prompt 被拒绝而不是起 turn，运行自己结束。mod 的 prompt 从 v2.1.299 起在上限处被拒，subagent 的 turn 从 v2.1.304 起计入 `--max-turns`。

**会话之间收发消息**。`$.session.send({ to, text })` 做的是和 SendMessage 工具同样的投递。`to` 写谁收：你的另一个会话是 `{ sessionId }`；subagent 或 teammate 是 `{ agentId }`，id 来自 `$.agent.list()`；回复发信人，就用那条消息来自的字符串地址。消息入队时调用返回 `{ isDelivered: true }`；什么都没投出去，返回 `{ isDelivered: false, reason }`。`/ping` 命令向你在命令后面输入的会话 id 问一句状态：

```javascript
on('command.run', { command: 'ping' }, async ($, e) => {
  // e.args 是 /ping 后面输入的会话 id
  const sent = await $.session.send({ to: { sessionId: e.args }, text: 'Status? One line.' })
  // 两种结果都会返回，所以看 isDelivered
  if (!sent.isDelivered) $.ui.toast('Not delivered: ' + sent.reason)
  // 空结果在这个会话的 transcript 里什么都不打印
  return {}
})
```

消息入队后，你的会话里什么也不出现，另一个会话的 Claude 读到 `Status? One line.`；没投出去，一个 toast 给出原因。

mod 也能观察经过的消息，两个事件都返回 `next(e)` 就是原样放行：

| 事件 | 触发时机 | 有用的字段 |
| :- | :- | :- |
| `session.receive` | 一条消息到达本会话，在 Claude 读到之前 | `e.text`，以及 `e.origin.kind`，如 `peer` 或 `peer-send-message`（另一个会话或 agent）、`task-notification`、`scheduled-trigger`。返回 `{ consumed: reason }` 不让 Claude 读到 |
| `session.send` | 一条消息即将发出，来自 SendMessage 工具或某个 mod | `e.to`、`e.text`，以及 `e.origin.kind`，取 `model` 或 `plugin` |

设成拒收 inbound 消息的会话在 `session.receive` 触发之前就拒了，hook 看不到那条消息。等你批准才放行的消息会先到 hook，所以 mod 读得到你还没批准的消息。收到消息上的发信人名字是发信方自己写的，别拿它做判断。

**文件、进程、网络**。mod 用和运行 Claude Code 的用户相同的权限访问它们，但都要走 mods API，每个命名空间管一类访问：

| 命名空间 | 能做什么 |
| :- | :- |
| `$.fs` | `read(path)`、`write(path, text)`、`exists(path)`、`stat(path)`、`list(path)`，操作文件和目录 |
| `$.process` | `run(['git', 'status'])` 起一条命令，退出时返回；`spawn` 流式读取长时间运行的命令的输出 |
| `$.http` | `fetch(url, init)`，走 `http` 或 `https`，读完响应体后返回 `{ status, ok, headers, text }` |
| `$.store` | 你的插件自己的 JSON 键值存储，跨会话保留 |
| `$.env` | `get` 和 `set` 环境变量，名字写成字符串字面量 |
| `$.settings` | `read()` 得到合并成一个对象的所有设置；传 `{ source }` 或 `{ key }` 则只读一个来源或一个键 |
| `$.session` | `messages()` 把 transcript 作为 `{ role, text, toolUses }` 的列表返回；还有工作目录、模型等。`usage()` 返回上下文窗口的占用和套餐限额 |
| `$.mcp` | `call` 一个已连接的 MCP server 上的工具 |
| `$.wasm` | `compile('./engine.wasm')` 把一个不超过 64 MiB 的文件变成模块，交给 `WebAssembly.instantiate`。路径写成字符串字面量，相对调用它的文件。v2.1.326+ |

几条各自的规矩。`$.fs` 和 `$.process` 里的相对路径，相对会话的工作目录，或相对 hook 正在处理其事件的那个 subagent 的工作目录。`$.fs.list` 返回一个目录的条目，每个是 `{ name, kind, size, isLink }`，不递归。`$.process.run` 接受参数列表、不经过 shell，不管退出码是多少都返回 `{ exitCode, stdout, stderr }`，程序起不来、或到超时（默认 30 秒）还在跑才 reject，所以包在 `try` 和 `catch` 里。`$.http.fetch` 最多跟五次重定向，跳到另一个 origin 时只保留你设置的 `accept`、`accept-language`、`content-type`、`user-agent` 请求头，其余的丢掉，依赖别的请求头（如 `Authorization`）的请求在那次重定向之后会失败。`$.fs.write` 不是原子的，它原地替换文件内容，别的进程可能读到写了一半的文件，多个会话都会改的数据放 `$.store`。

`$.settings.read()` 返回按优先级合并后的一个对象，顶层键就是 `settings.json` 文件的键，如 `permissions` 和 `hooks`：

| 调用 | 得到 |
| :- | :- |
| `$.settings.read()` | 合并后的设置，一个对象 |
| `$.settings.read({ source: 'policy' })` | 那一个来源的设置，一个对象；那个来源没有设置就是 `{}` |
| `$.settings.read({ key: 'spinnerTipsEnabled' })` | 该键在合并设置里的值，没设就是 `undefined` |
| `$.settings.read({ key: 'spinnerTipsEnabled', source: 'user' })` | 该键在那一个来源里的值，那个来源没设就是 `undefined` |

`source` 取五个：`user`（`~/.claude/settings.json`）、`project`（`.claude/settings.json`）、`local`（`.claude/settings.local.json`）、`flag`（`--settings` 传的，以及 SDK 的内联设置）、`policy`（托管设置）。`key` 要写一个顶层键的确切名字，不能是点号路径；`key` 参数要 v2.1.304 或更新。

**上限**。hook 和 mods API 调用都受时间和大小限制。超过时间上限的 hook 被跳过；超过嵌套、元素数、`Raster` 格子数或 `Image` 字节数的树不画。写 mod 之前先把会撞上的几个记住：

| 限制 | 数值 |
| :- | :- |
| 一个 hook 处理一次事件自己的执行时间，不含 `next` 里的时间，也不含 `$.clock.sleep` 之外的 mods API 调用 | 10 秒；`prompt.edit` hook 是 50 毫秒 |
| `.catch` 处理器的执行时间 | 1 秒 |
| `ui.render` 或 `plugin.register` hook 一次事件里等 mods API 调用的时间 | `ui.render` 是 30 秒，`plugin.register` 是 10 秒，不含 `$.ui.ask`。`ui.render` 这个限制和 `$.ui.ask` 的豁免要 v2.1.326+ |
| 所有 `session.end` hook 加起来 | 和 SessionEnd hook 的预算一样长，默认 1.5 秒，从设置里的 `SessionEnd` hook 跑完算起 |
| `$.process.run` 的超时 | 默认 30 秒，最长 10 分钟 |
| `$.process.run` 的 `stdout` 和 `stderr` | 各 4 MiB，被截断时 `isStdoutTruncated` 或 `isStderrTruncated` 为 `true` |
| `$.model.complete` 的 `maxTokens` | 默认 1024，最大 64,000 或模型的输出上限 |
| `$.fs.read` 和 `$.fs.write` | 单个文件 4 MiB。v2.1.326+ 可以用 `$.fs.read(path, { offset, length })` 分段读更大的文件，两个值都是字节数 |
| `$.http.fetch` 的请求体 | 4 MiB，按字符数，更大的请求会 reject |
| `$.http.fetch` 的响应体 | 4 MiB，`text` 只放前 4 MiB。`Content-Length` 声明得更多时调用 reject，原因以 `is over the 4194304-byte limit` 结尾，最后一次请求是 `HEAD` 的除外，这个豁免要 v2.1.296+ |
| 一次 `$.http.fetch` 调用，含重定向和响应体 | 30 秒 |
| 一次 `$.http.fetch` 跟随的重定向 | 5 次 |
| hook 的 `drop` 原因或 `config.set` 的 `deny` 原因 | 4,096 个字符，更长的截掉末尾，拒绝照样生效；截断要 v2.1.292+，更早的版本 hook 失败 |
| 一棵树里的文字 | 只画前 100,000 个字符 |
| 一棵树的嵌套深度 | 根元素以下 32 层 |
| 一棵树里的元素和文字子节点 | 20,000 |
| `$.store` | 一共 4 MiB 的 JSON |
| `$.session.messages()` | 最新的 4,096 条 |
| `$.ui.invalidate('ui.render')` 的重绘 | 节流到每秒 10 次；终端里可见的 pane、展开的 band 和 prompt 下面的提示行是每秒 30 次。来得更早的调用合并成一次 |
| `$.ui.toast` | 显示 4 秒，除非传 `{ timeoutMs }` |
| 未经用户要求打开的 pane | 终端 144 列才放，用户自己打开过一次之后 110 列 |
| 一个 mod 用 `$.ui.place` 在一个对话里同时放的行数 | 500。到上限时，带新 `id` 的调用得到 `{ isPlaced: false, reason: 'a plugin holds at most 500 placed rows' }` |
| 一个 hooks module 文件里嵌套的作用域（函数、块、循环） | 2,000 |
| 命令、工具、subagent 类型、pane 的名字，放置行的 `id`，backdrop 的 `scene` | 字母、数字、`_`、`-`，最长 64 个字符 |
| 一个 `claude plugin test` 测试 | 5 秒，测试自己设了 `timeoutMs` 的除外 |

## 在界面里画东西

界面上的每个可画位置叫 **render site**。Claude Code 每次要画一个 render site，就发 `ui.render` 事件，你的 hook 返回要画的内容。终端会话里能画的位置有：右侧 sidebar 里的 pane（终端窄时挪到 prompt 上方）、transcript 右上角的 toast、transcript 里的一行日志、prompt 上方的 band、prompt 下方的 status line；还能重绘消息、工具调用行和 spinner。prompt 输入框是 Claude Code 自己的。

官方的 `hello-tabs` 加一个 `/hello-tabs` 命令，命令打开一个 pane：宽的全屏终端里它是 transcript 旁边的 sidebar，否则是 prompt 上方一个带边框的区域。pane 里有两个 tab，第二个 tab 上有个按钮，每按一次计数加一，重启 Claude Code 后计数还在。tab 就是一行两个按钮，mod 记住哪个是激活的，在按钮行下面画那个 tab 的内容。三个文件，清单 `hello-tabs/.claude-plugin/plugin.json`：

```json
{
  "name": "hello-tabs",
  "version": "0.1.0",
  "description": "Opens a pane with two tabs and a counter",
  "author": { "name": "Your Name" }
}
```

`hello-tabs/hooks/hooks.json`，这里只有 `modules` 一项：

```json
{
  "modules": ["./register.js"]
}
```

`hello-tabs/hooks/register.js`。三个 hook 按出现的顺序各做一件事：注册 `/hello-tabs` 命令，并读回更早的会话存下的计数；运行命令时打开 pane；画 pane 的内容，即那一行 tab 和打开的那个 tab 的主体。模块顶层的两个变量 `tab` 和 `count` 存着 pane 的状态：

```javascript
// pane 的 id，打开 pane 时用，画的时候靠它认出是自己
const PANE = 'hello-tabs'

// pane 显示什么：哪个 tab 打开着，计数器的值
let tab = 'one'
let count = 0

export function register(on) {
  // 第一条 prompt 之前运行，重载之后再运行
  on('session.start', async ($, e, next) => {
    await $.command.register({ name: 'hello-tabs', description: 'Open the hello-tabs pane' })
    // 读回更早的会话存下的计数，有的话
    const saved = await $.store.get('count')
    if (typeof saved === 'number') count = saved
    return next(e)
  })

  // 输入 /hello-tabs 时运行
  on('command.run', { command: 'hello-tabs' }, async ($) => {
    // 打开 pane，把键盘交给它，让 Esc 能关闭
    await $.ui.open({ id: PANE, title: 'Hello tabs', focus: true, closeOnEscape: true })
    // transcript 里什么都不打印
    return {}
  })

  // Claude Code 每次画一个 pane 时运行
  on('ui.render', { component: 'Pane' }, async ($, e, next) => {
    // 别的 mod 的 pane 不碰
    if (e.requestId !== PANE) return next(e)
    // 取出这个 app 能画的元素
    const { Box, Text, Button } = $.ui.resolve(e)
    // 请 Claude Code 再跑一遍这个 hook
    const redraw = () => $.ui.invalidate('ui.render')

    // 一个 tab：一个按钮，按下就切到它对应的 tab
    const tabButton = (name, label, hotkey) =>
      Button({
        key: 'tab-' + name,
        label,
        hotkey,
        plain: true,
        // 把没打开的那个 tab 调暗
        dimColor: tab !== name,
        onPress: () => {
          tab = name
          redraw()
        },
      })

    // tab 下面画什么，看打开的是哪一个
    const body =
      tab === 'one'
        ? [Text({ children: ['This is the first tab.'] })]
        : [
            Box({
              flexDirection: 'row',
              columnGap: 2,
              children: [
                Button({
                  key: 'more',
                  label: 'Add one',
                  hotkey: 'a',
                  onPress: async () => {
                    count += 1
                    redraw()
                    // 保存计数，重启后还在
                    await $.store.set('count', count)
                  },
                }),
                Text({ children: ['Count: ' + count] }),
              ],
            }),
          ]

    // 整个 pane：一行 tab，一个空行，然后是主体
    return Box({
      flexDirection: 'column',
      children: [
        Box({
          flexDirection: 'row',
          columnGap: 3,
          children: [tabButton('one', 'One', '1'), tabButton('two', 'Two', '2')],
        }),
        Text({ children: [' '] }),
        ...body,
      ],
    })
  })
}
```

打开看效果：`claude --plugin-dir ./hello-tabs`，在提示符下运行 `/hello-tabs`，pane 打开，顶上一行是 `1: One` 和 `2: Two`。按 `2` 切到第二个 tab，再按几次 **Add one** 的热键 `a`，计数往上涨。按 Esc 关掉 pane，退出会话，用同一条命令再启动，再运行 `/hello-tabs`，计数停在你离开的地方。想清掉计数，让 mod 调 `$.store.delete('count')`。

三个 hook 各有一处不显眼。`$.store` 是会话之间持久的键值存储，启动时把计数读回来。打开 pane 本身不画任何东西，Claude Code 接着发 `ui.render` 来问里面画什么，所以 `command.run` 返回 `{}`。`ui.render` 返回的是元素树，一个 `Box` 装着别的 box、文字和按钮，每次运行都按 `tab` 和 `count` 重新建一棵。渲染循环是：按下按钮跑 `onPress`，回调改变量、调 `redraw`，Claude Code 再跑一遍 `ui.render`，hook 按新状态建一棵新树。所有交互都是这个套路——**回调改状态，hook 按新状态重画**。

| 调用或元素 | 字段 | 作用 |
| :- | :- | :- |
| `$.ui.open` | `id` / `title` / `focus` / `closeOnEscape` | pane 的标识 / 标题，多个 pane 各占一个 tab / 打开后把键盘焦点给它 / Esc 关闭 |
| `$.ui.resolve(e)` | 返回值 | 当前应用能画的元素，如 `Box`、`Text`、`Button` |

`id` 是 pane 的名字，`ui.render` hook 靠它认出自己的 pane，关 pane 时还要再用它一次，`await $.ui.close({ id: 'hello-tabs' })`；别的 mod 已经用这个 `id` 开着 pane，调用会 reject。上表三个字段之外，`$.ui.open` 还有三个可选字段：

| 字段 | 作用 |
| :- | :- |
| `holdToasts` | 终端里，这个 pane 正在显示时把 toast 挂起 |
| `rows` | pane 在 prompt 上方时申请的高度，默认是可用空间的三分之一 |
| `columns` | pane 在 transcript 旁边时申请的宽度，最多终端宽度的 45%。用户调整过 transcript 旁边的 pane 之后（本次会话或更早），pane 按用户设的宽度打开，同样受 45% 的限制 |

VS Code 扩展忽略 `rows` 和 `columns`，自己定 pane 的大小。`focus`、`closeOnEscape`、`holdToasts` 三个只接受 `true`，不想开就别写，传 `false` 会抛错，如 `ui.open: focus is true or left out`；要有条件地开，就只在条件成立时加这个字段：

```javascript
const pane = { id: 'hello-tabs', title: 'Hello tabs' }
await $.ui.open(items.length > 0 ? { ...pane, focus: true } : pane)
```

`holdToasts` 用在「用户答完就走」的对话框式 pane 上，免得用户思考时弹出 toast；终端里这个挂起持续到该 pane 不再是正在显示的那个，期间被挂起的 toast 等挂起结束再出。常驻的 pane 别加，否则用户一直看不到 toast，别的 mod 和 Claude Code 自己的短通知也会被挂起。想让命令在 Claude 干活时也能打开 pane，注册命令时加 `immediate: true`，否则 turn 进行中输入的命令要等 turn 结束。

**pane 什么时候不出现**。mod 自己擅自从定时器或 `turn.start` hook 里打开的 pane，在窄终端里不出现，免得占满一块小屏幕：终端至少 144 列才放，用户自己打开过这个 pane 一次之后，110 列就够。用户触发的打开（运行命令、按按钮）任何宽度都出现。出现时 `$.ui.open` 返回 `{ isPlaced: true }`；在等待时 `isPlaced` 是 `false`，`reason` 说明原因，等用户打开它或把终端拉宽。所以 `$.ui.open` 跑了却没看到 pane，先查这一条；只是想说点什么，用 `$.ui.toast('Your message')`。

**画在哪：pane、band、transcript 里的一行，还是一行 status**。四个位置各有适合的用途，选错了用户要么找不到，要么被打扰：

| 位置 | 怎么画 | 适合 | 要注意 |
| :- | :- | :- | :- |
| pane | `$.ui.open` 打开，在 `{ component: 'Pane' }` 上画 | 需要用户操作的面板，有按钮、输入框、tab | 占地方，窄终端里擅自打开的会被挡住 |
| prompt 上方的 band | `{ component: 'AbovePrompt' }`，返回元素树 | 常驻的一行信息，带一两个快捷按钮 | 用户能把它折叠成一行，折叠时里面的按钮都按不了 |
| transcript 里的一行 | `$.ui.place({ id })`，在 `Placed` 这个 render site 上画 | 某个时刻的快照，留在对话的那个位置，Claude 看不到 | 一个 mod 同时最多 500 行，要 v2.1.314+ |
| prompt 下面的 status line | `$.ui.status(text)` | 一条会变的当前状态 | 只有一行字，没有控件 |

放一行的官方示例加了一个 `/build-status` 命令，运行后在 transcript 末尾加一行 `Build: passing`：

```javascript
export function register(on) {
  on('session.start', async ($, e, next) => {
    await $.command.register({ name: 'build-status', description: 'Show the build status' })
    return next(e)
  })

  on('command.run', { command: 'build-status' }, async ($) => {
    const placed = await $.ui.place({ id: 'build-status' })
    // 没有地方画这一行时，改用文字回复
    return placed.isPlaced ? {} : { text: 'Build: passing' }
  })

  on('ui.render', { component: 'Placed' }, async ($, e, next) => {
    // 这个 hook 对每个 mod 的行都运行，别的 mod 可能用同一个 id
    if (e.props.plugin !== $.plugin.name || e.props.id !== 'build-status') return next(e)
    const { Text } = $.ui.resolve(e)
    return Text({ children: ['Build: passing'] })
  })
}
```

这一行不一定总出现，之后也可能消失，mod 要处理三种情况。返回值：终端画了这一行是 `{ isPlaced: true, requestId }`，否则 `isPlaced` 为 `false`，`reason` 说明原因，如 `no attached surface draws placed rows yet`。同一个 `id` 再调一次：第一行还在 transcript 里时，不加新行，返回那一行的 `requestId`，想改它显示什么就重绘。行什么时候消失：对话结束、用户 rewind 到这一行之前、或者在全屏渲染之外对话被压缩时；`--resume` 不会把它带回来，要再显示就再调一次 `$.ui.place`。

**元素**。`ui.render` hook 返回的是一棵元素树，元素从 `$.ui.resolve(e)` 取，每个元素是一个函数，把 props 传给它，放在里面的元素和字符串写进 `children`：

| 元素 | 画什么 | 画在哪 |
| :- | :- | :- |
| `Box` | flex 容器，吃 `flexDirection`、`borderStyle`、`width` 这类布局参数。`columnGap`、`padding` 这些间距参数取数字，或 `'xs'` 到 `'xl'` 的档位名。`overflowX` 要 v2.1.326+ | 到处 |
| `Text` | 带样式的文字，取 `color`、`bold`、`dimColor`、`italic`、`wrap`、`maxLines` 等。`color` 是主题键或 `'red'` 这样的颜色。`wrap` 取 `'wrap'`、`'truncate'`、`'truncate-start'`、`'truncate-middle'`、`'truncate-end'` 或 `'clip'`；`maxLines` 和 `'clip'` 要 v2.1.326+ | 到处 |
| `Button` | 按下时调 `onPress` 的控件 | 到处 |
| `Link`、`Code`、`Markdown` | 带 `href` 和可选 `label` 的链接，代码块，按 Claude 回复的格式渲染的文字。`Markdown` 的内容放在 `text` prop 里而不是 `children`，传了 `onLinkPress` 还需要 `key` | 到处 |
| `Input`、`Select` | 文本框和下拉框 | 终端、Desktop、VS Code |
| `Svg` | 一份 SVG 文档 | Desktop、VS Code |
| `Client` | 由你的另一个文件画的一块区域，做动画和指针输入。那个文件拿不到 mods API，靠发数据跟你的 hook 联系，数据作为 `ui.message` 事件到达；它加载、绘制或运行失败，你的 hook 收到 `ui.fault` 事件 | 终端、Desktop |
| `Raster`、`Image` | 一格一格上色的网格，一张图片 | 终端 |

模块是 `.tsx` 或 `.jsx` 文件时可以把树写成 JSX，先从 `$.ui.resolve(e)` 解构出元素。图画不出来，查树里有没有元素不接受的 prop，或在没有子节点的地方放了子节点。返回这种树的 hook 失败，`hook skipped` 那一行点名你的 mod 和它违反的规则，比如 pane 里的 `Text` 带了一个叫 `bogusProp` 的 prop，那一行是 `my-mod: ui.render hook skipped: returned the wrong shape (a tree Pane refuses: Text prop "bogusProp" is not allowed)`。

`Box` 的 `borderStyle` 有十种，名字写错了（如 `'rounded'`）就不画边框：

| `borderStyle` | 终端里画什么 | 顶边 |
| :- | :- | :- |
| `'single'` | 细线，方角 | `┌──┐` |
| `'double'` | 双线 | `╔══╗` |
| `'round'` | 细线，圆角 | `╭──╮` |
| `'bold'` | 粗线 | `┏━━┓` |
| `'singleDouble'` | 上下是细线，两侧是双线 | `╓──╖` |
| `'doubleSingle'` | 上下是双线，两侧是细线 | `╒══╕` |
| `'classic'` | ASCII 字符 `+`、`-`、`\|` | `+--+` |
| `'arrow'` | 指向 `Box` 内部的箭头 | `↘↓↓↙` |
| `'dashed'` | 虚线，角上空白 | `╌╌` |
| `'quote'` | 左侧一条竖线 `▎`，其余三边空白 | 空白 |

`Box` 的间距参数是 `gap`、`columnGap`、`rowGap`、`padding`、`margin`，以及 `padding` 和 `margin` 的单边、单轴形式，如 `paddingX` 和 `marginTop`。每个取终端格数，如 `gap: 1`，或一个档位名，如 `gap: 'md'`：

| 档位 | 横向占几格 | 纵向占几行 |
| :- | :- | :- |
| `'xs'` | 1 | 0 |
| `'sm'` | 1 | 0 |
| `'md'` | 2 | 1 |
| `'lg'` | 3 | 1 |
| `'xl'` | 4 | 2 |

`gap`、`padding`、`margin` 设成档位时横纵同时生效，`padding: 'md'` 就是左右各两格、上下各一行。档位名要 v2.1.299 或更新，更早的版本里用了档位名的树不画。

画在哪由 matcher 决定，hook 里 `e.component` 是渲染位的名字。pane 用 `{ component: 'Pane' }`，再核对 `e.requestId` 是你的 `id`。prompt 上方的 band 紧贴输入框，每个在这里画的 mod 占一行，按运行顺序从上往下排，用 `{ component: 'AbovePrompt' }`，返回元素树；v2.1.323 之前所有 mod 共用 band 里的一幅画，要兼容旧版本，把 `await next(e)` 的结果放进一个 `Box` 的 `children` 里。文本框和下拉框的键盘事件是 `ui.input`、`ui.select`、`ui.focus`，对应元素怎么建以你版本的类型声明为准。

**band 的三件事**。第一，兼容写法里的那个 `Box` 要保持有效：别给它、或给它外层的任何 `Box` 设 `width`、`height`、`minWidth`、`minHeight`、`position`、`top`、`left`、`right`、`bottom`、`display` 或 `overflow`，否则它保不住后面 mod 的画。v2.1.323 起多了一个 `AbovePromptList` render site，`e.props.rows` 是一组 `{ plugin, tree }`，每个 mod 的行一个。`AbovePrompt` 自己的 `e.props` 有 `hasSurvey`、`isCollapsed`、`isWorking`、`maxRows`、`bodyColumns`、`scroll`、`view`，参考页只列了名字，其中两个文档里解释了：往 band 里画照着 `bodyColumns` 的宽度；`isCollapsed` 表示用户此刻是否折叠了 band，要 v2.1.321 或更新。

第二，用户能把 band 折叠成一行：全屏渲染下点它第一行右端的 `[-]`，或者按 Ctrl+X 再按 Ctrl+A，prompt、band 或 pane 有键盘焦点时都行，也能通过 `abovePrompt:toggle` 动作改绑（见[《界面定制与终端适配》](./27-界面定制与终端适配.md)）。折叠后 mod 画的东西全藏起来，只剩一行暗字 `▸ plugin panel hidden · ctrl+x ctrl+a or click to show`，直到用户展开或下次启动 Claude Code。期间没有东西能按下里面的按钮：热键不行，往空 prompt 里敲数字不行，按钮的 `action` 绑定也不行，你的 mod 也没法把它展开。所以别让 band 成为用户必须回应的东西的唯一去处；想在折叠时换个地方显示，在 `ui.render` hook 里读 `e.props.isCollapsed`，这个 hook 一直在运行。

第三，焦点与限制。band 里的控件不自动有键盘焦点，用户按 Ctrl+X 再按 Tab 才把焦点移进 band，再依次移到每个打开的 pane，从最后一个 pane 回到 prompt。例外是 band 上的数字热键：用户往空的 prompt 里单独敲那个数字并停一下，也会触发。prompt 上方堆起来的几行共用一棵树的限制，元素、`Raster` 格子和 `Image` 字节加起来算，超了会有 `hooks: ui.render (AbovePrompt) refused: a row past the limits of the band; nothing was drawn` 这样的行，放得下的行照画。

**文本框**。`Input` 是文本框，用户按 Enter 时跑你的 `onSubmit(value)`，每次改动跑 `onInput(value)`；`Select` 是下拉框，选项在 `options` 里，至少一个、值要唯一，如 `[{ value: 'sm', label: 'Small' }, { value: 'lg', label: 'Large' }]`，选中时跑 `onSelect(value)`。每个 `Input` 和 `Select` 都要给 `key`，如 `key: 'size'`；`Button` 有 `label` 或单个字符串子节点时可以不给，它的 key 就是 `label` 的值或那个字符串。测试和别的 mod 都靠 key 认控件：Claude Code 在跑控件回调之前，先带着控件的 key（在 `e.element` 里）触发 `ui.press`、`ui.input` 或 `ui.select`，别的 mod 的 hook 也能处理这个事件，它看得到用户在你的 `Input` 里打了什么，能改那段文字，或不让你的回调运行；mods API 没给那个 mod 按你按钮的方法。

很多 pane 就是「一个文本框加下面一个列表」。官方的 notes pane 示例：输入一条笔记按 Enter 添加，每条笔记有个 `x` 按钮删除。加了两条之后，终端里的 pane 是这样：

```text
╭────────────────────────────────────────────────────────✕─╮
│ Note: Type a note and press Enter ⏎ add                  │
│ x buy milk                                               │
│ x call bob                                               │
╰──────────────────────────────────────────────────────────╯
```

顶边上的 `✕` 是 Claude Code 自己的关闭 pane 标记。画 pane 内容的 hook：

```javascript
// pane 画的列表
let notes = []

on('ui.render', { component: 'Pane' }, async ($, e, next) => {
  // 只在以 'notes' 为 id 打开的 pane 里画
  if (e.requestId !== 'notes') return next(e)
  const { Box, Text, Button, Input } = $.ui.resolve(e)
  const redraw = () => $.ui.invalidate('ui.render')

  return Box({
    flexDirection: 'column',
    children: [
      Input({
        key: 'new-note',
        label: 'Note',
        placeholder: 'Type a note and press Enter',
        // 文本框开始时的文字
        value: '',
        submitLabel: 'add',
        autoFocus: true,
        // 在文本框里按 Enter 时运行
        onSubmit: async (value) => {
          // 空行忽略
          if (!value.trim()) return
          notes = [...notes, value.trim()]
          redraw()
          await $.store.set('notes', notes)
        },
      }),
      // 每条笔记一行：一个删除按钮，然后是笔记的文字
      ...notes.map((note, i) =>
        Box({
          flexDirection: 'row',
          columnGap: 1,
          children: [
            Button({
              // 自己的 key，每行的按钮才分得开
              key: 'delete-' + i,
              label: 'x',
              plain: true,
              onPress: async () => {
                notes = notes.filter((_, j) => j !== i)
                redraw()
                await $.store.set('notes', notes)
              },
            }),
            Text({ children: [note] }),
          ],
        }),
      ),
    ],
  })
})
```

试用：打一行字按 Enter，这一行作为新的一行出现，文本框清空；删除一条笔记，按 Tab 直到那条笔记的 `x` 按钮拿到焦点，再按 Enter。`x` 是按钮的 label，不是热键，敲这个字母不会按下它。每次改动都走 `hello-tabs` 那套渲染循环：回调改 `notes`，调 `redraw`，把列表存进 `$.store`。hook 在用户打字时又画了一遍 pane 的话，只要每次传同样的 `value`，文本框里的文字就还在；想替掉它，传一个不同的 `value`。示例只存不读，下次会话要恢复，在 `session.start` hook 里像 `hello-tabs` 读 `count` 那样读回来。提交一个 `Input` 不会起 turn，除非你的回调调了 `$.prompt.submit`。

文本框那一行 `Note: Type a note and press Enter ⏎ add` 由四个 prop 拼成：

| prop | 示例里 | 是什么 |
| :- | :- | :- |
| `label` | `Note` | 文本框前面的文字，终端在它后面画 `: ` |
| `placeholder` | `Type a note and press Enter` | 文本框为空时显示的暗色文字 |
| `value` | `''` | 文本框开始的文字，这里是空，所以显示 placeholder |
| `submitLabel` | `add` | `⏎` 后面说明 Enter 做什么的词 |

`rows` 设成 2 或更大，就是能放多行的文本框。控件还有两个通用的 prop。`hotkey` 给 `Button`，取一个数字或一个小写字母，如 `hotkey: 'a'`；带括号的按钮在终端里不显示热键，如 `[ Add one ]`，所以要么在 label 里写明按键，要么用 `plain: true`，画成 `1: One`。`autoFocus` 选 pane 打开时哪个控件先拿到焦点，只接受 `true`，别的控件上省略它。

**焦点和按键**。mod 自己从不读键盘：用户按键，Claude Code 决定它给哪个控件，那个控件的回调运行。除了 band 上的数字热键和按钮的 `action` 绑定，这只发生在你的 pane 或 band 有键盘焦点的时候，其余时间按键都进 prompt。pane 在三种情况下拿到焦点：你用 `focus: true` 从命令或按钮按下时打开它；用户按 Ctrl+X 再按 Tab；用户点击它（终端里要全屏渲染）。prompt 非空或别的东西正有焦点时，`focus: true` 不生效，所以正在打字时打开的 pane 不会抢走按键。有焦点时各键的作用：

| 按键 | 作用 |
| :- | :- |
| Tab | 移到下一个控件 |
| 上、下 | 图放得下时在控件间移动；pane 或 band 的行数超过能显示的，就滚动。终端里的 `Input` 中，它们在文本框的行间移动，从第一行或最后一行再移到前一个或后一个控件 |
| Enter | 按下有焦点的 `Button`，提交有焦点的 `Input`，或在 `Select` 里选中 |
| 按钮的热键 | 按下那个按钮。`Input` 有焦点时，所有可打印的键都进文本框 |
| Page Up、Page Down、Home、End | pane 或 band 的行数超过能显示的时滚动 |
| Ctrl+X 再按方向键 | 调整 pane 的大小，左或上给更多空间，右或下还回去；transcript 旁边的 pane 最宽到终端宽度的 45% |
| Ctrl+X 再按 X | 关闭 pane，哪怕它的文本框正有焦点 |
| Ctrl+X 再按 Ctrl+A | 有 mod 在 band 里画东西时把它折叠成一行，或再展开；prompt 有焦点时也能用 |
| Esc | 把键盘焦点还给 prompt；设了 `closeOnEscape: true` 时还关闭 pane |

mod 绑不了 Tab 和方向键，所以游戏用 `w`、`a`、`s`、`d` 来操纵。

**状态放在哪，决定它能活多久**：

| 放在哪 | 活到什么时候 | 用来放什么 |
| :- | :- | :- |
| 模块顶层的变量 | 模块重载，开发时每次存盘都会重载 | 丢了也无所谓的值，如 `hello-tabs` 里的 `tab` |
| `$.state` | 会话结束，或用户运行 `/clear`、`/resume`、`/branch` | 图依赖的、应该扛过重载的值 |
| `$.store` | 你的 mod 删掉它，或者 `cleanupPeriodDays` 这么多天没有会话读写这个 store。它是键值存储，以 JSON 文件存在 `~/.claude/plugins/store/` 下，属于你这个插件 | 设置、历史，任何用户指望下次还在的东西 |

`$.store.get(key)` 得到值或 `undefined`，`$.store.set(key, value)` 接受任何 JSON 值。`$.state` 是响应式的：`ui.render` hook 读了某个值就订阅了它，你一写这个值，Claude Code 就重绘那个位置，不用调 `$.ui.invalidate`；它还扛得住模块重载，变量不行。用 `$.state` 分三步。先在类型声明文件里声明值，外层的键是你的插件名，存成 `hello-tabs/types/index.d.ts`：

```typescript
declare module 'claude-code' {
  interface PluginState {
    'hello-tabs': {
      tab: 'one' | 'two'
      count: number
    }
  }
}
```

再在清单里加 `types` 字段写上它的路径，`claude plugin validate` 才能照着它检查你的代码：

```json
{
  "name": "hello-tabs",
  "version": "0.1.0",
  "description": "Opens a pane with two tabs and a counter",
  "author": { "name": "Your Name" },
  "types": "./types/index.d.ts"
}
```

最后在模块里给每个值定义默认值，画的时候读它，回调里写它。`atom` 给值起名并给默认值，`read` 返回它，`update` 写它，这三个辅助函数替你调 `$.state.get` 和 `$.state.set`：

```javascript
import { atom, read, update } from 'claude-code'

// 模块顶部：给值起名，给默认值
const count = atom({ plugin: 'hello-tabs', key: 'count' }, 0)

// ui.render hook 里：读出来画
const n = await read($, count)

// Button 里：用旧值算出新值再写
onPress: () => update($, count, (value) => value + 1)
```

因为 `ui.render` hook 读过 `count`，按钮每次写它，Claude Code 都再跑一遍这个 hook。四条规矩：`plugin` 和 `key` 写成字符串字面量，`claude plugin validate` 要从源码里读它们；每个 `atom` 的结果用 `const` 接住，用 `let` 声明 `count`，校验会报 `takes a source the scan can read`；每个值都在类型声明文件里声明，否则报 `hello-tabs.count is not declared`；从回调或别的事件的 hook 里写，`ui.render` hook 只能读状态，不能写。

两个坑都出在「存下来的值」和「会话里的值」不是同一份。其一，mod 在 `session.start` 里把 `$.store` 的值拷进 `$.state`，就得在 `/clear`、`/resume`、`/branch` 之后再拷一次：这三条命令把每个 `$.state` 值重置成默认值，而 `session.start` 不会再触发。`classic.SessionStart` 在它们之后都会触发，`e.source` 是 `clear`、`resume` 或 `fork`，在这个 hook 里再拷一次。否则界面显示的是默认值，下一次保存还会把默认值盖到你存的东西上。其二，机器上每个跑着你 mod 的会话共用一个 `$.store`，`get` 完再 `set` 不是原子的，两个会话各读、各改、各写，后写的覆盖先写的。降低概率的办法：每条数据一个键，写不同键的会话互不覆盖；几个会话都会改的值，在回调里临写之前再 `get` 一次，用它算新值，而不是用在 `session.start` 里加载的那份副本。

**什么时候重绘**。一幅画是快照，显示的是 `ui.render` hook 上一次返回的东西。site 的 props 变了、终端宽度变了，Claude Code 会自己再跑一遍这个 hook；它不按定时器跑，也看不出你模块里的变量变了。自己的数据变了要重绘，调 `$.ui.invalidate('ui.render')`。要时钟、倒计时这类跟着时间走，在 `session.start` 里起定时器：

```javascript
on('session.start', async ($, e, next) => {
  // 每 1000 毫秒请 Claude Code 把你的 site 再画一遍
  $.clock.every(1000, () => $.ui.invalidate('ui.render'))
  return next(e)
})
```

定时器在模块重载后停掉，新加载的模块再起自己的。重绘有节流：来得比上限快的调用合并成一次，那次重绘 hook 只跑一遍，读到的是那一刻的数据，所以最新的值会显示，中间的值不显示，动画快不过上限。

**重绘 Claude Code 自己画的东西**。消息、工具调用行、spinner 这些也是 render site，`ui.render` hook 按 site 的名字过滤就能改。表里有 `UserMessage`、`AssistantMessage`（transcript 里的消息）、`ToolUse`、`ToolResult`、`ToolGroup`（工具调用的行、它的结果、折叠起来的一组调用）、`CommandOutput`（命令打印的行）、`AskUserQuestion`（Claude 提问的对话框）、`Spinner`、`ToolProgress`、`TurnDuration`（一个 turn 的状态行）、`InfoNotice`、`SessionMode`、`PromptHint`（logo 下的状态行、页脚的模式标签、prompt 下的提示行）和 `AgentRow`（agent 面板里 subagent 或 teammate 的行）。`first-mod` 做的是第一种选择，保留 Claude Code 的画、只改一个 prop。第二种是替换：不调 `next`，直接返回自己的树，Claude 干活时显示你这一行，不显示 spinner：

```javascript
on('ui.render', { component: 'Spinner' }, async ($, e) => {
  const { Text } = $.ui.resolve(e)
  // 不调 next，这一行画在 spinner 的位置上
  return Text({ children: ['Claude has made ' + calls + ' tool calls'] })
})
```

在这些 site 上 `next(e)` 返回的是对 Claude Code 那幅画的一个引用 `{ type: 'engine', ref }`（除非排在你的 mod 后面的 mod 返回了自己的树）。引用可以原样返回，也可以放进一个 `Box`，和你的元素并排：

```javascript
on('ui.render', { component: 'Spinner' }, async ($, e, next) => {
  const { Box, Text } = $.ui.resolve(e)
  const theirs = await next(e)
  return Box({ flexDirection: 'column', children: [theirs, Text({ children: ['under the spinner'] })] })
})
```

Claude 干活时 spinner 照常动画，下面多出 `under the spinner`。第三种是什么都不动，返回 `next(e)`；一个 hook 常常对一部分事件这么做，比如计数为 0 时不动 spinner。改提问对话框时，树里必须恰好放一次那个引用，你的元素放在它上面，否则 Claude Code 画自己的对话框。

**同一个 mod 在 VS Code 扩展里**。扩展的聊天面板从 2.1.299 起画 mod 的东西，不拉取 feature flag 的会话要 2.1.304 或更新，这时 `e.surface` 是 `vscode`。和终端的差别：面板宽 800 像素及以上时 pane 停靠在对话旁边，`e.props.placement` 是 `'dock'`；更窄时画在 prompt 上方，`placement` 是 `'inline'`，12 行之后滚动。toast 和 status line 叠在 prompt 上方的一个栈里，每个 mod 一条 status line。面板给 mod 画或改过的东西加框，标上插件名，如 **From the token-chart plugin** 或 **Edited by the token-chart plugin**。按钮没有热键，用户点击，或有了焦点后按 Enter。`focus: true` 只在面板有焦点、Claude 空闲且没有待答问题、prompt 为空时才生效。状态栏一行超过 200 字符或两行被截断，toast 超过 500 字符被截断。要同时在面板里能用的 mod，画之前先查参考页的 render site 表和元素表，缺的元素就换一个能画的。

**backdrop 和 Desktop 的配色**。在 Desktop app 和移动端，mod 能在对话后面放一个 backdrop：`$.theme.set({ backdrop: { scene: 'night-sky' }, overrideColorScheme: 'dark' })` 设上，在 `Backdrop` 这个 render site 上画，`$.theme.clear()` 撤掉；终端不画 backdrop。`$.theme.set` 也能给 Desktop app 的 Code tab 换配色，Code tab 里要 v2.1.324 或更新，终端保持自己的颜色。两个方法都要 v2.1.319 或更新。一个会话只有一个主题：任何 mod 调 `$.theme.set` 都会替换会话的 backdrop 和颜色，调 `$.theme.clear()` 都会把它们清掉，不管原先是谁设的。所以颜色和 backdrop 要在同一次 `$.theme.set` 里传，`$.theme.clear()` 只在用户要求时调。

## 测试与排障

`claude plugin test` 加载你的 mod，像 Claude Code 那样把事件送进它的 hook，再检查 hook 做了什么，不需要会话、登录、网络。测试文件名以 `.test.ts` 结尾，放在插件目录里，每个文件至少要有一个 `test()`。测试函数收到两个参数：`$` 扮演 Claude Code，每个方法触发同名事件；`on` 用来注册 stub，替 Claude Code 作答。

```typescript
import { expect, test } from 'claude-code/testing'

test('/tally reports the tool calls the mod has seen', async ($, on) => {
  // 替 Claude Code 应答每次工具调用，所以不会有工具真的运行
  on('tool.call', () => ({ result: 'ok' }))

  await $.tool.call({ tool: 'Bash', command: 'ls' })
  await $.tool.call({ tool: 'Read', file_path: 'README.md' })

  const answer = await $.command.run({ command: 'tally', args: '' })
  expect(answer.text).toBe('Claude has made 2 tool calls since this mod loaded')
})
```

两次 `$.tool.call` 穿过 mod 的 `tool.call` hook 后交给 stub，没有 `ls` 被执行。替 mods API 的调用（名字不带 `$.`，如 `store.get`）时，stub 返回带 `value` 字段的对象，如 `{ value: 7 }`；替 Claude Code 的事件（如 `tool.call`）时，返回该事件自己的结果。测试失败退出码为 1，可以放进 CI。套件里还有 `mock.clock`、`mock.store`、`mock.env`、`mock.session` 四个现成的 mock。

在 `first-mod` 目录下运行：

```bash
claude plugin test
```

输出列出每个测试和通过与否，耗时每次都不一样：

```text
tests/first-mod.test.ts:
(pass) /tally reports the tool calls the mod has seen [22.87ms]

 1 pass
 0 fail
Ran 1 test across 1 file. [0.19s]
```

测试里的 `$` 是测试自己的 `$`，它扮演 Claude Code，不是 hook 收到的那个 mods API。它的每个方法触发同名的事件，送进你 mod 的 hook，返回结果：`$.tool.call({ tool: 'Bash', command: 'ls' })` 触发 `tool.call`，`$.command.run`、`$.prompt.submit`、`$.session.start`、`$.turn.complete` 同理，`$.classic.Stop` 这类 `$.classic` 方法触发 settings hook 的事件。测试里没有模型、store 或工具真的运行，mod 指望 Claude Code 回答的地方，都要用 stub 给出答案。有一类东西测试没法直接触发，就是 mods API 的调用，比如 `ui.close`，要通过你的 mod 间接触发，比如按一下关闭 pane 的按钮。测试点按钮、往文本框打字，靠的是 `$.ui.mount`：它把 mod 的某个 render site 画出来，返回一个句柄，按你给控件的 `key` 操作。

| 句柄的方法 | 做什么 |
| :- | :- |
| `press({ key: 'more' })` | 按下那个 key 的 `Button` |
| `input({ key: 'new-note', text: 'buy milk' })` | 往那个 key 的 `Input` 里打进这段文字并按 Enter。加 `kind: 'change'` 只打字不提交 |
| `select({ key: 'size', value: 'large' })` | 在那个 key 的 `Select` 里选中那个值 |
| `find({ key: 'more' })` 或 `find({ type: 'Text', text: 'Count: 2' })` | 返回第一个匹配的元素，形状是 `{ type, props, children }`，找不到是 `undefined`；`text` 可以是字符串或正则 |
| `keepsBeneath()` | 在没有 `ui.render` stub 的测试里，画里包含了 `next(e)` 返回的东西就是 `true`，你的 hook 把它丢了就是 `false`。v2.1.321+ |
| `unmount()` | 把画移除 |

每个方法在你的处理器跑完后才返回，所以下一行就能检查结果。`surface` 设成要画的 app，一次测试可以换着 app 各画一遍。测试不检查 app 怎么把一棵树画出来，所以新布局还是要到真实会话里看一眼。

stub 写错或没写，测试失败时输出里有一块 `the engine reported:`，错误列在那里：`returned neither { value } nor { deny }` 是替 mods API 调用的 stub 返回了一个裸值；`no implementation for` 后面跟一个名字，是你的 mod 发了那个调用而没有 stub 应答。定时器类的工作用 `mock.clock(on)`，它返回一个从 `0` 开始、只在测试推动时才走的时钟，想从别的时刻开始，传毫秒数，如 `mock.clock(on, { now: 5000 })`：`await clock.advance(1000)` 把时间往前拨这么多毫秒并运行到期的定时器；`await clock.set(5000)` 拨到那个时刻；`clock.now()` 是你的 mod 的 `$.clock.now()` 得到的值；`await clock.settle()` 不动时间，只跑已经到期的定时器；`await clock.sleep(2000)` 在 stub 里用，让那个 stub 等测试拨过这么久才应答，用来模拟慢的模型或进程。`mock.store(on, { count: 7 })` 用这些条目应答 `$.store`，但它不返回任何东西，想检查你的 mod 存了什么，自己写 `store.get` 和 `store.set` 两个 stub，像官方的 drawing test 那样。

另外三条规则：测试文件放在插件目录里任何位置都行，文件可以 import 你 mod 自己的文件和同目录的 `.ts` 辅助文件，所以纯函数（比如一个游戏的规则）不用测试套件也能做单元测试；跑测试的 shell 里你自己的 mod 加载不了，命令会打印一行以 `claude plugin test: hooks modules are turned off` 开头的原因，退出码为 1；一个测试默认 5 秒超时，除非测试自己设了 `timeoutMs`。

排障先懂机制：模块或某个 hook 失败时，Claude Code 跳过它，会话继续，所以坏掉的 mod 看起来和什么都没做的 mod 一模一样。第一步永远是 `claude plugin validate ./first-mod`，不开会话就能查出拼错的事件名、坏的清单、读不了的模块。第二步找那一行点名你的 mod 的提示：用 `--plugin-dir` 启动或开了热重载的交互会话写在 transcript 的灰字里，其它交互会话要 `claude --debug` 启动看 debug log，带 `--plugin-dir` 的 `claude -p` 写在 stderr。

| 症状或提示 | 原因 | 解法 |
| :- | :- | :- |
| mod 加什么都不出现 | 版本低于 v2.1.287 | 升级 |
| 日志有 `hooks module <名字> not loaded: ...` | 冒号后是原因：组织关了（`disableAllHooks in managed settings`）、和别的插件重名（`another plugin of that name loads first`）、`--bare` 启动等 | 对照原因改 |
| `validate` 通过，但没有 `hooks` 行 | `hooks/hooks.json` 没有 `modules` 键 | 加上 `"modules": ["./register.js"]` |
| `hooks module did not load:` 带文件和行号 | 语法错误，或顶层代码抛错 | 修好后运行 `/reload-plugins` |
| `code nested too deep to scan: more than 2000 scopes` | 嵌套太深，或 import 链太长 | 改浅 |
| 某个目录里一个 mod 都不加载 | 还没回答这个目录的信任提示 | 在该目录用 `claude` 启动并接受 |
| `<mod 名>: tool.call hook skipped: threw Error: boom` | hook 抛错、超时、或返回形状不对 | 修错误，debug log 里每次都有 |

表里的前几行说的是 mod 没加载，另有一个不用装任何 mod 就能做的检查：在一个没有 mod 的目录里运行 `claude plugin test`，它打印的消息告诉你当前环境让不让 mods 加载。

| 消息里有 | 意思 |
| :- | :- |
| `no hooks module to load` | mods 能加载，只是这个目录里没有可测的 mod |
| `hooks modules are turned off here` | 有设置挡住了你的 mods：你自己设置里的 `disableAllHooks`，或者组织的策略 |
| `hooks modules are turned off in this process: the rollout switch served off` | Anthropic 远程关掉了已安装的 mods |
| `hooks modules are turned off in this process: the rollout switch was saved off by an earlier session` | 命令用了更早的会话存下的值，可能已经过期。启动一次 `claude` 刷新它，再运行命令 |

组织还可以设 `allowManagedModsOnly` 只允许它自己的 mod，这个命令不报告这种情况；那时 Claude Code 会拒绝你装的 mod，消息说明原因。

再往下是「mod 明明加载了，事情却不对」的一批症状：

| 症状或提示 | 原因 | 解法 |
| :- | :- | :- |
| 运行 mod 加的命令，回复是 `first-mod registered /tally but no command.run hook answered it` | 没有 hook 应答这条命令：模块里没有 `command.run` hook、它的 matcher 写的是别的命令、或 hook 返回了 `next(e)`。也可能是 hook 被跳过了，比如给 `$.ui.open` 传了 `focus: false` | 模块里已有这个 hook 的，找点名 `command.run` 的 `hook skipped` 行看原因；测试里运行这条命令会以同样的原因失败 |
| `first-mod was unloaded: it crashed the hooks worker` | 已安装的 mod 共用一个 worker 线程，它停止响应或崩溃，Claude Code 追到了这个 mod，比如有一个不让出线程的 hook，像永不 `await` 的循环 | 修这个 hook |
| `stopped · type a message to continue` 的 toast | 你停掉 turn 之后，mod 想自己起工作，Claude Code 没让它起 | 不用修。你的下一条消息之后 mod 可以继续起工作 |
| pane 或 band 是空的，或者显示的是 Claude Code 平时的内容 | hook 返回的树没通过校验，`hook skipped` 行点名原因，如 `a tree Pane refuses: Box prop "flexDirection" must be one of row, column, row-reverse, column-reverse` | 照原因改。原因被截断的话，写 debug log，搜 `a hook returned a tree that does not validate` 看全文 |
| `ui.render (Pane) refused:` | 这个 site 上的树超过了大小限制 | 让画在这个 site 上的 mod 返回更小的树 |
| `<Input> needs a key`、`is drawn twice; each takes its own key` | 元素没有有效的 `key`，或两个元素共用一个 | 给每个元素自己的非空字符串 `key` |
| 热键没反应 | pane 或 band 没有键盘焦点；按钮在折叠的 band 里；另一个 mod 在 band 里的行用了同一个热键，终端里两个按钮都不响应；或者在 VS Code 扩展里，那里按钮没有热键 | 按 Ctrl+X 再按 Tab，或全屏渲染下点击；展开 band；逐个关掉其它画 band 的 mod 找出冲突的那个，改自己的热键或请对方改 |
| toast 不出现 | 有 pane 带着 `holdToasts` 开着；经典渲染器下 toast 在 prompt 下面靠右，只是一行；全屏渲染下同一时间最多画三个 toast，多出来的没画就到时了 | 关掉那个 pane 结束挂起；几条消息放进一条 toast |
| 改了一个已安装的 mod，改动不生效 | Claude Code 跑的是已安装版本的缓存副本 | 用 `--plugin-dir` 指向工作副本开发，保存即重载 |
| 值在模块重载后回到默认 | 模块顶层的变量每次重载都重新初始化 | 放进 `$.state` 或 `$.store` |
| `/clear`、`/resume`、`/branch` 之后值被重置，或存下的值被默认值覆盖 | 这三条命令把 `$.state` 重置为默认值，而 `session.start` 不再触发 | 在 `classic.SessionStart` hook 里重新加载存下的值 |

**debug log**。mod 加载或被拒绝、hook 失败、结果被拒绝，debug log 里各有一行，transcript 里什么都没有时就去那里找。写一份用 `claude --debug`，或用 `--debug-file` 指定写到哪，另开一个终端跟着看：

```bash
claude --debug-file ./mod-debug.log --plugin-dir ./first-mod
tail -f ./mod-debug.log | grep first-mod
```

加载成功的 mod 有一行点名它并列出它处理的事件，用 `--plugin-dir` 加载的 mod 名字后面带 `@inline`：

```text
hooks module first-mod@inline loaded (worker, environment 2, tier user); events: session.start,tool.call,command.run,ui.render
```

想往 log 里写自己的行，调 `$.ui.log` 时带第二个参数，如 `$.ui.log('message', { to: 'debug' })`；不带第二个参数，`$.ui.log` 是往 transcript 里加一行灰字。

加载、查看、测试 mod 的命令，一半在 shell 里跑，一半在提示符下跑：

| 命令 | 作用 |
| :- | :- |
| `claude plugin validate <directory>` | 读插件的清单和 hooks module，报告错误、它处理的事件和它调用的 mods API 方法。`--strict` 把警告当错误，`--json` 输出机器可读的报告 |
| `claude plugin test [directory]` | 跑目录下所有以 `.test.ts` 或 `.test.tsx` 结尾的文件，不给目录就跑当前目录。有测试失败时退出码为 1 |
| `claude --plugin-dir <directory>` | 为一次会话加载一个插件目录，保存时重载它的 hooks module。重复这个参数可以加载多个 |
| `/plugin` | 有非内置的 mod 加载时，在 tab 下面显示一行，如 `1 mod active · first-mod` |
| `/reload-plugins` | 运行时重载插件 |

## 动态工作流

一个 dynamic workflow 是一段 JavaScript 脚本，一次编排很多 subagent。你描述任务，Claude 写脚本，runtime 在后台执行，会话保持可响应。所有付费套餐、Anthropic API、Amazon Bedrock、Google Cloud 的 Agent Platform、Microsoft Foundry 上可用；Pro 套餐在 `/config` 的 Dynamic workflows 行打开。

| | Subagents | Skills | Agent teams | Workflows |
| :- | :- | :- | :- | :- |
| 谁决定下一步 | Claude，一轮一轮 | Claude，按 prompt | lead agent | 脚本 |
| 中间结果放在哪 | Claude 的上下文窗口 | Claude 的上下文窗口 | 共享的任务列表 | 脚本变量 |
| 规模 | 每轮几个委派任务 | 同左 | 少量长时间运行的同伴 | 每次几十到几百个 agent |
| 被打断时 | 整轮重来 | 整轮重来 | teammates 继续跑 | 可在同一会话内恢复 |

差别在**计划放在哪**：前三种里 Claude 是编排者，每个结果都进上下文窗口；工作流把循环、分支和中间结果放进脚本，Claude 的上下文里只留最终答案，还能让独立的 agent 互相审查对方的发现再上报。适合：一个对话协调不过来的 agent 数量、全代码库的 bug 排查、几百个文件的迁移、需要来源互相印证的调研。

最快的体验是内置的 `/deep-research`：从几个角度并行搜索，交叉核对来源，返回带引用的报告，没通过核对的结论已过滤；它需要 WebSearch 工具可用。运行中用 `/workflows` 看进度，`p` 暂停，`x` 停掉，`s` 把这次运行的脚本存成命令。

给自己的任务写工作流：在 prompt 里带上关键词 `ultracode`，或运行 `/effort ultracode` 让 Claude 给每个实质任务都规划一个工作流。关键词只改变 Claude **组织工作的方式**，工具调用照样过权限检查和沙箱；而且只在**人亲手输入**时才算数，`-p` 传进来的、scheduled task 的、webhook 负载和 PR 评论都不会触发。不想触发：把词放进反引号，或在 `/config` 里关掉 **Ultracode keyword trigger**。

**跑一遍，每一步会看到什么**。以 `/deep-research` 为例。带上问题运行它，比如 `/deep-research What changed in the Node.js permission model between v20 and v22?`，它从几个角度并行搜索，抓取并交叉核对找到的来源，合成一份带引用的报告。Claude Code 先问你要不要允许这次工作流，选 **Yes** 继续。运行在后台开始，`/workflows` 打开进度视图，里面是每个阶段和它的 agent 数，钻进去能看到各个 agent 和它们各自的发现；输入框下面的任务面板里也有一行进度摘要，按向下箭头聚焦它，回车展开。运行结束，报告出现在会话里，每条结论标了来源，没通过交叉核对的已经过滤掉；核对 agent 没法核对某条结论时（比如撞上限流或 API 错误），报告把这条列为未核对，而不是算成被推翻。

每次运行前的批准提示给四个选项。**Yes, run it** 开始。**Yes, and don't ask again for `<name>` in `<path>`** 开始，并且以后在这个项目里不再为这个工作流提问；这个选项只在按名字运行内置、已保存或插件里的工作流时出现，Claude 为当前任务现写的脚本没有。**View raw script** 先读脚本再决定。**No** 取消。Ctrl+G 在编辑器里打开脚本，选了 **Yes, run it** 或 **No** 之后按 Tab 可以给回答加一条评论。见不见到这个提示看权限模式：

| 权限模式 | 什么时候问你 |
| :- | :- |
| auto | 只问第一次。任何一个 **Yes** 都把同意记进用户设置，之后直接开始。ultracode 开着时完全不问 |
| 手动、accept edits | 每次运行都问，除非你为这个工作流在这个项目里选过 **Yes, and don't ask again** |
| bypass permissions | 不问，直接开始 |
| `claude -p`、Agent SDK | 不问 |

在 `claude -p` 和 Agent SDK 里，Workflow 工具调用走和会话其余部分一样的权限评估，deny 规则、ask 规则和 `dontAsk` 模式都对它生效。要让工作流在这些运行里起得来，挑一种：权限规则里加 `Workflow`（批准所有工作流）或 `Workflow(<name>)`（按名字批准一个）；用 auto 模式，由分类器审这次调用；用 bypass permissions 模式；让 `PreToolUse` hook 对这次调用返回 `"allow"`，plan 模式下只靠 hook 批准起不来，改用权限规则或宿主的批准。工作流起的 subagent 用你的权限规则，想在一次长运行里少弹提示，开始前把 agent 需要的工具加进 allow 规则。

**脚本长什么样**。你不用自己写，Claude 写。用 `/workflows` 选中想留下的那次运行，按 `s`，保存对话框里 Tab 在两个位置间切换：项目里的 `.claude/workflows/`，克隆仓库的人都能用；`~/.claude/workflows/`，你的每个项目都能用，只有你看得到（设了 `CLAUDE_CONFIG_DIR` 的话，是那个路径下的 `workflows/` 目录）。回车保存，以后运行 `/<name>`。一个小的存下来的脚本是这样：

```javascript
export const meta = {
  name: 'audit-routes',
  description: 'Audit every route handler for missing auth checks',
}

const found = await agent('List every .ts file under src/routes/.', {
  schema: { type: 'object', required: ['files'], properties: { files: { type: 'array', items: { type: 'string' } } } },
})

const audits = await pipeline(found.files, file =>
  agent(`Audit ${file} for missing authentication checks.`, { label: file }),
)

return audits.filter(Boolean)
```

主体是带顶层 `await` 的普通 JavaScript。`agent()` 起一个 subagent，`pipeline()` 对列表里的每一项各起一个，`parallel()` 同时跑一组 agent 任务并等它们全部结束；另外 `phase()` 把后面的 agent 在进度视图里归到一个标题下，`log()` 在阶段上方显示一条消息。`agent()` 在你中途停掉它或它撞上无法恢复的 API 错误时返回 `null`，`pipeline()` 把每个 `null` 留在结果数组里，所以示例最后用 `.filter(Boolean)` 把它们去掉。给 `agent()` 传 `schema`，那个 subagent 就返回符合形状的 JSON 而不是一段话。保存的工作流还能通过 `args` 参数接收输入，脚本把它当全局变量 `args` 读，比如 `Run /triage-issues on issues 1024, 1025, and 1030`，Claude 把这个列表当结构化数据传进来，脚本不用先解析。

Claude Code 加载和运行脚本时有几条硬规定，改脚本前要知道：`export const meta` 必须是第一条语句，是带 `name` 和 `description` 的纯对象字面量，里面出现变量、函数调用或展开，`/<name>` 就从 `/` 的自动补全里消失；脚本里有 `import()`，运行开始前就失败，需要库的工作放进 agent 的任务里；`Date.now()`、`Math.random()` 和不带参数的 `new Date()` 在脚本里会抛错，为的是重新启动一次运行时重复同样的 `agent()` 调用，要时间戳就通过 `args` 传。

**运行时怎么管这些 agent**。工作流 runtime 在一个和对话隔开的独立环境里执行脚本，中间结果留在脚本变量里，不进 Claude 的上下文。它的每条约束都附了一句理由：

| 约束 | 为什么 |
| :- | :- |
| 运行中途不接受用户输入 | 一次运行自己只会因为 agent 的权限提示和等待套餐限额而暂停。阶段之间要人签字的，把每个阶段拆成自己的工作流 |
| 工作流自己不能直接访问文件系统和 shell | 读写文件、跑命令的是 agent，脚本只负责协调它们 |
| 不能加载模块，含 `import()` 的脚本运行前就失败 | 脚本主体是纯 JavaScript，需要库的工作放进 agent 的任务 |
| 默认最多 16 个并发 agent，Claude Code 可用的 CPU 更少时也更少，CPU 受限的容器里同样。改这个上限，把 `CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS` 设成 1 到 256 之间的值，要 v2.1.269+ | 限制本地资源的占用 |
| 扇出时，和第一个 agent 共享 prompt cache 前缀的那些 agent，默认比它晚启动至多 5 秒 | 除第一个外，其余的都读第一个 agent 缓存好的前缀，不用各自不缓存地处理一遍 |
| 单次 `parallel()` 或 `pipeline()` 调用最多 4,096 项，更长的列表 runtime 报错拒绝 | 悄悄截断会让脚本不知道工作少了一块 |
| 一次运行总共 1,000 个 agent | 防止失控的循环 |

**停了以后哪些 agent 重跑**。Claude Code 按 agent 启动的顺序回放一次运行，每个 agent 要么交回存下来的结果，要么再跑一遍。已完成，并且它是第一个 prompt 和上一次不一样的 agent（你改了脚本，或它前面的 agent 返回了不同的东西），从它开始再跑，它后面的每个也再跑，哪怕已经完成；停下来时还在跑的，从头来；失败的，再跑，它后面的也都再跑，在 `/workflows` 里单独停掉一个 agent 算作失败。所以扇出的中间有一个失败的 agent，会让已经跑完的后面那部分重来：脚本依次起 A、B、C、D，B 失败，重启时 A 用缓存，B、C、D 重跑。暂停的运行在 `/workflows` 里选中它按 `p` 恢复；停掉的运行，让 Claude 用同一份脚本重新启动，旧 agent 的进程还没退出的，Claude Code 会拒绝，免得同一个 agent 跑两份。

成本和用量上还有三件事。agent 撞上 claude.ai 的用量限额时，运行是暂停而不是让那个 agent 失败，限额重置后不久，等着的 agent 自己再跑。这要 v2.1.271 或更新（Desktop 的 Code tab 里要 v2.1.319+），而且只在几个条件都成立时才暂停：交互式终端会话，或你在 Code tab 里启动的本地会话；claude.ai 订阅没开用量计费；`autoContinueAtUsageLimit` 开着；限额 24 小时内重置；这次运行还没等过两次。缺一条，那个 agent 就失败。agent 的输出长时间不到，它会从同一个 prompt 重来，最多重启五次，第六次还不行，`agent()` 调用就失败；要给它更多时间，在那一次 `agent()` 调用上传 `stallMs`（毫秒），如 `agent(prompt, { stallMs: 1800000 })`。一次运行排了超过 25 个 agent，或预计的 token 总量超过 150 万，任务面板里的进度行显示 `Large workflow` 警告；它只是提醒，不暂停也不限制运行，ultracode 开着时不显示。想让 Claude 写工作流时少用些 agent，在 `/config` 里选 Dynamic workflow size，或运行 `/config workflowSizeGuideline=small`：`small` 少于 5 个，`medium` 少于 10 个，`large` 少于 50 个，`unrestricted` 不给建议；默认是 `medium`，Pro 套餐在 v2.1.271+ 上默认 `small`。它是给 Claude 的建议，不是上限。

要关掉工作流：`/config` 里把 Dynamic workflows 关掉，或在 `~/.claude/settings.json` 里设 `"disableWorkflows": true`，或设 `CLAUDE_CODE_DISABLE_WORKFLOWS=1`；整个组织关，在托管设置里设 `"disableWorkflows": true`。关掉后 `/workflows`、工作流命令和 `/workflow-authoring` skill 都不可用，`ultracode` 关键词不再触发运行，`/effort` 里的 **Ultracode** 开关被移除，已经在跑的运行继续。

## Code Mode

实验性功能，默认关闭。打开后 Claude 不再一个个地请求工具调用，而是写一段 JavaScript，由 Claude Code 在你的会话里执行：一段代码可以并行跑命令、把前一次的结果用在下一次调用里，只把 Claude 需要读的那部分输出返回。

比如找文件、改一处、跑测试，Claude 可以写成这样一段代码，最后一行只把文件路径和测试输出返回给它自己：

```javascript
const files = await $`rg -l "function retryPolicy" src`.text();
const target = files.trim().split("\n")[0];
await edit(target, "maxAttempts: 3", "maxAttempts: 5");
({ edited: target, tests: $`npm test -- retryPolicy`.nothrow() });
```

对话里你看到的是工具调用而不是代码，按 `Ctrl+O` 能在 transcript viewer 里展开 **Code** 行。适合：改动在许多文件里重复、搜索结果要先过滤再给 Claude 看、几条独立命令可以同时跑。

限制要掂量：只能在终端里开着 Code Mode 恢复会话；auto 模式的分类器审的是代码，不是每次工具调用；不能后台跑的代码要等它结束，十分钟后被停掉；用不了 Remote Control、Claude in Chrome、computer use，也不能挪到 Desktop app 或转成后台会话。

要求 v2.1.323+、Claude 订阅或 Console 账号（不能经 Bedrock 等云厂商）、模型是 Opus 5.5、Sonnet 5.5、Haiku 5.5 或 Fable 5.2、终端里的交互式会话。

```bash
CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1 claude
```

也可以把 `"env": { "CLAUDE_CODE_EXPERIMENTAL_CODE_MODE": "1" }` 写进 `~/.claude/settings.json`，但项目设置文件里写的会被忽略，你克隆下来的仓库没法替你打开 Code Mode。两处有一处是 `0` 就不开。组织要禁用，在托管设置的 `env` 里设成 `"0"`。

第一次开，Claude Code 重启前会让你确认，选 **Yes, turn on Code Mode**，重启后会话顶部附近有这样一行：

```text
Code Mode (experimental) is on · this session can be resumed only with Code Mode on
```

看到别的行或者没有这一行，就是没开起来，原因在同一行里，`/status` 也显示。常见原因和对策：`it only works directly with the Anthropic API` 或 `it only works with the Anthropic API`，去掉把请求经云厂商、gateway 或自定义 `ANTHROPIC_BASE_URL` 转出去的设置；`it doesn't work with an API key helper`，去掉 `apiKeyHelper`、`ANTHROPIC_AUTH_TOKEN`，以及 `ANTHROPIC_CUSTOM_HEADERS` 里的 `Authorization` 或 `X-Api-Key` 头，然后登录或设 `ANTHROPIC_API_KEY`；`it doesn't yet work with an installed mod`，关掉那个检查工具调用的 mod；`OpenTelemetry tracing is on`，能不用 traces 的话取消 `CLAUDE_CODE_ENHANCED_TELEMETRY_BETA`、`ENABLE_ENHANCED_TELEMETRY_BETA`、`ENABLE_BETA_TRACING_DETAILED`。其余几条门槛：组织没有用 HIPAA 配置或零数据保留；用的是 Claude Code 的原生构建；Windows 上装了 Git for Windows；和 agent teams 一起用要 v2.1.326 或更新；关了 feature flag 拉取、或开了 OpenTelemetry 事件和指标的话要 v2.1.329 或更新，tracing 任何版本都要关。

**恢复会话的规矩**。以后要恢复一个 Code Mode 会话，跑 `claude --continue` 或 `claude --resume` 时 `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE` 必须还是 `1`，关着的话 Claude Code 拒绝恢复。没用 Code Mode 启动的会话，即使变量设着，恢复时也没有 Code Mode。

**权限怎么算**。权限模式决定 Claude 写的代码怎么被检查，以及代码运行时你能不能和 Claude 说话。auto 和 `bypassPermissions` 模式下，代码可以从头跑到尾不弹权限提示，没有任何模式会自动批准的动作除外。代码里的每次工具调用照旧按它的常用名字过你的 `deny` 和 `ask` 权限规则与 `PreToolUse` hook，如 `Bash` 或某个 MCP 工具名。规则和 hook 之外还有一层：auto 模式由分类器审代码，其它模式按该模式该不该问你，就每次工具调用问你。

这里是最该留心的差别：**auto 模式的分类器审的是每一块代码，不是每一次工具调用**。它看不到运行时才算出来的值，比如从搜索结果里取出来的一个路径，所以必须管住的调用要留着规则或 hook。有放行或拦截 shell 命令的 `PreToolUse` hook 的话，让它检查一条命令的每一部分，像 Bash 规则那样，Code Mode 下 `app` 目录里的一次 `git push` 到你 hook 那里可能是 `cd 'app' && git push`。要审代码本身，写一个匹配 `REPL`（运行代码的工具）的 `PreToolUse` hook，从 `tool_input.code` 读 JavaScript。想在 auto 或 `bypassPermissions` 模式下为某条命令看到提示，给它加 `ask` 规则，如 `Bash(git push *)`；想每块代码开始前先读一遍再批，加 `ask` 规则 `REPL`，提示里不含代码，按 `Ctrl+O` 展开 **Code** 行读，再按 `Ctrl+O` 回来。Bash 规则匹配的是命令文本，有没有 Code Mode，Claude 都可能用规则匹配不到的形式跑一条被拒绝的命令；不依赖命令文本的限制靠沙箱。沙箱设置只管代码跑的 shell 命令，JavaScript 本身和它的文件、网络、MCP 工具调用跑在沙箱外，要连这些一起隔离，把 Claude Code 放进容器或虚拟机。

**长时间的代码**。代码跑一个长构建或测试时，Claude 要么等它，要么让它在后台继续。等的：Claude 在代码结束后才回答，代码十分钟后被停掉，Manual 和 `acceptEdits` 模式下你在工具权限提示前花的时间不计入这十分钟，v2.1.328 之前的版本计入。后台的：你可以继续和 Claude 说话，代码最多跑两小时；要后台跑，会话得以 auto 或 `bypassPermissions` 模式启动。要停正在跑的代码，Claude 正在回答或等代码时按 `Esc`；后台代码在 Claude 答完之后停，在会话里运行 `/tasks`，选中它按 `x`，之后再看一眼 `/tasks` 里代码起的、还在跑的 subagent、shell 命令和 MCP 调用。

**检查代码的输出**。想在 Claude 读到之前检查或涂掉代码返回的东西，写一个匹配 `REPL` 的 `PostToolUse` hook，后台代码结束和代码抛错时它同样运行。`tool_response` 有 `code`、`result`、`stdout`、`stderr`、`toolsUsed` 这些字段。要改输出，把改过的副本作为 `updatedToolOutput` 返回：改 `result`、`stdout`、`stderr`、`error` 里的文字，`result` 可能缺失或为 `null`，`error` 只在代码失败或被停掉时才有；保持形状，`code`、`stdout`、`stderr` 返回字符串，`error` 返回字符串或干脆不带，形状错了 Claude 拿到的是原始输出；要藏图片和 PDF，把那个字段设成 `[]`。这个 hook 挡不住被拒绝的工具调用输入里的值，比如一条 Bash 命令，`refusedCalls` 字段会原样重复那份输入。

## advisor tool

实验性功能。让 Claude 在任务的关键时刻——定方案之前、卡在反复出现的错误上时、宣布完成之前——咨询第二个、通常更强的模型。advisor 拿到完整对话，返回指导；它在 Anthropic 的基础设施上以 server tool 的形式运行，你选哪个模型当 advisor，Claude 决定什么时候调它。只在 Anthropic API、Claude Platform on AWS、Claude Models on Google Cloud（Anthropic 托管）上可用，Amazon Bedrock、Google Cloud 的 Agent Platform、Microsoft Foundry 上不可用。

| 开法 | 用法 |
| :- | :- |
| `/advisor` 命令 | `/advisor` 打开选择器；`/advisor opus` 直接设；`/advisor off` 关掉 |
| `advisorModel` 设置 | `"advisorModel": "opus"` |
| `--advisor` 启动参数 | `claude --advisor opus`，只管这一次会话 |

`/advisor` 选中的模型写进用户设置的 `advisorModel`，跨会话保留，命令回显 `Advisor set to` 和 advisor 的模型名。没有终端选择器的地方它也能用：`-p` 的非交互模式、Agent SDK、Desktop app、Remote Control，要 v2.1.260 或更新，在那里不带参数的 `/advisor` 打印当前的 advisor 模型和它接受的别名。会话启动后有一行通知：`Advisor Tool (experimental) is on and may use more tokens · /advisor`。

三种情况会让设好的 advisor 不生效。组织的 `availableModels` 白名单不包含它：Claude Code 不调它，换一个允许的模型。当前主模型不支持它：Claude Code 照样保存，等你用 `/model` 切到兼容的主模型后才启用。API 已经在当前对话里拒绝过这个搭配：它一直关着，直到 `/clear` 或 `/compact`，换了模型也一样。`--advisor` 启动时遇到主模型不支持、要的模型当不了 advisor（如 Haiku 4.5）、白名单不包含它，Claude Code 直接带错误退出；后台会话不退出，不带 advisor 启动。

硬规则：advisor 的能力排名必须不低于主模型。Sonnet 5.5 主模型可以配 Fable、Opus 5 或更新、Sonnet 5.5；Opus 5 主模型可以配 Fable、Opus 5 或更新；Fable 5.2 只能配 Fable 5.2。完整搭配表见官方页。别名 `fable`、`opus`、`sonnet` 解析到内置默认版本，也可以写完整模型 ID。Haiku 4.5 能调 advisor，但当不了 advisor。

完整的搭配表，从排名最低的主模型排到最高：

| 主模型 | 可接受的 advisor |
| :- | :- |
| Haiku 4.5 | Fable、Opus、Sonnet、Haiku 5.5 |
| Sonnet 4.6 | Fable、Opus、Sonnet、Haiku 5.5 |
| Opus 4.6 | Fable、Opus、Sonnet 5 或更新、Haiku 5.5 |
| Sonnet 5 或 Haiku 5.5 | Fable、Opus 4.7 或更新、Sonnet 5 或更新、Haiku 5.5 |
| Opus 4.7 或 Opus 4.8 | Fable、Opus 4.7 或更新、Sonnet 5.5 |
| Sonnet 5.5 | Fable、Opus 5 或更新、Sonnet 5.5 |
| Opus 5 或 Opus 5.5 | Fable、Opus 5 或更新 |
| Fable 5 | Fable 5.2、Fable 5.1 或 Fable 5 |
| Fable 5.1 | Fable 5.2 或 Fable 5.1 |
| Fable 5.2 | Fable 5.2 |

版本门槛：Fable 5.2 要 v2.1.321 或更新，Fable 5.1 要 v2.1.257 或更新，Fable 模型还要有 Fable 的使用权限；Opus 4.7 或 Opus 4.8 当主模型、配 Sonnet 5.5 要 v2.1.287 或更新；Haiku 5.5 无论当主模型还是当 advisor 都要 v2.1.293 或更新。subagent 继承配好的 advisor，并按它自己的模型做同样的搭配检查。

搭配校验做两遍，Claude Code 发请求前一遍，API 再做一遍。advisor 排名低于主模型，Claude Code 不把它挂到主模型的请求上，`/advisor` 的输出和一条通知会说明，自身模型满足搭配的 subagent 照样能用 advisor。Claude Code 挂上了而 API 拒绝这个搭配，就是前面说的那种静默：不带 advisor 重发那次请求，对话继续。主模型或 advisor 是 Claude Code 不认识的模型，advisor 不挂上。

适合长的多步任务：大多数 turn 是例行公事，但方案质量决定结果。短任务、或每个 turn 都要最强模型的活，直接换主模型。坑：API 拒绝搭配时，Claude Code 不带 advisor 重发请求，对话继续，**你看不到错误**，只是没有 advisor 调用，换 `/advisor` 要 `/clear` 或 `/compact` 之后才生效。

**怎么用才划算**。Claude 决定什么时候调 advisor，倾向在定方案之前、同一个错误反复出现时、宣布完成之前调，但时机是模型驱动的，不是规则。你可以在 prompt 里直接要求一次咨询，比如 `consult the advisor before you continue`；没有设置能限制或强制 advisor 调用，想让它多调或少调，在指令里说。调用时 transcript 里有一行 `Advising`，带 advisor 的模型名，结果回来后这一行说明情况。**Reviewed** 是 advisor 看过了，它给了可读的指导时按 `Ctrl+O` 读。**Declined** 是它这次不给建议，行上是 `Advisor declined to advise on this request`。**Unavailable** 是调用失败，行上是 `Advisor unavailable (<error_code>)`。Claude 一般照着指导做，但自己的证据和某条具体说法矛盾时不盲从：建议的步骤试了失败，或文件内容和建议对不上，它会把冲突摆出来。

账要这么算：每次调用，advisor 模型都要读一遍整个对话，所以在主模型的用量之外，再按 advisor 模型的费率花 token。API 计费的，按 advisor 模型的输入和输出费率付；订阅套餐的，计入套餐的用量限额。但 advisor 只在决策点被调，不是每一轮，所以「快的主模型加一个更强的 advisor」通常比全程用更强的模型便宜。缓存上：会话中途开或关 advisor 不会让主模型的 prompt cache 失效，和换模型不一样；advisor 返回的指导作为 transcript 的一部分，在后面的轮次被缓存；advisor 模型自己读对话的那部分不缓存，每次调用都从头处理整个 transcript。

它和另外三种「请第二个模型」的办法怎么选，看你要强模型在什么时候出场：

| 办法 | 更强的模型什么时候运行 | 怎么开始 |
| :- | :- | :- |
| advisor tool | 任务进行中的决策点 | Claude 需要指导时调它 |
| `opusplan` | plan 模式期间（`availableModels` 允许的话），执行时切到 Sonnet | 你进入 plan 模式 |
| 设了 `model` 的 subagent | 整个委派出去的子任务 | Claude 委派，或你调用那个 subagent |
| `/model` | 从下一次请求起 | 你换模型 |

要整个停用，设 `CLAUDE_CODE_DISABLE_ADVISOR_TOOL=1`：`/advisor` 命令不可用，配好的 `advisorModel` 被忽略，`--advisor` 参数被接受但没有效果。另外两条可用性条件：除非在 Claude Platform on AWS 或 Claude Models on Google Cloud（Anthropic 托管）上，advisor 需要从 Anthropic 拉一个 feature flag，设了关掉拉取的变量（如 `DISABLE_TELEMETRY`）的会话拿不到它；经 LLM gateway 时能不能用，看 gateway 是否把请求原样转给 Anthropic API。

## fast mode

`/fast` 给支持的模型换一套更快的 API 配置：最高快 2.5 倍，单价更高，模型和质量不变。Anthropic API 上支持 Fable 5.2 和 Opus 5.5（已正式可用），Opus 5 和 Opus 4.8（研究预览），不支持 Sonnet 和 Haiku。

| 模型 | 输入（美元 / MTok） | 输出（美元 / MTok） |
| :- | :- | :- |
| Fable 5.2 | 16 | 80 |
| Opus 5.5 | 8 | 40 |
| Opus 5 | 10 | 50 |
| Opus 4.8 | 10 | 50 |

Opus 4.8 的 fast mode 在 2026-10-30 弃用、2026-11-30 移除，之后要么用 `/model` 切到 Opus 5.5（要 v2.1.280+），要么 `/fast off`。

开法：运行 `/fast`，按空格切换，回车确认；Claude 正在工作时也能切，下一轮开始生效。也可以在用户设置里写 `"fastMode": true`。订阅用户的 fast mode 只走 usage credits，不占套餐的速率限制。

几个细节。当前模型不支持 fast mode 时打开它，Anthropic API 上 Claude Code 会切到 Opus，v2.1.280 起默认是 Opus 5.5，v2.1.280 之前从 v2.1.219 起默认 Opus 5；关掉时留在当前模型，想换模型用 `/model`。提示是 `Fast mode ON`，开着的时候 prompt 旁边有个小图标 `↯`。Fable 5.2 上的 fast mode 要 v2.1.321 或更新。`-p` 的非交互模式里，`/fast` 只在启动时 `--settings` 里带了 fast mode 的会话中可用，如 `claude -p --settings '{"fastMode": true}'`，切换只管这一次会话，不存成默认，这个形式要 v2.1.205 或更新。云会话里输入 `/fast on`，同样只管那个会话。

成本上有一条必须记住：**第一次在对话里开 fast mode，整个对话上下文都按 fast mode 的未缓存输入价重算一遍**。它和标准速度各有一套缓存，每切一次都有部分对话要按未缓存重读，所以想开就在会话一开始开。它和 effort 不是一回事：fast mode 质量不变、延迟更低、成本更高；更低的 effort 是思考时间更少，复杂任务上质量可能下降。交互式的快速迭代和现场调试开 fast mode，长时间自主任务、批处理和 CI 用标准速度。两者可以叠加：直截了当的任务上，fast mode 配更低的 effort，速度最快。

**花在哪、怎么看**。先运行 `/status`：有 `Login method` 行（如 `Claude Max account`）是订阅登录，有 `API key` 行则记在 Claude Console 的组织上。Pro、Max、Ultra 的 fast mode 花的是 usage credits，到 claude.ai 的 **Settings > Usage** 看 **Usage credits** 一栏本月花了多少，这个数包含 fast mode 但不单列。Team 和 Enterprise 由组织从它的 usage credits 里付，自己的花费用 `/usage` 看。Claude Console 和其余 API 用量一起付，在 Console 的 Usage 和 Cost 页把 **Group by** 选成 **Speed**，就把 fast mode 和标准速度分开了，选的日期范围里有 fast mode 用量时才出现这个选项。

想每个会话都从不带 fast mode 开始，在任何设置文件里设 `"fastModePerSessionOptIn": true`，之后每个会话用 `/fast` 自己开，适合多会话并行、要控制成本的组织；用户的偏好照样保存，去掉这个设置就回到默认的跨会话保留。托管设置里设了它，`/fast on` 只在交互式终端会话里有效，其它地方（非交互模式、VS Code 扩展、云会话）都被拒绝，提示组织关了 fast mode。撞上 fast mode 自己的限流时它自动退回标准速度，`↯` 图标变灰表示冷却中，你按标准速度和价格继续干活，冷却结束自动重新打开；不想等就再运行 `/fast` 手动关掉。usage credits 中途用光时，Claude Code 把每个被拒的 fast mode 请求按标准速度重试，交互式会话里提示 `Fast mode disabled · Out of usage credits` 并把 fast mode 关掉，偏好在，再运行 `/fast` 就能开回来。整个停用设 `CLAUDE_CODE_DISABLE_FAST_MODE=1`。

## 踩坑

- **症状**：hook 写错了，危险命令却照样跑了。**原因**：hook 抛错或超时，Claude Code 跳过它，事件照常往下走。**解法**：拦截类的 hook 加 `.catch` 处理器。
- **症状**：扣住了工具结果，文件却已经变了。**原因**：`await next(e)` 之后才返回 `{ deny }`，工具早就执行完了。**解法**：要拦就在调 `next` 之前返回。
- **症状**：注册一个命令之后，同一个 `session.start` 里注册的工具全没了。**原因**：命令名和内置的重名，`$.command.register` 抛错，整个 hook 被跳过。**解法**：命令注册放在 hook 最后，或包 `try` 和 `catch`。
- **症状**：`$.ui.open` 跑了，pane 没出现。**原因**：pane 是 mod 自己打开的（定时器、`turn.start` hook），而终端不到 144 列。**解法**：从命令或按钮打开，任何宽度都会出现；或者看返回值里的 `isPlaced`。
- **症状**：开发时每存一次盘，pane 上的计数就归零。**原因**：`--plugin-dir` 加载的目录有变化就重载模块，顶层变量重新初始化。**解法**：要扛过重载的值放 `$.state`，要跨会话的放 `$.store`。
- **症状**：pane 里的热键按了没反应。**原因**：pane 或 band 没有键盘焦点；按钮在折叠的 band 里；或者另一个 mod 在 band 里的按钮用了同一个热键。**解法**：打开 pane 时带 `focus: true`，或按 Ctrl+X 再按 Tab；按 Ctrl+X 再按 Ctrl+A 展开 band；逐个关掉其它画 band 的 mod 找出冲突，换热键。
- **症状**：`/clear` 之后 pane 显示的是默认值，下一次保存把以前存的值盖掉了。**原因**：`/clear`、`/resume`、`/branch` 把 `$.state` 重置为默认值，而 `session.start` 不再触发，存下的值没有重新加载。**解法**：在 `classic.SessionStart` hook 里再加载一次。
- **症状**：自己装的 mod 里，挂在 `classic.Stop` 这类事件上的 hook 一次都不跑。**原因**：内置 guard 加载的地方，你装的 mod 里挂在 settings hook 事件上的 hook 不运行。**解法**：要让它跑，让组织管理员把这个 mod 装成组织自己的 mod。
- **症状**：开了 ultracode 之后，同样的请求 token 多了、更慢，更早撞上会话或周限额。**原因**：每个实质任务都规划工作流，一次请求可能连着变成几个工作流，一个理解代码、一个改、一个验证。**解法**：回到例行工作时运行 `/effort ultracode off`。
- **症状**：`claude --resume` 拒绝恢复某个会话。**原因**：那是用 Code Mode 启动的会话，而这次启动没带 `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1`。**解法**：设成 `1` 再恢复。
- **症状**：工作流扇出的中间一个 agent 失败，重启后它后面已经跑完的 agent 全都重跑。**原因**：重启按启动顺序回放，失败的 agent 之后的每个都再跑；在 `/workflows` 里单独停掉一个 agent 也算失败。**解法**：没有跳过它们的开关，停单个 agent 之前先想清楚，预计要反复重启的扇出一开始就切小一点。

## 接下来读什么

- **[Hooks](./07-Hooks.md)**：settings hook 的事件表、stdin JSON 和 `PreToolUse` 的决定值。mod 的 `classic.*` 事件用的就是同一套 stdin JSON；想让拦截在 hook 失败时也成立，那篇的 `onFailure` 和本章的 `.catch` 处理器是两处对应的设置。
- **[Subagent](./08-Subagent.md)**：工作流编排的工人就是 subagent，它的 frontmatter、并发上限和并行方式在那里。
- **[Plugins](./11-Plugins.md)**：mod 是插件的一种。清单、marketplace、安装和更新这些插件层面的内容都在那篇，本章没有重复。
- **[设置与权限](./14-设置与权限.md)**：权限规则怎么写，`settings` 里各键的含义。`tool.check` 返回的 `allow` 哪些决定改不了，以官方 permissions 页讲规则、hook、mod 优先级的那一节为准。
- **[上下文与成本](./19-上下文与成本.md)**：prompt cache 的 TTL 和断点、`/usage`、降本策略的系统讲法。本章里 `$.model.complete` 的缓存、fast mode 的两套缓存、工作流的缓存扇出，都只是它的几个切片。
- **[企业部署与管控](./25-企业部署与管控.md)**：托管设置怎么下发，那一篇的 mods 一节说「键名以官方 mods 管理页为准」的开关，就是本章的 `allowManagedModsOnly`；`prependPlugins`、`disableAllHooks`、`disableWorkflows` 也都从那里管。
- **[界面定制与终端适配](./27-界面定制与终端适配.md)**：另一头的键位。pane 和 band 用到的 `Ctrl+X` 系列按键是 Claude Code 的键位，那一篇讲 `keybindings.json` 和各上下文的动作；mod 的 `Image` 元素在 tmux 里要的两行配置也在那里。

## 参考来源

- Claude Code 官方文档 Mods 各页（2026-11-24 核实）：[overview](https://code.claude.com/docs/en/plugins/mods/overview.md)、[create](https://code.claude.com/docs/en/plugins/mods/create.md)、[reference](https://code.claude.com/docs/en/plugins/mods/reference.md)、[interface](https://code.claude.com/docs/en/plugins/mods/interface.md)、[events](https://code.claude.com/docs/en/plugins/mods/events.md)、[api](https://code.claude.com/docs/en/plugins/mods/api.md)、[test](https://code.claude.com/docs/en/plugins/mods/test.md)、[troubleshoot](https://code.claude.com/docs/en/plugins/mods/troubleshoot.md)
- Claude Code 官方文档（2026-11-24 核实）：[dynamic workflows](https://code.claude.com/docs/en/workflows.md)、[Code Mode](https://code.claude.com/docs/en/code-mode.md)、[advisor tool](https://code.claude.com/docs/en/advisor.md)、[fast mode](https://code.claude.com/docs/en/fast-mode.md)

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。

