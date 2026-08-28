# Commands / 斜杠命令（Slash Commands）

> CC 输入框里打 `/` 开头的命令，相当于 CC 的「快捷菜单」——固定操作一键触发；本文件按**工作流阶段**速查 + 高频命令清单。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md) | Skills 见 [05-Skills](./05-Skills.md)
>
> 对照 [code.claude.com/docs/en/commands](https://code.claude.com/docs/en/commands)（原 slash-commands 页已并入 commands 与 skills 两页）核实，核实日期 **2026-08-27**；CC 版本以官方为准。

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

---

## 按工作流阶段查命令（官网核心视角）

> 官网按「会话生命周期」组织命令，下面六个阶段覆盖日常绝大多数用法。

### 阶段 1 · 首次接入项目

| 命令 | 作用 |
|---|---|
| `/init` | 生成启动器 `CLAUDE.md`（设 `CLAUDE_CODE_NEW_INIT=1` 走交互式，顺带引导 skills/hooks/个人 memory） |
| `/memory` | 完善 `CLAUDE.md`，开关 auto-memory，查看自动记忆条目 |
| `/mcp` | 配置项目需要的 MCP server 与 OAuth |
| `/agents` | 配置项目子代理（v2.1.198+ 提示改用 `/agents` 让 Claude 创建，或直接编辑 `.claude/agents/`） |
| `/permissions` | 设置工具的允许/询问/拒绝规则（别名 `/allowed-tools`） |
| `/add-dir <path>` | 给当前会话临时加一个工作目录。官方口径：权限上「额外目录只授文件访问、不授配置发现」，但 skills/commands/subagents 是例外——会自动加载该目录的 `.claude/skills/`、`.claude/commands/`、`.claude/agents/`；CLAUDE.md 默认不加载（要加载设 `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1`）；settings 里的 `permissions.additionalDirectories` 则纯文件访问、啥配置都不加载 |

### 阶段 2 · 任务进行中

| 命令 | 作用 |
|---|---|
| `/plan [描述]` | 大改动前进 Plan Mode，可带任务直接开干（如 `/plan fix the auth bug`） |
| `/model [模型]` | 切模型并存为新会话默认；行上按 `s` 仅本次切换 |
| `/effort [level\|auto\|status]` | 调推理工作量：`low`~`xhigh`、`max`、`ultracode`、`auto`，`status` 打印当前档位（`max`/`ultracode` 仅本会话；无参数开滑块；立即生效） |
| `/advisor [模型\|off]` | 开/关 advisor：任务关键点让第二个模型给建议（`opus`/`sonnet`/`fable` 或完整模型 ID；无参数开选择器；需 v2.1.98+） |
| `/context [all]` | 彩色网格看上下文占用，给出优化建议；`all` 展开明细 |
| `/compact [说明]` | 总结当前对话释放上下文（与 `/clear` 区别：保持同一对话继续） |
| `/btw <问题>` | 提个不进对话历史的快问快答 |
| `/goal [条件\|clear]` | 设定「持续干到达标为止」的目标；`clear`/`stop`/`off` 提前取消 |
| `/cd <path>` | 把本会话迁到新工作目录（保留 prompt 缓存，新目录 `CLAUDE.md` 追加而非重建；v2.1.169+。临时加目录不改会话用 `/add-dir`） |
| `/focus` | 焦点视图：只看最后一问 + 工具调用摘要 + 最终答（仅全屏渲染） |

### 阶段 3 · 并行运行工作

| 命令 | 作用 |
|---|---|
| `/agents` | 管理子代理（委派侧面任务） |
| `/tasks` | 列出当前会话后台在跑的东西（别名 `/bashes`） |
| `/background [提示]` | 把整个会话分离成后台 agent 跑，腾出终端（别名 `/bg`，用 `claude agents` 监视） |
| `/branch [name]` | 在当前点给对话开分支，自己切进去试新方向，原对话 `/resume` 可回 |
| `/fork [指令]` | **把当前对话复制成一个独立后台会话**（agent view 里排队），本会话继续干活；带提示词则副本立刻开跑（副本改代码前会被告知自建 worktree）。和 `/subtask` 的区别见下 |
| `/subtask <任务>` | 派一个**继承完整对话的分叉子代理**（forked subagent），后台跑侧面任务、结果回灌**本对话**——v2.1.212+；v2.1.161~2.1.211 上这个功能就叫 `/fork`（关掉 agent view 后 `/subtask` 不可用，`/fork` 保留分叉子代理行为） |
| `/batch <指令>` | **__Skill__** 跨代码库的大规模并行改造：研究→拆成 5~30 个独立单元→审批→每个单元在隔离 worktree 起一个后台子代理，各自实现+测试+开 PR（如 `/batch migrate src/ from Solid to React`） |

### 阶段 4 · 发布前

| 命令 | 作用 |
|---|---|
| `/diff` | 交互式 diff 查看器：左右切「整 git diff / 单轮 diff」，上下翻文件 |
| `/code-review [low\|medium\|high\|xhigh\|max\|ultra] [--fix] [--comment] [目标]` | **__Skill__** 审 diff 查正确性 bug + 重用/简化/效率清理；`--fix` 应用、`--comment` 发 PR 内联评论、`ultra` 跑云上多代理深度审查 |
| `/ultrareview [PR]` | 云沙箱里跑深度多代理审查（Pro/Max 含 3 次免费；现推荐用 `/code-review ultra`，本命令保留为别名） |
| `/simplify [目标]` | **__Skill__** 只做清理（重用/简化/效率/抽象层级）并应用，不查 bug（查 bug 用 `/code-review`） |
| `/review [level] [--fix] [--comment] [PR#\\|分支\\|路径]` | **v2.1.223 起是 `/code-review` 的别名**（同 effort 档位与 flags，如 `/review 1234`）；v2.1.223 之前才是独立的「单遍只读 GitHub PR 审查」命令。云上深审用 `/code-review ultra` |
| `/security-review` | 审当前分支待提交改动的安全漏洞（注入、鉴权、数据泄露等） |

### 阶段 5 · 会话之间

| 命令 | 作用 |
|---|---|
| `/clear [name]` | 开新对话、空上下文（保留项目 memory）；旧对话在 `/resume` 里（别名 `/reset`、`/new`） |
| `/resume [session]` | 按 ID/名恢复对话或开会话选择器；v2.1.144+ 后台会话也列出（别名 `/continue`） |
| `/rewind` | 把对话和/或代码回滚到检查点，或从某条消息开始总结（别名 `/checkpoint`、`/undo`） |
| `/teleport` | 把网络版 Claude Code 会话拉进本终端（别名 `/tp`，需 claude.ai 订阅） |
| `/remote-control` | 让本会话可从 claude.ai 远程控制（别名 `/rc`） |
| `/export [文件名]` | 把当前对话导出纯文本（带文件名直接写文件） |
| `/recap` | 按需生成当前会话一行摘要（区别于「离开后自动摘要」） |
| `/rename [name]` | 重命名当前会话（不带名则自动生成） |

### 阶段 6 · 出问题时

| 命令 | 作用 |
|---|---|
| `/rewind` | 回滚到检查点（同上，也用于「改坏了想退」） |
| `/doctor` | 全身体检：重复安装、PATH、解析不了的 settings、没用上的 skills/MCP/plugin 相对上下文成本、慢 hook，还能瘦身 CLAUDE.md 并把常驻指导迁成 skill。**v2.1.205 起是捆绑 skill**：先报告发现、确认后才改；旧版是只读诊断屏+按 `f` 交 Claude 修。终端直接跑 `claude doctor` 可不开会话做只读检查（别名 `/checkup`） |
| `/debug [描述]` | **__Skill__** 开本会话调试日志并排查（默认关闭，从执行点起开始捕获） |
| `/feedback [报告]` | 提反馈/报 bug/分享对话（别名 `/bug`、`/share`） |
| `/heapdump` | 写 JS 堆快照+内存分解到桌面，排查高内存。**藏在菜单里的命令**——输入部分名字不显示，必须打全名才运行（`.heapsnapshot` 含完整对话与凭据，别外发） |

---

## 别名速查表（一个命令多个名字）

| 主命令 | 别名 |
|---|---|
| `/clear` | `/reset`、`/new` |
| `/resume` | `/continue` |
| `/branch` | 无别名。注意：**`/fork` 现在是独立命令**（复制对话成后台会话），不再是 `/branch` 的别名；分叉子代理用 `/subtask` |
| `/review` | `/code-review` 的别名（v2.1.223+） |
| `/background` | `/bg` |
| `/rewind` | `/checkpoint`、`/undo` |
| `/loop` | `/proactive` |
| `/teleport` | `/tp` |
| `/remote-control` | `/rc` |
| `/usage` | `/cost`、`/stats` |
| `/config` | `/settings` |
| `/permissions` | `/allowed-tools` |
| `/tasks` | `/bashes` |
| `/feedback` | `/bug`、`/share` |
| `/desktop` | `/app` |
| `/exit` | `/quit` |

---

## 其它高频命令（按类别）

### 推理与模式

| 命令 | 作用 |
|---|---|
| `/effort [level\|auto\|status]` | 模型工作量档位（`max`/`ultracode` 仅本会话；`auto` 回默认） |
| `/fast [on\|off]` | 切快速模式 |
| `/plan [描述]` | 进 Plan Mode |
| `/sandbox` | 切 sandbox 模式（仅支持平台） |

### 计划 / 自动化 / 调度

| 命令 | 作用 |
|---|---|
| `/ultraplan <提示>` | 在 ultraplan 会话起草计划，浏览器审阅，再远程执行或回送终端 |
| `/loop [间隔] [提示]` | **__Skill__** 会话开着时重复跑某个提示；省略间隔则自动配速，省略提示则跑维护检查或 `.claude/loop.md`（如 `/loop 5m check if the deploy finished`；别名 `/proactive`） |
| `/schedule [描述]` | 创建/更新/列出/运行 routines（跑在 Anthropic 托管的云上，对话式引导；别名 `/routines`） |
| `/workflows` | 打开 workflow 进度视图：看/暂停/恢复/保存运行中和已完成的 workflow |
| `/autofix-pr [提示]` | 起一个网络版会话盯当前分支 PR，CI 失败或 reviewer 评论时自动推修（需 `gh` CLI + 网络版权限） |

### 运行与验证（v2.1.145+）

| 命令 | 作用 |
|---|---|
| `/run` | **__Skill__** 启动并驱动项目 app，在真实运行的应用里看改动生效（不只是过测试） |
| `/verify` | **__Skill__** 构建+运行+观察结果，确认改动按预期工作（不靠测试或类型检查） |
| `/run-skill-generator` | **__Skill__** 为 `/run`、`/verify` 生成项目专属 skill（教它们怎么 build/launch/drive） |

### 复制 / 导出 / 摘要

| 命令 | 作用 |
|---|---|
| `/copy [N]` | 复制最后第 N 条助手回复到剪贴板；有代码块时弹选择器；按 `w` 写文件（SSH 下好用） |
| `/export [文件名]` | 导出当前对话纯文本 |
| `/recap` | 一行摘要当前会话 |
| `/insights` | 分析你的 CC 会话报告：项目领域、交互模式、摩擦点 |

### 设计系统 / 数据可视化

| 命令 | 作用 |
|---|---|
| `/design-login` | 用 claude.ai 账户为 `/design-sync` 授权设计系统访问 |
| `/design-sync [名称]` | **__Skill__** 把仓库的 React 设计系统转成并上传到 Claude Design，让设计产出用你真实组件（首次全量验证，大仓库可能数小时；Bedrock/Vertex/Foundry 上不可用） |
| `/dataviz [请求]` | **__Skill__** 图表/图形/仪表盘设计指导：Claude 选图表类型、按角色配色、跑色盲安全与对比度脚本、应用标记/交互/无障碍规则（v2.1.198+） |

### 用量 / 成本 / 升级

| 命令 | 作用 |
|---|---|
| `/usage` | 会话成本、计划用量上限、活动统计；Pro/Max/Team/Enterprise 还按 skill/subagent/plugin/MCP server 拆分（别名 `/cost`、`/stats`） |
| `/usage-credits` | 配置用量额度（达上限继续干），原 `/extra-usage` |
| `/upgrade` | 开升级页切更高计划档 |

### Skills / Plugins / MCP / 配置

| 命令 | 作用 |
|---|---|
| `/skills` | 列可用 skills；`t` 按令牌排序，`Space` 切对 Claude/`/`菜单的可见性，`Enter` 存 |
| `/reload-skills` | 重扫 skill/命令目录，让磁盘上新加/改动的 skill 即时可用（v2.1.152+） |
| `/reload-plugins [--force]` | 重载活跃 plugin 应用待生效改动（会改 MCP 工具加载则需 `--force`） |
| `/plugin [子命令]` | 管理 plugin（`list`/`install`/`enable`/`disable` 等） |
| `/claude-api [migrate\|managed-agents-onboard]` | **__Skill__** 加载 Claude API 参考（Python/TS/Java/Go/Ruby/C#/PHP/cURL + Managed Agents），代码 import `anthropic`/`@anthropic-ai/sdk` 时自动激活；`migrate` 升级旧 API 代码到新模型 |
| `/fewer-permission-prompts` | **__Skill__** 扫描历史里常见的只读 Bash/MCP 调用，往 `.claude/settings.json` 加白名单减少权限弹窗 |
| `/deep-research <问题>` | **__Workflow__** 多轮 web 搜索 → 抓源交叉核对 → 生成带引用的报告 |
| `/mcp [reconnect <server>\|enable\|disable [<server>\|all]]` | 管 MCP server 连接与 OAuth |
| `/hooks` | 看工具事件的 hook 配置 |
| `/config [key=value ...]` | 开设置界面；v2.1.181+ 可直接传 `key=value`（如 `/config thinking=false`），v2.1.182+ 支持命名简写（如 `/config theme=dark`）；`/config --help` 列全部可设项（别名 `/settings`） |
| `/permissions` | 工具权限的允许/询问/拒绝规则（别名 `/allowed-tools`） |
| `/keybindings` | 打开/创建快捷键配置文件 |
| `/statusline` | 配状态行（描述需求或不带参数自动从 shell 提示配置） |

### 账号 / 多端 / 集成

| 命令 | 作用 |
|---|---|
| `/login`、`/logout` | 登录/登出 Anthropic 账户 |
| `/desktop`（`/app`） | 当前会话转桌面 app 继续（macOS/Windows，需订阅） |
| `/mobile`（`/ios`、`/android`） | 显二维码下载 Claude 移动 app |
| `/remote-control`（`/rc`） | 本会话允许 claude.ai 远程控制 |
| `/teleport`（`/tp`） | 把网络版会话拉进本终端 |
| `/ide` | 管理 IDE 集成并显示状态 |
| `/install-github-app` | 装 Claude GitHub App + 配 Actions 工作流/secrets |
| `/install-slack-app` | 装 Claude Slack app |
| `/web-setup` | 用本地 `gh` 凭证把 GitHub 账号连到网络版 |
| `/chrome` | 配 Claude in Chrome |
| `/team-onboarding` | 从近 30 天用量生成团队入职指南（Pro/Max/Team/Enterprise 还给共享链接） |

### 界面 / 杂项

| 命令 | 作用 |
|---|---|
| `/theme` | 配色主题（含 `auto`、色盲友好、ANSI、自定义） |
| `/color [颜色\|default]` | 本会话提示栏颜色（`red/blue/green/yellow/purple/orange/pink/cyan`） |
| `/tui [default\|fullscreen]` | 终端 UI 渲染器，`fullscreen` 无闪烁 alt-screen |
| `/focus` | 焦点视图 |
| `/status` | 设置界面状态页（版本/模型/账户/连接，Claude 响应时也能用） |
| `/scroll-speed` | 滚轮速度（仅全屏，JetBrains 终端不可用） |
| `/terminal-setup` | 配 Shift+Enter 等终端快捷键（VS Code/Cursor/Windsurf/Alacritty/Zed 等） |
| `/powerup` | 动画演示的快速交互式功能课 |
| `/release-notes` | 交互式版本选择器看更新日志 |
| `/passes` | 送朋友一周免费 CC（仅合格账户） |
| `/stickers` | 订购 CC 贴纸 |
| `/radio` | 浏览器开 Claude FM lo-fi 电台 |
| `/voice [hold\|tap\|off]` | 语音听写（需 Claude.ai 账户） |
| `/privacy-settings` | 隐私设置（仅 Pro/Max） |
| `/exit`（`/quit`） | 退出；附加到后台会话时则分离（会话继续跑） |
| `/stop` | 停止当前后台会话（仅附加时可用；记录/worktree 保留；分离用 `/exit` 或 `←`） |

### 已移除 / 仅特定环境

| 命令 | 说明 |
|---|---|
| `/pr-comments [PR]` | v2.1.91 移除，直接问 Claude 看 PR 评论 |
| `/vim` | v2.1.92 移除，用 `/config` → 编辑器模式 |
| `/setup-bedrock` | 仅 `CLAUDE_CODE_USE_BEDROCK=1` 可见 |
| `/setup-vertex` | 仅 `CLAUDE_CODE_USE_VERTEX=1` 可见 |
| `/remote-env` | 仅网络会话（`--remote`）可用 |

---

## 内置 Skill vs 内置命令（看标记就知道）

- 官网命令表里标 **Skill** 的是**捆绑 skill**——和自写 skill 同机制（一个 prompt 交给 Claude，Claude 也可在相关时**自动调用**）。
- 没标的是**内置命令**，逻辑写死在 CLI 里。另有少量条目标 **Workflow**——捆绑动态工作流（如 `/deep-research`），后台 fan-out 多子代理；`/deep-research` 与 `/verify` 只能手动触发（旧版允许 Claude 自动跑）。
- 本仓库标了 `__Skill__` 的命令：`/batch`、`/claude-api`、`/code-review`、`/dataviz`、`/debug`、`/deep-research`（workflow）、`/design-sync`、`/doctor`（v2.1.205+）、`/fewer-permission-prompts`、`/loop`、`/run`、`/run-skill-generator`、`/simplify`、`/verify` 等。

## MCP prompts（来自 MCP server 的命令）

MCP server 可对外暴露「表现为命令」的 prompts，命名格式：

```
/mcp__<server>__<prompt>
```

从已连接 server 动态发现。详见官网 [MCP prompts](https://code.claude.com/docs/zh-CN/mcp) 章节。

---

## ④ 自定义命令（已并入 Skills 体系）

CC 仍兼容 `.claude/commands/*.md`，但官方推荐写成 Skill。命令文件的 frontmatter 长这样：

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

## ⑤ 踩坑 / 注意

- **同名字怎么解（官网现行规则）**：个人级盖项目级、企业级盖个人级；本地 skill 可**顶掉同名的捆绑 skill，但顶不掉它的别名**（自写 `code-review` 占住 `/code-review`，但 `/review` 永远是官方那个）；skill 与 `.claude/commands/` 同名时 skill 优先；内置命令和捆绑 skill 的名字对 claude.ai 同步下来的 skill 是保留名——撞名直接跳过不装。
- **`$ARGUMENTS` 是单个字符串**，不是 argv 数组——多参数要在命令正文里自己解析（比如让 AI 自己 split）。
- **命令名建议用英文**（避免某些版本的编码问题）；`description` 用中文没问题。
- **子目录命令用命名空间调用**：`.claude/commands/dev/code-review.md` → `/dev:code-review`。
- **YAML 缩进错会解析失败**：`allowed-tools:` 列表项必须 2 空格缩进，别用 Tab。
- **`/clear` vs `/compact`**：`/clear` 开新对话留旧的给 `/resume`；`/compact` 是同一对话内总结释放、继续干。
- **`/branch` vs `/fork` vs `/subtask`**：`/branch` 是你**自己切进副本**试新方向（原对话 `/resume` 可回）；`/fork` 是**把对话复制成独立后台会话**（agent view 接管）；`/subtask` 才是**分叉子代理干侧面活、结果回灌本对话**（v2.1.212+）。

> **最佳实践**：项目特定、长期复用的工作流优先写成 Skill（见 [05-Skills](./05-Skills.md)）；只在「轻量包装一个 prompt」时才用 `.claude/commands/`。
>
> 内置命令完整表见 [`12-命令速查表.md` 第 5.1 节](./12-命令速查表.md#51-内置斜杠命令速查)，自定义命令见 [5.2 节](./12-命令速查表.md#52-自定义命令项目用户级已并入-skills-体系)（`### 5.2 自定义命令（项目/用户级，已并入 Skills 体系）`）。

---

> **参考来源**：[Claude Code 官方文档 · 命令](https://code.claude.com/docs/en/commands)（对照核实日期 **2026-08-27**）。命令、参数、别名、Skill/Workflow 标记、MCP prompts 命名格式均照官方；表格中的「使用时机」「类别归类」为本仓库原创说明。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
