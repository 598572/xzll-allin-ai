# Provider（模型提供方，OpenCode 核心）

> OpenCode 的**模型来源抽象**——「模型层开放」的载体。一个 provider 对应一家模型服务，下面挂一个或多个 model。基于 AI SDK + Models.dev，官网称支持 **75+ provider**。
>
> 互补场景：私有模型、国产模型、本地模型、内网合规、第二意见都靠 provider 配置实现。← 回 [02-组件总览](./02-组件总览.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md) | 多模型配置步骤见 [01-安装与配置 第 3 节](./01-安装与配置.md#3-多模型配置opencode-核心卖点)
>
> 基于 **英文版 [opencode.ai/docs/providers](https://opencode.ai/docs/providers/)** 全文核对（最近一次 2026-08-27，含 Config、Models 页交叉核对，对应官网 `Last updated: Aug 26, 2026`），版本以官方为准。

**先花 10 秒理解 provider 是啥**：一个 provider = 一家模型服务（Anthropic、OpenAI、DeepSeek、Ollama 本地、企业网关……），下面挂一个或多个 model。OpenCode 用 [Vercel AI SDK](https://sdk.vercel.ai/) 统一各家接口差异，用 [Models.dev](https://models.dev/)（公开的模型目录）自动认出每家有哪些模型、上下文窗口多大。**所以你用官网列出的 provider 时，模型列表和 token 上限全是自动的，`/models` 里直接就有；只有接自定义 / 本地模型时才需要手动补**（`limit.context` 那几行）。

![图：Provider 抽象层示意](../assets/oc-provider-abstraction.png)
*图：OpenCode 代码层只认统一的 Provider 接口，接口后面是各家 API——模型层开放，换模型不改工作流。*

## 按需求查接入方式（3 秒定位）

| 你的场景 | 认证方式 | 操作 |
|---|---|---|
| Claude Pro/Max 订阅 | OAuth | `/connect` → Anthropic → **Claude Pro/Max** → 浏览器授权 |
| Anthropic API Key | API Key | `/connect` → Anthropic → **Create an API Key** 或 **Manually enter** |
| ChatGPT Plus/Pro 订阅 | OAuth | `/connect` → OpenAI → **ChatGPT Plus/Pro** → 浏览器授权 |
| OpenAI API Key | API Key | `/connect` → OpenAI → **Manually enter API Key** |
| GitHub Copilot 订阅 | 设备码 | `/connect` → GitHub Copilot → 浏览器开 `github.com/login/device` 输码 |
| OpenRouter / Z.AI / DeepSeek / Moonshot(Kimi) / Groq / xAI 等 | API Key | `/connect` → 搜索厂商 → 输入 key |
| Amazon Bedrock（企业内网合规） | 环境变量 / 配置文件 / Bearer Token | 见下文 [Bedrock 认证](#amazon-bedrock-认证方式表) |
| Google Vertex AI（企业） | 服务账户 JSON / gcloud CLI | 设 `GOOGLE_CLOUD_PROJECT` + `VERTEX_LOCATION` + 凭证 |
| OpenCode Zen（官方精选，可选） | API Key | `/connect` → opencode → opencode.ai/auth 拿 key |
| `/connect` 里没有的 OpenAI 兼容 provider | API Key | `/connect` → **Other** → 填 ID/key → 改 `opencode.json` |

---

## 常用 provider 接入速查表（按认证方式分类）

> 以下均为官网已列出的 provider，认证方式对照官网「故障排除 / 各 provider 目录」核实（2026-07-09 首核，2026-08-27 复核增补 GitLab Duo / Snowflake Cortex 行）。**通用流程**：`/connect` 选厂商 → 认证 → `/models` 选模型。

| Provider | 认证方式 | `/connect` 后的关键动作 |
|---|---|---|
| **Anthropic** | OAuth（Claude Pro/Max）/ API Key | Pro/Max 走浏览器 OAuth；API Key 可「Create an API Key」（浏览器登录拿码）或「Manually enter」粘贴 |
| **OpenAI** | OAuth（ChatGPT Plus/Pro）/ API Key | Plus/Pro 走浏览器 OAuth；已有 key 选「Manually enter API Key」 |
| **GitHub Copilot** | 设备码 | 浏览器开 `github.com/login/device`，输入终端显示的验证码（如 `8F43-6FCF`），等待授权完成 |
| **OpenRouter** | API Key | 官网 Create API Key → `/connect` 搜索 OpenRouter → 默认预载大量模型，`/models` 选 |
| **Z.AI**（GLM） | API Key | 订阅 GLM Coding Plan 则选 **Z.AI Coding Plan** → `/models` 选 GLM-4.7 等 |
| **DeepSeek** | API Key | 控制台 Create new API key → `/connect` 搜索 DeepSeek → `/models` 选 |
| **Moonshot AI**（Kimi K2） | API Key | 控制台 Create API key → `/connect` 搜索 Moonshot AI → `/models` 选 Kimi K2 |
| **Groq** | API Key | 控制台 Create API Key → `/connect` 搜索 Groq → `/models` 选 |
| **xAI**（Grok） | API Key | 控制台生成 key → `/connect` 搜索 xAI → `/models` 选 |
| **Cerebras** | API Key | `/connect` 搜索 Cerebras → `/models` 选（**npm 包必须用 `@ai-sdk/cerebras`**） |
| **Amazon Bedrock** | 环境变量 / 配置文件 / Bearer Token | 见下文专表（不走 `/connect` key 流程） |
| **Google Vertex AI** | 服务账户 JSON / gcloud CLI | 设环境变量，不走 `/connect` |
| **Azure OpenAI** | API Key + 资源名 | `/connect` 搜 Azure → 填 key → 设 `AZURE_RESOURCE_NAME` |
| **GitLab Duo**（实验性） | 以官网 GitLab Duo 目录为准 | 官网标注 experimental；全自托管合规示例：连小模型都留在内网 `"small_model": "gitlab/duo-chat-haiku-4-5"` |
| **Snowflake Cortex** | 以官网 Snowflake 目录为准 | 合规玩法同上，官网示例 `"small_model": "snowflake-cortex/claude-haiku-4-5"` |
| **OpenCode Zen** | API Key（opencode.ai/auth） | `/connect` → 选 **OpenCode Zen** → 去 opencode.ai/auth 登录拿 key → `/models` 选推荐模型（详见下文） |
| **Ollama / LM Studio / llama.cpp**（本地） | 无（本地服务） | 不走 `/connect`，直接配 `opencode.json` 的 `baseURL` |

> 注：OAuth（Pro/Max、Plus/Pro、Copilot 设备码）是非官方支持订阅用法，官网对 Anthropic Pro/Max 明确标注「不是 Anthropic 官方支持的用法」。

**怎么选（我的建议）**：主力干活用 Anthropic / OpenAI 直连，或 Zen 精选（省去选型试错）；想省钱用 DeepSeek / Kimi / GLM；要离线用 Ollama 本地；内网统一鉴权走企业网关（Bedrock / Vertex / Cloudflare AI Gateway）。原则：**先让一家 provider 跑通全流程，再按场景加第二家做分流，别一上来配五家**——出问题都不知道是谁的锅。

---

## Amazon Bedrock 认证方式表

> 企业内网 / 合规场景常用。对照官网「Amazon Bedrock → 认证方式 / 认证优先级」核实（2026-07-09）。**Bedrock 不走 `/connect` 的 key 流程**，靠环境变量或 `opencode.json` 配置。

| 认证方式 | 变量 / 配置 | 适用场景 |
|---|---|---|
| **AWS 访问密钥** | `AWS_ACCESS_KEY_ID` + `AWS_SECRET_ACCESS_KEY` | 快速上手，IAM 用户访问密钥 |
| **命名 Profile** | `AWS_PROFILE`（配合 `aws configure --profile` 或 `aws sso login`） | 多账号 / SSO，读 `~/.aws/credentials` |
| **Bearer Token** | `AWS_BEARER_TOKEN_BEDROCK` | Bedrock 控制台生成的长期 API 密钥 |
| **EKS IRSA** | `AWS_WEB_IDENTITY_TOKEN_FILE` + `AWS_ROLE_ARN` | EKS 服务账户的 IAM 角色（OIDC 联合），K8s 自动注入 |
| **配置文件** | `opencode.json` 的 `provider.amazon-bedrock.options`（`region` / `profile` / `endpoint`） | 项目级持久化（**官网推荐**） |

**认证优先级**（官网原文）：Bearer Token（`AWS_BEARER_TOKEN_BEDROCK` 或 `/connect` 拿的 Token） > AWS 凭证链（profile、access key、共享凭证、IAM 角色、Web Identity、实例元数据）。

配置文件示例（推荐，项目级持久化）：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "amazon-bedrock": {
      "options": {
        "region": "us-east-1",
        "profile": "my-aws-profile"
      }
    }
  }
}
```

可用选项：`region`（AWS 区域）、`profile`（`~/.aws/credentials` 命名 Profile）、`endpoint`（VPC 端点 URL，`baseURL` 的别名）。VPC 端点场景在 `endpoint` 填 `https://bedrock-runtime.us-east-1.vpce-xxxxx.amazonaws.com`。

两个优先级别记反：**配置文件选项优先于环境变量**（官网原话「Configuration file options take precedence over environment variables」）；`endpoint` 是 `baseURL` 的别名，两个都设时 `endpoint` 胜出。推理配置文件（inference profile）场景把模型 `id` 直接设成 ARN 即可。

---

**是什么**：OpenCode 的**模型来源抽象**。一个 provider 对应一家模型服务（Anthropic、OpenAI、DeepSeek、Ollama 本地、企业网关……），下面挂一个或多个 model。provider 的认证、baseURL、SDK 包都在 `opencode.json` 的 `provider` 段配。基于 AI SDK + Models.dev，官网称支持 **75+ provider**。

**为什么需要**：这是 OpenCode「模型层开放」的载体——provider 抽象让你能用同一套工作流接世界上几乎所有模型，不绑死任何厂商。所有互补场景（私有模型、国产模型、本地模型、内网合规、第二意见）都靠 provider 配置实现。

**第一次怎么启用**：`/connect` 加 API key（凭据存 `~/.local/share/opencode/auth.json`）→ `/models` 选模型 → 需要时改 `opencode.json` 调 baseURL / 加自定义 headers。详细步骤见 [01-安装与配置 第 3 节](./01-安装与配置.md#3-多模型配置opencode-核心卖点)。

**provider 配置字段速查**：

| 字段 | 必需 | 说明 |
|---|---|---|
| `npm` | 是 | AI SDK 包名。OpenAI 兼容（`/v1/chat/completions`）用 `@ai-sdk/openai-compatible`；走 `/v1/responses` 用 `@ai-sdk/openai` |
| `name` | 否 | UI 显示名 |
| `options.baseURL` | 否 | API 端点，可覆盖默认 |
| `options.apiKey` | 否 | 不走 `/connect` 时直接填，支持 `{env:VAR}`、`{file:path}` 两种引用语法 |
| `options.headers` | 否 | 自定义请求头（如 Helicone、网关鉴权） |
| `models.<id>.name` | 否 | 模型显示名 |
| `models.<id>.limit.context` / `limit.output` | 否 | 最大 token 数；标准 provider 自动从 models.dev 拉，自定义 provider 需手动填 |
| `models.<id>.options` | 否 | 模型级路由参数（如 OpenRouter 的 `order`、`allow_fallbacks`） |
| `models.<id>.id` | 否 | 覆盖模型 ID（Bedrock 推理配置文件用 ARN 当 ID） |

**最小配置示例**：

本地 Ollama（最常见的本地模型入口）：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama (local)",
      "options": { "baseURL": "http://localhost:11434/v1" },
      "models": {
        "llama2": { "name": "Llama 2" }
      }
    }
  }
}
```

自定义 OpenAI 兼容 provider（企业网关 / 国产模型 / Atomic Chat 等，改 baseURL 即可）：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "myprovider": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "My AI Provider",
      "options": {
        "baseURL": "https://api.myprovider.com/v1",
        "apiKey": "{env:MY_PROVIDER_API_KEY}",
        "headers": { "Authorization": "Bearer custom-token" }
      },
      "models": {
        "my-model-name": {
          "name": "My Model Display Name",
          "limit": { "context": 200000, "output": 65536 }
        }
      }
    }
  }
}
```

**Google Vertex AI**（企业，服务账户 / gcloud 认证，不走 `/connect`）：

```bash
# 方式一：服务账户 JSON
export GOOGLE_APPLICATION_CREDENTIALS=/path/to/service-account.json
export GOOGLE_CLOUD_PROJECT=your-project-id
export VERTEX_LOCATION=global   # 可选，默认 global
opencode

# 方式二：gcloud CLI 应用默认凭证
gcloud auth application-default login
export GOOGLE_CLOUD_PROJECT=your-project-id
opencode
```

必填 `GOOGLE_CLOUD_PROJECT`（项目 ID）；`VERTEX_LOCATION` 可选（默认 `global`）；二选一认证：`GOOGLE_APPLICATION_CREDENTIALS`（JSON 路径）或 `gcloud auth application-default login`。先在 Google Cloud Console「模型花园」确认区域可用模型，再 `/models` 选。

**常见本地 provider 的默认端口**（写错 baseURL 是本地模型最常见踩坑）：

| Provider | baseURL |
|---|---|
| Ollama | `http://localhost:11434/v1` |
| LM Studio | `http://127.0.0.1:1234/v1` |
| llama.cpp | `http://127.0.0.1:8080/v1` |
| Atomic Chat | `http://127.0.0.1:1337/v1` |

> Ollama 两个官网提示（2026-08-27 核实）：① 默认上下文窗口小，把模型的 `num_ctx` 提到 16k–32k 再跑 agent 任务；② 新版 Ollama 支持为 OpenCode 自动完成自身配置，能省去手写 JSON。

**npm 包选择规则**（官网「故障排除 / 自定义 provider」，2026-07-09 首核、2026-08-27 复核现行）：

| 接口类型 | npm 包 |
|---|---|
| OpenAI 兼容 `/v1/chat/completions`（绝大多数国产 / 网关 / 本地模型） | `@ai-sdk/openai-compatible` |
| OpenAI 原生 `/v1/responses` | `@ai-sdk/openai` |
| Cerebras | `@ai-sdk/cerebras`（专用包，别用兼容包） |

**`provider.npm` 覆盖**：同一 provider 混用不同 npm 包时（如一个模型走 `/v1/responses`、另一个走 `/v1/chat/completions`），在**模型级**设 `provider.npm` 覆盖 provider 级的默认包。

**`whitelist` / `blacklist` 过滤模型**（2026-08-27 对照 providers 页新增）：provider 下配数组过滤 `/models` 里显示哪些模型——先应用 `whitelist`（白名单外的藏掉），再应用 `blacklist` 从剩余结果剔除。团队想收敛可选模型范围时用它，比逐个口述规范可靠：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "anthropic": {
      "whitelist": ["claude-opus-4-5", "claude-sonnet-4-5"],
      "blacklist": ["claude-haiku-4-5"]
    }
  }
}
```

> 配套的顶层开关还有两个：`disabled_providers: ["openai"]` 整个禁掉一家（连环境变量里已有的 key 都不加载）、`enabled_providers: ["anthropic"]` 只放行白名单内的；官网明确 **`disabled_providers` 优先于 `enabled_providers`**。

**模型选择解析顺序与 `small_model` 小模型兜底**（Config / Models 页交叉核实，2026-08-27）：

启动时主模型按四级解析：① CLI 参数 `--model` / `-m`（格式 `provider/model`）→ ② 配置文件 `model` 字段 → ③ 上次使用的模型 → ④ 内部优先级排第一的那个。

`model` 管干活、**`small_model` 管杂活**——这个 top-level 字段给标题生成这类轻量任务单独指定便宜模型：

```json
{
  "$schema": "https://opencode.ai/config.json",
  "model": "anthropic/claude-sonnet-4-5",
  "small_model": "anthropic/claude-haiku-4-5"
}
```

默认行为（config 页原话）：优先找你当前 provider 下可用的更便宜模型，找不到才回落主模型；经 `/connect` 接 Zen 的用户默认落到 Zen 托管的 `gpt-5-nano`。它最大的价值场景是**合规**——要求全链路不出域时别让标题生成把内容发给第三方，GitLab Duo、Snowflake Cortex 的官网示例都专门把它钉在内网型号上（见上方速查表两行）。

**推理档位 variant**：部分模型支持多档推理力度，TUI 内用 `variant_cycle` 快捷键切换（CLI 侧对应 `--variant`）。内置档位：Anthropic `high`（默认）/`max`；OpenAI `none` / `minimal` / `low` / `medium` / `high` / `xhigh`；Google `low` / `high`。也能自定义 variant 扩展或覆盖内置档位（如加一个 `"disabled": true` 的 `fast` 变体）。

**API key 三种来源**：`/connect` 存进 auth.json、`{env:VAR}` 读环境变量之外，还支持 `{file:/path/to/key}` 从文件读密钥（官网 Poolside 示例 `{file:~/.secrets/poolside-key}`）——secrets 托管在文件系统时的第三条路。`{file:}` 的路径可相对配置文件目录，或用 `/`、`~` 开头的绝对路径。

**OpenCode Zen**（官方维护的「已测试验证」模型网关，本质是个 AI gateway，完全可选）：`/connect` 选 **OpenCode Zen** → 浏览器开 opencode.ai/auth 登录、加账单、复制 key → 粘贴回终端 → `/models` 选官方推荐模型（现行推荐列表含 GPT 5.2、Claude Opus 4.5、MiniMax M2.1 等，2026-08-27 核实）。除了 `/connect` 接入，Zen 模型也有独立 API 端点 `https://opencode.ai/zen/v1/responses` 和配套 AI SDK 包，可以脱离 OpenCode 直接调用。用法同其他 provider。

**踩坑 / 注意**：

- **本地模型 baseURL 别写错端口**——Ollama 是 11434、LM Studio 是 1234、llama.cpp 是 8080，三者不互通。
- **`npm` 包选错会导致 SDK 走错端点**：OpenAI 兼容接口（绝大多数国产 / 网关）用 `@ai-sdk/openai-compatible`，走 OpenAI 原生 `/v1/responses` 用 `@ai-sdk/openai`，Cerebras 用专用包 `@ai-sdk/cerebras`。
- **自定义 provider 必须手填 `limit.context` / `limit.output`**，否则 OpenCode 不知道剩余上下文空间，会过早压缩或截断；标准 provider 自动从 models.dev 拉。
- **GitHub Copilot 是设备码流程**：终端显示验证码后要去 `github.com/login/device` 手动输入，不是 OAuth 跳转。
- **Azure OpenAI 报「I'm sorry, but I cannot assist with that request」**：内容过滤器太严，把过滤级别从 `DefaultV2` 切回 `Default`（官网故障排查给的法子）。
- **Bedrock / Vertex 不走 `/connect` key 流程**：靠环境变量或 `opencode.json` 配置认证，`opencode auth list` 也查不到它们的凭据。

**排查命令**：认证出问题先跑 `opencode auth list`——查看某 provider 的凭据是否已存进配置（`~/.local/share/opencode/auth.json`）。**注意**：Bedrock 等依赖环境变量认证的 provider 不在此列表里，属正常。

**最佳实践**：API key 永远用 `{env:VAR}` 引用环境变量，不要明文写进 `opencode.json` 提交进 Git——`/connect` 存凭据或 `{env:ANTHROPIC_API_KEY}` 都是安全的。

> 完整 provider 列表与各 provider 配置示例见 [12-命令速查表](./12-命令速查表.md) 第 3 节。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
