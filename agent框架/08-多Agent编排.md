# 08 多 Agent 编排

> 对照本篇各官方来源核实于 2026-08-28；2026-11-24 复核（资料抓取于 2026-11-23）：LangChain Multi-agent 总览与 Subagents / Handoffs / Router / Custom workflow / Skills 五个子页、langgraph-supervisor 迁移指引、Deep Agents 子代理页均已对齐；langgraph-swarm 参考页与仓库 README 2026-11-26 已重取，swarm 段落已按官方页复核。框架迭代较快，遇不一致以官方为准。

[agent开发](../agent开发/00-Agent全景总纲.md) 目录把单 Agent 造到了能跑，这篇回答下一个自然会被问的问题：一个不够用时，要不要拆成多个？立场先放在最前面——**默认单 Agent 多工具，拆分的正当理由是上下文隔离**。其余理由，多半是被教程带出来的节奏。

## 这一篇解决什么问题

「要不要拆多 Agent」是被问最多也最容易做过头的问题。市面上的多 Agent 内容大多直接教你怎么拆，很少先问你为什么要拆；官方反而把话挑明了——LangChain 多 Agent 文档的核心主张原话是「At the center of multi-agent design is context engineering」：多 Agent 设计的中心是上下文工程。翻译成人话：拆分动的是上下文，不是「人数」。你的问题如果不是上下文问题，多 Agent 就不是答案。

同一页开头还有半句同样该抄下来：不是每个复杂任务都需要这套做法，一个配好了工具（有时是动态工具）与提示词的单 Agent 往往就能拿到相近结果。官方把开发者说「我要多 Agent」时真正想要的东西拆成三种能力：

| 能力 | 官方含义 | 先问自己 |
|---|---|---|
| 上下文管理 | 在不撑爆上下文窗口的前提下提供专门知识——上下文无限、延迟为零的话全塞一个 prompt 就行，现实不是 | 痛点是「塞不下」吗 |
| 分布式开发 | 不同团队独立开发、维护各自的能力，再按清晰的边界拼成大系统 | 痛点是「要分头干」吗 |
| 并行 | 为子任务拉起专门的 worker，并发执行 | 痛点是「串行太慢」吗 |

三条一条都对不上，就别拆。官方点名的三类情形才是真信号：单 Agent 工具太多、老选错工具；任务需要带长提示词与领域工具的专门知识；需要强制顺序约束——某些能力要等前置条件满足才解锁。

这篇先立判断标准，再把官方现行的五种模式各摆一遍（subagents、handoffs、skills、router、custom workflow），中间插进 LangGraph 侧的两段现状（`langgraph-supervisor` 库、swarm 库）与子图，然后跟另外三家的编队方式对齐概念，最后是反面清单与踩坑表。类名、参数全部对照官方文档核实；官方没给完整形状的地方，宁写清晰伪代码也不编。

## 一、默认答案：单 Agent 多工具

**默认答案永远是单 Agent 多工具，因为拆分有三笔真实成本，每一笔都在暗处记账。** 状态同步——多一个 Agent 就多一份要维护一致的状态；上下文交接——每一次交接都是有损压缩，A 知道的细节 B 未必知道；调试翻倍——两个模型各自发挥，失败组合数是相乘不是相加。LangGraph 自己的定位也说得克制：GitHub README 原话是「Low-level orchestration framework for building stateful agents」——低层编排框架，是你手里的编排工具，不是「拆了就变强」的承诺书。

怎么做：先给单 Agent 满配，再谈拆分。满配清单就四条——工具列表给全、每个工具的 description 写到「模型不用猜」、系统提示里把分工写清、上下文预算控住。验收标准也直白：一个没读过你代码的人，只看工具描述能不能猜对每个工具的用途；猜不对，先修描述。多数「单 Agent 不行」的案例，复盘下来是工具描述太烂或提示词没写清，不是数量不够。

**怎么验证**：把失败案例摊开自查——失败原因是「上下文被无关工具与历史污染」，还是「单循环能力不足」？前者才有资格谈拆分；后者先回去修提示词和工具。这一步能拦下大多数不该发生的拆分。

## 二、拆分的正当理由：上下文隔离

**拆分唯一站得住的理由是上下文隔离，判据很具体：不同 Agent 需要不同的工具集、不同的系统提示、不同的上下文预算。** 检索员不需要执行器的工具——工具列表越短，模型选错的概率越低，上下文越干净，这就是隔离的全部收益来源。

先纠正上一版的一处口径。08-28 核实时，官方把做法归成「Tool Calling / Handoffs」两大模式，配 Centralized / Decentralized 两个控制流标签；本轮抓到的页面已经拆成五种子模式、各占一页：

| 模式 | 官方定义（How it works 一列的直译） | 路由权在谁手里 |
|---|---|---|
| Subagents | 主 Agent 把子 Agent 当工具协调；所有路由都经过主 Agent，由它决定何时、怎么调每个子 Agent | 主 Agent |
| Handoffs | 行为随状态动态变化：工具调用更新一个状态变量，触发路由或配置变化——切换 Agent，或调整当前 Agent 的工具与提示词 | 当前在岗的 Agent |
| Skills | 按需加载的专门提示词与知识；单个 Agent 始终掌握控制权，需要时从 skill 加载上下文 | 单个 Agent，不外流 |
| Router | 一步路由把输入分类，派给一个或多个专门 Agent，结果综合成一个回答 | 路由那一步 |
| Custom workflow | 用 LangGraph 搭定制执行流，确定性逻辑与 Agent 行为混排，其它模式都能作为节点嵌进来 | 你的图 |

Subagents 页的措辞是 Centralized control: All routing passes through the main agent；Handoffs 一侧官方不再贴「去中心化」标签，改称 state-driven behavior。

五种模式可以混用，官方提示原话是「You can mix patterns!」——subagents 架构里调用的工具可以再去调 custom workflow 或 router Agent，subagent 也能用 skills 模式按需加载上下文。

动手之前先对官方选型表。四个问题是官方的列标题，格子里官方打的是星级，这里换成文字（5 星记「强」、3 星记「中」、1 星记「弱」、没有记「无」）：

| 模式 | 分布式开发 | 并行 | 多跳 | 直接与用户对话 |
|---|---|---|---|---|
| Subagents | 强 | 强 | 强 | 弱 |
| Handoffs | 无 | 无 | 强 | 强 |
| Skills | 强 | 中 | 强 | 强 |
| Router | 中 | 强 | 无 | 中 |

四个问题官方各给了一句解释：分布式开发——不同团队能不能各自独立维护组件；并行——多个 Agent 能不能并发执行；多跳（Multi-hop）——该模式支不支持串着调多个子 Agent；直接与用户对话——子 Agent 能不能直接跟用户聊。先在这张表上划掉两三个，再看下一节的性能账。

**怎么验证**：两个「Agent」如果共享同一份提示词和工具列表，那不叫拆分，叫复制——成本翻倍、收益为零。拆完逐个自查：每个 Agent 的系统提示、工具列表、能看见的历史，是否至少有一处实质不同；答不上不同在哪，就合回去。

![图：四种拓扑一屏看清——默认单 Agent 多工具、supervisor 中心调度、swarm 控制权流转、子图分层](../assets/multi-agent-topology.png)

图解：四块小面板就是四种取舍。没上下文冲突就停在第一块，加工具不加 Agent；分工能画成流水线，上 supervisor 中心调度；对话式角色轮换走控制权移交，按专长直接交棒；单个 Agent 内部复杂到要自己的节点和条件边了，才嵌成子图。每块下方那句「适用」就是选型判断的入口，后面几节逐个展开。

## 三、性能账：官方三组对比

上一版只抄了「重复请求省 40-50%」一句。官方其实给了三组场景，每组一张表，数字值得完整摆出来。

**一次性请求**：用户说「买咖啡」，专门的咖啡 Agent / skill 能调 `buy_coffee` 工具。

| 模式 | 模型调用次数 |
|---|---|
| Subagents | 4 |
| Handoffs | 3 |
| Skills | 3 |
| Router | 3 |

官方结论：单任务上 Handoffs、Skills、Router 都最省，各 3 次；Subagents 多一次，因为结果要绕回主 Agent——多出来的这次调用换来的是中心化控制。

**重复请求**：同一会话里第一轮「买咖啡」，第二轮「再买一杯」。

| 模式 | 第二轮调用 | 两轮合计 | 为什么 |
|---|---|---|---|
| Subagents | 4 | 8 | 设计上就是无状态，每次调用走同一套流程；对话上下文留在主 Agent，子 Agent 每次从零开始——隔离强，代价是整套流程重来 |
| Handoffs | 2 | 5 | 咖啡 Agent 从第一轮起一直在岗（状态还在），不用再移交，直接调工具、直接回复——省掉移交那一次 |
| Skills | 2 | 5 | skill 上下文已经在对话历史里，不用重新加载——复用已加载的 skill |
| Router | 3 | 6 | 无状态，每个请求都要一次 LLM 路由调用；官方注明可以包进有状态的 Agent 当工具来优化 |

算一笔账：只看第二轮，Subagents 4 次对 Handoffs 2 次，省 50%；两轮合计是 8 次对 5 次，省 37.5%。官方口径「有状态模式（Handoffs、Skills）在重复请求上省 40-50% 的调用」正好落在这个区间。省的是调用次数，不是 token——这点别记混。

**跨领域**：「对比 Python、JavaScript、Rust 做 Web 开发」，每个语言的 Agent / skill 各带约 2000 token 文档，所有模式都能并行调工具。

| 模式 | 模型调用 | 总 token | 为什么 |
|---|---|---|---|
| Subagents | 5 | 约 9K | 每个子 Agent 在隔离里工作，只带自己相关的上下文 |
| Handoffs | 7 次以上 | 约 14K 以上 | 只能串行，没法同时查三个语言；对话历史越滚越大 |
| Skills | 3 | 约 15K | 加载之后，后续每次调用都要处理全部 6K token 的 skill 文档 |
| Router | 5 | 约 9K | 先用一次 LLM 路由，再并行调各个 Agent |

官方结论：多领域任务里，能并行的模式（Subagents、Router）最划算；Skills 调用少但 token 高，因为上下文会累积；Handoffs 在这里是短板。一个提醒：官方文字写 Subagents「少处理 67% 的 token」，按表里 9K 对 15K 直接算是少 40%——方向一致，百分比别照抄进预算，拿自己的场景数。

三笔账摆在一起，够你否掉一半拆分方案：要恒定成本还是要省重复调用，要并行跨领域还是要控制权自由流转，想清楚再画架构图。

## 四、subagents：中心调度

**subagents 是中心化拓扑：一个主 Agent 决定把任务派给谁、给什么输入、结果怎么合并。** 官方 Subagents 页开篇就把两个名字对上了——central main agent，常被称为 supervisor。适合分工明确的流水线型任务：A 的产出就是 B 的输入，调度席看全局，专家只看自己的一亩三分地。

官方列的四条特征，逐条有含义：

- **中心化控制**：所有路由都过主 Agent。
- **不直接面对用户**：子 Agent 把结果交回主 Agent，不是交给用户；需要时可以在子 Agent 里用 `interrupt` 暂停、收集用户输入，主 Agent 仍是编排者。
- **子 Agent 即工具**：调用走的是工具调用这条路。
- **可并行**：主 Agent 一轮里能同时调多个子 Agent。

默认无状态是理解的钥匙。官方原文：By default, subagents are stateless—they don't remember past interactions, with all conversation memory maintained by the main agent。收益是上下文隔离——每次子 Agent 调用都在干净的上下文窗口里干活，主对话不会被撑大；真需要主 Agent 的对话历史时，可以把它传进子 Agent（官方 Subagent inputs 一节）。

别把它和 router 混了（官方 NOTE）：supervisor 是一个完整的 Agent，维护对话上下文，跨多轮动态决定调哪些子 Agent；router 通常只是一步分类，派发完就完，不维护持续的对话状态。

什么时候用（官方三条）：有多个彼此独立的领域（日历、邮件、CRM、数据库这种）；子 Agent 不需要直接跟用户对话；想要中心化的工作流控制。只有几个工具的简单场景，官方直说——用单 Agent。想要现成的子代理支持，官方指向 Deep Agents（第七节）。

### 基本形状：一个子 Agent 包成一个工具

核心机制就一句话——把子 Agent 包成主 Agent 能调的工具：

```python
from langchain.tools import tool
from langchain.agents import create_agent

# Create a subagent
subagent = create_agent(model="...", tools=[...])

# Wrap it as a tool
@tool("research", description="Research a topic and return findings")
def call_research_agent(query: str):
    result = subagent.invoke({"messages": [{"role": "user", "content": query}]})
    return result["messages"][-1].content

# Main agent with subagent as a tool
main_agent = create_agent(model="...", tools=[call_research_agent])
```

三行值得盯：子 Agent 用 `create_agent` 建，提示词走 `system_prompt`；包装函数里那次 `subagent.invoke(...)` 每回都是一条新起的 user 消息——这就是「无状态」在代码里的样子；返回值只取 `result["messages"][-1].content`，子 Agent 中间调了多少工具，主 Agent 一概看不见。

### 五个设计决策

官方把实现 subagents 时要做的事列成一张决策表，后面每个小节对应一项：

| 决策 | 选项 |
|---|---|
| 同步还是异步 | 同步（阻塞）/ 异步（后台） |
| 工具怎么暴露 | 每个 Agent 一个工具 / 单一分发工具 |
| 子 Agent 规格（specs） | 系统提示词 / enum 约束 / 基于工具的发现（仅单一分发工具） |
| 子 Agent 的输入 | 只给 query / 给完整上下文 |
| 子 Agent 的输出 | 子 Agent 的结果 / 完整对话历史 |

后三项各自的用处，官方另有一张上下文工程表：

| 类别 | 目的 | 影响谁 |
|---|---|---|
| 子 Agent 规格 | 让子 Agent 在该被调的时候被调 | 主 Agent 的路由决策 |
| 子 Agent 输入 | 让子 Agent 拿到精简过的上下文、干得好 | 子 Agent 的表现 |
| 子 Agent 输出 | 让 supervisor 能拿子 Agent 的结果接着干 | 主 Agent 的表现 |

**同步还是异步**。看主 Agent 是否需要结果才能继续：

| 模式 | 主 Agent 的行为 | 适合 | 代价 |
|---|---|---|---|
| 同步（默认） | 等子 Agent 跑完 | 下一步依赖子 Agent 的结果 | 简单，但阻塞对话 |
| 异步 | 子 Agent 在后台跑，主 Agent 继续 | 独立任务、不该让用户干等 | 响应快，但更复杂 |

先划清一个误会：这里的 async 不是 Python 的 `async` / `await`，而是主 Agent 拉起一个后台作业（通常在另一个进程或服务里）之后不阻塞地往下走。

同步何时用：主 Agent 要用子 Agent 的结果组织回答；任务有先后依赖（取数 → 分析 → 回复）；子 Agent 的失败应该拦住主 Agent 的回答。代价两条：所有子 Agent 跑完之前用户看不到响应；长任务会把对话冻住。

异步何时用：子 Agent 的活独立于主对话流；用户应该能边聊边等；想把多个独立任务并行跑出去。异步要配三件工具——开工（Start job，拉起后台任务，返回作业 ID）、查状态（Check status，返回 pending / running / completed / failed）、取结果（Get result，取回完成的结果）。作业完成怎么通知用户，官方给了一种做法：推一条通知，用户点开后发一条 `HumanMessage`，内容形如「Check job_123 and summarize the results」。

**工具怎么暴露**。两条路：

| 模式 | 适合 | 代价 |
|---|---|---|
| 每个 Agent 一个工具 | 对每个子 Agent 的输入输出做细粒度控制 | 配置多，但可定制性强 |
| 单一分发工具 | Agent 多、团队分散、约定优于配置 | 组合简单，单个 Agent 不好定制 |

单一分发工具是一个参数化的 `task` 工具：任务描述作为 human message 传给临时子 Agent，子 Agent 的最终消息作为工具结果返回。官方给的注册表 + 分发器完整形状：

```python
from langchain.tools import tool
from langchain.agents import create_agent

# Sub-agents developed by different teams
research_agent = create_agent(
    model="gpt-6.1-sol",
    system_prompt="You are a research specialist..."
)

writer_agent = create_agent(
    model="gpt-6.1-sol",
    system_prompt="You are a writing specialist..."
)

# Registry of available sub-agents
SUBAGENTS = {
    "research": research_agent,
    "writer": writer_agent,
}

@tool
def task(
    agent_name: str,
    description: str
) -> str:
    """Launch an ephemeral subagent for a task.

    Available agents:
    - research: Research and fact-finding
    - writer: Content creation and editing
    """
    agent = SUBAGENTS[agent_name]
    result = agent.invoke({
        "messages": [
            {"role": "user", "content": description}
        ]
    })
    return result["messages"][-1].content

# Main coordinator agent
main_agent = create_agent(
    model="gpt-6.1-sol",
    tools=[task],
    system_prompt=(
        "You coordinate specialized sub-agents. "
        "Available: research (fact-finding), "
        "writer (content creation). "
        "Use the task tool to delegate work."
    ),
)
```

什么时候选它（官方四条）：要把 Agent 的开发分给多个团队；要把复杂任务隔离到单独的上下文窗口；想不改协调者就能持续加新 Agent；偏好约定而不是定制。代价说白：拿上下文工程的灵活性，换 Agent 组合上的简单和强隔离。加新 Agent 只动 `SUBAGENTS` 和 docstring，协调者的提示词不用重写。

这条路上有个反直觉的点（官方 TIP）：子 Agent 的能力可能跟主 Agent 一模一样——这时调子 Agent 图的就只是**上下文隔离**，让复杂的多步任务在隔离的窗口里跑，干完只回一段简短总结，主线保持干净。

**输出怎么回**。两种：只回子 Agent 的结果，或回完整对话历史。默认取最后一条；要回完整历史时，官方的口径是在工具包装函数里返回一份格式化后的对话摘要。下一节迁移时还会用到这一条。

什么时候才用 subagents：任务能画成清晰的分工流水线、需要一个可审计的调度席位、或者要多级层级向上汇报。反例是对话式角色轮换——硬套 supervisor 会把每一步都绕回中心，平添延迟。

**怎么验证**：把包装函数的返回值在「只回最后一条」与「回完整对话摘要」之间切一遍，看主 Agent 后续派工的质量与 token 消耗各怎么变。这一眼就能看清「交接时带多少上下文」是这种模式最真实的旋钮，也是反面清单里「交接协议」的伏笔。

## 五、LangGraph 侧的 `langgraph-supervisor`：官方已停止积极维护

这是本轮最大的一处漂移。上一版把 `create_supervisor` 当「库版」主讲，给了安装命令和 `output_mode` 参数表。现在官方迁移指引开篇就定了性，原文：The langgraph-supervisor package is no longer actively maintained。替代方案是 subagents 模式——主 Agent 把专门的 worker 当工具调。

| `langgraph-supervisor` 里的写法 | 官方推荐的替代 |
|---|---|
| `create_supervisor`，worker 作为图节点 | `create_agent` + 子 Agent 包成 `@tool` 函数 |
| `output_mode` 控制消息历史 | 在工具包装函数里格式化子 Agent 的输出 |
| `create_handoff_tool` 做自定义路由 | 调 `subagent.invoke(...)` 的自定义 `@tool` |
| 嵌套 supervisor（supervisor 管 supervisor） | 包成 `@tool` 的子 Agent，它再去调别的子 Agent |

迁移前的典型写法（官方原文）——worker 是图节点，supervisor 靠 handoff 工具在它们之间路由：

```python
from langgraph_supervisor import create_supervisor
from langgraph.prebuilt import create_react_agent

research_agent = create_react_agent(
    model=model,
    tools=[web_search],
    name="research_expert",
    prompt="You are a research expert.",
)

math_agent = create_react_agent(
    model=model,
    tools=[add, multiply],
    name="math_expert",
    prompt="You are a math expert.",
)

workflow = create_supervisor(
    [research_agent, math_agent],
    model=model,
    prompt="Route research questions to research_expert and math to math_expert.",
)
app = workflow.compile(checkpointer=checkpointer)
```

迁移后的形状不在这里重复贴——补全之后就是第九节那个能直接跑的 demo。对照着读能看到四处变化：专家从 `create_react_agent` 换成 `create_agent`，提示词参数从 `prompt` 变 `system_prompt`；不再需要 `name`，调度席喊它用的是工具名；专家不再被传进 `create_supervisor` 的列表，而是各自包成一个工具；checkpointer 从 `.compile()` 挪到 `create_agent` 的参数上。

迁移指引给的步骤，收成五行：

1. 用项目已有的包管理器（`uv` 或 `pip`）卸载 `langgraph-supervisor`，确认 LangChain 与 LangGraph 的版本支持 `create_agent`、`@tool`、`interrupt`。
2. 还在用 `create_react_agent` 的，先按 LangGraph v1 迁移指引换成 `create_agent`。
3. 逐个改调用点：`from langgraph_supervisor import ...`、`create_supervisor`、`create_handoff_tool`、supervisor 嵌套，按上表对号。
4. 保住 interrupt / resume 流（规则见本节末）。
5. 指引没覆盖的缺口，先问清楚再动，别凭空发明图结构；也不要顺手重写无关代码。

**`output_mode` 去哪了**。两个取值的语义照旧——`full_history` 是包含 worker 的全部消息，`last_message` 是只含 worker 的最终回复——只是不再有这个参数：只要最终消息，就返回 `result["messages"][-1].content`；要完整历史，就在包装函数里返回一份格式化后的完整对话摘要。

**多级 supervisor 怎么迁**。两条路：

1. **压扁**成单个 supervisor，每个叶子 Agent 一个工具。各 worker 相互独立时这是最简单的做法。
2. 需要中间层协调时，**嵌套工具调用**：把中间层 Agent（自己也是个带子 Agent 工具的 `create_agent`）包成顶层 supervisor 的一个工具：

```python
from langchain.agents import create_agent
from langchain.tools import tool
from langgraph.checkpoint.memory import InMemorySaver

# Middle-tier agent with its own subagents
billing_team = create_agent(
    model=model,
    tools=[call_refunds_agent, call_invoices_agent],
    system_prompt="Coordinate billing specialists.",
)

@tool("billing_team", description="Handle billing, refunds, and invoices.")
def call_billing_team(query: str) -> str:
    result = billing_team.invoke({"messages": [{"role": "user", "content": query}]})
    return result["messages"][-1].content

# Top-level supervisor
top_supervisor = create_agent(
    model=model,
    tools=[call_billing_team, call_support_agent],
    system_prompt="Route billing to billing_team and general support to support_agent.",
    checkpointer=InMemorySaver(),
)
```

**什么时候不该迁、改用自定义 `StateGraph`**。三种需求官方点名要走带子图节点的自定义图：静态的子图发现（static subgraph discovery）、每一层各自独立的 checkpoint 命名空间、层与层之间共享 state key。另一种是要把确定性步骤（固定路由、校验、外部 API 调用）与 `create_agent` 节点混排。

**迁移里最容易漏的一步：interrupt 的传播**。worker 常常在工具里调 `interrupt(...)` 等外部服务回调。换成 subagents 模式后这套照样能用——`interrupt` 会穿过被包成工具的 `create_agent` 各层，一直冒到最外层的图；外部回调仍然用 `Command(resume=result)` 恢复。但前提是两条规则都守住：

1. **只给最外层图配 checkpointer**。子 Agent 不要带 `checkpointer=...`，让它们走按调用持久化（per-invocation persistence）的默认行为，运行时继承父级的 checkpointer。
2. **在 `configurable` 里带 `thread_id`**。外层的 `invoke()` 或 `stream_events()` 必须带 `thread_id`，图才能存档与恢复。

```python
from langchain.agents import create_agent
from langchain.tools import tool
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.types import interrupt


@tool
def preview_tool(document_id: str) -> str:
    """Run an async enrichment preview and wait for results."""
    job_id = fire_external_api(document_id)
    result = interrupt({"job_id": job_id, "status": "pending"})
    return render_results(result)


research_agent = create_agent(
    model=model,
    tools=[preview_tool],
    system_prompt="You are a research agent.",
)

@tool("research_agent", description="Research and enrichment tasks.")
def call_research_agent(query: str) -> str:
    result = research_agent.invoke({"messages": [{"role": "user", "content": query}]})
    return result["messages"][-1].content

supervisor = create_agent(
    model=model,
    tools=[call_research_agent],
    system_prompt="Delegate research tasks to research_agent.",
    checkpointer=InMemorySaver(),
)

config = {"configurable": {"thread_id": "1"}}
```

```python
from langgraph.types import Command

# Invoke — preview_tool calls interrupt() and the graph pauses
response = supervisor.invoke(
    {"messages": [{"role": "user", "content": "Preview enrichment for doc-123"}]},
    config=config,
)
# response contains __interrupt__

# External service completes and calls back into your app
supervisor.invoke(Command(resume=external_result), config=config)
```

两条规则对任意深度的嵌套都成立。官方给的三层例子是：带 checkpointer 的自定义 `StateGraph`（外层）→ 不带 checkpointer 的 `create_agent` 中间层 → 它的工具里调另一个 `create_agent` 子 Agent → 子 Agent 的工具里 `interrupt(...)`。中断穿过两层 `create_agent`，作为 `__interrupt__` 出现在最外层图的调用结果上。`interrupt`、`Command(resume=...)` 与 checkpointer 怎么咬合，见 [09 持久化与人机协同](./09-持久化与人机协同.md)。

## 六、handoffs：控制权流转

现行定义（官方 Handoffs 页）：行为随状态动态变化。核心机制是工具更新一个跨轮次持续存在的状态变量（官方举例 `current_step` 或 `active_agent`），系统读这个变量来调整行为——要么换一套配置（系统提示词、工具），要么路由到另一个 Agent。所以 handoffs 一词同时覆盖两件事：不同 Agent 之间的移交，以及单个 Agent 内部的配置切换。

术语出处官方写得很清楚（TIP）：handoffs 这个词是 OpenAI 提出来的，指用工具调用（例如 `transfer_to_sales_agent`）在 Agent 或状态之间转移控制权。

四条特征：状态驱动（行为由状态变量决定）；工具触发切换；直接面对用户（每个状态的配置直接处理用户消息）；状态持久（状态跨对话轮次存活）。

什么时候用（官方）：需要强制顺序约束——前置条件满足才解锁能力；Agent 要在不同状态下直接跟用户对话；多阶段对话流。客服场景最典型，因为要按固定顺序收集信息——比如先拿到保修 ID 才能处理退款。官方时序图里的三步是「查保修状态 → 问题分类 → 给解决方案」，每一步只暴露当下该用的工具（`record_warranty_status`、`record_issue_type`、`provide_solution` / `escalate_to_human`），用户每答一句，工具就把状态推进一步。

### 核心形状：一个返回 `Command` 的工具

```python
from langchain.tools import tool
from langchain.messages import ToolMessage
from langgraph.types import Command

@tool
def transfer_to_specialist(runtime) -> Command:
    """Transfer to the specialist agent."""
    return Command(
        update={
            "messages": [
                ToolMessage(
                    content="Transferred to specialist",
                    tool_call_id=runtime.tool_call_id
                )
            ],
            "current_step": "specialist"  # Triggers behavior change
        }
    )
```

官方专门加了 NOTE 解释那条 `ToolMessage`：模型调了工具，就在等一个响应；带上匹配 `tool_call_id` 的 `ToolMessage` 才补完这次请求—响应循环，缺了它对话历史就是畸形的。只要 handoff 工具会更新 messages，这一条就是必需的。

调用 ID 的取法也有版本口径：上一轮核实时官方示例是 `Annotated[str, InjectedToolCallId]` 参数注入；本轮示例统一改成 `runtime: ToolRuntime`，取 `runtime.tool_call_id`。两种都是「框架自动填、你不用传」，抄代码时别混着写。

### 路线 A：单 Agent + 中间件

一个 Agent 按状态变行为：中间件拦截每次模型调用，动态调整系统提示词与可用工具，工具负责更新状态变量触发切换。官方完整示例如下，`provide_solution` 与 `escalate` 官方只引用、没给定义，这里补成演示桩：

```python
from langchain.agents import AgentState, create_agent
from langchain.agents.middleware import wrap_model_call, ModelRequest, ModelResponse
from langchain.tools import tool, ToolRuntime
from langchain.messages import ToolMessage
from langgraph.checkpoint.memory import InMemorySaver
from langgraph.types import Command
from typing import Callable

@tool
def provide_solution() -> str:                    # 演示桩
    """Provide a solution to the customer."""
    return "（解决方案）"

@tool
def escalate() -> str:                            # 演示桩
    """Escalate to a human agent."""
    return "（已转人工）"

# 1. Define state with current_step tracker
class SupportState(AgentState):
    """Track which step is currently active."""
    current_step: str = "triage"
    warranty_status: str | None = None

# 2. Tools update current_step via Command
@tool
def record_warranty_status(
    status: str,
    runtime: ToolRuntime[None, SupportState]
) -> Command:
    """Record warranty status and transition to next step."""
    return Command(update={
        "messages": [
            ToolMessage(
                content=f"Warranty status recorded: {status}",
                tool_call_id=runtime.tool_call_id
            )
        ],
        "warranty_status": status,
        # Transition to next step
        "current_step": "specialist"
    })

# 3. Middleware applies dynamic configuration based on current_step
@wrap_model_call
def apply_step_config(
    request: ModelRequest,
    handler: Callable[[ModelRequest], ModelResponse]
) -> ModelResponse:
    """Configure agent behavior based on current_step."""
    step = request.state.get("current_step", "triage")

    # Map steps to their configurations
    configs = {
        "triage": {
            "prompt": "Collect warranty information...",
            "tools": [record_warranty_status]
        },
        "specialist": {
            "prompt": "Provide solutions based on warranty: {warranty_status}",
            "tools": [provide_solution, escalate]
        }
    }

    config = configs[step]
    request = request.override(
        system_prompt=config["prompt"].format(**request.state),
        tools=config["tools"]
    )
    return handler(request)

# 4. Create agent with middleware
agent = create_agent(
    model,
    tools=[record_warranty_status, provide_solution, escalate],
    state_schema=SupportState,
    middleware=[apply_step_config],
    checkpointer=InMemorySaver()  # Persist state across turns
)
```

四步各管一件事：状态里放一个 `current_step` 追踪器（默认 `triage`）；工具经 `Command` 把它改成 `specialist`；中间件在每次模型调用前读它，用 `request.override(...)` 换掉这一轮的提示词与工具；最后 `create_agent` 用 `state_schema` 挂上扩展状态、用 `checkpointer` 让状态跨轮次活着——没有最后一行，第二轮就回到了 `triage`。工具是全量注册给 Agent 的，中间件只按步筛选，所以 `triage` 那一步模型根本看不见 `escalate`。中间件的更多用法见 [12 Agent 与中间件](./12-Agent与中间件.md)。

### 路线 B：多个 Agent 子图

多个不同的 Agent 作为图里的独立节点存在，handoff 工具用 `Command.PARENT` 指定下一个执行的节点。官方先给了 WARNING：子图 handoffs 需要小心的上下文工程。与单 Agent 中间件不同（消息历史自然往下流），你必须显式决定哪些消息在 Agent 之间传递；弄错了，Agent 会收到畸形的对话历史或者臃肿的上下文。

官方完整示例——销售、客服两个 Agent 互转（模型一处换成变量，方便接你自己的）：

```python
from typing import Literal

from langchain.agents import AgentState, create_agent
from langchain.messages import AIMessage, ToolMessage
from langchain.tools import tool, ToolRuntime
from langgraph.graph import StateGraph, START, END
from langgraph.types import Command
from typing_extensions import NotRequired

# 1. Define state with active_agent tracker
class MultiAgentState(AgentState):
    active_agent: NotRequired[str]

# 2. Create handoff tools
@tool
def transfer_to_sales(runtime: ToolRuntime) -> Command:
    """Transfer to the sales agent."""
    last_ai_message = next(
        msg for msg in reversed(runtime.state["messages"]) if isinstance(msg, AIMessage)
    )
    transfer_message = ToolMessage(
        content="Transferred to sales agent from support agent",
        tool_call_id=runtime.tool_call_id,
    )
    return Command(
        goto="sales_agent",
        update={"active_agent": "sales_agent",
                "messages": [last_ai_message, transfer_message]},
        graph=Command.PARENT,
    )

@tool
def transfer_to_support(runtime: ToolRuntime) -> Command:
    """Transfer to the support agent."""
    last_ai_message = next(
        msg for msg in reversed(runtime.state["messages"]) if isinstance(msg, AIMessage)
    )
    transfer_message = ToolMessage(
        content="Transferred to support agent from sales agent",
        tool_call_id=runtime.tool_call_id,
    )
    return Command(
        goto="support_agent",
        update={"active_agent": "support_agent",
                "messages": [last_ai_message, transfer_message]},
        graph=Command.PARENT,
    )

# 3. Create agents with handoff tools
sales_agent = create_agent(
    model=model,
    tools=[transfer_to_support],
    system_prompt="You are a sales agent. Help with sales inquiries. If asked about technical issues or support, transfer to the support agent.",
)

support_agent = create_agent(
    model=model,
    tools=[transfer_to_sales],
    system_prompt="You are a support agent. Help with technical issues. If asked about pricing or purchasing, transfer to the sales agent.",
)

# 4. Create agent nodes that invoke the agents
def call_sales_agent(state: MultiAgentState) -> Command:
    """Node that calls the sales agent."""
    response = sales_agent.invoke(state)
    return response

def call_support_agent(state: MultiAgentState) -> Command:
    """Node that calls the support agent."""
    response = support_agent.invoke(state)
    return response

# 5. Create router that checks if we should end or continue
def route_after_agent(
    state: MultiAgentState,
) -> Literal["sales_agent", "support_agent", "__end__"]:
    """Route based on active_agent, or END if the agent finished without handoff."""
    messages = state.get("messages", [])
    # Check the last message - if it's an AIMessage without tool calls, we're done
    if messages:
        last_msg = messages[-1]
        if isinstance(last_msg, AIMessage) and not last_msg.tool_calls:
            return "__end__"
    # Otherwise route to the active agent
    active = state.get("active_agent", "sales_agent")
    return active if active else "sales_agent"

def route_initial(state: MultiAgentState) -> Literal["sales_agent", "support_agent"]:
    """Route to the active agent based on state, default to sales agent."""
    return state.get("active_agent") or "sales_agent"

# 6. Build the graph
builder = StateGraph(MultiAgentState)
builder.add_node("sales_agent", call_sales_agent)
builder.add_node("support_agent", call_support_agent)

# Start with conditional routing based on initial active_agent
builder.add_conditional_edges(START, route_initial, ["sales_agent", "support_agent"])

# After each agent, check if we should end or route to another agent
builder.add_conditional_edges(
    "sales_agent", route_after_agent, ["sales_agent", "support_agent", END]
)
builder.add_conditional_edges(
    "support_agent", route_after_agent, ["sales_agent", "support_agent", END]
)

graph = builder.compile()
result = graph.invoke(
    {"messages": [
        {"role": "user", "content": "Hi, I'm having trouble with my account login. Can you help?"}
    ]}
)

for msg in result["messages"]:
    msg.pretty_print()
```

三处机制要点：

- **移交工具只带两样**：倒着找到的最后一条 `AIMessage`，加一条 `ToolMessage` 移交通知——不是全量历史。`goto` 写目标节点名；`update` 里显式列出要带过去的消息与「谁在岗」字段；`graph=Command.PARENT` 表示跳转目标登记在上一层图里，不是当前子图。
- **`route_after_agent` 决定收工还是接力**：最后一条消息是不带 tool_calls 的 `AIMessage`，说明在岗的 Agent 已经直接回答了用户，结束；否则按 `active_agent` 交给下一个 Agent。
- **`route_initial` 决定谁先接**：进图时看 `active_agent`，没指定就是销售。

选哪条路线，官方 TIP 给了倾向：大多数 handoffs 场景用**单 Agent + 中间件**，更简单；只有在需要定制 Agent 实现（比如某个节点本身就是一张带反思或检索步骤的复杂图）时才用**多 Agent 子图**。

### swarm 库：降级为「读存量代码才需要懂」

上一版本节的主体是 `langgraph-swarm`。先给结论：2026-11-26 重取的 Multi-agent 总览与 Handoffs 两页都没有出现它，handoffs 的主线已经是上面两条路线；它的参考页与仓库 README 2026-11-26 已重取，下面的 API 细节已按这两处复核。新项目别选它，读存量代码时得认得它。

官方对 swarm 的定义（langgraph-swarm 仓库 README 原文）：A swarm is a type of multi-agent architecture where agents dynamically hand off control to one another based on their specializations. The system remembers which agent was last active——按专长动态移交控制权，系统记住上次活跃的是谁。参考页列出的 API：类 `SwarmState`，函数 `create_swarm`、`create_handoff_tool`、`add_active_agent_router`、`get_handoff_destinations`。最短形状（按官方 README 与 `create_swarm` 参考页的示例）：

```python
from langchain.agents import create_agent
from langgraph_swarm import create_handoff_tool, create_swarm

model = ...  # 待接入点：任何支持工具调用的模型实例（同上一节）
# 移交是一个工具：放在出让方的工具列表里，agent_name 写接手方的 name
alice = create_agent(
    model,
    tools=[create_handoff_tool(agent_name="Bob", description="Transfer to Bob")],
    system_prompt="客服：先接单答疑",
    name="Alice",
)
bob = create_agent(
    model,
    tools=[create_handoff_tool(agent_name="Alice", description="Transfer to Alice")],
    system_prompt="技术专家：接手升级问题",
    name="Bob",
)
# default_active_agent 传的是创建时声明的 name 字符串（"Alice"），不是 Python 变量名
app = create_swarm([alice, bob], default_active_agent="Alice").compile(checkpointer=...)  # checkpointer 见下
# 预期效果：alice 干完按专长把控制权移交给 bob（或反之）；create_swarm 返回的是 StateGraph，编译后才能跑
```

这里有个官方专门加 Important 提醒的坑：不加 checkpointer，多轮对话会「forget」which agent was last active——「记住谁在岗」靠的是 checkpointer 的持久化，不是框架魔法。原因看路线 B 就明白：在岗信息就是状态里的 `active_agent` 字段，状态不存，字段自然丢。checkpointer 是什么、怎么接，见 [09 持久化与人机协同](./09-持久化与人机协同.md)。

顺带清掉上一版的另一处口径：当时写「Handoffs 一节标注 Implementation Coming soon」，现在 Handoffs 页已有完整实现和两份完整示例，这句作废。

什么时候用 handoffs：轮次之间没有天然的总指挥、角色切换逻辑本身就是业务（转接、会诊、接力审稿）；或者要强制顺序约束。分工能画成流水线的，回上一节用 subagents。

**怎么验证**：两步。第一步，把路线 B 的 `transfer_to_sales` 里那条 `ToolMessage` 删掉再跑，亲眼看对话历史怎么变畸形；第二步，路线 A 去掉 `checkpointer=InMemorySaver()`，跑两轮，看第二步是不是退回了 `triage`。这两个坑读十遍文档不如亲手踩一次。

## 七、子图分层：Agent 本身是张图

前几节接的是 Agent 之间的线，这一节往下钻一层。**复杂系统里每个 Agent 常常自己也是一张图，嵌进父图当节点——这是复杂系统的组织方式，与微服务分层同构。** 父图管编排（谁接谁的班），子图管自己的内政（检索节点、审核节点、自己的条件边），两层各自演化。上层看拓扑、下层看实现，接口（状态）定清楚就行。

路线 B 已经是一个子图例子：`create_agent` 返回的是编译好的图，`builder.add_node("sales_agent", call_sales_agent)` 把它挂成父图节点。官方文档把这种用法的几条规则讲明了：

**状态怎么接**。子图扩展自己的状态字段，写法是继承 `AgentState`——路线 A 的 `SupportState`、路线 B 的 `MultiAgentState` 都是。父子两层靠同名的 state key 通信，这是层间唯一合法通道。所以官方迁移指引才说：层与层之间要共享 state key、或者每一层要各自独立的 checkpoint 命名空间时，别硬套 subagents 模式，用带子图节点的自定义 `StateGraph`。

**持久化怎么走**。子图默认是按调用持久化（per-invocation persistence）：自己不配 checkpointer，运行时继承父级的；`interrupt` 会一路冒到最外层（两条规则见第五节）。

**什么时候才用**：单个 Agent 的内部流程已经复杂到需要自己的节点和条件边；或者要把一张现成的图（比如官方 Agentic RAG 教程里那张「模型自己决定何时检索」的图——`generate_query_or_respond`、`grade_documents`、`rewrite_question`、`generate_answer` 四个节点，用 `add_conditional_edges` 分支）整体嵌进你的系统。代价也说清楚：嵌套之后调试要跨两层看状态，观测面变大。

**不想手搓嵌套的，用 Deep Agents**。GitHub README 的定位（2026-11-26 复核）是「an opinionated agent that runs out of the box」，并写明它是「a more opinionated harness on top of `create_agent`」，把 filesystem、sub-agents、context management、skills 一并打包。Multi-agent 总览页的 TIP 给了三档选择：要托管版就用 Managed Deep Agents（官方托管的高层 harness，自带 subagents、skills、planning、虚拟文件系统与上下文管理）；要最大灵活性就用 Deep Agents 自己托管；或者跑一个自定义的 Agent Server。Deep Agents 把子代理做成了一个参数：

```python
from deepagents import CompiledSubAgent, create_deep_agent
from langchain.agents import create_agent


def internet_search(query: str) -> str:
    """Run a web search."""
    return f"search results for {query}"


research_instructions = "You are a research coordinator."
your_model = "openai:gpt-6.1-sol"
specialized_tools: list = []

# Create a custom agent graph
custom_graph = create_agent(
    model=your_model,
    tools=specialized_tools,
    system_prompt="You are a specialized agent for data analysis...",
)

# Use it as a custom subagent
custom_subagent = CompiledSubAgent(
    name="data-analyzer",
    description="Specialized agent for complex data analysis tasks",
    runnable=custom_graph,
)

subagents = [custom_subagent]

agent = create_deep_agent(
    model="openai:gpt-6.1-sol",
    tools=[internet_search],
    system_prompt=research_instructions,
    subagents=subagents,
)
```

`subagents` 接受字典列表或 `CompiledSubAgent` 对象。字典写法的字段全表（官方 SubAgent 规格）：

| 字段 | 类型 | 必填 / 默认 | 说明 |
|---|---|---|---|
| `name` | `str` | 必填 | 唯一标识；主 Agent 调 `task()` 工具时用它；它会成为 `AIMessage` 与流式输出的元数据，用来区分不同 Agent |
| `description` | `str` | 必填 | 这个子 Agent 做什么；写具体、面向行动——主 Agent 靠它决定何时委派 |
| `system_prompt` | `str` | `isolated` 模式（默认）下必填 | 子 Agent 的指令；自定义 isolated 子 Agent 必须自己写，不从主 Agent 继承；`fork` 模式下保留父级 system prompt，这些指令随任务消息接在继承来的对话之后，保住父级已缓存的 prompt 前缀 |
| `mode` | `"isolated"` 或 `"fork"` | 可选，默认 `"isolated"` | `isolated` 只看到被委派的任务；`fork` 继承父级对话与 system prompt |
| `tools` | `list[Callable]` | 可选，默认继承主 Agent | 尽量精简；一旦指定就整体覆盖继承来的工具 |
| `model` | `str` 或 `BaseChatModel` | 可选，默认继承主 Agent | 可以是 `'provider:model'` 格式的字符串（如 `'openai:gpt-6.1-sol'`），也可以是 chat model 对象（`init_chat_model("gpt-6.1-sol")` 或 `ChatOpenAI(model="gpt-6.1-sol")`） |
| `middleware` | `list[Middleware]` | 可选 | 日志、限流之类的额外中间件；isolated 子 Agent 不继承主 Agent 的自定义中间件；会并进同步子 Agent 的中间件栈——`.name` 与默认项相同的实例原地替换，其余排在最后一个核心中间件之后、profile / prompt-caching / memory 之前 |
| `interrupt_on` | `dict[str, bool 或 InterruptOnConfig]` | 可选，默认继承主 Agent，子 Agent 的值覆盖默认 | 给特定工具配 human-in-the-loop；取值 `True`、`False` 或带 `allowed_decisions` 的 `InterruptOnConfig`；需要 checkpointer |
| `skills` | `list[str]` | 可选，不继承 | skills 源路径（例如 `["/skills/researcher/"]`）；有 skills 的子 Agent 跑自己独立的 `SkillsMiddleware`，加载状态完全隔离，父子互不可见 |
| `response_format` | `ResponseFormat` | 可选 | 结构化输出 schema；设了之后父级收到的是 JSON 而不是自由文本；接受 Pydantic 模型、`ToolStrategy(...)`、`ProviderStrategy(...)` 或原始 schema 类型 |
| `permissions` | `list[FilesystemPermission]` | 可选，默认继承主 Agent | 文件系统权限规则；一旦设置就整体替换父级 Agent 的权限 |

三个「覆盖」要认准方向：`tools` 与 `permissions` 是指定即整体替换，`middleware` 与 `skills` 是不继承，`interrupt_on` 是子级覆盖默认。

`CompiledSubAgent` 的字段少一半：`name`（必填）、`description`（必填）、`runnable`（必填，必须先 `.compile()` 的 LangGraph 图）、`mode`（可选，默认 `isolated`；`fork` 继承父级消息历史，但编译图自己的 system prompt 两种模式下都保留）。自己用 Graph API 搭图当子 Agent 时，图里必须有一个叫 `"messages"` 的 state key。

两个容易漏的默认行为：

- Deep Agents 会自动加一个同步的 `general-purpose` 子 Agent，除非你已经提供了同名同步子 Agent；它默认带文件系统工具。想替换就传自己的 `general-purpose`；想改名或改提示词，在 harness profile 上设 `general_purpose_subagent=GeneralPurposeSubagentProfile(...)`。
- 想彻底关掉委派，要做两件事：在 harness profile 上设 `general_purpose_subagent=GeneralPurposeSubagentProfile(enabled=False)`，并且 `create_deep_agent` 的 `subagents=` 不传任何同步子 Agent。只有至少存在一个同步子 Agent 时，Deep Agents 才挂 `SubAgentMiddleware`（连同 `task` 工具）。官方 TIP 特别提醒：别用 `excluded_middleware` 做这件事——`SubAgentMiddleware` 是必需的脚手架，列进去会抛 `ValueError`。

这一页讲的是同步子 Agent（supervisor 阻塞到子 Agent 结束）；长任务、并行工作流、需要中途转向与取消的场景，官方另有 Async subagents 一页。什么时候该用子 Agent（官方清单）：多步任务会撑乱主 Agent 上下文；需要专门指令或工具的领域；任务需要不同的模型能力；想让主 Agent 专注高层协调。不该用：简单的单步任务；需要保留中间上下文时；开销大于收益时。Deep Agents 的全貌见 [13 Deep Agents](./13-Deep-Agents.md)。

**怎么验证**：单独 invoke 子图节点，确认它的私有状态字段不外泄、该回传的字段正常回传。层与层之间只有声明过的状态是合法通道，边界测试在图嵌图的结构里比单体图里更重要。

## 八、router、skills 与 custom workflow

另外三种模式各给要点，够你判断「要不要换成它」。

### router：一步分类再派发

路由步把输入分类、派给专门 Agent，适合有清晰「垂直领域」（各自需要专属 Agent 的独立知识域）的场景。三条特征：路由器拆解查询；零个或多个专门 Agent 并行执行；结果综合成一个连贯回答。什么时候用：有清晰的垂直领域；要并行查多个来源；要把结果综合成一个回答。

实现只有两个形状——派给单个 Agent 用 `Command`，并行扇出用 `Send`：

```python
from langgraph.types import Command

def route_query(state: State) -> Command:
    """Route to the appropriate agent based on query classification."""
    active_agent = classify_query(state["query"])
    return Command(goto=active_agent)
```

```python
from typing import TypedDict
from langgraph.types import Send

class ClassificationResult(TypedDict):
    query: str
    agent: str

def route_query(state: State):
    """Route to relevant agents based on query classification."""
    classifications = classify_query(state["query"])
    # Fan out to selected agents in parallel
    return [
        Send(c["agent"], {"query": c["query"]})
        for c in classifications
    ]
```

`Send` 的机制（官方 Graph API 文档）：从条件边返回一个或多个 `Send`，每个指定目标节点与这一次调用的输入，LangGraph 并行跑这些调用；worker 不接收完整图状态；多个 worker 写同一个 state key 时要配 reducer（例如拼接列表），否则结果互相覆盖。

router 分无状态与有状态两种。无状态：每个请求独立路由，调用之间没有记忆。有状态：跨请求维护对话历史——官方给了两种做法，也给了警告。

- **工具包装**（最简单）：把无状态路由器包成工具，让一个对话 Agent 来调。对话 Agent 管记忆与上下文，路由器保持无状态，省掉「跨多个并行 Agent 管理对话历史」的复杂度：

```python
@tool
def search_docs(query: str) -> str:
    """Search across multiple documentation sources."""
    result = workflow.invoke({"query": query})
    return result["final_answer"]

# Conversational agent uses the router as a tool
conversational_agent = create_agent(
    model,
    tools=[search_docs],
    system_prompt="You are a helpful assistant. Use search_docs to answer questions."
)
```

- **完整持久化**：路由器自己维护状态，用 persistence 存消息历史；路由到某个 Agent 时从 state 里取历史、有选择地放进它的上下文——官方称之为上下文工程的一个杠杆。

WARNING（官方）：有状态 router 需要自己做历史管理。路由器跨轮切换 Agent 时，各 Agent 口吻与提示词不同，用户会觉得对话不连贯；并行调用时还得在路由器层维护历史（输入与综合后的输出），并把它用在路由逻辑里。官方的建议是改用 handoffs 或 subagents——两者对多轮对话的语义更清晰。

router 与 supervisor 怎么选（官方 TIP）：输入类别清晰、想要确定性或轻量分类，用 router；需要灵活的、对话感知的编排——LLM 根据不断变化的上下文决定下一步——用 supervisor。

### skills：单 Agent 按需加载专门化

专门能力打包成可调用的「skill」，主要是提示词驱动的专门化，Agent 按需调用。五条特征：提示词驱动；渐进披露（按上下文或用户需要才变得可用）；团队可分发；轻量组合（比完整子 Agent 简单）；能引用脚本、模板等资源。什么时候用：想让单个 Agent 有很多种专门化；不需要在 skill 之间强制特定约束；不同团队要各自独立开发能力。

```python
from langchain.tools import tool
from langchain.agents import create_agent

@tool
def load_skill(skill_name: str) -> str:
    """Load a specialized skill prompt.

    Available skills:
    - write_sql: SQL query writing expert
    - review_legal_doc: Legal document reviewer

    Returns the skill's prompt and context.
    """
    # Load skill content from file/database
    ...

agent = create_agent(
    model="gpt-6.1-sol",
    tools=[load_skill],
    system_prompt=(
        "You are a helpful assistant. "
        "You have access to two skills: "
        "write_sql and review_legal_doc. "
        "Use load_skill to access them."
    ),
)
```

这跟第三节「Skills 调用少但 token 高」是同一件事的两面：skill 加载后就留在对话历史里，省了调用，费了上下文。官方给了三个扩展方向：动态工具注册（加载 `database_admin` skill 的同时注册备份、恢复、迁移等工具）；分层 skill（`data_science` 再带出 `pandas_expert` 等子 skill）；引用感知（每个 skill 只有一个 prompt，但 prompt 可以指向其它资源的位置与使用时机）。

### custom workflow：确定性逻辑与 Agent 行为混排

用 LangGraph 自定义执行流，完全控制图结构——顺序、条件分支、循环、并行都行，其它模式都能作为节点嵌进来。什么时候用：标准模式不合身；要把确定性逻辑与 Agent 行为混排；复杂路由或多阶段处理。每个节点可以是简单函数、一次 LLM 调用、或一整个带工具的 Agent。

```python
from langchain.agents import create_agent
from langgraph.graph import StateGraph, START, END

agent = create_agent(model="openai:gpt-6.1-sol", tools=[...])

def agent_node(state: State) -> dict:
    """A LangGraph node that invokes a LangChain agent."""
    result = agent.invoke({
        "messages": [{"role": "user", "content": state["query"]}]
    })
    return {"answer": result["messages"][-1].content}

# Build a simple workflow
workflow = (
    StateGraph(State)
    .add_node("agent", agent_node)
    .add_edge(START, "agent")
    .add_edge("agent", END)
    .compile()
)
```

官方 RAG 流水线示例把节点分成了三类，这个分法值得记：模型节点（改写查询，用结构化输出）、确定性节点（向量相似度检索，不涉及 LLM）、Agent 节点（基于检索到的上下文推理，还能通过工具补取信息）。步骤之间靠 LangGraph state 传结构化字段（示例里是 `question`、`rewritten_query`、`documents`、`answer`）。示例用的是 `InMemoryVectorStore`，官方注明生产环境要换成持久化向量库。

### 一张表收尾

| 你的局面 | 选它 | 别选 |
|---|---|---|
| 多个彼此独立的领域，要中心化控制，子 Agent 不用直接对话 | subagents | router（它不维护对话状态） |
| 同一会话反复做同类请求 | handoffs 或 skills（有状态，省调用） | subagents、router（每轮重来） |
| 一个问题要查多个领域，可以并行 | subagents 或 router | handoffs（只能串行） |
| 强顺序约束，或 Agent 要直接跟用户多轮对话 | handoffs | router |
| 输入类别清晰，要确定性或轻量分类 | router | supervisor |
| 单 Agent 要很多种专门化，彼此之间不用强制约束 | skills | 拆子 Agent |
| 确定性步骤与 Agent 步骤要混排 | custom workflow | 硬套标准模式 |

## 九、可跑的 demo：subagents 模式的 supervisor

把第五节的「迁移后」补全成能直接跑的文件：

```python
# supervisor_subagents.py —— subagents 模式的 supervisor：主 Agent + 包成工具的子 Agent
# 对照官方 langgraph-supervisor 迁移指引（2026-11-23 抓取）
from langchain.agents import create_agent
from langchain.chat_models import init_chat_model
from langchain.tools import tool
from langgraph.checkpoint.memory import InMemorySaver

model = init_chat_model("openai:gpt-6.1-sol")   # 待接入点：换成你账号可用的模型

@tool
def web_search(query: str) -> str:              # 演示桩：换成你的真检索工具
    """Search the web for current information."""
    return "（检索结果）"

@tool
def add(a: float, b: float) -> float:
    """Add two numbers."""
    return a + b

@tool
def multiply(a: float, b: float) -> float:
    """Multiply two numbers."""
    return a * b

# 两个专家：工具集与系统提示词互不重叠——拆分的全部意义就在这两处隔离
research_agent = create_agent(model=model, tools=[web_search],
                              system_prompt="You are a research expert.")
math_agent = create_agent(model=model, tools=[add, multiply],
                          system_prompt="You are a math expert.")

@tool("research_expert", description="Research expert for current events and web lookups.")
def call_research_agent(query: str) -> str:
    result = research_agent.invoke({"messages": [{"role": "user", "content": query}]})
    return result["messages"][-1].content

@tool("math_expert", description="Math expert for calculations.")
def call_math_agent(query: str) -> str:
    result = math_agent.invoke({"messages": [{"role": "user", "content": query}]})
    return result["messages"][-1].content

supervisor = create_agent(
    model=model,
    tools=[call_research_agent, call_math_agent],
    system_prompt="Route research questions to research_expert and math to math_expert.",
    checkpointer=InMemorySaver(),   # 只有最外层带 checkpointer
)

config = {"configurable": {"thread_id": "1"}}
result = supervisor.invoke(
    {"messages": [{"role": "user", "content": "先查清 LangGraph 是什么，再算 17 乘 23"}]},
    config,
)
print(result["messages"][-1].content)
# 预期效果：接上真实模型后运行——主 Agent 调 research_expert 派检索、调 math_expert 派计算，
# 两个工具可以在同一轮并行发出；拿回结果后由主 Agent 汇总作答。
```

**手写版**：要懂原理就自己搭一张图。上一版的骨架仍然成立——一个调度节点 + 两个专家子图 + 条件边路由，只是专家创建换成了 `create_agent`：

```python
# supervisor_min.py —— 手写 supervisor 最小骨架：调度节点 + 两个专家子图 + 条件边路由
from langchain.agents import create_agent
from langchain.tools import tool
from langgraph.graph import END, START, MessagesState, StateGraph
from pydantic import BaseModel, Field

model = ...  # 待接入点：跑之前必须定义，否则整段抛 NameError

@tool
def web_search(query: str) -> str:              # 演示桩：换成你的真检索工具
    """Search the web."""
    return "（检索结果）"

@tool
def run_python(code: str) -> str:               # 演示桩：换成你的真执行工具
    """Run Python code and return the output."""
    return "（执行结果）"

# 两个专家：工具集与提示词互不重叠
researcher = create_agent(model, tools=[web_search],
                          system_prompt="只负责检索汇总资料，不写代码")
coder = create_agent(model, tools=[run_python],
                     system_prompt="只负责写代码执行验证，不上网")

class TeamState(MessagesState):                 # 扩状态的写法同官方 class SupportState(AgentState)
    next: str                                   # 调度席的派工决定：researcher / coder / FINISH

class NextDecision(BaseModel):                  # 调度员的裁决契约：三选一
    next: str = Field(description="researcher、coder、FINISH 之一")

def decide_next(messages):
    # 最小实现：把对话再递给一次模型当调度员，用结构化输出把裁决钉死成三选一
    plan = model.with_structured_output(NextDecision).invoke([
        {"role": "system",
         "content": "你是调度员。根据对话决定下一步交给谁，只准三选一。"},
        messages[-1],
    ])
    return plan.next

def supervisor(state: TeamState):
    return {"next": decide_next(state["messages"])}

def route(state: TeamState):
    return state["next"] if state["next"] != "FINISH" else END

g = StateGraph(TeamState)
g.add_node("supervisor", supervisor)
g.add_node("researcher", researcher)            # 专家本身是子图，直接当父图节点挂进去
g.add_node("coder", coder)
g.add_edge(START, "supervisor")
g.add_conditional_edges("supervisor", route,
                        {"researcher": "researcher", "coder": "coder", END: END})
g.add_edge("researcher", "supervisor")          # 干完回调度席：收工还是再派，由它说了算
g.add_edge("coder", "supervisor")
app = g.compile()

result = app.invoke({"messages": [{"role": "user",
                                   "content": "先查清 LangGraph 是什么，再写段代码打印验证"}]})
print(result["messages"][-1].content)
# 预期效果：接上真实模型后运行——调度席先派 researcher 检索汇总，再派 coder 写代码验证，
# 最后 FINISH 收工；专家子图的 messages 自动汇入共享状态。
```

这副骨架是几种拓扑的交集：专家是子图（第七节），调度走条件边（subagents 的中心化），想把「回调度席」的边换成移交工具，它就成了 handoffs 的路线 B。改造都是两步的事——先跑通骨架，再谈拓扑选型。

**怎么验证**：把两个专家的工具列表对调再跑一遍，观察调度席开始派错活——你会立刻理解为什么「工具隔离」是拆分的核心收益。

## 十、跟另外三家对齐概念

编队不是 LangChain 独有。读另外三家时别从 API 入手，先套三个问题，模式一认就对上了：

1. **路由权在谁手里**——一个中心（subagents）、在岗者自己（handoffs）、还是一步分类（router）？
2. **交接带什么**——全量历史、最后一条、还是只有任务描述？工具调用有没有用 `ToolMessage` 收尾？
3. **状态存哪、靠什么续**——有没有一个相当于 `thread_id` 的东西，让「谁在岗」能跨轮次记住？

| 编队方式 | 对照时套用的模式 | 本篇能确认的 | 细节看 |
|---|---|---|---|
| LangChain subagents / handoffs / router / skills / custom workflow | — | 见上文 | 本篇 |
| OpenAI Agents SDK handoffs | handoffs | 官方 Handoffs 页原话：handoffs 一词由 OpenAI 提出，指用工具调用（例如 `transfer_to_sales_agent`）在 Agent 或状态之间转移控制权 | 框架横评见 [11 框架全景与选型](./11-框架全景与选型.md) |
| Claude Code Agent Teams | 用上面三个问题去对：是中心调度还是自由移交、共享什么状态 | 本篇资料里没有它的命令与参数，这里不替它下结论 | [Claude Code · Subagent](../claude-code/08-Subagent.md) |
| Hermes 委派 | 同样对三个问题：委派出去的是任务描述还是完整上下文、结果怎么收 | 同上 | [Hermes · 架构与 Agent 循环](../hermes/04-架构与Agent循环.md) |

不管哪家，取舍是同一条：中心化控制清楚、能并行，但每次多绕一趟；自由移交省调用、对话顺，但只能串行，而且交接内容得自己管好。

## 十一、不为分而分的三个信号

**拆分是手术，不是装饰。** 三个信号出现任何一个，先把拆分方案搁下：

**信号一：说不出隔离了什么。** 问每个 Agent 的提示词、工具集、上下文预算各有什么不同，答不上来就是复制不是拆分。官方把 multi-agent 的中心定为 context engineering，反着读就是：没有上下文差异的拆分毫无意义。

**信号二：失败原因在质量，药方却开成了数量。** 复盘发现是工具描述含糊、提示词没写清，却选择再加一个 Agent——数量治不了质量的病，只会把同一个问题复制到更多地方。

**信号三：画不出交接协议。** 谁在什么时候把什么交给谁、交接时历史带多少——官方把 full_history / last_message 的取舍留给你的工具包装函数、把带 `ToolMessage` 的 `Command` 定为 handoff 的形状，说明交接是这门手艺最难的部分；交接图都画不出来就拆，拆完调试面直接翻倍。

最后补一句分工：这套「哪些拆、哪些绝不拆」的判断落到真实工程的动态工作流与批量并行里怎么用，作者在新书里拿真实项目走过一遍，本篇只管框架本身。回到开头那句话——默认单 Agent 多工具，拆分的正当理由是上下文隔离。而拆完之后你要的三件事：断点续跑（Durable execution）、人审卡点（Human-in-the-loop）、全程可观测（Debugging with LangSmith），分别去 [15 Durable Execution](./15-Durable-Execution.md)、[09 持久化与人机协同](./09-持久化与人机协同.md)、[16 LangSmith 观测与评测](./16-LangSmith观测与评测.md) 接上。

## 十二、踩坑表

| 症状 | 原因 | 解法 |
|---|---|---|
| 照教程装了 `langgraph-supervisor`，跑是能跑，但行为再也没人修 | 官方已明确该包不再积极维护 | 按第五节迁到 subagents 模式：`create_agent` + 包成 `@tool` 的子 Agent |
| handoff 之后模型报错，或对话历史看着残缺 | handoff 工具更新了 messages 却没回 `ToolMessage`，工具调用有头无尾 | 返回的 `Command` 里带上 `ToolMessage(content=..., tool_call_id=runtime.tool_call_id)` |
| 多轮对话第二轮忘了谁在岗，退回了初始 Agent | 「在岗」只是状态里的 `active_agent` / `current_step`，没接 checkpointer 状态就丢了 | `compile(checkpointer=...)` 或 `create_agent(checkpointer=...)`，调用时带 `thread_id` |
| 子 Agent 工具里的 `interrupt` 恢复不了，`__interrupt__` 没出现在最外层 | 子 Agent 自己配了 checkpointer，或外层调用没带 `thread_id` | 只给最外层图配 checkpointer；外层 `invoke` / `stream_events` 的 `configurable` 里带 `thread_id` |
| 多领域对比任务又慢又贵 | 用了 handoffs：只能串行，历史越滚越大 | 换 subagents 或 router 并行（官方对比：5 次约 9K 对 7 次以上约 14K 以上） |
| 多轮对话里各 Agent 口吻打架、对话不连贯 | 用了有状态 router，历史得自己管 | 官方建议换 handoffs 或 subagents；或者把无状态 router 包成工具交给一个对话 Agent |
| 拆完成本翻倍、效果没变 | 几个「Agent」共享同一份提示词与工具列表 | 合回去，先修工具描述与提示词 |
| Deep Agents 想关掉子 Agent，把 `SubAgentMiddleware` 放进 `excluded_middleware` | 它是必需的脚手架 | 走 `GeneralPurposeSubagentProfile(enabled=False)`，并且不传同步子 Agent |

## 关联篇目

- [07 用 LangGraph 造 Agent](./07-用LangGraph造Agent.md)：单 Agent 造扎实了，才轮到谈编队。
- [09 持久化与人机协同](./09-持久化与人机协同.md)：让图停下来等人——swarm 记住「谁在岗」、子 Agent 里的 `interrupt` 冒到最外层，靠的都是 checkpointer 与 `thread_id`。
- [12 Agent 与中间件](./12-Agent与中间件.md)：handoffs 路线 A 用的 `@wrap_model_call` 与 `request.override(...)`。
- [13 Deep Agents](./13-Deep-Agents.md)：不想手搓子代理时的上层封装。

## 参考来源

- LangChain · Multi-agent：https://docs.langchain.com/oss/python/langchain/multi-agent （2026-11-23 抓取）
- LangChain · Subagents：https://docs.langchain.com/oss/python/langchain/multi-agent/subagents （2026-11-23 抓取）
- LangChain · Handoffs：https://docs.langchain.com/oss/python/langchain/multi-agent/handoffs （2026-11-23 抓取）
- LangChain · Router：https://docs.langchain.com/oss/python/langchain/multi-agent/router （2026-11-23 抓取）
- LangChain · Skills：https://docs.langchain.com/oss/python/langchain/multi-agent/skills （2026-11-23 抓取）
- LangChain · Custom workflow：https://docs.langchain.com/oss/python/langchain/multi-agent/custom-workflow （2026-11-23 抓取）
- LangChain · Migrate from langgraph-supervisor：https://docs.langchain.com/oss/python/migrate/langgraph-supervisor （2026-11-23 抓取）
- Deep Agents · Subagents：https://docs.langchain.com/oss/python/deepagents/subagents （2026-11-23 抓取）
- LangGraph · Use Send and Command：https://docs.langchain.com/oss/python/langgraph/graph-api-send-command （2026-11-23 抓取）
- langgraph-supervisor 仓库：https://github.com/langchain-ai/langgraph-supervisor-py （2026-11-23 抓取）
- langgraph-supervisor 参考手册：https://reference.langchain.com/python/langgraph-supervisor/ （2026-11-26 复核）
- langgraph-swarm 参考手册：https://reference.langchain.com/python/langgraph-swarm/ （2026-11-26 复核）
- LangGraph GitHub：https://github.com/langchain-ai/langgraph （2026-11-26 复核）
- LangGraph · Agentic RAG 教程：https://docs.langchain.com/oss/python/langgraph/agentic-rag （2026-11-26 复核）

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
