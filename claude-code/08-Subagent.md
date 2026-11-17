# Subagent（子代理）

> 这次会话里派出去干活的分身——独立上下文里跑子任务，干完只回报结论，不污染主对话。本篇把「分身的边界」讲透：它能看什么、不能看什么、能开多少个、嵌套几层、怎么续命，以及 Agent Teams 的可用级玩法。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 上下文与缓存机制见 [19-上下文与成本](./19-上下文与成本.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md)
>
> 对照 [code.claude.com/docs/en/sub-agents](https://code.claude.com/docs/en/sub-agents)（+ [`agent-teams`](https://code.claude.com/docs/en/agent-teams)、[`worktrees`](https://code.claude.com/docs/en/worktrees)、[`prompt-caching`](https://code.claude.com/docs/en/prompt-caching)）核实，核实日期 **2026-11-17**。CC 版本以官方为准。

**① 一句话**：Subagent 是「你这次会话里派出去干活的分身」——它在独立的上下文里跑一个子任务（比如「搜遍代码库找所有用到 X 的地方」），干完只把结论汇报回来，不污染你主对话。

**② 为什么需要**：有些任务（全库搜索、读一堆日志）会产生海量中间结果，全堆进主对话会撑爆上下文、还用不上。派一个 subagent 去干，它只回报「我找到了 A、B、C 三处」，主对话保持清爽。

**③ 第一次怎么用**：

- **自动委派**：CC 内部需要时会自动派 subagent（你能在日志里看到 `Agent` 工具调用——v2.1.63 起 `Task` 工具已更名 `Agent`，旧写法仍作别名），不用手动管。
- **自然语言委派**：直接说「开一个 reviewer 子代理，检查这次改动的回归风险」，CC 会建。
- **并行委派**：「并行开两个子代理：1 个查后端接口变更，1 个查前端样式回归」。
- **自定义专职子代理**：写一个 `.claude/agents/reviewer.md`（frontmatter 指定工具权限和系统提示），CC 在合适场景委派给它。`/agents` 看已启用的代理。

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

## 自定义 Subagent 的 frontmatter（谁能用什么）

> 只需要 `name` + `description`，其余全是可选项。**`tools` 是权限核心**——写错等于给子代理开错门。v2.1.296+ 起，frontmatter 里有 CC 认不出的顶层字段时会写进 debug 日志并给出「你可能想写的字段名」提示。

| 字段 | 必填 | 作用 |
|---|---|---|
| `name` | 是 | 唯一标识，小写字母+连字符、**至多 256 字符**、不能含 `:`（保留给插件 `my-plugin:reviewer`）；文件名不必同名；hooks 的 `SubagentStart` 事件以 `agent_type` 收到它 |
| `description` | 是 | Claude 靠它判断何时委派给你，写清「什么时候用」；全部代理描述合计超 15,000 token 会触发启动警告（仍会加载） |
| `tools` | 否 | 工具**白名单**；省略 = 继承 subagent 全部可用工具 |
| `disallowedTools` | 否 | 工具**黑名单**，从继承/指定列表里删；带限定符的条目（如 `Bash(git push *)`）也是删整个工具 |
| `model` | 否 | `sonnet`/`opus`/`haiku`/`fable`/完整模型 ID/`inherit`（默认按继承顺序解析，见下文） |
| `permissionMode` | 否 | `default`/`acceptEdits`/`auto`/`dontAsk`/`bypassPermissions`/`plan`（`manual` 是 `default` 的别名）；插件 subagent 忽略 |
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

## 四种并行方式（官网核心框架）

> Subagent 只是 CC「并行运行代理」的四种方式之一。选错了方式，协调成本和 token 消耗差一个量级。
>
> 逐字对照 [sub-agents 官网](https://code.claude.com/docs/en/sub-agents)「选择一种方法」节（本节 2026-11-17 复核）。

| 方式 | 它是什么 | 何时用 |
|---|---|---|
| **① 子代理 Subagent** | 一个会话内委派的工作人员，在自己的上下文里跑辅助任务，**只把摘要回报回主对话** | 辅助任务会产生海量中间结果（搜索结果、日志、文件内容）淹没主对话，而你不需反复引用这些内容 |
| **② 代理视图 Agent view** | 一个屏幕来分派和监控**后台**运行的会话，用 `claude agents` 打开（**研究预览**） | 你有多个独立任务，想一次性交付、一目了然看状态，只在需要时介入 |
| **③ 动态工作流 Dynamic workflows** | 一个**脚本**驱动许多子代理并交叉检查其结果（`/workflows`） | 任务对少数几个子代理来说太大，或想对结果**互相验证**：全库审计、500 文件迁移、交叉检查研究、多角度起草计划 |
| **④ 代理团队 Agent teams** | 多个协调的会话，共享任务列表 + 代理间消息，由主导者管理（**实验性，默认禁用**） | 希望 Claude 自己把项目拆成几份、分配下去、并保持工作人员同步 |

> 官网原文：「在每种方法中，工作人员都是 Claude 会话。要涉及不同的工具，请将其作为 MCP server 公开给 Claude。」——即并行的是会话，工具差异通过 MCP 暴露。

### 选择三问（决策框架）

**问 1 —— 谁来协调工作？**

| 协调者 | 选哪种 |
|---|---|
| Claude 在一个对话里委派并收集结果 | **子代理** |
| 你交付独立任务、稍后回来检查 | **代理视图**（`claude agents`） |
| Claude 计划、分配、监督一组工作人员 | **代理团队**（实验，默认关） |
| 脚本而非 Claude 的逐轮判断来维持协调 | **动态工作流**（`/workflows`） |

**问 2 —— 工作人员之间需要互相通信吗？**

- **子代理**：只把结果报告回生成它的那个对话（续命场景除外——有 `SendMessage` 的分身之间可以互发）。
- **代理视图**：会话只向你报告，彼此不通信。
- **代理团队**：队友**共享任务列表 + 直接互发消息**（主导者无需轮询）。

**问 3 —— 任务会触碰相同文件吗？**

- **要用 worktree 隔离**：子代理和你自己运行的会话可以各自用单独的 worktree；**代理视图会自动把每个分派会话移到自己的 worktree 里**。
- **代理团队不在 worktree 里隔离队友**——必须人工分区工作，让每个队友拥有不同的文件集，否则会撞文件。

![图：CC 并行干活的四种方式怎么选（选择三问）](../assets/cc-subagent-choice.png)

### 易混命令区分（一图看清）

> 逐字对照官网「检查运行中的工作」节（本节 2026-11-17 复核）。`/agents` 与 `claude agents` 是最易混的点。

| 命令 | 作用 | 官网原文要点 |
|---|---|---|
| **`/agents`** | 当前会话的子代理面板 | **v2.1.198 起不再打开面板**，只打印通知指向子代理文件位置；要创建/编辑自定义子代理，直接问 Claude 或编辑 `.claude/agents/` 文件 |
| **`claude agents`** | **代理视图**（后台会话监控屏） | 一个屏幕显示每个会话、其状态、哪些需要你的输入；**尽管名称相似，`/agents` 与 `claude agents` 是分开的** |
| **`/tasks`** | 列出当前会话后台在跑的任务 | 对每个项目让你检查、附加、停止（别名 `/bashes`）；v2.1.242+ 行内显示分身所用模型与 effort |
| **`/workflows`** | 动态工作流的阶段视图 | 列出运行中和已完成的运行、每个运行所处的阶段、多少代理已完成 |
| **`/batch`** | 大改拆 PR 的捆绑 skill（**非协调风格**） | 让 Claude 把一个大改拆成 **5~30 个 worktree 隔离的子代理，每个开一个 PR**；官网明确把它归为「不是运行代理的方式」，是子代理 + worktree 的打包 |

> 记忆口诀：`/agents` 看本会话的子代理（v2.1.198+ 改提示编辑目录）、`claude agents` 看后台会话、`/tasks` 看本会话后台活儿、`/workflows` 看脚本驱动的工作流、`/batch` 是拆 PR 的 skill。

### Subagent vs Agent team 对比

> 逐字对照 [`agent-teams`](https://code.claude.com/docs/en/agent-teams) 官网（本节 2026-11-17 复核）。

| 维度 | 子代理 Subagent | 代理团队 Agent team |
|---|---|---|
| **上下文** | 独立上下文窗口，从头开始（除非分叉子代理） | 每个队友独立会话，共享任务列表 |
| **通信** | 只能向主代理（生成它的对话）报告 | 队友之间直接互发消息、按名呼叫；自动消息传递 + 空闲通知；**可直接与个别队友互动，无需通过主导者** |
| **协调** | 主对话统一调度 | 主导者分配 + 队友可认领可用任务（共享任务列表） |
| **文件隔离** | 各自可用单独 worktree；代理视图自动 worktree 隔离 | **不在 worktree 隔离队友**，必须分区让队友拥有不同文件集 |
| **令牌成本** | 每个独立上下文，烧得快；任务边界要清晰 | 同时跑多个会话，成本更高（官网警告：「同时运行多个会话或子代理会增加令牌使用量」） |
| **何时选** | 子代理适合时（边界清晰、单向汇报） | 队友需要分享发现、相互质疑、自我协调时 |

### worktree 自动隔离、分叉子代理、baseRef

> 逐字对照 [sub-agents](https://code.claude.com/docs/en/sub-agents) + [`worktrees`](https://code.claude.com/docs/en/worktrees) 官网（本节 2026-11-17 复核）。

- **worktree 自动隔离**：「Worktrees 为每个会话提供单独的 git 检出，因此并行会话永远不会编辑相同的文件。」**代理视图会自动把每个分派的会话移到自己的 worktree 里**，你生成的子代理也可以各自获得一个。
- **分叉子代理（forked subagent）**：继承你**完整对话上下文**（而非从头开始）的子代理——它是「生成子代理的一种方式，不是一个单独的界面」。会话内用 `/subtask` 起 fork；fork 跳过工具过滤、精确继承主对话工具池，首请求还能直接命中主对话的 prompt 缓存。
- **`worktree.baseRef` 默认值变了**：默认 `fresh`（从与远程匹配的干净树开始；未配远程或拉取失败则回退到本地 HEAD）。想始终从本地 HEAD 分支，设 `{ "worktree.baseRef": "head" }`。**只接受 `fresh` 或 `head`，不接受任意 git ref**。
- **子代理 worktree 用相同基础分支**：默认从仓库默认分支分叉，除非 `worktree.baseRef: head`。
- **清理规则**：无未提交改动、无未跟踪文件、无新提交时，worktree 及分支自动删除。
- **v2.1.198 起**：进入或退出 worktree 会将会话记录重新定位到该目录的项目存储（行为与 `/cd` 一致）。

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

脚本从 stdin 读 hook 输入 JSON，抽出 `tool_input.command`，检出 `INSERT|UPDATE|DELETE|DROP|CREATE|ALTER|TRUNCATE` 就 `exit 2` 拦下（Windows 上写 PowerShell 版并给 hook 加 `shell: powershell`；macOS/Linux 记得 `chmod +x`）。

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

> 逐字对照 [`agent-teams`](https://code.claude.com/docs/en/agent-teams) 官网（本节 2026-11-17 复核）。实验性功能，机制仍在演进，以下以官方当前文档为准。

### 启用

默认禁用。settings.json 的 `env` 块（或 shell 环境变量）加：

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

两个启用即生效的行为变化：Claude 调 Agent 工具时**带上 `name` 就会生成队友**（无需你确认；fork 和带 `isolation` 的调用除外）；Claude 也会自行为普通 subagent 命名——于是「你没要团队，团队也可能自己形成」。不想要这效果就关掉变量。**`-p` / SDK 会话不生成队友**，命名的 subagent 照旧当普通分身跑。

### 跑起来：自然语言建队

启用后直接描述任务和角色：

```text
我在设计一个帮开发者追踪代码库 TODO 注释的 CLI 工具。
开三个队友从不同角度探索：一个管 UX，一个管技术架构，一个唱反调。
```

Claude 生成队友、往**共享任务列表**里填任务、让队友各探各的、最后汇总。注意：Claude 有时用 subagent 而不是建队——subagent 和队友显示在同一个代理面板里，**面板本身不能证明团队成立了**；没建成就再说一次、明确要 agent team。

**两种显示模式**：

| 模式 | 形态 | 要求 |
|---|---|---|
| in-process（默认） | 全部队友跑在你主终端里；面板上下键选中、Enter 进 transcript 直接打字对话 | 任何终端 |
| split panes | 每个队友一个独立窗格，全员输出同屏可见、点进窗格直接交互 | tmux 或 iTerm2 |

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

优雅关停：指名道姓——「让 researcher 队友关停」，主导者发 shutdown 请求，队友可批准退出、可附理由拒绝。会话结束共享目录自动清理。**实验期限界**：`/resume`/`/rewind` **不恢复** in-process 队友（恢复后让 lead 重开）；任务状态可能滞后（活干完了没标完成，手动更或让 lead 催）；关停要等当前请求跑完；**一会话一队**、不能嵌套队（队友不能开自己的队）；主导者固定不可转让；split panes 依赖 tmux/iTerm2。token 成本与队友数近似成正比——队友用 Sonnet、团队小型化、spawn prompt 聚焦、干完即关（成本细则见 [19-上下文与成本](./19-上下文与成本.md)）。

---

**⑤ 踩坑 / 注意**：

- **Token 消耗巨大**——每个子代理独立上下文窗口，一次启动太多会很快烧光预算。任务边界要清晰，别让子代理漫无目的搜。
- **`worktree.baseRef` 默认 `fresh`**——新 worktree 从远程默认分支起，可能丢本地未推送改动；要回退到本地 HEAD 见上文 worktree 节。
- **v2.1.121 修复了子代理看不到项目级 Skills 的 bug**——老版本升级后子代理才能正常调 Skills。
- **子代理适合边界清晰、可独立完成的任务**，不适合把主流程完全拆碎（协调成本太高）。
- **Agent Teams 实验功能默认禁用**——需 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`，详见上文。
- **别指望分身记得主对话**——历史、output style、auto memory、已读文件统统看不到；委派消息里把必要的上下文和规则写全。
- **内置 Explore / Plan 是一次性的**——需要多轮跟进的活用自定义代理或 `general-purpose`（可 resume）。
- **同一定义前台后台工具集不同**——后台默认砍掉一大批内置工具；`tools` 白名单在后台解析剩零个同样报 `zero tools` 错。
- **代理文件放错位置 / frontmatter 坏了会静默跳过**——`claude plugin validate .claude/agents` 先查一遍再上岗。
- **项目级 `.claude/agents/` 的 frontmatter hooks 和内联 MCP 服务器需要目录信任**——没弹过信任对话框的分身会「能跑但 hooks 被跳过、内联服务器没连上」，debug 日志里都有记录。

> **最佳实践**：按「分工」理解 subagent，而不是「神奇按钮」。简单独立任务用普通 Subagent；项目专用角色（红队审查、跨章一致性检查）写成 `.claude/agents/*.md`；要互相通气、自我协调再上 Agent Teams（实验性）。委派 prompt 写得越像给同事的任务书（目标、边界、产出格式），分身回报的质量越高。
>
> 自定义 subagent 的 frontmatter 字段、工具白名单、与 Skills 的协作模式见 [`12-命令速查表.md` 第 8 节](./12-命令速查表.md#8-subagent子代理委派)；分身的缓存与压缩调控见 [`19-上下文与成本.md`](./19-上下文与成本.md)。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
