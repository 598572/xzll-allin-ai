# Skill（可复用工作流）

> 从仓库或 home 目录发现的「可复用指令包」，按需加载——和 Claude Code 的 Skill 概念互通。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md) | 自定义命令见 [06-Command](./06-Command.md)
>
> 对照 **英文版 [opencode.ai/docs/skills](https://opencode.ai/docs/skills/)** 全文核对（最近一次 2026-08-27，对应官网 `Last updated: Aug 26, 2026`），版本以官方为准。

先说你什么时候会想要它：**「按我们团队规范做 code review」「按我们格式发 release」这类活，你不想每次都重讲一遍标准**。写成 skill，AI 在相关任务里自动加载，平时完全不占 context。

**是什么**：OpenCode 能**从你的仓库或 home 目录发现**的「可复用指令包」。官网 skills 页：「reusable instructions discovered from your repo or home directory, loaded on-demand via the native skill tool」。每个 skill 是一份按需加载的指令，AI 在任务相关时才把它读进来。

**skill 工具的按需加载机制**：skill 不是常驻指令，而是通过原生 `skill` 工具按需加载——agent 先看到 `skill` 工具描述里的 `<available_skills>` 列表，每个条目含 `name` + `description`：

```xml
<available_skills>
  <skill>
    <name>git-release</name>
    <description>Create consistent releases and changelogs</description>
  </skill>
</available_skills>
```

需要时调 `skill({ name: "git-release" })` 加载完整内容。**所以 `description` 决定 agent 会不会调**——写得太笼统，agent 在相关任务里也识别不出来（见下方「遵循长度规则」官网原话：「请保持描述足够具体，以便代理能够正确选择」）。

**为什么需要**：和 Agent 的区别——Agent 是「常驻人格」，Skill 是「按需查阅的操作手册」。比如「怎么跑我们项目的 lint」「怎么做我们团队的 code review」可以写成 skill，AI 平时不受干扰，遇到对应任务才加载，省 token 又准确。这个能力和 Claude Code 的 Skill 概念互通。

**和 Command 的分工（一句话）**：Command 是「一段 prompt 的快捷方式」，Skill 是「带门道的工作流」。跑测试、生成 commit message 这种一把梭 → 用 Command（[06-Command](./06-Command.md)）；「怎么按团队规范做 code review」这种有流程、有判据的 → 写 Skill。

**skill 目录结构 / 查找位置**（每个 skill 一个文件夹 + 全大写 `SKILL.md`，官网 skills 页列了 6 个位置）：

| 类型 | 路径 |
|---|---|
| 项目级（OpenCode 原生） | `.opencode/skills/<name>/SKILL.md` |
| 全局级（OpenCode 原生） | `~/.config/opencode/skills/<name>/SKILL.md` |
| 项目级（Claude 兼容） | `.claude/skills/<name>/SKILL.md` |
| 全局级（Claude 兼容） | `~/.claude/skills/<name>/SKILL.md` |
| 项目级（agents.json 兼容） | `.agents/skills/<name>/SKILL.md` |
| 全局级（agents.json 兼容） | `~/.agents/skills/<name>/SKILL.md` |

发现机制：项目本地从当前工作目录向上遍历到 git 工作树根，加载所有匹配的 `skills/*/SKILL.md`（`.opencode/`、`.claude/`、`.agents/` 三套都扫）；全局从上述三个 home 目录加载。

**SKILL.md frontmatter 字段**（仅识别这些，未知字段忽略）：

| 字段 | 必需 | 说明 |
|---|---|---|
| `name` | 是 | 1-64 字符 + 见下方 5 条校验规则 |
| `description` | 是 | 1-1024 字符，要写得足够具体让 agent 能正确选用 |
| `license` | 否 | 如 `MIT` |
| `compatibility` | 否 | 如 `opencode` |
| `metadata` | 否 | string → string map |

**`name` 校验 5 条**（官网「验证名称」原话）：

1. 长度 1–64 个字符
2. 仅含小写字母和数字，可用单个连字符分隔
3. **不以 `-` 开头或结尾**
4. **不含连续的 `--`**
5. 与含 `SKILL.md` 的目录名一致

> 官网给出的校验正则：`^[a-z0-9]+(-[a-z0-9]+)*$`。即 `git-release` 合法，`-git` / `git-` / `git--release` / `Git-Release` 都会加载失败。

**最小示例**（`.opencode/skills/git-release/SKILL.md`）：

```markdown
---
name: git-release
description: Create consistent releases and changelogs from merged PRs
license: MIT
compatibility: opencode
metadata:
  audience: maintainers
  workflow: github
---

## What I do
- Draft release notes from merged PRs
- Propose a version bump
- Provide a copy-pasteable `gh release create` command

## When to use me
Use this when you are preparing a tagged release.
Ask clarifying questions if the target versioning scheme is unclear.
```

**skill 权限配置**（在 `opencode.json` 的 `permission.skill` 段，模式匹配，支持通配符）：

```json
{
  "permission": {
    "skill": {
      "*": "allow",
      "pr-review": "allow",
      "internal-*": "deny",
      "experimental-*": "ask"
    }
  }
}
```

| 权限 | 行为 |
|---|---|
| `allow` | skill 立即加载 |
| `deny` | 对 agent 隐藏，拒绝访问 |
| `ask` | 加载前提示用户确认 |

**按 agent 覆盖 skill 权限**（给某个 agent 与全局不同的 skill 权限）：

自定义 agent（在 SKILL.md / agent frontmatter 里）：

```yaml
---
permission:
  skill:
    "documents-*": "allow"
---
```

内置 agent（在 `opencode.json` 里）：

```json
{
  "agent": {
    "plan": {
      "permission": {
        "skill": {
          "internal-*": "allow"
        }
      }
    }
  }
}
```

**禁用 skill 工具**（给不需要 skill 的 agent 彻底关掉 skill 功能）：

自定义 agent（frontmatter）：

```yaml
---
tools:
  skill: false
---
```

内置 agent（`opencode.json`）：

```json
{
  "agent": {
    "plan": {
      "tools": {
        "skill": false
      }
    }
  }
}
```

> **禁用后，`<available_skills>` 段会整个省略**——agent 连 skill 清单都看不到，自然不会去调。

**踩坑 / 注意**：

- 文件名**必须全大写 `SKILL.md`**，写成 `skill.md` / `Skill.md` 都不会被识别。
- `name` 必须**与包含 SKILL.md 的目录名一致**（目录 `git-release/` 里 `name: git-release`），否则加载失败。
- skill 不显示排查顺序：①文件名是大写 `SKILL.md`；②frontmatter 有 `name` + `description`；③skill 名跨位置唯一；④没被 `deny` 权限拦。

**最佳实践**：`description` 写清楚「我做什么 + 什么时候用我」，agent 才会在正确任务里调用——写得太笼统（如「代码相关」）会被忽略或滥用。

> 完整 skill 目录结构与编写规范见 [12-命令速查表](./12-命令速查表.md) 第 7 节。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
