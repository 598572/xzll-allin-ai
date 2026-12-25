# Codex Cloud 与自动化：把任务放到云里跑，让审查和定时工作自己转

> 对照 OpenAI 官方文档 [Codex Cloud](https://learn.chatgpt.com/docs/cloud)、[Cloud environments](https://learn.chatgpt.com/docs/environments/cloud-environments)、[Scheduled tasks](https://learn.chatgpt.com/docs/automations) 和 [openai/codex-action](https://github.com/openai/codex-action) 仓库核实，核实日期 **2026-11-24**；版本以官方为准。

## 先对齐三个被改掉的旧名字

官方文档近三个月改版很大。旧教程里的叫法，很多已经在界面上找不到了。先把名字对齐，后面才不会找错入口。

| 旧叫法 | 现在的官方叫法 | 怎么认 |
|---|---|---|
| Automations | **Scheduled tasks**（定时任务） | 页面标题已改，管理入口叫 **Scheduled**；页面地址仍然是 `/docs/automations` |
| Codex Cloud（不分新旧） | Codex Cloud 与 **Codex Cloud (Legacy)** | 新体验围绕「环境加任务」；旧体验只继续支撑代码审查和 Linear、GitHub 集成，官方已宣布计划下线 |
| Slack 里的 `@Codex` | `@ChatGPT` | 管理员启用 ChatGPT 应用后，新请求一律用 `@ChatGPT` |

看到讲「Automations」或旧版云环境的文章，先看它写的日期，再决定信多少。这一篇里的「云端环境」如果不加说明，都指新版 Codex Cloud；讲到旧版时会明确写 Legacy。

## Codex Cloud 的定位

一句话：把编码任务交给云端去跑。从查 bug 到做功能，每个任务有自己的工作区，你的电脑睡着了它也在干活。做完的结果，你在网页、手机、桌面应用上都能接着看、接着改。

官方给了三个用它的理由，翻译成决策语言是这样：

- **带不带仓库都能起步。** 有默认环境的话，不选仓库就能开始；也可以让 Codex 去签出你已连接的 GitHub 或 GitLab 账号下能访问的任意仓库。
- **工作不停。** 每个任务一个独立工作区，不占你的电脑。
- **结果可审查。** 看改动的文件、看运行结果、在同一个任务里要求继续改，满意了再提交或开 PR。

| 场景 | 用不用 | 原因 |
|---|---|---|
| 任务要跑很久，你还要用电脑做别的事 | 用 | 任务在云端工作区跑，本机不被占住，电脑睡眠也不影响 |
| 多个任务要同一套环境 | 用 | 从已发布的环境起步，任务之间的工作状态彼此独立 |
| 要访问私有依赖或内网服务 | 用，先配好 | 网络密钥、域名白名单、VPN、OIDC 都是环境级配置 |
| 要读你电脑上的文件、用你已登录的浏览器 | 别用，走本地 | 本机文件、运行中的进程、浏览器登录态、本机 VPN 都不会自动带进云任务 |
| 几分钟就能改完的小修 | 别用 | 省掉环境准备和结果审查的往返，本地更快 |
| 仓库在 GitLab | 谨慎 | 桌面应用的自动项目接入只覆盖 GitHub.com；GitLab.com 仓库要通过仓库选择器签出，得先建一个可复用环境，而且 GitLab 要出现在选择器里 |

## 从接入 GitHub 到第一个任务

「接入」在官方流程里其实很轻：建环境时提示连接 GitHub，连上就能选仓库，没有单独的一长串安装步骤。下面按四种起步方式讲，你挑一种照做。

### 方式一：不选仓库，先试一把

1. 登录 ChatGPT。网页或桌面应用里开一个新聊天，选 **Work in** > **Cloud**。手机上直接打开 Codex。
2. 环境列表里如果出现默认环境，选它，不用挑仓库。
3. 发任务。官方给的示例不需要仓库：「写一个按内容查找重复文件的 Python 脚本，用样例文件测试它」。看完脚本和测试结果，在同一个聊天里继续提修改。

任务跑到一半要用已有代码，直接告诉 Codex 克隆哪个仓库，前提是环境能访问。在手机上发起的任务也可以这样加仓库。

### 方式二：建一个可复用环境

后续任务想共用同一批仓库和工具，就走这条。在网页或桌面应用上操作，用 ChatGPT 账号登录：

1. 新任务里选 **Work in** > **Cloud**，打开 **Select environment**，点 **Create environment**。
2. 选要签出的仓库。弹出提示就连接 GitHub。仓库选择器里有 GitLab 的话，选你的 GitLab.com 连接，再搜仓库。
3. 点 **Get started**。Codex 检查仓库、安装依赖和工具、测试工作流。
4. 它问你缺什么权限或信息时补上。你也可以主动指定版本、命令或服务。
5. 看安装报告、配置和文件。把没做完的事处理掉，保存，点 **Publish**。
6. 界面出现 **Environment published** 后，点 **Start a new task**，描述你要它做的事。

另一个入口是 **Settings** > **Codex Cloud** > **Environments** > **Create environment**。

### 方式三：从桌面应用的项目起步

桌面应用里的项目，如果仓库托管在 GitHub.com 并且你连了 GitHub 账号，默认环境可以自动用上这个项目关联的仓库。注意两点：这个自动接入不包含 GitLab 仓库；它和「往运行中的任务里加仓库」是两回事，后者只影响当前任务。

### 方式四：从命令行或编辑器起步

- 命令行：官方说明命令行可以从终端启动云任务，也能列出最近的云端聊天并查看状态。具体子命令这一轮的资料里没有原文，以官方命令页为准，入口见 [命令速查](./02-命令速查.md)。
- IDE 扩展：`/cloud` 把当前聊天放到云端跑，`/cloud-environment` 选云环境，`/local` 切回本地工作区。三者都只在云端执行可用时出现，细节见 [桌面应用与 IDE](./10-桌面应用与IDE.md)。

| 加仓库的方式 | 影响范围 | 什么时候用 |
|---|---|---|
| 默认环境加桌面应用项目自动接入 | 只认 GitHub.com 仓库 | 项目的仓库都在 GitHub.com |
| 在运行中的任务里让 Codex 克隆 | 只影响当前任务，手机上也行 | 临时要看另一个仓库 |
| 创建并发布可复用环境 | 之后每个从它起步的新任务 | 多任务复用；要用选择器签出 GitLab.com 仓库 |

## 任务的生命周期与结果审查

先把机制讲透，再谈怎么审。

**起步。** 从已发布环境开始的新任务，拿到的是环境准备好的那份文件系统。所以同一个环境起的两个任务，起点一样，之后互不影响。

**运行。** 每个任务在自己的工作区里跑。仓库刷新在后台自动进行，依赖缓存会保留，不会重跑安装和启动命令。

**存续。** 已有任务带着自己的文件继续活着，包括没提交的改动和你临时装的工具。

**更新环境。** 打开 **Settings** > **Codex Cloud** > **Environments**，在环境的 **…** 菜单里点 **Edit**，描述要改什么，让 Codex 准备并测试，保存后点 **Republish**。新任务用新版，老任务保留自己的状态。任务里改的文件不会反过来更新已发布的环境。

举个带数字的例子。你同时派三个任务：修登录 bug、给订单接口补测试、升级依赖。三个任务从同一个已发布环境起步，各拿一份工作区，谁也不会覆盖谁的文件。半小时后回来，每个任务都给你一份改动和测试结果：满意的各开一个 PR，不满意的原地追问，上下文还在。

| 阶段 | 发生了什么 | 你该做什么 |
|---|---|---|
| 起步 | 任务从环境的已准备文件系统开始 | 选对环境，确认它是最新发布版 |
| 运行 | 在自己的工作区里跑，后台刷新仓库 | 跟进度，需要就追加指令 |
| 存续 | 保留未提交的改动和装过的工具 | 别把它当仓库，重要的改动及时提交 |
| 审查 | 看改动文件、diff、测试结果 | 核对它报告的检查是不是真跑了 |
| 落地 | 提交，或开 PR | 合并前再看一次最新版本、检查和未处理的反馈 |
| 环境更新 | 重新发布只影响之后的新任务 | 想用新环境就开新任务 |

审查这一步，官方的原话是「保存的状态不能替代源码管理」。我的做法是固定看三样：

1. **它自己报的检查。** 测试、构建有没有真跑，跑出来的结果是什么。模型会犯错，回答和 diff 都要过一遍眼。
2. **diff 的范围。** 有没有碰任务之外的东西。
3. **追问留在原任务里。** 同一个任务的上下文还在，别开新任务把背景重述一遍。

## 云端环境：把环境当成一份可发布的配置

### 环境里有什么

一个云端环境由下面这些部分组成。它们都在环境配置界面上，配好一次，发布出去给所有新任务用。

| 组成 | 填什么 | 什么时候需要 |
|---|---|---|
| 仓库 | 要签出的 GitHub 或 GitLab.com 仓库 | 任务要读改已有代码 |
| 安装脚本（Install script） | 安装依赖、准备开发资产的命令 | 新任务每次都要同一套依赖 |
| 启动技能（Start skill） | 启动服务并确认服务就绪的说明 | 任务依赖数据库、后端这类常驻服务 |
| 环境变量（Environment variable） | 程序要直接读的值 | 程序自己从环境里读配置 |
| 网络密钥（Network secret） | 键、值、允许的域名 | 凭据只该发给某一个 HTTPS 服务 |
| 网络策略 | 公网开关、包管理器预设、附加域名 | 依赖或服务有固定来源 |
| Tailscale | VPN 凭据 | 要访问私网里的服务 |
| 隐私（Who can use） | 仅自己，或整个工作区 | 想让同事从同一份配置起步 |
| OIDC（Advanced） | 云厂商的身份连接 | 要用短时凭据访问云资源 |

### 环境即代码，但不用你手写

官方的设计是：你不需要自己写安装脚本。Codex 从仓库里识别运行时、包版本、工具和服务，你在对话里修正，它把测试通过的安装过程记成两个字段：

| 字段 | 类型 | 默认值 | 取值 | 何时用 |
|---|---|---|---|---|
| Install script | 命令序列 | 由 Codex 根据仓库生成 | 安装依赖、准备开发资产的命令 | 新任务起步前的准备 |
| Start skill | 说明文本 | 由 Codex 根据仓库生成 | 启动服务、检查是否就绪的指令 | 任务依赖常驻服务 |

所以它的模型是「对话生成、配置保存、发布定格」。保存、发布、共享是三件不同的事，这一步最容易混：

- **保存**存的是配置，其中一部分设置会立刻作用到当前的安装过程。
- **发布**把准备好的文件系统定格下来，只给之后的新任务用。
- **共享**只决定谁能用这个环境，不会给人编辑它的权限。

落到团队实践上，我建议这样分工：环境的所有者负责维护仓库清单、安装脚本和联网策略；服务凭据用环境持有的网络密钥，个人凭据走各自的 Personal vault；新人不需要在本地配一遍环境，选一个已发布的环境就能开工。环境要变，由所有者改完重新发布，老任务不受影响，新任务自然用上新版。

存疑一点：这份配置落盘时是什么文件、什么格式，资料里没有给出，以官方为准。

### 缓存：新任务为什么起得快

三个事实叠起来就是答案：发布时文件系统已被定格；仓库刷新只拉代码、保缓存；临时装的工具留在任务里，不回写环境。由此推出一条经验法则：把慢而稳定的东西放进环境，把每次都变的东西留给任务。装依赖、准备开发资产这类一次性的重活，放环境里；拉最新代码、跑业务逻辑，留给任务。反过来做，每个任务都要重装一遍依赖，快不起来。

### 环境变量与网络密钥

Codex 会自己发现缺的配置，推断不出来的会问你要值。在环境配置里点 **Environment variables** 或 **HTTP secrets** 旁的 **Manage**，两种给法：

| 配置 | 类型 | 默认值 | 取值 | 何时用 |
|---|---|---|---|---|
| 环境变量 | 键值对 | 无 | 任何字符串 | 程序必须直接读到这个值 |
| 网络密钥 | 键、值、允许的域名 | 无 | 凭据加域名列表 | 凭据只该发给指定 HTTPS 服务 |

两者的投递方式不一样，这是关键区别：环境变量直接传给程序；网络密钥给程序的是一个占位符，代理在访问允许的目标时才替换成真值。所以网络密钥的原始值不会进入本地进程或文件。设计意图很清楚：凭据留在代理那一层，任务里的代码拿不到它，自然也带不走。

用网络密钥记住四条规则：

- 键、值、允许的域名三样都要填，键名要和任何直接变量不同。
- 替换只对 443 端口的 HTTPS 生效，安装阶段和任务阶段都生效。
- 保存环境持有的网络密钥，会自动把它的目标域名加进受限联网名单。直接变量和个人值不会。所以保存完先去看一眼网络策略再测试。
- 允许一个目的地，不等于给了凭据，也不等于在那个服务里授了权。

**个人值走 Personal vault。** 共享环境可以声明「需要哪些值」，每个人用自己的账号来填。共享的是需求，不是你的凭据。被提示时在 **Add personal secrets** 里填，点 **Save and start**，可选的值可以留空。想提前配好：**Settings** > **Codex Cloud** > **Personal vault** > **Add**，**Type** 选环境变量或网络密钥，填键和值，**Applies to** 选所有环境或指定环境，保存。

只有被要求的值会到达任务。针对某个环境的值，优先于通用默认值。

举两个例子。`APP_MODE` 这种程序自己读的开关，值是 `development`，适用于所有环境，它就是环境变量。私有包仓库的令牌只该发给包仓库这一个服务，它是网络密钥，允许的域名填包仓库的主机，比如 `packages.example.com`。同一个任务里两种可以并存，只要键名不重复。

### 联网策略

先说为什么要费这个劲。Legacy 文档把放开联网的风险列了四条，新版收紧出口的动机是一样的：

- **提示词注入。** 任务让它去读一个网页、一份依赖的说明或者一个 issue，那些内容里可能藏着给它的指令。
- **代码或密钥被带出去。** 它一旦能联网，就能把看到的东西发到外面。
- **下载到恶意或带漏洞的依赖。**
- **拉进有许可证限制的内容。**

所以思路是：安装阶段放开，运行阶段收紧；能列白名单就不全开；以读为主的任务就别放开写方法，并且审查它的输出和工作日志。

在环境配置里按三步走：

1. 工作流需要完整公网，就打开 **Enable all public internet access**。它会包含下面两个窄控件覆盖的目标，于是那两个控件被禁用。
2. 要收紧，就关掉它，再放行包管理器，或者在 **Additional allowed domains** 里加主机。关掉完全访问之后，这些被放行的目的地仍然可达。
3. 保存，在安装阶段测试服务。发布或重新发布后，在新任务里再验证一次。

公网访问和 VPN 访问是互相独立的两件事，可以只用一个，也可以都用。就算 Tailscale 的子网路由用的是公网 IP，公网设置管的也只是 Tailscale 之外的连接。

**Package managers 预设**包含的域名很多，按生态挑主要的说，完整清单以官方页为准：

| 生态 | 预设里的主机（节选） |
|---|---|
| npm 与 Yarn | `registry.npmjs.org`、`registry.yarnpkg.com` |
| PyPI 与 PyTorch | `pypi.org`、`files.pythonhosted.org`、`download.pytorch.org`、`download-r2.pytorch.org` |
| Rust | `crates.io`、`index.crates.io`、`static.crates.io`、`static.rust-lang.org` |
| Go | `proxy.golang.org`、`sum.golang.org` |
| Maven 与 Gradle | `repo.maven.apache.org`、`repo1.maven.org`、`plugins.gradle.org`、`downloads.gradle.org` 等 |
| Bazel 与 Buf | `bcr.bazel.build`、`mirror.bazel.build`、`buf.build` |
| CPAN | `cpan.metacpan.org` |
| Ubuntu 与 Debian 软件源 | `archive.ubuntu.com`、`security.ubuntu.com`、`deb.debian.org` 等 |
| 厂商仓库 | `packages.microsoft.com`、`apt.buildkite.com`、`developer.download.nvidia.com`、`deb.nodesource.com` |
| GitHub 源码、归档、发行与 LFS | `github.com`、`codeload.github.com`、`release-assets.githubusercontent.com` 等 |
| 其它下载 | `dl.google.com`、`pkgconfig.freedesktop.org` |

两条匹配规则：注册的根域名会连带放行对应的 `www` 主机；其它子域名要单独加条目。服务如果按来源 IP 做过滤，用官方的 agent egress IP feed（`https://openai.com/chatgpt-agents.json`），把公布的网段全部加白，每天检查一次更新。这些网段是跨客户共享的，服务自己的认证和授权不能撤。

**旧版的联网开关长什么样。** Codex Cloud (Legacy) 的默认是：agent 阶段断网，安装脚本阶段有网。可以按环境打开 agent 联网，打开后用域名白名单限制。白名单有三个预设：**None** 从零开始填；**Common dependencies** 是常用依赖域名；**All (unrestricted)** 放开全部。选前两个时还能追加域名。另外可以限制 HTTP 方法，只留 `GET`、`HEAD`、`OPTIONS`，其余一律拦掉。你如果还在 Legacy 环境里，就按这套来。

### 私网：走 Tailscale

目前支持的 VPN 提供商只有 Tailscale，官方说更多的在计划中。走 Tailscale 能到的目的地，不需要再给 Codex 单独配 IP 或域名白名单。配置四步：

1. 环境配置里点 **Tailscale** 旁边的铅笔图标。
2. 填 VPN 提供商给的连接凭据。
3. 在 Tailscale 里配好路由、DNS 和访问规则，让环境的 VPN 身份能到达目标服务。
4. 保存，发布或重新发布，开新任务测试。

几个细节，漏了会卡很久：

- 建 Tailscale auth key 时，**Reusable** 和 **Ephemeral** 两个都要开。前者让新的任务虚机入网，后者让离线的设备自动移除。
- 支持私有 IPv4 子网路由，可以用 split DNS 和 MagicDNS 按主机名访问。服务用企业内部 DNS 的话，在 Tailscale 管理台配 split DNS，把内部域名的查询发给你的 DNS 服务器。主机名要写全，比如 `api.corp.example.com`，而且必须解析到 IPv4。
- 共享环境里的任务，用的是环境里配的那一个 VPN 身份。
- 连数据库、SSH 这类 TCP 服务，目标必须是通过 Tailscale 路由的 IPv4 地址。客户端要走环境的 HTTP CONNECT 代理 `proxy:8088`，可以直连，也可以经本地转发工具。TCP 隧道不拦截 TLS，也不注入网络密钥，凭据要客户端自己带，该验的证书也要自己验。
- 改了 VPN 配置，保存后要重新发布，并替换正在跑的旧环境才生效。从草稿里摘掉 VPN，不会撤销已有连接，要撤销就替换或终止相关环境。

### 用 OIDC 访问云资源

OIDC 让任务拿到访问云资源的短时凭据。你的组织在云厂商那边配置信任，并给这个身份授予权限。配置五步：

1. 打开已保存环境的 **Advanced** > **OIDC**。
2. 点 **Add**，选已有连接，或点 **Create connection…** 新建。
3. 新建时填提供商的身份信息。然后在云厂商那边，按界面显示的 **Issuer**、**Audience**、**Subject**（或声明条件）配置信任并授予资源权限。
4. 确认连接已挂上，看一眼别名。保存，发布或重新发布。
5. 开新任务，测一个该允许的操作和一个该拒绝的操作。

身份的权限决定访问范围，你个人的云权限不会带过去。云厂商的端点要在网络策略里单独放行。编辑一个共享的身份连接，会影响到用它的其它环境。

| 云 | 支持的范围 | 明确还不支持的 |
|---|---|---|
| AWS | 命令行与 boto3 的认证和续期；S3 的读、上传、Terraform state、预签名请求；ECR 镜像拉推；CodeArtifact 的 npm 与 Python 包；EKS 与 ECS 的 `kubectl`、日志、端口转发等；Bedrock 仅 Nova Micro 的文本推理与流式 | RDS IAM 数据库登录（PostgreSQL、MySQL） |
| Google Cloud | `gcloud` 与 Cloud Storage；Artifact Registry 镜像（测到 1 GiB 的层）与包（上传限 10 MiB）；GKE；IAM、Secret Manager、Cloud KMS（不含服务账号密钥导出） | Cloud SQL IAM 数据库登录 |

兼容性取决于服务、操作和客户端，以上只覆盖资料里列出的范围。资料在这张表之后被截断，是否还有其它云厂商的条目，以官方为准。

### 共享与权限

想把做好的环境给同事用：打开环境配置，在 **Privacy** > **Who can use** 里选你的工作区，保存；还没发布就发布。选 **Only me** 则保持私有。

三个边界要记牢：每个任务的工作文件是分开的，能用环境不等于能进别人的任务；能用环境也不等于能编辑它；仓库访问和个人连接，取决于运行任务的那个账号。共享前先检查准备好的文件和环境持有的凭据，这些对用环境的人可能都可见。

| 权限 | 管什么 |
|---|---|
| **Use Codex in the cloud** | 能不能跑云任务 |
| **Manage workspace environments** | 能不能创建、编辑与工作区共享的环境 |
| Agent Security | 管理员对 agent 行为、托管执行网络、工具使用定的工作区级要求，和环境里保存的域名设置叠加生效 |

### 与本地环境、worktree 的关系

| 维度 | 本地（Local） | Worktree | Codex Cloud |
|---|---|---|---|
| 跑在哪 | 你的电脑，当前项目目录 | 你的电脑，一份独立的 Git 检出 | 云端，任务自己的工作区 |
| 电脑睡眠 | 停 | 停 | 不影响 |
| 本机文件、进程、浏览器登录 | 都在 | 都在 | 不会自动带过去 |
| 并行隔离 | 没有，直接改当前目录 | 有 | 有 |
| 复用配置靠什么 | 本地环境，配置在项目根目录的 `.codex` 里 | 本地环境的安装脚本 | 已发布的云端环境 |

「本地环境」和「云端环境」是两套东西，名字像，别混：本地环境只在桌面应用的 Codex 里可用，管的是新建 worktree 时自动跑哪些安装步骤，外加顶栏的常用动作；云端环境管的是云任务起步时有什么。资料里没有两者互相转换的说法，别指望本地环境的脚本自动变成云端环境的 Install script。本地环境和 worktree 的细节见 [桌面应用与 IDE](./10-桌面应用与IDE.md)。

## 自动化之一：Scheduled tasks

定时任务用来在后台按计划重复跑一件事。活跃、暂停、已完成的任务和最近的运行，都在 **Scheduled** 里看。它可以和 skills 组合，做更复杂的活。

### 各端能力不一样

| 端 | 能做什么 | 限制 |
|---|---|---|
| 桌面应用 | 用本地项目，在项目目录或隔离的 worktree 里跑；侧栏 **Scheduled** 相当于收件箱，有发现的运行会出现在那里，需要你看的带未读标记 | 需要本地文件时，电脑要开着、应用要运行 |
| 网页 | 工作区启用后，从 Chat 或 ChatGPT Work 创建，在 **Scheduled** 管理运行；能用上传的上下文、已连接的工具、skills、插件 | 不能直接操作你电脑上的文件夹；两次运行之间不保留本地目录或 worktree |
| 手机 | 可以跑事件触发的任务 | 看套餐和工作区设置 |
| 命令行 | 没有定时任务的管理界面 | 可以先把提示词、skill、脚本调通 |
| IDE 扩展 | 没有定时任务的管理界面 | 同上 |

网页端的任务没有本地目录，所以耐久的指令要写进任务提示词或附带的 skill，需要的源材料放在可访问的项目、上传文件或已连接的服务里。

### 独立任务还是聊天内任务

| 类型 | 每次运行 | 适合 |
|---|---|---|
| 独立定时任务 | 从保存的提示词重新开始，每次开一个新聊天，结果汇总在 **Scheduled** | 每次运行应当独立；一个任务跨多个项目；发现要以独立的运行出现 |
| 聊天内定时任务 | 回到同一个聊天，沿用已有上下文 | 盯一个长操作直到结束；按固定节奏查看某个来源；提醒它续跑评审循环；不丢上下文地继续调研或分诊 |

聊天内的定时任务可以用分钟级间隔做跟进循环，也可以按天、按周。需要自定义节奏时用自定义计划控件；更复杂的直接改 RRULE，比如每月 1 日上午 9 点：`RRULE:FREQ=MONTHLY;BYMONTHDAY=1;BYHOUR=9;BYMINUTE=0`。

聊天内任务的提示词要写成「耐久」的：每次运行做什么、怎么判断有没有值得汇报的事、什么时候停下来问你。只写一次性的话，第二次运行就跑偏了。

以「每天看一遍主分支的改动」为例，一份耐久的提示词可以这样写。什么时候跑在排期里设，不写进提示词：

```markdown
查看 origin/main 最近 24 小时内改动了 <DIRECTORY> 的提交，按工作流分组出一份简报。
每个工作流用一段话说清改了什么，附上 PR 链接，不要罗列提交哈希。
没有值得汇报的改动就只回一句「今日无异常」。
遇到需要人拍板的事，停下来问我，不要自己猜。
```

### 先测再排

排期之前，先在普通聊天里手动跑一遍提示词，确认三件事：提示词是否清晰、范围对不对；选的或默认的模型、推理强度、工具是否符合预期；产出是否可审查。开始调度后，审前几次输出，太宽就收窄提示词，缺上下文就补工具或节奏。

桌面应用里，在定时任务的提示词中写 `$skill-name` 可以明确指定要用的 skill。模型和推理强度可以留默认，也可以显式指定。

### 本地模式还是 worktree

Git 仓库里，定时任务可以跑在你的本地项目里，也可以跑在一个新的后台 worktree 里。worktree 把定时任务的改动和你手头没做完的工作隔开；本地模式让它直接改你的主检出，你在编辑的文件它也会动。不是 Git 仓库的项目，定时任务直接在项目目录里跑。同一个定时任务可以跑在多个项目上。

| 选项 | 好处 | 代价 | 什么时候选 |
|---|---|---|---|
| 后台 worktree | 不碰你正在编辑的文件 | 调度一频繁，worktree 会越积越多 | 任务会产生改动 |
| 本地项目 | 直接在主检出里干活 | 可能改掉你还在编辑的文件 | 只读的检查、汇报 |

### 事件触发

合格套餐上，定时任务可以由 Gmail、Slack、GitHub 的事件触发。只有 ChatGPT 的网页端和手机端支持，桌面应用、命令行、IDE 扩展都不行。

| 来源 | 能监听什么 | 不支持什么 |
|---|---|---|
| Gmail | 新收到的邮件，可按发件人或主题过滤 | 资料未列 |
| Slack | 指定频道的新消息，可按作者过滤、可选是否包含讨论串回复 | 表情回应、编辑、删除、私信 |
| GitHub | 仓库里的 PR 活动，可按 PR、作者、标题、标签过滤，可选评审、评论、提交更新或仅合并时触发 | 资料未列 |

规则：一个任务可以挂多个事件触发，但事件触发不能和时间计划混用；触发器决定何时跑，保存的提示词决定每次做什么。建任务前先连接并授权对应应用。Slack 要把 `@ChatGPT` 加进每一个被监听的频道；GitHub 的已连接应用必须有仓库访问权。几个匹配事件挨得很近时，可能被合并成一次运行，在 **Scheduled** 里能看待处理的事件，也可以点 **Run now** 立即处理。托管工作区里，管理员用 **Allow event-triggered scheduled tasks** 这个权限控制开不开。

### 模型退役要盯

用 ChatGPT 登录的 Codex 里，GPT-5.5 已在 2026 年 10 月 14 日中午（PDT）退役。还在用它的定时任务要改成可用的替代，官方点名的是 `gpt-6.1-sol`，前提是你的套餐和工作区提供。走 OpenAI API 或用 API key 登录的会话不受影响。

### 无人值守的权限模型

定时任务没人盯着，用的是你默认的沙箱设置。从最窄的开始，任务跑不通再放宽。

| 沙箱模式 | 会失败的操作 | 怎么办 |
|---|---|---|
| 只读 | 改文件、联网、操作你电脑上的应用 | 考虑改成工作区可写 |
| 工作区可写 | 改工作区外的文件、联网、操作应用 | 用 rules 精确放行个别命令 |
| 完全访问 | 基本不拦 | 风险高，考虑改回工作区可写，再用 rules 定义哪些命令可以完全访问 |

组织策略允许时，定时任务用 `approval_policy = "never"`；管理员如果禁了它，就回退到你选的权限模式自带的审批行为。管理员还能在 `requirements.toml` 里限制允许的沙箱模式。沙箱与审批的细节见 [沙箱审批与安全](./08-沙箱审批与安全.md)。

### 可跑的例子：让它自己修自己引入的 bug

先建一个 skill，名字叫 `recent-code-bugfix`，存进你的个人 skills：

```markdown
---
name: recent-code-bugfix
description: 在当前目录里找出当前作者最近一周引入的 bug 并修复。用于希望对自己的近期改动做主动排错时。根因必须直接对应作者本人的改动。
---

## 近期代码排错

1. 用 `git config user.name` 和 `user.email` 确定作者，再用 `git log --since=1.week --author=<author>` 列出提交和改过的文件。
2. 找和这些改动直接相关的失败。有日志或 CI 输出就看；没有就跑最小的验证：单个测试、单文件 lint 或定点复现。只找到无关的失败就停下，报告没有符合条件的 bug。
3. 做最小的修复，只改必要的文件，不顺手加防御检查，不做无关重构。
4. 尽量验证。跑不了就写明本该跑什么、为什么没跑。
5. 汇报根因、修复和验证，说清根因和作者近期改动的对应关系。
```

然后建一个定时任务，提示词只有一句：

```markdown
Check my commits from the last 24h and submit a $recent-code-bugfix.
```

官方另外两个示例是同一个套路。一个扫描最近一天的 `~/.codex/sessions`，发现某个 skill 用着别扭就改它，常做又费劲的事存成新 skill，只动个人 skill。另一个每天看一遍 `origin/main` 最近 24 小时的提交，按工作流分组，出一份给管理者看的简报。

worktree 的清理单独提一句：调度一频繁，worktree 会越积越多。不再需要的运行就归档；不打算保留它的 worktree，就别钉住。

## 自动化之二：GitHub Action

`openai/codex-action@v1` 把 Codex 放进 CI/CD 作业里跑：它装好命令行，你给了 API key 就启动 Responses API 代理，然后按你指定的权限跑 `codex exec`。适合三类事：PR 或发版时自动给反馈；把 Codex 的质量检查做成流水线的门禁；从工作流文件里跑可重复的任务，比如代码审查、发版准备、迁移。`codex exec` 本身见 [SDK 与非交互](./11-SDK与非交互.md)。

### 前置条件

- OpenAI 密钥存成 GitHub secret，比如 `OPENAI_API_KEY`。
- 作业跑在 Linux 或 macOS runner 上。Windows 必须设 `safety-strategy: unsafe`。
- 调用之前先检出代码，Codex 才读得到仓库。
- 提示词二选一：`prompt` 写内联文本，`prompt-file` 指向仓库里的文件。

### 可跑的工作流

下面这份审查新 PR，把 Codex 的回复贴回 PR：

```yaml
name: Codex pull request review
on:
  pull_request:
    types: [opened, synchronize, reopened]

jobs:
  codex:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    outputs:
      final_message: ${{ steps.run_codex.outputs.final-message }}
    steps:
      - uses: actions/checkout@v5
        with:
          ref: refs/pull/${{ github.event.pull_request.number }}/merge
          fetch-depth: 0
          persist-credentials: false

      - name: Run Codex
        id: run_codex
        uses: openai/codex-action@v1
        with:
          openai-api-key: ${{ secrets.OPENAI_API_KEY }}
          prompt-file: .github/codex/prompts/review.md
          output-file: codex-output.md

  post_feedback:
    runs-on: ubuntu-latest
    needs: codex
    if: needs.codex.outputs.final_message != ''
    permissions:
      issues: write
      pull-requests: write
    steps:
      - name: Post Codex feedback
        uses: actions/github-script@v7
        with:
          github-token: ${{ github.token }}
          script: |
            await github.rest.issues.createComment({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: context.payload.pull_request.number,
              body: process.env.CODEX_FINAL_MESSAGE,
            });
        env:
          CODEX_FINAL_MESSAGE: ${{ needs.codex.outputs.final_message }}
```

把 `.github/codex/prompts/review.md` 换成你自己的提示词文件。示例还把 Codex 的最后一条消息写进了 `codex-output.md`，方便之后查看或上传成构建产物。读一遍这份 YAML 能看出它的安全思路：检出时用合并引用、拉全历史、不保留凭据；发评论放在单独一个作业里，只有那个作业才拿到写权限。

### 输入全表

| 输入 | 类型 | 默认值 | 取值 | 何时用 |
|---|---|---|---|---|
| `prompt` | 字符串 | 无 | 内联任务文本 | 任务短，直接写在工作流里 |
| `prompt-file` | 字符串 | 无 | 仓库里的 Markdown 或文本路径，建议放 `.github/codex/prompts/` | 提示词长，要进版本管理 |
| `codex-args` | JSON 数组或 shell 字符串 | 无 | 如 `["--ephemeral"]`、`--profile ci` | 要配会话、profile、MCP；要固定 JSON 结构时传 `--output-schema` |
| `model` | 字符串 | 留空用默认 | 模型名 | 要指定模型 |
| `effort` | 字符串 | 留空用默认 | 推理强度 | 要指定推理强度 |
| `sandbox` | 字符串 | 未注明 | `workspace-write`、`read-only`、`danger-full-access` | 选能让任务完成的最窄一档 |
| `output-file` | 字符串 | 无 | 文件路径 | 把最后一条消息存盘，给后续步骤用 |
| `codex-version` | 字符串 | 留空用最新发布版 | 具体 CLI 版本 | 要锁版本 |
| `codex-home` | 字符串 | 无 | Codex home 目录 | 跨步骤复用配置或 MCP |
| `openai-api-key` | 字符串 | 无 | OpenAI 密钥 | 给了才会启动 Responses API 代理 |
| `safety-strategy` | 字符串 | `drop-sudo` | `drop-sudo`、`unsafe`、`unprivileged-user` | 默认即可；Windows 必须 `unsafe` |
| `codex-user` | 字符串 | 无 | 账户名 | 配合 `unprivileged-user` |
| `read-only` | 未注明 | 未注明 | 开或关 | 禁止改文件和联网；但它仍以提升的权限运行，不能单独拿来保护密钥 |
| `allow-users`、`allow-bots` | 列表 | 只有具备写权限的用户能触发 | 受信任的账号 | 要放行额外的账号或机器人 |

输出只有一个：`final-message`，内容是 Codex 的最后一条消息。把它映射成作业输出，或者在后续步骤里直接处理。

### 管住权限

Codex 在 GitHub 托管的 runner 上默认权限很大，靠这几样收紧：`drop-sudo` 在运行前摘掉 `sudo`，对这个作业不可逆，保护的是内存里的密钥；`unprivileged-user` 加 `codex-user` 让它以指定账号运行，要保证该账号能读写仓库检出目录；`sandbox` 在 Codex 内部限制文件和网络，选最窄的那档。

安全清单五条：

1. 限制谁能触发。用可信事件或显式审批，别让所有人都能对你的仓库跑 Codex。
2. 清洗来自 PR、提交信息、issue 正文的输入，喂给 Codex 之前看一遍有没有隐藏文本。
3. 密钥靠 `drop-sudo` 或非特权用户保护，多租户 runner 上绝不留在 `unsafe`。
4. 把 Codex 放在作业的最后一步，后面的步骤不会继承它留下的状态。
5. 怀疑代理日志或输出泄露了密钥，立刻轮换。

### 两种自动化怎么选

| 维度 | Scheduled tasks | GitHub Action |
|---|---|---|
| 跑在哪 | 桌面应用的本地项目或 worktree；网页端 | 你仓库的 CI runner |
| 触发 | 时间计划，或应用事件（仅网页和手机） | 工作流事件，如 PR 打开、同步、重开 |
| 要写代码吗 | 不用，对话里建 | 要写 YAML |
| 权限边界 | 默认沙箱设置 | 由 `sandbox`、`safety-strategy` 显式指定 |
| 费用落在哪 | 你的套餐（经验判断，以官方为准） | 你的 API 密钥 |
| 适合 | 个人的例行检查、跟进、汇报 | 团队流程：审查、门禁、发版准备 |

两者还能组合：定时任务负责发现，Action 负责执行。比如定时任务每天检查并汇报，真要动手修的时候，交给 Action 在固定环境里跑。它们的边界是「谁提供环境」：定时任务用你现有的环境，Action 用 runner 上临时搭起来的环境。

## PR 审查

审查有好几种，各有各的位置，别混在一起：

| 审查方式 | 审的是什么 | 结果回到哪 | 什么时候用 |
|---|---|---|---|
| 本地 `/review` | 你检出里的改动：未提交的，或相对基准分支的 | 当前对话里的一轮；桌面应用里是审查面板的行内评论 | 提交之前自查，先把自己的问题清掉 |
| Code Review 插件 | 已有的 PR，连同描述、评论和检查 | 插件的摘要与改动视图 | 审别人提的 PR，想边问边看 |
| `@codex review` 与自动审查 | PR 或合并请求的 diff，遵守仓库的审查规则 | 直接贴回 PR 或合并请求 | PR 一开就过一遍，只标高优先级的问题 |
| GitHub Action | 你用提示词定义的检查 | `final-message` 输出，贴不贴回 PR 由工作流决定 | 做成流水线的门禁，或跑固定的流程 |
| Security Review | PR diff 加仓库上下文、威胁模型或安全指引 | 贴在 PR 上，完整报告在关联任务的 **Security Report** 标签页 | 安全敏感的改动 |

这一篇讲仓库侧的配置，也就是第三行和第五行。插件和本地审查的界面操作见 [桌面应用与 IDE](./10-桌面应用与IDE.md)。

### GitHub

**准备**：一个已连接到 Codex 的 GitHub 仓库；能进 Codex 的代码审查设置页；想让 Codex 遵守仓库专属的审查指引，就备好 `AGENTS.md`。

**开自动审查**要仓库的 push 或 admin 权限：连接仓库，进设置页，选中仓库，在 **Review code** 下打开 **Automatic review**。

**手动触发**只要一句 PR 评论：

```text
@codex review
```

等它先给一个反应，再把审查贴出来，就像一个同事。在 GitHub 上它只标 P0 和 P1，为了不让评论被低优先级的问题淹掉。

**全自动**：在设置页的 **Personal preferences** 下打开 **Automatic review**，用 **Review trigger** 选什么时候跑。它只作用于已开启代码审查的仓库，不需要有人评论。

**一次性聚焦**，把关注点写在评论里：`@codex review for issues in the database migration`。

**Security Review** 是加菜，目前是 research preview。它比普通审查更深入地看安全风险，会分析 PR diff、仓库上下文、配置好的威胁模型或安全指引。开法：设置页里选仓库，在 **Review security vulnerabilities** 下打开 **Auto security review**，用 **Review** 选谁的 PR 被审，**Trigger** 设成 **Whenever code review runs** 就是跟着代码审查一起跑。手动触发用 `@codex security review`，完整报告在关联 Codex 任务的 **Security Report** 标签页里。普通审查也会报安全问题，两边偶尔会有重叠。

### 把审查规则写进 AGENTS.md

Codex 会在仓库里找 `AGENTS.md`，遵守其中适用的审查规则。写法：在离被管代码最近的那个文件里加 `## Code Review Rules` 一节，相关的检查用 `###` 分组。

```markdown
## Code Review Rules

### 实验分组

- 不要按曝光后的行为（包括转化、留存）来过滤处理组对比。
  安全做法：用分配或曝光来建组，把转化作为结果上报。
```

仓库级规则放根目录的 `AGENTS.md`，某个服务专属的放嵌套文件，比如 `services/experiment_reporting/AGENTS.md`。Codex 对每个改动的文件，套用根规则加上覆盖它的更具体规则，无关的改动不用背上服务的上下文。`AGENTS.md` 的整体写法见 [AGENTS 与记忆](./04-AGENTS与记忆.md)。

从两三条规则起步，写之前对照四条原则：

| 原则 | 怎么做 |
|---|---|
| 写有后果的、仓库特有的行为 | 描述要标出来的兼容性约束、数据边界或不安全的副作用，以及它为什么重要 |
| 写明安全路径或例外 | 给足上下文，让它分得清真问题和预期行为 |
| 规则有范围、耐久 | 写结果，别写会改名的函数名；放在它管的代码旁边 |
| 机械检查留给 CI | 格式、lint 这类确定性检查别写进审查规则 |

然后开一个有代表性的 PR，用 `@codex review` 试一次，按结果改规则，制造噪音的就收窄或删掉。记住审查规则只是引导，替代不了测试、分支保护和必需的审批。

### GitLab

GitLab 审查集成是 beta，所有 ChatGPT 套餐都能用，跑在 Codex cloud 里。桌面应用里那些 GitHub 式的仓库控件，比如 **Create pull request**，这个 beta 不包含。GitLab.com 项目，如果在你创建云端环境时 GitLab 出现在仓库选择器里，就选你的连接能访问的项目；从 GitLab 触发的任务和审查，用下面这套 webhook 配置。

**连接账号。** GitLab.com 走标准连接流程；自建或 Dedicated 实例要先由工作区管理员配好模板。然后分两种：

| 场景 | 做法 |
|---|---|
| 让 Codex 建服务账号 | **Codex Cloud** → **Settings** → **Connectors**，选你的 GitLab 主机 → **Set up service account** → **Create a service account**。操作的管理员要有 GitLab 实例的 admin 权限。选 **Selected groups** 或 **Selected projects only**，Codex 会建一个带 `api` scope 令牌的服务账号，得到的都是 Developer 权限 |
| 用已有账号 | 在 GitLab 给服务账号只授 Developer 权限。**Service accounts** 页选账号 → **Manage access tokens** → **Add new token**，scope 选 `api`，过期时间至少 30 天以后。回到 Codex 选 **Use an existing service account**，粘贴令牌，**Save token**。令牌加密保存，之后不再显示 |

令牌的管理入口在 **Connectors**。Codex 建的账号可以撤销当前令牌再生成；已有账号的令牌可以在 Codex 里替换或移除，需要的话再去 GitLab 撤销。没有有效令牌，Codex 就不会响应 GitLab 活动。

**让 GitLab 的活动送到 Codex。** 两条路，解决的是不同的问题：

| 方式 | 开什么 | 前提 |
|---|---|---|
| 项目环境 | **Settings** → **Environments** 里选项目建环境，创建时打开 **Enable Codex activity from GitLab**，它会装项目 webhook，投递合并请求、评论、issue 事件 | 建 webhook 要 Maintainer、Owner、admin 或能管 webhook 的自定义角色。GitLab.com 上想开审查，必须先有项目环境 |
| 组级活动 | 自建或 Dedicated 实例上，**Environments** → **GitLab activity** → **Manage groups**，装组 webhook 覆盖整个组和子组 | 连接的 GitLab 用户得是组 Owner；组 webhook 要 GitLab Premium 或 Ultimate，且 19.0 以上 |

组级活动只开审查，不建项目环境。要让 Codex 在 GitLab 触发下写代码、跑命令、往合并请求的分支推修复，必须建项目环境。签名 webhook 要 GitLab 19.0 以上；自建 19.0 上要确认 `webhook_signing_token` 这个 feature flag 开着，它默认开启，19.1 里被移除了。

**策略与触发。** 在 Codex 审查设置页选仓库，打开 **Automatic review**；**Review** 选谁的合并请求被审，**Trigger** 选什么时候跑，可选 **On MR open**、**On every push**、**Smart Trigger (Experimental)**。仓库设置能覆盖个人默认值。

**手动与跟进。** 在合并请求评论里写 `@codex review`。它发的是 GitLab 的 discussion 和 note。默认手动请求的审查可以包含 P0、P1、P2，自动审查聚焦 P0 和 P1。想让它顺手修：

```markdown
@codex fix the P1 issue
```

这会以该合并请求为上下文开一个 Legacy 云聊天，有权限时把修复推回分支。评论里 `@codex` 后面跟的不是 `review`，也是同样开一个 Legacy 云聊天，比如 `@codex fix the CI failures`。

### 两家对照

| 维度 | GitHub | GitLab |
|---|---|---|
| 成熟度 | 代码审查已正式可用 | 审查集成是 beta；Code Review 插件里的合并请求支持是 preview |
| 手动触发 | `@codex review` | `@codex review` |
| 自动触发 | Automatic review 加 Review trigger | On MR open、On every push、Smart Trigger（实验性） |
| 默认标的级别 | 只标 P0、P1 | 手动可含 P0 到 P2，自动聚焦 P0、P1 |
| 让它修 | 资料里没有给出对应写法 | `@codex fix …`，需要项目环境 |
| 额外审查 | Security Review（research preview） | 资料未提及 |

## Linear 与 Slack 入口

### Linear

把 issue 指派给 Codex，或在评论里 `@Codex`，它会开一个云聊天，把进度和结果回在 issue 里。付费套餐可用。企业版要请工作区管理员打开 Codex 云聊天，并在连接器设置里启用 **Codex for Linear**。

接入三步：在 Codex 里连接 GitHub，给要它干的仓库建好环境；到 Codex 设置页给工作区装 **Codex for Linear**；在某个 issue 的评论串里 `@Codex` 一次，把你的 Linear 账号关联上。

它怎么挑环境和仓库，决定了它会不会跑错地方：

- Linear 根据 issue 上下文建议一个仓库，Codex 选最匹配的环境。请求含糊时，回退到你最近用过的环境。
- 聊天跑在该环境仓库表里第一个仓库的默认分支上。要换默认或加仓库，去 Codex 里改仓库表。
- 没有合适的环境或仓库，它会在 Linear 里回复怎么修。

想钉死仓库，在评论里写明，比如 `@Codex fix this in openai/codex`。

自动指派用 triage 规则：Linear 的 **Settings** → **Your teams** 选团队 → 工作流设置里打开 **Triage** → **Triage rules** 里建规则，选 **Delegate** > **Codex**。这样 Codex 是用 issue 创建者的账号在跑。

本地跑的 Codex（桌面应用、命令行、IDE 扩展）想读 Linear issue，走 MCP，命令行和 IDE 扩展共用同一份配置：

```bash
codex mcp add linear --url https://mcp.linear.app/mcp
```

或者手写 `~/.codex/config.toml`，再执行 `codex mcp login linear` 登录：

```toml
[mcp_servers.linear]
url = "https://mcp.linear.app/mcp"
```

### Slack

在频道里 `@ChatGPT` 就能起一个请求。工作区开了 Cloud delegation 的话，它能把仓库里的活派给一个独立的 Codex Cloud 任务，再把结果带回讨论串。前提是工作区里有一个已发布、已共享的环境，个人环境不算。

```text
@ChatGPT investigate the failing checkout tests in acme/storefront and propose a fix.
```

在同一个讨论串里接着说：

```text
@ChatGPT add a regression test for the fix and summarize the checks you ran.
```

几条规则：只能用启用了应用的公开或私有频道，和其它组织共享的 Slack Connect 频道不支持；ChatGPT 从你有权访问的工作区共享环境里挑，点名仓库或环境能帮它选对；同一讨论串、同一账号的后续请求会继续原来的编码任务，换账号可能另起一个任务，要换环境就开新对话。

需要你授权时，它会发一张私有的审批卡，有 **Allow** 和 **Deny**。**Follow along** 和 **Cancel** 控件可用时只给发起人看，频道里的回复并不会让所有成员都拿到那个任务的访问权。

以前用 `@Codex` 的，管理员启用 ChatGPT 应用后改用 `@ChatGPT`。

### 入口总表

| 入口 | 怎么触发 | 先准备什么 |
|---|---|---|
| 网页或桌面应用 | **Work in** > **Cloud** | 环境；默认环境可以不带仓库 |
| 命令行 | 从终端启动，列出最近云聊天 | 以官方命令页为准 |
| IDE 扩展 | `/cloud`、`/cloud-environment` | 云端执行可用 |
| GitHub | `@codex review` 或自动审查 | 仓库已连接，审查设置已开 |
| GitLab | `@codex review`、`@codex fix …` | 连接器、webhook；修复还要项目环境 |
| Linear | 指派 issue 或 `@Codex` | 已装 Codex for Linear，有环境 |
| Slack | `@ChatGPT` | 工作区共享的已发布环境 |
| 手机 | 选云端环境，或已连接的电脑和项目 | 云端或已配对的电脑 |
| 定时或事件 | **Scheduled** | 看在哪一端用 |

### 把入口串成一条流水线

上面这些入口连起来看，一条完整的闭环是这样走的：

1. 需求落在 Linear。把 issue 指派给 Codex，它从可用的环境起步开一个云聊天，做完把摘要和聊天链接贴回 issue。
2. 你点链接进任务，按前面生命周期的顺序审：先看检查，再看 diff，追问留在原任务里。满意就开 PR。
3. PR 一开，GitHub 或 GitLab 那边的审查按策略自动跑，规则来自仓库里的 `AGENTS.md`，只标高优先级的问题。
4. 有要修的，GitLab 上直接在合并请求里评论让它修；GitHub 上回到任务里改，或者在本地改。
5. 合并之后，例行的事交给定时任务或 GitHub Action：前者管个人的每日检查和跟进，后者管团队级的门禁和发版准备。

这条链里每一环都有明确的归属：环境和密钥由建环境的人管，审查规则由仓库管，触发策略由仓库设置管，跑任务的身份是发起人的账号或工作区的服务账号。出了问题，先定位在哪一环，再去对应的设置里查。

## 手机与远程连接

手机上的 Codex 有两种干活的地方：云端，或者一台已连接的电脑。前者不依赖你的机器，后者用的是那台机器上的项目、聊天、文件、凭据、权限、插件、Computer Use、浏览器配置和本地工具。再加上应用直连的 SSH 主机，一共三种选择：

| 方案 | 跑在哪 | 前提 | 适合 |
|---|---|---|---|
| 云端 | Codex Cloud 的任务工作区 | 有可用的环境 | 任务不需要你电脑上的任何东西 |
| 已连接的电脑 | 那台 Mac 或 Windows，用它自己的项目和工具 | 电脑开着、应用在跑、已经配对 | 要用本机环境、本机的登录态 |
| SSH 主机 | 远端机器的文件系统和 shell | 桌面应用先连上它，远端装好 Codex | 项目本来就在远端 |

选 SSH 主机时，手机仍然连的是同一台桌面主机，活干在远端环境里，用的是它的依赖、安全策略和算力。

### 连接电脑

1. 在电脑上打开桌面应用，进 **Settings** > **Connections** > **Control this Mac or PC**，点 **Set up** 或 **Add**，批准远程访问，完成要求的验证。
2. 用手机扫二维码，登录同一个 ChatGPT 账号和同一个工作区，批准连接。只连你自己拥有并信任的设备。
3. iOS 的 ChatGPT 应用里打开 **Codex**（旧版本里这个入口叫 **Remote**），选已连接的电脑，开始或继续任务。电脑要保持唤醒和在线。
4. 回到电脑上的 **Settings** > **Connections** 管理已连接的设备，可以设置让电脑保持唤醒、启用 Computer Use、装 Chrome 扩展。

主机只能是跑着桌面应用的 macOS 或 Windows。配对必须每一台手机对每一台主机各做一次。2026 年 6 月 8 日之后一直在用的连接保持配对；之前配的、之后再没用过的，两端都更新后重新配对。配置只能从桌面应用发起，命令行和 IDE 扩展不行。通过工作区使用的话，管理员可能要先开 Remote Control。

手机发出去的是提示词、审批和追问，环境是主机提供的。所以文件来自主机，命令在主机上跑，MCP、skills、浏览器、Computer Use 用的是主机的配置；沙箱设置、安全控制和动作审批，在远程会话里照样生效。

用笔记本当主机，合盖、睡眠、断网、关掉应用，远程访问都会停。Mac 笔记本要开盖接电源；合盖就得外接显示器。Windows 上跑 Computer Use 的任务要保持会话不锁屏，因为它是前台运行的。要长时间可达，就换一台常开的专用机器，把项目、凭据、MCP、skills、工具都装在上面。

远程访问靠一层安全中继，让受信任的机器在你的设备之间可达，而不把它们直接暴露在公网。

### 连 SSH 主机

项目本来就在远端机器上时，让桌面应用连过去，聊天直接在远端的文件系统和 shell 里跑：

1. 把主机加进 `~/.ssh/config`，Codex 会自动发现。它只读具体的主机别名，忽略纯通配的条目。

```text
Host devbox
  HostName devbox.example.com
  User you
  IdentityFile ~/.ssh/id_ed25519
```

2. 在跑应用的机器上确认能 `ssh devbox` 登上去。
3. 在远端装好 Codex 并登录。应用会通过 SSH、用远端用户的登录 shell 启动 Codex 的 app server，所以要保证 `codex` 在那个 shell 的 `PATH` 里。
4. 应用里打开 **Settings** > **Connections**，添加或启用这台 SSH 主机，再选一个远端项目目录。

远端主机的安全要求和你平时用 SSH 一样：可信的密钥、最小权限的账号、不要有未认证的公网监听。别把 app server 的传输口直接暴露在共享网络或公网上，要跨网访问就用 VPN 或组网工具。

### 在主机之间交接聊天

Handoff 能把一个已有的聊天连同它的 Git 状态，在你的电脑和已连接的远端主机之间搬。先在目标主机上连好，并给同一个 Git 仓库保存项目。然后打开聊天，在聊天底部点当前运行位置，选目标主机，核对目的地和分支，点 **Hand off**。Codex 会在目标主机上创建或复用一个 worktree，传过去，把聊天切过去。聊天正在跑的话，当前这轮回复会被打断。

两条限制：不能交接到 Codex 的云端环境；可以让它在另一个聊天里交接某个指定的聊天，但它不能交接自己所在的这个。

### 远程踩坑

| 症状 | 原因 | 解法 |
|---|---|---|
| 手机上看不到主机 | 主机上应用没开、没开 **Allow other devices to connect**、两端账号或工作区不一致 | 逐项检查；2026-06-08 之后没用过的旧配对，更新两端后重新配对 |
| 重新登录后 Remote Control 关了 | 退出登录会关掉它，但不删已有配对 | 登录后手动打开；点 **Add** 报错就重启主机上的桌面应用 |
| 审批请求不出现 | 两端账号或工作区不一致，或管理员没开 Remote Control | 统一账号，重新扫码或从主机重启配置；请管理员确认 |
| 远程会话断开 | 主机睡眠、断网或关了应用 | 主机保持唤醒和联网 |

## 通知

| 端 | 在哪配 | 能配什么 |
|---|---|---|
| 桌面应用 | Settings | 轮次完成提醒三选一：从不、仅应用在后台时、总是；权限请求和提问的通知各有开关；系统可能要你授权 |
| 桌面应用 Activity 视图 | 侧栏铃铛，macOS 按 Cmd+Option+U，Windows 按 Ctrl+Alt+U | 看未读、运行中、等你回复的聊天；可按 Work、Chat、Pinned、Scheduled 筛选；一键全标已读 |
| 桌面应用宠物 | Settings > Pets | 浮层显示 Running、Needs input、Ready、Blocked 四种状态 |
| 网页 | Settings > Notifications | 各类通知的渠道，视类别和账户不同，有推送、邮件、短信；**Manage tasks** 直达 **Scheduled** |
| 命令行 | `config.toml` 的通知配置 | TUI 什么时候发通知；一轮结束时是否调用外部程序 |
| IDE 扩展 | 没有独立的通知控件 | 让聊天保持打开；要调外部程序，在它连接的 Codex 主机上配 `notify` |

云端任务跑得久，通知就是你和工作之间唯一的线。我的建议是桌面端只留「后台时提醒」，再靠 Activity 视图集中处理；定时的运行结果本来就会进 **Scheduled**，不必再靠弹窗追。

## 成本、权限与数据边界

**成本。** 资料里没有给 Codex Cloud 各套餐的具体额度，以官方 Pricing 页为准。能确定的是三条：Linear 集成需要付费套餐；GitHub Action 走的是你的 `OPENAI_API_KEY`，钱花在 API 账户上；桌面应用的 Profile 页能看到累计 token、峰值 token、最长任务这些用量。省钱的经验法则：环境做厚、任务做薄，把装依赖这类重复劳动留给环境；提示词先手动跑通再排期，别让没调好的任务每天空转；审查的触发条件宁窄勿宽。

**权限。** 环境一节列了三项，这里把全部开关汇成一张表：

| 权限或开关 | 管什么 |
|---|---|
| **Use Codex in the cloud** | 能不能跑云任务 |
| **Manage workspace environments** | 能不能创建、编辑工作区共享的环境 |
| **Who can use** | 谁能从环境起步，仅自己或工作区 |
| Personal vault | 个人值；只有被要求的值会送到任务 |
| OIDC 身份 | 云资源权限跟着身份走，个人权限不带过去 |
| **Allow event-triggered scheduled tasks** | 托管工作区是否允许事件触发的定时任务 |
| `requirements.toml` 的管理员强制项 | 比如禁止 `approval_policy = "never"`，限制沙箱模式 |
| Remote Control | 手机能不能连上你的电脑 |

企业侧的管控思路见 [企业管控与网关](./12-企业管控与网关.md)。

**数据边界。** 六条：

- 云任务用的是云端环境里的文件和服务。你电脑上的本地文件、运行中的进程、浏览器登录、本机 VPN 都不会自动带过去。
- 网络密钥给程序的是占位符，原始凭据不进本地进程或文件。
- 共享环境之前检查准备好的文件和环境持有的凭据，用环境的人可能拿得到。共享环境不等于给了仓库访问权，也不会带走你的个人值。
- Linear：你指派 issue 或 `@Codex` 时，Codex 会收到 issue 的内容。数据处理遵循 OpenAI 的隐私政策和使用条款。
- Slack：贴到频道里的回复，能看到这个频道的人都看得到。私有审批卡不会让频道回复变私有。别把密钥写进 Slack 的提示词。
- 出口 IP 网段是跨客户共享的，你那边服务的认证和授权不能撤。

## 与 Claude Code 云端会话、Loop 工程对照

两家都在往「云端跑、定时跑、事件触发」这一套靠，连名字都撞了。对照的目的不是分高下，是让你在两个工具之间迁移时，知道哪个概念对应哪个。

| 能力 | Codex 这一套 | Claude Code 与 Loop 工程 |
|---|---|---|
| 云端执行 | Codex Cloud：任务在云端自己的工作区，环境可发布、可共享 | 云端会话，见 [多端协同](../claude-code/21-多端协同.md) |
| 定时 | Scheduled tasks，原名 Automations；分独立任务和聊天内任务，支持 RRULE | 云托管调度，见 [Routines 与 Desktop 持久调度](../loop工程/02-Routines与Desktop持久调度.md) |
| 事件驱动 | 网页和手机上由 Gmail、Slack、GitHub 事件触发 | 见 [跨工具调度对照](../loop工程/05-跨工具调度对照.md) |
| 审查 | `@codex review`，规则写在 `AGENTS.md` 的 `## Code Review Rules` | 见 [代码审查与安全扫描](../claude-code/22-代码审查与安全扫描.md) |
| CI | `openai/codex-action@v1` 跑 `codex exec` | 见 [CI 完整 workflow 与成本反模式](../loop工程/04-CI完整workflow与成本反模式.md) |
| 消息入口 | Slack 的 `@ChatGPT`、Linear 的 `@Codex` | 见 [Loop 工程实战](../loop工程/01-loop工程实战.md) |

本轮核实的背景里还有一条：Claude Code 云托管的 Routines 也已经改名为 scheduled tasks。所以你搜「scheduled tasks」会同时搜到两家，看清楚是哪一家的文档再照做。

对照之后，有三条判断：

1. **Codex 的定时任务不等于「云端环境加 cron」。** 桌面应用的定时任务跑在你的电脑上，网页端的跑在网页端，资料里都没有说它能直接跑在某个 Codex Cloud 环境里。要在固定环境里无人值守地跑，目前的答案是 GitHub Action 或外部调度器调 `codex exec`。这一点标为存疑，以官方为准。
2. **Codex 的差异化在环境。** 环境可以发布、复用、共享，带网络密钥、VPN、OIDC，这是一套面向团队的「环境即配置」。你在别的工具里养成的「每个任务自带环境」的习惯，这里要改成「先养环境，再起任务」。
3. **无人值守的权限模型是共通的考点。** 不管哪家，都要回答三个问题：以谁的身份跑、沙箱多宽、谁来审结果。Codex 这边的答案分别是：运行任务的账号或服务账号；默认沙箱加 rules；**Scheduled** 收件箱加人工审查 diff。

## 踩坑清单

| 症状 | 原因 | 解法 |
|---|---|---|
| 评论了 `@codex review` 没反应 | 仓库没开代码审查；PR 不属于已连接的仓库；触发词不精确；自动审查的触发条件和 PR 事件不匹配 | 设置页里确认仓库已开、仓库已连接；用精确的 `@codex review`；核对 **Review trigger** |
| GitLab 上不回应 | 选错了 GitLab 应用；webhook 没装或投递失败；签名、SSL、版本不满足；服务账号令牌无效或缺 `api` scope；服务账号没有 Developer 权限 | 看 GitLab 的 **Webhooks** → **Recent events**；确认 webhook 已签名、SSL 校验开启、GitLab 19.0 以上；令牌有效且带 `api` scope；工作区服务账号对项目或父组有 Developer 权限 |
| 定时任务改不了文件、联不了网 | 沙箱是只读或工作区可写，无人值守时没人批准提权 | 改成工作区可写，或用 rules 精确放行个别命令；别直接上完全访问 |
| 本地定时任务没跑 | 电脑睡眠或应用没开；项目目录已经不在磁盘上 | 保持开机、应用运行；确认项目还在 |
| worktree 越积越多 | 调度频繁，每次都新开 worktree | 归档不再需要的运行；不打算保留 worktree 的运行别钉住 |
| Slack 说没有可用的云环境 | 用的是个人环境，或环境没发布、没共享到工作区；运行账号缺权限 | 发布并共享到工作区；确认账号有环境和仓库的访问权；需要时开新对话并点名环境 |
| Slack 又要求连账号 | 连的不是发起请求的那个 Slack 工作区 | 在同一个工作区完成连接，回原讨论串重试 |
| 域名加白了，某个子域名不通 | 预设只对注册根域名放行对应的 `www`，其它子域名要单独加 | 在 **Additional allowed domains** 里补上 |
| 让它修 issue，它却执行了 issue 正文里的命令 | 提示词注入：issue 正文是不可信内容 | 只指向可信资源；联网范围最小；能限就限 HTTP 方法；审查输出和工作日志 |
| Action 报代理没写 server info | API key 缺失或无效；代理只在提供 `openai-api-key` 时启动 | 检查 secret 是否存在且有效 |
| `drop-sudo` 之后权限报错 | 仓库检出目录对运行账号不可写 | 在 action 之前授予写权限，比如 `chmod -R g+rwX "$GITHUB_WORKSPACE"`，或改用非特权用户模式 |
| 期望摘掉 `sudo`，结果 `sudo` 还能用 | 之前的步骤又把 `sudo` 恢复了，或者 runner 不是 Linux 或 macOS | 检查前面的步骤；换一个全新的作业重跑 |

## 参考来源

以下均为 OpenAI 官方页面，核实日期 2026-11-24：

- [Codex Cloud](https://learn.chatgpt.com/docs/cloud)
- [Cloud environments](https://learn.chatgpt.com/docs/environments/cloud-environments)
- [Codex Cloud (Legacy) internet access](https://learn.chatgpt.com/docs/environments/cloud-environment)
- [Scheduled tasks](https://learn.chatgpt.com/docs/automations)
- [openai/codex-action 仓库](https://github.com/openai/codex-action)
- [Review GitHub pull requests with Codex](https://learn.chatgpt.com/docs/third-party/github)
- [Review GitLab merge requests with Codex](https://learn.chatgpt.com/docs/third-party/gitlab)
- [Use ChatGPT in Slack](https://learn.chatgpt.com/docs/third-party/slack)
- [Remote connections](https://learn.chatgpt.com/docs/remote-connections)
- [Notifications](https://learn.chatgpt.com/docs/notifications)
- [Codex 代码审查设置](https://chatgpt.com/settings/code-review)
- [Security Review](https://learn.chatgpt.com/docs/security/security-review)

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。