# ChatGPT Work 与 dots：Codex 之外的委派方式，以及常驻 Agent 的上手、管控与记忆

> 对照 OpenAI 官方文档（[Get started with ChatGPT Work](https://learn.chatgpt.com/docs/get-started-with-work)、[Long-running work](https://learn.chatgpt.com/docs/long-running-work)、[Meet dots](https://learn.chatgpt.com/docs/dots)、[Model selection](https://learn.chatgpt.com/docs/model-selection)、[Pricing](https://learn.chatgpt.com/docs/pricing) 等）核实，核实日期 **2026-11-24**；版本以官方为准。

一本讲 Codex 的书，为什么要留一章给 ChatGPT Work 和 dots？因为三者已经绑在一起。官方明确：Work 和 Codex 共享核心执行、隔离和权限机制，落在同一份 ChatGPT Business 或 Enterprise 协议的安全边界内；两者共享定价、credits 和用量上限；dots 可以把一部分工作分派给 Work 或 Codex。只要在团队里用 Codex，迟早要回答一个问题：这活该交给 Chat、Work、Codex，还是 dots。

这篇按委派的「时长」组织：一次性的活（Work），要跑很久的活（长任务与 Goal 模式），一直在后台的活（dots 与 Team Tasks），最后是模型、套餐，以及与 loop 工程的衔接。

## 一、Chat、Work、Codex：三者分工

官方的分工一句话说得完：

| 选 | 当你想要 | 例子 |
|---|---|---|
| Chat | 和 ChatGPT 一起把一件事想清楚 | 提问、搜网页、头脑风暴、起草消息、比较选项 |
| ChatGPT Work | 定义一个结果，拿到可审阅的产出 | 做一版演示、分析文件、起草报告、排项目计划 |
| Codex | 用开发者工具，看技术细节 | 调试代码、跑测试、审 PR、实现功能 |

Work 和 Codex 的关系，官方的说法是核心能力相同，Work 的体验为日常工作而设计。之前拿 Codex 干非编码的活，可以继续留在 Codex，也可以换到 Work。

我的判断标准更粗：产出是给人看的（文档、表格、演示、结论），用 Work；产出是给机器验的（代码、测试、PR），用 Codex；只想把事情聊清楚，用 Chat。在 Codex 里想快速问一句，指向 **New chat**，有 **Quick chat** 选项的话选它。

**Work 能做的九类事**：

| 能力 | 内容 |
|---|---|
| 调研与分析 | 搜网页、浏览网站、比较来源、读文件、分析数据、总结发现 |
| 用你的文件和工具 | 上传的文件、projects、memories、ChatGPT Library、已安装的插件 |
| 做成品文件 | 文档、演示、表格、PDF，可以审阅、要求修改、下载 |
| 视觉与交互作品 | 生成或编辑图片，做交互式可视化，用 Sites 搭网站和应用 |
| 跨网站和应用 | 浏览器；桌面应用里还可用浏览器扩展、Computer Use、appshots（视可用性） |
| 跑代码、审技术工作 | 运行代码和 shell 命令、分析数据、检查文件、审代码、操作所选环境能访问的仓库 |
| 分派与长任务 | 把独立的工作拆给 subagents，跟进进度，让长时间的工作保持运行 |
| 重复的工作流 | scheduled tasks 做周期性工作，skills 复用工作流 |
| 口头交流 | 受支持套餐的桌面应用里，用 ChatGPT Voice 发起工作、查进度、改方向 |

浏览器与 Computer Use 在 Codex 一侧的用法见 [浏览器与 Computer Use](./13-浏览器与Computer-Use.md)。哪些功能对你开放，取决于套餐、平台、地区、推开进度和工作区设置；管理员可以控制 Work、插件、浏览器使用和网络访问的权限。

从想法到可用的结果，四步：

1. 从一个问题、一个想法、零散的笔记、一个文件，或一件要完成的事开始。
2. 让 ChatGPT 解释信息、展开想法、起草内容、调研主题、分析材料，或做点新东西。
3. 补上它需要的上下文和工具：文件、网页搜索、projects、插件。
4. 审结果、纠方向、要修改。第一条 prompt 不用完美，也不需要特殊命令。

**什么活适合交给 Work**，四个特征：

- 用到多个来源、插件、工具或步骤。
- 手工做要花可观的时间。
- 产出你会审阅、修改或复用。
- 需要重复、监控或持续更新。

好的起步任务有三个特点：结果清晰、有几份来源材料、有一个你能审阅的产出。

**描述任务时说清五件事**：要的结果、用哪些来源或插件、遵守什么约束、什么样算好、什么时候停下来等你审阅或批准。

**官方建议先试的三个任务**。

做演示：

```text
Review the attached source materials and create an eight-slide presentation for [audience]. Focus on the main themes, include supporting evidence, and flag anything that needs human review. Return a draft for my review.
```

做对比表格：

```text
Create a spreadsheet comparing the options for [decision]. Use the attached notes and source materials. Include the most important criteria, score each option, flag risks or missing information, and add a summary tab with a recommendation and next steps.
```

设一个周期性更新：

```text
Every Monday morning, review new updates from @Slack and @Google Drive for [project]. Refresh the meeting agenda with decisions, blockers, owners, and open questions. Send me a draft before sharing it.
```

三条的共同点：结果的形态明确（八页演示、带汇总页的表格、刷新后的议程），来源点了名，结尾都留了人工审阅。插件在左导航的 **Customize** > **Plugins** 里装，prompt 里打 `@` 加插件名可以指定工具。

## 二、云端还是本地：任务在哪跑

web 上的 Work 跑在托管云环境里。桌面应用可以选：

| | Cloud | 本地（Work locally） |
|---|---|---|
| 在哪跑 | 隔离的托管环境 | 用你电脑上的文件、应用、浏览器 |
| 关掉桌面应用之后 | 任务可以继续，从 web 或移动端接着看 | 需要电脑在线、保持连接 |
| 能用什么 | 上传的文件、已连接的工具、批准的网站 | 本机文件与应用 |
| 什么时候有 | web 上只有这一种；桌面应用里可选 | 桌面应用，账号或工作区启用后 |

**带本地电脑访问的 Work Cloud** 是第三种形态：云来协调任务，需要本机文件或工具的步骤落到你在线的电脑上跑。前提是工作区给了你 Work Cloud 和本地电脑访问。在各设备用同一个账号、同一个工作区登录，在 composer 里选 **Cloud** 开新任务，就能在桌面、手机、web 之间续同一个对话。官方的例子：在笔记本上对一个批准过的文件夹发起任务，然后在手机上审结果；电脑保持在线，供需要它上面文件或工具的步骤使用。Enterprise 工作区保留原有的 Local / Cloud 选择器和默认值。

四条边界，出问题时先对号：

- 工作区启用本地电脑访问之前建的旧任务保持原模式，项目里的任务也一样。
- 一轮开始时电脑不在线，符合条件的任务可以在云容器里继续；但容器用不了电脑上的文件和工具，也不执行本地的执行要求。正在跑的一轮不能从本地切到云端。
- 关掉本地电脑访问会打断正在跑的轮次。还有 Work 权限的话，在原来的云对话里发条新消息可以继续，只是没有本地文件。
- 没有这个能力的，需要电脑的任务选 **Local**，不需要的（比如定时查网站）选 **Cloud**。

ChatGPT 会展示进度，需要信息或批准时暂停。影响大的动作，批准前先看清楚；最终结果，用之前、分享之前先核对。

两个要纠正的直觉。其一，「本地执行」不等于对话和任务上下文只留在设备上，数据与设备边界以官方的 Work local security 说明为准。其二，云环境不会自动继承你电脑的文件、应用、浏览器会话或网络访问；上传、项目来源、已授权的连接应用是另外几条供信息的路。

管理员一侧要做的事：审过所需的 Work 权限和 Agent Security 里的云策略之后，由 workspace owner 开启 **Allow local computer access**，它嵌在 Work Cloud 之下，并给目标用户启用 Work Cloud；不需要为此开启 **Use Codex locally on the ChatGPT desktop app**。开启之后用户必须把桌面应用更新到最新版本才生效。要关掉之前，先看官方给受影响用户的说明，再动手。

**企业要求落在哪一层**，官方给了三条边界：

| 边界 | 内容 |
|---|---|
| 企业要求 | 对带本地访问的 Work 和 dots，受支持的 Global 策略在托管策略开启时经共享的云编排器生效；已连接电脑上的执行由本地的 `requirements.toml` 管。Work cloud 容器和 dots 云电脑用自己的执行配置与要求，不走其它执行器用的那套托管环境 bundle，本地限制不会自动套上去 |
| 本地执行 | MDM 和遗留的受管设备要求排在 Agent Security 之上，设备上的系统 requirements 文件排在 Agent Security 之下 |
| 企业 hooks | 先确认哪些 hook 会在云编排下运行；铺开前验证回调投递、失败行为，以及你依赖的那些事件的审计覆盖 |

所以要先看云能力权限，再把本地执行和云端执行分开测。编排器控制（审批、网页搜索）留在 Global，有专门控件的用 **Allowed approval policies** 和 **Allowed web search modes**，其余受支持的字段走 TOML。

还有一句官方说明，省得你白找：本地电脑访问不改变 Codex 的配置行为，也不会把 Work 的历史和 Codex 的历史合在一起。整体管控地图见 [企业管控与网关](./12-企业管控与网关.md)。

## 三、长任务：清晰的结果与完成判据

多步的工作，给三样东西：清晰的结果、约束、完成的定义。相关工作留在同一个聊天里，ChatGPT 才能用同一份上下文决定下一步、判断什么时候算完。

### 3.1 Goal 模式

桌面应用、Codex CLI、IDE 扩展里输入 `/goal`。目标文本同时是第一条 prompt 和任务的完成判据。

结果还不清楚，先用 `/plan`：让 ChatGPT 采访你、找出约束，把结果整理成带可度量成功判据的目标，再用 `/goal` 启动精炼后的目标。

web 上没有 `/goal`。直接在 Work 的 prompt 里写结果、约束和审阅标准，之后在同一个 web 聊天里补上下文、改约束、要状态。

### 3.2 完成的定义怎么写

| 要素 | 写什么 |
|---|---|
| Outcome | 描述你要的结果，不只是要它做的动作 |
| Constraints | 必用的工具、边界、兼容性要求、要避开的做法 |
| Verification | 证明工作完成的测试、度量或审阅标准 |

官方的例子：

```text
Migrate this codebase from JavaScript to TypeScript. Preserve existing behavior,
compile in strict mode without explicit `any` types, and make the full test suite pass.
```

三行分别对应：结果（迁到 TypeScript，行为不变）、约束（严格模式、不用显式 `any`）、验证（全量测试通过）。验证项要写成能核对的形式，「代码质量要好」这种不算完成判据。

### 3.3 跑起来之后怎么操控

| 端 | 怎么操控 |
|---|---|
| 桌面应用 | composer 上方的目标进度条可以暂停、恢复、编辑、清除目标；运行中直接发消息，补充上下文或调整约束 |
| web | 同一个聊天里继续；独立、可并行的任务另开聊天 |
| CLI | 同一个交互会话里发消息；要它先总结进度再继续 |
| IDE 扩展 | 同一个 IDE 聊天里继续；目标运行期间保持工作区可用 |

要状态回顾或解释、又不想打断主聊天，用旁支聊天。要断网之前先暂停，回来再恢复。

**启动目标不会放宽权限**。它沿用同一套沙箱和审批策略（见[沙箱、审批与安全](./08-沙箱审批与安全.md)），需要决策时就停下等。配了自动审批复核的话，由独立的复核者评估符合条件的请求，边界不变。所以「跑着跑着停了」，先去看它是不是在等你审批，别急着当它卡死。

### 3.4 并行

每个聊天有自己的上下文、消息、结果和目标，可以并发。但别让两个聊天改同一批文件：并行写代码，用 git worktree 给每个聊天独立的检出；web 上则是别让两个任务对同一个已连接来源有写权限。

本地跑长任务，在设置里打开 **Prevent sleep while running**，让 Mac 不休眠；用 Pets 或系统通知知道聊天何时需要输入、何时可以审阅。

## 四、Projects 与聊天

| 端 | 项目是什么 | 怎么工作 |
|---|---|---|
| 桌面应用 | **Projects** 视图里有两类：ChatGPT 项目（带着项目文件和上下文）和本地项目（连接你电脑上的一个或多个文件夹） | 每个独立结果开一个聊天；项目负责把相关工作组织在一起 |
| web | 把相关聊天、文件、指令和来源放在一起；同一个项目里，Chat 和 Work 发起的聊天都有 | **Chats** 列项目聊天，**Sources** 放上传文件和已连接的上下文；项目指令对其下所有聊天生效 |
| CLI | 启动 `codex` 的目录就是聊天的项目 | 用 `--cd <directory>`（`-C`）显式指定；CLI 不暴露 ChatGPT 的 Projects 视图 |
| IDE 扩展 | IDE 打开的文件夹或工作区 | 多根工作区里选工作区根；同样不暴露 Projects 视图 |

**什么时候建项目**：工作会持续一段时间、会产出不止一份结果、或依赖同一批文件和来源。自包含、不需要共享上下文的活，直接开聊天。

web 上的 ChatGPT 项目不能直接访问你电脑上的文件夹，要它用的来源得先上传或连接。CLI 的项目只是一个目录，所以：`/new` 为每个独立结果开新聊天；`/resume`（Codex 开着时）或 `codex resume` 续已保存的聊天。聊天保留自己的记录和工作目录，Codex 读的却是当前工作树里的文件。持久的项目指引放 `AGENTS.md` 或入库的文档，将来的聊天才看得到（见 [AGENTS 与记忆](./04-AGENTS与记忆.md)）。

**整理**：置顶项目、置顶经常回来的聊天；用描述结果的短标题重命名（如「Q3 launch brief」）；搜索项目和历史聊天，web 用 `Cmd`/`Ctrl`+`K`，桌面应用的 **Search chats** 没有默认快捷键，可在 **Settings > Keyboard Shortcuts** 里设；做完就归档，项目的菜单里可以 **Archive chats** 批量归档。

置顶只改变侧栏位置，不增加上下文，也不改变 ChatGPT 能访问什么。归档的恢复入口：桌面应用在 **Settings > Archived chats**，web 在 **Settings > Data Controls > Archived chats**。

## 五、与 Agent 协作的通用方法

Agent 由三样东西组成：解释任务、规划下一步的**模型**；获取信息或采取行动的**工具**；划定边界、引导工作的**护栏与人的监督**。

从聊天到委派，变的是你交出去多少「下一步规划」：

| 变化 | 和 AI 聊天 | 委派给 Agent |
|---|---|---|
| 怎么开始 | 提问，或一起推演一个想法 | 描述结果、相关上下文和边界 |
| 接下来发生什么 | 通常你用下一条消息引导 | Agent 可以自己选择并执行若干步 |
| 你拿到什么 | 可以用、可以质疑或改进的回复 | 待审阅的工作，附带结果、问题或阻碍 |
| 你的角色 | 引导对话、检查回复 | 定方向、审进度、决定怎么用结果 |

两者有重叠：Chat 也能用工具，你也能用对话去引导 Agent。它们是与 AI 共事的两种模式，不是两个割裂的界面。

把活交给同事时，一份好交接会说清结果、给足上下文、讲明哪些决定他能自己做、什么时候回来找你。对 Agent 一样。但类比到这里为止：Agent 没有同事对你组织的切身体验，也不为结果负责。同事本来就知道的背景，你得讲出来；工作能不能用，最后由你判断。你交出去的执行越多，挑值得做的事、补上缺的上下文、认出好结果，就越成为你工作的重心。

OpenAI 把带 Agent 能力的产品面分成四块，各管一类活：

| 产品或功能 | 接什么活 | 你的关注点 |
|---|---|---|
| ChatGPT Work | 跨文件、来源、工具的多步任务，产出可审阅、可修改的交付物 | 定义完成结果、允许的动作、审阅点 |
| dots | 跨工具和项目的持续性个人协助，把结果和需要你拍板的决定带回来；正在向符合条件的账号推开 | 设优先级、有用的更新、边界和停止条件 |
| Codex Cloud | 在云环境里看代码、改代码、跑命令或测试的软件工作（见 [Cloud 与自动化](./09-Cloud与自动化.md)） | 说明预期行为、检查改动、验证检查项 |
| OpenAI developer tools | 用 OpenAI 的 API 和 Agents SDK 自建的 Agent | 把权限、评测、监控、人工审阅设计进应用 |

它们也会重叠：调研可以是某个大任务的一部分，常驻 Agent 可以协调一个个单独的任务。可用性和支持的动作取决于套餐、地区、工作区设置和已连接的工具。

## 六、提示词要点

短 prompt 往往就够。任务大或重要时，把有用的那几块加上，不必填满每一项，也不必套固定格式：

- **Goal**：要 ChatGPT 做什么。
- **Context**：什么信息或来源有帮助。
- **Output**：要什么格式、长度、详细程度。
- **Boundaries**：什么不能动；什么要避开，或者动手前先问你。

**写结果，不写流程**。过程本身重要才描述过程，否则给它留出搜索、比较、调整方法的空间：

```text
Turn these meeting notes into a short update for the project team.
Put the decisions and next steps first.
```

**上下文只给会改变结果的**，并说清要它从每份来源里取什么。附件用于总结、比较、转换或据此做文件；截图和图示要指出重点区域，别只丢一张图；答案依赖最新信息时要它搜网页，需要核查时要它给来源。有已连接的来源时，指明去哪找、找什么，不必描述每一次搜索：

```text
Use the latest project plan in Drive and relevant decisions and updates from
the project's Slack channel to prepare a status update.
```

已连接的来源需要对应的插件，可用性看套餐和工作区设置。输入框里打 `@` 可以指定插件。跨聊天都要生效的偏好放 **Settings > Personalization** 的 custom instructions，只对当前聊天有意义的细节留在 prompt 里。

**边界只写最要命的一两条**：改错了会让结果不可用，或者你想在影响别人之前先看一眼的地方。官方的四个例子：

- 批准过的日期和预算数字不动。
- 只用给到的来源。缺信息就标出来，不要猜。
- 建议不超出给定的预算。
- 消息只准备成草稿，不发出去。

**说清结果怎么用**，它才知道该多长、多细、怎么组织。比如「做成总监会前能扫一遍的一页纸，决定和下一步放最前面」「做一张计划与实际花费的对照表，差异超过 10% 的标出来」。重要的活，让它交稿前自检一遍，比如确认每个行动项都有负责人和截止日期、标出它无法核实的信息。然后你自己再审一遍，再用、再分享。

**第一条 prompt 不用完美**。看完结果，说清楚要改什么：

```text
Make the opening more direct, keep the evidence, and move the recommendation
above the background section.
```

补一份缺的来源、纠正方向、要另一个方案、调详细程度，都不用从头再来。各家工具在写法上的差异见 [跨厂商提示词适配](../prompt工程/08-跨厂商提示词适配.md)。

**运行中发消息，有两种去向**：

| 方式 | 作用 | 什么时候用 |
|---|---|---|
| Steer | 并入当前这一轮 | 改方向、补一个漏掉的细节、给新信息 |
| Queue | 留到下一轮 | 不该打断当前工作的后续要求 |

桌面应用在 **Settings > General > Follow-up behavior** 设默认行为。排队的消息显示在 composer 上方，可以编辑、排序、发送、删除；那里还会显示临时改用另一种行为的快捷键。Codex CLI 里，Codex 工作时按 `Enter` 是 steer，按 `Tab` 是 queue。

把这些拼起来，一条完整的项目状态更新 prompt：

```text
Prepare a one-page project status update for Monday's leadership meeting. Use
the latest project plan in Drive and relevant decisions and updates from the
project's Slack channel.

Lead with the decisions leadership needs to make and the next steps. Summarize
progress, risks, owners, and due dates. Keep approved dates and budget figures
unchanged. Flag any conflicting or missing information, and don't send or
publish anything.

Before you finish, check that every next step has an owner and due date.
```

它覆盖了 Goal、Context、Output、Boundaries，最后要一次自检，没有把每一步都写出来。

## 七、dots：常驻 Agent

### 7.1 它是什么

你的 dot 是一个 always-on 的 agent，在你的工具和项目之间推着工作往前走。你可以在它干活时继续和它聊，它带着结果或需要你拍板的决定来找你。

它住在云端，有自己的电脑和浏览器，你的电脑关机它也能接着干：调研、分析数据、准备文档、写软件，并带上过往对话和你偏好的相关上下文。给它动力的前沿模型家族在扩充，官方点名的有 GPT-6.1 Terra；一个 dot 的不同部分工作可以调用不同的模型。

和 Work 任务比，差别在「两次对话之间」：

| | Work 任务 | dot |
|---|---|---|
| 生命周期 | 你发起，产出可审阅的结果就结束 | 在对话之间持续跟踪进度，事情变了就跟上 |
| 唤醒 | 你发消息，或定好的计划 | 自己决定何时暂停、何时醒来继续；也可以指定时间或事件 |
| 并行 | subagents | 后台 agent 并行，向它回报，你照常和它聊 |
| 主动性 | 按你的指令 | 可以主动调研已连接的信息、提出下一步建议；调研是只读的 |
| 住哪 | 云环境，或你电脑上的本地执行 | 云端，自带电脑和浏览器；可选连接你的电脑 |

官方的例子：让它帮你张罗团建，有人确认参加它就更新人数，要发询价之前先问你。你交办过一件事，之后带着新信息或新优先级回来就行，不用从头再讲。

### 7.2 上手

三步：

1. 在 ChatGPT 移动应用、桌面应用或桌面浏览器里打开 dots，走完介绍。
2. 起名字、改外观（形状、颜色、眼镜、配饰）。可以先用默认，以后再改。
3. 为它要用的应用连插件，比如邮件、日历、文件。可以跳过，以后再加。

任一设备开始，换个设备还是同一个 dot。手机上设置要用最新版 ChatGPT 移动应用，还可以选择打开 ChatGPT 时直接进 dot 的对话。移动端网页不支持。账号里没有 dots，去看官方 dots 页的 access 一节，它对套餐、地区和工作区有要求。

dot 起初有一个类似 `@你的用户名-dot` 的句柄，改名字后句柄跟着变：给它取名 Alfred，句柄就成了 `@你的用户名-alfred`。

它会自我介绍，并根据手头的上下文提出能帮什么忙；缺信息或缺访问权，它会开口要。它的建议取决于它能拿到的信息，所以插件连得越贴你的工作，它能提的建议才越对路。

第一个任务别把它当成一次性请求。交给它一件需要持续跟踪的事，说清什么重要、来源在哪、哪些决定要你来拍。官方的例子：

```text
Help me keep our offsite on track. Use the plan and venue emails I shared to keep track of decisions, deadlines, and unanswered questions. Let me know when something needs my attention, and draft suggested replies for my review.
```

拆开看，这条 prompt 交代了五件事：

| 部分 | 交代的事 |
|---|---|
| Help me keep our offsite on track | 要它持续负责的结果 |
| Use the plan and venue emails I shared | 来源 |
| keep track of decisions, deadlines, and unanswered questions | 盯什么 |
| Let me know when something needs my attention | 什么情况来找你 |
| draft suggested replies for my review | 只起草，审在你手里 |

看完结果，把漏的细节补给它。它可以把一部分工作分派给 ChatGPT Work 或 Codex；桌面应用里打开 dot 的资料页，选 **Activity**，查看被分派的工作和等待你输入的请求。

### 7.3 连接电脑与应用

三类连接彼此独立：应用（经插件）、消息渠道、你的电脑。连了消息渠道不会自动授予收件箱、其它应用或你电脑的访问权。

**云电脑**。dot 的资料页 **Computers** 下能查看它的云电脑；它提出浏览器接管时，也可以点 **Open computer**。打开不等于你能操作，点 **Take over** 才能用它的鼠标键盘，点 **Return control** 交还。云电脑有自己的文件、软件和浏览器会话，可以在两次使用之间保留状态；你在自己电脑上登录了某网站，不等于你的 dot 也登录了。你从手机发请求，它可以在云端干活，也可以在连着的电脑上协调工作。

**连你自己的电脑**（可选）：

1. 在那台电脑的 ChatGPT 应用里打开 dot 的资料页。
2. 在 **Computers** 下找到当前这台，点 **Allow**。
3. 看完确认信息，点 **Allow access**。

连上之后它能用本机文件、以你已登录浏览器的上下文工作、启动和管理本地 Codex 任务。访问权限跟着同一个 dot 走，你从手机发消息也一样。另一台电脑要连，就在那台电脑上重复这三步。几条规则：

- 它的本地电脑权限，与「把电脑连到 Codex」或「开启 Work Sync」是两回事，单有其中一个都不会让它拿到访问权。
- 连接在任务之间持续。它用电脑时，电脑要保持在线、ChatGPT 应用保持打开。**Offline** 只表示电脑当前不可用，不撤销连接；**Revoke access** 才是移除。
- 独立的任务让它在那台电脑上各开一个线程；每个线程一次只用一台电脑。
- 网站封了云浏览器，可以让它改试你连着的电脑。这可能生成一个单独的本地任务，但不会转移云浏览器的会话，也不保证支持某个本地浏览器。

**连应用**。dot 能用你账号里已安装并启用的受支持插件，例如连 Gmail 找邮件、连 Google Drive 读写文档、连 GitHub 调查 issue 并准备 PR。访问取决于插件的连接账号、权限和运行环境；本地技能需要连接电脑。你现有的 ChatGPT 应用权限对 dot 生效，比如允许读邮件、不允许发邮件。每个要它用的插件都由你安装并连接，再核对连的是哪个账号、允许哪些动作。连接过期了，打开重连请求处理后再继续。

**让它在网站上登录**。网站需要登录时，它会发一个私有表单，你在里面填凭据并完成验证码等验证；表单把信息直接送到远端浏览器，不经过对话。也可以选择自己在网站上登录：以接管模式打开它的浏览器，做完交还控制。

网站会话在注销或过期前可以复用。出现 **Save to Passwords** 提示时，可以选择把登录存下来供以后用。有匹配的已保存登录时，你可以确认使用它，或换一个账号。已保存的登录和当前有效的会话是两回事：有效会话它能直接接着用；复用已保存的登录重新登录，需要你确认。

**它能接的任务**：

| 任务 | 它怎么干 | 前提 |
|---|---|---|
| 新的本地 Work 或 Codex 任务 | 在连着的电脑上创建 | 电脑在线，ChatGPT 应用打开 |
| 已有的本地 Codex 任务 | 在连着的电脑上继续；告诉它是哪个任务、要改什么 | 同上 |
| 新的云端编码任务 | 在 Codex cloud 环境里创建 | 环境要先在 Codex 里建好，含仓库和 setup 配置；你的电脑可以离线 |
| 它自己建的任务 | 用任务原本的电脑或云环境查结果、追加指令 | 打开任务能看到工作在哪跑，也可以直接下指令 |

换 dot 选中的电脑不会把已有任务挪过去。

新任务会从 dot 那里拿到为这件事准备的指令和上下文，但它有自己的对话，不会自动继承你和 dot 的全部历史；连了电脑也不等于它能看你在各个应用里的所有对话。

**标注**。浏览器和文件标注正在 ChatGPT 桌面应用向 Pro、Business Premium 和 Enterprise 推开，用来告诉 dot 你要它处理页面或文件的哪一部分。浏览器页面：用应用内浏览器工具栏里的标注工具选中要讨论的部分，加评论，发给 dot。文件：在自己的 dot 里打开 PDF、文档、演示或表格，选中要讨论的部分，加评论，点文件查看器里的 **Send**。

### 7.4 消息渠道

你在哪里和它说话，不改变它是谁：换渠道不会生成新的 dot，也不重置它的记忆。但各渠道可见的对话是分开的，Slack 里只显示在那里交换的消息，不会镜像别的渠道；它可以跨渠道使用相关上下文，把私聊里的信息分享给别人之前，会先确认你允许了。

| 渠道 | 能做什么 | 注意 |
|---|---|---|
| ChatGPT | 移动应用、桌面应用、桌面浏览器里发消息 | 移动端网页不支持 |
| 语音 | 对话里点电话按钮，桌面应用也可以在资料页点 **Call**；通话中可以打字，它也可以给你发进度或提问 | 挂断只结束语音，已交派的工作继续；它主动打来的电话计划在发布后推出 |
| Slack | 私聊，或把它加进频道后在 thread 里 @ 它 | 默认只回应你，可以指示它和别人互动 |
| iOS | 通知里长按回复；分享照片和其它应用的内容到 dot；主屏幕小组件；Apple 快捷指令 | 需要 dot 访问权限 |
| 短信 | iMessage 或 Android 上的 RCS，一对一 | 正在向美国地区的 ChatGPT Pro 用户 beta 推出 |

**给更新分渠道**。告诉它哪类更新发到哪里，比如日常进度留在 ChatGPT，需要你拍板的决定发到 Slack。哪些变化值得打扰你（比如截止日期有风险）也要说。你的 dot 会根据对话里的上下文自己选渠道找你，也可以要求它固定用某个渠道。

**Slack 监控要明说**。把 dot 拉进频道本身不会开始监控。要告诉它盯哪些频道、哪些事件、什么时候通知你，并让它确认它建了什么。在频道里，它可能会先私聊问你愿意分享什么，再回复频道。

**iOS 小组件与快捷指令**（随 ChatGPT for iOS 1.2026.279 推出）。**Your dot** 小组件显示 dot 的名字和外观，点一下打开对话、输入框就绪。长按小组件，选 **Edit Widget**，打开 **Show shortcut buttons**（默认关闭）可以加消息和通话按钮。添加小组件不会让没有 dot 访问权的账号获得访问权。

Apple 快捷指令 app 里有一个 **Open your dot** 动作，**Mode** 三选一：

| Mode | 作用 |
|---|---|
| **Messaging** | 打开 dot 的对话，准备打字。默认值 |
| **Dictation** | 开始语音转文字，输入一条发给 dot 的消息 |
| **Call** | 发起语音通话，或回到进行中的通话 |

通话进行中不能用 Dictation。动作会打开 ChatGPT 并要求认证；换了账号、保存的快捷指令提示 dot 不可用，登录拥有它的那个账号。

**短信**。在 dot 的资料页选 **Texting**，填手机号并验证，收到后存下它的联系人卡片。iMessage 要从验证过的号码发出，Android 在短信应用里启用 RCS。可以发文字、照片和语音；需要审批时，它会发一个链接让你去 ChatGPT 里审。

它只能给你发短信，你也只能给你的 dot 发；建短信渠道不会让它或 OpenAI 看到你其它的短信对话。群聊、电话、FaceTime 走短信渠道目前不支持，通话请在 ChatGPT 里进行。

### 7.5 管控与权限

内置的安全机制、你已有的应用权限、自动审批检查，从一开始就生效。你可以查看进行中的工作、追加指令、设置可选的自定义规则。

**先会看 Activity**。桌面应用里打开 dot 的资料页，选 **Activity**，点开一个任务看进度、文件和结果，包括后台在进行的工作。它在等决定、应用连接、登录或审批，打开请求回应即可，工作可以继续，你也能顺势改方向。**Scheduled** 里看它的周期性任务，核对指令、时间和投递目的地。

**动作复核怎么运转**。dot 要执行可能影响你账号或分享信息的动作之前，自动复核会对照你的指令、权限、自定义规则和内置的安全要求，结论是三种之一：

| 结论 | 含义 |
|---|---|
| 可以继续 | 动作落在你给的指令和权限之内 |
| 需要你批准 | 动作需要你点头才能做 |
| 必须你亲手做 | 有些步骤不让 agent 代做，比如改密码 |

所以给持续性指令要带清楚的范围：谁可以参与、发生什么、什么时候。让它起草回复不等于允许它发送。一条具体指令可以覆盖该范围内将来的动作；范围之外的动作需要另外的决定。用了 Wallet 的话，每笔支付都要你用生物识别审过、批准。

**主动调研是只读的**。它会去你连接的应用里找能帮上忙的地方，并留私有笔记，但调研用的工具不能发消息、不能改应用内容、不能控制你的浏览器或电脑。后续动作走同样的权限和安全要求。

**自定义指令**只属于这个 dot，和你的 ChatGPT custom instructions 是分开的，用来定它怎么工作：写作风格、多久向你汇报一次、动手前什么时候先问。直接在聊天里告诉它要长期记住什么，比如：「完成任务后，链接到结果，并告诉我哪里需要我关注。」以后也可以让它更新。移动端有 **Behavior** 时这样改：

1. 打开侧栏，选 **Customize** > **Behavior**。
2. 看到 ChatGPT 和你的 dot 两个标签，选 dot 的名字。
3. 在 **How [名字] handles tasks** 下填写偏好。
4. 点对勾保存。

移动应用没有 **Behavior**，就更新应用，或在桌面、网页的聊天里改。

**自定义规则**是可选的，针对具体的持续性边界。先在对话里把指令说清楚，不必给每个审批都建规则。入口有两处：桌面和 web 在 **Settings** > **Personalization** 的 **Permissions** 下选 **Custom rules**；iOS 和 Android 在侧栏 **Customize** > **Custom rules**（**Behavior** 不可用时出现这个选项）。点 **Add**，描述动作，选处理方式，点 **Add rule**：

| 规则 | 意图 |
|---|---|
| Take action without asking | 不询问，直接执行指定动作 |
| Take action when you say so | 你明确要求时才做；否则动手前立刻询问 |
| Ask before taking action | 执行前先征得同意 |
| Hand off to you | 请你自己来做 |

比如给「给客户发消息」选 **Ask before taking action**，给「删除共享项目文件」选 **Hand off to you**。写作风格、更新频率这类偏好放对话或自定义指令里；自定义规则管的是它什么时候能做某个动作。

**规则的边界**，四句记牢：

- 保存的规则只对同一账号下的这个 dot 生效。
- 它们是 dot 努力遵循的指令，它也可能犯错。
- 规则不授予应用或电脑访问权，不覆盖内置的安全要求，也不免去必要的确认，比如批准使用已保存的登录。
- 应用动作另由 **Plugin permissions** 管，在规则菜单里点 **Open Plugins** 查看。

工作区禁用了自定义规则时，已保存的规则不生效，也不能编辑。规则用菜单里的选项编辑或删除。

**数据设置**。你的 ChatGPT 数据控制同样适用于与 dot 的合格对话及其工作。OpenAI 不会直接拿主动调研及其私有笔记训练模型；调研得来的信息进了合格对话或任务，就按你的数据设置处理。

**停下来有三种，效果不同**：

| 操作 | 停掉什么 | 不停什么 |
|---|---|---|
| **Pause** | dot 当前的主任务 | 不是所有被分派的任务，也不取消将来的定时运行 |
| 在 **Activity** 里停某个任务 | 那一个被分派的任务 | 其它任务 |
| 在 **Scheduled** 里禁用或删除 | 那个周期性任务 | 正在跑的任务 |

**Resume** 恢复暂停的 dot。停掉工作不会撤销已完成的动作，结束对话或语音通话也不一定会停止已交派的工作。三处要分开检查。

**删除**不可撤销，确认框会说明对话、记忆和周期性任务怎么处理；删之前把要留的结果存好。删除不会撤销它在已连接应用里做的改动，也撤不回已经发给他人的消息。

管理员一侧（工作区权限、安全与治理）见官方的 dots admin guide。它在管控地图上的位置：Agent Security 里受支持的 Global 策略，在托管策略开启时经共享的云编排器对 dots 生效；设备限制照常适用，MDM 排在 Agent Security 之上；dots 的云电脑用自己的执行配置和要求。全局梳理见 [企业管控与网关](./12-企业管控与网关.md)。

### 7.6 任务与记忆

**交办的事**。它可以同时盯不止一件事，在同一个对话里切换任务、补细节、改优先级。除了让它自己决定何时跟进，也可以指定时间或受支持的事件触发。告诉它哪些结果值得更新、哪些决定需要你。

它可以把工作分给并行的后台 agent，由它们向它回报；也可以创建单独的、可见的线程，并发追加指令。新的云线程出现在桌面、web、移动应用里，可以在那里打开、继续引导；本地 Codex 线程在连着的电脑上。

**周期性任务**要写全四项：

- 查什么或更新什么。
- 什么时候跑，含时区和结束日期。
- 哪些变化值得通知。
- 结果送到哪。

官方的例子：

```text
Check the connected planning channel each weekday at 9 AM Pacific for the
next four weeks. Update the project checklist when a deadline changes.
Message me in ChatGPT only if a deadline is at risk or you need a decision.
Confirm the schedule.
```

| 句子 | 交代的事 |
|---|---|
| Check the connected planning channel | 查什么、去哪查 |
| each weekday at 9 AM Pacific for the next four weeks | 时间、时区、结束日期 |
| Update the project checklist when a deadline changes | 什么变化触发什么动作 |
| Message me in ChatGPT only if… | 哪些情况才打扰你、发到哪 |
| Confirm the schedule | 让它回话，确认建对了 |

让它确认保存了什么；**Scheduled** 里可以查看，也可以让它列出、修改、取消。它还能读写你已有的 ChatGPT Work automations：说清要改哪一个，改完让它确认更新。

**事件监控**。已连接的服务支持时，可以让它响应具体事件，比如调查 Slack 频道里的新 bug 报告、准备修复供你审阅。告诉它盯哪些事件、什么时候通知，并让它确认能跟哪些事件。只连上 Slack 或别的来源，不会自动创建监控任务。

**它跑完了不等于做成了**。任务跑完也要看输出和报错：一次完成的运行本身不能证明要的结果已经达成或送达。

**三层上下文，别混为一谈**：

| 层 | 是什么 | 边界 |
|---|---|---|
| 对话上下文 | 当前响应或工作时可用的信息：消息、指令、相关来源、工具和分派工作的结果 | 每次交互拿到的是其中一部分；通话用的上下文可能和后台任务能用的不同 |
| ChatGPT 记忆 | 它起步时就带的、相关的 ChatGPT memory | 你改 ChatGPT 保存记忆的设置，不一定改动它已经记下的笔记 |
| dot 自己的笔记 | 关于你的偏好、决定和进行中工作的记录 | 与 ChatGPT 保存的记忆分开，也不是你说过的每句话的完整记录 |

它可以在你的历史 ChatGPT 对话里检索相关上下文，比如找出之前的一次讨论，把其中的决定用到当前任务。检索到的内容是这次工作的上下文，不等于持久记忆，也不会进入每个任务。记忆在 Agent 系统里的一般设计见 [记忆与状态管理](../agent开发/03-记忆与状态管理.md)。

**跨渠道的连续性**。你在一个渠道说的信息，可以帮助它在另一个渠道工作和回复。但「能用到」不等于「可以披露」：它可以用你私下说的截止日期帮你准备更新，把私下的细节分享到团队频道仍然需要许可。这种连续性只针对你和它的对话；连了电脑，不会让每个应用里的每段对话都对它可见。

### 7.7 权限边界速查

把散在各节的边界收成一张表，出问题先查这里：

| 对象 | 它能碰到什么 | 边界 |
|---|---|---|
| 云电脑 | 自带的文件、软件、浏览器会话，状态可在两次使用之间保留 | 不继承你个人浏览器的登录；部分网站会封云浏览器 |
| 你的电脑 | 连接后可用本地文件、代码、应用，能启停本地 Codex 任务 | 需在线且应用打开；**Offline** 不等于撤销，**Revoke access** 才移除 |
| 应用 | 已安装并启用的受支持插件，按连接账号的权限 | 本地技能需要连接电脑；动作另由 **Plugin permissions** 管 |
| 消息渠道 | 各渠道里与它的消息 | 渠道间的可见对话不镜像；披露私聊内容需要你的许可 |
| 网站 | 远端浏览器里的会话 | 登录走私有表单或接管模式；复用已保存的登录需你确认 |
| 既有对话 | 按需检索相关的过往 ChatGPT 对话 | 连电脑不等于开放各应用里的所有对话；新任务不自动继承全部历史 |
| 钱包 | 用了 Wallet 时的支付 | 每笔都要你用生物识别审过、批准 |

## 八、团队与 Team Tasks

Team 给一群人在 ChatGPT 里一个共享的地方来组织工作和协作。Team Tasks 让成员安排按计划或按事件运行的工作，比如准备每周报告、汇总项目的新进展。

**先分清两个「团队」**：ChatGPT 里的 team，与手动建或经 SCIM 同步的 workspace group 是两回事。团队可以是同一个部门的，也可以是跨职能、共享一个目标的。

**两个权限**，由 workspace owner 通过工作区设置或自定义角色开给目标用户：

| 权限 | 作用 |
|---|---|
| **Create teams** | 建团队必需 |
| **Create and manage team tasks** | 创建或编辑 Team Task 必需 |

官方同一页的概述里把第二个权限写作「Create and manage team automations」，以权限页上的实际名称为准。管理员还可以把 workspace connections 提供给团队。每个团队的服务账号和已配置的连接，决定它的任务用哪些外部账号。

**官方的四个例子**：

| 团队 | 谁在一起 | Team Task |
|---|---|---|
| Product launch | 产品、市场、支持 | 发布 Slack 频道来了新消息时，总结进度、里程碑变化和阻碍 |
| Customer success | 客户经理、客户成功 | 每周一总结上周的客户更新、跟进事项和未决问题 |
| Sales | 销售、方案工程师、客户成功 | 成交时准备 onboarding 简报：目标、承诺、未决问题 |
| Marketing | 项目负责人和贡献者 | 每天早上总结进度、阻碍和临近的截止日期 |

Team Tasks 在云端运行，用的是团队的服务账号和配置好的应用连接。

**和 dot 的任务比**：

| | dot 的任务 | Team Task |
|---|---|---|
| 身份 | 你个人 | 团队的服务账号 |
| 记忆 | 带着相关的 ChatGPT 记忆和自己的笔记 | 不继承任何人的个人记忆、自定义指令、聊天历史 |
| 连接 | 你连的插件和电脑 | 团队的 workspace connection 或 team connection |
| 运行位置 | 云端，或你连着的电脑 | 云端 |
| 模型 | 按 dot 的工作分配 | 选团队可用的模型，可能和你个人的不同 |
| 可见范围 | 你和它之间；对外分享先确认你允许 | 团队成员；以往的运行和生成的文件都可见 |

选哪个，看这件周期性的活是「替你一个人」还是「替一群人」。前者要它记得你的偏好，后者要它不依赖任何一个人。

**两种连接**：workspace connection 用集中管理的账号，团队成员不必各自连账号；team connection 把某个人连好的账号共享给团队。

**开工前的分工**。workspace admin 负责设置并授权批准过的 workspace connections，决定谁可以发现、使用它们，并核对外部账号的数据和动作权限。team owner 建好团队后，在权限允许的范围内选团队需要的连接；排 Team Task 之前，确认每个连接用的是哪个外部账号。

**建团队**：

1. 在目标工作区打开 Settings > Teams，点 **Create team**，填 Name 和可选的 Description，点 **Create**。
2. 邀请同事前，先看清以往运行记录和生成文件的访问范围：单个任务和运行不能单独限制访问。点 **Invite**，按姓名或邮箱搜，点 **Add member** 或 **Add members**。成员可以邀请同事、移除非 owner 成员；同工作区的加入链接不需要 owner 批准。
3. 加团队需要的连接。选一个你有权使用的，核对它的数据和动作权限，无人值守的工作要先把必要的登录做完。团队 owner 的身份不等于 workspace admin 权限。

**建 Team Task**：

1. 打开 **Scheduled** > **+ New Task**，打开 **Team toggle**，选拥有这个任务的团队。
2. 选 **Trigger**：**Schedule** 核对时间和时区；事件触发核对条件和所需连接。
3. 在 **Instructions** 里写目标和预期产出，包含成功判据和护栏，链接任务专属的来源；团队有指定的 Space 的话，看一下共享指令。
4. 过一遍 **Plugins** 和 **Advanced**（含 **Model**），选团队可用的模型。点 **Create**。
5. 点 **Run now**，在 **Previous runs** 里看结果；要改用 **Edit**。

第三步的写法和第六节一致：目标、上下文、产出、边界，再加成功判据。Task 不继承创建者的个人记忆、自定义指令或聊天历史，所以这里要写全。它用的是团队的服务账号，访问的是团队的连接，不是你个人的。

## 九、现行模型阵容与选型

截至核实日，官方模型选择页给出四个型号：

| 型号 | 定位 |
|---|---|
| GPT-6.2 Sol | Work 或 Codex 里大多数任务的起点 |
| GPT-6.2 Astra | 复杂项目 |
| GPT-6 Luna | 小而可重复的任务，尤其是高频运行的简单自动化 |
| GPT-6.1 Terra | 需要视觉推理的任务，比如操作浏览器或桌面应用 |

**推理等级**决定模型在请求上花多少思考。更高的等级对复杂任务有帮助，但更慢、更耗 token。从默认等级起步，需要更深的规划或分析时再往上调。官方给的八个「型号 + 等级」组合：

| 组合 | 官方描述的任务 |
|---|---|
| GPT-6 Luna · Low | 对文件做小修改，预期结果明确时提取字段 |
| GPT-6 Luna · Extra high | 跨应用找更新、排跟进的优先级、解决约束清晰的问题 |
| GPT-6.1 Terra · Medium | 操作桌面应用、更新记录、做你能验证的局部修复 |
| GPT-6.2 Sol · Medium | 在现有代码库修 bug、加功能，起草供审阅的文档 |
| GPT-6.2 Sol · Extra high | 需要边做边测试和修改的多步任务 |
| GPT-6.2 Astra · Low | 把清晰的简报变成可直接用的成品 |
| GPT-6.2 Astra · Medium | 规划并推进复杂项目，新信息到来时调整方法 |
| GPT-6.2 Astra · Extra high | 解决需要权衡取舍、检验假设的开放式问题 |

**按工作类型看的适配度**。六类工作（3D 与设计、软件工程、数据分析、制作交付物、Computer use、调研决策）的排序完全一样：GPT-6.2 Astra、GPT-6.2 Sol、GPT-6.1 Terra、GPT-6 Luna。官方注明，这些是基准、独立运行的任务样例和用户反馈得出的高层估计。

排序全同，这张表能告诉你的只有「Astra 最强、Luna 最轻」，挑不出「哪类任务该换哪个模型」。选型还是回到任务：小而高频用 Luna，默认用 Sol，复杂项目用 Astra，要看界面用 Terra。

**各端怎么选**：

- 桌面应用和 web：用 composer 下方的模型与推理控件。看到 Power 滑块的，往 **Smarter** 是更深推理，往 **Faster** 是更快、成本更低；点 **Advanced** 可以选具体模型（如 GPT-6.2 Astra）和推理等级。新的 Work 聊天在受支持的消费级套餐上默认 GPT-6.2 Sol 的 **Light**，在启用了该模型的 Enterprise 工作区默认 **Medium**。
- CLI：`/model` 切换模型或调推理等级；启动时用 `--model` 或它的别名 `-m` 指定，非交互运行同样适用：

```bash
codex --model gpt-6.2-sol
codex exec -m gpt-6.2-sol "Review the current changes"
codex -m gpt-6.1-terra
```

  GPT-6.1 Terra 需要 Codex CLI `0.159.0` 或更高。

- IDE 扩展：composer 下方有模型切换器。
- **Ultra** 模式超出单 agent 运行，用 subagents 加速复杂工作，适合能拆给多个 subagent 的大任务。

**存疑，以官方为准**：Pricing 页 Plus 卡片写的是「GPT-6.1 Sol 和 GPT-6 Luna」，模型选择页写的默认是 GPT-6.2 Sol，Security CLI 快速上手里出现的开关是 `--model gpt-6-sol`，三处型号口径不一致。哪个套餐能用哪个型号、默认是什么，用的时候以模型选择器和官方 Models 页为准。模型页还提到 GPT-5.5 的退役，老配置里的型号名要对一下。

**怎么试**。官方说这些指引只是起点，最好的办法是拿不同的模型和推理设置去试。先问自己四件事：

- 工作流跑得多频繁？高频自动化的用量和成本累加得比偶尔的项目快。
- 多快要结果？等着的任务可能需要比过夜任务更快的设置。
- 产出怎么用？给自己审的草稿，可以不如对外分享的那么精。
- 结果多重要？看用例和行业，可能值得用更强的模型保质量。

同样的输入多试几种，保留达到质量线的最轻设置。常用任务上拿同一个模型试两档推理，看哪一档算上你检查和修改的时间后更快拿到可用结果。出了新模型，回头重看以前的设置。

## 十、套餐与用量口径

**一个口径先记牢**：ChatGPT Work 和 Codex 共享定价、credits 和用量上限。账分三本：

| 账 | 管什么 | 说明 |
|---|---|---|
| Included usage | ChatGPT 套餐自带的用量额度 | 看套餐 |
| Credits 与 pay-as-you-go | 合格套餐用 credits 或按美元计费延长用量 | 涉及 token 费率和速度倍率，具体数字以官方 Pricing 页为准 |
| API key 计费 | API key 会话 | 走单独的 API 定价，不占 ChatGPT 额度；API 价格不能用来估算套餐内的任务 |

**什么在消耗额度**：推理等级和速度影响消耗；Security Review 消耗包含的 Codex 额度或 ChatGPT credits。企业侧还有工作区的用量上限和花费控制，它只覆盖套餐下的合格活动，管不到全部 Codex 用量，也不管 API Platform 计费（见 [企业管控与网关](./12-企业管控与网关.md)）。

**套餐**（Pricing 页所列，价格单位为美元，以官方为准）：

| 套餐 | 价格 | 与 Work / Codex 相关的要点 |
|---|---|---|
| Free | $0 / 月 | 桌面应用里可用 GPT-6 Luna，Standard 速度，视推开进度 |
| Go | $8 / 月 | 同上 |
| Plus | $20 / 月 | web、CLI、IDE 扩展、iOS 上的 Codex；自动代码审查、Slack 集成等云端集成；可用 ChatGPT credits 扩展用量 |
| Pro | 每月 $100、$200 或 $500 | 含 Plus 的全部；Pro $500 可用 Ultrafast 模式 |
| API Key | 按 API 用量 | CLI、SDK、IDE 扩展；没有云端功能（GitHub 代码审查、Slack 等）；模型可用性跟着 key |
| Business | $20 / 用户 / 月，年付、2 人起；月付 $25 | 更大的云虚拟机；可用 ChatGPT credits；带基础管控、SAML SSO 和 MFA 的独立安全工作区；默认不用业务数据训练 |
| Enterprise & Edu | 联系销售 | 优先请求处理；SCIM、EKM、用户分析、域名验证、RBAC；经 Compliance API 的审计日志和用量监控；数据保留与驻留控制 |

几项能力另有限制：Security Review 面向 Enterprise、Business、Edu、Pro，Plus 不可用；Codex access token 目前支持 Business 和 Enterprise；service account 只在 pay-as-you-go 套餐上提供；短信渠道正在向美国地区的 Pro 用户 beta 推出。

**控用量，三个抓手**：

- 按频率选模型。高频运行的自动化，用量和成本累加得比偶尔的项目快得多；小而可重复的活用 GPT-6 Luna。
- 推理等级和速度够用就好。推理等级越高越慢、越耗 token，保留达到质量线的最轻设置。
- Ultrafast 别随手开。GPT-6 Astra Ultrafast 在符合条件的 Enterprise 工作区里默认关闭；开启前核对已有的每用户花费上限，更高的用量费率会把预算烧得更快。

## 十一、与 loop 工程的衔接

loop 工程关心的是把一件要反复做的事交给 Agent 持续跑。这一章里的能力，按触发方式可以对上号：

| 触发方式 | 本章对应 | 你要写清的 |
|---|---|---|
| 一次性长任务 | Work 加 Goal 模式（`/goal`） | 结果、约束、验证 |
| 固定计划 | dot 的周期性任务；Team Tasks 的 Schedule；Work 的 scheduled tasks | 查什么、时区、结束日期、哪些变化要通知、送到哪 |
| 事件触发 | Team Tasks 的事件 Trigger；dot 的事件监控 | 事件、条件、所需连接；让它确认能跟哪些事件 |
| 自主唤醒 | dot 自己决定何时暂停、何时醒来 | 哪些决定必须回到你这里 |

四条判据，由本章的机制推出来：

- **触发方式不是越自动越好**。时间点重要的用固定计划，事件明确、来源支持的用事件触发，其余交给 dot 自主跟进。
- **停止条件和触发条件一样要写**。官方给 dot 的周期性任务示例都写了结束日期。
- **停任务分三层**：主任务、被分派的任务、周期性计划，三者分开停。
- **跑完不等于做成**，loop 的每一轮都要有可核对的产出。

长时任务与持久化的一般设计见 [长时任务与持久化](../agent开发/13-长时任务与持久化.md)。Claude Code 一侧的持久调度、模板和 CI 接法，见 [Routines 与 Desktop 持久调度](../loop工程/02-Routines与Desktop持久调度.md)、[loop.md 模板库](../loop工程/03-loop.md模板库.md)、[CI 完整 workflow 与成本反模式](../loop工程/04-CI完整workflow与成本反模式.md)；跨工具的对照见 [跨工具调度对照](../loop工程/05-跨工具调度对照.md)；loop 工程本身从 [loop 工程实战](../loop工程/01-loop工程实战.md) 读起。

## 十二、委派方式速查

| 你要做的事 | 用什么 | 看的是哪一点 |
|---|---|---|
| 把一个问题想清楚、比较几个选项 | Chat | 来回交流，你引导下一句 |
| 做一版演示、一份对比表、一份报告草稿 | ChatGPT Work | 结果清晰，产出可审阅 |
| 一件要跑很多步、要它自己验证做没做完的活 | 桌面应用、CLI、IDE 里用 `/goal`；web 上把结果、约束、审阅标准写进 prompt | 目标文本同时是完成判据 |
| 调试、跑测试、审 PR、实现功能 | Codex | 要开发者工具，要看技术细节 |
| 一件要持续盯着、随时可能变的事 | dot | 在对话之间跟踪进度，自己决定何时跟进 |
| 只替你一个人跑的周期性更新 | dot 的周期性任务 | 带着你的记忆和笔记 |
| 替一群人跑的周期性或事件触发的工作 | Team Task | 团队的服务账号和连接，不依赖个人 |
| 在自己的系统里造 Agent | OpenAI developer tools | 权限、评测、监控、人工审阅都由你设计 |

## 十三、踩坑清单

| 症状 | 原因 | 解法 |
|---|---|---|
| 把 dot 拉进 Slack 频道，它却什么都不报 | 加入频道不会开始监控 | 明说要盯哪些频道、哪些事件、何时通知，让它确认 |
| 挂了电话、关了对话，它还在干活 | 结束对话或通话不一定停止已交派的工作 | **Activity** 里停具体任务，**Scheduled** 里禁用周期任务 |
| 点了 **Pause**，后台任务和定时运行照旧 | Pause 只停当前主任务 | 分三层检查 |
| dot 显示电脑 **Offline**，用不了本地文件 | 电脑离线，或 ChatGPT 应用没开 | 保持在线、应用打开；Offline 不等于连接被撤销 |
| 云电脑里网站要重新登录，有些站点进不去 | 云浏览器不继承你本机的登录，部分网站封云浏览器 | 用私有登录表单或接管模式登录；或让它改试已连接的电脑 |
| 建了「发消息前问我」的规则，它还是发了 | 规则是它努力遵循的指令，不是硬拦截；应用动作另有 **Plugin permissions** | 高风险动作用 **Hand off to you**；在插件权限里收紧动作范围 |
| dot 没按你在 ChatGPT 记忆设置里的改动行事 | dot 的笔记和 ChatGPT 保存的记忆是分开的 | 直接告诉它要更新哪条长期指令 |
| dot 说任务完成，文件却没更新、消息没发 | 一次完成的运行不证明结果已达成或送达 | 看输出和报错 |
| 换了一台电脑，任务还在旧电脑上跑 | 换选中的电脑不会迁移已有任务 | 在目标电脑上开新任务 |
| 两个并行聊天改坏了同一批文件 | 并行聊天之间没有隔离 | 用 git worktree 给每个聊天独立检出 |
| Goal 跑到一半停住 | 在等审批，或需要你决策；启动目标不放宽权限 | 看待审批的请求 |
| 团队的定时任务结果不对，用错了账号 | Task 不继承你的个人记忆和指令；它用团队的服务账号和连接 | Instructions 写全；核对团队连接用的是哪个外部账号 |
| Work 的新聊天回答偏浅 | 消费级套餐默认 GPT-6.2 Sol 的 Light | 调 Power 滑块，或在 **Advanced** 里选模型和等级 |
| 本地任务在一轮中途断掉 | 电脑离线；正在跑的一轮不能从本地切到云端 | 跑之前确认电脑在线；电脑不在线时，合格任务要到新一轮开始才会在云容器里继续 |
| 定时任务的时间整体偏移 | 没写时区 | Team Task 的 Trigger 里核对时间和时区；dot 的周期任务把时区写进 prompt |
| 工作区开了本地电脑访问，你这边却不生效 | 桌面应用没更新到最新版本 | 更新桌面应用 |
| PR 里没看到安全发现就合并了 | 发现没达到报告阈值，或审查没跑完 | 打开 Codex 任务的 **Security Report** 看完整报告 |

## 参考来源

OpenAI 官方文档，核实于 2026-11-24：

- [Get started with ChatGPT Work](https://learn.chatgpt.com/docs/get-started-with-work)
- [Use ChatGPT](https://learn.chatgpt.com/docs/use-chatgpt)
- [Working with agents](https://learn.chatgpt.com/docs/working-with-agents)
- [Long-running work](https://learn.chatgpt.com/docs/long-running-work)
- [Projects and chats](https://learn.chatgpt.com/docs/projects)
- [Prompting](https://learn.chatgpt.com/docs/prompting)
- [Meet dots](https://learn.chatgpt.com/docs/dots)
- [Get started with your dot](https://learn.chatgpt.com/docs/dots/getting-started)
- [Connect computers and apps to your dot](https://learn.chatgpt.com/docs/dots/computers-and-apps)
- [Control your dot](https://learn.chatgpt.com/docs/dots/controls)
- [Message your dot](https://learn.chatgpt.com/docs/dots/channels)
- [Tasks and memory](https://learn.chatgpt.com/docs/dots/tasks-and-memory)
- [Set up dots for work（管理员）](https://learn.chatgpt.com/docs/enterprise/dots-admin-guide)
- [Set up and manage teams and Team Tasks](https://learn.chatgpt.com/docs/enterprise/teams)
- [ChatGPT Work Overview](https://learn.chatgpt.com/docs/enterprise/chatgpt-work-overview)
- [Models](https://learn.chatgpt.com/docs/models)
- [Model selection](https://learn.chatgpt.com/docs/model-selection)
- [Pricing](https://learn.chatgpt.com/docs/pricing)
- [Scheduled tasks](https://learn.chatgpt.com/docs/automations)
- [Security Review](https://learn.chatgpt.com/docs/security/security-review)
- [ChatGPT Work and Codex（Help Center）](https://help.openai.com/articles/20001275)
- [Teams in ChatGPT（Help Center）](https://help.openai.com/articles/20001541)
- [Creating and managing team tasks in ChatGPT（Help Center）](https://help.openai.com/articles/20001540)
- [Data controls in ChatGPT（Help Center）](https://help.openai.com/en/articles/7730893-data-controls-in-chatgpt)

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
