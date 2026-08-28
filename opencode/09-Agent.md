# Agent（子代理，含主 / 子代理）

> **专门的 AI 助手**，可以给特定任务配独立的 prompt、模型、工具权限、温度。`Tab` 切主 agent，`@名字` 调子 agent。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md) | CC 的 Subagent 见 [../claude-code/08-Subagent.md](../claude-code/08-Subagent.md)
>
> 基于 [opencode.ai/docs/agents](https://opencode.ai/docs/agents/) 核实（核实日期 2026-08-27，以英文页为准），版本以官方为准。

**是什么**：**专门的 AI 助手**，可以给特定任务配独立的 prompt、模型、工具权限、温度。官网 agents 页：「specialized AI assistants configurable for specific tasks」。会话中用 **`Tab`** 切主 agent，用 **`@名字`** 提及调子 agent（如 `@general 帮我搜这个函数`）。

**什么时候用**：主 Agent 一次只干一件事，但真实任务常常是「先搜一堆代码 → 再看依赖文档 → 再动手改」。与其让主 agent 一趟趟自己翻，不如派专门的子 agent：`@explore` 只读翻代码、`@scout` 去查外部依赖、`@general` 跑多步研究。这和 Claude Code 的 Subagent 一个思路。**我的建议**：给自己建一个只读的 `review` 子 agent（不给 edit/bash 权限），让 code review 有固定流程，比每次口头叮嘱「别改文件」可靠。

**内置 Agent 速查**（2 主 + 3 子 + 隐藏系统 agent）：

| Agent | 模式 | 说明 |
|---|---|---|
| **Build** | primary | 默认主 agent，所有工具启用，标准开发用 |
| **Plan** | primary | 受限规划/分析，`file edits`（含 write/edit/**apply_patch** 全部）和 `bash` 默认 `ask`，适合「分析+建议但不改代码」 |
| **General** | subagent | 通用研究/多步任务，完整工具（除 todo），可改文件 |
| **Explore** | subagent | 快速只读，按模式找文件、搜关键字、答代码库问题 |
| **Scout** | subagent | 外部文档/依赖研究，只读，把依赖仓库克隆到 OpenCode 托管缓存以检查源码 |
| Compaction / Title / Summary | primary（隐藏） | 自动压缩上下文 / 生成标题 / 创建摘要 |

**两类 Agent**：

- **主 agent（primary）**：直接交互的主助手，`Tab` / `Shift+Tab` 循环切换（keybinds 名为 `agent_cycle` / `agent_cycle_reverse`）
- **子 agent（subagent）**：主 agent 按各 agent 的 description 自动调用，或用户 `@提及` 手动调用

![图：主 / 子 agent 调用关系](../assets/oc-agent-hierarchy.png)
*图：主 agent 派活给子 agent，子干完只回报结论——不污染主上下文，主 agent 一次只干一件事。*

**第一次怎么启用**：最简单是直接用 `@explore` / `@general` 调内置子 Agent。要自定义，跑 `opencode agent create`（交互式生成 Markdown 文件：①选全局还是项目级；②填描述；③自动生成系统 prompt 与标识符；④勾选放行的权限——**没勾的一律 deny**），或手写 `.opencode/agents/<name>.md`（项目级）/ `~/.config/opencode/agents/<name>.md`（全局）。想跳过交互，把参数给全就非交互执行：

```bash
opencode agent create --path . --description "只读代码评审" \
  --mode subagent --permissions bash,read,grep,glob
# --mode 取值 all|primary|subagent；--permissions 别名 --tools，
# 可选 bash/read/edit/glob/grep/webfetch/task/todowrite/websearch/lsp/skill；再加 --model 也给全则完全不问
# ⚠️ 交互式创建「没勾的一律 deny」；但命令行跳交互时，不写 --permissions 默认全部放行（default: all）——想收就得写。
```

**自定义 Agent Markdown 示例**（`.opencode/agents/review.md`，文件名即 agent 名）：

```markdown
---
description: Reviews code for quality and best practices
mode: subagent
model: anthropic/claude-sonnet-4-5
temperature: 0.1
tools:
  write: false
  edit: false
  bash: false
---

You are in code review mode. Focus on:
- Code quality and best practices
- Potential bugs and edge cases
- Performance implications
- Security considerations

Provide constructive feedback without making direct changes.
```

**frontmatter 字段速查**：

| 字段 | 说明 |
|---|---|
| `description`（必需） | 功能描述；主 agent 还靠它决定什么时候派活给 subagent |
| `mode` | `primary` / `subagent` / `all`（未指定默认 `all`） |
| `model` | 格式 `provider/model-id`（如 `anthropic/claude-sonnet-4-5`）；primary 不写回退到全局配置的模型，**subagent 不写继承调用它的主 agent 的模型** |
| `prompt` | 自定义系统提示，可用 `{file:./prompts/build.txt}` 引用文件（**相对配置文件所在位置**解析：全局配置 `~/.config/opencode/`、项目配置 `.opencode/` 各自基准不同） |
| `temperature` | 0.0-1.0，**未指定用模型默认（多数 0，Qwen 系列 0.55）**；代码分析/规划用 0.0-0.2，平衡 0.3-0.5，创造 0.6-1.0 |
| `top_p` | 温度的替代方案，0.0-1.0 |
| `tools`（**已弃用**） | 布尔或 glob 启用/禁用工具，`true`=`{"*":"allow"}`、`false`=`{"*":"deny"}`、支持 MCP 通配符（如 `mymcp_*: false`）；官网明确「prefer the permission field」，迁移到 `permission` |
| `permission` | 覆盖全局权限（agent 规则优先），值 `allow`/`ask`/`deny`；键覆盖 read/edit/write/apply_patch、todowrite/todoread 等底层工具 |
| `steps` | 最大步数，达到前给系统提示让 agent 回复工作摘要（**旧的 `maxSteps` 已弃用**） |
| `disable` | `true` 禁用该 agent |
| `hidden` | **仅对 subagent 有意义**：`true` 从 `@` 自动补全菜单隐藏，但其他 agent 仍可通过 Task 调用 |
| `color` | UI 颜色，hex（如 `#FF5733`）或主题色名（`primary`/`secondary`/`accent`/`success`/`warning`/`error`/`info`） |

**等价 JSON 配置**（`opencode.json` 的 `agent` 段，覆盖或定义 agent；现行官方示例用 `permission` 字符串，不用弃用的 `tools` 布尔）：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "agent": {
    "build": {
      "mode": "primary",
      "model": "anthropic/claude-sonnet-4-5",
      "prompt": "{file:./prompts/build.txt}",
      "permission": { "edit": "allow", "bash": "allow" }
    },
    "plan": {
      "mode": "primary",
      "model": "anthropic/claude-haiku-4-5",
      "permission": { "edit": "deny", "bash": "deny" }
    },
    "code-reviewer": {
      "description": "Reviews code for best practices",
      "mode": "subagent",
      "model": "anthropic/claude-sonnet-4-5",
      "prompt": "You are a code reviewer...",
      "permission": { "edit": "deny" }
    }
  }
}
```

**任务权限**（控制 agent 可通过 Task 工具调哪些子 agent，glob 匹配）：

```json
{
  "agent": {
    "orchestrator": {
      "mode": "primary",
      "permission": {
        "task": {
          "*": "deny",
          "orchestrator-*": "allow",
          "code-reviewer": "ask"
        }
      }
    }
  }
}
```

> **最后匹配优先**：规则按顺序评估，**最后匹配的规则生效**。上例中 `orchestrator-planner` 同时匹配 `*`（deny）和 `orchestrator-*`（allow），后者后出现所以生效。写法：`*` 放最前、具体规则放后。
>
> **deny 的实际效果**：被 `task: deny` 拦掉的子 agent 会直接从该主 agent 可用的 Task 工具描述里移除——不是调用时报错，是「看不见」。
>
> **用户绕过**：用户始终可通过 **`@` 自动补全菜单**直接调任何子 agent，**不受 task 权限限制**（task 权限只约束 agent 间自动调用，不约束用户手动 `@`）。

**踩坑 / 注意**：

- `mode` 不写默认是 `all`（既是 primary 又是 subagent），多数自定义场景应明确写 `subagent` 避免污染主 agent 列表。
- 自定义只读 agent（如 review、安全扫描）记得 `tools.write: false` + `tools.edit: false` + `tools.bash: false`，否则「只读」只是 prompt 约定，AI 仍能改文件。
- agent 配置里**其他字段会作为模型选项直接透传给 provider**（如 OpenAI 的 `reasoningEffort: "high"`、`textVerbosity: "low"`）——参数名查 provider 文档，别瞎写。

**最佳实践**：把高风险任务（删文件、改生产配置、跑迁移）交给 `permission` 收紧的专用 agent，而不是放开 Build 的权限——分工比 prompt 约定更可靠。

**按深浅抄作业**：小白直接用 `@explore` / `@general` 就够；进阶用 `opencode agent create` 建自己的只读 reviewer / 安全扫描 agent；资深用 `permission.task` 把「谁可以派谁」也锁死（编排 agent 只能调 `orchestrator-*` 系），并给子 agent 设 `steps` 上限，防死循环烧 token。

> 完整配置选项（mode/temperature/steps/tools/permission/hidden 等）见 [12-命令速查表](./12-命令速查表.md) 第 5 节。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
