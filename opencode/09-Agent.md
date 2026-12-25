# Agent（子代理，含主 / 子代理）

> **专门的 AI 助手**，可以给特定任务配独立的系统提示、模型、权限、步数上限。让主 agent 派活给子 agent，或者把高风险任务关进一个权限收紧的专属 agent。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md) | CC 的 Subagent 见 [../claude-code/08-Subagent.md](../claude-code/08-Subagent.md)
>
> 基于 [opencode.ai/docs/agents](https://opencode.ai/docs/agents/)、[opencode.ai/docs/tools](https://opencode.ai/docs/tools/)、[opencode.ai/docs/permissions](https://opencode.ai/docs/permissions/) 核实（核实日期 2026-08-27，以英文页为准；**2026-11-24 复核**：按 V2 官方文档逐条重核——配置键 `agent` 改为 `agents`、`prompt` 改为 `system`、`permission` 与 `tools` 改为 `permissions` 规则数组、`mode` 默认值改为 `primary`、内置 `scout` 已不存在，全文按 V2 口径重写），版本以官方为准。

## 先纠正：从 V1 到 V2，agent 配置变了什么

OpenCode 现行版是 V2（安装 `curl -fsSL https://opencode.ai/v2/install | bash`，npm 包 `@opencode/cli`）。agent 是 V2 里字段换得最彻底的一块。本文上一版（2026-08-27 核实）是 V1 口径，逐项对照：

| 项 | V1（本文上一版） | V2（现行） |
|---|---|---|
| 配置键 | `agent` | `agents` |
| 系统提示 | `prompt` 字段 | `system` 字段；Markdown 文件里直接写正文，不要写进 frontmatter |
| 权限与工具开关 | `permission` 对象、`tools` 布尔 | `permissions` 规则数组 |
| `mode` 默认 | `all` | 新建自定义 agent 默认 `primary` |
| 禁用 | `disable` | `disabled` |
| `temperature`、`top_p` | frontmatter 字段 | V1 旧字段；V2 写在 `request.body`，但会话运行器目前只保留、不发送 |
| `color` | hex 或主题色名 | 六位 hex |
| `hidden` | 只从 `@` 菜单隐藏，其他 agent 仍可调用 | 从常规列表、交互发现和 subagent 目录里移除；只管可见性，不管安全 |
| `steps` | 达到前给系统提示让 agent 写摘要 | 最后一步移除工具、要求文字总结；新的用户输入重置额度 |
| `model` 写法 | `provider/model-id` | `provider/model`，可带 `#variant`；JSON 另有展开形式 |
| 子代理工具与权限名 | `task` 工具、`permission.task` | `subagent` 工具、`subagent` 动作 |
| 默认主 agent | 未说明 | `default_agent` |
| 内置 `scout` | 有 | V2 没有内置 `scout` |
| `opencode agent create` 命令 | 有 | 2026-11-23 抓取的 V2 agents 页未列这条命令，以官方为准 |

`temperature`、`top_p`、`prompt`、`permission`、`tools`、`disable`、`maxSteps`——官网明确：新的 V2 agent 配置里不要再用这些 V1 顶层字段。仍带着旧字段的 Markdown 文件怎么被读取，官方放在 V1 迁移页的「Agent files」一节，整体迁移见 [17-V1到V2迁移](./17-V1到V2迁移.md)。

## 是什么，什么时候用

**是什么**：官网的定义——agent 把**系统提示、模型偏好、权限、显示细节**打包成一个具名的助手档案。会话里直接和你对话的是主 agent；主 agent 可以用 `subagent` 工具把一块任务派给子 agent。

官网开篇的示例就是最典型的用法：建一个只读的 `reviewer`，让主 agent 做代码评审时去调它——

```text
Use the reviewer subagent to review my current changes.
```

**什么时候用**：主 agent 一次只干一件事，但真实任务常常是「先搜一堆代码 → 再看依赖文档 → 再动手改」。与其让主 agent 一趟趟自己翻，不如派专门的子 agent：`explore` 只读翻代码，`general` 跑多步研究。这和 Claude Code 的 Subagent 是一个思路。**我的建议**：给自己建一个只读的 `review` 子 agent（不给 `edit` / `shell` 权限），让 code review 有固定流程，比每次口头叮嘱「别改文件」可靠。

## 主 agent 与子 agent

`mode` 决定 agent 在哪里运行：

| `mode` | 行为 |
|---|---|
| `primary` | 作为会话的主 agent 运行。新建自定义 agent 时的默认值 |
| `subagent` | 只能通过 `subagent` 工具在子会话里运行 |
| `all` | 既能当主 agent，也能当子 agent |

这张表只回答一个问题：这份档案允许出现在哪个位置。`primary` 是会话里直接和你对话的那一个；`subagent` 只能被 `subagent` 工具在子会话里启动，主 agent 选不了它；`all` 两边都行。取值时想清楚一件事就够了——你会不会既直接找它、又让主 agent 派它。会，就写 `all`；不会，就按实际用途写死一个。写错的代价是这样的：一个只该被派出去的评审 agent 留成默认的 `primary`，主 agent 就启动不了它，因为只有 subagent 模式的 agent 才能被 `subagent` 工具使用；一个本该独当一面的主 agent 写成 `subagent`，`default_agent` 指向它也不会生效，因为它必须支持 primary 使用。

- **主 agent（primary）**：直接和你对话的主助手。
- **子 agent（subagent）**：由主 agent 用 `subagent` 工具启动，跑在一个**全新的上下文**里，有自己的子会话。

![图：主 / 子 agent 调用关系](../assets/oc-agent-hierarchy.png)
*图：主 agent 派活给子 agent，子干完只回报结论——不污染主上下文，主 agent 一次只干一件事。*

把两边连起来看：主 agent 和子 agent 是两个会话，各有自己的上下文和权限，模型可以配成不一样的。把它们连起来的只有两样东西——向下，是主 agent 发出的一次 `subagent` 工具调用；向上，是子 agent 空闲时送回的一份报告。子 agent 翻过的文件、跑过的搜索都留在它自己的子会话里，不会一条条堆进主会话，这是派活最大的收益。代价在另一头：子 agent 要知道的事，都得在那一次调用里交代完。

本文上一版提到的 `Tab` / `Shift+Tab` 切换（keybinds `agent_cycle` / `agent_cycle_reverse`）和 `@名字` 提及，V2 的 agents 页没有再描述，按键以官方为准，见 [15-快捷键与TUI](./15-快捷键与TUI.md)。

## 内置 agent 现行名单（逐一核对）

V2 里可见的内置 agent 是 4 个，另有 3 个隐藏的维护型 agent：

| agent | `mode` | 用途（V2 官方口径） | 追加的权限策略 |
|---|---|---|---|
| **Build**（`build`） | `primary` | 默认的编码 agent。默认放行工具和访问工作区之外的路径；读敏感的环境文件要审批 | 允许提问 |
| **Plan**（`plan`） | `primary` | 探索和规划，不编辑普通项目文件。被要求时可以写 OpenCode 的 plan 文件；shell 命令仍受权限控制 | 允许提问；禁止编辑，`~/.opencode/plan` 下的文件除外 |
| **General**（`general`） | `subagent` | 处理研究和多步任务，工具访问面很宽，但不能再派子 agent | 禁止提问、禁止再派子 agent |
| **Explore**（`explore`） | `subagent` | 搜索、阅读代码或网页来源，不编辑文件 | 除 shell、读、glob、grep、web fetch、web search、外部目录外全部禁止；读 `.env` 要问 |
| `compaction`、`title`、`summary` | 隐藏 | 执行维护任务，不能被直接选择 | `title`、`summary` 禁止所有动作；`compaction` 保持基础策略 |

和本文上一版逐个核对，五处不同：

| agent | 上一版的说法 | 现在的口径 |
|---|---|---|
| Build | 所有工具启用 | 放行工具和工作区外访问，但读 `.env` 要问 |
| Plan | 文件编辑和 shell 默认 `ask` | 不编辑普通项目文件，可写 plan 文件；编辑动作是 `deny` 而不是 `ask`，shell 仍受权限控制 |
| General | 完整工具（除 todo） | 工具访问面宽，不能再派子 agent，也不能提问 |
| Explore | 快速只读 | 只读，搜代码也搜网页；读 `.env` 要问 |
| Scout | 内置子 agent，查外部依赖 | **V2 没有内置 `scout`**，已删除 |

**覆盖内置 agent**：用同样的 ID 定义即可。比如让 `build` 推代码前先问：

```jsonc
{
  "agents": {
    "build": {
      "permissions": [
        { "action": "shell", "resource": "git push *", "effect": "ask" },
      ],
    },
  },
}
```

**隐藏 agent 不能直接选**。`compaction`、`title`、`summary` 只做维护。

内置 agent 的权限形状是跟着用途走的。`explore` 用来搜索和阅读，所以读、搜、网页和 shell 之外全部禁止；`plan` 用来做不动手的规划，所以编辑是 `deny`，只留了写 plan 文件的口子；`general` 用来做研究和多步任务，工具面宽，但不能再派子 agent，也不能提问。挑内置 agent 之前先对一眼这两列——用途和权限同时匹配再派，别拿 `general` 去做评审。

## 默认用哪个主 agent：`default_agent`

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "default_agent": "writer",
  "agents": {
    "writer": { "mode": "primary" },
  },
}
```

三条规则：

- 它设的是「会话还没选过 agent 时」用的主 agent。
- 选中的默认 agent 必须**存在、可见、支持 primary 使用**。不满足时 OpenCode 用 `build`，再不行用第一个可见且能当 primary 的 agent。
- 改这个设置，不会替换已有会话里存着的 agent。

三个条件不是刁难。`default_agent` 的值是一个名字，名字指向的档案可能不存在（拼错，或者文件放错了位置）、可能不可见（`hidden: true`）、也可能根本不支持 primary 使用（只写了 `subagent`）。任何一条不满足，会话都没法用它开工，所以官方让它回落到 `build`，再不行取第一个可见且能当 primary 的 agent。最后一条说的是名字和会话是两回事：会话把自己选中的 agent 存在自己身上，改配置只管之后新开的会话。

## 创建方式一：Markdown 文件

两个位置：

```text
~/.config/opencode/agents/<name>.md      全局，所有项目可用
.opencode/agents/<name>.md               项目级
```

OpenCode 从当前目录向上到项目根，逐个发现项目的 `.opencode` 目录。嵌套路径会成为 agent ID 的一部分：

```text
.opencode/agents/team/reviewer.md  →  team/reviewer
```

发现规则决定了文件该放哪。OpenCode 从当前目录一路向上找到项目根，逐个看途中的 `.opencode` 目录，所以项目级的 agent 文件要落在这条路径上，放对了位置就算建完，不需要别的操作。想让所有项目共用，就放到全局的 `~/.config/opencode/agents/`。

嵌套目录不只是整理文件的手段，它会进 agent ID：`team/reviewer.md` 的 ID 就是 `team/reviewer`。派它时 `subagent` 工具的 agent ID 要写全这个名字，给父 agent 写 `subagent` 权限规则时 `resource` 也按它匹配。

frontmatter 接受的字段和 `agents` 配置条目相同；Markdown 正文就是 agent 的 `system` 提示。先看官网的只读评审 agent：

```md title=".opencode/agents/reviewer.md"
---
description: Reviews changes for correctness and regressions
mode: subagent
model: anthropic/claude-sonnet-5-5#high
permissions:
  - action: edit
    resource: "*"
    effect: deny
  - action: shell
    resource: "*"
    effect: deny
---

Review the current changes. List findings in severity order with file and line references.
```

最简单的形态只要 `description` 和 `mode`：

```md title=".opencode/agents/explainer.md"
---
description: Explains code without changing it
mode: subagent
---

Explain the relevant code with short examples. Do not edit files.
```

**系统提示写正文，别写 frontmatter**。Markdown agent 里，`system` 的内容放在文档正文，不要写成 frontmatter 的 `system` 字段，更不要用 V1 的 `prompt` 字段。

## 创建方式二：JSONC 配置

在任何 OpenCode 配置文件的 `agents` 下定义：

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "agents": {
    "reviewer": {
      "description": "Reviews current changes",
      "mode": "subagent",
      "system": "Report findings in severity order.",
      "permissions": [
        { "action": "edit", "resource": "*", "effect": "deny" },
      ],
    },
  },
}
```

Markdown 文件和 JSONC 配置在 OpenCode 眼里是同一种东西：Markdown 的 frontmatter 字段和 `agents` 配置条目相同，正文就是 `system` 的值。区别只在写法，按系统提示的长短和使用场景来选：

| | Markdown 文件 | JSONC `agents` |
|---|---|---|
| 系统提示 | 写正文，适合长提示 | `system` 字符串 |
| 适合 | 一个 agent 一个文件，跟着项目走 | 和其它配置放一起 |
| 嵌套 ID | 支持（`team/reviewer`） | 直接写 key |
| 覆盖内置 agent、设 `disabled` | 官方示例用的是 JSONC | 官方示例用的是 JSONC |

本文上一版介绍的 `opencode agent create` 命令，2026-11-23 抓取的 V2 agents 页里没有列出，是否仍可用以官方为准。V2 官方给出的创建方式就是上面两种：写 Markdown 文件，或在配置里写 `agents`。

## 字段全表

十个字段只管四件事：这份档案是谁（`description`、`mode`），用哪个脑子、怎么发请求（`model`、`request`），能做什么（`permissions`、`steps`），怎么显示、要不要存在（`hidden`、`color`、`disabled`）。先看清分组，后面再逐个展开。

| 字段 | 类型 | 默认 | 说明 |
|---|---|---|---|
| `description` | 字符串 | — | 用途说明。subagent 一定要写：OpenCode 把它展示给负责挑选 agent 的模型 |
| `mode` | `primary` / `subagent` / `all` | 新建自定义 agent 为 `primary` | 在哪里运行 |
| `model` | 字符串或对象 | 未配置时子 agent 继承父会话的模型 | 字符串写 `provider/model`，可带 `#variant`；对象写 `{ providerID, model, variant }` |
| `system` | 字符串 | 空，用 provider 的基础 prompt | 非空时替换该 agent 的 provider 基础 prompt |
| `permissions` | 规则数组 | — | 有序规则，后写的覆盖先写的 |
| `steps` | 正整数 | — | 模型步数上限 |
| `hidden` | 布尔 | — | 从常规列表、交互发现和 subagent 目录里移除 |
| `color` | 字符串 | — | UI 颜色，六位 hex |
| `disabled` | 布尔 | — | 在配置加载的这一点移除内置或自定义 agent |
| `request` | 对象 `{ headers, body }` | — | 按 agent 叠加请求头和 JSON body；V2 会话运行器目前只保留、不发送 |

逐个展开。

### `description`

```yaml
description: Reviews database migrations for safety
```

它解释 agent 的用途，会被展示给负责挑选 agent 的模型。所以 subagent 一定要写，并且写清楚「这个 agent 干什么」——模型靠它判断什么时候派谁。

### `mode`

```yaml
mode: all
```

新建自定义 agent 省略时默认 `primary`。想让它只当子 agent，就显式写 `subagent`。

### `model`

```yaml
model: anthropic/claude-sonnet-5-5#high
```

JSON 配置还接受展开形式：

```jsonc
{
  "agents": {
    "reviewer": {
      "model": {
        "providerID": "anthropic",
        "model": "claude-sonnet-5-5",
        "variant": "high",
      },
    },
  },
}
```

两条继承规则：

- 子 agent 用自己配置的模型；没配置时继承父会话的模型。
- 会话单独保存它选中的模型。按 ID 选一个主 agent，不会改变那个模型。

继承的方向要记牢：是子 agent 跟着父会话走。没给它配 `model`，会话里换成什么模型，它就跟着用什么模型；想让它的表现不随会话换模型而变，就把 `model` 写死。`#variant` 是在同一个模型上选变体，官网给评审 agent 配的就是 `#high`。请求参数别指望 agent 的 `request`，要配到 provider、model 或 model variant 上才真正随请求发出去。

### `system`

```jsonc
{
  "agents": {
    "reviewer": { "system": "Review only. Do not modify files." },
  },
}
```

非空的 `system` 会替换该 agent 的 provider 基础 prompt，但项目指令、skills、references 和其它指令来源仍然会被加进来。下一节专门讲。

### `permissions`

`permissions` 是一个有序的匹配规则列表：

```jsonc
{
  "agents": {
    "reviewer": {
      "permissions": [
        { "action": "*", "resource": "*", "effect": "deny" },
        { "action": "read", "resource": "src/**", "effect": "allow" },
      ],
    },
  },
}
```

规则只有三个字段，足以表达「管哪类动作、管到哪个对象、什么效果」：`action` 说动作，`resource` 说对象——路径、命令、agent ID，或者该动作匹配的其它值；`effect` 说放行、询问还是禁止。`action` 和 `resource` 都支持通配符，所以一条 `*` 就能兜住全部，再用后面的规则挖例外。

| 字段 | 含义 |
|---|---|
| `action` | 工具或权限动作；支持通配符 |
| `resource` | 路径、命令、agent ID 或该动作匹配的其它值；支持通配符 |
| `effect` | `allow`、`ask`、`deny` |

最后一条命中的规则胜出，所以宽泛的规则写在前、例外写在后。

这张动作表解决的问题是：`action` 该填哪个词。它按「一类风险」归组，不是工具名的罗列——`edit` 一个词管住 `edit`、`write`、`patch` 三个能落盘的工具，写一条 deny 就把三条路一起堵上；`subagent` 一个词管住所有能被派出去的 agent。所以收紧一个 agent 时，按动作写比按工具名写更不容易漏。

常用动作：

| 动作 | 覆盖 |
|---|---|
| `shell` | Shell 命令 |
| `edit` | `edit`、`write`、`patch` 三个工具 |
| `subagent` | 子 agent |
| `read`、`glob`、`grep` | 本地发现工具 |
| `webfetch`、`websearch` | 网页工具 |
| `skill` | 加载 skill |

`read`、`edit`、`external_directory` 的资源里，OpenCode 会展开 `~` 和 `$HOME`：

```jsonc
{ "action": "read", "resource": "~/notes/**", "effect": "allow" }
```

shell 的资源是原始命令文本，不展开这两个值。

### `steps`

```yaml
steps: 8
```

`steps` 设一个正的模型步数上限。到最后一步，OpenCode 移除工具，要求模型用文字总结。新的用户输入会重置额度。

这是兜底的刹车，不是精确的预算。到最后一步才收工具，意味着前面的步骤里它照常干活；真到了上限，你拿到的是一段文字总结，不是报错。所以 `steps` 要按任务的正常步数往上留余量，卡得太紧，评审做一半就停了。

### `hidden`

```yaml
hidden: true
```

它把 agent 从常规列表、交互发现和 subagent 目录里移除。**管的是可见性，不是安全**。要限制行为，用 `permissions`。

之所以要强调，是因为「看不见」很容易被当成「调不到」。隐藏之后，主 agent 挑选时不再看到它，你也无法交互地发现它，但隐藏本身不产生任何权限规则。想让它真的做不了某件事，仍然要靠 `permissions` 里的 deny。

### `color`

```yaml
color: "#ff6b6b"
```

### `disabled`

```jsonc
{
  "agents": {
    "plan": { "disabled": true },
  },
}
```

它在配置加载的这一点移除内置或自定义 agent。

### `request`

```jsonc
{
  "agents": {
    "reviewer": {
      "request": {
        "headers": { "x-agent": "reviewer" },
        "body": { "temperature": 0.1 },
      },
    },
  },
}
```

> 官网警告：V2 的会话运行器会保留这些值，但**目前还不随模型请求发送**。要生效的请求参数，配在 provider、model 或 model variant 上。

## prompt 组成：`system` 到底替换了什么

这一节最容易误解。设了非空 `system` 之后，最终提示的组成是：

| 组成部分 | 结果 |
|---|---|
| provider 的基础 prompt | 被替换 |
| agent 的 `system` | 生效 |
| 项目指令、skills、references、其它指令来源 | **照常追加** |

所以 `system` 不是「整段系统提示」，它是基础 prompt 的替代品。项目指令不会因为你写了 `system` 就消失；反过来，想让评审 agent 不改文件，只在 `system` 里写「不要改文件」也不够——那是文字约束，权限上还要 deny。

这样的组成是有意的：`system` 让你给某一个 agent 换一套做事方法，项目指令、skills 和 references 是整个项目共享的约束，不因为换了个 agent 就失效。所以给子 agent 写 `system` 时只写它独有的那部分——评审的输出格式、排查的顺序；项目指令里已有的规范不用重抄，也盖不掉。

## 工具开关：用 `permissions`，不用 `tools`

V1 的 `tools: { write: false }` 这类布尔写法已经是旧字段。V2 里，关掉一类工具就是一条 deny 规则：

| 想关掉 | 规则 |
|---|---|
| 改文件 | `{ "action": "edit", "resource": "*", "effect": "deny" }` |
| 跑命令 | `{ "action": "shell", "resource": "*", "effect": "deny" }` |
| 派子 agent | `{ "action": "subagent", "resource": "*", "effect": "deny" }` |
| 联网 | `webfetch` 和 `websearch` 各一条 `*` deny |
| 加载 skill | `{ "action": "skill", "resource": "*", "effect": "deny" }` |
| 全部 | `{ "action": "*", "resource": "*", "effect": "deny" }`，再往后追加要放行的 |

「全部禁止、只许读 `src`」就是官网那个示例的写法：先 `*` deny，再 `read` `src/**` allow。MCP 工具同样按 `<server>_<tool>` 动作名来开关，见 [08-MCP](./08-MCP.md)。

还有一条容易漏：`execute`。对它 deny `*` 只是拿掉了 Code Mode 这层调用方式，它本来够得着的工具——包括没设 `codemode: false` 的 MCP 工具——会变成直接工具重新列出来，每个都带着完整定义进每次请求。被 `execute` 调到的内置工具和 MCP 工具仍然各自执行自己的权限。所以要让一个 agent 真的用不上某类工具，光 deny `execute` 不够，那些工具本身也要 deny。

## 合并规则：同名 agent 怎么叠

agent 定义按配置顺序合并：后来的标量值替换先前的，`request` 的映射按键合并，权限规则**追加**。

```jsonc
{
  "permissions": [
    { "action": "shell", "resource": "*", "effect": "ask" },
  ],
  "agents": {
    "build": {
      "permissions": [
        { "action": "shell", "resource": "git status *", "effect": "allow" },
      ],
    },
  },
}
```

全局 `permissions` 先生效，agent 自己的规则排在后面，所以能对全局规则做细化。规则语法、顺序和默认策略见 [07-Permission](./07-Permission.md)。

「追加」是这里的关键词，也是最容易想反的地方。同名 agent 定义两次，权限不是后者替换前者，而是两份规则前后接起来，再按「最后匹配胜出」评估。后面那份里写一条 allow，抹不掉前面那份的 deny，只是排在它后面、在同时命中时压过它；反过来，后面的规则如果更宽（`*`），前面针对具体路径的 deny 就会被盖住。想彻底不要一个 agent，别指望用空规则覆盖，用 `disabled: true`。

## `subagent` 工具：后台运行、续聊与嵌套深度

`subagent` 工具用配置好的 subagent 启动一个子会话。要给三样东西：agent ID、简短的 `description`、**完整的** `prompt`。

```text
Ask the explore subagent to map the authentication flow and return the key files.
```

权限上是 `subagent` 动作，资源是被选中的 agent ID。运行方式有五条：

| 要点 | 说明 |
|---|---|
| 永远在后台 | 没有「前台等结果」这种模式。调用立即返回一个 `sessionID` |
| 何时回报 | 子 agent 空闲下来时，父 agent 收到一条 `<subagent>` 消息；之后每一轮工作结束还会再收到。父 agent 可以继续干活，也可以直接结束自己的回合 |
| 续聊 | 把返回的 `sessionID` 传回去，就能继续同一个子会话；子 agent 还在跑时发后续消息，会并入它当前这一轮 |
| 谁能被调 | 只有 `subagent` 模式的 agent（`subagent` 或 `all`） |
| 嵌套深度 | 默认一层 |

把一次派活摊开看，OpenCode 在中间做了三件事：

1. 主 agent 调 `subagent` 工具，交出 agent ID、一段简短的 `description` 和一条完整的 `prompt`。
2. 按 agent ID 找到档案，开一个子会话：上下文是全新的，模型用档案里配的（没配就用父会话的），`system` 和 `permissions` 也都是它自己的。父会话里聊过的内容不在里面。
3. 调用立即返回一个 `sessionID`，父 agent 的这一步到此结束。

前台等待和后台运行的差别就在第 3 步。一般的工具调用是「发出 → 等结果 → 结果回到这一轮」，父 agent 的这一步被占着直到结果回来；`subagent` 的结果不是工具返回值，而是之后某一刻才到的那条 `<subagent>` 消息，机制和后台 shell 一样——立即返回，结束时通知会话。好处是主 agent 不用干等，可以接着干别的；要提防的是父 agent 手里暂时没有结果，它完全可能先把回合结束掉，等报告到了再接着处理。看到「派完就结束回合」不用慌，那是设计行为。

**前台 / 后台怎么取舍**：V2 没得选，子 agent 一律后台。想要「等结果再继续」的效果，做法是把子 agent 的任务在 `prompt` 里交代完整，父 agent 收到 `<subagent>` 消息后再接着处理；要追问，就带上 `sessionID`。

**prompt 要写完整**。子 agent 跑在全新的上下文里，看不到父会话的对话。目标、涉及哪些文件、验收标准，都要在这条 `prompt` 里说清。

**嵌套深度默认一层**，也就是默认情况下子 agent 不能再往下派。内置的 `general` 也明确不能再派子 agent。深度能不能调，手头的官方页没有说明，以官方为准。

## 谁能派谁：`subagent` 权限

父 agent 的 `subagent` 权限决定它能启动哪些 agent；子 agent 用的是它自己配置的权限。

```jsonc
{
  "agents": {
    "orchestrator": {
      "permissions": [
        { "action": "subagent", "resource": "*", "effect": "deny" },
        { "action": "subagent", "resource": "reviewer", "effect": "allow" },
      ],
    },
  },
}
```

编排 agent 先 deny 全部，再放行 `reviewer`——顺序照旧，宽的写前、具体的写后。`resource` 支持通配符，`*` 连 `/` 也匹配，所以按语法也能按 ID 前缀放行一组，比如 `{ "action": "subagent", "resource": "team/*", "effect": "allow" }`。

这是两道闸门，各管一件事。父 agent 的 `subagent` 权限回答「它能不能把这个 agent 派出去」；子 agent 自己的 `permissions` 回答「它出去之后能干什么」。所以把父 agent 收成只许派 `reviewer`，不等于 `reviewer` 就只读了——它的读、搜、改要单独写；反过来，给子 agent 配好了只读，父 agent 能不能派它也要单独允许。

本文上一版写过两条 V1 时代的经验：「被 deny 的子 agent 会从主 agent 的工具描述里直接移除」「用户可以绕过 `task` 权限，用 `@` 菜单直接调任何子 agent」。这两条 V2 的 agents 页都没有再描述，是否仍成立以官方为准。

## 带着走一遍：从新建 reviewer 到拿到评审结果

不另写配置，就用「创建方式一」里那份 `.opencode/agents/reviewer.md`，把前面的内容串起来走一遍。

**第 1 步：建档案。** 在项目里建 `.opencode/agents/reviewer.md`：frontmatter 写 `description`、`mode: subagent`、`model` 和两条 deny，正文写评审要求。`description` 那句 `Reviews changes for correctness and regressions` 不能省，主 agent 挑 subagent 时看的就是它。两条 deny 是硬约束：`edit` 关掉改文件，`shell` 关掉跑命令。

**第 2 步：开口。** 在这个项目里启动 OpenCode，文件被发现，agent 就建完了。对主 agent 说官网那句：

```text
Use the reviewer subagent to review my current changes.
```

**第 3 步：主 agent 派活。** 主 agent 按 `description` 认出该派 `reviewer`，调 `subagent` 工具，给出 agent ID `reviewer`、一段简短的 `description` 和一条完整的 `prompt`。这里过两道闸门：父 agent 的 `subagent` 权限要允许 `reviewer` 这个 ID，`reviewer` 自己得是 subagent 模式。调用立即返回一个 `sessionID`，父 agent 这一轮不再被占着。

**第 4 步：子 agent 开跑。** 子会话用 `reviewer` 自己的档案：`model` 是 `anthropic/claude-sonnet-5-5#high`，`system` 是文件正文，`edit` 和 `shell` 都是 deny。它落盘的三个工具（`edit`、`write`、`patch`）和 shell 都被挡住了，只能靠读文件和搜索来评审——连 `git diff` 也跑不了。想把 diff 也交给它，就得给它单独放行一条窄的 shell 规则，下一节的配置就是这么写的。

**第 5 步：收报告。** 子 agent 空闲下来时，父 agent 收到一条 `<subagent>` 消息，报告按 `system` 的要求列好了严重程度、文件和行号。父 agent 可以接着处理这些发现，也可以就此结束回合。

**第 6 步：要追问。** 把第 3 步拿到的 `sessionID` 传回去，继续的是同一个子会话——它还记得上一轮读过什么，不用从头再评审一遍。

## 拆不拆 subagent：怎么判断

子 agent 的收益和代价都来自同一件事：它跑在一个全新的上下文里。按这条线判断。

**该拆**，满足一条就够：

- 过程重、只要结论：在大代码库里梳理一条调用链、把某个用法的出处找齐。翻出来的东西留在子会话里，主会话只收一份报告。
- 权限要收紧：评审、安全扫描这类不该动文件的活。主 agent 的权限通常最宽，交给它只靠文字约束，不如给这活单独配一份 deny。
- 要换模型：评审想用 `#high` 这样的变体，主会话用别的。
- 每次都要重复的叮嘱：把流程和输出格式写进 `system`，配一次，回回生效。

**不该拆**：

- 一次 `grep`、读一两个文件就能答的。派出去要先写完整的 `prompt`，子 agent 还得把这些文件重新读一遍，比自己动手慢。
- 强依赖你刚和主 agent 谈过的背景。子 agent 看不到父会话，这些背景要么全写进 `prompt`，要么丢。
- 过程本身就是要的结果。比如你想看主 agent 读完一段代码后怎么推理，派出去就只能收到结论。

选错的代价是对称的。该拆没拆：大量搜索的中间结果进了主会话，把真正要留的讨论挤到后面；评审这类「只读」的活交给权限最宽的主 agent，不改文件只靠文字约束。不该拆却拆了：为一个两步就能做完的事写一大段 `prompt`，再等一轮报告，花的时间比自己做还长。

## 一份可直接用的配置

把上面的内容合起来：一个编排 agent，只许派 `reviewer`；`reviewer` 只读，只能跑 `git diff`，最多 8 步。

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "agents": {
    "orchestrator": {
      "description": "Plans work and delegates review",
      "mode": "primary",
      "permissions": [
        { "action": "subagent", "resource": "*", "effect": "deny" },
        { "action": "subagent", "resource": "reviewer", "effect": "allow" }
      ]
    },
    "reviewer": {
      "description": "Reviews current changes without modifying files",
      "mode": "subagent",
      "model": "anthropic/claude-sonnet-5-5#high",
      "system": "Report findings in severity order with file and line references.",
      "steps": 8,
      "permissions": [
        { "action": "*", "resource": "*", "effect": "deny" },
        { "action": "read", "resource": "*", "effect": "allow" },
        { "action": "read", "resource": "*.env", "effect": "deny" },
        { "action": "read", "resource": "*.env.*", "effect": "deny" },
        { "action": "glob", "resource": "*", "effect": "allow" },
        { "action": "grep", "resource": "*", "effect": "allow" },
        { "action": "shell", "resource": "git diff *", "effect": "allow" }
      ]
    }
  }
}
```

`reviewer` 的规则这样读：第一条全禁，后面的逐项放开。第三、四条最容易被漏掉——agent 规则排在出厂的基础策略之后，`read` `*` 的 allow 会把出厂的 `.env` `ask` 盖掉，所以要在这里把 `.env` 重新 deny 一遍。放进去之后对主 agent 说一句：

```text
Use the reviewer subagent to review my current changes.
```

## 踩坑

每条按「症状 → 原因 → 解法」：

**1. 建了个 agent 想当子 agent 用，结果它出现在主 agent 列表里**
- 原因：V2 里新建自定义 agent 的 `mode` 默认是 `primary`（V1 是 `all`）。`primary` 的含义是「作为会话的主 agent 运行」，不声明 `subagent`，它就出现在主 agent 列表里，`subagent` 工具也用不了它。
- 解法：显式写 `mode: subagent`。

**2. Markdown 文件里把系统提示写成 `prompt:`，或者顶层写了 `temperature`、`tools`**
- 原因：这些都是 V1 旧字段。
- 解法：系统提示写正文；权限写 `permissions`；采样参数配到 provider、model 或 variant。

**3. 只在提示里写「不要改文件」，agent 照样改了**
- 原因：`system` 只是文字约束，`hidden` 只管可见性。模型照着 `system` 做事，但真要落盘时拦住它的是权限规则，不是这句话——没写 deny，就还按全局规则走。
- 解法：在 agent 的 `permissions` 里 deny `edit` 和 `shell`。

**4. 配了 `request.body` 里的 `temperature`，没生效**
- 原因：V2 会话运行器保留这些值，但还不随请求发送。
- 解法：到 provider、model 或 model variant 上配。

**5. 以为子 agent 的权限是父 agent 的子集**
- 原因：权限不继承。父 agent 的 `subagent` 权限只管能不能派它出去。这是有意的：派不派由父 agent 决定，出去之后能干什么由子 agent 自己的档案决定，两道闸门分开配，才不会出现父 agent 权限宽、子 agent 跟着宽。
- 解法：每个 agent 自己写 `permissions`。

**6. 等子 agent 返回，结果父 agent 已经结束回合了**
- 原因：子 agent 永远在后台，调用立即返回 `sessionID`，和后台 shell 是同一种模式：立即返回，结束时通知会话。
- 解法：这是设计行为。父 agent 在子 agent 空闲时收到 `<subagent>` 消息；要追问就带上 `sessionID`。

**7. 子 agent 说「找不到你说的那个讨论」**
- 原因：子 agent 跑在全新的上下文里。
- 解法：`prompt` 写完整，别依赖父会话里的信息。

**8. 按 ID 切到另一个主 agent，模型没跟着变**
- 原因：会话单独保存自己选中的模型，按 ID 选主 agent 不会改变它。
- 解法：要换模型就在会话里另选。

**9. `default_agent` 指向的 agent 没被用上**
- 原因：它必须存在、可见、支持 primary 使用，否则回落到 `build`；而且改设置不影响已有会话。
- 解法：检查这三个条件；已有会话手动切。

**10. 子 agent 跑到一半突然只回了一段文字总结**
- 原因：到了 `steps` 的最后一步，工具被移除，模型被要求用文字总结。
- 解法：这是 `steps` 的设计行为，按需调大上限；新的用户输入会重置额度。

**11. 把 `hidden: true` 当成了权限限制**
- 原因：`hidden` 只管可见性——从常规列表、交互发现和 subagent 目录里移除。
- 解法：要限制行为，用 `permissions`。

**12. 在多个配置文件里定义同名 agent，权限和预想的不一样**
- 原因：同名定义按配置顺序合并，标量替换、`request` 按键合并、权限规则追加。
- 解法：记住规则是追加而不是替换，后面写的 deny 仍然生效（最后匹配胜出）；不想让它存在，就用 `disabled: true`。

## 决策指引

这张表按「目标」查写法。该不该拆、为什么，看上一节；每一行的「别这么做」就是选错的代价。

| 你的目标 | 怎么做 | 别这么做 |
|---|---|---|
| 只是查代码、读网页 | 直接用内置 `explore` | 自己建一个功能重复的 |
| 多步研究，可能要改文件 | 内置 `general` | — |
| 固定流程的代码评审 | 自建 `subagent`：deny `edit`、`shell`，`system` 写清输出格式 | 每次口头叮嘱 |
| 高风险任务（删文件、改生产配置、跑迁移） | 交给权限收紧的专用 agent | 放开 `build` 的权限 |
| 控制谁能派谁 | `subagent` 动作：先 `*` deny，再放行例外 | 指望模型自觉 |
| 防止子 agent 烧 token | `steps` 设上限 | — |
| 去掉不想要的内置 agent | `"plan": { "disabled": true }` | — |
| 统一默认主 agent | `default_agent` | — |
| 某个 agent 不想出现在列表里 | `hidden: true` | 把 `hidden` 当权限 |

**按深浅抄作业**：小白直接用内置的 `explore` / `general`；进阶写一个只读的 reviewer（本文的 Markdown 示例复制即用）；资深用 `subagent` 权限把「谁可以派谁」锁死（编排 agent 只能调 `reviewer`），再给子 agent 设 `steps` 上限，防死循环烧 token。

## 读完这篇去看哪

- 规则的匹配语法、顺序和默认策略：[07-Permission](./07-Permission.md)。本文只写了 agent 这一层的 `permissions` 怎么写，全局规则和 agent 规则怎么叠，在那篇。
- `subagent` 工具和其它内置工具：[14-内置工具](./14-内置工具.md)。
- 模型、`#variant` 和真正生效的请求参数配在哪：[04-Provider](./04-Provider.md)。
- 项目指令和 skill 为什么会被追加进 agent 的提示：[03-AGENTS](./03-AGENTS.md) 和 [05-Skill](./05-Skill.md)。
- 多个配置文件的加载顺序，也就是「同名 agent 怎么叠」的另一半：[13-配置详解](./13-配置详解.md)。
- 会话快照与压缩：[18-会话快照与压缩](./18-会话快照与压缩.md)。隐藏的 `compaction` agent 只做维护、不能被直接选，压缩这条线去那篇看。

## 参考来源

- [OpenCode Docs — Agents](https://opencode.ai/docs/agents/)（2026-11-23 抓取，2026-11-24 复核）
- [OpenCode Docs — Tools](https://opencode.ai/docs/tools/)（2026-11-23 抓取，2026-11-24 复核）
- [OpenCode Docs — Permissions](https://opencode.ai/docs/permissions/)（2026-11-23 抓取，2026-11-24 复核）

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
