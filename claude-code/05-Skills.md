# Skills（可复用工作流）

> 把反复要 AI 做的「多步流程」写成 `SKILL.md`，AI 在合适时机自动调用，相当于给 AI 装「技能包」。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md) | 命令对比见 [04-Commands](./04-Commands.md)
>
> 对照 [code.claude.com/docs/en/skills](https://code.claude.com/docs/en/skills)（原 slash-commands 页已并入此页；自定义命令与 skill 同机制）核实，核实日期 **2026-08-27**。CC 版本以官方为准。

**① 一句话**：把你反复要 AI 做的「多步流程」（比如「审查这次改动」「按公司模板写 commit message」）写成一个 `SKILL.md` 文件，AI 会在合适时机自动调用，你也可以 `/skill-name` 手动触发——相当于给 AI 装「技能包」。

**② 为什么需要**：CLAUDE.md 是「常驻知识」，越写越多反而稀释注意力。Skills 是「按需加载」的——只有用到时才进上下文，长篇参考材料几乎零成本。两者分工：**CLAUDE.md 写事实，Skill 写流程**。

**③ 第一次怎么用**：CC 自带一批 bundled skills（如 `/code-review`、`/loop`、`/security-review`），直接 `/code-review` 就能体验。想自己造一个，建目录：

```bash
mkdir -p ~/.claude/skills/my-check/SKILL.md   # 个人级，所有项目可用
# 或 .claude/skills/my-check/SKILL.md          # 项目级，仅本项目
```

最简 `SKILL.md`：

```markdown
---
description: 检查当前未提交的改动并标出风险。用户问「我改了什么」时自动用。
---
## 当前改动
!`git diff HEAD`
## 指令
用两三条要点总结上面的改动，列出风险（缺错误处理、硬编码、要补的测试）。
```

存好后 `claude`，问「我改了什么」，AI 会自动调这个 skill；或直接 `/my-check` 手动跑。

**④ `SKILL.md` frontmatter 字段速查**：

> 全部字段可选，仅 `description` 推荐写。布尔字段 v2.1.218 起还认 `yes/no/on/off/1/0`。Skills 遵循 [Agent Skills](https://agentskills.io) 开放标准——离开 CC 分发（claude.ai 上传、Skills API、`package_skill.py` 打包）时只认 6 个标准字段：`name`、`description`、`license`、`compatibility`、`metadata`、`allowed-tools`，多一个键直接报错。

| 字段 | 必填 | 作用 |
|---|---|---|
| `name` | 否 | 显示名（个人/项目级默认取目录名，`/` 命令名始终来自目录名；**插件级 skill 里 `name` 会替换命令最后一段**：`name: fancy` → `/my-plugin:fancy`，裸 `/fancy` 不撞名时也能用） |
| `description` | 推荐 | **AI 靠它判断何时自动激活**；与 `when_to_use` 合计在技能清单里截断到 **1536 字符**，要把核心触发场景写在最前；不写则取正文第一段 |
| `when_to_use` | 否 | 补充触发短语/示例请求，追加到 description |
| `allowed-tools` | 否 | 该 skill 激活期间免确认可用工具（空格或逗号分隔，或 YAML 列表）；授予的权限你发下一条消息就清空，再次调用才重新生效。可配合 `${CLAUDE_SKILL_DIR}` 写成 `Bash(${CLAUDE_SKILL_DIR}/scripts/render.sh *)` 让自带脚本免确认 |
| `disallowed-tools` | 否 | 该 skill 激活期间临时移除的工具（下一条消息后恢复）；同 deny 规则一样不能移走 `EndConversation` |
| `model` | 否 | 强制模型（`opus`/`sonnet`/`haiku`/`fable`/`inherit`）；只对本轮生效、不写入设置。配 `context: fork` 时是分叉子代理的模型 |
| `effort` | 否 | 覆盖 effort（`low`/`medium`/`high`/`xhigh`/`max`） |
| `disable-model-invocation` | 否 | `true` 时禁止自动激活，只能手动 `/`（v2.1.196+ 连定时任务也不会触发；也不允许被子代理 `skills` 字段预载） |
| `user-invocable` | 否 | `false` 时从 `/` 菜单隐藏且你打 `/name` 不会跑（默认 `true`） |
| `argument-hint` | 否 | `/` 补全时的参数提示 |
| `arguments` | 否 | 命名位置参数（如 `[issue, branch]`，对应 `$issue` `$branch`） |
| `context` | 否 | 设为 `fork` 时在独立子代理上下文运行 |
| `agent` | 否 | 配合 `context: fork` 指定代理类型（`Explore`/`Plan`/`general-purpose`/自定义） |
| `background` | 否 | 仅配 `context: fork` 有效；`false` 时本轮等子代理结果再继续（默认后台跑）。需 v2.1.218+ |
| `paths` | 否 | glob 限定自动激活的文件范围（逗号分隔字符串或 YAML 列表） |
| `hooks` | 否 | 调用时注册、**会话剩余时间一直生效**的 hooks（支持 `once: true` 只跑一次自卸载） |
| `shell` | 否 | `` !`cmd` `` 注入命令用什么跑：`bash`（默认）或 `powershell` |
| `metadata` | 否 | 自由 YAML 键值对，给自家工具链读的（目录字段、entitlement 等），CC 本身不看 |
| `license` / `compatibility` | 否 | Agent Skills 标准字段；CC 收下但不处理（compatibility 最长 500 字符） |

![图：Skill 渐进式披露三层——YAML 元数据常驻内存供模型预览，Markdown Body 激活时加载，scripts/templates 按需读取](../assets/skill-progressive-disclosure.png)

*图：渐进式披露三层阶梯——从常驻元数据到按需读取的脚本资产，越往下越省上下文。*

**⑤ Skill vs Command 怎么选**：

| 维度 | Commands | Skills |
|---|---|---|
| 定位 | 触发器/入口（按钮） | 能力包/工作流（APP） |
| 复杂度 | 单 Markdown 文件 | 多文件目录（可带 scripts/templates） |
| 触发 | 显式 `/command` | 自动识别 + 显式调用 |
| 知识容量 | 几百-几千字 | 数万字（按需加载） |

**⑥ 捆绑 skills 清单**（官网点名的内置 skill）

> 逐字对照 [skills 官网](https://code.claude.com/docs/zh-CN/skills)「捆绑 skills」节（本节 2026-07-08 核实）。
>
> 官网原文：「Claude Code 包括一组捆绑 skills，在每个会话中都可用，除非通过 `disableBundledSkills` 设置禁用。」捆绑 skill 是**基于提示**的（给 Claude 详细说明让它编排工具），不同于内置命令直接执行固定逻辑；命令参考里在「目的」列标 **Skill**。

| 捆绑 Skill | 作用 | 备注 |
|---|---|---|
| `/code-review` | 审查当前 diff 的正确性 bug + 复用/简化/效率清理 | 三个 effort 档：low/medium 高置信少量、high→max 覆盖更广；`--comment` 发 PR 行内评论、`--fix` 直接改 |
| `/loop` | 把一个 prompt 或 slash 命令按周期反复跑（如 `/loop 5m /foo`，默认 10m） | 周期任务、轮询状态、反复跑同一指令；一次性任务别用 |
| `/batch` | 大改拆成 **5~30 个 worktree 隔离子代理，每个开 PR** | 子代理 + worktree 的打包用法（详见 [08-Subagent.md](./08-Subagent.md)） |
| `/debug` | 系统化排错（先复现、再定位、再修） | — |
| `/claude-api` | Claude API / Anthropic SDK 参考（模型 id、定价、参数、流式、tool use、MCP、caching、token 计数） | 涉及 Claude/Anthropic 名字时先读它再答，别凭记忆 |
| `/doctor` | 配置体检：重复安装、PATH、解析不了的 settings、没用的 skills/MCP/plugin 相对上下文成本、慢 hook；先报发现、确认后才改 | v2.1.205 起是捆绑 skill；`disableBundledSkills` 关其它捆绑 skill 时 **`/doctor` 仍保留**（要用 `skillOverrides` 设 `"doctor": "off"` 才藏） |
| `/run` | 启动并驱动本项目的 app，看改动是否真生效 | 需 **v2.1.145+** |
| `/verify` | 构建并运行 app，确认代码改动按预期工作（不止回退到测试/类型检查） | 需 **v2.1.145+** |
| `/run-skill-generator` | 教 `/run`、`/verify` 怎么构建/启动你的项目（每个项目跑一次；构建或启动流程变了再跑） | 需 **v2.1.145+** |

> 此外官网把 `/security-review` 归为「**内置命令**」（不是捆绑 skill）：原文「一些内置命令也可通过 Skill 工具获得，包括 `/init`、`/review` 和 `/security-review`」。本仓库命令参考里另标了 `/simplify`、`/fewer-permission-prompts`、`/ultraplan`、`/design-sync`、`/dataviz` 等 Skill——这些**非官方 skills 页列名**（多为本地/插件安装来源），用到时以 `/` 菜单实际可用为准。

**⑦ 调用控制：谁能调这个 skill（四象限）**

> 逐字对照 [skills/configuring-skills](https://code.claude.com/docs/zh-CN/skills/configuring-skills)「控制谁调用 skill」节（本节 2026-07-08 核实）。两个 frontmatter 字段组合出可见/可调性。

| Frontmatter 设置 | 你能调吗 | Claude 能自动调吗 | 何时进上下文 | 适用场景 |
|---|---|---|---|---|
| （默认） | 是 | 是 | 描述始终在上下文，调用时加载完整 skill | 大多数 skill |
| `disable-model-invocation: true` | 是 | **否** | 描述不在上下文，你手动调时加载完整 skill | 有副作用的工作流（`/commit`、`/deploy`、`/send-slack-message`），由你掌控时机 |
| `user-invocable: false` | **否** | 是 | 描述始终在上下文，调用时加载完整 skill | 不能当命令用的背景知识 |

> - `disable-model-invocation: true` **从 v2.1.196 起**，也禁止该 skill 在**计划任务（scheduled task）**把它当 prompt 时运行。
> - `user-invocable: false` 只控制 `/` 菜单可见性，**不控制 Skill 工具访问**；要彻底挡住程序调用用 `disable-model-invocation: true`。

**⑧ `skillOverrides`：在 settings 层控可见性（不动 SKILL.md）**

> 逐字对照官网「从设置覆盖 skill 可见性」节（本节 2026-07-08 核实）。用于不想改 SKILL.md 的场景（共享仓库里检入的 skill、MCP server 提供的 skill）。

| 值 | 列给 Claude | 在 `/` 菜单 |
|---|---|---|
| `"on"`（默认） | 名称 + 描述 | 是 |
| `"name-only"` | 仅名称 | 是 |
| `"user-invocable-only"` | 隐藏 | 是 |
| `"off"` | 隐藏 | 隐藏 |

- `/skills` 菜单帮你写它：高亮一个 skill 按 **Space** 循环切换状态，**Enter** 存到 `.claude/settings.local.json`。
- **v2.1.199 起**，`"off"` 也对 **Remote Control 客户端和 Agent SDK 调用者**隐藏该 skill（不只终端 `/` 菜单）。按全名调隐藏 skill 仍返回 skillOverrides 错误而非运行。
- `skillOverrides` 里**没有**的 skill 视为 `"on"`。
- **插件 skill 不受 `skillOverrides` 影响**——通过 `/plugin` 管它们。

```json
"skillOverrides": {
  "deploy-staging": "name-only",
  "internal-experiment": "off"
}
```

**⑨ 用权限规则控 Skill**

> 逐字对照官网「限制 Claude 的 skill 访问」「为 skill 预先批准工具」节（本节 2026-07-08 核实）。

| 权限规则 | 作用 |
|---|---|
| `Skill(commit)` | 精确匹配：允许/拒绝名为 `commit` 的 skill |
| `Skill(deploy *)` | 前缀匹配：允许/拒绝 `deploy` 开头带任意参数的 skill |
| `Skill(review-pr *)` | 同上，`review-pr` 前缀 |

- 默认 Claude 能调任何没设 `disable-model-invocation: true` 的 skill；用权限规则可进一步收紧。
- 配合 `deny` 前缀可整条挡：`deny Skill(...)`。
- 在 frontmatter 加 `disable-model-invocation: true` 是「从 Claude 上下文里彻底删掉该 skill」的最强手段。

**⑩ 描述预算：skill 列表怎么挤进上下文**

> 逐字对照官网「Skill 描述被截断」节（本节 2026-07-08 核实）。

- **预算按模型上下文窗口的 1% 伸缩**：skill 多了，描述被缩短以适应字符预算；**所有 skill 名称始终保留**。
- **溢出时优先删调用最少的 skill 的描述**——你常用的 skill 保留完整文本。
- **单条上限 1536 字符**：`description` + `when_to_use` 合计在 skill 列表里截断到 1536。
- 跑 `/doctor` 看有多少描述被缩短/删除、哪些 skill 受影响。
- **v2.1.196 起**，`/context` 里 Skills 行报告的是应用预算后的列表大小（与模型实际接收一致）。

| 调预算的设置/环境变量 | 作用 |
|---|---|
| `skillListingBudgetFraction` | 总预算占比，如 `0.02 = 2%` |
| `SLASH_COMMAND_TOOL_CHAR_BUDGET` | 环境变量，固定字符数 |
| `skillListingMaxDescChars` | 单条描述上限（默认 1536） |

> 想给别的 skill 腾预算：在 `skillOverrides` 里把低优先级条目设成 `"name-only"`，让它只列名不占描述空间。

**⑪ 多 skill 堆叠（v2.1.199+）**

> 逐字对照官网「将参数传递给 skills」节末（本节 2026-07-08 核实）。

- 一条消息开头可堆叠多个 skill：`/code-review /fix-issue 123` 会**同时加载两个 skill**，把尾部文本 `123` 作为 `$ARGUMENTS` 传给每个 skill。
- **v2.1.199 之前**：只加载第一个 skill，把 `/fix-issue 123` 当字面参数文本传给它。

**⑫ 自动压缩后重附加**

> 逐字对照官网「自动压缩」节（本节 2026-07-08 核实）。压缩总结时 skill 不会全丢。

- 自动压缩在 token 预算内**转发已调用的 skills**：总结后重新附加每个 skill 的**最近一次调用，保留前 5000 token**。
- **重附加的 skills 共享 25000 token 总预算**；从最近调用的 skill 开始填，旧 skill 可能在压缩后被完全删除。
- 如果一个 skill 很大、或你之后又调了别的几个，压缩后**重新调它**才能恢复完整内容。

**⑬ `disableSkillShellExecution`：禁掉动态 `!`cmd`` 注入**

> 逐字对照官网「注入动态上下文」节（本节 2026-07-08 核实）。

- 在 settings 设 `"disableSkillShellExecution": true` 后，每条动态命令被替换成 `[shell command execution disabled by policy]` 而非执行。
- **范围**：禁的是来自用户、项目、插件或其他目录源的 skills 与自定义命令。
- **不影响**：捆绑 skill 和托管 skill。
- **最常用场景**：托管设置（managed settings）里，用户无法覆盖它。

**⑭ 踩坑 / 注意**：

- **`/` 命令名来自目录名**，不是 frontmatter 的 `name`：`.claude/skills/deploy-staging/SKILL.md` → `/deploy-staging`；`name` 只决定显示标签。目录名用小写连字符、避免空格和下划线。
- **`description` 太模糊会激活不准**——别只写「代码注释工具」，要写「当用户要求添加注释或文档化代码时，自动为指定函数添加清晰中文注释」。
- **SKILL.md 支持的字符串替换**：`$ARGUMENTS`（全部参数）、`$N`/`$ARGUMENTS[N]`（第 N 个，0-based）、`$name`（`arguments` 声明的命名参数）、`${CLAUDE_SKILL_DIR}`（skill 目录）、`${CLAUDE_PROJECT_DIR}`（项目根，v2.1.196+）、`${CLAUDE_SESSION_ID}`、`${CLAUDE_EFFORT}`。其中 `${CLAUDE_SKILL_DIR}` 最常用——引用同目录脚本/模板用它，跨平台稳定。
- **改 frontmatter 立即生效**（热加载），改正文要等下次对话或 `/compact` 后生效。
- **Skill 太大影响加载**，单个 `SKILL.md` 建议 < **500 行**（官方建议）；超了就拆 `scripts/` 和 `reference.md`（按需读取，省 token）。
- **多个 Skill 触发场景重叠会冲突**，每个 Skill 用独特的 description。
- **monorepo 子包可自带 skill**：CC 读了/改了 `packages/frontend/` 下文件，才加载该目录 `.claude/skills/` 里的 skill；同名时子包那个显示为目录限定名 `apps/web:deploy`——打 `/deploy` 跑根的那个，打 `/apps/web:deploy` 显式跑子包的。
- **claude.ai 上启用的 skill 可同步到本机**：`CLAUDE_CODE_SYNC_SKILLS=1 claude -p "list skills"` 会下载到 `~/.claude/skills/synced/` 并留在磁盘；名字撞内置命令/捆绑 skill 的直接跳过不装。Cowork/云会话默认就加载你 claude.ai 账号启用的 skill。

> **最佳实践**：渐进式披露三层——YAML 元数据常驻内存（极小）→ Markdown Body 激活时加载 → scripts/templates 按需读取。脚本输出用标准 JSON（`{ "success": true, "data": {...} }`），方便 Claude 解析。
>
> Skills 是 CC 工程化沉淀的核心机制。frontmatter 字段、动态上下文注入（`` !`cmd` ``）、目录结构见 [`12-命令速查表.md` 第 9 节](./12-命令速查表.md#9-skills可复用工作流)。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
