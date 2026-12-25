# Permission（权限）

> 控制 OpenCode **哪些动作自动执行、哪些要问你、哪些直接禁止**——AI 改代码、跑命令、读密钥的边界，最后都落在这张规则表上。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md)
>
> 对照 [opencode.ai/docs/permissions](https://opencode.ai/docs/permissions/)、[opencode.ai/docs/policies](https://opencode.ai/docs/policies/)、[opencode.ai/docs/tools](https://opencode.ai/docs/tools/) 核实（核实日期 2026-08-27；**2026-11-24 复核**：按 V2 官方文档逐条重核——`permission` 对象改为 `permissions` 规则数组，`bash` / `task` 改名 `shell` / `subagent`，`.env` 与外部目录的默认值、`always` 与 `reject` 的语义、Policies 的定位均已变化，全文按 V2 口径重写），版本以官方为准。

## 先纠正：从 V1 到 V2，权限变了什么

OpenCode 现行版是 V2（安装 `curl -fsSL https://opencode.ai/v2/install | bash`，npm 包 `@opencode/cli`）。权限是 V2 里改动最大的几块之一，官网在配置示例下面直接挂了提醒：V1 用的是另一套字段名和动作名，V2 里写 `permissions`、`shell`、`subagent`，不要再写 `permission`、`bash`、`task`。

本文上一版（2026-08-27 核实）是 V1 口径，逐项对照如下：

| 项 | V1（本文上一版） | V2（现行） |
|---|---|---|
| 配置键 | `permission`，对象写法：动作 → 模式 → 效果 | `permissions`，数组写法：每条 `{ action, resource, effect }` |
| Shell 动作名 | `bash` | `shell` |
| 子代理动作名 | `task` | `subagent` |
| 没有规则命中 | 未说明 | 按 `ask` 处理 |
| `.env` 默认 | `deny` | `ask`（`*.env`、`*.env.*`）；`*.env.example` 仍是 `allow` |
| `external_directory` 默认 | `ask` | 默认放行、不弹窗；想问就自己加规则 |
| 审批选 `always` | 本 session 内批准同类模式 | 批准，并**为项目保存**工具提议的模式（持久规则） |
| 审批选 `reject` | 拒绝本次 | 拒绝本次，并拒绝该 session 里其余待审批请求 |
| `doom_loop`、`lsp` | 两个权限键 | 不是 V2 Core 的权限动作 |
| `opencode --auto` | 自动批准未被 `deny` 的请求 | 2026-11-23 抓取的 V2 权限页里没有这个开关，以官方为准 |
| Policies | 实验性配置，只管 provider | 正式键 `policies`；二值、从不弹窗、只会收紧；管 8 类动作 |

还有一段历史要知道：V1 在 `v1.1.1` 把旧的 `tools` 布尔配置并进了 `permission`。到了 V2，`tools` 和 `permission` 都算旧字段，agent 的工具开关统一写成 `permissions` 规则（见 [09-Agent](./09-Agent.md)），整体迁移见 [17-V1到V2迁移](./17-V1到V2迁移.md)。

## 是什么，什么时候用

**是什么**：官网的定义一句话——权限决定「一个 agent 能不能对某个资源执行某个动作」。落到配置上，它是一张**有序规则表**，每条规则回答三件事：哪个动作（`action`）、碰的是什么资源（`resource`）、给什么效果（`effect`）。

| `effect` | 结果 |
|---|---|
| `allow` | 不弹窗，继续执行 |
| `deny` | 拦下这次操作 |
| `ask` | 挂起，等客户端给决定 |

没有规则命中时，OpenCode 按 `ask` 处理。

**什么时候用**：第一次让 AI「删掉旧的临时文件」「把分支推上去」时，你心里会咯噔一下——删错了怎么办？Permission 就是那根刹车杆：`.env` 默认要问你，`shell` 可以只放 `git status`、坚决拦 `git push`。它和 Claude Code 的 allow / ask / deny 三段权限（见 [设置与权限](../claude-code/14-设置与权限.md)）是同一个思路，是团队把 AI 放进生产环境的安全闸。**我的建议**：个人机器 `shell` 直接 allow 没啥，但 `.env` 那两条 `ask` 别手贱改成 `allow`；团队环境永远留一个 `deny` 兜底。

## 第一次怎么启用：先问，再放行安全的，最后拦死危险的

官网开篇给的这组规则，就是团队里最常见的一套。加到项目根目录的 `opencode.jsonc`：

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "permissions": [
    { "action": "shell", "resource": "*", "effect": "ask" },
    { "action": "shell", "resource": "git status *", "effect": "allow" },
    { "action": "shell", "resource": "git diff *", "effect": "allow" },
    { "action": "shell", "resource": "git push *", "effect": "deny" },
  ],
}
```

四条规则的顺序不能乱：**最后一条命中的规则说了算**，所以具体的例外要排在宽泛的规则后面。拿几条命令手算一遍：

| 模型想跑的命令 | 依次命中的规则 | 结果 |
|---|---|---|
| `git status` | `shell *` → ask；`git status *` → allow | allow |
| `git status --short` | `shell *` → ask；`git status *` → allow | allow |
| `git diff src/a.ts` | `shell *` → ask；`git diff *` → allow | allow |
| `npm test` | 只命中 `shell *` | ask |
| `git push origin main` | `shell *` → ask；`git push *` → deny | deny |

第一行值得多看一眼：`git status *` 以「空格 + `*`」结尾，这种模式**同时匹配不带参数的命令**，不用再补一条 `git status`。

## 规则的三字段

每条规则是三个字符串字段，缺一不可：

| 字段 | 含义 | 取值 |
|---|---|---|
| `action` | 工具的权限动作 | 动作名字符串；动作名也是字符串，所以插件可以定义更多动作；支持通配符 |
| `resource` | 被使用的那个值 | 路径、命令、URL、查询词、skill ID、agent ID 等；支持通配符 |
| `effect` | 命中后的决定 | `allow`、`deny`、`ask` |

```jsonc
{
  "permissions": [
    { "action": "read", "resource": "*", "effect": "allow" },
    { "action": "read", "resource": "*.env", "effect": "deny" },
  ],
}
```

## 匹配语法全表

动作和资源都用同一套「整值通配」：

| 模式 | 匹配 |
|---|---|
| `*` | 0 个或多个任意字符，**包括 `/`** |
| `?` | 恰好 1 个字符 |
| 其它字符 | 字面匹配 |

五条细则，每一条都会影响你写的规则能不能命中：

| 细则 | 规则 | 对写法的影响 |
|---|---|---|
| 整值匹配 | 模式要覆盖**整个**值 | `git status` 匹配不了 `git status --short`，要写 `git status *` |
| `*` 跨目录 | `*` 连 `/` 一起吃掉 | `packages/docs/*.mdx` 连子目录里的 `.mdx` 也匹配 |
| 路径归一化 | 模式匹配整个归一化后的路径；反斜杠归一成斜杠；Windows 上大小写不敏感 | 规则里一律写 `/` |
| 无参命令 | shell 模式以 ` *` 结尾时，同时匹配不带参数的命令 | `git status *` 也匹配 `git status` |
| 家目录展开 | `external_directory`、`read`、`edit` 的资源里，开头的 `~`、`~/`、`$HOME`、`$HOME/` 在**配置加载时**展开 | 只对这三个动作有效；shell 资源是原始命令文本，不展开 |

家目录展开的写法：

```jsonc
{ "action": "read", "resource": "$HOME/reference/*", "effect": "allow" }
```

**家目录展开只改写法，不改归属**（本文上一版就强调过，V2 依然成立）：`~/projects/x` 展开后是一个绝对路径，它仍然在 Location 之外，先过 `external_directory` 这一关，再过 `read` / `edit` 自己的规则。别以为带了 `~` 就被当成工作区内的文件。

## 规则顺序：谁后写谁说了算

![图：OpenCode 一次工具调用的权限决策流程](../assets/oc-permission-flow.png)

一次工具调用，规则按下面的顺序拼成一张表，从头到尾扫一遍，取**最后一条命中**的：

```text
① agent 基础策略（出厂：全放行，.env 例外）
   ↓ 追加
② 内置 agent 的追加策略（如 plan 禁编辑）
   ↓ 追加
③ 低优先级配置里的 permissions
   ↓ 追加
④ 全局规则（配置文件顶层的 permissions）
   ↓ 追加
⑤ agent 规则（agents.<id>.permissions）
   → 最后一条命中的规则 = 这次调用的结果
```

三个后果，记牢：

- **agent 规则压过全局**。全局 `deny`、agent 里 `allow`，该 agent 按 `allow` 走。反过来，想收紧某个 agent，只在它名下追加规则，不用动全局。
- **数组是追加，不是替换**。agent 的规则接在全局规则后面，不会把全局那一段冲掉。
- **宽泛的写前，具体的写后**。顺序反了，例外就被总规则盖掉。

**一次操作查多个资源时怎么合并**：一个 `patch` 可能同时改好几个文件，每个路径各查一遍。合并规则是——**有一个 `deny` 就 `deny`；否则有一个 `ask` 就 `ask`；否则放行**。

| patch 触及的三个文件各自的结果 | 合并后 |
|---|---|
| allow、allow、allow | allow |
| allow、ask、allow | ask |
| allow、ask、deny | deny |

## 动作与资源全表：每个工具检查的是什么

写规则前先搞清楚：这个动作拿什么当资源。资源写错了，规则永远不命中。

| 动作 `action` | 资源 `resource` 是什么 | 对应的工具 |
|---|---|---|
| `read` | 项目内的路径按相对 Location 的形式，项目外的路径按规范化后的绝对路径 | `read`（文件内容与目录列举） |
| `edit` | 目标路径；`patch` 的每个受影响路径各算一个资源 | `edit`、`write`、`patch` |
| `glob` | 请求的 glob 模式 | `glob` |
| `grep` | 请求的**正则表达式**，不是搜索路径 | `grep` |
| `shell` | 扫描器产出的命令串；复合命令会拆出多条 | `shell` |
| `subagent` | 目标 agent 的 ID | `subagent` |
| `skill` | skill ID | `skill` |
| `question` | `*` | `question` |
| `webfetch` | 请求的 URL | `webfetch` |
| `websearch` | 搜索词 | `websearch` |
| `experimental_image_generate` | 选中的图片模型，写成 `providerID/modelID`，设了变体再带 `#variant` | `experimental_image_generate`（实验性） |
| `external_directory` | 规范化的外部目录边界，通常以 `/*` 结尾 | `read`、`edit`、`write`、`patch`、`shell` |
| `execute` | `*` | `execute`（Code Mode） |
| `<server>_<tool>` | `*` | 某个 MCP 工具 |
| `opencode_list_mcp_resources` | MCP server 名 | `list_mcp_resources` |
| `opencode_read_mcp_resource` | `<server>:<uri>` | `read_mcp_resource` |
| `browser` | `*` | `browser` 命名空间（deny 即移除整个目录） |

表外还有四条补充说明：

- **`edit` 一类管三**：`edit`、`write`、`patch` 三个工具查的都是 `edit` 动作。
- **`glob` 和 `grep` 拿不到路径**：`glob` 的资源是你请求的模式，`grep` 的资源是正则。这两条规则里不要写路径。
- **worktree 工具**：`worktree_remove` 走 `edit` 权限，资源是 worktree 目录；`worktree_create`、`worktree_list` 不请求内置权限动作。
- **`opencode.session` 命名空间**（`rename`、`move`）：不开 Code Mode 时以 `opencode_session_rename`、`opencode_session_move` 出现；官方页没有给出它们的权限动作，以官方为准。

另外，`doom_loop` 和 `lsp` 不是 V2 Core 的权限动作，本文上一版把它们列进权限键表，已删。

一个「只放行一个 skill」的例子，顺序同样是先 deny 全部、再 allow 例外：

```jsonc
{
  "permissions": [
    { "action": "skill", "resource": "*", "effect": "deny" },
    { "action": "skill", "resource": "effect", "effect": "allow" },
  ],
}
```

## 默认策略：V2 出厂只锁了 `.env`

每个 agent——包括你自己写的——都从这四条开始：

```jsonc
[
  { "action": "*", "resource": "*", "effect": "allow" },
  { "action": "read", "resource": "*.env", "effect": "ask" },
  { "action": "read", "resource": "*.env.*", "effect": "ask" },
  { "action": "read", "resource": "*.env.example", "effect": "allow" },
]
```

第一条是「全部放行」，后三条是唯一的例外：读 `.env`、`.env.local` 这类文件要问你，读 `.env.example` 不问。内置 agent 在这四条后面再追加：

| agent | 追加的策略 |
|---|---|
| `build` | 允许提问 |
| `plan` | 允许提问；禁止编辑，`~/.opencode/plan` 下的文件除外 |
| `general` | 禁止提问、禁止再派子 agent |
| `explore` | 除 shell、读、glob、grep、web fetch、web search、外部目录外全部禁止；读 `.env` 要问 |
| `title` | 禁止所有动作 |
| `summary` | 禁止所有动作 |
| `compaction` | 保持基础策略 |

**这张表的含义**：V2 的默认姿态是「放行 + 一道 `.env` 闸门」。除了读 `.env` 会弹窗，其它动作默认都不问；而且没有任何默认规则对 `external_directory` 要求 `ask`，所以读写 Location 和 worktree 之外的文件也不弹窗。想恢复弹窗或直接拦截，自己加规则——后面的全局规则和 agent 规则会覆盖这些默认值。

## 外部目录：默认不拦，两道检查

判断一个路径是不是「外部」，看它是否同时落在两个范围之外：当前的 Location，和这个项目非根的 project worktree。

检查分两道：

1. **先查 `external_directory`**。资源是规范化后的外部目录边界，通常以 `/*` 结尾。
2. **再查这个工具自己的规则**（`read` 或 `edit`）。

这两道检查覆盖 `read`、`edit`、`write`、`patch` 用到的外部路径。`shell` 也类似：先查它的工作目录和扫描器从命令里推断出来的目录，再查 `shell` 资源。

默认放行 `external_directory` 时，外部路径能不能读写，完全取决于第二道的 `read` / `edit` 规则。

要「访问项目外之前先问我」，一条规则：

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "permissions": [
    { "action": "external_directory", "resource": "*", "effect": "ask" },
  ],
}
```

想在它后面放行或拦死个别目录，往后追加更窄的规则。官网这组是典型写法——参考目录只许读、不许改：

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "permissions": [
    { "action": "external_directory", "resource": "~/projects/reference/*", "effect": "allow" },
    { "action": "read", "resource": "~/projects/reference/*", "effect": "allow" },
    { "action": "edit", "resource": "~/projects/reference/*", "effect": "deny" },
  ],
}
```

三条各有分工：第一条过 `external_directory` 那道检查，第二条和第三条分别管读和写。

**只给可信的目录边界放行**。显式写出的外部路径在匹配前会被规范化，按它实际指向的位置来算。相对路径的写操作也可能离开当前 Location、但还在项目的 worktree 里——这种情况不算外部。这两点合起来意味着：规则要写在你真正想放行的那个目录上，别随手写一个宽边界凑数。

## Shell 扫描器：命令是怎么被拆开检查的

`shell` 以宿主用户的身份执行命令，拥有宿主用户的文件系统、进程、网络权限。所以 shell 的权限检查最值得讲清楚。

OpenCode 内置了一个 shell 扫描器，覆盖 Bash、Zsh、POSIX `sh`、PowerShell 四种语法。它做三件事：

| 扫描器做的事 | 说明 |
|---|---|
| 拆命令 | 复合命令拆成多条子命令，每条各算一个 `shell` 资源 |
| 找目录 | 从命令文本里尽力推断涉及的目录，连同 `cd` 的目标、外部工作目录，一起过 `external_directory` 检查 |
| 套规则 | 权限规则、已保存的审批模式、目录推断，对**每一条**拆出来的子命令和每一个 `cd` 目标都生效 |

算例：模型想跑 `git status && cd ../other && npm test`，扫描器拆出 `git status`、`cd ../other`、`npm test` 三段。`git status` 和 `npm test` 各自过 `shell` 规则；`cd ../other` 的目标目录过 `external_directory` 检查。按前面说的多资源合并规则，有一段 `deny`，整条命令就被拦。

对扫描器推不出来的目录，没有额外的审批模式，也没有一刀切的限制。

**扫描器也有无能为力的时候**。有些命令没法安全分析，比如语法畸形的命令，或者 `eval` 这类动态执行的写法。官网给的处理分两种情况：

| 情况 | 结果 |
|---|---|
| 有 `shell` 的 `deny` 规则适用 | 命令直接失败，报扫描器错误——拆不出子命令，就没法逐条对照 `deny` 规则 |
| 没有 `deny` 规则适用 | 整条命令作为一个 `shell` 资源请求审批，**另外**还要为 `external_directory` `*` 请求一次审批 |

第二种情况里的第二次审批，只有两种途径能给：一条放行所有目录的规则，或者你本人在界面上点同意。而且这两次审批**都不会被保存成模式**，下次照问。

> 官网的原话很直白：从命令文本推断目录是尽力而为，所以**优先写窄的 shell 白名单**，不要用「能识别出所有危险命令」的思路去设计模式。

这句话是 shell 权限的设计分界线。黑名单永远列不全，V2 的应对也不是把扫描器做成万能，而是：**只要有 `deny` 规则，分析不了的命令一律不放行**。所以姿势要反过来——`shell *` 先 `ask` 或 `deny`，再把确认安全的命令一条条 `allow` 出来。

## Code Mode 与命名空间：deny `execute` 关掉的到底是什么

V2 里 agent 默认通过 `execute` 在 Code Mode 中跑 JavaScript，去调用、组合目录里的工具。好处是能并行调用相互独立的工具，处理结果时也不用把每个中间值都塞进模型上下文。

权限上，`execute` 的资源是 `*`：

```jsonc
{ "action": "execute", "resource": "*", "effect": "deny" }
```

这条规则**只关掉 Code Mode 这一层**，不等于关掉了它背后的工具。deny `execute` 之后：

| 变化 | 说明 |
|---|---|
| Code Mode 被移除 | agent 不再有 `execute` |
| 工具改为直接列出 | 原本经 Code Mode 才能到达的工具——包括没设 `codemode: false` 的 MCP server 的工具——变成直接工具，**每个工具的完整定义都进每一次请求** |
| 不想给的工具要另外 deny | 该 agent 不该用的工具，逐个再写 deny 规则 |
| 嵌套工具照常查权限 | 内置工具和 MCP 工具仍然各自过自己的权限检查；插件工具过它声明的权限 |

反过来也成立：**开着 Code Mode，权限也没有被绕过**。在 Code Mode 里调 `read`、`edit`，底层照样走各自的权限动作。

其余几个命名空间：

| 命名空间 | 内容 | 权限 |
|---|---|---|
| `opencode` | `worktree_create`、`worktree_list`、`worktree_remove` | `worktree_remove` 走 `edit` 权限，资源是 worktree 目录；另外两个不请求内置权限动作 |
| `opencode.session` | `rename`、`move` | 不开 Code Mode 时叫 `opencode_session_rename`、`opencode_session_move`；官方页未给出权限动作，以官方为准 |
| `browser` | 标签页与导航、页面快照与搜索、点击与表单输入、截图、文件传输、控制台与网络检查、性能追踪、堆检查、Lighthouse 审计 | 一条 `browser` 的 deny 规则（资源 `*`）移除整个 browser 目录；单个浏览器操作不弹权限请求 |

**MCP 工具的权限**。每个 MCP 工具的动作名是 `<server>_<tool>`，资源是 `*`。server 名和工具名里，字母、数字、`_`、`-` 以外的字符一律换成 `_`。所以关掉一整个 server 的工具，写 server 前缀加通配：

```jsonc
{
  "permissions": [
    { "action": "context7_*", "resource": "*", "effect": "deny" },
  ],
}
```

读 MCP 资源走另外两个内置工具：`opencode_list_mcp_resources` 的资源是 server 名，`opencode_read_mcp_resource` 的资源是 `<server>:<uri>`。MCP 的完整配置见 [08-MCP](./08-MCP.md)。

## 审批：三个按钮与被保存下来的规则

规则落到 `ask` 时，客户端可以回三种答复：

| 选项 | 答复值 | 结果 |
|---|---|---|
| 仅本次允许 | `once` | 只批准当前这一个请求 |
| 总是允许 | `always` | 批准，并把**该工具提议的模式**保存为项目级规则 |
| 拒绝 | `reject` | 拒绝它，并拒绝该 session 里**其余所有**待审批请求 |

`always` 保存的不是「你刚批准的那一条」，而是工具自己提议的模式。比如对 `git status --short` 选「总是允许」，可能保存下来的是一条 shell 前缀：

```text
shell: git status * → allow
```

提议什么由工具决定：有的工具提议 `*`，shell 提议命令前缀，skill 和子 agent 提议各自的 ID。

关于保存下来的审批，记住四条：

- 它们是**持久的、项目级的 `allow` 规则**，不是本次 session 的临时白名单。
- 它们**永远压不过配置里的 `deny`**。
- 范围可能比你点的时候以为的大（有的工具直接提议 `*`），所以定期回头审查，删掉不再需要的。
- 拒绝时客户端可以附上反馈。

**非交互场景**：客户端必须自己决定怎么处理审批请求；配好的 `deny` 规则始终生效。所以 CI、脚本这类环境的正确做法不是找「自动批准」开关，而是——要放行的写成 `allow` 规则，绝不许的写成 `deny` 规则，让 `ask` 尽量不出现。本文上一版介绍的 `opencode --auto`（自动批准未被 `deny` 的请求），在 2026-11-23 抓取的 V2 权限页里已经没有出现，是否仍可用以官方为准。

## 按 agent 配置

共享的规则写在配置文件顶层，某个 agent 特有的窄规则写在 `agents.<id>.permissions`：

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "permissions": [
    { "action": "shell", "resource": "*", "effect": "ask" },
    { "action": "shell", "resource": "git status *", "effect": "allow" },
  ],
  "agents": {
    "reviewer": {
      "description": "Review code without changing it",
      "mode": "subagent",
      "permissions": [
        { "action": "edit", "resource": "*", "effect": "deny" },
      ],
    },
  },
}
```

agent 规则接在全局规则后面，不替换全局数组。Markdown 形式的 agent 在 frontmatter 里写同样的规则：

```md
---
description: Reviews changes for correctness and regressions
mode: subagent
permissions:
  - action: edit
    resource: "*"
    effect: deny
  - action: shell
    resource: "*"
    effect: deny
---
```

**子 agent 用的是它自己的权限，不是父 agent 权限的子集**。父 agent 的 `subagent` 权限只管「能不能派它出去」；派出去之后，子 agent 按自己的配置行动。想要一个真正只读的评审 agent，就在它自己的 `permissions` 里 deny `edit` 和 `shell`，别指望父 agent 的限制会传下去。agent 的完整字段见 [09-Agent](./09-Agent.md)。

## Policies：只收紧的第二道闸

本文上一版把 Policies 说成「实验性、管 provider 能不能用」，V2 里这个说法已经不准确。

| 对比项 | `permissions` | `policies` |
|---|---|---|
| 管什么 | 每个 agent 的工具规则 | 能否对具名资源执行某类动作 |
| 效果 | `allow` / `ask` / `deny` | 只有 `allow` / `deny`，从不弹窗 |
| 方向 | 可放行，可收紧 | **只会收紧**，从不授予访问 |
| 何时生效 | agent 规则和已保存的审批 | 在上述两者**之后**再判一次；把 `allow` 或 `ask` 改成 `deny` |
| 下发渠道 | 配置文件 | 配置文件，以及已连接的 OpenCode Console 工作区 |

一句话记：**Permission 决定「问不问」，Policies 决定「行不行」**。

每条 policy 语句三个字段：

| 字段 | 取值 | 含义 |
|---|---|---|
| `action` | `provider.use`、`tool.use`、`integration.connect`、`integration.use`、`mcp.use`、`skill.use`、`plugin.use`、`websearch.use` | 被控制的操作 |
| `resource` | 字符串或通配模式 | 语句作用的对象，取值取决于 `action` |
| `effect` | `allow`、`deny` | 命中后的决定 |

通配符和权限规则相同（`*`、`?`）。多条语句命中时最后一条胜出，没有「更具体者优先」的规则，所以同样是宽的写前、例外写后；没有语句命中则放行。

**和工具权限最相关的是 `tool.use`**。资源写成 `<action>:<value>`，和工具检查的每一个资源比对：

```jsonc
{
  "policies": [
    { "action": "tool.use", "resource": "shell:git push *", "effect": "deny" },
    { "action": "tool.use", "resource": "edit:*.env", "effect": "deny" },
    { "action": "tool.use", "resource": "webfetch:*", "effect": "deny" },
  ],
}
```

被拦的检查失败，报 `Blocked by configuration policy`，而不是弹窗。它在 agent 规则和已保存的审批**之后**生效，所以 `ask` 拦得住，用户点过的「总是允许」也拦得住。

| 模式 | 拦的是什么 |
|---|---|
| `shell:*` | 所有 shell 命令 |
| `read:*/.ssh/*` | 读取 SSH 材料 |
| `external_directory:*` | Location 和 worktree 之外的一切访问 |
| `subagent:general` | 派出某一个子 agent |
| `github_delete_repository:*` | 某一个 MCP 工具 |
| `*` | 其余尚未被拦的一切 |

`tool.use` 写 `allow` **不会授予访问**，只能撤掉前面更宽的一条 `deny`，之后仍由 agent 自己的规则决定：

```jsonc
{
  "policies": [
    { "action": "tool.use", "resource": "shell:*", "effect": "deny" },
    { "action": "tool.use", "resource": "shell:git status *", "effect": "allow" },
  ],
}
```

`git status` 回落到 agent 的 `shell` 规则，其它命令一律拦死。

**优先级是反的**。普通设置「就近者胜」，Policies 相反：范围越大的配置越晚评估，所以压得过范围小的。托管配置和已连接的 Console 永远高于用户级和项目级文件。

| 权威级别 | 来源 |
|---|---|
| 1（最高） | macOS 托管偏好（`/Library/Managed Preferences/ai.opencode.managed.plist`） |
| 2 | 系统级 `opencode.json(c)`（`/Library/Application Support/opencode`、`/etc/opencode`、`%ProgramData%\opencode`） |
| 3 | 已连接的 OpenCode Console 工作区 |
| 4 | 全局 `~/.config/opencode/opencode.json(c)` |
| 5 | 直接的 `opencode.json(c)`，外层目录压过内层 |
| 6（最低） | `.opencode/opencode.json(c)`，外层目录压过内层 |

效果就是：你在全局配置里 deny 掉 `openai`，仓库里再写 `allow` 也翻不回来。

```jsonc title="~/.config/opencode/opencode.jsonc"
{ "policies": [{ "action": "provider.use", "resource": "openai", "effect": "deny" }] }
```

```jsonc title="project/opencode.jsonc"
{ "policies": [{ "action": "provider.use", "resource": "openai", "effect": "allow" }] }
```

`openai` 依然是 deny。

**其余几类动作，各管一行**：

| `action` | 资源 | 管什么 |
|---|---|---|
| `provider.use` | provider ID，如 `anthropic`、`openai`、`opencode`、自定义 ID | provider 能否使用；被拒的从目录和模型选择里消失，哪怕凭据有效 |
| `integration.connect` | 集成 ID | `/connect` 列出、允许连接哪些集成 |
| `integration.use` | `<integration>#<account>`，未连接账号时是裸集成 ID | 一个集成提供的一切：provider、模型、web search、MCP server 和配置 |
| `mcp.use` | server 配置里的名字 | 按 server 整体禁用 |
| `skill.use` | skill ID | 按 skill 禁用 |
| `plugin.use` | 不带版本号的包名或绝对路径 | 插件不加载 |
| `websearch.use` | 搜索 provider ID | `websearch` 工具能用的搜索 provider |

被拒的 MCP server 或 skill 会被移除，被拒的插件不加载，无论它是怎么配置进来的。企业下发的完整做法见 [21-Console与企业版](./21-Console与企业版.md)，配置文件的层级见 [13-配置详解](./13-配置详解.md)。

**版本要求**，这一步最容易漏：

| 版本 | 要点 |
|---|---|
| 2.2.3 之前 | MCP server、skill、plugin 由 `integration.use` 加 `mcp:`、`skill:`、`plugin:` 前缀来管；带前缀的旧语句现在仍会加载并自动转换 |
| 2.2.3 起 | 不带前缀的 `integration.use`（包括裸 `*`）只管集成；要保留旧含义，换成 `mcp.use`、`skill.use`、`plugin.use` 各一条 |
| 低于 2.2.3 的客户端 | 忽略 `integration.connect`、新语义的 `integration.use`、`mcp.use`、`skill.use`、`plugin.use` |
| 低于 2.2.6 的客户端 | 忽略 `websearch.use` |

例外的改法一样：`integration.use` 的 `mcp:github` 改成 `mcp.use` `github`，`skill:team:review` 改成 `skill.use` `team:review`。早期版本从 `experimental.policies` 读取，这个键仍然有效并合并进 `policies`。

**Console 下发的语句跟着账号走**：

| 事件 | 结果 |
|---|---|
| Console 上的 policy 变更 | 下一次拉取时生效，大约每分钟一次 |
| 切到另一个工作区 | 语句整体换成新工作区的 |
| 断开连接 | 语句清空 |
| Console 连不上 | 该连接最后一次拿到的语句继续生效 |

来自这些语句的拒绝会点名工作区，报 `Blocked by Acme's policy` 这种形式。

**Policies 的边界**（官网 Note）：它不配置端点和凭据，也不能让一个不可用的 provider 变得可用；它不为插件代码提供沙箱——被拒的 provider 只是在正常的 provider 和模型路径上被拦。

## 踩坑

每条按「症状 → 原因 → 解法」：

**1. 升级后 AI 改了项目外的文件，一次都没问**
- 原因：V2 没有任何默认规则对 `external_directory` 要求 `ask`。
- 解法：加 `{ "action": "external_directory", "resource": "*", "effect": "ask" }`，需要放行的目录再往后追加。

**2. 照 V1 写法配了 `permission`、`bash`、`task`，规则不按预期生效**
- 原因：V2 的字段名和动作名都换了，官网明确要求用 `permissions`、`shell`、`subagent`。
- 解法：改成 `permissions` 数组，动作名换掉。

**3. 加了一条 `read *` 的 `allow` 之后，读 `.env` 不再询问**
- 原因：你的规则追加在出厂基础策略之后，最后匹配胜出，把出厂的 `*.env` `ask` 盖掉了。
- 解法：在 `read *` allow 后面把 `*.env`、`*.env.*` 两条 `ask` 重写一遍。

**4. 配了 `shell` 的 `deny` 规则后，带 `eval` 的命令直接报扫描器错误**
- 原因：扫描器分析不了这类命令，拆不出子命令就无法对照 `deny` 规则。
- 解法：这是设计行为。让模型把命令写成扫描器能拆的普通命令。

**5. 对一条分析不了的命令点了「总是允许」，下次还问**
- 原因：这类命令的两次审批都不会被保存成模式。
- 解法：要免问只能写规则；`external_directory` 那一次只有「放行所有目录」的规则能给。

**6. deny 了 `execute`，MCP 工具却还能用**
- 原因：deny `execute` 只是移除 Code Mode，工具改成直接列出。
- 解法：对不该给的 `<server>_<tool>` 再写 deny。

**7. 点了一次「总是允许」，之后同类操作全放行了**
- 原因：保存的是工具提议的模式，有的工具直接提议 `*`。
- 解法：定期审查已保存的审批，删掉范围过宽的；能写成规则的别靠点按钮。

**8. 给 MCP 工具写了 deny，工具照样出现**
- 原因：动作名要用规范化后的 `<server>_<tool>`，原名里的空格、`.`、`/` 等都已换成 `_`。
- 解法：按规范化后的名字写，如 `context_7_*`。

**9. 改了 Policies 里的 deny，没生效也没报错**
- 原因：校验失败的语句会被丢弃，只在服务端日志里留一条警告，列表里其余语句照常生效。
- 解法：每次改完 `deny` 都去看服务端日志。

**10. `integration.use` 写了 `*` deny，MCP、skill、plugin 没被拦，所有 provider 反而不能用了**
- 原因：2.2.3 起不带前缀的 `integration.use` 只管集成，裸 `*` 会拦掉包括免费层在内的所有 provider。
- 解法：换成 `mcp.use`、`skill.use`、`plugin.use` 各一条 `*` deny。

## 决策指引

| 你的目标 | 用什么 | 别用什么 |
|---|---|---|
| 个人机器、可信仓库，只是不想 AI 乱推代码 | 默认策略 + `shell` `git push *` deny | `shell *` allow 之后再逐条 deny 危险命令 |
| 团队仓库 | 顶层 `permissions`：全量 ask → 安全命令 allow → 高危 deny | 靠每个人自觉点「拒绝」 |
| 访问项目外先问 | `external_directory` `*` ask，再追加放行目录 | 指望默认值会问 |
| 只读评审 agent | `agents.<id>.permissions` 里 deny `edit`、`shell` | 只在 prompt 里写「不要改文件」 |
| 任何 agent、任何配置都不许用某 provider / MCP server / skill / plugin | `policies` 对应动作 | `permissions`（它是 per-agent 的，后写的规则能翻案） |
| 组织统一下发、仓库不能翻案 | 托管偏好 / 系统级配置 / Console 工作区里的 `policies` | 项目里的 `opencode.jsonc` |
| 让某个 `ask` 不再弹窗、直接拦死 | `policies` 的 `tool.use` deny | 等用户每次点拒绝 |
| 不想让 agent 用 Code Mode | deny `execute` `*`，并逐个 deny 不该给的直接工具 | 只 deny `execute` |
| 禁止读 SSH 材料 | `policies` 的 `read:*/.ssh/*` deny | — |
| 临时停用某个 MCP server | 配置里 `disabled: true`（见 [08-MCP](./08-MCP.md)） | 权限规则 |

**团队落地三步走**（本文上一版的方法，换成 V2 写法）。① 全量 ask 兜底；② 高频安全动作白名单；③ 高危命令显式 deny。合成一份能直接用的：

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "permissions": [
    { "action": "*", "resource": "*", "effect": "ask" },
    { "action": "read", "resource": "*", "effect": "allow" },
    { "action": "read", "resource": "*.env", "effect": "ask" },
    { "action": "read", "resource": "*.env.*", "effect": "ask" },
    { "action": "glob", "resource": "*", "effect": "allow" },
    { "action": "grep", "resource": "*", "effect": "allow" },
    { "action": "shell", "resource": "git status *", "effect": "allow" },
    { "action": "shell", "resource": "git diff *", "effect": "allow" },
    { "action": "shell", "resource": "git push *", "effect": "deny" },
    { "action": "shell", "resource": "rm *", "effect": "deny" }
  ]
}
```

三处要看懂：第一条的动作写 `*`，连 `external_directory` 一起管住；第三、四条是把出厂的 `.env` 保护在 `read *` allow 之后重新贴回去（踩坑 3）；`deny` 排在最后，不会被后面的规则翻案。这样每次弹「要权限」都是一次审视机会，而不是闸门全开。

## 参考来源

- [OpenCode Docs — Permissions](https://opencode.ai/docs/permissions/)（2026-11-23 抓取，2026-11-24 复核）
- [OpenCode Docs — Policies](https://opencode.ai/docs/policies/)（2026-11-23 抓取，2026-11-24 复核）
- [OpenCode Docs — Tools](https://opencode.ai/docs/tools/)（2026-11-23 抓取，2026-11-24 复核）

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
