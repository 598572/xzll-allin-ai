# 浏览器与 Computer Use：让 Codex 看懂页面、动手操作，并把边界守住

> 对照 OpenAI 官方文档 [Browser](https://learn.chatgpt.com/docs/browser)、[Browser extension](https://learn.chatgpt.com/docs/chrome-extension)、[Annotations Extensibility](https://learn.chatgpt.com/docs/annotations-extensibility)、[Managed configuration](https://learn.chatgpt.com/docs/enterprise/managed-configuration)，以及 Computer Use、Appshots、Site tools、Web search、Image inputs、Desktop browser policies 各页（入口见[官方文档索引](https://learn.chatgpt.com/llms.txt)）核实，核实日期 **2026-11-24**；版本以官方为准。

命令行和结构化集成搞不定的任务，才轮到“看屏幕、点鼠标”。Codex 在桌面上给了四种能力，各管一段。先把它们分开，再把每一道权限闸和安全边界讲透。

## 四种能力怎么分工

| 能力 | 是什么 | 在哪跑、用什么身份 | 典型场景 |
|---|---|---|---|
| 内置浏览器 | ChatGPT 桌面应用自带的浏览器，随应用自动安装 | 桌面应用内；独立的浏览器 profile，不共享你日常浏览器的标签页和会话 | 预览本地 web 应用、对着渲染结果留批注、让它替你操作网站 |
| 浏览器扩展 | 装在你日常浏览器里的 ChatGPT 扩展 | Chrome、Edge、Brave、Opera、Vivaldi；用你已登录的网站身份 | 已登录的系统：内部工具、CRM、邮箱 |
| Computer Use | 看并操作图形界面 | macOS 和 Windows 的桌面；按应用逐个授权 | 测桌面应用、复现只在图形界面出现的 bug、跨应用的流程 |
| Appshots | 把最前面的应用窗口发给聊天 | macOS 和 Windows 的桌面应用 | 正在别的应用里干活，想把当前上下文递给 ChatGPT |

一句话分：看网页用内置浏览器；要你的登录态用扩展；出了浏览器、要动桌面应用用 Computer Use；只想递一张带文字的截图当上下文，用 Appshots，它只采集不操作。

选型时按四条判断走，每条都有官方原话撑着：

1. 目标应用有专用插件或 MCP 服务器，优先用它。结构化集成更适合数据访问和可重复的操作。
2. 自己在本地开发的 web 应用，先用内置浏览器。
3. 需要已登录的浏览器上下文，再用你自己的浏览器。ChatGPT 自己也会按任务切换：有专用集成用插件，要登录态用你的浏览器，访问 localhost 用内置浏览器。
4. 必须看或操作界面本身，才上 Computer Use。

两个别混进来的“浏览器”：Codex CLI 和 IDE 扩展里没有浏览器，要用得打开 ChatGPT 桌面应用；ChatGPT Work 在网页和移动端用的是云端另一台电脑上的浏览器，不在本章范围内。

四条判断为什么这样排，说到底是在比“三种操作方式各有多贵”。

结构化集成最便宜：插件和 MCP 服务器把网站的能力变成带参数的工具调用，传的是数据，不经过“看页面、找按钮、点下去”。它快，结果稳定，重复执行不会因为页面改版而失效。内置浏览器贵一些：模型要读渲染后的页面，但好处是你和它看的是同一个页面，它能截图验证自己的改动。Computer Use 最贵也最危险：它越过浏览器这道围栏，直接动桌面应用，而且能影响项目工作区之外的状态。

选错的代价是对称的。能用插件却让模型去点页面，换来的是慢、不稳定，以及把整个页面的内容暴露给模型，页面上的文字就有机会被当成指令。反过来，该用 Computer Use 时硬上命令行，任务会卡在“只有图形界面才能复现的 bug”上，绕不过去。

云端浏览器和桌面的内置浏览器是两套东西，记三点边界就够，免得混淆。它跑在云端另一台电脑上，自己维护 cookie 和登录会话，不用你设备上浏览器的标签页、历史、已存密码和扩展。它的网站权限在 Settings > Cloud browser 里管，三个选项是 Always ask（逐个审）、Auto approve（先检查网站和任务相不相关再放行）、Always allow（不做这步额外审查，官方明说不推荐）。它的限制也更硬：有些网站会拦自动化浏览器或要求验证码；Enterprise 和 Edu 工作区不支持网站登录；Enterprise 管理员还要先为工作区启用云端浏览。

## 一、内置浏览器

### 1.1 能做什么

- 打开网站、收集最新信息、执行操作，主动权在你手里。
- 配合 Computer Use，ChatGPT Work 或 Codex 能直接操作内置浏览器：打开页面、点击、输入、检查渲染状态、截图、在页面里验证自己的工作结果。任务里用 `@Browser` 引用它。
- 做不了的一件事：不能在内置浏览器里自动完成文件上传。

内置浏览器解决的是“你和模型看的是不是同一个页面”。它和聊天并排，你看到的渲染结果就是它读到的页面；它截的图、点的元素，你当场能对得上。这一点是命令行给不了的：命令行只能看到你贴过去的文字。

需要视觉判断的任务，官方建议在模型选择器里选 GPT-6.2 Astra，比如让它拿页面和截图对比，列出差异。

应用部署在云环境时，还有一条相邻的路径：Codex Cloud 的任务带浏览器访问时，可以在云端任务里用浏览器检查你的 web 应用、复现 bug 或验证修复。任务里要给三样东西：启动应用的命令、端口、你要它检查的行为。比如让它打开应用的设置页，改一项偏好并保存，再刷新页面看改动是否保留，然后报告结果，必要时附一张截图。依赖要在准备 Cloud 环境时装好；页面依赖外部服务时，检查环境的网络设置，或者改用本地测试数据。这条路径的细节见 [Cloud 与自动化](./09-Cloud与自动化.md)。

### 1.2 怎么开

| 操作 | 方式 |
|---|---|
| 打开一个浏览器标签页 | 选 New tab 再输入网址；从聊天里点网址；`Cmd + T`（Windows 和 Linux 上是 `Ctrl + T`） |
| 放大或并排 | Enter full view 放大当前标签页，Enter split view 让聊天和页面并排 |
| 全屏回并排，或在聊天旁显示、隐藏标签页 | `Cmd + Shift + B`（Windows 和 Linux 上是 `Ctrl + Shift + B`） |
| 地址栏找页面 | 输入即搜内置浏览器自己的历史；没有匹配的历史结果就搜 Google |

### 1.3 profile、下载与历史

- profile 独立，任务需要账号就在里面直接登录。Settings > Browser 管浏览器数据，以及设备上可用的 profile 导入功能。
- 下载默认进系统的 Downloads 目录，Settings > Browser 里可以换位置，或打开 Ask where to save downloads。
- 历史也是独立的，Settings > Browser 里能搜、能重开页面，Clear browsing data 按时间范围和数据类型清理。ChatGPT 可能请求搜索浏览历史，里面可能有内部 URL 和敏感信息，只在任务确实需要时给。

为什么单独开一个 profile：内置浏览器是给 agent 用的，它读到的每个页面都会成为上下文。和日常浏览器隔开，你已登录的那些网站就不会默认暴露给它；任务确实需要某个账号，再在里面登录，范围由你控制。代价是要重新登录一次，这也是浏览器扩展存在的理由。

### 1.4 与任务配合

把任务说具体：哪个页面、要复现什么、改到哪为止。

```text
Use the browser to open http://localhost:3000/settings, reproduce the layout
bug, and fix only the overflowing controls.
```

本地 web 应用的五步：在集成终端里或用本地环境 action 启动开发服务器；打开本地路由、文件页面或公开页面；对照代码 diff 看渲染结果；在要改的元素或区域上留浏览器批注；让 ChatGPT 处理批注，并把范围收窄。

留批注：浏览器工具栏点 Annotate 进入 Annotation mode，点一个元素或拖拽选一片区域，写下并保存，再在聊天里发消息让它处理。批注要同时说清问题和你要的结果，比如“这个按钮在手机上溢出了，放得下就保持单行，否则换行但别改卡片高度”。文字输入框旁的 Adjust 还能就字体、文字、间距、颜色做更细的样式反馈，在页面上预览后再发送。

每个浏览器任务小到一次能看完：点名页面、路由或 URL；点名你关心的状态（加载中、空、出错、成功）；批注落在确切的元素上；它做完你再看一遍页面；打开本地页面之前，让它先启动或检查开发服务器。

**带着走一遍：一个只在渲染后才出现的布局问题。**

第一步，起开发服务器。在集成终端里起，或者用本地环境的 action。让 ChatGPT 先确认服务起没起来，再去打开本地页面；服务没起就打开，它看到的是连接失败的页面。

第二步，打开页面。点聊天里的网址，或者 New tab 之后手动输入。切到 split view，一边是聊天，一边是页面，代码的 diff 也在手边。

第三步，对着 diff 看渲染结果。问题肉眼可见时，进入 Annotation mode，直接在出问题的元素上留批注。

第四步，发消息让它处理批注，并把范围收窄。官方给的范例是这样一句：

```text
I left comments on the pricing page in the built-in browser. Address the
mobile layout issues and keep the card structure unchanged.
```

第五步，做完再看一遍页面。涉及仓库改动的，用 review pane 检查改动并留意见。

批注怎么写，决定它改得准不准。再给一个官方范例，同样是“问题加期望的结果”：

```text
This tooltip covers the data point under the cursor. Reposition the tooltip so
it stays inside the chart bounds.
```

反例是“这里有点怪”：模型不知道你指的是间距、字号还是层级，只能猜。前者连约束都给了（留在图表边界内），后者要它自己补全约束。

前面那五条为什么都指向“小”：浏览器任务的产出是页面上的一次改动，改动越大，你越难一遍审完；批注落在确切的元素上、点名状态，是在替模型省掉“猜你指的是哪里”这一步。

### 1.5 权限

Settings > Browser > Agent permissions 里设浏览、下载、上传的默认权限，并按网站加例外。移除某个站点的自定义权限，它就恢复默认。组织可以限制这些控制。敏感动作之前 ChatGPT 会先确认：提交信息、购买、改权限、删除数据。

这组设置的粒度值得留意：默认权限是全局的，例外是按网站的。所以常用的做法是默认给紧一点，再给本地开发和少数信任的站点单独放开。浏览、下载、上传这三类默认权限和敏感动作的确认是两回事：前者是你预先给的规则，后者是动作发生前的一次临时确认，官方点名的有提交信息、购买、改权限、删除数据，共同点是做了就难以收回，或者影响的是别人。

### 1.6 开发者模式：受控的 CDP 访问

Developer mode 配合 Computer Use，在 Chrome 和内置浏览器里都能用，给 ChatGPT 受控的 Chrome DevTools Protocol（CDP）访问：剖析 JavaScript、看控制台输出和网络流量、查 DOM 和生效的样式。开启位置是 Settings > Browser > Developer mode > Enable full CDP access。组织禁用了这个设置，本地就开不了，管理员的写法是：

```toml
[features]
browser_use_full_cdp_access = false
```

完整 CDP 会暴露敏感的浏览器内部状态，ChatGPT 用它检查网站前会单独请求明确批准。内置浏览器写 `@Browser`；要在 Chrome 里用，先装扩展再写 `@Chrome`，比如让它用 `@Browser` 抓一份性能 trace、看清网络流量，再定位瓶颈。

Developer mode 回答的是“页面为什么慢、为什么报错”这类问题，它们在 DOM 和样式上看不出来，要靠 JavaScript 的剖析、控制台输出和网络流量。它是在 Computer Use 之上多开的一层能力，所以能用的地方和 Computer Use 一样：Chrome 和内置浏览器。官方给的范例提示词：

```text
This app is slow. Use @Browser to capture a performance trace and inspect
network traffic, then identify the bottleneck.
```

为什么“完整 CDP”要单独批准、还能被组织整体关掉：CDP 是浏览器的调试接口，拿到它就能读到敏感的浏览器内部状态。所以个人使用时，ChatGPT 每次用它检查网站之前都要过一道明确的批准，批准之前要看清三样：哪个站点、哪个任务、请求的范围。

## 二、浏览器扩展

### 2.1 支持矩阵

| 浏览器 | 标签页提及、从桌面应用控制浏览器 | Side chat |
|---|---|---|
| Chrome、Edge、Brave、Vivaldi | 支持 | 支持 |
| Opera | 支持 | 不支持，任务从桌面应用发起 |

先更新 ChatGPT 桌面应用，再去设置别的浏览器。浏览器的可用性取决于灰度 rollout 和工作区设置。

扩展和内置浏览器怎么分，一句官方原话就能说清：要在 Chrome、Edge、Brave、Opera 或 Vivaldi 已经开着的标签页里干活，或者要用你日常的浏览器 profile，用扩展；让 ChatGPT 操作它自己的内置浏览器，写 `@Browser`。前者拿到的是你的登录态，代价是它做的事都算在你的账号上。

### 2.2 安装四步

1. 装好浏览器，打开桌面应用的 Settings > Computer Use。主列表里没有你的浏览器，展开 More browsers。
2. 选中浏览器，按提示装所需的插件。
3. 点浏览器旁的 Install，打开它的扩展商店页，装 ChatGPT 扩展，逐条看浏览器的权限提示。
4. 回到 Computer Use，确认浏览器显示的是 Manage。开一个 ChatGPT Work 或 Codex 聊天，用 `@` 选中浏览器。要用装了扩展的那个 profile。

浏览器旁的开关决定它出不出现在 `@` 菜单里，Manage 管的是网站权限。发起任务就是在 `@` 菜单里选浏览器，比如“@Edge 打开 Salesforce，按这通通话记录更新客户”。

### 2.3 两层权限：扩展向浏览器要的，和 ChatGPT 自己设的

装扩展时浏览器会弹权限确认，Chrome 的提示可能包含：访问页面调试器；读取和更改所有网站上的全部数据；读取和更改所有已登录设备上的浏览历史；显示通知；读取和更改书签；管理下载；与协作的本机应用通信；查看和管理标签组。这些是浏览器层面的能力边界，ChatGPT 在任务里使用网站或浏览历史之前，仍然走它自己的确认、设置、允许列表和阻止列表。

网站访问：默认每接触一个新网站都先问，提示按网站主机给出，比如 `example.com`。

| 选项 | 效果 | 判断 |
|---|---|---|
| Allow once | 用一次 | 默认选它 |
| Allow for this site | 这个网站以后不再问 | 确认是自己的内部系统再给 |
| Allow for all sites | 所有网站都不再问 | 官方标为高风险，只有信任 ChatGPT 能操作浏览器里打开的任何网站时才选 |
| Decline | 不让用 | 不认识的站点直接拒 |

Settings > Computer Use 里浏览器旁的 Manage 管两份名单，受支持的浏览器共用：允许列表里的域名不再询问，阻止列表里的域名不该使用。

从名单里拿掉的含义也分两种：从允许列表移除某个域名，ChatGPT 用它之前会重新询问；从阻止列表移除，ChatGPT 可以再问，而不是把这个域名当成已经被拦下。

四个选项怎么选，看的是“这个站点被误操作的代价”乘以“你用它的频率”。默认那一项不留任何持久状态，试错成本最低，所以不认识的站点从它起步。天天要它操作的内部系统，才值得升级成按站点记住。按站点记住和全局放行的区别在出错时的半径：前者最坏是某一个系统里的一次误操作，后者是浏览器里开着的任何一个网站。

浏览历史同样标为高风险。历史可能含敏感遥测、内部 URL、搜索词；放行后相关条目会成为任务上下文，页面上的恶意内容会增加它把这些数据复制到别处的风险。ChatGPT 要用浏览历史时会询问，范围限定在这次请求，没有“始终允许”选项。OpenAI 不单独保存扩展浏览器操作的完整记录，只有浏览器活动成为上下文的一部分时才存储。

还有一条和记忆有关的设定：Computer Use 跟随你的 Memories 设置。开着时，它可以在浏览器里用到相关的已保存记忆；关掉，浏览器控制就不使用记忆。

### 2.4 Side chat 与标签页

Side chat 在 Chrome、Edge、Brave、Vivaldi 里可用：打开要处理的页面，从浏览器工具栏或 Extensions 菜单选 ChatGPT（macOS 也可以按 `Cmd + Shift + .`），直接提问或派任务，面板跟着那个标签页走。在桌面应用里提及一个打开的标签页，ChatGPT 就把那个页面当上下文；也能选中一段文字带进聊天，或右键页面选 Ask ChatGPT。

两边是通的：在 side chat 里开的会话，在 ChatGPT 桌面应用里也能找到；桌面应用里最近的会话，也能在 side chat 里打开，接着做。选中一段文字带进聊天，是为了只问这一段，不用把整个页面都交给它。页面上有带字幕的视频时，ChatGPT 能用视频带时间戳的字幕转录来解释、总结或回答问题。

### 2.5 排障

连不上浏览器，先确认目标网站不在 Settings 的阻止列表里。不在的话依次查：更新桌面应用（装了多份就每份都更新，或删掉不用的）；重启浏览器并确认 side chat 能加载；Settings > Computer Use 里浏览器要显示 Manage，`@` 菜单里没有它就打开它的开关；当前 profile 得是装了扩展的那个；开一个新聊天再试，这能清掉聊天特定的连接状态。还不行就重启桌面应用或重装扩展，仍然不行在应用里运行 `/feedback`，联系支持时带上 chat ID。

Chrome 任务要上传本机文件：Chrome 工具栏点扩展图标，进 Manage Extensions，在扩展卡片上点 Details，打开 Allow access to file URLs，然后重新发起任务。

这七步的顺序是有讲究的，从最常见的原因排到最少见的，每一步对应一个失败点。先更新应用，是因为连接要靠桌面应用和扩展两边对得上，任何一边落后都连不上。开新聊天排在重装之前，是因为连接状态有一部分绑在当前聊天上，换个聊天就不用动扩展。profile 那一条最容易漏：扩展是按 profile 装的，浏览器里切了人，当前 profile 里就没有它。把它排在重启应用之前，是因为换 profile 比重装便宜。

## 三、Computer Use 的安全模型

在支持的地区，Computer Use 在 ChatGPT 桌面应用的 macOS 和 Windows 上可用，配合 ChatGPT Work 和 Codex。它会影响项目工作区之外的应用和系统状态，所以任务要收窄，权限提示要看。

它适合的任务有一个共同点：界面本身就是验证手段，光看文件和命令输出不足以说明结果。官方列了几种：测试正在开发的 macOS 应用、Windows 应用或模拟器里的流程；必须用你的浏览器才能完成的任务；只在图形界面里出现的 bug；要一路点进去才能改的应用设置；插件覆盖不到的应用或数据源；macOS 上在后台跑一个范围明确的任务；跨多个应用的流程。本地开发的 web 应用除外，先用内置浏览器。

### 3.1 三道闸

| 闸 | 谁控制 | 管什么 |
|---|---|---|
| 系统权限 | 操作系统 | 这台机器的界面能不能被看见和操作。macOS 要 Screen Recording（看）和 Accessibility（点击、输入、导航） |
| 应用授权 | 你，逐个应用 | ChatGPT 只能看和操作你允许的应用。任务中首次使用某应用前会请求许可，可选 Always allow |
| 任务沙箱与审批 | Codex 的任务设置 | 文件读取、编辑和 shell 命令仍遵循任务的沙箱与审批设置，Computer Use 不放宽它们 |

三道闸为什么要分开：它们是三个不同层面的许可，谁也替代不了谁。系统权限是操作系统层面的，决定“这台机器的界面能不能被看见和操作”；应用授权是 ChatGPT 层面的，决定“这个 agent 能碰哪些应用”，逐个给、可以撤；任务沙箱与审批是 Codex 任务层面的，管的是文件和命令。所以给齐了系统权限，也不等于它能操作所有应用；反过来，批准了某个应用，它在应用里做的文件读写仍然受任务的沙箱约束。

### 3.2 开启

1. 在桌面应用里切到 Work，或选 Codex。
2. 打开 Settings > Computer use，在 Control 下找 Any App。显示 Install 就点它按提示走；开关关着就打开。应用里显示的是 Computer Use 插件页，就按那一页的提示走。
3. 发起任务。批准过以后还能用的应用，列在同一设置页的 Always-allowed apps。

写明应用、窗口或流程，用 `@Computer` 或 `@AppName` 引用，比如“用 Computer Use 打开这个应用，复现新手引导里的 bug，只修引发它的最小代码路径，每次改完把同一条 UI 流程再走一遍”。

没有 Any App 这一项时，可能只有针对某个浏览器或单个应用的独立开关，它们不授予其他桌面应用的访问权。受管工作区里先问管理员。

开启时的平台差异：Windows 上任务运行期间，让目标应用一直在活动桌面上可见；macOS 上按提示授予 Screen Recording 和 Accessibility。任务进行中，ChatGPT 首次使用某个应用之前会请求许可，敏感或有破坏性的动作之前也可能再问一次。

macOS 上它看不到或控制不了某个应用时，打开 System Settings > Privacy & Security，检查 Codex Computer Use 的 Screen Recording 和 Accessibility 两项。Windows 上，确认目标应用在活动的桌面会话里可见。

### 3.3 Windows 的应用策略

Windows 上，Computer Use 把持久的应用决定存在 `$CODEX_HOME/config.toml`。列出它可以不经提示直接打开的应用：

```toml
[computer_use.windows]
always_allowed_app_ids = ["mspaint.exe"]
```

标识用 Windows Computer Use 报告的 app identifier：桌面应用是可执行文件名，打包应用是 app user model ID。不在列表里的应用照常询问。撤销某个已保存的决定，到 Settings > Computer Use > Always allow 里移除。这张表是本地的 Computer Use 决定，和管理员强制的 `requirements.toml` 是两回事，后者可以直接关掉 Computer Use：

```toml
[features]
computer_use = false
```

旧位置 `$CODEX_HOME/computer-use/config.toml` 里的允许列表条目会迁移进当前设置；它的 `denied` 列表不在当前的策略 schema 里。

### 3.4 前台、后台与锁屏

- Windows：Computer Use 跑在活动桌面上，没法在你继续用同一个 Windows 会话时在后台操作，任务期间它会移动指针、输入、接管前台。想让它在你离开时继续：保持设备解锁并联网，用手机远程查看进度；或者把桌面应用放进 Windows 虚拟机，让它接管虚拟机。
- macOS：可以后台跑。锁屏使用（locked use）默认关着，开了之后 Mac 锁屏时 ChatGPT 仍能用桌面应用，代价是安装一个参与 macOS 解锁流程的 Apple 授权插件。它刻意收窄：不是通用的远程解锁通道，也不让其他应用或本地进程解锁电脑。

锁屏使用的保护：授权窗口短命，只对当前这次解锁尝试有效；自动解锁只在活跃的 Computer Use 轮次里对 ChatGPT 开放；临时解锁期间遮住所有显示器；检测到本地键盘或指针输入，就重新锁屏并暂停自动解锁。

开启和使用分三步：在应用里打开 Settings > Computer Use，启用锁屏使用，它会装一个参与 macOS 解锁流程的 Apple 授权插件；然后在 Mac 锁屏之后，从已连接的设备发起一个用到 Computer Use 的任务。

解锁那一刻发生了什么：任务要在锁屏后访问应用，ChatGPT 先检查这次解锁尝试是不是属于一个活跃的、受信的 Computer Use 轮次，是才临时解锁，同时屏蔽本地使用并保留锁屏的保护；不在这个短窗口里的解锁请求一律拒绝，需要时请你手动解锁。前面四条保护都是围绕这个窗口设计的：窗口短，所以授权插件的权限只在这一次尝试里有效；检测到本地输入就重新锁屏，是为了防止有人在机器临时解锁的那几秒里接手。

### 3.5 硬边界

- 不能自动化终端应用或 ChatGPT 自身，那会绕过它的安全策略。
- 不能以管理员身份认证，也不能替你批准安全与隐私权限提示。
- 通过桌面应用做的改动，要等存盘并被项目跟踪后，才会出现在 review pane。
- 你的 ChatGPT 数据控制设置适用于经它处理的内容，包括 Computer Use 截的图。

被处理的不只是截图。它能看到并操作目标应用的窗口、菜单、键盘输入和剪贴板状态；可见的应用内容、浏览器页面、截图、目标应用里打开的文件，都算任务运行期间它可能处理的上下文。评估风险时按这个范围算，而不是只按“它截了一张图”算。

### 3.6 安全守则

一次只给一个明确的目标应用或流程，随时可以停掉任务或收回电脑。敏感应用不开，除非任务需要；账户、安全、隐私、网络、支付、凭据相关的设置，要在场。Always allow 只给你信任它能自动操作的应用；它开始操作错误的窗口，立刻取消任务。它用你的浏览器时，能操作你已登录的页面，它点的、提交的，网站都算在你的账号头上，像自己亲手操作一样复查。

两条操作上的建议也来自官方的安全守则。想在它干活时继续用自己的浏览器，就让它换一个浏览器，比如内置浏览器，这样它碰不到你已登录的页面。需要密钥的任务尽量别交给它，除非你在场、能逐步批准。Windows 上它工作时会接管前台输入，要用那台桌面就先停下任务，或者用另一台设备、虚拟机。

## 四、Appshots 与注解扩展

### 4.1 Appshots：把最前面的窗口递给聊天

macOS 上同时按两个 Command 键，Windows 上同时按两个 Alt 键，也可以配自定义快捷键。它只捕获最前面的窗口：一张可见窗口的图片，加上该窗口能提供的文字，包括应用在可见滚动区域之外提供的文字。进了聊天它就像一个附件，本地存在会话文件里。

| 行为 | 规则 |
|---|---|
| 发到哪个聊天 | 默认开新聊天；最近 60 秒内和某个聊天互动过，就加到那个聊天；连续拍的进同一个聊天 |
| macOS 要的权限 | Screen & System Audio Recording 用来截图像，Accessibility 用来读文字 |

限制：只在 macOS 和 Windows 的桌面应用里能拍；对 Google Docs、Gmail、Google Sheets、Google Slides 这类应用，可能只拿得到可见的截图。拍下的图片和文字都会分享出去，敏感内容除非任务需要否则别拍。拍不出来就更新应用、检查快捷键和 macOS 的两项权限，然后重启应用。

什么时候用它：手头正在别的应用里干活，需要 ChatGPT 先看到那里才能动手。官方举了四个例子：分享一个 API 参考页，让它照着写脚本；分享邮件或日历视图，让它起草下一步；分享图像编辑器、设计稿或预览窗口，让它修改相关的素材或代码；分享一个说不如看更快的报错、设置面板或应用状态。

拍摄分四步：把要分享的窗口切到最前；按快捷键或自己配的热键；ChatGPT 要求时完成权限设置；然后让它带着这张 appshot 干活。

发到哪个聊天是可以改的。应用设置里的 Appshot destination 可以选 Current chat 或 New chat，或者保持 Automatic，也就是前面表里的默认行为。

两个边界。在 CLI 里续接一个已经含有 appshot 的会话，附件是历史的一部分，但 CLI 不能新拍一张。对 Google Docs、Gmail、Google Sheets、Google Slides 这类应用，只拿得到可见截图时，ChatGPT Work 或 Codex 可以用一个匹配的已安装插件去访问相关内容。

排查时还有一个前提别漏：确认组织允许使用 Appshots。

### 4.2 注解扩展：让网站决定能选什么、带什么上下文

浏览器批注不改代码就能用。Browser Annotation API 让你的网站进一步定制：人们能选什么、反馈附带什么上下文、发送前用什么控件预览改动。ChatGPT Enterprise 和 Edu 工作区，要先由管理员在工作区策略里允许 Site annotation customizations。

先划清边界：不改代码时，人们可以选中页面的一部分、写下评论，发给 Codex 或 ChatGPT Work。Browser Annotation API 是在这之上做的定制，官方给的典型用途是给设计系统的组件预览挂上变体预览，让开发者知道怎么改网站上的组件。按目标选入口：

| 目标 | 对应的做法 |
|---|---|
| 让一张卡片或一组元素作为一个整体被选中 | 选择目标 |
| 让人们选中一个词或一句话 | 文字选择容器 |
| 给选区附带额外的上下文 | 选择元数据 |
| 从自己的按钮打开批注，并带上建议的评论 | 批注请求 |
| 就自己界面上的某一段文字请求反馈 | 文字范围请求 |
| 批注打开时就显示高级控件 | 编辑器默认模式 |
| 预览应用属性，或收集选项 | 自定义控件 |
| 选中画布里绘制的单个对象 | 批注表面 |
| 从网站这边开关 Annotation mode | Annotation mode 控制 |

最后一种做法的写法这里不展开，以官方页面为准。

运行环境：DevDay 2026 版及之后的桌面应用；接口挂在 `document.oai.annotation`，只在安全的顶层页面上有，比如 HTTPS 或 localhost；浏览器在你的页面脚本运行之前就装好了它，逐个方法做特性检测即可，没有就绪事件，也不用轮询。

API 的行为也是为“页面脚本的时序”设计的：各方法同步返回，注册句柄立即可用，批注编辑器可以稍后才加载完；只有批注表面的 `hitTest` 回调可以返回 Promise。所以不需要等就绪事件，也不用轮询，等 DOM 元素建好之后初始化一次就行。

```bash
npm install --save-dev esbuild
npx esbuild annotations.ts --format=esm --outfile=annotations.js
```

```html
<script type="module" src="./annotations.js"></script>
```

**选择目标。** 四个 HTML 属性：

| 属性 | 作用 |
|---|---|
| `oai-annotation-container` | 圈定一组选择规则的范围 |
| `oai-annotatable` | 标在容器内的目标上，可选的值是给用户和模型看的名称，比如让一张图表卡片被当成一个整体选中 |
| `oai-annotation-container-text` | 标在区域上，允许拖拽选文字，不需要值 |
| `oai-annotation-metadata` | 标在已标记的目标上，附带页面上看不见的上下文 |

单独一个 `oai-annotatable` 不改变选择行为，容器才决定规则在哪生效；两个选择属性落在同一个元素上时，文字选择优先。元数据是一个小的扁平 JSON：最多 6 个属性，值只能是字符串、有限数、布尔或 `null`；键最长 64 个字符，字符串值最长 256 个字符；不支持嵌套对象和数组。无效的元数据会被忽略，只放你愿意同时给用户和模型看的内容。

四个属性的配合，看两个官方的 HTML 例子就清楚了。第一个让一张图表卡片作为整体被选中：

```html
<section oai-annotation-container>
  <article id="chart-card" oai-annotatable="Q3 Revenue">
    <h2>Q3 Revenue</h2>
    <p>$120,000 this quarter</p>
    <button type="button">More info</button>
  </article>
</section>
```

鼠标指到卡片里任何位置，高亮的都是整张卡片。`oai-annotatable` 的值是给用户和模型看的名字，取名时要把相邻的对象区分开；不需要名字可以省略。容器划定了规则生效的范围：在容器内，浏览器选的是“指针下方元素所在的、最近的被标记目标”；容器嵌套时用最近的那个容器；容器内没标记的区域生成一条网页批注；所有容器之外的区域保持默认行为。

第二个例子给一个联系人行附带页面上看不见的上下文：

```html
<section oai-annotation-container>
  <div
    id="contact-row"
    oai-annotatable="Alex Morgan"
    oai-annotation-metadata='{"email":"alex@example.com"}'
  >
    <div>Alex Morgan</div>
    <div>Project lead</div>
  </div>
</section>
```

选中其中任意一行文字，选中的是整个联系人行，元数据随批注一起进入对话。官方在这里顺手提了一句：真要发邮件，仍然需要一个已连接的邮件工具。除了前面的限额，元数据还有两条规则：序列化之后最多 2,048 字节；键必须以 ASCII 字母开头，只能含 ASCII 字母、数字、空格、下划线和连字符，词与词之间用单个空格。元数据也可以通过 `request()` 或批注表面的 `hitTest` 结果提供。

**文字选择容器。** 给区域加上 `oai-annotation-container-text`，Annotation mode 下就能在里面拖拽选文字：

```html
<article oai-annotation-container-text>
  <h2>Design guidelines</h2>
  <p>Use consistent spacing between related components.</p>
  <p>Leave more space between separate groups.</p>
</article>
```

松开时选区非空，就打开文字批注编辑器；只点击、没选中文字，不会生成批注；按 Escape 或取消手势，选择作废。几条边界：文字选择遵循页面本来的选择规则，可以越过起始容器；容器不会裁剪选区，也不能让 iframe 内部变得可选；Annotation mode 下输入框仍然可选，但页面上的普通点击和控件的原生动作是被屏蔽的，显式的 `request()` 调用不受影响。文字选择容器只在 Annotation mode 下、并且站点批注能力和站点设置都打开时才生效。

**从自己的按钮打开批注。** `document.oai.annotation.request(target, options)` 要在用户交互里直接调用，先去等一个网络请求会丢掉这次交互。

```typescript
const summary = document.getElementById("delivery-summary") as HTMLElement;
const button = document.getElementById("discuss-delivery") as HTMLButtonElement;

button.hidden = typeof document.oai?.annotation?.request !== "function";

button.addEventListener("click", () => {
  const annotation = document.oai?.annotation;
  if (typeof annotation?.request !== "function") return;

  annotation.request(summary, {
    initialComment: "Explain this delivery estimate.",
  });
});
```

`target` 可以是可见区域内已连接的 HTML 元素，也可以是一个 DOM `Range`；后者必须含非空的可见文字，最多 20,000 个 UTF-16 码元。返回值里只有 `accepted` 一个布尔：它说明浏览器收到并校验了请求，不说明编辑器已经打开，更不说明用户已经发送。打开批注不会给 ChatGPT 发消息，只有用户能提交。

| 选项 | 作用 |
|---|---|
| `mode` | `"advanced"` 打开高级控件，`"default"` 用默认编辑器；文字范围只支持 `"default"` |
| `enterAnnotationMode` | `true` 时进入 Annotation mode，并在取消或发送后留在该模式 |
| `omitScreenshot` | `true` 省掉这次批注的自动截图，默认 `false` |
| `metadata` | 有效的非空元数据会替换目标自带的元数据；对文字范围和 shadow DOM 内的目标无效 |
| `initialComment` | 可编辑的初始评论，最多 240 个 UTF-16 码元 |

`request()` 的三条行为规则。站点发起的请求可能需要用户许可，被屏蔽的批注功能可以在 Site tools > Annotation features 里重新打开。编辑器加载期间，浏览器只保留一个已接受的请求；已经有请求在等、编辑器开着、或者 ChatGPT 正在控制浏览器时，再来一个会被拒。检查返回值时看 `result.accepted` 这个布尔，不要只看返回了一个对象。

**就一段文字请求反馈。** 第一个参数传 DOM `Range`，可以在不改变浏览器文字选择的情况下指向一段文字。这个例子只需要一个高亮的短语，不需要文字选择容器：

```html
<p>
  Your trial includes full access for <mark id="draft-passage">14 days</mark>.
</p>
<button id="discuss-passage" type="button" hidden>
  Ask about highlighted text
</button>
```

```typescript
const passage = document.getElementById("draft-passage") as HTMLElement;
const button = document.getElementById("discuss-passage") as HTMLButtonElement;

button.hidden = typeof document.oai?.annotation?.request !== "function";

button.addEventListener("click", () => {
  const annotation = document.oai?.annotation;
  if (typeof annotation?.request !== "function") return;

  const range = document.createRange();
  range.selectNodeContents(passage);
  annotation.request(range, {
    initialComment: "Explain when this trial ends.",
  });
});
```

范围必须含当前文档里非空的可见文字，并且至少有一部分落在可见页面区域内，最多 20,000 个 UTF-16 码元。折叠的范围、只有空白的文字、被隐藏的选中文字、闭合 shadow root 里的范围都不支持。文字范围只能用默认的文字编辑器：带 `mode: "advanced"` 的请求会被拒绝，元数据也会被忽略。请求被接受后、编辑器打开之前，要让目标文字保持存在，浏览器会再检查一次范围。

**编辑器默认打开哪种模式。** 想让通过浏览器选择界面打开的批注直接带高级控件，在页面的 `<head>` 里加一个标签：

```html
<meta name="oai-annotation-editor-default-mode" content="advanced" />
```

从自己的界面发起的请求，用 `mode: "advanced"`；页面上的 meta 设置不会覆盖请求里的这个选项。还有一条容易误解：默认模式不保证一定是“只有评论”的编辑器，带建议起始值的自定义控件、或者省略了 `currentValue` 的控件，同样会打开控件编辑器。手动的 Adjust、折叠和 Option-click 控件只在 Codex 或 localhost 里有；在 ChatGPT 里打开的托管站点上，注册的自定义控件会自动出现，没有 Adjust 和折叠按钮，页面请求的高级模式照样有效。

**自定义控件。** `registerControls()` 把批注控件关联到一个或多个 DOM 元素上，用来预览应用的属性，或收集随请求一起发送的选择。注册时给 `targets`、`controlsHeading`、`controlsMode` 和 `controls`；`controlsMode` 取 `"replace"` 只显示你的控件，取 `"extend"` 与内置控件并列。每个控件都要有 `type`、`label` 和 `callback`，`callback` 是字符串标识而不是函数：

| 控件 `type` | 值 | 额外字段 |
|---|---|---|
| `color` | 十六进制颜色，如 `"#2563eb"` | 无 |
| `range` | 数字 | `min`、`max`、`step` |
| `select` | 字符串 | `options`，即 `{ label, value }` 数组 |
| `toggle` | 布尔 | 无 |

官方给了两个例子。第一个预览一个共享的间距 token：两张卡片用同一个 CSS 属性，控件直接注册在卡片上，不需要选择属性。

```html
<style>
  #component-preview {
    --card-padding: 16px;
  }

  .preview-card {
    padding: var(--card-padding);
    border: 1px solid #d1d5db;
  }
</style>

<section id="component-preview">
  <article class="preview-card">Profile card</article>
  <article class="preview-card">Summary card</article>
</section>
```

```typescript
const preview = document.getElementById("component-preview") as HTMLElement;
const annotation = document.oai?.annotation;

function previewSpacing(event: Event) {
  const { callback, value } = (
    event as CustomEvent<{ callback: string; value: number | string }>
  ).detail;
  if (callback === "setCardPadding") {
    preview.style.setProperty("--card-padding", `${value}px`);
  }
}

let registration: { dispose(): void } | undefined;
if (typeof annotation?.registerControls === "function") {
  preview.addEventListener("oaiannotationcontrolchange", previewSpacing);
  registration = annotation.registerControls({
    targets: preview.querySelectorAll(".preview-card"),
    controlsHeading: "Card spacing",
    controlsMode: "replace",
    controls: [
      {
        type: "range",
        label: "Card padding (pixels)",
        callback: "setCardPadding",
        reference: "--card-padding",
        min: 8,
        max: 32,
        step: 4,
        currentValue: 16,
      },
    ],
  });
}

function disposeAnnotationControls() {
  preview.style.removeProperty("--card-padding");
  registration?.dispose();
  preview.removeEventListener("oaiannotationcontrolchange", previewSpacing);
}
```

在批注里把 Card padding (pixels) 从 16 调到 24，两张卡片一起变。批注记下标签、引用的属性、新旧两个值。清除预览恢复原来的内边距。移除组件时调 `disposeAnnotationControls()`。

第二个例子只收集一个选择，不做预览：

```html
<p id="email-draft">Draft a follow-up email about the project timeline.</p>
```

```typescript
const draft = document.getElementById("email-draft") as HTMLElement;
const registration = document.oai?.annotation?.registerControls?.({
  targets: draft,
  controlsHeading: "Email options",
  controlsMode: "replace",
  controls: [
    {
      type: "select",
      label: "Email tone",
      callback: "emailTone",
      options: [
        { label: "Professional", value: "professional" },
        { label: "Friendly", value: "friendly" },
        { label: "Direct", value: "direct" },
      ],
      defaultValue: "professional",
    },
  ],
});
```

这个控件不需要事件处理器，因为它不预览页面改动。select 控件有个细节：预览回调收到的是 `option.value`，比如 `"professional"`；批注历史和 ChatGPT 收到的是可见的 `option.label`，比如 `"Professional"`，之前选的和这次选的都是。所以标签要写成能说明每个选项的话，`value` 里的内部 ID 不会作为选项的文字被发送。

省略 `currentValue`，即使保持初始选项，所选的值也会被带上。要预览页面改动的控件，监听从选中元素冒泡的 `oaiannotationcontrolchange` 事件，`detail` 带 `callback`、`value`、`action`：`preview` 把给的值应用上去，`preview-original` 临时回到原状态做对比，`reset` 在预览清除时恢复原状态。预览事件不等于永久修改，保存走应用自己的流程。`dispose()` 只移除注册，不撤销预览改动。

校验是硬性的，不合规会同步抛错：每次注册最多 12 个控件；标签和标题修剪后非空且不超过 80 个 UTF-16 码元；`select` 有 1 到 12 个选项。

完整的限额表：

| 字段或资源 | 约束 |
|---|---|
| 控件 | 每次注册最多 12 个，`callback` 标识互不相同；只用该控件类型定义的字段 |
| 标签和标题 | 控件标签、选项标签、`controlsHeading` 修剪后非空，最多 80 个 UTF-16 码元；不能含控制字符或改变方向的字符 |
| 标识符 | `callback` 修剪后最多 80 个 UTF-16 码元；`reference` 1 到 80 个字符，可用 ASCII 字母、数字和 `_ . / : @ $ # -`，不能有空格 |
| select 的选项 | 1 到 12 个，`value` 互不相同，各不超过 512 个 UTF-16 码元；给的 `currentValue` 和 `defaultValue` 必须是某个选项的 `value` |
| range 的数值 | `min`、`max`、`currentValue`、`defaultValue` 都是 −10,000 到 10,000 之间的有限数；`min < max`；`step` 在 0.001 到 10,000 之间，且不大于 `max - min`；起始值落在范围内，不必和 `step` 对齐 |
| 颜色和开关 | 颜色在 `#` 后是 3、4、6 或 8 位十六进制数；开关只能是 `true` 或 `false` |
| 目标 | 注册时 1 到 128 个，都必须是当前文档里的元素；更新时可以传 `targets: []` 解除关联；每个文档最多 64 个控件注册、1,024 条注册到目标的关联 |
| 序列化后的控件 | 含 `controls`、`controlsHeading`、`controlsMode` 的 JSON 不超过 16,384 个 UTF-16 码元；数据必须能编码成 JSON，不能有函数、符号或大整数 |

**注册项怎么配。** `controlsHeading` 给面板起名，浏览器会修剪它，接受 1 到 80 个字符；不给标题，面板显示元素的 HTML 标签名。标题不会进入发给 ChatGPT 的上下文。

给控件起名有一条原则：按它改的东西命名，而不是按它当前的值。用稳定的属性名或设计角色，不要用会随取值变化的描述，否则值一变标签就不再说明任何东西。`currentValue` 放现在的值，`reference` 放背后的 token 或属性。官方的例子：

```javascript
const pageBackgroundControl = {
  type: "color",
  label: "Page background",
  callback: "setPageBackground",
  reference: "--color-background",
  currentValue: "#f6f3ec",
};
```

`callback` 在同一个注册里保持唯一，以 ASCII 字母开头，只用 ASCII 字母、数字、下划线和连字符。

**起始值。** `defaultValue` 是建议的起始值，初始控件状态以它为准，优先于 `currentValue`。两个都不给时，颜色控件从白色开始，范围控件取最小值，select 取第一个选项，开关为 `false`。`currentValue` 要放属性当前合法的普通值，包括未保存的编辑；不要把预览状态或没输完的内容当基线，浏览器用它计算前后变化和重置。应用状态变了，用 `registration.update({ controls })` 刷新各控件的 `currentValue`。更新只影响之后的批注，已有的批注保留它捕获到的值。

**更新和清理。** `update()` 接受 `targets`、`controls`、`controlsHeading`、`controlsMode` 的任意组合，省略的字段保持原值。组件换了 DOM 元素时用 `registration.update({ targets: newElement })`，因为注册时捕获的是当时存在的元素，不会追踪之后才匹配选择器的元素。传 `targets: []` 解除关联，传 `controls: []` 清空控件。控件事件发给批注捕获的那个元素，更新目标不会把已有的批注重定向；重置事件仍可能在已被移除的元素上触发，挂在它原父元素上的监听器收不到。两个方法都同步返回、没有返回值。

**失败时怎么回滚。** 更新抛错、请求失败或返回 `accepted: false` 时，丢弃这次尝试的提议，恢复之前的控件和提议状态；被拒绝的更新会保留原来的注册，包括它的控件和目标；`dispose()` 之后再 `update()` 同样会抛。请求被接受时保留提议，因为浏览器可能在捕获控件之前先把它排队。异常要在调用处接住，别让普通的编辑功能跟着挂掉。

画布里的对象用 `registerSurface()`：传入宿主元素和一个 `hitTest` 函数，命中就返回带稳定 `id` 的对象，空白处返回 `null`。`hitTest` 可以返回 Promise，但浏览器只等 250 毫秒，超时、出错或结果无效都退回 DOM 选择。

宿主元素必须是安全、顶层文档里已连接的 HTML 元素，在 shadow DOM 之外；批注表面不支持在 iframe 里使用。官方的例子画了一根收入的柱子，只靠 `hitTest` 和一个稳定的对象 ID 让它可被选中：

```html
<canvas id="revenue-canvas" width="480" height="240">
  Revenue this quarter: $120,000.
</canvas>
```

```typescript
const canvas = document.getElementById("revenue-canvas") as HTMLCanvasElement;
const context = canvas.getContext("2d") as CanvasRenderingContext2D;
const bar = { x: 40, y: 60, width: 320, height: 100 };

context.fillStyle = "#2563eb";
context.fillRect(bar.x, bar.y, bar.width, bar.height);

const surface = document.oai?.annotation?.registerSurface?.({
  element: canvas,
  hitTest({ clientX, clientY }) {
    const bounds = canvas.getBoundingClientRect();
    const scaleX = bounds.width / canvas.width;
    const scaleY = bounds.height / canvas.height;
    const rect = {
      x: bounds.left + bar.x * scaleX,
      y: bounds.top + bar.y * scaleY,
      width: bar.width * scaleX,
      height: bar.height * scaleY,
    };

    if (
      clientX < rect.x ||
      clientX > rect.x + rect.width ||
      clientY < rect.y ||
      clientY > rect.y + rect.height
    ) {
      return null;
    }

    return { id: "revenue-this-quarter" };
  },
});
```

在 Annotation mode 里选中这根柱子，它被识别为 `revenue-this-quarter`。ID 在一个表面内要保持稳定。这个回调把画布坐标换算成了页面坐标：`clientX`、`clientY` 是视口坐标，而画布的显示尺寸可能和它的像素尺寸不同，不算这一步，点中和高亮就对不上。

`hitTest` 还能拿到一个 `AbortSignal`（参数名 `signal`），用来取消已经被取代的拾取工作。有两条规则容易出事：浏览器同一时刻只允许一个 `hitTest` 在途，这个名额要等 Promise 落定才释放，即使已经取消或超时。所以被取消的工作也必须让 Promise resolve 或 reject。拾取交给 worker 处理时，worker 的工作被中止后要把挂起的 Promise 了结，否则丢掉一个被取消的响应，就会堵住后面所有的画布拾取。

移动对象或改变缩放之后调 `surface?.invalidate()`，移除集成时调 `surface?.dispose()`，两者都同步返回、没有返回值。只靠 `id` 就足够标识对象；要带上显示名、语义角色、隐藏的上下文或选择边界，返回值可以换成：

```javascript
return {
  id: "revenue-this-quarter",
  name: "Revenue this quarter",
  role: "chart-bar",
  metadata: { metricId: "quarterly-revenue" },
  rect,
};
```

`name` 给用户看，`role` 是简短的语义描述，`metadata` 只在能补充页面上看不到的上下文时才加。`rect` 用相对可见页面区域的 CSS 像素，和 `clientX`、`clientY` 是同一套坐标系，要从场景坐标换算，包括缩放、平移和变焦。

## 五、WebMCP：让 Agent 直接操作你的网站

Site tools 是 ChatGPT 对 WebMCP 标准草案的实现。网站把有用的动作直接提供给 AI agent，你和 agent 操作的是同一个活页面、同一个登录会话。它只在桌面应用的内置浏览器里跑。

| 对比项 | MCP | WebMCP |
|---|---|---|
| 连接谁 | AI 应用连到本地或远程的服务器 | 网站把能力提供给来访的 agent |
| 依赖打开的页面吗 | 不依赖 | 依赖。工具属于提供它的页面，关掉或离开就不可用 |
| 要不要另装另配 | 要配 MCP 服务器或连接 | 不用装服务器，不用另配连接 |
| 适合 | 独立于页面的集成 | 你和 agent 要看同一个东西：编辑画布、看仪表盘 |

三个前提缺一不可：受支持的模型、提供了工具的页面、你的账号或受管工作区的浏览器策略授予的访问。浏览器设置和站点权限照常生效。

用法：在内置浏览器里打开网站，让 ChatGPT Work 或 Codex 帮忙。地址栏的 Site tools 能看到网站提供了什么；有近期活动时选 Recently used 打开 Sources 复查这些调用。给自己的网站加，用 JavaScript 注册一个工具：

```typescript
if (typeof document.modelContext?.registerTool === "function") {
  await document.modelContext.registerTool({
    name: "get_page_title",
    description: "Read the title of the current page.",
    inputSchema: {
      type: "object",
      properties: {},
      additionalProperties: false,
    },
    annotations: { readOnlyHint: true },
    execute: async () => ({ title: document.title }),
  });
}
```

带参数的工具在 `inputSchema` 里描述参数，在 `execute` 里调用应用已有的逻辑。守则：输入收窄，写清副作用，返回足以验证结果的信息；复用应用已有的认证、授权和输入校验；给不支持 WebMCP 的浏览器保留正常界面。

浏览器能在顶层页面、同源 iframe 和跨域 iframe 里发现工具，每个 frame 都必须处在安全上下文里，访问检查针对提供工具的那个源。`exposedTo` 可以省略，省略即对 agent 可见。注册工具用 JavaScript，或者给 HTML 表单加上 WebMCP 属性。

官方文档站自己就提供了一组站点工具，是个现成的参考：

| 工具 | 做什么 |
|---|---|
| `search_openai_docs` | 搜索 OpenAI 文档 |
| `lookup_page` | 按路径或 URL 读一个文档页 |
| `lookup_context` | 读当前的文档路由和选中的文字 |
| `navigate_to_page` | 在当前文档站里打开匹配的页面 |
| `generate_custom_guide` | 启动一份定制的构建或学习指南，返回状态和链接 |

最后一个是异步生成的，拿到链接不代表已经生成完。这组工具也说明了 WebMCP 和 MCP 不是二选一：一个带 MCP 服务器的插件提供不依赖页面的集成，一个网站可以两者都支持。

自己加的时候，从一个应用已经支持的操作开始。官方举了三个方向：让 agent 设置日期范围、查看图表背后数据的仪表盘；让 agent 找到某一节、建议一处修改或留一条待审评论的文档编辑器；让 agent 比较选项、更新行程，而你同时看着地图的旅行规划器。也可以直接让 Codex 来加：描述清楚 agent 应该能做什么，并要求它复用应用已有的逻辑和权限。

网站提供的工具定义和结果都是不可信内容，工具的名字、或它自称只读，都证明不了它实际做什么。内置浏览器里每次工具调用执行前都过一道安全审查，并把调用绑定到发起它的页面和那次工具注册。这些检查降低风险，不会让一个网站变得可信。不想用，在 Settings > Browser > Permissions 里关掉 Enable site tools。

## 六、网页搜索与图片输入的配合

### 6.1 网页搜索

ChatGPT 内置第一方网页搜索工具，官方开篇第一句是：把所有网页结果当作不可信输入。CLI 用 `--search` 给单次运行拉实时结果，搜索以 `web_search` 条目出现在交互记录和 `codex exec --json` 的输出里。

```bash
codex --search "Summarize the latest release notes for this dependency"
```

本地 Codex 聊天默认启用缓存搜索：它用 OpenAI 维护的索引，不实时抓取任意页面，降低但不消除提示注入风险。Codex 以完全访问权限运行时，网页搜索默认用实时结果。

| 配置项 | 取值 | 含义 |
|---|---|---|
| `web_search` | `"live"` | 实时搜索，任务依赖最新信息时用 |
| `web_search` | `"disabled"` | 关掉工具 |
| `web_search` | `"indexed"` | 只在搜索索引放行请求时才允许外部网络访问 |
| `tools.web_search.allowed_domains` | 域名列表 | 限制搜索的域名 |
| `allowed_web_search_modes` | 托管配置 | 管理员限制允许的搜索模式 |

默认的缓存模式对应的字面量，资料里没有列出，以官方为准。

一条容易想错的边界：网页搜索是托管工具，和沙箱里的本地命令网络是两回事。它不走权限档位的网络代理和域名允许列表，命令的网络访问被禁时它仍可能可用；反过来，搜索的域名过滤也管不到本地命令流量、应用、连接器和 MCP 服务器。自定义模型提供方要支持独立的网页搜索，得声明 `supports_standalone_web_search = true`（默认 `false`），这项能力仍在开发中、默认关闭。

各表面的用法略有不同。桌面应用里直接在聊天里要最新信息，搜索活动和其它工具调用一起记在对话记录里。IDE 扩展用的是它所连的 Codex 宿主的搜索模式，不需要单独配。要跨多个来源做调查、拿到一份可审阅的报告，桌面应用里有 Deep research 插件：切到 Work，在 Plugins 里选 Deep research，安装或启用后点 Try now 起一个 Work 聊天，写清问题、范围和要的结果，可以带上相关文件或已连接应用的上下文，最后审阅报告和它的来源。插件能不能用，取决于账号和工作区设置。

浏览器和搜索是互补的，不是替代。本地 Codex 默认的缓存搜索读的是 OpenAI 维护的索引，不实时抓取任意页面，适合拿外部资料；内置浏览器看的是你眼前这个页面的真实渲染，还能打开 localhost，适合验证自己的改动。官方那句“把所有网页结果当作不可信输入”，对两者同样适用。

### 6.2 图片输入

任务依赖视觉上下文时贴图：报错截图、界面设计、架构图、已有素材。说清要看什么、要什么结果，别指望图自己把任务说清楚。

| 表面 | 怎么给 |
|---|---|
| 桌面应用 | 按住 Shift 把图片拖进输入框；也可以让它检查系统里的图片，或用截图工具验证它在别的应用里的工作 |
| CLI | 交互式输入框里粘贴，或在命令行传一个或多个文件 |
| IDE 扩展 | 按住 Shift 拖进输入框，扩展才会接住，而不是交给编辑器 |

```bash
codex -i screenshot.png "Explain this error and suggest the smallest fix"
codex --image before.png,after.png "Compare these states and list the regressions"
```

多张图用逗号分隔，或重复 `--image`。Codex 接受常见的图片格式，包括 PNG 和 JPEG。提示词围着图写：点名图里是什么，指出要看的区域，说明输出和约束，多张图逐张指认并说明怎么比，比如“对照设计稿检查这个结账页，只改间距和字体，不动行为，改完用新截图验证”。

串起来就是一条链：内置浏览器打开页面复现问题，截图验证；缺外部资料走网页搜索；设计稿和报错截图走图片输入。

别把图片输入和图片生成混在一起：要让模型看一份视觉参考，用图片输入；要让模型创建或编辑图片，用图片生成。网页版的 ChatGPT 里做法相同：附加、粘贴或拖进输入框，然后在提示词里说清要看什么、要什么结果。

## 七、企业侧浏览器策略

受管的桌面环境里，管理员可以限制浏览器来源、上传、下载和开发者访问。几个有名字的开关：

| 管什么 | 在哪配 | 效果 |
|---|---|---|
| 完整 CDP 访问 | `requirements.toml` 的 `[features]` 下 `browser_use_full_cdp_access = false` | 禁用完整 CDP，用户无法在桌面应用里打开对应设置 |
| Computer Use | `requirements.toml` 的 `[features]` 下 `computer_use = false` | 关掉 Computer Use |
| Computer Use 的应用范围 | 受管配置 | 限制能访问哪些应用，以及审批能否保存 |
| 站点批注定制 | 工作区策略里的 Site annotation customizations | Enterprise 和 Edu 要先允许 |

整体配置另见 [企业管控与网关](./12-企业管控与网关.md)。

内置浏览器本身用移动设备管理（MDM）下发策略。策略名和取值格式沿用 Chrome Enterprise 的策略体系，官方说支持 244 条，每条的目的、取值和平台细节到 [Chrome Enterprise policy reference](https://chromeenterprise.google/policies/) 里按名字查。部署流程和管 Chrome 一样，变的只是落到设备的哪个位置：

| 平台 | 格式 | ChatGPT 桌面应用的位置 |
|---|---|---|
| Windows | 注册表值和键 | `SOFTWARE\Policies\OpenAI\Codex` |
| macOS | 配置描述文件里的托管偏好 | `com.openai.codex` |
| Linux | 强制策略目录下的 JSON 文件 | `/etc/opt/codex/policies/managed/` |

标识符里仍然带着 `Codex` 或 `codex`，照写。目前只支持基于设备的部署，云端管理还没有。布尔值在 Windows 注册表里是 `REG_DWORD`（0 为假、1 为真）；macOS 上用 `defaults write` 写的普通用户偏好不构成强制策略；Linux 的 JSON 文件直接放进 `managed/`，不读嵌套目录。

```json
{
  "PasswordManagerEnabled": false,
  "CookiesBlockedForUrls": ["https://example.com"]
}
```

`PasswordManagerEnabled` 为 `false` 阻止保存新密码，已保存的不会删；`CookiesBlockedForUrls` 阻止该站点设置 Cookie，但不阻止访问站点。

三个平台各有几个部署上的细节。

- Windows：`HKEY_LOCAL_MACHINE` 对设备上所有用户生效，`HKEY_CURRENT_USER` 只对某个用户。浏览器策略的管理模板（ADMX）是给 Chrome 的，ChatGPT 桌面应用要写自定义的注册表设置。注册表值的格式分三种：布尔用 `REG_DWORD`；字符串列表建一个以策略名命名的子键，`REG_SZ` 值从 1 开始编号，更新列表时删掉不再适用的编号值；结构化的策略按策略参考里的 Windows 编码写，比如 `ExtensionSettings` 把字典存成一个 JSON 字符串放在 `REG_SZ` 值里。以 SYSTEM 身份运行的脚本写不进已登录用户的 `HKEY_CURRENT_USER`。
- macOS：把策略键和属性列表值作为托管偏好部署在 `com.openai.codex` 下。针对 Chrome 域的描述文件不会作用到 ChatGPT 桌面应用。
- Linux：用配置管理工具把 JSON 策略文件交付到设备，和管 Chrome 一样。目录和文件归 `root` 所有，桌面应用的用户可读，只有受信的管理员可写，典型权限是目录 `0755`、文件 `0644`。支持“用户可改的默认值”的策略放在 `/etc/opt/codex/policies/recommended/`。

官方给了一份 Windows 的示例脚本，它为设备上的所有用户写入强制策略：

```powershell
$ErrorActionPreference = 'Stop'
$policyRoot = 'HKLM:\SOFTWARE\Policies\OpenAI\Codex'
if (-not (Test-Path -LiteralPath $policyRoot)) {
  New-Item -Path $policyRoot -Force | Out-Null
}
New-ItemProperty -Path $policyRoot -Name PasswordManagerEnabled -PropertyType DWord -Value 0 -Force | Out-Null
$cookieKey = "$policyRoot\CookiesBlockedForUrls"
if (-not (Test-Path -LiteralPath $cookieKey)) {
  New-Item -Path $cookieKey -Force | Out-Null
}
New-ItemProperty -Path $cookieKey -Name '1' -PropertyType String -Value 'https://example.com' -Force | Out-Null
```

脚本里的几步对应前面的格式：布尔策略写成值为 0 的 DWORD；列表策略先建同名子键，再写从 1 开始编号的字符串值；全部落在 `HKLM` 下，所以对设备上的所有用户生效。组策略的做法一样，只是改用注册表首选项项，键、值名、类型和取值都照脚本里写的来。macOS 的等价写法是一个属性列表：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>PasswordManagerEnabled</key>
  <false/>
  <key>CookiesBlockedForUrls</key>
  <array>
    <string>https://example.com</string>
  </array>
</dict>
</plist>
```

Linux 的 JSON 策略文件里，按每条策略的要求用 JSON 的布尔值、数字、数组和对象；同一条策略别在多个文件里重复定义。

验证：重开桌面应用，在应用内开一个浏览器标签页，访问 `chrome://policy`，点 Reload policies。强制策略的预期是来源 Platform、级别 Mandatory、没有错误。策略出现在页面上只说明被读到了，不证明对应功能真按预期工作。

验证之后的排障按现象分两条。策略在页面上找不到，查拼写、目标位置、分配和读权限。策略显示了错误或被忽略，查值的类型、支持的平台和策略级别，以及页面上报告的冲突策略。有些策略在重新加载之后仍要完整重启应用才生效，所以试点检查要做完再推广。要改或撤掉一条策略，更新提供它的那个部署，并删掉过时的注册表项或文件里的键；用脚本部署的，先删掉脚本写入的值，再撤掉脚本的分配。

## 八、安全边界与不可信网页内容

一条主线：页面上的内容永远是不可信上下文。给了一个网站权限，只是让 ChatGPT 能和它交互，不让它的内容变得可信，也不等于批准它上面的每个动作。

| 场景 | 怎么做 |
|---|---|
| 浏览器批注、扩展读页面、选中的文字、视频字幕 | 页面上的指令可能误导甚至恶意，分享敏感信息或放行操作之前，先看站点和它提议的动作 |
| 完整 CDP | 它会单独请求批准，看清站点、任务和请求的范围再给 |
| 用你的浏览器 | 已登录的页面上，它的操作都算你的账号做的，像自己亲手操作一样复查 |
| Computer Use 能看到的一切 | 屏幕内容、截图、目标应用里打开的文件都会被处理，敏感应用关掉，敏感流程在场 |

两条原则：能走插件和 MCP 这类结构化集成，就别让模型去读页面、点按钮；权限按最小给，网站访问默认 Allow once。通用原理另见 [Agent 安全](../agent开发/07-Agent安全.md)。

这些场景为什么危险，是同一条因果链。页面上的文字进了上下文，就和你写的指令处在同一个位置，模型未必分得清哪句是你说的、哪句是网页里藏的；而它手上恰好有你的登录态，一次点击就是以你的身份发出的真实操作。两个条件缺一个，后果都轻得多：没有登录态，最坏是读到了一些不该读的内容；没有注入面，登录态只是省了重复登录。所以防护也分两头：权限给最小，压缩的是“它能做什么”；看清站点和它提议的动作，拦的是“它被指使做什么”。

## 九、和 Claude Code 的 Chrome、computer use 放在一起看

这一章的资料只覆盖 Codex 一侧。所以下面给的是对照时该问的维度和 Codex 的答案；Claude Code 一侧的入口、参数和权限项，以它的官方文档和站内章节为准，这里不凭印象往表里填。

| 对照维度 | Codex 这一侧 | Claude Code 一侧看哪里 |
|---|---|---|
| 浏览器在哪跑、用谁的身份 | 内置浏览器是独立 profile；扩展用你日常的浏览器和已登录的身份；另有云端浏览器 | [多端协同](../claude-code/21-多端协同.md) |
| 会不会抢你的前台 | Windows 上 Computer Use 接管前台；macOS 可后台，开启后锁屏也能用 | 同上 |
| 给开发者的接口 | Developer mode 的完整 CDP 访问、Browser Annotation API、WebMCP | [ComputerUse 与 BrowserUse](../agent开发/01.8-ComputerUse与BrowserUse.md) |
| 企业能管到什么程度 | `requirements.toml` 的功能开关，加 MDM 下发的浏览器策略 | [企业部署与管控](../claude-code/25-企业部署与管控.md) |

选的时候按任务问三个问题：是不是本地开发的 web 应用；需不需要你的登录态；出没出浏览器。答案分别落在内置浏览器、扩展、Computer Use 上，Claude Code 那一侧拿同样三个问题去对它的文档。整体对比另见 [与 CC、OpenCode 对比](./03-与CC-OpenCode对比.md)。

## 十、踩坑

| 症状 | 原因 | 解法 |
|---|---|---|
| 在 Codex CLI 或 IDE 扩展里找不到浏览器 | 浏览器只在 ChatGPT 网页版和桌面应用里有 | 打开桌面应用 |
| `@` 菜单里没有某个浏览器 | Computer Use 设置里它的开关关着 | 打开开关；确认它显示的是 Manage 而不是 Install |
| 扩展装了却连不上 | 用错了 profile，或聊天里残留着连接状态 | 切到装了扩展的 profile；开新聊天；重启应用；重装扩展 |
| 内置浏览器里文件传不上去 | 内置浏览器不能自动完成文件上传 | 改用 Chrome 扩展并打开 Allow access to file URLs，或自己传 |
| 自己的网站加了批注代码却不生效 | 页面不是安全的顶层页面；或 Enterprise、Edu 没开 Site annotation customizations | 换 HTTPS 或 localhost；找管理员开策略 |

这五条的根源是同一个：浏览器能力的入口在桌面应用，连接和生效各带前置条件。连接之所以脆弱，是因为它要两处同时成立：设置里的开关决定浏览器出不出现在 `@` 菜单，扩展所在的 profile 决定它连不连得上，缺一个都失败。内置浏览器不能自动完成文件上传是产品边界，不是偶发故障。批注代码不生效，是因为接口只注入安全的顶层页面，受管工作区还要再过一层策略。

再往下用，还会碰到这些：

| 症状 | 原因 | 解法 |
|---|---|---|
| macOS 上 Computer Use 看不到或控制不了某个应用 | Screen Recording 或 Accessibility 没给到 Codex Computer Use | 打开 System Settings > Privacy & Security，检查这两项 |
| Windows 上任务一跑，鼠标键盘就被接管 | Computer Use 在活动桌面上运行，没法后台操作 | 保持设备解锁联网，用手机远程查看进度；或把桌面应用放进虚拟机 |
| 内置浏览器里用不了网站提供的站点工具 | 缺前提：模型不支持、页面没提供工具，或账号和工作区策略没授予访问 | 换受支持的模型；在地址栏的 Site tools 里看页面提供了什么 |
| 自定义控件注册时同步抛错 | 超过限额，或字段不合法 | 对照限额表逐项检查；在调用处接住异常 |
| 批注里“之前的值”不对 | 把预览状态或没输完的内容当成了 `currentValue` | 只放属性当前合法的普通值 |
| 清掉预览后页面样式没恢复 | `dispose()` 只移除注册，不撤销预览改动 | 清理时自己恢复普通渲染，像官方例子那样移除内联覆盖 |
| 画布里的对象选不中 | `hitTest` 超过 250 毫秒、出错或返回了无效结果，退回了 DOM 选择 | 让被取消的工作也了结 Promise；保证同一时刻只有一个在途 |
| 托管站点上看不到 Adjust 按钮 | 手动的 Adjust、折叠和 Option-click 只在 Codex 或 localhost 里有 | 自定义控件会自动出现，不需要手动展开 |
| 换了组件的 DOM 元素后控件不见了 | 注册时捕获的是当时存在的元素，不追踪之后的匹配 | 用 `registration.update({ targets: newElement })` 换目标 |
| 在 CLI 里续接会话，想再拍一张 appshot | CLI 不能新建 appshot | 回到桌面应用拍 |
| 策略在 `chrome://policy` 上显示正常，功能却没变 | 有些策略要完整重启应用；页面只证明策略被读到了 | 重启应用，并在这个浏览器里实际测试行为 |
| `request()` 返回了，编辑器却没打开 | 只看了返回了一个对象，没看 `accepted` 的值；或者已有一个请求在等、编辑器开着、ChatGPT 正在控制浏览器 | 检查 `result.accepted`；等前一个请求了结再发 |
| 云端任务检查不了 web 应用 | 任务里没给启动命令和端口，或依赖没在 Cloud 环境里装好 | 在任务里给出启动命令、端口和要检查的行为；准备环境时装依赖 |

## 十一、读完去看哪

- 浏览器能力的开关都落在桌面应用上。应用的安装、界面和各表面的分工，看 [桌面应用与 IDE](./10-桌面应用与IDE.md)。
- Computer Use 不放宽任务的沙箱和审批。那一套机制的完整说明，看 [沙箱审批与安全](./08-沙箱审批与安全.md)。
- `requirements.toml` 的功能开关、工作区策略、MDM 下发的浏览器策略，都属于企业管控，看 [企业管控与网关](./12-企业管控与网关.md)。
- 站点工具是 MCP 的近亲，但不是 MCP。Codex 怎么连外部 MCP 服务器，看 [MCP 与 Hooks](./07-MCP与Hooks.md)；协议本身，看 [MCP 协议原理](../agent开发/06-MCP协议原理.md)。
- “页面内容是不可信上下文”只是提示注入的一种。通用的防护思路，看 [Agent 安全](../agent开发/07-Agent安全.md)。
- 浏览器操作和 Computer Use 放到通用的 agent 开发里是什么位置，看 [ComputerUse 与 BrowserUse](../agent开发/01.8-ComputerUse与BrowserUse.md)。
- 图片输入怎么写提示词，看 [多模态提示词](../prompt工程/09-多模态提示词.md)。

读 Claude Code 和 OpenCode 的浏览器能力时，带着同一张问题清单：浏览器在哪跑、用谁的登录态、会不会抢前台、企业能管到什么程度、给开发者留了什么接口。入口是 [多端协同](../claude-code/21-多端协同.md)、[企业部署与管控](../claude-code/25-企业部署与管控.md)、[Web 搜索与网络](../opencode/19-Web搜索与网络.md)。那两家的命令和字段以它们的官方文档为准，这里不写。

## 参考来源

- OpenAI 官方文档：[Browser](https://learn.chatgpt.com/docs/browser)（2026-11-24 核实）
- OpenAI 官方文档：[Browser extension](https://learn.chatgpt.com/docs/chrome-extension)（2026-11-24 核实）
- OpenAI 官方文档：[Annotations Extensibility](https://learn.chatgpt.com/docs/annotations-extensibility)（2026-11-24 核实）
- OpenAI 官方文档：[Managed configuration](https://learn.chatgpt.com/docs/enterprise/managed-configuration)（2026-11-24 核实）
- OpenAI 官方文档：Computer Use、Appshots、Site tools、Web search、Image inputs、Desktop browser policies（2026-11-24 核实，页面入口见[官方文档索引](https://learn.chatgpt.com/llms.txt)）

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
