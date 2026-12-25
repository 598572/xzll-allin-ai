# Codex 与 Claude Code / OpenCode 的分工对比

> 能力面对比，逐项对照三家官方文档核实于 **2026-08-27**（Codex 文档按当月版）。本篇刻意不写性能与跑分类断言——那类结论保质期太短。
>
> **2026-11-24 复核**：Claude Code 一列按官方 features-overview 重对；Codex 一列按 `AGENTS.md`、Rules、Import 三页补齐；文末新增「第四个选项：Gemini CLI」。这一轮没重核到的格子，表里写明出处。
>
> **2026-11-25 返工**：OpenCode 一列整列按 V2 官方文档重核，上一轮「只拿到 API 索引页、其余沿用 2026-08-27 的结论」的口径作废，那批结论出自 V1。依据是 `opencode.ai/docs` 下的文档区各页（Config、Permissions、Policies、Instructions、Commands、Agents、Skills、Plugins、MCP servers、Models、Providers、Compaction、Snapshots、Tools、Migrate from V1）、CLI 区各页、Build 区（plugins / client / sdk）、API 参考和它链接的 OpenAPI 文档、Console 的 intro / Go / Billing / Harnesses，2026-11-23 抓取，清单见 §2.8。官方文档没讲清的格子只写维度并链到本仓库的 OpenCode 章；其余格子按官方原文写，容易过期的几格后面附了章节链接。
>
> **2026-11-25 复核（Claude Code 与 Gemini CLI 两列）**：逐格对照 Claude Code 官方文档（features-overview、memory、commands、cli-reference、agents、agent-teams、sub-agents、skills、plugins overview、mcp、permissions、sandboxing、platforms、claude-code-on-the-web、web-quickstart、routines、slack、code-review、code-review-local、code-review-customize、worktrees、model-config、authentication、costs、context-window、llm-gateway、headless 各页）与 Gemini CLI 官方文档（installation、cli-reference、sandbox、configuration、troubleshooting 各页）重核；改正了 26 处（CC 一列 21 处、Gemini CLI 5 处），依据写在各格备注列。

---

## 0. 先把话说在前面：三款编程 Agent 的通用选型视角

先说你大概率遇到的情况：看到同事用某款工具改代码又快又稳，想跟风，但一搜发现三款都叫「AI 编程 agent」，不知道从哪下手。这篇就是干这个的——**按「你的工作流长什么样」而不是「谁的模型强」来分**。

当前主流的编程 Agent 三款：**Claude Code（简称 CC，Anthropic 官方）**、**OpenCode（简称 OC，开源、模型层开放）**、**Codex（OpenAI 官方）**。三款工具定位互补：

1. **桌面 GUI 对照 / 第二意见**（Codex App 补足终端工具的可视化短板）
2. **生态参照**（了解同类工具差异，方便团队按场景选型）

也就是说：**本篇不参与"谁更强"的口水战**。Codex、CC、OC 都是成熟的 AI 编码 agent，差异在工作流重心，不在"模型名 / 跑分 / 价格"。读完本篇你应该能回答：

- 我的团队目前主要在哪种界面工作？终端、GUI、还是 IDE？
- 我们最常见的任务是哪一类？本地多线程、终端自动化、还是 PR Review？
- 哪个工具的强项更匹配我们当前的工作流？

这轮复核把第四个选项 Gemini CLI 也摆上了桌，放在 §11。它不推翻上面的结论，只在几个具体条件下才值得进候选。

**这次复核改了什么**（老读者不用逐格找）：

| # | 改动 | 依据 |
|---|------|------|
| 1 | CC 的多 agent 协作按官方现行口径是五种并行方式：Subagents、Agent view、Agent teams（实验性，默认关闭）、Dynamic workflows、Projects；能力总览表里另列 Cross-session messaging | features-overview 能力表、agents（Run agents in parallel）、agent-teams 三页 |
| 2 | CC 的 Hooks 从「跑脚本」扩成五种形态：shell 命令、HTTP 请求、MCP 工具调用、LLM prompt、subagent | features-overview |
| 3 | 两家项目指令的合并语义分开写：CC 各层叠加、冲突交给模型判断；Codex 按顺序拼接、靠后的盖住靠前的 | features-overview、Codex `AGENTS.md` 页 |
| 4 | Codex 一列补全 `AGENTS.override.md`、别名文件名、32 KiB 上限的确切规则，以及 Rules 和 `/import` | Codex `AGENTS.md`、Rules、Import 三页 |
| 5 | OpenCode 一列标明 V2 的 HTTP API 是 Experimental，并给出可核对的端点 | OpenCode V2 的 API 索引页 |
| 6 | CC 文档地址更新为 `code.claude.com/docs` | 抓取页面的文档索引与内链 |
| 7 | OpenCode 一列换成 V2 口径（2026-11-25 返工）：桌面应用、Web 界面由 ❌ 改 ✅，IDE 集成改走 ACP，权限、自定义命令、Hooks、压缩、SDK、订阅档名全部重写 | OpenCode V2 官方文档各页，见 §2.8 |
| 8 | CC 一列与 §11 的 Gemini CLI 按官方文档逐格重核（2026-11-25）：补上云端会话、`/import`、原生读 `AGENTS.md`、内置沙箱、auto memory、`/code-review` 的官方口径；「本地模型走 MCP / 代理」改成官方口径（模型只有 Claude、没有本地模型章节，实际靠 `ANTHROPIC_BASE_URL` 指向 Anthropic 兼容端点，非官方支持）；Gemini CLI 的沙箱改成默认关闭，装法由三种改五种（npx、npm、Homebrew、MacPorts、Anaconda） | Claude Code 与 Gemini CLI 官方文档各页，页名见文首复核说明和「参考来源」 |

---

## 1. 三者一句话定位

| 工具 | 一句话定位 | 工作流重心 |
|------|-----------|-----------|
| **Claude Code（CC）** | Anthropic 官方 CLI coding agent，覆盖 terminal / IDE / desktop / browser 多端 | 终端 + 多端接力、`CLAUDE.md`、Skills、Hooks、MCP、Subagents |
| **OpenCode（OC）** | 开源 coding agent，官方自述有终端、桌面应用、Web 应用三种形态；现行版是 V2（npm 包 `@opencode/cli`），几种界面连的是同一个后台服务 | 多模型自由切换、本地模型、可程序化扩展（HTTP API、Client、SDK、插件、ACP） |
| **Codex** | OpenAI 官方 coding agent，产品矩阵含桌面应用（现随 ChatGPT desktop app 分发）/ CLI / Web / Cloud / SDK | 桌面可视化 Review + Cloud handoff + 多线程并行 |

> CC + OC 在**终端工作流、多模型灵活性、可程序化扩展**上组合最完整，适合需要深度读老代码、跑老测试、改老配置的存量项目场景。Codex 的强项在桌面可视化 Review 和云端 handoff，是另一种工作哲学。

OpenCode 现行版是 V2：文档站的版本切换器里 V2 标着 latest，旧版留在 `/v1/docs`；V2 的安装脚本是 `https://opencode.ai/v2/install`，npm 包是 `@opencode/cli`，V1 和 V2 都用 `opencode` 命令。V1 项目升级前先读 [OC/17](../opencode/17-V1到V2迁移.md)。

---

## 2. 三个工具的能力对照

### 2.1 入口与界面

| 维度 | Claude Code | OpenCode | Codex |
|------|-------------|----------|-------|
| 终端 CLI | ✅ 主入口 | ✅ 主入口：`opencode` 开全屏 TUI，`opencode mini` 是极简界面，`opencode run` 非交互执行 | ✅ `codex` |
| 桌面应用 | ✅ Desktop app | ✅ OpenCode Desktop：macOS / Windows / Linux（`.deb`、`.rpm`、AppImage） | ✅ macOS / Windows 正式版 + Linux 预览版（`.deb`/`.rpm`），即 ChatGPT desktop app；能从 Claude Code、Claude Cowork、Cursor 导入旧设置 |
| IDE 集成 | ✅ VS Code / JetBrains 等 | ✅ 走 ACP：`opencode acp` 起 Agent Client Protocol 服务，官方示例是接 Zed | ✅ 扩展 ID `openai.chatgpt` 通吃 VS Code / Cursor / Windsurf，另有 Xcode 编程智能与 JetBrains AI Assistant 内置 agent；IDE 扩展复用所连 Codex 主机的本地记忆库 |
| 浏览器 / Web | ✅ Claude Code on the web（claude.ai/code）：云端会话，默认跑在 Anthropic 托管的隔离 VM 里，断开后继续跑；用不到你本地的配置和工具。Pro / Max / Ultra / Team 套餐可用。见 [CC/21](../claude-code/21-多端协同.md)（claude-code-on-the-web、web-quickstart、platforms 页） | ✅ 自带 Web 界面，和 TUI 由同一个 server 提供，默认开启、有密码保护；`opencode pair` 打印一次性登录链接（5 分钟过期、只能用一次）。没有托管云任务，见 §2.8 | ✅ Codex Web / Cloud（chatgpt.com/codex），可从 GitHub/GitLab(β)/Linear/Slack 派任务 |
| SDK / 编程调用 | ✅ Claude Agent SDK | ✅ `opencode run`（非交互）、`opencode api`、`@opencode/client`（连服务器）、`@opencode/sdk`（嵌进自己的进程）；HTTP API 官方标 Experimental，见 §2.8 | ✅ Codex SDK（Python / Node） + 官方 GitHub Action `openai/codex-action` |
| 后台 / Cloud | Hooks（生命周期事件）+ 云端会话 + 云托管 scheduled tasks（原 Routines，研究预览：按时间表、API 调用或 GitHub 事件触发，跑在 Anthropic 托管的云上或自托管环境里）+ Slack 里 `@Claude` 派活（旧版 Slack 集成，仅 Pro / Max / Ultra 账号）。见 [CC/21](../claude-code/21-多端协同.md)（routines、platforms、slack 页） | 无托管 Cloud。server 可以自托管：`opencode serve` 放在远程主机或容器里，客户端用 `opencode --server <url>` 连；官方发 Docker 镜像 `ghcr.io/anomalyco/opencode` | ✅ Codex Cloud（chats 并行、隔离环境，强项） |
| 导入别家 Agent 的设置 | `/import`：把 OpenAI Codex、Google Gemini CLI 或 Cursor 的指令文件、MCP servers、commands、subagents、skills 搬进 CC，`--dry-run` 只预览；Bedrock、Google Cloud 的 Agent Platform、Microsoft Foundry、Claude Platform on AWS 和 Claude apps gateway 会话里不可用。见 [CC/04](../claude-code/04-Commands.md)（commands、memory 页） | 无一键导入命令，靠兼容读取：目录里没有 `AGENTS.md` 就读同目录的 `CLAUDE.md`（全局同理），`.claude/skills`、`.agents/skills` 下的 skill 自动发现；步骤见 [OC/11](../opencode/11-从CC迁移.md) | ✅ CLI 的 `/import`（Claude Code、Cursor）；桌面端另有 Claude Cowork，见 §5 |

> 看完这行别平均用力：**三家差距最大的一格是「浏览器 / Cloud」**——Codex 把「云端隔离环境跑任务 + 从 GitHub PR / GitLab MR / Linear / Slack 派活 + 改动回流本地审」做成了成品；CC 按官方文档也有云端会话（隔离 VM 里克隆仓库、推分支，`--teleport` 把会话拉回终端）和 Slack 里的 `@Claude`，OpenCode V2 没有托管云（见 §2.8）。如果你的团队已经重度用 GitHub 或 Slack 协作，这一格会直接影响要不要上 Codex。其他格子（终端 CLI、IDE）三家都有，选哪个不构成决策依据。

### 2.2 项目指令与配置

| 维度 | Claude Code | OpenCode | Codex |
|------|-------------|----------|-------|
| 项目指令文件 | `CLAUDE.md`：各层**叠加**（additive）。当前目录及以上的文件启动时加载，子目录文件进入该目录干活时才加载；冲突时由模型自行判断调和；支持 `@path` 引入其它文件；v2.1.277 起也能原生读 `AGENTS.md`（工作目录及以上没有 `CLAUDE.md` 时默认读它，两份都在则默认只读 `CLAUDE.md`）。见 [CC/03](../claude-code/03-CLAUDE.md)（features-overview、memory 页） | `AGENTS.md`：先读全局 `~/.config/opencode/AGENTS.md`，再把工作目录往上到项目根的每一份合并进来，各层**叠加**，官方明说不解决它们之间的冲突；工作目录下层的文件在 agent 读到那片区域时才加载；同目录没有 `AGENTS.md` 就读 `CLAUDE.md`。见 [OC/03](../opencode/03-AGENTS.md) | `AGENTS.md`：全局 → 仓库根 → 当前目录逐层拼接，越近越靠后、越靠后越优先；每个目录最多取 1 个文件；合计上限默认 32 KiB |
| 覆盖文件与别名 | 官方文档里没有覆盖文件；读 `AGENTS.md` 时明说不读 `AGENTS.local.md`、`AGENTS.override.md` 和 `.agents/` 下的任何文件；按路径生效靠 `.claude/rules/` 加 `paths` frontmatter（memory 页） | 没有覆盖文件；同目录的 `AGENTS.md` 优先于 `CLAUDE.md`。要追加别的文件、glob 或 URL，用 `instructions` 数组 | `AGENTS.override.md` 压过同目录 `AGENTS.md`；旧文件名可登记进 `project_doc_fallback_filenames` |
| 用户全局配置 | `~/.claude/` | `~/.config/opencode/`：`opencode.json(c)`、全局 `AGENTS.md`、终端设置 `cli.json`；项目级写 `opencode.json(c)` 或 `.opencode/opencode.json(c)`。见 [OC/13](../opencode/13-配置详解.md) | `~/.codex/`：`config.toml`（0.134+ 起 profile 是独立文件）、全局 `AGENTS.md`、`rules/` |
| 权限 / 沙箱 | settings + permissions + 内置沙箱（sandboxed Bash tool：OS 级限制 shell 命令能写的目录、能连的域名，默认关闭）+ hooks；「必须每次成立」的规则用 `PreToolUse` hook 拦截。见 [CC/14](../claude-code/14-设置与权限.md)、[CC/15](../claude-code/15-沙箱.md)（permissions、sandboxing 页） | `opencode.jsonc` 的 `permissions`：有序规则，每条 `action` / `resource` / `effect`（`allow`、`deny`、`ask`），后写的赢；出厂的基础策略是全放行，只有读 `.env` 会问（`plan`、`explore` 等内置 agent 另有自己的限制）。组织级硬禁令另走 `policies`。官方文档未提供 OS 级沙箱：`shell` 以宿主用户的文件系统、进程、网络权限运行。见 [OC/07](../opencode/07-Permission.md) | `-s` sandbox + `-a` approval + Rules（Starlark 写的 `prefix_rule`，实验性）+ 权限 profile；平台实现 macOS Seatbelt / Linux bubblewrap(Landlock+seccomp) / Windows 原生沙箱 |
| 自定义命令 | `.claude/commands/`；现行口径是「反复输入的 prompt 存成 user-invocable skill，用 `/<name>` 调」 | `.opencode/commands/<name>.md`（全局放 `~/.config/opencode/commands/`），正文就是 prompt 模板，支持 `$ARGUMENTS` 和 `$1` 位置参数，也能插 shell 命令的输出；`subagent: true` 可交给后台子会话。见 [OC/06](../opencode/06-Command.md) | Skills + App commands；从 Claude Code 导入时 slash commands 落成 Skills |
| Hooks | ✅ 事件驱动：shell 命令、HTTP 请求、MCP 工具调用、LLM prompt 或 subagent；多来源 hooks **合并**，命中事件的都会触发 | ✅ 有，写在插件里，没有独立的 hooks 配置文件：`tool` 的 `execute.before` / `execute.after`、`shell` 的 `create.before`、`session` 的 `prompt` / `context` / `compaction`、`permission` 的 `evaluate`；已配置的 `deny` 是终局，不进 hook。见 [OC/10](../opencode/10-Plugin.md) | ✅ 有（导入后行为可能有差异，见 §5；事件表见 [07](./07-MCP与Hooks.md)） |
| 代码智能 | ✅ Code intelligence：接语言服务器做符号级跳转和实时类型错误，按语言装 code intelligence plugin | ❌ V2 不跑语言服务器，也不暴露 LSP 工具和诊断；官方让改用项目自己的 lint、typecheck、编译器命令。改完文件可以接 formatter（`formatter: true`） | 本篇资料未涉及，以官方为准 |

> 配置层面别被术语吓住，一句话就能分清：**两家的项目指令文件都是「各层内容一起进上下文」，只是名字不同（`CLAUDE.md` vs `AGENTS.md`）**。但冲突时谁赢，两家不一样，见下。真正的坑在沙箱和审批模型不等价——CC 的 permissions + hooks 治理最深，Codex 的 `-s` / `-a` 两维加 Rules 更直接。把 CC 的权限规则原样抄进 Codex 是新手最常踩的雷，见 §8。

#### 两家项目指令文件怎么合并（这轮纠正最多的一格）

旧版这里写的是「CC 和 Codex 都遵循越靠近当前目录越优先」。按现行文档，这句只对 Codex 严格成立。拆开看：

| 问题 | Claude Code | Codex |
|------|-------------|-------|
| 什么时候读 | 启动时读当前目录及以上；子目录文件在进入该目录工作时加载 | 每次运行构建一次指令链（TUI 通常一个启动的会话算一次），没有缓存 |
| 读哪些目录 | 当前目录往上，加上之后进入的子目录 | 项目根（通常是 Git 根）到当前目录；找不到项目根就只看当前目录 |
| 同一目录多个文件 | 项目文件可放 `./CLAUDE.md` 或 `./.claude/CLAUDE.md`；同目录的 `CLAUDE.local.md` 排在 `CLAUDE.md` 之后；有 `AGENTS.md` 时默认只读 `CLAUDE.md`，在 `/config` 里把 Project instructions 设成 `claude-md-and-agents-md` 才两份都读（memory 页） | 按 `AGENTS.override.md` → `AGENTS.md` → 别名名单的顺序取第一个，每个目录最多 1 个 |
| 怎么合并 | 各层同时进上下文（additive） | 从根往下拼接，文件之间空一行隔开 |
| 冲突谁赢 | 由模型自行判断调和 | 靠后的（更近的）覆盖靠前的，因为它在合并后的 prompt 里位置更后 |
| 怎么按路径生效 | 规则放 `.claude/rules/`，加 `paths` frontmatter，动到匹配文件才加载 | 把文件放到离它管的代码最近的目录；想让它生效就从那个目录启动 |
| 篇幅建议 | 经验法则：200 行以内，长了就把参考资料挪去 skill 或拆进 `.claude/rules/` | 合计超过 `project_doc_max_bytes`（默认 32 KiB）就不再追加文件 |

这张表对存量项目有一个直接后果。单体仓库、子目录各有规矩时：CC 从仓库根启动，子目录规则会在你动到那个目录时补进来；Codex 从仓库根启动，只拿到根这一份，子目录规则要等你在子目录里启动才进链。官方给的做法是 `codex --cd`：

```bash
# 从仓库根启动：全局 → 仓库根
codex --ask-for-approval never "Summarize the current instructions."

# 从子目录启动：全局 → 仓库根 → services/payments 的 override
codex --cd services/payments --ask-for-approval never "List the instruction sources you loaded."
```

第二条的预期输出：全局文件排第一，仓库根的 `AGENTS.md` 第二，payments 的 override 最后。发现规则和记忆的全套机制见 [04](./04-AGENTS与记忆.md)。

#### 强制点对照：CC 靠 hook，Codex 靠 Rules 加沙箱

CC 的 features-overview 把话说得很直：写在 `CLAUDE.md` 或 skill 里的「不要动 `.env`」只是一个请求，不是保证；`PreToolUse` hook 拦截才是强制。Codex 这边与之对应的是 Rules：决定哪些命令可以在沙箱外跑，用 Starlark 写 `prefix_rule`，官方标注为实验性。

| 你想保证的事 | Claude Code 的落点 | Codex 的落点 |
|---------------|--------------------|--------------|
| 改完文件必跑 lint | `PostToolUse` hook，把报错回传给模型 | Codex Hooks（细则见 [07](./07-MCP与Hooks.md)） |
| 某类命令一律禁止 | `PreToolUse` hook 拦截 | `prefix_rule` 的 `decision = "forbidden"` |
| 某类命令每次都要确认 | permissions | `prefix_rule` 的 `decision = "prompt"` |
| 某类命令免确认 | permissions | `prefix_rule` 的 `decision = "allow"`；在 TUI 里加进允许列表，Codex 会写进 `~/.codex/rules/default.rules` |
| 组织统一管控 | managed policies | 管理员在 `requirements.toml` 里强制 `prefix_rule` |

迁移时别把 CC 的 hook 脚本原样搬过来，先问一句：这条 hook 是「必须每次发生的动作」，还是「某类命令的开关」？前者在 Codex 里还是 hook，后者改成一条 `prefix_rule` 更干净。Rules 的字段全表和复合命令的判定规则见 [04](./04-AGENTS与记忆.md)。

### 2.3 扩展生态

| 维度 | Claude Code | OpenCode | Codex |
|------|-------------|----------|-------|
| MCP（外部工具） | ✅ 强生态；同名服务器按 local > project > user 取一 | ✅ `opencode mcp add` / `list` / `auth` / `logout` 管理，配置写 `mcp.servers.<name>`（`type` 为 `local` 或 `remote`），远程 server 默认走 OAuth；TUI 里用 `/mcps` 看连接、做登录 | ✅ `codex mcp` 管理；skill 依赖 MCP 时在 `agents/openai.yaml` 里声明，Codex 会自动装好接上 |
| Skills | ✅ `.claude/skills`；同名按 managed > user > project 取一；可以用 `context: fork` 在隔离上下文里跑 | ✅ `.opencode/skills/<id>/SKILL.md`（全局放 `~/.config/opencode/skills`）；每一步只把 ID、名称、描述列给模型，模型调 `skill` 工具才加载正文；`.claude/skills`、`.agents/skills` 也自动发现 | ✅ 仓库放 `.agents/skills`，个人放 `~/.agents/skills`；渐进披露：先给元数据（`name`、`description`），选中才读 `SKILL.md`，用到才读 references 或跑 scripts |
| Plugins | ✅ Plugins + marketplaces：把 skills、hooks、subagents、MCP servers 打包成一个安装单元；插件 skill 带命名空间（如 `/my-plugin:review`） | ✅ npm 包或本地目录，写进 `plugins` 数组，`opencode plugin add` / `list` / `update` / `remove` 管理；一个包可以带 server、TUI、GUI（Desktop，实验性）三种入口 | ✅ Codex Plugins + marketplace；Skill 是编写格式，plugin 是安装分发单元 |
| 多 agent 协作 | 官方并行方式总览列了五种：Subagents（独立上下文，只回传摘要；可用 `skills:` 预载 skill；Claude 起过名字的 subagent 之间可以互发消息）、Agent view（`claude agents`，研究预览）、Agent teams（实验性，默认关闭）、Dynamic workflows（Claude 写脚本，在后台跑一批 subagent，回一个结果）、Projects（claude.ai/code 或桌面端，公开测试）；另有 Cross-session messaging（你自己开的两个会话之间传话）（features-overview、agents、agent-teams 页） | ✅ subagent：内置 `general`、`explore`，可自定义（`agents.<id>` 配 `mode: subagent`）；在独立子会话、全新上下文里后台跑，用自己的权限，空闲时向父 agent 回报；默认不能再派 subagent（`experimental.subagent_depth` 为 `1`） | ✅ Subagents（`multi_agent` feature） |
| 输出形态 | Output styles（定角色、语气、响应格式，一次只开一个）；Artifact（把会话输出发布成可交互的私有网页） | 官方文档未提供输出风格类能力；API 参考里只有一组标 Experimental 的 `experimental.artifacts.*` 接口，没有使用说明 | 本篇资料未涉及 |
| 后台 / 周期任务 | Hooks + 云托管 scheduled tasks | 实验性 automations：API 里是 `experimental.automation.*`，触发方式有按间隔（`every`）、指定时刻（`at`）、`cron` 和 MCP 事件，动作有发 prompt、跑 shell、跑 Code Mode；配置项 `automations` 默认开启。脚本 / CI 用 `opencode run` | ✅ Scheduled tasks：桌面/网页可管，支持时间表与 Gmail/Slack/GitHub 事件触发（CLI/IDE 无管理端） |
| 记忆 | auto memory（Claude 自己沉淀的自动记忆，本地会话默认开，`/memory` 里开关）+ `CLAUDE.md`，见 [CC/03](../claude-code/03-CLAUDE.md)（memory 页） | 官方文档未提供独立的记忆功能；常驻指令靠 `AGENTS.md`，见 [OC/03](../opencode/03-AGENTS.md) | ✅ Memories（本地记忆库，默认关）+ Computer History（macOS，默认关），见 [04](./04-AGENTS与记忆.md) |

> 两个安全边界要记住：其一，定时任务无人值守时跑在 `approval_policy = "never"` 下（组织策略允许时），沙箱照常生效，所以给它配 worktree 或窄权限是标配动作；其二，**Cloud 任务默认在 agent 阶段断网**（环境配置脚本例外，要装依赖），要联网得在环境设置里显式开「On」，还能加域名白名单和只放行 GET/HEAD/OPTIONS。

多 agent 这一格别只看「有没有」，看**谁来决定下一步**。CC 的 subagent 是 Claude 每一轮自己决定派谁；Dynamic workflow 是脚本决定，适合「一批 subagent 不够用」或者「结论要交叉核对之后再给你看」的活，比如全库审计、大迁移。这是 CC 相对另外两家最值得写进选型表的差异。

### 2.4 审查与可视化

| 维度 | Claude Code | OpenCode | Codex |
|------|-------------|----------|-------|
| Diff 查看 | 终端 `/diff` 或 `git diff`；Desktop app 有 diff view，可逐文件看改动、按行写评论（commands、desktop 页） | ✅ TUI 内置 `/diff`：范围可选全部、已提交、未提交、最近一轮，split 或 unified 视图，按 `m` 标记已审阅；Desktop 有 review 面板 | ✅ App Review 面板（强项） |
| Inline 评论 | `/code-review --comment` 把发现贴到 GitHub PR 的行内（GitLab MR 上是一条 note）；官方托管的 Code Review（Team / Enterprise 计划）自动审每个 PR 并留行内评论。见 [CC/22](../claude-code/22-代码审查与安全扫描.md)（code-review、code-review-local 页） | PR 行内评论走外部工具；桌面和 Web 界面可以对代码行加 comment，随下一条提示词发给模型（只见于 GUI 插件 API 文档） | ✅ Review 面板 inline comments |
| `/review` 命令 | ✅ 内置 `/code-review`（`/review` 是其别名），见 [CC/22](../claude-code/22-代码审查与安全扫描.md) | 无内置；官方示例是建 `.opencode/commands/review.md`，把一条 prompt 变成 `/review` | ✅ 内建 `/review` |
| 工作树 / worktree | ✅ `claude --worktree <name>`（或 `-w`）：新建 worktree 并在里面启动，默认建在仓库根的 `.claude/worktrees/<name>/`；Desktop app 也能在独立 worktree 里开会话（worktrees 页） | ✅ TUI 的 Move session 对话框里可以新建 worktree、把会话移过去、删除 worktree；模型有 `worktree_create` / `worktree_list` / `worktree_remove` 工具；新建位置由 `worktree.directory` 配置 | ✅（App worktree 线程） |
| 审查规则写在哪 | `/code-review` 跟 `CLAUDE.md`，官方明说不读 `REVIEW.md`；仓库根的 `REVIEW.md` 只管官方托管的 Code Review 服务（code-review-local、code-review-customize 页） | `AGENTS.md`、自定义命令（`.opencode/commands/review.md`），或专用的 `reviewer` subagent（`.opencode/agents/reviewer.md`，可以 `deny` 编辑） | 离代码最近的 `AGENTS.md` 里的 `## Code Review Rules` 小节：仓库级检查放根文件，服务级检查放嵌套文件 |

> 这行是 Codex 相对 CC / OC 最实在的差异化：**App 的 Review 面板 = 可视化 diff + inline 评论 + worktree 线程**，把「改完自己看一眼再合」这个动作做得最顺（OpenCode 的桌面端也有 review 面板，只是官方文档讲得少；CC 的 Desktop app 同样有能按行写评论的 diff view）。终端党可能觉得无所谓，但团队协作时「看得见改动」的价值比想象中大——新同学上手、代码评审、复盘都靠它。

Codex 在 GitHub 上做代码审查时，规则不写在设置里，而是写进 `AGENTS.md`。官方对写法有三个要求：规则要短；写清要标记的行为和安全路径或例外；格式和 lint 检查留给 CI。

```md
## Code Review Rules

### Experiment cohorts

- Do not filter treatment comparisons on post-exposure behavior, including conversion or retention.
  Safe path: build cohorts from assignment or exposure; report conversion as an outcome.
```

### 2.5 多模型支持

| 维度 | Claude Code | OpenCode | Codex |
|------|-------------|----------|-------|
| 默认模型 | Claude（Anthropic） | 没有写死的默认：`opencode.jsonc` 的 `model` 写 `provider/model`；没配或不可用时回落到最新的可用模型 | OpenAI 系列（2026-08-27 核实时官方文档的默认示例是 `gpt-5.6`，另有 Sol/Terra/Luna 等变体命名；迭代快，以官方目录为准） |
| 切换模型 | `--model` 启动时指定，或会话内 `/model`，或 settings 的 `model` 字段（model-config、cli-reference 页） | ✅ 会话内 `/models`（或 `Ctrl+X` 再按 `M`）；`opencode run --model` 指定单次；`/connect` 接 provider | `-m` / `--oss` / profile 文件 / 会话内 `/model` |
| 本地模型 | Anthropic 官方文档没有「接本地模型」的章节，模型目录只有 Claude。实际能接：用官方给企业网关留的 `ANTHROPIC_BASE_URL` 加 `ANTHROPIC_AUTH_TOKEN` / `ANTHROPIC_API_KEY`，把地址指向 Anthropic 兼容端点（Ollama 自带，国产厂商也普遍提供）。这是兼容层方案，不是 Anthropic 官方支持的路径。做法见 [CC/01](../claude-code/01-安装与配置.md) 第六节、[本地模型/05](../本地模型/05-接入编码工具.md) 路线 A；网关的官方口径见 [CC/25](../claude-code/25-企业部署与管控.md)（llm-gateway 页） | ✅ 自动发现本机的 Ollama、LM Studio、vLLM；其它 OpenAI 兼容服务手写一个 provider | ✅ `--oss --local-provider ollama\|lmstudio` |
| 多 provider | 模型只有 Claude 一家；渠道有 Anthropic API、Amazon Bedrock、Google Cloud 的 Agent Platform、Microsoft Foundry 等（authentication、model-config 页） | ✅ 自带 provider 与模型目录；同一个 provider 可以存多个账号，`opencode auth switch` 切换；OpenAI 也能用 ChatGPT 订阅登录 | 主要 OpenAI（+ 本地 Ollama/LM Studio） |

> 这一行的**决策价值最低**——因为「哪个模型最强」保质期太短，不该进选型表。真正值得记的是一句话：**想「按任务换模型」（Claude / GPT / Gemini / 本地）的人，选 OC；想用某家全家桶 + 桌面体验的人，选 CC 或 Codex**。剩下的交给工作流需求，别交给模型名。

### 2.6 计费结构对比（2026-11-17 增补）

跑分不比，但**计费结构**是相对稳定的可核实事实——它决定你的月账单形态（2026-11-17 增补；具体单价与额度随时调整，以各家官方定价页为准）：

| 维度 | Claude Code | OpenCode | Codex |
|------|-------------|----------|-------|
| 计费形态 | **双轨**：Claude 订阅（个人 Pro / Max / Ultra，团队版 Team / Enterprise，额度含在套餐里）或按量（Anthropic API 按 token 计费，也可走 Amazon Bedrock、Google Cloud 的 Agent Platform、Microsoft Foundry）。见 [CC/01](../claude-code/01-安装与配置.md)（authentication、costs 页） | **三轨**：① 自带各家 API key 或订阅，按各家的账单算（OpenAI 可以直接用 ChatGPT 登录）；② OpenCode Console 的模型按量付，预付额度，Console 本身不收席位费；③ 自家订阅 OpenCode Go / Go Plus / Go Teams，$10 / $40 / 每人 $20 一个月，包月额度外加 5 小时（月额度的 20%）和每周（50%）两个限速窗口。见 [OC/21](../opencode/21-Console与企业版.md) | **双轨**：ChatGPT 订阅额度（Plus/Pro/Business）或 OpenAI API 按量 |
| 订阅档适合 | 重度日用（额度内边际成本≈0） | 想一个订阅用一批模型的人（Go 的付费模型共用一份额度） | 重度日用 |
| API 按量适合 | 团队/CI 可核算成本 | 已有多家 key、想精确控成本的 | 团队/CI |
| 省钱杠杆 | prompt caching（前缀缓存读价约为原价一折，见 [CC/19](../claude-code/19-上下文与成本.md)） | 自选便宜模型 + 提示词缓存（断点自动打；`settings.cache.ttl` 可申请更长的缓存寿命，`warming` 能给缓存保活，默认关） | prompt caching + 思考档位调低 |

选型口诀：**个人重度→订阅；团队/CI→API 按量；模型杂食→OC 的 BYOK**。评估任何一档时把「你的缓存命中率」算进去（Agent 负载前缀稳定，命中率天然高）——裸单价对比在高缓存命中率下会失真一倍以上。

### 2.7 上下文管理机制对比（纯机制，不随模型变）

三家长会话怎么不撑爆窗口，机制各有设计（这是**不随模型换代过期**的结构对比）：

| 维度 | Claude Code | OpenCode | Codex |
|------|-------------|----------|-------|
| 自动压缩 | auto-compact（接近上限自动触发，阈值可 `/autocompact` 调） | `compaction.auto`（默认开）在接近上限时触发；`buffer`（默认 `"15%"`，至少 16k token）定留白，`keep.tokens`（默认 `15000`）定摘要旁边原样保留多少近期对话；`background`（默认开）提前写好摘要；部分 provider 可改用 `native` 原生压缩。见 [OC/18](../opencode/18-会话快照与压缩.md) | `model_auto_compact_token_limit`（阈值可配，`..._scope` 可选 total/body_after_prefix；另有轮末压缩比例 `model_post_turn_compact_threshold_percent`） |
| 手动压缩 | `/compact`（可带聚焦指令，保留清单见 [CC/19](../claude-code/19-上下文与成本.md)——CLAUDE.md/技能描述等从磁盘重注入） | `Ctrl+X` 再按 `C`（键位表里的 `session.compact`），或内置的 `/compact`；脚本里走 `opencode api post /api/session/<id>/compact` | `/compact`；压缩提示词可用 `compact_prompt` / `experimental_compact_prompt_file` 定制 |
| 靠结构省窗口 | Skill 描述每次会话加载、正文用到才加载；subagent 用独立窗口，只回传摘要；带 `paths` 的 rules 只在动到匹配文件时加载 | Skill 渐进披露：每步只列 ID、名称、描述，模型调 `skill` 工具才加载正文；subagent 在独立子会话里跑；工作目录下层的 `AGENTS.md` 读到那片区域才加载 | Skills 渐进披露（元数据 → `SKILL.md` → references / scripts）；Subagents 分流 |
| 指令文件篇幅 | 经验法则每份 200 行以内（超了只警告）；硬上限：超过 4 MiB 的文件整个跳过，按需加载的子目录 `CLAUDE.md` 和 rules 超过单文件上限只读开头（memory 页） | 官方文档未设篇幅上限；写法见 [OC/03](../opencode/03-AGENTS.md) | 合计 `project_doc_max_bytes`，默认 32 KiB |
| 结构性差异 | 压缩后**按磁盘状态重建**上下文底座（文件重读+引用降级机制） | `compaction` 是配置文件的一级字段；摘要是结构化的（Objective、Next Move 等），较早和近期对话一起总结，旁边再原样留一段近期对话 | 压缩阈值粒度最细（token 数+口径+轮末比例三层旋钮） |

一句话：三家都默认「自动压缩兜底 + 手动压缩聚焦」，差别在**可定制深度**——Codex 的压缩参数化最细、OpenCode 把触发点和保留量做成了配置项（`buffer`、`keep.tokens`）、CC 走「磁盘重建」这条与众不同的路。选型时这一格权重不高，但长任务成本敏感时值得回来读一遍各家对应文档。

### 2.8 OpenCode V2 的可编程面

先把范围说清楚：OpenCode 一列这次（2026-11-25 返工）整列按 V2 官方文档重核，2026-08-27 那批 V1 结论不再沿用。依据的页面都在 `opencode.ai/docs` 下，2026-11-23 抓取：

- 文档区：Intro、Config、Permissions、Policies、Instructions、Commands、Agents、Skills、Plugins、MCP servers、Models、Providers、Compaction、Snapshots、Tools、Migrate from V1
- CLI 区：intro、commands、TUI、Web、ACP、Providers、Settings、Keybinds、Plugins
- Build 区：plugins、client、sdk
- API：API 参考和它链接的 OpenAPI 文档，另对照了配置 schema `opencode.ai/config.json`
- Console：intro、Go、Billing、Harnesses

有两格官方文档没讲清，表里只写维度并链到本仓库的 OpenCode 章：记忆、指令文件篇幅，都指到 [OC/03](../opencode/03-AGENTS.md)。另有两格官方只有 API 参考、没有使用说明：输出形态里的 artifacts 和后台 / 周期任务里的 automations，表里照 API 参考写并标了实验性。其余格子都按官方原文写，容易过期的几格后面附了章节链接。能确认的事实如下：

- 版本：文档站的版本切换器里 V2 标着 latest，V1 在 `/v1/docs`。V1 和 V2 都用 `opencode` 命令；V2 的安装命令是 `curl -fsSL https://opencode.ai/v2/install | bash`，npm 包是 `@opencode/cli`。
- 形态：终端（全屏 TUI、`opencode mini`）、桌面应用（macOS / Windows / Linux）、Web 界面、编辑器（`opencode acp`）。它们都是客户端，连的是同一个后台服务，会话、配置、权限和工具执行都归这个服务。
- HTTP API 在 `opencode.ai/docs/api`，页面自述是「Experimental HttpApi surface for selected instance routes」，覆盖 178 个操作、527 个 schema，出自一份 OpenAPI 3.1.0 文档。这两个数字是 2026-11-23 抓取时的快照。
- 操作按功能分 32 组，组名本身就能看出 V2 的能力面：Server、Location、Agent、Plugin、Session、Model、Generate、Voice、Provider、Integration、MCP、Credential、Project、Form、Permission、Filesystem、Command、Skill、RPC、Event、PTY、Persistent PTY、Experimental、Shell、Reference、Worktree、VCS、Debug、Migration、Web search、Usage、Config。

可编程面不止 HTTP API 一条路，官方给的入口有这些：

| 入口 | 用途 |
|------|------|
| `opencode run` | 非交互跑一条 prompt；`--format json` 输出逐行 JSON，CI 里加 `--standalone` |
| `opencode api` | 命令行直接调服务器接口，如 `opencode api GET /api/session` |
| `@opencode/client` | 连已有服务器的 TypeScript 客户端 |
| `@opencode/sdk` | 把 OpenCode server 嵌进自己的进程，不开 HTTP 端口 |
| `opencode acp` | 给 ACP 客户端当 agent 后端 |
| 插件（`@opencode/plugin`） | 加工具、hook、命令、agent；分 server、TUI、GUI 三种入口 |

页面上写明的三个端点：

| 方法 | 路径 | 作用 | 成功返回 | 其它状态 |
|------|------|------|----------|----------|
| GET | `/api/info` | 返回服务端身份、连接地址、路径和就绪状态 | `ServerInfo` | 400 `InvalidRequestError`、401 `UnauthorizedError` |
| POST | `/api/pair` | 生成一个短期、一次性的配对码，用于 `/auth/connect/:code` 配对链接 | `PairingCode` | 400 `InvalidRequestError`、401 `UnauthorizedError` |
| GET | `/auth/connect/{code}` | 兑换配对码；浏览器拿到 session cookie 并跳转到 web app，接受 JSON 的请求拿到一个当密码用的 session token | `PairingSession` | 400 `InvalidRequestError`、401 `UnauthorizedError` |

```bash
# 起服务：前台运行，启动时会打印地址和 server password
opencode serve --port 4096
BASE=http://127.0.0.1:4096

# 其它 HTTP 客户端走 Basic auth，用户名固定是 opencode
# 1. 探活：身份、连接地址、就绪状态
curl -u opencode:<server password> "$BASE/api/info"

# 2. 申请配对码（短期、一次性）
curl -u opencode:<server password> -X POST "$BASE/api/pair"

# 3. 兑换配对码：把 code 拼进 $BASE/auth/connect/<code>，在浏览器里打开，登录 Web 界面
```

两个判断：

1. **Experimental 就是会变。** 把它写死进生产集成之前，自己加一层适配，或者等它转正。
2. **Web 端这次能改口，Cloud 仍然没有。** CLI 的 Web 页写明 V2 自带 Web 界面，和 TUI 由同一个 server 提供，所以 §2.1 的「浏览器 / Web」从 ❌ 改成了 ✅。但 server 是你自己起的（本机、远程主机或容器），不是托管云；在云端隔离环境里跑任务、从 GitHub PR / Slack 派活这类能力，V2 官方文档里没有，§2.1 的「后台 / Cloud」和 §3 的选型结论不变。Server 与 API 的完整用法见 [OC/20](../opencode/20-Server与API.md)，Client 与 SDK 见 [OC/16](../opencode/16-CLI与SDK.md)。

---

## 3. 场景 → 推荐工具（核心选型表）

这是本篇最实用的部分。按真实任务场景选主力工具，不要按"我更喜欢哪个"。

| 场景 | 推荐 | 理由 |
|------|------|------|
| **存量项目首次摸盘**（读老代码、梳理架构） | CC / OC | 终端深度 + 多模型，长上下文读老代码稳 |
| **本地多线程并行开发**（同一项目开多个 agent 任务） | Codex | App 桌面线程管理是强项 |
| **可视化 Review 改动**（看 diff、留 inline 评论） | Codex | Review 面板体验最完整 |
| **终端长时间运行**（SSH、tmux、服务器排障） | CC / OC | CLI 是它们的主场 |
| **CI / CD 自动化**（无人值守、JSON 输出） | 三者均可 | Codex `codex exec --json` 输出干净；CC / OC 也都能脚本化（OC 用 `opencode run --format json`，CI 里加 `--standalone`） |
| **多 agent 协作**（隔离上下文的 subagent、全库审计） | CC | subagent、Dynamic workflows、跨会话传话三件套齐 |
| **按任务切换模型**（Claude / GPT / Gemini / 本地） | OC | OC 主打多 provider，切换最自由 |
| **本地无网络 / 私有部署** | OC / Codex（`--oss`） | OC 自动发现 Ollama / LM Studio / vLLM；Codex 可接 Ollama |
| **桌面 App 工作流**（GUI、不熟终端） | Codex | Windows / macOS App 最完整；OpenCode V2 也有桌面应用（macOS / Windows / Linux），见 §2.1 |
| **云端长任务 handoff**（PR 评论修复、批量任务） | Codex | Codex Cloud + `codex apply` 回流体验顺 |
| **企业深度治理**（hooks 拦截、统一权限） | CC | CC 的 hooks + permissions + settings 治理最深 |
| **命令级管控**（某类命令只许带审批跑） | Codex | Rules 的 `prefix_rule` 按命令前缀判 allow / prompt / forbidden |
| **接外部工具 / MCP**（GitHub、文档、数据库） | 三者均可 | 都支持 MCP，配置方式不同，按工具生态选 |
| **PR 评论分类与修复闭环** | Codex | App PR context + Review 面板最顺 |
| **在 GitHub PR 里直接派活**（不开 IDE 也不开终端） | Codex | PR 评论 `@codex review`（审查）、`@codex security review`（安全审查）、`@codex fix the CI failures`（起云端任务）；自动审查可在 Codex 设置里按仓库开关，GitHub 端只报 P0/P1，问题清零时回个 👍 |
| **从 Claude Code 搬到 Codex** | Codex | 官方 `/import` 能搬指令文件、设置、skills、plugins、MCP、hooks 和近 30 天的聊天，见 §5 |
| **存量代码大规模重构**（跨多文件、需谨慎审批） | CC / OC | 审批链 + hooks 更细；Codex 也能做但偏可视化 |
| **写完代码后做红队 / 一致性审查** | CC | 多 agent + hooks 自动化最合适；结论要交叉核对的用 Dynamic workflows |
| **新人入职 / 团队培训**（不想先教终端） | Codex | App 更易教学 |
| **本来就在 Google Cloud 的 Cloud Shell / Workstations 上干活** | 可以先试 Gemini CLI | 两处都预装，零安装成本，见 §11 |

### 3.1 单人 / 团队 / 企业的默认建议

| 场景 | 默认推荐 | 理由 |
|------|----------|------|
| 单人开发者（终端老手） | CC + OC | 主选，深度 + 多模型 |
| 单人开发者（偏好 GUI） | Codex App | Review 面板 + 线程管理更直观 |
| 创业小团队（5-10 人） | CC + OC 主线，Codex App 做试点 | 终端自动化为主，App Review 为辅 |
| 已有 Claude Code 重资产团队 | 继续用 CC，Codex 做小范围试点 | 不要立刻切主线，迁移成本高 |
| 企业（强治理需求） | CC 主线（hooks + permissions） | 治理深度最强；Codex 作补充 |
| 企业（强桌面 / Cloud 需求） | Codex 主线 | App + Cloud handoff 体验完整 |

### 3.2 CI 里跑 Codex：官方 GitHub Action

想在 PR 一提交就自动跑一轮 Codex，而不是手动开终端？用官方 **`openai/codex-action`**。最常用的姿势是「PR review bot」：pull_request 事件触发 → 签出代码 → 把 diff 喂给 Codex → 把结论贴回 PR 评论。最小配置长这样：

```yaml
- name: Run Codex
  uses: openai/codex-action@v1
  with:
    openai-api-key: ${{ secrets.OPENAI_API_KEY }}
    permission-profile: ":workspace"
    prompt: |
      审查这个 PR 的改动，只看越权、注入、密钥泄漏这三类问题，输出结论。
```

**安全优先记这三条**：

1. `safety-strategy` 默认 `drop-sudo`——跑 Codex 前先把 runner 默认用户的 sudo 撤掉，连 Docker 守护进程等 root 通道一起断。这默认值就是官方给的安全线，别随手改成 `unsafe`。
2. `permission-profile`（如 `:workspace` / `:read-only`）描述文件系统和网络权限，**跟 `--sandbox` 互斥**，二选一；且 action 要求跑在 `actions/checkout@v5` 之后，否则 Codex 看不到仓库。
3. `codex-version` 钉住 `@openai/codex` 版本，CI 最怕「昨天跑的模型和今天不一样」。

**已知的坑**：Windows runner 目前必须 `safety-strategy: unsafe`，否则 action 直接失败——想在 Windows CI 上跑就得多想一层权限兜底。另外 `codex-home/config.toml` 和命名 profile 被视为可信配置，别让它们来自不可信签出。

---

## 4. 双工具 / 三工具共存的工程纪律

如果你同时用 Codex 和 CC / OC（很多团队都是这样），最大的风险不是"工具冲突"，而是**人让它们同时改同一批文件**。

### 4.1 配置文件分工

| 文件 | 服务谁 | 内容 |
|------|--------|------|
| `CLAUDE.md` | Claude Code | CC 项目指令 |
| `AGENTS.md` | Codex、OpenCode；Claude Code v2.1.277 起也原生读 | 项目指令、安全边界；几家都原生读它，共用的项目事实放这里最省事。CC 的默认规则：工作目录及以上有 `CLAUDE.md` 就只读 `CLAUDE.md`，想让两份都读，在 `/config` 里把 Project instructions 设成 `claude-md-and-agents-md`，见 [CC/03](../claude-code/03-CLAUDE.md)（memory 页） |
| `AGENTS.override.md` | Codex | 同目录 `AGENTS.md` 的覆盖文件。它是 Codex 自己的发现规则，别的工具怎么处理以各家文档为准 |
| `.claude/` | Claude Code | commands / skills / hooks / settings / rules |
| `.agents/skills/` | Codex | 仓库级 skills |
| `.codex/` | Codex | config / rules / agents（项目本地的 rules 只在 `.codex/` 层被信任时加载） |
| `.codex/config.toml` | Codex | MCP、permissions、features |
| `opencode.json(c)` / `.opencode/` | OpenCode | 模型、provider、`permissions`、`policies`、MCP、commands、agents、skills、plugins |

> ⚠️ **不要为了省事把一个工具的专属字段复制到另一个工具里**。两边写相同项目事实（命令、安全边界），但工具专属配置各管各的。

### 4.2 工作区纪律（铁律）

```text
1. 同一时间同一文件只让一个工具写。
2. 大任务用分支或 worktree 隔离，不要在同一工作区多工具并行写。
3. 切换工具前先看 Git 状态（git status / git diff）。
4. 不要让两个工具同时跑自动写入（hooks / automations）。
5. PR 描述里说明主要由哪个工具辅助，方便 reviewer 判断。
```

### 4.3 共存的 prompt 模板

```text
这个仓库同时使用 Codex 和 Claude Code / OpenCode。
请只修改 Codex 相关文件：
- AGENTS.md
- .codex/**
- docs/codex/**

不要修改 CLAUDE.md、.claude/** 或 opencode 相关配置。
如果发现两边规则冲突，先报告，不要自动合并。
```

### 4.4 双工具冲突的现场处理

如果 Codex App 和 CC 已经在同一工作区都改了文件，Review 面板看到一团混合 diff，先不要让任何一个工具继续修。用任一工具做只读整理：

```text
请只读分析当前 Git diff。
背景：
- 一部分改动来自 Claude Code / OpenCode。
- 一部分改动来自 Codex App。
- 我需要先分清哪些改动属于哪个任务。

输出：
1. 按文件列出可能属于任务 A 的改动。
2. 按文件列出可能属于任务 B 的改动。
3. 无法判断来源的改动。
4. 哪些文件不应该继续同时编辑。
5. 建议的收口顺序。

不要修改文件，不要执行 git 操作。
```

---

## 5. 从 CC / OC 迁到 Codex（或反向）的 5 步

迁移的核心是**意图迁移**，不是**文件结构照搬**。不要问"CC 的某个 hook 在 Codex 里对应哪个按钮"，要问"这个流程保护的是什么结果，Codex 哪个能力最适合承担"。

这轮多了一个省力的起点：Codex 官方自带导入流程，能把指令、设置、skills、plugins、项目和近期工作从别的 Agent 带进 ChatGPT 桌面应用或 Codex CLI。桌面应用可从 Claude Code、Claude Cowork、Cursor 导入，CLI 可从 Claude Code 或 Cursor 导入。先让它搬一遍，再手工补差。导入不改也不删你现有的 Agent 设置。

### 第 1 步：盘点现有资产

```text
- CLAUDE.md / AGENTS.md / opencode 配置
- 自定义 commands / prompts
- hooks / 权限规则
- skills
- MCP 配置
- subagent / agent team 模板
- CI 脚本
- 团队文档
```

### 第 2 步：先跑官方导入，再按用途对意图

**CLI 里导**：在空闲的 Codex CLI 会话里输入 `/import`，选 Claude Code 或 Cursor，勾选要带的设置、项目文件和近期聊天，然后检查导入后的配置。CLI 最多导入最近 30 天内的 50 条聊天。连着本地 daemon 或远程 server 时，Codex 去那台机器上找用户设置和近期聊天；拿得到当前项目目录的话也会检查。

**桌面应用里导**：Settings > Import（还没有 Import 这一栏，就进 General 找 Import other agent setup）→ Import → 选来源 → Continue → 在 Select items to import 里勾选 → Continue → 打开导入进来的项目或聊天。同一处可以打开自动更新，让导入的内容跟着原 Agent 同步，导入历史也在那里。

官方给的落点：

| 原来在 Claude Code 里的 | 导入后落到 Codex 的 |
|--------------------------|---------------------|
| Instruction files | `AGENTS.md` |
| `settings.json` | `config.toml` |
| Skills | Skills |
| Plugins | Plugins |
| 已有的项目文件夹 | Projects（沿用同一批文件夹） |
| Claude Code 的项目记忆 | Memories |
| 最近 30 天的聊天 | ChatGPT chats |
| MCP server 配置 | Codex MCP 配置 |
| Hooks | Codex hooks |
| Slash commands | Skills |
| Subagents | Codex subagents |

导入搬的是文件，意图还得你自己对一遍。官方导入不代劳的，或者你想借机重新设计的，按这张表来：

| 原资产 | 迁移方向（迁到 Codex） | 官方导入代不代劳 |
|--------|------------------------|------------------|
| 项目说明 | `AGENTS.md` | 代劳。但合并规则变了：Codex 按目录层级拼接，见 §2.2 |
| 可复用流程 | Codex Skill（`.agents/skills`） | 代劳 |
| 命令入口 | App command / prompt template / Skill | 代劳，slash commands 落成 Skills。带参数、shell 插值、文件路径占位符的要人工复核 |
| 命令拦截 | Codex Rules（`prefix_rule`）/ 权限 profile | 不代劳，手工写 |
| 事件脚本 | Codex Hooks | 代劳，但行为可能不同 |
| 外部工具 | MCP 或 Plugin | 代劳。用自定义认证、headers、环境变量、transport 的可能要重新登录 |
| 周期任务 | Scheduled tasks（定时任务，桌面/网页端创建） | 不代劳，手工重建 |
| 并行角色 | Subagents / `.codex/agents` | 代劳。先查里面的工具限制和权限 |

### 第 3 步：先迁低风险流程

```text
1. 文档审查
2. PR 摘要
3. README 更新
4. 只读 MCP 文档查询
5. Review prompt
```

**不要第一天就迁移**：发布、生产配置、密钥轮换、自动推送流程。

### 第 4 步：在新工具中重建工作流

```text
跑一遍 /import（或手工写指令文件）
  ↓
核对指令链：codex --ask-for-approval never "Summarize the current instructions."
  ↓
处理导入状态卡：需要授权的 plugin、MCP 连接点 Finish
  ↓
验证 Review / diff 入口可用
  ↓
迁移一个 Skill
  ↓
接一个只读 MCP
  ↓
做一个只读 Automation / hook
  ↓
再考虑 Plugin 和 Cloud
```

导入完成左下角会出现一张状态卡，还有 plugin 或 connection 没配完时它会点出来，选 Finish 按提示走。官方点名导入后要人工复核的五类：

1. 导入的 skills 和 agents 里的工具限制与权限。
2. 用了自定义认证、headers、环境变量或 transport 的 MCP server 设置，可能要重新登录。
3. Hooks，导入后行为可能不同。
4. Plugins、marketplaces 或其它需要手动跟进的设置。
5. 依赖参数、shell 插值或文件路径占位符的 prompt 模板或命令式 prompt。

### 第 5 步：逐步替换，而不是一次切断

```text
- 终端重自动化流程留在 CC / OC。
- 可视化 Review、桌面多线程、Cloud handoff 交给 Codex App。
- 等新流程稳定后，再决定是否迁移更多。
```

---

## 6. 同一任务，三种工具的不同走法

任务：修复 PR 里 reviewer 指出的认证错误。

### 用 Codex App

```text
1. 打开 PR 分支（App 添加项目）。
2. 让 Codex 读取 PR context，分类 reviewer 评论。
3. 只处理第一条阻塞评论（auth redirect bug）。
4. 在 Review 面板看 last turn diff。
5. 用 /review 做只读风险审查（认证 / 授权 / redirect / 敏感日志）。
6. 人工 stage、commit、push。
7. 更新 PR 描述（Summary / Verification / Risk）。
```

### 用 Claude Code

```text
1. 终端进入项目。
2. 用自定义 command 读 PR 评论 / issue。
3. 用 commands / hooks / tests 推进修复。
4. 通过终端 git diff 查看。
5. 跑测试 + lint。
6. 手动提交。
```

### 用 OpenCode

```text
1. 终端启动 opencode（TUI）。
2. 用 /models 切换到合适的模型（按任务复杂度选）。
3. 读 PR 评论 + 项目上下文。
4. 修复 + 跑测试。
5. 用 /diff 复核改动。
6. 手动提交。
```

**选择判断**：

- 重视 PR context + 可视化 Review + inline comments → **Codex App** 更顺
- 已有成熟终端命令 + hooks 自动化 → **CC** 更顺
- 想按任务切换模型 / 多 provider 并存 → **OC** 更顺

---

## 7. 选型决策树

![三工具选型决策树](../assets/codex-vs-cc-oc-tree.png)

*图：三工具选型决策树——从「你想干嘛」出发，开源自托管选 OpenCode，闭源最稳生态选 Claude Code，OpenAI 系 / 沙箱选 Codex，各标注核心特征。*

图是三工具时代的版本，主线没变。下面这棵文字树按这轮复核的能力面重画，并补上第四个选项：

```text
先问：你们的活主要在哪儿干？
│
├─ 终端 / SSH / tmux 为主
│   ├─ 要按任务换模型、多家 provider 并存 ─────────────→ OpenCode
│   └─ 模型固定一家，要 hooks 强制、多 agent 协作 ─────→ Claude Code
│
├─ 桌面 GUI 为主，或不想先教终端
│   └─ 要可视化 Review + 本地多线程 ──────────────────→ Codex App
│
├─ 在 GitHub PR / Slack 里派活，云端跑完再回流本地
│   └─────────────────────────────────────────────────→ Codex Cloud
│
└─ 本来就在 Google Cloud 的 Cloud Shell / Workstations 上
    └─────────────────────────────────────────────────→ 先试 Gemini CLI（§11）
```

三个容易选错的岔路口：

| 岔路口 | 选 A | 选 B |
|--------|------|------|
| 「规则必须每次成立」是硬需求 | CC：`PreToolUse` hook 拦截，想怎么判就怎么写 | Codex：Rules 声明一条 `prefix_rule`，不用自己写拦截脚本 |
| 子目录各有规矩的单体仓库，习惯从仓库根启动 | CC：子目录规则进目录时自动加载 | Codex：记得用 `codex --cd <子目录>` 启动，否则只拿到根这一份 |
| 已经在 Claude Code 上攒了一堆 skills、hooks、MCP | 留在 CC | 迁 Codex：先 `/import`，再按 §5 复核那五类 |

---

## 8. 不要踩的选型坑

| 错误 | 修正 |
|------|------|
| 按"模型名 / 跑分 / 价格"做长期选型 | 按工作流重心、团队习惯、治理需求选 |
| 两个工具同时改同一文件 | 用分支 / worktree / 文件范围隔离 |
| 配置只写一边（AGENTS.md / CLAUDE.md 不同步） | 两边写相同项目事实，但工具专属配置分开 |
| MCP 权限复制粘贴 | 分别验证，不要假设同名配置行为一致 |
| 把 CC 的 hooks / commands 原样搬到 Codex | 保留工作意图，重写实现入口；命令开关改成 `prefix_rule` |
| 一开始就让全团队双主线培训 | 先选一个主力，另一个做补充 |
| 用固定价格和跑分下结论 | 写成"会变化的信息"，按当前事实判断 |
| 默认开 full access / `--yolo` | 默认窄权限，按需扩大 |
| 把「Agent Teams」当成已废弃的名字 | 它仍是官方现行功能名：实验性、默认关闭，要在 `settings.json` 或环境变量里设 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` 才启用；官方并行方式总览列的五种是 subagents、agent view、agent teams、dynamic workflows、projects |
| 把 OpenCode V2 的 HTTP API 当稳定契约 | 官方标注 Experimental，集成层留适配 |
| 团队里 Gemini CLI 各装各的通道 | 只用 stable（`@latest`）；preview / nightly 官方明说可能有回退和未验证项 |

下面这些是这轮从官方文档里直接摘出来的，按「症状 → 原因 → 解法」写：

| # | 症状 | 原因 | 解法 |
|---|------|------|------|
| 1 | CC 明明在 `CLAUDE.md` 写了「别改 `.env`」，它还是改了 | 指令只是请求，不是保证 | 写 `PreToolUse` hook 把这次编辑拦下来 |
| 2 | Codex 加载的指令不是你以为的那份 | Codex home 或上层目录里有 `AGENTS.override.md`，它压过同目录的 `AGENTS.md` | 给 override 改名或删掉，回落到常规文件 |
| 3 | Codex 指令链末尾的内容丢了 | 所有文件合计超过 `project_doc_max_bytes`（默认 32 KiB），到限后不再追加 | 调大上限（官方示例 65536），或把大文件拆到嵌套目录 |
| 4 | 改完 `AGENTS.md` 或别名配置，Codex 没反应 | 指令链每次运行只构建一次；配置要重启或新开一条命令才加载 | 在目标目录重启 Codex。它没有需要手动清的缓存 |
| 5 | 明明改了 `~/.codex/AGENTS.md`，却不生效 | `CODEX_HOME` 指向了别的目录 | 启动前先 `echo $CODEX_HOME`，确认改的是同一个 home |
| 6 | Codex 一条指令都没加载 | 不在预期的仓库里；或者指令文件是空的，空文件被忽略 | 用 `codex status` 确认 workspace root，再给文件填上内容 |
| 7 | `/import` 之后 MCP 连不上 | 用了自定义认证、headers、环境变量或 transport 的服务器要重新登录 | 点左下角状态卡里的 Finish，按提示补完 |
| 8 | 导入的 hook 行为和原来不一样 | 官方明说 hook 导入后行为可能不同 | 逐个跑一遍再上线，别默认等价 |
| 9 | 以为放行了 `git add` 就能跑 `git add . && rm -rf /` | Codex 把线性命令链拆开逐条判，`rm -rf /` 单独评估，取最严的结果 | 这是保护，不是 bug。带重定向、命令替换、变量、通配符、控制流的脚本不拆，整条评估；拿不准就用 `codex execpolicy check` |
| 10 | 项目里的 `.codex/rules/` 没加载 | 项目本地的 rules 只在项目的 `.codex/` 层被信任时才加载 | 先信任该层；或把规则放到用户层 `~/.codex/rules/` |
| 11 | Windows runner 上 `openai/codex-action` 直接失败 | Windows runner 目前必须 `safety-strategy: unsafe` | 在 Windows CI 上跑就得多想一层权限兜底 |
| 12 | Gemini CLI 装完起不来 | Node.js 低于 20.0.0、系统版本低于官方推荐配置、所在地区不在支持列表、或没有联网 | 对照 §11 的门槛表逐项排除（installation、troubleshooting 页） |

---

## 9. 一页选型建议模板（给团队会议用）

```markdown
# AI Coding Tool Selection

## Team Context
- 主要工作界面（终端 / App / IDE）：
- 已有资产（CC / OC / Codex 配置）：
- 最常见任务类型：
- 治理 / 合规要求：

## Recommended Split
- 主力工具：
- 补充工具：
- 不迁移的流程：
- 第四选项 Gemini CLI 是否进候选：
  - 是否在 Google Cloud 的 Cloud Shell / Workstations 上：
  - 机器是否满足门槛（macOS 15+ / Windows 11 24H2+ / Ubuntu 20.04+，Node.js 20.0.0+）：

## Enforcement（规则靠什么强制，不靠自觉）
- 必须每次成立的规则清单：
- CC 侧落点（PreToolUse / PostToolUse hook）：
- Codex 侧落点（prefix_rule 的 decision：allow / prompt / forbidden）：
- 仓库外的兜底（pre-commit、linter、类型检查）：

## Project Instructions
- 两家共用的项目事实写在哪（AGENTS.md）：
- CC 专属写在哪（CLAUDE.md / .claude/rules/）：
- 子目录规则：CC 放子目录；Codex 是否用 --cd 启动：
- 篇幅预算（CC 200 行以内；Codex 合计 32 KiB）：

## Migration
- 是否先跑 Codex /import：
- 导入后要人工复核的五类（工具限制与权限 / MCP 认证 / hooks / plugins 与 marketplace / 带参数的 prompt 模板）：
- 是否开启导入内容的自动更新：

## Memories
- 是否打开 Codex Memories（默认关）：
- 是否允许用了 MCP / web search 的会话参与记忆生成：

## First 30 Days
- 试点项目：
- 成功标准（PR cycle time / Review 质量 / 开发者反馈）：

## Risks
- 工作区冲突如何隔离：
- 配置同步策略：
- 双工具同时写文件的禁止规则：

## Decision
- 决定：
- 复盘时间点（30 / 60 / 90 天）：
- 下次复核时间（模型名、价格、默认值都写上核实日期）：
```

---

## 10. 给 CC + OC 使用者的实用建议

如果你已经用 CC + OC 跑过存量项目工作流，想再试 Codex，建议这样切入：

1. **不要替换主线**。CC + OC 仍然是你的主工具，Codex 作为"第二意见"或"GUI 对照"。
2. **先装 Codex App**。如果你日常在 Windows / macOS 桌面，App 的 Review 面板能补足 CC 在可视化上的短板；OpenCode 的 V2 也有桌面应用和 review 面板，但官方文档对它的说明不多。
3. **CLI 也装一份**。`codex exec --json` 适合在 CC / OC 的 hooks 里被调用，做"另一个模型的双人复核"。
4. **共存放心**。`AGENTS.md` 和 `CLAUDE.md` 并存没问题，只要遵守"同一文件同一时间只让一个工具写"的纪律。记住两家的合并规则不一样：CC 各层叠加，Codex 逐层拼接。
5. **存量项目慎用 Codex Cloud handoff**。Cloud 任务把代码改动发到远端，回流后一定要在本地 Review + 跑测试再合并。存量项目的边界条件往往比新项目多。
6. **搬家先用 `/import`，别手抄**。指令文件、`settings.json`、skills、MCP、hooks、subagents 官方都能搬；搬完按 §5 的五类逐项复核，尤其是 hooks 和带参数的 prompt 模板。

---

## 11. 第四个选项：Gemini CLI

**现状（2026-11-26 复核）**：按 Gemini CLI 官方仓库 README 开头的公告，它现在面向持 Gemini Code Assist Standard / Enterprise 许可证的组织和 Google Cloud 上的 Code Assist for GitHub（访问不变），外加付费的 Gemini API / Vertex key；没有免费层，个人免费账号和 Google AI Pro / Ultra 已于 2026-06-18 迁往 Antigravity CLI，而且它没有为 Gemini 4 系列调优。下面的事实面只对这几类用户成立；个人用户该装什么，见 [Antigravity CLI 与迁移](../gemini-cli/07-Antigravity-CLI与迁移.md)。

前面对照的是三款。真要做团队选型，桌上通常还有第四个：Gemini CLI。它不值得单开一场对比，但有两类团队该把它放进候选，所以这一节把它的事实面摆齐，细节交给本仓库的 Gemini CLI 章。

**是什么、怎么装**：npm 包名 `@google/gemini-cli`，代码在 GitHub 的 `google-gemini/gemini-cli`，装完用 `gemini` 启动。Cloud Shell 和 Cloud Workstations 里预装。

装之前先对门槛，这一步最容易漏（官方这一栏的标题是「推荐系统配置 Recommended system specifications」；其中 Node.js 20.0.0+ 另有硬性说明，troubleshooting 页写的是 requires Node.js 20 or higher）：

| 项 | 要求 |
|----|------|
| 操作系统 | macOS 15+、Windows 11 24H2+、Ubuntu 20.04+ |
| 内存 | 轻度 4 GB+（短会话、常见任务和编辑）；重度 16 GB+（长会话、大代码库、深上下文） |
| 运行时 | Node.js 20.0.0+ |
| Shell | Bash、Zsh 或 PowerShell |
| 地区 | 要在 Gemini Code Assist 支持的地区列表内 |
| 网络 | 必须联网 |

```bash
# README 列了五种：npx（不安装直接跑）、npm、Homebrew、MacPorts、Anaconda；这里先列中间三种，Anaconda（官方标注给受限环境用）在下面
npm install -g @google/gemini-cli      # npm
brew install gemini-cli                # Homebrew（macOS / Linux）
sudo port install gemini-cli           # MacPorts（macOS）

# 第四种：Anaconda。先用 conda-forge 的 nodejs 建环境，再在里面走 npm
conda create -y -n gemini_env -c conda-forge nodejs
conda activate gemini_env
npm install -g @google/gemini-cli

# 不想装也可以直接跑
npx @google/gemini-cli

# 团队协作请钉住稳定通道：latest 就是 stable
npm install -g @google/gemini-cli@latest
```

**沙箱**：默认是关的。安装页那句「在容器里跑是 CLI 执行有副作用的工具的默认方式」讲的是隔离手段，configuration 页写明 Sandboxing is disabled by default；打开有三个入口，优先级从高到低是 `-s` / `--sandbox`、环境变量 `GEMINI_SANDBOX`、settings.json 里的 `tools.sandbox`，用 `--yolo` 或 `--approval-mode=yolo` 时会默认开。本机装了 Gemini CLI，可以用 `--sandbox` 让这次运行进沙箱容器；机器上只有 Docker，也可以直接跑官方发布的沙箱镜像。

```bash
# 本机已装 Gemini CLI：让本次运行进沙箱容器
gemini --sandbox -y -p "your prompt here"

# 机器上只有 Docker：直接跑沙箱镜像（标签照官方文档示例）
docker run --rm -it us-docker.pkg.dev/gemini-code-dev/gemini-cli/sandbox:0.42.0-nightly.20260428.g59b2dea0e
```

**发布通道**有三个，团队选型时定死一个：

| 通道 | 发布节奏 | 官方说明 | 安装写法 |
|------|----------|----------|----------|
| stable | 每周 | 由上一周的 preview 加 bug 修复构成；用 `latest` 标签，不写标签默认就是它 | `npm install -g @google/gemini-cli` |
| preview | 每周 | 未经完整验证，可能带回退或其它未解决问题 | `npm install -g @google/gemini-cli@preview` |
| nightly | 每天 | 含发布时 main 分支的全部改动，应默认还有待验证项和问题 | `npm install -g @google/gemini-cli@nightly` |

**什么时候把它当第四选项，什么时候别**：

| 情况 | 建议 | 理由（均来自安装页） |
|------|------|----------------------|
| 你们本来就在 Google Cloud 的 Cloud Shell / Workstations 上干活 | 可以先试 | 两处都预装，零安装成本 |
| 想给现有工具配一个不同厂商的 CLI 做交叉复核 | 值得进候选 | 它挂在 Google 的 npm scope 下（`@google/gemini-cli`） |
| 想不安装先摸一下 | 用 `npx @google/gemini-cli` | 官方提供的免安装运行方式 |
| 机器是 macOS 14 及以下、Windows 10、Ubuntu 18.04 | 先升系统或别选 | 官方推荐配置是 macOS 15+、Windows 11 24H2+、Ubuntu 20.04+ |
| 所在地区不在 Gemini Code Assist 的支持列表 | 别选 | 安装页把支持地区列为前置条件 |
| 要完全离线跑 | 别选 | 安装页写明需要联网 |
| 团队要行为一致 | 只用 stable | preview / nightly 官方明说可能有回退和未验证项 |
| 只有 4 GB 内存却要跑大代码库、长会话 | 先别 | 官方给重度用法的是 16 GB+ |
| 想把它迁进 Codex | 走手工迁移 | Codex 导入页列出的来源只有 Claude Code、Claude Cowork（桌面端）和 Cursor |

**和本篇三家怎么共存**：§4 的纪律原样适用。它有自己的项目上下文文件，写「只改某工具相关文件」的 prompt 时，把它的文件也列进禁改清单。

本仓库的 Gemini CLI 章在 `../gemini-cli/` 目录，建议按这个顺序读：[01 安装与认证](../gemini-cli/01-安装与认证.md) → [02 GEMINI 与记忆](../gemini-cli/02-GEMINI与记忆.md) → [03 配置、沙箱与企业管控](../gemini-cli/03-配置沙箱与企业管控.md)。它的记忆文件、沙箱细则和计费，那三章讲得比这里全。

---

## 参考来源

- OpenAI Codex 官方文档 · Custom instructions with AGENTS.md：<https://learn.chatgpt.com/docs/agent-configuration/agents-md>（2026-11-24 抓取）
- OpenAI Codex 官方文档 · Rules：<https://learn.chatgpt.com/docs/agent-configuration/rules>（2026-11-23 抓取）
- OpenAI Codex 官方文档 · Import from another agent：<https://learn.chatgpt.com/docs/import>（2026-11-23 抓取）
- OpenAI Codex 官方文档 · Customization：<https://learn.chatgpt.com/docs/customization/overview>（2026-11-23 抓取）
- OpenAI Codex 官方文档 · Memories：<https://learn.chatgpt.com/docs/customization/memories>（2026-11-24 抓取）
- Codex 官方文档 Cloud 入口：<https://learn.chatgpt.com/docs/cloud>（旧地址 <https://developers.openai.com/codex> 308 重定向至此；2026-08-27 核实）
- Codex GitHub 集成与 `@codex` 触发：<https://learn.chatgpt.com/docs/third-party/github>（2026-08-27 核实）
- OpenAI 官方 GitHub Action `openai/codex-action`：<https://github.com/openai/codex-action>（2026-08-27 核实）
- Claude Code 官方文档 · Extend Claude Code（features-overview）：<https://code.claude.com/docs/en/features-overview.md>（2026-11-23 抓取；文档索引 <https://code.claude.com/docs/llms.txt>）
- Claude Code 官方文档其余各页（CC 一列 2026-11-25 复核所据，均在 `https://code.claude.com/docs/en/` 下，2026-11-23 抓取）：Platforms and integrations（platforms）、How Claude remembers your project（memory）、Commands、CLI reference、Run agents in parallel（agents）、Orchestrate teams of Claude Code sessions（agent-teams）、Create custom subagents（sub-agents）、Extend Claude with skills、Plugins overview、Connect Claude Code to tools via MCP（mcp）、Configure permissions、Configure the sandboxed Bash tool（sandboxing）、Use Claude Code in the cloud（claude-code-on-the-web）、Get started with Claude Code in the cloud（web-quickstart）、Automate work with scheduled tasks（routines）、Claude Code in Slack、Review locally with /code-review（code-review-local）、Code Review、Customize Code Review、Run parallel sessions with worktrees、Model configuration、Authentication、Manage costs effectively（costs）、Explore the context window（context-window）、Other LLM gateways（llm-gateway）、Run Claude Code programmatically（headless）
- OpenCode 官方文档 V2（2026-11-23 抓取）：<https://opencode.ai/docs> 下的 Config、Permissions、Policies、Instructions、Commands、Agents、Skills、Plugins、MCP servers、Models、Providers、Compaction、Snapshots、Tools、Migrate from V1 各页；CLI 各页（intro、commands、TUI、Web、ACP、Providers、Settings、Keybinds、Plugins）；Build（plugins、client、sdk）；Console（intro、Go、Billing、Harnesses）
- OpenCode API 参考与 OpenAPI 文档：<https://opencode.ai/docs/api>、<https://opencode.ai/docs/openapi.json>；配置 schema <https://opencode.ai/config.json>；仓库 <https://github.com/anomalyco/opencode>
- Gemini CLI 官方文档 · Installation：<https://geminicli.com/docs/get-started/installation>（2026-11-24 抓取）
- Gemini CLI 官方文档其余各页（§11 复核所据，2026-11-23 抓取）：Gemini CLI cheatsheet <https://geminicli.com/docs/cli/cli-reference/>、Gemini CLI configuration <https://geminicli.com/docs/reference/configuration/>、Sandboxing in Gemini CLI <https://geminicli.com/docs/cli/sandbox/>、Troubleshooting guide <https://geminicli.com/docs/resources/troubleshooting/>

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。