# 开源编程 Agent 横评：10 个选手、12 个维度、一张能照着做的对照表

> 对照 [Gemini CLI 官方 README](https://github.com/google-gemini/gemini-cli) 与[官方文档](https://geminicli.com/docs/)、[Qwen Code 官方 README](https://github.com/QwenLM/qwen-code) 与[官方文档](https://qwenlm.github.io/qwen-code-docs/)、[OpenHands 官方 README](https://github.com/OpenHands/OpenHands)、[Aider 官方 README](https://github.com/Aider-AI/aider) 与[配置文档](https://aider.chat/docs/config.html)、[Cline 官方 README](https://github.com/cline/cline) 与 [CLI README](https://github.com/cline/cline/blob/master/apps/cli/README.md)、[Kilo Code 官方 README](https://github.com/Kilo-Org/kilocode) 与 [CLI 文档](https://kilo.ai/docs/cli)、[goose 官方 README](https://github.com/aaif-goose/goose) 与 [Quickstart](https://goose-docs.ai/docs/quickstart)、[Crush 官方 README](https://github.com/charmbracelet/crush) 与[配置文档](https://github.com/charmbracelet/crush/blob/master/docs/config/README.md)、[GitHub Copilot CLI 官方 README](https://github.com/github/copilot-cli) 与[官方文档](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers)、[GitHub 官方 REST API](https://docs.github.com/en/rest/repos/repos) 的仓库快照 核实，核实日期 **2026-11-24**；版本以官方为准。

这篇只回答一个问题：**要选一个开源的编程 Agent，选哪个、怎么起步、哪里会踩坑。**

先把边界说清楚：

- 进表 10 家：Gemini CLI、Qwen Code、OpenHands、Aider、Cline、Kilo Code、goose、Crush、GitHub Copilot CLI，外加已经关停的 Roo Code（只留一行，提醒你别再选）。
- Claude Code、Codex CLI、OpenCode 只做参照行。三家的逐篇拆解在 `../claude-code/README.md`、`../codex/README.md`、`../opencode/README.md`；它们之间的横评在 `../codex/03-与CC-OpenCode对比.md`。那篇回答「主力选谁」，这篇回答「主力之外，开源这一侧还有什么、什么时候值得换」。
- Star、Fork、许可证、最近推送，全部来自 GitHub 官方 API 在 2026-11-24 的快照。命令、参数、默认值，来自各项目当天的官方 README 与官方文档。表里写「以官方文档为准」的格子，意思是资料里没有，我不猜。

## 0. 先给结论

| 你的情况 | 先试 | 一句话理由 |
|---|---|---|
| 公司买了 Gemini Code Assist，或者工作负载在 Google Cloud 上 | Gemini CLI | 沙箱后端最全（5 类），MCP 文档最细 |
| 中文团队；终端之外还要桌面、网页、IM 机器人；要接本地模型 | Qwen Code | 五类入口、四种 API 协议、Ollama / vLLM 直连 |
| 要的不是「一个助手」，是「一队 Agent 常驻服务器，定时或被事件叫醒」 | OpenHands | 自托管控制中心，Agent 跑在 Docker / VM / 云上，Agent 本体还能换 |
| 想小步改、每步一个 git 提交、花了多少 token 心里有数 | Aider | repo map + 自动提交 + lint / test 回路；代价是半年没推送 |
| 主要在 IDE 里干活，想逐个 diff 审 | Cline | 同一套核心覆盖 CLI / VS Code / JetBrains / 桌面 / SDK |
| 不想申请 API key，想按 provider 原价换着模型用 | Kilo Code | 500+ 模型零加价；CLI 是 OpenCode 的 fork |
| 要把 Agent 嵌进自己的产品 | goose | Rust 内核，`goose acp` 一条命令当后端 |
| 重度终端用户，在乎 TUI、会话内换模型、LSP | Crush | Bash 写配置，29 个 provider 环境变量 |
| 已经付了 Copilot 订阅，日常活在 GitHub 里 | GitHub Copilot CLI | 和 Copilot coding agent 同一套 harness，内置 GitHub MCP server |

三条提醒，比上面的表更重要：

1. Crush 和 Copilot CLI 的许可证字段，GitHub API 都返回 `NOASSERTION`。要内嵌进自家产品，先读仓库里的 `LICENSE` 原文。
2. Roo Code 已关停。别因为老文章推荐它就再去装。
3. Gemini CLI 的 README 自己写明：免费个人入口已迁走，也没为 Gemini 4+ 调优。个人开发者别把它当「免费的 Gemini 写代码入口」。

## 1. 选手名单：谁进表，谁只留一句话

### 1.1 进表的 10 家

| 项目 | 仓库 | 许可证 | 主语言 | Star | Fork | 最近推送 | 状态 |
|---|---|---|---|---|---|---|---|
| Gemini CLI | `google-gemini/gemini-cli` | Apache-2.0 | TypeScript | 109,042 | 14,986 | 2026-11-24 | 活跃 |
| OpenHands | `OpenHands/OpenHands`（原 `All-Hands-AI/OpenHands`） | MIT | TypeScript | 94,205 | 12,607 | 2026-11-24 | 活跃 |
| Cline | `cline/cline` | Apache-2.0 | TypeScript | 71,861 | 7,949 | 2026-11-23 | 活跃 |
| goose | `aaif-goose/goose`（原 `block/goose`） | Apache-2.0 | Rust | 56,921 | 6,661 | 2026-11-24 | 活跃 |
| Aider | `Aider-AI/aider` | Apache-2.0 | Python | 50,236 | 5,187 | 2026-05-22 | 活跃 |
| Qwen Code | `QwenLM/qwen-code` | Apache-2.0 | TypeScript | 30,912 | 3,578 | 2026-11-24 | 活跃 |
| Crush | `charmbracelet/crush` | NOASSERTION | Go | 29,178 | 2,397 | 2026-11-24 | 活跃 |
| Kilo Code | `Kilo-Org/kilocode` | MIT | TypeScript | 28,101 | 3,390 | 2026-11-24 | 活跃 |
| Roo Code | `RooCodeInc/Roo-Code` | Apache-2.0 | TypeScript | 24,236 | 3,447 | 2026-05-15 | 已归档 |
| GitHub Copilot CLI | `github/copilot-cli` | NOASSERTION | Python | 11,466 | 1,985 | 2026-11-23 | 活跃 |

### 1.2 参照行：只用来对齐坐标

| 项目 | 仓库 | 许可证 | 主语言 | Star | Fork | 最近推送 | 深入阅读 |
|---|---|---|---|---|---|---|---|
| OpenCode | `anomalyco/opencode` | MIT | TypeScript | 228,874 | 31,124 | 2026-11-24 | `../opencode/README.md` |
| Claude Code | `anthropics/claude-code` | 未声明 | TypeScript | 156,874 | 25,119 | 2026-11-24 | `../claude-code/README.md` |
| Codex CLI | `openai/codex` | Apache-2.0 | Rust | 136,296 | 21,623 | 2026-11-24 | `../codex/README.md` |

三家都是终端型主力，和本篇的终端型选手正面竞争，所以后面的对照表里会反复拿它们当参照。

### 1.3 只留一句话的

- **Roo Code**：仓库已归档，README 写明扩展已在 5 月 15 日关停，付费用户的账单问题走官方 README 里的联系邮箱；官方给的去向是 Cline（Roo Code 的源头）和社区 fork ZooCode。本篇不再展开。
- **OpenClaw**（`openclaw/openclaw`，MIT，395,140 Star）与 **Hermes Agent**（`NousResearch/hermes-agent`，MIT，265,755 Star）：快照里 Star 最高的两个仓库，但定位是通用个人 Agent，不是专门的编程 Agent。本仓库另讲，入口在 `../hermes/01-Hermes是什么.md`。
- **Superpowers**（`obra/superpowers`，MIT，325,414 Star）：自述是「agentic skills framework & software development methodology」，是架在编程 Agent 之上的技能框架和方法论，不是 Agent 本体。
- **ForgeCode**（`tailcallhq/forgecode`，原 `antinomyhq/forge`，Apache-2.0，Rust，7,638 Star）：快照里有，简介是支持 300+ 模型的结对编程工具。但资料里没有它的 README，安装、MCP、沙箱一概以官方文档为准，不进表。
- **opcode**（`winfunc/opcode`，AGPL-3.0，22,463 Star）：Claude Code 的 GUI 外壳，不是独立 Agent。
- **LangChain、LangGraph、CrewAI 这类**：是「造 Agent 的框架」，不是「帮你写代码的 Agent」，见 `../agent框架/README.md`。

### 1.4 读表口径

- **`NOASSERTION`**：GitHub 的许可证识别没能把仓库归到它能识别的标准类型。它不等于「没有许可证」，也不等于「可以随便商用」。要用，先读仓库根目录的 `LICENSE`。
- **「未声明」**：API 返回的许可证字段为空，同样以仓库为准。Claude Code 因此不计入开源选手。
- **「已归档」**：仓库只读，不再接受推送。
- **「活跃」只是快照当天的状态列**，不代表迭代速度。Aider 的状态是活跃，最近推送却停在 2026-05-22。选型时状态和日期都要看。
- **主语言只说明仓库主体**。OpenHands 记为 TypeScript，是因为这个仓库现在是 Agent Canvas 前端；Agent 本体和 Agent Server 在另一个仓库 `OpenHands/software-agent-sdk`，是 Python。

## 2. 方法论：12 个维度怎么定、为什么这么排

选型表最怕两件事：维度写成功能清单，谁都能打勾；格子里写「强大」「灵活」。所以先把每个维度要回答的问题定死，再往里填。

| # | 维度 | 这一格要回答的问题 | 为什么单列 |
|---|---|---|---|
| 1 | 开源程度与许可证 | 代码全开吗？什么许可证？商用、内嵌、改了要不要开源？ | 决定你能不能把它放进自家产品 |
| 2 | 运行形态 | 终端、IDE、桌面、网页，还是服务端？ | 形态决定风险面和权限模型 |
| 3 | 模型接入 | 只认自家模型，还是任意协议？能不能带 key、接本地模型？ | 决定锁定程度和单位成本 |
| 4 | 项目记忆文件 | 用什么文件沉淀约定？自动加载吗？ | 迁移成本的大头 |
| 5 | 扩展机制 | MCP、hooks、skills、插件、LSP，支持哪些？ | 决定能接多少现成工具 |
| 6 | 权限与沙箱 | 审批怎么问？有没有隔离？隔离到哪一层？ | 唯一出事不可逆的一格 |
| 7 | 上下文管理 | 怎么选文件、怎么压缩、怎么拆分？ | 大仓库里效果差距的来源 |
| 8 | 会话与无头模式 | 能恢复吗？脚本和 CI 里怎么调、输出什么格式？ | 自动化的入口 |
| 9 | 成本控制 | 按什么计费？有没有预算闸门？ | 决定敢不敢放手跑 |
| 10 | 可观测 | 日志、指标、费用，看得到吗？ | 排障和审计的依据 |
| 11 | 企业能力 | 策略管控、自托管、组织账号 | 团队用和一个人用是两件事 |
| 12 | 活跃度 | 最近推送、发布节奏、归档与分支策略 | 开源项目最大的风险是停更 |

填表时守住六条规则：

1. **许可证先于功能。** MIT 和 Apache-2.0 都允许商用、修改、分发，条件是保留署名和许可声明。Kilo Code 的 README 对 MIT 的表述就是这一句：可商用、可修改、可分发，保留署名和许可声明即可。Apache-2.0 另外带明确的专利授权条款。`NOASSERTION` 的两家在「能不能内嵌」这一格先画问号，读完 `LICENSE` 再定。
2. **运行形态连着安全边界看。** 终端型 Agent 直接碰你的 shell 和文件系统；IDE 型在编辑器进程里跑，靠审批弹窗兜底；服务端型把 Agent 放进容器或远程机器，靠隔离兜底。同样是「让 Agent 跑命令」，三类的风险面完全不同。
3. **模型接入分三档。** 只认自家订阅、自家加自带 key、任意协议加本地模型。档位越靠后迁移成本越低，但 harness 和模型的配合度通常越没保证。Gemini CLI 的 README 反过来说明了同一件事：harness 没为 Gemini 4+ 调优，所以跑分不代表模型水平。
4. **权限和沙箱是两层，别混。** 审批解决「我知不知道」，每次问你；隔离解决「它出事了能伤到什么」。只有审批没有隔离，手一滑就放行；只有隔离没有审批，Agent 在沙箱里可以为所欲为，只是出不来。Gemini CLI 文档的原话是「Sandboxing reduces but doesn't eliminate all risks」。
5. **MCP 看四个细节。** 传输字段名、命令行的默认作用域、免确认开关的语义、超时默认值。这四样是迁移时最容易写错的地方，第 5 节单独对照。
6. **活跃度看两个日期加一个分支策略。** 最近推送的日期，README 里写的发布节奏，以及有没有「某分支不再收新功能」这类声明。

## 3. 总表

格子里的内容都有出处，展开在第 4 节。三家参照行只给入口，不重复它们自己目录里的内容。

### 3.1 出身与形态

| 项目 | 开源程度与许可证 | 运行形态 | 模型接入 | 项目记忆文件 |
|---|---|---|---|---|
| Gemini CLI | Apache-2.0，README 自述 fully open source | 终端；无头脚本；VS Code 配套 | Google 账号（Code Assist 许可证）/ Gemini API Key / Vertex AI；只 Gemini 系 | `GEMINI.md` |
| Qwen Code | Apache-2.0；框架与 Qwen 模型都开源 | 终端、桌面、网页、编辑器、IM、daemon、SDK | OpenAI / Anthropic / Gemini / Qwen 四种 API 协议，加第三方与 Ollama / vLLM，运行时切换 | `QWEN.md`、`AGENTS.md`，加 Auto-Memory |
| OpenHands | MIT | 自托管 Web 控制台 + Agent Server；后端可在本地 / Docker / VM / 云 | 任意 LLM（LLM profiles） | 以官方文档为准 |
| Aider | Apache-2.0 | 终端；IDE 内写注释触发；浏览器复制粘贴 | 几乎任意 LLM，含本地模型 | 以官方文档为准 |
| Cline | Apache-2.0；JetBrains 插件未开源 | CLI、桌面、VS Code、JetBrains、SDK、ACP | Anthropic / OpenAI / Gemini / OpenRouter / Bedrock / Vertex / Ollama 等，加任意 OpenAI 兼容端点 | `.clinerules`，加 Skills |
| Kilo Code | MIT；CLI 是 OpenCode 的 fork | VS Code、JetBrains、CLI、云端 Agent、PR 审查 | 500+ 模型零加价，任务中途切换；可带自己的 key | 以官方文档为准 |
| goose | Apache-2.0；Linux 基金会 AAIF 项目 | 桌面、CLI、ACP 后端；oi-kit 可嵌入 | 85+ provider；进程内直接加载本地模型 | 以官方文档为准 |
| Crush | NOASSERTION，以 LICENSE 为准 | 终端 TUI；`crush serve` 后端 | 多 provider，加 OpenAI / Anthropic 兼容 API 与 Ollama；会话内切换 | `crush init` 创建的上下文文件（名可配），加 `context-path` |
| Copilot CLI | NOASSERTION，仓库公开 | 终端；容器镜像（无头服务） | 订阅内模型，`/model` 切换 | 以官方文档为准 |
| （参照）OpenCode | MIT | 终端、网页，桌面版 Beta | 见 `../opencode/04-Provider.md` | 见 `../opencode/03-AGENTS.md` |
| （参照）Codex CLI | Apache-2.0 | 终端 | 见 `../codex/README.md` | 见 `../codex/04-AGENTS与记忆.md` |
| （参照）Claude Code | 快照为「未声明」 | 终端 | 见 `../claude-code/README.md` | 见 `../claude-code/03-CLAUDE.md` |

### 3.2 扩展、安全、上下文、会话

| 项目 | 扩展机制 | 权限与沙箱 | 上下文管理 | 会话与无头 |
|---|---|---|---|---|
| Gemini CLI | MCP（Stdio / SSE / 流式 HTTP）、Extensions、自定义命令 | 审批；沙箱 5 类后端；工具级沙箱；沙箱扩张；Trusted Folders | Token Caching；`--include-directories`；多模态输入 | Checkpointing；`-p` 加 `--output-format json` / `stream-json` |
| Qwen Code | MCP、Hooks、Skills 与 Auto-Skills、LSP（实验性）、Computer Use | Plan Mode 加四档审批模式；Linux 工具执行沙箱；整 CLI 沙箱；Git worktree | Auto-Memory；SubAgents 独立上下文；`/goal` 的 token 预算 | `/resume`；`qwen -p`；daemon 重连；`/loop` 与 cron |
| OpenHands | ACP 接入第三方 Agent；Automation（定时 / webhook，接 Slack、GitHub、Linear、Notion）；MCP 以官方文档为准 | 无沙箱 / 单 Docker / 多 Docker / VM | 以官方文档为准 | 状态卷持久化；REST API；定时与事件触发 |
| Aider | 资料未涉及 | 资料未涉及沙箱；靠 git 提交回滚 | repo map；100+ 语言；图片与网页 | watch 模式；脚本化以官方文档为准 |
| Cline | MCP（`cline mcp`）；插件（SDK 注册工具与生命周期钩子）；Hooks（`--hooks-dir`） | 审批（`--auto-approve`）；`--yolo`；checkpoints 加 `/undo`；沙箱模式（`CLINE_SANDBOX` 设为 `1`） | `--compaction`、`--thinking`；子 Agent 与团队各持上下文 | 单轮 / `--json` / `--yolo` / `--zen`；`cline schedule`；`cline history` |
| Kilo Code | Marketplace（agents、skills、MCP、plugins）；自定义命令 | `autoApproval` 规则；`--auto`；YOLO；git 检查点；`--parallel` 分支隔离；沙箱以官方文档为准 | 模式切换（Code / Plan / Ask / Debug / Orchestrator / 自定义） | `--continue`；`/tasks`；`--auto --json`；超时与退出码 |
| goose | MCP 即扩展机制 | 审批是 oi-kit 里可编排的操作；可设访问控制；沙箱以官方文档为准 | 压缩（compaction）是 oi-kit 的一等操作 | 已保存会话；状态机从持久化对话恢复；ACP |
| Crush | MCP（三种传输、OAuth、Channels）、LSP、Hooks | `permissions allow` / `deny`；`--disabled-tools` / `--enabled-tools`；crushrc 是可信代码 | LSP 增强；每项目多会话；`auto-summarize`；large / small 双模型槽 | 每项目多会话；`crush serve`；无头以官方文档为准 |
| Copilot CLI | MCP（内置 GitHub MCP server）、LSP、skills（`~/.copilot/skills`） | 默认每个动作先预览再批准；目录信任；Autopilot（实验性） | LSP 增强 | prompt 模式（`copilot -p`）；容器无头服务加 SDK |

### 3.3 成本、观测、企业、活跃度

| 项目 | 成本控制 | 可观测 | 企业能力 | 活跃度（2026-11-24） |
|---|---|---|---|---|
| Gemini CLI | Token Caching；按许可证 / API key 按量 / Vertex | Telemetry & Monitoring 文档；`--debug`；F12 调试台；`/mcp` | Enterprise Guide；Vertex AI；Trusted Folders；服务账号模拟连 MCP | 活跃；preview / stable / nightly 三通道 |
| Qwen Code | `/goal` 内置 token 预算；Plus / Pro 订阅或自带 key | `qwen daemon logs -f`；`qwen sandbox` 报告；公开的 SWE-bench 评测 | System / User 设置分层；`--require-auth`；worktree 隔离 | 活跃；另有 1.0 Preview |
| OpenHands | 以官方文档为准 | `/alive` 健康检查；容器退出码；automation 运行历史 | OpenHands Enterprise；自托管安全加固指南 | 活跃；镜像 `1.44.0` |
| Aider | 自动提交，按 commit 看 diff | 以官方文档为准 | 以官方文档为准 | 状态活跃，最近推送 2026-05-22 |
| Cline | `cline -v` 显示 token 与估算成本；`--thinking` 分档 | `cline doctor`、`cline doctor log`；文件日志；NDJSON 事件流 | 自动信任系统证书库，可过企业 TLS 代理；连接器访问控制 | 活跃；有 `nightly` 通道 |
| Kilo Code | `/tasks` 显示每次任务的美元成本与 token | `/tasks` 排序；`--json` | `/teams` 切换组织；Cloud Agent；PR 审查 | 活跃；`main` 不收新功能，新功能进 `v2` |
| goose | 以官方文档为准 | Diagnostics & Reporting、Known Issues 文档 | Custom Distributions；治理文件；基金会项目 | 活跃 |
| Crush | `model add` 可录四项单价；large / small 模型槽分工 | `option debug`；`option metrics` | 以官方文档为准 | 活跃 |
| Copilot CLI | 每提交一个 prompt 扣 1 个 premium request | `/lsp`；`/feedback`；changelog | 组织 / 企业策略可整体禁用；MCP registry 与 allowlist 策略 | 活跃；有 prerelease 通道 |

## 4. 逐家上手要点

每家按同一顺序：定位，安装，能直接复制的配置，参数表，踩坑，一句取舍。

### 4.1 Gemini CLI：沙箱文档最全，但先确认你是不是它的目标用户

**定位。** Google 与开源社区维护的终端 Agent，TypeScript，Apache-2.0。README 顶部那段 IMPORTANT 比功能清单更值得先读：

1. 只为 **Gemini Code Assist Standard / Enterprise** 许可证和 Google Cloud 上的 **Code Assist for GitHub** 设计。
2. 没有免费档，也不含 Google AI Pro / Ultra（Google One）。这部分个人入口在 2026-06-18 迁到了 Antigravity CLI。
3. 没有为 Gemini 4 系列（例如 Gemini 4 Argon）及之后的模型调优。
4. 别拿它给 Gemini 模型跑分。harness 不匹配，分数不代表模型水平。

README 自己给了分流表：

| 工具 | 命令 | 适合谁 |
|---|---|---|
| Antigravity CLI | `agy` | 要交互式多 Agent 编程终端；用 Gemini 4 Argon 及更新的模型；免费或 Google AI Pro / Ultra 账号；Google Cloud |
| Gemini API CLI | `gemini-api` | 要无状态地调 Gemini 模型。它不是编程 harness，是给别的 Agent、脚本、CI 用的命令行 |
| Gemini CLI | `gemini` | 有 Code Assist Standard / Enterprise 或 Code Assist for GitHub 的组织，外加旧的付费 API / Vertex key |

所以：企业 Code Assist 用户，它是正选；个人想找免费的 Gemini 写代码入口，README 已经把你指向别处。

**安装。**

```bash
npx @google/gemini-cli                 # 不安装，直接跑
npm install -g @google/gemini-cli      # 全局安装
brew install gemini-cli                # Homebrew，macOS / Linux
sudo port install gemini-cli           # MacPorts，macOS
```

受限环境用 conda 先装 Node.js：

```bash
conda create -y -n gemini_env -c conda-forge nodejs
conda activate gemini_env
npm install -g @google/gemini-cli
```

三个发布通道，节奏写在 README 里：

| 通道 | 发版时间 | 安装命令 | 怎么选 |
|---|---|---|---|
| `preview` | 每周二 UTC 23:59 | `npm install -g @google/gemini-cli@preview` | 想提前试。未经完整验证，可能有回归 |
| `latest`（stable） | 每周二 UTC 20:00 | `npm install -g @google/gemini-cli@latest` | 上周 preview 的完整晋级加修复。日常用这个 |
| `nightly` | 每天 UTC 00:00 | `npm install -g @google/gemini-cli@nightly` | main 分支快照，默认带着未验证的问题 |

**认证。** 三选一，都是环境变量：

```bash
# 1. Google 账号 OAuth 登录。用组织发的付费 Code Assist 许可证时，先设 Google Cloud 项目
export GOOGLE_CLOUD_PROJECT="YOUR_PROJECT_ID"

# 2. Gemini API Key。README 的定位：需要指定模型，或要付费额度
export GEMINI_API_KEY="YOUR_API_KEY"

# 3. Vertex AI。README 的定位：企业团队与生产负载
export GOOGLE_API_KEY="YOUR_API_KEY"
export GOOGLE_GENAI_USE_VERTEXAI=true
```

**起步。**

```bash
gemini                                        # 在当前目录启动
gemini --include-directories ../lib,../docs   # 一次带上多个目录
gemini -m gemini-2.5-flash                    # 指定模型
```

**沙箱。** 这是 Gemini CLI 最值得学的一部分。开关有三级，优先级从高到低是命令行、环境变量、配置文件：

```bash
gemini -s -p "analyze the code structure"                        # 1. flag：-s 或 --sandbox
export GEMINI_SANDBOX=docker && gemini -p "build the project"    # 2. 环境变量
```

```json
{ "tools": { "sandbox": "docker" } }
```

上面是第 3 级，写进 `settings.json` 的 `tools` 对象。`GEMINI_SANDBOX` 的取值是 `true`、`docker`、`podman`、`sandbox-exec`、`runsc`、`lxc`。

| 后端 | 平台 | 隔离方式与特点 | 什么时候用 |
|---|---|---|---|
| macOS Seatbelt（`sandbox-exec`） | macOS | 轻量、系统内置。默认 profile `permissive-open`：默认拒绝，写入限制在项目目录，读和网络放开 | macOS 上的日常选择 |
| Docker / Podman | 跨平台 | 完整进程隔离。默认镜像 `ghcr.io/google/gemini-cli:latest`，工作目录挂到容器内的同一路径 | 要固定工具链 |
| Windows Native Sandbox | Windows | 用 `icacls` 给要写的文件设 Low Mandatory Level | Windows |
| gVisor / runsc | Linux | 文档称最强隔离：用户态内核拦截系统调用。不会自动探测，必须显式指定 `runsc` | 跑不可信代码 |
| LXC / LXD | Linux，实验性 | 整系统容器，带 `systemd`、`snapd`。容器必须先建好并运行，Gemini 不会自动创建 | 需要 Snapcraft、Rockcraft 这类工具 |

Seatbelt 有 6 个 profile，用 `SEATBELT_PROFILE` 环境变量切换。命名分两段：第一段是限制的严格度（`permissive` / `restrictive` / `strict`），第二段是网络走向（`open` 放行，`proxied` 走代理）。六个组合是 `permissive-open`（默认）、`permissive-proxied`、`restrictive-open`、`restrictive-proxied`、`strict-open`、`strict-proxied`。

三个进阶开关：

| 开关 | 类型 | 默认值 | 作用 |
|---|---|---|---|
| `security.toolSandboxing` | boolean | 启用（文档只给出关闭方法） | 工具级沙箱：`shell_exec`、`write_file` 这类工具调用在沙箱里跑，CLI 进程本身不在。UI 渲染和配置加载留在本地。要整进程隔离时设为 `false` |
| `SANDBOX_MOUNTS` | string | 无 | 把工作区外的路径挂进沙箱。格式 `from:to:opts`，逗号分隔；`to` 省略则同路径，`opts` 省略则 `ro`；`from` 必须是绝对路径 |
| `SANDBOX_FLAGS` | string | 无 | 给 `docker` / `podman` 命令追加参数，空格分隔 |

```bash
export SANDBOX_MOUNTS="/path/on/host:/path/in/container:rw,/another/path:ro"
export SANDBOX_FLAGS="--security-opt label=disable"   # 例：Podman 下关掉 SELinux 标签
```

**沙箱扩张（Sandbox Expansion）**是个值得记住的设计。沙箱里的命令因为权限不足失败，或者被提前判定需要额外权限（文档举的例子是 `npm install`），CLI 会弹一个扩张请求，写明要哪些目录或网络。你批准后，这次运行按放宽后的权限执行。三步是检测、请求、批准，放宽只对当次生效。它解决的是「为了一个命令，把整个会话调宽」的旧问题。

**自定义沙箱镜像**有两条路。一是用现成镜像，把 `tools.sandbox` 写成对象，或设 `GEMINI_SANDBOX_IMAGE`：

```json
{
  "tools": {
    "sandbox": {
      "command": "docker",
      "image": "us-central1-docker.pkg.dev/my-project/my-repo/my-custom-sandbox:latest"
    }
  }
}
```

二是在项目根放 `.gemini/sandbox.Dockerfile`，让 CLI 自己构建。用默认镜像做基础时需要 `gh` CLI 已登录：

```bash
BUILD_SANDBOX=1 GEMINI_SANDBOX=docker gemini -p "run my custom build"
```

**MCP。** 配置写在 `settings.json` 的 `mcpServers` 对象里，支持 Stdio、SSE、流式 HTTP 三种传输。

```json
{
  "mcpServers": {
    "pythonTools": {
      "command": "python",
      "args": ["-m", "my_mcp_server", "--port", "8080"],
      "cwd": "./mcp-servers/python",
      "env": {
        "DATABASE_URL": "$DB_CONNECTION_STRING",
        "API_KEY": "${EXTERNAL_API_KEY}"
      },
      "timeout": 15000
    },
    "httpServerWithAuth": {
      "httpUrl": "http://localhost:3000/mcp",
      "headers": { "Authorization": "Bearer your-api-token" },
      "timeout": 5000
    }
  }
}
```

也可以不手改 JSON，用命令行：

```bash
gemini mcp add -e API_KEY=123 -e DEBUG=true my-stdio-server /path/to/server arg1 arg2 arg3
gemini mcp add --transport http --header "Authorization: Bearer abc123" secure-http https://api.example.com/mcp/
gemini mcp list
gemini mcp remove my-server
gemini mcp disable my-server --session
```

`gemini mcp add` 的参数：

| 参数 | 类型 | 默认值 | 取值 | 何时用 |
|---|---|---|---|---|
| `-s, --scope` | string | `project` | `user` / `project` | 决定写 `~/.gemini/settings.json` 还是 `.gemini/settings.json` |
| `-t, --transport` | string | `stdio` | `stdio` / `sse` / `http` | 远程服务用 `http` |
| `-e, --env` | key=value | 无 | 可重复 | 给 server 进程传变量。必须显式写，原因见下面的环境净化 |
| `-H, --header` | string | 无 | 可重复 | `http` / `sse` 的鉴权头 |
| `--timeout` | number | 无 | 毫秒 | server 启动慢时调大 |
| `--trust` | flag | 关 | 无 | 跳过该 server 全部工具确认。只给自己完全控制的 server |
| `--description` | string | 无 | 自由文本 | 说明 |
| `--include-tools` | 逗号分隔 | 全部工具 | 工具名 | 白名单 |
| `--exclude-tools` | 逗号分隔 | 无 | 工具名 | 黑名单，优先于白名单 |

server 配置对象的字段：

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `command` | string | 三选一，必填其一 | Stdio 可执行文件 |
| `url` | string | 三选一，必填其一 | SSE 端点 |
| `httpUrl` | string | 三选一，必填其一 | 流式 HTTP 端点 |
| `args` | string[] | 无 | Stdio 命令参数 |
| `headers` | object | 无 | 配 `url` / `httpUrl` |
| `env` | object | 无 | 支持 `$VAR_NAME`、`${VAR_NAME}`（全平台）和 `%VAR_NAME%`（仅 Windows） |
| `cwd` | string | 无 | Stdio 工作目录 |
| `timeout` | number | 600000（10 分钟） | 请求超时，毫秒 |
| `trust` | boolean | `false` | 为 `true` 时绕过该 server 所有工具确认 |
| `includeTools` | string[] | 无 | 只暴露列出的工具 |
| `excludeTools` | string[] | 无 | 对模型隐藏列出的工具，优先于 `includeTools` |
| `targetAudience` | string | 无 | 配 `"authProviderType": "service_account_impersonation"`：IAP 上允许的 OAuth Client ID |
| `targetServiceAccount` | string | 无 | 同上：要模拟的 Google Cloud 服务账号邮箱 |

全局还有一层 `mcp` 对象：`mcp.allowed` 是 server 名白名单，`mcp.excluded` 是黑名单，`mcp.serverCommand` 是全局启动命令。

四个机制点，排障时用得上：

- **工具命名。** 每个 MCP 工具一律改名为 `mcp_{serverName}_{toolName}`。两个 server 别名相同且工具同名，后注册的覆盖先注册的。
- **schema 净化。** `$schema` 和 `additionalProperties` 会被剥掉；`anyOf` 里的 `default` 会被删（为了 Vertex AI 兼容）。
- **环境净化。** CLI 启动 MCP 进程前，默认从继承的环境里抹掉敏感变量：`GEMINI_API_KEY`、`GOOGLE_API_KEY` 这类核心 key，匹配 `*TOKEN*`、`*SECRET*`、`*PASSWORD*`、`*KEY*`、`*AUTH*`、`*CREDENTIAL*` 的变量，以及证书和私钥。你在 `env` 里显式写的变量不受影响。
- **确认四选项。** 没开 `trust` 时，每次工具调用可以选：只此一次、总是允许这个工具、总是允许这个 server、取消。前两个「总是」进内部白名单，粒度分别是 `serverName.toolName` 和 `serverName`。

**无头。**

```bash
gemini -p "Explain the architecture of this codebase"
gemini -p "Explain the architecture of this codebase" --output-format json
gemini -p "Run tests and deploy" --output-format stream-json
```

`json` 给脚本解析和错误处理，`stream-json` 给长时间任务的实时事件流。

**踩坑。**

1. 症状：装完发现没有免费额度，或登录后用不了。原因：个人免费档和 Google AI Pro / Ultra 已迁走。解法：确认手里有 Code Assist 许可证或 API key；个人用户按 README 走 Antigravity CLI。
2. 症状：沙箱里命令报 `Operation not permitted`。原因：操作要访问沙箱外的路径或网络。解法：换更宽的 Seatbelt profile，或用 `SANDBOX_MOUNTS` 加挂载。调试用 `DEBUG=1 gemini -s -p "debug command"`。
3. 症状：沙箱里缺命令。原因：默认镜像很小。解法：写自定义 Dockerfile，或用 `sandbox.bashrc` 装。注意自动构建 `BUILD_SANDBOX` 只在从源码运行 Gemini CLI 时可用，npm 安装的版本需要预构建镜像。
4. 症状：开了沙箱后 MCP server 连不上。原因：server 的可执行文件、依赖、网络、环境变量在沙箱里不可达。解法：文档给四条，用自带全部依赖的 Docker 化 server，保证路径可达，放开必要的网络，确认变量传进去。
5. 症状：MCP server 里读不到宿主机的 token。原因：环境净化把它抹掉了。解法：在该 server 的 `env` 里显式写出。
6. 症状：启动时 MCP 的错误不明显。原因：后台 server 的连接错误默认静默，只提示一句「MCP issues detected. Run /mcp list for status.」。解法：跑 `gemini mcp list` 或会话里 `/mcp`，状态有 `CONNECTED`、`CONNECTING`、`DISCONNECTED` 三种。
7. 症状：CI 或远程服务器上远程 MCP 的 OAuth 走不通。原因：授权流程要开浏览器接收回调。解法：文档明确三种环境不行，没有浏览器的无头环境、没有 X11 转发的 SSH、不支持浏览器的容器。改用 `headers` 传静态 token，或在 Google Cloud 内用服务账号模拟。
8. 症状：Windows 上文件被沙箱改过后权限看着不对。原因：原生沙箱用 `icacls` 设的 Low 完整性级别会留在文件上。解法：`icacls "C:\path\to\dir" /setintegritylevel Medium` 重置。

**取舍。** 有 Code Assist 许可证、在 Google Cloud 上工作，用它。想要一份教科书级的沙箱设计，读它。个人想免费使用 Gemini，别从这进。要用 Gemini 4 系列并且在乎效果，README 自己说了没调优。本仓库 `../gemini-cli/` 目录有六篇逐项展开，沙箱和企业管控从 `../gemini-cli/03-配置沙箱与企业管控.md` 读起，MCP 与扩展看 `../gemini-cli/05-MCP-Extensions与Hooks.md`。

### 4.2 Qwen Code：入口最多、协议最杂的多端 Agent

**定位。** Apache-2.0，TypeScript。README 的一句话是「terminal, editor, desktop, browser, and chat」五类入口都覆盖。框架和 Qwen 模型一起开源。它起于 Gemini CLI v0.8.2，从 v0.1 起停止同步上游、独立开发，所以你会发现它和 Gemini CLI 的沙箱、MCP 配置很像，但细节处处不同。

README 另有一个 **Qwen Code 1.0 Preview**：把 Qoder 的 agent harness 能力和 Qwen Code 合到一个开源版本里。本文的安装和命令都针对 main 版本，和 README 的口径一致。

**安装。**

```bash
curl -fsSL https://qwen-code-assets.oss-cn-hangzhou.aliyuncs.com/installation/install-qwen-standalone.sh | bash   # Linux / macOS
npm install -g @qwen-code/qwen-code@latest    # 需要 Node.js 22 或更高
brew install qwen-code                        # macOS / Linux
```

Windows 用 PowerShell：

```powershell
irm https://qwen-code-assets.oss-cn-hangzhou.aliyuncs.com/installation/install-qwen-standalone.ps1 | iex
```

装完重启终端，让环境变量生效。

**起步。**

```bash
cd /path/to/your-project
qwen
```

进会话后运行 `/auth`，选 **Qwen Account with Subscription** 用 Plus 或 Pro 订阅登录，或者给某个 provider 配 API key。

**Daemon 模式。** 这是 Qwen Code 和其它终端型选手最大的区别：它能作为常驻服务跑，让浏览器、编辑器、SDK、自动化客户端共享 Agent 会话，不用各自起进程。

```bash
qwen serve --open      # 前台启动并打开 Web Shell，默认地址 http://127.0.0.1:4170
qwen daemon start
qwen daemon status
qwen daemon logs -f
qwen daemon stop
```

这一步最容易漏：daemon 默认监听 loopback，**不带 bearer 认证**。本机任何能连上它的进程都能调用完整 API，包括执行代码。共享或不可信的主机上，必须设 `QWEN_SERVER_TOKEN` 并加 `--require-auth`。

**MCP。** 配置在 `settings.json` 的 `mcpServers`，有两个作用域：用户级 `~/.qwen/settings.json`（默认），项目级 `.qwen/settings.json`。

```bash
qwen mcp add --transport http my-server http://localhost:3000/mcp        # 默认写用户级
qwen mcp add --scope user --transport http my-server http://localhost:3000/mcp
qwen mcp add pythonTools -e DATABASE_URL=$DB_CONNECTION_STRING -e API_KEY=$EXTERNAL_API_KEY \
  --timeout 15000 python -m my_mcp_server --port 8080
```

等价的 JSON：

```json
{
  "mcpServers": {
    "pythonTools": {
      "command": "python",
      "args": ["-m", "my_mcp_server", "--port", "8080"],
      "cwd": "./mcp-servers/python",
      "env": {
        "DATABASE_URL": "$DB_CONNECTION_STRING",
        "API_KEY": "${EXTERNAL_API_KEY}"
      },
      "timeout": 15000
    },
    "httpServerWithAuth": {
      "httpUrl": "http://localhost:3000/mcp",
      "headers": { "Authorization": "Bearer your-api-token" },
      "timeout": 5000
    }
  }
}
```

三种传输怎么选：

| 传输 | JSON 字段 | 什么时候用 |
|---|---|---|
| `http` | `httpUrl`，可加 `headers` | 远程服务。文档的建议是两者都支持时优先 HTTP |
| `sse` | `url`，可加 `headers` | 只支持 Server-Sent Events 的旧 server |
| `stdio` | `command`、`args`，可加 `cwd`、`env` | 本机进程：脚本、CLI、Docker |

`qwen mcp add` 的参数：

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `<name>` | string | 必填 | server 名，唯一 |
| `<commandOrUrl>` | string | 必填 | `stdio` 的命令，或 `http` / `sse` 的 URL |
| `[args...]` | string[] | 无 | `stdio` 命令的参数 |
| `-s, --scope` | string | `user` | `user` 或 `project`。Gemini CLI 同一个参数默认是 `project` |
| `-t, --transport` | string | `stdio` | `stdio` / `sse` / `http` |
| `-e, --env` | key=value | 无 | 可重复 |
| `-H, --header` | string | 无 | 可重复 |
| `--timeout` | number | 无 | 毫秒 |
| `--trust` | flag | 关 | 在受信任工作区跳过该 server 的确认 |
| `--include-tools` | 逗号分隔 | 全部 | 白名单 |
| `--exclude-tools` | 逗号分隔 | 无 | 黑名单，优先 |
| `--oauth-client-id` 等六个 `--oauth-*` | string | 回调地址默认 `http://localhost:7777/oauth/callback` | 只对 `sse` / `http` 有效，配 `stdio` 会被拒绝 |

三个和 Gemini CLI 不一样、迁移时必须知道的点：

- **`trust` 多一个前提。** Qwen 的 `trust: true` 只在受信任工作区生效。断线重连后，只有 server 受信、工作区受信、并且工具声明了 `idempotentHint: true` 或一致的只读注解，才会重放当前这次调用。其它情况不重放，并提示结果可能未知。文档特意说明，注解是 server 给的行为提示，不是权限边界。
- **渐进式发现。** 交互模式下界面先出来，右下角状态胶囊显示 `N/M MCP servers ready`；非交互模式（`--prompt`、stream-json、ACP）仍然等发现完成再发第一条 prompt，保证脚本看到完整工具集。每个 server 有独立的 `discoveryTimeoutMs`：stdio 默认 30 秒，远程默认 5 秒。它和 `timeout` 是两回事，后者是工具调用超时，默认 10 分钟。
- **变量前缀。** 文档注明，历史上部分沙箱变量用过 `GEMINI_*` 前缀，新变量一律 `QWEN_*`。

**沙箱。** 两套并存，先分清。

第一套是 Linux 的工具执行沙箱，文档把它放在最前面。前置条件是把 `bwrap`（Bubblewrap）装在 `/usr/bin/bwrap`。配置写进用户设置 `~/.qwen/settings.json`，或管理员的 System 设置：

```json
{
  "tools": {
    "executionSandbox": {
      "backend": "auto",
      "filesystem": "workspace-write",
      "network": "closed"
    }
  }
}
```

| 字段 | 类型 | 默认值 | 取值 | 说明 |
|---|---|---|---|---|
| `backend` | string | `auto` | `auto` / `bwrap` / `landlock` | `auto` 先试 bwrap；bwrap 不可用且网络为 `open` 时，可在 Landlock ABI 3 及以上的内核上退到内置 Landlock helper |
| `filesystem` | string | 必填 | `read-only` / `workspace-write` | 是否允许写当前工作区 |
| `network` | string | 必填 | `closed` / `open` | `closed` 在 bwrap 下阻断普通的外部 IP 连接，`open` 共享宿主网络 |

这套沙箱的边界，文档写得很直白，照抄要点：

- CLI 本体、模型传输、认证、会话存储都留在宿主。
- 审批模式和 YOLO 模式**不会**放宽这里的文件系统和网络策略。
- 工作区设置不能开、关或改这个策略。优先级是 System 高于 User 高于 SystemDefaults。
- Landlock 做不到 `network: closed`，报告的是 `partial` 级别；它不建 PID 和网络命名空间，命令能看到宿主进程。
- 这个模式只支持普通无头 CLI 和两个终端 UI。ACP、`qwen serve`、web 终端明确拒绝它。MCP、LSP、可执行的 hooks、worktree 管理、外部 Agent 等在该模式下被禁用或拒绝。

先验证边界，再跑任务：

```bash
qwen sandbox
qwen sandbox --verify
qwen sandbox -- sh -c 'printf "confined command\n"'
```

第二套是整 CLI 沙箱，和 Gemini CLI 同源：macOS 用 Seatbelt，Linux / Windows 用 Docker 或 Podman。

```bash
qwen -s -p "analyze the code structure"          # flag
export QWEN_SANDBOX=true && qwen -p "run the test suite"
```

```json
{ "tools": { "sandbox": true } }
```

优先级是环境变量、命令行 flag、配置文件。`QWEN_SANDBOX` 一旦设了，就覆盖 flag 和 `settings.json`。注意这和 Gemini CLI 的顺序**正好相反**，那边是 flag 最高。`QWEN_SANDBOX=true` 在 macOS 上通常选 `sandbox-exec`，在 Linux / Windows 上要求装了 `docker` 或 `podman`。

Seatbelt 的 6 个 profile 同样用 `SEATBELT_PROFILE` 切换：`permissive-open`（默认）、`permissive-closed`、`permissive-proxied`、`restrictive-open`、`restrictive-closed`、`restrictive-proxied`。文档的建议是从 `permissive-open` 开始，工作流没问题时再收紧到 `restrictive-closed`。沙箱镜像的四层优先级是 `--sandbox-image`、`QWEN_SANDBOX_IMAGE`、`tools.sandboxImage`、CLI 包里的内置默认镜像。

**能力清单。** README 把实验性和需主动开启的都标了出来：

| 能力 | 状态 | 说明 |
|---|---|---|
| SubAgents | 内置 | 子任务交给有独立上下文和工具集的 Agent，前台或后台 |
| Agent Teams | 实验性 | 一个 leader 协调队友，共享任务列表、互发消息；有只读的调查员，和至多一个在 worktree 里写入的执行者 |
| Agent Arena | 实验性 | 同一任务在多个模型上、各自的 Git worktree 里跑，并排比较，合并胜出的 |
| Dynamic Workflows | 需主动开启 | 模型写 JavaScript 工作流来编排 Agent：并行扇出、验证轮、可恢复的运行 |
| Goals | 内置 | `/goal` 让会话跨轮次持续工作，直到独立的验证者接受结果，受 token 预算约束 |
| Scheduled tasks | 内置 | `/loop` 和 cron 工具按间隔或定点重跑 prompt |
| Auto-Memory | 内置 | Agent 自己写笔记、跨会话召回；`QWEN.md` 和 `AGENTS.md` 自动加载 |
| Skills 与 Auto-Skills | 部分需主动开启 | 内置 `/review`、`/batch`、`/bugfix`；`/learn` 把文档或代码提炼成 skill；Agent 自己生成 skill 需主动开启；`/curator` 维护 skill 库 |
| Hooks | 内置 | 工具调用前后、会话开始和结束等生命周期事件跑自己的脚本 |
| LSP | 实验性，需主动开启 | 跳转定义、引用、诊断、代码操作 |
| Plan Mode 与审批模式 | 内置 | 先只读规划，再选逐次确认、自动编辑、分类器驱动的 Auto Mode，或 YOLO |
| Sandbox 与 Git worktrees | 内置 | 沙箱限制工具执行，临时 worktree 隔离大范围修改 |
| Computer Use 与 Browser Use | 内置 | 通过原生 MCP 工具自动化桌面应用和浏览器 |
| 语音输入、Qwen Live、图片生成 | Live 为实验性 | 语音听写；Web Shell 里的实时语音对话；`image_gen` 工具产出 PNG |

**自动化入口。** 除了终端，还有这些：

| 入口 | 怎么用 | 状态 |
|---|---|---|
| 桌面 | Qwen Code Desktop，macOS / Windows / Linux | 正式 |
| 网页 | `qwen serve --open` 打开 Web UI | 实验性 |
| 编辑器 | VS Code、Zed、JetBrains 插件 | 正式 |
| IM | Telegram、钉钉、微信、企业微信、飞书、QQ 机器人、邮件、GitHub，然后 `qwen channel start` | 正式 |
| 无头 | `qwen -p "..."`，用于脚本、CI/CD、批处理 | 正式 |
| SDK | TypeScript、Python、Java | 正式 |
| daemon | `qwen serve`，HTTP 加 SSE，走 ACP | 实验性 |

Python SDK 最小示例：

```python
import asyncio

from qwen_code_sdk import is_sdk_result_message, query


async def main() -> None:
    result = query(
        "Summarize the repository layout.",
        {
            "cwd": "/path/to/project",
            "path_to_qwen_executable": "qwen",
        },
    )

    async for message in result:
        if is_sdk_result_message(message):
            print(message["result"])


asyncio.run(main())
```

**一个值得对照着看的数字。** README 公布了 SWE-bench Verified 成绩：七个 Qwen Code 版本，用同一个 Qwen 3.7 Max 模型，500 个任务、每版本三次试验，平均分落在 76.40% 到 77.80% 之间（0.0.14 为 77.80%，0.1.0 为 76.73%，0.5.0 为 76.60%，0.10.0 为 76.47%，0.15.0 为 77.67%，0.19.0 为 76.40%，0.22.0 为 77.33%）。同一天，Gemini CLI 的 README 在说「别拿我跑分」。两家对 harness 与评测的态度相反，读数字时记住这是项目方自测。

**踩坑。**

1. 症状：加了 MCP server，模型看不到工具。原因：Qwen Code 在你加 server 之前已经在跑。解法：在同一个项目里重启。
2. 症状：Java 项目在 Docker 沙箱里跑不起来。原因：官方镜像刻意做小，默认不含 Java。解法：在项目里写 `.qwen/sandbox.Dockerfile`，然后重建。
3. 症状：远程服务器上 MCP 的 OAuth 回调失败。原因：默认回调地址是 `http://localhost:7777/oauth/callback`。解法：用 `--oauth-redirect-uri` 指到一个以 `/oauth/callback` 结尾的公网地址，再把它反代到本机的 `http://127.0.0.1:7777/oauth/callback`。Qwen Code 不终结 TLS，证书由代理负责。
4. 症状：共享机器上 OAuth token 明文落盘。原因：默认存在 `~/.qwen/mcp-oauth-tokens.json`，明文，权限 0600。解法：设 `QWEN_CODE_FORCE_ENCRYPTED_FILE_STORAGE=true`，改用系统 keychain，或 AES-256-GCM 加密的 `~/.qwen/mcp-oauth-tokens-v2.json`。
5. 症状：项目 `.env` 里写了 `DEBUG=true` 却不生效。原因：CLI 自动排除它。解法：Qwen Code 专用配置放 `.qwen/.env`。
6. 症状：`qwen --sandbox "查询内容"` 报错。原因：新版解析器把 `--sandbox` 后面的词当成后端名，不认识就拒绝。解法：写 `qwen --sandbox=true "查询内容"`，或 `qwen --sandbox -p "查询内容"`。提示词里带选项样式的文本时一律用 `-p "..."`。
7. 症状：升级后旧的 bwrap 配置报迁移错误。解法：去掉 `--sandbox bwrap`、`tools.sandbox: "bwrap"`、`QWEN_SANDBOX=bwrap`、`QWEN_SANDBOX_NET`、`QWEN_SANDBOX_PROXY_COMMAND`，改配 `tools.executionSandbox`；从旧沙箱外面的 shell 重启，继承来的 `SANDBOX=bwrap` 会被拒绝。
8. 症状：启动失败，退出码 52。原因：SystemDefaults、User 或 System 的设置文件损坏或不可读，新版不再静默重置。解法：按报错里点名的文件修 JSON 或恢复读权限，再重启。

Java 那条的 Dockerfile：

```dockerfile
FROM ghcr.io/qwenlm/qwen-code:latest

RUN apt-get update && \
    apt-get install -y openjdk-17-jre && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
```

```bash
QWEN_SANDBOX=docker BUILD_SANDBOX=1 qwen -s
```

**取舍。** 要多端、多协议、本地模型、中文 IM 集成，它是这一批里覆盖最广的。只需要一个安静的终端搭档，它的入口多反而是负担。本地模型怎么选看 `../本地模型/05-接入编码工具.md`。

### 4.3 OpenHands：管一队 Agent 的自托管控制中心

**定位。** MIT。它不是终端助手，而是一个 Web 控制台 **Agent Canvas** 加一个 **Agent Server**。你自己托管，Agent 跑在本地、Docker 容器、VM 或云上，并且可以在这些后端之间切换。Agent 本体默认是开源的 OpenHands agent，也可以换成 Claude Code、Codex、Gemini CLI、Pi、OpenCode，或任何 ACP 兼容的 Agent。

和别的选手比，它多出来的是 **Automation**：按计划或响应 webhook 事件运行，接 Slack、GitHub、Linear、Notion。README 举的例子是「生成报告发到 Slack」「把 GitHub issue 自动拆成任务」。

**架构。** 四个仓库各管一段：

| 仓库 | 职责 |
|---|---|
| `OpenHands/OpenHands` | Agent Canvas 前端、面向用户的控制中心、后端选择、本地栈编排 |
| `OpenHands/software-agent-sdk` | Python SDK、Agent Server、agents、tools、conversations、workspaces、events，以及权威的 server API |
| `OpenHands/typescript-client` | 浏览器可用的 TypeScript 客户端，调 Agent Server API |
| `OpenHands/automation` | 自动化定义、调度、webhook、运行历史、分发 |

运转方式一句话：Automation 服务决定**什么时候**跑，把会话派给 Agent Server；Agent Server 和 SDK 决定**跑什么**。每个 Agent Server 占一个 host 和 port，Canvas 可以连多个并来回切。官方的建议是同一个前端下混用，比如团队共享一个服务器上的 Agent 做代码审查和依赖升级，个人的 Agent 跑在自己笔记本上。

**安装。** 四种方式，隔离程度完全不同：

| 方式 | 前置条件 | 命令 | 隔离 |
|---|---|---|---|
| 1 无沙箱 | Node.js 24 或更高，`uv` | `npm install -g @openhands/agent-canvas`，然后 `agent-canvas` | 无。README 的 WARNING：Agent 对你的文件系统有完全访问权 |
| 2 单 Docker 沙箱 | Docker | 见下面的 `docker run` | 整个栈在容器里 |
| 3 多 Docker 沙箱 | Node.js 24 或更高，`uv`，Docker | `OH_CONVERSATION_RUNTIME=docker agent-canvas` | 每个会话一个容器，各有自己的 Agent Server 和工具 |
| 4 源码 | Node.js 24 或更高，npm 11.12.1，`uv` | `git clone`、`npm ci`、`npm run dev` | 无。同方式 1 的 WARNING |

方式 2 的完整命令：

```sh
export PROJECTS_PATH="$HOME/projects"   # 放项目文件夹的目录
mkdir -p "$PROJECTS_PATH"

docker run -it --rm \
  -p 127.0.0.1:8000:8000 \
  -e AGENT_CANVAS_ALLOW_LAN_SESSION_KEY=true \
  -v openhands-state:/home/openhands/.openhands \
  -v "${PROJECTS_PATH}:/projects" \
  ghcr.io/openhands/agent-canvas:1.44.0
```

然后打开 `http://localhost:8000/canvas`。Agent 能访问 `PROJECTS_PATH` 下的任何项目。设置、密钥、会话存在命名卷 `openhands-state` 里；容器删了卷还在，下次复用就保留了状态。备份用 `docker volume inspect openhands-state`。

方式 1 和 4 的 UI 在 `http://localhost:8000`。`agent-canvas` 默认起完整的本地栈，也可以拆开：

```sh
agent-canvas --frontend-only   # 只起静态前端和 ingress
agent-canvas --backend-only    # 只起 agent server、automation backend 和 ingress
```

**监听与密钥。** 要把它开到局域网，这一步最容易漏：

| 启动方式 | 默认监听 | 会话密钥 | 暴露到局域网或公网 |
|---|---|---|---|
| 本地 `npx` / `npm run dev` | 仅 `127.0.0.1` | 自动注入 UI，因为其它机器够不着 | 加 `--host 0.0.0.0` 或设 `OH_BIND_HOST`。此时密钥**不再注入**，UI 改成 API key 入口，和 `--public` 一样 |
| Docker | 容器的全部接口（为了端口发布） | 默认不注入 HTML | 上面的快速开始显式开了注入，同时只把端口发布到 `127.0.0.1`。要发布到局域网或公网，就去掉 `AGENT_CANVAS_ALLOW_LAN_SESSION_KEY`，在 UI 里输 API key。`LOCAL_BACKEND_API_KEY` 设成强值，或用 `docker exec <container> sh -c 'cat "$STATE_DIR/api-key.txt"'` 取自动生成的值 |

面向公网的部署，README 的要求是照自托管指南做安全加固。

**踩坑。**

1. 症状：Linux Docker Engine 下启动报 `Permission denied`。原因：容器内的 uid 10001 对工作区没有读写权。解法：改属主或加 ACL。专用工作区可以用 `find "$PROJECTS_PATH" -type d -exec chmod a+rwX {} +` 和 `find "$PROJECTS_PATH" -type f -exec chmod a+rw {} +` 放开。别对 `~/.openhands` 这么做，状态目录全局可写意味着本机别的用户能替换会话密钥。SELinux 主机上检查挂载是否需要 `:z` 或 `:Z` 标签。Docker Desktop 的 macOS / Windows 会处理挂载权限，通常不用管。
2. 症状：容器自己退出了。原因：Agent Server 大约 30 秒不响应 `/alive` 检查，入口脚本就让容器以退出码 1 停掉。这是设计，为了让崩溃可见，而不是留下一个每个请求都返回 502 的容器。解法：要自动恢复，用 `--restart unless-stopped` 代替 `--rm`，Compose 里写 `restart: unless-stopped`。
3. 症状：换了容器用户后，浏览器配置目录不可访问。解法：保持默认用户。非改不可，就配一个可写的 `XDG_CONFIG_HOME`，并保证状态和工作区挂载可访问。
4. 症状：多沙箱模式下两个会话改同一个目录，互相覆盖。原因：它隔离的是会话执行，同一个宿主工作区的文件仍然共享。解法：用不同目录或不同 worktree。已有的本地会话不会被转换成容器会话。
5. 症状：以为多沙箱模式把整套服务都关进了沙箱。原因：Canvas 和 automation 服务还在宿主上。解法：要整套隔离，用方式 2。
6. 症状：从源码装依赖时，七天的发布冷却没生效。原因：`npm install --min-release-age=7` 需要 npm 11.10 或更高，旧版本不执行。解法：先 `npm --version`，用 `npm ci` 回放提交的锁文件。这只影响贡献者，不影响安装已发布的 Canvas 包。

**取舍。** 要常驻、要多人共享、要定时和事件触发、要一队 Agent 并行，用它。只想在自己的终端里改代码，它太重。跨工具的定时调度对照见 `../loop工程/05-跨工具调度对照.md`。

### 4.4 Aider：小步快跑的终端结对工具

**定位。** Python，Apache-2.0。它的核心不是自主 Agent，而是「你指哪、它改哪、改完自动 git 提交」。README 的三个徽章给出了规模：安装 6.8M，每周处理 15B token，上一个版本 88% 的新代码由 Aider 自己写。

先说风险：最近推送是 2026-05-22，到核实日半年没有新推送。选它之前接受这一点。

**安装与起步。**

```bash
python -m pip install aider-install
aider-install

cd /to/your/project

aider --model deepseek --api-key deepseek=<key>
aider --model sonnet --api-key anthropic=<key>
aider --model o3-mini --api-key openai=<key>
```

README 说效果最好的搭配是 Claude 3.7 Sonnet、DeepSeek R1 和 Chat V3、OpenAI o1、o3-mini 和 GPT-4o，也能接几乎任何 LLM，包括本地模型。

**配置的四种等价写法。** 官方配置文档的例子：

```bash
aider --dark-mode
```

```yaml
dark-mode: true
```

```bash
export AIDER_DARK_MODE=true
```

```bash
AIDER_DARK_MODE=true
```

第二条写在 `.aider.conf.yml` 里，可以放在家目录或 git 仓库根；第三条是环境变量；第四条写在 `.env` 文件里。从这一个例子看，环境变量的规律是选项名大写、连字符换下划线、前面加 `AIDER_`。其余选项以官方 Options reference 为准。

**它靠什么管上下文。** repo map。Aider 给整个代码库建一张地图，这是它在大项目里也能工作的原因。道理是这样的：大仓库不可能整个塞进上下文，让模型自己翻文件又慢又容易漏；预先把符号和依赖关系浓缩成一张图，模型就知道改 A 要连带看 B。它支持 100 多种语言，README 点名的有 python、javascript、rust、ruby、go、cpp、php、html、css。地图怎么排序、占多少 token 预算，以官方文档的 Repository map 页为准。

**功能一览。**

| 能力 | 说明 |
|---|---|
| Git 集成 | 自动提交，带合理的提交信息；用熟悉的 git 工具 diff、管理、撤销 |
| 在 IDE 里用 | 在代码里加注释提出修改请求，Aider 会处理 |
| 图片与网页 | 加进对话，提供截图、参考文档等视觉上下文 |
| 语音 | 说话提需求，让它实现 |
| lint 与测试 | 每次修改后自动跑，发现问题自己修 |
| 复制粘贴到网页聊天 | 不用 API key，在浏览器的聊天界面里用它整理上下文 |

**踩坑。**

1. 症状：指望它自己装依赖、起服务、跑完整发布流程。原因：它的设计重心是编辑、提交、lint / test 回路，不是自主运维。解法：把任务拆成明确的修改请求；要自主执行链路的换别的工具。
2. 症状：用了新模型，编辑格式不对。原因：半年没推送，README 点名的最佳搭配停在上面那几个。解法：换模型前先看官方文档的模型告警页。
3. 症状：每改一点就被提交，想攒着一起看。原因：自动提交是它的默认工作方式。解法：README 给的路径是用 git 工具回看和撤销；是否关闭自动提交，对应开关以官方配置文档为准，这里不凭印象列参数。
4. 资料缺口：MCP、沙箱、项目记忆文件名，资料里都没有。以官方文档为准。

**取舍。** 改动明确、要细粒度审 diff、预算敏感，它很合适。要 Agent 长时间自主跑，或者需要 MCP 生态，别选。

### 4.5 Cline：一套核心，五个表面

**定位。** Apache-2.0。同一个 Agent 核心跑在 CLI、桌面应用、VS Code 扩展、JetBrains 插件和 SDK 里。CLI README 的原话是：plan / act 模式、MCP、checkpoints、rules、skills、provider 配置，在各表面行为一致。一个边界要先知道：JetBrains 插件目前没有开源，README 的产品索引里写得很清楚。

| 产品 | 仓库位置 | 说明 |
|---|---|---|
| SDK | `sdk/` | Node.js 编程接口和扩展导出 |
| CLI | `apps/cli/` | 终端 UI、无头模式、shell 命令 |
| VS Code 扩展 | `apps/vscode/` | Marketplace 扩展 |
| 桌面应用 | `apps/examples/desktop-app/` | 原生 macOS / Windows 应用，Tauri 外壳、Bun sidecar、Next.js UI |
| JetBrains 插件 | 未开源 | JetBrains 宿主的客户端，连共享的 Agent 核心 |

**安装。**

```sh
npm install -g cline            # 稳定版
npm install -g cline@nightly    # 每夜构建
```

`cline` 包按平台选二进制，macOS、Linux、Windows 都有 `arm64` 和 `x64` 版本。安装时不需要 Node、Bun 或 Zig 运行时。

**认证。**

```sh
cline auth                                                            # 交互式登录
cline auth cline                                                      # OAuth 登录
cline auth --provider anthropic --apikey sk-... --modelid claude-sonnet-4-6
```

可以登录 Cline 账号，用 ChatGPT 订阅（provider 名 `openai-codex`），或带 Anthropic、OpenAI、Google Gemini、OpenRouter、AWS Bedrock、GCP Vertex、Cerebras、Groq 以及任何 OpenAI 兼容端点的 key。

**五种运行形态。**

| 形态 | 命令 | 行为 |
|---|---|---|
| 交互 TUI | `cline` 或 `cline -i` | 完整终端 UI，有 plan / act 切换、斜杠命令、文件提及、实时工具审批 |
| 单轮 | `cline "你的提示"` | 跑一轮就退出 |
| JSON | `cline --json "..."` | 输出 NDJSON 事件流 |
| Yolo | `cline --yolo "..."` | 跳过审批，本轮结束就退出 |
| Zen | `cline --zen "..."` | 把任务丢给后台 hub daemon，CLI 立刻退出 |

**常用参数。**

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `-P, --provider` | string | `cline` | provider id |
| `-m, --model` | string | `anthropic/claude-sonnet-4.6` | 模型 id |
| `-k, --key` | string | 无 | 本次运行的 API key，优先于环境变量 |
| `-p, --plan` | flag | act 模式 | 用 plan 模式跑 |
| `-s, --system` | string | 无 | 覆盖系统提示词 |
| `-i, --tui` | flag | 无 | 交互多轮模式 |
| `-t, --timeout` | number | 无 | 运行超时，秒 |
| `-c, --cwd` | path | 无 | 工具的工作目录 |
| `--acp` | flag | 无 | ACP 模式 |
| `--thinking` | 枚举 | 不给则关闭 | `none` / `low` / `medium` / `high` / `xhigh`。给了 flag 不带值时为 `medium` |
| `--compaction` | 枚举 | `agentic` | `agentic` / `basic` / `off` |
| `--retries` | number | `3` | 连续内部错误的最大重试次数，超过就停 |
| `--auto-approve` | boolean | 自动批准 | 设 `false` 则每次工具调用都要你审 |
| `-y, --yolo` | flag | 无 | 跳过审批，启用 `submit_and_exit`，默认禁用 spawn 和 team 工具 |
| `-z, --zen` | flag | 无 | 交给后台 hub 后立即退出 |
| `--data-dir` | path | `~/.cline/data` | 用隔离的本地状态，并自动启用沙箱模式 |
| `--team-name` | string | 无 | 指定团队状态的名称，跨会话延续 |

两条硬约束：`--json` 是非交互的，必须给 prompt 参数或管道输入；`--key` 优先于环境变量。

**审批。** CLI README 有一句和很多人印象相反的话：**工具调用默认自动批准**。要逐个审，加 `--auto-approve false`。终端里的提示是这样：

```text
Approve tool "<tool_name>" with input <preview>? [y/N]
```

输 `y` 或 `yes` 批准，其它任何输入或直接回车都是拒绝。stdin / stdout 不是 TTY 时，需要审批的调用会被直接拒绝。另有桌面审批模式，用环境变量接：`CLINE_TOOL_APPROVAL_MODE=desktop` 加 `CLINE_TOOL_APPROVAL_DIR=<path>`，CLI 写一个请求 JSON，等一个对应的决策 JSON。

**MCP。**

```sh
cline mcp                                                    # 交互式向导
cline mcp install fs -- npx -y @modelcontextprotocol/server-filesystem /tmp
cline mcp install ctx7 --transport http https://mcp.context7.com/mcp
cline mcp install events --transport sse https://example.com/sse
```

本地 server 把 `--` 之后的内容当命令和参数。远程 server 给名称、传输和 URL，向导保存前还会问鉴权信息。`cline mcp add` 是同一个命令的别名。因为它要打开向导，必须有 TTY。

**项目规则与扩展。** 规则写在 `.clinerules` 文件里，编码规范、架构约定、部署流程、测试要求都行。CLI、VS Code 扩展、JetBrains 插件会自动拾取。Skills 让模型在需要时加载特定规则。要加工具和生命周期钩子，走 SDK：

```typescript
import { Agent, createTool } from "@cline/sdk"

const deployTool = createTool({
  name: "deploy",
  description: "Deploy the current branch to staging.",
  inputSchema: { type: "object", properties: { env: { type: "string" } }, required: ["env"] },
  execute: async (input) => {
    // 这里写你的部署逻辑
  },
})

const agent = new Agent({ tools: [deployTool], /* ... */ })
```

SDK 安装是 `npm install @cline/sdk`。官方列的用途是日志、审计、策略执行、加领域能力。

**团队、定时、聊天连接器。**

```sh
# 多 Agent 团队，状态跨会话保留
cline --team-name auth-sprint "Plan and implement user authentication with tests"

# 定时任务
cline schedule create "Daily code review" \
  --cron "0 9 * * MON-FRI" \
  --prompt "Review PRs opened yesterday and summarize issues." \
  --workspace /path/to/repo \
  --timeout 3600 \
  --tags automation,review

cline schedule list
cline schedule trigger <schedule-id>
cline schedule history <schedule-id> --limit 20
cline schedule export <schedule-id> > daily-review.yaml
cline schedule import ./daily-review.yaml

# 聊天连接器，每个会话线程对应一个 Agent 会话
cline connect telegram -k $BOT_TOKEN
cline connect slack --bot-token $SLACK_TOKEN --signing-secret $SECRET --base-url $URL
cline connect slack --bot-token $SLACK_TOKEN --app-token $SLACK_APP_TOKEN
cline connect --stop
```

省略 `--provider` 和 `--model` 时，定时任务用上次配置的 provider 和模型。`--delivery-adapter`、`--delivery-bot`、`--delivery-thread` 可以把结果送回聊天工具。

**无头。**

```sh
cline --yolo "Run tests and fix any failures"
git diff origin/main | cline "Review these changes for issues"
cline --json "List all TODO comments" | jq -r 'select(.type == "agent_event" and .event.text) | .event.text'
```

**Zen 模式的边界。** 它适合「丢过去就走开」的长任务。要知道四件事：CLI 提交后不流式输出；没有人盯着，所以 zen 会话和 `--yolo` 语义相同，全自动批准，默认禁用 spawn 和 team 工具；菜单栏应用在跑才会弹系统通知，否则事后用 `cline history` 找会话；它和 `--data-dir`、`--tui` 都不兼容。

**排障命令。** `cline doctor` 检查本地健康状态和残留进程，`cline doctor fix` 清掉它们，`cline doctor log` 打开运行日志。日志默认在 `<CLINE_DATA_DIR>/logs/cline.log`，级别默认 `info`，用 `CLINE_LOG_LEVEL` 和 `CLINE_LOG_PATH` 改。`cline -v` 显示耗时、token 数和可得时的估算成本。

**踩坑。**

1. 症状：CLI 里工具没问你就执行了。原因：CLI 默认自动批准，这和 VS Code、JetBrains 里「每次编辑和命令都要审批」的体验相反。解法：`cline --auto-approve false "..."`。
2. 症状：CI 里开了审批，任务直接被拒。原因：非 TTY 下需要审批的调用会被拒绝。解法：事先配好自动批准范围，或用桌面审批模式做文件 IPC。
3. 症状：CI 里用 OAuth provider 启动失败。原因：`cline`、`openai-codex`、`oca` 这几个 OAuth provider 不会在正常启动时拉起浏览器，没有已存凭证的非交互运行会快速失败。解法：先 `cline auth <provider>`。
4. 症状：`--zen` 跑完不知道结果。解法：`cline history` 找到会话再看。
5. 症状：公司 TLS 中间人代理下连不上模型。原因：自签证书不在运行时信任列表里。解法：不用配。CLI 启动时自动采集系统证书库，写到 `~/.cline/cli-node-extra-ca-certs.pem`，再把运行时的 `NODE_EXTRA_CA_CERTS` 指过去。你自己设了 `NODE_EXTRA_CA_CERTS` 的话，是合并而不是替换。`CLINE_DEBUG=1` 能看到加载了多少 CA。
6. 症状：`cline mcp install` 报错或卡住。原因：它要开向导，需要 TTY。解法：在真终端里跑。

**取舍。** 你在 VS Code 或 JetBrains 里干活，想逐个 diff 审，它的核心一致性和 checkpoints 很值。要系统级的文件或网络隔离，先别指望它：CLI README 里的「sandbox mode」说的是本地状态的隔离（`--data-dir` 会自动启用），资料里没有文件系统或网络边界的说明，以官方文档为准。

### 4.6 Kilo Code：模型多、零加价，CLI 是 OpenCode 的 fork

**定位。** MIT，TypeScript。VS Code、JetBrains、CLI 三处都有，另有云端 Agent 和 PR 自动审查。README 的卖点是 500 多个模型、任务中途切换、按 provider 原价计费零加价、起步不需要 API key。FAQ 里写明：Kilo CLI 是 OpenCode 的 fork，为接入 Kilo 的平台做了增强。

读它的文档前先知道一件事：README 顶部声明 `main` 分支**不再接受新功能**，新功能的 PR 必须提到 `v2` 分支，当前发行的 bug 修复还可以进 `main`。你看到的文档对应哪个分支，要留意。

**安装。**

```bash
npm install -g @kilocode/cli
curl -fsSL https://kilo.ai/cli/install | bash
pnpm add -g @kilocode/cli
bun add -g @kilocode/cli
brew install Kilo-Org/tap/kilo
paru -S kilo-bin
```

VS Code 扩展装好后注册账号，就能用 500 多个模型，README 点名的有 GPT-6 Astra、Claude Fable 5.1、Gemini 3.8 Flash、Grok 4.6、DeepSeek V4.1 Flash，都是 provider 原价。JetBrains 插件在 Marketplace 里搜 Kilo Code。从 Releases 下二进制时对好文件名：

| 平台 | 文件 |
|---|---|
| Windows（多数 PC） | `kilo-windows-x64.zip` |
| macOS（Apple Silicon） | `kilo-darwin-arm64.zip` |
| macOS（Intel） | `kilo-darwin-x64.zip` |
| Linux x64 | `kilo-linux-x64.tar.gz` |
| Linux ARM | `kilo-linux-arm64.tar.gz` |

`x64-baseline` 是给没有 AVX 的老 CPU 的兼容构建，`musl` 是给 Alpine 或没有 glibc 的精简 Docker 镜像的静态链接构建。`kilo-vscode-*.vsix` 是 VS Code 扩展包，不是 CLI。

**四个内置 Agent。** Code 是默认，按自然语言实现和修改代码；Plan 先设计架构、写实现计划；Ask 回答代码问题，不碰文件；Debug 追踪问题。也可以自己建 Agent。

**自动批准。** 规则在 `~/.kilocode/config.json` 的 `autoApproval` 对象里，文档给出的默认值如下：

```json
{
  "autoApproval": {
    "enabled": true,
    "read": { "enabled": true, "outside": false },
    "write": { "enabled": true, "outside": false, "protected": false },
    "execute": { "enabled": true, "allowed": ["npm", "git", "pnpm"], "denied": ["rm -rf", "sudo"] },
    "browser": { "enabled": false },
    "mcp": { "enabled": true },
    "mode": { "enabled": true },
    "subtasks": { "enabled": true },
    "question": { "enabled": false, "timeout": 60 },
    "retry": { "enabled": true, "delay": 10 },
    "todo": { "enabled": true }
  }
}
```

| 字段 | 控制什么 | 子项 |
|---|---|---|
| `read` | 自动批准读文件 | `outside`：允许读工作区之外 |
| `write` | 自动批准写文件 | `outside`：允许写工作区之外；`protected`：允许写受保护文件，例如 `package.json` |
| `execute` | 自动批准执行命令 | `allowed`：允许的命令模式；`denied`：拒绝的命令模式，优先级更高 |
| `browser` | 自动批准浏览器操作 | 无 |
| `mcp` | 自动批准 MCP 工具 | 无 |
| `mode` | 自动批准切换模式 | 无 |
| `subtasks` | 自动批准创建子任务 | 无 |
| `question` | 自动批准追问 | `timeout`：秒 |
| `retry` | 自动批准 API 重试 | `delay`：秒 |
| `todo` | 自动批准更新待办列表 | 无 |

命令模式是分层匹配的。`"git"` 匹配所有 git 命令；`"git status"` 匹配所有 git status 命令，包括带参数的；`"git status --short"` 只匹配这一条。所以往 `denied` 列表里加一条 `"git push --force"`，就能在 `"git"` 被放行的前提下单独拦住强推。交互模式下批准命令时，可以选「Always run」的某一层，选中的模式会自动写进 `execute.allowed`，规则是这么一点点攒出来的。

**无头与自治模式。** README 的写法：

```bash
kilo run --auto "run tests and fix any failures"
```

`--auto` 自动批准权限请求，除非有规则明确拒绝该操作。README 的提醒是只在可信环境用。

CLI 文档页（页面标注的发布时间是 2026-01-24）写的是另一套形态：`kilocode --auto "..."`、`kilocode --auto --json "..."`、`kilocode --continue`、`kilocode --parallel "..."`。命令名和参数形态都与 README 对不上，**以你安装版本的帮助输出和官方最新文档为准**。下面按文档页的口径列出它的行为，因为这部分讲得细：

| 行为 | 说明 |
|---|---|
| 无交互 | 所有批准请求按配置自动处理，没被自动批准的操作不会执行 |
| 追问 | 自动回复一段话，让 AI 自行决策 |
| 自动退出 | 任务完成或超时后退出 |
| `--json` | 结构化输出到 stdout。必须配合 `--auto` 才能用 |
| `--timeout` | 秒 |
| 退出码 | `0` 成功，`124` 超时，`1` 初始化或执行出错 |

**并行模式。** 多个实例在同一目录并行工作，互不冲突，要求在一个有效的 git 仓库里。结束时改动落在单独的 git 分支上。

**检查点与任务历史。** Kilo 自动创建检查点，每个对应一个 git 提交哈希。`/checkpoint list` 列出，带相对时间，自动保存的标 `[auto-saved]`。`/tasks` 列出任务历史，每个任务显示描述、ID、时间、美元成本、token 用量。排序支持 `newest`、`oldest`、`most-expensive`、`most-tokens`，搜索时按 `most-relevant`；筛选支持 `current`、`all`、`favorites`。

**Skills 与自定义命令。**

| 类型 | 全局目录 | 项目目录 |
|---|---|---|
| Skills | `~/.kilocode/skills/` | `.kilocode/skills/`，或按模式分目录（`.kilocode/` 下的 `skills-code/`） |
| 自定义命令 | `~/.kilocode/commands/` | `.kilocode/commands/` |

Skill 是带 YAML frontmatter 的 `SKILL.md`，`name` 必须和目录名完全一致。自定义命令是 markdown 文件，frontmatter 有四个可选字段：`description`、`arguments`、`mode`（运行时自动切到这个模式）、`model`（自动切到这个模型）。正文里用 `$ARGUMENTS` 取全部参数，`$1`、`$2` 取位置参数。同名时项目级覆盖全局。

**环境变量覆盖。** `KILO_PROVIDER` 覆盖当前 provider；`kilocode` 这个 provider 用 `KILOCODE_<FIELD_NAME>`（例如 `KILOCODE_MODEL` 对应 `kilocodeModel`）；其它 provider 用 `KILO_<FIELD_NAME>`（例如 `KILO_API_KEY` 对应 `apiKey`）。

**踩坑。**

1. 症状：`/checkpoint restore` 之后未提交的代码没了。原因：它执行 git hard reset，并删掉检查点之后的对话消息，不能撤销。解法：恢复前先提交或备份。
2. 症状：CI 里 `--json` 不生效。原因：它依赖 `--auto`。解法：两个一起给。
3. 症状：任务停了，不知道是失败还是超时。解法：看退出码，`124` 是超时，`1` 是出错。
4. 症状：`--continue` 报错。原因：它不能和 `--auto` 同用，也不能带 prompt 参数；工作区没有历史任务时会报错退出。
5. 症状：照文档敲命令对不上。原因：README 和 CLI 文档页的命令名不一致，见上文。
6. 资料缺口：MCP 的配置文件位置、项目记忆文件名、沙箱开关，资料都没有。MCP 在 README 里只提到可以从 Marketplace 安装。这三项以官方文档为准。

**取舍。** 不想管 API key、想便宜地换模型试效果，它最省事。要长期依赖，先接受两个不确定：`main` 冻结新功能带来的文档漂移，以及 fork 自 OpenCode 之后的独立演进。

### 4.7 goose：Rust 内核，既能当应用也能当零件

**定位。** Apache-2.0，Rust，Linux 基金会 Agentic AI Foundation 的项目。一个仓库里有两层：**oi-kit** 是可复用的 Rust 组件，用来搭 Agent；**goose** 是用 oi-kit 搭好的完整 Agent，有桌面应用、CLI，也能当你自己应用的 Agent 后端。README 对 goose 的定义是通用 Agent，覆盖编程、研究、写作、自动化、数据分析。所以它不只为写代码而生。

**oi-kit 给了什么。**

| 能力 | 说明 |
|---|---|
| 控制Agent 怎么工作 | 把工具执行、审批、压缩和你自己的行为组合成操作 |
| 从保存的状态恢复 | 你提供存储，状态机根据持久化的对话决定下一步 |
| 在不同环境运行 | 核心运行时可用于原生应用、服务器、WebAssembly 宿主 |
| 进程内跑模型 | 直接加载支持的本地模型，不需要 Ollama 或独立的推理服务 |

边界要说清：Rust 暴露完整的 Agent 运行时；Python 和 Kotlin 绑定目前只覆盖模型 provider、流式输出和对话压缩。README 明写 **oi-kit 处于 alpha**，并且要用和你依赖版本匹配的文档。

**安装与模型。**

```bash
curl -fsSL https://github.com/aaif-goose/goose/releases/download/stable/download_cli.sh | bash
```

桌面应用支持 macOS、Linux、Windows。模型侧两条路：接 85 个以上的 provider，包括 Anthropic、OpenAI、Gemini、OpenRouter、Amazon Bedrock；或者把本地模型直接加载进 goose。Quickstart 列的起步方式有五种：用 API Key 快速配置、ChatGPT 订阅、一个模型路由服务、OpenRouter、手动配置其它 provider。

**当后端用。**

```bash
goose acp
```

你的应用把它当子进程启动，发 prompt，收流式响应、工具活动和权限请求。goose 负责 Agent、模型连接、工具和已保存的对话；你的应用负责界面和工作流。goose 的桌面应用和自己后端通信，用的也是这条路。

**扩展。** goose 接工具和数据靠 MCP。Quickstart 演示的 `Computer Controller` 扩展，开启后能做网页抓取、文件缓存和自动化。要给自己的团队发一个预置好 provider、扩展和品牌的版本，仓库里有 Custom Distributions 的说明。会话之间想让它带着一组提示，Quickstart 提到了 hints；不想让它全自动，可以设访问控制。

**踩坑。**

1. 症状：想直接拿 oi-kit 嵌进产品上生产。原因：它是 alpha，非 Rust 语言的绑定只覆盖一小部分。解法：走稳定的 `goose acp` 子进程方式；确实要用 oi-kit，只用 Rust 的完整运行时。
2. 症状：照文档写代码对不上。原因：版本不匹配。解法：README 的提醒是使用与依赖版本一致的文档。
3. 症状：以为它是专门的编程 Agent。原因：它的自我定位是通用 Agent。解法：只写代码的话，终端型选手的打磨更针对；要一个「会写代码、也会做别的」的后端，它合适。
4. 资料缺口：CLI 的具体命令、MCP 配置文件的位置、项目记忆文件名、沙箱开关，资料都没有，以官方文档为准。排障入口是官方的 Diagnostics & Reporting 和 Known Issues 两页。

**取舍。** 嵌入、Rust、本地模型进程内推理，三个关键词命中任何一个，看它。只要一个开箱即用的终端编程助手，它的文档门槛比别的选手高。

### 4.8 Crush：Bash 写配置的终端 TUI

**定位。** Charm 出品，Go 语言。主打多模型、会话中途换模型不丢上下文、每个项目多会话、用 LSP 补上下文。许可证字段是 `NOASSERTION`，以仓库 `LICENSE` 为准。

**安装。**

```bash
brew install charmbracelet/tap/crush      # Homebrew
npm install -g @charmland/crush           # npm，macOS / Linux / Windows
yay -S crush                              # Arch
nix run github:numtide/nix-ai-tools#crush # Nix
pkg install crush                         # FreeBSD
go install github.com/charmbracelet/crush@latest
```

Windows 另有 `winget install charmbracelet.crush` 和 Scoop。Debian / Ubuntu、Fedora / RHEL 有官方软件源。平台支持是这一批里最宽的：macOS、Linux、Windows（PowerShell 和 WSL）、Android、FreeBSD、OpenBSD、NetBSD。illumos 上也能装，只是没有系统原生通知，终端通知和响铃仍可用。Oracle Solaris 上要加标签：`go install -tags sqlite3_dotlk github.com/charmbracelet/crush@latest`。

**模型。** 最快的起步是在模型选择器里选一个 Hyper 模型。Hyper 是 Charm 自己的 provider，跑开放权重模型，为 Crush 做了优化，有订阅和预付两种方式，支持零数据留存，符合 GDPR。按 `ctrl+l` 打开模型选择器，也能换成别家并粘贴 API key。环境变量如下：

| 环境变量 | Provider | 环境变量 | Provider |
|---|---|---|---|
| `HYPER_API_KEY` | Charm Hyper | `OPENAI_API_KEY` | OpenAI |
| `ANTHROPIC_API_KEY` | Anthropic | `GEMINI_API_KEY` | Google Gemini |
| `VERCEL_API_KEY` | Vercel AI Gateway | `ZAI_API_KEY` | Z.ai |
| `MINIMAX_API_KEY` | MiniMax | `SYNTHETIC_API_KEY` | Synthetic |
| `HF_TOKEN` | Hugging Face Inference | `CEREBRAS_API_KEY` | Cerebras |
| `OPENROUTER_API_KEY` | OpenRouter | `IONET_API_KEY` | io.net |
| `ALIBABA_SINGAPORE_API_KEY` | Alibaba（新加坡） | `ALIBABA_US_API_KEY` | Alibaba（美国） |
| `GROQ_API_KEY` | Groq | `AVIAN_API_KEY` | Avian |
| `OPENCODE_API_KEY` | OpenCode Zen 与 Go | `VERTEXAI_PROJECT` | Google Cloud VertexAI（Gemini） |
| `VERTEXAI_LOCATION` | Google Cloud VertexAI（Gemini） | `AWS_ACCESS_KEY_ID` | Amazon Bedrock（Claude） |
| `AWS_SECRET_ACCESS_KEY` | Amazon Bedrock（Claude） | `AWS_REGION` | Amazon Bedrock（Claude） |
| `AWS_PROFILE` | Amazon Bedrock（自定义 profile） | `AWS_BEARER_TOKEN_BEDROCK` | Amazon Bedrock |
| `AZURE_OPENAI_API_ENDPOINT` | Azure OpenAI 模型 | `AZURE_OPENAI_API_KEY` | Azure OpenAI 模型（用 Entra ID 时可选） |
| `AZURE_OPENAI_API_VERSION` | Azure OpenAI 模型 | `MOONSHOT_API_KEY` | Moonshot |
| `XAI_API_KEY` | xAI | | |

几乎任何 provider 都能接，本地模型也行。默认的模型清单维护在 Charm 的 Catwalk 仓库，接受贡献。

**配置：crushrc。** Crush 不配也能用。要配，用的是 `crushrc`：一段 Bash，加上若干 Crush 内建命令。它自带 Bash 解释器，所以同一份配置在所有平台上行为一致，包括 Windows。README 说它还内置了一个配置自己的 skill，大多数时候直接告诉它你想怎么配就行。

```bash
# 接 Ollama
provider add ollama --type ollama --base-url "http://localhost:11434/v1"

# 在 Ollama 上注册一个模型
model add ollama/llama3.3 --name "Llama 3.3" --context-window 128000

# 自动批准部分工具
permissions allow view edit

# 按机器加载不同配置
if [[ $HOSTNAME == "babysquid" ]]; then
    source ~/my-stuff/babysquid.sh
fi

# 加一个 MCP server
mcp add github \
  --type http \
  --url "https://api.github.com/mcp/" \
  --header Authorization "Bearer $GH_PAT"
```

配置文件的查找顺序，数字小的优先：

| 优先级 | 类 Unix | Windows |
|---|---|---|
| 1 | `./.crushrc` | `.\.crushrc` |
| 2 | `./crushrc` | `.\crushrc` |
| 3 | `~/.config/crush/crushrc` | `%USERPROFILE%\.config\crush\crushrc` |

路径遵循 XDG 规范，`XDG_CONFIG_HOME` 不同则位置不同。可以用 `CRUSH_GLOBAL_CONFIG`、`CRUSH_GLOBAL_DATA`、`CRUSH_DATA_DIR` 覆盖位置，最后一个覆盖的是项目级的 `.crush` 目录。数据目录 `~/.local/share/crush` 和 `%LOCALAPPDATA%\crush` 里只有 JSON 状态，Crush 不会从那里执行 `crushrc`。

旧的 JSON 格式仍然支持，但已弃用，新配置项只加到 Bash 配置里。同一个目录两者都有时合并，`crushrc` 优先，并记一条警告。

**内建命令。** 七组：`provider`、`model`、`mcp`、`lsp`、`hook`、`permissions`、`option`。实体命令用 `add` 创建或更新，用 `remove` 或 `rm` 删除。布尔值接受 `true`、`false`、`1`、`0`、`yes`、`no`，不分大小写。

`mcp add <name>` 的参数：

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `--type` | string | `stdio` | `stdio` / `sse` / `http` |
| `--command` | string | 无 | stdio server 的可执行文件 |
| `--args` | string | 无 | 命令参数，可重复 |
| `--env` | key value | 无 | 环境变量，可重复 |
| `--url` | string | 无 | HTTP / SSE server 的地址 |
| `--header` | key value | 无 | HTTP 头，可重复。值为空字符串时这个头不发送 |
| `--timeout` | int | 无 | 启动超时，秒 |
| `--disabled` | boolean | 未写明 | 不删除地停用 |
| `--disabled-tools` | string | 无 | 拒绝某个工具，可重复 |
| `--enabled-tools` | string | 无 | 只允许列出的工具，可重复 |
| `--oauth` | boolean | 未写明 | 启用 OAuth 2.1 流程，仅 HTTP |
| `--oauth-client-id` 等 | string / int | 无 | 预注册的 OAuth 客户端 ID、密钥、固定回调端口 |

```bash
# 本地 Node.js server，带超时、禁用工具、环境变量
mcp add filesystem --command node --args /path/to/mcp-server.js \
  --timeout 10 --disabled-tools some-tool-name --env NODE_ENV production

# SSE
mcp add streaming-service --type sse --url "https://example.com/mcp/sse" \
  --timeout 10 --header API-Key "$API_KEY"
```

权限和钩子：

```bash
permissions allow view ls grep edit    # 这些工具不弹审批
permissions deny bash                  # 对 Agent 隐藏 bash，根本调不到

lsp add go --command "gopls" --env "GOTOOLCHAIN go1.24.5"
lsp add typescript --command "typescript-language-server" --args --stdio
lsp add nix --command "nil"

hook add PreToolUse --matcher "^bash$" \
  --command "./hooks/no-haskell.sh" --name no-haskell
```

`permissions allow` 跳过审批，`deny` 把工具从 Agent 眼前拿掉，两者不是一回事。钩子的 `--timeout` 默认 30 秒，`--matcher` 是对工具名做正则匹配。

`option` 管一般行为，挑和选型有关的：

| 键 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `auto-summarize` | boolean | 未写明 | 自动总结长对话 |
| `metrics` | boolean | 未写明 | 发送匿名使用指标 |
| `debug` | boolean | 未写明 | 调试日志 |
| `request-timeout` | int | 60 | LLM 请求多少秒后中止；流式响应只在这么久没有活动后才中止；0 表示一直等 |
| `max-background-jobs` | int | 50 | 同时允许的后台 shell 任务数，已结束的不计 |
| `initialize-as` | string | 以官方文档为准 | `crush init` 创建的上下文文件名 |
| `context-path` | 列表 | 无 | 追加项目上下文路径 |
| `global-context-path` | 列表 | 无 | 追加全局上下文路径 |
| `skill-path` | 列表 | 无 | 追加 skill 目录 |

布尔键的值可以省略，省略即 `true`。`.agents/skills`、`.crush/skills`、`.claude/skills`、`.cursor/skills` 这四个路径默认就会加载，不需要写 `skill-path`。

模型分 large 和 small 两个槽，`model large` 和 `model small` 分别设置或打印。`model add` 注册自定义模型时可以录价格，每百万 token 的输入、输出、缓存创建、缓存命中四项单价，对应 `--price-input`、`--price-output`、`--price-cache-create`、`--price-cache-hit`。还能按版本写配置，变量是 `$CRUSH_VERSION`。

**Channels（实验性）。** MCP server 除了暴露工具，还能反过来往会话里推事件，比如 CI 失败、webhook、聊天消息。协议上，server 在 `initialize` 结果里声明 `claude/channel` 能力，再发 `notifications/claude/channel` 事件。Crush 把每条事件作为一个 `<channel>` 元素注入当前会话：

```text
<channel source="webhook" severity="high" run_id="1234">
build failed on main: https://ci.example.com/run/1234
</channel>
```

它的安全模型值得学。把 server 写进 `mcp` 配置**不等于**启用推送，必须显式开启：单次启动用 `crush --channels server:webhook`，长期生效在 server 配置里写 `"channel_enabled": true`。`source` 属性永远取可信的 server 名；负载是不可信的外部输入，Crush 校验结构、限制体积、把 `meta` 的键限制在 `[A-Za-z0-9_]`、转义全部内容、丢掉格式错误的负载。投递在单机进程和共享的 `crush serve` 后端上都可用，后端保证每个事件恰好投递一次，没有客户端连着也会处理。

**踩坑。**

1. 症状：配置里的命令被意外执行。原因：`crushrc` 就是 Bash，在完整 shell 里运行；`crush.json` 里 API key、URL、MCP 和 LSP 的命令参数、HTTP 头这些字符串字段在加载时做 shell 展开，`$(...)` 会执行。两者都是可信代码。解法：别在没读过配置的目录里启动 Crush，别从网上随便 `source` 文件进配置。
2. 症状：GitHub 或 Slack 的 MCP OAuth 认证失败。原因：它们不支持动态客户端注册。解法：在 provider 那边注册一个 OAuth 应用，把 `oauth_client_id`、`oauth_client_secret`、`oauth_callback_port` 填进配置。省略 `oauth_client_id` 时 Crush 会尝试动态注册，Linear、Notion 这类支持 RFC 7591 的 server 能用。
3. 症状：某个 HTTP MCP server 一连上就断。原因：无会话的 server 不发 `Mcp-Session-Id`，并且拒绝 Crush 为「列表变更通知」开的 `subscriptions/listen` 流。解法：已知的无会话 server（GitHub MCP）会被自动识别；其它的显式标 `"sessionless": true`。代价是收不到实时的工具、提示、资源列表变更通知。
4. 症状：配好了 channel，会话里没动静。原因：没有显式开启。解法：`--channels` 或 `"channel_enabled": true`，然后在 Channels 面板确认 server 标了 `channel`。
5. 症状：在命令面板里关了背景色或鼠标，下次启动像是被改回去了。原因：这两个开关总是写全局配置；项目配置如果也设了 `transparent` 或 `mouse`，下次启动是项目配置生效。解法：把项目配置里的对应项删掉或改成一致的值。
6. 症状：在 Oracle Solaris 上本地数据库出问题。解法：安装时加 `-tags sqlite3_dotlk`，让本地数据库用 dot 文件锁。
7. 资料缺口：无头或非交互的命令形态、系统级沙箱，资料都没有，以官方文档为准。它的权限模型是审批加工具隐藏，不是文件系统隔离。

**取舍。** 你每天几个小时泡在终端里，在乎界面、想在一个会话里对比多个模型，它会让你很舒服。要把它放进公司产品或 CI 流水线，先解决许可证和无头文档这两个问号。

### 4.9 GitHub Copilot CLI：订阅内最顺手的 GitHub 原生终端 Agent

**定位。** 把 Copilot coding agent 的 harness 搬到终端，和 coding agent 共用同一套。仓库公开，主语言 Python，许可证字段是 `NOASSERTION`。前置条件两条：有效的 Copilot 订阅；Windows 上要 PowerShell 6 或更高。

**安装。**

```bash
curl -fsSL https://gh.io/copilot-install | bash      # macOS / Linux
wget -qO- https://gh.io/copilot-install | bash

brew install copilot-cli                            # Homebrew，macOS / Linux
brew install copilot-cli@prerelease

npm install -g @github/copilot                      # npm，三大平台
npm install -g @github/copilot@prerelease

winget install GitHub.Copilot                       # Windows
winget install GitHub.Copilot.Prerelease
```

安装脚本有三个控制项：

| 变量 | 默认值 | 作用 |
|---|---|---|
| `sudo bash` | 不用 sudo | 以 root 运行，装到 `/usr/local/bin` |
| `PREFIX` | root 是 `/usr/local`，非 root 是 `$HOME/.local` | 装到 `$PREFIX/bin/` |
| `VERSION` | 最新版 | 装指定版本，例如 `VERSION="v0.0.369" PREFIX="$HOME/custom"` |

**认证与模型。** 运行 `copilot`，没登录就用 `/login` 按提示走。也可以用细粒度 Personal Access Token，要勾上「Copilot Requests」权限，放进 `GH_TOKEN` 或 `GITHUB_TOKEN`，前者优先。默认模型是 Claude Sonnet 4.5，用 `/model` 换，README 点名的还有 Claude Sonnet 4 和 GPT-5。

组织或企业给的订阅有一个前提：组织 owner 或企业管理员没有在设置里禁用它。

**MCP。** GitHub MCP server 是内置的，不用配。加别的 server 有五条路：会话里 `/mcp add`、终端 `copilot mcp add`、直接改配置文件、项目级文件、从 registry 搜索安装。

```bash
copilot mcp add context7 -- npx -y @upstash/context7-mcp
copilot mcp add github --env GITHUB_PERSONAL_ACCESS_TOKEN=YOUR_GITHUB_PAT -- docker run -i --rm -e GITHUB_PERSONAL_ACCESS_TOKEN ghcr.io/github/github-mcp-server
copilot mcp add --transport http notion https://mcp.notion.com/mcp
copilot mcp add --transport http --header "Authorization: Bearer YOUR-TOKEN" stripe https://mcp.stripe.com
```

用户级配置在 `~/.copilot/mcp-config.json`：

```json
{
  "mcpServers": {
    "playwright": {
      "type": "local",
      "command": "npx",
      "args": ["@playwright/mcp@latest"],
      "env": {},
      "tools": ["*"]
    },
    "context7": {
      "type": "http",
      "url": "https://mcp.context7.com/mcp",
      "headers": { "CONTEXT7_API_KEY": "YOUR-API-KEY" },
      "tools": ["*"]
    }
  }
}
```

`copilot mcp add` 的参数：

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `SERVER-NAME` | string | 必填 | server 名 |
| `--` | 分隔符 | 无 | 之后是本地 server 的命令和参数 |
| `--transport` | string | `stdio` | `stdio` / `http` / `sse` |
| `--env` | key=value | 无 | 可重复 |
| `--header` | string | 无 | 远程 server 的 HTTP 头，可重复 |
| `--tools` | string | `*` | `*` 表示全部，或逗号分隔的工具名，`""` 表示一个都不要 |
| `--timeout` | number | 无 | 毫秒 |

项目级配置有两个位置：

| 路径 | 推荐用途 |
|---|---|
| `.mcp.json` | 本地或单个 checkout 的配置，通常放项目根。从工作目录到仓库根，沿途都会加载 |
| `.github/mcp.json` | 提交进仓库，给协作者共享 |

加载规则：同一个目录两者都有，`.mcp.json` 优先；server 同名，离工作目录近的优先；项目级整体优先于 `~/.copilot/mcp-config.json`。项目级文件可以像用户级那样包在 `mcpServers` 对象里，也可以把每个 server 直接写成顶层键。

管理命令，会话内和终端各一套：`/mcp` 看面板，`/mcp list` 出纯文本，`/mcp show`、`/mcp edit`、`/mcp delete`、`/mcp disable`、`/mcp enable`；终端是 `copilot mcp get`、`remove`、`disable`、`enable`，列表加 `--json` 出 JSON。`/mcp search` 可以从 GitHub MCP Registry 里搜并安装，是实验性功能，要 `--experimental` 启动或会话里 `/experimental on`。

**LSP。** Copilot CLI 不捆绑语言服务器，要自己装，例如 `npm install -g typescript-language-server`。配置放两处：用户级 `~/.copilot/lsp-config.json`，仓库级 `.github/lsp.json`。

```json
{
  "lspServers": {
    "typescript": {
      "command": "typescript-language-server",
      "args": ["--stdio"],
      "fileExtensions": {
        ".ts": "typescript",
        ".tsx": "typescript"
      }
    }
  }
}
```

会话里用 `/lsp` 看状态。

**无头与容器。** prompt 模式是 `copilot -p`。另有容器镜像 `ghcr.io/github/copilot-cli`，支持 `linux/amd64` 和 `linux/arm64`。它是给 Copilot SDK 客户端连的无头服务，**不是**用来做交互终端的。

```bash
export COPILOT_CONNECTION_TOKEN="$(openssl rand -hex 32)"
docker run --rm \
  -p 127.0.0.1:4321:4321 \
  -e COPILOT_CONNECTION_TOKEN \
  ghcr.io/github/copilot-cli:latest
```

客户端用 `COPILOT_CONNECTION_TOKEN` 连接；会话另用一个 GitHub token 访问 Copilot。本地试跑可以设 `COPILOT_CONNECTION_TOKEN_GENERATE=true`，启动时打印生成的 token；Kubernetes 上从 Secret 注入。想全局用一个默认身份，设 `COPILOT_GITHUB_TOKEN`；否则由后端在创建或恢复 SDK 会话时传每个用户自己的 token。

**实验性功能。** `copilot --experimental` 或会话里 `/experimental` 可以打开，状态会写进配置，之后不用再加 flag。目前列出的有 **Autopilot 模式**，按 `Shift+Tab` 切换，鼓励 Agent 一直工作到任务完成。

**踩坑。**

1. 症状：组织里有 Copilot，CLI 却用不了。原因：管理员在组织或企业设置里禁用了。解法：找管理员看策略。
2. 症状：项目里的 MCP server 没加载。原因：项目级配置只在确认目录信任后加载，未信任的目录里被静默跳过。解法：首次启动时确认信任。prompt 模式弹不出信任提示，未信任目录默认跳过，要强制加载，把环境变量 `GITHUB_COPILOT_PROMPT_MODE_WORKSPACE_MCP` 设为 `true`。
3. 症状：把 VS Code 的 `.vscode/mcp.json` 拷过来不生效。原因：CLI 不读这个文件，它用的顶层键是 `servers`。解法：按上面的格式迁到 `.mcp.json` 或 `.github/mcp.json`。
4. 症状：MCP server 里拿不到环境变量。原因：只有 `PATH` 自动继承，其余都要显式配置。解法：`--env` 或 `env` 字段里写全。
5. 症状：配额掉得比预期快。原因：每提交一个 prompt，月度 premium request 配额减一。解法：把多个小问题合并成一次 prompt，重活放到订阅额度外的时间或换别的工具。
6. 症状：某天启动后实验性功能一直开着。原因：设置被持久化了。解法：会话里用 `/experimental` 关掉。
7. 症状：LSP 没生效。原因：没装语言服务器，或配置文件路径不对。解法：装好，写进两个路径之一，`/lsp` 检查。

**取舍。** 已经付订阅、工作围绕 GitHub 的 issue 和 PR，它的集成最顺，GitHub MCP server 也是现成的。要自带模型、要内嵌、要清晰的商用许可，它不是为这个来的。

### 4.10 Roo Code 与三家参照行

**Roo Code**：曾经是 VS Code 里带 Code、Architect、Ask、Debug 和自定义模式的编辑器 Agent，Apache-2.0，24,236 Star。现在仓库已归档，扩展已关停。这一篇写它只为一句：新项目别选。

**OpenCode、Codex CLI、Claude Code**：三家参照行的许可证和 Star 见 1.2。OpenCode 当天的 README 有一条提醒：安装前先卸掉 0.1.x 之前的旧版本；它的可见内置 Agent 按照 V2 文档有四个：`build`（默认，工具和工作区外的访问默认放行，读 `.env` 这类敏感文件会先询问）、`plan`（只做探索和规划，默认拒绝改文件，只放行 `~/.opencode/plan` 下的文件，shell 命令仍按权限规则走）、`explore`（只读搜索）和跑研究、多步任务的 `general` 子 Agent，用 `Shift+Tab` 循环切换（Agents、Permissions、TUI 页）。这三家各自怎么用，看它们的目录，这里不重复。

## 5. 横向专题：三张对照表

### 5.1 MCP 配置：结构一样，方言不同

九家在表的选手（不含 Roo Code）里，七家的资料明确写了支持 MCP；OpenHands 和 Aider 以官方文档为准。七家里有五家给了可对照的配置细节，见下表。

| 对照项 | Gemini CLI | Qwen Code | Crush | Cline | Copilot CLI |
|---|---|---|---|---|---|
| 配置位置 | `~/.gemini/settings.json`，或 `.gemini/settings.json` | `~/.qwen/settings.json`（默认），或 `.qwen/settings.json` | crushrc：`./.crushrc`、`./crushrc`、`~/.config/crush/crushrc` | `cline mcp` 向导 | `~/.copilot/mcp-config.json`、`.mcp.json`、`.github/mcp.json` |
| 命令行 | `gemini mcp add` | `qwen mcp add` | `mcp add`，写在 crushrc 里 | `cline mcp install` | `copilot mcp add`，或会话里 `/mcp add` |
| 命令行默认作用域 | `project` | `user` | 项目级文件优先 | 走向导，需要 TTY | 用户级 |
| 本地 server | `command` 加 `args`，可带 `cwd`、`env` | 同左 | `--command` 加 `--args` | `--` 之后是命令和参数 | `type` 取 `local`，加 `command`、`args` |
| 远程 server | `httpUrl`（流式 HTTP）或 `url`（SSE），加 `headers` | 同左 | `--type http` 或 `sse`，加 `--url`、`--header` | `--transport http` 或 `sse`，加 URL | `type` 取 `http` 或 `sse`，加 `url`、`headers` |
| 工具过滤 | `includeTools`、`excludeTools` | 同左 | `--enabled-tools`、`--disabled-tools` | 以官方文档为准 | `tools` 数组，`["*"]` 是全部 |
| 免确认 | `trust`，绕过该 server 全部确认 | `trust`，仅受信任工作区生效 | `permissions allow` | `--yolo`，全局 | 默认每步预览 |
| 超时 | `timeout` 默认 600000 ms | `timeout` 默认 600000 ms；另有 `discoveryTimeoutMs` | `--timeout`，秒 | 以官方文档为准 | `--timeout`，ms |
| 生效时机 | 启动时发现，后台出错默认静默 | 后台渐进发现；已在运行的实例要重启 | 启动时执行 crushrc | 以官方文档为准 | 加完立即生效，不用重启 CLI |

Kilo Code 的资料只说 MCP server 可以从 Marketplace 安装；goose 的扩展机制本身就是 MCP，具体配置以官方文档为准。

从表里能读出三个迁移规则：

1. **本地 server 的类型名最容易写错。** 五家里四家用 `command` 表达本地进程，只有 Copilot CLI 用 `type` 字段，值写 `local`。
2. **默认作用域决定配置落到哪。** 同样一条 `mcp add`，Gemini CLI 写进项目，Qwen Code 写进用户目录。团队共享配置时，这个差别决定你提不提交文件。
3. **免确认的粒度不一样。** Gemini CLI 的 `trust` 按 server 免确认；Qwen Code 多一道工作区信任；Crush 按工具名放行；Cline 的 `--yolo` 是全局的。把一家的习惯带到另一家，范围可能大很多。

MCP 协议本身的来龙去脉见 `../agent开发/06-MCP协议原理.md`。

### 5.2 沙箱与审批：先分清是哪一层

| 项目 | 隔离在哪一层 | 开关 | 默认 |
|---|---|---|---|
| Gemini CLI | 工具级沙箱；整进程沙箱（Seatbelt、Docker、Podman、Windows Native、runsc、LXC） | `-s`、`GEMINI_SANDBOX`、`tools.sandbox`、`security.toolSandboxing` | 不开 |
| Qwen Code | 工具执行沙箱（bwrap、Landlock，Linux）；整 CLI 沙箱（Seatbelt、Docker、Podman） | `tools.executionSandbox`；`-s`、`QWEN_SANDBOX`、`tools.sandbox` | 不开 |
| OpenHands | 容器或 VM | 选哪种安装方式；`OH_CONVERSATION_RUNTIME=docker` | npm 装法没有沙箱，Agent 全盘访问 |
| Cline | 审批；checkpoints；沙箱模式 | `--auto-approve`、`--yolo`、`CLINE_SANDBOX`、`--data-dir` | CLI 里工具默认自动批准 |
| Kilo Code | 审批规则；git 检查点；并行时的分支 | `autoApproval`、`--auto`、`Ctrl+Y`、`--parallel` | `autoApproval` 总开关默认 `"enabled": true`，命令执行默认放行 `npm`、`git`、`pnpm` |
| Crush | 审批；工具隐藏 | `permissions allow`、`deny`，`--disabled-tools` | 不在允许列表里的工具会弹审批 |
| Copilot CLI | 审批；目录信任 | 默认每步预览；Autopilot 实验性 | 预览后批准 |
| goose | 审批可编排 | 以官方文档为准 | 以官方文档为准 |
| Aider | 资料未涉及 | 无 | 靠 git 提交回滚 |

三层怎么理解：

- **审批层**只解决「你知不知道」。Cline、Kilo Code、Crush、Copilot CLI 的主战场在这一层，差别在规则的粒度和默认值。
- **工具执行层**在每次跑命令时套一个边界，CLI 本体留在宿主。Qwen Code 的 Linux 工具执行沙箱、Gemini CLI 的工具级沙箱属于这一层，好处是界面和配置加载不受影响。
- **进程与机器层**把整个 Agent 或它的运行环境关起来。Gemini CLI 和 Qwen Code 的容器沙箱、OpenHands 的 Docker 和 VM 属于这一层，隔离最厚，代价是依赖要带进去。

和 Claude Code、Codex CLI 的沙箱对照，分别看 `../claude-code/15-沙箱.md` 和 `../codex/08-沙箱审批与安全.md`。通用的 Agent 安全框架见 `../agent开发/07-Agent安全.md`。

### 5.3 无头模式：脚本里要的是结构化输出

| 项目 | 命令 | 结构化输出 | 免审批 |
|---|---|---|---|
| Gemini CLI | `gemini -p "..."` | `--output-format json` 或 `stream-json` | 以官方文档为准 |
| Qwen Code | `qwen -p "..."` | stream-json；非交互模式会等 MCP 发现完成 | 示例 `qwen -y -p "..."` |
| Cline | `cline "..."` | `--json`，NDJSON | 默认自动批准；`--yolo`；`--zen` |
| Kilo Code | `kilo run --auto "..."` | `--json`，要配合 `--auto` | `--auto` |
| Copilot CLI | `copilot -p` | 以官方文档为准 | Autopilot，实验性 |
| OpenHands | Agent Server 的 REST API，或 Automation | 事件流由 SDK 负责 | 以官方文档为准 |
| goose | `goose acp` | ACP 的流式消息 | 以官方文档为准 |
| Crush | 以官方文档为准 | 以官方文档为准 | `permissions allow` |
| Aider | 以官方文档为准 | 以官方文档为准 | 无 |

三个判断：

- 放进 CI 之前，先确认「无人值守时谁批准」。Kilo Code 的规则是没被自动批准的操作不会执行；Cline 是非 TTY 下需要审批的调用会被拒；Gemini CLI 的远程 MCP OAuth 没有浏览器根本走不通。
- 退出码是 CI 判断成败的唯一依据。Kilo Code 把 `0`、`124`、`1` 分给成功、超时、出错；Qwen Code 的配置错误是 `52`；OpenHands 的容器在 Agent Server 失去响应时以 `1` 退出。
- 无头模式下行为可能变。Qwen Code 的 Linux 工具执行沙箱支持普通无头 CLI，却明确拒绝 ACP、`qwen serve` 和 web 终端。

## 6. 场景选型表

| 场景 | 首选 | 次选 | 别选，或注意 |
|---|---|---|---|
| 企业已买 Gemini Code Assist，负载在 Google Cloud | Gemini CLI | 无 | 个人免费用户不适用 |
| 中文团队，要 IM 机器人、桌面端、接本地模型 | Qwen Code | goose | Qwen 的 daemon 默认无认证，共享机器上必须加 `--require-auth` |
| 要一队 Agent 常驻服务器，定时或事件触发 | OpenHands | Cline 的 `schedule` 加 `--zen` | 不要用 npm 方式裸装 OpenHands 后直接对公网开 |
| 精确小步改，每个 commit 可审，预算敏感 | Aider | OpenCode 的 `plan` 加 `build` | 半年没推送，新模型支持先查文档 |
| 主要在 VS Code 或 JetBrains 里干活 | Cline | Kilo Code | 只用 CLI 时记得 `--auto-approve false` |
| 不想申请 API key，想低成本换模型对比 | Kilo Code | Copilot CLI（有订阅的话） | Kilo 的 `main` 不收新功能 |
| 把 Agent 嵌进自己的产品 | goose | Crush（Go，`crush serve` 后端） | oi-kit 是 alpha；Crush 许可证先读 `LICENSE` |
| 重度终端用户，在乎 TUI 和会话内换模型 | Crush | Gemini CLI | Crush 的无头形态以官方文档为准 |
| 已付 Copilot 订阅，围绕 issue 和 PR 工作 | Copilot CLI | 无 | 许可证 `NOASSERTION`；每条 prompt 扣一个 premium request |
| 要最厚的隔离，跑不完全可信的代码 | Gemini CLI 的 `runsc` 或 LXC | OpenHands 的 Docker 或 VM | 沙箱降低风险，不消除风险 |
| 公司 TLS 中间人代理环境 | Cline | 以各官方文档为准 | Cline 自动信任系统证书库 |
| 在编辑器里用带多模式的 Agent | Cline 或 Kilo Code | 无 | 别选 Roo Code，已关停 |

## 7. 迁移成本

| 资产 | 带得走吗 | 说明 |
|---|---|---|
| 记忆和规则文件的内容 | 带得走 | 约定本身是自然语言，换个文件名即可 |
| 记忆文件的文件名 | 要换 | `GEMINI.md`、`QWEN.md` 和 `AGENTS.md`、`.clinerules`；Crush 的上下文文件名由 `initialize-as` 决定；其余以官方文档为准 |
| MCP server 列表 | 基本带得走 | 结构相通，字段名是方言，照 5.1 逐项对。最易错的三处：类型名 `local` 对 `command`、过滤字段 `tools` 对 `includeTools`、默认作用域 |
| 自定义命令和 skills | 看格式 | Crush 默认加载 `.agents/skills`、`.crush/skills`、`.claude/skills`、`.cursor/skills`；Kilo Code 读 `~/.kilocode/skills/`、`.kilocode/skills/`、`~/.kilocode/commands/`、`.kilocode/commands/`，命令是带 frontmatter 的 markdown |
| 权限规则 | 要重写 | 每家的模型不同：`trust`、`autoApproval`、`permissions allow`、`--auto-approve` |
| 沙箱配置 | 要重写 | Gemini CLI 和 Qwen Code 同源，但开关的优先级顺序相反，profile 名单也不完全一样 |
| 会话历史 | 基本带不走 | 各自存在本地：`openhands-state` 卷、`~/.cline/data`、Qwen 的会话存储 |
| 订阅和额度 | 看工具 | Copilot CLI 必须有订阅；Gemini CLI 需要 Code Assist 许可证或 API key；Kilo Code 无 key 起步；Qwen Code 订阅或自带 key 二选一 |
| 自动化和定时任务 | 要重做 | Cline 的 `schedule export` 能导出 YAML 再 `import`；跨工具对照见 `../loop工程/05-跨工具调度对照.md` |

迁移的顺序，我的建议是先迁 MCP，再迁规则文件，最后重写权限和沙箱。前两步可以对着旧配置抄，第三步必须重新想边界，因为每家的默认值差别太大。

## 8. 作者观点

这个系列和我的书，主线是 Claude Code 加 OpenCode。所以这一篇我是站在「什么情况下我会在主力之外再引入一个开源工具」的角度看的，五点判断：

1. **开源这一侧，值得认真练熟的是两个极端。** 一端是 Qwen Code：入口多、协议多、本地模型友好，适合做「什么都能接」的通用底座。另一端是 OpenHands：Agent 常驻服务器、按计划和事件干活，解决的是另一个岗位的问题。中间的终端型和主力能力高度重叠，除非有明确理由，许可证、沙箱、某种模型协议，否则换过去的收益小于迁移成本。
2. **沙箱看层，不看有没有。** 审批是界面，隔离才是边界。Gemini CLI 把工具级、进程级、机器级三层的取舍写清楚了，Qwen Code 把工具执行沙箱「支持什么、拒绝什么」列得很诚实。这两份文档值得任何做 Agent 的人读，不管最后用不用它们。
3. **`NOASSERTION` 不是不能用，是不能不看就用。** Crush 和 Copilot CLI 都是好工具。个人用，许可证字段不影响你；要进公司的产品，花十分钟读 `LICENSE`。
4. **活跃度比 Star 重要。** Roo Code 两万四千 Star，照样关停；Aider 五万 Star，半年没有推送。快照里的「活跃」只是状态列，最近推送日期才是信号。
5. **别指望一个工具解决所有场景。** 终端主力、服务端常驻、IDE 内审查，是三个不同的岗位。多数人一个终端主力就够；多出来的两个，等真有了「Agent 要在我下班后继续跑」或「我要逐个 diff 审」的需求再加。

一句话收束：**先定运行形态，再定许可证，最后才比功能。功能每个季度都在变，前两个决定了出事那天你伤得到什么、换工具那天你带得走什么。**

## 参考来源

- GitHub 官方 REST API 的仓库数据（`repos` 端点）快照，2026-11-24：<https://docs.github.com/en/rest/repos/repos>
- Gemini CLI 官方 README（`main/README.md`），2026-11-24：<https://github.com/google-gemini/gemini-cli>
- Gemini CLI 官方文档，Sandboxing：<https://geminicli.com/docs/cli/sandbox>
- Gemini CLI 官方文档，MCP servers：<https://geminicli.com/docs/tools/mcp-server>
- Qwen Code 官方 README（`main/README.md`），2026-11-24：<https://github.com/QwenLM/qwen-code>
- Qwen Code 官方文档，MCP：<https://qwenlm.github.io/qwen-code-docs/en/users/features/mcp/>
- Qwen Code 官方文档，Sandbox：<https://qwenlm.github.io/qwen-code-docs/en/users/features/sandbox/>
- OpenHands 官方 README（`main/README.md` 与 `master/README.md`，内容一致），2026-11-24：<https://github.com/OpenHands/OpenHands>
- Aider 官方 README（`main/README.md`），2026-11-24：<https://github.com/Aider-AI/aider>
- Aider 官方文档，Configuration：<https://aider.chat/docs/config.html>
- Cline 官方 README（`main/README.md`）与 CLI README（`apps/cli/README.md`），2026-11-24：<https://github.com/cline/cline>
- Kilo Code 官方 README（`main/README.md`），2026-11-24：<https://github.com/Kilo-Org/kilocode>
- Kilo Code 官方文档，CLI（页面标注发布时间 2026-01-24）：<https://kilo.ai/docs/cli>
- goose 官方 README（`main/README.md`），2026-11-24：<https://github.com/aaif-goose/goose>
- goose 官方文档，Quickstart：<https://goose-docs.ai/docs/quickstart>
- Crush 官方 README（`main/README.md`）与配置文档（`docs/config/README.md`），2026-11-24：<https://github.com/charmbracelet/crush>
- GitHub Copilot CLI 官方 README（`main/README.md`），2026-11-24：<https://github.com/github/copilot-cli>
- GitHub 官方文档，Adding MCP servers for GitHub Copilot CLI：<https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers>
- Roo Code 官方 README，2026-11-24：<https://github.com/RooCodeInc/Roo-Code>
- OpenCode 官方 README（`master/README.md`），2026-11-24：<https://github.com/anomalyco/opencode>

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
