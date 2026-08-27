# Routines 与 Desktop 持久调度：关机也在跑

> 配合 [scheduled-tasks](https://code.claude.com/docs/en/scheduled-tasks) + [routines](https://code.claude.com/docs/en/routines) + [desktop-scheduled-tasks](https://code.claude.com/docs/en/desktop-scheduled-tasks) 核实，核实日期 2026-07-07。
>
> 📍 本篇 = Loop Engineering **① 自动触发器** 要素深化（云托管 Routines vs 本机 Desktop 持久调度 + `--resume` 精确范围）。← 回总入口 [README](./README.md)（六要素框架）。

session 内的 `/loop` / `CronCreate` **关终端就停**。要「关机也在跑」，用 **Routines**（Anthropic 云托管）或 **Desktop scheduled task**（本机持久）。这篇讲两者的深度配置 + 持久性模型 + `--resume` 精确范围。

## ① Routines（Anthropic 云托管）

不要求机器开机、不要求 session 开、跨重启持久、**全自治**（无 permission prompt）。

### 三种 trigger

| Trigger | 怎么配 | 最小间隔 | 谁能创建 |
|---|---|---|---|
| **Schedule**（cron） | 网页 UI preset（hourly/daily/weekdays/weekly）或 CLI `/schedule update` | **1 小时**（更频被拒） | 网页 + CLI `/schedule` |
| **API**（HTTP POST） | **只能网页**加（CLI 不能建/撤 token） | 按需 | 仅网页 |
| **GitHub** events | **只能网页**配 | 受 hourly cap 约束 | 仅网页 |

**GitHub events 只支持两大类**（关键边界）：`pull_request`（opened/closed/assigned/labeled/synchronized/...）+ `release`（created/published/edited/deleted）。**官网未列** push / issue / commit_comment / check_run——想听这些还得走 GitHub Actions。

GitHub trigger 可按 PR 字段 filter（全部 AND 匹配）：author / title / body / base branch / head branch / labels / is draft / is merged，算子含 equals / contains / starts with / is one of / **matches regex**（注意 regex 是 **whole-field match**，含 `hotfix` 要写 `.*hotfix.*`；纯子串用 `contains`）。

**session 映射坑**：GitHub-triggered routines **不支持跨 event 复用 session**——两次 PR 更新 = 两个独立 session（省 token 的反模式点）。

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
- `anthropic-beta: experimental-cc-routine-2026-04-01` **必带**（漏了 400）
- body 只一个可选字段 `text`（freeform，最多 65,536 字符，原样塞进 prompt 旁）
- ⚠️ **别在 body 塞 `trigger_id`**（[issue #53581](https://github.com/anthropics/claude-code/issues/53581)：server body validator 当多余字段拒掉），trigger_id 只能在 URL
- **无幂等键**（官网原文）：webhook caller retry 会重复跑，调用方自己加去抖；429 时响应带 `Retry-After`
- 返回 `claude_code_session_url`，浏览器打开可实时看 run / 接管对话；HTTP 200 = session 已创建（不等跑完）

**成功响应**（官网原文）：

```json
{
  "type": "routine_fire",
  "claude_code_session_id": "session_01HJKLMNOPQRSTUVWXYZ",
  "claude_code_session_url": "https://claude.ai/code/session_01HJKLMNOPQRSTUVWXYZ"
}
```

### 权限模型（官网逐字）

> "By default, Claude can only push to branches prefixed with `claude/`. This prevents routines from accidentally modifying protected or long-lived branches. To remove this restriction for a specific repository, enable **Allow unrestricted branch pushes**."

- 默认只能 push `claude/` 开头分支（保护 main/release/长期分支）；开 `Allow unrestricted branch pushes`（per-repo）解除
- **commit 和 PR 挂你的 GitHub user**（官网原文「commits and pull requests carry your GitHub user」）——出问题算你头上
- **autonomous**：跑时没有任何 permission prompt，scope 只能靠「选哪些 repo、哪些 connector、开没开 unrestricted」收

### daily cap / 最小间隔 / connectors / 代码访问

| 项 | 官网口径 |
|---|---|
| **daily cap** | Pro 5 / Max 15 / Team & Enterprise 25（**官网 docs 未给数字，多源一致，存疑 2026-07**，查 `claude.ai/settings/usage` 看实际）；**one-off run 不算 cap**（只消耗订阅额度） |
| **最小间隔** | 1 小时；子小时级 cron（`*/5 * * * *`）直接被拒；runs 轻微 stagger（同 routine 的 stagger offset 是 deterministic 的） |
| **connectors** | 用**云 connector**（绑 claude.ai 账户的），**不是**本地 `claude mcp add` 加的；本地 MCP 想 routine 用，两条路：① 网页加成 cloud connector ② commit 进 repo 根 `.mcp.json`。**默认全带**（要主动减）。支持 Slack/Linear/Drive/GitHub/Notion/Gmail 等；**Sentry/Datadog 不是原生**——走 API trigger |
| **代码访问** | 每次 run 都是 **fresh clone**（从默认分支，不缓存不增量） |

CLI `/schedule` 只能建 schedule trigger；API/GitHub trigger 要在网页配。

## ② Desktop scheduled task（本机）

跑在 Desktop app 进程（不是 daemon、不是 CLI session），跟 manual session 互不干扰。

### 三条创建路

1. **UI**：sidebar → **Routines** → **New routine** → 选 **Local**（⚠️ 别选 Remote，那才是 Routines 云托管）
2. **自然语言**：「set up a daily code review that runs every morning at 9am」→ recurring；「remind me at 3pm tomorrow to check the deploy」→ one-shot
3. **编辑磁盘文件**：`~/.claude/scheduled-tasks/<task-name>/SKILL.md`（YAML frontmatter: name + description + prompt body），下次 run 生效。注意 schedule/folder/model/enabled 不在 SKILL.md 里，得走 UI 或让 Claude 改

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

### 管理

UI 路径：Routines 列表 → 点 task → detail page。能做：Run now / Status toggle（Active/Paused）/ Edit / **Review history**（看每次 run，悬停 skipped 看原因）/ **Review allowed permissions**（撤销 always-allow）/ Delete（带「Also delete files on disk」勾选）。自然语言也能管：「pause my dependency-audit task」。

**杀手锏：`update_scheduled_task` MCP 工具——任务跑时能改自己的 schedule 或 prompt**（官网原文「rescheduling a code review to run earlier when it detects a release branch has been created」）。**Desktop 独有，Routines 没有**。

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
3. **「`claude/` 前缀是 routine 的安全带」**：开了 unrestricted 等于松安全带，PR review 场景慎重——routine 推的 commit 挂**你的** GitHub user。
4. **「GitHub trigger 只听 PR + Release」**：想听 push/issue/check_run → 还得 GitHub Actions。
5. **「resume 续 task 不续进程」**：`--resume` 续的是「未触发 cron task 元数据」，**不是**「跑了一半的 dev server」。

## 参考来源 + 存疑

- 官网：[scheduled-tasks](https://code.claude.com/docs/en/scheduled-tasks) · [routines](https://code.claude.com/docs/en/routines) · [desktop-scheduled-tasks](https://code.claude.com/docs/en/desktop-scheduled-tasks) · [Platform API routines-fire](https://platform.claude.com/docs/en/api/claude-code/routines-fire)
- issues：[#53581](https://github.com/anthropics/claude-code/issues/53581)（trigger_id 400）/ [#55631](https://github.com/anthropics/claude-code/issues/55631)（Windows scheduler 停摆）/ [#63023](https://github.com/anthropics/claude-code/issues/63023)（background agent 静默 kill）/ [#47926](https://github.com/anthropics/claude-code/issues/47926)（跨机器 resume feature request）

**存疑（官网未明列，核实 2026-07）**：daily cap 数字（Pro 5/Max 15/Team 25）、force-push 语义、submodule/secret 访问、重试机制、运行日志保留天数。
