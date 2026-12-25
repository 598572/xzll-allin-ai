# AI Agent 开源项目速查表（95 个项目，按 23 个能力位分组）

> 整理自《AI Agent 相关知识扫盲：16 个概念 + 11 张图 + 38 个开源项目推荐》（后扩充至 42 个，2026-11-24 复核后扩到 95 个）。
>
> **这一篇解决什么问题**：收藏了一堆「AI 开源项目必看」还是不知道该装哪个？本篇不按 Star 排榜，把 95 个项目按 Agent 体系里的「能力位」分类——你卡在哪个环节（Token、记忆、工具、编排、协作……）就查哪一类，每条都带仓库地址、许可证和当日快照状态，装两三个就能跑通一条最小 Agent 链路。
>
> **对照 github.com 各项目主页核实（2026-08-27）。** Star 数为核实当日抓取的约数；Fork 列为早期整理值，仅供量级参考，以仓库为准。除 Flowise（2026-08-13 归档，已在下表标注）外，其余仓库确认存活、未归档。
>
> **2026-11-24 复核**：全表换成 GitHub 官方 API（repos 端点）当日快照，Star / Fork / 许可证 / 最近推送 / 归档状态逐条刷新。结果：上一版 42 个全部能找到；其中 AutoGen 新转为已归档，加上此前已归档的 Flowise 和本轮新收录的已归档仓库 Roo Code、LLM Guard，全表共 4 个已归档；9 个仓库改名或迁移组织；4 个状态活跃但最近推送已停在 5 到 17 个月前。上一版点名推荐的微软后继框架，其仓库地址在本轮返回 404，已撤下。Star / Fork 写一位小数的千位约数；许可证照抄 API 字段，不替它下结论。数字与版本以官方仓库为准。

---

## 作者观点：为什么按能力位查，而不是按 Star 查

先说个尴尬场景：你是不是也经历过「收藏了 20 篇『AI 开源项目必看』，结果真要动手时还是不知道该装哪个」？AI Agent 这两年从概念走到了实战，GitHub 上相关项目多到看不完，但你缺的不是「更多清单」，而是一张能对着自己需求查的图。

这份清单不按 Star 数排榜，按**概念到项目的强相关性**筛——每个项目都能挂到 Agent 体系里的一个具体能力位（分词、微调、记忆、工具调用、编排、协作、可观测……）。你卡在哪个环节，就去对应类别里挑。

筛选标准，三条不变，本轮加一条：

1. **概念强相关**：项目必须能挂到 Agent 的某个具体概念上（Token、RAG、记忆、MCP、Multi-Agent……），不收「AI 工具箱」这种大杂烩。
2. **只收快照里真实存在的地址**：以 GitHub 官方 API 当日快照为准，返回 404（不存在或已改名）的仓库一律不收，哪怕上一版推荐过。
3. **归档的也收，但必须标出来**：归档仓库的价值是「看历史设计、维护存量」，不是「新项目起步」。
4. **覆盖完整链路**：从最底层的 Token 分词，到最上层的 Multi-Agent 协作和可观测，每个关键位置都有代表项目。

一句话总结这 95 个项目的关系：**Agent = 模型 + 规划 + 记忆 + 工具调用**，剩下的项目都在给这个公式添砖加瓦——分词、微调和推理引擎管「模型」，RAG、向量库和记忆管「记忆」，Tool Use / MCP / Browser Use 管「工具调用」，LangGraph / ReAct 管「规划」，Skills 包装的是「做事的流程与方法」，Multi-Agent 框架管协作，可观测和护栏管兜底。

上一版 42 个，这一版为什么翻了一倍多？因为能力位本身在变多：编码 Agent 成了独立品类（这一版收了 14 个），语音 Agent、Agent 前端、知识库接入这几个位置上一版是空的。条目多了之后，「谁还活着、谁改了名」比「谁 Star 多」更值得先看——所以下一节先讲变化。

---

## 本轮改了什么：2026-11-24 复核纪要

| 变化 | 涉及项目 | 上一版（2026-08-27） | 本轮快照（2026-11-24） | 你要做什么 |
|---|---|---|---|---|
| 旧条目无一丢失 | 上一版全部 42 个 | 42 个 | 42 个全部能找到，没有一个 404 | 放心，但接着看下面几行 |
| 新归档 | AutoGen | 「并入微软的新框架，旧仓库进维护模式」 | 状态：已归档；最后推送 2026-11-12；许可证 CC-BY-4.0；约 62.0K Star | 新项目别从它起步；存量项目排期迁走 |
| 新归档（本轮新收录） | Roo Code、LLM Guard | 未收录 | 均已归档，最后推送分别为 2026-05-15、2026-07-08 | 只当历史资料看 |
| 撤下 | 微软的后继框架 | 建议新项目直接评估它 | 仓库地址返回 404（不存在或已改名） | 要选微软系框架，以微软官方文档当前给出的地址为准 |
| 改名 / 迁移组织 | 旧条目 2 个：LLaMA-Factory、Ragas；新收录 7 个：OpenHands、FastMCP、Goose、Opcode、Forge Code、NeMo Guardrails、garak | `hiyouga/LLaMA-Factory`、`explodinggradients/ragas` | 9 个全部换了地址，见各表 | 更新书签、脚本、CI 里写死的路径 |
| 状态活跃、但很久没推送 | DeepSeek-R1、MetaGPT、Aider、hermes-agent-self-evolution | DeepSeek-R1「2025-04 后不再更新」 | 最近推送分别停在 2025-06-27、2026-01-21、2026-05-22、2026-06-17 | 当「发布即定格」的仓库用，别等它迭代 |
| 定位改口 | Unsloth、RAGFlow、LlamaIndex、LangChain、Haystack、Paperclip、Zep、Pydantic AI、OpenAI Agents SDK、MCP 官方 servers | 见各表备注 | 仓库简介已换成新定位 | 按新定位对号入座 |

老面孔里涨得最快的三个，全是「怎么用好 Agent」这一类：superpowers 约 278.3K → 325.4K（+47.1K），Paperclip 约 79.5K → 116.5K（+37.0K），anthropics/skills 约 171.9K → 199.6K（+27.7K）。对比框架类：LangChain 约 145.1K → 150.0K，CrewAI 约 57.7K → 61.2K，三个月只涨了个位数百分比。两期数字都是约数，差值看量级——增量用户在往「怎么用 Agent」走，不是往「用什么框架」走。

---

## 怎么读这张表

| 字段 | 怎么读 | 别怎么读 |
|---|---|---|
| Star / Fork | 累计热度，只看量级 | 别当活跃度：Star 是累计值，停更项目照样十万级 |
| 最近推送 | 距快照日越近，维护越勤 | 别把「状态活跃」当「在更新」——DeepSeek-R1 状态活跃，推送却停在 2025-06-27 |
| 状态 | 已归档 = 只读，不再合并 PR、不发版 | 别拿它起步新项目 |
| 许可证 | API 自动识别的字段；宽松协议可直接商用，其余读 LICENSE 原文（速查见文末） | 别把 `NOASSERTION`、「未声明」当成「随便用」 |
| 官方仓库 | 改名后的现地址 | 别依赖旧地址：GitHub 会重定向，但你脚本、CI、锁文件里写死的路径不会跟着变 |

想自己复核任何一行，一条命令当场拉 Star、许可证和简介：

```bash
gh repo view openai/tiktoken --json stargazerCount,licenseInfo,description
```

---

## 十分钟上手：装 3 个，跑通最小 Agent 链路

别从底层开始啃。想快速感受「Agent 到底能干嘛」，装这三个就够了——一个管算账、一个管记忆、一个管干活的浏览器：

```bash
pip install tiktoken
python -c "import tiktoken; enc=tiktoken.get_encoding('cl100k_base'); print(len(enc.encode('你好世界')))"

pip install mem0ai
python -c "import mem0; print(mem0.__version__)"

pip install browser-use
python -c "import browser_use; print('ok')"
```

| 场景 | 装什么 | 装完怎么验证 |
|---|---|---|
| 先算清楚 Token 账 | tiktoken | 打印出一个整数：`'你好世界'` 的 Token 数 |
| 给 Agent 配长期记忆 | Mem0 | 打印出当前版本号 |
| 让 Agent 自己操作浏览器 | browser-use | 打印 `ok` |

注意：这些只是**安装命令**。真正跑起来，每个项目都要按各自 README 配置 API key 或模型，这些不在 `pip` 里。下表每条都给了仓库链接，点进去照 README 做。其余 90 多个项目的安装命令，本轮资料没有覆盖，这里不编——一律以仓库 README 为准。

---

## 速查表（按能力位分组，95 个）

> 读表约定：「快照状态」列 = 状态 · Star / Fork · 最近推送。Star / Fork 是 2026-11-24 的千位约数（K = 千），只作热度参考；「推送」是 2026 年的月-日，跨年的写全年。许可证照抄 API 字段，`NOASSERTION` 与「未声明」的含义见文末「许可证速查」。

### 底座层：模型从哪来、在哪跑（12 个）

#### 类别 1：Token / 分词（3 个）

模型只认数字，分词器决定上下文能塞多少、API 怎么计费、回复有多快。

| 项目 | 定位一句话 | 能力位 | 官方仓库 | 许可证 | 快照状态 |
|---|---|---|---|---|---|
| **tiktoken** | OpenAI 的快速 BPE 分词器，配合 OpenAI 的模型使用 | 算 OpenAI 模型的 Token 数 | https://github.com/openai/tiktoken | MIT | 活跃 · 19.7K / 1.7K · 推送 11-08 |
| **SentencePiece** | Google 的无监督文本分词器，面向神经网络文本生成 | 看通用分词器底层实现 | https://github.com/google/sentencepiece | Apache-2.0 | 活跃 · 12.2K / 1.4K · 推送 11-24 |
| **Tokenizers** | Hugging Face 的高性能分词器，为研究和生产优化 | 高性能通用 tokenizer | https://github.com/huggingface/tokenizers | Apache-2.0 | 活跃 · 11.3K / 1.3K · 推送 11-23 |

#### 类别 2：训练 / 微调（3 个）

同一个模型写代码聪明、问冷门问题就瞎编，差别就在微调。预训练烧钱，微调烧的是垂直数据。

| 项目 | 定位一句话 | 能力位 | 官方仓库 | 许可证 | 快照状态 |
|---|---|---|---|---|---|
| **LLaMA-Factory** | 100+ 个 LLM 与 VLM 的统一高效微调（ACL 2024）；仓库已改名为 `hiyouga/LlamaFactory` | 微调 LLaMA / Qwen 等主流模型 | https://github.com/hiyouga/LlamaFactory | Apache-2.0 | 活跃 · 76.3K / 9.4K · 推送 11-23 |
| **Unsloth** | 本地运行与训练 LLM 和扩散模型的 UI，支持 GGUF、MLX 等格式与 Qwen3.8、DeepSeek-V4.1、Gemma 4 等模型 | 低成本、高速微调 | https://github.com/unslothai/unsloth | Apache-2.0 | 活跃 · 80.1K / 7.5K · 推送 11-24 |
| **TRL** | Hugging Face 出品：用强化学习训练 Transformer 语言模型 | RLHF / SFT / 偏好优化 | https://github.com/huggingface/trl | Apache-2.0 | 活跃 · 19.8K / 3.2K · 推送 11-24 |

> 两个提醒。其一，LLaMA-Factory 改名了：`hiyouga/LLaMA-Factory` 现在是 `hiyouga/LlamaFactory`，脚本里写死的路径要改。其二，Unsloth 的定位变了——简介从「微调库」改成了「本地运行与训练 LLM 与扩散模型的 UI」。仓库许可证字段是 Apache-2.0；2026-08-27 曾记录桌面 UI 为 AGPL-3.0，本轮的 API 字段分不出核心包和 UI 的边界，商用前以仓库 LICENSE 为准。

#### 类别 3：推理模型（1 个）

把长链推理练进模型里，不用再写「一步一步想」。提醒一句：DeepSeek-R1 是「发布即定格」型仓库——快照状态是活跃（没归档），但最近一次推送停在 2025-06-27，距快照日约 17 个月。追新版推理模型，看 DeepSeek 官方发布渠道，别等这个仓库。

| 项目 | 定位一句话 | 能力位 | 官方仓库 | 许可证 | 快照状态 |
|---|---|---|---|---|---|
| **DeepSeek-R1** | 开源推理模型的代表（仓库简介为空，定位沿用上一版） | 研究 / 使用开源推理模型 | https://github.com/deepseek-ai/DeepSeek-R1 | MIT | 活跃 · 92.1K / 11.7K · 推送 2025-06-27 |

> 纠正：上一版写的是「2025-04 后基本不再更新（最后一次推送 2025-04）」，并称它「发布即归档」。本轮快照给出的是：未归档、最后推送 2025-06-27、许可证 MIT。结论不变（它不跟版本迭代），事实以本轮为准。

#### 类别 4：推理引擎 / 本地运行（5 个）

上一版缺这一层：模型拿到了，在哪跑？本地跑通用 Ollama，生产服务化看 vLLM 或 SGLang，llama.cpp 是 C / C++ 实现的推理，MLX 路线看 MLX-LM。安装命令本篇不列（资料未覆盖），一步步的操作见[本地模型目录](../本地模型/README.md)。

| 项目 | 定位一句话 | 能力位 | 官方仓库 | 许可证 | 快照状态 |
|---|---|---|---|---|---|
| **Ollama** | 一条命令跑起 Kimi、GLM、MiniMax、DeepSeek、gpt-oss、Qwen、Gemma 等模型 | 本地跑模型的第一站 | https://github.com/ollama/ollama | MIT | 活跃 · 188.0K / 19.2K · 推送 11-24 |
| **vLLM** | 高吞吐、省显存的 LLM 推理与服务引擎 | 生产级 Serving | https://github.com/vllm-project/vllm | Apache-2.0 | 活跃 · 97.5K / 25.2K · 推送 11-24 |
| **llama.cpp** | C / C++ 实现的 LLM 推理 | C / C++ 实现的本地推理 | https://github.com/ggml-org/llama.cpp | MIT | 活跃 · 136.1K / 26.0K · 推送 11-24 |
| **SGLang** | 面向大语言模型与多模态模型的高性能服务框架 | 生产级 Serving | https://github.com/sgl-project/sglang | Apache-2.0 | 活跃 · 39.0K / 10.8K · 推送 11-24 |
| **MLX-LM** | 用 MLX 跑 LLM | MLX 路线的本地推理 | https://github.com/ml-explore/mlx-lm | MIT | 活跃 · 7.7K / 1.2K · 推送 11-21 |

### 能力层：给模型接上检索、记忆和工具（26 个）

#### 类别 5：向量库 / 检索底座（1 个）

做 RAG 你迟早要回答一个问题：「那堆文档的向量存哪？」——向量库就是干这个的。本地实验选 Chroma 就够了，一条 `pip install chromadb` 起来，别一上来就上云。

| 项目 | 定位一句话 | 能力位 | 官方仓库 | 许可证 | 快照状态 |
|---|---|---|---|---|---|
| **Chroma** | 面向 AI 的搜索基础设施（主语言已是 Rust） | 本地向量库 / 检索实验 | https://github.com/chroma-core/chroma | Apache-2.0 | 活跃 · 29.7K / 2.6K · 推送 11-20 |

#### 类别 6：RAG / 检索增强（5 个）

让 AI 回答之前先查资料，相当于开卷考试。最新的 Agentic RAG 让 Agent 自己决定要不要查、查几轮。

| 项目 | 定位一句话 | 能力位 | 官方仓库 | 许可证 | 快照状态 |
|---|---|---|---|---|---|
| **RAGFlow** | agent 原生数据库：由 RAG 引擎长成的上下文基础设施 | 开箱即用的文档 RAG | https://github.com/infiniflow/ragflow | Apache-2.0 | 活跃 · 94.6K / 11.4K · 推送 11-24 |
| **LlamaIndex** | 面向 AI 的文档处理平台 | 数据接入 / 索引 / 检索编排 | https://github.com/run-llama/llama_index | MIT | 活跃 · 53.0K / 8.6K · 推送 11-20 |
| **Haystack** | 开源 AI 编排框架，构建上下文工程化、可生产的 LLM 应用 | 生产级检索问答 pipeline | https://github.com/deepset-ai/haystack | Apache-2.0 | 活跃 · 27.1K / 3.5K · 推送 11-24 |
| **LightRAG** | 简单、快速的检索增强生成（EMNLP 2025） | 轻量 RAG | https://github.com/HKUDS/LightRAG | MIT | 活跃 · 40.8K / 5.8K · 推送 11-24 |
| **GraphRAG** | 微软的模块化、基于图的 RAG 系统 | 图结构 RAG | https://github.com/microsoft/graphrag | MIT | 活跃 · 36.7K / 3.9K · 推送 11-24 |

> 三个定位变了：RAGFlow 现在自称「agent 原生数据库」，主语言已经是 Go；LlamaIndex 从「数据框架」改口为「面向 AI 的文档处理平台」；Haystack 从「检索问答框架」改口为「AI 编排框架」。方向一致：RAG 不再是一个独立功能，而是 Agent 的一块上下文基础设施。选型不受影响——开箱即用仍然先看 RAGFlow，要自己拼 pipeline 仍然 LlamaIndex / Haystack。

#### 类别 7：记忆（6 个）

Agent 干活得有记忆：短期记忆管当前这摊事，长期记忆把偏好存下来。每开新对话不重头来过，靠的就是这一层。

| 项目 | 定位一句话 | 能力位 | 官方仓库 | 许可证 | 快照状态 |
|---|---|---|---|---|---|
| **Mem0** | 给 AI Agent 和应用的即插即用记忆基础设施，为生产而建 | Agent 长短期记忆 | https://github.com/mem0ai/mem0 | Apache-2.0 | 活跃 · 69.4K / 8.3K · 推送 11-23 |
| **Letta** | 有状态 Agent 平台：带高级记忆，能随时间学习与自我改进 | 长期记忆 + 有状态 Agent | https://github.com/letta-ai/letta | Apache-2.0 | 活跃 · 25.5K / 2.7K · 推送 10-18 |
| **Zep** | Zep 的示例与集成（仓库简介：Examples, Integrations, & More） | 记忆服务的示例与集成 | https://github.com/getzep/zep | Apache-2.0 | 活跃 · 5.0K / 0.7K · 推送 11-17 |
| **Graphiti** | 为 AI Agent 构建实时知识图谱 | 知识图谱记忆 | https://github.com/getzep/graphiti | Apache-2.0 | 活跃 · 33.0K / 3.4K · 推送 11-24 |
| **Cognee** | 开源 AI 记忆平台：用小模型给 Agent 持久的长期记忆 | 轻量长期记忆 | https://github.com/topoteretes/cognee | Apache-2.0 | 活跃 · 33.5K / 3.5K · 推送 11-24 |
| **Supermemory** | 极快、可扩展、可完全本地运行的记忆与上下文引擎，附带应用 | 可本地运行的记忆层 | https://github.com/supermemoryai/supermemory | MIT | 活跃 · 31.7K / 2.8K · 推送 11-24 |

> 三个提醒。其一，`getzep/zep` 的简介现在是「Examples, Integrations, & More」——这个仓库装的是示例和集成，不是记忆引擎本体；同组织的 `getzep/graphiti` Star 更高，选 Zep 路线时两个一起看。其二，Letta：2026-08-27 记录过「主仓库转为项目落地页、活跃开发迁到 `letta-ai/letta-code`」；本轮快照只覆盖 `letta-ai/letta`，没覆盖 `letta-code`，这条迁移结论本轮未复核，动手前以 Letta 官方仓库为准。其三，新收的 Cognee 和 Supermemory 都强调「小模型 / 可完全本地运行」——在意数据不出本机，先把这两个列进候选。

#### 类别 8：MCP — 工具调用标准化（4 个）

接一个新工具就写一套代码太烦，MCP 是 Function Calling 的标准化版本。Agent 连工具靠 MCP（像 USB-C），Agent 连 Agent 靠 A2A（像蓝牙）。

| 项目 | 定位一句话 | 能力位 | 官方仓库 | 许可证 | 快照状态 |
|---|---|---|---|---|---|
| **awesome-mcp-servers** | MCP Server 目录 | 找现成的 MCP Server | https://github.com/punkpeye/awesome-mcp-servers | MIT | 活跃 · 98.4K / 20.8K · 推送 11-24 |
| **modelcontextprotocol/servers** | MCP 官方参考 Server | 看官方 Server 怎么实现 | https://github.com/modelcontextprotocol/servers | NOASSERTION | 活跃 · 92.2K / 12.0K · 推送 11-24 |
| **modelcontextprotocol/python-sdk** | MCP 官方 Python SDK，写 Server 和 Client 都用它 | 自己写 MCP Server | https://github.com/modelcontextprotocol/python-sdk | MIT | 活跃 · 24.9K / 4.2K · 推送 11-17 |
| **FastMCP** | 更快、更 Pythonic 的 MCP Server / Client 构建方式；仓库已迁到 `PrefectHQ/fastmcp` | 快速起 MCP Server | https://github.com/PrefectHQ/fastmcp | Apache-2.0 | 活跃 · 28.7K / 2.6K · 推送 11-24 |

> 上一版只收了目录和官方 servers，这一版补上两个「自己写」的位置：官方 Python SDK 和 FastMCP。注意两处变化：官方 servers 仓库的简介已改为「Reference Servers」（参考实现），许可证字段是 `NOASSERTION`；FastMCP 仓库已迁到 `PrefectHQ/fastmcp`。协议本身怎么运转，看 [MCP 协议原理](../agent开发/06-MCP协议原理.md)。

#### 类别 9：Browser Use / 浏览器自动化（5 个）

有些事没 API 可调，得像人一样看屏幕、点按钮、填表单。

| 项目 | 定位一句话 | 能力位 | 官方仓库 | 许可证 | 快照状态 |
|---|---|---|---|---|---|
| **browser-use** | 面向 AI 浏览器 Agent 的开源 Python 库，另有 Browser Use Cloud（隐身浏览器 + 托管 Agent API） | 让 Agent 在浏览器里干活 | https://github.com/browser-use/browser-use | MIT | 活跃 · 121.9K / 13.6K · 推送 11-24 |
| **Playwright** | 微软的 Web 测试与自动化框架，一套 API 测 Chromium、Firefox、WebKit | 浏览器自动化 / 回归验证 | https://github.com/microsoft/playwright | Apache-2.0 | 活跃 · 100.9K / 7.0K · 推送 11-24 |
| **Selenium** | 浏览器自动化框架与生态 | 经典浏览器自动化 | https://github.com/SeleniumHQ/selenium | Apache-2.0 | 活跃 · 34.6K / 8.7K · 推送 11-24 |
| **Stagehand** | 从任意网站抽取数据并交互的 SDK，可在 Claude Code、Codex、Mastra 等里直接用 | 给编码 Agent 用的网页抽取 | https://github.com/browserbase/stagehand | MIT | 活跃 · 26.1K / 1.8K · 推送 11-24 |
| **Skyvern** | 用 AI 自动化浏览器工作流 | 浏览器工作流自动化 | https://github.com/Skyvern-AI/skyvern | AGPL-3.0 | 活跃 · 23.5K / 2.3K · 推送 11-24 |

> 这一版补了两个位置：Stagehand 是给编码 Agent 用的网页抽取 SDK；Skyvern 是浏览器工作流自动化，许可证 AGPL-3.0，做托管服务前先过法务。browser-use 的简介也变了：开源 Python 库之外多了 Browser Use Cloud——开源库和云端服务是两回事，别把云端的条款套到库上，反过来也一样。

#### 类别 10：语音 Agent（2 个）

上一版没有这一层。

| 项目 | 定位一句话 | 能力位 | 官方仓库 | 许可证 | 快照状态 |
|---|---|---|---|---|---|
| **Pipecat** | 面向语音 Agent、多模态应用与实时 AI 的开源框架，由 Daily 与社区维护 | 实时语音 Agent | https://github.com/pipecat-ai/pipecat | BSD-2-Clause | 活跃 · 17.4K / 3.2K · 推送 11-24 |
| **LiveKit Agents** | 构建实时语音 AI Agent 的框架 | 实时语音 Agent | https://github.com/livekit/agents | Apache-2.0 | 活跃 · 15.3K / 4.2K · 推送 11-24 |

> 两个框架都定位「实时语音 Agent」，许可证都是宽松协议；Pipecat 的范围更宽（语音之外还有多模态应用与实时 AI），LiveKit Agents 只做实时语音。做语音 Agent 的难点不在框架，在延迟——实时对话对首包延迟的要求比文本 Agent 严得多，先确认你的模型和传输链路撑得住，再挑框架。

#### 类别 11：知识库 / 笔记接入（3 个）

上一版没有这一层。三个仓库对应三种接法。

| 项目 | 定位一句话 | 能力位 | 官方仓库 | 许可证 | 快照状态 |
|---|---|---|---|---|---|
| **Obsidian Copilot** | 在 Obsidian 里跑 Agent：OpenCode、Codex、Claude Code 等 | 笔记库里直接调编码 Agent | https://github.com/logancyang/obsidian-copilot | AGPL-3.0 | 活跃 · 8.0K / 0.8K · 推送 11-24 |
| **Smart Connections** | 写作时找相关笔记与摘录，图谱 + 列表视图，用本地嵌入 | 笔记的语义关联 | https://github.com/brianpetro/obsidian-smart-connections | NOASSERTION | 活跃 · 5.6K / 0.4K · 推送 11-21 |
| **Obsidian Local REST API** | 给 vault 加安全的 REST API 与 MCP server | 让外部 Agent 读写 vault | https://github.com/coddingtonbear/obsidian-local-rest-api | MIT | 活跃 · 3.2K / 0.4K · 推送 11-24 |

> 想直接在笔记软件里调 Agent，看 Obsidian Copilot（AGPL-3.0）；想让任何一家的 Agent 都能读写你的 vault，看 Local REST API——它同时是 REST API 和 MCP server，是三者里最适合给外部 Agent 接的；只想找相关笔记，看 Smart Connections。展开讲见 [Obsidian Local REST API 实战](../obsidian/06-Local-REST-API实战与Agent-Client.md)。

### 智能层：把模型变成会干活的 Agent（31 个）

#### 类别 12：Agent SDK / 轻量框架（4 个）

模型自己不执行函数，它只决定「该调哪个函数」，真正执行的是外面的程序。这就是 Function Calling。SDK 把这个循环（调模型 → 解析工具调用 → 执行 → 回填结果）封装好，你只写工具函数。

| 项目 | 定位一句话 | 能力位 | 官方仓库 | 许可证 | 快照状态 |
|---|---|---|---|---|---|
| **OpenAI Agents SDK** | 轻量、强大的多 Agent 工作流框架（Python） | 看 SDK 层怎么封装 Agent | https://github.com/openai/openai-agents-python | MIT | 活跃 · 30.9K / 5.1K · 推送 11-24 |
| **Claude Agent SDK** | Anthropic 官方的 Agent SDK（Python 版）；仓库简介为空，定位沿用上一版 | 拿 Claude Code 同款引擎做二次开发 | https://github.com/anthropics/claude-agent-sdk-python | MIT | 活跃 · 8.6K / 1.5K · 推送 11-23 |
| **Pydantic AI** | Python 做 AI 的方式：Agent、实时语音、图像生成、嵌入，端到端类型安全 | 类型安全的 Agent 开发 | https://github.com/pydantic/pydantic-ai | MIT | 活跃 · 21.4K / 3.3K · 推送 11-24 |
| **smolagents** | Hugging Face 的极简 Agent 库：让 Agent 用代码思考 | 极简 Agent 库 | https://github.com/huggingface/smolagents | Apache-2.0 | 活跃 · 30.5K / 3.2K · 推送 11-24 |

> 两个定位变了：OpenAI Agents SDK 的简介从「工具调用 / handoff 封装」改成了「轻量的多 Agent 工作流框架」；Pydantic AI 的范围扩了——Agent 之外，实时语音、图像生成、嵌入都包了进来。

#### 类别 13：Agent 框架 / 编排（6 个）

想让 Agent 不只是「问一句答一句」，而是自己拆步骤、干活、看结果、再决定下一步，你就需要编排框架——ReAct 循环（想一想、做一步、看结果、再想下一步）的工程化实现。LangChain 是「生态入口」，什么都能接但抽象层厚；真做有状态、可循环的多步任务，我更推荐直接上 LangGraph——它把流程画成状态图，看得见、可控制。

| 项目 | 定位一句话 | 能力位 | 官方仓库 | 许可证 | 快照状态 |
|---|---|---|---|---|---|
| **LangChain** | 「The agent engineering platform」 | LLM 应用生态入口 | https://github.com/langchain-ai/langchain | MIT | 活跃 · 150.0K / 25.2K · 推送 11-24 |
| **LangGraph** | 「Build resilient agents.」 | 状态图 / 循环编排 | https://github.com/langchain-ai/langgraph | MIT | 活跃 · 45.3K / 7.8K · 推送 11-24 |
| **Agno** | 自管理的 Agent 平台（Python） | 自托管 Agent 平台 | https://github.com/agno-agi/agno | Apache-2.0 | 活跃 · 43.3K / 6.3K · 推送 11-24 |
| **Mastra** | 面向 AI 应用与 Agent 的 TypeScript 框架 | TS 技术栈的 Agent 框架 | https://github.com/mastra-ai/mastra | NOASSERTION | 活跃 · 29.8K / 3.1K · 推送 11-24 |
| **Deep Agents** | 「The batteries-included agent harness.」（LangChain 组织） | 开箱即用的 Agent harness | https://github.com/langchain-ai/deepagents | MIT | 活跃 · 31.5K / 4.5K · 推送 11-24 |
| **Google ADK（Python）** | Google 的 code-first Python 工具包：构建、评测、部署 Agent | code-first 的 Agent 开发 | https://github.com/google/adk-python | Apache-2.0 | 活跃 · 22.3K / 4.4K · 推送 11-24 |

> 这一版补四个：Agno、Mastra（许可证字段 `NOASSERTION`）、Google ADK、Deep Agents。LangChain 自己的简介也改成了「The agent engineering platform」。实战看 [LangChain 全景与生态](../agent框架/01-LangChain全景与生态.md)、[Deep Agents](../agent框架/13-Deep-Agents.md)，横向对比看 [框架全景与选型](../agent框架/11-框架全景与选型.md)。

#### 类别 14：编码 Agent（14 个）

上一版一个没收，这一版收 14 个——它们已经是独立品类，也是这本书的主角。

| 项目 | 定位一句话 | 能力位 | 官方仓库 | 许可证 | 快照状态 |
|---|---|---|---|---|---|
| **OpenCode** | 「The open source coding agent.」（TypeScript） | 开源终端编码 Agent | https://github.com/anomalyco/opencode | MIT | 活跃 · 228.9K / 31.1K · 推送 11-24 |
| **Claude Code** | 住在终端里的 agentic 编码工具：理解代码库，替你执行日常任务 | 终端编码 Agent | https://github.com/anthropics/claude-code | 未声明 | 活跃 · 156.9K / 25.1K · 推送 11-24 |
| **Codex** | OpenAI 的轻量终端编码 Agent（Rust） | 终端编码 Agent | https://github.com/openai/codex | Apache-2.0 | 活跃 · 136.3K / 21.6K · 推送 11-24 |
| **Gemini CLI** | Google 的开源 AI Agent，把 Gemini 带进终端 | 终端编码 Agent | https://github.com/google-gemini/gemini-cli | Apache-2.0 | 活跃 · 109.0K / 15.0K · 推送 11-24 |
| **OpenHands** | 「AI-Driven Development」；仓库已从 `All-Hands-AI` 迁到 `OpenHands` 组织 | 开源编码 Agent | https://github.com/OpenHands/OpenHands | MIT | 活跃 · 94.2K / 12.6K · 推送 11-24 |
| **Cline** | 自主编码 Agent：SDK、IDE 扩展、CLI 助手三种形态 | IDE 里的编码 Agent | https://github.com/cline/cline | Apache-2.0 | 活跃 · 71.9K / 7.9K · 推送 11-23 |
| **Goose** | 可扩展的开源 Agent：安装、执行、编辑、测试，任意 LLM；仓库已迁到 `aaif-goose/goose` | 可扩展的通用 Agent | https://github.com/aaif-goose/goose | Apache-2.0 | 活跃 · 56.9K / 6.7K · 推送 11-24 |
| **Aider** | 终端里的 AI 结对编程 | 轻量结对编程 | https://github.com/Aider-AI/aider | Apache-2.0 | 活跃 · 50.2K / 5.2K · 推送 05-22 |
| **Qwen Code** | Qwen 团队的开源终端编码 Agent | 终端编码 Agent | https://github.com/QwenLM/qwen-code | Apache-2.0 | 活跃 · 30.9K / 3.6K · 推送 11-24 |
| **Crush** | charmbracelet 出品的终端编码 Agent（Go） | 终端编码 Agent | https://github.com/charmbracelet/crush | NOASSERTION | 活跃 · 29.2K / 2.4K · 推送 11-24 |
| **Kilo Code** | 一体化 agentic 工程平台：带着流行的开源编码 Agent 构建、发布、迭代 | 平台型编码 Agent | https://github.com/Kilo-Org/kilocode | MIT | 活跃 · 28.1K / 3.4K · 推送 11-24 |
| **Roo Code** | 在编辑器里给你一整队 AI 开发 Agent | 已归档：只看存量 | https://github.com/RooCodeInc/Roo-Code | Apache-2.0 | 已归档 · 24.2K / 3.4K · 最后推送 05-15 |
| **GitHub Copilot CLI** | 把 Copilot coding agent 带进终端 | 终端编码 Agent | https://github.com/github/copilot-cli | NOASSERTION | 活跃 · 11.5K / 2.0K · 推送 11-23 |
| **Forge Code** | AI 结对编程，支持 Claude、GPT、O 系列、Grok、DeepSeek、Gemini 等 300+ 模型；仓库已迁到 `tailcallhq/forgecode` | 多模型结对编程 | https://github.com/tailcallhq/forgecode | Apache-2.0 | 活跃 · 7.6K / 1.5K · 推送 11-24 |

> 读这张表先看三件事。第一，许可证：`anthropics/claude-code` 是「未声明」——仓库公开不等于开源协议授权，别拿它当 MIT / Apache 项目二次分发；Crush 和 Copilot CLI 是 `NOASSERTION`。第二，Roo Code 已归档（最后推送 2026-05-15），新项目别从它起步。第三，Aider 状态活跃但最近推送停在 2026-05-22，约半年没动。逐个怎么用，看 [Claude Code 目录](../claude-code/README.md)、[Codex 目录](../codex/README.md)、[OpenCode 目录](../opencode/README.md)、[Gemini CLI 安装与认证](../gemini-cli/01-安装与认证.md)；横向怎么选，看 [开源编程 Agent 横评](./03-开源编程Agent横评.md)。

#### 类别 15：端到端 Agent 产品 / 工作台（7 个）

普通聊天是一问一答，Agent 是给任务自己搞定。OpenClaw 是目前最典型的参照物：自托管个人 Agent，全表 Star 第一（约 395.1K）；Hermes Agent 排全表第三（约 265.8K）。

| 项目 | 定位一句话 | 能力位 | 官方仓库 | 许可证 | 快照状态 |
|---|---|---|---|---|---|
| **OpenClaw** | 「The AI that really does things.」任何 OS、任何平台 | 看典型 Agent 产品形态；个人助理落地 | https://github.com/openclaw/openclaw | MIT | 活跃 · 395.1K / 83.0K · 推送 11-24 |
| **Hermes Agent** | 「The agent that grows with you」 | 会随使用成长的个人 Agent | https://github.com/NousResearch/hermes-agent | MIT | 活跃 · 265.8K / 60.2K · 推送 11-24 |
| **n8n** | fair-code 工作流自动化平台，原生 AI 能力；可视化 + 自定义代码，可自托管或上云，400+ 集成 | 工作流里接 Agent | https://github.com/n8n-io/n8n | NOASSERTION | 活跃 · 211.9K / 61.6K · 推送 11-24 |
| **Open WebUI** | 用户友好的 AI 界面，支持 Ollama、OpenAI API 等 | 给本地模型配聊天前端 | https://github.com/open-webui/open-webui | NOASSERTION | 活跃 · 159.4K / 23.1K · 推送 11-23 |
| **AnythingLLM** | local-first 的 Agent 体验：模型和应用都归你自己 | 一体化本地 AI 工作区 | https://github.com/Mintplex-Labs/anything-llm | MIT | 活跃 · 68.6K / 7.7K · 推送 11-23 |
| **Opcode** | Claude Code 的 GUI 应用与工具包：自建 Agent、管理交互式会话、跑安全的后台 Agent；仓库已迁到 `winfunc/opcode` | 给 Claude Code 配桌面控制台 | https://github.com/winfunc/opcode | AGPL-3.0 | 活跃 · 22.5K / 1.7K · 推送 11-06 |
| **hermes-agent-self-evolution** | Hermes Agent 的进化式自我改进：用 DSPy + GEPA 优化技能、提示词和代码 | Agent 自我进化实验 | https://github.com/NousResearch/hermes-agent-self-evolution | 未声明 | 活跃 · 5.8K / 0.7K · 推送 06-17 |

> 三个判断。第一，hermes-agent-self-evolution 是 Hermes 的自我进化实验仓库，许可证「未声明」，最近推送停在 2026-06-17——当研究代码看，别当生产依赖。第二，n8n 自称「fair-code」，API 许可证字段是 `NOASSERTION`，商用前读原文。第三，Opcode 是 AGPL-3.0，做托管服务前先过法务。OpenClaw 展开看 [OpenClaw](../hermes/03-OpenClaw.md)，Hermes 看 [Hermes 是什么](../hermes/01-Hermes是什么.md)。

### 协作层：多个 Agent、跨厂商、用技能包分工（9 个）

#### 类别 16：Multi-Agent / 多 Agent 协作（4 个）

一个人能力再强也有上限，让多个 Agent 组队干活。常见编排：顺序（流水线）、并行（汇总）、层级（主管拆活）。

| 项目 | 定位一句话 | 能力位 | 官方仓库 | 许可证 | 快照状态 |
|---|---|---|---|---|---|
| **Paperclip** | 「大家用来在工作中管理 Agent 的开源应用」 | 管理一群干活的 Agent | https://github.com/paperclipai/paperclip | MIT | 活跃 · 116.5K / 19.3K · 推送 11-24 |
| **MetaGPT** | 「The Multi-Agent Framework: First AI Software Company」 | 多 Agent 软件开发流程 | https://github.com/FoundationAgents/MetaGPT | MIT | 活跃 · 71.5K / 9.1K · 推送 01-21 |
| **AutoGen** | 微软的 agentic AI 编程框架 | 已归档：只看历史设计 | https://github.com/microsoft/autogen | CC-BY-4.0 | 已归档 · 62.0K / 9.4K · 最后推送 11-12 |
| **CrewAI** | 编排角色扮演、自主 AI Agent 的框架 | 简单的角色分工式多 Agent | https://github.com/crewAIInc/crewAI | MIT | 活跃 · 61.2K / 9.3K · 推送 11-24 |

> 两条选型提醒，本轮都变了。其一，AutoGen 仓库已归档（最后推送 2026-11-12）。上一版写的是「AutoGen 与 Semantic Kernel 合并为微软的新框架，旧仓库进维护模式，新项目直接评估它」——本轮快照里，那个新框架的仓库地址返回 404（不存在或已改名），合并这件事本轮资料无法复核。所以这条建议改成：新项目别从 AutoGen 起步；要选微软系框架，以微软官方文档当前给出的仓库为准。其二，MetaGPT 状态活跃，但最近推送仍停在 2026-01-21，距快照日约 10 个月——把它当「设计参考」，别指望快速修 issue。
>
> Paperclip 的简介也换了：上一版叫「零人公司、Agent 公司化编排」，现在是「大家用来在工作中管理 Agent 的开源应用」——定位从「替人开公司」收窄到「管好一群干活的 Agent」。

#### 类别 17：A2A — Agent 间通信协议（1 个）

MCP 解决 Agent 怎么调工具，A2A 解决 Agent 怎么跟另一个 Agent 说话——不同框架的 Agent 互相发现、通信、协作。

| 项目 | 定位一句话 | 能力位 | 官方仓库 | 许可证 | 快照状态 |
|---|---|---|---|---|---|
| **A2A** | Agent2Agent：让不透明的 agentic 应用之间通信与互操作的开放协议 | Agent 之间通信协议 | https://github.com/a2aproject/A2A | Apache-2.0 | 活跃 · 26.7K / 2.7K · 推送 11-20 |

> 上一版记录过「2025-06 起移交 Linux Foundation 治理」（2026-08-27 核实）；本轮快照未覆盖治理归属，以官方仓库为准。原理看 [A2A 与 Agent 协作协议](../agent开发/05.5-A2A与Agent协作协议.md)。

#### 类别 18：Skills 技能包（4 个）

把提示词、SOP、脚本打包成一个目录，装进编码 Agent 就改变它的工作方式——这是 2026 年增长最快的生态位：有人靠四条铁律约束 AI 行为，有人靠一个输出格式 skill 省掉一半废话，官方则直接开源自家技能库当参考答案。装技能和装插件一样有供应链风险，装前先读一遍内容。

| 项目 | 定位一句话 | 能力位 | 官方仓库 | 许可证 | 快照状态 |
|---|---|---|---|---|---|
| **superpowers** | agentic skills 框架 + 软件开发方法论 | 给编码 Agent 装一套工程纪律 | https://github.com/obra/superpowers | MIT | 活跃 · 325.4K / 28.9K · 推送 11-03 |
| **anthropics/skills** | Anthropic 的 Agent Skills 公开仓库 | 照官方样例写自己的 Skill | https://github.com/anthropics/skills | 未声明 | 活跃 · 199.6K / 23.4K · 推送 11-16 |
| **agentskills/agentskills** | Agent Skills 的规范与文档 | 查技能包按标准怎么写 | https://github.com/agentskills/agentskills | Apache-2.0 | 活跃 · 27.6K / 2.1K · 推送 11-04 |
| **google/skills** | Google 产品与技术的 Agent Skills | 看 Google 怎么组织技能包 | https://github.com/google/skills | Apache-2.0 | 活跃 · 24.6K / 2.0K · 推送 11-24 |

> 三个变化：superpowers 涨到约 325.4K；anthropics/skills 涨到约 199.6K，许可证字段是「未声明」；新收 agentskills/agentskills——Agent Skills 的规范与文档仓库，想知道一个技能包「按标准该怎么写」，看它，不看某个具体的技能包。

### 工程层：上线前后的评测、观测、护栏与界面（17 个）

#### 类别 19：Agent 前端 / 人机界面（4 个）

Agent 做出来了，人怎么用？这一层是上一版的空白。

| 项目 | 定位一句话 | 能力位 | 官方仓库 | 许可证 | 快照状态 |
|---|---|---|---|---|---|
| **CopilotKit** | Agent 与 Generative UI 的前端栈（React、Angular、Mobile、Slack 等），AG-UI 协议的作者 | 给 Agent 配前端 | https://github.com/CopilotKit/CopilotKit | MIT | 活跃 · 38.9K / 4.8K · 推送 11-24 |
| **AG-UI** | Agent-User Interaction Protocol：把 Agent 接进前端应用 | Agent 与前端之间的协议 | https://github.com/ag-ui-protocol/ag-ui | MIT | 活跃 · 21.5K / 2.2K · 推送 11-24 |
| **assistant-ui** | TypeScript / React 的 AI 聊天组件库 | 聊天界面组件 | https://github.com/assistant-ui/assistant-ui | MIT | 活跃 · 13.4K / 1.4K · 推送 11-24 |
| **AI Elements** | 基于 shadcn/ui 的组件库与自定义注册表，帮你更快搭 AI 原生应用 | AI 应用的 UI 组件 | https://github.com/vercel/ai-elements | NOASSERTION | 活跃 · 2.5K / 0.3K · 推送 10-14 |

> 三个仓库三种层次：AG-UI 是协议（Agent 和前端之间传什么），CopilotKit 是按这个协议做的前端栈（它的简介里写着自己是 AG-UI 协议的作者），assistant-ui 和 AI Elements 是组件库（前者只做聊天界面，后者基于 shadcn/ui）。只要一个聊天框，用组件库；要让 Agent 的过程在界面上看得见，才上协议 + 前端栈。

#### 类别 20：评测 / 反思（3 个）

人做完题会检查一遍，Agent 也该会。评测框架让 Agent 的输出可量化、可对比。

| 项目 | 定位一句话 | 能力位 | 官方仓库 | 许可证 | 快照状态 |
|---|---|---|---|---|---|
| **promptfoo** | 测 Prompt、Agent 与 RAG；面向 AI 的红队 / 渗透 / 漏洞扫描 | 测 Prompt / Agent 输出 | https://github.com/promptfoo/promptfoo | MIT | 活跃 · 27.6K / 2.8K · 推送 11-24 |
| **DeepEval** | 「The LLM Evaluation Framework」 | LLM / RAG / Agent 测试 | https://github.com/confident-ai/deepeval | Apache-2.0 | 活跃 · 19.6K / 2.3K · 推送 11-24 |
| **Ragas** | LLM 应用评测；仓库已改名为 `vibrantlabsai/ragas` | RAG 质量评估 | https://github.com/vibrantlabsai/ragas | Apache-2.0 | 活跃 · 16.4K / 1.8K · 推送 11-14 |

> Ragas 仓库已从 `explodinggradients/ragas` 改名。promptfoo 的简介扩到了红队与漏洞扫描；「已并入 OpenAI、仍开源」是 2026-08-27 的核实记录，本轮快照只显示仓库活跃、MIT，归属未复核，以官方公告为准。评测方法看 [Prompt 评测与迭代](../prompt工程/06-Prompt评测与迭代.md)。

#### 类别 21：可观测 / 反馈闭环（3 个）

Agent 在生产环境里跑不稳，靠的是工程手段兜底。可观测看调用链路，反馈闭环收数据迭代。

| 项目 | 定位一句话 | 能力位 | 官方仓库 | 许可证 | 快照状态 |
|---|---|---|---|---|---|
| **Langfuse** | 开源 AI 工程平台：AI Gateway、Agent 可观测、评测、Prompt / Skill 管理，基于 OpenTelemetry | LLM 调用链路 / 反馈 / 评估 | https://github.com/langfuse/langfuse | NOASSERTION | 活跃 · 37.8K / 4.3K · 推送 11-24 |
| **Phoenix** | AI Observability & Evaluation | LLM 可观测 / 实验分析 | https://github.com/Arize-ai/phoenix | NOASSERTION | 活跃 · 12.4K / 1.3K · 推送 11-24 |
| **OpenLLMetry** | 基于 OpenTelemetry 的 GenAI / LLM 应用开源可观测 | 把 LLM 调用接进现有监控 | https://github.com/traceloop/openllmetry | Apache-2.0 | 活跃 · 7.6K / 1.2K · 推送 11-23 |

> Langfuse 的简介扩成了四件事（AI Gateway、可观测、评测、Prompt / Skill 管理），底层是 OpenTelemetry；新收的 OpenLLMetry 也基于 OpenTelemetry——可观测这一层在标准化：只要 Agent 框架按 OpenTelemetry 埋点，后端用哪家可以后决定、随时换。两条 2026-08-27 的核实记录仍有效，本轮 API 字段都是 `NOASSERTION`：Langfuse 主体 MIT、`ee/` 目录例外；Phoenix 用 Elastic License 2.0，不是标准开源协议。商用前以仓库 LICENSE 原文为准。

#### 类别 22：幻觉 / 安全护栏（4 个）

大模型是概率预测器，会编出看起来合理其实是错的内容。护栏框架做输出校验和约束。

| 项目 | 定位一句话 | 能力位 | 官方仓库 | 许可证 | 快照状态 |
|---|---|---|---|---|---|
| **garak** | LLM 漏洞扫描器；仓库已迁到 `NVIDIA/garak` | 上线前扫模型漏洞 | https://github.com/NVIDIA/garak | Apache-2.0 | 活跃 · 10.2K / 1.5K · 推送 11-23 |
| **Guardrails AI** | 给大语言模型加护栏 | 输出校验与约束 | https://github.com/guardrails-ai/guardrails | Apache-2.0 | 活跃 · 7.6K / 0.8K · 推送 11-18 |
| **NeMo Guardrails** | NVIDIA 的开源库：给 LLM 与 agentic 应用加可编程的安全与安保控制；仓库已迁到 `NVIDIA-NeMo/Guardrails` | 对话与 Agent 行为护栏 | https://github.com/NVIDIA-NeMo/Guardrails | NOASSERTION | 活跃 · 7.6K / 0.9K · 推送 11-19 |
| **LLM Guard** | LLM 交互的安全工具包 | 已归档：只看存量 | https://github.com/protectai/llm-guard | MIT | 已归档 · 3.2K / 0.5K · 最后推送 07-08 |

> 这一版从 1 个扩到 4 个，分工不同：Guardrails AI 管输出（校验、约束结构化输出）；garak 管的是「上线前把模型的弱点扫一遍」，原地址 `leondz/garak` 已迁到 NVIDIA 组织；NeMo Guardrails 管对话和 Agent 行为的可编程安全控制。LLM Guard 已归档（最后推送 2026-07-08），别选。

#### 类别 23：低代码 Agent 平台（3 个）

不想写代码也能搭 Agent，可视化拖拽。

| 项目 | 定位一句话 | 能力位 | 官方仓库 | 许可证 | 快照状态 |
|---|---|---|---|---|---|
| **Dify** | 在一个协作工作区里搭 Agentic 工作流和 RAG pipeline，支持丰富的模型与工具；可部署到云、VPC 或自托管 | 企业级 LLM 应用平台 | https://github.com/langgenius/dify | NOASSERTION | 活跃 · 161.8K / 25.5K · 推送 11-24 |
| **Langflow** | 构建与部署 AI 驱动的 Agent 和工作流的工具 | 可视化搭 Agent / RAG | https://github.com/langflow-ai/langflow | MIT | 活跃 · 156.9K / 10.4K · 推送 11-24 |
| **Flowise** | 「Build AI Agents, Visually」 | 已归档：只看历史设计 | https://github.com/FlowiseAI/Flowise | NOASSERTION | 已归档 · 55.6K / 25.1K · 最后推送 08-13 |

> Flowise 已于 2026-08-13 归档（read-only），本轮状态不变，新项目别选它。三个里真要选：个人 / 小团队上 Langflow（MIT），企业级上 Dify。Dify 的许可证字段是 `NOASSERTION`——2026-08-27 核实记录为「基于 Apache-2.0 加附加条款」的自定义协议，本轮字段与「非标准协议」的情况一致，商用前读一遍原文。要的是通用工作流自动化（不只为 Agent），看类别 15 的 n8n。

---

## 踩坑清单：症状 → 原因 → 解法

| 症状 | 原因 | 解法 |
|---|---|---|
| 照旧教程装了某个项目，能跑，但 issue 没人理、再也不发版 | 仓库已归档（只读）。本轮 4 个：Flowise、AutoGen、Roo Code、LLM Guard | 换同能力位仍在更新的：Flowise → Langflow / Dify；AutoGen → CrewAI / Paperclip；Roo Code → Cline / Kilo Code；LLM Guard → Guardrails AI / garak / NeMo Guardrails |
| clone 旧地址能打开，CI 却挂了，或者包名和文档对不上 | 仓库改名或迁移组织。本轮 9 个，如 LLaMA-Factory、Ragas、FastMCP、OpenHands | 以本表「官方仓库」列为准。GitHub 会把旧地址重定向过去，但你脚本、CI、锁文件里写死的路径不会自动改 |
| 按 Star 选了个「很火」的框架，踩坑时发现半年没人合并 PR | Star 是累计值，不反映活跃度 | 先看「最近推送」：MetaGPT 停在 2026-01-21，Aider 停在 2026-05-22，DeepSeek-R1 停在 2025-06-27 |
| `pip install` 成功、`import` 也过，一调用就报错 | 安装命令只装包；运行要配 API key、模型或向量库，这些不在 pip 里 | 按各仓库 README 配置；先把「装完怎么验证」那一步跑过，再写业务代码 |
| 商用后被法务打回 | 把 `NOASSERTION` /「未声明」当成开源 | 上线前打开仓库根目录的 LICENSE 读原文；AGPL 的三个（Skyvern、Opcode、Obsidian Copilot）做 SaaS 前先问法务 |
| 给编码 Agent 装了一堆 skills，行为开始变得诡异 | 技能就是提示词 + 脚本，会进你的上下文和执行链，是供应链风险 | 装前通读内容；只想改一个行为就装单项，别一口气装全家桶 |

---

## 怎么挑：按角色选型

先给结论：**大多数人从「搭一个能跑的」开始就够了**——RAGFlow（文档问答）、Mem0（记忆）、browser-use（浏览器干活）三个里挑一个装，跑通链路比收藏强百倍。下面是按场景的完整对照：

| 你的角色 / 场景 | 优先看 | 别用 / 慎用 | 我的判断 |
|---|---|---|---|
| 想理解 Token / 上下文窗口 | tiktoken | — | 唯一要看的，别浪费时间 |
| 想在本机跑模型 | Ollama 起步；要吞吐上 vLLM 或 SGLang；MLX 路线看 MLX-LM | — | 先把模型跑起来，再谈服务化 |
| 想微调一个垂直模型 | Unsloth + LLaMA-Factory；偏强化学习看 TRL | — | Unsloth 快，LlamaFactory 全，先 Unsloth 试水 |
| 给产品加文档问答 | RAGFlow（开箱即用）或 LlamaIndex + Chroma（自由拼装）；图结构看 GraphRAG / LightRAG | — | 要开箱即用选 RAGFlow；要自由拼装选 LlamaIndex |
| 给 Agent 加记忆 | Mem0（最主流）；要知识图谱看 Graphiti；要本地跑看 Supermemory | 把 `getzep/zep` 当引擎本体 | 先 Mem0，文档最全；再按数据是否出本机决定 |
| 给 Agent 接工具 | MCP：awesome-mcp-servers 找现成的，python-sdk / FastMCP 自己写 | 自己造一套协议 | 别自己写协议，先翻目录找现成的 |
| 搭一个多步任务 Agent | LangGraph（状态机 / 循环编排）；Python 轻量选 Pydantic AI / smolagents；TypeScript 选 Mastra | — | 比裸 LangChain 更贴近「真 Agent」 |
| 多个 Agent 协作 | CrewAI（简单）/ Paperclip（管理一群干活的 Agent） | AutoGen（已归档） | 新项目别再从 AutoGen 起步 |
| 选编码 Agent | Claude Code / Codex / OpenCode / Gemini CLI；要 IDE 形态看 Cline | Roo Code（已归档） | 横向对比看横评篇，别只看 Star |
| 给编码 AI 装工程方法论 / 行为约束 | superpowers（全家桶）或轻量单项 Skill | 一口气全装 | 想体验完整纪律上全家桶；只想改一个行为就装单项 |
| 想照着官方样本写自己的 Skill | anthropics/skills + google/skills；查规范看 agentskills/agentskills | — | 官方样例是最稳的参照系 |
| 给 Agent 加输出校验 | Guardrails AI；上线前扫模型漏洞用 garak | LLM Guard（已归档） | 幻觉重灾区（提取、结构化输出）尤其值得上 |
| 上线后要观测 / 评估 | Langfuse + promptfoo；RAG 质量看 Ragas；已有监控系统看 OpenLLMetry | — | Langfuse 是生产标配 |
| 做语音 Agent | Pipecat / LiveKit Agents | — | 先确认延迟撑得住，再挑框架 |
| 做 Agent 产品的界面 | CopilotKit + AG-UI；只要聊天框看 assistant-ui | — | 要在界面上看到 Agent 的过程，才上协议 |
| 不写代码搭 Agent | Dify（企业级）/ Langflow（个人 / 小团队）；通用工作流自动化看 n8n | Flowise（已归档） | 别用已归档的 Flowise |
| 在自己的笔记库里用 Agent | Obsidian Local REST API（给外部 Agent 接）或 Obsidian Copilot（插件形态） | — | 想让哪家的 Agent 都能接，走 REST API / MCP 那条路 |

### 许可证速查（2026-11-24 快照，共 95 个）

| 许可证字段 | 数量 | 代表项目 | 能不能直接用 |
|---|---|---|---|
| MIT | 36 | LangChain、LangGraph、OpenClaw、OpenCode、superpowers、tiktoken | 能商用，保留版权声明与许可文本 |
| Apache-2.0 | 38 | Codex、Gemini CLI、Playwright、vLLM、SGLang、RAGFlow、Mem0、LlamaFactory、Unsloth | 能商用，保留声明 |
| BSD-2-Clause | 1 | Pipecat | 能商用，保留声明 |
| AGPL-3.0 | 3 | Skyvern、Opcode、Obsidian Copilot | 对外提供网络服务也要向用户提供源码；商用前找法务（不是法律意见） |
| CC-BY-4.0 | 1 | AutoGen（已归档） | 内容协议，署名即可；但仓库已归档，别新用 |
| `NOASSERTION` | 13 | Dify、n8n、Open WebUI、Flowise、Langfuse、Mastra、Crush、Phoenix、Copilot CLI、NeMo Guardrails、Smart Connections、AI Elements、MCP 官方 servers | API 没把它对上任何标准协议——常见于自定义或改过的协议，逐个读 LICENSE 原文 |
| 未声明 | 3 | anthropics/skills、anthropics/claude-code、hermes-agent-self-evolution | 没识别到许可证文件。没有许可证默认保留所有权利：看可以，商用或再分发先确认 |

---

![Agent 能力全景五层图](../assets/agent-5layer-panorama.png)

*图：Agent 能力全景五层图——底座、能力、智能、协作、工程，一层一层往上堆，每层都标注了代表项目。*

## 一句话收束

95 个项目看着多，其实就 5 层：**底座（12 个：分词 / 微调 / 推理模型 / 推理引擎）→ 能力（26 个：向量库 / RAG / 记忆 / MCP / Browser Use / 语音 / 知识库接入）→ 智能（31 个：SDK / 框架 / 编码 Agent / 端到端产品）→ 协作（9 个：Multi-Agent / A2A / Skills）→ 工程（17 个：前端 / 评测 / 可观测 / 护栏 / 低代码）**。挑一层你最关心的，装一个跑通，比把这 95 个全 Star 一遍都管用。

---

## 下一步

- 想追这个月谁在涨、谁在退？看 [GitHub 月榜盘点](./02-GitHub月榜盘点.md)。
- 编码 Agent 横向怎么选？看 [开源编程 Agent 横评](./03-开源编程Agent横评.md)；单个工具的用法看 [Claude Code 目录](../claude-code/README.md)、[Codex 目录](../codex/README.md)、[OpenCode 目录](../opencode/README.md)。
- 想从「能跑」到「原理懂了」？[Agent 全景总纲](../agent开发/00-Agent全景总纲.md) 讲 Agent 循环与工具编排，[RAG 工程大章](../agent开发/04-RAG工程大章.md) 讲检索；LangChain / LangGraph 的实战看 [框架全景与选型](../agent框架/11-框架全景与选型.md)。
- 想把模型搬到自己机器上跑？看 [本地模型目录](../本地模型/README.md)，Apple Silicon 机器直接翻 [Apple Silicon 本地推理](../本地模型/10-Apple-Silicon本地推理.md)。

---

## 参考来源

- GitHub 官方 API（repos 端点）仓库快照：Star、Fork、许可证、最近推送、归档状态，抓取于 2026-11-24。
- 各项目 GitHub 官方仓库主页（地址见各表「官方仓库」列）：https://github.com ，核实于 2026-08-27、2026-11-24。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
