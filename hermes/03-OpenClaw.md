# OpenClaw：作者"两个都要"的另一只

> 🔍 **核实声明**：本文定位与对比综合自作者博客《小孩儿才做选择！Hermes 和 OpenClaw 我都要！》（蝎子莱莱爱打怪，2026-04-30）与 OpenClaw 官方信息（`openclaw.ai`、`docs.openclaw.ai`，WebSearch 核实，2026-07-06）。OpenClaw 是与 Hermes 并列的独立开源项目，作者两个都在用、互为备份。本文不引用任何第三方 openclaw 教程资料。

---

## 一句话定位

**OpenClaw** 是 2026 年现象级的开源 AI Agent 框架，由奥地利开发者 **Peter Steinberger** 发起，社区昵称"龙虾"（Lobster 🦞）。官方一句话：*"The AI that actually does things."*（真正会干活的 AI）

它不只是一个聊天机器人，而是会**自主执行动作**——清收件箱、发邮件、管日历、办航班值机——并接入了 WhatsApp、Telegram、Discord、Slack 等 50+ 消息平台。

- **官网**：`openclaw.ai`
- **文档**：`docs.openclaw.ai`
- **技能市场**：ClawHub（5700+ 现成技能）
- **GitHub**：`github.com/openclaw/openclaw`（2026-07-06 GitHub API 实测约 380K+ Star，开源 AI Agent 框架中热度最高之一）
- **许可证**：MIT

> ℹ️ Star 数是动态值，会持续增长；以官方 GitHub 仓库当前数据为准。

## OpenClaw 核心特性

| 特性 | 说明 |
|------|------|
| **本地优先（Local-First）** | 跑在你自己的机器上，数据不出本机 |
| **AI 自动化中枢** | 本质是"消息路由器 + Agent 运行时"，把 LLM 与外部工具/系统串起来 |
| **生态优先** | 先把 50+ 消息平台接好，开箱即用 |
| **Lobster 工作流** | OpenClaw 原生的类型化工作流 shell，把技能/工具编排成可组合管道 |
| **ClawHub 技能市场** | 5700+ 社区现成技能，复制粘贴即用 |
| **企业级稳定性** | 适合团队协作、生产部署 |
| **多 Agent 编排** | ClawTeam 多 Agent 协调、OpenClaw-RL 强化学习训练 |
| **开放标准** | 兼容 `agentskills.io`，与 Hermes 技能互通 |

## OpenClaw vs Hermes：技术路线差异

| 维度 | OpenClaw | Hermes Agent |
|------|----------|--------------|
| **核心定位** | AI 自动化中枢 / 企业级调度网关 | 个人长期陪伴型智能体 |
| **架构理念** | 生态优先——先把平台接好 | 学习优先——先让 Agent 变聪明 |
| **技术路线** | 本地优先（Local-First） | 自我进化（Self-Evolving） |
| **技能来源** | 社区市场（ClawHub），5700+ 现成技能 | 使用中自动生成和优化技能 |
| **记忆系统** | 基础持久化 | 深度用户建模 + 跨会话记忆搜索 |
| **平台支持** | 50+ 消息平台集成 | 6 个核心平台 + MCP 扩展 |
| **部署方式** | 本地运行 | 本地 + Docker + 无服务器（Daytona/Modal） |
| **许可证** | MIT | MIT |

一句话：**OpenClaw 更像 AI 自动化中枢**（把各种工具和服务串起来）；**Hermes 更像会进化的数字伙伴**（会学习、会记住、会成长）。

## 怎么和 Hermes 搭配（作者"两个都要"的玩法）

作者博客里很实在地写了为什么两个都装：

> *我目前就是 2 者都用，有时候某个坏了，可以让另一个修复，哈哈，这个我觉得比较爽。*

这也是社区主流趋势，互补使用：

| 角色 | 框架 | 干什么 |
|------|------|--------|
| **广度** | OpenClaw | 负责广泛的平台集成和现成工具调用（清邮件、值机、自动化流程） |
| **深度** | Hermes | 负责深度个人化工作和长期技能沉淀（记得你、懂你、越用越聪明） |

### 为什么能无缝搭配

1. **都兼容 `agentskills.io` 开放标准**——技能格式互通，OpenClaw 的技能 Hermes 能用，反之亦然。
2. **Hermes 提供一键迁移工具**——`hermes claw migrate` 直接把 OpenClaw 的 SOUL.md、记忆、技能、API Keys、平台配置全导过来，详见 [`02-安装与配置.md`](./02-安装与配置.md)。
3. **共用同一套消息平台**——飞书 / 微信 / Telegram / Discord 都能同时接，哪个 Agent 在线就由哪个响应。

### 什么时候用哪个

| 场景 | 推荐 |
|------|------|
| 快速部署、开箱即用 | OpenClaw |
| 接入大量第三方平台和工具 | OpenClaw |
| 团队协作、企业级稳定性 | OpenClaw |
| 依赖丰富的现成技能市场（ClawHub） | OpenClaw |
| 想要越用越懂你的 AI 伙伴 | Hermes |
| 重视长期记忆和上下文积累 | Hermes |
| 无服务器部署、降低闲置成本 | Hermes |
| 愿意花时间培养、换个性化体验 | Hermes |
| 一个挂了让另一个顶上 | 两个都装（作者路线） |

## 安装提示

OpenClaw 安装请参考官方文档 `docs.openclaw.ai`（不同平台、不同版本步骤会有差异，本文不展开命令，以官方为准）。

> ⚠️ **作者血泪提醒**（再贴一次）：千万千万**不要在有重要资料的电脑上部署**。作者有一次更新 OpenClaw，它直接把 OpenClaw 所在 workspace 的内容恢复成初始化状态了。务必在独立环境跑 + 重要内容做好备份。

装完 OpenClaw 后，如果想转用 Hermes 或双开，直接：

```bash
hermes claw migrate              # 交互式迁移
hermes claw migrate --dry-run    # 先预览
hermes claw migrate --overwrite  # 覆盖冲突
```

## 一句话总结

OpenClaw 和 Hermes 不是二选一，而是**互补**：

- 想要**快速上手 + 大量平台集成 + 丰富现成技能** → OpenClaw
- 想要**懂你的 AI 伙伴 + 长期记忆 + 个性化** → Hermes
- 像**作者一样贪心** → 两个都装，反正 Hermes 一键迁移让你几乎没有切换成本

> 最后借作者一句闲笔收尾：*其实我很喜欢双蛇杖（Hermes 的图腾）的图案，觉得很酷。看到它就觉得很舒服。哈哈。*

## 参考链接

- OpenClaw 官网：`openclaw.ai`
- OpenClaw 文档：`docs.openclaw.ai`
- Skills Hub（与 Hermes 共用开放标准）：`agentskills.io`
- 作者博客原文：《小孩儿才做选择！Hermes 和 OpenClaw 我都要！》

---

**上一篇** ← [`02-安装与配置.md`](./02-安装与配置.md)：Hermes 从零跑通。
**回开头** ↑ [`01-Hermes是什么.md`](./01-Hermes是什么.md)：Hermes 定位与核心特性。
