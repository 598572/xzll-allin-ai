# AI Agent 开源项目速查表（42 个项目，按类别分组）

> 整理自《AI Agent 相关知识扫盲：16 个概念 + 11 张图 + 38 个开源项目推荐》（后扩充至 42 个）。
>
> **这一篇解决什么问题**：收藏了一堆「AI 开源项目必看」还是不知道该装哪个？本篇不按 Star 排榜，把 42 个主流项目按 Agent 体系里的「能力位」分类——你卡在哪个环节（Token、记忆、工具、编排、协作……）就查哪一类，每条都带安装命令、仓库链接和适用场景，装两三个就能跑通一条最小 Agent 链路。
>
> **对照 github.com 各项目主页核实（2026-08-27）。** Star 数为核实当日抓取的约数；Fork 列为早期整理值，仅供量级参考，以仓库为准。除 Flowise（2026-08-13 归档，已在下表标注）外，其余仓库确认存活、未归档。

---

## 作者观点：为什么要推荐这 42 个项目

先说个尴尬场景：你是不是也经历过“收藏了 20 篇『AI 开源项目必看』，结果真要动手时还是不知道该装哪个”？AI Agent 这一年从概念走到了实战，GitHub 上相关项目多到看不完，但你缺的不是“更多清单”，而是一张能对着自己需求查的图。

这份清单就不按 Star 数排榜了，按**概念到项目的强相关性**筛——每个项目都能挂到 Agent 体系里的一个具体能力位（分词、微调、记忆、工具调用、编排、协作、可观测……），你卡在哪个环节，就去对应类别里挑，看了就知道它解决什么问题。

筛选标准：

1. **概念强相关**：项目必须能挂到 Agent 的某个具体概念上（Token、RAG、记忆、MCP、Multi-Agent……），不收“AI 工具箱”这种大杂烩。
2. **热度门槛**：GitHub Star / Fork 反映社区真实使用度，但只取约数，因为数字一直在涨。
3. **覆盖完整链路**：从最底层的 Token 分词，到最上层的 Multi-Agent 协作和可观测，每个关键位置都有代表项目。

一句话总结这 42 个项目的关系：**Agent = 模型 + 规划 + 记忆 + 工具调用**，剩下那些项目都是在给这个公式添砖加瓦——分词和微调管“模型”，RAG 和记忆管“记忆”，Tool Use / MCP / Browser Use 管“工具调用”，LangGraph / ReAct 管“规划”，Skills 技能包装的是“做事的流程与方法”，Multi-Agent 框架管协作，可观测和护栏管兜底。

光看不动手没用。下面先给一条“十分钟上手”路径，装两三个就能跑通一条最小链路，再往下看全表。

---

## 十分钟上手：装 3 个，跑通最小 Agent 链路

别从底层开始啃。想快速感受“Agent 到底能干嘛”，装这三个就够了——一个管算账、一个管记忆、一个管干活的浏览器：

| 场景 | 装什么 | 命令 | 装完怎么验证 |
|---|---|---|---|
| 先算清楚 Token 账 | tiktoken | `pip install tiktoken` | `python -c "import tiktoken; enc=tiktoken.get_encoding('cl100k_base'); print(len(enc.encode('你好世界')))"` |
| 给 Agent 配长期记忆 | Mem0 | `pip install mem0ai` | `python -c "import mem0; print(mem0.__version__)"` |
| 让 Agent 自己操作浏览器 | browser-use | `pip install browser-use` | `python -c "import browser_use; print('ok')"` |

三条命令跑通，你已经亲手搭了“Token 算账 → 记忆 → 浏览器干活”三层。想再往上走，看下表按需加装。注意：这些只是**安装命令**，真正跑起来每个项目都要按各自 README 配置 API key 或模型，下面全表每条都给了仓库链接，点进去照着 README 做就行。

---

## 速查表（按类别分组）

> Star 为 2026-08-27 从 GitHub 各仓库主页核实的约数，Fork 是早期整理值；都只作热度参考，实际数字会持续增长。

### 类别 1：Token / 分词（3 个）

模型只认数字，分词器决定上下文能塞多少、API 怎么计费、回复有多快。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **tiktoken** | OpenAI 出的 Token 计数器 | 算 OpenAI 模型的 Token 数 | https://github.com/openai/tiktoken | 约 19.1K / 1.5K |
| **SentencePiece** | Google 的经典子词分词算法 | 看通用分词器底层实现 | https://github.com/google/sentencepiece | 约 12.0K / 1.4K |
| **Tokenizers** | Hugging Face 的高性能分词器 | 高性能通用 tokenizer | https://github.com/huggingface/tokenizers | 约 11.0K / 1.1K |

### 类别 2：训练 / 微调（3 个）

同一个模型写代码聪明、问冷门问题就瞎编，差别就在微调。预训练烧钱，微调烧的是垂直数据。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **LLaMA-Factory** | 一站式微调主流开源模型 | 微调 LLaMA / Qwen 等主流模型 | https://github.com/hiyouga/LLaMA-Factory | 约 74.4K / 8.8K |
| **Unsloth** | 低成本、高速微调 | 训练加速、低成本微调 | https://github.com/unslothai/unsloth | 约 74.9K / 6.0K |
| **TRL** | Hugging Face 的 SFT（监督微调）/ RLHF（人类反馈强化学习）流程 | 偏 RLHF / SFT / 偏好优化 | https://github.com/huggingface/trl | 约 19.2K / 2.8K |

> 提醒（2026-08-27 核实）：Unsloth 核心包 Apache-2.0，但桌面 UI（Unsloth Studio）是 AGPL-3.0，商用注意区分。

### 类别 3：推理模型（1 个）

把长链推理练进模型里，不用再写“一步一步想”。提醒一句：DeepSeek-R1 是“发布即归档”型仓库，自 2025 年 4 月后基本不再更新（2026-08-27 核实最后一次推送为 2025-04），追新版推理模型要看 DeepSeek 官方发布渠道。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **DeepSeek-R1** | 开源推理模型的代表 | 研究 / 使用开源推理模型 | https://github.com/deepseek-ai/DeepSeek-R1 | 约 92.0K / 11.7K |

### 类别 4：RAG / 检索增强（3 个）

让 AI 回答之前先查资料，相当于开卷考试。最新的 Agentic RAG 让 Agent 自己决定要不要查、查几轮。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **RAGFlow** | 深度文档解析 + RAG 工作流 | 深度文档理解的 RAG | https://github.com/infiniflow/ragflow | 约 89.4K / 9.6K |
| **LlamaIndex** | 数据连接、索引、检索编排 | RAG 框架标杆，数据连接 | https://github.com/run-llama/llama_index | 约 51.9K / 7.6K |
| **Haystack** | 传统检索问答工程框架 | 传统检索问答工程 | https://github.com/deepset-ai/haystack | 约 26.3K / 2.9K |

### 类别 5：向量库 / 检索底座（1 个）

做 RAG 你迟早要回答一个问题：“那堆文档的向量存哪？”——向量库就是干这个的。本地实验选 Chroma 就够了，一条 `pip install chromadb` 起来，别一上来就上云。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **Chroma** | 本地向量库和检索实验 | 本地向量库 / 检索实验 | https://github.com/chroma-core/chroma | 约 29.2K / 2.3K |

### 类别 6：记忆（3 个）

Agent 干活得有记忆：短期记忆管当前这摊事，长期记忆把偏好存下来。每开新对话不重头来过，靠的就是这一层。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **Mem0** | Agent 长短期记忆 | Agent 长短期记忆方案 | https://github.com/mem0ai/mem0 | 约 64.2K / 6.7K |
| **Letta** | 长期记忆 + 有状态 Agent | 完整的长期记忆 / 有状态 Agent | https://github.com/letta-ai/letta | 约 24.5K / 2.5K |
| **Zep** | 记忆服务化 | 偏记忆服务化 | https://github.com/getzep/zep | 约 4.9K / 0.6K |

> 提醒（2026-08-27 核实）：Letta 主仓库 `letta-ai/letta` 已转为项目落地页，活跃开发迁到 `letta-ai/letta-code`——要动手请走新仓库。

### 类别 7：Tool Use / Agent SDK（3 个）

模型自己不执行函数，它只决定“该调哪个函数”，真正执行的是外面的程序。这就是 Function Calling。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **OpenAI Agents SDK** | Agent / 工具调用 / handoff（子代理间任务移交）封装 | 看 SDK 层怎么封装 Agent | https://github.com/openai/openai-agents-python | 约 29.0K / 4.2K（MIT） |
| **Claude Agent SDK** | Anthropic 官方的 Agent SDK（Python 版） | 拿 Claude Code 同款引擎做二次开发 / 自动化 | https://github.com/anthropics/claude-agent-sdk-python | 约 8.0K（MIT） |
| **Pydantic AI** | 类型安全的 Agent 开发 | 类型安全的 Agent 开发 | https://github.com/pydantic/pydantic-ai | 约 19.5K / 2.2K（MIT） |

### 类别 8：MCP — 工具调用标准化（2 个）

接一个新工具就写一套代码太烦，MCP 是 Function Calling 的标准化版本。Agent 连工具靠 MCP（像 USB-C），Agent 连 Agent 靠 A2A（像蓝牙）。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **awesome-mcp-servers** | MCP Server 生态目录 | 找 MCP Server 生态 | https://github.com/punkpeye/awesome-mcp-servers | 约 92.9K / 15.1K |
| **modelcontextprotocol/servers** | 官方 MCP Server 示例 | 看官方 Server 实现示例 | https://github.com/modelcontextprotocol/servers | 约 89.9K / 11.0K |

### 类别 9：Browser Use / 浏览器自动化（3 个）

有些事没 API 可调，得像人一样看屏幕、点按钮、填表单。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **browser-use** | Agent 操作浏览器（Star 已破 11 万） | 让 Agent 在浏览器里干活 | https://github.com/browser-use/browser-use | 约 111.3K / 12.2K |
| **Playwright** | 微软的浏览器自动化和回归验证 | 浏览器自动化 / 回归验证 | https://github.com/microsoft/playwright | 约 95.2K / 5.9K |
| **Selenium** | 经典浏览器自动化 | 经典浏览器自动化方案 | https://github.com/SeleniumHQ/selenium | 约 34.4K / 8.7K |

### 类别 10：Agent / 端到端 Agent 产品（1 个）

普通聊天是一问一答，Agent 是给任务自己搞定。Agent = 模型 + 规划 + 记忆 + 工具调用。OpenClaw 是目前最典型的参照物：自托管个人 Agent，接进 WhatsApp / Telegram / Slack 这类消息渠道就干活，靠 5000+ 社区技能扩展能力。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **OpenClaw** | 自托管个人 Agent，接消息平台即用（MIT，2026-08-27 核实） | 看典型 Agent 产品形态；个人助理落地 | https://github.com/openclaw/openclaw | 约 387.8K / 81.4K |

### 类别 11：Agent 框架 / 编排（2 个）

想让 Agent 不只是“问一句答一句”，而是自己拆步骤、干活、看结果、再决定下一步，你就需要编排框架——ReAct 循环（想一想、做一步、看结果、再想下一步）的工程化实现。LangChain 是“生态入口”，什么都能接但抽象层厚；真做有状态、可循环的多步任务，我更推荐直接上 LangGraph——它把流程画成状态图，看得见、可控制。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **LangChain** | LLM 应用生态入口 | LLM 应用生态入口 | https://github.com/langchain-ai/langchain | 约 145.1K / 23.1K |
| **LangGraph** | 状态图 / 循环 / 可控 Agent | 状态机 / 循环编排，更贴近 Agent | https://github.com/langchain-ai/langgraph | 约 40.5K / 5.8K |

### 类别 12：Multi-Agent / 多 Agent 协作（4 个）

一个人能力再强也有上限，让多个 Agent 组队干活。常见编排：顺序（流水线）、并行（汇总）、层级（主管拆活）。两个选型提醒：其一，微软官方已确认 AutoGen 与 Semantic Kernel 合并为 Microsoft Agent Framework，旧仓库进维护模式，新项目直接评估 MAF（[迁移指南](https://learn.microsoft.com/zh-cn/agent-framework/migration-guide/from-autogen)）；其二，MetaGPT 进入 2026 年后更新节奏明显放缓（2026-08-27 核实最后一次推送为 2026 年 1 月），选型时留意。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **Paperclip** | “零人公司”、Agent 公司化编排 | Agent 公司化编排 / 最热新项目之一 | https://github.com/paperclipai/paperclip | 约 79.5K / 13.2K |
| **MetaGPT** | 多 Agent 软件开发流程 | 多 Agent 软件开发流程 | https://github.com/FoundationAgents/MetaGPT | 约 70.1K / 8.8K |
| **AutoGen** | 微软的多 Agent 对话与协作（已并入 Microsoft Agent Framework） | 存量项目维护、看历史设计 | https://github.com/microsoft/autogen | 约 60.6K / 8.9K |
| **CrewAI** | 角色分工式多 Agent | 简单的角色分工式多 Agent | https://github.com/crewAIInc/crewAI | 约 57.7K / 7.5K |

### 类别 13：A2A — Agent 间通信协议（1 个）

MCP 解决 Agent 怎么调工具，A2A 解决 Agent 怎么跟另一个 Agent 说话——不同框架的 Agent 互相发现、通信、协作。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **A2A Protocol** | Agent 之间通信协议（2025-06 起已移交 Linux Foundation 治理） | Agent 之间通信协议 | https://github.com/a2aproject/A2A | 约 25.5K / 2.5K |

### 类别 14：评测 / 反思（3 个）

人做完题会检查一遍，Agent 也该会。评测框架让 Agent 的输出可量化、可对比。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **promptfoo** | Prompt 和 Agent 输出评测 | 测 Prompt / Agent 输出 | https://github.com/promptfoo/promptfoo | 约 24.6K / 2.0K |
| **DeepEval** | LLM / RAG / Agent 测试 | LLM / RAG / Agent 测试 | https://github.com/confident-ai/deepeval | 约 17.9K / 1.5K |
| **Ragas** | RAG 质量评估 | RAG 质量评估 | https://github.com/explodinggradients/ragas | 约 15.5K / 1.5K |

### 类别 15：可观测 / 反馈闭环（2 个）

Agent 在生产环境里跑不稳，靠的是工程手段兜底。可观测看调用链路，反馈闭环收数据迭代。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **Langfuse** | LLM 调用链路、反馈、评估 | LLM 调用链路 / 反馈 / 评估 | https://github.com/langfuse/langfuse | 约 33.8K / 3.0K |
| **Phoenix** | LLM 可观测和实验分析 | LLM 可观测 / 实验分析 | https://github.com/Arize-ai/phoenix | 约 11.2K / 0.9K |

> 提醒（2026-08-27 核实）：Phoenix 用 Elastic License 2.0（ELv2），不是标准开源协议，商用前先过一遍条款。Langfuse 主体 MIT、`ee/` 目录例外。

### 类别 16：幻觉 / 护栏（1 个）

大模型是概率预测器，会编出看起来合理其实是错的内容。护栏框架做输出校验和约束。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **Guardrails AI** | 输出校验、约束和护栏 | 给 LLM 输出加校验和约束 | https://github.com/guardrails-ai/guardrails | 约 7.3K / 0.6K |

### 类别 17：低代码 Agent 平台（3 个）

不想写代码也能搭 Agent，可视化拖拽。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **Langflow** | 可视化搭建 Agent / RAG | 可视化搭 Agent / RAG | https://github.com/langflow-ai/langflow | 约 153.7K / 9.3K |
| **Dify** | 企业级 LLM 应用平台 | 企业级 LLM 应用平台 | https://github.com/langgenius/dify | 约 153.6K / 22.9K |
| **Flowise** | 拖拽式 LLM 工作流（⚠️ 已归档） | 看历史设计 / 存量项目维护 | https://github.com/FlowiseAI/Flowise | 约 55.4K / 24.5K |

> 提醒（2026-08-27 核实）：Flowise 已于 2026-08-13 归档（read-only），新项目别选它，看历史设计可以。三个里真要选，个人/小团队上 Langflow（MIT 更宽松），企业级上 Dify——但注意 Dify 是“基于 Apache-2.0 加附加条款”的自定义协议，商用前读一遍条款。

### 类别 18：Skills 技能包（3 个）

把提示词、SOP、脚本打包成一个目录，装进 Claude Code / OpenCode 就改变代理的工作方式——这是 2026 年增长最快的生态位：有人靠四条铁律约束 AI 行为，有人靠一个输出格式 skill 省掉一半废话，官方则直接开源自家技能库当参考答案。装技能和装插件一样有供应链风险，装前先读一遍内容。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **superpowers** | agentic skills 框架 + 软件开发方法论 | 给编码 Agent 装一套完整工程纪律 | https://github.com/obra/superpowers | 约 278.3K（MIT） |
| **anthropics/skills** | Anthropic 官方 Agent Skills 公开仓库 | 照着官方样例写自己的 Skill | https://github.com/anthropics/skills | 约 171.9K（License 以仓库为准） |
| **google/skills** | Google 官方的产品系 Agent Skills | 看 Google 家怎么组织技能包 | https://github.com/google/skills | 约 18.7K（Apache-2.0） |

---

## 怎么挑：按角色选型建议

先给结论：**大多数人从「搭一个能跑的」开始就够了**——RAGFlow（文档问答）、Mem0（记忆）、browser-use（浏览器干活）三个里挑一个装，跑通链路比收藏强百倍。下面是按场景的完整对照：

| 你的角色 / 场景 | 优先看 | 我的判断 |
|---|---|---|
| 想理解 Token / 上下文窗口 | tiktoken | 唯一要看的，别浪费时间 |
| 想微调一个垂直模型 | LLaMA-Factory + Unsloth | Unsloth 快，LLaMA-Factory 全，先 Unsloth 试水 |
| 给产品加文档问答 | RAGFlow 或 LlamaIndex + Chroma | 要开箱即用选 RAGFlow；要自由拼装选 LlamaIndex |
| 给 Agent 加记忆 | Mem0（最主流） | 无脑 Mem0，文档最全 |
| 给 Agent 接工具 | MCP（awesome-mcp-servers 找 Server） | 别自己写协议，先翻目录找现成的 |
| 用 Claude 引擎做自动化 / 二次开发 | Claude Agent SDK（Python） | 想拿 Claude Code 同款引擎自己拼，就看它 |
| 搭一个多步任务 Agent | LangGraph（状态机 / 循环编排） | 比裸 LangChain 更贴近“真 Agent” |
| 给编码 AI 装工程方法论 / 行为约束 | superpowers（全家桶）或轻量单项 Skill | 想体验完整纪律上全家桶；只想改一个行为就装单项 |
| 想照着官方样本写自己的 Skill | anthropics/skills + google/skills | 官方样例是最稳的参照系 |
| 多个 Agent 协作 | CrewAI（简单）/ Paperclip（公司化编排） | AutoGen 已并入 Microsoft Agent Framework 进维护模式，新项目先看 MAF |
| 给 Agent 加输出校验 | Guardrails AI | 幻觉重灾区（提取、结构化输出）尤其值得上 |
| 上线后要观测 / 评估 | Langfuse + promptfoo | promptfoo 已并入 OpenAI 仍开源；Langfuse 是生产标配 |
| 不写代码搭 Agent | Dify（企业级）/ Langflow（个人/小团队） | 别用已归档的 Flowise |

---

![Agent 能力全景五层图](../assets/agent-5layer-panorama.png)

*图：Agent 能力全景五层图——底座、能力、智能、协作、工程，一层一层往上堆，每层都标注了代表项目。*

## 一句话收束

42 个项目看着多，其实就 5 层：**底座（分词 / 微调）→ 能力（RAG / 记忆 / 工具）→ 智能（Agent / 编排 / 反思）→ 协作（Multi-Agent / A2A / Skills）→ 工程（评测 / 可观测 / 护栏 / 低代码）**。挑一层你最关心的，装一个跑通，比把这 42 个全 Star 一遍都管用。

---

## 下一步

- 想追这个月谁在涨、谁在退？看 [GitHub 月榜盘点](./02-GitHub月榜盘点.md)。
- 想从「能跑」到「原理懂了」？[Agent 开发目录](../agent开发/) 讲 Agent 循环、工具编排与 RAG 原理，[Agent 框架目录](../agent框架/) 讲 LangChain / LangGraph 实战。
- 想把模型搬到自己机器上跑？[本地模型目录](../本地模型/) 有 Ollama / vLLM 与接入编码工具的完整指南。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
