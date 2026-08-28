# 02 CLAUDE.md 与记忆设计

> 对照本篇各官方来源核实于 2026-08-27；工具更新较快，遇不一致以官方为准。

前面几篇聊「一句话怎么说」，这一篇聊「会话开始之前，AI 已经知道了什么」。CLAUDE.md、AGENTS.md 这类记忆文件，是把你的经验一次性预装进每个会话的唯一通道，也是全目录里投入产出比最高的一件事：配置几十行，受益的是此后成百上千次对话。但它人人都会建，大多数死于三种形态：**没人维护的死文档**、**大而无当的要求堆**（“代码要优雅”“注释要清晰”）、**只有作者自己看得懂的黑话**——目标是把它设计成真正在干活的配置，而不是许愿池。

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

八条全是形容词，零条是带宾语带地点的动词。治法见下一节的改写对照表。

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

## 让每条规则经得起 CI 追问

核心检验一句话：**想象一条 CI lint 能不能自动检查它**。「使用 TypeScript 严格模式并在提交前跑通测试」是规则，「写出高质量代码」是祈祷。推论同样实用：写不成检查项的需求，降级为例外说明或直接删掉——它们多半本来就不可执行。把最常见的一批许愿式条款逐条重写：

| 许愿式原文 | 病因 | 可检查条款 | 怎么验证 |
|---|---|---|---|
| 「追求优雅、简洁、可维护」 | 无判定标准 | 开启 TypeScript strict 等价的最大严格档；lint 零告警才准合并 | CI 跑 lint 与类型检查，红绿即裁决 |
| 「注释要清晰完整」 | 无法量化 | 每个导出函数都有说明用途、参数、返回值的注释 | 缺失注释类静态规则扫差集 |
| 「安全意识时刻在线」 | 没有边界 | 仓库不得出现密钥字面量；`.env` 一律不入库 | 提交前钩子做密钥模式扫描 |
| 「性能要好不要卡顿」 | 缺指标缺场景 | 列表页首屏接口 P95 响应不超过 500ms | 压测报告或监控面板对照阈值 |
| 「异常处理要周全」 | 不可枚举 | 禁止空 catch；捕获后必须重抛或记日志返回统一错误码 | 静态规则一键翻出违例 |

规律在最后一列：验证方式填不出来，说明条款还没成形，回删除那一档。自觉之外再加机器体检，十行 Python 先扫一遍祈祷词：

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

层级本质是作用域从宽到窄的地形图，按官方加载顺序（宽到窄）画出：

![记忆四层作用域](../assets/memory-4layer-scope.png)

*图：记忆四层作用域——企业策略最宽、目录级最窄，自上而下加载。*

| 层级 | 位置示例 | 适合放什么 |
|---|---|---|
| 企业策略 | macOS 下 `/Library/Application Support/ClaudeCode/CLAUDE.md` | 公司强制红线，IT 统一下发 |
| 用户级 | `~/.claude/CLAUDE.md` | 你的跨项目个人习惯 |
| 项目级 | `./CLAUDE.md` 或 `./.claude/CLAUDE.md` | 本仓库所有人都要守的约定 |
| 目录级 | 子目录里的 CLAUDE.md | 只跟某模块有关的事：该服务的启动方式、私有脚本 |

Linux 与 Windows 的企业策略路径以官方 Memory 页为准。两条工程含义值得背下来。其一，**上层放共性，下层放个性**：团队纪律放上层全局生效，某服务的特殊端口、脚本下沉到自己的子目录就近覆盖，离开那个目录就没有这份负担——子目录文件是懒加载的，读到相关文件才注入，不占全局预算。这与配置系统的 override 思路完全同构。其二注意机制差异：记忆文件之间**互不覆盖、由根向下拼接**进上下文，不是替换关系；拼接意味着冲突会共存而不裁决，所以顶层要有一条总纲声明归属，比如「与项目级冲突时以项目级为准」。分不清叠加与覆盖，就会写出自相矛盾却永远没人发现的层级。settings 那边才是真正的抢占逻辑，见下文对照表。

另有个个人补丁位：项目根下的 `CLAUDE.local.md`，给你对单个项目的私人调整，官方明确要求自行加入 gitignore——共享与个人分离这条哲学，在这里又出现了一次。

## 公共规范抽成包，一套规则处处生效

规则变多后的第二个痛点：五个项目五份拷贝，改一处忘四处。解法是把稳定公共规范抽成独立仓库，用 @ 导入语法（@path 逐文件引用）按需引入，单点维护、处处生效。组合形状如下：

```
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

- 写法就是一行文本 `@路径/to/file.md`，相对与绝对均可；相对路径相对**所在文件**解析，不是相对启动目录。
- 递归导入最深四跳，链式组织规范时要数跳数。
- 解析器跳过行内代码与围栏代码块——文中讨论这个语法本身时用反引号包起来就不会误导入。
- 引向工作目录之外的文件属外部 import：项目级文件首次遇到弹审批对话框，拒绝后保持禁用。这是团队协作最安静的翻车点——你这边好使，同事那边静默失效。
- 引用放用户级 `~/.claude/CLAUDE.md` 一般免对话框信任，个人公共包挂这层最顺滑。
- 双工具党：想让 OpenCode 的 AGENTS.md 内容同时被 Claude Code 读到，需在记忆文件里显式 `@AGENTS.md` 导入。

怎么验证：新会话开场让 AI 复述「当前生效的协作约定有哪些、分别来自哪个文件」。同时记住配置资产化的铁前提——走版本管理与评审（它是仓库资产不是草稿），但**密钥不许进**：OpenCode 用 `{env:ANTHROPIC_API_KEY}` 或 `{file:~/.secrets/openai-key}` 占位注入，Anthropic 直连靠环境变量家族，宁可引不到，不可带钥匙进门。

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

OpenCode 同题不同解：顶层 `model` 与 `small_model` 两键分工（small_model 干标题生成这类轻活），自定义网关走 provider 的 `options.baseURL`。可直接抄的最小形状：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "anthropic/claude-sonnet-4-5",
  "small_model": "anthropic/claude-haiku-4-5",
  "provider": {
    "my-gateway": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "My Gateway",
      "options": {
        "baseURL": "http://localhost:11434/v1",
        "apiKey": "{env:ANTHROPIC_API_KEY}"
      }
    }
  }
}
```

预期效果：OpenCode 主对话请求发往本地兼容端点，轻活走 haiku，密钥从环境变量读取永不落盘入库。多供应商怕串台就用 `disabled_providers` 显式关停——它与白名单同设时前者优先。认证凭据同理住环境变量：`ANTHROPIC_AUTH_TOKEN` 拼成 Bearer 授权头、`ANTHROPIC_API_KEY` 走 X-Api-Key 头、自定义头用 `ANTHROPIC_CUSTOM_HEADERS`（要求 v2.1.227+），离仓库越远越好。怎么验证放对了层：Claude Code 敲 `/status` 一屏看到 provider、base URL、代理；OpenCode 确认配置落位（全局 `~/.config/opencode/opencode.json`，项目级放在仓库根向上最近的 Git 目录）再对照 schema 校验拼写。

## 长度纪律：每行都是全体会话的注意力税

记忆文件不是免费上下文，每次会话启动都为它付注意力税。官方建议线是单文件 200 行以内、上限 4 MiB；自动记忆同口味——MEMORY.md 只取前 200 行或 25KB 进上下文。超过两百行的内容大概率已进入「写了没人读」区。扩张冲动有三个官方出口：

1. **rules 目录分流**：`.claude/rules/` 下的文件支持 frontmatter 声明路径触发条件，命中才进上下文；「只跟某个目录有关」的细则搬过去，主文件立刻清爽。
2. **claudeMdExcludes 排除**：指定排除某个记忆文件，封印确定不再生效的历史遗留。
3. **下沉子目录**：模块私有约定就近放，配合懒加载按需付费。

日常自检一条命令：

```bash
# 扫描四层记忆文件行数（macOS/Linux）
for f in ./CLAUDE.md ./.claude/CLAUDE.md ~/.claude/CLAUDE.md \
         "/Library/Application Support/ClaudeCode/CLAUDE.md"; do
  [ -f "$f" ] && printf "%5d 行  %s\n" "$(wc -l < "$f")" "$f"
done
```

预期效果：打印各层已存在文件的行数，任何一格超过 200 就排进下一次清理仪式。

## 记忆文件的半年清理仪式

分享一个我坚持下来的习惯：每逢半年度节点（放假前那次最好，心态比较舍得下手），给所有项目的记忆文件做半小时体检，四步——**验尸**，grep 三个特征（TODO、废弃命令、没定义的缩写）；**三连问**，逐条过「这半年真触发过吗？经得起 CI 追问吗？有更合适的层吗？」；**处置**，三问全空就删，个别场景用的下沉 rules 或子目录，仍有效但表述老化的趁手热重写；**留档**，git diff 就是体检报告。本质是把记忆文件当身体而不是日记：日记可以越积越厚，身体指标只会越来越诚实。两次仪式之间忍住别动它，除非规则真的变了——维护得太勤和不维护一样是病。

## 终极检验：换个人来接手

收口是一个思想实验：新同事（或全新 agent 会话）拿这份文件干半天活，是否不再犯你踩过的坑？还会犯——不是他笨，是你没写完，找到他跌倒的那步回去补一条可验证条款；没用上——你在描述理想国而非标记陷阱，回炉对照表；既避坑又能十分钟说出「这项目最大的三个雷」——文件毕业。它骗不了人：记忆文件的价值恰好等于替新人省下的学费。

## 配置事实速查

本篇讲设计原则；四层加载顺序、imports 字段细节、settings 与环境变量的拆解在同目录另外两篇：

- Claude Code：[claude-code/03-CLAUDE.md](../claude-code/03-CLAUDE.md)（含手绘层级图）
- OpenCode：[opencode/03-AGENTS.md](../opencode/03-AGENTS.md)

## 官方源

- Claude Code · Memory：https://code.claude.com/docs/en/memory
- Claude Code · Settings：https://code.claude.com/docs/en/settings
- Claude Code · Model configuration：https://code.claude.com/docs/en/model-config
- Claude Code · Environment variables：https://code.claude.com/docs/en/env-vars
- Claude Code · Third-party integrations：https://code.claude.com/docs/en/third-party-integrations
- OpenCode · Providers：https://opencode.ai/docs/providers/
- OpenCode · Configuration：https://opencode.ai/docs/config/

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
