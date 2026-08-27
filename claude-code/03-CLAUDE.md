# CLAUDE.md（项目记忆）

> 一份 Markdown 文件，把项目规则、构建命令、约定告诉 AI，CC 每次开会话都自动读它——给 AI 的「入职手册」。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md) | 安装见 [01-安装与配置](./01-安装与配置.md)
>
> 对照 [code.claude.com/docs/zh-CN/memory](https://code.claude.com/docs/zh-CN/memory) 核实，核实日期 2026-07-08；CC 版本以官方为准。

**① 一句话**：你写一份 Markdown 文件，把项目规则、构建命令、约定告诉 AI，CC 每次开会话都自动读它，相当于给 AI 一份「入职手册」。

**② 为什么需要**：CC 每次会话都是从零开始的上下文，不记得你上次说过的事。CC 有**两套互补的记忆系统**（都在每次对话开始时加载）：

- **`CLAUDE.md` 文件**——**你**写给 Claude 的指令（编码标准、工作流、项目架构）。
- **自动记忆（autoMemory）**——**Claude 自己**记的笔记（构建命令、调试心得、它发现的偏好）。详见下文「⑥ 自动记忆」。

没有 `CLAUDE.md`，你每次都得重新解释「我们用 pnpm 不用 npm」「测试要跑 `nx test` 不是 `npm test`」。

**③ 第一次怎么用**：

```bash
cd /path/to/your/project
claude
# 在 CC 里直接输入：
/init
```

`/init` 会让 CC 扫你的代码库，自动生成一份起始 `CLAUDE.md`（含构建命令、测试命令、项目约定）。生成后你按需修改即可。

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

**④ 加载优先级（高 → 低）**——CC 从当前目录**向上遍历**目录树，把沿途每个目录的 `CLAUDE.md`/`CLAUDE.local.md` **全部拼接**进上下文（不是覆盖），靠工作目录近的最后读：

| 作用域 | 路径 | 用途 | 是否进 Git |
|---|---|---|---|
| 企业策略（managed） | macOS：`/Library/Application Support/ClaudeCode/CLAUDE.md`<br>Linux/WSL：`/etc/claude-code/CLAUDE.md`<br>Windows：`C:\Program Files\ClaudeCode\CLAUDE.md`<br>或在 `managed-settings.json` 写 `claudeMd` 键内联 | 组织级强制规则（仅由 IT/DevOps 管，个人设置里写 `claudeMd` 无效） | 由 IT 管 |
| 用户全局 | `~/.claude/CLAUDE.md` | 跨项目个人习惯 | 否 |
| 项目共享 | `./CLAUDE.md` 或 `./.claude/CLAUDE.md` | 团队共享规则 | 是 |
| 项目本地 | `./CLAUDE.local.md` | 个人项目偏好（加 `.gitignore`） | 否 |

> **monorepo 跳过无关团队文件**：在 `.claude/settings.local.json` 配 `claudeMdExcludes`（glob 模式匹配**绝对路径**），如 `"claudeMdExcludes": ["**/other-team/.claude/rules/**"]`。托管策略级的 `CLAUDE.md` 不能被排除——组织指令永远生效。

> 启动时 `claude` 后输入 `# 文字` 可临时往本次会话追加一条记忆，不持久化。父目录链上的 `CLAUDE.md` 启动时全量加载，子目录的在 Claude 读到那些目录里的文件时按需加载。**块级 HTML 注释**（`<!-- maintainer notes -->`）在注入 Claude 上下文前会被剥离（给人类留笔记不耗 token；代码块内的注释保留）。`--add-dir` 引入的外部目录默认不加载记忆，需设 `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1`。

**⑤ 踩坑 / 注意**：

- **不要塞临时需求**——CLAUDE.md 写稳定长期信息（项目结构、构建命令、约定），临时任务用对话或 Skill。记忆越写越多反而稀释 AI 注意力，建议控制在 **200 行以内**，越精简 AI 越听。（CLAUDE.md 是上下文不是强制配置，越具体简洁遵循度越高；想强制作某动作请写 hook。）
- **`@path` 引入外部文件**：在 CLAUDE.md 里写 `@docs/api-conventions.md`，CC 启动时把那个文件展开并一起读进来（支持相对/绝对路径，相对路径以**当前文件所在目录**为基准）。导入可**递归嵌套，最多 4 跳**。适合把详细规范拆出去，主文件保持精简。注意：导入的文件**仍然进启动上下文**，所以拆导入不省 token，要省 token 用路径作用域规则。
- **反引号豁免**：写 `` `@README` ``（包在反引号里）保持字面、不会触发导入；只有反引号外的 `@README` 才会导入。
- **`.claude/rules/*.md` 模块化规则**：把规则拆成多个文件（`testing.md`、`security.md`），可加 `paths` frontmatter 限定只对匹配文件生效（如只对 `src/api/**/*.ts` 加载 API 规则），**只在处理匹配文件时加载**，真正省 token。`~/.claude/rules/` 里的规则对所有项目生效（用户级先加载，项目级优先级更高）。
- **AGENTS.md 兼容**：CC **只读 `CLAUDE.md`，不读 `AGENTS.md`**。已有 `AGENTS.md` 的仓库，建一个 `CLAUDE.md` 第一行写 `@AGENTS.md` 引入即可（可在下方追加 CC 专属段）；或做符号链接 `ln -s AGENTS.md CLAUDE.md`（Windows 符号链接要管理员权限，建议改用 `@AGENTS.md`）。`/init` 也会读 `.cursorrules`、`.devin/rules/`、`.windsurfrules` 等其他工具配置并合并。
- **个人 token / 真实密钥绝不写 CLAUDE.md**，那是给 AI 读的，等于明文外泄。

> **最佳实践**：全局记忆写「我的通用偏好」（中文回答、不主动删库），项目记忆写「这个团队的规则」（构建命令、模块边界），本地记忆写「只对我自己有效的偏好」（个人快捷路径）。三层分清，AI 行为才稳定。

**⑥ 自动记忆（autoMemory，CC v2.1.59+）**——你不用动笔，CC 自己跨会话记的笔记。

> 对照 [code.claude.com/docs/zh-CN/memory](https://code.claude.com/docs/zh-CN/memory) 核实，核实日期 2026-07-08。

**是什么**：你在对话里更正 Claude（「用 pnpm 别用 npm」「API 测试要先起 Redis」），CC 自己把这些**构建命令、调试心得、它发现的偏好**存成 Markdown 笔记，下次会话自动加载。**默认开启**。

**和 CLAUDE.md 的对比**（两套互补系统，都在每次对话开始时加载）：

| 维度 | CLAUDE.md 文件 | 自动记忆（autoMemory） |
|---|---|---|
| **谁写** | 你手写 | Claude 自己记 |
| **内容** | 指令、规则（编码标准、工作流、架构） | 学到的模式（构建命令、调试心得、它发现的偏好） |
| **范围** | 项目级 / 用户级 / 组织级 | 每个 git 仓库一棵记忆树（worktrees 共享） |
| **加载到** | 每个会话（完整加载，无长度上限） | 每个会话（`MEMORY.md` 前 **200 行或 25KB**，先到者为准） |
| **存储** | 项目根或 `~/.claude/` | `~/.claude/projects/<project>/memory/`（机器本地，不跨机同步） |
| **用途** | 你告诉它「该怎么做」 | 它自己记「原来该这么做」 |

**存储结构**（`<project>` 来自 git 仓库路径，同仓库的 worktrees/子目录共享一份）：

```
~/.claude/projects/<project>/memory/
├── MEMORY.md          # 索引：前 200 行/25KB 每会话加载
├── debugging.md       # 主题文件：启动时不加载，Claude 按需 Read
├── api-conventions.md # Claude 自己拆分，保持 MEMORY.md 简洁
└── ...                # 任何它创建的主题文件
```

**开关 / 配置**：

| 手段 | 作用 |
|---|---|
| `/memory` 面板里切换 | 会话内开关自动记忆 |
| `settings.json` → `"autoMemoryEnabled": false` | 项目/用户级关掉 |
| `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1`（env） | 环境变量关掉 |
| `"autoMemoryDirectory": "~/my-dir"`（settings.json） | 自定义存储路径（须绝对路径或 `~/` 开头；项目级设置需先通过工作区信任对话框） |

**怎么审计 / 编辑**：`/memory` 命令列出所有加载的记忆文件 + 开关自动记忆 + 打开记忆文件夹。所有文件都是纯 Markdown，可直接读/改/删。说「记住 X」→进自动记忆；说「加到 CLAUDE.md」→进 CLAUDE.md。

**Subagent 也能有自己的自动记忆**（见 subagent 配置）。

**踩坑 / 注意**：
- 200 行/25KB 上限**只对 `MEMORY.md`**；CLAUDE.md 无论多长都完整加载（但太长会降低遵循度）。
- 自动记忆是**机器本地**的，不跨机器/云同步，不进 git。
- `/compact` 后**项目根 CLAUDE.md 会从磁盘重新注入**（子目录的不会自动重注入，要等 Claude 再次读那目录的文件才重载）。
- 要**强制某个动作**（如提交前必跑 lint）——别指望 CLAUDE.md 或自动记忆，那是「上下文不是配置」；写 PreToolUse hook 才是硬约束。

> **最佳实践**：全局记忆写「我的通用偏好」（中文回答、不主动删库），项目记忆写「这个团队的规则」（构建命令、模块边界），本地记忆写「只对我自己有效的偏好」（个人快捷路径）。三层分清，AI 行为才稳定。
>
> 完整规则（写作技巧、`@path` 引入、`.claude/rules/` 路径作用域、`/memory` 编辑命令）见 [`12-命令速查表.md` 第 3 节](./12-命令速查表.md#3-claudemd项目记忆)。
