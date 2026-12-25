# Hermes Agent 的 Cron 与消息网关：让 Agent 在你不在场时按时干活，把结果送到你手上

> 对照 Hermes Agent 官方文档 [Scheduled Tasks (Cron)](https://hermes-agent.nousresearch.com/docs/user-guide/features/cron)、[Messaging Gateway](https://hermes-agent.nousresearch.com/docs/user-guide/messaging) 及 Cron 排障、脚本型任务、Cron 内部机制、心跳、循环、持久目标、各平台接入、Webhooks、A2A、接口服务、网关会话生命周期、产物投递各页（链接见文末）核实，核实日期 **2026-11-24**；版本以官方为准。

## 一、先建立心智模型：定时任务跑在哪，谁在计时

Hermes 的定时任务不是系统自带的 cron，也不是模型「记着」要做什么。它是网关进程里的一条后台计时线程，每六十秒扫一次到期任务。三句话概括它的本质。

任务存在磁盘上。所有任务写在 `~/.hermes/cron/jobs.json` 里，写入是原子的：先写临时文件，再改名。进程重启、机器重启，任务都在。

执行在一个全新的会话里。每次触发都开一个隔离的 Agent 会话，带着正常的静态工具列表，没有你当前聊天的任何上下文。所以任务的提示词必须自包含，这是新手最容易踩的坑。

结果要投递出去。产物可以回到创建任务的聊天，可以落到本地文件，也可以发到任何一个已配置的平台。

由第二条推出一条默认规则：定时任务里默认不能再建定时任务。Hermes 默认在定时执行的会话里禁用任务管理工具 `cronjob_manage`，防止调度循环失控；确实需要让定时任务自己排后续任务，在 `config.yaml` 里设 `cron.allow_agent_scheduling: true` 打开（官方默认 `false`）。

还有一条常被忽略：只有网关在跑，任务才会触发。普通的命令行聊天会话不会替你触发任务。要让任务自动跑，得有一个运行中的网关：前台用 `hermes gateway`，装成服务用 `hermes gateway start`。桌面应用会挂到本机的网关上，由它统一给每个 profile 的任务计时，所以你不需要把某个 profile 开着。

### 定时任务能做什么

| 能力 | 说明 |
|---|---|
| 一次性或周期任务 | 相对延迟、间隔、定时表达式、时间戳四种写法 |
| 全生命周期管理 | 暂停、恢复、编辑、立即触发、删除 |
| 中止在途运行 | 停掉一次还在跑的执行，不动它的日程 |
| 附着技能 | 零个、一个或多个 |
| 投递结果 | 回来源聊天、写本地文件、发到指定平台 |
| 不调模型 | 只跑脚本，标准输出原样送达，零 token |
| 事件触发 | 配了对应路由的 Webhook 一来事件就触发，不等下一个时间点 |

这些能力对你和对 Agent 是同一套。Agent 通过一个统一的工具 `cronjob_manage` 管理任务，动作式的操作有七个：创建、列出、更新、暂停、恢复、立即运行、删除。所以你可以直接用自然语言指挥，不用记命令。

## 二、建任务：三种方式

### 聊天里的斜杠命令

```bash
/cron add "in 30m" "Remind me to check the build"
/cron add "every 2h" "Check server status"
/cron add "every 1h" "Summarize new feed items" --skill blogwatcher
/cron add "every 1h" "Use both skills and combine the result" --skill blogwatcher --skill maps
```

第一个参数是日程，第二个是提示词。技能可以挂多个，重复写 `--skill` 即可。

### 独立的命令行

```bash
hermes cron create "every 2h" "Check server status"
hermes cron create "every 1h" "Use both skills and combine the result" \
  --skill blogwatcher \
  --skill maps \
  --name "Skill combo"
```

### 自然语言

```text
Every morning at 9am, check a tech news site for AI news and send me a summary on Telegram.
```

Hermes 在内部调用同一个工具。三种方式等价，选你顺手的；要进脚本、要可复现，用命令行。

## 三、调度语义与时区

### 四种日程写法

| 写法 | 例子 | 行为 |
|---|---|---|
| 相对延迟 | `30m`、`2h`、`1d` | 一次性，隔这么久触发 |
| 间隔 | `every 2h`、`every 30m` | 周期性，按固定间隔触发 |
| 定时表达式 | `0 9 * * *` | 标准五段式：分、时、日、月、星期 |
| 时间戳 | `2025-01-15T09:00:00` | 一次性，在指定时刻触发 |

两个要点。相对延迟和时间戳都是一次性的，触发一次后任务就从列表里消失，这是预期行为，不是丢了。格式写错的后果也要记牢：写坏的日程要么悄悄退化成一次性任务，要么被直接拒绝。所以建完必查一眼列表里的下次运行时间。

> 存疑：排障页说任务用本地时区，同一页的表达式对照表又把不带时区的时间戳例子解释成世界标准时间。稳妥的做法是不依赖时间戳，改用相对延迟，或先建一个几分钟后的测试任务验证。

### 每个任务可以钉住自己的时区

这是资料里最容易被略过、又最能救命的一条。计算下次运行时间时，时区按三级解析：任务自己钉住的时区，其次是 profile 的时区，最后是基础偏移。所有推进「下次运行时间」的代码路径都必须带上任务自己的时区，漏掉一处，症状是某个任务突然连发一轮，或者跳过某个时间点。

为什么必须这样设计。有一段修复逻辑专门对付「profile 的时区变了」这种情况：它拿任务存下来的时间和当前时区做墙钟比较，认为「还在未来」的就重新锚定到下一个时间点。对跟着 profile 时区走的任务，这是正确的修复。但对钉住了时区的任务，它存的偏移本来就和 profile 的不同，这段逻辑会把一个已经到期的触发误判成「还没到」，重新锚到下一次，任务于是永远不触发。所以钉了时区的任务会整个跳过这段修复。

两个相关字段是任务记录的顶层字段，不放在日程里面：`timezone` 和宽限分钟数 `grace_minutes`。它们在创建和更新两个入口校验。落盘的值损坏时，降级为 profile 时区，并对每个坏值警告一次，因为六十秒一轮的扫描不能被一条坏记录搞死。老的任务文件里没有这两个键，读取时都按缺省处理，不需要迁移。

### 任务记录长什么样

```json
{
  "id": "a1b2c3d4e5f6",
  "name": "Daily briefing",
  "prompt": "Summarize today's AI news and funding rounds",
  "schedule": {"kind": "cron", "expr": "0 9 * * *", "display": "0 9 * * *"},
  "skills": ["ai-funding-daily-report"],
  "deliver": "telegram:-1001234567890",
  "repeat": {"times": null, "completed": 42},
  "state": "scheduled",
  "enabled": true,
  "next_run_at": "2025-01-16T09:00:00Z",
  "last_status": "ok",
  "model": null,
  "provider": null,
  "script": null
}
```

| 字段 | 含义 |
|---|---|
| `schedule` | 日程对象，含类型、表达式和用于显示的文本 |
| `skills` | 附着的技能名列表 |
| `deliver` | 投递目标，可以带具体的聊天编号 |
| `repeat` | 重复次数上限和已完成次数 |
| `state`、`enabled` | 状态与是否启用 |
| `next_run_at`、`last_run_at` | 下次和上次运行时间 |
| `model`、`provider` | 任务自己钉住的模型和提供商，空表示跟随配置 |
| `script` | 脚本型任务要跑的脚本 |

### 状态字段要逐字读

`last_status` 由任务存储层在一次运行结束时写入，投递排队时还会被改写一次。五个取值，含义各不相同。

| 取值 | 含义 | 细节字段 |
|---|---|---|
| `ok` | Agent 跑成功，且投递已确认 | — |
| `delivery_queued` | Agent 跑成功，发送已交给持久投递队列，尚未落定，属于过渡态 | `last_delivery_queued` |
| `error` | Agent 运行失败 | `last_error` |
| `delivery_failed` | Agent 跑成功，但结果没送到目标 | `last_delivery_error`，此时 `last_error` 为空 |
| `blocked_config` | 派发前的校验拒绝了这次运行，没有白白消耗一次执行 | `last_error` |

官方特意强调：任何消费这个字段的地方都不该用「等于成功」来判断用户拿到了结果。你自己写监控时同理，排队中和投递失败都要单独处理。

### 用哪个模型、想多深

触发时的解析顺序是三级：任务自己钉的模型，其次是配置里的 `cron.model`，最后才是主 Agent 的模型。

| 层级 | 怎么设 | 效果 |
|---|---|---|
| 任务级 | 控制台、`hermes cron create` 或 `edit` 加模型参数，或直接改任务文件；`--pin` 锁定当前主模型，`--unpin` 解除 | 只影响这一个任务 |
| 任务群级 | `hermes config set cron.model <名称>` | 所有没有钉住的任务都用它，和聊天模型脱钩 |
| 跟随主模型 | 上面两样都不设 | 触发那一刻主模型是谁就用谁 |

三个细节。Agent 能在你明确要求时把任务钉在当前主模型上，但不能把任务指向另一个模型，因为钉模型是你说了算的事。换成哪个提供商，它特有的请求设置都会带进定时运行，和交互会话一样。无人值守最省心的是 `hermes setup --portal`，因为授权令牌会自动刷新。

推理深度也能按任务单独钉，取值共八档：`none`、`minimal`、`low`、`medium`、`high`、`xhigh`、`max`、`ultra`。设了就盖过全局的推理强度和按模型的覆盖设置，`none` 表示关闭思考。命令是 `hermes cron create` 或 `edit` 加 `--reasoning-effort high`，编辑时传空字符串就清除钉住。它故意不暴露给 Agent 的任务管理工具，模型配置始终由你决定。模型不支持的档位会被提供商截断，比如给上限是高的模型钉超高，实际按高运行。它对不调模型的脚本任务无效。用法很直接：重型的定时分析钉高，廉价的周期任务钉最低，不用动全局默认值。

### 崩溃之后：接单恢复

Agent 型的运行会一直保留它的触发身份，直到输出和一次持久的投递交接都被记录下来。调度器每一轮都会对账未完成的回执，进程重启之后也对。结果是已知终态的，直接交给投递队列，不再跑一遍 Agent。已经认领发送、却被打断的投递，状态保持未知，不会自动重试。

被打断的执行，或者找不到对应准备的触发，任务保持暂停，留给运维人员检查；恢复流程绝不会为它再开一次执行。暂停的任务不会被自动恢复。手动触发一个任务时，已知的同步执行失败会以非零退出码报告；后台派发则不给最终的成败结论。

## 四、附着技能与投递结果

### 附着技能的三条规矩

技能让定时任务有了现成的操作手册。挂技能的写法前面见过，重复写技能参数即可，零个、一个、多个都行。三条规矩要记住。

技能必须先装。附着的技能在任务运行时加载，没装就加载不到。先用 `hermes skills list` 确认它在。

名字大小写敏感，而且要和技能的目录名完全一致。任务里写的是简称、目录里是全名，是最常见的一种静默失败。

被任务引用的技能受到保护。上一篇讲过后台维护：任何任务引用的技能都不会被自动归档，哪怕那个任务已经暂停或禁用。所以给定时任务挂技能，等于顺手给它续了命。技能那一侧见 [Skills 与自我进化](./06-Skills与自我进化.md)。

### 投递目标

| 目标 | 需要什么 |
|---|---|
| `origin` | 投递到创建任务的聊天 |
| `local` | 对 `~/.hermes/cron/output/` 有写权限 |
| `telegram` | 环境变量文件里的 `TELEGRAM_BOT_TOKEN` |
| `discord` | `DISCORD_BOT_TOKEN` |
| `slack` | `SLACK_BOT_TOKEN` |
| `whatsapp`、`signal` | 对应网关已配置 |
| `matrix` | 主服务器已配置 |
| `email` | 配置文件里的邮件发送设置 |
| `sms` | 短信提供商已配置 |

此外还支持 Mattermost、家庭助理插件、钉钉、飞书、企业微信、微信、BlueBubbles、QQ 机器人，以及 Webhook。要发到某个具体的聊天，用「平台冒号聊天编号」的写法，比如 `telegram:-1001234567890`。

三条规则。目标名大小写敏感。平台必须已经配置好，否则响应被静默丢弃。投递失败不影响任务本身，它照常运行，只是结果发不出去，所以要养成看列表里错误字段的习惯。

命令行里用 `--deliver` 指定目标。失败通知可以和正常结果分开发：`--failure-deliver local` 把失败通知压到本地，不打扰共享频道；或者用同样的写法指到一个运维频道。不写这个参数，失败通知就跟随正常目标。

### 安静标记：没事别说话

监控类任务多数时候没有新闻。在提示词里约定：没有变化就只回复 `[SILENT]`。投递环节把它当成安静标记，于是只在真有事时才通知你。

一个陷阱：别让 Agent 在较长的解释里带上安静标记。只要回复里出现这个标记，整条投递就被压掉。写法要明确，比如「没有变化时只回复安静标记，不要加任何别的字」。

还有一点要分清：安静标记只管成功的运行。任务硬失败时，引擎会往投递目标发一条失败通知，这正是失败投递参数存在的理由。

### 回复的包装

默认情况下定时任务的回复带一个头和一个尾，对应的开关是 `cron.wrap_response`，默认为真。某些平台或集成对这种包装处理得不好，关掉即可：

```yaml
cron:
  wrap_response: false
```

## 五、脚本型任务：不调模型的定时器

### 它是什么

有些事你完全知道要发什么消息，不需要 Agent 来想，只需要一个脚本按时跑，输出落到聊天里。Hermes 把这叫「无代理模式」，是定时系统去掉模型之后的样子。

| 特性 | 说明 |
|---|---|
| 模型开销 | 零次调用，零 token，没有 Agent 循环 |
| 谁决定发不发 | 脚本。有输出就发，没输出就是安静的一轮 |
| 脚本类型 | `.sh` 和 `.bash` 用 bash 跑，其他扩展名用当前的 Python 解释器 |
| 自带环境 | 可以用 `--interpreter` 指定你自己维护的虚拟环境 |
| 路径限制 | 必须落在 `~/.hermes/scripts/` 里面，相对、绝对、波浪号写法都行 |
| 凭据 | 不继承 Hermes 进程环境里的提供商凭据 |
| 管理 | 和模型任务在同一个系统里，暂停、恢复、列表、日志、投递目标全一样 |

凭据那条容易漏：脚本要用什么密钥，得自己带进去，别指望从 Hermes 的环境里捡。

### 什么时候用

| 场景 | 例子 |
|---|---|
| 资源看门狗 | 每五分钟查内存、磁盘、显卡，只在越限时告警 |
| 持续集成的钩子 | 部署完成发提交号，构建失败发最后一百行日志 |
| 周期指标 | 每天九点取一次营收数字并排版 |
| 外部事件轮询 | 查一个接口，状态变了就告警 |
| 心跳 | 每隔几分钟证明主机还活着 |

反过来，需要 Agent 决定说什么的，用普通的模型任务：总结长文档、从信息流里挑有意思的条目、起草一条给人看的消息。判断标准是：脚本的输出本身就是要发的消息，就用脚本型。

### 从聊天里建

这条路的好处是不用编辑器、不用记参数。你描述想要什么，Hermes 写脚本、排日程、告诉你什么时候触发。一句「内存超过百分之八十五就每五分钟在 Telegram 提醒我一次」，它在底层做两件事：先写检查脚本到 `~/.hermes/scripts/memory-watchdog.sh`，再建一个不调模型的任务。

```python
cronjob(
    action="create",
    schedule="every 5m",
    script="memory-watchdog.sh",
    no_agent=True,
    deliver="telegram",
    name="memory-watchdog",
)
```

你不用自己说「不调模型」。只要消息内容完全由脚本决定，它就会选这条路；请求需要推理时，比如总结新议题、挑最有趣的标题、起草一句友好的提醒，它会退回模型驱动的路径。之后的管理也在聊天里：「今晚先停掉看门狗」「改成每十五分钟」，它调用同一个工具的暂停和更新动作。

> 存疑：入门指南把这个工具写成 `cronjob`，功能页和内部机制页写的是 `cronjob_manage`。以你版本里工具的实际定义为准。

### 从命令行建

三步：写脚本，排日程，验证。

```bash
cat > ~/.hermes/scripts/memory-watchdog.sh <<'EOF'
#!/usr/bin/env bash
# 内存超过 85% 才告警，否则保持安静
RAM_PCT=$(free | awk '/^Mem:/ {printf "%d", $3 * 100 / $2}')
if [ "$RAM_PCT" -ge 85 ]; then
  echo "RAM ${RAM_PCT}% on $(hostname)"
fi
# 输出为空就是安静的一轮，不发消息
EOF
chmod +x ~/.hermes/scripts/memory-watchdog.sh

hermes cron create "every 5m" \
  --no-agent \
  --script memory-watchdog.sh \
  --deliver telegram \
  --name "memory-watchdog"

hermes cron list
hermes cron run <job_id>    # 手动触发一次做验证
```

没有提示词，没有技能，没有模型。

## 六、四个实战模式

### 模式一：脚本取数，模型判断

监控一个网页，变了才通知。秘诀在「脚本」这个参数：每次执行前先跑一段脚本，它的标准输出成为 Agent 的上下文。机械的活交给脚本，抓取和比对；判断的活交给模型，这个变化值不值得说。

```python
# ~/.hermes/scripts/watch-site.py
import hashlib, json, os, urllib.request

URL = "https://example.com/pricing"
STATE_FILE = os.path.expanduser("~/.hermes/scripts/.watch-site-state.json")

req = urllib.request.Request(URL, headers={"User-Agent": "Hermes-Monitor/1.0"})
content = urllib.request.urlopen(req, timeout=30).read().decode()
current_hash = hashlib.sha256(content.encode()).hexdigest()

prev_hash = None
if os.path.exists(STATE_FILE):
    with open(STATE_FILE) as f:
        prev_hash = json.load(f).get("hash")

with open(STATE_FILE, "w") as f:
    json.dump({"hash": current_hash, "url": URL}, f)

if prev_hash and prev_hash != current_hash:
    print(f"CHANGE DETECTED on {URL}\n\n{content[:2000]}")
else:
    print("NO_CHANGE")
```

```bash
/cron add "every 1h" "If the script output says CHANGE DETECTED, summarize what changed and why it might matter. If it says NO_CHANGE, respond with just [SILENT]." --script ~/.hermes/scripts/watch-site.py --name "Pricing monitor" --deliver telegram
```

这个模式的好处是成本和事件成正比。没变化的那些轮，模型读完一句「没变化」就回一个安静标记。

### 模式二：周报

```bash
/cron add "0 9 * * 1" "Search the web for the top 5 AI news stories from the past week. Format as a clean summary with links. Keep it under 500 words." --name "Weekly AI digest" --deliver telegram
```

`0 9 * * 1` 是每周一上午九点。多来源汇总的要点是把每个来源、每一步都写进提示词，并限定篇幅。

### 模式三：仓库动态

每六小时查一次某个仓库的新议题、新合并请求和新发布，有就摘要，没有就安静。要点是提示词里把要跑的命令原样写进去，比如用 `gh issue list` 和 `gh pr list`，并限定只看最近六小时。定时 Agent 没有上一次运行的任何记忆，所有东西都得写明白。

一个容易误解的点：持久记忆是会加载的，存进记忆文件的长期偏好会带过来。但别把任务成败所系的细节托付给它。

### 模式四：定时采集

按间隔抓数据存成文件，再让模型分析趋势。脚本负责采集，模型负责分析，和模式一是同一个分工。

### 不用建任务的两种零开销选择

反复出现的看门狗，而脚本本身就能产出最终消息，用脚本型任务。已经运行在某个脚本里的一次性通知，比如持续集成的一步、提交后的钩子、部署脚本，用 `hermes send` 把标准输出或一个文件直接送给 Telegram、Discord、Slack 等平台，不必建任务。

## 七、排障

排障按四类走：时间、投递、权限、技能加载。按顺序查，绝大多数问题落在这四类里。

### 任务不触发

| 检查 | 做什么 |
|---|---|
| 任务在不在、活不活 | `hermes cron list`，状态应是活跃，不是暂停也不是已完成。已完成说明重复次数用尽，编辑任务重置 |
| 日程对不对 | 对照四种写法；写坏的会悄悄退化或被拒 |
| 网关在不在跑 | 见下 |
| 系统时钟和时区 | 运行 `date`，再对比列表里的下次运行时间 |

网关这一条最容易漏。任务是网关的计时线程触发的，每六十秒一轮。调试时可以手动触发一轮，命令是 `hermes cron tick`，但它仍然需要网关：它不会替你启动网关。没有网关在跑时，模型任务会被跳过并记录下来，列表里能看到，等网关起来后的下一轮才补上。

### 结果收不到

| 检查 | 原因 | 解法 |
|---|---|---|
| 目标名 | 大小写敏感，写错则静默丢弃 | 对照目标表 |
| 平台凭据 | 没配置 | 补上环境变量或配置 |
| 安静标记 | 提示词让 Agent 把标记混在长回复里 | 改成只回复安静标记 |
| 平台权限 | 见下 | 给机器人相应权限 |
| 回复包装 | 平台不适应头尾包装 | 关掉 `cron.wrap_response` |

平台权限最常见的三种：Telegram 机器人必须是目标群或频道的管理员；Discord 机器人要有在目标频道发消息的权限；Slack 机器人要被加进工作区，并有写聊天的权限范围。

还有一种情况只出现在云端或团队网关上。平台的凭据不在你本地的环境变量里，而在中继连接器里，这时只有运行中的网关才能发送。单独手动触发一个任务时，Hermes 会通过接口服务把这次运行转给网关，这要求接口服务已启用，并配有至少十六位的密钥。网关连不上时，报的是「请启动网关」一类错误，而不是误导性的「平台未配置」。启动网关再试。

### 技能没加载

先用 `hermes skills list` 确认技能已安装，没有就先装。再核对名字：大小写敏感，必须和技能目录名完全一致。

## 八、心跳、会话内循环、持久目标：它们和定时任务怎么分工

Hermes 里有四种「让它自己动起来」的机制。名字像，分工不同，选错了会白烧 token。

### 心跳：给当前会话一条循环指令

`/heartbeat` 给**当前会话**设一条循环指令。会话空闲、且间隔到了，这条提示词就作为一次普通的用户轮次触发：同一个对话、同一份上下文、同一份提示缓存。

```text
/heartbeat every 10m Check the deployment and report meaningful changes
```

| 命令 | 作用 |
|---|---|
| `/heartbeat every <间隔> <提示词>` | 设置或替换。间隔可写 `90s`、`10m`、`2h`、`1d`，最短六十秒 |
| `/heartbeat` 或 `status` | 显示心跳、间隔和下次触发时间 |
| `/heartbeat pause` | 停止触发但不清除 |
| `/heartbeat resume` | 恢复，并重新锚定计时器，不会立刻补一次过期的 |
| `/heartbeat clear` | 移除 |

`/hb` 是别名。命令行、终端界面、桌面端和网关平台都能用，Slack 上写成 `/hermes heartbeat`。

行为上有六条，每条都对应一个你可能会遇到的现象。

只在空闲时触发。心跳从不打断正在跑的一轮。轮到它时 Agent 正忙，就等到下一次空闲轮询。在网关里，被监视的空闲会话会主动醒来，不需要新的入站消息。

错过的触发合并成一次。会话忙了很久，或者进程没在跑，隔了几个间隔，你只会得到一次心跳轮次，不会收到一堆积压。计时器每次触发后重新锚定。

用户消息优先。排队中的用户消息总是先处理，心跳等输入队列清空。

归设置它的那个面所有。从聊天里设的心跳由网关触发、回复到那个聊天，即使同一个会话正开在桌面端。

状态跟随会话，但有自己的边界。它存在会话存储里，键是「心跳冒号会话编号」，并跟随上下文压缩带来的会话轮转。在消息网关里，通过重置、切换或挂起离开一个对话，会清掉它的心跳；恢复那个归档的对话不会把它救回来。触发要求拥有它的进程在跑：命令行会话或网关。

没话说就安静。网关里的一次心跳轮次可以只以安静标记结束，这时什么都不发。心跳工作期间不打字指示、不发工具进度、不发流式草稿。它投递的结果不引用设置心跳的那条消息。审批提示和失败仍然可见。

还有一条防呆：注入的提示词告诉 Agent，没有有意义的变化就简短回复并停下，避免空闲心跳自己制造工作。

### 会话内循环：定时地「再做一遍」

`/loop` 在**当前会话里**按节奏重复跑一段提示词或一个斜杠命令。每次唤醒是一次真实的 Agent 轮次：读最新状态，干活，汇报，然后安静到下一次。`/proactive` 是它的别名。

```text
/loop 5m check the deploy status and tell me if it's live yet
/loop 10m /recap
```

第一次唤醒立刻发生，之后按节奏来。节奏有两种。

固定间隔，你定钟。给一个间隔，比如 `30s`、`5m`、`2h`、`1h30m`，它就按这个节奏触发。适合被观察的东西按自己的时间线变化。

自适应节奏，Hermes 定钟。省略间隔，它自己掌握节奏：从下限开始，默认一分钟；回复不再变化时按指数退避，两分钟、四分钟、八分钟，直到上限，默认十五分钟。回复一变，立刻回到下限。变化检测是本地的摘要比较，时间戳被忽略，所以空等不多花钱。

一句话：外部时钟驱动的事用固定间隔，工作本身决定节奏的事用自适应。

| 停止条件 | 怎么触发 |
|---|---|
| Agent 认为做完了 | 唤醒提示词教它在任务结束时单独一行写上 `LOOP_COMPLETE` |
| 次数上限 | `--times N`，唤醒若干次后停 |
| 条件达成 | `--until <条件>`，每次唤醒后由辅助裁判对照条件检查；裁判判定条件无法达成时，循环暂停并给出原因 |
| 你 | `/loop stop`，或 `/loop pause` 留着以后用 |
| 兜底预算 | `loops.max_ticks`，默认一百次，到了就暂停；设为零不限 |

```text
/loop 2m poll CI --times 30
/loop 5m watch the queue --until queue depth reaches zero
```

关闭窗口不等于循环停了。在桌面端和控制台聊天里，带活跃循环或心跳的会话不受「断开会话回收」影响，唤醒和结果等你回来时都在。但后端进程本身必须活着。要无人值守地跑循环，把会话放在长驻的后端上，比如远端的 `hermes serve` 或控制台。

### 持久目标：做到成为止

`/goal` 给 Hermes 一个跨轮次存活的目标。每轮结束后，一个轻量的裁判模型检查目标是否已由最后一条回复达成；没有，就往同一个会话里自动喂一条继续提示，接着干。直到目标达成、你暂停或清除它，或者轮次预算用完。

```text
/goal Fix every failing test in tests/hermes_cli/ and make sure scripts/run_tests.sh passes for that directory
```

设置后第一轮立刻开始，不用另发消息。默认预算是二十轮，提示里会显示「目标已设置，二十轮预算」。裁判每轮给出三种裁决之一：完成、继续、受阻。

| 命令 | 作用 |
|---|---|
| `/goal <目标>` | 设置或替换目标，并立刻开始第一轮 |
| `/goal -- <目标>` | 目标文本以控制词开头时用 |
| `/goal draft <目标>` | 从一句话起草一份结构化的完成契约，再设为目标 |
| `/goal show` 或 `status` | 显示目标、完成契约、状态和已用轮次 |
| `/goal pause`、`resume`、`clear` | 暂停、恢复（轮次计数归零）、清除 |
| `/goal wait <pid> [原因]` | 停在一个后台进程上，进程退出后自动恢复 |
| `/goal unwait` | 放弃等待，立刻恢复 |
| `/goal gate add <命令>` | 加一道质量闸：目标被判完成前必须通过的 shell 命令 |

两条边界。目标是单会话的，不会创建看板卡片，也不会分派给别的 profile。消息平台上，添加质量闸需要显式配置的网关管理员，列出、移除、清除的命令则保留用于恢复。协议层面，ACP 目前不提供这个命令。

### 四者对照

| | 定时任务 | 心跳 | 会话内循环 | 持久目标 |
|---|---|---|---|---|
| 跑在哪 | 每次一个全新会话 | 当前会话 | 当前会话 | 当前会话 |
| 驱动 | 时钟 | 时钟，且会话空闲 | 时钟 | 裁判判断是否达成 |
| 活多久 | 完全持久，独立于所有会话 | 状态持久；进程在跑才触发 | 进程在跑才触发 | 直到达成或预算用完 |
| 数量 | 不限 | 每会话一个 | 设置新的即替换旧的 | 设置新的即替换旧的 |
| 上下文 | 没有，提示词须自包含 | 完整 | 完整 | 完整 |
| 适合 | 常驻任务、报表、看门狗、投递 | 在这个线程里盯着某事 | 轮询外部状态、跑到全绿 | 需要你反复说「继续」的任务 |

选法就三句。提示词需要对话的上下文，用心跳或循环。是一个自包含的活，用定时任务。是单一的、有完成标准的活，用目标。

## 九、消息网关：一个进程接住所有平台

网关是一个长驻的后台进程。它做四件事：连上你配置的所有平台，管理会话，跑定时任务，投递语音消息。官方列出的平台有二十多个，从 Telegram、Discord、Slack 到飞书、企业微信、微信、钉钉、QQ。

一句话理解它的位置。每个平台的适配器负责收，收到后交给按聊天划分的会话存储，再派给 Agent 处理，回复沿原路回去。平台适配器只管协议；会话、记忆、工具、技能对所有平台是同一套。

### 启动

| 命令 | 用途 |
|---|---|
| `hermes gateway setup` | 交互式向导：选平台、填凭据、生成配置。飞书、企业微信、钉钉等有扫码路径 |
| `hermes gateway` | 前台运行，适合调试 |
| `hermes gateway start` | 启动已安装的服务，适合常驻 |
| `hermes gateway status` | 看各平台状态，可加 `--profile` 看指定 profile |

关于「已启用」要说清一件事。向导保存了凭据，就能让一个基于凭据的平台启用，不需要在配置文件里写平台条目；但显式的 `platforms.<名称>.enabled: false` 仍然会关掉它。另一个 profile 永远不继承服务进程自己的凭据。桌面端和控制台里的「已保存」只表示凭据存下了，不表示网关在跑，也不表示平台已连上。一个已启用的平台，完全可能正确地显示「网关已停止」。

### 用户授权

谁能跟你的 Agent 说话，由每个平台自己的名单策略决定，思路相同：默认开放还是默认白名单，以及名单里写什么标识。

| 平台 | 名单变量 | 标识是什么 |
|---|---|---|
| Telegram | `TELEGRAM_ALLOWED_USERS` | 扫码建机器人时自动写入 |
| Discord | `DISCORD_ALLOWED_USERS` | 平台用户标识 |
| Slack | `SLACK_ALLOWED_USERS` | 成员编号，形如 `U01ABC2DEF3` |
| WhatsApp | `WHATSAPP_ALLOWED_USERS` | 带国家码的手机号，不带加号 |
| 钉钉 | `DINGTALK_ALLOWED_USERS` | 钉钉用户编号，由组织管理员设置 |
| 企业微信 | `WECOM_ALLOWED_USERS` | 用户编号，配合访问策略 |
| 微信 | `WEIXIN_ALLOWED_USERS` | 配合访问策略 |
| QQ | `QQ_ALLOWED_USERS` | 用户的 OpenID |
| 飞书 | `FEISHU_ALLOWED_USERS` | 用户的 Open ID |

一个通用原则值得单独说：令牌就是控制权。Telegram 的机器人令牌谁拿到谁就能控制你的机器人，泄露了立刻吊销。各平台的密钥同理。

### 会话路由

每条进来的消息先被描述成一个「来源记录」，路由和隔离都靠它。

| 字段 | 默认 | 用途 |
|---|---|---|
| `platform` | 必填 | 平台枚举 |
| `chat_id` | 必填 | 平台级的聊天、群或频道编号 |
| `chat_type` | `dm` | 私聊、群、频道或线程，决定会话键的生成和隔离 |
| `user_id` | 无 | 平台用户标识，用于授权和按用户隔离 |
| `user_name` | 无 | 显示名，注入系统提示词 |
| `thread_id` | 无 | 论坛话题、Discord 线程或 Slack 线程 |
| `guild_id` | 无 | Discord 服务器、Slack 工作区或 Matrix 服务器的范围标识 |
| `parent_chat_id` | 无 | 当前编号指线程时，它的父频道 |
| `is_bot` | 假 | 发送者是机器人或 Webhook |
| `role_authorized` | 假 | 适配器按平台角色而非用户编号放行 |

会话键决定这条消息属于哪个对话。会话编号的格式是「日期时间加八位十六进制」，键到编号的映射存在会话目录下的 `sessions.json` 里。每条记录还累计着令牌用量和估算费用，重启后靠持久化的来源和平台把回复送回原处。

隔离策略主要是一个开关：`group_sessions_per_user`，默认为真，共享群里每个用户有自己的会话。两个人在同一个频道里说话，Hermes 当成两段互不相干的对话。设为假，整个房间共用一段对话。共用有代价，三条都要掂量：大家分摊上下文增长和 token 成本；一个人很长的工具任务会把其他人的上下文撑大；一个人正在进行的运行可能打断另一个人的追问。

并发也按会话键追踪。默认设置下，一个人打断自己的在途请求只影响他自己；关掉隔离后，整个房间共用一个运行槽，不同人的后续消息会互相打断或排队。

Discord 在这条链路上还多几道门，按顺序是：授权、提及检查、会话查找、会话记录加载、Agent 执行、回复投递。服务器频道里默认只有被提到才回应；私聊里每条都回。一条消息艾特了别人却没艾特机器人，它默认保持沉默，免得插进别人的对话。想开一个不用每次艾特的求助频道，把频道加进免提及名单 `DISCORD_FREE_RESPONSE_CHANNELS`，或者用 `DISCORD_REQUIRE_MENTION=false` 全局关掉提及要求。免提及的频道默认直接在频道里回复、不自动开线程；`discord.free_response_auto_thread: true` 可以两者都要。

### 消息投递

回复默认回到来处。定时任务和通知另有一个「主频道」的概念，作为常驻的默认落点：Telegram 在聊天里打 `/sethome`，把当前聊天设为主频道，这条命令可以用 BotFather 加进机器人的命令菜单；企业微信、微信、钉钉和 QQ 各有主频道变量，见后文各平台小节。

平台之间的能力并不对齐，选平台前先看下一节的总表。

## 十、平台接入总表

### 能力对不对齐，先看这张表

官方的能力矩阵按七项能力比较各平台。下表是其中主要平台的摘录，有表示支持，空白用短横表示不支持。

| 平台 | 语音 | 图片 | 文件 | 线程 | 表情回应 | 输入指示 | 流式 |
|---|---|---|---|---|---|---|---|
| Telegram | 有 | 有 | 有 | 有 | — | 有 | 有 |
| Discord | 有 | 有 | 有 | 有 | 有 | 有 | 有 |
| Slack | 有 | 有 | 有 | 有 | 有 | 有 | 有 |
| Mattermost | 有 | 有 | 有 | 有 | — | 有 | 有 |
| Matrix | 有 | 有 | 有 | 有 | 有 | 有 | 有 |
| WhatsApp | — | 有 | 有 | — | — | 有 | 有 |
| WhatsApp 云接口 | 有 | 有 | 有 | — | — | 有 | — |
| Signal | — | 有 | 有 | — | — | 有 | — |
| 电子邮件 | — | 有 | 有 | 有 | — | — | — |
| 短信 | — | — | — | — | — | — | — |
| Microsoft Teams | — | 有 | — | 有 | — | 有 | — |
| LINE | — | 有 | 有 | — | — | 有 | — |
| 飞书 | 有 | 有 | 有 | 有 | 有 | 有 | 有 |
| 钉钉 | — | 有 | 有 | — | 有 | — | 有 |
| 企业微信 | 有 | 有 | 有 | — | — | — | — |
| 微信 | 有 | 有 | 有 | — | — | 有 | — |
| QQ | 有 | 有 | 有 | — | — | 有 | — |

七项的含义。语音是语音合成的回复或语音消息转写。图片和文件是收发。线程是分话题的对话。输入指示是处理时的「正在输入」。流式是靠编辑消息实现的渐进更新。

两点提醒。企业微信在矩阵里流式一栏为空，但它的接入页说原生流式跟随全局的流式开关，而那个开关默认关闭，所以矩阵反映的应是默认状态。另有一个标为实验性的中继机制，它不是聊天平台，而是把 Discord、Telegram、Slack、WhatsApp 的凭据交给外部连接器代持，能力在握手时逐个协商，不按这张表算。

### 凭据与配置要点

| 平台 | 怎么连 | 所需凭据 | 配置要点 |
|---|---|---|---|
| Telegram | 机器人接口 | `TELEGRAM_BOT_TOKEN` | 向导里扫码建机器人，自动写入令牌和允许用户 |
| Discord | 机器人 | 机器人令牌 `DISCORD_BOT_TOKEN` | 频道里默认要艾特；免提及名单可开 |
| Slack | 套接字模式，走 WebSocket | 机器人令牌 `xoxb-` 加应用级令牌 `xapp-` | 用生成的清单建应用，一次配好权限、事件和命令 |
| WhatsApp | 内置桥接，模拟网页版会话 | 扫码配对 | 非官方接口，有封号风险；用专门的号码 |
| 飞书 | WebSocket 或 Webhook | 应用标识和应用密钥 | 权限、事件、回调三样都要配，然后发版本 |
| 企业微信 | 智能机器人的 WebSocket 网关 | 机器人编号和密钥 | 访问策略默认开放，建议改白名单 |
| 微信 | 长轮询 | 扫码登录后自动保存 | 机器人身份，普通群多半不可用 |
| 钉钉 | Stream 模式，长连接 | 应用的 Client ID 和 Client Secret | 群里要艾特；先装依赖 |
| QQ | 官方机器人接口第二版 | App ID 和 App Secret | 先开意图；沙箱模式只能收沙箱消息 |

其余平台，包括 Signal、短信、电子邮件、Matrix、Mattermost、家庭助理插件、BlueBubbles、Teams、LINE、ntfy、元宝等，本篇资料没有它们的凭据细节，以官方各自的接入页为准。定时任务投递到它们时的前提只有一条线索：电子邮件要配好简单邮件传输设置，Matrix 要配好主服务器，短信要配好短信提供商。

### Telegram、Slack、WhatsApp 的要点

#### Telegram

**Telegram。** 最快的路是向导里的扫码创建：在控制台或桌面端的消息页点「扫码创建」，用 Telegram 扫一下，Hermes 替你建好机器人、识别你的用户编号，把令牌和允许用户写进当前 profile 的环境变量文件，然后重启网关。手动建的话，找官方的机器人管理工具发新建命令，起一个显示名和一个以 bot 结尾的用户名，换来一枚令牌。群里的消息能不能都被机器人看到，取决于它的隐私模式，用 `/setprivacy` 控制。机器人没有真正的在线状态点，可选项是把机器人的简短描述写成在线或离线，开关是 `status_indicator`，默认关闭，因为那会改动机器人的全局资料；只有干净关闭网关才会写离线，硬崩溃会留下最后一次的状态。

先说一种例外。在开了团队网关的云端实例上，Telegram（还有 Discord 和 Slack）是通过一个共享的 Hermes 机器人触达你的 Agent 的，你自己的机器人不在那里运行：网关每次启动都会关掉直连，好让实例空闲时能休眠。这时消息页的 Telegram 卡片显示的是「经由团队网关」，不是「扫码创建」。关联账号的做法：点「关联 Telegram」，Hermes 显示一条一次性消息（形如 `/link AB12CD`）、一个二维码和一个「打开 Telegram」按钮；用手机扫码或点按钮打开共享机器人，用你想用的账号把那条消息发给它；机器人看到消息后，卡片就列出这个账号，以后给共享机器人发消息就是在跟你的 Agent 说话。按钮能用的前提是网关在跑。想在共享机器人之外再跑自己的机器人，在实例的环境里设 `GATEWAY_RELAY_ALLOW_DIRECT_PLATFORMS=true`，代价是实例永不休眠。

手动接入是五步，前两步上面带过，这里补全。

**第一步，建机器人。** 再补三个细节：用户名必须唯一，例如 `my_hermes_bot`；令牌形如 `123456789:ABCdefGHIjklMNOpqrSTUvwxYZ`；泄露了立刻用 `/revoke` 吊销。几条可选的定制命令：

| 命令 | 作用 |
|---|---|
| `/setdescription` | 开始聊天之前显示的「这个机器人能做什么」 |
| `/setabouttext` | 机器人资料页上的简短介绍 |
| `/setuserpic` | 上传头像 |
| `/setcommands` | 定义命令菜单，即聊天里的 `/` 按钮 |
| `/setprivacy` | 控制机器人能否看到全部群消息 |

`/setcommands` 官方给的起步组合是 `help`、`new`、`sethome` 三条，最后一条就是把当前聊天设为主频道。

**第二步，隐私模式。** 它默认开着，是群里用机器人时最常见的困惑来源。开着时，机器人只看得到四类消息：以 `/` 命令开头的；直接回复机器人自己消息的；服务消息，比如成员进出和置顶；机器人当管理员的频道里的消息。关掉之后才收得到群里的每一条。路径是给 BotFather 发 `/mybots`，选中机器人，进「机器人设置 > 群组隐私」，关掉。改完必须把机器人移出群再拉回去，因为 Telegram 在机器人入群时就缓存了隐私状态。不想动全局设置，就把机器人提升为群管理员，管理员机器人总能收到所有消息。

**第三步，找自己的用户编号。** 访问控制认的是数字编号，不是用户名。给 `@userinfobot` 发条消息，它立刻回你的编号；`@get_idbot` 是另一个可靠选择。

**第四步，写配置。** 在环境变量文件里加两行：

```bash
TELEGRAM_BOT_TOKEN=123456789:ABCdefGHIjklMNOpqrSTUvwxYZ
TELEGRAM_ALLOWED_USERS=123456789    # 多个用户用逗号分隔
```

不想手写，跑 `hermes gateway setup` 选 Telegram，向导会问机器人令牌和允许的用户编号，替你写好。

**第五步，启动。** 运行 `hermes gateway`，机器人几秒内上线，发条消息验证。

不设 `TELEGRAM_ALLOWED_USERS` 的后果要记牢：网关出于安全，默认拒绝所有用户。

主频道的细节有四条。

| 要点 | 内容 |
|---|---|
| 怎么设 | 任意聊天里发 `/sethome`，私聊或群都行；定时任务的结果投递到这里 |
| 手动设 | `TELEGRAM_HOME_CHANNEL=-1001234567890`，显示名用 `TELEGRAM_HOME_CHANNEL_NAME="My Notes"` |
| 编号规则 | 群聊编号是负数，如 `-1001234567890`；你的私聊编号就是你的用户编号 |
| `@用户名` | 只对公开频道或超级群有效。填个人的用户名，Telegram 回「Chat not found」，所以私聊主频道要用数字编号 |

私聊开了话题模式之后，投到根聊天的定时消息会落进只供系统使用的大厅：在那里回复开不了会话，只会看到「主聊天保留给系统命令」的提示。建一个专门的话题，例如 `Cron`，再设 `TELEGRAM_CRON_THREAD_ID=<话题编号>`；它只对定时投递生效，优先于 `TELEGRAM_HOME_CHANNEL_THREAD_ID`。

群聊的授权是三道正交的门，环境变量和配置文件里 `gateway.platforms.telegram.extra` 下的键一一对应。

| 门 | 环境变量 | 配置键 | 管什么 |
|---|---|---|---|
| 全局发送者 | `TELEGRAM_ALLOWED_USERS` | `allow_from` | 私聊、群、论坛全部生效，名单里的人随时能调用机器人 |
| 仅群聊的发送者 | `TELEGRAM_GROUP_ALLOWED_USERS` | `group_allow_from` | 只授权这些人在群和论坛里调用，不给私谈权限 |
| 整个聊天 | `TELEGRAM_GROUP_ALLOWED_CHATS` | `group_allowed_chats` | 这些群或论坛的任何成员都被授权，适合以群成员身份当访问凭证的团队机器人 |

三道门里都可以写 `*`，表示放开任意发送者或聊天。在配置文件里改名单，下一条消息就生效，不用重启网关；环境变量文件里的值仍然优先于配置文件。负数的群编号要放进 `TELEGRAM_GROUP_ALLOWED_CHATS`，别放进发送者白名单。早先 `TELEGRAM_GROUP_ALLOWED_USERS` 是唯一的开关，很多人往里放的是群编号；为了向后兼容，以 `-` 开头的值仍被当作群编号，同时记一次弃用警告，新配置请改用 `TELEGRAM_GROUP_ALLOWED_CHATS`。

群里什么时候回。`TELEGRAM_ALLOWED_USERS` 在群里照样生效，只有授权用户能触发机器人。`telegram.require_mention: true` 让机器人不接普通群聊，开了之后群消息只在四种情况下被接受：对机器人某条消息的回复；`@机器人用户名`；`/命令@机器人用户名`；匹配 `telegram.mention_patterns` 里某个正则唤醒词。不设或设为假，保持原来的开放群行为，机器人回应它看得到的普通群消息。

唤醒词有五条规则：用的是 Python 正则；大小写不敏感；文本消息和媒体的说明文字都会检查；非法的正则被忽略并在网关日志里警告，不会让机器人崩；只想匹配开头就用 `^` 锚定。不带说明文字的语音消息没有文本可匹配，只能靠回复或艾特唤醒；设 `voice_mention_patterns: true` 可以先把这条群语音转写再匹配，默认关闭，因为开着的话群里每条没指名的语音都要送去转写，这一轮会复用这份转写。

还有四个键值得知道。

| 键 | 作用 |
|---|---|
| `telegram.ignored_threads` | 让机器人在指定的论坛话题里保持沉默，即使这个群本来允许自由回应或提及触发 |
| `telegram.allowed_topics` | 话题白名单。设了之后，其他群或话题的消息一律忽略，每个聊天或话题的首次丢弃记一条信息级日志；私聊从不过滤。General 话题和没有话题编号的消息归一化为编号 `1`；白名单判定先于 `ignored_threads` 执行 |
| `telegram.free_response_chats`、`telegram.free_response_topics` | 对整个聊天或单个论坛话题豁免提及要求 |
| `telegram.exclusive_bot_mentions` | 一个群里有多个 Hermes 机器人时保持路由确定，默认开启。消息指名了一个或多个机器人时，只有被指名的 profile 处理，其余机器人在回复和唤醒词的回落逻辑之前就忽略它 |

只看不说也有开关。`allowed_chats` 圈定机器人在哪里回应，`group_allowed_chats` 授权用作观察上下文的共享群会话，两者填同一批编号；再设 `require_mention: true` 和 `observe_unmentioned_group_messages: true`。效果是：这些聊天里没艾特机器人的群消息，会作为观察到的上下文追加进共享会话的记录，但不派发 Agent；之后的一次艾特、回复或唤醒词命中可以用上这些上下文。观察到的上下文只有文字，没带触发词的图片、视频、文件只是缓存下来，观察记录里给出保存路径，等有人问起时 Agent 自己去打开。环境变量的写法是 `TELEGRAM_ALLOWED_CHATS`、`TELEGRAM_GROUP_ALLOWED_CHATS` 和 `TELEGRAM_OBSERVE_UNMENTIONED_GROUP_MESSAGES=true`。它的前提仍是 Telegram 得把普通群消息送到网关，也就是先关隐私模式或把机器人设为管理员。

访客模式放宽的是整群白名单这道硬门。`guest_mode: true`（或 `TELEGRAM_GUEST_MODE=true`，默认假）之后，不在白名单里的群，只有显式艾特机器人的消息才被处理，而且每一轮都要艾特，没有会话粘性。私聊和白名单里的群不受影响。频道帖子拿不到这个豁免，因为任何有发帖权的人都能借此绕过白名单；要用频道，把它的编号加进 `allowed_chats`，并在帖子里艾特机器人。

命令菜单。网关启动时自动注册命令菜单，内容来自中央的斜杠命令注册表加上合格的插件和技能命令，再截断到 Telegram 能可靠接受的长度：默认上限六十条。Telegram 允许最多一百条，但过大的载荷可能失败，Hermes 把配置值钳制在 1 到 100。要让某些命令留在菜单里，在配置文件的 `platforms.telegram.extra.command_menu` 下设 `max_commands`、`priority_mode`（`prepend`、`append`、`replace` 三选一）和 `priority` 列表。完整命令列表用 `/commands` 看。菜单有上限，内联模式没有：在 BotFather 里用 `/setinline` 打开一次，之后在任意聊天里输入 `@机器人用户名` 加关键词，就能搜到全部命令和已装的技能；结果只提供给通过网关白名单的用户。

斜杠命令的权限可以分两级。默认每个授权用户能跑每条命令。在 `platforms.telegram.extra` 里加 `allow_admin_from`，名单里的人能跑全部已注册的斜杠命令，内置的和插件注册的都算；只在 `allow_from` 里的人只能跑 `user_allowed_commands` 列出的命令，外加永远放行的 `/help` 和 `/whoami`。普通聊天不受影响，非管理员照样能跟 Agent 对话，只是触发不了任意命令。私聊的管理员身份不等于群里的管理员身份，群另有一份 `group_allow_admin_from` 和 `group_user_allowed_commands`。某个范围没设 `allow_admin_from`，这个范围的命令门控就整个不启用，老配置照常工作。`/whoami` 会显示你当前的范围、级别（管理员、用户或不限制）和能跑的命令。

收消息有两种方式，默认长轮询。

| | 长轮询（默认） | Webhook |
|---|---|---|
| 方向 | 网关到 Telegram，外呼 | Telegram 到网关，入站 |
| 适合 | 本地、常驻服务器 | 能按入站流量自动唤醒机器的云平台 |
| 配置 | 不用额外配置 | 设 `TELEGRAM_WEBHOOK_URL` |
| 空闲成本 | 机器必须一直运行 | 机器可以在两条消息之间休眠 |

```bash
TELEGRAM_WEBHOOK_URL=https://my-app.example.com/telegram
TELEGRAM_WEBHOOK_SECRET="$(openssl rand -hex 32)"  # 必填
# TELEGRAM_WEBHOOK_PORT=8443        # 可选，默认 8443
# TELEGRAM_WEBHOOK_HOST=::          # 可选，绑定地址，例如纯 IPv6 部署
```

| 变量 | 必填 | 说明 |
|---|---|---|
| `TELEGRAM_WEBHOOK_URL` | 是 | Telegram 投递更新的公网 HTTPS 地址，路径自动提取，上例是 `/telegram` |
| `TELEGRAM_WEBHOOK_SECRET` | 设了地址就必填 | Telegram 在每个请求里回显的密钥，网关据此校验；不设则网关拒绝启动。用 `openssl rand -hex 32` 生成 |
| `TELEGRAM_WEBHOOK_PORT` | 否 | 本地监听端口，默认 `8443` |
| `TELEGRAM_WEBHOOK_HOST` | 否 | 本地绑定地址。默认不设，在所有接口上双栈绑定；纯 IPv6 部署或要固定网卡时设，也可以写进 `platforms.telegram.extra.webhook_host` |

设了地址，网关就改起一个 HTTP 服务，不再轮询；日志里应出现 `[telegram] Connected to Telegram (webhook mode)`。

代理。Telegram 被拦或要走代理时，设一个 Telegram 专用的代理地址，它优先于通用的 `HTTPS_PROXY`、`HTTP_PROXY`：配置文件里写 `telegram.proxy_url: "socks5://127.0.0.1:1080"`，或环境变量 `TELEGRAM_PROXY=socks5://127.0.0.1:1080`，支持 `http://`、`https://`、`socks5://`。没设专用代理时回落到 `HTTPS_PROXY`、`HTTP_PROXY`、`ALL_PROXY`，或 macOS 的系统代理自动发现。主机上回落 IP 的发现路径不健康时，设 `HERMES_TELEGRAM_DISABLE_FALLBACK_IPS=true` 让冷连接只走普通的 `api.telegram.org`；`HERMES_TELEGRAM_FALLBACK_DISCOVERY_TIMEOUT` 给发现设超时秒数，默认 `5`。

语音。来的语音消息自动转写成文本再进对话，提供商三选一：`local` 用 `faster-whisper`，跑在运行 Hermes 的机器上，不用密钥；`groq` 需要 `GROQ_API_KEY`；`openai` 需要 `VOICE_TOOLS_OPENAI_KEY`。想让 Agent 自己处理原始音频，比如做说话人分离、自定义转写或只是归档，在配置文件里关掉转写：

```yaml
stt:
  enabled: false
```

网关照样把附件下载到 Hermes 的音频缓存，只是不转写，Agent 收到的消息里带一个形如 `[The user sent a voice message: /home/<user>/.hermes/cache/audio/<hash>.ogg]` 的标记，工具或技能直接读这个路径。出的方向，语音合成的结果以原生的语音气泡投递。OpenAI 和 ElevenLabs 原生产出 Opus，不用额外设置；默认的免费提供商 Edge TTS 产出 MP3，要用 ffmpeg 转成 Opus，没装的话音频按普通文件发送，能播，但用的是方形播放器。安装命令是 Ubuntu 或 Debian 上的 `sudo apt install ffmpeg`，macOS 上的 `brew install ffmpeg`。

大文件。公开的 Bot API 把 `getFile` 的下载上限定在 20 MB，超了的语音、音频、视频、文档会被 Hermes 以「太大」拒绝。绕开的办法是在自己网络里跑一个本地的 Bot API 服务，上限提到 2 GB，Hermes 看到配了自定义 `base_url` 就自动抬高自己的内部上限。一个机器人同一时间只能挂在一个 Bot API 服务上，迁移前要先对公开接口调一次 `logOut`，这是一次性的。配置写在配置文件的 `platforms.telegram.extra` 下，三个键是 `base_url`（如 `"http://127.0.0.1:8081/bot"`）、`base_file_url`（如 `"http://127.0.0.1:8081/file/bot"`）和 `local_mode: true`。还有一条安全提醒：本地服务把机器人令牌放在 URL 路径里，没有额外鉴权，能访问端口的人就能完全控制机器人，所以只绑 `127.0.0.1`，不要把端口暴露到公网。

> 存疑：顶层的 `telegram.extra` 块认不认，官方页前后说法不一。本地 Bot API 一节说只有 `platforms.<名称>.extra` 这种写法会被深合并，直接写在顶层 `telegram.extra` 下的键会被悄悄丢弃；另外两处又把 `telegram.extra.plain_drafts` 和 `telegram.extra.dm_topic_auto_transfer` 写成可用。带 `extra` 的键一律写在 `gateway.platforms.telegram.extra` 下最稳妥。

长回复与附件。超过 Telegram 的 4096 字符上限的回复拆成带编号的几段，`(1/3)`、`(2/3)` 这样；需要超过八条消息、约三万两千字符的，改成一个 `reply-<id>.md` 文档整份发出，免得触发频率限制。附件方面，前面产物投递一节说过回复里的文件路径会被自动提取，官方的 Telegram 接入页另有一条补充：网关会从回复里提取 `MEDIA:/path/to/file` 标记，把文件作为平台原生附件发出，各网关平台通用。文档和办公这两类是最近几个版本才加的，之前靠让模型说「文件在这里：`/path/to/report.docx`」的，换成 `MEDIA:/path/to/report.docx` 才能原生投递。支持的扩展名如下。

| 类别 | 扩展名 |
|---|---|
| 图片 | `png`、`jpg`、`jpeg`、`gif`、`webp`、`bmp`、`tiff`、`svg` |
| 音频 | `mp3`、`wav`、`ogg`、`m4a`、`opus`、`flac`、`aac` |
| 视频 | `mp4`、`mov`、`webm`、`mkv`、`avi` |
| 文档 | `pdf`、`txt`、`md`、`csv`、`json`、`xml`、`html`、`yaml`、`yml`、`log` |
| 办公 | `docx`、`xlsx`、`pptx`、`odt`、`ods`、`odp` |
| 压缩包 | `zip`、`rar`、`7z`、`tar`、`gz`、`bz2` |
| 电子书与安装包 | `epub`、`apk`、`ipa` |

终端后端是 `docker` 时有个陷阱：附件由网关进程发送，不是从容器里发，所以 `MEDIA:` 里的路径必须是网关所在宿主机能读到的。Agent 在容器里写了 `/workspace/report.txt`，模型输出 `MEDIA:/workspace/report.txt`，投递就失败，因为这个路径只在容器里存在。推荐做法是挂一个输出目录，容器里写到 `/output/...`，`MEDIA:` 里写宿主机可见的路径，例如 `MEDIA:/home/user/.hermes/cache/documents/report.txt`：

```yaml
terminal:
  backend: docker
  docker_volumes:
    - "/home/user/.hermes/cache/documents:/output"
```

已经有 `docker_volumes:` 段的话，把新挂载加进同一个列表，YAML 里重复的键会悄悄覆盖前面的。

几个默认关闭或容易忽略的开关：

| 键 | 默认 | 作用 |
|---|---|---|
| `telegram.reactions: true`，或 `TELEGRAM_REACTIONS=true` | 关 | 用表情回应做处理反馈：开始处理时加一个眼睛表情，成功投递换成点赞，出错换成点踩。Telegram 的接口一次替换掉机器人的全部回应，看不到两种并存。群里没有加回应的权限时，调用静默失败，消息处理照常 |
| `gateway.platforms.telegram.extra.typing_indicator: false` | 开 | 关后完全不再调用「正在输入」。有些客户端在这个指示亮着时会挪动视图 |
| `display.platforms.telegram.notifications` | `important` | 推送通知量。`important` 只让最终回复、审批提示和斜杠命令的确认响铃，工具进度、流式片段和状态消息静默投递；`all` 每条都响。定时任务的简报例外，默认响铃，开关是 `cron.delivery.notify`。环境变量是 `HERMES_TELEGRAM_NOTIFICATIONS`，未知值警告后回落 `important` |
| `platforms.telegram.extra.drop_pending_on_cold_boot: true` | 假 | 冷启动时丢弃 Telegram 队列里的积压。网关关着的时候发来的消息会在 Telegram 的队列里等最多二十四小时；默认保留并按序回答，重启前已处理过的更新靠持久化的回执跳过，不会答两遍。网络闪断的重连和令牌冲突后的恢复总是保留队列 |
| `platforms.telegram.extra.max_concurrent_updates` | `32` | 不同聊天的更新并发处理，一个慢轮次不再卡住其他聊天；同一聊天内仍按到达顺序一条一条来。设 `1` 恢复完全串行，非法值记警告后用默认值 |
| `platforms.telegram.extra.media_group_wait_seconds` | `1.5` 秒 | 相册是被拆成一条一条的更新送来的，Hermes 等已到的条目都下载完，慢的下载最多等 8 秒，再把整张相册作为一条消息送给 Agent；最后一条之后再等一小段去抖，等迟到的那张，默认 1.5 秒，最长 10 秒。手机上传相册各张间隔很长的话调大它 |

流式怎么传由 `gateway.streaming.transport` 决定：`auto` 是默认，在支持的聊天里，目前是私聊，用原生的草稿流式，其余用编辑式；`draft` 强制草稿，不支持时记一条降级日志并回落；`edit` 一律用编辑式；`off` 关闭流式，只发最终回复。

中文和富文本。Telegram 的富文本消息是选开的：默认仍走旧的 MarkdownV2 路径，因为目前的 Telegram 客户端把富文本消息复制成纯文本很困难。中日韩文字默认也留在旧路径上，因为受影响的桌面端客户端渲染时出现过字形重叠的花屏。用的是不受影响的客户端，又想要原生的表格、任务列表、折叠块和数学公式，设 `rich_messages: true` 加 `allow_cjk_rich_messages: true`，自己承担这个客户端侧的风险。Telegram 拒绝富文本调用时，Hermes 会自动回落，消息不会丢。

私聊话题。Telegram Bot API 9.4（2026 年 2 月）引入了私聊话题，机器人可以在一对一私聊里直接建论坛式的话题，不需要超级群，每个话题是一段完全隔离的会话。前提是机器人主人在 BotFather 里给机器人打开 Threaded Mode；没打开，Hermes 启动时记一条 `The chat is not a forum` 并跳过建话题。两种用法。一是你在配置文件的 `platforms.telegram.extra.dm_topics` 里声明固定的话题，字段有 `name`（必填）、`icon_color`、`icon_custom_emoji_id`、`skill`（新会话自动加载的技能）和 `thread_id`（建好后自动回填，不要手填）。二是由用户自己驱动：在根私聊里发 `/topic` 开启多会话模式，之后点 Telegram 的加号按钮随手建话题，发 `/topic off` 关闭。超级群开了话题模式的话，每个话题本来就是独立会话，`platforms.telegram.extra.group_topics` 可以再给指定话题绑技能，`chat_id` 和 `thread_id` 必填，`thread_id` 在 `t.me/c/<群编号>/<话题编号>` 链接的最后一段。只有 `TELEGRAM_ALLOWED_USERS` 里的授权用户能用 `/topic`。

排障对照。

| 症状 | 解法 |
|---|---|
| 机器人完全不回 | 核对 `TELEGRAM_BOT_TOKEN`，看 `hermes gateway` 的日志里有没有报错 |
| 回「未授权」 | 你的用户编号不在 `TELEGRAM_ALLOWED_USERS` 里，找用户信息机器人再核对一遍 |
| 忽略群消息 | 多半是隐私模式开着。关掉它，或把机器人设为群管理员；改完记得把机器人移出群再拉回 |
| 语音没转写 | 确认转写可用：装 `faster-whisper` 做本地转写，或在环境变量文件里设 `GROQ_API_KEY` 或 `VOICE_TOOLS_OPENAI_KEY` |
| 语音回复是文件而不是气泡 | 装 ffmpeg，Edge TTS 转 Opus 要用 |
| 日志出现 `Telegram polling conflict`（409） | 另一个轮询者占着这个机器人的 `getUpdates` 会话。通常是网关自己上一次的长轮询，Telegram 会自行让它过期：适配器重试约 200 秒，之后网关再在大约 2、5、10 分钟后各重连一次。令牌仍被占用的话，`hermes status` 把平台显示为 `fatal`，原因 `token_in_use_elsewhere`，标记为需要关注，网关停止重试。停掉另一个轮询者，再运行 `hermes gateway restart` |
| 机器人令牌被吊销或无效 | 在 BotFather 里 `/revoke`，再 `/newbot` 或 `/token` 生成新令牌，更新环境变量文件 |
| Webhook 收不到更新 | 确认 `TELEGRAM_WEBHOOK_URL` 公网可达；平台或反向代理要把该地址端口上的入站 HTTPS 流量转到 `TELEGRAM_WEBHOOK_PORT` 配的本地端口，两个数字不必相同；必须有 SSL 或 TLS，Telegram 只往 HTTPS 地址发；检查防火墙规则 |

私聊正常、群里沉默，按顺序查五道门。一是 Telegram 的投递：关掉隐私模式、把机器人设为管理员，或直接艾特它，Telegram 没送到机器人的消息，Hermes 不可能回应。二是改完隐私设置要重新入群。三是 Hermes 的授权：发送者要在 `TELEGRAM_ALLOWED_USERS` 或 `TELEGRAM_GROUP_ALLOWED_USERS` 里，或者用 `TELEGRAM_GROUP_ALLOWED_CHATS` 放行整个群。四是提及过滤：设了 `telegram.require_mention: true` 时，普通群聊被忽略，除非是斜杠命令、对机器人的回复、`@机器人用户名` 或匹配 `mention_patterns`。五是多机器人路由：一个群里有多个机器人时，每个 Hermes profile 用各自的机器人令牌，并保持 `exclusive_bot_mentions` 开启。

同一个群里跑多个 Hermes profile，还有三条规矩。每个 profile 一个机器人令牌、一个网关，同一个令牌不要在多个运行中的网关里复用，Telegram 会拒绝同一令牌的并发轮询；自己的两个 profile 配了同一个令牌的话，第二个在启动时就被拒，原因是 `duplicate_credential`。机器人之间也要防循环：`TELEGRAM_ALLOW_BOTS=all` 时，两个互相引用回复的 Hermes 机器人仍可能无限循环，因为对机器人的回复总能通过提及这道门；设 `telegram.bots_require_mention: true`（环境变量 `TELEGRAM_BOTS_REQUIRE_MENTION`）堵住这条路，来自其他机器人的消息只有显式艾特本机器人时才触发。另有一道闸：`TELEGRAM_ALLOW_BOTS` 设为 `mentions` 或 `all` 之后，一个聊天里五分钟内落了二十条机器人消息，这个聊天之后十分钟内的机器人消息都被丢弃，并记一条警告；人类消息从不计入。闸门的参数在配置文件的 `gateway.bot_loop_guard` 下，`max_events` 默认 `20`，`window_seconds` 默认 `300`，`cooldown_seconds` 默认 `600`，`enabled: false` 可以整个关掉。

#### Slack

**Slack。** 连接走套接字模式，用 WebSocket 代替公网的 HTTP 端点，所以实例不需要公网可达，防火墙后面、笔记本上、私有服务器上都能用。需要两枚令牌：机器人令牌以 `xoxb-` 开头，应用级令牌以 `xapp-` 开头。最省事的建法是让 Hermes 替你生成应用清单：

```bash
hermes slack manifest --agent-view --write
```

它把 `~/.hermes/slack-manifest.json` 写好，并打印粘贴步骤。清单一次声明了所有内置的斜杠命令、所需的全部权限范围、事件订阅，并启用套接字模式。到 Slack 的应用后台选「从应用清单创建」，粘进去即可。还在用经典应用的要重建：那一类应用已在二零二五年三月完全弃用。

手动配置时，两样东西最常漏。一是读频道历史的两个权限范围 `channels:history` 和 `groups:history`，缺了机器人收不到频道消息，只在私聊里工作。二是事件订阅，公开频道、私有频道、私聊、多人私聊四个消息事件，外加被提及时的事件，缺了 Slack 根本不会把消息送过来。私聊能用、频道里不理人，几乎一定是漏了这两样。

从零手动建应用的完整九步如下。走清单的话，第一步做完直接跳到第六步。

**第一步，建应用。** 用清单的路子上面说过，补三点。新建的 Slack 应用必须用 Agent 视图；还在用旧的 Assistant 视图的既有应用，可以暂时不带 `--agent-view`，准备迁移时再加。想把应用的长描述一并填上，加 `--long-description-file`，文件内容原样保留在 Slack 的 175 到 4000 字符范围内；也可以用 `--long-description "..."` 直接给内联文本，两种写法互斥，也都不能和 `--slashes-only` 一起用：

```bash
hermes slack manifest --agent-view \
  --long-description-file AGENTS.md --write
```

生成的 Agent 清单除了前面说的那些，还订阅了 `message.im`、`app_home_opened` 和 `app_context_changed`，Hermes 借此识别消息页签里的私聊，并随每一轮拿到用户当前的 Slack 上下文。这个上下文只作为一个标签提供，Hermes 不读那个频道的聊天记录。Agent 视图不能退回 Assistant 视图，切换后用户可能需要强制刷新 Slack。

从零建：到 `https://api.slack.com/apps` 点「新建应用」，选「从零开始」，填应用名（例如 `Hermes Agent`）并选工作区，点「创建应用」，落在应用的「基本信息」页。

**第二步，机器人令牌的权限范围。** 侧栏进「功能 > OAuth 与权限」，滚到「权限范围 > 机器人令牌权限范围」，加这十三个：

| 权限范围 | 用途 |
|---|---|
| `chat:write` | 以机器人身份发消息 |
| `app_mentions:read` | 检测在频道里被艾特 |
| `channels:history` | 读机器人所在公开频道的消息 |
| `channels:read` | 列出公开频道并取基本信息 |
| `groups:history` | 读受邀加入的私有频道里的消息 |
| `im:history` | 读私聊历史 |
| `im:read` | 查看私聊的基本信息 |
| `im:write` | 打开并管理私聊 |
| `mpim:history` | 读多人私聊的历史 |
| `mpim:read` | 查看多人私聊的基本信息 |
| `users:read` | 查用户信息 |
| `files:read` | 读取并下载附件，包括语音和音频 |
| `files:write` | 上传文件，图片、音频、文档 |

可选的还有两个：`groups:read`（列出私有频道并取基本信息）和 `assistant:write`（在机器人名字旁渲染工作状态那一行）。缺权限就是缺功能，除了前面说的读频道历史，还有一处：没有 `files:read`，Hermes 能聊天，但没法可靠地读取用户上传的附件。

**第三步，开套接字模式。** 侧栏「设置 > 套接字模式」，打开开关，按提示创建一枚应用级令牌：名字随意，例如 `hermes-socket`；加 `connections:write` 权限范围；点「生成」。复制这枚以 `xapp-` 开头的令牌，它就是 `SLACK_APP_TOKEN`。以后随时能在「设置 > 基本信息 > 应用级令牌」里找到或重新生成。

**第四步，订事件。** 这一步决定机器人能看到什么消息。侧栏「功能 > 事件订阅」，打开「启用事件」，展开「订阅机器人事件」，加完点页面底部的「保存更改」。

| 事件 | 是否必需 | 用途 |
|---|---|---|
| `message.im` | 必需 | 收私聊消息 |
| `message.mpim` | 必需 | 收机器人被加入的多人私聊里的消息 |
| `message.channels` | 必需 | 收机器人被加入的公开频道里的消息 |
| `message.groups` | 推荐 | 收受邀加入的私有频道里的消息 |
| `app_mention` | 必需 | 避免机器人被艾特时底层的 SDK 报错 |

**第五步，打开消息页签。** 不开，用户给机器人发私聊时看到的是「Sending messages to this app has been turned off」。侧栏「功能 > 应用主页」，滚到「显示页签」，打开「消息页签」，并勾选「允许用户从消息页签发送斜杠命令和消息」。这是 Slack 平台自己的要求，和 Hermes 的配置无关：权限和事件都对了，这一步没做，私聊照样完全不通。

**第六步，装到工作区。** 侧栏「设置 > 安装应用」，点「安装到工作区」，看过权限后点「允许」。授权后页面上出现以 `xoxb-` 开头的机器人用户 OAuth 令牌，复制下来，它就是 `SLACK_BOT_TOKEN`。之后改了权限范围或事件订阅，必须重新安装应用才生效，安装页会有横幅提示。

**第七步，找成员编号。** 白名单认的是成员编号，不是用户名或显示名。在 Slack 里点用户的名字或头像，点「查看完整资料」，点「更多」按钮，选「复制成员编号」。形如 `U01ABC2DEF3`，至少要有你自己的。

**第八步，写配置。** 在环境变量文件里加：

```bash
# Required
SLACK_BOT_TOKEN=xoxb-your-bot-token-here
SLACK_APP_TOKEN=xapp-your-app-token-here
SLACK_ALLOWED_USERS=U01ABC2DEF3              # 成员编号，逗号分隔

# Optional
SLACK_HOME_CHANNEL=C01234567890              # 定时消息的默认频道
SLACK_HOME_CHANNEL_NAME=general              # 主频道的人读名字，可选
```

或者跑 `hermes gateway setup`，提示时选 Slack。然后启动：

```bash
hermes gateway              # 前台
hermes gateway install      # 装成用户级服务
sudo hermes gateway install --system   # 仅 Linux：开机启动的系统服务
```

**第九步，把机器人请进频道。** 机器人不会自动加入任何频道，每个要它回应的频道都得单独邀请，在频道里输入：

```text
/invite @Hermes Agent
```

不设 `SLACK_ALLOWED_USERS` 的后果和 Telegram 一样：网关出于安全，默认拒绝所有消息。

机器人怎么回。

| 场景 | 行为 |
|---|---|
| 私聊 | 每条消息都回，不需要艾特 |
| 频道 | 只在被艾特时回，回复挂在那条消息下面的线程里 |
| 线程 | 在已有线程里艾特它，它回在同一个线程；一旦它在这个线程里有了活跃会话，之后在线程里接着说不用再艾特 |

频道里没被艾特的消息一律忽略，免得在热闹的频道里制造噪音。

艾特的门有六个开关，写在配置文件顶层的 `slack:` 块或 `platforms.slack.extra` 下都行；同一个键两处都写时，`platforms.slack.extra` 下的生效，网关记一条警告。

| 开关 | 回答的问题 | 默认 | 管哪里 |
|---|---|---|---|
| `require_mention` | 频道顶层消息要不要艾特 | `true` | 所有频道 |
| `free_response_channels` | 哪些频道豁免艾特要求 | 无 | 列出的频道 |
| `require_mention_channels` | 哪些频道永远要艾特，哪怕全局关了要求，或频道本来免艾特。优先于前两者 | 无 | 列出的频道 |
| `thread_require_mention` | 线程里的回复要不要艾特，哪怕顶层消息不用 | `false` | 只管线程 |
| `strict_mention` | 每一条频道消息都要重新艾特吗？关掉全部自动跟进：被艾特过的线程的记忆、对机器人回复的跟进、活跃会话的续接 | `false` | 所有频道和线程 |
| `ignore_other_user_mentions` | 开头艾特的是别人的消息，要不要跳过。压过免艾特频道和线程自动跟进；句子中间提到别人的仍然送到机器人 | `false` | 频道和多人私聊 |

选法一句话：`strict_mention` 是最大的锤子；`thread_require_mention` 只让热闹的线程安静下来，不动顶层的门；`require_mention_channels` 在整体免艾特的机器人上把个别频道重新收紧；`ignore_other_user_mentions` 只跳过明确说给别人的话。一对一私聊永远回应，这些开关都管不到。对应的环境变量有 `SLACK_FREE_RESPONSE_CHANNELS`（逗号分隔的频道编号）、`SLACK_REQUIRE_MENTION_CHANNELS`、`SLACK_THREAD_REQUIRE_MENTION` 和 `SLACK_IGNORE_OTHER_USER_MENTIONS`。还要加唤醒词的话，在 `mention_patterns` 里列出字符串。多人私聊是共享面，不是一对一私聊：`require_mention`、`strict_mention`、`free_response_channels`、`allowed_channels` 对它都适用；要让某个多人私聊免艾特，把它的编号，以 `G` 开头，加进 `free_response_channels`。

其余的配置选项如下，默认值都是官方给出的。

| 键 | 默认 | 说明 |
|---|---|---|
| `platforms.slack.reply_to_mode` | `"first"` | 多段回复怎么挂线程：`"off"` 从不挂，`"first"` 第一段挂到用户的消息下，`"all"` 全部挂 |
| `platforms.slack.extra.reply_in_thread` | `true` | 为假时频道消息直接回在频道里；已有线程里的消息仍回在线程里 |
| `platforms.slack.extra.reply_broadcast` | `false` | 为真时线程回复同时发到主频道，只有第一段会广播 |
| `platforms.slack.extra.unfurl_links`、`unfurl_media` | Slack 默认 | 设为假，分别不再生成网页和媒体的自动预览卡片，文字里的链接照样能点。设了任一项，媒体的说明文字改为在文件之前单独发一条，原生草稿流式回落为编辑式投递 |
| `platforms.slack.extra.rich_blocks` | `false` | 为真时 Agent 消息用 Slack 的结构化块发送：标题、分隔线、真正的嵌套列表、原生表格，同时总附一份纯文本回落。超过 Slack 限制的表格，一百行、二十列、一万字符，回落为对齐的等宽文本。只是发送端的变化，不用重装应用 |
| `platforms.slack.extra.feedback_buttons` | `false` | 配合 `rich_blocks`，在最终回复后追加 Slack 原生的反馈按钮 |
| `platforms.slack.extra.native_task_cards` | `false` | 为真时把实时的工具调用渲染成 Slack 原生的计划或任务卡片。卡片要挂线程，没有线程可挂的聊天里不显示工具进度 |
| `platforms.slack.extra.suggested_prompts` | `[]` | Agent 视图消息页签顶部钉住的提示词，最多四条 `{title, message}`，也接受 `{title, prompts}` 的写法 |
| `platforms.slack.extra.assistant_thread_titles` | `true` | 用第一条用户消息给 Agent 或 Assistant 的私聊线程命名 |
| `platforms.slack.extra.allow_bots` | `"none"` | 其他机器人的消息怎么处理，见下。等价的环境变量是 `SLACK_ALLOW_BOTS`，取值 `none`、`mentions` 或 `all`，未知值按 `none` 处理 |
| `platforms.slack.extra.api_human_users` | `[]` | 哪些用户经网页接口用用户令牌发的帖算作人类，见下。环境变量 `SLACK_API_HUMAN_USERS`，逗号分隔 |
| `platforms.slack.extra.cron_continuable_surface` | `"thread"` | 可续接的定时任务投递到哪：`"thread"` 每次开一个专属线程，`"in_channel"` 直接平铺进频道。平铺要配 `reply_in_thread: false` 和 `require_mention: false`，直接在频道里回一句就能续上任务 |
| `platforms.slack.typing_status_text` | `"is thinking..."` | 工作状态行的文字，显示在输入框下方的页脚，不在消息列表里。需要 `assistant:write` 权限范围，没有它状态调用静默失败，Slack 显示自己的轮换占位文案，Hermes 控制不了那段文字。设 `typing_indicator: false` 彻底关掉状态行 |
| `display.live_status` | `"full"` | 状态行随工具实时更新：`full` 显示动词加参数预览，`verb` 只显示动词，命令和路径不进共享或面向客户的频道，`off` 回到静态文字。同样需要 `assistant:write` |

机器人之间。默认 Hermes 忽略其他机器人或应用发的每一条消息，包括工作流工具发的帖子。一个频道里有几个 Hermes 实例或别的机器人协作时，用 `allow_bots` 放开：`"none"` 忽略；`"mentions"` 只在那条消息本身艾特了本机器人时接受；`"all"` 全接受，本机器人自己的消息除外。`"mentions"` 是机器人协作的推荐模式，每个 Agent 每一轮都得显式点名对方，这正是打断确认和状态循环的东西：线程历史不算数，早先在线程里艾特过、回复的是机器人的消息、线程里有活跃会话，都不能让之后没艾特的机器人消息进来。别轻易用 `"all"`，除非每个对端机器人的回复策略都不会形成循环，两个有问必答的机器人会一直互相答下去。

> 存疑：`allow_bots` 的环境变量和配置键同时设置时谁优先，官方页两处说法相反，一处写环境变量优先，一处写配置键优先。只设其中一处最稳妥。

自己写的前端要以登录用户的身份给 Hermes 发消息时，用 `api_human_users`。用用户令牌，以 `xoxp-` 开头，经网页接口发的帖，作者是真人，但它带着发帖应用的 `app_id`、没有 `client_msg_id`，和 Hermes 识别应用帖子的特征一样，于是被当作机器人流量丢掉。内部面板、手机壳、自助终端这类前端就被这条挡住了。`allow_bots: all` 能放行，但把频道里所有机器人都放了进来。更窄的做法是只把用你前端的人列进 `api_human_users`。这个名单只认用户，故意没有按应用编号放行的版本：现代的机器人令牌，以 `xoxb-` 开头，发帖的特征是一样的，信任一个应用就等于放行了它自己的机器人帖子。带 `bot_id`、`subtype` 为 `bot_message`，或者根本没有 `user` 的事件，无论名单如何都按机器人帖子处理。管线其余部分不变：提及门控、`allowed_channels`、`SLACK_ALLOWED_USERS` 对这个现在算人类的发送者照样适用。

频道白名单。机器人被拉进很多频道、却只想在少数几个里回应时，设 `allowed_channels`：

```yaml
slack:
  allowed_channels:
    - "C0123456789"   # #ops
    - "C0987654321"   # #incident-response
```

环境变量是 `SLACK_ALLOWED_CHANNELS="C0123456789,C0987654321"`。设了之后，不在名单里的频道发来的消息被静默忽略，艾特了也没用，而且这道过滤排在所有其他门控之前。一对一私聊豁免，授权用户总能私聊找到机器人；多人私聊不豁免，编号以 `G` 开头，不在名单里就丢。不设或留空则不限制。Slack 的频道编号以 `C`（公开）、`G`（私有）或 `D`（私聊）开头，在频道的「查看频道详情」的「关于」面板里能看到。

未授权的用户私聊机器人时怎么办：`unauthorized_dm_behavior: "pair"` 是默认，提示对方输入配对码；设成 `"ignore"` 则静默丢弃。可以写在 `slack:` 下只管 Slack，也可以写在顶层作为所有平台的默认，前者优先。

主频道与定时投递。`SLACK_HOME_CHANNEL` 填一个频道编号，定时消息、定时任务结果和其他主动通知都发到这里。找频道编号：右键点频道名，点「查看频道详情」，滚到底部。机器人得先被请进这个频道。定时任务有三种写法可以指向 Slack：

| `deliver` 的写法 | 落在哪 |
|---|---|
| `slack` | 主频道，即 `SLACK_HOME_CHANNEL` |
| `slack:C0123456789` | 指定的频道 |
| `slack:U0123456789` | 那个用户的私聊，用户编号会被自动解析成私聊会话，需要 `im:write` 权限范围 |

定时进程和网关不在同一台机器上时也投得出去：Hermes 回落为用 `SLACK_BOT_TOKEN` 走网页接口的独立发送器。输出里的 `MEDIA:` 附件作为 Slack 原生的文件分享上传到同一个目标。

斜杠命令的几条规矩。

- 每个 Hermes 命令，`/btw`、`/stop`、`/new`、`/model`、`/help` 等，都是原生的 Slack 斜杠命令，输入 `/` 就能在自动补全里看到全部命令和说明。
- Hermes 升级后加了新命令，要重新生成并更新清单：跑 `hermes slack manifest --write`，到应用后台打开你的应用，「功能 > 应用清单 > 编辑」，粘贴 `~/.hermes/slack-manifest.json` 的新内容并保存；权限范围或斜杠命令变了，Slack 会提示重装。自己维护清单、只想要命令列表的，用 `hermes slack manifest --slashes-only` 导出，粘到现有清单的 `features.slash_commands` 键下。
- 旧的 `/hermes <子命令>` 写法仍然可用，Hermes 把它当成和直接的子命令一样的路由；`/hermes` 后面跟一个自由问题，就当普通消息处理。
- Slack 自己不许在线程回复里用原生斜杠命令，没有任何应用侧设置能打开，Hermes 根本收不到。变通办法是在线程里用 `!` 代替 `/`：`!queue`、`!stop` 这样的消息，Hermes 同样当命令处理，并回在同一个线程里。只有第一个词会拿去对照命令表，`!nice work` 这种随口的话原样交给 Agent。`@Hermes !stop` 这种带艾特的写法，以及前面带空格的写法，都能触发。按钮送达不了、审批回落成文字提示时，提示里让你回的就是 `!approve` 或 `!deny`，这是在线程里能用的形式。
- 原生斜杠命令的回复是「仅你可见」的临时消息，命令输出不会刷屏频道。占位的「正在运行」会被真正的回复替换，长回复拆成后续的几条临时消息。Slack 把这股回复流上限设在五条，超长的输出以一条明确的截断提示收尾，而不是悄悄丢掉。主路径失败会换第二条临时消息路径重试，斜杠回复永远不会回落成公开发到频道里。以普通消息形式输入的命令，比如线程里的 `!命令`，则回正常的可见消息。

澄清与语音。Agent 用 `clarify` 工具提多选题时，Slack 渲染成按钮，一个选项一个，外加「其他」按钮切换到自由输入；按钮点击遵守和消息一样的用户授权，不需要配置，和 `rich_blocks` 无关。语音方面，来的语音或音频消息自动转写，提供商和 Telegram 相同；语音合成的回复作为音频文件附件发送。自动转写的开关是 `stt_enabled`，默认真。

按频道下提示词和技能。`slack.channel_prompts` 给指定频道一段临时的系统提示词，每一轮运行时注入，从不写进对话记录，所以改了立刻生效。`slack.channel_skill_bindings` 让某个频道或私聊的新会话开场就加载技能，技能内容作为一条用户消息注入，之后成为对话记录的一部分，不用每轮重载；绑定只在会话开始时生效，改了绑定要发 `/new`。线程里的消息继承父频道的绑定。两种写法：

```yaml
slack:
  channel_prompts:
    "C01RESEARCH": |
      You are a research assistant. Focus on academic sources,
      citations, and concise synthesis.
  channel_skill_bindings:
    # 多个技能，按顺序预加载
    - id: "C01RESEARCH"
      skills:
        - arxiv
        - writing-plans
    # 简写：单个技能直接写成字符串
    - id: "C02SUPPORT"
      skill: hubspot-on-demand
```

原生流式。打开 `streaming.enabled` 且传输方式是 `auto` 或 `draft` 时，Hermes 在可用之处自动改用 Slack 原生的流式接口，回复以边打字边出现的方式渲染，比反复编辑消息平滑。流式出来的那条消息就是最终消息，不会再发一份重复的最终回复。应用没开 AI 功能或缺 `assistant:write` 时，第一次失败会被缓存，回落为编辑式流式，日志里给一条点明修法的警告。

表情回应当触发器。默认表情回应被确认后丢弃。设 `slack.reaction_triggers: true`，机器人自己消息上的任何回应都会送进 Agent 循环；给一个表情名单，则名单里的表情加在任何消息上都触发。需要在应用里加 `reactions:read` 权限范围和 `reaction_added`、`reaction_removed` 两个机器人事件，重新生成清单即可。环境变量是 `SLACK_REACTION_TRIGGERS`，取值 `true`、`all` 或逗号分隔的名单，以及 `SLACK_REACTION_TRIGGER_TARGET`，把回应转到指定的频道或线程。回应者就是消息的用户，授权和 `allowed_channels` 的门控照常适用，陌生人的回应触发不了他的消息本来就到不了的地方。

多工作区。一个网关能同时连多个 Slack 工作区，各自独立鉴权。`SLACK_BOT_TOKEN` 里用逗号分隔多个机器人令牌，应用级令牌仍然只要一枚；或者写在配置文件的 `platforms.slack.token`。Hermes 还会从 `~/.hermes/slack_tokens.json` 加载令牌，这是一个把团队编号映射到令牌条目的 JSON 对象，例如：

```json
{
  "T01ABC2DEF3": {
    "token": "xoxb-workspace-token-here",
    "team_name": "My Workspace"
  }
}
```

这些令牌和 `SLACK_BOT_TOKEN` 里的合并，重复的自动去重。列表里的第一枚是主令牌，套接字模式的连接用它；每个令牌启动时经 `auth.test` 鉴权，网关把每个 `team_id` 映射到自己的客户端和机器人用户编号，消息来了用对应工作区的客户端回复。

排障对照。

| 症状 | 解法 |
|---|---|
| 机器人不回私聊 | 确认事件订阅里有 `message.im`，并且应用重装过 |
| 私聊能用，频道里不理人 | 最常见的问题。事件订阅加上 `message.channels` 和 `message.groups`，重装应用，再在频道里 `/invite @Hermes Agent` |
| 频道里艾特了没反应 | 一是确认订了 `message.channels`；二是机器人要被请进频道；三是确认加了 `channels:history`；四是改完权限或事件要重装 |
| 私有频道里不理人 | 同时加 `message.groups` 事件订阅和 `groups:history` 权限范围，重装应用，再 `/invite` |
| 多人私聊里不回 | 加 `message.mpim` 事件订阅和 `mpim:history` 权限范围，外加 `mpim:read`，然后重装。没有 `message.mpim`，Slack 根本不把多人私聊的消息送给机器人，尽管一对一私聊是通的 |
| 私聊时提示「Sending messages to this app has been turned off」 | 在应用主页设置里打开消息页签 |
| 报 `not_authed` 或 `invalid_auth` | 重新生成机器人令牌和应用级令牌，更新环境变量文件 |
| 机器人有回应，但在某个频道里发不出消息 | 在那个频道里 `/invite @Hermes Agent` |
| 能聊天，但读不了上传的图片和文件 | 加 `files:read`，然后重装。Slack 返回权限或鉴权失败时，Hermes 会在聊天里直接给出附件访问的诊断 |
| 报 `missing_scope` | 在「OAuth 与权限」里加上所需的权限范围，然后重装 |
| 套接字频繁断开 | 检查网络。SDK 会自动重连，但连接不稳会带来延迟 |
| 改了权限或事件，却没变化 | 任何权限范围或事件订阅的改动之后，都必须把应用重装到工作区 |

频道里不工作的快速清单，八项逐一核对：订了 `message.channels`；订了 `message.groups`；订了 `app_mention`；加了 `channels:history`；加了 `groups:history`；加完重装过应用；机器人被请进了频道；你发消息时艾特了它。

安全上四条：一定设 `SLACK_ALLOWED_USERS`；令牌存在环境变量文件里，文件权限 `600`；定期在 Slack 应用设置里轮换令牌；审计谁能访问你的 Hermes 配置目录。套接字模式不暴露公网端点，少一个攻击面。

#### WhatsApp

**WhatsApp。** 有两套接入，先分清。内置桥接，设置快，用个人号，不需要公网地址，但有封号风险；官方的云端商业接口，稳定、没有封号风险，但需要商业账号和一个公网回调地址。两套可以针对不同的号码并行。走桥接时降低风险有三个做法：给机器人用专门的号码；不发批量消息，保持对话式；不给没主动发过消息的人自动发消息。WhatsApp 会不定期更新网页版协议，可能暂时打断第三方桥接；机器人突然不工作时，拉取最新版并重新配对。

先认清桥接的本质：它靠模拟一个 WhatsApp 网页版会话来工作，不走官方的 WhatsApp 商业接口，所以不需要 Meta 的开发者账号，也不需要企业认证。

前提两样：Node.js v20 以上和 npm，桥接是一个 Node.js 进程；一部装了 WhatsApp 的手机，用来扫码。普通的扫码配对不需要浏览器；账号要求通行密钥验证的，还要有一份能用到该账号通行密钥的 Chrome 或 Edge 浏览器。

两种模式：

| 模式 | 怎么工作 | 适合 |
|---|---|---|
| 独立的机器人号码（推荐） | 专门拿一个号码给机器人，别人直接给这个号码发消息 | 体验干净、多用户、封号风险低 |
| 个人自聊 | 用你自己的 WhatsApp，给自己发消息来跟 Agent 对话 | 上手快、单用户、测试 |

**第一步，配对。** 跑 `hermes whatsapp`，在 `hermes gateway setup` 里选 WhatsApp 也是同一套引导。向导依次问你要哪种模式，`bot` 或 `self-chat`；按需安装桥接的依赖；在终端里显示一个二维码；等你扫。扫码的路径是 WhatsApp 的「设置 > 已关联的设备 > 关联设备」，对着终端扫。配对成功后向导确认并退出，会话自动保存。二维码看着是乱码，把终端拉到至少六十列宽，并确认它支持 Unicode。账号要求通行密钥的，带上浏览器的可执行文件路径跑 `hermes whatsapp --passkey-browser "/absolute/path/to/browser"`，Hermes 会在一个临时浏览器窗口里打开网页版完成通行密钥请求；显示确认码的话，和手机上的比对，一致才确认。这条路需要交互式终端和图形浏览器，在控制台引导或无头的 SSH 会话里用不了；浏览器只在配对时用到，配对后的日常消息不需要。手机和操作系统的通行密钥是否可用、真实账号能否被 WhatsApp 接受，官方说仍待端到端验证。

机器人模式需要一个没注册过 WhatsApp 的号码。官方给了三条路：免费的网络号码服务，多限美国；预付费 SIM 卡，一次性五到十五美元，激活并验证后卡可以收进抽屉，但号码要保持活跃，每九十天打一次电话；网络电话服务，免费到每月五美元，部分号码会被 WhatsApp 拦截，头一个不行多试几个。拿到号码后，在一部手机上用新号码注册 WhatsApp，再跑 `hermes whatsapp`，用这个账号扫终端里的二维码。

**第二步，写配置。** 在环境变量文件里加：

```bash
# 必填
WHATSAPP_ENABLED=true
WHATSAPP_MODE=bot                          # "bot" 或 "self-chat"

# 访问控制，下面三选一：
WHATSAPP_ALLOWED_USERS=15551234567         # 逗号分隔的手机号，带国家码，不带 +
# WHATSAPP_ALLOWED_USERS=*                 # 或者用 * 放开所有人
# WHATSAPP_ALLOW_ALL_USERS=true            # 或者改设这个标志，效果和 * 相同
```

`WHATSAPP_ALLOWED_USERS=*` 放开所有发送者，和 `WHATSAPP_ALLOW_ALL_USERS=true` 等效。想走配对流程，就把这两个变量都去掉，交给私聊配对机制。三样都不设时，所有发送者都算未授权，网关出于安全拒收入站消息，默认会给私聊的人回一个配对码。

未授权的私聊怎么处理：全局默认 `unauthorized_dm_behavior: pair`，陌生人发来私聊会收到配对码。私人号码想对陌生人完全沉默，在配置文件里给 WhatsApp 单独设：

```yaml
unauthorized_dm_behavior: pair

whatsapp:
  unauthorized_dm_behavior: ignore
```

然后启动：

```bash
hermes gateway              # 前台
hermes gateway install      # 装成用户级服务
sudo hermes gateway install --system   # 仅 Linux：开机启动的系统服务
```

网关用保存的会话自动拉起桥接。

会话与重新配对。桥接的会话保存在 `~/.hermes/platforms/whatsapp/session`，含加密密钥和设备凭据，重启不用重新扫码。这个目录等于账号的全部访问权，不要分享，不要提交进仓库；Hermes 把它保持为仅属主可访问，权限 `0700`，密钥文件和带配对载荷的 `bridge.log` 写成 `0600`，托管安装和容器里的权限要自己收紧。手机重置、WhatsApp 更新、设备被手动解除关联之后会话会失效，网关日志里出现连接错误，重跑 `hermes whatsapp` 出一个新的二维码再扫；网络抖动、手机短暂离线这类临时断连由网关自动重连。

群聊。群不受私聊白名单管，归群策略管。`WHATSAPP_GROUP_POLICY`，或配置文件的 `whatsapp.group_policy`，默认是 `pairing`，群里的东西一条都不转发。`allowlist` 配上 `WHATSAPP_GROUP_ALLOWED_USERS` 或 `whatsapp.group_allow_from`，值是逗号分隔的群 JID，例如 `120363001234567890@g.us`，只放行列出的群；`open` 放行机器人加入的每一个群。群放行之后再查发送者：设了 `WHATSAPP_ALLOWED_USERS`，参与者得在名单里或已配对；没设发送者白名单时，`allowlist` 只凭群名单就信任列出的群里的所有参与者，而 `open` 仍要求参与者已配对或设了 `WHATSAPP_ALLOW_ALL_USERS=true`。默认机器人回答每一条放行的群消息；设 `require_mention: true` 或 `WHATSAPP_REQUIRE_MENTION=true`，只回答艾特、对机器人的回复和 `/命令`，`free_response_chats` 里的群除外。正则唤醒词写在 `mention_patterns`；不带说明文字的语音只有设了 `voice_mention_patterns: true` 才能匹配，它会先把这条群语音转写，默认关闭。

语音与消息格式。来的语音消息，`.ogg` 的 opus，自动转写，提供商同样是本地的 `faster-whisper`、需要 `GROQ_API_KEY` 的 Groq Whisper 和需要 `VOICE_TOOLS_OPENAI_KEY` 的 OpenAI Whisper；语音合成的回复作为 MP3 音频附件发送。回复默认带一个「Hermes Agent」的前缀，在配置文件里改或去掉：

```yaml
whatsapp:
  reply_prefix: ""                          # 空字符串关闭前缀
  send_read_receipts: false                 # 把已接受的入站消息标为已读，即蓝勾
```

`send_read_receipts` 默认关闭，出于隐私；打开后只有通过了私聊、群和提及过滤的消息才标已读，被拒的不标。Hermes 发出的消息的送达和已读状态写进 `gateway.log`，每次状态变化一行，取值是 `server_ack`、`delivered`、`read`、`played`，或带 WhatsApp 错误码的 `error`。

长回复按 4096 个字符一块自动拆开，这是 WhatsApp 实际的显示上限。标准 Markdown 自动转成 WhatsApp 的原生格式：粗体 `**x**` 变 `*x*`，删除线 `~~x~~` 变 `~x~`，标题变成粗体，链接 `[文字](地址)` 变成「文字 (地址)」；代码块和行内代码原样保留。WhatsApp 支持流式回复，机器人实时编辑自己的消息。工具调用的进度默认显示。机器人模式下还支持原生的投票、把澄清问题做成单选投票，审批提示从不映射成投票，以及位置图钉；引用回复一条早先的消息时，被引用的文字或文件作为上下文带给 Agent。用户连发的多条文字会先攒一下再合并成一次请求：静默期默认 0.3 秒，很长的片段延长到 1 秒，上限分别是 2 秒和 4 秒，对应 `platforms.whatsapp.extra` 下的 `text_batch_delay_seconds` 和 `text_batch_split_delay_seconds`；前者设为 `0` 就逐条立即派发。

面向客户的机器人。默认假设白名单里是你和你的团队，名单里的人一律同等信任。机器人号码要回答客户的话，也就是 `WHATSAPP_ALLOWED_USERS=*`、`WHATSAPP_ALLOW_ALL_USERS=true`，或一份客户号码的名单，上线前先把网关收紧：

```yaml
display:
  platforms:
    whatsapp:
      tool_progress: "off"              # 聊天里不出现工具进度的气泡
      interim_assistant_messages: false # 不要中途的说明，只要最终回复

platforms:
  whatsapp:
    home_channel:                       # 或环境变量文件里的 WHATSAPP_HOME_CHANNEL
      platform: whatsapp
      chat_id: "15551234567@s.whatsapp.net"   # 填你自己的运维聊天，别填客户的
      name: Operator
    extra:
      allow_admin_from:                 # 只有这些发送者能跑管理员的斜杠命令
        - "15551234567@s.whatsapp.net"
      group_allow_admin_from:           # 群聊同理，私聊管理员不是群管理员
        - "15551234567@s.whatsapp.net"
      # user_allowed_commands: [new]    # 可选：客户仍然能跑的命令
```

四个要点。`tool_progress` 在 WhatsApp 上默认是 `new`，客户会看到 Agent 跑的每一个工具。`interim_assistant_messages` 默认真，客户看得到 Agent 中途的说明。不设主频道的话，每个发送者在新会话里的第一条消息，新客户，或任何人发过 `/new` 之后，都会收到一句「输入 /sethome」的提示，而任何运行 `/sethome` 的人都会接管定时任务和通知的投递，所以主频道要设成你自己的聊天。设了 `allow_admin_from` 和 `group_allow_admin_from` 之后，客户只保留 `/help` 和 `/whoami`，外加 `user_allowed_commands` 里的，跑不了 `/sethome`，也收不到那句提示；要列入的编号，用自己的手机发 `/whoami` 就能拿到。机器人模式放开所有人又没设主频道时，`hermes whatsapp` 会打出指向这一节的警告。

排障对照。

| 症状 | 解法 |
|---|---|
| 二维码扫不上 | 终端够宽，六十列以上，换个终端试试；确认扫的是对的账号，是机器人号码而不是你的个人号 |
| 二维码过期 | 二维码大约每二十秒刷新一次，超时就重跑 `hermes whatsapp` |
| 会话不保持 | 确认 `~/.hermes/platforms/whatsapp/session` 存在且可写；容器化部署要把它挂成持久卷 |
| 莫名其妙被登出 | WhatsApp 会在长期不活跃后解除设备关联。让手机保持开机并联网，必要时用 `hermes whatsapp` 重新配对 |
| 桥接崩溃或反复重连 | 重启网关，升级 Hermes；会话被 WhatsApp 的协议变更作废了就重新配对 |
| WhatsApp 更新后机器人不工作 | 升级 Hermes 拿到最新的桥接版本，然后重新配对 |
| macOS 上报「Node.js not installed」，终端里 node 却能用 | launchd 服务不继承 shell 的 PATH。跑 `hermes gateway install` 把当前 PATH 重新快照进 plist，再 `hermes gateway start` |
| 收不到消息 | 确认 `WHATSAPP_ALLOWED_USERS` 里有发送者的号码，带国家码，不带 `+` 和空格，或者设成 `*` 放开所有人。在环境变量文件里设 `WHATSAPP_DEBUG=true` 并重启网关，`bridge.log` 里能看到原始的消息事件 |
| 机器人给陌生人回配对码 | 想对未授权的私聊完全沉默，在配置文件里设 `whatsapp.unauthorized_dm_behavior: ignore` |

安全上再补三条：怀疑被入侵，到 WhatsApp 的「设置 > 已关联的设备」里解除这个设备；日志里的手机号只做了部分脱敏，日志的保留策略要自己过一遍；仍然建议用专门的号码，把风险和个人账号隔开。

## 十一、国内平台专节

五个平台的共同点先说在前面：都不需要公网地址。飞书、企业微信、钉钉用长连接，微信用长轮询，QQ 走官方的 WebSocket 网关。笔记本、内网服务器、 NAT 后面的机器都能直接接。

默认行为里，飞书和钉钉是一致的，和 Discord 也一样：私聊或单聊里每条消息都回，每个私聊有自己的会话；群聊里只有被艾特才回；共享群里默认每个用户有自己的会话。企业微信和 QQ 谁能私聊、在哪些群回应，由各自的访问策略控制。

### 飞书

**第一步，建应用。** 跑 `hermes gateway setup` 选飞书，用飞书或 Lark 的手机端扫码，Hermes 会自动创建权限正确的机器人应用并保存凭据。扫码不可用时，向导回落到手动输入：到开放平台建一个应用，在凭证页复制应用标识和应用密钥，给应用开启机器人能力，再回向导里填。应用密钥要保密，谁拿到就能冒充你的应用。

**第二步，加权限。** 在开发者后台的权限管理里加下面的权限，可以批量导入。

| 类别 | 权限 | 用途 |
|---|---|---|
| 必需 | `im:message` | 接收并读取消息 |
| 必需 | `im:message:send_as_bot` | 以机器人身份发消息 |
| 必需 | `im:resource` | 访问用户发来的图片、文件、音频 |
| 必需 | `im:chat`、`im:chat:readonly` | 访问群信息、读取群列表和成员 |
| 推荐 | `im:message.reactions:readonly` | 接收表情回应事件 |
| 推荐 | `admin:app.info:readonly` | 自动识别机器人身份，用于艾特判断 |
| 推荐 | `contact:user.id:readonly` | 解析用户编号，用于匹配白名单 |

**第三步，订事件。** 在「事件与回调」里做三件事，这一步最容易漏。把连接方式设为长连接。在事件配置页订阅 `im.message.receive_v1`，收消息靠它。再到回调配置页，这是另一个页签，同样选长连接，并添加 `card.action.trigger` 回调，审批和更新提示的按钮靠它。

**第四步，发版本。** 到版本管理发布一个新版本。权限在版本发布并审批通过后才生效，企业应用可能需要管理员审批。没发版本，前面配的都不起作用。

**第五步，写配置。** 在环境变量文件里加四行：

```bash
FEISHU_APP_ID=cli_xxx
FEISHU_APP_SECRET=secret_xxx
FEISHU_DOMAIN=feishu
FEISHU_CONNECTION_MODE=websocket
```

官方的示例到这四行还没完，紧接着还有两行，标注为可选但强烈建议：

```bash
# Optional but strongly recommended
FEISHU_ALLOWED_USERS=ou_xxx,ou_yyy
FEISHU_HOME_CHANNEL=oc_xxx
```

`FEISHU_DOMAIN` 的取值有两个：`feishu` 对应国内的飞书，`lark` 对应国际版的 Lark。

**第六步，启动。** 运行 `hermes gateway`。

然后从飞书或 Lark 里给机器人发一条消息，确认连接是通的。

两种连接模式怎么选。长连接是推荐方式，适合跑在笔记本、工作站或私有服务器上的 Hermes：官方长连接负责维持外向的 WebSocket，自动重连、发心跳；Hermes 把它放在一个后台线程里跑，断线后由监督逻辑按有上限的退避重建客户端，连不上期间状态显示为「重试中」。它要求装了 `websockets` 这个 Python 包。Webhook 模式只适合 Hermes 本来就在一个可达的 HTTP 端点后面的情况，要求装 `aiohttp`，默认监听本机地址的 `8765` 端口，路径是 `/feishu/webhook`，这三项都可以用环境变量改：`FEISHU_WEBHOOK_HOST`、`FEISHU_WEBHOOK_PORT`、`FEISHU_WEBHOOK_PATH`。飞书发来的地址验证请求会被自动应答；设了 `FEISHU_VERIFICATION_TOKEN` 后，令牌缺失或不符的验证请求会被拒绝，防止别人靠回显来证明端点归属。

官方接入页在配置示例之后还有不少细则，按访问控制、连接安全、消息处理、排障的顺序补在下面。

**访问控制。** 白名单留空的后果要记牢：凡是能触达机器人的人都可能用上它。群聊里，网关在处理消息之前先拿发送者的 open_id 对照 `FEISHU_ALLOWED_USERS`。

主频道有两种设法：在飞书或 Lark 的任意聊天里发 `/set-home`，把当前聊天标成主频道，定时任务的结果和跨平台通知都落到这里；或者预先写进环境变量文件，就是上面那行 `FEISHU_HOME_CHANNEL=oc_xxx`。

群消息策略由 `FEISHU_GROUP_POLICY` 决定，默认 `allowlist`：

```bash
FEISHU_GROUP_POLICY=allowlist   # default
```

| 取值 | 行为 |
|---|---|
| `open` | 任何用户在任何群里艾特，都回应 |
| `allowlist` | 只回应 `FEISHU_ALLOWED_USERS` 里的人的艾特，默认 |
| `disabled` | 完全忽略所有群消息 |

三种模式下，群里都必须显式艾特机器人，或艾特所有人，才会处理；私聊不受这道门限制。于是有一个很容易撞上的组合：默认的 `allowlist` 策略加上空的白名单，所有人类的群消息全被拒，私聊却一切正常。第一次被丢的消息会在日志里以警告级别记一次，并提示该设哪些键，之后的丢弃只记调试级别。多 profile 网关下，每个 profile 只读自己的 `.env`，默认 profile 里写的 `FEISHU_GROUP_POLICY=open` 不会作用于第二个 profile 的机器人；要改就写进 `profiles/<名称>/.env`，或者用那个 profile 配置文件里的 `group_rules`。

`FEISHU_REQUIRE_MENTION=false` 让机器人读全部群消息，不要求艾特。只想对个别群放开，在 `group_rules` 的对应条目上设 `require_mention`，见后文的按群控制。

机器人身份在启动时自动探测，取机器人的 `open_id` 和显示名。只有自动探测够不到飞书接口，或者应用用的是租户范围的用户编号时，才需要手动设：

```bash
FEISHU_BOT_OPEN_ID=ou_xxx     # 只在自动探测失败时设
FEISHU_BOT_USER_ID=xxx        # 应用使用 sender_id_type=user_id 时必填
FEISHU_BOT_NAME=MyBot         # 只在自动探测失败时设
```

**连接安全。** Webhook 模式下有两把钥匙，都在飞书应用配置的「事件订阅」一节里。加密密钥 `FEISHU_ENCRYPT_KEY` 用来校验入站请求的签名：

```bash
FEISHU_ENCRYPT_KEY=your-encrypt-key
```

设了之后，适配器按下面的算法算摘要，和请求头 `x-lark-signature` 做时间安全的比较，并要求带签名的 `x-lark-request-timestamp` 与网关时钟相差不超过五分钟，截获的请求无法事后重放。签名无效、缺失或时间戳过期的请求，返回 HTTP 401。

```text
SHA256(timestamp + nonce + encrypt_key + body)
```

长连接模式下签名校验由 SDK 自己完成，这把钥匙可不设；Webhook 模式下，生产环境强烈建议设。验证令牌 `FEISHU_VERIFICATION_TOKEN` 是另一层，前面说过它管地址验证请求，它同样检查每个入站请求体 `header` 对象里的 `token` 字段，不符返回 HTTP 401。两把钥匙可以同时用，纵深防御。

**全部环境变量。**

| 变量 | 必填 | 默认 | 说明 |
|---|---|---|---|
| `FEISHU_APP_ID` | 是 | — | 飞书或 Lark 的应用标识 |
| `FEISHU_APP_SECRET` | 是 | — | 飞书或 Lark 的应用密钥 |
| `FEISHU_DOMAIN` | 否 | `feishu` | `feishu` 对应国内，`lark` 对应国际 |
| `FEISHU_CONNECTION_MODE` | 否 | `websocket` | `websocket` 或 `webhook` |
| `FEISHU_ALLOWED_USERS` | 否 | 空 | 用户白名单，逗号分隔的 open_id 列表 |
| `FEISHU_ALLOW_BOTS` | 否 | `none` | 接受其他机器人的消息：`none`、`mentions` 或 `all` |
| `FEISHU_REQUIRE_MENTION` | 否 | `true` | 群消息是否必须艾特机器人 |
| `FEISHU_HOME_CHANNEL` | 否 | — | 定时任务和通知投递的聊天编号 |
| `FEISHU_ENCRYPT_KEY` | 否 | 空 | Webhook 签名校验的加密密钥 |
| `FEISHU_VERIFICATION_TOKEN` | 否 | 空 | Webhook 请求体鉴权的验证令牌 |
| `FEISHU_GROUP_POLICY` | 否 | `allowlist` | 群消息策略：`open`、`allowlist`、`disabled` |
| `FEISHU_BOT_OPEN_ID` | 否 | 空 | 机器人的 open_id，用于艾特判断 |
| `FEISHU_BOT_USER_ID` | 否 | 空 | 机器人的 user_id，用于艾特判断 |
| `FEISHU_BOT_NAME` | 否 | 空 | 机器人的显示名，用于艾特判断 |
| `FEISHU_WEBHOOK_HOST` | 否 | `127.0.0.1` | Webhook 服务的绑定地址 |
| `FEISHU_WEBHOOK_PORT` | 否 | `8765` | Webhook 服务端口 |
| `FEISHU_WEBHOOK_PATH` | 否 | `/feishu/webhook` | Webhook 端点路径 |
| `HERMES_FEISHU_DEDUP_CACHE_SIZE` | 否 | `2048` | 最多跟踪多少个去重的消息编号 |
| `HERMES_FEISHU_TEXT_BATCH_DELAY_SECONDS` | 否 | `0.6` | 文本突发的去抖静默期 |
| `HERMES_FEISHU_TEXT_BATCH_MAX_MESSAGES` | 否 | `8` | 每批文本最多合并的消息数 |
| `HERMES_FEISHU_TEXT_BATCH_MAX_CHARS` | 否 | `4000` | 每批文本最多合并的字符数 |
| `HERMES_FEISHU_MEDIA_BATCH_DELAY_SECONDS` | 否 | `0.8` | 媒体突发的去抖静默期 |
| `FEISHU_REACTIONS` | 否 | 开 | 设为 `false` 关掉处理状态的表情回应。官方只在正文里提到它，没列进全量变量表 |

**配置文件里的细粒度设置。** 官方把两类设置放在配置文件的 `platforms.feishu.extra` 下。

按群访问控制：

```yaml
platforms:
  feishu:
    extra:
      default_group_policy: "open"     # 不在 group_rules 里的群用的默认策略
      admins:                          # 能管理机器人设置的用户
        - "ou_admin_open_id"
      group_rules:
        "oc_group_chat_id_1":
          policy: "allowlist"          # open | allowlist | blacklist | admin_only | disabled
          allowlist:
            - "ou_user_open_id_1"
            - "ou_user_open_id_2"
        "oc_group_chat_id_2":
          policy: "admin_only"
        "oc_group_chat_id_3":
          policy: "blacklist"
          blacklist:
            - "ou_blocked_user"
        "oc_free_chat":
          policy: "open"
          require_mention: false       # 盖过这个聊天的 FEISHU_REQUIRE_MENTION
```

| 策略 | 含义 |
|---|---|
| `open` | 群里任何人都能用 |
| `allowlist` | 只有该群 `allowlist` 里的用户能用 |
| `blacklist` | 除了 `blacklist` 里的用户，都能用 |
| `admin_only` | 只有全局 `admins` 列表里的人能在这个群里用 |
| `disabled` | 忽略这个群里的所有消息 |

`group_rules` 里没列的群回落到 `default_group_policy`，后者的默认值就是 `FEISHU_GROUP_POLICY` 的值。

长连接的调优：

```yaml
platforms:
  feishu:
    extra:
      ws_reconnect_interval: 120   # 重连间隔，秒，默认 120
      ws_ping_interval: 30         # 心跳间隔，可选；不设用 SDK 的默认值
```

机器人互发。默认忽略其他机器人发的消息。要让 Hermes 参与多 Agent 编排，或在同一个群里接收别的机器人的通知，设 `FEISHU_ALLOW_BOTS`，也可以写配置文件的 `feishu.allow_bots`，两处都设时环境变量优先：

```bash
FEISHU_ALLOW_BOTS=mentions   # default: none
```

| 取值 | 行为 |
|---|---|
| `none` | 忽略其他机器人的所有消息，默认 |
| `mentions` | 只在对方机器人艾特 Hermes 时接受 |
| `all` | 接受所有对端机器人的消息 |

对端机器人不需要加进 `FEISHU_ALLOWED_USERS`，那个白名单只管人类发送者。授予 `application:bot.basic_info:read` 权限后能显示对端机器人的名字；没有它，路由照样正确，只是显示成它的 `open_id`。

**卡片与按钮。** 用户点机器人发来的交互卡片上的按钮时，适配器把它转成一个合成的 `/card` 命令事件：按钮点击变成 `/card button {"key": "value", ...}`，卡片定义里按钮的 `value` 载荷以 JSON 带上。卡片动作用十五分钟的窗口去重，防止重复处理。命令审批就是这样做的：Agent 要跑危险命令时，发一张带「允许一次」「允许本会话」「总是允许」「拒绝」四个按钮的卡片，用户点一下，卡片动作回调把决定送回给 Agent。澄清问题也用卡片：Agent 用 `clarify` 工具提多选题时，每个选项一个编号按钮，外加「其他」，一点就答，卡片对聊天里的所有人原地更新；选「其他」则转为输入文字，你直接输入编号或选项文字也行。取值有限的斜杠命令，`/reasoning`、`/fast`，发的是卡片选择器。网关驱动的更新确认用原生的「是 / 否」卡片。

卡片能点，靠的是第三步订阅的卡片回调、第四步发布的版本，再加一件容易漏的：在「应用功能 > 机器人」里确认「交互卡片」开关已打开。回调的投递方式要和 Hermes 的连接模式一致：长连接模式选长连接，SDK 在现有连接上接收回调；Webhook 模式填请求地址，和事件回调是同一个端点，例如 `https://your-server:8765/feishu/webhook`，飞书必须能访问并解析它，否则点击报 200342 或 200343。没发布卡片回调时，飞书照样能把卡片发出去，但点任何按钮都返回 200340。卡片看起来是好的，错误只在用户交互时才出现；点击根本到不了 Hermes，日志里什么都没有，因为飞书在投递回调之前就拒绝了。错误码 200672 和 200673 的含义不同：回调到了 Hermes，是飞书拒绝了响应，要带着 `gateway.log` 里对应的日志行去查。

**媒体与渲染。** 收的方向，图片、音频、视频、文件都经飞书接口下载并缓存到本地；富文本消息里正文内嵌的图片和文件、随消息一起发的附件也都会收集，每个附件在文本里留一个 `[Attachment: <name>]` 标记。小型的文本文档，`.txt` 和 `.md`，内容自动接在消息文本后面，Agent 不用工具就能读到，你随文件打的说明文字也保留。

发的方向：

| 方法 | 发的是什么 |
|---|---|
| `send` | 文本或富文本消息，按是否含 Markdown 自动判断 |
| `send_image`、`send_image_file` | 先把图片上传到飞书，再作为原生的图片气泡发送，可带说明 |
| `send_document` | 上传文件，作为附件发送 |
| `send_voice` | 音频文件作为附件上传 |
| `send_video` | 上传视频，作为原生的媒体消息发送 |
| `send_animation` | GIF 降级为文件附件，飞书没有原生的 GIF 气泡 |

文件上传按扩展名自动路由：`.ogg`、`.opus` 按 opus 音频上传；`.mp4`、`.mov`、`.avi`、`.m4v` 按 mp4 媒体上传；`.pdf`、`.doc(x)`、`.xls(x)`、`.ppt(x)` 按各自的文档类型；其余按通用的流文件上传。

出站文本带 Markdown 格式，标题、粗体、列表、代码块、链接等，适配器自动改发飞书的富文本消息，内嵌 `md` 标签，客户端就能富渲染。飞书接口拒绝这种消息时，比如有不支持的 Markdown 结构，自动回落为去掉 Markdown 的纯文本，保证消息总能送达。不含 Markdown 的纯文本按简单的 `text` 类型发送。

**处理保障。** Agent 工作期间，机器人会在你的消息上加一个 `Typing` 表情回应，回复到达时清掉，处理失败则换成 `CrossMark`；设 `FEISHU_REACTIONS=false` 关闭。

用户连发多条文本时，适配器先合并成一个事件再派发，三个变量见上面的全量表：静默期默认 0.6 秒，每批最多 8 条、4000 个字符。连发多个媒体附件，比如一次拖进几张图，同样合并成一个事件，静默期默认 0.8 秒。同一个聊天里的消息串行处理，一次一条，以保持对话连贯；每个聊天有自己的锁，不同聊天之间并发。

入站消息按消息编号去重，有效期二十四小时，去重状态跨重启持久化到 `~/.hermes/feishu_seen_message_ids.json`。

Webhook 模式下还有一层限流和几道保护。限流是六十秒的滑动窗口，每个「应用标识、路径、IP」三元组每窗口一百二十次请求，最多跟踪 4096 个不同的键，超限返回 HTTP 429；只有通过验证令牌和签名校验的请求才计入，伪造的流量消耗不掉真回调的额度。同一个 IP 在六小时的窗口里连续二十五次错误响应，记一条警告，用来发现配错的客户端或探测。请求体上限 1 MB，读请求体超时三十秒，只接受 `application/json`。

**两个可选的扩展能力。** 文档评论智能回复：用户在飞书或 Lark 的文档上评论并艾特机器人，Hermes 读文档和周围的评论串，在评论串里内联回帖。它由 `drive.notice.comment_add_v1` 事件驱动，用限定到这一个评论会话的 `feishu_doc` 和 `feishu_drive` 工具集跑 Agent，回复按四千字符分块发出，并按文档缓存一小时、上限五十条消息的会话，同一文档的后续评论能接着上下文。授权是显式的，没有隐式的全员放行：权限按精确到某个文档的规则、匹配一批文档的通配规则、工作区级的顶层规则三级解析，逐字段首个命中者生效；每条规则可以用 `allowlist`，即静态的用户或租户列表，或 `pairing`，即静态列表加上运行时批准的存储，适合审核人员现场放行的渐进上线。规则放在 `~/.hermes/feishu_comment_rules.json`，配对授权放在 `~/.hermes/feishu_comment_pairing.json`，改完下一条评论事件就生效，不用重启网关。应用侧要在聊天和卡片的权限之外再加两样：订阅 `drive.notice.comment_add_v1`，授予 `docs:doc:readonly` 和 `drive:drive:readonly`。

会议邀请事件：像邀请人一样把机器人邀请进视频会议，机器人收到邀请事件后，Hermes 可以自动起一轮 Agent 尝试入会。它由 `vc.bot.meeting_invited_v1` 事件驱动，邀请人得通过正常的网关白名单或配对策略，会议邀请不绕过访问检查。应用侧要订阅这个事件，并开启开发者后台为它提示的视频会议权限。

评论规则有一个命令行工具，用来查看规则与配对状态、模拟一次访问检查、在运行时增删配对授权：

```bash
# 查看当前的规则和配对状态
python -m gateway.platforms.feishu_comment_rules status

# 模拟对某个文档加某个用户的一次访问检查
python -m gateway.platforms.feishu_comment_rules check <fileType:fileToken> <user_open_id>

# 运行时管理配对授权
python -m gateway.platforms.feishu_comment_rules pairing list
python -m gateway.platforms.feishu_comment_rules pairing add <user_open_id>
python -m gateway.platforms.feishu_comment_rules pairing remove <user_open_id>
```

**排障对照。**

| 症状 | 解法 |
|---|---|
| `lark-oapi not installed` | 装 SDK：`python -c "import pm; pm.sync_venv(['feishu'], explicit=True)"` |
| `websockets not installed; websocket mode unavailable` | 装 websockets：`hermes pm repair` |
| `aiohttp not installed; webhook mode unavailable` | 装 aiohttp：`python -c "import pm; pm.sync_venv(['messaging'], explicit=True)"` |
| `FEISHU_APP_ID or FEISHU_APP_SECRET not set` | 两个变量都设上，或者用 `hermes gateway setup` 配置 |
| `Another local Hermes gateway is already using this Feishu app_id` | 同一个应用标识同一时间只能有一个 Hermes 实例在用，先停掉另一个网关 |
| 群里不回 | 确认艾特了机器人，检查 `FEISHU_GROUP_POLICY`；策略是 `allowlist` 的话，确认发送者在 `FEISHU_ALLOWED_USERS` 里 |
| `Webhook rejected: invalid verification token` | 确认 `FEISHU_VERIFICATION_TOKEN` 和飞书应用「事件订阅」配置里的令牌一致 |
| `Webhook rejected: invalid signature` | 确认 `FEISHU_ENCRYPT_KEY` 和飞书应用配置里的加密密钥一致，并且网关主机的时钟是同步的，偏差超过五分钟的时间戳会当作重放被拒 |
| 富文本消息显示成了纯文本 | 飞书接口拒绝了富文本的载荷，这是正常的回落，详情看日志 |
| 机器人收不到图片和文件 | 给飞书应用授予 `im:message` 和 `im:resource` 权限范围 |
| 机器人身份没有自动识别出来 | 通常是到飞书机器人信息端点的网络一时不通。临时办法是手动设 `FEISHU_BOT_OPEN_ID` 和 `FEISHU_BOT_NAME` |
| 开了 `FEISHU_ALLOW_BOTS`，对端机器人的消息仍被忽略 | Hermes 还认不出自己，设 `FEISHU_BOT_OPEN_ID`；应用使用 `sender_id_type=user_id` 的话，再设 `FEISHU_BOT_USER_ID` |
| 对端机器人显示成 `ou_xxxxxx` 而不是名字 | 授予 `application:bot.basic_info:read` 权限范围 |
| 点审批按钮时报 200340，也见过 220340 | 已发布的应用版本没有有效的卡片回调，按上面「卡片与按钮」说的逐项核对：回调配置页签、投递方式、交互卡片开关、发布新版本。点击到不了 Hermes，`gateway.log` 里什么都没有 |
| 点审批按钮时报 200342 或 200343 | Webhook 模式下飞书连不上或解析不了回调地址。修好地址，或改用长连接 |
| `Webhook rate limit exceeded` | 同一个 IP 每分钟超过一百二十次已认证的请求，通常是配置错误或循环 |

最后一句：飞书用 `hermes-feishu` 平台预设的工具集，和 Telegram 等网关消息平台的核心工具相同。

### 企业微信

前提有四样：企业微信的组织账号；在管理后台创建的一个智能机器人；机器人的编号和密钥；Python 包 `aiohttp` 和 `httpx`。

**第一步，建机器人。** 跑 `hermes gateway setup` 选企业微信，用企业微信手机端扫码，机器人自动创建，凭据自动取回。手动路径是：登录管理后台，进应用管理，创建应用，选智能机器人，填名称和描述，从凭证页复制机器人编号和密钥，再回向导里填。密钥同样要保密。

**第二步，配 Hermes。** 向导会带你走三件事：机器人凭据、访问控制、接收通知的主频道。手动写的话，在环境变量文件里加：

```bash
WECOM_BOT_ID=your-bot-id
WECOM_SECRET=your-secret
WECOM_ALLOWED_USERS=user_id_1,user_id_2
WECOM_HOME_CHANNEL=chat_id
```

**第三步，启动。** 运行 `hermes gateway`。

访问策略分私聊和群聊两层，默认都是开放。强烈建议上线前改成白名单，变量是 `WECOM_DM_POLICY` 和 `WECOM_GROUP_POLICY`。

| 策略 | 私聊可取 | 群聊可取 |
|---|---|---|
| 开放 | `open`，任何人都能私聊，默认 | `open`，所有群都回应，默认 |
| 白名单 | `allowlist`，只有名单里的用户编号 | `allowlist`，只在名单里的群回应 |
| 禁用 | `disabled`，忽略所有私聊 | `disabled`，忽略所有群消息 |
| 配对 | `pairing`，用于初次设置 | 无 |

细粒度的配置写在配置文件的 `platforms.wecom.extra` 下。

| 键 | 默认值 | 说明 |
|---|---|---|
| `bot_id`、`secret` | 必填 | 机器人编号和密钥 |
| `websocket_url` | `wss://openws.work.weixin.qq.com` | 网关地址 |
| `dm_policy`、`group_policy` | `open` | 访问策略 |
| `allow_from`、`group_allow_from` | 空 | 私聊白名单的用户、群白名单的群 |
| `groups` | 空 | 按群单独配置 |
| `stream_keepalive_enabled` | `false` | 长轮次里定期发保活帧，刷新约六分钟的回复流窗口 |
| `stream_keepalive_interval_seconds` | `120` | 保活帧间隔 |
| `stream_safe_duration_seconds` | `330` | 回复流超过这个时长后，收尾改走可靠的主动发送 |

流式输出默认关着。打开后，客户端在一轮开始时就显示思考气泡，回复在同一个气泡里逐字渲染，工具调用的进度也折进同一个气泡。开关是全局的 `streaming.enabled`；企业微信自己的 `display.platforms.wecom.streaming` 默认为真，只在全局开关打开时才起作用，设为假可以让它保持单次投递。另有一个只收推送的回调适配器，本篇资料没有它的配置细节。

### 微信

注意区分：这个适配器接的是**个人微信号**，走的是腾讯的 iLink 机器人接口，和企业微信是两回事。

> 先看这条警告，能省掉半天的排查。扫码登录接上的是一个 iLink 机器人身份，不是一个可以完全脚本化的普通个人号。后果有三条：这个身份一般无法像普通联系人那样被拉进普通的微信群；iLink 通常不会把普通微信的群事件送到网关，包括对你扫码用的那个个人号的艾特；艾特你扫码用的个人号，不等于艾特这个机器人，两者是不同的身份。群策略和群白名单这两个设置，只在 iLink 确实为你的账号类型返回群事件时才生效。实践中，多数部署只有发到机器人的私聊能可靠工作。群消息进不来时，限制在 iLink 那一侧，不在 Hermes。只要群策略不是禁用，网关启动时都会在日志里打一条警告。

前提两样：一个个人微信号；Python 包 `aiohttp` 和 `cryptography`。装依赖用下面这条，它同时带上终端里渲染二维码所需的支持：

```bash
python -c "import pm; pm.sync_venv(['messaging'], explicit=True)"
```

**第一步，扫码。** 跑 `hermes gateway setup` 选微信。向导向 iLink 接口申请一个二维码，显示在终端里，或者给你一个链接；你用微信手机端扫码，在手机上确认登录；账号凭据自动保存到 `~/.hermes/weixin/accounts/`。成功后会看到一行「微信连接成功」加账号编号。账号编号、令牌和接口地址都由向导存好，不用手配。

**第二步，写配置。** 在环境变量文件里至少写账号编号：

```bash
WEIXIN_ACCOUNT_ID=your-account-id
WEIXIN_DM_POLICY=open
WEIXIN_ALLOWED_USERS=user_id_1,user_id_2
WEIXIN_HOME_CHANNEL=chat_id
WEIXIN_HOME_CHANNEL_NAME=Home
# WEIXIN_TOKEN=your-bot-token                        可选，覆盖扫码保存的令牌
# WEIXIN_SPLIT_MULTILINE_MESSAGES=true               可选，恢复旧的多行拆分行为
```

**第三步，启动。** 运行 `hermes gateway`。适配器恢复已保存的凭据，连上接口，开始长轮询。

它内置的几项保障值得知道。媒体传输走加密的内容分发网络，加解密自动完成。回复的连续性凭据落盘，重启不丢。出站的媒体地址在下载前会做校验，防 SSRF。消息去重用五分钟的滑动窗口。临时性的接口错误会自动退避重试。消息不到上限时保持一个气泡，超长才在逻辑边界处拆分。支持 Markdown，客户端支持时可以原生渲染标题、表格和代码块。

### 钉钉

**第一步，装依赖。** 钉钉的 SDK 不在核心依赖里：

```bash
cd ~/.hermes/hermes-agent && python -c "import pm; pm.sync_venv(['dingtalk'], explicit=True)"
```

它带来三个包：`dingtalk-stream` 是官方的 Stream 模式 SDK；`httpx` 用来通过会话 Webhook 发回复；`alibabacloud-dingtalk` 是开放接口 SDK，用于 AI 卡片、表情回应和媒体下载。装完重新激活环境并重启 Hermes。

**第二步，建应用。** 到钉钉开发者后台，用管理员账号登录，进应用开发下的自建应用，创建一个应用，入口视控制台版本可能是微应用或机器人。填名称和描述。创建后在凭证页找到 Client ID 和 Client Secret，两样都复制下来。密钥只在创建时显示一次，丢了只能重置。

**第三步，开机器人。** 在应用设置里添加机器人能力，然后把消息接收模式选成 Stream 模式。它是一条由你的机器主动发起的长连接，不需要公网地址、域名或 Webhook 端点，NAT 和防火墙后面都能用。

**第四步，找自己的用户编号。** 钉钉的用户编号是组织管理员设置的字符串。两个办法：问管理员，编号在管理后台的通讯录成员页里；或者先把网关跑起来，给机器人发一条消息，再到日志里找发送者编号。

**第五步，配 Hermes。** 跑 `hermes gateway setup` 选钉钉。推荐用扫码的设备授权流程：用钉钉手机端扫终端里的二维码，Client ID 和 Secret 自动返回并写入环境变量文件，不用再跑开发者后台。已经有凭据的话，按提示粘贴凭据和白名单的用户编号。手动写的话：

```bash
DINGTALK_CLIENT_ID=your-app-key
DINGTALK_CLIENT_SECRET=your-app-secret
DINGTALK_ALLOWED_USERS=user-id-1,user-id-2

# 可选：群聊的开关
# DINGTALK_REQUIRE_MENTION=true
# DINGTALK_FREE_RESPONSE_CHATS=cidABC==,cidDEF==
# DINGTALK_MENTION_PATTERNS=^小马
# DINGTALK_HOME_CHANNEL=cidXXXX==
```

一个小提示：扫码授权页上显示的授权来源目前是另一个名字，这是因为授权地址在接口层被写死了。它只影响同意页的展示，你创建的机器人完全属于你的企业。

### QQ

QQ 走的是官方的机器人接口第二版，支持单聊、群里的艾特、频道和私聊消息，带语音转写。收消息靠一条到 QQ 网关的持久 WebSocket，发回复走 REST 接口。

**第一步，建机器人。** 到 QQ 开放平台注册一个新的机器人应用，记下 App ID 和 App Secret。开启所需的意图：单聊消息、群艾特消息、频道消息。先用沙箱模式测试，或者直接发布上线。

**第二步，装依赖。** 适配器要 `aiohttp` 和 `httpx`：

```bash
python -c "import pm; pm.sync_venv(['messaging'], explicit=True)"
```

**第三步，配 Hermes。** 跑 `hermes gateway setup` 选 QQ 机器人，或者在环境变量文件里写 `QQ_APP_ID` 和 `QQ_CLIENT_SECRET`。

| 变量 | 作用 | 默认 |
|---|---|---|
| `QQ_APP_ID`、`QQ_CLIENT_SECRET` | 必填的应用凭据 | — |
| `QQBOT_HOME_CHANNEL` | 接收定时任务和通知的 OpenID | — |
| `QQBOT_HOME_CHANNEL_NAME` | 主频道的显示名 | `Home` |
| `QQ_ALLOWED_USERS` | 允许私聊的用户 OpenID，逗号分隔 | 开放 |
| `QQ_GROUP_ALLOWED_USERS` | 允许在群里使用的用户 OpenID | — |
| `QQ_ALLOW_ALL_USERS` | 设为真则放开所有私聊 | 假 |
| `QQ_PORTAL_HOST` | 覆盖门户地址，沙箱路由填 `sandbox.q.qq.com` | `q.qq.com` |
| `QQ_STT_API_KEY`、`QQ_STT_MODEL` | 转写服务的密钥和模型名 | 模型默认 `glm-asr` |

细粒度配置写在配置文件的 `platforms.qqbot.extra` 下。其中 `markdown_support` 开启 QQ 的 Markdown 消息类型，它只能在这里配，没有对应的环境变量；`dm_policy` 和 `group_policy` 取开放、白名单或禁用；`stt` 下设转写服务的提供商、地址、密钥、模型和超时，超时默认六十秒。转写服务的地址不要用环境变量，资料明确说那个变量不会被直接读取。

语音转写分两级。先用 QQ 内置的语音识别，免费，总是先试；语音消息附件里自带的识别文本就用它。内置的没返回文本，才调用你配置的转写服务，默认提供商是智谱，模型是 `glm-asr`，也可以换成 Whisper 或任何兼容的接口。

排障对照。一连上就断，通常是凭据错了、意图没开，或者机器人还在沙箱模式，只能收沙箱测试通道的消息。语音没转写，先看附件里有没有内置的识别文本，再查转写服务的密钥，最后看网关日志。消息发不出去，核对意图是否开启、私聊是否被白名单挡住、群里是否艾特了机器人、主频道变量是否设对。连接报错，确认依赖已装，确认能访问 QQ 的接口域名和 WebSocket 网关。

## 十二、另外三个入口：Webhooks、A2A、接口服务

聊天平台和定时器之外，还有三条路能让外部系统驱动你的 Agent。

### Webhooks：让外部事件触发一次运行

Webhook 适配器是一个 HTTP 服务。它接收外部系统发来的 POST 请求，校验 HMAC 签名，把请求体转成 Agent 的提示词，再把回复送回来源或另一个平台。代码托管、议题跟踪、支付这类服务的事件都能接。

启用有两种办法。一是向导里勾选，顺便设端口和全局密钥。二是写环境变量：

```bash
WEBHOOK_ENABLED=true
WEBHOOK_PORT=8644
WEBHOOK_SECRET=your-global-secret
```

网关跑起来后，用 `curl http://localhost:8644/health` 验证，正常会返回状态为正常、平台为 Webhook 的 JSON。然后把外部服务的推送地址指向 `http://你的服务器:8644/webhooks/<路由名>`。

路由定义了不同来源怎么处理，写在配置文件的 `platforms.webhook.extra.routes` 下；也可以用 `hermes webhook subscribe` 动态创建。适配器设置既可以写在 `extra:` 下，也可以直接写在 `platforms.webhook:` 下，两处都认；同一个键两处都有时，嵌在 `extra:` 下的那个赢。

| 属性 | 必填 | 作用 |
|---|---|---|
| `secret` | 是 | 校验签名用的密钥，没设则回落到全局密钥。测试时可以填一个明确的不安全标记来跳过校验 |
| `signature` | 否 | 把路由钉在一种签名方案上：通用、GitHub、GitLab 或 Linear。建议设，不设则接受所有支持的方案 |
| `events` | 否 | 接受的事件类型列表，空则全收 |
| `prompt` | 否 | 提示词模板，用点号访问请求体字段；不设则把整个请求体倒进提示词 |
| `filters` | 否 | 声明式的过滤，不匹配的请求返回「已忽略」和原因，状态码仍是成功 |
| `script` | 否 | 过滤或转换脚本，请求体以 JSON 从标准输入进；输出空、安静标记或非零退出码都表示忽略 |
| `skills` | 否 | 这次运行要加载的技能 |
| `toolsets` | 否 | 只为这条路由替换工具集。只能手改配置，订阅命令设不了 |
| `deliver` | 否 | 回复发到哪，默认只记日志 |
| `deliver_extra` | 否 | 投递的附加配置，比如仓库、合并请求编号、聊天编号，支持同样的模板写法 |
| `deliver_only` | 否 | 为真时完全跳过 Agent，模板渲染出来的文字直接发出去 |
| `cron_job` | 否 | 改为触发一个已有的定时任务，和上一项互斥 |
| `profile` | 否 | 开了多 profile 网关时，指定由哪个 profile 执行 |
| `coalesce` | 否 | 把同一个实体上密集到达的多个事件合并成一次运行 |

几个设计点值得展开。

**直接投递，零模型开销。** `deliver_only` 为真时，渲染后的模板就是消息本身，不经过 Agent，亚秒级送达。它要求投递目标是一个真实的去向，不能只记日志。

**事件触发的定时任务。** 路由里写了 `cron_job`，每来一个事件就触发那个任务，而不是开一个全新的 Webhook 会话。渲染出的提示词成为这次运行的临时上下文，任务自己的提示词、技能、模型和投递设置照常生效。一个反馈一到就触发、不用等下一个时间点的任务，就是这么做的。

**通过认证不等于可信。** 这是官方单独强调的一条。请求体里的字段是不可信数据，把整个请求体倒进提示词，等于让任何能发这个 Webhook 的人给你的 Agent 下指令。所以用 `prompt` 模板只取需要的字段，用 `filters` 先筛，把 `signature` 钉死到一种方案。不在方案里的签名头，会和未知路由一样得到「未找到」。

**工具集只能手改。** `toolsets` 这一项故意不开放给订阅命令，这样 Agent 自己创建的订阅就没法给自己加高权限的工具。名字的校验方式和平台级工具集配置一致，不认识的名字会被丢弃。

**合并抖动。** `coalesce` 用一个必填的键标识逻辑实体，比如用合并请求的编号，再配一个静默窗口，默认三十秒。

### A2A：让别的 Agent 把你的 Agent 当工具

A2A 是开放的 Agent 间协议，一点零版，由 Linux 基金会托管。Hermes 的 A2A 插件是双向的：你的 Agent 可以把别的 A2A Agent 当工具调用，别的 Agent 也能通过 HTTP 把任务发给你的 Hermes。它能和任何遵循协议的对端互通，包括另一个 Hermes 和基于官方 SDK 构建的 Agent。

三种典型用法。跨机器的 Hermes 对 Hermes，让桌面上的 Agent 把任务交给服务器上的，各自带各自的记忆、工具和凭据。委托给专家 Agent，对端在它的「名片」上宣称了自己会搜索、研究或编码，就可以被中途发现并调用。把自己变成一个可调用的服务，让别的框架的 Agent 来派活。

同机上要多 Agent 协作，别用 A2A，用进程内的委托子 Agent 或看板。A2A 是用来跨进程、跨机器、跨框架的。

```bash
hermes gateway setup      # 选 A2A
```

```yaml
gateway:
  platforms:
    a2a:
      enabled: true
      extra:
        port: 9900
```

出站的客户端工具是一个工具集，默认关闭，按平台逐个打开：

```bash
hermes tools enable a2a --platform cli        # 命令行和终端界面
hermes tools enable a2a --platform telegram   # 或任何消息平台
hermes tools enable a2a --platform a2a        # 让入站的 A2A 任务也能调对端，形成链式调用
```

这些工具在每种进程里都可用：命令行、终端界面、网关和定时任务，不需要入站平台开着。

| 工具 | 作用 |
|---|---|
| `a2a_discover(url)` | 取回对端的名片并摘要 |
| `a2a_call(agent, message, context_id?)` | 发一个任务，拿回复；带上下文编号可以多轮 |
| `a2a_list()` | 已配置的对端、保存的对话、指标 |
| `a2a_history(context_id)` | 回看一段持久化的 A2A 对话 |
| `a2a_orchestrate(capability, message, mode?)` | 把任务发给所有宣称某项能力的对端，模式有全部、首个、最佳 |

已知的对端写在配置文件里：

```yaml
a2a_agents:
  researcher:
    url: "http://research-box.local:9900"
    auth: { type: bearer, token: "..." }
    timeout: 120
    capabilities: [web_search, research]
```

入站这一侧，Hermes 对外提供四样东西。名片，在标准的路径 `/.well-known/agent-card.json` 上，旧路径也仍然应答，上面写着 Agent 的名字、由启用的工具集推导出的技能，以及鉴权要求。远程调用接口，支持一点零版的规范方法，也兼容一点零之前的路径式别名。流式，走服务器推送事件。长任务的推送通知，用强哈希的消息认证码签名。

入站任务被注入一个**活跃的网关会话**，服务其他频道的那个 Agent、记忆和工具原样可用，最终回复作为任务结果返回给调用方。对话按上下文编号区分，对端可以多轮。

一条升级提醒。转发到另一个本地 profile 的会话，现在提交给那个 profile 的网关所有者，没有回落路径。历史的转发会话如果按标题匹配上了，返回的是「需要运行时协调」而不是直接接上，因为旧适配器的标题不含对端和租户身份，不同的上下文可能共用过一份记录。这类历史会话目前没有自动迁移，也不要靠改标题或改数据库来绕过检查。

### 接口服务

接口服务把 Hermes 暴露成一个 OpenAI 兼容的 HTTP 端点。任何会说 OpenAI 格式的前端都能把 Hermes 当后端接上来：请求由 Agent 带着完整的工具集处理，终端、文件操作、联网搜索、记忆、技能都在，返回最终的回复；流式输出时工具进度内联出现，前端能显示 Agent 正在做什么。

它和定时任务的关系有一条要先知道。当平台凭据在中继连接器里时，单独触发的定时任务会通过接口服务转给网关，接口是 `POST /api/jobs/{id}/run`，前提是接口服务这个平台已启用，并配有至少十六位的密钥 `API_SERVER_KEY`。**启用三步。** 在环境变量文件里加两行，启动网关，日志里出现 `[API Server] API server listening on http://127.0.0.1:8642`；再把任何 OpenAI 兼容的客户端指到 `http://localhost:8642/v1`，先用 curl 测一下：

```bash
API_SERVER_ENABLED=true
API_SERVER_KEY=change-me-local-dev
# 可选：仅当浏览器需要直接调用 Hermes 时才设
# API_SERVER_CORS_ORIGINS=http://localhost:3000
```

```bash
curl http://localhost:8642/v1/chat/completions \
  -H "Authorization: Bearer change-me-local-dev" \
  -H "Content-Type: application/json" \
  -d '{"model": "hermes-agent", "messages": [{"role": "user", "content": "Hello!"}]}'
```

**鉴权。** 走 `Authorization` 头的 Bearer 令牌，密钥由 `API_SERVER_KEY` 配置：

```http
Authorization: Bearer ***
```

三条要知道。密钥在每一种部署里都是必填的，包括默认只绑 `127.0.0.1` 的情况；接口服务给出的是 Hermes 工具集的全部访问权，包括执行终端命令。浏览器跨域默认不开，确有浏览器要直接调用的，用 `API_SERVER_CORS_ORIGINS` 设一份明确的白名单，并保持它尽量窄；开了之后预检响应带 `Access-Control-Max-Age: 600`，流式响应也带跨域头，`X-Hermes-Session-Id` 和 `Idempotency-Key` 是允许的请求头。多数前端是服务器对服务器地连，根本不需要跨域。所有响应都带两个安全头：`X-Content-Type-Options: nosniff` 和 `Referrer-Policy: no-referrer`。

**配置项。**

| 变量 | 默认 | 说明 |
|---|---|---|
| `API_SERVER_ENABLED` | `false` | 启用接口服务 |
| `API_SERVER_PORT` | `8642` | HTTP 服务端口 |
| `API_SERVER_HOST` | `127.0.0.1` | 绑定地址，默认只有本机 |
| `API_SERVER_KEY` | 必填 | 鉴权用的 Bearer 令牌 |
| `API_SERVER_CORS_ORIGINS` | 无 | 允许的浏览器来源，逗号分隔 |
| `API_SERVER_MODEL_NAME` | profile 的名字 | `/v1/models` 上的模型名，默认是 profile 的名字，默认 profile 叫 `hermes-agent` |

同样的设置可以写在配置文件里，位置是 `gateway.api_server:` 下，也接受 `gateway.platforms.api_server:` 或顶层的 `platforms.api_server:`；环境变量优先于配置文件里的值：

```yaml
gateway:
  api_server:
    enabled: true
    port: 8642
    host: 127.0.0.1
    key: your-secret-key
    cors_origins: http://localhost:3000
    model_name: my-hermes
    max_concurrent_runs: 10   # 并发运行的上限；0 表示不限
    history_tool_output_max_chars: 0   # 存下来的 /v1/responses 历史里，工具输出的截断长度；0 表示原样保存
```

两个多出来的键值得解释。`max_concurrent_runs` 默认 `10`，管的是接口服务直接发起的 Agent 运行，OpenAI 兼容端点、Runs 端点和会话聊天端点都算；到上限时新的运行请求被拒，返回 HTTP 429 和 `Too many concurrent runs (max N)`，客户端应当退避重试；`0` 关掉限制，负数按 `0` 处理。定时任务触发的运行，`POST /api/jobs/{id}/run` 和 `POST /api/cron/fire`，走定时调度器，受定时任务自己的限制管，不占这个上限。`history_tool_output_max_chars` 默认 `0`，原样保存：每一份存下来的响应都嵌着完整的累计对话历史，几段很大的工具输出就能让一次写入达到几百 KB；设了上限之后，存下来的历史里每段工具输出和每个字符串形式的工具调用参数超过这个长度就截断，尾部加一个 `...[N more chars]` 标记。用户和助手的文字从不截断，`response.completed` 的载荷和增量的流式事件也不受影响。但存下来的历史就是下一轮链式调用时模型看到的东西，开了截断，模型回放的也会变少，需要跨轮保留完整工具输出的工作流就让它保持 `0`。

**端点清单。**

| 分组 | 方法与路径 | 作用 |
|---|---|---|
| OpenAI 兼容 | `POST /v1/chat/completions` | 标准的 Chat Completions 格式。无状态，每次请求用 `messages` 数组带上完整对话 |
| | `POST /v1/responses` | Responses 接口格式，靠 `previous_response_id` 在服务端保存对话状态，多轮上下文不用客户端自己管 |
| | `GET /v1/responses/{id}`、`DELETE /v1/responses/{id}` | 取回、删除一份存下来的响应 |
| | `GET /v1/models` | 把 Agent 列成一个可用模型，多数前端靠它做模型发现 |
| | `GET /api/model/options` | 给懂 Hermes 的客户端用，和控制台、终端界面同一份提供商与模型的清单，带能力提示和价格 |
| | `GET /v1/capabilities` | 机器可读的能力描述，供外部界面、编排器和插件桥判断当前版本支持哪些能力 |
| 健康检查 | `GET /health`、`GET /v1/health` | 存活探针，返回 `{"status": "ok"}` |
| | `GET /health/detailed` | 需要鉴权的就绪检查，供监控用。只暴露状态和计数，不暴露配置值、凭据、路径、命令和原始错误；降级时仍是 HTTP 200，要看顶层的 `status` 和 `readiness.checks` |
| Runs | `POST /v1/runs` | 新建一次 Agent 运行，返回 `run_id`。请求体是简单的 `input` 字符串，可选 `session_id`、`instructions`、`conversation_history` 或 `previous_response_id` |
| | `GET /v1/runs/{run_id}` | 轮询运行状态，不用挂着流式连接 |
| | `GET /v1/runs/{run_id}/events` | 服务器推送事件流：工具进度、增量文本和生命周期事件 |
| | `POST /v1/runs/{run_id}/stop` | 中断一次运行，立刻返回 `{"status": "stopping"}`；运行先记为 `stopping`，等工作真正退出才落成 `cancelled` |
| | `POST /v1/runs/{run_id}/approval`、`POST /v1/runs/{run_id}/clarify` | 回复挂起的审批或澄清 |
| | `POST /v1/runs/{run_id}/resolve-unknown` | 运行状态为 `unknown` 时，确认那次丢失的执行不会再完成 |
| 定时任务 | `GET /api/jobs`、`POST /api/jobs` | 列出、新建定时任务，请求体的形状和 `hermes cron` 一样：提示词、日程、技能、提供商覆盖、投递目标 |
| | `GET /api/jobs/{job_id}`、`PATCH /api/jobs/{job_id}`、`DELETE /api/jobs/{job_id}` | 读单个任务的定义和上次运行状态；部分更新，改动合并进去；删除，并取消在途的运行 |
| | `POST /api/jobs/{job_id}/pause`、`POST /api/jobs/{job_id}/resume`、`POST /api/jobs/{job_id}/run` | 暂停，下次运行的时间戳挂起；恢复；立即触发一次计划外的运行 |
| 会话 | `/api/sessions` 下的九个接口 | 不开控制台就能用 REST 管理会话，见下表 |
| 发现 | `GET /v1/skills`、`GET /v1/toolsets` | 只读地列出 Agent 的技能和工具集，让外部客户端确定性地查能力，不用问模型 |

全部接口都由同一把 `API_SERVER_KEY` 把门。会话接口在 `/api/sessions/*` 下：

| 方法 | 路径 | 说明 |
|---|---|---|
| `GET` | `/api/sessions` | 列出会话，分页参数有 `limit`、`offset`、`source`、`include_children` |
| `POST` | `/api/sessions` | 建一个空会话 |
| `GET` | `/api/sessions/{id}` | 读会话元数据 |
| `PATCH` | `/api/sessions/{id}` | 改标题或 `end_reason` |
| `DELETE` | `/api/sessions/{id}` | 删除会话 |
| `GET` | `/api/sessions/{id}/messages` | 会话的消息历史。`include_compacted=true` 连上下文压缩时归档的轮次一起返回，默认只有现存记录；`inline_images=false` 把图片附件渲染成 `[image]` 占位符，记录只有几千字节，适合走网络读 |
| `POST` | `/api/sessions/{id}/fork` | 按会话存储的谱系分叉，和命令行的 `/branch` 语义一致 |
| `POST` | `/api/sessions/{id}/chat` | 同步跑一轮 |
| `POST` | `/api/sessions/{id}/chat/stream` | 单轮的服务器推送事件流，依次是 `assistant.delta`、`assistant.commentary`、`tool.started`、`tool.completed`、`tool.failed`，最后以 `run.completed`、`run.failed` 或 `run.cancelled` 之一收尾 |

审批和澄清两个接口的请求体都要带上当前的 `request_id` 和 `execution_generation`，从 `GET /v1/runs/{run_id}` 的 `pending_controls` 里读；审批再带 `choice`，例如 `once` 或 `deny`，澄清带字符串的 `answer`。过期的一代、别人的提示编号、已结束的运行都返回 HTTP 409。`resolve-unknown` 的请求体恰好是 `admission_id` 和 `execution_generation` 两个字段，成功时返回 `outcome: "interrupted"` 的终态回执，并放行排在其后的运行；原样重试返回同一份回执，所以响应丢了再发是安全的。

**按请求选模型。** 已鉴权的客户端可以在请求里带三个字段，临时盖过默认的模型选择：`model` 是这一轮的目标模型，`provider` 是解析凭据和运行时用的提供商，`model_options` 是只作用于这一次请求的推理和服务等级控制。这些字段在 `/v1/chat/completions`、`/v1/responses`、`/v1/runs` 和两个会话聊天接口上都接受。优先级是确定的四级：会话里已有的 `/model` 覆盖；请求的 `model` 命中 `gateway.platforms.api_server.model_routes` 里配置的别名时按映射走；都不命中时用请求里直接的 `model` 和 `provider`；最后才是全局配置和环境变量的默认值。`model_options` 无论哪一级胜出都只作用于本次请求。请求带的 `provider` 和已配置的 `model_routes` 别名冲突时，Hermes 返回 `400`，而不是悄悄把路由的凭据和另一个提供商混用。

有一个防呆要记住：在 `POST /v1/chat/completions` 和 `POST /v1/responses` 上，只带 `model`、不带 `provider` 的值会被忽略，因为通用的 OpenAI 客户端常常写死模型名，已有的部署依赖它回落到网关默认值。要认这种值，打开：

```yaml
gateway:
  platforms:
    api_server:
      direct_model_requests: true
```

带了 `provider` 的请求，以及 Hermes 自己的 `/v1/runs` 和会话聊天接口，不受这个开关影响，一律认请求的模型。

**两个请求头。** `X-Hermes-Session-Id` 标识对话记录，发 `/new` 时会轮换。`X-Hermes-Session-Key` 是给多用户前端用的长期记忆作用域标识，和对话记录无关：多用户前端需要一个稳定的按频道的标识，Hermes 把它一路传给 Agent，记忆提供者据此推导出稳定的作用域。规则是最多 256 个字符，含控制字符（`\r`、`\n`、`\x00`）的被拒，值会在响应里原样回显。

```http
POST /v1/chat/completions HTTP/1.1
Authorization: Bearer ***
X-Hermes-Session-Id: transcript-alpha
X-Hermes-Session-Key: agent:main:webui:dm:user-42
```

**幂等键。** `POST /v1/chat/completions` 和 `POST /v1/responses` 接受 `Idempotency-Key` 请求头。规范的会话权威模式下，一个键就是一次持久化的受理身份：带它的第一个请求被受理并只运行一次，之后这个键就属于那次受理；键按鉴权过的 profile 和凭据隔离，另一个 profile 或轮换后的 `API_SERVER_KEY` 复用同一个客户端键，算新的请求。重试分两种：带着同样的身份字段和目标原样重试，拿到的是原来的答复；改了身份字段，或把键发到另一个会话，是冲突，拒绝，码是 `admission_conflict`，什么都不会运行。流式的 Chat Completions 例外：流已经以 HTTP 200 打开，拒绝是流的最后一个块，`finish_reason` 为 `error`、`error.message` 为 `admission_conflict`，所以要看那一个块，不看状态码。旧模式，也就是没有会话权威时，非流式请求靠一个五分钟的内存缓存去重，流式请求不去重。

`POST /v1/runs` 的键有自己的账本：长度一到二百五十五个可见 ASCII 字符；Hermes 在开始干活之前先持久地占住这个键；原样重试返回原来的 `run_id`，状态码 202，并带 `Idempotency-Replayed: true`，网关重启之后、运行完成、失败或取消之后都一样；同一个键配不同的请求体，返回 409，码 `idempotency_key_conflict`；键按鉴权过的 profile 和凭据隔离，最后一次状态更新之后保留二十四小时。客户端应当用唯一且不可猜测的键，不要把一个键复用到无关的操作上。不带这个头的请求保持原来的行为，每次都新建一个运行。

**终态要读准。** 流式响应里出现助手的收尾帧，不等于执行成功。Chat Completions 对被打断的轮次报 `finish_reason: "cancelled"`，失败报 `"error"`，不会伪装成成功的 `"stop"`。一轮把迭代预算，即 `agent.max_turns`，用光时，仍会给出 Agent 对已有发现的收尾，Chat Completions 用 `finish_reason: "length"` 加 `hermes.error_code: "iteration_budget_exhausted"` 送达，Responses 报 `status: "incomplete"`；把它当作一个提前停下的可用答复，不是取消。网关在有运行在途时关闭，这个运行先被持久化为 `interrupted`，再让 Agent 停下，所以一个持久的运行不会以 `running` 的状态活过一次重启。所有流式接口每十秒没有事件就发一行 `: keepalive` 注释，免得长工具调用触发客户端的空闲超时；标准的流式客户端会忽略注释行，自己写解析器时要跳过以 `:` 开头的行。

**接口会话是独立的会话。** `session_id` 和 `X-Hermes-Session-Id` 只能指接口服务自己建的或可以建的会话，绑不上别的界面拥有的会话，命令行、终端界面、桌面端、ACP 或消息平台里的对话都不行。这样的请求在任何受理之前就被拒，HTTP 409，码 `permission_denied`，不建运行，也不保留幂等键的占位，原样重试还是 409。要在别的界面的聊天上接着干，走网关的 WebSocket，在共享会话上提交，而不是走 OpenAI 兼容的路由。

**流式里的三类事件。** Chat Completions 用标准的 `chat.completion.chunk` 事件，外加 Hermes 自己的 `hermes.tool.progress` 事件表示工具开始；严格的 OpenAI 客户端吃不消命名事件的话，设 `gateway.platforms.api_server.tool_progress_events: false` 关掉，默认 `true`，内容块不受影响。这个关闭只管 Chat Completions，`/v1/runs/{id}/events` 总是发工具事件。Responses 在流里发规范原生的 `function_call` 和 `function_call_output` 输出项，客户端可以实时画出结构化的工具界面；`output` 数组里的工具调用是 Hermes 的 Agent 在服务端已经执行过的，以 `"status": "completed"` 回放，永远不会当成待客户端执行的调用。模型推理内容只在模型确实产出、且解析后的 `reasoning` 配置允许时才发出：Chat Completions 里在 `choices[0].delta.reasoning_content`，Responses 里是原生的 `reasoning` 输出项；输入侧的关闭开关是 `model_options.reasoning.enabled: false`；`GET /v1/capabilities` 用 `features.reasoning_streaming: true` 宣告支持。多轮的接法有三种：Responses 的 `previous_response_id`、具名对话的 `conversation` 参数，或者 Chat Completions 里带上 `X-Hermes-Session-Id`。

**系统提示词是叠加的。** 前端发来的 `system` 消息，Chat Completions，或 `instructions` 字段，Responses，叠在 Hermes 核心系统提示词之上。Agent 保留全部工具、记忆和技能，前端的提示词只是额外的指令，所以可以按前端定制行为而不丢能力。

**多 profile。** 给多个用户各自一套隔离的 Hermes，独立的配置、记忆、技能，就给每个 profile 在它自己的 `.env` 里配接口服务，端口错开：

```bash
# 每个用户一个 profile
hermes profile create alice
hermes profile create bob

# API_SERVER_* 是环境变量，不是 config.yaml 的键，所以写进各自 profile 的 .env
cat >> ~/.hermes/profiles/alice/.env <<EOF
API_SERVER_ENABLED=true
API_SERVER_PORT=8643
API_SERVER_KEY=alice-secret
EOF

cat >> ~/.hermes/profiles/bob/.env <<EOF
API_SERVER_ENABLED=true
API_SERVER_PORT=8644
API_SERVER_KEY=bob-secret
EOF

# 启动每个 profile 的网关
hermes -p alice gateway &
hermes -p bob gateway &
```

每个 profile 的接口服务自动把 profile 的名字宣告为模型编号：`http://localhost:8643/v1/models` 上是模型 `alice`，`8644` 上是 `bob`。前端里把它们加成两个连接，模型下拉框里就是两个各自独立的 Hermes。

另一种是一个共享的监听器经 `/p/<profile>/…` 前缀服务每个 profile，前提是开了多 profile 网关路由，即 `gateway.multiplex_profiles`。这时鉴权绑定到被路由的 profile：访问 `/p/<profile>/v1/...` 必须带那个 profile 自己的 `API_SERVER_KEY`，来自 `~/.hermes/profiles/<profile>/.env`，默认监听器的密钥在具名 profile 的前缀上被拒；不带前缀的路由和 `/p/default/...` 继续用默认 profile 的密钥；具名 profile 没有自己的 `API_SERVER_KEY` 就直接不可达，直到你设一个。运行按 profile 隔离，`/v1/runs/{run_id}` 及其 `events`、`stop`、`steer`、`approval` 路由只回应创建它的 profile，别的 profile 的运行编号返回 `404`，不是 `403`。这是一个破坏性变更，2026 年 7 月生效：此前默认 profile 的有效密钥在任何 `/p/<profile>/` 前缀上都通行；依赖一把共享密钥跨 profile 前缀的，要给每个 profile 的 `.env` 设不同的 `API_SERVER_KEY`，复用的默认密钥在具名前缀上现在返回 `401`。

**边界。** 存下来的响应放在 SQLite 里，网关重启后还在，最多一百份，按最近最少使用淘汰。不支持文件上传：两个兼容端点都支持内联图片，远程的 `http(s)` 地址和 `data:image/...` 地址都行，上传的文件，即 `file`、`input_file`、`file_id`，和非图片的 `data:` 地址返回 `400 unsupported_content_type`。`/v1/models` 是故意做便宜的兼容面，只宣告一个稳定的别名，`hermes-agent` 或当前 profile 的名字，不枚举 Hermes 能路由到的每一个提供商和模型组合，也不带价格和能力信息；要这些，用带鉴权的 `/api/model/options`，加 `?refresh=1` 会转为完整探测并清掉提供商模型的缓存。能接的前端，官方列了已测试或有文档的十来个，例如 Open WebUI、LobeChat、LibreChat 等；用 OpenAI 的 Python SDK 时把 `base_url` 设成 `http://localhost:8642/v1`。接口服务还是网关代理模式的后端：另一个 Hermes 网关实例把 `GATEWAY_PROXY_URL` 指向这个接口服务时，会把所有消息转发过来，而不是自己跑 Agent，适合拆分部署，比如一个负责端到端加密的容器把活转给宿主机上的 Agent。旧的浏览器扩展控制协议已经移除，升级时会顺手清掉配置里残留的 `browser.extension_control` 块。

## 十三、多 profile 网关

profile 是彼此隔离的一套配置，各有自己的配置、技能和定时任务。多 profile 有两种跑法。

**一个网关带多个 profile。** 本机的网关给每个 profile 的定时任务计时，所以某个 profile 不需要开着。给第二个 profile 配对 WhatsApp，用的是带 profile 参数的命令 `hermes -p work whatsapp`。某个 profile 开了 WhatsApp 但没有配对凭据，它会被跳过，状态显示「未配对」，并给出配对命令。状态也能按 profile 看：`hermes gateway status --profile work`。

**每个 profile 各跑一个网关。** 这种模式下端口要错开，否则互相打架。

WhatsApp 的桥接是个典型例子。每个 profile 可以有自己独立的已配对会话。显式配置的桥接端口优先；没配的话，第二个及以后的 profile 会在三千零一到三千九百九十九之间挑一个没人占的端口，并把结果存进自己的一个端口文件，下次启动沿用。启动用的那个 profile 默认用三千端口。

```yaml
platforms:
  whatsapp:
    extra:
      bridge_port: 3001        # 每个 profile 一个不同的端口
```

桥接只监听本机回环地址，但回环不等于可信：同机的任何进程本来都能读到所有入站消息，甚至以你的身份发消息。所以每个会话有一个密钥文件，桥接在每条路由上都要求把它当令牌带上。要接管一个已经在跑的桥接时，网关先发一个挑战，对端证明自己持有密钥才接管，这样抢先占了端口的冒充者永远拿不到令牌。

三种端口冲突的结局要分清。端口被另一个 profile 的桥接占着，当前 profile 的 WhatsApp 启动失败，错误码里会写明端口和对方是谁，别的 profile 照常运行。端口被占着但对端不回应健康检查，它也不会被杀掉，WhatsApp 以「可重试」的状态失败。只有崩溃的网关留下的、且启动设置一致的桥接才会被接管。

Webhook 路由里的 `profile` 属性也是为这种模式准备的。不写，这条路由只有默认 profile 能用；写了 profile 名，这条路由和它的密钥就绑定到带 profile 前缀的路径上。

## 十四、产物投递：把文件原生送进聊天

Agent 生成的文件可以直接送进聊天，不是让你去复制路径，而是作为原生附件。图表是内联图片，PDF 是可下载的文件，表格文件直接上传。Agent 不用写任何特殊标记，只要生成文件，并在回复里提到它的绝对路径。

三个环节串起来。有人产文件：代码执行工具画图，办公技能生成文档、表格和演示稿，PDF 技能出报告，还有生图和语音合成。网关扫描回复里的路径：以支持的扩展名结尾的绝对路径或家目录相对路径会被提取出来，代码块和行内代码里的路径一律忽略，所以代码示例不会被截坏。最后按类型分发：图片在平台支持时内联，视频内联，音频走语音或音频附件，其余作为文件上传。

| 类别 | 扩展名 | 投递方式 |
|---|---|---|
| 图片 | `.png`、`.jpg`、`.gif`、`.webp`、`.svg` 等 | 内联 |
| 视频 | `.mp4`、`.mov`、`.webm` 等 | 内联，视平台支持 |
| 音频 | `.mp3`、`.wav`、`.ogg`、`.m4a` 等 | 语音或音频附件 |
| 文档 | `.pdf`、`.docx`、`.md`、`.epub` 等 | 文件上传 |
| 数据 | `.xlsx`、`.csv`、`.json`、`.yaml` 等 | 文件上传 |
| 演示、压缩包、网页 | `.pptx`、`.zip`、`.html` 等 | 文件上传 |

源代码和日志文件被有意排除，免得 Agent 随手把源码发出去。要把代码给人看，用代码块。

Agent 默认不会主动产文件，得让它知道。临时用，直接说：「把对比结果做成图发我」「把数据导出成表格文件」。长期用，把偏好写进项目的 `AGENTS.md`、全局的人设文件 `~/.hermes/SOUL.md`，或者配置里的一个人设预设，再用 `/personality` 按会话切换。

看板任务也能带产物：完成任务时把文件路径列在 `artifacts` 参数里，通知会连同摘要一起，把每个文件作为原生附件上传到订阅了任务的聊天。磁盘上已经不存在的文件会被静默跳过。上一篇提到的两个技能侧指令在这里生效：`[[as_document]]` 让图片以文件形式投递，`[[audio_as_voice]]` 让音频变成语音气泡。

## 十五、与 Loop 工程的对照

Hermes 的会话内循环，官方说明是对 Claude Code 同名命令的回应，连它的别名也一并兼容，所以两者可以直接对照。Loop 工程那一侧的细节不在本篇资料内，以本书的 [loop 工程实战](../loop工程/01-loop工程实战.md) 和 [跨工具调度对照](../loop工程/05-跨工具调度对照.md) 为准。下表只列 Hermes 这一侧能确定的事实。

| 维度 | Hermes 的做法 |
|---|---|
| 循环跑在哪 | 会话内部，每次唤醒是一次真实的轮次，读最新状态 |
| 节奏 | 固定间隔，或自适应：从一分钟起指数退避到十五分钟，回复一变就回到下限 |
| 怎么停 | 模型自己宣告完成、次数上限、裁判核对的条件、人工停止、一百次的兜底预算 |
| 进程不在了 | 会话可以豁免断开回收，但后端进程必须活着 |
| 真正无人值守 | 换成定时任务，它完全独立于所有会话 |
| 要有完成标准 | 换成持久目标，由裁判驱动 |

两句话的判断。循环是「隔一会儿再看一眼」，适合有人守着的会话。定时任务是「到点就干，不管你在不在」，适合常驻。把需要长期盯着的事写成一个自包含的定时任务，比让一个会话永远挂着更稳。

## 十六、踩坑清单

| 症状 | 原因 | 解法 |
|---|---|---|
| 任务建好了，到点没动静 | 没有运行中的网关；命令行会话不会触发任务 | 启动网关 |
| 任务触发一次就消失了 | 相对延迟和时间戳是一次性的 | 要周期就用间隔或定时表达式 |
| 任务在错误的时间触发 | 机器时钟或时区不对 | 用 `date` 对比列表里的下次运行时间 |
| 到点跑了，什么都没收到 | 提示词让 Agent 把安静标记混进了长回复 | 改成「没变化时只回复安静标记」 |
| 到点跑了，结果没送达 | 目标名大小写写错，或平台没配置 | 对照目标表；看投递失败的细节字段 |
| 技能没加载 | 技能没装，或名字和目录名不一致 | 先装，再逐字核对 |
| Slack 私聊能用，频道里不理人 | 没订阅频道消息事件，或缺读频道历史的权限范围 | 补公开和私有频道两个消息事件；用 `hermes slack manifest --agent-view --write` 生成清单最省事 |
| 飞书审批按钮点了没反应 | 没在回调页签加卡片回调 | 加 `card.action.trigger`，然后发版本 |
| 微信群里艾特没反应 | 机器人身份收不到普通群事件 | 限制在 iLink 一侧，改用私聊 |
| 定时任务里建不了任务 | 定时会话内禁用了任务管理工具 | 在正常会话里建 |
| 循环在后台没动静 | 后端进程退出了 | 放到长驻后端，或改用定时任务 |
| 手动触发报「请启动网关」 | 平台凭据在中继连接器里，只能由网关发送 | 启动网关再触发 |
| 文件路径发了，没变成附件 | 路径写在代码块或行内代码里 | 把路径当普通文字写 |

## 十七、决策指引

| 你要的 | 用什么 | 别用什么 |
|---|---|---|
| 每天固定时间出报表 | 定时任务，用定时表达式 | 会话内循环 |
| 盯着这次部署，就在当前对话里 | 心跳 | 定时任务，它没有对话上下文 |
| 跑到测试全绿为止，同一会话内 | 会话内循环加条件 | 心跳 |
| 一件要反复说「继续」才能做完的事 | 持久目标 | 循环，它是按时间的 |
| 输出内容固定的告警 | 脚本型任务 | 模型任务，白花钱 |
| 需要判断值不值得说 | 脚本取数，加模型判断 | 纯脚本 |
| 外部系统一来事件就动 | Webhook 路由，必要时挂定时任务 | 轮询 |
| 外部事件只通知一声 | Webhook 的直接投递 | 让 Agent 跑一遍 |
| 让别的 Agent 调用你的 Agent | A2A | 聊天平台 |
| 笔记本上接国内 IM | 长连接或长轮询的平台，都不需要公网地址 | 先去申请公网地址 |
| 把文件发给人看 | 回复里写文件的绝对路径 | 把路径放进代码块，那会被忽略 |

## 参考来源

- Hermes Agent 官方文档 [Scheduled Tasks (Cron)](https://hermes-agent.nousresearch.com/docs/user-guide/features/cron)，抓取于 2026-11-23
- [Automate Anything with Cron](https://hermes-agent.nousresearch.com/docs/guides/automate-with-cron)、[Cron Troubleshooting](https://hermes-agent.nousresearch.com/docs/guides/cron-troubleshooting)、[Script-Only Cron Jobs](https://hermes-agent.nousresearch.com/docs/guides/cron-script-only)，抓取于 2026-11-23
- [Cron Internals](https://hermes-agent.nousresearch.com/docs/developer-guide/cron-internals)，抓取于 2026-11-23
- [Session Heartbeats](https://hermes-agent.nousresearch.com/docs/user-guide/features/heartbeat)、[Recurring Loops](https://hermes-agent.nousresearch.com/docs/user-guide/features/loops)、[Persistent Goals](https://hermes-agent.nousresearch.com/docs/user-guide/features/goals)，抓取于 2026-11-23
- [Messaging Gateway](https://hermes-agent.nousresearch.com/docs/user-guide/messaging)，抓取于 2026-11-24
- 各平台接入页：[Telegram](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/telegram)、[Discord](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/discord)、[Slack](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/slack)、[WhatsApp](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/whatsapp)、[Feishu / Lark](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/feishu)、[WeCom](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/wecom)、[Weixin](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/weixin)、[DingTalk](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/dingtalk)、[QQ Bot](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/qqbot)，抓取于 2026-11-23
- [Webhooks](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/webhooks)、[A2A](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/a2a)、[Gateway Session Lifecycle](https://hermes-agent.nousresearch.com/docs/developer-guide/gateway-session-lifecycle)、[Deliverable Mode](https://hermes-agent.nousresearch.com/docs/user-guide/features/deliverable-mode)，抓取于 2026-11-23
- [API Server](https://hermes-agent.nousresearch.com/docs/user-guide/features/api-server)，抓取于 2026-11-23

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。

