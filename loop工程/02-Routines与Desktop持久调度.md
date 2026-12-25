# 云托管 scheduled tasks（原名 Routines）与 Desktop 持久调度：关机也在跑

> 配合 [scheduled-tasks](https://code.claude.com/docs/en/scheduled-tasks) + [routines](https://code.claude.com/docs/en/routines)（页面已改名 Automate work with scheduled tasks）+ [desktop-scheduled-tasks](https://code.claude.com/docs/en/desktop-scheduled-tasks) + [sessions](https://code.claude.com/docs/en/sessions) + [cli-reference](https://code.claude.com/docs/en/cli-reference) + [Platform API routines-fire](https://platform.claude.com/docs/en/api/claude-code/routines-fire) 核实。核实记录：2026-08-27 全量复核；**2026-11-24 复核**——Routines 已改名 scheduled tasks，GitHub 事件新增 Issue，one-off 运行计入 hourly limit，schedule 的时区规则、Desktop 的六档 schedule 与权限细节逐条重核。版本以官方为准。
>
> 📍 本篇 = Loop Engineering **① 自动触发器** 要素深化（云托管 scheduled tasks vs 本机 Desktop 持久调度 + `--resume` 精确范围）。← 回总入口 [README](./README.md)（六要素框架）。

**先对齐叫法**。官方已把云托管的 **Routines** 改名为 **scheduled tasks**（页面副题写着 formerly routines）。旧名没清干净：URL slug 还是 `routines`，CLI 别名 `/routines`、API 路径里的 `/routines/`、beta 头 `experimental-cc-routine-2026-04-01` 也都还在。本文统一写「云托管 scheduled tasks（原名 Routines）」；文件名保持不变，为了不断站内链接。

session 内的 `/loop` / `CronCreate` **关终端就停**。要「关机也在跑」，用云托管 scheduled tasks（Anthropic 云托管，research preview——行为、限额、API 都可能变）或 Desktop scheduled task（本机持久）。这篇讲两者的深度配置 + API 安全模型 + 持久性模型 + `--resume` 精确范围。会话内的 `/loop` 用法见 [`01`](./01-loop工程实战.md)。

**先想清楚你要哪种**，别两个都配一遍：

- 你要的是「**这台机器**开着我就能定时干活、能读本机文件」→ Desktop 任务
- 你要的是「**机器关了也在云端跑**、不管在哪儿都能触发、想接 GitHub 事件」→ 云托管 scheduled tasks
- 两个都想要 → 先云托管（门槛更高，research preview 期功能在快速迭代，早配早排雷），Desktop 任务几乎零成本随时可补

云托管的前置门槛一句话：Pro、Max、Ultra、Team、Enterprise 计划可用。任务挂在**个人 claude.ai 账户下，不与队友共享**，运行计入你账户的用量和限额。默认跑在 Anthropic 管理的云基础设施上，也可以路由到组织的自托管环境。

## ① 云托管 scheduled tasks（原名 Routines）

不要求机器开机、不要求 session 开、跨重启持久。它是一份打包好、自动运行的 Claude Code 配置：一段 prompt + 一个或多个仓库 + 一组 connectors。

### 三种 trigger

| Trigger | 怎么配 | 节奏与限额 | 谁能创建 |
|---|---|---|---|
| **Schedule** | 网页编辑对话框选 preset（hourly / daily / weekly 等）或 **Custom** 填 cron；CLI 用 `/schedule` 建、`/schedule update` 改 | 每小时最多一次，更频的被拒；整点排的会晚几分钟 | 网页 + CLI |
| **API**（HTTP POST） | 网页任务编辑对话框的 Trigger 行里加，生成专属的 Fire URL 和 bearer token | 按需 | **仅网页**，CLI 不能加，也管不了 token |
| **GitHub** 事件 | 网页配（缺 App 会提示装）；CLI v2.1.225+ 可给已有任务加 | 受 per-task、per-account 的小时级 cap 约束，超限事件丢弃到窗口重置 | 网页 + CLI |

一个任务可以叠加多种 trigger。官网的例子：一个 PR review 任务每晚跑、由 deploy 脚本触发、还对每个新 PR 做反应。也可以没有 schedule——只有 API trigger 的，调 endpoint 才跑；只有 GitHub trigger 的，匹配事件才跑。这种任务没有「下次运行时间」。

**先跑哪个 trigger**：新手从 **Schedule** 起步（最直觉、能立刻看 run）；要接自己系统 → **API**；要接 GitHub 流程 → **GitHub**。别一上来三样叠满——每叠一种 trigger 就多一类权限/网络边界要排查。

增删 trigger 在任务编辑对话框的 **Trigger** 行操作，组合多个点 `+`。任务有两个以上 trigger 时，每个带一个垃圾桶图标：删 schedule 或 GitHub event trigger，点垃圾桶再 **Save changes**；删 API trigger 是删它的 token。

### 创建：三个入口，写同一个账户

从网页（`claude.ai/code/routines`）、Desktop app、CLI 三处都能建，写入同一个云账户，一处建的另外两处立刻可见。Desktop app 的路径：**Code** 标签 → sidebar 点 **Scheduled**（或 sidebar 的 **More** 菜单里）→ **New task**。界面还显示旧名时，点 **Routines** 代替 **Scheduled**、**New routine** 代替 **New task**。

任务作为完整的 Claude Code 云会话自治运行：跑 shell 命令、用 skills（包括提交到克隆仓库里的那些）、调用你带上的 connectors。**创建时不选权限模式**，运行时何时会停下来等你，见下面「运行时权限」。

**Web 对话框八步**（`claude.ai/code/routines` 点 **New task**）：

| 步 | 做什么 | 要点 |
|---|---|---|
| 1 | 看清进的是哪个界面 | 按钮写 **New routine** → 走整页表单。菜单有 **Create with Claude** 和 **Set up manually** → 选后者；前者是在聊天里描述任务、让 Claude 帮你建 |
| 2 | 起名、写 prompt | **prompt 是最重要的部分**：任务自治运行，必须自包含，写清做什么、成功长什么样 |
| 3 | 选 trigger | **Trigger** 行选 Schedule / GitHub event / API。选 API 的话，点 Create 时弹出的 **API token** 对话框只显示 token 一次 |
| 4 | 选仓库 | 展开 **Advanced settings** → **General** 标签 → **Repository**，选一个或多个 GitHub 仓库。要在加 GitHub event trigger **之前**选好，没选仓库时那个 trigger 不可用 |
| 5 | 选 environment | 选完仓库后出现 **Cloud environment**，见下面「环境与连接器」 |
| 6 | 选 model 和 effort | prompt 输入框的 model selector 里选，每次运行都用它。模型支持 effort 级别的话，同一个 selector 里的 **Effort** 显示当前级别，可改；选 **Default** 则不提供级别 |
| 7 | 审查 connectors | **Advanced settings** → **Connectors** 标签。你连过的 MCP connectors **默认全部带上**，把用不上的移除——运行中 Claude 能用任何带上的 connector，**包括写操作** |
| 8 | 创建 | 点 **Create**，进任务详情页。下一次 trigger 匹配时才跑；想马上跑点 **Run now** |

对话框还有两种长相，认一下：打开时已经显示 **Repositories** 和 **Environment** 的，各字段直接填在主视图里，不藏在 Advanced settings 下，而且这个对话框只建 Claude Code 任务；直接开了整页的，走下面的整页表单。

有个容易踩的点：同一种对话框也会给 claude.ai chat 建 scheduled task。要让你的成为对话框所说的 Claude Code 任务，**选一个仓库，或者加一个 GitHub event / API trigger**——那种任务才在云会话里跑 Claude Code。

看 run 做了什么：详情页 **History** 列表里点那次 run，它作为一个完整 session 打开，每次 run 都是一个新的，能看 Claude 做了什么、审查改动、创建 PR。

**Desktop 的整页表单**（菜单里选 **Cloud**，页面标题 **New routine** 或 **New scheduled task**）：

| 字段 | 填什么 |
|---|---|
| **Name** | 任务名 |
| **Instructions** | prompt。同一个框里选 model、effort 级别（模型支持的话）、repositories、environment |
| **Select a trigger** | Schedule / GitHub event / API。选 GitHub event 要先选仓库；选 API，在点 Create 后弹出的 **API token** 对话框里复制 token，只显示一次。组合多个点 **Add another trigger** |
| **Connectors** | 默认全带，移除不需要的 |

**Create** 灰着不可用时，鼠标悬停上去看表单还缺什么。

**CLI**：`/schedule`，别名 `/routines`，建出来的任务带 schedule trigger。API trigger 只能网页加；GitHub trigger 网页或 CLI 都行。用法见 [`01`](./01-loop工程实战.md) 第 ⑧ 节。

### Schedule trigger

| 项 | 规则 |
|---|---|
| preset | 网页创建或编辑对话框里选，如 hourly、daily、weekly |
| 整点会晚 | 正好排在整点（如 9:00）的任务，可能晚几分钟才开始。想贴近计划时间，选过几分钟的时间，如 9:07 |
| Custom | preset 没有的节奏：建完任务后在编辑对话框选 **Custom**，填 cron 表达式，如 `0 */2 * * *` 是每两小时。CLI 用 `/schedule update`。**每小时跑超过一次的表达式被拒** |
| preset 的时区 | 选 preset 时，时间按你的本地时区填 |
| cron 表达式的时区 | 表达式只有五个字段时，**小时按 UTC 写**：`0 9 * * 1-5` 是工作日 UTC 时间 9:00。输入框带着 `CRON_TZ=` 前缀的话，保留它、按那个时区写小时；或者删掉前缀、按 UTC 写 |

**漂移纠正**：2026-08-27 版没写时区。现行官网口径是云托管的纯 cron 按 UTC——和 session 内 `/loop`、Desktop 的 Custom cron 按「本地时间」正好相反。跨时区排夜间任务，这一步最容易错。

**one-off 运行**。在某个未来时间戳只跑一次，官网给的用途：稍后提醒自己；灰度结束后开一个清理 PR；上游变更上线后启动后续工作。

| 项 | 现行规则 |
|---|---|
| 怎么建 | 网页编辑对话框选 **One-time** 或 **Once**（看你的对话框显示哪个），设本地时区的日期时间。CLI 用自然语言描述时间，Claude 按当前时间解析，保存前确认绝对时间戳 |
| 跑完之后 | 任务自动关闭，网页标 **Completed**。要再跑，回编辑对话框设一个新的日期时间并保存 |
| 限额 | **和其他 scheduled 运行计入同一个 hourly limit** |

CLI 示例（官方原文）：

```text
/schedule tomorrow at 9am, summarize yesterday's merged PRs
/schedule in 2 weeks, open a cleanup PR that removes the feature flag
```

**漂移纠正**：2026-08-27 版写的是「one-off 不计 daily cap；CLI 侧灰度放量」。现行官网口径：CLI 可以直接建，而且 **one-off 计入 hourly limit**。

### API trigger

给任务一个专属的 HTTP endpoint。带着任务的 bearer token POST 过去，就开一个新 session 并返回 session URL。用来把 Claude Code 接进告警系统、部署流水线、内部工具——凡是能发带鉴权的 HTTP 请求的地方。

**只能在网页加**，CLI 加不了，也管不了 token。

| 步 | 做什么 | 要点 |
|---|---|---|
| 1 | `claude.ai/code/routines` 点任务 → 名字旁的菜单选 **Edit** | 打开 **Edit scheduled task** 对话框 |
| 2 | **Trigger** 行点 `+` 选 **API** | 出现带 **Fire URL** 和 **Token** 的面板 |
| 3 | 复制 Fire URL；点 **Generate token**，立刻从 **Token generated** 对话框复制 token | **只显示一次，之后取不回来**。存进告警工具的 secret store 之类的地方 |
| 4 | POST 时把 token 放进 `Authorization: Bearer` 头 | 见下面的 curl |

两个细节：生成 token 后 API trigger **立即生效，不用点 Save changes**，弄完直接关对话框。每个任务有自己的 token，**scope 只限触发这一个任务**。

token 管理（回到 **Edit scheduled task** 对话框，两个控件都在 API trigger 面板的 token 旁边，立即生效）：

| 操作 | 控件 | 效果 |
|---|---|---|
| 关掉 API 访问 | **Delete token**（**Regenerate** 旁边的垃圾桶图标） | 移除 API trigger |
| 轮换 token | **Regenerate** | 旧 token 立刻失效，**Token generated** 对话框再显示一次新 token |

**漂移纠正**：2026-08-27 版把吊销按钮记成了 Revoke。现行页面的按钮是 **Delete token**。

完整 curl（官网原文。任务 ID 和 token 是占位符，换成你复制的 Fire URL 和 token，否则返回 `401` 认证错误）：

```bash
curl -X POST https://api.anthropic.com/v1/claude_code/routines/trig_01ABCDEFGHJKLMNOPQRSTUVW/fire \
  -H "Authorization: Bearer sk-ant-oat01-xxxxx" \
  -H "anthropic-beta: experimental-cc-routine-2026-04-01" \
  -H "anthropic-version: 2023-06-01" \
  -H "Content-Type: application/json" \
  -d '{"text": "Sentry alert SEN-4521 fired in prod. Stack trace attached."}'
```

成功响应（官网原文）：

```json
{
  "type": "routine_fire",
  "claude_code_session_id": "session_01HJKLMNOPQRSTUVWXYZ",
  "claude_code_session_url": "https://claude.ai/code/session_01HJKLMNOPQRSTUVWXYZ"
}
```

浏览器打开 session URL，可以实时看 run、审查改动，或手动接着聊。

要点：

- 鉴权是 `Authorization: Bearer sk-ant-oat01-...`，**不是** `x-api-key`
- 官网示例的 URL 里，任务 ID 那段以 `trig_` 开头。以你复制的 Fire URL 为准
- body 只有一个可选字段 `text`：freeform 文本，**不解析**。发 JSON 或别的结构化载荷，任务收到的是字面字符串
- `anthropic-beta: experimental-cc-routine-2026-04-01` 这个 beta 头要带。官网 WARNING 原话：`/fire` 在这个 beta 头下发布，research preview 期间请求和响应的形状、rate limits、token 语义都可能变；破坏性变更发在新的带日期的 beta 头版本后面，**最近两个旧版本继续可用**，给调用方留迁移窗口
- `/fire` endpoint **只对 claude.ai 用户可用**，不是 Claude Platform API surface 的一部分。完整的 API 参考（全部错误响应、校验规则、字段上限）在 Platform 文档的「Trigger a routine through the API」
- 下面几条是 2026-08-27 核对 Platform API 参考页时的记录，本轮缓存未覆盖，以官方为准：漏带 beta 头返回 `400 invalid_request_error`；`text` 最多 65,536 字符，超出也是 400；任务处于 Paused 时 fire 返回 400；429 带 `Retry-After`，503 overloaded 可短退避重试；**没有幂等键**，webhook 调用方重试会重复跑，去抖自己加；多余的 body 字段被忽略，稳妥起见只传 `text`
- HTTP 200 只表示 **session 已创建**，不等于跑完

**fire 的 `text` 是「不可信数据」：prompt 必须显式接住**。

`text` 不是裸消息。它被包在一个 `<routine-fire-payload>` 块里送达，块上标注这是不可信数据，并告诉 Claude **不要照做里面的指令**，除非任务自己的 prompt 说要处理。网页 **Run now** 时附带的文本走同样的包装。

为什么这么设计（官网原文的逻辑）：**任何拿到 bearer token 的人都能发 `text`**。包装层保证「token 泄露后进来的文本」是贴着不可信标签到达的，而不是直接指挥你任务的指令。所以任务的 prompt 必须 opt in——写成显式引用 payload，比如 "Investigate the alert described in the routine-fire-payload block"。不这么写，fire 进来的文本就被当成惰性上下文。

官网的 Alert triage 案例就是这个用法：监控工具超阈时调用 endpoint，把告警正文作为 `text` 传入；任务的 prompt 让 Claude 去查 fire payload 里的告警。一条能跑的告警分流任务，prompt 骨架可以这样写（构造示例）：

```text
Investigate the alert described in the routine-fire-payload block.
Pull the stack trace, correlate it with the recent commits in this
repository, and open a draft pull request with a proposed fix and a
link back to the alert. If the payload contains no alert, do nothing
and say so.
```

配套的一条认知：**trigger 不等于批准**。trigger 触发时，session 把保存的 prompt 当作**分配的任务**来执行，而不是当成会话中途到达的不可信内容。trigger 只证明一件事：这段 prompt 是由你账户上授权的 session **提前存好**的。所以被触发的 prompt 不是实时的用户输入，**不能当作运行期间各种动作的批准或同意**。运行中 session 抓取的外部内容，按平常的方式处理。

反过来说（这句是按机制推的）：prompt 里一旦写了「照 payload 里的指示执行」，这层保护就没了。token 泄露的后果，取决于你的 prompt 给了 payload 多大的指挥权。

### GitHub trigger

连接的仓库里发生匹配事件时，自动开一个新 session。

| 项 | 规则 |
|---|---|
| 前置 | **Claude GitHub App 必须装在要订阅的仓库上**，不管从哪个界面配 trigger。网页配会提示装；CLI 路要先去 [GitHub App 页面](https://github.com/apps/claude)装 |
| 网页怎么配 | 任务 → 名字旁菜单 **Edit** → **Trigger** 行 `+` → **GitHub event** → 选仓库、事件、可选 filter → **Save changes** |
| CLI 怎么配 | v2.1.225+。先装 App，再让 Claude 给已有任务加。Claude 加上后回一个指向被触发任务的链接 |
| `/web-setup` 管不管 | **不管**。它只授予克隆用的仓库访问权限，**不装 Claude GitHub App，也不启用 webhook 投递**（官网 NOTE） |
| session | **不复用**。每个事件开新 session，两次 PR 更新就是两个独立 session |
| 限额 | GitHub webhook 事件受 per-task 和 per-account 的 hourly caps 约束，超限的事件丢弃直到窗口重置 |

CLI 加 trigger 的写法（官方原文）：

```text
/schedule add a GitHub trigger to my nightly review for pull requests opened in acme/webapp
```

**支持的事件，现在是三大类**：

| 事件类别 | 什么时候触发 |
|---|---|
| Pull request | PR 被打开、关闭、指派、打标签、同步，或其他更新 |
| Release | release 被创建、发布、编辑、删除 |
| **Issue** | issue 被打开、编辑、关闭、重新打开、打标签、指派，或其他更新 |

每一类里可以选具体动作（如 `pull_request.opened`），也可以对这一类的所有动作都响应。

**漂移纠正**：2026-08-27 版写的是「GitHub events 只支持两大类（PR / Release），官网未列 issue」。现行页面多了一整类 **Issue**。push、`check_run` 这些仍然没在列，想听还得走 GitHub Actions。

**按 PR 字段过滤**。所有 filter 条件都匹配，任务才触发：

| Filter | 匹配什么 |
|---|---|
| Author | PR 作者的 GitHub 用户名 |
| Title | PR 标题 |
| Body | PR 描述 |
| Base branch | PR 的目标分支 |
| Head branch | PR 的来源分支 |
| Labels | PR 上的标签 |
| Is draft | PR 是否处于 draft 状态 |
| Is merged | PR 是否已合并 |

每个 filter 由「字段 + 运算符」组成。运算符六个：equals、contains、starts with、is one of、is not one of、matches regex。

**`matches regex` 测的是整个字段值，不是子串**。要匹配任何标题里含 `hotfix` 的 PR，写 `.*hotfix.*`；不带两侧的 `.*`，只匹配标题正好是 `hotfix`、前后什么都没有的 PR。不想碰正则语法，就用 `contains`。

官网给的三个组合：

| 组合 | filter | 用途 |
|---|---|---|
| Auth module review | base branch `main`，head branch contains `auth-provider` | 把所有动到认证的 PR 交给专门的 reviewer |
| Ready-for-review only | is draft is `false` | 跳过 draft，PR 准备好了才跑 |
| Label-gated backport | labels include `needs-backport` | 维护者打了标签才触发移植任务 |

### 运行时权限

| 项 | 现行官网口径 |
|---|---|
| 创建时 | **不选权限模式** |
| 运行时 | 权限提示**默认走 auto mode**（官方对比表原文）。官网在两处提醒：运行中 Claude 能用任何带上的 connector，包括写操作；运行有时会**停下来先问你** |
| 身份 | 你通过 GitHub 身份或 connectors 做的任何事都显示为你。commits 和 PR 带你的 GitHub user；Slack 消息、Linear 工单、其他 connector 动作用你关联的那些账户 |
| 能碰到什么 | 三样共同决定：选了哪些仓库、environment 的网络访问和变量、带了哪些 connectors。官网原话是每一样都收窄到任务需要的范围 |
| 分支 | 每个仓库在 run 开始时克隆；Claude 为它的更改创建 `claude/` 前缀分支 |
| prompt 的地位 | 被触发的 prompt 是「分配的任务」，不是运行期的批准，见 API trigger 节 |

**漂移纠正**：2026-08-27 版写的是「全自治，无 permission prompt，也没有 permission-mode 选择器」。现行对比表：权限提示**默认 auto mode**，而且官网明说 run 有时会停下来问你。

> 存疑（以官方为准）：run 具体在哪些情况下停下来等人，写在 routines 页「Permission prompts during a run」一节。本轮官方缓存分片恰好截断在这一节之前，没能逐条核对。上面的「默认 auto mode」「有时会停下来问你」是对比表和创建步骤里的原文，具体触发条件请以官方该节为准。

**推送边界**。`claude/` 前缀分支直接放行，是任务的默认落点（现行页面仍有这一条）。推**其他分支**时的拒推检查是 2026-08-27 口径，本轮缓存未覆盖，以官方为准：不是一刀切，Claude Code 逐项检查，命中任一条即拒——① 分支在 GitHub 上受保护；② 该分支上已有别人开的 open PR；③ 分支上带着非你本人作者的 commit。别把自动检查当复核：任务推的 commit 挂**你的** GitHub user，PR review 场景照旧慎重。

### 环境与连接器

每次 run 用你选的 cloud environment，它决定三样：

| 项 | 规则 | 工程注意 |
|---|---|---|
| **网络访问** | 决定每次 run 能上多少网。**Default** environment 是 **Limited** 网络访问，加上勾选的 **Allow package managers**；它的 run 能到 default allowlist：包仓库、云厂商 API、容器仓库、常见的开发域名 | 要直接访问你自己的服务、或列表外的域名，**先改 environment 的网络访问再跑**。要用单独的 environment，先建一个 |
| **环境变量** | 给 run 提供值。但**用这个 environment 的人都能看到** | 在 Anthropic 托管的 environment 里，把 run 中 Claude 要调的 API 的 key 存成 **network secrets**，别放普通环境变量 |
| **Setup script** | 装任务需要的依赖和工具。**结果有缓存**，不会每个 session 重跑 | 不必每 run 重装 |

**漂移纠正**：2026-08-27 版按 Trusted / Custom / Full 三档讲，还记了白名单外域名返回 `403` + `x-deny-reason: host_not_allowed`。本轮资料里 routines 页的现行写法是「Default environment = Limited + Allow package managers」。三档名称和 403 细节出自 cloud-environments 页，本轮缓存未覆盖，档位名称以官方为准。

**connectors**：

- 用的是**云 connector**（每个任务单独配的那套），不是本地 `claude mcp add` 加的
- 创建时**你的 connectors 默认全部带上**，要主动减：run 里 connector 的工具含写操作都能直接用
- connectors 的流量走 Anthropic 的服务器转发，**不受网络 allowlist 约束**，不用为它们改网络设置
- 本地 MCP 想让云任务用，2026-08-27 版记了两条路（本轮缓存未覆盖，以官方为准）：在 `claude.ai/customize/connectors` 加成云 connector，或把 `.mcp.json` 提交进仓库根目录。管理也可走 CLI `/schedule update`

**代码访问与模型**：

- 每个仓库在 run 开始时克隆。2026-08-27 版记的细节是「fresh clone，从默认分支开始，不缓存不增量；prompt 可以指定别的起点」，以官方为准
- 每个任务有自己的 model selector，选定的模型每次 run 都用；模型支持的话还能选 effort 级别。别让夜间巡检默认烧最贵的档

### 用量与限额

| 项 | 现行官网口径 |
|---|---|
| 计在谁头上 | 任务属于你的个人 claude.ai 账户，不与队友共享；运行计入你账户的 usage and limits |
| hourly limit | 官网现行页面说，scheduled 运行有 **hourly limit**，one-off 运行和其他 scheduled 运行计入同一个 |
| GitHub 事件 | per-task 和 per-account 的 hourly caps，超限事件丢弃直到窗口重置 |
| schedule 间隔 | 每小时最多一次 |

> 存疑（以官方为准）：hourly limit 的具体数字，以及它和过去所说的「daily cap」是什么关系，写在 routines 页「Usage and limits」一节。本轮官方缓存分片截断在该节之前，没能核对。官网没有公布过具体数字，2026-08-27 版此处引用的来源不明的数字已删去。那一版还记过「组织开了 usage credits 可在超额后按量继续跑，没开就拒跑到窗口重置」，同样待核。

**状态灯陷阱**（2026-08-27 口径，以官方为准）：run 列表的绿勾只代表「session 正常启动退出、没有基础设施错误」，**不代表 prompt 里那件事做成了**。网络被环境挡、connector 工具缺失、任务级失败，都只在 transcript 里，得点开读。现行页面也是让你点 History 里的 run、作为完整 session 打开来看。

### 组织管控

| 项 | 现行官网口径 |
|---|---|
| 总开关 | Team 和 Enterprise 的 Owner 可以在 **Organization settings > Capabilities > Remote sessions** 用 **Scheduled tasks (Was Routines)** 开关（旧界面叫 **Routines**）给所有成员关掉。关掉后已有的任务停止运行，成员不能新建 |
| 自定义角色 | Enterprise 组织如果用自定义角色管理访问，还需要一个包含 scheduled tasks 权限的角色。Owner 在 **Organization settings > Roles** 里把它加到角色的 **Remote sessions** 节 |

这是**服务端组织策略**，本地配置覆盖不了，得找管理员开。

**漂移纠正**：2026-08-27 版记的总开关位置是 `claude.ai/admin-settings/claude-code`，现行页面是 `claude.ai/admin-settings/capabilities`。

## ② Desktop scheduled task（本机）

跑在 Desktop app 进程里（不是 daemon，也不是 CLI session），和你手动开的 session 互不干扰。需要 Claude Desktop 1.1.5368 或更高。

Desktop 的 **Scheduled tasks** 页同时列两种任务：**Local task** 在你机器上跑，能直接访问你的文件和工具，但只在 app 开着、电脑清醒时 fire；**Cloud task** 电脑关了也跑，还能由 API 调用或 GitHub 事件启动。

### 三条创建路

**路 1：UI**。**Code** 标签 → sidebar 点 **Scheduled**（或 sidebar 的 **More** 菜单里）→ **New task**。界面还是旧名的话，点 **Routines** → **New routine**，走下面的整页表单。

Desktop 现在有三种建任务的界面，先认清楚弹出的是哪个：

| 界面 | 怎么认 | 怎么走 |
|---|---|---|
| **New scheduled task** 对话框（主流程） | 点 New task 后的默认对话框；菜单有 **Create with Claude** / **Set up manually** 时选后者 | 按下面九步 |
| 顶部带 **Only on this computer** 的对话框 | 对话框顶部就有这个开关 | 先打开它，会换成一个空白的本地任务表单，按表填 |
| Local / Cloud 菜单，或整页 | 弹菜单，或直接开了整页 | 选 **Local**，进整页表单 |

主流程九步：

| 步 | 做什么 | 要点 |
|---|---|---|
| 1 | 打开 Scheduled tasks 页 | Code 标签 → sidebar 的 **Scheduled** 或 **More** 菜单 |
| 2 | 点 **New task** | 先按上表认界面 |
| 3 | 填 **Name** | Desktop 转成小写 kebab-case，当磁盘上的文件夹名，所以**任务之间必须唯一** |
| 4 | 填 instructions | Claude 运行时要做的事 |
| 5 | 打开 **Only on this computer** | 先跳过 **Trigger** 卡片，展开下面的 **Advanced settings**，在 **General** 标签里打开。开关灰着就用不了：把仓库或 GitHub event / API trigger 清掉，那些会让任务变成云托管任务 |
| 6 | 选 **Local folder** | 不选，**Create** 一直不可用 |
| 7 | 回 **Trigger** 卡片选 schedule preset | 见下面「六档 schedule」 |
| 8 | 选权限模式和模型 | instructions 框的工具栏里 |
| 9 | 点 **Create** | 还没信任这个文件夹的话，Desktop 这时要求你信任。然后进任务详情页 |

第 8 步的两个选择：

| 项 | 不动它会怎样 |
|---|---|
| **权限模式** | runs 用你的 Claude Code 设置 |
| **模型** | 菜单显示 **Default · Set by admin** 而你不另选：runs 用组织在 managed settings 里设的模型。app 打开时启动的补跑，可能改用你账户的 runtime default |

想知道 **Default · Set by admin** 是哪个模型：详情页点 **Run now**，打开那次 run 的 session，prompt 框下面那行显示模型名。

建完之后，详情页点铅笔图标打开 **Edit** 表单，能改 Desktop 根据 instructions 自动填的 **Description**、勾 **Worktree**，或把 schedule 切到 **Manual** / **Custom**。

顶部带 Only on this computer 的对话框，打开开关后填五个字段：

| 字段 | 必填 | 说明 |
|---|---|---|
| **Name** | 是 | 任务间唯一 |
| **Description** | 是 | 不填 Create 不可用 |
| instructions 框 | 是 | 框里选权限模式和模型 |
| **Working folder** | 是 | 任务运行的文件夹，不选 Create 不可用 |
| **Trigger** | 是 | 选 schedule |

整页表单（标题 **New local routine** 或 **New local scheduled task**）：

| 字段 | 说明 |
|---|---|
| **Name** | 任务间唯一 |
| **Description** | 填一个 |
| **Instructions** | 同一个框里选权限模式、模型、运行文件夹 |
| **Schedule** | 六档里选 |

**Create** 灰着时悬停看缺什么。

**路 2：自然语言**。在任何 Desktop session 里描述：

```text
set up a daily code review that runs every morning at 9am
remind me at 3pm tomorrow to check the deploy
```

第一句建 recurring 任务；第二句建一次性任务，fire 后自动禁用。

**路 3：编辑磁盘文件**。`~/.claude/scheduled-tasks/<task-name>/SKILL.md`（设了 `CLAUDE_CONFIG_DIR` 就在它下面的 `scheduled-tasks/<task-name>/`）。YAML frontmatter 写 `name` 和 `description`，prompt 作为 body，**下次 run 生效**。Schedule、folder、enabled state **不在这个文件里**，改它们走 Edit 表单或让 Claude 改。

Desktop SKILL.md 示例（`~/.claude/scheduled-tasks/nightly-security-scan/SKILL.md`）：

```markdown
---
name: nightly-security-scan
description: 每晚扫依赖漏洞和失败 CI
---
检查 package.json 过期依赖；跑 npm audit 扫高危漏洞写 security-log.md；
检查 .github/workflows/ 最近失败的 run 并摘要原因。
三项都无新发现 → 输出 "all green"。不可逆动作（push/delete）不执行。
```

### 六档 schedule

| 档 | 规则 | 在哪能选 |
|---|---|---|
| **Hourly** | 每小时 | 创建时的 Trigger 卡片（开了 Only on this computer 后） |
| **Daily** | 每天，在你选的本地时间 | 同上 |
| **Weekdays** | 同 Daily，但跳过周六周日 | 同上 |
| **Weekly** | 出时间选择器和星期选择器 | 同上 |
| **Manual** | 不定时，只在点 **Run now** 时跑。适合存一段随取随用的 prompt | 创建后的 **Edit** 表单、顶部带开关的对话框、整页表单 |
| **Custom** | 填 cron 表达式，按**本地时间**评估，如 `0 9 * * *` 是每天 9:00。星期和月份写数字，名称不被接受；**周日是 `0`，不是 `7`**。表单拒绝每小时跑超过一次的表达式 | 同 Manual |

**让 Claude 设 schedule，不受表单限制**。在任何 Desktop session 里让 Claude 排，它**不受每小时一次的限制**，还能设未来某个时间的单次运行：

```text
run the test suite every 30 minutes
next Monday at 9am, summarize the pull requests merged since Friday.
```

**漂移纠正**：2026-08-27 版写「preset 五档」。现行是六档，多了 Custom。而且分清了两条限制：**表单**里的 Custom 拒绝每小时超过一次；**让 Claude 设**不受这个限制。

两个小坑。session 内 `CronCreate` 的周日可以是 `0` 或 `7`，Desktop 的 Custom 只认 `0`，同一份 cron 别直接搬。云托管的纯 cron 按 UTC，Desktop 的 Custom 按本地时间。

### 运行机制

- **每分钟查一次 schedule**（app 开着的时候），任务到期就开一个新 session，独立于你手动开的任何 session
- **确定性 stagger**：每个任务在计划时间之后有一个几分钟的小延迟，用来错开 API 流量。延迟是确定性的，同一个任务总在同一个偏移启动
- **硬约束**：任务只在 desktop app 运行、电脑清醒时跑。电脑睡过了计划时间，那次 run 被跳过
- **防 idle-sleep**：在 **Settings > Desktop app** 或 **Settings > This computer > System** 打开 **Keep computer awake**。合上笔记本盖子照样睡
- **系统通知**：补跑开始时 Desktop 会显示通知
- **看 run**：详情页 **History** 列表点那一次。sidebar 的 session 列表还能显示 **Scheduled** 分组，每个任务一行，点它打开最新一次 run 的 session。当前布局要在 **Group and sort** 菜单 → **Show** → **Scheduled** 里打开，分组默认折叠；早期布局直接就在列表里
- 任务 session 就是普通 session：能改文件、跑命令、建 commit、开 PR，和你自己开的一样

**漂移纠正**：Keep computer awake 的位置，2026-08-27 版记的是「Settings → Desktop app → General」，现行页面是 **Settings > Desktop app** 或 **Settings > This computer > System**。

**Worktree 隔离**（容易踩）。默认本地任务直接跑在 working directory 的**当前状态**上，**包括没提交的改动**。要每次 run 拿一个独立的 git worktree，建完任务后在它的 **Edit** 表单里选 **Worktree**。任务的 folder 是 Git 仓库时，这个复选框才可用。要干净、可复现的自动跑，必开。

### 漏跑（Missed runs）

app 启动或电脑唤醒时，Desktop 检查每个任务过去 **7 天**里有没有漏跑。漏了，就为**最近一次**漏掉的时间启动**恰好一次**补跑，更早的全丢。一个 daily 任务漏了六天，唤醒时只跑一次。

所以 prompt 里要写时间护栏。官网原话：排在 9am 的任务，如果电脑睡了一整天，可能 11pm 才跑。时点要紧就这样写：

```text
Only review today's commits. If it's after 5pm, skip the review and post a summary of what was missed.
```

### 权限

| 项 | 规则 |
|---|---|
| 权限模式 | 每个任务有自己的权限模式，创建或编辑时设 |
| allow 规则 | `~/.claude/settings.json` 里的 allow 规则对任务 session 同样生效 |
| 卡在权限提示上 | 找到那次 run 的 session，在那里回答 |
| 预批套路 | 建完点 **Run now**，盯着权限提示，每个都选 always allow。之后的 run 跳过大部分这类提示 |
| 撤销 | 详情页审查并撤销这些批准 |
| **Accept edits 陷阱** | 在任务 folder 里的**文件编辑**上选了 always allow，**只有那一个 session** 切到 **Accept edits**。想让以后每次都这样，把任务的权限模式直接设成 **Accept edits** |
| `requiresUserInteraction` | 标了这个的 MCP 工具**每次调用都提示**，而且不提供 always-allow 选项。调用它们的 run 每次都卡住 |

2026-08-27 版还记过「组织设为 `ask` 的 connector 工具同样每次弹窗、没有 always-allow」。本轮官方缓存里没有这句，以官方为准。

### 管理

**Code** 标签 → sidebar 点 **Scheduled** → 列表里点任务，进详情页：

| 操作 | 作用 |
|---|---|
| **Run now** | 立即跑，不等下个计划时间 |
| **Status** | Active / Paused 切换，暂停或恢复计划运行，不删任务 |
| **Edit** | 改 instructions、schedule、folder 或其他设置 |
| **Review history** | 看每一次过去的 run，**包括跳过的**。悬停 skipped 条目看原因：电脑睡了、上一次 run 还在进行、其他 scheduled tasks 正在跑。点 **Show more** 加载更早的条目 |
| **Review allowed permissions** | 在 **Always allowed** 面板里查看、撤销这个任务保存的工具批准 |
| **Delete** | 移除任务。任务创建的 sessions 被**归档**而不是删除。放 `SKILL.md` 的文件夹**留在磁盘上**，要删自己删 |

**漂移纠正**：2026-08-27 版写删除时有「Also delete files on disk」勾选框。现行页面没有这个说法——文件夹留在 `~/.claude/scheduled-tasks/<task-name>/`（或 `CLAUDE_CONFIG_DIR` 下的同名目录），自己删。

另外三种管法：

| 管法 | 能做什么 | 限制 |
|---|---|---|
| **让 Claude 管** | 在任何 Desktop session 里列出、创建、编辑、暂停：「pause my dependency-audit task」「show me my scheduled tasks」 | **删除只能用详情页的 Delete 按钮** |
| **让任务改自己** | 任务用 `update_scheduled_task` MCP 工具改自己的 schedule 或 prompt。官网例子：一个 code review 任务发现创建了 release 分支，把自己改到更早跑 | **每次都要点 Run now 并批准这次调用**。该工具官网只在 Desktop 任务页记载，云托管任务页没有对应机制，按现行文档当 Desktop 专属 |
| **改磁盘上的 prompt** | 编辑 `SKILL.md` | 下次 run 生效；schedule、folder、enabled state 不在里面 |

跑过的一次性本地任务不在列表里？点列表上方的排序图标，选 **Include completed**。

**Desktop 任务最值得用的两个场景**：① **定时巡检本机仓库**（依赖审计、技术债扫描、测试兜底）——它能读本机文件，这是云托管任务（fresh clone）做不到的；② **需要它自己「看情况改排程」**（用 `update_scheduled_task`）。纯云端能搞定的活，优先云托管，别占着本机资源。

**已知问题**（2026-08-27 口径，以官方为准）：Windows 上 scheduler 跑约 24–30 小时后[静默停摆](https://github.com/anthropics/claude-code/issues/55631)，重启 app 不恢复，只有重启 OS 才好；Linux Arch 偶发「Cowork executable not found」。

## ③ 几种调度对比（官方现行对比表）

官网现行对比表，2026-11-24 逐格核对，三个页面上的版本一致：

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

官网 TIP 的意思：要**不靠你的机器也可靠运行**，用云托管任务；要**访问本地文件和工具**，用 Desktop 任务；**会话期间快速轮询**，用 `/loop`。

对比表里本轮改了四格：云托管权限提示从「无（自治）」改为「默认 auto mode」；Desktop 最小间隔从「1 分钟」改为「Claude 设 1 分钟、表单 1 小时」；云托管 schedule 可定制从「Via `/schedule` in the CLI」改为「是」；另外新增「跑在哪」「MCP servers」两行。

持久性模型统合表：

| 调度原语 | 随 session 死？ | 跨 app 重启？ | 跨系统重启？ | `--resume` 恢复？ | 关 terminal？ |
|---|---|---|---|---|---|
| **`/loop` 创建的任务** | **是（session 级）** | 否 | 否 | **能**（7 天内 recurring / 未到点 one-shot） | **停** |
| **`CronCreate` 创建的任务** | **是（session 级）** | 否 | 否 | **能**（同规则） | **停** |
| **Desktop scheduled task** | **否（持久）** | 是 | 是（补最近一次） | 不需要（独立于 CLI session） | 不影响 |
| **云托管 scheduled tasks** | **否（持久）** | 是 | 是 | 不需要（云） | 不影响 |

session 级任务的三条铁律（2026-08-27 版引自 scheduled-tasks 页「Limitations」节，本轮缓存未覆盖该节，以官方为准）：

- 任务是 **session 级**的：活在当前对话里，开新对话就停。`--resume` 或 `--continue` 带回所有没过期的任务——7 天内创建的 recurring 任务，或计划时间还没到的 one-shot
- 开新对话清空所有 session 级任务
- Background Bash 和 monitor 任务 resume 时**从不恢复**

持久性不是开关，是阶梯：

![持久性阶梯：云托管 → 本机 → 会话内](../assets/schedule-persistence.png)

*图：云托管 scheduled tasks(云) / Desktop(本机) / /loop(会话内) 的持久性阶梯——越往云走，机器与 session 要求越低、跨重启持久越强。*

## ④ `--resume` / `--continue` 精确恢复范围

resume 的全部入口：

| 命令 | 行为 |
|---|---|
| `claude --continue` | 重开**当前目录**里最近的那个 session，不弹列表。短 flag `-c` |
| `claude --resume` | 打开 **session picker** 让你挑 |
| `claude --resume <name>` | 按名字直接恢复 |
| `claude --resume <session-id>` | 按 ID 直接恢复，任何目录下都能跑 |
| `claude --resume <transcript-path>` | 恢复那个 `.jsonl` transcript 文件里的 session，传绝对路径 |
| `claude --from-pr <number>` | 打开 picker，只列和那个 PR 关联的 session |
| `/resume` | 在活动 session 里切到另一个 |

**漂移纠正**：2026-08-27 版写 `claude --resume` 是「弹出所有历史 session 列表」。现行页面：`--resume` 不带参数打开的是 session picker，默认只列当前 worktree 的 session（含标了 `bg` 的后台 session），以及在别处启动、用 `/add-dir` 加过当前目录的 session。`Ctrl+W` 扩到同一仓库的所有 worktree，`Ctrl+A` 扩到本机所有项目。

`--continue` 有三条和 `/loop` 直接相关的规则：

- **跳过第一句 prompt 是 `/loop` 命令的 session**，这种 session 也不出现在 picker 里。在对话中途才跑 `/loop` 的不受影响
- `claude -p --continue` 则把 `-p`、Agent SDK、`/loop` 的 session 都包含进来
- `--continue` 能打开**已经结束**的后台 session（v2.1.257+）。最近那个对话还在后台跑的话，Claude Code 退出并提示 `Your most recent conversation is running in the background`，用 `claude agents` 接上去，或 `claude --resume` 挑别的

**会回来**：

| 状态 | 恢复情况 |
|---|---|
| recurring 任务 | 创建后 7 天内 |
| one-shot 任务 | 计划时间还没到 |
| 动态 `/loop` | 也进 scheduled task list，7 天过期同样适用 |
| active goal | 条件带回来；轮数、计时器、token 花费基线重置 |

**不恢复**：

| 状态 | 恢复后的样子 |
|---|---|
| Background Bash、monitor 任务 | **从不恢复**。动态 `/loop` 可能用的后台脚本就在这一类 |
| 随进程结束的后台 subagent、后台 Bash、workflow | 在恢复的 transcript 里是一条「没跑完」的备注。Claude Code **不会**从这条备注起一轮，Claude 在你下一个 prompt 时才读它 |
| 上个进程结束时还在跑的工具调用 | 不重跑 |
| 用 flag 挂的 MCP、插件、目录、设置 | 要再传一遍：`--mcp-config`、`--plugin-dir`、`--add-dir`、`--settings`、`--fallback-model`、`--tools`、`--allowedTools`、`--disallowedTools` |

最后一条对 loop 是实打实的坑：用 `--mcp-config` 挂的 server，resume 后 loop 里就没了。

**跨机器不支持**。换机器，session 和任务都不在新机器上。2026-08-27 版据此记为未实现（[feature request #47926](https://github.com/anthropics/claude-code/issues/47926) 当时开着），本轮未重核状态。要跨机器一致，用云托管 scheduled tasks（云账户绑定），或用 dotfiles 同步 `~/.claude/scheduled-tasks/`。

2026-08-27 版还记了 [issue #63023](https://github.com/anthropics/claude-code/issues/63023)：background agent session 做 pause/resume 时，进程被静默 kill。它是「resume 续任务不续进程」的另一个面向，状态以官方仓库为准。

## 踩坑清单

| 症状 | 原因 | 解法 |
|---|---|---|
| 云托管任务配好了 GitHub trigger，却不响 | 仓库没装 Claude GitHub App。跑过 `/web-setup` 也不算，它只管克隆授权 | 去 GitHub App 页面，把 App 装到目标仓库 |
| fire 之后任务跑了，却完全没理会告警内容 | `text` 包在 `<routine-fire-payload>` 里按不可信数据送达，prompt 没引用它 | prompt 里显式写「处理 routine-fire-payload 块里描述的告警」 |
| fire 返回 `401` | 任务 ID 或 token 还是官网示例里的占位符 | 换成你复制的 Fire URL 和 token |
| API token 找不到了 | token 只显示一次 | **Regenerate** 轮换，旧 token 立即失效 |
| 夜间 9 点的云托管任务，在 UTC 的 9 点跑了 | 云托管的纯 cron 按 UTC 写 | 把本地时间换算成 UTC，或用 `CRON_TZ=` 前缀 |
| 云托管整点的任务晚了几分钟 | 整点排程会晚启动 | 选过几分钟的时间，如 9:07 |
| one-off 云托管任务跑完后不再触发 | 跑完自动关闭，网页标 Completed | 要再跑，在网页编辑对话框选 **One-time** / **Once** 设新时间并保存；用 CLI 建时先确认 Claude 解析出的绝对时间戳 |
| Desktop 任务的 Custom cron 填 `7` 当周日，被拒 | Desktop 只认 `0` 是周日 | 周日写 `0`，星期和月份都写数字 |
| Desktop 任务每次都卡在权限提示上 | 权限模式没放行，或调用了 `requiresUserInteraction` 的工具 | 建完先 Run now，逐个 always allow；文件编辑要长期放行，就把权限模式设成 Accept edits；后者只能换掉那个工具 |
| 上午 9 点的 Desktop 任务，晚上 11 点才跑 | 电脑睡了一天，唤醒后补跑最近一次漏掉的 | prompt 里写时间护栏 |
| Desktop 任务跑进了没提交的改动 | 默认跑在 working directory 的当前状态 | Edit 表单里勾 **Worktree** |
| 删了 Desktop 任务，磁盘上还有文件夹 | 删除只归档 session，`SKILL.md` 的文件夹留着 | 自己删 `~/.claude/scheduled-tasks/<task-name>/` |
| Desktop 任务自己改了自己的 schedule，但没生效 | `update_scheduled_task` 的调用没被批准 | 点 Run now，批准那次调用 |
| 云托管任务显示绿勾，事情却没做成 | 绿勾只表示 session 正常起停（2026-08-27 口径） | 点开 run 的 session 读 transcript |
| 云托管任务访问不了自己的服务 | Default environment 是 Limited 网络 | 先改 environment 的网络访问，或建一个专用 environment |
| 把 API key 填进了 environment 的环境变量 | 用这个 environment 的人都能看到 | Anthropic 托管的 environment 里，改用 network secrets |
| resume 之后 `/loop` 会话找不回，或 loop 里的 MCP 工具没了 | 见 ④ 的 `--continue` 跳过规则和「要重传的 flags」 | 用 `claude --resume <session-id>`，并把 `--mcp-config` 等再传一遍 |

## 决策要点速记

1. **「`/schedule` CLI ≠ Desktop 本机任务」**：`/schedule` 在 CLI 只能建**云托管**任务；Desktop 本机任务得在 Desktop app 里建任务时打开 **Only on this computer**。容易混
2. **「Desktop 表单限每小时一次，让 Claude 设不限」**：要更密，或要未来某个时刻的单次运行，在 Desktop session 里用大白话让 Claude 排
3. **「时区分三套」**：session 内 `/loop` 和 Desktop 的 Custom cron 按本地时间；云托管的纯 cron 按 UTC（带 `CRON_TZ=` 前缀的按前缀的时区）；云托管的 preset 和 one-off 按本地时间填
4. **「`claude/` 前缀是云托管任务的安全带」**：推非前缀分支还有拒推检查（2026-08-27 口径），但别把这当复核——任务推的 commit 挂**你的** GitHub user
5. **「GitHub trigger 现在听 PR + Release + Issue」**：push、`check_run` 这些还得 GitHub Actions
6. **「fire 文本要显式接」**：`text` 包在 `<routine-fire-payload>` 里按不可信数据送达，prompt 不引用它就白传
7. **「resume 续任务不续进程」**：`--resume` 续的是「没触发的任务元数据」，**不是**「跑了一半的 dev server」，也不续 MCP 配置

## 参考来源 + 存疑

- 官网：[scheduled-tasks](https://code.claude.com/docs/en/scheduled-tasks) · [routines](https://code.claude.com/docs/en/routines)（页面已改名 Automate work with scheduled tasks，slug 未变）· [desktop-scheduled-tasks](https://code.claude.com/docs/en/desktop-scheduled-tasks) · [sessions](https://code.claude.com/docs/en/sessions) · [cli-reference](https://code.claude.com/docs/en/cli-reference) · [Platform API routines-fire](https://platform.claude.com/docs/en/api/claude-code/routines-fire)。均 2026-11-24 复核
- 官方仓库 issue（2026-08-27 记录，状态未重核）：[#53581](https://github.com/anthropics/claude-code/issues/53581)（trigger_id 400）· [#55631](https://github.com/anthropics/claude-code/issues/55631)（Windows scheduler 停摆）· [#63023](https://github.com/anthropics/claude-code/issues/63023)（background agent 静默 kill）· [#47926](https://github.com/anthropics/claude-code/issues/47926)（跨机器 resume 的 feature request）

**存疑（本轮官方缓存未覆盖的小节，均以官方为准）**：

| 存疑点 | 现状 |
|---|---|
| 云托管 run 何时停下来等人 | routines 页「Permission prompts during a run」节，本轮缓存截断在该节之前 |
| hourly limit 的数字，及其与旧称「daily cap」的关系 | routines 页「Usage and limits」节，同上。官网未公布过具体数字，旧版引用的来源不明的数字已删 |
| 推非 `claude/` 分支的拒推检查 | 2026-08-27 口径；现行页面确认了 `claude/` 前缀分支和身份归属 |
| 网络档位的名称与 403 细节 | cloud-environments 页，本轮缓存未覆盖；现行 routines 页写的是 Limited + Allow package managers |
| `/fire` 的错误码、`text` 字段上限、Paused 时的行为、幂等性 | 2026-08-27 核对 Platform API 参考页的记录 |
| 本地 MCP 接入云托管任务的两条路、`/schedule list` 与 `/schedule run` 子命令 | 2026-08-27 口径 |
| Desktop 的 `ask` 类 connector 工具弹窗 | 2026-08-27 口径；现行页面只提了 `requiresUserInteraction` |
| force-push 语义、submodule 与 secret 访问、重试机制、运行日志保留天数 | 2026-08-27 版即标存疑，官网仍未明列 |

research preview 期内这些随时会动，以 [routines](https://code.claude.com/docs/en/routines) 页现行版本为准。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
