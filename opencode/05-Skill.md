# Skill（可复用工作流）

> 从仓库或 home 目录发现的「可复用指令包」，按需加载——和 Claude Code 的 Skill 概念互通。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md) | 自定义命令见 [06-Command](./06-Command.md)
>
> 对照 **英文版 [opencode.ai/docs/skills](https://opencode.ai/docs/skills/)** 全文核对（最近一次 2026-08-27，对应官网 `Last updated: Aug 26, 2026`），版本以官方为准。
>
> **2026-11-24 复核**：按 V2 官方 Skills 页重核全文。主要变化：skill 的 ID 改由文件路径决定（区分大小写），frontmatter 在运行时全部可省；新增「源根下的平铺 `.md`」形态和分组目录嵌套；权限从 `permission.skill` 映射改为 `permissions` 规则数组（后匹配者胜）；新增 `skills` 配置源（本地目录与 HTTP 目录）、`@skill-id` 显式加载和 `opencode/autoinvoke` 开关。

先说你什么时候会想要它：**「按我们团队规范做 code review」「按我们格式发 release」这类活，你不想每次都重讲一遍标准**。写成 skill，AI 在相关任务里自动加载，平时完全不占 context。

**是什么**：V2 官方给 skill 的定位是「给 agent 一份针对特定任务的可复用指令」。做法只有两步：把 `SKILL.md` 放进 `.opencode/skills/<skill-id>`，在 `description` 里写清什么时候用。任务相关时 OpenCode 把它推荐给模型，模型再用 `skill` 工具加载正文——不必把每个 skill 都塞进每一条 prompt。

**为什么需要**：和 Agent 的区别——Agent 是「常驻人格」，Skill 是「按需查阅的操作手册」。比如「怎么跑我们项目的 lint」「怎么做我们团队的 code review」可以写成 skill，AI 平时不受干扰，遇到对应任务才加载，省 token 又准确。

省多少，算一笔账（数字是示意）：团队有 20 个 skill，每个正文 800 token。全写进常驻指令，每轮固定带 16,000 token。按 V2 的加载机制，每个模型步只把清单给模型，清单里每条只有 ID、`name`、`description`，按每条 30 token 算是 600 token；正文只在被调用时才进对话，一次通常只多 800。每步差一万五千多 token，skill 越多差得越大。

## 一个最小的 skill

```markdown title=".opencode/skills/git-release/SKILL.md"
---
name: Git Release
description: Prepare release notes, version bumps, and GitHub releases
---

## Workflow

1. Read `references/release-policy.md`.
2. Summarize merged changes since the previous tag.
3. Propose the version bump before changing files.
4. Run `scripts/changelog.ts` only after the user approves the version.
```

正文里引用的脚本和参考文件放在 `SKILL.md` 旁边：

```text
.opencode/skills/
└── git-release/
    ├── SKILL.md
    ├── scripts/
    │   └── changelog.ts
    └── references/
        └── release-policy.md
```

skill 里写的路径都相对于**含 `SKILL.md` 的那个目录**。官方推荐目录形式，理由是附件有了自己的私有根目录。

目录形式和平铺 `.md` 的差别不止观感，它决定三件事。第一，附件放哪：目录形式下 `references/`、`scripts/` 和 `SKILL.md` 住在一起，正文里的路径都相对这个目录解析，整个文件夹挪走，内部引用不用改。第二，模型能不能发现附件：加载时只有目录形式的 skill 会附上附件路径样本。第三，ID 怎么算：`git-release/SKILL.md` 和 `git-release.md` 的 ID 都是 `git-release`，前者能带附件，后者只有它自己。所以判断很简单：要带参考文件或脚本，用目录形式；只有几段话、永远不带附件的，平铺 `.md` 就够。

## 发现：OpenCode 去哪找

这张表回答「文件放哪」。两个维度分开想。先是范围：放全局，是你本人在所有项目里都能用的 skill；放项目，skill 跟着仓库走，同事拉下代码就有了。再是归属：`.opencode/skills` 是 OpenCode 自己的目录，另外两个是兼容目录，给已经在用 Claude Code 或 `.agents` 约定的人直接复用。

放错范围的代价是对称的。团队统一的 code review 标准写进了 `~/.config/opencode/skills`，只有你自己的 OpenCode 会加载，同事评审用的还是各自的一套，仓库里也查不到这份标准。反过来，只对你个人有意义的小技巧放进项目的 `.opencode/skills`，它会进每个同事的 skill 清单，占一个位置，别人还不敢删。

| 范围 | 位置 |
|---|---|
| 全局 | `~/.config/opencode/skills` |
| 全局兼容 | `~/.claude/skills`、`~/.agents/skills` |
| 项目 | `.opencode/skills` |
| 项目兼容 | `.claude/skills`、`.agents/skills` |

项目源从**当前目录一路向上找到项目根**，沿途每一层匹配到的目录都算。每个源里可以放两种形态：

```text
skills/
├── review.md
└── git-release/
    └── SKILL.md
```

- 普通的 Markdown 文件必须放在**源的根目录**，如 `skills/review.md`。
- 文件名**恰好是** `SKILL.md` 的文件可以嵌在分组目录里，如 `skills/git-release/SKILL.md`、`skills/teams/release/SKILL.md`。
- 含 `SKILL.md` 的目录是**一个** skill，OpenCode 不会再进到它里面找更多 skill。
- 隐藏文件、隐藏目录和 `node_modules` 都跳过。
- 向下搜索在源根以下 6 层目录处停止。

这几条规则在解决两个问题。一是扫描成本：仓库里的 `node_modules` 动辄上万个文件，隐藏目录里常是工具自己的数据，所以直接跳过；再给深度设 6 层的上限，大仓库里就不会无限往下走。二是别把附件认成 skill：一个目录里有了 `SKILL.md`，它下面的东西就都是这一个 skill 的附件，不再往里找。平铺的 `.md` 只认源根一层是同一个道理，子目录里的普通 `.md` 和某个 skill 的参考文件长得一样，不认就不会混。

## ID 由路径决定，不由 `name` 决定

这是 V2 最大的一处变化，老用户最容易栽。frontmatter 的 `name` 只是显示名，skill 的 ID 完全由文件路径推导：

| 文件 | ID |
|---|---|
| `<source>/git-release.md` | `git-release` |
| `<source>/git-release/SKILL.md` | `git-release` |
| `<source>/teams/release/SKILL.md` | `release` |

ID 精确且**区分大小写**。`.opencode/skills/release/SKILL.md` 这个 skill，不管 frontmatter 写的是 `name: Git Release`，ID 就是 `release`。

为什么让路径说了算：路径本来就唯一，文件还没打开就能定下来。`name` 可以写成 `Git Release` 这样带空格和大写的显示名，好看，但拿它当标识符很别扭，你在 prompt 里 `@` 的时候总不想操心空格怎么写。

这个口径会往下游传两处。`@skill-id` 里的 id 是路径推导出来的 ID；权限规则里 resource 匹配的也是 ID，不是 `name`。所以 `internal-*` 这类规则拦的是 ID 以 `internal-` 开头的 skill，把 `name` 改成什么都不影响它。

V1 时代 `name` 必填、必须和目录名一致、还要过正则校验。V2 不再强制：

- frontmatter 在运行时**全部可省**。`name` 不写，默认用路径推导出的 ID。
- V2 目前不校验 ID 的格式，也不管 1–64 字符的建议、`name` 与目录是否一致、`description` 有没有长度上限。

但想写出可移植的 skill（同一份文件还给别的工具用），照官方建议来：用唯一的小写 kebab-case ID，1–64 字符，和目录名保持一致：

```text
^[a-z0-9]+(-[a-z0-9]+)*$
```

V2 的原话是「目前不强制」，别赌它以后也不强制。

### 嵌套规则汇总

1. 平铺的 `.md` 只认源根一层：`skills/review.md` 可以，`skills/team/review.md` 不行。
2. 要放进分组目录，文件名必须是 `SKILL.md`。`skills/teams/release/SKILL.md` 的 ID 是 `release`，不是 `teams/release`，也不是 `teams-release`。所以它会和 `skills/release/SKILL.md`、`skills/release.md` 撞 ID。
3. `SKILL.md` 所在目录的内部不再搜索，往里再放一个 `SKILL.md` 不会变成第二个 skill。
4. 源根以下最多 6 层。

第 2 条最容易踩，因为 ID 取的是**直接含 `SKILL.md` 的那一级目录名**，不是从源根算起的完整路径。分组目录 `teams/` 帮你整理文件，但它不进 ID。两个 skill 在同一个源里撞了 ID 谁生效，官方页没有写，这种撞法套不上「后注册的胜」，只能从命名上躲开。

## 额外来源：`skills` 配置数组

除了上面四处，任何 `opencode.json` 或 `opencode.jsonc` 里都能用 `skills` 数组加目录或 HTTP 目录：

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "skills": [
    "./team-skills",
    "~/shared/opencode-skills",
    "/opt/company-skills",
    "https://example.com/opencode/skills/"
  ]
}
```

同一个数组里能混放四种写法，这张表说的是每一种从哪里开始解析。相对路径那一行最反直觉：它以**你启动 OpenCode 时所在的目录**为基准，和这份配置文件放在哪没有关系。在项目配置里写 `./team-skills`，只有你在项目根目录启动时它才指向项目内的目录，从子目录启动就会解析到别处。拿不准就用 `~/` 或绝对路径，代价是每个使用者都得把文件放在那个位置。

| 写法 | 解析 |
|---|---|
| 相对路径 | 从**当前 OpenCode 工作目录**算起，不是从配置文件所在目录 |
| `~/` 路径 | 当前用户的 home 目录 |
| 绝对路径 | 照写 |
| `http://` 或 `https://` | 作为 HTTP 目录加载 |

每份发现的配置文件都会贡献自己的条目，`skills` 数组之间是**合并**而不是替换。连接了 OpenCode Console workspace 的话，workspace 也能共享 skill（见 [21-Console与企业版](./21-Console与企业版.md)）。

「合并而不是替换」有好处也有代价。好处是项目配置不会把你全局配置里的条目冲掉，两边各管各的。代价是撤不掉：照这条规则推，在另一份配置里写一个空的 `skills` 数组，先前的条目不会消失。想停用某个来源，只能回到写它的那份配置里删掉那一行。

### HTTP 目录

HTTP 目录就是一个带 `index.json` 的基址 URL：

```json title="index.json"
{
  "skills": [
    {
      "name": "git-release",
      "version": "3",
      "files": ["git-release.md", "references/release-policy.md"]
    }
  ]
}
```

这一条里，OpenCode 从 `<base-url>/git-release/<file>` 下载每个文件。下载之前，OpenCode 对这个条目有三条要求：

| 规则 | 要求 |
|---|---|
| 路径 | 必须安全、相对、同源 |
| 入口文件 | 包含 `SKILL.md` 或 `<name>.md`，如 `git-release.md` |
| 更新 | 文件变了就递增 `version`，OpenCode 才会刷新缓存 |

每个下载下来的 skill 目录成为一个以条目名命名的源根，所以 `git-release.md` 和 `SKILL.md` 两种入口的 ID 都是 `git-release`。

三条规则各有原因。`version` 是缓存刷新的信号，官方给的刷新条件只有这一条：文件变了就递增它。同源加相对路径，是因为 `index.json` 里列的每个路径都会拼到基址后面去下载，要是允许绝对地址或 `../`，一份被改过的 `index.json` 就能让客户端去别处取文件。入口文件名要和条目名对上，是为了 ID 稳定：下载下来的目录以条目名为名，成了新的源根，之后 ID 的算法和本地目录完全一样。

什么时候用它：一份 skill 要跨多个仓库用，又不方便各自拷贝的时候。只在一个仓库里用，直接提交到 `.opencode/skills` 更省事，不用自己维护一个放 `index.json` 的站点。

## 同 ID 谁生效：优先级

skill 按 ID 选取。两个源都定义了 `git-release` 时，**后注册的源**提供 OpenCode 加载的那一份：

```text
~/.config/opencode/skills/git-release/SKILL.md  ← 优先级低
.opencode/skills/git-release/SKILL.md           ← 实际加载
```

注册顺序从低到高：

1. 内置 skill
2. `.claude/skills`：先全局，再从最远的祖先目录向当前目录
3. `.agents/skills`：同上
4. `~/.config/opencode/skills`
5. 项目的 `.opencode/skills`：从项目根向当前目录
6. `skills` 配置里的显式条目：按配置优先级和数组顺序

记法：离当前目录越近注册越靠后，`.opencode` 压过 `.claude` 和 `.agents`，配置里显式写的最高。不想覆盖别人就别用重复 ID；想覆盖，这是正当手段。

这个顺序的逻辑是越具体越靠后。内置 skill 排最前，谁都能盖它。三个兼容目录排在 OpenCode 原生全局目录前面，所以你个人的原生 skill 能盖过从别处沿用的那份。项目目录又盖过全局，团队约定优先于个人习惯。配置里显式写的条目排最后，等于留了一个最终发言权。

想有意覆盖，按这个思路选位置。你在全局放了一个通用的 `git-release`，到了某个发布流程特殊的项目，就在项目的 `.opencode/skills/git-release/` 放一份专用的，全局那份不用动。再往上一层，`skills` 数组里的显式条目优先级最高；按官方对注册顺序的说明，同一个文件里数组靠后的条目注册得也靠后，所以数组里写在后面的来源会盖过前面的。

## Frontmatter 全表

```markdown title="SKILL.md"
---
name: Git Release
description: Prepare a repository release
metadata:
  opencode/autoinvoke: false
---

Prepare the changelog, version bump, tag, and release notes.
```

这张表只有四行，要分成两类看。`name` 管显示，`description` 管模型能不能发现，两个开关管让不让模型自己调。没有一行负责「skill 要做什么」，那是正文的职责。frontmatter 只决定这个 skill 在清单里长什么样、出不出现。

| 字段 | 类型 | 默认值 | 取值 | 何时用 |
|---|---|---|---|---|
| `name` | string | 路径推导的 ID | 任意显示名 | 清单里想显示带空格、带大写的名字 |
| `description` | string | 无 | 一段摘要 | 想让模型自己发现这个 skill 就必须写 |
| `metadata.opencode/autoinvoke` | boolean | 可自动调用 | `false` | 只想人工显式加载，别让模型自己调 |
| `disable-model-invocation` | boolean | 无 | `true` | 效果同 `opencode/autoinvoke: false` |

四条细则：

- 运行时 frontmatter 全部可省，但**没有 `description` 的 skill 不会推荐给模型**。
- `opencode/autoinvoke: false` 只是把 skill 从模型的可用清单里拿掉，它仍然注册着，可以按 ID 显式加载。
- 两个都设时 `opencode/autoinvoke` 胜。
- `license`、`compatibility` 这类可移植字段 V2 接受但不解释。

`opencode/autoinvoke: false` 和 `deny` 都能让一个 skill 从清单里消失，但选错了后果相反。`false` 的意思是「只许人工触发」：skill 还注册着，你在 prompt 里写 `@skill-id` 照样能加载。`deny` 的意思是「禁用」：对模型隐藏，加载也被拒绝。故障复盘这种格式固定、又不想让模型自作主张去写的东西，用 `false`；内部机密、不该进任何对话的，用 `deny`。把该 `deny` 的只设成 `false`，等于留了一扇谁都能推的门。

## 加载机制：每一步发生了什么

每个模型步，OpenCode 列出**有权限、有 `description`、且没把 `opencode/autoinvoke` 设成 `false`** 的 skill。清单里只有 ID、`name`、`description`，没有正文。

模型决定要用时，调 `skill` 工具并给出精确 ID：

```json title="skill 工具的输入"
{
  "id": "git-release"
}
```

OpenCode 接着做四件事：

1. 按这个 ID 选出当前生效的定义，也就是上文的优先级。
2. 检查**当前 agent** 的 `skill` 权限。
3. 把 Markdown 正文（去掉 frontmatter）加进对话。
4. 把 skill 的根目录和**最多 10 个**附件路径的样本一并提供。

三种触发方式：

| 触发 | 怎么发生 | 适合 |
|---|---|---|
| 模型自动调用 | `description` 与当前任务相关，模型调 `skill` 工具 | 大多数 skill |
| 你显式点名 | 在 prompt 里写 `@skill-id` | 设了 `opencode/autoinvoke: false` 的，或模型没主动调的 |
| 模型调用、你确认 | 权限是 `ask` | 有副作用、耗钱的流程 |

只供人工触发的 skill 这样写：

```markdown title=".opencode/skills/incident-postmortem/SKILL.md"
---
name: Incident Postmortem
description: Write an incident postmortem from timeline notes
metadata:
  opencode/autoinvoke: false
---

## Workflow

1. Ask for the incident timeline if it was not provided.
2. Write impact, timeline, root cause, and action items.
3. Keep each action item to one sentence with an owner.
```

用的时候在 prompt 里写 `@incident-postmortem 把昨天订单服务的故障时间线整理成报告`。

附件内容**不会自动加载**。skill 正文让 agent 读，它才去读。附件路径的样本只给目录形式的 `SKILL.md`，平铺的 `.md` 拿不到旁边文件的列表。

### 走一遍：git-release 从新建到被加载

拿官方的 `git-release` 当例子，把前面的机制串起来。

**第一步，定 ID 和位置。** 先想好这个 skill 叫什么，ID 就是目录名。建 `.opencode/skills/git-release/`，ID 是 `git-release`。放项目目录，因为发布流程跟着仓库走。这一步同时定了「同 ID 谁生效」：全局如果也有一个 `git-release`，从现在起被这一份盖住。

**第二步，写 `SKILL.md`。** frontmatter 只写 `name` 和 `description`。`description` 里列了三件事：准备发布说明、版本号怎么升、GitHub release。模型将来只凭这一句判断要不要调它，所以写的是任务，不是实现细节。

**第三步，放附件。** 发布政策放进 `references/release-policy.md`，生成变更日志的脚本放进 `scripts/changelog.ts`。正文 Workflow 的第 1 步是 ``Read `references/release-policy.md` ``，这个相对路径以 `git-release/` 目录为基准，所以附件名必须和正文里写的对得上。

**第四步，先验证能不能加载。** 开一个会话，在 prompt 里写 `@git-release`。这是绕开模型判断的直通道。能加载，说明位置、文件名、ID 都对，也没被 `deny`。加载不了，问题在发现环节或权限，按后面的排查清单查，和 `description` 写得好不好无关。

**第五步，看模型会不会自己调。** 新开一轮，用自然语言提一个和 `description` 对得上的请求。只要这个 skill 没被 `deny`，这一轮每个模型步的清单里都有 `git-release`，内容只有 ID、`name`、`description`。模型认为相关，就调 `skill` 工具，传入 `{"id": "git-release"}`。OpenCode 取当前生效的定义，查当前 agent 的 `skill` 权限，把去掉 frontmatter 的正文加进对话，同时附上 `git-release/` 这个根目录和最多 10 个附件路径。

**第六步，看它照不照流程做。** 正文进对话之后，agent 手里有四步。它先读 `references/release-policy.md`。这一步不是 OpenCode 替它做的，是 Workflow 让它读，它才读。然后归纳上一个 tag 以来的变更，先提出版本号，等你点头，才跑 `scripts/changelog.ts`。「先提方案、批准后才动文件」这个顺序写在了正文里，模型每次加载拿到的都是同一个顺序，这是 skill 比一段随口嘱咐强的地方。

第五步没发生，改 `description`；第六步乱了，改正文。两个环节各改各的，别混在一起调。

## 权限

用 `skill` 这个 action，skill ID 当 resource。规则**按顺序执行，最后匹配的那条生效**：

```jsonc title="opencode.jsonc"
{
  "permissions": [
    { "action": "skill", "resource": "*", "effect": "allow" },
    { "action": "skill", "resource": "internal-*", "effect": "deny" },
    { "action": "skill", "resource": "experimental-*", "effect": "ask" }
  ]
}
```

| effect | 行为 |
|---|---|
| `allow` | 推荐并直接加载，不用审批 |
| `ask` | 照常推荐，加载前先问 |
| `deny` | 对模型隐藏，并且拒绝加载 |

三个 effect 要放在「推荐」和「加载」两个时刻上看。`deny` 在推荐那一刻就把 skill 拿掉，模型不知道有它。`ask` 不影响推荐，只卡在加载前：它不省清单的空间，省的是「未经同意就加载」。`allow` 两个时刻都放行。一个常见误会在这里：想给模型的清单瘦身，加 `ask` 没用，得用 `deny`，或者关掉自动调用。

同样的规则放到 `agents.<id>.permissions` 下，就只对那一个 agent 生效。V1 的写法是 `permission.skill` 下的 `"internal-*": "deny"` 映射，按 agent 覆盖是 `agent.plan.permission.skill`。V2 文档给的是 `permissions` 数组和 `agents.<id>.permissions`，照新的写；V1 的 `tools: { skill: false }` 关工具写法，本轮 V2 缓存未出现，以官方为准。

按 agent 单独立规矩，用在「这个 agent 不该看到某些 skill」的场景。清单是按当前 agent 算的，主 agent 允许的，子 agent 未必允许，反过来也一样。所以同一段对话里，换成不同的 agent 干活，它看到的 skill 清单可以不一样。排查「模型没调某个 skill」时，先确认当时干活的是哪个 agent，再看它的规则。

## 与 Claude Code Skills 互通

OpenCode 直接扫 Claude Code 的两个位置：全局的 `~/.claude/skills` 和项目的 `.claude/skills`。放在这里的 skill 会被 OpenCode 发现。边界有四条：

- **ID 口径不同**。OpenCode 按路径推导 ID、区分大小写，frontmatter 的 `name` 只是显示名。Claude Code 那边怎么识别，见 [Claude Code Skills](../claude-code/05-Skills.md)。
- **可移植字段不解释**。`license`、`compatibility` 留着不报错，但 OpenCode 不读。
- **关闭自动调用的开关通用**。`disable-model-invocation: true` 在 OpenCode 里等于 `opencode/autoinvoke: false`。
- **同名时 OpenCode 原生目录胜出**。`.opencode/skills` 的优先级高于 `.claude/skills`，项目里两处放同一个 ID，加载的是 `.opencode` 下的那份。

放哪个目录，看这份 skill 给谁用。团队里两种工具都有人用，想要一份文件两边都认，放进 `.claude/skills`，OpenCode 会直接扫到。只给 OpenCode 用，放原生目录，少一层口径差异要记。两边已经有了同一个 ID，先决定留哪一份，再把另一份删掉或改名。靠优先级去盖能跑，但被盖的那份还留在仓库里，下次有人改了它，却看不到效果。

Claude Code 侧的字段语义以它自己的官方文档为准，本文只对照了 OpenCode 官方页写明的部分。

## 和 Command 的分工（一句话）

Command 是「一段 prompt 的快捷方式」，Skill 是「带门道的工作流」。跑测试、生成 commit message 这种一把梭，用 Command（[06-Command](./06-Command.md)）；「怎么按团队规范做 code review」这种有流程、有判据的，写 Skill。

| 你的需求 | 用 | 下一篇 |
|---|---|---|
| 你主动敲，每次一段固定 prompt | Command | [06-Command](./06-Command.md) |
| 模型判断「该用了」才加载的流程和判据 | Skill | 本文 |
| 整段对话换一套工具、权限、人格 | Agent | [09-Agent](./09-Agent.md) |
| 项目常识，希望每轮都在上下文里 | AGENTS.md | [03-AGENTS](./03-AGENTS.md) |
| 改 OpenCode 自身的行为 | Plugin | [10-Plugin](./10-Plugin.md) |

选错的代价，两个方向都推一遍。

该写成 Skill 的写成了 Command：步骤和判据都在，但没人敲 `/名字` 它就不生效。你要的是「合并前的每个 diff 都按团队清单评审」，得到的却是「谁记得敲 `/review`，谁的那次才有标准」。新来的人得先翻命令列表才知道有它，老手赶时间也会漏。

该写成 Command 的写成了 Skill：触发权交给了模型。官方的说法是任务相关时把 skill 推荐给模型，推荐之后调不调由模型决定。一条你每次都要、每次自己给参数的固定 prompt，做成 Skill 是拿确定性去换概率。还有一笔持续的账：skill 只要带 `description` 且没被 `deny`，每个模型步的清单里都有它一行；命令不敲就不进对话。

再看一条分界线：要不要带判断。「跑测试并总结失败」是一段话加一段命令输出，不需要模型遵守什么先后。「按清单评审、每一项给出处、最后下结论」有先后，有必须守住的判据，而且你希望它出现在所有相关的任务里，不只是你想起它的时候。后者才是 Skill 该管的。

## 完整 demo：团队 code review skill

三个文件，目录形式：

```text
.opencode/skills/
└── pr-review/
    ├── SKILL.md
    ├── references/
    │   └── checklist.md
    └── scripts/
        └── diff-stat.sh
```

```markdown title=".opencode/skills/pr-review/SKILL.md"
---
name: PR Review
description: Review a pull request against the team checklist. Use when the user asks to review a PR, a merge request, or a diff before merging.
---

## Workflow

1. Read `references/checklist.md`.
2. Run `scripts/diff-stat.sh` to list the changed files.
3. For each checklist item, cite the file and line, or write "not applicable".
4. End with a verdict: approve, request changes, or needs discussion.
```

`description` 写的是「做什么 + 什么时候用」，模型靠它判断该不该调。正文只放步骤，细则放 `references/`，让 agent 需要时再读。

配套权限：团队 skill 全放开，实验性的先问，内部机密的对模型隐藏：

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "permissions": [
    { "action": "skill", "resource": "*", "effect": "allow" },
    { "action": "skill", "resource": "experimental-*", "effect": "ask" },
    { "action": "skill", "resource": "internal-*", "effect": "deny" }
  ]
}
```

只给 `reviewer` 这个 agent 立规矩，把实验性 skill 对它隐藏：

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "agents": {
    "reviewer": {
      "permissions": [
        { "action": "skill", "resource": "experimental-*", "effect": "deny" }
      ]
    }
  }
}
```

团队共享用 HTTP 目录。把 skill 目录发布到一个基址 URL 下，根上放 `index.json`，内容就是上文那个示例；成员在 `skills` 数组里填上这个 URL 即可。文件改了，把 `version` 从 `"3"` 改成 `"4"`，成员端才会刷新。

## 踩坑

下面这些坑几乎没有一个是「模型不听话」，都是加载链路上某一关把 skill 拦下了。一个 skill 要走进对话得过四关，每一关被拦下的症状不同。

发现关看文件：位置对不对，是不是 `SKILL.md` 或源根下的 `.md`，有没有藏在 `node_modules` 里或者 6 层以下。这里被拦，`@` 也加载不了。入选关看清单：有没有 `description`，是不是 `autoinvoke: false`，权限是不是 `deny`。这里被拦，模型从不调它；关了自动调用的那种 `@` 还能用，被 `deny` 的不行。选取关看优先级：同一个 ID 有几份定义，加载的是不是你以为的那份，症状是内容不对。加载关看附件和缓存：路径样本只给 10 个，HTTP 目录只认 `version`。

- **模型从不调用**：skill 没有 `description`，根本不会被推荐。补上，写清「做什么 + 什么时候用」。
- **按 `name` 找不到、`@` 不了**：ID 是路径推导的，区分大小写。`name: Git Release` 的 skill 要用 `@git-release` 或 `@release`，取决于它的路径。
- **放在子目录里的普通 `.md` 不被发现**：平铺的 Markdown 只认源根一层。进分组目录就必须叫 `SKILL.md`。
- **一个目录里放两个 skill，只出来一个**：含 `SKILL.md` 的目录是一个 skill，内部不再搜索。拆成两个目录。
- **加载的不是你以为的那份**：更靠后的源定义了同一个 ID。项目 `.opencode/skills` 压过全局，`skills` 配置项压过一切。
- **HTTP 目录改了文件，客户端还是旧的**：`version` 没递增，缓存不刷新。
- **HTTP 目录整份加载失败**：路径必须安全、相对、同源，入口文件必须是 `SKILL.md` 或 `<name>.md`。
- **权限规则和预期相反**：规则按顺序跑，后匹配的胜。`*` 放 `allow` 要写在前面，`deny` / `ask` 写在后面；顺序倒过来就被 `*` 盖住了。
- **设了 `opencode/autoinvoke: false` 以为删掉了**：skill 仍注册着，`@skill-id` 照样能加载。要彻底禁止用 `deny`。
- **平铺 `.md` 的 skill 读不到旁边的文件**：附件路径样本只给目录形式。要带附件就用目录形式。
- **附件多了模型「看不见」**：OpenCode 只给最多 10 个路径的样本。在正文里写出确切路径。
- **`skills` 里的相对路径找不到**：它从当前 OpenCode 工作目录解析，不是配置文件所在目录。拿不准就用 `~/` 或绝对路径。
- **藏在忽略位置**：隐藏目录和 `node_modules` 不扫，源根 6 层以下不搜。

## 排查清单

skill 不显示，或加载了错的内容，按官方给的顺序查：

1. 文件要么是源根下的 `*.md`，要么是文件名恰好为 `SKILL.md` 的嵌套文件。
2. 查**路径推导的、区分大小写的 ID**，别看 frontmatter 的 `name`。
3. 希望模型自己发现，就补 `description`。
4. 查 `opencode/autoinvoke` 和当前 agent 的 `skill` 权限。
5. 看有没有更靠后的源定义了同一个 ID。
6. HTTP 目录查三样：`index.json`、同源的文件路径、变了有没有递增 `version`。

这个顺序就是上面四关的次序，从「文件在不在」查到「加载的对不对」，越靠前越便宜，看一眼路径就行。所以别一上来就怀疑 `description` 写得不好。先试 `@skill-id`：能加载，说明文件在、ID 对、没被 `deny`，接下来才轮到查优先级和 `description`。

## 最佳实践

- `description` 写「我做什么 + 什么时候用我」。写得太笼统（如「代码相关」），模型该调时不调，不该调时乱调。
- 用目录形式。附件有私有根目录，还拿得到附件路径样本。
- 附件多的时候在正文里写出确切路径，别指望那 10 个样本。
- ID 照 `^[a-z0-9]+(-[a-z0-9]+)*$` 起，和目录名一致，1–64 字符。V2 现在不强制，换工具或换版本时未必。
- 重复 ID 只用来做有意的覆盖，并在两处都写上注释说明谁盖谁。

## 读完去哪

- `skill` 只是众多 action 里的一个，权限规则的通用写法见 [07-Permission](./07-Permission.md)。
- `agents.<id>.permissions` 挂在 agent 上，agent 本身怎么定义见 [09-Agent](./09-Agent.md)。
- `skills` 数组和 `permissions` 都写在配置文件里，全部字段见 [13-配置详解](./13-配置详解.md)。
- 从 V1 升上来的，ID 改由路径决定之后，已有的目录名和权限规则都要重新对一遍，见 [17-V1到V2迁移](./17-V1到V2迁移.md)。

## 参考来源

- [OpenCode Skills](https://opencode.ai/docs/skills/)，2026-11-24 复核

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
