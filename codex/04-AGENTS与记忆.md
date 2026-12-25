# AGENTS.md 与记忆：把 Codex 的指令链、Memories、Computer History 和跨 Agent 导入讲透

> 对照 OpenAI 官方文档 [Custom instructions with AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md)、[Rules](https://learn.chatgpt.com/docs/agent-configuration/rules)、[Customization](https://learn.chatgpt.com/docs/customization/overview)、[Memories](https://learn.chatgpt.com/docs/customization/memories)、[Computer History](https://learn.chatgpt.com/docs/customization/computer-history)、[Personalize ChatGPT](https://learn.chatgpt.com/docs/personalize)、[Import from another agent](https://learn.chatgpt.com/docs/import) 核实，核实日期 **2026-11-24**；版本以官方为准。

---

## 1. 是什么与为什么

Codex 每次开工都是白纸一张：它不记得上一次会话，也不知道你们仓库用 pnpm 还是 npm、测试怎么跑、哪些目录碰不得。这些事得有人告诉它，而且要在它动手之前。

官方的答案是分层。五层各管一件事，互补，不竞争：

| 层 | 管什么 | 官方的一句话分工 |
|----|--------|------------------|
| **`AGENTS.md`** | 持久的项目指导 | 塑造行为，随仓库走，动手之前生效 |
| **Memories** | 之前工作里学到的有用上下文 | 把本地上下文带到以后 |
| **Skills** | 可复用的流程和领域专长 | 把可重复的流程打包 |
| **MCP** | 外部工具和共享系统 | 把 Codex 接到本地工作区之外 |
| **Subagents** | 委派 | 把活交给专门的 subagent |

`AGENTS.md` 值得单开一章，因为它有三个别的层替代不了的性质：**随仓库走**，提交进仓库，团队克隆下来就有；**动手之前生效**，Codex 做任何事之前先读它；**可以分层**，全局默认加项目覆盖，打开哪个仓库都有一致的起点。

它的边界也要先说清：`AGENTS.md` 是给模型的指导，不是强制机制。Memories 同理，官方要求把它当成一层辅助回忆，不要当成「必须始终适用的规则」的唯一来源；这类规则留在 `AGENTS.md` 或入库的文档里。一段内容该放哪，照这张表判：

| 这段内容…… | 放哪 | 什么时候进上下文 |
|-------------|------|------------------|
| 每次都要遵守：构建和测试命令、评审期望、仓库约定、某个目录的规矩 | `AGENTS.md` | 每次运行构建指令链时 |
| 只是有时候才用得上的流程，要带脚本或参考资料 | Skill（仓库级 `.agents/skills`，全局 `~/.agents/skills`） | 先只加载元数据，选中才读 `SKILL.md` |
| 「上次这个模块为什么那么改」这类工作上下文 | Memories | 后台生成，之后的会话按需注入 |
| 某条命令能不能在沙箱外跑 | Rules（`prefix_rule`） | 每次评估命令时 |

**先建哪一层。** 官方给的顺序是四步：先 `AGENTS.md`，并配上 pre-commit hooks 和 linter 去执行这些规则；某类可复用的流程已经有现成插件时，装插件，没有就建 skill，想分享再打包成插件；流程需要外部系统时再接 MCP；最后，等你准备好把吵闹的或专门的工作交出去时，再用 subagents。

顺序背后是三条判断：

- **`AGENTS.md` 是其余三层的地基。** skill 的正文怎么执行、MCP 工具怎么用、subagent 怎么分工，模型都要在它立好的仓库约定之下去做。约定没立就先堆后面三样，同一条纠正你得在每个 skill、每个 subagent 里重复一遍。「写规则」和「让规则可执行」还是一对：`AGENTS.md` 靠模型自觉，pre-commit hooks、linter、type checkers 不靠，它们在你看到问题之前就把问题拦住。
- **Skill 划算在加载时机。** 模型常驻看到的是 skill 的元数据（`name`、`description`），靠它判断什么时候选中这个 skill；正文 `SKILL.md` 选中了才读，参考资料和脚本更是需要时才读。所以偶尔才用的流程放进 Skill 比放进 `AGENTS.md` 省，代价是描述必须写清楚，否则该触发的时候不触发。自己用就停在 skill，要跨团队分发再打包成插件：官方的分工是 skill 负责创作，插件负责安装和分发。
- **MCP 和 subagents 往后排，因为它们把边界往外推。** MCP server 提供的东西分三类：Tools 是动作，Resources 是可读的数据，Prompts 是可复用的提示词模板；有的 server 主要提供上下文，有的暴露很有威力的动作。subagent 是把活分出去，比如一个专门跑测试命令和配置，另一个挂着能拉生产日志做调试的 MCP server。本地的规矩没立就往外接、往外分，出了问题你分不清是约定没写清，还是外面那一环的毛病。

---

## 2. 发现与合并：指令链怎么建

### 2.1 三个阶段

Codex 启动时构建一条指令链，一次运行构建一次；在 TUI 里通常一个启动的会话算一次。构建分三步：

1. **全局层**：在 Codex home 目录（默认 `~/.codex`，设了 `CODEX_HOME` 就用它的值）里，先找 `AGENTS.override.md`，有就读它；没有再读 `AGENTS.md`。这一层只用第一个非空文件。
2. **项目层**：从项目根（通常是 Git 根）一路往下走到你的当前目录。找不到项目根时只检查当前目录。路径上的每个目录里，依次找 `AGENTS.override.md`、`AGENTS.md`、`project_doc_fallback_filenames` 里的名字。**每个目录最多收一个文件。**
3. **合并**：从根往下把文件依次拼接，文件之间用空行隔开。离当前目录近的文件排在后面，所以能覆盖前面的指导。

两条硬约束穿插在这三步里：空文件直接跳过；拼接后的总大小到了 `project_doc_max_bytes`（默认 32 KiB）就不再往里加文件。

这三步里藏着三个设计决定，后面的坑多半从它们来：

- **每个目录只收一个文件，「覆盖」就是靠它实现的。** 同一个目录里的候选按 `AGENTS.override.md`、`AGENTS.md`、别名文件的顺序查，查到第一个就停，其余的不进链。所谓覆盖，不是把两份文件合并或逐条比对，而是决定哪一份有资格进链。所以同目录的 `AGENTS.md` 旁边一旦多了一个 override，它整份都不被读。
- **从根往下拼，「覆盖」靠的是位置。** 两份文件都原样进了提示词，谁也没改谁；离当前目录近的排在后面，模型把它当成更具体的指导。按机制往下推：override 要写成那个目录下完整的一套规矩，并且点明它替换的是哪一条。官方的 payments 例子写的正是「用 `make test-payments` 代替 `npm test`」，而不是只留一句「用 make test-payments」。
- **指令链只建一次。** 运行中途改了磁盘上的文件，这一轮用的还是启动时那一份，所以要重启或者新开一条命令。

### 2.2 走一遍官方示例

全局文件 `~/.codex/AGENTS.md` 写你个人的工作约定，官方的例子是：改完 JavaScript 文件跑 `npm test`、装依赖优先用 `pnpm`、新增生产依赖先问一句。仓库根的文件管团队约定，子目录的 override 管某个服务的特例：

```text
repo/
├── AGENTS.md                        # Repository expectations
└── services/
    ├── payments/
    │   ├── AGENTS.md                # 被忽略：同目录有 override
    │   └── AGENTS.override.md       # Payments service rules
    └── search/
        └── AGENTS.md                # 搜索服务的规则
```

```md
# services/payments/AGENTS.override.md

## Payments service rules

- Use `make test-payments` instead of `npm test`.
- Never rotate API keys without notifying the security channel.
```

在 payments 目录里启动，验证顺序：

```bash
mkdir -p ~/.codex

# 任意目录：确认全局文件被读到
codex --ask-for-approval never "Summarize the current instructions."

# 从子目录启动：全局 → 仓库根 → payments 的 override
codex --cd services/payments --ask-for-approval never "List the instruction sources you loaded."
```

第二条的预期结果：Codex 先报全局文件，再报仓库根的 `AGENTS.md`，最后报 payments 的 override。

注意 `search/AGENTS.md` 不在链里。Codex 走到当前目录就停，不继续往下，也不往旁边的目录找。所以官方的建议是把 override 放得离专项工作越近越好，需要它生效时就从那个目录启动。

撞了大小上限时，官方给的解法之一是把大文件拆到嵌套目录（§8 第 3 条）；而嵌套目录里的文件，只在你从它的目录或更深处启动时才进链。所以拆的时候按这个标准分：从仓库任何位置启动都必须遵守的，留在根文件；只在某个服务里才成立的，才下沉。把一条通用约定下沉到某个服务的目录里，等于它在其余所有目录里都不存在。

### 2.3 覆盖文件、别名文件、大小上限

§2.1 的发现逻辑本身改不了，能插手的只有三处：找哪个文件名、去哪个目录找全局文件、最多读多少。下面四个旋钮正好对应这三处，是官方在这一步给出的全部手段。

| 旋钮 | 是什么 | 默认值 | 怎么改 | 什么时候动它 |
|------|--------|--------|--------|--------------|
| `AGENTS.override.md` | 覆盖文件，同目录的 `AGENTS.md` 被忽略 | 不存在 | 在 Codex home 或项目目录里新建 | 临时覆盖又不想删基础文件；某个服务要有自己的一套规则 |
| `project_doc_fallback_filenames` | 指令文件的别名名单 | 未设置 | 在 `~/.codex/config.toml` 里写成列表 | 仓库已有 `TEAM_GUIDE.md` 这类文件，不想改名 |
| `project_doc_max_bytes` | 指令链合计大小上限 | 32 KiB | 同上，填字节数 | 指令被截断时 |
| `CODEX_HOME` | 改 Codex home 位置的环境变量 | `~/.codex` | 启动前设置 | 给某个项目或自动化账号单独用一套配置 |

别名和上限的官方写法：

```toml
# ~/.codex/config.toml
project_doc_fallback_filenames = ["TEAM_GUIDE.md", ".agents.md"]
project_doc_max_bytes = 65536
```

改完重启 Codex，或者新开一条命令。之后每个目录的检查顺序变成 `AGENTS.override.md`、`AGENTS.md`、`TEAM_GUIDE.md`、`.agents.md`；不在这个名单里的文件名，不参与指令发现。

登记了别名之后的仓库，官方的样例是这样：

```text
repo/
├── TEAM_GUIDE.md                    # 通过别名名单被识别
├── .agents.md                       # 根目录里的别名文件
└── support/
    ├── AGENTS.override.md           # 压过别名文件里的指导
    └── playbooks/
```

盯住 support 目录下的 `AGENTS.override.md`：覆盖文件压的不只是 `AGENTS.md`，别名文件同样排在它后面。登记别名只是让旧文件名有资格被发现，地位不变。按「每个目录最多一个文件、别名按名单顺序查」两条规则推，根目录里 `TEAM_GUIDE.md` 和 `.agents.md` 并存时，只有名单里排在前面的那个进链。

`CODEX_HOME` 的用法，官方举的例子是项目专用的自动化账号：启动时临时指定一个 Codex home。

```bash
CODEX_HOME=$(pwd)/.codex codex exec "List active instruction sources"
```

预期输出里列的文件，是相对这个自定义 `.codex` 目录的路径。这个目录里没有 `AGENTS.md`，全局层就是空的，链里只剩项目层。所以换了 `CODEX_HOME` 之后个人约定不见了，是机制使然。

**32 KiB 是多少**：32768 字节。UTF-8 下一个汉字占 3 字节，纯中文正文约 1.09 万字就到顶；英文、命令、路径每个字符 1 字节。所以中文仓库比英文仓库更早撞线。上限管的是拼起来的合计大小，不是单个文件。按机制往下推：到限之后进不了链的是排在后面的文件，也就是离你当前目录最近、最具体的那份。

### 2.4 怎么确认链里有什么

指令链是启动时自动建的，没有哪个界面把它列出来。确认的办法只有两类：让 Codex 自己报，或者看日志。前者快，适合日常核对顺序；后者留下的是那一次运行实际加载的文件，适合排查「明明写了却没生效」。

| 想确认什么 | 怎么做 | 预期 |
|------------|--------|------|
| 子目录 override 是否替换了上级规则 | `codex --cd subdir --ask-for-approval never "Show which instruction files are active."` | 列出生效的指令文件 |
| 到底加载了哪些文件 | `codex -c log_dir=./.codex-log`，再看 `./.codex-log/codex-tui.log`；开了会话日志的话看最新的 `session-*.jsonl` | 日志里有加载的指令文件 |

指令看着过期，就在目标目录重启 Codex。指令链每次运行都重建，没有需要手动清的缓存。

### 2.5 本地、IDE、云端：哪些是同一套

这轮资料里，和「在不同地方跑」直接相关的只有下面几条，照实列出：

| 场景 | 能确认的事 |
|------|------------|
| 本地 CLI / TUI | 每次运行构建一次指令链；项目层从项目根走到当前目录 |
| IDE 扩展 | 用所连 Codex 主机的本地记忆库（这说的是 Memories，不是 `AGENTS.md`）；控制方式同 CLI |
| 云端 Rules | 本地 `.rules` 只约束本地执行器，Work Cloud 容器走已有的 Work Cloud 策略；官方明说别假设云端会读本地 rule 文件 |
| 云端 Memories | ChatGPT Work 用账号和 workspace 的记忆设置，不用本地 Codex 记忆库，也没有本地记忆开关 |
| 云端线程怎么读 `AGENTS.md` | **资料里没有专门说明，以官方为准。** 能确定的只有：指令链在启动时构建，仓库里的 `AGENTS.md` 随仓库走 |

这张表想说明一件事：**别把本地的行为想当然地推广到云端**。本地改了 `.rules`、开了 Memories，不代表云端线程也照做。

---

## 3. 写法规范

### 3.1 全局写「怎么和你沟通」，仓库写「团队和代码的规矩」

官方的分工很明确：全局文件用来塑造 Codex 怎么跟你沟通，比如评审风格、详略和默认行为；仓库文件只放团队和代码库的规则。别反过来，把个人口味提交进仓库，全团队都得跟着受。

### 3.2 什么时候该改 `AGENTS.md`

官方把它当成一个反馈回路：Codex 对你的代码库做了错误假设，就在 `AGENTS.md` 里纠正，并让 agent 自己把修正写进去，下次会话就继承了。四个触发信号：

| 信号 | 加什么 |
|------|--------|
| 同一个错误反复出现 | 加一条规则 |
| 它找对了文件，但读了一堆没用的文档 | 加路由指导：先看哪些目录和文件 |
| 同一条评审意见你留了不止一次 | 把它固化成规则 |
| 没人盯着，想知道指导有没有缺口 | 用 scheduled tasks 跑周期检查（比如每天），找缺口并建议往 `AGENTS.md` 里加什么 |

三条写法上的硬要求：

- **只写要紧的**。起步只放真正重要的指令，官方反复强调 keep it small；只是有时候才用得上的流程放进 Skill，它是渐进披露的，选中才读正文（见 [06](./06-Skills与插件.md)）。
- **放到离它管的代码最近的目录**。
- **让别的东西兜底**。pre-commit hooks、linter、类型检查器在你看到问题之前就把它拦住，两者配合，系统才越来越不容易犯同一个错。

### 3.3 评审规则写进 `AGENTS.md`

给 GitHub 上的 Codex 代码审查定制规则，做法是在离被审代码最近的 `AGENTS.md` 里加一个 `## Code Review Rules` 小节。仓库级的检查放根文件，服务级的检查放嵌套文件。

```md
## Code Review Rules

### Experiment cohorts

- Do not filter treatment comparisons on post-exposure behavior, including conversion or retention.
  Safe path: build cohorts from assignment or exposure; report conversion as an outcome.
```

写法三点：规则要短；写清要标记的行为，以及安全路径或例外；格式和 lint 检查留给 CI，别写进来。

### 3.4 `AGENTS.md` 管「该怎么做」，Rules 管「能不能跑」

两者都叫规则，干的事不同。`AGENTS.md` 是模型会遵循的指导；Rules 决定哪些命令可以在沙箱外运行。Rules 是实验性功能，用 Starlark 写（语法像 Python，但被设计成可以无副作用地执行），文件放在某个生效配置层旁边的 `rules/` 目录里，比如 `~/.codex/rules/default.rules`，写完重启 Codex。

```python
# ~/.codex/rules/default.rules
prefix_rule(
    pattern = ["gh", "pr", "view"],   # 要匹配的命令前缀
    decision = "prompt",              # 命中后先问
    justification = "Viewing PRs is allowed with approval",
    match = ["gh pr view 7888"],   # 可选的示例，加载规则时就校验
)
```

一条规则要回答四个问题：匹配什么、匹配上了怎么办、为什么有这条规则、怎么确认它按你想的方式匹配。表的四行一一对应。只有 `pattern` 必填，另外三项的默认值都是「不作为」：默认放行、不写理由、不写样例。所以只写一个 `pattern` 就是一条完整的规则，意思是这个前缀可以在沙箱外直接跑。

| 字段 | 必填 | 默认值 | 取值 | 何时用 |
|------|------|--------|------|--------|
| `pattern` | 是 | — | 非空列表；每项是字面量字符串（如 `"pr"`），或字面量的并集（如 `["view", "list"]`，匹配该位置的任一取值） | 定义命令前缀；是精确前缀，不是子串 |
| `decision` | 否 | `"allow"` | `allow`（沙箱外直接跑）/ `prompt`（每次都问）/ `forbidden`（直接拦，不问） | 多条规则同时命中取最严：`forbidden` > `prompt` > `allow` |
| `justification` | 否 | — | 非空、给人看的理由 | 会出现在审批提示或拒绝信息里；用 `forbidden` 时顺手写替代方案 |
| `match` / `not_match` | 否 | `[]` | 应当命中 / 不应命中的命令示例 | 加载规则时校验，生效前先抓错 |

**匹配按参数位置比，不按字符串比。** Codex 把要运行的命令看成一张参数列表（官方的类比是 `execvp(3)` 收到的东西），再和 `pattern` 逐位比。所以 `pattern` 是列表而不是一个字符串，每个元素占一个参数位；某一位可以给一组备选，比如 `["view", "list"]` 表示这一位是其中任何一个都算命中。也因为是逐位的精确前缀，`gh pr --repo openai/codex view 7888` 不命中 `["gh", "pr", "view"]`：`view` 不在第三位。官方把这个例子直接写进了 `not_match`。

**多条命中取最严，是为了让限制限制得住。** 规则不止一个来源：用户层的 `~/.codex/rules/`、Team Config 位置、项目本地的 `<repo>/.codex/rules/`，管理员还能从 `requirements.toml` 强制。同时命中时如果取最宽松的，用户层的一条 `allow` 就能把管理员的 `forbidden` 化解掉。

**用 Starlark，是因为规则文件是会被执行的代码。** 官方给的理由是它被设计成可以安全地运行：规则引擎执行它时不会产生副作用，比如去动文件系统。Codex 因此才敢在启动时把每个生效配置层的 `rules/` 都扫一遍。但无副作用不等于无权限，一条 `allow` 规则本身就是在授权，所以项目本地的规则只在项目的 `.codex/` 层被信任时才加载。

**`match` / `not_match` 是规则自带的单测。** 官方的叫法是 inline unit tests：Codex 加载规则时就拿这些样例去校验，写错了在规则生效前就报出来。第一点已经说明了为什么需要它：逐位精确前缀这种语义，凭直觉很容易写错。

写完先用 `codex execpolicy check --pretty --rules ~/.codex/rules/default.rules -- <命令>` 预演，它输出一段 JSON：最严的决定、命中的规则，以及规则里的 `justification`，不用真跑命令。

**复合命令会被拆开逐条判**。只由普通单词和 `&&`、`||`、`;`、`|` 串成的线性命令链，Codex 拆成单条分别评估、取最严的结果，所以放行 `git add` 也带不动 `git add . && rm -rf /` 后半句的 `rm`；带重定向、命令替换、变量、通配符或控制流的脚本不拆，整条评估。

拆与不拆，对着的是一个具体的威胁。有些工具会把好几条 shell 命令包进一次调用：

```text
["bash", "-lc", "git add . && rm -rf /"]
```

一条字符串里藏着不止一个动作。所以 Codex 对 `bash -lc`、`bash -c` 以及 `zsh` / `sh` 的等价写法特殊处理。上一段说的线性命令链，Codex 用 tree-sitter 解析，拆成 `["git", "add", "."]` 和 `["rm", "-rf", "/"]` 两条，分别过规则，最严的结果生效。官方的说法是，这防止危险命令夹在安全命令旁边混进来。

「普通单词」和「不拆」的界线，官方列得很具体。重定向（`>`、`>>`、`<`）、命令替换、环境变量赋值（`FOO=bar`）、通配符（`*`、`?`）、控制流（`if`、`for` 这类），占任何一样，Codex 就不去解释它，整条调用按 `["bash", "-lc", "<full script>"]` 处理，规则只对这一个整体生效。这时你给 `git`、`npm` 写的前缀规则一条都对不上，因为参数列表的第一位是 `bash`。

按机制往下推，有一条实用的写法：想让命令被逐条判定、吃到你写的放行规则，就把它写成纯单词加安全连接符。在命令前面挂一个 `FOO=bar` 这样的环境变量赋值，看起来无害，实际会让整条命令退回到「按 `bash` 整体判」。安全换来的就是这个不方便。

规则放在每个生效配置层旁边的 `rules/` 里，用户层的 `~/.codex/rules/` 启动时扫描，项目本地的 `<repo>/.codex/rules/` 只在项目的 `.codex/` 层被信任时加载，管理员还能在 `requirements.toml` 里强制；沙箱与审批见 [08](./08-沙箱审批与安全.md)。

### 3.5 从零走一遍：给 `gh pr view` 配一条规则

1. **建文件。** 在用户层建 `~/.codex/rules/default.rules`。`rules/` 目录必须放在某个生效配置层旁边，放错了位置不会被扫描。
2. **写规则。** 用 §3.4 那条 `prefix_rule`。`match` 写三条样例：`gh pr view 7888`、带 `--repo` 的、带 `--json` 的；`not_match` 写 §3.4 提到的那一条。加载时 Codex 会拿它们校验，写错在这一步就暴露。
3. **重启 Codex。** 规则是启动时扫描的，不重启等于没写。
4. **先预演，再真用。**

   ```bash
   codex execpolicy check --pretty \
   --rules ~/.codex/rules/default.rules \
   -- gh pr view 7888 --json title,body,comments
   ```

   它输出一段 JSON，里面是最严的决定、命中的规则和规则里的 `justification`。要合并几个规则文件一起看，多写几个 `--rules`。
5. **在 TUI 里用。** 你把某条命令加入允许列表时，Codex 会把它写进用户层的 `~/.codex/rules/default.rules`，以后的运行就不再问。注意它和你手写规则用的是同一个文件。
6. **看清再接受。** Smart approvals 默认开启，处理升级请求时 Codex 可能替你提议一条 `prefix_rule`。接受之前逐位看 `pattern`：前缀越短，放行的范围越大；写进去的 `allow` 规则，以后命中就不再问。
7. **要全员生效就往上放。** 团队层的规则放在 Team Config 位置；管理员从 `requirements.toml` 强制限制性的 `prefix_rule`，用户层的 `allow` 盖不掉它。

---

## 4. Memories 机制

### 4.1 它是什么，和 `AGENTS.md` 的界线在哪

两套东西容易混，是因为它们都往模型的上下文里放文字，看起来效果一样。差别在下面四个判断条件上：是不是人人每次都必须遵守、要不要随仓库进版本控制、是不是你亲手维护的、默认开不开。前两个决定一条规则能不能只放在某一边，后两个决定你能在多大程度上控制它。

Memories 让 ChatGPT 和 Codex 把之前工作里有用的上下文带到以后的工作里。它和 `AGENTS.md` 是两套东西：

| 问题 | `AGENTS.md` | Memories |
|------|-------------|----------|
| 团队每个人每次都必须遵守？ | 放这里 | 别只放这里 |
| 要随仓库进版本控制？ | 放这里 | 不行，它在本机的 Codex home 下生成 |
| 是你亲手维护的？ | 是 | 不是。官方要求把它当成生成状态，别把手改它当成主要控制面 |
| 默认状态 | 写了就生效 | **默认关闭** |

### 4.2 打开、按会话控制、查看、关闭

**打开**。本地 Codex memories 默认关。桌面应用里进 Settings > Personalization，打开 Enable Codex memories；走配置就在 `config.toml` 里加 feature flag：

```toml
[features]
memories = true
```

**按会话控制**。桌面应用和 Codex TUI 里都能用 `/memories`，它管两件事：当前会话能不能用已有的记忆；Codex 能不能拿当前会话去生成以后的记忆。会话级的选择不改全局设置。桌面应用里的 Allow memories from tool-assisted chats 另管一件事：用了 MCP 工具或 web search 的会话能不能贡献记忆。

**查看**。记忆文件放在 Codex home 下。排查问题时可以看，分享 Codex home 目录之前一定要看。官方提醒：别把密钥放进记忆。Codex 会从生成的记忆字段里抹掉密钥，但不等于可以不看。

**关闭与清空**。关掉 Enable Codex memories 即停用。要重置这台机器的记忆库，选 Delete Codex memories 并确认；在这台本机上，Computer History 可用时也会一并清掉。

### 4.3 记忆是怎么生成的

开了之后，Codex 把符合条件的既往会话里有用的上下文变成本地记忆文件，中间有五个关卡：

1. **挑会话**：跳过还在活跃的和短命的会话。
2. **等空闲**：会话结束不等于立刻写，Codex 等它空闲够久再动手。所以刚聊完就去翻记忆文件，大概率还没有。
3. **看余量**：剩余限流百分比低于配置的阈值时，这一轮直接跳过，不在你快撞限额时还花额度。
4. **两段模型**：单会话抽取和全局整合各用一个模型，都能单独指定。
5. **抹密钥**：生成的记忆字段里密钥被抹掉。

之后新会话启动，已有记忆按 `memories.use_memories` 的设置注入。

五个关卡不是随手加的，每一个对着一种具体的浪费或风险：

- **挑会话**：问一句就走的短会话里，能带到以后的东西很少，为它跑一遍抽取是白花额度。
- **等空闲**：官方的理由是不去总结还在进行中的工作。会话刚结束时你看到的结论，下一轮可能就被推翻，照那个时间点写下的记忆就带着半截结论。
- **看余量**：记忆生成在后台跑，花的是你的额度。快撞限额时再跑一轮后台任务，挡住的是你手头的正事。
- **两段模型**：抽取和整合是两道工序，各用一个模型，所以有两个键可以分别覆盖。
- **抹密钥**：记忆是 Codex home 下的本地文件，会注入到以后的会话，分享 Codex home 目录时也跟着走。密钥一旦写进去，扩散的不是一次，而是之后所有的会话。

### 4.4 存储位置与版本

记忆存在 Codex home 下，默认 `~/.codex`。版本规则有点绕，照官方的顺序过一遍：

| 条件 | CLI 默认用哪个 |
|------|----------------|
| 全新的 Codex home | `$CODEX_HOME/memories_v2/` |
| `$CODEX_HOME/memories/` 已经存在 | 继续用 `memories/` |
| 显式设了 `memories.version` | 用你指定的版本 |
| 没显式设版本，但 `memories.dual_write = false` | 即便是全新 profile 也留在 v1 |

桌面应用两个目录都要看，里面都有生成的摘要和支撑证据；迁移期间，新的本地会话可以从 `memories/` 读、往两个目录写。

### 4.5 配置字段全表

这张表按作用分四组看：总开关；生成和使用两个方向；生成的条件与模型；存储版本。两个方向各自独立，怎么组合见表后。

| 字段 | 作用 | 备注 |
|------|------|------|
| `features.memories` | 总开关 | 本地默认关 |
| `memories.generate_memories` | 新建的会话能不能成为记忆生成的输入 | |
| `memories.use_memories` | 要不要把已有记忆注入之后的会话 | |
| `memories.disable_on_external_context` | 为 `true` 时，用过 MCP 工具调用、web search、tool search 这类外部上下文的会话不参与记忆生成 | 旧键 `memories.no_memories_if_mcp_or_web_search` 仍作为别名被接受 |
| `memories.min_rate_limit_remaining_percent` | 开始生成记忆所需的最低剩余限流百分比 | 默认值资料未给，以配置参考为准 |
| `memories.extract_model` | 覆盖单会话记忆抽取用的模型 | |
| `memories.consolidation_model` | 覆盖全局记忆整合用的模型 | |
| `memories.version` | 显式选记忆存储版本 | |
| `memories.dual_write` | 不显式指定版本时，设为 `false` 让全新 profile 也留在 v1 | |

一个把外部上下文挡在记忆之外的配置（点分键要写在任何 `[table]` 之前，否则会被归到那个表下面）：

```toml
memories.generate_memories = true
memories.use_memories = true
memories.disable_on_external_context = true

[features]
memories = true
```

生成和使用两个方向独立，所以有三种有用的组合：

| `memories.generate_memories` | `memories.use_memories` | 效果 | 什么时候用 |
|---|---|---|---|
| `true` | `true` | 边积累边使用 | 日常 |
| `false` | `true` | 只用不贡献：已有记忆照常注入，新建的会话不作为生成的输入 | 在做不希望内容变成记忆的项目，又想保留以前的积累 |
| `true` | `false` | 只贡献不注入：新会话照常生成记忆，已有记忆不影响当前输出 | 要让不同会话的输出可比较，或者只验证记忆有没有按时生成 |

只影响当前一个会话的话，别动配置，用 `/memories`：会话级的选择不改全局设置。

配置文件的位置和完整的记忆相关设置见 [05](./05-配置详解.md)。

### 4.6 怎么判断记忆真的生成并生效了

记忆在后台生成，没按预期出现时很难判断卡在哪一步。按下面的顺序查，每一步排除一种原因：

1. **这台机器开了没有。** CLI 的交互会话里输入 `/memories`。命令不可用时，官方让你去看本地记忆的配置，也就是 §4.2 的开关和 feature flag。
2. **时间够不够。** 会话结束不等于记忆已写：活跃或短命的会话被跳过，Codex 等它空闲够久才动手，剩余限流百分比低于阈值还会跳过这一轮。
3. **文件在不在。** 桌面应用要把 `$CODEX_HOME/memories/` 和 `$CODEX_HOME/memories_v2/` 两个目录都翻，里面是生成的摘要和支撑证据。
4. **新会话用上了没有。** 已有记忆按 `memories.use_memories` 注入；当前会话用 `/memories` 关过的话，全局开着也不会用。
5. **要推倒重来。** 选 Delete Codex memories 并确认，重置的是所选这台机器的记忆库；这台机器上 Computer History 可用时一并清掉。

---

## 5. Computer History 与 Personalize

### 5.1 Computer History：把你在 Mac 上的活动变成记忆

它是 macOS 上 ChatGPT 桌面应用的功能，把你在一批允许的应用和网站里的活动变成记忆和一条时间线，ChatGPT 和 Codex 可以引用：接着上次的活干，找到某份最近的文档或对话，或者把重复的工作流变成 skill 或 automation。它取代了早先的 Chronicle 研究预览版，但官方强调这是重建的系统，不是改名。

它采的是点击、键入、快捷键、应用切换这类交互事件，加上 macOS 辅助功能系统暴露的文字和上下文。不采截图，不录麦克风和系统音频，浏览器隐私模式下的活动永远不包含。

这些限制放在一起看，因果就清楚了，每一环解释一条设计：

1. **采的是文字，所以不需要「屏幕录制」权限。** 它靠 macOS 辅助功能系统暴露的文字和上下文，不是屏幕画面。设置项不出现时别往权限上排查，原因在套餐或管理员授权（§8 第 8 条）。
2. **生成的是和 Codex 同一种类的本地记忆，所以必须和 Memories 一起开。** 官方给的理由是它要跨会话和任务使用活动上下文，而承载这件事的正是记忆库。这些记忆服从同样的会话级控制（`/memories`），所以关掉 Memories，这一环就断了。

**先过门槛**：

| 条件 | 要求 |
|------|------|
| 平台 | macOS 上的 ChatGPT 桌面应用 |
| 套餐 | Pro、Business、Enterprise。**默认关闭**；Pro 用户可以自己选择打开；Business 和 Enterprise 必须先由管理员显式授权，成员再各自选择打开 |
| 依赖 | 必须同时开 Memories |
| 不可用的情况 | 用 API key 或 Amazon Bedrock 时不可用 |
| 地区 | 在支持的地区可用，包括欧洲经济区（EEA）、瑞士、英国 |
| 系统权限 | 不需要「屏幕录制」权限 |

**打开步骤**：

1. 在 macOS 上打开 ChatGPT 桌面应用。
2. 在 Settings 的 Integrations 下选 Computer history。
3. 选 Turn on，读一遍隐私、权限和本地存储说明。
4. 如果提示，打开 Memories。
5. 选哪些应用和网站可以贡献历史，然后按提示处理 macOS 的权限弹窗。

管理员授权不等于替你打开，每个人都要自己选。

**四层权限是分开的**：

| 层 | 谁控制 | 要点 |
|----|--------|------|
| Workspace access | 管理员 | Enterprise 管理员在 Workspace Settings > Permissions & roles 里用 Enable Computer History 给相应角色授权 |
| 个人 opt-in | 你自己 | 授权只是让你「可以打开」；角色没有权限时，改本地设置也开不了 |
| Memories | 你自己 | 用 `/memories` 控制单个会话能不能用本地记忆、能不能贡献记忆 |
| 应用与网站 | 你自己 | Settings > Computer history > Permissions 里设 |

为什么分四层：采集的范围是你在允许的应用和网站里做的一切，文件不加密，还要出你的机器去处理。这种功能如果管理员一开就全员生效，等于替每个人做了同意的决定，所以管理员授权只是打开「可以选择打开」这扇门。

应用与网站有四种设法：Exclude these apps、Exclude these websites 是拉黑；Include only these apps、Include only these websites 是白名单。在时间线条目上点某个应用图标，可以直接把它排除，以后还能加回来。改权限只影响以后的历史；已有的条目要删或清掉才会消失。

这张表管三件事：停采集（暂停或关掉）、删历史、两类文件的留存期。事件文件和记忆文件的寿命不一样，别混。

**暂停、清除、留存**：

| 操作 | 怎么做 | 注意 |
|------|--------|------|
| 暂停 / 恢复 | macOS 菜单栏的 ChatGPT 图标 → Computer History 菜单 → Pause / Resume | 暂停后不再采集新事件，但正在进行中的上一批事件的摘要可能还会跑完 |
| 彻底停 | 关掉 Computer History | |
| 清除 | Settings > Computer history > History 里清最近 10 分钟、最近 1 小时、最近 1 天或全部；菜单栏还能清某个最近用过的应用的上一个会话 | 会删掉相关交互事件和由它们生成的记忆，**不可撤销** |
| 事件文件留存 | 最长 48 小时，之后删除 | 文件隔离在 ChatGPT 的 App Group 里，别的应用没有显式授权访问不到 |
| 记忆文件留存 | 一直在你的文件系统上，直到你删除或清除 | 位置在 `$CODEX_HOME/memories/extensions/skysight/`，通常就是 `~/.codex/memories/extensions/skysight/`；是纯文本 Markdown，能读也能改 |

**怎么问它**。进 Settings > Computer history > History 选 Ask about your history 开一个会话，照官方给的句式问，比如「What was I working on before my last break?」「Give me a list of tasks I've worked on today and their status.」。

历史在这里起的是索引的作用：当某份文件、某段对话或别处的原始内容比摘要更适合当前任务时，ChatGPT 和 Codex 用历史认出你指的是哪一份，然后直接去读它。

时间线在 Settings > Computer history > History 里，按天和时间分组。每个条目能显示四样东西：一个标题和活动摘要；贡献了这条摘要的应用；ChatGPT 认出可重复的工作时给出的 skill 或 automation 建议；两个操作，在 Finder 里显示对应的记忆文件、删除这个条目。

另外两句官方句式对应另外两类用法：找东西（「Where can I find the proposal document I was looking for earlier today?」），写汇报（「Prepare a summary of what I did yesterday for standup.」）。条目给出 skill 或 automation 建议时，先看建议，再让 Codex 按录下来的流程把它建出来；建出来的东西落在哪，见 [06](./06-Skills与插件.md) 和 [09](./09-Cloud与自动化.md)。

**三条风险，开之前必须知道**：

1. **数据会出你的机器**。Computer History 在本地采集，再定期起一个临时的 Codex 会话读交互事件流、总结成记忆。OpenAI 在服务器上处理这些临时事件文件来生成记忆，处理后不留存（法律要求的除外），也不拿来做训练；但之后的会话用到某条记忆时，相关的记忆内容和交互事件可能作为上下文被带进去，是否用于改进模型看你的 ChatGPT data controls 设置。
2. **提示注入面变大**。应用和网站里的内容可能带恶意指令，比如你访问了一个带恶意指令的网站，ChatGPT 或 Codex 可能照着做。把不信任的来源排除掉。
3. **文件没有加密**。Computer History 不给这些文件加密，以你的 macOS 用户身份运行的其它程序可能读得到。保护好你的 Mac 账户，把不想采集的来源排除掉。通讯类应用也在采集范围内，和别人沟通时，除非对方事先明确同意，否则先关掉它；含敏感健康、财务、个人信息的应用，考虑暂停或排除。

它总结活动、生成记忆都要花 token。

**开了却不启动**：先确认 Memories 是开的；再进 Settings > Computer history，按显示的状态点 Finish setup、Resume 或 Try again；还不行就退出并重开 ChatGPT 桌面应用。桌面应用的其余设置见 [10](./10-桌面应用与IDE.md)。

### 5.2 Personalize：五个旋钮别混

Personalize 管的是「让回应和工作方式更合你的偏好」。里面好几个旋钮名字都带「个性化」，和 `AGENTS.md` 的关系各不相同：

| 旋钮 | 在哪 | 管什么 | 和 `AGENTS.md` 的关系 |
|------|------|--------|------------------------|
| Base style and tone | 网页 Settings > Personalization | 选 ChatGPT 怎么回应。人格只改风格和语气，不改能力 | 无关 |
| Custom instructions | Codex | 跨会话的个人偏好，比如偏好的回应风格 | **在 Codex 里就是你的全局 `AGENTS.md`** |
| Writing style | 网页上的 ChatGPT Work | 用你在已连接应用里的写作，让草稿像你写的 | 无关 |
| Memories | 本地 Codex 客户端 | 把之前聊过的有用上下文带到以后 | 分工：必须始终适用的指令留在 `AGENTS.md` 或入库的项目文档 |
| Computer History | macOS 桌面应用 | 把应用和网站活动变成记忆和时间线 | 生成的记忆是本地 Markdown，见上 |

这一节的结论只有一句：**想让 Codex 每次都用某种方式回应你，改的是全局 `AGENTS.md`，不是去 Personalize 里找开关。**

---

## 6. 从别的 Agent 导入

官方导入的第一条映射就是「指令文件 → `AGENTS.md`」。它把别家 agent 的指令、设置、skills、plugins、项目和近期工作带进 ChatGPT 桌面应用或 Codex CLI，不改也不删你现有的 agent 设置。

### 6.1 怎么导

两个入口的差别有两处：能从哪导，和导完要不要收尾。桌面应用多一个来源，并且能把需要授权的插件和连接补完；CLI 的入口在会话里，导完要自己检查配置。

| 入口 | 能从哪导 | 步骤 |
|------|----------|------|
| 桌面应用 | Claude Code、Claude Cowork、Cursor | Settings > Import（没有这一栏就进 General 找 Import other agent setup）→ Import → 选来源 → Continue → 在 Select items to import 里勾选 → Continue → 打开导入的项目或聊天继续 |
| Codex CLI | Claude Code、Cursor | 在空闲会话里输入 `/import` → 选来源 → 勾选要带的设置、项目文件和近期聊天 → 检查导入后的配置 |

CLI 最多导入最近 30 天内的 50 条聊天。连着本地 daemon 或远程 server 时，Codex 去那台机器上找用户设置和近期聊天；拿得到当前项目目录的话也会检查。

最后一句有个容易忽略的含义：Codex 找设置和聊天的地方，是它所连的那台机器。你连着远程 server 时，它在服务器上找；别家的设置在你自己的电脑上，就什么也找不到。所以想导入本机的设置，用连本机的会话。

### 6.2 导入项与落点

下表是官方给的映射：左边是别家的叫法，右边是它在 Codex 里的归宿。多数是同类搬运，有三行不是，见表后。

| 导入项 | 落点 |
|--------|------|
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

三行不是同类搬运的，要单独记：

- **Instruction files → `AGENTS.md`**。表里没说落在哪一层、哪个目录的 `AGENTS.md`，资料里也没有更细的说明。所以导完别假设位置，先按 §2.4 的办法确认指令链里实际有哪些文件。
- **Slash commands → Skills**。别家以命令形式存在的那类提示词，在 Codex 里的载体是 skill，见 [06](./06-Skills与插件.md)。
- **Claude Code 的项目记忆 → Memories**。别家的项目记忆不进 `AGENTS.md`，进的是 Memories。按 §4 的规则，Memories 默认关着、不随仓库走，所以导入之后要先把记忆打开，这部分内容才会起作用。

### 6.3 导完必须人工过一遍的五类

官方明说：依赖之前先复核，尤其是这五类。

1. 导入的 skills 和 agents 里的工具限制与权限。
2. 用了自定义认证、headers、环境变量或 transport 的 MCP server 设置，可能要重新登录。
3. Hooks，导入后行为可能不同。
4. Plugins、marketplaces 或其它需要手动跟进的设置。
5. 依赖参数、shell 插值或文件路径占位符的 prompt 模板或命令式 prompt。

需要补设置的项，桌面应用左下角的状态卡会点出来，选 Finish 按提示走完。导完先用 §2.4 的办法确认指令链的顺序。想让导入内容跟着原 Agent 同步，回 Settings > Import 打开自动更新。两家的分工和迁移五步见 [03](./03-与CC-OpenCode对比.md)。

---

## 7. 四家的项目记忆文件对照

四家各有一份随仓库走的指令文件。本轮资料里能逐项确认的是 Codex 和 Claude Code：

| 维度 | Codex | Claude Code |
|------|-------|-------------|
| 文件名 | `AGENTS.md`，另有 `AGENTS.override.md`，可登记别名 | `CLAUDE.md`，另有 `.claude/rules/` |
| 全局位置 | `~/.codex/AGENTS.md`，`CODEX_HOME` 可改 | `~/.claude/CLAUDE.md`（见官方 memory 页） |
| 发现范围 | 项目根到当前目录，每目录最多一个文件；每次运行构建一次 | 当前目录及以上启动时加载，子目录进入时加载；每次会话自动加载 |
| 合并与冲突 | 从根往下拼接，靠后的覆盖靠前的 | 各层拼接不覆盖，冲突时模型可能任选其一 |
| 按路径生效 | 文件放到最近的子目录 | `.claude/rules/` 加 `paths` frontmatter |
| 篇幅建议 | 合计 `project_doc_max_bytes`，默认 32 KiB | 经验法则 200 行以内 |

另外两家，本篇只列能确认的，细则各链一篇：

| 工具 | 文件 | 本篇能确认的 | 细则 |
|------|------|--------------|------|
| OpenCode | `AGENTS.md` | 和 Codex 用同一个文件名；全局配置目录是 `~/.config/opencode/` | [OC/03](../opencode/03-AGENTS.md) |
| Gemini CLI | `GEMINI.md` | 发现与合并规则本篇未核，以官方为准 | [Gemini CLI/02](../gemini-cli/02-GEMINI与记忆.md) |

Codex 和 OpenCode 读的是同一个文件名，两家共用的约定写一份 `AGENTS.md` 就够。Claude Code 默认只在工作目录及其上层没有 `CLAUDE.md` 时才直接读 `AGENTS.md`；已经有 `CLAUDE.md` 的项目，在里面写一行 `@AGENTS.md` 导入就能共用同一份（详见 [CC/03](../claude-code/03-CLAUDE.md)）；反过来把 Claude Code 的配置迁进 Codex，用 `/import`（§6）。覆盖文件和别名名单是 Codex 自己的发现规则，用之前先确认另一家怎么处理。

具体是三个坑，几种工具并用的团队要当心：

- **覆盖文件**。在 payments 目录里，Codex 因为有 `AGENTS.override.md` 就不读同目录的 `AGENTS.md`。另一家如果不认识覆盖文件，读到的就是那份被 Codex 忽略的文件，或者什么都没读到。两种结果都不对：要么两边执行的规矩不一样，要么另一边没有规矩。
- **别名名单**。`project_doc_fallback_filenames` 是 Codex 的配置，别的工具不读它。你把 `TEAM_GUIDE.md` 登记成别名，对 Codex 有效，对别家等于这个文件不存在。
- **大小上限**。32 KiB 是 Codex 的 `project_doc_max_bytes`，别家有别家的限制，或者没有。

按这三条推出来的做法：共用的仓库里，`AGENTS.md` 自己要完整，把所有工具都该遵守的规矩都写进去；覆盖文件和别名只当成 Codex 一家的补充。几种工具共存时的工程纪律见 [03](./03-与CC-OpenCode对比.md)。

---

## 8. 踩坑清单

前八条来自官方的排障条目和本章讲的机制，每条的来龙去脉见 8.1。

| # | 症状 | 原因 | 解法 |
|---|------|------|------|
| 1 | Codex 一条指令都没加载 | 不在预期的仓库里；或者指令文件是空的，空文件被忽略 | 用 `codex status` 确认 workspace root；给文件填上内容 |
| 2 | 加载的指令不是你以为的那份 | Codex home 或目录树上层有 `AGENTS.override.md`，它压过常规文件 | 给 override 改名或删掉 |
| 3 | 指令链尾部被截断 | 合计大小到了 `project_doc_max_bytes`（默认 32 KiB） | 调大上限，或把大文件拆到嵌套目录 |
| 4 | 登记了别名文件却不被识别 | `project_doc_fallback_filenames` 里写错，或者没重启 | 核对拼写，重启 Codex 让配置生效 |
| 5 | 改了 `~/.codex/AGENTS.md` 不生效 | `CODEX_HOME` 指向别的目录 | 启动前 `echo $CODEX_HOME` |
| 6 | 规则写了没生效 | 没重启；或者项目本地的 `.codex/rules/` 所在层没被信任 | 重启；信任该层，或把规则放到用户层 |
| 7 | 复合命令的判定和预期不一样 | 线性命令链被拆开逐条判；带重定向、命令替换、变量、通配符、控制流的脚本不拆 | 用 `codex execpolicy check --pretty --rules <文件> -- <命令>` 看实际判定 |
| 8 | Computer History 的设置项不出现 | 套餐不支持；或者 Business / Enterprise 的管理员还没授权。角色没权限时改本地设置也开不了 | 确认套餐，找管理员在 Workspace Settings > Permissions & roles 里授权 |

### 8.1 前八条为什么会发生

表里的「原因」说的是卡在哪，这里说它为什么会卡在那里。

1. **一条都没加载**。指令链的起点是项目根，通常是 Git 根。你在一个嵌套的仓库或者不在 Git 里的目录里启动，Codex 找到的根和你以为的不一样。空文件被忽略也没有补救办法，只能往里填内容。
2. **加载的不是你以为的那份**。每个目录最多收一个文件，覆盖文件在候选顺序里排第一。所以一个你早就忘了的 `AGENTS.override.md`，会让同目录里你天天在改的 `AGENTS.md` 完全不进链。你改得再对也没用，那份文件根本没被读。
3. **尾部被截断**。上限卡的是合计大小，到了就不再往里加。排在最后的是离当前目录最近的文件，也就是最具体、最可能是你刚写的那份。
4. **别名不被识别**。别名名单是 `config.toml` 里的配置，重启或新开一条命令才重新加载。写错了或者没重启，发现逻辑用的还是旧名单。
5. **全局文件改了不生效**。全局层读的是 Codex home，而它不一定是 `~/.codex`：设了 `CODEX_HOME` 就是它的值。你编辑的目录和启动时用的目录不是同一个。
6. **规则没生效**。规则是启动时扫描的，没重启等于没写。项目本地那一层还多一个条件：`.rules` 是会被执行的代码，一条 `allow` 就是在授权，所以只有项目的 `.codex/` 层被信任时才加载。
7. **复合命令判定和预期不一样**。见 §3.4：只有线性命令链才被拆开逐条判，带重定向、变量这些的整条按 `bash` 处理，你给具体命令写的前缀规则对不上。
8. **Computer History 的设置项不出现**。它是默认关闭、按人选择的：Business 和 Enterprise 里管理员没授权，这个功能对你来说还不存在。权限是 workspace 层给的，不在你的机器上，所以改本地设置也开不了。

### 8.2 再补七条

| # | 症状 | 为什么会这样 | 解法 |
|---|------|--------------|------|
| 9 | 规则写了却不命中 | `pattern` 是逐位的精确前缀。`gh pr --repo openai/codex view 7888` 的第三位不是 `view`，不命中 `["gh", "pr", "view"]` | 用 `match` / `not_match` 写上该命中和不该命中的样例，用 `codex execpolicy check` 预演 |
| 10 | 在 TUI 里把命令加入允许列表后，`~/.codex/rules/default.rules` 多了内容 | Codex 把允许列表写进用户层的这个文件，和官方示例里手写的规则是同一个路径 | 这是正常行为；手改之后用 `codex execpolicy check` 回归一遍 |
| 11 | 接受了 Smart approvals 提议的前缀，之后放行的命令比想的多 | 提议的是一条 `prefix_rule`，前缀越短覆盖越广；`allow` 规则命中后直接在沙箱外跑 | 接受之前逐位看 `pattern` |
| 12 | 会话刚结束，记忆里没有这次的内容 | 活跃或短命的会话被跳过；Codex 等会话空闲够久才总结；余量低于阈值时跳过这一轮 | 按 §4.6 的顺序查 |
| 13 | 改了 Computer History 的应用权限，旧条目还在 | 权限只影响以后的历史，已有的条目是已经生成的产物 | 删除单个条目，或清除最近一段；清除不可撤销 |
| 14 | 暂停了 Computer History，还会冒出新的摘要 | 暂停只停采集，总结是另一环，之前那批事件的摘要可能还在跑 | 等它跑完；要彻底停就关掉 Computer History |
| 15 | 导入的 MCP server 连不上，或导入的提示词模板结果不对 | 自定义认证、headers、环境变量、transport 可能要重新登录；依赖参数、shell 插值或文件路径占位符的模板换了 agent 未必成立 | 重新登录；模板单独试；要补设置的从左下角状态卡的 Finish 走 |

---

## 9. 读完这篇接着看什么

这一篇讲的是「Codex 开工之前读什么」。往下按你卡在哪一步选：

| 你接下来的问题 | 看这篇 | 为什么是它 |
|----------------|--------|------------|
| `config.toml` 在哪，`[features]` 下还有哪些开关 | [05](./05-配置详解.md) | 本篇只讲了和指令链、记忆直接相关的几个键 |
| 偶尔才用的流程怎么从 `AGENTS.md` 里搬出去 | [06](./06-Skills与插件.md) | 官方给这类流程指定的去处是 skill，正文选中了才加载 |
| 用了 MCP 或 hooks 之后，记忆和导入为什么变了 | [07](./07-MCP与Hooks.md) | `memories.disable_on_external_context` 挡的就是 MCP 工具调用这类外部上下文；导入后要复核的 MCP 和 hooks 也在这一篇 |
| Rules 决定的「沙箱外跑」意味着什么 | [08](./08-沙箱审批与安全.md) | Rules 只是沙箱和审批体系里的一环 |
| 怎么用 scheduled tasks 查 `AGENTS.md` 的缺口 | [09](./09-Cloud与自动化.md) | §3.2 第四个信号的落地做法 |
| 桌面应用里 Personalization 这些面板的其余设置 | [10](./10-桌面应用与IDE.md) | 本篇只讲了和记忆有关的几项 |
| 管理员怎么强制规则 | [12](./12-企业管控与网关.md) | `requirements.toml` 的管理员强制约束 |
| 从别的工具迁过来，或几家一起用怎么分工 | [03](./03-与CC-OpenCode对比.md) | 迁移五步和选型 |
| 指令文件本身怎么写才经得起用 | [prompt 工程/02](../prompt工程/02-CLAUDE.md与记忆设计.md) | 讲的是写法：什么该进、什么不该进、每一行的代价 |
| 记忆系统的原理 | [Agent 开发/03](../agent开发/03-记忆与状态管理.md) | 想弄懂 Memories 为什么要设那五道关卡，从那一篇的写入门槛和记忆的半衰期看起 |
| 「用到才加载」这类设计的一般原理 | [Agent 开发/10](../agent开发/10-上下文工程.md) | 上下文窗口为什么是有限资源，选择、压缩、隔离各管什么 |

---

## 参考来源

- OpenAI 官方文档 · Custom instructions with AGENTS.md：<https://learn.chatgpt.com/docs/agent-configuration/agents-md>（2026-11-24 抓取）
- OpenAI 官方文档 · Rules：<https://learn.chatgpt.com/docs/agent-configuration/rules>（2026-11-23 抓取）
- OpenAI 官方文档 · Customization：<https://learn.chatgpt.com/docs/customization/overview>（2026-11-23 抓取）
- OpenAI 官方文档 · Memories：<https://learn.chatgpt.com/docs/customization/memories>（2026-11-24 抓取）
- OpenAI 官方文档 · Computer History：<https://learn.chatgpt.com/docs/customization/computer-history>（2026-11-24 抓取）
- OpenAI 官方文档 · Personalize ChatGPT：<https://learn.chatgpt.com/docs/personalize>（2026-11-24 抓取）
- OpenAI 官方文档 · Import from another agent：<https://learn.chatgpt.com/docs/import>（2026-11-23 抓取）
- Claude Code 官方文档 · Extend Claude Code（features-overview）：<https://code.claude.com/docs/en/features-overview.md>（2026-11-23 抓取）

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。