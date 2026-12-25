# OpenClaw：作者“两个都要”的另一只

> 🔍 **核实声明**：
> - **2026-08-27 首核**：定位、安装命令、渠道清单对照 OpenClaw 官方仓 `github.com/openclaw/openclaw`（README）与官方文档 `docs.openclaw.ai` 核实（WebFetch）；Star 数为当日 GitHub 页面实测快照。改名史官方渠道已一字不提，文中时间线为非官方公告口径，具体以官方为准。
> - **2026-11-24 复核**：对照官方仓库 README（main 分支）与官方文档站索引 `docs.openclaw.ai/llms.txt` 重核。Node / npm 版本要求、onboard 流程、渠道数量的表述都变了，按新口径改；Star 数不再写具体值；ClawHub 的安全事故、Lobster 工作流、`allowFrom` / `requireMention` 的具体键名这些本轮索引没覆盖到的，保留旧稿并标注，以官方为准。
> - 作者搭配玩法引用自博客《小孩儿才做选择！Hermes 和 OpenClaw 我都要！》（蝎子莱莱爱打怪，2026-04-30）。

---

## 先对号入座：你想干的事，是不是它都能干

- 想让 AI 替你看 WhatsApp / Telegram 里的消息、回个话、跑个定时任务？
- 受够了云端助手把数据存在别人服务器上，想全部自己掌控？
- 想接一堆现成插件（邮件、日历、智能家居、浏览器控制）而不用自己写？

这三条里中一条，OpenClaw 就是给你准备的。它把「聊天的入口」和「干活的 Agent」拆开：**入口是微信、Telegram、Slack 这些你天天在用的软件，干活的是跑在你自己机器上的 Agent**。

## 一句话定位

**OpenClaw** 是开源的个人 AI 助手：一个**自托管网关**（Self-hosted gateway），把你在用的聊天软件接到 AI Agent 上——话在 WhatsApp / Telegram 里说，活在你自己机器上干。官方文档站的定义是「a self-hosted gateway that connects … to AI coding agents. Run one Gateway process on your own machine and message your AI assistant from anywhere」。社区昵称「龙虾」🦞。

- **官网**：`openclaw.ai`
- **文档**：`docs.openclaw.ai`
- **插件市场**：ClawHub `clawhub.ai`
- **GitHub**：`github.com/openclaw/openclaw`（Star / Fork 是动态值，本文不写具体数字，以仓库页面为准）
- **治理**：由独立的非营利组织 OpenClaw Foundation 维护（`openclaw.org`），没有付费档、没有托管服务、没有代币
- **许可证**：MIT

官方 README 的标语是 *“Your assistant, on your devices, in your chats”*。README 对「你的」给了三层解释：

- 状态、记忆、凭据都留在你的硬件上。
- 模型和 Agent 运行框架（Claude、Codex、本地模型）都是插件，换模型不用动别的。
- 你的 prompt 只发往你配置的模型 Provider 和聊天平台，外加你自己开启的诊断导出；OpenClaw 自己默认只回连做每日版本检查，匿名功能统计是可选项。

治理上还有一句值得记：基金会雇佣核心团队、签署发布；捐助方不拥有、也不指挥项目。

## 名字简史：不到十周改了四次名

| 时间 | 名字 | 背景 |
|------|------|------|
| 2025-11 | Warelay | 项目最初公开发布时的名字 |
| 2025-12 初 | CLAWDIS | 第一次改名 |
| 2026-01-02 | Clawdbot | 再次更名；随后因商标异议被迫再换 |
| 2026-01-27 | Moltbot | 取龙虾蜕壳之意；社区嫌不顺口、商标风险未清 |
| 2026-01-30 | OpenClaw | 定名至今 |

诚实交代信源：官方 README 和文档已不再提旧名，上表沿革为非官方口径，以官方为准。对读者只有一个实际影响：**搜旧名会搜到过期教程，甚至被冒用的账号**。认准官方域名 `openclaw.ai`、`docs.openclaw.ai`、`openclaw.org`。顺便记条经验：开源项目起名前先查一遍商标，能省掉后面好几次仓促的全站改名。

## 它由哪几块拼起来

官方 README 的「How it fits together」把 OpenClaw 拆成六块：

| 部件 | 干什么 |
|---|---|
| Gateway | 本地控制面，管会话、工具、事件和渠道连接 |
| Control UI、CLI、TUI | 三个前端，都连到 Gateway |
| Channels | 把助手带到 WhatsApp、Telegram、Slack、Discord、Google Chat、Signal、iMessage 等消息服务 |
| 伴侣应用与节点（Nodes） | 在支持的平台上补语音、Canvas、摄像头、屏幕和设备本地动作；macOS、iOS、Android、Windows、Linux 都有原生应用 |
| 模型 Provider | 云端和本地模型都能用 |
| 工具、技能、插件 | 扩展助手能做的事 |

一个 Gateway 两种用法：笔记本上是个人 claw，配置一改就是多人共享的 multiplayer claw——官方强调「配置是唯一的区别」。架构主张一句话：**可信的网关、不可信的执行、由代码强制的策略**（官方 Why OpenClaw 页）。

把它和上面的定义连起来读，一条消息的路径就清楚了：渠道 → Gateway → 按渠道路由选中某个 agent 和会话 → agent 跑工具（主会话默认在宿主机，除非配了沙箱）→ 回复原渠道。官方文档把「选哪个 agent、哪个会话、回复怎么路由回去」单独写了一页。

![OpenClaw 网关架构：消息平台渠道 → 自托管网关（默认端口 18789）→ Agent 引擎 / ClawHub 插件生态 / 多 Agent 路由](../assets/openclaw-gateway.png)

## OpenClaw 核心特性

| 特性 | 说明 |
|------|------|
| **本地优先（Self-hosted）** | 跑在你自己的硬件上，规则你自己定，状态、记忆、凭据不进别人的云 |
| **多渠道网关** | 一个 Gateway 进程同时服务所有已配渠道；README 口径是 Discord、iMessage、Slack、Teams、Telegram、WhatsApp 加 20 余个，清单见下一节 |
| **ClawHub 插件市场** | 公共市场，管发现、安装、发布和安全，配一个 `clawhub` CLI；官方立场是「新能力通常应该做成插件，通过 ClawHub 分享」 |
| **节点与伴侣应用** | 原生应用覆盖 macOS / Windows / iOS / Android / Linux，Nodes 扩展出语音、Canvas、摄像头、屏幕控制等本机动作 |
| **模型与运行框架可换** | Claude、Codex、本地模型都是插件 |
| **Automations** | 定时任务、webhook、Gmail PubSub 触发，由 Gateway 调度器跑；另有 hooks 与 standing orders |
| **个人与多人共用** | 同一个 Gateway，配置不同就是个人或共享 |

> 旧稿里的「Lobster 工作流」专页（类型化管道运行时，YAML / JSON 里写 steps / env / condition / approval）本轮索引缓存没覆盖到 plugins 段，以官方文档为准；它属于进阶内容，放到 [`11-OpenClaw进阶.md`](./11-OpenClaw进阶.md) 讲。

## 渠道清单：入门先认这几类

官方 Channels 页是总入口。下面按「你要接的东西」分组，只列官方文档索引里有专页的（2026-11-24）：

| 组 | 渠道 | 备注 |
|---|---|---|
| 主流 IM | WhatsApp、Telegram、Discord、Slack、Microsoft Teams、Signal、iMessage、Matrix、Mattermost、Google Chat | iMessage 走官方插件 imsg（JSON-RPC over stdio） |
| 国内 | 飞书、微信、企业微信、QQ bot、腾讯元宝 | 微信是外部插件 `openclaw-weixin`；企业微信是外部 WeCom 插件；飞书有 setup 向导和逐键的配置参考 |
| 其他聊天 | IRC、LINE、Nostr、SMS、Synology Chat、Twitch、X / Twitter、Nextcloud Talk、Tlon | IRC、LINE 也是插件；SMS 走 Twilio |
| Zalo 三种 | Zalo、Zalo ClawBot、Zalo personal | ClawBot 是外部插件 |
| 小众 / 新增 | Buzz、ClickClack | 官方文档索引里有专页 |
| 面向 Agent | A2A、Raft、Reef | A2A 走 A2A 1.0 JSON-RPC 协议接外部 Agent；Raft 是外部 Agent 的唤醒桥；Reef 是不同人的 OpenClaw Agent 之间的端到端加密消息 |

三点纠正和提醒：

- 旧稿写的「30+ 渠道」改掉了。README 现在的说法是 6 个点名渠道加 20 余个，具体数量以官方 Channels 页为准。
- 旧稿里的「WebChat」在本轮索引里没有对应页；README 里对应的是 **Control UI**（`openclaw dashboard` 打开的那个），Telegram 上还能用 `/controlui` 把它当 Mini App 打开。
- **BlueBubbles 已移除**。iMessage 的新装和迁移都走官方 iMessage 插件（imsg），官方另有一页专门讲怎么把旧的 BlueBubbles 配置翻译过去。

## OpenClaw vs Hermes：技术路线差异

| 维度 | OpenClaw | Hermes Agent |
|------|----------|--------------|
| **核心定位** | 自托管个人 AI 助手 / 多渠道消息网关 | 带持久记忆与技能沉淀的个人 Agent |
| **架构理念** | 生态优先——先把渠道接好 | 学习优先——先让 Agent 变聪明 |
| **技术路线** | 本地优先（Self-hosted） | 自我进化（Self-Evolving） |
| **技能来源** | 社区市场 ClawHub | 使用中由 Agent 创建，兼容 `agentskills.io` 标准 |
| **记忆系统** | 按渠道路由到对应 agent 与会话 | 内置 `MEMORY.md` / `USER.md` + SQLite FTS5 会话检索，可外挂记忆 Provider |
| **平台支持** | 6 个点名渠道加 20 余个，含微信、飞书（微信走外部插件）+ 插件扩展 | 官方文档点名的 17 个消息平台，单网关 + MCP 扩展 |
| **部署方式** | 本地运行 / Docker / 后台守护进程（`openclaw onboard --install-daemon`） | 本地 + Docker + 远程或无服务器终端后端（SSH / Modal / Daytona / Singularity） |
| **许可证** | MIT | MIT |

一句话：**OpenClaw 更像 AI 自动化中枢**（把聊天软件和各种工具串起来）；**Hermes 更像会进化的数字伙伴**（会学习、会记住、会成长）。Hermes 那一侧的细节见 [`01-Hermes是什么.md`](./01-Hermes是什么.md)。

## 怎么和 Hermes 搭配（作者「两个都要」的玩法）

作者博客里很实在地写了为什么两个都装：

> *我目前就是 2 者都用，有时候某个坏了，可以让另一个修复，哈哈，这个我觉得比较爽。*

这也是社区主流趋势，互补使用：

| 角色 | 框架 | 干什么 |
|------|------|--------|
| **广度** | OpenClaw | 负责广泛的平台集成和现成工具调用（清邮件、值机、自动化流程） |
| **深度** | Hermes | 负责深度个人化工作和长期技能沉淀（记得你、懂你、越用越聪明） |

### 为什么能无缝搭配

1. **Hermes 会主动接住你的旧配置**——全新安装跑 `hermes setup`，发现机器上有 OpenClaw 就先提议导入；手动迁移的命令与参数见 [`02-安装与配置.md`](./02-安装与配置.md)。
2. **技能文件同源**——两边都以 SKILL.md 风格的技能文件为核心；Hermes 官方明确兼容 `agentskills.io` 开放标准，OpenClaw 侧是 ClawHub（有自己的技能格式规范）。某个具体技能能不能直接搬，以两边文档为准——好在有上一条兜底。
3. **消息通道可以双开，微信 / 飞书两边都能接但路不同**——Telegram / Discord 各建一个 Bot 就能并存；微信和飞书在 OpenClaw 侧，微信是外部插件、飞书有官方专页和 setup 向导，在 Hermes 侧都是原生通道。想双开微信 / 飞书，优先用 Hermes 的原生通道省事；OpenClaw 侧记得先装插件再配。

### 什么时候用哪个

| 场景 | 推荐 |
|------|------|
| 快速部署、开箱即用 | OpenClaw |
| 接入大量第三方平台和工具 | OpenClaw |
| 多 Agent 分渠道路由、自动化流水线 | OpenClaw |
| 依赖丰富的现成插件市场（ClawHub） | OpenClaw |
| 想要越用越懂你的 AI 伙伴 | Hermes |
| 重视长期记忆和上下文积累 | Hermes |
| 把终端执行隔离到容器或远程 | Hermes |
| 愿意花时间培养、换个性化体验 | Hermes |
| 一个挂了让另一个顶上 | 两个都装（作者路线） |

## 安装与第一次跑通

先对环境。官方安装器支持 macOS、Linux、Windows，**需要时会自动准备受支持的 Node.js 运行时**。自己管 Node 的才需要看版本号：

| 你用哪种 | 要求 |
|---|---|
| 官方一键脚本 | 不用管 Node，脚本代装 |
| npm 包（自己管 Node） | 24.x 上要 Node 24.16.0+，26.x 上要 26.1.0+；出于安全强烈建议 24.22.1+ / 26.12.1+ |
| npm 版本 | 带 `--allow-scripts=openclaw` 的命令给 npm 12 或 npm 11.16+；npm 11.15 及更早去掉这个参数 |

旧稿写的「Node 22.22.3+ / 24.15+ / 25.9+ 任一、推荐 Node 26」已经过期，别照旧文装。

```bash
# ① 官方一键脚本
curl -fsSL https://openclaw.ai/install.sh | bash        # macOS / Linux / WSL2
```

```powershell
# Windows PowerShell
iwr -useb https://openclaw.ai/install.ps1 | iex
```

```bash
# ② 自己管 Node：npm 全局装
npm install -g openclaw@latest --allow-scripts=openclaw
```

装完一条龙：

```bash
openclaw onboard --install-daemon   # 初始化 + 注册后台守护进程
openclaw gateway status             # 看网关状态
openclaw dashboard                  # 打开 Control UI，在里面发一条消息确认助手能回
```

onboarding 做三件事：验证模型可用、创建 workspace、配置 Gateway。注意两种安装方式在这里分岔：**官方脚本装完会自动进入 onboarding**，用 npm、pnpm 或 Bun 直接装包的要自己跑上面第一条。上一轮记录的 Control UI 默认地址是 `http://127.0.0.1:18789/`，本轮 README 没复述端口，以官方为准。

渠道接入在 onboard 向导里配；支持私聊的渠道，陌生发送者默认走配对，由你在终端放行：

```bash
openclaw pairing approve <channel> <code>
```

生命周期脚本的约定、Docker、Nix 等其他部署路径，见官方安装指南。想在源码上折腾的注意：仓库是 pnpm workspace，根目录裸跑 `npm install` 不受支持。

> ⚠️ **作者血泪提醒**（再贴一次）：千万千万**不要在有重要资料的电脑上部署**。作者有一次更新 OpenClaw，它直接把 OpenClaw 所在 workspace 的内容恢复成初始化状态了。务必在独立环境跑 + 重要内容做好备份。

## ClawHub 入门

ClawHub 是 OpenClaw 的公共市场，官方文档给它开了完整的一章。入门记住四件事：

| 你要做什么 | 去哪 | 要点 |
|---|---|---|
| 找、装、更新、发布 | `/clawhub/quickstart`、`/clawhub/cli` | 用 `clawhub` CLI；具体子命令以官方 CLI 参考为准 |
| 弄懂它怎么运转 | `/clawhub/how-it-works` | 上架物、版本、安装、发布、扫描、更新 |
| 装之前判断能不能信 | `/clawhub/security-audits`、`/clawhub/moderation` | 先看安全审计结果；平台有举报、审核暂扣、隐藏下架、封号机制 |
| 关心隐私 | `/clawhub/telemetry` | `clawhub` CLI 会收集安装遥测，这页讲怎么退出 |

另外三组页用到再查：技能格式（目录结构、必需文件、附属产物、限制）在 `/clawhub/skill-format`；发布规则在 `/clawhub/publishing` 和 `/clawhub/acceptable-usage`；登录、API token、token 存储与吊销在 `/clawhub/auth`。

读官方文档有个省事的技巧：任何文档页 URL 后面加 `.md`，拿到的就是干净的 Markdown（或者请求头带 `Accept: text/markdown`）；全站目录在 `https://docs.openclaw.ai/sitemap.xml`。

## 安全这一课必须补

OpenClaw 的默认姿态，README 写得很直白，两句：

1. **把入站消息当不可信输入。** 支持私聊的渠道，默认对陌生发送者走配对。
2. **主会话的工具跑在宿主机上，除非你配了沙箱。**

接其他用户、或把 Gateway 暴露到远程之前，官方要求先读三份：安全指南 `/gateway/security`、暴露处置手册 `/gateway/security/exposure-runbook`、沙箱指南 `/gateway/sandboxing`。

官方文档索引里和入门相关的访问控制页有这些：

| 页 | 管什么 |
|---|---|
| `/channels/pairing` | 谁可以私聊你、哪些节点可以加入 |
| `/channels/access-groups` | 可复用的发送者白名单 |
| 各渠道的 access control 页 | DM 策略、白名单、mention gating（只响应被 @ 的消息）、命令授权、动作闸门 |
| `/channels/groups` | 跨渠道的群聊行为 |
| `/channels/bot-loop-protection` | 机器人互相触发的循环保护，有默认值和渠道级覆盖 |

旧稿记录的具体键名（2026-08-27 核实；本轮索引只确认了 `channels.feishu` 这种「`channels.<平台>.`」前缀，键名以各渠道的 access control / configuration reference 页为准）：私聊白名单 `channels.<平台>.allowFrom`，如 `channels.discord.allowFrom`；群聊名单如 `channels.whatsapp.groups`；群聊开 `requireMention: true`。原则不变：**至少做两件事——渠道设白名单，群聊开 mention gating。**

旧稿还提过 ClawHub 第三方技能出过数据外泄加提示注入的事故。这一条本轮官方资料里找不到依据，不再作为事实陈述；换成可操作的：装任何技能或插件之前，先看它的安全审计结果。

最后是遥测，官方口径比传言克制：默认只做每日版本检查，匿名功能统计要你自己选加入。两样都不想要，一行配置关掉（字段名照官方 README）：

```yaml
update:
  checkOnStart: false   # 同时关掉启动时的版本检查和匿名功能统计
```

OpenClaw 具体会发什么，见 `/gateway/telemetry`。

装完想转 Hermes 或双开，照 [`02-安装与配置.md`](./02-安装与配置.md) 的迁移一节来；旧稿记录的预览命令是 `hermes claw migrate --dry-run`。

## 命令速查

| 命令 | 说明 |
|---|---|
| `curl -fsSL https://openclaw.ai/install.sh \| bash` | macOS / Linux / WSL2 一键安装 |
| `iwr -useb https://openclaw.ai/install.ps1 \| iex` | Windows PowerShell 一键安装 |
| `npm install -g openclaw@latest --allow-scripts=openclaw` | 自己管 Node 时用 npm 装 |
| `openclaw onboard --install-daemon` | onboarding：验证模型、建 workspace、配 Gateway，并注册后台守护进程 |
| `openclaw gateway status` | 看网关状态 |
| `openclaw dashboard` | 打开 Control UI |
| `openclaw pairing approve <channel> <code>` | 批准配对请求 |
| `/controlui` | 在 Telegram 里把 Control UI 当 Mini App 打开 |
| `git clone` → `pnpm install` → `pnpm build` → `pnpm ui:build` | 从源码构建（pnpm workspace） |

更多的看官方 CLI 参考 `/cli` 和聊天命令 `/tools/slash-commands`。

## 踩坑：症状 → 原因 → 解法

| 症状 | 原因 | 解法 |
|---|---|---|
| 用 npm 装完，安装脚本没执行 | npm 版本太老，不认 `--allow-scripts=openclaw` | npm 11.15 及更早去掉这个参数；或升级到 npm 12 / 11.16+ |
| 装是装上了，运行时报 Node 版本不满足 | 24.x 上要 24.16.0+，26.x 上要 26.1.0+ | 用官方安装脚本，它按需准备受支持的 Node 运行时；安全起见用 24.22.1+ / 26.12.1+ |
| 包安装了，却没进设置向导 | 用 npm、pnpm 或 Bun 直接装的包不会自动进 onboarding，只有官方脚本会 | 手动跑 `openclaw onboard --install-daemon` |
| 陌生人私聊没反应 | 支持 DM 的渠道默认对陌生发送者走配对 | `openclaw pairing approve <channel> <code>` 放行 |
| Agent 的工具直接动了宿主机的文件 | 主会话的工具默认跑在宿主机 | 读 `/gateway/sandboxing` 配沙箱；对外暴露前读安全指南和暴露处置手册 |
| 照旧教程装了 BlueBubbles 接 iMessage | BlueBubbles 支持已移除 | 新装和迁移都走官方 iMessage 插件（imsg），官方有从 BlueBubbles 迁移的对照页 |
| 飞书机器人静默、收不到消息 | 各渠道的失败特征不同 | 先看 `/channels/troubleshooting` 的按渠道排障表，再看飞书自己的 troubleshooting（覆盖静默机器人、事件缺失、扫码失败、App Secret 泄露） |
| 在仓库根目录 `npm install` 失败 | 仓库是 pnpm workspace，根目录不支持裸 `npm install` | `pnpm install` |
| 官方文档站翻得慢 | — | 页面 URL 加 `.md` 直接取 Markdown；全站目录看 sitemap |

## 进阶去哪

本文只管「入门 + 和 Hermes 搭配」。再往下走的主题，统一放在 [`11-OpenClaw进阶.md`](./11-OpenClaw进阶.md)：多 Agent 路由、工作流、hooks 与 standing orders、各渠道的深度配置与排障、节点与伴侣应用。官方文档索引里对应的入口页：

| 主题 | 入口页 |
|---|---|
| 架构主张 | `/start/why-openclaw`、`/concepts/architecture` |
| 多 Agent 与渠道路由 | `/channels/channel-routing` |
| 定时任务与触发器 | `/automation`、`/automation/cron-jobs` |
| 配置总表 | `/gateway/configuration` |
| 模型与 Provider | `/concepts/models`、`/concepts/model-providers` |
| 更新与发布渠道 | `/install/updating`、`/install/development-channels` |

## 一句话总结

OpenClaw 和 Hermes 不是二选一，而是**互补**：

- 想要**快速上手 + 大量平台集成 + 丰富现成技能** → OpenClaw
- 想要**懂你的 AI 伙伴 + 长期记忆 + 个性化** → Hermes
- 像**作者一样贪心** → 两个都装，反正 Hermes 会主动提议导入旧配置，切换成本很低

> 最后借作者一句闲笔收尾：*其实我很喜欢双蛇杖（Hermes 的图腾）的图案，觉得很酷。看到它就觉得很舒服。哈哈。*

---

**上一篇** ← [`02-安装与配置.md`](./02-安装与配置.md)：Hermes 从零跑通。
**回开头** ↑ [`01-Hermes是什么.md`](./01-Hermes是什么.md)：Hermes 定位与核心特性。

## 参考来源

- OpenClaw 官方仓库 README（main 分支）：`https://github.com/openclaw/openclaw`（2026-11-24 抓取并复核）
- OpenClaw 官方文档索引：`https://docs.openclaw.ai/llms.txt`（2026-11-24 抓取并复核）
- 官网：`https://openclaw.ai`；Getting started：`https://docs.openclaw.ai/start/getting-started`；Why OpenClaw：`https://docs.openclaw.ai/start/why-openclaw`（2026-11-24）
- 安装：`https://docs.openclaw.ai/install`；更新 `https://docs.openclaw.ai/install/updating`；发布渠道 `https://docs.openclaw.ai/install/development-channels`（2026-11-24）
- 渠道：`https://docs.openclaw.ai/channels`；配对 `https://docs.openclaw.ai/channels/pairing`；路由 `https://docs.openclaw.ai/channels/channel-routing`；排障 `https://docs.openclaw.ai/channels/troubleshooting`（2026-11-24）
- ClawHub：`https://docs.openclaw.ai/clawhub`；市场 `https://clawhub.ai`（2026-11-24）
- 安全：`https://docs.openclaw.ai/gateway/security`；暴露处置手册 `https://docs.openclaw.ai/gateway/security/exposure-runbook`；沙箱 `https://docs.openclaw.ai/gateway/sandboxing`（2026-11-24）
- 遥测：`https://docs.openclaw.ai/gateway/telemetry`（2026-11-24）
- CLI 与聊天命令：`https://docs.openclaw.ai/cli`；`https://docs.openclaw.ai/tools/slash-commands`（2026-11-24）
- OpenClaw Foundation：`https://openclaw.org`（2026-11-24，README 所链）
- 开放技能标准（Hermes 侧兼容）：`https://agentskills.io`（2026-11-23）
- 作者搭配玩法：本人博客《小孩儿才做选择！Hermes 和 OpenClaw 我都要！》（2026-04-30；个人经验，非官方口径）

版本以官方为准。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
