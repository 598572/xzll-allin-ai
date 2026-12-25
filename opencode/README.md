# OpenCode（开源自托管首选）

> 各篇正文均对照 [opencode.ai/docs](https://opencode.ai/docs) 的 V2 文档核实（最近一次 2026-11-24）；OpenCode 迭代较快，版本以官方为准。

OpenCode（OC）是开源的终端 AI 编程 Agent——**开源、自托管、模型自由**。现行版 V2 是 client-server 架构：一个后台服务持有会话、插件、权限和其它状态，全屏 TUI、`mini`、浏览器 / 桌面、经 ACP 接入的编辑器都是它的客户端。Provider 层自带一份来自 models.dev 的 provider 与模型目录，大厂 API、国产模型、本地模型、企业网关走同一套接法。本目录 21 篇（含 1483 行命令速查），从装好、组件详解到 Server API 与企业管控，并附从 Claude Code 迁移的对照，讲清它是 CC 的最强开源自托管替代。

现行版是 V2（安装 `curl -fsSL https://opencode.ai/v2/install | bash`，npm 包 `@opencode/cli`），两条命令任选其一：

```bash
# macOS / Linux
curl -fsSL https://opencode.ai/v2/install | bash

# 装了 Node.js 的平台
npm install --global @opencode/cli
```

## 学习路径

按水平分三步走，不必一次读完：

1. **🟢 入门 · 装好、跑通、立规矩**：[01 安装与配置](./01-安装与配置.md) → [02 组件总览](./02-组件总览.md) → [03 AGENTS.md](./03-AGENTS.md) → [06 Command](./06-Command.md)；[12 命令速查表](./12-命令速查表.md) 和 [15 快捷键与 TUI](./15-快捷键与TUI.md) 当手册随查。
2. **🟡 上手 · 沉淀可复用件，管住边界**：[04 Provider](./04-Provider.md) → [05 Skill](./05-Skill.md) → [07 Permission](./07-Permission.md) → [08 MCP](./08-MCP.md) → [09 Agent](./09-Agent.md)，再补 [13 配置详解](./13-配置详解.md)、[14 内置工具](./14-内置工具.md)、[18 会话快照与压缩](./18-会话快照与压缩.md)、[19 Web 搜索与网络](./19-Web搜索与网络.md)。
3. **🔴 进阶 · 改程序本身，接进脚本与团队**：[10 Plugin](./10-Plugin.md) → [16 CLI 与 SDK](./16-CLI与SDK.md) → [20 Server 与 API](./20-Server与API.md) → [21 Console 与企业版](./21-Console与企业版.md)。

带着旧习惯来的先分流：从 Claude Code 过来的先读 [11 从 CC 迁移](./11-从CC迁移.md)，从 V1 升上来的先读 [17 V1 到 V2 迁移](./17-V1到V2迁移.md)，再回到上面的路径。

## 核心组件详解

V2 单独成页的组件比下面八篇多（Policies、References、Web search、Snapshots 等），全貌看 [02 组件总览](./02-组件总览.md)；这八篇是日常最常改的。**不用一次学完，先用两块撑起日常，剩下按场景补。**

| 组件 | 一句话主题 | 难度 |
|---|---|---|
| [AGENTS.md](./03-AGENTS.md) | 项目指令文件，V2 官方页叫 Instructions：全部加载、就近优先拼接，同目录压过 `CLAUDE.md` | 🟢 入门 |
| [Provider](./04-Provider.md) | 模型提供方，模型层开放的载体：自带 models.dev 目录，多数先连账户再选模型 | 🟡 上手 |
| [Skill](./05-Skill.md) | 可复用工作流，`SKILL.md` 按需加载，兼容 Claude Code 的技能目录 | 🟡 上手 |
| [Command](./06-Command.md) | 自定义斜杠命令，一段固定 prompt 绑到 `/名字`，同名覆盖内置命令（V2 官方页未重核，以官方为准） | 🟢 入门 |
| [Permission](./07-Permission.md) | 权限控制：`permissions` 规则数组，`allow` / `ask` / `deny` 三态，另有只收紧的 `policies` | 🟡 上手 |
| [MCP](./08-MCP.md) | 外部连接，server 配在 `mcp.servers` 下，与 Claude Code 协议互通 | 🟡 上手 |
| [Agent](./09-Agent.md) | 主 / 子代理，内置 Build / Plan / General / Explore，用 `subagent` 工具派活 | 🟡 上手 |
| [Plugin](./10-Plugin.md) | 插件：`Plugin.define({ id, setup(ctx) })`，在 Server / TUI / GUI / RPC 各层加工具、hook 与事件订阅 | 🔴 进阶 |

## 其余正文

| 文件 | 主题 | 难度 |
|---|---|---|
| [01 安装与配置](./01-安装与配置.md) | V2 安装 + `/connect` 接模型 + 多种入口（TUI、`mini`、浏览器与桌面、编辑器）+ 首次跑通验证与排障 | 🟢 入门 |
| [02 组件总览](./02-组件总览.md) | V2 组件地图：按立规矩 / 接模型 / 管权限 / 连外部 / 改代码 / 长会话 / 运行七组排（含架构图） | 🟢 入门 |
| [11 从 CC 迁移](./11-从CC迁移.md) | 迁移而非翻译：概念对照表 + 六段可跟做的迁移操作（记忆、权限、Hooks、Skills / Subagent、MCP、CI） | 🟡 上手 |
| [12 命令速查表](./12-命令速查表.md) | 1483 行完整命令与配置语法检索，含 V1 到 V2 改名对照 | 🟢 入门 |
| [13 配置详解](./13-配置详解.md) | 三份文件各管一段 + 6 级权威 + 环境变量 + 顶层字段总表 | 🟡 上手 |
| [14 内置工具](./14-内置工具.md) | 17 个内置工具逐个讲透 + 权限三态 + 附件 / References / Skills 与工具的关系 | 🟡 上手 |
| [15 快捷键与 TUI](./15-快捷键与TUI.md) | Leader key + 完整快捷键表 + which-key，键位配在全局 `cli.json` | 🟢 入门 |
| [16 CLI 与 SDK](./16-CLI与SDK.md) | CLI 子命令全表（`run` / `serve` / `service` / `pair` / `api` / `acp`）+ `@opencode/client` 与 `@opencode/sdk` 编程 | 🔴 进阶 |
| [17 V1 到 V2 迁移](./17-V1到V2迁移.md) | 配置原地可用，真正要重写的只有插件、Server API 和终端客户端配置；分步清单与回退 | 🟡 上手 |
| [18 会话快照与压缩](./18-会话快照与压缩.md) | `/undo` 快照回退、上下文压缩、缓存保活、格式化器的触发条件与配置字段 | 🟡 上手 |
| [19 Web 搜索与网络](./19-Web搜索与网络.md) | 五个搜索 provider、出站代理与证书、附件、References | 🟡 上手 |
| [20 Server 与 API](./20-Server与API.md) | 后台服务的认证、Location、会话接口与事件流，自托管、客户端与服务端嵌入 | 🔴 进阶 |
| [21 Console 与企业版](./21-Console与企业版.md) | 官方网关 Console 与 Go 订阅、Workspace 成员 / SSO / 预算，企业策略 | 🔴 进阶 |

**配套阅读**：[Claude Code 目录](../claude-code/)（闭源旗舰，含 [命令速查](../claude-code/12-命令速查表.md)）· [Codex 三工具横评](../codex/03-与CC-OpenCode对比.md) · [Loop 工程](../loop工程/)。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
