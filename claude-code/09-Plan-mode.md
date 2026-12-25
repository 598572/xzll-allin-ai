# Plan mode（计划模式）

> CC 的「只读规划」权限模式——只能读、只能摸、不能改，先想清楚再动手。存量项目里防「AI 一顿操作猛如虎」的关键护栏。本篇讲全：进出的门、方案怎么批准、方案去哪了、规划期 shell 怎么管、`ExitPlanMode`、`opusplan` 双模型、`-p` 里怎么用，六种权限模式的对照全表，以及一个大重构的完整操作序列。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 上下文与压缩机制见 [19-上下文与成本](./19-上下文与成本.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md)
>
> 对照 [code.claude.com/docs/en/permission-modes](https://code.claude.com/docs/en/permission-modes)（plan mode 在 permission modes 页里；另核 settings-reference / model-config / prompt-caching / tools-reference 相关节）核实，核实日期 **2026-11-17**，CC 版本以官方为准。
>
> **2026-11-24 复核**：对照官方文档 2026-11-23 缓存重核 [`permission-modes`](https://code.claude.com/docs/en/permission-modes)、[`permissions`](https://code.claude.com/docs/en/permissions)、[`settings`](https://code.claude.com/docs/en/settings)。本轮纠正三处漂移：`Shift+Tab` 循环里**从不出现** `dontAsk`（上一版把它列进了可选模式）；项目级两个 settings 文件里写 `auto` / `bypassPermissions` **不生效**；`default` 不再是终端会话的「默认」（v2.1.283+ 终端与 VS Code 的内置起始模式是 `auto`，`claude -p` 与 SDK 才是 `default`）。权限模式一节按官方重写成对照全表。`permission-modes` 页缓存有截断（止于各端的模式切换），plan mode 专节（批准选项、`plansDirectory`、`useAutoModeDuringPlan` 等）与 `opusplan` 细节沿用 2026-11-17 核实口径；其中「规划指令以对话消息追加、不破坏缓存前缀」与「`opusplan` 每次切换 plan 都是新缓存」两条已由 [`prompt-caching`](https://code.claude.com/docs/en/prompt-caching) 2026-11-23 缓存再次确认，以官方为准。

**① 一句话**：Plan mode 是 CC 的一种「只读规划」权限模式——在这个模式下，CC 读文件、跑只读命令去摸清项目，然后**写一份改动方案给你看，但一个字节的源文件都不改**。你点头批准，它才开始动手。

官方对它的定义更干脆：读文件、跑只读 shell 命令做探索，不改你的源文件；auto 可用时，分类器批准的命令也能跑。对应的典型用法就一句——「动手之前先摸清代码库」。

**② 为什么需要**：让 AI 一上来就改大改动，容易跑偏（改错文件、改错方向）。Plan mode 强制「先出方案、后执行」——你和 CC 先把「改哪里、为什么、风险是啥」聊清楚，确认后再切回执行模式落地。**这是存量项目里防「AI 一顿操作猛如虎，结果全错」的关键护栏。** 它还能让你放心走开——让 CC 在后台深挖代码，回来直接审方案。

**③ 第一次怎么用**：三种进法，选顺手的那种：

1. **`Shift+Tab` 循环切换**到 plan（状态栏显示 `⏸ plan mode on`）。
2. **`/plan` 前缀**：直接在提示里带任务进，如 `/plan fix the auth bug`——只对当前这条 prompt 生效，不会赖着不走。
3. **启动时指定**：`claude --permission-mode plan`。

模式循环示意：

```text
auto（auto 可用时才出现在循环里）
  ↓ Shift+Tab
default（⏸ manual mode on，每步手动批）
  ↓ Shift+Tab
acceptEdits（⏵⏵ accept edits on）
  ↓ Shift+Tab
plan（⏸ plan mode on，只读规划）
  ↓ Shift+Tab
（bypassPermissions：用对应 flag 或用户 / --settings / 托管设置启用后，排在 plan 之后）
  ↓ Shift+Tab
回到 auto
```

不是每种模式都在循环里：

- **`auto`**：auto 可用时才出现；切到它不弹确认。
- **`bypassPermissions`**：用 `--permission-mode bypassPermissions`、`--dangerously-skip-permissions`、`--allow-dangerously-skip-permissions` 起步，或在用户设置、`--settings`、托管设置里写了 `permissions.defaultMode: "bypassPermissions"` 之后才出现。`--allow-` 这个变体只把模式加进循环，不激活。
- **`dontAsk`**：**从不出现在循环里**，只能用 `claude --permission-mode dontAsk` 设。

状态栏对照：

| 模式 | 状态栏 |
|---|---|
| `default` | 灰色 `⏸ manual mode on` |
| `acceptEdits` | `⏵⏵ accept edits on` |
| `plan` | `⏸ plan mode on` |
| `auto` | `⏵⏵ auto mode on` |
| `dontAsk` | `⏵⏵ don't ask on` |
| `bypassPermissions` | `⏵⏵ bypass permissions on` |

还有一条岔路：**从 Bash 权限弹窗直接切 auto**。Manual 和 `acceptEdits` 下、auto 可用时，Bash 命令的权限弹窗多一项 **Yes, and switch to auto mode**——批这条命令并把会话切到 auto（v2.1.247+；PowerShell 工具的弹窗没有这一项）。你自己的 `ask` 规则或 hook 强制弹出的框不加这一项：auto 模式下这些框照样弹，切过去也省不掉。

**退出**：没有批准框打开时再按一次 `Shift+Tab` 就走；**批准框打开时先按 `Esc`**——那种状态下按 `Shift+Tab` 等于批准方案。

## 方案出来后怎么批准

CC 把计划摆出来问你怎么走，选项按会话形态有变体：

| 选项 | 结果 |
|---|---|
| Yes, and use auto mode | 批准 + 切成 auto 模式继续（auto 不可用时显示 Yes, auto-accept edits；会话以 bypass 启动时显示 Yes, and switch to BYPASS PERMISSIONS） |
| Yes, manually approve edits | 批准 + 之后手动逐步批 |
| No, keep planning | 留在 plan 模式继续改方案 |

- 批准即退出 plan 模式、切到对应权限模式，CC 才开始改文件。要再规划，`Shift+Tab` 切回来或下条 prompt 带 `/plan`。
- **`Ctrl+G`**：把方案在默认文本编辑器里打开，你直接改完再让它走。
- 开了 `showClearContextOnPlanAccept` 设置时，选项列表**头部**多一项「批准并清空规划期上下文」——规划期的探索对话不带入执行期，窗口干干净净。
- 批准方案还会给会话起一个基于方案的自动标题（除非你已手动命名）。

**队友的方案谁批**（Agent Teams，实验性，见 [08-Subagent](./08-Subagent.md)）：主导者在 plan 模式下生成的队友，也先在 plan 模式里工作到方案就绪，然后向主导者发**方案批准请求**。你没在它生成后改过它的权限模式时，请求一到 CC 就自动批准，主导者不审；批准后队友退出 plan 模式开始实现，拿主导者当前的权限模式（主导者还在 plan 就给 Manual）。想让人审：看着某个 in-process 队友的会话时按 `Shift+Tab` 把它切到 plan 模式，那一轮的方案就改由主导者批准或打回，不问你。

## 方案的产物与持久化：写在哪、怎么活过压缩

**方案是落盘的文件，不是飘在对话里的一段话**：

| 问题 | 答案 |
|---|---|
| 存哪 | 默认 `~/.claude/plans`；可用 `plansDirectory` 设置改到项目内相对路径（如 `"plansDirectory": "./plans"`——路径出项目根、或含反斜杠时会回落到默认位置） |
| 压缩后还在吗 | **在**——`/compact` 或自动压缩后，CC **从磁盘重新注入** plan 模式写的方案（官方压缩保留表的明确条目） |
| 什么时候写 | Claude 在 plan 模式下形成方案的过程中写文件；批准与否不影响它已落盘 |

为什么 plan 模式锁得住源文件、却写得了方案：权限表里「文件修改」这一类默认要批，例外只点名了 CC 自己的 plan 文件和 auto memory 文件。方案落盘是 CC 的内部动作，不算改你的代码。

这张底牌决定了两个玩法：**长任务可以「规划 → 干活 → 中途压缩」而不丢方案**（方案会回来）；**你可以直接翻 `~/.claude/plans` 目录归档团队的方案文件**，当决策记录用（配合 [19-上下文与成本](./19-上下文与成本.md) 的压缩机制读）。

## plan 模式下 Claude 能用什么

**工具面**：文件类读取照常——`Read`、`Grep`、`Glob`、`WebFetch`、`LSP` 查符号等只读工具都在；`Edit` / `Write` 对源文件的修改被锁到方案批准之后。规划指令（plan 模式的系统提示）以**对话消息**形式追加，不改动 system prompt——所以进出 plan 模式本身**不破坏 prompt 缓存前缀**（`opusplan` 例外，见下节）。道理在缓存的组织：请求按「system prompt → 项目上下文 → 对话」排序，前缀精确匹配，对话层里追加内容不影响前两层已缓存的部分；system prompt 一变才全盘失效。plan 模式和 skill 加载都走「对话消息追加」这条路。

**调研交给 Plan 子代理**：plan 模式下 Claude 需要理解代码库时，会把调研委派给内置的 `Plan` 子代理（只读，`Write`、`Edit` 被拒；启动时不带 CLAUDE.md 和 git 状态快照）——探索输出留在另一个上下文窗口，主对话保持只读。设 `CLAUDE_CODE_DISABLE_EXPLORE_PLAN_AGENTS=1`（v2.1.198+）去掉内置 `Explore` 和 `Plan` 后，Claude 改为自己直接读文件。子代理的全部机制见 [08-Subagent](./08-Subagent.md)。

**shell 命令三分流**（规划期跑命令按第一个命中的规则走）：

| 会话形态 | 规划期 shell 怎么管 |
|---|---|
| 交互终端且 bypass 可用 | 分类器和弹窗都不管规划命令（bypass 环境本就不问） |
| auto 可用且 `useAutoModeDuringPlan` 开（默认开） | **后台分类器审**每条规划命令（关键路径删除除外）：过审的跑、拒的拦，不打扰你 |
| auto 不可用或该设置关 | 内置**只读命令集**免提示直跑；集外命令弹窗问你（沙箱 auto-allow 开着也一样问） |

内置只读命令集（所有权限模式免提示）：`ls`、`cat`、`echo`、`pwd`、`head`、`tail`、`grep`、`find`、`wc`、`which`、`diff`、`stat`、`du`、`cd` 及 git 的只读形态。**这个集合不可配置**——想对其中某条强制弹窗，给它加 `ask` 或 `deny` 规则。

> 直觉总结：plan 模式 ≠ 禁 shell。探索要用的命令（看目录、查状态、跑测试看输出）基本都在只读集或能过分类器；**改世界**的命令（写文件、推分支、装依赖）才是被拦的对象。

## ExitPlanMode 工具：方案的提交口

**方案就绪时 Claude 调 `ExitPlanMode` 工具**——它的职责就一句话（官方工具表原文）："Presents a plan for approval and exits plan mode"（呈现方案供批准并退出 plan 模式）。入参核心是 **`plan` 字段：方案全文**——你要审的就是这段文本；它同时就是写进 plans 目录的那份产物。调用这个工具会触发前文那张批准选项表。

**它也是 hook 和权限规则的挂点**：

- 权限规则层面 `ExitPlanMode` 接受裸工具名（无参数限定符形式）。
- **资深玩法：hook 自动批方案**——配 `PermissionRequest` hook 匹配 `ExitPlanMode` 返回 `behavior: allow`，方案一好就自动切模式，省掉每次点确认（见 [07-Hooks](./07-Hooks.md)）。
- 反过来想**先审后动**：默认交互本来就会弹批准框；`showClearContextOnPlanAccept` 开着还能顺带清掉规划期上下文。
- 两个边界：`ExitPlanMode` 会从所有子代理的工具集里移除，除非该子代理自己声明 `permissionMode: plan`；plan 模式下，动态工作流不会仅凭 `PreToolUse` hook 的批准就启动——要走权限规则或宿主的批准（工作流见 [23-Mods与动态工作流](./23-Mods与动态工作流.md)）。

## opusplan：规划用 Opus、执行用 Sonnet

`/model` 里有个特殊档位 **`opusplan`**：**plan 阶段解析为 Opus，批准后执行切 Sonnet**——用贵模型想清楚，用快模型干活。三个必须知道的机制细节：

| 细节 | 说明 |
|---|---|
| 每次进出 plan 都是一次**模型切换** | 每个模型有独立 prompt 缓存——`opusplan` 下进出 plan 模式各触发一次全量缓存重建（[19-上下文与成本](./19-上下文与成本.md) 失效清单的明确条目）。官方原文：`opusplan` 在 plan 模式解析为 Opus、执行时解析为 Sonnet，所以每次切换 plan 都是一次模型切换、起一份新缓存 |
| 会话恢复 | 会话保存于 Opus 或 Sonnet 且 `model` 设置为 `opusplan` 时，恢复行为按模型配置规则走（要钉死模型，恢复时传 `--model` 或设 `ANTHROPIC_MODEL`） |
| 组织模型白名单 | 白名单排除目标模型时，plan 升级跳过、规划继续用会话当前模型（自动回退同理） |

> 与 [12-命令速查表](./12-命令速查表.md) 的口径一致：`opusplan` = 「plan 用 opus 档、执行切默认模型」。选择它的隐含成本是两次缓存重建——规划-执行边界清晰的大任务才划算，小改动直接当前模型 plan 就好。

## `-p` / SDK 里的 plan mode

无交互通道同样能规划：`claude --permission-mode plan -p "..."`——同一个 `--permission-mode` flag 对 `-p` 照样管用，SDK 侧对应 plan 权限模式。要点：

- **plan 的阻断在无交互环境照旧**——`-p`、Agent SDK、VS Code 聊天面板里，plan 模式照常锁编辑（交互终端「bypass 可用则放松」的口子在这些环境不适用，`--allow-dangerously-skip-permissions` 才能事后选 bypass）。
- **`-p` 和 SDK 的内置起始模式是 `default`（Manual）**。v2.1.302+，没指定权限模式的 `claude -p` 和 Agent SDK 运行以 Manual 起步，需要批准的调用直接被拒，除非你用 allow 规则、hook、`canUseTool` 回调或 `--permission-prompt-tool` 批准。放行两条路——加 allow 规则（`--allowedTools "Bash(npm test)"`，SDK 用它的 allowed-tools 选项），或者起步就用 auto 模式让分类器审：

```bash
claude -p "Run the test suite and fix any failures" --permission-mode auto
```

```typescript
const options = {
  permissionMode: "auto"
};
```

```python
from claude_agent_sdk import ClaudeAgentOptions

options = ClaudeAgentOptions(permission_mode="auto")
```

v2.1.302 之前，这类运行如果不拉取 feature flag（比如走第三方提供商、或设了 `DISABLE_TELEMETRY`），是可能以 auto 起步的——升级后行为会变，别误判。

- **实战形态通常是「先跑 plan 会话拿方案、人审完再跑执行会话」**：规划期产物（plans 目录里的方案文件 + `/research` 式的探索输出）天然可留档复审，比在一条管道里全自动改库稳得多（组合套路见 [10-非交互CI](./10-非交互CI.md)，SDK 侧见 [24-Agent-SDK](./24-Agent-SDK.md)）。

## 权限模式对照全表

> 对照 [permission-modes](https://code.claude.com/docs/en/permission-modes) 与 [permissions](https://code.claude.com/docs/en/permissions) 官网（2026-11-24 复核）。风险一列是按机制推的实战判断。

### 六种模式一览

| 模式 | 不问就跑 | 何时问 | 适用场景 | 风险 |
|---|---|---|---|---|
| `default`（界面标 Manual；`manual` 是别名） | 工作目录内的文件读取，以及其它无需批准的动作（如起 subagent） | 绝大多数改文件、跑 shell、联网 | 敏感工作、陌生代码 | 打断多；弹窗弹到麻木就容易闭眼点 Yes |
| `acceptEdits` | 读取、文件编辑、常见文件系统命令（`mkdir`、`touch`、`mv`、`cp` 等），限工作目录或 `additionalDirectories` 内的路径 | 其余动作同 Manual | 边审边改的迭代 | 自动批的编辑一样可能改错；文件编辑的批准只管到会话结束 |
| `plan` | 读取；auto 可用时再加分类器批准的命令 | 源文件编辑锁到方案批准；只读集外的 shell 按「三分流」 | 动手前先摸清代码库 | 不是禁 shell；bypass 可用的交互终端上阻断会被放松 |
| `auto` | 一切，带后台安全检查 | 分类器审 shell、联网这类动作；「任何模式都不自动批准」的那批照样拦 | 长任务、少被打断 | 把判断交给了分类器；要受支持的模型，组织可以关掉 |
| `dontAsk` | 工作目录内的文件读取、已预批的工具 | 不问——会弹窗的一律拒（某些配置下你装的 mod 仍能批准其中一部分）；`AskUserQuestion` 等即使 allow 了也拒 | 锁死的 CI 与脚本 | 没预批的能力悄悄变成「做不到」；云会话忽略设置文件里的 `dontAsk` |
| `bypassPermissions` | 一切 | 只剩「任何模式都不自动批准」的那一小撮 | 仅限隔离的容器与 VM | 连 `.git`、`.claude` 这类受保护路径的写入也不问；allow 规则在此模式无效 |

每种模式对**受保护路径**的写入各有一条规则；模式只是基线，上面再叠 `allow` / `ask` / `deny` 规则（见本节末「规则叠在模式之上」）。

### 任何模式都不自动批准的动作

官方点名，`bypassPermissions` 也不例外（其中危险 `rm` 的提示可以在 bypass 模式下关掉）：

- 命中显式 `ask` 规则的工具。
- 组织设为 `ask` 的 connector 工具（该设置能到达 CC 的会话里）。
- 必须由人交互的工具：内置 `AskUserQuestion`，以及标了 `requiresUserInteraction` 的 MCP 工具。
- 被识别出的 `rm` / `rmdir` **关键路径删除**——allow 规则和 `PreToolUse` hook 的 `"allow"` 都批不了；以及被标 `Dangerous rm operation not ruled out` 的 Bash 命令。
- 跨会话消息的安全护栏。
- 开了 `permissions.blockReadsOutsideWorkingDirectories`（v2.1.257+）：读工作目录之外——auto 和 bypass 下，可识别的读文件 Bash 命令照样弹窗，需要批准的「沙箱外重试」也一样。shell 解析器追不到的命令（多次切目录、跑子 shell）即使没点名外部路径也照样弹；命令跑在沙箱里、且沙箱强制该拦截时不适用。
- 开了 `permissions.blockWritesOutsideWorkingDirectories`（v2.1.314+）：写工作目录之外——CC 拒绝那里的 `Write`、`Edit`、`NotebookEdit`（它自己的部分文件除外）。这个键不管 shell 命令、MCP 工具和 hook 跑的程序，要限制 shell 写哪儿用沙箱（见 [15-沙箱](./15-沙箱.md)）。
- 被标 `could not fully check your permission rules` 的 PowerShell 命令：信得过就批；被拒了让 Claude 换个写法。

### 起始模式怎么定

终端里新起会话，取第一条命中的：

| 顺序 | 来源 | 备注 |
|---|---|---|
| 1 | `--permission-mode` flag，或 `--dangerously-skip-permissions` | |
| 2 | settings 文件里的 `permissions.defaultMode` | 在 `.claude/settings.json` 或 `.claude/settings.local.json` 里写 `"auto"` 不生效，CC 改用内置默认（而不是 `~/.claude/settings.json` 里的 `defaultMode`）；写 `"bypassPermissions"` 也不生效，会话以 Manual 起步。其它值在任何 settings 文件里都生效 |
| 3 | 内置默认 | 见下表 |

内置默认要 v2.1.228+（macOS、Linux、WSL）或 v2.1.233+（原生 Windows）才成立，更早的版本内置默认是 Manual：

| 会话形态 | 内置起始模式 |
|---|---|
| 任意 settings 文件把 `disableAutoMode` 设为 `"disable"` | `default` |
| `claude -p` 或 Agent SDK | `default` |
| 组织应用了 HIPAA 配置且会话适用 | v2.1.285 ~ v2.1.325 为 `default`；v2.1.326+ 默认 `auto`；其它版本看下一行 |
| 终端或 VS Code 扩展 | v2.1.283+ 为 `auto`；更早版本：Pro、Max、Ultra、Team 计划且能拉取 feature flag 的会话为 `auto`，否则 `default` |

三条补充：

- 选中的是 `auto` 但 auto 不可用（settings 关了、模型不支持、或 Anthropic 服务端临时关了），会话以 Manual 起步。
- `~/.claude/settings.json` 设了 `auto` 以外的 `defaultMode`、且没有别的 settings 文件再设，会话就一直以那个模式起步。
- 多个 settings 文件都设 `permissions.defaultMode` 时按优先级取：托管 > 命令行 > 项目本地 > 项目共享 > 用户。项目或托管的值压过 `~/.claude/settings.json`。

按范围设置起始模式：

| 想设定的范围 | 做法 |
|---|---|
| 单次会话 | flag：`claude --permission-mode plan` |
| 本机所有终端会话 | `~/.claude/settings.json` 的 `permissions.defaultMode` |
| 某项目的所有终端会话 | 项目 `.claude/settings.json` 的 `permissions.defaultMode`——终端会话除 `auto`、`bypassPermissions` 外都认；VS Code 扩展起的会话不读项目设置 |
| 组织内所有终端会话 | 托管设置里的 `permissions.defaultMode`——大家仍可切到 auto；要彻底移除 auto，改设 `permissions.disableAutoMode` 为 `"disable"` |

想让某个仓库的终端会话都从 plan 起步，把这段存进项目 `.claude/settings.json`；想本机所有终端会话都这样，存进 `~/.claude/settings.json`：

```json
{
  "permissions": {
    "defaultMode": "plan"
  }
}
```

只想试一次，用 flag，别动文件：

```bash
claude --permission-mode plan
```

### 各端怎么切换

| 端 | 会话中切换 | 新会话的起始模式 |
|---|---|---|
| CLI | `Shift+Tab` 循环；启动时用 flag | flag → `permissions.defaultMode` → 内置默认 |
| VS Code | 点输入框底部的模式指示器（Manual / Edit automatically / Plan / Auto / Bypass permissions） | 依次看：`claudeCode.initialPermissionMode`（接受 `default`、`manual`、`acceptEdits`、`plan`、`bypassPermissions`，**不接受 `auto`**）→ 你上次在指示器里选的 Manual / Edit automatically / Auto（选 Plan 或 Bypass 只管当前对话）→ 托管设置或 `~/.claude/settings.json` 的 `permissions.defaultMode` → 内置默认。**从不读项目**的 `.claude/settings.json` 和 `.claude/settings.local.json` |
| JetBrains | 插件在 IDE 终端里跑 CC，同 CLI | 同 CLI |
| Desktop | Code 标签页输入框下方一行的模式选择器；Auto 在可用时出现，Bypass 要在设置里开 **Allow bypass permissions mode**（Pro、Max、Ultra；Team、Enterprise 由组织策略管） | 读与 CLI 相同的 settings 文件；你在选择器里选的模式按文件夹记住，压过项目 `.claude/` 里的 `defaultMode`（选 Plan 只管本会话） |
| Web / 移动端 | claude.ai/code 用输入框下方的模式下拉；移动端点输入框的 **+** 再点 **Permission** | 云会话：Accept edits、Plan、Auto，没有 Bypass；Remote Control 会话（你自己起的）：Manual、Accept edits、Plan、Auto，App 里选不了 Bypass |

VS Code 两个坑：Bypass 要先开扩展设置的 **Allow dangerously skip permissions** 开关，否则指示器里没有它，`bypassPermissions` 值会让对话以 Manual 起步；设了 `claudeCode.claudeProcessWrapper` 时第 3、4 条不适用，除非前两条设了模式，否则以 Manual 起步。

Remote Control 起本地会话时也能指定：

```bash
claude remote-control --permission-mode acceptEdits
```

Cowork 不用这套模式，它有自己单独启用的权限模式。

### 常见组合

| 你想要 | 起手 | 需要的隔离 | 备注 |
|---|---|---|---|
| 自己答权限弹窗 | Manual：`claude --permission-mode default` | 无 | 敏感工作、陌生代码 |
| 少弹窗地本地迭代，但不要分类器 | Manual + auto-allow 模式的 Bash 沙箱：`claude --permission-mode default`，再跑 `/sandbox` 选 auto-allow | 内置 Bash 沙箱（macOS、Linux、WSL2） | deny 规则照旧生效；点了名的 ask 规则（如 `Bash(git push *)`）照样弹。要在 settings 文件里开：`sandbox.enabled` 和 `sandbox.autoAllowBashIfSandboxed` 都设 `true` |
| 动手前先探索 | `claude --permission-mode plan` | 无 | 编辑锁到你批准方案 |
| auto 模式下放手干 | `claude --permission-mode auto`（v2.1.283+ 的内置起始模式） | 无；沙箱或容器属于纵深防御 | 要受支持的模型，组织可关 |
| CI 里按精确白名单跑 | `claude -p "run the test suite" --permission-mode dontAsk --allowedTools "Bash(npm test)" "Read"` | CI runner 自带的即可 | 云会话忽略设置文件里的 `dontAsk` |
| 容器里全自动无人值守 | `claude -p "<prompt>" --dangerously-skip-permissions` | 必须有：容器、VM 或沙箱运行时；Linux、macOS 上以非 root 用户跑 | 云会话忽略设置文件里的这个模式；`-p` 里那几个仍会弹窗的调用改为直接拒 |

权限模式管「动作跑之前问不问」，Bash 沙箱和外围隔离管「动作跑起来后够得着什么」。沙箱与 auto 模式各自独立、可以叠加（见 [15-沙箱](./15-沙箱.md)）。

### 规则叠在模式之上

- 规则按 **deny → ask → allow** 的顺序求值，第一个命中定胜负，规则写得多具体都不改变这个顺序——`Bash(aws *)` 的 deny 会盖住 `Bash(aws s3 ls)` 的 allow，allow 挖不出例外；ask 和 allow 之间同理。
- **deny 在每种模式（含 `bypassPermissions`）下都拦**；**allow 在 `bypassPermissions` 下无效**；`EndConversation` 只要 Claude 还有别的工具可调，deny / ask 都管不到它。
- 裸工具名的 deny（如 `Bash`）把工具从 Claude 的上下文里整个拿掉——Claude 根本看不见它；带限定的 deny（如 `Bash(rm *)`）留着工具、拦下匹配的调用。
- 规则由 CC 执行，不由模型执行：prompt 或 CLAUDE.md 里写的「不许 push」只影响 Claude 想做什么，改不了规则。
- 禁用 bypass 或 auto：任意 settings 文件里把 `permissions.disableBypassPermissionsMode` 或 `permissions.disableAutoMode` 设为 `"disable"`（放托管设置里最管用，没人能覆盖）。
- 无人值守的另一种做法：`permissions.denyInsteadOfPrompting` 设 `true`（用户或托管设置）——该弹窗的调用直接拒，会话不停下。`dontAsk` 是独立的权限模式，这个键和你当前所在的模式配合用。

### 开关与参数速查

| 名称 | 类型 / 取值 | 默认 | 何时用 |
|---|---|---|---|
| `--permission-mode` | flag；`default`（别名 `manual`）、`acceptEdits`、`plan`、`auto`、`dontAsk`、`bypassPermissions` | 不传就看 `permissions.defaultMode`，再往后是内置默认 | 单次会话指定起始模式；`dontAsk` 只能这样给 |
| `--dangerously-skip-permissions` | flag | — | 以 bypass 起步；只在容器 / VM / 沙箱运行时里用 |
| `--allow-dangerously-skip-permissions` | flag | — | 只把 bypass 加进 `Shift+Tab` 循环，不激活 |
| `--allowedTools` | flag；如 `"Bash(npm test)" "Read"` | — | 给 `-p` / SDK 预批工具 |
| `--permission-prompt-tool` | flag | — | `-p` / SDK 里由宿主批准调用 |
| `--settings` | flag；内联 JSON 或文件路径 | — | 单次会话改设置：排在项目 / 用户设置之上、托管设置之下 |
| `permissions.defaultMode` | settings 键；取值同 `--permission-mode` | — | 某个范围的起始模式；项目级两个文件里 `auto`、`bypassPermissions` 不生效 |
| `permissions.disableAutoMode` | `"disable"` | — | 彻底移除 auto，谁也选不了 |
| `permissions.disableBypassPermissionsMode` | `"disable"` | — | 禁用 bypass；放托管设置里没人能覆盖 |
| `permissions.denyInsteadOfPrompting` | `true` | — | 无人值守：该弹窗的调用直接拒，配合当前模式用 |
| `claudeCode.initialPermissionMode` | VS Code 用户设置；`default`、`manual`、`acceptEdits`、`plan`、`bypassPermissions`（不接受 `auto`） | — | 钉住 VS Code 新对话的起始模式 |
| `plansDirectory` | settings 键；项目内相对路径 | `~/.claude/plans` | 把方案文件收进项目 |
| `showClearContextOnPlanAccept` | settings 开关 | 未述，以官方为准 | 批准方案时顺带清掉规划期上下文 |
| `useAutoModeDuringPlan` | settings 开关 | 开 | plan 模式下让规划命令交后台分类器审 |

## 完整操作序列：一次大重构的 research → plan → execute

存量项目把单点登录从 session 迁到 JWT。transcript 风格走一遍（`>` 是你输入，其余是 CC 行为）：

```text
$ claude --permission-mode plan        # ① 直接以 plan 模式启动

⏸ plan mode on  ·  sonnet

> 摸清现在的 session 鉴权链路：入口在哪、中间件怎么校验、
  哪些地方依赖 session 共享。只调研，不改代码。

  [CC 行为] 并行调 Read/Grep/Glob：找鉴权中间件、session 存储
  封装、登录路由；跑只读命令 git log --oneline -- auth/ 看演化史；
  跑 npm test -- --grep auth 确认现有测试形态（只读集外，
  auto 分类器过审后放行）。
  产出一份「现状调研」小结——三个入口、一处共享 session 的
  WebSocket 网关、两处隐式依赖。

> 基于调研出迁移方案：JWT 无状态化 + WebSocket 网关专门处理。
  给出改动清单、风险点和验证步骤。

  [CC 行为] 继续只读探索补充细节（网关握手协议、token 刷新点），
  然后调 ExitPlanMode 提交方案（plan 字段全文）：
    1. auth/middleware.ts  改为 JWT 校验（新增依赖 jsonwebtoken）
    2. gateway/ws.ts       握手改 Bearer token，保留 session 回退开关
    3. routes/login.ts     签发 access+refresh 双 token
    4. 风险：移动端旧版本仍发 cookie——网关回退开关保留 2 个版本
    5. 验证：auth 全组测试 + 手工过一遍 WebSocket 重连

  ╭─方案批准框──────────────────────────╮
  │ 1. Yes, and use auto mode            │
  │ 2. Yes, manually approve edits       │
  │ 3. No, keep planning                 │
  ╰──────────────────────────────────────╯

  [你按 Ctrl+G] 编辑器里打开方案，把第 4 条的「保留 2 个版本」
  改成「保留 3 个版本」，保存关闭。

> （批准框选 2）Yes, manually approve edits

  [CC 行为] 退出 plan 模式进 Manual 执行：方案文件已在
  ~/.claude/plans 落盘；逐文件 Edit，每步弹权限框你过目；
  npm install jsonwebtoken 需要你批。

> （执行中途上下文吃紧时 CC 提示，或你主动）

/compact focus on the JWT migration plan and completed edits

  [CC 行为] 历史压缩成摘要；**方案从磁盘重新注入**，最近改过的
  gateway/ws.ts、auth/middleware.ts 自动重读，执行不迷路。

> （全部改完）跑全量测试，过了就按方案第 5 条手工验证 WebSocket 重连。

  [CC 行为] npm test 全绿；你手工验证通过，任务收口。
```

这套序列里 plan 模式的三重价值全用上了：**执行前**方案经过你 `Ctrl+G` 亲笔修订；**执行中**压缩后方案自动回魂；**执行后** plans 目录留下这次迁移的决策档案。

## 踩坑 / 注意

| 症状 | 原因 | 解法 |
|---|---|---|
| 项目 `.claude/settings.json` 写了 `"defaultMode": "plan"`，VS Code 里新对话却不从 plan 起步 | VS Code 扩展从不读项目设置里的起始权限模式 | VS Code 用户设置里设 `claudeCode.initialPermissionMode: plan` |
| 项目设置里写了 `"defaultMode": "auto"` 或 `"bypassPermissions"`，会话却以 Manual 起步 | 这两个值在 `.claude/settings.json` 和 `.claude/settings.local.json` 里不生效 | `bypassPermissions` 放用户设置、`--settings` 或托管设置，或用 flag；`auto` 在 v2.1.283+ 本来就是终端 / VS Code 的内置默认 |
| 按 `Shift+Tab` 怎么也切不到 `dontAsk` | `dontAsk` 从不出现在循环里 | `claude --permission-mode dontAsk` |
| 按 `Shift+Tab` 找不到 bypass | bypass 要先用对应 flag 启动，或在用户 / `--settings` / 托管设置里启用才进循环 | `--allow-dangerously-skip-permissions` 只加进循环不激活；VS Code 还要开 **Allow dangerously skip permissions** |
| 批准框开着，本想切模式却直接批准了方案 | 批准框打开时 `Shift+Tab` 等于批准 | 先 `Esc` 关掉批准框再切 |
| 方案批准了，CC 没按你想要的方案干 | 批准框里的方案就是最终稿 | 批准前按 `Ctrl+G` 在编辑器里改完保存再批 |
| `/plan` 只管了一条 prompt 就回到原模式 | `/plan` 前缀只对当前这条 prompt 生效 | 全程规划用 `Shift+Tab` 切到 plan，或 `claude --permission-mode plan` |
| 执行到一半 `/compact`，担心方案丢了 | — | 不会丢：plan 模式写的方案压缩后从磁盘重新注入 |
| 规划期想跑的测试命令被拦 | 它不在内置只读集里，auto 又不可用（或关了 `useAutoModeDuringPlan`） | 批这一次，或给它加 allow 规则 |
| `claude -p` 里工具调用被拒、任务没跑完 | v2.1.302+ 未指定模式的 `-p` / SDK 以 Manual 起步，要批准的调用直接拒 | 加 allow 规则，或 `--permission-mode auto` |
| 切进切出 plan 后第一轮明显变慢变贵 | 用的是 `opusplan`：每次切换 plan 都是一次模型切换、缓存重建 | 小任务别用 `opusplan`；大任务把切换点当成一次性的成本 |
| 改了 settings 没生效 | settings 是严格 JSON，`//` 注释、尾逗号都是语法错误；或别的文件设了同一个键 | 看启动时的 Settings Error / Warning，`/status` 看 `Setting sources`，`claude doctor` 看被拒条目；取值按托管 > 命令行 > 项目本地 > 项目共享 > 用户 |

> **最佳实践**：任务越大越要先 plan；尤其涉及多文件、跨模块的改动，先 plan 后 execute 是防返工的标准动作。人不在电脑前时让 CC 在 plan 模式深挖，回来直接审方案，是最省心的一套组合拳。规划期上下文太脏，开 `showClearContextOnPlanAccept` 批准即清。
>
> 其他模式见 [`12-命令速查表.md` 第 2 节](./12-命令速查表.md#2-对话与模式)；方案的压缩重注入机制见 [`19-上下文与成本.md`](./19-上下文与成本.md)。

## 参考来源

- [Choose a permission mode](https://code.claude.com/docs/en/permission-modes)（2026-11-23）
- [Configure permissions](https://code.claude.com/docs/en/permissions)（2026-11-23）
- [Settings files and precedence](https://code.claude.com/docs/en/settings)（2026-11-23）
- [How Claude Code uses prompt caching](https://code.claude.com/docs/en/prompt-caching)（2026-11-23）
- [All settings](https://code.claude.com/docs/en/settings-reference)、[Model configuration](https://code.claude.com/docs/en/model-config)、[Tools reference](https://code.claude.com/docs/en/tools-reference)（2026-11-17 核实，本轮未重拉）

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
