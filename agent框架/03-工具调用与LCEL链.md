# 03 工具调用与 LCEL 链

> 对照本篇各官方来源核实于 2026-08-28；框架迭代较快，遇不一致以官方为准。

> [agent开发](../agent开发/) 看的是手法，本目录看的是封装：同样一套流程，框架各替你做了什么、又刻意留下了什么。

## 这一篇解决什么问题

[agent开发/01 最小可用 Agent](../agent开发/01-最小可用Agent.md) 手写过工具循环：四十行以内，四步走——声明工具、绑定模型、解析调用意图、执行回填。当时每一步都是亲手写的：手写 JSON Schema、手拼请求参数、手读各家形状不同的响应块、手维护「名字 → 实现」的注册表。这篇看 LangChain 把这四步各自标准化成了什么；以及工具循环之外，LCEL 管道语法为什么值得学。

先上总账。手造四步与框架对应物一一对照，本篇每一节都在展开其中一格：

| 手造四步（agent开发/01） | LangChain 对应物 | 框架替你干了什么 |
|---|---|---|
| ① 声明工具：手写 name / description / input_schema 三字段 | `@tool` 装饰器 | 函数签名与类型注解自动推参数 schema，docstring 直接当工具描述 |
| ② 绑定：请求里手工带上 tools 参数 | `model.bind_tools(tools)` | 把工具清单绑定到模型，返回能发起调用的模型 |
| ③ 解析意图：读 tool_use 块 / function_call 条目 | 返回 AIMessage 上的 `.tool_calls` | 统一成 name / args / id / type 的字典结构 |
| ④ 执行回填：REGISTRY 查表执行、结果喂回 | 工具本身是 Runnable，`tool.invoke(args)` | 没被接管——执行权还在你的循环手里 |

读法提示：前三步是框架做减法（少写代码），第四步它刻意不碰——谁执行、执不执行、结果要不要喂回，全由你的代码说了算。手造过的价值就在这儿：一眼分清哪些是便利，哪些是边界。

**怎么验证**：读完本篇回头把表格右列遮住，凭记忆填一遍，填不出的格子就是还没读懂的地方。

## 一、@tool：docstring 即工具描述

**为什么**：手造版最繁琐的是第一步——为一个函数手写一段 JSON Schema，name、description、input_schema 三字段平级，参数类型全靠手敲。这段样板和函数本身是重复信息：签名里明明写着 `a: int, b: int`。`@tool` 装饰器把这个重复干掉了：读函数签名与类型注解自动推导参数 schema，docstring 整段充当工具描述。

**怎么做**：官方概念页给出的最小形状（来源见文末官方源，下同）：

```python
from langchain_core.tools import tool

@tool
def multiply(a: int, b: int) -> int:
    """Multiply a and b."""
    return a * b
```

三条约定值得单独点出：类型注解决定参数 schema 里每个参数的类型；docstring 不是注释，是提示词——模型就是靠这段话决定要不要调这个工具；函数体还是普通 Python，单元测试照写。另外，被装饰的工具实现了 Runnable 接口，可以脱离模型直接执行：

```python
multiply.invoke({"a": 2, "b": 3})
```

**怎么验证**：单独 invoke 一次拿到 6，说明工具本身就是手造版里 REGISTRY 指向的那个函数，只是多了一层自动生成的 schema。再把 docstring 删掉或改成含糊一句，问模型同一个问题，观察它还知不知道该调它、参数给得对不对——「docstring 即提示词」这句话，一试便知。

## 二、bind_tools 与 tool_calls：意图结构化，执行在你手里

**为什么**：@tool 收拾了第一步的声明样板，第二、三步接着磨人。绑定是把工具清单塞进请求；解析要读响应——Anthropic 在 content 里给 tool_use 块，OpenAI 给 function_call 条目，两家形状还不一样（agent开发/01 有张对照表）。LangChain 给了两个统一入口：绑定用 bind_tools，解析读返回对象上的 tool_calls。

**怎么做**：官方把工具调用的推荐流程归成四步——Tool Creation（@tool 声明）、Binding（bind_tools 绑定）、Calling（模型给出调用意图）、Execution（你执行）。四步一轮，完整可跑：

```python
# tool_round.py —— 声明、绑定、解析、手动执行，四步一轮
# 依赖：pip install -U langchain langchain-anthropic（用 OpenAI 则换 langchain-openai）；API Key 配置以官方文档为准
from langchain.chat_models import init_chat_model
from langchain_core.tools import tool

@tool
def multiply(a: int, b: int) -> int:
    """Multiply a and b."""
    return a * b

model = init_chat_model("anthropic:claude-3-5-sonnet-latest", temperature=0)

model_with_tools = model.bind_tools([multiply])              # ② 绑定
result = model_with_tools.invoke("用工具算一下 2 乘 3")        # ③ 模型出意图
print(result.tool_calls)
# [{'name': 'multiply', 'args': {'a': 2, 'b': 3}, 'id': 'xxx', 'type': 'tool_call'}]

call = result.tool_calls[0]                                  # ④ 执行仍在你手里
print(multiply.invoke(call["args"]))                         # 本地执行，得到 6

# ⑤（伏笔收口）喂回：结果包成 ToolMessage，id 对上账，再问一次模型
from langchain_core.messages import ToolMessage

follow_up = model_with_tools.invoke([
    result,                                                  # 模型上一轮的意图原样带上
    ToolMessage(content="6", tool_call_id=call["id"]),       # 工具结果，tool_call_id 就是那张对账单
])
print(follow_up.content)                                     # 模型拿到 6，能用人话答「2 乘 3 等于 6」
# 预期效果：先打印调用意图（name/args/id/type 四字段）与本地结果 6；最后一行是用上工具结果的自然语言回答。
```

result 仍是 AIMessage——模型没有执行任何东西，它只是在消息里留了一段结构化意图：name 调哪个工具，args 是填好的参数，id 是这次调用的编号（回填结果时靠它对账，上面第 ⑤ 步用上了），type 标明条目类型。拿它和手造版逐字段对一眼：这就是 Anthropic 的 tool_use 块与 OpenAI 的 function_call 条目在框架层的合流形态。上面只演了一轮喂回；带循环、带护栏的完整工具回路，是 05 篇的事，这里先把「结果怎么回到模型嘴里」这一步补齐。

三个配套细节：

（1）**tool_choice 强制出手**。写在 bind_tools 的参数里：`model.bind_tools([multiply], tool_choice="multiply")`。取值三档：auto（模型自己决定，默认）、any 或 required（必须调工具但不限定哪个，各厂商叫法不同）、具体工具名（必须调这一个）。调试与评测时很好用——把「模型今天想不想调工具」这个变量从实验里排掉。

（2）**与结构化输出同用有顺序约束**。先 bind_tools 再 with_structured_output；官方明说反着来会触发 tool resolution errors。with_structured_output 本体见 [02 篇](./02-模型接入与提示词模板.md)。

（3）**第四步框架没接管**。工具是 Runnable，tool.invoke(args) 直接执行；组织结果、喂回消息列表、循环与护栏，仍然是你的代码。05 篇会看到，AgentExecutor 与 LangGraph 做的正是把这最后一层自动化——自动化之前，先看清手动版。

**怎么验证**：打印 result.tool_calls 核对四字段；再问一个与工具无关的问题，确认 tool_calls 里空空如也——「模型出意图、不强制出手」这个心智模型就闭环了。

## 三、LCEL：竖线把组件串成链

**为什么**：工具循环解决「模型长出手」，但真实应用更常见的形态是流水线：模板填好 → 交给模型 → 输出再加工。LCEL 给了一根竖线，官方文档的管道示例原文就一行：chain = prompt | chat_model | output_parser。竖线背后是统一协议——所有组件都是 Runnable，runnable1 | runnable2 等价于 RunnableSequence([runnable1, runnable2])；不习惯运算符重载，就写 runnable1.pipe(runnable2)。

统一协议的回报是：链写一遍，几种调用形态全都有，不用为每个组件单独实现一遍：

| 方法 | 语义 |
|---|---|
| invoke | 单输入进，单输出出 |
| batch | 输入列表进，输出列表出，按输入顺序返回；默认线程池并行，`chain.batch(inputs, config={"max_concurrency": 4})` 控并发；另有 batch_as_completed，完成即返、带输入索引 |
| stream | 单输入进，generator 逐段 yield |

![LCEL 管道：prompt | model | parser 三组件竖线串成链，下挂 invoke / batch / stream 三种统一调用形态](../assets/lcel-pipeline.png)

图解：竖线只是语法糖，等价 RunnableSequence，每一段都是 Runnable——所以链写一遍，invoke 单进单出、batch 列表进出保序、stream 逐段吐字三种形态全部白送，异步再加 a 前缀即可。

异步版本全套加 a 前缀：ainvoke、abatch、astream、abatch_as_completed、astream_events。

**怎么做**：一条三组件链，末段放一个普通函数做输出加工——表达式里的函数会被自动转成 RunnableLambda：

```python
# lcel_stream.py —— prompt | model | 加工函数，三组件链 + 流式
# 依赖：pip install -U langchain langchain-anthropic（用 OpenAI 则换 langchain-openai）；API Key 配置以官方文档为准
from langchain.chat_models import init_chat_model
from langchain_core.prompts import ChatPromptTemplate

prompt = ChatPromptTemplate([
    ("system", "你是一个极简答问助手，回答不超过一句话。"),
    ("user", "{question}"),
])
model = init_chat_model("anthropic:claude-3-5-sonnet-latest", temperature=0)

chain = prompt | model | (lambda msg: msg.content)     # 函数自动转 RunnableLambda

for chunk in chain.stream({"question": "一句话解释什么是工具调用"}):
    print(chunk, end="", flush=True)

print(chain.batch(["什么是 Agent？", "什么是消息队列？"]))    # 批量：按输入顺序返回列表
# 预期效果：答案一截一截蹦出来，而不是等全量返回；batch 一行拿到两个问题的回答列表。
```

生产里末段更常放现成的输出解析器，有哪些可选以官方文档为准；这里用函数，是为了让「每一段都是 Runnable」看得见摸得着。

分叉也长在竖线语法里。除了构造器写法 RunnableParallel({"answer": answer_chain, "keywords": keyword_chain})，字典还可以直接写在表达式末尾：

```python
fanout = prompt | model | {"answer": 解析链, "keywords": 关键词链}  # 末段字典自动转 RunnableParallel
# 输出就是那个字典：{"answer": ..., "keywords": ...}，一次输入同时拿到两路结果
```

段与段为什么接得上？官方 runnables 概念页给了输入输出速查：Prompt 吃 dictionary、吐 PromptValue；ChatModel 吐 ChatMessage；OutputParser 吐什么取决于具体 parser。上一段的输出接得上下一段的输入，链就成立。

**怎么验证**：跑上面的脚本，亲眼看 stream 逐段出字；换成 invoke 对比「等全量」与「边出边看」的体感。再给 batch 塞五个问题，确认返回仍是按输入顺序的列表——并行是白送的，顺序也没乱。最后拿速查表逐段检查 fanout：字典两路吃进去的都是 model 吐的 ChatMessage，对得上。

## @tool 的高级参数：从「能声明」到「能托底」

`@tool` 装饰器靠类型注解和 docstring 自动生成 schema，这是「能声明」；四个高级参数管的是生产里更贵的那些事（以官方 tools 概念页现行为准，2026-11-17 核实）：

| 参数 | 管什么 | 典型用法 |
|---|---|---|
| `args_schema` | 用 Pydantic 模型完全接管参数 schema——描述、约束、校验消息全在你手里 | 参数要带范围约束（`ge=1, le=100`）或字段级说明时，比 docstring 可靠 |
| `handle_tool_error` | 工具抛异常时怎么办：`True` 把异常文本回传给模型让它自己调整重试；字符串/回调可自定义回传内容 | **不设它，工具一抛异常整个链崩掉**——模型连「刚才失败了、为什么」都不知道，更别说重试 |
| `return_direct` | `True` 时本工具的结果直接作为最终答案返回，跳过后续链段 | 检索类工具「查到即答」的场景，省一轮模型调用 |
| `response_format="content_and_artifact"` | 工具返回 `(content, artifact)` 二元组：content 给模型看，artifact 给程序用 | 大对象（完整检索结果、文件句柄）不进上下文，模型只看摘要、代码侧拿原件 |

一个把四个参数全用上的最小形状：

```python
from langchain_core.tools import tool
from pydantic import BaseModel, Field

class SearchArgs(BaseModel):
    query: str = Field(description="检索词，将用于向量库语义搜索")
    top_k: int = Field(default=5, ge=1, le=50, description="返回条数")

@tool(args_schema=SearchArgs, handle_tool_error=True, response_format="content_and_artifact")
def search_docs(query: str, top_k: int):
    """在项目文档库中检索相关段落。"""
    hits = vector_store.search(query, top_k)
    summary = "\n".join(f"- {h.title}（相关度 {h.score:.2f}）" for h in hits)  # content：给模型的摘要
    return summary, hits                                                       # artifact：给程序的完整结果
```

**并行工具调用**：模型一次输出多个 `tool_calls` 时，执行行为取决于谁在执行工具——LCEL 链里 `bind_tools` 只把工具定义给模型、**不执行**（执行是你的循环的事）；LangGraph 的 `ToolNode` 收到多条 tool_calls 会逐条执行并逐条回填 `ToolMessage`。要并行执行得自己上 asyncio/线程池（[agent开发/02](../agent开发/02-ReAct循环与工具编排.md) 手造版的同一课题），框架默认是顺序的。

**ToolMessage 的形状**：工具结果回填历史时是 `role="tool"` 的消息，带 `tool_call_id` 与模型的 tool_call 一一对应——多条并行 tool_calls 靠这个 id 配对，丢了 id 模型就分不清哪条结果对应哪次调用（部分 API 会直接报错）。

## 四、链与图的边界：单向用链，拐弯上图

**为什么**：竖线用顺手了，容易产生「什么都能拼」的错觉。拼不出来的是控制流：链是流水线，数据直着流；一旦流程要拐弯——工具结果要喂回模型再决定下一步、失败要走另一条路、多个角色要协调、中间要卡住问人——竖线就不够了，那是状态机的活，归 LangGraph。判断口诀不另编，就是 [01 篇](./01-LangChain全景与生态.md)的原句：**单向流水用链，要回头用图。**（标题里的「单向用链，拐弯上图」是它的四字压缩版，一个意思。）

展开成自查表——也就是 01 篇那三问落到具体场景的版本：

| 你的流程 | 用什么 |
|---|---|
| 模板 → 模型 → 解析，数据单向流 | LCEL 链 |
| 一次输入并行出多路结果 | LCEL + RunnableParallel |
| 工具循环：结果喂回、模型再决定下一步 | LangGraph（或 05 篇的 AgentExecutor） |
| 分支、失败换路、多角色协调、人审卡点 | LangGraph |

顺手把边界外的事交代一句：不绑框架的动态编排与批量并行工程怎么做，我在新书《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》里各用一章展开，这里不抢戏。框架语境下记住分工就够：LangChain 管组件，LangGraph 管编排，链与图各管一段。

**怎么验证**：把流程画成箭头——所有箭头从左到右不回头，链；只要有一支箭头绕回模型（「把结果再喂给它」），就是图。拿这条口诀去看 05 篇的 AgentExecutor：它其实是把「回头箭头」封装成了黑盒，这也是它被图编排取代的原因。

## 官方源

- LangChain 文档：https://python.langchain.com
- LangChain GitHub：https://github.com/langchain-ai/langchain
- LangGraph 文档：https://langchain-ai.github.io/langgraph
- LangGraph GitHub：https://github.com/langchain-ai/langgraph
- 工具调用概念页：https://python.langchain.com/docs/concepts/tool_calling/ （@tool、bind_tools、四步流程、tool_calls 形状出于此）
- LCEL 概念页：https://python.langchain.com/docs/concepts/lcel/ （| 与 RunnableSequence、字典与函数的自动转换出于此）
- Runnable 概念页：https://python.langchain.com/docs/concepts/runnables/ （invoke / batch / stream 语义与输入输出类型出于此）
- 结构化输出概念页：https://python.langchain.com/docs/concepts/structured_outputs/ （bind_tools 与 with_structured_output 的顺序约束出于此）
- ChatPromptTemplate API 参考：https://python.langchain.com/api_reference/core/prompts/langchain_core.prompts.chat.ChatPromptTemplate.html
- init_chat_model API 参考：https://python.langchain.com/api_reference/langchain/chat_models/langchain.chat_models.base.init_chat_model.html

## 关联篇目

- [01 LangChain 全景与生态](./01-LangChain全景与生态.md)：口诀「单向流水用链，要回头用图」与三问表的出处。
- [01 最小可用 Agent](../agent开发/01-最小可用Agent.md)：手造四步原文——本篇对照表的左列。
- [02 模型接入与提示词模板](./02-模型接入与提示词模板.md)：init_chat_model、ChatPromptTemplate、with_structured_output 的正传。
- [04 RAG 全家桶实战](./04-RAG全家桶实战.md)：组件最大集散地。
- [05 从 AgentExecutor 到 LangGraph](./05-从AgentExecutor到LangGraph.md)：把第四步自动化的两条路——黑盒与图。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
