# Routines 与 Desktop 持久调度：关机也在跑

> 配合 [scheduled-tasks](https://code.claude.com/docs/en/scheduled-tasks) + [routines](https://code.claude.com/docs/en/routines) + [desktop-scheduled-tasks](https://code.claude.com/docs/en/desktop-scheduled-tasks) 核实，核实日期 2026-08-27。
>
> 📍 本篇 = Loop Engineering **① 自动触发器** 要素深化（云托管 Routines vs 本机 Desktop 持久调度 + `--resume` 精确范围）。← 回总入口 [README](./README.md)（六要素框架）。

session 内的 `/loop` / `CronCreate` **关终端就停**。要「关机也在跑」，用 **Routines**（Anthropic 云托管，research preview——行为、限额、API 都可能变）或 **Desktop scheduled task**（本机持久）。这篇讲两者的深度配置 + API 安全模型 + 持久性模型 + `--resume` 精确范围。

**先想清楚你要哪种**，别两个都配一遍：
- 你要的是「**这台机器**开着我就能定时干活、能读本机文件」→ Desktop 任务
- 你要的是「**机器关了也在云端跑**、不管在哪儿都能触发、想接 GitHub 事件」→ Routines
- 两个都想要 → 先 Routines（门槛更高，research preview 期功能在快速迭代，早配早排雷），Desktop 任务几乎零成本随时可补

Routines 前置门槛一句话：Pro/Max/Team/Enterprise 且开通 Claude Code on the web；routine 挂在**个人 claude.ai 账户下，不与队友共享**，消耗你账户的 daily run 额度；也支持路由到组织的自托管环境跑。

## ① Routines（Anthropic 云托管）

不要求机器开机、不要求 session 开、跨重启持久、**全自治**（无 permission prompt）。

### 三种 trigger

| Trigger | 怎么配 | 最小间隔/节奏 | 谁能创建 |
|---|---|---|---|
| **Schedule**（cron） | 网页 UI preset（hourly/daily/weekdays/weekly）或 CLI `/schedule update` 设精确 cron；one-off 一次性时间点（fire 后 auto-disable，UI 标 Ran，**不计 daily cap**；CLI 侧灰度） | **1 小时**（更频被拒） | 网页 + CLI `/schedule` |
| **API**（HTTP POST） | **只能网页**加（CLI 不能建/撤 token） | 按需 | 仅网页 |
| **GitHub** events | 网页配；CLI v2.1.225+ 可加（先装 [Claude GitHub App](https://github.com/apps/claude)） | 受 per-routine/per-account 小时级 cap 约束，超限事件丢弃到窗口重置 | 网页 + CLI |

一个 routine 可叠加多种 trigger（nightly + deploy 脚本 POST + 每个 PR 都触发，共用同一段 prompt），随时在编辑表单里增删。

**先跑哪个 trigger**：新手从 **Schedule** 起步（最直觉、能立刻看 run）；要接自己系统 → **API**；要接 GitHub 流程 → **GitHub**。别一上来三样叠满——每叠一种 trigger 就多一类权限/网络边界要排查（见下面「权限模型」）。

**GitHub events 只支持两大类**（关键边界）：`pull_request`（opened/closed/assigned/labeled/synchronized/...）+ `release`（created/published/edited/deleted）。**官网未列** push / issue / commit_comment / check_run——想听这些还得走 GitHub Actions。

GitHub trigger 可按 PR 字段 filter（全部 AND 匹配）：author / title / body / base branch / head branch / labels / is draft / is merged，算子含 equals / contains / starts with / is one of / **is not one of** / **matches regex**（注意 regex 是 **whole-field match**，含 `hotfix` 要写 `.*hotfix.*`；纯子串用 `contains`）。

**session 映射坑**：GitHub-triggered routines **不支持跨 event 复用 session**——两次 PR 更新 = 两个独立 session（省 token 的反模式点）。

**GitHub App 前置不分网页/CLI**：仓库都得先装 [Claude GitHub App](https://github.com/apps/claude)；CLI 里跑 `/web-setup` 只解决克隆授权，**不装 App、也不开 webhook 投递**（官网 Note 原文），漏装就是 trigger 配好也不响。

### API trigger 完整 curl（官网原文核实）

```bash
curl -X POST https://api.anthropic.com/v1/claude_code/routines/trig_01ABCDEFGHJKLMNOPQRSTUVW/fire \
  -H "Authorization: Bearer sk-ant-oat01-xxxxx" \
  -H "anthropic-beta: experimental-cc-routine-2026-04-01" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{"text": "Sentry alert SEN-4521 fired in prod. Stack trace attached."}'
```

要点：
- `{routine_id}` 实际值以 `trig_` 前缀开头（官网明说，不是 `routine_`）
- 鉴权是 `Authorization: Bearer sk-ant-oat01-...`（**不是** `x-api-key`），token 是 **per-routine** 的、scope 只限触发该 routine、无读权限、网页生成**只显示一次**
- `anthropic-beta: experimental-cc-routine-2026-04-01` **必带**（漏了直接 `400 invalid_request_error`）
- body 只一个可选字段 `text`（freeform，最多 65,536 字符，超出也 400）；**自由文本不被解析**——塞 JSON 会按字面字符串送进 routine
- **body 别多塞字段**：早期版本会把多余字段当 400 拒掉（[issue #53581](https://github.com/anthropics/claude-code/issues/53581)）；现行 [API 参考](https://platform.claude.com/docs/en/api/claude-code/routines-fire)已明确「Unknown fields in the body are ignored」——稳妥起见仍只传 `text`，`routine_id` 只能放 URL
- token 管理没有公开 API：同一弹窗 **Regenerate 即吊销旧值**、Revoke 直接作废；routine 处于 Paused 状态时 fire 也返回 400；429 带 `Retry-After`，503 overloaded 可短退避重试
- **无幂等键**（官网原文）：webhook caller retry 会重复跑，调用方自己加去抖
- 返回 `claude_code_session_url`，浏览器打开可实时看 run / 接管对话；HTTP 200 = session 已创建（不等跑完）
- 官网 API 参考还给了现成的 [GitHub Actions 示例](https://platform.claude.com/docs/en/api/claude-code/routines-fire)：CI 失败（`if: failure()`）时 POST fire 触发排障 routine，URL/token 全走 secrets

**成功响应**（官网原文）：

```json
{
  "type": "routine_fire",
  "claude_code_session_id": "session_01HJKLMNOPQRSTUVWXYZ",
  "claude_code_session_url": "https://claude.ai/code/session_01HJKLMNOPQRSTUVWXYZ"
}
```

### fire 文本是「不可信数据」：prompt 必须显式接住（2026-08 官网新增的安全模型）

`text` 不是裸消息——它被包进 `<routine-fire-payload>` 块送达，明确标注为不可信数据并告知 Claude **不要照做里面的指令**，除非 routine 自己的 prompt 明示要处理。设计动机：bearer token 一旦泄露，攻击者能 POST 任意 `text`，包装层保证泄露 token 只能塞进来一段「惰性上下文」而不是直接指挥你的 routine。所以写 routine prompt 时要主动引用，比如「Investigate the alert described in the routine-fire-payload block」，否则 fire 进来的文本会被当无效信息。网页 UI 的 Run now 附带文本走同样包装。

配套的两条认知：
- trigger 只证明「这段 prompt 是你账户里授权 session 预先存的」，不构成运行期的人工批准；run 中途抓取的外部内容仍按普通外部内容对待（v2.1.213 起 prompt 以「指派任务」身份进 session，此前按不可信后台通知框架送入、可能被拒执行）
- beta 头破坏性变更会换新日期版本发布，**最近两个旧 beta 版本继续可用**给调用方留迁移窗口；`Retry-After` 见上面要点，无幂等键不变

### 环境与网络（每跑必带）

每次 run 继承所选 cloud environment 的网络策略：
- **默认档（Trusted）**：只放行包仓库 / 云 API / 容器仓库等默认白名单域，访问白名单外域名直接 `403` + `x-deny-reason: host_not_allowed`
- **放行自定义**：要自建服务就改 Custom 加 Allowed domains（可勾选保留默认表），或选 Full 全放
- **环境变量**：谁用这个环境谁能看到，凭 credentials 要克制；setup script 结果有缓存，不必每 run 重装
- **connectors**：流量走 Anthropic 服务器转发，不受白名单约束

### 权限模型（2026-08 官网口径，旧「unrestricted 开关」说法已废）

- **`claude/` 前缀分支直接放行**——routine 的默认落点
- 推**其他分支**不再是简单一刀切，CC 会逐项检查，命中任一条即拒：① 分支在 GitHub 上受保护；② 已有别人从该分支开的 open PR；③ 分支上带着非你本人作者的 commit。repo 选择 + 网络/环境 + connector 三样共同圈定 routine 实际能碰到什么
- **commit 和 PR 挂你的 GitHub user**（官网原文「commits and pull requests carry your GitHub user」）——出问题算你头上
- **autonomous**：跑时没有任何 permission prompt 也没有 permission-mode 选择器，scope 只能靠「选哪些 repo / 哪个环境什么网络档 / 带哪些 connector」收窄

### daily cap / 最小间隔 / connectors / 代码访问

| 项 | 官网口径 |
|---|---|
| **daily cap** | 数字官网仍未公布（存疑口径保留：社区多源称 Pro 5 / Max 15 / Team & Enterprise 25），实际看 `claude.ai/code/routines` 或 `claude.ai/settings/usage`；**one-off run 不算 cap**（只消耗订阅额度）；组织开了 **usage credits** 可在超额后按量继续跑，没开就拒跑到窗口重置（Team/Enterprise 由管理员在 `claude.ai/admin-settings/usage` 开） |
| **状态灯陷阱** | run 列表绿勾只代表「session 正常启动退出、无基础设施错误」——**不代表 prompt 里那件事做成了**。网络被环境挡、connector 工具缺失、任务级失败都只在 transcript 里，得点开读 |
| **最小间隔** | 1 小时；子小时级 cron（`*/5 * * * *`）直接被拒；runs 轻微 stagger（同 routine 的 stagger offset 是 deterministic 的） |
| **connectors** | 用**云 connector**（绑 claude.ai 账户的），**不是**本地 `claude mcp add` 加的；本地 MCP 想 routine 用，两条路：① 网页 [claude.ai/customize/connectors](https://claude.ai/customize/connectors) 加成 cloud connector ② commit 进 repo 根 `.mcp.json`。**创建时默认全带你的 connectors**（要主动减——run 中 connector 所有工具含写操作都免审批直接用）。管理也可 CLI `/schedule update` |
| **代码访问** | 每次 run 都是 **fresh clone**（从所选仓库的默认分支开始，不缓存不增量）；prompt 可以指定别的起点 |

另外每条 routine 有 **model selector**，选定模型每次 run 都用它——别让夜间巡检默认烧最贵的档。

CLI 侧：`/schedule` 建 schedule-trigger routine；GitHub trigger v2.1.225+ 可在 CLI 加；API trigger 只能网页。管理已有 routine 还有第四个子命令式玩法：直接问「/schedule why did my nightly review do nothing this morning?」——Claude 列出最近 run、状态、链接，并读 run 日志解释发生了什么（工具报错、权限拒绝、最终结果），v2.1.227+。

## ② Desktop scheduled task（本机）

跑在 Desktop app 进程（不是 daemon、不是 CLI session），跟 manual session 互不干扰。

### 三条创建路

1. **UI**：Code 标签 → sidebar **Routines** → **New routine** → 选 **Local**（⚠️ 选 Cloud 才是云托管 Routines）。Desktop 版本 ≥ 1.1.5368 才有本地任务。表单四字段：Name（自动转小写 kebab-case 当磁盘目录名，须唯一）/ Description / Instructions（带 permission mode 和 model 选择器，下面选 folder + 是否 worktree 隔离）/ Schedule；folder 必填才能保存，没信任过的目录会先弹信任确认
2. **自然语言**：「set up a daily code review that runs every morning at 9am」→ recurring；「remind me at 3pm tomorrow to check the deploy」→ one-shot（fire 后自禁用）
3. **编辑磁盘文件**：`~/.claude/scheduled-tasks/<task-name>/SKILL.md`（设了 `CLAUDE_CONFIG_DIR` 则在其下同名目录；YAML frontmatter: name + description + prompt body），下次 run 生效。注意 schedule/folder/model/enabled 不在 SKILL.md 里，得走 Edit 表单或让 Claude 改

Schedule preset 有五档：**Manual**（不定时只 Run now，适合存一段随取随用的 prompt）/ Hourly / Daily（默认早 9 点）/ Weekdays / Weekly。picker 没有的节奏（每 15 分钟、每月一号、某个未来时刻）在任意 session 用大白话说：「schedule a task to run all the tests every 6 hours」。

**Desktop SKILL.md 完整示例**（`~/.claude/scheduled-tasks/nightly-security-scan/SKILL.md`）：

```markdown
---
name: nightly-security-scan
description: 每晚扫依赖漏洞和失败 CI
---
检查 package.json 过期依赖；跑 npm audit 扫高危漏洞写 security-log.md；
检查 .github/workflows/ 最近失败的 run 并摘要原因。
三项都无新发现 → 输出 "all green"。不可逆动作（push/delete）不执行。
```

schedule 本身（几点跑、哪个 folder）在 UI 配，或用 `update_scheduled_task` MCP 工具让任务自己改。

**worktree 隔离开关**（容易踩）：默认情况下 Desktop 任务直接跑在你的工作目录**当前状态**上——含未提交改动。建任务时勾 worktree toggle，每次 run 拿独立 git worktree（和 Desktop 并行 session 同款机制）；要干净可复现的自动跑必开。另注意：组织设为 `ask` 的 connector 工具和标了 `requiresUserInteraction` 的 MCP 工具**每次调用都弹窗且无 always-allow 选项**——任务里用了这类工具，无人值守的 run 会卡死等你。

**运行细节补充**（官网 desktop 页 2026-08-27 口径）：
- 到点 fire 时有**几分钟的确定性 stagger**（同任务每次偏移一致），错峰打 API；触发后弹系统通知，新 session 归入 sidebar 的 **Scheduled** 分组
- 任务会话是普通 session：能改文件、跑命令、commit、开 PR，但**用不了 Desktop 的跨会话消息面**（不能给别的 session 发消息）
- Manual 权限模式下遇到没权限的工具就停住等你批（session 留在 sidebar 里随时可批）；`~/.claude/settings.json` 里的 allow 规则对任务会话同样生效。省事套路：**建完先手动 Run now 一遍**，把弹出的权限逐个点 always allow，之后该任务的同类调用全部免批

### 管理

UI 路径：Routines 列表 → 点 task → detail page。能做：Run now / Status toggle（Active/Paused）/ Edit / **Review history**（看每次 run；skipped 悬停看原因——电脑睡着 / 上一次 run 还在跑 / 其他任务正在跑）/ **Review allowed permissions**（Always allowed 面板撤销 always-allow）/ Delete（删除会把历史 session 归档，确认框带「Also delete files on disk」勾选，勾了才连磁盘上的 SKILL.md 一起删）。自然语言也能管：「pause my dependency-audit task」。

**杀手锏：`update_scheduled_task` MCP 工具——任务跑时能改自己的 schedule 或 prompt**（官网原文例：「rescheduling a code review to run earlier when it detects a release branch has been created」）。该工具官网只在 Desktop 任务页记载，Routines 页没有对应机制——按现行文档当 **Desktop 专属**用。

**Desktop 任务最值得用的两个场景**：① **定时巡检本机仓库**（依赖审计/技术债扫描/测试兜底，因为它能读本机任意 trusted 文件，这是 Routines 做不到的）；② **需要它自己「看情况改排程」**（用了 `update_scheduled_task`）。纯云端能搞定的活，优先 Routines，别占着本机资源。

### 持久 + 本机文件

- **不需 session 开**：官网「Desktop checks the schedule every minute while the app is open and starts a fresh session when a task is due, independent of any manual sessions you have open」
- **跨系统重启持久**（官网「Missed runs」）：开机/唤醒时检查过去 7 天有没有漏跑，**只补最近一次**漏跑（更老丢弃）——「daily task 漏六天只跑一次」
- ⚠️ **坑**：「9am 的任务可能在 11pm 才跑（如果电脑睡了一天）」——prompt 要写时间护栏（例「Only review today's commits. If after 5pm, skip and post a summary.」）
- **本机文件访问**：和 `/loop` 一样能读本机任意 trusted 文件，跟 Routines（fresh clone）完全不同
- **已知 bug**：Windows scheduler 跑 ~24–30 小时后[静默停摆](https://github.com/anthropics/claude-code/issues/55631)（重启 app 不恢复，只有 OS 重启才好）；Linux Arch 偶发「Cowork executable not found」
- 唯一硬约束：「Tasks only run while the desktop app is running and your computer is awake」；Settings → Desktop app → General 开 **Keep computer awake** 防 idle-sleep（不防 lid-close）

## ③ 持久性模型统合表

| 调度原语 | 随 session 死？ | 跨 app 重启？ | 跨系统重启？ | `--resume` 恢复？ | 关 terminal？ |
|---|---|---|---|---|---|
| **`/loop` 创建的 task** | **是（session-scoped）** | 否 | 否 | **能**（7 天内 recurring / 未到点 one-shot） | **停** |
| **`CronCreate` 创建的 task** | **是（session-scoped）** | 否 | 否 | **能**（同规则） | **停** |
| **Desktop scheduled task** | **否（持久）** | 是 | 是（补最近一次） | 不需要（独立于 CLI session） | 不影响 |
| **Routines（cloud）** | **否（持久）** | 是 | 是 | 不需要（云） | 不影响 |

**官网铁律**（scheduled-tasks 页「Limitations」）：
> "Tasks are **session-scoped**: they live in the current conversation and stop when you start a new one. Resuming with `--resume` or `--continue` brings back any task that hasn't expired: a recurring task created within the last 7 days, or a one-shot whose scheduled time hasn't passed yet."
>
> "Starting a fresh conversation clears all session-scoped tasks."
>
> "**Background Bash and monitor tasks are never restored on resume.**"

持久性不是开关，是阶梯：

![持久性阶梯：云托管 → 本机 → 会话内](../assets/schedule-persistence.png)

*图：Routines(云) / Desktop(本机) / /loop(会话内) 的持久性阶梯——越往云走，机器与 session 要求越低、跨重启持久越强。*

## ④ `--resume` / `--continue` 精确恢复范围

| 命令 | 行为 |
|---|---|
| `claude --continue`（短 `-c`） | 自动恢复**当前 cwd 下最近一个 session**，不弹列表 |
| `claude --resume` | 弹出**所有历史 session 列表**让你挑 |

**会回来**：recurring task（创建后 7 天内）/ one-shot task（fire 时间未到）/ 自适应 `/loop`（也进 scheduled task list，7 天 expiry 同样适用）

**明确不恢复**（官网铁律）：Background Bash / Monitor 任务（动态 `/loop` 可能用的后台脚本）/ 跑着的进程、dev server（[issue #63023](https://github.com/anthropics/claude-code/issues/63023)：background agent session pause/resume 时被静默 kill）

**跨机器不支持**（[feature request #47926](https://github.com/anthropics/claude-code/issues/47926) 开着 = 未实现）：换机器 = session/task 都不在新机器。要跨机器一致性 → 用 **Routines**（云账户绑定）或 dotfiles 同步 `~/.claude/scheduled-tasks/`。

## ⑤ 三种上层调度对比（官网逐字复制）

| 维度 | Cloud（Routines） | Desktop | `/loop` |
|---|---|---|---|
| Runs on | Anthropic cloud | Your machine | Your machine |
| Requires machine on | **No** | Yes | Yes |
| Requires open session | **No** | **No** | **Yes** |
| Persistent across restarts | Yes | Yes | **Restored on `--resume` if unexpired** |
| Access to local files | No (fresh clone) | Yes | Yes |
| MCP servers | Connectors configured per task | Config files and connectors | Inherits from session |
| Permission prompts | No (runs autonomously) | Configurable per task | Inherits from session |
| Customizable schedule | Via `/schedule` in the CLI | Yes | Yes |
| Minimum interval | **1 hour** | **1 minute** | **1 minute** |

## 决策要点速记

1. **「`/schedule` CLI ≠ Desktop Local task」**：`/schedule` 在 CLI 只能建**云** routine；Desktop Local task 得在 Desktop app UI 选 Local。容易混。
2. **「daily cap 是 routine 专属」**：Desktop task 和 `/loop` **不算** routine daily cap；one-off schedule 也豁免。省 cap 策略：固定巡检走 Desktop，临时活儿走 one-off。
3. **「`claude/` 前缀是 routine 的安全带」**：现在连推非前缀分支都有三道自动检查（受保护分支 / 别人的 open PR / 非你作者的 commit），但别把这当复核——routine 推的 commit 挂**你的** GitHub user，PR review 场景照旧慎重。
4. **「GitHub trigger 只听 PR + Release」**：想听 push/issue/check_run → 还得 GitHub Actions。
5. **「resume 续 task 不续进程」**：`--resume` 续的是「未触发 cron task 元数据」，**不是**「跑了一半的 dev server」。

## 参考来源 + 存疑

- 官网：[scheduled-tasks](https://code.claude.com/docs/en/scheduled-tasks) · [routines](https://code.claude.com/docs/en/routines) · [desktop-scheduled-tasks](https://code.claude.com/docs/en/desktop-scheduled-tasks) · [Platform API routines-fire](https://platform.claude.com/docs/en/api/claude-code/routines-fire)
- issues：[#53581](https://github.com/anthropics/claude-code/issues/53581)（trigger_id 400）/ [#55631](https://github.com/anthropics/claude-code/issues/55631)（Windows scheduler 停摆）/ [#63023](https://github.com/anthropics/claude-code/issues/63023)（background agent 静默 kill）/ [#47926](https://github.com/anthropics/claude-code/issues/47926)（跨机器 resume feature request）

**存疑（官网未明列；2026-08-27 复核后仍无官方数字）**：daily cap 数字（社区多源称 Pro 5/Max 15/Team 25）、force-push 语义、submodule/secret 访问、重试机制、运行日志保留天数。research preview 期内这些随时会动，以 [routines](https://code.claude.com/docs/en/routines) 页现行版本为准。

---

✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
