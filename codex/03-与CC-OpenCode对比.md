# Codex 与 Claude Code / OpenCode 的分工对比

> 能力面对比，逐项对照三家官方文档核实于 **2026-08-27**（Codex 文档按当月版）。本篇刻意不写性能与跑分类断言——那类结论保质期太短。

---

## 0. 先把话说在前面：三款编程 Agent 的通用选型视角

先说你大概率遇到的情况：看到同事用某款工具改代码又快又稳，想跟风，但一搜发现三款都叫「AI 编程 agent」，不知道从哪下手。这篇就是干这个的——**按「你的工作流长什么样」而不是「谁的模型强」来分**。

当前主流的编程 Agent 三款：**Claude Code（简称 CC，Anthropic 官方）**、**OpenCode（简称 OC，开源、模型层开放）**、**Codex（OpenAI 官方）**。三款工具定位互补：

1. **桌面 GUI 对照 / 第二意见**（Codex App 补足终端工具的可视化短板）
2. **生态参照**（了解同类工具差异，方便团队按场景选型）

也就是说：**本篇不参与"谁更强"的口水战**。Codex、CC、OC 都是成熟的 AI 编码 agent，差异在工作流重心，不在"模型名 / 跑分 / 价格"。读完本篇你应该能回答：

- 我的团队目前主要在哪种界面工作？终端、GUI、还是 IDE？
- 我们最常见的任务是哪一类？本地多线程、终端自动化、还是 PR Review？
- 哪个工具的强项更匹配我们当前的工作流？

---

## 1. 三者一句话定位

| 工具 | 一句话定位 | 工作流重心 |
|------|-----------|-----------|
| **Claude Code（CC）** | Anthropic 官方 CLI coding agent，覆盖 terminal / IDE / desktop / browser 多端 | 终端 + 多端接力、Hooks、Skills、MCP、Agent Teams |
| **OpenCode（OC）** | 开源、多模型、可本地化的 AI coding agent（TUI + LSP-style 架构） | 多模型自由切换、本地优先、可程序化扩展 |
| **Codex** | OpenAI 官方 coding agent，产品矩阵含桌面应用（现随 ChatGPT desktop app 分发）/ CLI / Web / Cloud / SDK | 桌面可视化 Review + Cloud handoff + 多线程并行 |

> CC + OC 在**终端工作流、多模型灵活性、可程序化扩展**上组合最完整，适合需要深度读老代码、跑老测试、改老配置的存量项目场景。Codex 的强项在桌面可视化 Review 和云端 handoff，是另一种工作哲学。

---

## 2. 三个工具的能力对照

### 2.1 入口与界面

| 维度 | Claude Code | OpenCode | Codex |
|------|-------------|----------|-------|
| 终端 CLI | ✅ 主入口 | ✅ 主入口（TUI） | ✅ `codex` |
| 桌面应用 | ✅ Desktop app | ❌（依赖终端 / IDE） | ✅ macOS / Windows 正式版 + Linux 预览版（`.deb`/`.rpm`），即 ChatGPT desktop app |
| IDE 集成 | ✅ VS Code / JetBrains 等 | ✅ LSP-style 集成 | ✅ 扩展 ID `openai.chatgpt` 通吃 VS Code / Cursor / Windsurf，另有 Xcode 编程智能与 JetBrains AI Assistant 内置 agent |
| 浏览器 / Web | ✅（部分能力） | ❌ | ✅ Codex Web / Cloud（chatgpt.com/codex），可从 GitHub/GitLab(β)/Linear/Slack 派任务 |
| SDK / 编程调用 | ✅ Claude Agent SDK | ✅ 可程序化 | ✅ Codex SDK（Python / Node） + 官方 GitHub Action `openai/codex-action` |
| 后台 / Cloud | 通过 hooks / 计划任务实现 | 通过脚本 / CI 实现 | ✅ Codex Cloud（chats 并行、隔离环境，强项） |

> 看完这行别平均用力：**三家差距最大的一格是「浏览器 / Cloud」**——只有 Codex 把「云端隔离环境跑任务 + 从 GitHub PR / GitLab MR / Linear / Slack 派活 + 改动回流本地审」做成了成品。如果你的团队已经重度用 GitHub 或 Slack 协作，这一格会直接影响要不要上 Codex。其他格子（终端 CLI、IDE）三家都有，选哪个不构成决策依据。

### 2.2 项目指令与配置

| 维度 | Claude Code | OpenCode | Codex |
|------|-------------|----------|-------|
| 项目指令文件 | `CLAUDE.md` | `AGENTS.md` / opencode 配置 | `AGENTS.md`（全局→仓库根→子目录逐层合并，32KiB 上限） |
| 用户全局配置 | `~/.claude/` | `~/.config/opencode/` | `~/.codex/config.toml`（0.134+ 起 profile 是独立文件） |
| 权限 / 沙箱 | settings + permissions + hooks | 配置文件中的权限规则 | `-s` sandbox + `-a` approval + Rules + 权限 profile；平台实现 macOS Seatbelt / Linux bubblewrap(Landlock+seccomp) / Windows 原生沙箱 |
| 自定义命令 | `.claude/commands/` | `AGENTS.md` / 自定义 prompt | Skills + App commands |
| Hooks | ✅ 强（事件驱动，深度治理） | ✅ 有 | ✅ 有（事件、信任、配置口径按 Codex 文档） |

> 配置层面别被术语吓到，一句话就能分清：**CC 和 Codex 的项目指令文件都遵循「越靠近你当前目录越优先」，只是名字不同（`CLAUDE.md` vs `AGENTS.md`）**。真正的坑在两边沙箱/审批模型不完全等价——CC 的 permissions + hooks 治理最深，Codex 的 `-s`/`-a` 两维更简单直接。把 CC 的权限规则原样抄进 Codex 是新手最常踩的雷，见 §8。

### 2.3 扩展生态

| 维度 | Claude Code | OpenCode | Codex |
|------|-------------|----------|-------|
| MCP（外部工具） | ✅ 强生态 | ✅ 支持 | ✅ `codex mcp` 管理 |
| Skills | ✅ `.claude/skills` | ✅ 自定义能力 | ✅ `.agents/skills` + `/skills` |
| Plugins | ✅ | ✅ | ✅ Codex Plugins + marketplace |
| Subagents / Agent Teams | ✅ 强（多 agent 协作） | ✅ | ✅ Subagents（`multi_agent` feature） |
| 后台 / 周期任务 | Hooks + 计划任务 | 脚本 / CI | ✅ Scheduled tasks：桌面/网页可管，支持时间表与 Gmail/Slack/GitHub 事件触发（CLI/IDE 无管理端） |

> 两个安全边界要记住：其一，定时任务无人值守时跑在 `approval_policy = "never"` 下（组织策略允许时），沙箱照常生效，所以给它配 worktree 或窄权限是标配动作；其二，**Cloud 任务默认在 agent 阶段断网**（环境配置脚本例外，要装依赖），要联网得在环境设置里显式开「On」，还能加域名白名单和只放行 GET/HEAD/OPTIONS。

### 2.4 审查与可视化

| 维度 | Claude Code | OpenCode | Codex |
|------|-------------|----------|-------|
| Diff 查看 | 终端 diff / `git diff` | 终端 diff | ✅ App Review 面板（强项） |
| Inline 评论 | 通过 PR / 外部工具 | 通过 PR / 外部工具 | ✅ Review 面板 inline comments |
| `/review` 命令 | ✅（自定义 command） | ✅（自定义） | ✅ 内建 `/review` |
| 工作树 / worktree | ✅（命令支持） | ✅ | ✅（App worktree 线程） |

> 这行是 Codex 相对 CC / OC 最实在的差异化：**App 的 Review 面板 = 可视化 diff + inline 评论 + worktree 线程**，把「改完自己看一眼再合」这个动作做得最顺。终端党可能觉得无所谓，但团队协作时「看得见改动」的价值比想象中大——新同学上手、代码评审、复盘都靠它。

### 2.5 多模型支持

| 维度 | Claude Code | OpenCode | Codex |
|------|-------------|----------|-------|
| 默认模型 | Claude（Anthropic） | 多模型可选 | OpenAI 系列（现行文档默认示例 `gpt-5.6`，另有 Sol/Terra/Luna 等变体命名，随版本迭代快，以官方目录为准） |
| 切换模型 | `-m` / 配置 | ✅ 强（OC 主打卖点） | `-m` / `--oss` / profile 文件 / 会话内 `/model` |
| 本地模型 | 通过 MCP / 代理 | ✅ 强（本地优先） | ✅ `--oss --local-provider ollama\|lmstudio` |
| 多 provider | 主要 Anthropic | ✅ 强（多 provider 并存） | 主要 OpenAI（+ 本地 Ollama/LM Studio） |

> 这一行的**决策价值最低**——因为「哪个模型最强」保质期太短，不该进选型表。真正值得记的是一句话：**想「按任务换模型」（Claude / GPT / Gemini / 本地）的人，选 OC；想用某家全家桶 + 桌面体验的人，选 CC 或 Codex**。剩下的交给工作流需求，别交给模型名。

### 2.6 计费结构对比（2026-11-17 增补）

跑分不比，但**计费结构**是相对稳定的可核实事实——它决定你的月账单形态（2026-11-17 增补；具体单价与额度随时调整，以各家官方定价页为准）：

| 维度 | Claude Code | OpenCode | Codex |
|------|-------------|----------|-------|
| 计费形态 | **双轨**：Claude 订阅（Pro/Max，包月额度）或 Anthropic API 按量 | **BYOK 为主**：自带各家 API key 全按量；另有 OpenCode 自家订阅档（Zen/Go，包月+限速窗口，定价以官方现行为准） | **双轨**：ChatGPT 订阅额度（Plus/Pro/Business）或 OpenAI API 按量 |
| 订阅档适合 | 重度日用（额度内边际成本≈0） | 想一个订阅用多模型的人 | 重度日用 |
| API 按量适合 | 团队/CI 可核算成本 | 已有多家 key、想精确控成本的 | 团队/CI |
| 省钱杠杆 | prompt caching（前缀缓存读价约为原价一折，见 [CC/19](../claude-code/19-上下文与成本.md)） | 自选便宜模型（BYOK 自由度）+ 各家自身的缓存价 | prompt caching + 思考档位调低 |

选型口诀：**个人重度→订阅；团队/CI→API 按量；模型杂食→OC 的 BYOK**。评估任何一档时把「你的缓存命中率」算进去（Agent 负载前缀稳定，命中率天然高）——裸单价对比在高缓存命中率下会失真一倍以上。

### 2.7 上下文管理机制对比（纯机制，不随模型变）

三家长会话怎么不撑爆窗口，机制各有设计（这是**不随模型换代过期**的结构对比）：

| 维度 | Claude Code | OpenCode | Codex |
|------|-------------|----------|-------|
| 自动压缩 | auto-compact（接近上限自动触发，阈值可 `/autocompact` 调） | `compaction` 策略配置（auto 等模式；实验性通道可**注入自定义压缩提示**） | `model_auto_compact_token_limit`（阈值可配，`..._scope` 可选 total/body_after_prefix；另有轮末压缩比例 `model_post_turn_compact_threshold_percent`） |
| 手动压缩 | `/compact`（可带聚焦指令，保留清单见 [CC/19](../claude-code/19-上下文与成本.md)——CLAUDE.md/技能描述等从磁盘重注入） | 会话内压缩命令（以 [OC/12](../opencode/12-命令速查表.md) 现行为准） | `/compact`；压缩提示词可用 `compact_prompt` / `experimental_compact_prompt_file` 定制 |
| 结构性差异 | 压缩后**按磁盘状态重建**上下文底座（文件重读+引用降级机制） | 压缩策略是**配置文件一级公民** | 压缩阈值粒度最细（token 数+口径+轮末比例三层旋钮） |

一句话：三家都默认「自动压缩兜底 + 手动压缩聚焦」，差别在**可定制深度**——Codex 的压缩参数化最细、OpenCode 开了自定义压缩提示的口子、CC 走「磁盘重建」这条与众不同的路。选型时这一格权重不高，但长任务成本敏感时值得回来读一遍各家对应文档。

---

## 3. 场景 → 推荐工具（核心选型表）

这是本篇最实用的部分。按真实任务场景选主力工具，不要按"我更喜欢哪个"。

| 场景 | 推荐 | 理由 |
|------|------|------|
| **存量项目首次摸盘**（读老代码、梳理架构） | CC / OC | 终端深度 + 多模型，长上下文读老代码稳 |
| **本地多线程并行开发**（同一项目开多个 agent 任务） | Codex | App 桌面线程管理是强项 |
| **可视化 Review 改动**（看 diff、留 inline 评论） | Codex | Review 面板体验最完整 |
| **终端长时间运行**（SSH、tmux、服务器排障） | CC / OC | CLI 是它们的主场 |
| **CI / CD 自动化**（无人值守、JSON 输出） | 三者均可 | Codex `codex exec --json` 输出干净；CC / OC 也都能脚本化 |
| **多 agent 协作 / Agent Teams** | CC | CC 的 subagent / agent teams 最成熟 |
| **按任务切换模型**（Claude / GPT / Gemini / 本地） | OC | OC 主打多 provider，切换最自由 |
| **本地无网络 / 私有部署** | OC / Codex（`--oss`） | OC 本地优先；Codex 可接 Ollama |
| **桌面 App 工作流**（GUI、不熟终端） | Codex | Windows / macOS App 最完整 |
| **云端长任务 handoff**（PR 评论修复、批量任务） | Codex | Codex Cloud + `codex apply` 回流体验顺 |
| **企业深度治理**（hooks 拦截、统一权限） | CC | CC 的 hooks + permissions + settings 治理最深 |
| **接外部工具 / MCP**（GitHub、文档、数据库） | 三者均可 | 都支持 MCP，配置方式不同，按工具生态选 |
| **PR 评论分类与修复闭环** | Codex | App PR context + Review 面板最顺 |
| **在 GitHub PR 里直接派活**（不开 IDE 也不开终端） | Codex | PR 评论 `@codex review`（审查）、`@codex security review`（安全审查）、`@codex fix the CI failures`（起云端任务）；自动审查可在 Codex 设置里按仓库开关，GitHub 端只报 P0/P1，问题清零时回个 👍 |
| **存量代码大规模重构**（跨多文件、需谨慎审批） | CC / OC | 审批链 + hooks 更细；Codex 也能做但偏可视化 |
| **写完代码后做红队 / 一致性审查** | CC | 多 agent + hooks 自动化最合适 |
| **新人入职 / 团队培训**（不想先教终端） | Codex | App 更易教学 |

### 3.1 单人 / 团队 / 企业的默认建议

| 场景 | 默认推荐 | 理由 |
|------|----------|------|
| 单人开发者（终端老手） | CC + OC | 主选，深度 + 多模型 |
| 单人开发者（偏好 GUI） | Codex App | Review 面板 + 线程管理更直观 |
| 创业小团队（5-10 人） | CC + OC 主线，Codex App 做试点 | 终端自动化为主，App Review 为辅 |
| 已有 Claude Code 重资产团队 | 继续用 CC，Codex 做小范围试点 | 不要立刻切主线，迁移成本高 |
| 企业（强治理需求） | CC 主线（hooks + permissions） | 治理深度最强；Codex 作补充 |
| 企业（强桌面 / Cloud 需求） | Codex 主线 | App + Cloud handoff 体验完整 |

### 3.2 CI 里跑 Codex：官方 GitHub Action

想在 PR 一提交就自动跑一轮 Codex，而不是手动开终端？用官方 **`openai/codex-action`**。最常用的姿势是「PR review bot」：pull_request 事件触发 → 签出代码 → 把 diff 喂给 Codex → 把结论贴回 PR 评论。最小配置长这样：

```yaml
- name: Run Codex
  uses: openai/codex-action@v1
  with:
    openai-api-key: ${{ secrets.OPENAI_API_KEY }}
    permission-profile: ":workspace"
    prompt: |
      审查这个 PR 的改动，只看越权、注入、密钥泄漏这三类问题，输出结论。
```

**安全优先记这三条**：

1. `safety-strategy` 默认 `drop-sudo`——跑 Codex 前先把 runner 默认用户的 sudo 撤掉，连 Docker 守护进程等 root 通道一起断。这默认值就是官方给的安全线，别随手改成 `unsafe`。
2. `permission-profile`（如 `:workspace` / `:read-only`）描述文件系统和网络权限，**跟 `--sandbox` 互斥**，二选一；且 action 要求跑在 `actions/checkout@v5` 之后，否则 Codex 看不到仓库。
3. `codex-version` 钉住 `@openai/codex` 版本，CI 最怕「昨天跑的模型和今天不一样」。

**已知的坑**：Windows runner 目前必须 `safety-strategy: unsafe`，否则 action 直接失败——想在 Windows CI 上跑就得多想一层权限兜底。另外 `codex-home/config.toml` 和命名 profile 被视为可信配置，别让它们来自不可信签出。

---

## 4. 双工具 / 三工具共存的工程纪律

如果你同时用 Codex 和 CC / OC（很多团队都是这样），最大的风险不是"工具冲突"，而是**人让它们同时改同一批文件**。

### 4.1 配置文件分工

| 文件 | 服务谁 | 内容 |
|------|--------|------|
| `CLAUDE.md` | Claude Code | CC 项目指令 |
| `AGENTS.md` | Codex（也常被 OC 读） | 项目指令、安全边界 |
| `.claude/` | Claude Code | commands / skills / hooks / settings |
| `.codex/` | Codex | config / skills / agents |
| `.codex/config.toml` | Codex | MCP、permissions、features |
| `opencode.json` / `.opencode/` | OpenCode | 模型、provider、权限 |

> ⚠️ **不要为了省事把一个工具的专属字段复制到另一个工具里**。两边写相同项目事实（命令、安全边界），但工具专属配置各管各的。

### 4.2 工作区纪律（铁律）

```text
1. 同一时间同一文件只让一个工具写。
2. 大任务用分支或 worktree 隔离，不要在同一工作区多工具并行写。
3. 切换工具前先看 Git 状态（git status / git diff）。
4. 不要让两个工具同时跑自动写入（hooks / automations）。
5. PR 描述里说明主要由哪个工具辅助，方便 reviewer 判断。
```

### 4.3 共存的 prompt 模板

```text
这个仓库同时使用 Codex 和 Claude Code / OpenCode。
请只修改 Codex 相关文件：
- AGENTS.md
- .codex/**
- docs/codex/**

不要修改 CLAUDE.md、.claude/** 或 opencode 相关配置。
如果发现两边规则冲突，先报告，不要自动合并。
```

### 4.4 双工具冲突的现场处理

如果 Codex App 和 CC 已经在同一工作区都改了文件，Review 面板看到一团混合 diff，先不要让任何一个工具继续修。用任一工具做只读整理：

```text
请只读分析当前 Git diff。
背景：
- 一部分改动来自 Claude Code / OpenCode。
- 一部分改动来自 Codex App。
- 我需要先分清哪些改动属于哪个任务。

输出：
1. 按文件列出可能属于任务 A 的改动。
2. 按文件列出可能属于任务 B 的改动。
3. 无法判断来源的改动。
4. 哪些文件不应该继续同时编辑。
5. 建议的收口顺序。

不要修改文件，不要执行 git 操作。
```

---

## 5. 从 CC / OC 迁到 Codex（或反向）的 5 步

迁移的核心是**意图迁移**，不是**文件结构照搬**。不要问"CC 的某个 hook 在 Codex 里对应哪个按钮"，要问"这个流程保护的是什么结果，Codex 哪个能力最适合承担"。

### 第 1 步：盘点现有资产

```text
- CLAUDE.md / AGENTS.md / opencode 配置
- 自定义 commands / prompts
- hooks / 权限规则
- skills
- MCP 配置
- subagent / agent team 模板
- CI 脚本
- 团队文档
```

### 第 2 步：按用途分类映射

| 原资产 | 迁移方向（迁到 Codex） |
|--------|------------------------|
| 项目说明 | `AGENTS.md` |
| 可复用流程 | Codex Skill（`.agents/skills`） |
| 命令入口 | App command / prompt template / Skill |
| 命令拦截 | Codex Rules / 权限 profile |
| 事件脚本 | Codex Hooks |
| 外部工具 | MCP 或 Plugin |
| 周期任务 | Scheduled tasks（定时任务，桌面/网页端创建） |
| 并行角色 | Subagents / `.codex/agents` |

### 第 3 步：先迁低风险流程

```text
1. 文档审查
2. PR 摘要
3. README 更新
4. 只读 MCP 文档查询
5. Review prompt
```

**不要第一天就迁移**：发布、生产配置、密钥轮换、自动推送流程。

### 第 4 步：在新工具中重建工作流

```text
打开项目
  ↓
写项目指令文件（AGENTS.md / CLAUDE.md）
  ↓
验证 Review / diff 入口可用
  ↓
迁移一个 Skill
  ↓
接一个只读 MCP
  ↓
做一个只读 Automation / hook
  ↓
再考虑 Plugin 和 Cloud
```

### 第 5 步：逐步替换，而不是一次切断

```text
- 终端重自动化流程留在 CC / OC。
- 可视化 Review、桌面多线程、Cloud handoff 交给 Codex App。
- 等新流程稳定后，再决定是否迁移更多。
```

---

## 6. 同一任务，三种工具的不同走法

任务：修复 PR 里 reviewer 指出的认证错误。

### 用 Codex App

```text
1. 打开 PR 分支（App 添加项目）。
2. 让 Codex 读取 PR context，分类 reviewer 评论。
3. 只处理第一条阻塞评论（auth redirect bug）。
4. 在 Review 面板看 last turn diff。
5. 用 /review 做只读风险审查（认证 / 授权 / redirect / 敏感日志）。
6. 人工 stage、commit、push。
7. 更新 PR 描述（Summary / Verification / Risk）。
```

### 用 Claude Code

```text
1. 终端进入项目。
2. 用自定义 command 读 PR 评论 / issue。
3. 用 commands / hooks / tests 推进修复。
4. 通过终端 git diff 查看。
5. 跑测试 + lint。
6. 手动提交。
```

### 用 OpenCode

```text
1. 终端启动 opencode（TUI）。
2. 切换到合适的模型（按任务复杂度选）。
3. 读 PR 评论 + 项目上下文。
4. 修复 + 跑测试。
5. 终端 diff 复核。
6. 手动提交。
```

**选择判断**：

- 重视 PR context + 可视化 Review + inline comments → **Codex App** 更顺
- 已有成熟终端命令 + hooks 自动化 → **CC** 更顺
- 想按任务切换模型 / 多 provider 并存 → **OC** 更顺

---

## 7. 选型决策树

![三工具选型决策树](../assets/codex-vs-cc-oc-tree.png)

*图：三工具选型决策树——从「你想干嘛」出发，开源自托管选 OpenCode，闭源最稳生态选 Claude Code，OpenAI 系 / 沙箱选 Codex，各标注核心特征。*

---

## 8. 不要踩的选型坑

| 错误 | 修正 |
|------|------|
| 按"模型名 / 跑分 / 价格"做长期选型 | 按工作流重心、团队习惯、治理需求选 |
| 两个工具同时改同一文件 | 用分支 / worktree / 文件范围隔离 |
| 配置只写一边（AGENTS.md / CLAUDE.md 不同步） | 两边写相同项目事实，但工具专属配置分开 |
| MCP 权限复制粘贴 | 分别验证，不要假设同名配置行为一致 |
| 把 CC 的 hooks / commands 原样搬到 Codex | 保留工作意图，重写实现入口 |
| 一开始就让全团队双主线培训 | 先选一个主力，另一个做补充 |
| 用固定价格和跑分下结论 | 写成"会变化的信息"，按当前事实判断 |
| 默认开 full access / `--yolo` | 默认窄权限，按需扩大 |

---

## 9. 一页选型建议模板（给团队会议用）

```markdown
# AI Coding Tool Selection

## Team Context
- 主要工作界面（终端 / App / IDE）：
- 已有资产（CC / OC / Codex 配置）：
- 最常见任务类型：
- 治理 / 合规要求：

## Recommended Split
- 主力工具：
- 补充工具：
- 不迁移的流程：

## First 30 Days
- 试点项目：
- 成功标准（PR cycle time / Review 质量 / 开发者反馈）：

## Risks
- 工作区冲突如何隔离：
- 配置同步策略：
- 双工具同时写文件的禁止规则：

## Decision
- 决定：
- 复盘时间点（30 / 60 / 90 天）：
```

---

## 10. 给 CC + OC 使用者的实用建议

如果你已经用 CC + OC 跑过存量项目工作流，想再试 Codex，建议这样切入：

1. **不要替换主线**。CC + OC 仍然是你的主工具，Codex 作为"第二意见"或"GUI 对照"。
2. **先装 Codex App**。如果你日常在 Windows / macOS 桌面，App 的 Review 面板能补足 CC / OC 在可视化上的短板。
3. **CLI 也装一份**。`codex exec --json` 适合在 CC / OC 的 hooks 里被调用，做"另一个模型的双人复核"。
4. **共存放心**。`AGENTS.md` 和 `CLAUDE.md` 并存没问题，只要遵守"同一文件同一时间只让一个工具写"的纪律。
5. **存量项目慎用 Codex Cloud handoff**。Cloud 任务把代码改动发到远端，回流后一定要在本地 Review + 跑测试再合并。存量项目的边界条件往往比新项目多。

---

## 参考

- Codex 官方文档（现行地址）：<https://learn.chatgpt.com/docs/cloud>（旧地址 <https://developers.openai.com/codex> 308 重定向至此；本文各表逐项核对于 2026-08-27）
- Codex GitHub 集成与 `@codex` 触发：<https://learn.chatgpt.com/docs/third-party/github>
- 官方 GitHub Action（CI 里跑 Codex）：<https://github.com/openai/codex-action>
- Claude Code 官方文档：<https://docs.claude.com/en/docs/claude-code>
- OpenCode 官网：<https://opencode.ai>（GitHub 仓库现为 <https://github.com/anomalyco/opencode>，旧地址 `sst/opencode` 会 301 重定向）
- 安装 Codex 见 `01-安装与配置.md`
- Codex 命令速查见 `02-命令速查.md`

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
