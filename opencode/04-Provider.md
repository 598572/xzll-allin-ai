# Provider（模型提供方，OpenCode 核心）

> OpenCode 的**模型来源抽象**——「模型层开放」的载体。一个 provider 对应一家模型服务，下面挂一个或多个 model。V2 内置一份来自 [Models.dev](https://models.dev) 的 provider 与模型目录。
>
> 互补场景：私有模型、国产模型、本地模型、内网合规、第二意见都靠 provider 配置实现。← 回 [02-组件总览](./02-组件总览.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md) | 安装与首次配置见 [01-安装与配置](./01-安装与配置.md)
>
> 对照 **英文版 [opencode.ai/docs/providers](https://opencode.ai/docs/providers/)** 全文核对（2026-07-09 首核，最近一次 2026-08-27，对应官网 `Last updated: Aug 26, 2026`），版本以官方为准。
>
> **2026-11-24 复核**：按 V2 官方文档（Providers、Provider accounts、Console、Go 页）重核全文，配置示例全部改成 V2 写法。主要变化：配置键 `provider` 改 `providers`，`npm` 改 `package`，`options` 拆成 `settings` / `env` / `headers` / `body`；凭据从 `auth.json` 改存 SQLite；Vertex 改用单一 provider ID，默认 location 变成 `us-central1`；官方托管服务分成 Console（按量付费）与 Go（订阅）两档。

**先花 10 秒理解 provider 是啥**：一个 provider = 一家模型服务（Anthropic、OpenAI、DeepSeek、Ollama 本地、企业网关……），下面挂一个或多个 model。V2 文档开篇讲的正是机制：OpenCode 内置一份来自 [Models.dev](https://models.dev) 的 provider 与模型目录，**大多数 provider 先连账号、再选模型**。所以用目录里的 provider，模型列表和 token 上限是现成的，`/models` 里直接就有；只有 API 不在目录里时，才需要在 `providers` 里自己写一段。模型引用统一写成 `provider-id/model-id`，比如 `acme/qwen3-coder`、`opencode-go/kimi-k3`。

![图：Provider 抽象层示意](../assets/oc-provider-abstraction.png)
*图：OpenCode 代码层只认统一的 Provider 接口，接口后面是各家 API——模型层开放，换模型不改工作流。*

## 接入总流程：`/connect` → `/models`

TUI 里两步：

```text
/connect
# 选 provider；它有多种认证方式时再选一种，然后按提示走
/models
```

- `/connect` 列出的是**当前服务器和当前项目**可用的 integration。选中后，有多种认证方式它会让你挑，然后按提示走。
- OAuth 类方式会打开授权 URL 或显示一个验证码：按 `o` 打开 URL，按 `c` 复制授权信息。
- 想加第二个账号，再跑一次 `/connect`；选中一个**已连接**的 provider 会进入它的账号列表，可以激活、重命名、删除已保存的账号。

不开 TUI 也能做同样的事：

```bash
opencode auth login                          # 不带参数：交互式选 provider
opencode auth login anthropic                # 直接指定 integration ID 或名字
opencode auth login anthropic --method key   # 明确走 API key 录入
opencode auth login openai                   # 不带 --method：有多种方式时会列出来
```

三点先记住：方法 ID 是各 provider 自己定的，别跨厂商照抄；API key 录入和 provider 表单（比如 Azure 资源名、GitHub Enterprise 域名）必须有交互终端；要求粘贴授权码的 OAuth 方式同样要终端。所以这几条命令进不了 CI，CI 里改用环境变量（见下节）。

账号管理命令全集：

| 命令 | 作用 |
|---|---|
| `opencode auth list` | 列出已保存账号和环境连接；加 `--format json` 输出 JSON |
| `opencode auth switch anthropic work` | 按 label 或凭据 ID 切换当前账号 |
| `opencode auth logout anthropic work` | 删除已保存账号 |
| `opencode auth export anthropic > credentials.json` | 导出凭据；`opencode auth import credentials.json` 在另一台机器导入 |

`switch` 和 `logout` 不带参数时会弹出选择器。每次成功的 API key、OAuth、Command 登录都会生成一个账号，**最新的那个自动成为当前账号**。`export` 出来的文件里是密钥，别提交进仓库。

## 四种接入方式

V2 把「凭据怎么进来」归纳成四类：

| 方式 | 行为 | 是否保存 |
|---|---|---|
| API key | 提示输入密钥，存成一个 provider 账号 | 保存 |
| OAuth | 给浏览器 URL、设备码或授权码提示，保存 token，支持时自动刷新 | 保存 |
| Command | 运行 provider 给的认证命令，把标准输出存为 key | 保存 |
| Environment | 从**服务器进程**读受支持的环境变量 | 不保存 |

### 环境变量：CI 的顺路走法

变量要设在**跑模型请求的那个服务器进程**上，不是设在你的终端就完事。一次性私有服务器，启动 standalone 模式时传入：

```bash
ANTHROPIC_API_KEY=sk-ant-... opencode --standalone
```

共享的后台服务器，变量要进它的托管环境。注意 `opencode service set env` 会停掉正在跑的服务，下一条 OpenCode 命令才带着新值把它拉起来：

```bash
opencode service set env ANTHROPIC_API_KEY sk-ant-...
opencode auth list
opencode service unset env ANTHROPIC_API_KEY
```

两条规则：环境连接在 `auth list` 里的类型是 `environment`，它不是账号，`auth logout` 删不掉，断开就 unset 变量；同一 integration 上，**已保存的账号优先于环境连接**。

## 按认证方式分类的接入速查表

| Provider | 认证方式 | 关键动作 |
|---|---|---|
| **OpenAI** | OAuth / API key | Connect **OpenAI**，选 **Sign in with ChatGPT**（ChatGPT Plus / Pro 套餐）或遗留的 **Codex** 登录方式（如 Codex device code）；用量记在套餐上，所以这些模型不显示费用 |
| **Anthropic** | API key 等 | `opencode auth login anthropic --method key`；该 provider 还有别的方式时 `/connect` 会让你选 |
| **GitHub Copilot** | 设备码 OAuth | 选 **GitHub Copilot**，再选 GitHub.com 或 GitHub Enterprise，完成设备码流程 |
| **Amazon Bedrock** | AWS 默认凭证链 | `settings.profile` + `settings.region`，或 `AWS_PROFILE` / `AWS_ACCESS_KEY_ID` 等 |
| **Google Vertex** | ADC + 可解析的 project | `gcloud auth application-default login`，再配 `settings.project` + `settings.location` |
| **Azure** | API key / Microsoft Entra ID（Azure CLI） | `settings.resourceName` 配一次，再 connect |
| **OpenCode Go**（订阅） | API key | Console 订阅，复制 key，`/connect` 选 **OpenCode Go** |
| **OpenCode Console**（按量付费） | API key | Console 充值，复制 key，`/connect` 选按量付费的 provider |
| OpenRouter / xAI / DeepSeek / Mistral / Groq / Google | API key | 目录内置，`/connect` 选中后填 key |
| 目录外的 OpenAI 兼容 / Anthropic 兼容端点、本地模型 | 配置文件 | 在 `providers` 里自定义，见下文 |

两点补充：

- 厂商逐家步骤里，Claude Pro / Max 的订阅 OAuth、Z.AI / Kimi / GLM 这些是 2026-08-27 核实的，本轮 V2 缓存没有逐家覆盖，以 `/connect` 列表和官方目录为准。当时官网注明：Anthropic Pro / Max 的 OAuth 用法不是 Anthropic 官方支持的用法。
- GitHub Copilot 的账号需要有 Copilot Chat 权限。GitHub 报没有权益时，注册 Copilot Free 或让组织分配一个席位，然后重新 connect。登录后以及当前 Copilot 账号变化时，OpenCode 会重新拉取账号的模型列表。GitHub Enterprise 按提示填部署 URL 或域名（如 `company.ghe.com`）。

## 自定义 provider

API 不在目录里时才需要自己定义。官方示例把凭据、运行时包、端点和第一个模型写在一起：

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "acme": {
      "name": "Acme",
      "env": ["ACME_API_KEY"],
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "https://llm.acme.example/v1"
      },
      "models": {
        "qwen3-coder": {
          "name": "Qwen 3 Coder"
        }
      }
    }
  }
}
```

`providers` 对象的键就是 provider ID，模型引用里用的就是它：`acme/qwen3-coder`。

### provider 字段全表

| 字段 | 类型 | 默认值 | 取值 | 何时用 |
|---|---|---|---|---|
| `name` | string | 无 | 任意显示名 | UI 里想显示别的名字 |
| `env` | string[] | 无 | 环境变量名，**有序** | 不走 `/connect`，从服务器进程读凭据 |
| `package` | string | 无 | `@opencode/ai/providers/*`、npm 包名、`file://` 绝对 URL | 选与端点协议匹配的运行时 |
| `canonical` | string | 无 | 内置 provider ID | 想继承某个内置 provider 的目录默认值 |
| `compatibility` | object | 无 | 取值见 Models 页 | 该 provider 所有模型共有的 API 怪癖 |
| `settings` | object | 无 | OpenCode 控制项 + 传给运行时包的 JSON 选项 | 端点、超时、压缩、云厂商参数 |
| `headers` | object | 无 | 值必须是字符串 | 网关租户头、鉴权头 |
| `body` | object | 无 | JSON 字段 | 每个请求体都要合并的字段 |
| `models` | object | 无 | 以 OpenCode 模型 ID 为键 | 增加或覆盖模型 |

`settings` 是**跟包走的**：一个字段只有在所选 `package` 支持时才有效，填了没反应先查包对不对。

### 三种常见写法

Anthropic 兼容端点（协议是 Anthropic Messages 的网关或自托管服务），换包即可：

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "my-anthropic": {
      "name": "My Anthropic Gateway",
      "env": ["MY_ANTHROPIC_API_KEY"],
      "package": "@opencode/ai/providers/anthropic-compatible",
      "settings": { "baseURL": "https://llm.example.com" },
      "models": {
        "my-model": {
          "modelID": "upstream-model-id",
          "name": "My Model",
          "limit": { "context": 131072, "output": 8192 }
        }
      }
    }
  }
}
```

本地 Ollama，走 OpenAI 兼容包，`baseURL` 指向本机服务（Ollama 的地址是 2026-08-27 核实的，本轮未复验）：

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "ollama": {
      "name": "Ollama (local)",
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": { "baseURL": "http://localhost:11434/v1" },
      "models": {
        "local-coder": {
          "name": "Local Coder",
          "limit": { "context": 131072, "output": 8192 }
        }
      }
    }
  }
}
```

`limit` 里的数字是示例，换成你模型的实际窗口。`limit` 在 V2 里管上下文、输入、输出三类上限；子键 `context` / `output` 沿用 2026-08-27 核实的写法，输入上限的键名以 Models 页为准。

vLLM、LM Studio、llama.cpp 这类本地服务同理，区别只在 `baseURL`：

| 本地服务 | `baseURL` |
|---|---|
| Ollama | `http://localhost:11434/v1` |
| LM Studio | `http://127.0.0.1:1234/v1` |
| llama.cpp | `http://127.0.0.1:8080/v1` |
| vLLM | `http://<主机>:<端口>/v1`，端口由你的启动参数决定，本文不给默认值 |

前三行是 2026-08-27 核实的值，三者端口不互通。为什么自定义 provider 要手填 `limit`：目录里的模型上限来自 models.dev，目录外没有条目可继承，不填 OpenCode 就不知道剩余上下文，会过早压缩或截断。Ollama 还有两个当时核实的提示：默认上下文窗口小，把 `num_ctx` 提到 16k–32k 再跑 agent 任务；新版 Ollama 能为 OpenCode 自动完成自身配置（这是 V1 时代的说法，生成的配置格式以当前官方为准）。

### 目录 provider 走代理：只覆盖端点

想让自己已连接的 catalog provider 经过代理或兼容端点，只覆盖 `settings.baseURL`，它原有的包、模型、连接都照旧生效：

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "anthropic": {
      "settings": {
        "baseURL": "https://llm-proxy.example.com/anthropic"
      }
    }
  }
}
```

### 请求头与请求体

`headers` 加 HTTP 头，`body` 是合并进**每个**请求体的 JSON 字段：

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "openai": {
      "headers": { "X-Gateway-Tenant": "engineering" },
      "body": { "metadata": { "application": "opencode" } }
    }
  }
}
```

只有一部分流量需要特殊处理时，这两个字段也能设在模型或 variant 上：

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "openai": {
      "models": {
        "gpt-6.1-sol": {
          "headers": { "X-Model-Tier": "coding" },
          "variants": [
            { "id": "batch", "body": { "service_tier": "flex" } }
          ]
        }
      }
    }
  }
}
```

### 超时

| 设置 | 默认值 | 含义 |
|---|---|---|
| `settings.headerTimeout` | 5 分钟（300000 ms） | 等响应头的最长时间 |
| `settings.chunkTimeout` | 15 分钟（900000 ms） | 流式响应两个 chunk 之间的最长时间；WebSocket 传输下改为帧间隔，默认 30 分钟 |
| `settings.timeout` | 无 | 从发出到响应完成的整体上限 |

`headerTimeout` 和 `chunkTimeout` 填毫秒数，填 `false` 表示关掉；`timeout` 填毫秒数。**三者只作用于 provider 级**，按模型或 variant 设无效。

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "anthropic": {
      "settings": { "headerTimeout": 600000, "chunkTimeout": false }
    }
  }
}
```

超过任一上限，请求以 transport error 失败；超时的请求 OpenCode 最多重试 3 次才放弃。本地大模型首 token 慢，先调这里。

### 请求体压缩

`settings.encoding` 可设在 provider、模型或 variant 上，最具体的值胜出：

| 取值 | 效果 |
|---|---|
| `"zstd"` | zstd 压缩请求体 |
| `"gzip"` | gzip 压缩请求体 |
| `"none"` | 明文 JSON |

只开端点能解码的压缩，官方明说**多数 provider 和网关拒绝压缩请求体**。OpenAI 在 ChatGPT 登录且没有自定义 `baseURL` 时默认 `"zstd"`，用 API key 则发明文 JSON。WebSocket 消息不受影响。

### 运行时包清单

`package` 选的是与 provider 通信的运行时。实现 OpenAI 请求格式的 API 用兼容运行时。V2 原生包如下（按族分组）：

| 族 | 原生包 |
|---|---|
| OpenAI | `@opencode/ai/providers/openai`、`@opencode/ai/providers/openai/chat`、`@opencode/ai/providers/openai/responses` |
| OpenAI 兼容 | `@opencode/ai/providers/openai-compatible`、`@opencode/ai/providers/openai-compatible/responses` |
| Anthropic | `@opencode/ai/providers/anthropic`、`@opencode/ai/providers/anthropic-compatible` |
| Google | `@opencode/ai/providers/google` |
| Google Vertex | `@opencode/ai/providers/google-vertex`、`@opencode/ai/providers/google-vertex/gemini`、`@opencode/ai/providers/google-vertex/chat`、`@opencode/ai/providers/google-vertex/responses`、`@opencode/ai/providers/google-vertex/messages` |
| Azure | `@opencode/ai/providers/azure`、`@opencode/ai/providers/azure/chat`、`@opencode/ai/providers/azure/responses` |
| Amazon Bedrock | `@opencode/ai/providers/amazon-bedrock`、`@opencode/ai/providers/amazon-bedrock/mantle`、`@opencode/ai/providers/amazon-bedrock/mantle/chat`、`@opencode/ai/providers/amazon-bedrock/mantle/messages`、`@opencode/ai/providers/amazon-bedrock/mantle/responses` |
| 其他 | `@opencode/ai/providers/openrouter`、`@opencode/ai/providers/xai` |

也能用 npm 包或指向本地包的 `file://` 绝对 URL：

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "acme": {
      "package": "@acme/opencode-provider",
      "models": { "acme-coder": {} }
    }
  }
}
```

别把它们和后文 Console 表里的 `@ai-sdk/*` 混了：那套包名是给你自己写的应用直连端点用的，不是 `package` 的取值。

## models 配置字段全表

`models` 是「增加或覆盖」：键是 **OpenCode 用的模型 ID**，`modelID` 才是**发给 provider 的 ID**。给模型起个别名就这么来：

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "model": "openai/coding",
  "providers": {
    "openai": {
      "models": {
        "coding": {
          "modelID": "gpt-6.1-sol",
          "name": "GPT-6.1 Sol Coding"
        }
      }
    }
  }
}
```

| 字段 | 类型 | 默认值 | 取值 | 何时用 |
|---|---|---|---|---|
| `modelID` | string | 同键名 | 模型或部署 ID | 上游 ID 与你想用的引用名不同（如 Azure 微调模型、部署名） |
| `name` | string | 无 | 显示名 | UI 里换个叫法 |
| `family` | string | 无 | 模型族 | 把同系列模型归到一组 |
| `type` | string | `chat` | `chat`、`image`、`decision` 等 | 非对话模型必须标；只有 `chat` 会出现在会话里 |
| `releaseDate` | string | 无 | `YYYY-MM-DD` 或 `YYYY-MM` | 标发布日期 |
| `package` | string | 继承 provider | 同 provider 的 `package` | 这一个模型要走别的协议 |
| `settings` | object | 无 | 模型级控制项与包的 JSON 设置 | 单模型的参数覆盖 |
| `headers` | object | 无 | 字符串值 | 单模型加头 |
| `body` | object | 无 | JSON 字段 | 单模型加请求体字段 |
| `capabilities` | object | 无 | 工具支持、接受的输入输出媒体类型、温度支持、推理控制 | 目录外模型的声明；子键以 Models 页为准 |
| `compatibility` | object | 继承 provider | 取值见 Models 页 | 覆盖该模型的 API 怪癖 |
| `variants` | array | 无 | 带 `id`，各自可有 `settings`、`headers`、`body` | 同一模型要多套请求参数 |
| `cost` | object | 无 | 输入、输出、可选的缓存价，每百万 token | 让用量统计算出钱 |
| `limit` | object | 无 | 上下文、输入、输出上限 | 目录外模型必填 |
| `disabled` | boolean | 不填即不出局 | `true` 时从可选列表移除 | 收团队能选的模型 |

收敛可选模型范围，V2 文档给的模型级手段是 `disabled`：

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "anthropic": {
      "models": {
        "claude-haiku-4-5": { "disabled": true }
      }
    }
  }
}
```

`capabilities`、`compatibility`、`cost` 的子键本轮缓存没有展开，照 Models 页写。

## 企业云三家：Azure / Bedrock / Vertex

### Azure OpenAI

标准目录端点除了凭据还要**资源名**。`settings.resourceName` 配一次，之后 connect 一个 API key，或直接用 Azure CLI 的 Microsoft Entra ID 会话：

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "azure": {
      "settings": { "resourceName": "my-models" }
    }
  }
}
```

资源名在 Azure 门户或 Microsoft Foundry 里找，也是端点 `https://my-models.openai.azure.com/`、`https://my-models.services.ai.azure.com/` 的第一段。查法：

```bash
az cognitiveservices account list \
  --query "[].{name:name,resourceGroup:resourceGroup}" \
  --output table
```

用 Entra ID：装好 Azure CLI，`az login`，连接 Azure 时选 **Microsoft Entra ID (Azure CLI)**。资源名在配置和环境里都没有时，连接过程中会问你；**随连接保存的资源名优先于配置**，要改就重新 connect。CLI 连接用的是 Azure CLI 当前选中的账号，跨租户或订阅要把两者都显式选好：

```bash
az login --tenant TENANT_ID
az account set --subscription NAME_OR_ID
```

不写配置也行：`AZURE_RESOURCE_NAME` 把资源名提供给 OpenCode 服务器，旧的 `AZURE_COGNITIVE_SERVICES_RESOURCE_NAME` 也能用。

部署（deployment）是 Azure 的硬约束，这一节最容易漏：

- Azure 只通过部署提供模型，所以 OpenCode 列出的是你资源下的部署，而不是整个 Azure 目录。
- 清单在启动后、connect 后、切换账号后在后台加载。**后加的部署要重启 OpenCode 或重新 connect 才会出现。**
- 清单没加载完或加载失败时，整个目录仍可用；同一连接重载失败，保留上一份完整清单；切换账号绝不显示上一个账号的清单，新账号从整个目录开始。
- 部署继承它所用目录模型的限制、成本和能力。
- 部署名就是模型 ID，统一小写（Azure 对名字不区分大小写），如 `azure/gpt-production`；按模型名命名的部署（如 `gpt-6-luna`）保留目录 ID。别的部署增删，这些 ID 保持稳定。
- 用 Azure CLI 时，OpenCode 通过 Azure 管理 API 列部署，需要对资源的读权限；失败时，以及始终用 API key 时，改用资源的旧版部署清单。自定义 `settings.baseURL` 时保留目录。

部署的模型不在目录里（如微调模型），或想自己把模型 ID 映射到部署，就显式配置。这类部署 OpenCode 会打一条点名的警告，显式配置的模型始终保留：

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "azure": {
      "models": {
        "gpt-6-luna": { "modelID": "gpt-production" }
      }
    }
  }
}
```

身份需要一个角色：Azure OpenAI 模型用 **Cognitive Services OpenAI User**，其他 Foundry 模型用 **Cognitive Services User**。请求用了错误租户的 token，带租户重新登录。

### Amazon Bedrock

Bedrock 走 AWS 默认凭证链。命名 profile 是最省心的持久配置，OpenCode 也认 access-key 环境、web identity 和容器凭证：

```bash
aws configure sso --profile work
aws sso login --profile work
```

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "amazon-bedrock": {
      "settings": { "profile": "work", "region": "us-west-2" }
    }
  }
}
```

激活条件记牢：配了 `profile`、`AWS_PROFILE`、`AWS_ACCESS_KEY_ID`、web identity token file 或容器凭证 URI 之一，provider 才激活；**只给 region 不激活**。region 不写时依次取 `AWS_REGION`、`AWS_DEFAULT_REGION`，最后是 `us-east-1`。私有或 VPC 端点设 `baseURL`，profile 和 region 保持不变：

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "amazon-bedrock": {
      "settings": {
        "profile": "work",
        "region": "us-west-2",
        "baseURL": "https://bedrock-runtime.vpce.example.com"
      }
    }
  }
}
```

Bedrock API key 用 `AWS_BEARER_TOKEN_BEDROCK`。其余 AWS 变量只喂给 SigV4 签名，不会存成 OpenCode 的 API key 账号，所以 `auth list` 里看不到它们是正常的。

### Google Vertex

Vertex 用 Application Default Credentials（ADC），而且**先有 project，模型才会出现**：

```bash
gcloud auth application-default login
```

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "providers": {
    "google-vertex": {
      "settings": { "project": "my-project", "location": "us-central1" }
    }
  }
}
```

project 也可以从环境变量解析，顺序是 `GOOGLE_VERTEX_PROJECT` → `GOOGLE_CLOUD_PROJECT` → `GCP_PROJECT` → `GCLOUD_PROJECT`。location 取 `GOOGLE_VERTEX_LOCATION` → `GOOGLE_CLOUD_LOCATION` → `VERTEX_LOCATION`，默认 `us-central1`：

```bash
GOOGLE_CLOUD_PROJECT=my-project GOOGLE_VERTEX_LOCATION=europe-west4 opencode --standalone
```

服务账号走同一条 ADC 路径：`GOOGLE_APPLICATION_CREDENTIALS` 指向服务账号 JSON，**project 仍然要给**：

```bash
GOOGLE_APPLICATION_CREDENTIALS=/secure/vertex.json \
GOOGLE_CLOUD_PROJECT=my-project \
opencode --standalone
```

Gemini、Anthropic 和 OpenAI 兼容的 Vertex 目录模型，V2 统一用 `google-vertex` 这一个 provider ID；旧的 `google-vertex-anthropic` 在 V2 里不可用。

## ChatGPT 订阅登录的上下文上限

用 ChatGPT 套餐登录时，OpenCode 默认把这些模型的上下文窗口**压到真实上限以下**，数值按 OpenCode 官方文档的说法与 Codex 的默认值对齐（Codex 的 Models 页写的默认值是 GPT-6.1 Sol、GPT-6.2 Sol 500,000，GPT-6.2 Astra 272,000），这样套餐额度的消耗速度和 OpenAI 其他产品相近：

| 模型 | 输入上限 |
|---|---|
| GPT-6.1 Sol 及更新的模型 | 500,000 |
| 更早的模型 | 272,000 |

不想要这个上限，关掉对应的内置插件。`-` 前缀表示关闭某个内置插件，其余插件照常启用：

```jsonc title="opencode.jsonc"
{
  "plugins": ["-opencode.provider.openai-context-caps"]
}
```

## 凭据存在哪、怎么排查

已保存的 API key 和 OAuth token 存在**服务器的 SQLite 数据库**里。打印本地服务器的数据库路径：

```bash
opencode debug paths db
```

常规发布版的路径是 `~/.local/share/opencode/opencode.db`；`XDG_DATA_HOME`、发布通道和 `OPENCODE_DB` 都会改变它。**别直接改数据库管理凭据**，用 `/connect` 或 `auth` 命令。V2 在数据库迁移时会导入 OpenCode 数据目录里旧 `auth.json` 中受支持的凭据，之后新增和更新的凭据只进 SQLite，不再写回那个文件。

排查顺序：

1. `opencode auth list`：看账号在不在、当前激活的是哪个、有没有 `environment` 类型的连接。
2. 账号在却不生效：同一 integration 上环境变量被已保存账号盖住，先确认激活的账号是不是你以为的那个。
3. 改了环境变量没变化：共享后台服务器要 `opencode service set env`，它会重启服务。
4. 配置写了对不上：`opencode debug config` 列出配置来源，确认你改的那份真的被加载了。

## Console 与 Go 的定位

两者都是官方托管、**完全可选**的 provider，用法和其他 provider 没区别。

| | OpenCode Console（按量付费） | OpenCode Go（订阅） |
|---|---|---|
| 计费 | 充值额度，按请求计费 | Go 每月 $10；Go Plus 每月 $40；Go Teams 每人每月 $20，至少 2 人 |
| 模型来源 | OpenCode 团队测试验证过的模型列表 | OpenCode 团队测试过的编码模型 |
| 接入 | Console 登录、加账单信息和额度、复制 key，`/connect` 选按量付费的 provider | Console 订阅、复制 key，`/connect` 选 **OpenCode Go** |
| 模型引用 | `/models` 里选 | `opencode-go/<model-id>`，如 `opencode-go/kimi-k3` |

Go 的几条规则值得单列，因为它们直接决定「值不值」：

- 用量：你用的付费模型**共享一份额度**；Go Teams 是每个成员各一份，每个模型比 Go 高 $5/月。5 小时限额是月额度的 20%，窗口从第一次使用算起；周限额是月额度的 50%，周一 00:00 UTC 重置；月额度随新付费周期重置。换模型也是从同一份额度里扣。算例：限额 $15 的模型用掉 $1.50 是月额度的 10%，限额 $60 的模型用掉 $6 同样是 10%。
- 覆盖范围：Go 和 Go Plus 覆盖订阅者本人和 workspace 的 API key；邀请来的其他成员用免费模型或 workspace 余额，要人均额度就升 Go Teams。服务账号不在 Go Teams 覆盖内。
- 超额：有余额时可在 Go 页打开 **Extra Usage**，到限额后回落到按量付费余额；Go Teams 默认打开。
- 隐私：默认屏蔽会用请求数据训练的付费端点，允许区域是欧洲和美国。未保存隐私设置的 workspace 对来自中国的请求也允许 Global。在 Settings › Privacy 里，DeepSeek V4.1 Flash / V4 Pro 和 LongCat 2.5 要把 Regions 选成 Global。Beam Free 在中国大陆和港澳等地区不可用。
- 直接调 API：端点 `https://opencode.ai/inference/go`。客户端要发典型的编码 agent 流量、带自己的 user agent（如 `my-coding-agent/1.0`）、每个对话带稳定的 `x-opencode-session`。

```bash
curl https://opencode.ai/inference/go/v1/models
curl https://opencode.ai/inference/go/v1/usage -H "Authorization: Bearer <token>"
```

`usage` 返回 `rolling`、`weekly`、`monthly` 三个计量器，各有 `status`（`ok` 或 `rate-limited`）、`percent`（0 到 100）和 `resetsAt`（ISO 8601）。无有效 key 返回 401，Go 不覆盖的 key 返回 403。

Console 的模型也能脱离 OpenCode 直接调用，但**免费档对话模型必须在 OpenCode 里用**，其他客户端用付费模型或 Go。每个模型标的是它的原生 API，所有文本模型也能走其他 API（Console 做转换）：

| 端点 | AI SDK 包 | 示例模型 ID |
|---|---|---|
| `https://opencode.ai/inference/openai/v1/responses` | `@ai-sdk/openai` | `gpt-6.2-astra`、`gpt-6.1-sol`、`gpt-5-codex` |
| `https://opencode.ai/inference/anthropic/v1/messages` | `@ai-sdk/anthropic` | `claude-opus-5-5`、`claude-sonnet-5-5`、`claude-haiku-4-5` |
| `https://opencode.ai/inference/google/v1beta/models/<model>` | `@ai-sdk/google` | `gemini-4-neon`、`gemini-3.8-flash` |
| `https://opencode.ai/inference/openai/v1/chat/completions` | `@ai-sdk/openai-compatible` | `qwen3.8-max`、`deepseek-v4-pro`、`minimax-m3`、`glm-5.3`、`kimi-k3` |
| `https://opencode.ai/inference/systemone/v1/systemone` | 无 | `gpt-6-luna-decision`、`gemini-decision-1` |

模型列表随时会变，以 Console 当期为准。

企业侧还有第三种用法：workspace 管理员在 Console 的 **Providers** 页接入公司已付费的账号（Anthropic、OpenAI、AWS Bedrock 等），Console 保存凭据并经它的网关转发，成员跑 `/connect` 选 workspace 后就能用，**全程看不到 provider key**。细节（云厂商要填什么、Send identity、预算）见 [21-Console与企业版](./21-Console与企业版.md)。

## V1 → V2 写法对照

从 V1 升级，先对这张表改配置：

| V1（2026-08-27 核实） | V2（2026-11-24 复核） |
|---|---|
| `provider.<id>.npm` | `providers.<id>.package`，取值 `@opencode/ai/providers/*` |
| `provider.<id>.options.baseURL` | `providers.<id>.settings.baseURL` |
| `provider.<id>.options.apiKey`，配 `{env:VAR}` / `{file:path}` | `providers.<id>.env`（环境变量名数组），或 `/connect`、`auth login`；`{env:}` / `{file:}` 写法本轮 V2 缓存未出现 |
| `provider.<id>.options.headers` | `providers.<id>.headers` |
| `models.<id>.id`、`models.<id>.options` | `models.<id>.modelID`、`settings`、`body` |
| `provider.amazon-bedrock.options.endpoint` | `providers.amazon-bedrock.settings.baseURL` |
| Vertex 默认 location `global`，变量 `VERTEX_LOCATION` | 默认 `us-central1`；变量顺序 `GOOGLE_VERTEX_LOCATION` → `GOOGLE_CLOUD_LOCATION` → `VERTEX_LOCATION` |
| provider ID `google-vertex-anthropic` | V2 不可用，统一 `google-vertex` |
| 凭据在 `~/.local/share/opencode/auth.json` | SQLite，`opencode debug paths db` 查路径 |
| OpenCode Zen | Console（按量付费）与 Go（订阅） |
| `whitelist` / `blacklist`、`disabled_providers` / `enabled_providers`、`small_model`、Cerebras 专用包 | 两个 provider 过滤和 `small_model` 有去处（官方 Migrate from V1 页）：`enabled_providers` 变成「默认拒绝，列出的放行」的 provider 策略，`disabled_providers` 变成对列出项的拒绝策略，原生写法是 `provider.use`；`small_model` 变成内置 `title` agent 的 `model`，原生写法 `agents.title.model`；这几项保留 V1 写法也能加载。`whitelist` / `blacklist` 被接受但不生效，V2 会告警；要让单个模型不可选，用模型级的 `disabled`。Cerebras 专用包在 V2 文档里没有出现，以官方 Providers 页为准 |

## 怎么选（我的建议）

主力干活用 Anthropic / OpenAI 直连，或 Console / Go 省去选型试错；想省钱用 DeepSeek / Kimi / GLM；要离线用 Ollama 本地；内网统一鉴权走企业网关（Bedrock / Vertex / Cloudflare AI Gateway）。原则：**先让一家 provider 跑通全流程，再按场景加第二家做分流，别一上来配五家**——出问题都不知道是谁的锅。

## 决策指引

| 场景 | 这样做 | 别这样 |
|---|---|---|
| 目录里的厂商，自己有账号 | `/connect` 或 `opencode auth login` | 手写整段 `providers`，目录已带模型和上限 |
| 目录厂商，但必须走公司代理 | 只覆盖 `settings.baseURL` | 换 provider ID 另起一个 |
| 目录外，OpenAI 请求格式 | `@opencode/ai/providers/openai-compatible` | 硬套某个内置 provider 的 ID |
| 目录外，Anthropic Messages 协议 | `@opencode/ai/providers/anthropic-compatible` | 用 `openai-compatible`，协议对不上 |
| 本地模型 | 自定义 provider，手填 `limit` | 指望 models.dev 补上限 |
| CI / 无人值守 | Environment 方式 + `--standalone` | `auth login`，它要交互终端 |
| 多账号 | `opencode auth switch` | 手改 SQLite |
| 只要一部分流量带特殊头或字段 | 设在模型或 variant 上 | 全 provider 加 |
| 团队共享密钥 | Console workspace 的 Providers | 把 key 群发 |

## 踩坑

- **配置写了没反应**：还在用 V1 的 `provider`（单数）、`npm`、`options.apiKey`。V2 是 `providers`、`package`、`env` 数组、`settings`。先照上面对照表改。
- **某个字段设了不生效**：`settings` 跟包走，所选 `package` 不支持就没有效果。先确认包与端点协议匹配。
- **模型 404**：`models` 的键是 OpenCode 内部 ID，发给上游的是 `modelID`。键可以随便起，`modelID` 必须是上游真实 ID 或部署名。
- **调了超时没用**：`headerTimeout` / `chunkTimeout` / `timeout` 只在 provider 级生效，设在模型或 variant 上不算数。
- **网关返回 400**：手动开了 `encoding: "zstd"` 或 `"gzip"`，而端点不解压。改回 `"none"`。
- **请求挂很久后报 transport error**：超过 `headerTimeout`（默认 5 分钟）或 `chunkTimeout`（默认 15 分钟），且已重试 3 次。慢端点调大毫秒数或设 `false`。
- **ChatGPT 登录的模型上下文比标称小**：默认上限插件在起作用，见上文关闭方法。
- **`auth logout` 删不掉环境变量接入**：`environment` 连接不是账号。unset 变量即可。
- **环境变量 key 不生效或改了不变**：共享后台服务器要 `opencode service set env`，且同一 integration 上已保存账号优先。
- **Bedrock 配了 region 还是不出现**：只给 region 不激活，补 `profile` 或 `AWS_ACCESS_KEY_ID` 等凭证之一。
- **Vertex 模型不出来**：缺 project；或还在用 `google-vertex-anthropic`。
- **Azure 新建的部署不在列表里**：清单后台加载，重启或重新 connect。
- **本地模型连不上**：先查端口，Ollama 11434、LM Studio 1234、llama.cpp 8080，三者不互通。

## 参考来源

- [OpenCode Providers](https://opencode.ai/docs/providers/)，2026-11-24 复核
- [OpenCode Provider accounts（CLI）](https://opencode.ai/docs/cli/providers)，2026-11-24 复核
- [OpenCode Go](https://opencode.ai/docs/console/go)，2026-11-24 复核
- [OpenCode Console models](https://opencode.ai/docs/console/models)，2026-11-24 复核
- [OpenCode Console providers](https://opencode.ai/docs/console/providers)，2026-11-24 复核
- [Models.dev](https://models.dev)，2026-11-24 复核

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
