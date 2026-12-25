# Codex 技能与插件：把重复劳动做成可复用、可分发的能力

> 对照 OpenAI 官方文档 [Build skills](https://learn.chatgpt.com/docs/build-skills)、[Skills & Plugins](https://learn.chatgpt.com/docs/skills-and-plugins)、[Plugins](https://learn.chatgpt.com/docs/plugins)、[Build plugins](https://learn.chatgpt.com/docs/build-plugins)、[Record & Replay](https://learn.chatgpt.com/docs/extend/record-and-replay) 核实，核实日期 **2026-11-24**；版本以官方为准。

同一套流程，每周都要重新交代一遍：写发布说明、按团队规范审文档、从固定的几个工具里取数。Codex 把「只教一次」拆成两层：**技能（skill）**是编写格式，负责把流程写清楚；**插件（plugin）**是分发载体，负责把技能连同工具打包，装到别人的环境里。先用技能把流程设计好，要给别人装的时候再打包成插件。

## 1. 先分清：技能管「写」，插件管「发」

| | 技能 | 插件 |
| --- | --- | --- |
| 形态 | 一个目录，核心是 `SKILL.md` | 一个可安装的包 |
| 装什么 | 指令，加可选的脚本和资源 | 一个或多个技能，可选再带 MCP 服务器、浏览器扩展、Hooks |
| 什么时候选 | 要的是「针对单一任务的可复用指令」 | 要的是「能安装、能把指令和连接好的服务放在一起的包」 |

值得写技能的任务有个共同点：**结果好坏取决于做法是否可重复**。每日简报、审文档、做演示稿、套用团队写作规范、每周从同一批工具里取信息，都是官方点名的例子。一次性的任务别写技能。

为什么要拆成两层，而不是做成一个东西？因为「写」和「发」的约束不一样。写的时候要的是改得快：改两行指令、拿一个真实请求跑一遍、看结果，这个循环越短越好，所以技能就是一个普通目录，放进仓库就能用。发的时候要的是装得上、管得住：别人的机器上得有同样的工具和认证，管理员得知道谁装了什么，所以插件要带清单、要进 marketplace、要过权限这一关。官方的说法是技能始终是编写格式，插件才是可安装的分发单元。先想清楚手里的问题是哪一种，再决定要不要打包。

动手之前还有一个顺序上的建议：先去通用插件目录搜一下。官方的定制文档明说，一个流程如果已经有现成的插件，先装它，复用一套被验证过的配置；只有要把自己的流程发给别的团队，或者要和连接器打包时，才自己写技能再包成插件。

技能格式建立在开放的 Agent Skills 标准上，同一份 `SKILL.md` 在 ChatGPT 和 Codex 里都能用，但各端的支持范围不同。后面不少「装了却找不到」的问题，根子都在这张表：

| 端 | 独立技能 | 插件 |
| --- | --- | --- |
| ChatGPT 桌面应用 | 支持 | 支持（Chat、Work、Codex） |
| Codex CLI | 支持 | 支持，自带插件浏览器 |
| IDE 扩展 | 支持 | 不支持 |
| ChatGPT 网页版、移动端 | 未列入支持范围 | 支持（Chat 与 Work），插件里的技能在这里也可用 |

移动端那一行要读细一点：官方的说法是你可以使用自己的账号在 Chat 或 Work 里可用的插件，范围跟着账号走，不是目录里的全部。想在桌面上一眼看到各个项目里都建了哪些技能，打开 ChatGPT 桌面应用侧边栏的 **Skills**。

## 2. 技能的结构与渐进披露

一个技能就是一个目录，`SKILL.md` 必需，其余可选。`SKILL.md` 必须包含 `name` 和 `description`。

```text
my-skill/
├── SKILL.md            # 必需：指令 + 元数据
├── scripts/            # 可选：可执行代码
├── references/         # 可选：参考文档
├── assets/             # 可选：模板、资源
└── agents/
    └── openai.yaml     # 可选：界面展示与依赖声明
```

最小的 `SKILL.md` 只有这几行：

```md
---
name: skill-name
description: 说明这个技能该在什么时候触发、什么时候不该触发。
---

给 ChatGPT 或 Codex 照做的指令写在这里。
```

### 渐进披露：为什么装几十个技能也不挤

技能靠**渐进披露（progressive disclosure）**控制上下文占用。会话一开始，模型只拿到每个技能的名字和 `description`；在 Codex 里，这份列表还带每个技能的文件路径。等模型决定用某个技能，才去读完整的 `SKILL.md`。

这份初始列表有预算：默认最多占模型上下文窗口的 2%，上下文窗口未知时按 8,000 个字符算。技能多到装不下时，Codex 先把 `description` 截短；再多，就把一部分技能从初始列表里拿掉并给出警告。要改预算，用 `skills.max_context_tokens`，上限 10,000 tokens。预算只约束初始列表，技能一旦被选中，完整的 `SKILL.md` 照样读进去。

算一笔账（数字是假设的，方法是文档给的）：上下文窗口按 200k tokens 算，预算是 4,000 tokens；一条「名字 + 描述 + 路径」按 80 tokens 算，刚好放 50 个技能。涨到 80 个就是 6,400 tokens，超了，于是描述先被截短，然后有技能被拿掉。所以**描述写短不是文风问题，是保住你的技能还能被看见**。

渐进披露其实有三层，上面说的只是第一层。第二层是技能被选中后读完整的 `SKILL.md`；第三层是 `references/` 里的材料和 `scripts/` 里的脚本，只在指令用到时才读、才跑。所以把大块材料放进 `references/` 不只是图整洁，它决定这部分内容是「每次选中都进上下文」还是「用到才加载」。

还有一样东西也会进上下文：Codex 自动放进模型上下文的技能使用说明，由 `skills.include_instructions` 控制，默认 `true`。它是个开关，不是调优旋钮，资料里没给关闭后的行为细节，拿不准就保持默认。

### 显式触发与隐式触发

| 方式 | 怎么做 | 什么时候用 |
| --- | --- | --- |
| 显式调用 | ChatGPT 里输入 `@` 选技能；Codex CLI 或 IDE 扩展里运行 `/skills`，或输入 `$` 提及技能 | 你明确知道要用哪个 |
| 隐式调用 | 任务与技能 `description` 匹配时，ChatGPT 或 Codex 自己选用 | 你只描述任务 |

隐式匹配完全依赖 `description`，所以它是一段「触发条件」，不是一句功能简介。要求有三条：简洁；范围和边界清楚；把关键用例和触发词放在最前面，这样描述被截短后宿主仍然能匹配上。

只想让它被显式调用，在 `agents/openai.yaml` 里把 `policy` 段的 `allow_implicit_invocation` 设为 `false`（默认 `true`）。设成 `false` 后 Codex 不会因为用户的提示词自动调用它，显式调用（写成 `$skill`）仍然有效。

显式调用在底层做了什么，值得知道。在 CLI 里用 `/skills` 选中一个技能，Codex 会把这个技能的上下文插进来，让下一次请求按它的指令走。给 app server 发请求时，在正文里写上技能名也能触发，但官方推荐同时附带一个 `skill` 输入项，由服务端直接注入完整的技能指令；不带这一项，模型得自己去找这个技能，会多出一段延迟。隐式调用没有这条捷径，它靠的就是模型在初始列表里读到了你的 `description`。

## 3. 技能放在哪：发现位置

Codex 从仓库、用户、管理员、系统四类位置读技能。仓库这一类有个容易漏的规则：Codex 从你启动它的当前目录开始，一层一层往上扫到仓库根，每一层的 `.agents/skills` 都算数。

| 范围 | 位置 | 适合放什么 |
| --- | --- | --- |
| `REPO` | `$CWD/.agents/skills`（启动 Codex 的目录） | 只和某个工作目录相关、团队可提交进仓库的技能，比如只服务某个微服务或模块 |
| `REPO` | `$CWD/../.agents/skills`（Git 仓库里位于当前目录上层的目录） | 仓库有嵌套目录时，放给某个共享区域用的技能 |
| `REPO` | `$REPO_ROOT/.agents/skills`（仓库最顶层） | 给所有使用这个仓库的人用，任何子目录都能看到 |
| `USER` | `$HOME/.agents/skills` | 个人技能，在你可能工作的任何仓库里都生效 |
| `ADMIN` | `/etc/codex/skills` | 机器或容器共享位置里的技能，适合 SDK 脚本、自动化和给每个用户的默认管理员技能 |
| `SYSTEM` | 随 Codex 捆绑 | 内置的 `skill-creator` 和 `skill-installer`，默认启用 |

三个细节：

- 目录是 `.agents/skills`，和配置文件所在的 `.codex/` 不是一个地方。
- 支持软链接的技能目录，扫描时会跟随链接指向的目标。
- 两个技能同名时不合并，两个都会出现在技能选择器里。同名带来的不是「覆盖」，而是「重复」。

这几类位置只负责编写和本地发现。要把技能发到单个仓库之外，或者想和连接器打包在一起，就得用插件。

位置背后还有三套互不相通的分发和管控模型。官方的管控文档把它们分开列了出来，分不清就会出现「我明明装了，为什么他那边没有」：

| 分发模型 | 用于 | 管控边界 |
| --- | --- | --- |
| ChatGPT 工作区技能 | 通过受支持的 ChatGPT 工作区功能，分享或安装一个经过批准的流程 | ChatGPT 工作区的技能权限和生命周期控制 |
| 本地文件系统技能 | 从仓库、用户、管理员或系统内置位置加载一个已安装的流程 | 文件系统分发、本地客户端配置、运行时权限 |
| 插件 | 把一个或多个技能和可选的连接器、MCP 服务器、Hooks、展示元数据打包 | 插件的可用性和安装，外加每个捆绑能力各自的那套控制 |

三者的关系是各管各的。工作区的管控不会替你往本地装技能或插件；靠文件分发技能，也不会自动得到工作区的所有权和角色；装了插件，不等于拿到了它带的连接器、MCP 服务器或外部服务的访问权。把一个技能从本地目录挪进插件时，工作区层面的归属、分享、角色分配、插件的安装状态、连接器的授权都不会跟着走，每一项都要在管它的那个入口里单独配。

## 4. 建一个技能：完整流程

### 第 1 步：选题

只挑一类任务。记下两件事：你平时从什么开始（文件、链接、笔记），做完的结果长什么样。好的首批技能是每周更新、活动简报、会议跟进这类步骤和格式都应该保持一致的任务。

选题时还有一个更靠前的问题：这件事该写成技能，还是写进 `AGENTS.md`？判断标准是「是不是每次都要」。构建和测试命令、评审期望、仓库特有的约定、某个目录的专门说明，每次进这个仓库都适用，放在这个文件里，并且保持它小。发布步骤、评审例程、文档更新这类「到了某个时机才做」的流程，放技能。官方的定位是两者互补而不是二选一：前者塑造行为，技能打包可重复的流程。

选错的代价两边都有。把一段很长的发布流程塞进项目指令文件，它会在开工之前就整段进上下文，哪怕你这次只想改一个变量名。反过来，把「跑测试用哪个命令」写成技能，就得指望模型每次都恰好触发它，而隐式触发不是保证。官方还有一条配套的建议：能让工具强制的规则别只靠文字，提交前检查、linter、类型检查这类基础设施，比一段指令更能防住重复出现的错误。

### 第 2 步：选一条生产路线

| 路线 | 入口 | 适合 |
| --- | --- | --- |
| 录制 | ChatGPT 桌面应用里的 Record & Replay | 流程重复、依赖个人偏好，或者示范比描述容易 |
| 对话生成 | ChatGPT Work 里 `@skill-creator`；Codex 里 `$skill-creator` | 能说清目标、步骤和期望格式 |
| 手写 | 建目录，写 `SKILL.md` | 要完全控制文件结构，或者已有现成模板 |

内置创建器会问三件事：技能做什么、什么时候触发、保持纯指令还是带脚本。默认是纯指令。

### 第 3 步：写文件

下面是一个能直接用的示例：为一段版本范围生成发布说明。内容是我按官方格式写的，字段名和目录名都来自文档。

```md
---
name: release-notes
description: 为一段版本范围生成发布说明。当用户要写 release notes、更新日志或版本总结，并给出 tag 或 commit 范围时使用。不用于写提交信息。
---

# 发布说明

## 输入

- 起点和终点：两个 tag 或 commit。缺任何一个就先问，不要猜。

## 步骤

1. 运行 `scripts/collect_commits.sh <起点> <终点>`，拿到提交列表。
2. 按「新功能 / 修复 / 破坏性变更 / 其他」归类，每条只保留用户能感知的结果。
3. 按 `references/template.md` 的结构输出。

## 约束

- 只依据提交记录写，不补写没发生过的改动。
- 找不到破坏性变更的依据时写「未发现」，不要留空。
```

```bash
#!/usr/bin/env bash
# scripts/collect_commits.sh —— 用法：collect_commits.sh <起点> <终点>
set -euo pipefail
git log --no-merges --pretty=format:'%h %s' "${1}..${2}"
```

模板文件（示例里的 template.md）放在 `references/` 下，放固定结构，比如「概述 / 重点 / 待确认问题」三段。模板拆出去，正文就能保持简短。

这份 `description` 是按「关键用例在前 + 触发词 + 排除项」写的：先说做什么，再列触发词，最后划掉一个容易误触发的邻近任务。

再看一个官方文档里的最小例子。它只有指令，没有模板和脚本，正好用来看指令本身该怎么写：

```md
---
name: commit
description: Stage and commit changes in semantic groups. Use when the user wants to commit, organize commits, or clean up a branch before pushing.
---

1. Do not run `git add .`. Stage files in logical groups by purpose.
2. Group into separate commits: feat → test → docs → refactor → chore.
3. Write concise commit messages that match the change scope.
4. Keep each commit focused and reviewable.
```

四条指令全是祈使句，每一条都能对照结果检查做没做到，没有一个字在解释原理。这是官方对指令写法的要求：步骤写成祈使句，输入和输出写明。原理性的说明真要保留，就放进 `references/`，让模型按需去读。

### 第 4 步：按需加 `agents/openai.yaml`

这个文件管三件事：ChatGPT 桌面应用里的界面展示、调用策略、工具依赖声明。

```yaml
interface:
  display_name: "发布说明"
  short_description: "按版本范围生成发布说明"
  default_prompt: "帮我写这次发布的说明"

policy:
  allow_implicit_invocation: true
```

| 所属段 | 字段 | 类型 | 默认值 | 何时用 |
| --- | --- | --- | --- | --- |
| `interface` | `display_name`、`short_description` | 字符串 | 未设置 | 界面上显示的名字和一句简介 |
| `interface` | `icon_small`、`icon_large`、`brand_color` | 路径、路径、字符串 | 未设置 | 图标与品牌色，如 `./assets/small-logo.svg`、`#3B82F6` |
| `interface` | `default_prompt` | 字符串 | 未设置 | 用户选这个技能时默认带上的提示词 |
| `policy` | `allow_implicit_invocation` | 布尔 | `true` | 设为 `false` 时只允许显式调用 |
| `dependencies` | `tools` | 列表 | 未设置 | 声明技能依赖的工具，使用体验更顺 |

`dependencies` 下 `tools` 的每一项在官方示例里有五个字段：`type`、`value`、`description`、`transport`、`url`。`type` 的示例值是 `mcp`，`transport` 的示例值是 `streamable_http`，其余取值以官方为准。app server 文档里列技能的接口，返回示例还给出了另一种类型 `env_var`，值是环境变量名，例子里是 `GITHUB_TOKEN`。也就是说依赖可以只是一个环境变量，不一定是 MCP 服务器。

这张表里最容易被低估的是最后一行。技能依赖 MCP 时在 `agents/openai.yaml` 里声明出来，Codex 才能自动安装并接好这个依赖；对应的开关是 `features.skill_mcp_dependency_install`，官方标为稳定、默认开启，作用是允许为技能提示并安装缺失的 MCP 依赖。不声明不会立刻出问题：技能在你自己的机器上跑得好好的，因为你的 MCP 服务器早就配好了；到了同事那里，指令第一步就调用一个不存在的工具。

```yaml
dependencies:
  tools:
    - type: "mcp"
      value: "openaiDeveloperDocs"
      description: "OpenAI Docs MCP server"
      transport: "streamable_http"
      url: "https://developers.openai.com/mcp"
```

### 第 5 步：启用与停用

要停用一个技能而不删文件，在 `~/.codex/config.toml` 里写 `[[skills.config]]`：

```toml
[[skills.config]]
path = "/absolute/path/to/release-notes/SKILL.md"
enabled = false

[[skills.config]]
name = "legacy-review"
enabled = false
```

规则有三条：每条只能用一个选择器；绝对路径 `path` 精确匹配一个 `SKILL.md`，`name` 匹配所有同名技能；多条同时命中时，最后一条生效。

想对当前项目关掉全部内置系统技能，在项目的受信任 `.codex/config.toml` 里写：

```toml
[skills.bundled]
enabled = false
```

改完配置要重启 Codex。这一步最容易漏：技能文件的变更是自动检测的，配置的变更要重启才生效。

给集成方的两条对应接口：app server 的 `skills/list` 按一组 `cwd` 列出可用技能，结果可能按目录复用缓存，要强制从磁盘刷新就带 `forceReload`；`skills/config/write` 按路径启停技能，和上面的 `[[skills.config]]` 做的是同一件事，只是入口不同。这些配置键在配置层级里的位置，见 [配置详解](./05-配置详解.md)。

### 第 6 步：测触发，再迭代

- 用一个真实请求跑一遍。结果漏了步骤或偏离格式，回去改指令。
- 拿几条提示词去撞 `description`：一条该触发的，一条不该触发的，确认触发行为正确。

想装官方精选的技能来本地用，交给内置的安装器，比如装 Linear 技能：

```text
$skill-installer linear
```

也可以让它从别的仓库下载技能。这条路只适合本地配置和试验；要分发自己的技能，用插件。

## 5. 脚本与参考文件：什么时候用，怎么跑

| 目录 | 放什么 | 什么时候用 |
| --- | --- | --- |
| 不建子目录 | 纯指令 | 默认选择，大多数流程够用 |
| `scripts/` | 可执行代码 | 需要确定性的行为，或者要调用外部工具 |
| `references/` | 文档 | 指令要引用的材料太多，不适合全放进正文 |
| `assets/` | 模板、资源 | 输出要套用固定的格式 |

官方的原则：**能用指令解决就不写脚本**。指令写成祈使句的步骤，每步写明输入和输出。

「执行策略」在官方资料里没有为技能脚本单设字段。从机制上推导：技能脚本不是技能系统替你执行的，而是模型读完 `SKILL.md` 后，用自己手里的命令执行能力去跑的，所以走的是宿主现有的沙箱和审批策略。写脚本前先想清楚，它在别人的审批设置下能不能跑通。细则见 [沙箱审批与安全](./08-沙箱审批与安全.md)。

这里要补一条配置参考页里的事实，把上面的推导再收窄一点：技能脚本没有自己专属的沙箱字段，但它的审批提示在细粒度审批策略里是一个独立的类别。`approval_policy` 可以写成 `granular` 形式，逐类决定哪些提示保留、哪些自动拒绝，其中 `approval_policy.granular.skill_approval` 为 `true` 时，技能脚本的审批提示才允许弹出。同一组里还有 `approval_policy.granular.mcp_elicitations`（MCP 服务器向用户要输入的提示）和 `approval_policy.granular.request_permissions`。无人值守的场景里把这几项设成 `false`，脚本不会停下来等人，而是直接被拒绝。所以写脚本时别把「用户会点确认」当前提。

## 6. Record & Replay：示范一遍，生成技能

有些流程说不如做：报销、订车位、建一个配置正确的 issue、下载固定报表。Record & Replay 让你在 Mac 上操作一遍，系统把流程观察下来，起草成一个可复用的技能。重放时可以用 Computer Use、浏览器操作、已安装的插件，或者它们的组合。

前提两条：macOS；Computer Use 可用且已开启。流程也要合适：它最适合步骤稳定、成败标准清楚的流程。原因是录制时系统学的是你做的动作和屏幕上的窗口内容，步骤本身如果在变，录下来的就不是流程，而是这一次的巧合。

1. 在 ChatGPT 桌面应用里切到 ChatGPT 并打开 Work，或者选 Codex，然后打开 **Plugins**。
2. 打开 **+** 菜单，选 **Record a skill**。
3. 看一眼建议的提示词，补上背景，提交。
4. 聊天请求录制你的操作时，准备好就批准。
5. 在 Mac 上把流程做一遍。
6. 做完后从菜单栏或浮层停止录制，或者直接告诉聊天你做完了。

录制会一直持续到你停下。停下之后，ChatGPT 或 Codex 检查录到的流程并起草技能，说明什么时候用、需要什么输入、有哪些步骤、怎么验证结果，你还可以继续提修改要求。重放时开一个新对话，让它用这个技能，并把这次不一样的值告诉它，比如要上传的文件、报表的日期范围。

重放时技能扮演的角色是「可复用的上下文」：新对话读这份技能，再用当前环境里有的工具把流程做一遍。所以重放能不能成，取决于当时的环境开了什么，Computer Use、浏览器操作、已装的插件缺一样，对应的步骤就做不了。这也是它只适合稳定流程的另一个原因：技能教的是做法，具体点哪里由当时的工具决定。

录得好的要点：

- 演示要短且完整，流程做完就停，别顺手做无关的清理。
- 开录前把目标和每次可能变的输入说清楚。
- 输入要真实，但别用密钥和敏感数据。
- 录完再打磨，把藏在习惯里的偏好写出来：命名规范、字段默认值、决策点。

找不到入口时先查管控配置：组织如果用 `requirements.toml` 管理 Codex，`[features].computer_use` 这一项同时控制 Record & Replay，设成 `false` 两个功能都不可用。

Record & Replay 的产物是技能。要把一个稳定的包发给团队、把多个技能打包、带上连接器或 MCP 服务器，就再包成插件。

## 7. 插件：组成、安装、构建与测试

### 插件里能装什么

| 组成 | 说明 | 注意 |
| --- | --- | --- |
| 技能 | 可复用的指令，按需加载 | 安装后要开新会话或新对话才可用 |
| MCP 服务器 | 定义工具、负责认证、返回结构化数据、对外部系统执行动作，可选带自定义界面 | 可能需要额外配置或认证 |
| 浏览器扩展 | 插件流程需要的浏览器能力 | — |
| Hooks | 在 Codex 运行时的生命周期节点执行的命令 | 云端编排的 ChatGPT Work 不支持；脚本必须存在于执行环境里，在网页上装插件不会部署脚本；运行前要审查并信任 |

MCP 服务器和 Hooks 的细节见 [MCP 与 Hooks](./07-MCP与Hooks.md)。

Hooks 那一格还有半句话没写进表：企业里的脚本要么由自己的工具装到执行环境，要么由管理员通过移动设备管理（MDM）下发。另外，面向 ChatGPT 的构建插件文档用的是另一组词：插件可以只有技能、只有 app，或者两者都有，app 指的是连到其它服务的连接器。它给的四个例子最容易看清分工：

| 例子 | 靠什么 |
| --- | --- |
| 找一份你有权限访问的文件 | app |
| 把你给的文档总结成概述、要点和待确认问题 | 技能 |
| 把你提供的信息套进一个标准格式 | 技能 |
| 比较两份文档 | app 取回文档，技能按你的清单来比 |

一句话概括：技能负责「怎么做」，app 提供做这件事需要的信息或动作。插件的名字可能取自一个服务，也可能取自一个流程，光看名字判断不了里面有什么，要点开详情。官方点名的几个例子正好说明这种差别：Codex Security 插件用来扫描授权范围内的代码、确认疑似漏洞；Gmail、Google Drive、Slack 插件围绕的是一个服务；SVG & 3D Design 是一项能力。

还有一条正在发生的迁移：ChatGPT Enterprise 里的自定义 GPT 正在被淘汰，官方给的替代方向就是插件。手里有自定义 GPT 流程的，按官方「把自定义 GPT 流程迁到插件」那篇文档走，它分成工作区准备、迁移、测试、分享四部分。别在旧格式上继续投入。

### 清单（manifest）

从 Hooks 文档能确认的清单事实有三条：

- 清单是插件根目录下的 `.codex-plugin/plugin.json`，官方示例里出现的字段有 `name` 和 `hooks`。
- 插件启用时，Codex 默认到插件根目录找 `hooks/hooks.json`；清单里的 `hooks` 可以覆盖它，取值可以是一个以 `./` 开头的路径、这样的路径组成的数组、一个内联的 hooks 对象，或者内联对象的数组。路径相对插件根目录解析，且必须留在插件根目录内。
- 插件提供的 HTTP MCP 服务器可以在 `.mcp.json` 里声明 OAuth 设置，字段用驼峰写法：`clientId`、`callbackUrl`、`callbackPort`。

```json
{
  "name": "repo-policy",
  "hooks": "./hooks/hooks.json"
}
```

清单的完整字段和打包规则在 OpenAI 开发者文档的 Build plugins 指南里，以那份指南为准。

不过官方「从 GitHub 导入并同步插件」那篇文档给了一份完整的原生插件清单示例，能确认的字段都在这里：

```json
{
  "name": "team-tools",
  "version": "1.0.0",
  "description": "Use the team's approved tools.",
  "author": {
    "name": "Example team"
  },
  "apps": "./.app.json",
  "interface": {
    "displayName": "Team tools",
    "shortDescription": "Use approved team tools",
    "longDescription": "Connect to the team's existing app.",
    "developerName": "Example team",
    "category": "Productivity",
    "capabilities": ["Read"]
  }
}
```

| 字段 | 含义 |
| --- | --- |
| `name`、`version`、`description` | 插件名、版本、一句话说明 |
| `author` | 作者，示例里只有名字 |
| `apps` | 指向插件根目录的 `.app.json`，用来引用已经存在的 app |
| `interface` | 展示信息，下面细说 |
| `hooks` | 上一段说的 hooks 入口，可以覆盖插件默认的 hooks 文件 |

`interface` 这一段和技能的 `agents/openai.yaml` 是同一个思路，只是键名换成了驼峰写法：展示名、长短两句介绍、开发者名、分类，再加一个能力标签数组。

`.app.json` 有两处容易写错。文件名带前缀的点，写成 app.json 不支持。里面用 `apps` 列出要引用的 app，每一项写 app 的 `id`，插件离不开这个 app 时再把 `required` 设为 `true`。id 必须是 app 自己的 id，支持的前缀是 `asdk_app_`、`connector_`、`templated_apps_`；不能拿插件自己的 id 来填，插件地址里插件 id 的前缀后面那一串，才是它所代表的 app 的 id。这个文件只是指向一个已有的 app，既不创建 app，也不给任何人访问权，该配的角色和认证要另外配。

目录布局和 marketplace 清单是一对。官方示例的布局是仓库根下放 `.agents/plugins/marketplace.json`，插件目录在它旁边：

```text
team-plugins/
├── .agents/plugins/marketplace.json
└── plugins/team-tools/
    ├── .codex-plugin/plugin.json
    └── .app.json
```

`marketplace.json` 是一个 JSON 文件，用 `plugins` 数组列出要导入的插件。同一个仓库里的插件用本地路径，路径相对 marketplace 的根目录，而不是相对 `.agents/plugins/`：

```json
{
  "name": "team-plugins",
  "interface": {
    "displayName": "Team plugins"
  },
  "plugins": [
    {
      "name": "team-tools",
      "source": {
        "source": "local",
        "path": "./plugins/team-tools"
      }
    }
  ]
}
```

导入时选中的目录必须含下面三种文件之一。这一点对从 Claude Code 过来的人最关键，因为 Codex 直接认 Claude 的 marketplace 格式：

| 文件 | 格式 |
| --- | --- |
| `.agents/plugins/marketplace.json` | Codex marketplace，带 `plugins` 数组 |
| `.claude-plugin/marketplace.json` | Claude 兼容的 marketplace，带 `plugins` 数组 |
| `.claude-plugin/plugin.json` | 单个 Claude 插件，在没有 marketplace 清单时 |

marketplace 里的条目可以引用原生插件、Claude 兼容插件、Agent Plugins 1.0 包，或者受支持的技能包。Codex marketplace 的条目还支持两种 GitHub 来源：`git-subdir` 指向 GitHub 子目录里的插件，`url` 指向 GitHub 仓库根目录的插件。Git 来源可以指定 `ref`，或者完整的 40 位 commit `sha`。

### 安装、启用、更新、卸载

ChatGPT 与 Codex 共用同一个通用插件目录，按来源分标签页：**OpenAI**、**你的工作区名**、**Personal**（有权限时含 Created by me 和 Shared with me），另有一行 **Installed** 看已安装的。

Codex CLI 里这样打开插件浏览器：

```text
codex
/plugins
```

浏览器按 marketplace 给插件分组。用标签页切换来源，打开插件看详情，安装或卸载条目，在已安装的插件上按空格键开关。装完先开新会话，才能用里面的技能和工具。

桌面应用和网页版：进 **Plugins** 标签页，搜索或浏览并打开详情，点加号安装，需要连接 MCP 服务器时按提示连接（有的安装时就要认证，有的等到第一次使用），然后开新对话，直接描述任务，或输入 `@` 指定插件或它带的某个技能。

四条边界：

- **API key 登录**：用 OpenAI API key 登录 Codex 时，可以在 Codex CLI 和桌面应用的 Codex 里浏览、安装、管理受支持的 OpenAI 精选插件。部分插件不可用，因为它们的连接流程需要当前不支持的 OAuth 能力。
- **Desktop only**：带这个标记的插件必须用 ChatGPT 桌面应用安装和使用，移动端不可用。
- **卸载**：在支持的插件浏览器里打开插件，选 **Uninstall plugin**。工作区安装的或默认的插件可能没有这个选项。卸载只是从这个环境里移除插件包，单独建立过连接的 MCP 集成会留在 ChatGPT 里，要去那里断开。
- **权限归属**：插件能力在 Codex 宿主上运行时遵循宿主的沙箱和审批策略；连到外部服务后，用的是那个服务自己的认证和访问控制。

更新分三种情况：

| 对象 | 怎么更新 | 生效 |
| --- | --- | --- |
| 本地技能 | 改文件 | 自动检测；没出现就重启 Codex |
| marketplace 里的插件 | 工作区管理员可以从 GitHub 导入并同步 marketplace；给集成方用的 app-server 接口有 `marketplace/upgrade`，用来刷新已配置的 Git marketplace | 开新会话 |
| 自己建的插件 | ChatGPT 的 **Plugins** 里选中插件，选 **Edit Plugin**，用对话描述改动 | 改完重新测 |

### 认证与数据：三条容易想当然的规则

**Sign in with ChatGPT 只管登录，不管授权。** 连接插件时，如果插件和对方站点都支持，可以选 **Sign in with ChatGPT** 来创建或关联你在那个服务里的账号。官方说这项能力正在以测试版逐步开放，点名的站点有 Airtable、GitLab、HubSpot、Notion、Supabase 和 Vercel。它分享给对方的只有姓名、邮箱和头像。这不会让插件拿到你的数据，也不会自动批准任何动作，插件申请的权限仍然要你单独审一遍。

**连接用的是谁的身份，要先看清。** 一次请求用哪个外部身份、带哪些权限，是由认证方式决定的。在 ChatGPT 网页版里，个人连接用的是你自己的账号；受支持的体验可以复用一个已经授权的共享账号连接，不必每次输入那个账号的凭据；有些方式还会要求请求方经过验证。同一个插件换一种连接方式，能看到的记录可能就不一样。

**数据发出去，适用的是对方的条款。** ChatGPT 通过 MCP 服务器发送数据时，适用的是那个服务的条款和隐私政策。所以选插件时，把它带的 MCP 服务器列出来看一遍，比读插件介绍更有用。

### 用配置控制本地插件

插件浏览器里按空格开关，落到配置文件里是这两张表：

| 配置键 | 作用 |
| --- | --- |
| `plugins.<plugin>.enabled` | 启用或停用一个本地 marketplace 里的插件，键写成 `plugin-name@marketplace-name` |
| `plugins._default.enabled` | 已安装插件的默认启用状态，上一行逐个插件覆盖它 |

两点要知道。受信任的项目配置可以覆盖用户级、云端托管和系统级的默认值，但它覆盖不了工作区托管的启用状态。停用不等于冻结：刷新 marketplace 时，配置里的插件照样可能被安装或更新，只是不启用。管理员要整体关掉本地客户端的插件功能，在 `requirements.toml` 里把 `features.plugins` 设为 `false`，用 API key 登录 Codex 时同样生效。

### 从 GitHub 导入并同步 marketplace

团队级的分发走这条路：管理员把 marketplace 仓库导入工作区，之后由 ChatGPT 每天自动同步。前提是管理员身份，用的 GitHub 账号要能读 marketplace 仓库和它引用到的每一个仓库，公开和私有仓库都支持，工作区导入目前也只支持 GitHub 仓库。

1. 进 **Admin** > **Plugins**，选 **Add** > **Import marketplace**。
2. **Source** 填仓库地址，只填仓库本身，不带分支或子目录。
3. marketplace 在子目录里就填 **Path**，在仓库根就留空。不要填清单的文件名。
4. 可选填 **Branch, tag, or commit**。留空用默认分支；填分支以后能收到更新，填固定的 commit 就把你选的版本钉住。
5. 选 **Import marketplace**，按提示完成 GitHub 授权。特别大的 marketplace 首次导入可能要一个小时，之后的每日同步通常几分钟。
6. 看 **Import results**，再逐个打开导入的插件，配置安装策略和它需要的 app。

导入前有两条默认行为要先知道，它们决定了成员能看到什么。新插件默认对成员**可安装**，需要认证的由成员在安装时自己完成。仓库里所有合法的条目都会被处理，之后每天自动同步一次，新增的插件自动进来。所以合并仓库改动之前先看一眼改了什么，自动同步会把新插件一起带进来。

同步之后要读状态和报告。一次同步可以整体完成，但个别插件出错；更新无效时，那个插件保留上一个能用的版本，在 GitHub 里修好再点 **Sync now**。还有两个方向相反的操作别搞混：从 marketplace 里删掉一个插件的条目，工作区里那份还在，只是标成 **No longer in source**；而在 ChatGPT 里删除 marketplace，会把它导入的所有插件一起删掉。同步用的是导入它的那位管理员的 GitHub 连接，换人就由新的管理员用同样的 Source、Path 和分支值重新导入一次。

这里也解释了 **Desktop only** 标记的一个来源：导入的插件只要声明了 MCP 服务器，就可能被标成 Desktop only，哪怕服务器的地址是远程 HTTPS；加一个 app 引用文件也不会自动去掉这个标记，因为一个远程 MCP 服务器本身并不能让插件在网页版里跑起来。

### 带着走的示例：一个要逐次确认的插件

Apple Messages 插件能说明「插件能力加审批」在实际产品里长什么样。它在 ChatGPT 桌面应用的 Codex 和 ChatGPT Work 里运行，读取和搜索你 Mac 上的 iMessage、SMS 和 RCS 会话，并代你通过「信息」app 发消息。这个版本里它只包含在 Apple Silicon（arm64）的桌面应用构建中，并且跑在你的 Mac 上；网页版、移动端、Codex CLI 和 IDE 扩展里都直接用不了。

1. 打开 **Plugins**，找到 Apple Messages 插件并安装。
2. 开一个新的 Codex 或 ChatGPT Work 对话，让它查找、总结、起草或发送一条消息。
3. 在 ChatGPT 读取「信息」之前，授予它请求的 macOS 权限。
4. 放行发送之前，先核对消息内容和收件人。

默认每一条消息发送前，都要你批准内容和收件人。选 **Allow once** 只批准这一次；选 **Always allow sending to this chat**，以后发给这个会话就不用再确认。官方把风险说得很直白：可能含不可信或误导性指令的会话，要保留逐次确认，因为长期授权拿掉的是你以自己身份发出消息前的最后一次复核机会。想恢复逐次确认，进 **Settings** > **Computer use**，在 **Messages** 旁边选 **Manage**，在 **Always allowed to send** 下点掉那个会话并确认 **Remove**。

它有一个已知问题值得记住，因为它揭示了一条通用的依赖关系：任务如果设成 **Full access**，或者以别的方式关掉了审批提示，Apple Messages 可能弹不出发送所需的确认。这时换成 **Ask for approval** 或 **Approve for me** 再试。也就是说，一个依赖审批才能工作的插件，在「不询问」的配置下反而做不了事。托管工作区里，管理员可以通过现有的 Computer Use 控制关掉它。

### 插件自带的 MCP 服务器

插件可以在清单里捆绑 MCP 服务器，由插件启动，用户配置不设它的启动命令。但开关和工具策略仍然归你管，写在 `plugins.<plugin>.mcp_servers.<server>` 下：

```toml
[plugins."sample@test".mcp_servers.sample]
enabled = true
default_tools_approval_mode = "prompt"
enabled_tools = ["read", "search"]

[plugins."sample@test".mcp_servers.sample.tools.search]
approval_mode = "approve"
```

### 建插件的两种方式

**方式一：对话生成。** 在 ChatGPT 里用 Plugin Creator，不用写代码。前提是工作区启用了插件创建，你有 **Use plugins** 权限，并且 Plugin Creator 在你的工作区可用。

1. 开一个 Chat 或 Work 对话，输入 `@`，搜索 **Plugin Creator**，选中。
2. 描述流程，讲清四件事：

| 要素 | 写什么 |
| --- | --- |
| 目的 | 这是哪个重复任务，什么时候用 |
| 输入 | 你会提供什么信息，附带的文件各怎么用 |
| 输出 | 给谁看，格式、长度、语气，有例子就附上 |
| 规则 | 必须执行的步骤、哪些要你复核、信息缺失怎么办（提问，或标注「未提供」） |

3. 附上模板、示例或参考文件，回答它的提问，改到符合为止。第一版只做一个流程。
4. 按提示完成，过一遍名字、描述、指令和参考材料。新的工作区插件默认是私有的，可以先测再分享。

在 Codex 里，对应的入口是 `$plugin-creator`，用来在本地创建并测试一个带 MCP 服务器的插件。

拿官方的 Document Summary 例子，把上面第 2、3 步落到具体的提示词上。这个插件把一份文档整理成概述、要点和待确认问题三段，官方的示范提示词翻译过来是：

```text
创建一个叫 Document Summary 的插件。把我提供的文档总结成三段：概述、要点和待确认问题。格式用附带的模板。总结只依据文档本身。要求的信息缺失时，标注为未提供。不要修改源文档。
```

四句话对应简报的要素：做什么、依据什么、缺了怎么办、不许做什么。最后一句是很多人会漏的，它把「不许改原文」写成了规则，而不是指望模型自觉。

第 3 步里的参考文件还有一个分寸：要的是能对新输入重复使用的指令，所以某一份具体文档的细节要标成「测试用的例子」，别让它们变成规则的一部分。名字和描述也要写清楚，你和同事以后才认得出什么时候该用它。

要带 app 的话，告诉它用哪个 app、读什么信息或做什么动作、哪些你想先复核。官方示范的写法是：

```text
把 [app name] 加进 Document Summary，前提是我能用它。读取我链接的文档，在对话里起草概述、要点和待确认问题，保留「标注缺失信息」的规则。不要在这个 app 里创建或编辑文件。访问不了文档就让我上传。
```

这条提示词自己就把写权限收掉了：只读，只在对话里出稿，访问不了就退回来让人上传。原因在官方的说明里：加一个 app 不会带来新的访问权，工作区的 app 和动作设置、连接权限、你在源服务里的权限照旧生效，用这个插件的同事也各自需要相应的 app 权限和连接。

**方式二：按开发者指南手工打包。** 要本地脚手架、手动搭 marketplace、自己写清单，走 OpenAI 开发者文档的 Build plugins 指南。插件要提交公开评审时，再走 Submit plugins 流程。

### 测试与分享

装上（如果提示你安装），然后开一个新对话，用 `@` 选中插件，给一个你熟悉的任务。查三样：结果是否遵循你的格式、是否用对了参考材料、是否指出了缺失的信息。再给一份信息缺失或含糊的输入，看它能不能识别出缺口。用了 app 的，确认它能访问任务需要的信息或动作。打算在 Chat 和 Work 里都用的，两边各测一遍，因为可用的工具和 app 可能不同。留几条示例提示词，每次改完插件都重跑。

改的时候说清三件事：改哪个行为或哪个参考文件、想改成什么样、哪些要保持不变。

| 权限 | 管什么 |
| --- | --- |
| **Use plugins** | 创建、编辑、使用插件；编辑已有的还要有编辑权限 |
| **Share plugins** | 分享给指定的人或组 |
| **Publish plugins to workspace** | 放进工作区目录 |

分享和安装是两回事：收到的人仍然要自己安装，除非管理员已经替他们装好。流程如果用了 app，每个人还得有相应的 app 访问权限和账号连接。分享时附一条示例提示词，并说明由谁维护。

改插件时，官方的两条示范提示词值得照着写。改输出：

```text
把 Document Summary 改成要点用表格呈现，列是 Point 和 Source。Source 里尽量标出支撑它的段落或章节。概述、待确认问题和标注缺失信息的规则保持不变。用这份文档给我看一个样例结果。
```

换参考材料：

```text
用附带的修订版模板替换现有的总结模板。其它参考文件和指令保持不变。告诉我你改了什么，然后用这份文档帮我测。
```

两条做的都是同一件事：说清改哪一处，点名哪些不许动，最后要一个样例来前后对比。

分享之前还有一道检查，管理员那侧的文档写得很具体：让一位成员用他自己的账号去试，因为插件创建者的账号权限可能和成员的不一样，你自己测通过说明不了问题。要查四件事：他能不能找到并装上这个插件；要用的 app 是否已启用、连的是哪个账号、权限够不够；团队的那个任务他能不能完成；如果开了写操作，拿一条用完即弃的测试记录去试，并到对方服务里核对结果。

装好了任务却失败时，别急着重装。官方给的排查顺序是：app 连接、允许的动作、内容限制、所连账号的权限。这四样分属不同的管控入口。成员权限决定谁能用、上传、分享、发布插件；安装设置决定谁能装、哪些默认装；app 和账号设置决定能访问哪些信息和动作。装插件这个动作只碰到了中间那一层。

## 8. 已弃用的 custom prompts：怎么迁到技能

Codex CLI 和 IDE 扩展以前支持自定义提示词：把 Markdown 文件放进 `~/.codex/prompts/`，用 `/prompts:<名字>` 调用。它已被标记为弃用，官方给的方向是技能。旧的 `draftpr.md` 长这样：

```md
---
description: Prep a branch, commit, and open a draft PR
argument-hint: [FILES=<paths>] [PR_TITLE="<title>"]
---

Create a branch named `dev/<feature_name>` for this work.
If files are specified, stage them first: $FILES.
Commit the staged changes with a clear message.
Open a draft PR on the same branch. Use $PR_TITLE when supplied; otherwise write a concise summary yourself.
```

两者的差别决定了迁移要改哪里：

| | 自定义提示词（已弃用） | 技能 |
| --- | --- | --- |
| 位置 | `~/.codex/prompts/`，只在本机 | `.agents/skills`，可以提交进仓库 |
| 调用 | 只能显式：`/prompts:<名字>` | 显式（写成 `$skill`，或用 `/skills`）或隐式匹配 |
| 元数据 | `description`、`argument-hint` | `name`、`description`，都必填 |
| 参数 | 位置参数 `$1`–`$9`、`$ARGUMENTS`、命名参数 `KEY=value`、`$$` 表示字面量 `$` | 资料未定义占位符展开机制 |
| 改完之后 | 重启 Codex 或开新对话 | 自动检测 |

迁移五步：

1. 建技能目录：团队共用放 `$REPO_ROOT/.agents/skills` 下面的 draftpr 目录，自己用放 `$HOME/.agents/skills` 下面的 draftpr 目录。
2. 把 `description` 搬进 frontmatter，补上 `name`。语义要变：原来是「命令下面的一行说明」，现在是「触发条件」。
3. 把参数改写成「输入」段落，把可选参数列清楚，让模型缺了就问。
4. 用 `$draftpr` 验证显式调用，再用「帮我开个草稿 PR」这类说法测隐式触发。
5. 确认不再用旧文件，再从 `~/.codex/prompts/` 删掉。

迁完的 `SKILL.md`：

```md
---
name: draftpr
description: 准备分支、提交并开 draft PR。当用户要开草稿 PR、把改动提交成 PR 时使用。只改代码、不开 PR 时不要用。
---

# 开 draft PR

## 输入

- 可选：要提交的文件。没指定就先问清提交范围。
- 可选：PR 标题。

## 步骤

1. 为这次改动新建分支，命名为 `dev/<feature_name>`。
2. 如果指定了文件，先把它们暂存。
3. 提交已暂存的改动，信息写清楚。
4. 在同一分支上开 draft PR。给了标题就用；没给就自己写一句简明的总结。
```

别把 `$FILES` 这类占位符原样搬过来：技能格式里没有对应的展开机制，而且 `$` 在 Codex 里是技能的提及符。占位符在技能里究竟怎么处理，资料没有说明，以官方为准。

清理旧文件时有两个细节：Codex 只扫 `~/.codex/prompts/` 顶层的 Markdown 文件，放在子目录里的不会被识别，非 Markdown 文件也会被忽略。

如果你是从 Claude Code 迁过来，上面这套手工迁移可以省掉大半。ChatGPT 桌面应用和 Codex CLI 都自带导入流程，CLI 里在一个空闲的会话输入 `/import`，来源可选 Claude Code 或 Cursor，选好后勾选要带过来的东西。官方给的对应关系里，斜杠命令和技能都进 Codex 的技能，插件进插件，Hooks 进 Codex hooks，MCP 服务器配置进 Codex 的 MCP 配置。CLI 最多导入最近 30 天内的 50 个对话。

导入不改动、也不删除你现有的配置。导完之后官方点名要复核的几项，几乎都和参数有关：导入的技能和子代理里的工具限制或权限；用了自定义认证、请求头、环境变量或传输方式的 MCP 服务器，可能要重新登录；导入后行为可能变化的 Hooks；以及依赖参数、shell 插值或文件路径占位符的提示词模板。最后这一项说的正是上面 `$FILES` 那类写法，导进来之后仍然要你自己处理。

## 9. 与 Claude Code 的对应

从 Claude Code 过来，概念对得上：两边都是 `SKILL.md` 形式的技能，都是「清单 + marketplace + 浏览器命令」的插件。下表左边是 Codex 的事实，右边是我对 Claude Code 的机制层理解，字段和路径以 Claude Code 官方文档为准，细节见 [Skills](../claude-code/05-Skills.md) 和 [Plugins](../claude-code/11-Plugins.md)。

| 维度 | Codex | Claude Code |
| --- | --- | --- |
| 技能定义 | `SKILL.md`，`name` 与 `description` 必填 | 同为 `SKILL.md`，frontmatter 字段都可省，`description` 建议写 |
| 仓库级目录 | `.agents/skills`，从当前目录逐层扫到仓库根 | `.claude/skills/` |
| 用户级目录 | `$HOME/.agents/skills` | `~/.claude/skills/` |
| 系统级 | `/etc/codex/skills`，加随 Codex 捆绑的内置技能 | 由企业管控配置决定 |
| 显式调用 | ChatGPT 里 `@`；Codex CLI 和 IDE 扩展里 `/skills` 或 `$` | 在提示词里点名技能 |
| 禁止隐式调用 | `agents/openai.yaml` 里把 `policy` 段的 `allow_implicit_invocation` 设为 `false` | 在 frontmatter 里写 `disable-model-invocation: true` |
| 插件清单 | `.codex-plugin/plugin.json` | `.claude-plugin/plugin.json` |
| 插件浏览器 | CLI 里 `/plugins`；桌面应用和网页版的 Plugins 标签页 | `/plugin` |
| 插件组成 | 技能、MCP 服务器、浏览器扩展、Hooks | 技能、斜杠命令、子代理、Hooks、MCP 服务器 |

最值得留意的是最后一行：Codex 的插件能带浏览器扩展，Claude Code 的插件能带命令和子代理。两边的 hooks 是兼容的，Codex 会给插件 hooks 设置 `CLAUDE_PLUGIN_ROOT` 和 `CLAUDE_PLUGIN_DATA` 两个环境变量，目的就是兼容已有的插件 hooks。

## 10. 踩坑

| 症状 | 原因 | 解法 |
| --- | --- | --- |
| 新建或修改的技能没出现 | 自动检测可能没生效 | 重启 Codex |
| 改了 `[[skills.config]]` 或 `[skills.bundled]` 不生效 | 配置变更要重启才加载 | 重启 Codex |
| 技能时灵时不灵，或不该触发时被触发 | 隐式匹配只看 `description` | 关键用例和触发词前置、写清边界；正反各测一次；不想被自动调用就设 `allow_implicit_invocation: false` |
| 技能从列表里消失并弹出警告 | 技能太多，超出初始列表预算 | 删掉不用的技能，或用 `skills.max_context_tokens` 调预算 |
| 同一个技能在选择器里出现两次 | 两处有同名技能，Codex 不合并 | 改名，或删掉其中一处 |
| 装了插件，当前会话里用不了 | 插件带的技能和工具要开新会话才可用 | 开新会话 |
| IDE 扩展里找不到插件入口 | IDE 扩展不支持插件 | 用 ChatGPT 桌面应用或 Codex CLI 安装 |
| API key 登录时某几个插件装不上 | 这些插件的连接流程需要当前不支持的 OAuth 能力 | 换用受支持的插件，其余以官方为准 |
| 网页上能搜到插件，却装不了 | 插件带 Desktop only 标记 | 改用 ChatGPT 桌面应用 |
| 插件里的 hooks 不运行 | 钩子要先审查并信任；脚本可能不在执行环境里 | 打开 `/hooks` 审查；确认脚本已部署到执行环境 |
| 看不到 Record & Replay | 不是 macOS、Computer Use 没开，或被 `requirements.toml` 的 `[features].computer_use = false` 关掉 | 逐项排查 |

前三条的因果关系值得展开，因为它们的根子是同一个：Codex 对「技能文件」和「配置文件」用的是两套加载机制。技能目录是被监视的，文件一变就重新扫描，所以技能没出现时，先怀疑自动检测没生效，重启一次最省时间。而 `config.toml` 是启动时读取的，`[[skills.config]]` 和 `[skills.bundled]` 写得再对，不重启也不会加载。隐式触发的问题出在另一头：匹配只看 `description`，模型在决定用不用之前看不到技能正文。所以「时灵时不灵」多半是描述写成了功能介绍，没写成触发条件，修的办法是回到第 4 节，把关键用例和触发词提到最前面。

再补一批，都是官方文档里点名的：

| 症状 | 原因 | 解法 |
| --- | --- | --- |
| 插件装好了，任务却失败 | app 连接、允许的动作、内容限制，或者所连账号的权限不到位 | 按这个顺序逐项查，最后才考虑重装 |
| 插件显示 **Disabled by admin** | 工作区把它设成不可用、角色没给权限，或者它需要的 app 没开放 | 管理员查工作区的可用性、成员被分到的每个角色，以及 app 访问；角色变更最多等五分钟生效 |
| 目录里看得到插件，里面的 app 却用不了 | 出现在目录里，不代表它包含的每个 app 都已就绪 | 打开详情看 **Apps** 部分；显示 **Disabled by admin** 或 **Admin approval required** 就找管理员 |
| 同步之后某个插件没更新 | 更新无效时，插件保留上一个能用的版本 | 读同步的状态和报告，在 GitHub 里修好后再点 **Sync now** |
| 从 marketplace 里删了插件，工作区里还在 | 删除条目只是把它标成 **No longer in source** | 要彻底移除就另外处理工作区里的副本；注意删除 marketplace 会连带删掉它导入的全部插件 |
| 录出来的技能带着一堆无关步骤 | 录制会一直持续到你停下 | 流程做完立刻停，别顺手做清理 |
| 用 app server 调技能，比在 CLI 里慢 | 只在正文里写了技能名，没带 `skill` 输入项，模型得自己去找 | 请求里同时带上 `skill` 输入项 |
| 组织里找不到创建或编辑插件的入口 | 不在预期的工作区，或者工作区没开放这项体验和相应权限 | 先确认所在的工作区，再请管理员核对 |
| 技能依赖的 MCP 服务器自己机器上有，同事那里没有 | 没有在 `agents/openai.yaml` 里声明依赖 | 在 `dependencies` 下声明，Codex 才会提示并安装缺失的依赖 |

## 11. 决策指引

| 需求 | 选 |
| --- | --- |
| 一类任务的步骤和格式要稳定 | 技能 |
| 技能要发给团队，或要和连接器一起发 | 插件 |
| 流程示范比描述容易 | Record & Replay，先生成技能 |
| 流程要调用外部系统，需要认证和结构化数据 | MCP 服务器，再随插件分发，见 [MCP 与 Hooks](./07-MCP与Hooks.md) |
| 要在模型每次调用工具前后做拦截 | Hooks，同样见 [MCP 与 Hooks](./07-MCP与Hooks.md) |
| 一次性任务 | 直接写提示词 |

| 情况 | 放哪、怎么建 |
| --- | --- |
| 只和某个模块、某个工作目录有关 | 该目录或仓库根的 `.agents/skills` |
| 只有你自己用，且跨仓库 | `$HOME/.agents/skills` |
| 机器或容器上所有用户、自动化脚本 | `/etc/codex/skills` |
| 需要确定性或外部工具 | 指令加 `scripts/`；其余用纯指令 |
| 自己本地试官方精选技能 | `$skill-installer` |

两张表怎么用，展开说一下推理过程，尤其是几对相邻的能力。

**技能和 MCP。** 技能解决「按什么步骤做」，MCP 解决「够得着外部系统」。很多真实的流程两个都要：技能定义流程，并点名要用哪些 MCP 工具；MCP 负责连上去。只要指令，写技能；流程要到仓库外面去取东西或做动作，接 MCP，再把它声明成技能的依赖。

**技能和 Hooks。** 两者都往模型那里送文字，区别在约束力。技能是教，模型可以不照做；Hooks 是拦，在工具调用前后强制执行一段代码。团队的规范想让它「大概率被遵守」，写技能，或者写进项目指令；想让它「不遵守就跑不动」，写 Hook，见 [MCP 与 Hooks](./07-MCP与Hooks.md)。

**技能和子代理。** 技能改的是做法，子代理改的是谁来做事、带哪些工具。要把一类吵闹的或者专门的任务，交给一个带特定工具的角色去做，用子代理。

官方给的落地顺序也印证了这一点：先写项目指令文件让 Codex 遵守仓库约定，并配上提交前检查和 linter 去强制这些规则；已经有现成插件的流程就装插件，没有就写技能，要分享时再包成插件；流程需要外部系统时接 MCP；最后才是把任务委派给子代理。

## 12. 读完之后去看哪篇

这一篇讲的是怎么把流程做成技能和插件。它们只是载体，带进来的东西各有专门的章节：

- 插件带的 MCP 服务器和 Hooks 怎么配、怎么审查，见 [MCP 与 Hooks](./07-MCP与Hooks.md)。
- `[[skills.config]]` 这些配置键落在配置层级的哪一层、谁能覆盖谁，见 [配置详解](./05-配置详解.md)。
- 技能和 `AGENTS.md` 怎么分工、项目指令文件该写什么，见 [AGENTS 与记忆](./04-AGENTS与记忆.md)。
- 技能脚本的审批提示、插件的沙箱边界为什么长这样，见 [沙箱审批与安全](./08-沙箱审批与安全.md)。
- 要在自己的程序里列技能、启停技能，app server 的接口见 [SDK 与非交互](./11-SDK与非交互.md)。
- marketplace 来源限制、插件的可用性、托管 Hooks 这些管理员侧的事，见 [企业管控与网关](./12-企业管控与网关.md)，那一篇有专门的一节讲插件与技能管控。
- 对照另一边：技能见 Claude Code 的 [Skills](../claude-code/05-Skills.md)，插件见 [Plugins](../claude-code/11-Plugins.md)；手上还有旧的斜杠命令要迁，先看 [Commands](../claude-code/04-Commands.md) 里自定义命令那一节，弄清原来的参数写法。

## 参考来源

- [Build skills](https://learn.chatgpt.com/docs/build-skills) — OpenAI 官方文档，核实日期 2026-11-24
- [Skills & Plugins](https://learn.chatgpt.com/docs/skills-and-plugins) — OpenAI 官方文档，核实日期 2026-11-24
- [Plugins](https://learn.chatgpt.com/docs/plugins) — OpenAI 官方文档，核实日期 2026-11-24
- [Build plugins](https://learn.chatgpt.com/docs/build-plugins) — OpenAI 官方文档，核实日期 2026-11-24
- [Record & Replay](https://learn.chatgpt.com/docs/extend/record-and-replay) — OpenAI 官方文档，核实日期 2026-11-24
- [Hooks](https://learn.chatgpt.com/docs/hooks) — OpenAI 官方文档，核实日期 2026-11-24
- [Model Context Protocol](https://learn.chatgpt.com/docs/extend/mcp) — OpenAI 官方文档，核实日期 2026-11-24
- [Codex App Server](https://learn.chatgpt.com/docs/app-server) — OpenAI 官方文档，核实日期 2026-11-24
- [Build plugins（开发者指南）](https://developers.openai.com/plugins/build/plugins) — OpenAI 开发者文档，核实日期 2026-11-24
- Custom Prompts（已弃用说明页）— OpenAI 官方文档，核实日期 2026-11-24
- [Import and sync plugins from GitHub](https://learn.chatgpt.com/docs/enterprise/plugin-management) — OpenAI 官方文档，核实日期 2026-11-24
- [Skill controls](https://learn.chatgpt.com/docs/enterprise/skills) — OpenAI 官方文档，核实日期 2026-11-24
- [Plugin controls](https://learn.chatgpt.com/docs/enterprise/apps-and-connectors) — OpenAI 官方文档，核实日期 2026-11-24
- [Customization](https://learn.chatgpt.com/docs/customization/overview) — OpenAI 官方文档，核实日期 2026-11-24
- [Import from another agent](https://learn.chatgpt.com/docs/import) — OpenAI 官方文档，核实日期 2026-11-24
- [Configuration Reference](https://learn.chatgpt.com/docs/config-file/config-reference) — OpenAI 官方文档，核实日期 2026-11-24
- [Managed configuration](https://learn.chatgpt.com/docs/enterprise/managed-configuration) — OpenAI 官方文档，核实日期 2026-11-24
- [Slash commands in Codex CLI](https://learn.chatgpt.com/docs/developer-commands?surface=cli) — OpenAI 官方文档，核实日期 2026-11-24

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
