# 🔁 Loop Engineering（循环工程）

> 对标 Loop Engineering 行业概念（Google Addy Osmani 系统化、Anthropic Claude Code 创作者兼负责人 Boris Cherny 与 OpenClaw 作者 Peter Steinberger 2026-06 提出）；本目录具体命令/配置对照 CC 官网核实，核实日期 2026-08-27。

**Loop Engineering（循环工程）**——从「提示 Agent 的人」变成「设计提示 Agent 的系统」。2026-06 在 AI 编程社区系统化：

> "I don't prompt Claude anymore. I have loops running that prompt Claude and figure out what to do. My job is to write loops." — **Boris Cherny**（Anthropic Claude Code 创作者兼负责人，访谈语，经 [Armin Ronacher《The Coming Loop》](https://lucumr.pocoo.org/2026/6/23/the-coming-loop/)等转述流传）
>
> "Here's your monthly reminder that you shouldn't be prompting coding agents anymore. You should be designing loops that prompt your agents." — **Peter Steinberger**（OpenClaw 作者，[X 原帖](https://x.com/steipete/status/2063697162748260627) 2026-06-07）

先别急着学工具，先问自己一句：**你是不是还在「手工喂」Agent？**——每个任务都得你亲手敲 prompt、盯着结果、再敲下一个。Loop 要干的事，就是把这一环从你手里拿走：你写一次循环，它自己找活、自己干、自己看结果、自己决定下一步。本目录四篇文章，就是把「操作员」变成「设计师」的路线图。

## AI 工程四阶段演进（Loop 是最高层）

| 阶段 | 核心思想 | 关注点 | 本仓库对应 |
|---|---|---|---|
| Prompt Engineering | 怎么问 AI | 单条提示词 | 各工具文档中的 Prompt 示例 |
| Context Engineering | 给 AI 什么信息 | 上下文 / 知识库 / RAG | `CLAUDE.md` + [`obsidian/`](../obsidian/)（RAG） |
| Harness Engineering | 如何组织能力 | 工具 / 流程 / MCP 编排 | [`claude-code/`](../claude-code/) + [`opencode/`](../opencode/) 组件 |
| **Loop Engineering** | **让 AI 持续创造结果** | **设计自运行系统** | **本目录** |

## Loop 的核心循环（五阶段闭环）

**意图（Intent）→ 上下文（Context）→ 行动（Action）→ 观察（Observation）→ 调整（Adjustment）→ 回到意图**。

力量在**闭环**：测试失败 / 类型错误 / Review 评论不只是阻断，是驱动下一步的新观察。

![Loop 五阶段闭环](../assets/loop-cycle.png)

图：Loop 五阶段闭环——意图 → 上下文 → 行动 → 观察 → 调整，再回到意图；环外缘是四种典型观察信号（测试结果 / 编译错误 / review 评论 / 运行时日志），它们不是阻断，是喂给下一轮的新输入。

## 六大构成要素（一个能独立运行的 Loop 缺一不可）

> 框架出处对齐 Addy 原文清单：五大件 Automations / Worktrees / Skills / Plugins & connectors / Sub-agents，外加他补的第六件 memory/state——本表就按这个序号展开。

| 要素 | 作用 | 本目录 | 与 CC/OC 关系 |
|---|---|---|---|
| ① **自动触发器**（`/loop` `/goal` Cron Routines）| Loop 的心跳——什么时候做什么 | [01 实战](./01-loop工程实战.md) · [02 Routines与Desktop](./02-Routines与Desktop持久调度.md) | `claude-code/` `/loop` `/goal` |
| ② **并行隔离**（Worktree）| 多 Agent 不冲突 | [04 CI](./04-CI完整workflow与成本反模式.md) 的 worktree 节 | `claude-code --worktree` |
| ③ **技能文件**（Skills）| 项目规范不重猜 | [03 loop.md 模板库](./03-loop.md模板库.md)（`loop.md` 即 Skill） | `claude-code/05-Skills` |
| ④ **连接器**（MCP）| 接外部世界（开 PR、发 Slack） | [04 CI](./04-CI完整workflow与成本反模式.md) 的 connector 节 | `claude-code/06-MCP` |
| ⑤ **子 Agent**（Maker-Checker）| 写代码 ≠ 检查代码 | [01 组合模式](./01-loop工程实战.md) · [04 反模式](./04-CI完整workflow与成本反模式.md) | `claude-code/08-Subagent` |
| ⑥ **持久记忆**（Memory）| 跨对话状态续（状态写文件进仓库） | [03 模板库](./03-loop.md模板库.md)（状态文件实战） | `CLAUDE.md` |

## 五种 Loop 模式（按观察信号分）

| 模式 | 核心信号 | 停止条件 |
|---|---|---|
| 测试驱动 | 测试通过 / 失败 | 目标测试全过 |
| 编译器驱动 | 类型 / 编译错误 | 类型检查零错误 |
| Review 驱动 | 人工 Review 评论 | 评论全处理 |
| 运行时调试 | 日志 / 堆栈 / HTTP | 问题复现 → 假设 → 验证 |
| 产品迭代 | 截图 / 浏览器 / 可访问性 | 对齐设计稿 |

**新手从「测试驱动」上手最稳**：你的项目里一定有现成测试，信号明确（过/不过）、停止条件清楚（全绿）、跑飞了也最多烧点 token。等它转顺了，再往 Review 驱动、产品迭代扩展——「有可验证终点的模式」永远比「开放式观察」好控。

## 四阶段自主程度（别一上来就全自动）

| 阶段 | Loop 做 | 人做 |
|---|---|---|
| 1 只读 | 发现 / 分类 / 写状态 | 审 TODO，定顺序 |
| 2 草稿 | 起草 + 测试 + 写分支 | 审 diff，手动 push |
| 3 半自动 | 开 Draft PR + CI + 通知 | 审 PR，手动 merge |
| 4 全自动 | Maker-Checker 双 Agent，CI 过自动合并 | 异常介入 + 定期审计 |

![Loop 四阶段自主度阶梯](../assets/loop-autonomy-stairs.png)

图：四阶段自主度阶梯——只读、草稿、半自动、全自动逐级上行；每级标注该阶段「Loop 做」与「人做」的分工，到全自动一级，人只剩异常介入与定期审计。

**每阶段一个最小可跑起点**（复制就能动，别跳级）：

| 阶段 | 今天就跑的最小示例 | 详细配置去哪 |
|---|---|---|
| 1 只读 | 会话里敲 `/loop every 2h scan new TODO/FIXME, append debt.md, do not modify code` | [01 §⑦](./01-loop工程实战.md#⑦-claudeloopmd-模板) |
| 2 草稿 | Desktop 建一个 Local 任务：跑测试 → 改到绿 → worktree 里提交，人审 diff 后手动 push | [02 §②](./02-Routines与Desktop持久调度.md#②-desktop-scheduled-task本机) |
| 3 半自动 | GitHub Actions cron 夜里 `claude -p` 扫依赖漏洞 → 自动开 fix PR（带 `--max-turns` + `timeout-minutes`） | [04 §②a/c](./04-CI完整workflow与成本反模式.md#a-夜间定时审查schedule--direct-prompt) |
| 4 全自动 | Routines：GitHub trigger `pull_request.opened` + checklist routine → inline 评论；或 stop hook 双 AI 互审闭环 | [01 §⑥路B](./01-loop工程实战.md#⑥-和-cicd-配合三条路) · [03 模板 9](./03-loop.md模板库.md#9-双-ai-互审变体hamelsmuclaude-review-loop) |

## 三大风险（Loop 越好，这三类越严峻）

1. **验证仍是你的责任**——无人值守运行 = 无人值守地制造错误；「通过验证」是声明不是证明，人工 Review 不能消失
2. **理解债积累更快**——Loop 产出越快，你实际理解的代码比例越低；解药：**读 Loop 产出的代码**
3. **认知投降**——接受 Loop 返回的任何结果最舒适，也最危险

> 四类故障模式：**空转（Thrashing）/ 过拟合测试 / 上下文漂移 / 不安全自主**——见 [04 反模式](./04-CI完整workflow与成本反模式.md)。

## 什么时候别用 Loop（先泼盆冷水）

Loop 不是万能药，这几类活别硬套：

| 场景 | 为什么别上 Loop | 正解 |
|---|---|---|
| 一次性的活 | 循环是给「反复做」设计的，跑一次就完的活养个循环纯浪费 | 直接 `claude -p` 一把梭 |
| 目标模糊的探索 | 没有明确终点，Loop 只会空转烧钱 | 先自己搞清楚要什么，再考虑循环 |
| 频繁人工插话的流程 | 每轮都要人拍板，循环的「自主」优势用不上 | 保持会话式交互，别硬拆 |

**一句话判断**：如果这个流程「去掉你之后能自己跑完一整轮」，才值得上 Loop；否则只是把提示词拆成循环体而已。

## 本目录文件（Loop Engineering 的实战拆解）

| 文件 | 对应要素 |
|---|---|
| 🔧 [01-loop工程实战](./01-loop工程实战.md) | ① 触发器：五种调度原语（`/loop` / `CronCreate` / Desktop / Routines / `claude -p`+CI）+ `/goal` 条件循环 + Monitor/Channels 事件驱动 + 九场景 + 五组合 |
| ☁️ [02-Routines与Desktop持久调度](./02-Routines与Desktop持久调度.md) | ① 触发器：云托管 vs 本机持久 + API trigger 安全模型 + `--resume` 精确范围 |
| 📚 [03-loop.md模板库](./03-loop.md模板库.md) | ③ Skill + ⑥ 记忆：10 个真实在跑的 `.claude/loop.md` 模板 + 六段式骨架 |
| 🔧 [04-CI完整workflow与成本反模式](./04-CI完整workflow与成本反模式.md) | ④ 连接器 + CI + 成本 + 风险：3 个可跑 yaml + 成本工程 + 反模式决策表 |

## 和 CC/OC 的关系

Claude Code + OpenCode 的能力层是 Prompt → Context → Harness，本目录是第四层 **Loop**——让 CC/OC 从「你点一下动一下的同步工具」变成「按节奏自运行的自治系统」。一次性自动化在这里升级为长期循环自治。

## 参考来源

- **Addy Osmani**《[Loop Engineering](https://addyosmani.com/blog/loop-engineering/)》（前 Google Chrome / Google Cloud AI Director，2026-06-07；续篇《[Practical Loop Engineering](https://addyosmani.com/blog/practical-loop-engineering/)》2026-08-14）
- **Boris Cherny**（creator & head of Claude Code at Anthropic）：访谈语，出自 Lenny's Podcast 访谈 [《Head of Claude Code: What happens after coding is solved》](https://www.lennysnewsletter.com/p/head-of-claude-code-what-happens)（[YouTube](https://www.youtube.com/watch?v=We7BZVKbCVw)，2026-02-19 上线），经 [Ronacher《The Coming Loop》](https://lucumr.pocoo.org/2026/6/23/the-coming-loop/)等转述流传
- **Peter Steinberger**（OpenClaw 作者）：[X 原帖](https://x.com/steipete/status/2063697162748260627)（2026-06-07）
- CC 官网（全部 2026-08-27 复核存在）：[scheduled-tasks](https://code.claude.com/docs/en/scheduled-tasks) · [routines](https://code.claude.com/docs/en/routines) · [desktop-scheduled-tasks](https://code.claude.com/docs/en/desktop-scheduled-tasks) · [goal](https://code.claude.com/docs/en/goal) · [channels](https://code.claude.com/docs/en/channels) · [github-actions](https://code.claude.com/docs/en/github-actions)
