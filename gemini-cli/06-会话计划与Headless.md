# 会话、计划与 Headless：管好上下文，拆开大任务，再把 Gemini CLI 塞进脚本

> 对照 [geminicli.com/docs](https://geminicli.com/docs) 与官方仓库 google-gemini/gemini-cli 核实，核实日期 **2026-11-24**；版本以官方为准。

本章分三段。第一段管「状态」：会话怎么存、怎么恢复、怎么分叉、怎么回退，以及 Plan 模式、模型 steering、Git worktree、子 Agent 这些拆任务的手段。第二段管「自动化」：无头模式的输入、输出、退出码，能直接抄的脚本，和官方仓库的 Issue、PR 自动化。第三段是速查：命令、快捷键，和从 Claude Code 迁过来的习惯对照。MCP、Extensions、Hooks 见上一章 [MCP、Extensions 与 Hooks](./05-MCP-Extensions与Hooks.md)。

## 1. 内置工具全表

工具一般由 Gemini CLI 自动调用。两类可以手动触发：`@` 加文件或目录路径，触发 `read_many_files`；`!` 加命令，触发 `run_shell_command`。

| 工具 | 类别 | 用途 | 权限要点 |
| --- | --- | --- | --- |
| `run_shell_command` | Execute | 执行任意 shell 命令，支持交互式会话和后台进程 | 需手动确认 |
| `glob` | Search | 按 glob 模式在工作区找文件 | 只读 |
| `grep_search` | Search | 在文件内容里搜正则。旧别名 `search_file_content` | 只读 |
| `list_directory` | Read | 列出路径下的文件和子目录 | 只读 |
| `read_file` | Read | 读文件，支持文本、图片、音频、PDF | 只读 |
| `read_many_files` | Read | 读取并拼接多个文件，`@` 触发它 | 只读 |
| `replace` | Edit | 文件内精确文本替换 | 需手动确认 |
| `write_file` | Edit | 创建或覆盖文件 | 需手动确认 |
| `ask_user` | Communicate | 弹对话框向你提问，见 4.3 | 本身就是用户交互 |
| `write_todos` | Other | 维护子任务清单，模型用它跟踪自己的进度 | 见 4.1 |
| `tracker_*` | Other | 实验性任务跟踪器，共 6 个工具 | 实验性，开 `experimental.taskTracker`，见 4.2 |
| `list_mcp_resources` | Search | 列出已连接 MCP server 暴露的资源 | 只读，不需确认 |
| `read_mcp_resource` | Read | 读取指定 MCP 资源 | 只读，不需确认 |
| `activate_skill` | Other | 从 `.gemini/skills` 加载专门的流程性知识 | Plan 模式也放行 |
| `get_internal_docs` | Think | 查 Gemini CLI 自己的文档 | 只读 |
| `enter_plan_mode` | Plan | 切到只读的 Plan 模式 | 需确认；YOLO 模式下不可用 |
| `exit_plan_mode` | Plan | 定稿计划，提交审阅，请求批准 | 需确认 |
| `google_web_search` | Search | Google 搜索 | |
| `web_fetch` | Fetch | 抓取并处理指定 URL 的内容 | 出站请求会校验，挡掉私网和保留 IP 段；Plan 模式下需显式确认 |
| `complete_task` | Other | 结束子 Agent 的任务并把结果交回父 Agent | 对用户不可见 |
| `update_topic` | Think | 更新当前主题和状态，让你看到进度 | |

官方工具参考页把 tracker 系列列了两遍（一次 Kind 为 `Other`，一次为 `Think`），上表已合并。权限三件事：要改文件或执行 shell 命令的工具必须手动批准，CLI 先给你看 diff 或确切命令；工具执行可以放进沙箱；哪些目录受信任可以配置。`/tools` 列出当前会话激活的工具，`/tools desc` 带完整描述。

## 2. 会话管理：保存、恢复、分叉

### 2.1 自动保存

会话历史边聊边记，中途打断也不丢。存四类内容：你的提示词和模型的回复；全部工具执行的输入与输出；token 用量统计（输入、输出、缓存等）；模型的思考和推理摘要（有的话）。位置是 `~/.gemini/tmp/<project_hash>/chats/`，`<project_hash>` 由项目根目录算出来。所以会话是项目级的：换了目录，就换了一套会话历史。

### 2.2 恢复：`--resume` 类 flag

| flag | 作用 | 示例 |
| --- | --- | --- |
| `--resume`（或 `-r`） | 不带值，载入最近一次会话 | `gemini --resume` |
| `--resume <序号>` | 先 `--list-sessions` 拿序号，再按序号恢复 | `gemini --resume 1` |
| `--resume <UUID>` | 按完整会话 UUID 恢复 | `gemini --resume a1b2c3d4-e5f6-7890-abcd-ef1234567890` |
| `--list-sessions` | 列出当前项目的全部会话 | `gemini --list-sessions` |
| `--delete-session <序号或ID>` | 删除指定会话 | `gemini --delete-session 2` |

`--list-sessions` 的输出：

```text
Available sessions for this project (3):

  1. Fix bug in auth (2 days ago) [a1b2c3d4]
  2. Refactor database schema (5 hours ago) [e5f67890]
  3. Update documentation (Just now) [abcd1234]
```

序号会随会话增减而变，脚本里要稳定就用 UUID。会话已经在跑时，用 `/resume` 打开 Session Browser：上下翻看（显示日期、消息数、第一条用户提示词，可按日期或消息数排序），按 `/` 搜索，`Enter` 恢复，`Esc` 退出，按 `x` 删除。

### 2.3 分叉：打标签的会话检查点

要在会话里留一个有名字的分叉点，用 chat checkpoints：

```text
/resume save decision-point
/resume list
/resume resume decision-point
```

| 子命令 | 作用 |
| --- | --- |
| `/resume save <tag>` | 把当前会话存成带标签的检查点，`<tag>` 必填 |
| `/resume list` | 列出当前项目里手动保存的检查点标签 |
| `/resume resume <tag>`（别名 `load`） | 回到某个标签点 |
| `/resume delete <tag>` | 删除标签检查点 |
| `/resume share [filename]` | 把当前会话导出成 Markdown 或 JSON，不给文件名就自动生成 |
| `/resume debug` | 导出最近一次 API 请求的 JSON 载荷（nightly 构建） |

`/chat` 是 `/resume` 的别名，子命令相同；输入两者之一时，菜单分两组，`-- auto --` 下是自动保存会话的浏览器，`-- checkpoints --` 下是手动标签检查点；`/resume checkpoints ...` 在迁移期仍然可用。标签检查点存在 `~/.gemini/tmp/<project_hash>/`，是项目级的：在别的项目目录里存的，这里看不到。回到标签点之后继续聊，原来的后续记录是否保留，资料没有写明。想留后路，先 `/resume share` 导出一份。

### 2.4 保留策略与长度上限

会话默认自动清理，默认保留 30 天。删会话时，关联的实现计划、任务跟踪器、工具输出、活动日志一并删除。用 `/settings` 改，或直接写 `settings.json`：

```json
{ "general": { "sessionRetention": { "enabled": true, "maxAge": "30d", "maxCount": 50 } } }
```

| 字段 | 类型 | 默认值 | 作用 |
| --- | --- | --- | --- |
| `enabled` | boolean | `true` | 清理总开关 |
| `maxAge` | string | `"30d"` | 保留时长，如 `"24h"`、`"7d"`、`"4w"`，超期删除 |
| `maxCount` | number | 未设置（不限） | 最多保留的会话数，超出后删最旧的 |
| `minRetention` | string | `"1d"` | 安全下限，比这更新的会话自动清理永不删 |

单个会话的长度也能限制，防止上下文窗口越滚越大、越来越贵：

```json
{ "model": { "maxSessionTurns": 100 } }
```

`maxSessionTurns` 是一个会话里允许的最大回合数，默认 `-1` 即不限。到达上限时：交互模式下 CLI 显示一条提示并停止向模型发请求，你得手动开新会话；非交互模式下 CLI 报错退出。

### 2.5 文件检查点：`/restore`

Checkpointing 在 AI 工具改文件之前自动拍一张项目快照。你批准一个会改文件系统的工具（如 `write_file`、`replace`）时，CLI 自动创建检查点，包含三样：Git 快照，存在 home 目录下的影子仓库 `~/.gemini/history/<project_hash>`，记录项目文件的完整状态，不碰你项目自己的 Git 仓库；到那一刻为止的完整对话历史；即将执行的那个工具调用。

用 `/restore` 恢复：项目文件回到快照状态，对话历史恢复，原来的工具调用重新提出来，你可以再跑、改了再跑，或者不理它。对话和工具调用存成 JSON 文件，在 `~/.gemini/tmp/<project_hash>/checkpoints`。数据全部在本地。

功能默认关闭，只能在 `settings.json` 里开。`--checkpointing` 命令行 flag 在 0.11.0 版已移除：

```json
{ "general": { "checkpointing": { "enabled": true } } }
```

```text
/restore
/restore 2025-06-22T10-00-00_000Z-my-file.txt-write_file
```

不带参数列出当前项目的全部检查点，文件名由时间戳、被改的文件名、即将运行的工具名拼成。命令参考页给的另一种形式是 `/restore [tool_call_id]`，按工具调用 ID 恢复。

### 2.6 回退：`/rewind`

`/rewind` 让你回到对话中更早的位置，并选择是否撤销那之后 AI 做的文件改动。输入 `/rewind` 回车，或连按两次 `Esc`。上下键选一次交互（最近的在底部），选中时预览用户提示词和那一步改了几个文件，`Enter` 确认，再从最多三个选项里选：

| 选项 | 效果 |
| --- | --- |
| Rewind conversation and revert code changes | 对话和文件都回到那次交互之前 |
| Rewind conversation | 只回退对话，文件改动保留 |
| Revert code changes | 只回退文件改动，对话保留 |
| Do nothing（`Esc`） | 取消 |

所选时间点之后没有文件改动的话，与撤销代码相关的选项会隐藏。四条要点：

- 这是破坏性操作，对会话历史和文件都是
- 回退对话后，模型对被删掉的交互毫无记忆。只回退代码的话，你得主动告诉模型文件变了
- 只撤销 AI 编辑工具做的改动。你手动改的不算，shell 工具（`!`）触发的改动也不算
- 能跨过聊天压缩点工作，因为它从存储的会话数据重建历史

### 2.7 三种「回到过去」怎么选

| 手段 | 文件 | 对话 | 前提 | 典型场景 |
| --- | --- | --- | --- | --- |
| `/rewind` | 撤销 AI 编辑工具的改动 | 回到某次交互之前 | 无 | 这一步走错了，退回去换思路 |
| `/restore` | 影子仓库快照里的项目文件 | 恢复到检查点时刻，并重新提出工具调用 | 开启 `general.checkpointing.enabled` | 想原样再看一遍某次工具调用之前的状态 |
| `/resume save` / `resume` | 不管文件 | 回到标签点 | 无 | 决策点前打标签，之后开另一条路 |

## 3. 把大任务拆开

### 3.1 Plan 模式：先想清楚再动手

Plan 模式是一个只读环境，用来在写代码之前研究项目、权衡方案、对齐执行策略。默认可用，可用 `/settings` 管理，或用 `general.plan.enabled` 关掉。

| 进入方式 | 做法 |
| --- | --- |
| 默认就进 | `/settings` 里把 Default Approval Mode 设为 `Plan` |
| 只启动这一次 | `gemini --approval-mode=plan` |
| 会话中按键 | `Shift+Tab` 在 `Default` → `Auto-Edit` → `Plan` 间循环。CLI 正在处理或显示确认框时，Plan 暂时移出循环 |
| 会话中输入 | `/plan [goal]`，`[goal]` 可选；`/plan implement authentication` 会切到 Plan 模式并立刻把这句提示词发给模型 |
| 说人话 | 「start a plan for…」，模型调用 `enter_plan_mode` 切换。YOLO 模式下这个工具不可用 |

流程四步：

1. **给目标。** 描述你要什么，Gemini CLI 进入 Plan 模式开始研究
2. **先对齐策略。** 它分析代码库，和你讨论发现与方案，可能用 `ask_user` 提问。起草正式计划之前，它会停下来等你确认
3. **审计划。** 它在 plans 目录生成一份 Markdown 实现计划。可以直接读，也可以在外部编辑器里打开改
4. **批准或迭代。** 批准选项是 `Yes, automatically accept edits` 或 `Yes, manually accept edits`，批准即开始实现。要改就在输入框里给反馈，或直接改计划文件。`Esc` 取消

直接改计划往往比用自然语言描述更快更准。保存并关闭编辑器后，CLI 自动检测改动、审阅你的行内评论、调整方案，再把修订后的计划提交给你最终批准。打开外部编辑器的键位，Plan 模式文档写 `Ctrl+X`，快捷键表标它已弃用、现行 `Ctrl+G`，以你本机为准。

退出：批准计划会自动退出并开始实现；`Shift+Tab` 切到别的模式；或直接说「exit plan mode」。`/plan copy` 把当前已批准的计划复制到剪贴板。

**工具限制。** Plan 模式只放行下面这些：

| 类别 | 放行的工具 |
| --- | --- |
| 文件系统（读） | `read_file`、`list_directory`、`glob` |
| 搜索 | `grep_search`、`google_web_search`、`web_fetch`（需显式确认）、`get_internal_docs` |
| 研究型子 Agent | `codebase_investigator`、`cli_help` |
| 交互 | `ask_user` |
| MCP（读） | 只读的 MCP 工具，如 `github_read_issue`、`postgres_read_schema`；以及 `list_mcp_resources`、`read_mcp_resource` |
| 规划（写） | `write_file` 和 `replace`，且只能写 plans 目录里的 `.md` 文件 |
| Skills | `activate_skill`，以只读方式加载 |

两个底层工具：`enter_plan_mode`（可选参数 `reason`，需要你确认进入）和 `exit_plan_mode`（必填参数 `plan_path`，指向允许的 plans 目录内的定稿计划；批准后切到 `DEFAULT` 或 `AUTO_EDIT`，拒绝则留在 Plan 模式并把反馈交回模型）。官方要求模型在调用它之前，必须先在对话里和你达成非正式共识。

**定制。** 四个旋钮：

- **用 Skills 定制规划方式。** 让它「use the `<skill-name>` skill to plan…」，或由模型按任务自主激活
- **用策略放行工具。** Plan 模式的只读约束由策略引擎和内置的 `plan.toml`（第 1 层）实现，你可以在 `~/.gemini/policies/` 里写规则（第 2 层）。没写 `modes` 的规则始终生效，Plan 模式也适用；要只在别的模式生效，就显式写 `modes`，如 `modes = ["default", "autoEdit"]`。Plan 模式里只读 MCP 工具默认也要确认，想免确认就写一条规则放 `~/.gemini/policies/mcp-read-only.toml`：`toolName` 和 `mcpName` 都用 `"*"`，`toolAnnotations = { readOnlyHint = true }`，`decision = "allow"`，`modes = ["plan"]`。

- **换 plans 目录。** `"general": { "plan": { "directory": ".gemini/plans" } }`。目录被限制在项目根以内，换了还得配策略允许 `write_file` 和 `replace` 写这个位置
- **用 Hooks 自动化。** `BeforeTool` / `AfterTool` 可拦截 `enter_plan_mode` 和 `exit_plan_mode`。注意：由工具执行触发的 hook，在你手动用 `/plan` 或 `Shift+Tab` 切换模式时不会运行

持久的工具批准是分模式的：在 Default 或 Auto-Edit 里给的批准，到 Plan 模式不生效；在 Plan 模式里给的批准，被视为全局信任，对所有模式生效。

### 3.2 模型 steering：干活时插话（实验性）

模型 steering 让你在 agent 正在执行任务时实时给指令，纠偏、补上下文、跳过不必要的步骤，不用停下来重启。实验性功能，默认关闭。开启：`/settings` 里搜 Model Steering 设为 `true`，或写配置：

```json
{ "experimental": { "modelSteering": true } }
```

任务跑起来（能看到 spinner）时，在输入框里打字，按 `Enter`。CLI 先简短确认，再把这句话注入模型下一轮的上下文。

| 场景 | 例子 |
| --- | --- |
| 纠正路径 | 「Actually, the utilities are in `src/common/utils`.」 |
| 跳过步骤 | 「Skip the unit tests for now and just focus on the implementation.」 |
| 改方向 | 「Stop searching the codebase and start drafting the plan now.」 |

内部三步：先用一个小而快的模型生成一句确认；再在你的 hint 前面拼一段内部指令，要求主 agent 重新评估当前计划、给这次更新归类、对受影响的任务做最小改动；最后在下一轮开头送达。

### 3.3 Git worktree 并行（实验性）

同时做几件事时，给每个 Gemini 会话一份自己的代码副本。Git worktree 让每个工作目录有自己的文件和分支，又共享同一份仓库历史，各会话的改动互不打架。先开：

```json
{ "experimental": { "worktrees": true } }
```

然后用 `--worktree`（或 `-w`）启动。你传的值同时成为 `.gemini/worktrees/` 下的目录名和分支名：

```bash
gemini --worktree feature-search   # 目录名和分支名都是 feature-search
gemini --worktree                  # 随机名，如 worktree-a1b2c3d4
```

四条须知：

- 新 worktree 里要重新初始化开发环境（装依赖、建虚拟环境、走构建流程）
- 退出会话时 worktree 原样保留，未提交的改动和新提交都在。CLI 不会自动删 worktree 或分支
- 恢复：`cd .gemini/worktrees/feature-search`，再 `gemini --resume <session_id>`
- 清理：`git worktree remove .gemini/worktrees/feature-search --force`，再 `git branch -D worktree-feature-search`

想自己控制 worktree 的位置和分支，直接用 Git：`git worktree add ../project-feature-search -b feature-search`，进去再启动 `gemini`。

### 3.4 子 Agent：给主 Agent 请专家

子 Agent 是在主会话里干活的专门 agent：有自己的系统提示词、受限的工具集、独立的上下文窗口。它以同名工具的形式暴露给主 agent，干完只把发现报回来，主对话历史不因此变胖。主 agent 发现任务匹配专长会自动委派；想强制指定，提示词开头写 `@` 加名字，如 `@codebase_investigator Map out the relationship between the AgentRegistry and the LocalAgentExecutor.`。

| 名字 | 用途 | 默认状态 |
| --- | --- | --- |
| `codebase_investigator` | 分析代码库、逆向理解复杂依赖 | 启用 |
| `cli_help` | 回答关于 Gemini CLI 自身的问题 | 启用 |
| `generalist` | 继承主 agent 工具与配置的通用子 Agent，适合多文件改动、输出量大的命令和测试 | 启用 |
| `browser_agent` | 用无障碍树自动化浏览器：导航、填表、点击、提取信息 | 停用，需手动开 |

Plan 模式里默认启用前两个研究型的。管理命令：`/agents list` 列出内置、本地、远程全部 agent；`/agents reload`（别名 `refresh`）重扫 `~/.gemini/agents` 和 `.gemini/agents`；`/agents enable` / `disable <agent-name>` 开关；`/agents config <agent-name>` 调模型、temperature 或执行上限。覆盖内置 agent 的配置写在 `agents.overrides` 下：

```json
{
  "agents": {
    "overrides": {
      "codebase_investigator": {
        "modelConfig": { "model": "gemini-3-flash-preview" },
        "runConfig": { "maxTurns": 50 }
      }
    }
  }
}
```

**自定义子 Agent** 是带 YAML frontmatter 的 Markdown 文件，放项目级 `.gemini/agents/*.md` 或用户级 `~/.gemini/agents/*.md`，正文就是它的系统提示词：

```markdown
---
name: security-auditor
description: Specialized in finding security vulnerabilities in code.
kind: local
tools:
  - read_file
  - grep_search
model: gemini-3-flash-preview
temperature: 0.2
max_turns: 10
---

You are a ruthless Security Auditor. Your job is to analyze code for potential vulnerabilities.
When you find a vulnerability, explain it clearly and suggest a fix. Do not fix it yourself; just report it.
```

frontmatter 字段的完整表在本次资料的截断范围之外，上面是官方示例里出现的字段。要在 Plan 模式里用自己的子 Agent，还得加一条策略规则放行。

**`browser_agent` 默认停用**，需要 Chrome 144 或更高版本，在 `agents.overrides` 里把它的 `enabled` 设为 `true`，行为在 `agents.browser` 下配：`sessionMode` 取 `persistent`（默认，配置目录在 `~/.gemini/cli-browser-profile/`）、`isolated`（临时配置，会话结束即删）或 `existing`（接管已在运行的 Chrome，需先开远程调试）；`allowedDomains` 限制可访问域名，越界 agent 立即终止；`visualModel` 设了才有 `analyze_screenshot`，配合 `click_at` 按坐标点击；`maxActionsPerTask` 默认 `100`；表单填写无论如何都要确认。首次调用弹一次同意对话框。视觉 agent 要求 API key 或 Vertex AI 认证，「Sign in with Google」下不可用。沙箱里：macOS seatbelt 下强制 `isolated` 加无头；Docker / Podman 里默认停用，除非 `sessionMode` 设为 `existing`，此时连宿主机的 `host.docker.internal:9222`，启动时带 `GEMINI_SANDBOX=docker SANDBOX_PORTS=9222 gemini`。

### 3.5 会话与 Plan 模式踩坑

| 症状 | 原因 | 解法 |
| --- | --- | --- |
| `/restore` 不可用 | Checkpointing 默认关闭；`--checkpointing` flag 在 0.11.0 已移除 | 在 `settings.json` 里设 `general.checkpointing.enabled` 为 `true` |
| `/rewind` 之后模型「忘了」后面的事，或手改的文件没被撤销 | 回退对话会删掉模型对那段交互的记忆；只撤销 AI 编辑工具的改动，手动编辑和 `!` 触发的 shell 改动不算 | 只回退代码时，主动告诉模型文件变了 |
| 手动 `/plan` 或按 `Shift+Tab` 切模式，hook 没触发 | hook 只在由工具调用触发时运行，手动切换不产生工具调用 | 让 agent 发起切换，比如说「start a plan for…」 |
| 新 worktree 里构建或测试失败 | worktree 是全新的工作目录，没装依赖 | 按项目规矩重新初始化开发环境 |
| 在别的目录找不到存过的会话或标签检查点 | 会话和检查点都按项目目录存 | 到当初保存的那个目录里启动 Gemini CLI |

## 4. 三套进度工具：规划、todos、tracker

| 工具 | 形态 | 持久性 | 适合 |
| --- | --- | --- | --- |
| `enter_plan_mode` / `exit_plan_mode` | 模式切换，加一份 Markdown 计划文件 | 计划文件留在 plans 目录 | 动手前对齐方案 |
| `write_todos` | 平铺的任务清单 | 仅当前会话 | 几步到十几步的执行清单 |
| `tracker_*` | 带依赖的任务图 | 存 `.gemini/tmp/tracker/<session-id>`，不跨会话 | 有先后依赖、要分层的多步任务，实验性 |

### 4.1 `write_todos`

参数 `todos`（数组，必填），每次传完整清单，每项两个字段：

| 字段 | 类型 | 取值 |
| --- | --- | --- |
| `description` | string | 任务的技术性描述 |
| `status` | enum | `pending`、`in_progress`、`completed`、`cancelled`、`blocked` |

同一时刻只能有一项 `in_progress`。它更新输入框上方的进度指示，按 `Ctrl+T` 切换完整清单视图。

### 4.2 `tracker_*`（实验性）

用 `experimental.taskTracker` 开启。它维护一张任务与依赖的图，比 `write_todos` 更细。

| 工具 | 作用 |
| --- | --- |
| `tracker_create_task` | 新建任务，类型可选 `epic`、`task`、`bug` |
| `tracker_update_task` | 更新状态（`open`、`in_progress`、`blocked`、`closed`）、描述或依赖 |
| `tracker_get_task` | 按 6 位十六进制 ID 取任务详情 |
| `tracker_list_tasks` | 按状态、类型、父任务过滤列出 |
| `tracker_add_dependency` | 给两个任务加依赖，保证拓扑顺序执行 |
| `tracker_visualize` | 把当前任务图画成 ASCII 树 |

任务之间是有向无环图，agent 必须先解决依赖，才能开始被阻塞的任务。

### 4.3 `ask_user`：让它问你，别让它猜

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `questions` | array | 是 | 1 到 4 个问题 |
| `question` | string | 是 | 完整的问题文本 |
| `header` | string | 是 | 最多 16 字符的短标签，如 `Auth`、`Database` |
| `type` | string | 否 | 默认 `'choice'`：带选项的选择题，可多选；`'text'` 自由文本；`'yesno'` 是否确认 |
| `options` | array | `choice` 时必填 | 2 到 4 个选项，每项 `label`（1 到 5 个词）和 `description` |
| `multiSelect` | boolean | 否 | 允许多选，并自动加一个「All the above」选项 |
| `placeholder` | string | 否 | 输入框的提示文字 |

```json
{
  "questions": [
    {
      "header": "Database",
      "question": "Which database would you like to use?",
      "type": "choice",
      "options": [
        { "label": "PostgreSQL", "description": "Powerful, open source object-relational database system." },
        { "label": "SQLite", "description": "C-library that implements a SQL database engine." }
      ]
    }
  ]
}
```

它会弹出交互对话框，暂停执行直到你回答或关掉对话框。返回给模型的是一个 JSON 字符串，按问题序号索引答案：`{"answers":{"0": "Option A", "1": "Some text"}}`。

## 5. 无头模式：把 Gemini CLI 塞进脚本

无头模式不启动交互界面，返回结构化的文本或 JSON，跑一次就退出。适合三类事：CI/CD（自动分析 PR）、批处理（批量总结日志）、造自己的「AI 包装」脚本。

### 5.1 怎么触发、怎么喂输入

两种情况会进入无头模式：跑在非 TTY 环境；或者用 `-p`（或 `--prompt`）给了提示词。不带 flag 的位置参数默认进交互模式，除非输入或输出被管道或重定向了。

```bash
gemini -p "Write a poem about TypeScript"
cat error.log | gemini -p "Explain why this failed"
git diff | gemini -p "Write a commit message for these changes"
```

`-p` 跳过交互界面，响应打到 stdout。管道输入时，Gemini 把 stdin 当上下文。提示词里也能用 `@` 引用文件。

### 5.2 输出格式

用 `--output-format` 指定。取 `json` 时得到单个 JSON 对象：`response`（string，模型最终回答）、`stats`（object，token 用量与 API 延迟指标）、`error`（object，可选，请求失败时的详情）。

同一 flag 还支持流式 JSON：按换行分隔的事件流，事件类型有 `init`（会话 ID、模型等元数据）、`message`（用户与助手消息的片段）、`tool_use`（工具调用请求，带参数）、`tool_result`（已执行工具的输出）、`error`（非致命警告与系统错误）、`result`（最终结果，带汇总统计和按模型的 token 用量拆分）。流式 JSON 对应的取值写法，本次资料没给全，以 `--help` 和官方为准。

### 5.3 退出码

| 退出码 | 含义 | 脚本里的处理 |
| --- | --- | --- |
| `0` | 成功 | 正常解析输出 |
| `1` | 一般错误或 API 失败 | 当失败处理，别把输出当结果用 |
| `42` | 输入错误：提示词或参数无效 | 检查拼提示词的那段逻辑 |
| `53` | 超过回合上限 | 拆小任务，或检查 `model.maxSessionTurns` |

### 5.4 自动化实战

**批量生成文档。** 提示词里 `@$file` 引用文件，结果重定向成 Markdown：

```bash
#!/bin/bash
for file in *.py; do
  echo "Generating docs for $file..."
  gemini -p "Generate a Markdown documentation summary for @$file. Print the result to standard output." > "${file%.py}.md"
done
```

**取结构化数据。** `--output-format json` 配 `jq` 取 `response` 字段，提示词里要求模型返回裸 JSON：

```bash
#!/bin/bash
if [ ! -f "package.json" ]; then
  echo "Error: package.json not found."
  exit 1
fi
gemini --output-format json "Return a raw JSON object with keys 'version' and 'deps' from @package.json" | jq -r '.response' > data.json
```

**智能提交。** 在 `~/.zshrc` 里加一个函数，`source ~/.zshrc` 后直接敲 `gcommit`：

```bash
function gcommit() {
  diff=$(git diff --staged)
  if [ -z "$diff" ]; then
    echo "No staged changes to commit."
    return 1
  fi
  echo "Generating commit message..."
  msg=$(echo "$diff" | gemini -p "Write a concise Conventional Commit message for this diff. Output ONLY the message.")
  git commit -m "$msg"
}
```

### 5.5 Issue 与 PR 自动化：官方仓库是怎么做的

官方仓库 google-gemini/gemini-cli 用一套自动化管理 issue 和 PR，工作流文件都在 `.github/workflows/` 下。总原则值得照搬：几乎每个 PR 都要关联一个 issue，issue 说「是什么、为什么」，PR 说「怎么做的」。

| 工作流 | 文件 | 何时跑 | 做什么 |
| --- | --- | --- | --- |
| Issue 自动分诊 | `gemini-automated-issue-triage.yml` | issue 创建或重开后立即 | 用 Gemini 模型分析标题与正文，各打一个 `area/*`、`kind/*`（如 `kind/bug`、`kind/enhancement`、`kind/question`）、`priority/*`（P0 到 P3）标签；缺日志或复现步骤打 `status/need-information`；引用的 CLI 版本落后超过六个版本打 `status/need-retesting` |
| PR 审计与标签同步 | `gemini-scheduled-pr-triage.yml` | 每 15 分钟 | 扫 PR 描述里的关联关键字（如 `Fixes #123`）；没关联就打 `status/need-issue`，有关联就让 PR 的标签与 issue 一致 |
| 定时 Issue 分诊 | `gemini-scheduled-issue-triage.yml` | 每小时 | 兜底：给没有标签或还挂着 `status/need-triage` 的 issue 补跑同样的分析 |
| 回收不活跃认领 | `unassign-inactive-assignees.yml` | 每天 09:00 UTC，可手动触发并带 `dry_run` | `help wanted` 的 issue 上，外部贡献者被指派超过 7 天、仍没有关联的非草稿 PR，就取消指派并留言。维护者、组织成员和有写权限及以上的协作者豁免 |
| PR 规模标签 | `pr-size-labeler.yml` | PR 创建、推新提交、重开时 | 按总改动行数打标签：`size/XS` 不到 10 行、`size/S` 10 到 49、`size/M` 50 到 249、`size/L` 250 到 999、`size/XL` 1000 行及以上 |

搬到自己仓库，值得抄的是三条设计，不是文件名：分诊输出固定的分类法，一次只产出三类标签各一个，bot 只做分类不做决断；即时触发之外再加定时兜底，漏分的 issue 每小时补扫一遍；关联检查交给机器，PR 描述里没有 `Fixes #<编号>` 就打标签提醒。

自己的分诊脚本可以这样起步，只用到本章核实过的用法，`issue.md` 是你导出的 issue 标题与正文：

```bash
#!/bin/bash
# 用法: ./triage.sh issue.md
cat "$1" | gemini --output-format json "Classify this GitHub issue. Answer with exactly three lines: area, kind, priority. If logs or reproduction steps are missing, add a fourth line: need-information." | jq -r '.response'
```

`area/*` 的取值和优先级细则按你仓库的情况定。取 issue、打标签这一步用你顺手的 GitHub CLI 或 API，命令不在本次核实范围内。

### 5.6 无头模式踩坑

| 症状 | 原因 | 解法 |
| --- | --- | --- |
| 本想交互，结果直接跑完退出 | 位置参数模式下输入或输出被管道、重定向了，也算无头 | 要交互就别接管道 |
| 脚本拿到的不是纯 JSON | `response` 里模型包了说明文字 | 提示词里明确要「raw JSON object」或「Output ONLY the message」 |
| 工具没执行或结果不对 | 无头模式下没人点确认。工具确认在这里怎么处理，资料没写，以官方为准 | 求稳就只让它读：管道喂内容、`@` 引用文件 |

## 6. 命令全表

命令以 `/`、`@` 或 `!` 开头。下表是本次资料里核实到的内置 slash 命令；官方命令参考页在 `/resume` 之后被截断，之后的命令以官方页面和 `/help` 为准。

| 命令 | 作用 |
| --- | --- |
| `/about` | 显示版本信息，提 issue 时附上 |
| `/agents` | 管理子 Agent：`list`、`reload`、`enable`、`disable`、`config` |
| `/auth` | 打开对话框切换认证方式 |
| `/bug` | 提 issue，默认提到 Gemini CLI 的 GitHub 仓库；可用 `advanced.bugCommand` 改默认行为 |
| `/chat` | `/resume` 的别名 |
| `/clear` | 清空对话上下文、开新会话，并清屏。`Ctrl+L` 只清终端显示、保留上下文，别混 |
| `/commands` | 管理自定义命令：`list`、`reload`，`reload` 不用重启 CLI |
| `/compress` | 把整个聊天上下文换成摘要，省 token |
| `/copy` | 把最后一条输出复制到剪贴板。Linux 需要 `xclip` 或 `xsel`；远程会话（SSH / WSL）走 OSC 52，需要终端支持 |
| `/directory`（`/dir`） | 多目录工作区：`add <path1>,<path2>`、`show`。限制型沙箱下 `add` 被禁用，改用启动时的 `--include-directories` |
| `/docs` | 在浏览器里打开文档 |
| `/editor` | 选择编辑器 |
| `/extensions` | 管理扩展，见上一章 |
| `/help`（`/?`） | 显示命令及用法 |
| `/hooks` | 管理 Hooks，见上一章 |
| `/ide` | 管理 IDE 集成，见上一章 |
| `/init` | 分析当前目录，生成 `GEMINI.md` |
| `/mcp` | 管理 MCP server，见上一章 |
| `/memory` | 分层记忆（`GEMINI.md`）：`list`、`refresh`、`show` |
| `/model` | `manage` 打开配置对话框；`set <model-name> [--persist]` |
| `/permissions` | `trust [<directory-path>]` 管理目录信任 |
| `/plan` | 切到 Plan 模式并查看当前计划；`copy` 复制已批准的计划 |
| `/policies` | `list` 按模式分组列出生效策略 |
| `/privacy` | 显示隐私声明，选择是否同意为服务改进收集数据 |
| `/quit`（`/exit`） | 退出；`--delete` 同时永久删除当前会话的历史与临时文件 |
| `/restore` | 恢复文件检查点 |
| `/rewind` | 回退对话与代码 |
| `/resume` | 会话浏览器与标签检查点 |
| `/settings` | 设置界面：默认审批模式、Model Steering、Git worktrees 等都在这 |
| `/theme` | 选主题 |
| `/tools` | 列出激活的工具；`desc` 带完整描述 |

## 7. 快捷键表

同一个键在不同焦点下含义不同，下表按官方命令归并，列最常用的。想加替代键位或删默认键位，在 `~/.gemini/keybindings.json` 里写。

| 按键 | 作用 |
| --- | --- |
| `Enter` | 确认；提交输入 |
| `Esc` / `Ctrl+[` | 取消对话框或当前焦点 |
| `Esc` 连按两次 | 打开 `/rewind` |
| `Ctrl+C` | 输入为空时取消请求或退出；有内容时清空输入 |
| `Ctrl+D` | 输入为空时退出；否则删除光标右侧字符 |
| `Ctrl+L` | 只清屏重绘，保留上下文 |
| `Ctrl+Z` / `Ctrl+Shift+Z` | 撤销 / 重做文本编辑 |
| `Ctrl+Y` | 切换 YOLO（工具调用自动批准）模式 |
| `Shift+Tab` | 在 `Default` → `Auto-Edit` → `Plan` 间循环；对话框里移到上一项 |
| `Ctrl+T` | 切换完整 TODO 列表 |
| `Ctrl+G` / `Ctrl+Shift+G` | 在外部编辑器里打开当前提示词或计划。`Ctrl+X` 是已弃用的旧键位 |
| `F12` | 调试控制台 |
| `Tab` | 接受补全；有任务在跑时把当前输入排队；对话框里跳到下一项 |
| `Ctrl+Enter` / `Shift+Enter` / `Alt+Enter` / `Ctrl+J` | 换行不提交 |
| `Ctrl+R` | 历史反向搜索，`Enter` 提交匹配项，`Tab` 接受建议 |
| `Ctrl+P` / `Ctrl+N` | 上一条 / 下一条历史；补全列表里上移 / 下移 |
| `Ctrl+A` / `Ctrl+E` | 行首 / 行尾 |
| `Ctrl+K` / `Ctrl+U` | 删到行尾 / 删到行首 |
| `Ctrl+W` | 删除前一个词 |
| `Ctrl+O` | 展开或折叠内容块；展开粘贴占位符 |
| `Ctrl+B` | 切换当前后台 shell 的显示 |
| `Ctrl+S` | 切换鼠标模式，不是保存 |
| `Alt+M` | 切换 Markdown 渲染 |
| `F4` | 显示 IDE 上下文详情 |
| `F6` / `F7` | 开始 / 停止录制会话 |
| `F8` / `F9` | 导出当前帧快照 / 切换复制模式 |
| `Space` | 语音模式按住说话 |
| `Shift+Up` / `Shift+Down` | 滚动 |
| `Ctrl+Home` / `Ctrl+End` | 滚到顶 / 底 |
| `R` / `Shift+R` | 重启应用 |

## 8. 从 Claude Code 迁来的操作习惯对照

只对概念和阅读路径。Claude Code 一侧的命令、字段、默认值，以它的官方文档和本书 Claude Code 部分为准。

| 你要做的事 | Gemini CLI | 本书 Claude Code 部分 |
| --- | --- | --- |
| 写项目记忆文件 | `GEMINI.md`，`/init` 生成 | [CLAUDE.md](../claude-code/03-CLAUDE.md) |
| 先规划再动手 | Plan 模式，`Shift+Tab` 切换 | [Plan mode](../claude-code/09-Plan-mode.md) |
| 回退与续聊 | `/rewind`、`/restore`、`--resume` | [会话管理](../claude-code/20-会话管理.md) |
| 派活给子 Agent | `@codebase_investigator`、`.gemini/agents/*.md` | [Subagent](../claude-code/08-Subagent.md) |
| 脚本里调用 | `gemini -p`，`--output-format json` | [非交互与 CI](../claude-code/10-非交互CI.md) |
| 查命令与权限 | `/help`、`/policies` | [命令速查表](../claude-code/12-命令速查表.md)、[设置与权限](../claude-code/14-设置与权限.md) |

迁过来先改四个习惯。别凭肌肉记忆按键：这边 `Ctrl+S` 是切鼠标模式，`Ctrl+Y` 是切 YOLO，`Ctrl+L` 只清屏不清上下文。「回到过去」有三个入口，各管一段，见 2.7。会话按目录存，换目录就是换会话历史，worktree 也一样。旧 flag 别再用：`--checkpointing` 在 0.11.0 已移除，只能在 `settings.json` 里开。

## 参考来源

- https://geminicli.com/docs/cli/session-management（2026-11-23）
- https://geminicli.com/docs/cli/checkpointing（2026-11-23）
- https://geminicli.com/docs/cli/rewind（2026-11-23）
- https://geminicli.com/docs/cli/plan-mode（2026-11-23）
- https://geminicli.com/docs/cli/model-steering（2026-11-23）
- https://geminicli.com/docs/cli/git-worktrees（2026-11-24）
- https://geminicli.com/docs/core/subagents（2026-11-23）
- https://geminicli.com/docs/cli/headless（2026-11-23）
- https://geminicli.com/docs/cli/tutorials/automation（2026-11-24）
- https://geminicli.com/docs/issue-and-pr-automation（2026-11-24）
- https://geminicli.com/docs/reference/tools（2026-11-23）
- https://geminicli.com/docs/reference/commands（2026-11-23）
- https://geminicli.com/docs/reference/keyboard-shortcuts（2026-11-23）
- https://geminicli.com/docs/tools/planning（2026-11-23）
- https://geminicli.com/docs/tools/todos（2026-11-23）
- https://geminicli.com/docs/tools/tracker（2026-11-24）
- https://geminicli.com/docs/tools/ask-user（2026-11-24）
- https://github.com/google-gemini/gemini-cli（2026-11-24）

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
