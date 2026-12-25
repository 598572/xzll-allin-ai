# Command（自定义命令）

> **自定义斜杠命令**，把一段固定 prompt 绑到一个 `/名字` 上。同名自定义命令会**覆盖内置命令**。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md) | Skill 对比见 [05-Skill](./05-Skill.md)
>
> 基于 **英文版 [opencode.ai/docs/commands/](https://opencode.ai/docs/commands/)** 全文核对（首次 2026-08-27，最近一次 2026-11-26，按 V2 的 Commands 页），版本以官方为准。
>
> **2026-11-24 复核**：对照 V2 的 CLI 命令页、Provider accounts 页和 Skill 页，新增三块 V2 内容：`opencode run` 非交互替代、与 V2 Skill 的分工对照、排查用的 CLI 命令。
>
> **2026-11-26 复核**：V2 官方缓存里有 Commands 页，「命令定义」各节（文件位置、Markdown 与 JSON 两种写法、字段表、占位符、`subagent`、加载与覆盖内置命令）已按它逐条重核，并对照了 Migrate from V1 页的 Commands 一节和 Config 页的 `commands` 示例。和旧稿相比有五处变化：配置里的段名由 `command` 改为 `commands`；正式字段名是 `subagent`，`subtask` 只是仍被接受的旧名；`model` 可以带 `#variant`；模板里的 `@path` 不展开；V2 的 Commands 页不再列出内置命令的名字。

先说你什么时候会想要它：**「跑一遍测试并把失败总结出来」「按我们团队格式生成 commit message」——这些话你每天都要打**。写成 `/test`、`/commit`，一敲就执行，还保证每次用的是同一个标准模板。

**是什么**：**自定义斜杠命令**，把一段固定 prompt 绑到一个 `/名字` 上，在 TUI 里一敲就执行。V2 的 Commands 页开头的例子：建一个 `.opencode/commands/review.md`，正文写 `Review $ARGUMENTS for bugs and missing tests.`，它就成了 `/review`；敲 `/review src/auth.ts`，OpenCode 把 `Review src/auth.ts for bugs and missing tests.` 作为一条用户 prompt 提交。同名自定义命令会**覆盖内置命令**。

**为什么需要**：重复任务（「跑测试并总结失败」「按我们规范生成 commit message」「导出本次会话」）写成 command，避免每次手敲长 prompt。更要紧的是**一致**：模板固定，每次给模型的话一字不差，结果才可比。

**先分清两种斜杠命令**。TUI 里输入 `/` 会列出斜杠命令，其中一类是程序自带的**内置命令**，V2 的 TUI 页点名的常用内置命令有 `/new`、`/sessions`、`/models`、`/agents`、`/undo`、`/redo`、`/editor`；另一类是你自己写的**自定义命令**。V2 的 Commands 页只说了同名的自定义定义可以替换内置命令，没有列出哪些内置命令可被替换。本文讲的是自定义命令。

两类要分开，因为来源不同。自定义命令是磁盘上的文件或配置里的条目，你放一个才有一条。内置命令是程序自带的，不用你写。V2 的 Commands 页说，后加载的来源会替换先加载的同名命令，自定义定义也能替换内置命令。所以起名前先在 TUI 里敲 `/` 看一眼现有列表，避开已有的名字。

## 命令文件放哪（2026-11-26 按 V2 复核）

文件名就是命令名，`test.md` 对应 `/test`：

| 类型 | 路径 |
|---|---|
| 全局 | `~/.config/opencode/commands/test.md` |
| 项目级 | `.opencode/commands/test.md` |

目录用复数 `commands/`。单数 `command/` 是旧写法，V2 仍然会发现它，但新文件一律放进 `commands/`，也就是 `.opencode/commands/<名字>.md`。只认 `.md` 文件，别的后缀不会被发现。

这两行回答的是「谁能用这条命令」。选之前先问：这件事只和我有关，还是团队的约定。

只和你有关的，比如你习惯的某种总结格式，放全局目录，换项目也带着走。团队的约定，比如 commit message 的格式，放项目目录：它随仓库走，同事拉下代码就有了，改了也有 diff 可查。放反了两头都难受。团队格式躺在你的全局目录里，同事用不上，标准只存在于你一台机器上。你个人的习惯混进项目目录，会进每个人的命令列表，还容易被当成团队规范。

文件名就是命令名，这带来两个后果。往 `commands/` 里放一个 `.md`，就是注册了一条命令，别拿它当草稿箱。改命令名只能改文件名，用惯了旧名字的同事会突然找不到它。

文件名前面还能带目录。子目录的路径会变成命令名的一部分，各级目录用 `/` 连起来：`.opencode/commands/team/review.md` 对应的命令是 `/team/review`，带上参数就是 `/team/review src/auth.ts`。所以子目录是用来分组的，把一组相关的命令收进同一个目录，敲的时候先打组名。

V2 的 Config 页还写了第三个位置：系统配置目录（macOS 是 `/Library/Application Support/opencode`，Linux 是 `/etc/opencode`，Windows 是 `%ProgramData%\opencode`）。它和全局目录一样会加载 `commands/`，对机器上的每个用户生效，官方的示例是 `/etc/opencode/commands/release.md`。

## 模板怎么变成 prompt（机制推导）

下面这条链路是按 V2 的 Commands 页各节的说法推出来的，帮你判断问题出在哪一环：

1. **触发**：TUI 里输入 `/名字 参数…`。
2. **渲染**：占位符换成实参，`` !`command` `` 用配置的 shell 在当前项目位置执行、输出嵌进文本。模板里没有占位符而你带了参数，参数接在空一行之后。`@path` 在模板里不展开，就是普通文字。到这里得到一段完整的 prompt。
3. **选执行者**：`agent` 决定谁来干，`model` 决定用哪个模型。都不写就沿用当前会话的；只写 `agent` 不写 `model`，所选 agent 配了模型就用它的。
4. **分发**：`subagent` 决定留在当前会话，还是进后台子会话。
5. **执行**：prompt 交给模型，之后的流程和你手敲一样。

设计上命令只是一座「prompt 工厂」，自己不带状态。所以命令能做的事等于你手敲 prompt 能做的事，它只保证每次一字不差。渲染在先、执行在后，意味着`` !`command` `` 的输出**在你看到 prompt 之前**就已经定了，模型改不了它，你也拦不住它进上下文。

这条链路里，第 2 步是分水岭。它之前的事由 OpenCode 做，结果是确定的：占位符换成什么、shell 命令输出什么，都不归模型管。它之后的事才交给模型。所以一条命令结果不对，分两步问。先问「模型拿到的那段 prompt 对不对」，看模板和占位符。再问「模型执行得对不对」，看 `agent`、`model` 和正文的措辞。

命令不带状态还有一层意思：每次触发都从模板重新渲染，`` !`command` `` 也每次重新执行，代码一行没动也会再跑一遍。

## 字段表（2026-11-26 按 V2 复核）

这张表回答的是「一条命令由谁、用什么模型、在哪里执行」。Markdown frontmatter 和 JSON 条目接受同一套字段，只有 `template` 例外：JSON 里必须写，Markdown 里由正文提供。除 `template` 外都可以不写：不写 `agent` 就用当前的 agent，不写 `model` 就按「所选 agent 配了模型用它的，否则用调用时激活的模型」来选，`subagent` 不写时只有所选 agent 是 `mode: subagent` 才进子会话。所以填法是不确定的就留空。每多写一个字段，这条命令就和当前会话多脱钩一分，你换了 agent 或模型，它不会跟着变。

| 字段 | 类型 | 必需 | 默认值 | 取值 | 何时用 |
|---|---|---|---|---|---|
| 正文 | string | 是 | 无 | 模板文本 | `.md` 写法里正文本身就是模板，不是 frontmatter 字段 |
| `template` | string | JSON 写法里必需 | 无 | 模板文本 | 只在 `opencode.json(c)` 的 `commands` 段出现；别写进 Markdown frontmatter |
| `description` | string | 否 | 无 | 一句话 | 命令列表和发现时显示的文字 |
| `agent` | string | 否 | 当前 agent | agent ID，如 `build` | 换一个 agent 来干 |
| `subagent` | boolean | 否 | 不写时，所选 agent 是 `mode: subagent` 才用子会话 | `true` / `false` | `true` 在后台子会话里跑；`false` 强制留在当前会话。见下文专表 |
| `subtask` | boolean | 否 | 同 `subagent` | `true` / `false` | `subagent` 的弃用别名，新写法用 `subagent` |
| `model` | string | 否 | 不写时先看所选 agent 的模型，再沿用调用时激活的模型 | `provider/model` 或 `provider/model#variant` | 这条命令固定用更便宜或更强的模型 |

Markdown frontmatter 和 JSON 条目接受同一套字段。`template` 别写进 Markdown frontmatter，去掉首尾空白的正文就是它。

三个字段各自什么时候值得写。`agent` 用在这件事该换一个角色来干，V2 的 Commands 页里，计划类的 `/plan` 命令写的是 `agent: plan`，审计类的命令交给了 `general`。`model` 用在这类活值得固定一个模型：写 commit message 这种杂活，固定用便宜的就够，不必每次手动切。代价是它不再跟着你会话里的切换走。`description` 不影响执行，只影响你和同事能不能在列表里一眼认出它，团队共用的命令别省。

`model` 的值别凭记忆写。先跑 `opencode models`，它列出所有可用模型，再按 `provider/model` 的格式填，要指定 variant 就在后面接 `#variant`。

## 占位符（2026-11-26 按 V2 复核）

模板是写死的文字，占位符是上面留的洞。这张表按数据从哪来分两类：从你这来的是 `$ARGUMENTS` 和 `$1`、`$2` 这些位置参数，触发命令时跟在名字后面；从 shell 来的是 `` !`command` ``，渲染时现跑现取。

| 占位符 | 含义 |
|---|---|
| `$ARGUMENTS` | 命令后的完整参数串，按输入原样代入 |
| `$1` `$2` `$3` ... | 解析后的位置参数；单引号或双引号把多个词括成一组，引号本身被去掉 |
| `` !`command` `` | 注入 shell 命令输出，用配置的 shell 在当前项目位置运行，输出成为 prompt 的一部分 |

`$ARGUMENTS` 是**一整个字符串**，命令后的参数串按你输入的原样代入，不是数组。要逐个取用就写 `$1` `$2`。

拿官方的 `/check` 看位置参数怎么对位。模板写 `Check $1. Focus on $2.`，运行时输入 `/check src/auth.ts "error handling"`，`$1` 是 `src/auth.ts`，`$2` 是 `error handling`。第二个参数里有空格，官方示例用引号把它括成一组，引号本身被去掉；单引号、双引号都行。

位置参数还有两条规则。编号最大的那个占位符会吃掉它对应的参数和后面的全部内容：模板写 `Compare $1 with $2.`，敲 `/compare api stable branch`，OpenCode 提交的是 `Compare api with stable branch.`。缺的位置补成空字符串。

`$ARGUMENTS` 和 `$1` 怎么选，看参数有没有结构。「文件名加目录名」这种槽位固定的，用 `$1` `$2`，每个槽的含义由模板写死，最后一个槽吃掉剩余的全部内容。「一段报错信息」「一个问题」这种本来就是一整句话的，用 `$ARGUMENTS`：它按你输入的原样代入，引号也原样保留；位置参数则会先解析，引号被当成括组的符号去掉。选错的症状很直接：该用 `$1` `$2` 的用了 `$ARGUMENTS`，模型得自己猜哪段是文件名。

`` !`command` `` 走的是「渲染时取，取完就嵌进去」。它的输出在模型开始工作之前就已经是 prompt 的一部分，模型不用再花一轮工具调用去跑，也不会漏看。代价是每次触发都全量带进去，命令输出有多长，上下文就涨多少。

### 没有占位符时的兜底（Fallback）

模板里既没有 `$ARGUMENTS`，也没有位置参数，你却带了参数，OpenCode 的做法是：把非空的参数接在模板后面，中间空一行。官方的例子，`.opencode/commands/explain.md` 的正文是：

```markdown
Explain this code clearly.
```

敲 `/explain src/cache.ts`，提交的 prompt 是：

```text
Explain this code clearly.

src/cache.ts
```

所以「模板没写占位符」不等于「带了参数没处放」。反过来，想让参数一定落在某个位置，就在模板里写出占位符，别指望兜底的位置。

### Shell 注入

写法是把 shell 命令用感叹号加反引号包起来，`` !`命令` ``，它的输出会在 prompt 提交之前插进来。官方的例子，`.opencode/commands/review-diff.md`：

```markdown
Review this diff:

!`git diff --stat && git diff`
```

三条规则：

- 每个 shell 块用**配置的 shell**、在**当前项目位置**执行，各块的输出合在一起插进模板。
- 参数占位符先展开，再把命令交给 shell。模板写 `` !`git log --oneline -$1` ``，敲 `/history 5`，shell 收到的是 `git log --oneline -5`。
- shell 块在 OpenCode 求值命令时就执行，**不经过 agent 的工具权限流程**。只用来源可信的命令，也不要把不可信的参数放进 shell 块。

### 附件

存下来的模板不展开 `@path`，它就是一段普通的 prompt 文字。官方的例子，`.opencode/commands/readme.md` 写的是：

```markdown
Review @README.md.
```

这里的 `@README.md` 不会被替换成文件内容。要附文件，在调用命令时从输入框里附上；OpenCode 提交展开后的 prompt 时，会保留这些附件。

## 可跑的 demo

**位置参数**（`.opencode/commands/check.md`）：

```markdown
Check $1. Focus on $2.
```

运行：`/check src/auth.ts "error handling"`，`$1` 是 `src/auth.ts`，`$2` 是 `error handling`。

**整串参数**（`.opencode/commands/component.md`）：

```markdown
Create a typed React component named $ARGUMENTS.
```

运行：`/component Account Settings`，占位符处就是 `Account Settings`。

**注入 shell 输出**（`.opencode/commands/coverage.md`）：

```markdown
---
description: Analyze test coverage
agent: build
---
Here are the current test results:
!`npm test`
Based on these results, suggest improvements to increase coverage.
```

**模板里的 `@path`**（`.opencode/commands/readme.md`）：

```markdown
Review @README.md.
```

`@README.md` 不会被展开成文件内容，提交的就是这句原文。要附文件，在调用命令时从输入框里附。

**JSON 写法**（`opencode.json` 的 `commands` 段，和 `.md` 写法进同一个注册表）：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "commands": {
    "test": {
      "template": "Run the full test suite and summarize the failures.",
      "description": "Run tests and summarize failures",
      "agent": "build",
      "model": "anthropic/claude-sonnet-5-5"
    }
  }
}
```

`model` 的格式是 `provider/model`，命令里还可以在后面接 `#variant`，比如 `anthropic/claude-sonnet-5-5#high`。段名是 `commands`（复数）：V2 的 Commands 页和 Config 页用的都是它，单数的 `command` 是 V1 写法，官方迁移页写的就是把 `command` 改名为 `commands`。

`.md` 文件和 JSON 定义怎么选，看模板由谁来维护。模板是给人读、给人改的，用 `.md`：正文就是模板，frontmatter 一行一个字段，打开就能看懂，一个文件一条命令。配置本来就集中写在 `opencode.json` 里统一管理的，用 JSON。代价是模板变成一个字符串，多行的内容读起来费劲，改的时候也容易把引号弄错。两种写法的字段是通用的，只有 `template` 在 `.md` 里由正文充当，换起来只是搬正文。

### JSON 写法：`commands` 段

V2 的 Commands 页把 JSON 写法单列成一节：在任意 OpenCode 的 JSON 或 JSONC 配置文件的 `commands` 下面定义命令，每条都必须有 `template`。官方的例子：

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "commands": {
    "review": {
      "description": "Review code for correctness",
      "template": "Review $ARGUMENTS. Report bugs first.",
    },
  },
}
```

官方还有一个把可选字段全部写上的例子：

```jsonc
{
  "commands": {
    "audit": {
      "template": "Audit $ARGUMENTS.",
      "description": "Audit a package",
      "agent": "general",
      "model": "anthropic/claude-sonnet-5-5#high",
      "subagent": true,
    },
  },
}
```

JSON 和 JSONC 都行，JSONC 里可以写注释和尾随逗号。

### 从零走一遍：`/coverage`

把上面那条 `coverage.md` 从头做一遍，看每一步为什么这么做。

**第一步，建目录。** 在项目根下建 `.opencode/commands/`，注意是复数。单数 `command/` 是旧写法，V2 仍然会发现它，但新文件一律放 `commands/`。放错了地方（比如没放进 `commands/` 目录），或者后缀不是 `.md`，直接表现就是 `/coverage` 敲不出来。

**第二步，建文件。** 文件名 `coverage.md`，命令名就是它：`/coverage`。

**第三步，写 frontmatter。** `description: Analyze test coverage` 是给列表看的。`agent: build` 指定由 `build` 这个 agent 来做。写上它，这条命令每次都由同一个 agent 执行，不随你会话里当前选的是谁而变。

**第四步，写正文。** 三部分：一句交代背景（下面是当前的测试结果），`` !`npm test` `` 取数据，一句提出要求（据此给出提高覆盖率的建议）。前后那两句不是客套，它们告诉模型夹在中间的这一大段是什么。没有它们，模型拿到的就是一段没有来由的日志。

**第五步，触发。** 在 TUI 里输入 `/coverage`，不带参数，因为模板里没有占位符。带了也不丢，参数会接在空一行之后，见前面的兜底一节。接下来走的是前面那条链路：OpenCode 用配置的 shell 在当前项目位置执行 `npm test`，把输出嵌进模板，得到一段完整的 prompt；执行者是 `build`；`subagent` 没写，`build` 是 `mode: primary`，所以留在当前会话里跑；然后才轮到模型。

**第六步，看结果，决定要不要改。** 你要的是建议，日志本身用不上，可它已经进了上下文。测试一多，这里就是当前会话被撑大的地方。再下一节的 `subagent: true` 就是为此准备的。

## 执行：用哪个 agent、哪个 model（2026-11-26 按 V2 复核）

命令在提交 prompt 之前先展开参数和 shell 块，默认在当前会话里运行。写了 `agent`，提交之前当前会话先切到这个 agent。官方的例子，`.opencode/commands/plan.md` 的 frontmatter 写 `agent: plan`，正文写 `Plan $ARGUMENTS.`，运行 `/plan migration` 就会先把当前会话切到 `plan`，再提交 prompt。

model 按三条顺序选，命中一条就停：

| 顺序 | 条件 | 用哪个 model |
|---|---|---|
| 1 | 命令写了 `model` | 命令的 `model`，压过其他所有 model |
| 2 | 命令没写 `model`，所选 agent 配了 model | 所选 agent 的 model，压过调用时激活的 model |
| 3 | 都没写 | 当前会话的 model 保持不变 |

命令可以同时选 agent 和 model。官方的例子，`.opencode/commands/design.md` 的 frontmatter 写 `agent: plan` 和 `model: openai/gpt-6.1-sol#high`，正文写 `Design $ARGUMENTS.`。

## `subagent`：留在当前会话还是后台子会话（2026-11-26 按 V2 复核）

这个布尔值是**双向**的，最容易搞反：

| 取值 | 场景 | 效果 |
|---|---|---|
| `subagent: true` | 所选 agent 的 mode 是 `primary`，但你**想**让命令跑在子会话里 | **一定**用子会话，哪怕所选 agent 是 `mode: primary` |
| `subagent: false` | `agent` 指向 `mode: subagent` 的 agent（默认会进子会话），但你**不想**离开当前会话 | **一定**用当前会话，哪怕所选 agent 是 `mode: subagent` |
| 不写 | 无 | 走默认：所选 agent 是 `mode: subagent` 才用子会话，否则留在当前会话 |

第一个是官方的例子（`.opencode/commands/audit.md`），第二个是借子会话 agent 留在当前会话的写法：

```markdown
---
description: Audit changes
agent: general
subagent: true
---

Audit $ARGUMENTS for bugs and missing tests.
```

```json
{
  "$schema": "https://opencode.ai/config.json",
  "commands": {
    "find": { "template": "Find where $ARGUMENTS is defined.", "agent": "explore", "subagent": false }
  }
}
```

为什么在意这件事：子会话有自己的上下文，中间过程不进父会话，父会话只拿到结果。V2 下父会话始终可用，并且保持自己的 agent 和 model；子会话结束时，OpenCode 把它的结果或失败回报给父会话。官方迁移页说的「委派出去的命令现在自动在后台运行，并把结果报回父会话」指的就是这个行为。长输出命令（全量测试、大 diff）走子会话，父会话不会被日志撑爆；反过来，需要改动直接落在当前会话里的命令，就得 `subagent: false`。

判断的时候问一句：这条命令的中间过程，后面的对话还用不用得上。

用不上，就隔离出去。`/coverage` 要的是几条建议，几千行测试日志用完即弃。用得上，就留在当前会话。你看完评审意见要接着追问「第二点具体改哪一行」，评审时读过的代码得还在对话里；走了子会话，追问就得让它从头再读一遍。

`subagent: false` 这一半冷门，但要知道它解决什么。`agent` 指向 `mode: subagent` 的 agent 时，默认进子会话；你有时只是想借这个 agent，并不想让它离开当前会话去干。写上 `false`，agent 换了，对话还在原地。

旧名 `subtask` 仍然被接受，和 `subagent` 等效，新写法一律用 `subagent`。两个字段同时出现时，`subagent` 说了算。官方的例子：

```yaml
subagent: false
subtask: true
```

这组写法跑在当前会话里，因为 `subagent` 优先。

子会话用哪个 model 也有顺序：先看命令的 `model`，再看所选 agent 的 `model`，最后沿用父会话的 `model`。

## 覆盖内置命令与加载顺序（2026-11-26 按 V2 复核）

规则只有一句，V2 的 Commands 页原文：「A custom definition can also replace an earlier built-in command」。它没有点名哪些内置命令可以被替换。

| 同名的情况 | 后果 |
|---|---|
| 自定义命令和某个内置命令同名 | 官方行为被你的 prompt 替代（官方没有列出哪些内置命令在可替换之列） |
| 项目目录的命令和全局目录的命令同名 | 项目目录的定义替换全局的 |
| 更近的项目来源和更外层的项目来源同名 | 更近的替换更外层的 |

命名时先避开已有的名字，除非你**确实知道**在替换什么。V2 的 Commands 页没有划出「盖不掉」的内置命令，所以别预设某个 TUI 命令一定盖不掉；拿不准就在 TUI 里敲 `/` 看一眼列表。

覆盖是整段替换，不是在官方行为上追加。所以「确实知道在替换什么」至少包括两件事。一是官方那份行为要不回来了，同一个名字下只跑你的 prompt。二是用的人未必知道，同事照着习惯敲 `/undo`，跑的却是你的 prompt。想给全组统一某个内置命令的产出，覆盖是一种做法，但要在仓库里写明这是有意的，以及为什么。

只是想要一个不同的版本，另起名字更稳：官方那条留着，两条并存。

### 加载顺序与热加载（Loading）

Markdown 和 JSON 两种写法的命令进的是**同一个注册表**，按来源依次加载，后加载的同名命令替换先加载的：

```text
~/.config/opencode/commands/review.md   # 优先级低
.opencode/commands/review.md            # 替换全局的那条
```

项目来源压过全局来源，更近的项目来源压过更外层的项目来源。OpenCode 会自动重载命令文件和配置的改动。官方的例子，把 `.opencode/commands/review.md` 改成：

```markdown
Review only the staged changes: !`git diff --cached`
```

存盘，`/review` 就更新了，不用重启 OpenCode。

## V2 的非交互替代：`opencode run`

命令是给坐在 TUI 前的人用的。CI、定时任务、脚本里没人敲 `/test`，V2 给的是 `opencode run`：发一条消息、打印回复，不开交互界面。

| 写法 | 作用 |
|---|---|
| `opencode run "Explain this repository"` | 发消息并打印回复 |
| `--model anthropic/claude-sonnet-5-5` | 指定模型 |
| `--agent build` | 指定 agent |
| `--file src/server.ts --file src/client.ts` | 给消息附文件 |
| `--continue` | 接着上一个会话 |
| `--session ses_4f2a1c` | 接着指定会话 |
| `--format json` | 输出换行分隔的 JSON，给脚本读 |
| `--auto` | 自动批准没有被显式拒绝的权限 |
| `--archived` | 会话创建即为归档，不进会话列表和收件箱 |
| `--standalone` / `--server <url>` | 部分 server-backed 命令支持：起一个私有服务器，或指定服务器 |

和自定义命令的对应关系：

| 命令里的 | `opencode run` 里 |
|---|---|
| `agent: build` | `--agent build` |
| `model: provider/model` | `--model provider/model` |
| 要附文件：命令模板里的 `@path` 不展开，得在输入框里附 | `--file filename` |
| `` !`command` `` | V2 的 CLI 页没有给出对应的注入语法 |
| 参数 `$1` / `$ARGUMENTS` | 直接拼进消息字符串 |

对应表之外还有两处要知道。一是会话。TUI 里的命令跑在当前会话里，前面的对话它都看得到。`opencode run` 每次默认起一个新会话，要用上一次的上下文，得写 `--continue` 接最后一个会话，或者 `--session ses_4f2a1c` 接指定的那个。所以一条命令如果依赖「刚才聊过的内容」，搬进脚本时要么把必要的背景写进 prompt，要么分步发、用 `--continue` 串起来。二是 `--file` 可以重复写，一次附多个文件。

CI 里把 provider 的 API key 作为 secret 传入，并用 standalone 模式，私有服务器才收得到。官方的 GitHub Actions 例子（npm 包是 V2 的 `@opencode/cli`）：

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

这就是「`/review` 命令」的无头版：`opencode run --standalone --agent build "Run the test suite and summarize the failures"`。

把那段 workflow 拆开看。`actions/checkout@v4` 把仓库拉下来，相当于你在项目目录里启动 OpenCode。`npm install --global @opencode/cli` 装的是 V2 的包。最后一步是 `opencode run`，三处要看懂。`--model` 把模型写死，CI 里没有人去选。引号里那句就是你在 TUI 里会手敲的话。`--standalone` 最不直观，可以这样理解：`opencode run` 属于 server-backed 命令，平时把活交给一个后台服务器去做，`opencode service` 管的就是它；key 在 CI 里是通过 `env` 传给当前这一步的，standalone 模式让这次运行自己起一个私有服务器，它在这个环境里启动，才收得到 `ANTHROPIC_API_KEY`。

想在 CI 里复用某条命令，把它的正文抄出来当消息。位置参数和 `$ARGUMENTS` 的位置直接填成实际的值。`` !`command` `` 那一行没有对应的 flag，可以在前一个 step 里先把命令跑完、输出存成文件，再用 `--file` 把文件附给消息。

三点要知道：

- `opencode auth login` 录 API key 需要交互终端，CI 里走不通；用环境变量，见 [04-Provider](./04-Provider.md)。
- `--auto` 放开的是**所有没被显式拒绝的权限**，开之前先把 deny 规则配好。
- `--archived` 的会话仍然存在，`opencode session list` 能看到，可以按 ID 打开。

归档不等于丢弃，事后还能回看。`opencode session list` 列出会话，条数多了加 `--max-count 20`，要给脚本读加 `--format json`。找到那次运行的 ID 之后，`opencode session export ses_4f2a1c` 把会话数据导出成 JSON。会话里可能带着读过的代码和命令输出，要贴给别人看，用 `opencode session export ses_4f2a1c --sanitize`，导出时把敏感的会话记录和文件数据脱敏。

要的是极简交互界面而不是全屏 TUI，用 `opencode mini`：`opencode mini --model anthropic/claude-sonnet-5-5 --prompt "Summarize this repository"`，也支持 `--continue` 和 `--session`。

`mini` 和 `run` 的参数有个小差别，写脚本时容易混：`mini` 的开场消息用 `--prompt` 给，`run` 的消息直接跟在后面当位置参数。两者都支持 `--model`、`--continue`、`--session`。选哪个看你要不要盯着它：要交互，又不要全屏界面，用 `mini`；要的是一条命令跑完拿结果，用 `run`。

## Command、Skill、`opencode run` 怎么选

V2 里 Skill 的触发方式和命令不同：Skill 由模型在 `description` 命中任务时自己调 `skill` 工具加载，或者你在 prompt 里写 `@skill-id`；命令只能由你敲 `/名字`。细节见 [05-Skill](./05-Skill.md)。

| 你的需求 | 用 | 理由 |
|---|---|---|
| 你主动触发，每次一段固定 prompt，要带参数 | Command | 一敲就走，模板固定 |
| 模型自己判断「该用了」才加载的流程和判据 | Skill | 平时不占上下文 |
| 没人值守：CI、定时、脚本 | `opencode run` | 命令要有人在 TUI 里敲 |
| 只是跑一条 shell 命令，不需要模型 | shell 别名或脚本 | 别拿命令包一层 |
| 整段对话换工具、权限、人格 | Agent，见 [09-Agent](./09-Agent.md) | 命令只管一条 prompt |

选的时候先问「谁来触发」：你敲，是 Command；模型判断该用了，是 Skill；没有人，是 `opencode run`。

Command 和 Skill 的边界在「要不要每次都发生」。命令的触发权在你手里，这是优点也是代价：确定的任务你说了算，可你得记得敲。合并前的评审如果全靠人想起 `/review`，漏敲的那几次就是没有标准的几次。这类「只要做这类任务就必须带上」的流程该交给 Skill，由 `description` 去接住每一个相关的任务。反过来，一件你只在自己想做的时候才做的事，做成 Skill 没有收益：它照样要等模型调用，却要在每个模型步的清单里占一行。

拿不准就从 Command 起步。它便宜：一个文件，敲一下就看到结果，改正文的反馈最快。等你发现自己总在别的任务中途需要它，或者希望它跟着每一类任务自动出现，再把正文搬进 `SKILL.md`，补一句 `description`，升级成 Skill。反方向走，等于先花了功夫写 `description`，之后才发现根本没有自动触发的需求。

有一处容易混：V2 的 Commands 页明说，存下来的模板不展开 `@path`，它就是一段普通文字，所以别指望在模板里写 `@README.md` 把文件读进来，要附文件就在调用命令时从输入框里附。`@skill-id` 是 V2 的 Skills 页给的写法，用途是在 prompt 里显式加载 skill，和附文件是两回事。

## 新手从这三个抄起

三个都短、都高频，改改 `description` 和正文就能当自己的模板。

`/test`，跑测试并总结失败（`.opencode/commands/test.md`）：

```markdown
---
description: Run tests and summarize failures
agent: build
---
Run the test suite and report:
1. which tests failed,
2. the first error message of each failure,
3. the most likely cause.

Test output:
!`npm test`
```

`/commit`，按团队格式生成 commit message（`.opencode/commands/commit.md`）：

```markdown
---
description: Draft a commit message in the team format
---
Draft a commit message for the staged changes.

Format:
- subject line: imperative, at most 50 characters
- body: what changed and why, wrapped at 72 characters

Staged diff:
!`git diff --staged`

Do not commit. Only print the message.
```

`/summary`，总结当前会话改了什么（`.opencode/commands/summary.md`）：

```markdown
---
description: Summarize what changed in this session
---
Summarize what changed in this session: files touched, the reason for each change, and anything left undone.
```

这三条各代表一种写法。`/summary` 最简单，没有占位符，正文就是一段固定的话，它教的是命令可以只是把你反复打过的话存起来。`/commit` 多了一个 `` !`command` ``，把 `git diff --staged` 的输出喂给模型，这是数据注入；末尾那句 `Do not commit. Only print the message.` 是另一课，命令只负责生成，会不会顺手真提交，得你在模板里明说。`/test` 是前两条的合体，还多了 `agent: build`，它教的是换执行者。

改的时候一次只动一处。先改 `description` 和正文，跑通了再加占位符，最后才碰 `agent`、`model`、`subagent`。一上来全加，出了问题分不清是哪一项导致的。

## 踩坑

这些坑按出现的环节分，正好对应前面那条链路。知道是哪一环出的事，排查就不用乱撞。

卡在触发的，命令敲不出来，原因都在文件上：文件没放进 `commands/` 目录，或者后缀不是 `.md`。卡在渲染的，命令能敲，模型拿到的 prompt 却不对：`$ARGUMENTS` 被当成了数组，把模板里的 `@path` 当成会自动读文件，或者 `` !`command` `` 把不该进上下文的东西送了进来。卡在执行者和分发的，prompt 没问题，做事的人或地方不对：`agent` 写错了，`subagent` 设反了。最后几条和命令本身无关，是把流程搬进 CI 才会遇到的。

- **覆盖内置命令丢官方能力**：比如把 `/undo` 覆盖了，回退最近一条用户消息的能力就没了。命名前先在 TUI 里敲 `/` 看一遍现有命令，避开它们。
- **预设某个内置命令盖不掉**：V2 的 Commands 页只说自定义定义可以替换先加载的内置命令，没有列出例外，起名别踩现有命令。
- **`` !`command` `` 把敏感内容送进了 prompt**：它用配置的 shell 在当前项目位置运行，输出直接成为 prompt 的一部分，而且在 OpenCode 求值命令时就执行，不经过 agent 的工具权限流程。别在这里跑 `env`、`cat .env`；只用来路可信的命令，别把不可信的参数放进 shell 块。
- **命令输出把上下文撑大**：全量测试日志动辄几千行，全进当前会话的上下文。要注入的命令写窄一点，或者加 `subagent: true` 让它在后台子会话里跑。
- **`$ARGUMENTS` 被当成数组**：它是一整个字符串，按输入原样代入。要逐个用就写 `$1` `$2`，带空格的一项用引号括起来。
- **`subagent` 搞反**：`true` 是一定进子会话，哪怕所选 agent 是 `primary`；`false` 是一定留在当前会话，哪怕所选 agent 是 `mode: subagent`。
- **`agent` 指向子代理，命令却跑到了子会话里**：这是默认行为，不是 bug。想留在当前会话就 `subagent: false`。
- **模板里写了 `@文件名`，模型却没读到文件**：V2 不展开模板里的 `@path`，它只是普通文字。要附文件，在调用命令时从输入框里附。
- **目录写成了单数 `command/`**：V2 仍然会发现它，不算故障；但新建一律 `.opencode/commands/<名字>.md`，后缀必须是 `.md`。
- **Markdown frontmatter 里写了 `template`**：`template` 只用在 JSON 写法里，而且 JSON 里必须写；Markdown 的正文就是模板，别再写进 frontmatter。
- **CI 里 `opencode run` 拿不到 key**：key 要作为环境变量传给 standalone 的私有服务器，`auth login` 在 CI 里没法用。
- **CI 跑完会话堆满列表**：加 `--archived`。
- **`--auto` 放开了不该放的操作**：它批准所有没被显式拒绝的权限，先把 deny 规则配好。

## 排查

命令不出现、参数没替换、执行者不对，按这个顺序来：

1. `opencode run --help`：每条命令都接受 `--help` 看完整 flag 列表，先确认 flag 没记错。
2. `opencode debug config`：列出配置来源，确认你改的那份 `opencode.json` 真的被加载了。
3. `opencode debug agents`：确认 `agent:` 指向的 agent 存在。
4. `opencode reload`：不重启服务器重载配置，正在跑的会话在下一个步骤边界用上新服务。V2 会自动重载命令文件和配置的改动，正常情况下存盘即生效，这一条用来兜底。
5. 换成 `opencode run` 直接发同一段 prompt：能跑通，说明问题在命令定义这一环，不在模型或 provider。

排查前先分清症状属于哪一类，两类查的地方完全不同。命令敲不出来，先查文件：文件是不是在两个 `commands/` 目录之一，后缀是不是 `.md`。命令能跑，但模型拿到的内容不对，查占位符。执行者不对，查 `agent` 指向的 ID 在不在，也就是上面第 3 条的 `opencode debug agents`。第 5 条是分水岭：同一段 prompt 用 `opencode run` 发出去结果正常，模型和 provider 就没问题，把精力放回命令文件。

## 复核状态一览

这张表按 2026-11-26 的复核结果重排。右列写着「V2 确认」的，可以按 V2 用；写着「V2 未列出」的，是 V2 的 Commands 页没有写明的内容，以官方为准。

| 项 | 2026-11-26 按 V2 复核 |
|---|---|
| 文件位置 `~/.config/opencode/commands/<名字>.md`、`.opencode/commands/<名字>.md`，子目录进命令名，旧的单数 `command/` 仍被发现，只认 `.md` | V2 Commands 页确认 |
| 字段 `description` / `agent` / `model`（可带 `#variant`）/ `subagent`，旧名 `subtask` 仍被接受 | V2 Commands 页确认 |
| 占位符 `$ARGUMENTS`、`$1` 等位置参数、`` !`cmd` `` | V2 Commands 页确认 |
| 模板里的 `@path` | V2 Commands 页：不展开，只是普通文字 |
| JSON 写法：`commands` 段，`template` 必需 | V2 Commands 页、Config 页确认 |
| 加载顺序（项目压过全局、更近压过更外层）与自动重载 | V2 Commands 页确认 |
| 同名覆盖内置命令 | V2 Commands 页确认可以替换；哪些内置命令可被替换，V2 未列出 |
| 内置命令名单（V1 的 `/init`、`/share`、`/help` 等） | V2 未列出；V2 的 TUI 页给出的常用命令是 `/new`、`/sessions`、`/models`、`/agents`、`/undo`、`/redo`、`/editor` |
| 非交互执行 | V2：`opencode run` |
| npm 包 | V2：`@opencode/cli` |

## 最佳实践

- 长输出、长任务的命令加 `subagent: true`，让它在后台子会话里跑，避免占用当前会话的上下文；父会话保持可用，子会话结束时结果会回报回来。
- 会在 CI 里复用的流程，一开始就写成 `opencode run` 能发的 prompt，命令只是给它套个 `/名字`。
- 固定用便宜模型的杂活（起标题、写 commit message）写死 `model`，别每次手动切。
- 命名先查一遍内置命令，再查团队已有的 skill 名，别撞。

更多命令写法与示例见 [12-命令速查表](./12-命令速查表.md)，CLI 子命令全表见 [16-CLI与SDK](./16-CLI与SDK.md)。

## 读完去哪

- `agent:` 指向什么、agent 的 mode 是怎么回事，见 [09-Agent](./09-Agent.md)。`subagent` 不写时进不进子会话，取决于所选 agent 的 `mode`。
- `--auto` 的兜底靠 deny 规则，规则的写法见 [07-Permission](./07-Permission.md)。
- 项目指令文件 `AGENTS.md` 怎么写，见 [03-AGENTS](./03-AGENTS.md)。
- 命令往会话里注入多少内容，和会话压缩直接相关，见 [18-会话快照与压缩](./18-会话快照与压缩.md)。

## 参考来源

- [OpenCode Commands](https://opencode.ai/docs/commands/)，2026-11-26 按 V2 复核
- [OpenCode Migrate from V1](https://opencode.ai/docs/migrate-v1/)（Commands 一节），2026-11-26 复核
- [OpenCode Config](https://opencode.ai/docs/config/)（Commands 一节），2026-11-26 复核
- [OpenCode CLI commands](https://opencode.ai/docs/cli/commands)，2026-11-24 复核
- [OpenCode Provider accounts（CLI）](https://opencode.ai/docs/cli/providers)，2026-11-24 复核
- [OpenCode Skills](https://opencode.ai/docs/skills/)，2026-11-24 复核

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
