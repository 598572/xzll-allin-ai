# CLAUDE.md（项目记忆）

> 一份 Markdown 文件，把项目规则、构建命令、约定告诉 AI，CC 每次开会话都自动读它——给 AI 的「入职手册」。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md) | 安装见 [01-安装与配置](./01-安装与配置.md)
>
> 对照 [code.claude.com/docs/zh-CN/memory](https://code.claude.com/docs/zh-CN/memory) 核实，核实日期 2026-08-27；CC 版本以官方为准。
>
> **2026-11-24 复核**：对照官方 memory 页（现标题「How Claude remembers your project」）、claude-directory、context-window 三页（2026-11-23 抓取）重核。最大的一处漂移是 AGENTS.md：官方现在写明仓库里有 `AGENTS.md` 时 Claude 可以直接读它来代替 `CLAUDE.md`，旧文「CC 只读 CLAUDE.md，不读 AGENTS.md」已改正。其余纠正：验证加载改用 `/context all`；加载是「拼接」不是「覆盖」；新增 `/doctor prompt-audit`、`--add-dir` 目录的记忆加载规则、Cowork 会话下的导入限制。memory 页在「Path-specific rules」示例处按预算截断，其后的 AGENTS.md 细则、自动记忆开关、`/memory`、排障几节没对到原文，相关条目标〔未重核〕，沿用上轮口径，以官方为准。

## ① 一句话

你写一份 Markdown 文件，把项目规则、构建命令、约定告诉 AI，CC 每次开会话都自动读它，相当于给 AI 一份「入职手册」。

## ② 为什么需要：两套互补的记忆

CC 每次会话都从一个全新的上下文窗口开始，不记得你上次说过的事。能跨会话带知识的只有两样：

- **`CLAUDE.md` 文件**——**你**写给 Claude 的指令（编码标准、工作流、项目架构）。
- **自动记忆（auto memory）**——**Claude 自己**记的笔记，根据你的纠正和偏好写成（构建命令、调试心得、它发现的偏好）。详见⑨。

没有 `CLAUDE.md`，你每次都得重新解释「我们用 pnpm 不用 npm」「测试要跑 `nx test` 不是 `npm test`」。

先立一条总纲，后面所有取舍都从它来：**CC 把 CLAUDE.md 和自动记忆都当作「上下文」，不是「强制配置」。** 想不管 Claude 怎么决定都拦住某个动作，用 PreToolUse hook。指令越具体、越简洁，它遵循得越稳。

## ③ 第一次怎么用

```bash
cd /path/to/your/project
claude
# 在 CC 里直接输入：
/init
```

`/init` 会让 Claude 分析你的代码库，自动生成一份起始 `CLAUDE.md`（含构建命令、测试说明、它发现的项目约定）；已有 CLAUDE.md 时它**只建议改进、不覆盖**。生成之后，再往里补它自己发现不了的东西。

想要交互式的多阶段流程，先设 `CLAUDE_CODE_NEW_INIT=1` 再跑 `/init`（设在 shell 里，或 settings 文件的 `env` 块都行）：

1. 问你要建哪些产物：CLAUDE.md 文件、skills、hooks；
2. 用一个 subagent 探索代码库，再用追问补齐缺口；
3. 给出一份可审阅的提案，你点头之后才落盘。

选「个人」选项时，它会替你建好 `CLAUDE.local.md` 并处理 `.gitignore`。这个变量只改变 `/init` 的运行方式，**可以一直开着**。

想验证文件真的加载了：会话里跑 `/context all`，看 **Memory files** 列表（全屏模式下只敲 `/context` 会把这个列表折叠起来）。

> **判断信号——什么时候值得加一条**：Claude 同一个错犯了两回、code review 揪出它本该知道的约定、你又输入了一遍上次说过的纠正、或者新同事需要同样的上下文才干活——这四个信号任一命中，就写进 CLAUDE.md。反过来说，多步骤流程、只跟某类文件相关的细则，别塞这里：前者用 skill，后者用带路径的规则（见⑦）。写多了反而稀释注意力。

一份够用的项目级 `CLAUDE.md` 大致长这样（节选）：

```markdown
# 项目结构
- `my-server/`：Java 后端服务，Spring Boot + gRPC
- `my-web-client/`：前端客户端，React + TypeScript

# 常用命令
- 后端编译：`mvn -pl core -am compile`
- 后端测试：`mvn -pl core -am test`
- 前端检查：`npm run lint`

# 项目约定
- 后端模块：core、gateway、common 等
- 写接口契约前必须核对源码，不能从旧文档反推
```

## ④ 放在哪：四个作用域与加载顺序

![图：CLAUDE.md 四层记忆的优先级、查找顺序与 @path 导入](../assets/claudemd-layers.png)

官方表按**加载顺序**从作用域最宽到最窄排列，所以项目指令在上下文里排在用户指令之后：

| 作用域 | 路径 | 用途 | 谁看得到 |
|---|---|---|---|
| **企业策略（managed policy）** | macOS：`/Library/Application Support/ClaudeCode/CLAUDE.md`；Linux / WSL：`/etc/claude-code/CLAUDE.md`；Windows：`C:\Program Files\ClaudeCode\CLAUDE.md` | IT / DevOps 管的组织级指令：公司编码标准、安全策略、合规要求 | 组织里的所有人 |
| **用户指令** | `~/.claude/CLAUDE.md` | 所有项目通用的个人偏好：代码风格、个人工具快捷方式 | 只有你（所有项目） |
| **项目指令** | `./CLAUDE.md` 或 `./.claude/CLAUDE.md` | 团队共享的项目指令：架构、编码标准、常用流程 | 通过版本控制的团队成员 |
| **本地指令** | `./CLAUDE.local.md` | 你个人在这个项目里的偏好（沙箱地址、惯用的测试数据），加进 `.gitignore` | 只有你（当前项目） |

上轮记录的两条补充〔未重核〕：企业策略也可以在 `managed-settings.json` 里用 `claudeMd` 键内联，个人设置里写 `claudeMd` 无效；托管策略级的 `CLAUDE.md` 不能被排除。

**加载是拼接，不是覆盖。** 旧文这里的小标题写成「加载优先级（高 → 低）」，容易让人以为近的会盖掉远的——其实 CC 不做就近覆盖，它把找到的文件全部拼进上下文：

- 从当前工作目录一路向上，沿途每个目录的 `CLAUDE.md` 和 `CLAUDE.local.md` **启动时全量加载**。在 `foo/bar/` 里启动，加载的是 `foo/bar/CLAUDE.md`、`foo/CLAUDE.md`，以及它们旁边的 `CLAUDE.local.md`。
- 顺序是**从文件系统根向下到工作目录**：`foo/CLAUDE.md` 在前，`foo/bar/CLAUDE.md` 在后，离你启动位置越近的越晚被读到。同一个目录里，`CLAUDE.local.md` 接在 `CLAUDE.md` 后面，你的个人笔记是这一层里 Claude 最后读到的东西。
- **子目录是嵌套按需加载**：工作目录下各子目录里的 `CLAUDE.md` / `CLAUDE.local.md` 不在启动时加载，等 Claude 读、写、改那个子目录里的某个文件时才加载一次。「读」包括用 Bash 看文件——对单个文件 `cat`、`head` 都算读。

三条附带规则：

| 规则 | 内容 |
|---|---|
| 注释会剥掉 | 块级 HTML 注释（`<!-- maintainer notes -->`）在注入上下文前被剥离，给维护者留笔记不花 token；代码块里的注释保留；用 Read 直接打开文件仍能看到注释 |
| Windows 路径 | `~/.claude` 在 Windows 上是 `%USERPROFILE%\.claude`；设了 `CLAUDE_CONFIG_DIR`，所有 `~/.claude` 路径和 `~/.claude.json` 都改到它下面 |
| 单文件上限 | 4 MiB，超了整份跳过不加载〔未重核〕 |

**`--add-dir` 加进来的目录，记忆文件默认不加载。** 要加载，设 `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD`：

```bash
CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1 claude --add-dir ../shared-config
```

这是只对这一次启动生效的写法；想每个会话都开，写进 `~/.claude/settings.json` 的 `env` 块。开了之后 CC 加载那个目录的 `CLAUDE.md`、`.claude/CLAUDE.md`、`CLAUDE.local.md` 和 `.claude/rules/*.md`，**除了带 `paths` 字段的规则**；如果你用 `--setting-sources` 排除了 `local`，`CLAUDE.local.md` 也跳过。

> **monorepo 跳过无关团队文件**：用 `claudeMdExcludes`，上轮记录是写在 `.claude/settings.local.json`、用 glob 匹配**绝对路径**，如 `"claudeMdExcludes": ["**/other-team/.claude/rules/**"]`（写法细节〔未重核〕）。根目录与各子目录的 CLAUDE.md、规则在大仓库里怎么摆，见 [28-最佳实践与大型代码库](./28-最佳实践与大型代码库.md)。

> 想「临场」让 CC 记住东西：说「记住 X」进自动记忆、说「加到 CLAUDE.md」进文件。

## ⑤ 怎么写才听话

CLAUDE.md 是上下文不是配置，所以**写法决定遵循度**。官方的三组对照，左边是能验证的写法，右边是 Claude 只能猜的写法：

| 这样写 | 别这样写 |
|---|---|
| Use 2-space indentation | Format code properly |
| Run `npm test` before committing | Test your changes |
| API handlers live in `src/api/handlers/` | Keep files organized |

四个要点：

| 要点 | 做法 | 为什么 |
|---|---|---|
| 篇幅 | 每个 CLAUDE.md 文件**目标 200 行以内**。只对一部分代码重要的指令，挪进带路径的规则 | 文件越长越吃上下文，遵循度越低；`@` 导入只是整理长文件，不降成本 |
| 结构 | 相关指令归到 Markdown 标题和列表下 | 分好组的段落比密集的大段好遵循 |
| 一致 | 定期检查 CLAUDE.md、子目录 CLAUDE.md、`.claude/rules/`，删过期和矛盾的条目 | 两条指令互相矛盾时，Claude 可能随机跟一条 |
| 放对层 | 项目文件写项目级标准，不写个人偏好；全局文件只留放之四海的偏好：回答风格、提交格式、个人约定 | 项目文件随版本控制给全团队用；`~/.claude/CLAUDE.md` 和项目 CLAUDE.md 冲突时，Claude 可能跟任一方 |

**让 Claude 替你审计**：

```text
/doctor prompt-audit
```

它找三类问题：写给旧模型看的指令、引用了不存在的文件或命令、互相矛盾的文件。给你一份带修改建议的报告；你开口让它改之前，文件一个字都不动。默认覆盖 CLAUDE.md、CLAUDE.local.md、AGENTS.md，以及 `.claude/` 和 `~/.claude/` 下的规则、skills、commands、subagents、输出风格。只审一处就带上路径：

```text
/doctor prompt-audit .claude/skills/deploy
```

> 两个前提：需要 CC v2.1.283 或更高；审计通过内置的 `/claude-api` skill 运行，这个 skill 在 `skillOverrides` 里被关掉、或设了 `disableBundledSkills` 时用不了。上轮还记录过 `/doctor` 会主动给入库的 CLAUDE.md 提瘦身建议（v2.1.206+，砍掉能从代码推导的部分）〔未重核〕。

## ⑥ `@` 导入：拆文件，但不省 token

在 CLAUDE.md 里写 `@path/to/import`，CC 把那个文件展开，和引用它的 CLAUDE.md 一起加载进上下文。

```text
See @README for project overview and @package.json for available npm commands for this project.

# Additional Instructions
- git workflow @docs/git-instructions.md
```

| 规则 | 内容 |
|---|---|
| 路径基准 | 相对、绝对路径都行。相对路径以**包含这条导入的那个文件**为基准，不是工作目录 |
| 嵌套深度 | 被导入的文件还能再导入别的文件，**最多 4 跳** |
| 路径带空格 | 每个空格前加反斜杠：`- API conventions @Design\ Docs/api-conventions.md`。不加的话路径在第一个空格处截断；**给路径加引号则根本不会被导入** |
| 反引号豁免 | 导入解析跳过 Markdown 行内代码和围栏代码块。写 `` `@README` `` 保持字面；反引号外的 `@README` 才会导入 |
| 成本 | 被导入的文件是跟着 CLAUDE.md 一起加载的——**导入帮你整理，不省 token**。要省 token 用带路径的规则 |

**外部导入有审批弹窗**（官方 WARNING）：项目级记忆文件里的导入，路径解析到工作目录**之外**（比如指向主目录）就是「外部导入」。第一次在一个项目里遇到，CC 弹确认框列出文件；你拒绝，这些导入保持停用，弹窗不再出现。这是为了防别人提交到共享项目里的文件。用户级文件（`~/.claude/CLAUDE.md`、`~/.claude/rules/`）是你自己写的，导入默认信任、不弹窗——Cowork 会话除外，见下。

同一仓库多个 worktree 时的技巧：gitignored 的 `CLAUDE.local.md` 只存在于创建它的那个 worktree。想让个人偏好跨 worktree 生效，改成从主目录导入：

```text
# Individual Preferences
- @~/.claude/my-project-instructions.md
```

**Cowork 会话（桌面端）下规则更严**，三样东西会被跳过、其余照常加载：

- 用户级文件里解析到会话工作目录**之外**的导入；
- 本身是符号链接或硬链接的 `~/.claude/CLAUDE.md`；
- 指向工作目录之外的 `~/.claude/rules/` 目录或规则文件的符号链接。

## ⑦ `.claude/rules/`：模块化与路径规则

```text
your-project/
├── .claude/
│   ├── CLAUDE.md           # Main project instructions
│   └── rules/
│       ├── code-style.md   # Code style guidelines
│       ├── testing.md      # Testing conventions
│       └── security.md     # Security requirements
```

| 规则 | 内容 |
|---|---|
| 怎么放 | 每个文件一个主题，文件名说清内容（`testing.md`、`api-design.md`）。所有 `.md` 文件递归发现，可以按 `frontend/`、`backend/` 分子目录 |
| 不带 `paths:` | 启动时加载，优先级和 `.claude/CLAUDE.md` 相同——每个会话都在上下文里 |
| 带 `paths:` | 只在 Claude 读、写、改匹配文件时加载，见下 |
| 本质 | 和 CLAUDE.md 一样是指导，CC 不强制。要强制用 hooks 或 permissions |
| `--setting-sources` | 排除 `project` 时项目规则全部跳过。v2.1.211 之前有个漏洞：按需加载的规则（带路径的、嵌套在子目录 `.claude/rules/` 里的）即使排除了 `project` 也照样加载 |

> 官方提醒：规则要么每个会话都在上下文里，要么在打开匹配文件时进来。任务专属、不必常驻的指令用 skill，它只在你调用或 Claude 判断与提示相关时才加载。

**路径规则**：YAML frontmatter 里写 `paths`，规则只对匹配的文件生效：

```markdown
---
paths:
  - "src/api/**/*.ts"
---

- API handlers live in `src/api/handlers/`.
```

带路径的规则是真正省 token 的那个：Claude 读写到 `src/api/` 下的 TypeScript 文件时，规则才跟着进上下文。代价是压缩后它会被摘要掉（见⑬）。

上轮记录〔未重核〕：`~/.claude/rules/` 里的规则对所有项目生效，用户级先加载、项目级优先级更高。

## ⑧ AGENTS.md：别家 agent 的文件，CC 也能读

旧文这里写的是「CC 只读 `CLAUDE.md`，不读 `AGENTS.md`」——**这条已经过时**。现行官方文档三处写法一致：

- memory 页开头：仓库用 `AGENTS.md` 的话，Claude **可以读它来代替 `CLAUDE.md`**；
- 作用域表：项目指令一栏写的是「`./AGENTS.md` 什么时候代替、什么时候与 `./CLAUDE.md` 并存，见 AGENTS.md 一节」；
- claude-directory 页：`AGENTS.md` 可在项目根、`.claude/` 或任意目录，是写给 AI 编码 agent 的项目指令，CC 可以加载它代替 `CLAUDE.md`。

所以已有 `AGENTS.md` 的仓库，先别急着改造：开个会话跑 `/context all`，看 Memory files 里有没有它。没有，再用下面的兜底写法。「代替」还是「并存」的判定细则在 memory 页的 AGENTS.md 一节，本轮该节没对到原文〔未重核〕。

| 兜底写法 | 怎么做 | 注意 |
|---|---|---|
| 显式导入 | 建 `CLAUDE.md`，第一行写 `@AGENTS.md`，下方可以追加 CC 专属段落 | 走的是⑥的导入机制 |
| 符号链接 | `ln -s AGENTS.md CLAUDE.md` | Windows 上建符号链接要管理员权限或开发者模式，建议改用导入 |

从别的工具迁过来〔未重核，上轮口径〕：`/init` 会读 Cursor 规则（`.cursor/rules/` 或 `.cursorrules`）和 Copilot 规则（`.github/copilot-instructions.md`）并融进生成的 CLAUDE.md；设了 `CLAUDE_CODE_NEW_INIT=1` 额外读 `AGENTS.md`、`.devin/rules/`、`.windsurf/rules/` 或 `.windsurfrules`、`.clinerules`。整体搬家用 `/import`（v2.1.213+）：把其他 agent 的指令文件一次性追加到对应的 CLAUDE.md，顺带迁 MCP、commands、subagents、skills。

## ⑨ 自动记忆（auto memory，CC v2.1.59+）

你不用动笔，CC 自己跨会话记的笔记。

> 对照 [code.claude.com/docs/zh-CN/memory](https://code.claude.com/docs/zh-CN/memory) 核实，核实日期 2026-08-27；2026-11-24 对照官方 en/memory 复核。本节的存储结构、索引上限、subagent 记忆、与 CLAUDE.md 的分工已核；类型表与开关沿用上轮。

**是什么**：你在对话里更正 Claude（「用 pnpm 别用 npm」「API 测试要先起 Redis」），Claude 把这些存成 Markdown 笔记，下次会话自动加载。**默认开启**。官方给它分了四类（记在文件 frontmatter 的 `type` 字段）〔未重核〕：

| type | 记什么 |
|---|---|
| `user` | 你的角色、专业背景、工作偏好 |
| `feedback` | 你给过的纠正、你认可的做法 |
| `project` | 进行中的工作、截止时间、代码和 git 史里推导不出的决策 |
| `reference` | 项目外信息的位置（issue 追踪器、看板地址等） |

它不重复记能从代码库推导的东西（架构、文件路径、调试修复）和 CLAUDE.md 里已写的内容；也不是每次会话都写——只记未来会用得上的。

**和 CLAUDE.md 的分工**：

| 维度 | CLAUDE.md 文件 | 自动记忆 |
|---|---|---|
| **谁写** | 你 | Claude |
| **内容** | 指令、规则 | 学到的东西和模式 |
| **范围** | 项目、用户或组织 | 每个仓库一份，worktree 之间共享 |
| **加载到** | 每个会话 | 开着自动记忆的会话；只加载 `MEMORY.md` 前 **200 行或 25 KB** |
| **用途** | 编码标准、工作流、项目架构 | 你的偏好、你给的纠正、Claude 无法从代码推导的项目背景 |

### 自动记忆机制：一条笔记的一生

```text
~/.claude/projects/<project>/memory/
├── MEMORY.md          # 索引：前 200 行 / 25 KB 每会话加载
├── user_role.md       # 主题文件：启动时不加载，相关任务出现时 Claude 才 Read
├── debugging.md       # Claude 自己拆分，保持 MEMORY.md 简洁
└── ...                # 任何它创建的主题文件
```

| 阶段 | 发生什么 | 边界 |
|---|---|---|
| 1. 触发 | 你在对话里纠正它、表达偏好 | 能从代码推导的、CLAUDE.md 已写的，它不记 |
| 2. 落盘 | 每条记忆写进**自己的主题文件**，文件名由 Claude 挑；同时在 `MEMORY.md` 里登记一条指向它的索引 | 目录按**仓库路径**分，同仓库的 worktree 和子目录共用一份 |
| 3. 启动加载 | 自动记忆开着时，只加载 `MEMORY.md` 的前 200 行、上限 25 KB | 主题文件此刻不加载 |
| 4. 按需读取 | 相关任务出现时，Claude 再去 Read 主题文件 | 索引写得清不清，决定它找不找得到 |
| 5. 压缩后 | 自动记忆从磁盘重新注入 | 整体的压缩保留规则见 [02-组件总览](./02-组件总览.md) |

这套「索引常驻、正文按需」的设计，和 CLAUDE.md「全文常驻」正好相反：CLAUDE.md 越长越贵；自动记忆的正文再长，常驻成本也卡在 200 行 / 25 KB。索引文件你可以改、可以删。

**Subagent 也能有自己的自动记忆**，在 subagent 的 frontmatter 里开：

| 写法 | 存哪 | 范围 |
|---|---|---|
| `memory: project` | `.claude/agent-memory/<agent-name>/MEMORY.md` | 这个项目内 |
| `memory: user` | `~/.claude/agent-memory/` | 你的所有项目 |

subagent 运行时，它自己那份 `MEMORY.md` 的前 200 行、上限 25 KB 被加载进它的 system prompt；它自己读写这份文件，和主会话的自动记忆是分开的。两种都要求自动记忆开着。

**怎么审计 / 编辑**：所有文件都是纯 Markdown，可以直接读、改、删。说「记住 X」→进自动记忆；说「加到 CLAUDE.md」→进 CLAUDE.md。`/memory` 命令列出所有加载的记忆文件、切换自动记忆开关、打开记忆文件夹〔未重核〕。

会话里临时想记一条，还有 `#` 快捷记忆〔未重核〕：在输入框里以 `#` 开头打一行字，CC 让你选存进哪一份记忆文件，确认后追加进去。本轮 memory 页缓存没覆盖到它的原文，以官方为准。

## ⑩ 关掉记忆的全部开关

| 想关掉什么 | 手段 | 生效范围 | 核对 |
|---|---|---|---|
| 自动记忆（会话内） | `/memory` 面板里切换 | 当前会话 | 〔未重核〕 |
| 自动记忆（设置） | `settings.json` 里 `"autoMemoryEnabled": false` | 项目 / 用户 | 〔未重核〕 |
| 自动记忆（环境变量） | `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` | 环境 | 〔未重核〕 |
| 自动记忆存哪 | `"autoMemoryDirectory": "~/my-dir"`（须绝对路径或 `~/` 开头；项目级设置需先通过工作区信任对话框） | 项目 / 用户 | 〔未重核〕 |
| 项目规则 | `--setting-sources` 里排除 `project` | 这次启动 | 已核 |
| `CLAUDE.local.md` | `--setting-sources` 里排除 `local` | 这次启动 | 已核 |
| `--add-dir` 目录的记忆 | 默认就是不加载；要开才设 `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1` | 这次启动，或写进 `env` 块 | 已核 |

最后一列标〔未重核〕的四行，官方 memory 页确实有「Enable or disable auto memory」一节，只是本轮没拿到正文；机制上记一条就够：**自动记忆默认开着，关它的开关按「会话 → 设置 → 环境」从窄到宽。**

## ⑪ 四家项目记忆文件对照

同一个仓库给多个 agent 用，先知道各家的「项目记忆文件」叫什么：

| | Claude Code | Codex | OpenCode | Gemini CLI |
|---|---|---|---|---|
| 项目记忆文件 | `CLAUDE.md`；仓库有 `AGENTS.md` 时可直接读它代替 | `AGENTS.md` | `AGENTS.md` | `GEMINI.md` |
| 在 Claude Code 里怎么复用 | — | 可直接读（代替 `CLAUDE.md`） | 可直接读（代替 `CLAUDE.md`） | `@GEMINI.md` 导入 |
| 详解 | 本文 | [Codex · AGENTS 与记忆](../codex/04-AGENTS与记忆.md) | [OpenCode · AGENTS](../opencode/03-AGENTS.md) | [Gemini CLI · GEMINI 与记忆](../gemini-cli/02-GEMINI与记忆.md) |

> 本轮只重核了 Claude Code 一列；另外三列的文件名取自各自篇目的标题，作用域和加载顺序没有逐项核对，以各篇为准。记忆该写什么、不该写什么的设计方法，见 [prompt工程 · CLAUDE.md 与记忆设计](../prompt工程/02-CLAUDE.md与记忆设计.md)。

## ⑫ 决策指引：一条规则该放哪

| 这条内容… | 放哪 | 理由 |
|---|---|---|
| 每个会话都成立的事实 | CLAUDE.md | 启动全文加载 |
| 只对某类文件成立 | 带 `paths:` 的规则 | 按需加载，真省 token |
| 按主题拆文件，但每个会话都要 | 不带 `paths:` 的规则 | 启动加载，和 `.claude/CLAUDE.md` 同优先级 |
| 多步骤流程、参考资料 | Skill | 调用或相关时才加载 |
| 一次性的要求 | 直接对话 | 不值得占常驻上下文 |
| Claude 从你的纠正中学到的东西 | 自动记忆 | 它自己写，你审计 |
| 每次都必须发生的动作 | PreToolUse hook | 上下文不是配置，hook 才是硬约束 |
| 系统提示词级别的指令 | `--append-system-prompt` | 每次启动都要传，适合脚本〔未重核〕 |
| 个人偏好，不想进 git | `CLAUDE.local.md` | 加进 `.gitignore` |
| 多个 worktree 共用的个人偏好 | `CLAUDE.md` 里导入 `@~/.claude/...` | `CLAUDE.local.md` 只在创建它的 worktree 里 |
| 长文件想拆着维护 | `@` 导入 | 整理用，不省 token |

**三条「别」**：

- 别把个人偏好写进项目 CLAUDE.md——它随版本控制给全团队。
- 别把个人 token、真实密钥写进任何记忆文件——那是给 AI 读的，等于明文外泄。
- 别指望 CLAUDE.md 或自动记忆「强制」任何事。

## ⑬ 踩坑 / 注意

1. **改了 CLAUDE.md，当前会话没反应**
   原因：CLAUDE.md 属于请求里的「项目上下文」层，这一层只在会话启动、或 `/clear`、`/compact` 之后才更新。
   解法：`/clear`，或新开一个会话。

2. **带 `paths:` 的规则「压缩后失效」**
   原因：它是在 Claude 读写触发文件时进消息历史的，压缩时和对话一起被摘要掉。
   解法：要跨压缩保留，去掉 `paths:`，或挪到项目根 CLAUDE.md。

3. **导入没生效，或导入了不该导入的**
   原因：路径带空格没加反斜杠；或给路径加了引号（加了引号就不导入）；或项目级文件里的导入指向工作目录外，被审批弹窗拒绝过一次——之后永久停用，不再问。
   解法：对照⑥的规则表逐条查；Cowork 会话下还有三条更严的跳过规则。

4. **`MEMORY.md` 越写越长**〔未重核〕
   原因：200 行 / 25 KB 上限只对 `MEMORY.md`；超限时写入仍成功，但 CC 会报错要求它重写索引，超出部分下次加载直接被丢。
   解法：细节留在主题文件里，`MEMORY.md` 只放索引。

5. **换了台机器，Claude「不记得」了**〔未重核〕
   原因：自动记忆是机器本地的，不跨机器 / 云同步，不进 git，也不参与 `cleanupPeriodDays` 的过期清扫，一直留到你或 Claude 删它。
   解法：要随仓库走的知识写进 CLAUDE.md。

6. **主会话的记忆没带进 subagent**〔未重核〕
   原因：主会话的自动记忆不喂给 subagent（fork 继承会话的除外）。
   解法：需要长期记忆的 subagent，在它的 frontmatter 里开 `memory: project` 或 `memory: user`。

7. **以为写了「提交前必跑 lint」就会执行**
   原因：CLAUDE.md 和自动记忆是上下文，不是配置。
   解法：写 PreToolUse hook，见 [07-Hooks](./07-Hooks.md)。

8. **`--add-dir` 加了目录，那边的 CLAUDE.md 没加载**
   解法：设 `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1`；注意带 `paths` 的规则不在加载之列。

9. **排除了 `project`，规则还在加载**
   原因：v2.1.211 之前的版本，按需加载的规则不受 `--setting-sources` 排除的影响。
   解法：升级到 v2.1.211 或更高。

10. **`/doctor prompt-audit` 用不了**
    原因：CC 低于 v2.1.283；或内置的 `/claude-api` skill 被关（`skillOverrides`、`disableBundledSkills`）。
    解法：升级；或把那个 skill 打开。

> 完整规则（写作技巧、`@path` 引入、`.claude/rules/` 路径作用域、`/memory` 编辑命令）见 [`12-命令速查表.md` 第 3 节](./12-命令速查表.md#3-claudemd项目记忆)。

## 参考来源

- [How Claude remembers your project（memory）](https://code.claude.com/docs/en/memory)（2026-11-23 抓取，2026-11-24 复核；中文版 https://code.claude.com/docs/zh-CN/memory 上轮核实于 2026-08-27）
- [Explore the .claude directory](https://code.claude.com/docs/en/claude-directory)（记忆与规则文件的加载时机；2026-11-23）
- [Explore the context window](https://code.claude.com/docs/en/context-window)（压缩后什么保留；2026-11-23）
- [How Claude Code uses prompt caching](https://code.claude.com/docs/en/prompt-caching)（项目上下文层何时更新；2026-11-23）

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
