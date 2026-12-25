# GitHub 月榜盘点：2026 年 11 月（八语言月榜 139 进 10）

> 📌 **栏目机制（2026-11-17 起）**：本栏目为滚动更新型内容，**每期数据截止日以篇首标注为准**——本期（2026 年 11 月期）数据截止 **2026-11-24**，月增为当日 trending 快照的约数；阅读时请注意时效。栏目每期沿用同一套方法：trending 全语言扫描 → 对照 GitHub 官方 API 快照与各项目仓库核验（数字 / License）→ 三条筛选纪律（看热度不唯增速 / 同类只选一个 / 得真能用）。往期数据封存在文末「历史存档」，不再更新。
>
> **数据来源与方法（2026-08-27 首次核实；2026-11-24 复核）**：
>
> - **2026-11-24 复核（十一月期）**：基于 github.com/trending 月榜（`since=monthly`），扫了 all / python / typescript / go / rust / jupyter-notebook / c++ / java 八路语言，跨语言去重后 139 个项目，按本月新增 Star 降序排列。总 Star 与 License 取自同日 GitHub 官方 API 仓库快照——快照只覆盖其中 7 个项目，其余一律标「待核」，不估。
> - **2026-08-27 核实（八月榜，已降为历史存档）**：当时扫的是同样的八路语言，去重、剔除 sponsor 页面噪音后 50+ 个项目；所有星数、月增、License、安装命令均于当日对照各项目 GitHub 主页与官方 README 逐一核验。本期复核对存档只做了事实与表述纠错，数字与命令保持 2026-08-27 的原值，未重核。
> - **本期没做的事**：十一月期的资料只有月增和仓库简介，没有各项目 README 全文，所以不给安装命令、不做上手实测。下文把「数据事实」和「我的推断」分开标注。

---

## 作者观点：这个月怎么筛的

先说人话：看月榜不是看热闹，是想知道「这个月大家都在用啥、值不值得我也试」。十一月榜给我的第一印象：**前排坐满了给编码 Agent 装的「小件」**——月增 ≥ 10K 的 19 个项目里，7 个是 skill 或插件；紧随其后的是让 Agent「动手」和「被遥控」的工具。不是又出了一个万能 Agent，而是 Agent 周边的零件在分头变厚。

三条纪律怎么落地：

1. **看热度，但不唯增速**：月增第一的 `pingdotgg/t3code`（+44.5K）直接入选；全语言榜月增第 7 的 `sherlock-project/sherlock`（+21.8K）不是 Agent 项目（按用户名查社交账号），不入选。`tashfeenahmed/freellmapi`（+17.5K）是免费 LLM API 聚合，和八月 `OmniRoute`、五月 9router 同类，照旧只进「值得关注」。
2. **同类只选一个**：设计 skill `pbakaus/impeccable`（+30.7K）撞上 `Nutlope/hallmark`（+29.1K），留月增高的；安全 skill `cloudflare/security-audit-skill` 撞上 `elementalsouls/Claude-BugHunter`，留官方组织出品、结论「独立验证」的那个；「开源 Grok Bot 替代品」`milind-soni/OpenMausBot` 撞上 `elie222/rakazo`，留月增高的。让位的都进文末「值得关注」。
3. **得真能用**：License 缺失或自定义协议的项目可以上榜但必须标出来。本期只有 7 个项目能从同日仓库快照里取到总 Star 和许可证，其余在表里标「待核」——不是它们有问题，是本轮没核到。装之前先跑一遍下文「上手前自查」的命令。

一点诚实声明：八月那期我把「亲测长跑」停了，改「官网核验制」。这一期更克制——连各项目的 README 全文都没拿全，所以不给安装命令。判断分两类：「数据事实」来自 trending 快照和仓库简介原文；「我的推断」由机制推导，文中标明。

---

## Top10 总览表

> 月增为 2026-11-24 抓取的 trending 快照约数（K = 千）。总 Star / License 取自同日 GitHub 官方 API 仓库快照，只覆盖 7 个项目；「待核」= 本轮未核到，以仓库为准。

| 项目 | 一句话定位 | 本月增 | 总 Star / License | 链接 |
|---|---|---|---|---|
| **pingdotgg/t3code** | 从任意电脑或手机控制 Claude Code、Codex 等编码 Agent | +44.5K | 待核 | https://github.com/pingdotgg/t3code |
| **cloudflare/security-audit-skill** | 给编码 Agent 用的多阶段安全审计 Skill，结论独立验证、机器可读 | +36.9K | 待核 | https://github.com/cloudflare/security-audit-skill |
| **pbakaus/impeccable** | 给编码 Agent 的「设计词汇表」：用 polish / bolder 掌舵，用 critique / audit 审稿，专抓 AI 味 | +30.7K | 待核 | https://github.com/pbakaus/impeccable |
| **vercel-labs/agent-desktop** | 给 AI Agent 用的 Computer Use 命令行工具 | +24.7K | 待核 | https://github.com/vercel-labs/agent-desktop |
| **milind-soni/OpenMausBot** | 开源的 Grok Bot 替代品，自带一个给 Bot 用的虚拟机 | +21.8K | 待核 | https://github.com/milind-soni/OpenMausBot |
| **yetone/magpie** | 每个 Agent 配自己的模型：Codex 走 DeepSeek、Claude Code 走 Kimi，菜单栏里切 | +20.7K | 待核 | https://github.com/yetone/magpie |
| **heygen-com/hyperframes** | 开源 AI 视频编辑器：剪自己的素材，或用 Claude Code、Codex 创建与重制视频 | +18.7K | 待核 | https://github.com/heygen-com/hyperframes |
| **thedotmack/claude-mem** | 给每个 Agent 跨会话的持久上下文：记录会话里的全部动作并压缩 | +17.5K | 待核 | https://github.com/thedotmack/claude-mem |
| **anthropics/skills** | Anthropic 官方 Agent Skills 公开仓库 | +16.7K | 199.6K / 未声明 | https://github.com/anthropics/skills |
| **blader/humanizer** | 去掉文本里 AI 生成痕迹的 Agent Skill | +13.0K | 待核 | https://github.com/blader/humanizer |

---

## 表 1：Skills —— 设计、文案与官方参考（Top10 占 3 席）

这个月涨得最猛的一类。skill 不再只是「约束 Agent 行为的铁律」，而是分出了工种：设计、文案、SEO、调研各占一栏。

| 项目 | 一句话定位 | 本月增 | 去向 | 链接 |
|---|---|---|---|---|
| **pbakaus/impeccable** | 编码 Agent 的设计词汇表：polish / bolder 掌舵，critique / audit 审稿，抓 AI 味 | +30.7K | Top10 | https://github.com/pbakaus/impeccable |
| **Nutlope/hallmark** | 反 AI 味设计 skill，支持 Claude Code、Cursor、Codex | +29.1K | 让位（同类） | https://github.com/Nutlope/hallmark |
| **anthropics/skills** | Anthropic 官方 Agent Skills 公开仓库 | +16.7K | Top10 | https://github.com/anthropics/skills |
| **blader/humanizer** | 去掉文本里 AI 生成痕迹的 Agent Skill | +13.0K | Top10 | https://github.com/blader/humanizer |
| **AgriciDaniel/claude-seo** | Claude Code 的通用 SEO skill：26 个子 skill + 19 个子 Agent，覆盖技术 SEO、E-E-A-T、schema、GEO / AEO | +12.1K | 值得关注 | https://github.com/AgriciDaniel/claude-seo |
| **mvanhorn/last30days-skill** | 跨多个平台和网页调研任意主题，再综合成简报的 Agent Skill | +8.4K | 分类全景 | https://github.com/mvanhorn/last30days-skill |
| **anthropics/knowledge-work-plugins** | 主要给知识工作者在 Claude Cowork 里用的插件开源仓库 | +4.8K | 分类全景 | https://github.com/anthropics/knowledge-work-plugins |
| **vercel-labs/skills** | 开放的 Agent 技能工具：`npx skills` | +4.5K | 分类全景 | https://github.com/vercel-labs/skills |
| **google-labs-code/stitch-skills** | 配合 Stitch MCP server 使用的 Agent Skills 库，每个 skill 遵循 Agent Skills 开放标准 | +3.6K | 分类全景 | https://github.com/google-labs-code/stitch-skills |

### 进阶组合与适用人

| 项目 | 为什么值得关注 | 适合谁 |
|---|---|---|
| **pbakaus/impeccable** | 月增第 3。它给编码 Agent 的不是「做好看点」这种模糊要求，而是一套可复用的词汇：掌舵、审稿、抓 AI 味各有各的词 | 前端、设计工程师；所有嫌 Agent 产出「一眼 AI」的人 |
| **Nutlope/hallmark** | 月增第 4，自述「反 AI 味设计 skill」 | 同上；和 impeccable 二选一 |
| **anthropics/skills** | 官方仓库，总 Star 约 199.6K；许可证字段「未声明」 | 想照官方样例写自己 skill 的人 |
| **blader/humanizer** | 月增第 16。只做一件事：去掉文本里的 AI 生成痕迹 | 所有要对外发文案的人 |
| **AgriciDaniel/claude-seo** | 把 SEO 拆成 26 个子 skill 和 19 个子 Agent | 做内容站、做 Agent 可见性优化的人 |

### 坑位（由机制推导，非实测）

| 对象 | 注意点 |
|---|---|
| 设计 / 文案类 skill | 它们改的是输出风格，不是模型能力。团队里各装各的风格 skill，产出格式会打架——先统一规范再装 |
| 装任何 skill | skill = 提示词 + 脚本，会进入你的上下文和执行链，是供应链风险。装前通读内容；拿不准就先用扫描器过一遍（见表 2 的 SkillSpector） |
| anthropics/skills | 许可证字段「未声明」——仓库公开不等于授权你随意再分发。照着写可以，整包搬运先看 LICENSE |

---

## 表 2：Skills —— 安全与供应链（Top10 占 1 席）

skill 多到一定数量，就会有人拿它做攻击面。这个月攻和防两边同时上榜。

| 项目 | 一句话定位 | 本月增 | 去向 | 链接 |
|---|---|---|---|---|
| **cloudflare/security-audit-skill** | 给编码 Agent 的多阶段安全审计 skill，结论独立验证、机器可读 | +36.9K | Top10 | https://github.com/cloudflare/security-audit-skill |
| **elementalsouls/Claude-BugHunter** | Claude Code 的找 bug 与外部红队 skill 包：84 个 skill、15 条 slash 命令 | +13.8K | 让位（同类） | https://github.com/elementalsouls/Claude-BugHunter |
| **NVIDIA/SkillSpector** | AI Agent 技能的安全扫描器：查漏洞、恶意模式、安全风险、提示词注入 | +6.4K | 分类全景 | https://github.com/NVIDIA/SkillSpector |

### 进阶组合与适用人

| 项目 | 为什么值得关注 | 适合谁 |
|---|---|---|
| **cloudflare/security-audit-skill** | 月增第 2，Cloudflare 官方出品。卖点是「结论独立验证、机器可读」——产出可以直接喂给别的工具或 Agent，不是一份只给人看的报告 | 要给编码 Agent 加一道安全审计的研发团队 |
| **elementalsouls/Claude-BugHunter** | 84 个 skill、15 条 slash 命令，面向找 bug 和外部红队工作 | 安全工程师 |
| **NVIDIA/SkillSpector** | NVIDIA 官方出品，专扫 AI Agent 技能 | 所有要装第三方 skill 的人——先扫后装 |

### 坑位（由机制推导，非实测）

| 对象 | 注意点 |
|---|---|
| security-audit-skill / Claude-BugHunter | 只扫自有或已获授权的资产，越界即违法——这条八月的 strix 已经说过，skill 也一样：skill 只是让 Agent 更会攻击，授权边界在你 |
| Claude-BugHunter | 它自述面向「外部红队工作」，跑之前先确认目标在授权书里 |
| SkillSpector | 扫描器有误报也有漏报。扫过了不等于安全，没扫过更不等于安全 |

## 表 3：执行面 —— 遥控、Computer Use、沙箱（Top10 占 3 席）

八月的驾驶舱（orca、openwork）解决的是「怎么管多个会话」；十一月把执行面拆成了一件件独立工具：遥控、操作电脑、操作浏览器、给 Bot 一台虚拟机、给 Agent 一块隔离的跑场。

| 项目 | 一句话定位 | 本月增 | 去向 | 链接 |
|---|---|---|---|---|
| **pingdotgg/t3code** | 从任意电脑或手机控制 Claude Code、Codex 等 | +44.5K | Top10 | https://github.com/pingdotgg/t3code |
| **vercel-labs/agent-desktop** | 给 AI Agent 用的 Computer Use 命令行工具 | +24.7K | Top10 | https://github.com/vercel-labs/agent-desktop |
| **milind-soni/OpenMausBot** | 开源 Grok Bot 替代品，自带一个给 Bot 用的虚拟机 | +21.8K | Top10 | https://github.com/milind-soni/OpenMausBot |
| **vercel-labs/agent-browser** | 给 AI Agent 用的浏览器自动化命令行工具 | +9.3K | 分类全景 | https://github.com/vercel-labs/agent-browser |
| **backnotprop/plannotator** | 让人「留在循环里、压得住 Agent」的工作区：塑形、决策、计划、批注、审代码、分享给团队 | +5.1K | 值得关注 | https://github.com/backnotprop/plannotator |
| **elie222/rakazo** | 开源 Grok Bot 替代品，自选模型和沙箱 | +4.3K | 让位（同类） | https://github.com/elie222/rakazo |
| **multica-ai/multica** | 让人和 AI Agent 像一个团队一样协作，开源、可自托管 | +4.1K | 分类全景 | https://github.com/multica-ai/multica |
| **max-sixty/worktrunk** | 为并行 AI Agent 工作流设计的 Git worktree 管理 CLI | +3.3K | 分类全景 | https://github.com/max-sixty/worktrunk |
| **opensandbox-group/OpenSandbox** | 面向 AI Agent 的沙箱运行时：安全、快、可扩展 | +1.8K | 分类全景 | https://github.com/opensandbox-group/OpenSandbox |
| **anthropics/sandbox-runtime** | 在操作系统层面给任意进程加文件系统和网络限制的轻量沙箱工具 | +1.5K | 分类全景 | https://github.com/anthropics/sandbox-runtime |

### 进阶组合与适用人

| 项目 | 为什么值得关注 | 适合谁 |
|---|---|---|
| **pingdotgg/t3code** | 月增第 1。把「人必须坐在电脑前」这个前提拿掉了 | 经常离开工位、想在通勤时派活的人 |
| **vercel-labs/agent-desktop** | Vercel Labs 官方出品，Computer Use 做成了命令行 | 要让 Agent 操作桌面软件的人 |
| **vercel-labs/agent-browser** | 同一个组织的浏览器自动化 CLI，和 agent-desktop 是一对：一个管浏览器，一个管桌面 | 同上 |
| **milind-soni/OpenMausBot** | 重点在「Bot 有自己的机器可用」 | 想自托管一个能动手的 Bot 的人 |
| **anthropics/sandbox-runtime / OpenSandbox** | 一个是 Anthropic 官方的轻量沙箱，一个是 Agent 专用的沙箱运行时 | 要让 Agent 跑不可信代码或任务的团队 |
| **max-sixty/worktrunk** | 用 Git worktree 给并行的编码 Agent 各分一个工作区 | 同时开多个编码 Agent 改同一个仓库的人 |
| **backnotprop/plannotator / multica-ai/multica** | 都是「人盯着一群 Agent」的工作台 | 带团队管多个 Agent 的人 |

### 坑位（由机制推导，非实测）

| 对象 | 注意点 |
|---|---|
| t3code | 遥控 = 把编码 Agent 的入口开到手机和别的电脑上。编码 Agent 能写文件、跑命令，遥控它等于把 shell 的钥匙放到了网络上——从小仓库、低风险任务开始试，权限能收就收 |
| agent-desktop / agent-browser | Computer Use 动的是你真实登录过的会话：误点、误提交的代价由你承担。用独立的系统账号或浏览器 profile 跑 |
| OpenMausBot / 两个沙箱 | 隔离的强度取决于配置。别把宿主机目录随手挂进去——Bot 能用的 VM 就是它能动的一切 |
| worktrunk | worktree 解决的是「多个 Agent 不互相踩文件」，不解决「它们的改动合并时冲突」——合并前照常审 |

---

## 表 4：上下文、记忆与模型供给（Top10 占 2 席）

| 项目 | 一句话定位 | 本月增 | 去向 | 链接 |
|---|---|---|---|---|
| **yetone/magpie** | 每个 Agent 配自己的模型：Codex 走 DeepSeek、Claude Code 走 Kimi，菜单栏里切 | +20.7K | Top10 | https://github.com/yetone/magpie |
| **thedotmack/claude-mem** | 给每个 Agent 跨会话的持久上下文：记录会话里的全部动作并压缩 | +17.5K | Top10 | https://github.com/thedotmack/claude-mem |
| **tashfeenahmed/freellmapi** | 87 家免费 LLM provider、1,313 个免费模型端点，月 101 亿 Token，都走一个 `/v1` 端点 | +17.5K | 值得关注 | https://github.com/tashfeenahmed/freellmapi |
| **D4Vinci/Scrapling** | Web 抓取框架，从单次请求到全站爬取 | +16.4K | 值得关注 | https://github.com/D4Vinci/Scrapling |
| **xerj-org/xerj** | 一个 Rust 二进制：索引代码、文档、日志、JSONL / CSV 和 PDF，既是 AI 搜索引擎又是 MCP server | +9.2K | 分类全景 | https://github.com/xerj-org/xerj |
| **ranxianglei/billion-context** | 上下文压缩插件，面向月级单会话（数十亿 Token）和小上下文窗口 | +5.9K | 分类全景 | https://github.com/ranxianglei/billion-context |
| **akitaonrails/ai-memory** | 给编码 CLI 做长期记忆，并让不同厂商的 Agent 之间交接 | +3.4K | 分类全景 | https://github.com/akitaonrails/ai-memory |
| **agentgateway/agentgateway** | 面向 AI Agent 和 MCP server 的下一代 Agentic 代理 | +0.9K | 分类全景 | https://github.com/agentgateway/agentgateway |

### 进阶组合与适用人

| 项目 | 为什么值得关注 | 适合谁 |
|---|---|---|
| **yetone/magpie** | 月增第 8。把「哪个 Agent 用哪个模型」变成一个随手可调的旋钮 | 同时养多个编码 Agent、想按任务分模型的人 |
| **thedotmack/claude-mem** | 月增第 11。思路是「全记下来，再压缩」 | 受不了「每开一个会话都要重新交代背景」的人 |
| **ranxianglei/billion-context** | 和 claude-mem 同一个方向，目标更极端：月级单会话 | 长跑型 Agent |
| **xerj-org/xerj** | 一个二进制把索引和 MCP server 都包了 | 想给 Agent 接一个「本地搜索」的人 |
| **akitaonrails/ai-memory** | 卖点是跨厂商交接 | 同时用多家编码 Agent 的人 |
| **agentgateway/agentgateway** | 在企业出口统一管 Agent 与 MCP 的流量 | 要做出口治理的团队 |

### 坑位（由机制推导，非实测）

| 对象 | 注意点 |
|---|---|
| magpie | 把官方客户端接到别的模型上，工具调用的格式和稳定性就看你接的那家了；数据流向和条款以仓库 README 为准（本轮未核） |
| claude-mem / billion-context | 压缩是有损的。省了 Token，也可能丢掉细节；关键约束别只放在「记忆」里，当前会话里重申一遍 |
| freellmapi | 免费额度的稳定性和数据流向不可控，生产流量别走它 |
| xerj / ai-memory | 索引和记忆里存的是你的代码和对话——数据留在本地还是上传，以各自 README 为准 |

---

## 表 5：视频与内容工程（Top10 占 1 席）

视频是这个月最大的垂直行业：6 个视频类项目合计约 +65.0K。它不是单点工具在涨，是从剪辑器、镜头配方到底层渲染整套在涨。

| 项目 | 一句话定位 | 本月增 | 去向 | 链接 |
|---|---|---|---|---|
| **heygen-com/hyperframes** | 开源 AI 视频编辑器：剪自己的素材，或用 Claude Code、Codex 创建与重制视频 | +18.7K | Top10 | https://github.com/heygen-com/hyperframes |
| **harry0703/MoneyPrinterTurbo** | 按主题或关键词一键生成高清短视频的自动化工作流 | +11.4K | 值得关注 | https://github.com/harry0703/MoneyPrinterTurbo |
| **Vincentwei1021/video-shotcraft** | Claude Code 和 Codex 的 AI 视频 skill：基于 Remotion 做可编辑的产品宣传片，124 张镜头配方卡 | +9.2K | 分类全景 | https://github.com/Vincentwei1021/video-shotcraft |
| **jub0t/Concat** | Beta：免费、开源、本地优先、跨平台的视频编辑器，通过 JSON-RPC API 和 MCP 可脚本化 | +8.9K | 值得关注 | https://github.com/jub0t/Concat |
| **remotion-dev/remotion** | 用 React 编程式做视频 | +8.8K | 分类全景 | https://github.com/remotion-dev/remotion |
| **kajisho5/ffmpeg-skill** | 给编码 Agent 的本地视频编辑器：42 个 FFmpeg 工具，带机器可读的约定和一个 MCP server | +8.0K | 分类全景 | https://github.com/kajisho5/ffmpeg-skill |
| **Jakeschincariol/instagram-agent-skill** | 13 个 Claude skill 运营一个 Instagram 账号：Reels 用 26 个打分过的钩子公式 | +6.0K | 分类全景 | https://github.com/Jakeschincariol/instagram-agent-skill |
| **cjpais/Handy** | 完全离线、免费、可扩展的语音转文字应用 | +5.5K | 分类全景 | https://github.com/cjpais/Handy |
| **gitroomhq/postiz-app** | agentic 社媒排期工具 | +4.7K | 分类全景 | https://github.com/gitroomhq/postiz-app |

### 进阶组合与适用人

| 项目 | 为什么值得关注 | 适合谁 |
|---|---|---|
| **heygen-com/hyperframes** | 月增第 10。把视频剪辑变成编码 Agent 能接的活 | 做内容、做产品演示视频的人 |
| **remotion-dev/remotion** | 用 React 写视频，是 video-shotcraft 自述的底座 | 已经会 React 的前端 |
| **video-shotcraft / ffmpeg-skill** | 一个管「拍得好看」（镜头配方），一个管「剪得动」（42 个 FFmpeg 工具） | 做产品宣传片 / 只需要剪切转码这类粗活的人 |
| **jub0t/Concat** | 能通过 JSON-RPC API 和 MCP 被脚本驱动 | 想让 Agent 直接开剪辑器的人 |
| **instagram-agent-skill / postiz-app** | 运营侧的一对：一个出内容，一个排期发布 | 做社媒运营的人 |

### 坑位（由机制推导，非实测）

| 对象 | 注意点 |
|---|---|
| 视频类 | 视频是长任务 + 大文件。先拿 30 秒素材把流程跑通，再上整片 |
| hyperframes / Concat | 简介在快照里被截断，纯本地还是依赖云端、要装什么，以 README 为准 |
| instagram-agent-skill / postiz-app | 代运营社媒账号要过平台条款；自动发帖的频率和内容你负责 |

## 表 6：编码 Agent、模型底座与 Agent 应用（本期无 Top10，给全景）

这一类是 Agent 工程的「主干」，月增都不大——本月的热度不在主干上。只有和同日仓库快照重叠的 6 个项目有总 Star 和 License，其余「待核」。

| 项目 | 一句话定位 | 本月增 | 总 Star | License | 链接 |
|---|---|---|---|---|---|
| **HKUDS/DeepTutor** | 终身个性化辅导 | +19.9K | 待核 | 待核 | https://github.com/HKUDS/DeepTutor |
| **TauricResearch/TradingAgents** | Agentic 金融研究 | +10.7K | 待核 | 待核 | https://github.com/TauricResearch/TradingAgents |
| **JetBrains/thinkrail** | JetBrains 的 agentic IDE，自述「越用越好」 | +7.5K | 待核 | 待核 | https://github.com/JetBrains/thinkrail |
| **CopilotKit/OpenBot** | 开源、可自托管的封闭 AI Bot 替代品，可插进任何技术栈 | +6.4K | 待核 | 待核 | https://github.com/CopilotKit/OpenBot |
| **ggml-org/llama.cpp** | C / C++ 实现的 LLM 推理 | +5.1K | 约 136.1K | MIT | https://github.com/ggml-org/llama.cpp |
| **AstrBotDevs/AstrBot** | AI Agent 助手与开发框架：接多家 IM 平台、LLM、插件 | +4.7K | 待核 | 待核 | https://github.com/AstrBotDevs/AstrBot |
| **ag-ui-protocol/ag-ui** | Agent-User Interaction Protocol：把 Agent 接进前端应用 | +4.6K | 约 21.5K | MIT | https://github.com/ag-ui-protocol/ag-ui |
| **ollama/ollama** | 一条命令跑起 Kimi、GLM、MiniMax、DeepSeek、gpt-oss、Qwen、Gemma 等模型 | +4.4K | 约 188.0K | MIT | https://github.com/ollama/ollama |
| **The-PR-Agent/pr-agent** | 开源 PR 审查器；简介里特别声明它不是 Qodo 的免费档 | +3.1K | 待核 | 待核 | https://github.com/The-PR-Agent/pr-agent |
| **lyogavin/airllm** | 单张 4GB GPU 做 2.8T LLM 推理 | +2.9K | 待核 | 待核 | https://github.com/lyogavin/airllm |
| **lobehub/lobehub** | 把「超级 Agent」加进团队已经在用的聊天工具 | +2.9K | 待核 | 待核 | https://github.com/lobehub/lobehub |
| **QwenLM/qwen-code** | Qwen 团队的开源终端编码 Agent | +2.4K | 约 30.9K | Apache-2.0 | https://github.com/QwenLM/qwen-code |
| **infiniflow/ragflow** | agent 原生数据库：由 RAG 引擎长成的上下文基础设施 | +2.1K | 约 94.6K | Apache-2.0 | https://github.com/infiniflow/ragflow |
| **google-gemini/gemini-cli** | 把 Gemini 带进终端的开源 AI Agent | +2.0K | 约 109.0K | Apache-2.0 | https://github.com/google-gemini/gemini-cli |
| **78/xiaozhi-esp32** | 基于 MCP 的聊天机器人 | +1.9K | 待核 | 待核 | https://github.com/78/xiaozhi-esp32 |
| **facebookresearch/faiss** | 稠密向量的高效相似搜索与聚类库 | +0.7K | 待核 | 待核 | https://github.com/facebookresearch/faiss |
| **Mesh-LLM/mesh-llm** | 分布式 AI / LLM：私下或公开共享算力 | +0.7K | 待核 | 待核 | https://github.com/Mesh-LLM/mesh-llm |

> 读这张表：qwen-code、gemini-cli、ollama、llama.cpp 这四个月增不大，但总 Star 都在十万级以上，且 2026-11-24 仍有推送——主干项目的特点是「不靠月增上 trending，靠存量在用」。它们各自的用法，看 [Gemini CLI 安装与认证](../gemini-cli/01-安装与认证.md)、[本地模型目录](../本地模型/README.md)；95 个项目的完整速查看 [AI Agent 开源项目速查表](./01-AI-Agent开源项目.md)。

---

## 作者读出的三条主线

1. **Skills 长成了「有货架、也有杀毒软件」的供应链**。月增前四里三个是 skill；全榜 13 个 skill 类仓库合计约 +192.2K。五月是行为铁律，八月是渗透逆向、生图工程，十一月已经分出了工种——设计、文案、SEO、调研、视频、社媒运营各占一栏。更关键的信号是配套：同月出现了专扫 Agent 技能的 `NVIDIA/SkillSpector`（+6.4K）和统一安装器 `vercel-labs/skills`（+4.5K）。一个生态需要杀毒软件和应用市场的时候，说明它已经大到值得被攻击，也值得被治理。
2. **Agent 拿到了「手」和「遥控器」**。八月的驾驶舱管的是会话；十一月把执行面拆成了独立工具：手机遥控（`t3code`，+44.5K，全榜月增第一）、操作电脑（`agent-desktop`，+24.7K）、操作浏览器（`agent-browser`，+9.3K）、给 Bot 一台虚拟机（`OpenMausBot`，+21.8K）、给 Agent 跑任务的沙箱（`OpenSandbox`、`sandbox-runtime`）、给并行 Agent 分工作区（`worktrunk`，+3.3K）。Agent 从「会写代码」往「会动手」走了一格；而动手就需要隔离——沙箱类项目同月上榜，不是巧合。
3. **上下文工程从「存」转向「压」，模型开始按 Agent 分配**。五月是 `agentmemory`（记忆巩固 + 混合检索），八月是 `OpenViking`（自居 Context Database），十一月的主角换成了压缩：`claude-mem`（+17.5K，记录会话里的全部动作再压缩）和 `billion-context`（+5.9K，面向月级单会话、小上下文窗口）。同一赛道半年换了三次形态，方向很清楚——长跑型 Agent 的瓶颈不是「记不记得」，是「记得的东西太占窗口」。另一头，`magpie`（+20.7K）把「哪个 Agent 用哪个模型」做成了菜单栏工具：模型不再是一个全局配置，而是按 Agent 分配的资源。

---

## 一句话收束

十一月榜的核心信号：**Agent 的竞争力正在从「模型多聪明」往「周边零件多齐全」迁移**——遥控（t3code）、手（agent-desktop / agent-browser）、沙箱（OpenMausBot / OpenSandbox）、上下文压缩（claude-mem）、按 Agent 配模型（magpie），以及一整个货架的 skill 和它的扫描器（SkillSpector）。挑你最缺的那一件装上，其余的等下个月榜再说。

---

## 本月值得关注（没进 Top10，但值得盯）

| 项目 | 一句话定位 | 本月增（2026-11-24） | 为什么没进 Top10 | 我的判断 |
|---|---|---|---|---|
| **sherlock-project/sherlock** | 按用户名查社交账号 | +21.8K | 不是 Agent 项目 | 全语言榜月增第 7，只说明 OSINT 关注度高，本栏不收 |
| **Nutlope/hallmark** | 反 AI 味设计 skill，支持 Claude Code、Cursor、Codex | +29.1K | 与 impeccable 同类，只留一个 | 月增只差约 1.5K，差在哪要看两者的 README；本轮未逐项核，别只看名次 |
| **tashfeenahmed/freellmapi** | 免费 LLM API 聚合：87 家免费 provider、1,313 个免费模型端点，月 101 亿 Token | +17.5K | 免费路由聚合类，同八月 OmniRoute | 免费额度是真香，稳定性和数据流向要自己掂量；生产流量别走它 |
| **HKUDS/DeepTutor** | 终身个性化辅导 | +19.9K | 偏应用层，从简介看不出 Agent 成分 | 做教育产品的人盯 |
| **D4Vinci/Scrapling** | Web 抓取框架，从单次请求到全站爬取 | +16.4K | 是给 Agent 喂数据的上游，不是 Agent 本体 | 做数据管道的可以试；License 待核 |
| **elementalsouls/Claude-BugHunter** | Claude Code 的找 bug 与外部红队 skill 包：84 个 skill、15 条 slash 命令 | +13.8K | 与 security-audit-skill 同类 | 红队向，授权边界自己把握 |
| **harry0703/MoneyPrinterTurbo** | 按主题或关键词一键生成高清短视频 | +11.4K | 视频类让位给 hyperframes | 五月榜老面孔，再次上榜 |
| **TauricResearch/TradingAgents** | Agentic 金融研究 | +10.7K | 垂直行业研究项目 | 研究用途，不构成投资建议 |
| **JetBrains/thinkrail** | JetBrains 的 agentic IDE，自述「越用越好」 | +7.5K | 本月编码 Agent 赛道的主角是「周边」，不是 IDE | 用 JetBrains 全家桶的团队值得试 |
| **ruvnet/RuView** | 把普通 WiFi 信号变成实时空间感知、生命体征监测与存在检测 | +6.0K | 与 Agent 工程链路隔得远 | 五月榜老面孔，当时的判词照旧：Beta 别上生产 |
| **backnotprop/plannotator** | 让人留在循环里、压得住 Agent 的工作区 | +5.1K | 「管多个 Agent」这一类八月已由 orca / openwork 占位 | 带团队管 Agent 的人可以看 |
| **elie222/rakazo** | 开源 Grok Bot 替代品，自选模型和沙箱 | +4.3K | 与 OpenMausBot 同类 | 卖点是「沙箱自己选」，和 OpenMausBot 二选一 |
| **anthropics/claude-cookbooks / anthropics/prompt-eng-interactive-tutorial / langchain-ai/rag-from-scratch** | 官方组织出的教程仓：Claude 的 notebook 与配方、Anthropic 交互式 Prompt 工程教程、LangChain 的 RAG 从零教程 | +1.5K / +1.0K / +0.6K | 学习类，不是工具 | 想补底子的人看这三份就够，它们是官方文档的配套 |

> 上表的判断依据：月增与简介来自 2026-11-24 trending 快照；「我的判断」一列是机制推断，不是实测。jupyter-notebook 路这个月有 20 个项目上榜，多数是个人教程与课程仓库，不属于可核验的官方文档，本栏不点名、不入选。

---

## 上手前自查

本期没给安装命令，所以装之前请自己把三件事核一遍：

```bash
# ① 看当月 trending（浏览器直开）：github.com/trending?since=monthly
# ② 逐项核验（星数 / License / 简介当场拉，不信转述）：
gh repo view <owner>/<repo> --json stargazerCount,licenseInfo,description
# ③ 按语言分路交叉：github.com/trending/javascript?since=monthly
# ④ 三项都核过了，再拉代码：
git clone https://github.com/<owner>/<repo>.git
```

读结果的办法：`licenseInfo` 为空、或者不是标准协议名，就去读仓库根目录的 LICENSE 原文；`description` 和媒体上的说法对不上，以仓库为准。skill 类项目，八月榜核验过一个统一安装器的用法——`npx skills add <owner>/<repo> --global --all --copy`；十一月的各仓库是否支持它，以各自 README 为准。

---

## 滚动更新机制：这档栏目怎么维护

> 原「下期预告 9 月榜」改为本节——月榜类内容改为**不定期滚动更新**：有值得单说的月份信号就增补，不为凑期数硬写。

**节奏**。不按月硬出。触发条件只有一个：当月 trending 里出现了前几期没有的结构性信号——十一月期的触发点，就是 skill 类项目包揽月增前列，同时冒出了专门的安全扫描器。新一期写成后，上一期整体降为历史存档：数字、安装命令不回改，只做事实与表述纠错，并在存档开头写明「哪天核的、本期动没动」。

**信源**。正文只认三类官方来源，缺一类就降级处理：

| 信源 | 拿什么 | 缺了怎么办 |
|---|---|---|
| github.com/trending（`since=monthly`，八路语言） | 谁在上榜、月增约数 | 没有它就没有本期 |
| GitHub 官方 API / `gh` 命令行 | 总 Star、License、仓库是否还在 | 缺了就在表里标「待核」，不估、不抄二手数字 |
| 各项目自己的 GitHub 仓库与 README | 安装命令、适用边界、坑位 | 缺了就不给安装命令，坑位标明「由机制推导」 |

榜单之外的热度、口碑、解读，一律不进正文，也不作为入选依据。

**纪律提醒**（与开头三条一脉相承）：trending 的瞬时星数只说明「这个月被看见」，**入选判断永远要落到 README 可核验的「能不能用」**——License 缺失、无安装命令、README 与代码不符的，热度再高也只进「值得关注」。自查命令见上文「上手前自查」。

**官方信源的结构性信号（2026-11-17 核实，2026-11-24 复核时未重核）**：GitHub 官方年度报告 Octoverse 2026（2026-10-28 发布，github.blog）给出的方向性结论是——**开发者正在「与 agents 一起构建」**：全平台约四分之一的仓库提及 AI，其中约 9% 出现了 **agent 打开的 PR**（各行业最高），Agent 从「帮你写代码的工具」变成「仓库里的活跃贡献者」。十一月期的数据给它补了一个注脚：Agent 要能开 PR，前提是有地方跑、有手可用、装上的 skill 靠得住——恰好对应本期三条主线。

---

## 历史存档：2026 年 8 月榜（八语言月榜 50+ 进 10）

> 以下为 2026-08-27 整理时的时点数据（星数、月增不再更新），保留作趋势参照；安装命令与 License 为当日核验值，2026-11-24 复核时未重核（唯一例外见文末续注）。本期对存档只做了事实与表述纠错，技术内容未动。

### 八月怎么筛的

先说人话：看月榜不是看热闹，是想知道「这个月大家都在用啥、值不值得我也试」。八月那期 GitHub 月榜增量最猛的项目，清一色是「帮你管一堆 Agent」的东西——不是单个工具在涨，是整套工作方式在成型。当时怎么筛的，三条：

1. **看热度，但不唯增速**：Agent 方向月增第一的 `stablyai/orca`（+25.1K）直接入选；`openai/codex` 星数基数最大照样进——榜单看的是「这个月谁在被真实使用」，不看情怀。全语言月榜真正的增速最高是路由聚合类 `OmniRoute`（+25.8K），因属「免费 AI 网关」灰色地带（与五月 9router 同类）不入选，进「值得关注」。
2. **同类只选一个**：记忆底座赛道 `TencentCloud/TencentDB-Agent-Memory`（+15.5K）撞上 `volcengine/OpenViking`，留了更通用、增速更稳的后者；终端编码代理 `DeepSeek-Reasonix`、`oh-my-pi` 让位给官方主流，进「值得关注」名单。
3. **得真能用**：License 缺失或自定义协议的项目可以上榜但必须标出来（如 openwork），读者自行评估商用风险。

当时还有一点诚实声明，照录：**「亲测长跑」模式在八月那期停了一停**——月榜的价值在时效，等把四个项目各跑一个月，热点早翻篇了。八月改为「官网核验制」：数字、命令、License 全部当场核验，判断部分明确标注依据是官方 README 还是我的推断。五月亲测的四件套结论沉淀在下面的五月存档里，还不过时的照旧能用。

### 八月 Top10 总览表

> 星数为 2026-08-27 抓取的瞬时值；「+/mo」为 GitHub Trending 月度增量（截至 08-27）。

| 项目 | 一句话定位 | Star | 本月增 | License | 链接 |
|---|---|---|---|---|---|
| **openai/codex** | OpenAI 官方终端编码代理 | 119.0K | +17.8K | Apache-2.0 | https://github.com/openai/codex |
| **earendil-works/pi** | 统一 LLM API + agent loop + TUI + CLI 的 Agent 工具箱 | 98.0K | +20.2K | MIT | https://github.com/earendil-works/pi |
| **usestrix/strix** | 自主渗透测试安全 Agent | 58.6K | +14.4K | Apache-2.0 | https://github.com/usestrix/strix |
| **stablyai/orca** | 并行 Agent 舰队的「驾驶舱」（ADE），Agent 方向月增第一 | 54.6K | +25.1K | MIT | https://github.com/stablyai/orca |
| **bojieli/ai-agent-book** | 开源 Agent 教材：正文 + PDF + 逐章代码 | 42.6K | +22.1K | Apache-2.0 | https://github.com/bojieli/ai-agent-book |
| **volcengine/OpenViking** | 自进化「上下文数据库」：Memory / RAG / Skills 三合一 | 33.7K | +6.4K | AGPL-3.0 | https://github.com/volcengine/OpenViking |
| **zhaoxuya520/reverse-skill** | 逆向 / 授权渗透的 Skill 路由包 | 29.7K | +20.8K | MIT | https://github.com/zhaoxuya520/reverse-skill |
| **ayghri/i-have-adhd** | 让编码代理结论前置、别铺垫废话的输出 Skill | 24.7K | +14.3K | MIT | https://github.com/ayghri/i-have-adhd |
| **different-ai/openwork** | 开源版 Claude Cowork（powered by opencode），自托管人机协作工作台 | 23.1K | +6.1K | 目录拆分：`ee/` 外 MIT，`ee/` 内 OpenWork EE License（源代码可得） | https://github.com/different-ai/openwork |
| **freestylefly/awesome-gpt-image-2** | GPT-Image2 工业级提示词模板库（530+ 案例），并提炼成 Skills | 22.0K | +12.1K | MIT | https://github.com/freestylefly/awesome-gpt-image-2 |

### 八月表 1：编码代理与驾驶舱（4 个）

解决的是同一个问题：一个人怎么同时指挥多个 AI 干活。区别在层次——codex 是「一个能打的兵」，pi 是「造兵工厂」，orca 是「排兵布阵的沙盘」，openwork 是「人和 AI 同一张办公桌」。

#### 上手（小白层：复制就能跑）

```bash
# codex：macOS / Linux 官方脚本安装（Windows 用官方 install.ps1，另有 npm / brew 装法）
curl -fsSL https://chatgpt.com/codex/install.sh | sh
codex

# pi：npm 包安装（迭代很快，以仓库 README 为准）
npm install -g @earendil-works/pi-coding-agent

# orca：macOS Homebrew 装 App（桌面版也可直接下 onorca.dev/download）
brew install --cask stablyai/orca/orca
```

openwork 的官方推荐姿势是把安装这件事交给你的 AI 代理：

```text
Install OpenWork on my computer, set up my first workspace, and open it ready to use.
Follow the steps in https://openworklabs.com/start.md
```

已有 Claude Code / Codex 的话，可以直接把它挂成 MCP 用：

```bash
claude mcp add --transport http openwork https://api.openworklabs.com/mcp/agent
codex mcp add openwork --url https://api.openworklabs.com/mcp/agent
```

#### 进阶组合与适用人

| 项目 | 为什么值得关注 | 适合谁 |
|---|---|---|
| **openai/codex** | OpenAI 官方出品、Rust 写的轻量终端代理，Apache-2.0；和 Claude Code 构成「双引擎日常机」的最常见搭配 | 所有写代码的人，默认装一个 |
| **earendil-works/pi** | 把 Agent 拆成了可拼装的零件：统一多厂商 LLM API（pi-ai）、agent 运行时（agent-core）、TUI 库、成品 CLI 四件套都在一个 monorepo 里，npm 包互相独立 | 想理解 / 自研 Agent 内核的工程师 |
| **stablyai/orca** | 定位是 Agent 并行舰队的「ADE」（套用 IDE 的命名思路——给 Agent 跑活用的开发环境）：用你自己的订阅同时驾驶多个编码代理，桌面端之外还有 headless VPS 方案 | 同时开 3 个以上会话的重度用户 |
| **different-ai/openwork** | 官方一句话就是「The open-source alternative to Claude Cowork」，底层由 opencode 驱动，主打自托管 | 想把「AI 协作工作台」部署在自己机器上的团队 |

#### 坑位（资深层）

| 项目 | 注意点 |
|---|---|
| **openai/codex** | curl 脚本 / npm / brew 三种装法选一种，混装容易版本互相覆盖；需要 ChatGPT 登录或 API key（以官方文档为准） |
| **earendil-works/pi** | 生态比 Claude Code / OpenCode 年轻，provider 配置要自己动手；monorepo 里按需装子包，别整套 clone |
| **stablyai/orca** | 并行跑 N 个代理就是 N 倍 Token——「用你自己的订阅」意味着额度全算你头上，先算账再开舰队 |
| **different-ai/openwork** | License 是目录拆分：`ee/` 外 MIT，`ee/` 内 OpenWork EE License（源代码可得，非 OSI 开源，2026-08-27 核实），商用前自查 `ee/` 条款；MCP 接入走云端 api.openworklabs.com，纯内网诉求先核对架构 |

### 八月表 2：上下文底座与安全（4 个）

两类在八月同时爆发：一类给 Agent 建「长期大脑」，一类给 Agent 配「授权保安」。共同点是都尊重边界——记忆要想清楚数据流向，渗透只碰授权资产。

#### 上手（小白层）

```bash
# OpenViking：Python 3.10+，三步起服务
pip install openviking --upgrade
openviking-server init      # 交互式向导：配 provider、生成 ~/.openviking/ov.conf
openviking-server doctor    # 校验配置
openviking-server           # 启动（后台运行方式见 README）

# strix：一行装，首次运行自动拉 Docker 沙箱镜像
curl -sSL https://strix.ai/install | bash
export STRIX_LLM="openai/gpt-5.4"
export LLM_API_KEY="your-api-key"
strix --target ./app-directory

# reverse-skill：克隆后按平台刷新工具索引（macOS / Linux；Kali 用 kali/scripts/）
git clone https://github.com/zhaoxuya520/reverse-skill.git
cd reverse-skill && bash skills/scripts/refresh-tool-index.sh
```

i-have-adhd 官方推荐也是「让代理自己装」：

```text
Install the i-have-adhd skill/plugin from https://github.com/ayghri/i-have-adhd,
refer to the repo's AGENTS.md for instructions.
```

#### 进阶组合与适用人

| 项目 | 为什么值得关注 | 适合谁 |
|---|---|---|
| **volcengine/OpenViking** | 火山引擎开源，自我定位直接叫「Context Database」：把记忆、知识 RAG、Skills 统一成一个自进化的上下文库；init 向导支持火山引擎 / OpenAI / Codex OAuth / Kimi / GLM 等 provider | 要给 Agent 建统一上下文层的团队；注意 AGPL-3.0 传染性 |
| **usestrix/strix** | 半自主渗透测试 Agent：给个目标目录就能自动发现漏洞并给修复建议，结果落在 strix_runs/ 目录 | 安全工程师、上线前自检的研发 |
| **zhaoxuya520/reverse-skill** | 「Skill 路由包」思路：根据任务自动选择 jadx / apktool / Frida 等工具链，还能按需引导装载工具环境，支持 Claude Code / Codex / Cursor / OpenCode 多客户端 | 逆向工程师、甲方安全审计 |
| **ayghri/i-have-adhd** | 一个 skill 就治「答案埋在第三段」的通病：行动优先、步骤编号、砍掉客套话尾巴 | 所有嫌 AI 废话多的人，装它零成本 |

#### 坑位（资深层）

| 项目 | 注意点 |
|---|---|
| **volcengine/OpenViking** | AGPL-3.0：SaaS 化使用前让法务过一遍；上下文索引要等语义处理完成，批量灌资源时留意异步状态 |
| **usestrix/strix** | 只扫自有或已获授权资产，越界即违法；沙箱镜像下载需要外网和 Docker 环境 |
| **zhaoxuya520/reverse-skill** | 工具链重（JDK + Node 22.12+ + Python 3），首次配置有耐心；忘记跑 refresh-tool-index 会路由不到工具 |
| **ayghri/i-have-adhd** | 改的是输出风格不是模型能力；团队多人各自装不同风格 skill 会产出格式打架，先统一规范 |

### 八月表 3：学习与内容工程（2 个）

一个补脑子，一个补手艺：前者把 Agent 工程的知识体系从头讲到尾还带可跑代码，后者把「调教生图模型」从玄学变成有模板库的工程活。

#### 上手与要点

```bash
# ai-agent-book：按章锁版本安装依赖，编译 PDF
git clone https://github.com/bojieli/ai-agent-book && cd ai-agent-book
uv sync --locked --extra ch1       # 按章替换 chN，uv.lock 保证环境可复现
cd book && bash build_pdf.sh       # 编译 PDF 版

# awesome-gpt-image-2：整库技能一次装齐
npx skills add freestylefly/awesome-gpt-image-2 --global --all --copy
```

#### 进阶组合与适用人

| 项目 | 为什么值得关注 | 适合谁 |
|---|---|---|
| **bojieli/ai-agent-book** | 月增 +22.1K 的开源教材（Apache-2.0）：章节正文、编译 PDF、逐章配套代码全部在库里，依赖按章拆分（chN）粒度刚好 | 想系统补 Agent 工程底子的人 |
| **freestylefly/awesome-gpt-image-2** | 530+ 案例逆向出来的工业级提示词模板库（MIT），且把套路提炼成了可直接装的 Skills，支持指定 agent 安装 | 做内容生产、电商图、UI 草图的运营与设计 |

#### 坑位（资深层）

| 项目 | 注意点 |
|---|---|
| **bojieli/ai-agent-book** | 示例按章装 extra 即可，别全量拉依赖 |
| **freestylefly/awesome-gpt-image-2** | 模板深度绑定 GPT-Image2 生图链路，换模型要重新校准 |

### 八月读出的三条主线

1. **驾驶舱层成型**：`orca`（+25.1K）管并行舰队、`openwork` 做开源自托管工作台、`pi` 把 Agent 内核拆成积木——单 CLI 单窗口的时代结束了，「同时指挥多个代理」开始成为一个正式的工作形态。
2. **Skills 生态从明星单品走向垂直行业**：五月还是行为铁律类 skills 打头阵，八月已经是 `reverse-skill`（渗透逆向）、`awesome-gpt-image-2`（生图工程）这种垂直深水区选手冲榜——skill 正在变成 AI 时代的「插件市场」。
3. **上下文工程卷成「数据库」**：`OpenViking` 直接以 Context Database 自居，Memory / RAG / Skills 三合一是明确的信号——省 Token 的小插件正在长大成常驻的基础设施组件。对照五月榜里的 `agentmemory`，同一赛道半年换了一代形态。

> 三个月后再看这三条，各自往前走了一步：驾驶舱长成了执行面（遥控、Computer Use、沙箱），Skills 长出了安全配套（审计 skill 与扫描器），上下文从「存」转向「压」——见上文十一月期的三条主线。

![八月 Agent 工具栈六层平台](../assets/agent-toolstack-layers.png)

*图：八月 Agent 工具栈六层平台——执行、内核、驾驶舱、工作台、上下文、纪律，一层一个代表项目、一层一句八月信号。*

### 八月一句话收束

八月榜单的核心信号：**Agent 工具栈正在从「单点神器」长成「分层平台」**——执行层（codex）、内核层（pi）、驾驶舱（orca）、工作台（openwork）、上下文层（OpenViking）、纪律层（skills 双星）。挑你最缺的那一层装上，其余的等它们自己卷完再抄作业。

### 八月值得关注（没进 Top10，但值得盯）

三个「差一点」和一个「看着绕行」：

| 项目 | 一句话定位 | Star / 本月增（2026-08-27） | 为什么没进 Top10 | 我的判断 |
|---|---|---|---|---|
| **TencentCloud/TencentDB-Agent-Memory** | 团队级记忆中枢：对话 / 文档 / 代码沉淀成 Chat Memory / Skill / LLM-Wiki / Code-Graph 四类资产 | 24.8K / +15.5K（MIT） | 记忆底座赛道撞上 OpenViking，同类只留一个 | 腾讯云出手，`Chat Memory + Skill` 的团队共享视角是它独一份；个人用 OpenViking 够，团队协作可以看它 |
| **diegosouzapw/OmniRoute** | 免费 MIT AI 网关：一个端点接 350 家 provider（90+ 免费）、1200+ 模型，自动 fallback + 压缩 | 56.5K / +25.8K（MIT） | 免费路由聚合类，和五月 9router 同类，合规风险自行评估 | 全语言月榜增速最高（比 orca 还高）；免费额度是真香，但「免费聚合」的稳定性和数据流向要自己掂量 |
| **esengine/DeepSeek-Reasonix** | DeepSeek 原生终端编码代理，围绕 prefix-cache（前缀缓存：重复的提示词前缀命中缓存即可省掉重复计算与计费）优化长会话成本（官方披露单日 99.82% 缓存命中，成本从 ~$61 压到 ~$12） | 约 16K–35K（区间约数，以仓库为准；MIT，社区项目，非 DeepSeek 官方） | 终端编码代理让位给 openai/codex 官方主流 | 想用 DeepSeek 当主力还心疼 Token 的，这个专门解决「长会话烧钱」；数据口径见 [官方 README](https://github.com/esengine/DeepSeek-Reasonix)，2026-08-27 核验 |
| **can1357/oh-my-pi** | 终端编码 Agent：hash 锚定编辑（以内容哈希定位待改代码、只重算有改动的位置）、LSP、浏览器、子代理，主打「改一行算一行」 | ~25K（以仓库为准） | 同上，官方主流更稳 | 和 pi 生态同源的新秀，迭代快但生态浅，尝鲜可以 |

> 判断依据：TencentDB / OmniRoute / DeepSeek-Reasonix 三条来自 2026-08-27 官网 README 核验；oh-my-pi 星数为约数，以仓库为准。

**八月榜项目的现状续注（2026-11-24）**：十个项目里只有 `openai/codex` 被本轮的 GitHub 官方 API 仓库快照覆盖——约 136.3K Star / 21.6K Fork，Apache-2.0，状态活跃，最近推送 2026-11-24（八月榜时为 119.0K）。其余九个本轮未覆盖，现状未复核。

---

## 历史存档：2026 年 5 月榜（17 进 10）

> 以下为 2026 年 5 月整理时的时点数据（星数不再更新），保留作趋势参照。

| 项目 | 一句话定位 | Star / 月增（2026-05） | 当时判词 |
|---|---|---|---|
| 四铁律编码 skills 集（仓库带个人署名，按栏目规范不点名） | 四条编码铁律塞进 CLAUDE.md 的 skills 集 | 166.3K / +61.0K | 投入产出比全场第一 |
| skills | TS 工程技能库（TDD / 调试 / PR 流程） | 115.7K / +61.5K | 当月增速第一，勿一口气全装 |
| Understand-Anything | 代码库扫成可交互知识图谱 | 50.6K / +39.6K | 新人 onboarding / 架构白板 |
| codegraph | 本地代码导航，Agent 少烧 Token | 38.6K / +37.1K | 工具调用次数近半下降 |
| CodeWhale | Rust 终端 Agent，宪法治理 | 36.8K / +35.4K | YOLO 模式慎用 |
| academic-research-skills | 44 个 Agent 的学术全流程 Skill 链 | 26.5K / +22.2K | 反 AI 谄媚设计有想法 |
| agentmemory | 4 层记忆巩固 + 混合检索跨会话记忆 | 20.8K / +18.6K | 省 92% 上下文 Token |
| RuView | WiFi 信号空间感知（无摄像头） | 70.3K / +19.4K | Beta 别上生产 |
| MoneyPrinterTurbo | 全自动短视频流水线 | 78.4K / +21.5K | 内容自动化最成熟 |
| ai-engineering-from-scratch | 503 节 AI 工程系统课 | 27.6K / +21.2K | 补底子，从调 API 到造产品 |

**亲测四件套的沉淀结论**（当时实测，方法仍可用）：四铁律 skills 集改一行配置即可见效，「手术式修改」是真的；`codegraph` 在 1619 文件的 IM 项目上把 30 分钟会话的工具调用从 47 次压到 18 次（官方基准 -57% Token / -62% 工具调用）；`Understand-Anything` 约 10 分钟扫出 13 层架构 / 2000+ 节点的可交互图谱；`agentmemory` 以 BM25 + 向量 + 知识图谱 RRF（Reciprocal Rank Fusion，倒数排名融合：多路检索结果按排名倒数加权融合）融合实现跨会话记忆，宣称检索 R@5 达 95.2%（口径见官方 README，2026-08-27 核验）。三者互补：codegraph 管 AI 导航、Understand-Anything 给人看全局、agentmemory 解决失忆。

**当期项目的现状续注（2026-08-27 核实）**：四铁律 skills 集已涨至约 207.8K，codegraph 约 68.3K，Understand-Anything 约 80.7K，agentmemory 约 27.6K——四件套全部存活且活跃，结论仍然成立（各数口径见官方 README，2026-08-27 核验）。

**当期「未入选」四项的后续**：anthropics 金融行业工具集现约 34.5K；UI-TARS-desktop 现约 38.7K；easy-vibe 本次已在 GitHub 查无此仓（疑似更名或下架）；9router 本轮未能定位到公开仓库地址。另：微软 AI 通识课 AI-For-Beginners 八月月增 +14.5K（总 67.2K）依然坚挺，内容偏入门故未进前十。

---

## 参考来源

- GitHub Trending 月榜（八路语言，`since=monthly`）：https://github.com/trending?since=monthly ，抓取于 2026-11-24（十一月期）；2026-08-27（八月榜，已存档）。
- GitHub 官方 API（repos 端点）仓库快照：总 Star 与许可证，抓取于 2026-11-24。
- 各项目 GitHub 官方仓库与 README（链接见正文各表）：八月榜项目核实于 2026-08-27；十一月期项目数据截至 2026-11-24。
- GitHub 官方博客 Octoverse 2026：https://github.blog ，2026-10-28 发布，2026-11-17 核实。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
