# Antigravity CLI 与从 Gemini CLI 迁移：个人用户该装什么、旧配置怎么搬

> 对照 [antigravity.google/docs](https://antigravity.google/docs)、[Antigravity CLI 官方迁移文档](https://antigravity.google/docs/cli/gcli-migration) 与 Gemini CLI 官方仓库 google-gemini/gemini-cli 的 README 核实，核实日期 **2026-11-26**；版本以官方为准。

## 先说结论

三句话先定位，后面逐条给依据。

- 个人用户（免费账号、Google AI Pro、Google AI Ultra）在 Gemini CLI 上的入口，官方已于 2026 年 6 月 18 日关停，迁到了 Antigravity CLI，命令是 `agy`。
- 组织用户（Gemini Code Assist Standard / Enterprise 许可证，或 Google Cloud 上的 Code Assist for GitHub）不受影响，Gemini CLI 照常用，不用迁。
- 只想在脚本、CI 或别的 agent 里直接调 Gemini 模型的，官方另有 Gemini API CLI（`gemini-api`）。它不是编码 harness，和前两者不是一回事。

先对号入座：

| 你的账号或用法 | 现在该用什么 | 要不要迁 |
| :--- | :--- | :--- |
| 个人 Google 账号：免费、Google AI Pro、Google AI Ultra | Antigravity CLI（`agy`） | 要，见「从 Gemini CLI 迁移」 |
| 组织账号：Gemini Code Assist Standard / Enterprise，或 Google Cloud 上的 Code Assist for GitHub | Gemini CLI（`gemini`），访问不变 | 不用；想试 `agy`，两个可以并存 |
| 手里还有旧的付费 Gemini API key、Gemini Enterprise Agent Platform API key 或 Vertex key | Gemini CLI 仍然可用 | 不强制；要用 Gemini 4 系列得换路 |
| 脚本、CI，或让别的 agent 直接调 Gemini 模型 | Gemini API CLI（`gemini-api`），或直接用 API key | 不是迁移问题，按需选 |

### 公告四条，逐条对回原文

Gemini CLI 官方仓库 README 开头是一个标了 IMPORTANT 的公告块，标题是「Read before installing — Gemini CLI status & tool guide」。四条逐条对回：

| 条目 | README 原文 | 意思 | 对你意味着什么 |
| :--- | :--- | :--- | :--- |
| 1 | **Enterprise Code Assist only:** Designed for **Gemini Code Assist Standard / Enterprise** licenses and **Code Assist for GitHub** on Google Cloud (your access remains unchanged). | 只面向企业 Code Assist：为 Gemini Code Assist Standard / Enterprise 许可证，以及 Google Cloud 上的 Code Assist for GitHub 而设计，这些用户的访问不变。 | 手里有这类许可证，继续用。没有，就别再把它当免费工具装。 |
| 2 | **No free tier or Google AI plans:** Free individual access and **Google AI Pro / Ultra** (Google One) moved to Antigravity CLI on June 18, 2026. | 没有免费层，也不支持 Google AI 订阅：个人免费入口和 Google AI Pro / Ultra（Google One）已在 2026 年 6 月 18 日迁往 Antigravity CLI。 | 个人用户换 `agy`，旧配置按下文迁移。 |
| 3 | **Not optimized for Gemini 4+:** Not tuned for the **Gemini 4** series (for example, Gemini 4 Argon) or future releases in this or later generations. | 没有为 Gemini 4 及以后的系列调优，举的例子是 Gemini 4 Argon。 | 想用这一代模型，别指望 Gemini CLI。 |
| 4 | **Not for model benchmarks:** Don't use Gemini CLI to benchmark Gemini models — its harness isn't tuned for Gemini 4+ and produces unrepresentative scores. | 不要拿 Gemini CLI 给 Gemini 模型跑基准：它的 harness 没为 Gemini 4 及以后调优，跑出的分数不具代表性。 | 做模型评测时，Gemini CLI 的成绩不能代表 Gemini 4 系列。 |

公告块下面一句是 README 对它的正式定义：Gemini CLI 是一个开源的终端 agent，为 Google Cloud 上的企业 Gemini Code Assist 工作流而维护。

README 其余部分和这个定位是自洽的，两处细节能佐证。认证选项里，「用 Google 账号登录」那条专门提醒，使用组织付费的 Code Assist 许可证时要设置 `GOOGLE_CLOUD_PROJECT`。基本用法示例指定的模型还是 `gemini-2.5-flash`。

### 官方对照：你该用哪个 CLI

README 在公告块里直接给了一张「Which Google CLI do you need?」表。译成中文，命令名和链接原样保留：

| 工具 | 适合谁 | 官方链接 |
| :--- | :--- | :--- |
| **Antigravity CLI**（`agy`） | 交互式多 agent 编码终端。用于 **Gemini 4 Argon** 及更新的模型；免费账号或 **Google AI Pro / Ultra** 账号；或者 Google Cloud。 | [下载](https://antigravity.google/download) · [迁移](https://antigravity.google/docs/cli/gcli-migration) · [Argon 发布文](https://antigravity.google/blog/gemini-4-argon-in-google-antigravity) |
| **Gemini API CLI**（`gemini-api`） | 无状态的 API 命令行（*不是编码 harness*）。给 agent（`agy`、Claude Code、Codex）、脚本和 CI 提供直接调用 Gemini 模型、媒体生成、文件分析和托管 agent 的命令。 | [GitHub](https://github.com/google-gemini/gemini-api-cli) · [Releases](https://github.com/google-gemini/gemini-api-cli/releases) · [API 文档](https://ai.google.dev/gemini-api/docs) |
| **Gemini CLI**（`gemini`，即这个仓库） | 持有 **Gemini Code Assist Standard / Enterprise** 或 Google Cloud 上 **Code Assist for GitHub** 的组织（外加旧的付费 API / Vertex key）。 | [文档](https://geminicli.com/docs/) |

三个工具一句话分清：

- `agy` 是你坐下来干活的地方：终端里有 agent、有子代理、有审查面板。
- `gemini-api` 是一根管子：没有编码 harness，给程序调模型用。它服务的对象里明确列了 `agy`、Claude Code、Codex。
- `gemini` 继续维护，但只为 Google Cloud 上的企业 Gemini Code Assist 工作流服务。

### 时间线

| 日期 | 发生了什么 | 出处 |
| :--- | :--- | :--- |
| 2025 年 | Gemini CLI 发布。过渡公告回顾时提到：社区超过 10 万 GitHub star、6000 个合并的 PR、数百位贡献者。 | 过渡公告 |
| 2026-05-19 | Google 开发者博客发布过渡公告；Antigravity CLI 当天对所有人开放。 | 过渡公告 |
| 2026-06-18 | Gemini CLI 和 Gemini Code Assist IDE 扩展停止为 Google AI Pro / Ultra 用户，以及通过 Gemini Code Assist for individuals 免费使用的个人提供服务。 | 过渡公告、README |
| 2026-11-26 | 本书核对，README 开头仍挂着这份公告。 | README |

有一处要读细。公告里关于 Code Assist for GitHub 有两句看似矛盾的话：一句说 6 月 18 日起 GitHub 组织上不再有新的安装，随后几周请求停止；另一句说「通过 Google Cloud 使用 Code Assist for GitHub 的组织，访问不变」。两句不冲突：停的是挂在 GitHub 组织那一侧的安装，留的是走 Google Cloud 的那一种。你属于哪一种，先问管理员。

### 官方两处资料不一致，本书怎么取舍

本书 `gemini-cli/` 目录的前 6 篇是对照文档站 geminicli.com/docs 写的。核实时（2026-11-26），文档站的[认证页](https://www.geminicli.com/docs/get-started/authentication)和配额页仍按「个人免费层」描述；而仓库 README 用带日期的公告说，个人免费入口已经迁走。同一个产品，两处官方资料说法不一致。

本书的处理：

- 现状判断（谁还能用、个人该装什么）：以带日期的官方公告（2026-05-19）和 README（2026-11-26 抓取）为准。公告有明确的时间点和生效范围，文档站那两页没有。
- Gemini CLI 的操作细节（配置、沙箱、Skills、MCP、headless）：仍以文档站为准，那部分对组织用户继续有效。
- 前 6 篇里讲到认证与额度的地方，以本篇为准。

读者自己判断的原则：看到任何「Gemini CLI 免费额度」的说法，先找页面上的日期。没有日期的额度描述，在这件事上不可信。

## Antigravity CLI 是什么

### 定位：Google 把终端 agent 收进了 Antigravity

过渡公告解释了为什么要换。官方的说法是，社区反馈表明用户的工作流已经超出了 2025 年的早期形态：你现在需要多个 agent 互相通信、拆分工作、解决复杂问题，这意味着终端工具必须和其余工作流共享一个统一的后端。于是 Google 把精力集中到一个产品，Google Antigravity，官方称它为「agent 优先的首选开发平台」，里面包含一个强大的服务端 harness，和一套全新的终端体验，就是 Antigravity CLI。

公告列了三个卖点，每一个都是架构层面的变化：

| 公告里的说法 | 落到实处 |
| :--- | :--- |
| **Faster execution**：Built in Go, Antigravity CLI is snappier and more responsive. | CLI 本体用 Go 写。安装脚本下的是一个二进制，装到 `~/.local/bin/agy`，不是 npm 包。 |
| **Asynchronous workflows**：Antigravity CLI orchestrates multiple agents for complex tasks in the background, letting you run large-scale refactors or research several topics without locking up your terminal session. | 异步工作流。复杂任务由多个 agent 在后台做，大范围重构、同时调研几个题目都不会把终端锁住。 |
| **Unified architecture**：Antigravity CLI shares the same agent harness as Antigravity 2.0, the new Antigravity desktop application, ensuring that all future improvements to core agents are automatically applied wherever you use them. | 统一架构。和桌面应用 Antigravity 2.0 共用同一套 agent harness，核心 agent 的改进自动落到每个入口。 |

功能页把第三点说得更直白：Antigravity App 和 Antigravity CLI 跑的是同一个 agent，所以大多数功能两边都能用。

「服务端 harness」这四个字值得停一下。下面三条是我的推导，不是官方原话，但每一条都能在官方页面里找到印证：

1. 登录态是一枚会话令牌，不是本地 API key。令牌存在操作系统的原生钥匙串里（认证页）。
2. headless 模式用的是「缓存的凭据」。所以官方要求先开一次交互式 `agy` 登录，否则 CI 里会直接报 `authentication required`（headless 页）。
3. 一部分功能开关是账号策略，不是本地设置。`auto` 模式、语音听写、AI credits 兜底，官方都注明了商业或企业账号不可用。

### 和 Gemini CLI 放在一起看

| 维度 | Gemini CLI（`gemini`） | Antigravity CLI（`agy`） |
| :--- | :--- | :--- |
| 官方定位 | 开源终端 agent，为 Google Cloud 上的企业 Gemini Code Assist 工作流维护 | 交互式多 agent 编码终端 |
| 实现 | npm 包。README 给了五种装法：npx、npm 全局、Homebrew、MacPorts、Anaconda | Go 编写；安装脚本下二进制 |
| 面向的账号 | Code Assist Standard / Enterprise、Google Cloud 上的 Code Assist for GitHub、旧的付费 API / Vertex key | 免费、Google AI Pro / Ultra、Google Cloud |
| 登录方式 | Google 账号 OAuth、`GEMINI_API_KEY`、Vertex AI（`GOOGLE_API_KEY` 加 `GOOGLE_GENAI_USE_VERTEXAI=true`） | 浏览器登录（令牌进钥匙串）、Gemini API key、Google Cloud ADC |
| 模型 | 未为 Gemini 4 系列调优 | 面向 Gemini 4 Argon 及更新的模型 |
| headless | `gemini -p "..."`，`--output-format json` 或 `stream-json` | `agy -p "..."`，三种输出格式，另有结构化输出和流式输入 |
| 许可证 | Apache 2.0，README 写明完全开源 | 本书手头的官方资料没有写，不下结论 |

### 保留了什么，「不保证一一对应」指什么

过渡公告原话：一开始不会有 1:1 的功能对等，但 Antigravity CLI 保住了 Gemini CLI 最关键的几样，Agent Skills、Hooks、Subagents，以及 Extensions（现在叫 Antigravity 插件）。公告还特意说，不管你原来用 Gemini CLI 做什么，要一个有依据的快速答案、搭起并写出一个新项目、帮忙开通云资源，在 Antigravity CLI 里都还能做。

「不保证一一对应」不是客套。把官方资料里能落实的差异列出来，就是下面这张表：

| 能力 | 保住了 | 对不上的地方 |
| :--- | :--- | :--- |
| 规则文件 | 完整保留，路径不变 | 没有差异，不用动 |
| Skills | 保留，全局和工作区都能放 | 路径变了；工作区那份必须手工搬 |
| MCP | 保留 | 配置搬进独立文件，地址键改名，远程传输只认一种 |
| Extensions | 变成插件 | 要跑一次导入命令；旧的 commands 被转成 skills |
| Hooks | 保留 | 配置在 `hooks.json`，写在 `settings.json` 里的不会被加载 |
| Subagents | 保留 | 迁移页没给旧路径的对照，要手工重写 |
| 终端外观 | 设置会自动对齐 | 迁移页 Note：部分自定义终端主题、实验性的视觉覆盖层可能不支持 |

最后一行是迁移页的原话（Partial parity）：Antigravity CLI 保留了对工作区 skills、规则和 MCP 服务器的支持，但 Gemini CLI 里某些自定义的终端主题或实验性视觉覆盖层可能不被支持。官方把界线划得很清楚：工作流相关的东西保，装饰性的东西不保证。

## 安装与登录

### 安装：一条命令下二进制

官方给的是自动安装脚本，按系统分三条：

```bash
# macOS / Linux（安装页在这一格里还列了 Googlebook）
curl -fsSL https://antigravity.google/cli/install.sh | bash
```

```powershell
# Windows，PowerShell
irm https://antigravity.google/cli/install.ps1 | iex
```

```cmd
:: Windows，CMD
curl -fsSL https://antigravity.google/cli/install.cmd -o install.cmd && install.cmd && del install.cmd
```

| 系统 | 默认二进制位置 | 装完验证 |
| :--- | :--- | :--- |
| macOS / Linux | `~/.local/bin/agy` | `agy --version` |
| Windows（PowerShell 和 CMD 相同） | `C:\Users\<username>\AppData\Local\agy\bin` | `agy --version` |

对比 Gemini CLI 的安装步骤，有两点不同。第一，装的是二进制，官方安装页的步骤里没有 Node.js 和 npm 这一步。第二，它会自己更新：CLI 内置一个静态链接的自更新器，在后台运行（故障排查页）。

安装脚本接受两个定制参数（认证页「Installation flags」一节；官方只给了参数名和含义，没给完整的命令行写法）：

| 参数 | 作用 | 什么时候用 |
| :--- | :--- | :--- |
| `--skip-aliases` | 跳过对 shell 配置文件里别名的清理，脚本不会清掉或改写旧的 `agy`、`antigravity` 别名 | 你自己给 `agy` 设过别名，不想被覆盖 |
| `--skip-path` | 跳过往 shell 配置文件追加 `PATH`，脚本不改你的环境变量 | 你用 dotfiles 管配置，或者想自己管 `PATH` |

第一次启动 `agy` 时还有三个交互选项，属于安装的收尾：

| 选项 | 取值 | 说明 |
| :--- | :--- | :--- |
| 配色（Color scheme） | Dark、Solarized Dark、Solarized Light、终端默认 | 对应配置键 `colorScheme` |
| 渲染模式（Rendering mode） | Alt-Screen（全屏缓冲区）、Inline（顺序输出，进终端历史） | 对应配置键 `altScreenMode` |
| 工作区信任（Workspace trust） | 确认你信任当前仓库目录 | 在 agent 开始给文件建索引之前确认；对应配置键 `trustedWorkspaces`，由 CLI 自动追加条目 |

### 登录：先分清你在哪种机器上

Antigravity 的登录层是统一的：桌面应用、CLI、IDE 扩展、SDK 在本机任意一处登录，凭据在本机共用。CLI 具体怎么走，取决于它在哪种环境里运行：

| 场景 | CLI 的行为 | 你要做的事 |
| :--- | :--- | :--- |
| 本机，第一次 | 去系统钥匙串里找，没有有效令牌，就自动打开本机默认浏览器 | 用个人 Google 账号登录；Gemini Enterprise 用户选 **Business account**，再选 **Continue with Google Cloud**，或者选 **Advanced WIF Configuration** 填组织给的配置串 |
| 本机，再次启动 | 钥匙串里有有效令牌，静默登录，不开浏览器 | 无 |
| 远程 SSH | 检测到 SSH 环境，开不了本机浏览器，改走手工 URL 循环：打印一个授权 URL | 把 URL 复制到本机浏览器打开并登录；浏览器显示一串字母数字组成的授权码；回到 SSH 终端粘贴进去 |
| CI 或无浏览器，用自己的 key | 模型请求直接发往 Gemini API，CLI 不建立账号会话 | 设 `modelProvider` 和 `GEMINI_API_KEY`，见下文 |
| 企业自动化 | 走 Google Cloud ADC | 先 `gcloud auth application-default login --project {GCP_PROJECT}`，再 `export AGY_ADC_AUTH=true`；可选 `GOOGLE_CLOUD_QUOTA_PROJECT` 和 `GOOGLE_CLOUD_LOCATION`；退出 ADC 用 `unset AGY_ADC_AUTH` 后重开终端 |

钥匙串是操作系统的原生机制：macOS 是 Apple Keychain，Linux 是 Secret Service（走 D-Bus），Windows 是 Windows Credential Manager。

再按账号类型分一次：

| 账号类型 | 怎么登录 | 注意 |
| :--- | :--- | :--- |
| 个人 Google 账号（Free、Pro、Ultra） | 浏览器里用个人账号登录 | 地区、年龄、账号类型三项先过，见下一小节 |
| Gemini Enterprise | 选 **Business account**，走 **Continue with Google Cloud** 或 WIF 配置串 | 认证页把这种登录标为 Preview；管理员要先分配许可证 |
| Google Cloud ADC | `AGY_ADC_AUTH=true` | 面向无头的企业环境和自动化终端流程 |
| Gemini API key | `modelProvider` 加 `GEMINI_API_KEY` | 不建立账号会话 |

退出登录用提示框里的 `/logout`。官方说明它做两件事：清除活动凭据和本地缓存目录；把钥匙串里保存的登录配置一并清掉。

**API key 模式**

这条路适合 headless 和 CI：没有浏览器可以完成登录，就别建立账号会话。key 在 Google AI Studio 创建。配置分两步，缺一不可。

`~/.gemini/antigravity-cli/settings.json`：

```json
{
  "modelProvider": "gemini"
}
```

```bash
export GEMINI_API_KEY="your-api-key"   # 只对当前 shell 生效；要长期用，把同一行写进 ~/.zshrc 或 ~/.bashrc
agy
```

几个容易踩的点，都是认证页明写的：

- 只设 `GEMINI_API_KEY` 环境变量、不设 `modelProvider`，没有任何效果。
- 这个模式下 `/logout` 无效，因为没有可清的会话。
- 想把请求发到别的 Gemini 兼容端点，设 `GOOGLE_GEMINI_BASE_URL`。
- 想回到默认的账号登录：从 `settings.json` 里删掉 `modelProvider`，重启 CLI。
- `modelProvider` 设成了 `gemini`，却又取消了 `GEMINI_API_KEY`，CLI 会启动不了。
- CLI 只认环境变量里的 `GEMINI_API_KEY`，不读 `.env` 文件，也不认 `GOOGLE_API_KEY`。
- 启动时只检查 key 非空。key 被吊销或没权限，要到第一次对话才报错。

这个模式下界面头部显示的是 **Gemini API key**，不是账号邮箱。

另外提醒一句，别把 IDE 扩展的配置照搬过来。认证页里有一张按 `auth.type` 取值的表（`"oauth-personal"`、`"oauth-business"`、`"gemini-api-key"`、`"agent-platform"`），那是给 IntelliJ 系、Zed、Xcode 这类用 JSON 配置外部 agent 的编辑器用的。CLI 参考页列出的 `settings.json` 配置键里没有 `auth.type`，CLI 对应的键是 `modelProvider`。

### 个人账号登录不上，先查四项

FAQ 把个人 Google 账号登录失败的原因归成四类：

| 检查项 | 官方说法 | 备注 |
| :--- | :--- | :--- |
| 地区 | 账号关联的国家或地区必须在可用名单里。不在名单里，目前就用不了。 | 本书核对的名单里没有中国大陆、香港、澳门。关联错了，可以去 Google 服务条款页查看当前关联的国家，并提交申请改区。 |
| 年龄 | 不向 18 岁以下用户提供。 | 符合年龄的可以去做年龄验证。 |
| 账号类型 | 由组织管理的工作或学校账号（比如 Google Workspace 账号）不算个人账号。 | 这类账号要走企业登录。 |
| 企业账号未开通 | 管理员必须先给你的账号开通 Antigravity。 | 详见下面的企业清单。 |

企业账号登录失败，FAQ 给的排查项更细，逐条列给你：

- Google Workspace：管理员必须显式给你的账号分配 Antigravity，没分配就登录失败。
- Gemini Enterprise：登录时选 **Business account**；组织的 Google Cloud 管理员必须给你分配 Gemini Enterprise 许可证或所需的 IAM 角色。登录时看不到许可证，找管理员。
- AI 开发者工具：在 Gemini Enterprise 里可能默认关闭，管理员要在你订阅所在的区域打开。
- 身份：同一个邮箱对应多个身份提供方时，用匹配你 Gemini Enterprise 许可证的那个身份登录。
- 产品范围：企业登录支持 Antigravity App、Antigravity CLI 和 IDE 扩展，不支持独立的 Antigravity IDE。

### 计划与额度：节奏不同，没有公开数字

Antigravity 对个人账号按 Google 的服务条款提供，对团队按 Google Cloud 条款在 Gemini Enterprise 里提供。额度和模型可用性随 Google AI 计划变化：

| 计划 | 额度怎么刷新 | 其它 |
| :--- | :--- | :--- |
| 免费（不在 Pro 或 Ultra） | 每周刷新的额度，外加每周速率上限 | — |
| Google AI Pro | 每 5 小时刷新一次的高额度，直到触到周上限；周上限更高 | — |
| Google AI Ultra | 每 5 小时刷新的最高额度；周上限最高 | 可用第三方模型 |
| 企业（Gemini Enterprise） | 计划页指向企业文档 | 可用模型见下文模型表的 Enterprise 列 |

所有计划共有的部分（计划页「Baseline quota」）：使用 Gemini 模型（包括 Gemini 3.8 Flash 等）作为核心 agent 模型；无限量的 Tab 补全；全部产品功能，包括计划任务和 CLI。

额度的计算方式要理解对。官方说，限额主要取决于可用容量，目的是防滥用；底层和 agent 实际做的工作量相关，所以每次提示消耗的额度不一样。任务简单、agent 很快做完，你就能多发几条；任务复杂，就吃得更多。不要按「每天多少条提示」去估算。官方也保留了调整限额的权利。

本书手头资料里没有任何具体条数或价格。要数字，去官方计划页，以官方为准。

在 CLI 里看额度有三个入口：

| 入口 | 看到什么 |
| :--- | :--- |
| `/usage`（别名 `/quota`） | 模型额度使用情况 |
| 状态栏右侧 | 剩余 credits 数，例如 `AI Credits: 42`；低于警告阈值时高亮提醒 |
| `/credits` | 打开 credits 面板，看详细用量统计，以及购买 credits 和升级订阅的链接 |

### 超量了怎么算

基线额度用完后，能不能继续，取决于计划和一个开关。

- 只有 Google AI Pro 和 Ultra 用户可以超额。超额部分用你购买的 AI credits，或者一次性的促销 credits。
- credits 的消耗按「标准的 Gemini Enterprise 用量定价」计（计划页原话）。资料里没有单价，以官方为准。
- 开关在用户设置里的 **AI Credit Overages**，两个值：**Never** 是从不自动用 credits，等基线额度刷新；**Always** 是基线用完后自动花 credits，额度刷新后自动切回基线。
- CLI 这边的开关是 `useG1Credits`，默认 `false`。也可以在 `/config` 里把 **Use G1 Credits** 设为 on 或 off。商业账号用不了这项。

计划页还明确列了两件目前不支持的事：用自带 key（BYOK）或自带端点来追加额度；通过自定义合同做组织层级。这和认证页的 API key 模式并不矛盾，我的理解是两回事，以官方为准：计划页说的是「在订阅额度之上再叠加自己的 key」；认证页说的是「不用账号登录，整个改走 API key 计费，不建立账号会话」。

## 上手

### 第一次会话

官方快速上手的路径，复制就能跑：

```bash
mkdir agy-demo && cd agy-demo
agy
```

进去之后按这个顺序走一遍，五个动作就把核心界面摸完了：

1. 输入第一条任务，回车：

   ```text
   Write a simple python script to fetch web page text
   ```

   agent 给工作区建索引，制定实现计划，然后把建议的改动拿出来给你看。
2. 提示你审查 artifact 时，按 `Ctrl + R` 打开 **Artifact Review**。用上下方向键移到新建的 `main.py`，或者在主提示框按 `Tab` 看内联 diff。
3. 按 `Y` 批准创建 `main.py`，按 `Esc` 关掉审查面板回到提示框。
4. 再发一条，让它把脚本跑起来：

   ```text
   Run the python script and show me the output
   ```

   按 `Y` 确认执行 `python3 main.py`。
5. 按 `Ctrl + D`，或者输入 `/exit`，关闭会话。

第 2 步最值得留意：agent 的产出先以 artifact 的形式等你审，你点头它才落盘。官方最佳实践页因此建议固定用三段式，先探索、再计划、后执行。官方给的几条做法一张表：

| 做法 | 怎么做 |
| :--- | :--- |
| 建立验证循环 | 工作区里先有测试；没有，就让 agent 先写测试。它改完代码，让它跑本地测试命令，你看它根据输出迭代。官方示例提示：`Implement feature X in main.py. Run npm test afterward to verify the build.` |
| 先探索，再计划，后执行 | 先让它解释代码库怎么解决这个问题，再要一份实现计划，你批准之后才让它改代码 |
| 走偏了立刻按 `Esc` | 看到它搜索方式不对，或者写的代码偏离你的意图，马上中断，别等它做完 |
| 连续改坏了用 `/rewind` | 回到之前稳定的点，不用丢掉整个会话 |
| 拿不准方案就 `/fork` | 先到一个稳定的基线，再分支出去试；失败了用 `/resume` 切回主线 |
| 大范围扫描让子代理并行 | 让主 agent 派并发的后台子代理，你继续在主屏工作 |

### 选模型与推理档位

| 操作 | 命令 | 说明 |
| :--- | :--- | :--- |
| 选模型 | `/model` | 选择跨会话保留 |
| 单条提示临时换模型 | `/model <model> <prompt>` | 不改默认模型 |
| 设置或查看推理档位 | `/effort [level]` | 可用档位随模型而定 |
| 启动时指定 | `agy --model <slug>`、`agy --effort <level>` | 只对本次会话生效 |
| 列出可用模型的 slug | `agy models` | 在 shell 里跑，不在提示框里 |

推理档位官方叫 thinking level，模型页列的是 `Low`、`Medium`、`High` 三档，用来在「快速改一点的响应速度」和「复杂架构、调试的深度推理」之间取舍。`agy models` 列出的 slug 把档位直接编进了名字，例如 `gemini-4-argon-high`、`gemini-4-argon-medium`、`gemini-3.8-flash-high`、`gemini-3.8-flash-medium`，再往下还有 `gemini-3.7-flash-*`、`gemini-3.6-flash-*`、`gemini-3.1-pro-high`。所以用 `--model` 钉模型时，选 slug 就等于同时选了档位。

会话中途换模型要注意一点：当前这一轮不会换。agent 会继续用之前选的模型，直到做完这一轮的步骤，或者你取消执行。

**能用哪些模型，看你的计划**

| 模型 | 免费 & Google AI Plus | Google AI Pro | Google AI Ultra | Enterprise |
| :--- | :--- | :--- | :--- | :--- |
| Gemini 4 Argon | 不可用 | 可用（注 1） | 可用 | 可用 |
| Gemini 3.8 Flash | 可用 | 可用 | 可用 | 可用 |
| Gemini 3.7 Flash | 不可用 | 不可用 | 不可用 | 可用 |
| Gemini 3.6 Flash | 不可用 | 不可用 | 不可用 | 可用 |
| Gemini 3.1 Pro | 不可用 | 不可用 | 不可用 | 可用 |
| Claude Sonnet 5.5 (thinking) | 不可用 | 可用（注 2） | 可用 | 可用 |
| Claude Opus 5.5 (thinking) | 不可用 | 可用（注 2） | 可用 | 可用 |
| Claude Sonnet 4.6 (thinking) | 可用（注 3） | 可用（注 3） | 不可用 | 不可用 |
| Claude Opus 4.6 (thinking) | 可用（注 3） | 可用（注 3） | 不可用 | 不可用 |
| GPT-OSS-120b | 可用（注 3） | 可用（注 3） | 可用（注 3） | 不可用 |

- 注 1：仅限付费的 Google AI Pro 计划，或在符合条件的高端设备上试用。
- 注 2：Google AI Pro 仅限非试用订阅。
- 注 3：模型页标注「将于 2026 年 11 月 2 日移除」。核实日已经过了这个日期，页面上还列着，以官方为准。

这张表对个人免费用户最重要的一行是第一行：免费账号用不了 Gemini 4 Argon，能用的是 Gemini 3.8 Flash。README 说 Antigravity CLI 面向 Gemini 4 Argon 及更新的模型，但没说免费账号能用。装了 `agy` 不等于用上了 Argon。

另外还有一类模型不开放选择：生图工具用的 Nano Banana 2，agent 画 UI 草图、生成网页配图、画系统或架构图时在后台调用。

### 模式：管它改东西之前问不问你

执行模式决定 CLI 在修改文件或运行命令之前要不要停下来问你。切换方式有三个：提示框里按 `Shift + Tab` 循环切换，启动时加 `--mode` 或在 `settings.json` 里写 `agentMode`，以及在 `/config` 里选。

| 模式 | 行为 | 限制 |
| :--- | :--- | :--- |
| `default` | 默认模式。写文件、跑命令、用 web 工具之前都会问，除非你的 allow 规则命中 | — |
| `accept-edits` | 自动批准工作区内的文件编辑和新建；shell 命令仍然按 `toolPermission` 和细粒度规则判断 | — |
| `auto`（Preview） | 自动批准工作区文件编辑；终端命令默认在沙箱里跑；必须在沙箱外跑的命令会被自动评估，安全、可逆的不问，危险或不可逆的仍然停下来问 | 需要终端沙箱；`v1.3.5+`（macOS 和 Linux）、`v1.4.4+`（Windows）；商业和企业账号不可用 |
| `plan` | 先调研、列出步骤，然后才写代码 | — |

`Shift + Tab` 的循环顺序是 `default`、`accept-edits`、`auto`、`plan`，`auto` 只在可用时才出现在循环里。

两条优先级规则要记住：你的细粒度 `allow`、`ask`、`deny` 规则永远优先于模式；`toolPermission` 里的 `strict` 和 `always-proceed`（也就是 `--dangerously-skip-permissions`）优先于 `auto` 模式。

这一节要打个折扣看。模式专页（`/docs/cli/modes`）的资料在核实时抓取件损坏、无法读取，以上内容来自 CLI 参考页、权限页和沙箱页，四种模式的细节以官方模式页为准。

### 提示框的基本操作

提示框固定在终端屏幕底部。常用操作一张表：

| 想做什么 | 怎么做 | 备注 |
| :--- | :--- | :--- |
| 提交 | `Enter` | |
| 打断 | `Esc` | 官方叫它「全局逃生口」：取消当前 agent 回合，关掉覆盖面板，回到干净的提示框 |
| 换行但不提交 | `Shift + Enter` 或 `Ctrl + J` | 键位表里还有 `Alt + Enter` |
| 另一种换行 | 行尾打一个反斜杠，再回车 | CLI 会去掉反斜杠并插入换行 |
| 用 Apple Terminal | `Option + Enter` | Apple Terminal 默认不转发 `Shift + Enter`；要在终端设置的描述文件里勾选 **Use Option as Meta key** |
| 用编辑器写长提示 | 空提示框里按 `Ctrl + G` | 打开默认编辑器（`/config` 或环境变量 `$EDITOR` 指定），保存退出后内容回到提示框 |
| 引用文件或目录 | 输入 `@` | 触发路径建议，选中后 agent 拿到完整路径 |
| 给子代理发消息 | 提示以 `@` 加子代理名字开头 | 官方例子：`@research:API-Key-Header-Researcher Also check the tests.` |
| 贴截图或录屏 | 提示框里 `Ctrl + V`，或终端原生粘贴 | 图片：PNG、JPEG、GIF、WebP、BMP、TIFF、SVG；视频：MP4、MOV、WebM、AVI |
| 直接跑终端命令 | 提示以 `!` 开头 | |
| 清空提示框 | 连按两次 `Esc` | 没有在流式输出时才生效 |
| 查看所有命令 | 输入 `?` | |
| 工具调用刷屏 | `/config` 里把 verbosity 调到 **low** | 只显示回复，工具活动折叠成一份 token 用量摘要 |
| agent 干活时发消息 | 默认排队，当前回合结束后再发 | 想立刻打断，把 `queuedMessages` 设为 `"send-immediately"` |

### 常用斜杠命令

在提示框里输入 `/` 会弹出命令选择菜单。官方参考页列了四十多条，按用途挑常用的列在下面，括号里是别名。

**会话**

| 命令 | 作用 |
| :--- | :--- |
| `/exit`（`/quit`） | 关闭 TUI，回到原来的 shell |
| `/clear`（`/new`） | 清屏并重置当前会话的上下文 |
| `/resume`（`/switch`、`/conversation`） | 打开会话选择器，载入之前的线程 |
| `/rewind`（`/undo`） | 把对话历史回退到之前的某条消息 |
| `/fork`（`/branch`） | 把当前线程克隆成一个并行的新会话 |
| `/rename <name>` | 重命名当前会话 |
| `/btw <query>` | 在后台问一个旁支问题，不打断主对话 |
| `/copy [n\|btw]` | 复制上一条回复、倒数第 n 条回复，或最新的 `/btw` 答案 |

**模型、额度与配置**

| 命令 | 作用 |
| :--- | :--- |
| `/model`、`/effort [level]` | 选模型、设推理档位 |
| `/config`（`/settings`） | 全屏设置编辑器 |
| `/keybindings` | 快捷键编辑器 |
| `/usage`（`/quota`）、`/credits` | 额度与 credits |
| `/context` | 上下文占用可视化面板 |
| `/changelog` | 交互式版本说明查看器 |
| `/logout` | 断开账号，清掉钥匙串里的令牌 |

**权限与扩展**

| 命令 | 作用 |
| :--- | :--- |
| `/permissions` | 工具权限管理面板 |
| `/hooks` | 查看已加载的 hooks，也能在里面增删和开关 |
| `/skills` | 浏览已加载的本地和全局 Skills；`/skills reload` 从磁盘重新加载 |
| `/mcp` | MCP 服务器管理器 |
| `/plugin`（`/plugins`） | 插件管理器；也可以直接跟 `install`、`uninstall`、`enable`、`disable`、`list` |

**干活**

| 命令 | 作用 |
| :--- | :--- |
| `/plan [task]` | 探索代码库、澄清需求，产出一份可审查的实现计划 |
| `/grill-me [task]` | 动手前一次一个问题地采访你，每个问题带一个推荐答案 |
| `/goal <objective>` | 自主运行，直到目标被验证完成，中途不暂停 |
| `/boost <task>` | 按需启动多 agent 深度推理循环；需要付费计划 |
| `/agents` | Agent Manager：切换自定义 agent，监控后台子代理 |
| `/tasks` | 后台 shell 执行日志 |
| `/artifact` | 打开 Artifact Review 面板 |
| `/diff` | 交互式 diff 查看器：看改动、看每一轮、看提交 |
| `/codesearch <query>`（`/cs`、`/search`） | 跨工作区的代码搜索面板 |
| `/add-dir <path>` | 把一个目录加进当前工作区 |
| `/open <path>` | 用系统默认编辑器打开某个路径 |
| `/browser <task>` | 把网页浏览、UI 验证、浏览器内调试交给浏览器子代理 |
| `/schedule <when> <task>` | 一次性定时或周期性任务，到点用一条指令唤醒 agent |
| `/learn [instruction]` | 把会话里的纠正沉淀成规则或 skill，以提案形式让你审查 |
| `/teamwork-preview <task>`（`/teamwork`） | 协作式多 agent 团队，面向长周期项目；需要付费计划 |
| `/voice`（`/record`） | 用麦克风口述提示 |

**显示**

| 命令 | 作用 |
| :--- | :--- |
| `/statusline` | 状态栏定制 |
| `/title [on/off]` | 终端窗口标题更新的开关 |
| `/remote-control [on/off]` | 为当前终端会话开关 Remote Control |
| `/help`、`/feedback` | 帮助面板、反馈面板 |

### 快捷键

| 键 | 作用 | 备注 |
| :--- | :--- | :--- |
| `Esc` | 关闭面板、中止流式输出、清空空的提示框 | 全局有效 |
| `Ctrl + C` | 终止会话；agent 正在工作时会先要你确认 | 快速上手页把它写成「中断当前生成」，两处说法见文末存疑清单 |
| `Ctrl + D` | 退出 | 只在提示框为空时；提示框非空时是向前删除 |
| `Ctrl + L` | 清屏 | |
| `Ctrl + Z` | 把 CLI 挂到终端后台 | 设置页 |
| `Enter` | 提交 | |
| `Shift + Enter`、`Ctrl + J` | 换行 | |
| `Shift + Tab` | 循环切换执行模式 | |
| `Ctrl + V` | 粘贴图片等媒体，或剪贴板块 | |
| `Ctrl + O` | 展开或折叠工具执行的详情 | |
| `Ctrl + R` | 打开 Artifact Review | |
| `Ctrl + G` | 在默认编辑器里写提示 | |
| `Alt + J` | 跳到下一个正在等确认的子代理 | |
| `Ctrl + K` | 直接批准状态提示里那个待批准的子代理动作 | 不用离开主对话 |
| `Ctrl + A`、`Ctrl + E` | 光标到行首、行尾 | |
| `Ctrl + _`、`Ctrl + Shift + -` | 撤销编辑 | |
| `Ctrl + Shift + Z` | 重做 | |
| `F5` | 开始或停止语音听写 | |
| 方向键、`PgUp`、`PgDn` | 滚动、翻页；`Shift + 上下` 是半页 | |
| `Tab` | 确认高亮的斜杠命令补全 | |
| `y`、`n` | 批准、拒绝 | 确认提示出现时 |
| `A` | 在 Review 面板里一次批准所有生成的 artifact | |

键位可以改。文件是 `~/.gemini/antigravity-cli/keybindings.json`，在 CLI 里输入 `/keybindings` 打开编辑器，或者直接改 JSON。规则：一个动作可以绑多个键；把列表设成空 `[]` 就是禁用；文件写坏了，CLI 用其中合法的部分，坏掉的动作退回默认；只有 `cli.exit` 和 `cli.enter` 两个键位不能禁用。想全部恢复默认，删掉这个文件。

### `settings.json`：全部配置键

CLI 的配置文件是 `~/.gemini/antigravity-cli/settings.json`，纯 JSON。输入 `/config` 或 `/settings` 打开全屏设置面板，选中一项就立即写盘。想让编辑器有自动补全和校验，在文件顶部加一行 `"$schema": "https://antigravity.google/schemas/v1/settings.json"`。

官方给的示例文件：

```json
{
    "agentMode": "auto",
    "colorScheme": "tokyo night",
    "altScreenMode": "always",
    "toolPermission": "proceed-in-sandbox",
    "notifications": true,
    "enableTerminalSandbox": true
}
```

下面是参考页列出的全部键。没写的键一律用默认值。

| 键 | 类型 | 默认值 | 取值 | 什么时候动它 |
| :--- | :--- | :--- | :--- | :--- |
| `agentMode` | string | `""`（即 `default` 模式） | `""`、`"accept-edits"`、`"auto"`、`"plan"` | 想每次启动就固定在某个模式；`--mode` 可以按会话覆盖 |
| `colorScheme` | string | `"terminal"` | `"light"`、`"solarized light"`、`"colorblind-friendly light"`、`"dark"`、`"solarized dark"`、`"colorblind-friendly dark"`、`"tokyo night"`、`"terminal"` | `terminal` 是继承终端本来的颜色 |
| `altScreenMode` | string | `"default"` | `"default"`、`"always"`、`"never"` | `default` 是对话内联渲染、全屏视图才用备用屏幕；`always` 是整个界面都在备用屏幕；`never` 只能写在这个文件里 |
| `toolPermission` | string | `"request-review"` | `"request-review"`、`"proceed-in-sandbox"`、`"always-proceed"`、`"strict"` | 全局安全档位。deny 规则在任何一档都生效 |
| `artifactReviewPolicy` | string | `"asks-for-review"` | `"asks-for-review"`、`"agent-decides"`、`"always-proceed"` | agent 就实现计划这类 artifact 征求意见时等不等你；不影响文件编辑。`agent-decides` 目前等同于 `asks-for-review` |
| `notifications` | boolean | `false` | `true`、`false` | agent 要你批准、要你回答、或者回合结束时，响终端铃声并发桌面通知 |
| `showTips` | boolean | `true` | `true`、`false` | 生成回复时显示使用提示 |
| `showFeedbackSurvey` | boolean | `true` | `true`、`false` | 任务完成后定期弹质量问卷 |
| `editor` | string | `"auto"` | `"auto"`、`"vim"`、`"emacs"`，或任意编辑器命令 | `auto` 先用 `$EDITOR`，再退到 `vim`；Windows 上退到 `edit` 和 `notepad` |
| `editorMode` | string | `"default"` | `"default"`、`"vim"` | 提示框用 Vim 模式编辑。它管的是编辑方式，`editor` 管的是外部程序，两者不是一回事 |
| `vimInsertFirst` | boolean | `false` | `true`、`false` | 要先把 `editorMode` 设成 `"vim"`。启动就进 Insert 模式，单按 `Enter` 直接提交 |
| `allowNonWorkspaceAccess` | boolean | `false` | `true`、`false` | 允许 agent 读写工作区之外的文件，仍受 `toolPermission`、`agentMode` 和权限规则约束 |
| `enableTerminalSandbox` | boolean | `false` | `true`、`false` | 把 agent 发起的本地执行命令关进操作系统的隔离环 |
| `useG1Credits` | boolean | `false` | `true`、`false` | 计划额度用完后用 AI credits 继续；商业账号不可用 |
| `verbosity` | string | `"medium"` | `"high"`、`"medium"`、`"low"` | 工具调用刷屏时调 `low` |
| `runningLightSpeed` | string | `"medium"` | `"fast"`、`"medium"`、`"slow"`、`"off"` | 运行指示动画的速度 |
| `copyOnSelect` | boolean | `true` | `true`、`false` | 备用屏幕下松开鼠标选中就复制；设 `false` 后 artifact 视图改用终端自己的选区 |
| `hideActiveItems` | boolean | `false` | `true`、`false` | 隐藏提示框下方的活动子代理和后台任务列表，`/config` 里叫 Show Active Tasks |
| `pickerGrouping` | string | `"none"` | `"none"`、`"grouped"` | `/resume` 的会话列表按工作区分组 |
| `queuedMessages` | string | `"queue"` | `"queue"`、`"send-immediately"` | agent 工作时你发消息：排队，还是打断它立刻发 |
| `clearScrollbackOnResize` | boolean | `true` | `true`、`false` | 内联渲染下，重绘对话时（比如改了窗口大小）清掉终端的回滚缓冲 |
| `disableSlashCommands` | boolean | `false` | `true`、`false` | headless 模式下把 `/` 开头的内容原样发出去，不执行命令和 skill；等同启动参数 `--disable-slash-commands` |
| `historySize` | integer | `2000` | 整数 | 磁盘上保留多少条提示历史，退出时裁剪；`-1` 全留，`0` 清空 |
| `model` | string | `""` | 模型标签 | `/model` 选过的模型，CLI 自己写 |
| `modelProvider` | string | `""` | `"gemini"` | 用自己的 Gemini API key 直连，见上文 API key 模式 |
| `trustedWorkspaces` | string[] | `[]` | 目录列表 | 你点过信任的目录，CLI 自己追加 |
| `useTerminalCursor` | boolean | `false` | `true`、`false` | 用终端自己的光标形状，不用块光标 |
| `permissions` | object | 无 | `allow`、`ask`、`deny` 三组规则 | 细粒度权限，见「权限与沙箱」 |
| `statusLine` | object | 无 | `command`、`type`、`enabled`、`padding`、`stack_with_default` | 自定义状态栏脚本，见「状态栏与窗口标题」 |
| `title` | object | 无 | `command`、`type`、`enabled` | 自定义终端窗口标题脚本 |
| `sandboxProxy` | object | 无 | `http` 下的 `address` 和 `certFile`，可选 `username` 和 `password` | 沙箱里的命令走你自己的 HTTP 代理；`address` 和 `certFile`、`username` 和 `password` 必须成对给，缺一半整项被忽略 |
| `customModelsConfig` | object | 无 | `customModels` 下每一项一个 `modelName`，形如 `gemini-api://<base_url>/models/<model>`，可再给一个标签 | 给 `/model` 加模型。只在 `modelProvider` 为 `"gemini"` 且设了 `GEMINI_API_KEY` 时生效，账号登录时忽略 |
| `gcp` | object | 无 | `project`、`location`（`global`、`us`、`eu`） | 由「Use a Google Cloud project」这种登录方式保存，CLI 用它预填下次登录，不用手改 |

`/config` 里的 **Enable Telemetry** 没有对应的配置键，CLI 把这个选择存在你的账号上。

**这个文件是怎么被读写的**

设置页专门讲了这个机制，五条，每条都对应一种可能的意外：

| 机制 | 后果 |
| :--- | :--- |
| 只保存和默认值不同的键 | 通过 `/config`、`/model`、`/effort`、`/statusline`、`/title`、`/permissions` 改设置，或者在权限提示里选「总是允许 / 拒绝」，CLI 只写下有变化的键。改回默认值，这个键就从文件里消失。写盘是一次性替换，文件权限设成只有你本人可读（0600） |
| 启动时规范化 | CLI 启动时按自己的格式重写一遍文件，顺手去掉等于默认值的键。所以别指望手写的排版能保留 |
| 不认识的键会保留 | `$schema`，或者更新版本才有的设置，CLI 忽略它们，但保存时会留下 |
| 启动前先报错 | 键的类型不对、值不认识、或者整个文件不是合法 JSON，CLI 会先弹一个 Settings Error 界面，写明文件和问题。你选之前，它不动文件 |
| 命令行参数优先 | `--sandbox`、`--dangerously-skip-permissions` 这类启动参数会盖过文件里的值。设置面板里会标出这一项被谁盖住了。你能改磁盘上的值，但本次会话一直按命令行的来，重启才变 |

Settings Error 界面给三个选项，选之前想清楚：

- **Exit and fix manually**：退出，你自己改文件。
- **Continue with defaults this session**：本次会话先用默认值启动，不改文件。值不合法的那个键用默认值，其余照常；下次保存设置时，那个坏值会被丢掉。如果整个文件不是合法 JSON，全部用默认值，而且在你修好之前不会保存任何设置改动。
- **Overwrite the file with defaults**：确认之后，先把原文件另存一份为 `settings.json.corrupted.<timestamp>`，再把所有设置重置为默认，**包括文件里的权限规则**。

第三个选项是这一节最容易漏的坑：名字听起来只是修文件，实际连权限规则一起清零。

## 从 Gemini CLI 迁移

这一节是本篇的重点。官方迁移页把迁移拆成两半：一半是首次启动的自动引导，一半是你手动执行的迁移命令。先给总表，再逐项展开。

### 迁移总表：原来在哪，现在在哪，要不要动手

| 东西 | 原来（Gemini CLI） | 现在（Antigravity CLI） | 要不要动手 |
| :--- | :--- | :--- | :--- |
| 工作区规则 | 当前目录的 `GEMINI.md`、`AGENTS.md` | 同一路径 | 不用 |
| 全局规则 | `~/.gemini/GEMINI.md` | 同一路径 | 不用 |
| 全局 Skills | `~/.gemini/skills/` | `~/.gemini/antigravity-cli/skills/` | 路径变了；迁完用 `/skills` 核对 |
| 工作区 Skills | `.gemini/skills/` | `.agents/skills/` | **必须手工**改名或挪目录 |
| MCP 服务器 | `~/.gemini/settings.json` 里内联 | 全局：`~/.gemini/config/mcp_config.json`；工作区：`.agents/mcp_config.json` | 要：搬出来，改键名 |
| 远程 MCP 的地址键 | `url` 或 `httpUrl` | `serverUrl` | 要 |
| Extensions | Gemini CLI 扩展 | Antigravity 插件 | 跑一次 `agy plugin import gemini` |
| 扩展里的 commands | 旧式 commands | 转成 skills | 导入命令自动转 |
| 登录令牌 | Gemini CLI 的会话令牌 | 操作系统原生钥匙串 | 首次启动的引导清单里选 |
| 终端外观 | Gemini CLI 的主题等 | 映射到新的设置档 | 引导里自动对齐；个别不支持 |
| Hooks | 迁移页没给旧路径 | `.agents/hooks.json`（工作区）、`~/.gemini/config/hooks.json`（全局） | 写在 `settings.json` 里的不会被加载，要挪 |
| 自定义 agent 定义 | 迁移页没给旧路径 | `.agents/agents/<name>.md`、`~/.gemini/config/agents/` | 扩展里带的由导入命令处理；其余手工 |

读这张表抓两个重点。第一，**要动手的只有三样半**：工作区 Skills、MCP 配置、Extensions，加上路径变了的全局 Skills。规则文件一个字都不用改。第二，迁移页没有覆盖 Hooks 和独立子代理定义的路径对照，这两项按「手工重写」做预期。

### 首次启动的自动引导

官方迁移页的说法：在一个含有旧配置的环境里第一次执行 `agy`，CLI 会自动检测你已有的配置档，然后用一张交互式清单让你选要迁移哪些东西。清单三项：

| 引导项 | 官方说明 | 解读 |
| :--- | :--- | :--- |
| 自动转换（Auto-conversion） | 选择要转换的 extensions 和全局配置 | 这一项管扩展和全局层面的东西 |
| 钥匙串存储（Keyring storage） | 把你当前的活动会话令牌安全地迁进操作系统的原生钥匙串 | Antigravity CLI 的登录态存在钥匙串里 |
| 设置对齐（Settings alignment） | 默认的视觉参数和渲染缓冲区自动映射到你新的设置档 | 不用你选，自动做 |

紧接着的 Note 是「部分对等」：Antigravity CLI 保留了对工作区 skills、规则和 MCP 服务器的支持，但 Gemini CLI 里某些自定义的终端主题或实验性视觉覆盖层可能不被支持。

清单里没写清楚的两件事，我先标出来，以官方为准：

- 全局 Skills（`~/.gemini/skills/`）是否包含在「全局配置」的自动转换里，资料没有明说。所以总表里那一行写的是「迁完核对」，不是「不用管」。
- 令牌迁进钥匙串之后，Gemini CLI 那边的登录还在不在，资料也没有说。还在用 Gemini CLI 的组织用户，勾这一项之前先想清楚。这一条是我的判断，不是官方说法。

### 规则文件：不用改

迁移页这一节的标题就是结论：两个 CLI 平台使用完全相同的工作区上下文规则，你现有的规则文档不需要做任何修改。

- **工作区上下文**：agent 继续解析并执行当前目录里 `GEMINI.md` 和 `AGENTS.md` 定义的规则约束。
- **全局上下文**：agent 自动读取并执行 `~/.gemini/GEMINI.md` 里的全局约束。

Antigravity 的规则页列得更全。除了上面两处，CLI 还认这些位置：

| 范围 | 位置 |
| :--- | :--- |
| 工作区和任意子目录 | 该目录下的 `AGENTS.md`、`GEMINI.md`；`.agents/AGENTS.md`、`.agents/GEMINI.md`；`.agents/rules/*.md`（以及旧写法 `.agent/rules/*.md`） |
| 全局 | `~/.gemini/AGENTS.md`、`~/.gemini/GEMINI.md`、`~/.gemini/config/AGENTS.md`、`~/.gemini/config/GEMINI.md`、`~/.gemini/config/rules/*.md`、`~/.gemini/antigravity-cli/rules/*.md` |
| 插件 | `~/.gemini/antigravity-cli/plugins/<plugin_name>/rules/` |

加载方式：agent 每次读或改一个文件，就从这个文件所在的目录往上走到工作区根，每一层都加载规则。规则是累加的，不是替换；指令冲突时，更具体的目录规则优先。

所以你在 Gemini CLI 时代写的 `AGENTS.md` 直接就能用。比如这样一份放在仓库根目录的规则，两个 CLI 都认：

```markdown
# AGENTS.md

## 目录约定

- 后端代码在 `server/`，前端代码在 `web/`，不要互相引用。
- 新增接口必须同时补 `server/test/` 下的用例。

## 验证命令

- 改完后端：`cd server && npm test`
- 改完前端：`cd web && npm run lint`

## 不要碰

- `server/legacy/` 已废弃，只读，不要重构。
```

这份文件的内容是我举的例子。官方最佳实践页对规则文件的建议是写四类东西：目录规范、代码风格范式、测试命令的参数、废弃警告。agent 启动时自动解析，提改动之前会参照。

### Skills：两种路径，一种必须手搬

迁移页给的对照表：

| 配置 | Gemini CLI | Antigravity CLI |
| :--- | :--- | :--- |
| 全局共享路径 | `~/.gemini/skills/` | `~/.gemini/antigravity-cli/skills/` |
| 工作区项目路径 | `.gemini/skills/` | `.agents/skills/` |

**工作区那一种必须手工挪**。这是迁移页里唯一一处标了「Action required」的地方：如果项目里有定义在 `.gemini/skills/` 的自定义工作区 skills，你必须手工把这个目录改名或挪到 `.agents/skills/`，Antigravity 的 agent 才会把它们认作可用的斜杠命令。

在项目根目录执行：

```bash
mkdir -p .agents
mv .gemini/skills .agents/skills
```

然后回到 `agy`，输入 `/skills`，确认你的 skill 出现在列表里。刚挪完没出现，用 `/skills reload` 让它从磁盘重新加载。

全局那一种，路径同样变了，但迁移页没有说要不要手工挪。引导清单跑完之后用 `/skills` 看一眼，全局的 skill 没在列表里，就自己拷过去：

```bash
mkdir -p ~/.gemini/antigravity-cli/skills
cp -r ~/.gemini/skills/. ~/.gemini/antigravity-cli/skills/
```

这里用拷贝而不是移动，是为了两边都留着：万一你还要回去用 Gemini CLI，原来的目录还在。

Skill 本身的格式不用改。功能页的定义是，一个 skill 就是一个带说明的目录，里面有一个 `SKILL.md` 文件，agent 在做特定任务时会照着做。

### MCP：换文件，换键名

Antigravity CLI 把 MCP 服务器从主配置里拆了出来，放进独立的、轻量的 JSON 文件，不再嵌在偏好设置里。路径对照：

| | Gemini CLI | Antigravity CLI |
| :--- | :--- | :--- |
| 旧位置 | `~/.gemini/settings.json` 里内联 | — |
| 全局服务器 | — | `~/.gemini/config/mcp_config.json`，对所有项目生效 |
| 工作区服务器 | — | `.agents/mcp_config.json`，只对这个工作区生效 |

**键名要改**。手工迁移远程的 WebSocket 或 SSE 服务器定义时，把地址键换成新的标准：

| 旧键 | 新键 |
| :--- | :--- |
| `url` | `serverUrl` |
| `httpUrl` | `serverUrl` |

迁移页给的迁移后示例，原样照抄：

```json
{
    "mcpServers": {
        "remote-indexer": {
            "serverUrl": "https://mcp.internal.enterprise.com/sse",
            "env": {
                "AUTH_TOKEN": "secure_alpha_token"
            }
        }
    }
}
```

**只改键名不一定能连上**。这是两页官方资料打架的地方。迁移页说，把 `url` 或 `httpUrl` 改成 `serverUrl` 就行，示例地址还以 `/sse` 结尾；而 MCP 页明写：远程 MCP 服务器必须使用 Streamable HTTP 传输，旧的 HTTP+SSE 传输和 `httpUrl` 字段都不支持。两相矛盾，以官方为准。我的建议是照 MCP 页理解：键名照改，但服务器那一端得会说 Streamable HTTP；只支持 SSE 的老服务器，改了键名也连不上。

`mcp_config.json` 的结构：根对象是一个 `mcpServers` 映射，每个键是一个服务器名。每个服务器必须给一个传输属性（本地 `stdio` 用 `command`，远程用 `serverUrl`），其余可选：

| 属性 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `command` | string | 本地必填 | 启动本地 `stdio` MCP 进程的可执行文件路径或命令名 |
| `serverUrl` | string | 远程必填 | 远程服务器的端点，必须支持 Streamable HTTP 传输；写 `url` 也可以 |
| `args` | string[] | `[]` | 传给 `command` 的命令行参数，仅 `stdio` |
| `env` | object | `{}` | 注入本地 `stdio` 进程的环境变量 |
| `cwd` | string | 无 | 启动本地 `stdio` 进程时的工作目录 |
| `headers` | object | `{}` | 远程连接附带的 HTTP 请求头，比如 `Authorization` |
| `authProviderType` | string | 无 | 内置认证提供方；设为 `"google_credentials"` 附上 Google ADC |
| `oauth` | object | 无 | 手工填 OAuth 2.0 客户端凭据（`clientId`，可选 `clientSecret`），给不支持动态客户端注册的远程服务器用 |
| `disabled` | boolean | `false` | `true` 时暂停连接，但配置留在文件里 |
| `enabledTools` | string[] | 无 | 暴露给 agent 的工具白名单；设了之后，服务器上其余工具都隐藏 |
| `disabledTools` | string[] | `[]` | 不暴露给 agent 的工具黑名单 |
| `timeoutSeconds` | integer | 连接 `300`，每次工具调用 `180` | 连接并列出工具、以及每次工具调用的超时秒数；负数（如 `-1`）把两个超时都关掉 |

一个本地 `stdio` 服务器加一个远程服务器写在一起的例子，来自 MCP 页：

```json
{
  "mcpServers": {
    "sqlite-explorer": {
      "command": "node",
      "args": ["/usr/local/bin/sqlite-mcp-server.js"],
      "env": {
        "SQLITE_DB_PATH": "/var/data/app.db"
      }
    },
    "my-remote-server": {
      "serverUrl": "https://api.example.com/mcp/",
      "headers": {
        "Authorization": "Bearer YOUR_API_TOKEN"
      }
    }
  }
}
```

三个和迁移直接相关的细节：

- 默认超时：连接并列出工具最多等 5 分钟，每次工具调用最多 3 分钟。慢的工具把 `timeoutSeconds` 调大。
- 全局和工作区两个文件里**别用同一个服务器名**。设置页的说法是，同名时，已经在运行的那个服务器保留这个名字。
- 已启用的插件也可以带 MCP 服务器进来。

迁完在 `agy` 里输入 `/mcp`，打开 MCP Manager：能看到每个服务器处于活动、断开还是加载中的状态环，可以手工重新加载配置，或者看实时连接日志。

### Extensions 变插件：跑一条命令

过渡公告把这件事讲得很轻：Extensions 保留了，现在叫 Antigravity plugins。迁移页给了理由和做法：Gemini CLI 发布之后，整个行业已经统一用了「plugins」这个词；你可以用一条命令，把旧的 Gemini 扩展手工转换成原生的 Antigravity 插件：

```bash
agy plugin import gemini
```

这条命令做三件事：搜索你本地的旧目录，解析扩展的清单文件，把文件转换成原生的布局块。官方给的预期输出：

```text
[ok]   conductor-tools
       - skills     : skipped (none detected)
       - agents     : skipped (none detected)
       ✔ commands   : 4 legacy commands converted to skills
       - mcpServers : skipped (none detected)
[ok]   google-workspace
       ✔ skills     : 5 skills processed
       - agents     : skipped (none detected)
       ✔ commands   : 2 legacy commands converted to skills
       ✔ mcpServers : 1 server definition migrated to mcp_config.json
```

怎么读这段输出：

| 输出里的东西 | 含义 |
| :--- | :--- |
| `[ok]` 开头的行 | 一个扩展处理完了，后面是扩展名 |
| `skills`、`agents`、`commands`、`mcpServers` 四行 | 一个扩展里可能带的四类资产 |
| `-` 开头，`skipped (none detected)` | 这一类没有检测到，跳过。不是出错 |
| `✔` 开头 | 这一类处理了。注意去向：旧的 commands 被转成了 skills；MCP 定义被迁进了 `mcp_config.json` |

所以跑完这条命令之后，有两件事是它替你做了的：扩展里的 commands 变成了 skills，扩展里的 MCP 服务器进了 `mcp_config.json`。这也解释了总表里为什么把「扩展里的 commands」单列一行。

转换出来的插件用 `agy plugin list` 查看。导入的插件具体落在哪个目录，迁移页没有写；插件页的说法是，CLI 安装的插件资源放在 `~/.gemini/antigravity-cli/plugins/<plugin_name>/`。以 `agy plugin list` 的输出为准。

**插件是什么**

功能页的定义：插件是带命名空间的包，可以把 skills、agents、规则、MCP 服务器和 hooks 打包成一个可部署单元。一个插件就是一个目录，根上必须有一个清单文件 `plugin.json`。

| 操作 | 怎么做 |
| :--- | :--- |
| 打开管理器 | `/plugin`（别名 `/plugins`），按 `Tab` 在 **Installed** 和 **Discover** 两个页签之间切换 |
| 装官方市场的插件 | `agy plugin install <plugin-name>@antigravity-plugins-official` |
| 按名字装 | `agy plugin install <plugin-name>` |
| 从代码仓库装 | `agy plugin install https://github.com/<owner>/<repo>` |
| 装本地目录 | `agy plugin install /path/to/local/plugin` |
| 列出已装的 | `agy plugin list`；加 `--json` 输出完整的 JSON |
| 停用、启用、卸载 | `agy plugin disable <plugin_name>`、`agy plugin enable <plugin_name>`、`agy plugin uninstall <plugin_name>` |
| 手工放置 | 工作区：`.agents/plugins/`，只在这个项目里生效；全局：`~/.gemini/config/plugins/`，本机所有工作区生效 |

在 Antigravity App 里装的插件，也会出现在 CLI 里。

### Hooks 和子代理定义：迁移页的空白

公告说 Hooks 和 Subagents 都保住了，但迁移页只给了规则、Skills 路径、MCP 配置这三块的对照，外加一条扩展导入命令。这意味着两件事：

- 扩展里打包的 hooks 和 agents，走 `agy plugin import gemini`，看输出的 `agents` 行就知道处理了没有。
- 独立的 hooks 文件和子代理定义，迁移页没给 Gemini CLI 那边的旧路径。Antigravity 这边的落点见下表。这一步按「手工重写」做预期，以官方迁移页的后续更新为准。

| 东西 | Antigravity CLI 认的位置 |
| :--- | :--- |
| Hooks，工作区 | `.agents/hooks.json`，放在项目根 |
| Hooks，全局 | `~/.gemini/config/hooks.json` |
| Hooks，插件 | 打包在已安装插件的 `hooks.json` 里 |
| 自定义 agent，工作区 | `.agents/agents/<name>.md`，或 `.agents/agents/<name>/agent.md` |
| 自定义 agent，全局 | `~/.gemini/config/agents/` |

一条硬规则：写在 `~/.gemini/antigravity-cli/settings.json` 里的 hooks 不会被加载。设置页的说法更具体：hooks 不该放进 `settings.json`，CLI 会在那里保留一个 hooks 键，但从不加载它。从 Gemini CLI 搬过来时，如果原来的 hooks 是写在设置文件里的，要挪到 `hooks.json`。

### 建议的迁移顺序

把上面的内容串成一次能照着做的操作：

```bash
# 1. 安装并验证
curl -fsSL https://antigravity.google/cli/install.sh | bash
agy --version

# 2. 在旧项目里第一次启动。选配色、渲染模式，确认工作区信任；
#    检测到旧配置时会出现迁移清单，按「首次启动的自动引导」那节勾选；
#    然后 /exit 退出
cd path/to/your/project
agy

# 3. 回到 shell，导入扩展
agy plugin import gemini

# 4. 挪工作区 Skills
mkdir -p .agents
mv .gemini/skills .agents/skills

# 5. 搬全局 MCP：把 ~/.gemini/settings.json 里的 mcpServers 挪进独立文件，
#    远程服务器的 url / httpUrl 改成 serverUrl
mkdir -p ~/.gemini/config

# 6. 重新启动，按下一节的清单逐项核对
agy
```

Windows 用户把第 4、5 步的建目录、挪目录换成资源管理器里操作，效果一样。

## 迁移后验证清单

迁完不要凭感觉。下面每一项都有明确的检查动作和通过标准，用的都是资料里出现过的命令和现象。

| 勾 | 检查什么 | 怎么查 | 通过的样子 |
| :--- | :--- | :--- | :--- |
| 1 | 装好了，`PATH` 通了 | `agy --version` | 打印版本号，不是 `command not found` |
| 2 | 登录方式对 | 看 `agy` 界面头部 | 账号登录显示你的邮箱；API key 模式显示 **Gemini API key** |
| 3 | 登录态进了钥匙串 | 退出后重新运行 `agy` | 不开浏览器，直接进入界面 |
| 4 | 规则文件没被动过 | 工作区看 `GEMINI.md`、`AGENTS.md`；全局看 `~/.gemini/GEMINI.md` | 文件都在原位置，内容不变 |
| 5 | 工作区 Skills 被认出来了 | `/skills` | 你的 skill 在列表里，能当斜杠命令用；不在就 `/skills reload` |
| 6 | 扩展转成了插件 | `agy plugin list`，或 `/plugin` 的 **Installed** 页签 | 导入输出里标 `[ok]` 的扩展都在 |
| 7 | MCP 服务器连上了 | `/mcp` | 状态环是活动；不是就看连接日志，手工重新加载 |
| 8 | Hooks 加载了 | `/hooks` | 列表里有你的 hooks；空的就查文件是不是在 `hooks.json` 里 |
| 9 | 模型和档位 | `/model`、`/effort` | 是你要的那个 |
| 10 | 额度看得见 | `/usage`；看状态栏右侧 | 有额度数据；credits 余量类似 `AI Credits: 42` |
| 11 | headless 能跑 | 下面这条命令 | 输出 `SUCCESS` |
| 12 | 旧 CLI 没受影响（组织用户） | 照常启动 `gemini` | 还能登录、还能用 |

第 11 项的命令：

```bash
agy -p "In one sentence, what is a git rebase?" --output-format json | jq -r '.status'
```

headless 模式用的是缓存的凭据，所以第 11 项必须在第 3 项通过之后再做。

## 进阶能力指路

每一项说清是什么、什么时候用。细节链接到官方页面，本文不展开。

### headless 模式：把 agent 接进脚本和 CI

headless 模式（也叫 print 模式）把一条提示发给 agent，流式返回或者打印结果，然后退出。响应走标准输出，诊断信息（错误、认证提示、进度、权限通知）走标准错误，所以你捕获到的输出是干净的。

| 你要做的 | 怎么做 |
| :--- | :--- |
| 跑一次单条提示 | `agy -p "..."`，`-p` 的别名是 `--print` 和 `--prompt` |
| 指定输出格式 | `--output-format`：`text`（默认，纯文本）、`json`（结束时输出一个 JSON 对象）、`stream-json`（逐行的 NDJSON 事件） |
| 续接上一次会话 | `agy -p "..." --continue`（别名 `-c`），接最近一次会话 |
| 续接指定会话 | `agy -p "..." --conversation <conversation_id>`，ID 取自上一次输出的 `conversation_id` |
| 一个进程里跑多轮 | `--input-format stream-json`，从标准输入逐条喂提示。官方说这比反复 `--continue` 快得多，因为进程只启动一次 |
| 要结构化结果 | `--json-schema`，接受 schema 字符串、`.json` 文件路径，或者基础类型名（`string`、`number`、`integer`、`boolean`） |
| 钉死模型和档位 | `--model <slug>`、`--effort <level>`、`--agent <agent-name>` |
| 限时 | `--print-timeout 15m` |

四条能直接跑的例子：

```bash
# 只取回答，用 jq 读 response 字段
agy -p "Name three popular version control systems, comma-separated." --output-format json | jq -r '.response'

# 流式输出里把文本片段拼起来（-j 让 jq 不插换行）
agy -p "Explain what a merge conflict is in two sentences." --output-format stream-json \
  | jq -j 'select(.event=="step_update") | .step_update.text_delta // empty'

# 从结束事件里读 token 用量
agy -p "In one sentence, what is a git rebase?" --output-format stream-json \
  | jq 'select(.event=="result") | .result.usage'

# 一个进程、两条提示：第二轮能答出第一轮的内容
printf '%s\n' \
  '{"event":"user","message":{"content":"Reply with exactly the word: apple. Nothing else."}}' \
  '{"event":"user","message":{"content":"What word did I ask you to reply with in my previous message? Answer with just that word."}}' \
  | agy --input-format stream-json --output-format stream-json
```

`json` 格式输出的字段：

| 字段 | 类型 | 说明 |
| :--- | :--- | :--- |
| `conversation_id` | string | 会话 ID，之后可以续接 |
| `status` | string | 终止状态 |
| `response` | string | agent 的自由文本回答 |
| `error` | string | 错误信息，只在失败时出现 |
| `duration_seconds` | number | 耗时 |
| `num_turns` | number | 会话里的用户轮数 |
| `structured_output` | object | 按 schema 解析后的对象，只在用了 `--json-schema` 时出现 |
| `json_schema` | object | 实际生效的 schema |
| `usage` | object | token 计数：`input_tokens`、`output_tokens`、`thinking_tokens`、`cache_read_tokens`、`total_tokens` |

`status` 的取值：`SUCCESS`、`ERROR`、`CANCELED`、`INTERRUPTED`、`INVALID`、`WAITING`、`RUNNING`。

`stream-json` 的事件流结构固定：一个 `init` 事件开头，若干 `step_update` 事件，一个 `result` 事件结尾。`result` 的形状和 `json` 格式一样。`step_update` 里的 `step_type` 常见取值有 `user_input`、`agent_response`、`tool`、`checkpoint`，`state` 是 `ACTIVE` 或 `DONE`。

**权限在 headless 下怎么走**

headless 没有交互提示，所以需要确认的工具按策略处理。规则是「软拒绝」：拿不到批准的工具被跳过，运行继续，退出码是 `0`，标准错误里打一条通知，写明是哪个工具、怎么放行。

- 工作区内的文件读写自动放行。
- shell 命令这类默认是 **Ask**，在 headless 下就会被软拒绝，除非你事先授权。
- 事先授权的办法：在 `~/.gemini/antigravity-cli/settings.json` 的 `permissions.allow` 里加规则。
- 一次性全放行：`--dangerously-skip-permissions`。官方警告它批准所有工具调用，包括写文件和执行命令；除非完全信任提示和环境，优先用范围明确的 `permissions.allow` 规则。

```json
{
  "permissions": {
    "allow": [
      "command(git)",
      "command(regex:npm run (build|lint|test))",
      "write_file(src/)"
    ]
  }
}
```

**退出码和错误**

成功的运行退出码是 `0`；没能产出回答的运行以非零退出，原因写到标准错误。`json` 和 `stream-json` 模式下，失败同时体现在 `status` 和 `error` 字段。

一个和交互模式相反的行为要记住：交互界面里 `--model` 写错了会静默回退，headless 不会。它以非零退出并返回 `ERROR`。官方的理由是让钉死模型的管道大声失败，而不是悄悄跑在了错误的模型上。

官方给的 CI 脚本，出错就让任务失败并保存回答：

```bash
#!/usr/bin/env bash
set -euo pipefail

result=$(agy -p "Name three popular version control systems, comma-separated." \
  --output-format json \
  --print-timeout 10m)

status=$(echo "$result" | jq -r '.status')
if [[ "$status" != "SUCCESS" ]]; then
  echo "Agent run failed: $(echo "$result" | jq -r '.error')" >&2
  exit 1
fi

echo "$result" | jq -r '.response' > result.txt
```

**启动参数全表**

| 参数 | 默认值 | 说明 |
| :--- | :--- | :--- |
| `--mode` | `""` | 本次会话的执行模式：`accept-edits`、`auto`（Preview）、`plan` |
| `--model` | 无 | 本次会话的模型，slug 见 `agy models` |
| `--effort` | 无 | 本次会话的推理档位 |
| `--agent` | 无 | 本次会话的 agent，见 `agy agents` |
| `--add-dir` | `[]` | 往工作区加目录，可重复 |
| `-c`、`--continue` | `false` | 续接最近一次会话 |
| `--conversation` | 无 | 按会话 ID 续接 |
| `-i`、`--prompt-interactive` | 无 | 以一条初始提示交互式启动，并留在会话里 |
| `-p`、`--print`、`--prompt` | 无 | 非交互地跑一条提示并打印回答 |
| `--output-format` | `text` | 输出格式：`text`、`json`、`stream-json` |
| `--input-format` | `text` | 输入格式：`text`、`stream-json` |
| `--json-schema` | 无 | schema 字符串或 schema 文件路径，强制结构化输出 |
| `--print-timeout` | `0s` | print 模式的时间上限；`0` 表示等到回合结束 |
| `--disable-slash-commands` | `false` | print 模式下关闭斜杠命令和 skill 展开 |
| `--sandbox` | `false` | 开启终端沙箱；`v1.4.4+` 在沙箱不可用的机器上不生效 |
| `--dangerously-skip-permissions` | `false` | 不提示，自动批准所有工具权限请求 |
| `--remote-control` | `false` | 启动时为会话建立 Remote Control 连接 |
| `--project` | 无 | 本次会话的项目 ID 或项目名 |
| `--new-project` | `false` | 为本次会话新建项目 |
| `--log-file` | 无 | 覆盖 CLI 日志文件路径 |

会话默认跑在 `default-cli-project` 里，用 `--project=<project_id>` 或 `--new-project` 指定或新建。用 `/resume` 或 `--conversation` 恢复会话时，CLI 用那个会话所属的项目。

**流式输入的五个常见错误**（官方表）

| 错误 | 为什么失败 | 怎么改 |
| :--- | :--- | :--- |
| 和 `--output-format json` 或 `text` 搭配 | 这两种格式只在进程退出时输出一个信封，除了最后一轮全丢 | 永远配 `--output-format stream-json` |
| 用 `-p` 传提示 | 流式模式只听标准输入，命令行里传的提示会被丢掉 | 把提示作为 `user` 消息写进标准输入 |
| 往流里发 `/model`、`/usage` | CLI 自己处理这些命令，不在事件流里，会打断 JSON 流 | 单独跑一条 `agy -p /model` |
| 把 `num_turns` 当成单轮计数 | 轮数、耗时、用量这些计数器统计的是整个会话的累计值 | 当前轮的文本取 `response` 字段 |
| 等进程退出再读标准输出 | 会话在标准输入关闭前一直开着，等退出信号就会卡死 | 逐行读事件，读完主动关标准输入 |

另外两条约束：`--input-format stream-json` 必须搭配 `--output-format stream-json`；输入的 `content` 只支持 `text` 一种块类型，出现别的类型会话直接报错结束。官方的理由是保证 agent 不会回答你没明确发出的提示。不合法的输入怎么处理，官方表：

| 输入 | 结果 | 退出码 |
| :--- | :--- | :--- |
| 不认识的 `event` 名 | 跳过，往标准错误写一条警告，会话继续 | 不退出 |
| `control_request` 或 `control_response` 事件 | `ERROR` 结果，会话结束 | `2` |
| CLI 自己能回答的斜杠命令，比如 `/model` | `ERROR` 结果，会话结束 | `2` |
| 消息缺 `event` 字段 | `ERROR` 结果，会话结束 | `1` |
| 非法的 JSON 行 | `ERROR` 结果，会话结束 | `1` |
| `text` 以外的内容块类型 | `ERROR` 结果，会话结束 | `1` |

**使用边界**

FAQ 对 headless 的用途划了线：`agy -p` 是给直接的脚本和 CI 工作流用的。把 `agy` 包进第三方编码 agent 或应用里，或者自动化切换账号，在消费者计划下不受支持。

### 权限与沙箱

权限是一套表达式为 `action(target)` 的资源，配上三张名单，都写在 `~/.gemini/antigravity-cli/settings.json` 的 `permissions` 对象里。`deny` 立即拦下，`ask` 停下来等你批准，`allow` 不问直接放行。冲突时按 **Deny > Ask > Allow** 严格排序：`command(*)` 放进 `ask`、`command(git)` 放进 `allow`，结果是每条命令都问。

| 规则 | 含义 |
| :--- | :--- |
| `command(git)` | 允许 git 命令 |
| `command(regex:npm run (build\|lint\|test))` | 按正则放行安全的 npm 脚本 |
| `command(npm test)` | 只放行这一条 |
| `write_file(src/)` | 允许改相对路径 `src/` 下的文件 |
| `command(rm -rf)`（放进 `deny`） | 拦下破坏性删除 |
| `command(*)` | 该类动作的全部目标 |

两条隐含规则：允许写就自动允许读；拒绝读就同时拒绝写。没有显式规则时走安全默认：工作区内的读写自动放行，网页访问（`read_url`、`execute_url`）默认要问，其余未配置的动作默认要问。

权限提示弹出来时，确认 **Allow** 之前可以直接改提示卡片里的目标串，把授权范围扩大（比如把单个文件改成它所在的目录）。CLI 会校验你改过的目标确实覆盖这次操作，然后在剩余的回合里沿用扩大后的授权，省掉重复的提问。

在 Windows 的 PowerShell 或命令提示符里，没法干净拆成多个词的命令默认要求精确匹配；要放行某个命令及其子命令，用 `regex:` 前缀，例如 `command(regex:git .*)`。

**沙箱**

终端沙箱把 agent 发起的命令关进操作系统层面的隔离边界。好处是不用管虚拟机或 Docker 镜像，也没有启动延迟：

| 操作系统 | 技术 |
| :--- | :--- |
| Linux | 内核命名空间，隔离文件系统，隐藏宿主进程，切断网络 |
| macOS | `sandbox-exec`，Seatbelt 配置文件限制文件系统访问和 socket 连接 |
| Windows | 进程安全环境里的 AppContainer，限制文件系统和网络；要求 Windows 11 24H2 及以上，并装了 2026 年 8 月或更新的更新 |

沙箱里的命令：可以写工作区、临时目录和常见的构建缓存；可以读系统目录（macOS 和 Linux 上的 `/usr`、`/etc`），保证工具还能用；`~/.ssh`、`.env` 这类敏感文件被挡住；默认没有网络访问，你在 `read_url` 下批准过的域名会进沙箱的出站白名单。在 macOS 和 Linux 上，没有显式挂载的东西在沙箱里不可见。

CLI 里沙箱默认是关的。三种打开方式：`settings.json` 里把 `enableTerminalSandbox` 设为 `true`；启动加 `--sandbox`；或者用 `auto` 模式，它会自动打开沙箱。

```json
{
  "toolPermission": "proceed-in-sandbox",
  "enableTerminalSandbox": true
}
```

从 `v1.4.4` 起，沙箱在你的机器上不可用时（比如 Windows 10、较早的 Windows 11 版本，或者禁用了非特权用户命名空间的 Linux 主机和部分容器），`enableTerminalSandbox` 和 `--sandbox` 不生效，`proceed-in-sandbox` 的行为退化成 `request-review`。

工作区之外的文件：agent 读写之前会先问。想当成工作区文件对待，打开 `allowNonWorkspaceAccess`。沙箱里的命令要走自己的 HTTP 代理，配 `sandboxProxy`。

细节见官方的[权限页](https://antigravity.google/docs/permissions)和[沙箱页](https://antigravity.google/docs/sandbox?tab=cli)。

### Hooks

Hooks 让你在 agent 执行周期的关键节点跑自己的本地 shell 脚本：工具调用之前、模型响应之后、循环停止的时候。典型用途是预检，以及写完文件后自动跑格式化工具。配置是 JSON 文件，可以全局，也可以按工作区。

什么时候用：你想强制执行某种机械检查，而且不依赖模型「记得去做」。规则文件是给模型看的建议，hooks 是必然执行的脚本。

一个最小的 `hooks.json`：

```json
{
  "my-linter-hook": {
    "PostToolUse": [
      {
        "matcher": "run_command",
        "hooks": [
          { "type": "command", "command": "./scripts/lint.sh", "timeout": 10 }
        ]
      }
    ]
  },
  "session-init": {
    "SessionStart": [
      { "type": "command", "command": "./scripts/init-env.sh" }
    ]
  }
}
```

六个事件：`SessionStart`（会话开始、第一次调用模型之前）、`PreToolUse`、`PostToolUse`、`PreInvocation`（调用模型之前）、`PostInvocation`（每次模型调用结束后立即）、`Stop`（执行终止）。只有 `PreToolUse` 和 `PostToolUse` 用得上 `matcher`，值是工具名的正则；其余四个事件忽略 matcher。每个 hook 可以带 `enabled` 字段，设为 `false` 就停用而不必删掉。

在 CLI 里输入 `/hooks` 查看所有已加载的 hooks。细节见官方 [Hooks 页](https://antigravity.google/docs/hooks)。

### Subagents

主 agent 可以把活派给子代理：调研、构建、跑测试。每个子代理从干净的上下文出发，在自己的会话里跑，和主对话并行。官方对 CLI 的描述是多线程异步执行架构：耗时的构建、大范围搜索、多文件编辑交给并行的子代理或后台任务，你不用等。

什么时候用：任务能拆成互不依赖的几块，或者你希望在主线继续写代码的同时，后台去验证。给一句话就能答的问题，派子代理反而慢。

- 看和管：`/agents` 打开 Agent Manager 面板，监控子代理、批准它们的请求、切换自定义 agent。
- 快捷键：`Alt + J` 跳到下一个等确认的子代理，`Ctrl + K` 直接批准。
- 直接发消息：提示以 `@` 加子代理名字开头，不用经过父 agent。
- 后台 shell：`/tasks` 看后台执行日志。

自定义 agent 是带 YAML frontmatter 的 Markdown 文件，放在 `.agents/agents/<name>.md`（或 `.agents/agents/<name>/agent.md`），全局放 `~/.gemini/config/agents/`。frontmatter 里写 `subagent: true`，主 agent 就能用 `invoke_subagent` 调它；你也可以在 `/agents` 面板里把它直接选为主 agent。细节见官方 [Subagents 页](https://antigravity.google/docs/subagents)。

### 插件与 Marketplace

插件是把 skills、agents、规则、MCP 服务器、hooks 打成一个包的办法，适合把一套团队配置整体分发。什么时候用：同一套配置要在多个项目或多台机器上复用。管理器里的 **Discover** 页签用来找市场里的插件。迁移相关的内容见上文「Extensions 变插件」。细节见官方[插件页](https://antigravity.google/docs/plugins?tab=cli)。

### MCP

MCP 把 agent 接到本地开发工具、数据库和远程 API。配置文件、字段表、迁移注意事项都在上文「MCP：换文件，换键名」。什么时候用：要让 agent 用到它自带的工具之外的能力，比如查数据库、调内部系统的接口。细节见官方 [MCP 页](https://antigravity.google/docs/mcp)。

### 规则

规则是每次会话都生效的持久指令：编码规范、架构约束。`AGENTS.md` 和 `GEMINI.md` 不用 frontmatter，整篇按纯 Markdown 处理，在它的目录范围内始终生效。想按条件触发，用 `.agents/rules/*.md`，每个文件必须以 YAML frontmatter 开头，声明一个合法的 `trigger`：

| `trigger` | 何时生效 | 必填的其它字段 |
| :--- | :--- | :--- |
| `always_on` | 在范围内始终生效，每一轮都把全文注入系统提示 | 不需要这种颗粒度的话，官方建议直接写进 `AGENTS.md` |
| `model_decision` | 只把规则的路径和 `description` 放进提示索引，任务匹配时 agent 自己去读全文 | `description` |
| `glob` | agent 碰到匹配 `globs` 的文件时自动生效 | `globs`（或 `glob`），逗号分隔的文件模式 |
| `manual` | 永不自动加载，只在被 `@` 提及时加入消息。**CLI 不支持规则提及** | 无 |

两个坑。`.agents/rules/` 只扫一层的 `.md` 文件，子目录里的会被忽略，除非在 `.agents/rules.json` 里登记。文件缺 frontmatter 或 `trigger` 写错（比如写成了驼峰的 `alwaysOn`、`modelDecision`），Antigravity 会悄悄丢弃这条规则，不报错。细节见官方[规则页](https://antigravity.google/docs/rules)。

### 远程控制

Remote Control 让你从任意浏览器驾驭和监控多台机器上的 Antigravity 会话：在工作站上起一个长任务，然后用手机或笔记本电脑查看、批准。agent 保留对工作站文件、工具链、凭据和 Git worktree 的完整访问，任务完成或需要你输入时发浏览器推送。

| 场景 | 命令 |
| :--- | :--- |
| 当前会话 | `/remote-control`（或 `/remote-control on`）打开，`/remote-control off` 关闭 |
| 新会话启动即开 | `agy --remote-control` |
| 机器常驻 | `agy remote-control start`；`agy remote-control status` 看状态和实例名；`agy remote-control stop` 停止并注销；`start --name "my-workstation"` 指定名字 |

前两种的隧道只活到那个 CLI 实例结束：`/exit` 或 `Ctrl + C` 一退，连接就断。想在没有终端开着的时候也能被连上，用第三种后台守护进程。

远程 SSH 场景还有一条配套命令：CLI 跑在远端时，在本机运行 `agy mic-serve`，把本机麦克风串过去做语音听写。细节见官方 [Remote Control 页](https://antigravity.google/docs/remote-control?tab=cli)。

### Artifacts

Artifact Review 是 agent 交付产物的审查屏：实现计划、文件改动、测试执行。按 `Ctrl + R` 或输入 `/artifact` 打开，方向键选择，`Tab` 看内联 diff，`Y` 批准，`Esc` 退出。`A` 可以一次批准全部。

什么时候用：任何比「改一行」大的改动，都先在这里看。实现计划这类 artifact 要不要等你审查，由 `artifactReviewPolicy` 控制。想逐行看工作区改动并留评论引导 agent 下一步，用 `/diff`。细节见官方 [Artifacts 页](https://antigravity.google/docs/cli/artifacts)。

### Vim 模式

提示框可以用 Vim 的模式编辑：把 `editorMode` 设成 `"vim"`。`vimInsertFirst` 设为 `true` 的话，启动就在 Insert 模式，单按 `Enter` 直接提交。注意它和 `editor` 不是一回事：前者是提示框的编辑方式，后者是按 `Ctrl + G` 时打开哪个外部程序。细节见官方 [Vim 编辑模式页](https://antigravity.google/docs/cli/vim-editor-mode)。

### 状态栏与窗口标题

`statusLine` 和 `title` 两个键让你用自己的脚本画提示框下方的状态栏、设置终端窗口标题。CLI 会把实时的 agent 元数据（当前工作目录、当前模型、token 用量、状态等）以 JSON 管道给你的脚本。两个键都是对象，字段如下：

| 字段 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `command` | string | 必填 | 要跑的 shell 命令，通过 `sh -c` 执行（Windows 上是 `cmd /c`）。会话状态以 JSON 形式从标准输入传进来；开头的 `~` 会展开为主目录 |
| `type` | string | `"command"` | 目前只支持 `"command"` |
| `enabled` | boolean | `true` | 设为 `false` 停止运行脚本但保留配置。`statusLine` 停用后改回内置状态栏 |
| `padding` | integer | `0` | 仅 `statusLine`：状态栏上方的空行数 |
| `stack_with_default` | boolean | `false` | 仅 `statusLine`：为 `true` 时把你的状态栏显示在内置状态栏下方，而不是替换它 |

一个官方特意提醒的坑：别把这两个键直接写成 `true` 或 `false`。CLI 会把它读成 `{"enabled": true}` 这种没有 `command` 的对象，脚本就不会跑。想关掉又想留着配置，在对象里写 `"enabled": false`。

只想调内置状态栏，输入 `/statusline`；只想开关窗口标题更新，用 `/title [on/off]`。细节见官方的状态栏和窗口标题文档。

## 踩坑表

### 安装与登录

| 症状 | 原因 | 解法 |
| :--- | :--- | :--- |
| `bash: agy: command not found` | 二进制装到了 `~/.local/bin`（Windows 是 `C:\Users\<username>\AppData\Local\agy\bin`），但 shell 的 `$PATH` 里没有这个目录 | 打开 `~/.bashrc` 或 `~/.zshrc`，在末尾加上下面那行 `export`，然后 `source ~/.zshrc`。加完还报错，先看 `PATH` 里 `~` 有没有被展开，没展开就改写成 `$HOME` |
| Windows 上同样找不到命令 | 同上 | 用管理员身份打开 PowerShell 执行下面那条命令，然后重启终端模拟器。官方这一步写的目录和安装页写的默认位置不一致，见文末存疑清单，按你的实际安装目录加 |
| 启动卡住，打印 D-Bus 警告，或报 `Error: failed to retrieve token: secret keyring is locked` | CLI 用系统钥匙串加密会话令牌；后台守护进程锁着，或者在没有图形界面的环境里，读不到凭据 | macOS：打开「钥匙串访问」，搜 `Antigravity CLI`，右键「显示简介」，在「访问控制」里确认 `agy` 在允许的应用列表里。Linux：确认 GNOME Keyring 或 KWallet 已解锁；SSH 或无头环境里要有 D-Bus 会话，可以用 `export $(dbus-launch)` 起一个 |
| macOS 上通过 SSH 用，钥匙串锁着 | 无头会话里钥匙串是锁的 | 执行下面三条 `security` 命令：先设 5 分钟自动锁，再解锁；用完可以立即锁回去 |
| SSH 终端里 `Ctrl + V` 贴图失败，报 `Error: local pasteboard is empty or unreachable over SSH connection` | 标准 SSH 流不转发图形剪贴板，图片上传要靠特定的终端复用协议 | 换 iTerm2 或 Ghostty。iTerm2 里打开设置（`Cmd + ,`），进 General 下的 Selection，勾选 **Applications in terminal may access clipboard**。在 `tmux` 里的话，配置里加 `set -s set-clipboard on` |
| 启动 `agy` 卡住、升级失败，或报 `Warning: another background updater process is already active (update.lock)` | CLI 内置的后台自更新器出了状况：进程挂了没释放锁，或者在可执行文件目录里权限不够 | 三选一：手工删锁，命令见下；在 shell 配置文件里 `export AGY_CLI_DISABLE_AUTO_UPDATE=true` 关掉自动更新；确认自己对安装目录（Unix 上是 `~/.local/bin/`，Windows 上是 `%LOCALAPPDATA%\agy\bin`）有写权限 |
| 设了 `modelProvider`，启动就退出，说 `GEMINI_API_KEY` 没设 | `modelProvider` 是 `gemini`，但环境里没有 key | 导出 `GEMINI_API_KEY`，或者删掉 `modelProvider` 回到默认登录 |
| 设了 API key，CLI 却照常走账号登录 | `modelProvider` 的值写错了 | 只接受 `gemini` 一个值，检查拼写后重启 |
| key 设在 `GOOGLE_API_KEY` 或 `.env` 里，不生效 | CLI 只读环境变量 `GEMINI_API_KEY`，不加载 `.env` 文件 | 在 shell 或 shell 配置文件里 `export GEMINI_API_KEY` |
| 会话中途请求失败，报一个泛泛的模型错误 | key 无效、被吊销，或者没有所请求模型的权限 | 去 Google AI Studio 核对。CLI 启动时只检查 key 非空，不能用的 key 要到第一次对话才暴露 |

上表引用的命令，按出现顺序：

```bash
# PATH
export PATH="~/.local/bin:$PATH"
source ~/.zshrc

# Linux 上起一个 D-Bus 会话
export $(dbus-launch)

# macOS 无头 SSH：设 5 分钟自动锁、解锁、用完锁回去
security set-keychain-settings -l -u -t 300 ~/Library/Keychains/login.keychain-db
security unlock-keychain ~/Library/Keychains/login.keychain-db
security lock-keychain ~/Library/Keychains/login.keychain-db

# 自更新器卡住：删锁；或者关掉自动更新
rm -f ~/.gemini/antigravity-cli/updater/update.lock
export AGY_CLI_DISABLE_AUTO_UPDATE=true
```

```powershell
# Windows：把安装目录追加进用户级 Path（官方原文里的目录，见存疑清单）
[System.Environment]::SetEnvironmentVariable("Path", [System.Environment]::GetEnvironmentVariable("Path", "User") + ";C:\Program Files\Google\antigravity-cli", "User")
```

自更新器的机制值得知道，因为它决定了「等多久」：它用一个 15 分钟的 TTL 去抖标记（`last_check.timestamp`）加一个咨询锁（`update.lock`），都放在 `~/.gemini/antigravity-cli/updater/` 下，防止多个更新进程撞车。

### 迁移

| 症状 | 原因 | 解法 |
| :--- | :--- | :--- |
| 工作区的 skill 不再是斜杠命令 | 工作区 skills 的路径从 `.gemini/skills/` 改成了 `.agents/skills/`，这一步不会自动完成 | 把目录改名或挪过去，然后 `/skills reload` |
| MCP 服务器一个都没加载 | 服务器定义还留在 `~/.gemini/settings.json` 里 | 挪到 `~/.gemini/config/mcp_config.json`（全局）或 `.agents/mcp_config.json`（工作区） |
| 远程 MCP 服务器连不上 | 地址键还是 `httpUrl`；或者服务器只支持旧的 HTTP+SSE 传输 | 键名改成 `serverUrl`；服务器端需要支持 Streamable HTTP |
| 工作区加了一个和全局同名的 MCP 服务器，新配置不生效 | 两个文件同名时，已经在运行的那个服务器保留名字 | 工作区的服务器换一个名字 |
| hooks 一个都没触发 | hooks 写在 `~/.gemini/antigravity-cli/settings.json` 里，那里面的 hooks 键从不被加载 | 挪到 `.agents/hooks.json` 或 `~/.gemini/config/hooks.json`，用 `/hooks` 确认 |
| `.agents/rules/` 里的规则没生效，也不报错 | 缺 frontmatter，或者 `trigger` 写成了不被识别的值；或者文件放在子目录里，而扫描只看一层 | 补上合法的 `trigger`；子目录里的规则在 `.agents/rules.json` 里登记 |
| 迁移之后终端外观不对 | 部分自定义终端主题、实验性视觉覆盖层不支持 | 这是迁移页写明的「部分对等」。用 `/config` 重选配色，或者手动改 `settings.json` 里的 `colorScheme` |
| `settings.json` 改坏之后权限规则全没了 | 在 Settings Error 界面选了「Overwrite the file with defaults」，它会把所有设置包括权限规则重置 | 同目录下有备份 `settings.json.corrupted.<timestamp>`，从里面把 `permissions` 抄回来 |

### headless

| 症状 | 原因 | 解法 |
| :--- | :--- | :--- |
| CI 里报 `authentication required` 就退出 | headless 用的是缓存的凭据，CI 里没有 | 先在本机开一次交互式 `agy` 登录；或者改用 API key 模式、ADC |
| 脚本退出码是 `0`，但命令没执行 | 工具被「软拒绝」了：拿不到批准的工具被跳过，运行照常结束 | 看标准错误里那条写了工具名和放行方法的通知，往 `permissions.allow` 里加规则 |
| 用 `--input-format stream-json`，只拿到最后一轮的结果 | 搭配了 `--output-format json` 或 `text`，它们只在进程退出时输出一次 | 改成 `--output-format stream-json` |
| 流式脚本卡死不退出 | 会话在标准输入关闭前一直开着 | 逐行读事件，读到本轮的 `result` 再发下一条，读完主动关标准输入 |
| `--model` 指了一个不存在的模型，管道直接失败 | headless 不做静默回退，这是有意设计 | 用 `agy models` 查 slug 再钉 |
| 多轮会话的用量看起来「偏大」 | `num_turns`、`usage`、`duration_seconds` 都是整个会话的累计值 | 这是正常的；要单轮的文本看 `response` |

## 决策指引

### 谁该用什么

| 你的情况 | 用什么 | 为什么 | 别这么做 |
| :--- | :--- | :--- | :--- |
| 个人 Google 账号，要交互式写代码 | Antigravity CLI | 个人入口已经迁到这里；要用 Gemini 4 Argon 也只有这条路 | 别等 Gemini CLI 恢复免费层，公告写的是「没有」 |
| 个人账号，免费计划 | Antigravity CLI，模型用 Gemini 3.8 Flash | 模型表里免费那一列只有 Gemini 3.8 Flash 可用 | 别以为装了就能用 Argon |
| 主要在 Claude Code、Codex、OpenCode 这类工具里，只想多接一个 Gemini 模型 | Gemini API CLI，或者直接用 Gemini API key | README 把 Gemini API CLI 定位为给 agent、脚本、CI 的直接命令 | 别拿 Antigravity 的登录态去接第三方工具。FAQ 明确，用第三方软件访问 Antigravity 违反服务条款，会导致账号被暂停或终止；官方给第三方编码 agent 的建议是用 Gemini Enterprise 或 Google AI Studio 的 API key |
| 组织有 Code Assist Standard / Enterprise，或 Google Cloud 上的 Code Assist for GitHub | 继续用 Gemini CLI | 访问不变，官方继续支持，并提供最新的 Gemini 模型和更新 | 不必为了新而迁 |
| 上面这类组织想试 Antigravity | 两个并存。公告说现在就可以用 Google Cloud 项目来用 Antigravity CLI | 不冲突 | 留意企业账号的限制：`auto` 模式、语音听写、AI credits 兜底都用不了 |
| 要给 Gemini 4 系列的模型做评测 | 不要用 Gemini CLI | harness 没调优，分数不具代表性 | — |
| CI 里自动跑 | `agy -p`，凭据用 API key 或先登录一次 | headless 没有交互提示，靠策略 | 别把 `agy` 包进第三方 agent，别做账号轮换，消费者计划不支持 |

### 相邻能力怎么取舍

| 取舍 | 选前者的理由 | 选后者的理由 |
| :--- | :--- | :--- |
| 规则文件 vs Skills | 每次会话都要遵守的约束：编码规范、目录约定 | 只在做特定任务时才用的流程性说明，按需加载 |
| 规则文件 vs Hooks | 需要判断力的指导，交给模型 | 必须执行的机械检查，不依赖模型记得 |
| `toolPermission` 预设 vs 细粒度 `permissions` 规则 | 一键切档，改一个键 | 规则永远优先于预设；要「这几条命令别问我」，只能用规则 |
| `--sandbox` vs `auto` 模式 | 只想隔离命令，审批照旧 | `auto` 会打开沙箱，并替你评估沙箱外的命令 |
| `--continue` vs `--input-format stream-json` | 一次性续接，简单 | 多轮对话；进程只启动一次，官方说明显更快 |
| `permissions.allow` 规则 vs `--dangerously-skip-permissions` | 范围明确，只放行你点名的 | 一次性、完全可信的封闭环境里省事 |
| 散装的 skills 和规则 vs 插件 | 自己用，一个目录就够 | 要把一整套配置分发给团队，打包成插件 |
| 终端 CLI vs 桌面应用 | 在终端里工作，用 `/resume`、`/rewind`、`/context`、`/codesearch`、`/tasks` 这类 CLI 专有命令 | 要用 Git worktree 的隔离目录、按项目划分的设置和权限、内置浏览器、定时自动化 |

最后一行的依据是功能页：App 和 CLI 跑同一个 agent。App 侧独有的是 worktree 支持、按项目划分的设置和权限、多文件夹访问、对话之外的一次性会话、内置浏览器、自动化任务和版本控制面板；CLI 侧的专有命令是 `/resume`、`/rewind`、`/model`、`/context`、`/codesearch`、`/tasks`、`/usage`。

### 存疑清单：官方资料不一致或缺失的地方

核实中发现的出入，全部列在这里，方便你日后对照更新。每一项都以官方为准。

| 位置 | 出入 | 本书的处理 |
| :--- | :--- | :--- |
| Gemini CLI 文档站 vs 仓库 README | 文档站的认证页、配额页仍按个人免费层描述；README 说个人入口已迁走 | 现状以 README 和带日期的公告为准 |
| Code Assist for GitHub | 公告一处说 6 月 18 日后停止，另一处说通过 Google Cloud 使用的访问不变 | 理解为两种接入方式，见「时间线」一节；以管理员和你实际的接入方式为准 |
| MCP 远程传输 | 迁移页说改键名即可，示例以 `/sse` 结尾；MCP 页说只支持 Streamable HTTP，不支持 SSE 和 `httpUrl` | 按 MCP 页理解，服务器端必须支持 Streamable HTTP |
| `--print-timeout` 默认值 | CLI 参考页写 `0s`（等到回合结束）；headless 页的参数表写 `5m`，正文说默认最多等 5 分钟 | 长任务显式传 `--print-timeout`，不依赖默认值 |
| `Ctrl + C` | 快速上手页写「中断当前生成」；参考页写「终止会话，agent 工作中会先确认」 | 按「可能退出会话」对待，只想中断用 `Esc` |
| 推理档位取值 | 模型页写 `Low`、`Medium`、`High`；参考页写 `low` 到 `max`，随模型而定 | 以 `/effort` 实际列出的为准 |
| `strict` 档位 | 参考页写每次工具动作都问，包括读文件；最佳实践页写所有非读操作都问 | 按更严的那种理解 |
| Windows 的 `PATH` 目录 | 故障排查页让加 `C:\Program Files\Google\antigravity-cli`；安装页和同一页的「原因」写的是 `C:\Users\<username>\AppData\Local\agy\bin` | 按实际安装目录加 |
| CLI 插件落在哪 | 插件页和规则页写 `~/.gemini/antigravity-cli/plugins/<plugin_name>/`；设置页写 `~/.gemini/config/plugins/<plugin>/` | 以 `agy plugin list` 的输出为准 |
| 模型表的脚注 | 带 `*` 的三个模型标注「2026 年 11 月 2 日移除」，核实日已过，页面仍列出 | 以官方模型页为准 |
| 全局 Skills 是否自动转换 | 迁移页只对工作区 Skills 标了「需要动手」；全局的路径变了，但没说是否自动 | 迁完用 `/skills` 核对 |
| 令牌迁移的后果 | 迁移页说会把活动会话令牌迁进钥匙串，没说 Gemini CLI 那边是否受影响 | 还要用 Gemini CLI 的读者，勾选前先确认 |
| Hooks、子代理定义的旧路径 | 迁移页没有给 Gemini CLI 一侧的对照 | 按手工重写处理 |
| 模式页 | `/docs/cli/modes` 的抓取件损坏，本书未能核对模式专页 | 模式一节来自参考页、权限页、沙箱页 |
| 额度数字、credits 单价、CLI 许可证 | 资料里没有具体数字或许可证说明 | 不写，以官方为准 |

## 与本书其它篇的承接

Gemini CLI 没有消失。组织用户还在用，而且它把终端 agent 的几个核心概念都走通了一遍：上下文文件、沙箱、Skills、MCP、Hooks、headless。这些概念在 Antigravity CLI 里全部都有对应物，名字大多没变。所以前 6 篇仍然值得读，读的时候带着一个问题：这边对应 `agy` 的什么。

| 篇目 | 讲什么 | 迁到 `agy` 之后哪部分还用得上 |
| :--- | :--- | :--- |
| [安装与认证](./01-安装与认证.md) | Gemini CLI 的安装与认证 | OAuth、API key、Vertex AI 三条路在 `agy` 里都有对应：浏览器登录、`modelProvider` 加 `GEMINI_API_KEY`、ADC。个人免费层那部分以本篇为准 |
| [GEMINI 与记忆](./02-GEMINI与记忆.md) | `GEMINI.md` 上下文文件 | 几乎原样可用：`GEMINI.md`、`AGENTS.md` 路径不变，全局 `~/.gemini/GEMINI.md` 不变 |
| [配置沙箱与企业管控](./03-配置沙箱与企业管控.md) | 配置、沙箱、企业管控 | 沙箱的思路一样，机制换了：`agy` 用操作系统原生原语。企业管控那一半讲的是 Gemini CLI 自己的机制；Antigravity 的企业治理是另一套，见官方 Enterprise 指南 |
| [Skills 与自定义命令](./04-Skills与自定义命令.md) | Skills 和自定义命令 | skill 格式不变，路径要改。自定义命令在 `agy` 里变成了 skills |
| [MCP、Extensions 与 Hooks](./05-MCP-Extensions与Hooks.md) | MCP、扩展、Hooks | 三样都保留了，落点都变了：`mcp_config.json`、插件、`hooks.json` |
| [会话计划与 Headless](./06-会话计划与Headless.md) | 会话、计划与 headless | 概念一一对应：同样有 `-p`、`--output-format json` 和 `stream-json`，`agy` 多了流式输入和 schema 约束 |

其它方向的延伸：

- 和 Claude Code、OpenCode、Codex 的横向对比，见[三家对比](../codex/03-与CC-OpenCode对比.md)。
- 想把 `agy -p` 接进跨工具的调度流程，见[跨工具调度对照](../loop工程/05-跨工具调度对照.md)。
- 用本地模型或第三方编码 agent 的读者，见[本地模型接入编码工具](../本地模型/05-接入编码工具.md)和[开源编程 Agent 横评](../推荐开源项目/03-开源编程Agent横评.md)。记住 FAQ 的边界：第三方 agent 接 Gemini，走 API key，别接 Antigravity 的登录态。

## 参考来源

只列官方来源。除过渡公告标发布日期外，其余均为 2026-11-26 核对。

- Gemini CLI 官方仓库 README：https://github.com/google-gemini/gemini-cli （2026-11-26 抓取）
- 过渡公告，Google Developers Blog，2026-05-19：https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/
- Antigravity CLI 产品页：https://antigravity.google/product/antigravity-cli
- Gemini 4 Argon：https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-argon/
- Gemini API CLI：https://github.com/google-gemini/gemini-api-cli
- Gemini CLI 文档站：https://geminicli.com/docs/
- Antigravity 文档首页：https://antigravity.google/docs
- 从 Gemini CLI 迁移：https://antigravity.google/docs/cli/gcli-migration
- 快速上手：https://antigravity.google/docs/getting-started
- 认证：https://antigravity.google/docs/install
- 计划与额度：https://antigravity.google/docs/plans
- CLI AI credits：https://antigravity.google/docs/cli/credits
- 选择模型：https://antigravity.google/docs/models
- CLI 参考（命令、键位、启动参数、配置键）：https://antigravity.google/docs/cli/reference
- CLI 设置：https://antigravity.google/docs/settings?tab=cli
- 提示与交互：https://antigravity.google/docs/cli/prompting
- 执行模式：https://antigravity.google/docs/cli/modes
- CLI 故障排查：https://antigravity.google/docs/cli/troubleshooting
- CLI 最佳实践：https://antigravity.google/docs/cli/best-practices
- Headless 模式：https://antigravity.google/docs/cli/headless
- 功能总览：https://antigravity.google/docs/features
- FAQ：https://antigravity.google/docs/faq
- 权限：https://antigravity.google/docs/permissions
- 终端沙箱（CLI）：https://antigravity.google/docs/sandbox?tab=cli
- Hooks：https://antigravity.google/docs/hooks
- Subagents：https://antigravity.google/docs/subagents
- MCP：https://antigravity.google/docs/mcp
- 规则：https://antigravity.google/docs/rules
- 插件（CLI）：https://antigravity.google/docs/plugins?tab=cli
- Remote Control（CLI）：https://antigravity.google/docs/remote-control?tab=cli
- Vim 编辑模式：https://antigravity.google/docs/cli/vim-editor-mode
- Artifacts：https://antigravity.google/docs/cli/artifacts

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
