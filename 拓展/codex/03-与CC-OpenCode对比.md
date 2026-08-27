# Codex 与 Claude Code / OpenCode 的分工对比

> 配合 OpenAI Codex 官方文档核实，版本以官方为准。

---

## 0. 先把话说在前面：三款编程 Agent 的通用选型视角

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
| **Codex** | OpenAI 官方 coding agent，产品矩阵含 App / CLI / Web / Cloud / SDK | 桌面 App + Review 面板 + Cloud handoff |

> CC + OC 在**终端工作流、多模型灵活性、可程序化扩展**上组合最完整，适合需要深度读老代码、跑老测试、改老配置的存量项目场景。Codex 的强项在桌面可视化 Review 和云端 handoff，是另一种工作哲学。

---

## 2. 三个工具的能力对照

### 2.1 入口与界面

| 维度 | Claude Code | OpenCode | Codex |
|------|-------------|----------|-------|
| 终端 CLI | ✅ 主入口 | ✅ 主入口（TUI） | ✅ `codex` |
| 桌面 App | ✅ Desktop app | ❌（依赖终端 / IDE） | ✅ Windows / macOS（强项） |
| IDE 集成 | ✅ VS Code / JetBrains 等 | ✅ LSP-style 集成 | ✅ VS Code / Cursor |
| 浏览器 / Web | ✅（部分能力） | ❌ | ✅ Codex Web / Cloud |
| SDK / 编程调用 | ✅ Claude Agent SDK | ✅ 可程序化 | ✅ Codex SDK（Python / Node） |
| 后台 / Cloud | 通过 hooks / 计划任务实现 | 通过脚本 / CI 实现 | ✅ Codex Cloud（强项） |

### 2.2 项目指令与配置

| 维度 | Claude Code | OpenCode | Codex |
|------|-------------|----------|-------|
| 项目指令文件 | `CLAUDE.md` | `AGENTS.md` / opencode 配置 | `AGENTS.md` |
| 用户全局配置 | `~/.claude/` | `~/.config/opencode/` | `~/.codex/config.toml` |
| 权限 / 沙箱 | settings + permissions + hooks | 配置文件中的权限规则 | `-s` sandbox + `-a` approval + Rules |
| 自定义命令 | `.claude/commands/` | `AGENTS.md` / 自定义 prompt | Skills + App commands |
| Hooks | ✅ 强（事件驱动，深度治理） | ✅ 有 | ✅ 有（事件、信任、配置口径按 Codex 文档） |

### 2.3 扩展生态

| 维度 | Claude Code | OpenCode | Codex |
|------|-------------|----------|-------|
| MCP（外部工具） | ✅ 强生态 | ✅ 支持 | ✅ `codex mcp` 管理 |
| Skills | ✅ `.claude/skills` | ✅ 自定义能力 | ✅ `.agents/skills` + App `/skills` |
| Plugins | ✅ | ✅ | ✅ Codex Plugins + marketplace |
| Subagents / Agent Teams | ✅ 强（多 agent 协作） | ✅ | ✅ Codex Subagents |
| 后台 / 周期任务 | Hooks + 计划任务 | 脚本 / CI | ✅ Automations（强项） |

### 2.4 审查与可视化

| 维度 | Claude Code | OpenCode | Codex |
|------|-------------|----------|-------|
| Diff 查看 | 终端 diff / `git diff` | 终端 diff | ✅ App Review 面板（强项） |
| Inline 评论 | 通过 PR / 外部工具 | 通过 PR / 外部工具 | ✅ Review 面板 inline comments |
| `/review` 命令 | ✅（自定义 command） | ✅（自定义） | ✅ 内建 `/review` |
| 工作树 / worktree | ✅（命令支持） | ✅ | ✅（App worktree 线程） |

### 2.5 多模型支持

| 维度 | Claude Code | OpenCode | Codex |
|------|-------------|----------|-------|
| 默认模型 | Claude（Anthropic） | 多模型可选 | OpenAI 系列（gpt-5.x 等） |
| 切换模型 | `-m` / 配置 | ✅ 强（OC 主打卖点） | `-m` / `--oss`（Ollama） |
| 本地模型 | 通过 MCP / 代理 | ✅ 强（本地优先） | ✅ `--oss` 接 Ollama |
| 多 provider | 主要 Anthropic | ✅ 强（多 provider 并存） | 主要 OpenAI（+ Ollama 本地） |

> **OC 的多模型 / 多 provider 灵活性**，配合 CC 的深度治理能力，能在存量项目里做到"按任务选模型"。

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
| 周期任务 | Automations |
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

```text
你的团队主要工作界面是？
├── 终端（SSH / tmux / 脚本）
│   ├── 需要深度 hooks / agent teams 治理？ → CC
│   └── 需要多模型自由切换 / 本地优先？ → OC
├── 桌面 App（GUI、不熟终端）
│   └── Codex App（Windows / macOS）
├── IDE（VS Code / Cursor / JetBrains）
│   ├── 已有 CC 资产？ → CC + IDE 插件
│   └── 偏好 OpenAI 模型？ → Codex + IDE 插件
└── 浏览器 / Cloud（不想本地装东西）
    └── Codex Web / Cloud
```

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

- Codex 官方文档：<https://developers.openai.com/codex>
- Claude Code 官方文档：<https://docs.claude.com/en/docs/claude-code>
- OpenCode 官网：<https://opencode.ai>（GitHub 仓库现为 <https://github.com/anomalyco/opencode>，旧地址 `sst/opencode` 会 301 重定向）
- 安装 Codex 见 `01-安装与配置.md`
- Codex 命令速查见 `02-命令速查.md`
