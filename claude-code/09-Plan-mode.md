# Plan mode（计划模式）

> CC 的「只读规划」权限模式——只能读、只能摸、不能改，先想清楚再动手。存量项目里防「AI 一顿操作猛如虎」的关键护栏。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md)
>
> 对照 [code.claude.com/docs/en/permission-modes](https://code.claude.com/docs/en/permission-modes)（plan mode 在 permission modes 页里）核实，核实日期 **2026-08-27**，CC 版本以官方为准。

**① 一句话**：Plan mode 是 CC 的一种「只读规划」权限模式——在这个模式下，CC 读文件、跑只读命令去摸清项目，然后**写一份改动方案给你看，但一个字节的源文件都不改**。你点头批准，它才开始动手。

**② 为什么需要**：让 AI 一上来就改大改动，容易跑偏（改错文件、改错方向）。Plan mode 强制「先出方案、后执行」——你和 CC 先把「改哪里、为什么、风险是啥」聊清楚，确认后再切回执行模式落地。**这是存量项目里防「AI 一顿操作猛如虎，结果全错」的关键护栏。** 它还能让你放心走开——让 CC 在后台深挖代码，回来直接审方案。

**③ 第一次怎么用**：三种进法，选顺手的那种：

1. **`Shift+Tab` 循环切换**到 plan（状态栏显示 `⏸ plan mode on`）。
2. **`/plan` 前缀**：直接在提示里带任务进，如 `/plan fix the auth bug`——只对当前这条 prompt 生效，不会赖着不走。
3. **启动时指定**：`claude --permission-mode plan`。

模式循环示意：

```
default（状态栏标 Manual，每步手动批）
  ↓ Shift+Tab
acceptEdits（自动批文件编辑）
  ↓ Shift+Tab
plan（只读规划）
  ↓ Shift+Tab
（其他启用的可选模式：bypassPermissions → auto）
```

**④ 方案出来后怎么批准**：CC 把计划摆出来问你怎么走，三个选项：

| 选项 | 结果 |
|---|---|
| Yes, and use auto mode | 批准 + 切成 auto 模式继续（auto 不可用时显示 Yes, auto-accept edits） |
| Yes, manually approve edits | 批准 + 之后手动逐步批 |
| No, keep planning | 留在 plan 模式继续改方案 |

- 批准即退出 plan 模式、切到对应权限模式，CC 才开始改文件。
- **`Ctrl+G`**：把方案在默认编辑器里打开，你直接改完再让它走。
- 不想批准，直接再按 `Shift+Tab` 切走即可。

**⑤ 权限模式对比**（`settings.json` 的 `permissions.defaultMode` 字段）：

| 模式 | 行为 | 适用 |
|---|---|---|
| `default`（状态栏标 Manual） | 每步改文件/跑命令都问你 | 默认、最稳 |
| `acceptEdits` | 自动批文件编辑 + 常见文件命令（mkdir/touch/mv/cp） | 信任的小改动批量落地 |
| `plan` | 只读规划，改文件被锁到批准方案 | 大改动前先想清楚 |
| `auto` | 后台分类器审每个动作再放行 | 想少打断、又比 bypass 安全 |
| `dontAsk` | 未在 allow 预批的工具一律自动拒 | 严格白名单环境 |
| `bypassPermissions` | 全自动、不问（仍拦 `rm -rf /` 等根目录操作） | 仅限隔离容器/沙箱 |

> 想在项目里默认进 plan：`.claude/settings.json` 写 `"permissions": { "defaultMode": "plan" }`。

**⑥ 踩坑 / 注意**：

- **plan 模式不是完全禁 shell**：只读探索命令照跑；改状态的命令会被拦或弹窗——auto 模式可用时，规划期的 shell 交后台分类器审（`useAutoModeDuringPlan` 默认开）。
- **方案不会自动落地**——批准后才切模式开干；`Ctrl+G` 能让你先改方案再走。
- **`/plan` 只对单条 prompt 生效**，想全程规划就 `Shift+Tab` 切到 plan，或启动带 `--permission-mode plan`。
- **`bypassPermissions` 危险**——除非在 Docker/隔离容器，别在生产机器开。
- **存量项目大改之前先进 Plan mode**：让 CC 读一遍、出方案、你拍板，比让它直接开干安全得多。
- **资深玩法：hook 自动批方案**——配 `PermissionRequest` hook 匹配 `ExitPlanMode`（Claude 方案就绪时调的工具）返回 `behavior: allow`，方案一好就自动切模式，省掉每次点确认。

> **最佳实践**：任务越大越要先 plan；尤其涉及多文件、跨模块的改动，先 plan 后 execute 是防返工的标准动作。人不在电脑前时让 CC 在 plan 模式深挖，回来直接审方案，是最省心的一套组合拳。
>
> 其他模式见 [`12-命令速查表.md` 第 2 节](./12-命令速查表.md#2-对话与模式) 和官方 [permission-modes 页](https://code.claude.com/docs/en/permission-modes)。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
