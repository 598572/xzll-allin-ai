# GitHub 月榜盘点：2026 年 8 月（八语言月榜 50+ 进 10）

> 📌 **栏目机制（2026-11-17 起）**：本栏目为滚动更新型内容，**每期数据截止日以篇首标注为准**——本期正文数据截止 **2026-08-27**，Star 数为当日瞬时值；阅读时请注意时效，最新趋势见文末「滚动更新」一节。栏目每期沿用同一套方法：trending 全语言扫描 → 逐项对照各项目 GitHub 主页核验（数字/命令/License）→ 三条筛选纪律（看热度不唯增速 / 同类只选一个 / 得真能用）。

> **数据来源与方法（2026-08-27 核实）**：本期基于 github.com/trending 月榜，扫了 all / python / typescript / go / rust / jupyter-notebook / c++ / java 八路语言的全部上榜位（去重、剔除 sponsor 页面噪音后 50+ 个项目）；所有星数、月增、License、安装命令均于 2026-08-27 对照各项目 GitHub 主页与官方 README 逐一核验。

---

## 作者观点：这个月怎么筛的

先说人话：看月榜不是看热闹，是想知道“这个月大家都在用啥、值不值得我也试”。这期 GitHub 月榜增量最猛的项目，清一色是“帮你管一堆 Agent”的东西——不是单个工具在涨，是整套工作方式在成型。下面怎么筛的，沿用三期不变的三条：

1. **看热度，但不唯增速**：Agent 方向月增第一的 `stablyai/orca`（+25.1K）直接入选；`openai/codex` 星数基数最大照样进——榜单看的是“这个月谁在被真实使用”，不看情怀。全语言月榜真正的增速最高是路由聚合类 `OmniRoute`（+25.8K），因属“免费 AI 网关”灰色地带（与五月 9router 同类）不入选，进文末“值得关注”。
2. **同类只选一个**：记忆底座赛道 `TencentCloud/TencentDB-Agent-Memory`（+15.5K）撞上 `volcengine/OpenViking`，留了更通用、增速更稳的后者；终端编码代理 `DeepSeek-Reasonix`、`oh-my-pi` 让位给官方主流，进“值得关注”名单（见文末）。
3. **得真能用**：License 缺失或自定义协议的项目可以上榜但必须标出来（如 openwork），读者自行评估商用风险。

一点诚实声明：**上一期的“亲测长跑”模式这期停一停**——月榜的价值在时效，等作者把四个项目各跑一个月，热点早翻篇了。本期改为“官网核验制”：数字、命令、License 全部当场核验，判断部分明确标注依据是官方 README 还是社区口碑。上期亲测的四件套结论沉淀在文末历史存档里，还不过时的照旧能用。

---

## Top10 总览表

> 星数为 2026-08-27 抓取的瞬时值；“+/mo” 为 GitHub Trending 月度增量（截至 08-27）。

| 项目 | 一句话定位 | Star | 本月增 | License | 链接 |
|---|---|---|---|---|---|
| **openai/codex** | OpenAI 官方终端编码代理 | 119.0K | +17.8K | Apache-2.0 | https://github.com/openai/codex |
| **earendil-works/pi** | 统一 LLM API + agent loop + TUI + CLI 的 Agent 工具箱 | 98.0K | +20.2K | MIT | https://github.com/earendil-works/pi |
| **usestrix/strix** | 自主渗透测试安全 Agent | 58.6K | +14.4K | Apache-2.0 | https://github.com/usestrix/strix |
| **stablyai/orca** | 并行 Agent 舰队的“驾驶舱”（ADE），Agent 方向月增第一 | 54.6K | +25.1K | MIT | https://github.com/stablyai/orca |
| **bojieli/ai-agent-book** | 开源 Agent 教材：正文 + PDF + 逐章代码 | 42.6K | +22.1K | Apache-2.0 | https://github.com/bojieli/ai-agent-book |
| **volcengine/OpenViking** | 自进化“上下文数据库”：Memory / RAG / Skills 三合一 | 33.7K | +6.4K | AGPL-3.0 | https://github.com/volcengine/OpenViking |
| **zhaoxuya520/reverse-skill** | 逆向 / 授权渗透的 Skill 路由包 | 29.7K | +20.8K | MIT | https://github.com/zhaoxuya520/reverse-skill |
| **ayghri/i-have-adhd** | 让编码代理结论前置、别铺垫废话的输出 Skill | 24.7K | +14.3K | MIT | https://github.com/ayghri/i-have-adhd |
| **different-ai/openwork** | 开源版 Claude Cowork（powered by opencode），自托管人机协作工作台 | 23.1K | +6.1K | 目录拆分：`ee/` 外 MIT，`ee/` 内 OpenWork EE License（源代码可得） | https://github.com/different-ai/openwork |
| **freestylefly/awesome-gpt-image-2** | GPT-Image2 工业级提示词模板库（530+ 案例），并提炼成 Skills | 22.0K | +12.1K | MIT | https://github.com/freestylefly/awesome-gpt-image-2 |

---

## 表 1：编码代理与驾驶舱（4 个）

解决的是同一个问题：一个人怎么同时指挥多个 AI 干活。区别在层次——codex 是“一个能打的兵”，pi 是“造兵工厂”，orca 是“排兵布阵的沙盘”，openwork 是“人和 AI 同一张办公桌”。

### 上手（小白层：复制就能跑）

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

### 进阶组合与适用人

| 项目 | 为什么值得关注 | 适合谁 |
|---|---|---|
| **openai/codex** | OpenAI 官方出品、Rust 写的轻量终端代理，Apache-2.0；和 Claude Code 构成“双引擎日常机”的最常见搭配 | 所有写代码的人，默认装一个 |
| **earendil-works/pi** | 把 Agent 拆成了可拼装的零件：统一多厂商 LLM API（pi-ai）、agent 运行时（agent-core）、TUI 库、成品 CLI 四件套都在一个 monorepo 里，npm 包互相独立 | 想理解/自研 Agent 内核的工程师 |
| **stablyai/orca** | 定位是 Agent 并行舰队的“ADE”（套用 IDE 的命名思路——给 Agent 跑活用的开发环境）：用你自己的订阅同时驾驶多个编码代理，桌面端之外还有 headless VPS 方案 | 同时开 3 个以上会话的重度用户 |
| **different-ai/openwork** | 官方一句话就是“The open-source alternative to Claude Cowork”，底层由 opencode 驱动，主打自托管 | 想把“AI 协作工作台”部署在自己机器上的团队 |

### 坑位（资深层）

| 项目 | 注意点 |
|---|---|
| **openai/codex** | curl 脚本 / npm / brew 三种装法选一种，混装容易版本互相覆盖；需要 ChatGPT 登录或 API key（以官方文档为准） |
| **earendil-works/pi** | 生态比 Claude Code / OpenCode 年轻，provider 配置要自己动手；monorepo 里按需装子包，别整套 clone |
| **stablyai/orca** | 并行跑 N 个代理就是 N 倍 Token——“用你自己的订阅”意味着额度全算你头上，先算账再开舰队 |
| **different-ai/openwork** | License 是目录拆分：`ee/` 外 MIT，`ee/` 内 OpenWork EE License（源代码可得，非 OSI 开源，2026-08-27 核实），商用前自查 `ee/` 条款；MCP 接入走云端 api.openworklabs.com，纯内网诉求先核对架构 |

---

## 表 2：上下文底座与安全（4 个）

两类在八月同时爆发：一类给 Agent 建“长期大脑”，一类给 Agent 配“授权保安”。共同点是都尊重边界——记忆要想清楚数据流向，渗透只碰授权资产。

### 上手（小白层）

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

i-have-adhd 官方推荐也是“让代理自己装”：

```text
Install the i-have-adhd skill/plugin from https://github.com/ayghri/i-have-adhd,
refer to the repo's AGENTS.md for instructions.
```

### 进阶组合与适用人

| 项目 | 为什么值得关注 | 适合谁 |
|---|---|---|
| **volcengine/OpenViking** | 火山引擎开源，自我定位直接叫“Context Database”：把记忆、知识 RAG、Skills 统一成一个自进化的上下文库；init 向导支持火山引擎 / OpenAI / Codex OAuth / Kimi / GLM 等 provider | 要给 Agent 建统一上下文层的团队；注意 AGPL-3.0 传染性 |
| **usestrix/strix** | 半自主渗透测试 Agent：给个目标目录就能自动发现漏洞并给修复建议，结果落在 strix_runs/ 目录 | 安全工程师、上线前自检的研发 |
| **zhaoxuya520/reverse-skill** | “Skill 路由包”思路：根据任务自动选择 jadx / apktool / Frida 等工具链，还能按需引导装载工具环境，支持 Claude Code / Codex / Cursor / OpenCode 多客户端 | 逆向工程师、甲方安全审计 |
| **ayghri/i-have-adhd** | 一个 skill 就治“答案埋在第三段”的通病：行动优先、步骤编号、砍掉客套话尾巴 | 所有嫌 AI 废话多的人，装它零成本 |

### 坑位（资深层）

| 项目 | 注意点 |
|---|---|
| **volcengine/OpenViking** | AGPL-3.0：SaaS 化使用前让法务过一遍；上下文索引要等语义处理完成，批量灌资源时留意异步状态 |
| **usestrix/strix** | 只扫自有或已获授权资产，越界即违法；沙箱镜像下载需要外网和 Docker 环境 |
| **zhaoxuya520/reverse-skill** | 工具链重（JDK + Node 22.12+ + Python 3），首次配置有耐心；忘记跑 refresh-tool-index 会路由不到工具 |
| **ayghri/i-have-adhd** | 改的是输出风格不是模型能力；团队多人各自装不同风格 skill 会产出格式打架，先统一规范 |

---

## 表 3：学习与内容工程（2 个）

一个补脑子，一个补手艺：前者把 Agent 工程的知识体系从头讲到尾还带可跑代码，后者把“调教生图模型”从玄学变成有模板库的工程活。

### 上手与要点

```bash
# ai-agent-book：按章锁版本安装依赖，编译 PDF
git clone https://github.com/bojieli/ai-agent-book && cd ai-agent-book
uv sync --locked --extra ch1       # 按章替换 chN，uv.lock 保证环境可复现
cd book && bash build_pdf.sh       # 编译 PDF 版

# awesome-gpt-image-2：整库技能一次装齐
npx skills add freestylefly/awesome-gpt-image-2 --global --all --copy
```

### 进阶组合与适用人

| 项目 | 为什么值得关注 | 适合谁 |
|---|---|---|
| **bojieli/ai-agent-book** | 月增 +22.1K 的开源教材（Apache-2.0）：章节正文、编译 PDF、逐章配套代码全部在库里，依赖按章拆分（chN）粒度刚好 | 想系统补 Agent 工程底子的人；纸书读者的电子补充 |
| **freestylefly/awesome-gpt-image-2** | 530+ 案例逆向出来的工业级提示词模板库（MIT），且把套路提炼成了可直接装的 Skills，支持指定 agent 安装 | 做内容生产、电商图、UI 草图的运营与设计 |

### 坑位（资深层）

| 项目 | 注意点 |
|---|---|
| **bojieli/ai-agent-book** | 示例按章装 extra 即可，别全量拉依赖 |
| **freestylefly/awesome-gpt-image-2** | 模板深度绑定 GPT-Image2 生图链路，换模型要重新校准 |

---

## 作者读出的三条主线

1. **驾驶舱层成型**：`orca`（+25.1K）管并行舰队、`openwork` 做开源自托管工作台、`pi` 把 Agent 内核拆成积木——单 CLI 单窗口的时代结束了，“同时指挥多个代理”开始成为一个正式的工作形态。
2. **Skills 生态从明星单品走向垂直行业**：五月还是 `karpathy-skills` 这种行为铁律打头阵，八月已经是 `reverse-skill`（渗透逆向）、`awesome-gpt-image-2`（生图工程）这种垂直深水区选手冲榜——skill 正在变成 AI 时代的“插件市场”。
3. **上下文工程卷成“数据库”**：`OpenViking` 直接以 Context Database 自居，Memory / RAG / Skills 三合一是明确的信号——省 Token 的小插件正在长大成常驻的基础设施组件。对照五月榜里的 `agentmemory`，同一赛道半年换了一代形态。

---

![八月 Agent 工具栈六层平台](../assets/agent-toolstack-layers.png)

*图：八月 Agent 工具栈六层平台——执行、内核、驾驶舱、工作台、上下文、纪律，一层一个代表项目、一层一句八月信号。*

## 一句话收束

八月榜单的核心信号：**Agent 工具栈正在从“单点神器”长成“分层平台”**——执行层（codex）、内核层（pi）、驾驶舱（orca）、工作台（openwork）、上下文层（OpenViking）、纪律层（skills 双星）。挑你最缺的那一层装上，其余的等它们自己卷完再抄作业。

---

## 本月值得关注（没进 Top10，但值得盯）

三个“差一点”和一个“看着绕行”：

| 项目 | 一句话定位 | Star / 本月增（2026-08-27） | 为什么没进 Top10 | 我的判断 |
|---|---|---|---|---|
| **TencentCloud/TencentDB-Agent-Memory** | 团队级记忆中枢：对话 / 文档 / 代码沉淀成 Chat Memory / Skill / LLM-Wiki / Code-Graph 四类资产 | 24.8K / +15.5K（MIT） | 记忆底座赛道撞上 OpenViking，同类只留一个 | 腾讯云出手，`Chat Memory + Skill` 的团队共享视角是它独一份；个人用 OpenViking 够，团队协作可以看它 |
| **diegosouzapw/OmniRoute** | 免费 MIT AI 网关：一个端点接 350 家 provider（90+ 免费）、1200+ 模型，自动 fallback + 压缩 | 56.5K / +25.8K（MIT） | 免费路由聚合类，和五月 9router 同类，合规风险自行评估 | 全语言月榜增速最高（比 orca 还高）；免费额度是真香，但“免费聚合”的稳定性和数据流向要自己掂量 |
| **esengine/DeepSeek-Reasonix** | DeepSeek 原生终端编码代理，围绕 prefix-cache（前缀缓存：重复的提示词前缀命中缓存即可省掉重复计算与计费）优化长会话成本（官方披露单日 99.82% 缓存命中，成本从 ~$61 压到 ~$12） | 多源约 16K–35K（MIT，第三方社区项目，非 DeepSeek 官方） | 终端编码代理让位给 openai/codex 官方主流 | 想用 DeepSeek 当主力还心疼 Token 的，这个专门解决“长会话烧钱”；数据口径见 [官方 README](https://github.com/esengine/DeepSeek-Reasonix)，2026-08-27 核验 |
| **can1357/oh-my-pi** | 终端编码 Agent：hash 锚定编辑（以内容哈希定位待改代码、只重算有改动的位置）、LSP、浏览器、子代理，主打“改一行算一行” | ~25K（以仓库为准） | 同上，官方主流更稳 | 和 pi 生态同源的新秀，迭代快但生态浅，尝鲜可以 |

> 判断依据：TencentDB / OmniRoute / DeepSeek-Reasonix 三条来自 2026-08-27 官网 README 核验；oh-my-pi 星数为多源约数，以仓库为准。

---

## 历史存档：2026 年 5 月榜（17 进 10）

> 以下为 2026 年 5 月整理时的时点数据（星数不再更新），保留作趋势参照。

| 项目 | 一句话定位 | Star / 月增（2026-05） | 当时判词 |
|---|---|---|---|
| andrej-karpathy-skills | 四条编码铁律塞进 CLAUDE.md 的 skills 集 | 166.3K / +61.0K | 投入产出比全场第一 |
| skills | TS 工程技能库（TDD / 调试 / PR 流程） | 115.7K / +61.5K | 当月增速第一，勿一口气全装 |
| Understand-Anything | 代码库扫成可交互知识图谱 | 50.6K / +39.6K | 新人 onboarding / 架构白板 |
| codegraph | 本地代码导航，Agent 少烧 Token | 38.6K / +37.1K | 工具调用次数近半下降 |
| CodeWhale | Rust 终端 Agent，宪法治理 | 36.8K / +35.4K | YOLO 模式慎用 |
| academic-research-skills | 44 个 Agent 的学术全流程 Skill 链 | 26.5K / +22.2K | 反 AI 谄媚设计有想法 |
| agentmemory | 4 层记忆巩固 + 混合检索跨会话记忆 | 20.8K / +18.6K | 省 92% 上下文 Token |
| RuView | WiFi 信号空间感知（无摄像头） | 70.3K / +19.4K | Beta 别上生产 |
| MoneyPrinterTurbo | 全自动短视频流水线 | 78.4K / +21.5K | 内容自动化最成熟 |
| ai-engineering-from-scratch | 503 节 AI 工程系统课 | 27.6K / +21.2K | 补底子，从调 API 到造产品 |

**亲测四件套的沉淀结论**（当时实测，方法仍可用）：`andrej-karpathy-skills` 改一行配置即可见效，“手术式修改”是真的；`codegraph` 在 1619 文件的 IM 项目上把 30 分钟会话的工具调用从 47 次压到 18 次（官方基准 -57% Token / -62% 工具调用）；`Understand-Anything` 约 10 分钟扫出 13 层架构 / 2000+ 节点的可交互图谱；`agentmemory` 以 BM25 + 向量 + 知识图谱 RRF（Recursive Rank Fusion，多路检索结果加权融合）融合实现跨会话记忆，宣称检索 R@5 达 95.2%（口径见官方 README，2026-08-27 核验）。三者互补：codegraph 管 AI 导航、Understand-Anything 给人看全局、agentmemory 解决失忆。

**当期项目的现状续注（2026-08-27 核实）**：karpathy-skills 已涨至约 207.8K，codegraph 约 68.3K，Understand-Anything 约 80.7K，agentmemory 约 27.6K——四件套全部存活且活跃，结论仍然成立（各数口径见官方 README，2026-08-27 核验）。

**当期“未入选”四项的后续**：anthropics 金融行业工具集现约 34.5K；UI-TARS-desktop 现约 38.7K；easy-vibe 本次已在 GitHub 查无此仓（疑似更名或下架）；9router 本轮未能定位到公开仓库地址。另：微软 AI 通识课 AI-For-Beginners 八月月增 +14.5K（总 67.2K）依然坚挺，内容偏入门故未进前十。

---

## 滚动更新：2026-11 时点信号与自查方法（2026-11-17 增补）

> 原「下期预告 9 月榜」改为本节——月榜类内容改为**不定期滚动更新**：有值得单说的月份信号就增补，不为凑期数硬写。

**官方信源的结构性信号（2026-11-17 核实）**：GitHub 官方年度报告 Octoverse 2026（2026-10-28 发布，github.blog）给出的方向性结论与本栏 8 月榜读出的主线一致并更进一步——**开发者正在「与 agents 一起构建」**：全平台约四分之一的仓库提及 AI，其中约 9% 出现了 **agent 打开的 PR**（各行业最高），Agent 从「帮你写代码的工具」变成「仓库里的活跃贡献者」。这与 8 月榜的判断（驾驶舱、Skills 生态、上下文底座三条主线）互相印证——管 Agent、喂 Agent、给 Agent 记账的赛道还会继续涨。

**自查当月榜单的方法（栏目方法的公开版，读者可自己跑）**：

```bash
# ① 看当月 trending（浏览器直开）：github.com/trending?since=monthly
# ② 逐项核验的命令化版本（星数/License 当场拉，不信转述）：
gh repo view <owner>/<repo> --json stargazerCount,licenseInfo,description
# ③ 中文社区热度交叉：github.com/trending/javascript?since=monthly 按语言分路扫
```

纪律提醒（与本期开头三条一脉相承）：trending 的瞬时星数只说明「这个月被看见」，**入选判断永远要落到 README 可核验的「能不能用」**——License 缺失、无安装命令、README 与代码不符的，热度再高也只进「值得关注」。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
