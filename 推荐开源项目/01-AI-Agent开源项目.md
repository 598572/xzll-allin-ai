# AI Agent 开源项目速查表（38 个项目，按类别分组）

> 整理自《AI Agent 相关知识扫盲：16 个概念 + 11 张图 + 38 个开源项目推荐》。

---

## 作者观点：为什么要推荐这 38 个项目

AI Agent 这一年从概念走到了实战，GitHub 上相关项目多到看不完。这份清单不是"按 Star 数排个榜"，而是按**概念到项目的强相关性**筛的——每个项目都能对应到 Agent 体系里的一个具体能力位（分词、微调、记忆、工具调用、编排、协作、可观测……），看了就知道它解决什么问题。

筛选标准：

1. **概念强相关**：项目必须能挂到 Agent 的某个具体概念上（Token、RAG、记忆、MCP、Multi-Agent……），不收"AI 工具箱"这种大杂烩。
2. **热度门槛**：GitHub Star / Fork 反映社区真实使用度，但只取约数，因为数字一直在涨。
3. **覆盖完整链路**：从最底层的 Token 分词，到最上层的 Multi-Agent 协作和可观测，每个关键位置都有代表项目。

一句话总结这 38 个项目的关系：**Agent = 模型 + 规划 + 记忆 + 工具调用**，剩下那些项目都是在给这个公式添砖加瓦——分词和微调管"模型"，RAG 和记忆管"记忆"，Tool Use / MCP / Browser Use 管"工具调用"，LangGraph / ReAct 管"规划"，Multi-Agent 框架管协作，可观测和护栏管兜底。

光看不动手没用，挑一个顺眼的项目装上跑跑，比看十篇文章都管用。

---

## 速查表（按类别分组）

> Star / Fork 是整理本文时从 GitHub API 查的约数，仅作热度参考，实际数字会持续增长。

### 类别 1：Token / 分词（3 个）

模型只认数字，分词器决定上下文能塞多少、API 怎么计费、回复有多快。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **tiktoken** | OpenAI 出的 Token 计数器 | 算 OpenAI 模型的 Token 数 | https://github.com/openai/tiktoken | 约 18.5K / 1.5K |
| **SentencePiece** | Google 的经典子词分词算法 | 看通用分词器底层实现 | https://github.com/google/sentencepiece | 约 11.9K / 1.4K |
| **Tokenizers** | Hugging Face 的高性能分词器 | 高性能通用 tokenizer | https://github.com/huggingface/tokenizers | 约 10.8K / 1.1K |

### 类别 2：训练 / 微调（3 个）

同一个模型写代码聪明、问冷门问题就瞎编，差别就在微调。预训练烧钱，微调烧的是垂直数据。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **LLaMA-Factory** | 一站式微调主流开源模型 | 微调 LLaMA / Qwen 等主流模型 | https://github.com/hiyouga/LLaMA-Factory | 约 72.2K / 8.8K |
| **Unsloth** | 低成本、高速微调 | 训练加速、低成本微调 | https://github.com/unslothai/unsloth | 约 66.6K / 6.0K |
| **TRL** | Hugging Face 的 SFT / RLHF 流程 | 偏 RLHF / SFT / 偏好优化 | https://github.com/huggingface/trl | 约 18.7K / 2.8K |

### 类别 3：推理模型（1 个）

把长链推理练进模型里，不用再写"一步一步想"。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **DeepSeek-R1** | 开源推理模型的代表 | 研究 / 使用开源推理模型 | https://github.com/deepseek-ai/DeepSeek-R1 | 约 92.0K / 11.7K |

### 类别 4：RAG / 检索增强（3 个）

让 AI 回答之前先查资料，相当于开卷考试。最新的 Agentic RAG 让 Agent 自己决定要不要查、查几轮。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **RAGFlow** | 深度文档解析 + RAG 工作流 | 深度文档理解的 RAG | https://github.com/infiniflow/ragflow | 约 82.9K / 9.6K |
| **LlamaIndex** | 数据连接、索引、检索编排 | RAG 框架标杆，数据连接 | https://github.com/run-llama/llama_index | 约 50.2K / 7.6K |
| **Haystack** | 传统检索问答工程框架 | 传统检索问答工程 | https://github.com/deepset-ai/haystack | 约 25.6K / 2.9K |

### 类别 5：向量库 / 检索底座（1 个）

RAG 的底层存储，本地实验首选。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **Chroma** | 本地向量库和检索实验 | 本地向量库 / 检索实验 | https://github.com/chroma-core/chroma | 约 28.4K / 2.3K |

### 类别 6：记忆（3 个）

Agent 干活得有记忆：短期记忆管当前这摊事，长期记忆把偏好存下来。每开新对话不重头来过，靠的就是这一层。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **Mem0** | Agent 长短期记忆 | Agent 长短期记忆方案 | https://github.com/mem0ai/mem0 | 约 58.7K / 6.7K |
| **Letta** | 长期记忆 + 有状态 Agent | 完整的长期记忆 / 有状态 Agent | https://github.com/letta-ai/letta | 约 23.4K / 2.5K |
| **Zep** | 记忆服务化 | 偏记忆服务化 | https://github.com/getzep/zep | 约 4.7K / 0.6K |

### 类别 7：Tool Use / Agent SDK（2 个）

模型自己不执行函数，它只决定"该调哪个函数"，真正执行的是外面的程序。这就是 Function Calling。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **OpenAI Agents SDK** | Agent / 工具调用 / handoff 封装 | 看 SDK 层怎么封装 Agent | https://github.com/openai/openai-agents-python | 约 27.2K / 4.2K |
| **Pydantic AI** | 类型安全的 Agent 开发 | 类型安全的 Agent 开发 | https://github.com/pydantic/pydantic-ai | 约 17.8K / 2.2K |

### 类别 8：MCP — 工具调用标准化（2 个）

接一个新工具就写一套代码太烦，MCP 是 Function Calling 的标准化版本。Agent 连工具靠 MCP（像 USB-C），Agent 连 Agent 靠 A2A（像蓝牙）。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **awesome-mcp-servers** | MCP Server 生态目录 | 找 MCP Server 生态 | https://github.com/punkpeye/awesome-mcp-servers | 约 89.3K / 11.7K |
| **modelcontextprotocol/servers** | 官方 MCP Server 示例 | 看官方 Server 实现示例 | https://github.com/modelcontextprotocol/servers | 约 87.3K / 11.0K |

### 类别 9：Browser Use / 浏览器自动化（3 个）

有些事没 API 可调，得像人一样看屏幕、点按钮、填表单。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **browser-use** | Agent 操作浏览器（Star 比很多 Agent 框架还高） | 让 Agent 在浏览器里干活 | https://github.com/browser-use/browser-use | 约 99.1K / 11.1K |
| **Playwright** | 微软的浏览器自动化和回归验证 | 浏览器自动化 / 回归验证 | https://github.com/microsoft/playwright | 约 91.1K / 5.9K |
| **Selenium** | 经典浏览器自动化 | 经典浏览器自动化方案 | https://github.com/SeleniumHQ/selenium | 约 34.2K / 8.7K |

### 类别 10：Agent / 端到端 Agent 产品（1 个）

普通聊天是一问一答，Agent 是给任务自己搞定。Agent = 模型 + 规划 + 记忆 + 工具调用。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **OpenClaw** | 端到端 Agent 产品形态 | 看典型 Agent 产品形态 | https://github.com/openclaw/openclaw | 约 379.0K / 79.3K |

### 类别 11：Agent 框架 / 编排（2 个）

ReAct 循环——想一想、做一步、看结果、再想下一步——的工程化实现。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **LangChain** | LLM 应用生态入口 | LLM 应用生态入口 | https://github.com/langchain-ai/langchain | 约 139.4K / 23.1K |
| **LangGraph** | 状态图 / 循环 / 可控 Agent | 状态机 / 循环编排，更贴近 Agent | https://github.com/langchain-ai/langgraph | 约 34.9K / 5.8K |

### 类别 12：Multi-Agent / 多 Agent 协作（4 个）

一个人能力再强也有上限，让多个 Agent 组队干活。常见编排：顺序（流水线）、并行（汇总）、层级（主管拆活）。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **Paperclip** | "零人公司"、Agent 公司化编排（3 个月涨到 7 万 Star） | Agent 公司化编排 / 最热新项目 | https://github.com/paperclipai/paperclip | 约 70.8K / 13.2K |
| **MetaGPT** | 多 Agent 软件开发流程 | 多 Agent 软件开发流程 | https://github.com/FoundationAgents/MetaGPT | 约 68.8K / 8.8K |
| **AutoGen** | 微软的多 Agent 对话与协作 | 灵活的多 Agent 协作 | https://github.com/microsoft/autogen | 约 59.0K / 8.9K |
| **CrewAI** | 角色分工式多 Agent | 简单的角色分工式多 Agent | https://github.com/crewAIInc/crewAI | 约 53.7K / 7.5K |

### 类别 13：A2A — Agent 间通信协议（1 个）

MCP 解决 Agent 怎么调工具，A2A 解决 Agent 怎么跟另一个 Agent 说话——不同框架的 Agent 互相发现、通信、协作。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **A2A Protocol** | Google 推出的 Agent 之间通信协议 | Agent 之间通信协议 | https://github.com/a2aproject/A2A | 约 24.3K / 2.5K |

### 类别 14：评测 / 反思（3 个）

人做完题会检查一遍，Agent 也该会。评测框架让 Agent 的输出可量化、可对比。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **promptfoo** | Prompt 和 Agent 输出评测 | 测 Prompt / Agent 输出 | https://github.com/promptfoo/promptfoo | 约 22.3K / 2.0K |
| **DeepEval** | LLM / RAG / Agent 测试 | LLM / RAG / Agent 测试 | https://github.com/confident-ai/deepeval | 约 16.2K / 1.5K |
| **Ragas** | RAG 质量评估 | RAG 质量评估 | https://github.com/explodinggradients/ragas | 约 14.4K / 1.5K |

### 类别 15：可观测 / 反馈闭环（2 个）

Agent 在生产环境里跑不稳，靠的是工程手段兜底。可观测看调用链路，反馈闭环收数据迭代。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **Langfuse** | LLM 调用链路、反馈、评估 | LLM 调用链路 / 反馈 / 评估 | https://github.com/langfuse/langfuse | 约 29.2K / 3.0K |
| **Phoenix** | LLM 可观测和实验分析 | LLM 可观测 / 实验分析 | https://github.com/Arize-ai/phoenix | 约 10.2K / 0.9K |

### 类别 16：幻觉 / 护栏（1 个）

大模型是概率预测器，会编出看起来合理其实是错的内容。护栏框架做输出校验和约束。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **Guardrails AI** | 输出校验、约束和护栏 | 给 LLM 输出加校验和约束 | https://github.com/guardrails-ai/guardrails | 约 7.0K / 0.6K |

### 类别 17：低代码 Agent 平台（3 个）

不想写代码也能搭 Agent，可视化拖拽。

| 项目 | 一句话定位 | 适合场景 | 链接 | Star / Fork |
|---|---|---|---|---|
| **Langflow** | 可视化搭建 Agent / RAG | 可视化搭 Agent / RAG | https://github.com/langflow-ai/langflow | 约 149.7K / 9.3K |
| **Dify** | 企业级 LLM 应用平台 | 企业级 LLM 应用平台 | https://github.com/langgenius/dify | 约 145.4K / 22.9K |
| **Flowise** | 拖拽式 LLM 工作流 | 拖拽式 LLM 工作流 | https://github.com/FlowiseAI/Flowise | 约 53.6K / 24.5K |

---

## 怎么挑：按角色选型建议

| 你的角色 / 场景 | 优先看 |
|---|---|
| 想理解 Token / 上下文窗口 | tiktoken |
| 想微调一个垂直模型 | LLaMA-Factory + Unsloth |
| 给产品加文档问答 | RAGFlow 或 LlamaIndex + Chroma |
| 给 Agent 加记忆 | Mem0（最主流） |
| 给 Agent 接工具 | MCP（awesome-mcp-servers 找 Server） |
| 搭一个多步任务 Agent | LangGraph（状态机 / 循环编排） |
| 多个 Agent 协作 | CrewAI（简单）/ AutoGen（灵活）/ Paperclip（公司化编排） |
| 给 Agent 加输出校验 | Guardrails AI |
| 上线后要观测 / 评估 | Langfuse + promptfoo |
| 不写代码搭 Agent | Dify（企业级）/ Langflow（个人/小团队） |

---

## 一句话收束

38 个项目看着多，其实就 5 层：**底座（分词 / 微调）→ 能力（RAG / 记忆 / 工具）→ 智能（Agent / 编排 / 反思）→ 协作（Multi-Agent / A2A）→ 工程（评测 / 可观测 / 护栏 / 低代码）**。挑一层你最关心的，装一个跑通，比把这 38 个全 Star 一遍都管用。
