# loop 工程实战：场景、组合与注意事项

> 配合 [scheduled-tasks](https://code.claude.com/docs/en/scheduled-tasks) + [routines](https://code.claude.com/docs/en/routines) + [github-actions](https://code.claude.com/docs/en/github-actions) 核实，核实日期 2026-07-08。
>
> 📍 本篇 = Loop Engineering **① 自动触发器** 要素实战（五种调度原语 + 九场景 + 五组合）。← 回总入口 [README](./README.md)（六要素框架）。

## ① 九大工程场景

| 场景 | 落地 | 示例 |
|---|---|---|
| **PR 陪护 / 自动维护** | 裸 `/loop` 跑内置 maintenance（收尾未完成 → 跟 PR review/CI/冲突 → 没活跑 bug hunt/simplify） | `/loop` |
| **部署 / CI 轮询** | `/loop <间隔> <prompt>` 固定频；PR 静下来用动态 `/loop`（Claude 选 1min–1h）省 token | `/loop 5m check if deployment finished` |
| **PR review 跟进** | 动态 `/loop`：CI 在跑短等、PR 安静长等 | `/loop check CI passed and address review comments` |
| **定时审查（安全/质量/lint）** | `CronCreate` 挂 cron 表达式；或 GH Actions `on.schedule.cron` 拉 `claude -p` | `CronCreate(cron="7 9 * * 1-5", prompt="security review changed files")` |
| **技术债追踪** | `/loop` 定频扫 TODO/FIXME、复杂度告警，写 `CLAUDE_NOTES.md` 跨迭代续 | `/loop every 2h scan new TODO/FIXME, append debt.md` |
| **CI/CD 门禁** | GH Actions 里 `claude -p` 当门禁步；或 Routines `pull_request.opened` 跑 checklist | `claude -p "apply team review checklist"` |
| **巡检 / 健康检查** | `/loop` + Monitor 工具（事件驱动替代轮询，tail 日志按模式触发） | `/loop watch prod logs for ERROR, if >10 in 5min open incident` |
| **文档同步 / changelog** | Routines 周级扫合并 PR 对比 API 变更开 docs PR | `/loop weekly scan merged PRs, open doc-update PRs` |
| **一次性提醒 / 续作** | 自然语言设闹钟，Claude 转 cron 一次性 fire 后自删 | `in 45min check integration tests passed` |

## ② 五种组合模式

| 组合 | 怎么组 | 场景 |
|---|---|---|
| **`/loop` + Subagent** | loop prompt 委托 subagent 干重活（干净会话不污染主 loop），结论回 loop 决策 | 长期 loop + 跨多文件调研 / 批量操作 |
| **`/loop` + Hooks** | loop 触发的写动作走 hooks 后处理（PostToolUse 自动 lint/format/commit） | 每次改动自带工程规范兜底 |
| **`/loop` + MCP** | loop 继承 session 的 MCP 工具；Routines 用 connectors（云）或 `.mcp.json`（提交） | loop 推 Slack/Linear/GitHub；或调 DB MCP 巡检 |
| **`/loop` + `claude -p`** | CI 里 `claude -p` 无头一次性；session 内 `/loop` 循环陪护。互补 | CI 跑夜间批量审查，开发机 loop 陪护当前 PR |
| **`/loop` + Monitor 工具** | 动态 loop 时 Claude 直接用 Monitor：跑后台脚本，stdout 流回，**避免轮询**省 token | tail 日志、盯 build、watch 文件 |

## ③ CronCreate vs /loop（+ Desktop / Routines）

`/loop` 内部就用 `CronCreate`——后者是底层原语，前者是用户态封装：

| 维度 | `CronCreate` | `/loop` |
|---|---|---|
| 输入 | 5 段 cron + prompt + recurring | `[interval] [prompt]` 都可选 |
| 节奏 | 纯定频 | 定频 / 动态自适应 / 内置 maintenance |
| 管理 | 工具调用，8 字符 ID | 自然语言：「cancel the deploy check」 |

**选择**：日常用 `/loop`（自然语言 + 动态 + 维护态）；要精确 cron / 批量 / 脚本编程式创建 → `CronCreate`。

三种「上层调度」对比（官网）：

| 维度 | Cloud（Routines） | Desktop scheduled | `/loop` |
|---|---|---|---|
| 要机器开机 | **否** | 是 | 是 |
| 要 session 开 | **否** | **否** | 是 |
| 跨重启持久 | 是 | 是 | 仅 `--resume`/`--continue` 恢复未过期任务 |
| 本地文件 | 否（fresh clone） | 是 | 是 |
| 权限提示 | 否（自治） | 可配 | 继承 session |
| 最小间隔 | **1 小时** | 1 分钟 | 1 分钟 |

## ④ ScheduleWakeup（动态自调度）

- **官网确认**：省略 interval 的动态 `/loop`，Claude **每次迭代自选 1min–1h 延迟**（build 在跑短等、PR 安静长等），延迟+原因每轮末尾打印；动态模式可直接用 **Monitor 工具**替代轮询；任务完成时可自决不再 schedule next wakeup
- **存疑**：「ScheduleWakeup」这个**底层工具名来自社区源**（Reddit r/ClaudeAI 2.1.101 讨论 + [GitHub issue #67880](https://github.com/anthropics/claude-code/issues/67880)），官网 scheduled-tasks 页未直接点名；动态模式 session 里用户中途插话可能被忽略（已知限制）

> 工程含义：动态 `/loop` + Monitor 是**从「轮询」走向「事件驱动」**的过渡形态，官方推荐用 Monitor 替代死轮询省 token。

## ⑤ 长期运行注意事项（官网核实）

| 维度 | 官网口径 | 工程应对 |
|---|---|---|
| **成本** | 固定 `/loop` 持续烧 token；动态 + Monitor 更省 | 动态替代定频；优先 Desktop/Routines 离散执行 |
| **上下文** | 长 session 上下文膨胀致质量下降 | 重活委托 subagent；定期 `/clear`；状态写文件跨 run 续 |
| **`--resume` 恢复范围** | 恢复**未过期任务**（recurring 7 天内 / one-shot 未到时）；**Background Bash 和 monitor 任务不恢复** | cron task 靠 resume 续；别靠 background bash 跨 session |
| **7 天过期** | recurring 7 天后自动失效（最后 fire 一次再删）；one-shot fire 后自删 | 长期任务到期前 cancel + recreate，或改 Routines/Desktop |
| **session 生命周期** | task 仅在 session 活跃且 idle 时 fire；忙则排队；新会话清空 session-scoped task；关终端 = 停 | 要持久用 Desktop/Routines；本机 tmux 保 session |
| **50 任务/会话上限** | 单会话最多 50 scheduled task | 用 cron 表达式批量表达，别一动作一 task |
| **Jitter** | recurring 最多迟 30min（或间隔一半）；one-shot 整点/半点最多早 90s | 要精确避开 `:00`/`:30`，用 `3 9 * * *` 偏移分钟 |
| **无 catch-up** | 漏掉的 fire 不补，只 idle 时补一次 | 关键任务别只靠 session cron，用 Routines/GH Actions |
| **禁用** | `CLAUDE_CODE_DISABLE_CRON=1` 全关 | CI / 受控环境加这个 env 防误触 |

## ⑥ 和 CI/CD 配合（三条路）

**路 A：`claude -p` + GitHub Actions `on.schedule.cron`**（自管）
```yaml
# .github/workflows/nightly-review.yml
on: { schedule: [{ cron: '0 1 * * *' }] }
jobs:
  review:
    steps:
      - run: claude -p "apply team review checklist to changed files"
```
配 `ANTHROPIC_API_KEY` secret。官方 action：[github-actions](https://code.claude.com/docs/en/github-actions)。

**路 B：Routines GitHub/API trigger**（Anthropic 托管，最省心）
- GitHub trigger `pull_request.opened` → review checklist → inline 评论
- API trigger：CD 部署完 POST `/fire` → smoke check + 扫 error log → go/no-go
- Schedule trigger：周扫合并 PR → docs 更新 PR
- **限制**：routine 只能 push 到 `claude/` 前缀分支（除非开 unrestricted）；最小间隔 1 小时；有 daily run cap

**官网 routine 工程 case**（可搬）：Backlog maintenance（每晚扫 issue 自动 label/assign）、Alert triage（监控超阈 → 拉堆栈 + 关联 commit → 开 draft fix PR）、Deploy verification（CD 完 → smoke + 扫 log → go/no-go）、Docs drift（周扫合并 PR → 开 docs PR）、Library port（merged → port 到另一语言 SDK）。

**路 C：组合**（社区模式）：GH Actions cron 拉起长 session → session 内 `/loop` 跑 30min 处理积压 → 时间到退出。兼顾循环响应性 + 成本可控。

## ⑦ `.claude/loop.md` 模板

**官网规则**：`.claude/loop.md`（项目级，优先）/ `~/.claude/loop.md`（用户级）；纯 Markdown 无强制结构；**只在裸 `/loop`（无 prompt）时生效**；改动下次迭代生效；**超 25,000 字节截断**。

**官网真实示例**（release 分支维护）：
```markdown
Check the `release/next` PR. If CI is red, pull the failing job log,
diagnose, and push a minimal fix. If new review comments have arrived,
address each one and resolve the thread. If everything is green and
quiet, say so in one line.
```

**构造示例（非官方，按官网机制合理组织）**：

技术债巡检 `loop.md`：
```markdown
1. 扫 src/ 下新增 TODO/FIXME/HACK，记到 .claude/debt.md，标 commit hash
2. 复杂度 > 15 的函数追加到 debt.md「重构候选」
3. 当天新增 ≥ 5 条 → 提醒开 issue
4. 不主动改代码，只记录
5. 一句话总结：本轮新增 X 条，累计 Y 条
```

nightly 健康巡检 `loop.md`：
```markdown
- npm audit / pip-audit，新高危漏洞写 security-log.md
- npm outdated，新过期依赖记 deps.md
- 检查 .github/workflows/ 最近失败 run，摘要原因
- 三项都无新发现 → 输出 "all green"
- 不可逆动作（push/delete）不执行
```

## ⑧ CLI `/schedule` 子命令（管云 routine）

> 上面讲的 `/loop` 管 **session 内** task；这里讲的是 `/schedule` 管**云 Routines**（同账户、跨机器持久）。两条命令**别混**。
>
> Routines 的**深度配置**（API trigger 完整 curl、GitHub 事件 + PR 过滤字段、daily cap、connectors、`--resume` 范围）见 [`02-Routines与Desktop持久调度.md`](./02-Routines与Desktop持久调度.md)——本节只补 CLI 入口和故障排除。

**官网口径**（routines 页）：CLI 的 `/schedule` **只能建 schedule trigger**；要加 API / GitHub trigger 得去网页 `claude.ai/code/routines`。三个子命令管已有 routine：

| 子命令 | 作用 |
|---|---|
| `/schedule list` | 列出账户下所有 routine |
| `/schedule update` | 改一个 routine（含 cron 表达式、connectors、prompt） |
| `/schedule run` | 立即触发一次（不等下个 schedule 时间） |

**创建**也能在 CLI 走自然语言：

```
/schedule daily PR review at 9am          # 定期
/schedule tomorrow at 9am, summarize ...  # 一次性（fire 后自动 disable）
/schedule in 2 weeks, open a cleanup PR ...
```

> 注意：`/schedule`（管**云** routine）≠ Desktop app 里的 Local scheduled task（管**本机** task）。后者在 Desktop UI 选 **Local** 建，不是 CLI `/schedule`。详见 [`02-Routines与Desktop持久调度.md`](./02-Routines与Desktop持久调度.md) 第 ② 节。

## ⑨ Routines trigger 速查（指向 02 深化）

三种 trigger 的完整配置都在 **[`02-Routines与Desktop持久调度.md`](./02-Routines与Desktop持久调度.md)**——本文件第 ⑥ 节「路 B」只点到为止，下面是指引：

| 你想做的 | 去哪看 |
|---|---|
| **API 触发**（HTTP POST `/fire`）完整 curl + header + 响应 | [02 第 ① 节「API trigger 完整 curl」](./02-Routines与Desktop持久调度.md#api-trigger-完整-curl官网原文核实) |
| **GitHub 事件**支持哪两类（PR / Release）+ 不支持哪些（push/issue/check_run） | [02 第 ① 节「GitHub events 只支持两大类」](./02-Routines与Desktop持久调度.md) |
| **PR 过滤字段**（author/title/body/base/head/labels/is draft/is merged）+ 运算符（equals/contains/starts with/is one of/matches regex whole-field） | [02 第 ① 节「GitHub trigger 可按 PR 字段 filter」](./02-Routines与Desktop持久调度.md) |
| **daily cap** / 最小间隔 / connectors / fresh clone | [02 第 ① 节末尾表格](./02-Routines与Desktop持久调度.md) |
| **`claude/` 分支前缀** + unrestricted 开关 | [02 第 ① 节「权限模型」](./02-Routines与Desktop持久调度.md) |

## ⑩ 故障排除：`/schedule` 返回 "Unknown command"

> 官网 routines 页「故障排除」节逐条。CLI 在不满足任一要求时会**隐藏** `/schedule`——不是命令坏了，是前置没满足。

| 原因 | 怎么解 |
|---|---|
| **认证用 Console API key 或云提供商**（Bedrock / Vertex / Foundry） | `/schedule` 要 **claude.ai 订阅登录**。shell 里设了 `ANTHROPIC_API_KEY` / `ANTHROPIC_AUTH_TOKEN`，或 `settings.json` 里设了 `apiKeyHelper` → **先删掉**，这些会盖过 claude.ai 登录 |
| **功能标志被禁** | shell 或 `settings.json` 的 `env` 块里设了 `DISABLE_TELEMETRY` / `DO_NOT_TRACK` / `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` / `DISABLE_GROWTHBOOK` → 删掉（这些禁了功能标志获取，`/schedule` 依赖它） |
| **在网页会话里跑 CLI** | 网页 session 不支持 `/schedule`，去 `claude.ai/code/routines` 网页管 |
| **CLI 版本太老**（< v2.1.81） | `claude update` 升级 |

> 兜底：不管 CLI 怎么配，**`claude.ai/code/routines` 网页始终能建和管 routine**。CLI 修不好就直接走网页。

另见官网「Routines 被您的组织的策略禁用」：Team / Enterprise 管理员可在 `claude.ai/admin-settings/claude-code` 关掉 Routines 总开关——这是**服务端组织策略**，本地配置覆盖不了，得找管理员开。

## 参考来源

- [Run prompts on a schedule](https://code.claude.com/docs/en/scheduled-tasks)（/loop + cron 机制权威源）
- [Automate work with routines](https://code.claude.com/docs/en/routines)（Routines 云托管 + `/schedule` 子命令 + 故障排除）
- [Claude Code GitHub Actions](https://code.claude.com/docs/en/github-actions)
- [claude-code CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)（`/loop` v2.1.71 落地）
- [GitHub issue #67880](https://github.com/anthropics/claude-code/issues/67880)（ScheduleWakeup 动态模式已知限制）

> **核实纪律**（核实 2026-07-08）：7 天过期（官网，非部分二手文的 3 天）；`/loop` v2.1.71 落地（changelog）；ScheduleWakeup 工具名来自社区源、官网未直接确认；`--resume` 不恢复 Background Bash / monitor 任务；`/schedule` 需 claude.ai 登录 + CLI ≥ v2.1.81——均以官网为准。
