# Plan mode（计划模式）

> CC 的「只读规划」权限模式——只能读、只能摸、不能改，先想清楚再动手。存量项目里防「AI 一顿操作猛如虎」的关键护栏。本篇讲全：进出的门、方案去哪了、规划期 shell 怎么管、`opusplan` 双模型、CI 里怎么用，以及一个大重构的完整操作序列。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 上下文与压缩机制见 [19-上下文与成本](./19-上下文与成本.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md)
>
> 对照 [code.claude.com/docs/en/permission-modes](https://code.claude.com/docs/en/permission-modes)（plan mode 在 permission modes 页里；另核 settings-reference / model-config / prompt-caching / tools-reference 相关节）核实，核实日期 **2026-11-17**，CC 版本以官方为准。

**① 一句话**：Plan mode 是 CC 的一种「只读规划」权限模式——在这个模式下，CC 读文件、跑只读命令去摸清项目，然后**写一份改动方案给你看，但一个字节的源文件都不改**。你点头批准，它才开始动手。

**② 为什么需要**：让 AI 一上来就改大改动，容易跑偏（改错文件、改错方向）。Plan mode 强制「先出方案、后执行」——你和 CC 先把「改哪里、为什么、风险是啥」聊清楚，确认后再切回执行模式落地。**这是存量项目里防「AI 一顿操作猛如虎，结果全错」的关键护栏。** 它还能让你放心走开——让 CC 在后台深挖代码，回来直接审方案。

**③ 第一次怎么用**：三种进法，选顺手的那种：

1. **`Shift+Tab` 循环切换**到 plan（状态栏显示 `⏸ plan mode on`）。循环顺序：auto → default → acceptEdits → plan →（可选模式）→ 回到 auto。
2. **`/plan` 前缀**：直接在提示里带任务进，如 `/plan fix the auth bug`——只对当前这条 prompt 生效，不会赖着不走。
3. **启动时指定**：`claude --permission-mode plan`。

模式循环示意：

```
auto（v2.1.283+ 交互终端/VS Code 起始模式，分类器审动作）
  ↓ Shift+Tab
default（状态栏标 Manual，每步手动批）
  ↓ Shift+Tab
acceptEdits（自动批文件编辑）
  ↓ Shift+Tab
plan（只读规划，⏸ plan mode on）
  ↓ Shift+Tab
（其他启用的可选模式：bypassPermissions / dontAsk）
```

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

## 方案的产物与持久化：写在哪、怎么活过压缩

**方案是落盘的文件，不是飘在对话里的一段话**：

| 问题 | 答案 |
|---|---|
| 存哪 | 默认 `~/.claude/plans`；可用 `plansDirectory` 设置改到项目内相对路径（如 `"plansDirectory": "./plans"`——路径出项目根、或含反斜杠时会回落到默认位置） |
| 压缩后还在吗 | **在**——`/compact` 或自动压缩后，CC **从磁盘重新注入** plan 模式写的方案（官方压缩保留表的明确条目） |
| 什么时候写 | Claude 在 plan 模式下形成方案的过程中写文件；批准与否不影响它已落盘 |

这张底牌决定了两个玩法：**长任务可以「规划 → 干活 → 中途压缩」而不丢方案**（方案会回来）；**你可以直接翻 `~/.claude/plans` 目录归档团队的方案文件**，当决策记录用（配合 [19-上下文与成本](./19-上下文与成本.md) 的压缩机制读）。

## plan 模式下 Claude 能用什么

**工具面**：文件类读取照常——`Read`、`Grep`、`Glob`、`WebFetch`、`LSP` 查符号等只读工具都在；`Edit` / `Write` 对源文件的修改被锁到方案批准之后。规划指令（plan 模式的系统提示）以**对话消息**形式追加，不改动 system prompt——所以进出 plan 模式本身**不破坏 prompt 缓存前缀**（`opusplan` 例外，见下节）。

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

## opusplan：规划用 Opus、执行用 Sonnet

`/model` 里有个特殊档位 **`opusplan`**：**plan 阶段解析为 Opus，批准后执行切 Sonnet**——用贵模型想清楚，用快模型干活。三个必须知道的机制细节：

| 细节 | 说明 |
|---|---|
| 每次进出 plan 都是一次**模型切换** | 每个模型有独立 prompt 缓存——`opusplan` 下进出 plan 模式各触发一次全量缓存重建（[19-上下文与成本](./19-上下文与成本.md) 失效清单的明确条目） |
| 会话恢复 | 会话保存于 Opus 或 Sonnet 且 `model` 设置为 `opusplan` 时，恢复行为按模型配置规则走（要钉死模型，恢复时传 `--model` 或设 `ANTHROPIC_MODEL`） |
| 组织模型白名单 | 白名单排除目标模型时，plan 升级跳过、规划继续用会话当前模型（自动回退同理） |

> 与 [12-命令速查表](./12-命令速查表.md) 的口径一致：`opusplan` = 「plan 用 opus 档、执行切默认模型」。选择它的隐含成本是两次缓存重建——规划-执行边界清晰的大任务才划算，小改动直接当前模型 plan 就好。

## `-p` / SDK 里的 plan mode

无交互通道同样能规划：`claude --permission-mode plan -p "..."`，SDK 侧对应 plan 权限模式。两个要点：

- **plan 的阻断了在无交互环境继续生效**——`-p`、Agent SDK、VS Code 聊天面板里，plan 模式照常锁编辑（交互终端「bypass 可用则放松」的口子在这些环境不适用，`--allow-dangerously-skip-permissions` 才能事后选 bypass）。
- 实战形态通常是「**先跑 plan 会话拿方案、人审完再跑执行会话**」：规划期产物（plans 目录里的方案文件 + `/research` 式的探索输出）天然可留档复审，比在一条管道里全自动改库稳得多（组合套路见 [10-非交互CI](./10-非交互CI.md)）。

## 权限模式对比（`settings.json` 的 `permissions.defaultMode` 字段）

| 模式 | 行为 | 适用 |
|---|---|---|
| `default`（状态栏标 Manual） | 每步改文件/跑命令都问你 | 默认、最稳 |
| `acceptEdits` | 自动批文件编辑 + 常见文件命令（mkdir/touch/mv/cp） | 信任的小改动批量落地 |
| `plan` | 只读规划，改文件被锁到批准方案 | 大改动前先想清楚 |
| `auto` | 后台分类器审每个动作再放行（v2.1.283+ 交互终端/VS Code 的内置起始模式） | 想少打断、又比 bypass 安全 |
| `dontAsk` | 未在 allow 预批的工具一律自动拒 | 严格白名单环境 |
| `bypassPermissions` | 全自动、不问（仍拦 `rm -rf /` 等根目录操作） | 仅限隔离容器/沙箱 |

> 想在项目里默认进 plan：`.claude/settings.json` 写 `"permissions": { "defaultMode": "plan" }`。注意 **VS Code 扩展发起的会话不读项目设置的起始模式**——在 VS Code 用户设置里设 `claudeCode.initialPermissionMode: plan` 才行。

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

- **plan 模式不是完全禁 shell**：只读探索命令照跑；改状态的命令按上文三分流处理——auto 可用时规划期 shell 交后台分类器审（`useAutoModeDuringPlan` 默认开）。
- **方案不会自动落地**——批准后才切模式开干；`Ctrl+G` 能让你先改方案再走。
- **`/plan` 只对单条 prompt 生效**，想全程规划就 `Shift+Tab` 切到 plan，或启动带 `--permission-mode plan`。
- **批准框开着时 `Shift+Tab` = 批准**，不是退出——想反悔先按 `Esc`。
- **`bypassPermissions` 危险**——除非在 Docker/隔离容器，别在生产机器开；交互终端上 bypass 可用时 plan 模式的阻断会被放松（无交互环境不受影响）。
- **存量项目大改之前先进 Plan mode**：让 CC 读一遍、出方案、你拍板，比让它直接开干安全得多。
- **`opusplan` 的缓存代价**：每次进出 plan 都全量重建缓存——小任务别为「规划用大模型」多付两轮全价。
- **资深玩法：hook 自动批方案**——配 `PermissionRequest` hook 匹配 `ExitPlanMode`（Claude 方案就绪时调的工具）返回 `behavior: allow`，方案一好就自动切模式，省掉每次点确认。

> **最佳实践**：任务越大越要先 plan；尤其涉及多文件、跨模块的改动，先 plan 后 execute 是防返工的标准动作。人不在电脑前时让 CC 在 plan 模式深挖，回来直接审方案，是最省心的一套组合拳。规划期上下文太脏，开 `showClearContextOnPlanAccept` 批准即清。
>
> 其他模式见 [`12-命令速查表.md` 第 2 节](./12-命令速查表.md#2-对话与模式)；方案的压缩重注入机制见 [`19-上下文与成本.md`](./19-上下文与成本.md)。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
