# Subagent（子代理）

> 这次会话里派出去干活的分身——独立上下文里跑子任务，干完只回报结论，不污染主对话。本篇把「分身的边界」讲透：它能看什么、不能看什么、能开多少个、嵌套几层、怎么续命，以及 Agent Teams 的可用级玩法。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 上下文与缓存机制见 [19-上下文与成本](./19-上下文与成本.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md)
>
> 对照 [code.claude.com/docs/en/sub-agents](https://code.claude.com/docs/en/sub-agents)（+ [`agent-teams`](https://code.claude.com/docs/en/agent-teams)、[`worktrees`](https://code.claude.com/docs/en/worktrees)、[`prompt-caching`](https://code.claude.com/docs/en/prompt-caching)）核实，核实日期 **2026-11-17**。CC 版本以官方为准。
>
> **2026-11-24 复核**：对照官方文档 2026-11-23 缓存重核 [`sub-agents`](https://code.claude.com/docs/en/sub-agents)、[`agent-teams`](https://code.claude.com/docs/en/agent-teams)、[`agents`](https://code.claude.com/docs/en/agents)、[`workflows`](https://code.claude.com/docs/en/workflows)、[`worktrees`](https://code.claude.com/docs/en/worktrees)、[`prompt-caching`](https://code.claude.com/docs/en/prompt-caching)。本轮纠正两处漂移：并行方式官网已从四种扩成**五种**（新增 Projects）；`/agents` **只打印通知**、不再开面板。本轮补齐：内置子代理清单与收窄办法、队友的显示模式设置（`teammateMode`）、队友模型选择顺序、队友先规划后实现、worktree 隔离的四道检查。两页缓存各有截断（`sub-agents` 止于「Configure subagents」、`agent-teams` 止于「Shut down teammates」），截断点之后的条目沿用 2026-11-17 核实口径，以官方为准。

**① 一句话**：Subagent 是「你这次会话里派出去干活的分身」——它在独立的上下文里跑一个子任务（比如「搜遍代码库找所有用到 X 的地方」），干完只把结论汇报回来，不污染你主对话。

落到实现上，一个 subagent 有四样自己的东西：自己的上下文窗口、自己的 system prompt、指定的一组工具、独立的权限。它**自己发请求**，这些请求和主对话计入同一份额度——分身不送额外配额，只是换个地方花。

**② 为什么需要**：有些任务（全库搜索、读一堆日志）会产生海量中间结果，全堆进主对话会撑爆上下文、还用不上。派一个 subagent 去干，它只回报「我找到了 A、B、C 三处」，主对话保持清爽。

官方列了五个收益，每个对应一种用法：

| 收益 | 怎么得到 |
|---|---|
| 保住上下文 | 探索和实现都挪出主对话 |
| 强制约束 | 限制 subagent 能用的工具 |
| 复用配置 | 用户级 subagent 跨项目通用 |
| 专门化 | 给某个领域写聚焦的 system prompt |
| 控制成本 | 把任务路由给 Haiku 这类更快、更便宜的模型 |

什么时候该写一个自定义 subagent：你发现自己反复派出同一类工人、带着同样的指令。

**③ 第一次怎么用**：

- **自动委派**：CC 内部需要时会自动派 subagent（你能在日志里看到 `Agent` 工具调用——v2.1.63 起 `Task` 工具已更名 `Agent`，旧写法仍作别名），不用手动管。
- **自然语言委派**：直接说「开一个 reviewer 子代理，检查这次改动的回归风险」，CC 会建。
- **并行委派**：「并行开两个子代理：1 个查后端接口变更，1 个查前端样式回归」。
- **自定义专职子代理**：写一个 `.claude/agents/reviewer.md`（frontmatter 指定工具权限和系统提示），CC 在合适场景委派给它。

这一步最容易漏：**`/agents` 现在不开面板**。它只打印一条通知，提醒你直接问 Claude 或编辑 `.claude/agents/` 和 `~/.claude/agents/`。只有 v2.1.197 及更早版本，`/agents` 才打开交互向导——带一个列出在跑 subagent 的 **Running** 标签页，和一个增删改的 **Library** 标签页。

最省事的建法是让 Claude 替你写。官方 quickstart 三步：

**1. 描述你要的 subagent 和存放位置**

```text
Create a personal code-improver subagent in ~/.claude/agents/ that scans
files and suggests improvements for readability, performance, and best
practices. It should explain each issue, show the current code, and
provide an improved version. Make it read-only and have it use Sonnet.
```

Claude 写出的文件带 `name`、`description`、`tools` 列表、`model` 和一段 system prompt。

**2. 检查文件**：打开 `~/.claude/agents/code-improver.md`，确认 frontmatter 与你要的一致：

```markdown
---
name: code-improver
description: Scans files and suggests improvements for readability, performance, and best practices. Use after writing or modifying code.
tools: Read, Grep, Glob
model: sonnet
---

You are a code improvement specialist. For each issue you find, explain
the problem, show the current code, and provide an improved version.
```

放在 `~/.claude/agents/`，本机每个项目都能用；只想给一个项目用，就挪到那个项目的 `.claude/agents/`（两种作用域的取舍见下文「作用域与调用」）。

**3. 试跑**

```text
Use the code-improver agent to suggest improvements in this project
```

transcript 里这次委派是一行工具调用：subagent 名字后跟一句任务简介，比如 `code-improver(Suggest code improvements)`。Claude 找不到新建的 subagent？重启 CC 再试。

我自己常驻的是一个后端审查员，只读、只报结论：

```markdown
---
name: backend-reviewer
description: 检查 Java 后端改动的回归风险和缺失测试。
tools: Read, Grep, Glob, Bash
model: inherit           # 可选：sonnet/opus/haiku/fable/完整模型 ID/inherit（默认继承主对话）
effort: high             # 可选：覆盖会话 effort
skills: [my-backend-check]  # 可选：启动时预载哪些 skill 全文进上下文
---
你是 Java 后端审查员。检查改动是否影响：消息链路、协议兼容、
线程池、缓存一致性。只回报结论，不改动文件。
```

**④ Subagent 三个入口**：

| 入口 | 作用 | 何时用 |
|---|---|---|
| Agent 工具（自动派） | 子任务委派到独立上下文 | 日常并行、搜索型任务 |
| `.claude/agents/*.md` | 项目级代理定义 | 本仓库专用角色（审查员、红队） |
| `~/.claude/agents/*.md` | 用户级代理定义 | 跨项目复用的角色 |

## 内置子代理：先认人，再谈自定义

CC 自带一批 subagent，交互会话里默认注册，Claude 在合适时自动派。它们都继承父对话的权限规则，多数只带受限的工具集。

| 内置代理 | 模型 | 工具 | 什么时候被派 |
|---|---|---|---|
| `Explore` | 主对话的模型（分叉规则见下） | 只读工具；`Write`、`Edit` 被拒 | 找文件、搜代码、摸代码库。Claude 派它时会指定彻底程度：`quick`（定点查）、`medium`（均衡）、`very thorough`（全面分析） |
| `Plan` | 继承主对话；设了 `CLAUDE_CODE_SUBAGENT_MODEL` 并强制时除外 | 只读工具；`Write`、`Edit` 被拒 | plan 模式下的调研（见 [09-Plan-mode](./09-Plan-mode.md)） |
| `general-purpose` | 默认主对话模型，按继承顺序解析 | subagent 可用的全部工具 | 既要探索又要改动、要复杂推理、或有多个相互依赖步骤的任务 |
| `claude` | 没有自己的模型；被当 subagent 派出时按继承顺序 | subagent 可用的全部工具 | 任务不适合更专门的代理时的兜底；也是代理视图分派的后台会话的默认代理 |
| `statusline-setup` | Sonnet | — | 你跑 `/statusline` 配状态栏时 |
| `claude-code-guide` | Haiku | — | 你问 Claude Code 的功能时 |
| `web-fetch` | Haiku；用不了 Haiku 时用发起它的会话的模型 | — | 会话用这个 subagent 读网页时 |

`Explore` 的模型有一条分叉：主对话跑 Fable 时，`Explore` 跑 Opus 还是留在 Fable，取决于你怎么接入。用 Claude 订阅、Anthropic Console 账号，或经 `ANTHROPIC_BASE_URL` 走 LLM gateway，`Explore` 跑 `opus` 别名解析出的 Opus 模型；走 Amazon Bedrock、Google Cloud 的 Agent Platform、Microsoft Foundry、Claude Platform on AWS 或 Claude apps gateway，`Explore` 留在 Fable。

三条要点：

- **Explore 和 Plan 启动时不带 CLAUDE.md、也不带 git 状态快照**——为了让调研又快又便宜。
- **同名覆盖**：用户级或项目级定义一个叫 `Explore` 的 subagent 会覆盖内置的，并保留它自己的 `model` 字段。想让探索跑在便宜模型上，就定义一个 `model: haiku` 的 `Explore`。
- **兜底不能丢**：Agent 工具调用省略 `subagent_type`、而会话里没有 `general-purpose` 可兜底时，直接报 `subagent_type is required`。

收窄内置子代理的四条路：

| 想要 | 做法 |
|---|---|
| 只拦某个内置类型 | 加进 `permissions.deny`，如 `Agent(Explore)` |
| 完全不许委派 | 用 `permissions.deny` 拒掉 `Agent` 工具本身 |
| 只去掉内置 `Explore` 和 `Plan` | 设 `CLAUDE_CODE_DISABLE_EXPLORE_PLAN_AGENTS=1`（v2.1.198+）；Claude 改为自己直接读文件、探索 |
| `-p` / Agent SDK 里只留自己的 | 设 `CLAUDE_AGENT_SDK_DISABLE_BUILTIN_AGENTS=1`，移除全部内置类型 |

## 自定义 Subagent 的 frontmatter（谁能用什么）

> 只需要 `name` + `description`，其余全是可选项。**`tools` 是权限核心**——写错等于给子代理开错门。v2.1.296+ 起，frontmatter 里有 CC 认不出的顶层字段时会写进 debug 日志并给出「你可能想写的字段名」提示。

| 字段 | 必填 | 作用 |
|---|---|---|
| `name` | 是 | 唯一标识，小写字母+连字符、**至多 256 字符**、不能含 `:`（保留给插件 `my-plugin:reviewer`）；文件名不必同名；hooks 的 `SubagentStart` 事件以 `agent_type` 收到它 |
| `description` | 是 | Claude 靠它判断何时委派给你，写清「什么时候用」。描述会占上下文：自定义代理（不含内置）的描述合计超 15,000 token 时，启动会警告并给出总 token 数（仍会加载）——把细节挪进 system prompt，它只在该 subagent 运行时才加载 |
| `tools` | 否 | 工具**白名单**；省略 = 继承 subagent 全部可用工具 |
| `disallowedTools` | 否 | 工具**黑名单**，从继承/指定列表里删；带限定符的条目（如 `Bash(git push *)`）也是删整个工具 |
| `model` | 否 | `sonnet`/`opus`/`haiku`/`fable`/完整模型 ID/`inherit`（默认按继承顺序解析，见下文） |
| `permissionMode` | 否 | `default`/`acceptEdits`/`auto`/`dontAsk`/`bypassPermissions`/`plan`（`manual` 是 `default` 的别名）；插件 subagent 忽略。六种模式的差别见 [09-Plan-mode](./09-Plan-mode.md) |
| `maxTurns` | 否 | 最大 agentic 轮数，到点输出被标记为 partial，Claude 可续跑（v2.1.246+） |
| `autoCompactWindow` | 否 | 该 subagent 专属的自动压缩窗口，100000~1000000 token（v2.1.296+） |
| `skills` | 否 | 启动时预载 skill **全文**进上下文（不是只载描述），最多前 32 个名字；`disable-model-invocation: true` 的 skill 载不了 |
| `mcpServers` | 否 | 该 subagent 可用的 MCP 服务器（引用已有名或内联定义，内联需信任 agent 文件所在目录）；插件忽略 |
| `hooks` | 否 | 作用域到该 subagent 的 hooks；插件忽略 |
| `memory` | 否 | 跨会话记忆：`user`（`~/.claude/agent-memory/<name>/`）/`project`（`.claude/agent-memory/`）/`local`（`.claude/agent-memory-local/`），各自对应 `MEMORY.md` 前 200 行或 25 KB |
| `background` | 否 | `true` 时 Claude 想前台跑也留在后台 |
| `omitClaudeMd` | 否 | `true` 时启动不带用户/项目/本地 CLAUDE.md（托管策略文件仍加载）；`--agent` 跑主会话时忽略（v2.1.271+） |
| `effort` | 否 | 覆盖会话 effort（`low`~`max`，档位随模型） |
| `isolation` | 否 | `worktree` 时在临时 git worktree 里跑，默认从仓库默认分支分叉；无改动自动清理 |
| `color` | 否 | 任务列表 / transcript 里的显示色（red/blue/green/yellow/purple/orange/pink/cyan） |
| `initialPrompt` | 否 | 用 `--agent` 或 settings `agent:` 启动为主会话时的首条用户消息（命令与 skill 会被处理）；插件忽略 |
| `experimental` | 否 | 实验选项映射；当前支持 `cacheTtl: 5m/1h` 设该 subagent 请求的缓存 TTL（v2.1.248+，订阅用量积分态下 `1h` 被忽略）——注意写在 `experimental` 里，不写在顶层 |

**CC 会静默跳过的坏文件**（debug 日志里有记录）：`---` 不是文件第一行（当普通文档）、无 `name`（当旁边的说明文档）、`name` 以 `-` 开头/含 `:`/超 256 字符（报错跳过）、有 `name` 无 `description`（跳过）、YAML 解析失败（跳过）。会话前自查：`claude plugin validate .claude/agents` 能查出解析不了的文件（v2.1.233+）。

**`tools` 白名单语义**（人话版翻译）：

- **白名单 + 黑名单都设**：先剥 `disallowedTools`，再对剩余池解析 `tools`，两者都列的工具被移除。
- **MCP 服务器级模式**：`mcp__<server>` 或 `mcp__<server>__*` 批量授权/移除整台服务器的工具；黑名单里写 `mcp__*` 移除所有 MCP 工具。
- **`Agent(agent_type)` 语法**（仅 `claude --agent` 主线程生效）：`tools: Agent(worker, researcher), Read, Bash` 限定只能派这两种子代理；裸 `Agent` 可派任意；**不写 `Agent` 则完全不能派子代理**。
- **零工具失败**：`tools` 全解析不到时 CC 拒绝启动，Agent 工具报 `Agent would be spawned with zero tools`——排查路径错误首选看它。

**模型继承顺序**：本次调用的 `model` 参数 → frontmatter `model` → `CLAUDE_CODE_SUBAGENT_MODEL` 环境变量 → 主对话模型（v2.1.251 前环境变量排第一，升级注意）。家族别名（如 `opus`）在主对话正是该家族时解析为主对话同款（含 `[1m]` 扩展窗口）。v2.1.198+ 继承主会话的 extended thinking 开关。**要全员钉死一个模型**：`CLAUDE_CODE_SUBAGENT_MODEL` + `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1`（v2.1.257+，连内置 Explore 都换、frontmatter 与调用参数全忽略——fork 和 `model: inherit` 的 skill 分身除外）。查分身实际跑在哪个模型上：`/tasks`，行内标注模型与 effort。

**作用域与调用**：

- 作用域优先级：托管设置 > `--agents` flag > 项目 `.claude/agents/` > 用户 `~/.claude/agents/` > 插件。project/user 目录**递归扫描**，身份只看 `name`。
- 调用方式四种：自动委派、自然语言（「用 test-runner 修下失败的测试」）、**@-提及** `@"code-reviewer (agent)" 看下认证改动`（也可手打 `@agent-code-reviewer`）、整会话 `claude --agent code-reviewer`（或 settings `"agent": "code-reviewer"`）。
- 禁用某个子代理：settings 里 `"permissions": {"deny": ["Agent(Explore)", "Agent(my-agent)"]}`，或 `claude --disallowedTools "Agent(Explore)"`。
- **按调用参数拦**：deny / ask 规则可以匹配 Agent 调用的顶层参数，如 `Agent(model:opus)`（拦要 Opus 档的调用）、`Agent(isolation:worktree)`（拦要 git worktree 的调用）。规矩有五条：一条规则只写一个参数（`model` 和 `isolation` 都卡就写两条）；值支持 `*` 通配，不带 `*` 是精确匹配；Claude 没传的参数永远匹配不上（`Agent(model:*)` 拦不住没传 `model` 的调用）；比对的是 Claude 发出的原始值、不做归一化（`Agent(model:opus)` 匹配别名 `opus`，不匹配完整模型 ID）；冒号两侧空格忽略。想看 Claude 实际发了什么参数：

```bash
claude -p "Use a subagent on Opus to list the test files" --output-format stream-json --verbose
```

在输出里找 `name` 为 `Agent` 的 `tool_use` 块，它的 `input` 就是参数名和值。

## subagent 能用什么工具：三道过滤器

**第一道：所有 subagent 一律移除的工具**（写进 `tools` 也没用）：

| 被移除的工具 | 原因 |
|---|---|
| `AskUserQuestion` | 分身不该停下来等你 |
| `EnterPlanMode` | 规划模式是主会话的事 |
| `ExitPlanMode` | 除非该 subagent 自己 `permissionMode: plan` |
| `EndConversation` | 只能终结主会话 |
| `ScheduleWakeup` | 定时唤醒不归分身管 |
| `WaitForMcpServers` | 等服务器重连由主会话负责 |
| `Workflow` | 工作流引擎另行管控 |
| `Agent` | 仅当该 subagent 已到嵌套深度上限（见下节；fork 保留工具但调用即报错） |

**第二道：后台 subagent 的精简内置工具集**（后台是交互会话的默认形态）。保留全部 MCP 工具，内置工具只剩：`Read`、`Grep`、`Glob`、`LSP`（v2.1.280+）、`Bash`、`PowerShell`、`Edit`、`Write`、`NotebookEdit`、`WebFetch`、`WebSearch`、`TodoWrite`、`Skill`、`ToolSearch`、`EnterWorktree`、`ExitWorktree`、`Monitor`、`TaskStop`、`SendMessage`、`Artifact`（加上报告通道 `SubagentHandback`）。**同一个定义前台后台解析出的工具集不同**——前台被砍剩零个才会报错。队友（agent team）另加任务与定时工具：`TaskCreate`/`TaskGet`/`TaskList`/`TaskUpdate`/`CronCreate`/`CronDelete`/`CronList`。

**第三道：`tools`/`disallowedTools` 白黑名单**（上一节语义）。**fork 跳过全部三道**——精确继承主对话的工具池。

**前台 vs 后台怎么定**（取第一个命中的规则）：agent team 队友派的子代理强制前台（定义 `background: true` 直接报错）；`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1` 强制前台；交互会话默认 fork mode 开——一律后台跑；`-p`/SDK 默认 fork mode 关——Claude 按需选前台（要结果才继续时）或后台，`background: true` 可强制钉后台。后台分身的权限提示会浮到主会话（Esc 拒单个调用不停分身）；`Ctrl+B` 可把跑着的任务丢后台。

## subagent 的上下文：看得到什么、看不到什么

**每个 subagent 从一个全新的空上下文开始**。非 fork 分身的初始上下文由六件东西组成：

| 初始上下文组成 | 内容 |
|---|---|
| system prompt | **分身自己的提示词**（markdown 正文或 `prompt` 字段）+ CC 追加的环境详情——不是主对话那套 system prompt |
| 委派消息 | Claude 交接任务时写的 delegation prompt |
| CLAUDE.md 全层级 | 主对话加载的每一层都带上（`~/.claude/CLAUDE.md`、项目规则、`CLAUDE.local.md`、托管策略、`AGENTS.md`）——**内置 Explore 和 Plan 分身不带**；`omitClaudeMd: true` 只留托管文件 |
| git 状态快照 | 分身启动时新读一份；worktree 里的分身拿到的是 worktree 的分支与提交（Explore/Plan 一律不带；`includeGitInstructions` 关闭时也没有） |
| 预载 skills | `skills` 字段点名的 skill 全文 |
| 兄弟名单 | 一条 system reminder 列出 `main` 和会话里其他有名代理——`SendMessage` 的合法收件人（工具集含 `SendMessage` 且至少有一个命名兄弟时出现） |

**看不到的东西**（对照表，排障时先想这里）：

| 主对话有 | 分身看不到 | 说明 / 绕法 |
|---|---|---|
| 完整对话历史 | ✗ | fork 例外（继承全量）；要把上下文带过去就写进委派消息 |
| output style | ✗ | 分身跑自己的 system prompt |
| auto memory | ✗ | 想给分身持久记忆用 `memory` 字段（自建 `agent-memory/<name>/`） |
| 已调用的 skill 正文 | ✗（预载的除外） | 运行中仍可通过 Skill 工具调用项目/用户/插件 skill |
| 已读过的文件 | ✗ | 它得自己读；「ignore vendor/」这类规则要重述进委派消息 |
| 主对话的上下文窗口大小 | ✗ | 窗口按分身自己的模型定，委派小窗口模型就是小窗口 |

> 主对话读分身结果时仍带着你的完整 CLAUDE.md，所以多数规则不必传给分身——**必须传的**（如「别碰 vendor/」）重述在委派 prompt 里。

**为什么分身白蹭不到主对话的缓存**（机制推导）：prompt 缓存按请求**前缀**精确匹配，每个模型各有一份缓存。分身的第一条请求是「分身自己的 system prompt + 它那套工具定义 + 委派消息」，从第一层起就和主对话的前缀不同，所以每个分身都得自己把缓存焙热一遍；换了模型或 effort 档（多数模型每个 effort 档各有一份缓存），更是另一份缓存。fork 是唯一的例外——它继承完整对话上下文，首请求可以直接命中主对话已缓存的前缀。

## 硬限制：并发、嵌套、续命

**并发上限**：默认 **20 个** subagent 同时在跑。超限时 Agent 工具直接失败，报 `Concurrent subagent limit reached`，并告诉 Claude 不要重试；跑着的数量降回限内即可再派。改限：环境变量 `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS`（任意正整数；需 v2.1.217+；ultracode 档的会话豁免此限制）。三个边界：会话累计派多少个**没有**上限；`/subtask` 起的会话内 fork 占槽但**不会被此限拦**；**恢复已完成的 subagent 不检查此限**，可以把在跑数顶到限上。工作流代理和 agent team 队友走各自的限额。

**嵌套深度**：默认 subagent 可以再派 subagent，**最多三层**（主对话之下）。到深度上限时 CC 从分身工具列表里直接收走 `Agent` 工具——它自己干完委托的活、只交一份摘要（fork 例外：工具留着、调用报错）。改限：`CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH`（设 `1` 关闭嵌套）。嵌套分身默认等下级报告；`-p`/SDK 下关掉 fork mode 后嵌套走后台。终端里嵌套分身以树形展示，有下级的行标 `(+N)`。

**续命（resume）**：每次 Agent 调用都是**新实例**，不是延续。要接着干：直接说「继续那个 code-reviewer 的工作」——Claude 用 `SendMessage` 工具按 agent ID 或名字唤醒它，**完整历史（含工具调用与推理）都在**。要点：

- 分身完成时 Claude 拿到 agent ID；**内置 Explore / Plan 是一次性的，不给 ID、无法续**——要续就用 `general-purpose` 或自定义代理。
- `maxTurns` 到点的输出标 partial，续跑即可接着干。
- 恢复的动作不占并发检查；恢复的 run 沿用首跑的工具集，还能接着吃首跑焙热的 prompt 缓存。
- 分身 transcript 落盘在 `~/.claude/projects/{project}/{sessionId}/subagents/agent-{agentId}.jsonl`，**主对话压缩不影响它们**（独立文件）；你在 `/tasks` 面板选中分身直接打字也能唤醒它。
- 你自己在 `/tasks` 按 `x` 停掉的分身不会自动复活——Claude 再发消息会被拒。
- 安全边界：任何代理消息都**不能替代你批准权限提示**，也不能改分身的权限设置、CLAUDE.md、配置。

---

## 并行方式：官网现在列五种

> Subagent 只是 CC「同时干多件事」的方式之一。选错了方式，协调成本和 token 消耗差一个量级。
>
> 对照 [agents 官网](https://code.claude.com/docs/en/agents)（2026-11-24 复核）。**官网已从四种扩成五种**——Projects 是后加的。代理视图、动态工作流、跨会话消息的细节本篇只留一句话，深入见对应章节。

| 方式 | 它是什么 | 何时用 | 深入 |
|---|---|---|---|
| **① 子代理 Subagent** | 一个会话内委派的工作人员，在自己的上下文里跑辅助任务，**只把摘要回报回主对话** | 辅助任务会产生海量中间结果（搜索结果、日志、文件内容）淹没主对话，而你不需反复引用这些内容 | 本篇 |
| **② 代理视图 Agent view** | 一个屏幕来分派和监控**后台**运行的会话，用 `claude agents` 打开（**研究预览**） | 你有多个独立任务，想一次性交付、一目了然看状态，只在需要时介入 | 见 [21-多端协同](./21-多端协同.md) |
| **③ 代理团队 Agent teams** | 多个协调的会话，共享任务列表 + 代理间消息，由主导者管理（**实验性，默认禁用**） | 希望 Claude 自己把项目拆成几份、分配下去、并保持工作人员同步 | 本篇后半 |
| **④ Projects** | claude.ai/code 或桌面端里的一个持续对话；Claude 起若干并行会话（threads），跑在云端，或按你的要求经 Remote Control 跑在你电脑上（Pro、Max、Ultra 公测） | 工作横跨很多任务、持续数天到数周，关机也得继续跑；你更愿意描述一次，而不是逐个分派和跟踪 | 本篇不展开，见官网 [`claude-projects`](https://code.claude.com/docs/en/claude-projects.md) |
| **⑤ 动态工作流 Dynamic workflows** | 一个**脚本**驱动许多 subagent 并交叉检查其结果 | 任务对少数几个 subagent 来说太大，或想对结果**互相验证**：全库审计、500 文件迁移、交叉检查研究、多角度起草计划 | 见 [23-Mods与动态工作流](./23-Mods与动态工作流.md) |

> 官网原文：「在每种方法中，工作人员都是 Claude 会话。要涉及不同的工具，请将其作为 MCP server 公开给 Claude。」——即并行的是会话，工具差异通过 MCP 暴露。

**三样配套工具**（支撑并行，本身不是运行代理的方式）：

| 工具 | 作用 | 深入 |
|---|---|---|
| Worktree | 给每个会话一份单独的 git 检出，并行会话各改各的副本；从代理视图分派的会话在改文件前会先移进自己的 worktree；你派的 subagent 也可以各得一份 | 本篇「worktree」一节 |
| 跨会话消息 | 让 Claude 列出并给你本机、其它机器或云上的其它 CC 会话发消息——你自己跑的会话之间传发现和状态 | 见 [20-会话管理](./20-会话管理.md) |
| `/batch` | 一个 skill：让 Claude 把一个大改拆成 **5~30 个 worktree 隔离的 subagent**；是 subagent + worktree 的打包用法，不是独立的协调风格 | 本篇不展开 |

**还有三样也别混**（都在你不逐步盯着的情况下跑 Claude，但解决的不是「拆活给多个代理」）：

- **后台 bash 命令**：跑一条 shell 命令、不阻塞对话，不起代理。
- **分叉子代理（forked subagent）**：继承你**完整对话上下文**的 subagent——它是「生成子代理的一种方式，不是一个单独的界面」。会话内用 `/subtask` 起；fork mode 开着时 Claude 也会自己起。要把整个会话复制成一个新的**后台会话**并排跑，用 `/fork`。代理视图关掉时，起分叉子代理的命令就是 `/fork`，`/subtask` 不可用。
- **云定时任务**：按计划在云端跑一个会话，不是在你机器上并行。

### 选择三问（决策框架）

**问 1 —— 谁来协调工作？**

| 协调者 | 选哪种 |
|---|---|
| Claude 在一个对话里委派并收集结果 | **子代理** |
| 你交付独立任务、稍后回来检查 | **代理视图**（`claude agents`） |
| Claude 计划、分配、监督一组工作人员 | **代理团队**（实验，默认关） |
| 脚本而非 Claude 的逐轮判断来维持协调 | **动态工作流** |

**问 2 —— 工作人员之间需要互相通信吗？**

- **子代理**：把结果报回生成它的那个对话；Claude 生成时起了名的 subagent 之间也能互发消息。
- **代理视图**：会话只向你报告。
- **你自己跑的会话**（含从代理视图分派的）：可以用跨会话消息传发现。
- **代理团队**：队友直接互发消息；有 Task 工具的还共享任务列表。

**问 3 —— 任务会触碰相同文件吗？**

- 用 worktree 隔离。子代理和你自己运行的会话可以各用单独的 worktree；从代理视图分派的会话在改文件前会先移进自己的 worktree。
- **代理团队不在 worktree 里隔离队友**——必须人工分区工作，让每个队友拥有不同的文件集，否则会撞文件。

![图：CC 并行干活的四种方式怎么选（选择三问）](../assets/cc-subagent-choice.png)

（配图绘制于官网还是四种方式时；第五种 Projects 见上表。）

### 易混命令区分（一图看清）

> 对照 [agents 官网](https://code.claude.com/docs/en/agents)「Check on running work」节（2026-11-24 复核）。`/agents` 与 `claude agents` 是最易混的点。

| 命令 | 作用 | 官网原文要点 |
|---|---|---|
| **`claude agents`** | **代理视图**（后台会话监控屏） | 一个屏幕显示每个会话、其状态、哪些需要你的输入；**尽管名称相似，`/agents` 与 `claude agents` 是分开的** |
| **`/agents`** | 只打印一条通知，指向 subagent 文件位置 | 要创建/编辑自定义 subagent，直接问 Claude 或改文件；v2.1.197 及更早才是带 Running / Library 标签页的向导 |
| **@-提及的候选列表** | 当前会话里**有名的后台 subagent** 带状态出现在 @-提及的自动补全里 | 这是官网「查看在跑的工作」里给的 subagent 观察点 |
| **`/tasks`** | 列出当前会话后台的每一项 | 对每个项目让你检查、附加、停止（别名 `/bashes`）；**已完成的 subagent 也在列表里**；v2.1.242+ 行内显示分身所用模型与 effort |
| **`/workflows`** | 动态工作流的进度视图 | 列出运行中和已完成的运行、每个运行所处的阶段、多少代理已完成；会话里只有一个运行时跳过列表直接打开它 |
| **`/batch`** | 大改拆 PR 的捆绑 skill（**非协调风格**） | 让 Claude 把一个大改拆成 **5~30 个 worktree 隔离的子代理，每个开一个 PR**；官网明确把它归为「不是运行代理的方式」，是子代理 + worktree 的打包 |

> 记忆口诀：`claude agents` 看后台会话、`/agents` 只提醒你去改文件、在跑的 subagent 看 `/tasks` 和 @ 候选、`/workflows` 看脚本驱动的工作流、`/batch` 是拆 PR 的 skill。

### Subagent vs Agent team 对比

> 对照 [`agent-teams`](https://code.claude.com/docs/en/agent-teams) 官网「Compare with subagents」节（2026-11-24 复核）。

| 维度 | 子代理 Subagent | 代理团队 Agent team |
|---|---|---|
| **上下文** | 独立上下文窗口，结果返回给调用方（fork 例外，继承全量） | 每个队友独立上下文窗口，**完全独立** |
| **通信** | 向调用方返回一个结果；Claude 生成时起了名的 subagent 之间也能互发消息 | 队友之间直接互发消息；**可直接与个别队友互动，无需通过主导者** |
| **协调** | 主对话统一调度 | 靠消息自我协调；有 Task 工具的代理再加一张共享任务列表 |
| **文件隔离** | 各自可用单独 worktree | **不在 worktree 里隔离队友**，必须分区让队友拥有不同文件集 |
| **令牌成本** | 较低：结果摘要后回到主上下文 | 较高：每个队友是一个独立的 Claude 实例（官网提醒：「同时运行多个会话或 subagent 会成倍增加 token 用量」） |
| **何时选** | 只在乎结果的聚焦任务 | 需要讨论与协作的复杂工作：队友要分享发现、相互质疑、自己协调 |

### worktree 自动隔离、分叉子代理、baseRef

> 对照 [sub-agents](https://code.claude.com/docs/en/sub-agents) + [`worktrees`](https://code.claude.com/docs/en/worktrees) 官网（2026-11-24 复核）。

- **worktree 是什么**：一份单独的工作目录，有自己的文件和分支，和主检出共享仓库历史和远程。
- **`claude --worktree <name>`（或 `-w`）**：建一个 worktree 并在里面起会话。默认建在仓库根的 `.claude/worktrees/<name>/`，分支名 `worktree-<name>`；省略名字会自动生成一个（如 `bright-running-fox`）。交互运行要求工作区信任——没在那个目录跑过 `claude`，`--worktree` 会报错退出；`claude -p --worktree` 跳过信任检查。把 `.claude/worktrees/` 加进 `.gitignore`。
- **让 subagent 永久隔离**：对 Claude 说「use worktrees for your agents」，或在自定义 subagent 的 frontmatter 里写 `isolation: worktree`：

```markdown
---
name: refactorer
description: Applies mechanical refactors across many files
isolation: worktree
---

Apply the requested refactor across every affected file, then run the tests
and report the results.
```

- **subagent worktree 的生命周期**：每个 subagent 拿到一份临时 worktree；无改动结束时自动移除，有改动的留在磁盘，等周期性清扫确认不会丢工作才删。
- **基础分支**：subagent worktree 与 `--worktree` 用同一个基础分支——默认从仓库默认分支分叉，除非 `worktree.baseRef` 设成 `"head"`。
- **`worktree.baseRef` 默认值变了**：默认 `fresh`（从与远程匹配的干净树开始；未配远程或拉取失败则回退到本地 HEAD）。想始终从本地 HEAD 分支，设 `{ "worktree.baseRef": "head" }`。**只接受 `fresh` 或 `head`，不接受任意 git ref**。
- **分叉子代理（forked subagent）**：继承你**完整对话上下文**（而非从头开始）的子代理。fork 跳过工具过滤、精确继承主对话工具池，首请求还能直接命中主对话的 prompt 缓存。
- **v2.1.198 起**：进入或退出 worktree 会将会话记录重新定位到该目录的项目存储（行为与 `/cd` 一致）。

**隔离是怎么强制的**——会话隔离在 worktree 里时（`--worktree` 起会话但没带 `--tmux`，或被 `EnterWorktree` 移进去），CC 拦四类工具调用；从隔离会话派出的每个 subagent、以及自己跑在 worktree 里的 subagent，都受同一套检查：

| 检查 | 拦什么 |
|---|---|
| 文件编辑 | 目标是主检出路径的 `Edit`、`Write`、`NotebookEdit`。要改主检出的文件，自己改，或去那里起交互会话 |
| 命令工作目录 | 工作目录解析到主检出（或无法确认在主检出之外）的 `Bash`、`PowerShell`、`Monitor` 命令 |
| git 重定向 | 把 git 引向主检出的 `Bash`、`Monitor` 命令——经 `git -C`、`--git-dir`、`GIT_DIR` 或 `GIT_WORK_TREE` 变量，或先 `cd` 进主检出再跑 git |
| 命令形状 | 从命令文本无法确认其中的 git 留在 worktree 里时拦下：命令名在运行时才算出来、语法解析不了、或 `${!name}`、`${ command; }` 这类展开可能跑出文本里没写的命令。CC 会告诉 Claude 怎么改写（如拆成几条平铺命令）。**这道检查关不掉** |

PowerShell 命令只应用工作目录检查。边界要清楚：这些检查读的是编辑目标路径、命令工作目录和命令文本，**不跟踪 shell 命令写了哪些文件**——不跑 git 却写进主检出的命令（如 `cp`、shell 重定向）不会被它拦，按你的权限和沙箱设置处理（沙箱见 [15-沙箱](./15-沙箱.md)）。

**worktree 里 subagent 的规则来源**：它启动时带的指令文件取自你的主对话，不取自它的 worktree。worktree 在默认位置 `.claude/worktrees/` 下时，它读那里的文件也不加载 worktree 根的 `CLAUDE.md` 和 `.claude/rules/`——即使那个分支上这两样不一样。分支特有的规则，写进委派消息。

## 给 subagent 配 hooks 与专属 MCP

**hooks 两种挂法**：

| 挂法 | 效果 |
|---|---|
| subagent frontmatter `hooks:` | 只在该分身存活期间生效，分身结束自动清理；分身被 Agent 工具生成、被 @-提及、或以 `--agent` 跑主会话时都会挂上。`Stop` hook 在分身形态下自动转成 `SubagentStop` 事件 |
| settings.json 里的 hooks | 对分身的工具调用**同样生效**——`PreToolUse`/`PostToolUse` 照拦分身的每一步；另有 `SubagentStart`/`SubagentStop` 两个生命周期事件（matcher 填分身的 `name`，插件分身用 `my-plugin:db-agent` 这种带冒号全名时记得 `^...$` 锚定） |

frontmatter hook 的经典用法——只许查库不许写库的 `db-reader`：

```yaml
---
name: db-reader
description: Execute read-only database queries
tools: Bash
hooks:
  PreToolUse:
  - matcher: "Bash"
    hooks:
    - type: command
      command: "./scripts/validate-readonly-query.sh"
---
```

脚本从 stdin 读 hook 输入 JSON，抽出 `tool_input.command`，检出 `INSERT|UPDATE|DELETE|DROP|CREATE|ALTER|TRUNCATE` 就 `exit 2` 拦下（Windows 上写 PowerShell 版并给 hook 加 `shell: powershell`；macOS/Linux 记得 `chmod +x`）。hook 写法见 [07-Hooks](./07-Hooks.md)。

**专属 MCP 两种写法**：`mcpServers` 列表里可以**引用已有服务器**（字符串，共享父会话连接），也可以**内联定义**（键为服务器名、值为完整 `.mcp.json` 格式配置，分身启动时连接、结束时断开）——把 Playwright 这类重型服务器内联给分身，主对话就完全不背它的工具清单成本：

```yaml
---
name: browser-tester
description: Tests features in a real browser using Playwright
mcpServers:
- playwright:                     # 内联：只这个分身有
    type: stdio
    command: npx
    args: ["-y", "@playwright/mcp@latest"]
- github                          # 引用：复用已配置的服务器
---
```

注意：项目 `.claude/agents/` 里的内联服务器要**先信任该目录**才加载（v2.1.238+；父目录的信任不算数，`-p` 的自动信任也不算）；`--strict-mcp-config`、托管 MCP 策略、`allowedMcpServers`/`deniedMcpServers` 对 frontmatter 声明的服务器一体适用，被拦的会跳过并警告。

## Agent Teams：从启用到实战（实验性）

> 对照 [`agent-teams`](https://code.claude.com/docs/en/agent-teams) 官网（2026-11-24 复核）。实验性功能，**默认禁用**，在会话恢复、任务协调、关停行为上有已知限制；机制仍在演进，以下以官方当前文档为准。

**先判断该不该上**。队友之间能独立干活，团队才有价值；顺序任务、改同一批文件、依赖一大堆的活，单会话或 subagent 更有效。官方给的四个最强场景：

| 场景 | 为什么适合 |
|---|---|
| 调研与评审 | 多个队友同时查问题的不同侧面，再互相分享、互相挑刺 |
| 新模块 / 新功能 | 每个队友各占一块，互不踩脚 |
| 带竞争假设的调试 | 队友并行验证不同理论，更快收敛 |
| 跨层协调 | 前端、后端、测试各归一个队友 |

代价先说清：团队增加协调开销，token 用量显著高于单会话。

### 启用

默认禁用。settings.json 的 `env` 块（或 shell 环境变量）加：

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

两个启用即生效的行为变化：Claude 调 Agent 工具时**带上 `name` 就会生成队友**（无需你确认；fork 和带 `isolation` 的调用除外）；Claude 也会自行为 subagent 命名——于是「你没要团队，团队也可能自己形成」。不想要就关掉变量。**生成队友要求交互会话**：`-p` / SDK 会话不生成队友，带名的 subagent 照旧当普通分身跑。

### 跑起来：自然语言建队

启用后直接描述任务和角色：

```text
我在设计一个帮开发者追踪代码库 TODO 注释的 CLI 工具。
开三个队友从不同角度探索：一个管 UX，一个管技术架构，一个唱反调。
```

Claude 生成队友、往**共享任务列表**里填任务（只在带 Task 工具的会话里）、让队友各探各的、最后汇总。这个例子好使，是因为三个角色互相独立、不用等对方。注意：Claude 有时用 subagent 而不是建队——subagent 和队友显示在同一个代理面板里，**面板本身不能证明团队成立了**；没建成就再说一次、明确要 agent team。

**代理面板怎么用**（主导者终端、输入框下方）：

| 操作 | 效果 |
|---|---|
| `↑` / `↓` | 选中队友 |
| `Enter` | 打开选中队友的 transcript，直接打字发消息 |
| `Esc` | 清除选中；正在看某个队友的 transcript 时，`Esc` 打断它当前这一轮 |
| `x`（选中队友时） | 停掉它 |
| `Ctrl+T` | 开关任务列表 |

面板两条显示规则：只要还有任何队友或 subagent 在干活，空闲队友的行就留着，方便你翻它的 transcript 或再派活；面板里所有代理都空闲后，空闲行 30 秒后隐藏，队友下一轮说话时再出现——隐藏期间队友仍在运行、仍可按名呼叫。同时空闲的队友超过三个时，前三个之外的行折叠成一行计数（五个空闲时显示 `2 idle agents`）；选中按 `Enter` 展开，`Esc` 再折叠。干活中的、失败的、你正在看的队友始终各占一行。

**看着队友时的路由规则**：纯文本和 skill 发给这个队友；内置命令发给主导者会话。`/compact`、`/clear`、`/rewind` 作用于主导者的对话，所以从这个视图里执行会先要你确认；`/model` 和 `/fast` 设的是主导者的模型和 fast mode，在这个视图里不执行，并给出原因。**队友的模型和 fast mode 在生成时就定死了。**

### 显示模式与 `teammateMode`

| 模式 | 形态 | 要求 |
|---|---|---|
| in-process（不改设置时的默认） | 全部队友跑在你主终端里 | 任何终端 |
| split panes | 每个队友一个独立窗格，全员输出同屏可见、点进窗格直接交互 | tmux 或 iTerm2 |

| `teammateMode` 取值 | 行为 |
|---|---|
| `"auto"` | 在 tmux 或 iTerm2 里跑 CC 时开分屏，其它终端 in-process |
| `"tmux"` | 队友开在独立的 tmux 会话里；按提示框 `View teammates` 行给出的命令，到第二个终端里观看（装了 tmux、却在 tmux 和 iTerm2 之外跑 CC 时用） |
| `"iterm2"` | 用 iTerm2 自己的窗格；只有装好 `it2` 的 iTerm2 里才起队友（窗格没开进 iTerm2 窗口时用） |

```json
{
  "teammateMode": "auto"
}
```

只管单次会话就用 flag：`claude --teammate-mode auto`（实验性，不出现在 `claude --help` 里）。准备工作的区别：tmux 用系统包管理器装；iTerm2 要装 `it2` CLI，并在 iTerm2 > Settings > General > Magic > Enable Python API 打开 Python API，弹出 `it2` 安装提示时选 **Install it2 now**。`tmux` 在某些系统上有已知限制，传统上在 macOS 上最好用；iTerm2 里建议从 `tmux -CC` 进入。

### 指定队友数量与模型

队友数量由 Claude 按任务定，也可以点明：

```text
Spawn 4 teammates to refactor these modules in parallel. Use Sonnet for
each teammate.
```

每个队友的模型取第一条命中的来源：

| 顺序 | 来源 |
|---|---|
| 1 | 你的 spawn prompt 里为这个队友点名的模型（装了的 mod 若在 `agent.spawn` hook 里设了模型，顶替这一条） |
| 2 | 队友由 subagent 定义生成时，取定义里的 `model`（`inherit` = 主导者的模型） |
| 3 | `CLAUDE_CODE_SUBAGENT_MODEL`，设成 `inherit` 以外的值时 |
| 4 | 主导者当前模型 |

- `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1`（v2.1.257+）：前两条失效，全员按 3、4 定。
- v2.1.251 前，`CLAUDE_CODE_SUBAGENT_MODEL` 排第一。
- `teammateDefaultModel` 已在 v2.1.234 移除，残留值被忽略——改为在 prompt 里点名模型。
- 选出的模型要过组织的 `availableModels` 白名单。家族别名（如 `opus`）被拦时，在 Anthropic API 与 Claude Platform on AWS 上改跑该家族里白名单允许的最新版本；其它被拦的值（含替换不生效的提供商上的别名、或该家族没有被允许的版本）改跑主导者的模型——设了 `CLAUDE_CODE_SUBAGENT_MODEL` 则先按同样规则试它。
- 用主导者模型的队友默认继承主导者的 effort 档；split pane 模式 v2.1.186 起才传。

### 让队友先规划后实现

复杂或有风险的任务，可以让队友先出方案：

```text
Spawn an architect teammate to refactor the authentication module.
```

先把主导者切到 plan 模式，再要队友。队友也在 plan 模式下工作，直到方案就绪，然后向主导者发**方案批准请求**。你没在它生成后改过它的权限模式时，请求一到 CC 就自动批准、不经主导者审；批准后队友退出 plan 模式开始实现，拿主导者当前的权限模式（主导者还在 plan 就给 Manual）。想让人审——你看着某个 in-process 队友的会话时按 `Shift+Tab` 把它切到 plan 模式，那一轮的方案就改由主导者批准或打回，不问你。

### 共享任务列表：分配与认领

任务三态：pending / in progress / completed；可声明依赖，被依赖的任务完成前列表里显示 blocked——队友**不会自领被 block 的任务**（你和主导者仍可指派）。两种派活方式：**主导者指派**（告诉 lead 把哪个任务给谁）和**队友自领**（干完手头的自动捡下一个未分配、未阻塞的任务）。**认领用文件锁防竞争**——多个队友抢同一个任务不会撞车。没有 Task 工具的代理退回消息协调。

### 队友互发消息

每个队友一个**邮箱**（mailbox）：`~/.claude/teams/{team-name}/inboxes/{agent-name}.json`，消息自动送达（主导者无需轮询）。三条通信规则：

- **自动送达**：队友发消息即达收件人。
- **空闲通知**：队友干完停下来时自动通知主导者并附最终答案；因 API 错误收尾的队友会带错误文本通知。
- **按名点对点**：任何队友可按名字给任何队友发消息；要群发就一个一个发（没有广播）。

主导者生成队友时都会起名——想让名字可预测，建队指令里直接说「叫他 researcher、叫她 implementer」。**安全边界**：收信方被告知消息来自另一个 Claude 会话而非你；队友不能替你批权限、被拒的动作不能转发给别的队友绕检查；auto 模式下分类器把「另一代理转达的批准声明」当不可信输入，且每条代理间消息投递前都过审。

### 与 subagent 定义复用、与 worktree 的关系

**一个定义两用**：`.claude/agents/security-reviewer.md` 既能当委派的 subagent，也能当队友（「用 security-reviewer 类型开一个队友审 auth 模块」）。字段按显示模式有取舍：`tools` 两模式都生效（in-process 队友额外自动加 `SendMessage` + Task 工具）；`model` 两模式生效；`disallowedTools`/`effort`/`autoCompactWindow` 仅 in-process；正文 in-process 追加进默认 system prompt、split pane **替换**默认 system prompt；`skills` 两模式都**不**生效（队友从项目/用户设置加载 skill）；`mcpServers` 仅 split pane 生效。

**与 worktree 的关系**：**团队不给你隔离文件**——队友各自独立会话、同盘操作，撞不撞文件靠你分区任务（每人认领不同文件集）。要真隔离就让具体子代理用 `isolation: worktree`（那是 subagent 机制，不是 team 的）。in-process 队友自己派的子代理强制前台（后台分身活不过主导进程）。

### 权限与质量门

队友出生继承主导者的权限模式（含 `bypassPermissions`；主导者在 `dontAsk` 时队友降级为 Manual）；in-process 队友还活在主导者的 allow/deny 规则下（`--disallowedTools`/`--tools` 对它生效）。**不能在生成时按队友设权限模式**。质量门用 hooks：`TeammateIdle`（队友要闲下来时 exit 2 顶回去继续干）、`TaskCreated` / `TaskCompleted`（任务创建/完成时 exit 2 阻止并反馈）。

### 关队与限制

优雅关停要指名道姓，比如队友叫 researcher：

```text
Ask the researcher teammate to shut down
```

主导者发 shutdown 请求，队友可批准退出、可附理由拒绝。会话结束共享目录自动清理，不用单独收拾。**实验期限界**：`/resume`/`/rewind` **不恢复** in-process 队友（恢复后让 lead 重开）；任务状态可能滞后（活干完了没标完成，手动更或让 lead 催）；关停要等当前请求跑完；**一会话一队**、不能嵌套队（队友不能开自己的队）；主导者固定不可转让；split panes 依赖 tmux/iTerm2。token 成本与队友数近似成正比——队友用 Sonnet、团队小型化、spawn prompt 聚焦、干完即关（成本细则见 [19-上下文与成本](./19-上下文与成本.md)）。

---

## ⑤ 踩坑 / 注意

| 症状 | 原因 | 解法 |
|---|---|---|
| 新写的 subagent 不出现，也不报错 | 坏文件被静默跳过（`---` 不在第一行、没有 `name`、`name` 以 `-` 开头 / 含 `:` / 超 256 字符、有 `name` 没 `description`、YAML 解析失败），或放错了目录 | 看 debug 日志；上岗前跑 `claude plugin validate .claude/agents`（v2.1.233+）。文件没问题时重启 CC 再试 |
| 派 subagent 时报 `Agent would be spawned with zero tools` | `tools` 白名单全部解析不到；后台形态还会先砍掉一大批内置工具 | 核对工具名。记住同一个定义在前台、后台解析出的工具集不同 |
| 报 `subagent_type is required` | Agent 调用省略了 `subagent_type`，而会话里没有 `general-purpose` 兜底 | 保留 `general-purpose`，或调用时写明类型 |
| 报 `Concurrent subagent limit reached` | 同时在跑的 subagent 超过默认 20 个 | 等在跑数量回落；确有需要再调 `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` |
| 分身「不守规矩」：读了 `vendor/`、改了不该改的文件 | 分身看不到主对话历史和你已读的文件，规则只存在于你的对话里 | 把必须传的规则重述进委派 prompt；要硬约束就用 `tools` / `disallowedTools` 或 frontmatter `hooks` |
| 主对话上下文被描述挤占，启动还弹 token 警告 | 自定义 subagent 的 `description` 写太长，合计超 15,000 token | 精简 `description`，细节写进 system prompt（只在该 subagent 运行时加载） |
| 探索类 subagent 烧贵模型 | 内置 `Explore` 跟着主对话的模型走 | 定义一个 `model: haiku` 的 `Explore` 覆盖内置；要全员统一用 `CLAUDE_CODE_SUBAGENT_MODEL` + `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` |
| 分身能跑，但 frontmatter hooks 没触发、内联 MCP 服务器没连上 | 项目 `.claude/agents/` 的 hooks 与内联服务器要求先信任该目录（父目录的信任、`-p` 的自动信任都不算，v2.1.238+）；或被 `--strict-mcp-config`、托管 MCP 策略、`allowedMcpServers`/`deniedMcpServers` 拦下 | 先信任目录；跳过与警告都记在 debug 日志里 |
| 分身要续跑却续不上 | 内置 `Explore` / `Plan` 是一次性的，不给 agent ID | 要多轮跟进就用自定义代理或 `general-purpose` |
| 你在 `/tasks` 按 `x` 停掉的分身没再动 | 手动停掉的分身不自动复活，Claude 再发消息会被拒 | 需要就重新派一个 |
| 开了 Agent Teams 后没要团队、团队却自己成了 | 启用后 Claude 会自行为 subagent 命名，带名的 subagent 直接当队友起 | 不想要就关掉 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` |
| 面板里有一堆代理，以为团队建成了 | subagent 和队友显示在同一个代理面板里 | 再说一次，明确要 agent team |
| 队友窗格没开 | `teammateMode` 没设或设错；iTerm2 没装 `it2`、没开 Python API；终端既不是 tmux 也不是 iTerm2 | 按上表选 `"auto"` / `"tmux"` / `"iterm2"`；补齐 `it2` |
| in-process 队友恢复会话后不见了 | `/resume`、`/rewind` 不恢复 in-process 队友 | 恢复后让 lead 重开 |
| worktree 里的 subagent 写主检出被拒 | worktree 隔离的四道检查拦下了它 | 按 Claude 收到的报错改写命令（如拆成几条平铺命令）；要改主检出就自己去改，或在主检出起交互会话 |
| worktree 里的分身没加载那个分支上的 `CLAUDE.md` / `.claude/rules/` | 它的指令文件取自主对话；默认位置下的 worktree 不加载其根目录的这两样 | 分支特有的规则写进委派消息 |
| 新 worktree 丢了本地未推送的改动 | `worktree.baseRef` 默认 `fresh`，从与远程匹配的干净树开始 | 设 `{ "worktree.baseRef": "head" }` |
| subagent 调不了项目级 Skills | v2.1.121 之前的 bug | 升级 |

> **最佳实践**：按「分工」理解 subagent，而不是「神奇按钮」。
>
> | 用 subagent | 别用 subagent |
> |---|---|
> | 副任务的中间结果（搜索、日志、文件内容）会淹没主对话，而你不会反复引用 | 你要反复引用中间结果、逐步讨论——留在主对话 |
> | 边界清晰、可独立完成、只在乎结果 | 顺序依赖强、要改同一批文件——单会话更省 |
> | 同一类工人反复派——写成 `.claude/agents/*.md` | 队友之间要分享发现、互相质疑、自己协调——那是 Agent Teams（实验性）的活 |
>
> 委派 prompt 写得越像给同事的任务书（目标、边界、产出格式），分身回报的质量越高。
>
> 自定义 subagent 的 frontmatter 字段、工具白名单、与 Skills 的协作模式见 [`12-命令速查表.md` 第 8 节](./12-命令速查表.md#8-subagent子代理委派)；分身的缓存与压缩调控见 [`19-上下文与成本.md`](./19-上下文与成本.md)。

## 参考来源

- [Create custom subagents](https://code.claude.com/docs/en/sub-agents)（2026-11-23）
- [Orchestrate teams of Claude Code sessions](https://code.claude.com/docs/en/agent-teams)（2026-11-23）
- [Run agents in parallel](https://code.claude.com/docs/en/agents)（2026-11-23）
- [Orchestrate subagents at scale with dynamic workflows](https://code.claude.com/docs/en/workflows)（2026-11-23）
- [Run parallel sessions with worktrees](https://code.claude.com/docs/en/worktrees)（2026-11-23）
- [How Claude Code uses prompt caching](https://code.claude.com/docs/en/prompt-caching)（2026-11-23）

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
