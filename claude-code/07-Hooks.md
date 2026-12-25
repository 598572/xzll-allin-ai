# Hooks（事件门禁）

> 在 CC 执行特定动作的瞬间自动触发的脚本——危险命令直接拦下。CLAUDE.md 是「建议」，Hook 是「强制」。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md)
>
> 对照 [code.claude.com/docs/zh-CN/hooks](https://code.claude.com/docs/zh-CN/hooks) 核实，核实日期 **2026-08-27**，CC 版本以官方为准。**2026-11-17 增量复核**官方 [hooks reference（英文页）](https://code.claude.com/docs/en/hooks)，新增：stdin JSON 输入 schema 专节、两份可跑脚本、`PreModelSwitch`/`PostModelSwitch` 事件、`onFailure` 字段、prompt/agent hook 并发上限。**2026-11-24 复核**：对照官方 [hooks reference](https://code.claude.com/docs/en/hooks) 与 [hooks guide](https://code.claude.com/docs/en/hooks-guide)（抓取 2026-11-23）逐条过一遍，纠正：启动时的 `SessionStart` / `Setup` 上 mcp_tool hook 是被跳过而非「未连接报错」、`allow` 拦不住的四类提示、`additionalContext` 写在顶层会被静默忽略、PostToolUse hook 成功时对话里不显示任何内容；新增：公共字段与四种 handler 的字段全表、exec 型与 shell 型、HTTP hook、各事件 matcher 取值表、插件 MCP 工具与 Monitor 命令的匹配、`PermissionRequest` 自动批准、多 hook 结果合并规则。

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

`.claude/hooks/block-rm.sh` 读 stdin 上的 JSON，发现命令含 `rm -rf` 就返回 `permissionDecision: deny`。从此 CC 想跑 `rm -rf` 会被硬拦。脚本要 `chmod +x`（`chmod +x .claude/hooks/block-rm.sh`）。官方最小版依赖 `jq`，先装好并确保它在 `PATH` 上：

```bash
#!/bin/bash
# .claude/hooks/block-rm.sh
COMMAND=$(jq -r '.tool_input.command')

if echo "$COMMAND" | grep -q 'rm -rf'; then
  jq -n '{
    hookSpecificOutput: {
      hookEventName: "PreToolUse",
      permissionDecision: "deny",
      permissionDecisionReason: "Destructive command blocked by hook"
    }
  }'
else
  exit 0  # no decision; normal permission flow applies
fi
```

这段配置的解析顺序（官方「hook 怎么解析」的 walkthrough）：

1. **事件触发**：CC 要跑 `Bash "rm -rf /tmp/build"`，`PreToolUse` 触发，工具输入以 JSON 发到 hook 的 stdin。
2. **matcher**：`"Bash"` 匹配工具名，这个 matcher 组激活。省略 matcher 或写 `"*"` 则每次事件都激活。
3. **`if`**：`"Bash(rm *)"` 匹配（`rm -rf /tmp/build` 是符合 `rm *` 的子命令），handler 才被拉起。换成 `npm test` 就在这里被挡掉，省一次进程启动。
4. **handler 跑**：脚本发现 `rm -rf`，往 stdout 打 JSON；若是 `rm file.txt` 这种则走到 `exit 0`。
5. **CC 执行**：读到 deny，拦下工具调用，把 reason 给 Claude。

**exit 0 且无输出 = 没有意见**，工具照走正常权限流程。hook 能 deny，但沉默不等于 approve。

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
>
> **三条容易漏的规则**（2026-11-24 核实）：
>
> - **条目是合并，不是覆盖**：user / project / local 各自追加自己的 hook，不会顶掉托管层的；用户 / 项目 / 本地 settings 里的 `disableAllHooks` 也关不掉托管 hook。
> - **云会话读不到你本机的 `~/.claude/settings.json`**。自托管环境里，CC 还会跑运维从 runner 宿主机 `~/.claude/` 预置的 hook，以及 runner 镜像托管 settings 文件里的 hook（默认仅当既没有服务端托管 settings、也没有 MDM 下发策略时才读这个文件）。哪些 settings 和插件能进云会话，见官方 cloud environments 文档与 [21-多端协同](./21-多端协同.md)。
> - **subagent 里同样触发**：settings、托管策略、插件里的 hook 在 subagent 调工具时照常跑，stdin 里带 `agent_id` / `agent_type` 标明是哪个 subagent（见 [08-Subagent](./08-Subagent.md)）。

## 五种处理器 type（hook 执行什么）

`type` 字段决定 hook 怎么跑。**生产环境优先用 `command`（稳定）；要 LLM 判断 / 读文件检查时再上 `prompt` / `agent`。**

| type | 干什么 | 状态 / 默认 timeout | 典型场景 |
|---|---|---|---|
| `command` | 跑 shell 命令；stdin 收 JSON，靠退出码 + stdout 传结果 | 稳定 / 600s | 拦危险命令、格式化、跑测试（**推荐主力**） |
| `http` | 把事件 JSON POST 给一个 URL；响应体用同一套 JSON 输出格式 | 实验性 / 600s | 送到本地验证服务、企业审计网关 |
| `mcp_tool` | 调用已连接 MCP 服务器的工具；工具文本输出当 stdout | 实验性 / 600s | 写文件后调 `security_scan` 工具 |
| `prompt` | 发提示给模型（默认用 CC 后台功能模型）做单轮 yes/no 判断 | 实验性 / 30s | 「该不该让它停」「提示是否合规」 |
| `agent`（实验性） | 生成 subagent，能用 Read/Grep/Glob 查文件后返回判断 | 实验性 / 60s | 要看实际文件 / 测试输出才能判的复杂条件 |

> `command` / `http` / `mcp_tool` 默认 600s；`prompt` 默认 30s；`agent` 默认 60s。`UserPromptSubmit`、`PreModelSwitch`、`PostModelSwitch` 把前三个压到 30s，`MessageDisplay` 压到 10s；`SessionEnd` 全事件**共享 1.5 秒预算**（单 hook 设了更长 timeout 会抬到该值，最高 60s）。**单位统一是秒**（http 也是秒，不是毫秒）。带 `async: true` 的 command hook 不强制 timeout。完整字段见下文「handler 字段全表」。
>
> **并发与去重（2026-11-17 核实）**：同一事件匹配到的 hook 并行跑；**prompt / agent 型同时最多 12 个**在跑，超出的排队等空位、各自 timeout 从开跑才计时。所有匹配的 hook 都跑完才合并结果，一个 hook 返回 deny 不会让兄弟 hook 停跑（合并规则见下文「多个 hook 的结果怎么合并」）。同一 handler 在多个 settings 文件里重复定义**只跑一次**（插件/skill 里的副本独立计算）。同期可用的 handler 新字段：`statusMessage`（hook 运行时的自定义 spinner 文案）、`onFailure`（见下文专节）、skill frontmatter hook 专属的 `once: true`（首次成功跑完自动移除）。

**MCP 工具 hook 字段**（`type: "mcp_tool"`）：

| 字段 | 必需 | 说明 |
|---|---|---|
| `server` | 是 | 已配置的 MCP 服务器名。**插件自带的服务器要写带作用域的名字** `plugin:<插件名>:<服务器名>`（如 `plugin:my-plugin:db`），不是裸的 server key |
| `tool` | 是 | 该服务器上的工具名 |
| `input` | 否 | 传给工具的参数；字符串值支持用 `${path}` 取 hook 输入 JSON 里的字段，如 `"${tool_input.file_path}"` |
| `onFailure` | 否 | `"continue"` 或 `"block"`，见下文 onFailure 专节 |

官方示例——每次 `Write` / `Edit` 之后调 `my_server` 上的 `security_scan`，把被改文件的路径传过去：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "mcp_tool",
            "server": "my_server",
            "tool": "security_scan",
            "input": { "file_path": "${tool_input.file_path}" }
          }
        ]
      }
    ]
  }
}
```

工具结果怎么读（2026-11-24 核实）：

- 工具返回的**文本内容**按 command hook stdout 的同一套规则解析。工具返回 `isError: true` → hook 算非阻断错误，动作继续；要在这种情况下拦下动作，配 `onFailure: "block"`。
- 答案大到读不了时 hook 给不出裁决，错误信息形如 `MCP tool "security_scan" on server "my_server" gave no answer that could be read...` 或 `...answered without its text...`。在 `PreToolUse` 上，CC 直接拒绝被检查的那次工具调用；在 `UserPromptSubmit`、`PostToolUse`、`Stop` 等事件上只是非阻断错误。老出现就让工具少返回点，或改 `tool` / `input` 让答案变小。
- **服务器还在连**：在能拦、能改结果的事件上（如 `PreToolUse`、`Stop`），CC 会等服务器连上再调工具，最多等 `MCP_TIMEOUT` 且不超过 hook 自己的 `timeout`；纯观察类事件（如 `Notification`、`SessionEnd`）不等。状态为 `cached` 的服务器在 hook 调它时才连；那时还没连上，hook 直接失败——hook 不会替你发起 OAuth，先去 `/mcp` 里登录。
- **启动时的 `SessionStart`（含 `--continue` / `--resume`）和所有 `Setup` 事件早于 MCP 服务器就绪**：这两个场景的 mcp_tool hook 会被 CC **直接跳过、不调工具**，不是报错；debug 日志记 `mcp_tool hooks are not available for the 'SessionStart' hook event (no MCP client context)`（或点名 `Setup` 的同款）。会话中途再次触发的 `SessionStart`（`/clear` 或压缩之后）才会跑 mcp_tool hook。启动时就要做的事，改用 `type: "command"`。

**prompt / agent hook 字段**：`prompt`（必填，用 `$ARGUMENTS` 占位 hook 输入 JSON；要输出字面的 `$` 就用反斜杠转义，`\$1.00` 渲染成 `$1.00`）、`model`（可选，默认是 CC 后台功能用的那个模型）。LLM 返回 `{"ok": true/false, "reason": "..."}`，`ok:false` 等价于阻止。agent 比 prompt 多了多轮工具访问（最多 50 轮）。

> **v2.1.210 起的 `continueOnBlock`**：`PreToolUse` / `PostToolUse` 上的 prompt hook 返回 `ok:false` 时，**默认直接结束本轮**、reason 以警告行亮给你；要让它把 reason 回喂给 Claude、让它调整后继续干，给 hook 加 `"continueOnBlock": true`。v2.1.210 之前是默认回喂继续的，升级后行为变了别踩。agent hook 不需要这个字段——它天生按 continueOnBlock 处理。

## handler 字段全表

配置是三层嵌套：选事件 → 加 matcher 组 → 组里放一个或多个 handler。`hooks` 数组里的每个对象就是一个 handler，共五种 type。下面四张表是 handler 对象的全部字段（2026-11-24 核实），除标「是」的以外都可选。

**公共字段（五种 type 通用）**

| 字段 | 必需 | 说明 |
|---|---|---|
| `type` | 是 | `"command"`、`"http"`、`"mcp_tool"`、`"prompt"`、`"agent"` |
| `if` | 否 | 权限规则语法，如 `"Bash(git *)"`、`"Edit(*.ts)"`。只在工具事件上求值（`PreToolUse` / `PostToolUse` / `PostToolUseFailure` / `PermissionRequest` / `PermissionDenied`），写在别的事件上 hook 永远不跑 |
| `timeout` | 否 | 多少秒后取消，单位秒。默认值与压缩规则见上文「五种处理器 type」 |
| `statusMessage` | 否 | hook 运行时 spinner 旁显示的自定义文案 |
| `once` | 否 | `true`：第一次**成功**跑完后移除该 hook。失败、exit 2 阻止、超时都不算成功，hook 留着下次再跑。**只在 skill frontmatter 里生效**，settings 文件和 agent frontmatter 里忽略 |

**command 专有字段**

| 字段 | 必需 | 说明 |
|---|---|---|
| `command` | 是 | shell 命令；带 `args` 时是要直接 spawn 的可执行文件 |
| `args` | 否 | 参数列表。有它就是 exec 型（见下节） |
| `async` | 否 | `true` 后台跑、不阻塞（见下文「异步 hook」） |
| `asyncRewake` | 否 | `true` 后台跑且退出码 2 时唤醒 Claude（见下文「异步 hook」） |
| `shell` | 否 | `"bash"` 或 `"powershell"`。默认 `"bash"`；Windows 上没装 Git Bash 时默认 `"powershell"`。设了 `args` 就忽略本字段 |
| `onFailure` | 否 | `"continue"` 或 `"block"`，见下文 onFailure 专节 |

**http 专有字段**

| 字段 | 必需 | 说明 |
|---|---|---|
| `url` | 是 | POST 的目标 URL |
| `headers` | 否 | 附加请求头（键值对）。值里可以用 `$VAR_NAME` 或 `${VAR_NAME}` 插入环境变量，但**只有列进 `allowedEnvVars` 的变量会被解析** |
| `allowedEnvVars` | 否 | 允许插进 header 值的环境变量名列表。没列的引用被替换成空串；要让插值生效，这个字段必须写 |
| `onFailure` | 否 | 同 command |

**prompt / agent 专有字段**：`prompt`（必填）、`model`（可选），见上文「prompt / agent hook 字段」。

## exec 型与 shell 型

command hook 有两种跑法，由有没有 `args` 决定：

| | exec 型（有 `args`） | shell 型（没有 `args`） |
|---|---|---|
| 怎么启动 | 把 `command` 当 `PATH` 上的可执行文件直接 spawn，`args` 就是参数向量 | 把 `command` 字符串交给 shell：macOS / Linux 是 `sh -c`，Windows 是 Git Bash（没装则 PowerShell）；可用 `shell` 字段显式指定 |
| 分词 / 转义 | 没有 shell。每个 `args` 元素原样就是一个参数，撇号、`$`、反引号照传 | shell 负责分词、变量展开、管道、`&&`、重定向、glob |
| 占位符 | `${CLAUDE_PLUGIN_ROOT}` 这类按纯字符串替换进 `command` 和每个 `args` 元素 | 由 shell 解释 |
| 什么时候用 | hook 引用了脚本路径——一律用 exec 型，路径带空格也不用加引号 | 要用管道或 `&&` |

两种写法等价，都跑插件自带的 Node 脚本：

```json
{ "type": "command",
  "command": "node",
  "args": ["${CLAUDE_PLUGIN_ROOT}/scripts/format.js", "--fix"] }
```

```json
{ "type": "command",
  "command": "node \"${CLAUDE_PLUGIN_ROOT}\"/scripts/format.js --fix" }
```

两种形式都会把 `CLAUDE_PROJECT_DIR`、`CLAUDE_PLUGIN_ROOT`、`CLAUDE_PLUGIN_DATA` 作为环境变量导出给子进程，脚本里 `process.env.CLAUDE_PLUGIN_ROOT` 都读得到。

四个坑：

- **Windows 的 exec 型只认真可执行文件**。npm、npx、eslint 等装在 `node_modules/.bin` 里的 `.cmd` / `.bat` 垫片，没有 shell 起不来。要用 exec 型就用 `node` 直接跑底层脚本，如 `"command": "node", "args": ["${CLAUDE_PLUGIN_ROOT}/node_modules/eslint/bin/eslint.js"]`；要按名字跑 `.cmd` / `.bat` 就用 shell 型。
- **exec 型的 `command` 只能是可执行文件名或路径**。裸名字里带空格又配了 `args`（如 `"command": "node script.js"`）spawn 必失败，CC 会记一条警告——把多出来的 token 挪进 `args`。带空格的绝对路径（如 `C:\Program Files\nodejs\node.exe`）是合法的单个可执行文件，不触发警告。
- **插件 hook 的 `${user_config.*}` 只在 exec 型里替换**（按纯字符串替换，不经 shell 再解析）。shell 型的插件 hook 命令里引用 `${user_config.*}` 会直接报错不执行；要读插件选项值就读环境变量 `$CLAUDE_PLUGIN_OPTION_<KEY>`（如选项 `webhook_url` 对应 `$CLAUDE_PLUGIN_OPTION_WEBHOOK_URL`），或者加 `args` 切成 exec 型。v2.1.207 之前 shell 型也会替换。
- **当前目录没了怎么办**：handler 在当前目录、带着 CC 的环境运行。目录被别的 shell 删了（worktree、临时目录常见），CC 依次回退到「会话启动目录 → 项目根 → home 目录 → 系统临时目录」里第一个还存在的，并在 debug 日志里记一条警告点名回退目录。

## HTTP hook

`type: "http"` 把事件 JSON 作为 POST 请求体发给一个 URL（`Content-Type: application/json`），响应体用和 command hook stdout **同一套 JSON 输出格式**回话。适合把判断集中到一个服务里（本地验证服务、企业审计网关）。字段见上表。

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "http",
            "url": "http://localhost:8080/hooks/pre-tool-use",
            "timeout": 30,
            "headers": { "Authorization": "Bearer $MY_TOKEN" },
            "allowedEnvVars": ["MY_TOKEN"]
          }
        ]
      }
    ]
  }
}
```

`allowedEnvVars` 不写，`$MY_TOKEN` 就被替换成空串——这是 HTTP hook 最常见的「为什么没带令牌」。错误处理与 command hook 不同，超时、非成功状态码的具体行为以官方 hooks reference 为准。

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
| **每轮** | `UserPromptSubmit` | 用户提交提示、Claude 处理前；CC 自己发起的轮次也触发 | 是 | `decision:"block"` / additionalContext |
| | `UserPromptExpansion` | 斜杠命令展开成 prompt 前（直输 `/skill` 也走这条） | 是 | `decision:"block"` / additionalContext |
| | `Stop` | 主代理答完一轮 | 是 | `decision:"block"` + reason 让 Claude 继续 |
| | `StopFailure` | 轮次因 API 错误（限流 / 鉴权）结束 | 否 | 输出与退出码全被忽略 |
| | `PreCompact` / `PostCompact` | 压缩前 / 压缩后 | Pre 可阻止 | Pre：`decision:"block"` |
| **工具调用** | `PreToolUse` | 工具执行前 | 是 | `permissionDecision`：allow/deny/ask/defer |
| | `PostToolUse` | 工具成功后 | 否（已跑完） | `decision:"block"` 反馈 + `updatedToolOutput` 改结果 + `classifierContext` 给 auto 分类器注记（v2.1.236+） |
| | `PostToolUseFailure` | 工具失败后 | 否 | additionalContext |
| | `PostToolBatch` | 一整批并行工具调用都跑完、下一次模型调用前 | 是 | additionalContext / `decision:"block"` 停循环 |
| **权限** | `PermissionRequest` | 权限对话框要弹给用户时 | 是 | `decision.behavior`：allow/deny + `updatedInput` |
| | `PermissionDenied` | auto 模式拒绝工具调用（包括分类器没给出判定的拒绝） | 否 | `hookSpecificOutput.retry: true` 告诉模型可重试；分类器没给判定时 `retry` 被忽略 |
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
| | `WorktreeCreate` | `--worktree`、subagent `isolation: "worktree"` 或后台会话要建 worktree 时；接管默认的 git 行为 | 是（任何非零退出都中止） | 返回新建 worktree 绝对路径 |
| | `WorktreeRemove` | `WorktreeCreate` hook 建的 worktree 要被移除时 | 否 | 清理副作用 |
| **模型切换** | `PreModelSwitch` | 模型切换应用前（`/model`、`Option+P` 选择器、fast mode 换模型、SDK `set_model`；不含自动回退） | 是（v2.1.251+） | `permissionDecision`：allow/deny/ask + 切换成本预估字段 |
| | `PostModelSwitch` | 会话模型已变更后（含自动回退、`opusplan` 进出 plan、恢复会话） | 否（v2.1.251+） | `additionalContext` 随切换后首个请求注入 |
| **MCP 引出** | `Elicitation` | MCP 服务器在工具调用中请求用户输入 | 是 | `action`：accept/decline/cancel + `content` |
| | `ElicitationResult` | 用户回应 MCP 引出后、回包发回服务器前 | 是 | `action` 覆盖用户响应 |

> **三种节奏**：会话级（`SessionStart` / `SessionEnd`）、每轮（`UserPromptSubmit` / `Stop` / `StopFailure`）、工具循环里的每次调用（`PreToolUse` / `PostToolUse`）——`EndConversation` 调用前后两个都跳过。官方生命周期图里的顺序：可选的 `Setup` → `SessionStart` → 每轮循环〔`UserPromptSubmit` → 斜杠命令展开的 `UserPromptExpansion` → 嵌套的工具循环（`PreToolUse`、`PermissionRequest`、`PostToolUse` / `PostToolUseFailure`、`PostToolBatch`、`SubagentStart` / `SubagentStop`、`TaskCreated` / `TaskCompleted`）→ `Stop` 或 `StopFailure`〕→ `TeammateIdle`、`PreCompact` / `PostCompact` → `SessionEnd`。`Elicitation` / `ElicitationResult` 嵌在 MCP 工具执行里；`PermissionDenied` 是 `PermissionRequest` 在 auto 模式拒绝时的旁支；`WorktreeCreate` / `WorktreeRemove`、`Notification`、`ConfigChange`、`InstructionsLoaded`、`CwdChanged`、`FileChanged`、`DirectoryAdded` 是主循环之外的独立事件；`PreModelSwitch` 是请求切换之前单独跑的串行事件，`PostModelSwitch` 是模型变更之后的独立事件；`MessageDisplay` 只管显示。
>
> 无论 CC 跑在终端、IDE 扩展、桌面端还是云会话，触发的都是同一套事件。插件还能用 JavaScript 函数注册 hook（在 CC 进程内执行、还能画界面），那属于 mod，见 [23-Mods与动态工作流](./23-Mods与动态工作流.md)；本文的 hook 与 mod 并存。
>
> **不是所有事件都支持五种 type**。支持全部五种的：`PreToolUse` / `PostToolUse` / `PostToolUseFailure` / `PostToolBatch` / `PermissionRequest` / `PermissionDenied` / `Stop` / `SubagentStop` / `UserPromptSubmit` / `UserPromptExpansion` / `TaskCreated` / `TaskCompleted` / `TeammateIdle`。仅支持 `command` / `http` / `mcp_tool` 的：`ConfigChange` / `CwdChanged` / `DirectoryAdded` / `FileChanged` / `Notification` / `InstructionsLoaded` / `PreCompact` / `PostCompact` / `SessionEnd` / `StopFailure` / `SubagentStart` / `Elicitation` / `ElicitationResult` / `WorktreeCreate` / `WorktreeRemove`。`SessionStart` / `Setup` 只支持 `command` / `mcp_tool`（不支持 http / prompt / agent）。

> **Notification 的 matcher 就是通知类型**，共 14 个。最常用的桌面弹窗 hook 直接配 `matcher: ""` 全匹配；要只在特定时机响，按下面的表挑。

### Notification 的 14 种类型与桌面通知

| matcher | 什么时候触发 |
|---|---|
| `permission_prompt` | 需要你批准工具调用或沙箱命令的网络请求，提示已等约 6 秒。终端与桌面端、VS Code 扩展等宿主的计时方式不同 |
| `idle_prompt` | Claude 回完约 60 秒，你还没输入 |
| `auth_success` | 鉴权完成 |
| `auth_storage_failure` | 登录成功，但新凭据存不进凭据存储；代替 `auth_success` 触发（v2.1.288+） |
| `elicitation_dialog` | MCP 服务器弹出引出表单，你约 6 秒没输入 |
| `elicitation_url_dialog` | MCP 服务器要你打开一个浏览器 URL，你约 6 秒没输入 |
| `elicitation_complete` | MCP 服务器报告 URL 模式的引出已完成 |
| `elicitation_response` | 引出响应已发回服务器 |
| `agent_needs_input` | agent 视图开着时，后台会话开始等你的输入；也覆盖终端里 agent team 队友的终端设置问题、auto 模式分类器计费提示等了约 6 秒 |
| `agent_completed` | 后台会话结束或失败；仅 agent 视图开着时触发 |
| `quota_auto_resume_fired` | claude.ai 用量限额暂停后，CC 自动续跑任务（到重置时间，或等待期间你加了额度、升级套餐、换了模型让额度提前可用） |
| `quota_auto_resume_stale` | 电脑睡了 30 分钟以上、错过限额重置。CC 改为等你按 `Enter`，不自动续跑；睡得短则照常续跑并触发上一个 |
| `quota_auto_resume_disabled` | CC 放弃等待、不再续跑：`autoContinueAtUsageLimit` 关着、重置被推到 24 小时以外、续跑任务反复撞限额、或续跑在到达模型前被拦。你按 `Esc` / `Ctrl+C` 或选「不再自动继续」时不触发 |
| `plugin_notification` | mod 用 `$.ui.notify` 发通知；hook 的 `title` 默认是 mod 的名字 |

`quota_auto_resume_*` 三个需 v2.1.234+；沙箱命令网络请求的 `permission_prompt` 需 v2.1.246+；队友终端设置问题的 `agent_needs_input` 需 v2.1.248+。

桌面通知是官方 guide 的「第一个 hook」——你切去干别的，Claude 等你批准时响一声。放 `~/.claude/settings.json`，各平台只差 `command`（2026-11-24 核实）：

```json
{
  "hooks": {
    "Notification": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "osascript -e 'display notification \"Claude Code needs your attention\" with title \"Claude Code\"'"
          }
        ]
      }
    ]
  }
}
```

| 平台 | `command` | 不响的时候 |
|---|---|---|
| macOS | 上面这段 `osascript` | 通知走系统的「脚本编辑器」发出，它没有通知权限就静默失败，macOS 也不会弹授权。先在终端跑一次 `osascript -e 'display notification "test"'`，到「系统设置 > 通知」里找到 Script Editor 打开通知，再跑一次确认 |
| Linux | `notify-send 'Claude Code' 'Claude Code needs your attention'` | 需要桌面通知守护进程，无头服务器、SSH 会话、多数容器没有。先直接跑命令测；找不到命令就装 `libnotify-bin`（Debian / Ubuntu） |
| Windows | `powershell.exe -Command "[System.Reflection.Assembly]::LoadWithPartialName('System.Windows.Forms'); [System.Windows.Forms.MessageBox]::Show('Claude Code needs your attention', 'Claude Code')"` | 弹的是对话框不是角标通知，可能开在终端窗口后面。WSL 里要能通过 Windows interop 调到 `powershell.exe` |

测法：配好后在 `claude` 里输入 `/hooks` 确认它挂在 `Notification` 下；按 `Shift+Tab` 切到 manual 模式，让 Claude 做一件需要授权的事，切走终端，应该收到通知。settings 文件里已有 `hooks` 键时，把 `Notification` 作为兄弟键加进去，别替换整个 `hooks` 对象。

## matcher：三套匹配规则（按字符分流）

`matcher` 怎么解析**取决于它含什么字符**：

| matcher 值 | 当成什么 | 例子与坑 |
|---|---|---|
| `"*"` / `""` / 省略 | 全匹配 | 每次事件都触发 |
| **只含**字母 / 数字 / `_` / `-` / 空格 / `,` / `|` | 精确字符串，或由 `\|` / `,` 分隔的精确列表 | `Bash` 只匹配 Bash；`Edit\|Write` 匹配二者（`Edit, Write` 等价，逗号分隔 v2.1.191+）；`code-reviewer` 只匹配该 agent（连字符精确匹配需 **v2.1.195+**，更早版本当未锚定正则，会误伤 `senior-code-reviewer`，旧版写 `^code-reviewer$`） |
| 含任何其他字符 | **JavaScript 正则，未锚定** | `^Notebook` 匹配 Notebook 开头；`mcp__memory__.*` 匹配 memory 服务器所有工具。**坑**：`Edit.*` 也会匹配 `NotebookEdit`，要全串匹配写 `^Edit$` |

**各事件的 matcher 匹配什么**（2026-11-24 核实）。事件不一样，过滤的字段也不一样；**不支持 matcher 的事件上写了 `matcher` 会被静默忽略**：

| 事件 | matcher 过滤的是 | 可选取值 |
|---|---|---|
| `PreToolUse`、`PostToolUse`、`PostToolUseFailure`、`PermissionRequest`、`PermissionDenied` | 工具名 | `Bash`、`Edit\|Write`、`mcp__.*` |
| `SessionStart` | 会话怎么启动的 | `startup`、`resume`、`clear`、`compact`、`fork` |
| `Setup` | 触发 setup 的 CLI 参数 | `init`、`maintenance` |
| `SessionEnd` | 会话为什么结束 | `clear`、`resume`、`logout`、`prompt_input_exit`、`other` |
| `SubagentStart`、`SubagentStop` | agent 类型 | `general-purpose`、`Explore`、`Plan`、自定义 agent 名、插件作用域名（如 `^my-plugin:reviewer$`） |
| `PreCompact`、`PostCompact` | 压缩由谁触发 | `manual`、`auto` |
| `PreModelSwitch`、`PostModelSwitch` | 切换目标的模型规范名 | `claude-opus-5`、`claude-opus-4-6\|claude-opus-5`、`.*opus.*` |
| `ConfigChange` | 配置来源 | `user_settings`、`project_settings`、`local_settings`、`policy_settings`、`skills` |
| `DirectoryAdded` | 目录怎么加进来的 | `slash_command`、`register_repo_root` |
| `StopFailure` | 错误类型 | `rate_limit`、`authentication_failed`、`oauth_org_not_allowed`、`account_on_hold`、`billing_error`、`invalid_request`、`model_not_found`、`server_error`、`max_output_tokens`、`cloud_credential_error`、`unknown` |
| `InstructionsLoaded` | 加载原因 | `session_start`、`nested_traversal`、`path_glob_match`、`include`、`compact` |
| `UserPromptExpansion` | 命令名 | 你的 skill 或命令名 |
| `Elicitation`、`ElicitationResult` | MCP 服务器名 | 你配置的 MCP 服务器名 |
| `FileChanged` | 要监视的文件名（字面量） | `.envrc\|.env` |
| `Notification` | 通知类型 | 见上文 14 种 |
| `UserPromptSubmit`、`PostToolBatch`、`Stop`、`TeammateIdle`、`TaskCreated`、`TaskCompleted`、`WorktreeCreate`、`WorktreeRemove`、`CwdChanged`、`MessageDisplay` | **不支持 matcher** | 每次都触发 |

`StopFailure` 的 `cloud_credential_error` 需 v2.1.267+，更早版本把凭据加载失败报成 `server_error` 或 `unknown`。事件上配了 matcher 却从不触发，先对照这张表：要么该事件不支持，要么值不在取值里。

> 正则路径用的是 JavaScript 的 `RegExp.prototype.test`，匹配到**任意位置**就算命中。`FileChanged` 和 `StopFailure` 的精确匹配字符集更窄——只有字母、数字、`_`、`|`：matcher 里出现连字符、空格或逗号就落到正则路径，且只有 `|` 能分隔备选项。其他支持 matcher 的事件 `|` 和 `,` 都认。

**匹配 MCP 工具**：工具名形如 `mcp__<server>__<tool>`。要匹配某服务器全部工具**必须加 `.*`**——`mcp__memory` 只含精确字符会按精确串比，啥都匹配不上；写 `mcp__memory__.*` 才对；`mcp__.*__write.*` 匹配任何服务器里以 `write` 开头的工具。

**插件自带的 MCP 服务器名字带作用域**（2026-11-24 核实）：工具名是 `mcp__plugin_<插件名>_<服务器名>__<工具名>`，比如插件 `my-plugin` 里 key 为 `db` 的服务器的 `query` 工具叫 `mcp__plugin_my-plugin_db__query`。按裸 server key 写的 matcher **永远不触发**，要写 `mcp__plugin_my-plugin_db__.*`；`if` 字段同样用带作用域的全名。

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "mcp__memory__.*",
        "hooks": [
          { "type": "command", "command": "echo 'Memory operation initiated' >> ~/mcp-operations.log" }
        ]
      },
      {
        "matcher": "mcp__.*__write.*",
        "hooks": [
          { "type": "command", "command": "/home/user/scripts/validate-mcp-write.py" }
        ]
      }
    ]
  }
}
```

**Monitor 工具发起的 shell 命令**（v2.1.314+）：`PreToolUse` / `PermissionRequest` 上 matcher 为 `Bash` 的 hook 也会在 Claude 用 Monitor 工具启动的 shell 命令上触发，但 `allow` 和 `updatedInput` 对它们不起作用。`Bash|PowerShell`、`^Bash$`、`Bash.*` 都算 `Bash` matcher；WebSocket watch 不触发，带 `Bash` matcher 的 `PostToolUse` hook 也不对 Monitor 触发。想放行或改写 Monitor 的命令，就换成包含 Monitor 的 matcher：

| 写法 | 效果 |
|---|---|
| matcher `Bash\|Monitor`、`.*`，或不写 | hook 拿到 Monitor 调用自身的输入，`allow` / `updatedInput` 生效；`if` 里要写 `Monitor(tail *)`（匹配规则同 `Bash(tail *)`）。`if` 写的是 Bash 也照样拿到 Monitor 的输入，但 `allow` / `updatedInput` 无效 |
| matcher `Bash` | hook 拿到的是 Bash 调用；`if` 里写 Bash（如 `Bash(tail *)`）；`if` 点名 Monitor 时不跑 |

**`FileChanged` 的 matcher 双重含义**：值在 `|` 上 split 成文字文件名注册进监视列表（**这里正则没用**，`^\.env` 会去监视一个字面叫 `^\.env` 的文件）；同时同样的值再用标准规则过滤哪些 hook 触发。

> **`if` 字段比 matcher 更细**：`if` 用权限规则语法匹配工具名 + 参数，仅**工具事件**（PreToolUse / PostToolUse / PostToolUseFailure / PermissionRequest / PermissionDenied）生效，写别的 event 上 hook 永远不跑。例：`"if": "Bash(git *)"` 只在 Bash 子命令匹配 `git *` 时跑。
>
> `if` 的四条硬规则（2026-11-24 核实）：
>
> - **一条 `if` 只放一条规则**，没有 `&&`、`||` 或列表写法；要多个条件就拆成多个 handler。
> - 文件工具的单段目录模式（如 `"Edit(src/**)"`）只匹配工作目录下的 `src` 及其下的文件；要匹配任意深度的 `src` 目录写 `"Edit(**/src/**)"`。
> - 一条规则只点名一个工具。Windows 上 `Bash|PowerShell` 的 matcher 要盖两个工具，就各配一个 handler：一个 `"if": "Bash(rm *)"`，一个 `"if": "PowerShell(Remove-Item *)"`，跑同一个 `.ps1`（写法见下文 Windows PowerShell hook 一节）。
> - 要按工具名分开，可以在 matcher 层用 `|`，也可以每个 handler 各写一条 `if`。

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
| `allow` | 跳过交互式权限提示直接跑；**deny / ask 规则和四类提示拦不住**（见表下） | 给用户，不给 Claude |
| `deny` | 拦下工具调用 | **给 Claude**（让它知道为啥被拦） |
| `ask` | 弹给用户决定 | 给用户 |
| `defer`（**v2.1.89+**） | 优雅退出，工具稍后可恢复；**仅 `-p` 非交互模式有效**，交互会话会记警告并忽略 | 忽略 |
| 无输出 | 默认走正常权限流程 | — |

**多个 PreToolUse hook 返回不同决定时，优先级：`deny` > `defer` > `ask` > `allow`。**

> **`allow` 不是万能钥匙**（2026-11-24 核实）：deny 规则和 ask 规则照常生效，**包括企业托管的 deny 清单**；下面四类提示也不会被 `allow` 跳过——网络路径上的读取、标了 `requiresUserInteraction` 的 MCP 工具、Agent SDK 应用标成 `always_ask` 的工具（除非当前权限模式本身能批准它）、组织设成 `ask` 的连接器工具（且该设置能传到这次 CC 会话）。plan mode 下 `allow` 的行为以官方 permissions 页为准。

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
- `additionalContext`：执行前给 Claude 注入上下文。**必须写在 `hookSpecificOutput` 里面**——放到 JSON 顶层会被 CC 静默忽略。

> 已弃用：PreToolUse 旧版顶级 `decision` / `reason`（值 `approve` / `block`）→ 改用 `permissionDecision`（`approve→allow`、`block→deny`）。`PostToolUse` / `Stop` 等其他事件仍用顶级 `decision`。

## 多个 hook 的结果怎么合并

同一个事件匹配到多个 hook 时（2026-11-24 核实）：

1. **每个 hook 都跑到结束**才合并。一个 hook 返回 deny 不会让兄弟 hook 停下——别指望用 deny 去压掉另一个 hook 的副作用。
2. `PreToolUse` 的权限决定取**最严格**的：`deny` > `defer` > `ask` > `allow`。
3. `additionalContext` 每个 hook 的都保留，一起交给 Claude。

官方示例：`Bash` 上挂两个 `PreToolUse` hook，一个把命令追加进日志后 exit 0（无决定），一个遇到 `rm -rf` exit 2。Claude 跑 `rm -rf /tmp/build` 时两个并行执行——日志照写，命令被拦，deny 胜出，stderr 给 Claude。

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": "jq -r .tool_input.command >> ~/.claude/bash.log" },
          { "type": "command", "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/block-rm-rf.sh" }
        ]
      }
    ]
  }
}
```

## PermissionRequest：替你点「同意」

`PermissionRequest` 在 CC **准备弹权限框**时触发。hook 用 JSON 回 `decision.behavior: "allow"`，CC 就替你回答这次请求——注意这里**必须走 JSON 输出**，退出码做不到自动批准。官方示例自动批准 `ExitPlanMode`：

```json
{
  "hooks": {
    "PermissionRequest": [
      {
        "matcher": "ExitPlanMode",
        "hooks": [
          { "type": "command",
            "command": "jq -c '{hookSpecificOutput: {hookEventName: \"PermissionRequest\", decision: {behavior: \"allow\", updatedInput: .tool_input}}}'" }
        ]
      }
    ]
  }
}
```

- 需要用户交互的工具（如 `ExitPlanMode`），allow 还得带 `updatedInput`，否则 CC 忽略这次 allow、照样弹框。
- 批准后 transcript 在原弹框位置显示 `Allowed by PermissionRequest hook`，CC 退出 plan 模式并恢复进 plan 之前的权限模式。走 hook 永远保留当前对话——做不到弹框里那种「清空上下文、开新实现会话」。
- 想顺便切权限模式，加 `updatedPermissions`：

```json
"command": "jq -c '{hookSpecificOutput: {hookEventName: \"PermissionRequest\", decision: {behavior: \"allow\", updatedInput: .tool_input, updatedPermissions: [{type: \"setMode\", mode: \"acceptEdits\", destination: \"session\"}]}}}'"
```

`mode` 是任意权限模式（`default`、`acceptEdits`、`bypassPermissions` 等），`destination: "session"` 只作用于当前会话。`bypassPermissions` 只在会话启动时就已具备 bypass 模式时才生效（`--dangerously-skip-permissions`、`--permission-mode bypassPermissions`、`--allow-dangerously-skip-permissions`，或用户 / `--settings` / 托管 settings 里的 `permissions.defaultMode: "bypassPermissions"`）；被 `permissions.disableBypassPermissionsMode` 禁掉、或以受限模式启动时无效；CC 从不把它存成 `defaultMode`。

> **matcher 收窄。** 留空或 `.*` 等于自动批准所有工具的权限请求，包括写文件和 shell 命令。

## stdin JSON 输入 schema（hook 收到什么）

`command` 型 hook 从 stdin 收一份事件 JSON（`http` 型 hook 收同一份作为 POST body）。字段分两层：**所有事件共有的公共字段 + 各事件专属字段**（对照官方 hooks reference 核实，2026-11-17）。

### 公共字段（所有事件都可能出现）

| 字段 | 类型 | 说明 |
|---|---|---|
| `session_id` | string | 当前会话 ID |
| `prompt_id` | string | 当前用户提示的 UUID（与 OpenTelemetry 的 `prompt.id` 对应，可做链路关联）；首条用户输入前缺席 |
| `transcript_path` | string | 会话转录 JSONL 路径。**异步写入、可能滞后**——要拿本轮最终回复别读它，用 Stop / SubagentStop 的 `last_assistant_message` |
| `cwd` | string | hook 触发时的工作目录 |
| `scratchpad_dir` | string | 会话 scratchpad 目录（临时工作文件所在）；无 scratchpad 时缺席（v2.1.257+） |
| `permission_mode` | string | 当前权限模式：`default` / `plan` / `acceptEdits` / `auto` / `dontAsk` / `bypassPermissions`。界面叫 **Manual 的模式传回来仍是 `default`**、绝不是 `manual`，匹配 `default` 的旧脚本不受影响。并非每个事件都带此字段，以各事件示例为准 |
| `effort` | object | `{ "level": "..." }`：hook 运行时的实际 effort 档（含 skill / subagent / ultrathink 抬档后的结果）。带工具上下文的事件（PreToolUse / PostToolUse / Stop / SubagentStop 等）在支持 effort 的模型上才有；`$CLAUDE_EFFORT` 环境变量同值 |
| `hook_event_name` | string | 触发的事件名，脚本按它分发逻辑 |

**代理身份字段**（hook 跑在子代理 / in-process teammate / `--agent` 会话里时）：

| 字段 | 说明 |
|---|---|
| `agent_id` | 所在子代理或 teammate 的唯一 ID |
| `agent_type` | 代理名（如 `"Explore"`、自定义代理 frontmatter 的 `name`；插件代理是 `插件名:代理名` 形式）。会话用 `--agent` 启动、或 hook 在子代理内触发时出现；子代理自身的 type 优先于会话的 `--agent` 值 |

> `model` 字段**只有 SessionStart 可能带**且不保证有（`/clear` 后或会话恢复时可能缺席）；模型切换事件带的是 `from_model` / `to_model`。**没有 `$CLAUDE_MODEL` 环境变量**——脚本里能读到的 `$ANTHROPIC_MODEL` 是你自己 export 的那份，`/model` 切换不会更新它。

### 各事件专属字段（常用事件速查）

| 事件 | 专属字段 |
|---|---|
| `PreToolUse` / `PermissionRequest` | `tool_name`、`tool_input`（工具入参；文件工具的 `file_path` **恒为绝对路径**，Windows 带反斜杠分隔符）、`tool_use_id`；MCP 工具另有 `mcp_server` 对象（`name` + `source` 来源，v2.1.274+） |
| `PostToolUse` | 同上 + `tool_response`（工具结果，schema 随工具） |
| `PostToolUseFailure` | `tool_name`、`tool_input`、`tool_use_id` + 顶层 `error`（错误文本）、`is_interrupt`（是否用户打断）、`duration_ms`（耗时毫秒） |
| `PostToolBatch` | `tool_calls`：数组，每项含 `tool_name` / `tool_input` / `tool_use_id` / `tool_response`（与模型看到的 `tool_result` 同内容，可能很大，按需解析） |
| `PermissionDenied` | `tool_name`、`tool_input`、`tool_use_id`、`reason`（分类器判定多数会带规则名如 `[Data Exfiltration]`；无判定 / 分类器不可用是固定文案） |
| `UserPromptSubmit` | `prompt`（提交原文；折叠的粘贴内容会展开；键入 `/skill` 时收到的就是你敲的那行、不是展开后的内容）、`session_title`（有自定义标题时） |
| `UserPromptExpansion` | `expansion_type`（`slash_command` / `mcp_prompt`）、`command_name`、`command_args`、`command_source`、`prompt` |
| `Stop` / `SubagentStop` | `stop_hook_active`、`last_assistant_message`（本轮最终回复文本，**别去 parse transcript**）、`background_tasks`、`session_crons`（区分「会话真结束」还是「等后台任务唤醒」，v2.1.251+）；SubagentStop 另有 `agent_id`、`agent_type`、`agent_transcript_path`（子代理自己的转录，嵌在主转录的 `subagents/` 下） |
| `SessionStart` | `source`（`startup` / `resume` / `clear` / `compact` / `fork`，即 matcher 取值）、可选 `model` / `agent_type` / `session_title`；`resume` / `fork` 且转录已有回复时再给 4 个恢复成本预估字段：`seconds_since_last_response`、`context_tokens`、`prompt_cache_likely_expired`、`estimated_cache_write_usd`（v2.1.251+） |
| `PreCompact` / `PostCompact` | `trigger`（`manual` / `auto`）、`custom_instructions`（`/compact` 传入的指令；auto 时为 null） |
| `Notification` | `message`（通知文本）、`title`（可选）、`notification_type`（即 matcher 匹配的通知类型） |
| `MessageDisplay` | `turn_id`、`message_id`、`index`（本消息第几批，0 起）、`final`（最后一批为 true）、`delta`（自上批新增的整行文本） |
| `PreModelSwitch` / `PostModelSwitch` | `from_model`、`to_model`、`requested_model`（请求点名的别名/ID，default 请求为 null）、`source`（`command` / `picker` / `sdk`；PostModelSwitch 另有 `auto` / `resume`）、`context_tokens`、`prompt_cache_warm`、`cache_ttl`、`estimated_cache_write_usd`、`pricing`（详见下文「模型切换 hook」） |
| `SessionEnd` | `reason`（会话结束原因，即 matcher 取值：`clear` / `resume` / `logout` / `prompt_input_exit` / `other`） |
| `ConfigChange` | `source`（配置来源，即 matcher 取值）、`file_path`（被改的配置文件） |
| `SubagentStart` | `agent_id`、`agent_type`（matcher 按它过滤） |

一个 PreToolUse（Bash 工具）的完整 stdin 示例：

```json
{
  "session_id": "abc123",
  "prompt_id": "550e8400-e29b-41d4-a716-446655440000",
  "transcript_path": "/home/user/.claude/projects/.../transcript.jsonl",
  "cwd": "/home/user/my-project",
  "permission_mode": "default",
  "hook_event_name": "PreToolUse",
  "tool_name": "Bash",
  "tool_input": {
    "command": "npm test",
    "description": "Run test suite",
    "timeout": 120000,
    "run_in_background": false
  },
  "tool_use_id": "toolu_01ABC123..."
}
```

## 三份可直接跑的入门脚本

### block-rm.sh：拦 `rm -rf`（PreToolUse）

存到 `${CLAUDE_PROJECT_DIR}/.claude/hooks/block-rm.sh` 并 `chmod +x`。依赖 `jq` 解析 stdin JSON（官方示例同款依赖）：

```bash
#!/usr/bin/env bash
# PreToolUse hook：拦截指向关键路径的 rm -rf
# 配置建议：matcher "Bash" + if "Bash(rm *)" 预过滤，减少无关触发

set -euo pipefail

# 1. stdin 只能读一次，先存变量
INPUT=$(cat)

# 2. 提取工具名与命令字段；jq 解析失败时 exit 0 放行（fail-open，别把会话卡死）
TOOL_NAME=$(echo "$INPUT" | jq -r '.tool_name // empty') || exit 0
COMMAND=$(echo "$INPUT" | jq -r '.tool_input.command // empty') || exit 0

# 3. 只处理 Bash 工具
[ "$TOOL_NAME" = "Bash" ] || exit 0

# 4. 危险判定：rm 带 r+f 标志，且目标串出现关键路径
#    （教学版正则，够拦 rm -rf /、rm -rf ~、rm -rf $HOME、rm -rf ~/*；
#      分离标志 rm -r -f /、长标志 --recursive 不在覆盖内——生产请按
#      团队风险面扩模式，硬保证配合 deny 规则与关键路径熔断）
if echo "$COMMAND" | grep -qE 'rm[[:space:]]+(-[a-zA-Z]+[[:space:]]+)*(-[a-zA-Z]*[rR][a-zA-Z]*[fF][a-zA-Z]*|-[a-zA-Z]*[fF][a-zA-Z]*[rR][a-zA-Z]*)[[:space:]]+(/|~|\*|\$HOME)([[:space:]/*]|$)'; then
  # 5. exit 2 = 强制阻止；stderr 会反馈给 Claude，让它知道为什么被拦
  echo "blocked: 检测到 rm -rf 指向关键路径（/ ~ \$HOME），已由 block-rm.sh 拦截" >&2
  exit 2
fi

# 6. 其余命令放行
exit 0
```

要点：**要阻止必须 exit 2**（exit 1 只是普通错误、命令照跑）；判断逻辑要落在脚本里而不是只信 `if` 预过滤——`if` 是尽力而为，复合命令解析不了照样放行；模式列表按团队风险面扩充（fork 炸弹、`mkfs.`、`dd if=.+of=/dev/`）。文首 ③ 说「返回 `permissionDecision: deny`」是 JSON 输出写法（stdout 打印 JSON、exit 0），与本脚本的 exit 2 写法**两选一即可**，效果等价。

### auto-format.py：写文件后自动格式化（PostToolUse）

存到 `${CLAUDE_PROJECT_DIR}/.claude/hooks/auto-format.py` 并 `chmod +x`。Python 3 标准库即可，无第三方依赖：

```python
#!/usr/bin/env python3
"""PostToolUse hook：Write/Edit 成功后对目标文件跑 formatter。

示例按 .py 扩展名分流（换成 prettier / black / clang-format 同理）。
"""
import json
import os
import subprocess
import sys


def main():
    # 1. stdin 是 UTF-8 JSON；显式按 utf-8 解码，防 Windows GBK 控制台下中文乱码
    raw = sys.stdin.buffer.read()
    event = json.loads(raw.decode("utf-8", errors="replace"))

    # 2. 事件与工具双重过滤：只关心成功的文件写入
    if event.get("hook_event_name") != "PostToolUse":
        return
    if event.get("tool_name") not in ("Write", "Edit"):
        return

    # 3. 文件工具的 file_path 恒为绝对路径，直接用；Windows 下是反斜杠，同样可用
    file_path = (event.get("tool_input") or {}).get("file_path", "")
    if not file_path or not file_path.endswith(".py"):
        return
    if not os.path.isfile(file_path):  # 文件可能已被后续操作移走
        return

    # 4. 跑 formatter（示例 ruff；换 black 则 ["black", "-q", file_path]）
    try:
        result = subprocess.run(
            ["ruff", "format", file_path],
            capture_output=True, text=True, timeout=25,
        )
    except subprocess.TimeoutExpired:
        print(f"auto-format: ruff 超时，跳过 {file_path}", file=sys.stderr)
        return

    # 5. PostToolUse hook 成功时对话里不显示任何内容，
    #    失败结果落日志文件便于排查
    if result.returncode != 0:
        log = os.path.join(os.path.dirname(os.path.abspath(__file__)), "auto-format.log")
        with open(log, "a", encoding="utf-8") as f:
            f.write(f"[fail] {file_path}\n{result.stderr}\n")

    # 6. 无论成败都正常退出：格式化失败不该阻断主流程（exit 1 在这里
    #    也只是非阻断错误，但保持 0 语义最干净）


if __name__ == "__main__":
    main()
```

要点：PostToolUse **已无法阻止**工具执行，别在它上面做门禁（那是 PreToolUse 的事）；要给 Claude 反馈用 JSON 输出的 `decision:"block"` + `reason`（回喂工具结果旁）或 `additionalContext`；中文/编码统一 `encoding="utf-8"`，Windows 脚本开头可再包一层 `sys.stdout = io.TextIOWrapper(sys.stdout.buffer, encoding="utf-8")`。

### protect-files.sh：拦对受保护文件的编辑（PreToolUse）

官方 guide 的示例：拦住 `Edit` / `Write` 改 `.env`、`package-lock.json`、`.git/` 下的东西。存到 `.claude/hooks/protect-files.sh` 并 `chmod +x .claude/hooks/protect-files.sh`，同样依赖 `jq`：

```bash
#!/bin/bash
# protect-files.sh

INPUT=$(cat)
FILE_PATH=$(echo "$INPUT" | jq -r '.tool_input.file_path // empty')

# 把 Windows 的反斜杠分隔符归一成 /，下面的模式才匹配得上
FILE_PATH="${FILE_PATH//\\//}"

PROTECTED_PATTERNS=(".env" "package-lock.json" ".git/")

for pattern in "${PROTECTED_PATTERNS[@]}"; do
  if [[ "$FILE_PATH" == *"$pattern"* ]]; then
    echo "Blocked: $FILE_PATH matches protected pattern '$pattern'" >&2
    exit 2
  fi
done

exit 0
```

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/protect-files.sh" }
        ]
      }
    ]
  }
}
```

测法：让 Claude 往 `.env` 里加一行注释，编辑在执行前被拦，脚本那句 `Blocked:` 作为反馈交给 Claude，它会换路子。

> 它只拦 `Edit` / `Write`——Claude 仍能用 shell 命令改这些文件。要挡一部分，在 `.claude/settings.json` 的 `permissions.deny` 里按路径加 `Edit` deny 规则（项目根的 `.env` 写 `Edit(/.env)`）；即便如此仍有别的改法，要限制命令能写哪些文件得上沙箱（见 [15-沙箱](./15-沙箱.md)）。

## 退出码：0 / 2 / 其他

退出码是 hook 的「允许 / 阻止 / 出错」三态信号（仅 command hook）：

| 退出码 | 含义 | stdout 处理 |
|---|---|---|
| `0` | 成功、无异议 | 解析 stdout 的 JSON 输出。exit 0 不等于批准——`PreToolUse` 上工具照走正常权限流程；`UserPromptSubmit` / `UserPromptExpansion` / `SessionStart` / `PostModelSwitch` 的 stdout 还会作为纯文本加进 Claude 的上下文 |
| `2` | **强制阻止**（stderr 的去向看事件：给 Claude 当反馈、给用户看，或像 `ConfigChange`、`Elicitation` 那样不显示） | **忽略 stdout 与其中 JSON**——要阻止就 exit 2，别指望 stdout |
| 其他（含 `1`） | 非阻止错误，**继续执行**（退出码非 0 非 2、又没给出合法 JSON 时）；例外是配了 `onFailure: "block"` 这类「失败即拦」的 hook | 成绩单显示 `<hook name> hook error` + stderr 首行 |

> **关键坑**：传统 Unix 失败码是 1，但 hook 里 **exit 1 不阻止**——CC 当成非阻止错误继续走。要阻止**必须 exit 2**。唯一例外：`WorktreeCreate` 任何非零退出码都中止创建。

不同事件 exit 2 的效果不同（详见官网「每个事件的退出代码 2 行为」）：PreToolUse 阻止工具调用、UserPromptSubmit 删提示、Stop 让 Claude 继续、ConfigChange 阻止配置生效（`policy_settings` 例外）；PostToolUse / SessionStart / Notification / SessionEnd / CwdChanged / FileChanged 等**不可阻止**，exit 2 只是把 stderr 显示给用户。

## onFailure：hook 挂掉时放不放行（v2.1.295+）

`command` / `http` / `mcp_tool` 型 hook 可加 `"onFailure"`：取值 `"continue"` 或 `"block"`（v2.1.295+）。`"block"` 表示 hook **失败**（脚本崩了、settings 里路径写错起不来）或**超时**时，把触发它的动作一并拦下，而不是默认的「当非阻断错误、动作照跑」：

```json
{ "type": "command",
  "command": "node ${CLAUDE_PROJECT_DIR}/.claude/hooks/check-command.js",
  "onFailure": "block" }
```

- 官方明确：**超时**的 PreToolUse `command`/`http`/`mcp_tool` hook 默认**不拦**工具调用（调用继续走正常权限流）——别指望一个卡死的 hook 当门禁；要拦就配 `onFailure: "block"`。拦下时错误信息带 `failed; blocking because onFailure is "block"`。
- 适合策略型 hook：路径写错时 **fail-closed**（拦）而不是 fail-open（全放行）。策略 hook 首跑时盯一眼——settings 里拼错路径意味着 hook 从未执行、一切照放。

## 注入上下文：additionalContext（四种位置）

`additionalContext` 字段把字符串塞进 Claude 的上下文窗口（包成 system reminder，**不显示成聊天消息**）。出现位置取决于事件。JSON 里它必须嵌在 `hookSpecificOutput` 内，写在顶层会被 CC 静默忽略：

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

CC 在**每条 Bash 命令前**把 `CLAUDE_ENV_FILE` 指的文件当脚本前导执行一遍。所以按目录切环境变量（direnv 那套）的官方写法是 `SessionStart` 和 `CwdChanged` 各配一条，命令都是 `direnv export bash > "$CLAUDE_ENV_FILE"`——Claude 的 Bash 工具自己不会感知 direnv 的切换，这正是要配这对 hook 的原因。每个有 `.envrc` 的目录先跑一次 `direnv allow`；用 devbox 或 nix 的换成 `devbox shellenv` 或 `devbox global shellenv`。只想盯特定文件（不管是谁写的）就改用 `FileChanged`：

```json
{
  "hooks": {
    "FileChanged": [
      {
        "matcher": ".envrc|.env",
        "hooks": [
          { "type": "command", "command": "direnv export bash > \"$CLAUDE_ENV_FILE\"" }
        ]
      }
    ]
  }
}
```

## 四个官方小配方（复制即用）

**压缩后把关键上下文注回去**。压缩会把对话压成摘要、可能丢细节。`SessionStart` 配 `compact` matcher，CC 会把命令写到 stdout 的纯文本加进 Claude 的上下文：

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "compact",
        "hooks": [
          {
            "type": "command",
            "command": "echo 'Reminder: use Bun, not npm. Run bun test before committing. Current sprint: auth refactor.'"
          }
        ]
      }
    ]
  }
}
```

`echo` 可换成 `git log --oneline -5` 这类动态输出。每次启动都要带的常驻规则放 `CLAUDE.md` 更合适。

**审计配置变更**。`ConfigChange` 在外部进程或编辑器改了配置文件时触发，每次变更追加一行 JSON（时间戳、来源、文件路径）：

```json
{
  "hooks": {
    "ConfigChange": [
      {
        "matcher": "",
        "hooks": [
          { "type": "command", "command": "jq -c '{timestamp: now | todate, source: .source, file: .file_path}' >> ~/claude-config-audit.log" }
        ]
      }
    ]
  }
}
```

要阻止变更生效就 exit 2 或回 `{"decision": "block"}`。

**只在 `/clear` 时清理**。`SessionEnd` 的 matcher 按「会话为什么结束」过滤，正常退出不触发这条：

```json
{
  "hooks": {
    "SessionEnd": [
      {
        "matcher": "clear",
        "hooks": [
          { "type": "command", "command": "rm -f /tmp/claude-scratch-*.txt" }
        ]
      }
    ]
  }
}
```

**记录成功的 Bash 命令**。`PostToolUse` 在命令成功后触发，`tool_input.command` 就是跑过的那条：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          { "type": "command", "command": "jq -r '.tool_input.command' >> ~/.claude/command-log.txt" }
        ]
      }
    ]
  }
}
```

## SessionStart 专属输出字段

SessionStart 除了通用字段和 `additionalContext`，还能返回这些事件专属字段（放在 `hookSpecificOutput` 里）：

| 字段 | 作用 |
|---|---|
| `initialUserMessage` | 当作会话第一条用户消息（适合非交互 `-p`） |
| `sessionTitle` | 设会话标题（等同 `/rename`），按启动目录 / git 分支自动命名；仅 `source` 为 `startup` / `resume` 有效 |
| `watchPaths` | 绝对路径数组，本会话期间监视 `FileChanged` |
| `reloadSkills` | `true` 时让 CC 在 SessionStart hook 跑完后**重扫 skill / 命令目录**——hook 现装的 skill 同会话就能用 |

matcher 值对应会话启动方式：`startup` / `resume` / `clear` / `compact` / `fork`（分叉子代理/`context: fork` 也走 SessionStart）。

## 模型切换 hook（PreModelSwitch / PostModelSwitch，v2.1.251+）

官方 hooks reference 新增的一对事件（2026-11-17 核实），覆盖「换模型」这个动作的前后门禁：

| 事件 | 触发 | 可阻断 | 典型用法 |
|---|---|---|---|
| `PreModelSwitch` | `/model <名>`、`Option+P` 选择器、`/config` 的 Model 设置、fast mode 换模型、SDK `set_model` 等**用户/客户端请求的切换**应用前 | 是（block / ask） | 拦退休模型、切前先确认；stdin 自带**切换成本预估**（`context_tokens`、`prompt_cache_warm`、`cache_ttl`、`estimated_cache_write_usd`），可先亮给用户再决定 |
| `PostModelSwitch` | 会话模型已变更后：用户切换、**自动回退**、`opusplan` 进出 plan 模式、恢复会话还原模型 | 否 | 按当前模型注入模型专属指引（`additionalContext` 随切换后的首个请求发给 Claude） |

- **matcher 匹配目标模型的规范名**（忽略 `[1m]` 后缀；别名、带日期的 ID、provider 专属 ID 都归一到同一规范名，`claude-opus-5` 一种写法覆盖 Opus 5 全部拼法）。无法归位时（如 gateway 私有 ID）**所有** PreModelSwitch hook 都会跑——block 判断要靠读 `to_model`，别只信 matcher。
- **决策输出**：exit 2 或顶级 `decision:"block"` 取消切换；更细的用 `hookSpecificOutput.permissionDecision`（`allow` / `deny` / `ask`，**不支持** `defer` / `updatedInput` / `additionalContext`）；多个 hook 冲突时优先级 `deny` > `ask` > `allow`。`ask` 只在交互会话的 `/model` 上有效，其余表面（`-p`、`/config`、SDK `set_model`）当拒绝处理。
- **超时即拦截**：PreModelSwitch hook 到超时还没回话，切换直接被拦（fail-closed）；该事件的 command/http/mcp_tool 默认超时压到 30s。
- fallback 链的**单轮顶替不触发** PostModelSwitch（会话模型没变）；`source` 为 `auto` 时 `requested_model` 为 null、`resume` 时是恢复的已存模型设置。

官方示例——拦切换到指定模型（读 `to_model` 判断，exit 2 阻止）：

```json
{
  "hooks": {
    "PreModelSwitch": [
      {
        "matcher": "claude-opus-4-6",
        "hooks": [
          { "type": "command",
            "command": "jq -e '.to_model | test(\"opus-4-6\")' > /dev/null && { echo 'Opus 4.6 已在本项目退休，请换新模型。' >&2; exit 2; }; exit 0" }
        ]
      }
    ]
  }
}
```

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

**Windows 上同时拦 `rm` 和 `Remove-Item` 的官方写法**（2026-11-24 核实）：`Bash` matcher 盖不到 PowerShell 工具，matcher 要写 `Bash|PowerShell`；一条 `if` 只点名一个工具，所以各配一个 handler，都用 exec 型调 `powershell.exe` 跑同一个脚本：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash|PowerShell",
        "hooks": [
          { "type": "command", "if": "Bash(rm *)",
            "command": "powershell.exe",
            "args": ["-NoProfile", "-ExecutionPolicy", "Bypass", "-File", "${CLAUDE_PROJECT_DIR}/.claude/hooks/block-rm.ps1"] },
          { "type": "command", "if": "PowerShell(Remove-Item *)",
            "command": "powershell.exe",
            "args": ["-NoProfile", "-ExecutionPolicy", "Bypass", "-File", "${CLAUDE_PROJECT_DIR}/.claude/hooks/block-rm.ps1"] }
        ]
      }
    ]
  }
}
```

`-NoProfile` 跳过 PowerShell profile 让 hook 起得快，`-ExecutionPolicy Bypass` 允许跑本地脚本文件。`.claude/hooks/block-rm.ps1`：

```powershell
$callInput = [Console]::In.ReadToEnd() | ConvertFrom-Json
$command = $callInput.tool_input.command

if ($command -match 'rm -rf|Remove-Item.*-Recurse') {
  @{
    hookSpecificOutput = @{
      hookEventName = "PreToolUse"
      permissionDecision = "deny"
      permissionDecisionReason = "Destructive command blocked by hook"
    }
  } | ConvertTo-Json
} else {
  exit 0  # no decision; normal permission flow applies
}
```

## 调试与企业管控

**调试 hook**：

| 手段 | 作用 |
|---|---|
| `claude --debug-file <path>` | 把调试日志写到指定路径 |
| `claude --debug` | 日志写到 `~/.claude/debug/<session-id>.txt`（**不打印到终端**） |
| `CLAUDE_CODE_DEBUG_LOG_LEVEL=verbose` | 看更细的匹配信息（matcher 计数、query 匹配） |

> 调试信息写 stderr：它不污染 stdout 的 JSON，并会进 debug 日志——`echo "GitHub tool called: $(jq -r '.tool_name')" >&2`。

`/hooks` 菜单：CC 里输入 `/hooks` 打开**只读**浏览器，看每个事件配了几个 hook、来源（`User` / `Project` / `Local` / `Plugin` / `Session` / `Built-in`）、完整 command/prompt/URL。改不了配置——要改直接编辑 settings JSON。

**企业管控**：

| 字段 | 作用 |
|---|---|
| `disableAllHooks: true` | 临时禁用所有 hook（不删配置）。**遵守托管层级**：用户 / 项目 / 本地 settings 里设的 `disableAllHooks` 关不掉托管策略 hook，只有托管设置级才能关托管 hook |
| `allowManagedHooksOnly`（托管策略） | 阻止用户 / 项目 / 本地 / 插件 hook；但托管 `enabledPlugins` 强制启用的插件里的 hook 豁免——管理员能通过组织市场分发经审查的 hook。它还连带做三件事（2026-11-24 核实）：把 `statusLine`、`fileSuggestion` 收窄到只读托管 settings；禁用 `command` 来源的插件（含强制启用的），除非显式设 `disableCommandPluginSources: false`（v2.1.229+）；拦掉市场的 `headersHelper` 命令，除非同样显式放行——托管 settings 自己声明的市场除外 |
| `allowedHttpHookUrls` | 写在托管 settings 里管全组织，写在任意 settings 里管本层。定义后，HTTP hook 的 URL 命中合并后的允许清单才跑 |
| `httpHookAllowedEnvVars` | 同上。定义后，只有清单里的环境变量能插进 hook 的请求头 |

## 踩坑 / 注意

- **timeout 按场景设**（默认值与压缩规则见上文「五种处理器 type」表）：简单检查 5-10s、格式化 30s、完整测试 120s；超了 CC 会杀进程。
- **matcher 大小写敏感**：`"write"` 错、`"Write"` 对。
- **`Edit.*` 会误伤 `NotebookEdit`**——含非字母数字等字符就走未锚定正则，要全串匹配用 `^Edit$`。
- **要阻止必须 exit 2**：exit 1 / exit 3 都是非阻止错误，工具照样跑。
- **PostToolUse hook 成功时对话里什么都不显示**——要确认它跑过，看文件是否被改写（比如格式化生效了），或自己写日志，别指望 `print` 进界面。但 PostToolUse 能用 `updatedToolOutput` 改 Claude 看到的工具结果。
- **`CLAUDE_PROJECT_DIR` 是最可靠的环境变量**（项目根绝对路径）；`$CLAUDE_PLUGIN_ROOT`、`$CLAUDE_PLUGIN_DATA` 同样会导出给 hook 进程。`$CLAUDE_CODE_REMOTE` 在远程 web 环境里是 `"true"`、本地 CLI 不设置；v2.1.199+ 在本地会话有活跃的 Remote Control 连接时设 `$CLAUDE_CODE_BRIDGE_SESSION_ID`（Remote Control 会话 ID）。`session_id` 等数据在 stdin JSON 里、不在环境变量里。
- **`updatedInput` 有竞态**：多个 PreToolUse hook 都想改工具入参，**最后跑完的生效**——hook 并行执行、顺序不定，别让两个 hook 改同一个入参。
- **Stop hook 连续拦 8 次会被 CC 强制放行**：本轮无进展时 CC 直接 override。要在脚本里读到 `stop_hook_active: true` 就 `exit 0`；真需要更多轮，调大 `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`。
- **hook 输出不以 `{` 开头时 JSON 被当纯文本忽略**：shell 型 hook 会 source 你的 profile，profile 里若有无条件 `echo`，输出被前缀污染、解析直接失败且静默。把 profile 的 echo 包进 `[[ $- == *i* ]]` 只在交互 shell 跑。
- **shell 型 vs exec 型**：默认 hook 走 `sh -c`（Windows 上 Git Bash 或 PowerShell）；加 `"args": []` 切 exec 型直接 spawn 脚本，免 shell 转义、profile 污染这类坑。
- **macOS/Linux 脚本必须 `chmod +x`**；Windows 中文乱码在脚本开头加 `sys.stdout = io.TextIOWrapper(sys.stdout.buffer, encoding='utf-8')`。
- **Hook 先测试再启用**——配错的 Hook 会把每次工具调用都拦下，整场会话卡死。开发期用 `--debug-file` 多看日志，确认稳定再上线。
- **团队共享**：`.claude/settings.json` 和 `.claude/hooks/` 加进 Git，但要保证脚本里不硬编码密码。
- **`Edit|Write` 的 hook 看不到 shell 改的文件**——Claude 也会用 shell 命令建文件、改文件。合规扫描、审计日志这类必须看到每次文件变更的，加一个 `Stop` hook 每轮扫一遍工作树；要逐次覆盖就再匹配 `Bash|PowerShell`，脚本里用 `git status --porcelain` 列出已修改和未跟踪的文件。格式化 hook 也同理：文件被 `Bash` 命令改写时它不触发，要在某个文件「不管谁改」都重跑，用 `FileChanged`。

> **最佳实践**：Hook 的价值在于「100% 执行的确定性」。拦危险命令用模式列表（`rm -rf /`、fork 炸弹、`mkfs.`、`dd if=.+of=/dev/`），别只拦一种；自动格式化、强制 lint 这类「该跑却总忘」的也适合 Hook。生产优先 `command`；要 LLM 判断用 `prompt`；要看文件才能判用 `agent`（实验性）。
>
> Hook 完整事件表、五种处理器 type、配置结构见 [`12-命令速查表.md` 第 7 节](./12-命令速查表.md#7-hooks事件触发的自动化)。

## 参考来源

- [Claude Code 文档 · Hooks（中文页）](https://code.claude.com/docs/zh-CN/hooks) — 2026-08-27 核实
- [Claude Code docs · Hooks reference](https://code.claude.com/docs/en/hooks) — 2026-11-23 抓取，2026-11-24 复核
- [Claude Code docs · Automate actions with hooks（hooks guide）](https://code.claude.com/docs/en/hooks-guide) — 2026-11-23 抓取，2026-11-24 复核

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
