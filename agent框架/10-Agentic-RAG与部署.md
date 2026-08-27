> 对照本篇各官方来源核实于 2026-08-28；框架迭代较快，遇不一致以官方为准。

# 10 Agentic RAG 与部署

## 这一篇解决什么问题

全目录收官。前九篇的存货在这篇汇合：04 篇的 RAG 组件、06 篇的图与状态、07 篇的 Agent、08 篇的编排取舍、09 篇的存档与停等——拼成一张完整的图，就是 Agentic RAG。拼完还不算完：从「能跑」到「敢上线」还差两块板，可观测与部署，一并在这里补齐。所以这篇是三件事：把固定管线改造成决策循环、给循环装上观测仪、然后选一条上线路径。

朴素 RAG 的命门是检索一次定生死：查询进、文档出、答案出，固定管线，检索歪了全盘皆输。Agentic RAG 把三个决策交给循环——检不检、检什么、够不够。LangGraph 恰好是干这个的：GitHub README 给它的定位是「构建有状态 Agent 的低层编排框架」，不给现成的 RAG 管线抽象，只给节点和边，循环长什么样自己拼。README 列的五条能力——持久执行、人机协同、全面的记忆、用 LangSmith 调试、生产级部署——最后两条正是这篇的后半场。「低层」不是缺点：管线不预设，决策才进得来。

## 一、朴素 RAG 的三个软肋

**为什么**。04 篇搭的 retrieve-then-generate 管线够用，但每个环节都是无条件的：不管问题要不要资料，先检索再说；不管查询写得行不行，原样扔给向量库；不管检索回来的是什么，全塞进上下文。三个「不管」就是三个软肋——闲聊也去查（浪费还引噪音）、查询将就原文（用户问得含糊，一次不成全盘输）、检索完不自检（歪了也硬答，编造往往从这里开始）。软肋的共同根源是管线里没有一个环节被允许说「不」。

**怎么解**。三个软肋对应图上三个器官，缺什么补什么：

| 朴素 RAG 的软肋 | Agentic RAG 的解法 | 落在哪个节点 |
|---|---|---|
| 不问该不该检索 | 检索降级为模型的可选工具，模型自己决定直接答还是调工具 | generate_query_or_respond |
| 查询质量将就原文 | 评分不过就把原问题改写成更清晰的搜索词再试 | rewrite_question |
| 检索完不自检 | 逐片打分，yes/no 二值裁决，不相关的拦下 | grade_documents |

**怎么验证**。三组输入各走一遍轨迹：闲聊一句「你好」，轨迹应该一步直达回答、全程不出现检索工具调用；含糊提问（比如把指代不清的问题丢进去），应看到「评分 no → 重写 → 再检索」的重试动作；喂一条和问题无关的文档，评分节点应把它挡在生成之前，最终答案不引用它。三组都符合预期，循环才算立起来——任何一组不符，说明对应的条件边没接对。

## 二、四节点决策循环：把 RAG 搬上图

**为什么**。官方教程《Build a custom RAG agent with LangGraph》的核心思想一句话：由 Agent 决定什么时候查向量库、什么时候直接回答用户——检索仅在模型主动调用工具时发生，这是它和固定管线的本质区别。「低层」的价值也在这里显形：路由、评分、重写都是普通节点，想改评分维度、加多路召回，改的就是图本身，不用等框架留扩展点。对照 04 篇的手造对应物：那边的固定管线在这里被拆成了四个可以各自讲理的函数。

**怎么做**。四个节点，两处条件边：

1. **generate_query_or_respond（路由）**：用 `.bind_tools([retriever_tool])` 把检索工具挂给模型——模型发起调用就检索，不发起就直接答。软肋一在这里解掉。
2. **grade_documents（评分）**：检索结果逐片过堂，结构化输出裁决——schema 就一个字段 `binary_score`，只许 `'yes'/'no'`。二值裁决的好处是判官没有和稀泥的空间。
3. **rewrite_question（重写）**：评分不过就把原问题改写成更清晰的搜索 query，教程的重写提示词末行就一句 “Formulate an improved question:”，改完回到路由节点重试。
4. **generate_answer（生成）**：拿过滤后的文档生成最终回答。

两处 `add_conditional_edges` 分支：一处在路由之后（是否发起了工具调用），一处在评分之后（文档是否相关）。教程本身靠评分门槛防跑飞，工程上还要加一道硬顶——重写次数上限。循环图的尾部风险是「评分不过→重写→再评分」原地打转烧 token，没有硬顶的循环图不该上线；[agent开发/05](../agent开发/05-评测与上线.md) 把 `max_steps` 写进评测断言、超步数判负，是同一个道理的评测侧表达。

demo：图骨架如下（形状对照官方教程；检索工具构造、提示词全文与导入细节以[教程原文](https://docs.langchain.com/oss/python/langgraph/agentic-rag)为准）：

```python
# agentic_rag.py —— Agentic RAG 图骨架
# 完整逐行版见官方教程：https://docs.langchain.com/oss/python/langgraph/agentic-rag
import os
os.environ["LANGSMITH_TRACING"] = "true"       # 两个变量一设，轨迹自动上报（下一节收货）
os.environ["LANGSMITH_API_KEY"] = "<你的-API-KEY>"

from pydantic import BaseModel
from langgraph.graph import END, START, StateGraph
from langgraph.prebuilt import ToolNode

# —— 索引侧从简：教程用极小切片 + 内存向量库，把复杂度留给决策循环 ——
# splits = RecursiveCharacterTextSplitter.from_tiktoken_encoder(
#             chunk_size=100, chunk_overlap=50).split_documents(docs)
# vector_store = InMemoryVectorStore(...)       # 入库与检索器构造见教程
# retriever_tool = ...                          # 把向量库检索包成模型可调的工具

MAX_REWRITES = 3                                # 硬顶：防「重写-检索」死循环

class RagState(MessagesState):                  # 教程原形是 StateGraph(MessagesState)；
    rewrite_count: int                          # 加计数须继承扩展，扩展写法以官方文档为准

class GradeDocuments(BaseModel):                # 评分器的结构化输出 schema（教程原形）
    binary_score: str                           # 只允许 'yes' / 'no'

def generate_query_or_respond(state):           # ① 路由：直接回答，还是发起检索
    ...                                         # 模型经 bind_tools 挂上 retriever_tool 后调用

def grade_documents(state):                     # ② 评分：逐片问「和问题相关吗」
    ...                                         # 用 GradeDocuments 拿 yes/no，过滤掉 no

def rewrite_question(state):                    # ③ 重写：改出更清晰的搜索 query
    ...                                         # 计数 +1 后交回路由节点

def generate_answer(state):                     # ④ 生成：拿过滤后的文档作答
    ...

builder = StateGraph(RagState)
# 注册四个节点，add_conditional_edges 挂两处分支：
#   分支一 · 路由之后：发起了工具调用 → ToolNode 执行检索；没发起 → END（直接回答）
#   分支二 · 评分之后：yes → generate_answer；
#             no 且 rewrite_count < MAX_REWRITES → rewrite_question → 回 ①；
#             no 且已到顶 → generate_answer 就地收口，别再转了
graph = builder.compile()
```

预期效果：跑起来问一个库里有料的问题，轨迹是「路由→检索→评分 yes→生成」四步出答案；问一个库里没有的模糊问题，能看到「评分 no→重写→再检索」的循环打转、最多 3 次到顶收口；问一句闲聊，一步直达不碰检索。

![图：Agentic RAG 决策循环——路由、检索、评分、重写成环，红色虚线是重写次数护栏](../assets/agentic-rag-loop.png)

图解：路由节点说了算——发起工具调用才检索，没发起就沿顶部虚线直接回答收工。评分逐片 yes/no 裁决：yes 通向生成答案，no 进重写、改完回路由再试。红色虚线护栏是工程上补的硬顶：重写满 MAX_REWRITES 次就不再转，就地生成收口，别让循环原地烧 token。

**怎么验证**。除了上面三组输入，再加一条断言：把 MAX_REWRITES 改成 0 重跑模糊问题，轨迹里不应再出现 rewrite_question 节点——护栏真的拦得住，循环才算带着刹车上线。

## 三、LangSmith：上线三问的框架答案

**为什么**。[agent开发/05 评测与上线](../agent开发/05-评测与上线.md)给上线立了三问门禁：现场还原（十分钟按任务 id 调出完整轨迹）、成本异常（当天发现）、效果退化（一周内察觉）。手造线里这三问分别靠 JSONL 落盘、总额曲线、回归集定时跑来答；框架线的答案收在同一个平台——LangSmith，官方定义是「构建生产级 LLM 应用的平台」，三大板块 Observability、Evals、Prompt Engineering（Playground 迭代与版本管理），前两块逐条接住三问。不用它也行，但三问就得拆三套自建系统来答——这是平台和脚本的差距。

**怎么做**。tracing 侧的核心原语三级：Trace 是应用从输入到输出的完整步骤序列，每一步是一个 Run（官方明说可类比 OpenTelemetry 的 span），Project 是 traces 的集合。接入成本接近零——`LANGSMITH_TRACING`、`LANGSMITH_API_KEY` 两个环境变量一设，图里每个节点的输入输出自动摊开。轨迹还能挂业务标注：Tags（字符串集合）和 Metadata（key-value 对）附着到 run 上，Feedback 可按标准对单个 run 打分、按 run ID 绑定——排查时「这条轨迹属于哪个用户哪次任务」就有地方落。三问的框架答案对号入座：

| 上线三问（agent开发/05） | LangSmith 的框架答案 |
|---|---|
| 现场还原 | 按 trace 逐步调出每节点的输入输出与耗时，循环图的分支走向一目了然 |
| 成本异常 | Observability 的 metrics、dashboards、alerts：消耗曲线与告警 |
| 效果退化 | Evals：数据集 + evaluate 跑批出分，experiment 间对比就是哨兵 |

evals 侧两大组件：Dataset 与 Evaluator。数据集由 example 组成，每条是 inputs 字典 + 可选 outputs（reference 标签对被测函数隐藏——判官拿不到标准答案之外的提示，防作弊是设计进结构的）+ 可选 metadata；三种类型 kv（默认最通用）、llm、chat。判官四种打法：Human、Heuristic、LLM-as-judge、Pairwise。统一入口就一个函数 `evaluate`：传数据集与判官即可，Repetitions 支持多次重复取均值，每次运行存成一个 experiment——改提示词、换模型前后各跑一遍，两栏对比就是最朴素的回归报告。Agent 评估另有三层次：只看最终回答（Final Response）、看单步（Single step）、看轨迹（Trajectory）。第三层正是本篇循环图的命门：重写了几次、有没有绕圈，只有轨迹层看得见。

两个工程边界别踩：其一，SaaS 上 2024-05-22 起摄取的 trace 最多保留 400 天，之后永久删除——要长期沉淀的样本存进 dataset，轨迹沉淀和评测资产恰好是同一个容器；其二，删除只支持整个 Project，不支持自助删单条 trace——脱敏必须发生在上报之前，别指望事后抹掉一条含密钥的轨迹。

**怎么验证**。设好两个环境变量跑一遍第二节的图，控制台应能按 trace 逐节点点开输入输出；再给其中一次运行打上 Tags/Metadata，确认能在 Project 里按标注筛出来；最后把 05 篇攒的回归集搬进 dataset 跑一遍 `evaluate`，看到 experiment 出分、两次运行可对比，三问的框架答案就算验完。

## 四、部署两条路

**为什么**。图的 compile 产物就是一个 Python 对象，上线的分岔点在「谁替你管运行时」：官方托管把这层接过去，自建容器把图当普通库嵌进自己的服务。这与全仓反复出现的分界同构——09 篇的内存档与持久档之分、本地模型「Ollama 开发、vLLM 生产」的取舍，都是同一条线。没有对错，只有边界划在哪。

**怎么做**。两条路各自长这样。

LangGraph Server 路：官方定义为「创建和管理 Agent 应用的 API」，建于 assistants 概念之上（针对特定任务配置好的 agent），内置 persistence 与 task queue。拿到手的是一整套现成 API：assistants、threads、runs、cron jobs、webhooks——09 篇手接的存档与人审，在托管侧是配套；定时任务与回调不用自己排。部署内容三件套：一个或多个 graphs + persistence 数据库 + task queue，官方选型原文是 PostgreSQL 做库、Redis 做队列。graph 是 Assistant 的 blueprint，一张图可配多个 assistant，部署时自动按默认配置建好 default assistant——一套图服务多类任务的姿势。README 把这条部署线称为「为长时运行、有状态工作流量身打造的部署平台」；企业侧有 Cloud、Hybrid、Self-hosted 三种形态，需向销售获取 license key、运行 Docker 镜像时指定。原型阶段还有 LangSmith Studio 可视化试跑。

自建容器路：compile 完的图就是普通对象——塞进任意 Web 框架、打成容器、挂上现有网关与监控，就是一条完全自主的上线路径。代价是配套全自己造：threads 语义、断点续跑的存储、定时与回调、人审通道，09 篇讲的 Checkpointer 与 interrupt 得自己接进来。可观测同理：LangSmith 用 SaaS 是上报模式；要数据不出门，Self-hosted LangSmith 是 Enterprise 付费附加项——Kubernetes 安装、Terraform 覆盖 AWS/GCP/Azure，ClickHouse（traces 与 feedback 主存储）+ PostgreSQL + Redis/Valkey 加可选对象存储全套自管，Nginx 入口的 UI 是唯一必须暴露的组件。

| 维度 | 官方托管（LangGraph Server） | 自建容器 |
|---|---|---|
| 拿到什么 | assistants/threads/runs/cron jobs/webhooks 现成 API | 一个普通 HTTP 服务，图是库 |
| 状态与队列 | 内置 persistence + task queue（PostgreSQL + Redis） | 自己接 Checkpointer、自己管队列 |
| 定时与人审 | cron jobs、webhooks 配套齐全 | 自己写调度与审批流 |
| 可观测 | LangSmith SaaS 直连 | SaaS 上报，或 Enterprise 自托管全套自管 |
| 运维责任 | 厂商为主 | 全在自己 |
| 适合 | 快速上线、长时运行有状态工作流 | 数据边界硬、成本要控、有平台团队 |

分界哲学一句收拢：托管买的是「编排运行时的脏活外包」，自建买的是「边界与成本的主导权」——判断依据不是技术品味，是你的数据能不能出门、团队有没有人手接住那套存储与队列。

**怎么验证**。两条路各跑一次冒烟：托管路建一个 assistant、发一个 run，确认 thread 带状态、cron 排得上；自建路把容器拉起来打一发请求，重启容器后再打一发，确认状态还在——自建路的状态存续全看你自己接的存储，重启即丢就是 Checkpointer 没接对。

## 五、全系列收束：两条线的会合

全目录到这里收官。回望布局：[agent开发](../agent开发/01-最小可用Agent.md) 五篇是不绑框架的手造线，本目录十篇是 LangChain/LangGraph 的框架线，同一组问题、两种解法：

| 手造线（agent开发 五篇） | 框架线（agent框架 十篇） | 会合点 |
|---|---|---|
| [01 最小可用 Agent](../agent开发/01-最小可用Agent.md) | [05 从 AgentExecutor 到 LangGraph](./05-从AgentExecutor到LangGraph.md)、[07 用 LangGraph 造 Agent](./07-用LangGraph造Agent.md) | 循环不是魔法，框架把它标准化 |
| [02 ReAct 循环与工具编排](../agent开发/02-ReAct循环与工具编排.md) | [03 工具调用与 LCEL 链](./03-工具调用与LCEL链.md)、07 | 工具协议两边一致 |
| [03 记忆与状态管理](../agent开发/03-记忆与状态管理.md) | [09 持久化与人机协同](./09-持久化与人机协同.md) | 手写的 checkpoint 变成 Checkpointer |
| [04 RAG 工程大章](../agent开发/04-RAG工程大章.md) | [04 RAG 全家桶实战](./04-RAG全家桶实战.md)、本篇 | 固定管线长成决策循环 |
| [05 评测与上线](../agent开发/05-评测与上线.md) | 本篇 LangSmith 与部署 | 三问从手搓脚本变成平台能力 |

两条线的分工从来不是「入门与进阶」，而是「看骨头与用工具」：手造线逼你看清循环、状态、检索、评测的骨头，框架线告诉你这些骨头在工业实现里叫什么名字、帮你省掉哪段、又要你交出哪些控制权。读完应有的判断力是：拿到需求先数清它有几个决策点，再决定每个决策点是手搓还是交给框架——而不是「会某个框架」。这套「原理一条线、框架一条线」的对照视角，也贯穿在我在写的新书里：那边的存量项目没有框架可依赖，动态编排与批量并行都得自己搭，算同一件事的另一个现场。

## 官方源

- LangChain 文档：https://python.langchain.com
- LangChain GitHub：https://github.com/langchain-ai/langchain
- LangGraph 文档：https://langchain-ai.github.io/langgraph （已整体迁移，现居 https://docs.langchain.com/oss/python/langgraph/overview ，旧链接自动重定向）
- LangGraph GitHub：https://github.com/langchain-ai/langgraph

## 关联篇目

全系列完。回看 [agent开发/05 评测与上线](../agent开发/05-评测与上线.md)：框架给了脚手架，上线的判断纪律两边通用。

- [04 RAG 全家桶实战](./04-RAG全家桶实战.md)：组件层前情，本篇把它的固定管线长成了循环。
- [06 LangGraph 核心概念](./06-LangGraph核心概念.md)、[09 持久化与人机协同](./09-持久化与人机协同.md)：本篇那张图与那套托管的底座。

## 本篇官方来源

- LangGraph · GitHub README：https://github.com/langchain-ai/langgraph （低层编排定位、五条能力、生态与部署平台描述出于此）
- LangGraph · Agentic RAG 教程：https://docs.langchain.com/oss/python/langgraph/agentic-rag （四节点、评分 schema、条件边与组装形状出于此）
- LangSmith · 文档首页：https://docs.smith.langchain.com/ （平台定义与三大板块出于此）
- LangSmith · Tracing 概念：https://docs.smith.langchain.com/concepts/tracing （Trace/Run/Project、span 类比、Tags/Metadata/Feedback、400 天保留与删除粒度出于此）
- LangSmith · Evaluation 概念：https://docs.smith.langchain.com/concepts/evaluation （Dataset/Evaluator、evaluate 入口、评估三层次出于此）
- LangGraph Server：https://docs.langchain.com/langsmith/langgraph-server （assistants/threads/runs/cron jobs/webhooks、PostgreSQL + Redis 选型出于此）
- Self-hosted LangSmith：https://docs.langchain.com/langsmith/self-hosted （Enterprise 附加项与自托管服务清单出于此）

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
