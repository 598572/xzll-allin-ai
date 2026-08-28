# Plugins（插件）

> 打包好的能力合集——一个插件里可同时装 Skills/Subagent/Hooks/MCP，一键装齐。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md) | Skills 与 MCP 精选见 [13-Skills与MCP精选](./13-Skills与MCP精选.md)
>
> 对照 [code.claude.com/docs/en/plugins](https://code.claude.com/docs/en/plugins) 核实，核实日期 **2026-08-27**，CC 版本以官方为准。

**① 一句话**：插件是「打包好的能力合集」——一个插件里可以同时装几个 Skills、几个 Subagent、几个 Hooks、几个 MCP 服务，你一键装上就全有。

**② 为什么需要**：Skills / Hooks / MCP 单个配太碎。社区或官方把一整套方案（比如「GitHub 全家桶」：GitHub MCP + PR 审查 skill + commit 工作流）打包成插件，你装一个就齐活，省去逐个配置。

**③ 第一次怎么用**：官方插件市场（`claude-plugins-official`）首次交互式启动时自动注册。直接装：

```
/plugin install github@claude-plugins-official
/reload-plugins
```

想看有什么可装，`/plugin` 进 Discover 标签页，或上 [claude.com/plugins](https://claude.com/plugins)。社区市场 `claude-community`（第三方审核上架）要先手动加：`/plugin marketplace add anthropics/claude-plugins-community`，装时用 `@claude-community` 后缀。

**④ Plugin 最小目录结构**（自己造插件时）：

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json      # 必需：元数据清单（注意在 .claude-plugin/ 子目录里，别放根目录）
├── skills/*/SKILL.md    # 可选：带的 Skills（推荐用 skills/ 目录）
├── commands/*.md        # 可选：带的命令（旧式写法，新插件用 skills/）
├── agents/*.md          # 可选：带的子代理
├── hooks/
│   └── hooks.json       # 可选：带的 Hooks（JSON 配置，格式同 settings.json 的 hooks）
├── .mcp.json            # 可选：带的 MCP
├── .lsp.json            # 可选：带的 LSP 代码智能（pyright-lsp、gopls 等）
└── settings.json        # 可选：启用时应用的默认设置（只认 agent / subagentStatusLine）
```

`.claude-plugin/plugin.json`：

```json
{
  "name": "hello-world-plugin",
  "description": "一个最小示例插件",
  "version": "1.0.0",
  "author": { "name": "Your Name" }
}
```

- `name` 是唯一标识，也是 skill 的命名空间前缀；`version` 可选（没写就从市场源取）；`author` 可选、推荐对象形式。要挂主页、仓库、许可证，可加 `homepage` / `repository` / `license` 字段。

本地开发调试：

```bash
claude --plugin-dir ./.claude/plugins/my-plugin --debug
```

想从零脚手架一个插件：`claude plugin init my-tool` 会生成 `~/.claude/skills/my-tool/`（含 plugin.json + 一个 starter SKILL.md），下次会话以 `my-tool@skills-dir` 自动加载，无需装市场。发布前跑 `claude plugin validate ./my-plugin` 自检（加 `--strict` 把警告当错误）。

**⑤ Plugin 操作速查**：

| 操作 | 命令 |
|---|---|
| 浏览市场 | `/plugin` 或 [claude.com/plugins](https://claude.com/plugins) |
| 安装 | `/plugin install <name>@<market>` |
| 本地加载 | `claude --plugin-dir <path>` |
| 重新加载 | `/reload-plugins`（含 MCP 变更加 `--force`） |
| 更新本地克隆 | `cd .claude/plugins/<name> && git pull` |
| 卸载本地 | `rm -rf .claude/plugins/<name>` |
| 调试 | `claude --plugin-dir <path> --debug` |

**⑥ 踩坑 / 注意**：

- **`plugin.json` 必须在 `.claude-plugin/` 子目录里**，不是插件根目录——放错位置 CC 找不到。
- **`.claude-plugin/` 里只放 `plugin.json`**——`skills/`、`agents/`、`hooks/`、`.mcp.json` 全放插件根目录；塞进 `.claude-plugin/` 里 CC 一概不读，这是造插件最常见的错。
- **Plugin 内 Skill 会加命名空间前缀** `/plugin-name:skill-name`，避免和你的本地 Skill 撞名。
- **`author` 推荐写成对象** `{ "name": "..." }`，不是字符串——某些版本解析字符串会出错。
- **同时加载别超过 5 个**——每个 Plugin 都占上下文，多了会拖慢会话启动、挤占 token。
- **多 Plugin 同名命令冲突**：后加载覆盖先加载；用 `--plugin-dir` 顺序控制优先级。
- **Plugin 不绕过权限系统**——里面的 Skill/Hook 仍受 `settings.json` 的 allow/deny 约束。

> **最佳实践**：Plugin 是 Skills/Commands/Hooks/MCP/LSP/bin/settings 的**超集**（`Plugin = manifest + runtime resources + 文档`）。单一职责（每个 Plugin 专注一个领域）、清晰 README、版本用 SemVer、最小依赖、不硬编码密钥。
>
> 插件市场、社区市场、LSP 代码智能插件（pyright-lsp、gopls-lsp 等让 CC 实时看类型错误）见 [`12-命令速查表.md` 第 10 节](./12-命令速查表.md#10-plugins插件)。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
