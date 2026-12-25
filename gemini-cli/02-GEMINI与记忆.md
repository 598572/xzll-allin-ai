# GEMINI.md 与记忆：让 Gemini CLI 每次开工都带着对的上下文

> 对照 [geminicli.com/docs](https://geminicli.com/docs) 与官方仓库 google-gemini/gemini-cli 核实，核实日期 **2026-11-24**；版本以官方为准。

Gemini CLI 的「记忆」不是一个文件，是四层机制加三道闸。四层：**上下文文件 `GEMINI.md`**（每次提示都带）、**记忆文件写入**（Agent 直接改 Markdown）、**自动记忆**（后台从历史会话里挖候选，等你审）、**系统提示覆盖**（`GEMINI_SYSTEM_MD`）。三道闸：`@` 导入的深度与路径限制、`.geminiignore`、受信任文件夹。还没装好的先看 [安装与认证](./01-安装与认证.md)。

## 一、全景：谁在什么时候往上下文里放东西

| 层 | 是什么 | 谁写 | 何时进上下文 | 位置 |
|---|---|---|---|---|
| 上下文文件 | 项目指令、人设、编码风格 | 你 | 每次提示都带 | `GEMINI.md`，三级来源 |
| 记忆文件写入 | 持久事实、偏好、项目细节 | Agent 用 `write_file` 或 `replace` 改 | 之后的全部会话自动纳入 | 按内容分流到三处 |
| 自动记忆（实验性） | 从历史会话里挖出的记忆更新与 skill 草稿 | 后台提取 Agent | 不自动进，你审过才算 | 项目本地 inbox |
| 系统提示覆盖 | 整套核心系统指令 | 你 | 启动即生效 | `.gemini/system.md` 或自定义路径 |

四层里只有前两层是默认行为。后两层一个要手动开，一个要手动配。

## 二、GEMINI.md 的发现规则与合并顺序

### 2.1 三级来源

CLI 从多个位置加载上下文文件，把内容全部拼接，随每次提示发给模型。加载顺序固定：

| 级别 | 位置 | 作用范围 |
|---|---|---|
| 1. 全局 | `~/.gemini/GEMINI.md` | 你所有项目的默认指令 |
| 2. 工作区 | 配置的工作区目录及其父目录里的 `GEMINI.md` | 当前在做的项目 |
| 3. 即时（JIT） | 工具访问某个文件或目录时，CLI 自动扫描该目录及其祖先目录里的 `GEMINI.md`，向上到一个 trusted root 为止 | 只在用到某个组件时才带上的细化指令 |

第三级是关键设计：子目录的 `GEMINI.md` 不是启动就加载，工具碰到那个目录才被发现。于是「只跟某个组件有关的规则」不必一开始就占上下文。

### 2.2 一棵目录树看清

```
~/.gemini/GEMINI.md                 ← 第 1 级：全局
~/code/safe-projects/
└── my-project/                     ← 工作区
    ├── GEMINI.md                   ← 第 2 级：项目根
    └── packages/
        └── api/
            └── GEMINI.md           ← 第 3 级：工具访问到 packages/api 时才扫描
```

`~/code/safe-projects/` 里如果也有 `GEMINI.md`，属于第 2 级（工作区的父目录）。

### 2.3 合并顺序

- **顺序**：全局 → 工作区 → 即时。官方给的说法是「按此顺序拼接」。
- **冲突怎么办**：官方没有规定「后加载的覆盖先加载的」。所以别用子目录文件去推翻根目录的同一条规则，让每一层只写自己这一层独有的内容。
- **看得见**：CLI 底栏显示已加载的上下文文件数量。数量不对，先怀疑加载没发生。

### 2.4 两个命令

| 命令 | 作用 | 什么时候用 |
|---|---|---|
| `/memory show` | 显示当前层级记忆拼接后的完整内容 | 想确认「模型到底收到了什么」 |
| `/memory reload` | 强制重新扫描并重载所有位置的 `GEMINI.md` | 改了文件、加载的数量不对时 |

`/memory show` 看到的是原文。调试记忆问题从它开始，别猜。

### 2.5 改文件名：`context.fileName`

`GEMINI.md` 只是默认名。在 `settings.json` 里用 `context.fileName` 指定别的名字，或一组名字：

```json
{
  "context": {
    "fileName": ["AGENTS.md", "CONTEXT.md", "GEMINI.md"]
  }
}
```

官方示例把三个名字都列上了。覆盖之后默认名是否还保留，官方没有说明——要保留 `GEMINI.md`，就把它写进列表。

## 三、上限与截断

| 约束 | 规则 | 超了的表现 |
|---|---|---|
| 导入深度 | 默认最多 5 层，可配置 | 官方只说这是为了防止无限递归，没写超限细节。别把关键指令埋到第 5 层以外 |
| 导入路径 | 只允许从指定目录导入（`validateImportPath`） | 报权限或路径类错误 |
| 循环导入 | 自动检测并阻止 | 被检测到的那条导入不再展开 |
| 文件缺失 | 优雅失败 | 输出里留一条错误注释 |
| 单文件或总体积 | 官方未给数字 | 以官方为准 |

体积没有官方数字，但有一条确定的机制：**拼接后的全部内容随每一次提示发送**。`GEMINI.md` 每多一行，每一轮都付它的 token。两条经验法则：

- 用第三级的即时发现把组件细则下沉到子目录，根文件只留全局都要遵守的。
- 同一条事实只写一层。官方对记忆格式的要求也是这句：保持简洁，不要跨层重复。

## 四、怎么写

### 4.1 一条记忆该落到哪

Agent 持久化记忆时按内容分流，手写时照这张表放：

| 内容 | 落到哪 | 谁能看到 |
|---|---|---|
| 团队共享的项目指令 | 仓库里的 `GEMINI.md` | 所有拿到仓库的人 |
| 项目的私有笔记 | 该项目的私有记忆目录 | 你自己 |
| 跨项目的个人偏好 | 全局 `~/.gemini/GEMINI.md` | 你自己的全部项目 |

典型用途三类：持久化用户偏好（比如「我偏好函数式编程」）、保存项目级的架构决策、记录常用的别名或系统配置。个人偏好别写进项目 `GEMINI.md`，它会随仓库扩散给所有人。

### 4.2 示例

官方给的项目根 `GEMINI.md` 示例（TypeScript 项目）：

```markdown
# Project: My TypeScript Library

## General Instructions

- When you generate new TypeScript code, follow the existing coding style.
- Ensure all new functions and classes have JSDoc comments.
- Prefer functional programming paradigms where appropriate.

## Coding Style

- Use 2 spaces for indentation.
- Prefix interface names with `I` (for example, `IUserService`).
- Always use strict equality (`===` and `!==`).
```

它只有两类内容：通用指令和编码风格。都是「每次生成代码都要遵守」的规则，放项目根是对的。

### 4.3 三条写法规则

- **写指令，不写背景故事。** 上下文文件的用途是项目指令、人设、编码风格。
- **可执行的才写。** 「用 2 空格缩进」能执行，「注意代码质量」不能。
- **规则变了就改文件。** Agent 也能用 `write_file` 或 `replace` 改这些 Markdown 文件，改完的文件在之后的全部会话里自动纳入。

## 五、`@file` 导入与 Memory Import Processor

### 5.1 语法

大的 `GEMINI.md` 可以拆。用 `@` 加路径引入其它文件，相对路径和绝对路径都支持。

| 写法 | 含义 |
|---|---|
| `@./file.md` | 同目录 |
| `@../file.md` | 父目录 |
| `@./components/file.md` | 子目录 |
| `@/absolute/path/to/file.md` | 绝对路径 |

被导入的文件自己还能导入，一行里写多个也行，比如 `@./header.md @./content.md @./footer.md`。优先用相对路径，可移植。

### 5.2 两种 `@`，别混

| 出现位置 | 含义 | 受什么限制 |
|---|---|---|
| `GEMINI.md` 正文里 | 导入指令，由 Memory Import Processor 展开 | 目录白名单、最大深度 5、循环检测 |
| 输入框里的 `@` 命令 | 引用文件给模型 | `.geminiignore` 里的路径会被自动排除 |

### 5.3 四道机制

1. **循环导入检测。** `file-a.md` 导入 `file-b.md`，`file-b.md` 又导入 `file-a.md`，后者会被检测并阻止。
2. **文件访问安全。** `validateImportPath` 保证只能从指定目录导入，挡住范围外的敏感文件。
3. **最大导入深度。** 默认 5 层，防止无限递归。
4. **代码区域不展开。** 处理器用 `marked` 识别代码块和行内代码，这两类区域里的 `@` 不算导入。想在文档里举例写一个 `@./x.md`，放进代码块或行内代码就不会被展开。

导入是树，不是链。算一笔账：每个文件导入 3 个文件，5 层下去就是 1 + 3 + 9 + 27 + 81 + 243 = 364 个文件。所以官方建议导入保持浅。

### 5.4 导入树

处理器返回一棵导入树，记录哪个文件导入了哪些文件，并保持导入顺序：

```
Memory Files
 L project: GEMINI.md
            L a.md
              L b.md
                L c.md
              L d.md
                L e.md
                  L f.md
            L included.md
```

它的用途是调试：哪个文件被读了、谁导入了谁，一目了然。官方也说明，这棵树主要给人看，对模型消费的意义有限。

### 5.5 API 参考

| 接口 | 参数 | 返回 |
|---|---|---|
| `processImports(content, basePath, debugMode?, importState?)` | `content` 内容；`basePath` 当前文件所在目录；`debugMode` 是否开调试日志，默认 `false`；`importState` 循环导入检测的状态 | `Promise<ProcessImportsResult>`，含处理后的 `content` 和 `importTree`（`MemoryFile` 树，节点有 `path` 和按导入顺序排列的 `imports`） |
| `validateImportPath(importPath, basePath, allowedDirectories)` | 待校验的导入路径、解析相对路径的基准目录、允许的目录数组 | `boolean` |
| `findProjectRoot(startDir)` | 起始目录 | `Promise<string>`：向上找到 `.git` 的目录；找不到就返回起始目录 |

`findProjectRoot` 值得记一下：项目根是靠 `.git` 认的。没有 `.git` 的目录里，项目根就是你启动 CLI 的那个目录。

### 5.6 从其它 Agent 的记忆接过来

先纠正一个常见误会：**Memory Import Processor（memport）是 `@` 导入的处理器，不是「一键迁移」命令。** 官方资料里没有给出从别的 Agent 一键导入记忆的命令。要复用别的 Agent 留下的指令文件，有两条有依据的路：

1. **改文件名列表。** 仓库里已经有 `AGENTS.md`，把它写进 `context.fileName`（见 2.5）。
2. **用 `@` 引入。** 在 `GEMINI.md` 里加一行 `@./AGENTS.md`，走 5.3 的安全机制。

和 Claude Code 的差异，官方 memport 文档自己做了对比：Claude Code 的 `/memory` 产出一份扁平的线性文档，所有被包含的文件拼接在一起，文件边界用注释和路径名标出，不显式呈现导入层级；但模型拿到了全部文件内容和路径，需要时足以重建层级。

## 六、系统提示的组成

系统提示这一侧由三块组成：内置核心指令、按配置动态生成的清单、再加上每次提示都带的 `GEMINI.md` 层级上下文。

### 6.1 `GEMINI_SYSTEM_MD`：整体替换内置提示

核心系统指令可以用你自己的 Markdown 文件完全替换，由环境变量 `GEMINI_SYSTEM_MD` 控制。

| 取值 | 行为 |
|---|---|
| `true` 或 `1` | 读 `./.gemini/system.md`，相对当前项目目录 |
| 绝对路径 | 读该文件 |
| 相对路径 | 从当前工作目录解析 |
| `~/...` | 支持 tilde 展开，例如 `~/my-system.md` |
| `false`、`0` 或未设置 | 用内置提示 |

**这是整体替换，不是合并。** 用了自定义文件，内置的核心指令一条都不生效，除非你自己写进去。生效时界面显示 `|⌐■_■|` 标记。

```bash
GEMINI_SYSTEM_MD=1 gemini                        # 一次性：用项目默认路径
GEMINI_SYSTEM_MD=~/prompts/system.md gemini      # 自定义路径
```

持久化：把 `GEMINI_SYSTEM_MD=1` 写进 `.gemini/.env`，并在项目里建 `.gemini/system.md`。

### 6.2 先导出默认提示

覆盖之前先把内置提示导出来看。官方把它标为推荐做法，目的是让你审过其中的安全和工作流规则再动手。

```bash
GEMINI_WRITE_SYSTEM_MD=1 gemini                              # 写到项目默认路径
GEMINI_WRITE_SYSTEM_MD=~/prompts/DEFAULT_SYSTEM.md gemini    # 写到自定义路径
```

### 6.3 变量替换：把内置内容动态带回来

| 变量 | 注入内容 |
|---|---|
| `${AgentSkills}` | 全部可用 Agent skills 的完整段落，含标题 |
| `${SubAgents}` | 可用子代理的完整段落，含标题 |
| `${AvailableTools}` | 当前启用的全部工具名，列表形式 |
| `${工具名}_ToolName`，如 `${write_file_ToolName}`、`${run_shell_command_ToolName}` | 该工具的实际名称；对所有可用工具动态生成 |

```markdown
# Custom System Prompt

You are a helpful assistant. ${AgentSkills}
${SubAgents}

## Tooling

The following tools are available to you: ${AvailableTools}

You can use ${write_file_ToolName} to save logs.
```

### 6.4 system.md 与 GEMINI.md 的分工

官方的比喻很准：system.md 是固件，GEMINI.md 是策略。

| | system.md（固件） | GEMINI.md（策略） |
|---|---|---|
| 内容 | 不可协商的操作规则：安全、工具使用协议、审批、让 CLI 可靠运转的机制 | 人设、目标、方法论、项目与领域上下文 |
| 变化 | 跨任务、跨项目稳定，必要时按项目定制 | 随任务演进 |
| 原则 | 最小但完整，安全和工具运转不能缺 | 只放高层指引和项目细节，安全执行交给 system.md |

## 七、自动记忆（Auto Memory，实验性）

### 7.1 是什么，适合谁

每个会话都会在本地录成转录。Auto Memory 在后台扫这些转录，找跨会话反复出现的持久事实、偏好、工作流约束、流程模式，起草成两类候选：记忆更新（unified diff 的 `.patch`）和可复用流程（`SKILL.md`）。候选放进项目本地的 inbox，你逐条审过才算数。

它补的是手写的短板，适合四种情况：团队工作流，你发现自己带着 Agent 走过不止一遍；持久的项目上下文，比如反复用的验证命令、本地约束；踩过的坑，固化下来让以后的会话绕开；不想手写每个 `SKILL.md`，用一个 skills 库起步。

### 7.2 开启

默认关。在 `~/.gemini/settings.json` 里加开关；只想在某个项目开，就改该项目的 `.gemini/settings.json`。

```json
{
  "experimental": {
    "autoMemory": true
  }
}
```

改完必须重启，提取服务在会话启动时起来。

### 7.3 触发条件

| 条件 | 规则 |
|---|---|
| 开关 | `experimental.autoMemory` 为 `true`，且已重启 |
| 前置 | 已安装并认证；至少有一个空闲的项目会话，含 10 条以上用户消息 |
| 会话来源 | `~/.gemini/tmp/<project>/chats/` 下的近期会话 |
| 会话门槛 | 空闲至少 3 小时，且至少 10 条用户消息 |
| 被忽略的 | 活跃会话、琐碎会话、子代理会话 |
| 并发 | 项目记忆目录里的 lock 文件协调多个 CLI 实例，同一时间最多跑一个提取 |
| 节流 | state 文件记录已处理的会话版本；短时间内连续启动不会反复扫历史 |

注意「空闲 3 小时」：当前会话永远不会被提取，刚关掉的会话也不行。

### 7.4 六步流程

| 步骤 | 做什么 | 要点 |
|---|---|---|
| 1. 资格扫描 | 索引近期会话，按门槛筛选 | |
| 2. 拿锁 | 多实例之间只让一个跑提取 | lock 文件在项目记忆目录 |
| 3. 候选提取 | 后台提取 Agent 读会话索引，挑出像有持久记忆或重复流程的会话来读，起草候选 | 证据不强就默认不产出，很多次运行不产生任何 inbox 项 |
| 4. 安全边界 | 候选只写进审阅 inbox | 不能直接改活动的记忆文件、设置、凭证和项目的 `GEMINI.md` |
| 5. 补丁校验 | skill 更新补丁先解析并试运行；记忆补丁先解析、做目标白名单校验 | 记忆补丁只有你从 inbox 批准后才原子地应用 |
| 6. 通知 | 有新候选时给一条内联消息 | 告诉你有几项在等 |

整个过程在后台跑：不阻塞界面，不占你的交互轮次，不弹工具确认。

### 7.5 保存位置与相关工具

| 东西 | 位置 |
|---|---|
| 会话转录 | `~/.gemini/tmp/<project>/chats/` |
| 候选（`.patch`、`SKILL.md` 草稿） | 项目记忆目录里的本地 inbox |
| 晋升后的 skill | 用户级 `~/.gemini/skills/`，或工作区级 `.gemini/skills/` |
| 私有记忆补丁的目标 | 项目记忆目录 |
| 全局记忆补丁的目标 | 只动 `~/.gemini/GEMINI.md` |

两个角色分工明确：`write_file` 和 `replace` 是显式记忆的工具，Agent 用它们改 Markdown 文件；后台提取 Agent 只产出待审草稿。

### 7.6 审阅命令

```text
/memory inbox
```

对话框把待处理项分成三组：

| 分组 | 能做什么 |
|---|---|
| 新 skill | 读完整 `SKILL.md` 再决定；晋升到用户目录或工作区目录；丢弃 |
| skill 更新 | 对已有 skill 应用或拒绝 `.patch` |
| 记忆更新 | 先看 diff 再让它碰活动文件；应用或驳回私有补丁、全局补丁 |

生效时机：晋升的 skill 下一个会话才可发现，遵循标准的 skill 发现优先级（见 [Skills 与自定义命令](./04-Skills与自定义命令.md)）；应用的记忆补丁会改底层文件，并为当前会话重载记忆。

自动记忆的入口就是 `/memory inbox`，加上 2.4 的两个命令。官方资料没有给出任何输入前缀或快捷方式，以官方命令参考为准。

### 7.7 数据与隐私

- 只读本机已有的会话文件。
- 提取要用模型调用分析选中的转录内容，所以转录片段可能被发给配置的模型。
- 提取 Agent 被要求给密钥、令牌、凭证打码，并且不逐字照搬大段工具输出。
- 草稿和补丁留在项目记忆目录，直到你晋升、应用、驳回或丢弃；不会自动进任何会话。

「被要求打码」是给模型的指令，不是硬过滤。私有代码仓库开这个功能前，先确认你的模型提供方可以接收这些片段。

### 7.8 限制

- 提取 Agent 跑在预览版 Gemini Flash 模型上，质量取决于它区分「持久模式」和「一次性事件」的能力。
- 不提取当前会话，只考虑空闲 3 小时以上的会话。
- 项目 `GEMINI.md` 里的共享指令不会被自动提取。它能提议的是私有项目记忆、全局个人记忆和 skill。
- inbox 按项目存。在一个工作区提炼的 skill，晋升到用户级目录之前，在另一个工作区看不到。

### 7.9 关闭

```json
{
  "experimental": {
    "autoMemory": false
  }
}
```

改完重启，后台服务在下次会话启动时停。已有的 inbox 项还留在磁盘上：要么先用 `/memory inbox` 处理完，要么手动删掉项目记忆目录。

## 八、`.geminiignore`

### 8.1 它管什么

在项目根目录建 `.geminiignore`，写进去的路径会被**支持这个功能的工具**排除。官方举的例子是 `@` 命令引用文件时，其中的路径自动被排除。它不影响 Git：这些文件对 Git 等其它服务照样可见。设计上它和 `.gitignore` 同类，Gemini Code Assist 里对应的是 `.aiexclude`。

### 8.2 语法

| 写法 | 含义 |
|---|---|
| 空行、`#` 开头的行 | 忽略 |
| `*`、`?`、`[]` | 标准 glob |
| 末尾 `/` | 只匹配目录 |
| 开头 `/` | 相对 `.geminiignore` 所在位置锚定 |
| `!` | 取反 |

```
# 排除 /packages/ 目录及其全部子目录
/packages/

# 排除 apikeys.txt
apikeys.txt

# 排除所有 .md
*.md

# 但保留 README.md
!README.md
```

删掉对应的行就是取消排除。**改完必须重启会话才生效。**

### 8.3 一条边界

它是「排除」，不是访问控制。官方只举了 `@` 引用文件这一个受影响的例子；它对 `GEMINI.md` 加载有没有影响，官方没有写，以官方为准。所以别拿 `*.md` 这类大范围规则去赌，真正的密钥该不进目录就不进目录。

## 九、受信任文件夹

### 9.1 解决什么问题

项目级配置能加载自定义命令、连 MCP、挂钩子，这些都是可执行的东西。受信任文件夹是一道安全开关：**CLI 加载任何项目级配置之前，先让你批准这个文件夹**。默认关闭，要手动开，写在用户级 `settings.json`：

```json
{
  "security": {
    "folderTrust": {
      "enabled": true
    }
  }
}
```

### 9.2 信任对话框

开启后，第一次在某个文件夹运行 CLI 会自动弹出对话框：

| 选项 | 效果 | 适合 |
|---|---|---|
| Trust folder | 信任当前文件夹 | 一般情况 |
| Trust parent folder | 信任父目录，它的全部子目录一并信任 | 安全的项目都放在一个目录下 |
| Don't trust | 标记为不受信任，CLI 进入受限的安全模式 | 来路不明的代码 |

选择保存在 `~/.gemini/trustedFolders.json`，每个文件夹只问一次。

### 9.3 发现阶段：决定之前先给你看清单

弹对话框之前，CLI 先扫一遍文件夹：

| 类别 | 内容 |
|---|---|
| Commands | 新增功能的自定义 `.toml` 命令定义 |
| MCP Servers | CLI 将尝试连接的 MCP 服务器 |
| Hooks | 能拦截和修改 CLI 行为的系统或自定义钩子 |
| Skills | 本地 Agent skills |
| Setting overrides | 覆盖你全局用户设置的项目级配置 |

另有两类高亮信息：**安全警告**（比如自动批准某些工具、关闭安全沙箱）和**发现错误**（比如 `settings.json` 格式错误）。

### 9.4 不信任的后果

| 被禁用的能力 | 具体表现 |
|---|---|
| 工作区设置 | 不加载项目的 `.gemini/settings.json` |
| 环境变量 | 不加载项目里的任何 `.env` 文件 |
| 扩展管理 | 不能安装、更新、卸载扩展 |
| 工具自动接受 | 每个工具执行前都询问，即使全局开了自动接受 |
| 自动记忆加载 | 不再从本地设置指定的目录自动加载文件进上下文 |
| MCP | 不连接任何 MCP 服务器 |
| 自定义命令 | 不加载 `.toml` 自定义命令，项目级和用户级的都不加载 |

注意最后一条：不受信任的工作区里，连你自己的全局用户命令也不加载。

### 9.5 Headless 与自动化环境

CI/CD 里弹不出对话框。开启了本功能而文件夹又不受信任时，CLI 抛出 `FatalUntrustedWorkspaceError` 并退出。两种绕过，任选其一：

```bash
gemini --skip-trust
```

```bash
export GEMINI_CLI_TRUST_WORKSPACE=true
```

两者都只对当前会话期间的工作区生效，不再弹提示。在 GitHub Actions 里怎么管信任，官方在 run-gemini-cli 仓库有专门的 trust guidance。

### 9.6 macOS Seatbelt 沙箱下的特殊处理

沙箱里读写不到 `~/.gemini/trustedFolders.json`。所以 CLI 在启动沙箱之前先解决信任问题：文件夹已有信任决定，就直接套用到沙箱会话，不再问；还没有，就在终端里问你，选项和发现结果与信任对话框相同，并把选择存进 `~/.gemini/trustedFolders.json`。

### 9.7 管理与检查顺序

| 想做什么 | 怎么做 |
|---|---|
| 改当前文件夹的信任 | 会话内运行 `/permissions`，调出同一个对话框 |
| 看全部信任规则 | 直接查看 `~/.gemini/trustedFolders.json` |
| 把信任记录放别处 | 设 `GEMINI_CLI_TRUSTED_FOLDERS_PATH` 为目标文件的绝对路径 |

信任的判定顺序：先看 **IDE 信任信号**——用了 IDE 集成的话，CLI 先问 IDE 这个工作区受不受信任，IDE 的回答优先级最高；IDE 没连上，再查本地的 `~/.gemini/trustedFolders.json`。

沙箱的细节见 [配置沙箱与企业管控](./03-配置沙箱与企业管控.md)，CI 场景见 [会话计划与 Headless](./06-会话计划与Headless.md)。

## 十、与 CLAUDE.md、AGENTS.md、OpenCode Instructions 的对照

这张表只写官方资料里有依据的部分。另外几家的完整发现规则、层数与上限，以各自章节和官方文档为准，本篇不替它们下结论。

| 对照项 | Gemini CLI | Claude Code | AGENTS.md | OpenCode Instructions |
|---|---|---|---|---|
| 默认文件名 | `GEMINI.md`，可用 `context.fileName` 改成一组名字 | `CLAUDE.md` | `AGENTS.md` | 资料未涉及 |
| 多文件合并的形态 | 找到的文件按全局、工作区、即时三级拼接，另有导入树可查 | `/memory` 产出扁平的线性文档，文件边界用注释和路径名标出，不显式呈现导入层级 | 资料未涉及 | 资料未涉及 |
| 被 Gemini CLI 复用的办法 | — | 写进 `context.fileName`，或 `@` 导入 | 写进 `context.fileName`（官方示例即含它），或 `@` 导入 | 写进 `context.fileName`，或 `@` 导入 |
| 完整规则 | 本文 | [CLAUDE.md](../claude-code/03-CLAUDE.md)、[CLAUDE.md 与记忆设计](../prompt工程/02-CLAUDE.md与记忆设计.md) | [AGENTS 与记忆](../codex/04-AGENTS与记忆.md) | [OpenCode 的 AGENTS](../opencode/03-AGENTS.md) |

第三行是推导：`@` 导入和 `context.fileName` 面向的是文件名与路径，不认文件出自哪个 Agent。

## 十一、踩坑

### 坑 1：改了 `GEMINI.md`，行为没变，或底栏文件数不对

- **症状**：新增的规则模型不照做；底栏已加载文件的数量比预期少。
- **原因**：上下文文件在加载时才进入提示，官方只提供手动重载，没有承诺运行中的会话会自动拾取改动。另一个常见原因是子目录文件属于第三级，工具访问到那个目录才扫描。
- **解法**：先看底栏数量，再 `/memory show` 确认内容确实在；缺了就 `/memory reload`。必须一开始就生效的规则放项目根。

### 坑 2：`@` 导入没展开，输出里多了一条错误注释

- **症状**：拼接结果里是一条错误注释，内容没进来。
- **原因**：文件不存在；路径超出允许目录；循环导入；超过最大深度 5。
- **解法**：核对路径与可读性，理顺引用关系。相对路径解析不了就换绝对路径，导入保持浅。

### 坑 3：开了 `GEMINI_SYSTEM_MD`，CLI 像换了个人

- **症状**：启动报 `missing system prompt file '<path>'`；或不报错，但 Agent 不再遵守原本的内置规则。
- **原因**：覆盖是整体替换，不是合并。文件缺失直接报错；文件里没写的内置规则，一条都不生效。
- **解法**：先 `GEMINI_WRITE_SYSTEM_MD=1 gemini` 导出默认提示，在它的基础上改。路径从当前工作目录解析，拿不准就用绝对路径。要恢复默认，取消变量或设成 `0`。

### 坑 4：开了 Auto Memory，一直等不到候选

- **症状**：开关设了、也重启了，inbox 是空的。
- **原因**：四道门槛——会话要空闲至少 3 小时；要有至少 10 条用户消息；当前会话、琐碎会话、子代理会话不算；证据不强时默认不产出。
- **解法**：属正常，别反复重启去催。确有值得留的东西，直接手写进对应的记忆文件。

### 坑 5：在 A 工作区提炼的 skill，到 B 工作区找不到

- **症状**：B 里的 `/memory inbox` 看不到那份 `SKILL.md`。
- **原因**：inbox 按项目存。
- **解法**：回 A 里把它晋升到用户级的 `~/.gemini/skills/`。另外关掉 Auto Memory 后已有候选仍留在磁盘上，要么处理完，要么手动删掉项目记忆目录。

### 坑 6：项目里的配置、命令、MCP 集体失效

- **症状**：`.gemini/settings.json`、`.env`、自定义命令、MCP 服务器在这个项目里全不生效，每个工具执行前都要确认。
- **原因**：开启了受信任文件夹，而这个文件夹被标记为不受信任，CLI 运行在安全模式。
- **解法**：会话内运行 `/permissions` 改信任级别。来历不明的仓库，别为了省事点信任。

### 坑 7：CI 里直接退出，报 `FatalUntrustedWorkspaceError`

- **症状**：流水线里 CLI 不运行就退出。
- **原因**：Headless 弹不出信任对话框，而文件夹不受信任。
- **解法**：`gemini --skip-trust`，或设 `GEMINI_CLI_TRUST_WORKSPACE=true`。

### 坑 8：`.geminiignore` 加了规则，`@` 引用时还能选到

- **症状**：刚加的排除路径没生效。
- **原因**：改动要重启会话才生效。
- **解法**：重启会话。它是排除而非访问控制，密钥别靠它。

## 十二、决策指引

一条内容该放哪：

| 你要放的内容 | 放哪 | 什么时候用 |
|---|---|---|
| 所有项目都适用的个人偏好 | `~/.gemini/GEMINI.md` | 跨项目 |
| 团队都要遵守的项目规则 | 项目根 `GEMINI.md` | 随仓库走 |
| 只跟某个组件有关的规则 | 该子目录的 `GEMINI.md` | 按需加载 |
| 项目的私有笔记 | 项目私有记忆目录 | 不进仓库 |
| 安全、工具使用协议、审批这类硬规则 | system.md | 需要强制，且愿意整体接管系统提示 |
| 可复用的流程 | skill | 值得跨项目复用 |
| 历史会话里的经验 | Auto Memory 候选 | 不想手写，愿意逐条审 |

五个取舍：

| 能力 | 用 | 别用 |
|---|---|---|
| `@` 导入 | 多个文件共享同一段；文件大到需要拆 | 导入链很深；图省事全量引入 |
| `GEMINI_SYSTEM_MD` | 要强制严格的项目专属行为或自定义人设 | 只想加几条项目规则，那是 `GEMINI.md` 的活 |
| Auto Memory | 会话多、有重复工作流、愿意逐条审 | 私有代码且模型提供方不能接收转录片段；想立刻生效 |
| 受信任文件夹 | 经常打开来路不明的仓库 | 拿它替代沙箱和审批 |
| `.geminiignore` | 让 `@` 引用避开无关目录和密钥文件 | 当成密钥防护 |

## 参考来源

- [Provide context with GEMINI.md files](https://geminicli.com/docs/cli/gemini-md/)（2026-11-24）：三级来源、`/memory`、`context.fileName`
- [Auto Memory](https://geminicli.com/docs/cli/auto-memory/)（2026-11-24）：触发条件、流程、inbox、隐私与限制
- [Memory Import Processor](https://geminicli.com/docs/reference/memport/)（2026-11-24）：`@` 导入语法、安全机制、API
- [Memory files](https://geminicli.com/docs/tools/memory/)（2026-11-24）：记忆分流与格式要求
- [System Prompt Override (GEMINI_SYSTEM_MD)](https://geminicli.com/docs/cli/system-prompt/)（2026-11-24）
- [Ignoring files](https://geminicli.com/docs/cli/gemini-ignore/)（2026-11-24）
- [Trusted Folders](https://geminicli.com/docs/cli/trusted-folders/)（2026-11-24）
- [Authentication setup](https://geminicli.com/docs/get-started/authentication/)（2026-11-24）：`.gemini/.env` 的加载规则
- [run-gemini-cli trust guidance](https://github.com/google-github-actions/run-gemini-cli/blob/main/docs/trust-guidance.md)（2026-11-24）
- [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli)（2026-11-24）

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
