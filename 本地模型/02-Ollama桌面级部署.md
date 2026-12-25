# 02 Ollama 桌面级部署

> 对照本篇各官方来源核实于 2026-08-27；2026-11-24 复核：安装入口、示例模型、兼容端点、Modelfile 指令与参数表、环境变量默认值已逐条按现行官方文档重核并纠正漂移（正文标「上一版」处即改动点）；工具更新较快，遇不一致以官方为准。

## 这一篇解决什么问题

想在 Mac / Linux / Windows 上尽快拥有一个本机大模型，Ollama 是默认答案。官方文档给自己的定位只有一句：Use open models in your desktop apps and coding agents, or build them into your application——在桌面应用和编码 Agent 里用开源模型，或者把它接进你自己的应用。

但「装上」只是开始。装完之后真正决定你用不用得下去的，是这几件事：上下文够不够、模型怎么挑档位、量化是什么直觉、以及那几个万能插口——OpenAI 兼容与 Anthropic 兼容端点。这篇按这个顺序讲透，每个论点照例给齐三件套：为什么、怎么做、怎么验证。先把核心判断立住：Ollama 的价值是「体验成本几乎为零」，它是极好的开发与个人使用工具，但不是为多人并发服务设计的——那是下一篇 vLLM 的事。

## 定位：体验成本几乎为零

**为什么这么说。** 安装成本压到了最低：官方 Quickstart 的第一步是「Download Ollama for macOS, Windows, or Linux. Open the app, or get started from your terminal」——下载、打开应用就完事。不爱图形界面的，脚本与 Docker 镜像（`ollama/ollama`）各有官方路径。一条命令的安装成本，换来 CLI、模型库、服务端接口同一入口全给齐，这就是「体验成本几乎为零」的含义。

模型形态心里有数：Ollama 里跑的是 GGUF 与 MLX 两类模型（Modelfile 的 `CAPABILITY` 指令原文写的是 a GGUF or MLX model），MLX on Metal 是 Apple 平台的后端（官方 FAQ 并发一节的原话）。上一版点名的 GGUF 执行引擎名称，现行资料未载，以官方为准。它的强项是把社区主流模型「跑起来」，而不是把吞吐调到极限——后者是生产级引擎的主场，定位决定了两者不该放在一起比。

**怎么验证这个定位。** 看官方文档的结构就够了。Quickstart 一共四块：上手、连桌面应用（macOS 上在应用里选 Apps，接 Claude 或 ChatGPT Desktop）、用编码 Agent（Claude Code、Codex CLI、OpenCode）、写应用调 API。CLI 文档里 `ollama launch` 列出的集成是五个：OpenCode、Claude Code、Codex、VS Code、Droid。全是单机开发者工具链。哪天你要多人共用、并发打满，直接翻[下一篇 vLLM](./03-vLLM生产级部署.md)，别在 Ollama 上硬拧。

## 四步上手：从装到用

命令全部取自官方文档，可直接复制。示例统一用 `gemma4:e2b`（官方本地 Quickstart 的示例模型），换任何模型同理。

**第一步：安装。** 上一版从两条脚本命令开始；现行 Quickstart 的第一步是下载应用。三条路，挑顺手的：

- **下载应用（主推）**：到 `https://ollama.com/download` 下载 macOS、Windows 或 Linux 版本，打开应用；或者装完在终端敲一条 `ollama`，跟着 setup 提示走——登录用云模型，或者选一个本地模型。
- **脚本安装**：

```bash
# macOS / Linux（Linux 升级也是重跑这一条）
curl -fsSL https://ollama.com/install.sh | sh

# Windows（PowerShell）
irm https://ollama.com/install.ps1 | iex
```

- **Docker**：官方镜像 `ollama/ollama`。

macOS 的硬门槛（官方 macOS 页）：MacOS Sonoma (v14) 或更新；Apple M 系列（CPU 与 GPU 都用上）或 x86（仅 CPU）。首选装法是挂载 `ollama.dmg`、把应用拖进系统级 Applications 文件夹；应用启动时会检查 `ollama` 命令在不在 PATH 里，不在就请求授权在 `/usr/local/bin` 建一个链接。

磁盘也要先留够：官方提醒模型动辄几十到几百 GB。系统盘紧张就把模型目录挪走，做法见环境变量一节的 `OLLAMA_MODELS`。

想装预发布版走 preview 通道；没有预发布版时，装的是最新稳定版：

```bash
# macOS / Linux
curl -fsSL 'https://ollama.com/install.sh?channel=preview' | OLLAMA_CHANNEL=preview sh
```

```powershell
# Windows
$env:OLLAMA_CHANNEL = "preview"; irm "https://ollama.com/install.ps1?channel=preview" | iex
```

升级：macOS 与 Windows 会自动下载更新，点任务栏或菜单栏图标选「Restart to update」应用，也可手动下载最新版；Linux 重跑安装脚本。

预期效果：装完之后终端里 `ollama` 能进 setup 提示，环境就通了。

**第二步：拉模型。**

```bash
ollama pull gemma4:e2b   # 拉模型到本地
ollama ls                # 列出本地已有模型（拼写是 ls，不是 list）
```

官方给这条模型的硬件口径：下载约 7.2 GB，建议 8 GB 可用显存（Mac 上是统一内存）；上下文开得越大越吃内存；显存不够时 Ollama 可以借用系统内存，但响应会变慢。Linux 上服务端没在跑的话，先 `ollama serve`。

预期效果：进度条走完后 `ollama ls` 能看到该模型和它的体积。

**第三步：跑对话。**

```bash
ollama run gemma4:e2b
>>> 用一句话解释什么是模型量化
>>> """多行内容
... 用三引号包起来"""
/bye
```

`run` 发现模型不在本地会自动下载，然后进入对话；`/bye` 退出。带图问话也走 `run`，图片路径直接写在提示后面：

```bash
ollama run gemma4 "What's in this image? /path/to/smile.png"
```

**第四步：用兼容端点。**

```bash
# 若接口不通，先手动把服务端跑起来
ollama serve

# OpenAI 兼容：对话补全（答案在 choices[0].message.content）
curl -X POST http://localhost:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "gemma4:e2b", "messages": [{"role": "user", "content": "用一句话解释什么是模型量化"}]}'

# Anthropic 兼容：Messages（答案在 content 的文本块里）
curl http://localhost:11434/v1/messages \
  -H "Content-Type: application/json" \
  -H "anthropic-version: 2023-06-01" \
  -d '{
    "model": "gemma4:e2b",
    "max_tokens": 1024,
    "messages": [{"role": "user", "content": "用一句话解释什么是模型量化"}]
  }'
```

预期效果：第一条返回标准 OpenAI 对话 JSON，第二条返回 Anthropic Messages 形状的 JSON——你的机器从此是一个「两种协议都能说」的服务端。

## 模型库怎么读：芯片、热度与标签

**为什么值得单讲。** 选型踩坑大多死在读不懂模型库。先记两个筛选入口，官方集成页直接给出的：`https://ollama.com/search?c=tools` 列出支持工具调用的模型，要接编码 Agent 就从这里挑；`https://ollama.com/search?c=cloud` 列出云端托管的模型，不下载、不占显存。模型库首页 `https://ollama.com/search` 按 coding、vision、embeddings、reasoning 四类浏览。

ollama.com/library 的信息分三层，逐层拆（第一层与第二层的数字是 2026-08-27 的页面快照，会变；读法不变）：

第一层，模型卡上的「芯片」——能力标记加裸参数量简写直接印在卡面：`llama3.1` 印着 `tools 8b 70b 405b`，`gemma3` 印着 `vision 270m 1b 4b 12b 27b`，`qwen2.5` 印着 `tools 0.5b 1.5b 3b 7b 14b 32b 72b`。tools、vision 是能力标记，数字是可选参数档；MoE 模型用 `x` 记法（`mixtral` 的 `8x7b 8x22b`），`gemma4` 还出现了 `e2b`、`e4b` 这类缩写档。

第二层，热度。按 Pulls 排，前几名是 llama3.1（118.9M）、deepseek-r1（92M）、nomic-embed-text（83.6M，一个 embedding 模型，别拉错）、llama3.2（81.4M），其后是 gemma3、qwen2.5、qwen3、mistral、gemma4、qwen3.5 等。热度不等于适合你，但它是「社区用海量下载验证过的下限」。

第三层，tags 页——量化信息只在这里，列表页不出现任何量化后缀。标签形状是「模型名:参数量[-it][-格式]」，拿 gemma4 的实测样本看：`gemma4:e2b`、`gemma4:12b`、`gemma4:12b-it-q8_0`、`gemma4:31b-it-q4_K_M`、`gemma4:e4b-it-bf16`、`gemma4:e2b-it-qat`、`gemma4:12b-mlx-bf16`、`gemma4:26b-mxfp8`、`gemma4:31b-nvfp4`、`gemma4:cloud`。

后缀速读表（精确规格以各模型 tags 页为准）：

| 后缀 | 一句话读法 |
|---|---|
| q4_K_M | 4bit 系经典量化档，体积与质量的常见平衡点 |
| q8_0 | 8bit 系量化，更贴近原精度、体积也更大 |
| qat | 量化感知训练（QAT）版本，量化动作前移到了训练环节 |
| bf16 | bfloat16 浮点，原精度存档，未做低比特量化 |
| mxfp8 / nvfp4 | 面向特定硬件生态的低比特浮点格式 |

两个值得专门记住的细节。其一，`latest` 不是玄学：gemma4 的 latest 徽标落在 `e4b` 条目上，其哈希（c6eb396dbd59）与 `gemma4:latest` 完全一致——9.6GB、128K 上下文窗口。这个哈希与体积，官方 Context length 页的 `ollama ps` 示例里也对得上（同一 ID，CONTEXT 列 131072）。也就是说 latest 只是某个具体 tag 的别名，pull 之前去 tags 页看一眼它到底指向谁。其二，MoE 的读法：`gemma4:26b-a4b-it-qat` 里的 `a4b` 指约 40 亿激活参数——内存预算按总参数（26b）准备，速度体感则更靠近激活参数那一档。

**怎么验证。** 挑定模型后做三个动作：在 tags 页抄下目标 tag 的体积数字，对自己的内存/显存预算；pull 完用 `ollama ls` 核对体积；跑起来后用 `ollama ps` 确认加载状态。

## 上下文长度：最容易漏的旋钮

**为什么单讲。** 上下文长度是模型在内存里能看到的 token 上限（官方定义）。它决定的不只是「能塞多长的文档」，还决定编码 Agent 走到第几步开始丢线索。而 Ollama 的默认值，官方三处口径并不一致：

| 出处 | 说法 |
|---|---|
| Local FAQ | 默认 4096 token |
| Context length 页 | 按显存分档：不足 24 GiB 显存 → 4k；24~48 GiB → 32k；48 GiB 及以上 → 256k |
| Modelfile 参考页的参数表 | `num_ctx` 默认 2048 |

别背默认值，以 `ollama ps` 的 CONTEXT 列为准；拿不准的，以官方为准、以你机器上的实际输出为准。

**怎么做。** 官方给的硬建议：web search、agents、coding tools 这类任务至少设到 64000 token。改法有五种，按作用范围排：

| 改法 | 作用范围 | 怎么写 |
|---|---|---|
| 应用内滑块 | Ollama 应用 | 设置里的 context length 滑块 |
| 环境变量 | 服务端 | `OLLAMA_CONTEXT_LENGTH=64000 ollama serve` |
| 会话内命令 | 当前 `ollama run` 会话 | `/set parameter num_ctx 4096` |
| 原生 API 的请求体 | 单次请求 | `/api/generate` 的 `options.num_ctx` |
| Modelfile | 固化进一个新模型 | `PARAMETER num_ctx 64000` |

OpenAI 兼容端点自己改不了上下文——官方原话是 OpenAI API 没有设置上下文大小的办法，只能走最后一行：建一个新模型再调。

```bash
OLLAMA_CONTEXT_LENGTH=64000 ollama serve
ollama ps
```

`ollama ps` 的输出（官方示例）：

```text
NAME             ID              SIZE      PROCESSOR    CONTEXT    UNTIL
gemma4:latest    c6eb396dbd59    9.6 GB    100% GPU     131072     2 minutes from now
```

这一行要会读三列：CONTEXT 是实际分配的上下文；PROCESSOR 是模型落在哪块内存；UNTIL 是还有多久卸载。

**怎么验证。** 调完上下文，看两处。其一，CONTEXT 列对不对。其二，PROCESSOR 列：`100% GPU` 表示整个模型在显存里，`100% CPU` 表示整个在系统内存，`48%/52% CPU/GPU` 这种表示两边各放了一部分。上下文开大是拿内存换的，换过头模型就被挤到 CPU 上，出字速度断崖。官方建议写得很直白：用模型能支撑的最大上下文，同时避免把模型卸载到 CPU。

## 量化直觉三角

**为什么是三角。** 质量、占用、速度三者互相牵制，单看任何一角都会做错决定：模型越大质量越好，量化越狠占用越小——你拧的不是两个独立旋钮，是一对连杆。

| 旋钮 | 往哪拧 | 得到什么 | 付出什么 |
|---|---|---|---|
| 参数量 | 调大 | 质量上限抬升 | 占用上涨、速度变慢 |
| 量化档 | 调狠 | 体积骤降，机器跑得动 | 质量有损，档位越深损得越多 |
| 上下文长度 | 调大（Modelfile 的 PARAMETER num_ctx） | 塞得进更长文档 | 内存开销随之上涨 |

挑选思路一句话：从显存/内存预算倒推能跑的最大参数量，再在这一档里选口碑最好的量化版本。宁可跑小一档稳定输出，也不要挤到大一档疯狂换页——内存不够时系统换页（swap）会让生成速度断崖，体感还不如小一半的模型流畅。

**怎么验证。** 别信纸面推演。把候选 tag 各拉下来，用你自己的真实任务各跑十次：既比答得好不好，也比每秒出字的速度感——两项都过关的那一档，才是你的档。

![量化直觉三角：速度、精度、体积三端互斥，中间按用途选](../assets/quant-intuition-triangle.png)

> 图：三端互斥没有免费午餐——越量化越小越快越糙；对话选大点、批量选小点。

## 参数档位体感

下表是社区口碑向的粗略共识，随模型版本快速演进，只当起点，最终以你的自测为准：

| 档位 | 体感 | 适合任务 | 库内可见的代表参数档 |
|---|---|---|---|
| 个位数 B | 快、糙，答得利索但经不起追问 | 分类、改写、打标、简单问答、补全 | qwen2.5 的 0.5b~7b、gemma3 的 4b、llama3.2 |
| 十几 B | 开始像个正经助手 | 摘要、单文件代码解释、受限范围问答 | gemma3 的 12b、qwen2.5 的 14b |
| 几十 B | 编码与复杂推理的分水岭——同时也是消费级机器的分水岭 | 代码生成、多步推理、Agent 演练 | gemma3 的 27b、qwen2.5 的 32b/72b、llama3.1 的 70b |
| 旗舰与 MoE | 旗舰质感，硬件门槛同步抬升 | 预算充足时的本地旗舰体验 | llama3.1 的 405b、mixtral 的 8x7b/8x22b、gemma4 的 26b-a4b |

**怎么验证档位够不够。** 拿自己的任务建一个十来条的小回归集（怎么建见[04 国产模型横评](./04-国产模型横评.md)），候选档各跑一遍——测出来的排名才是给你用的排名。

## OpenAI 兼容端点：万能插口

**为什么说它是万能插口。** Ollama 官方文档的 [OpenAI compatibility](https://docs.ollama.com/api/openai-compatibility) 页（上一版引用的地址是 `docs.ollama.com/openai`，现行页面在 API 目录下）提供 OpenAI 兼容层，支持 OpenAI API 的一个子集：Base URL 是 `http://localhost:11434/v1/`，API key 填 `ollama` 即可（官方标注 required but ignored——要填，但不校验）。这意味着下游一切生态——第三方客户端、你自己写的脚本、乃至 OpenCode 的 provider 层——都能即插即用，换引擎不改代码。这也是我把多家引擎接进同一个编码工作流的基本盘，动态切换思路详见新书《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》（清华大学出版社签约，编写中）所讲的动态工作流。

覆盖面与边界（以官方页为准）：

| 端点 | 支持 | 不支持 |
|---|---|---|
| `/v1/chat/completions` | 对话补全、流式、JSON mode、可复现输出、视觉、工具调用、思考控制（thinking 模型）。请求字段：`model`、`messages`（文本、base64 图片、`content` 数组）、`frequency_penalty`、`presence_penalty`、`response_format`、`seed`、`stop`、`stream`、`stream_options`（`include_usage`）、`temperature`、`top_p`、`max_tokens`、`tools`、`reasoning_effort`、`reasoning.effort` | Logprobs；图片 URL（只认 base64）；`tool_choice`、`logit_bias`、`user`、`n` |
| `/v1/completions` | 文本补全、流式、JSON mode、可复现输出。请求字段：`model`、`prompt`、`frequency_penalty`、`presence_penalty`、`seed`、`stop`、`stream`、`stream_options`（`include_usage`）、`temperature`、`top_p`、`max_tokens`、`suffix` | Logprobs；`best_of`、`echo`、`logit_bias`、`user`、`n`；`prompt` 目前只接受字符串 |
| `/v1/models`、`/v1/models/{model}` | 模型发现 | — |
| `/v1/embeddings` | `model`、`input`（字符串或字符串数组）、`encoding_format`、`dimensions` | token 数组输入；`user` |
| `/v1/responses` | v0.13.3 新增。流式、工具调用（function calling）、思考摘要（thinking 模型）。字段：`model`、`input`、`instructions`、`tools`、`stream`、`temperature`、`top_p`、`max_output_tokens`、`reasoning.effort`、`think`（Ollama 扩展：布尔、模型定义的字符串或 `null`） | 状态化请求：`previous_response_id`、`conversation`；`truncation` |
| `/v1/audio/speech`、`/v1/audio/transcriptions`、`/v1/audio/translations` | 语音生成、转写、翻译；speech 自 v0.40.8、translations 自 v0.40.12 加入 | 细节见进阶篇 |

`/v1/models` 两个小注：`created` 对应模型最后修改时间，`owned_by` 是 ollama 用户名，默认 `library`。

四个边界要背下来：

1. **不支持的请求字段别带。** `tool_choice`、`logit_bias`、`user`、`n`、Logprobs——下游代码用到这些特性，接过来之前先过一遍。
2. **图片只认 base64，不认 URL。**
3. **`/v1/responses` 是无状态的。** 每次请求自己带全历史，别按云端习惯写 `previous_response_id` 或 `conversation`。
4. **思考控制的取值别写死。** `reasoning_effort` 与 `reasoning.effort` 的取值由各模型的元数据定义，用 `/api/show` 查每个模型支持的取值与默认值；模型按元数据解析命名档位时，支持的名字原样生效，不支持的名字回落到模型默认值。只支持开关思考的模型，把识别得出的兼容档位映射为 `true`，`"none"` 映射为 `false`。没有元数据的模型保留兼容别名：`"minimal"` 映射到 `"low"`，`"xhigh"` 或 `"ultra"` 映射到 `"max"`。GPT-OSS 另有一套转换：`"minimal"` 用 `"low"`，`"xhigh"` 或 `"ultra"` 用 `"high"`，`"none"` 也用 `"low"`，因为它关不掉思考。

上一版把取值写死成 high/medium/low/max/none，这是漂移：现行官方页不再给固定清单，改由模型自己声明。

最小可跑的客户端，先装 OpenAI 客户端 `pip install openai`：

```python
from openai import OpenAI

client = OpenAI(
    base_url='http://localhost:11434/v1/',
    api_key='ollama',  # required but ignored
)

chat_completion = client.chat.completions.create(
    messages=[
        {
            'role': 'user',
            'content': '用一句话解释什么是模型量化',
        }
    ],
    model='gemma4:e2b',
)
print(chat_completion.choices[0].message.content)
```

Responses API 用同一个客户端就能调：

```python
responses_result = client.responses.create(
    model='gemma4:e2b',
    input='用一句话解释什么是模型量化',
)
print(responses_result.output_text)
```

两个实战技巧。其一，模型别名：`ollama cp llama3.2 gpt-3.5-turbo`——官方说明是给依赖默认 OpenAI 模型名的工具用的，把现有模型复制成一个临时名字，之后请求的 `model` 字段直接写 `gpt-3.5-turbo`，不认新名字的下游代码就被「骗」过去了。其二，上下文长度：兼容端点改不了它，得用 Modelfile 的 `PARAMETER num_ctx` 创建一个新模型来调：

```text
FROM <some model>
PARAMETER num_ctx <context size>
```

本地推理用之前先 `ollama pull`。直接请求云端则用 `https://ollama.com/api/tags` 里的标识符，不需要 pull；经已登录的本地服务，可以选 `gemma4:cloud` 这类云模型。

**怎么验证。** 上面那段 Python 能打印出回答，插口就是通的；再换任意一个 OpenAI SDK 把 base_url 指过来发一轮对话，链路即算接通。

## 另外两个插口：Anthropic 兼容端点与原生 API

**为什么不止一个插口。** 工具只会说哪种协议，就得有哪种插口。Claude Code 说的是 Anthropic Messages 协议——Ollama 官方 Claude Code 集成页写明，Ollama 正是通过 Anthropic 兼容 API 把 Claude Code 接到本地与云端模型上的。上一版只提了 OpenAI 兼容与原生 API 两个插口，这次补齐。

| 插口 | 地址 | 谁在用 | 何时选 |
|---|---|---|---|
| OpenAI 兼容 | `http://localhost:11434/v1/` | OpenAI SDK、绝大多数第三方客户端、OpenCode、Codex CLI | 默认选它，生态最大 |
| Anthropic 兼容 | `http://localhost:11434/v1/messages` | Claude Code | 工具只会说 Anthropic 协议时 |
| 原生 API | `http://localhost:11434/api/*` | Ollama 官方的 Python、JavaScript 库与各集成 | 要用 Ollama 独有参数（如 `keep_alive`、`options`）时 |

Anthropic 兼容的最小请求，就是四步上手里第二条 curl：请求头带 `anthropic-version: 2023-06-01`，请求体必须有 `max_tokens`。两个兼容层各自只覆盖原 API 的一个子集（官方原话：OpenAI and Anthropic compatibility each cover a subset of the original API），Anthropic 一侧的细则以官方 Anthropic compatibility 页为准。

原生 API 最小请求：

```bash
curl http://localhost:11434/api/chat \
  -H "Content-Type: application/json" \
  -d '{"model": "gemma4:e2b", "messages": [{"role": "user", "content": "用一句话解释什么是模型量化"}], "stream": false}'
```

答案在 `message.content`。原生 API 多出两样兼容层没有的东西：`keep_alive` 控制模型驻留，`options` 直接传运行参数（环境变量一节细讲）。

云端直连是第四条路：不需要本地安装，设好 `OLLAMA_API_KEY`，Base URL 换成 `https://ollama.com/v1`。官方三条提醒：本地模型跳过这一步；key 放在应用服务端，别进浏览器代码和源码仓库；云端 API 不支持状态化 Responses、经 `/v1/responses` 的内置网页搜索、自定义或自由格式的工具调用回放。

```bash
export OLLAMA_API_KEY="your_api_key"
```

## Modelfile：把配置固化成模型

**为什么需要它。** 系统提示词、温度、上下文长度反复调，每次重敲不现实。Modelfile（官方参考页 [Modelfile Reference](https://docs.ollama.com/modelfile)）是创建和分享自定义模型的蓝图，把这些固化成一个新模型名，`ollama run` 随叫随到。最小示例（官方示例就是 FROM + PARAMETER + SYSTEM 三件套）：

```text
# 文件名：Modelfile
FROM llama3.2
PARAMETER temperature 1
PARAMETER num_ctx 4096
SYSTEM 你是代码评审助手。回答保持简短：先给结论，再给理由。
```

创建并运行：

```bash
ollama create reviewer -f ./Modelfile
ollama run reviewer
```

预期效果：`ollama ls` 多出一个 `reviewer`，run 进去后人设与参数已生效——等于有了一个预配置的专属模型。

再来一个接编码 Agent 的版本。上下文要开到 64000 以上（见前面那一节），又不想动全局环境变量，就固化进模型：

```text
# 文件名：Modelfile.agent
FROM gemma4
PARAMETER num_ctx 64000
SYSTEM 你是代码助手。改动前先读相关文件，回答保持简短。
```

```bash
ollama create gemma4-agent -f ./Modelfile.agent
ollama run gemma4-agent
```

指令全景（现行官方参考页，共八条）：

| 指令 | 是否必需 | 作用 | 怎么写 |
|---|---|---|---|
| `FROM` | 必需 | 定义基础模型 | `FROM llama3.2` |
| `PARAMETER` | 可选 | 设定模型运行参数 | `PARAMETER temperature 1` |
| `TEMPLATE` | 可选 | 发给模型的完整提示模板，用 Go template 语法，写法随模型而异 | `TEMPLATE """…"""` |
| `SYSTEM` | 可选 | 模板里使用的系统消息 | `SYSTEM """…"""` |
| `LICENSE` | 可选 | 模型共享或分发所依据的法律许可 | `LICENSE """…"""` |
| `MESSAGE` | 可选 | 注入消息历史，引导模型照着回答；角色 `system`、`user`、`assistant` | `MESSAGE user …` |
| `REQUIRES` | 可选 | 模型要求的 Ollama 最低版本 | `REQUIRES 0.14.0` |
| `CAPABILITY` | 可选 | 给 GGUF 或 MLX 模型追加能力声明，不清除继承或推断出的能力；可重复写多条 | `CAPABILITY decision` |

上一版指令表里的 ADAPTER 不在现行官方指令表里，已删；`CAPABILITY` 是这次新补的——官方提醒 `decision` 只用于按 System One 决策提示词训练过的权重。

`FROM` 的四种来源：

| 来源 | 写法 | 注意 |
|---|---|---|
| 已有模型 | `FROM llama3.2` | 也可带 tag：`FROM <model name>:<tag>` |
| Safetensors 权重 | `FROM <model directory>` | 目录里要有受支持架构的 Safetensors 权重 |
| 单个 GGUF 文件 | `FROM ./ollama-model.gguf` | 路径写绝对路径，或相对 Modelfile 所在位置 |
| 分片 GGUF | `FROM ./model-*.gguf` | 保留原始分片文件名，用通配符匹配每个分片；也可以每个分片各写一行 `FROM` |

模板变量三个：`{{ .System }}`、`{{ .Prompt }}`、`{{ .Response }}`。`{{ .Response }}` 之后的文本在生成回答时会被省略。

`PARAMETER` 参数全表（名称 / 类型 / 默认值 / 取值 / 何时用）：

| 参数 | 类型 | 默认值 | 取值说明 | 何时用 |
|---|---|---|---|---|
| `num_ctx` | int | 2048 | 生成下一个 token 时可用的上下文窗口大小 | 长文档、Agent、编码工具；实际默认见上下文一节 |
| `repeat_last_n` | int | 64 | 0 = 关闭；-1 = 等于 `num_ctx` | 调防重复的回溯范围 |
| `repeat_penalty` | float | 1.0（即关闭） | 越高罚得越狠（如 1.5），越低越宽松（如 0.9） | 模型开始复读时略调高 |
| `temperature` | float | 0.8 | 越高越发散 | 抽取、评审调低；要多样性调高 |
| `seed` | int | 0 | 设成固定值，同一提示得到同样文本 | 要可复现结果时 |
| `stop` | string | — | 遇到即停止生成并返回；写多行 `stop` 可叠加多个 | 模型答完还往下接着写时 |
| `num_predict` | int | -1（无限生成） | 生成 token 数上限 | 要限制输出长度时 |
| `draft_num_predict` | int | 独立草稿模型为 4 | 有草稿模型时每步最多预测的草稿 token 数；内嵌 MTP 张量必须显式设置；0 = 关闭推测解码 | 想关掉或调整推测解码 |
| `top_k` | int | 40 | 越高越多样（如 100），越低越保守（如 10） | 答得离谱时调低 |
| `top_p` | float | 0.9 | 越高越多样（如 0.95），越低越聚焦（如 0.5） | 与 `top_k` 配合使用 |
| `min_p` | float | 0.0（即关闭） | 相对最可能 token 概率的最小阈值：`p` = 0.05、最可能 token 概率为 0.9 时，低于 0.045 的被过滤 | `top_p` 的替代方案，兼顾质量与多样性 |

`draft_num_predict` 与 `min_p` 是相对上一版新增的两行。

官方写明两个使用细节：Modelfile 不区分大小写，指令顺序任意——怎么顺手怎么写。

**想改官方模型的模板怎么办。** 先抄出来再改：

```bash
ollama show --modelfile llama3.2
```

输出的 `FROM` 行指向本地 blob 的绝对路径，官方在输出里留了注释：基于它写新 Modelfile 时，把 `FROM` 行换成 `FROM llama3.2:latest`。

**怎么验证。** create 成功后 `ollama ls` 出现新名字；进去问一句「你是谁」，确认 SYSTEM 人设生效；再 `ollama ps` 看 CONTEXT 列，确认 `num_ctx` 吃上了。

## 导入与分享：手里的权重怎么变成 Ollama 模型

**为什么单讲。** 团队自己量化或微调出来的权重，不走导入就只能在 Ollama 之外跑。

| 来源 | 做法 |
|---|---|
| Safetensors | 写一个 Modelfile，`FROM` 指向权重目录；Modelfile 与权重同目录时直接 `FROM .`。在 Modelfile 所在目录执行 `ollama create my-model`，再 `ollama run my-model` |
| 单个 GGUF | `FROM /path/to/file.gguf`，然后 `ollama create my-model` |
| 分片 GGUF | 保留原始分片文件名，`FROM /path/to/model-*.gguf` |

一条硬边界：Ollama 导入时不量化 GGUF 模型。要量化，先用 GGUF 工具做好，比如 llama.cpp 的 `llama-quantize`，再导入。量化档位怎么挑，见 [06 量化与推理引擎横评](./06-量化与推理引擎横评.md)与 [09 llama.cpp 与 GGUF](./09-llama.cpp与GGUF.md)。

分享到 ollama.com：

```bash
ollama cp mymodel myuser/mymodel   # 模型名前面必须是你的用户名
ollama push myuser/mymodel
```

之后别人一条命令就能跑：`ollama run myuser/mymodel`。前提两步：注册账号（用户名会成为模型名的一部分）；在 `https://ollama.com/settings/keys` 添加 Ollama Public Key。公钥位置：macOS `~/.ollama/id_ed25519.pub`，Linux `/usr/share/ollama/.ollama/id_ed25519.pub`，Windows `C:\Users\<username>\.ollama\id_ed25519.pub`。这把公钥同时用于三件事：推送模型、拉取私有模型、运行云端托管的模型。

## 进阶能力导览

思考、结构化输出、语音、嵌入这几项，本篇只给入口，细节与算例全在 [07 Ollama 进阶](./07-Ollama进阶.md)：

| 能力 | 官方命令行长什么样 | 去哪看 |
|---|---|---|
| 工具调用与流式 | Quickstart 的 Next steps 直接指向 Tool calling 与 Stream responses 两篇 | 07 |
| 思考控制 | 兼容端点的 `reasoning_effort`、`reasoning.effort`、`think`；取值用 `/api/show` 查 | 07 |
| 结构化输出 | 兼容端点的 JSON mode（`response_format`） | 07 |
| 决策模型 | `ollama run nimble --ask "Is a refund being requested?" < ticket.txt`；后跟 `--choice` 给选项、`--level` 给等级 | 07 |
| 视觉 | `ollama run gemma4 "What's in this image?"`，图片路径直接写在提示后面 | 07 |
| 语音 | `ollama run phonon "Hello from Ollama."`；`--voice Zoey` 换音色；输出重定向即存成 WAV | 07 与 [08 嵌入重排与语音本地化](./08-嵌入重排与语音本地化.md) |
| 嵌入 | `ollama run embeddinggemma "Hello world"`，输出 JSON 数组 | 08 |

`--ask` 的语义（官方 CLI 页）：每个问题默认答 yes 或 no，除非后面跟着 `--choice` 的标签或 `--level` 的等级；要判断的内容用管道送入，或写在模型名后面，文本或 JSON 都行。

## 命令速查

全部来自官方 CLI 文档与其余官方页面：

| 命令 | 干什么 |
|---|---|
| `ollama` | 跟着 setup 提示走：登录用云模型，或选本地模型 |
| `ollama run <model>` | 跑对话；模型不在本地会自动下载；`/bye` 退出 |
| `ollama pull <model>` | 拉模型 |
| `ollama ls` | 列本地模型（不是 list） |
| `ollama ps` | 看运行中的模型：SIZE、PROCESSOR、CONTEXT、UNTIL |
| `ollama stop <model>` | 停止运行中的模型，立即释放内存 |
| `ollama rm <model>` | 删除模型 |
| `ollama serve` | 启动服务端；`ollama serve --help` 列出可设的环境变量 |
| `ollama create <name> -f ./Modelfile` | 按 Modelfile 创建自定义模型 |
| `ollama show --modelfile <model>` | 查看某个模型的 Modelfile |
| `ollama cp <源> <别名>` | 复制出别名模型；也是改成「用户名/模型名」的办法 |
| `ollama push <user>/<model>` | 把模型推到 ollama.com |
| `ollama launch` | 交互式配置并启动集成应用 |
| `ollama launch claude --model qwen3.5` | 指定模型启动指定集成 |
| `ollama launch droid --config` | 只配置不启动 |
| `ollama signin` / `ollama signout` | 账号登录、登出 |

`ollama launch` 支持的集成，CLI 文档列了五个：OpenCode、Claude Code、Codex、VS Code、Droid。上一版举例里的 openclaw 不在现行清单里，已删。各集成的具体接法见 [05 接入编码工具](./05-接入编码工具.md)。

多行输入：对话里用三引号 `"""` 包裹多行内容，贴长文档专用。

## 环境变量：先会设，再谈设什么

**为什么先讲怎么设。** 环境变量设错位置，等于没设。官方给三种运行方式各一套做法：

| 运行方式 | 怎么设 |
|---|---|
| macOS 应用 | `launchctl setenv OLLAMA_HOST "0.0.0.0:11434"`，每个变量调一次，然后重启 Ollama 应用 |
| Linux systemd 服务 | `systemctl edit ollama.service`，在 `[Service]` 下每个变量加一行 `Environment`，保存后 `systemctl daemon-reload` 与 `systemctl restart ollama` |
| Windows | 先从任务栏退出 Ollama，在系统设置里编辑用户账户的环境变量，确定保存后从开始菜单重新启动；Ollama 继承用户与系统环境变量 |

```ini
[Service]
Environment="OLLAMA_HOST=0.0.0.0:11434"
```

高频变量全表（按 2026-11-24 现行官方 FAQ 与 Context length 页重核）：

| 变量 | 作用 | 默认值 | 何时动它 |
|---|---|---|---|
| `OLLAMA_HOST` | 服务监听地址与端口 | `127.0.0.1:11434` | 要让局域网访问 |
| `OLLAMA_MODELS` | 模型存储目录 | macOS `~/.ollama/models`；Linux `/usr/share/ollama/.ollama/models`；Windows `C:\Users\%username%\.ollama\models` | 系统盘紧张 |
| `OLLAMA_CONTEXT_LENGTH` | 默认上下文窗口（token 数） | FAQ 写 4096；Context length 页写按显存分档 | 接编码 Agent、跑长文档 |
| `OLLAMA_NUM_PARALLEL` | 每个模型同时处理的请求数上限 | 未设或为 0 时：MLX on Metal 按可用内存与模型缓存需求取保守默认值；其它后端为 1 | 多人共用一台机器 |
| `OLLAMA_MAX_LOADED_MODELS` | 同时常驻的模型数上限，前提是内存放得下 | 3 × GPU 数；纯 CPU 推理为 3 | 要在多个模型间频繁切换 |
| `OLLAMA_KEEP_ALIVE` | 模型驻留内存时长 | 5 分钟 | 想常驻，或用完即卸 |
| `OLLAMA_MAX_QUEUE` | 忙时排队请求上限，超过返回 `503` overloaded | 512 | 并发高峰被拒 |
| `OLLAMA_FLASH_ATTENTION` | Flash Attention 开关 | 所选后端与设备支持时自动启用 | 要强制开（`=1`）或关（`=0`） |
| `OLLAMA_KV_CACHE_TYPE` | KV 缓存量化类型，全局生效 | `f16` | 长上下文吃内存 |
| `OLLAMA_ORIGINS` | 额外允许的跨域来源 | `127.0.0.1`、`0.0.0.0` | 浏览器或扩展直连 API |
| `OLLAMA_NO_CLOUD` | 设为 `1` 关闭云功能（云模型与网页搜索） | — | 纯本地、不许出网 |
| `OLLAMA_API_KEY` | 云端模型的 API key | — | 用云端托管模型 |
| `OLLAMA_CHANNEL` | 安装通道，`preview` 装预发布版 | — | 要尝鲜 |
| `HTTPS_PROXY` | 拉模型的代理 | — | 内网经代理出网 |

逐条补细节：

- **`OLLAMA_KEEP_ALIVE`** 的取值四种：时长字符串（如 `"10m"`、`"24h"`）；秒数（如 `3600`）；任意负数表示一直驻留（`-1` 或 `"-1m"`）；`0` 表示生成完立即卸载。原生 API 的 `keep_alive` 参数取值相同，并且会覆盖 `OLLAMA_KEEP_ALIVE`。
- **`OLLAMA_KV_CACHE_TYPE`** 三档：`f16` 高精度高内存（默认）；`q8_0` 约占 `f16` 一半内存，精度损失很小，官方推荐不用 `f16` 时选它；`q4_0` 约占四分之一，中小幅精度损失，上下文越长越明显。前提是 Flash Attention 开着；高 GQA 计数的模型（如 Qwen2）受量化影响可能更大。
- **`OLLAMA_NUM_PARALLEL`** 的内存账：并行处理会让上下文按并行数倍增——官方例子是 2K 上下文配 4 个并行请求，实际是 8K 上下文加额外内存分配。所以它和 `OLLAMA_CONTEXT_LENGTH` 是乘积关系，只调一个看不见全貌。
- **`OLLAMA_MODELS`** 在 Linux 标准安装下，`ollama` 用户要对新目录有读写权限：`sudo chown -R ollama:ollama <directory>`。
- **`OLLAMA_NO_CLOUD`** 的等价写法是在 `~/.ollama/server.json` 里设 `"disable_ollama_cloud": true`；改完重启，日志出现 `Ollama cloud disabled: true` 即生效。关闭后会失去云模型与网页搜索。
- **`OLLAMA_ORIGINS`** 要放行浏览器扩展，得显式写出扩展的来源模式，例如：`OLLAMA_ORIGINS=chrome-extension://*,moz-extension://*,safari-web-extension://* ollama serve`。
- **`HTTPS_PROXY`** 只走 HTTPS，代理证书要装成系统证书。官方明确别设 `HTTP_PROXY`：拉模型不用 HTTP，设了反而可能打断客户端到服务端的连接。Docker 里用 `-e HTTPS_PROXY=https://proxy.example.com`。

上一版的两处漂移：`OLLAMA_NUM_PARALLEL` 的默认值不是简单的 1（MLX on Metal 是例外）；`OLLAMA_CONTEXT_LENGTH` 的默认值，官方两处口径不一。

三个最常救命的变量不变：`OLLAMA_HOST`（共享服务）、`OLLAMA_MODELS`（挪盘）、`OLLAMA_NUM_PARALLEL` + `OLLAMA_CONTEXT_LENGTH`（并发内存账）。GGUF 量化档位的深讲（Q4_K_M 里 K 和 M 的含义、K-quant 体系与 AWQ/GPTQ/FP8 的关系）独立成篇见 [06 量化与推理引擎横评](./06-量化与推理引擎横评.md)，本篇速读表够日常用。

**模型常驻与预热。** 第一次请求慢，多半是模型还没加载。预热发一个空请求即可：

```bash
curl http://localhost:11434/api/generate -d '{"model": "mistral"}'
# 或者
ollama run llama3.2 ""
```

要让它一直留在内存：`curl http://localhost:11434/api/generate -d '{"model": "llama3.2", "keep_alive": -1}'`；要立刻卸载：`ollama stop llama3.2`，或 `keep_alive` 传 `0`。

**多显卡怎么放。** 加载新模型时，Ollama 先算所需显存与当前可用显存：能整块放进某一张卡，就放那一张——跨 PCI 总线传输最少，通常最快；放不进任何一张，才摊到所有卡上。GPU 推理下，新模型必须能完整放进显存，才允许与其他模型并发加载。

**把服务暴露到网络。** Ollama 默认只绑 `127.0.0.1:11434`，改 `OLLAMA_HOST` 才对外。前面挂 Nginx 时把 Host 头带回服务端（官方示例：`proxy_pass http://localhost:11434;` 与 `proxy_set_header Host localhost:11434;`）；内网穿透工具同理要带 host 头，例如 `ngrok http 11434 --host-header="localhost:11434"`。

**新机器怎么自检。** 按「pull → ls → run → ps」四连跑一遍，四条输出都对得上，环境就没问题。排查时先看日志：macOS 上在 `~/.ollama/logs`，`app.log` 是图形应用最近的日志，`server.log` 是服务端最近的日志。

## 踩坑：症状 → 原因 → 解法

| 症状 | 原因 | 解法 |
|---|---|---|
| 接上编码 Agent 后，任务走到一半模型「忘事」，或报上下文不够 | 默认上下文按显存分档，小显存机器只有 4k；官方要求 Agent 类任务至少 64000 | `OLLAMA_CONTEXT_LENGTH=64000 ollama serve`，再用 `ollama ps` 核对 CONTEXT 列 |
| `ollama ps` 的 PROCESSOR 不是 `100% GPU`，出字明显变慢 | 显存装不下，部分层落到 CPU；常见诱因是上下文开太大 | 降回小一档量化或参数量，或减小上下文；官方建议避免卸载到 CPU |
| 并发一上来就返回 `503` overloaded | 排队请求超过 `OLLAMA_MAX_QUEUE`（默认 512）；或内存不足，新模型加载不进来 | 调大队列只是缓冲，根上要算内存账：并行数 × 上下文长度 |
| 调大 `OLLAMA_NUM_PARALLEL` 后内存吃紧 | 上下文按并行数倍增（2K × 4 = 8K） | 并行数与上下文长度一起算，别只调一个 |
| 设了 KV 缓存量化却没省内存 | 需要 Flash Attention 先开着；且该选项全局生效 | `OLLAMA_FLASH_ATTENTION=1`，重启后用 `ollama ps` 看占用 |
| 改了环境变量不生效 | 服务进程没重启；或设错了地方——macOS 应用不读 shell 的 export，Windows 要先退出再设 | 按平台用官方步骤；`ollama serve --help` 查可设的变量 |
| 下游报「模型不存在」，或请求里的某些字段被吞 | 工具硬编码了模型名；或用了不支持的 `tool_choice`、`n`、`logit_bias`、`user`；图片只给了 URL | `ollama cp` 起别名；去掉不支持的字段；图片改 base64 |
| 本地 Responses 请求要「续接上一轮」却接不上 | Ollama 只支持无状态 Responses，没有 `previous_response_id` 与 `conversation` | 每次请求自带全量历史 |
| 第一次请求特别慢 | 模型尚未加载进内存 | 发空请求预热；或用 `keep_alive` 让它常驻 |
| macOS 上用 Docker 跑，没有 GPU 加速 | Docker Desktop on macOS 没有 GPU 直通与模拟 | macOS 直接装应用；Docker 加 GPU 只在 Linux 与 Windows（WSL2）可行，需要 nvidia-container-toolkit |
| 拉模型失败或很慢（代理环境） | 设了 `HTTP_PROXY`，或证书不是系统证书 | 只设 `HTTPS_PROXY`；自签证书要打进镜像 |

最后一条的完整做法（官方 FAQ）：自签证书的代理，把证书打进镜像再跑：

```dockerfile
FROM ollama/ollama
COPY my-ca.pem /usr/local/share/ca-certificates/my-ca.crt
RUN update-ca-certificates
```

```bash
docker build -t ollama-with-ca .
docker run -d -e HTTPS_PROXY=https://my.proxy.example.com -p 11434:11434 ollama-with-ca
```

## 决策指引

| 场景 | 用 Ollama | 别用 Ollama | 去哪 |
|---|---|---|---|
| 个人单机尝鲜、给编码 Agent 接本地模型 | 是 | | |
| 团队共享、高并发、追求吞吐 | | 是，它不为多人并发设计 | [03 vLLM 生产级部署](./03-vLLM生产级部署.md) |
| 手里已有 GGUF 或 Safetensors 权重 | 是，导入即可 | | |
| 要自己做量化 | | 是，导入时不量化 | [09 llama.cpp 与 GGUF](./09-llama.cpp与GGUF.md) |
| 数据不能出网，连账号都不想登 | 是，`OLLAMA_NO_CLOUD=1` | | |
| 显存不够，想用更大的开源模型 | 云端托管模型；但数据会出域 | | [01 为什么要本地化](./01-为什么要本地化.md) |
| macOS 上想用 Docker 跑 | | 是，没有 GPU 加速 | 直接装应用 |

改参数的三种手段怎么选：

| 手段 | 作用范围 | 何时用 |
|---|---|---|
| `/set parameter`（`ollama run` 内） | 当前会话 | 临时试参数 |
| 环境变量 | 服务端 | 全局默认：上下文、并发、代理 |
| Modelfile + `ollama create` | 一个模型，跟着模型走 | 固化人设与参数，或要 `ollama push` 分享 |

## 边界与去向

一句话收束定位：Ollama 负责让你用最低成本拥有「本机有个模型」，舒适区是单机、单人、低并发。官方 FAQ 对隐私的口径也很清楚：本地运行时看不到你的 prompts 与数据；换成云端托管模型就是另一回事了，那笔账在 [01 为什么要本地化](./01-为什么要本地化.md)里算过。

三个信号出现时该挪窝：多人同时用，搬去 [03 vLLM 生产级部署](./03-vLLM生产级部署.md)，吞吐与并发是它的主场；要给编码工具换引擎，看[05 接入编码工具](./05-接入编码工具.md)；拿不准该选哪个国产模型，先读[04 国产模型横评](./04-国产模型横评.md)再回来拉 tag。

动手前自检四步：预算核对（目标 tag 的体积数字对内存/显存）、四步上手跑通、上下文开到任务需要的长度并用 `ollama ps` 确认模型完整在 GPU 上、用你自己的回归集给候选档位排出名次。四步齐了，这台机器上的本地模型才算真正部署完。

## 关联篇目

- 还没想好要不要本地化：[01 为什么要本地化](./01-为什么要本地化.md)
- 多人并发、吞吐优先：[03 vLLM 生产级部署](./03-vLLM生产级部署.md)
- 编码工具换引擎：[05 接入编码工具](./05-接入编码工具.md)
- 思考、结构化输出、语音、嵌入的进阶用法：[07 Ollama 进阶](./07-Ollama进阶.md)

## 参考来源

- Ollama 官方文档首页：https://docs.ollama.com — 2026-11-24 复核
- Ollama Quickstart：https://docs.ollama.com/quickstart — 2026-11-24 复核
- Ollama CLI Reference：https://docs.ollama.com/cli — 2026-11-24 复核
- Ollama Modelfile Reference：https://docs.ollama.com/modelfile — 2026-11-24 复核
- Ollama Context length：https://docs.ollama.com/context-length — 2026-11-24 复核
- Ollama OpenAI compatibility：https://docs.ollama.com/api/openai-compatibility — 2026-11-24 复核
- Ollama Claude Code 集成页：https://docs.ollama.com/integrations/claude-code — 2026-11-24 复核
- Ollama macOS：https://docs.ollama.com/macos — 2026-11-24 复核
- Ollama Local FAQ：https://docs.ollama.com/faq — 2026-11-24 复核
- Ollama Importing a Model：https://docs.ollama.com/import — 2026-11-24 复核
- Ollama GitHub 仓库（安装脚本与发行包）：https://github.com/ollama/ollama — 2026-08-27 核实
- Ollama 官网与模型库：https://ollama.com、https://ollama.com/library — 2026-08-27 页面快照；筛选入口 `?c=tools`、`?c=cloud` 于 2026-11-24 复核
- gemma4 tags 页：https://ollama.com/library/gemma4/tags — 2026-08-27 页面快照

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
