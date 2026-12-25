# CI 完整 workflow 与成本反模式

> 配合 [github-actions](https://code.claude.com/docs/en/github-actions) + [solutions.md](https://github.com/anthropics/claude-code-action/blob/main/docs/solutions.md) + [costs](https://code.claude.com/docs/en/costs) 核实，均于 2026-08-27 全量复核；**2026-11-24 复核**：按 github-actions 页现口径逐条对账，新增对账 [github-actions-cloud-providers](https://code.claude.com/docs/en/github-actions-cloud-providers)、`claude -p` 非交互页与 security 页，纠正五处漂移（模型名、订阅档位、GitHub App 权限项数、review workflow 升级路径、jitter 口径）。
>
> 📍 本篇 = Loop Engineering **④ 连接器 MCP** + CI + **三大风险 / 四类故障模式**（3 个可跑 yaml + 成本工程 + 反模式决策表）。← 回总入口 [README](./README.md)（六要素框架）。

GitHub Actions 里跑 Claude Code 的完整实战（3 个可直接抄的 yaml）+ 长期跑怎么不烧钱 + 哪些场景别用 loop。云托管 scheduled tasks（原名 Routines——官方已改名，页面副题写着 formerly routines，URL slug 仍是 `routines`）的 trigger / API 见 [02 篇](./02-Routines与Desktop持久调度.md)，本篇聚焦 `claude -p` + GitHub Actions 这条路。

## ① 官方 action（anthropics/claude-code-action@v1 GA）

官方 action 把 Claude Code 跑进你仓库的 workflow：有人在 PR 或 issue 评论里 `@claude`，它分析代码、实现改动、推 commit；也可以直接给一个 prompt，让它在任意 GitHub 事件上自动跑——issue 变 PR、按评论修 bug、定时任务都行。官方注明它构建在 Agent SDK 之上。几个都带 Claude Code 名字的产品先分清：

| 产品 | 是什么 |
|---|---|
| Claude Code GitHub Actions | 本篇。用仓库里的 workflow 文件配 |
| Code Review | 每个 PR 自动 review，不用写 workflow |
| Claude Code in the cloud | 跑在云基础设施上的 Claude Code 会话 |
| Agent SDK | GitHub Actions 之外的定制自动化 |
| GitHub Enterprise Server | 自托管 GitHub 上的 Claude Code |

**鉴权三选一**：

- `anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}` —— Anthropic API，按 token 计费（CI 主流；组织级共享 secret 也用它，OAuth token 绑个人订阅）。key 在 Claude Console 建。
- `claude_code_oauth_token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}` —— 走 Claude 订阅，Pro、Max、Ultra、Team、Enterprise 都支持；本地 `claude setup-token` 生成，不消耗 API 额度。
- **workload identity federation（零静态密钥）**：action 拿 workflow 的 GitHub OIDC token 去 Claude Console 服务账号换 API 权限。配 `anthropic_federation_rule_id`（`fdrl_...`）+ `anthropic_organization_id`；`anthropic_service_account_id`（`svac_...`）和 `anthropic_workspace_id`（`wrkspc_...`）可选——联邦规则已经指向服务账号、或只指向单个 workspace 时可以不填。workflow 必须给 `id-token: write`，传了自己的 `github_token` 也要。安全审查最认这条。

**走云厂商**：`use_bedrock: "true"` / `use_vertex: "true"` / `use_foundry: "true"`，全部 OIDC 联邦认证，仓库里不存长期云凭据。

| Provider | 要加的 secret | workflow 里额外要的 | 官方示例模型 ID |
|---|---|---|---|
| Amazon Bedrock | `AWS_ROLE_TO_ASSUME`（IAM role ARN） | `aws-region`（示例 `us-west-2`，导出为 `AWS_REGION`） | `us.anthropic.claude-sonnet-4-6` |
| Google Cloud's Agent Platform | `GCP_WORKLOAD_IDENTITY_PROVIDER`、`GCP_SERVICE_ACCOUNT` | `ANTHROPIC_VERTEX_PROJECT_ID`、`CLOUD_ML_REGION`（示例 `us-east5`） | `claude-sonnet-5` |
| Microsoft Foundry | `AZURE_CLIENT_ID`、`AZURE_TENANT_ID`、`AZURE_SUBSCRIPTION_ID` | `ANTHROPIC_FOUNDRY_RESOURCE` | `claude-sonnet-5` |

云侧要建的东西，官方给了最简清单：

- Bedrock：加一个 GitHub OIDC identity provider（provider URL `https://token.actions.githubusercontent.com`，audience `sts.amazonaws.com`）；建一个信任它的 IAM role，挂上 `bedrock:InvokeModel`、`bedrock:InvokeModelWithResponseStream`、`bedrock:ListInferenceProfiles`、`bedrock:GetInferenceProfile` 这几项权限；trust policy 用 `repo:your-org/your-repo:*` 这样的条件锁到你的仓库。Bedrock 模型 ID 带跨区推理前缀（如 `us.`），前缀要用你授了模型访问权的 region group。
- Google Cloud's Agent Platform：开三个 API（IAM Credentials、Security Token Service、Agent Platform API，服务名 `aiplatform.googleapis.com`）；建 Workload Identity Pool 挂 GitHub OIDC provider 并加仓库条件；建一个只有 `Vertex AI User`（`roles/aiplatform.user`）角色的服务账号，允许 pool 模拟它。project ID 不用写死，workflow 从 auth 步骤的输出里读。
- Microsoft Foundry：注册 Microsoft Entra 应用并加信任你仓库的 federated identity credential；给它 Foundry 资源上的 `Foundry User` 角色。资源名写进 `ANTHROPIC_FOUNDRY_RESOURCE`，Claude Code 自己拼 endpoint URL。

**官方 inputs 表**（只收本次资料里能在官方页面找到原文的；完整表以官方 usage 文档为准）：

| input | 取值 | 作用 |
|---|---|---|
| `prompt` | 纯文本或 skill 调用 | **给了它 = automation mode 不等 @claude**，不给 = interactive mode 等触发词 |
| `claude_args` | CLI 参数 | 透传给 `claude`：`--allowedTools "..."`、`--max-turns`、`--model`、`--mcp-config`、`--max-budget-usd` |
| `settings` | settings.json JSON 字符串或文件路径 | 放 `permissions.allow` 规则的正规入口 |
| `plugin_marketplaces` + `plugins` | marketplace 地址；`plugin-name@marketplace-name` | 装插件，prompt 用 `/plugin-name:skill-name` 命名空间调用 |
| `github_token` | token | 默认不传 = Claude GitHub App 身份操作 GitHub；想让 CI 在 Claude 的 commit 上继续跑就别传（见坑 2） |
| `anthropic_api_key` / `claude_code_oauth_token` | secret | 两把钥匙，对应上面鉴权前两条 |
| `anthropic_federation_rule_id` 等 4 个 | `fdrl_...`、org ID、`svac_...`、`wrkspc_...` | 联邦认证，后两个可选 |
| `use_bedrock` / `use_vertex` / `use_foundry` | `"true"` | 切到云厂商 |
| `allowed_non_write_users` | 用户列表 | 放行没有写权限的指定用户；必须同时自带 `github_token` |
| `allowed_bots` | bot 列表 | 允许触发的 bot 白名单 |
| `trigger_phrase` | 默认 `@claude` | 自定义触发词（input 名以官方 usage 为准） |

**mode 由「有没有 prompt input」决定，不是事件类型**：无 prompt → interactive mode，等触发词（默认 `@claude`）出现在 issue 或 PR 评论、PR review、或新开 issue 的正文和标题里，进度和结果以评论形式回到那个 issue / PR；有 prompt → automation mode，不等 mention，任何事件（含 schedule / workflow_dispatch / push）直接跑，结果默认进 workflow run log 不发评论——除非 prompt 让它发、且它手里有能发的工具。

**两类模式跑之前都过两道安检**，任一不过这次 run 就失败：

| 检查 | 规则 | 例外 |
|---|---|---|
| 写权限 | issue 和 PR 事件上，触发者必须有仓库写权限；`allowed_non_write_users` + 自带 `github_token` 可放行指定用户 | 没有具体用户的事件（如 `schedule`）跳过这项 |
| 真人 | 每个事件都查；actor 是 bot 就拒绝，除非列进 `allowed_bots`——防的是 bot 把 Claude 触发成一个循环 | 对定时任务同样生效：GitHub 把它归属到最后改 cron 的那个用户 |

注意第一道的例外：`schedule` 跳过写权限检查，但第二道「真人检查」照样查——**schedule 触发的归属人是最后改 workflow cron 的那个 user，是 bot 就得写进 `allowed_bots`**。

**最快安装**：CLI 里跑 `/install-github-app`。它只认 github.com 仓库（remote 在 gitlab.com 或 bitbucket.org 上会打印提示后退出）；流程是装 Claude GitHub App、选要哪几个 workflow（`@claude` mentions 和 PR review 两个，不想要的取消勾选）、选凭据（订阅的长效 token 或 API key）、确认改动、推分支开 PR——合并 PR 那一刻 workflow 生效。凭据默认存成仓库 secret：API key 叫 `ANTHROPIC_API_KEY`，订阅 token 叫 `CLAUDE_CODE_OAUTH_TOKEN`。仓库里已经有 `claude.yml` 时，出现的是更新提示而不是 workflow 列表，想保住自己的文件选「Skip workflow update (configure secrets only)」。要纯自动 PR review 还有免维护 workflow 的替代品：官方 [Code Review](https://code.claude.com/docs/en/code-review) 产品。

**手动安装**：装 App → 加 secret → 把官方仓库的 [examples/claude.yml](https://github.com/anthropics/claude-code-action/blob/main/examples/claude.yml) 拷进 `.github/workflows/`——它本身就是一个能用的 workflow，不是示意。两条路都要仓库管理员权限。

**组织级铺开**：App 装在组织层（全部或选定仓库）；鉴权 secret 存成组织级 Actions secret，各仓库不用各存一份；workflow 文件逐仓库放，或把 job 定义成 reusable workflow 让各仓库调用。跨仓库共享的 secret 用 API key，别用 OAuth token——OAuth token 绑在跑 `claude setup-token` 那个人的订阅上。

**卸载**：删掉用 `anthropics/claude-code-action` 的 workflow（快速安装的是 `claude.yml`，选了 review 的是 `claude-code-review.yml`）；删 secret（删 secret 不会让凭据失效，要彻底作废得去 Claude Console 删 key）；卸载 GitHub App——除非 Code Review 或 web auto-fix 还在用它。走云厂商的还要删 provider secret 和自定义 App 的 `APP_ID`、`APP_PRIVATE_KEY`。

**GitHub App 权限：15 项，不让挑**。Claude GitHub App 被所有接入 GitHub 的 Claude 功能共用（GitHub Action、Code Review、云会话的 PR auto-fix），一套权限覆盖全部功能，所以里面有几项 action 自己不用。安装时一次授 15 项，GitHub 不让只接受其中一部分：

- 读写：Actions、Checks、Contents、Discussions、Issues、Pull requests、Repository creation、Repository hooks、Workflows
- 只读：Administration、Dependabot alerts、Members、Merge queues、Metadata、Statuses

action 实际只靠其中三项：Contents、Issues、Pull requests（都要读写）。权限集还会先于功能变化——App 要一项以前没有的权限时，GitHub 会要账号或组织 owner 批准，批准前保持旧权限。

**嫌权限太大可自建**：组织只要 action 用到的那几项，就按官方 [setup guide](https://github.com/anthropics/claude-code-action/blob/main/docs/setup.md) 建自定义 GitHub App——注册时关掉 webhook，只授 Contents / Issues / Pull requests 三项读写；生成私钥 `.pem`、记下 App ID、装到仓库，再把 `APP_ID` 和 `APP_PRIVATE_KEY` 存成 secret。自定义 App 只覆盖 GitHub Action，Code Review 和 web auto-fix 仍要官方 App。

**进阶细节**（官网 github-actions 页，2026-11-24 复核口径）：

- **纯文本 prompt 默认零工具**：automation mode 下 Claude 没有 shell、没有 GitHub API——不写 `--allowedTools`（或 `settings` 里 `permissions.allow`）它只能干瞪眼；改用 skill 作 prompt 则自带 `allowed-tools` frontmatter 的工具授权
- **skill 作 prompt 要先 checkout**：`.claude/skills/` 里的 skill 必须把 `actions/checkout` 放在 action 步骤之前，否则 runner 上没有 skill 文件；插件 skill 用 `plugins` 装（格式 `plugin-name@marketplace-name`，marketplace 名取自 marketplace 自己的 manifest，不是仓库 URL），prompt 写命名空间 `/plugin-name:skill-name`
- **发 inline comment 的那行 `claude_args` 别删**：即使 skill 的 `allowed-tools` frontmatter 已经列了同一个工具——action 只在 `claude_args` 的 `--allowedTools` 点名 `mcp__github_inline_comment__create_inline_comment` 时，才启动发 inline comment 的 MCP server
- **不 checkout 也能读仓库**：官方 Daily Report 示例只放行 `mcp__github__list_commits`、`mcp__github__list_issues` 两个 GitHub MCP 工具，Claude 直接走 GitHub API 读 commit 和 issue，整个 workflow 没有 checkout 步骤
- **交互模式触发面比想象宽**：不止 issue / PR 评论里的 `@claude`——PR review、新开 issue 的正文和标题都能触发。官方示例监听 `issue_comment`（created）和 `pull_request_review_comment`（created），云厂商示例还加了 `issues`（opened）；job 级 `if: contains(github.event.comment.body, '@claude')` 把不含触发词的评论挡在 runner 启动之前；`actions: read` 让 Claude 读 PR 上的 CI 结果
- **公仓 fork PR 拿不到 secrets**：GitHub 对 fork 触发的 run 隐藏 secrets，外部贡献者的 PR 上这套 review 直接静默跳过（属预期行为）
- **review workflow 从旧版升级**：v2.1.229 前 review 只写进 workflow log。现在把 `--comment` 加到 `prompt` 那一行、并补上官方 review 示例的 `claude_args` 行，review 就会落到 PR 上——每条问题一个 inline comment，没问题就一条总结 comment。重跑 `/install-github-app` 走更新提示也行
- **CI 成本两本账**：GitHub Actions minutes（runner 时长）+ API token；用 concurrency controls 限并行能同时压两头（08-27 口径）

## ② 三个完整可跑 workflow

### a. 定时仓库维护（schedule + direct prompt）

来源：官方 [solutions.md](https://github.com/anthropics/claude-code-action/blob/main/docs/solutions.md) 的「Scheduled Repository Maintenance」。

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

对账：官方页「Run on a schedule」的 Daily Report 示例证明两件事——纯文本 prompt 在授权前没有 shell 和 GitHub API；只给 GitHub MCP 工具时连 checkout 都能省。你这份要跑 `npm audit`、扫 git log，所以 checkout 和 `fetch-depth: 0` 不能省。官方对 schedule 的两条硬规则在这里就生效：只从默认分支跑，公开仓库 60 天无活动自动停——所以 `workflow_dispatch` 必须留着。

### b. PR 自动 review（pull_request + inline comment）

官方现成的写法——装 `code-review` 插件、跑它的 skill，和快速安装生成的 review workflow 是同一个插件：

```yaml
name: Code Review
on:
  pull_request:
    types: [opened, synchronize, ready_for_review, reopened]
jobs:
  review:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: read
      issues: read
      id-token: write
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 1
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          plugin_marketplaces: "https://github.com/anthropics/claude-plugins-official.git"
          plugins: "code-review@claude-plugins-official"
          prompt: "/code-review:code-review --comment ${{ github.repository }}/pull/${{ github.event.pull_request.number }}"
          claude_args: '--allowedTools "mcp__github_inline_comment__create_inline_comment"'
```

两行决定 review 落在哪：

- **`--comment`**：Claude 把 review 发到 PR 上，每条问题一个 inline comment，没问题就一条总结 comment。不带它，什么都不发，只能去 workflow run log 里读。
- **`claude_args`**：留着。skill 的 frontmatter 虽然列了同一个工具，但不在这行点名，action 就不启动那个 MCP server。

Claude 会跳过 draft 和已关闭的 PR、它判断不需要 review 的 PR（自动化或琐碎改动）、以及已经有 Claude 评论的 PR。公共仓库里，fork PR 的 run 拿不到 secrets，所以它只审同一仓库分支来的 PR。

想自己控制 prompt、模型和触发条件，就自己写：

```yaml
name: Claude Auto Review
on:
  pull_request:
    types: [opened, synchronize, ready_for_review, reopened]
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

> 公共仓库注意：fork 来源的 PR 触发的 run 拿不到 secrets，这条 review 会静默跳过——外部贡献者的 PR 得靠云托管 scheduled tasks（原名 Routines）的 GitHub trigger 或人工。官方仓库 solutions.md 的「Automatic PR Code Review」还有增强版：`track_progress: true` 留进度评论、`paths:` 过滤只盯关键目录（以官方仓库 examples 现行为准）。

### c. nightly 巡检 / 依赖更新（schedule + 开 PR + 防 runaway）

一份在官方仓库 [issue #814](https://github.com/anthropics/claude-code-action/issues/814) 里贴出的生产 yaml，骨架如下：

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
            --model claude-opus-5-5
            --allowedTools "Edit,Write,Read,Glob,Grep,Bash(npm:*),Bash(git:*)"
```

> 模型行：官方示例现在写的是 `claude-opus-5-5`（Opus）和 `claude-sonnet-5`（Sonnet）；08-27 核实时用的是 `claude-opus-4-8`，已不是官方示例的现行写法。模型名随版本变，以官方为准。改模型时注意「固定预算」与「adaptive-reasoning」的 thinking 差异，见 §④。

对账：官方对云厂商 workflow 明说——任何 provider 下都可以在 `claude_args` 里加 `--max-turns`，给运行时长和成本封顶。所以 c 里的 `--max-turns` 和 `timeout-minutes` 是两道不同层面的闸：前者管 Claude 的轮数，后者管 runner。

**三个 workflow 从哪个抄起**：先抄 **a（定时维护）**——最简单、读操作为主、最不容易出事，跑几天看稳定了，再加 **b（PR review）** 或 **c（依赖更新，动代码 + 开 PR，权限最大要最谨慎）**。c 是「能改你仓库代码还自动开 PR」的，权限和 runaway 双风险，务必把 `timeout-minutes` 和 `--max-turns` 保留着。

## ③ 六个已知坑

1. **定时触发时鉴权失败（OIDC）**（官方仓库 [issue #814](https://github.com/anthropics/claude-code-action/issues/814) 的报告）：`schedule` cron 触发时 OIDC 报 `401 Unauthorized`，同样 yaml 用 `workflow_dispatch` 手动却成功。官方 troubleshooting 的正式口径：鉴权错误基本都是 OIDC 配错，查三处——workflow 有没有 `id-token: write`；云侧信任配置里的仓库条件是否和你的仓库完全一致；workflow 里的 secret 名和你加的是否一致。**应对**：始终加 `workflow_dispatch`（出问题先手动跑验证是不是 OIDC）；或直接传 `anthropic_api_key`；或改用云托管 scheduled tasks（原名 Routines）的 schedule trigger。
2. **Claude 的 commit 不触发下游 CI**（[issue #319](https://github.com/anthropics/claude-code-action/issues/319)）：官方口径——用 GitHub 自动发的 `GITHUB_TOKEN` 产的 commit，不触发你的 CI workflow。Claude 操作 GitHub 用什么身份，三选一：

   | GitHub 身份 | 怎么配 | commit 触发下游 CI |
   |---|---|---|
   | 官方 Claude GitHub App | 不传 `github_token`，保留 `id-token: write` | 触发 |
   | 自定义 GitHub App | `actions/create-github-app-token` 生成 token，传给 `github_token` | 触发 |
   | GitHub 自动 `GITHUB_TOKEN` | `github_token: ${{ secrets.GITHUB_TOKEN }}` | 不触发 |

   **修复按官方来**：把传给 action 的 `github_token: ${{ secrets.GITHUB_TOKEN }}` 行删掉，让它以 Claude GitHub App 身份认证；或换自定义 App token。再检查你的 CI trigger 里确实有 `push` / `pull_request` 对应事件。
3. **OAuth token 中途失效**（[issue #676](https://github.com/anthropics/claude-code-action/issues/676)）：长任务（max-turns 大）优先用 `anthropic_api_key` 或联邦认证。官方的相关口径：跨仓库共享的 secret 用 API key，不用 OAuth token——它绑在跑 `claude setup-token` 那个人的订阅上。
4. **schedule 的两条 GitHub 硬规则**：定时 workflow 只从**默认分支**读；公开仓库** 60 天无活动自动停掉 schedule**——挂了夜间巡检的僵尸 repo 静默失效，不容易第一时间发现。
5. **bot 归属连环拒**：schedule 触发的 actor 是「最后改 cron 的 user」，若那是 bot 账号，action 的真人检查直接拒跑——把它写进 `allowed_bots`。
6. **外部输入就是攻击面**：开 `allowed_non_write_users` 放外部用户触发时，公开仓库的 issue / comment 内容就是外部可控输入。只给 labeling 这类极小权限，且配自备 `github_token`。2026-11-24 补三条官方口径：
   - 公共仓库里，任何用户发一句带触发词的评论都会启动 workflow，而凭据步骤跑在 action 做写权限检查**之前**——action 拒绝未授权用户时，App token 已经生成、云厂商也已经登录，留下审计日志、消耗 Actions minutes。官方建议在凭据步骤之前加一步，先验证评论者的写权限。
   - `claude -p` 会话**没有**工作区信任弹窗，也没有 MCP 逐服务器确认。不加 `--bare`，它照样执行仓库 `.claude/settings.json` 里的 hooks、连 `.mcp.json` 里的服务器——哪怕这是个从没信任过的目录。官方建议 CI 和脚本环境加 `--bare`：跳过 hooks、skills、插件、MCP、auto memory 和 `CLAUDE.md` 的自动发现。代价是 bare 模式不读 OAuth 凭据，得用 `ANTHROPIC_API_KEY`，和 `claude_code_oauth_token` 这条鉴权路不能混用；`--bare` 经 `claude_args` 透传是否生效，以官方为准。
   - 处理不可信内容的官方清单：先审再批准建议的命令；别把不可信内容直接 pipe 给 Claude；关键文件的改动要核对；跑脚本和工具调用尽量放进 VM；可疑行为用 `/feedback` 上报。

beta → v1 迁移（官方四步）：`@beta` 换 `@v1`；删 `mode` input（现自动检测）；`direct_prompt` → `prompt`；`max_turns`/`model`/`allowed_tools` 挪进 `claude_args`，其中 `custom_instructions` 无同名参数、对应改成 `--append-system-prompt`。

## ④ 成本工程

先别背公式，**成本优化按这个顺序做，见效最快**：① 看 `/usage` 里谁在烧（Loops 行），找出最重的那个 loop；② 把主干模型降到 Sonnet、重活用 subagent 的 haiku；③ 给 CI 的 `claude -p` 加 `--max-budget-usd` 和 `--max-turns` 兜底。三步做完再往下抠细节。

换个视角，成本下降其实就三步，从「烧着等」走到「有事才醒」：

![成本降本三步](../assets/cost-down-3step.png)

*图：成本降本三步——定频改动态 → 动态 + Monitor 事件驱动 → 离散化（Desktop / 云托管 scheduled tasks / `claude -p`），每步都省下一次全量上下文重发。*

### 官方基线（[costs 文档](https://code.claude.com/docs/en/costs)，2026-11-24 复核现行口径）

- Claude Code 按 API token 消耗计费；订阅档（Pro、Max、Ultra、Team、Enterprise）的定价看 claude.com/pricing。每个开发者的成本随模型选择、代码库大小、用法（多开实例、自动化）差异很大
- 企业部署平均 **$13/developer/active day**，$150–250/dev/month；90% 用户 < $30/active day（官网未标采集月份，为滚动统计口径）。官方建议先拿小试点组建基线，再铺开
- background token：idle 也烧（conversation summarization、`/usage` 检查），**每 session < $0.04**（08-27 口径）
- agent team：plan mode 下 **~7x** 标准 session token → keep small + spawn focused + 用完即关；**默认关闭**，要 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` 显式开（08-27 口径）
- thinking token **按 output 计费** → 降它是最大杠杆。现行官方文档把「想多用力」的主开关指向 effort level（`/effort`）；固定 thinking budget 的模型才吃 `MAX_THINKING_TOKENS`、adaptive-reasoning 模型无视该值、Fable 5 不支持关闭思考，这三条为 08-27 口径

标「08-27 口径」的条目，本轮资料里对应小节被截断、未能重新对账，以官方为准。

### 估算

- `/usage`：看 Session 块。美元数是 Claude Code 在本地按牌价从 token 数算出来的；组织可以在 managed settings 里配 `modelPricing` 表，让它按合同价显示（v2.1.242+，生效后 `Estimated cost` 那行带 `at your organization's configured rates`）。Session 块是给 API 用户看的；Pro、Max、Ultra 订阅用户的用量包含在订阅里，这个 session cost 对账单没意义，他们看 plan usage 条、活动统计和用量拆解。数据驻留费率的请求按 1.1× 计入，这个乘过的数同样计入 `--max-budget-usd`。权威账单看 Console
- **`Prompt cache (main)` 行**（v2.1.251+）：主对话第一次 API 响应之后出现在 Session 块，报告请求数、多少比例的 input token 命中缓存、miss 了几次、缓存此刻是不是热的（带 TTL）。例：`14 requests · 91% of input tokens from cache · 2 misses ... · warm (1h TTL, last activity 40s ago)`。它只统计主对话，不含 subagent。loop 的成本大半押在这一行上：间隔比缓存寿命长，每轮都是冷的
- **Plan usage breakdown**（Pro、Max、Ultra、Team、Enterprise）：按 skill / subagent / plugin / 单个 MCP server 归因占比（MCP 只算真正消费了它工具结果的请求；v2.1.222 前会高估）。**Loops 行**（v2.1.242+）逐条列最近跑过、token 最重的 `/loop` 和其它会话内 scheduled task——fire 频率、跑了几次、总 token 和单次 token、上次什么时候跑的，按 prompt 作 key（停了重建也算同一条）。loop 成本优化先看这张表再动手。按 `d` / `w` 切最近 24 小时 / 7 天；VS Code 扩展的用量弹窗里没有 Loops 行
- **`f` 修复快捷键**（v2.1.305+）：页脚出现 `f to fix 2 of 3` 这样的提示时按 `f`，Claude Code 自动处理它处理得了的建议——`/effort high` 这类命令直接跑，要你自己敲的命令那行不动。建议行开头的占比（如 `25%  Trim ~/code/api/CLAUDE.md · 49k tokens per request`）说的是这行适用于你多少用量，不是能省多少，多行相加可以超过 100%
- 统计口径注意：`/clear` 开新会话归零重算（v2.1.211 前是进程内跨清零累计），数字只来自本机会话历史、近似值
- cache 生命周期决定「闲置也扣量」的速率：订阅档缓存寿命 1 小时，usage credits / API key 默认 **5 分钟**——挂着的 long-running loop 过了寿命每轮都按全价重读全上下文；开 usage credits 又想保 1 小时寿命，可在 prompt-caching 里自选 TTL（08-27 口径）
- **scheduled task 每次 fire 都重发全量上下文**，所以「间隔减半 ≈ 成本翻倍」基本线性成立——这也是为什么定频 loop 别设太密，能动态就动态。官方给 `/loop 5m` 的安排最能说明问题：它实际每 4 分 45 秒跑一次，因为正好 5 分钟会踩在 5 分钟 prompt cache 过期之后
- `--max-budget-usd`：单 session USD 上限（**仅 `-p` 打印模式可用**，subagent 消耗计入；subagent 的预算熔断行为要 v2.1.217+，08-27 口径）。官方非交互页补一条：run 摸到 `--max-budget-usd` 上限时，Claude Code 直接停掉剩余的后台工作，而不是等它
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

第 3、5、7 招里 `MAX_THINKING_TOKENS` 的部分本轮未能对账（同上，资料截断），沿用 08-27 口径。

### 五个社区实证案例

> 口径声明：以下全是社区自报数字（2025–2026 各时期报道），采集月份与计费口径互不相同，只看量级和方法，别当基准值抄。

| 案例 | 前 → 后 | 关键招 |
|---|---|---|
| $1,389/mo → $200/mo | 6.9x 降 | 默认 reasoning = 2x medium token；Subagents v1.0 配置块降 Opus 4.7 token |
| $13/dev/day → $4/dev/day | 3.25x 降 | scripts + Opus/Sonnet 分流 + MAX_THINKING_TOKENS + caching |
| $874 → $40 | ~22x 降 | Opus 4.7 $5/M input、$25/M output；新 tokenizer + caching |
| weekly limit 3 天烧光 → 25x 降 token | 25x | 给 Claude 清晰 scope 而非重做整任务 |
| $200 Max 限速 40% 更快烧 | 1.4x | v2.1.100+ 服务端加 ~20k invisible token/request |

### env / flag 在 loop/CI 里

| 配置 | 作用 | loop/CI 用法 |
|---|---|---|
| `MAX_THINKING_TOKENS=8000` | 限 thinking budget（output 计费）；仅固定预算模型有效，adaptive 模型忽略之（改用 `/effort`） | loop 主干降此值；CI settings JSON 里设 |
| `/effort medium` | effort level 调推理档位 | adaptive-reasoning 模型的正确省钱入口 |
| `CLAUDE_CODE_MAX_OUTPUT_TOKENS=32000` | 限 output token | 控制 single response 成本 |
| `--max-turns N` | CLI flag，限 agentic 轮数（**仅 `-p` 打印模式**），到线报错退出 | **CI 必加**防 runaway（简单 review `--max-turns 5`，复杂 `--max-turns 100`）；官方明说可在 `claude_args` 里传 |
| `--max-budget-usd` | 单 session USD 上限（**仅 `-p` 打印模式**） | loop/CI 加硬顶 |
| `--fallback-model` | 主模型过载/不可用时 fallback，**接受逗号分隔链按序试**（如 `sonnet,haiku`） | loop 主干 sonnet + 链式兜底；要跨 session 固化用 `fallbackModel` 设置项 |
| `--output-format json` | 结构化输出；返回带 `total_cost_usd` 和按模型的成本拆分（客户端估算） | CI 脚本拿它记账，不用翻面板 |
| `--bare` | 跳过 hooks / skills / 插件 / MCP / auto memory / `CLAUDE.md` 的自动发现 | CI 与脚本环境的官方推荐；不读 OAuth 凭据，需 `ANTHROPIC_API_KEY` |
| `timeout-minutes: 30` | workflow 级超时 | GH Actions 必加 |
| `CLAUDE_CODE_DISABLE_CRON=1` | 全关会话内 scheduled task：`CronCreate` 和 `/loop` 不可用 | 受控环境防误触 |

## ⑤ 反模式与选型决策

### 四类故障模式速查（社区实践总结，README 风险节指向这里）

| 故障模式 | 典型症状 | 怎么判 | 处置 |
|---|---|---|---|
| **空转（Thrashing）** | 同一命令反复重试、指标纹丝不动、token 烧着不产出 | 连续 2 轮无任何报告指标改善；同招失败两次 | 加码规则里写死「第三 strike 升级人」（见 [03](./03-loop.md模板库.md)）；budget 熔断直接停 |
| **过拟合测试** | 测试全绿但行为不对：断言被放宽、测试被改到迁就实现 | diff 里出现「改测试让它过」；验证只对自产代码做 | 禁令入 constraints：「Never disable tests to make CI green」；Maker-Checker 分离写和查 |
| **上下文漂移** | 跑得越久越忘初心：绕开原任务开新坑、重复造已有轮子 | fire 多轮后产出与 prompt 目标偏离；状态文件和实际进度脱节 | 每轮先读状态文件再动手；跨 run 记忆写文件绝不依赖会话上下文；定期 `/clear` + 重注入 |
| **不安全自主** | 没人批就 push / merge / 动密钥文件 | 出现 constraints 外的不可逆动作痕迹 | L1→L3 渐进放权（[03 §6](./03-loop.md模板库.md)）；路径黑名单；`claude/` 前缀分支 + Draft PR + 门禁 |

> 口径声明：四分类是社区实践的归纳性提法，不是官网术语——空转（Thrashing）指同一命令反复执行、结果却纹丝不动；其余三类由社区实战交叉提炼。引用时注明。

### 基于 session 内 `/loop` 限制的反模式（2026-11-24 对账）

这一表按官方 scheduled-tasks 页重排过：旧版把 jitter 写成「9:00–9:30 随机」，方向其实相反——重复任务是晚到，整点的一次性任务是提前到。

| 官网限制 | ❌ 反模式 | ✅ 正确替代 |
|---|---|---|
| 会话关了就停（转后台可带走 `/loop` 任务） | 关终端指望 loop 跑夜间任务 | Desktop scheduled tasks / 云托管 scheduled tasks（原名 Routines）/ GitHub Actions |
| 不补跑：忙时到期的任务等空闲后只跑一次 | 关键任务只靠 session cron，以为漏掉的会补 | 不要把「不依赖会话」当成「一定补跑」；官方对 GitHub Actions 只承诺默认分支和 60 天两条规则 |
| 7 天过期 | recurring loop 跑 7 天没管以为还在跑 | 到期前 cancel + recreate，或云托管 / Desktop |
| 重复任务晚 0–30 分钟；整点一次性任务提前最多 90 秒 | 排 `0 9 * * *` 指望 9:00 整响 | 避开 `:00`/`:30`，用 `3 9 * * *` |
| 50 task / session | 每个动作排一个 task | 用 cron 表达式批量表达 |
| 忙时排队、不堆积 | 以为 fire 会堆积成灾 | 其实只跑一次；要事件驱动换动态 loop + Monitor |
| 动态 loop `--resume` 不恢复 | 以为重启会话 loop 还在 | 重新 `/loop`；要常驻用定频或外层调度 |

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
| 跨重启持久的夜间任务 | session `/loop` | 云托管 scheduled tasks（原名 Routines）/ Desktop scheduled tasks / GitHub Actions `schedule` |
| 会话关了也得跑 | session cron | 同上三样；别指望「一定补跑」，官方没给这个承诺 |
| 精确整点触发 | session cron `0 9 * * *` | 排 `3 9 * * *`；云托管的 jitter 口径以官方 routines 页为准 |
| 省钱长期跑 | 固定高频 loop + Opus | 动态 loop + Sonnet 主干 + subagent + haiku |
| CI 防失控 | 不设 timeout / max-turns | `timeout-minutes` + `--max-turns` + `--max-budget-usd` |
| 监控事件响应 | 死轮询 log | Monitor 工具（事件驱动）+ 动态 loop |
| CI 里自动 review | 自己维护一大坨 workflow | 官方 Code Review 产品，或官方 code-review 插件 workflow |

会话内 `/loop` 本身的规则、jitter 和三种调度的对照表在 [03 篇](./03-loop.md模板库.md)；`claude -p` 的完整参数见 [CC/10-非交互CI](../claude-code/10-非交互CI.md)。

## ⑥ 七类常见玩法与二手说法纠正

**七个模式**（社区实践）：① Night Shift 自治夜间任务 ② PR 全自动 review + inline ③ Doc 自动同步 on API 变更 ④ $1,389→$200 setup 优化 ⑤ $13→$4 model routing ⑥ 把云托管 scheduled tasks（原名 Routines）当部署目标 ⑦ 自治 agent loop 长期跑

> ⚠️ **二手说法纠正**（以官网为准）：
> - ❌ "scheduled task 3 天过期" → ✅ **7 天**：创建 7 天后过期，最后跑一次再自删（[scheduled-tasks](https://code.claude.com/docs/en/scheduled-tasks)，2026-11-24 复核）
> - ❌ "云托管 scheduled tasks（原名 Routines）是 Claude Platform API 一部分" → ✅ **仅 claude.ai 用户**（`/fire` 不在 Platform API surface）——08-27 口径，本轮资料未覆盖 routines 页，以官方为准
> - ❌ "云托管任务手动 run 算 daily cap" → ✅ **不算**（只消耗订阅额度）——同上
> - ❌ "默认 reasoning = high" → ✅ 2025-03-04 改 medium——同上；现行文档的入口是 `/effort`

## 参考来源

- [github-actions](https://code.claude.com/docs/en/github-actions)（2026-08-27 首核，2026-11-24 复核）· [github-actions-cloud-providers](https://code.claude.com/docs/en/github-actions-cloud-providers)（2026-11-24）· [costs](https://code.claude.com/docs/en/costs)（2026-08-27 首核，2026-11-24 复核）· [scheduled-tasks](https://code.claude.com/docs/en/scheduled-tasks)（2026-11-24）
- [Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview)（`claude -p` 非交互页入口）· [cli-reference](https://code.claude.com/docs/en/cli-reference) · [security](https://code.claude.com/docs/en/security) · [code-review](https://code.claude.com/docs/en/code-review)（2026-11-24）
- [anthropics/claude-code-action](https://github.com/anthropics/claude-code-action)：[examples/claude.yml](https://github.com/anthropics/claude-code-action/blob/main/examples/claude.yml) · [docs/solutions.md](https://github.com/anthropics/claude-code-action/blob/main/docs/solutions.md) · [docs/setup.md](https://github.com/anthropics/claude-code-action/blob/main/docs/setup.md) · [docs/faq.md](https://github.com/anthropics/claude-code-action/blob/main/docs/faq.md)（2026-11-24）· issues [#814](https://github.com/anthropics/claude-code-action/issues/814) / [#319](https://github.com/anthropics/claude-code-action/issues/319) / [#676](https://github.com/anthropics/claude-code-action/issues/676)

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
