# 01 最小可用 Agent

> 对照本篇各官方来源核实于 2026-08-27；**2026-11-24 复核**：按 Anthropic「Tool use」系列文档（概览、Define tools、How tool use works、Handle tool calls、Troubleshooting）与 OpenAI「Function calling」指南，重核工具定义、`tool_use` / `tool_result` 块、`stop_reason`、`tool_choice`，并把示例代码按现行 SDK 改正；工具更新较快，遇不一致以官方为准。

> 用 Claude Code 是「开车」，本目录是「学造车」。这篇是造车第一课：不绑任何 Agent 框架，只用官方 SDK 最裸的一层调用，把 Agent 的最小结构亲手写一遍。下一站是 [02 ReAct 循环与工具编排](./02-ReAct循环与工具编排.md)；工具怎么声明得稳见 [09 工具设计](./09-工具设计.md)。只想开车不想造车的，直接去 [claude-code 目录](../claude-code/README.md)。

## 这一篇解决什么问题

Agent 这个词被讲得太玄：有人把它讲成一种「新物种」，有人把它讲成一堆框架名词。剥掉所有包装，它的内核是一个不多几行的循环结构——模型、循环、工具，三件东西拼起来，就是一个能自主干多步任务的程序。

为什么要亲手写一遍？因为它便宜到离谱（约五十行，含注释），而回报大得离谱：写过一次之后，你看任何一个 Agent 产品——它为什么在「念叨」、为什么突然要调工具、为什么卡住重试、为什么会失控烧 token——心智瞬间透明。之前你是在看魔术，之后你看到的是手法。本文路线：先拆公式，再拆 function calling 的消息结构，然后上代码，装上两道护栏，过一遍官方列出的高频故障，最后拿成品对账看你还差哪几层。

## 一、公式：模型 + 循环 + 工具

**Agent = 模型 + 循环 + 工具。** 三者缺一不可，而且每缺一件，退化成的样子都很具体：

| 拿掉哪一件 | 剩下的是什么 | 真实世界对应 |
|---|---|---|
| 拿掉工具 | 模型只能靠参数里的知识干说 | 聊天机器人、套壳问答 |
| 拿掉循环 | 模型调一次工具就戛然而止，没人把结果喂回去 | 一次性 function calling 脚本，干不了多步任务 |
| 拿掉模型 | 一段写死的普通代码 | 你三个月前写的自动化脚本 |
| 三件齐 | 目标进、结果出，中间走几步由模型自己决定 | Claude Code、各类 coding agent |

最容易低估的是**循环**。很多人第一次接 function calling，跑通「问天气 → 调 API → 返回结果」就结束了，然后困惑：这跟直接写个函数有什么区别？区别就在循环——工具结果喂回模型、模型再决定下一步，这个「再决定」才是 Agent 能干多步任务的原因。循环是骨架，模型是决策者，工具是手脚。

**工具的表面也比想象中宽。** 它可以是一个本地函数（查天气）、一次 HTTP 调用（查库存），也可以是一次向量库检索——「查知识库」本质就是一个工具。以向量数据库 Qdrant 为例，官方 quickstart 的检索内核就几行（来源：[Qdrant Quickstart](https://qdrant.tech/documentation/quickstart/)，2026-08-27 核实；本轮资料没有它的新快照）：

```python
# 「查知识库」工具的最小内核：把问题向量化后去库里捞最相近的几条
client = QdrantClient(url="http://localhost:6333")      # 连本地 Docker 服务端
hits = client.query_points(                              # quickstart 的检索入口
    collection_name="docs",
    query=[0.2, 0.1, 0.9, 0.7],                          # 嵌入模型产出的查询向量
    limit=3,
).points                                                 # 取回最相近的 3 个点
# 预期效果：返回按相似度排序的 3 个点，把它们的 payload 塞进提示词，就是最朴素的检索工具
```

前置值得单独提一句：Qdrant quickstart 的安装方式是 Docker 起服务端（`docker pull qdrant/qdrant` 后映射 6333、6334 端口，把宿主机目录挂到容器 `/qdrant/storage`，数据就落在挂载目录里），页面上并没有 pip 装服务端的路径——这就是为什么要对照官网而不是照抄旧教程。检索结果的注入与切片策略，工程视角见 [04 RAG 工程大章](./04-RAG工程大章.md)。

**怎么验证**：拿任何一个自称 Agent 的产品套三要素自查——找不到工具的是聊天机器人，找不到循环的是一次性脚本。自查完你会发现，市面上大半「Agent」过不了这道关。

### 工具在哪运行：三类，决定你要写多少代码

工具之间的首要差别是代码在哪跑。按运行位置分三类，类别直接决定你的应用要负责什么（来源：[How tool use works](https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works)，2026-11-24 复核）：

| 类型 | 谁执行 | 包括什么 | 你要做什么 |
|---|---|---|---|
| 用户自定义工具 | 你的应用 | 你自己声明 schema 的业务函数；绝大多数工具调用属于这类 | 写 schema、跑代码、回传结果、驱动循环 |
| Anthropic schema 工具 | 你的应用 | `memory`、`bash`、`text_editor`、`computer`、`browser` | 执行方式和上一行完全相同；区别是 schema 由官方发布、模型按这套签名训练过，调用更可靠、出错后恢复更好 |
| 服务端工具 | Anthropic 的基础设施 | `web_search`、`web_fetch`、`code_execution`、`tool_search` | 在请求里启用即可，不用构造 `tool_result`；响应里看到的是 `server_tool_use` 块 |

执行模型只有两种：前两类都要你自己驱动循环——每次工具调用都是一次往返，模型提要求、你执行、你回报、模型继续；第三类由服务端自己循环，一次请求内部可能跑好几轮搜索或代码执行，你只读最终结果。例外只有两个：服务端循环触到迭代上限被暂停，或者服务端工具和你自己的工具被放进同一组并行调用——这两种情况的停止原因见下文 `stop_reason` 一表，处理办法在 [02 篇](./02-ReAct循环与工具编排.md)。

### 什么时候该用工具，什么时候别用

| 该用工具 | 别用工具 |
|---|---|
| 有副作用的动作：发邮件、写文件、改记录。模型能描述这些动作，但只有工具能执行 | 模型靠训练知识就能答：摘要、翻译、通识问答 |
| 新鲜或外部的数据：当前价格、今天的天气、数据库里的内容 | 一次性问答，没有任何副作用——没有东西要跑，就没有工具的事 |
| 要结构化、形状有保证的输出：要一个字段确定的 JSON 对象，而不是「恰好包含这些信息」的一段话 | 工具调用的延迟会压过一个轻量回答——每次工具调用至少多一次往返，轻任务里开销可能超过正事 |
| 要调用既有系统：数据库、内部 API、文件系统 | |

一个判断信号：如果你正在写正则，从模型的文字输出里抠一个「决定」，那这个决定本该是一次工具调用。靠解析自由文本来还原结构化意图，说明这个结构本来就该放进 schema。

## 二、function calling 的心智模型：模型出意图，动手的是你

这是全文最值钱的一段。**模型并不执行任何东西。** 它全程只做一件事：读对话，然后要么输出文本，要么输出一个结构化意图——「我想调用工具 X，参数是这些」。真正打开数据库、发 HTTP 请求、删文件的都是你的代码；执行完把结果作为一条消息喂回去，模型再决定下一步。模型是出主意的人，你的循环是跑腿的人。

官方把这层关系叫**契约**：你规定有哪些操作、入参出参长什么样，模型决定什么时候调、怎么调。模型从不自己运行任何东西——它发出一个结构化请求，你的代码（或官方的服务器）执行，结果流回对话。有传统 API 经验的工程师可以像对接任何强类型接口一样对接它：定义 schema、处理回调、返回结果；区别只在于，调用方是一个根据对话内容挑函数的语言模型。

这一层理解能破掉九成的神秘感，也顺带解释了三个常见困惑：为什么 Agent 会「幻觉」出不存在的工具（意图错了，执行前不校验就会崩）；为什么工具参数类型得在声明里写清楚（声明就是模型填参的表单）；为什么工具描述要写到极细（你传了 `tools` 参数后，API 会用工具定义、工具配置和你写的系统提示词拼出一段专门的系统提示词——描述写得含糊，模型拿到的就是一张含糊的表单）。

### 第零步：工具定义的字段全表

用户自定义工具写在请求顶层的 `tools` 参数里（来源：[Define tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools)，2026-11-24 复核）：

| 字段 | 必填 | 类型 | 说明 |
|---|---|---|---|
| `name` | 是 | string | 工具名，必须匹配 `^[a-zA-Z0-9_-]{1,128}$` |
| `description` | 是 | string | 纯文本详细描述：做什么、什么时候用（和什么时候不用）、每个参数什么意思、有哪些限制。官方给的量级是至少 3~4 句，工具复杂就写更多 |
| `input_schema` | 是 | JSON Schema 对象 | 定义入参；每个参数自己的 `description` 也要写 |
| `input_examples` | 否 | 示例输入对象数组 | 给模型看「合法输入长什么样」，适合嵌套对象、可选参数、格式敏感的工具。每个示例必须符合 `input_schema`，否则 API 通常返回 400（schema 带 `pattern` 时会跳过这项校验） |
| `strict` | 否 | bool | 设 `true` 后入参严格匹配 schema，杜绝缺参数和类型错（schema 需在官方支持的子集内） |
| `cache_control` / `defer_loading` / `allowed_callers` | 否 | — | 缓存断点、延迟加载、允许的调用方；用到时查官方 Tool reference |

`input_examples` 不是白给的：每个示例都占输入 token，几个平铺字段的示例约 100 token，带嵌套对象的约 200 token。

官方同时给了几条写工具定义的守则，每条都对应一种「模型调错」的病根（展开见 [09 工具设计](./09-工具设计.md)）：

| 守则 | 反例 | 正解 |
|---|---|---|
| 描述是影响工具表现的第一因素 | `Gets the stock price for a ticker.` | 写清取哪个市场的 ticker、返回什么、什么场景该用、不返回什么 |
| 把相关操作合并进更少的工具 | `create_pr`、`review_pr`、`merge_pr` 三个工具 | 一个工具加 `action` 参数，减少选择歧义 |
| 工具名带命名空间前缀 | `list_prs`、`send_message` | `github_list_prs`、`slack_send_message`，工具库变大后不混 |
| 返回值只给高信号信息 | 塞一堆不透明的内部引用 | 返回稳定的语义标识（slug、UUID），只放模型推理下一步要用的字段 |
| 要解释，不要推理 | 参数要求模型写出它的思考过程或分步推理 | 要一句简短解释或依据；要思维链可能触发 `reasoning_extraction` 拒绝 |

### 第一步：声明工具

请求顶层的 `tools` 参数里声明工具，`name` / `description` / `input_schema` 三字段平级，无外层包装，`input_schema` 直接写 JSON Schema：

```json
{
  "tools": [{
    "name": "get_weather",
    "description": "查询指定城市的实时天气",
    "input_schema": {
      "type": "object",
      "properties": {"city": {"type": "string"}},
      "required": ["city"]
    }
  }]
}
```

### 第二步：模型给出调用意图

模型决定调工具时，响应的 `stop_reason` 为 `"tool_use"`，`content` 数组里出现 `tool_use` 块——`id` / `name` / `input` 三字段，`input` 是符合 `input_schema` 的对象，已经解析好：

```json
{
  "stop_reason": "tool_use",
  "role": "assistant",
  "content": [
    {"type": "text", "text": "我先查一下上海的天气。"},
    {
      "type": "tool_use",
      "id": "toolu_01A09q90qw90lq917835lq9",
      "name": "get_weather",
      "input": {"city": "上海"}
    }
  ]
}
```

注意 `content` 里可以同时有文本块和 `tool_use` 块，所以别取 `content[0]`，要按 `type` 筛。`stop_reason` 一共有下面这些取值，循环不能只认 `tool_use` 一种：

| `stop_reason` | 含义 | 循环怎么处理 |
|---|---|---|
| `tool_use` | 模型要调工具，`content` 里有一个或多个 `tool_use` 块 | 执行工具、回传结果、继续循环 |
| `end_turn` | 模型给出了最终回答 | 退出循环，取文本块 |
| `max_tokens` | 输出碰到 `max_tokens` 上限，被截断 | 别当最终答案用；调大 `max_tokens` 再发 |
| `stop_sequence` | 命中了停止序列 | 按业务需要处理 |
| `refusal` | 模型拒绝生成 | 退出循环，单独处理 |
| `pause_turn` | 服务端工具的内部循环触到迭代上限，活没干完 | 把对话（含这条被暂停的响应）原样重发，让模型从断点接着做 |

循环的规范形状就是一句：**只要 `stop_reason` 还是 `"tool_use"`，就执行工具、继续对话**；换成别的停止原因，要么是给出了最终回答，要么是因为别的原因停了，你的应用得处理。

### 第三步：回填模型回复，再回传结果

这一步有两个动作，少一个都不行（来源：[Handle tool calls](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls)，2026-11-24 复核）。动作一：**在新请求里保留之前的消息，把模型这条回复的 `content` 原样加成一条 `assistant` 消息**。动作二：追加一条 `role: user` 的消息，里面给这轮**每一个** `tool_use` 块各放一个 `tool_result` 块，靠 `tool_use_id` 一一对应：

```json
[
  {"role": "assistant", "content": [
    {"type": "text", "text": "我先查一下上海的天气。"},
    {"type": "tool_use", "id": "toolu_01A09q90qw90lq917835lq9", "name": "get_weather", "input": {"city": "上海"}}
  ]},
  {"role": "user", "content": [
    {"type": "tool_result", "tool_use_id": "toolu_01A09q90qw90lq917835lq9", "content": "{\"city\":\"上海\",\"weather\":\"晴 26°C\"}"}
  ]}
]
```

`tool_result` 块的字段：

| 字段 | 必填 | 类型 | 说明 |
|---|---|---|---|
| `type` | 是 | `"tool_result"` | 块类型 |
| `tool_use_id` | 是 | string | 回应的是哪个 `tool_use` 块，填它的 `id` |
| `content` | 否 | 字符串，或内容块数组（`text` / `image` / `document` / `search_result`） | 工具的输出；没有输出时可以整个省略 |
| `is_error` | 否 | bool | 工具执行失败、或这次调用本身无效时设为 `true` |

四条格式硬要求，违反了就是 400：

1. `tool_result` 必须紧跟在对应的 `tool_use` 之后——assistant 的工具调用消息和 user 的结果消息之间，不能插任何消息。
2. 同一条 user 消息里，`tool_result` 块必须排在 `content` 数组**最前面**；文本只能放在所有 `tool_result` 之后。
3. 每个 `tool_use` 都要有对应的 `tool_result`，**工具失败了也要回**。
4. 下一轮请求带上和第一轮相同的 `tools` 数组。

和别家 API 的一个直观差别：Claude API 没有单独的 `tool` 或 `function` 角色，工具调用和结果直接嵌在 `user`、`assistant` 两种消息结构里——`user` 消息装用户内容和 `tool_result`，`assistant` 消息装模型生成的内容和 `tool_use`。

### `tool_choice`：管「让不让调、一轮调几个」

| 字段 | 类型 | 官方示例里的写法 | 什么时候用 |
|---|---|---|---|
| `type` | string | `"auto"` | 让模型自己判断要不要调工具 |
| `disable_parallel_tool_use` | bool | `True` | 每轮最多一次工具调用（官方示例注释原话：Ask for at most one tool call in each turn）。工具会改共享状态时开 |

两条提醒。第一，`tool_choice` 的其余取值（强制调用、指定工具、禁用工具）本轮资料缓存没有覆盖到 Define tools 页的「Controlling Claude's output」一节，未经复核，以官方为准。第二，请求之间来回变 `tool_choice` 会让提示缓存失效——保持它稳定，或者把 `cache_control` 断点放在变动点之前（来源：[Troubleshooting tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/troubleshooting-tool-use)，2026-11-24 复核）。

### OpenAI 侧：概念同构，形状不同

OpenAI 这边的概念完全同构，但消息形状有几处刻意的不同（来源：[Function calling 指南](https://developers.openai.com/api/docs/guides/function-calling)，2026-11-24 复核）。对接前对一眼这张表，能省掉大量「为什么解析报错」的时间：

| 维度 | Anthropic（Messages API） | OpenAI（Responses API） |
|---|---|---|
| 工具声明 | 请求顶层 `tools`；`name` / `description` / `input_schema` 平级，可选 `input_examples`、`strict` 等 | `tools` 条目扁平：`type`（恒为 `function`）、`name`、`description`、`parameters`、`strict` 五字段平级，直接放在数组里 |
| 参数格式 | `input_schema` 直接写 JSON Schema | `parameters` 写 JSON Schema；官方示例带 `additionalProperties: false` 并开 `strict: true` |
| 调用意图 | `content` 数组里的 `tool_use` 块，同时 `stop_reason` 为 `"tool_use"` | `output` 数组里 `type` 为 `function_call` 的条目，取 `name` / `arguments` / `call_id` |
| 入参形态 | `input` 已是结构化对象 | `arguments` 是 JSON 编码的**字符串**，用 `json.loads()` / `JSON.parse()` 自己解析 |
| 结果回传 | 先把模型这条回复原样回填成 `assistant` 消息，再发一条含 `tool_result` 块的 `user` 消息，按 `tool_use_id` 关联 | 把 `response.output` 追加进 `input`，再追加 `function_call_output` 输入项，按 `call_id` 关联；`output` 可以是结构化 JSON 或纯文本 |
| 模型的「想法」 | 续对话时整条 `assistant` 消息不能改 | 推理模型返回的 reasoning items 必须随工具输出一起回传 |
| 接口形态 | Messages API | GPT-6 Astra 与 GPT-6.1 Sol 的工具调用必须走 Responses API；官方的 Chat Completions 示例用的是关掉推理的 GPT-5.6 Terra |

两家的差异一句话说透：方向正好相反——Anthropic 把入参解析成对象、结果挂在 user 消息里；OpenAI 把入参留成字符串、结果单独成项。换一家对接时，第一件事就是照这张表改你的序列化层，业务循环一行都不用动。

OpenAI 侧同一次往返的现行写法（对照官方 Python 示例，`get_weather` 复用下文的桩函数）：

```python
# openai_minimal.py —— OpenAI 侧的一次工具往返
from openai import OpenAI
import json

client = OpenAI()
tools = [{
    "type": "function",                          # 恒为 function，没有外层包装
    "name": "get_weather",
    "description": "查询指定城市的实时天气",
    "parameters": {
        "type": "object",
        "properties": {"city": {"type": "string"}},
        "required": ["city"],
        "additionalProperties": False,
    },
    "strict": True,
}]

input_list = [{"role": "user", "content": "上海今天适合穿什么？先查天气再给建议"}]
response = client.responses.create(model="gpt-6.2-astra", tools=tools, input=input_list)
input_list += response.output                                 # 先把模型这轮的输出原样留在历史里

for item in response.output:
    if item.type == "function_call" and item.name == "get_weather":
        args = json.loads(item.arguments)                     # arguments 是 JSON 字符串，自己解析
        input_list.append({
            "type": "function_call_output",
            "call_id": item.call_id,                          # 靠 call_id 关联，不靠位置
            "output": get_weather(**args),
        })

response = client.responses.create(model="gpt-6.2-astra", tools=tools, input=input_list)
print(response.output_text)
```

两点补充。其一，函数声明在每次请求的 `tools` 参数里；它们会被注入系统消息，计入上下文上限，并按输入 token 计费——函数一多，官方的建议是把初始可用的函数控制在 20 个以内（软建议），或者用 `tool_search` 把不常用的函数延迟加载（`gpt-5.4` 及之后的模型才支持）。其二，官方另有 Go / Java / Ruby / C# 示例走的是 `previous_response_id`：只把新的 `function_call_output` 作为 `input` 发过去，由服务端接上一轮，不用自己重发整段历史。

**怎么验证**：接入后先别急着跑任务，裸发一条消息打印完整响应——看 `stop_reason` 是不是 `"tool_use"`、`content`（或 `output`）里的块类型和字段对不对得上表；再故意把 `input`（或 `arguments`）当对象和字符串各解析一次，亲眼看清你对接的那家是哪种形态。

## 三、最小循环：五十行看懂本质

先看约十行的伪代码骨架，逐行注释。这一版和旧版相比多了第 ⑤ 步——先回填模型的回复——正是上一节说的「两个动作」：

```text
def agent_loop(用户目标):
    消息 = [用户目标]                        # ① 目标入列
    while True:                              # ② 循环开始——Agent 与聊天机器人的分界线
        响应 = 模型推理(消息, 工具清单)       # ③ 模型只做一件事：答话，或给出调用意图
        if 响应.stop_reason != "tool_use":    # ④ 不是工具调用：交卷，或按其它停止原因处理
            return 响应里的文本
        消息.append(模型这条回复, 原样)         # ⑤ 先回填 assistant 消息，一个字都别改
        结果 = [你的代码执行(调用) for 调用 in 响应里的 tool_use 块]   # ⑥ 真正动手的永远是你的代码
        消息.append(user 消息(全部 tool_result))                        # ⑦ 结果喂回去，放进同一条消息
        if 步数超过硬顶:                      # ⑧ 护栏：一切循环都必须有强制出口
            return 强制收工(进展摘要)
```

把这副骨架填成可运行的 Python。调用形状对照 Anthropic 官方 Python 示例逐行核过（2026-11-24 复核），不再留「待接入点」：

```python
# minimal_agent.py —— 最小可用 Agent（约 50 行，含注释）
import json
import anthropic

MAX_STEPS = 10                                  # 护栏一：最大步数硬顶
ALLOWED = {"get_weather"}                       # 护栏二：工具白名单
MODEL = "claude-opus-5-5"                       # 官方示例用的模型名，以官方模型页为准
client = anthropic.Anthropic()                  # 官方示例原样：构造时不传 key

TOOLS = [{
    "name": "get_weather",                      # 工具名要匹配 ^[a-zA-Z0-9_-]{1,128}$
    "description": "查询指定城市的实时天气",     # 演示用短描述；真实工具写到 3~4 句，见 09 篇
    "input_schema": {
        "type": "object",
        "properties": {"city": {"type": "string"}},
        "required": ["city"],
    },
}]

def get_weather(city):                          # 真正动手的永远是你的代码
    return json.dumps({"city": city, "weather": "晴 26°C"}, ensure_ascii=False)   # 演示用桩函数

REGISTRY = {"get_weather": get_weather}         # 工具注册表：名字 -> 实现

def run_tool(block):
    if block.name not in ALLOWED or block.name not in REGISTRY:     # 白名单 + 注册表双查
        return {"content": f"工具 {block.name} 未授权，已拒绝", "is_error": True}
    try:
        return {"content": REGISTRY[block.name](**block.input)}    # input 已是对象，无需解析
    except Exception as e:                                        # 失败也要回传，不许打断循环
        return {"content": f"{type(e).__name__}: {e}。请修正后重试", "is_error": True}

def run(goal):
    messages = [{"role": "user", "content": goal}]                # 目标入列
    for step in range(1, MAX_STEPS + 1):                          # 硬顶兜住失控
        resp = client.messages.create(model=MODEL, max_tokens=1024, tools=TOOLS, messages=messages)
        print(f"第 {step} 圈：stop_reason = {resp.stop_reason}")   # 验证用：看循环转了几圈
        if resp.stop_reason != "tool_use":                        # 不是工具调用就退出循环
            text = "".join(b.text for b in resp.content if b.type == "text")
            return text if resp.stop_reason == "end_turn" else f"异常停止（{resp.stop_reason}）：{text}"
        messages.append({"role": "assistant", "content": resp.content})     # 先原样回填模型这条回复
        calls = [b for b in resp.content if b.type == "tool_use"]           # 单轮可能带多个调用意图
        messages.append({"role": "user", "content": [                       # 所有结果放进同一条 user 消息
            {"type": "tool_result", "tool_use_id": b.id, **run_tool(b)} for b in calls
        ]})
    return "已达最大步数，停止并汇报当前进展"                   # 护栏兜底，不许静默

if __name__ == "__main__":
    print(run("上海今天适合穿什么？先查天气再给建议"))
# 预期效果：第 1 圈模型发起 get_weather(city="上海")，本地执行并把结果回传；
# 第 2 圈模型基于天气给出穿衣建议，stop_reason 为 end_turn，循环自然结束。
# 把 MAX_STEPS 改成 1，看到的是护栏截断。
```

三处写法是照官方硬要求来的，旧版都漏了：

- **先回填 assistant 消息。** `resp.content` 原样塞回去，再追加结果。少了这一步，`tool_result` 就找不到对应的调用，违反「结果必须紧跟在调用之后」这条硬要求。
- **所有结果放进同一条 user 消息。** 模型一轮发三个调用，你回三条 user 消息，模型之后就倾向于串行调用——并行是 02 篇的事，但格式在这里就定下了。
- **失败也回传。** `run_tool` 用 `try/except` 兜住，带 `is_error: True` 回去；工具崩了循环不能跟着崩。拒绝和白名单拦截也走同一条通道。

官方示例还传了 `tool_choice={"type": "auto", "disable_parallel_tool_use": True}` 来限制每轮只调一次；这份 demo 不传它，为的是把「一轮多个调用」的回传格式一次讲清。

这五十行里没有一行是「AI 智能」，智能全在模型那边；你写的全部东西，本质是「给模型递话 + 替模型动手 + 记账」。

自己写循环，还是交给 SDK，按这个选：

| 场景 | 用 | 别用 | 理由 |
|---|---|---|---|
| 要自定义工具执行的控制权：权限分级、并发、特殊的结果格式 | 自己写循环 | tool runner | 官方划的线就是「是否需要自定义执行控制」 |
| 只是让模型能调几个函数，尽快跑起来 | SDK 的 tool runner | 手写循环 | tool runner 代你跑工具、回传结果，并处理重试 |
| 查天气这种没有分支的单步任务 | 直接调函数 | Agent 循环 | 没有决策点，套循环只是多花钱多等一轮 |
| 网页搜索、跑代码、抓网页 | 服务端工具 | 自己实现 | 官方基础设施执行，你只读结果 |
| bash、文件编辑、桌面和浏览器控制 | Anthropic schema 工具 | 自己声明等价工具 | 这套 schema 是训练进去的，模型调起来更可靠 |

**怎么验证**：在循环里加一行打印（第几圈、模型想调什么工具），跑一个两三步的小任务，亲眼看循环转了几圈、每圈消息列表怎么变长。这一个打印，胜过十篇讲 Agent 原理的文章。打印里顺手带上 `stop_reason`：多数「循环不按预期退出」的问题，都是没处理 `tool_use` 以外的停止原因。

## 四、两个一开始就得装上的护栏

上面的骨架能演示，但离能用的程序还差两样东西。它们不增加任何「智能」，却是玩具和程序的分子界——而且必须在第一行业务代码之前就装上，因为它们防的都是你自己想不到的时刻。

![图：最小可用 Agent 的环形循环与两道护栏](../assets/minimal-agent-loop.png)
*图：循环绕模型推理转圈——答话即交卷出口，工具结果喂回再转一圈；最大步数与工具白名单两道护栏在环外兜底。*

**护栏一：最大步数硬顶（防失控）。** 失控最常见的形态不是原地空转，而是「换着花样失败」：模型每一步都换一个新的错误参数，永远差一点，token 在无声燃烧，账单替你感知。官方文档里也有一句对应的提醒：工具失败用 `is_error` 回传后，模型可能换一个新的 `tool_use` 块把同一个工具再调一次——所以你的循环必须限制允许重试的次数。五行实现思路：

```python
MAX_STEPS = 10                              # 按任务复杂度定，宁可先小后调大
for step in range(MAX_STEPS):               # 用 for 而非 while True：出口写进语法里
    ...                                     # 正常循环体
# 循环自然走完即触顶：返回「已完成部分 + 卡在哪」的进展摘要
return 摘要(当前进展)                        # 兜底必须带摘要，静默失败最伤信任
```

验证方法：把 `MAX_STEPS` 改成 2 跑一个需要五步的任务，确认循环在顶上停住、返回的是进展摘要而不是空串。

**护栏二：工具白名单（防越权）。** 模型只认识你在 `tools` 里声明的清单，但「声明了」不等于「随时都该调」。工具接入面一宽（读文件、跑命令、发请求），漏一个危险工具进注册表，模型某天「聪明地」用上了，就是事故。五行实现思路：

```python
ALLOWED = {"get_weather", "search_docs"}    # 声明式白名单：进代码评审、可 diff
if name not in ALLOWED:
    result = {"content": f"工具 {name} 未授权，已拒绝", "is_error": True}   # 拒绝也回传给模型，它会自行改道
else:
    result = {"content": REGISTRY[name](**args)}                           # 只有白名单内的名字能触达实现
```

两个细节决定这条护栏好不好用：白名单要**声明式**（一个集合常量，谁加了什么一眼可见），拒绝要**作为结果回传**而不是抛异常——抛异常会打断循环，回传则让模型知道此路不通、换一条走。验证方法：在 `TOOLS` 里故意声明一个没实现也没授权的工具名，观察模型调它时收到的是礼貌拒绝并改道，而不是程序崩溃。

## 五、踩坑：官方故障表里最常撞的几条

下面各条对应官方 Troubleshooting、Handle tool calls、Define tools 三页里的原文（2026-11-24 复核）。先记症状，再对原因：

| 症状 | 原因 | 解法 |
|---|---|---|
| 请求报 400：`tool_use ids were found without tool_result blocks immediately after` | 有的 `tool_use` 没有对应的 `tool_result`；或 `tool_result` 不在 user 消息 `content` 的最前面；或两条消息之间插了别的内容 | 每个工具调用都回一条结果；`tool_result` 块排在所有文本之前；紧跟着 assistant 消息发 |
| 明明互不依赖，模型却总是一个一个串行调 | 每个工具结果单独发了一条 user 消息 | 所有 `tool_result` 块放进**同一条** user 消息 |
| 工具一抛异常，整个循环就崩 | 没有把失败当成结果回传 | `try/except` 兜住，带 `is_error: true` 回传 |
| 模型拿着一句 `failed` 反复瞎试 | 错误信息没有任何可操作内容 | 写有指导性的错误：出了什么错、下一步该试什么，例如 `Rate limit exceeded. Retry after 60 seconds.` |
| 模型编造 schema 里没有的参数，或填了枚举外的值 | 没开 strict 模式；枚举太大 | schema 在支持子集内就开 `strict: true`；缩小枚举，或加 `input_examples` 展示合法选项 |
| 模型从不调用你的工具 | 工具重名，或 schema 过于泛化 | 查工具列表里的重名；加 `input_examples` 把预期用法写具体 |
| 想调工具 A，却调成了工具 B | 两份描述有歧义 | 按「什么时候用」区分工具，而不只是按「做什么」 |
| 模型拒绝执行工具结果里的指令，或反复请你确认来自工具结果的指令 | 你把自己的指令写进了 `tool_result` 的内容；模型被训练成把工具结果里的指令当作不可信的第三方内容 | 指令挪到 `tool_result` 之后的 user 轮次（支持的模型也可以用会话中途的 system 消息）；工具结果里只放数据 |
| 400：`thinking` or `redacted_thinking` blocks in the latest assistant message cannot be modified | 续对话前改动了 assistant 的 thinking 块 | 整条 assistant 消息原样回传，再追加 `tool_result` |
| 对 tool input 做字符串比较，换模型版本后失效 | 不同模型版本的 Unicode 与正斜杠转义不一样 | 用 `json.loads()` / `JSON.parse()` 解析后再比；别对序列化后的原文做匹配 |
| `disable_parallel_tool_use` 像没生效 | 设晚了 | 设在「返回 `tool_use` 的那次请求」上；之后的请求对之前的调用没有影响 |
| 加了 `input_examples` 后请求 400 | 示例不符合 `input_schema` | 自己先按 schema 校验每个示例 |

另外有一条不是故障、但必须知道的警告：工具结果经常带着你控制不了的内容——网页、收到的邮件、用户上传、第三方 API。把这些当作不可信数据：能影响它的人可能在里面埋指令，试图把模型带偏（间接提示词注入）。不可信内容留在 `tool_result` 块里，别搬进 `system` 提示词或普通的用户 `text` 块。

## 六、与成熟产品对账：差的是哪几层

把上面五十行跑通之后，再打开 Claude Code 这类成品，你会看到一份一目了然的差距清单。不是打击你——恰恰相反，知道差在哪，才知道产品复杂度花在了哪里，也才知道自己的轮子要往哪个方向补：

| 成品里多出的层 | 干什么 | 五十行骨架缺了它的疼 | 本仓深挖篇目 |
|---|---|---|---|
| 权限评估层 | 每次工具执行前分级：直接放行 / 问人 / 拒绝 | 任何工具都直接执行，`rm -rf` 和查天气同权 | [14-设置与权限](../claude-code/14-设置与权限.md)、[15-沙箱](../claude-code/15-沙箱.md) |
| 上下文压缩策略 | 长任务自动摘要、裁剪历史，窗口不爆 | 消息列表只增不减，几十轮后不是超限就是贵到离谱 | [04-上下文预算管理](../prompt工程/04-上下文预算管理.md)、[10-上下文工程](./10-上下文工程.md) |
| 子代理编排 | 大任务拆给上下文隔离的子代理并行干再汇总 | 单循环单线程串行，任务一大又慢又糊 | [08-Subagent](../claude-code/08-Subagent.md) |
| 断点恢复 | 会话可保存、可续跑，中断不重来 | 进程一死，所有中间成果蒸发 | [10-非交互CI](../claude-code/10-非交互CI.md)（`--continue` / `--resume`） |
| 安全审计 | 全程留痕、可回放，敏感操作有闸门 | 出了问题既不知道它干过什么，也无法追责 | [07-Hooks](../claude-code/07-Hooks.md)（事件门禁） |
| 流式输出 | 边生成边推送，用户早早看到第一个字 | 全部生成完才一次性返回，长回答像卡死 | [08-结构化输出与流式](./08-结构化输出与流式.md) |
| 成本与延迟核算 | 每轮算清 token 与耗时，按预算截断 | 不知道钱花在哪一步，也无从降起 | [12-成本与延迟工程](./12-成本与延迟工程.md) |

这份清单值得反复回看：把这些能力一层层补全的完整过程，正是新书《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》（清华大学出版社签约，编写中）的主线——对一个存量项目用 AI 全链路重构的真实记录。而工具本身的功夫在本仓：这份清单正好是 [claude-code 目录](../claude-code/README.md) 各篇的索引图，按「装好 → 懂组件 → 配权限 → 上工作流」铺开，读完骨架再进去，每篇你都能对上「这是在补我哪一层」。

这份清单还是一份「别急着自己造」的提示：表里的每一层，本目录都有一篇专章把机制讲透——循环之上的并行、重试与预算在 [02](./02-ReAct循环与工具编排.md)，工具本身怎么写在 [09](./09-工具设计.md)，成本怎么算在 [12](./12-成本与延迟工程.md)。连「在成品循环上直接挂扩展、跑动态工作流」这条路也有现成的，见 [23-Mods与动态工作流](../claude-code/23-Mods与动态工作流.md)。

## 参考来源

- Anthropic · Tool use with Claude（概览）：https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview （2026-11-23；旧域 docs.anthropic.com 对应路径 301 至新域，2026-08-27 核实）
- Anthropic · Define tools：https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools （2026-11-23）
- Anthropic · How tool use works：https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works （2026-11-24）
- Anthropic · Handle tool calls：https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls （2026-11-24）
- Anthropic · Troubleshooting tool use：https://platform.claude.com/docs/en/agents-and-tools/tool-use/troubleshooting-tool-use （2026-11-24）
- OpenAI · Function calling：https://developers.openai.com/api/docs/guides/function-calling （2026-11-23；旧域 platform.openai.com 对应路径 301 至此，2026-08-27 核实）
- Qdrant · Quickstart：https://qdrant.tech/documentation/quickstart/ （2026-08-27 核实，本轮资料未含新快照）

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
