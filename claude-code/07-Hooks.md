# Hooks（事件门禁）

> 在 CC 执行特定动作的瞬间自动触发的脚本——危险命令直接拦下。CLAUDE.md 是「建议」，Hook 是「强制」。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md)
>
> 对照 [code.claude.com/docs/zh-CN/hooks](https://code.claude.com/docs/zh-CN/hooks) 核实，核实日期 **2026-08-27**，CC 版本以官方为准。

**① 一句话**：Hooks 是「在 CC 执行特定动作的瞬间自动触发的处理器」——比如每次 CC 要跑 `Bash` 命令前，先过你的检查脚本，危险命令（`rm -rf /`）直接拦下。

**② 为什么需要**：CLAUDE.md 是「建议」，AI 可能不听；Hooks 是「强制门禁」，脚本返回 deny 就一定拦下。**安全敏感操作（防删库、防改密钥、强制跑测试）必须靠 Hook，不能靠 CLAUDE.md 的温馨提示。**

**③ 第一次怎么用**：在 `.claude/settings.json` 里配。最经典的「拦截 `rm -rf`」例子：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command",
            "if": "Bash(rm *)",
            "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/block-rm.sh" }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Write",
        "hooks": [
          { "type": "command",
            "command": "python ${CLAUDE_PROJECT_DIR}/.claude/hooks/auto-format.py",
            "timeout": 30 }
        ]
      }
    ]
  }
}
```

`.claude/hooks/block-rm.sh` 读 stdin 上的 JSON，发现命令含 `rm -rf` 就返回 `permissionDecision: deny`。从此 CC 想跑 `rm -rf` 会被硬拦。脚本要 `chmod +x`。

![图：一次 PreToolUse 从事件触发到放行／拦截的事件流](../assets/hooks-event-flow.png)

## Hook 配在哪（作用域速查）

| 位置 | 作用域 | 能共享吗 |
|---|---|---|
| `~/.claude/settings.json` | 本机所有项目 | 否 |
| `.claude/settings.json` | 单个项目 | 是，可提交 Git |
| `.claude/settings.local.json` | 单个项目 | 否（CC 写入时自动 gitignore） |
| 托管策略（managed policy） | 全组织 | 是，管理员控 |
| 插件 `hooks/hooks.json` | 插件启用处 | 是，随插件分发 |
| Skill frontmatter `hooks:` | skill 被调用后的本会话 | 是，写在 SKILL.md 里 |
| Subagent frontmatter `hooks:` | 该 subagent 运行期间 | 是，写在 agent 文件里 |

> **我的推荐**：个人惯性用 `~/.claude/settings.json`，团队约束用项目 `.claude/settings.json` 提交 Git，跟着能力走用 Skill/Subagent frontmatter。`/hooks` 菜单只读，能看每个事件配了啥、来源是谁（User/Project/Local/Plugin/Session/Built-in），改配置还是改 JSON。

## 五种处理器 type（hook 执行什么）

`type` 字段决定 hook 怎么跑。**生产环境优先用 `command`（稳定）；要 LLM 判断 / 读文件检查时再上 `prompt` / `agent`。**

| type | 干什么 | 状态 / 默认 timeout | 典型场景 |
|---|---|---|---|
| `command` | 跑 shell 命令；stdin 收 JSON，靠退出码 + stdout 传结果 | 稳定 / 600s | 拦危险命令、格式化、跑测试（**推荐主力**） |
| `http` | 把事件 JSON POST 给一个 URL；响应体用同一套 JSON 输出格式 | 实验性 / 600s | 送到本地验证服务、企业审计网关 |
| `mcp_tool` | 调用已连接 MCP 服务器的工具；工具文本输出当 stdout | 实验性 / 600s | 写文件后调 `security_scan` 工具 |
| `prompt` | 发提示给快速模型（默认 Haiku）做单轮 yes/no 判断 | 实验性 / 30s | 「该不该让它停」「提示是否合规」 |
| `agent`（实验性） | 生成 subagent，能用 Read/Grep/Glob 查文件后返回判断 | 实验性 / 60s | 要看实际文件 / 测试输出才能判的复杂条件 |

> `command` / `http` / `mcp_tool` 默认 600s；`prompt` 默认 30s；`agent` 默认 60s。`UserPromptSubmit` 把前三个压到 30s，`MessageDisplay` 压到 10s；`SessionEnd` 全事件**共享 1.5 秒预算**（单 hook 设了更长 timeout 会抬到该值，最高 60s）。**单位统一是秒**（http 也是秒，不是毫秒）。

**MCP 工具 hook 字段**（`type: "mcp_tool"`）：

| 字段 | 必需 | 说明 |
|---|---|---|
| `server` | 是 | 已配置且**已连接**的 MCP 服务器名（不触发 OAuth / 连接流） |
| `tool` | 是 | 该服务器上的工具名 |
| `input` | 否 | 传给工具的参数，支持 `${path}` 替换，如 `"${tool_input.file_path}"` |

注意：`SessionStart` / `Setup` 通常在 MCP 服务器连完前就触发，这两个事件上的 mcp_tool hook 首次跑容易「未连接」报错。

**prompt / agent hook 字段**：`prompt`（必填，用 `$ARGUMENTS` 占位 hook 输入 JSON）、`model`（可选，默认快速模型）。LLM 返回 `{"ok": true/false, "reason": "..."}`，`ok:false` 等价于阻止。agent 比 prompt 多了多轮工具访问（最多 50 轮）。

> **v2.1.210 起的 `continueOnBlock`**：`PreToolUse` / `PostToolUse` 上的 prompt hook 返回 `ok:false` 时，**默认直接结束本轮**、reason 以警告行亮给你；要让它把 reason 回喂给 Claude、让它调整后继续干，给 hook 加 `"continueOnBlock": true`。v2.1.210 之前是默认回喂继续的，升级后行为变了别踩。agent hook 不需要这个字段——它天生按 continueOnBlock 处理。

## 全部 Hook 事件表（30+ 个，按生命周期）

> 官网实际事件远不止本地旧版的 6 个。下表按生命周期分组，**「可阻止」列看exit 2 / `decision:"block"` 能不能拦下**。
>
> **日常只配 `PreToolUse` + `PostToolUse` 两个事件就够**，其余事件按需查表——别一上来把全部事件都挂 hook，徒增复杂度。

| 分组 | 事件 | 触发时机 | 可阻止？ | 决定模式 |
|---|---|---|---|---|
| **会话级** | `SessionStart` | 新建 / 恢复 / `/clear` / 压缩后启动 | 否 | 仅注入上下文（additionalContext 等） |
| | `Setup` | `--init-only` 或 `-p --init` / `--maintenance`（CI 一次性准备） | 否 | additionalContext |
| | `InstructionsLoaded` | `CLAUDE.md` / `.claude/rules/*.md` 加载进上下文（含懒加载） | 否（仅审计） | 无 |
| | `SessionEnd` | 会话结束 | 否 | 无（清理 / 日志） |
| **每轮** | `UserPromptSubmit` | 用户提交提示、Claude 处理前 | 是 | `decision:"block"` / additionalContext |
| | `UserPromptExpansion` | 斜杠命令展开成 prompt 前（直输 `/skill` 也走这条） | 是 | `decision:"block"` / additionalContext |
| | `Stop` | 主代理答完一轮 | 是 | `decision:"block"` + reason 让 Claude 继续 |
| | `StopFailure` | 轮次因 API 错误（限流 / 鉴权）结束 | 否 | 输出与退出码全被忽略 |
| | `PreCompact` / `PostCompact` | 压缩前 / 压缩后 | Pre 可阻止 | Pre：`decision:"block"` |
| **工具调用** | `PreToolUse` | 工具执行前 | 是 | `permissionDecision`：allow/deny/ask/defer |
| | `PostToolUse` | 工具成功后 | 否（已跑完） | `decision:"block"` 反馈 + `updatedToolOutput` 改结果 |
| | `PostToolUseFailure` | 工具失败后 | 否 | additionalContext |
| | `PostToolBatch` | 一整批并行工具调用都跑完、下一次模型调用前 | 是 | additionalContext / `decision:"block"` 停循环 |
| **权限** | `PermissionRequest` | 权限对话框要弹给用户时 | 是 | `decision.behavior`：allow/deny + `updatedInput` |
| | `PermissionDenied` | auto 模式分类器拒绝了工具调用 | 否 | `retry: true` 告诉模型可重试 |
| **消息显示** | `MessageDisplay` | 助手消息流式显示时（每批行触发一次） | 否（仅改显示） | `displayContent` 替换屏幕文本（不改 transcript） |
| | `Notification` | CC 发通知（权限提示 / 空闲 / 鉴权成功等） | 否 | 副作用（转发到外部服务） |
| **Subagent / 任务** | `SubagentStart` | 通过 Agent 工具生成 subagent | 否 | additionalContext 注入 subagent |
| | `SubagentStop` | subagent 完成响应 | 是 | 同 Stop（block 让 subagent 继续） |
| | `TaskCreated` | `TaskCreate` 创建任务 | 是 | exit 2 回滚创建 / `continue:false` 停队友 |
| | `TaskCompleted` | 任务被标记完成 | 是 | exit 2 不让完成 / `continue:false` |
| | `TeammateIdle` | agent team 队友即将空闲 | 是 | exit 2 让队友继续 |
| **环境 / 配置** | `ConfigChange` | 会话期间配置文件改动 | 是（`policy_settings` 例外） | `decision:"block"` |
| | `CwdChanged` | 工作目录变化（Claude 跑了 `cd`） | 否 | `watchPaths` 动态设监视列表 |
| | `DirectoryAdded` | 会话中途新增工作目录（`/add-dir` 或 SDK `register_repo_root`） | 否 | 无（审计） |
| | `FileChanged` | 监视的磁盘文件改动 | 否 | `watchPaths` 动态更新 |
| | `WorktreeCreate` | `claude --worktree` 或 subagent `isolation:"worktree"` | 是（任何非零退出都中止） | 返回新建 worktree 绝对路径 |
| | `WorktreeRemove` | worktree 被移除（退出 / subagent 结束） | 否 | 清理副作用 |
| **MCP 引出** | `Elicitation` | MCP 服务器在工具调用中请求用户输入 | 是 | `action`：accept/decline/cancel + `content` |
| | `ElicitationResult` | 用户回应 MCP 引出后、回包发回服务器前 | 是 | `action` 覆盖用户响应 |

> **不是所有事件都支持五种 type**。支持全部五种的：`PreToolUse` / `PostToolUse` / `PostToolUseFailure` / `PostToolBatch` / `PermissionRequest` / `PermissionDenied` / `Stop` / `SubagentStop` / `UserPromptSubmit` / `UserPromptExpansion` / `TaskCreated` / `TaskCompleted` / `TeammateIdle`。仅支持 `command` / `http` / `mcp_tool` 的：`ConfigChange` / `CwdChanged` / `DirectoryAdded` / `FileChanged` / `Notification` / `InstructionsLoaded` / `PreCompact` / `PostCompact` / `SessionEnd` / `StopFailure` / `SubagentStart` / `Elicitation` / `ElicitationResult` / `WorktreeCreate` / `WorktreeRemove`。`SessionStart` / `Setup` 只支持 `command` / `mcp_tool`（不支持 http / prompt / agent）。

> **Notification 的 matcher 就是通知类型**：`permission_prompt`（等你批权限约 6 秒）、`idle_prompt`（回完等约 60 秒）、`auth_success`（鉴权完成）、`elicitation_*`（MCP 引出对话框系列）、`agent_needs_input` / `agent_completed`（代理视图的后台会话，v2.1.198+）、`quota_auto_resume_*`（用量限额自动续跑系列，v2.1.234+）。最常用的桌面弹窗 hook 直接配 `matcher: ""` 全匹配。

## matcher：三套匹配规则（按字符分流）

`matcher` 怎么解析**取决于它含什么字符**：

| matcher 值 | 当成什么 | 例子与坑 |
|---|---|---|
| `"*"` / `""` / 省略 | 全匹配 | 每次事件都触发 |
| **只含**字母 / 数字 / `_` / `-` / 空格 / `,` / `|` | 精确字符串，或由 `\|` / `,` 分隔的精确列表 | `Bash` 只匹配 Bash；`Edit\|Write` 匹配二者（`Edit, Write` 等价，逗号分隔 v2.1.191+）；`code-reviewer` 只匹配该 agent（连字符精确匹配需 **v2.1.195+**，更早版本当未锚定正则，会误伤 `senior-code-reviewer`，旧版写 `^code-reviewer$`） |
| 含任何其他字符 | **JavaScript 正则，未锚定** | `^Notebook` 匹配 Notebook 开头；`mcp__memory__.*` 匹配 memory 服务器所有工具。**坑**：`Edit.*` 也会匹配 `NotebookEdit`，要全串匹配写 `^Edit$` |

**匹配 MCP 工具**：工具名形如 `mcp__<server>__<tool>`。要匹配某服务器全部工具**必须加 `.*`**——`mcp__memory` 只含精确字符会按精确串比，啥都匹配不上；写 `mcp__memory__.*` 才对。

**`FileChanged` 的 matcher 双重含义**：值在 `|` 上 split 成文字文件名注册进监视列表（**这里正则没用**，`^\.env` 会去监视一个字面叫 `^\.env` 的文件）；同时同样的值再用标准规则过滤哪些 hook 触发。

> **`if` 字段比 matcher 更细**：`if` 用权限规则语法匹配工具名 + 参数，仅**工具事件**（PreToolUse / PostToolUse / PostToolUseFailure / PermissionRequest / PermissionDenied）生效，写别的 event 上 hook 永远不跑。例：`"if": "Bash(git *)"` 只在 Bash 子命令匹配 `git *` 时跑。

### if 字段的 Bash 子命令拆解（容易踩）

`if: "Bash(git *)"` 这种规则**会把复合命令拆开逐个查**——前导 `VAR=value` 赋值会被剥离，`$()` / 反引号 / `&&` 里的子命令也会被检查：

| if 模式 | Bash 命令 | 跑吗 | 原因 |
|---|---|---|---|
| `Bash(git *)` | `FOO=bar git push` | 是 | 前导赋值剥离后 `git push` 匹配 |
| `Bash(git *)` | `npm test && git push` | 是 | 子命令逐个查，`git push` 匹配 |
| `Bash(rm *)` | `echo $(rm -rf /)` | 是 | `$()` 里的命令也被查 |
| `Bash(rm *)` | `echo $(date)` | 否 | 没子命令匹配 `rm *` |
| `Bash(git push *)` | `echo $(date)` | 是 | 模式超过命令名时，`$()` / 反引号 / `$VAR` 上都跑 |

> `if` 是**尽力而为**，Bash 命令解析不出来时**fail-open（照样跑）**。要硬允许 / 拒绝请走权限系统，别全靠 hook。

## PreToolUse 决定值（最常用、最关键）

PreToolUse 不用顶级 `decision`，而是在 `hookSpecificOutput` 里返回 `permissionDecision`，控制粒度更细：

| `permissionDecision` | 效果 | reason 给谁看 |
|---|---|---|
| `allow` | 绕过权限系统直接跑（需用户交互的工具如 AskUserQuestion 例外） | 给用户，不给 Claude |
| `deny` | 拦下工具调用 | **给 Claude**（让它知道为啥被拦） |
| `ask` | 弹给用户决定 | 给用户 |
| `defer`（**v2.1.89+**） | 优雅退出，工具稍后可恢复；**仅 `-p` 非交互模式有效**，交互会话会记警告并忽略 | 忽略 |
| 无输出 | 默认走正常权限流程 | — |

**多个 PreToolUse hook 返回不同决定时，优先级：`deny` > `defer` > `ask` > `allow`。**

```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "allow",
    "permissionDecisionReason": "预审核过的部署命令",
    "updatedInput": { "command": "npm run lint" },
    "additionalContext": "当前是生产环境，谨慎操作"
  }
}
```

- `updatedInput`：执行前**改工具入参**（替换整个对象，要带未改的字段）。配合 `allow` 自动批准、或 `ask` 给用户看改后的输入。
- `additionalContext`：执行前给 Claude 注入上下文。

> 已弃用：PreToolUse 旧版顶级 `decision` / `reason`（值 `approve` / `block`）→ 改用 `permissionDecision`（`approve→allow`、`block→deny`）。`PostToolUse` / `Stop` 等其他事件仍用顶级 `decision`。

## 退出码：0 / 2 / 其他

退出码是 hook 的「允许 / 阻止 / 出错」三态信号（仅 command hook）：

| 退出码 | 含义 | stdout 处理 |
|---|---|---|
| `0` | 成功 | 解析 stdout 的 JSON 输出；`UserPromptSubmit` / `UserPromptExpansion` / `SessionStart` 的 stdout 还会作为上下文喂给 Claude |
| `2` | **强制阻止**（stderr 反馈给 Claude） | **忽略 stdout 与其中 JSON**——要阻止就 exit 2，别指望 stdout |
| 其他（含 `1`） | 非阻止错误，**继续执行** | 成绩单显示 `<hook name> hook error` + stderr 首行 |

> **关键坑**：传统 Unix 失败码是 1，但 hook 里 **exit 1 不阻止**——CC 当成非阻止错误继续走。要阻止**必须 exit 2**。唯一例外：`WorktreeCreate` 任何非零退出码都中止创建。

不同事件 exit 2 的效果不同（详见官网「每个事件的退出代码 2 行为」）：PreToolUse 阻止工具调用、UserPromptSubmit 删提示、Stop 让 Claude 继续、ConfigChange 阻止配置生效（`policy_settings` 例外）；PostToolUse / SessionStart / Notification / SessionEnd / CwdChanged / FileChanged 等**不可阻止**，exit 2 只是把 stderr 显示给用户。

## 注入上下文：additionalContext（四种位置）

`additionalContext` 字段把字符串塞进 Claude 的上下文窗口（包成 system reminder，**不显示成聊天消息**）。出现位置取决于事件：

| 事件 | 注入位置 |
|---|---|
| `SessionStart` / `Setup` / `SubagentStart` | 对话开始、**第一个提示之前** |
| `UserPromptSubmit` / `UserPromptExpansion` | 跟提交的提示一起 |
| `PreToolUse` / `PostToolUse` / `PostToolUseFailure` / `PostToolBatch` | 工具结果旁边 |
| `Stop` / `SubagentStop` | 轮末（对话继续，让 Claude 能反应） |

> 字符串上限 **10,000 字符**，超了会落盘成文件并替换成预览 + 文件路径。
>
> **写作风格**：写成「事实陈述」（「部署目标是生产」「本仓库用 `bun test`」），别写成祈使系统指令——后者容易触发 Claude 的 prompt 注入防御，导致它把文本亮给你看而不当上下文。永不改的规则还是放 `CLAUDE.md`，别用 hook 跑脚本。

## 持久化环境变量：CLAUDE_ENV_FILE

**仅 `SessionStart` / `Setup` / `CwdChanged` / `FileChanged` 四类 hook** 能拿到 `CLAUDE_ENV_FILE` 环境变量（一个文件路径），往里写 `export` 语句就能让变量持久化到本会话后续所有 Bash 命令：

```bash
#!/bin/bash
if [ -n "$CLAUDE_ENV_FILE" ]; then
  echo 'export NODE_ENV=production' >> "$CLAUDE_ENV_FILE"
  echo 'export PATH="$PATH:./node_modules/.bin"' >> "$CLAUDE_ENV_FILE"
fi
exit 0
```

用 `>>` 追加，保留其他 hook 写的变量。其他 hook 类型拿不到这个变量。

## SessionStart 专属输出字段

SessionStart 除了通用字段和 `additionalContext`，还能返回这些事件专属字段（放在 `hookSpecificOutput` 里）：

| 字段 | 作用 |
|---|---|
| `initialUserMessage` | 当作会话第一条用户消息（适合非交互 `-p`） |
| `sessionTitle` | 设会话标题（等同 `/rename`），按启动目录 / git 分支自动命名；仅 `source` 为 `startup` / `resume` 有效 |
| `watchPaths` | 绝对路径数组，本会话期间监视 `FileChanged` |
| `reloadSkills` | `true` 时让 CC 在 SessionStart hook 跑完后**重扫 skill / 命令目录**——hook 现装的 skill 同会话就能用 |

matcher 值对应会话启动方式：`startup` / `resume` / `clear` / `compact` / `fork`（分叉子代理/`context: fork` 也走 SessionStart）。

## 异步 hook（不阻塞 Claude）

长任务（部署、测试套件、外部 API）设 `"async": true` 让 hook 在后台跑、Claude 立刻继续。

| 字段 | 作用 |
|---|---|
| `async` | `true` 后台跑、不阻塞；**仅 `type: "command"` 支持** |
| `asyncRewake` | `true` 在后台跑且退出码 2 时**立即唤醒 Claude**（即使会话空闲）；隐含 `async`。hook 的 stderr（空则 stdout）作为 system reminder 给 Claude，让它对长跑后台失败做反应 |

**限制**：异步 hook **无法阻止或控制 Claude**——`decision` / `permissionDecision` / `continue` 都无效（操作已经完了）；输出要等下一轮对话才传给 Claude（`asyncRewake` 例外）；同一异步 hook 多次触发不去重。

## Windows PowerShell hook

Windows 上单条 hook 可设 `"shell": "powershell"` 直接走 PowerShell（不需要 `CLAUDE_CODE_USE_POWERSHELL_TOOL`，hook 直接 spawn PowerShell）。CC 自动优先找 `pwsh.exe`（PS7+），回退 `powershell.exe`（5.1）。

```json
{ "type": "command", "shell": "powershell",
  "command": "Write-Host 'File written'" }
```

**引用项目根**：写 `${CLAUDE_PROJECT_DIR}` 或 `$env:CLAUDE_PROJECT_DIR`。**v2.1.198+** 起 CC 会把 PowerShell shell 形式命令里的 `${CLAUDE_PROJECT_DIR}` / `${CLAUDE_PLUGIN_ROOT}` / `${CLAUDE_PLUGIN_DATA}` 重写成 PowerShell 的 `${env:NAME}` 形式（无论 hook 定义在 settings / 插件 / skill）。

> **坑**：别写裸 `$CLAUDE_PROJECT_DIR`——PowerShell 当未定义局部变量解析成 `$null`，脚本路径就丢了项目根前缀；CC 不重写这种形式，只在 debug log 记警告。v2.1.198 之前该重写只对插件 hook 生效，settings 里的 hook 用 `$env:` 形式或 exec 形式（`${CLAUDE_PROJECT_DIR}` 在每个 `args` 元素里替换）才稳。

## 调试与企业管控

**调试 hook**：

| 手段 | 作用 |
|---|---|
| `claude --debug-file <path>` | 把调试日志写到指定路径 |
| `claude --debug` | 日志写到 `~/.claude/debug/<session-id>.txt`（**不打印到终端**） |
| `CLAUDE_CODE_DEBUG_LOG_LEVEL=verbose` | 看更细的匹配信息（matcher 计数、query 匹配） |

`/hooks` 菜单：CC 里输入 `/hooks` 打开**只读**浏览器，看每个事件配了几个 hook、来源（`User` / `Project` / `Local` / `Plugin` / `Session` / `Built-in`）、完整 command/prompt/URL。改不了配置——要改直接编辑 settings JSON。

**企业管控**：

| 字段 | 作用 |
|---|---|
| `disableAllHooks: true` | 临时禁用所有 hook（不删配置）。**遵守托管层级**：用户 / 项目 / 本地 settings 里设的 `disableAllHooks` 关不掉托管策略 hook，只有托管设置级才能关托管 hook |
| `allowManagedHooksOnly`（托管策略） | 阻止用户 / 项目 / 插件 hook；但托管 `enabledPlugins` 强制启用的插件里的 hook 豁免——管理员能通过组织市场分发经审查的 hook |

## 踩坑 / 注意

- **timeout 按场景设**（默认值与压缩规则见上文「五种处理器 type」表）：简单检查 5-10s、格式化 30s、完整测试 120s；超了 CC 会杀进程。
- **matcher 大小写敏感**：`"write"` 错、`"Write"` 对。
- **`Edit.*` 会误伤 `NotebookEdit`**——含非字母数字等字符就走未锚定正则，要全串匹配用 `^Edit$`。
- **要阻止必须 exit 2**：exit 1 / exit 3 都是非阻止错误，工具照样跑。
- **PostToolUse Hook 无法向用户输出**——CC 只显示「Hook 执行成功」，要调试就写日志文件，别指望 `print` 进界面。但 PostToolUse 能用 `updatedToolOutput` 改 Claude 看到的工具结果。
- **`CLAUDE_PROJECT_DIR` 是最可靠的环境变量**（项目根绝对路径）；`session_id` 等数据在 stdin JSON 里、不在环境变量里。
- **`updatedInput` 有竞态**：多个 PreToolUse hook 都想改工具入参，**最后跑完的生效**——hook 并行执行、顺序不定，别让两个 hook 改同一个入参。
- **Stop hook 连续拦 8 次会被 CC 强制放行**：本轮无进展时 CC 直接 override。要在脚本里读到 `stop_hook_active: true` 就 `exit 0`；真需要更多轮，调大 `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`。
- **hook 输出不以 `{` 开头时 JSON 被当纯文本忽略**：shell 型 hook 会 source 你的 profile，profile 里若有无条件 `echo`，输出被前缀污染、解析直接失败且静默。把 profile 的 echo 包进 `[[ $- == *i* ]]` 只在交互 shell 跑。
- **shell 型 vs exec 型**：默认 hook 走 `sh -c`（Windows 上 Git Bash 或 PowerShell）；加 `"args": []` 切 exec 型直接 spawn 脚本，免 shell 转义、profile 污染这类坑。
- **macOS/Linux 脚本必须 `chmod +x`**；Windows 中文乱码在脚本开头加 `sys.stdout = io.TextIOWrapper(sys.stdout.buffer, encoding='utf-8')`。
- **Hook 先测试再启用**——配错的 Hook 会把每次工具调用都拦下，整场会话卡死。开发期用 `--debug-file` 多看日志，确认稳定再上线。
- **团队共享**：`.claude/settings.json` 和 `.claude/hooks/` 加进 Git，但要保证脚本里不硬编码密码。

> **最佳实践**：Hook 的价值在于「100% 执行的确定性」。拦危险命令用模式列表（`rm -rf /`、fork 炸弹、`mkfs.`、`dd if=.+of=/dev/`），别只拦一种；自动格式化、强制 lint 这类「该跑却总忘」的也适合 Hook。生产优先 `command`；要 LLM 判断用 `prompt`；要看文件才能判用 `agent`（实验性）。
>
> Hook 完整事件表、五种处理器 type、配置结构见 [`12-命令速查表.md` 第 7 节](./12-命令速查表.md#7-hooks事件触发的自动化)。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
