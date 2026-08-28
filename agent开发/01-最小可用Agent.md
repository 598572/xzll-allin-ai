# 01 最小可用 Agent

> 对照本篇各官方来源核实于 2026-08-27；工具更新较快，遇不一致以官方为准。

> 用 Claude Code 是「开车」，本目录是「学造车」。这篇是造车第一课：不绑任何框架，把 Agent 的最小结构亲手写一遍。下一站是 [02 ReAct 循环与工具编排](./02-ReAct循环与工具编排.md)；只想开车不想造车的，直接去 [claude-code 目录](../claude-code/)。

## 这一篇解决什么问题

Agent 这个词被讲得太玄：有人把它讲成一种「新物种」，有人把它讲成一堆框架名词。剥掉所有包装，它的内核是一个不多几行的循环结构——模型、循环、工具，三件东西拼起来，就是一个能自主干多步任务的程序。

为什么要亲手写一遍？因为它便宜到离谱（约五十行，含注释），而回报大得离谱：写过一次之后，你看任何一个 Agent 产品——它为什么在「念叨」、为什么突然要调工具、为什么卡住重试、为什么会失控烧 token——心智瞬间透明。之前你是在看魔术，之后你看到的是手法。本文路线：先拆公式，再拆 function calling 的消息结构，然后上代码，装上两道护栏，最后拿成品对账看你还差哪几层。

## 一、公式：模型 + 循环 + 工具

**Agent = 模型 + 循环 + 工具。** 三者缺一不可，而且每缺一件，退化成的样子都很具体：

| 拿掉哪一件 | 剩下的是什么 | 真实世界对应 |
|---|---|---|
| 拿掉工具 | 模型只能靠参数里的知识干说 | 聊天机器人、套壳问答 |
| 拿掉循环 | 模型调一次工具就戛然而止，没人把结果喂回去 | 一次性 function calling 脚本，干不了多步任务 |
| 拿掉模型 | 一段写死的普通代码 | 你三个月前写的自动化脚本 |
| 三件齐 | 目标进、结果出，中间走几步由模型自己决定 | Claude Code、各类 coding agent |

最容易低估的是**循环**。很多人第一次接 function calling，跑通「问天气 → 调 API → 返回结果」就结束了，然后困惑：这跟直接写个函数有什么区别？区别就在循环——工具结果喂回模型、模型再决定下一步，这个「再决定」才是 Agent 能干多步任务的原因。循环是骨架，模型是决策者，工具是手脚。

**工具的表面也比想象中宽。** 它可以是一个本地函数（查天气）、一次 HTTP 调用（查库存），也可以是一次向量库检索——「查知识库」本质就是一个工具。以向量数据库 Qdrant 为例，官方 quickstart 的检索内核就几行（来源：[Qdrant Quickstart](https://qdrant.tech/documentation/quickstart/)，2026-08-27 核实）：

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

## 二、function calling 的心智模型：模型出意图，动手的是你

这是全文最值钱的一段。**模型并不执行任何东西。** 它全程只做一件事：读对话，然后要么输出文本，要么输出一个结构化意图——「我想调用工具 X，参数是这些」。真正打开数据库、发 HTTP 请求、删文件的都是你的代码；执行完把结果作为一条消息喂回去，模型再决定下一步。模型是出主意的人，你的循环是跑腿的人。

这一层理解能破掉九成的神秘感，也顺带解释了两个常见困惑：为什么 Agent 会「幻觉」出不存在的工具（意图错了，执行前不校验就会崩）；为什么工具参数类型得在声明里写清楚（声明就是模型填参的表单）。

整个往返只有三步，以 Anthropic Messages API 的形状为例（来源：[Tool use 概览](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview)，2026-08-27 核实）：

第一步，请求顶层的 `tools` 参数里声明工具，`name` / `description` / `input_schema` 三字段平级，无外层包装，`input_schema` 直接写 JSON Schema：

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

第二步，模型决定调工具时，响应的 `stop_reason` 为 `"tool_use"`，`content` 数组里出现 `tool_use` 块——`id` / `name` / `input` 三字段，`input` 已经是解析好的对象：

```json
{
  "stop_reason": "tool_use",
  "content": [{
    "type": "tool_use",
    "id": "toolu_01A09q90qw90lq917835lq9",
    "name": "get_weather",
    "input": {"city": "上海"}
  }]
}
```

第三步，你执行完后，把结果追加到**下一条 `role: user` 消息**的 `content` 数组里，`tool_result` 块靠 `tool_use_id` 与上面的调用一一对应：

```json
{
  "role": "user",
  "content": [{
    "type": "tool_result",
    "tool_use_id": "toolu_01A09q90qw90lq917835lq9",
    "content": "{\"city\":\"上海\",\"weather\":\"晴 26°C\"}"
  }]
}
```

OpenAI 这边的概念完全同构，但消息形状有几处刻意的不同（来源：[Function calling 指南](https://developers.openai.com/api/docs/guides/function-calling)，2026-08-27 核实，其函数调用页描述的是 Responses API 形态）。对接前对一眼这张表，能省掉大量「为什么解析报错」的时间：

| 维度 | Anthropic（Messages API） | OpenAI（Responses API） |
|---|---|---|
| 工具声明 | 请求顶层 `tools`，`name` / `description` / `input_schema` 平级，无外层包装 | `tools` 条目扁平：`type="function"`、`name`、`description`、`parameters`、`strict` 五字段平级；官方明确没有 `function` 嵌套包装（那是 Chat Completions 的格式） |
| 参数格式 | `input_schema` 直接写 JSON Schema | `parameters` 写 JSON Schema（json-schema.org） |
| 调用意图 | `content` 数组里的 `tool_use` 块，同时 `stop_reason="tool_use"` | `output` 数组里的 `function_call` 条目（`id` / `call_id` / `type` / `name` / `arguments`） |
| 入参形态 | `input` 已是结构化对象 | `arguments` 是 JSON 编码的**字符串**，需自行解析（官方示例用 `JSON.parse`） |
| 结果回传 | 下一条 `role:user` 消息 `content` 里的 `tool_result` 块，按 `tool_use_id` 关联 | 下一轮请求 `input` 里追加独立输入项 `function_call_output`，按 `call_id` 关联，`output` 通常是字符串 |
| 细节提醒 | `tool_choice` 默认 `auto`，可加 `disable_parallel_tool_use: true` 限制单轮只调一个工具 | 针对推理模型：回传工具输出时要一并回传响应中的 reasoning items |

两家的差异一句话说透：方向正好相反——Anthropic 把入参解析成对象、结果挂在 user 消息里；OpenAI 把入参留成字符串、结果单独成项。换一家对接时，第一件事就是照这张表改你的序列化层，业务循环一行都不用动。

**怎么验证**：接入后先别急着跑任务，裸发一条消息打印完整响应——看 `stop_reason` 是不是 `"tool_use"`、`content`（或 `output`）里的块类型和字段对不对得上表；再故意把 `input`（或 `arguments`）当对象和字符串各解析一次，亲眼看清你对接的那家是哪种形态。

## 三、最小循环：五十行看懂本质

先看约十行的伪代码骨架，逐行注释：

```text
def agent_loop(用户目标):
    消息 = [用户目标]                        # ① 目标入列
    while True:                              # ② 循环开始——Agent 与聊天机器人的分界线
        响应 = 模型推理(消息, 工具清单)       # ③ 模型只做一件事：答话，或给出调用意图
        if 响应不是工具调用:                  # ④ 模型认为任务完成了
            return 响应文本                   #     → 交卷退出
        结果 = 你的代码执行(响应指名的工具)    # ⑤ 真正动手的永远是你的代码
        消息.append(工具结果消息(结果))        # ⑥ 结果喂回去，模型据此决定下一步
        if 步数超过硬顶:                      # ⑦ 护栏：一切循环都必须有强制出口
            return 强制收工(进展摘要)
```

把这副骨架填成可运行的 Python（消息结构按上面 Anthropic 的形状写；模型调用处留了唯一一个待接入点，请求与鉴权以官方文档为准）：

```python
# minimal_agent.py —— 最小可用 Agent（约 50 行，含注释，标准库风格）
# 消息结构采用 Anthropic Messages API 的 tool use 形状
# 来源：https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview（2026-08-27 核实）
import json

MAX_STEPS = 10                                  # 护栏一：最大步数硬顶
ALLOWED = {"get_weather"}                       # 护栏二：工具白名单

# —— 工具声明：name / description / input_schema 三字段平级（官方形状）——
TOOLS = [{
    "name": "get_weather",
    "description": "查询指定城市的实时天气",
    "input_schema": {
        "type": "object",
        "properties": {"city": {"type": "string"}},
        "required": ["city"],
    },
}]

def get_weather(city):                          # 真正动手的永远是你的代码
    return json.dumps({"city": city, "weather": "晴 26°C"})   # 演示用桩函数

REGISTRY = {"get_weather": get_weather}         # 工具注册表：名字 -> 实现

def call_model(messages):
    # 待接入点：把 messages 与 TOOLS 发给你的模型 API，返回响应 JSON。
    # 端点 / 鉴权以官方文档为准；循环只依赖调工具时 stop_reason == "tool_use"、content 里有 tool_use 块（id/name/input）。
    raise NotImplementedError("接入你的模型 API 后即可运行")

def run(goal):
    messages = [{"role": "user", "content": goal}]            # 目标入列
    for _ in range(MAX_STEPS):                                # 硬顶兜住失控
        resp = call_model(messages)                           # 模型推理
        if resp.get("stop_reason") != "tool_use":             # 模型宣告完成
            # 真实响应需取 content 内文本块的 text 字段，demo 简化为直接返回 content
            return resp["content"]                            # 最终回答，交卷
        for block in resp["content"]:                         # 单轮可能带多个调用意图
            if block.get("type") != "tool_use":
                continue
            name, args = block["name"], block["input"]        # input 已是对象，无需解析
            if name not in ALLOWED or name not in REGISTRY:   # 白名单 + 注册表双查
                result = "工具未授权，已拒绝"                  # 拒绝也作为结果回传
            else:
                result = REGISTRY[name](**args)               # 执行
            messages.append({"role": "user", "content": [{    # 结果挂在 user 消息里
                "type": "tool_result",
                "tool_use_id": block["id"],                   # 靠 id 关联
                "content": str(result),
            }]})
    return "已达最大步数，停止并汇报当前进展"                   # 护栏兜底，不许静默

if __name__ == "__main__":
    print(run("上海今天适合穿什么？先查天气再给建议"))
# 预期效果：接上真实模型调用后运行——第 1 圈模型发起 get_weather(city="上海")，本地执行并把结果回传；第 2 圈模型基于天气给出穿衣建议后循环自然结束。把 MAX_STEPS 改成 1，看到的是护栏截断。
```

这五十行里没有一行是「AI 智能」，智能全在模型那边；你写的全部东西，本质是「给模型递话 + 替模型动手 + 记账」。

**怎么验证**：在循环里加一行打印（第几圈、模型想调什么工具），跑一个两三步的小任务，亲眼看循环转了几圈、每圈消息列表怎么变长。这一个打印，胜过十篇讲 Agent 原理的文章。

## 四、两个一开始就得装上的护栏

上面的骨架能演示，但离能用的程序还差两样东西。它们不增加任何「智能」，却是玩具和程序的分子界——而且必须在第一行业务代码之前就装上，因为它们防的都是你自己想不到的时刻。

![图：最小可用 Agent 的环形循环与两道护栏](../assets/minimal-agent-loop.png)
*图：循环绕模型推理转圈——答话即交卷出口，工具结果喂回再转一圈；最大步数与工具白名单两道护栏在环外兜底。*

**护栏一：最大步数硬顶（防失控）。** 失控最常见的形态不是原地空转，而是「换着花样失败」：模型每一步都换一个新的错误参数，永远差一点，token 在无声燃烧，账单替你感知。五行实现思路：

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
    result = f"工具 {name} 未授权，已拒绝"   # 拒绝也回传给模型，它会自行改道
else:
    result = REGISTRY[name](**args)         # 只有白名单内的名字能触达实现
```

两个细节决定这条护栏好不好用：白名单要**声明式**（一个集合常量，谁加了什么一眼可见），拒绝要**作为结果回传**而不是抛异常——抛异常会打断循环，回传则让模型知道此路不通、换一条走。验证方法：在 `TOOLS` 里故意声明一个没实现也没授权的工具名，观察模型调它时收到的是礼貌拒绝并改道，而不是程序崩溃。

## 五、与成熟产品对账：差的是哪几层

把上面五十行跑通之后，再打开 Claude Code 这类成品，你会看到一份一目了然的差距清单。不是打击你——恰恰相反，知道差在哪，才知道产品复杂度花在了哪里，也才知道自己的轮子要往哪个方向补：

| 成品里多出的层 | 干什么 | 五十行骨架缺了它的疼 | 本仓深挖篇目 |
|---|---|---|---|
| 权限评估层 | 每次工具执行前分级：直接放行 / 问人 / 拒绝 | 任何工具都直接执行，`rm -rf` 和查天气同权 | [14-设置与权限](../claude-code/14-设置与权限.md)、[15-沙箱](../claude-code/15-沙箱.md) |
| 上下文压缩策略 | 长任务自动摘要、裁剪历史，窗口不爆 | 消息列表只增不减，几十轮后不是超限就是贵到离谱 | [04-上下文预算管理](../prompt工程/04-上下文预算管理.md) |
| 子代理编排 | 大任务拆给上下文隔离的子代理并行干再汇总 | 单循环单线程串行，任务一大又慢又糊 | [08-Subagent](../claude-code/08-Subagent.md) |
| 断点恢复 | 会话可保存、可续跑，中断不重来 | 进程一死，所有中间成果蒸发 | [10-非交互CI](../claude-code/10-非交互CI.md)（`--continue` / `--resume`） |
| 安全审计 | 全程留痕、可回放，敏感操作有闸门 | 出了问题既不知道它干过什么，也无法追责 | [07-Hooks](../claude-code/07-Hooks.md)（事件门禁） |

这份清单值得反复回看：把这些能力一层层补全的完整过程，正是新书《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》（清华大学出版社签约，编写中）的主线——对一个存量项目用 AI 全链路重构的真实记录。而工具本身的功夫在本仓：这份清单正好是 [claude-code 目录](../claude-code/) 各篇的索引图，十八篇按「装好 → 懂组件 → 配权限 → 上工作流」铺开，读完骨架再进去，每篇你都能对上「这是在补我哪一层」。

## 官方源

- Anthropic · Tool use with Claude（概览）：https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview （本篇消息形状即出于此；旧域 docs.anthropic.com 的对应路径已 301 重定向至新域，旧实现页路径在新域下已 404）
- OpenAI · Function calling 指南（Responses API）：https://developers.openai.com/api/docs/guides/function-calling （旧域 platform.openai.com 的对应路径已 301 至此）
- Qdrant · Quickstart：https://qdrant.tech/documentation/quickstart/ （检索示例与 Docker 前置出于此）

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
