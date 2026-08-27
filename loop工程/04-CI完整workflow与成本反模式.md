# CI 完整 workflow 与成本反模式

> 配合 [github-actions](https://code.claude.com/docs/en/github-actions) + [solutions.md](https://github.com/anthropics/claude-code-action/blob/main/docs/solutions.md) + [costs](https://code.claude.com/docs/en/costs) 核实，均于 2026-08-27 全量复核。
>
> 📍 本篇 = Loop Engineering **④ 连接器 MCP** + CI + **三大风险 / 四类故障模式**（3 个可跑 yaml + 成本工程 + 反模式决策表）。← 回总入口 [README](./README.md)（六要素框架）。

GitHub Actions 里跑 Claude Code 的完整实战（3 个可直接抄的 yaml）+ 长期跑怎么不烧钱 + 哪些场景别用 loop。Routines 的 trigger/API 见 [02-Routines与Desktop持久调度](./02-Routines与Desktop持久调度.md)，本篇聚焦 `claude -p` + GitHub Actions 这条路。

## ① 官方 action（anthropics/claude-code-action@v1 GA）

鉴权三选一：
- `anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}` —— Anthropic API，按 token 计费（CI 主流；组织级共享 secret 也用它，OAuth token 绑个人订阅）
- `claude_code_oauth_token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}` —— 走 Claude 订阅（Pro/Max/Team/Enterprise），本地 `claude setup-token` 生成，不消耗 API 额度
- **workload identity federation（零静态密钥）**：action 拿 workflow 的 GitHub OIDC token 去 Claude Console 服务账号换 API 权限——配 `anthropic_federation_rule_id` + `anthropic_organization_id`（可选 `anthropic_service_account_id` / `anthropic_workspace_id`），workflow 必须给 `id-token: write`。安全审查最认这条

走 Bedrock / Google Cloud Agent Platform / Microsoft Foundry 另设 `use_bedrock: "true"` / `use_vertex: "true"` / `use_foundry: "true"`，全部 OIDC 联邦认证。

常用 inputs（全表见官方 usage 文档）：

| input | 作用 |
|---|---|
| `prompt` | 纯文本或 skill 调用；**给了它 = automation mode 不等 @claude**，不给 = interactive mode 等 trigger phrase |
| `claude_args` | CLI 参数透传：`--max-turns 5`、`--model claude-sonnet-5`、`--allowedTools "..."`、`--mcp-config`、`--max-budget-usd` |
| `settings` | settings.json JSON 字符串或文件路径（放 `permissions.allow` 规则的正规入口） |
| `plugin_marketplaces` + `plugins` | 装插件，prompt 用 `/plugin-name:skill-name` 命名空间调用 |
| `github_token` | 默认不传则用 Claude GitHub App 身份操作 GitHub——想让 CI 在 Claude 的 commit 上继续跑就别传这个（见坑 2） |
| `trigger_phrase` | 自定义触发词，默认 `@claude` |

**mode 由「有没有 prompt input」决定，不是事件类型**：无 prompt → 等 issue/PR comment 里的 `@claude`（交互式）；有 prompt → 任何事件（含 schedule/workflow_dispatch/push）直接 automation mode 跑，结果默认进 workflow log 不发评论。两类模式都有前置安检：触发者要有 repo 写权限（豁免名单 `allowed_non_write_users` 需自带 github_token），且 bot 触发默认拒绝（白名单 `allowed_bots`）——**schedule 触发的归属人 = 最后改 workflow cron 的那个 user，是 bot 就得写进 `allowed_bots`**。

**最快安装**：CLI 里跑 `/install-github-app` → 装 Claude GitHub App + 建 secret + 推 workflow 分支开 PR 一步到位。要纯自动 PR review 还有免维护 workflow 的替代品：官方 [Code Review](https://code.claude.com/docs/en/code-review) 产品。

**进阶细节**（官网 github-actions 页 2026-08-27 口径）：
- **纯文本 prompt 默认零工具**：automation mode 下 Claude 没有 shell、没有 GitHub API——不写 `--allowedTools`（或 `settings` 里 `permissions.allow`）它只能干瞪眼；改用 skill 作 prompt 则自带 `allowed-tools` frontmatter 的工具授权
- **skill 作 prompt 要先 checkout**：`.claude/skills/` 里的 skill 必须把 `actions/checkout` 放在 action 步骤之前，否则 runner 上没有 skill 文件；插件 skill 用 `plugins` 装（格式 `plugin-name@marketplace-name`），prompt 写命名空间 `/plugin-name:skill-name`
- **交互模式触发面比想象宽**：不止 issue/PR 评论里的 `@claude`——PR review comment、新开 issue 的正文和标题都能触发
- **公仓 fork PR 拿不到 secrets**：GitHub 对 fork 触发的 run 隐藏 secrets，外部贡献者的 PR 上这套 review 直接静默跳过（属预期行为）
- **嫌 App 权限太大可自建**：Claude GitHub App 是全家桶权限（Actions/Checks/Discussions 等 11 项一次全授，GitHub 不让挑）；只要 CI 自动化的话，官方支持按 setup.md 建只含 Contents / Issues / Pull requests 三项的自定义 App
- **review workflow 从旧版升级**：v2.1.229 前 review 只写进 workflow log；重跑 `/install-github-app` 选「Update workflow file with latest version」，或手动往 claude.yml 加 `--comment` 参数和对应 `claude_args`
- **CI 成本两本账**：GitHub Actions minutes（runner 时长）+ API token；用 concurrency controls 限并行能同时压两头

## ② 三个完整可跑 workflow

### a. 夜间定时审查（schedule + direct prompt）

来源：[官方 solutions.md "Scheduled Repository Maintenance"](https://github.com/anthropics/claude-code-action/blob/main/docs/solutions.md)。

```yaml
name: Weekly Maintenance
on:
  schedule:
    - cron: "0 0 * * 0"   # 每周日凌晨（UTC）；schedule 只在默认分支生效
  workflow_dispatch:       # 手动触发（关键：cron 出问题用它验证）

jobs:
  maintenance:
    runs-on: ubuntu-latest
    permissions:
      contents: write
      issues: write
      pull-requests: write
      id-token: write       # OIDC
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 0    # 历史扫描需完整 git log
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          prompt: |
            执行每周仓库维护：
            1. 检查 package.json 过期依赖
            2. 跑 npm audit 扫漏洞
            3. 审查 90 天以上的 open issue
            4. 扫最近 commit 的 TODO
            把发现汇总成一个 GitHub issue。
          claude_args: |
            --allowedTools "Read,Bash(npm:*),Bash(gh issue:*),Bash(git:*)"
```

### b. PR 自动 review（pull_request + inline comment）

```yaml
name: Claude Auto Review
on:
  pull_request:
    types: [opened, synchronize]
jobs:
  review:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
      id-token: write
    steps:
      - uses: actions/checkout@v6
        with: { fetch-depth: 1 }
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          prompt: |
            审查这个 PR：代码质量、潜在 bug、安全、性能。
            顶层反馈用 `gh pr comment`；
            具体代码问题用 `mcp__github_inline_comment__create_inline_comment`（confirmed: true）。
          claude_args: |
            --allowedTools "mcp__github_inline_comment__create_inline_comment,Bash(gh pr comment:*),Bash(gh pr diff:*),Bash(gh pr view:*)"
```

> 公共仓库注意：fork 来源的 PR 触发的 run 拿不到 secrets，这条 review 会静默跳过——外部贡献者的 PR 得靠 Routines GitHub trigger 或人工。上游 solutions.md 的「Automatic PR Code Review」还有增强版：`track_progress: true` 留进度评论、`paths:` 过滤只盯关键目录。

### c. nightly 巡检 / 依赖更新（schedule + 开 PR + 防 runaway）

改编自 [issue #814](https://github.com/anthropics/claude-code-action/issues/814) 真实生产 yaml：

```yaml
name: Nightly Security Updates
on:
  schedule:
    - cron: '0 1 * * *'   # 每天 1am UTC
  workflow_dispatch:
permissions:
  contents: write
  pull-requests: write
  id-token: write
jobs:
  update:
    runs-on: ubuntu-latest
    timeout-minutes: 30   # 关键：防 runaway
    steps:
      - uses: actions/checkout@v6
        with: { fetch-depth: 0 }
      - uses: actions/setup-node@v4
        with: { node-version: '20', cache: 'npm' }
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          prompt: |
            按 @docs/ai/commands/update-packages.md 修安全漏洞，
            开 fix PR 到 claude/ 分支。
          claude_args: |
            --max-turns 100
            --model claude-opus-4-8
            --allowedTools "Edit,Write,Read,Glob,Grep,Bash(npm:*),Bash(git:*)"
```

> 模型行用 `claude-opus-4-8`（2026-08 现行 Opus；更早的 `claude-opus-4-5-20251101` 也能跑但已是上一代）。改模型时注意「固定预算」与「adaptive-reasoning」的 thinking 差异，见 §④。

**三个 workflow 从哪个抄起**：先抄 **a（夜间审查）**——最简单、读操作为主、最不容易出事，跑几天看稳定了，再加 **b（PR review）** 或 **c（依赖更新，动代码 + 开 PR，权限最大要最谨慎）**。c 是「能改你仓库代码还自动开 PR」的，权限和 runaway 双风险，务必把 `timeout-minutes` 和 `--max-turns` 保留着。

## ③ 六个已知坑

1. **cron 触发 OIDC 失败**（[issue #814](https://github.com/anthropics/claude-code-action/issues/814)）：`schedule` cron 触发时 OIDC 报 `401 Unauthorized`，同样 yaml 用 `workflow_dispatch` 手动却成功。**应对**：始终加 `workflow_dispatch`（出问题先手动跑验证是不是 OIDC）；或直接传 `anthropic_api_key`；或改用 Routines schedule trigger。
2. **Claude 的 commit 不触发下游 CI**（[#319](https://github.com/anthropics/claude-code-action/issues/319)，官方 troubleshooting 有正式口径）：用默认 `GITHUB_TOKEN` 产的 commit 一律不触发 workflow。**修复按官方来**：把传给 action 的 `github_token: ${{ secrets.GITHUB_TOKEN }}` 行删掉，让它以 Claude GitHub App 身份认证；或换自定义 App token。再检查你的 CI trigger 里确实有 `push` / `pull_request` 对应事件。
3. **OAuth token 中途失效**（[#676](https://github.com/anthropics/claude-code-action/issues/676)）：长任务（max-turns 大）优先用 `anthropic_api_key` 或联邦认证。
4. **schedule 的两条 GitHub 硬规则**：定时 workflow 只从**默认分支**读；公开仓库**60 天无活动自动停掉 schedule**——挂了夜间巡检的僵尸 repo 静默失效，不容易第一时间发现。
5. **bot 归属连环拒**：schedule 触发的 actor 是「最后改 cron 的 user」，若那是 bot 账号，action 的人机检查直接拒跑——把它写进 `allowed_bots`。
6. **prompt 注入风险**：开 `allowed_non_write_users` 放外部用户触发时，公开仓库的 issue/comment 内容就是外部可控输入。只给 labeling 这类极小权限，且配自备 github_token。

beta → v1 迁移（官方四步）：`@beta` 换 `@v1`；删 `mode` input（现自动检测）；`direct_prompt` → `prompt`；`max_turns`/`model`/`allowed_tools` 挪进 `claude_args`，其中 `custom_instructions` 无同名参数、对应改成 `--append-system-prompt`。

## ④ 成本工程

先别背公式，**成本优化按这个顺序做，见效最快**：① 看 `/usage` 里谁在烧（Loops 行），找出最重的那个 loop；② 把主干模型降到 Sonnet、重活用 subagent 的 haiku；③ 给 CI 的 `claude -p` 加 `--max-budget-usd` 和 `--max-turns` 兜底。三步做完再往下抠细节。

### 官方基线（[costs 文档](https://code.claude.com/docs/en/costs)，2026-08-27 复核现行口径）
- 企业部署平均 **$13/developer/active day**，$150–250/dev/month；90% 用户 < $30/active day（官网未标采集月份，为滚动统计口径）
- background token：idle 也烧（conversation summarization、`/usage` 检查），**每 session < $0.04**
- agent team：plan mode 下 **~7x** 标准 session token → keep small + spawn focused + 用完即关；**默认关闭**，要 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` 显式开
- thinking token **按 output 计费** → 降它是最大杠杆；但注意分水岭：固定 thinking budget 的模型才吃 `MAX_THINKING_TOKENS`，**adaptive-reasoning 模型无视该值、要用 `/effort` 调 effort level**；Fable 5 不支持关闭思考

### 估算
- `/usage`：session 内看 token + 本地按牌价折算 USD（不含折扣，权威账单看 Console）；Pro/Max/Team 显示 plan limit 消耗 + 按 skill/subagent/plugin/MCP 归因占比。**v2.1.242+ 新增 Loops 行**：逐条列最重的 `/loop`/scheduled task——fire 频率、run 次数、总 token 和单次 token，按 prompt 作 key（停了重建也算同一条）。loop 成本优化先看这张表再动手。统计口径注意：`/clear` 开新会话归零重算（v2.1.211 前是进程内跨清零累计），数字只来自本机会话历史、近似值
- cache 生命周期决定「闲置也扣量」的速率：订阅档缓存寿命 1 小时，usage credits / API key 默认 **5 分钟**——挂着的 long-running loop 过了寿命每轮都按全价重读全上下文；开 usage credits 又想保 1 小时寿命，可在 prompt-caching 里自选 TTL
- **scheduled task 每次 fire 都重发全量上下文**，所以「间隔减半 ≈ 成本翻倍」基本线性成立——这也是为什么定频 loop 别设太密，能动态就动态
- `--max-budget-usd`：单 session USD 上限（**仅 `-p` 打印模式可用**，subagent 消耗计入；达线上子 agent 直接 `Budget limit reached` 停摆，熔断行为要 v2.1.217+）
- API 公式：prompt 长度 × 频率 × 单价；loop 长期跑要乘 fire 次数

### 八招省钱（官方推荐）
1. `/clear` 切任务（stale context 每条消息浪费）+ `/compact` 自定义保留
2. **模型分级**：Sonnet 主干，Opus 留架构决策；subagent 用 `model: haiku`
3. 减 MCP server overhead（deferred by default；prefer `gh`/`aws` CLI）；`/mcp` disable 没用的
4. 装 code intelligence plugin（符号导航替代 grep + 多文件读）
5. **hooks 预处理**：10k 行 log 用 hook grep ERROR，从数万 token 降到数百
6. **skills 替代 CLAUDE.md**：CLAUDE.md 全 session 占 context，skill 按需 load → CLAUDE.md < 200 行
7. **降 `MAX_THINKING_TOKENS`**（如 `=8000`）或 `/effort medium`
8. **subagent 隔离 verbose 操作**：跑 test / 拉 doc / 处理 log 留在 subagent context，只回 summary

### 五个社区实证案例

> 口径声明：以下全是社区自报数字（2025–2026 各时期报道），采集月份与计费口径互不相同，只看量级和方法，别当基准值抄。

| 案例 | 前 → 后 | 关键招 | 来源 |
|---|---|---|---|
| $1,389/mo → $200/mo | 6.9x 降 | 默认 reasoning = 2x medium token；Subagents v1.0 配置块降 Opus 4.7 token | [The Product Compass](https://www.productcompass.pm/p/stop-hitting-claude-code-limits) |
| $13/dev/day → $4/dev/day | 3.25x 降 | scripts + Opus/Sonnet 分流 + MAX_THINKING_TOKENS + caching | [branch8.com](https://branch8.com/posts/claude-code-token-limits-cost-optimization-apac-teams) |
| $874 → $40 | ~22x 降 | Opus 4.7 $5/M input、$25/M output；新 tokenizer + caching | [Future Digest](https://futuredigestnews.substack.com/p/your-claude-bill-just-hit-874-her-s) |
| weekly limit 3 天烧光 → 25x 降 token | 25x | 给 Claude 清晰 scope 而非重做整任务 | [Medium @kunalbhardwaj598](https://medium.com/@kunalbhardwaj598/i-was-burning-through-claude-codes-weekly-limit-in-3-days-here-s-how-i-fixed-it-0344c555abda) |
| $200 Max 限速 40% 更快烧 | 1.4x | v2.1.100+ 服务端加 ~20k invisible token/request | [Reddit r/ClaudeAI](https://www.reddit.com/r/ClaudeAI/comments/1sj8o9l/) |

### env / flag 在 loop/CI 里

| 配置 | 作用 | loop/CI 用法 |
|---|---|---|
| `MAX_THINKING_TOKENS=8000` | 限 thinking budget（output 计费）；仅固定预算模型有效，adaptive 模型忽略之（改用 `/effort`） | loop 主干降此值；CI settings JSON 里设 |
| `/effort medium` | effort level 调推理档位 | adaptive-reasoning 模型的正确省钱入口 |
| `CLAUDE_CODE_MAX_OUTPUT_TOKENS=32000` | 限 output token | 控制 single response 成本 |
| `--max-turns N` | CLI flag，限 agentic 轮数（**仅 `-p` 打印模式**），到线报错退出 | **CI 必加**防 runaway（简单 review `--max-turns 5`，复杂 `--max-turns 100`） |
| `--max-budget-usd` | 单 session USD 上限（**仅 `-p` 打印模式**） | loop/CI 加硬顶 |
| `--fallback-model` | 主模型过载/不可用时 fallback，**接受逗号分隔链按序试**（如 `sonnet,haiku`） | loop 主干 sonnet + 链式兜底；要跨 session 固化用 `fallbackModel` 设置项 |
| `timeout-minutes: 30` | workflow 级超时 | GH Actions 必加 |
| `CLAUDE_CODE_DISABLE_CRON=1` | 全关 scheduled task | 受控环境防误触 |

## ⑤ 反模式与选型决策

### 四类故障模式速查（社区实践总结，README 风险节指向这里）

| 故障模式 | 典型症状 | 怎么判 | 处置 |
|---|---|---|---|
| **空转（Thrashing）** | 同一命令反复重试、指标纹丝不动、token 烧着不产出 | 连续 2 轮无任何报告指标改善；同招失败两次 | 加码规则里写死「第三 strike 升级人」（见 [03](./03-loop.md模板库.md)）；budget 熔断直接停 |
| **过拟合测试** | 测试全绿但行为不对：断言被放宽、测试被改到迁就实现 | diff 里出现「改测试让它过」；验证只对自产代码做 | 禁令入 constraints：「Never disable tests to make CI green」；Maker-Checker 分离写和查 |
| **上下文漂移** | 跑得越久越忘初心：绕开原任务开新坑、重复造已有轮子 | fire 多轮后产出与 prompt 目标偏离；状态文件和实际进度脱节 | 每轮先读状态文件再动手；跨 run 记忆写文件绝不依赖会话上下文；定期 `/clear` + 重注入 |
| **不安全自主** | 没人批就 push / merge / 动密钥文件 | 出现 constraints 外的不可逆动作痕迹 | L1→L3 渐进放权（[03 §6](./03-loop.md模板库.md)）；路径黑名单；`claude/` 前缀分支 + Draft PR + 门禁 |

> 出处口径：四分类为社区实践归纳的总结性提法——空转对应 Addy 续篇「a loop spinning in place is the same command being tried over and over without any change in the result」，其余三类由多篇实战文交叉提炼；非官网术语，引用时注明。

### 基于 session 内 /loop 限制的反模式

| 官网限制 | ❌ 反模式 | ✅ 正确替代 |
|---|---|---|
| session 关即停 | 关终端指望 loop 跑夜间任务 | Desktop scheduled / Routines |
| 无 catch-up | 关键任务只靠 session cron，重启漏掉不补 | GH Actions `schedule` / Routines |
| 7 天过期 | recurring loop 跑 7 天没管以为还在跑 | 到期前 cancel+recreate，或 Routines/Desktop |
| jitter（最多迟 30min） | 要 9:00 整点通知，结果 9:00–9:30 随机 | 避开 `:00`/`:30`，用 `3 9 * * *` |
| 50 task/session | 每动作一个 task | 用 cron 表达式批量表达 |
| busy 时排队 | loop fire 时 session 正忙，fire 堆积 | 动态 loop + Monitor（事件驱动） |

### 烧钱场景
- 固定高频 `/loop` + 长 prompt + Opus → 改动态 loop（PR 安静长等）+ Sonnet 主干 + subagent 隔离
- agent team plan mode 长跑（7x token）→ keep small + 用完即关
- background token 累积（每 session <$0.04 但长期 loop）→ 定期 `/clear` 或离散执行
- loop 里直接读大文件 → hook 预处理 grep + subagent 隔离

### 失控场景
- loop 里 AI 自主改代码无 review → push 到 `claude/` 分支 + 开 PR + 门禁
- CI `--max-turns` 不设 → 必加 `--max-turns` + `timeout-minutes`
- GitHub trigger 不过滤（每 contributor fire）→ filter is draft false + author exclude bot

### 选型决策表

| 需求 | ❌ 反模式 | ✅ 正确 |
|---|---|---|
| 跨重启持久的夜间任务 | session `/loop` | Routines schedule / Desktop / GH Actions cron |
| 要 catch-up（漏掉补跑） | session cron | GH Actions `schedule` / Routines |
| 精确整点触发 | session cron `0 9 * * *` | Routines（stagger 小）或 `3 9 * * *` |
| 省钱长期跑 | 固定高频 loop + Opus | 动态 loop + Sonnet 主干 + subagent + haiku |
| CI 防失控 | 不设 timeout/max-turns | `timeout-minutes` + `--max-turns` + `--max-budget-usd` |
| 监控事件响应 | 死轮询 log | Monitor 工具（事件驱动）+ 动态 loop |

## ⑥ 高赞博客模式 + 二手文纠正

**七个模式**（标作者+链接）：① Night Shift 自治夜间任务（[Reddit](https://www.reddit.com/r/ClaudeAI/comments/1qflv3y/)）② PR 全自动 review + inline（[dev.to @whoffagents](https://dev.to/whoffagents/github-actions-claude-code-i-automated-my-entire-dev-workflow-4h0h)）③ Doc 自动同步 on API 变更（[Medium @fra.bernhardt](https://medium.com/@fra.bernhardt/automate-your-documentation-with-claude-code-github-actions-a-step-by-step-guide-2be2d315ed45)）④ $1,389→$200 setup 优化（[Pawel Huryn](https://www.productcompass.pm/p/stop-hitting-claude-code-limits)）⑤ $13→$4 model routing（[branch8](https://branch8.com/posts/claude-code-token-limits-cost-optimization-apac-teams)）⑥ Routines = Deployment Target（[engineeratheart](https://engineeratheart.medium.com/claude-code-routines-arent-a-feature-they-re-a-deployment-target-66a888f99945)）⑦ 自治 agent loop 长期跑（[Reddit](https://www.reddit.com/r/ClaudeAI/comments/1lm9pfp/)）

> ⚠️ **二手文纠正**（以官网为准）：
> - ❌ "scheduled task 3 天过期" → ✅ **7 天**（[scheduled-tasks](https://code.claude.com/docs/en/scheduled-tasks)）
> - ❌ "Routines 是 Claude Platform API 一部分" → ✅ **仅 claude.ai 用户**（`/fire` 不在 Platform API surface）
> - ❌ "Routine manual run 算 daily cap" → ✅ **不算**（只消耗订阅额度）
> - ❌ "默认 reasoning = high" → ✅ 2025-03-04 改 medium（[HN #47879849](https://news.ycombinator.com/item?id=47879849)）

## 参考来源

- [github-actions doc](https://code.claude.com/docs/en/github-actions)（2026-08-27 复核）· [solutions.md](https://github.com/anthropics/claude-code-action/blob/main/docs/solutions.md) · [costs](https://code.claude.com/docs/en/costs)（2026-08-27 复核）
- 配套页：[cli-reference](https://code.claude.com/docs/en/cli-reference)（`--max-turns` / `--max-budget-usd` 仅打印模式的官方口径）· [code-review](https://code.claude.com/docs/en/code-review)（免 workflow 的自动 review 替代品）· [github-actions-cloud-providers](https://code.claude.com/docs/en/github-actions-cloud-providers)
- [anthropics/claude-code-action](https://github.com/anthropics/claude-code-action) · issues [#814](https://github.com/anthropics/claude-code-action/issues/814) / [#319](https://github.com/anthropics/claude-code-action/issues/319) / [#676](https://github.com/anthropics/claude-code-action/issues/676)
