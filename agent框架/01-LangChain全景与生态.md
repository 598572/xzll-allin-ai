# 01 LangChain 全景与生态

> 对照本篇各官方来源核实于 2026-08-28；框架迭代较快，遇不一致以官方为准。

[agent开发](../agent开发/) 教的是「不绑框架亲手造」，本目录反过来回答：框架替你做了什么、藏了什么。LangChain 是 AI 应用框架里知名度最高、也被误解最多的一个——「提示词模板库」「胶水代码」的旧印象满天飞，而官方早已不这么定位。这篇只认官方口径，把当代定位、1.0 重构后的分层架构、它和 LangGraph 的分工边界一次讲清。

## 这一篇解决什么问题

三个高频困惑，正好对应三块内容：

1. **它现在到底是什么**——2023 年出圈靠提示词模板和文档加载，如今 README 首行写的是 agent 框架，仓库标语是 "The agent engineering platform."。拿旧印象做选型，结论一定歪。
2. **包这么多装哪个**——langchain、langchain-core、langchain-openai、langchain-community、langgraph……名字只差一个后缀，装错层要么拖回一堆冗余依赖，要么自定义组件时依赖错位。
3. **什么时候该从链换图**——官方一边把自家 agent 建在 LangGraph 之上，一边说基础用法不需要懂 LangGraph。这条边界怎么拿，需要一套判断口诀。

读完你能带走：一张分层架构表（层 / 装什么 / 什么时候装）、一套链与图的判断口诀、三类项目画像对照，外加安装加第一条链的最小示例。

## 核心论点

- **当代定位是应用层组件集**：模型接入、提示词模板、工具调用、RAG 组件、输出解析——把「你的业务代码」和「厂商 API」之间那些反复重写的胶水标准化了。
- **1.0 重构后的分层要认清**：langchain-core 是统一的抽象底座（消息/模型/Runnable 协议——Runnable 是所有组件共同实现的接口，实现即获得 invoke / batch / stream 统一调用，03 篇展开）；各厂商一个 partner package（如 langchain-openai、langchain-anthropic）；langchain-community 收纳第三方集成；主包 langchain 提供通用链与高阶组件。选型心法：用哪家直接装对应的 partner package，别默认全量。
- **与 LangGraph 的分工一句话**：LangChain 管组件，LangGraph 管编排。链（LCEL，LangChain Expression Language——用竖线 `|` 把模板、模型、解析器串起来的写法，02/03 两篇展开）是流水线——数据单向流；图（LangGraph）是状态机——有循环有分支才上它。
- **生态位判断**：原型与中小应用 LangChain 全家桶很划算；重度定制的生产系统，通常只取它的组件层、编排交给 LangGraph 或手写（呼应 agent开发/01 的手造视角）。
- **demo**：安装 + 十行内第一条链跑通（模板→模型→解析器的完整串接放 [02](./02-模型接入与提示词模板.md)、[03](./03-工具调用与LCEL链.md) 两篇，本篇先用官方 Quickstart 的最小形状）。

## 一、当代定位：从「胶水库」到 Agent 工程平台

**为什么**要重讲定位：误解来自第一印象。当年靠「组件多」出圈，大家记住的就是模板和加载器；但官方 README 的首行定位是（来源：[GitHub - langchain-ai/langchain](https://github.com/langchain-ai/langchain)，2026-08-28 核实）：

> LangChain is a framework for building agents and LLM-powered applications. It helps you chain together interoperable components and third-party integrations to simplify AI application development

重点在后半句：把可互操作的组件与第三方集成**链在一起**，这才是它存在的理由。仓库标语更进一步——"The agent engineering platform."。PyPI 的包描述给了量化口径："With under 10 lines of code, you can connect to OpenAI, Anthropic, Google, and more."（来源：[PyPI · langchain](https://pypi.org/project/langchain/)）。定位一句话：**它标准化的是「你的业务代码」和「厂商 API」之间那层反复重写的胶水，再往上送你一个开箱的 agent 运行壳——官方叫 harness。**

**怎么做**：记住官方的三层入口分工，安装文档原话是——从 Deep Agents 起步（"batteries-included"）；要高度可定制的 harness 用 LangChain 的 create_agent；确定性流程与 agentic 流程要混着编排的高级需求，用 LangGraph 这个 low-level orchestration framework（来源：官方安装文档，canonical 同 [how_to/install_langchain](https://python.langchain.com/docs/how_to/install_langchain/)）。表格里会反复出现一个词，先钉死：harness（包在模型外面的那层壳——提示词、工具、中间件都算它的部件）。三层入口分别是：

| 入口 | 官方一句话定位 | 什么时候选它 |
|---|---|---|
| Deep Agents | 建在 LangChain 上的高阶包，内置规划、子 Agent、文件系统等常见能力 | 想直接拿成品，接受它的默认套路 |
| LangChain 的 create_agent | a minimal, highly configurable harness | 要一个自己说了算的 harness：prompt、tools、中间件都可配 |
| LangGraph | low-level orchestration framework | 循环、分支、状态、持久化要自己画 |

官方的拆法是 **Agent = Model + Harness**：模型只管推理，模型循环之外的一切都算 harness。这就是与「模板库」旧印象的分水岭：模板只是 harness 里的一小块，LangChain 当代卖的是整个 harness 加组件生态。全景还差一块拼图——官方把生命周期切成三段，每段配一个工具：开发期用 LangGraph 建状态化 Agent，生产化用 LangSmith 做调试、评测与监控，部署走 LangGraph Platform（来源：[Introduction](https://python.langchain.com/docs/introduction/)）。

**怎么验证**：打开 README 和 PyPI 各读一遍定位句，两边口径一致；再看 README 的 Ecosystem 列表（Deep Agents / LangGraph / Integrations / LangSmith / LangSmith Deployment）——「提示词模板库」这个旧印象对不上其中任何一个条目。

## 二、分层架构：一张表认清装什么

定位认清了，落到手上第一件事是装包。**为什么**值得单开一节：装错层是有真实代价的——默认全量会把用不上的集成拖进依赖树；分不清 core 与主包，自己实现组件时会依赖错位。官方架构页开篇就说 "LangChain is a framework that consists of a number of packages"，所以「装什么」本身就是这个框架的第一课（来源：[Architecture 概念页](https://python.langchain.com/docs/concepts/architecture/)，2026-08-28 核实）：

| 层 | 包 | 装什么 | 什么时候装 |
|---|---|---|---|
| 抽象底座 | langchain-core | chat model、vector store、tool 等核心接口与组合方式；零第三方集成，依赖刻意极轻 | 总是随别的包连带装上；只有自己写组件对接时才直接依赖它 |
| 厂商集成 | langchain-openai、langchain-anthropic 等 partner package | 单一厂商的模型接入，LangChain 团队与集成开发者共同维护、独立版本化 | 用哪家装哪家，走 extras 一条命令装齐 |
| 社区集成 | langchain-community | 社区维护的第三方集成，所有依赖均为可选 | 只有小众集成需求才装 |
| 主包 | langchain | 链、agent、检索策略等「应用的认知架构」，create_agent 在这一层 | 想要开箱 harness 就装 |
| 编排 | langgraph | 图编排：把步骤建模为节点与边，带持久化、流式 | 出现循环、分支、断点续跑需求才装 |
| 部署 | langserve | 把链发布为 REST API | LangGraph 应用官方指向 LangGraph Platform（beta） |
| 观测 | LangSmith | 调试、测试、评估、监控 | 上生产之前就装，别等出了问题才找 |

![LangChain 生态分层：主包在顶、partner 一排与 community 居中、langchain-core 托底，右侧 LangGraph 平级管编排](../assets/langchain-ecosystem.png)

图解：从下往上读——core 是零第三方依赖的抽象底座，partner 与 community 是两档集成层，主包在其上组装链与 create_agent；LangGraph 与这套组件堆栈平级，专门管编排。选型时用哪家装哪家 partner，别默认全量。

版本事实，都是选型用得上的硬信息（来源：[PyPI · langchain](https://pypi.org/project/langchain/)）：核实时最新稳定版 langchain 1.3.18（2026-08-27 发布，另有预发布 1.4.0a1）；1.0.0 于 2025-10-18 发布，0.3.x 末期版本为 0.3.30（2026-05-07）；要求 Python >=3.10、<4.0，MIT 协议，提供 openai / anthropic / google-genai / community / xai 等 18 个 extras。

一个容易翻车的点：**查文档先认代际**。v0.3 那代旧文档站已整体下线，旧链接现在会永久重定向到新文档站（docs.langchain.com 的 OSS 板块），旧版本选择器不再可达；而 v0.3 代际的 Agents 概念页曾把 AgentExecutor 明确标注为 legacy——「逐步淘汰，转向 LangGraph 中更灵活的方案」（历史文档表述，原文可在[网页存档](http://web.archive.org/web/20250907173859/https://python.langchain.com/docs/concepts/agents/)查到）。搜到的旧教程里出现 AgentExecutor，基本可以判定过时。

**怎么做**：选型心法一句话——用哪家直接装对应的 partner package，别默认全量。extras 机制就是为此设计的，`pip install -qU "langchain[openai]"` 一条命令把主包和厂商包装齐。

**怎么验证**：装完跑 `pip list | grep langchain`，你会看到连带装上的 langchain-core；再跑 `pip show langchain` 看 Requires——底座是被谁连带进来的，一眼看清。

## 三、与 LangGraph 的分工：链与图的判断口诀

上一节的表里，langgraph 单占一行——什么时候轮到它出场？**为什么**两者要分开讲：它们不是竞争关系，是叠层关系。

README 原话——"If you're looking for more advanced customization or agent orchestration, check out LangGraph, our framework for building controllable agent workflows."。PyPI 页说得更透：LangChain 的 agent **建在 LangGraph 之上**，换来 durable execution（跑到一半挂了能从断点接着跑）、streaming、human-in-the-loop（中途停下来等人拍板）、persistence（状态存盘、跨会话恢复），并补了一句对新手友好的话——基础用法不需要懂 LangGraph。

分工一句话：**LangChain 管组件与 harness，LangGraph 管编排。** 展开成口诀：**单向流水用链，要回头用图。** 链（LCEL）是流水线——数据单向流；图（LangGraph）是状态机——有循环有分支才上它。落地成三问：

| 三问 | 对应需求 | 有一个「是」就 |
|---|---|---|
| 流程会不会回到某一步再来一次？ | 工具循环、重试、反思 | 上 LangGraph |
| 状态要不要跨步累积、跨会话恢复？ | 短期记忆、持久化 | 上 LangGraph |
| 要不要中途卡住等人拍板？ | human-in-the-loop | 上 LangGraph |

三问全否，一条链就够了，别为了「显得高级」上图。反过来，v0.3 旧文档把 AgentExecutor 标注为 legacy 正是同一个信号：带循环的传统 agent 运行时官方自己都交给了图编排。

编排拉到工程规模之后怎么管——动态工作流、批量并行这类工程化话题，超出本篇范围，这里只立路标不展开。

**怎么做**：新需求先过三问；过完还想不好，再按确定性成分占比定——流程大体确定、只有个别步骤交给模型判断，图里把确定性节点写死即可，这正是官方说的 "combining deterministic and agentic workflows"。

**怎么验证**：拿三问套你手头的真实需求，把答案写下来；再用官方口径复核——任意一个 create_agent 的 agent 内部就跑在 LangGraph 上，这是「叠层而非二选一」的最直接实证。

## 四、生态位判断：三类项目画像

装什么层、何时上图都有答案了，最后一问是框架整体要占多大位置。**为什么**要谈画像：框架选型最忌一刀切。全家桶不是原罪，手造也不是勋章，关键是你的项目长什么样：

| 项目画像 | 特征 | LangChain 怎么用 | 判断要点 |
|---|---|---|---|
| 原型与 Demo | 验证想法能不能成，一周内要见东西 | 全家桶最划算：create_agent 起步，extras 随手换模型，LangSmith 看行为 | 别在架构上花时间，快就是价值 |
| 中小产品 | 几个 AI 功能点，流程以线性为主 | create_agent 作 harness、partner package 锁定模型；出现循环分支的那一段迁去 LangGraph | 按模块渐进引入，不必一步到位 |
| 重度定制生产系统 | 流程本身是核心竞争力，每一步要精细控制 | 只取组件层（chat model / embeddings 文本转向量 / vectorstore 向量库存取 / retriever 按语义检索——后三件是 RAG 三件套，[04 篇](./04-RAG全家桶实战.md)的主角），编排交给 LangGraph 或手写 | harness 越厚越碍事，取组件、弃框架 |

第三类就是 [agent开发/01 最小可用 Agent](../agent开发/01-最小可用Agent.md) 的手造视角：造过一遍再看框架，才知道它替你做了什么、藏了什么——组件层直接拿来用，省下的正是当初手写最烦的那段胶水。

README 列了六条官方卖点：Real-time data augmentation、Model interoperability、Rapid prototyping、Production-ready features、Vibrant community and ecosystem、Flexible abstraction layers。对照画像看很有意思：前五条都服务前两类项目；第三类真正用得上的只有 Flexible abstraction layers——抽象层可以单独取用，不必接受整个框架。**官方卖点不等于你的选型理由**，按画像对号入座。

**怎么做**：给项目定性时只答一题——你的核心竞争力是「想法验证得快」还是「流程控制得准」？前者吃全家桶的红利，后者吃组件层的红利。

**怎么验证**：一个土办法——假设把 langchain 从依赖里删掉，你的代码要重写多少？只需要重写模型调用、模板拼装这类胶水，说明组件用对了；业务逻辑长在框架的类和基类上，说明耦合深了，重度定制场景该往组件层收缩。

## 五、demo：安装与第一条链

判断讲完了，上手跑一遍。**为什么**是这两个形状：官方 Quickstart 给的正是「最小可用」的两级台阶——先一行接入模型，再一个函数装配 harness。先跑第一级（安装命令与代码逐字取自官方来源，2026-08-28 核实）：

```bash
pip install -qU "langchain[openai]"    # google-genai / anthropic 等变体同理
```

跑之前备好 key：`export OPENAI_API_KEY=你的密钥`（或写进 `.env`）。缺 key 会直接报认证错误（authentication）——那是环境没配好，不是框架问题。

```python
from langchain.chat_models import init_chat_model

model = init_chat_model("openai:gpt-5.5")   # 换厂商 = 换一个 "厂商:模型" 字符串
result = model.invoke("Hello, world!")
print(result)
```

> 预期效果：打印模型对这句问候的回复消息对象。换 Gemini：装 `"langchain[google-genai]"` 后写 `init_chat_model("gemini-2.5-flash", model_provider="google_genai")`。

第二级，从「单次调用」升级到「带工具的 agent」。参数形状取自官方安装文档（`model` / `tools` / `system_prompt` 三个参数名逐字对应；工具函数加 `@tool` 装饰器即可被识别，`get_weather` 的函数体以官方 Tools 文档为准，完整写法 03 篇展开）：

```python
from langchain.agents import create_agent

agent = create_agent(
    model="openai:gpt-5.5",
    tools=[get_weather],                    # 你自己的函数，@tool 装饰器声明（03 篇展开）
    system_prompt="You are a helpful assistant",
)
```

> 预期效果：agent 收到任务后自行决定是否调用 get_weather，工具结果回填进循环再作答——这就是 harness 在替你管那个循环。

**怎么做**：先把第一级跑通确认环境，再把第二级的 tools 换成一个真函数。

**怎么验证**：第一级看打印是否有内容（报 authentication 错先查 OPENAI_API_KEY）；第二级在函数体里加一行 print，观察它是否在你预期的那一步被调用。要看每一步的输入输出，LangSmith 免费档就够。

## 官方源

- LangChain 文档：https://python.langchain.com
- LangChain GitHub：https://github.com/langchain-ai/langchain
- LangGraph 文档：https://langchain-ai.github.io/langgraph
- LangGraph GitHub：https://github.com/langchain-ai/langgraph
- PyPI：https://pypi.org/project/langchain/

## 关联篇目

- [02 模型接入与提示词模板](./02-模型接入与提示词模板.md)：组件层第一站。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
