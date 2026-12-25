# 🔁 Loop Engineering（循环工程）

> 循环工程（Loop Engineering）——2026 年在 AI 编程社区系统化的概念；本目录具体命令/配置对照官方文档核实，核实日期 2026-11-24。

**Loop Engineering（循环工程）**——从「提示 Agent 的人」变成「设计提示 Agent 的系统」。2026-06 在 AI 编程社区系统化：

> 2026 年在 AI 编程社区系统化的核心观点：别「手工喂」Agent——设计一套让 Agent 自己循环干活的系统。你写一次循环，它自己找活、自己干、自己看结果、自己决定下一步。

先别急着学工具，先问自己一句：**你是不是还在「手工喂」Agent？**——每个任务都得你亲手敲 prompt、盯着结果、再敲下一个。Loop 要干的事，就是把这一环从你手里拿走：你写一次循环，它自己找活、自己干、自己看结果、自己决定下一步。本目录五篇文章，就是把「操作员」变成「设计师」的路线图。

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

> 六大构成要素——一个能独立运行的 Loop 缺一不可：Automations / Worktrees / Skills / Plugins & connectors / Sub-agents / Memory（状态）。本表按此展开。

| 要素 | 作用 | 本目录 | 与 CC/OC 关系 |
|---|---|---|---|
| ① **自动触发器**（`/loop` `/goal` `CronCreate` + 云托管 / Desktop / session 级 scheduled task）| Loop 的心跳——什么时候做什么 | [01 实战](./01-loop工程实战.md) · [02 scheduled tasks 与 Desktop](./02-Routines与Desktop持久调度.md) · [05 跨工具对照](./05-跨工具调度对照.md) | `claude-code/` `/loop` `/goal` |
| ② **并行隔离**（Worktree）| 多 Agent 不冲突 | [02 §②](./02-Routines与Desktop持久调度.md#②-desktop-scheduled-task本机) 的 Worktree 隔离 · [03 模板 6](./03-loop.md模板库.md) | `claude-code/` `--worktree` |
| ③ **技能文件**（Skills）| 项目规范不重猜 | [03 loop.md 模板库](./03-loop.md模板库.md)（`loop.md` 即 Skill） | `claude-code/05-Skills` |
| ④ **连接器**（MCP）| 接外部世界（开 PR、发 Slack） | [04 CI](./04-CI完整workflow与成本反模式.md) 的 GitHub MCP · [02 连接器](./02-Routines与Desktop持久调度.md#环境与连接器) | `claude-code/06-MCP` |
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
| 3 半自动 | GitHub Actions cron 夜里 `claude -p` 扫依赖漏洞 → 自动开 fix PR（带 `--max-turns` + `timeout-minutes`） | [04 §②a/c](./04-CI完整workflow与成本反模式.md#a-定时仓库维护schedule--direct-prompt) |
| 4 全自动 | 云托管 scheduled tasks：GitHub trigger `pull_request.opened` + checklist → inline 评论；或 stop hook 双 AI 互审闭环 | [01 §⑥路B](./01-loop工程实战.md#⑥-和-cicd-配合三条路) · [03 模板 9](./03-loop.md模板库.md#9-双-ai-互审变体slash-command--stop-hook-闭环) |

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

| 文件 | 对应要素 | 难度 |
|---|---|---|
| 🔧 [01-loop工程实战](./01-loop工程实战.md) | ① 触发器：五种调度原语（`/loop` / `CronCreate` / Desktop scheduled task / 云托管 scheduled tasks / GitHub Actions `schedule`）+ `/goal` 条件循环 + Monitor/Channels 事件驱动 + 九场景 + 五组合 | 🟢 入门 |
| ☁️ [02 云托管 scheduled tasks（原名 Routines）与 Desktop 持久调度](./02-Routines与Desktop持久调度.md) | ① 触发器：云托管还是本机持久的选型 + 三种 trigger（Schedule / API / GitHub）与 API 安全模型 + `--resume` 精确范围 | 🟡 上手 |
| 📚 [03-loop.md模板库](./03-loop.md模板库.md) | ③ Skill + ⑥ 记忆：`.claude/loop.md` 官网规则 + 10 个模板逐条对账 + 六段式骨架 | 🟡 上手 |
| 🔧 [04-CI完整workflow与成本反模式](./04-CI完整workflow与成本反模式.md) | ④ 连接器 + CI + 成本 + 风险：官方 action 与鉴权 + 3 个可跑 yaml + 六个已知坑 + 成本工程 + 反模式决策表 | 🔴 进阶 |
| 🔧 [05-跨工具调度对照](./05-跨工具调度对照.md) | ① 触发器（跨工具）：Claude Code / Codex / Hermes / Gemini CLI 六维对照 + 四种无人值守参考架构 + 选型决策树 + 安全红线 | 🔴 进阶 |

**学习路径**（按水平分三步，顺着读，别跳级）：

1. **入门 · 会话里先转起来**：[01-loop工程实战](./01-loop工程实战.md)——在 ① 对号入座找到你的场景，认全 ③ 的五种调度原语，再照上面「1 只读」的最小示例跑通第一个会话内 loop
2. **上手 · 关机也在跑**：[02 云托管 scheduled tasks（原名 Routines）与 Desktop 持久调度](./02-Routines与Desktop持久调度.md)——云托管与 Desktop 二选一先配一个；想让裸 `/loop` 默认干固定的事，读 [03-loop.md模板库](./03-loop.md模板库.md)，从模板 1 最小起步抄起
3. **进阶 · 上 CI、管成本、做选型**：[04-CI完整workflow与成本反模式](./04-CI完整workflow与成本反模式.md)——把循环搬进 GitHub Actions，守住成本、防住四类故障模式；同时用几个工具、要无人值守时，读 [05-跨工具调度对照](./05-跨工具调度对照.md) 的六维对照表、选型决策树和安全红线清单

## 和 CC/OC 的关系

Claude Code + OpenCode 的能力层是 Prompt → Context → Harness，本目录是第四层 **Loop**——让 CC/OC 从「你点一下动一下的同步工具」变成「按节奏自运行的自治系统」。一次性自动化在这里升级为长期循环自治。

## 参考来源

- CC 官网（全部 2026-11-24 复核存在）：[scheduled-tasks](https://code.claude.com/docs/en/scheduled-tasks) · [routines](https://code.claude.com/docs/en/routines) · [desktop-scheduled-tasks](https://code.claude.com/docs/en/desktop-scheduled-tasks) · [goal](https://code.claude.com/docs/en/goal) · [channels](https://code.claude.com/docs/en/channels) · [github-actions](https://code.claude.com/docs/en/github-actions)
- Claude Code 官方仓库：[anthropics/claude-code](https://github.com/anthropics/claude-code)
- 05 篇跨工具对照的官方来源（Codex / Hermes / Gemini CLI 官方文档，2026-11-24 核实）：入口见 [05 参考来源](./05-跨工具调度对照.md#参考来源)

---

✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
