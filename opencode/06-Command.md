# Command（自定义命令）

> **自定义斜杠命令**，把一段固定 prompt 绑到一个 `/名字` 上。同名自定义命令会**覆盖内置命令**。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md) | Skill 对比见 [05-Skill](./05-Skill.md)
>
> 基于 **英文版 [opencode.ai/docs/commands/](https://opencode.ai/docs/commands/)** 全文核对（最近一次 2026-08-27，对应官网 `Last updated: Aug 26, 2026`），版本以官方为准。

先说你什么时候会想要它：**「跑一遍测试并把失败总结出来」「按我们团队格式生成 commit message」——这些话你每天都要打**。写成 `/test`、`/commit`，一敲就执行，还保证每次用的是同一个标准模板。

**是什么**：**自定义斜杠命令**，把一段固定 prompt 绑到一个 `/名字` 上，在 TUI 里一敲就执行。官网 commands 页：「Create custom commands for repetitive tasks by specifying a prompt to run when the command is executed」。同名自定义命令会**覆盖内置命令**。

**为什么需要**：重复任务（「跑测试并总结失败」「按我们规范生成 commit message」「导出本次会话为 md」）写成 command，避免每次手敲长 prompt。官网 commands 页点名的**内置命令只有 5 个**：`/init`、`/undo`、`/redo`、`/share`、`/help`（自定义命令是它们之外的补充）。⚠️ 别和 TUI 其他内置斜杠命令（`/connect`、`/models`、`/compact` 等）搞混——后者是 TUI 操作命令，**不在 commands 页「可被覆盖」范围内**，本文件讲的是前者。

**command 文件位置**（文件名即命令名，如 `test.md` → `/test`）：

| 类型 | 路径 |
|---|---|
| 全局 | `~/.config/opencode/commands/test.md` |
| 项目级 | `.opencode/commands/test.md` |

**定义字段全集**（`.md` 文件与 JSON 定义通用；官网口径：markdown frontmatter 示例只出现 `description` / `agent` / `model` 三个，`template` 和 `subtask` 目前只在 JSON 定义示例中出现——`.md` 写法的正文本身就是模板。2026-08-27 核实）：

| 字段 | 必需 | 说明 |
|---|---|---|
| 正文即 `template` | 是 | `.md` 的文件正文就是发给 LLM 的模板（不是 frontmatter 字段）；JSON 定义才显式给 `template` 键 |
| `description` | 否 | TUI 中显示的描述 |
| `agent` | 否 | 指定执行 agent，缺省用当前 agent；指向子代理时**默认触发子代理调用**（可用 `subtask: false` 关掉） |
| `subtask` | 否 | 布尔，**双向**：`true` 强制命令作为子代理运行（即使该 agent mode 是 `primary`）；`false` 当 `agent` 指向子代理时**禁用默认子代理调用**（详见下方专表） |
| `model` | 否 | 覆盖默认模型，格式 `provider/model`（如 `anthropic/claude-sonnet-4-5`） |

**占位符语法**（核心能力，让命令接受参数）：

| 占位符 | 含义 |
|---|---|
| `$ARGUMENTS` | 命令后的全部参数 |
| `$1` `$2` `$3` ... | 位置参数 |
| `` !`command` `` | 注入 bash 命令输出（项目根目录运行，输出成为 prompt 一部分） |
| `@filename` | 引用文件，内容自动包含进 prompt |

> `$ARGUMENTS` 是**一整个字符串**（命令后所有参数拼在一起），不是参数数组——要逐个取用就写 `$1` `$2`，或者让 AI 在模板里自己拆。

**最小示例 1：带位置参数的命令**（`.opencode/commands/create-file.md`）：

```markdown
---
description: Create a new file with content
---
Create a file named $1 in the directory $2
with the following content: $3
```

运行：`/create-file config.json src "{ \"key\": \"value\" }"`

**最小示例 2：注入 shell 输出**（`.opencode/commands/coverage.md`）：

```markdown
---
description: Analyze test coverage
agent: build
---
Here are the current test results:
!`npm test`
Based on these results, suggest improvements to increase coverage.
```

**最小示例 3：引用文件**（`.opencode/commands/review-button.md`）：

```markdown
---
description: Review component
---
Review the component in @src/components/Button.tsx.
Check for performance issues and suggest improvements.
```

**等价 JSON 定义**（`opencode.json` 的 `command` 段，与 `.md` 文件二选一）：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "command": {
    "test": {
      "template": "Run the full test suite with coverage report...",
      "description": "Run tests with coverage",
      "agent": "build",
      "model": "anthropic/claude-3-5-sonnet-20241022"
    }
  }
}
```

**`subtask` 双向用法**（官网 commands 页「Agent」「Subtask」段，容易搞反，单独拎出）：

| 取值 | 场景 | 效果 |
|---|---|---|
| `subtask: true` | agent mode 是 `primary`（主上下文），但你**想**让命令跑在子代理里 | **强制**触发子代理调用，命令不污染主上下文 |
| `subtask: false` | `agent` 指向一个子代理（默认会触发子代理调用），但你**不想**走子代理 | **禁用**默认子代理调用，命令在当前会话里跑 |
| 不写 | — | 走默认：`agent` 是子代理就触发子代理；`mode: primary` 就在主上下文 |

```json
// 强制子代理（即使 mode=primary）
{ "command": { "analyze": { "subtask": true } } }

// agent 指向子代理却禁用子代理调用
{ "command": { "review": { "agent": "plan", "subtask": false } } }
```

**新手从这三个抄起**：① `/test` 跑测试并总结失败；② `/commit` 按团队格式生成 commit message；③ `/summary` 总结当前会话改了什么。三个都短、都高频，改改 `description` 和正文就能当自己的模板。

**踩坑 / 注意**：

- **覆盖内置命令丢官方能力**：自定义命令同名覆盖 `/init`、`/undo`、`/redo`、`/share`、`/help` 后，官方行为就被你的 prompt 替代——比如把 `/init` 覆盖了，OpenCode 扫项目生成 `AGENTS.md` 的能力就没了。官网原文「如果你定义了同名的自定义命令，它将覆盖内置命令」。命名时避开这 5 个内置名，除非你**确实知道**在替换什么。
- ⚠️ **注意 TUI 内置命令不在覆盖范围内**：`/connect`、`/models`、`/compact` 这类是 TUI 操作命令，commands 页不点名、也不算「可被覆盖的内置命令」，别拿它们当 custom command 来讨论。
- `` !`command` `` 在**项目根目录**运行，输出**直接进 prompt**——别在这里跑会产生敏感输出的命令（如 `env`、`cat .env`）。
- **目录必须是复数 `commands/`**：历史上有过单数 `command/` 写法，现仅作兼容保留（config 页原话以 plural 为准）。新建一律 `.opencode/commands/<名字>.md`，写成单数不会被拾取。

**最佳实践**：长任务命令加 `subtask: true`，让它在子代理里跑，避免占用主会话上下文。

> 完整命令编写语法与示例见 [12-命令速查表](./12-命令速查表.md) 第 7 节。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
