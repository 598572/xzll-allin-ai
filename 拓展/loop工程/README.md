# 🔁 Loop Engineering（循环工程）

> 对标 Loop Engineering 行业概念（Google Addy Osmani 系统化、Anthropic Claude Code 负责人 Boris Cherny 与 OpenClaw 作者 Peter Steinberger 2026-06 提出）；本目录具体命令/配置对照 CC 官网核实，核实日期 2026-07。

**Loop Engineering（循环工程）**——从「提示 Agent 的人」变成「设计提示 Agent 的系统」。2026-06 在 AI 编程社区系统化：

> "I don't prompt Claude anymore. I have loops running... My job is to write loops." — **Boris Cherny**（Anthropic Claude Code 负责人）
>
> "You shouldn't be prompting coding agents anymore. You should be designing loops that prompt your agents." — **Peter Steinberger**（OpenClaw 作者）

## AI 工程四阶段演进（Loop 是最高层）

| 阶段 | 核心思想 | 关注点 | 本仓库对应 |
|---|---|---|---|
| Prompt Engineering | 怎么问 AI | 单条提示词 | 各工具文档中的 Prompt 示例 |
| Context Engineering | 给 AI 什么信息 | 上下文 / 知识库 / RAG | `CLAUDE.md` + [`拓展/obsidian/`](../obsidian/)（RAG） |
| Harness Engineering | 如何组织能力 | 工具 / 流程 / MCP 编排 | [`claude-code/`](../../claude-code/) + [`opencode/`](../../opencode/) 组件 |
| **Loop Engineering** | **让 AI 持续创造结果** | **设计自运行系统** | **本目录** |

## Loop 的核心循环（五阶段闭环）

**意图（Intent）→ 上下文（Context）→ 行动（Action）→ 观察（Observation）→ 调整（Adjustment）→ 回到意图**。

力量在**闭环**：测试失败 / 类型错误 / Review 评论不只是阻断，是驱动下一步的新观察。

## 六大构成要素（一个能独立运行的 Loop 缺一不可）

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

## 四阶段自主程度（别一上来就全自动）

| 阶段 | Loop 做 | 人做 |
|---|---|---|
| 1 只读 | 发现 / 分类 / 写状态 | 审 TODO，定顺序 |
| 2 草稿 | 起草 + 测试 + 写分支 | 审 diff，手动 push |
| 3 半自动 | 开 Draft PR + CI + 通知 | 审 PR，手动 merge |
| 4 全自动 | Maker-Checker 双 Agent，CI 过自动合并 | 异常介入 + 定期审计 |

## 三大风险（Loop 越好，这三类越严峻）

1. **验证仍是你的责任**——无人值守运行 = 无人值守地制造错误；「通过验证」是声明不是证明，人工 Review 不能消失
2. **理解债积累更快**——Loop 产出越快，你实际理解的代码比例越低；解药：**读 Loop 产出的代码**
3. **认知投降**——接受 Loop 返回的任何结果最舒适，也最危险

> 四类故障模式：**空转（Thrashing）/ 过拟合测试 / 上下文漂移 / 不安全自主**——见 [04 反模式](./04-CI完整workflow与成本反模式.md)。

## 本目录文件（Loop Engineering 的实战拆解）

| 文件 | 对应要素 |
|---|---|
| 🔧 [01-loop工程实战](./01-loop工程实战.md) | ① 触发器：五种调度原语（`/loop` / `CronCreate` / Desktop / Routines / `claude -p`+CI）+ 九场景 + 五组合 |
| ☁️ [02-Routines与Desktop持久调度](./02-Routines与Desktop持久调度.md) | ① 触发器：云托管 vs 本机持久 + `--resume` 精确范围 |
| 📚 [03-loop.md模板库](./03-loop.md模板库.md) | ③ Skill + ⑥ 记忆：10 个真实在跑的 `.claude/loop.md` 模板 + 六段式骨架 |
| 🔧 [04-CI完整workflow与成本反模式](./04-CI完整workflow与成本反模式.md) | ④ 连接器 + CI + 成本 + 风险：3 个可跑 yaml + 成本工程 + 反模式决策表 |

## 和 CC/OC 的关系

Claude Code + OpenCode 的能力层是 Prompt → Context → Harness，本目录是第四层 **Loop**——让 CC/OC 从「你点一下动一下的同步工具」变成「按节奏自运行的自治系统」。一次性自动化在这里升级为长期循环自治。

## 参考来源

- **Addy Osmani**《Loop Engineering》（Google 工程师，系统化，2026-06）
- **Boris Cherny**（Anthropic Claude Code 负责人）演讲
- **Peter Steinberger**（OpenClaw 作者）推文
- CC 官网 [scheduled-tasks](https://code.claude.com/docs/en/scheduled-tasks) · [routines](https://code.claude.com/docs/en/routines) · [github-actions](https://code.claude.com/docs/en/github-actions)
