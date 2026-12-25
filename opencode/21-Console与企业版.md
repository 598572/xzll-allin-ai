# OpenCode Console 与企业版：一个网关，管住模型、人和策略

> 对照 OpenCode 官方文档 Console 组的 models、providers、websearch、go、members、sso、scim、budgets、billing 各页（https://opencode.ai/docs/console/）、Enterprise 页（https://opencode.ai/docs/enterprise）、Policies 页（https://opencode.ai/docs/policies）核实，核实日期 **2026-11-24**；版本以官方为准。

> 2026-11-26 增补讲解；Harnesses 总览页与 Claude Code、Codex、Hermes、Pi、Raycast 五个接入页、Console API 概览页、Workspaces 页补核，决策模型与嵌入模型的 curl 示例按官方 Models 页补回。

OpenCode 不绑定任何 provider，Console 是官方自己开的那个，官方的定义只有一句：an AI gateway that gives you access to these models。它在 OpenCode 里和别的 provider 地位相同，官方也反复说明它是可选的。

Console 做的事不少，钱付给谁各不相同：

| 能力 | 钱付给谁 | 怎么计费 |
| --- | --- | --- |
| 模型目录 | OpenCode，从预存额度里扣 | 按请求、按 token |
| 自带 provider | 原 provider | Console 不扣额度，只记账 |
| OpenCode Go 订阅 | OpenCode | 包月，含用量额度 |
| Web search | OpenCode | 每次成功的搜索 $0.01 |

Console 本身免费，不限人数，没有席位费；团队共用一份预存额度，在它之上管人、管预算、管策略。

## 1 Console 是什么

模型很多，适合当编码 agent 的没几个；同一个模型经不同 provider 转一手，表现也可能不同。官方做目录的办法是三步：挑一批模型并与它们的团队谈清楚怎么跑；与 provider 确认模型被正确提供；对每个「模型 + provider」组合做基准测试。

四条目标：给编码 agent 做基准测试，选最好的组合；只给最高质量的选项，不降级性能，也不路由到更便宜的 provider；按成本价卖，降价直接传导，加价只覆盖支付手续费；不锁定，Console 能配任何编码 agent，OpenCode 也能配任何别的 provider。

连了之后，它在 OpenCode 里也只是一个 provider：按量付费的模型前缀是 `opencode/`，订阅制的是 `opencode-go/`。所以 [Provider](./04-Provider.md) 里讲的模型选择和配置写法，这里原样适用。

承载这一切的是工作区。一个工作区装下 Console 里的所有东西：成员、额度、预算、provider、策略、服务账号，用量和账单都按工作区记。注册时自动建一个叫 **Personal** 的工作区，你是它唯一的成员和 owner。不需要团队也能用：额度、自带 provider、预算、Go 都可以一个人用，要拉人再邀请。

官方给的上手四步：

1. 登录 Console。
2. 三选一：订阅 Go、充额度，或者接自己的 provider。
3. 在 OpenCode 里跑 `/connect`，选工作区。
4. 需要的话再邀请团队。

第 3 步之后，OpenCode 用的就是这个工作区的模型、策略和预算。工作区的策略对连上来的每个 OpenCode 客户端生效，大约一分钟内到位，压过成员自己的用户级和项目级配置；托管偏好和系统配置文件仍然压过工作区，见第 9 节。

## 2 模型目录：按量付费

### 2.1 接入

登录 Console（https://opencode.ai/console），填账单信息、充额度，复制 API key；在 TUI 里跑 `/connect`，选 OpenCode 的按量付费 provider，粘贴 key；跑 `/models` 选模型。想在配置里写死，前缀是 `opencode/`：

```jsonc title="opencode.jsonc"
{
  "$schema": "https://opencode.ai/config.json",
  "model": "opencode/gpt-6.1-sol",
}
```

完整列表和元数据不用翻网页：`curl https://opencode.ai/inference/v1/models`。

Models 页的这条示例没带认证头，Console API 概览页的示例则带着 key：

```bash
curl --fail-with-body "https://opencode.ai/inference/v1/models" \
  --header "Authorization: Bearer oc_sk_..."
```

Console API 一共三类入口：

| API | 端点 |
| --- | --- |
| Models | `https://opencode.ai/console/api/v1/models` |
| Inference | `https://opencode.ai/inference/...` |
| Providers | `https://opencode.ai/inference/custom/...` |

它们和 [Server 与 API](./20-Server与API.md) 讲的本地 server 是两套东西：本地 server 管你自己机器上的会话，这里的接口管的是调模型，以及工作区里接进来的 provider。Models 页还提了一句：模型列表 API 的文档里有响应的每个字段，另有一份 Console 的列表，把你的工作区接进来的 provider 也包含在内。

### 2.2 四类模型，各自的端点

下面这张表解决的问题是：绕开 OpenCode 直接调模型时，请求发到哪个地址、配哪个 SDK 包。前四行是文本模型，按各自原生的协议分；后三行不是对话模型，放到第 3 节单独讲。

| 类别（模型 ID 举例） | 原生端点 | AI SDK 包 |
| --- | --- | --- |
| 文本，走 OpenAI Responses（`gpt-6.2-astra`、`gpt-6.1-sol`） | `https://opencode.ai/inference/openai/v1/responses` | `@ai-sdk/openai` |
| 文本，走 Anthropic Messages（`claude-opus-5-5`） | `https://opencode.ai/inference/anthropic/v1/messages` | `@ai-sdk/anthropic` |
| 文本，走 Google Generative AI（`gemini-4-neon`） | `https://opencode.ai/inference/google/v1beta/models/<模型名>` | `@ai-sdk/google` |
| 文本，走 OpenAI Chat Completions（`qwen3.8-max`、`kimi-k3`） | `https://opencode.ai/inference/openai/v1/chat/completions` | `@ai-sdk/openai-compatible` |
| 决策（`jev-1.14`、`gpt-6-luna-decision`） | `https://opencode.ai/inference/systemone/v1/systemone` | 无 |
| 图像（`gpt-image-2.5-sunburst`） | `https://opencode.ai/inference/openai/v1/images/generations` | `@ai-sdk/openai` |
| 嵌入（`text-embedding-3-small`） | `https://opencode.ai/inference/openai/v1/embeddings` | `@ai-sdk/openai-compatible` |

四条规则：

- 每个模型按原生 API 列出，但**每个文本模型都能走其它 API**，由 Console 做协议翻译。全套 Base URL 在官方 Harnesses 页。
- 免费档的对话模型只能在 OpenCode 里用；别的客户端用付费模型或 Go。
- 图像和嵌入模型不是对话模型，不出现在 `/models` 里，`opencode/<model-id>` 也选不中。Go 和免费档不含嵌入模型。
- 用量记录里冒出来的 Haiku、Nano、Flash，是 OpenCode 在给会话生成标题。

「协议翻译」值得多说一句，它决定了你写客户端的自由度。按量付费和 Go 是两个 Base URL，后面接你的 harness 本来就会说的那种协议的路径：

| 计划 | Base URL |
| --- | --- |
| 按量付费 | `https://opencode.ai/inference` |
| Go | `https://opencode.ai/inference/go` |

| 协议 | 路径 |
| --- | --- |
| OpenAI Responses | `/openai/v1/responses` |
| OpenAI Chat Completions | `/openai/v1/chat/completions` |
| Anthropic Messages | `/anthropic/v1/messages` |
| Gemini | `/google/v1beta/models/<model>:generateContent` |

四种协议都能调每一个付费和 Go 的文本模型：模型本身会说这种协议，Console 就把请求发给它的原生端点；不会，就由 Console 翻译。比如 Go 的模型走 Chat Completions，地址是 `https://opencode.ai/inference/go/openai/v1/chat/completions`。所以选协议只看你的客户端会说什么，不用看模型。

翻译只管文本模型。免费档的对话模型，别的客户端拿到的是 HTTP `403`，有 Console key 也一样；图像和嵌入模型只能用 Console key 调各自的原生 API。

### 2.3 定价

下面这张表解决的问题是：同样跑 100 万 token，不同模型、不同上下文长度、命中缓存与否，各花多少钱。编码 agent 一轮轮发请求，前面出现过的内容会反复带上，所以缓存读这一栏别跳过。

文本模型按量付费，价格以每 100 万 token 计，分输入、输出、缓存读、缓存写四栏（美元）：

| 模型 | 输入 | 输出 | 缓存读 | 缓存写 |
| --- | --- | --- | --- | --- |
| GPT 6.2 Astra（不超过 272K token） | $8.00 | $40.00 | $0.40 | $10.00 |
| GPT 6.2 Astra（超过 272K token） | $16.00 | $60.00 | $0.80 | $20.00 |
| GPT 6 Luna（不超过 272K token） | $0.10 | $0.50 | $0.01 | $0.125 |
| Claude Opus 5.5 | $4.00 | $20.00 | $0.20 | $5.00 |
| Claude Haiku 5.5（不超过 100K token） | $0.10 | $0.50 | $0.01 | $0.125 |
| Claude Haiku 5.5（超过 100K token） | $0.50 | $2.50 | $0.05 | $0.625 |

三件事容易漏：

- **上下文越长越贵，而且不是统一翻倍。** 不少模型按上下文大小分档：GPT 6.2 Astra 超过 272K 后输入价翻倍，Claude Haiku 5.5 超过 100K 后输入价涨到 5 倍。
- **折扣有截止日。** Gemini 4 Carbon、Gemini 4 Argon 的五折到 2026-11-30；Gemini 3.8、3.7、3.6 Flash 的五折到 2026-12-31。
- **充值有手续费。** 每笔加 4.6% + $0.31。

算一例。用 GPT 6 Luna（不超过 272K token）跑一轮：输入 20 万 token，其中 15 万命中缓存读，输出 5 千 token。

```text
未命中缓存的输入   5 万 × $0.10 / 100 万 = $0.0050
缓存读            15 万 × $0.01 / 100 万 = $0.0015
输出             0.5 万 × $0.50 / 100 万 = $0.0025
合计                                   = $0.0090
```

图像模型按张计（GPT Image 2.5 Sunburst 是 $1.00 / 张，另加每 100 万输入 / 输出 token $8 / $30），嵌入模型只收输入 token（`text-embedding-3-small` 是 $0.02 / 100 万）。

缓存写比未命中的输入贵，三个模型的对比能看出幅度：GPT 6 Luna 是 $0.125 对 $0.10，GPT 6.2 Astra 是 $10.00 对 $8.00，Claude Opus 5.5 是 $5.00 对 $4.00。一段长上下文第一次进缓存付的是这一笔，之后每一轮按缓存读价收。

同一轮活换模型，账单差多少，算一遍就有数。还是输入 20 万 token、其中 15 万命中缓存读、输出 5 千 token：

```text
                  未命中输入            缓存读               输出                  合计
GPT 6 Luna        5万×$0.10=$0.0050    15万×$0.01=$0.0015   0.5万×$0.50=$0.0025   $0.0090
Claude Sonnet 5.5 5万×$2.00=$0.1000    15万×$0.10=$0.0150   0.5万×$10.00=$0.0500  $0.1650
Claude Opus 5.5   5万×$4.00=$0.2000    15万×$0.20=$0.0300   0.5万×$20.00=$0.1000  $0.3300
```

同样的活，差 18 倍到 37 倍。所以别只问「哪个模型最厉害」：读代码、写提交说明、改一个变量名这类活交给便宜模型，贵的留给难的那部分。Go 的月额度也是按模型价格折算的，见第 6 节。

决策模型只收输入 token：Jev 1.14 和 Jev 1.13 是 $0.042，Gemini Decision 1 是 $0.10，Jev 1.13 Free 免费；GPT 6 Luna Decision 和 GPT 6 Luna 同价，同样带缓存读 $0.01 和缓存写 $0.125 两栏。

### 2.4 免费模型与隐私

免费模型都是限时免费，多数是官方拿来收集反馈的，数据去向不是一律零保留：

| 模型 | 免费期内的数据去向 |
| --- | --- |
| DeepSeek V4.1 Flash Free、Hy4 flash Free | 零保留，不用于训练 |
| Beam Free | 不用于训练，但以安全为由保留 30 天；不对中国大陆（含香港、澳门）、俄罗斯等 18 个国家和地区开放 |
| Big Pickle、Tidepool Alpha Free、Iceman Free、Flint 40B Free | 采集的数据用于改进模型；Flint 40B Free 保留 30 天 |
| Nemotron 3.5 两个免费端点 | 仅限试用，不要提交个人或机密数据 |

想在自己管理的机器上藏掉免费模型，设 `OPENCODE_DISABLE_FREE_MODELS=1`。

这个环境变量做的事是「藏」。企业要的是「禁」，一共三层，管的范围不一样：

- **藏**：`OPENCODE_DISABLE_FREE_MODELS=1`，设在 OpenCode 服务上，对所有账号生效。
- **工作区关**：owner 或 admin 在 **Models** 标签页关掉 **Free models**，只管这个工作区的成员。
- **策略禁**：系统级配置里写一条 `{ "action": "integration.use", "resource": "opencode", "effect": "deny" }`。未登录的免费档就是不带账号的 `opencode` integration，这条只拦它；登录了的 Console 账号是 `opencode#…`，不受影响，成员照样能连自己的 provider 和账号。

选哪一层看你要管到谁：管自己的机器用第一层，管团队用第二层，管全公司的机器用第三层。第 9 节讲策略的写法。

付费模型全部托管在美国和欧盟，总口径是 provider 零保留、不拿数据训练，例外是 OpenAI、Anthropic、xAI 的 API 请求保留 30 天，Google API 出于滥用监控保留最多 55 天。

读这些隐私条款，先问一句「免费用它，换出去的是什么」。标着零保留、不训练的（DeepSeek V4.1 Flash Free、Hy4 flash Free）适合拿来做试验；写着「采集的数据用于改进模型」的那几个，别把客户代码贴进去；Nemotron 3.5 的两个免费端点，官方直接写了「仅限试用，不要提交个人或机密数据」。Beam Free 另有一张地区名单，人在名单上的国家和地区就选别的。

官方还维护一张弃用表，近期下线的有 LongCat-2.0（2026-11-22）、GLM 5.2 和 GLM 5.1（2026-11-19）。要留神的是 `MiniMax M2.5`、`Kimi K2.5`、`GPT 5.2 Codex` 同时出现在端点表、价格表和弃用表里，官方没解释；选型以 `/models` 的实际列表为准。

弃用表再往前翻几行：Gemini 3.1 Pro 和 Gemini 3 Flash 是 2026-11-17，DeepSeek V4 Flash 是 2026-10-26，GPT 5.2 Codex、GPT 5.1 Codex、GPT 5.1 Codex Max、GPT 5.1 Codex Mini、GPT 5 Codex 都是 2026-07-23。模型 ID 是会过期的东西：配置里写死的那个出了问题，先查这张表和 `/models` 的实际列表，别先怀疑自己的代码。

## 3 决策与嵌入：两类不走对话的模型

决策模型（`jev-1.14`、`gpt-6-luna-decision`、`gemini-decision-1`）拿一个 `state` 去回答类型化的问题（`noul` 是 / 否、`choice` 多选一、`score` 打分），返回值和概率，只收输入 token 的钱。嵌入模型按 OpenAI 的 Embeddings API 调用，同样只收输入 token；**不同模型的向量不可比**，文档和查询必须用同一个模型嵌入。

官方 Models 页给了几条 curl，照原文放在下面。先看决策模型。请求体三样东西：`model`、`state`（要判断的材料）、`questions`（问题表，每个问题有自己的 ID）。第一条只问一个是非题，判断一条客服请求是否紧急：

```bash
curl https://opencode.ai/inference/systemone/v1/systemone \
  -H "Authorization: Bearer $OPENCODE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "jev-1.14",
    "state": "My payments have failed for three days and I am losing sales. Please help now.",
    "questions": {
      "is_urgent": {
        "type": "noul",
        "instructions": "Does this request require urgent attention?"
      }
    }
  }'
```

一次可以问多个问题，Jev 并行评估，每个答案放在对应的问题 ID 下面。第二条把三种类型都用上了，`choice` 的 `criteria` 是「选项到说明」的表，`score` 的 `criteria` 是一列档位：

```bash
curl https://opencode.ai/inference/systemone/v1/systemone \
  -H "Authorization: Bearer $OPENCODE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "jev-1.14",
    "state": "My order arrived late and the item is damaged. I want a refund.",
    "questions": {
      "department": {
        "type": "choice",
        "instructions": "Which team should handle this request?",
        "criteria": {
          "returns": "Refunds, exchanges, or damaged items",
          "shipping": "Delivery delays or lost packages",
          "billing": "Charges, invoices, or payment problems"
        }
      },
      "frustration": {
        "type": "score",
        "instructions": "How frustrated is the customer?",
        "criteria": ["Calm", "Frustrated", "Very angry"]
      }
    }
  }'
```

想免费试，把 `model` 换成 `jev-1.13-free`，它跑的是 Jev 1.13，限时免费。

`gpt-6-luna-decision` 和 `gemini-decision-1` 接受同样的 System One 请求，走同一个端点。区别在 `state` 能放什么：可以放聊天式的多模态片段（`image_url`、`input_audio`、`video_url`、`file`）。GPT 6 Luna Decision 收文本和图片，Gemini Decision 1 还收音频、视频和 PDF。

```bash
curl https://opencode.ai/inference/systemone/v1/systemone \
  -H "Authorization: Bearer $OPENCODE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gemini-decision-1",
    "state": "I was charged twice for my order.",
    "questions": {
      "refund": {
        "type": "noul",
        "instructions": "Is this a refund request?"
      }
    }
  }'
```

三条的 `state` 都是一句纯文本，问题表的结构不随模型变。把它接到自己的流程里，要改的只是 `state` 里放什么、`questions` 里问什么。

再看嵌入模型。调的是 OpenAI 的 Embeddings API：

```bash
curl https://opencode.ai/inference/openai/v1/embeddings \
  -H "Authorization: Bearer $OPENCODE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "text-embedding-3-small",
    "input": ["hello world", "goodbye"]
  }'
```

五条规则：

- `input` 可以是一个字符串，也可以是字符串数组。返回的 `data` 每个输入一个向量，顺序和输入一致。
- `dimensions` 可以把向量截短，前提是模型支持，如 `text-embedding-3-small`。
- `encoding_format: "base64"` 让向量以 base64 返回，而不是浮点数数组。
- 每个输入都要装得进模型的上下文窗口。
- 响应里有 `usage.cost`，和别的推理请求一样计费。

由此推出一条：中途换嵌入模型，整库要重嵌。工作区接进来的 provider 如果有自己的嵌入模型，在它的 `/embeddings` 上调。

嵌入模型一共十二个，只收输入 token，价格按每 100 万 token 计：

| 模型 | 输入 |
| --- | --- |
| `qwen3-embedding-8b`、`bge-m3` | $0.01 |
| `text-embedding-3-small` | $0.02 |
| `voyage-4` | $0.06 |
| `cohere-embed-v5-fast` | $0.08 |
| `mistral-embed` | $0.10 |
| `cohere-embed-v5-pro`、`voyage-code-4` | $0.12 |
| `text-embedding-3-large` | $0.13 |
| `codestral-embed`、`gemini-embedding-001` | $0.15 |
| `gemini-embedding-2` | $0.20 |

图像模型同属「不走对话」这一类，一共三个：`gpt-image-2.5-sunburst`、`gemini-nano-banana-2.1` 和 `grok-imagine-image-2.0`。官方的生成示例：

```bash
curl https://opencode.ai/inference/openai/v1/images/generations \
  -H "Authorization: Bearer $OPENCODE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-image-2.5-sunburst",
    "prompt": "A mountain at sunrise",
    "size": "1024x1024"
  }'
```

Google 的模型收它原生的 `contents` 和 `generationConfig`，xAI 的收 `resolution`、`quality` 这类原生选项；OpenAI Images 和 xAI Images 还接受在 `/images/edits` 上做编辑。想在 OpenCode 里直接用，给 `experimental_image_generate` 工具设 `experimental.image_generate.model`，如 `opencode/gpt-image-2.5-sunburst`。

另外两个图像模型的计价方式和按张计不同：

| 模型 | 价格 | 备注 |
| --- | --- | --- |
| Nano Banana 2.1 | 每 100 万 token 输入 / 文本输出 / 图像输出 $1.50 / $7.50 / $30.00 | 1K 图约 $0.034，2K 约 $0.050，4K 约 $0.113 |
| Grok Imagine Image 2.0 | $0.04 / 张 | 每张输入图 $0.01；质量和分辨率会把输出价抬到 $0.05–$0.08 |

## 4 自带 provider：聚合，且成员看不到 key

把已经在付费的账号（Anthropic、OpenAI、AWS Bedrock 等）接到 Console，全工作区共用。Console 保存凭据、经自己的网关提供每个 provider，成员用模型但看不到 provider 的 key；同一套网关也开放给你自己的工具，入口是 Console 的 Providers API。

owner 和 admin 在 **Providers** 标签页管理。接一个只要三步：**Connect Provider**，从目录里选 provider 并填 API key，可选点 **Test connection** 后 **Save**。目录里有 Anthropic、OpenAI、Google、xAI、DeepSeek、Mistral、Groq、OpenRouter 等，模型都是预配置的。

### 4.1 云厂商与自定义端点

下面这张表解决的问题是：云厂商不像直连厂商那样只填一把 key，各自还要补什么。

| Provider | 额外信息 |
| --- | --- |
| Azure | Resource name、API key |
| AWS Bedrock | Region、API key |
| Google Vertex AI | Region、服务账号 JSON |
| Cloudflare AI Gateway | Account ID、Gateway ID、API token |
| Databricks | Workspace URL、token |

目录里没有的端点点 **Add Custom Provider**，填四项：Base URL（Console 转发请求的目标，如 `https://api.deepseek.com/v1`）、Format（Chat Completions、Responses API、Anthropic Compatible、Google Generative AI）、Auth mode（Bearer、API key header、Custom header）、Credential（发给 provider 的 key）。

四个字段里最容易选错的是 Format：它决定 Console 按哪种协议跟 provider 说话，选错了 provider 看不懂请求。Auth mode 决定凭据怎么带。自定义 provider 不带预配置的模型，接上之后要用 **Add Model** 一个个加，填的是 **Display name** 和 **Model ID**。

### 4.2 选模型与改模型

只有启用的模型对成员可见。每个模型一个 **Enabled** 开关；打开 **New models**，provider 以后新增的模型自动启用。点开一个模型能改四块：General（显示名、API ID、是否支持工具、输入输出类型）、Variants（带自己 header 或 body 的变体）、Configuration（默认变体、请求 header 和 body、token 上限）、Cost Tiers（每 100 万 token 的输入、输出、缓存读、缓存写价格）。

**价格要改成你实际付的。** 目录模型默认取 provider 的挂牌价；谈到了折扣就在 Cost Tiers 里覆盖，否则用量报表和预算都会算错。官方的例子：输入 $2.50 改 $2.00，输出 $15.00 改 $12.00，缓存读 $0.25 改 $0.20。模型在超过某个上下文长度后加价（比如 prompt 超过 200K token），就加一档 **Context**。目录里没有的模型用 **Add Model** 建，也可以从现有模型 **⋯ › Duplicate...** 起步。

**Variants** 的用处是给同一个模型配几套不同的请求：每个变体带自己的 header 或 body。**Cost Tiers** 只管算账，不影响发出去的请求。

改过的价格在 provider 页面上会高亮。单个字段点 **Restore default value**，整个模型用 **⋯ › Restore...**，回到挂牌价。改动在关闭面板时保存。

### 4.3 成员怎么用，钱怎么算

成员 `/connect` 选工作区，每个启用的 provider 显示为「工作区名 / provider 名」（如 `Acme Inc. / Anthropic`），`/models` 列出其中启用的模型。要让所有人只能用工作区的 provider，在 **Settings › General** 打开 **Managed providers only**。

**Models** 标签页管 Console 自己的目录，从工作区额度里扣钱：逐个开关模型；关掉 **Free models** 屏蔽免费模型；打开 **New models** 自动启用新模型；只想用自己的 provider，从 **⋯ › Disable** 整体停掉。

**Disable** 对成员隐藏 provider 及其模型，设置保留；**Remove...** 连设置一起删，对话框会列出最近用过它的人。换 key 就点凭据填新的。

**计费归属别搞混。** 自带 provider 的 token 费用由 provider 收，Console 不扣额度；但 Console 仍按模型价格记录每笔请求的成本，所以它计入用量报表和预算。

自带 provider 和 Console 目录怎么选，判断依据是价格和合规，不是技术。已经和厂商签了合同、拿到折扣，接进来并在 Cost Tiers 里改成实付价：钱付给厂商，Console 只记账。没有合同，走目录：按量付费，不用自己维护凭据。两条路可以同时开，成员在 `/models` 里都看得到。

### 4.4 Send identity：让自建网关认出调用方

这个 provider 如果是你自己运营的网关，打开它页面上的 **Send identity**。Console 会在发往它的每个模型请求上加 `x-opencode-actor` header，指明背后的成员或服务账号。

- 默认关闭；修改 Base URL 会把它关掉。仍指向厂商自家 API（如 `https://api.openai.com/v1`）的 provider 不显示这个开关。
- 客户端发来的任何 `x-opencode-*` header 都会被 Console 删掉，你的网关收到的 `x-opencode-actor` 一定是 Console 签的。
- **Test connection** 和模型列表只带凭据调 `GET <base URL>/models`，这条路由上别要求该 header。

header 的值是 Console 为每个请求签的 JWT：

| 字段 | 值 |
| --- | --- |
| `alg`、`typ` | `ES256`、`opencode-actor+jwt` |
| `iss` | `https://opencode.ai/inference` |
| `aud` | provider 的 Base URL，去掉末尾斜杠 |
| `iat`、`exp` | `exp` 比 `iat` 晚 120 秒 |
| `sub`、`workspace_id` | 成员是 `user_id`，否则是 `service_account_id`；以及请求所在的工作区 |
| `user_id`、`email`、`service_account_id` | 成员发的请求带前两个，服务账号发的请求带第三个，agent 也算 |
| `session_id`、`request_id` | 客户端的会话 ID（带了才有）；客户端在响应 header `x-opencode-log-id` 里拿到的 ID |

验签用 Console 公开的公钥 `https://opencode.ai/inference/.well-known/jwks.json`（带 `Cache-Control: public, max-age=300`）。照官方示例依次做：按 `kid` 取公钥并验签；核对签发者 `https://opencode.ai/inference`；核对受众为 Console 里保存的 provider Base URL；限定算法 `ES256` 和类型 `opencode-actor+jwt`；限制 token 年龄 120 秒、时钟容差 5 秒；最后核对 `workspace_id` 是你的工作区。

Console 会先公布新的签名 key 再用它签名，按 `kid` 查公钥的验签方在密钥轮换期间不用改任何东西。

成员发出的请求，token 的载荷长这样（官方示例）：

```json
{
  "iss": "https://opencode.ai/inference",
  "aud": "https://llm.example.com/v1",
  "sub": "user_...",
  "workspace_id": "org_...",
  "user_id": "user_...",
  "email": "ada@example.com",
  "session_id": "ses_...",
  "request_id": "019a6e8f-24a0-7b12-9c3d-4e5f6a7b8c9d",
  "iat": 1794500000,
  "exp": 1794500120
}
```

验签的官方示例：

```ts
import { createRemoteJWKSet, jwtVerify } from "jose"

const keys = createRemoteJWKSet(new URL("https://opencode.ai/inference/.well-known/jwks.json"))

export async function sender(request: Request) {
  const token = request.headers.get("x-opencode-actor")
  if (!token) throw new Error("Missing x-opencode-actor")
  const { payload } = await jwtVerify(token, keys, {
    issuer: "https://opencode.ai/inference",
    audience: "https://llm.example.com/v1",
    algorithms: ["ES256"],
    typ: "opencode-actor+jwt",
    maxTokenAge: "120s",
    clockTolerance: "5s",
  })
  if (payload.workspace_id !== "org_...") throw new Error("Another workspace")
  return payload
}
```

`audience` 填 Console 里保存的 provider Base URL，去掉末尾斜杠；`org_...` 换成你 Console URL 里的工作区 ID。示例里按 `kid` 取公钥，所以 Console 轮换签名 key 时验签方不用改。

## 5 Web search：工作区统一开，按次计费

owner 或 admin 在 **Integrations** 里对 **Hosted Web Search** 点 **Set up**，再点 **Enable**，全体成员 `/connect` 连上工作区后就能用，不需要各自的搜索 key。工作区配置把 **OpenCode Web Search** 设为默认 provider，成员自设的 `websearch.provider` 优先。搜索在 OpenCode 里发起，托管 provider 搜公开网页，最多返回八条结果，OpenCode 用它们作答并引用来源。

每次成功的搜索 $0.01，返回有效结果集之后才收，失败和被限流的不收。费用计入工作区余额和成员消费限额，「全部支出」类预算也包含。零数据保留：Console 及其搜索 provider 处理每条查询和结果，但不存储内容。工具侧的权限和禁用方法见 [Web 搜索与网络](./19-Web搜索与网络.md)。

走一遍。成员在提示词里问一句需要最新信息的话，官方的示例是「Find the latest Bun release and summarize the changes with source links」。搜索是从 OpenCode 发起的，Console 里没有一个可以手点搜索的页面。

花费在哪看：Web search 在 **Activity › Usage**、**Activity › Overview**、成员活动、发票和 CSV 导出里都是单独一栏，不和模型用量混在一起，对账时能把它单独拎出来。预算缩小到指定模型之后，就不再包含 Web search 的花费。

## 6 OpenCode Go：包月额度

下面这张表解决的问题是：一个月花多少钱、换来多大的用量、覆盖哪些人。三个计划的模型列表相同，差在额度和覆盖范围。

Go 是订阅制，官方说它主要面向国际用户。它在 OpenCode 里也只是一个 provider：在 Console 订阅并复制 API key，`/connect` 里选 **OpenCode Go**，配置里写死用 `opencode-go/<model-id>`，如 `opencode-go/kimi-k3`。

| 计划 | 价格 | 包含 |
| --- | --- | --- |
| Go | $10 / 月 | 以较低成本使用 Go 模型列表里的模型 |
| Go Plus | $40 / 月 | 同一批模型，更高的用量上限 |
| Go Teams | $20 / 人 / 月，至少 2 人 | 每个成员有自己的额度，每个模型上比 Go 高 $5 / 月 |

**谁被覆盖。** Go 和 Go Plus 只覆盖订阅者本人和工作区的 API key，受邀的其他成员用免费模型或工作区余额。Go Teams 覆盖每个成员，服务账号不在覆盖内。

Go Teams 的座位按官方的说法细算：两人起订，每月 $40；第二个座位免费覆盖下一个加入的成员；之后有人在周期中途加入，收 $20 并给整月的额度。从 Go 或 Go Plus 随时可以升到 Go Teams，当月没用完的那部分额度折算进去。

**额度怎么算。** 付费模型共用一份额度，Go Teams 下每人各一份。5 小时限额是月额度的 20%，从第一次动用额度起开窗；每周限额是月额度的 50%，周一 00:00 UTC 重置；月额度随新的付费周期重置。官方的算例：月限额 $15 的模型用掉 $1.50 就是 10%，月限额 $60 的模型用 $6 同样是 10%。撞到限额就换免费模型，或打开 **Extra Usage**，超限后回落到按量付费的 Console 余额；Go Teams 默认开着。

为什么各模型的月用量不一样，官方也解释了：多数模型靠批量折扣和预留的 GPU 容量压低了成本，省下的折成更高的月用量；少数模型太新，或者公开价已经打折，谈不出更低的成本，包含的用量就少一些。选模型时别只看强弱，也看它的月限额。

Go 的响应里会报告每个请求占了多少额度，字段是 `opencode.allowance`。想在界面上显示还剩多少，调用量端点：

```bash
curl https://opencode.ai/inference/go/v1/usage \
  -H "Authorization: Bearer "
```

官方原文里 Bearer 后面是空的，按同一页的说明填「你调用 Go 用的那把 key」：Go 和 Go Plus 用订阅者的个人 API key 或服务账号 key，Go Teams 用任意成员的个人 API key。响应里每个限额一个计量器，`rolling` 对应 5 小时限额，`weekly` 对应每周，`monthly` 对应每月：

```json
{
  "usage": {
    "rolling": { "status": "ok", "percent": 30, "resetsAt": "2026-11-21T15:00:00.000Z" },
    "weekly": { "status": "rate-limited", "percent": 100, "resetsAt": "2026-11-23T00:00:00.000Z" },
    "monthly": { "status": "ok", "percent": 50, "resetsAt": "2026-12-01T00:00:00.000Z" }
  }
}
```

| 字段 | 含义 |
| --- | --- |
| `status` | `ok`，额度用完后是 `rate-limited` |
| `percent` | 已用的百分比，0 到 100 的整数 |
| `resetsAt` | 重置时间，ISO 8601；5 小时窗口还没开始时，`rolling` 的重置时间是从此刻起五小时 |

没有有效的 key 返回 `401`。key 不在 Go 的覆盖范围内返回 `403`，并带一条说明原因的消息，比如工作区没有有效的 Go 订阅：

```json
{ "type": "error", "error": { "type": "EntitlementError", "message": "OpenCode Go subscription required." } }
```

Go 的模型列表也有端点：`curl https://opencode.ai/inference/go/v1/models`，响应字段见模型列表 API，包括 Go 的月用量限额。

还有一件容易和 Extra Usage 混的事：用额度付订阅费。owner 和 admin 订阅 Go 时可以选 **Credit** 付款，续费和升级也一样，之后在 **Manage subscription** 里改。规则是：全款从额度余额扣，不够先充；周期结束时续费从额度扣，扣不够 Go 仍保持有效，并在周期结束后 1 天、3 天、7 天各重试一次，额度一够马上再试，最后一次仍失败 Go 才终止；走发票账单的工作区不能用额度付 Go；用额度付的 Go 退款退回额度，并结束那个 Go 周期。Extra Usage 付的是超限之后的用量，是另一笔钱。

**隐私设置会卡模型。** 默认拦截会用请求数据训练的付费端点，允许区域为欧洲和美国。owner 或 admin 在 **Settings › Privacy** 里把 Regions 选 **Global**，才能用 DeepSeek V4.1 Flash、V4 Pro 和 LongCat 2.5（官方注明它托管在中国）；打开 **Allow paid endpoints that train on request data**，才能用 Muse Spark 1.3、1.2 的 Contributor 档。

没保存过隐私设置的工作区，来自中国的请求也允许 **Global**。逐模型的数据保留期如下（官方 Go 隐私表）：

| 保留期 | 模型 |
| --- | --- |
| 0 天 | GLM-5.3-Flash、GLM-5.3、Kimi K3.1 Pro、Kimi K3、Kimi K2.7 Code、LongCat 2.5、MiMo-V2.6-Pro、MiMo-V2.6-Flash、Qwen4 Max、Qwen3.8 Max、Qwen3.8 Flash、Qwen3.7 Plus、MiniMax M3.1 Flash、MiniMax M3、Hy4、Hy4 preview、Hy3、Step 5 Preview、Hy4 flash Free |
| 0 天，零保留协议按月续签，当前有效期到 2026-11-30 | DeepSeek V4.1 Flash、DeepSeek V4 Pro |
| 30 天 | Grok 4.7、GPT 6 Luna、GPT 5.6 Luna、Claude Haiku 5.5、Beam Free |
| 55 天 | Gemini 4 Argon |
| 非零保留 | Muse Spark 1.3 Contributor、Muse Spark 1.2 Contributor、Iceman Contributor Free |

读这张表的方法：保留 0 天的占多数，对数据去向敏感的团队从中选。非零保留的三档，是用更低的价钱换你的提示词和补全，所以 Contributor 档默认被隐私设置拦住，Iceman Contributor Free 是限时的免费档。LongCat 2.5 托管在中国，所以它要求工作区地区选 **Global**。

## 7 Harnesses：让别的编码 agent 也走 Console

Console 是网关，不止服务 OpenCode。Claude Code、Codex、Hermes、Pi、Raycast 这些外部 agent 的接入步骤，按官方 Harnesses 页整理在下面 7.1 到 7.6（2026-11-26 补核，命令和配置照官方原文）；Go 的端点是 `https://opencode.ai/inference/go`。

自写客户端三条要求：发典型的编码 agent 流量；用自己的 user agent 表明身份（如 `my-coding-agent/1.0`），别用通用 SDK 的名字；每个会话带稳定的 `x-opencode-session`，官方用它优化路由和 prompt 缓存。

| 已验证的客户端 | 会话支持情况 |
| --- | --- |
| Hermes | 升到 v0.21.6 或更高 |
| Claude Code、ZCode | Go 认它们的原生会话头，不用自己包一层 |
| Codex | Go 认它的原生会话头；部分版本和代理设置仍会丢，转发时保留 |
| Pi、jcode | Pi 的当前版本会发送会话信息；jcode 升到 v0.81.6 或更高 |
| Kilo Code CLI | 带修复的版本已恢复，只覆盖 CLI，不覆盖 VS Code 扩展 |

DeepSeek Harness、GitHub Copilot Chat、Kimi Code、MiMo Code 则缺完整的会话头支持。官方对已验证的客户端也不保证将来一直可用。


### 7.1 接入前先定三件事

先定三件事，能省掉一半返工。

**第一，用 Console CLI 还是自己配。** Console CLI 一条命令把一个 harness 接到工作区，需要 Node.js 22 或更高：

| Harness | 命令 |
| --- | --- |
| Claude Code | `npx @opencode/console setup claude-code` |
| Codex | `npx @opencode/console setup codex` |
| Hermes | `npx @opencode/console setup hermes` |
| Pi | `npx @opencode/console setup pi` |
| DeepSeek Harness | `npx @opencode/console setup deepseek-harness` |

跑完后浏览器打开 Console，你批准登录、选工作区。harness 随即拿到工作区的模型、策略（每次工具调用前检查）、MCP server、skill 和指令；CLI 负责让它和工作区保持同步，并自我更新。自己配只拿到模型和端点，策略、MCP、skill 都要另外接。

想保留 harness 自己的登录和模型，比如 Claude 或 ChatGPT 的订阅，加 `--keep-provider`；策略、MCP server、skill、指令照样下发。它适用于 Claude Code、Codex 和 Hermes：

```bash
npx @opencode/console setup codex --keep-provider
```

**第二，key 从哪来。** harness 用 Console API key 认证。最快的是个人 API key，它以你的身份调模型：Console 的账号菜单里打开 **Account**，在 **Personal API keys** 下点 **Add API key**，选工作区、起名、点 **Create**，复制。完整 key 只显示一次。用量计入你的成员预算；按量付费要用有额度的工作区的 key，Go 要用订阅了 Go 的工作区的 key。共享机器或 CI 上，让 owner 或 admin 建服务账号的 key，用量不挂在某个人身上。key 的详细规则见 8.7。

**第三，会话头。** 自写客户端的要求上面说了；用这五个 harness 不用操心，Claude Code、Codex、Hermes、Pi 发的是各自原生的会话头，Console 也认。只有一点要记住：Go 强制要求每个请求带会话 ID。

还有一个常被忽略的限制：免费档的对话模型只能在 OpenCode 里用。别的 harness 拿着 Console API key 去调，得到的是 HTTP `403`。五个 harness 的支持情况如下：

| Harness | 按量付费 | Go | MCP |
| --- | --- | --- | --- |
| Claude Code | 支持 | 支持 | 支持 |
| Codex | 支持 | 支持 | 支持 |
| Hermes | 内置 | 内置 | 支持 |
| Pi | 内置 | 内置 | 支持 |
| Raycast | 扩展 | 扩展 | 支持 |

**Console MCP。** 支持 MCP 的 harness 可以通过 Console MCP server 管理工作区。它用 OAuth 加动态客户端注册，所以是在浏览器里登录，而不是粘贴 key。地址是 `https://opencode.ai/console/mcp`。OpenCode 自己在工作区启用它之后会自动加上，名字是 `opencode_console`，第一次用的时候让你在浏览器里登录。下面每个 harness 的最后一段都是加它的命令。

### 7.2 Claude Code

Claude Code 说的是 Anthropic Messages API。两个环境变量把它指到 Console，就能用任何付费或 Go 模型，包括 GPT、Gemini 和开源模型；不接受 Anthropic Messages 的模型由 Console 翻译请求。

```bash
export ANTHROPIC_BASE_URL="https://opencode.ai/inference/anthropic"
export ANTHROPIC_AUTH_TOKEN="oc_sk_..."
claude --model claude-sonnet-5-5
```

`oc_sk_...` 换成你的个人 API key。想在每次会话里都用 Console，把变量写进 `~/.claude/settings.json`，并把 `opus`、`sonnet`、`haiku` 三个别名映射到 Console 的模型，这样 `/model` 和后台任务用的也是它们：

```json title="~/.claude/settings.json"
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://opencode.ai/inference/anthropic",
    "ANTHROPIC_AUTH_TOKEN": "oc_sk_...",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "claude-opus-5-5",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "claude-sonnet-5-5",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "claude-haiku-5-5"
  }
}
```

Claude Code 会在 Base URL 后面自己接 `/v1/messages`，所以路径不要带。跑 `/status` 确认 Base URL 和 token 生效。两个坑官方直接标了：用 `ANTHROPIC_AUTH_TOKEN`，不是 `ANTHROPIC_API_KEY`；登录过 Claude 账号的先 `/logout`，否则 Claude Code 会把那个登录发给 Console。

Go 的写法只换 Base URL 和 key，key 来自订阅了 Go 的工作区：

```json title="~/.claude/settings.json"
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://opencode.ai/inference/go/anthropic",
    "ANTHROPIC_AUTH_TOKEN": "oc_sk_...",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "minimax-m3",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "claude-haiku-5-5"
  }
}
```

模型 ID 取自 Console 或 Go 的端点表，会话里用 `/model` 切换，或者单次运行指定：

```bash
claude --model gpt-6.1-sol
```

Console MCP，对所有项目生效：

```bash
claude mcp add --transport http --scope user opencode-console https://opencode.ai/console/mcp
```

然后在 Claude Code 里跑 `/mcp`，选 `opencode-console`，在浏览器里登录。

### 7.3 Codex

Codex 说的是 OpenAI Responses API。指到 Console 之后能用任何付费或 Go 模型，包括 Claude、Gemini 和开源模型；不接受 Responses 的模型由 Console 翻译。在 `~/.codex/config.toml` 里把 Console 加成一个 model provider，并设为默认：

```toml title="~/.codex/config.toml"
model = "gpt-6.1-sol"
model_provider = "opencode"

[model_providers.opencode]
name = "OpenCode Console"
base_url = "https://opencode.ai/inference/openai/v1"
env_key = "OPENCODE_API_KEY"
wire_api = "responses"
```

Codex 会在 Base URL 后面自己接 `/responses`，key 从 `env_key` 指定的环境变量读：

```bash
export OPENCODE_API_KEY="oc_sk_..."
codex
```

官方标注的限制：Codex 只从 `~/.codex/config.toml` 读 model provider，项目里的 `.codex/config.toml` 设不了。

Go 的写法：

```toml title="~/.codex/config.toml"
model = "kimi-k3"
model_provider = "opencode-go"

[model_providers.opencode-go]
name = "OpenCode Go"
base_url = "https://opencode.ai/inference/go/openai/v1"
env_key = "OPENCODE_API_KEY"
wire_api = "responses"
```

模型 ID 取自端点表，单次运行用 `--model` 覆盖：

```bash
codex --model claude-sonnet-5-5
```

Codex 不知道自家目录之外模型的上下文窗口和推理设置，它会对这些模型用通用默认值，并打印一条警告，可以忽略。

想让按量付费和 Go 并存，用 profile。两个 provider 都定义在 `~/.codex/config.toml` 里，再加一个切到 Go 的 profile 文件：

```toml title="~/.codex/go.config.toml"
model = "kimi-k3"
model_provider = "opencode-go"
```

```bash
codex --profile go
```

Console MCP：

```bash
codex mcp add opencode-console --url https://opencode.ai/console/mcp
```

登录没自动开始的话，自己触发：

```bash
codex mcp login opencode-console
```

### 7.4 Hermes

Hermes Agent 内置了 OpenCode 的两个 provider，会为每个付费或 Go 模型挑对的 API。免费档的对话模型要用 OpenCode，从 Hermes 调返回 HTTP `403`。

两个 provider 的名字和各自的 key 变量名如下，`hermes model` 里选的就是它们：

| Provider | 计划 | key 的变量名 |
| --- | --- | --- |
| `opencode-zen` | 按量付费 | `OPENCODE_ZEN_API_KEY` |
| `opencode-go` | Go | `OPENCODE_GO_API_KEY` |

跑模型设置，按量付费选 **OpenCode Zen**，Go 选 **OpenCode Go**：

```bash
hermes model
```

粘贴个人 API key，再选模型。Hermes 把 key 存到 `~/.hermes/.env`，选择存到 `~/.hermes/config.yaml`：

```yaml title="~/.hermes/config.yaml"
model:
  provider: opencode-go
  default: kimi-k3
```

Go 要求每个请求带会话 ID，Hermes v0.21.6 及更高版本会自动发。

模型 ID 直接用端点表里的，不带前缀。会话里用 `/model` 切换，或者单次运行指定：

```bash
hermes chat --provider opencode-zen --model claude-sonnet-5-5
```

Console MCP，带 OAuth：

```bash
hermes mcp add opencode-console --url https://opencode.ai/console/mcp --auth oauth
hermes mcp login opencode-console
```

也可以写进 `~/.hermes/config.yaml`，然后在会话里跑 `/reload-mcp`：

```yaml title="~/.hermes/config.yaml"
mcp_servers:
  opencode-console:
    url: https://opencode.ai/console/mcp
    auth: oauth
```

### 7.5 Pi

Pi 同样内置了两个 provider，为每个付费或 Go 模型挑对的 API；免费档返回 HTTP `403`。

两个 provider 的名字如下，命令行里模型写成 `<provider>/<model-id>`：

| Provider | 计划 |
| --- | --- |
| `opencode` | 按量付费 |
| `opencode-go` | Go |

两个 provider 都从 `OPENCODE_API_KEY` 读 key：

```bash
export OPENCODE_API_KEY="oc_sk_..."
pi --model opencode/claude-sonnet-5-5
```

也可以在 Pi 里跑 `/login` 选这个 provider，Pi 把 key 存在 `~/.pi/agent/auth.json`：

```text
/login opencode
```

Go 用 `opencode-go` provider，key 来自订阅了 Go 的工作区：

```bash
pi --model opencode-go/kimi-k3
```

模型写成 `<provider>/<model-id>`，ID 取自端点表。列出 Pi 认识的模型：

```bash
pi --list-models opencode-go
```

设默认值写在 `~/.pi/agent/settings.json`，或者在 `/model` 选择器里按 `Ctrl+S`：

```json title="~/.pi/agent/settings.json"
{
  "defaultProvider": "opencode-go",
  "defaultModel": "kimi-k3"
}
```

Console 新上了模型而 Pi 里还看不到，跑 `pi update --models`。

Console MCP 要 Pi v0.99.0 或更高：

```bash
pi mcp add opencode-console --url https://opencode.ai/console/mcp
pi mcp login opencode-console
```

### 7.6 Raycast

Raycast 通过 OpenCode 扩展，在 AI Chat、Quick AI 和 AI Commands 里用 Console 和 Go 的模型。扩展提供的模型需要 Raycast Pro。扩展加载的是工作区里启用的模型，费用记到工作区；免费档同样返回 HTTP `403`。

1. 从 Raycast Store 安装扩展。
2. 建一个个人 API key，粘贴到扩展的 **API Key** 偏好里。
3. 在 Raycast 的模型选择器里允许这个扩展提供模型。

在 Console 里启用或停用模型之后，跑一下 **Refresh Models**。

Go：用订阅了 Go 的工作区的 key，扩展就会在模型选择器里列出 Go 的模型。

Console MCP 用 **Install MCP Server** 命令添加：

| 字段 | 值 |
| --- | --- |
| Transport | HTTP |
| URL | `https://opencode.ai/console/mcp` |
| OAuth Type | Dynamic |

第一次使用时 Raycast 会让你登录。

### 7.7 五个 harness 放在一起看

下面这张表解决的问题是：五个 harness 接入时各自要动哪里、key 从哪来、官方标了什么坑，放在一起方便对照。

| Harness | 它说的协议 | 配置落在哪 | key 的来源 | 官方标的坑 |
| --- | --- | --- | --- | --- |
| Claude Code | Anthropic Messages | 两个环境变量，可写进 `~/.claude/settings.json` | `ANTHROPIC_AUTH_TOKEN` | 用错 `ANTHROPIC_API_KEY`；登录过 Claude 账号没先 `/logout` |
| Codex | OpenAI Responses | `~/.codex/config.toml` 的 `[model_providers.*]` | 环境变量 `OPENCODE_API_KEY` | 项目级 `.codex/config.toml` 设不了 provider；目录外的模型会有警告 |
| Hermes | 按模型自动选 | `hermes model`，存进 `~/.hermes/.env` 和 `~/.hermes/config.yaml` | `OPENCODE_ZEN_API_KEY` 或 `OPENCODE_GO_API_KEY` | Go 要会话 ID，需要 v0.21.6 或更高 |
| Pi | 按模型自动选 | `~/.pi/agent/auth.json`、`~/.pi/agent/settings.json` | 环境变量 `OPENCODE_API_KEY`，或 `/login opencode` | 新模型没出现要 `pi update --models`；MCP 要 v0.99.0 或更高 |
| Raycast | 扩展内 | 扩展的 **API Key** 偏好 | 个人 API key | 需要 Raycast Pro；改了模型要 Refresh Models |

两条共同的规律。第一，按量付费和 Go 的差别只在地址和 key：Claude Code、Codex 是换 Base URL，Hermes、Pi 是换 provider 名，Raycast 是换 key。第二，Console MCP server 只有一个地址，五种 harness 加它的方式各不相同，但登录都是在浏览器里完成。

## 8 Workspace：成员、SSO、目录同步、预算、账单

### 8.1 角色与成员

下面这张表解决的问题是：三种角色各能做什么。只收录 Console 各页里明确写到的权限，没写到的没有补。

| 角色 | 官方页面明确写到的权限 |
| --- | --- |
| Owner | Admin 的全部；设置 SSO；设置目录同步、创建和吊销其 token；可以不走 SSO 登录 |
| Admin | 管理 provider 与模型开关、邀请成员、设预算、管账单、改隐私设置 |
| Member | 用启用的模型；只看自己的用量和限额 |

只能授予不高于自己的角色，工作区始终保留至少一个 owner，被邀请的人一律以 Member 加入。邀请在 **Settings › Members** 发出，对方必须用被邀请的邮箱登录，7 天后过期。移除成员后访问立即收回，**他在这个工作区创建的 API key（含服务账号的 key）一并吊销**；服务账号本身保留，别人创建的 key 不受影响。

官方的角色页另有两条：一个工作区可以有多个 owner；改不了自己的角色。交接所有权因此是两步：现任 owner 把新人设为 Owner，再请新人把自己改成 Admin 或 Member。

邀请的细节。**Settings › Members** → **Invite Members**，邮箱用空格、逗号或分号分隔，或者直接粘一串，点 **Send invitations**。对方收到标题形如「Join Acme Inc. on OpenCode」的邮件，里面有 **Join workspace** 按钮。接受有两种方式：点邮件里的按钮再登录或注册；或者登录 Console，在工作区菜单的 **Pending invitations** 下点 **Join**。登录的账号和被邀请的邮箱不一致时，Console 会让他 **Sign out and continue**。

待处理的邀请在成员表里显示 **Pending · Expires** 加日期，或者 **Expired**。**⋯ › Resend invitation** 发一条新的 7 天链接，旧链接作废；**⋯ › Remove...** 让链接立即作废。

移除成员之后，他过去的用量仍留在工作区的报表里，以后还能再邀请。点开一个成员，能看到他的月度预算、在用的模型和客户端、用量图和请求日志，可以在这里给他设预算、把用量导出成 CSV。

Go 和 Go Plus 下，被邀请的人用的是免费模型或工作区余额；要让每个人有自己的 Go 限额，升 Go Teams。

### 8.2 SSO

owner 在 **Settings › Security** 设置，每个工作区只有一条 SSO 连接，保存后立即生效。

- **OpenID Connect**（Google Workspace、Microsoft Entra ID、Okta、Auth0、Ping Identity，或任何 OIDC provider）：在提供方建应用，scope 要 `openid`、`email`、`profile`；填 **Issuer URL**、**Client ID**、**Client Secret** 后保存，把 **Callback URL** 抄进允许重定向 URI。
- **SAML 2.0**（Google Workspace、Microsoft Entra ID、Okta，或任何 SAML provider）：把 **ACS URL**、**SP Entity ID** 抄进提供方，添加提供方元数据后 **Activate SSO**。提供方必须对响应或断言签名，并把邮箱放在 `email` 属性或 NameID 里。

生效后有三条行为：

- **强制，owner 例外。** admin 和 member 必须经 SSO 登录，`/connect` 也一样；owner 仍可不走 SSO，免得配置错了把工作区锁在设置外面。
- **验证域名。** 在 **Email domains** 下 **Add domain**，发布页面给出的 TXT 记录后点 **Verify Domain**。一个域名只能属于一个工作区。
- **自动入组。** 已验证域名上的人第一次经 SSO 登录就以 Member 加入；有待处理的邀请、用了目录同步、或有 Go 订阅的工作区例外。

动手时还有几个细节要补。入口是 **Settings › Security** 里的 **Configure SSO**，SSO 是每个工作区都自带的。OIDC 的 Issuer 可以填 Issuer URL，也可以填租户或域名，另外还要起一个 **Display Name**；点 **Save** 时 Console 会检查 issuer 是否可达；Callback URL 形如 `https://opencode.ai/console/auth/sso/ssoconn_.../callback`。SAML 的 ACS URL 也是这个形状，SP Entity ID 形如 `https://opencode.ai/console/auth/sso/ssoconn_.../metadata`；自定义提供方可以用 **SP Metadata URL** 或下载 XML；提供方的元数据可以按 URL、上传 XML、粘贴三种方式加，也可以手填 **IdP Entity ID**、**IdP SSO URL**、**IdP Certificate**；核对无误再点 **Activate SSO**。

域名验证用的 TXT 记录长这样：名字是 `_opencode-console-challenge.example.com`，值是 `oc-verify=...`。DNS 生效需要时间，发布完等一会儿再点 **Verify Domain**。

改连接点 **Edit**，密钥或证书留空就是保留现有的。OIDC 和 SAML 之间不能直接切，删掉重建。删连接用 **⋯ › Delete...**：成员回到别的登录方式，目录同步停止、token 被吊销，已验证的邮箱域名保留。

已经有同邮箱 Console 账号的人，走 SSO 时要再登录一次并用 **Link account** 确认，邀请不能跳过这一步；已验证域名上由目录同步创建的账号可以自动关联。SSO 工作区里发出的邀请，对方点开链接会被带到你的身份提供方。

### 8.3 目录同步（SCIM 2.0）

目录同步在身份提供方里分配某人时把他加进工作区，取消分配时收回访问，角色仍在 Console 里管。前置条件：工作区已设置 SSO，且成员登录用的邮箱域名都已验证。Base URL 是 `https://opencode.ai/console/scim/v2`，**只有 owner** 能设置它、创建和吊销 token；token 只显示一次，提供方每个请求都带 `Authorization: Bearer <token>`。Okta 用 **SCIM 2.0 Test App (Header Auth)** 应用，**API Token** 里填 `Bearer ` 加 token；Microsoft Entra ID 把 **Provisioning** 设为 **Automatic**，填 **Tenant URL** 和 **Secret Token**。Console 支持 `/Users` 和 `/Groups` 端点。

| 提供方里的动作 | Console 里的结果 |
| --- | --- |
| 分配某人 | 以 Member 加入；已是成员的保留原角色 |
| 取消分配或停用 | 访问暂停，显示为 **Deactivated**，他创建的 API key 被吊销 |
| 重新分配 | 访问恢复；已吊销的 key 仍然吊销 |
| 删除 | 从工作区移除 |

目录同步不改角色和邮箱；最后一个 owner 不能被停用或删除；有 Go 订阅的工作区不能靠它加人。

原文的几个要点再补全。token 只显示一次，建好就存进密钥管理器。Okta 那边要打开 **Create Users**、**Update User Attributes**、**Deactivate Users**，关掉 **Import Groups** 和密码同步。Entra ID 分配完用户和组之后才开始预配。其它提供方用带 header token 认证的 SCIM 2.0 应用。先只分配一个测试账号，第一次请求之后目录同步页面会显示 **Connected to your identity provider**。

除了表里这四种，在提供方里改姓名，Console 里的资料跟着更新；「删除」的确切含义是从工作区移除，这个人的账号和别的工作区不受影响。

组不是用来定成员的，是用来打标签的。用 Okta 的 **Push Groups** 或 Entra 的组分配把组推过来，先分配人，再推组，比如 `Platform Admins` 推过来打上 `platform-admins` 标签。每个组给它的成员打一个以组名命名的标签；在 **Settings › Security › Group tags** 里可以给标签改名、把几个组指向同一个标签，或者停止给某个组打标签；退出组，标签随之消失。标签的用处是预算，预算可以只对带某标签的成员生效。

token 轮换三步：点 **New token**，装进提供方；等新 token 显示出最近一次使用；吊销旧 token。吊销 token 只是停止今后的更新，不改变现有成员；删掉 SSO 连接会吊销全部 token。

工作区一旦签发过 token，SSO 就不再自动加人了，哪怕这个 token 后来被吊销：谁属于这个工作区，由目录说了算。

### 8.4 预算

下面这张表解决的问题是：预算的周期多长、哪些花费计入、哪些不计入。预算能加在谁身上，下一段说了；这里补一句：服务账号的预算覆盖这些账号名下的每一把 key。

预算通过策略给月度支出封顶，owner 和 admin 在 **Controls** 里管，对象可以是整个工作区、全体成员或服务账号（每人一份或共用一份）、带标签的成员、指定成员。一条请求必须同时塞进所有适用的预算，更大的额度不会覆盖更小的。

| 项目 | 规则 |
| --- | --- |
| 金额与重置 | 美元，最多两位小数；每月 1 日 00:00 UTC 重置 |
| 覆盖范围 | 默认 **All spend**，可缩小到指定模型 |
| 计入 | 付费的 Console 模型；自带 provider 上设了价格的模型；Web search（仅全部支出类）；Go 超限后用额度付的 Extra Usage |
| 不计入 | 免费模型；Go 套餐内的用量 |

预算用完后新请求返回 HTTP `429`，响应不点名哪条预算，要到 **Activity › Logs** 里看。预算在请求开始时检查，进行中的请求会跑完，所以实际支出可能略超限额。

给一个人单独设预算：**Settings › Members** 打开这个成员，点 **Create budget policy**，构建器里已经选中了他，填金额，点 **Save**。他的成员页会列出适用的所有策略；如果全体成员的预算也覆盖了他，两个上限同时生效。

`$0` 的预算会拦住所有计入预算的支出。中途新增或修改预算时，当月已经记下的支出算在内，额度不会重新开始。被拦下的请求，文案是 `Upstream request failed: Policy budget exceeded`。

看花到哪了：成员在 **Activity** 看自己的支出和限额，**My usage** 进 **Activity › Overview**，有预算明细和重置日期。owner 和 admin 从支出图进 **Activity › Usage**，按天、按模型、按人拆开；**Export usage** 下载最近 7、30、90 天的每日合计，格式是 CSV。

### 8.5 账单

- **支付方式**：**Settings › Billing** → **Payment methods** → **Add**，支持 Card、Link、Alipay、UPI、WeChat Pay。
- **充值**：选 $10、$50、$100 或自填，手续费 4.6% + $0.31，充 $50 实付 $52.61。额度归零后付费请求返回 HTTP `402`，余额不会变负。
- **自动充值**：**Auto-recharge** → **Add rule**，设触发余额和金额；某次扣款失败会关掉自动充值，要重新设置。

付款方式里，**⋯ › Make default** 指定自动扣款用的那一张。移除一张卡，可能让依赖它的自动充值和 Go 续费停下来。

看余额有两个入口：**Activity** 上的 **Billing** 卡片，只有 owner 和 admin 看得到，点开进 **Settings › Billing**；工作区头部的 **Billing** 按钮，或者按 `B` 键，弹出实时的 Go 限额、额度和用量，owner 和 admin 看整个工作区的，成员只看自己的。

发票在 **Invoices** 下，每笔都有状态和下载入口。条目名对应的是触发它的动作：

| 条目 | 由什么产生 |
| --- | --- |
| Balance top-up | 手动充额度 |
| Automatic top-up | 自动充值 |
| Go subscription | 订阅 Go、Go Plus 或 Go Teams |
| Go renewal | Go 按月续费 |
| Go Plus upgrade | Go 升 Go Plus |
| Go Teams upgrade | Go 或 Go Plus 升 Go Teams |
| Go Teams member | 有成员加入 Go Teams 的工作区 |
| Monthly Usage | 发票账单 |

有信用额度协议的工作区可以按月开票，不用先买额度：用量在信用额度内扣；每月 1 日（UTC）出上月的发票，14 天后到期，未付的有 **Pay now**；信用额度用完或发票逾期，请求返回 `402`。额度用完的报错文案是 `Upstream request failed: Insufficient account funds`。

### 8.6 工作区本身：建、切、删、退

每个账号一开始只有一个 **Personal** 工作区。从邀请链接注册的例外：直接加入邀请方的工作区，不建 Personal。

- **建**：顶栏的工作区菜单 → **Create Workspace** → 填 **Workspace name** → **Create**。你是新工作区的 owner。
- **切**：在同一个菜单里选别的工作区。Console 让你停在同一个页面，从 `/acme/settings/members` 切过去，打开的是另一个工作区的 Members 页。待处理的邀请显示在这个菜单的顶部。
- **连 OpenCode**：`/connect`，在浏览器里选工作区。
- **删**：只有 owner 能删，而且他必须还是至少另一个工作区的成员。**Settings › General** → **Delete workspace**，勾选所有确认项，再点一次确认。
- **退**：**Account** → **Connected workspaces** → 工作区旁的 **Leave** → 确认。

删除和退出的后果要分开记。删除立即生效、不可撤销：成员立刻失去访问；所有服务账号的 API key 和待处理的邀请被吊销；自动充值停止；有效的 Go 订阅结束；剩余的额度作废。有支付正在处理时删除会被阻止，过几分钟再试。退出工作区没有这一串后果，但最后一个 owner 退不了，先让另一个人当 owner；开了 SSO 或目录同步的工作区，成员关系由身份提供方管，不能从 Console 退出，退出后想回来要重新拿邀请。

### 8.7 API key：个人的和服务账号的

Console API 的每个请求都用 API key 认证，写法是 `Authorization: Bearer oc_sk_...`。成员和服务账号都能有 key，两类的区别如下：

| | 个人 API key | 服务账号 key |
| --- | --- | --- |
| 谁能建 | 任何成员，给自己建 | owner 和 admin |
| 在哪建 | **Account › Personal API keys** | **Settings › Service accounts** |
| 以谁的身份行事 | 建它的那个成员 | 服务账号 |
| 用量记到 | 该成员的预算 | 服务账号的预算 |
| 适合 | 自己的脚本和 harness | CI、共享机器、集成 |

每个 key 只在一个工作区里有效，建的时候选定，请求里不用带工作区头。完整 key 只在创建之后显示一次，之后 Console 只显示前缀。过期时间可选：**Never**、**1 day**、**7 days**、**30 days**，或者 **Custom**（1 到 365 天）；过期了不能续，只能新建。

建个人 key：**Account** 里找到 **Personal API keys**，点 **Add API key**，选 **Workspace**、填 **Key name**、可选 **Expiration**（owner 和 admin 还要选 **Permissions**），点 **Create**，复制。个人 key 的行为跟着你本人走：你的角色、预算、模型规则都对它生效，角色变了它能做的事跟着变。工作区强制 SSO 时，只有你持有有效的 SSO 会话它才能用，owner 例外。

建服务账号：**Settings › Service accounts** → **Add Service Account**，起个名字，官方的例子是 `CI Pipeline`；打开它，点 **Add API Key**，选名字、过期时间和 **Permissions**，点 **Create**，复制。之后 owner 和 admin 能在 key 的操作菜单里用 **Edit…** 改名或改权限。用它的意义在于自动化：用量挂在服务账号上，不挂在某个人身上。

权限有三档：

| 权限 | 允许 |
| --- | --- |
| **All** | 这个成员或服务账号能做的一切，**This account's API keys** 除外 |
| **Restricted** | 只有你选的资源 |
| **Read only** | 所有资源的读权限；能列模型，不能调 |

key 永远不会超过它所代表的那个人。**Restricted** 下每个资源设成 **None**、**Read** 或 **Write**，**Write** 包含 **Read**：

| 资源 | 可选级别 |
| --- | --- |
| **Models** | **Read**、**Request** |
| **Usage** | **Read** |
| **Budgets** | **Read**、**Write** |
| **Members** | **Read**、**Write** |
| **Providers** | **Read**、**Write** |
| **Billing** | **Read**、**Write** |
| **Workspace settings** | **Read**、**Write** |
| **SSO** | **Read** |
| **Service accounts** | **Read** |
| **This account's API keys** | **Write** |

**Models › Read** 只能列模型，**Models › Request** 才能通过 Inference 和 Providers API 调模型。一把只想调模型的 key 只需要：

```text
Permissions: Restricted
Models:      Request
```

谁能给什么权限：成员只能建「能列模型、能调模型」的个人 key，Console 显示的是「This key can list and call models as you.」；owner 和 admin 可以给自己的个人 key 选 **All**、**Restricted** 或 **Read only**，上限是自己的角色，默认是 **Restricted** 加 **Models › Request**，之后被降级时 key 的权限跟着缩；服务账号的 key 默认是 **All**。

几条硬限制，哪怕是 **All** 也越不过去：没有任何 key 能改 SSO 设置或删除工作区；服务账号的 key 不能邀请成员、改角色、移除成员、管账单、改工作区设置、管模型、建或删服务账号；**This account's API keys** 只在服务账号的 key 上有，**All** 也不包含它，带它的 key 只能给自己这个服务账号建和吊销 key，新建的必须是 **Restricted**、不超出创建者的权限、也不能再带 **This account's API keys**；个人 key 永远拿不到它，也没有任何 key 能创建或吊销个人 key。越权的请求返回 HTTP `403`。

吊销：

| key | 谁能吊销 | 在哪 |
| --- | --- | --- |
| 个人 API key | 拥有它的成员 | **Account › Personal API keys**，点 **Revoke** |
| 个人 API key | owner 和 admin | **Settings › Members** 里该成员的页，**API Keys** 下 |
| 服务账号 key | owner 和 admin | **Settings › Service accounts** 里该账号的页，**API Keys** 下 |

自动吊销有两条：离开或被移出工作区，或者被目录同步取消分配，会吊销这个人在该工作区创建的每一把 key，包括服务账号的 key，同一服务账号上别人创建的 key 不受影响；移除服务账号会吊销它的全部 key。被吊销和过期的 key 立即失效，返回 HTTP `401`。

踩坑清单第 2 条的根就在这里：key 归谁，按「谁创建」算，不按它挂在哪个账号上算。所以 CI 用的服务账号 key，让 owner 或者一个长期在职的 admin 来创建。

### 8.8 走一遍：一个五人团队从注册到全员可用

把前面散在各节的操作按时间顺序串起来。

1. **注册。** 登录 Console，得到一个 **Personal** 工作区，自己是 owner。
2. **建团队工作区。** 顶栏工作区菜单 → **Create Workspace**，起名，比如 Acme。Personal 那个留着做试验。
3. **付钱。** **Settings › Billing** → **Payment methods** → **Add**，选一种方式走完 Stripe 的设置，用 **⋯ › Make default** 设成自动扣款用的那张。**Credits** → **Add credits**，充 $50，实付 $52.61。
4. **接自己的 provider（可选）。** **Providers** → **Connect Provider** → 选 provider、填 key → **Test connection** → **Save**。有折扣的去 **Cost Tiers** 改成实付价。
5. **请人。** **Settings › Members** → **Invite Members**，把四个人的邮箱一次贴进去 → **Send invitations**。他们用被邀请的邮箱登录，默认以 Member 加入。
6. **封顶。** **Controls** → **Add policy** → 选 **Entire workspace** → 加一条 **Budget** 规则 → 填月度上限 → **Save**。想给每个人单独封顶，选 **All members**。
7. **开搜索（可选）。** **Integrations** → **Hosted Web Search** → **Set up** → **Enable**。
8. **发规则（可选）。** 要管到成员本机的 provider 和工具，写系统级策略，见第 9 节。
9. **让成员连上。** 每个人在 OpenCode 里跑 `/connect`，选 Acme；再跑 `/models`，应当只看到启用的模型。
10. **接别的 agent（可选）。** `npx @opencode/console setup claude-code`，在浏览器里批准、选工作区。
11. **验收。** 用一个成员账号看 **Activity**，自己的用量和限额在；用 owner 账号看 **Activity › Usage**，按天、按模型、按人的花费在。

第 9 步是整条链的验收点。成员的 `/models` 里少了模型，先查 **Models** 和 **Providers** 里的开关，再查他有没有连对工作区。

## 9 企业管控：策略（Policies）

策略决定 OpenCode 能不能对某个具名资源执行某个动作，写在 `policies` 下，也可以由连上的 Console 工作区下发。它和权限是两套东西：权限是每个 agent 的工具规则，可以 `allow`、`deny`、`ask`；策略只有 `allow` 和 `deny`，从不弹窗，而且只收紧。两者的分工见 [Permission](./07-Permission.md)。

放进系统级配置，用户和项目就改不动：macOS 是 `/Library/Application Support/opencode/opencode.json`（也可用 MDM 下发，域为 `ai.opencode.managed`），Linux 是 `/etc/opencode/opencode.json`，Windows 是 `%ProgramData%\opencode\opencode.json`。

### 9.1 语句与匹配

每条语句三个字段：`action`、`resource`（字符串或通配模式）、`effect`（`allow` 或 `deny`）。匹配用整值通配，`*` 匹配零个或多个字符，`?` 匹配一个字符。**多条命中时后者胜**，没有具体度规则，所以宽的写前面、例外写后面；没有命中就放行。校验不过的语句会被丢弃并在 server 日志里留警告，其余照常生效。以空格加 `*` 结尾的模式还匹配不带参数的值，所以 `shell:git push *` 连光秃秃的 `git push` 也管住。

只放行公司网关的写法，`providers` 配端点，语句让它成为唯一能用的 provider：

```jsonc
{
  "providers": {
    "company-ai": {
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": { "baseURL": "https://ai.company.example/v1" },
    },
  },
  "policies": [
    { "action": "provider.use", "resource": "*", "effect": "deny" },
    { "action": "provider.use", "resource": "company-ai", "effect": "allow" },
  ],
}
```

策略也管工具。`tool.use` 的 resource 写成 `<action>:<value>`，和工具检查的每一个 resource 比对。官方给的写法和各自拦住的东西：

```jsonc
{
  "policies": [
    { "action": "tool.use", "resource": "shell:git push *", "effect": "deny" },
    { "action": "tool.use", "resource": "edit:*.env", "effect": "deny" },
    { "action": "tool.use", "resource": "webfetch:*", "effect": "deny" },
  ],
}
```

| 模式 | 拦住什么 |
| --- | --- |
| `shell:*` | 所有 shell 命令 |
| `read:*/.ssh/*` | 读 SSH 的密钥材料 |
| `external_directory:*` | 访问 Location 或 worktree 之外的任何路径 |
| `subagent:general` | 启动某一个 subagent |
| `github_delete_repository:*` | 某一个 MCP 工具 |
| `*` | 其它还没被拒绝的一切 |

`tool.use` 的 `allow` 只能解除前面更宽的 `deny`，比如先拒掉所有 shell，再给 `git status` 开口子：

```jsonc
{
  "policies": [
    { "action": "tool.use", "resource": "shell:*", "effect": "deny" },
    { "action": "tool.use", "resource": "shell:git status *", "effect": "allow" },
  ],
}
```

结果是 `git status` 回到 agent 自己的 `shell` 规则去判，其余命令一律拦。

策略的边界官方也划了：它不配置端点和凭据，也不能让一个本来用不了的 provider 变得能用；它不给插件代码沙箱，被拒的 provider 是在正常的 provider 和模型路径上被拦下的。另外，Console 插件和策略插件不能从 `plugins` 里禁用。

### 9.2 八种 action

下面这张表解决的问题是：一条策略能管哪八类东西，resource 各写成什么样子，拒绝之后实际发生什么。写策略时对着它找 action。

| action | resource 是什么 | deny 之后 |
| --- | --- | --- |
| `provider.use` | provider ID | provider 从目录和模型选择里消失，有凭据也没用 |
| `tool.use` | `<action>:<value>` | 命中的权限检查直接失败，报 `Blocked by configuration policy`，`ask` 和「Allow always」都救不回来 |
| `integration.connect` | integration ID | `/connect` 里不再列出，也连不上 |
| `integration.use` | `<integration>#<account>` | 该 integration 提供的 provider、模型、搜索、MCP 和配置全部不可用 |
| `mcp.use` | MCP server 的配置名 | server 被移除 |
| `skill.use` | skill 的 ID | skill 被移除 |
| `plugin.use` | 插件的不带版本号的包名或绝对路径 | 插件不加载 |
| `websearch.use` | 搜索 provider ID | 被拒的 provider 移除；全拒后 `websearch` 工具不再提供 |

integration 是 `/connect` 里能连的任何东西：Console（`opencode`）、provider（如 `anthropic`）、搜索服务（如 `exa`）。没关联账号时 resource 就是 ID 本身，未登录的免费档是 `opencode`。`tool.use` 的 `allow` 只用来解除前面更宽的 `deny`，从不直接授权。

只允许一个 Console 工作区、别的都不许连，是 Enterprise 页给出的写法：

```jsonc
{
  "policies": [
    { "action": "integration.connect", "resource": "*", "effect": "deny" },
    { "action": "integration.connect", "resource": "opencode", "effect": "allow" },
    { "action": "integration.use", "resource": "*", "effect": "deny" },
    { "action": "integration.use", "resource": "opencode#org_01M3CAP8H43Z49CER6NT0Y3ZF1", "effect": "allow" },
  ],
}
```

四条各管一件事。第一条让 `/connect` 里什么都不列；第二条只放出 Console，成员才能登录；第三条把所有 integration 提供的东西都拒掉，包括免费档、个人的 Console 账号、别的组织、环境变量里的 API key 和 `opencode.json` 里的 provider；第四条只放行你的工作区。`org_…` 换成你的组织 ID。好处是之后在工作区里增减 provider、MCP server、搜索，不用重新下发配置。

只有托管策略才能扣住一个 integration 下发的 MCP server 和配置；integration 自己的策略，无论哪种情况都照常生效。

`websearch.use` 的 resource 是搜索 provider 的 ID：Console 的 OpenCode Web Search 是 `opencode`，内置的如 `exa`、`firecrawl`、`parallel`、`tavily`、`tinyfish`，或者插件加进来的 provider 的 ID。被拒的 provider 即使没有 API key 也能用（如 Exa 和 TinyFish），照样移除。

上线后按官方的验收办法走一遍：以普通用户的身份跑 `/connect` 和 `/models`，确认只出现你放行的东西；再看一眼 server 日志有没有警告。

### 9.3 优先级与版本

普通配置是「最近的赢」，策略反过来：越宽的配置越后评估，能覆盖更窄的。优先级从高到低是：macOS 托管偏好、系统 `opencode.json(c)`、已连接的 Console 工作区、全局 `~/.config/opencode/opencode.json(c)`、目录上的直接 `opencode.json(c)`、`.opencode/opencode.json(c)`。你在全局拒绝的 provider，仓库里的 `allow` 救不回来。Console 工作区的策略约每分钟拉取一次；Console 不可达时，上一次的语句继续有效。

六层优先级对应的来源如下：

| 优先级 | 来源 |
| --- | --- |
| 1（最高） | macOS 托管偏好（`/Library/Managed Preferences/ai.opencode.managed.plist`） |
| 2 | 系统 `opencode.json(c)`（`/Library/Application Support/opencode`、`/etc/opencode`、`%ProgramData%\opencode`） |
| 3 | 已连接的 Console 工作区 |
| 4 | 全局 `~/.config/opencode/opencode.json(c)` |
| 5 | 目录上直接的 `opencode.json(c)`，外层目录压过内层 |
| 6（最低） | `.opencode/opencode.json(c)`，外层目录压过内层 |

同一个文件内部，语句按书写顺序生效。

工作区在 Console 里设置的 Providers 和 Tools 规则，会被编译成普通的 `policies` 语句放进工作区配置。这份配置的层级排在托管偏好和系统文件之下，于是组织的 `deny` 不能被仓库或用户的 `allow` 解除，组织的 `allow` 可以解除更低层的 `deny`。来自工作区的拒绝会点名工作区，报的是 `Blocked by Acme's policy`。

语句跟着连接的账号走，连接一变，语句就变：

| 事件 | 结果 |
| --- | --- |
| Console 的策略变更 | 下一次拉取时生效，大约每分钟一次 |
| 切到另一个工作区 | 语句替换成那个工作区的 |
| 断开连接 | 语句清空 |
| Console 不可达 | 这个连接上一次的语句继续有效 |

所以「断开连接」等于「清空策略」。

`integration.connect`、`integration.use`、`mcp.use`、`skill.use`、`plugin.use` 需要 2.2.3 及以上的客户端，`websearch.use` 需要 2.2.6，旧客户端会忽略它们。升级时注意：一条 `integration.use` `*` 的宽 deny 现在拦的是全部 provider（含免费档），不再拦 MCP、skill 和插件，要保留旧含义就拆成 `mcp.use`、`skill.use`、`plugin.use` 三条。

更早的版本把策略写在 `experimental.policies` 下，这个键现在还能用，会合并进 `policies`。V1 的 `enabled_providers` 和 `disabled_providers` 两个列表，用 `provider.use` 取代。

策略对 provider 的效力不看它是怎么来的：目录数据、环境变量、保存的账号、内置插件、配置文件，一视同仁。

## 10 踩坑清单

| # | 症状 | 原因 | 解法 |
| --- | --- | --- | --- |
| 1 | 请求返回 `429`，找不到是哪条预算拦的 | 响应不点名预算 | 到 **Activity › Logs** 打开该请求看 |
| 2 | 移除成员后，某个服务账号的调用失效了 | 他创建的 key（含服务账号的 key）被一并吊销 | 用别人创建的 key，或重新签发 |
| 3 | 改了 provider 的 Base URL 后，自建网关收不到 `x-opencode-actor` | 改 Base URL 会关掉 Send identity | 重新打开；`/models` 路由别要求该 header |
| 4 | 改了策略的 deny，客户端没反应 | 语句校验不过被丢弃；或客户端版本太低 | 看 server 日志的警告；按 9.3 核对版本 |
| 5 | 别的 agent 调免费档模型，返回 `403` | 免费档的对话模型只在 OpenCode 里开放 | 换付费模型，或者订阅 Go |
| 6 | Go 的模型调不了，返回 `403` 和 `EntitlementError` | key 所在的工作区没有有效的 Go 订阅，或者这把 key 不在 Go 的覆盖范围内 | 用订阅了 Go 的工作区的 key；Go 和 Go Plus 用订阅者的个人 key 或服务账号 key，Go Teams 用任意成员的个人 key |
| 7 | Go 里找不到某个模型 | 工作区隐私设置默认拦截会用请求数据训练的付费端点，地区限欧洲和美国 | owner 或 admin 到 **Settings › Privacy** 放开 |
| 8 | 支出略超预算上限 | 预算在请求开始时检查，进行中的请求会跑完 | 预期行为，要硬顶就留余量 |
| 9 | 用额度付的 Go 续费失败 | 周期结束时余额不够；最后一次重试仍失败，Go 才终止 | 在 1、3、7 天的重试窗口内充值 |
| 10 | SSO 配错，管理员进不了设置 | admin 和 member 必须经 SSO 登录 | 用 owner 账号登录，owner 可以不走 SSO |
| 11 | 目录同步加不进人 | 工作区有 Go 订阅，或者这个人的邮箱域名没验证 | 手动邀请；先验证域名 |

几条的因果再展开。

第 1 条的背景：一条请求要同时塞进所有适用的预算，工作区的、全体成员的、个人的都可能同时管着它。响应只说明是策略预算失败，不说是哪一条，所以只能到 **Activity › Logs** 打开这条请求看。

第 2 条的根在 key 的归属按「谁创建」算。服务账号是共享的，但账号上的每一把 key 仍有创建者；创建者离开工作区，他创建的 key 全部吊销，同一个服务账号上别人创建的 key 不受影响。所以 CI 用的 key 让 owner 或者一个长期在职的 admin 来创建。

第 4 条之外还有一个更隐蔽的原因：策略生效了，但被更高优先级盖住了。工作区的 `deny` 会被系统配置文件里的 `allow` 解除，因为后者层级更高。排查时按 9.3 的表从上到下看一遍。

## 11 怎么选

下面这张表解决的问题是：按用量的形态和合同的情况，在 Console 的几种付钱方式里选一个。

| 你的情况 | 用这个 | 别用 |
| --- | --- | --- |
| 用量小、想随用随停 | Console 按量付费 | 包月 |
| 主要用开源模型，用量稳定 | Go 或 Go Plus | 按量付费 |
| 团队里每个人都要有额度上限 | Go Teams，每人一份额度 | Go / Go Plus，只覆盖订阅者本人 |
| 已和厂商签了合同、拿到折扣 | 自带 provider，并把价格改成实际价 | 再走 Console 目录 |

几组相邻选项的推理过程：

- **按量付费还是 Go。** 按量付费能用目录里的全部模型、随用随停，账单随上下文长度和缓存命中浮动。Go 是包月额度，只覆盖 Go 的模型列表；额度按美元计，但有 5 小时和每周两道限制，工作区的隐私设置还会卡掉一部分模型。用量不稳定，或者要用目录里的闭源模型，按量付费；每天都跑 agent、主要用开源模型，Go。
- **Go、Go Plus 还是 Go Teams。** 看覆盖谁。Go 和 Go Plus 只覆盖订阅者本人和工作区的 API key，团队其他人要么用免费模型，要么花工作区余额；要让每个人都有自己的额度上限，只有 Go Teams。两人起订，每月 $40。
- **个人 key 还是服务账号 key。** 跑在你自己机器上、算你自己账的，用个人 key；跑在 CI 或共享机器上，用服务账号 key，否则创建者一离开，key 跟着被吊销。
- **Console CLI 还是手配 harness。** 想让策略、MCP server、skill、指令一并下发到别的 agent，用 CLI；只想借用模型，手配两个变量或几行配置就够。

读完这篇之后的路线：

- 模型 ID 的写法、`opencode.jsonc` 里怎么配 provider，看 [Provider](./04-Provider.md) 和 [配置详解](./13-配置详解.md)。
- `websearch` 工具的权限和禁用方法，看 [Web 搜索与网络](./19-Web搜索与网络.md)；第 5 节讲的只是 Console 托管的那一个 provider。
- 策略和权限的分工，看 [Permission](./07-Permission.md)；Console MCP server 加进 OpenCode 之后的用法，看 [MCP](./08-MCP.md)。
- 你自己起的 OpenCode server 的接口，和本文的 Console API 是两套东西，看 [Server 与 API](./20-Server与API.md)。

## 参考来源

以下均为 OpenCode 官方文档，2026-11-23 抓取，2026-11-24 核实：

- Console 各页，前缀 `https://opencode.ai/docs/console/`：models、providers、websearch、go、members、sso、scim、budgets、billing
- https://opencode.ai/docs/enterprise
- https://opencode.ai/docs/policies
- Harnesses 总览页、Claude Code / Codex / Hermes / Pi / Raycast 五个接入页、Console API 概览页、Workspaces 页（前缀 `https://opencode.ai/docs/console/`），2026-11-26 补核

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
