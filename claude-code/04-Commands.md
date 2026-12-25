# Commands / 斜杠命令（Slash Commands）

> CC 输入框里打 `/` 开头的命令，相当于 CC 的「快捷菜单」——固定操作一键触发；本文件按**工作流阶段**速查 + 全量命令表。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md) | Skills 见 [05-Skills](./05-Skills.md)
>
> 对照 [code.claude.com/docs/en/commands](https://code.claude.com/docs/en/commands)（原 slash-commands 页已并入 commands 与 skills 两页）核实，核实日期 **2026-08-27**；CC 版本以官方为准。
>
> **2026-11-24 复核**：对照 commands 页（2026-11-23 抓取）重核命令识别规则、工作流各段，以及全量命令表的 `/add-dir`～`/rate-limit-options` 段，补 13 条官方新增条目；MCP prompts 一节对照 mcp 页，「自定义命令已并入 Skills」的口径对照 skills 页。命令表里字母序排在 `/rate-limit-options` 之后的条目，以及 mcp 页「把 MCP prompts 当命令用」一节，本轮没拿到新版原文，沿用 08-27 口径，以官方为准。

**① 一句话**：在 CC 输入框里打 `/` 开头的命令（如 `/help`、`/clear`、`/init`），相当于 CC 的「快捷菜单」。输入 `/` 看全部，输入 `/he` 即可过滤找 `/help`；命令名后的文本会作为参数传给它。

**② 为什么需要**：有些操作是固定的（清空上下文、查看帮助、生成 CLAUDE.md），用斜杠命令一键触发，比自然语言描述快、还不会跑偏。

**③ 第一次怎么用**：进入 `claude` 后输入 `/`，弹出所有可用命令；继续打字过滤。初学者先记住核心 8 个：

| 命令 | 作用 | 使用时机 |
|---|---|---|
| `/help` | 看所有命令 | 忘了有什么 |
| `/clear` | 清空当前对话上下文 | 换任务前必用，免得旧上下文干扰 |
| `/compact` | 压缩当前上下文 | 上下文快满了但任务没完 |
| `/init` | 自动生成 CLAUDE.md | 项目首次接入 |
| `/memory` | 打开 CLAUDE.md 编辑 | 改项目记忆 |
| `/model` | 切模型 | 临时换 Sonnet/Opus/GLM |
| `/resume` | 恢复旧会话 | 续上次的活 |
| `/login`、`/logout` | 切账号 | 多号切换 |

> **速记**：记不住全部没关系，干活真正高频的就 6 个——`/init`（接入项目）、`/clear`（换任务）、`/compact`（省上下文）、`/model`（切模型）、`/resume`（续上次）、`/memory`（改项目记忆），**这 6 个正是上面 8 个的子集**；再进阶是 `/plan`（大改先想清楚）、`/agents`（并行派活）这类命令，其余当字典查。
> **一句话决策**：大改动先用 `/plan` 再动手，是防返工性价比最高的一招；卡住先 `/doctor` 再问，多半是配置问题而不是模型问题。

## 先记住四条识别规则

这一节最容易漏。很多「命令没反应」「菜单里没有」都不是 bug，是规则。

1. **命令只在消息开头被识别。** 命令名后面的文本都算它的参数，写在句子中间不会被当成命令。
2. **一条消息可以堆叠多个 skill。** `/skill-a /skill-b do XYZ` 会同时加载两个 skill，并把尾部文本作为参数传给每一个。最多串 6 个。
3. **Claude 正在输出时你发了命令，默认排队**，等这一轮结束再跑。例外：`/status`、`/tasks`、`/usage` 立即执行、不打断响应；全屏渲染下 `/theme`、`/help` 这类对话框命令也立即打开（v2.1.234 之前同样要排队）。
4. **命令不是人人都一样全。** 能看到哪些取决于平台、计划和运行环境：`/desktop` 只在 macOS 和 x64 Windows、且用 Claude 订阅登录时出现；`/upgrade` 在 Enterprise 计划不显示。另有少数命令藏在菜单里，打全名才运行，如 `/heapdump`。

参数写法约定：`<arg>` 必填，`[arg]` 可选。下文全量命令表照这个约定写。

## 三种类型：内置命令 / Skill / Workflow

| 标记 | 是什么 | 谁执行 | 对你意味着什么 |
|---|---|---|---|
| 不标（内置命令） | 逻辑写死在 CLI 里，直接执行固定逻辑 | CLI | 每次行为一样，只能查参数 |
| **Skill** | 捆绑 skill：一段交给 Claude 的 prompt | Claude（基于提示，自己编排工具） | 和自写 skill 同机制；Claude 在相关时可能自动调用；你的 CLAUDE.md、当前模型都会影响结果 |
| **Workflow** | 捆绑动态工作流：把活分给多个子代理，在后台跑 | 多个子代理 | 如 `/deep-research` |

看表时认 **Skill** 标记就够了。`/deep-research` 与 `/verify` 只能手动触发（旧版允许 Claude 自动跑；此条为 08-27 核实口径）。

## 按工作流阶段查命令（官网核心视角）

> 官网按「会话生命周期」组织命令，下面六个阶段覆盖日常绝大多数用法。这里只给「什么时候用」，参数细节看后面的全量命令表。

### 阶段 1 · 首次接入项目

| 命令 | 作用 |
|---|---|
| `/init` | 生成启动器 `CLAUDE.md`（设 `CLAUDE_CODE_NEW_INIT=1` 走交互式，顺带引导 skills/hooks/个人 memory；本机有 Codex 或 Gemini CLI 配置时提议用 `/import` 迁入） |
| `/import` | 把 Codex、Gemini CLI、Cursor 的指令文件、MCP server、命令、子代理、skills 搬进 CC |
| `/memory` | 完善 `CLAUDE.md`，开关 auto-memory，查看自动记忆条目 |
| `/mcp` | 配置项目需要的 MCP server 与 OAuth |
| `/agents` | 让 Claude 创建/管理子代理，或直接编辑 `.claude/agents/`、`~/.claude/agents/`（v2.1.197 及更早才是交互式管理界面） |
| `/permissions` | 设置工具的允许/询问/拒绝规则（别名 `/allowed-tools`） |
| `/add-dir <path>` | 给当前会话临时加一个工作目录（只授文件访问，细节见全量命令表） |

### 阶段 2 · 任务进行中

| 命令 | 作用 |
|---|---|
| `/plan [描述]` | 大改动前进 Plan Mode，可带任务直接开干（如 `/plan fix the auth bug`） |
| `/model [模型]` | 切模型并存为新会话默认；行上按 `s` 仅本次切换 |
| `/effort [...]` | 调推理工作量（取值见全量命令表） |
| `/context [all]` | 彩色网格看上下文占用，给出优化建议；全屏模式下默认折叠明细，`all` 展开 |
| `/compact [说明]` | 总结当前对话释放上下文（与 `/clear` 区别：保持同一对话继续）；可带聚焦说明 |
| `/autocompact [auto\|<tokens>]` | 设自动压缩窗口：上下文涨到多满就自动压缩（v2.1.221+） |
| `/btw [问题]` | 提个不进对话历史的旁路问题 |
| `/goal [条件\|clear]` | 设定「持续干到达标为止」的目标 |
| `/cd <path>` | 把本会话迁到新工作目录（保留 prompt 缓存，新目录 `CLAUDE.md` 追加而非重建；v2.1.169+。v2.1.246+ 迁过去后把新目录的项目 skills 也加进来） |
| `/focus` | 焦点视图：只看最后一问 + 工具调用摘要 + 最终答（仅全屏渲染） |

### 阶段 3 · 并行运行工作

| 命令 | 作用 |
|---|---|
| `/tasks` | 列出当前会话的后台工作，含已完成的子代理（别名 `/bashes`） |
| `/background [提示]` | 把整个会话分离成后台 agent 跑，腾出终端（别名 `/bg`，用 `claude agents` 监视） |
| `/branch [name]` | 在当前点给对话开分支，自己切进去试新方向，原对话 `/resume` 可回 |
| `/fork [指令]` | 把当前对话复制成一个独立后台会话，本会话继续干活 |
| `/subtask <任务>` | 派一个继承完整对话的分叉子代理，后台跑侧面任务、结果回灌本对话 |
| `/batch <指令>` | **Skill** 跨代码库的大规模并行改造 |
| `/list-agents` | 列出 Claude 能发消息的对象：子代理、agent team 队友、其它 CC 会话，以及各自该用的名字（别名 `/peers`） |

### 阶段 4 · 发布前

| 命令 | 作用 |
|---|---|
| `/diff` | 看工作区改动，包括 Claude 到目前为止做的编辑 |
| `/code-review` | **Skill** 审 diff 查正确性 bug；传 PR 号改审 PR（如 `/code-review high 1234`）；`--fix` 应用结论 |
| `/review` | `/code-review` 的别名 |
| `/security-review` | 审 diff 的安全漏洞 |
| `/autofix-pr [提示]` | 起云端会话盯 PR，CI 失败或有评审评论就推修复 |

### 阶段 5 · 会话之间

| 命令 | 作用 |
|---|---|
| `/clear [name]` | 开新对话、空上下文（保留项目 memory）；带名字给上一个对话打标签；旧对话 `/resume` 可回（别名 `/reset`、`/new`） |
| `/resume [session]` | 恢复旧对话（别名 `/continue`） |
| `/branch`、`/fork` | 见阶段 3 |
| `/teleport` | 把云端会话（原文称「网络版」）拉进本终端 |
| `/remote-control` | 让本会话能从别的设备（claude.ai）继续 |
| `/export [文件名]` | 把当前对话导出纯文本（带文件名直接写文件） |
| `/rewind` | 回滚到检查点，或总结对话的一部分 |

### 阶段 6 · 出问题时

| 命令 | 作用 |
|---|---|
| `/rewind` | 把对话和/或代码回滚到检查点（同上，也用于「改坏了想退」） |
| `/doctor [prompt-audit [path]]` | **Skill** 配置体检；`prompt-audit` 改为审计指令文件 |
| `/debug [描述]` | **Skill** 开本会话调试日志并排查 |
| `/feedback`、`/bug` | 提产品反馈 / 报 bug、分享对话 |
| `/heapdump` | 高内存排查（菜单里隐藏，打全名） |

## 全量命令表 · 字母序 A～R（2026-11-24 逐条核对）

> 类型列：**Skill** = 捆绑 skill，**Workflow** = 捆绑动态工作流，不标 = 内置命令。

| 命令 | 类型 | 作用与要点 |
|---|---|---|
| `/add-dir <path>` | 内置 | 加一个工作目录，只授文件访问。输入部分路径出匹配建议，按 `Tab` 接受。多数 `.claude/` 配置不从该目录发现——例外是 `.claude/skills/`、`.claude/commands/`、`.claude/agents/`；`CLAUDE.md` 默认不加载（要加载设 `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1`）；settings 里的 `permissions.additionalDirectories` 纯文件访问、什么都不加载。多数网络路径（如 `\\server\share`）加不了。添加成功后触发 `DirectoryAdded` hooks。Claude 正在响应时执行，你确认后它的下一个工具调用就能访问该目录 |
| `/advisor [model\|off]` | 内置 | 开/关 advisor：任务关键点让第二个模型给建议。接受 `fable`、`opus`、`sonnet` 或完整模型 ID；`fable` 要有 Fable 访问权。无参数开选择器。无交互终端或走 Remote Control 时必须显式传模型或 `off`，那里不带参数只会把当前 advisor 以文本打印。后两种形式需 v2.1.260+ |
| `/agents` | 内置 | 打印提醒：让 Claude 创建/管理子代理，或直接编辑 `.claude/agents/`、`~/.claude/agents/`。v2.1.197 及更早才是交互式管理界面 |
| `/artifact-capabilities` | **Skill** | 加载「已发布 artifact 能用哪些运行时能力」的参考：调用 connector、提供文件下载等，含你的账户有哪些。Claude 通常在动手建这类页面之前自己加载。仅在 artifacts 可用的环境出现 |
| `/artifact-diagramming` | **Skill** | 加载 artifact 画图指南：什么时候画图有帮助、画什么、怎样写内联 SVG 才在明暗主题下都清楚。需 v2.1.221+ |
| `/artifacts` | 内置 | 列出你拥有或别人共享给你的 artifact，然后把它附加到会话、在浏览器打开或复制链接。仅在 artifacts 可用的环境出现 |
| `/auto-mode-setup` | 内置 | 从项目和近期会话起草 `autoMode.environment` 条目，你审阅后存入用户设置。Pro/Max/Ultra/Team 需 v2.1.228+（原生 Windows 需 v2.1.233+）；Enterprise 或 Claude Console API key 需 v2.1.283+ |
| `/autocompact [auto\|<tokens>]` | 内置 | 设自动压缩窗口。传 `500k` 这样的尺寸，或 `auto` 回到按模型调好的窗口。写入用户设置并作用于当前会话。无参数开对话框显示当前窗口。需 v2.1.221+ |
| `/autofix-pr [prompt]` | 内置 | 起一个云端会话盯当前分支的 PR，CI 失败或 reviewer 留评论时推修复。用 `gh pr view` 从当前分支找 PR，要盯别的 PR 先切过去。默认修所有 CI 失败和评审评论；传提示改指令，如 `/autofix-pr only fix lint and type errors`。需 `gh` CLI 和云端会话权限 |
| `/background [prompt]` | 内置 | 把当前会话分离成后台 agent 继续跑，腾出终端。带提示词＝分离前再发一条指令。用 `claude agents` 监视。别名 `/bg` |
| `/batch <instruction>` | **Skill** | 跨代码库并行大改：研究代码库 → 拆成 5~30 个独立单元 → 给出计划 → 批准后每个单元在隔离 worktree 起一个后台子代理，各自实现、跑测试、开 PR 或汇报。需要 git 仓库，或一个会建 worktree 的 `WorktreeCreate` hook；不在 git 仓库里用需 v2.1.281+。例：`/batch migrate src/ from JavaScript to TypeScript` |
| `/branch [name]` | 内置 | 在当前点给对话开分支，自己切进去试新方向；原对话保留，`/resume` 可回。想让副本去后台跑用 `/fork`；想把侧面任务交给子代理、结果回报本对话用 `/subtask` |
| `/btw [question]` | 内置 | 问一个不写进对话的旁路问题。不带问题时显示你最近一次旁路问答，方便翻看；还没问过则打印用法 |
| `/bug [report]` | 内置 | 报 bug 或分享对话。发送前有同意屏，带多少会话历史由你选。Anthropic 第一方连接登录时发给 Anthropic；走第三方 provider 或没有 Anthropic 凭据时，写到本地 `~/.claude/feedback-bundles/`，由你自己转发。VS Code 扩展里改开扩展自己的反馈对话框（v2.1.229+）。Claude 响应中执行会立即打开对话框（v2.1.232 之前是排队）。别名 `/share`。v2.1.212 之前 `/bug`、`/share` 是 `/feedback` 的别名 |
| `/cd <path>` | 内置 | 把本会话迁到新工作目录，对话保留。输入部分路径出建议，`Tab` 接受。v2.1.246+ 迁过去后会把新目录的项目 skills 加进来 |
| `/chrome` | 内置 | 配 Claude in Chrome 设置 |
| `/claude-api [子命令]` | **Skill** | 加载 Claude API 与 Managed Agents 参考。代码 import `anthropic` 或 `@anthropic-ai/sdk` 时自动激活。子命令有 `migrate`、`upgrade`、`api-version`、`managed-agents-onboard`、`managed-agents-secure`、`prompt-audit`、`cost-optimize`、`latency-optimize`、`build-eval`、`hillclimb`、`preserved-thinking-migration`，各管什么、最低版本见 [05-Skills](./05-Skills.md) |
| `/claude-in-chrome [task]` | **Skill** | 让 Claude 在你浏览器里干活：测页面、填表单、读 console 日志。会话启用了 Chrome 集成时可用（如 `claude --chrome`），或 Claude Code 能提议装扩展时 |
| `/clear [name]` | 内置 | 开新对话、空上下文。带名字＝给上一个对话在 `/resume` 选择器里打标签。想在同一个对话里腾空间，用 `/compact`。上一个对话可用 `/resume` 恢复，同一 CC 进程里也能从 rewind 菜单的「上一个会话」条目找回。别名 `/reset`、`/new` |
| `/code-review [low\|medium\|high\|xhigh\|max\|ultra] [--fix] [--comment] [--max-findings n\|all\|default] [pr#\|branch\|path]` | **Skill** | 审当前 diff，或你传的 PR 号、分支、路径，查正确性 bug；视模型和 effort 档位，也会覆盖清理机会。`--fix` 让 Claude 应用结论；`--comment` 发到 GitHub PR 或 GitLab merge request（GitLab 需 v2.1.257+）；`ultra` 跑云端深度审查。`ultra` 配 `github.com` PR 目标时可加 `--post`，在启动对话框里预选「把结论发到 PR」（需 v2.1.227+）。别名 `/review` |
| `/color [color\|default]` | 内置 | 设本会话提示栏颜色：`red`、`blue`、`green`、`yellow`、`purple`、`orange`、`pink`、`cyan`。`default` 复位，不带参数随机一个。Remote Control 连着时颜色同步到 claude.ai/code。`-p` 非交互模式也能用 |
| `/compact [instructions]` | 内置 | 总结到目前为止的对话来腾出上下文。可带聚焦说明 |
| `/config [key=value ...]` | 内置 | 打开设置界面；也可直接传 `key=value`，如 `/config verbose=true`、`/config theme=dark`、`/config model=sonnet`。这种写法在 `-p` 非交互模式和手机 app（经 Remote Control）里也能用，但打不开需要你在面板里确认的设置（如 `autoContinueAtUsageLimit`）。`/config --help` 列出可设的键。别名 `/settings` |
| `/context [all]` | 内置 | 彩色网格可视化上下文占用，对上下文占用大的工具、memory 膨胀、容量告警给优化建议。对话超出上下文窗口时，输出里有一条警告：超了多少、哪条命令能腾空间。全屏模式下默认折叠逐项明细，`all` 展开 |
| `/copy [N]` | 内置 | 复制最后一条助手回复到剪贴板；`/copy 2` 复制倒数第二条。有代码块或引用块时弹选择器，可单选某块或整条；选择器里按 `w` 改为写到文件，SSH 下好用 |
| `/cost` | 别名 | `/usage` 的别名 |
| `/dataviz [request]` | **Skill** | 图表、图形、仪表盘的设计指导：Claude 选图表形态、按角色配色、用自带脚本校验色盲安全和对比度，并套用标记、交互、无障碍规则。默认用一套品牌中性的占位配色，由你换成自己的 |
| `/debug [description]` | **Skill** | 为当前会话开调试日志，然后读会话调试日志排错。默认不开（除非你用 `claude --debug` 启动），所以会话中途跑 `/debug` 是从那一刻开始抓。可带一句问题描述来聚焦分析 |
| `/deep-research <question>` | **Workflow** | 对一个问题多路 web 搜索，抓取并交叉核对来源，综合出一份带引用的报告 |
| `/design [brief]` | **Skill** | 把 UI 草图、页面流、落地页或海报画成同一画布上的多块 artboard，发布为 Claude Design artifact，如 `/design a settings screen for a mobile banking app`。在桌面浏览器里编辑，自动保存；每块可导出 PNG 或 PDF。需 v2.1.265+、artifacts 可用的会话、账户有 Design 模板（组织关了模板就不能用）。仅 Anthropic API 上可用；Bedrock、Google Cloud 的 Agent Platform、Microsoft Foundry、Claude Platform on AWS 上没有 artifacts，命令不可用 |
| `/design consent`、`/design revoke` | 内置 | 授予 / 撤销 Claude 访问 Claude Design 的权限。Claude 在回复里让你跑 `/design consent` 时，你自己在 CC 提示符里打 |
| `/design-login` | 内置 | 用 claude.ai 账户为 `/design-sync` 授权设计系统访问；`/design-sync` 或 `/design consent` 让你登录时就跑它。这个登录面向独立的 Claude Design 站点 claude.ai/design，该站点 2026-12-14 关闭 |
| `/design-sync [hint]` | **Skill** | 把仓库的 React 设计系统转成并上传到 Claude Design，让设计产出用你真实组件。可命名设计系统，如 `/design-sync Acme DS`。首次同步会验证每个组件，大仓库可能要几小时。仅 Anthropic API 上可用；Bedrock、Google Cloud 的 Agent Platform、Microsoft Foundry、Claude Platform on AWS、Claude apps gateway 上 CLI 不连 claude.ai，命令不可用。它上传的独立站点 claude.ai/design 于 2026-12-14 关闭 |
| `/desktop` | 内置 | 在 Claude Code Desktop app 里继续当前会话。需 macOS 或 x64 Windows + Claude 订阅。别名 `/app` |
| `/diff` | 内置 | 审查工作区改动，包括 Claude 到目前为止做的编辑 |
| `/doctor [prompt-audit [path]]` | **Skill** | 配置体检：诊断安装、设置、扩展、`CLAUDE.md` 的问题，先给修复方案，你确认后 Claude 才动手。`prompt-audit` 子命令改为审计指令文件，需 v2.1.283+。别名 `/checkup` |
| `/effort [level\|auto\|status\|ultracode [on\|off]]` | 内置 | 设 effort：`low`～`xhigh`、`max` 或 `auto`；`status` 打印当前档位。`ultracode` 或 `ultracode on` 为本会话打开 ultracode，`ultracode off` 关掉；`ultracode` 这个键会持久保存。`max` 只管本会话。`on`/`off` 两个参数需 v2.1.284+。`-p` 模式下需 v2.1.205+ |
| `/exit` | 内置 | 退出 CLI。附加在后台会话上时只是分离，会话继续跑。别名 `/quit` |
| `/export [filename]` | 内置 | 把当前对话导出为纯文本。带文件名直接写文件（v2.1.327+ 拒绝覆盖已存在的文件）；不带则开对话框，选复制到剪贴板或存文件 |
| `/fast [on\|off]` | 内置 | 开/关快速模式。Claude 响应中执行会立刻切换、不等本轮结束，但正在跑的这一轮仍按原速度跑完。v2.1.242 之前，是中途执行还是排队由从 Anthropic 拉的 feature flag 决定。`-p` 下可用性有限 |
| `/feedback [report]` | 内置 | 发产品反馈。开的是和 `/bug` 同一个对话框，同意步骤、发送规则、响应中执行的行为也一样。会话里有 Claude 起草的反馈时，不带参数的 `/feedback` 打开草稿队列（审阅、编辑、发送或丢弃，也可新写一份）；带参数时、以及 `/bug` 永远直接开对话框 |
| `/fewer-permission-prompts` | **Skill** | 扫描历史里常见的只读 Bash 和 MCP 调用，往项目的 `.claude/settings.json` 加一份排好优先级的允许清单，减少权限弹窗 |
| `/focus` | 内置 | 切换焦点视图：只显示你上一条 prompt、一行工具调用摘要（带编辑 diffstat）和最终回复。摘要会统计本轮启动的子代理数，并把已完成的后台任务通知折叠成一个计数。选择跨会话保留，可在 settings 里设 `viewMode` 覆盖。仅全屏渲染可用。Remote Control 客户端里用 `/focus [on\|off]` 只改当前会话（v2.1.281+）。VS Code 扩展有自己的 Focus 视图开关，存为扩展设置，和 `viewMode` 无关 |
| `/fork [prompt]` | 内置 | 把当前对话复制成一个新的后台会话，你在这里继续干。带提示词副本立刻开跑；不带则在 agent view 里等第一条提示。除「原地编辑」的情况外，CC 会要求副本改代码前先给自己建一个 worktree（该隔离指令需 v2.1.221+）。把侧面任务交给子代理用 `/subtask`；自己切进副本用 `/branch`。关掉 agent view 后，`/fork` 改为启动一个分叉子代理 |
| `/goal [condition\|clear]` | 内置 | 设目标：Claude 跨多轮一直干到条件满足。不带参数显示当前或最近达成的目标。`clear`、`stop`、`off`、`reset`、`none`、`cancel` 都能提前取消 |
| `/heapdump` | 内置 | 把 JS 堆快照和内存分解写到 `~/Desktop`（Linux 没有 Desktop 目录时写到 home）。报内存问题只附 `-diagnostics.json`；`.heapsnapshot` 含完整对话和凭据，别外发。菜单里不显示，打全名才运行 |
| `/help` | 内置 | 显示帮助和可用命令 |
| `/hooks` | 内置 | 查看 hook 配置 |
| `/ide` | 内置 | 管理 IDE 集成并显示状态 |
| `/import [codex\|gemini\|cursor] [--dry-run] [--yes]` | 内置 | 把本机 OpenAI Codex、Google Gemini CLI 或 Cursor 的配置搬进 CC：指令文件、MCP server、命令、子代理、skills。`-p` 模式下列出找到的内容并给出确认导入的命令。`--dry-run` 只预览；`--yes` 跳过交互选择器。Bedrock、Google Cloud 的 Agent Platform、Microsoft Foundry、Claude Platform on AWS、Claude apps gateway 上不可用；关掉 feature flag 拉取时也不可用。Cursor 来源需 v2.1.265+ |
| `/init` | 内置 | 生成 `CLAUDE.md` 指南。设 `CLAUDE_CODE_NEW_INIT=1` 走交互式流程，顺带过 skills、hooks 和个人 memory 文件。发现 Codex 或 Gemini CLI 配置时提议用 `/import` 迁入 |
| `/insights` | 内置 | 生成 HTML 报告，分析这台机器上你近期的会话：在哪些项目干活、怎么用 CC、哪里出问题、可以试的功能。云端会话里不可用 |
| `/install-github-app` | 内置 | 给仓库装 Claude GitHub App，可选顺带配 GitHub Actions 工作流和 secrets。只支持 github.com 仓库；git remote 在 gitlab.com 或 bitbucket.org 时打印提示后退出 |
| `/install-slack-app` | 内置 | 装 Claude Slack app，开浏览器走 OAuth |
| `/keybindings` | 内置 | 打开键盘快捷键文件 |
| `/list-agents` | 内置 | 列出 Claude 能发消息的对象：子代理、agent team 队友、其它 CC 会话，以及各自该用的名字。别名 `/peers`。队友行和显示本会话名字的首行需 v2.1.239+。仅在启用了跨会话消息的会话里可用 |
| `/login`、`/logout` | 内置 | 登录 / 登出 Anthropic 账户 |
| `/loop [interval] [prompt]` | **Skill** | 会话开着时反复跑一个 prompt。省略间隔由 Claude 自己配速；省略提示则跑内置维护 prompt 或你的 `loop.md`。例：`/loop 5m check if the deploy finished`。别名 `/proactive` |
| `/mcp [reconnect (<server>\|all)\|enable\|disable [<server>\|all]]` | 内置 | 管 MCP server 连接和 OAuth。不带参数开交互列表；带 `reconnect`、`enable`、`disable` 加 server 名或 `all` 则不打开列表直接改状态。`reconnect all` 重试所有失败或需要认证的 server。`-p` 下不带参数则打印 server 状态的文本摘要 |
| `/memory` | 内置 | 编辑 `CLAUDE.md` 文件，开关 auto-memory，查看 auto memory 条目 |
| `/mobile` | 内置 | 显示二维码下载 Claude 移动 app。别名 `/ios`、`/android` |
| `/model [model]` | 内置 | 切模型并存为新会话的默认。支持的模型可用左右方向键调 effort。不带参数开选择器；在某一行按 `s` 只切本会话。`-p` 下要传模型参数，且不存为默认（v2.1.205+） |
| `/output-style [style]` | 内置 | 列出 output styles 或切到某个，如 `/output-style concise`。需 v2.1.269+ |
| `/passes` | 内置 | 送朋友一周免费 CC。仅账户合格时可见 |
| `/permissions` | 内置 | 管理工具权限的 allow / ask / deny 规则。交互对话框里可按范围看规则、增删规则、管理工作目录、回看 auto mode 近期拒绝；**Auto mode** 页签可看和改分类器规则。桌面 app 里改去编辑设置文件。别名 `/allowed-tools` |
| `/plan [description]` | 内置 | 直接进 plan mode。带描述则进入后立刻按该任务开工，如 `/plan fix the auth bug` |
| `/plugin [subcommand]` | 内置 | 管理 plugin。不带参数开 plugin 菜单；带 `list`、`install`、`enable`、`disable` 等子命令直接执行，marketplace 用 `marketplace add`、`marketplace update`。安装过程中 CC 可能顺手激活 plugin，安装摘要会告诉你激没激活、要不要跑 `/reload-plugins` |
| `/plugin-authoring` | 插件 Skill | 加载 Claude 写 mod 时依据的参考；你让它写 mod 时它自己会加载。这是内置 plugin 带的 skill，可在 `/plugin` 里关掉。需 v2.1.287+ |
| `/powerup` | 内置 | 用带动画演示的快速互动小课了解 CC 功能 |
| `/pr-comments [PR]` | 已移除 | v2.1.91 移除。直接让 Claude 看 PR 评论 |
| `/privacy-settings` | 内置 | 查看和更新隐私设置。仅 Pro、Max、Ultra 订阅可用 |
| `/radio` | 内置 | 在浏览器里开 Claude FM lo-fi 电台；没有浏览器时打印流地址 |
| `/rate-limit-options` | 内置 | claude.ai 用量上限挡住请求时，列出还能继续干下去的办法（本轮只核到条目开头，细则以官方为准） |

## 全量命令表 · 字母序 R 之后（沿用 08-27 口径，以官方为准）

> 这一段本轮没拿到新版原文。标了「已印证」的条目，关键事实在 commands 页概览、skills 页或 mcp 页的新原文里能对上。

### 会话 / 回滚

| 命令 | 类型 | 作用 |
|---|---|---|
| `/resume [session]` | 内置 | 按 ID/名恢复对话或开会话选择器；v2.1.144+ 后台会话也列出（别名 `/continue`） |
| `/rewind` | 内置 | 把对话和/或代码回滚到检查点，或从某条消息开始总结（别名 `/checkpoint`、`/undo`；已印证） |
| `/recap` | 内置 | 按需生成当前会话一行摘要（区别于「离开后自动摘要」） |
| `/rename [name]` | 内置 | 重命名当前会话（不带名则自动生成） |
| `/teleport` | 内置 | 把云端会话拉进本终端（别名 `/tp`，需 claude.ai 订阅；已印证） |
| `/remote-control` | 内置 | 让本会话能从别的设备（claude.ai）继续（别名 `/rc`；已印证） |
| `/stop` | 内置 | 停止当前后台会话（仅附加时可用；记录/worktree 保留；分离用 `/exit` 或 `←`） |

### 并行 / 自动化

| 命令 | 类型 | 作用 |
|---|---|---|
| `/tasks` | 内置 | 列出当前会话的后台工作，含已完成的子代理（别名 `/bashes`；已印证） |
| `/subtask <任务>` | 内置 | 派一个**继承完整对话的分叉子代理**，后台跑侧面任务、结果回灌本对话——v2.1.212+；v2.1.161～v2.1.211 上这个功能就叫 `/fork`（关掉 agent view 后 `/subtask` 不可用，`/fork` 保留分叉子代理行为） |
| `/ultraplan <提示>` | 内置 | 在 ultraplan 会话起草计划，浏览器审阅，再远程执行或回送终端 |
| `/schedule [描述]` | 内置 | 创建/更新/列出/运行 routines（跑在 Anthropic 托管的云上，对话式引导；别名 `/routines`） |
| `/workflows` | 内置 | 打开 workflow 进度视图：看/暂停/恢复/保存运行中和已完成的 workflow |

### 审查

| 命令 | 类型 | 作用 |
|---|---|---|
| `/simplify [目标]` | Skill | 只做清理（重用/简化/效率/抽象层级）并应用，不查 bug（查 bug 用 `/code-review`） |
| `/ultrareview [PR]` | 内置 | 云沙箱里跑深度多代理审查（Pro/Max 含 3 次免费；现推荐用 `/code-review ultra`，本命令保留为别名） |
| `/security-review` | 内置 | 审 diff 的安全漏洞（注入、鉴权、数据泄露等；已印证） |

### 运行与验证（捆绑 skill，skills 页 2026-11-23 已核）

| 命令 | 作用 |
|---|---|
| `/run` | 启动并驱动项目 app，在真实运行的应用里看改动生效（不只是过测试）。免配置：按项目类型（CLI、server、TUI、浏览器驱动）和 README、`package.json`、`Makefile` 推断启动方式。要数据库、env 文件、图形会话、多步构建的项目，推断不可靠 |
| `/verify` | 构建并运行 app，确认改动按预期工作，不回退到测试或类型检查。没有已记录的配方时，会把跑通的做法写到仓库根的 `.claude/skills/verify/SKILL.md`（monorepo 写到被改的包目录）；根上这份会替换捆绑的 `/verify` |
| `/run-skill-generator` | 教 `/run`、`/verify` 怎么构建/启动你的项目：从干净环境把 app 跑起来，记下安装命令、环境变量、启动脚本，存成 `.claude/skills/run-<name>/`。每个项目跑一次，构建或启动流程变了再跑 |

这三个需 v2.1.145+（08-27 口径）。机制与「提交前自动跑」见 [05-Skills](./05-Skills.md)。

### 用量 / 成本 / 状态

| 命令 | 类型 | 作用 |
|---|---|---|
| `/usage` | 内置 | 会话成本、计划用量上限、活动统计；Pro/Max/Team/Enterprise 还按 skill/subagent/plugin/MCP server 拆分（别名 `/cost`、`/stats`；已印证，Claude 响应中执行不用等） |
| `/usage-credits` | 内置 | 配置用量额度（达上限继续干），原 `/extra-usage` |
| `/upgrade` | 内置 | 开升级页切更高计划档。Enterprise 计划不显示（已印证） |
| `/status` | 内置 | 设置界面状态页（版本/模型/账户/连接，Claude 响应时也能用；已印证） |

### Skills / Plugins / 配置

| 命令 | 类型 | 作用 |
|---|---|---|
| `/skills` | 内置 | 列可用 skills；`t` 按令牌排序，`Space` 切对 Claude/`/`菜单的可见性，`Enter` 存。claude.ai 同步来的 skill 归在 `claude.ai sync` 一组（已印证） |
| `/reload-skills` | 内置 | 重扫 skill/命令目录，让磁盘上新加/改动的 skill 即时可用（v2.1.152+）；新 skill 没出现时先跑它（已印证） |
| `/reload-plugins [--force]` | 内置 | 重载活跃 plugin 应用待生效改动。安装摘要写 `Run /reload-plugins to apply.` 时跑它；重载提示「下一条消息会重读对话」时用 `--force`（mcp 页已印证） |
| `/statusline` | 内置 | 配状态行（描述需求或不带参数自动从 shell 提示配置） |
| `/web-setup` | 内置 | 用本地 `gh` 凭证把 GitHub 账号连到云端会话 |
| `/sandbox` | 内置 | 切 sandbox 模式（仅支持平台） |

### 账号 / 团队 / 界面 / 杂项

| 命令 | 类型 | 作用 |
|---|---|---|
| `/team-onboarding` | 内置 | 从近 30 天用量生成团队入职指南（Pro/Max/Team/Enterprise 还给共享链接） |
| `/theme` | 内置 | 配色主题（含 `auto`、色盲友好、ANSI、自定义）；全屏渲染下响应中执行也立即打开（已印证） |
| `/tui [default\|fullscreen]` | 内置 | 终端 UI 渲染器，`fullscreen` 无闪烁 alt-screen |
| `/scroll-speed` | 内置 | 滚轮速度（仅全屏，JetBrains 终端不可用） |
| `/terminal-setup` | 内置 | 配 Shift+Enter 等终端快捷键（VS Code/Cursor/Windsurf/Alacritty/Zed 等） |
| `/release-notes` | 内置 | 交互式版本选择器看更新日志 |
| `/stickers` | 内置 | 订购 CC 贴纸 |
| `/voice [hold\|tap\|off]` | 内置 | 语音听写（需 Claude.ai 账户） |

### 已移除 / 仅特定环境

| 命令 | 说明 |
|---|---|
| `/vim` | v2.1.92 移除，用 `/config` → 编辑器模式 |
| `/setup-bedrock` | 仅 `CLAUDE_CODE_USE_BEDROCK=1` 可见 |
| `/setup-vertex` | 仅 `CLAUDE_CODE_USE_VERTEX=1` 可见 |
| `/remote-env` | 仅云端会话（`--remote`）可用 |

## 别名速查表（一个命令多个名字）

| 主命令 | 别名 | 备注 |
|---|---|---|
| `/usage` | `/cost`、`/stats` | `/cost` 在新版命令表里单列一行，写明是 `/usage` 的别名 |
| `/clear` | `/reset`、`/new` | |
| `/resume` | `/continue` | |
| `/background` | `/bg` | |
| `/rewind` | `/checkpoint`、`/undo` | |
| `/loop` | `/proactive` | |
| `/teleport` | `/tp` | |
| `/remote-control` | `/rc` | |
| `/config` | `/settings` | |
| `/permissions` | `/allowed-tools` | |
| `/tasks` | `/bashes` | |
| `/bug` | `/share` | v2.1.212 起是独立命令，不再挂在 `/feedback` 下 |
| `/code-review` | `/review` | |
| `/doctor` | `/checkup` | |
| `/desktop` | `/app` | |
| `/mobile` | `/ios`、`/android` | |
| `/exit` | `/quit` | |
| `/list-agents` | `/peers` | 本轮新增 |
| `/schedule` | `/routines` | |
| `/branch` | 无 | `/fork` 是独立命令，不是它的别名 |
| `/feedback` | 无 | `/bug`、`/share` 不再是它的别名 |

## `/` 后面不只有内置命令：四种来源

| 来源 | 命令名形态 | 怎么来的 |
|---|---|---|
| 自写 skill 或 `.claude/commands/` 文件 | `/deploy`、`/frontend:component` | 你或团队写的 Markdown，见 [05-Skills](./05-Skills.md) |
| 插件 skill | `/plugin-name:skill-name` | 启用插件，如 `/mcp-server-dev:build-mcp-server` |
| claude.ai 同步 skill | `/anthropic-skills:<name>`（短名没被占时也可打 `/name`） | 在 claude.ai 账户启用 |
| MCP prompt | `/mcp__<server>__<prompt>` | MCP server 暴露，见下节 |

## MCP prompts（来自 MCP server 的命令）

MCP server 可对外暴露「表现为命令」的 prompts，从已连接的 server 动态发现。命名格式：

```text
/mcp__<server>__<prompt>
```

格式与完整用法以官方 mcp 页「把 MCP prompts 当命令用」一节为准（该节新版原文本轮没拿到）。下面几条是 mcp 页、skills 页 2026-11-23 原文里能确定的：

- **列表会跟着 server 变，但分会话类型。** server 可以在连接期间改自己提供的 tools、prompts、resources，并发 `list_changed` 通知。交互式终端会话里，CC 会向该 server 重新拉取列表，不用重连；`-p` 非交互模式和 Agent SDK 里只刷新工具列表。
- **server 名会进命令名。** 从别的客户端的 `mcpServers` JSON 搬配置时，key 只能用字母、数字、连字符、下划线，否则先改成合法的 server 名。
- **内置 server 名是保留的**：`workspace`、`claude-in-chrome`、`computer-use`、`Claude Preview`、`Claude Browser`。占用了会在加载时被跳过并警告改名；`claude mcp add` 直接报错。
- **server 别叫 `anthropic-skills`。** 它能连上、工具能用，但 prompts 不会出现为命令。在 MCP 配置里改名即可。
- **MCP prompt 可以占住一个短名。** claude.ai 同步 skill 的短名如果被内置命令、捆绑 skill、本地 skill、`.claude/commands/` 文件、插件 skill 或 MCP prompt 占用，同步 skill 只以全名 `/anthropic-skills:<name>` 出现。
- **看状态用 `/mcp`。** 面板在每个已连接 server 旁显示工具数，并标出「声明了 tools 能力却没暴露工具」的 server。用过的远程 server 可能显示 `cached 2h ago · connects on first use · 5 tools`：工具列表来自上个会话的发现缓存，Claude 第一次调用它的工具时才连接，不用你操作。

## ④ 自定义命令（已并入 Skills 体系）

CC 仍兼容 `.claude/commands/*.md`，但官方推荐写成 Skill。skills 页的现行口径：

- 自定义命令已并入 skills，现有 `.claude/commands/` 文件继续可用。
- 并入后最大的变化：**Claude 可以在你不打命令的情况下调用它们**。
- 不想让它自动调：给命令文件的 frontmatter 加 `disable-model-invocation: true`。
- 要带支持文件（脚本等）：转成 skill。把 `.claude/commands/deploy.md` 移到 `.claude/skills/deploy/SKILL.md`，目录名就是命令名，照旧打 `/deploy`。
- 命令文件支持同一套 frontmatter，除了 `name` 和 `paths`。新写优先用 skill。

命令文件的 frontmatter 长这样：

```yaml
---
description: 公众号文章创作命令
argument-hint: <主题关键词>
allowed-tools:
  - Read
  - Write
  - WebSearch
model: sonnet
---
# 任务
主题：$ARGUMENTS
```

命令名规则：`.claude/commands/deploy.md` → `/deploy`；子目录里的文件，把相对 `commands/` 的路径里的 `/` 换成 `:`，`.claude/commands/frontend/component.md` → `/frontend:component`。

## ⑤ 踩坑 / 注意

| 症状 | 原因 | 解法 |
|---|---|---|
| Claude 正在输出，你敲的命令像被吞了 | 默认排队到本轮结束才执行 | 不用重敲。`/status`、`/tasks`、`/usage` 会立即执行；全屏渲染下 `/theme`、`/help` 等对话框命令也立即打开（v2.1.234+） |
| `/` 菜单里找不到 `/heapdump`、`/desktop` | 有的命令藏在菜单里要打全名；有的看平台、计划、环境 | 打全名。`/desktop` 要 macOS 或 x64 Windows + Claude 订阅；`/upgrade` 在 Enterprise 不显示。先 `/status` 看账户和版本 |
| 项目里放了 `usage` skill，`/usage` 跑你的、`/cost` 还是内置的 | 同名规则：你的 skill 替换主命令，但不替换别名 | 别名另写一份，或接受现状。`code-review` 与 `/review` 同理 |
| `/add-dir` 之后，新目录的 `CLAUDE.md`、settings 没生效 | 额外目录只授文件访问，多数 `.claude/` 配置不从那里发现 | skills、commands、agents 是例外，会自动加载；其余配置要生效就把会话整体迁过去：`/cd <path>` |
| `/export 文件名` 报错 | v2.1.327 起拒绝覆盖已存在的文件 | 换个文件名 |
| `/config key=value` 设某项没反应 | 这种写法打不开需要你在面板里确认的设置（如 `autoContinueAtUsageLimit`） | 不带参数开设置界面手动确认；`/config --help` 查可设的键 |
| `/effort ultracode` 重开会话还开着 | `ultracode` 键会持久保存，不像 `max` 只管本会话 | `/effort ultracode off`（v2.1.284+） |
| 报 bug 后没发到 Anthropic | 走第三方 provider 或没有 Anthropic 凭据时，报告只写到本地 | 去 `~/.claude/feedback-bundles/` 取报告自己转发 |
| MCP prompt 命令不出现 | server 名含字母、数字、连字符、下划线以外的字符；或 server 叫了保留名（`workspace`、`claude-in-chrome`、`computer-use`、`Claude Preview`、`Claude Browser`、`anthropic-skills`） | 在 MCP 配置里改 server 名 |
| `-p` 脚本里新加的 MCP prompt 没出现 | 非交互模式下 `list_changed` 通知只刷新工具列表 | 重跑一次会话；交互式终端里才会热更新 prompts |
| 自写命令被 Claude 自动调了 | 自定义命令并入 skills 后，Claude 可以自己调用 | 命令文件 frontmatter 加 `disable-model-invocation: true` |

另外三条口径核对：

- **`$ARGUMENTS` 是单个字符串**，不是 argv 数组——多参数要在命令正文里自己解析（比如让 AI 自己 split）。
- **命令名用英文小写连字符**。目录名或文件名里有零宽空格、`<` 这类字符会直接加载不了；`description` 用中文没问题。
- **YAML 写错不报错**。frontmatter 解析失败时 skill 照样加载，但所有字段都没设——表现为「不自动触发」「工具白名单没生效」。`allowed-tools:` 列表项用 2 空格缩进，别用 Tab。

## 决策指引：这个场景该敲哪个

| 你想要 | 用 | 别用 / 注意 |
|---|---|---|
| 换任务，旧对话留着以后翻 | `/clear` | 同一任务只是上下文满了，用 `/compact` |
| 同一任务、上下文快满 | `/compact`；想定自动触发的水位用 `/autocompact` | 别靠 `/clear` 硬续，任务上下文会一起没 |
| 临时读写另一个目录 | `/add-dir <path>` | 整个会话搬过去用 `/cd <path>` |
| 自己切进副本试新方向 | `/branch` | 原对话 `/resume` 可回 |
| 自己留下，副本去后台跑 | `/fork` | 副本改代码前会自建 worktree |
| 侧面任务，结果回到本对话 | `/subtask` | |
| 整个会话挪到后台、腾出终端 | `/background` | |
| 大改能拆成互不依赖的单元 | `/batch` | 单元之间有依赖就别拆：各单元在隔离 worktree 里各开 PR |
| 审正确性 bug | `/code-review` | 只想清理用 `/simplify` |
| 查安全漏洞 | `/security-review` | |
| PR 的 CI 挂了想自动修 | `/autofix-pr` | 它盯的是当前分支的 PR |
| 配置出问题先自查 | `/doctor`；审计指令文件用 `/doctor prompt-audit` | 运行时问题用 `/debug` |
| 报 bug | `/bug` | 提建议用 `/feedback` |

照着敲的一轮（字段与命令均出自官方命令表）：

```text
/init
/plan fix the auth bug
/context all
/btw 这个仓库用 pnpm 还是 npm？
/code-review high --fix
```

> **最佳实践**：项目特定、长期复用的工作流优先写成 Skill（见 [05-Skills](./05-Skills.md)）；只在「轻量包装一个 prompt」时才用 `.claude/commands/`。
>
> 内置命令完整表见 [`12-命令速查表.md` 第 5.1 节](./12-命令速查表.md#51-内置斜杠命令速查)，自定义命令见 [5.2 节](./12-命令速查表.md#52-自定义命令项目用户级已并入-skills-体系)（`### 5.2 自定义命令（项目/用户级，已并入 Skills 体系）`）。

---

> **参考来源**（均为官方文档）：
>
> - [Claude Code 官方文档 · Commands](https://code.claude.com/docs/en/commands)——2026-08-27 首次核实，2026-11-24 复核（页面抓取于 2026-11-23）。命令、参数、别名、Skill/Workflow 标记照官方命令表。
> - [Claude Code 官方文档 · Skills](https://code.claude.com/docs/en/skills)——2026-11-24 复核：自定义命令并入 skills 的口径、命令名来源、同名解析。
> - [Claude Code 官方文档 · MCP](https://code.claude.com/docs/en/mcp)——2026-11-24 复核：`/mcp` 命令、server 命名限制与保留名、prompts 动态更新。
>
> 表格中的「使用时机」「阶段归类」「决策指引」为本仓库原创说明。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
