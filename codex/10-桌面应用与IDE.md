# ChatGPT 桌面应用与 IDE 扩展：Codex 的图形界面这一层怎么用透

> 对照 OpenAI 官方文档 [ChatGPT desktop app](https://learn.chatgpt.com/docs/app)、[Settings](https://learn.chatgpt.com/docs/reference/settings)、[Projects and chats](https://learn.chatgpt.com/docs/projects)、[Local environments](https://learn.chatgpt.com/docs/environments/local-environment)、[Worktrees](https://learn.chatgpt.com/docs/environments/git-worktrees) 和 [IDE 开发者设置](https://learn.chatgpt.com/docs/developer-settings?surface=ide) 核实，核实日期 **2026-11-24**；版本以官方为准。

## 一个应用，三层概念

OpenAI 把 Codex 并进了 ChatGPT 桌面应用。你装的不是「Codex 桌面版」，而是 ChatGPT 桌面应用，Codex 是里面的一个工作面。官方对它的定位是一句话：在一个桌面工作区里并行跑项目、处理文件、用上你的电脑、让长任务一直往前走。它列的三个好处，翻成决策语言是这样：

- **每个聊天都在视线里。** 在多个项目和长任务之间切换，上下文不丢。
- **做出并查看真实的产物。** 文档、表格、图片和其它文件，在同一个工作区里打开。
- **跨工具干活。** 用上浏览器、桌面应用和插件，或者在聊天里排一个定时任务。

先把几个名词捋清，后面才不会串：

| 概念 | 是什么 | 怎么进 |
|---|---|---|
| Chat | 普通对话 | 在 ChatGPT 里，用输入框上方的切换选 Chat |
| Work | 做大件可交付成果的工作面，可以在这台电脑上跑，也可以在云端跑 | 同一处选 Work，再用 **Work in** 选 **This computer** 或 **Cloud** |
| Codex | 偏工程的代理：本地项目、worktree、Git、终端、长任务 | 打开 ChatGPT 下拉，选 **Codex** |
| 聊天 | 一次对话和它的上下文，旧文档里叫线程 | 每个聊天有自己的记录 |
| 项目 | 把相关聊天、文件、指令、来源放在一起。桌面应用的 Projects 视图里既有 ChatGPT 项目，也有连到你电脑文件夹的本地项目 | 侧栏的 Projects 视图 |

「线程」这个旧叫法还留在命令 ID 里，比如 IDE 扩展的 `chatgpt.addToThread`，查资料时两个词都搜。再记一条：Work 的会话历史和 Codex 的历史是分开的；Work 需要本机资源时，可以通过一台已连接的电脑用上被批准的本地资源。

官方还列了几个日常用法，帮你建立直觉：每天开工前，让它把日历、消息、邮件和项目里的事汇成一份工作简报；把一份数据导出变成一个看得见、能分享的发现；把散落各处的材料整理成一份可用的需求文档；清洗一份乱糟糟的 CSV 或表格，而且不动原文件；把多个渠道的反馈归纳成一份可以审阅的东西。共同点是：输入很散，产出要成形。

## 三个界面怎么选

同一个 Codex，三个入口：桌面应用、IDE 扩展、命令行。它们读的是同一份 agent 配置，差别在「你盯着什么干活」。

| 你在干什么 | 选 | 原因 |
|---|---|---|
| 同时推几个项目，有长任务在后台跑 | 桌面应用 | 并行、worktree、目标模式、定时任务都在一处 |
| 审自己检出里的改动，按行给反馈 | 桌面应用 | 审查面板带暂存、回退和行内评论 |
| 审别人提的 PR | 桌面应用 | Code Review 插件 |
| 在编辑器里做聚焦的改动、读陌生的代码 | IDE 扩展 | 打开的文件和选区直接当上下文 |
| 想用终端、写脚本、自己拼工作流 | 命令行 | 项目就是启动目录，`/new` 开新聊天，`/resume` 或者 `codex resume` 接着聊 |
| 任务要跑很久，你要离开电脑 | 桌面应用里交给云端，或者用手机 | 见 [Cloud 与自动化](./09-Cloud与自动化.md) |

两条通用的取舍。上下文已经在屏幕上的，用 IDE 扩展最省事；需要浏览器、桌面应用、多项目并行的，用桌面应用；要可重复、要进脚本的，用命令行。另外，三个界面并不提供对方的组织方式：命令行和 IDE 扩展没有 Projects 视图，桌面应用的本地环境也只在桌面应用的 Codex 里才有。

## 安装与第一次使用

四步：

1. 装。macOS 和 Windows 从官方下载页装，Linux 看官方的 Linux 安装指南。Windows 也可以在命令行里装：

```powershell
winget install --id 9PLM9XGG6VKS -s msstore
```

2. 打开应用，用 ChatGPT 账号登录。
3. 选在哪工作：开一个聊天、建一个项目，或者打开一个文件夹。ChatGPT 能用你选的位置里的文件和上下文。
4. 发第一条消息。选 ChatGPT 或 Codex。在 ChatGPT 里，用输入框上方的切换选 Chat 或 Work；在 Codex 里从 New chat 开始。只想问个小问题，把鼠标移到 New chat 上，点它右边的 Quick chat 图标。

Windows 版默认用 Windows 原生的 Codex agent，在 PowerShell 里跑命令，沙箱用 Windows sandbox；也可以切成在 WSL2 里跑，那时用的是 Linux 沙箱。worktree、定时任务、Git、内置浏览器、文件预览、插件和 skills 这些核心工作流它都支持。企业的安装和更新选项见官方的 Windows 部署页。

Windows 上先把几个常驻工具装齐，agent 干活才顺：Git 支撑审查面板，让你能查看和回退改动；Node.js 和 Python 是它干活常用的工具；.NET SDK 在你要做 Windows 原生应用时用得上；GitHub CLI 支撑应用里的 GitHub 功能。粘到集成终端里，或者直接让 Codex 装都行：

```powershell
winget install --id Git.Git
winget install --id OpenJS.NodeJS.LTS
winget install --id Python.Python.3.14
winget install --id Microsoft.DotNet.SDK.10
winget install --id GitHub.cli
```

装完 GitHub CLI 执行 `gh auth login`。要别的 Python 或 .NET 版本，换包 ID。

## 设置全表

打开设置：从应用菜单进，或者 macOS 按 Cmd+,，Windows 按 Ctrl+,。面板里的各区如下：

| 设置区 | 能配什么 | 备注 |
|---|---|---|
| General | 回车直接发送；或者多行提示词乃至每条提示词都要 Cmd+Enter（macOS）、Ctrl+Enter（Windows 和 Linux）。macOS 和 Linux 上的 **Prevent sleep while running**。**Follow-up behavior**：它干活时你发的消息，是引导当前这轮，还是等下一轮 | 跑长任务就开 Prevent sleep，你离开时本地聊天才接着跑 |
| Code review（在 General 下） | 审查在当前聊天里跑，还是 Detached 另起一个审查聊天 | 大改动用 Detached，主聊天的上下文不被审查占掉 |
| Profile | 活动洞察、累计 token、峰值 token、连续使用天数、最长任务、token 活动；头像、显示名、用户名；带用量亮点的资料卡 | 想知道额度花在哪，先看这里 |
| Keyboard shortcuts | 查看命令、改绑定、把自定义的重置回默认；按命令名搜，或切到按键搜索后按组合键反查 | Search chats 默认没有快捷键，在这里绑一个 |
| Notifications | 轮次完成提醒什么时候出现，要不要申请通知权限 | 各端的对照见 [Cloud 与自动化](./09-Cloud与自动化.md) |
| Appearance | 基础主题、强调色、背景色、前景色、界面字体和代码字体 | 自定义主题可以分享 |
| Pets | 内置或自定义宠物；`/pet`、Show pet、Hide pet 控制浮层；选 Mini 只留聊天控件 | 当任务状态灯用 |
| Browser | 安装或启用内置 Browser 插件、配浏览器扩展、管理浏览器权限。**Agent permissions** 下设默认权限和按站点的例外，Browse、Download、Upload 三项可设 Requires approval、Always allow、Block | 删掉某站点的自定义就恢复默认；组织可以限制这些控件 |
| Computer Use | 查看桌面应用访问和相关偏好 | macOS 上到系统设置的屏幕录制或辅助功能里收回，细节见 [浏览器与 Computer-Use](./13-浏览器与Computer-Use.md) |
| Personalization | 编辑所选机器的个人 `AGENTS.md`；打开 **Enable Codex memories** | 仓库里的指令照样会生效，写法见 [AGENTS 与记忆](./04-AGENTS与记忆.md) |
| Suggested prompts | 上下文相关的建议，在你开始或回到应用时出现 | 开着不碍事 |
| Voice | 语音聊天的快捷键；macOS 上的屏幕上下文 | 见后面的语音一节 |
| Codex Micro | Agent Keys 跟随谁、Command Keys、摇杆、拨盘、灯光 | 检测到支持的设备后才出现 |
| Connections | **Control this Mac or PC**、**Control other devices**、SSH 主机 | 见 [Cloud 与自动化](./09-Cloud与自动化.md) |
| Worktrees | **Worktree root** 改创建位置；数量上限；自动删除的开关 | 磁盘紧张就调低上限 |
| Archived chats | 按日期和项目列出已归档的聊天，Unarchive 恢复 | 做完就归档，侧栏才干净 |

设置面板之外还有两个小功能。一个是把进行中的聊天弹出成独立窗口，放到浏览器、编辑器或设计预览旁边，开 **Always on top** 让它始终可见。另一个是邀请：符合条件的人可以从 Profile 菜单发 Codex 邀请，个人套餐是 **Invite a friend**，符合条件的 Business 工作区是 **Invite a coworker**，奖励和资格以官方定价页为准。

## 命令与快捷键

### 桌面应用

| 操作 | 快捷键 | 说明 |
|---|---|---|
| 打开设置 | macOS Cmd+,；Windows Ctrl+, | 也可以从应用菜单进 |
| 打开或关闭 Activity 视图 | macOS Cmd+Option+U；Windows Ctrl+Alt+U | 入口是侧栏的铃铛 |
| Quick chat | macOS Cmd+Option+N；Windows、Linux Ctrl+Alt+N | 开一个普通的 ChatGPT 聊天，不进 Codex 侧栏 |
| 打开集成终端 | `` Ctrl+` ``，或 New tab 里选 Terminal | 每个聊天一个，范围是当前项目或 worktree |
| 应用命令面板 | Cmd+K | 它不清终端，这是最容易混的一点 |
| 清空终端 | Ctrl+L | 清屏 |
| 添加新项目 | Ctrl+O（Windows 应用） | 文件选择框里可以输入 `\\wsl$\`，进 WSL 的文件系统 |
| 搜索聊天 | 默认没有 | 到 Settings > Keyboard Shortcuts 里绑一个 |

集成终端里，ChatGPT 能读到当前的终端输出，所以它能看着你的开发服务器有没有跑起来，或者引用刚才失败的那次构建。常跑的命令别每次手敲，定义成本地环境里的动作，它会出现在应用顶栏，在集成终端里跑。

输入框里的斜杠命令，这一轮资料里出现的有三个。`/review` 让你选 **Review against a base branch** 或 **Review uncommitted changes**，给出有优先级的发现，不动你的工作树。`/goal` 开启目标模式。`/pet` 控制宠物浮层。完整的清单以官方命令页为准，和命令行的对照见 [命令速查](./02-命令速查.md)。

### 审查面板

审查面板是你和 Codex 之间的缓冲带：看它改了什么，按行给反馈，再决定哪些暂存、哪些回退、哪些提交。

先分清它显示的是什么。面板反映的是 Git 仓库的状态，不只是 Codex 改的那部分：你自己的改动、其它未提交的改动都在里面。默认显示 **Unstaged**；**Staged** 看 Git 索引，**Commit** 看选中的某次提交，**Branch** 看相对基准分支的差异，**Last turn** 看最近一轮助手改了什么。一个本地项目挂了多个文件夹、背后是不同的 Git 仓库时，打开审查头部的仓库选择器可以逐个看；**Last turn** 跨所有附属的仓库，其余范围只作用于你选中的那个仓库。

导航有三条：点文件名，用你选定的编辑器打开，默认编辑器在开发者设置里选；点文件名的背景，展开或折叠 diff；按住 Cmd 点某一行，在编辑器里打开那一行。

行内评论是最快的纠偏方式：

1. 打开审查面板。
2. 把鼠标移到要评论的那一行。
3. 点出现的 **+**。
4. 写反馈，提交。
5. 评论完了，回聊天里再发一条消息。

最后一步别省。Codex 把行内评论当作审查指引，评论完再明确说一句意图，比如「处理这些行内评论，范围保持最小」，它改得才准。

暂存和回退有三个粒度：整个 diff，用头部的 **Stage all**、**Revert all**；单个文件；单个改动块。接受一部分用暂存，不要的用回退。同一个文件可能同时有已暂存和未暂存的改动，于是两个视图里都出现它，这是 Git 的正常行为。

面板要求项目在一个 Git 仓库里，不是的话应用会提示你建一个。审查默认在当前聊天里跑，想另开一个聊天，到 Settings > General > Code review 里选 Detached。

## 用 Code Review 插件看别人提的 PR

审查面板管的是你自己检出里的改动。审别人提的 PR，用桌面应用自带的 Code Review 插件。它把一个 PR 的描述、改动的文件、评论和检查摆在同一个界面里，让你在批准之前先把可能的问题查清楚。桌面应用里可以把它从已安装的插件里钉到侧栏。GitHub 的代码审查已经正式可用，GitLab 的合并请求支持还在预览。

看一个 PR，四步：

1. 从侧栏打开 **Code Review**。
2. 提示时连接你的源码账号，用的账号要能访问你想审的仓库。
3. 从侧栏选一个 PR，或者在搜索框里贴它的链接。
4. 先读 **Summary**，看描述、动态、评论和检查；再打开 **Changes**，对着 diff 看改动的文件和评论。

**找该你审的 PR。** 个人收件箱能跨仓库列出你的 GitHub PR：**Assigned to me** 是别人点名让你审的，**Assigned to my team** 是点给你们组的，**Authored by me** 回到你自己的改动。看一眼审查状态，再点进去看反馈和检查。想晚点再回来，点工具栏里的图钉，它会出现在侧栏的 **Pinned** 下面。

**看改动。** 在 **Changes** 里审完一个文件，点 **Mark as viewed**，再点一次取消标记。标记只对当前显示的那一版生效。一个改动拆在好几个互相依赖的 PR 里时，**Summary** 里的 **Stack** 能打开相关的 PR，看它的 diff、评论和检查；这一栏只在 Code Review 找到一个未合并的 PR 栈时才出现。

**自动云审查。** 连上 Codex 的连接器、给够仓库权限、打开自动审查之后，你还没打开 PR，Codex 就可能已经审过一遍，评论同时出现在 GitHub 和 Code Review 里。这种审查不需要你创建或管理云环境。记得把它的发现对着 diff 核一遍，它和你在 PR 聊天里手动发起的审查是两回事。

**在 PR 里提问。** 在 PR 的聊天里描述你预期的行为，让 Codex 解释或者排查这次改动。比如一个 PR 给看板加了「打开」和「关闭」两个筛选，你预期「全部」仍然是默认值、没有匹配时显示空状态，就可以这样问：

```text
带我过一遍这个 PR。重点看默认筛选项，以及没有匹配时会发生什么。
「全部」应该仍然是默认值。
```

然后要证据：

```text
给我看没有匹配时的代码路径和测试。说明哪些已经覆盖，哪些还需要验证。
```

它引用的 diff 和测试，你要对着预期的行为核一遍。已装的 skills 和已连接的来源，可以把团队的审查准则或设计文档带给它。

**让 Codex 起一次审查。** 点 **Review with Codex**，它在新聊天里开始审查；如果你是把它和一个已有的聊天并排看着，就直接用那个聊天提问。点一条发现，看它的解释和 **Changes** 里的相关行。对着最新的 diff、预期的行为和测试核过，再决定要不要修。想中止，在审查聊天里停。

**定制你的审查。** 点 **Review with Codex** 旁边的 **Review instructions** 齿轮，Settings > Code review 里也能改。给它一套跨仓库通用的标准和汇报格式，比如：

```text
先用一小段话总结。优先看行为变化、数据丢失和缺失的边界测试。
每一条发现都说明触发它的输入、预期的行为和实际的行为。用我们团队简洁的审查风格。
```

这些指令只作用于你用 **Review with Codex** 发起的审查。审查进行中改的，下一次才生效。针对某一次改动的疑问，还是用 PR 聊天。可选的 **Comic book**、**Visualization**、**PDF** 会补一条建议指令，让它按那种形式解释改动，文字可以改，然后 **Save**，或者直接 **Run review**。

**分享发现。** 在聊天里审 PR，不会发评论、不会批准、也不会合并，发什么由你定。核实了一条，再让它帮你起草评论，比如「按我们讨论过的团队准则，起草一条评论，说明我们核实过的无匹配行为、应该怎样、以及能覆盖它的测试，先别发」。贴之前检查草稿里的文件和行号。草稿留在聊天里最安全：在 **Summary** 或 **Changes** 里贴评论，会立刻发到源码平台，不会等你点 **Submit review**。**Submit review** 里选 **Comment**、**Approve** 或 **Request changes**，把审查发出去，发之前再看一遍选的决定和评论。你是作者的话，回到自己的 PR 里让 Codex 处理具体的意见，然后检查它改出来的东西、跑相关的测试；批准或合并之前，看一眼最新的一版、检查和还没处理的意见。

**失败的检查也能接进来。** 在 Codex 里，对打开的 PR 点 **Checks** 里的 **Fix**，把失败的检查附到聊天里。它只准备好一条消息，不会直接发；你审一遍、补上提示词再发，让它去查。改完之后检查结果、重跑相关的测试，再推修复。能拿到多少诊断信息看检查的提供方，第三方的 CI 它只能用上报给 GitHub 的状态和输出。

两个边界：**Summary** 里出现 **Threads** 时，点关联的聊天能回到那段对话，它们是你和这个 PR 关联的聊天；带图片的 PR 描述在 Code Review 里改不了，要去 GitHub 改。

## Windows 原生沙箱

Windows 版有两种跑法，沙箱的实现也不同：agent 跑在 PowerShell 里时，用的是原生的 Windows sandbox；agent 跑在 WSL2 里时，用的是 Linux 沙箱。

**这一步最容易漏**：两种模式下，都要在输入框下方选 **Ask for approval**，再给 Codex 发消息，沙箱保护才会生效。

为什么较真：完全访问模式下，Codex 不再被限制在项目目录里，可能做出你没预期的破坏性操作，直到数据丢失。官方的建议是保住沙箱边界，用 rules 做定点的例外；或者把审批策略设成 never，让它在不申请提权的前提下自己想办法解决。沙箱与审批的整体机制见 [沙箱审批与安全](./08-沙箱审批与安全.md)。

| 你想要的 | 怎么做 |
|---|---|
| 用 Windows 原生沙箱 | agent 保持 Windows native（默认），发消息前在输入框下方选 **Ask for approval** |
| 让 agent 跑在 WSL2 里 | Settings 里把 agent 从 Windows native 切到 WSL，然后**重启应用**，重启后才生效，项目会留在原处 |
| 打开 WSL 文件系统里的项目 | 点 **Add new project** 或按 Ctrl+O，在文件选择框里输入 `\\wsl$\`，选发行版和目录 |
| 项目两边都要用 | 项目存在 Windows 原生盘上，WSL 里通过 `/mnt/<drive>/...` 访问，这比直接打开 WSL 文件系统里的项目可靠 |
| 换集成终端 | 设置里选 PowerShell、Command Prompt、Git Bash 或 WSL，只对新开的终端生效 |
| 让 Codex 以管理员权限跑命令 | 从开始菜单以管理员身份启动应用，agent 继承这个权限级别 |

集成终端和 agent 是两个独立的开关。agent 在 WSL 里，终端照样可以用 PowerShell，反过来也行。终端的默认值改了以后，已经打开的终端不会变，重启应用或者开一个新聊天才会用上新默认值。

版本上有一条硬限制：WSL1 支持到 Codex `0.114`；从 `0.115` 起 Linux 沙箱换成了 `bubblewrap`，WSL1 不再支持。

本地环境里的脚本也分两头跑。动作在你集成终端所用的环境里执行；本地安装脚本在 agent 的环境里执行，agent 用 WSL 就是 WSL，否则是 PowerShell。命令是跨平台的（比如 `npm` 脚本），一套就够；需要 Windows 特有的行为，再单独给 Windows 写。

## 运行位置与环境

### 三种运行位置

| 位置 | 怎么选 | 跑在哪 | 适合 |
|---|---|---|---|
| Local | Codex 聊天直接开始 | 当前项目目录 | 边改边看，要跑你日常的开发服务器 |
| Worktree | 输入框下方选 **Worktree** | 本机的一个 Git worktree | 并行、放后台，不想动当前的检出 |
| Cloud | **Work in** > **Cloud** | 云端任务自己的工作区 | 长任务，不占本机 |

Local 和 Worktree 都跑在你的电脑上。**Work in** 用来选 **This computer** 还是 **Cloud**；对本地 Git 项目，另有一个独立的 **Worktree** 控件，把改动和当前检出隔开。云端那条线见 [Cloud 与自动化](./09-Cloud与自动化.md)，这里只记一条边界：云任务用的是云环境里的文件和服务，你电脑上的本地文件、运行中的进程、浏览器登录、本机 VPN 都不会自动带过去。

### 本地环境：给 worktree 准备起步动作

worktree 和你的本地聊天不在同一个目录，项目在里面可能没配好：依赖没装，没进仓库的文件也不在。本地环境就是补这个缺的。它只在桌面应用的 Codex 里可用，配置之前先选 **Codex**。配置在应用的设置面板里做，Codex 把生成的文件存在项目根目录的 `.codex` 文件夹里，你可以把它提交进仓库给别人用。一个仓库里有多个项目时，打开包含共享 `.codex` 文件夹的那个项目目录。

| 组成 | 作用 | 什么时候跑 | 怎么写 |
|---|---|---|---|
| 安装脚本 | 装依赖、跑构建，任何配环境需要的命令 | Codex 在新聊天开始时创建新 worktree，会自动跑它 | 跨平台写一份；平台相关的分别为 macOS、Windows、Linux 写，覆盖默认的 |
| 动作 | 常用任务，比如启动开发服务器、跑测试 | 你点顶栏的快捷方式时，在集成终端里跑 | 每个动作配一个图标；平台相关的分别写 |

一个 TypeScript 项目的安装脚本可以就这么两行：

```bash
npm install
npm run build
```

Node.js 项目的一个「Run」动作可以是：

```bash
npm start
```

存疑一点：`.codex` 里那个文件的文件名和字段格式，资料里没有给出，以官方为准。别手写，用设置面板生成。

Codex 在应用里还配了一套常用的 Git 控件，本地项目和 worktree 都有：diff 面板显示当前检出的改动，可以加行内评论让 Codex 处理；按块、按文件暂存或回退；提交、推分支、开 PR，都不用离开应用。应用没暴露的 Git 操作走集成终端。

### Worktree 并行

**是什么。** worktree 只对 Git 仓库里的项目有效，底层就是 Git worktree。它是仓库的第二份检出：每个文件都有一份拷贝，但提交、分支这些元数据（`.git`）是共享的。所以你能同时检出多个分支，并行干活。

**三个术语。** 本地检出（Local checkout，界面上叫 Local）是你亲手建的那个仓库。Worktree 是桌面应用从本地检出派生出来的 Git worktree。Handoff 是在 Local 和 Worktree 之间搬聊天的流程，需要的 Git 操作由 Codex 代劳。

**怎么开。** 四步：

1. 在新聊天视图里，选输入框下方的 **Worktree**。可以顺带选一个本地环境，给这个 worktree 跑安装脚本。
2. 选起始分支。可以是 `main` 或 `master`，可以是某个特性分支，也可以是你带着未暂存改动的当前分支。
3. 提交提示词。Codex 基于你选的分支创建 Git worktree，默认工作在 detached HEAD 状态。
4. 决定接下来在哪干：继续留在 worktree，或者把聊天交接给 Local。

**Codex 怎么管它。** 默认用的是 Codex 管理的 worktree，定位是轻量、随用随弃，通常一个 worktree 对应一个聊天，聊天交回来时还是回到它。创建位置是 `$CODEX_HOME/worktrees`，起始提交是你开始聊天时所选分支的 `HEAD`。选了带本地改动的分支，未提交的改动也会应用到 worktree 里。它不以分支的形式检出，而是 detached HEAD，这样 Codex 可以建多个 worktree 而不弄乱你的分支列表。

被 Git 忽略的文件默认不会出现在新 worktree 里。worktree 起步要用到这类本地文件，就在仓库根目录加一个 `.worktreeinclude`，列出要复制的路径或 `.gitignore` 风格的模式：

```text
.env
.env.local
config/secrets.json
```

三条规则：只列被忽略的文件，别列已跟踪的文件；Codex 只复制匹配 `.worktreeinclude` 的被忽略文件，其它未跟踪的本地文件不复制；被忽略的 `AGENTS.override.md` 会自动复制，不用列。Codex 会跳过源符号链接，也不覆盖新检出里已经存在的文件。这套行为只适用于本地桌面应用管理的 worktree，远程 worktree 和你自己在命令行建的 Git worktree 不适用。

**留在 worktree 还是交接回 Local。** Git 规定一个分支同一时间只能在一个 worktree 里检出，这是所有取舍的根源。原因在机制上：分支是一个可变引用（`refs/heads/<name>`），代表那棵工作树「当前检出的状态」。`git commit`、`git reset`、`git rebase`、`git merge` 都要以串行的方式推进它；两个 worktree 同时检出同一个分支，谁的操作算数就成了竞态，可能丢提交、索引不一致、冲突没法定。一条分支一个工作树，换来的是每个分支只有一个权威的工作副本，别的 worktree 照样能在 detached HEAD 或者别的分支上引用同一批提交。

| 你想要 | 选 |
|---|---|
| 在 worktree 里直接验证，依赖和工具本地环境的安装脚本已经装好 | 留在 worktree，用聊天头部的 **Create branch here** 转成分支，再提交、推送、开 PR |
| 在常用的 IDE 里看改动，跑你现成的开发服务器，应用只能起一个实例 | 聊天头部点 **Hand off**，交给 Local |
| 人在 Local，想让 Codex 去后台继续跑 | 反过来 **Hand off** 到 worktree |

在 worktree 上建了分支，就不能在别的 worktree（包括本地检出）里再检出它。硬来会看到：

```text
fatal: 'feature/a' is already used by worktree at '<WORKTREE_PATH>'
```

想在本地检出这个分支，用 Handoff 把聊天交回 Local，别想着两头同时持有。每个聊天一直关联同一个 worktree，之后交回去还是回到它。还要知道一点：Handoff 走的是 Git 操作，`.gitignore` 里的文件不会跟着聊天走，除非 Codex 用 `.worktreeinclude` 把它们复制进了本地管理的 worktree。

**清理。** 每个 worktree 都有整套仓库文件、依赖、构建缓存，很占磁盘。应用默认保留最近的 15 个 Codex 管理的 worktree，这个上限可以改，自动删除也可以关掉，两者都在设置里；创建位置在 Settings > Worktrees 的 **Worktree root** 里改。钉住的聊天绑定的 worktree、聊天还在进行中的 worktree，都不会被自动删。旧版本创建的永久 worktree 保留着，也受保护不被自动清理，但现在已经不能从项目菜单新建永久 worktree 了。自动删除发生在两种时候：你归档了关联的聊天，或者 Codex 为了不超上限要删掉更旧的。删之前它会存一份工作的快照，你之后再打开那个聊天，会看到恢复的选项。

### NFS 主目录

多台 Linux 主机通过 NFS 共享 Codex home（默认 `~/.codex`）时，如果同时以预写日志（WAL）模式打开 SQLite 数据库，数据库会被弄坏。

**为什么。** Codex 的应用和终端界面用一个 SQLite 索引来列会话，数据库里还存着目标和记忆处理的状态。在本地磁盘上它通常用 WAL 模式，而 WAL 需要的内存，不同主机上的进程没法共享。Codex 检测到 Linux NFS 时，会改用回滚日志模式（`DELETE`）建库，靠文件锁协调。所以已经存在的 WAL 库，在被另一台主机打开之前要先迁移。会话事件另存在 `rollout-*.jsonl` 文件里，它们本来就能放在 NFS 上，因为每个 rollout 同一时间只有一个进程在写；迁移 SQLite 不会动这些文件。

**两种用法，两种对策。** 交互式的工作，不管是命令行还是 SSH 上的 Codex 应用，去迁移共享的 home。彼此独立的批处理作业，把每台主机的 Codex home 或 SQLite 目录放在本地盘。

迁移四步：

1. **检查。** 每台主机（包括 SSH 后端）跑一遍 `codex --version`，用包含 `codex migrate-nfs-db` 的版本，比如 Codex CLI 0.166.0。确认所有用这个共享 home 的主机用的是同一个 SQLite 目录。请存储管理员确认：一台主机上持有的文件锁，能挡住另一台主机上冲突的锁。挂载做不到，就把 SQLite 留在本地盘。迁移期间不要设置或更改 SQLite 的 home 目录和日志目录。
2. **每台主机上都停掉 Codex。** 结束正在进行的轮次，关掉应用和命令行，停掉远程的 app server、后台守护进程、用到这个 home 的定时任务，迁移完成前一台都不能开。并发的写入会损坏数据库，目标和记忆的改动会丢；会话 rollout 是单独的文件，恢复不了数据库里的全部状态。
3. **迁移。** 每个共享 home 只在一台 Linux 主机上跑，用 home 所有者的账号和日常配置：

```sh
codex migrate-nfs-db
```

4. **恢复一个会话验证。** 命令如果报告 `Skipped logs database`，检查日志库的位置：在本地盘上就不用管；在 NFS 上，确认它用的是 `DELETE` 模式，或者挪到本地盘，然后才能在别的主机上打开 Codex。迁移成功后，在另一台主机上以同一个用户打开同一个项目，恢复一个熟悉的会话，确认最后一轮还在、能接着聊。

守护进程模式要单独说。这个模式下命令行连的是一个在会话之间持续运行的后台服务器，它的 Unix socket 只在启动它的那台主机上有用。官方的建议是：多台主机通过 NFS 共享 home 时，命令行别用守护进程。每台主机上先停掉：

```sh
codex app-server daemon stop
```

再防止它自己起来，在共享的 `config.toml` 里关掉自动启动：

```toml
[features]
daemon_auto_start = false
```

只想单独一次会话不用它，加 `--no-daemon`，这个标志也会绕过已经在跑的守护进程。

**可选的一步：日志挪到本地盘。** 迁移之后建议做，能减少 NFS 上的流量。在每台主机上建一个私有的可写目录，把用户 `config.toml` 里的 `log_dir` 设成绝对路径，比如：

```toml
log_dir = "/var/local/codex/alice/logs"
```

新的日志进这个目录，旧的留在原地。托管配置里的 `sqlite_home` 会让 SQLite 日志库留在指定目录，哪怕你设了 `log_dir`。

**整个机群统一。** 先停掉所有客户端。下面这个设置名字里带 `unsafe`，是因为在别的主机还在写的时候转换数据库会把它弄坏。客户端都停了之后，写进主机们的托管配置 `/etc/codex/requirements.toml`：

```toml
unsafe_enforce_sqlite_journal_mode = true
```

它对配置过的主机上的每个用户生效。用户下次打开 Codex，在 NFS 上以写方式打开已有的 WAL 库时会自动迁移。每个共享 home 先在一台主机上跑完迁移，再连别的主机。

**独立批处理作业。** 无人值守的作业不需要你的交互式会话历史，就让 `codex exec` 用 worker 本地盘上的 Codex home。会话文件要留在 NFS 上，就给每个作业一个私有的本地目录 `CODEX_SQLITE_HOME`，多个 worker 不会抢同一个数据库：

```sh
CODEX_HOME="/mnt/nfs/codex/jobs/job-1234" \
CODEX_SQLITE_HOME="/var/local/codex/jobs/job-1234" \
  codex exec "Summarize this repository's build steps."
```

两种取舍：要留会话记录，就给每个作业一个私有、耐久的 `CODEX_HOME` 放 rollout，再配一个主机本地的 `CODEX_SQLITE_HOME` 放数据库，需要事后检查就到 `$CODEX_HOME/sessions/` 下面找；只要结果，作业的 home 直接放本地盘，跑 `codex exec --ephemeral` 跳过保存可恢复的会话，用 `-o` 把最终响应写进耐久的文件，或者用 `--json` 把事件流给作业调度器。注意，托管或配置的 `sqlite_home` 优先于 `CODEX_SQLITE_HOME`。

| 现象 | 含义 | 怎么办 |
|---|---|---|
| 报 `cannot open source database exclusively` | 锁不上数据库，本地盘上有别的客户端也会这样 | 用 `findmnt -T "$DB_PATH"` 确认是不是 `nfs` 或 `nfs4`；查每台主机上的写入者；请存储管理员验证跨主机锁；停掉其余客户端再试 |
| 输出里有 `Migrated database:` 和 `WAL backup:` | 这个库迁好了，留了备份 | 依赖组权限或扩展访问规则的，迁移后、重开客户端前核对一遍 |
| 输出里有 `Already in DELETE mode:` | 这个库本来就在回滚日志模式 | 不用处理 |
| 输出里有 `No databases found.` | 在生效的 SQLite 目录里没找到库 | 核对 home 所有者的 SQLite 目录 |
| 本地暂存空间不够 | 迁移需要落地的临时空间 | 选一个空间够的主机本地目录，用 `--staging-dir` 传绝对路径 |

迁移失败后的恢复：别的客户端保持停止；记下确切的报错、数据库路径、打印出来的备份路径，有些库可能已经迁了一半；原库和它的附属文件一起留在备份目录里；解决了锁或空间的问题，在同一台主机上重跑 `codex migrate-nfs-db`；遇到完整性错误或者替换文件不见了，先从副本做起再恢复。会话 rollout 能帮你重建对话历史，但目标这类只存在 SQLite 里的状态，要数据库完好才恢复得了。

## IDE 扩展

### 装与打开

VS Code 和兼容它的编辑器用 Codex 扩展，Xcode 和 JetBrains 系列 IDE 各有自己的集成。

| IDE | 怎么装 | 怎么打开 Codex |
|---|---|---|
| VS Code、VS Code Insiders | 扩展市场里装 `openai.chatgpt` | 点 Codex 图标；看不到就打开命令面板，运行 **Codex: Open Codex Sidebar** |
| Cursor、Windsurf | 同一个扩展 `openai.chatgpt` | 同上 |
| Xcode | 由 Xcode 自己提供集成 | 打开编码助手，开一个新聊天，agent 选 Codex |
| JetBrains 系列 | 由 JetBrains 自己提供集成 | 打开 AI Chat，选 Codex |

第一次用：打开一个项目，让 Codex 解释代码库、做一处聚焦的改动，或者帮你调一个问题。任务前后各打一个 Git 检查点，改坏了能退回去。

它解决的是三件事。第一，用上编辑器里已经打开的上下文：打开的文件、选中的代码、最近的聊天，直接加进输入框，不用再把问题复述一遍。第二，在代码旁边审改动：读摘要，看聚焦的 diff，在同一个聊天里追问，源码和理由并排可见。第三，任务变大时委派：快的、要动手的迭代留在本地，需要更多时间和空间的任务委派给 Codex 网页端，回来还是在这个编辑器里审结果。云端那部分见 [Cloud 与自动化](./09-Cloud与自动化.md)。

把编辑器的上下文加进输入框有三条路：选一段代码，运行 `chatgpt.addToThread`；要整个文件，运行 `chatgpt.addFileToThread`；什么都不做，让自动的 IDE 上下文把当前的选区和打开的文件带给这一轮，不想要就用 `/ide-context` 关掉。它们只作用于当前这一轮。要跨聊天都在的规则，写进 `AGENTS.md` 或者提交进仓库的文档里。

### 命令全表

命令都在 VS Code 的命令面板里，可以绑快捷键。绑定四步：打开命令面板，macOS 是 Cmd+Shift+P，Windows 和 Linux 是 Ctrl+Shift+P；运行 **Preferences: Open Keyboard Shortcuts**；搜 `Codex` 或者命令 ID，比如 `chatgpt.newChat`；点铅笔图标，按下你要的组合键。

| 命令 ID | 默认快捷键 | 作用 |
|---|---|---|
| `chatgpt.addToThread` | 无 | 把选中的文本范围作为上下文加进当前聊天 |
| `chatgpt.addFileToThread` | 无 | 把整个文件作为上下文加进当前聊天 |
| `chatgpt.newChat` | macOS Cmd+N；Windows、Linux Ctrl+N | 新建聊天 |
| `chatgpt.newCodexPanel` | 无 | 新建一个 Codex 面板 |
| `chatgpt.openCommandMenu` | 无 | 打开 Codex 命令菜单 |
| `chatgpt.openSidebar` | 无 | 打开 Codex 侧栏 |

### 斜杠命令全表

用法：在 Codex 的输入框里打 `/`，从列表里选，或者继续输入来过滤，比如打 `/status`，然后回车。

| 命令 | 作用 | 备注 |
|---|---|---|
| `/approve` | 自动审查生效时，批准重试一次最近被自动审查拒绝的操作 | |
| `/cloud` | 把聊天放到云端跑 | 云端执行可用时 |
| `/cloud-environment` | 选聊天用的云环境 | |
| `/compact` | 压缩当前聊天的上下文 | |
| `/fast` | 开或关目录提供的 Fast 服务档 | 可用时 |
| `/feedback` | 打开反馈对话框，提交反馈，可以带上日志 | |
| `/fork` | 把一个本地聊天复制成一个新的本地聊天 | |
| `/goal` | 给 Codex 设一个持续工作的目标 | |
| `/ide-context` | 开或关自动的 IDE 上下文 | |
| `/init` | 给当前项目生成 `AGENTS.md` 骨架 | |
| `/local` | 在本地工作区里跑 | |
| `/mcp` | 打开 MCP 状态，看已连接的服务器 | |
| `/memories` | 配置聊天能不能使用或生成记忆 | Memories 可用时 |
| `/model` | 选当前聊天的模型 | |
| `/plan` | 切换计划模式，做多步规划 | |
| `/project` | 给新聊天选项目 | |
| `/reasoning` | 选当前聊天的推理强度 | |
| `/review` | 进入代码审查模式：审未提交的改动，或和基准分支比 | 只在打开的项目在 Git 仓库里时才出现 |
| `/side` | 开一个临时的旁路聊天，不打断主聊天 | |
| `/status` | 显示聊天 ID、上下文用量、速率限制 | |
| `/worktree` | 在一个新的 Git worktree 里跑 | |

和命令行比，有两处不一样。

项目：命令行把启动它的目录当作聊天的项目，想显式指定就加 `--cd <directory>`，短参数是 `-C`。扩展把 IDE 打开的文件夹或工作区当作本地项目，多根工作区里要给聊天选工作区根。两者都不提供网页和桌面应用的 Projects 视图。

审查范围：扩展里 `/review` 只有两种，对比你选的基准分支，或者审工作区里未提交的改动。命令行多两种，审某一次提交的确切变更集，以及按你给的自定义指令来审；它审未提交的改动时，已暂存、未暂存、未跟踪的文件都算在内。

### 设置全表

两层设置，别放错地方：

- **Codex settings** 管 agent 的行为，和命令行共享：模型、推理强度、权限、沙箱、MCP 服务器、个性化。Codex 从 `config.toml` 里读。
- **编辑器设置** 管扩展在 VS Code 和兼容编辑器里的行为，用编辑器设置系统里的 `chatgpt.*` 键。

打开 Codex 设置：点 Codex 侧栏的齿轮，选 **Codex Settings**。常用的 agent 控制在这个面板里改，想直接改当前生效的那层配置，点 **Open config.toml**。`config.toml` 的分层顺序和全部键见 [配置详解](./05-配置详解.md)。改编辑器设置：打开编辑器的设置，搜 `@ext:openai.chatgpt`、`Codex` 或者设置名，然后改值。

| 设置 | 类型 | 默认值 | 取值 | 何时用 |
|---|---|---|---|---|
| `chatgpt.commentCodeLensEnabled` | 布尔 | `true` | 开或关 | 在 `TODO` 注释上方显示 CodeLens，让 Codex 顺手处理它们 |
| `chatgpt.openOnStartup` | 布尔 | `false` | 开或关 | 扩展启动完就把焦点放到 Codex 侧栏 |
| `chatgpt.followUpQueueMode` | 枚举 | `queue` | `queue`、`steer`；旧值 `interrupt` 按 `steer` 处理 | 它运行时你发的消息是排队等下一轮，还是引导当前这轮 |
| `chatgpt.composerEnterBehavior` | 枚举 | `enter` | `enter`、`cmdIfMultiline`、`cmdAlways` | 回车总是发送；多行提示词要 Cmd 或 Ctrl 加回车才发送；每条都要加修饰键 |
| `chatgpt.reviewDelivery` | 枚举 | `inline` | `inline`、`detached` | `/review` 在当前聊天里跑，还是另起一个审查聊天 |
| `chatgpt.localeOverride` | 字符串 | 自动检测 | 语言代码；留空就自动检测 | 要指定 Codex 界面的语言 |
| `chatgpt.runCodexInWindowsSubsystemForLinux` | 布尔 | `false` | 开或关 | 仅 Windows：仓库和工具在 WSL2 里，或者需要 Linux 原生的工具；改了会重新加载 VS Code |
| `chatgpt.cliExecutable` | 字符串 | 未设 | Codex 命令行可执行文件的路径 | 只在开发 Codex 命令行时用；手动覆盖内置的可执行文件会让扩展的一部分功能失效 |
| `chat.fontSize` | 数字 | 编辑器默认 | 字号 | 侧栏里的聊天正文和输入框 |
| `chat.editor.fontSize` | 数字 | 编辑器默认 | 字号 | 聊天里渲染的代码片段和 diff |

`chatgpt.*` 这些键属于扩展，不进 `config.toml`。扩展也认 VS Code 内置的聊天字体设置。

follow-up 那一项还有个临时开关：按 Cmd 或 Ctrl 加 Shift 加回车，这一条消息反转一次排队或引导的行为。桌面应用的 **Follow-up behavior** 管的是同一件事，桌面应用这边的默认值资料里没有给出。

## 长任务怎么管

原则只有一条：给它一个清楚的结果、约束和完成标准，相关的工作留在同一个聊天里。这样它能用同一份上下文决定下一步，也才能判断什么时候算做完。

**目标模式。** 在桌面应用、命令行、IDE 扩展里输入 `/goal` 就进入目标模式。目标文本既是第一条提示词，也是任务的完成标准。桌面应用里，输入框上方有一条进度行，它干活时你可以暂停、恢复、编辑目标或者清除，也可以接着发消息补上下文、调约束。

结果还不太清楚的时候别急着定目标，先用 `/plan`：让它反过来采访你，把约束问出来，整理成一个有可度量成功标准的目标，再用 `/goal` 启动精炼后的版本。

| 目标要素 | 写什么 |
|---|---|
| 结果 | 写你要的结果，而不只是它该做的动作 |
| 约束 | 必须用的工具、边界、兼容性要求、要避开的做法 |
| 验证 | 证明工作完成的测试、度量或评审标准 |

一个合格的目标长这样：

```text
把这个代码库从 JavaScript 迁到 TypeScript。保持现有行为不变，
严格模式下编译通过且不出现显式的 any 类型，完整测试套件全部通过。
```

**过程中怎么干预。** 要一份进度回顾或者解释，又不想打断主聊天，开一个旁路聊天。预感要断网了，先把目标暂停，回来再恢复。

**它不会因此更有权。** 启动目标不会给 ChatGPT 更大的访问范围，它保持同样的沙箱和审批策略，需要你拍板时就停下来。配了自动审批审查的话，一个独立的审查者可以评估符合条件的请求，而不扩大这些边界；被它拒了的操作，可以用 `/approve` 批准重试一次。

**并行。** 每个聊天有自己的上下文、消息、结果和目标。几个聊天可以同时跑，但别让两个聊天改同一批文件，并行写代码的聊天用 worktree 各给一份检出。本地跑的任务，设置里打开 **Prevent sleep while running**，再用宠物或者系统通知看它什么时候需要你。

宠物的浮层能显示四种状态：Running、Needs input、Ready、Blocked，你手头在别的应用里也瞄得到。侧栏铃铛的 Activity 视图把未读、运行中、等你回复的聊天集中在一处，能按 Work、Chat、Pinned、Scheduled 筛选，看完一键全标已读。

| 管法 | 适合 | 结果在哪看 |
|---|---|---|
| `/goal` | 一次性的大目标，有明确的完成标准 | 当前聊天的进度行 |
| 聊天内定时任务 | 按节奏回到同一个聊天续跑，从分钟级到每周 | **Scheduled** |
| 独立定时任务 | 每次都从头开始的例行检查，可以跨多个项目 | **Scheduled** |
| Handoff | 把活挪到后台的 worktree，或者另一台主机 | 聊天头部 |

定时任务的细节见 [Cloud 与自动化](./09-Cloud与自动化.md)。桌面应用的定时任务要用本地文件，电脑就得开着、应用就得在跑。

两条和无人值守有关的提醒。定时任务跑的时候没人盯着，用的是你默认的沙箱设置，所以从最窄的一档开始，任务跑不通再放宽，别一上来就给完全访问。选了 worktree 的定时任务，调度一频繁 worktree 会越积越多：不再需要的运行就归档，不打算保留它 worktree 的运行就别钉住。

## 项目与聊天

**什么时候建项目。** 工作会持续一段时间、产出不止一样、或者依赖同一批文件和来源，就建一个项目。自包含的一次性提问，不用项目。每个独立的结果开一个单独的聊天，消息和产出才聚焦，项目负责把相关工作拢在一起。

**本地项目可以挂多个文件夹。** 打开项目的菜单，选 **Edit project**，点 **Add folder** 可以附加多个文件夹，ChatGPT 能读改每一个。把鼠标移到某个文件夹上选 **Make primary**，它就成了默认工作目录。新聊天从主文件夹开始，Codex 也以它为 Git 操作的默认位置，并且只从这里自动发现 `AGENTS.md`、skills 和 `config.toml`。次文件夹可以搜、读、改，但里面的项目文件不会被自动发现。这一条最容易漏：把配置放进次文件夹，Codex 是看不见的。

| 情况 | 建议 |
|---|---|
| 相关的工作分散在几个地方，比如应用和它的文档、网站和它的后端 | 一个项目挂多个文件夹 |
| 工作互不相关，或者每个聊天只该看到仓库的一部分 | 分开建项目，上下文才聚焦 |
| 项目在远端 | 远程项目目前只支持一个文件夹 |

PR 和 worktree 的动作针对的是主仓库。在 worktree 里开始聊天，其它文件夹仍然挂着。

**组织。** 钉住项目，让它留在侧栏靠前的位置，Projects 视图里也能钉；常回去的聊天也钉住，哪怕项目里不断有新聊天；给聊天起一个描述结果的名字，比如「三季度发布简报」「结账页无障碍审查」；记不住标题但记得某句话或分支名，用 **Search chats**；做完的聊天归档，从项目菜单选 **Archive chats** 可以整批归档。钉住只是改变它在侧栏的位置，不增加上下文，也不改变 ChatGPT 能访问什么。归档的聊天到 Settings > Archived chats 里恢复。

**不建项目直接聊。** Codex 里点 Recents 旁边的 **New chat**，适合自包含、不需要共享项目文件、指令或文件夹访问的工作。几个聊天要依赖同一份上下文时，还是先建项目。

**Quick chat。** 把鼠标移到 New chat 上，点右边的 Quick chat 图标，或者按快捷键，开的是一个普通的 ChatGPT 聊天，不进 Codex 侧栏。在 New chat 里可以打开一个已有的 ChatGPT 聊天，把它加进某个 Codex 聊天。

**同步不等于访问文件。** 跨设备继续 Work 会话时记两条：同步一个会话，不会把整个本地文件夹上传，也不会让它出现在另一台电脑上；继续一个任务之前，先看清它能访问哪些来源和工具。Work 的会话历史和 Codex 的历史是分开的。

**锁定聊天在这里用不上。** 锁定功能能把对话排除在正常历史和搜索之外，用账号 PIN 才能回来，但它只支持符合条件的云端 Chat 和 Work 对话。本地的 Work 对话和 Codex 对话都不支持。

最后一条，也是最重要的一条：项目和 worktree 只是组织工作的方式，真正决定本地命令能读什么、改什么、能不能联网的，是沙箱。

| 要带进来的上下文 | 桌面应用 | IDE 扩展 |
|---|---|---|
| 文件、图片 | 直接附到聊天，只对这一次请求有用就这样做 | 按住 Shift 把图片拖进输入框 |
| 编辑器里打开的文件、选中的代码 | 资料未列 | 自动带上，`/ide-context` 开关 |
| 其它服务的上下文和动作 | 装插件 | 资料未列 |
| 自家的工具 | 配 MCP 服务器，见 [MCP 与 Hooks](./07-MCP与Hooks.md) | 配 MCP 服务器，和命令行共用配置 |
| 过往聊天里有用的经验 | 可用时打开 memories | 用连接的 Codex 主机上的 memories |

## 图片输入

任务依赖视觉信息时，把图片加进提示词：报错截图、界面设计图、架构图、现成的素材都算。要同时说清让它看什么、要什么结果，别指望图片自己把任务说完整。

| 端 | 怎么加 |
|---|---|
| 桌面应用 | 按住 Shift 把图片拖进输入框。也可以让它查看你系统里的某张图片，或者用截图工具验证它在另一个应用里做的活 |
| IDE 扩展 | 同样是按住 Shift 拖，扩展才会接住，否则就交给编辑器了 |
| 命令行 | 粘贴到输入框；或者用 `-i` 传一个文件，用 `--image` 传一个或多个文件，多个路径用逗号分隔，或者重复 `--image`。支持 PNG、JPEG 等常见格式 |

命令行的写法放在一起对照：

```bash
codex -i screenshot.png "Explain this error and suggest the smallest fix"
codex --image before.png,after.png "Compare these states and list the regressions"
```

提示词围绕图片写三件事：图里是什么，重点看哪里，要什么输出和约束。图不止一张，逐张指明，并说明怎么比。比如：

```text
把这个结算页面和设计稿对比。只修间距和字体，不改行为。改完用新的截图验证结果。
```

分清两个功能：要它看一张参考图，用图片输入；要它生成或者编辑图片，那是图片生成。

## 语音与 Codex Micro

### ChatGPT Voice

它由 GPT-Live 驱动，可以在 Chat、Work 和 Codex 里用嘴说：开始一件活、查进度、改方向，不用切回键盘。套餐上，桌面应用里的 Voice 面向 Plus、Pro、Business、Edu 和 Enterprise，其中 Enterprise 和 Edu 先有两周的抢先体验期，之后才默认可用；手机和桌面主机配对之后，iOS 上也能用。能不能用还看灰度进度和工作区设置。

开始说，四步：

1. 在桌面应用里打开要讨论的 Codex 任务，或者开一个新聊天。
2. 已有任务里选 **Start voice chat**，新聊天里选 **Start new voice chat**。
3. 第一次用，授权麦克风，选一个声音，macOS 上还要过一遍屏幕上下文的设置。
4. 开口。说完点 **Stop voice chat**。

已有 Codex 任务里的语音还在灰度中。可用时，你能对一个本来是打字开始的任务直接说话，它沿用这个任务的对话和你选的模型，讨论进度或者改方向都不用另起任务。找不到 **Start voice chat**，先把桌面应用和跑这个任务的 Codex 主机都更新一下；还不行，就新开一个语音聊天，或者用语音听写把话转成提示词。快捷键在 Settings > Voice > Voice chat hotkey 里设。

**它能替你调度。** 对话是自然轮替的，可以打断、追问、改方向。它能另起任务干长活，能查已有的任务，能发后续指令，进度、阻塞和结果都会带回你的语音对话里。你也可以说「让我跟那个在审测试的任务聊聊」，再说「带我回上一个任务」，前提是目标任务支持语音，而且在已连接的主机上可用。它指挥的那些任务，用的还是各自原来的权限。

**让它看你的屏幕。** macOS 上到 Settings > Voice 里打开 **Screen context**，然后说一句「看看这个」，它会给你最前面的窗口拍一张 appshot 当上下文。注意两点：appshot 可能包含窗口的图片和可访问的文本，包括可见滚动区域之外的内容；系统会要 **Screen & System Audio Recording** 和 **Accessibility** 权限。含敏感信息的窗口别分享。组织可以把这个能力关掉。

**和语音听写的区别。** 想和它一来一回地聊，用 Voice；只是想把话转成提示词再发送，用语音听写。

**限制。** 整个桌面应用同一时间只能有一个语音聊天。起不来的时候按顺序查：套餐、灰度、工作区是否支持；麦克风权限；是不是另一个窗口里已经有一个语音聊天。

### Codex Micro

这是 Codex 和硬件厂商 Work Louder 的限量合作款，一个带发光键的小键盘。接上桌面应用之后，查看聊天、切换聊天、语音输入、触发常用的动作或 skill，手都不用离开键盘。

设置五步：打开桌面应用；按一下背面按钮开机；用 USB-C 线连上，或者配蓝牙，然后按应用里弹出的引导走；macOS 上提示时允许 **Input Monitoring**，ChatGPT 才能响应按键；打开 Settings > Codex Micro，设置 Agent Keys 跟随或触发什么，自定义 Command Keys、摇杆和拨盘，调灯光和语音。默认按住拨盘一会儿就能打开这个设置，也可以点账户名旁边的 Micro 图标。

**蓝牙有三个信道。** 按一下背面按钮开机；按住左下边缘的触控三秒，底部灯变蓝表示进了蓝牙模式；点触控选信道 1、2 或 3，信道灯快闪表示可以配对；到电脑的蓝牙设置里连上；信道灯常亮就配好了。选择器五秒没操作会自动关，想换到另一个已配对的信道，就再打开选择器选一次。想用 USB-C，打开选择器后点触控，到底部灯变白。Micro 还处在蓝牙模式时插上 USB-C 线只是充电，不会切成有线。

**Agent Keys：六个磨砂键，一个键盯一个聊天。** 键会亮起它盯的那个聊天的状态：

| 灯 | 状态 | 含义 |
|---|---|---|
| 白 | Idle | 聊天空闲 |
| 蓝 | Thinking | ChatGPT 在干活 |
| 绿 | Complete | 聊天完成了，有没读的更新 |
| 琥珀 | Requires input | 需要你批准或回复 |
| 红 | Error | 出错了 |
| 灭 | 没分配聊天 | 这个键不盯任何聊天 |

按一下切到那个聊天，不把 ChatGPT 窗口提到前面；350 毫秒内按两下，切换并提前。想在第一下就提前，在设备设置里打开 **Focus ChatGPT with a single tap**。当前选中的聊天，它的键按状态色呼吸。出厂默认，六个键盯最近更新的六个聊天，钉没钉都算。设备设置里的 **Agent keys** 可以换成别的排法：

| 选项 | 行为 |
|---|---|
| Most recent chats | 盯最近更新的六个聊天，不论有没有钉住 |
| Pinned chats | 盯 **Pinned** 里的前六个 |
| Priority chats | 等输入的、未读的、活跃的排前面 |
| Custom assignments | 每个键指定一个聊天、快捷键、物理按键动作或者已启用的 skill；按一下没分配的键就开新聊天，聊天一开始就分给这个键 |

**Command Keys：六个默认动作。**

| 键 | 默认动作 |
|---|---|
| Fast | 开或关 Fast 模式 |
| Approve | 批准当前请求 |
| Decline | 拒绝当前请求 |
| Fork | 把当前聊天接到一个新聊天里继续 |
| Mic | 开始按住说话 |
| Codex | 发送输入框里的消息 |

Mic 键用的是你电脑的麦克风，Micro 自己没有麦克风。默认是按住说话，松开就停；350 毫秒内按两下是免提，再按一下停。录音时一圈海绿色的灯在键盘上走，处理你的话时变成移动的白灯，提示词就绪后是常亮的白灯，按 Codex 键发送。设备设置里的 **Microphone key** 下面有 **Voice Chat** 的话，选它就能用 Mic 键开始语音聊天或者开关麦克风，按住不放结束聊天；打开 **Use separate microphone keys**，可以把宽 Mic 键下面的两个开关分开映射。

改键在设备设置的 **Layout** 预览里选一个 Command Key，再选键帽和动作。能开的不少：浏览器、终端、管理聊天、审查改动、Git 和 PR 动作、附加文件或照片、打开插件或定时任务、改推理强度、跑一个已启用的 skill，或者指定别的快捷键。选了别处已经在用的键帽，ChatGPT 会把两者对调，不会让一个键帽出现两次。改完记得把物理键帽也换了。**Reset layout** 恢复默认的 Command Key 和摇杆的分配，不动 Agent Key 的模式和自定义的聊天分配。

**摇杆和拨盘。** 摇杆推得离中心够远，就会触发四个方向之一的动作，每个方向在设备设置里可以换成任何可用的桌面命令或已启用的 skill。

| 方向 | 默认动作 |
|---|---|
| 上 | 开或关计划模式 |
| 右 | 在应用历史里前进 |
| 下 | 显示或隐藏侧栏 |
| 左 | 在应用历史里后退 |

拨盘默认是 **Composer navigation**：转它在一个个输入框控件和选项之间移动，按一下打开或选中。有控件或菜单开着时，拨盘右边紧邻的那个 Agent Key 会亮红，按它取消。拨盘一共四种模式：

| 模式 | 行为 |
|---|---|
| Composer navigation | 在输入框控件之间移动，选中聚焦的控件 |
| Reasoning only | 调推理强度，打开它的滑块或高级选项 |
| Conversation scrolling | 滚动当前聊天，按一下跳到最新消息 |
| Custom assignments | 给左转、右转、按下、长按各指定一个动作或 skill |

除了 **Custom assignments** 模式，按住拨盘都是打开设备设置；在那个模式下，长按执行你分配给长按的动作。

**灯光和电量。** 设备设置里可以调 **Brightness**，**Auto-dim** 可以选 30 秒到 1 小时，也可以关掉自动变暗；默认三分钟后关灯。你用 Micro，或者某个 Agent Key 的状态变了，灯会重新亮起来。Micro 报告电量后，设备设置里和侧栏的 Micro 图标旁边都能看到。

**层。** ChatGPT 用第 1 层。想再配最多五层，给别的应用设快捷键和动作，要靠厂商的 Work Louder Input，它不是 ChatGPT 集成必需的。桌面应用也支持 Creator Micro 2。

## 与 CLI 的配置共用关系

一句话：agent 的配置只有一份，界面的配置各管各的。

| 配置项 | 桌面应用 | IDE 扩展 | 命令行 |
|---|---|---|---|
| 模型、推理强度、权限、沙箱、MCP、个性化 | 设置面板 | Codex Settings 面板，读的是 `config.toml` | `config.toml` |
| 界面自身的行为 | Settings 面板 | `chatgpt.*` 编辑器设置 | 无 |
| 个人指令 | Personalization 里编辑所选机器的 `AGENTS.md` | 同一台主机上的 `AGENTS.md` | `AGENTS.md` |
| MCP 服务器 | 可配 | 与命令行共用配置 | `config.toml` |
| 审查结果的投递 | Settings > General > Code review 里选 Detached | `chatgpt.reviewDelivery` 设成 `detached` | 审查作为一轮出现在对话记录里 |
| 审查用的模型 | 资料未列 | 资料未列 | `config.toml` 里设 `review_model` |
| 一轮结束时调外部程序 | Settings 里的通知选项 | 没有独立控件，在连接的 Codex 主机上配 `notify` | `notify` |
| Codex home（Windows） | `%USERPROFILE%\.codex`，和 Windows 原生命令行相同 | 资料未列 | Windows 原生相同；WSL 里默认是 Linux 的 home |

几条推论，照着做能少走弯路：

- 在 `config.toml` 里改的东西，IDE 扩展和命令行同时生效。想两边行为一致，就改这里。
- `chatgpt.*` 是编辑器设置，写进 `config.toml` 不会生效。
- IDE 扩展用的是它内置的 Codex 可执行文件。除非你在开发 Codex 命令行，否则别动 `chatgpt.cliExecutable`。
- Windows 上，桌面应用和 Windows 原生命令行共用 `%USERPROFILE%\.codex`，配置、缓存的登录、会话历史天然是同一份。WSL 里的命令行默认用 Linux 的 home，和桌面应用不共享。要共享有两条路：把 WSL 的 `~/.codex` 和 `%USERPROFILE%\.codex` 在文件系统层面同步；或者给 WSL 指过去，写进 `~/.bashrc` 或 `~/.zshrc` 让每个 shell 都生效：

```bash
export CODEX_HOME=/mnt/c/Users/<windows-user>/.codex
```

存疑两点：桌面应用的本地环境配置（项目 `.codex` 目录）命令行读不读，资料里没有说；macOS 和 Linux 上桌面应用的 Codex home 在哪，资料里只给了 Windows 的原文。两点都以官方为准。

## 上手路线

把这一篇收成一条可以照着走的顺序：

1. 装好应用，登录。Windows 上把 Git、Node.js、Python 这些常驻工具装齐。
2. 打开一个已经在 Git 仓库里的项目。没有仓库的先建一个，审查面板和 worktree 都用得上它。
3. 进设置做三件事：跑长任务的开 **Prevent sleep while running**；按习惯选 **Follow-up behavior**；把搜索聊天绑上快捷键。
4. 先用 Local 做几处小改动。每改完一轮就看审查面板，习惯「按行留评论，再发一句话说明意图」的做法。
5. 要并行了再上 worktree：给项目配一个本地环境，写好安装脚本，让每个新 worktree 起步就能跑。
6. 活变长了用 `/goal`，写清结果、约束和验证。要离开电脑，就把任务交到云端，手机上接着审。
7. 天天要做的检查，最后才排成定时任务，而且先手动把提示词跑通。

这个顺序的用意是：先用上不需要配置的能力，再去碰那些要配置的。反过来，一上来就配环境、排定时任务，出了问题你分不清是配置错了还是用法错了。

## 踩坑清单

| 症状 | 原因 | 解法 |
|---|---|---|
| 提示 `npm.ps1 cannot be loaded because running scripts is disabled on this system` | PowerShell 的执行策略禁止跑脚本，没用过 Node.js 或 `npm` 的机器常见，Codex 生成了 PowerShell 脚本也会撞上 | 把执行策略放宽到 `RemoteSigned`，改之前先看微软的执行策略说明 |
| 应用的 Git 功能不可用 | Windows 上没装原生 Git | 在 PowerShell 或 `cmd.exe` 里执行 `winget install Git.Git` |
| 从 `\\wsl$\` 打开的项目识别不到 Git | Windows 原生 agent 配上了 WSL 文件系统里的项目 | 项目放到 Windows 原生盘，WSL 里通过 `/mnt/<drive>/...` 访问 |
| 切到 WSL 后行为没变 | 改了 agent 的设置没重启应用 | 重启应用 |
| 换了默认终端没生效 | 只对新开的终端会话生效 | 重启应用，或者开一个新聊天 |
| WSL 里的命令行看不到桌面应用的配置和会话 | 两边的 Codex home 不是同一个目录 | 同步两边的 `.codex`，或者在 WSL 里设 `CODEX_HOME` |
| 打开对话框里找不到 Cmder | 它不在开始菜单里 | 右键 Cmder 选 **Add to Start**，重启 Codex 或重启电脑 |
| worktree 里报 `fatal: 'feature/a' is already used by worktree` | Git 一个分支同一时间只能在一个 worktree 里检出 | 想在本地检出就用 Handoff，别两头同时检出 |
| worktree 里缺 `.env` 这类被忽略的文件 | Handoff 走的是 Git 操作，`.gitignore` 里的文件不跟着走 | 在 `.worktreeinclude` 里列出要复制的路径 |
| 磁盘被 worktree 吃满 | 默认保留最近 15 个，每个都有整套文件和依赖 | 调低上限，归档不用的聊天，把 Worktree root 换到大盘 |
| 旧 worktree 被删了，聊天记录还在 | 自动清理前 Codex 存了快照 | 重新打开那个聊天，选恢复 |
| 审查面板打不开 | 项目不在 Git 仓库里 | 按应用的提示建一个 |
| 图片拖进 IDE 没进聊天 | 没按 Shift，被编辑器接走了 | 按住 Shift 拖 |
| 语音聊天起不来 | 套餐、灰度或工作区不支持；麦克风没授权；另一个窗口已经有语音聊天 | 按这个顺序逐项确认 |
| Micro 的 Agent Keys 没反应 | macOS 没给 Input Monitoring | 系统设置里给 ChatGPT 打开，退出重开应用 |
| Micro 时断时续 | 键盘工具或安全软件占用了它。官方文档点名 Karabiner 和 Logitech Options+ 在拿到输入监控权限时会干扰 | 退出键盘工具，或临时关掉它的输入监控，再重连；受管理的电脑找 IT 查设备规则 |
| 多台主机共用 NFS 上的 home，会话列表或目标损坏 | 多台主机同时以 WAL 模式打开了 SQLite | 迁移到 `DELETE` 模式，或者把 SQLite 放本地盘 |
| `codex migrate-nfs-db` 报锁不上数据库 | 有别的客户端在写，或者挂载不支持跨主机锁 | 停掉所有客户端，用 `findmnt -T` 确认是 NFS，请存储管理员验证锁 |
| IDE 里改了 `chatgpt.*` 不生效 | 写进了 `config.toml` | `chatgpt.*` 是编辑器设置，到编辑器的设置里改 |
| 次文件夹里的 `AGENTS.md` 没生效 | Codex 只从主文件夹自动发现项目文件 | 把那个文件夹设成主文件夹，或者把文件挪过去 |

## 参考来源

以下均为 OpenAI 官方页面，核实日期 2026-11-24：

- [ChatGPT desktop app](https://learn.chatgpt.com/docs/app)
- [Settings](https://learn.chatgpt.com/docs/reference/settings)
- [Projects and chats](https://learn.chatgpt.com/docs/projects)
- [Local environments](https://learn.chatgpt.com/docs/environments/local-environment)
- [Worktrees](https://learn.chatgpt.com/docs/environments/git-worktrees)
- [Integrated terminal](https://learn.chatgpt.com/docs/integrated-terminal)
- [Long-running work](https://learn.chatgpt.com/docs/long-running-work)
- [Image inputs](https://learn.chatgpt.com/docs/image-inputs)
- [Code review](https://learn.chatgpt.com/docs/code-review)
- [Notifications](https://learn.chatgpt.com/docs/notifications)
- [IDE 开发者设置](https://learn.chatgpt.com/docs/developer-settings?surface=ide)
- [IDE 开发者命令](https://learn.chatgpt.com/docs/developer-commands?surface=ide)
- [VS Code 扩展市场页](https://marketplace.visualstudio.com/items?itemName=openai.chatgpt)
- [ChatGPT 下载页](https://chatgpt.com/download/)
- Windows 应用、NFS 主目录、ChatGPT Voice、Codex Micro、Codex environments 几页的地址以[官方文档索引](https://learn.chatgpt.com/llms.txt)为准

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。