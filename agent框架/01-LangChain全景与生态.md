# 01 LangChain 全景与生态

> 对照本篇各官方来源核实于 2026-08-28；2026-11-24 复核：官方定位已收敛为「`create_agent`：极简、高度可配置的 Agent harness」，文档站迁至 docs.langchain.com 的 OSS 板块，分层表、安装写法、demo、与 LangGraph 的分工口诀全部按现行页面重核，旧主线（LCEL 链、AgentExecutor）改写为「老项目里会见到」的迁移说明；框架迭代较快，遇不一致以官方为准。

[agent开发/01 最小可用 Agent](../agent开发/01-最小可用Agent.md) 教的是「不绑框架亲手造」，本目录反过来回答：框架替你做了什么、藏了什么。LangChain 是 AI 应用框架里知名度最高、也被误解最多的一个——「提示词模板库」「胶水代码」「链」的旧印象满天飞，而官方早已不这么定位。这篇只认官方口径，把当代定位、1.0 重构后的分层架构、它和 LangGraph / Deep Agents 的分工边界一次讲清。

## 这一篇解决什么问题

三个高频困惑，正好对应三块内容：

1. **它现在到底是什么**——2023 年出圈靠提示词模板和文档加载，如今官方总览页开篇第一句是：LangChain 提供的是 `create_agent`，一个极简、高度可配置的 agent harness。拿旧印象做选型，结论一定歪。
2. **包这么多装哪个**——`langchain`、`langchain-core`、`langchain-openai`、`langchain-classic`、`langgraph`……名字只差一个后缀。装错层要么拖回一堆用不上的依赖，要么老项目升到 1.x 之后满屏导入失败。
3. **`create_agent`、LangGraph、Deep Agents 怎么选**——官方一边把自家 agent 建在 LangGraph 之上，一边说用这些功能不需要学 LangGraph。这条边界怎么拿，需要一套判断口诀。

读完你能带走：一张 Runtime / Framework / Harness 三分法、五个转折点的演进时间线、一张分层架构表（层 / 装什么 / 什么时候装）、一套「标准循环还是自己画图」的判断口诀、一张 0.x 老写法的迁移对照，外加从安装到第一个 agent 的最小示例。

## 核心论点

- **当代定位一句话：Agent = Model + Harness**。模型只管推理；模型循环之外的一切——提示词、工具、中间件——都是 harness。LangChain 当代卖的是这个 harness（`create_agent`）加一套标准组件，「链」已经不是主角。
- **主包在 1.0 被砍到只剩五个命名空间**：`agents`、`messages`、`tools`、`chat_models`、`embeddings`。旧链、retrievers、indexing、hub 全部搬去了 `langchain-classic`。
- **中间件是 `create_agent` 的定义性特性**：六个钩子挂在 agent 循环的固定位置上，动态提示词、摘要、人审、PII 脱敏都以中间件的形态出现。
- **与 LangGraph 的分工一句话**：LangChain 管组件与 harness，LangGraph 管编排。持久化、流式、人审、时间回溯这四件事 `create_agent` 开箱即得。
- **生态位判断**：标准的模型—工具循环，`create_agent` 起步最划算；流程要自己一笔一笔画，上 LangGraph；要现成的规划、文件系统、子 agent，拿 Deep Agents。

## 一、当代定位：从「链」到 Agent harness

**为什么**要重讲定位：误解来自第一印象。2023 年它靠「组件多」出圈，大家记住的是模板、加载器和「链」——名字本身就来自 "Language" 和 "Chains"。但官方现在的口径变了，总览页开篇原话（来源：[LangChain overview](https://docs.langchain.com/oss/python/langchain/overview)，2026-11-24 复核）：

> LangChain provides create_agent: a minimal, highly configurable agent harness. Compose exactly the agent your use case needs from model, tools, prompt, and middleware.

两个词先钉死：

- **harness**：包在模型外面的那层壳。官方拆法是 **Agent = Model + Harness**——模型循环之外的一切都算它：提示词、工具、任何塑造行为的中间件。
- **`create_agent`**：LangChain 用来造 harness 的函数。从 model、tools、prompt、middleware 出发，拼出你这个场景正好需要的 agent。

定位一句话：**LangChain 标准化的是「你的业务代码」和「厂商 API」之间那层反复重写的胶水，再往上送你一个开箱的 agent 运行壳。** 对照旧印象：模板只是 harness 里的一小块；「链」在 1.0 里被唯一的 agent 抽象取代。

**只说「LangChain 是个框架」不够选型**——同一层里还有 runtime 和 harness 两种角色。官方把这一层拆成三类（来源：[Runtimes, frameworks, and harnesses](https://docs.langchain.com/oss/python/concepts/products)，2026-11-24 复核）：

| | Runtime（运行时） | Framework（框架） | Harness（成品壳） |
|---|---|---|---|
| 增值在哪 | Durable execution、Streaming、HITL、Persistence | Abstractions、Integrations | Predefined tools、Prompts、Subagents |
| 什么时候用 | 要低层控制；长时运行、有状态的工作流与 agent | 想快速起步；统一团队的搭建方式 | 要更自主的 agent；面对复杂、非确定性任务 |
| 官方举的例子 | LangGraph、Temporal、Inngest | LangChain、Vercel's AI SDK、CrewAI、OpenAI Agents SDK、Google ADK、LlamaIndex | Deep Agents SDK、Claude Agent SDK、Manus |

三层是叠起来的：框架建在运行时之上——官方原话是 LangChain 1.0 is built on top of LangGraph。所以别把三者当三选一的竞品：你调 `create_agent` 的时候，底下已经在跑 LangGraph。

落到「我该用哪个」，官方给了三张清单（同上来源）：

| 选它 | 当你 |
|---|---|
| **LangChain（`create_agent`）** | 想快速搭 agent 和自主应用；需要模型、工具、agent 循环的标准抽象；要易用但保留灵活性；做的是没有复杂编排需求的直白 agent 应用 |
| **LangGraph** | 要对 agent 编排做细粒度的低层控制；长时运行、有状态的 agent 需要 durable execution；复杂工作流要把确定性步骤和 agentic 步骤混在一起；需要生产级的 agent 部署基础设施 |
| **Deep Agents** | agent 要长时间运行；要处理复杂的多步任务；想直接用预置工具（文件系统操作、bash 执行、自动化的上下文工程）；想直接用预置的提示词和子 agent |

Deep Agents 有两种拿法：不想管基础设施，用 Managed Deep Agents；想自己托管，用 Deep Agents SDK，或者跑一个自定义的 Agent Server。

**怎么做**：先用一句话给自己定性——「我要的是标准的模型—工具循环，还是一条我自己设计的流程？」前者走 `create_agent`，后者走 LangGraph。别一上来就掏 LangGraph。

**怎么验证**：打开官方总览页读第一句，再往下看它的四个 Core benefits——标准模型接口、高度可配置的 harness、建在 LangGraph 之上、用 LangSmith 调试。「提示词模板库」对不上其中任何一条。

## 二、它为什么长成这样：五个转折点

**为什么**要讲历史：分层表里那些「奇怪」的设计——主包为什么这么薄、旧链为什么搬走、agent 为什么建在图上——全是历史决策的结果。官方哲学页给了一条完整时间线（来源：[Philosophy](https://docs.langchain.com/oss/python/langchain/philosophy)，2026-11-24 复核），挑对选型有影响的五个：

| 时间 | 发生了什么 | 留下的后果 |
|---|---|---|
| 2022-10-24 | v0.0.1 发布，两大件：LLM 抽象 +「Chains」（预设好的计算步骤，比如 RAG 的先检索后生成） | 「链」是它的出身，也是旧印象的来源 |
| 2022-12 → 2023-03 | 先是通用 agent：让模型生成代表工具调用的 JSON，再解析这段 JSON；OpenAI 发布 function calling 后，改用它作为工具调用的首选方式 | 「模型出意图、程序去执行」从解析文本变成读结构化字段——03 篇的 `tool_calls` 是这条线的终点 |
| 2024-02 → 2024-06 | LangGraph 作为开源库发布，补上低层编排层（streaming、durable execution、短期记忆、human-in-the-loop）；集成超过 700 个，全部从核心包拆出——核心集成各自成独立包，其余进 `langchain-community` | 今天「用哪家装哪家」的由来 |
| 2024-10 | LangGraph 成为「多于一次 LLM 调用的 AI 应用」的首选；LangChain 里大多数链和 agent 被标记弃用，并附迁往 LangGraph 的指南 | 「链」退场的起点 |
| 2025-10-20 | v1.0.0，两件大事：`langchain` 里所有链和 agent 重写，只留一个高层抽象——建在 LangGraph 上的 agent 抽象；定下标准的消息内容格式 | 今天的 `create_agent` 与 `content_blocks` |

之后还有一条：2026-03-15，Deep Agents 作为开源 agent harness 发布，建在 LangGraph 之上，带来内置规划工具、带可插拔后端的虚拟文件系统（in-memory、disk、LangGraph store、sandboxes）和子 agent 生成。

这条线里有两个细节容易读歪：

- **1.0 的 agent 抽象不是新发明**。它原本就创建在 LangGraph 里，1.0 只是把它搬到了 LangChain。
- **不想升级的老项目有出口**。官方让你继续用旧链、旧 agent 的办法是装 `langchain-classic`——同时官方的建议是：还是升级。

**怎么验证**：拿依赖树对一遍时间线。`requirements` 里还锁着 0.3.x，说明你停在 2024-10 之前的世界；出现了 `langchain-classic`，说明有人升到了 1.x，但留着旧代码没迁。

## 三、分层架构：一张表认清装什么

定位认清了，落到手上第一件事是装包。**为什么**值得单开一节：装错层是有真实代价的——把用不上的集成拖进依赖树只是小事，真正的坑是升到 1.x 之后老导入路径整个失效。

| 层 | 包 | 装什么 | 什么时候装 |
|---|---|---|---|
| 抽象底座 | `langchain-core` | 消息、工具、聊天模型、embedding 的核心类型；`langchain.messages` 与 `langchain.tools` 就是从它 re-export 出来的 | 不单独装，随主包与 provider 包连带进来；只有自己写组件对接时才直接依赖它 |
| 主包 | `langchain` | 1.0 之后只剩五个命名空间（见下表） | 要 `create_agent` 就装它 |
| 厂商集成 | `langchain-openai`、`langchain-anthropic` 等 provider 包 | 单一 provider 的模型接入；官方口径是 independent provider packages，各有独立的版本与依赖管理 | 用哪家装哪家 |
| 编排 / 运行时 | `langgraph` | low-level orchestration framework：自己画节点与边；durable execution、streaming、HITL、persistence | `create_agent` 的标准循环不够用、流程要自己画时才直接用 |
| 社区集成 | `langchain-community` | 社区维护的第三方集成 | 只有小众集成需求才装；注意主包不再转发它 |
| 旧代码安置 | `langchain-classic` | 旧链（`LLMChain`、`ConversationChain` 等）、retrievers、indexing API、hub、`CacheBackedEmbeddings` 这类 embedding 辅助、community 的 re-export | 只有维护 0.x 老项目、暂时不升级时才装 |
| 观测 | LangSmith | trace、debug、evaluate；LangSmith Engine 监控 trace、发现问题、提议修复 | 开发期就开，别等出了问题才找 |

主包那五个命名空间是 1.0 精简后的全貌（来源：[LangChain v1 migration guide](https://docs.langchain.com/oss/python/migrate/langchain-v1)，2026-11-24 复核）：

| 模块 | 里面有什么 | 备注 |
|---|---|---|
| `langchain.agents` | `create_agent`、`AgentState` | 核心 agent 创建功能 |
| `langchain.messages` | 消息类型、content blocks、`trim_messages` | 从 `langchain-core` re-export |
| `langchain.tools` | `@tool`、`BaseTool`、injection helpers | 从 `langchain-core` re-export |
| `langchain.chat_models` | `init_chat_model`、`BaseChatModel` | 统一的模型初始化 |
| `langchain.embeddings` | `init_embeddings`、`Embeddings` | Embedding 模型 |

![LangChain 生态分层：主包在顶、partner 一排与 community 居中、langchain-core 托底，右侧 LangGraph 平级管编排](../assets/langchain-ecosystem.png)

图解：从下往上读——core 是抽象底座，provider 与 community 是两档集成层，主包在其上组装 agent；LangGraph 与这套组件堆栈平级，专门管编排。图里没画的是 1.0 新增的旁支 `langchain-classic`：它不参与新项目的分层，只收容旧代码。选型时用哪家装哪家 provider，别默认全量。

和 1.0 之前的分层口径相比，这张表有三处不同：

- **主包那一行**。旧写法是「链、agent、检索策略等『应用的认知架构』」。现在链不在了，检索策略也不在主包了，只剩上面五个命名空间。
- **langserve 那一行去掉了**。旧口径把它列为部署层：把链发布为 REST API。本轮复核的安装、总览、迁移三个页面都没再提它，现行文档里部署一栏的落点是 Agent Server；langserve 的状态以官方为准。旧口径里的 LangGraph Platform 同理——本轮页面里的名字是 Agent Server。
- **多了一行 `langchain-classic`**。这是 1.0 之后老项目最该知道的一个包。

**主包瘦身不等于组件变少**。官方组件架构页把 LangChain 的组件分成七类（来源：[Component architecture](https://docs.langchain.com/oss/python/langchain/component-architecture)，2026-11-24 复核）：

| 类别 | 干什么 | 关键组件 | 典型场景 |
|---|---|---|---|
| Models | 推理与生成 | Chat models、LLMs、Embedding models | 文本生成、推理、语义理解 |
| Tools | 外部能力 | API、数据库等 | 联网搜索、取数、计算 |
| Agents | 编排与推理 | ReAct agents、tool calling agents | 非确定性工作流、决策 |
| Memory | 保留上下文 | 消息历史、自定义 state | 对话、有状态交互 |
| Retrievers | 取信息 | 向量 retriever、web retriever | RAG、知识库检索 |
| Document processing | 数据摄入 | Loaders、splitters、transformers | PDF 处理、网页抓取 |
| Vector Stores | 语义搜索 | Chroma、Pinecone、FAISS | 相似度搜索、embedding 存储 |

一个值得注意的细节：前四类（Models、Tools、Agents、Memory）在官方页面里链到的是 `langchain` 主文档，后三类（Retrievers、Document processing、Vector Stores）链到的是 integrations 文档。这和主包瘦身的方向一致——主包只留搭 agent 必需的积木，检索类组件去集成包里找。

官方还把这七类串成五层：输入处理（加载、切分、得到 Document）→ embedding 与存储（转向量、入库）→ 检索（按查询取向量）→ 生成（模型调工具，结果回模型）→ 编排（agent 调度模型、工具、检索与记忆）。

版本事实，都是选型用得上的硬信息。本轮复核确认的：

- 最低 Python 版本 3.10+；
- 迁移到 v1 要求 `langchain>=1.0.0`、`langchain-core>=1.0.0`；
- 官方文档里出现的几个版本门槛：读模型的 profile 数据要 `langchain>=1.1`，结构化输出的 `strict` 参数要 `langchain>=1.2`，工具里读 `runtime.execution_info` 与 `runtime.server_info` 要 `deepagents>=0.5.0` 或 `langgraph>=1.1.5`。

沿用 2026-08-28 的 PyPI 记录、本轮未重新取快照的：当时最新稳定版 1.3.18，MIT 协议，要求 Python <4.0。最新版本号以 [PyPI](https://pypi.org/project/langchain/) 为准。

一处日期出入：PyPI 上看到的发布日是 2025-10-18，官方哲学页的时间线写的是 **2025-10-20**。以官方为准。

一个容易翻车的点：**查文档先认代际**。v0.3 那代旧文档站已整体下线，旧链接永久重定向到新文档站（docs.langchain.com 的 OSS 板块）。现在官方文档分两处：教程与概念在 `docs.langchain.com`，API 参考在 `reference.langchain.com`。搜到的教程里出现 `AgentExecutor`、`LLMChain`、`create_react_agent`，基本可以判定是 1.0 之前的内容。

**怎么做**：选型心法一句话——用哪家直接装对应的 provider 包，别默认全量。

**怎么验证**：装完跑 `pip list | grep langchain`，看连带装上了哪些包；再跑 `pip show langchain` 看 `Requires`——底座和 `langgraph` 是不是被连带进来的，一眼看清。

## 四、安装写法：按项目的管理方式选

官方现在同时给了几种装法（来源：[Install LangChain](https://docs.langchain.com/oss/python/langchain/install) 与 [Quickstart](https://docs.langchain.com/oss/python/langchain/quickstart)，2026-11-24 复核）：

| 场景 | 命令 |
|---|---|
| 只装主包（pip） | `pip install -U langchain` |
| 只装主包（uv） | `uv add langchain` |
| 装 provider 包（pip） | `pip install -U langchain-openai`、`pip install -U langchain-anthropic` |
| 装 provider 包（uv） | `uv add langchain-openai`、`uv add langchain-anthropic` |
| 主包加 provider 一条命令 | `pip install -qU langchain "langchain[openai]"`、`pip install -U "langchain[anthropic]"`；uv 写 `uv add "langchain[openai]"` |
| 从零起一个 uv 项目 | `uv python pin 3.11` → `uv init` → `uv add langchain` → `uv sync` |
| 用 venv | `python3.11 -m venv .venv` → `source .venv/bin/activate`（Windows：`.venv\Scripts\activate`）→ `pip install -U langchain` |

四个细节：

- **Python 版本两处口径不完全一致**：安装页与迁移指南写 3.10+，Quickstart 的注释写 3.11+、示例钉的也是 3.11。下限按安装页的 3.10 算，拿不准就用 3.11，以官方为准。
- **provider 包是独立包**。官方集成面是「数百个 LLM、数千个其他集成」，全部住在 independent provider packages 里。主包装完只是有了 harness，模型还得再装一个 provider 包。
- **密钥别写进代码库**。官方 Quickstart 的要求是：不要凭空编造、不要硬编码、不要提交 API key。放 shell 或 `.env`；要读 `.env` 用 `python-dotenv` 的 `load_dotenv()`。
- **版本钉死**。Quickstart 建议：项目已经钉版本的话，钉当前稳定版，别跟着浮动的 `latest` 标签走。

各 provider 的密钥环境变量（Quickstart 列出的）：

| provider | 环境变量 |
|---|---|
| OpenAI | `OPENAI_API_KEY` |
| Google Gemini | `GOOGLE_API_KEY` |
| Claude（Anthropic） | `ANTHROPIC_API_KEY` |
| OpenRouter | `OPENROUTER_API_KEY` |
| Fireworks | `FIREWORKS_API_KEY` |
| Baseten | `BASETEN_API_KEY` |
| Ollama | `OLLAMA_API_KEY`（本地要求 Ollama 在运行；云端推理用 Ollama 的 API key） |
| Azure | `AZURE_OPENAI_API_KEY`、`AZURE_OPENAI_ENDPOINT`、`AZURE_OPENAI_DEPLOYMENT_NAME` |
| AWS Bedrock | `AWS_ACCESS_KEY_ID`、`AWS_SECRET_ACCESS_KEY`、`AWS_REGION` |
| HuggingFace | `HUGGINGFACEHUB_API_TOKEN` |

走 LangSmith LLM Gateway 的话，流量经由 LangSmith 路由到各 provider，用网关的 key 当 API key。

顺带一个对本书读者很实用的点：官方提供了两个文档 MCP server，可以挂给你的编码助手，让它查最新的 LangChain 文档与 API 参考——`docs-langchain`（`https://docs.langchain.com/mcp`）与 `reference-langchain`（`https://reference.langchain.com/mcp`）。Claude Code 用 `claude mcp add --transport http` 逐个加；Codex CLI 用 `codex mcp add`。官方特意叮嘱：别自己编 MCP 地址。接法细节见 [Claude Code 的 MCP 篇](../claude-code/06-MCP.md)。

## 五、demo：从安装到第一个 agent

判断讲完了，上手跑一遍。**为什么**选这个形状：官方总览页的示例就是最小可用的 agent——一个模型字符串、一个工具函数、一句系统提示词。

先装包装 key：

```bash
pip install -qU langchain "langchain[openai]"
export OPENAI_API_KEY="your-api-key"
```

第一个 agent（代码逐字取自官方总览页，2026-11-24 复核）：

```python
# pip install -qU langchain "langchain[openai]"
from langchain.agents import create_agent

def get_weather(city: str) -> str:
    """Get weather for a given city."""
    return f"It's always sunny in {city}!"

agent = create_agent(
    model="openai:gpt-6.1-sol",
    tools=[get_weather],
    system_prompt="You are a helpful assistant",
)

result = agent.invoke(
    {"messages": [{"role": "user", "content": "What's the weather in San Francisco?"}]}
)
print(result["messages"][-1].content_blocks)
```

这十几行里有四件事值得看清：

- `model` 吃的是 `"厂商:模型"` 字符串；
- `get_weather` 是带类型注解和 docstring 的**普通函数**——官方示例没有加 `@tool`，要改工具名、描述、参数 schema 时才需要它（03 篇展开）；
- 输入是 `{"messages": [...]}`，不是一段字符串；
- 输出从状态的 `messages` 里取最后一条，读 `content_blocks`。

> 预期效果：打印模型对这句问题的回复内容块。agent 收到任务后自行决定是否调用 `get_weather`，工具结果回填进循环再作答——这就是 harness 在替你管那个循环。

换厂商只换 `model` 字符串和安装的 provider 包（均出自官方总览页）：

| `model` 字符串 | 安装 |
|---|---|
| `openai:gpt-6.1-sol` | `pip install -qU langchain "langchain[openai]"` |
| `google_genai:gemini-2.5-flash-lite` | `pip install -qU langchain "langchain[google-genai]"` |
| `claude-sonnet-4-6` | `pip install -qU langchain "langchain[anthropic]"` |
| `openrouter:anthropic/claude-sonnet-4-6` | `pip install -qU langchain langchain-openrouter` |
| `ollama:devstral-2` | `pip install -qU langchain langchain-ollama` |
| `bedrock_converse:us.anthropic.claude-sonnet-4-6` | `pip install -qU langchain langchain-aws` |
| `huggingface:microsoft/Phi-3-mini-4k-instruct` | `pip install -qU langchain "langchain[huggingface]"` |
| `fireworks:accounts/fireworks/models/qwen3p5-397b-a17b` | `pip install -qU langchain langchain-fireworks` |
| `baseten:zai-org/GLM-5.2` | `pip install -qU langchain langchain-baseten` |

两个例外记一下：

- **Azure 要多一步**。先用 `init_chat_model` 传入部署名，再把模型对象交给 `create_agent`：

```python
# pip install -qU langchain "langchain[openai]"
import os
from langchain.agents import create_agent
from langchain.chat_models import init_chat_model

model = init_chat_model(
    "azure_openai:gpt-6.1-sol",
    azure_deployment=os.environ["AZURE_OPENAI_DEPLOYMENT_NAME"],
)
agent = create_agent(
    model=model,
    tools=[get_weather],
    system_prompt="You are a helpful assistant",
)
```

- **Bedrock 的模型名带区域**。官方示例用的是 US 跨区推理 profile（`us.anthropic.claude-sonnet-4-6`），全球路由换成 `global.anthropic.claude-sonnet-4-6`。

第二级，在最小 agent 上加两样生产里最常见的东西——摘要中间件和会话持久化（写法取自官方迁移指南与短期记忆页，2026-11-24 复核）：

```python
# harness_plus.py —— 摘要中间件 + checkpointer
from langchain.agents import create_agent
from langchain.agents.middleware import SummarizationMiddleware
from langgraph.checkpoint.memory import InMemorySaver

def get_weather(city: str) -> str:
    """Get weather for a given city."""
    return f"It's always sunny in {city}!"

agent = create_agent(
    model="openai:gpt-6.1-sol",
    tools=[get_weather],
    system_prompt="You are a helpful assistant",
    middleware=[
        SummarizationMiddleware(
            model="openai:gpt-6.1-sol",
            trigger={"tokens": 500},
        )
    ],
    checkpointer=InMemorySaver(),
)

thread_config = {"configurable": {"thread_id": "1"}}
result = agent.invoke(
    {"messages": [{"role": "user", "content": "What's the weather in San Francisco?"}]},
    thread_config,
)
print(result["messages"][-1].content_blocks)
```

> 预期效果：回复和第一个例子一样；区别在内部——对话超过 500 token 触发摘要，同一个 `thread_id` 的第二次 invoke 能接上前文。把问题换成「我刚才问了什么」，同一个 `thread_config` 再问一遍，就能看到它记得。

`InMemorySaver` 只适合开发。生产换数据库-backed 的 checkpointer（官方示例）：

```bash
pip install -U langgraph-checkpoint-postgres "psycopg[binary]"
```

```python
from langchain.agents import create_agent
from langgraph.checkpoint.postgres import PostgresSaver

DB_URI = "postgresql://postgres:postgres@localhost:5432/postgres?sslmode=disable"
with PostgresSaver.from_conn_string(DB_URI) as checkpointer:
    checkpointer.setup()  # auto create tables in PostgreSQL
    agent = create_agent(
        "gpt-6.1-sol",
        tools=[get_weather],
        checkpointer=checkpointer,
    )
```

`langgraph-checkpoint-postgres` 默认装的 `psycopg` 不带 extras，官方建议大多数人加上 `psycopg[binary]`。SQLite、Postgres、Azure Cosmos DB 等其它 checkpointer 以官方持久化文档为准。

**怎么做**：先把第一个 agent 跑通确认环境，再把 `tools` 换成一个真函数、把 `get_weather` 的函数体加一行 print，观察它是否在你预期的那一步被调用。

**怎么验证**：报 authentication 错先查 `OPENAI_API_KEY`——那是环境问题，不是框架问题。要看每一步的输入输出，设 `LANGSMITH_TRACING=true` 并配好 LangSmith 的 API key，每次模型调用、工具调用、状态迁移都能在 trace 里看到（[16 篇](./16-LangSmith观测与评测.md)展开）。

## 六、harness 里有什么：中间件与标准内容块

### 中间件：六个钩子

**为什么**中间件是 `create_agent` 的定义性特性：好 agent 需要上下文工程——在正确的时机把正确的信息送给模型。提示词要随状态变、历史太长要摘要、敏感工具要人审、输入要脱敏。这些都不是「再写一个 agent」能解决的，而是挂在同一个循环上的可组合部件。自己写中间件，就是在 `AgentMiddleware` 的子类上实现任意几个钩子（来源：[What's new in LangChain v1](https://docs.langchain.com/oss/python/releases/langchain-v1)，2026-11-24 复核）：

| 钩子 | 什么时候跑 | 官方列的用途 |
|---|---|---|
| `before_agent` | 调用 agent 之前 | 加载记忆、校验输入 |
| `before_model` | 每次调用 LLM 之前 | 更新提示词、裁剪消息 |
| `wrap_model_call` | 包住每次 LLM 调用 | 拦截并修改请求 / 响应 |
| `wrap_tool_call` | 包住每次工具调用 | 拦截并修改工具执行 |
| `after_model` | 每次 LLM 响应之后 | 校验输出、加护栏 |
| `after_agent` | agent 完成之后 | 保存结果、清理 |

常见模式官方已经做成三件预置中间件：`PIIMiddleware`（送进模型之前脱敏）、`SummarizationMiddleware`（历史太长时压缩）、`HumanInTheLoopMiddleware`（敏感工具调用要审批）。几个部件挂到一个 agent 上长这样（官方示例原样，`read_email` / `send_email` 换成你自己的工具）：

```python
from langchain.agents import create_agent
from langchain.agents.middleware import (
    PIIMiddleware,
    SummarizationMiddleware,
    HumanInTheLoopMiddleware
)

agent = create_agent(
    model="claude-sonnet-4-6",
    tools=[read_email, send_email],
    middleware=[
        PIIMiddleware("email", strategy="redact", apply_to_input=True),
        PIIMiddleware(
            "phone_number",
            detector=(
                r"(?:\+?\d{1,3}[\s.-]?)?"
                r"(?:\(?\d{2,4}\)?[\s.-]?)?"
                r"\d{3,4}[\s.-]?\d{4}"
            ),
            strategy="block"
        ),
        SummarizationMiddleware(
            model="claude-sonnet-4-6",
            trigger={"tokens": 500}
        ),
        HumanInTheLoopMiddleware(
            interrupt_on={
                "send_email": {
                    "allowed_decisions": ["approve", "edit", "reject"]
                }
            }
        ),
    ]
)
```

四行配置四种策略：邮箱脱敏（`strategy="redact"`）、电话号码直接拦（`strategy="block"`，`detector` 传正则）、历史到 500 token 压缩、发邮件之前必须有人批准、修改或拒绝。

自己写一个也不难。动态提示词是最典型的一种——提示词按运行时上下文变（来源：迁移指南，2026-11-24 复核）：

```python
from dataclasses import dataclass

from langchain.agents import create_agent
from langchain.agents.middleware import dynamic_prompt, ModelRequest
from langgraph.runtime import Runtime


@dataclass
class Context:
    user_role: str = "user"

@dynamic_prompt
def dynamic_prompt(request: ModelRequest) -> str:
    user_role = request.runtime.context.user_role
    base_prompt = "You are a helpful assistant."

    if user_role == "expert":
        prompt = (
            f"{base_prompt} Provide detailed technical responses."
        )
    elif user_role == "beginner":
        prompt = (
            f"{base_prompt} Explain concepts simply and avoid jargon."
        )
    else:
        prompt = base_prompt

    return prompt

agent = create_agent(
    model="gpt-5.5",
    tools=tools,
    middleware=[dynamic_prompt],
    context_schema=Context
)

# Use with context
agent.invoke(
    {"messages": [{"role": "user", "content": "Explain async programming"}]},
    context=Context(user_role="expert")
)
```

读法：`context_schema=Context` 声明这个 agent 读哪类上下文，`invoke` 的 `context=` 传入本次的值，中间件里用 `request.runtime.context` 取。中间件的全貌留给 [12 篇](./12-Agent与中间件.md)，这里只要认出形状：**凡是「随情况变」的行为，都往中间件里放，别改循环。**

### 标准内容块：读输出的新口径

**为什么**：模型 API 的输出早就不是一个字符串了——推理块、引用、服务端工具调用都塞在回复里，各家形状还不一样。1.0 的第二个核心改进，就是给这些内容定一个跨 provider 的标准格式。

**怎么做**：读 `AIMessage` 上的 `content_blocks` 属性，按 `type` 分派（官方示例，用的是 Anthropic 模型）：

```python
from langchain_anthropic import ChatAnthropic

model = ChatAnthropic(model="claude-sonnet-4-6")
response = model.invoke("What's the capital of France?")

# Unified access to content blocks
for block in response.content_blocks:
    if block["type"] == "reasoning":
        print(f"Model reasoning: {block['reasoning']}")
    elif block["type"] == "text":
        print(f"Response: {block['text']}")
    elif block["type"] == "tool_call":
        print(f"Tool call: {block['name']}({block['args']})")
```

官方列的三个好处：provider 无关（推理轨迹、引用、内置工具用同一套 API 读）、类型安全（所有内容块类型都有完整类型注解）、向后兼容（标准内容按需加载，不带来破坏性变更）。

**边界**：迁移指南的口径是「优先 `message.content_blocks`，已有的 `message.content` 仍然有效」。但 content blocks 目前只在五个集成里可用——`langchain-anthropic`、`langchain-aws`、`langchain-openai`、`langchain-google-genai`、`langchain-ollama`，官方说其余 provider 会逐步铺开。用别的 provider，读取方式以官方为准。

## 七、老项目里会见到：LCEL 与 AgentExecutor 的现状

**为什么**要单独交代：你接手的项目大概率不是 1.0 之后写的。两个高频旧物，先给结论，再给迁移表。

**LCEL**（LangChain Expression Language，用竖线 `|` 把 Runnable 串起来的写法）：

- **协议仍在 core**。`|` 所依赖的 Runnable 协议是 `langchain-core` 的一部分——`RunnableConfig` 至今在 core 的 runnables 模块里；1.0 迁移指南的搬迁清单里也没有它。
- **已不在主线**。被搬走的是链类（`LLMChain`、`ConversationChain` 等）；1.0 发布说明列的三项核心改进是 `create_agent`、标准内容块、精简命名空间，没有 LCEL；哲学页写明 2024-10 起「多于一次模型调用」的首选是 LangGraph，2025-10 所有链被唯一的高层抽象取代。
- **结论**：`prompt` → `model` → `parser` 这种单向短链，新代码里写它不算违禁，以官方 API 参考为准；但别再把它当 LangChain 的主线去学。新项目拿什么替代，03 篇给了一张表。

**AgentExecutor**（0.x 时代的 agent 运行时）：

- 上一轮核查（2026-08-28）时，v0.3 那代文档的 Agents 概念页就把它标成了 legacy：逐步淘汰，转向 LangGraph 里更灵活的方案。
- 1.0 之后，主包里所有 agent 被唯一的 agent 抽象（`create_agent`）取代；按迁移指南的口径，旧 agent 归入已弃用功能，留在 `langchain-classic`。
- **结论**：见到它就当「待迁移」信号。它在 `langchain-classic` 里的确切导入路径以其 API 参考为准；完整的迁移路径见 [05 篇](./05-从AgentExecutor到LangGraph.md)。

0.x 老写法与现行写法的对照（来源：迁移指南，2026-11-24 复核）：

| 旧写法 | 现状 | 怎么办 |
|---|---|---|
| `from langchain.chains import LLMChain`（及 `ConversationChain` 等旧链） | 已迁出主包 | 装了 `langchain-classic` 后改 `from langchain_classic.chains import ...`；或迁到 `create_agent` |
| `langchain.retrievers`、`langchain.indexes`、`from langchain import hub` | 同上 | 改 `langchain_classic.retrievers` / `langchain_classic.indexes` / `from langchain_classic import hub` |
| 依赖主包转发的 `langchain-community` 集成、`CacheBackedEmbeddings` 等 embedding 辅助 | 主包不再转发 | 直接装 `langchain-community` 或对应的 provider 包 |
| `from langgraph.prebuilt import create_react_agent` | 推荐入口换成 `langchain.agents.create_agent` | 改导入；`prompt=` 改 `system_prompt=`；`prompt=SystemMessage(...)` 改成传字符串 |
| `pre_model_hook=`、`post_model_hook=`、`state_modifier=` | 改成中间件 | `before_model`、`after_model`、`@wrap_model_call`、`@wrap_tool_call`；动态提示词用 `@dynamic_prompt`；工具审批用 `HumanInTheLoopMiddleware(interrupt_on={...})` |
| Pydantic 模型 / dataclass 做自定义 state | 只支持 `TypedDict` | 继承 `langchain.agents.AgentState`；需要校验就放在中间件钩子里 |
| 把绑过工具的模型传给 `create_agent` | 不再支持 | 工具走 `tools=`，模型传未绑定的模型或字符串 |
| 靠 `config["configurable"]` 传静态上下文 | 改成 `context=` | `invoke` / `stream` 传 `context=`，`create_agent` 上声明 `context_schema=` |
| 流式事件按节点名 `"agent"` 过滤 | 节点名改成 `"model"` | 改过滤条件 |
| `response_format=("please generate ...", Schema)` | 提示词式的结构化输出已移除 | 用 `ToolStrategy` / `ProviderStrategy`（02 篇） |
| 依赖 `langgraph.prebuilt` 的 agent state 辅助类 | 已弃用 | 改用 `langchain.agents.AgentState` |
| 工具的错误处理写在工具上 | 挪到了中间件 | `wrap_tool_call`（03 篇） |
| `InjectedState`、`InjectedStore`、`get_runtime()`、`InjectedToolCallId` | 旧注入写法 | 统一换成 `ToolRuntime` 参数（03 篇） |

迁移指南自己给的排查清单：在代码库里搜 `create_react_agent`、`pre_model_hook`、`post_model_hook`、`state_modifier`、来自 `langgraph.prebuilt` 的导入，以及 `langchain.chains`、`langchain.retrievers`、`langchain.indexes`、`langchain.hub` 这些旧模块；没法自动迁移的，先标记出来。要装旧包：`pip install langchain-classic` 或 `uv add langchain-classic`。

## 八、与 LangGraph 的分工：标准循环，还是自己画图

上一节的表里，`langgraph` 单占一行——什么时候轮到它出场？**为什么**两者要分开讲：它们不是竞争关系，是叠层关系。

先纠正一个旧判断。早先的口诀是「单向流水用链，要回头用图」，配三问：流程会回头、状态要跨会话恢复、要中途等人拍板——有一个「是」就上 LangGraph。**前半句里的「链」已经不是默认选项，后半句现在也不成立**：`create_agent` 建在 LangGraph 之上，官方写明你自动获得四样东西——

- **Persistence**：靠内置的 checkpointing，对话自动跨会话保留；
- **Streaming**：实时流出 token、工具调用、推理轨迹；
- **Human-in-the-loop**：敏感动作之前暂停，等人批准；
- **Time travel**：把对话回退到任意一点，探索别的路径和提示词。

官方紧跟着补了一句：用这些功能不需要学 LangGraph，它们开箱即得。所以「要回头」本身不是上 LangGraph 的理由——标准的回头（模型选工具 → 执行 → 结果回模型）`create_agent` 已经封好。

新口诀：**单向流水直接调模型；要回头，先用 `create_agent`；回路的形状要自己定，才上 LangGraph。** 落地成三问：

| 三问 | 答案 | 去哪 |
|---|---|---|
| 流程是不是「模型选工具 → 执行 → 结果回模型 → 直到模型不再调工具」这个标准循环？ | 是 | `create_agent`。官方对它的描述就是这条基础循环 |
| 要不要持久化、流式、人审、时间回溯？ | 要 | 还是 `create_agent`：加 `checkpointer` 和中间件即可 |
| 回路的形状要自己定吗——确定性步骤与 agentic 步骤按你画的图混排、要自己控制节点与边？ | 是 | LangGraph。这是官方给 LangGraph 列的用途之一 |

读法：前两问答「是」都还停在 `create_agent`；只有第三问答「是」才上 LangGraph。别为了「显得高级」上图。

一个容易被忽略的细节：说「不需要学 LangGraph」，指的是不用学它的图 API。会话持久化要的 `InMemorySaver`（以及生产环境的 `PostgresSaver`）是从 `langgraph.checkpoint` 导入的——你会碰到 `langgraph` 这个包名，但只是取一个类。

**怎么做**：新需求先过三问。过完还想不好，再按确定性成分占比定——流程大体确定、只有个别步骤交给模型判断，官方说的 combining deterministic and agentic workflows 正是 LangGraph 的活。

**怎么验证**：拿三问套你手头的真实需求，把答案写下来；再复核一遍官方口径——任意一个 `create_agent` 造出来的 agent 内部都跑在 LangGraph 上，这是「叠层而非二选一」的最直接实证。

## 九、什么时候用、什么时候别用

| 场景 | 用 | 别用 | 理由 |
|---|---|---|---|
| 标准的模型—工具循环 | `create_agent` | 直接上 LangGraph | 官方写明：用这些功能不需要学 LangGraph |
| 要改提示词、加护栏、控制工具可见性、按情况换模型 | `create_agent` + 中间件 | 改源码、自己再包一层循环 | 六个钩子就是为这些留的 |
| 要会话记忆、人审、流式 | `create_agent` + `checkpointer` / 中间件 | 自己写状态管理 | 持久化、流式、人审、时间回溯开箱即得 |
| 确定性步骤与 agentic 步骤要按自己画的图混排 | LangGraph | 硬塞进 `create_agent` | 这是官方给 LangGraph 列的用途 |
| 要现成的规划、文件系统、子 agent | Deep Agents | 自己在 `create_agent` 上重造 | harness 层的增值就是预置工具、提示词、子 agent |
| 只做一次模型调用（分类、抽取、翻译） | `init_chat_model(...).invoke()` | 上 agent | 没有工具循环，harness 用不上；官方也把「独立调用模型」列为正当用法 |
| 0.x 老项目暂时不能动 | `langchain-classic` | 强行改 | 官方给的出口；但官方建议你升级 |

## 十、生态位判断：三类项目画像

装什么层、何时上图都有答案了，最后一问是框架整体要占多大位置。**为什么**要谈画像：框架选型最忌一刀切。全家桶不是原罪，手造也不是勋章，关键是你的项目长什么样：

| 项目画像 | 特征 | LangChain 怎么用 | 判断要点 |
|---|---|---|---|
| 原型与 Demo | 验证想法能不能成，一周内要见东西 | `create_agent` 起步，provider 包随手换模型，LangSmith 看行为 | 别在架构上花时间，快就是价值 |
| 中小产品 | 几个 AI 功能点，以标准的模型—工具循环为主 | `create_agent` 作 harness，中间件按需加（摘要、人审、脱敏） | 按模块渐进引入，不必一步到位 |
| 重度定制生产系统 | 流程本身是核心竞争力，每一步要精细控制 | 组件层照用（chat model、embeddings、vectorstore、retriever——后三件是 RAG 三件套，[04 篇](./04-RAG全家桶实战.md)的主角），编排交给 LangGraph 自己画 | harness 越厚越碍事：取组件，自己画图 |

第三类就是 [agent开发/01 最小可用 Agent](../agent开发/01-最小可用Agent.md) 的手造视角：造过一遍再看框架，才知道它替你做了什么、藏了什么——组件层直接拿来用，省下的正是当初手写最烦的那段胶水。

三件官方产品各自的内置能力，官方给了一张对照表（来源：Runtimes, frameworks, and harnesses，2026-11-24 复核；格子里是各家的实现名）：

| 能力 | LangGraph | LangChain | Deep Agents |
|---|---|---|---|
| 短期记忆 | 短期记忆 | 短期记忆 | `StateBackend` |
| 长期记忆 | 长期记忆 | 长期记忆 | 长期记忆 |
| Skills | — | 多 agent skills | Skills |
| 子 agent | Subgraphs | 多 agent 子 agent | 子 agent |
| Human-in-the-loop | Interrupts | Human-in-the-loop 中间件 | `interrupt_on` 参数 |
| 流式 | Streaming | Agent Streaming | Streaming |

这张表说明一件事：三件产品都能做记忆、子 agent、人审、流式，差别在你从哪一层接入。LangChain 一栏里没有一项要求你先学会画图——这也是「中小产品直接用 `create_agent`」的底气。

**官方卖点不等于你的选型理由**。总览页列的四个 Core benefits——标准模型接口、高度可配置的 harness、建在 LangGraph 之上、用 LangSmith 调试——服务的主要是前两类项目。第三类真正用得上的是组件层：抽象可以单独取用，不必接受整个 harness。按画像对号入座。

**怎么做**：给项目定性时只答一题——你的核心竞争力是「想法验证得快」还是「流程控制得准」？前者吃 harness 的红利，后者吃组件层的红利。

**怎么验证**：一个土办法——假设把 `langchain` 从依赖里删掉，你的代码要重写多少？只需要重写模型调用、模板拼装这类胶水，说明组件用对了；业务逻辑长在框架的类和基类上，说明耦合深了，重度定制场景该往组件层收缩。

## 踩坑清单

| 症状 | 原因 | 解法 |
|---|---|---|
| 升到 `langchain` 1.x 后，`from langchain.chains import LLMChain`、`from langchain import hub` 这类导入失败 | 1.0 精简命名空间：旧链、retrievers、indexing、hub 等搬去了 `langchain-classic` | 暂不升级：`pip install langchain-classic`，导入改成 `langchain_classic.*`；要升级：迁到 `create_agent` |
| `from langgraph.prebuilt import create_react_agent` 找不到，或 `prompt=` 参数不认 | 1.0 推荐入口换成 `langchain.agents.create_agent`，`prompt=` 改名 `system_prompt=` | 改导入；改参数名；`SystemMessage` 对象取出字符串再传 |
| 按节点名 `"agent"` 过滤流式事件，什么都收不到 | 流式节点名从 `"agent"` 改成了 `"model"` | 过滤条件改名 |
| 自定义 state 用 Pydantic 模型或 dataclass，`create_agent` 不收 | 1.0 的 state schema 只支持 `TypedDict` | 继承 `langchain.agents.AgentState`；要校验放到中间件钩子里做 |
| 把 `bind_tools` 之后的模型传给 `create_agent` 报错 | 1.0 的 `create_agent` 不再接受预先绑定工具或配置的模型 | 工具通过 `tools=` 传，模型传未绑定的模型或字符串 |
| 读 `message.content`，遇到带推理、引用的回复时形状不是纯文本 | 模型输出早已不只是字符串：推理块、引用、服务端工具调用 | 优先读 `message.content_blocks`；`content` 仍有效。注意 content blocks 目前只有 5 个集成支持 |
| `response_format=("please generate ...", Schema)` 报错 | 提示词式的结构化输出已移除 | 用 `ToolStrategy` / `ProviderStrategy`（02 篇） |
| 没法从 `config["configurable"]` 里取到自己塞的静态上下文 | 运行时上下文改为 `context=` 参数 | `invoke` / `stream` 传 `context=`，`create_agent` 上声明 `context_schema=` |
| Azure 的模型初始化时找不到部署 | Azure 的模型要多传一个 `azure_deployment` | 先 `init_chat_model("azure_openai:...", azure_deployment=os.environ["AZURE_OPENAI_DEPLOYMENT_NAME"])`，再传给 `create_agent` |
| 环境要求对不上 | Python 下限是 3.10，Quickstart 示例用的是 3.11 | 按安装页的 3.10+ 对齐；拿不准用 3.11，以官方为准 |
| 同一个 `agent` 对象第二次 invoke，它不记得上一轮 | 没配 `checkpointer`，或两次 invoke 的 `thread_id` 不同 | 加 `checkpointer=InMemorySaver()`，两次都传同一个 `thread_config`；生产换 `PostgresSaver` |
| 挂了文档 MCP 之后，助手答不准参数名与函数签名 | 只挂了教程站，没挂 API 参考站 | 两个 server 都挂：`docs-langchain` 与 `reference-langchain`，并按官方要求确认两个都已列出且能连上 |

## 关联篇目

- [02 模型接入与提示词模板](./02-模型接入与提示词模板.md)：组件层第一站，`init_chat_model`、消息、结构化输出。
- [03 工具调用与 LCEL 链](./03-工具调用与LCEL链.md)：`@tool`、`bind_tools`、`ToolRuntime`，以及 LCEL 在新项目里的替代表。
- [05 从 AgentExecutor 到 LangGraph](./05-从AgentExecutor到LangGraph.md)：旧 agent 运行时的迁移全路径。
- [06 LangGraph 核心概念](./06-LangGraph核心概念.md)、[07 用 LangGraph 造 Agent](./07-用LangGraph造Agent.md)：回路的形状要自己画时看这两篇。
- [09 持久化与人机协同](./09-持久化与人机协同.md)：checkpointer 与人审的细节。
- [12 Agent 与中间件](./12-Agent与中间件.md)：六个钩子的完整用法。
- [13 Deep Agents](./13-Deep-Agents.md)：harness 层的成品。
- [16 LangSmith 观测与评测](./16-LangSmith观测与评测.md)、[17 Agent Server 部署](./17-Agent-Server部署.md)：观测与部署。
- [11 框架全景与选型](./11-框架全景与选型.md)：把 LangChain 放进更大的框架版图里比。

## 参考来源

- LangChain overview（2026-11-24 复核）：https://docs.langchain.com/oss/python/langchain/overview
- Install LangChain（2026-11-24 复核）：https://docs.langchain.com/oss/python/langchain/install
- Quickstart（2026-11-24 复核）：https://docs.langchain.com/oss/python/langchain/quickstart
- Philosophy（官方演进时间线，2026-11-24 复核）：https://docs.langchain.com/oss/python/langchain/philosophy
- Component architecture（2026-11-24 复核）：https://docs.langchain.com/oss/python/langchain/component-architecture
- LangChain v1 migration guide（2026-11-24 复核）：https://docs.langchain.com/oss/python/migrate/langchain-v1
- What's new in LangChain v1（2026-11-24 复核）：https://docs.langchain.com/oss/python/releases/langchain-v1
- Runtimes, frameworks, and harnesses（2026-11-24 复核）：https://docs.langchain.com/oss/python/concepts/products
- Short-term memory（2026-11-24 复核）：https://docs.langchain.com/oss/python/langchain/short-term-memory
- LangSmith observability（2026-11-24 复核）：https://docs.langchain.com/langsmith/observability
- LangChain Docs MCP servers（2026-11-24 复核）：https://docs.langchain.com/use-these-docs 、https://docs.langchain.com/mcp 、https://reference.langchain.com/mcp
- LangChain GitHub（2026-08-28 核实）：https://github.com/langchain-ai/langchain
- PyPI · langchain（2026-08-28 核实）：https://pypi.org/project/langchain/
- PyPI · langchain-classic（2026-11-24 复核）：https://pypi.org/project/langchain-classic/

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
