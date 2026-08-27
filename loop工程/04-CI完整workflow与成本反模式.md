# CI 完整 workflow 与成本反模式

> 配合 [github-actions](https://code.claude.com/docs/en/github-actions) + [solutions.md](https://github.com/anthropics/claude-code-action/blob/main/docs/solutions.md) + [costs](https://code.claude.com/docs/en/costs) 核实，核实日期 2026-07-07。
>
> 📍 本篇 = Loop Engineering **④ 连接器 MCP** + CI + **三大风险 / 四类故障模式**（3 个可跑 yaml + 成本工程 + 反模式决策表）。← 回总入口 [README](./README.md)（六要素框架）。

GitHub Actions 里跑 Claude Code 的完整实战（3 个可直接抄的 yaml）+ 长期跑怎么不烧钱 + 哪些场景别用 loop。Routines 的 trigger/API 见 [02-Routines与Desktop持久调度](./02-Routines与Desktop持久调度.md)，本篇聚焦 `claude -p` + GitHub Actions 这条路。

## ① 官方 action（anthropics/claude-code-action@v1 GA）

两种鉴权（互斥）：
- `anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}` —— Anthropic API，按 token 计费（CI 主流）
- `claude_code_oauth_token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}` —— 走 Claude 订阅（Pro/Max），不消耗 API 额度

核心 inputs：
- `prompt` —— 直接 prompt 或 skill 名（v1 把 beta 的 `direct_prompt`/`override_prompt`/`custom_instructions` 全合并）；issue/PR comment 场景可省略，自动响应 `@claude` mention
- `claude_args` —— CLI 参数透传：`--max-turns 5`、`--model claude-sonnet-5`、`--allowedTools "..."`、`--max-budget-usd`
- `settings` —— settings.json JSON 字符串或路径
- `plugin_marketplaces` + `plugins` —— 装插件

trigger 自动检测 mode：`issue_comment`/`pull_request_review_comment` → 响应 `@claude`；`pull_request` → 自动 review；**`schedule`/`workflow_dispatch`/`push` → direct prompt 模式**（无 PR/comment 上下文，prompt 必须给指令）。

**最快安装**：CLI 里跑 `/install-github-app` → 装 Claude GitHub App + 加 workflow + 配 secret 一步到位。

## ② 三个完整可跑 workflow

### a. 夜间定时审查（schedule + direct prompt）

来源：[官方 solutions.md "Scheduled Repository Maintenance"](https://github.com/anthropics/claude-code-action/blob/main/docs/solutions.md)。

```yaml
name: Weekly Maintenance
on:
  schedule:
    - cron: "0 0 * * 0"   # 每周日凌晨（UTC）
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
      - uses: actions/checkout@v6.0.1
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
            --model claude-opus-4-5-20251101
            --allowedTools "Edit,Write,Read,Glob,Grep,Bash(npm:*),Bash(git:*)"
```

## ③ 五个已知坑

1. **cron 触发 OIDC 失败**（[issue #814](https://github.com/anthropics/claude-code-action/issues/814)）：`schedule` cron 触发时 OIDC 报 `401 Unauthorized`，同样 yaml 用 `workflow_dispatch` 手动却成功。**应对**：始终加 `workflow_dispatch`（出问题先手动跑验证是不是 OIDC）；或直接传 `anthropic_api_key`；或改用 Routines schedule trigger。
2. **bot commit 不触发下游 CI**（[#319](https://github.com/anthropics/claude-code-action/issues/319)）：`github-actions[bot]`/`claude[bot]` 的 commit 不触发 `on: push` workflow（GitHub 防循环）。应对：用 Claude GitHub App + 必要 trigger，或 `workflow_run` 链式。
3. **OAuth token 中途失效**（[#676](https://github.com/anthropics/claude-code-action/issues/676)）：长任务（max-turns 大）优先用 `anthropic_api_key`。
4. **prompt 注入风险**：开 `allowed_non_write_users: '*'` 时公开仓库外部可控 prompt。仅限 issue labeling 等极小权限。
5. **beta → v1 breaking**：`mode` 删除（自动检测）、`direct_prompt`→`prompt`、`max_turns`/`model`/`allowed_tools` 全挪到 `claude_args`。

## ④ 成本工程

### 官方基线（[costs 文档](https://code.claude.com/docs/en/costs)）
- 企业部署平均 **$13/developer/active day**，$150–250/dev/month；90% 用户 < $30/active day
- background token：idle 也烧（conversation summarization、`/usage` 检查），**每 session < $0.04**
- agent team：plan mode 下 **~7x** 标准 session token → keep small + spawn focused + 用完即关
- thinking token **按 output 计费** → **降 `MAX_THINKING_TOKENS` 是最大杠杆**

### 估算
- `/usage`：session 内看 token + 估算 USD；Pro/Max/Team 还显示 plan limit 消耗，按 skill/subagent/plugin/MCP 拆分
- `--max-budget-usd`：单 session USD 上限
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
| `MAX_THINKING_TOKENS=8000` | 限 thinking budget（output 计费） | loop 主干降此值；CI settings JSON 里设 |
| `CLAUDE_CODE_MAX_OUTPUT_TOKENS=32000` | 限 output token | 控制 single response 成本 |
| `--max-turns N` | CLI flag，限对话轮 | **CI 必加**防 runaway（简单 review `--max-turns 5`，复杂 `--max-turns 100`） |
| `--max-budget-usd` | 单 session USD 上限 | loop/CI 加硬顶 |
| `--fallback-model` | 主模型限速时 fallback | loop 主干 sonnet + fallback haiku |
| `timeout-minutes: 30` | workflow 级超时 | GH Actions 必加 |
| `CLAUDE_CODE_DISABLE_CRON=1` | 全关 scheduled task | 受控环境防误触 |

## ⑤ 反模式与选型决策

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

- [github-actions doc](https://code.claude.com/docs/en/github-actions) · [solutions.md](https://github.com/anthropics/claude-code-action/blob/main/docs/solutions.md) · [costs](https://code.claude.com/docs/en/costs)
- [anthropics/claude-code-action](https://github.com/anthropics/claude-code-action) · issues [#814](https://github.com/anthropics/claude-code-action/issues/814) / [#319](https://github.com/anthropics/claude-code-action/issues/319) / [#676](https://github.com/anthropics/claude-code-action/issues/676)
