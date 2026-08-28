# loop 工程实战：场景、组合与注意事项

> 配合 [scheduled-tasks](https://code.claude.com/docs/en/scheduled-tasks) + [routines](https://code.claude.com/docs/en/routines) + [github-actions](https://code.claude.com/docs/en/github-actions) + [goal](https://code.claude.com/docs/en/goal) + [channels](https://code.claude.com/docs/en/channels) + [tools-reference](https://code.claude.com/docs/en/tools-reference) 核实，核实日期 2026-08-27。
>
> 📍 本篇 = Loop Engineering **① 自动触发器** 要素实战（五种调度原语 + `/goal` 条件循环 + 九场景 + 五组合）。← 回总入口 [README](./README.md)（六要素框架）。

## ① 九大工程场景

先别急着看命令，对号入座：你现在最想让它「替你盯着」的是哪件事？是 PR 没人管，还是部署结果没人看，还是技术债没人理？下表按「你想干嘛」排，找到你的场景，直接用对应的落地写法。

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

**别贪多，一次先组一个**：新手从「`/loop` + Hooks」或「`/loop` + Subagent」里挑一个上手，跑顺了再加别的。组合是乘法不是加法，三个一起上，出问题你分不清是哪个环节。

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

五者的归属域差异，一眼看全：

![五种调度原语的归属域对比](../assets/loop-schedule-domains.png)

*图：五种调度原语归属域对比——要开机 / 要 session / 跨重启持久 / 最小间隔四项差异；会话内 /loop 短命，持久得靠 Desktop / Routines / CI。*

## ④ ScheduleWakeup 与动态自调度（2026-08-27 已获官网正名）

- **省略 interval = 动态模式**：Claude 每轮迭代后**自选 1min–1h 延迟**——build 在跑短等、PR 安静长等，延迟和理由每轮末尾打印。底层工具 `ScheduleWakeup` 现已写进官网 [tools-reference](https://code.claude.com/docs/en/tools-reference)：每轮末尾由 Claude 调用它挑下一轮时间，「你不会直接调它」；要结束循环 Claude 调它时带 `stop: true`（需 v2.1.202+），挂起的 wakeup 会出现在 Stop hook 输入的 `session_crons` 字段里
- **兜底规则（官网）**：某轮既没 reschedule 也没 stop → CC 自动安排一个约 20 分钟后的 fallback wakeup（兜底唤醒：给「忘了排下一轮、也没说要结束」的循环一个保底续命机会），那轮再不续就结束循环
- **边界**：ScheduleWakeup 在 Amazon Bedrock / Claude Platform on AWS / Google Cloud Agent Platform / Microsoft Foundry 上不可用——这些平台「prompt 无 interval」退化成固定 schedule（见 §⑤）；jitter 规则对动态 loop 不生效，但 7 天过期照样生效
- **中途插话可能被忽略**的已知限制仍然存在（[issue #67880](https://github.com/anthropics/claude-code/issues/67880)）
- 停 `/loop`：等待下次迭代时按 `Esc` 清掉 pending wakeup 即可；你用自然语言手动排的 task 不受 `Esc` 影响，得单独 cancel

### 盯事件别死轮询：Monitor 工具与 Channels

| 手段 | 官网口径 | 适用 |
|---|---|---|
| **Monitor 工具** | 后台跑一条命令（或开 WebSocket），**stdout 每行流回当事件**，Claude 中途插话响应；权限走 Bash 同款 allow/deny；`timeout_ms` 到点收工，`persistent` 可长挂；Bedrock 等平台不可用，设了 `DISABLE_TELEMETRY` / `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 一样禁用；WebSocket 源（`ws://`/`wss://`）要 v2.1.195+，二进制帧只给占位文本，私有网段 / 云元数据地址直接拒连 | tail 日志盯 ERROR、盯 build/PR 状态变化、watch 文件、消费 WS 推送——**比每 N 分钟重跑一遍 prompt 省 token 且响应快** |
| **Channels**（research preview） | MCP 插件把外部消息**直接推进已在跑的 session**（CI 结果/告警/webhook/聊天桥），双向——Claude 能经同通道回消息当聊天桥；启动 `claude --channels plugin:telegram@claude-plugins-official`（可空格并列多个）；预置 Telegram/Discord/iMessage 插件均依赖 Bun、发送方走 allowlist 配对码准入，本地起 [fakechat](http://localhost:8787) 可以零配置先玩通整套流；仅 claude.ai 登录或 Console API key 可用（Bedrock 等平台没有），Team/Enterprise 要 Owner 在管理后台开 `channelsEnabled`；preview 期该 flag 不出现在 `--help` 且只接受官方 allowlist 插件 | 你的 CI 失败不该靠 loop 每 5 分钟查一次——**把失败推进 session 才是事件驱动正解**；loop 只留给没 push 渠道的场景 |

> 工程含义的演进：早期共识是「动态 `/loop` + Monitor 是从轮询走向事件驱动的过渡形态」；官网现在把这条链说全了——定时场景用 `/loop`，等结果用 Monitor，外部系统主动通知用 Channels，三者别混用。

## /goal：按条件循环，不是按时间

`/loop` 解决「每 N 分钟跑一次」，`/goal` 解决「**没做完就一直做**」。给一个完成条件，Claude 每轮结束后由一个小快模型（默认 Haiku，可用 `ANTHROPIC_DEFAULT_HAIKU_MODEL` 换）独立判定：未达成→自动开下一轮；达成→收工清目标；判定不可能→清目标并记录失败原因。适合「迁移到新 API 直到全部调用点编译+测试过」「按验收标准实现设计文档」「清空 issue 积压队列」这类有可验证终点的活。评估用的 conversation 判定不发工具调用，所以条件要写成 **Claude 的输出能自证** 的形式：跑完测试、exit code、文件数量，让它落在 transcript 里供评估模型读。

三种「让 session 自己往下走」的方式（官网对比）：

| 方式 | 下一轮什么时候开始 | 什么时候停 |
|---|---|---|
| `/goal` | 上一轮结束就开下一轮；或后台工作挂着时的 idle check-in（两个 prompt 之间每个 goal 最多 3 次，v2.1.236+） | 评估器判 Met 或 Impossible；轮次遇到必须人来修的错误；`/goal clear` |
| [`/loop`](https://code.claude.com/docs/en/scheduled-tasks) | 时间间隔到了 | 你手动停，或 Claude 自判完成 |
| [Stop hook](https://code.claude.com/docs/en/hooks-guide) | 上一轮结束 | 你自己的脚本/prompt 说了算 |

上手三步：

```text
/goal all tests in test/auth pass and the lint step is clean   # 设条件（≤4000 字符），立即开跑
/goal                                                          # 看状态：已跑多久、几轮、token 花费、最近一次判定理由
/goal clear                                                    # 提前撤（stop/off/reset/none/cancel 同义）
```

写条件的公式（官网建议）：**一个可度量的终点状态 + 一句怎么证明（如 `npm test` exits 0）+ 过程约束（如「不得改其他测试文件」）**。怕跑飞就在条件里带时限条款，如 `or stop after 20 turns`，每轮会汇报进度。判定理由在 transcript 里逐轮可见，Ctrl+O 看详情。

资深层细节（官网 goal 页逐条核实）：
- **权限模式不变**：设 goal 不会自动放权。想无人值守，配 auto mode 用（auto 管「单轮内免审批」，goal 管「轮与轮之间不喊人」，正交）
- **无头模式一条命跑到底**：`claude -p "/goal CHANGELOG.md has an entry for every PR merged this week"`；默认文本输出直到结束才打印，加 `--output-format stream-json --verbose` 看流式过程
- **恢复语义**：`--resume`/`--continue` 会把还活跃的 goal 带回来（轮数计时重置）；已达成/已清除的不复活
- **这几种错会直接清掉 goal**：认证失败、余额耗尽、上下文溢出压缩救不回、模型不可用——提示以 `Goal cleared after an unrecoverable error` 开头，修好重设即可；普通限速不会打断
- 成本提醒：goal 的 idle check-in 和定时 task 一样**每次都发全量上下文**，挂后台任务的长 goal 别开着不管；`CLAUDE_CODE_GOAL_CHECKIN_MINUTES=0` 可关 check-in
- 和 `loop.md` 无关：loop.md 只喂裸 `/loop`，对 `/goal` 不生效
- **check-in 有节奏**：后台工作挂满 30 分钟才到第一个 check-in（`CLAUDE_CODE_GOAL_CHECKIN_MINUTES` 可改这个基线），之后间隔逐次翻倍、封顶首间隔的 4 倍（默认 30m → 1h → 每 2h）
- **check-in 的交付时点**：turn 结束时交付是非交互会话（`-p`）唯一路径；「session 空闲时自动起话」只在交互会话有，且你的两个 prompt 之间每 goal 最多 3 次
- **check-in 版本门槛**：本体要 v2.1.234+，idle 型要 v2.1.236+，v2.1.246 前 idle 型无上限
- **换判定模型是全局副作用**：`ANTHROPIC_DEFAULT_HAIKU_MODEL` 在所有用到 small fast model 的地方一起生效（含后台会话摘要），不只 `/goal` 判定
- **卡死保护**：连续数轮零工具调用、光跟评估器来回空转 → 循环暂停、打印警告、控制权还你（goal 保持挂着），你下一句话之后恢复评估
- **两种例外**：认证失败只在「CC 自己管凭证」时才清 goal——Desktop / VS Code / cloud 托管凭证的场景不清（宿主自己会恢复访问）
- **hook 关闭即禁用**：`disableAllHooks=true` 或 managed settings 设了 `allowManagedHooksOnly` 时 `/goal` 整个不可用——它本质是 session 级 prompt-based Stop hook 的壳，跟 hooks 同一套信任规则
- 另外：一个 session 同时只挂一个 goal，新设覆盖旧设；`/clear` 开新会话也会把活动 goal 清掉；评估用的 token 记在 small fast model 头上，量级可忽略

**什么时候别用 `/goal`**：凡是「没有可验证终点」的活（「让它更完善」这种开放目标）就别上——评估器判不了 Met，只会一直空转到时间/成本爆炸。它的适用面窄，但用对一次就能省你整晚人工盯。有终点用它，没终点用普通会话+人工验收。

## ⑤ 长期运行注意事项（官网核实）

| 维度 | 官网口径 | 工程应对 |
|---|---|---|
| **成本** | 固定 `/loop` 持续烧 token：每次 fire 都把**全量 session 上下文**重发一遍，闲着也烧；动态 + Monitor 更省 | 动态替代定频；优先 Desktop/Routines 离散执行；`/usage` v2.1.242+ 有 Loops 行能看每个 task 烧了多少（见 [04 成本节](./04-CI完整workflow与成本反模式.md#④-成本工程)） |
| **上下文** | 长 session 上下文膨胀致质量下降 | 重活委托 subagent；定期 `/clear`；状态写文件跨 run 续 |
| **`--resume` 恢复范围** | 恢复**未过期任务**（recurring 7 天内 / one-shot 未到时）；**Background Bash 和 monitor 任务不恢复** | cron task 靠 resume 续；别靠 background bash 跨 session |
| **7 天过期** | recurring 7 天后自动失效（最后 fire 一次再删）；one-shot fire 后自删 | 长期任务到期前 cancel + recreate，或改 Routines/Desktop |
| **session 生命周期** | task 仅在 CC 跑着且 idle 时 fire，忙则等本轮结束；新会话清空 session-scoped task；关终端 = 停。但官网给了一条活路：**后台化（Backgrounding the session）能把 `/loop` 任务带进无终端的后台 session 继续跑** | 要持久用 Desktop/Routines；本机 tmux 或后台化保 session |
| **`.claude` 目录符号链接** | task 列表存在项目 `.claude` 目录里；该目录或其中 task 文件是 symlink 时排程直接报错 | 符号链接 `.claude` 的非常规仓库结构提前排查 |
| **平台差异** | Amazon Bedrock / Claude Platform on AWS / Google Cloud Agent Platform / Microsoft Foundry 上：「prompt 无 interval」退化成固定 10 分钟一跑；裸 `/loop` 只打印 usage，不跑 maintenance 也不读 loop.md。关掉 feature-flag fetching（功能标志拉取——从远端获取功能开关配置的能力，`/schedule` 等命令依赖它）同样触发 | 云厂商用户按「固定模式」做成本预算；这也是 §⑩ 里功能标志相关故障的另一个面向 |
| **50 任务/会话上限** | 单会话最多 50 scheduled task | 用 cron 表达式批量表达，别一动作一 task |
| **Jitter** | recurring 最多迟 30min（更高频的任务取间隔一半）；one-shot 整点/半点最多早 90s；offset 从 task ID 推导、同 task 每次相同 | 要精确避开 `:00`/`:30`，用 `3 9 * * *` 偏移分钟，one-shot 的 90s 提前抖动就不适用了 |
| **时区与语法** | 所有时间按**本机时区**解释；cron 是标准 5 字段，不支持 `L` `W` `?` 和 `MON` 这类别名，周日是 `0` 或 `7`；日+周同时约束时按 vixie-cron「匹配其一」 | 别把 Linux crontab 扩展语法照搬进来 |
| **无 catch-up** | 漏掉的 fire 不补，只 idle 时补一次 | 关键任务别只靠 session cron，用 Routines/GH Actions |
| **禁用** | `CLAUDE_CODE_DISABLE_CRON=1` 全关（cron 工具和 `/loop` 都不可用，已排任务停火） | CI / 受控环境加这个 env 防误触 |

**这张表别背，记住三条**：① 会话内的 `/loop` 是短命鬼（7 天 + 关终端就死），要长期跑直接上 Routines/Desktop/GH Actions；② 成本别用「闲时也烧」试错，先用 `/usage` 的 Loops 行看谁在烧（见 [04 成本节](./04-CI完整workflow与成本反模式.md#④-成本工程)）；③ 云厂商平台（Bedrock 等）的 `/loop` 是残废版，按固定 10 分钟跑、不读 loop.md，别在那边指望它。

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

**路 B：Routines GitHub/API trigger**（Anthropic 托管，最省心；research preview，行为和限额可能变）
- GitHub trigger `pull_request.opened` → review checklist → inline 评论
- API trigger：CD 部署完 POST `/fire` → smoke check + 扫 error log → go/no-go
- Schedule trigger：周扫合并 PR → docs 更新 PR
- **一个 routine 可叠加多种 trigger**（nightly + deploy 脚本 fire + 每个 PR 都跑，同一段 prompt）
- **推送边界**（2026-08 官网新机制）：`claude/` 前缀分支直接放行；推其他分支时 CC 自动检查，命中任一条就拒——GitHub 受保护分支、该分支已有别人的 open PR、分支上带非你作者的 commit。深度配置见 [02 权限模型](./02-Routines与Desktop持久调度.md#权限模型2026-08-官网口径旧unrestricted-开关说法已废)
- **限制**：最小间隔 1 小时；有 daily run cap；GitHub 触发事件有 per-routine/per-account 小时级 cap

**官网 routine 工程 case**（可搬）：Backlog maintenance（每晚扫 issue 自动 label/assign）、Alert triage（监控超阈 → 拉堆栈 + 关联 commit → 开 draft fix PR）、Bespoke code review（PR 开了 → 团队 checklist + 安全/性能/风格 inline 评论）、Deploy verification（CD 完 → smoke + 扫 log → go/no-go）、Docs drift（周扫合并 PR → 开 docs PR）、Library port（merged → port 到另一语言 SDK）。

**路 C：组合**（社区模式）：GH Actions cron 拉起长 session → session 内 `/loop` 跑 30min 处理积压 → 时间到退出。兼顾循环响应性 + 成本可控。

**三条路怎么选（我的推荐）**：要「最简单先跑起来」→ 路 A（GH Actions 你已经在用 CI 的话）；要「托管零运维」→ 路 B（Routines，但要 claude.ai 订阅 + research preview 心态）；要「响应快 + 能处理大积压」→ 路 C。个人项目我默认路 A，先别碰 B 的 research preview 坑。

## ⑦ `.claude/loop.md` 模板

**官网规则**：`.claude/loop.md`（项目级，优先）/ `~/.claude/loop.md`（用户级）；纯 Markdown 无强制结构；**只在裸 `/loop`（无 prompt）时生效**；改动下次迭代生效；**超 25,000 字节截断**。

interval 与 skill 的三条补充规则（2026-08 官网新增口径）：
- `/loop` 的间隔可前缀（`30m ...`）也可后缀子句（`... every 2 hours`），单位支持 `s/m/h/d`，秒会被向上取整到分钟；`7m`、`90m` 这类不成整步的间隔自动取最近整步，Claude 会告诉你取了啥
- **prompt 可以直接是 skill 名**：`/loop 20m /review-pr 1234`。但定时 fire 只执行「Claude 被允许自主调用」的 skill——内置命令（`/permissions` 等）只会当纯文本收到，标了 `disable-model-invocation: true` 的 skill（含内置 `/verify`）、被 `skillOverrides` 或 deny 规则挡掉的、以及 MCP prompts（`/mcp__xxx__yyy`）都**不会真的执行**
- loop.md 是「裸 `/loop` 的单一默认 prompt」，不是任务列表；要并行多任务用 `/loop <prompt>` 再排或直接让 Claude 排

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

**官网口径**（routines 页）：CLI 的 `/schedule` 建 **schedule trigger**；API trigger 仍只能网页加。GitHub trigger 现在网页、CLI 都能配——CLI 路（v2.1.225+）要先从 [github.com/apps/claude](https://github.com/apps/claude) 装 Claude GitHub App，再自然语言追加，如 `/schedule add a GitHub trigger to my nightly review for pull requests opened in acme/webapp`。`/schedule` 还有别名 `/routines`；一次性的 one-off 排程在 CLI 侧灰度放量，没有就上网页建。三个子命令管已有 routine：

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
| **PR 过滤字段**（author/title/body/base/head/labels/is draft/is merged）+ 运算符（equals/contains/starts with/is one of/**is not one of**/matches regex whole-field） | [02 第 ① 节「GitHub trigger 可按 PR 字段 filter」](./02-Routines与Desktop持久调度.md) |
| **daily cap** / 最小间隔 / connectors / fresh clone | [02 第 ① 节末尾表格](./02-Routines与Desktop持久调度.md) |
| **`claude/` 分支前缀** + 其他分支的拒推检查 | [02 第 ① 节「权限模型」](./02-Routines与Desktop持久调度.md#权限模型2026-08-官网口径旧unrestricted-开关说法已废) |

## ⑩ 故障排除：`/schedule` 返回 "Unknown command"

> 官网 routines 页「故障排除」节逐条。CLI 在不满足任一要求时会**隐藏** `/schedule`——不是命令坏了，是前置没满足。

| 原因 | 怎么解 |
|---|---|
| **认证用 Console API key、Anthropic profile/federation 凭证或云提供商**（Bedrock / Google Cloud Agent Platform / Microsoft Foundry） | `/schedule` 要 **claude.ai 订阅登录**（API 账号不支持）。API key 或 profile 场景提交时会显示 `/schedule is available with Claude for Enterprise — ask your admin about migrating from API-key access`；云厂商登录则只看到 Unknown command。shell 里设了 `ANTHROPIC_API_KEY` / `ANTHROPIC_AUTH_TOKEN`，或 `settings.json` 里设了 `apiKeyHelper`，或挂着 profile 凭证 → **先删掉/切走**，这些会盖过 claude.ai 登录 |
| **功能标志被禁** | shell 或 `settings.json` 的 `env` 块里设了 `DISABLE_TELEMETRY` / `DO_NOT_TRACK` / `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` / `DISABLE_GROWTHBOOK` → 删掉（这些禁了功能标志获取，`/schedule` 依赖它） |
| **在网页会话里跑 CLI** | 网页 session 不支持 `/schedule`，去 `claude.ai/code/routines` 网页管 |
| **组织策略关了 Claude Code on the web**（routines 跑在它上面） | 服务端策略，本地改不了，找 Owner |
| **Team/Enterprise 的 Routines 总开关被 Owner 关掉** | v2.1.227 起 `/schedule` 直接从菜单隐藏；更早版本命令还在但建/跑会被服务端拒。去 `claude.ai/admin-settings/claude-code` 找 Owner 开 |

版本相关的坑位时间线：`claude update` 保持新版能避开一串已修问题——v2.1.213 前 routine prompt 以「不可信后台通知」框架进 session 可能拒执行；v2.1.211 前无 schedule trigger 的 routine 在 CLI 显示公元 1 年的 next run；v2.1.225+ 才有 CLI 建 GitHub trigger。

> 兜底：不管 CLI 怎么配，**`claude.ai/code/routines` 网页始终能建和管 routine**（组织策略全关除外）。CLI 修不好就直接走网页。

另见官网「Routines 被您的组织的策略禁用」：Team / Enterprise 管理员可在 `claude.ai/admin-settings/claude-code` 关掉 Routines 总开关——这是**服务端组织策略**，本地配置覆盖不了，得找管理员开。

## 参考来源

- [Run prompts on a schedule](https://code.claude.com/docs/en/scheduled-tasks)（/loop + cron 机制权威源）
- [Automate work with routines](https://code.claude.com/docs/en/routines)（Routines 云托管 + `/schedule` 子命令 + 故障排除）
- [Keep Claude working toward a goal](https://code.claude.com/docs/en/goal)（`/goal` 权威源）
- [Channels](https://code.claude.com/docs/en/channels)（事件推进 session）· [Tools reference](https://code.claude.com/docs/en/tools-reference)（Monitor / ScheduleWakeup 官方定义）
- [Claude Code GitHub Actions](https://code.claude.com/docs/en/github-actions)
- [claude-code CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)（`/loop` v2.1.71 落地）
- [GitHub issue #67880](https://github.com/anthropics/claude-code/issues/67880)（动态模式插话限制）

> **核实纪律**（2026-07-08 首核，2026-08-27 全量复核）：7 天过期（官网，非部分二手文的 3 天）；`/loop` v2.1.71 落地（changelog）；**ScheduleWakeup 已于 2026-08 在官网 tools-reference 正式命名**（本篇旧版「来自社区源」说法已过时）；`--resume` 不恢复 Background Bash / monitor 任务；`/schedule` 需 claude.ai 订阅登录（API 账号不支持），CLI 建 GitHub trigger 需 v2.1.225+，Owner 关 Routines 后 v2.1.227+ 连命令都隐藏——均以官网为准。

---

✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
