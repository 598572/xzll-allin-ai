# Subagent（子代理）

> 这次会话里派出去干活的分身——独立上下文里跑子任务，干完只回报结论，不污染主对话。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md)
>
> 对照 [code.claude.com/docs/zh-CN/agents](https://code.claude.com/docs/zh-CN/agents)（+ [`/agent-teams`](https://code.claude.com/docs/zh-CN/agent-teams)、[`/worktrees`](https://code.claude.com/docs/zh-CN/worktrees)）核实，核实日期 **2026-08-27**。CC 版本以官方为准。

**① 一句话**：Subagent 是「你这次会话里派出去干活的分身」——它在独立的上下文里跑一个子任务（比如「搜遍代码库找所有用到 X 的地方」），干完只把结论汇报回来，不污染你主对话。

**② 为什么需要**：有些任务（全库搜索、读一堆日志）会产生海量中间结果，全堆进主对话会撑爆上下文、还用不上。派一个 subagent 去干，它只回报「我找到了 A、B、C 三处」，主对话保持清爽。

**③ 第一次怎么用**：

- **自动委派**：CC 内部需要时会自动派 subagent（你能在日志里看到 `Task` 工具调用），不用手动管。
- **自然语言委派**：直接说「开一个 reviewer 子代理，检查这次改动的回归风险」，CC 会建。
- **并行委派**：「并行开两个子代理：1 个查后端接口变更，1 个查前端样式回归」。
- **自定义专职子代理**：写一个 `.claude/agents/reviewer.md`（frontmatter 指定工具权限和系统提示），CC 在合适场景委派给它。`/agents` 看已启用的代理。

```markdown
---
name: backend-reviewer
description: 检查 Java 后端改动的回归风险和缺失测试。
tools: Read, Grep, Glob, Bash
model: inherit           # 可选：sonnet/opus/haiku/fable/inherit（默认 inherit）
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

> 只需要 `name` + `description`，其余全是可选项。**`tools` 是权限核心**——写错等于给子代理开错门。

| 字段 | 必填 | 作用 |
|---|---|---|
| `name` | 是 | 唯一标识，**小写字母+连字符**，不能含 `:`（保留给插件 `my-plugin:reviewer`）；文件名不必同名 |
| `description` | 是 | Claude 靠它判断何时委派给你，写清「什么时候用」 |
| `tools` | 否 | 工具**白名单**；省略 = 继承 subagent 全部可用工具 |
| `disallowedTools` | 否 | 工具**黑名单**，从继承/指定列表里删 |
| `model` | 否 | `sonnet`/`opus`/`haiku`/`fable`/完整模型 ID/`inherit`（默认 `inherit`） |
| `permissionMode` | 否 | `default`/`acceptEdits`/`auto`/`dontAsk`/`bypassPermissions`/`plan`；插件 subagent 忽略 |
| `maxTurns` | 否 | 最大 agentic 轮数，到点就停 |
| `skills` | 否 | 启动时预载 skill **全文**进上下文（不是只载描述）；`disable-model-invocation: true` 的 skill 载不了 |
| `mcpServers` | 否 | 该 subagent 可用的 MCP 服务器（引用已有名或内联定义）；插件忽略 |
| `hooks` | 否 | 作用域到该 subagent 的 hooks；插件忽略 |
| `memory` | 否 | 跨会话记忆：`user`/`project`/`local`，对应各自 `agent-memory/<name>/` 目录 |
| `background` | 否 | `true` 时 Claude 想前台跑也留在后台 |
| `effort` | 否 | 覆盖会话 effort（`low`~`max`） |
| `isolation` | 否 | `worktree` 时在临时 git worktree 里跑，给独立仓库副本 |
| `color` | 否 | 任务列表 / transcript 里的显示色 |
| `initialPrompt` | 否 | 用 `--agent` 或 settings `agent:` 启动为主会话时的首条用户消息 |

**`tools` 白名单语义**（人话版翻译）：

- **白名单 + 黑名单都设**：先剥 `disallowedTools`，再对剩余池解析 `tools`，两者都列的工具被移除。
- **MCP 服务器级模式**：`mcp__<server>` 或 `mcp__<server>__*` 批量授权/移除整台服务器的工具；黑名单里写 `mcp__*` 移除所有 MCP 工具。
- **`Agent(agent_type)` 语法**（仅 `claude --agent` 主线程生效）：`tools: Agent(worker, researcher), Read, Bash` 限定只能派这两种子代理；裸 `Agent` 可派任意；**不写 `Agent` 则完全不能派子代理**。
- **零工具失败**：`tools` 全解析不到时 CC 拒绝启动，Agent 工具报 `Agent would be spawned with zero tools`——排查路径错误首选看它。

**模型继承顺序**：`CLAUDE_CODE_SUBAGENT_MODEL` 环境变量 → 本次调用的 `model` 参数 → frontmatter `model` → 主对话模型。v2.1.198+ 还继承主会话的扩展思考开关。

**作用域与调用**：

- 作用域优先级：托管设置 > `--agents` flag > 项目 `.claude/agents/` > 用户 `~/.claude/agents/` > 插件。project/user 目录**递归扫描**，身份只看 `name`。
- 调用方式四种：自动委派、自然语言（「用 test-runner 修下失败的测试」）、**@-提及** `@"code-reviewer (agent)" 看下认证改动`、整会话 `claude --agent code-reviewer`（或 settings `"agent": "code-reviewer"`）。
- 禁用某个子代理：settings 里 `"permissions": {"deny": ["Agent(Explore)", "Agent(my-agent)"]}`，或 `claude --disallowedTools "Agent(Explore)"`。

---

## 四种并行方式（官网核心框架）

> Subagent 只是 CC「并行运行代理」的四种方式之一。选错了方式，协调成本和 token 消耗差一个量级。
>
> 逐字对照 [agents 官网](https://code.claude.com/docs/zh-CN/agents)「选择一种方法」节（本节 2026-07-08 核实）。

| 方式 | 它是什么 | 何时用 |
|---|---|---|
| **① 子代理 Subagent** | 一个会话内委派的工作人员，在自己的上下文里跑辅助任务，**只把摘要回报回主对话** | 辅助任务会产生海量中间结果（搜索结果、日志、文件内容）淹没主对话，而你不需反复引用这些内容 |
| **② 代理视图 Agent view** | 一个屏幕来分派和监控**后台**运行的会话，用 `claude agents` 打开（**研究预览**） | 你有多个独立任务，想一次性交付、一目了然看状态，只在需要时介入 |
| **③ 动态工作流 Dynamic workflows** | 一个**脚本**驱动许多子代理并交叉检查其结果（`/workflows`） | 任务对少数几个子代理来说太大，或想对结果**互相验证**：全库审计、500 文件迁移、交叉检查研究、多角度起草计划 |
| **④ 代理团队 Agent teams** | 多个协调的会话，共享任务列表 + 代理间消息，由主导者管理（**实验性，默认禁用**） | 希望 Claude 自己把项目拆成几份、分配下去、并保持工作人员同步 |

> 官网原文：「在每种方法中，工作人员都是 Claude 会话。要涉及不同的工具，请将其作为 MCP server 公开给 Claude。」——即并行的是会话，工具差异通过 MCP 暴露。

### 选择三问（决策框架）

> 逐字对照官网「选择一种方法」节（本节 2026-07-08 核实）。三个问题决定了该用哪种方式。

**问 1 —— 谁来协调工作？**

| 协调者 | 选哪种 |
|---|---|
| Claude 在一个对话里委派并收集结果 | **子代理** |
| 你交付独立任务、稍后回来检查 | **代理视图**（`claude agents`） |
| Claude 计划、分配、监督一组工作人员 | **代理团队**（实验，默认关） |
| 脚本而非 Claude 的逐轮判断来维持协调 | **动态工作流**（`/workflows`） |

**问 2 —— 工作人员之间需要互相通信吗？**

- **子代理**：只把结果报告回生成它的那个对话。
- **代理视图**：会话只向你报告，彼此不通信。
- **代理团队**：队友**共享任务列表 + 直接互发消息**（主导者无需轮询）。

**问 3 —— 任务会触碰相同文件吗？**

- **要用 worktree 隔离**：子代理和你自己运行的会话可以各自用单独的 worktree；**代理视图会自动把每个分派会话移到自己的 worktree 里**。
- **代理团队不在 worktree 里隔离队友**——必须人工分区工作，让每个队友拥有不同的文件集，否则会撞文件。

![图：CC 并行干活的四种方式怎么选（选择三问）](../assets/cc-subagent-choice.png)

### 易混命令区分（一图看清）

> 逐字对照官网「检查运行中的工作」节（本节 2026-07-08 核实）。`/agents` 与 `claude agents` 是最易混的点。

| 命令 | 作用 | 官网原文要点 |
|---|---|---|
| **`/agents`** | 当前会话的子代理面板 | **v2.1.198 起不再打开面板**，只打印通知指向子代理文件位置；要创建/编辑自定义子代理，直接问 Claude 或编辑 `.claude/agents/` 文件 |
| **`claude agents`** | **代理视图**（后台会话监控屏） | 一个屏幕显示每个会话、其状态、哪些需要你的输入；**尽管名称相似，`/agents` 与 `claude agents` 是分开的** |
| **`/tasks`** | 列出当前会话后台在跑的任务 | 对每个项目让你检查、附加、停止（别名 `/bashes`） |
| **`/workflows`** | 动态工作流的阶段视图 | 列出运行中和已完成的运行、每个运行所处的阶段、多少代理已完成 |
| **`/batch`** | 大改拆 PR 的捆绑 skill（**非协调风格**） | 让 Claude 把一个大改拆成 **5~30 个 worktree 隔离的子代理，每个开一个 PR**；官网明确把它归为「不是运行代理的方式」，是子代理 + worktree 的打包 |

> 记忆口诀：`/agents` 看本会话的子代理（v2.1.198+ 改提示编辑目录）、`claude agents` 看后台会话、`/tasks` 看本会话后台活儿、`/workflows` 看脚本驱动的工作流、`/batch` 是拆 PR 的 skill。

### Subagent vs Agent team 对比

> 逐字对照 [`/agent-teams`](https://code.claude.com/docs/zh-CN/agent-teams) 官网（本节 2026-07-08 核实）。

| 维度 | 子代理 Subagent | 代理团队 Agent team |
|---|---|---|
| **上下文** | 独立上下文窗口，从头开始（除非分叉子代理） | 每个队友独立会话，共享任务列表 |
| **通信** | 只能向主代理（生成它的对话）报告 | 队友之间直接互发消息、按名呼叫；自动消息传递 + 空闲通知；**可直接与个别队友互动，无需通过主导者** |
| **协调** | 主对话统一调度 | 主导者分配 + 队友可认领可用任务（共享任务列表） |
| **文件隔离** | 各自可用单独 worktree；代理视图自动 worktree 隔离 | **不在 worktree 隔离队友**，必须分区让队友拥有不同文件集 |
| **令牌成本** | 每个独立上下文，烧得快；任务边界要清晰 | 同时跑多个会话，成本更高（官网警告：「同时运行多个会话或子代理会增加令牌使用量」） |
| **何时选** | 子代理适合时（边界清晰、单向汇报） | 队友需要分享发现、相互质疑、自我协调时 |

### worktree 自动隔离、分叉子代理、baseRef

> 逐字对照 [agents](https://code.claude.com/docs/zh-CN/agents) + [`/worktrees`](https://code.claude.com/docs/zh-CN/worktrees) 官网（本节 2026-07-08 核实）。

- **worktree 自动隔离**：「Worktrees 为每个会话提供单独的 git 检出，因此并行会话永远不会编辑相同的文件。」**代理视图会自动把每个分派的会话移到自己的 worktree 里**，你生成的子代理也可以各自获得一个。
- **分叉子代理（forked subagent）**：继承你**完整对话上下文**（而非从头开始）的子代理——它是「生成子代理的一种方式，不是一个单独的界面」。
- **`worktree.baseRef` 默认值变了**：默认 `fresh`（从与远程匹配的干净树开始；未配远程或拉取失败则回退到本地 HEAD）。想始终从本地 HEAD 分支，设 `{ "worktree.baseRef": "head" }`。**只接受 `fresh` 或 `head`，不接受任意 git ref**。
- **子代理 worktree 用相同基础分支**：默认从仓库默认分支分叉，除非 `worktree.baseRef: head`。
- **清理规则**：无未提交改动、无未跟踪文件、无新提交时，worktree 及分支自动删除。
- **v2.1.198 起**：进入或退出 worktree 会将会话记录重新定位到该目录的项目存储（行为与 `/cd` 一致）。

### Agent Teams（实验功能）

> 逐字对照 [`/agent-teams`](https://code.claude.com/docs/zh-CN/agent-teams) 官网（本节 2026-07-08 核实）。

- **默认禁用**：在 `settings.json` 的 `env` 或环境变量里加 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` 才启用；没这个变量，会话启动时不设任何团队、不写团队目录、Claude 也不生成或提议队友。

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": 1
  }
}
```

- **当前版本 v2.1.178**（版本号以官方当前为准）：设了上述变量后，生成队友不再需要单独的设置步骤，会话退出时自动清理。**此前的 `TeamCreate`/`TeamDelete` 工具现已不存在**；`Agent` 工具上的 `team_name` 入参被接受但被忽略。
- 暂不深入 Agent Teams 实战，留作读者按需探索。

**⑤ 踩坑 / 注意**：

- **Token 消耗巨大**——每个子代理独立上下文窗口，一次启动太多会很快烧光预算。任务边界要清晰，别让子代理漫无目的搜。
- **`worktree.baseRef` 默认 `fresh`**——新 worktree 从远程默认分支起，可能丢本地未推送改动；要回退到本地 HEAD 见上文 worktree 节。
- **v2.1.121 修复了子代理看不到项目级 Skills 的 bug**——老版本升级后子代理才能正常调 Skills。
- **子代理适合边界清晰、可独立完成的任务**，不适合把主流程完全拆碎（协调成本太高）。
- **Agent Teams 实验功能默认禁用**——需 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`，详见上文。

> **最佳实践**：按「分工」理解 subagent，而不是「神奇按钮」。简单独立任务用普通 Subagent；项目专用角色（红队审查、跨章一致性检查）写成 `.claude/agents/*.md`。
>
> 自定义 subagent 的 frontmatter 字段、工具白名单、与 Skills 的协作模式见 [`12-命令速查表.md` 第 8 节](./12-命令速查表.md#8-subagent子代理委派)。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
