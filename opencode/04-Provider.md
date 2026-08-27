# Provider（模型提供方，OpenCode 核心）

> OpenCode 的**模型来源抽象**——「模型层开放」的载体。一个 provider 对应一家模型服务，下面挂一个或多个 model。基于 AI SDK + Models.dev，官网称支持 **75+ provider**。
>
> 互补场景：私有模型、国产模型、本地模型、内网合规、第二意见都靠 provider 配置实现。← 回 [02-组件总览](./02-组件总览.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md) | 多模型配置步骤见 [01-安装与配置 第 3 节](./01-安装与配置.md#3-多模型配置opencode-核心卖点)
>
> 基于 [opencode.ai/docs/zh-cn/providers](https://opencode.ai/docs/zh-cn/providers/) 核实（核实日期 2026-07-09），版本以官方为准。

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

> 以下均为官网已列出的 provider，认证方式对照官网「故障排除 / 各 provider 目录」核实（2026-07-09）。**通用流程**：`/connect` 选厂商 → 认证 → `/models` 选模型。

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
| **OpenCode Zen** | API Key（opencode.ai/auth） | `/connect` → opencode → 去 opencode.ai/auth 拿 key → `/models` 选精选模型 |
| **Ollama / LM Studio / llama.cpp**（本地） | 无（本地服务） | 不走 `/connect`，直接配 `opencode.json` 的 `baseURL` |

> 注：OAuth（Pro/Max、Plus/Pro、Copilot 设备码）是非官方支持订阅用法，官网对 Anthropic Pro/Max 明确标注「不是 Anthropic 官方支持的用法」。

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
| `options.apiKey` | 否 | 不走 `/connect` 时直接填，支持 `{env:VAR}` 语法 |
| `options.headers` | 否 | 自定义请求头（如 Helicone、网关鉴权） |
| `models.<id>.name` | 否 | 模型显示名 |
| `models.<id>.limit.context` / `limit.output` | 否 | 最大 token 数；标准 provider 自动从 models.dev 拉，自定义 provider 需手动填 |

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

**npm 包选择规则**（官网「故障排除 / 自定义 provider」核实，2026-07-09）：

| 接口类型 | npm 包 |
|---|---|
| OpenAI 兼容 `/v1/chat/completions`（绝大多数国产 / 网关 / 本地模型） | `@ai-sdk/openai-compatible` |
| OpenAI 原生 `/v1/responses` | `@ai-sdk/openai` |
| Cerebras | `@ai-sdk/cerebras`（专用包，别用兼容包） |

**`provider.npm` 覆盖**：同一 provider 混用不同 npm 包时（如一个模型走 `/v1/responses`、另一个走 `/v1/chat/completions`），在**模型级**设 `provider.npm` 覆盖 provider 级的默认包。

**OpenCode Zen**（官方维护的「已测试验证」模型列表，可选）：`/connect` 选 **opencode** → 浏览器开 opencode.ai/auth 登录、加账单、复制 key → 粘贴回终端 → `/models` 选官方推荐模型（如 Qwen 3 Coder 480B）。用法同其他 provider，**完全可选**，不装也能正常用别的 provider。

**踩坑 / 注意**：

- **本地模型 baseURL 别写错端口**——Ollama 是 11434、LM Studio 是 1234、llama.cpp 是 8080，三者不互通。
- **`npm` 包选错会导致 SDK 走错端点**：OpenAI 兼容接口（绝大多数国产 / 网关）用 `@ai-sdk/openai-compatible`，走 OpenAI 原生 `/v1/responses` 用 `@ai-sdk/openai`，Cerebras 用专用包 `@ai-sdk/cerebras`。
- **自定义 provider 必须手填 `limit.context` / `limit.output`**，否则 OpenCode 不知道剩余上下文空间，会过早压缩或截断；标准 provider 自动从 models.dev 拉。
- **GitHub Copilot 是设备码流程**：终端显示验证码后要去 `github.com/login/device` 手动输入，不是 OAuth 跳转。
- **Bedrock / Vertex 不走 `/connect` key 流程**：靠环境变量或 `opencode.json` 配置认证，`opencode auth list` 也查不到它们的凭据。

**排查命令**：认证出问题先跑 `opencode auth list`——查看某 provider 的凭据是否已存进配置（`~/.local/share/opencode/auth.json`）。**注意**：Bedrock 等依赖环境变量认证的 provider 不在此列表里，属正常。

**最佳实践**：API key 永远用 `{env:VAR}` 引用环境变量，不要明文写进 `opencode.json` 提交进 Git——`/connect` 存凭据或 `{env:ANTHROPIC_API_KEY}` 都是安全的。

> 完整 provider 列表与各 provider 配置示例见 [12-命令速查表](./12-命令速查表.md) 第 3 节。
