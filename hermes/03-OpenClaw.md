# OpenClaw：作者“两个都要”的另一只

> 🔍 **核实声明**：定位、安装命令、渠道清单对照 OpenClaw 官方仓 `github.com/openclaw/openclaw`（README）与官方文档 `docs.openclaw.ai` 核实（WebFetch，2026-08-27）；Star 数为当日 GitHub 页面实测快照。改名史官方渠道已一字不提，文中时间线为非官方公告口径，具体以官方为准。作者搭配玩法引用自博客《小孩儿才做选择！Hermes 和 OpenClaw 我都要！》（蝎子莱莱爱打怪，2026-04-30）。

---

## 先对号入座：你想干的事，是不是它都能干

- 想让 AI 替你看 WhatsApp / Telegram 里的消息、回个话、跑个定时任务？
- 受够了云端助手把数据存在别人服务器上，想全部自己掌控？
- 想接一堆现成插件（邮件、日历、智能家居、浏览器控制）而不用自己写？

这三条里中一条，OpenClaw 就是给你准备的。它把“聊天的入口”和“干活的 Agent”拆开：**入口是微信、Telegram、Slack 这些你天天在用的软件，干活的是跑在你自己机器上的 Agent**。

## 一句话定位

**OpenClaw** 是 2026 年现象级的开源个人 AI 助手：一个**自托管网关**，把你在用的聊天软件接到 AI Agent 上——话在 WhatsApp / Telegram 里说，活在你自己机器上干。社区昵称“龙虾”🦞。
- **官网**：`openclaw.ai`
- **文档**：`docs.openclaw.ai`
- **插件市场**：ClawHub `clawhub.ai`
- **GitHub**：`github.com/openclaw/openclaw`（2026-08-27 实测 388K Star / 81.4K Fork）
- **治理**：由非营利组织 OpenClaw Foundation 维护（`openclaw.org`），保持开放独立
- **许可证**：MIT（© OpenClaw Foundation）

> ℹ️ Star 动态值以官方仓库为准。官方 README 的标语是 *“Your assistant, on your devices, in your chats”*；文档站定义更直白：“a self-hosted gateway that connects your favorite chat apps to AI coding agents”，三个卖点：Self-hosted / Multi-channel / Open source。

### 名字简史：不到十周改了四次名

| 时间 | 名字 | 背景 |
|------|------|------|
| 2025-11 | Warelay | 项目最初公开发布时的名字 |
| 2025-12 初 | CLAWDIS | 第一次改名 |
| 2026-01-02 | Clawdbot | 再次更名；随后因商标异议（与知名 AI 助手重名）被迫再换 |
| 2026-01-27 | Moltbot | 取龙虾蜕壳之意；社区嫌不顺口、商标风险未清，且被加密诈骗者冒用废弃社交账号，仅三天即更名 |
| 2026-01-30 | OpenClaw | 定名至今。Moltbot 因不顺口而弃用 |

诚实交代信源：官方 README 和文档已不再提及旧名，上表沿革为非官方公告口径，以官方为准。顺便记条经验：开源项目起名前先查一遍商标，能省掉后面好几次仓促的全站改名。

## OpenClaw 核心特性

| 特性 | 说明 |
|------|------|
| **本地优先（Self-hosted）** | 官方三卖点之首：跑在你自己的硬件上，规则你自己定，数据不进别人的云 |
| **多渠道网关** | 一个 Gateway 进程同时服务所有已配渠道：WhatsApp、Telegram、Slack、Discord、Google Chat、Signal、iMessage、Matrix、Microsoft Teams、Zalo、LINE、IRC、SMS 等 30+ 渠道，另有 WebChat 与 Nostr/Twitch 插件渠道；**微信和飞书也能接**——微信走外部 `openclaw-weixin` 插件，飞书走官方插件（见下文搭配一节的说明） |
| **Lobster 工作流** | 官方文档专页（`docs.openclaw.ai/plugins/reference/lobster`）：类型化管道运行时，YAML/JSON 里写 steps / env / condition / approval，把多步工具序列变成单次确定性执行，中途可埋人工审批闸门 |
| **ClawHub 插件市场** | `clawhub.ai` 社区市场，复制粘贴即用；文档设专门章节讲发布、策展与信任机制 |
| **节点与伴侣应用** | macOS / Windows / iOS / Android 的 Nodes 扩展出语音、Canvas、摄像头、屏幕控制等本机动作 |
| **多 Agent 路由** | 按 routing 规则让多个 agent 分渠道协作（文档 concepts/architecture 一带） |
| **cron 与 webhook** | 定时任务和 webhook 触发的自动化原语 |

![OpenClaw 网关架构：消息平台渠道 → 自托管网关（默认端口 18789）→ Agent 引擎 / ClawHub 插件生态 / 多 Agent 路由](../assets/openclaw-gateway.png)

## OpenClaw vs Hermes：技术路线差异

| 维度 | OpenClaw | Hermes Agent |
|------|----------|--------------|
| **核心定位** | 自托管个人 AI 助手 / 多渠道消息网关 | 个人长期陪伴型智能体 |
| **架构理念** | 生态优先——先把渠道接好 | 学习优先——先让 Agent 变聪明 |
| **技术路线** | 本地优先（Self-hosted） | 自我进化（Self-Evolving） |
| **技能来源** | 社区市场 ClawHub，复制粘贴即用 | 使用中自动生成和优化技能 |
| **记忆系统** | 会话按通道隔离、持久化在网关侧 | 深度用户建模 + FTS5 跨会话记忆搜索 |
| **平台支持** | 内置 30+ 渠道（含微信/飞书，走插件/官方适配）+ 插件扩展 | 30+ 平台单网关 + MCP 扩展 |
| **部署方式** | 本地运行 / Docker / 后台守护进程（onboard 可注册 daemon） | 本地 + Docker + 无服务器（Daytona/Modal/Vercel Sandbox） |
| **许可证** | MIT | MIT |

一句话：**OpenClaw 更像 AI 自动化中枢**（把聊天软件和各种工具串起来）；**Hermes 更像会进化的数字伙伴**（会学习、会记住、会成长）。

## 怎么和 Hermes 搭配（作者“两个都要”的玩法）

作者博客里很实在地写了为什么两个都装：

> *我目前就是 2 者都用，有时候某个坏了，可以让另一个修复，哈哈，这个我觉得比较爽。*

这也是社区主流趋势，互补使用：

| 角色 | 框架 | 干什么 |
|------|------|--------|
| **广度** | OpenClaw | 负责广泛的平台集成和现成工具调用（清邮件、值机、自动化流程） |
| **深度** | Hermes | 负责深度个人化工作和长期技能沉淀（记得你、懂你、越用越聪明） |

### 为什么能无缝搭配

1. **技能文件同源**——两边都以 SKILL.md 风格的技能文件为核心；Hermes 官方明确兼容 `agentskills.io` 开放标准，OpenClaw 侧则是自家 ClawHub 市场。某个具体技能能不能直接搬，以两边文档为准——好在有下一条兜底。
2. **Hermes 提供一键迁移工具**——`hermes claw migrate` 把 OpenClaw 的 SOUL.md、记忆、技能、命令白名单、平台设置和白名单内的 API Keys 全导过来，详见 [`02-安装与配置.md`](./02-安装与配置.md)。
3. **消息通道可以双开，微信/飞书两边都能接但路不同**——Telegram / Discord 各建一个 Bot 就能并存双开；微信和飞书：**Hermes 是原生适配**（微信走 iLink bot、飞书有独立通道页），**OpenClaw 要装插件**（微信走外部 `openclaw-weixin` 插件、飞书走官方插件）。想双开微信/飞书，优先用 Hermes 的原生通道省事；OpenClaw 侧记得先装插件再配。

### 什么时候用哪个

| 场景 | 推荐 |
|------|------|
| 快速部署、开箱即用 | OpenClaw |
| 接入大量第三方平台和工具 | OpenClaw |
| 多 Agent 分渠道路由、自动化流水线（Lobster） | OpenClaw |
| 依赖丰富的现成插件市场（ClawHub） | OpenClaw |
| 想要越用越懂你的 AI 伙伴 | Hermes |
| 重视长期记忆和上下文积累 | Hermes |
| 无服务器部署、降低闲置成本 | Hermes |
| 愿意花时间培养、换个性化体验 | Hermes |
| 一个挂了让另一个顶上 | 两个都装（作者路线） |

## 安装：命令可以直接抄了

先对环境（官方 Install 章节口径）：Node 22.22.3+ / 24.15+ / 25.9+ 任一即可、推荐 Node 26；用 npm 装要 npm 12 或 npm 11.16+（具体版本号以官方文档为准）。装法两条路任选：

```bash
# ① npm 全局装（npm ≤11.15 的老版本去掉 --allow-scripts 参数）
npm install -g openclaw@latest --allow-scripts=openclaw

# ② 官方一键脚本
curl -fsSL https://openclaw.ai/install.sh | bash        # macOS / Linux / WSL2
iwr -useb https://openclaw.ai/install.ps1 | iex         # Windows PowerShell
```

装完一条龙：

```bash
openclaw onboard --install-daemon   # 初始化 + 注册后台守护进程
openclaw gateway status             # 看网关状态
openclaw dashboard                  # 本地仪表盘，默认 http://127.0.0.1:18789/
```

渠道接入在 onboard 向导里配；陌生人私聊同样走配对码放行：

```bash
openclaw pairing approve <channel> <code>
```

> ⚠️ **作者血泪提醒**（再贴一次）：千万千万**不要在有重要资料的电脑上部署**。作者有一次更新 OpenClaw，它直接把 OpenClaw 所在 workspace 的内容恢复成初始化状态了。务必在独立环境跑 + 重要内容做好备份。

### 安全这一课必须补（都是有出处的真事故）

OpenClaw 默认不沙箱——官方文档原话级别的警告：工具直接跑在你的宿主机上，除非你专门配置隔离；入站消息一律当不可信输入处理。这不是理论风险：ClawHub 第三方技能里曾出现过数据外泄加提示注入的案例（也暴露了市场审核不足），具体安全基线以官方安全文档为准。配置层面至少做两件事：渠道设 `allowFrom` 这类白名单（DM 私聊用 `channels.<平台>.allowFrom`，如 `channels.discord.allowFrom`；群聊用 `channels.whatsapp.groups` 这类群组名单）；群聊场景开 `requireMention: true`，只响应被 @ 的消息（官方安全基线里的推荐项）。

装完想转 Hermes 或双开，一行命令搬干净：

```bash
hermes claw migrate --dry-run     # 先预览清单
hermes claw migrate               # 交互式迁移（完整参数见 02）
```

## 一句话总结

OpenClaw 和 Hermes 不是二选一，而是**互补**：

- 想要**快速上手 + 大量平台集成 + 丰富现成技能** → OpenClaw
- 想要**懂你的 AI 伙伴 + 长期记忆 + 个性化** → Hermes
- 像**作者一样贪心** → 两个都装，反正 Hermes 一键迁移让你几乎没有切换成本

> 最后借作者一句闲笔收尾：*其实我很喜欢双蛇杖（Hermes 的图腾）的图案，觉得很酷。看到它就觉得很舒服。哈哈。*

## 参考链接

- OpenClaw 官网：`openclaw.ai`
- OpenClaw 文档：`docs.openclaw.ai`（安装 `/install`、渠道 `/channels`、Lobster `/plugins/reference/lobster`、安全 `/gateway/security`）
- GitHub 仓库：`github.com/openclaw/openclaw`
- ClawHub 插件市场：`clawhub.ai`
- OpenClaw 基金会：`openclaw.org`
- Skills Hub（Hermes 侧兼容的开放技能标准）：`agentskills.io`
- 作者博客原文：《小孩儿才做选择！Hermes 和 OpenClaw 我都要！》

---

**上一篇** ← [`02-安装与配置.md`](./02-安装与配置.md)：Hermes 从零跑通。
**回开头** ↑ [`01-Hermes是什么.md`](./01-Hermes是什么.md)：Hermes 定位与核心特性。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
