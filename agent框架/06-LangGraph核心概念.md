# 06 LangGraph 核心概念

> 对照本篇各官方来源核实于 2026-08-28；「Send：动态并行分发」一节增补核实于 2026-11-17；框架迭代较快，遇不一致以官方为准。

## 这一篇解决什么问题

LangChain 回答“怎么调模型”，LangGraph 回答“怎么把一整个 Agent 流程编排起来”。官方对图的定位一句话说尽：State 是共享数据结构，节点是“编码 Agent 逻辑的函数”，节点干活、边决定下一步——“nodes do the work, edges tell what to do next”。

它的学习曲线几乎全压在五个概念上：**状态、节点、边、条件边、检查点**，外加一个把图真正跑起来的执行环节（compile 与步数上限）。本篇逐个过，每个概念都按“为什么、怎么做、怎么验证”三段走。2026-11-17 增补第六个高频概念 **Send（动态并行分发）**，紧排在条件边之后——它是条件边的「动态版」，map-reduce 场景的官方答案。

读法只有一个建议：对照着读。读过 [agent开发/03 记忆与状态管理](../agent开发/03-记忆与状态管理.md)，你手上有个手造版“工作记忆”；读过 [02 ReAct 循环与工具编排](../agent开发/02-ReAct循环与工具编排.md)，你手上有那行“有 tool_calls 走工具否则结束”的 if。每个概念一节，节末都有一句“手造对应物”，把这些熟脸一个个钉到框架概念上——框架没有新魔法，只是把你手写过的心智模型产品化了。

读完的自测标准一并给出：不查文档写出“一个带循环和条件分支的多节点图”，并能说清每个字段的合并规则。文末的三节点 demo 就是这份自测卷。

## State：唯一真相源，两种合并

**为什么**：多个节点协作，总得有块公共黑板。流程状态要是散在各函数的局部变量里，图就“声明式”不起来了——条件边的路由要看状态，检查点要存状态，stream 要吐状态，全都指着这一个结构。所以官方把 State 定义为“图的 schema 加 reducer 函数”：schema 声明有哪些字段，reducer 声明新值来了怎么并。

**怎么做**：schema 用 TypedDict 或 Pydantic model 都可以——TypedDict 是纯类型注解，轻；Pydantic 是真模型，字段校验这些常规能力照常在，按团队习惯选就行，本篇统一用 TypedDict 演示。字段可以挂 reducer；不挂的字段默认覆盖，官方原话：“所有对该 key 的更新都视为覆盖旧值”。

```python
from operator import add
from typing import Annotated, TypedDict

from langchain.messages import AnyMessage         # 消息基类型
from langgraph.graph.message import add_messages  # 消息专用 reducer


class State(TypedDict):
    foo: int                                              # 不挂 reducer：覆盖
    bar: Annotated[list[str], add]                        # 挂 operator.add：追加
    messages: Annotated[list[AnyMessage], add_messages]   # 对话历史：追加
```

两种合并方式一张表说清：

| 写法 | 合并行为 | 适合放什么 |
|---|---|---|
| `foo: int` | 覆盖：新值直接替换旧值 | 当前阶段、最新裁决、最终稿 |
| `bar: Annotated[list[str], add]` | 追加：`operator.add` 把新列表拼到旧列表后 | 过程日志、每轮产物留痕 |
| `messages: Annotated[list[AnyMessage], add_messages]` | 追加：为消息流定制的 reducer | 对话历史 |

add_messages 的“专用”专在哪：比 `operator.add` 多做两件事——按消息 ID 合并（同 ID 再来是替换而非重复追加）、自动把 dict 反序列化成消息对象——所以对话历史固定用它，别拿 add 代替。

选覆盖还是追加，不是语法偏好，是字段语义问题：这个字段的最新值就是全部真相吗？是，就覆盖；历史本身就是信息——审计留痕、对话轮次、过程产物——就追加。合并方式定错，bug 往往要到第 N 轮循环才浮出来，而且症状是“值莫名其妙丢了”，排查起来极绕。

**怎么验证**：两个节点都返回 `{"foo": 1}`，图跑完 `foo` 是 1 不是 2；都返回 `{"bar": ["x"]}`，跑完 `bar` 是 `["x", "x"]`。十行代码就能实证覆盖与追加的分野，建议动手跑一遍再往下读。

手造对应物：State 是手造“工作记忆”那个全局字典的框架化，reducer 则把“这个字段是赋值还是 append”这个每次都要临场决定的问题，固化成了类型声明。

## Node：吃状态，吐增量

**为什么**：State 管住了数据，接下来看谁在数据上干活。节点是干活单元，官方定义为“编码 Agent 逻辑的函数”——接收当前 state，执行计算或副作用，返回更新后的 state。真正值钱的是后半句的设计：**节点不需要返回完整 State，只返回增量**。官方在文档里两处强调这一点。

增量怎么并、并进哪个字段，由 State 侧的 reducer 全权决定，节点代码因此不用关心“我是第几个写这个字段的”，也不用每次都把整份状态抄写一遍。

**怎么做**：节点就是普通 Python 函数。最简签名只收 state；要运行配置就加 `config`（RunnableConfig）参数——一个字典，能取到本次运行的 `metadata`、`tags`、`configurable` 等，后文的 `config["metadata"]["langgraph_step"]` 就是从这里读的；新版本另有 `runtime`（Runtime）参数，具体签名以官方文档为准。用 `add_node` 挂进图，不指定名字时，节点名默认等于函数名。

```python
def review(state: State) -> dict:
    # 只返回要更新的字段：追加一条意见、覆盖裁决，不碰 draft
    return {"reviews": ["审查：过关。"], "verdict": "pass"}


builder.add_node("review", review)
```

**怎么验证**：用 `graph.stream(...)` 跑图，每个节点执行完都会吐出一个 chunk，里面只装该节点的增量更新——“只返回 diff”是肉眼可见的（chunk 的具体组织形式以官方文档为准）。

手造对应物：手造循环里“收上下文、返回改动”的函数约定，在图里升格为框架契约——节点只管返回 diff，合并规则框架兜底。

## 边与条件边：静态路径和路由函数

**为什么**：“nodes do the work, edges tell what to do next” 把分工切得很清楚，而流程里的“下一步”本来就有两种：写完必审是固定的，审完过不过得看内容。固定边声明静态路径；条件边声明“看状态再定”，把控制流显式画在图上。

**怎么做**：先看固定边与两个特殊节点：

```python
from langgraph.graph import END, START

builder.add_edge(START, "draft")       # START：用户输入的进图口
builder.add_edge("draft", "review")    # 固定边：写完必审
builder.add_edge("rewrite", "review")  # 边可以指回已有节点，循环就这么来
builder.add_edge("review", END)        # END：终点特殊节点
```

条件边挂一个“路由函数”——这是 Agent 场景最高频的形态。先给 chat 节点补两行最小实现（调模型、返回增量），路由函数才有状态可看：

```python
def chat(state: State) -> dict:
    reply = model.invoke(state["messages"])   # model：已初始化的聊天模型，见 02 篇
    return {"messages": [reply]}              # 由 add_messages 并进 state


def should_continue(state: State) -> str:
    last = state["messages"][-1]             # 刚并进去的那条模型回复
    if last.tool_calls:      # 模型这轮发起了工具调用
        return "tools"
    return END               # 没有工具意图，收工


builder.add_conditional_edges("chat", should_continue)
```

这就是手造 ReAct 循环里那行 if 的框架化。三个细节都值钱：

- 路由函数接收当前 state，返回值默认被当作下一个节点名；返回**节点名列表**，则多个后继节点并行执行。
- `add_conditional_edges` 有可选的第三个参数——映射字典，如 `{True: "node_b", False: "node_c"}`，把路由返回值翻译成目标节点。
- 官方明示：同一个节点上不要同时接静态边和条件边。一个节点出现两个“下一步”来源，图就没法读了。

（注：消息对象上 `tool_calls` 字段的具体形状以官方文档为准；上面这段 if 的逻辑本身来自手造 ReAct 循环，一个字没变。）

**怎么验证**：备两条输入——一条会触发工具调用、一条不会，分别跑图并打印实际走过的节点，看同一个节点的后继真的分了岔。

手造对应物：“有 tool_calls 走工具否则结束”那行 if，从函数体里的一行代码，升格为图上一条显式声明的边。控制流从“藏在代码里”变成“画在图上”，一眼可见。

## Send：动态并行分发

**为什么**：条件边已经能“看状态再定去向”，但它有个先天限制——路由函数返回的是**节点名**，被选中的节点收到的仍然是**整份共享状态**，且图的拓扑在编译时就定死了：图上有三个节点，路由就只能在三处挑。可真实任务里最常见的并行形状是：**要处理多少份子任务，跑到那一刻才知道**。官方给的场景定义逐字翻译过来：同一个节点每个条目跑一次、每份带自己的输入、条目数只在运行时确定——这就是 map-reduce（官方也叫它 orchestrator-worker，编排者-工人）。静态条件边返回节点名列表做不到：它能“同时去几个节点”，不能“同一个节点按需来几份、每份喂不同的输入”。两种分发一张表分清：

| | 条件边 return 节点名列表 | 条件边 return Send 列表 |
|---|---|---|
| 分发单位 | 节点（编译期拓扑里已有的） | 节点的**一次调用**（运行时按需生成） |
| 对方收到什么 | 整份共享 State | 你指定的任意 state（可以只是子任务那一小块） |
| 份数 | 固定（写了几个节点就几路） | 动态（列表里几个 Send 就几路） |
| 典型场景 | 固定分工并行（检索、改写同时做） | map-reduce：N 份子任务，N 运行时才知 |

**怎么做**：`from langgraph.types import Send`。第一个参数是目标节点名，第二个参数是这次调用的输入——API 参考特别强调：**Send 携带的 state 可以与图的主 state 不同**。路由函数返回一个 Send 列表，LangGraph 把这些调用并行跑在同一个超级步里；工人节点往共享 key 上写结果，靠 reducer 合并。官方 map-reduce 完整示例（无模型也能跑）：

```python
# send_map_reduce.py —— 官方 map-reduce 示例：fan-out 并行 + reducer 汇总
import operator
from typing import Annotated, TypedDict

from langgraph.graph import END, START, StateGraph
from langgraph.types import Send

class OverallState(TypedDict):
    topic: str
    subjects: list[str]
    jokes: Annotated[list[str], operator.add]   # 汇总 key：所有工人往这儿写，reducer 负责拼接
    best_selected_joke: str

class JokeState(TypedDict):
    subject: str                                # 工人私有 state：主 State 里没有这个字段

def generate_topics(state: OverallState):
    return {"subjects": ["lions", "elephants", "penguins"]}   # 生产版换成一次真实模型调用

def generate_joke(state: JokeState):
    # 工人收到的是 {"subject": s}，不是整份 OverallState——「来路断、去路通」
    joke_map = {"lions": "狮子笑话", "elephants": "大象笑话", "penguins": "企鹅笑话"}
    return {"jokes": [joke_map[state["subject"]]]}

def continue_to_jokes(state: OverallState):
    # fan-out 的心脏：有几个 subject 就发几路 Send，每路只带自己的 subject
    return [Send("generate_joke", {"subject": s}) for s in state["subjects"]]

def best_joke(state: OverallState):
    return {"best_selected_joke": "penguins"}   # reduce 侧：读汇总后的 jokes 挑一个

builder = StateGraph(OverallState)
builder.add_node("generate_topics", generate_topics)
builder.add_node("generate_joke", generate_joke)
builder.add_node("best_joke", best_joke)
builder.add_edge(START, "generate_topics")
builder.add_conditional_edges("generate_topics", continue_to_jokes, ["generate_joke"])
# 第三个参数是路径列表：把 Send 的目标节点报备给图（渲染与校验用）
builder.add_edge("generate_joke", "best_joke")  # 每路工人干完都汇到 best_joke
builder.add_edge("best_joke", END)
graph = builder.compile()

for chunk in graph.stream({"topic": "animals"}, stream_mode="updates"):
    print(chunk)
# 预期效果：三个 generate_joke 增量在同一超级步内先后吐出（并行），随后 best_joke 一个增量；
# 最终 jokes 里是三条——reducer 把三路工人的写入拼在了一起。
```

签名口径（对照 reference.langchain.com，langgraph v1.2.20）：`Send(node, arg, *, timeout=None)`——node 是目标节点名，arg 是这次调用的输入，timeout 为可选的单任务超时策略（数值按硬超时处理；较新版本新增的能力，细节以官方参考为准）。另有教程提到「Send API from map」一类新写法，现行官方文档没有单列此语法——**官方现行口径就是“条件边返回 Send 对象”这一种**，见到别的形状先回官方对表。

三个常见的坑，全都出在「工人不共享 channel」这一条上：

- **工人看不到主 State**。Send 的 arg 就是工人能看到的全部——想用主 State 里的字段（比如 topic），要自己拼进 arg：`Send("generate_joke", {"subject": s, "topic": state["topic"]})`。工人的返回值照常走 reducer 进共享 key：去路通，来路断。
- **多路工人写同一个 key，必须有 reducer**。jokes 不挂 `operator.add`，三路并行写入就是三连覆盖，只剩最后写完那路的结果——且症状是“随机丢结果”，哪路最后落笔不确定。
- **与 recursion_limit 的交互**：并行的 Send 共享同一个超级步，“分发 100 路”只记 1 步、不是 100 步；真正吃步数的是“分发→汇总→再分发”的多轮嵌套。另按 2026-11-17 的官方 graph-api 页，默认上限已抬到万级（1.1.4 起默认 10,007 步、1.0.6–1.1.3 为 10,000 步），与前文所写“1000 步”口径不一致——数字以官方页为准，机制不变：超限抛 GraphRecursionError、参数放 config 顶层不进 configurable。

**怎么验证**：把 subjects 换成四项再跑，数 stream 的增量——四路 generate_joke、一步内出齐，best_joke 仍是单份；再把 jokes 的 `Annotated[..., operator.add]` 注解删掉重跑，亲眼看结果只剩一份。两个对照跑完，“动态分发 + reducer 汇总”就不再是文档词，是你验证过的行为。

手造对应物：手造循环里“for item in items: results.append(worker(item))”那行 for——Send 把它搬进图里，并行由框架出，汇总交给 reducer，步数与存档粒度都跟超级步对齐。

## compile 之后才能跑：invoke、stream 与步数上限

**为什么**：图定义完只是一张蓝图，官方要求明确——必须 compile 之后才能使用。编译产出可执行对象，两种基础跑法：`invoke` 一口气跑完拿最终状态；`stream` 逐步吐出每个超级步的增量，属于白送的调试与可观测能力。

超级步（super-step）是图执行的计量单位：一个节拍，这一拍里被激活的节点——并行的也算同一拍——各执行一遍，就是一个超级步，后文 recursion_limit 与 checkpointer 说的“每步”都指它。这种“先画图、再执行、每步可观测”的编排路子，和你在存量项目里手写调度循环的心法同源——载体不同，思路一致。

**怎么做**：

```python
graph = builder.compile()  # 不编译就调用，框架直接拦下

result = graph.invoke(inputs, config={"recursion_limit": 50})

for chunk in graph.stream(inputs):
    print(chunk)
```

顺带把步数上限一次讲透，这是带循环的图最容易踩的雷：

- `recursion_limit` 限定图**单次执行**最多跑多少个超级步，到顶抛 `GraphRecursionError`。
- 自 1.0.6 版起，默认上限是 1000 步。
- 它是独立的 config key，**不能**塞进 `configurable` 里——官方特别提醒的坑。`configurable` 是 config 里留给用户自定义参数（线程 id、检索配置这类）的子字典，`config={"configurable": {"recursion_limit": 50}}` 会被当作用户参数无视，正确写法是 `config={"recursion_limit": 50}`。
- 想在节点里主动感知进度：步数计数器在 `config["metadata"]["langgraph_step"]`。
- 临近上限想主动降级而不是等报错：State 里声明 `remaining_steps: RemainingSteps`（`from langgraph.managed import RemainingSteps`，框架每个超级步自动填入剩余步数），节点里读它判断——比如剩不到 3 步就返回兜底结果。

**怎么验证**：给一个会循环的图把 `recursion_limit` 压到 2 再 invoke，亲眼看着 `GraphRecursionError` 抛出来；换回默认配置再跑一遍，确认正常收尾。

手造对应物：手造循环防死循环的 max_steps 计数器，升级成框架级的 recursion_limit，还附赠当前步数元数据——护栏从自管变成标配。

## Checkpointer：每个超级步的存档点

**为什么**：stream 解决“看得见”，checkpointer 解决“存得下”。图每执行完一个超级步，状态自动落一次档——多轮对话的记忆、断点续跑、回到历史任一步改状态重跑（time-travel），全都建立在“每步有档”之上。这是持久化与人机协同的地基概念。

**怎么做与怎么验证**：本篇只需立住一个等式——**一个超级步 = 一个存档点**。后端怎么选（开发调试用内存版、生产换持久化存储，具体选项与接法以官方文档为准）、多轮会话怎么区分标识、怎么停在节点上问人，是 [09 持久化与人机协同](./09-持久化与人机协同.md) 的正题，对照官方核实后展开。那里最直接的验证：接上 checkpointer 跑两轮对话，第二轮不带历史，模型还认识你。

手造对应物：手造方案里“每轮对话结束手动落库”，框架把存档粒度细化到了每个超级步——游戏存档点的框架版。

## 三节点小图：一次用全

概念过完，拼一张三节点小图验收。任务：写初稿（draft）→ 审查（review）→ 按裁决决定重写还是收工。State 的两种合并、节点增量、固定边、条件边、循环、compile、invoke、stream，一个不落。

```python
from operator import add
from typing import Annotated, TypedDict

from langgraph.graph import END, START, StateGraph


class State(TypedDict):
    draft: str                           # 覆盖：只留当前稿
    reviews: Annotated[list[str], add]   # 追加：审查意见全程留痕
    verdict: str                         # 覆盖：最新裁决


def draft(state: State) -> dict:
    return {"draft": "LangGraph 用图来编排 Agent。", "verdict": ""}


def review(state: State) -> dict:
    if "状态机" in state["draft"]:
        return {"verdict": "pass", "reviews": ["审查：过关。"]}
    return {"verdict": "retry", "reviews": ["审查：没点破状态机本质，打回。"]}


def rewrite(state: State) -> dict:
    return {"draft": state["draft"] + "它本质是一台状态机。"}


def route(state: State) -> str:
    return "rewrite" if state["verdict"] == "retry" else "finish"


builder = StateGraph(State)              # 构造入口与导入路径以官方文档为准
builder.add_node("draft", draft)
builder.add_node("review", review)
builder.add_node("rewrite", rewrite)

builder.add_edge(START, "draft")
builder.add_edge("draft", "review")      # 固定边：写完必审
builder.add_conditional_edges(           # 条件边：裁决定去向
    "review", route, {"rewrite": "rewrite", "finish": END},
)
builder.add_edge("rewrite", "review")    # 重写完再审，成环

graph = builder.compile()

for chunk in graph.stream({"draft": ""}):
    print(chunk)                         # 每个超级步吐一个增量

result = graph.invoke({"draft": ""})
print(result["draft"])                   # LangGraph 用图来编排 Agent。它本质是一台状态机。
print(result["reviews"])                 # ['审查：没点破状态机本质，打回。', '审查：过关。']
```

预期效果：draft → review（打回）→ rewrite → review（过关）→ END，共四个超级步——对着上面 stream 的四个 chunk 数一遍，draft、review、rewrite、review 各算一拍，这个计量单位就钉死了；`reviews` 留下两条意见（追加），`draft` 与 `verdict` 只保留最终值（覆盖），两种合并一次看全。

![图：三节点 StateGraph 全景——State 居中合并增量，固定边实线成链，条件边虚线定去向](../assets/langgraph-state.png)

图解：State 坐在正中当唯一真相源，三个节点只往它并增量——draft/verdict 走覆盖、reviews 走追加。实线是固定边：写完必审、重写完再审（成环）；虚线是条件边：review 之后路由函数看 verdict 说话，retry 打回 rewrite，finish 直达 END。

各概念在 demo 里的落位：

| 概念 | 落在哪 |
|---|---|
| 覆盖合并 | `draft`、`verdict` |
| 追加合并 | `reviews` 挂 `operator.add` |
| 节点增量 | 三个节点都只返回改动的字段 |
| 固定边 | START→draft→review，rewrite→review 成环 |
| 条件边 | review 之后的 route 加映射字典 |
| compile / invoke / stream | 末尾三段 |

往下一步走：把 review 节点换成一次真实的模型调用、route 改成解析模型输出，这张图就是 [07 用 LangGraph 造 Agent](./07-用LangGraph造Agent.md) 的雏形——工具循环不过是往图上再加一个 tools 节点和一条条件边。

## 官方源

- LangChain 文档：https://python.langchain.com
- LangChain GitHub：https://github.com/langchain-ai/langchain
- LangGraph 文档：https://langchain-ai.github.io/langgraph （低层概念页已 301 迁移至新站，见下条）
- 本篇主要核对页 · Graph API 低层概念：https://docs.langchain.com/oss/python/langgraph/graph-api
- Use Send and Command（map-reduce 完整示例出处，2026-11-17 核实）：https://docs.langchain.com/oss/python/langgraph/graph-api-send-command
- Send API 参考（签名与 timeout 参数，v1.2.20）：https://reference.langchain.com/python/langgraph/types/Send
- Workflows and agents（orchestrator-worker 与 Send 的分工描述）：https://docs.langchain.com/oss/python/langgraph/workflows-agents
- LangGraph GitHub：https://github.com/langchain-ai/langgraph

## 关联篇目

- [07 用 LangGraph 造 Agent](./07-用LangGraph造Agent.md)：图上的工具循环。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
