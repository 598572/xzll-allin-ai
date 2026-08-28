# AGENTS.md（项目入口，优先于 CLAUDE.md）

> OpenCode 的**项目规则文件**，相当于给 AI 的「项目 README」。同目录下 `AGENTS.md` 优先于 `CLAUDE.md`。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md) | 安装见 [01-安装与配置](./01-安装与配置.md)
>
> 基于 **英文版 [opencode.ai/docs/rules/](https://opencode.ai/docs/rules/)** 全文核对（最近一次 2026-08-27，对应官网 `Last updated: Aug 26, 2026`。注：中文版 `/zh-cn/rules/` 的「初始化」段为简化译文，未含 5 项扫描重点与「代码库答不上来会提问」，以英文版为准），版本以官方为准。

先说你什么时候会需要它：**新项目第一次 `opencode`，AI 问你怎么 build、测试怎么跑、哪些目录别碰——这些答案你不想每次重讲**。AGENTS.md 就是把这些答案写死的地方，之后每个会话自动加载；团队里谁开这个项目，AI 都按同一份规矩来。

**是什么**：OpenCode 的**项目规则文件**，相当于给 AI 的「项目 README」。放项目根目录，告诉 OpenCode 项目结构、编码规范、构建命令、特殊约定。官网 rules 页明确：「This is similar to Cursor's rules」。

**为什么需要**：没有它，OpenCode 每次都得重新猜你的项目长什么样、用什么规范。有了它，团队所有人（和所有 AI 会话）共享同一份上下文。官网建议**把 `AGENTS.md` 提交进 Git**。

**第一次怎么启用**：进项目根，跑 `/init`，OpenCode 扫一遍项目自动生成 `AGENTS.md`，你再用人工编辑精修。已有 `AGENTS.md` 时 `/init` 会**就地改进而非盲替换**。

**`/init` 到底扫什么**（官网 rules 页「Initialize」段，聚焦后续 agent 会话最可能需要的东西）：

| 扫描重点 | 说明 |
|---|---|
| build / lint / test 命令 | 构建代码、跑 lint、跑测试的具体命令 |
| 命令顺序与验证步骤 | 命令之间有依赖时（如先 build 再 test）要写清顺序和验证点 |
| 非显而易见的架构与仓库结构 | 从文件名一眼看不出来的目录约定、模块划分 |
| 项目特有约定、配置陷阱、运维 gotcha | 踩过的坑、特殊配置、容易出错的地方 |
| 已有指令源的引用 | 如 Cursor / Copilot 规则文件，`/init` 会引用而非忽略 |

> **代码库答不上来时会问**：官网原文「may ask a couple of targeted questions when the codebase cannot answer them」——`/init` 不是闷头扫，遇到代码里查不到的信息（如约定、禁忌）会向用户提针对性问题，再据此生成 `AGENTS.md`。

**最小示例**（一个真实可用的 AGENTS.md 骨架）：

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

**查找顺序与优先级**（官网 rules 页，启动时按以下顺序，**每类首个匹配胜出**）：

| 顺序 | 类型 | 路径 |
|---|---|---|
| 1 | 本地文件 | 从当前目录向上遍历找 `AGENTS.md`、`CLAUDE.md` |
| 2 | 全局文件 | `~/.config/opencode/AGENTS.md` |
| 3 | Claude Code 兼容 | `~/.claude/CLAUDE.md`（除非禁用） |

**关键规则**：同目录 `AGENTS.md` 与 `CLAUDE.md` 并存，**只用 `AGENTS.md`**；全局同理。`CLAUDE.md` 是 **Claude Code 兼容回退**（官网 rules 页「Claude Code Compatibility」段）——迁移自 Claude Code 的项目能直接跑，但新项目建议统一用 `AGENTS.md`。

![图：AGENTS.md / CLAUDE.md 三路查找顺序](../assets/oc-agents-lookup.png)

**额外注入指令**（`opencode.json` 的 `instructions` 段，可加载本地或远程 URL，**远程 5 秒超时**）：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "instructions": [
    "CONTRIBUTING.md",
    "docs/guidelines.md",
    ".cursor/rules/*.md",
    "https://raw.githubusercontent.com/my-org/shared-rules/main/style.md"
  ]
}
```

> 这个 `instructions` 字段也能配在全局 `~/.config/opencode/opencode.json` 里——**团队规范放项目、个人通用规范放全局**，两条路都能用。

**Project vs Global 分工**（官网 rules 页「Types」段，两类规则各司其职）：

| 维度 | 项目级 AGENTS.md | 全局 AGENTS.md |
|---|---|---|
| 路径 | 项目根 `AGENTS.md` | `~/.config/opencode/AGENTS.md` |
| 进 Git | ✅ 进 Git、团队共享 | ❌ 不进 Git、不共享 |
| 生效范围 | 仅在该目录及其子目录工作时 | 所有 OpenCode 会话 |
| 适合放 | **项目特有**规则（构建命令、目录约定、禁忌操作） | **个人**规则（语言偏好、写作风格、个人习惯） |
| 官网建议 | 团队共享的项目指令 | 「由于不会提交到 Git 或与团队共享，建议用它指定 LLM 应遵循的个人规则」 |

> 两类**叠加生效**而非二选一：启动时先从当前目录向上找项目级 `AGENTS.md`，再加载全局 `~/.config/opencode/AGENTS.md`（优先级见下方查找顺序表）。

**monorepo 用 glob 批量加载**（`instructions` 支持 glob，按子包各取自己的 `AGENTS.md`）：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "instructions": [
    "docs/development-standards.md",
    "test/testing-guidelines.md",
    "packages/*/AGENTS.md"
  ]
}
```

> `packages/*/AGENTS.md` 让每个 workspace 包都能带上自己那份规则——monorepo 里子包各有技术栈（如 `packages/web/` 前端、`packages/functions/` 后端）时尤其有用。官网也明示 glob 方式比 manual instructions 更好维护。所有 `instructions` 文件最终**与项目根 `AGENTS.md` 合并**（官网原文「All instruction files are combined with your `AGENTS.md` files」）。

**踩坑 / 注意**：

- OpenCode **不会自动解析** `AGENTS.md` 里的文件引用。要懒加载外部规则文件，要么放进 `opencode.json` 的 `instructions`，要么在 `AGENTS.md` 里写指令让 agent 用 Read 工具按需加载（如 `@docs/typescript-guidelines.md`，并注明「按需加载、不要预加载全部」；官网还要求把加载进来的内容当强制要求对待，并递归跟随引用内再引用的文件）。
- 想完全关掉 Claude Code 兼容层：`export OPENCODE_DISABLE_CLAUDE_CODE=1`（只关 prompt 用 `OPENCODE_DISABLE_CLAUDE_CODE_PROMPT=1`，只关 skills 用 `OPENCODE_DISABLE_CLAUDE_CODE_SKILLS=1`）。

**最佳实践**：`AGENTS.md` 写「项目特有的、AI 不可能猜到的」（构建命令、目录约定、禁忌操作），不要塞通用编程常识——后者浪费 context。

**该写 vs 别写（三分法）**：

| 该写 | 别写 |
|---|---|
| build / lint / test 命令（AI 猜不到、干活必用） | 通用编程常识（浪费 context） |
| 文件名看不出的目录约定、模块划分 | 频繁过时的细节（如某行代码在哪） |
| 禁忌操作与坑（「别直接改 my-web/」） | 团队 wiki 能查到、随问随答的内容 |

判断标准一句话：**AI 猜不到、但每次干活都要知道的，才写进去**。

> 完整规则与多位置查找（global / project / 子目录）见 [12-命令速查表](./12-命令速查表.md) 第 4 节。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
