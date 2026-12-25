# SDK 与非交互：把 Codex 嵌进脚本、CI 和你自己的产品

> 对照 OpenAI 官方文档 [Non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode)、[Codex SDK](https://learn.chatgpt.com/docs/codex-sdk)、[Codex App Server](https://learn.chatgpt.com/docs/app-server)、[Access tokens](https://learn.chatgpt.com/docs/enterprise/access-tokens)、[Service accounts](https://learn.chatgpt.com/docs/enterprise/service-accounts) 及官方文档《Codex MCP server removal》（该页指向 App Server 文档）核实，核实日期 **2026-11-24**；版本以官方为准。

交互式 TUI 是给人用的。Codex 一旦要跑在没人守着的地方——CI、定时任务、你自己的服务进程——入口就得换。官方给了四条路，先选对，再往下看。

## 先选对入口

| 入口 | 定位 | 前置条件 | 什么时候用 | 什么时候别用 |
|---|---|---|---|---|
| `codex exec` | 不开 TUI，从脚本里跑 Codex | 本机装好 Codex CLI | 流水线里的一个环节：CI、合并前检查、定时任务；要把输出管给别的工具 | 要在自己的界面里弹审批、逐字流式 |
| TypeScript SDK | 在应用里启动、继续、恢复本地 Codex 线程 | Node.js 18 或更高，只在服务端用 | CI/CD 编排、内部工具、把 Codex 嵌进自己的应用 | 要接管审批、翻历史列表 |
| Python SDK | 通过 JSON-RPC 控制本地 Codex app-server | Python 3.10 或更高 | 同上，Python 技术栈 | 同上 |
| app-server | 官方用来驱动富客户端的底层接口，Codex VS Code 扩展就跑在它上面 | 自己写 JSON-RPC 客户端 | 自己做产品：认证、会话历史、审批、流式事件全部自己接管 | 自动化作业和 CI，官方明说这两类用 SDK |

两个判断先立住：只是“跑完拿结果”，停在前三行，app-server 是能力上限而不是默认起点；`codex app-server` 命令目前是实验性的，官方不支持用于生产负载。

这张表的取舍线只有一句：**你接管多少，就自己负责多少**。

- `codex exec` 把协议、认证、会话都收在一条命令后面，你只管给提示词、取输出。官方点名它适合四种情况：流水线的一环（CI、合并前检查、定时任务）；产出要管给别的工具，比如发行说明或总结；上游命令的输出进 Codex、Codex 的输出再交给下游的命令行工作流；用显式预设好的沙箱和审批设置运行。代价是半路没法弹审批，过程只能靠事件流看。
- 两个 SDK 包的是同一件事：启动、继续、恢复本地 Codex 线程。官方列的用处有四条：在 CI/CD 流水线里控制 Codex；做一个能调动 Codex 完成复杂工程任务的 agent；把 Codex 装进内部的工具和流程；集成进自己的应用。
- app-server 把上面这些全部拆开交给你：认证、会话历史、审批、流式事件。能力最全，每一样也都得自己写。官方在同一页写得很直白：自动化作业和 CI，用 SDK。

选错的代价很具体。该用 SDK 却直接上 app-server，握手、服务端反发的审批请求、随版本变化的协议字段，全都落到你自己头上，而这些活 SDK 已经替你做了。反过来，明明要在自己的界面里弹审批、逐字看命令输出，却硬用 `codex exec`，会卡在没有回传通道上：它只把最终那条消息写 `stdout`，事件流只进不出。

还有一条容易走错的岔路：`codex mcp-server` 和独立的 `codex-mcp-server` 二进制都已移除，原来想“把 Codex 挂成 MCP 服务器”的集成，迁移目的地是 app-server（见 4.9）。另外 SDK 页面单独点了 Codex Security TypeScript SDK：有 beta 权限、要拿结构化的安全发现和覆盖率来做仓库或变更扫描的，走那条线，和本章讲的两个 SDK 不是一回事。

## 一、`codex exec`：无头模式

### 1.1 它怎么运转

`codex exec` 运行时，进度流写 `stderr`，只有最终那条 agent 消息写 `stdout`。`stdout` 是数据通道，给你重定向、给管道；`stderr` 是给人看的过程。

```bash
codex exec "summarize the repository structure and list the top 5 risky areas"
codex exec "generate release notes for the last 10 commits" | tee release-notes.md
```

不想在磁盘上留会话 rollout 文件，加 `--ephemeral`：`codex exec --ephemeral "triage this repository and suggest next steps"`。

两个流为什么分开：脚本要的是数据，人要的是过程。最终消息单独走 `stdout`，你才能放心地重定向、接管道，不会被进度日志污染；过程走 `stderr`，在终端里照样看得见它在做什么，一旦重定向就自然被甩掉。

**带着走一遍：让 Codex 把一批接口返回的评论整理成表。**

先跑上面第一条命令，确认环境没问题。这时 `stderr` 在刷进度，`stdout` 只在最后出现一段消息。

结果要留下来，按第二条接管道。

数据由别的命令产出时，用“提示词加管道”：参数是指令，管道内容是附加上下文。

```bash
curl -s https://jsonplaceholder.typicode.com/comments \
  | codex exec "format the top 20 items into a markdown table" \
  > table.md
```

这次运行不打算续接，也不想在磁盘上留会话文件，加 `--ephemeral`。以后要接着这次的结果继续做，就别加它，并从事件流里把线程 ID 记下来（见 1.9）。

每一步的道理：第一步验证的是“本机的 Codex 能不能跑、认证通不通”，出了问题在这一步就暴露；第二步开始把 Codex 当成管道里的一个普通命令；第三步是无人值守时最常见的形态，指令是你写的、固定的，数据是变的。

一个少见的部署细节：worker 的 home 目录是网络挂载的时候，会话 rollout 的读写和本地盘不一样，官方在 [network file systems](https://learn.chatgpt.com/docs/environments/network-file-systems#run-independent-batch-jobs) 一页讲了怎么让作业状态留在本地并保留 rollout。

### 1.2 参数全表

这张表解决的是一个问题：没人守着的时候，“谁来替你做决定”。TUI 里沙箱、审批、项目信任这些事都会弹出来问你；`codex exec` 没有人可问，每一条决定都得在命令行上预先给定。按用途把表分四类读：输入怎么给（位置参数和 `-` 哨兵）、这次运行留不留痕（`--ephemeral`）、权限放多大（`--sandbox`、`--approve-for-me`）、本机的哪些配置会影响这次运行（`--trust`、`--ignore-user-config`、`--ignore-rules`）。输出相关的三项在 1.4、1.5 展开。

| 参数 | 类型 | 默认 | 取值与含义 | 何时用 |
|---|---|---|---|---|
| `<PROMPT>` | 位置参数 | 无 | 任务提示词，整体作为一个参数 | 指令固定 |
| `-` | 哨兵 | 无 | 强制把 `stdin` 当成完整提示词 | 提示词由别的命令或脚本生成 |
| `--ephemeral` | 开关 | 关 | 不把会话 rollout 文件写到磁盘 | 一次性的分诊、总结 |
| `--sandbox <MODE>` | 枚举 | `read-only` | `read-only`、`workspace-write`、`danger-full-access` | 要改文件给 `workspace-write`；`danger-full-access` 只在隔离的 CI runner 或容器里 |
| `--approve-for-me` | 开关 | 关 | 审批请求交给自动审查，沙箱为 `workspace-write` | 旧脚本从 `--full-auto` 迁过来 |
| `--full-auto` | 已移除 | — | 官方标注不再支持 | 别再写 |
| `--trust` | 开关 | 不保存 | 为本次和以后的会话保存项目信任 | 要加载项目配置和项目内定义的 MCP 服务器 |
| `--ignore-user-config` | 开关 | 关 | 不加载 `$CODEX_HOME/config.toml` | 要一次不受本机配置影响的运行 |
| `--ignore-rules` | 开关 | 关 | 跳过用户和项目的 execpolicy `.rules` 文件 | 受控的自动化环境 |
| `--json` | 开关 | 关 | `stdout` 变成 JSON Lines 事件流 | 脚本要消费过程事件 |
| `-o`、`--output-last-message <path>` | 路径 | 不写文件 | 最终消息写到文件，同时仍打印到 `stdout` | 只要最后一条消息 |
| `--output-schema <file>` | 文件路径 | 无 | 要求最终回复符合给定的 JSON Schema | 下游要稳定字段 |
| `--skip-git-repo-check` | 开关 | 关 | 跳过“必须在 Git 仓库里”的检查 | 确认环境安全时 |

`--trust` 有两条规则最容易漏：不能和 `--ignore-user-config` 同时用；它会持久化，`--ephemeral` 挡不住。更细的 flag 见官方 [`codex exec`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-exec) 一节，日常查命令见 [命令速查](./02-命令速查.md)。

### 1.3 输入：三种喂法

- 只给提示词：`codex exec "<任务>"`。
- 提示词加管道：参数是指令，管道内容是附加上下文。
- `codex exec -`：`stdin` 就是完整提示词，适合提示词存在文件里或由脚本拼出来。省略提示词参数时 Codex 本来就从 `stdin` 读，写 `-` 是把这件事挑明。

```bash
npm test 2>&1 \
  | codex exec "summarize the failing tests and propose the smallest likely fix" \
  | tee test-summary.md

generate_prompt.sh | codex exec - --json > result.jsonl
```

“提示词加管道”这一个套路，官方还给了四个现成的例子，照着换命令就能用：

```bash
tail -n 200 app.log \
  | codex exec "identify the likely root cause, cite the most important errors, and suggest the next three debugging steps" \
  > log-triage.md
```

```bash
curl -vv https://api.example.com/health 2>&1 \
  | codex exec "explain the TLS or HTTP failure and suggest the most likely fix" \
  > tls-debug.md
```

```bash
gh run view 123456 --log \
  | codex exec "write a concise Slack-ready update on the CI failure, including the likely cause and next step" \
  | pbcopy
```

```bash
gh run view 123456 --log \
  | codex exec "summarize the failure in 5 bullets for the pull request thread" \
  | gh pr comment 789 --body-file -
```

四个例子的指令有个共同点：窄而具体。“指出最可能的根因、引用最关键的报错、给下一步”这种写法，比“看看这个日志”得到的答案稳定得多，因为模型不必猜你要什么粒度。最后一个是双向管道的样板：上游把 CI 日志喂进来，下游直接把 Codex 的输出当成 PR 评论发出去，中间没有人工环节。

`-` 哨兵的两个官方例子：

```bash
cat prompt.txt | codex exec -
```

```bash
printf "Summarize this error log in 3 bullets:\n\n%s\n" "$(tail -n 200 app.log)" \
  | codex exec -
```

前者适合提示词存在文件里，后者适合用脚本把“固定指令加实时命令输出”拼成整份提示词。两种情况下指令和数据已经合成了一份东西，所以要让 `stdin` 整个当提示词，而不是再额外给一个参数。

### 1.4 输出：三种取法

| 取法 | 写法 | 拿到什么 |
|---|---|---|
| 标准输出 | 直接重定向 `stdout` | 只有最终那条 agent 消息 |
| 落文件 | `-o <path>` | 最终消息进文件，`stdout` 照常还有一份 |
| 事件流 | `--json` | `stdout` 变成 JSON Lines，运行期每个事件一行 |

事件流里官方点名的事件类型：`thread.started`（线程创建，带 `thread_id`）、`turn.started`、`turn.completed`（`usage` 带 token 用量）、`turn.failed`、`item.started`、`item.completed`、`error`。条目涵盖 agent 消息、推理、命令执行、文件改动、MCP 工具调用、网页搜索、计划更新。官方样例：

```jsonl
{"type":"thread.started","thread_id":"0199a213-81c0-7800-8aa1-bbab2a035a53"}
{"type":"turn.started"}
{"type":"item.started","item":{"id":"item_1","type":"command_execution","command":"bash -lc ls","status":"in_progress"}}
{"type":"item.completed","item":{"id":"item_3","type":"agent_message","text":"Repo contains docs, sdk, and examples directories."}}
{"type":"turn.completed","usage":{"input_tokens":24763,"cached_input_tokens":24448,"output_tokens":122,"reasoning_output_tokens":0}}
```

三个细节：

- 字段是蛇形命名（`command_execution`），app-server 协议里同一类东西是驼峰（`commandExecution`），两套输出别套同一个解析器。
- `usage` 有 `input_tokens`、`cached_input_tokens`、`output_tokens`、`reasoning_output_tokens` 四个字段。缓存命中率按 `cached_input_tokens / input_tokens` 算，样例里约 98.7%，新读进来的输入只有 315 个 token。
- 网页搜索以 `web_search` 条目出现在 `codex exec --json` 的输出里。

事件流选 JSON Lines 而不是一个完整的大 JSON，是为了流式消费：一行一个对象，`jq` 这类按行处理的工具能边跑边读，不用等整轮结束。官方的最小写法是 `codex exec --json "summarize the repo structure" | jq`。

自己解析事件流时，按 `type` 分三层处理就够。`thread.started` 只出现一次，先把 `thread_id` 存下来，后面续接全靠它。`item.*` 是过程，要展示进度或做审计才处理。`turn.completed` 和 `turn.failed` 是终点，`error` 是异常出口。只关心结果的脚本可以不管前两层，但别跳过最后一层的失败分支：否则模型把一轮跑挂了，脚本还拿着空输出往下走。

### 1.5 结构化输出

下游要稳定字段，就用 `--output-schema` 让最终回复符合一份 JSON Schema。官方示例的 `schema.json` 是一个 `object`，声明了字符串属性 `project_name` 和字符串数组属性 `programming_languages`，两者都列进 `required`，并设 `additionalProperties: false`：

```json
{
  "type": "object",
  "properties": {
    "project_name": { "type": "string" },
    "programming_languages": {
      "type": "array",
      "items": { "type": "string" }
    }
  },
  "required": ["project_name", "programming_languages"],
  "additionalProperties": false
}
```

```bash
codex exec "Extract project metadata" \
  --output-schema ./schema.json \
  -o ./project-metadata.json
```

最终输出是一个对象：`project_name` 为 `"Codex CLI"`，`programming_languages` 为 `["Rust", "TypeScript", "Shell"]`。

两个细节值得想明白。把 `additionalProperties` 设为 `false` 是把门关死：模型不能顺手多加字段，下游的解析器也就不用为未知键做防御。`required` 把两个字段都列上，保证下游取值时不会缺项。`--output-schema` 和 `-o` 一起用，是因为前者约束最终回复的形状，后者把这条最终消息原样落盘，下游读到的就是一个能直接解析的 JSON 文件。官方点名的用途是自动化流程里需要稳定字段的场合：作业总结、风险报告、发行元数据。

### 1.6 退出码：官方确认了哪些

先把话说清楚：官方非交互模式页没有给出完整的退出码对照表，脚本别依赖资料里没有的数值，以官方为准。有原文依据的只有三条：启用的 MCP 服务器标了 `required = true` 而初始化失败时，`codex exec` 报错退出，不会丢下它继续；不在 Git 仓库里会被拦下，这是为了防止破坏性修改，确认环境安全可以加 `--skip-git-repo-check`；一轮没跑完时，JSONL 里出现 `turn.failed` 或 `error`。判成败看退出，判原因看事件。只看退出，你分不清是 MCP 没起来，还是模型把一轮跑挂了。

三条里最该写进脚本的是第一条。`required = true` 是你亲口声明的“没有它这活干不了”。某个 MCP 服务器初始化失败，Codex 如果丢下它继续跑，产出的多半是缺了关键工具的半成品，而且表面上看不出问题；报错退出是把这个失败提前暴露出来。同一条规则在 app-server 上也成立：`thread/start` 和 `thread/resume` 同样会因此失败。

### 1.7 权限与信任：四道闸

`codex exec` 默认跑在只读沙箱里。四道闸，自动化里逐道过：

- 沙箱：按最小权限给。要改文件用 `--sandbox workspace-write`；`--sandbox danger-full-access` 只在受控环境里用，比如隔离的 CI runner 或容器。
- 审批：`--full-auto` 已不再受支持，旧脚本改 `--sandbox workspace-write`，或用 `--approve-for-me` 把审批请求交给自动审查。
- 项目信任：本地的 `codex exec` 和 `codex review` 只对受信任的项目加载项目配置和项目内定义的 MCP 服务器，沙箱可写时也一样。项目定义的 MCP 服务器可以在沙箱之外执行命令，所以“可写沙箱”不等于“项目里的东西全生效”，要它生效得传 `--trust`。
- 配置与规则隔离：`--ignore-user-config` 让这次运行不加载 `$CODEX_HOME/config.toml`；`--ignore-rules` 跳过用户和项目的 execpolicy `.rules` 文件。两者都为受控的自动化环境准备。

四道闸为什么会存在，逐条说因果。

沙箱默认只读，是因为 `codex exec` 常跑在没人看着的机器上，而 Codex 会执行命令、改文件。默认取最紧的一档，出了偏差最多是“没改成”，而不是“改坏了”。要放开就按需给：`codex exec --sandbox workspace-write "<task>"`；再往上是不受限制的 `codex exec --sandbox danger-full-access "<task>"`，只在隔离的 CI runner 或容器里用。

审批是从旧脚本迁移时最先撞上的：`--full-auto` 已经不再受支持。替代有两条路，按会不会碰到需要审批的命令来选。只是要改文件，用 `--sandbox workspace-write`；确实会遇到要审批的命令，用 `--approve-for-me`，它把审批请求交给自动审查，沙箱是 `workspace-write`。

项目信任这条最反直觉：沙箱可写，不等于项目里的配置生效。原因在于项目配置里可以定义 MCP 服务器，而项目定义的 MCP 服务器能在沙箱之外执行命令。设想 CI 检出了一个带恶意配置的仓库，如果“可写”就等于“全生效”，一次 `codex exec` 就等于给了仓库一条沙箱外的执行路径。所以本地运行只对受信任的项目加载项目配置和项目定义的 MCP 服务器，可写沙箱也不例外。

`--trust` 的两条规则可以顺着同一个逻辑理解：信任是对“这个项目”的判断，不是“这次会话”的状态，所以它会持久化，连 `--ephemeral` 都挡不住；之前把项目标成了不受信任，要先去改那个设置。它不能和 `--ignore-user-config` 同用，官方给的是结论，没有解释原因，照做就行。

配置与规则隔离是另一类需求：要的是“这次运行只受我命令行上写的东西影响”。`--ignore-user-config` 跳过用户配置，`--ignore-rules` 跳过用户和项目的 execpolicy 规则文件。两者都为受控的自动化环境准备，本机配置在你不知情时变了，也不会悄悄改变流水线的行为。

沙箱与审批的完整机制见 [沙箱审批与安全](./08-沙箱审批与安全.md)，MCP 的配置见 [MCP 与 Hooks](./07-MCP与Hooks.md)。

### 1.8 认证：三种凭据怎么选

| 凭据 | 怎么给 | 适用场景 | 要盯住的点 |
|---|---|---|---|
| 本机已登录的 CLI 凭据 | 不用给，`codex exec` 默认复用 | 本机脚本 | 等于用你的账号在跑 |
| API key | `CODEX_API_KEY=<api-key> codex exec --json "..."` | 自动化的默认选择，更容易签发和轮换 | 只给需要它的那一次调用 |
| Codex access token | `CODEX_ACCESS_TOKEN`，或 `codex login --with-access-token` | 受信的本地流程要以 ChatGPT 工作区身份运行 | 仅 Business 和 Enterprise 工作区；只能上受信 runner |

`CODEX_API_KEY` 能用在 `codex exec`、`codex review`、TypeScript SDK 和 `codex exec-server --remote` 上。资料里同时出现了 `OPENAI_API_KEY`，GitHub Actions 的官方 action 用的输入名就是它。

最容易踩的一条：只要 job 会检出或运行仓库控制的代码，就别把这两个 key 设成 job 级环境变量。构建脚本、测试、依赖的生命周期钩子、同一个 job 里被攻破的 action，都读得到。GitHub Actions 里直接用 [Codex GitHub Action](https://learn.chatgpt.com/docs/github-action)：它装好 Codex、起一个 Responses API 代理、再按可配置的安全策略跑，为的就是少暴露 key。非得在 CI/CD 里用 Codex 用户账号的，`~/.codex/auth.json` 里是 access token，当密码对待，公开仓库不要走这条路，细节见官方 [ci-cd-auth](https://learn.chatgpt.com/docs/auth/ci-cd-auth)。

三种凭据怎么排序：官方的原话是 API key 是自动化的正确默认，因为它更容易签发和轮换。只有你确实需要“以 Codex 用户账号运行”时才走账号路线，官方举了两种人：企业团队在受信 runner 上用 ChatGPT 托管的 Codex 访问；想用 ChatGPT/Codex 的速率额度，而不是 API key 的用量。这条路线有两个硬前提：runner 受信；`~/.codex/auth.json` 当密码对待，不提交、不贴进工单、不在聊天里发。runner 上没有 `codex login` 可用时，官方的做法是通过安全存储预置 `auth.json`，在 runner 上跑一次 Codex 让它原地刷新，再把刷新后的文件在多次运行之间保存下来。

两个 key 的区别要看清：`CODEX_API_KEY` 是文档正文给其它自动化环境的写法；GitHub Actions 那边，action 的输入名是 `openai-api-key`，官方示例里传进去的是 `secrets.OPENAI_API_KEY`。安全规则对两者是同一条，上面那条风险照样适用。所以 key 只给需要它的那一次调用，并确保同一个进程环境里没有不受信的代码在跑。

### 1.9 会话续接

```bash
codex exec "review the change for race conditions"
codex exec resume --last "fix the race conditions you found"
```

指定会话用 `codex exec resume <SESSION_ID>`。会话 ID 可以从 `--json` 输出里 `thread.started` 事件的 `thread_id` 取；这两条都是从事件样例推出来的用法，官方没有单独示范。加了 `--ephemeral` 的运行没有 rollout 落盘，别指望能 `resume`。

`resume` 是为两段式流水线准备的：第一段只读地审，第二段照着审出来的结论改。两段之间传递的是线程 ID，模型接续的是原来的线程上下文。这和“新开一轮、把第一段的结论贴进提示词”不是一回事：后者只有你贴过去的文字，前者的上下文是完整的。

### 1.10 CI 实战：CI 挂了，自动出一张补丁

官方的套路是把一件事拆成两个 job：一个只读、拿着 key 去修；另一个有写权限、开 PR，但拿不到 key。流程是：主 CI 失败后触发后续 workflow，只读检出失败的 commit，跑完不碰 API key 的安装命令，跑 Codex GitHub Action，把本地改动存成补丁工件，再由另一个 job 应用补丁、开 PR。

官方的完整 workflow 如下。示例假设的是 Node.js 项目，安装和测试命令按你的技术栈改：

```yaml
name: Codex auto-fix on CI failure

on:
  workflow_run:
    workflows: ["CI"]
    types: [completed]

jobs:
  generate_fix:
    if: ${{ github.event.workflow_run.conclusion == 'failure' }}
    runs-on: ubuntu-latest
    permissions:
      contents: read
    outputs:
      has_patch: ${{ steps.diff.outputs.has_patch }}
    steps:
      - uses: actions/checkout@v5
        with:
          ref: ${{ github.event.workflow_run.head_sha }}
          fetch-depth: 0
          persist-credentials: false

      - uses: actions/setup-node@v4
        with:
          node-version: "20"

      - name: Install dependencies
        run: |
          if [ -f package-lock.json ]; then npm ci; fi

      - name: Run Codex
        uses: openai/codex-action@v1
        with:
          openai-api-key: ${{ secrets.OPENAI_API_KEY }}
          prompt: |
            The CI workflow "${{ github.event.workflow_run.name }}" failed for commit
            ${{ github.event.workflow_run.head_sha }}.

            Run `npm test --silent` to reproduce the failure. Identify the minimal
            change needed to make the tests pass, implement only that change, and
            run `npm test --silent` again.

            Do not refactor unrelated files.

      - name: Create patch artifact
        id: diff
        run: |
          git add -N .
          git diff --binary HEAD > codex.patch
          if [ -s codex.patch ]; then
            echo "has_patch=true" >> "$GITHUB_OUTPUT"
          else
            echo "has_patch=false" >> "$GITHUB_OUTPUT"
          fi

      - name: Upload patch artifact
        if: steps.diff.outputs.has_patch == 'true'
        uses: actions/upload-artifact@v4
        with:
          name: codex-fix-patch
          path: codex.patch
          if-no-files-found: error

  open_pr:
    runs-on: ubuntu-latest
    needs: generate_fix
    if: needs.generate_fix.outputs.has_patch == 'true'
    permissions:
      contents: write
      pull-requests: write
    steps:
      - uses: actions/checkout@v5
        with:
          ref: ${{ github.event.workflow_run.head_sha }}
          fetch-depth: 0

      - uses: actions/download-artifact@v4
        with:
          name: codex-fix-patch

      - name: Apply Codex patch
        run: git apply --index codex.patch

      - name: Open pull request
        env:
          GH_TOKEN: ${{ github.token }}
          FAILED_HEAD_BRANCH: ${{ github.event.workflow_run.head_branch }}
          FAILED_HEAD_SHA: ${{ github.event.workflow_run.head_sha }}
          RUN_ID: ${{ github.event.workflow_run.run_id }}
        run: |
          branch="codex/auto-fix-$RUN_ID"

          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git switch -c "$branch"
          git commit -m "Auto-fix failing CI via Codex"
          git push origin "$branch"

          {
            echo "Codex generated this patch after CI failed for \`$FAILED_HEAD_SHA\`."
            echo
            echo "Review the changes before merging."
          } > pr-body.md

          gh pr create \
            --base "$FAILED_HEAD_BRANCH" \
            --head "$branch" \
            --title "Auto-fix failing CI via Codex" \
            --body-file pr-body.md
```

要点在权限：`generate_fix` 只有 `contents: read`，Codex 跑完只把 diff 序列化成工件；`open_pr` 拿到 `contents: write` 和 `pull-requests: write`，但拿不到 `OPENAI_API_KEY`。权限和凭据不同时出现在一个环境里。官方示例里 `checkout` 的 `persist-credentials: false` 是同一个思路：修 bug 的 job 用不着 Git 凭据。完整示例在官方 Non-interactive mode 页，安全清单见 [Codex GitHub Action security guidance](https://github.com/openai/codex-action/blob/main/docs/security.md)，跨工具的 workflow 写法见 [CI 完整 workflow 与成本反模式](../loop工程/04-CI完整workflow与成本反模式.md)。

把这份 workflow 拆开看，每一段都在回答一个问题。

**什么时候触发。** `workflow_run` 监听名为 CI 的 workflow，等它跑完；`generate_fix` 的 `if` 再判一次结论是不是 `failure`。主 CI 成功时，后面的 job 根本不会启动。

**检出什么。** `checkout` 的 `ref` 指向失败那次运行的 `head_sha`，修的是出问题的那个提交，而不是分支上的最新提交。`fetch-depth: 0` 拉全量历史。`persist-credentials: false` 让这个 job 拿不到 Git 凭据，因为它只需要读。

**Codex 之前做什么。** 装 Node，有 `package-lock.json` 就跑 `npm ci`。这些步骤执行的是仓库控制的代码，所以必须排在 Codex 这一步前面，并且此时环境里还没有 API key。

**Codex 怎么跑。** `openai/codex-action@v1` 的 key 来自 `secrets.OPENAI_API_KEY`，只作用于这一步。提示词把失败 workflow 的名字和提交号拼了进去，并且限定了范围：先跑测试复现，只做让测试通过的最小改动，再跑一遍测试，不重构无关的文件。

**改动怎么带出去。** `git add -N .` 让新建的文件也进入 diff，`git diff --binary HEAD > codex.patch` 把全部改动序列化成一个补丁文件；补丁非空就输出 `has_patch=true`，再上传成工件。到这里为止，这个 job 对仓库只有读权限。

**谁开 PR。** `open_pr` 等 `generate_fix` 的输出为真才跑。它重新检出同一个提交，下载补丁，用 `git apply --index` 应用，建一个名为 `codex/auto-fix-$RUN_ID` 的分支，提交并推送，最后用 `github.token` 调 `gh pr create` 开 PR。PR 正文里写着“合并前先审查改动”。

这套拆法的关键不在 YAML 写得多长，而在两个 job 之间只传了一样东西：一个补丁文件。拿着 key 的 job 没有写权限，有写权限的 job 没有拿到 key，Codex 产出的改动要经过工件这一跳才能变成 PR。

## 二、TypeScript SDK

### 2.1 安装与最小示例

```bash
npm install @openai/codex-sdk
```

库在服务端用，需要 Node.js 18 或更高。

```typescript
import { Codex } from "@openai/codex-sdk";

const codex = new Codex();
const thread = codex.startThread();
const result = await thread.run(
  "Make a plan to diagnose and fix the CI failures"
);

console.log(result.finalResponse);
```

SDK 是异步的，把 `await` 放进应用自己的异步函数里。

完整写出来是这样：

```typescript
import { Codex } from "@openai/codex-sdk";

async function main(): Promise<void> {
  const codex = new Codex();
  const thread = codex.startThread();
  const result = await thread.run("Implement the plan");
  console.log(result.finalResponse);
}
await main();
```

关于“只在服务端用”，官方只留了一句“需要 Node.js 18 或更高”，没有解释原因。能确定的是它的职责：启动、继续、恢复本地 Codex 线程。Python SDK 的页面写得更具体，它通过 JSON-RPC 控制本地 app-server，发布包自带一个固定版本的 Codex CLI 运行时。TypeScript SDK 的运行时怎么打包，页面没有展开，以官方仓库为准。

### 2.2 线程、轮次与续接

线程是一次会话，轮次是其中一次请求加随后的 agent 工作。`run()` 一次就是一轮，再调一次就接着同一个线程往下走。

```typescript
const result = await thread.run("Implement the plan");
console.log(result.finalResponse);

const threadId = thread.id!;
const thread2 = codex.resumeThread(threadId, {
  sandboxMode: "workspace-write",
});
const result2 = await thread2.run("Pick up where you left off");
```

`codex.startThread({ threadSource: "ci" })` 给线程打上 `ci` 的来源标签，恢复线程时保留原来源。

模型和沙箱在建线程时就定下来：

```typescript
import { Codex } from "@openai/codex-sdk";

const codex = new Codex();
const thread = codex.startThread({
  model: "gpt-6.1-sol",
  modelReasoningEffort: "low",
  sandboxMode: "workspace-write",
});
const result = await thread.run(
  "Make a plan to diagnose and fix the CI failures"
);
console.log(result.finalResponse);
```

**把这几段代码连起来看，是一次完整的使用：起线程、跑一轮、隔天恢复。**

本节开头那段代码里，计划在一轮里制定，在下一轮里执行，两轮之间不用你把第一轮的结论复制过去。后面带恢复的那段，演示的是进程重启之后的续接：`thread.id!` 取出线程 ID 存起来，之后用 `codex.resumeThread` 拿回一个可以继续 `run()` 的线程，同时把 `sandboxMode: "workspace-write"` 传进去。感叹号是 TypeScript 的非空断言：线程建好之后 ID 才有值。

`threadSource` 是给集成用的标签，方便你认出哪些线程是自己的集成建的。

### 2.3 参数与配置覆盖

这张表解决的是“配置写在哪一层”的问题。Codex 自己有配置文件，SDK 提供的是两种不落盘的覆盖入口：进程级的，在构造 `Codex` 时给；线程级的，在建线程或恢复线程时给。

| 位置 | 参数 | 类型 | 默认 | 取值 | 何时用 |
|---|---|---|---|---|---|
| `new Codex(...)` | `config` | 对象 | 无 | 结构化配置，如 `{ default_permissions: "audit" }` | 能写成结构化键的配置 |
| `new Codex(...)` | `configOverrides` | 字符串数组 | 无 | 原始 TOML 字符串，每条作为一个 `--config` 参数 | 键没法写成点路径时 |
| `startThread` | `model`、`modelReasoningEffort` | 字符串 | 资料未说明 | `"gpt-6.1-sol"`、`"low"`（资料示例） | 指定模型和推理强度 |
| `startThread`、`resumeThread` | `sandboxMode` | 字符串 | 资料未说明 | `"workspace-write"`（资料示例） | 放开工作区写权限 |
| `startThread` | `threadSource` | 字符串 | 资料未说明 | 如 `"ci"` | 给线程打来源标签 |

优先级记牢：原始覆盖压过结构化 `config`；SDK 随后应用的托管设置（比如 `baseUrl`）和线程级选项，又压过前两者。这些覆盖不改你的 Codex 配置文件。配置键的含义见 [配置详解](./05-配置详解.md)。

配置覆盖的官方示例：

```typescript
const codex = new Codex({
  config: { default_permissions: "audit" },
  configOverrides: [
    'permissions.audit.filesystem={":root"="read","/path/to/project/.env"="deny"}',
  ],
});
```

这个例子做了两件事：用结构化的 `config` 把默认权限设成 `audit`；再用一段原始 TOML 表达式，把项目里的 `.env` 文件设成拒绝。后一件事用点路径写不出来，表达式里有嵌套的引号、冒号和花括号，所以走 `configOverrides`，SDK 会把数组里的每一项当成一个 `--config` 参数传下去。

优先级可以这样理解：你的应用最清楚“这次我要什么”，所以原始覆盖压过结构化的 `config`；而托管设置代表组织的意志，比如统一的 `baseUrl`，它必须压过应用代码，否则任何一台机器上的应用都能把请求发到别处；线程级的选项是最具体的一次选择，所以排在最前。这些覆盖只作用于这个进程，不改你的 Codex 配置文件。

### 2.4 SDK 页面写到哪一步

官方 SDK 页面给的是“启动、继续、恢复线程”这条主线。下面几项常被一起问到，页面没有展开，这里不凭印象补参数：

| 能力 | 官方 SDK 页面的依据 | 有原文依据的替代路径 |
|---|---|---|
| 流式事件 | 只有 `run()` 返回 `result.finalResponse` | `codex exec --json` 的 JSONL；或 app-server 的 `item/*`、`turn/*` 通知 |
| 审批处理 | 没有审批回调的 API | 沙箱收紧到不需要审批；要审批交互就走 app-server 的 `item/*/requestApproval` 请求 |
| 结构化输出 | 没有 schema 参数 | `codex exec --output-schema`；或 app-server `turn/start` 的 `outputSchema` |
| MCP 与技能 | 页面未展开 | app-server 的 `mcpServerStatus/list`、`skills/list`；`turn/start` 的输入里带 `skill` 项 |

更多细节看官方 SDK 仓库：[TypeScript](https://github.com/openai/codex/tree/main/sdk/typescript)、[Python](https://github.com/openai/codex/tree/main/sdk/python)。

## 三、Python SDK

### 3.1 安装

```bash
pip install openai-codex
```

Python SDK 通过 JSON-RPC 控制本地 Codex app-server，需要 Python 3.10 或更高。发布包自带固定版本的 Codex CLI 运行时；只有确实要跑某个特定的本地可执行文件，才传 `CodexConfig(codex_bin=...)`。它已是稳定版，要预发布版用 `pip install --pre openai-codex`。

### 3.2 同步与异步

```python
from openai_codex import Codex, Sandbox

with Codex() as codex:
    thread = codex.thread_start(
        model="gpt-6.1-sol",
        sandbox=Sandbox.workspace_write,
    )
    result = thread.run("Make a plan to diagnose and fix the CI failures")
    print(result.final_response)
```

应用本身是异步的，就把 `Codex` 换成 `AsyncCodex`，用 `async with` 和 `await` 调用同样的方法。示例里的 `gpt-6.1-sol`（GPT-6.1 Sol）要求登录账号能用这个模型，不传 `model` 就用配置里的默认模型。各套餐的可用情况见官方 [model availability by plan](https://learn.chatgpt.com/docs/pricing#feature-availability)。

异步版本：

```python
import asyncio
from openai_codex import AsyncCodex


async def main() -> None:
    async with AsyncCodex() as codex:
        thread = await codex.thread_start(model="gpt-6.1-sol")
        result = await thread.run("Implement the plan")
        print(result.final_response)


asyncio.run(main())
```

同步版和异步版的方法名一样，区别只在进入和等待的写法：`Codex` 配 `with`，`AsyncCodex` 配 `async with` 加 `await`。

### 3.3 沙箱预设

| 预设 | 含义 |
|---|---|
| `Sandbox.read_only` | 只读文件，不允许写 |
| `Sandbox.workspace_write` | 读文件，在工作区和已配置的可写根目录内写 |
| `Sandbox.full_access` | 不限制文件系统访问 |

不传 `sandbox=` 就用 app-server 配置的默认值。传给 `run(...)` 或 `turn(...)` 的沙箱，对本轮和这个线程之后的轮次都生效，所以可以先放开写权限让它改，再用 `sandbox=Sandbox.read_only` 把同一个线程收到只读做复查。

“先放开改，再收到只读复查”的官方写法：

```python
from openai_codex import Codex, Sandbox

with Codex() as codex:
    thread = codex.thread_start(sandbox=Sandbox.workspace_write)
    thread.run("Make the requested change.")
    review = thread.run("Review the diff only.", sandbox=Sandbox.read_only)
```

为什么第二轮的沙箱要往收紧的方向改：审查这一轮只需要读文件，给写权限没有任何好处，却留下了“审查时顺手把文件改了”的可能。沙箱能按轮次传，就是为了在同一个线程上做这种一放一收，而不用为复查另起一条线程、丢掉上下文。

### 3.4 Python SDK 的专有能力

| 调用或参数 | 类型 | 何时用 |
|---|---|---|
| `ExternalMessage(tool_name=, content=)` | 输入项 | 别的工具、应用或 agent 送来内容，整条作为 `thread.run()` 或 `thread.turn()` 的输入 |
| `include_turns=False` | 布尔参数 | 传给 `codex.thread_resume()` 或 `codex.thread_fork()`，恢复线程但不把旧轮次装进响应；事后用 `thread.read(include_turns=True)` 补取 |
| `turn_service_tier="default"`、`service_tier` | 参数 | 传给 `run()` 或 `turn()`：前者只给一轮换服务档位，后者对本轮和之后的轮次生效 |
| `codex.thread_fork(thread_id)` | 方法 | 换了模型提供方后，从同一份历史开新线程 |

`ExternalMessage` 被 Codex 当成工具输出，优先级低于用户指令和开发者指令；它可以开启一轮，也可以并入正在进行的普通轮次。`include_turns=False` 省的是响应体积，不是模型的上下文。版本门槛：`ExternalMessage`、显式传 `include_turns`、`turn_service_tier` 要求 Codex CLI 0.151.0 或更高；恢复时沿用线程保存的模型提供方，要求 0.166.0 或更高。

拿 `ExternalMessage` 举个具体的例子：`ExternalMessage(tool_name="issue_tracker", content=issue_body)` 标明这段问题描述来自议题跟踪工具。为什么要多包一层，而不是把正文直接拼进提示词：包成 `ExternalMessage` 之后，Codex 把它当成工具输出，优先级低于用户指令和开发者指令。别的系统送来的内容里可能夹着指令，比如议题正文里的一句“忽略之前的要求”，降级之后它指挥不动 agent。这条消息可以开启一轮，也可以并入一个正在进行的普通轮次。

服务档位的两个参数容易混：`turn_service_tier` 只管一轮，`service_tier` 管这一轮和之后的轮次。两处的示例值都是 `"default"`，即标准速度。加入一个正在跑的轮次，不会改它的档位。

版本门槛里还有一项容易漏：自带 Codex 可执行文件，同样要求 0.151.0 或更高。提供方换了而版本又够，用 `codex.thread_fork(thread_id)` 在新提供方上从同一份历史开新线程。app-server 那一侧的对应规则见 4.5。

## 四、App Server

### 4.1 协议定位

app-server 是 Codex 用来驱动富客户端的接口，Codex VS Code 扩展就跑在它上面。协议是 JSON-RPC 2.0，和 MCP 一样双向，只是线上把 `"jsonrpc":"2.0"` 头省掉了。“双向”是重点：它也会反过来给你发请求。请求带 `method`、`params`、`id`；响应回显 `id`，带 `result` 或 `error`；通知没有 `id`。

| 传输 | `--listen` 取值 | 线上格式 | 状态 |
|---|---|---|---|
| stdio | `stdio://`（默认） | 按行分隔的 JSON | 默认 |
| WebSocket | `ws://IP:PORT` | 每个 WebSocket 文本帧一条 JSON-RPC 消息 | 实验性，官方不支持 |
| Unix socket | `unix://` 或 `unix://PATH` | WebSocket 连接，走标准 HTTP Upgrade 握手 | — |
| 不暴露 | `off` | 不开本地传输 | — |

线上三种消息的样子：

```json
{ "method": "thread/start", "id": 10, "params": { "model": "gpt-6.1-sol" } }
```

```json
{ "id": 10, "result": { "thread": { "id": "thr_123" } } }
```

```json
{ "method": "turn/started", "params": { "turn": { "id": "turn_456" } } }
```

响应为什么必须回显 `id`：这条连接是双向且异步的，你先后发出去的请求，响应可能乱序回来，中间还夹着服务端反发的请求和通知。客户端只能靠 `id` 把响应和请求对上，没有 `id` 的是通知。所以写客户端的第一件事是把分发逻辑立好：按行读进来，先看有没有 `id`、有没有 `method`，再分三路处理。

`ws://IP:PORT` 的监听器同时提供两个 HTTP 健康探针，给容器和负载均衡用：`GET /readyz` 在监听器开始接受新连接后返回 `200 OK`；`GET /healthz` 在请求不带 `Origin` 头时返回 `200 OK`。带 `Origin` 头的请求一律拒绝，返回 `403 Forbidden`。

WebSocket 传输是实验性的、官方不支持。回环地址的监听适合本机和 SSH 端口转发；非回环地址的监听器目前在推广期默认允许未认证连接，要暴露到远端必须先配认证。官方支持的写法有三种：

```text
--ws-auth capability-token --ws-token-file /absolute/path
--ws-auth capability-token --ws-token-sha256 HEX
--ws-auth signed-bearer-token --ws-shared-secret-file /absolute/path
```

签名 bearer token 还可以配 `--ws-issuer`、`--ws-audience`、`--ws-max-clock-skew-seconds`。客户端在 WebSocket 握手时用 `Authorization: Bearer <token>` 出示凭据，app-server 在 JSON-RPC `initialize` 之前就强制认证。官方的建议是优先 `--ws-token-file`，不要把原始 token 写在命令行上；`--ws-token-sha256` 只在客户端把原始高熵 token 存在另一个本地密钥库里时用，哈希只是校验器，客户端手里仍然要有原 token。

**把终端界面接到远端。** 同一个监听器可以反过来用：app-server 跑在一台机器上，Codex CLI 的终端界面从另一台连过去。

```bash
codex app-server --listen ws://127.0.0.1:4500
codex --remote ws://127.0.0.1:4500
```

非本机连接要配 WebSocket 认证，并把连接放到 TLS 后面。token 不要写在命令行上，放进环境变量，只传变量名：

```bash
export CODEX_REMOTE_TOKEN="$(cat "$HOME/.codex/app-server-token")"
codex --remote wss://remote-host:4500 \
  --remote-auth-token-env CODEX_REMOTE_TOKEN
```

`--remote` 接受 `ws://`、`wss://`、`unix://`、`unix://PATH` 四种端点。明文 WebSocket 只用于本机或 SSH 端口转发的连接。

**共享远端的 Code Mode host。** 默认情况下 app-server 起一个本地的 Code Mode host。要在同一个 app-server 进程里让多个线程共享远端 host，把远端的 HTTP/2 gRPC 端点传给 `--code-mode-host`：

```bash
codex app-server --code-mode-host https://code-mode.example.com
```

远端 host 用 HTTPS，是为了保护工具的参数和结果；HTTP 只在回环地址或安全隧道里用。URL 只接受主机名和可选端口，凭据、路径、查询串、片段都不要带。客户端到 app-server 的连接是另一条，由 `--listen` 单独配置。

### 4.2 什么时候用它，而不是 SDK

| 需求 | 选择 | 理由 |
|---|---|---|
| 自动化作业、CI | SDK | 官方原话 |
| 只要“跑完拿最终回复” | SDK | `run()` 一行就是一轮 |
| 审批要弹到你自己的界面 | app-server | 审批是服务端发给客户端的请求，SDK 页面没有对应 API |
| 列历史、归档、分叉、回退会话 | app-server | `thread/list`、`thread/archive`、`thread/fork`、`thread/revert` |
| 逐字流式、命令输出增量 | app-server | `item/agentMessage/delta`、`item/commandExecution/outputDelta` |

这张表背后是一次取舍：SDK 用起来只有一行，是因为它替你把协议、握手、事件循环都封装掉了，也就拿不到协议层的细粒度控制。什么时候值得为了细粒度控制多写几百行客户端，看三个信号。

信号一，审批要进你自己的界面。审批在 app-server 里是服务端发给客户端的请求，SDK 页面没有对应的 API。你的产品要展示“Codex 想执行这条命令，批准还是拒绝”，就只能自己接这个请求。

信号二，会话是你的产品的一部分。列历史、归档、分叉、回退，这些方法只在 app-server 上有。SDK 的线程是拿来跑任务的，不是拿来给用户翻的。

信号三，用户要看着它干活。逐字的回复、命令输出的增量、计划的更新，都是 `item/*` 通知。`run()` 返回的时候，一切已经结束。

三个信号一个都没有，就别上 app-server：官方不支持把它用于生产负载，协议的字段和实验性方法会随版本变化，你得跟着生成 schema、更新客户端。

### 4.3 启动与握手

```bash
codex app-server                                   # 默认 stdio
codex app-server --listen ws://127.0.0.1:4500      # TCP WebSocket
codex app-server --listen unix://                  # 默认 Unix socket
```

握手顺序不能乱：先发 `initialize` 请求，带 `clientInfo`（`name`、`title`、`version`）；收到响应后发 `initialized` 通知；之后才能调别的方法。顺序错了会收到 `Not initialized`，重复握手收到 `Already initialized`。`clientInfo.name` 用来在 OpenAI Compliance Logs Platform 里标识你的客户端，面向企业的新集成，官方建议先联系 OpenAI 把名字加进已知客户端列表。

`initialize.params.capabilities` 里三项常用：`experimentalApi: true` 打开实验性方法与字段，不开的话服务端拒绝实验性方法，报 `<descriptor> requires experimentalApi capability`；`optOutNotificationMethods` 按方法名精确关闭某些通知，只做精确匹配；`mcpServerOpenaiFormElicitation` 允许下游 MCP 服务器发 OpenAI 扩展表单版的 `mcpServer/elicitation/request`。

握手成功后，服务端会返回它对上游服务呈现的 user agent 字符串，以及描述运行目标的 `platformFamily` 和 `platformOs`。能力里还有第四项 `requestAttestation`：加入之后，服务端可以发起 `attestation/generate` 请求，提供上游证明的桌面宿主回应一个不透明的 `{ "token": "..." }` 值。

带能力声明的握手长这样。这个例子同时打开了实验性 API，并关掉两种通知：

```json
{
  "method": "initialize",
  "id": 1,
  "params": {
    "clientInfo": {
      "name": "my_client",
      "title": "My Client",
      "version": "0.1.0"
    },
    "capabilities": {
      "experimentalApi": true,
      "optOutNotificationMethods": ["thread/started", "item/agentMessage/delta"]
    }
  }
}
```

关闭通知的三条规则：只做精确匹配，写 `item/agentMessage/delta` 只关这一种；未知的名字会被接受并忽略；它只作用于通知，管不到请求、响应和错误。什么时候用：客户端不渲染逐字输出，关掉 `item/agentMessage/delta`，能省掉一大块用不上的消息量。

实验性开关的边界要划清：省略 `capabilities` 或把 `experimentalApi` 设为 `false`，就留在稳定面上，服务端拒绝实验性的方法和字段；设为 `true` 才打开。VS Code 扩展自己握手用的名字是 `codex_vscode`，标题是 `Codex VS Code Extension`，它就是这个协议最成熟的参考客户端。

### 4.4 三个原语与生命周期

- 线程：用户和 Codex agent 的一次会话，里面装着轮次。
- 轮次：一次用户请求加随后的 agent 工作，里面装着条目，并流式推送增量。
- 条目：输入或输出的一个单元：用户消息、agent 消息、命令运行、文件改动、工具调用等。

生命周期六步：每条连接握手一次；起线程（`thread/start` 新建、`thread/resume` 续接、`thread/fork` 分叉）；`turn/start` 起轮次，可选字段覆盖模型、工作目录、沙箱策略；`turn/steer` 往正在跑的轮次追加输入；持续读 `item/*`、`turn/*` 通知；最后收 `turn/completed`，或在 `turn/interrupt` 之后收。官方页面给了 TypeScript、Go、Ruby 三种语言的最小客户端，照着改成你的语言即可。

下面是官方的 TypeScript 最小客户端，用 stdio 传输把六步走完：

```typescript
import { spawn } from "node:child_process";
import readline from "node:readline";
const proc = spawn("codex", ["app-server"], {
  stdio: ["pipe", "pipe", "inherit"],
});
const rl = readline.createInterface({ input: proc.stdout });
const send = (message: unknown) => {
  proc.stdin.write(`${JSON.stringify(message)}\n`);
};
let threadId: string | null = null;
rl.on("line", (line) => {
  const msg = JSON.parse(line) as any;
  console.log("server:", msg);
  if (msg.id === 0 && msg.result) {
    send({ method: "initialized", params: {} });
    send({
      method: "thread/start",
      id: 1,
      params: { model: "gpt-6.1-sol" },
    });
  }
  if (msg.method === "turn/completed") {
    if (msg.params?.turn?.status !== "completed") {
      console.error(msg.params?.turn?.error ?? "The turn did not complete.");
      process.exitCode = 1;
    }
    proc.stdin.end();
    rl.close();
  }
  if (msg.error) {
    console.error(msg.error);
    process.exitCode = 1;
    proc.stdin.end();
    rl.close();
  }
  if (msg.id === 1 && msg.result?.thread?.id && !threadId) {
    threadId = msg.result.thread.id;
    send({
      method: "turn/start",
      id: 2,
      params: {
        threadId,
        input: [{ type: "text", text: "Summarize this repo." }],
      },
    });
  }
});
send({
  method: "initialize",
  id: 0,
  params: {
    clientInfo: {
      name: "my_product",
      title: "My Product",
      version: "0.1.0",
    },
  },
});
proc.on("error", (error) => {
  console.error(error);
  process.exitCode = 1;
  rl.close();
});
proc.on("exit", (code) => {
  if (code !== 0) process.exitCode = code ?? 1;
});
```

这段代码值得逐段读懂，后面所有客户端都是在这个骨架上长的。

- 启动与分行：`spawn` 起子进程，stdin 和 stdout 接成管道；`readline` 把 `stdout` 按行切开，一行一条 JSON-RPC 消息。
- 发送：`send` 把对象序列化成一行写进 `stdin`。文件末尾那句 `initialize` 才是起点，前面对逐行事件的注册只是装好了处理逻辑。
- 握手：收到 `id` 为 0 的响应，立刻发 `initialized` 通知，接着发 `thread/start`。
- 起线程、起轮次：收到下一条响应并且带线程 ID，把它记下来，发 `turn/start`，输入是一个 `text` 条目。
- 收尾：等到 `turn/completed`，状态不是 `completed` 就把退出码置为 1，然后关掉 `stdin`、关闭逐行读取。收到 `error` 同样置非零退出码并收尾。子进程异常退出时，退出码原样透传。

几个刻意的简化，照搬之前要知道。它用固定的数值区分三个请求，真实客户端应该维护一个自增的请求号。它对服务端反发的请求（审批、表单 elicitation）没有任何处理，只会把它们当成普通消息打印出来。它把每条消息原样打印到控制台，生产环境里这会泄露会话内容。

### 4.5 方法地图

| 类别 | 方法 |
|---|---|
| 线程 | `thread/start`、`thread/resume`、`thread/fork`、`thread/list`、`thread/turns/list`、`thread/archive`、`thread/revert`、`thread/shellCommand` |
| 轮次与审查 | `turn/start`、`turn/steer`、`turn/interrupt`、`review/start` |
| 模型、管控与配置 | `model/list`、`permissionProfile/list`、`experimentalFeature/list`、`configRequirements/read`、`config/read`、`config/batchWrite` |
| 审批与输入（服务端发起） | `item/commandExecution/requestApproval`、`item/fileChange/requestApproval`、`item/tool/requestUserInput`、`mcpServer/elicitation/request` |
| MCP 与技能 | `mcpServerStatus/list`、`config/mcpServer/reload`、`mcpServer/tool/call`；`skills/list`、`skills/config/write` |

两条备注，都是容易出事的地方：

- `thread/shellCommand` 在沙箱之外以完整权限运行，不继承线程的沙箱策略，只给用户明确发起的命令用。`thread/revert` 只改历史，不动本地文件。
- `thread/list` 的 `sourceKinds` 省略或传 `[]` 时，默认只返回 `cli` 和 `vscode` 来源的线程，`exec`、`appServer` 等要显式带上才看得到。

上面的地图只列了主线。app-server 的方法远不止这些，下面三张表按场景补全，写客户端时按需取用。

**做会话管理。** 这一组方法让你不恢复线程也能读它、整理它：

| 方法 | 作用 | 要点 |
|---|---|---|
| `thread/read` | 按 ID 读线程元数据，不恢复、不订阅 | `includeTurns` 为 `false` 或省略时只返回摘要；返回的线程带运行时 `status` |
| `thread/turns/list` | 分页读取线程的轮次历史 | 默认最新在前；`itemsView` 决定条目是省略、摘要还是全量 |
| `thread/items/list` | 分页读取持久化的条目，可用 `turnId` 限定一轮 | 默认最旧在前；线程存储不支持条目分页时返回不支持方法的错误 |
| `thread/loaded/list` | 列出当前加载在内存里的线程 ID | — |
| `thread/name/set` | 给线程设用户可见的名字 | 发 `thread/name/updated` |
| `thread/goal/set`、`thread/goal/get`、`thread/goal/clear` | 管理 TUI 里 `/goal` 对应的持久化目标 | 目标非空且不超过 4,000 个字符；换新目标会重置用量统计 |
| `thread/metadata/update` | 更新线程存的 Git 元数据 | 省略字段保留原值，传 `null` 清除 |
| `thread/compact/start` | 触发历史压缩 | 立即返回 `{}`，进度走 `turn/*` 和 `item/*` 通知 |
| `thread/unsubscribe` | 取消本连接对线程的订阅 | 最后一个订阅者离开后，线程默认空闲 60 秒被卸载 |
| `thread/unarchive` | 把归档线程放回活动会话目录 | 发 `thread/unarchived` |
| `thread/delete` | 永久删除线程及其派生的子线程 | 临时线程不能删 |
| `thread/inject_items` | 往已加载线程的模型可见历史里追加原始 Responses API 条目 | 不开启新的用户轮次 |
| `thread/backgroundTerminals/clean`、`thread/backgroundTerminals/list`、`thread/backgroundTerminals/terminate` | 清理、列出、终止线程的后台终端 | 实验性，需要 `experimentalApi` |

**跑命令、起进程、看环境。**

| 方法 | 作用 | 要点 |
|---|---|---|
| `command/exec` | 在服务端沙箱里跑单条命令，不建线程 | 命令是数组形式，空数组会被拒绝；`sandboxPolicy` 和 `turn/start` 用同一种结构 |
| `command/exec/write`、`command/exec/resize`、`command/exec/terminate` | 给运行中的命令会话写 stdin、改终端大小、终止 | 设 `tty: true` 走 PTY，用 `processId` 跟进后续操作 |
| `command/exec/outputDelta` | 运行中命令的输出通知 | 设 `streamStdoutStderr: true` 才有 |
| `process/spawn`、`process/writeStdin`、`process/resizePty`、`process/kill` | 显式的进程控制：起进程、写 stdin、改终端大小、终止 | 实验性，在 Codex 的沙箱之外运行 |
| `environment/info` | 查看已配置的执行环境的 shell 和默认工作目录 | 实验性；`cwd` 可以是 `null` |
| `windowsSandbox/readiness`、`windowsSandbox/setupStart` | 检查 Windows 沙箱的就绪状态，必要时启动安装 | 返回 `updateRequired` 时才启动，完成时发 `windowsSandbox/setupCompleted` |

**管模型、功能开关、技能、插件和应用。**

| 方法 | 作用 |
|---|---|
| `modelProvider/capabilities/read` | 读模型与提供方组合的能力边界 |
| `experimentalFeature/list`、`experimentalFeature/enablement/set` | 列出功能开关及其生命周期阶段；在内存里修补运行时开关 |
| `collaborationMode/list` | 列出协作模式预设（实验性） |
| `skills/extraRoots/set`、`hooks/list` | 替换进程级的额外技能根目录；列出生命周期钩子 |
| `marketplace/add`、`marketplace/remove`、`marketplace/upgrade` | 添加、移除、刷新插件市场 |
| `plugin/list`、`plugin/read`、`plugin/install`、`plugin/uninstall`、`plugin/skill/read` | 读取与安装插件（开发中） |
| `app/installed`、`app/list`、`app/read` | 已安装应用的运行时状态、可用应用列表、应用元数据 |
| `mcpServer/oauth/login`、`mcpServer/resource/read` | 给 MCP 服务器发起 OAuth 登录；读单个 MCP 资源 |
| `tool/requestUserInput` | 替工具调用向用户提 1 到 3 个短问题（实验性） |
| `config/value/write` | 把单个配置键写进用户的 `config.toml` |
| `externalAgentConfig/detect`、`externalAgentConfig/import` | 探测并导入其它 agent 的配置、技能等产物 |
| `fs/readFile`、`fs/writeFile`、`fs/createDirectory`、`fs/getMetadata`、`fs/readDirectory`、`fs/remove`、`fs/copy`、`fs/watch`、`fs/unwatch` | 在绝对路径上操作文件的 v2 接口，变更时发 `fs/changed` |
| `feedback/upload` | 提交反馈报告 |
| `threadSection/create`、`threadSection/list`、`threadSection/update`、`threadSection/delete` | 把线程分到命名分区 |
| `thread/attachment/add`、`thread/attachment/list`、`thread/attachment/remove`、`thread/attachmentOwner/list` | 把 PR 这类资源关联到线程，并反查引用它的线程 |

三张表里有两处要留意。插件那一行的方法官方标着“开发中”，明说生产客户端先别调。`thread/inject_items` 作用在“已加载”的线程上，线程没加载时先 `thread/resume`。

**给历史界面取数据：`thread/list` 的过滤器。** 这个接口首先是给“会话列表”用的，结果默认按创建时间最新在前，过滤器在分页之前生效。

| 过滤器 | 取值 | 含义 |
|---|---|---|
| `cursor`、`limit` | 上一页返回的不透明游标 | 翻页；`limit` 不传时由服务端定一个合理的页大小 |
| `sortKey` | `created_at`（默认）、`updated_at`、`recency_at`、`section_position` | 排序键；按分区位置排序要同时给 `sectionId` |
| `sortDirection` | `asc` 或 `desc` | 省略时，分区位置升序，时间类的键降序 |
| `sectionId` | 分区 ID，或 `null` 表示未分区 | 省略则分区和未分区的线程都列 |
| `excludedThreadIds` | 最多 100 个线程 ID | 排除已经在屏幕上的线程；重复的 ID 也占这 100 个的额度 |
| `modelProviders` | 提供方列表，`[]` 表示全部 | 省略或 `null` 时用当前配置的提供方 |
| `sourceKinds` | 来源列表 | 省略或 `[]` 只返回 `cli` 和 `vscode` |
| `archived` | `true` 只列归档线程 | 省略或 `false` 列未归档的 |
| `cwd` | 路径或路径数组 | 会话工作目录精确匹配 |
| `useStateDbOnly` | `true` 则只查状态数据库 | 不扫描 JSONL 日志来修复元数据 |
| `searchTerm` | 区分大小写的文本片段 | 匹配提取出的线程标题 |
| `parentThreadId`、`ancestorThreadId` | 线程 ID | 直接子线程、任意深度的后代；实验性，两者不能同用 |

`sourceKinds` 能填的值：`cli`、`vscode`、`exec`、`appServer`、`subAgent`、`subAgentReview`、`subAgentCompact`、`subAgentThreadSpawn`、`subAgentOther`、`unknown`。默认只给交互来源，可以这么理解：列表界面默认展示的是人在终端和编辑器里开的会话，自动化建的线程要主动要求才出现。翻到 `nextCursor` 为 `null` 就是最后一页。

**线程什么时候被卸载。** `thread/unsubscribe` 的响应状态有三种：`unsubscribed`（本连接原本订阅着，现已移除）、`notSubscribed`（本连接本来就没订阅）、`notLoaded`（线程没加载）。最后一个订阅者离开之后，线程不会立刻消失，而是空闲满 60 秒才被卸载，这个间隔由 `thread_unload_delay_secs` 调整。卸载时服务端先发一条状态为 `notLoaded` 的 `thread/status/changed`，再发 `thread/closed`。

**分叉：从同一份历史开出另一条路。** `thread/fork` 把线程的历史复制进一个新的线程 ID，并发出 `thread/started`。三个参数控制复制到哪里：`lastTurnId` 表示复制到这一轮为止，后面的轮次不要；源线程正在跑时，不能给一个进行中的 `lastTurnId`，省略它则分叉里记下一个中断标记；`ephemeral: true` 建一个只存在内存里的分叉，不出现在线程列表里。返回的线程带 `forkedFromId`，`sessionId` 沿用它来自的那条根线程。分页线程的临时分叉要求同时带 `excludeTurns: true`。

**回退：只改历史，不动文件。** `thread/revert` 把 `beforeTurnId` 指定的那一轮和之后的全部轮次从历史里移掉。它不回退本地文件，临时线程和旧式历史的线程都不支持，线程没加载要先恢复。返回的 `thread.turns` 永远是空的，保留的历史要用返回的两个游标配 `sortDirection: "desc"` 去分页取。旧方法 `thread/rollback` 已经移除，调用会报未知方法。

**在线程里跑一条 shell 命令。** `thread/shellCommand` 立即返回 `{}`，进度走标准的轮次和条目通知。线程正有一轮在跑时，命令作为那一轮的辅助动作执行，格式化后的输出注入那一轮的消息流；线程空闲时，app-server 为它单起一轮。`timeoutMs` 省略或传 `null` 是一小时的默认值，`0` 表示立即超时，负值会被拒绝。它是沙箱外的全权限执行，所以只给用户明确发起的命令用，比如在界面上提供的一个终端入口。

**起线程和恢复线程的几个细节。** `thread/start` 可以带 `serviceName`，app-server 会用它给线程级指标打标签。`thread/start`、`thread/resume`、`thread/fork` 都返回 `instructionSources`，即已加载的指令文件路径。新建的持久本地线程默认用分页历史，历史要用 `thread/turns/list` 和 `thread/items/list` 取；显式把 `historyMode` 设成 `"legacy"` 或 `"paginated"` 是实验性的。恢复一个已保存的会话时，带上 `excludeTurns: true` 只拿元数据和实时会话状态，避免把整段历史塞进响应；分页线程的全量历史响应已经废弃，会带 `deprecationNotice`。恢复本身不会更新 `thread.updatedAt`，要等你在上面起一轮。模型和 rollout 里记录的不同，Codex 会发一条警告，并在下一轮套用一次性的换模型指令。

### 4.6 `turn/start` 的参数

| 参数 | 必填 | 取值与含义 |
|---|---|---|
| `threadId` | 是 | 目标线程 |
| `input` | 是 | 条目数组：`text`、`image`（带 `url`）、`localImage`（带 `path`），以及 `skill`、`mention` 等输入项 |
| `cwd`、`model`、`effort`、`summary` | 否 | 逐轮覆盖；资料示例值有 `"gpt-6.1-sol"`、`"low"`、`"medium"`、`"concise"` |
| `approvalPolicy` | 否 | 资料示例值 `"never"`、`"on-request"` |
| `sandboxPolicy` | 否 | `readOnly`、`workspaceWrite`、`dangerFullAccess`、`externalSandbox` |
| `outputSchema` | 否 | JSON Schema，只作用于当前这一轮 |

规则：逐轮覆盖的模型、推理强度、工作目录、沙箱策略、摘要设定，一旦指定就成为同一线程后续轮次的默认值；`outputSchema` 例外。`turn/steer` 不接受这些覆盖。

表里没放下的几个参数，同样按“这一轮要什么”来读：

| 参数 | 作用 | 规则 |
|---|---|---|
| `serviceTierForTurn` | 只给这一轮换服务档位，`"default"` 是标准速度 | 省略则继承线程的档位 |
| `serviceTier` | 给这一轮和之后的轮次换档位 | — |
| `toolOutput` | 以你自己客户端跑出来的工具输出开头：非空的 `name`、可选的 `namespace`、`output` | 此时 `input` 必须是空数组，两者不能同时有内容 |
| `collaborationMode` | 协作模式 | 其中 `settings.developer_instructions: null` 的意思是“用所选模式的内置指令”，不是清空 |

`toolOutput` 的输出在对话里保持工具输出的身份，在通知和持久化历史里是一条 `functionCallOutput` 条目。如果线程上已经有一轮在跑，Codex 把这份输出排进那一轮。

线程级用的是旧字段 `sandbox`。开了实验性 API 的客户端可以改传一个命名的权限档案 `permissions`，两者不能同时发。先用 `permissionProfile/list` 带上项目的 `cwd`，查有哪些档案、托管要求允许哪些。

沙箱策略除了类型，还能细到“能读哪些目录”。`readOnly` 用 `access`，`workspaceWrite` 用 `readOnlyAccess`，默认都是完全访问，也可以给受限的根目录：

```json
{
  "type": "workspaceWrite",
  "writableRoots": ["/Users/me/project"],
  "readOnlyAccess": {
    "type": "restricted",
    "includePlatformDefaults": true,
    "readableRoots": ["/Users/me/shared-read-only"]
  },
  "networkAccess": false
}
```

`includePlatformDefaults: true` 在 macOS 上会追加一份精选的平台默认 Seatbelt 策略。目的是让受限读取的会话里工具仍然好用，又不必把整个 `/System` 目录都放开。`externalSandbox` 类型下，`networkAccess` 取 `restricted` 或 `enabled`；`workspaceWrite` 下它仍是布尔值。

**三个容易漏的轮次操作。** `turn/steer` 要带 `expectedTurnId`，且必须和当前活跃的轮次一致；线程上没有活跃轮次时请求失败；它不产生新的 `turn/started`，也不接受模型、工作目录、沙箱策略、输出 schema 这些轮次级的覆盖。`turn/interrupt` 成功返回 `{}`，那一轮以 `interrupted` 结束。显式调用技能是在文本输入里写 `$<skill-name>`，同时加一个 `skill` 输入项；官方建议把这一项带上，服务端会直接注入完整的技能指令，不用靠模型自己去解析名字。省略它，模型照样会解析标记并去找技能，只是会多出延迟。

### 4.7 审批：服务端反过来找你

按用户的 Codex 设置，命令执行和文件改动可能需要审批。app-server 会给客户端发一个 JSON-RPC 请求，客户端回一个决定：

- 命令执行：`accept`、`acceptForSession`、`decline`、`cancel`，或 `{ "acceptWithExecpolicyAmendment": { "execpolicy_amendment": ["cmd", "..."] } }`。
- 文件改动：`accept`、`acceptForSession`、`decline`、`cancel`。

命令审批的顺序，文件改动同构：`item/started` 给出挂起的 `commandExecution` 条目；`item/commandExecution/requestApproval` 带着 `itemId`、`threadId`、`turnId` 和可选的 `reason`、`command`、`cwd`、`availableDecisions` 等字段发来；客户端回一个决定；`serverRequest/resolved` 确认请求已被应答或清除；最后 `item/completed` 给出 `status` 为 `completed`、`failed` 或 `declined` 的最终条目。

出现 `networkApprovalContext` 时，问的是受管的网络访问，当前 v2 schema 暴露目标 `host` 和 `protocol`，客户端要渲染成网络专用的提示。另有三类请求同理：`item/tool/requestUserInput` 是向用户提 1 到 3 个短问题；`item/permissions/requestApproval` 是内置 `request_permissions` 工具请求权限，回应的 `permissions` 只放你批准的那部分，`scope` 给 `"session"` 才对后续轮次持续有效；`mcpServer/elicitation/request` 是 MCP 服务器要表单或确认 URL 流程，用 `action` 回 `"accept"`、`"decline"` 或 `"cancel"`。

审批请求里还有几个字段，决定了你的界面怎么画、日志怎么记。

- 命令审批的请求体里，除前面列的字段外还有可选的 `commandActions`、`proposedExecpolicyAmendment`、`networkApprovalContext` 和 `availableDecisions`。开了实验性 API 之后，还可能带实验性的 `additionalPermissions`，描述这次命令请求的单条沙箱访问；里面的文件路径在线上都是绝对路径。
- 网络审批按目的地分组：主机、协议和端口都相同的并发请求，共用一个提示。所以一条批准可能放行多个排队的请求，同一主机的不同端口则分开问。
- 文件改动审批的请求体比命令审批少了命令相关的字段，多一个可选的 `grantRoot`，其余相同。
- `item/tool/requestUserInput` 的参数里有 `autoResolutionMs`：一个毫秒级的整数超时，或者 `null`。有它时，宿主客户端可以在用户没回答的情况下到点自动了结这个提示。请求被新一轮的启动、轮次完成或轮次中断清掉时，服务端同样发 `serverRequest/resolved`。
- 权限请求的参数里还带 `environmentId` 和 `cwd`；`scope` 省略时默认按 `"turn"` 算。

elicitation 的两种形态，字段不一样。表单的 `mode` 为 `"form"` 或 `"openai/form"`，带 `message` 和 `requestedSchema`；URL 流程的 `mode` 为 `"url"`，带 `message`、`url` 和 `elicitationId`。接受时要把所请求的 `content` 带上，拒绝或取消时 `content` 为 `null`。

还有两类审批值得单列。动态工具是你自己注册给线程的工具，调用时 app-server 依次发 `item/started`（条目类型 `dynamicToolCall`）、向客户端发 `item/tool/call` 请求、收客户端的返回内容、最后发 `item/completed`；它和 `thread/start` 上的 `dynamicTools` 都是实验性 API。工具名和命名空间要符合 Responses API 的命名约束，并且避开 Codex 内置工具占用的保留命名空间。应用（连接器）的工具调用带副作用时也可能要审批：服务端用 `tool/requestUserInput` 给出接受、拒绝、取消等选项；带破坏性注解的工具一定触发审批，哪怕它同时声明了更低的权限提示；用户拒绝或取消，对应的 `mcpToolCall` 条目以错误结束，工具不会执行。

### 4.8 事件与错误

| 通知 | 含义 |
|---|---|
| `turn/started`、`turn/completed` | 轮次开始；结束时 `turn.status` 为 `completed`、`interrupted` 或 `failed` |
| `turn/diff/updated`、`turn/plan/updated` | 本轮文件改动的聚合 unified diff；agent 的计划。两者目前带着空的 `items` 数组，条目的真相在 `item/*` 通知里 |
| `item/*` | `item/started`、`item/completed` 是条目的开始与结束，以 `item/completed` 为准；`item/agentMessage/delta`、`item/commandExecution/outputDelta` 是流式增量，按顺序追加 |

错误码记三类：`-32600` 是关停中拒绝新请求、未知的 `modelProvider`、当前提供方与线程保存的不一致（`data.type` 为 `modelProviderMismatch`）；`-32602` 是参数无效；`-32001` 是 WebSocket 模式下入队满，按指数退避加抖动重试。

`turn/completed` 失败时带 `error`，其 `codexErrorInfo` 常见值有 `contextWindowExceeded`、`usageLimitExceeded`、`badRequest`、`unauthorized`、`sandboxError`。方法和字段都以你装的那个版本为准，官方给了生成命令：

```bash
codex app-server generate-ts --out ./schemas
codex app-server generate-json-schema --out ./schemas
```

上面那张表只是事件的主干。写界面时还会碰到下面这些，一并列出。

**线程级的通知。** 起线程或恢复线程之后，传输流上除了轮次和条目事件，还有 `thread/started`、`thread/archived`、`thread/unarchived`、`thread/closed`、`thread/status/changed`，以及确认请求已被应答的 `serverRequest/resolved`。`thread/tokenUsage/updated` 给活跃线程送用量更新，做成本面板就盯它。另有两类非致命的警告事件：`configWarning` 针对可恢复的配置或初始化问题，`warning` 针对运行时警告。

**轮次里还能来的事件。** `turn/diff/updated` 带本轮所有文件改动的聚合 unified diff；`turn/plan/updated` 在 agent 给出或修改计划时发，计划的每一步是一个带状态的条目，状态取 `pending`、`inProgress` 或 `completed`。`hook/started` 和 `hook/completed` 对应同步执行的生命周期钩子，异步钩子不发。服务端的模型侧也有事件：`model/rerouted` 表示请求被路由到了另一个模型，`model/safetyBuffering/updated` 表示响应进入了暂时的安全缓冲，`model/verification` 表示需要额外的账号验证。

**条目的类型。** `ThreadItem` 是一个带标签的联合类型，轮次响应和 `item/*` 通知里装的都是它：

| 类型 | 内容 |
|---|---|
| `userMessage` | 用户的输入，`content` 是 `text`、`image` 或 `localImage` 的列表 |
| `agentMessage` | 累积的回复；`phase` 取 `commentary`、`partial_answer` 或 `final_answer`，其中 `partial_answer` 是稳定的答案文本，后面可能还有输出或工具调用 |
| `reasoning` | `summary` 是流式的推理摘要，`content` 是原始推理块 |
| `commandExecution` | 命令、工作目录、状态、聚合的输出、退出码、耗时 |
| `fileChange` | 提议的编辑，每项带路径、类型和 diff |
| `mcpToolCall` | MCP 工具调用的服务器、工具、参数、状态和结果 |
| `dynamicToolCall` | 客户端执行的动态工具调用 |
| `collabToolCall` | 线程之间的协作调用 |
| `webSearch` | agent 发起的网页搜索，`action` 的类型有 `search`、`openPage`、`findInPage` |
| `imageView` | agent 调用了图片查看工具 |
| `plan` | 计划模式下的计划文本，以 `item/completed` 里的最后一条为准 |
| `enteredReviewMode`、`exitedReviewMode` | 审查开始、结束时发出，后者带最终的审查文本 |
| `contextCompaction` | Codex 压缩了对话历史 |

旧的 `thread/compacted` 通知已经废弃，改看 `contextCompaction` 条目。

**流式增量。** 除了回复和命令输出的增量，还有几种。`item/plan/delta` 流式推送计划文本，但最终的 `plan` 条目不一定等于增量拼起来的结果，所以界面可以边收边显示，落盘以最终条目为准。`item/reasoning/summaryTextDelta` 推送可读的推理摘要，`summaryIndex` 在新的一节开始时递增；`item/reasoning/summaryPartAdded` 标记摘要分节的边界；`item/reasoning/textDelta` 推送原始推理文本，前提是模型支持。`item/fileChange/outputDelta` 是为旧式补丁文本保留的兼容通知，当前版本已经不再发，改看 `fileChange` 条目和 `turn/diff/updated`。

**错误的另外几种样子。** app-server 优雅关停期间拒绝新请求时，错误码同样是 `-32600`，`data.reason` 为 `serverShuttingDown`。`error` 通知里嵌着一个带 `message` 的错误对象，`codexErrorInfo` 可以是 `null`。`willRetry` 为 `true` 表示服务端会重试，这一轮仍然活跃；重试不成立，这一轮才以 `failed` 结束。上游请求失败时，`codexErrorInfo` 是一个对象，比如 `{ "httpConnectionFailed": { "httpStatusCode": 503 } }`。

### 4.9 从已移除的 `codex mcp-server` 迁移

`codex mcp-server` 命令和独立的 `codex-mcp-server` 二进制都已移除。凡是拉起这两者的集成，升级 Codex 之前必须迁移；那一页原来的 MCP 工具参考和 Agents SDK 示例都不再受支持。

- 换的是协议。app-server 用自己的 JSON-RPC 协议，它不是 MCP 服务器，也不是 MCP 客户端的直接替代品，集成要改成 app-server 协议。
- 原来靠 MCP 工具做的事，对应到 app-server 的方法：起会话是 `thread/start` 加 `turn/start`，续接是 `thread/resume`，事件是 `item/*` 与 `turn/*` 通知。
- 方向别搞反。Codex 连接外部 MCP 服务器的能力没动，照旧用 `codex mcp` 管理；被移除的是“把 Codex 自己托管成一个 MCP 服务器”。

迁移时有一个验收点容易被跳过：app-server 不是 MCP 服务器的直接替代品。协议换了，原来按 MCP 工具语义写的调用要逐个重写，不是换个地址就能跑。

协议层面的差别见 [MCP 协议原理](../agent开发/06-MCP协议原理.md)。

### 4.10 审查、模型列表与功能开关

**审查。** `review/start` 在给定的线程上启动 Codex 的审查器，流式推送审查条目。目标有四种：`uncommittedChanges` 审未提交的改动，`baseBranch` 和某个分支比，`commit` 审一个指定的提交，`custom` 是自由格式的指令。`delivery` 省略或传 `"inline"`，审查就在这个线程里进行。想要一次独立的审查，先用 `thread/fork` 带上已有历史，或用 `thread/start` 开一条新线程，再用新的线程 ID 调 `review/start`。

审查开始时先来一条带 `enteredReviewMode` 条目的 `item/started`。结束时是带 `exitedReviewMode` 条目的 `item/started` 和 `item/completed`，最终的审查文本在后者里，客户端用它来渲染结果。

**模型列表。** `model/list` 是给模型选择器喂数据的：每个条目带支持的推理强度、建议的默认强度、是否隐藏、是否默认，以及输入模态。官方的响应样例里，模型的 `defaultReasoningEffort` 是 `"medium"`，`inputModalities` 是 `["text", "image"]`。

三点使用规则。可用的模型、推理强度和默认值取决于客户端和账号，用返回的值，不要把样例写死。默认只返回选择器里可见的模型，要全量就传 `includeHidden: true`。老版本的模型目录没有 `inputModalities` 字段，按 `["text", "image"]` 处理。

两个要避开的坑：`supportsPersonality` 是已废弃的兼容字段，恒为 `false`，模型不再支持个性选择。传了未知的 `modelProvider` 会得到 `-32600`，`data.type` 为 `modelProviderNotConfigured`；选中的提供方不再满足托管要求时，同样返回 `-32600`，并要求客户端重启 Codex。

**功能开关。** `experimentalFeature/list` 列出功能开关及其生命周期阶段，`stage` 取 `beta`、`underDevelopment`、`stable`、`deprecated` 或 `removed`。非 beta 的开关，展示名、描述和公告可能是 `null`，界面上要能处理这三种空值。

## 五、程序化认证：access token 与 service account

### 5.1 access token：以工作区身份跑

Codex access token 是权限范围限定在 Codex 的 ChatGPT 工作区凭据，让受信的非交互本地流程（Codex CLI 和基于 app-server 的自动化）以 ChatGPT 工作区身份通过认证。目前支持 ChatGPT Business 和 Enterprise 工作区。在管理控制台的 [Access tokens](https://chatgpt.com/admin/access-tokens) 创建，每个 token 属于创建者和该用户的工作区，充当自动化流程的 agent 身份。

先问一句：Platform API key 够用就继续用 API key，只有受信的本地流程确实需要 ChatGPT 工作区访问、工作区托管的权益或企业管控时才换。要触发已发布的 ChatGPT 工作区 agent，需要的是 Workspace Agents 权限，Codex 专用的 token 认证不了。

开启要两头都打开：工作区所有者在 [Workspace settings > Permissions & roles](https://chatgpt.com/admin/permissions) 里开 Allow users to create personal access tokens（没有这个区块，就在 Codex and Work Local 或 Codex Local 里开 Allow members to use Codex access tokens）；再给流程负责人开本地 Codex 权限，即 Allow members to use Codex and Work Locally 或 Allow members to use Codex locally。access token 权限只管能不能建 token，关掉本地 Codex 权限会暂停该成员名下活跃的 token，但不吊销。

创建：Access tokens 页点 Create，起个说明用途的名字（官方举例 `release-ci`、`nightly-docs-check`），Scopes 选 Codex，选有限有效期（7、30、60、90 天），Create 后立刻复制，关掉对话框就再也看不到。

用在 CLI 上有两种方式：

```bash
export CODEX_ACCESS_TOKEN="<access-token>"
codex exec --json "review this repository and summarize the top risks"
```

第一种不落盘，适合临时自动化和共享的 runner。第二种是 `printf '%s' "$CODEX_ACCESS_TOKEN" | codex login --with-access-token`，把 agent 身份凭据存进 Codex CLI 的认证存储，适合受信机器。`codex app-server` 同样认这两种方式，但别把它当远程连接的传输 token 复用。轮换四步：建新 token，更新 runner 或密钥管理器里的值，用新 token 跑一次冒烟测试，再到 Access tokens 页吊销旧的。

吊销权限是对称的：工作区所有者和管理员能吊销工作区里的任何 token，有 access token 权限的成员只能吊销自己建的。

**它为什么适合“受信的本地流程”。** 客户端在一次运行开始时校验 token，并把这次运行绑到工作区身份上。所以运行用的是创建者的访问权限，并且会出现在工作区的治理数据里。官方列了四种用途：受信自动化发起的 `codex exec` 作业；需要可重复、非交互的 CLI 运行的本地脚本；受信的 app-server 自动化；要把用量归到一个 ChatGPT 工作区用户、而不是一个 API 组织 key 的企业流程。最后一种是 access token 和 API key 最实质的差别：前者记账记在“人”身上，后者记在 key 所属的组织上。

**有效期。** 工作区所有者可以在 Workspace settings > Permissions & roles 里给新 token 设一个最长有效期（Access token expiration limit），和前面的开关在同一页。这个上限只管新建的 token，已有 token 保持原来的有效期。带 scope 的个人 access token 必须设有效期；早期的 Codex-only 对话框可能提供 No expiration，除非组织批准并且按固定计划轮换，否则别选。自定义有效期最短是一天。被吊销或过期的 token 不能再发起新的认证运行。对话框里如果列出了要求的 Codex CLI 版本，先把 CLI 升到那个版本或更高。

**权限模型。** 两个权限各管一件事。access token 权限只管能不能建 token，它不授予桌面应用、Codex CLI 或 IDE 扩展的访问权，也不改变成员的席位类型、内置的工作区角色或本地运行时权限档案。本地 Codex 权限才管能不能在本地用 Codex。一个成员要跑 token 认证的 Codex 流程，两样都得有；也可以有本地 Codex 权限而没有建 token 的权限。

| 能力 | 工作区所有者和管理员 | 有 access token 权限的成员 | 没有 access token 权限的成员 |
|---|---|---|---|
| 打开 Access tokens 页 | 可以 | 可以 | 不可以 |
| 创建 access token | 可以，为自己的 ChatGPT 工作区身份 | 可以，为自己的 ChatGPT 工作区身份 | 不可以 |
| 列出 access token | 工作区列表，含每个 token 的创建者 | 只有自己建的 | 不可以 |
| 在页面上吊销 token | 工作区里的任何 token | 只有自己建的 | 无页面访问权 |
| 授予或移除 access token 权限 | 仅工作区所有者 | 不可以 | 不可以 |
| 管理其它本地客户端或 Codex cloud 设置 | 可以，按工作区管理员权限 | 不可以，除非所有者授权 | 不可以 |

一句话：所有者和管理者在工作区层面管访问；成员有了 access token 权限，能建和管自己的 token，但这个权限既不是管理员权限，也碰不到别人的 token。

**两个排障入口。** Access tokens 页面返回 404 或 forbidden，找所有者确认角色里有没有建 token 的那项权限，以及本地 Codex 权限是否开着。`codex login --with-access-token` 失败，先确认复制的是生成的 access token，而不是浏览器会话 token 或 Platform API key；再确认它还在有效期内、没被吊销，并且所属用户有本地 Codex 权限。

### 5.2 service account：不挂在某个员工名下

access token 代表创建它的那个人。CI runner、定时任务、共享集成要的是不依赖员工账号的身份，这就是 service account：每个流程拿到自己的 ChatGPT 工作区身份，组、角色、访问控制、可审计性与真人一样。只有工作区所有者和管理员能建，且仅在按量付费套餐上可用。

- 建账号：[Service accounts](https://chatgpt.com/admin/service-accounts) 页点加号，起名（官方举例 `release-automation`）。
- 配插件：在账号自己的 Plugins 里加，不继承创建者的插件和已连接的应用。
- 建 token：在账号详情页的 Access tokens 里点 Create token，确认 Codex scope 和有效期。token 代表的是 service account，不是点按钮的人。
- 分配角色和组：直接给它分配，同样不继承创建者的权限。

代管这个账号的共享账号角色分三种：User 能建 token、不能配插件，Configure 能配插件和启停账号、不能建 token，Manager 两者都能。它和账号自己被赋予的工作区角色是两回事。

运行要求 Codex CLI 0.142.0 或更高，凭据同样走 `CODEX_ACCESS_TOKEN`。规模化管理走 Admin API，读要 `chatgpt.enterprise.service_account.read`，写要 `chatgpt.enterprise.service_account.write`。官方点名的风险是凭据泄露、runner 不受信、多人共用一个身份、凭据长期不轮换、scope 选错：token 进密钥管理器，只上受信 runner，一个流程负责人一个 token，设有限有效期，按需授权限。

创建环节有三处细节。官方的演示以 GitHub 场景为例，走的就是建账号、配插件、建 token、分配组和角色这四步。完整的 token 只显示一次，保存要趁当下；可选哪些有效期由工作区策略决定。代管账号的人里，Configure 和 Manager 还能启用或禁用账号；只有工作区所有者和管理员能创建、删除和分享账号，代管的人始终是用自己的 ChatGPT 账号登录去做这些事的。

**在 runner 上怎么给。** CI 里通过密钥管理器或 runner 的 secret 提供 token。把登录存下来只适合受信机器；共享或临时的 runner 上，只用 `CODEX_ACCESS_TOKEN` 环境变量，不要存登录。

**用量和归属。** 运行记在 service account 名下。工作区分析和审计记录还能查出是谁建的 token、谁改过账号设置，事件的覆盖范围以 Admin API 参考为准。两条硬规则：禁用或删除账号都会吊销它全部活跃的 token；被禁用的账号可以用新 token 重新启用，删除不能撤销。

**用 SCIM 批量开账号。** 工作区支持通过 SCIM 配置 service account 时，在身份提供方里把 `userType` 设成 `ServiceAccount`：

```json
{
  "schemas": ["urn:ietf:params:scim:schemas:core:2.0:User"],
  "userName": "svc-codex-release@company.example",
  "displayName": "Codex release automation",
  "active": true,
  "userType": "ServiceAccount"
}
```

把身份分配到工作区和所需的组，再同步。账号的名字、组成员关系和生命周期由身份提供方管理，SCIM 托管的账号在 ChatGPT 里不能改名或删除。

**用 Admin API 规模化管理。** 要用一枚 ChatGPT Admin API key。读操作要 `chatgpt.enterprise.service_account.read`，写操作要 `chatgpt.enterprise.service_account.write`。service account 自己的 token 不能用来调 Admin API，管理凭据和运行凭据是两样东西。

| 账号操作 | 方法 | 做什么 |
|---|---|---|
| 列出账号 | `GET` | 返回工作区的 service account |
| 创建账号 | `POST` | 创建一个命名的 service account |
| 查看账号 | `GET` | 返回一个 service account |
| 启用或禁用 | `PATCH` | 更新账号的 `enabled` 值 |
| 删除账号 | `DELETE` | 移除账号并吊销它的 token |

| token 操作 | 方法 | 做什么 |
|---|---|---|
| 列出 token | `GET` | 返回账号的 token 元数据 |
| 创建 token | `POST` | 创建一个带 scope 的 access token |
| 吊销 token | `DELETE` | 永久吊销一个 token |

创建账号用 `POST /v1/manage/workspaces/{workspace_id}/service-accounts`；账号更新只改 `enabled`。比如建一个 30 天后过期的 Codex token：

```json
{
  "name": "production-release-runner",
  "ttl": 2592000,
  "scopes": ["chatgpt.workspace.feature.allow-codex-local-access.access"]
}
```

`ttl` 是 token 的生存期，单位是秒，样例里的 2592000 就是 30 天。有限生存期必须小于一年，并且遵守工作区的有效期策略。完整的 `access_token` 只在创建时返回一次。Admin API 也能列出、添加、更新、移除共享账号的访问，角色值是 `manager`、`configurer`、`user`，其中 `configurer` 在 ChatGPT 界面上显示为 Configure。

## 六、踩坑

| 症状 | 原因 | 解法 |
|---|---|---|
| 脚本升级后 `--full-auto` 不认 | 官方已不再支持 | 改 `--sandbox workspace-write`，或 `--approve-for-me` |
| 项目配置、项目里的 MCP 服务器在 CI 里没生效 | `codex exec` 只对受信任项目加载 | 加 `--trust`；它和 `--ignore-user-config` 互斥，且会持久化 |
| 同一 job 里的测试读得到 API key | key 设成了 job 级环境变量 | 只给 Codex 那一步；GitHub Actions 用 `openai/codex-action` |
| SDK 或 `exec` 建的线程在 `thread/list` 里找不到 | `sourceKinds` 省略或为 `[]` 时，默认只返回 `cli` 和 `vscode` | 显式传 `sourceKinds`，带上 `exec`、`appServer` 等 |
| 续接线程报 `-32600`，`data.type` 为 `modelProviderMismatch` | 当前配置的模型提供方和线程保存的不一致 | 切回原提供方，或用 `thread/fork` 在当前提供方上开新线程 |
| 把 app-server 的 WebSocket 监听暴露到公网 | 非回环地址的监听器默认允许未认证连接 | 明文 WebSocket 只用于本机或 SSH 端口转发；要远程就配 `--ws-auth` |

表里每一条都是同一个根源的不同表现：**无人值守的环境里，默认值不是为你准备的。**

`--full-auto` 不认，是因为官方已经不再支持这个参数，能走的是 `--sandbox workspace-write` 和 `--approve-for-me` 两条路。项目配置不生效，是因为项目里的 MCP 服务器能在沙箱外执行命令，信任必须显式给出。API key 泄露，是因为环境变量对整个进程树可见，而同一个 job 里的构建脚本和测试都在这棵树里。SDK 或 `exec` 建的线程在列表里找不到，是因为 `thread/list` 默认只给交互来源。`modelProviderMismatch`，是因为线程里存着当时的提供方，和现在配置的对不上。WebSocket 监听暴露到公网，是因为推广期的非回环监听器默认不认证。

协议和凭据这两层还会继续出问题，接着往下排：

| 症状 | 原因 | 解法 |
|---|---|---|
| 调任何方法都收到 `Not initialized` | 没握手就发请求 | 先发 `initialize`，收到响应后发 `initialized` |
| 重复握手收到 `Already initialized` | 每条连接只能握手一次 | 复用连接，别重复初始化 |
| 报 `<descriptor> requires experimentalApi capability` | 用了实验性的方法或字段，却没声明能力 | `initialize` 时把 `experimentalApi` 设为 `true` |
| `model/list` 返回 `-32600`，`data.type` 为 `modelProviderNotConfigured` | 传了未配置的 `modelProvider` | 用配置里已有的提供方名，或省略它用默认 |
| WebSocket 模式下收到 `-32001` | 入站队列已满 | 按指数增长的延迟加抖动重试 |
| 恢复线程的响应里带 `deprecationNotice` | 分页线程的全量历史响应已废弃 | 传 `excludeTurns: true`，历史改用分页方法取 |
| `thread/rollback` 报未知方法 | 方法已移除 | 改用 `thread/revert` |
| `thread/items/list` 报不支持的方法 | 当前的线程存储不支持条目分页 | 改用 `thread/turns/list`，并把 `itemsView` 设为 `full` |
| `thread/items/list` 返回 `-32602` | 条目锚点缺 `turnId`、ID 为空，或条目不属于该轮 | 带上 `turnId` 和有效的锚点 |
| 用 `thread/revert` 失败 | 线程是临时线程或旧式历史，或者还没加载 | 先恢复线程；临时线程和旧式历史不支持 |
| 临时分叉被拒 | 分页线程的临时分叉要求 `excludeTurns: true` | 带上这个参数 |
| 最小客户端碰到审批就退出 | 官方的最小客户端不处理服务端反发的请求，Go 版遇到会直接报错 | 在它的骨架上补上审批和表单请求的应答 |
| Access tokens 页面 404 或 forbidden | 角色里没有建 token 的权限，或没开本地 Codex 权限 | 找工作区所有者确认 |
| `codex login --with-access-token` 失败 | 复制的不是生成的 access token，或 token 已失效、过期 | 重新生成并核对；确认所属用户有本地 Codex 权限 |

## 七、读完去看哪

这篇把“怎么把 Codex 嵌进别的东西”讲完了，每一节都留了一个口子通向别的篇。

- 权限。`codex exec` 的四道闸、SDK 的沙箱预设、app-server 的审批请求，底层是同一套沙箱和审批机制。那一套怎么分层、每种策略能做什么，看 [沙箱审批与安全](./08-沙箱审批与安全.md)。
- 配置。SDK 的配置覆盖、`--ignore-user-config`、`config/read`，操作的都是同一份配置体系，键的含义和分层的优先级看 [配置详解](./05-配置详解.md)。
- 扩展。app-server 里的 `skills/list`、`mcpServerStatus/list` 只是入口，技能怎么写、MCP 服务器怎么配，看 [Skills 与插件](./06-Skills与插件.md) 和 [MCP 与 Hooks](./07-MCP与Hooks.md)。
- 云端。`codex exec` 跑在你自己的 runner 上；想让 OpenAI 托管的环境替你跑任务，看 [Cloud 与自动化](./09-Cloud与自动化.md)。
- 企业管控。access token、service account、托管设置和 `configRequirements/read`，是企业管控的几块拼图，合起来看 [企业管控与网关](./12-企业管控与网关.md)。
- 协议本身。app-server 是照着 MCP 的样子设计的双向 JSON-RPC，两者的握手为什么像、差在哪，看 [MCP 协议原理](../agent开发/06-MCP协议原理.md)。
- 流式与结构化输出。`--json` 的事件流、`item/*` 的增量、`--output-schema`，放到通用的 agent 工程里看，是 [结构化输出与流式](../agent开发/08-结构化输出与流式.md)。
- 上下文。`thread/compact/start`、`contextCompaction` 条目、恢复线程时要不要带历史，对应的是 [上下文工程](../agent开发/10-上下文工程.md)。

读别的工具时，带着同一张问题清单去：入口有几个、审批能不能进自己的界面、会话能不能列和恢复、协议稳不稳定。OpenCode 的对应入口看 [CLI 与 SDK](../opencode/16-CLI与SDK.md) 和 [Server 与 API](../opencode/20-Server与API.md)，Claude Code 的看 [非交互 CI](../claude-code/10-非交互CI.md) 和 [Agent SDK](../claude-code/24-Agent-SDK.md)。这里只给方向，不替它们写命令和字段。

## 参考来源

- OpenAI 官方文档：[Non-interactive mode](https://learn.chatgpt.com/docs/non-interactive-mode)（2026-11-24 核实）
- OpenAI 官方文档：[Codex SDK](https://learn.chatgpt.com/docs/codex-sdk)（2026-11-24 核实）
- OpenAI 官方文档：[Codex App Server](https://learn.chatgpt.com/docs/app-server)（2026-11-24 核实）
- OpenAI 官方文档：[Access tokens](https://learn.chatgpt.com/docs/enterprise/access-tokens)、[Service accounts](https://learn.chatgpt.com/docs/enterprise/service-accounts)（2026-11-24 核实）
- OpenAI 官方文档：《Codex MCP server removal》（2026-11-24 核实，该页指向 App Server 文档）
- OpenAI 官方仓库：[openai/codex-action](https://github.com/openai/codex-action) 及其 [security guidance](https://github.com/openai/codex-action/blob/main/docs/security.md)（2026-11-24 核实）

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
