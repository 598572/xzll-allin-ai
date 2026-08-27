# Permission（权限）

> 控制 OpenCode **哪些动作自动执行、哪些要问你、哪些直接禁止**——团队把 AI 放进生产环境的安全闸。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md)
>
> 对照 [opencode.ai/docs/zh-cn/permissions](https://opencode.ai/docs/zh-cn/permissions/) 核实（核实日期 2026-07-09），版本以官方为准。

**是什么**：控制 OpenCode **哪些动作自动执行、哪些要问你、哪些直接禁止**。官网 permissions 页：「decide whether a given action should run automatically, prompt you, or be blocked」。每条规则解析成 `allow`（自动跑）/ `ask`（问你）/ `deny`（禁止）。v1.1.1 起旧的 `tools` 布尔配置已废弃，统一进 `permission`（仍向后兼容，见文末「v1.1.1 迁移」）。

**为什么需要**：AI 直接改代码、跑 bash 命令、读文件，风险不小。Permission 让你**精确控制**——`read` 默认 allow 但 `.env` 默认 deny，`bash` 可以配 `git *` allow 但 `rm *` deny。这是团队把 AI 放进生产环境的安全闸，对应 Claude Code 的 allow/ask/deny 三段权限。

**第一次怎么启用**：在 `opencode.json` 里加 `permission` 段。最简单的全局开关：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "permission": {
    "*": "ask",
    "bash": "allow",
    "edit": "deny"
  }
}
```

**整体简写**（官网「配置」原话：「一次性设置所有权限」）——一条 `permission: "allow"` 放开全部：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "permission": "allow"
}
```

> 慎用。这会让所有工具（含 `bash`、`edit`、`external_directory`、`doom_loop`）全部免审批——只有完全信任的本地实验环境才考虑，生产/CI 别这么写。

**细粒度匹配语法（Object Syntax）**——按工具输入模式匹配，**最后匹配的规则胜出**，所以 `*` 放前面、具体规则放后面：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "permission": {
    "bash": {
      "*": "ask",
      "git *": "allow",
      "npm *": "allow",
      "rm *": "deny",
      "grep *": "allow"
    },
    "edit": {
      "*": "deny",
      "packages/web/src/content/docs/*.mdx": "allow"
    }
  }
}
```

**通配符**：`*` 匹配 0 个或多个任意字符；`?` 匹配恰好 1 个字符；其余字符字面匹配。模式开头可用 `~` 或 `$HOME` 展开家目录（如 `~/projects/*` -> `/Users/username/projects/*`）。

**external_directory 继承语义**（官网「外部目录」原话）：放行的外部目录**继承当前工作区默认值**——由于 `read` 默认 `allow`，所以被放行的外部目录读也默认 allow，除非显式覆盖。当需要在放行路径里限制某个工具时，**叠加显式规则**（典型：放行读但禁编辑——`external_directory` allow + `edit` deny）：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "permission": {
    "external_directory": {
      "~/projects/personal/**": "allow"
    },
    "edit": {
      "~/projects/personal/**": "deny"
    }
  }
}
```

**家目录展开边界**：`~` / `$HOME` **只影响写法**，不把外部路径并入工作区——官网原话：「它不会将外部路径纳入当前工作空间，因此工作目录之外的路径仍然必须通过 `external_directory` 来允许」。即写了 `~/projects/x`，该路径仍需 `external_directory` 单独放行，不会因为带了 `~` 就当工作区内文件对待。官网建议：限定在受信任路径上，并按需为 `bash` 等其他工具叠加 allow/deny 规则。

**权限键速查**（按工具名 + 安全守卫）：

| 权限键 | 匹配对象 | 默认值 |
|---|---|---|
| `read` | 文件路径 | `allow`，但 `.env` 类默认 `deny`（`*.env`、`*.env.*` deny，`*.env.example` allow） |
| `edit` | 文件路径（覆盖 `edit`/`write`/`patch`） | — |
| `glob` | glob 模式 | — |
| `grep` | 正则 | — |
| `bash` | 解析后的命令（如 `git status --porcelain`） | — |
| `task` | 子代理类型 | — |
| `skill` | skill 名 | — |
| `webfetch` | URL | — |
| `websearch` | query | — |
| `external_directory` | 工作目录外路径 | `ask` |
| `doom_loop` | 同一工具调用以相同输入重复 3 次 | `ask` |
| `lsp` / `question` | — | 非细粒度 |

**Auto 模式**（CI 自动化入口）：`opencode --auto` 或 `opencode run --auto "..."` 自动批准未明确 `deny` 的请求；TUI 命令面板可切「Enable/Disable auto-approve permissions」；激活时 prompt 旁显示 `auto` 指示。**明确的 `deny` 规则仍生效**——这是 CI 安全的兜底。

**"ask" 在 UI 的三个选项**：`once`（仅本次）、`always`（本 session 内批准同类模式，常用于白名单一个安全前缀如 `git status*`）、`reject`（拒绝）。

**按 agent 覆盖权限**（官网「代理」原话：「代理权限会与全局配置合并，且代理规则优先」）——给某个 agent 与全局不同的权限。

内置 agent（`opencode.json` 里，如 `build` agent 允许 `git commit`，而全局 deny）：

```json
{
  "agent": {
    "build": {
      "permission": {
        "bash": {
          "*": "ask",
          "git *": "allow",
          "git commit *": "ask",
          "git push *": "deny",
          "grep *": "allow"
        }
      }
    }
  }
}
```

自定义 agent（SKILL.md / agent frontmatter 里）：

```yaml
---
description: Code review without edits
mode: subagent
permission:
  edit: deny
  bash: ask
  webfetch: deny
---
```

> agent 规则**优先于全局**——同一个 `git commit *`，全局 deny、agent 里 ask，该 agent 实际按 ask 走。

**v1.1.1 `tools` → `permission` 迁移**：官网原话「从 `v1.1.1` 开始，旧版 `tools` 布尔配置已被弃用，并已合并到 `permission` 中。旧版 `tools` 配置仍然支持，以保持向后兼容」。语义对应关系（旧布尔 → 新字符串）：

| 旧 `tools`（已废弃） | 新 `permission` |
|---|---|
| `tools: { bash: true }` | `permission: { bash: "allow" }` |
| `tools: { bash: false }` | `permission: { bash: "deny" }` |

> 新配置一律写 `permission`；老项目里的 `tools` 暂时还能跑，但迟早要迁。

**Permission vs Policies（区分一句）**：Permission 控制「工具在 session 里**能做什么**」（自动跑 / 问 / 禁）；Policies 是另一套**实验性**配置，控制「**能否用某个 provider**」（按 provider / model 放行或限流）。两者正交——Policies 详见 [13-配置详解](./13-配置详解.md) §6。

**踩坑 / 注意**：

- **`.env` 默认 `deny`** 是 OpenCode 的内置安全守卫，不要为了「方便」把它改成 `allow`——这是泄漏密钥最常见路径。
- `bash` 模式匹配的是**解析后的命令**，所以 `git status` 和 `git status --porcelain` 都能被 `git status*` 匹配。
- `*` 通配符在模式里**贪婪匹配**，写 `rm *` 会同时拦 `rm -rf /`、`rm file.tmp`——这正是想要的。

**最佳实践**：生产环境永远保留一个 `deny` 兜底（如 `rm -rf *` deny、`git push *` ask），即使开了 `--auto`，`deny` 规则也不会被绕过。

> 完整权限清单与细粒度语法见 [12-命令速查表](./12-命令速查表.md) 第 6 节。
