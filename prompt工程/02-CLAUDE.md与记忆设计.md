# 02 CLAUDE.md 与记忆设计

> 对照本篇各官方来源核实于 2026-08-27；**2026-11-24 复核**：Claude Code Memory 页、Agent Skills（概览 + 编写指南）、Codex AGENTS.md 页按官方文档快照重核，快照未覆盖的小节（Memory 页的 AGENTS.md、自动记忆、故障排查）文中已逐处标注；Settings / 模型配置 / 环境变量 / 第三方集成 / OpenCode 各页本轮未重抓，沿用 08-27 口径；其中 OpenCode 的配置写法已于 2026-11-26 按 V2 文档（Config、Providers、Policies、Migrate from V1 页）重核。工具更新较快，遇不一致以官方为准。

前面几篇聊「一句话怎么说」，这一篇聊「会话开始之前，AI 已经知道了什么」。CLAUDE.md、AGENTS.md 这类记忆文件，是把你的经验一次性预装进每个会话的主通道，也是全目录里投入产出比最高的一件事：配置几十行，受益的是此后成百上千次对话。但它人人都会建，大多数死于三种形态：**没人维护的死文档**、**大而无当的要求堆**（“代码要优雅”“注释要清晰”）、**只有作者自己看得懂的黑话**——目标是把它设计成真正在干活的配置，而不是许愿池。

先立一个总判断，后面全是它的推论：**记忆文件是上下文，不是强制配置**。每个会话都从空的上下文窗口开始，记忆文件只是开场时多塞进去的一段文字。官方 Memory 页说得很直白：想不管 Claude 怎么决定都挡住某个动作，用 PreToolUse hook（见 [claude-code/07-Hooks](../claude-code/07-Hooks.md)），别指望一句「禁止 X」。所以写记忆文件的正确心态是「把一个聪明但不懂你项目的新同事教明白」，不是「给机器下命令」。指令越具体、越简洁，被稳定遵守的概率越高。

这一轮复核纠正了一个旧结论、补了两块空白。旧结论：Claude Code 现在原生读 `AGENTS.md`，不用再手动导入。空白一：手写记忆和自动记忆是两套东西，各记各的。空白二：`.claude/rules/` 和 Agent Skills 各该分担什么。最后把四家工具的记忆文件放在一起对照，能看出两种不同的合并哲学。

文中正反两面例子来自我把一个真实存量 IM 项目和新项目逐步改造成这套打法的过程，坑比列出来的多；完整的前后对照复盘写进了新书《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》（清华大学出版社签约，编写中），这里只留结论和能直接抄的形状。

## 记忆文件的三种常见死法

先认尸再救活：三种死法对应三种病因——没有更新机制、没有失败信号、没有共同语言。

### 第一种：没人维护的死文档

记忆文件多半是一次热情写成，之后没有任何机制逼它跟着代码演化。半年后域名换了、命令改了、模块重组了，文件还在温柔回忆旧世界——而 agent 每次开机都会虔诚地读一遍错误答案。

```markdown
# XX 商城项目说明（v0.1）

> 最后更新：2023-11-02。占位草稿，后续补全。

## 环境
- Node.js 12.x（必须），npm 6
- 启动命令：npm run serve（早已废弃，实际入口现在是 pnpm dev）

## 接口
- 所有请求走 http://api-dev.example.com/gateway/v1
  （该域名去年已下线，文档仍指向它）

## 待办
- TODO：补数据库说明
- TODO：补充部署流程
```

十几行埋了两处会让你跑错命令、连错地址的雷。判死刑很简单：`git log` 看最后一次实质修改距今多久。救活只有一个办法——纳入代码评审轨道，规则变更随功能变更走同一个提交，过期段落当 bug 修，而不是等作者良心发现。

### 第二种：大而无当的要求堆

这种最隐蔽，因为每一条看起来都没错。“要优雅”怎么会错呢？错在没有失败信号：任何输出都能自称达标，约束等于不存在，AI 读一百遍也推不出一个具体动作。

```markdown
# 团队编码规范（AI 必读）

- 代码质量要高，追求优雅、简洁、可维护
- 注释要清晰完整，让人一看就懂
- 安全意识时刻在线，杜绝一切隐患
- 性能要好，不要有卡顿
- UI 要美观大方，符合现代审美
- 测试要充分，覆盖所有场景
- 异常处理要周全，考虑各种边界
- 总之：像对待作品一样对待每一行代码
```

八条全是形容词，零条是带宾语带地点的动词。治法见「让每条规则经得起 CI 追问」的改写对照表。

### 第三种：只有作者看得懂的黑话

内容其实有价值，但压缩成了作者脑内暗号。Agent 是每次全新开始的会话，没有你的聊天历史，也不认识你三个月前发明的代号——黑话对它和对新同事一样，全是无效字节。

```markdown
# 协作须知

- 提交前先过一遍「老三样」，别偷懒
- 动 IM 相关代码要走「002 流程」，细节问当时的人
- 红区文件一律不碰（哪些算红区，懂的都懂）
- 上线前记得跑「那套回归」，上次出事就是忘了
```

救活动作是逐条追问：「老三样」具体是哪三条命令、「002 流程」第一步是什么、红区完整清单在哪一行。答不上来的名词就地展开成命令和路径，展开不了就删。验收标准很硬：没参与过的同事拿着文件，能把每个代词还原成可执行的东西。

## 什么时候该往里加一条

官方给的触发点只有四个：Claude 第二次犯同一个错；代码评审抓到一个它本该知道的项目常识；你在聊天里又敲了一遍上个会话敲过的纠正或澄清；新同事要上手也需要的背景。四条都没沾上的内容，先别往里塞。

进去的内容也有边界：只放每个会话都该知道的事实——构建命令、约定、项目布局、「总是做 X」的规则。一条如果是多步流程，或者只跟代码库的某一块有关，就搬到 Skill 或按路径触发的规则里，别堆在主文件。

## 让每条规则经得起 CI 追问

核心检验一句话：**想象一条 CI lint 能不能自动检查它**。「使用 TypeScript 严格模式并在提交前跑通测试」是规则，「写出高质量代码」是祈祷。推论同样实用：写不成检查项的需求，降级为例外说明或直接删掉——它们多半本来就不可执行。把最常见的一批许愿式条款逐条重写：

| 许愿式原文 | 病因 | 可检查条款 | 怎么验证 |
|---|---|---|---|
| 「追求优雅、简洁、可维护」 | 无判定标准 | 开启 TypeScript strict 等价的最大严格档；lint 零告警才准合并 | CI 跑 lint 与类型检查，红绿即裁决 |
| 「注释要清晰完整」 | 无法量化 | 每个导出函数都有说明用途、参数、返回值的注释 | 缺失注释类静态规则扫差集 |
| 「安全意识时刻在线」 | 没有边界 | 仓库不得出现密钥字面量；`.env` 一律不入库 | 提交前钩子做密钥模式扫描 |
| 「性能要好不要卡顿」 | 缺指标缺场景 | 列表页首屏接口 P95 响应不超过 500ms | 压测报告或监控面板对照阈值 |
| 「异常处理要周全」 | 不可枚举 | 禁止空 catch；捕获后必须重抛或记日志返回统一错误码 | 静态规则一键翻出违例 |

规律在最后一列：验证方式填不出来，说明条款还没成形，回删除那一档。官方给的三组示范和这张表是同一个路数：「用 2 空格缩进」而不是「把格式弄好」，「提交前跑 `npm test`」而不是「测试你的改动」，「API 处理器在 `src/api/handlers/`」而不是「把文件放整齐」。组织形式同理：相关指令归到同一个标题下、用列表列出来，比密实的段落更容易被遵循。

自觉之外再加机器体检，十行 Python 先扫一遍祈祷词：

```python
#!/usr/bin/env python3
"""wish-lint.py —— 给记忆文件做祈祷词体检"""
import re, sys

WISH = re.compile(r"优雅|高质量|清晰|美观|认真|周全|尽量|适当|合理|全面")
CONCRETE = re.compile(r"`[^`]*`|\.[A-Za-z0-9]{1,4}\b|/[A-Za-z]|--[a-z-]+")

path = sys.argv[1] if len(sys.argv) > 1 else "CLAUDE.md"
for n, line in enumerate(open(path, encoding="utf-8"), 1):
    if WISH.search(line) and not CONCRETE.search(line):
        print(f"L{n}: {line.strip()}")
print("以上为疑似许愿条款，每条回答‘CI 怎么查’，答不出就删")
```

预期效果：对上一节的规范文件运行 `python3 wish-lint.py 规范.md`，几乎整页标红——每行都是形容词集合，行内找不到任何路径、命令或实体。脚本是启发式的，报出来未必都该删，作用是把你逼到每条面前回答同一个问题。

## 分层的本质是作用域

层级本质是作用域从宽到窄的地形图。官方的作用域表按加载顺序排列，从最宽到最窄，所以项目指令在上下文里排在用户指令之后：

| 作用域 | 位置 | 适合放什么 | 共享给谁 |
|---|---|---|---|
| 企业策略 | macOS：`/Library/Application Support/ClaudeCode/CLAUDE.md`；Linux 与 WSL：`/etc/claude-code/CLAUDE.md`；Windows：`C:\Program Files\ClaudeCode\CLAUDE.md` | IT / DevOps 统一管理的全组织指令：公司编码标准、安全策略、合规要求 | 组织内所有用户 |
| 用户级 | `~/.claude/CLAUDE.md` | 所有项目通用的个人偏好：代码风格、个人工具快捷方式 | 只有你 |
| 项目级 | `./CLAUDE.md` 或 `./.claude/CLAUDE.md` | 团队共享的项目指令：项目架构、编码标准、常用工作流 | 通过版本控制共享给团队成员 |
| 项目个人 | `./CLAUDE.local.md` | 只属于你的项目偏好：沙箱地址、惯用的测试数据；要加进 `.gitignore` | 只有你（当前项目） |

![记忆四层作用域](../assets/memory-4layer-scope.png)

*图：记忆四层作用域——企业策略最宽、目录级最窄，自上而下加载。*

图里最窄的一层画的是目录级；官方表里的第四个作用域是 `CLAUDE.local.md`。两者不矛盾——目录级的 CLAUDE.md 走的是另一条按需加载的通道，下面单讲。

### 拼接，不覆盖

两条工程含义值得背下来。其一，**上层放共性，下层放个性**：团队纪律放上层全局生效，某服务的特殊端口、脚本下沉到自己的子目录就近生效，离开那个目录就没有这份负担。

其二注意机制：Claude Code 从当前目录一路向上到根，加载沿途每一级的 `CLAUDE.md` 和 `CLAUDE.local.md`，发现的文件**全部拼接进上下文，互相不覆盖**。排序从文件系统根向下到工作目录——在 `foo/bar/` 启动，`foo/CLAUDE.md` 排在前、`foo/bar/CLAUDE.md` 排在后，离启动目录越近的指令越晚被读到；同一目录内 `CLAUDE.local.md` 排在 `CLAUDE.md` 之后。

拼接的代价要认账：两条指令矛盾时，Claude 可能任意挑一条，你无法预测是哪条。所以顶层要有一条总纲声明归属，比如「与项目级冲突时以项目级为准」，并且定期清一遍矛盾。settings 那边才是真正的抢占逻辑，见「把每种诉求放进正确的层」一节。

### 目录级：按需加载

Claude Code 也会发现工作目录下各级子目录里的 `CLAUDE.md` 和 `CLAUDE.local.md`，但不在启动时加载。等 Claude 读取、写入或编辑那个子目录里的另一个文件时，才加载对应的那一份。读取包括用 Bash 看文件：对单个文件 `cat`、`head` 都算读。

这条机制决定了目录级文件放什么：该服务的启动方式、私有脚本、模块内的约定——只跟某模块有关的事。大型 monorepo 里被别组的 CLAUDE.md 连累，用 `claudeMdExcludes` 把它们跳过。

### 个人补丁位：CLAUDE.local.md

项目根下的 `CLAUDE.local.md` 给你对单个项目的私人调整，和 `CLAUDE.md` 一起加载、同等对待。官方明确要求自行加入 gitignore——共享与个人分离这条哲学，在这里又出现了一次。

它有个坑：同一个仓库开多个 git worktree 时，被 gitignore 的 `CLAUDE.local.md` 只存在于你创建它的那个 worktree。想让个人指令跨 worktree 生效，改成从主目录导入一个文件：

```text
# Individual Preferences
- @~/.claude/my-project-instructions.md
```

### 给人看的备注不花 token

块级 HTML 注释（`<!-- maintainer notes -->`）在内容注入上下文之前会被剥离。想给维护者留话就用它，不占上下文；代码块里的注释会保留。用 Read 工具直接打开 CLAUDE.md 时，注释照常可见。

### 先确认它真的加载了

改完别凭感觉。开一个会话敲 `/context all`，看 **Memory files** 下面列出了哪些文件；全屏模式下 `/context` 会把这个列表折叠起来，所以要带 `all`。

从零起步用 `/init`：它分析代码库，生成一份带构建命令、测试指令和项目约定的起始 CLAUDE.md。文件已存在时它只提改进建议，不覆盖。想要多阶段的交互流程，先把 `CLAUDE_CODE_NEW_INIT` 设成 `1`（shell 里设，或写进 settings 文件的 `env` 块）再跑 `/init`：它会问你要建哪些产物——CLAUDE.md 文件、skills、hooks——用 subagent 探索代码库、追问补缺、给出一份可审阅的方案，然后才写文件。这个变量只改变 `/init` 的运行方式，可以一直开着。

### 附加目录默认不读

`--add-dir` 给 Claude 开放工作目录之外的目录，但这些目录里的记忆文件默认不加载。想一起加载，设 `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD`：

```bash
CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1 claude --add-dir ../shared-config
```

只对这一次启动生效；想每个会话都开，写进 `~/.claude/settings.json` 的 `env` 块。开了之后加载附加目录的 `CLAUDE.md`、`.claude/CLAUDE.md`、`CLAUDE.local.md` 和 `.claude/rules/*.md`，带 `paths` 字段的规则除外。`--setting-sources` 里排除了 `local` 的话，`CLAUDE.local.md` 跳过。

## AGENTS.md：现在原生读

很多仓库已经有 `AGENTS.md`，因为 Codex、OpenCode 这些工具读的就是这个名字。以前的双工具做法是在 CLAUDE.md 里手动写一行 `@AGENTS.md` 导入；这一版把它撤掉——官方 Memory 页现在明确写着：仓库如果用的是 `AGENTS.md`，Claude 可以读它来代替 CLAUDE.md。两个旁证：作用域表的项目级一行注明「`./AGENTS.md` 何时代替 `./CLAUDE.md`、何时与它一起加载，见 AGENTS.md 一节」；`/doctor prompt-audit` 的默认审计范围也包含 `AGENTS.md`。

存疑的地方说清楚：`./AGENTS.md` 到底是「代替」还是「并存」、两者都在时怎么排序，本轮资料快照没截到那一节，以官方 Memory 页为准。落到操作上先守一条稳妥的：一个仓库只留一份项目指令，要么 `CLAUDE.md` 要么 `AGENTS.md`。拼接机制下，两份并存就是双倍注意力税，内容矛盾更没人裁决。

## 自动记忆：让 Claude 自己记

官方现在把「跨会话带知识」明确拆成两套，分工一张表说清：

| | CLAUDE.md | 自动记忆 |
|---|---|---|
| 谁写 | 你 | Claude |
| 放什么 | 指令和规则 | 学到的东西和模式 |
| 作用域 | 项目、用户或组织 | 按仓库，同一仓库的多个 worktree 共享 |
| 加载进 | 每个会话 | 开了自动记忆的会话；`MEMORY.md` 只取前 200 行或 25KB |
| 用来放 | 编码标准、工作流、项目架构 | 你的偏好、你给的纠正、Claude 从代码里推不出来的项目背景 |

自动记忆是 Claude 根据你的纠正和偏好自己记的笔记，Subagent 也能维护各自的一份。日常入口两个：`/memory` 用来查看、编辑和删除记忆，消息开头打 `#` 把当前这条直接存成一条记忆。这两个入口的具体行为本轮快照没覆盖到，以官方 Memory 页为准。

三条设计含义：

- 要团队人人都守的，写进 CLAUDE.md 走版本控制；只是你个人的习惯和纠正，交给自动记忆，别污染团队文件。
- 自动记忆同样是上下文、不是强制配置，同样受 200 行上限约束。教它一条纠正时照样要说得具体可验证，否则它记下的也是一句许愿。
- 它是「按仓库」的，不跟着你换项目走。跨项目通用的偏好放用户级 `~/.claude/CLAUDE.md`。

## `.claude/rules/`：按路径触发的规则

项目大了，把指令拆成多个主题文件，放进 `.claude/rules/`：

```text
your-project/
├── .claude/
│   ├── CLAUDE.md           # 主指令
│   └── rules/
│       ├── code-style.md   # 代码风格
│       ├── testing.md      # 测试约定
│       └── security.md     # 安全要求
```

每个文件管一个主题，文件名说明主题。所有 `.md` 文件递归发现，可以再按 `frontend/`、`backend/` 分子目录。

规则分两档，区别就在 frontmatter 里有没有 `paths`：

| 档 | 写法 | 何时进上下文 | 省不省上下文 |
|---|---|---|---|
| 常驻规则 | 不带 `paths` | 启动时，优先级同 `.claude/CLAUDE.md` | 不省，只是把主文件拆开 |
| 路径规则 | frontmatter 里带 `paths` | Claude 处理匹配文件时 | 省，命中才付 |

路径规则直接抄：

```markdown
---
paths:
  - "src/api/**/*.ts"
---

API 处理器位于 `src/api/handlers/`。新增处理器必须：
- 用统一错误码返回，不裸抛异常
- 导出函数写明用途、参数、返回值
```

这一步最容易漏：不带 `paths` 的规则看起来「拆分了」，成本却一分没省，启动时照样全额加载。要省上下文，必须写 `paths`。

版本差异记一笔：`--setting-sources` 排除 `project` 时项目规则会被跳过，但 v2.1.211 之前，按需加载的规则（路径规则和嵌套 `.claude/rules/` 目录里的规则）照样加载。排查「明明禁了项目配置怎么还有项目规则」，先看版本。

## Skill 与记忆文件的分工

官方对记忆文件、规则、Skill 三者的分工就两句话：记忆文件放每个会话都该知道的事实；多步流程或只跟某一块代码有关的内容，搬去 Skill 或路径规则。规则是「每个会话都加载，或者打开匹配文件时加载」；任务级的指令不需要常驻上下文的，用 Skill——只在你调用它、或 Claude 判断它与你的提示相关时才加载。

Skill 是文件系统上的一个目录，核心是带 YAML frontmatter 的 `SKILL.md`，可以附带参考文件和脚本。加载分三层，这决定了它为什么装得下很多东西却不挤占常驻上下文：

| 层 | 何时加载 | token 成本 | 装什么 |
|---|---|---|---|
| 第 1 层：元数据 | 启动时 | 每个 Skill 约 100 token | `SKILL.md` frontmatter 里的 `name` 和 `description` |
| 第 2 层：指令 | Skill 被触发时 | 5k token 以内 | `SKILL.md` 正文 |
| 第 3 层及以上：资源 | 按需 | 访问前为 0 | 参考文件、脚本、模板 |

底层怎么运转：请求匹配上某个 Skill 的 `description`，Claude 才用 bash 读 `SKILL.md`，正文这时才进上下文；正文引用了别的文件就再读；提到脚本就直接运行，脚本代码不进上下文，只有输出算 token。没触发的 Skill 只占名字和描述的位置。算一笔账：装 50 个 Skill，常驻约 5000 token 的元数据；换成全塞进 CLAUDE.md，50 段流程每个会话都全额加载。

Claude Code 里的自定义 Skill 放 `~/.claude/skills/`（个人）或 `.claude/skills/`（项目），基于文件系统，不需要上传。一个最小可用的例子：

```markdown
---
name: testing-code
description: Runs the project's test suite and triages failures. Use when the user asks to run tests, verify a change, or debug a failing test.
---

# Testing Code

## Workflow

Copy this checklist and track your progress:

- [ ] Step 1: Run `npm test`
- [ ] Step 2: Triage each failure
- [ ] Step 3: Report

**Step 1: Run `npm test`**

Do not add flags. Paste the failing test names.

**Step 2: Triage each failure**

Sort each into: product bug, test bug, environment. Fix only test bugs.

**Step 3: Report**

If any failure remains, go back to Step 2. Only report when all tests pass, or list what is still failing and why.
```

frontmatter 两个字段都是必填：

| 字段 | 约束 | 怎么写 |
|---|---|---|
| `name` | 最长 64 字符；只能用小写字母、数字、连字符；不能含 XML 标签；不能含保留字 `anthropic`、`claude` | 动名词形式优先，如 `testing-code`；别用 `helper`、`utils`、`tools` 这种含糊名 |
| `description` | 非空；最长 1024 字符；不能含 XML 标签 | 既说做什么，也说什么时候用；一律第三人称 |

`description` 是 Claude 从可能上百个 Skill 里做选择的依据，写含糊了等于没装：「Helps with documents」是反例，「分析 Excel、生成透视表和图表；在用户提到 Excel、表格数据或 .xlsx 文件时使用」才够它判断。

写 Skill 的几条硬纪律，来自官方编写指南：

- 默认 Claude 已经很聪明，只补它不知道的。每段都问一句「这段配得上它的 token 吗」。官方的对照：精简版约 50 token，啰嗦版约 150 token，多出来的全在解释什么是 PDF。
- `SKILL.md` 正文控制在 500 行以内，接近就拆文件。
- 引用文件只离 `SKILL.md` 一层，全部从 `SKILL.md` 直链。嵌套引用会让 Claude 只 `head -100` 预览，读到半截。
- 超过 100 行的参考文件，顶部放目录。
- 多步流程给一份可复制的清单；有校验器的流程写成「运行校验器 → 修 → 再跑」的循环，验证通过才往下走。
- 术语统一，一个概念只用一个词；别写「2025 年 8 月之前用旧 API」这种会过期的句子，旧做法收进单独小节。
- 用你打算搭配的所有模型测一遍：对 Opus 刚好的说明，Haiku 可能需要更细；反过来则要防它过度解释。

自由度分三档，按任务的脆弱程度选：

| 自由度 | 形态 | 何时用 |
|---|---|---|
| 高 | 文本指令 | 多种做法都成立、取决于上下文、靠经验法则，如代码评审 |
| 中 | 带参数的伪代码或脚本 | 有首选模式、允许一些变化、配置会影响行为 |
| 低 | 固定脚本，无参数或极少参数 | 操作脆弱易错、一致性关键、必须按固定顺序，如数据库迁移 |

官方的类比：窄桥两边是悬崖，就给精确的护栏和指令；开阔地没有危险，给个大方向让它自己找路。

安全上两条。其一，Skill 等于给 Claude 装软件，只用你自己写的或 Anthropic 官方的；来路不明的要逐个文件审（`SKILL.md`、脚本、图片），盯异常的网络请求和与用途不符的操作。其二，Claude Code 里的 Skill 拥有和用户电脑上其它程序一样的网络访问权限，官方不建议在 Skill 里全局装包，只做本地安装。

还有一个容易混淆的点：平台文档里宣传的四个预置文档 Skill（pptx、xlsx、docx、pdf）不随 Claude Code 自带；用 claude.ai 账号登录的终端会话会同步 Anthropic 的内置 `pdf`、`xlsx` 等 skill；Claude Code 自带的是开源的 Claude API skill。

合到一张表上，什么东西放哪里：

| 要放的东西 | 去处 | 何时进上下文 | 成本 |
|---|---|---|---|
| 每个会话都要守的事实：构建命令、约定、布局、「总是做 X」 | `CLAUDE.md` | 每个会话全额 | 目标 200 行以内 |
| 整个项目适用、只想按主题拆开的规则 | `.claude/rules/` 不带 `paths` | 启动时 | 等同常驻 |
| 只跟某类文件或子目录有关的细则 | 带 `paths` 的规则，或子目录 CLAUDE.md | 处理匹配文件时 | 命中才付 |
| 任务级流程、不需要常驻 | Skill | 调用或判断相关时 | 常驻约 100 token，触发后 5k 以内 |
| 不管 Claude 怎么决定都要挡住的动作 | PreToolUse hook | — | — |

Skill 的更多细节见 [claude-code/05-Skills](../claude-code/05-Skills.md)。

## 公共规范抽成包，一套规则处处生效

规则变多后的第二个痛点：五个项目五份拷贝，改一处忘四处。解法是把稳定公共规范抽成独立仓库，用 @ 导入语法（`@path` 逐文件引用）选择性引入，单点维护、处处生效。组合形状如下：

```text
xzll-standards/                 <- 规范仓：独立 git 管理，多项目共用
|-- README.md
|-- git.md                      <- 提交信息与分支命名
|-- java-backend.md             <- Java 后端约定
|-- flutter-client.md           <- Flutter 客户端约定
im-project/
|-- CLAUDE.md                   <- 项目特有约定，开头两行：@../xzll-standards/git.md
|                                  与 @../xzll-standards/java-backend.md 引入公共包
|-- .gitignore                  <- CLAUDE.local.md 在此忽略
|-- server/
|   `-- CLAUDE.md               <- 子目录就近补充，读到该目录才注入
`-- CLAUDE.local.md             <- 个人临时习惯，不入库
```

引入时的关键机制，各自对应一个真实的坑：

- 写法就是一行文本 `@路径/to/file.md`，相对与绝对均可；相对路径相对**所在文件**解析，不是相对启动目录。导入不限于 Markdown，`@README`、`@package.json` 都行。
- 递归导入最深四跳，链式组织规范时要数跳数。
- 路径带空格，每个空格前加反斜杠：`- API conventions @Design\ Docs/api-conventions.md`。不加，路径在第一个空格处就断了；用引号把路径包起来反而不导入，加不加反斜杠都一样。
- 解析器跳过行内代码与围栏代码块——文中讨论这个语法本身时用反引号包起来就不会误导入。
- 引向工作目录之外的文件属外部导入：项目级文件首次遇到弹审批对话框，拒绝后保持禁用。这是团队协作最安静的翻车点——你这边好使，同事那边静默失效。
- 引用放用户级 `~/.claude/CLAUDE.md` 一般免对话框信任，个人公共包挂这层最顺滑。例外是桌面端的 Cowork 会话：那里用户级文件中解析到会话工作目录之外的导入会被跳过；`~/.claude/CLAUDE.md` 本身是指向工作目录外的符号链接或硬链接时，整个文件跳过。
- 导入不省上下文：被导入的文件和导入它的 CLAUDE.md 一起加载。拆包是为了单点维护，不是为了省 token。

怎么验证：敲 `/context all` 看 Memory files 列表，再让 AI 复述「当前生效的协作约定有哪些、分别来自哪个文件」。同时记住配置资产化的铁前提——走版本管理与评审（它是仓库资产不是草稿），但**密钥不许进**：OpenCode 用 `{env:ANTHROPIC_API_KEY}` 或 `{file:~/.secrets/openai-key}` 占位注入，Anthropic 直连靠环境变量家族，宁可引不到，不可带钥匙进门。

## 把每种诉求放进正确的层

模型偏好、供应商切换、网关代理常被当心情写进记忆文件，实际管不住任何运行时行为——决定请求去向和应答模型的是配置与变量，这是新手最常见的「许愿放错层」。Claude Code 主会话模型决策链从高到低：会话内 `/model` → 启动标志 `--model` → 环境变量 `ANTHROPIC_MODEL` → 设置文件的 `model` 键 → `ANTHROPIC_DEFAULT_MODEL`。环境变量根本不在 settings 五层之内——shell 里 export 一个 `ANTHROPIC_MODEL` 就压过任何文件的 model；`ANTHROPIC_DEFAULT_MODEL` 只在没有任何文件设 model 时才出场。settings 五层优先级：

| 优先级 | 层 | 形式与位置 |
|---|---|---|
| 1 最高 | Managed | `managed-settings.json`，MDM 或管理控制台下发 |
| 2 | 命令行 | `--settings` 标志指定的配置 |
| 3 | 项目本地 | `.claude/settings.local.json` |
| 4 | 项目共享 | `.claude/settings.json` |
| 5 最低 | 用户 | `~/.claude/settings.json` |

同键高层压低层；两个例外：managed 层允许低层取更严格的值（安全键宽容例外），而 `--settings` 与 `--model` 都越不过 managed 键。给第三方网关部署固定别名映射，官方推荐 `ANTHROPIC_DEFAULT_SONNET_MODEL`／`OPUS`／`HAIKU`／`FABLE` 四件套——不钉住则别名回落内置默认可能滞后，其中 HAIKU 兼管后台轻量任务。另一高频误解：`ANTHROPIC_BASE_URL` 只改变请求发往何处，不改变谁来回答。

OpenCode 同题不同解：顶层 `model` 管主对话模型，标题生成这类轻活的模型在 V2 写 `agents.title.model`（取代 V1 的 `small_model`），自定义网关走 `providers` 下该 provider 的 `settings.baseURL`。可直接抄的最小形状（V2 写法）：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "my-gateway/claude-sonnet-4-5",
  "agents": {
    "title": { "model": "my-gateway/claude-haiku-4-5" }
  },
  "providers": {
    "my-gateway": {
      "name": "My Gateway",
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "http://localhost:11434/v1",
        "apiKey": "{env:ANTHROPIC_API_KEY}"
      },
      "models": {
        "claude-sonnet-4-5": { "name": "Claude Sonnet 4.5" },
        "claude-haiku-4-5": { "name": "Claude Haiku 4.5" }
      }
    }
  }
}
```

预期效果：OpenCode 主对话请求发往本地兼容端点，轻活走 haiku，密钥从环境变量读取永不落盘入库。多供应商怕串台就用 `policies` 里的 `provider.use` 规则显式关停或只放行白名单——多条命中时后一条生效（V2 写法，取代 V1 的 `disabled_providers` / `enabled_providers`）。认证凭据同理住环境变量：`ANTHROPIC_AUTH_TOKEN` 拼成 Bearer 授权头、`ANTHROPIC_API_KEY` 走 X-Api-Key 头、自定义头用 `ANTHROPIC_CUSTOM_HEADERS`（要求 v2.1.227+），离仓库越远越好。怎么验证放对了层：Claude Code 敲 `/status` 一屏看到 provider、base URL、代理；OpenCode 确认配置落位（全局 `~/.config/opencode/opencode.json`，项目级是项目目录下的 `opencode.json(c)` 或 `.opencode/opencode.json(c)`，从当前目录一路查到文件系统根）再对照 schema 校验拼写。

## 长度纪律：每行都是全体会话的注意力税

记忆文件不是免费上下文，每次会话启动都为它付注意力税。官方建议线是每个 CLAUDE.md 文件 200 行以内；更长会吃掉更多上下文、降低遵循度。自动记忆同口味——`MEMORY.md` 只取前 200 行或 25KB 进上下文。超过两百行的内容大概率已进入「写了没人读」区。硬性的文件大小上限本轮快照没覆盖到，以官方为准。

扩张冲动有四个官方出口，按省上下文的效果排序：

1. **按路径触发的规则**：`.claude/rules/` 下带 `paths` frontmatter 的文件，Claude 处理匹配文件时才进上下文。「只跟某个目录有关」的细则搬过去，主文件立刻清爽。
2. **搬进 Skill**：任务级的流程不需要常驻，做成 Skill，触发才加载正文。
3. **claudeMdExcludes 排除**：指定跳过某个记忆文件，封印确定不再生效的历史遗留。
4. **下沉子目录**：模块私有约定就近放，配合懒加载按需付费。

别把 imports 当出口：它能帮你把长文件整理成几块，但不省上下文。

日常自检一条命令：

```bash
# 扫描四层记忆文件行数（macOS/Linux）
for f in ./CLAUDE.md ./.claude/CLAUDE.md ~/.claude/CLAUDE.md \
         "/Library/Application Support/ClaudeCode/CLAUDE.md"; do
  [ -f "$f" ] && printf "%5d 行  %s\n" "$(wc -l < "$f")" "$f"
done
```

预期效果：打印各层已存在文件的行数，任何一格超过 200 就排进下一次清理仪式。

## 四家项目记忆文件对照

把四家放在一起，合并哲学分两派：

| 工具 | 文件名 | 全局位置 | 项目位置 | 合并方式 | 验证加载 | 展开篇目 |
|---|---|---|---|---|---|---|
| Claude Code | `CLAUDE.md`、`CLAUDE.local.md`；仓库有 `AGENTS.md` 时可读它代替 | `~/.claude/CLAUDE.md`（企业策略另有一层） | `./CLAUDE.md` 或 `./.claude/CLAUDE.md` | 发现的全拼接、不覆盖；子目录按需加载 | `/context all` | [claude-code/03-CLAUDE.md](../claude-code/03-CLAUDE.md) |
| Codex | `AGENTS.md`、`AGENTS.override.md`，可配兜底文件名 | `~/.codex/AGENTS.override.md`，没有则 `AGENTS.md`；只取第一个非空文件 | 从项目根走到当前目录，每层最多一个 | 根向下拼接，越近越靠后，覆盖前面的指引 | `codex --ask-for-approval never "Summarize the current instructions."` | [codex/04-AGENTS与记忆.md](../codex/04-AGENTS与记忆.md) |
| OpenCode | `AGENTS.md` | 以官方为准 | 以官方为准 | 以官方为准 | 以官方为准 | [opencode/03-AGENTS.md](../opencode/03-AGENTS.md) |
| Gemini CLI | `GEMINI.md` | 以官方为准 | 以官方为准 | 以官方为准 | 以官方为准 | [gemini-cli/02-GEMINI与记忆.md](../gemini-cli/02-GEMINI与记忆.md) |

OpenCode 和 Gemini CLI 两行只填了文件名：它们的官方页不在本轮资料范围内，加载规则别照另外两家类推，以官方为准，展开见对应篇目。

能对照的两家，差别在「冲突谁来裁决」。Claude Code 是拼接派：同一目录有几份就拼几份，矛盾留给模型任选，所以你必须自己维护一致性。Codex 是覆盖派：每个目录最多取一个文件，顺序是 `AGENTS.override.md`、`AGENTS.md`、兜底文件名，文件存在 `AGENTS.override.md` 时旁边的 `AGENTS.md` 被忽略；项目范围从项目根（通常是 Git 根）走到当前目录，查不到项目根就只看当前目录，找到当前目录就停，所以覆盖文件要放得离专项工作越近越好。

Codex 这边再补四句：

- 空文件跳过；合计大小到 `project_doc_max_bytes`（默认 32 KiB）就停止追加。指令被截断，调大它或把指令拆到嵌套目录。
- 仓库用的是别的文件名（如 `TEAM_GUIDE.md`），在 `~/.codex/config.toml` 里配 `project_doc_fallback_filenames = ["TEAM_GUIDE.md", ".agents.md"]`，然后重启 Codex 或开新命令。
- 每次运行重建指令链（TUI 里通常是每次启动会话一次），没有缓存要清；指令看着旧了，重启。
- `echo $CODEX_HOME` 不是默认值，说明它读的 home 不是你编辑的那个。

想看子目录覆盖是否生效：`codex --cd subdir --ask-for-approval never "Show which instruction files are active."`。

## 踩坑清单

| 症状 | 原因 | 解法 |
|---|---|---|
| 同一套公共规范，你这边生效，同事那边静默失效 | 项目级记忆文件里解析到工作目录之外的导入属外部导入，首次弹审批对话框；一旦拒绝，导入保持禁用且不再弹窗 | 让同事开新会话重新触发审批并接受；或把个人公共包挂到用户级 `~/.claude/CLAUDE.md`，那层不弹窗（Cowork 桌面会话例外） |
| 带空格的路径没被导入 | `@` 后的路径在第一个空格处截断；用引号包住反而不导入 | 每个空格前加反斜杠，别加引号 |
| 主文件不到 200 行，上下文却很满 | imports 不省上下文，被导入文件随 CLAUDE.md 一起加载 | 细则改成带 `paths` 的规则或 Skill |
| 同一件事两条规则打架，Claude 时而听 A 时而听 B | 拼接不覆盖，矛盾时任选 | `/doctor prompt-audit` 找出来；顶层写归属总纲；删掉过期那条 |
| `/doctor prompt-audit` 不可用 | 需要 Claude Code v2.1.283 或更高；审计靠内置的 `/claude-api` skill，它被 `skillOverrides` 或 `disableBundledSkills` 关掉时用不了 | 升级；或恢复该 skill |
| 子目录的 CLAUDE.md 没生效 | 目录级文件只在 Claude 读、写、编辑该子目录里的文件时才加载 | 先让它读一个该目录的文件，或把规则上提 |
| 用 `--add-dir` 加了目录，里面的记忆文件没加载 | 默认不加载附加目录的记忆文件 | 设 `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1` |
| 明明排除了项目配置，项目规则还在 | v2.1.211 之前，按需加载的规则不受 `--setting-sources` 排除 `project` 影响 | 升级 |
| 写了「不要动 X」还是动了 | CLAUDE.md 只是上下文，不是强制配置 | 上 PreToolUse hook |
| worktree 里个人配置丢了 | 被 gitignore 的 `CLAUDE.local.md` 只存在于创建它的那个 worktree | 改成从主目录导入 |
| Codex：指令被截断 | 合计超过 `project_doc_max_bytes`，默认 32 KiB | 调大该值，或拆到嵌套目录 |
| Codex：冒出不该有的指引 | 目录树上层或 Codex home 下有 `AGENTS.override.md` | 找到并改名或删除 |

## 记忆文件的半年清理仪式

分享一个我坚持下来的习惯：每逢半年度节点（放假前那次最好，心态比较舍得下手），给所有项目的记忆文件做半小时体检，四步——**验尸**，grep 三个特征（TODO、废弃命令、没定义的缩写）；**三连问**，逐条过「这半年真触发过吗？经得起 CI 追问吗？有更合适的层吗？」；**处置**，三问全空就删，个别场景用的下沉 rules 或子目录，仍有效但表述老化的趁手热重写；**留档**，git diff 就是体检报告。本质是把记忆文件当身体而不是日记：日记可以越积越厚，身体指标只会越来越诚实。两次仪式之间忍住别动它，除非规则真的变了——维护得太勤和不维护一样是病。

验尸这一步现在可以交给 `/doctor prompt-audit`。它默认覆盖 CLAUDE.md、CLAUDE.local.md、AGENTS.md，以及 `.claude/` 和 `~/.claude/` 下的 rules、skills、commands、subagents、output styles；专找三类毛病——给旧模型写的指令、引用了已不存在的文件或命令、互相矛盾的文件；给出带修改建议的报告，你让它改才改。只查一处就带路径，例如 `/doctor prompt-audit .claude/skills/deploy`。

## 终极检验：换个人来接手

收口是一个思想实验：新同事（或全新 agent 会话）拿这份文件干半天活，是否不再犯你踩过的坑？还会犯——不是他笨，是你没写完，找到他跌倒的那步回去补一条可验证条款；没用上——你在描述理想国而非标记陷阱，回炉对照表；既避坑又能十分钟说出「这项目最大的三个雷」——文件毕业。它骗不了人：记忆文件的价值恰好等于替新人省下的学费。

## 延伸阅读

本篇讲设计原则；四层加载顺序、imports 字段细节、settings 与环境变量的拆解在另外几篇：

- Claude Code：[claude-code/03-CLAUDE.md](../claude-code/03-CLAUDE.md)（含手绘层级图）
- Claude Code 的设置层：[claude-code/14-设置与权限](../claude-code/14-设置与权限.md)
- OpenCode：[opencode/03-AGENTS.md](../opencode/03-AGENTS.md)
- Agent 自己的记忆系统怎么设计：[agent开发/03-记忆与状态管理](../agent开发/03-记忆与状态管理.md)
- 把规矩写成可机检的提示词：[03-结构化提示词模式](./03-结构化提示词模式.md)

## 参考来源

- Claude Code · Memory：https://code.claude.com/docs/en/memory （2026-11-24 复核）
- Anthropic · Agent Skills 概览：https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview （2026-11-24 复核）
- Anthropic · Skill authoring best practices：https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices （2026-11-24 复核）
- OpenAI Codex · Custom instructions with AGENTS.md：https://learn.chatgpt.com/docs/agent-configuration/agents-md （2026-11-24 复核）
- Claude Code · Settings：https://code.claude.com/docs/en/settings （2026-08-27）
- Claude Code · Model configuration：https://code.claude.com/docs/en/model-config （2026-08-27）
- Claude Code · Environment variables：https://code.claude.com/docs/en/env-vars （2026-08-27）
- Claude Code · Third-party integrations：https://code.claude.com/docs/en/third-party-integrations （2026-08-27）
- OpenCode · Providers：https://opencode.ai/docs/providers/ （2026-08-27）
- OpenCode · Configuration：https://opencode.ai/docs/config/ （2026-08-27）

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
