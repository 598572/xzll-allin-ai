# Skills 与自定义命令：把「怎么做一件事」从聊天里搬出来

> 对照 [geminicli.com/docs](https://geminicli.com/docs) 与官方仓库 google-gemini/gemini-cli 核实，核实日期 **2026-11-24**；版本以官方为准。

技能和自定义命令解决同一个问题：把反复打的提示词固化下来，一次写好、到处复用。区别在触发方式和能带的资源——技能是一整个目录，带脚本、参考文件和模板，由模型按需激活；自定义命令是一个 TOML 文件，你敲斜杠才触发。这一章先把技能讲透，再讲命令，最后给一张「什么时候用哪个」的表。

## 1. 先分清三样东西

| | GEMINI.md | 技能 | 自定义命令 |
|---|---|---|---|
| 加载时机 | 常驻 | 会话开始只注入名字和描述，任务匹配时才加载正文 | 你敲命令时才加载 |
| 内容 | 工作区级的背景信息 | 指令，加脚本、参考文件、模板 | 一段提示词，可带 shell 注入和文件注入 |
| 上下文开销 | 一直在 | 未触发时只有元数据 | 只在调用时占用 |
| 适合 | 项目约定、通用背景 | 可复用的专业流程 | 高频提示词的快捷方式 |

官方的定位说得很直白：GEMINI.md 是「持久的工作区级背景」，技能是「按需的专业能力」。放错了地方的信号也明显：GEMINI.md 里写了一大段「发布流程」却只在每月一次的场景用到，那就是技能；某个技能只有三句话、每次都要你主动喊，那就是命令。

GEMINI.md 的写法见 [GEMINI 与记忆](./02-GEMINI与记忆.md)。

## 2. 技能怎么运转：五步

```text
会话开始
  1 Discovery   扫描四个层级，把所有已启用技能的名字和描述注入系统提示词
  2 Activation  模型发现任务匹配某个技能的 description，调用 activate_skill 工具
  3 Consent     界面弹出确认：技能名、用途、它将获得访问权的目录
  4 Injection   你批准后，SKILL.md 正文和目录结构进入对话历史，技能目录加入允许路径
  5 Execution   模型带着这份专业指引继续干活
```

三个要点：

- **激活是一次工具调用**，不是模型自己去读文件。`activate_skill` 只有一个参数 `name`（枚举，必填），例如 `code-reviewer`、`pr-creator`、`docs-writer`。这个工具只由 agent 使用，你无法手动调用。
- **每次触发都要你同意。** 你同意的不只是「用这套指令」，还有「读这个目录」：技能目录会加进 agent 的允许文件路径。
- 模型被要求在合理范围内优先遵循技能里的流程指引。

## 3. 技能放哪：发现层级与优先级

| 优先级（低 → 高） | 层级 | 位置 | 说明 |
|---|---|---|---|
| 1 | 内置 | 随 CLI 自带 | 提供基础能力，官方注明「已预先批准」 |
| 2 | 扩展 | 已安装的扩展内 | 见 [MCP、Extensions 与 Hooks](./05-MCP-Extensions与Hooks.md) |
| 3 | 用户 | `~/.gemini/skills/`，或别名 `~/.agents/skills/` | 所有项目可用 |
| 4 | 工作区 | `.gemini/skills/`，或别名 `.agents/skills/` | 项目专属，随版本控制共享给团队 |

同名规则两条：不同层级同名，取优先级高的；同一层级内，`.agents/skills/` 别名压过 `.gemini/skills/`。

`.agents/skills/` 是官方为互操作留的路径：遵循 Agent Skills 开放标准的其他 AI 工具也能读它。技能本身也基于这个开放标准——一个自包含的目录，把指令和资源打包成一项可被发现的能力。

会话内管理：

| 命令 | 作用 |
|---|---|
| `/skills list [all] [nodesc]` | 列出已发现的技能；`all` 含内置，`nodesc` 隐藏描述 |
| `/skills link <path> [--scope user\|workspace]` | 链接本地目录里的技能 |
| `/skills disable <name>` | 禁用某个技能 |
| `/skills enable <name>` | 重新启用 |
| `/skills reload`（或 `/skills refresh`） | 不重启 CLI，重新扫描所有层级 |

`/skills disable` 和 `/skills enable` 默认作用于 `user` 作用域，要管工作区的技能得加 `--scope workspace`。直接输 `/skills` 也能确认技能有没有被正确加载。

终端里管理：

```bash
gemini skills list --all
gemini skills install https://github.com/user/repo.git --consent
gemini skills uninstall my-skill --scope workspace
gemini skills link ./path/to/my-skill
```

| 选项 | 取值 | 说明 |
|---|---|---|
| `--scope` | `user`（默认）或 `workspace` | 装到用户级还是当前项目 |
| `--path` | 子目录路径 | 仓库里放技能的子目录 |
| `--consent` | 无 | 确认安全风险，跳过安装时的交互确认 |

## 4. SKILL.md：格式与元数据

`SKILL.md` 是技能里唯一必需的文件。官方推荐的结构：

| 路径 | 必需 | 放什么 |
|---|---|---|
| `SKILL.md` | 是 | YAML frontmatter 元数据，加正文指令 |
| `scripts/` | 否 | 可执行脚本，Node.js、Python 等都行 |
| `references/` | 否 | 按需加载的静态文档、schema、示例 |
| `assets/` | 否 | 模板等不可执行的资源 |

技能被激活后，模型获得整个目录的访问权，你可以让它用上这些文件夹里的工具和文件。

frontmatter 只有两个字段：

| 字段 | 说明 |
|---|---|
| `name` | 唯一标识，应与目录名一致 |
| `description` | **最关键的一项。** 模型靠它判断何时使用技能。写清技能处理的任务，以及应该触发它的关键词 |

`description` 是模型激活技能前唯一能看到的信息。写含糊的后果不是「用得不好」，而是「根本不用」或者「动不动就用」。怎么写在第 8 节逐条讲。

## 5. 渐进披露：三层加载

| 层级 | 内容 | 何时加载 | 体量 |
|---|---|---|---|
| 1 | 元数据：`name` + `description` | 始终在上下文里 | 约 100 词 |
| 2 | `SKILL.md` 正文 | 技能触发之后 | 少于 5k 词 |
| 3 | 打包的资源 | 模型需要时 | 不预先加载 |

算一笔账：装 20 个技能，常驻成本是 20 份元数据；同样的内容全塞进 GEMINI.md，就是 20 份全文。这正是技能能「维护一个庞大的专业能力库而不挤占上下文窗口」的原因。反过来，`description` 也别写成小作文，它每个会话都在。

## 6. 触发：隐式为主

**隐式触发**是官方写明的路径：模型识别出任务匹配某个已发现的技能，就请求激活。示例里那句「Can you review index.js」触发了 `code-reviewer`，靠的就是 `description` 里写了「当用户要求 review 代码或 PR 时使用」。

**显式触发要说明白（存疑）：** 本章所据的官方资料里没有给出用户手动触发技能的专门语法，`activate_skill` 也只由 agent 调用。能核实的显式做法只有一种——在提示里直接点名要用哪个技能，让模型去激活。是否另有斜杠形式的调用方式，资料没有写，以官方为准。

## 7. 从零做一个技能

### 方式一：让 CLI 帮你做

最快的办法是用内置的 `skill-creator` 元技能，它会引导你设计、搭脚手架、校验。直接对 Gemini CLI 提要求：

> Create a new skill called 'code-reviewer' that analyzes local files for common errors and style violations.

它会生成一个新目录、一份带 YAML frontmatter（`name` 和 `description`）的 `SKILL.md`，以及标准的资源目录 `scripts/`、`references/`、`assets/`。这个例子的产物在 `.gemini/skills/code-reviewer/`。

### 方式二：手工做

**第 1 步，建目录。**

```bash
mkdir -p .gemini/skills/code-reviewer/scripts
```

**第 2 步，写 `SKILL.md`。** 路径是 `.gemini/skills/code-reviewer/SKILL.md`：

```markdown
---
name: code-reviewer
description:
  Expertise in reviewing code changes for correctness, security, and style. Use
  when the user asks to "review" their code or a PR.
---

# Code Reviewer Instructions

You act as a senior software engineer specialized in code quality. When this
skill is active, you MUST:

1. **Analyze**: Review the provided code for logical errors, security
   vulnerabilities, and style violations.
2. **Review**: Use the bundled `scripts/review.js` utility to perform an
   automated check.
3. **Feedback**: Provide constructive feedback, clearly distinguishing between
   critical issues and minor improvements.
```

注意 `description` 的写法：先说擅长什么，再说「什么时候用」，并带上 `review`、`PR` 这样的触发词。

**第 3 步，加脚本。** 路径是 `.gemini/skills/code-reviewer/scripts/review.js`：

```javascript
const file = process.argv[2];

if (!file) {
  console.error('Usage: node review.js <file>');
  process.exit(1);
}

console.log(`Reviewing ${file}...`);
setTimeout(() => {
  console.log(`Result: Success (No major issues found in ${file})`);
}, 500);
```

这是官方示例里的占位逻辑。换成你自己的检查脚本时守住两条：输入从参数里拿，不把路径写死；输出给模型看的简短结论，不打印大段堆栈。

**第 4 步，加参考文件（可选）。** 官方示例到脚本为止。按最佳实践「把详细的参考资料、schema 和示例挪到 `references/` 下的单独文件里」，我把判定标准拆出来，放在 `.gemini/skills/code-reviewer/references/severity.md`：

```markdown
# 严重度定义

## Critical
- 可能造成数据丢失或安全漏洞
- 阻塞发布

## Minor
- 命名、格式、可读性
- 不影响行为的重构建议
```

然后在 `SKILL.md` 正文里加一句「判定严重度时参考 `references/severity.md`」。正文保持简短，细节按需加载。

**第 5 步，测试。** Gemini CLI 会自动发现 `.gemini/skills` 下的技能。开一个新会话，问一句能触发 `description` 的话，比如「Can you review index.js」。模型识别出请求匹配 `code-reviewer`，请求激活；你批准后，它会执行打包的脚本：

```bash
node .gemini/skills/code-reviewer/scripts/review.js index.js
```

想确认技能加载了没有，输 `/skills`。

**第 6 步，分享。** 三条路：工作区技能，把 `.gemini/skills/` 提交进项目仓库；打进 Gemini CLI 扩展；或把技能目录做成独立 Git 仓库，别人用 `gemini skills install <url>` 安装。

## 8. 官方最佳实践，逐条落地

### 8.1 为「被发现」而设计

`description` 是模型激活前唯一的信息，三条要求：

| 要求 | 官方给的关键词或写法 |
|---|---|
| 具体：带上用户提示里可能出现的关键词 | audit、security、refactor、migration |
| 定义触发条件：写明什么时候用 | 「当用户要求审查 PR 的性能回退时使用这个技能」 |
| 避免重叠：技能之间、技能与模型通用能力之间，描述要有区分 | 两个技能都写「代码审查」，模型就只能猜 |

### 8.2 渐进披露

正文只放核心流程指令，参考资料、schema 和示例挪进 `references/`。三层体量见第 5 节。

### 8.3 自由度三档

指令写多细，取决于任务有多脆：

| 自由度 | 形式 | 什么时候用 |
|---|---|---|
| 高 | 纯文本指令 | 多种做法都行，或高度依赖上下文 |
| 中 | 伪代码，或带参数的脚本 | 有偏好模式，但允许变体 |
| 低 | 固定脚本，参数很少 | 操作脆弱易错，或必须按特定顺序执行 |

### 8.4 有效地打包资源

- **确定性任务交给脚本。** 能自动化的（跑 linter、调 API 取数）就写进 `scripts/`，别让模型每次即兴发挥。
- **为模型的阅读习惯优化输出。** 脚本的 stdout 是给模型看的：压掉冗长的堆栈，给出清晰简洁的成功或失败信息。
- **提供模板。** 常见的文件头、样板代码放 `assets/`，保证产出一致。

### 8.5 安全与隐私

- **别写死密钥。** 脚本和文档里不放 API key 和密码。
- **审查第三方技能。** 从不可信来源安装前，先看它的 `SKILL.md` 和脚本。
- **收窄范围。** 技能做得越聚焦，出错的影响面越小。

## 9. 用现成技能：安装、链接、卸载

```bash
gemini skills install https://github.com/user/my-awesome-skill   # 从远程仓库或本地 .skill 包安装
gemini skills link ./path/to/my-skill                            # 链接本地目录，边改边试
gemini skills uninstall <name>                                   # 卸载已安装或已链接的技能
```

| 作用域 | 怎么选 | 谁能用 | 典型用途 |
|---|---|---|---|
| 用户级 | 默认，或 `--scope user` | 你的所有项目 | 个人常用的技能 |
| 工作区级 | `--scope workspace` | 当前项目 | 只对某个仓库有意义的技能 |

仓库根目录不是技能时，用 `--path` 指定放技能的子目录。`link` 的价值在开发节奏：它建的是指向本地目录的引用，改完不用重装。

两道同意关卡要心里有数：

| 关卡 | 什么时候 | 你在同意什么 |
|---|---|---|
| 安装同意 | 从远程 URL 安装时 | 确认来源 |
| 激活同意 | 会话中每次技能被触发时 | 激活它，并让它访问自己的资源 |

技能能执行脚本、能读你的文件。`--consent` 是「确认安全风险、跳过安装时交互确认」的开关，别随手加；装之前至少看一眼 `SKILL.md` 和 `scripts/`。

企业环境里还有一种情况：管理端的 Unmanaged Capabilities 控制目前可以禁用 Agent Skills，关掉后你自己的技能也用不了，见 [配置、沙箱与企业管控](./03-配置沙箱与企业管控.md) 的 8.4 节。

## 10. 开发辅助：三个脚本

想用和内置工具相同的脚本，官方在核心包里提供了三个：

| 脚本 | 作用 |
|---|---|
| `node scripts/init_skill.cjs <name> --path <dir>` | 初始化一个技能 |
| `node scripts/validate_skill.cjs <path/to/skill>` | 校验技能 |
| `node scripts/package_skill.cjs <path/to/skill>` | 打包成 `.skill` zip 文件 |

它们在核心包里的具体位置，资料没有给出路径，以官方仓库为准。写完技能先过一遍校验，比开会话试触发便宜。

## 11. 自定义命令

### 11.1 文件放哪，名字怎么来

| 层级 | 位置 | 范围 |
|---|---|---|
| 用户命令 | `~/.gemini/commands/` | 所有项目 |
| 项目命令 | `<项目根>/.gemini/commands/` | 当前项目，可提交进版本控制 |

项目命令与用户命令同名时，**永远用项目命令**。命令名由文件相对 `commands` 目录的路径决定，子目录变成命名空间，路径分隔符换成冒号：`~/.gemini/commands/test.toml` 是 `/test`，`<project>/.gemini/commands/git/commit.toml` 是 `/git:commit`。

### 11.2 字段：只有两个

文件必须是 `.toml`，格式是 TOML v1。

| 字段 | 必填 | 说明 |
|---|---|---|
| `prompt` | 是 | 执行时发给模型的提示词，单行多行都行 |
| `description` | 否 | 一行说明，显示在 `/help` 菜单里；不写则由文件名生成一个通用描述 |

创建或修改 `.toml` 文件后，用 `/commands reload` 不重启就生效；`/commands list` 列出所有可用的命令文件。

### 11.3 三种语法先总览

| 语法 | 作用 | 处理顺序 | 安全机制 |
|---|---|---|---|
| `@{...}` | 注入文件内容或目录列表 | 第一步 | 只认工作区内的路径 |
| `!{...}` | 执行 shell 命令，注入输出 | 第二步 | 自动转义参数，执行前弹窗确认 |
| `{{args}}` | 替换成你输入的参数 | 第三步 | 正文原样替换，`!{...}` 里自动转义 |

### 11.4 参数：`{{args}}` 的两种替换

`prompt` 里有 `{{args}}`，它就被替换成你在命令名之后输入的文字。替换规则看位置：

| 位置 | 规则 | 例子 |
|---|---|---|
| 提示词正文 | 原样注入 | `/git:fix "Button is misaligned"` |
| `!{...}` 里 | 自动做 shell 转义 | `/grep-code It's complicated` |

正文里用的例子是 `git/fix.toml`：

```toml
# Invoked via: /git:fix "Button is misaligned"

description = "Generates a fix for a given issue."
prompt = "Please provide a code fix for the issue described here: {{args}}."
```

模型收到的是 `Please provide a code fix for the issue described here: "Button is misaligned".`。

`!{...}` 里的转义是为了防命令注入。以 `/grep-code.toml` 为例：

```toml
prompt = """
Please summarize the findings for the pattern `{{args}}`.

Search Results:
!{grep -r {{args}} .}
"""
```

跑 `/grep-code It's complicated` 时：正文的 `{{args}}` 原样替换成 `It's complicated`；`!{...}` 里的替换成转义后的形式（Linux 上是 `"It\'s complicated"`）；最终命令是 `grep -r "It's complicated" .`；CLI 先让你确认这条确切的命令，再把最终提示词发出去。

### 11.5 没写 `{{args}}` 时：整条命令追加到末尾

`prompt` 里没有占位符就走默认行为：你带了参数，CLI 把你输入的完整命令追加到提示词末尾，中间隔两个换行；没带参数，提示词原样发送。所以提示词里要交代清楚「用户的原始命令附在下面」，并定义好格式。一个稳健的命令交代三件事：给模型一个角色，告诉它用户输入在哪里，规定期望的格式和行为。

```toml
# In: <project>/.gemini/commands/changelog.toml
# Invoked via: /changelog 1.2.0 added "Support for default argument parsing."

description = "Adds a new entry to the project's CHANGELOG.md file."
prompt = """
# Task: Update Changelog

You are an expert maintainer of this software project. A user has invoked a command to add a new entry to the changelog.

**The user's raw command is appended below your instructions.**

Your task is to parse the `<version>`, `<change_type>`, and `<message>` from their input and use the `write_file` tool to correctly update the `CHANGELOG.md` file.

## Expected Format

The command follows this format: `/changelog <version> <type> <message>`
- `<type>` must be one of: "added", "changed", "fixed", "removed".

## Behavior
1. Read the `CHANGELOG.md` file.
2. Find the section for the specified `<version>`.
3. Add the `<message>` under the correct `<type>` heading.
4. If the version or type section doesn't exist, create it.
5. Adhere strictly to the "Keep a Changelog" format.
"""
```

### 11.6 Shell 注入：`!{...}`

`prompt` 里写 `!{命令}`，CLI 先执行命令，把输出替换进去。适合从本地环境取上下文，比如读文件、看 Git 状态：

````toml
# In: <project>/.gemini/commands/git/commit.toml
# Invoked via: /git:commit

description = "Generates a Git commit message based on staged changes."

prompt = """
Please generate a Conventional Commit message based on the following git diff:

```diff
!{git diff --staged}
```

"""
````

跑 `/git:commit`，CLI 先执行 `git diff --staged`，把它替换成输出，最后才发给模型。四条规则：

1. 每次执行前，CLI 对**替换和转义之后**的最终命令做安全检查，并弹窗让你确认。
2. 块内的花括号必须配对，解析器能处理嵌套的花括号（比如 JSON 载荷）。命令本身含有不配对的花括号，就把它包进外部脚本，在块里调脚本。
3. 命令失败时，注入的输出包含错误信息（stderr），后面跟一行状态，例如 `[Shell command exited with code 1]`，让模型知道失败的上下文。
4. 块里出现 `{{args}}` 会被自动转义，见 11.4。

### 11.7 文件注入：`@{...}`

`@{path/to/file.txt}` 被替换成文件内容。

| 能力 | 说明 |
|---|---|
| 文件 | 替换为文件内容 |
| 多模态 | 路径指向受支持的图片（如 PNG、JPEG）、PDF、音频、视频时，编码后作为多模态输入；其他二进制文件会被跳过 |
| 目录 | 遍历目录及其所有子目录，把每个文件插进提示词；遵循 `.gitignore` 和 `.geminiignore`（如果启用） |
| 路径范围 | 在当前目录和其他工作区目录里找；绝对路径只有在工作区之内才允许 |
| 解析要求 | 路径里的花括号必须配对 |

例子是固定注入一份最佳实践文档，再用参数提供审查对象：

```toml
# In: <project>/.gemini/commands/review.toml
# Invoked via: /review FileCommandLoader.ts

description = "Reviews the provided context using a best practice guide."
prompt = """
You are an expert code reviewer.

Your task is to review {{args}}.

Use the following best practices when providing your review:

@{docs/best-practices.md}
"""
```

**处理顺序是 `@{...}` 先，`!{...}` 次之，`{{args}}` 最后。** 由此推导出一个要当心的点：被注入的文件内容如果恰好含有 `!{...}` 或 `{{args}}` 字样，会进入后两步继续处理。注入一份讲自定义命令语法的文档时就可能中招。

### 11.8 一个命令把三种语法用齐

把官方几个例子拼起来，就是一个「带团队清单的 PR 审查」命令：

```toml
# In: <project>/.gemini/commands/review-pr.toml
# Invoked via: /review-pr src/auth.ts

description = "Reviews staged changes against the team checklist."
prompt = """
Review the change below. Focus on: {{args}}.

Team checklist:
@{docs/review-checklist.md}

Staged diff:
!{git diff --staged}

"""
```

`@{...}` 先把清单放进来，`!{...}` 再取暂存区的 diff，`{{args}}` 最后填上你关心的路径。写完执行 `/commands reload`，`/commands list` 里能看到就说明文件被识别了。

### 11.9 能不能覆盖内置命令

资料里写明的覆盖规则只有一条：项目命令覆盖同名的用户命令。**存疑：** 自定义命令与内置命令同名时谁优先，资料没有原文。别赌，起名时避开内置命令；带命名空间的名字（如 `/git:commit`）天然不容易撞。

## 12. 技能还是命令：怎么选

| 维度 | 用技能 | 用自定义命令 |
|---|---|---|
| 触发 | 希望模型在合适的时候自己用 | 你想精确控制什么时候跑 |
| 资源 | 需要脚本、参考文件、模板 | 一段提示词就够 |
| 共享 | 跨工具互通（`.agents/skills/`）、打包安装 | 随仓库共享给团队 |
| 上下文 | 多套能力并存，要省上下文 | 数量少，不在乎 |
| 执行 | 要跑确定性脚本 | 只要现取一点环境信息（diff、文件） |

判断顺序：先问「要不要带脚本和参考文件」，要就用技能；再问「要不要模型自动触发」，要也用技能；两个都不要，命令更轻。两者还能配合：用 `!{...}` 和 `@{...}` 把现场材料凑齐，再在提示词里点名用某个技能。

| 别用技能 | 别用命令 |
|---|---|
| 只有一两句偏好，写进 GEMINI.md | 流程要分步、要带资源，做成技能 |
| 一次性任务，直接说 | 每次都要你主动喊、还得手敲一长串参数，先想清楚能否让模型自动触发 |

## 13. 与 Claude Code Skills 的互通

互通的支点是 `.agents/skills/` 这个路径和 Agent Skills 开放标准。官方在发现层级里把它列为 `.gemini/skills/` 的别名，并说明这是「为跨不同 AI 工具保持兼容」而留的路径。

迁移时核对四件事，前三件是 Gemini CLI 一侧已核实的事实：

| 核对点 | Gemini CLI 一侧 |
|---|---|
| 目录位置 | 用户级 `~/.agents/skills/`，工作区级 `.agents/skills/` |
| 同名优先级 | 同一层级里 `.agents/skills/` 压过 `.gemini/skills/` |
| 元数据 | frontmatter 只有 `name` 和 `description`；`name` 应与目录名一致 |
| 触发与脚本约定 | 对方的触发方式、脚本怎么被执行，要按对方文档核对 |

Claude Code 一侧读哪些目录、元数据是否一致、触发方式如何，见本书的 [Skills](../claude-code/05-Skills.md) 篇，以它的官方文档为准——本章所据资料没有给出 Claude Code 的发现路径，这里不替它下结论。Codex 和 OpenCode 的对应机制见 [Skills 与插件](../codex/06-Skills与插件.md)、[Skill](../opencode/05-Skill.md) 与 [Command](../opencode/06-Command.md)。

## 14. 踩坑清单

| 症状 | 原因 | 解法 |
|---|---|---|
| 技能从不触发 | `description` 含糊，没写触发条件 | 加关键词，写明「何时用」 |
| 技能动不动就触发 | 与其他技能或模型通用能力的描述重叠 | 收窄 `description`，拉开技能之间的差别 |
| 工作区技能禁不掉 | `/skills disable` 默认作用于 `user` 作用域 | 加 `--scope workspace` |
| 改了技能不生效 | 列表是会话开始时扫描的 | `/skills reload`（或 `/skills refresh`） |
| 看不到自己的技能 | 放错目录，或被高优先级的同名技能盖掉 | `/skills list` 核对层级与来源 |
| 技能每次触发都弹确认 | 激活同意是设计如此 | 它是把关目录访问的，资料没有给出关闭方式；嫌多就收窄 `description` |
| 修改命令后没变化 | `.toml` 改完没重载 | `/commands reload` |
| 参数被整个接到提示词末尾 | `prompt` 里没写 `{{args}}` | 加占位符，或在提示词里声明「原始命令附在后面」并定义格式 |
| `!{...}` 解析失败 | 命令里有不配对的花括号 | 把命令包进外部脚本，在块里调脚本 |
| 注入的文档被改写 | 文件内容里含 `!{...}` 或 `{{args}}`，按处理顺序被继续处理 | 去掉文档里的这些字样 |
| 装完技能找不到 | 装到了另一个作用域，或 `--path` 没指到技能目录 | 用 `--scope` 和 `--path` 重装，`/skills list` 核对 |

## 参考来源

- Agent Skills：https://geminicli.com/docs/cli/skills.md（2026-11-23）
- Custom commands：https://geminicli.com/docs/cli/custom-commands.md（2026-11-23）
- Creating Agent Skills：https://geminicli.com/docs/cli/creating-skills.md（2026-11-24）
- Agent Skill best practices：https://geminicli.com/docs/cli/skills-best-practices.md（2026-11-24）
- Managing Agent Skills：https://geminicli.com/docs/cli/using-agent-skills.md（2026-11-24）
- Activate skill tool：https://geminicli.com/docs/tools/activate-skill.md（2026-11-24）
- 官方仓库 google-gemini/gemini-cli：https://github.com/google-gemini/gemini-cli（2026-11-23）

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
