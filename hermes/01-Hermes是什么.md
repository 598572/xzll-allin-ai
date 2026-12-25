# Hermes 是什么：一个会自我进化的 AI Agent

> 🔍 **核实声明**：
> - **2026-08-27 首核**：本文定位与特性对照 Hermes Agent 官方仓库 `github.com/NousResearch/hermes-agent`（README）、官方文档站 `hermes-agent.nousresearch.com/docs/` 的快速上手、Providers、CLI 与 Slash 命令参考页逐条核实（WebFetch）；Star 数为当日 GitHub 页面实测快照。
> - **2026-11-24 复核**：对照官方文档站的 Quickstart、Platform Support、Providers、Nous Portal、Features Overview、Configuration、Configuring Models、CLI Commands、Slash Commands、Profiles、Sessions 页重核，纠正 6 处漂移（见「本轮纠正了什么」）。Star 数不再写具体值；README 标语、技能审批流、自我进化研究仓这三条本轮官方缓存没有覆盖到，保留旧稿并单独标注，以官方为准。
> - 作者使用视角补充自博客《小孩儿才做选择！Hermes 和 OpenClaw 我都要！》（蝎子莱莱爱打怪，2026-04-30），这类段落是个人使用记录，不代表官方口径。

---

## 先对号入座：你是不是也烦这几件事

- **记性差**：今天教会 AI 的东西，明天新开会话它全忘了，你还得重新解释一遍。
- **越用越笨**：同一类活干了三次，每次都从头来，它一点不长进。
- **换平台就断片**：在网页聊的事，换到 Telegram 接着聊，它像换了个人。

如果你中了一条以上，Hermes 就是冲着你来的——它把「记性」和「进步」做成了内置能力。

## 一句话定位

**Hermes Agent** 是 [Nous Research](https://nousresearch.com/) 开源的 AI Agent。上一轮核实 README 时，官方给自己的定位是自我改进型（self-improving）；这一轮官方文档的 Features Overview 把它概括成「远不止聊天」的一组能力：持久记忆、文件感知的上下文、浏览器自动化、语音对话。落到你能感知的卖点上就一句：**用得越久越顺手**——它在干活时沉淀可复用技能，把记忆写进磁盘跨会话保留，下次开场再注回系统提示词。

官方 README 标语（2026-08-27 核实，本轮缓存未覆盖）：*“The agent that grows with you.”*（与你一起成长的 Agent）

- **GitHub**：`github.com/NousResearch/hermes-agent`（MIT License；Star / Fork 每天都在变，本文不写具体值，以仓库页面为准）
- **官方文档**：`hermes-agent.nousresearch.com/docs/`
- **技能标准**：`agentskills.io` —— 开放技能标准，官方 Features Overview 明确 Hermes 的 Skills 兼容它（OpenClaw 自家的市场是 ClawHub，见 [`03-OpenClaw.md`](./03-OpenClaw.md)）
- **平台分级**：macOS（Apple Silicon）、原生 Windows 10 / 11、Linux / WSL2、Docker 是 Tier 1；Nix 与 Android / Termux 是 Tier 2；PyPI、Homebrew、AUR、Intel Mac 桌面版明确不支持（细节见 [`02-安装与配置.md`](./02-安装与配置.md)）

## 本轮纠正了什么

官方文档近三个月改动不小，旧稿里有 6 处和现在的官方页对不上。先列出来，免得你拿旧印象去对：

| # | 旧稿说法（2026-08-27） | 2026-11-24 复核结果 |
|---|---|---|
| 1 | 237K+ Star / 47.9K Fork | 本轮资料里没有 Star 数据，全文不再写具体值 |
| 2 | 「通过 Honcho 辩证式建模」是内置能力 | 漂移。内置记忆是 `~/.hermes/memories/` 下的 `MEMORY.md` + `USER.md`；Honcho 是插件目录里的外部记忆 Provider 之一，要用 `hermes memory` 配置、`memory.provider` 选定 |
| 3 | 执行后端七选一，含 Vercel Sandbox | 内置后端与旧文一致（本地默认 / Docker / SSH / Modal / Daytona / Vercel Sandbox）；差别在 Singularity——官方现为容器插件而非内置项。详见 [08 篇](./08-执行后端.md) |
| 4 | 「Daytona / Modal 无服务器休眠，闲置近零成本」 | 官方页只说 Modal 提供无服务器终端沙箱（Tool Gateway 的可选加购项），成本那句没有依据，删掉 |
| 5 | Provider 页「约 50 家」 | 逐行数了一遍：Providers 页表格 43 行（同一厂商按区域或登录方式拆行，比如 Kimi 国际 / 国内、MiniMax 国际 / 国内 / OAuth） |
| 6 | 「30 余个消息平台」「内置 60+ 工具」 | 数量没有依据，不再写数字。本轮官方文档点名的消息平台有 17 个，清单见下文 |

## 它和「普通 AI 助手」的区别

传统 AI 助手每次对话都从零开始。Hermes 的差别不在模型，而在**每次开场往系统提示词里塞了什么**：

| 维度 | 传统 AI 助手 | Hermes Agent |
|---|---|---|
| 起点 | 每次对话从零 | 开场自动注入 `SOUL.md`、项目上下文文件、记忆和预载的技能（全局开关 `--ignore-rules` 的作用就是跳过这件事，反证了默认行为） |
| 学习 | 不学习 | 技能由 Agent 在干活时经 `skill_manage` 工具创建；记忆自动写入 |
| 用户理解 | 无 | 内置 `USER.md`；要更强的跨会话用户建模，接外部记忆 Provider |
| 上下文 | 全量重发或直接截断 | 只发当前会话窗口；长了先 `/compress`（把记忆落盘再摘要） |
| 模型 | 厂商锁定 | Providers 页 43 行任选，`hermes model` 随时换 |
| 部署 | 多为云端 SaaS | 本地进程起步；终端执行可以切到 Docker、SSH 等后端 |

**一句话总结**：普通 AI 助手是「用过即忘」，Hermes 是「越用越懂你」——差别全在上面这张表里，没有魔法。

## 核心特性一览

按官方 Features Overview 的分类整理，每一行都对应官方页的一个条目：

| 分类 | 特性 | 说明 |
|---|---|---|
| 核心 | 工具与工具集 | 工具按用途分成 toolset，可按平台启停；最精简的 Blank Slate 只留 File Operations 和 Terminal 两个 |
| 核心 | 技能系统 | 按需加载的知识文档，走渐进式披露省 token；兼容 `agentskills.io` 开放标准 |
| 核心 | 持久记忆 | 有上限、经过整理的记忆，跨会话记住你的偏好、项目、环境和它学到的东西；落在 `MEMORY.md` 和 `USER.md` |
| 核心 | 上下文文件 | 自动发现并加载 `.hermes.md`、`AGENTS.md`、`CLAUDE.md`、`SOUL.md`、`.cursorrules` |
| 核心 | 上下文引用 | 消息里用 `@` 引用文件、目录、git diff、URL，Hermes 展开后附在消息里 |
| 核心 | 检查点 | 改文件前自动给工作目录拍快照，出问题 `/rollback` 回滚 |
| 自动化 | 定时任务（Cron） | 自然语言或 cron 表达式；任务可挂技能、投递到任意平台、暂停 / 恢复 / 编辑 |
| 自动化 | 子代理委派 | `delegate_task` 派生出上下文隔离、工具集受限、带独立终端会话的子代理；默认并发 3 个，可调 |
| 自动化 | 代码执行 | `execute_code` 让 Agent 写 Python 脚本直接调 Hermes 工具，把多步流程压进一次 LLM 回合 |
| 自动化 | 事件钩子 | 网关钩子做日志、告警、webhook；插件钩子做工具拦截、指标、护栏 |
| 自动化 | 批处理 | 成百上千条 prompt 并行跑，产出结构化的 ShareGPT 格式轨迹 |
| 媒体与网页 | 语音模式 | CLI 与消息平台的完整语音交互，Discord 语音频道可以实时对话 |
| 媒体与网页 | 唤醒词 | CLI、TUI、桌面端的端上热词监听，喊「Hey Hermes」直接开会话 |
| 媒体与网页 | 浏览器自动化 | 多种后端：Browserbase 云、Browser Use 云、本地 Chrome / Brave / Chromium / Edge（走 CDP）或本地 Chromium |
| 媒体与网页 | 视觉与贴图 | 剪贴板贴图，任何支持视觉的模型都能分析 |
| 媒体与网页 | 图像生成 | 走 FAL.ai，`hermes tools` 里选模型 |
| 媒体与网页 | 语音合成与转写 | 全平台 TTS 和语音消息转写；十个原生 Provider（Edge TTS 免费、ElevenLabs、OpenAI TTS、MiniMax 等），还能接本地 TTS 命令 |
| 集成 | MCP | stdio 或 HTTP 传输接任意 MCP Server，带按 Server 的工具过滤和 sampling |
| 集成 | 模型路由与回退 | 按成本 / 速度 / 质量排序、白名单、黑名单；主模型出错自动切备用 Provider |
| 集成 | 凭据池 | 同一 Provider 多个 Key 轮转，限流或出错自动换 |
| 集成 | 提示词缓存 | Claude 在原生 Anthropic、OpenRouter、Nous Portal 上的跨会话 1 小时前缀缓存，默认开、不用配 |
| 集成 | 记忆 Provider | 外接 RetainDB、ByteRover，以及插件目录里的 Honcho、Hindsight、Supermemory、Mem0、OpenViking、Holographic |
| 集成 | API Server | 把 Hermes 暴露成 OpenAI 兼容的 HTTP 端点，Open WebUI、LobeChat、LibreChat 都能接 |
| 集成 | IDE 集成（ACP） | 在 VS Code、Zed、JetBrains 里用，聊天、工具活动、diff、终端命令都在编辑器里渲染 |
| 定制 | 人格与 `SOUL.md` | `SOUL.md` 是身份主文件，系统提示词第一项；`/personality` 预设可按会话换 |
| 定制 | 皮肤与主题 | 横幅配色、spinner、回复框标签、品牌文字、工具活动前缀 |
| 定制 | 插件 | 三类：通用插件（工具 / 钩子）、记忆 Provider、上下文引擎；统一在 `hermes plugins` 里管 |

**消息平台**（本轮官方文档点名的 17 个）：Telegram、Discord、Slack、WhatsApp、Signal、Matrix、Mattermost、Email、SMS（Twilio）、钉钉、飞书、企业微信、微信、BlueBubbles（iMessage）、QQ Bot、Microsoft Teams，外加一个插件渠道 Home Assistant。CLI、Cron、Webhook、API Server、ACP 编辑器、批处理这些算会话来源，不算消息平台。上一稿还列了 Google Chat、LINE、IRC、腾讯元宝，本轮缓存没覆盖到，以官方为准。

**模型**：Providers 页表格 43 行，从 Nous Portal（一次 OAuth，300+ 模型 + Tool Gateway）、OpenRouter、Anthropic、ChatGPT / Codex 订阅，到 z.ai / GLM、Kimi、MiniMax、DeepSeek、阿里云、腾讯、Bedrock / Vertex / Azure AI Foundry，再到 LM Studio、Ollama Cloud 和自定义端点。自定义端点的硬门槛：**上下文窗口至少 64,000 tokens**，不够的启动时直接拒绝。

**执行后端**：本地（默认）、Docker、SSH、Modal、Daytona、Vercel Sandbox；Singularity 等容器以后端插件接入。切换就一行：`hermes config set terminal.backend docker`。

> 💡 这么多特性别都记，先抓三个最值钱的：**技能沉淀、持久记忆、终端可换后端**。皮肤、多实例属于锦上添花，用到了再看。

## 三分钟跑起来

官方 Quickstart 的原则就一句：**先让一次正常对话跑通，再叠功能**。网关、cron、技能、语音、路由都排在后面。

```bash
# 1. 安装（Linux / macOS / WSL2；Windows 在 PowerShell 里跑 install.ps1）
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
source ~/.bashrc   # zsh 用户改为 source ~/.zshrc

# 2. 一条命令配好模型 + 工具网关（需要 Nous Portal 订阅）
hermes setup --portal

# 3. 开聊；想用新界面就加 --tui
hermes
hermes --continue     # 能接回刚才那场会话，才算真的跑通
```

第一句话用官方推荐的那种「具体、好验证」的 prompt，比如：

```text
Summarize this repo in 5 bullets and tell me what the main entrypoint is.
```

成功的标志有四条：欢迎横幅显示你选的模型和 Provider；Hermes 正常回复；需要时能调工具（终端、读文件、搜索）；对话能正常进行超过一轮。

跑完 `hermes setup --portal`，`~/.hermes/config.yaml` 里和模型、网关有关的部分是这样（字段名照官方 Nous Portal 页）：

```yaml
model:
  provider: nous
  default: anthropic/claude-sonnet-4.6     # 换成你选的模型
  base_url: https://inference-api.nousresearch.com/v1

web:
  backend: nous          # 网页搜索 / 抽取走 Tool Gateway

image_gen:
  provider: nous

tts:
  provider: nous

browser:
  cloud_provider: nous
```

OAuth 的 refresh token 另存在 `~/.hermes/auth.json`，不进 `config.yaml`——凭据和配置是分开设计的。没有订阅就跑裸的 `hermes setup`，向导第一问「How do you want to power Hermes?」里有免费档（`nous/welcome` 模型）和「用自己的 API Key 或订阅」档，五种起手式的对比放在 [`02-安装与配置.md`](./02-安装与配置.md)。

## 模型从哪来：三条路

| 路 | 怎么配 | 得到什么 | 代价 |
|---|---|---|---|
| Nous Portal | 全新安装 `hermes setup --portal`；已有安装 `hermes model` 选 Nous Portal | 300+ 模型 + Tool Gateway；磁盘上只有一个 refresh token；Portal 订阅者用按 token 计费的 Provider 享 9 折 | 订阅制 |
| 自己的 Key 或订阅 | `hermes model` 选择器 | Providers 页 43 行任选 | 每家一个 Key，工具要单独配 |
| 本地模型 | `hermes model` 选 Local models，或自定义端点 | 模型下载后不再需要网络，无账号无 Key | 硬件要够，上下文至少 64K（见 [`02-安装与配置.md`](./02-安装与配置.md)） |

Portal 的 Tool Gateway 是「五个后端、一次登录」，其中四件由 `hermes setup --portal` 直接打开：

| 工具 | 后端 | 说明 |
|---|---|---|
| 网页搜索与抽取 | Nous 自己管 | 不用搜索 API Key |
| 图像生成 | FAL | 不用单独开 FAL 账号 |
| 文字转语音 | OpenAI TTS | 不用单独的 OpenAI Key，消息平台的语音模式靠它 |
| 云端浏览器 | Browser Use | 无头云 Chromium，`browser_exec` 通过 CDP 驱动 |
| 云端终端沙箱 | Modal | 无服务器终端沙箱，可选加购项 |

Tool Gateway 是**按工具可选**的，不是全有或全无。比如你已经有 Browserbase 账号，可以在 `hermes tools` 里把网页搜索、图像生成、TTS 选「Nous Subscription」，Browser 仍选「Browserbase」。注意某一类工具设成 `nous` 之后，运行时只认这个选择，`.env` 里留着的那类直接 Key 会被忽略。

Portal 这边还有两个设计值得知道：

- **每次推理现铸短命 JWT**：从存好的 refresh token 现签，不反复用长期 Key；刷新、重签、瞬时 401 重试全自动。长驻的网关和 dashboard 进程还有后台保活，提前刷新 token， tick 上限由 `nous.keepalive_interval_seconds`（默认 900）约束，设 0 关闭。
- **失效 token 会被本地隔离**：改密码、手动撤销、会话过期之后，Hermes 不再重放坏 token，下一次调用直接提示重新登录。

> ⚠️ 别在 Agent 里用 Hermes-4。官方明说 Hermes-4-70B / 405B 是聊天与推理模型，不适合 Agent 依赖的高频工具调用循环；要做 Agent 的活，从目录里选 agentic 模型。

## 核心特性里哪些值得先试（按收益排序）

按「照抄就能用」排个序，别从零铺开：

1. **先开个会话说一句**——安装后直接 `hermes`，退出再 `hermes --continue`，体会它接回上次的上下文。
2. **让它沉淀一个技能**——重复两次同类任务，然后 `/skills` 看它提炼出了什么（审批流的细节见 [`06-Skills与自我进化.md`](./06-Skills与自我进化.md)）。
3. **接一个 IM 通道**——飞书 / 微信任选其一，体验「在聊天软件里指挥 Agent」。配置在 [`02-安装与配置.md`](./02-安装与配置.md)，详解在 [`07-Cron与消息网关.md`](./07-Cron与消息网关.md)。
4. **定一个定时任务**——`hermes cron` 让 Agent 每天主动给你报一次到，结果投递到主通道。
5. **（进阶）从 OpenClaw 迁移**——全新安装跑 `hermes setup` 时会先提议导入；旧稿记录的手动命令是 `hermes claw migrate --dry-run` 先预览清单。

## 「自我进化」是怎么实现的：机制级拆解

旧稿这里只有一张三行的表，这次拆开讲。「自我进化」不是模型权重变了，而是一条四段流水线：**干活 → 落盘 → 回注 → 维护**。每一段都对应官方文档里的具体文件或命令。

### 第一段：技能和记忆从哪来

- **技能**：`~/.hermes/skills/` 目录的官方注释是「Agent-created skills (managed via skill_manage tool)」。也就是说，技能不是你手写的说明书，是 Agent 干活时通过 `skill_manage` 工具创建的。
- **记忆**：`~/.hermes/memories/` 下的 `MEMORY.md`、`USER.md`。官方 Profiles 页有句侧证：「两个进程都会自动写记忆（Both write memory automatically）」——写入是 Agent 的自动行为，不用你喊。
- **审批**：旧稿记录技能写入前要经你审批（`/skills` 里 pending → approve / reject），本轮官方缓存没覆盖到这一条，以官方为准。

### 第二段：落在哪——三张「表」

| 层 | 位置 | 存什么 |
|---|---|---|
| 会话层 | `~/.hermes/state.db`（SQLite） | 会话 ID、来源平台、用户 ID、标题、模型配置、系统提示词快照、完整消息历史（含工具调用和结果）、token 计数、时间戳、父会话 ID；带 FTS5 全文索引 |
| 记忆层 | `~/.hermes/memories/MEMORY.md`、`USER.md` | 偏好、项目、环境、学到的东西；有上限、经过整理 |
| 技能层 | `~/.hermes/skills/` | Agent 创建的技能 |

会话层负责「查得到」，记忆层和技能层负责「下次开场带着走」。这三层是分开的，所以**会话存着不等于模型看得到**——官方 Sessions 页说得很清楚：每轮模型只看到选定的系统提示词、当前会话窗口和本轮显式注入的内容。

### 第三段：下次会话怎么用上（回注）

系统提示词的默认拼装，官方给了两个硬证据：

- `SOUL.md` 是「slot #1 in system prompt」，身份排第一；
- 全局开关 `--ignore-rules` 的说明是「跳过 `AGENTS.md`、`SOUL.md`、`.cursorrules`、记忆和预载技能的自动注入」——反过来读，默认这些全都自动注入。

所以「记住你」的实现很朴素：开场把你这份 `USER.md`、`MEMORY.md` 和技能索引塞进系统提示词。技能再多也不怕，因为它走渐进式披露——`hermes prompt-size` 的说明里，系统提示词的字节拆解包含「skills index, memory, profile」：**常驻的是索引，正文用到才加载**。

粗算一下这样做的意义：英文大约 4 字节一个 token，20 KB 的记忆文件约等于 5000 token，每一轮都要随系统提示词重发；要是把几十个技能的正文也全塞进去，上下文早就被说明文档吃光了。索引常驻、正文按需，才撑得住「越用技能越多」。

装好的技能还会变成动态斜杠命令，CLI 和消息端都有。技能名和内置命令（或其别名）撞车时内置优先，这个技能没有自己的 `/<name>`，改用 `/skill <name>` 加载。

### 第四段：谁防止越攒越乱（维护）

| 机制 | 做什么 | 入口 |
|---|---|---|
| 压缩 | `/compress` = 先把记忆落盘（flush memories）再摘要；`/compress here N` 保留最近 N 轮原文，默认 2 轮 | `/compress` |
| 记忆上限 | 记忆是「bounded, curated」；上限属于 memory limits，在 `config.yaml` 里调 | `hermes config` |
| 后台技能维护 | `hermes curator` 做后台的技能维护，子命令 status / run / pause / pin | `hermes curator` |
| 索引整理 | `hermes sessions optimize` 合并 FTS5 索引段并 VACUUM，不碰会话数据 | `hermes sessions optimize` |
| 成长回看 | `hermes journey`（别名 `learning`、`memory-graph`）按时间线列出学到的技能和记忆 | `hermes journey` |

内置的不够用时，还能往外接：记忆 Provider（RetainDB、ByteRover，插件目录里的 Honcho、Hindsight 等）负责更强的跨会话用户建模；插件分三类——通用插件（工具 / 钩子）、记忆 Provider、上下文引擎（替代的上下文管理方案）。

![Hermes 闭环学习流程：任务完成 → 提炼技能 → 审批入库 → 复用改进 → 再完成任务，环形闭环](../assets/hermes-learning-loop.png)

*图：Hermes 闭环学习流程——任务完成后提炼技能，入库后在同类任务的复用中不断改进，环形闭环「越用越懂我」。*

三段各有专章，这里只讲到「是什么、在哪」：Agent 循环本身（工具调用、子代理、`execute_code`）看 [`04-架构与Agent循环.md`](./04-架构与Agent循环.md)；记忆的写入、上限、检索看 [`05-记忆系统.md`](./05-记忆系统.md)；技能的生成、审批、curator 看 [`06-Skills与自我进化.md`](./06-Skills与自我进化.md)。

### 研究侧：另一条线，别混

上一轮核实时，Nous Research 还有一个独立的研究仓 [hermes-agent-self-evolution](https://github.com/NousResearch/hermes-agent-self-evolution)（2026-08-27 核实，本轮缓存未覆盖）：用 DSPy + GEPA（Genetic-Pareto，遗传帕累托优化）读执行轨迹、定向变异技能文件。约束很硬：SKILL.md ≤ 15 KB、全量测试通过、只以 PR 形式提交主仓并经人工审核，单次优化成本约 \$2–10。

> 💡 注意分界：主线 hermes-agent 里的学习闭环是**运行时行为**（边用边攒技能）；self-evolution 是**研究侧的离线优化管线**，产物通过 PR 回流主线。前者你装了就有，后者不是产品功能。

## 自我进化的边界：什么时候它不生效

| 场景 | 后果 | 怎么办 |
|---|---|---|
| 安装时选了 Blank Slate | memory capture、skills、compression、checkpoints 全关，只剩 Provider 与模型、File Operations、Terminal | `hermes tools` 开工具，`hermes skills opt-in --sync` 补种技能，`hermes setup agent` 调其余设置 |
| 两个 Agent 进程共用一个 profile | 两边都自动写记忆，又互相把对方写的内容读进系统提示词，官方原话是「compound each other's state until it stops being anything you configured」 | 一个 Agent 一个 profile；确实要共享记忆，接外部记忆 Provider |
| 会话很长 | 存下来的多，模型看到的少：只有当前窗口 + 系统提示词 + 本轮注入 | `/compress`；大块内容放文件、给路径，别整段贴进聊天 |
| 把压缩当删除 | 压缩只缩小活跃上下文，官方明说「it is not a privacy delete」 | 要删用 `hermes sessions prune` |
| 启动时带了 `--ignore-rules` | 记忆和预载技能不注入 | 需要干净上下文时才用 |
| 中文检索 | 旧稿记录仓库里有 CJK 分词扩展目录 `native/fts5_cjk`（2026-08-27 核实，本轮未复核） | 以官方仓库为准 |

## 踩坑：症状 → 原因 → 解法

| 症状 | 原因 | 解法 |
|---|---|---|
| 启动直接被拒，提示模型不可用 | 模型上下文窗口不足 64,000 tokens | 换模型；本地模型把上下文调上去，llama.cpp 用 `--ctx-size 65536`，Ollama 用 `-c 65536` |
| 在 Agent 里用 Hermes-4，工具调用接不上 | Hermes-4 是聊天 / 推理模型，不是为高频工具调用循环调的 | 选 agentic 模型。官方页给的例子：`/model anthropic/claude-sonnet-4.6`、`/model openai/gpt-5.5-pro`（模型迭代快，以 `/model` 列表为准） |
| 会话中途 `/model` 换模型后，下一条消息特别贵 | 提示词缓存按模型绑定，换模型等于整段对话按全价重读（缓存价通常便宜 75%–90%） | 早换，或新开会话再换；会话上下文超过 100,000 tokens 时 Hermes 会先要你确认（`model.switch_context_confirm_tokens`，默认 100000） |
| 聊到一半冒出「re-authentication required」 | Portal 的 refresh token 失效（改密码、手动撤销、会话过期），失效 token 会被本地隔离 | `hermes auth add nous` 重新登录，隔离自动解除 |
| `/model` 里找不到没配过的 Provider | `/model` 只能在**已配置**的 Provider 之间切 | 退出会话，跑 `hermes model` 走完整向导（加 Provider、跑 OAuth、填 Key） |
| 用了 Portal，账单却没记到 Portal 账户上 | 本地配置漂移，`hermes portal info` 会显示 `Model: currently openrouter` 而不是「using Nous as inference provider」 | `hermes model` 重选 Nous Portal，下一次请求就走订阅 |
| 视觉、压缩等辅助任务的花费超出预期 | `auxiliary.*.provider` 默认 `"auto"`，这些任务都走主聊天模型 | 把单个任务改路由到更便宜 / 更快的模型（如 OpenRouter 上的 Gemini Flash） |
| 敲 `/某技能名` 没反应 | 技能名和内置命令或其别名重名 | 用 `/skill <name>` 加载；`/skills list`、`/help skills` 会标出被占用的名字 |
| 装完就配网关、cron、路由，结果不知道哪一步坏了 | 官方经验法则：一次正常对话没跑通之前，别加功能 | 先用 `hermes --continue` 确认会话能恢复，再逐层加 |

## 两个模型命令，别用错

| 命令 | 在哪跑 | 能做什么 | 不能做什么 |
|---|---|---|---|
| `hermes model` | 终端（会话之外） | 完整向导：加 Provider、跑 OAuth、填 API Key、配端点 | — |
| `/model` | 会话之内 | 在**已配置**的 Provider 和模型之间快速切换 | 不能加新 Provider、不能跑 OAuth、不能填 Key |

想从 OpenRouter 切到还没配过的 Anthropic？先退出会话（`Ctrl+C` 或 `/quit`），跑 `hermes model`，再开新会话。

## 什么时候选 Hermes？

| 你的情况 | 选 | 理由 |
|---|---|---|
| 想要一个越用越懂你的 AI 伙伴 | Hermes | 技能沉淀 + 持久记忆是默认行为 |
| 重视长期记忆和上下文积累 | Hermes | `MEMORY.md` / `USER.md` 跨会话注入，还能外挂记忆 Provider |
| 要把终端执行隔离到容器或远程 | Hermes | `terminal.backend` 一行切换 Docker / SSH |
| 愿意花时间培养，换个性化体验 | Hermes | `SOUL.md`、人格预设、技能都可以按你养 |
| 想要开箱即用、大量现成技能和平台集成 | OpenClaw | ClawHub 市场现成的多，见 [`03-OpenClaw.md`](./03-OpenClaw.md) |
| 想把 Agent 编进自动化流水线（多 Agent 路由 / Lobster 工作流） | OpenClaw | 同上 |

## 为什么作者选它（一句话）

作者一直是 OpenClaw 重度用户，深度体验 Hermes 之后的结论是**「两个都要」**——OpenClaw 负责广泛的平台集成和现成工具调用，Hermes 负责深度个人化工作和长期技能沉淀。Hermes 兼容 `agentskills.io` 开放技能标准，全新安装的 `hermes setup` 还会主动提议导入 OpenClaw 的现成配置，切过来成本很低。

> 💡 作者还补了一句很真实的使用动机：*「有时候某个坏了，可以让另一个修复，哈哈，这个我觉得比较爽。」*——双框架互为备份。

## Hermes vs OpenClaw：核心对比

这两款都是开源 AI Agent，但路线不同：

| 维度 | OpenClaw | Hermes Agent |
|---|---|---|
| **核心定位** | 自托管个人 AI 助手 / 多渠道消息网关 | 带持久记忆与技能沉淀的个人 Agent |
| **架构理念** | 生态优先——先把渠道接好 | 学习优先——先让 Agent 变聪明 |
| **技术路线** | 本地优先（Self-hosted） | 自我进化（Self-Evolving） |
| **技能来源** | 社区市场 ClawHub（`clawhub.ai`） | 使用中由 Agent 创建，兼容 `agentskills.io` 标准 |
| **记忆系统** | 按渠道路由到对应 agent 与会话 | 内置 `MEMORY.md` / `USER.md` + SQLite FTS5 会话检索，可外挂记忆 Provider |
| **平台支持** | README 点名 Discord、iMessage、Slack、Teams、Telegram、WhatsApp 等 20 余个渠道，含微信、飞书 | 本轮官方点名的 17 个消息平台，单网关 + MCP 扩展 |
| **部署方式** | 本地运行 / Docker / 后台守护进程（`openclaw onboard --install-daemon`） | 本地 + Docker + 远程或无服务器终端后端（SSH / Modal / Daytona / Singularity） |
| **许可证** | MIT | MIT |

![双框架分工：左 OpenClaw 广度（渠道与现成技能），右 Hermes 深度（学习与记忆），hermes claw migrate 一键迁移](../assets/hermes-vs-openclaw.png)

---

**下一篇** → [`02-安装与配置.md`](./02-安装与配置.md)：从零跑通 Hermes（安装 / OpenClaw 迁移 / 模型与 IM 通道配置）。

## 参考来源

- Hermes Agent 官方仓库 README：`https://github.com/NousResearch/hermes-agent`（2026-08-27 核实）
- Hermes Agent 官网（Hermes Desktop 下载）：`https://hermes-agent.nousresearch.com/`（2026-11-23 抓取）
- Quickstart：`https://hermes-agent.nousresearch.com/docs/getting-started/quickstart`（2026-11-23 抓取）
- Platform Support：`https://hermes-agent.nousresearch.com/docs/getting-started/platform-support`（2026-11-23 抓取）
- LLM and Model Providers：`https://hermes-agent.nousresearch.com/docs/integrations/providers`（2026-11-23 抓取）
- Nous Portal：`https://hermes-agent.nousresearch.com/docs/integrations/nous-portal`（2026-11-23 抓取）
- Features Overview：`https://hermes-agent.nousresearch.com/docs/user-guide/features/overview`（2026-11-23 抓取）
- Configuration：`https://hermes-agent.nousresearch.com/docs/user-guide/configuration`（2026-11-23 抓取）
- Configuring Models：`https://hermes-agent.nousresearch.com/docs/user-guide/configuring-models`（2026-11-23 抓取）
- CLI Commands Reference：`https://hermes-agent.nousresearch.com/docs/reference/cli-commands`（2026-11-23 抓取）
- Slash Commands Reference：`https://hermes-agent.nousresearch.com/docs/reference/slash-commands`（2026-11-23 抓取）
- Profiles：`https://hermes-agent.nousresearch.com/docs/user-guide/profiles`（2026-11-23 抓取）
- Sessions：`https://hermes-agent.nousresearch.com/docs/user-guide/sessions`（2026-11-23 抓取）
- 开放技能标准：`https://agentskills.io`（官方 Features Overview 所链，2026-11-23）
- 作者使用记录：本人博客《小孩儿才做选择！Hermes 和 OpenClaw 我都要！》（2026-04-30；个人经验，非官方口径）

以上官方页均为 2026-11-23 抓取、2026-11-24 复核；版本以官方为准。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
