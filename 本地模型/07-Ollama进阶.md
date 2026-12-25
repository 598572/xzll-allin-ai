# Ollama 进阶：思考、结构化输出、决策、视觉、嵌入、语音、工具调用与云端用法

> 对照 Ollama 官方文档核实（文档索引 <https://docs.ollama.com/llms.txt> 及其下 Thinking、Structured Outputs、Decision、Vision、Embeddings、Speech、Tool calling、Web search、Cloud、System One API、Embed API、Context length、Importing a Model、Hardware support 各页），核实日期 **2026-11-24**；版本以官方为准。

安装与日常运行看 `./02-Ollama桌面级部署.md`，把本地模型接进编码工具看 `./05-接入编码工具.md`。这一篇只做一件事：把 Ollama 在「跑一个对话模型」之外的能力逐个拆开。每个能力按同一个顺序讲：机制、字段、最小可跑请求、坑。

先记住一条：各能力的版本门槛和边界不一样，本地与云端也不对等。最典型的是结构化输出，云端模型目前不支持。下表既是目录，也是排查时的第一眼。

## 0. 能力地图

| 能力 | 入口 | 版本门槛 | 跑在哪 | 一句话定位 |
| --- | --- | --- | --- | --- |
| 思考模式 | `/api/chat`、`/api/generate` 的 `think` 字段 | 官方未注明 | 本地模型 | 推理过程与最终答案分字段返回 |
| 结构化输出 | `format` 字段 | 官方未注明 | 仅本地，云端不支持 | 用 JSON Schema 约束回复 |
| 决策（System One） | `POST /v1/systemone` | v0.35.0 起；Clef 看图 v0.35.1 起；云端 v0.40.5 起 | 本地或云端 | 分类、是否判断、评分，直接出概率 |
| 视觉 | 消息里的 `images` 数组 | 官方未注明 | 本地模型 | 图文一起问答 |
| 嵌入 | `POST /api/embed` | 官方未注明 | 本地模型 | 文本转向量 |
| 语音 | `POST /v1/audio/speech` | v0.40.9 起 | 本地模型 | 文本转语音，边生成边播 |
| 工具调用 | `/api/chat` 的 `tools` 字段 | 官方未注明 | 本地模型 | 模型决定何时调用你的函数 |
| Web search | `POST https://ollama.com/api/web_search`、`/api/web_fetch` | 官方未注明 | Ollama 云端 | 联网搜索与网页正文抓取 |
| 云端模型 | `ollama signin` 加 `:cloud` 标签 | 官方未注明 | Ollama 云端 | 不下载权重也能跑更大的模型 |

## 1. 思考模式（Thinking）

### 1.1 机制

支持思考的模型会额外输出一个 `thinking` 字段，把推理过程和最终答案分开。官方给了三个用途：审计模型的步骤、在界面上做「思考中」的展示、只要最终答案时把推理整段藏掉。支持思考的模型清单在官方模型库的 thinking 分类页：<https://ollama.com/search?c=thinking>。

两个接口的字段名不同，别记混：

| 接口 | 推理内容 | 最终答案 |
| --- | --- | --- |
| `/api/chat` | `message.thinking` | `message.content` |
| `/api/generate` | `thinking` | `response` |

### 1.2 先查模型支持什么：`/api/show`

思考控件因模型而异。先别写死参数，打一次 `/api/show`，看模型支持哪些取值、默认用哪个：

```shell
curl http://localhost:11434/api/show -d '{
  "model": "gpt-oss"
}'
```

响应顶层有一个 `thinking` 对象：

```json
{
  "thinking": {
    "values": ["low", "medium", "high"],
    "default": "medium"
  }
}
```

读法：

| 元数据 | 含义 |
| --- | --- |
| `values` 里是布尔值 | 开关型控件，只有 `true` 或 `false` |
| `values` 里是字符串 | 模型自定义的档位名 |
| `default` | 不传 `think` 时实际使用的值 |
| `values: [false]` | 模型不支持思考 |
| 响应里没有 `thinking` | 模型没有思考元数据，但仍可能按既有行为去思考 |

### 1.3 开关：`think` 字段

在 chat 或 generate 请求里设置 `think`：

| 取值 | 行为 |
| --- | --- |
| `true` | 要求输出思考 |
| `false` | 要求不输出思考；关不掉的模型退到它支持的最低档 |
| `null` | 用模型默认值 |
| 字符串 | 选一个档位，必须与 `/api/show` 返回的 `values` 完全一致；数字不支持 |

模型如果按 `/api/show` 的元数据解析档位，Ollama 会原样应用受支持的档位名；不受支持的档位名走模型默认值。所以档位名不是「随便写个 high 就行」，要以查询结果为准。

### 1.4 最小请求

```shell
curl http://localhost:11434/api/chat -d '{
  "model": "qwen3",
  "messages": [{
    "role": "user",
    "content": "How many letter r are in strawberry?"
  }],
  "think": true,
  "stream": false
}'
```

Python SDK 把两部分读成分开的字段：

```python
from ollama import chat

response = chat(
  model='qwen3',
  messages=[{'role': 'user', 'content': 'How many letter r are in strawberry?'}],
  think=True,
  stream=False,
)

print('Thinking:\n', response.message.thinking)
print('Answer:\n', response.message.content)
```

### 1.5 流式：两段内容分开渲染

流式下，推理 token 先到，答案 token 后到，两者在同一个流里交错出现。做法是：看到第一个带 `thinking` 的分块就开一段「思考」区域，等 `message.content` 出现再切到最终回复。

```python
from ollama import chat

stream = chat(
  model='qwen3',
  messages=[{'role': 'user', 'content': 'What is 17 × 23?'}],
  think=True,
  stream=True,
)

in_thinking = False

for chunk in stream:
  if chunk.message.thinking and not in_thinking:
    in_thinking = True
    print('Thinking:\n', end='')

  if chunk.message.thinking:
    print(chunk.message.thinking, end='')
  elif chunk.message.content:
    if in_thinking:
      print('\n\nAnswer:\n', end='')
      in_thinking = False
    print(chunk.message.content, end='')
```

这段代码的要点只有一个布尔状态：进入思考段时置真，进入答案段时置假。界面上的「思考中」动画就是靠它切换的。

### 1.6 命令行里的开关

官方文档里命令行侧只出现一个开关：`--hidethinking`。官方用它把对话模型的回答直接送给语音模型，中间不夹推理内容：

```shell
ollama run gemma4 --hidethinking "Tell me a fun fact about owls in two sentences." | ollama run phonon
```

在命令行里开启思考或指定档位的参数，官方文档没有列出，以官方 CLI 文档为准。

### 1.7 踩坑

| 症状 | 原因 | 解法 |
| --- | --- | --- |
| 传了档位名，输出却没变化 | 该模型的 `thinking.values` 里没有这个档位，Ollama 退回默认值 | 先打 `/api/show`，照 `values` 原样填 |
| `think` 传了数字，不生效 | 数字不支持 | 用 `true`、`false`、`null` 或字符串档位 |
| 设了 `think: false`，仍有推理输出 | 模型关不掉思考，按规则退到最低档 | 换支持关闭的模型，或在客户端丢弃 `thinking` 字段 |
| 响应里找不到 `thinking` | 模型不支持思考，或没有思考元数据 | 用 `/api/show` 确认；换 thinking 分类里的模型 |
| 界面上推理和答案混在一起 | 流式没有按字段切分 | 用 1.5 的状态：首个 `thinking` 分块开段，首个 `content` 分块切段 |
| 工具调用多轮后模型「忘了」自己想过什么 | 回传 assistant 消息时丢了 `thinking` | 把累积的 `thinking`、`content`、`tool_calls` 一起回传，见 7.4 |

## 2. 结构化输出（Structured Outputs）

### 2.1 机制与两条限制

结构化输出让你把一个 JSON Schema 压在模型的回复上，用来稳定地抽取结构化数据、描述图片，或让每条回复格式一致。约束发生在生成阶段，模型只能输出满足约束的内容，所以比「在提示词里求它输出 JSON」可靠得多。

开工前先记两条官方说明：

- Ollama 的云端模型目前不支持结构化输出。
- 官方建议把同一份 JSON Schema 也以字符串形式放进提示词，让模型的回答有「落地」依据。Schema 负责格式，提示词负责内容，两个都要给。

### 2.2 两档用法

`format` 字段有两档：

| `format` 取值 | 保证什么 | 不保证什么 | 何时用 |
| --- | --- | --- | --- |
| `"json"` | 输出是合法 JSON | 字段名、字段类型 | 只要一段能被解析的 JSON，字段无所谓 |
| JSON Schema 对象 | 按约束输出字段 | 字段内容的真实性 | 要固定字段，要直接映射成对象 |

第一档，最小请求：

```shell
curl -X POST http://localhost:11434/api/chat -H "Content-Type: application/json" -d '{
  "model": "gpt-oss",
  "messages": [{"role": "user", "content": "Tell me about Canada in one line"}],
  "stream": false,
  "format": "json"
}'
```

第二档，把 Schema 交给 `format`：

```shell
curl -X POST http://localhost:11434/api/chat -H "Content-Type: application/json" -d '{
  "model": "gpt-oss",
  "messages": [{"role": "user", "content": "Tell me about Canada."}],
  "stream": false,
  "format": {
    "type": "object",
    "properties": {
      "name": {"type": "string"},
      "capital": {"type": "string"},
      "languages": {
        "type": "array",
        "items": {"type": "string"}
      }
    },
    "required": ["name", "capital", "languages"]
  }
}'
```

### 2.3 用 Pydantic 或 Zod 定义 Schema，顺手做校验

官方的建议是：用 Pydantic（Python）或 Zod（JavaScript）定义 Schema，这样同一份定义还能复用来做校验。

Python 这边把 `model_json_schema()` 交给 `format`，拿到回复后再用 `model_validate_json` 校验：

```python
from ollama import chat
from pydantic import BaseModel

class Country(BaseModel):
  name: str
  capital: str
  languages: list[str]

response = chat(
  model='gpt-oss',
  messages=[{'role': 'user', 'content': 'Tell me about Canada.'}],
  format=Country.model_json_schema(),
)

country = Country.model_validate_json(response.message.content)
print(country)
```

一个更贴近实际的抽取例子，嵌套对象加可空字段：

```python
from ollama import chat
from pydantic import BaseModel

class Pet(BaseModel):
  name: str
  animal: str
  age: int
  color: str | None
  favorite_toy: str | None

class PetList(BaseModel):
  pets: list[Pet]

response = chat(
  model='gpt-oss',
  messages=[{'role': 'user', 'content': 'I have two cats named Luna and Loki...'}],
  format=PetList.model_json_schema(),
)

pets = PetList.model_validate_json(response.message.content)
print(pets)
```

JavaScript 这边用 Zod 的 `z.toJSONSchema()`，回复用 `Country.parse`：

```javascript
import ollama from 'ollama'
import * as z from 'zod'

const Country = z.object({
  name: z.string(),
  capital: z.string(),
  languages: z.array(z.string()),
})

const response = await ollama.chat({
  model: 'gpt-oss',
  messages: [{ role: 'user', content: 'Tell me about Canada.' }],
  format: z.toJSONSchema(Country),
})

const country = Country.parse(JSON.parse(response.message.content))
console.log(country)
```

### 2.4 规则与边界

- Schema 用的是标准 JSON Schema。官方示例里出现的关键字是 `type`、`properties`、`required`、`items`。
- 从 Pydantic 一侧看，嵌套对象数组（`pets: list[Pet]`）、可空字段（`color: str | None`）、枚举（`Literal['Morning', 'Afternoon', 'Evening', 'Night']`）都能自然生成 Schema。
- 结构化输出在 OpenAI 兼容 API 里走的是 `response_format`。
- 想要更确定的结果，把温度调低，官方给的例子是调到 `0`。
- 官方文档没有给出的：支持的关键字全集，以及 `pattern`、数值范围这类约束是否被强制执行。这一点以官方为准，上线前拿反例自己测一遍。

### 2.5 踩坑

| 症状 | 原因 | 解法 |
| --- | --- | --- |
| JSON 合法，但字段名不对 | 只用了 `format: "json"`，没有 Schema | 传 Schema 对象 |
| 在云端模型上 Schema 不生效 | 云端不支持结构化输出 | 换本地模型；或在客户端做校验加重试 |
| 字段取值跑到枚举外或内容跑偏 | 只靠解码约束，内容没有依据 | 把 Schema 也写进提示词，温度调到 `0` |
| 解析失败直接让程序崩掉 | 没做校验 | 用 Pydantic 或 Zod 校验，失败就走重试 |

## 3. 决策（System One）

### 3.1 它解决什么

System One 用来对一段「状态」（`state`）做三类判断：选标签、回答是否、按量表打分。和让对话模型写一段话再解析相比，它直接返回每个候选的概率，内部生成的 token 很少，官方示例里 `output_tokens` 是 1 或 0。决策模型清单在官方模型库的 decision 分类页：<https://ollama.com/search?c=decision>。

### 3.2 准备

- Ollama v0.35.0 或更高版本。
- 下载模型：`ollama pull nimble`。
- 决策模型有 Nimble、Tev1、Clef、Clef Flash。Clef 系列还能判断图片，需要 v0.35.1 或更高版本。
- 本地请求不需要 API key。

### 3.3 命令行

`ollama run` 可以直接对一段状态提问。状态可以是文本或 JSON，用管道送入或写在模型名后面。每个问题用 `--ask` 提出；默认回答是或否，除非你跟着用 `--choice` 给出候选标签，或用 `--level` 给出评分档位。

```shell
# 是否问题
ollama run nimble --ask "Is a refund being requested?" < ticket.txt

# 选标签
ollama run nimble --ask "Which team should handle this?" \
  --choice billing="Payments and refunds" \
  --choice technical="Software problems" < ticket.txt

# 按量表打分，档位从低到高
ollama run nimble --ask "How urgent is this?" \
  --level "Routine" \
  --level "Soon" \
  --level "Immediate" < ticket.txt

# 一次问多个问题
ollama run nimble --ask "Is a refund being requested?" \
  --ask "Which team should handle this?" \
  --choice billing="Payments and refunds" \
  --choice technical="Software problems" \
  --ask "How urgent is this?" \
  --level "Routine" \
  --level "Soon" \
  --level "Immediate" < ticket.txt

# 用 JSON 文件当状态，用反引号引用它的字段
ollama run nimble --ask 'Is a refund being requested in `body`?' < ticket.json

# 用 Clef 判断图片
ollama run clef ./receipt.png --ask "Is this a restaurant receipt?"

# 打印完整响应
ollama run nimble --ask "Is a refund being requested?" --format json < ticket.txt
```

每个答案单独占一行。是否问题显示更可能的答案及其概率，标签显示该标签的概率，评分显示最可能的档位、它的概率和量表上的分值：

```text
Is a refund being requested?    yes      97%
Which team should handle this?  billing  91%
How urgent is this?             Soon     64%  1.2 / 2
```

不给状态直接运行 `ollama run nimble` 会进入交互模式：第一条消息是状态，之后每一行都是一个关于它的是否问题，可以一次粘贴多条；`/clear` 重新开始。带了 `--ask` 时，每条消息都是一个新的状态，问题针对它作答。

### 3.4 API：请求字段

最小请求，选标签：

```shell
curl http://localhost:11434/v1/systemone \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "nimble",
    "state": "Our checkout has returned 500 errors since 9am.",
    "questions": {
      "label": {
        "type": "choice",
        "instructions": "Which label fits this ticket?",
        "criteria": {
          "billing": "Payments and refunds",
          "bug": "Software errors",
          "account": "Login and account access"
        }
      }
    }
  }'
```

请求字段：

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `model` | string | 是 | 为 System One 训练的模型，如 `nimble`；走云端写 `clef:cloud` |
| `state` | string、object 或 array | 是 | 非空字符串，或会被序列化成 JSON 文本的对象、数组；不会被当成聊天消息或多模态输入来解释 |
| `questions` | object | 是 | 1 到 64 个具名问题，问题名不能为空白；答案不会传给后面的问题 |
| `images` | string 数组 | 否 | base64 编码的图片，所有问题共享，按请求顺序；需要带视觉的模型，如 Clef；支持音频输入的模型在这里也可以放 WAV 片段；不支持 URL 和 data URL |
| `keep_alive` | string 或 number | 否 | 请求结束后模型保留多久：时长字符串（如 `5m`）或秒数；0 表示请求后卸载；负数表示一直保留；默认用服务端的 keep-alive 设置，未配置时为 `5m` |

三种问题类型：

| 类型 | 必填字段 | `criteria` 的形态 | 返回 |
| --- | --- | --- | --- |
| `choice` | `type`、`instructions`、`criteria` | 对象：选项名到描述的映射；值为 `null` 表示裸标签；键不能为空 | 最可能的选项、每个选项的概率、`confidence` |
| `noul` | `type`、`instructions` | 可选对象：`"false"` 与 `"true"` 两种结果的描述；省略的项用模型默认描述 | `true` 的概率，0 到 1 |
| `score` | `type`、`instructions`、`criteria` | 数组：2 到 10 条描述，从最低档到最高档 | 概率加权后的分值、`legend`、各档概率、`confidence` |

`choice` 的候选数有两个口径：API 规范层面是 2 到 255 个键，并注明实际上限取决于模型；官方指南给的范围是 2 到 26 个带描述的选项。并列时按模型的选项顺序取。

### 3.5 三种问题怎么算

评分是各档概率的加权平均，权重是从 0 开始的档位下标。以紧急度为例：

```text
score = 0 × P(Routine) + 1 × P(Soon) + 2 × P(Immediate)
```

假设三档概率是 0.10、0.64、0.26，分值就是 0 × 0.10 + 1 × 0.64 + 2 × 0.26 = 1.16，约等于命令行示例里的「1.2 / 2」。分值不会取整到某一档，也不会归一化到 0 到 1；10 档时最高可以到 9。

`choice` 和 `score` 带 `confidence`，衡量模型偏向一个答案的程度，公式是 `1 - H(p) / ln(N)`，其中 `H(p)` 是熵，`N` 是候选数。拿官方示例算一遍：概率是 `billing` 0.0125、`bug` 0.9781、`account` 0.0093，熵约为 0.1199，除以 `ln(3)` 约 1.0986，得到 0.109，`confidence` 约为 0.891，与官方返回的 0.8906 一致，差异来自概率本身是四舍五入后的值。

这个数的含义只有一条：0 表示均匀分布，接近 1 表示一个候选占主导。官方两次强调，它不是校准过的正确率，高不代表答案一定对。

### 3.6 一次问多个问题

不同类型可以放在同一个请求里，共用同一份状态：

```shell
curl http://localhost:11434/v1/systemone \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "nimble",
    "state": {"ticket": "I was charged twice. Please refund the extra payment."},
    "questions": {
      "refund": {
        "type": "noul",
        "instructions": "Is the customer requesting a refund?",
        "criteria": {
          "false": "No refund is requested",
          "true": "The customer requests a refund"
        }
      },
      "urgency": {
        "type": "score",
        "instructions": "How urgently does this ticket need a response?",
        "criteria": [
          "Routine: no time pressure",
          "Soon: a customer is inconvenienced",
          "Immediate: a critical service is unavailable"
        ]
      }
    }
  }'
```

官方给出的结果是退款概率 `0.9989`，紧急度分值 `0.8308`（0 到 2 量表，已四舍五入）。结果会随模型和配置变化。

注意两点：`state` 可以直接是对象；问题之间互不影响，后面的问题拿不到前面的答案，需要依赖前一步结果的判断要分两次请求。

### 3.7 看图判断

Clef 和 Clef Flash 在状态之外读图。`images` 里放 base64 编码的 PNG、JPEG 或 WebP，所有问题共享这些图片，按请求顺序排列。URL 和 data URL 都不接受。`state` 仍然必填，它提供判断所需的上下文。

```shell
curl http://localhost:11434/v1/systemone \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "clef-flash",
    "state": "A user took this screenshot and wants to know what it shows.",
    "images": ["<base64-encoded image>"],
    "questions": {
      "has_ollama": {
        "type": "noul",
        "instructions": "Does this image contain Ollama?"
      },
      "app": {
        "type": "choice",
        "instructions": "Which application is shown in this screenshot?",
        "criteria": {
          "vscode": "Visual Studio Code",
          "terminal": "A terminal emulator",
          "browser": "A web browser",
          "other": "A different application"
        }
      }
    }
  }'
```

示例响应：

```json
{
  "model": "clef-flash",
  "answers": {
    "has_ollama": {"type": "noul", "noul": 0.959},
    "app": {
      "type": "choice",
      "choice": "vscode",
      "probabilities": {"vscode": 0.966, "other": 0.017, "browser": 0.010, "terminal": 0.007},
      "confidence": 0.868
    }
  },
  "usage": {"input_tokens": 677, "output_tokens": 0}
}
```

### 3.8 响应字段

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `model` | string | 请求里的模型名 |
| `answers` | object | 以问题名为键 |
| `answers.<问题>.choice` | string | 概率最高的选项名；并列时按模型的选项顺序取 |
| `answers.<问题>.noul` | number | `true` 的概率，0 到 1；是数字，不是布尔值 |
| `answers.<问题>.score` | number | 从 0 开始的档位下标的概率加权平均，范围 0 到 9 |
| `answers.<问题>.legend` | object | 仅评分有：以字符串形式的下标为键，值是档位描述 |
| `probabilities` | object | 在给定候选上归一化，合计为 1（受浮点精度影响）；评分里以字符串下标为键 |
| `confidence` | number | 0 到 1，分布集中度；不是校准过的正确率 |
| `usage.input_tokens` | integer | 总评估输入 token，含图片占位；模型分开给各问题打分时，共享上下文会重复计数 |
| `usage.output_tokens` | integer | 打分内部生成的 token，含前缀准备和重试；可能超过问题数；不是 JSON 响应的长度 |

概率与 `confidence` 在示例里保留四位小数。

### 3.9 限制

只返回一个 JSON 响应；不支持流式、视频、工具和生成控制项。

| 项 | 本地 | 云端 |
| --- | --- | --- |
| 鉴权 | 不需要 API key | 付费套餐或已购买的用量额度 |
| 问题数 | 1 到 64 个 | 最多 64 个 |
| 问题名 | 不能为空白 | 最多 100 个 ASCII 字母、数字、`_`、`.`、`-` |
| 文本与 Schema | 合计不超过 64 KiB，不含图片 | 输入必须在模型 65,536 token 的上下文内，超出直接拒绝 |
| 整个请求 | 不超过 32 MiB，含 base64 与 JSON | 不超过 13 MiB |
| 图片 | base64 的 PNG、JPEG、WebP | 最多 4 张，每张不超过 4 MiB 和 1600 万像素，合计不超过 8 MiB |
| 截断 | 输入从不截断 | 输入从不截断 |
| 上下文 | 完整输入必须装进已加载的上下文窗口；Nimble 和 Tev 做评分还需要两个 token 位置 | — |
| 计费 | — | 按输入 token 计费，价格见 Ollama 定价页 |

### 3.10 云端用法

Clef 也能在 Ollama 云端运行，需要付费套餐或已购用量额度。两种走法：

```shell
# 经本地服务转发：本地 Ollama 需 v0.40.5 或更高，且已登录 ollama.com
curl http://localhost:11434/v1/systemone \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "clef:cloud",
    "state": "Our checkout has returned 500 errors since 9am.",
    "questions": {
      "urgent": {
        "type": "noul",
        "instructions": "Does this ticket need attention within the hour?"
      }
    }
  }'

# 直连 ollama.com：带 API key，模型名不带 :cloud
curl https://ollama.com/v1/systemone \
  -H "Authorization: Bearer $OLLAMA_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "clef",
    "state": "Our checkout has returned 500 errors since 9am.",
    "questions": {
      "urgent": {
        "type": "noul",
        "instructions": "Does this ticket need attention within the hour?"
      }
    }
  }'
```

### 3.11 报错码

| 状态码 | 含义 | 怎么处理 |
| --- | --- | --- |
| `400` | 请求无效；模型或 runner 不支持；渲染后的提示超过已加载的上下文或云端模型的 token 上限 | 换 System One 模型；缩短 `state`；调大上下文 |
| `401` | 请求云端模型但未登录，或 API key 无效 | 经本地服务时响应里带 `signin_url`，照着登录；直连时检查 key |
| `402` | 云端模型不在 Free plan 内，或付款失败 | 加用量额度或升级 |
| `404` | 模型找不到 | 先 `ollama pull` 本地模型 |
| `413` | 本地文本与 Schema 超过 64 KiB 或请求超过 32 MiB；云端请求超过 13 MiB 或超出上下文 | 缩小状态；示例报错为 `text and schema must not exceed 64 KiB` |
| `500` | 模型加载、渲染或打分失败 | 看服务端日志，确认 Ollama 版本满足 3.2 的门槛 |

### 3.12 踩坑

| 症状 | 原因 | 解法 |
| --- | --- | --- |
| `404` | 模型没下载 | `ollama pull nimble` |
| `clef:cloud` 返回 `401` | 本地服务没登录 | `ollama signin`；或按响应里的 `signin_url` 操作 |
| `402` | Free plan 不含该模型，或付款失败 | 加额度或升级 |
| `413` | 状态太长 | 缩短文本；输入从不截断，超限只会报错 |
| 把 `confidence` 当成准确率 | 它只是分布集中度 | 阈值在自己的数据上标定 |
| 把 `state` 写成聊天消息数组 | `state` 不会被解释为聊天或多模态输入 | 写成一段文本或一个普通 JSON 对象 |
| 第二个问题依赖第一个的答案 | 答案不会传给后面的问题 | 拆成两次请求 |
| 图片传 URL 失败 | 只接受 base64 的 PNG、JPEG、WebP | 先读文件再编码 |
| 想流式或加工具参数 | System One 不支持 | 改用 `/api/chat` |
| 用普通对话模型返回 `400` | 模型不是为 System One 训练的 | 换 decision 分类里的模型 |

## 4. 视觉（Vision）

### 4.1 最快用法

```shell
ollama run gemma4 ./image.png what is in this image?
```

视觉模型在文本之外接受图片，用来描述、分类、回答「图里有什么」这类问题。

### 4.2 API：消息里的 `images` 数组

在消息对象里放一个 `images` 数组。SDK 接受文件路径、URL 或原始字节；REST API 只认 base64 编码的图片数据。这一步最容易漏：直接把本地路径塞进 curl 的 JSON 是不行的。

curl 分三步，官方示例：

```shell
# 1. 下载一张示例图片
curl -L -o test.jpg "https://upload.wikimedia.org/wikipedia/commons/3/3a/Cat03.jpg"

# 2. 编码
IMG=$(base64 < test.jpg | tr -d '\n')

# 3. 发给 Ollama
curl -X POST http://localhost:11434/api/chat \
-H "Content-Type: application/json" \
-d '{
    "model": "gemma4",
    "messages": [{
    "role": "user",
    "content": "What is in this image?",
    "images": ["'"$IMG"'"]
    }],
    "stream": false
}'
```

三条命令各有一个细节：`tr -d '\n'` 去掉 base64 输出的换行，否则 JSON 字符串会坏；`'"$IMG"'` 是因为 JSON 主体在单引号里，变量要用引号拼接的方式接进去；`images` 与 `role`、`content` 在同一层。

Python SDK 直接给路径：

```python
from ollama import chat
# from pathlib import Path

# 传图片路径
path = input('Please enter the path to the image: ')

# 也可以传 base64 编码后的数据
# img = base64.b64encode(Path(path).read_bytes()).decode()
# 或者原始字节
# img = Path(path).read_bytes()

response = chat(
  model='gemma4',
  messages=[
    {
      'role': 'user',
      'content': 'What is in this image? Be concise.',
      'images': [path],
    }
  ],
)

print(response.message.content)
```

JavaScript 同样给路径：

```javascript
import ollama from 'ollama'

const imagePath = '/absolute/path/to/image.jpg'
const response = await ollama.chat({
  model: 'gemma4',
  messages: [
    { role: 'user', content: 'What is in this image?', images: [imagePath] }
  ],
  stream: false,
})

console.log(response.message.content)
```

### 4.3 让输出可用：配上 Schema

视觉模型同样接受 `format` 参数，可以得到确定结构的图片描述。官方的例子：

```python
from ollama import chat
from pydantic import BaseModel
from typing import Literal, Optional

class Object(BaseModel):
  name: str
  confidence: float
  attributes: str

class ImageDescription(BaseModel):
  summary: str
  objects: list[Object]
  scene: str
  colors: list[str]
  time_of_day: Literal['Morning', 'Afternoon', 'Evening', 'Night']
  setting: Literal['Indoor', 'Outdoor', 'Unknown']
  text_content: Optional[str] = None

response = chat(
  model='gemma4',
  messages=[{
    'role': 'user',
    'content': 'Describe this photo and list the objects you detect.',
    'images': ['path/to/image.jpg'],
  }],
  format=ImageDescription.model_json_schema(),
  options={'temperature': 0},
)

image_description = ImageDescription.model_validate_json(response.message.content)
print(image_description)
```

### 4.4 只要判断，不要描述

要的不是一段描述，而是「这张图是不是餐厅小票」这类判断时，用决策模型 Clef，让它直接给概率，见 3.7。两条路的取舍在第 14 节。

### 4.5 踩坑

| 症状 | 原因 | 解法 |
| --- | --- | --- |
| REST 请求里图片没被识别 | 把本地路径或 URL 直接放进了 `images` | REST 只认 base64；路径、URL、原始字节是 SDK 帮你读的 |
| JSON 解析失败 | base64 输出带换行 | `base64 < 文件` 后接 `tr -d '\n'` |
| 变量拼进去是空的 | JSON 主体在单引号里，变量没有展开 | 用官方的 `'"$IMG"'` 拼接方式 |
| 描述每次都不一样 | 没加约束 | 传 Schema，并把 `options` 里的 `temperature` 设为 `0` |
| 只要一个是非判断，却让模型写了一大段 | 用错了能力 | Clef 加 `/v1/systemone` |

## 5. 嵌入（Embeddings）

### 5.1 机制

嵌入把文本变成数值向量。向量可以存进向量库、用余弦相似度搜索、或接进 RAG 流水线。向量长度取决于模型，官方给的典型范围是 384 到 1024 维。

一个关键事实：`/api/embed` 返回的是经过 L2 归一化的单位长度向量。所以两条向量的点积就是余弦相似度，不用自己再除模长。

官方两条经验：大多数语义检索场景用余弦相似度；建索引和查询必须用同一个嵌入模型。选型、数学与重排见 `./08-嵌入重排与语音本地化.md`。

### 5.2 最小请求与批量

单条：

```shell
curl http://localhost:11434/api/embed -d '{
  "model": "embeddinggemma",
  "input": "The quick brown fox jumps over the lazy dog."
}'
```

批量：把 `input` 换成字符串数组，一次请求多条：

```shell
curl http://localhost:11434/api/embed -d '{
  "model": "embeddinggemma",
  "input": [
    "Why is the sky blue?",
    "Why is the grass green?"
  ]
}'
```

### 5.3 请求与响应字段

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `model` | string | 必填 | 模型名 |
| `input` | string 或 string 数组 | 必填 | 一条文本或一组文本 |
| `truncate` | boolean | `true` | 输入超出上下文窗口时是否截断；设为 `false` 则返回错误 |
| `dimensions` | integer | — | 生成多少维的向量 |
| `keep_alive` | string | — | 模型保留时长 |
| `options` | object | — | 运行时选项，见下表 |

`options` 里列出的属性如下，规范同时允许其它字段：

| 选项 | 类型 | 说明 |
| --- | --- | --- |
| `seed` | integer | 随机种子，用于可复现输出 |
| `temperature` | number | 控制随机性，越高越随机 |
| `top_k` | integer | 只从概率最高的 K 个 token 里选 |
| `top_p` | number | 核采样的累积概率阈值 |
| `min_p` | number | token 选择的最小概率阈值 |
| `stop` | string 或 string 数组 | 停止序列 |
| `num_ctx` | integer | 上下文长度，单位是 token |
| `num_predict` | integer | 最多生成多少 token |

响应：

```json
{
  "model": "embeddinggemma",
  "embeddings": [
    [0.010071029, -0.0017594862, 0.05007221, -0.04692972, -0.054916814,
     -0.008599704, 0.105441414, -0.025878139, 0.12958129, 0.031952348]
  ],
  "total_duration": 14143917,
  "load_duration": 1019500,
  "prompt_eval_count": 8
}
```

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `model` | string | 产生向量的模型 |
| `embeddings` | number 的二维数组 | 每条输入对应一个向量 |
| `total_duration` | integer | 生成总耗时，单位纳秒 |
| `load_duration` | integer | 模型加载耗时，单位纳秒 |
| `prompt_eval_count` | integer | 处理的输入 token 数 |

官方 API 页的另外两个示例：

```shell
# 超长输入：返回错误，而不是悄悄截断
curl http://localhost:11434/api/embed -d '{
  "model": "embeddinggemma",
  "input": "Generate embeddings for this text",
  "truncate": false
}'

# 指定维度
curl http://localhost:11434/api/embed -d '{
  "model": "embeddinggemma",
  "input": "Generate embeddings for this text",
  "dimensions": 128
}'
```

### 5.4 `/api/embed` 与旧端点

官方当前的 Embeddings 页与 API 页只写了 `/api/embed`，旧端点的字段没有可核对的原文，两者的差别以官方 API 页为准。新代码直接用 `/api/embed`，理由是它一个端点同时具备下面这些能力：

| 能力 | 说明 |
| --- | --- |
| 单条与批量统一 | `input` 既是字符串也是数组 |
| 超长可控 | `truncate` 决定截断还是报错 |
| 维度可调 | `dimensions` |
| 常驻可调 | `keep_alive` |
| 向量已归一化 | 返回单位长度向量 |

从旧代码迁过来时检查三处：响应键是 `embeddings`，值是向量的数组，单条输入也是二维；向量已是单位长度，别重复归一化；`truncate` 默认是 `true`，长输入默认会被悄悄截断。

### 5.5 命令行与 SDK

```shell
ollama run embeddinggemma "Hello world"
echo "Hello world" | ollama run embeddinggemma
```

命令行输出是一个 JSON 数组。

```python
import ollama

single = ollama.embed(
  model='embeddinggemma',
  input='The quick brown fox jumps over the lazy dog.'
)
print(len(single['embeddings'][0]))  # 向量长度
```

不知道模型是几维时，就打这一行，别去猜。

### 5.6 踩坑

| 症状 | 原因 | 解法 |
| --- | --- | --- |
| 长文本的召回质量差 | `truncate` 默认为 `true`，超出上下文的部分被悄悄截掉 | 设 `truncate: false` 让超限报错，嵌入之前先把长文本切块 |
| 换了查询侧模型后结果全乱 | 建索引和查询用了不同的嵌入模型 | 两端用同一个模型，并把模型名写进索引元数据 |
| 写库时维度对不上 | 把 `embeddings` 当成了一维数组 | `embeddings` 的每个元素才是一条向量 |
| 首次请求很慢 | `load_duration` 是模型加载时间 | 用 `keep_alive` 让模型常驻 |
| 改了 `dimensions` 后查询全错 | 库里的向量是旧维度 | 维度是索引定义的一部分，改了就重建 |

## 6. 语音（Speech）

### 6.1 机制与准备

语音模型把文字读出来。Ollama 边生成边流式输出音频，所以不用等整段文字念完就能开始播放。

- Ollama v0.40.9 或更高版本。
- 下载模型：`ollama pull phonon`。
- Phonon 用的是 Gradium 的 31M 英文 checkpoint，自带 Gradium 的英文音色，如 `Zoey`、`Easton`、`Freya`。不指定音色时用 checkpoint 自己的音色 `default`。
- `ollama show phonon` 列出全部音色。音色名大小写都行，带不带重音符号都行。

### 6.2 命令行

```shell
# 念一段文字
ollama run phonon "Hello from Ollama."

# 选音色
ollama run phonon --voice Zoey "Hi, this is Zoey."

# 念另一个程序的输出
echo "Text from another program works too." | ollama run phonon

# 把对话模型的回答念出来
ollama run gemma4 --hidethinking "Tell me a fun fact about owls in two sentences." | ollama run phonon
```

管道输入的文字是边到边念的，所以对话模型的回答在头一两句生成后就开始播放。

不带文字运行 `ollama run phonon` 会进入 `>>>` 提示符，每按一次回车念一行。Ctrl+C 停止朗读，输入 `/bye` 或按 Ctrl+D 退出。

播放用的是系统自带的播放器：macOS 上是 `afplay`；Linux 上依次找 `paplay`、`pw-play`、`aplay`、`ffplay`，用第一个装了的；Windows 上用 PowerShell。

### 6.3 存成文件、听远程服务器

输出被重定向时，`ollama run` 写出一个 WAV 文件而不是播放。没有扬声器的服务器也能这么用：

```shell
ollama run phonon "Save this to a file." > speech.wav
```

想听远程服务器上的模型，在你自己的电脑上运行 `ollama`，把服务端地址指过去。音频在命令运行的那台机器上播放：

```shell
OLLAMA_HOST=my-server:11434 ollama run phonon "Hello from the server."
```

### 6.4 API

用的是 OpenAI 兼容的 `/v1/audio/speech`：

```shell
curl http://localhost:11434/v1/audio/speech \
  -H "Content-Type: application/json" \
  -d '{
    "model": "phonon",
    "input": "Hello from Ollama.",
    "voice": "default"
  }' --output speech.wav
```

响应是边生成边流的，可以直接边下边播：

```shell
curl -sN http://localhost:11434/v1/audio/speech \
  -H "Content-Type: application/json" \
  -d '{"model": "phonon", "input": "Playback starts while the rest is still being generated."}' \
  | ffplay -nodisp -autoexit -loglevel error -
```

用 OpenAI SDK 的写法，`base_url` 指到 `http://localhost:11434/v1`：

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")

with client.audio.speech.with_streaming_response.create(
    model="phonon",
    voice="default",
    input="Hello from Ollama.",
    response_format="wav",
) as response:
    response.stream_to_file("speech.wav")
```

### 6.5 音频格式与限制

| `response_format` | 输出 |
| --- | --- |
| `wav`（默认） | WAV 文件，16 位、单声道、24 kHz。文件头在长度未知时就写出了，所以大小字段填的是最大值 |
| `pcm` | 原始 16 位小端采样，单声道，24 kHz，没有文件头 |

| 限制 | 说明 |
| --- | --- |
| 输入长度 | `input` 每次请求最多 4,096 个字符；`ollama run` 会替你按段落和句子拆分更长的文本 |
| 文本规范化 | 价格、数字、符号、邮箱地址、URL 会在朗读前拼读出来，`$4.59` 读成「4 dollars and 59 cents」；时间和数字日期按原样读，想读得自然就把日期写全，用 `October 23` 而不是 `10/23`；Emoji、项目符号、`*` 和 `#` 这类 Markdown 标记会被跳过 |
| 不支持的选项 | 其它格式、语速、`instructions` 等模型不支持的选项返回 `400`，而不是被忽略；未知音色返回 `400`，并列出可用音色 |
| 只能合成 | 对语音模型发 chat、completion、embedding 请求都返回 `400` |

`ollama show phonon` 和 `/api/show` 会把模型的能力标为 `speech`，并列出音色（`/api/show` 里的 `voices`）。全部支持字段见官方的 OpenAI compatibility 页。

按格式算一笔账：16 位单声道 24 kHz，每秒是 24,000 × 2 = 48,000 字节，一分钟约 2.88 MB。WAV 头里的长度不可信，要估时长就按字节数除以 48,000。

### 6.6 踩坑

| 症状 | 原因 | 解法 |
| --- | --- | --- |
| 传了语速或 `instructions` 返回 `400` | 模型不支持的选项不会被忽略 | 去掉这些参数 |
| 指定音色返回 `400` | 音色名不存在 | 看报错里列出的可用音色，或 `ollama show phonon` |
| 对 `phonon` 发 `/api/chat` 返回 `400` | 语音模型只做合成 | 用 `/v1/audio/speech` |
| 服务器上没有声音 | 机器没有扬声器，或 Linux 上四个播放器都没装 | 重定向成 WAV；或在本地电脑上用 `OLLAMA_HOST` 连过去 |
| WAV 文件头的大小不对 | 流式输出时长度未知，头部填的是最大值 | 别拿文件头算时长，按字节数估 |
| API 请求长文被拒 | `input` 上限 4,096 字符 | 自己分段，或改用 `ollama run` |
| 日期、金额读得别扭 | 数字按字面读 | 日期写全，金额提前转成文字 |
| 中文合成 | 官方文档里的 Phonon 是英文 checkpoint 和英文音色 | 中文语音模型以官方模型库为准 |

## 7. 工具调用（Tool calling）

### 7.1 请求格式

工具调用让模型调用你的函数，并把结果融进回复。`tools` 是一个数组，每项的形状固定：

```json
{
  "type": "function",
  "function": {
    "name": "get_temperature",
    "description": "Get the current temperature for a city",
    "parameters": {
      "type": "object",
      "required": ["city"],
      "properties": {
        "city": {"type": "string", "description": "The name of the city"}
      }
    }
  }
}
```

`parameters` 就是一个 JSON Schema：`required` 列出必填参数，`properties` 给每个参数的类型和描述。

### 7.2 单次调用

第一步，带上 `tools` 发请求：

```shell
curl -s http://localhost:11434/api/chat -H "Content-Type: application/json" -d '{
  "model": "qwen3",
  "messages": [{"role": "user", "content": "What is the temperature in New York?"}],
  "stream": false,
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "get_temperature",
        "description": "Get the current temperature for a city",
        "parameters": {
          "type": "object",
          "required": ["city"],
          "properties": {
            "city": {"type": "string", "description": "The name of the city"}
          }
        }
      }
    }
  ]
}'
```

第二步，把带 `tool_calls` 的 assistant 消息和你的工具结果一起发回去：

```shell
curl -s http://localhost:11434/api/chat -H "Content-Type: application/json" -d '{
  "model": "qwen3",
  "messages": [
    {"role": "user", "content": "What is the temperature in New York?"},
    {
      "role": "assistant",
      "tool_calls": [
        {
          "type": "function",
          "function": {
            "index": 0,
            "name": "get_temperature",
            "arguments": {"city": "New York"}
          }
        }
      ]
    },
    {"role": "tool", "tool_name": "get_temperature", "content": "22°C"}
  ],
  "stream": false
}'
```

三处容易写错：`function` 里有 `index`；`arguments` 是对象，不是字符串；工具结果的消息 `role` 是 `tool`，并且带 `tool_name`。

### 7.3 并行调用与 Agent 循环

一个问题可以触发多个工具、多次调用。官方的例子问纽约和伦敦的天气和温度，模型一次返回四个调用，`index` 从 0 到 3，四个结果各自用一条 `tool` 消息回传。

Python SDK 可以把函数直接放进 `tools`，它会解析函数签名和 docstring 生成 Schema。安装方式：`pip install ollama -U` 或 `uv add ollama`。

```python
from ollama import chat, ChatResponse

def add(a: int, b: int) -> int:
  """Add two numbers

  Args:
    a: The first number
    b: The second number

  Returns:
    The sum of the two numbers
  """
  return a + b

def multiply(a: int, b: int) -> int:
  """Multiply two numbers

  Args:
    a: The first number
    b: The second number

  Returns:
    The product of the two numbers
  """
  return a * b

available_functions = {
  'add': add,
  'multiply': multiply,
}

messages = [{'role': 'user', 'content': 'What is (11434+12341)*412?'}]
while True:
    response: ChatResponse = chat(
        model='qwen3',
        messages=messages,
        tools=[add, multiply],
        think=True,
    )
    messages.append(response.message)
    print("Thinking: ", response.message.thinking)
    print("Content: ", response.message.content)
    if response.message.tool_calls:
        for tc in response.message.tool_calls:
            if tc.function.name in available_functions:
                print(f"Calling {tc.function.name} with arguments {tc.function.arguments}")
                result = available_functions[tc.function.name](**tc.function.arguments)
                print(f"Result: {result}")
                # 把工具结果加进消息
                messages.append({'role': 'tool', 'tool_name': tc.function.name, 'content': str(result)})
    else:
        # 没有更多工具调用时结束循环
        break
```

循环的结构只有三步：把 `response.message` 追加进消息；有 `tool_calls` 就逐个执行并追加 `tool` 消息；没有就退出。模型自己决定何时调用工具，官方还提醒，告诉模型它处在一个循环里、可以多次调用工具，可能有帮助。循环本身没有轮数上限，生产代码要自己加一个。循环的原理与工具设计见 `../agent开发/02-ReAct循环与工具编排.md` 和 `../agent开发/09-工具设计.md`。

也可以把函数放在字典里一起传：`tools=available_functions.values()`。官方注明，只取 `tool_calls[0]` 的写法只适合只返回单个调用的模型。

### 7.4 流式下的工具调用

流式时，`thinking`、`content`、`tool_calls` 都是分块到达的。要把每一块都收集起来，三个字段一起回传，再附上工具结果：

```python
from ollama import chat

def get_temperature(city: str) -> str:
  """Get the current temperature for a city

  Args:
    city: The name of the city

  Returns:
    The current temperature for the city
  """
  temperatures = {
    'New York': '22°C',
    'London': '15°C',
  }
  return temperatures.get(city, 'Unknown')

messages = [{'role': 'user', 'content': "What is the temperature in New York?"}]

while True:
  stream = chat(
    model='qwen3',
    messages=messages,
    tools=[get_temperature],
    stream=True,
    think=True,
  )

  thinking = ''
  content = ''
  tool_calls = []

  done_thinking = False
  # 累积分块字段
  for chunk in stream:
    if chunk.message.thinking:
      thinking += chunk.message.thinking
      print(chunk.message.thinking, end='', flush=True)
    if chunk.message.content:
      if not done_thinking:
        done_thinking = True
        print('\n')
      content += chunk.message.content
      print(chunk.message.content, end='', flush=True)
    if chunk.message.tool_calls:
      tool_calls.extend(chunk.message.tool_calls)
      print(chunk.message.tool_calls)

  # 把累积后的字段追加进消息
  if thinking or content or tool_calls:
    messages.append({'role': 'assistant', 'thinking': thinking, 'content': content, 'tool_calls': tool_calls})

  if not tool_calls:
    break

  for call in tool_calls:
    if call.function.name == 'get_temperature':
      result = get_temperature(**call.function.arguments)
    else:
      result = 'Unknown tool'
    messages.append({'role': 'tool', 'tool_name': call.function.name, 'content': result})
```

这一段最容易漏的是回传那一行：assistant 消息里要同时带 `thinking`、`content`、`tool_calls`，缺一个都可能让模型丢失上下文。工具结果是字符串，用 `str()` 包一下更稳。

### 7.5 踩坑

| 症状 | 原因 | 解法 |
| --- | --- | --- |
| 模型不调工具，直接用文字回答 | `description` 没说清何时该用，或问题本身不需要工具 | `description` 写清做什么、何时用；每个参数加 `description` |
| 一次返回多个调用，只执行了第一个 | 只取了 `tool_calls[0]` | 遍历全部 `tool_calls`，逐个追加 `tool` 消息 |
| 第二轮模型不知道结果对应哪个调用 | 没把带 `tool_calls` 的 assistant 消息放回去，或 `tool_name` 对不上 | 先追加 `response.message`，`tool` 消息带 `tool_name` |
| 流式下参数是残缺的 | 只用了最后一个分块 | 累积全部分块，整体回传 |
| 模型编了一个不存在的工具 | 模型幻觉 | 像官方示例那样返回 `Unknown tool` 作为工具结果 |
| 多轮后上下文溢出 | 工具返回的内容太大 | 截断后再回传，见第 8 节的搜索 Agent |
| 循环停不下来 | 官方循环只在「没有 `tool_calls`」时退出 | 自己加轮数上限 |

## 8. Web search

### 8.1 定位与鉴权

Ollama 的 Web search API 给模型补上最新信息，减少幻觉。它以 REST API 提供，Python 和 JavaScript 库里有更深的工具集成，可以让 gpt-oss 这类模型执行长时间的研究任务。

先清楚一点：这是 Ollama 云端的服务，请求发往 `ollama.com`，不是本地模型。使用前要有免费的 Ollama 账号，并创建一个 API key：<https://ollama.com/settings/keys>。官方提醒：确保设置了 `OLLAMA_API_KEY`，或者把它放进 Authorization 头。

### 8.2 Web search API

`POST https://ollama.com/api/web_search`

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `query` | string | 是 | 搜索查询串 |
| `max_results` | integer | 否 | 最多返回几条，默认 5，上限 10 |

```shell
curl https://ollama.com/api/web_search \
  --header "Authorization: Bearer $OLLAMA_API_KEY" \
  -d '{
    "query":"what is ollama?"
  }'
```

响应里的 `results` 是数组，每项有 `title`、`url`、`content` 三个字段：

```json
{
  "results": [
    {
      "title": "Ollama",
      "url": "https://ollama.com/",
      "content": "Cloud models are now available..."
    }
  ]
}
```

### 8.3 Web fetch API

抓取单个网页的正文。

`POST https://ollama.com/api/web_fetch`

| 字段 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| `url` | string | 是 | 要抓取的 URL |

```shell
curl --request POST \
  --url https://ollama.com/api/web_fetch \
  --header "Authorization: Bearer $OLLAMA_API_KEY" \
  --header 'Content-Type: application/json' \
  --data '{
      "url": "ollama.com"
  }'
```

响应有 `title`、`content`（网页正文）和 `links`（页面上找到的链接数组）。

SDK 里是两个函数：

```python
import ollama
response = ollama.web_search("What is Ollama?")
print(response)

from ollama import web_fetch
result = web_fetch('https://ollama.com')
print(result)
```

`web_fetch` 返回 `WebFetchResponse`，带 `title`、`content`、`links` 三个字段。

```tsx
import { Ollama } from "ollama";

const client = new Ollama();
const results = await client.webSearch("what is ollama?");
console.log(JSON.stringify(results, null, 2));

const fetchResult = await client.webFetch("https://ollama.com");
console.log(JSON.stringify(fetchResult, null, 2));
```

### 8.4 搭一个搜索 Agent

把两个函数直接当工具交给模型。官方示例用的是 `qwen3:4b`，先 `ollama pull qwen3:4b`。

```python
from ollama import chat, web_fetch, web_search

available_tools = {'web_search': web_search, 'web_fetch': web_fetch}

messages = [{'role': 'user', 'content': "what is ollama's new engine"}]

while True:
  response = chat(
    model='qwen3:4b',
    messages=messages,
    tools=[web_search, web_fetch],
    think=True
    )
  if response.message.thinking:
    print('Thinking: ', response.message.thinking)
  if response.message.content:
    print('Content: ', response.message.content)
  messages.append(response.message)
  if response.message.tool_calls:
    print('Tool calls: ', response.message.tool_calls)
    for tool_call in response.message.tool_calls:
      function_to_call = available_tools.get(tool_call.function.name)
      if function_to_call:
        args = tool_call.function.arguments
        result = function_to_call(**args)
        print('Result: ', str(result)[:200]+'...')
        # 上下文有限，结果要截断
        messages.append({'role': 'tool', 'content': str(result)[:2000 * 4], 'tool_name': tool_call.function.name})
      else:
        messages.append({'role': 'tool', 'content': f'Tool {tool_call.function.name} not found', 'tool_name': tool_call.function.name})
  else:
    break
```

### 8.5 上下文长度

搜索结果动辄几千 token。官方建议把模型上下文调到至少约 32,000 token，搜索 Agent 在全量上下文下效果最好；Ollama 的云端模型默认就是全量上下文。本地怎么调见第 10 节。

### 8.6 接进 MCP 客户端

官方提供了一个 Python MCP server 示例，放在 Ollama 的 Python 库仓库的 `examples/web-search-mcp.py`，可以在任何 MCP 客户端里启用 Web search。通用配置：

```json
{
  "mcpServers": {
    "web_search_and_fetch": {
      "type": "stdio",
      "command": "uv",
      "args": ["run", "path/to/web-search-mcp.py"],
      "env": { "OLLAMA_API_KEY": "your_api_key_here" }
    }
  }
}
```

Codex 里写在 `~/.codex/config.toml`：

```toml
[mcp_servers.web_search]
command = "uv"
args = ["run", "path/to/web-search-mcp.py"]
env = { "OLLAMA_API_KEY" = "your_api_key_here" }
```

MCP 的配置方式见 `../codex/07-MCP与Hooks.md`。官方的口径是：大多数工具都能接入 Ollama，走直接调 API、Python 或 JavaScript 库、OpenAI 兼容 API、或 MCP server 都行。

### 8.7 踩坑

| 症状 | 原因 | 解法 |
| --- | --- | --- |
| `401` 或拿不到结果 | 没设 `OLLAMA_API_KEY`，也没放进 Authorization 头 | 创建 key 并导出环境变量 |
| 结果条数不对 | `max_results` 默认 5，上限 10 | 按需传 `max_results` |
| Agent 读到后面忘了前面 | 上下文不够 | 至少约 32,000 token，如 `OLLAMA_CONTEXT_LENGTH=64000 ollama serve` |
| 上下文被撑爆 | 整页正文原样回传 | 截断，官方示例截到 `2000 * 4` 个字符 |
| 以为断网也能用 | 它是 `ollama.com` 上的云服务 | 需要联网和账号 |

## 9. 云端模型（Cloud）

### 9.1 定位与两种连接方式

云端让你在没有强力 GPU 的情况下跑更大的模型，推理在 Ollama 的云服务上完成。System One 也可以在云端做分类、是否判断和评分。注意两点：各模型支持的能力不同；云端模型目前不支持结构化输出。

两种连接方式都要 Ollama 账号：

| 方式 | 做法 | 适合 |
| --- | --- | --- |
| API key | 直接调 `https://ollama.com/api`，不用安装 Ollama | 只想调接口 |
| 模型 | 从 Ollama 应用、CLI、本地 API 或官方库运行云端模型 | 已经装了 Ollama |

云端模型库：<https://ollama.com/search?c=cloud>。

### 9.2 登录与运行

```shell
ollama signin
ollama run gemma4:cloud
```

云端模型不需要下载。也可以打开 Ollama 应用选一个云端模型，或接入集成。

### 9.3 模型名：两套写法别混

| 调用路径 | 用的名字 | 怎么查 |
| --- | --- | --- |
| 直接请求 `ollama.com` | 模型列表返回的名字，如 `gemma4:31b` | `curl https://ollama.com/api/tags` |
| Ollama 应用、CLI、官方库、本地 API | 带 `:cloud` 的名字，如 `gemma4:cloud` | 云端模型库 |

不装 Ollama 直接调模型，先创建 API key。

### 9.4 用量与套餐

- 用量页在 <https://ollama.com/settings>，套餐对比在 <https://ollama.com/pricing>。
- 用量 API 返回最近 24 小时、7 天或 30 天的请求数、token 用量和花费。新用量可能要等一段时间才出现。
- 余额 API 返回剩余的赠送额度与已购额度。
- 两个接口都要 API key。团队管理员可以查整个团队的用量。

```shell
curl 'https://ollama.com/api/usage?range=24h' \
  -H "Authorization: Bearer $OLLAMA_API_KEY"

curl https://ollama.com/api/balance \
  -H "Authorization: Bearer $OLLAMA_API_KEY"
```

套餐方面，资料能确认的是：存在 Free plan；不在 Free plan 内的云端模型会返回 `402`，需要加用量额度或升级；System One 的云端访问要求付费套餐或已购用量额度；System One 按输入 token 计费。文档页没有列出具体价格，以定价页为准。

### 9.5 隐私口径

官方的口径是：Ollama 会处理云端的提示词与响应来完成你的请求，不会用它们来训练模型。细节看 Privacy Policy 与 Cloud FAQ。

要让自己的推理完全留在本机，按 quickstart 里「Run a model locally」的做法来。也可以直接关掉云端功能，官方 FAQ 有专门条目，见第 13 节。

### 9.6 退役

云端模型会随新模型的推出而下线。即将退役和已退役的模型见官方的 Cloud model lifecycle 页。

### 9.7 踩坑

| 症状 | 原因 | 解法 |
| --- | --- | --- |
| 模型找不到 | 直连该用 `gemma4:31b`，本地体系该用 `gemma4:cloud`，写反了 | 按 9.3 的表对一下 |
| `401` | 没登录，或 API key 无效 | `ollama signin`，或检查 `OLLAMA_API_KEY` |
| `402` | 模型不在 Free plan 内，或付款失败 | 加额度或升级；付款失败也会返回 `402` |
| `format` 里的 Schema 没生效 | 云端不支持结构化输出 | 换本地模型，或客户端校验加重试 |
| 用量数字对不上 | 新用量有延迟 | 过一段时间再查 |
| 昨天还能跑的模型今天没了 | 模型退役 | 看 Cloud model lifecycle 页 |

## 10. 上下文长度与环境变量

### 10.1 默认值按显存分档

上下文长度是模型在内存里能看到的最大 token 数。Ollama 默认按显存分档：

| 显存 | 默认上下文 |
| --- | --- |
| 低于 24 GiB | 4k |
| 24 到 48 GiB | 32k |
| 48 GiB 及以上 | 256k |

Web search、Agent、编码工具这类需要大上下文的任务，官方建议至少设到 64000 token。上下文越大，占的内存越多，调之前确认显存够。云端模型默认就是最大上下文。

### 10.2 怎么改

- 应用：在 Ollama 应用的设置里拖动滑块。
- 启动服务：`OLLAMA_CONTEXT_LENGTH=64000 ollama serve`。官方的说明是，应用里改不了时，可以在启动服务时设置。
- 请求级：`options` 里的 `num_ctx`，单位是 token。

### 10.3 怎么确认

```shell
ollama ps
```

```text
NAME             ID              SIZE      PROCESSOR    CONTEXT    UNTIL
gemma4:latest    c6eb396dbd59    9.6 GB    100% GPU     131072     2 minutes from now
```

`CONTEXT` 列就是实际分配的上下文。官方的性能建议是：给模型用最大上下文，并避免把模型卸载到 CPU；有没有卸载看 `PROCESSOR` 列。

### 10.4 算例：上下文为什么吃显存

算一笔账，模型规格是假设的，只用来说明量级：32 层、8 个 KV 头、每头 128 维、fp16（每个元素 2 字节）。每个 token 的 KV 缓存是 2（K 和 V）× 32 × 8 × 128 × 2 字节 = 131,072 字节，即 128 KiB。4k 上下文约占 512 MiB，64k 约 8 GiB，256k 约 32 GiB。上下文翻多少倍，这部分显存就翻多少倍，这就是默认值要按显存分档的原因。更细的估算见 `./11-显存计算与硬件选型.md`。

### 10.5 本文涉及的环境变量

| 变量 | 作用 | 取值要点 |
| --- | --- | --- |
| `OLLAMA_CONTEXT_LENGTH` | 启动服务时的上下文长度 | `OLLAMA_CONTEXT_LENGTH=64000 ollama serve` |
| `OLLAMA_HOST` | 让客户端连指定的服务端 | `OLLAMA_HOST=my-server:11434 ollama run phonon "..."`；音频在命令运行的地方播放 |
| `OLLAMA_API_KEY` | 调 `ollama.com` 接口的密钥 | `Authorization: Bearer $OLLAMA_API_KEY`；Web search、Web fetch、用量、余额，以及直连 `ollama.com` 的 System One 都要用 |
| `CUDA_VISIBLE_DEVICES` | 限定 Ollama 使用的 NVIDIA GPU | 逗号分隔；数字 ID 的顺序可能变，UUID 更可靠，用 `nvidia-smi -L` 查；填无效 ID（如 `-1`）强制用 CPU |
| `HSA_OVERRIDE_GFX_VERSION` | AMD 卡不在 ROCm 支持列表时，改用相近的 LLVM target | `x.y.z` 形式，如 `10.3.0`；多卡且 GFX 版本不同时用 `HSA_OVERRIDE_GFX_VERSION_0`、`_1` 分卡设置 |
| `ROCR_VISIBLE_DEVICES` | 限定 Ollama 使用的 AMD GPU | 逗号分隔；`rocminfo` 查设备；无效 ID 强制用 CPU；有 `Uuid` 时优先用 Uuid |
| `GGML_VK_VISIBLE_DEVICES` | 限定 Vulkan GPU | 数字 ID；`-1` 禁用全部 Vulkan GPU；核显不稳的混合显卡机器上填独显的编号，如 `GGML_VK_VISIBLE_DEVICES=1` |
| `OLLAMA_VULKAN=0` | 关掉所有 Vulkan GPU | Vulkan 出问题时用 |

### 10.6 踩坑

| 症状 | 原因 | 解法 |
| --- | --- | --- |
| 默认只有 4k 上下文，长文档被截 | 显存低于 24 GiB 时默认 4k | 启动时设 `OLLAMA_CONTEXT_LENGTH`，或请求里设 `options.num_ctx` |
| 调大上下文后爆显存 | KV 缓存随上下文线性增长 | 先留够显存再调 |
| `ollama ps` 显示一部分跑在 CPU | 模型被部分卸载 | 换小模型或降上下文，保持 `100% GPU` |

## 11. 模型导入与分享

### 11.1 导入 Safetensors

先写一个 `Modelfile`，`FROM` 指向权重目录：

```dockerfile
FROM /path/to/safetensors/directory
```

`Modelfile` 和权重在同一个目录时，可以写 `FROM .`。然后在该目录执行：

```shell
ollama create my-model
ollama run my-model
```

### 11.2 导入 GGUF

Ollama 导入 GGUF 时不做量化。要先用 GGUF 工具量化好，官方点的是 llama.cpp 的 `llama-quantize`。

单文件：

```dockerfile
FROM /path/to/file.gguf
```

分片模型要保留原始分片文件名，用能匹配每个分片的通配符：

```dockerfile
FROM /path/to/model-*.gguf
```

然后 `ollama create my-model`。

### 11.3 分享到 ollama.com

先在 <https://ollama.com/signup> 注册。用户名会成为模型名的一部分，如 `myuser/mymodel`。接着到 <https://ollama.com/settings/keys>，按页面说明找到自己的 Ollama Public Key，点 `Add Ollama Public Key`，把公钥内容粘进去。

推送前确认模型名带了自己的用户名前缀，不对就先复制一份：

```shell
ollama cp mymodel myuser/mymodel
ollama push myuser/mymodel
```

推上去之后，别人一条命令就能跑：`ollama run myuser/mymodel`。

### 11.4 踩坑

| 症状 | 原因 | 解法 |
| --- | --- | --- |
| 导入后模型比预期大 | Ollama 导入 GGUF 时不做量化 | 先用 `llama-quantize` 量化，再导入 |
| 分片 GGUF 导入不全 | 改了分片文件名，通配符匹配不上 | 保留原始分片文件名 |
| `ollama create` 找不到 `Modelfile` | 不在 `Modelfile` 所在目录执行 | 切到该目录再执行 |
| 推送前的两个前置条件 | 没添加 Ollama Public Key，或模型名没带用户名 | 添加公钥；`ollama cp` 改名后再推 |

## 12. 硬件支持

### 12.1 NVIDIA

Ollama 支持算力（compute capability）5.0 及以上、驱动 550 及以上的 NVIDIA GPU。算力 5.0 到 6.2 的卡要求驱动 570 及以上。自己的卡是否受支持，对照 NVIDIA 官方的 CUDA GPU 列表：<https://developer.nvidia.com/cuda-gpus>。

| 算力 | 系列 | 显卡 |
| --- | --- | --- |
| 12.1 | NVIDIA | `GB10 (DGX Spark)` |
| 12.0 | GeForce RTX 50xx | `RTX 5060` `RTX 5060 Ti` `RTX 5070` `RTX 5070 Ti` `RTX 5080` `RTX 5090` |
| 12.0 | NVIDIA Professional | `RTX PRO 4000 Blackwell` `RTX PRO 4500 Blackwell` `RTX PRO 5000 Blackwell` `RTX PRO 6000 Blackwell` |
| 9.0 | NVIDIA | `H200` `H100` |
| 8.9 | GeForce RTX 40xx | `RTX 4090` `RTX 4080 SUPER` `RTX 4080` `RTX 4070 Ti SUPER` `RTX 4070 Ti` `RTX 4070 SUPER` `RTX 4070` `RTX 4060 Ti` `RTX 4060` |
| 8.9 | NVIDIA Professional | `L4` `L40` `RTX 6000` |
| 8.6 | GeForce RTX 30xx | `RTX 3090 Ti` `RTX 3090` `RTX 3080 Ti` `RTX 3080` `RTX 3070 Ti` `RTX 3070` `RTX 3060 Ti` `RTX 3060` `RTX 3050 Ti` `RTX 3050` |
| 8.6 | NVIDIA Professional | `A40` `RTX A6000` `RTX A5000` `RTX A4000` `RTX A3000` `RTX A2000` `A10` `A16` `A2` |
| 8.0 | NVIDIA | `A100` `A30` |
| 7.5 | GeForce GTX/RTX | `GTX 1650 Ti` `TITAN RTX` `RTX 2080 Ti` `RTX 2080` `RTX 2070` `RTX 2060` |
| 7.5 | NVIDIA Professional | `T4` `RTX 5000` `RTX 4000` `RTX 3000` `T2000` `T1200` `T1000` `T600` `T500` |
| 7.5 | Quadro | `RTX 8000` `RTX 6000` `RTX 5000` `RTX 4000` |
| 7.0 | NVIDIA | `TITAN V` `V100` `Quadro GV100` |
| 6.1 | NVIDIA TITAN | `TITAN Xp` `TITAN X` |
| 6.1 | GeForce GTX | `GTX 1080 Ti` `GTX 1080` `GTX 1070 Ti` `GTX 1070` `GTX 1060` `GTX 1050 Ti` `GTX 1050` |
| 6.1 | Quadro | `P6000` `P5200` `P4200` `P3200` `P5000` `P4000` `P3000` `P2200` `P2000` `P1000` `P620` `P600` `P500` `P520` |
| 6.1 | Tesla | `P40` `P4` |
| 6.0 | NVIDIA | `Tesla P100` `Quadro GP100` |
| 5.2 | GeForce GTX | `GTX TITAN X` `GTX 980 Ti` `GTX 980` `GTX 970` `GTX 960` `GTX 950` |
| 5.2 | Quadro | `M6000 24GB` `M6000` `M5000` `M5500M` `M4000` `M2200` `M2000` `M620` |
| 5.2 | Tesla | `M60` `M40` |
| 5.0 | GeForce GTX | `GTX 750 Ti` `GTX 750` `NVS 810` |
| 5.0 | Quadro | `K2200` `K1200` `K620` `M1200` `M520` `M5000M` `M4000M` `M3000M` `M2000M` `M1000M` `K620M` `M600M` `M500M` |

更老的卡需要自己从源码构建，见官方 development 页。

选卡用 `CUDA_VISIBLE_DEVICES`，见 10.5。

Linux 挂起再恢复后，Ollama 有时找不到 NVIDIA GPU，退回到 CPU 上跑。这是驱动的问题，重新加载 NVIDIA UVM 驱动可以绕过：

```shell
sudo rmmod nvidia_uvm && sudo modprobe nvidia_uvm
```

### 12.2 AMD Radeon

Ollama 通过 ROCm 库支持下列 AMD GPU。

Linux 需要 AMD ROCm v7 驱动，用 AMD ROCm 文档里的 `amdgpu-install` 工具安装或升级。

| 系列 | 显卡与加速卡 |
| --- | --- |
| AMD Radeon RX | `9070 XT` `9070 GRE` `9070` `9060 XT` `9060 XT LP` `9060` `7900 XTX` `7900 XT` `7900 GRE` `7800 XT` `7700 XT` `7700` `7600 XT` `7600` `6950 XT` `6900 XTX` `6900XT` `6800 XT` `6800` |
| AMD Radeon AI PRO | `R9700` `R9600D` |
| AMD Radeon PRO | `W7900` `W7800` `W7700` `W7600` `W7500` `W6900X` `W6800X Duo` `W6800X` `W6800` `V620` |
| AMD Ryzen AI | `Ryzen AI Max+ 395` `Ryzen AI Max 390` `Ryzen AI Max 385` `Ryzen AI 9 HX 475` `Ryzen AI 9 HX 470` `Ryzen AI 9 465` `Ryzen AI 9 HX 375` `Ryzen AI 9 HX 370` `Ryzen AI 9 365` |
| AMD Instinct | `MI350X` `MI300X` `MI300A` `MI250X` `MI250` `MI210` `MI100` |

Windows 需要支持 AMD ROCm v7 与 HIP7 的驱动栈。

| 系列 | 显卡 |
| --- | --- |
| AMD Radeon RX | `7900 XTX` `7900 XT` `7900 GRE` `7800 XT` `7700 XT` `7600 XT` `7600` |
| AMD Radeon PRO | `W7900` `W7800` `W7700` `W7600` `W7500` |

Linux 上可以在环境变量里覆盖：

- ROCm 不支持所有 AMD GPU。有时可以强制系统去用一个相近的 LLVM target。官方的例子：Radeon RX 5400 是 `gfx1034`（即 10.3.4），ROCm 不支持，最接近的是 `gfx1030`，于是设 `HSA_OVERRIDE_GFX_VERSION="10.3.0"`。这是实验性的做法，不在列表里的卡可以照下表试。
- 多张卡的 GFX 版本不同时，在变量名后加设备编号，如 `HSA_OVERRIDE_GFX_VERSION_0=10.3.0` 和 `HSA_OVERRIDE_GFX_VERSION_1=11.0.0`。

| LLVM target | 示例 GPU |
| --- | --- |
| `gfx908` | Radeon Instinct MI100 |
| `gfx90a` | Radeon Instinct MI210、MI250 |
| `gfx942` | Radeon Instinct MI300X、MI300A |
| `gfx950` | Radeon Instinct MI350X |
| `gfx1030` | Radeon PRO V620 |
| `gfx1100` | Radeon PRO W7900 |
| `gfx1101` | Radeon PRO W7700 |
| `gfx1102` | Radeon RX 7600 |
| `gfx1150` | Ryzen AI 9 HX 375 |
| `gfx1151` | Ryzen AI Max+ 395 |
| `gfx1200` | Radeon RX 9070 |
| `gfx1201` | Radeon RX 9070 XT |

选卡用 `ROCR_VISIBLE_DEVICES`。部分 Linux 发行版上，SELinux 会阻止容器访问 AMD GPU 设备，在宿主机上执行：

```shell
sudo setsebool container_use_devices=1
```

### 12.3 Metal

Apple 设备通过 Metal API 获得 GPU 加速。

### 12.4 Vulkan

Windows 和 Linux 上还有 Vulkan 这一层额外的 GPU 支持。装了后端后 Vulkan 默认启用。Windows 上多数显卡驱动自带 Vulkan 支持，不用额外配置；多数 Linux 发行版要额外安装组件，Vulkan 驱动可以在 Mesa 和厂商自己的包之间选。AMD 显卡在部分 Linux 发行版上，可能要把 `ollama` 用户加进 `render` 组。

调度方面有一个细节：Ollama 的调度器靠 GPU 库报告的可用显存做决策。Vulkan 需要额外的能力或以 root 运行才能暴露可用显存；两者都没有时，Ollama 只能按模型的大致体积做尽力而为的调度。给它这个能力：

```shell
sudo setcap cap_perfmon+ep /usr/local/bin/ollama
```

Vulkan GPU 的选择和关闭见 10.5 的 `GGML_VK_VISIBLE_DEVICES` 与 `OLLAMA_VULKAN`。

### 12.5 踩坑

| 症状 | 原因 | 解法 |
| --- | --- | --- |
| Linux 睡眠唤醒后突然变慢 | Ollama 没找到 NVIDIA GPU，退回 CPU | `ollama ps` 看 `PROCESSOR`；重新加载 `nvidia_uvm` |
| 多卡机器用错了卡 | 数字 ID 的顺序可能变 | 用 UUID，`nvidia-smi -L` 查 |
| AMD 卡不在支持列表 | ROCm 不覆盖所有型号 | 试 `HSA_OVERRIDE_GFX_VERSION`，属实验性 |
| 容器里看不到 AMD GPU | SELinux 阻止容器访问设备 | `sudo setsebool container_use_devices=1` |
| 核显机器上跑 Vulkan 不稳 | 混合显卡里 Vulkan 核显不稳定 | 保留 Vulkan，把 `GGML_VK_VISIBLE_DEVICES` 设成独显编号 |
| 调度不准，显存没用满 | Vulkan 没有暴露可用显存的权限 | `setcap` 或以 root 运行 |
| 想强制用 CPU | — | 对应的可见设备变量填无效 ID，如 `-1` |

## 13. 常见问题

这里只回答官方文档里有明确依据的问题，其余以官方 FAQ 为准。

- 怎么只跑本地模型？按 quickstart 的「Run a model locally」来，模型名不带 `:cloud`，不调 `ollama.com` 的接口。
- 怎么关掉云端功能？官方 FAQ 有专门条目：<https://docs.ollama.com/faq#how-do-i-disable-ollama-cloud-features>。
- 怎么配置 Ollama server？官方 FAQ 的条目在 <https://docs.ollama.com/faq#how-do-i-configure-ollama-server>。本文用到的是 `OLLAMA_HOST` 和 `OLLAMA_CONTEXT_LENGTH`。
- 为什么默认上下文只有 4k？显存低于 24 GiB 时默认 4k，见 10.1。
- 嵌入向量是几维？取决于模型，典型范围 384 到 1024。打一行 `len(single['embeddings'][0])` 查。
- 怎么知道模型支不支持思考、有哪些音色？`/api/show`，或 `ollama show <模型>`。
- 语音模型能聊天吗？不能，chat、completion、embedding 请求都返回 `400`。
- 云端的提示词会被拿去训练吗？官方口径是不会，见 9.5。
- 什么能力只能本地用？结构化输出，云端目前不支持。
- 什么能力必须联网？Web search、Web fetch、云端模型、用量与余额查询。

## 14. 决策指引

| 场景 | 用这个 | 别用这个 | 原因 |
| --- | --- | --- | --- |
| 只要最终答案 | `think: false` | 在提示词里写「不要思考」 | 字段是硬开关，提示词不是 |
| 调推理强度 | 字符串档位 | 数字 | 数字不支持 |
| 要固定字段的数据 | `format` 传 Schema | 只用 `format: "json"` | 前者约束字段，后者只保证合法 JSON |
| 分类、是否判断、评分 | System One | 让对话模型写文字再解析 | 直接出概率，内部生成的 token 很少 |
| 判断图里的若干事实 | Clef 加 `/v1/systemone` | 让视觉模型写长描述再解析 | 结构化的概率，不用二次解析 |
| 描述图片内容 | 视觉模型加 Schema | 纯文字提问 | 输出稳定可校验 |
| 语义检索 | `/api/embed` | — | 官方建议用余弦相似度 |
| 给应用配音 | `phonon` | 对语音模型发 chat 请求 | 语音模型只做合成 |
| 模型需要最新信息 | Web search API | 纯本地模型 | 本地模型没有实时数据 |
| 数据不能出本机 | 本地模型，必要时关掉云端功能 | `:cloud` | 云端会处理提示词与响应 |
| 硬件跑不动大模型，数据可以上云 | `:cloud` | — | 推理在 Ollama 云端完成 |

## 15. 最小请求速查

| 能力 | 方法与路径 | 必填 | 常用可选 |
| --- | --- | --- | --- |
| 思考模式 | `POST /api/chat` | `model`、`messages` | `think`、`stream` |
| 结构化输出 | `POST /api/chat` | `model`、`messages` | `format`、`stream` |
| 决策 | `POST /v1/systemone` | `model`、`state`、`questions` | `images`、`keep_alive` |
| 视觉 | `POST /api/chat` | `model`、`messages`（含 `images`） | `stream`、`format`、`options` |
| 嵌入 | `POST /api/embed` | `model`、`input` | `truncate`、`dimensions`、`keep_alive`、`options` |
| 语音 | `POST /v1/audio/speech` | `model`、`input` | `voice`、`response_format` |
| 工具调用 | `POST /api/chat` | `model`、`messages`、`tools` | `stream`、`think` |
| Web search | `POST https://ollama.com/api/web_search` | `query` | `max_results` |
| Web fetch | `POST https://ollama.com/api/web_fetch` | `url` | — |
| 用量 | `https://ollama.com/api/usage?range=24h` | API key | `range` |
| 余额 | `https://ollama.com/api/balance` | API key | — |

本地路径都以 `http://localhost:11434` 为前缀。完整的 curl 在各节里。

## 参考来源

- Ollama 官方文档 · Thinking：<https://docs.ollama.com/capabilities/thinking>（2026-11-24 核实）
- Ollama 官方文档 · Structured Outputs：<https://docs.ollama.com/capabilities/structured-outputs>（2026-11-24 核实）
- Ollama 官方文档 · Decision：<https://docs.ollama.com/capabilities/decision>（2026-11-24 核实）
- Ollama 官方文档 · System One API：<https://docs.ollama.com/api/systemone>（2026-11-24 核实）
- Ollama 官方文档 · Vision：<https://docs.ollama.com/capabilities/vision>（2026-11-24 核实）
- Ollama 官方文档 · Embeddings 与 Embed API：<https://docs.ollama.com/capabilities/embeddings>、<https://docs.ollama.com/api/embed>（2026-11-24 核实）
- Ollama 官方文档 · Speech：<https://docs.ollama.com/capabilities/speech>（2026-11-24 核实）
- Ollama 官方文档 · Tool calling：<https://docs.ollama.com/capabilities/tool-calling>（2026-11-24 核实）
- Ollama 官方文档 · Web search：<https://docs.ollama.com/capabilities/web-search>（2026-11-24 核实）
- Ollama 官方文档 · Cloud：<https://docs.ollama.com/cloud>，Models <https://docs.ollama.com/cloud/models>，Usage <https://docs.ollama.com/cloud/usage>（2026-11-24 核实）
- Ollama 官方文档 · Context length：<https://docs.ollama.com/context-length>（2026-11-24 核实）
- Ollama 官方文档 · Importing a Model：<https://docs.ollama.com/import>（2026-11-24 核实）
- Ollama 官方文档 · Hardware support：<https://docs.ollama.com/gpu>（2026-11-24 核实）
- Ollama 官方 · API key <https://ollama.com/settings/keys>、定价 <https://ollama.com/pricing>、隐私政策 <https://ollama.com/privacy>（2026-11-24 核实）

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
