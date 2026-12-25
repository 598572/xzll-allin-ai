# Skills（可复用工作流）

> 把反复要 AI 做的「多步流程」写成 `SKILL.md`，AI 在合适时机自动调用，相当于给 AI 装「技能包」。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md) | 命令对比见 [04-Commands](./04-Commands.md)
>
> 对照 [code.claude.com/docs/en/skills](https://code.claude.com/docs/en/skills)（原 slash-commands 页已并入此页；自定义命令与 skill 同机制）核实，核实日期 **2026-08-27**。CC 版本以官方为准。
>
> **2026-11-24 复核**：对照 skills 页（2026-11-23 抓取）重核 frontmatter 全字段表、frontmatter 解析规则、命令名来源、名字合法字符、字符串替换全表、存放位置、同名解析、claude.ai 同步 skill、会话中改 skill 与删除 skill，并更新捆绑 skills 一节（`/doctor` 检查范围、`/claude-api` 子命令表、提交前自动跑 `verify`/`simplify`）。skills 页里「传参、支持文件、动态上下文注入、调用控制、子代理运行、skillOverrides、权限规则、描述预算、压缩重附加」几节的新版原文本轮没拿到，对应段落沿用 08-27 及 07-08 的核实口径；能被新原文印证的点标「已印证」，其余以官方为准。

**① 一句话**：把你反复要 AI 做的「多步流程」（比如「审查这次改动」「按公司模板写 commit message」）写成一个 `SKILL.md` 文件，AI 会在合适时机自动调用，你也可以 `/skill-name` 手动触发——相当于给 AI 装「技能包」。

**② 为什么需要**：CLAUDE.md 是「常驻知识」，越写越多反而稀释注意力。Skills 是「按需加载」的——只有用到时才进上下文，长篇参考材料几乎零成本。两者分工：**CLAUDE.md 写事实，Skill 写流程**。

什么时候该写一个 skill：同一段指令、检查清单或多步流程，你反复往对话里贴；或者 CLAUDE.md 里有一段已经从「事实」长成了「流程」。

**③ 第一次怎么用**：CC 自带一批 bundled skills（如 `/code-review`、`/loop`、`/debug`），直接 `/code-review` 就能体验。想自己造一个，照官方入门例走三步。

**1. 建目录。** 建的是目录，不是文件：

```bash
mkdir -p ~/.claude/skills/summarize-changes   # 个人级，所有项目可用
# 或 .claude/skills/summarize-changes          # 项目级，仅本项目
```

**2. 写 `SKILL.md`**，存到 `~/.claude/skills/summarize-changes/SKILL.md`。两部分：`---` 之间的 YAML frontmatter 告诉 Claude 何时用这个 skill；后面的 Markdown 是 skill 跑起来时 Claude 照做的指令。

```markdown
---
description: 检查当前未提交的改动并标出风险。用户问「我改了什么」、要 commit message 或要审 diff 时用。
---
## 当前改动
!`git diff HEAD`
## 指令
用两三条要点总结上面的改动，列出风险（缺错误处理、硬编码、要补的测试）。diff 为空就说没有未提交改动。
```

**3. 测试。** 进一个 git 项目，随便改一个文件，启动 `claude`。两种方式都该给出改动摘要和风险清单：

```text
我改了什么？
```

```text
/summarize-changes
```

`` !`git diff HEAD` `` 这一行是动态上下文注入：CC 先跑命令、把这一行替换成输出，Claude 看到的正文里已经内联了当前 diff——回答基于真实工作区，不是 Claude 从打开的文件里猜的。

## ④ Skill 放哪：位置决定谁能加载

| 位置 | 路径 | 加载范围 |
|---|---|---|
| 企业级 | 托管设置目录里的 `.claude/skills/<skill-name>/SKILL.md` | 组织部署到的所有机器上的所有用户 |
| 个人级 | `~/.claude/skills/<skill-name>/SKILL.md` | 本机所有项目；Cowork 和云端会话不加载 |
| 项目级 | `.claude/skills/<skill-name>/SKILL.md` | 本仓库的会话；提交后团队共享 |
| 嵌套 | `<子目录>/.claude/skills/<skill-name>/SKILL.md` | 在该子目录或更深处启动的会话；从上层启动的会话，在 Claude 动到那里的文件后可加载 |
| 额外目录 | `--add-dir` 传入目录下的 `.claude/skills/<skill-name>/SKILL.md` | 仅该会话 |
| 插件 | `<plugin>/skills/<skill-name>/SKILL.md` | 启用该插件的地方，命令名 `/plugin-name:skill-name` |
| claude.ai 账户 | 在 claude.ai 启用的 skills | Cowork 会话、云端会话、用该账户登录的终端会话 |

目录本身还有五条规则：

- **软链接可以。** 企业、个人、项目位置的 `<skill-name>` 可以是指向别处的软链接；多个位置指向同一目标，skill 只加载一次。插件 skill 处理方式不同。
- **`synced` 是保留名**，任何大小写都别用。`~/.claude/skills/synced/` 留给 claude.ai 下载的 skill；你写的同名 skill 在企业、个人、项目位置会被跳过。
- **`anthropic-skills` 也是保留名。** 插件之外，名字是 `anthropic-skills` 或以 `anthropic-skills:` 开头的 skill 目录、命令文件不加载。
- **名字里有非法字符就加载不了**（清单见下一节）。
- **skill 目录可以顺手当插件用。** 给个人或项目 skill 目录加 `.claude-plugin/plugin.json`，CC 可以把它当名为 `<name>@skills-dir` 的插件加载，带自己的 agents、hooks、MCP server。项目里要先接受工作区信任对话框，且管理员没封禁这类插件。

## ⑤ 命令名从哪来

先纠正一个旧口径：命令名不是「永远来自目录名」。个人级、项目级 skill 目录里写了 frontmatter `name`，`/` 菜单显示的、你敲的就是 `name`（除非别的命令已经占了这个名字）；目录名照样能调。

| skill 位置 | 命令名来源 | 例 |
|---|---|---|
| `~/.claude/skills/` 或 `.claude/skills/` 下的目录 | frontmatter `name`，或目录名 | `.claude/skills/deploy-staging/SKILL.md` → `/deploy-staging`；写 `name: deploy` → `/deploy` |
| 嵌套 `.claude/skills/`，目录名和别的 skill 撞了 | 相对工作目录的子目录路径 + skill 目录名 | `apps/web/.claude/skills/deploy/SKILL.md` → `/apps/web:deploy` |
| 额外目录里的 `.claude/skills/`，撞名 | 额外目录的文件夹名 + skill 目录名；两个额外目录文件夹名相同时，前缀带上父目录名。需 v2.1.309+ | `--add-dir ../cli` 下的 `verify` → `/cli:verify` |
| `.claude/commands/` 下的文件 | 不带扩展名的文件名 | `.claude/commands/deploy.md` → `/deploy` |
| `.claude/commands/` 子目录里的文件 | 相对 `commands/` 的子目录路径，`/` 换成 `:`，再接文件名 | `.claude/commands/frontend/component.md` → `/frontend:component` |
| 插件 `skills/` 子目录 | frontmatter `name` 或目录名，带插件命名空间 | `my-plugin/skills/review/SKILL.md` → `/my-plugin:review`；`name: fancy` → `/my-plugin:fancy` |
| 插件根 `SKILL.md` | frontmatter `name`，缺省回落到插件目录名 | `my-plugin/SKILL.md` + `name: review` → `/my-plugin:review` |
| claude.ai 同步的 skill | 账户上的名字，前缀 `anthropic-skills:` | `deploy` → `/anthropic-skills:deploy`；没别的命令占短名时 `/deploy` 也行 |

三条补充：

- **插件 skill 的裸名也能调。** `name: fancy` 得到 `/my-plugin:fancy`，裸 `/fancy` 同样能调，除非别的命令已占用。`name` 已带插件前缀时（`name: my-plugin:fancy`）v2.1.246+ 不会再叠一层；v2.1.216～v2.1.245 会叠成两层前缀。
- **非交互会话里 `help`、`feedback` 不保留。** 这两个名字不为终端专用内置命令保留，同名插件 skill 在非交互会话里保留裸命令。其它终端专用内置命令名（如 `/login`）仍然保留。
- **目录名用小写连字符**，避免空格和下划线。

### 名字里不能有什么

skill 或自定义命令从 `/` 菜单里消失了，先查名字。CC 拒绝含下列字符的命令名或 frontmatter `name`：

- 零宽空格或控制字符
- 私用区、未分配字符（如图标字体里的字形）
- 改变前后文字方向的字符
- 词间不是普通空格的空白：不换行空格、连续两个空格、开头或结尾的空格
- `<` 或 `>`

处理方式分三种：

| 出现在哪 | 后果 | 怎么办 |
|---|---|---|
| 目录名或 `.claude/commands/` 文件名 | 不加载 | 改名 |
| 插件 `skills/` 目录名或清单 `skills` 路径 | 照常加载，这些字符在命令名里变成连字符 | 不用改名，敲命令时用连字符 |
| frontmatter `name` | skill 加载，但 `/` 菜单不显示这个 `name`，敲了也不触发 | 改 `name:` 行 |

排查：从 shell 用 `claude --debug` 启动，在调试日志里搜 `[names]`；交互会话里有启动提示。改名或改 `name:` 后重启会话，除非文件在 CC 监听的目录里。

## ⑥ `SKILL.md` frontmatter 全字段

全部字段可选，只有 `description` 推荐写。`.claude/commands/` 里的命令文件支持同一套，除了 `name` 和 `paths`。

| 字段 | 类型 / 默认值 | 取值 | 何时用、怎么运转 |
|---|---|---|---|
| `name` | 字符串；默认取目录名 | 合法的命令名 | 决定 `/` 菜单显示、你敲的命令名；撞名时让位。细节见上一节 |
| `description` | 字符串；不写则取正文第一个非空行 | 自由文本；尖括号会显示成 `&lt;`、`&gt;` | **Claude 靠它判断何时自动加载**。核心场景写在最前：与 `when_to_use` 合计在 skill 列表里截断到 1536 字符 |
| `when_to_use` | 字符串 | 触发短语、示例请求 | 补充「何时调用」，在列表里追加到 `description` 后面，计入 1536 上限。字段名带下划线，是全表唯一的例外 |
| `argument-hint` | 字符串 | 如 `[issue-number]`、`[filename] [format]` | 自动补全时显示的参数提示 |
| `arguments` | 空格分隔字符串或 YAML 列表 | 名字按顺序对应位置参数 | 声明 `$name` 替换用的命名参数：`arguments: [issue, branch]` → `$issue` 是第一个、`$branch` 是第二个 |
| `disable-model-invocation` | 布尔；默认 `false` | `true` / `false` | `true` 禁止 Claude 自动加载，只能你 `/name` 手动触发。同时禁止被预载进子代理、禁止会话级定时任务拿它当 prompt 跑。有副作用的工作流用它 |
| `user-invocable` | 布尔；默认 `true` | `true` / `false` | `false` 时只许 Claude 调：`/` 菜单里隐藏，你敲 `/name` 也不跑。给不该直接调用的背景知识用 |
| `allowed-tools` | 空格或逗号分隔字符串，或 YAML 列表 | 工具规则 | 调用该 skill 的那一轮里，这些工具不问权限。你发下一条消息就清空。可配合 `${CLAUDE_SKILL_DIR}` 写成 `Bash(${CLAUDE_SKILL_DIR}/scripts/render.sh *)`，让自带脚本免确认 |
| `disallowed-tools` | 同上 | 工具规则 | skill 激活期间从可用工具池里移除，下一条消息后恢复。和 deny 规则一样：只要还有别的工具在，就移不走 `EndConversation`。适合不该碰某些工具的自主 skill，比如后台循环里的 `AskUserQuestion` |
| `model` | 字符串 | 同 `/model` 的取值（`opus`/`sonnet`/`haiku`/`fable` 等），或 `inherit` | 本轮剩余时间用这个模型，不写进设置；下一条 prompt 回到会话模型。被组织 `availableModels` 允许清单排除的值不生效；auto mode 下、以及 plan mode 分类器审命令时，auto mode 不支持的模型也不生效。配 `context: fork` 时设的是分叉子代理的模型 |
| `effort` | 字符串；不写则按 effort 解析顺序 | `low`、`medium`、`high`、`xhigh`、`max`（可用档位看模型） | 本轮剩余时间的 effort，覆盖会话档位，但覆盖不了 `CLAUDE_CODE_EFFORT_LEVEL` 环境变量。配 `context: fork` 时设的是分叉子代理的 effort |
| `context` | 字符串 | `fork` | 在分叉子代理的独立上下文里运行 |
| `agent` | 字符串 | 子代理类型（`Explore`/`Plan`/`general-purpose`/自定义） | `context: fork` 时用哪种子代理 |
| `background` | 布尔；默认 `true` | `true` / `false` | 仅配 `context: fork` 有效。`false`＝本轮等子代理结果再继续，而不是后台跑。需 v2.1.218+ |
| `hooks` | 映射；无默认 | hook 配置，支持 `once: true` | skill 被调用时注册，之后**会话剩余时间一直生效**；`once` 只跑一次后自卸载。格式与限制见 [07-Hooks](./07-Hooks.md) |
| `paths` | 逗号分隔字符串或 YAML 列表 | glob | 激发该 skill 的文件范围。相对 Claude 当前工作目录；主对话里 `cd` 到同一 Git worktree 的子目录后，仍相对主工作目录；只匹配它所相对的目录里面的文件。glob 格式同 memory 的路径规则 |
| `shell` | 字符串；默认 `bash` | `bash`、`powershell` | 内联 `` !`command` `` 和 ` ```! ` 代码块用什么跑。设 `powershell` 要 PowerShell 工具开着：Windows 没有 Git Bash 时默认开；有 Git Bash 的 claude.ai 和 Console 账户默认开；Bedrock、Google Cloud 的 Agent Platform、Microsoft Foundry 会话以及 macOS、Linux、WSL 上需 `CLAUDE_CODE_USE_POWERSHELL_TOOL=1`；设为 `0` 关掉 |
| `metadata` | YAML 映射 | 自由键值 | 给你自己的工具链读（entitlement、目录字段等），CC 不处理；值不是映射会被丢弃。别拿 `paths` 这类 frontmatter 字段名当键 |
| `license` | 字符串 | — | Agent Skills 标准字段；CC 收下不处理 |
| `compatibility` | 字符串，最长 500 字符 | — | Agent Skills 标准字段（环境要求）；CC 收下不处理 |

布尔字段除 `true`/`false` 外，还认 `yes`、`no`、`on`、`off`、`1`、`0`，大小写不限。

### frontmatter 解析规则（这一步最容易漏）

- **字段名必须和上表一模一样，连字符也算。** CC 不认识的字段直接忽略，不报错。
- **开头的 `---` 必须是文件第一行。** 否则整个文件（连 `---` 一起）被当成正文。
- **YAML 解析失败不等于加载失败。** skill 照样加载，但所有字段都没设——你会看到「skill 在，就是不自动触发、白名单不生效」。

最小骨架，一次设四个字段：

```yaml
---
name: my-skill
description: What this skill does
disable-model-invocation: true
allowed-tools: Read Grep
---

Your skill instructions here...
```

### 离开 CC，还能用哪些字段

CC 的 skill 遵循 Agent Skills 开放标准，并在标准之上加了调用控制、子代理执行、动态上下文注入等扩展。

| 分发路径 | 可用的 frontmatter 字段 |
|---|---|
| CC 各级 skill，含插件 skill | 上表全部字段 |
| claude.ai 上传、Skills API、用 `package_skill.py` 打包 | `name`、`description`、`license`、`compatibility`、`metadata`、`allowed-tools` |

后一条路径上，多写一个字段是硬错误，不是忽略：

```text
Unexpected key(s) in SKILL.md frontmatter: argument-hint. Allowed properties are: allowed-tools, compatibility, description, license, metadata, name
```

在 claude.ai 账户启用个人 skill（给 Cowork、云端会话、定时任务用）也要上传，同一套规则。CC 专有的正文特性（如动态上下文注入）在 claude.ai 聊天和 API 里不起作用。反过来，只写这六个标准字段的 frontmatter，放进 CC 不用改就能用。

## ⑦ 字符串替换全表

| 变量 | 含义 |
|---|---|
| `$ARGUMENTS` | 调用时传的全部参数。没有任何占位符接收参数时，CC 会把它们追加成 `ARGUMENTS: <value>` |
| `$ARGUMENTS[N]` | 按 0 起始下标取参数，`$ARGUMENTS[0]` 是第一个 |
| `$N` | `$ARGUMENTS[N]` 的简写：`$0` 第一个，`$1` 第二个 |
| `$name` | `arguments` 里声明的命名参数，按位置对应 |
| `${CLAUDE_SESSION_ID}` | 当前会话 ID，写日志、建会话专属文件、把 skill 输出和会话对上号 |
| `${CLAUDE_EFFORT}` | 当前 effort：`low`、`medium`、`high`、`xhigh`、`max`，可按它调整指令 |
| `${CLAUDE_SKILL_DIR}` | 放 `SKILL.md` 的目录。插件 skill 是插件内该 skill 的子目录，不是插件根。引用自带脚本用它，和当前工作目录无关 |
| `${CLAUDE_PROJECT_DIR}` | 项目根。和 hooks、MCP server 拿到的 `CLAUDE_PROJECT_DIR` 是同一个路径，引用项目内脚本用 |
| `${CLAUDE_PLUGIN_ROOT}` | 插件安装目录，仅插件 skill 里替换 |
| `${CLAUDE_PLUGIN_DATA}` | 插件持久数据目录，插件更新后仍在，仅插件 skill 里替换 |

六条替换规则：

1. **`${CLAUDE_SKILL_DIR}` 和 `${CLAUDE_PROJECT_DIR}` 在两处替换**：skill 的 Markdown 正文，以及 `allowed-tools` 里的 Bash 规则。插件 skill 的 `${CLAUDE_PLUGIN_ROOT}`、`${CLAUDE_PLUGIN_DATA}` 同理。两处用同一个变量，自带脚本就能免确认运行。
2. **下标参数按 shell 引号规则切分。** `/my-skill "hello world" second` → `$0` 是 `hello world`，`$1` 是 `second`。`$ARGUMENTS` 永远是原样整串。
3. **缺参的表现不一样。** 下标占位符没有对应参数（只传一个却写了 `$2`）→ 原样留在正文里；命名占位符没有对应参数 → 展开成空串。
4. **参数值里的 `$1`、`$ARGUMENTS` 按字面插入**，不再展开。正文写 `Summarize $0`，跑 `/summarize "$ARGUMENTS from yesterday"`，Claude 收到 `Summarize $ARGUMENTS from yesterday`。`${CLAUDE_*}` 变量不受影响，仍会在插入参数后替换。
5. **要输出字面 `$`，在前面加单个反斜杠**，如 `\$1.00`。`\\$1` 两个反斜杠不算转义，`$1` 照样展开。反斜杠挡不住 `${CLAUDE_*}` 变量的替换。
6. **`$ARGUMENTS` 是单个字符串**，不是 argv 数组。多参数要么用 `$N`/命名参数，要么让 Claude 自己拆。

两处同一个变量的写法（官方例）：

```yaml
---
name: render-chart
description: Render a chart from a CSV file
allowed-tools: Bash(${CLAUDE_SKILL_DIR}/scripts/render.sh *)
---

Run `${CLAUDE_SKILL_DIR}/scripts/render.sh <csv-file>` to render the chart.
```

装在 `~/.claude/skills/render-chart/` 时，两处 `${CLAUDE_SKILL_DIR}` 都展开成这个目录，`allowed-tools` 规则正好匹配正文让 Claude 跑的那条命令，脚本不弹权限。

按会话写日志：

```yaml
---
name: session-logger
description: Log activity for this session
---

Log the following to logs/${CLAUDE_SESSION_ID}.log:

$ARGUMENTS
```

## ⑧ 调用控制：谁能调这个 skill

> 「已印证」表示该结论能在 2026-11-23 的 skills 页 frontmatter 表里对上；「何时进上下文」一列沿用 07-08 核实口径。

两个 frontmatter 字段组合出可见 / 可调性：

| Frontmatter 设置 | 你能调吗 | Claude 能自动调吗 | 何时进上下文 | 适用场景 |
|---|---|---|---|---|
| （默认） | 是 | 是 | 描述始终在上下文，调用时加载完整 skill | 大多数 skill |
| `disable-model-invocation: true` | 是 | **否** | 描述不在上下文，你手动调时加载完整 skill | 有副作用的工作流（`/commit`、`/deploy`、`/send-slack-message`），由你掌控时机 |
| `user-invocable: false` | **否** | 是 | 描述始终在上下文，调用时加载完整 skill | 不能当命令用的背景知识 |

- `disable-model-invocation: true`（已印证）：同时禁止该 skill 被预载进子代理，也禁止**会话级**定时任务把它当 prompt 运行。
- `user-invocable: false`（已印证）：`/` 菜单里隐藏，你敲 `/name` 也不跑。它只管你能不能调，不管 Claude 能不能调；要彻底挡住程序调用用 `disable-model-invocation: true`。

**`skillOverrides`：在 settings 层控可见性，不动 SKILL.md。** 用于不想改文件的场景（共享仓库里检入的 skill、MCP server 提供的 skill）。

| 值 | 列给 Claude | 在 `/` 菜单 |
|---|---|---|
| `"on"`（默认） | 名称 + 描述 | 是 |
| `"name-only"` | 仅名称 | 是 |
| `"user-invocable-only"` | 隐藏 | 是 |
| `"off"` | 隐藏 | 隐藏 |

```json
"skillOverrides": {
  "deploy-staging": "name-only",
  "internal-experiment": "off"
}
```

- `/skills` 菜单帮你写它：高亮一个 skill 按 **Space** 循环切换状态，**Enter** 存到 `.claude/settings.local.json`。
- **v2.1.199 起**，`"off"` 也对 Remote Control 客户端和 Agent SDK 调用者隐藏该 skill。按全名调隐藏 skill 仍返回 skillOverrides 错误而非运行。
- `skillOverrides` 里**没有**的 skill 视为 `"on"`。**插件 skill 不受它影响**，通过 `/plugin` 管。
- 新原文印证的两处用法：`/doctor` 在 `disableBundledSkills` 打开时仍可打，要藏它得设 `skillOverrides` 的 `"doctor": "off"`（或环境变量 `DISABLE_DOCTOR_COMMAND`）；想保留 skill 但不让 Claude 自动调，又不想改文件，设 `"user-invocable-only"`。

**用权限规则控 Skill**（07-08 核实口径）：

| 权限规则 | 作用 |
|---|---|
| `Skill(commit)` | 精确匹配：允许 / 拒绝名为 `commit` 的 skill |
| `Skill(deploy *)` | 前缀匹配：允许 / 拒绝 `deploy` 开头带任意参数的 skill |
| `Skill(review-pr *)` | 同上，`review-pr` 前缀 |

默认 Claude 能调任何没设 `disable-model-invocation: true` 的 skill；用权限规则可进一步收紧，配合 `deny` 可整条挡。在 frontmatter 加 `disable-model-invocation: true` 是「从 Claude 上下文里彻底删掉该 skill」的最强手段。

## ⑨ 描述写法与预算

- **写具体触发场景。** 别只写「代码注释工具」，要写「当用户要求添加注释或文档化代码时，自动为指定函数添加清晰中文注释」。
- **核心场景放最前。** `description` 与 `when_to_use` 合计在 skill 列表里截断到 **1536 字符**（已印证）。
- **尖括号会被转义。** 描述里的尖括号显示成 `&lt;`、`&gt;`，别靠 `<xxx>` 传关键信息。
- **预算按模型上下文窗口的 1% 伸缩**：skill 多了，描述被缩短以适应字符预算；所有 skill 名称始终保留。
- **溢出时优先删调用最少的 skill 的描述**——你常用的 skill 保留完整文本。
- 跑 `/doctor` 看有多少描述被缩短 / 删除、哪些 skill 受影响。
- **v2.1.196 起**，`/context` 里 Skills 行报告的是应用预算后的列表大小（与模型实际接收一致）。
- **触发场景别重叠**。多个 skill 的 description 撞车会抢着激活，每个 skill 用独特的描述。

| 调预算的设置 / 环境变量 | 作用 |
|---|---|
| `skillListingBudgetFraction` | 总预算占比，如 `0.02 = 2%` |
| `SLASH_COMMAND_TOOL_CHAR_BUDGET` | 环境变量，固定字符数 |
| `skillListingMaxDescChars` | 单条描述上限（默认 1536） |

> 想给别的 skill 腾预算：在 `skillOverrides` 里把低优先级条目设成 `"name-only"`，让它只列名不占描述空间。

## ⑩ 渐进式披露：正文是每轮重复计费的成本

![图：Skill 渐进式披露三层——YAML 元数据常驻内存供模型预览，Markdown Body 激活时加载，scripts/templates 按需读取](../assets/skill-progressive-disclosure.png)

*图：渐进式披露三层阶梯——从常驻元数据到按需读取的脚本资产，越往下越省上下文。*

skill 一旦加载，正文就**跨轮留在上下文里**，每一行都是重复计费的 token。所以正文写「做什么」，别叙述「怎么」和「为什么」。先分清你要写哪一类内容：

| 类型 | 内容 | 运行方式 | 该配什么 |
|---|---|---|---|
| 参考型 | 约定、模式、风格指南、领域知识 | 内联，和当前对话上下文一起用 | 默认即可，让 Claude 判断何时用 |
| 任务型 | 部署、提交、代码生成的分步指令 | 你直接 `/skill-name` 调 | 加 `disable-model-invocation: true`；不想占主对话上下文再加 `context: fork` |

参考型例：

```yaml
---
name: api-conventions
description: API design patterns for this codebase
---

When writing API endpoints:
- Use RESTful naming conventions
- Return consistent error formats
- Include request validation
```

任务型例：

```yaml
---
name: deploy
description: Deploy the application to production
context: fork
disable-model-invocation: true
---

Deploy the application:
1. Run the test suite
2. Build the application
3. Push to the deployment target
```

`context: fork` 相关的四个字段：

| 字段 | 作用 |
|---|---|
| `context: fork` | 在分叉子代理的独立上下文里运行 |
| `agent` | 指定子代理类型 |
| `background` | 默认 `true` 后台跑；`false` 本轮等结果再继续 |
| `model`、`effort` | 配 fork 时设的是分叉子代理的模型、effort |

三层结构（08-27 口径）：YAML 元数据常驻内存（极小）→ Markdown 正文激活时加载 → `scripts/`、模板按需读取。单个 `SKILL.md` 建议少于 **500 行**（官方建议）；超了就拆 `scripts/` 和 `reference.md`。脚本输出用标准 JSON（`{ "success": true, "data": {...} }`），方便 Claude 解析。

**多 skill 堆叠。** 一条消息开头可以堆叠多个 skill：`/skill-a /skill-b do XYZ` 同时加载两个，尾部文本作为参数传给每一个，**最多串 6 个**（已印证）。v2.1.199 之前只加载第一个，把 `/skill-b do XYZ` 当字面参数传给它。

**自动压缩后重附加**（07-08 核实口径）：

- 自动压缩在 token 预算内**转发已调用的 skills**：总结后重新附加每个 skill 的最近一次调用，保留前 5000 token。
- 重附加的 skills 共享 25000 token 总预算；从最近调用的 skill 开始填，旧 skill 可能在压缩后被完全删除。
- 一个 skill 很大、或你之后又调了别的几个，压缩后**重新调它**才能恢复完整内容。

## ⑪ `disableSkillShellExecution`：禁掉动态 `!` 注入

- 在 settings 设 `"disableSkillShellExecution": true` 后，每条动态命令被替换成 `[shell command execution disabled by policy]` 而非执行（占位符机制已印证，占位文本为 07-08 核实口径）。
- **范围**：禁的是来自用户、项目、插件或其他目录源的 skills 与自定义命令。
- **不影响**：捆绑 skill 和托管 skill。
- **最常用场景**：托管设置（managed settings）里，用户无法覆盖它。
- Cowork 桌面会话对**所有**你提供的 skill 都做这个替换，不只是同步来的。

## ⑫ 捆绑 skills 清单（官方内置 skill）

> 对照 skills 页「Bundled skills」节与 commands 页（2026-11-23 抓取）。

捆绑 skill 是**基于提示**的：给 Claude 详细说明，让它用自己的工具编排工作。大多数内置命令则是直接执行固定逻辑。你打 `/` 加名字调用；Claude 会在相关时自动调用其中一部分。多数捆绑 skill 每个会话都可用，少数依赖特定功能：`/workflow-authoring` 只在启用动态工作流时可用。关掉它们用 `disableBundledSkills` 设置；命令参考里它们和内置命令列在一起，Purpose 列标 **Skill**。

| 捆绑 Skill | 作用 | 备注 |
|---|---|---|
| `/doctor` | 配置体检，先报发现、确认后才改 | 检查范围见下；别名 `/checkup` |
| `/code-review` | 审 diff 的正确性 bug；视模型和 effort 档位也覆盖清理机会 | `--fix` 应用、`--comment` 发 PR 评论、`ultra` 云端深审；别名 `/review`。三个 effort 档：low/medium 高置信少量、high→max 覆盖更广 |
| `/batch` | 大改拆成 5~30 个单元，各在隔离 worktree 起后台子代理、各开 PR 或汇报 | 需要 git 仓库或 `WorktreeCreate` hook；详见 [08-Subagent.md](./08-Subagent.md) |
| `/debug` | 开会话调试日志并读日志排错 | 默认从执行 `/debug` 那一刻开始抓 |
| `/loop` | 把一个 prompt 或 slash 命令按周期反复跑（如 `/loop 5m /foo`，默认 10m） | 周期任务、轮询状态；一次性任务别用；别名 `/proactive` |
| `/claude-api` | Claude API / Managed Agents 参考 | 代码 import `anthropic` 或 `@anthropic-ai/sdk` 时自动激活；子命令见下表 |
| `/simplify` | 只做清理并应用，不查 bug | 和 `verify` 一样可在提交前自动跑，见下 |
| `/run`、`/verify`、`/run-skill-generator` | 把 app 跑起来验证改动 | 机制见下 |

口径澄清：`/security-review` 在官网命令表里没有被标成 Skill，按内置命令看。命令表里标 Skill 的还有 `/dataviz`、`/design`、`/design-sync`、`/fewer-permission-prompts`、`/claude-in-chrome`、`/artifact-capabilities`、`/artifact-diagramming`；标 Workflow 的是 `/deep-research`。`/ultraplan` 本轮没核到原文，以 `/` 菜单为准。

**`/doctor` 查五块：**

| 范围 | 查什么 |
|---|---|
| 安装健康 | 重复或残留的安装、`PATH` 问题、解析不了的设置文件、发布渠道上有没有新版本 |
| 扩展 | 没用上的 skills、MCP server、插件，对比它们的上下文成本；慢 hook |
| `CLAUDE.md` 文件 | 本地文件和检入的重复；检入内容里 Claude 能从代码库推导出来的部分；剩下的常驻指导，Claude 会提议迁成 skill 和按需加载的嵌套 `CLAUDE.md` |
| 权限 | 提议把 auto mode 设为默认权限模式、预先批准你经常拒绝的只读命令 |
| 用量 | Pro、Max、Ultra、Team、Enterprise 计划上，按最近 7 天给出 `/usage` 建议的降用量改动。需 v2.1.305+；Remote Control 连接期间不做这一项 |

不开会话做只读安装诊断，在终端跑 `claude doctor`。审计指令文件而不是环境，用 `/doctor prompt-audit [path]`（v2.1.283+）：检查 `CLAUDE.md`、skills 和其它配置里过时或冲突的指令。

**`/run`、`/verify`、`/run-skill-generator` 怎么配合**（v2.1.145+，08-27 口径）：

- `/run` 和 `/verify` 免配置。按项目类型（CLI、server、TUI、浏览器驱动）和 README、`package.json`、`Makefile` 推断启动方式。要数据库、env 文件、图形会话、多步构建的项目，推断不可靠。
- `/run-skill-generator` 改为记录配方：从干净环境把 app 跑起来，记下安装命令、环境变量、启动脚本，存成 `.claude/skills/run-<name>/`。之后 `/run`、`/verify` 和仓库里任何 agent 都照配方走。每个项目跑一次，构建或启动流程变了再跑。
- `/verify` 也能自己记配方：没有已记录配方时，把跑通的做法写到仓库根的 `.claude/skills/verify/SKILL.md`（monorepo 写到被改的包目录）。根上这份会替换捆绑的 `/verify`。
- 已记录的文件只在某次运行被它带偏时才改（命令失败、漏步骤），可以放心提交。
- `/verify` 只能手动触发（旧版允许 Claude 自动跑；08-27 口径）。

**提交前自动跑 `verify` / `simplify`**（v2.1.286+）：会话启动时如果有一个叫 `verify` 或 `simplify` 的 skill，CC 的提交指令会让 Claude 在每次提交前跑它，改动只涉及文档或测试的除外。三个条件都要满足：

| 条件 | 要求 |
|---|---|
| 位置 | 从企业、个人、项目、额外目录加载，或是 `.claude/commands/` 里的同名文件。`/verify` 记在仓库根的配方算数；捆绑的 `/verify`、`/simplify`、插件 skill、claude.ai 账户的 skill 不算 |
| 可调用 | Claude 能调它。加了 `disable-model-invocation: true` 就拿不到这条指令 |
| Git 指令 | 没关 `includeGitInstructions`。关掉会连同其余内置提交、PR 指令一起移除 |

**`/claude-api` 子命令表**（`migrate` 和 `managed-agents-onboard` 早于 v2.1.221）：

| 子命令 | 做什么 | 最低版本 |
|---|---|---|
| `migrate` | 把现有 Claude API 代码升到新模型 | 早于 v2.1.221 |
| `upgrade` | 把 Anthropic SDK 升到新大版本，并改代码适配破坏性变更 | v2.1.236 |
| `api-version` | 按新 API 版本改代码，再切换请求的版本号 | v2.1.307 |
| `managed-agents-onboard` | 引导创建一个新的 Managed Agent | 早于 v2.1.221 |
| `managed-agents-onboard <url>` | 按页面描述构建 Managed Agent | v2.1.290 |
| `managed-agents-onboard <quickstart-name>` | 构建 Console 的某个 quickstart 模板，如 `deep-researcher`；名字不对会列出合法名 | v2.1.290 |
| `managed-agents-secure [<agent-id>]` | 读某个 Managed Agent 的设置，报告和安全部署指南哪里一致、哪里不一致。需要 `ant` CLI | v2.1.304 |
| `prompt-audit` | 标出 prompt、skill、工具描述里为旧模型写的指令，以 diff 形式给修复 | v2.1.221 |
| `cost-optimize` | 剖析 Claude API 花费在哪，逐项给省钱方案（prompt caching、裁剪 token、batch、effort、模型选择） | v2.1.247 |
| `latency-optimize` | 找出 API 代码耗时在哪，给降等待的改动 | v2.1.319 |
| `build-eval` | 给 Claude 驱动的应用建评测集 | v2.1.259 |
| `hillclimb` | 基于已有评测集迭代改进应用 | v2.1.259 |
| `preserved-thinking-migration` | 找出让 preserved thinking 块失效的改动，量出各丢多少推理，逐项修复并复测 | v2.1.282 |

用法：在 CC 提示符里打 `/claude-api migrate` 这样的「名字 + 子命令」。

## ⑬ 同名怎么解

谁来源更「近」，谁跑 `/name`。

| 同名出现在 | 哪个跑 |
|---|---|
| 企业、个人、项目三者中的两者 | 企业压个人，个人压项目。`~/.claude/skills/` 和项目里都有 `deploy` → `/deploy` 跑个人的 |
| 上述位置 vs 捆绑 skill | 你的 skill 替换捆绑命令，但不替换别名。项目里的 `code-review` 占住 `/code-review`，捆绑别名 `/review` 永远不跑你的 |
| 上述位置 vs 内置命令 | **本地终端会话里**，你的 skill 替换内置命令，但不替换别名。项目里的 `usage` 占住 `/usage`，内置别名 `/cost` 仍跑内置命令 |
| skill vs `.claude/commands/` 里的文件 | skill |
| 项目根的 skill vs 嵌套的 skill | 都加载，见下节 |
| 企业 / 个人 / 项目的 skill vs 额外目录里的 skill | 前者；额外目录的那个用带前缀的名字 |
| 两个额外目录 | 先加进来的目录（按 `--add-dir`、`/add-dir` 的顺序）；另一个用带前缀的名字 |
| 插件 skill vs 上面任何位置 | 都加载，插件 skill 有命名空间 `/plugin-name:skill-name` |
| 上面任何一种 vs claude.ai 同步 skill 的短名 | 另一方胜；同步 skill 只以全名出现和运行 |

## ⑭ monorepo、worktree、额外目录里的 skill

**monorepo 与子目录：**

- 项目 skill 从启动目录和往上到仓库根的每一级 `.claude/skills/` 加载。在 `packages/frontend/` 启动，根上定义的 skill 照样有。
- `/cd` 迁会话时，v2.1.246+ 会把新目录的项目 skills 加进来。
- 启动目录下方的 `.claude/skills/` **启动时不加载**。Claude 第一次读或改那个子目录里的文件时才加载，之后整个会话可用；在那之前 `/` 菜单里没有，也没法按名字调。想提前加载，用 `/add-dir` 加那个子目录（v2.1.257+）。
- 嵌套 skill 和别的 skill 目录名相同：两个都可用。根上有 `deploy`，`apps/web/.claude/skills/` 里也有——打 `/deploy` 跑根上的；CC 也会把带目录限定名的变体列给 Claude，并指示它选文件所在目录的那个，所以在 `apps/web/` 里干活时嵌套的那个照样生效。打 `/apps/web:deploy` 单独跑嵌套的。
- **git worktree**：用 `--worktree` 或 `git worktree add` 建的 worktree 里，往上只搜到 worktree 根。v2.1.277+ 在 worktree 检出根上没有 `.claude/skills` 时，改为加载主检出的项目 skill。

**额外目录（`--add-dir`、`/add-dir`）：**

- 会加载该目录的 `.claude/skills/`、`.claude/commands/`、`.claude/agents/`。Agent SDK 的 `additionalDirectories`（TypeScript）、`add_dirs`（Python）同理，因为 SDK 把它们当 `--add-dir` 传。`permissions.additionalDirectories` 只给文件访问，这些都不加载。
- CC 监听启动时用 `--add-dir` 传入目录的 `.claude/skills/`；**不监听**该目录的 `.claude/commands/` 和 `.claude/agents/`，改了要重启。
- 这些加载依赖 `project` 设置源（默认开）。`strictPluginOnlyCustomization` 策略、bare mode、`--safe-mode` 都会收紧。
- 额外目录的 skill 和企业、个人、项目 skill 撞名时带前缀：`/<prefix>:<skill-name>`。`--add-dir ../cli` 且两边都有 `verify` → `/verify` 跑项目的，`/cli:verify` 跑 `../cli` 的。

## ⑮ claude.ai 同步的 skill

适用范围：你用 Cowork 或云端会话，或在终端用 claude.ai 账户登录 CC。这类 skill 是 CC 从你的账户**下载**的，不是你手写的文件，所以规则不同。

**哪些会话加载什么：**

- Cowork 会话和云端会话（含云端定时任务）**不读**本机的 `~/.claude/skills/`，只加载 claude.ai 账户启用的 skill，在会话开始时同步。只存在本机个人目录的 skill 被云端定时任务调用时会报 not found，因为每次运行都是全新的云端会话。
- 桌面定时任务在本机跑，会加载 `~/.claude/skills/`。
- 终端会话（v2.1.273+）：用 claude.ai 账户登录时自动同步。会话启动时后台下载到 `~/.claude/skills/synced/`，之后定期检查 claude.ai 上的变化，增删改即时生效、不用重启。

**检查频率：**

| 会话状态 | 检查间隔 |
|---|---|
| 你或 Claude 在干活 | 约每 10 分钟 |
| 空闲 | 约每 40 分钟；你再次输入时，若距上次检查超过 10 分钟，几分钟内补查 |

**同步不拖慢启动。** 只有真正调用某个 skill 时才等它下载完。所以短的非交互运行可能在刚加的 skill 下载完之前就结束，留给后面的会话下载。设 `CLAUDE_CODE_SYNC_SKILLS` 为 `1`，非交互运行会先下载、等列表就绪再回答。v2.1.273 之前，终端会话只在带这个变量的 `-p` 运行里下载。

**不同步的会话：**

- 不是用 `/login` 存下的登录态：API key 认证，或由 `ANTHROPIC_AUTH_TOKEN`、`CLAUDE_CODE_OAUTH_TOKEN`、`apiKeyHelper` 脚本提供凭据
- 不拉 feature flag：Bedrock 上，或设了 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`
- bare mode，或用 `--safe-mode` 启动
- 组织托管设置把 skill 锁定到插件来源，或 `--setting-sources` 列表里没有 `user`

会话中途用 `/login` 登录，要重启 CC 才开始同步。

**五条边界：**

- **只下载，不上传。** 你改了 `~/.claude/skills/synced/` 下的文件，不会存回 claude.ai，下次同步还可能被覆盖或删掉。要改就去 claude.ai 上改。
- **离线也能用。** 之前同步过的留在磁盘上，之后同一账户登录的会话连不上 claude.ai 也照常加载。
- **去哪看**：`/skills` 菜单把它们列在 `claude.ai sync` 下；`/` 命令菜单也标了来自 claude.ai。
- **有的总是同步**，如 Anthropic 的 `pdf`、`xlsx`；其余在 claude.ai 的 skills 设置里开关。
- **整台机器停同步**：用户设置里 `syncClaudeAiSkills` 设 `false`。下次启动时把已同步的移到 `~/.claude/skills/.trash/`，不再加载。组织可以在 claude.ai 上整体关掉 Skills，或在托管设置里设同一个键。

**短名与全名：**

- 同步 skill 可以用短名 `/<name>`，也可以用全名 `/anthropic-skills:<name>`。短名被别的命令占用时，短名跑别的命令，同步 skill 只跑全名（v2.1.269+；之前只有短名）。本地有 `deploy`、同步也有 `deploy` → `/deploy` 跑本地的，`/anthropic-skills:deploy` 跑同步的。
- 能占住短名的包括：内置命令或捆绑 skill（哪怕它在你会话里不可用，比如你关了捆绑 skill）、任意本地级别的 skill 或 `.claude/commands/` 文件、插件 skill、MCP prompt。
- `/` 菜单、`/skills`、`/context` 里，同步 skill 显示短名；短名被占时显示全名。`/skills` 列表下方有一条说明，解释每个丢了短名的同步 skill；占名的是你 `~/.claude/` 下的个人 skill 或命令文件时，说明里还会告诉你改名或删哪个。
- v2.1.269～v2.1.280 这些列表把所有同步 skill 都显示成全名、`/skills` 也没有说明，v2.1.281 改成现在这样。
- **比名时忽略大小写、空格、不可见字符**，全角字母、连字符变体按普通形式算：同步的 `Commit` 和本地的 `commit` 算同名，`/commit` 继续跑你的。只是长得像的另一个字母算不同名，靠 `claude.ai sync` 标签区分。这些检查和标签需 v2.1.228+。

**`anthropic-skills` 是保留名**，有没有登录 claude.ai 都保留：

| 叫了 `anthropic-skills` 或 `anthropic-skills:xxx` 的东西 | 结果 |
|---|---|
| skill 目录、frontmatter `name`、`.claude/commands/` 里的文件或子目录、已保存的 workflow | 不加载；启动提示会点名第一个要改的 |
| 插件 | 照常加载。它的 skill 和同步 skill 同名时，`/anthropic-skills:<name>` 跑同步的 |
| MCP server | 能连、工具能用，但 prompts 不出现为命令。在 MCP 配置里改名 |

**frontmatter 怎么处理：**

- 每种会话都生效。`allowed-tools` 的授予走正常权限流程；组织设了 `allowManagedPermissionRulesOnly` 时不生效。
- CC 会清洗 skill 提供的显示文本（如 description）：去掉控制字符；会到 Claude 手里的文本还会转义尖括号，防止仿冒 CC 内部格式（v2.1.228+）。

**正文怎么处理：**

| 会话 | 同步 skill 的正文 |
|---|---|
| 云端会话 | 和本地 skill 一样，因为跑在隔离容器里 |
| 桌面 Cowork 会话 | 和本地一样，除了 `` ! `` 命令行全部换成 `disableSkillShellExecution` 占位符 |
| 终端、VS Code | 不跑 `` ! `` 命令，不附加 `@` 引用的文件，不替换 `${CLAUDE_PROJECT_DIR}`、`${CLAUDE_SESSION_ID}`——这些以字面文本到 Claude 手里（v2.1.228+） |

## ⑯ 会话中改 skill、删 skill

**改：** CC 监听 skill 目录的文件变化（bare mode 除外）。在 `~/.claude/skills/`、项目 `.claude/skills/`、`--add-dir` 目录的 `.claude/skills/` 里增、改、删 skill，当前会话内生效，不用重启。新 skill 没出现，跑 `/reload-skills`。

- 监听的是 `SKILL.md` 文本。skill 目录同时是插件时，`.mcp.json`、`agents/`、`output-styles/` 的改动要 `/reload-plugins`；`hooks/` 也要，除非是会自行重载的 mod 模块文件。
- 文件变更被监听到 ≠ 已加载的旧正文被换掉。改 frontmatter 立即生效；改正文要等重新调用或 `/compact` 之后（08-27 口径）。

**删：看它从哪来。**

| 来源 | 怎么删 |
|---|---|
| 个人或项目 | 删目录 `~/.claude/skills/<skill-name>/` 或 `.claude/skills/<skill-name>/`；当前会话的 `/skills` 里立刻消失，已加载的内容按 skill 内容生命周期走 |
| 企业 | 管理员从托管设置目录删，如 Linux 上的 `/etc/claude-code/.claude/skills/<skill-name>/` |
| 插件 | 在 `/plugin` 菜单禁用或卸载，或 `/plugin uninstall <plugin-name>@<marketplace-name>` |
| claude.ai 同步 | 在 claude.ai 上关掉，下次同步时从 `synced/` 移除。手动删目录没用，只要它还开着就会被重新下载 |
| 捆绑 | `disableBundledSkills` 设 `true` 全关，或在 `skillOverrides` 里把单个设成 `"off"` |

想保留但不想让 Claude 自动调：frontmatter 加 `disable-model-invocation: true`；不想改文件就在 `skillOverrides` 里设 `"user-invocable-only"`。

## ⑰ Skill vs Command 怎么选

| 维度 | Commands | Skills |
|---|---|---|
| 定位 | 触发器 / 入口（按钮） | 能力包 / 工作流（APP） |
| 复杂度 | 单 Markdown 文件 | 多文件目录（可带 scripts / templates） |
| 触发 | 显式 `/command` | 自动识别 + 显式调用 |
| 知识容量 | 几百至几千字 | 数万字（按需加载） |

自定义命令已并入 skills：`.claude/commands/` 里的旧文件继续可用，Claude 也能自己调用它们。新写优先用 skill，因为只有 skill 支持带支持文件。放哪一级：

| 目的 | 放哪 |
|---|---|
| 只自己用、所有项目 | 个人级 `~/.claude/skills/` |
| 团队共享、随仓库走 | 项目级 `.claude/skills/`，提交 |
| 只在某子包相关 | 嵌套 `<子目录>/.claude/skills/` |
| 全组织统一发 | 企业级（托管设置目录） |
| 分发给别人安装 | 插件 |
| Cowork、云端会话、云端定时任务要用 | 在 claude.ai 账户启用；云端会话也可以改为提交到仓库的 `.claude/skills/` |

## ⑱ 踩坑 / 注意

| 症状 | 原因 | 解法 |
|---|---|---|
| skill 不自动触发，或 `allowed-tools` 没生效 | frontmatter 没读进去：字段名拼错（静默忽略）、`---` 不在第一行、YAML 解析失败（照样加载但字段全空） | 对照字段表逐个核；`---` 放第一行；修 YAML。列表项用 2 空格缩进，别用 Tab |
| `/` 菜单里没有你的 skill | 目录名含非法字符；目录叫 `synced` 或 `anthropic-skills`；嵌套目录还没被触发；新文件没被监听到 | 改名；`/add-dir <子目录>` 提前加载；跑 `/reload-skills`；`claude --debug` 启动后搜 `[names]` |
| 写了 `name`，命令名却没变 | 别的命令已经占了这个名字 | 换 `name`，或用目录名调 |
| 你的 skill 顶掉了 `/usage`，`/cost` 还是内置的 | 同名规则只替换主命令，不替换别名 | 别名另写一份 |
| 云端定时任务报 skill not found | skill 只在 `~/.claude/skills/`，云端会话不读本机个人 skill | 在 claude.ai 账户启用，或提交到仓库的 `.claude/skills/` |
| 改了 `synced/` 下的文件，被还原了 | 同步只下载不上传 | 去 claude.ai 上改 |
| 同步来的 skill 里 `` ! `` 命令没执行、`@` 文件没附加 | 终端和 VS Code 会话对同步 skill 的正文有限制 | 需要这些能力的 skill 放本地 |
| 自带脚本每次都要确认 | `allowed-tools` 规则和正文里跑的命令对不上 | 两处用同一个 `${CLAUDE_SKILL_DIR}` |
| `$2` 原样留在正文里 | 下标占位符缺参不替换 | 传够参数；命名参数缺参会展开成空串 |
| 正文改了，对话里还是旧的 | 已加载的正文跨轮留在上下文里 | 重新调用或 `/compact` 后才换新；新加的 skill 没出现就 `/reload-skills` |
| 额外目录里改了 `.claude/commands/` 不生效 | 只监听额外目录的 `.claude/skills/` | 重启会话 |
| worktree 里找不到项目 skill | 只往上搜到 worktree 根 | 升到 v2.1.277+：worktree 根没有 `.claude/skills` 时回落加载主检出的 |
| 没在提交前自动跑 `verify` | 位置、可调用、`includeGitInstructions` 三条缺一 | 对照「提交前自动跑」的条件表 |

> **最佳实践**：渐进式披露三层——YAML 元数据常驻内存（极小）→ Markdown 正文激活时加载 → scripts / templates 按需读取。脚本输出用标准 JSON（`{ "success": true, "data": {...} }`），方便 Claude 解析。
>
> Skills 是 CC 工程化沉淀的核心机制。frontmatter 字段、动态上下文注入（`` !`cmd` ``）、目录结构见 [`12-命令速查表.md` 第 9 节](./12-命令速查表.md#9-skills可复用工作流)。

---

> **参考来源**（均为官方文档）：
>
> - [Claude Code 官方文档 · Skills](https://code.claude.com/docs/en/skills)——2026-08-27 首次核实，2026-11-24 复核（页面抓取于 2026-11-23）。frontmatter 字段表、解析规则、命令名来源、字符串替换、存放位置、同名解析、claude.ai 同步规则、捆绑 skills 均照此页。
> - [Claude Code 官方文档 · Commands](https://code.claude.com/docs/en/commands)——2026-11-24 复核：多 skill 堆叠上限、捆绑 skill 的 Skill 标记。
> - Skills 页内直接引用的官方页（2026-11-23 抓取的链接）：[Sub-agents](https://code.claude.com/docs/en/sub-agents)、[Hooks](https://code.claude.com/docs/en/hooks)、[Scheduled tasks](https://code.claude.com/docs/en/scheduled-tasks)、[Memory](https://code.claude.com/docs/en/memory)、[Permissions](https://code.claude.com/docs/en/permissions)、[Model config](https://code.claude.com/docs/en/model-config)、[Settings reference](https://code.claude.com/docs/en/settings-reference)、[Plugins](https://code.claude.com/docs/en/plugins/overview)、[Headless](https://code.claude.com/docs/en/headless)、[Worktrees](https://code.claude.com/docs/en/worktrees)。
>
> 表格中的「何时用」「决策指引」与标了 07-08、08-27 口径的段落为本仓库原创说明。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
