# loop 工程实战：场景、组合与注意事项

> 配合 [scheduled-tasks](https://code.claude.com/docs/en/scheduled-tasks) + [goal](https://code.claude.com/docs/en/goal) + [channels](https://code.claude.com/docs/en/channels) + [channels-reference](https://code.claude.com/docs/en/channels-reference) + [routines](https://code.claude.com/docs/en/routines) + [desktop-scheduled-tasks](https://code.claude.com/docs/en/desktop-scheduled-tasks) + [github-actions](https://code.claude.com/docs/en/github-actions) + [sessions](https://code.claude.com/docs/en/sessions) + [cli-reference](https://code.claude.com/docs/en/cli-reference) + [tools-reference](https://code.claude.com/docs/en/tools-reference) 核实。核实记录：2026-08-27 全量复核；**2026-11-24 复核**——云托管的 Routines 已被官方改名 scheduled tasks，`/loop` 的 jitter、停止方式、过期规则逐条重核，`/goal` 补上自动重试与暂停，Channels 补上 iMessage 与自建通道。版本以官方为准。
>
> 📍 本篇 = Loop Engineering **① 自动触发器** 要素实战（五种调度原语 + `/goal` 条件循环 + 九场景 + 五组合）。← 回总入口 [README](./README.md)（六要素框架）。

**叫法先对齐**。官方已把云托管的 **Routines** 改名为 **scheduled tasks**（页面副题写着 formerly routines，URL slug 仍是 `routines`）。从这篇起统一写「云托管 scheduled tasks（原名 Routines）」；Desktop 里的本机任务写 **Desktop scheduled task**；会话内由 `/loop`、`CronCreate` 排的写 **session 级 scheduled task**。三个都叫 scheduled task，归属域完全不同，③ 会把它们摆在一起。

## ① 九大工程场景

先别急着看命令，对号入座：你现在最想让它「替你盯着」的是哪件事？是 PR 没人管，还是部署结果没人看，还是技术债没人理？下表按「你想干嘛」排，找到你的场景，直接用对应的落地写法。

| 场景 | 落地 | 示例 |
|---|---|---|
| **PR 陪护 / 自动维护** | 裸 `/loop` 跑内置 maintenance（先收尾未完成 → 跟 PR review/CI/冲突 → 没活跑 bug hunt/simplify） | `/loop` |
| **部署 / CI 轮询** | `/loop <间隔> <prompt>` 固定频；PR 静下来用动态 `/loop`（Claude 选 1min–1h）省 token | `/loop 5m check if the deployment finished` |
| **PR review 跟进** | 动态 `/loop`：CI 在跑短等、PR 安静长等 | `/loop check whether CI passed and address any review comments` |
| **定时审查（安全/质量/lint）** | `CronCreate` 挂 cron 表达式；或 GitHub Actions 的 `schedule` 拉起 Claude Code 官方 Action | `CronCreate(cron="7 9 * * 1-5", prompt="security review changed files")` |
| **技术债追踪** | `/loop` 定频扫 TODO/FIXME、复杂度告警，写 `CLAUDE_NOTES.md` 跨迭代续 | `/loop every 2h scan new TODO/FIXME, append debt.md` |
| **CI/CD 门禁** | GitHub Actions 里 `claude -p` 当门禁步；或云托管 scheduled tasks 的 `pull_request.opened` 跑 checklist | `claude -p "apply team review checklist"` |
| **巡检 / 健康检查** | Monitor 工具（事件驱动替代轮询，tail 日志按模式触发）；有推送渠道就上 Channels | `/loop watch prod logs for ERROR, if >10 in 5min open incident` |
| **文档同步 / changelog** | 云托管 scheduled tasks 周级扫上次以来的合并 PR、对比 API 变更、开 docs PR（官网 Docs drift 案例，见 ⑥） | `/schedule weekly, scan merged PRs since last week and open doc-update PRs` |
| **一次性提醒 / 续作** | 自然语言设闹钟，Claude 转 cron 一次性 fire 后自删 | `in 45 minutes, check whether the integration tests passed` |

## ② 五种组合模式

| 组合 | 怎么组 | 场景 |
|---|---|---|
| **`/loop` + Subagent** | loop prompt 委托 subagent 干重活（干净会话不污染主 loop），结论回 loop 决策 | 长期 loop + 跨多文件调研 / 批量操作 |
| **`/loop` + Hooks** | loop 触发的写动作走 hooks 后处理（PostToolUse 自动 lint/format/commit） | 每次改动自带工程规范兜底 |
| **`/loop` + MCP** | loop 继承 session 的 MCP 工具；云托管 scheduled tasks 用每个任务单独配的 connectors | loop 推 Slack/Linear/GitHub；或调 DB MCP 巡检 |
| **`/loop` + `claude -p`** | CI 里 `claude -p` 无头一次性；session 内 `/loop` 循环陪护。互补 | CI 跑夜间批量审查，开发机 loop 陪护当前 PR |
| **`/loop` + Monitor 工具** | 动态 loop 时 Claude 可能直接用 Monitor：跑后台脚本，输出逐行流回，**避免轮询**省 token | tail 日志、盯 build、watch 文件 |

**别贪多，一次先组一个**：新手从「`/loop` + Hooks」或「`/loop` + Subagent」里挑一个上手，跑顺了再加别的。组合是乘法不是加法，三个一起上，出问题你分不清是哪个环节。

## ③ 五种调度原语：谁管哪一段

本篇说的「五种」是：`CronCreate`（底层工具）、`/loop`（用户态封装）、Desktop scheduled task（本机持久）、云托管 scheduled tasks（原名 Routines，云端持久）、GitHub Actions 的 `schedule` 触发（CI 侧调度）。前两种是 session 级，关终端就没；后三种独立于任何 session。`/goal` 不算调度，它按条件循环，见下一节。

**`CronCreate` vs `/loop`**：`/loop` 是个 bundled skill，内部用的就是 cron 调度工具——后者是底层原语，前者是用户态封装：

| 维度 | `CronCreate` | `/loop` |
|---|---|---|
| 输入 | 5 字段 cron 表达式 + prompt + 是否 recurring | `[interval]` `[prompt]` 都可选 |
| 节奏 | 纯定频 | 定频 / 动态自适应 / 内置 maintenance |
| 管理 | 工具调用，8 字符 ID | 自然语言：「cancel the deploy check」 |
| 配套工具 | `CronList`（列 ID、schedule、下次运行时间、prompt）、`CronDelete`（按 ID 取消） | 同左，底层就是这三个工具 |

**选择**：日常用 `/loop`（自然语言 + 动态 + 维护态）；要精确 cron、批量、脚本编程式创建，用 `CronCreate`。

三种上层调度（云托管 / Desktop / `/loop`），官网现行对比表如下（2026-11-24 逐格核对）：

| 维度 | 云托管 scheduled tasks | Desktop scheduled task | `/loop` |
|---|---|---|---|
| 跑在哪 | 云端，默认 Anthropic 管理 | 你的机器 | 你的机器 |
| 要机器开机 | **否** | 是 | 是 |
| 要 session 开 | **否** | **否** | 是 |
| 跨重启持久 | 是 | 是 | `--resume` 时恢复，有例外 |
| 本地文件 | 否（fresh clone） | 是 | 是 |
| MCP servers | 每个任务单独配的 connectors | 配置文件 + connectors | 继承 session |
| 权限提示 | 默认 auto mode | 每个任务可配 | 继承 session |
| schedule 可定制 | 是 | 是 | 是 |
| 最小间隔 | **1 小时** | Claude 设的是 1 分钟，表单里是 1 小时 | 1 分钟 |

官网给的选择建议一句话：要**不靠你的机器也可靠运行**，用云托管任务；要**访问本地文件和工具**，用 Desktop 任务；**会话期间临时轮询**，用 `/loop`。

五者的归属域差异，一眼看全：

![五种调度原语的归属域对比](../assets/loop-schedule-domains.png)

*图：五种调度原语归属域对比——要开机 / 要 session / 跨重启持久 / 最小间隔四项差异；会话内 /loop 短命，持久得靠 Desktop / 云托管 scheduled tasks / CI。*

跨工具的调度能力对照不在这篇展开，见 [`./05-跨工具调度对照.md`](./05-跨工具调度对照.md)。

## ④ `/loop` 全部用法（逐条对账）

### 你给什么，决定它怎么跑

| 你给什么 | 示例 | 发生什么 |
|---|---|---|
| 间隔 + prompt | `/loop 5m check the deploy` | 你的 prompt 按**固定间隔**跑 |
| 只给 prompt | `/loop check the deploy` | 你的 prompt 按 **Claude 每轮自选的间隔**跑 |
| 只给间隔，或什么都不给 | `/loop` | 跑**内置 maintenance prompt**；有 `loop.md` 就跑你的 |

参数全表：

| 参数 | 类型 | 默认值 | 取值 | 何时用 |
|---|---|---|---|---|
| `<interval>` | 可选，位置在前 | 省略即动态模式 | 裸 token 前缀（`30m`）或子句后缀（`every 2 hours`）；单位 `s` / `m` / `h` / `d`；秒向上取整到分钟 | 知道该多久看一次 |
| `<prompt>` | 可选，位置在后 | 省略即内置 maintenance | 自由文本，或一个 Claude 可自主调用的 skill | 每轮要干的活 |
| 两者都省 | — | — | `/loop` | PR 陪护、收尾没干完的活 |

**固定间隔**。给了间隔，Claude 把它转成 cron 表达式、排程，并确认节奏和 job ID。间隔既能像 `30m` 这样放在前面当裸 token，也能像 `every 2 hours` 这样跟在后面当子句。cron 只有一分钟粒度，所以秒会向上取整到分钟；`7m`、`90m` 这类映射不到干净 cron 步长的间隔，会被取成最近的能映射的间隔，Claude 会告诉你它取了什么——**以回显为准，别默认它按你写的数跑**。

**动态间隔**。省略间隔，Claude 不走固定 cron，每轮迭代后根据刚才观察到的情况选一个 1 分钟到 1 小时之间的延迟：build 快完、PR 还活跃就短等，没有待办就长等。选中的延迟和理由在每轮末尾打印。底层是每轮末尾由 Claude 调 `ScheduleWakeup` 挑下一轮时间（`tools-reference` 条目为 2026-08-27 口径，本轮官方缓存未覆盖，以官方为准）。官网例子：

```text
/loop check whether CI passed and address any review comments
```

PR 安静下来后，迭代之间的等待会自动拉长。

动态 loop 有三条官网明写的性质：

- 它和其他任务一样出现在 scheduled task list 里，可以同样地列出、取消
- 列表里它的 pending wakeup 显示为 **one-shot 任务**——所以定在 `:00` 或 `:30` 的 wakeup 会提前一点跑（见下面 Jitter）
- **7 天过期对它同样生效**

> 官方 NOTE（2026-11 新口径）：动态间隔和内置 maintenance prompt 在**每个 provider 上都能用**，功能标志拉取关掉也能用。但在 Amazon Bedrock、Claude Platform on AWS、Google Cloud's Agent Platform、Microsoft Foundry 上，或关闭了 feature-flag fetching 时，两者都需要 Claude Code **v2.1.248 或更高**。

**内置 maintenance prompt**。省略 prompt 时，Claude 用一段内置的维护 prompt 代替你写的，每轮按顺序过这三件事：

1. 继续会话里没干完的工作
2. 处理当前分支的 PR：review comments、失败的 CI run、merge conflicts
3. 没别的待办时做清理：bug hunt、simplification

每次 run 在 push 或 delete 之前都要过 session 的权限检查。裸 `/loop` 是用动态间隔跑它；`/loop 15m` 是用固定间隔跑它；想换成自己的默认 prompt，见 ⑦。

**prompt 可以直接是 skill 名**，比如 `/loop 20m /review-pr 1234`，每轮重跑这个 skill。但定时 fire 只执行「Claude 被允许自主调用」的 skill。下面这些到 Claude 手里只是纯文本，**不会真的执行**：

- 内置命令，如 `/permissions`、`/model`、`/clear`
- 标了 `disable-model-invocation: true` 的 skill，含内置的 `/verify`
- 被 `skillOverrides` 设置或 `Skill` 的 deny 规则扣住的 skill
- MCP prompts，如 `/mcp__github__list_prs`

### 调度器怎么运转

- **每秒查一次**到期任务，以**低优先级**入队
- scheduled prompt 在你的两个 turn 之间 fire，不会在 Claude 回应中途插进来；Claude 忙时，等到当前 turn 结束再跑
- **所有时间按本机时区解释**。`0 9 * * *` 是你所在地的早上 9 点，不是 UTC。（云托管 scheduled tasks 的 cron 相反，按 UTC 写，见 [`02`](./02-Routines与Desktop持久调度.md)。）

### Jitter：为什么准点的任务不准点

要是每个 session 的任务都准点跑，大量请求会在同一时刻打向 API。所以 Claude Code 会把每个任务的运行时间偏移一点：

| 任务类型 | 方向 | 幅度 |
|---|---|---|
| recurring，每小时一次或更稀（含 daily） | 晚 | 0–30 分钟 |
| recurring，每 30 分钟 | 晚 | 0–15 分钟 |
| recurring，每 10 分钟 | 晚 | 0–5 分钟 |
| recurring，`*/5 * * * *`（`/loop 5m` 创建的就是它） | **早** | 上一轮之后 4 分 45 秒开始 |
| one-shot，定在 `:00` 或 `:30` | 早 | 最多 90 秒 |
| one-shot，定在其他分钟 | 不偏移 | — |

三条细则：

- **均匀间隔**的任务（hourly、daily、每 10 分钟）每次晚的分钟数都一样，session 空闲时也一样
- **不均匀间隔**的任务（比如每小时 `:00` 和 `:15`）每次晚的分钟数可以不同
- **`*/5` 为什么反而提前**：正好隔 5 分钟的下一轮，会落在上一轮的 5 分钟 prompt cache 过期之后才开始，所以每轮提前 15 秒

官网算例：`7,37 * * * *` 排的是 `:07` 和 `:37`，相隔 30 分钟，所以延迟落在 0–15 分钟之间。如果这个任务的延迟是 14 分钟，它每小时在 `:21` 和 `:51` 跑。把 schedule 改到别的分钟会移动运行时间，但延迟照样叠在新时间上。

**看下次什么时候跑**：看终端里 `CronCreate` 调用下方那一行，schedule 后面跟着下次时间，例如 `next run 10:21 AM`。过一会儿再查，就让 Claude 列任务，看 `CronList` 调用下方的 `next run` 行（这两处时间需要 v2.1.299+）。

工程结论：**要卡准时间，one-shot 避开整点和半点**，用 `3 9 * * *` 而不是 `0 9 * * *`。

### Cron 表达式参考

`CronCreate` 接受标准 5 字段 cron 表达式：`minute hour day-of-month month day-of-week`。所有字段都支持通配符（`*`）、单值（`5`）、步长（`*/15`）、范围（`1-5`）、逗号列表（`1,15,30`）。

| 示例 | 含义 |
|---|---|
| `*/5 * * * *` | 每 5 分钟 |
| `0 * * * *` | 每小时整点 |
| `7 * * * *` | 每小时过 7 分 |
| `0 9 * * *` | 每天早上 9 点（本地时间） |
| `0 9 * * 1-5` | 工作日早上 9 点（本地时间） |
| `30 14 15 3 *` | 3 月 15 日下午 2:30（本地时间） |

- day-of-week：周日是 `0` 或 `7`，到周六 `6`
- **不支持**扩展语法：`L`、`W`、`?`，以及 `MON`、`JAN` 这类别名
- day-of-month 和 day-of-week 同时受约束时，**任一字段匹配即匹配**（标准 vixie-cron 语义）

别把 Linux crontab 的扩展语法照搬进来。

### 停止、过期与禁用

**停一个 loop，先分清它是哪一类**：

| 情况 | 怎么停 | 注意 |
|---|---|---|
| 自定步调（动态）loop，正在等下一轮 | 在空 prompt 上按 `Esc`；Claude 空闲时也可以按 `Ctrl+C`（你 attach 着的后台 session 除外） | 看到 `Pending wakeup cancelled` 就说明不会再 fire |
| 固定间隔 loop（如 `/loop 5m`） | 用自然语言让 Claude 取消：`cancel the deploy check loop` | `Esc` 和 `Ctrl+C` **都停不了它**，也停不了你直接让 Claude 排的任何任务 |
| 自定步调 loop，任务已完成 | 不用管：Claude 自己调 `ScheduleWakeup` 带 `stop: true`，立即取消 pending wakeup | — |
| 自定步调 loop，某一轮结束时没排下一轮 | 这一轮结束 loop 就结束 | 默认行为。想多给一轮约 20 分钟后的机会，用环境变量 `CLAUDE_CODE_LOOP_KEEPALIVE` |
| 一直没人管 | 7 天到期自动结束 | 见 ⑤ |

**漂移纠正**：2026-08-27 版写的是「某轮既没 reschedule 也没 stop，会自动安排约 20 分钟后的 fallback wakeup」。现行官网口径反过来了——**默认直接结束**，设了 `CLAUDE_CODE_LOOP_KEEPALIVE` 才多续一轮。

**脱离但不停止**。你 attach 到一个后台 session、Claude 空闲时，在空 prompt 上连按两次 `Ctrl+C` 可以脱离。在那里等下一轮的自定步调 loop 会继续跑，下一轮照常开始。要停 loop，脱离前先按 `Esc`。不带停止的脱离需要 Claude Code v2.1.295+。

**一次性提醒**。要只 fire 一次的提醒，直接用自然语言，别用 `/loop`。Claude 会排一个单次任务，跑完自删，并把 fire 时间钉到具体的分钟和小时：

```text
remind me at 3pm to push the release branch
in 45 minutes, check whether the integration tests passed
```

**管理 session 级任务**。用自然语言，或者直接引用底层工具：

```text
what scheduled tasks do I have?
cancel the deploy check job
```

| 工具 | 作用 |
|---|---|
| `CronCreate` | 排一个新任务：5 字段 cron 表达式、要跑的 prompt、是 recurring 还是只 fire 一次 |
| `CronList` | 列出任务：ID、schedule、下次运行时间、prompt |
| `CronDelete` | 按 ID 取消任务 |

每个任务有一个 8 字符 ID，传给 `CronDelete` 用。一个 session 最多同时持有 **50 个** scheduled task。

**禁用**。环境里设 `CLAUDE_CODE_DISABLE_CRON=1`，调度器整体关闭：`CronCreate` 和 `/loop` 不可用，已排的任务停止 fire。但只要项目的 `.claude/scheduled_tasks.json` 里还有任务，`CronList` 和 `CronDelete` 仍然可用，所以还能让 Claude 列出、取消它们。

### 盯事件别死轮询：Monitor 工具与 Channels

`/loop` 再省，也是「隔一段时间重跑一遍 prompt」。官网给了两个更省的路子，分工别混：

| 手段 | 定位 | 适用 |
|---|---|---|
| **Monitor 工具** | 你要动态 `/loop` 时，如果 session 里有 Monitor，Claude 可能直接用它：后台跑一个脚本，**每输出一行就流回**当事件，完全不用轮询，通常比按间隔重跑 prompt 更省 token、响应更快 | 盯 build、盯日志、watch 文件 |
| **Channels**（research preview） | 一个 MCP server，把 CI 结果、告警、聊天消息**推进你正开着的 session**；可以双向（聊天桥） | 外部系统有推送渠道时 |

**Monitor 的边界**（2026-08-27 口径，`tools-reference` 条目本轮官方缓存未覆盖，以官方为准）：

- 后台跑一条命令或开 WebSocket，stdout 每行流回当事件，Claude 可中途插话响应
- 权限走 Bash 同款 allow/deny；`timeout_ms` 到点收工，`persistent` 可长挂
- WebSocket 源（`ws://` / `wss://`）要 v2.1.195+；二进制帧只给占位文本；私有网段、云元数据地址直接拒连
- Bedrock 等平台不可用；设了 `DISABLE_TELEMETRY` / `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 一样禁用

**Channels 的四条硬规则**：

1. **事件只在 session 开着时到达**。要一直在线，把 Claude 跑在后台进程或持久终端里
2. **认证**：需要 claude.ai 或 Console API key 的 Anthropic 认证。Amazon Bedrock、Google Cloud's Agent Platform、Microsoft Foundry 上**不可用**；Team 和 Enterprise 组织必须显式启用（`channelsEnabled`）
3. **终端只显示入站消息**，不显示 Claude 的回复文本——终端里能看到工具调用和一条确认（比如 sent），真正的回复出现在另一个平台
4. **写在 `.mcp.json` 里不够**：server 还必须出现在 `--channels` 里，才会被当成 channel

**先跑通 demo**。fakechat 是官方支持的演示通道，在本机跑一个聊天 UI，不用认证、不用外部服务：

```text
/plugin install fakechat@claude-plugins-official
```

```bash
claude --channels plugin:fakechat@claude-plugins-official
```

fakechat server 自动起来。打开 `http://localhost:8787` 输入一句话，消息就进了你的 session：终端显示成一行入站记录（`← fakechat · web: what's in my working directory?`），模型收到的是一个 `<channel source="plugin:fakechat:fakechat">` 事件。Claude 干完活会调 fakechat 的 `reply` 工具，回答回到网页。`--channels` 可以空格并列多个插件。

| 官方预置通道 | 凭据怎么来 | 配置 | 准入 |
|---|---|---|---|
| **Telegram** | 在 Telegram 里找 BotFather 发 `/newbot`，拿到 token | `/telegram:configure <token>`，或环境变量 `TELEGRAM_BOT_TOKEN`；存到 `~/.claude/channels/telegram/.env` | 给 bot 发任意消息拿配对码 → `/telegram:access pair <code>` → `/telegram:access policy allowlist` |
| **Discord** | Developer Portal 新建 Application，在 Bot 里 Reset Token；**必须勾上 Message Content Intent**；用 OAuth2 URL Generator 选 `bot` scope 并勾权限 | `/discord:configure <token>`，或环境变量 `DISCORD_BOT_TOKEN`；存到 `~/.claude/channels/discord/.env` | 私信 bot 拿配对码 → `/discord:access pair <code>` → `/discord:access policy allowlist` |
| **iMessage** | 不需要 bot token。直接读 `~/Library/Messages/chat.db`，用 AppleScript 发回复；需要 **macOS + Full Disk Access** | 无配置命令；给自己发一条消息即通（自己发给自己会自动绕过准入） | `/imessage:access allow +15551234567` 加其他联系人，handle 是 `+country` 格式的电话或 Apple ID 邮箱 |
| **fakechat** | 无 | 无 | 无 |

Discord 邀请 bot 时要勾的权限：View Channels、Send Messages、Send Messages in Threads、Create Public Threads、Read Message History、Attach Files、Add Reactions。

装插件的通用套路：`/plugin install <name>@claude-plugins-official`，安装范围选 user scope，所有项目都能用。报 `Marketplace "claude-plugins-official" not found`，先 `/plugin marketplace add anthropics/claude-plugins-official`；报 `Plugin "<name>" not found in marketplace "claude-plugins-official"`，先 `/plugin marketplace update claude-plugins-official`。装完如果提示 `Run /reload-plugins to apply.`，Telegram / Discord 需要处理它才能用 configure 命令；iMessage 和 fakechat 不用管，下一步重启会带上插件。

**权限与无人值守**。你不在终端时 Claude 撞上权限提示，session 会暂停直到你回应。声明了 permission relay 能力的 channel server 可以把这些提示转发给你，远程批准或拒绝。`--dangerously-skip-permissions` 能绕过大多数提示，但只在信任的环境里用；即使如此，任何模式都不会自动批准的动作照样生效。用 `-p` 非交互模式跑 channels 时，需要终端输入的工具（多选题、plan mode 审批）会被禁用，session 不会卡在等输入上。

**安全**。Telegram、Discord、iMessage 三个插件都拿 sender allowlist 检查私信，没进名单的人发的消息进不了你的 session。Telegram 和 Discord 靠配对建名单：找到 bot 发任意消息 → bot 回配对码 → 在 Claude Code 会话里批准 → 你的 sender ID 进 allowlist。你能用 `--channels` 决定每次启动启用哪些 server，组织用 `channelsEnabled` 决定能不能用。**allowlist 同时门控 permission relay**：能通过 channel 回复的人，都能批准或拒绝你 session 里的工具使用，名单只放信得过的人。

**自己写一个 channel**。唯一的硬要求是 `@modelcontextprotocol/sdk` 包和一个 Node.js 兼容的运行时——Bun、Node、Deno 都行（官方预置插件用的是 Bun，你的不必）。channel server 和 Claude Code 跑在同一台机器上，被它当子进程拉起、走 stdio 通信。server 要做三件事：声明 `claude/channel` 能力、在有事件时发 `notifications/claude/channel`、用 stdio transport 连接。

下面是官网的单文件 webhook 接收器，监听 HTTP 请求并转进 session：

```bash
mkdir webhook-channel && cd webhook-channel
bun add @modelcontextprotocol/sdk zod
```

```ts
#!/usr/bin/env bun
import { Server } from '@modelcontextprotocol/sdk/server/index.js'
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js'

// 建 MCP server 并声明成 channel
const mcp = new Server(
  { name: 'webhook', version: '0.0.1' },
  {
    // 这个键是"成为 channel"的关键：Claude Code 会为它注册监听器
    capabilities: { experimental: { 'claude/channel': {} } },
    // server 连上时作为上下文交给 Claude，告诉它怎么处理这些事件
    instructions: 'Events from the webhook channel arrive as <channel source="webhook" ...>. They are one-way: read them and act, no reply expected.',
  },
)

// 经 stdio 连到 Claude Code（由 Claude Code 拉起本进程）
await mcp.connect(new StdioServerTransport())

// 起一个 HTTP server，把每个 POST 转给 Claude
Bun.serve({
  port: 8788, // 任何空闲端口都行
  hostname: '127.0.0.1', // 只听本机，外面的机器 POST 不进来
  async fetch(req) {
    const body = await req.text()
    await mcp.notification({
      method: 'notifications/claude/channel',
      params: {
        content: body, // 成为 <channel> 标签的 body
        // 每个键成为标签的一个属性，如 <channel path="/" method="POST">
        meta: { path: new URL(req.url).pathname, method: req.method },
      },
    })
    return new Response('ok')
  },
})
```

注册到项目级 `.mcp.json`（用户级配置在 `~/.claude.json`，那里要写绝对路径）：

```json
{
  "mcpServers": {
    "webhook": { "command": "bun", "args": ["./webhook.ts"] }
  }
}
```

research preview 期间自定义 channel 不在 approved allowlist 里，本地测试要用开发 flag：

```bash
claude --dangerously-load-development-channels server:webhook
```

先弹一个全屏警告，选 **I am using this for local development**；第一次还会请求同意这个项目里的新 MCP server，选 **Use this MCP server**。之后另开终端模拟一个 webhook：

```bash
curl -X POST localhost:8788 -d "build failed on main: https://ci.example.com/run/1234"
```

payload 以 `<channel>` 标签到达 Claude 的上下文，终端渲染成一行摘要 `← webhook: build failed on main: ...`。

Server 构造参数全表：

| 字段 | 类型 | 必要性 | 作用 |
|---|---|---|---|
| `capabilities.experimental['claude/channel']` | `object` | 必填，恒为 `{}` | 出现即注册通知监听器，这是「成为 channel」的开关 |
| `capabilities.experimental['claude/channel/permission']` | `object` 或 `false` | 可选 | 设 `{}` 声明能接收 permission relay；不设或设 `false` 即退出。v2.1.234 之前 `false` 被当成已声明 |
| `capabilities.tools` | `object` | 仅双向通道，恒为 `{}` | 标准 MCP 工具能力，让 Claude 能回消息；单向通道省略它 |
| `instructions` | `string` | 建议 | server 连接时作为上下文交给 Claude：会出现什么事件、`<channel>` 标签属性的含义、要不要回复、用哪个工具回复、回传哪个属性（如 `chat_id`） |

通知载荷的两个字段：

| 字段 | 类型 | 必要性 | 作用 |
|---|---|---|---|
| `content` | `string` | 必填 | 事件体，成为 `<channel>` 标签的 body |
| `meta` | `Record<string, string>` | 可选 | 每个键值成为 `<channel>` 标签的一个属性，放 chat ID、sender、severity 这类路由信息。键只能是字母、数字、下划线；带连字符或其它字符的键**被静默丢弃** |

投递语义，三条都要记住：

- **Claude Code 不确认通知**。`await mcp.notification()` 在消息写进 transport 时就 resolve，不代表 Claude 处理完了。如果 session 没把你的 server 当 channel 加载，或组织策略拦了，事件被**静默丢弃**，你的 server 收不到任何错误。要投递确认，自己在 server 里记状态，再暴露一个 reply tool 让 Claude 回报
- **排队、按序**。Claude 忙时来的多个通知，会在下一个 turn 一起交付，当成一组处理。要并发处理几条独立的事件流，开多个 session
- `source` 属性自动取自 server 的配置名，不用自己传

开发 flag 的边界：它要在**交互式会话**里跑（要弹确认）；用 `-p` 或走 Agent SDK 时这个 flag 被忽略，channel 不会注册。bypass 是逐条目的，和 `--channels` 一起用不会把 bypass 扩展到 `--channels` 的条目。它只跳过 allowlist，`channelsEnabled` 组织策略照样生效，别拿它跑来路不明的 channel。

**三者怎么选**：

| 你的情况 | 用 | 别用 |
|---|---|---|
| 每隔 N 分钟看一次状态，session 一直开着 | `/loop <间隔> <prompt>` | — |
| 等的结果有一条命令能盯（日志、build 输出） | Monitor | 定频 `/loop` |
| 外部系统能主动 POST 或发消息 | Channels | 任何轮询 |
| 没做完就一直做，有可验证终点 | `/goal` | `/loop` |
| 机器要关，或要跑好几天 | 云托管 scheduled tasks / Desktop / GitHub Actions | `/loop` |

## /goal：按条件循环，不是按时间

`/loop` 解决「每 N 分钟跑一次」，`/goal` 解决「**没做完就一直做**」。给一个完成条件，Claude 每轮结束后由一个独立的评估器判定。

**机制**：`/goal` 是一个 session 级 prompt-based Stop hook 的封装。Claude 每完成一轮，Claude Code 把「条件 + 到目前为止的对话」发给你配置的 small fast model。模型返回三种判定之一，各带一句简短理由：

| 判定 | 之后发生什么 |
|---|---|
| **Not yet met** | Claude 继续干，并把理由当作下一轮的指引 |
| **Met** | 清掉 goal，在 transcript 里记一条 achieved |
| **Impossible** | 评估器认定条件永远满足不了。清掉 goal，记一条 failed 连同理由，不用你自己清 |

三种「让 session 自己往下走」的方式（官网对比）：

| 方式 | 下一轮什么时候开始 | 什么时候停 |
|---|---|---|
| `/goal` | 上一轮结束；交互式会话里还会由 idle check-in 或 automatic retry 到期触发 | 模型确认条件满足或判不可能；某一轮栽在必须你来修的错误上；你运行 `/goal clear` |
| [`/loop`](https://code.claude.com/docs/en/scheduled-tasks) | 时间间隔到了 | 你停它，或 loop 自己结束 |
| [Stop hook](https://code.claude.com/docs/en/hooks-guide) | 上一轮结束 | 你自己的脚本或 prompt 说了算 |

`/goal` 和 Stop hook 都是每轮之后触发，区别在作用域：`/goal` 是 session 级捷径，打一句条件，只对当前 session 生效；Stop hook 写在 settings 文件里，作用于它范围内的所有 session，既能跑脚本做确定性检查，也能跑 prompt 让模型评估。要自定义评估逻辑，自己写 Stop hook（见 [`../claude-code/07-Hooks.md`](../claude-code/07-Hooks.md)）。

**和 auto mode 的关系**：auto mode 只在单轮内批准工具调用，自己不会开新的一轮——Claude 觉得干完了就停。`/goal` 加的是一个独立的评估器，每轮后检查你的条件，所以「完成没完成」由一个新模型裁决，而不是干活的那个说了算。两者互补：auto mode 去掉逐工具的提示，`/goal` 去掉逐轮的提示。

**上手三步**：

```text
/goal all tests in test/auth pass and the lint step is clean   # 设条件（最多 4000 字符），立即开跑
/goal                                                          # 看状态
/goal clear                                                    # 提前撤
```

用法全表：

| 用法 | 作用 | 说明 |
|---|---|---|
| `/goal <条件>` | 设 goal 并**立即开始一轮**，条件本身就是指令，不用再发一句 prompt | 一个 session 同时只有一个 active goal，已有 goal 时新的替换旧的。活动期间显示 `◎ /goal active` 和已运行时长 |
| `/goal` | 看状态 | 显示条件、已运行多久、已评估的轮数、当前 token 花费、评估器最近一次的判定理由；轮数和理由在第一次评估之后才出现 |
| `/goal clear` | 清掉 active goal | 打印 `Goal cleared:` 加条件；没有 active goal 时打印 `No goal set` |

三条补充：没有 active goal、但本会话早先达成过的话，`/goal` 显示那个达成的条件及其时长、轮数、花费。`stop`、`off`、`reset`、`none`、`cancel` 都是 `clear` 的别名。运行 `/clear` 开新会话也会移除 active goal。活动期间 transcript 里逐轮显示评估器的判定，按 `Ctrl+O` 看背后的理由。

**写条件的公式**（官网建议）。评估器只看 Claude 在对话里呈现出来的东西——它**不跑命令、不独立读文件**，所以条件要写成 Claude 自己的输出能证明的样子。「`test/auth` 下所有测试通过」可行，因为 Claude 去跑了测试，结果落在 transcript 里给评估器读。撑得过很多轮的条件通常有三样：

- **一个可度量的终点状态**：测试结果、build 退出码、文件数量、空队列
- **一句怎么证明**：比如 `npm test` 退出码为 0，或 `git status` 是干净的
- **要紧的过程约束**：比如「不许改其他测试文件」

条件最多 4,000 字符。怕跑飞，在条件里带轮数或时间条款，如 `or stop after 20 turns`——Claude 每轮会对照它汇报进度，评估器从对话里判定。goal 适合有可验证终点的活：迁移到新 API 直到每个调用点都能编译、测试通过；按设计文档实现直到所有验收标准成立；把大文件拆到每个都在体积预算内；清空带某个标签的 issue 积压。

**权限**：goal 不改你的权限模式。要让 goal 的轮次无人值守，在 auto mode 下运行 `/goal`；在 Manual mode 下，设置里没放行的工具调用（比如上面那条测试命令）Claude 照样会问。auto 管「单轮内免审批」，goal 管「轮与轮之间不喊人」，两者正交。

**恢复**。恢复 session 时，Claude Code 会带回结束那一刻仍然 active 的 goal，所有恢复路径都算：`--continue`、带 session ID / name / transcript 文件路径的 `--resume`、以及 session picker（v2.1.239 之前，除了 `claude --resume` 的 picker 之外都恢复）。带回来的是条件；轮数、计时器、token 花费基线都重置。已经达成或已清除的 goal 不复活。

**非交互**。`/goal` 在非交互模式、Desktop app、Remote Control 里都能用。用 `-p` 设 goal，一次调用跑完整个循环：

```bash
claude -p "/goal CHANGELOG.md has an entry for every PR merged this week"
```

默认的文本输出要到循环结束才打印最终回复，所以跑很多轮的 goal 看起来像卡死了。加 `--output-format stream-json --verbose` 逐条流式输出。想提前停，`Ctrl+C` 中断进程。

**卡死保护**。如果 Claude 一直在跟评估器你来我往却没有进展（连续几轮没有工具调用），Claude Code 会停掉循环、打印警告、把控制权还你，goal 仍然挂着；你发下一句话之后恢复评估。底层机制见 hooks guide 的「Stop hook hits the block cap」。

**某一轮失败时**，分两类处理。

第一类，必须你来修的错误：**直接清掉 goal**。警告以 `Goal cleared after an unrecoverable error` 开头、`Run /goal again to continue` 结尾。官网列了五种：

| 错误 | 备注 |
|---|---|
| 认证失败 | 仅当 Claude Code 自己管凭证。宿主管凭证时（如 desktop app、cloud session），goal 保持 active，因为宿主会自己恢复访问 |
| 磁盘太满，续不了 claude.ai 登录 | 仅当 Claude Code 自己管凭证；警告带 `(disk full)` |
| 余额耗尽 | — |
| auto-compaction 清不掉的上下文溢出 | — |
| 模型不可用 | — |

第二类，其他任何失败：goal 保持设置，Claude Code 要么自动重试，要么暂停（v2.1.269+ 的交互式会话还会打印一行点名原因）：

| 行为 | 什么失败 | 表现 |
|---|---|---|
| **重试** | 倾向自己会好的：服务器过载、连接断开 | 以 `Goal still active` 开头的通知，显示下次尝试前等多久。**三次自动重试后改为暂停** |
| **暂停** | 重试也只会重来的：API rate limit、claude.ai usage limit、某个 hook 结束了这一轮 | 以 `Goal paused` 开头的通知点名原因。如果会话在等 usage limit 重置后自动继续，Claude Code 到点会恢复朝 goal 干活 |

随时发一条消息，立即开始下一轮。想关掉自动重试，把 `CLAUDE_CODE_GOAL_CHECKIN_MINUTES` 设为 `0`，它会连 check-ins 一起关。

**漂移纠正**：2026-08-27 版写的是「普通限速不会打断」。现行官网口径细了：限速类错误会让 goal **暂停**（不清掉），等你发消息或等 limit 重置。清除原因里也多了一种「磁盘满到续不了登录」。

**后台工作会让评估推迟（check-in）**。turn 结束时如果还有 subagent 或后台 shell 命令在跑，这一轮不评估；等到下一个「结束时没有后台工作」的 turn 再评估。后台工作跑完，结果作为一个新 turn 交给 Claude，你不用再发 prompt。

| 项 | 规则 | 版本 |
|---|---|---|
| 第一个 check-in | 后台工作让 goal 等满 30 分钟到期。check-in 里 Claude Code 列出运行中的任务，让 Claude 读输出：有进展就继续等，卡住就修或停 | 本体 v2.1.234+ |
| 之后的间隔 | 每次翻倍，封顶首间隔的 4 倍。默认：第一次之后 1 小时，再之后每 2 小时 | v2.1.239 之前只有 idle 型这样退避，turn 结束时交付的按首间隔重复 |
| 交付方式一：turn 结束时 | 在后台工作仍在跑的下一个 turn 结束时交付。**非交互会话（`-p`）只有这一种** | — |
| 交付方式二：session 空闲时 | 仅交互式会话：Claude Code 自己起一个 turn 交付。后台工作停了却没报告结果，就让 Claude 继续朝 goal 干活 | idle 型 v2.1.236+；v2.1.246 之前无上限 |

idle check-in 有上限：**你的两个 prompt 之间，每个 goal 最多 3 次**。第 3 次时 Claude 会说 idle check-in 已暂停，等你再发 prompt。`CLAUDE_CODE_GOAL_CHECKIN_MINUTES` 可以改首间隔（后续间隔按比例跟着缩放），设 `0` 关掉 check-ins 和自动重试。

**评估模型与成本**：

- 评估器跑在你会话所配置的 provider 上，不调用工具，所以只能判定 Claude 已经在对话里呈现的内容
- 换评估模型设 `ANTHROPIC_DEFAULT_HAIKU_MODEL`。**这是全局副作用**：Claude Code 在所有用到 small fast model 的地方都读它，不只 `/goal` 评估——`haiku` 别名会被解析到那个模型，会话标题生成和一些其他后台任务也会跑在它上面
- **评估 token 在主轮花费之外另计**。别当它不存在：评估器每次拿到的是「条件 + 到目前为止的对话」，会话越长，单次评估越贵（后半句是按机制推的，官网只说了「另计」）

**什么时候不可用**。Claude Code 按「settings 文件里的 hooks 同一条工作区信任规则」决定是否提供 `/goal`，因为评估器是 hooks 系统的一部分。`disableAllHooks` 在设置优先级应用之后为 `true`，或 managed settings 里设了 `allowManagedHooksOnly`，`/goal` 整个不可用。它和 `loop.md` 也无关：`loop.md` 只喂裸 `/loop`，对 `/goal` 不生效。

**什么时候别用 `/goal`**：凡是「没有可验证终点」的活（「让它更完善」这种开放目标）就别上——评估器判不了 Met，只会一直空转到时间或成本爆炸。它的适用面窄，但用对一次就能省你整晚人工盯。有终点用它，没终点用普通会话加人工验收。

## ⑤ 长期运行注意事项（官网核实）

| 维度 | 官网口径 | 工程应对 |
|---|---|---|
| **成本** | 固定 `/loop` 每次都带着当前会话上下文重跑一遍 prompt，闲着也烧；官网对 Monitor 的说法是「通常更省 token、响应更快」 | 能用动态就别定频；要跑几天就换云托管 scheduled tasks / Desktop，它们每次是新 session。`/usage` 的 Loops 行（v2.1.242+，2026-08-27 口径）能看每个 task 烧了多少，见 [04 成本节](./04-CI完整workflow与成本反模式.md) |
| **上下文** | 长 session 上下文膨胀，质量下降 | 重活委托 subagent（见 [`../claude-code/08-Subagent.md`](../claude-code/08-Subagent.md)）；状态写文件跨 run 续。`/clear` 能压上下文，但会连带清掉 session 级任务和 active goal |
| **`--resume` 恢复范围** | 恢复**未过期任务**；**Background Bash 和 monitor 任务不恢复**。随进程结束的后台 subagent、后台 Bash、workflow 只在 transcript 里留一条「没跑完」的备注，Claude Code 不会从备注起一轮 | cron task 靠 resume 续；别靠 background bash 跨 session |
| **resume 后要重传的 flags** | `--mcp-config`、`--plugin-dir`、`--add-dir`、`--settings`、`--fallback-model`、`--tools`、`--allowedTools`、`--disallowedTools` 都不会恢复 | 用 flag 挂的 MCP server，resume 后 loop 里用不上，记得再带上 |
| **session 生命周期** | 任务是 session 级的：到期的以低优先级入队，在你的 turn 之间 fire；开新会话清空 session 级任务，关终端就停（后两句为 2026-08-27 口径） | 要真持久上云托管 / Desktop / GitHub Actions；只是不想开着终端，把 session 放后台 |
| **后台 session 里的 loop** | `claude --bg` 把 session 放后台；attach 上去后在空 prompt 连按两次 `Ctrl+C` 可脱离而不停 loop（v2.1.295+）。`--bg` 不能和 `-p` 组合 | `claude agents` 看、`claude attach` 接、`claude logs` 读、`claude stop` 停 |
| **第一句就是 `/loop` 的会话** | 这种会话不出现在 session picker，`claude --continue` 也跳过它。在对话中途才跑 `/loop` 的不受影响 | 要能找回，别把 `/loop` 当会话的第一句；或用 `claude --resume <session-id>`、`claude -p --continue` |
| **`.claude` 目录符号链接** | 任务存在项目的 `.claude/scheduled_tasks.json`；该目录或其中的任务文件是 symlink 时排程报错（后一句为 2026-08-27 口径） | 把 `.claude` 做成符号链接的仓库提前排查 |
| **平台差异** | 动态间隔和内置 maintenance 在每个 provider 上都能用、关掉 feature-flag fetching 也能用；但在 Bedrock / Claude Platform on AWS / Google Cloud's Agent Platform / Microsoft Foundry 上，或关闭了 fetching 时，需要 **v2.1.248+** | 云厂商用户先升级；升不了就按固定间隔做预算 |
| **50 任务/会话** | 一个 session 最多同时持有 50 个 scheduled task | 用 cron 表达式合并同节奏的活，别一个动作一个 task |
| **7 天过期** | recurring 任务创建 7 天后自动过期：最后 fire 一次再自删。动态 loop 同样适用。one-shot 任务 fire 后自删 | 长期任务到期前取消再重建，或改用云托管 / Desktop |
| **Jitter** | 见 ④：recurring 晚 0–30 分钟，`*/5` 提前 15 秒，one-shot 整点半点最多早 90 秒 | 要卡准时间就避开整点、半点 |
| **时区与语法** | 所有时间按**本机时区**；标准 5 字段，不支持 `L` `W` `?` 和 `MON` 这类别名 | 别把 Linux crontab 扩展语法照搬进来 |
| **无 catch-up** | 漏掉的 fire 不补，空闲时只补一次（2026-08-27 口径） | 关键任务别只靠 session cron，用云托管 / GitHub Actions |
| **禁用** | `CLAUDE_CODE_DISABLE_CRON=1`：`CronCreate` 和 `/loop` 不可用，已排任务停止 fire；`.claude/scheduled_tasks.json` 里还有任务时 `CronList`、`CronDelete` 仍可用 | CI / 受控环境加这个环境变量防误触 |

**这张表别背，记住三条**：

1. 会话内的 `/loop` 是短命鬼：7 天到期，关终端就没。要长期跑直接上云托管 scheduled tasks / Desktop / GitHub Actions
2. 成本别用「闲时也烧」来试错。先用 `/usage` 的 Loops 行看谁在烧（见 [04 成本节](./04-CI完整workflow与成本反模式.md)）
3. 云厂商平台（Bedrock 等）的 `/loop` 现在有完整版了——升到 v2.1.248+ 就有动态模式和内置 maintenance；升不了就按固定间隔预算

## ⑥ 和 CI/CD 配合（三条路）

**路 A：GitHub Actions `schedule` + Claude Code GitHub Action**（自管）。Action 有两种模式：workflow 不给 `prompt` 输入是 interactive mode，等 `@claude` 提及才动；给了 `prompt` 输入是 automation mode，不等提及直接跑，只受「谁能触发」检查约束，默认把结果写进 workflow run log。定时任务走后者。构造示例（按官方字段组装，非官方原文）：

```yaml
# .github/workflows/nightly-review.yml
name: Nightly review
on:
  schedule:
    - cron: '0 1 * * *'
jobs:
  review:
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pull-requests: write
      issues: write
      id-token: write
      actions: read
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 1
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          prompt: apply team review checklist to the files changed since yesterday
```

几个字段的来历：`id-token: write` 是 Action 默认的 GitHub App 认证所需；`actions: read` 让 Claude 能读 PR 上的 CI 结果；`actions/checkout` 给它一份本地仓库。

凭据二选一，存成仓库 secret：

| secret | 是什么 | workflow 里传给 |
|---|---|---|
| `ANTHROPIC_API_KEY` | Claude Console 的 API key | `anthropic_api_key` |
| `CLAUDE_CODE_OAUTH_TOKEN` | 订阅 token，Pro、Max、Ultra、Team、Enterprise 可用；本地跑 `claude setup-token` 生成 | `claude_code_oauth_token` |

跨仓库共享同一个 secret 时用 API key，别用 OAuth token——后者绑在跑 `claude setup-token` 那个人的订阅上。

**谁能触发，定时任务必看**。Action 在 Claude 开跑前查两样，任一不过整个 run 失败：

| 检查 | 规则 | 对定时任务的影响 |
|---|---|---|
| 写权限 | issue 和 PR 事件上，触发用户必须有仓库写权限；要放行个别无写权限的人，设 `allowed_non_write_users` 并传入你自己的 `github_token` | `schedule` 这类没有用户作者的事件**跳过**这项检查 |
| 必须是人 | 每个事件都拒绝 bot 账号，除非列进 `allowed_bots`——这是为了防 bot 互相触发成死循环 | **定时运行也查**。GitHub 把它归到某个仓库用户名下，通常是最后改这个 workflow `cron` 的人；如果那是 bot，列进 `allowed_bots` |

安装有两条路：在本仓库的 Claude Code 提示符下跑 `/install-github-app`（需要 GitHub CLI 先 `gh auth login`，需要仓库 admin 权限，只支持 github.com 仓库）；或者手动装 Claude GitHub App、加 secret、把官方 `examples/claude.yml` 复制进 `.github/workflows/`。仓库里已经有 `claude.yml` 时，快速配置会问你要不要跳过更新、只配 secret。

**路 B：云托管 scheduled tasks 的 GitHub / API trigger**（Anthropic 托管）。六个官方案例，都可以照搬：

| 案例 | 触发方式 | 干什么 |
|---|---|---|
| Backlog maintenance | schedule，每个工作日晚上 | 读上次运行以来新开的 issue，按涉及的代码区域打标签、指派负责人，把摘要发到 Slack |
| Alert triage | API，监控超阈时调用，alert body 作为 `text` 传入 | 按提示词去查 fire payload 里的告警，拉堆栈、关联最近提交，开一个带修复建议的 draft PR |
| Bespoke code review | GitHub，`pull_request.opened` | 套团队自己的 review checklist，对安全、性能、风格问题留 inline 评论，再加一条汇总评论 |
| Deploy verification | API，CD 流水线部署完调用 | 对新 build 跑冒烟测试，扫 error log 找回归，在部署窗口关闭前把 go / no-go 发到发布频道 |
| Docs drift | schedule，每周 | 扫上次运行以来合并的 PR，标出引用了已变更 API 的文档，向文档仓库开更新 PR |
| Library port | GitHub，`pull_request.closed` 过滤已合并的 PR | 把变更移植到另一门语言的平行 SDK，开一个对应的 PR |

要点：

- **一个任务可以叠加多种 trigger**。官网例子就是一个 PR review 任务每晚跑、由 deploy 脚本触发、还对每个新 PR 做反应
- **没有 schedule 也能活**：只有 API trigger 的，调 endpoint 才跑；只有 GitHub trigger 的，匹配事件才跑
- **不复用 session**：每个 GitHub 事件开一个新 session，两次 PR 更新就是两个独立 session
- **推送边界**：每个仓库在 run 开始时克隆，Claude 为它的更改建 `claude/` 前缀分支。推其他分支时的拒推检查见 [`02`](./02-Routines与Desktop持久调度.md)（2026-08-27 口径）
- **身份**：commits 和 PR 带你的 GitHub user，Slack 消息、Linear 工单用你关联的账户——出问题算你头上
- **限额**：最小间隔 1 小时；GitHub webhook 事件受 per-task 和 per-account 的小时级 cap 约束，超限的事件丢弃直到窗口重置；one-off 运行和其他 scheduled 运行计入同一个 hourly limit

**路 C：组合**。GitHub Actions 的 cron 拉起一个长 session → session 内 `/loop` 跑 30 分钟处理积压 → 时间到退出。兼顾循环响应性和成本可控。

**三条路怎么选（我的推荐）**：要「最简单先跑起来」，走路 A——你已经在用 GitHub Actions 的话，加一个 workflow 文件就行；要「托管零运维」，走路 B，但要 claude.ai 订阅，还得带着 research preview 的心态；要「响应快、能处理大积压」，走路 C。个人项目我默认路 A。

## ⑦ `.claude/loop.md` 模板

**官网规则**：

| 项 | 规则 |
|---|---|
| 路径 | `.claude/loop.md`（项目级，两个都存在时它优先）；`~/.claude/loop.md`（用户级，用于没有自定义的任何项目）。找到第一个就用 |
| 格式 | 纯 Markdown，无强制结构。像直接打 `/loop` 的 prompt 那样写 |
| 何时生效 | **只在裸 `/loop`（无 prompt）时**。它是裸 `/loop` 的单一默认 prompt，不是一张任务列表；命令行给了 prompt，Claude Code 就忽略它 |
| 改动 | 下一次迭代生效，loop 跑着也能改 |
| 回退 | 两处都没有 `loop.md`，回落到内置 maintenance prompt |
| 体积 | 超过 25,000 字节的部分被截断 |

**官网真实示例**（release 分支维护）：

```markdown
Check the `release/next` PR. If CI is red, pull the failing job log,
diagnose, and push a minimal fix. If new review comments have arrived,
address each one and resolve the thread. If everything is green and
quiet, say so in one line.
```

**构造示例**（非官方，按官网机制组织）。技术债巡检 `loop.md`：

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

配模板库的完整写法见 [`./03-loop.md模板库.md`](./03-loop.md模板库.md)。

## ⑧ CLI `/schedule`（管云托管 scheduled tasks）

> 上面讲的 `/loop` 管 **session 内**任务；这里的 `/schedule` 管**云托管 scheduled tasks**（挂在你的 claude.ai 账户下，跨机器持久）。两条命令**别混**。
>
> 云托管 scheduled tasks 的深度配置（API trigger 完整 curl、GitHub 事件与 PR 过滤字段、用量限额、connectors、时区）见 [`02`](./02-Routines与Desktop持久调度.md)。本节只补 CLI 入口和故障排除。

**官网口径**：

- 在任意会话里跑 `/schedule`，对话式地创建；也可以直接带一句描述。Claude 会问清网页对话框要收集的同样信息，再存到你的账户。别名 `/routines`
- 建成的样子像一场对话：Claude 追问 schedule、仓库、prompt 之后才保存。如果它回复你需要认证、或者连不上远程 claude.ai 账户，**任务没有建成**
- `/schedule` 建出来的任务带的是 **schedule trigger**。另外两类：API trigger 只能网页加；GitHub trigger 网页和 CLI 都行，CLI 要 v2.1.225+，而且得先装好 Claude GitHub App。Claude 加上 trigger 后会回一个指向被触发任务的链接
- 没有 schedule trigger 的任务没有「下次运行时间」，CLI 在保存或更新时不显示这一项

创建（官方原文示例）：

```text
/schedule daily PR review at 9am
/schedule clean up feature flag in one week
/schedule tomorrow at 9am, summarize yesterday's merged PRs
/schedule in 2 weeks, open a cleanup PR that removes the feature flag
```

在 CLI 给已有任务加 GitHub trigger：

```text
/schedule add a GitHub trigger to my nightly review for pull requests opened in acme/webapp
```

one-off 任务：用自然语言描述时间，Claude 按当前时间解析，保存前先确认绝对时间戳。跑完自动关闭，网页上标 **Completed**。要再跑一次，在网页的编辑对话框里选 **One-time** 或 **Once**，设新的日期和时间。**one-off 和其他 scheduled 运行计入同一个 hourly limit。**

自定义 cron：建完后在编辑对话框里选 **Custom** 输入表达式，或者用 `/schedule update`。每小时跑超过一次的表达式被拒。

管已有任务的子命令：

| 子命令 | 作用 | 依据 |
|---|---|---|
| `/schedule update` | 改任务，包括换成自定义 cron 表达式 | 2026-11-24 现行页面 |
| `/schedule list` | 列出账户下的任务 | 2026-08-27 口径 |
| `/schedule run` | 立即触发一次，不等下个 schedule 时间 | 2026-08-27 口径 |

> 注意：`/schedule`（管**云托管**任务）不等于 Desktop 的本机任务。后者在 Desktop app 里建任务时打开 **Only on this computer**，不是用 CLI 的 `/schedule`。详见 [`02`](./02-Routines与Desktop持久调度.md)。

## ⑨ 云托管 scheduled tasks 的 trigger 速查（指向 02 深化）

三种 trigger 的完整配置都在 [`02-Routines与Desktop持久调度.md`](./02-Routines与Desktop持久调度.md)，本篇 ⑥ 的路 B 只点到为止：

| 你想做的 | 去哪看 |
|---|---|
| API 触发（POST `/fire`）的完整 curl、header、响应 | 02 的「API trigger」节 |
| GitHub 事件支持哪三大类（Pull request / Release / Issue） | 02 的「GitHub trigger」节 |
| PR 过滤字段（author / title / body / base / head / labels / is draft / is merged）和运算符 | 02 的「GitHub trigger」节 |
| schedule 的时区（preset 用本地时间，纯 cron 按 UTC）、整点会晚几分钟 | 02 的「Schedule trigger」节 |
| hourly limit、最小间隔、connectors、fresh clone | 02 的「用量与限额」「环境与连接器」节 |
| `claude/` 分支前缀、运行时权限 | 02 的「运行时权限」节 |

## ⑩ 故障排除与踩坑

### `/schedule` 返回 Unknown command

CLI 在前置条件不满足时会**隐藏** `/schedule`——不是命令坏了，是前置没满足。下表以 2026-08-27 口径为底（routines 页的故障排除节本轮官方缓存未覆盖），标「现行页面」的两条是 2026-11-24 按现行页面更新的：

| 原因 | 怎么解 |
|---|---|
| 认证不是 claude.ai 订阅登录 | `/schedule` 要 claude.ai 订阅登录。API key 或 profile 场景提交时会提示 `/schedule is available with Claude for Enterprise — ask your admin about migrating from API-key access`；云厂商登录则只看到 Unknown command。shell 里的 `ANTHROPIC_API_KEY` / `ANTHROPIC_AUTH_TOKEN`、`settings.json` 里的 `apiKeyHelper`、挂着的 profile 凭证都会盖过 claude.ai 登录，先删掉或切走 |
| 功能标志拉取被禁 | shell 或 `settings.json` 的 `env` 块里设了 `DISABLE_TELEMETRY` / `DO_NOT_TRACK` / `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` / `DISABLE_GROWTHBOOK` 的，删掉 |
| 在网页会话里跑 CLI | 网页 session 不支持 `/schedule`，去 `claude.ai/code/routines` 管 |
| 组织策略关了 cloud sessions（云会话） | 服务端策略，本地改不了，找 Owner |
| **组织的 scheduled tasks 总开关被关**（现行页面） | Team 和 Enterprise 的 Owner 可以在 **Organization settings > Capabilities > Remote sessions** 关掉 **Scheduled tasks (Was Routines)** 开关（旧界面上叫 **Routines**）。关掉后已有任务停止运行、成员不能新建。找 Owner 开 |
| **Enterprise 用了自定义角色**（现行页面） | 还需要一个包含 scheduled tasks 权限的角色。让 Owner 在 **Organization settings > Roles** 里，把它加到该角色的 **Remote sessions** 节 |

版本时间线（2026-08-27 口径）：`claude update` 保持新版能避开一串已修问题——v2.1.213 前 routine prompt 以「不可信后台通知」进 session 可能被拒执行；v2.1.211 前没有 schedule trigger 的 routine 在 CLI 显示公元 1 年的 next run；v2.1.225+ 才能在 CLI 建 GitHub trigger。v2.1.227 起 Owner 关掉总开关后 `/schedule` 直接从菜单隐藏，更早的版本命令还在，但建和跑会被服务端拒。

兜底：不管 CLI 怎么配，`claude.ai/code/routines` 网页始终能建和管（组织策略全关除外）。CLI 修不好就直接走网页。

### `/loop` 与 `/goal` 踩坑

| 症状 | 原因 | 解法 |
|---|---|---|
| `/loop 5m` 按 `Esc` 停不掉 | 固定间隔 loop 不归 `Esc` 管 | 用自然语言：`cancel the deploy check loop` |
| 裸 `/loop` 跑一轮就停 | 某轮结束时 Claude 没排下一轮，默认就结束 | 需要「忘了排也续一轮」就设 `CLAUDE_CODE_LOOP_KEEPALIVE` |
| `/loop 7m ...` 实际不是 7 分钟 | cron 一分钟粒度，且要映射到干净步长 | 看 Claude 回显的实际间隔 |
| 定在 9:00 的 one-shot 提前跑了 | 整点半点的 one-shot 最多提前 90 秒 | 改成 `3 9 * * *` 这类偏移分钟 |
| `claude --continue` 找不回那个 loop 会话 | 第一句 prompt 就是 `/loop` 的会话被 `--continue` 跳过，也不在 picker 里 | 用 `claude --resume <session-id>`，或 `claude -p --continue` |
| resume 之后 loop 里的 MCP 工具没了 | `--mcp-config` 等 flag 不随 session 恢复 | resume 时把 `--mcp-config`、`--plugin-dir`、`--add-dir` 再传一遍 |
| 动态 loop 盯着的后台脚本 resume 后不跑了 | Background Bash 和 monitor 任务不恢复 | resume 后让 Claude 重新起监控 |
| Bedrock 上 `/loop` 行为和文档不一样 | v2.1.248 以下在这些平台上用不了动态间隔和内置 maintenance | 升到 v2.1.248+ |
| `claude -p "/goal ..."` 看起来卡死 | 默认文本输出到循环结束才打印 | 加 `--output-format stream-json --verbose` |
| `/goal` 报 `Goal paused` | API rate limit、usage limit，或 hook 结束了这一轮 | 发一条消息立即开始下一轮，或等 limit 重置 |
| `/goal` 报 `Goal cleared after an unrecoverable error` | 认证失败、磁盘满、余额耗尽、上下文溢出、模型不可用 | 修好原因，重新 `/goal <条件>` |
| `/goal` 命令不可用 | hooks 被整体禁用（`disableAllHooks` 为 `true`，或 managed settings 设了 `allowManagedHooksOnly`），或工作区未信任 | 找管理员；hooks 禁用的环境里用不了 goal |
| 设了 `ANTHROPIC_DEFAULT_HAIKU_MODEL` 后会话标题风格也变了 | 这个变量在所有用 small fast model 的地方生效，包括标题生成 | 接受副作用，或撤掉变量 |
| 动态 loop 里中途插话没被理会 | 2026-08-27 记录的已知限制（[issue #67880](https://github.com/anthropics/claude-code/issues/67880)），本轮官方文档未再提及，状态以官方为准 | 等这一轮跑完再说，或先把 loop 停掉 |

### Channels 踩坑

| 症状 | 原因 | 解法 |
|---|---|---|
| bot 不回消息 | Claude Code 没带 `--channels` 启动，bot 只在 channel 活着时才能回 | 退出，带 `--channels plugin:<name>@claude-plugins-official` 重启 |
| iMessage 通道起来就退，报 `authorization denied` | 没给终端 Full Disk Access，读不了 `~/Library/Messages/chat.db` | 系统设置 > 隐私与安全性 > 完全磁盘访问权限里加上终端 |
| `curl` 成功但事件没到 Claude | server 没被当成 channel 加载；通知被静默丢弃 | 跑 `/mcp` 看状态，`failed` 多半是依赖或导入错误；`claude --debug --dangerously-load-development-channels server:webhook` 看 `~/.claude/debug/<session-id>.txt` |
| `curl` 报 connection refused | 端口还没绑定，或上次残留的进程占着 | `lsof -i :<port>` 看谁在监听，`kill` 掉再重启 |
| `<channel>` 标签少了属性 | `meta` 的键带了连字符或别的字符，被静默丢弃 | 键只用字母、数字、下划线 |
| 启动看到 blocked by org policy | 组织没开 channels | 找管理员启用 |
| 自建 channel 没注册 | 开发 flag 在 `-p` 或 Agent SDK 下被忽略 | 在交互式会话里用 `--dangerously-load-development-channels` |
| 人不在时 session 卡住 | 撞上权限提示 | 用声明了 permission relay 的通道远程批，或在信任环境用 `--dangerously-skip-permissions` |
| GitHub Actions 定时任务被拒 | cron 最后修改者是 bot 账号，Human actor 检查不过 | 把它列进 `allowed_bots` |

### 本轮纠正的漂移（2026-11-24 复核）

| 项 | 2026-08-27 版 | 现行官网口径 |
|---|---|---|
| 命名 | 云托管叫 Routines | 改名 scheduled tasks（formerly routines），URL slug 未变 |
| 裸 `/loop` 某轮没排下一轮 | 自动安排约 20 分钟后的 fallback wakeup | 默认直接结束；`CLAUDE_CODE_LOOP_KEEPALIVE` 才多续一轮 |
| 动态 loop 与 jitter | jitter 对动态 loop 不生效 | 它的 pending wakeup 是 one-shot 任务，定在整点半点的会提前一点 |
| Bedrock 等平台的 `/loop` | 动态模式退化成固定间隔，裸 `/loop` 不跑 maintenance | v2.1.248+ 起各平台都支持动态间隔和内置 maintenance |
| 停固定间隔 loop | 按 `Esc` 清掉 pending wakeup 即可 | `Esc` / `Ctrl+C` 只管自定步调 loop，固定间隔要用自然语言取消 |
| `*/5` 任务 | 随 recurring 一律延后 | 提前 15 秒开始（上一轮后 4 分 45 秒） |
| `/goal` 遇到其他错误 | 普通限速不会打断 | 分「重试」（三次后暂停）和「暂停」两类 |
| `/goal` 清除原因 | 认证失败、余额耗尽、上下文溢出、模型不可用 | 新增「磁盘满到续不了登录」 |
| `/goal` 评估 token | 量级可忽略 | 在主轮花费之外另计 |
| Desktop 最小间隔 | 1 分钟 | Claude 设的是 1 分钟，表单里是 1 小时 |
| 云托管权限提示 | 无（自治） | 默认 auto mode |
| Channels | 只给了启动方式 | 补上 fakechat 完整跑法、自建 channel 的参考页与开发 flag |

## 参考来源

- [Run prompts on a schedule](https://code.claude.com/docs/en/scheduled-tasks)（`/loop` + cron 机制权威源，2026-11-24 复核；页面「Limitations」节本轮缓存未覆盖，沿用 2026-08-27 口径）
- [Keep Claude working toward a goal](https://code.claude.com/docs/en/goal)（`/goal` 权威源，2026-11-24 复核）
- [Push events into a running session with channels](https://code.claude.com/docs/en/channels) · [Channels reference](https://code.claude.com/docs/en/channels-reference)（2026-11-24 复核）
- [Automate work with scheduled tasks](https://code.claude.com/docs/en/routines)（云托管 scheduled tasks，页面已改名，slug 未变，2026-11-24 复核；故障排除与用量限额两节本轮缓存未覆盖）
- [Schedule recurring tasks in Claude Code Desktop](https://code.claude.com/docs/en/desktop-scheduled-tasks)（对比表，2026-11-24 复核）
- [Claude Code GitHub Actions](https://code.claude.com/docs/en/github-actions)（2026-11-24 复核）
- [Manage sessions](https://code.claude.com/docs/en/sessions) · [CLI reference](https://code.claude.com/docs/en/cli-reference)（resume 恢复范围、`--channels`、`--bg`，2026-11-24 复核）
- [Tools reference](https://code.claude.com/docs/en/tools-reference)（Monitor / `ScheduleWakeup` 条目，2026-08-27 口径，本轮缓存未覆盖）
- [claude-code CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)（`/loop` v2.1.71 落地，2026-08-27 口径）· [GitHub issue #67880](https://github.com/anthropics/claude-code/issues/67880)（动态模式插话限制，2026-08-27 记录，状态未重核）

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
