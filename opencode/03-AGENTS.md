# AGENTS.md（项目入口，优先于 CLAUDE.md）

> OpenCode 的**项目指令文件**：把项目该长期遵守的规矩写进去，每个会话自动带上。同目录下 `AGENTS.md` 优先于 `CLAUDE.md`。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md) | 安装见 [01-安装与配置](./01-安装与配置.md) | 配置见 [13-配置详解](./13-配置详解.md)
>
> 基于 **英文版 [opencode.ai/docs/rules/](https://opencode.ai/docs/rules/)** 全文核对（最近一次 2026-08-27，对应官网 `Last updated: Aug 26, 2026`。注：中文版 `/zh-cn/rules/` 的「初始化」段为简化译文，未含 5 项扫描重点与「代码库答不上来会提问」，以英文版为准）。**2026-11-24 复核**：V2 文档里这一页已改叫 Instructions（[opencode.ai/docs/instructions](https://opencode.ai/docs/instructions)），加载规则、合并方式、CLAUDE.md 回退都和 V1 不同，本页按 V2 页从头重写，页面缓存抓取于 2026-11-23；`/init` 一段 V2 页没有提，以官方为准。版本以官方为准。

先说你什么时候会需要它：**新项目第一次 `opencode`，AI 问你怎么 build、测试怎么跑、哪些目录别碰——这些答案你不想每次重讲**。AGENTS.md 就是把这些答案写死的地方，之后每个会话自动加载；团队里谁开这个项目，AI 都按同一份规矩来。

官方 V2 的 Instructions 页开头把用途说得很窄、很准：`AGENTS.md` 用来给 OpenCode 持久的项目指引，写构建命令、架构说明、代码规范、验证要求。

## V1 → V2 先对表

从 V1 过来的读者先看这张表，旧文里「找到第一个就停」的说法在 V2 已经不成立：

| 项 | V1 口径（Rules 页） | V2 口径（Instructions 页） |
|---|---|---|
| 官方页名 | Rules | Instructions |
| 向上查找 | 从当前目录向上找，每类首个匹配胜出 | 全局文件，加上从工作区目录到 home 目录（工作区在 home 之外则到项目根）的每一个 `AGENTS.md`，全部加载 |
| 合并方式 | 找到即停 | 按就近优先的顺序拼接，不解决冲突 |
| 全局文件 | `~/.config/opencode/AGENTS.md` | 不变 |
| `CLAUDE.md` | 同目录 `AGENTS.md` 优先 | 不变：没有 `AGENTS.md` 的目录才读 `CLAUDE.md`；两者做成软链接只加载一次 |
| 关闭开关 | `OPENCODE_DISABLE_CLAUDE_CODE_PROMPT`、`_SKILLS`、`OPENCODE_DISABLE_CLAUDE_CODE` | `OPENCODE_DISABLE_CLAUDE_CODE_PROMPT=1`、`OPENCODE_DISABLE_CLAUDE_CODE=1`，另有 `OPENCODE_DISABLE_PROJECT_CONFIG=1`；`_SKILLS` 那个变量 V2 页没有提 |
| 运行中修改 | 旧文没提 | 全局文件和向上发现的文件，改了会更新；探索时才发现的嵌套文件，改了不自动生效 |
| `instructions` | 文件、glob、URL，远程 5 秒超时 | 基本不变，多了 `~/` 路径；加载在 `AGENTS.md` 之后 |

![图：AGENTS.md / CLAUDE.md 三路查找顺序](../assets/oc-agents-lookup.png)

*图：V1 时期画的「AGENTS.md / CLAUDE.md 三路查找顺序」，这次重核保留原图。V2 的差别见第 3 节：项目侧不再是「向上找到第一个就停」，而是从工作区到 home 目录（或项目根）的全部 `AGENTS.md` 都加载、就近优先拼接；「同目录 `AGENTS.md` 压过 `CLAUDE.md`」和「全局文件在 `~/.config/opencode/AGENTS.md`」这两点没变。*

---

## 目录

- [1. 名称与位置](#1-名称与位置)
- [2. 发现规则](#2-发现规则)
- [3. 优先级与合并](#3-优先级与合并)
- [4. 运行中改了文件会怎样](#4-运行中改了文件会怎样)
- [5. instructions：额外指令](#5-instructions额外指令)
- [6. 按 agent、按会话定制](#6-按-agent按会话定制)
- [7. 写什么](#7-写什么)
- [8. 踩坑](#8-踩坑)
- [9. 决策指引](#9-决策指引)

---

## 1. 名称与位置

**文件名**：`AGENTS.md`。某个目录没有它，OpenCode 才读同目录的 `CLAUDE.md`。

| 范围 | 路径 | 进不进 Git | 放什么 |
|---|---|---|---|
| 全局 | `~/.config/opencode/AGENTS.md` | 不进 | 到处适用的指引 |
| 仓库级 | 项目根 `AGENTS.md` | 进 | 仓库范围的指引 |
| 目录级 | 越靠近代码的目录 | 进 | 更具体的指引 |

官方的建议是：到处适用的指引放全局文件；仓库范围的指引放项目根；更具体的指引放得离它覆盖的代码更近。项目指令文件要提交进仓库，这样每个在这里干活的人拿到的指引是同一份。

全局文件之外，项目里能有多少个 `AGENTS.md` 没有上限，每个目录一个即可。真正要你决定的不是数量，是每份管多宽。

## 2. 发现规则

V2 有两条发现路径，方向相反，行为差别很大。这一节是全文最容易踩空的地方。

### 2.1 启动时：向上找，全部加载

把 `AGENTS.md` 放在它该生效的目录里。OpenCode 先加载全局文件，再加载从当前工作区目录到 home 目录之间的每一个 `AGENTS.md`：

```text
~/.config/opencode/AGENTS.md
~/code/my-project/AGENTS.md
~/code/my-project/packages/AGENTS.md
~/code/my-project/packages/web/AGENTS.md  ← 当前工作区
```

这四个文件全部加载，按下面的顺序拼接：

```text
~/.config/opencode/AGENTS.md
packages/web/AGENTS.md
packages/AGENTS.md
AGENTS.md
```

两点要看清：不是找到第一个就停；顺序是全局在最前，项目内从近到远。

### 2.2 探索时：向下找

工作区以下的指令文件，是 agent 探索项目的过程中才发现的。读一个文件、列一个目录，会把位于目标和工作区之间的所有 `AGENTS.md` 加载进来：

```text
my-project/                         ← 当前工作区
├── AGENTS.md                       启动时加载
└── packages/
    └── web/
        ├── AGENTS.md               这片区域被读到时加载
        └── src/
            └── app.ts              读取目标
```

把工作区开在 `my-project/` 根上，`packages/web/AGENTS.md` 不会在启动时进上下文；等 agent 去读 `packages/web/src/app.ts`，它才被带上。monorepo 里这是个省上下文的好机制：各子包的规矩只在用到时才占位。

加载之后的行为，官方写了三条：

- 嵌套文件按就近优先加载，并且在它的指令条目还留在模型可见历史里的那段时间内做去重。同一片区域再读一遍，通常不会再注入一次。
- 压缩（compaction）或回滚把这个条目挤掉之后，后续再读可能把文件重新加载进来。
- 嵌套文件加载之后，对它的修改不会被自动发现。要让新文本立刻生效，开新会话。

### 2.3 两个边界

- **工作区在项目根之外**：只加载全局文件。
- **关掉项目指令**：`OPENCODE_DISABLE_PROJECT_CONFIG=1` 跳过项目 `AGENTS.md` 的发现，全局文件不受影响。

## 3. 优先级与合并

### 3.1 V2 没有「谁覆盖谁」

官方两句话定了性："These sources are combined rather than used as overrides"，以及 OpenCode 合并这些文件，但不解决它们之间的冲突。

所以 V2 里的「优先级」只剩两层意思：

| 含义 | 规则 |
|---|---|
| 同一目录里两个文件 | `AGENTS.md` 永远压过 `CLAUDE.md` |
| 多份 `AGENTS.md` 之间 | 只有拼接顺序（全局、近、远），没有覆盖；互相矛盾的话，两句都会送给模型 |

写法要跟上这个机制：近处写具体的，远处写通用的，两层别写相反的话。

### 3.2 指令装配顺序

模型实际收到的指令，是六个来源按固定顺序拼起来的：

| 顺序 | 来源 |
|---|---|
| 1 | 选中的 agent 或 provider 的 system prompt |
| 2 | Code Mode 的工具指引（启用时） |
| 3 | MCP server、reference、skill 的指引 |
| 4 | 全局与项目的 `AGENTS.md`，然后是 `instructions` 里配置的指令 |
| 5 | 内置的日期与环境上下文 |
| 6 | 经 API 传入的会话级指令条目 |

第 3 层里的 skill、MCP、reference，各自的指引排在 `AGENTS.md` 之前；之后才发现的嵌套 `AGENTS.md`，按发现顺序加进会话历史。一句话记：**`AGENTS.md` 是你可控的、稳定的那一层，它前面是 agent 自己的身份，后面是日期环境这些杂项。**

### 3.3 和 CLAUDE.md 的关系

三条规则：

1. 某个目录没有 `AGENTS.md`，读同目录的 `CLAUDE.md`。
2. 没有全局 `~/.config/opencode/AGENTS.md`，读 `~/.claude/CLAUDE.md`。
3. 目录里的 `AGENTS.md` 永远胜过它的 `CLAUDE.md`，所以把两者做成软链接只会加载一次。

从 Claude Code 迁过来的项目因此可以直接跑。但我的建议不变：长期用就把 `CLAUDE.md` 改名成 `AGENTS.md`，或者做软链接。别维护两份，同目录并存时 `CLAUDE.md` 根本不会被读。

三个开关：

| 变量 | 效果 | 何时用 |
|---|---|---|
| `OPENCODE_DISABLE_CLAUDE_CODE_PROMPT=1` | 跳过所有 `CLAUDE.md` | 项目已统一用 `AGENTS.md`，不想让旧的 `CLAUDE.md` 再混进来 |
| `OPENCODE_DISABLE_CLAUDE_CODE=1` | 跳过所有 `CLAUDE.md`，连同 `.claude` skills | 彻底关掉 Claude Code 兼容层 |
| `OPENCODE_DISABLE_PROJECT_CONFIG=1` | 跳过项目 `AGENTS.md` 的发现，不动全局文件 | 排查「是不是项目指令在捣乱」 |

前两个开关由服务在启动时读取。V2 持有会话状态的是后台服务，所以要落到服务进程上才稳：

```bash
opencode service set env OPENCODE_DISABLE_CLAUDE_CODE_PROMPT 1
opencode service restart
```

V1 文章里的 `OPENCODE_DISABLE_CLAUDE_CODE_SKILLS`（只关 skills），V2 页面没有再提，以官方为准。

## 4. 运行中改了文件会怎样

全局文件和向上发现的 `AGENTS.md`，在会话运行中改了也能更新。官方给的例子是往文件末尾追加一行：

```bash
printf '\n- Run the integration suite before committing.\n' >> AGENTS.md
```

下一次模型请求之前，OpenCode 检测到改动，在投递待处理的输入之前先加一条指令更新：

```text
AGENTS.md 改动 → 指令更新 → 下一条提示词
```

几种情形下的行为：

| 情形 | 行为 |
|---|---|
| 把所有环境 `AGENTS.md` 都删了 | 告诉会话：之前那些环境指令不再适用 |
| 某次读取暂时失败 | 保留最后一次读到的指令，不当成已删除 |
| 移动会话（换工作目录） | 保留指令状态，目的地的指引以「更新」的形式引入 |
| 提交会话回滚 | 清空指令状态，在下一条提示词之前重新加载 |

「环境 `AGENTS.md`」是官方的说法，指全局文件加向上发现的那一批。指令的值是特权数据：客户端能看到哪些来源变了，看不到内容。

对照 2.2 就得到一条实用规则：**改根上的，热更新；改深处的，开新会话。**

## 5. `instructions`：额外指令

`AGENTS.md` 之外，用 `instructions` 数组加文件、glob、HTTP(S) URL：

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "instructions": [
    "CONTRIBUTING.md",
    "docs/guidelines/*.md",
    "~/rules/opencode.md",
    "https://example.com/instructions.md",
  ],
}
```

配置的指令在 `AGENTS.md` 之后加载，按列出的顺序。每个配置文档里的条目都合在一起用。

| 条目形式 | 解析方式 | 注意 |
|---|---|---|
| 相对路径或 glob | 从工作区到项目根，逐个目录查找 | 放团队规范 |
| `~/` 路径 | 从 home 目录解析 | 放个人通用规范 |
| 绝对路径 | 照原样用，文件名部分可以是 glob | |
| `http://` 或 `https://` | 配置加载时抓取，5 秒超时 | 抓不到就跳过，或保留上次抓到的内容 |

四条补充规则：

- 本地文件和 `AGENTS.md` 一样，改了会跟着更新。新匹配上 glob 的文件，要等下一次配置变更才加载。
- 缺失的文件被跳过。
- 设了 `OPENCODE_DISABLE_PROJECT_CONFIG=1`，或者工作区在项目之外时，相对条目改按全局配置目录解析。
- 连接了 OpenCode Console 工作区的话，它也能共享指令。

**团队规范放项目、个人通用规范放全局**，`instructions` 两边都能配。monorepo 想让每个子包的规矩一启动就全在上下文里，用 glob：

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "instructions": [
    "docs/development-standards.md",
    "test/testing-guidelines.md",
    "packages/*/AGENTS.md"
  ]
}
```

`instructions` 和 2.2 的自动发现解决的是同一个问题的两面：

| 做法 | 何时进上下文 | 代价 |
|---|---|---|
| 靠自动发现（子目录放 `AGENTS.md`，不写 glob） | agent 读到那片区域时 | 可能晚一步：第一次读文件时规矩才到 |
| 写进 `instructions` 的 glob | 会话启动时，和其它初始指令一起 | 每个会话都占上下文，子包多了就是固定开销 |

子包不多、规矩短，用 glob 一次加载最省心。子包很多、各包规矩长，靠自动发现。

## 6. 按 agent、按会话定制

V2 的 Instructions 页没有「给某个 agent 单独指定 `AGENTS.md`」的配置项。它的做法是把定制拆到互不干扰的几层：

| 想定制的粒度 | 用什么 | 写在哪 |
|---|---|---|
| 所有 agent、所有会话 | 全局与项目 `AGENTS.md` | `~/.config/opencode/AGENTS.md`，项目各目录 |
| 某个目录下的工作 | 该目录的 `AGENTS.md` | 子目录 |
| 某个 agent | agent 的 system prompt | `.opencode/agents/<name>.md` 的正文，或配置里 `agents` 下的 `system` |
| 某次会话 | 经 API 传入的会话级指令条目 | 以 API 文档为准 |

依据是 3.2 的装配顺序：第 1 位是「选中的 agent 或 provider 的 system prompt」，第 4 位的 `AGENTS.md` 排在它后面，照样带上。也就是说，`AGENTS.md` 是环境指令，不区分 agent。想给某个 agent 单独立规矩，别在 `AGENTS.md` 里写「如果你是某某 agent」，写进它的 system prompt。

官方的例子是一个只读的审查 agent，正文就是它的规矩：

```md title=".opencode/agents/reviewer.md"
---
description: Reviews changes for correctness and regressions
mode: subagent
model: anthropic/claude-sonnet-5-5#high
permissions:
  - action: edit
    resource: "*"
    effect: deny
  - action: shell
    resource: "*"
    effect: deny
---

Review the current changes. List findings in severity order with file and line references.
```

在对话里让主 agent 调它：

```text
Use the reviewer subagent to review my current changes.
```

子 agent 在独立的子会话里、用全新的上下文跑。子会话会不会带上工作区的 `AGENTS.md`，V2 这一页没有写，以官方为准。要保险，把 reviewer 必须遵守的规矩直接写进它的正文。

agent 的其它字段、`mode` 三态、`default_agent`，见 [09-Agent](./09-Agent.md)。

## 7. 写什么

### 7.1 最小示例

官方的三行，覆盖了三类信息：验证命令、代码归属、禁忌操作。

```md
# Project instructions

- Run `bun typecheck` after changing TypeScript.
- Keep database queries in `src/database`.
- Do not edit generated files directly.
```

换成我的一个 Java 项目，骨架是这样：

```markdown
# 项目名（如：my-server 后端服务）

技术栈：Java 17 + Spring Boot 3 + MongoDB + Redis。

## 项目结构
- `my-api/` 核心服务（用户/会话/消息）
- `my-web/` 管理后台前端
- `my-ext/` 业务扩展模块

## 编码规范
- Java 遵循阿里巴巴 Java 开发手册
- 所有 REST 接口返回统一响应体 `Result<T>`

## 常用命令
- 构建：`mvn clean package -DskipTests`
- 跑后端：`cd my-api && mvn spring-boot:run`
- 测试：`mvn test -pl my-api`

## 特殊约定
- 修改对外协议后必须同步检查客户端 SDK 兼容
- 不要直接改 `my-web/`，前端有独立仓库
```

### 7.2 要不要用 `/init`

V1 时期进项目根跑 `/init`，OpenCode 会扫一遍项目自动生成 `AGENTS.md`；已有文件时就地改进，而不是盲替换。V2 的 Instructions 页没有提这个命令，它是否保留以官方为准。不管文件怎么来，都建议人工精修。

不管谁来写，我会盯住这五类信息：

| 该覆盖的信息 | 说明 |
|---|---|
| build / lint / test 命令 | 构建代码、跑 lint、跑测试的具体命令 |
| 命令顺序与验证步骤 | 命令之间有依赖时（如先 build 再 test），写清顺序和验证点 |
| 非显而易见的架构与仓库结构 | 从文件名一眼看不出来的目录约定、模块划分 |
| 项目特有约定、配置陷阱、运维 gotcha | 踩过的坑、特殊配置、容易出错的地方 |
| 已有指令源的引用 | 如 Cursor / Copilot 规则文件，应当引用而非忽略 |

这五类和官方 V2 页开头列的四类用途（构建命令、架构说明、代码规范、验证要求）是对得上的。

### 7.3 该写 vs 别写

| 该写 | 别写 |
|---|---|
| build / lint / test 命令（AI 猜不到、干活必用） | 通用编程常识（浪费 context） |
| 文件名看不出的目录约定、模块划分 | 频繁过时的细节（如某行代码在哪） |
| 禁忌操作与坑（「别直接改 my-web/」） | 团队 wiki 能查到、随问随答的内容 |
| 只对某类任务成立的流程 | 放进 Skill，别让每个会话都背着 |

判断标准一句话：**AI 猜不到、但每次干活都要知道的，才写进去**。

按 2.2 的机制再加一条：根 `AGENTS.md` 每个会话必进上下文，子目录的 `AGENTS.md` 用到才进。所以只和某个子包有关的规矩往下放，别堆在根上。

> 完整规则与多位置查找（global / project / 子目录）见 [12-命令速查表](./12-命令速查表.md)。

## 8. 踩坑

| 症状 | 原因 | 解法 |
|---|---|---|
| 改了子目录的 `AGENTS.md`，当前会话不按新规矩来 | 向下发现的嵌套文件，加载后不再自动检测修改 | 开新会话；或者把这条规矩上移到根 `AGENTS.md`，那一份支持更新 |
| 同目录放了 `AGENTS.md` 和 `CLAUDE.md`，改 `CLAUDE.md` 没反应 | 同目录只读 `AGENTS.md` | 只留 `AGENTS.md`，或把 `CLAUDE.md` 做成指向它的软链接 |
| 根和子包的规则写反了，模型时对时错 | 多份文件只是拼接，冲突不解决 | 近处写具体的，远处写通用的 |
| 在 `AGENTS.md` 里写「只对某个 agent 生效」，没效果 | `AGENTS.md` 是环境指令，所有 agent 都带 | 写进那个 agent 的 system prompt |
| 在 shell 里 `export` 了开关，后台服务没按开关来 | 开关由服务在启动时读取，托管的服务不一定继承 shell 环境 | `opencode service set env <VAR> 1`，再 `opencode service restart` |
| 工作区开在项目根之外，项目规则一条都没加载 | 项目之外只加载全局文件 | 把工作区开回项目内 |
| 远程的指令 URL 偶尔拉不到 | 5 秒超时；拉不到会跳过，或沿用上次的内容 | 别把关键规则只放在远程 URL 上 |
| 删了 `AGENTS.md`，当前这一轮模型还按旧规矩来 | 更新发生在下一次模型请求之前 | 属于正常现象，下一条提示词起生效 |
| 模型偶尔不按指令来，查了发现是文件读取失败 | 暂时性读取失败会保留最后一次读到的指令 | 检查文件权限和路径，日志在 `~/.local/share/opencode/log/opencode.log` |
| 压缩之后，子目录的 `AGENTS.md` 又被注入了一次 | 条目被压缩挤掉后，再读到那片区域会重新加载 | 设计如此；嫌占上下文就把那份文件瘦身 |
| 用 `OPENCODE_DISABLE_CLAUDE_CODE_SKILLS=1` 关 skills 没反应 | V2 页面只列了另外两个变量 | 用 `OPENCODE_DISABLE_CLAUDE_CODE=1`，它会连 `CLAUDE.md` 一起关；只想关 skills 的独立开关以官方为准 |

想拦住 agent 自己改规则文件，可以用权限规则。下面这条是按官方通配规则（`*` 含 `/`，模式匹配整个规范化路径）推导出来的，我没有亲测，当实验性配置用：

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "permissions": [
    { "action": "edit", "resource": "*/AGENTS.md", "effect": "ask" },
  ],
}
```

agent 顺手改了根 `AGENTS.md`，之后每个会话都会跟着变。规则顺序和通配符见 [07-Permission](./07-Permission.md)。

## 9. 决策指引

| 你的情况 | 写哪里 |
|---|---|
| 团队人人都要遵守、全仓库有效 | 项目根 `AGENTS.md`，提交进 Git |
| 只约束某个子目录或子包 | 该目录的 `AGENTS.md` |
| 我个人的习惯，跨项目通用 | `~/.config/opencode/AGENTS.md` |
| 规则已有现成文件（如 `CONTRIBUTING.md`），或由团队统一发布 | `instructions` 数组 |
| 某类任务的步骤化流程，要带脚本和参考文件 | Skill，见 [05-Skill](./05-Skill.md) |
| 换一个身份、模型或权限组合去干活 | Agent，见 [09-Agent](./09-Agent.md) |
| 一次性的任务说明 | 直接写进提示词，别进 `AGENTS.md` |

`AGENTS.md` 和 Skill 的分工看官方定义就清楚：`AGENTS.md` 是持久的项目指引，在它的范围内一直在；Skill 是针对某类任务的可复用指令，相关时才声明，agent 用 `skill` 工具按需加载。

---

## 参考来源

- Instructions：https://opencode.ai/docs/instructions ｜ 页面缓存抓取于 2026-11-23，复核于 2026-11-24
- Agents：https://opencode.ai/docs/agents ｜ 同上
- Skills：https://opencode.ai/docs/skills ｜ 同上
- Permissions：https://opencode.ai/docs/permissions ｜ 同上
- Troubleshooting：https://opencode.ai/docs/troubleshooting ｜ 同上
- OpenCode 文档（V2，latest）：https://opencode.ai/docs ｜ V1 文档（Rules 页旧口径对照）：https://opencode.ai/v1/docs
- 配置 schema：https://opencode.ai/config.json

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
