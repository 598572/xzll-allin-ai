# 04 RAG 全家桶实战

> 对照本篇各官方来源核实于 2026-08-28；框架迭代较快，遇不一致以官方为准。

## 这一篇解决什么问题

[agent开发/04](../agent开发/04-RAG工程大章.md) 把 RAG 讲到了工程决定点：切片按什么边界、检索单路还是混合、评测闭环怎么建——demo 到生产的距离，全藏在这三件事里。那篇刻意不绑框架，每个决定点都配了手造对应物。这一篇反过来：看 LangChain 把五件套各自做成了什么组件，每个组件替你干了什么、没替你干什么。

没读过那篇也不影响往下读——手造五件套一句话各领走：读文档，自己给每种格式写解析；切片，自己写「按段切、超长再递归」的函数；嵌入，给模型 API 包一层 embed 函数；入库，直接调 Chroma 这类向量库的客户端；检索，自己封一个 search(query)。记住这五个动作，下面看框架把它们各自做成了什么。

结论先给：五组件与手造版概念完全同构，手造过就是认脸，没手造过就当这五个名词的初次点名。认完你会发现，框架替掉的是脏活——格式解析、递归切分、不同向量库的 API 差异；替不掉的是决定——切片策略、混合检索、评测闭环。

## 核心论点

先上对照表，下面五节逐个认脸：

| LangChain 组件 | 干什么 | 手造对应物（agent开发/04） |
|---|---|---|
| document loaders | 各种格式读成 Document | 每种格式手写一段解析 |
| text splitters | 长文档切片 | 手写“按段切、超长再递归”函数 |
| embedding models | 文本转向量 | 包一层 embed 函数 |
| vector stores | 入库与相似搜索 | 直接调具体向量库客户端 |
| retrievers | 统一检索接口 | 自己封装 search(query) |

对照表之外，四条先记住：

- **RecursiveCharacterTextSplitter 的参数直觉**：chunk_size 与 chunk_overlap 怎么定，默认值适合什么场景——但切片策略的决定点依然在你（框架给了刀，怎么切是你的事）。
- **retriever 是关键抽象**：统一接口返回文档列表，后面不管换向量库还是加混合检索，下游代码不动。
- **框架替不了的三件事**：切片策略选择、混合检索与重排、评测闭环——照常按 agent开发/04 的方法做，框架只是实现载体。
- **demo**：load → split → embed → store → retrieve → generate 完整最小 RAG，十几个组件调用跑通一条龙。

## document loaders：读文档收敛成一个方法

**为什么**：RAG 的第一公里是格式脏活。手造时网页用 requests 加解析库、PDF 换一套、CSV 再换一套，每种格式一段胶水。LangChain 把这层收敛成 BaseLoader 接口：统一用 `.load()` 拿全量，或 `.lazy_load()` 逐条迭代——大数据集不必一次性读进内存。

**怎么做**：网页用 WebBaseLoader，`bs_kwargs` 里塞一个 bs4 的 SoupStrainer 就能只留正文、扔掉导航和侧栏；PDF 用 PyPDFLoader（底层是 pypdf 库），一页一个 Document，metadata 自带 source 和 page；CSV 用 CSVLoader。形状如下（过滤规则按目标页面结构写）：

```python
from langchain_community.document_loaders import WebBaseLoader, PyPDFLoader
import bs4

loader = WebBaseLoader(
    web_paths=("https://example.com/docs/page/",),
    bs_kwargs=dict(parse_only=bs4.SoupStrainer(class_=("正文容器类名",))),
)
docs = loader.load()

pdf_loader = PyPDFLoader(file_path="paper.pdf")
for page in pdf_loader.lazy_load():
    print(page.metadata)  # {'source': 'paper.pdf', 'page': 0}
```

**怎么验证**：`len(docs)` 与 `docs[0].metadata`——source、page 对得上，解析就没歪。

一个提醒：官方 loader 概念页顶部已标注，这批文档将在 LangChain v1.0（2025 年 10 月）发布后弃用不再维护——loader 是这套组件里变化最快的部分，动手前以最新文档为准（[concepts/document_loaders](https://python.langchain.com/docs/concepts/document_loaders/)、[PDF how-to](https://python.langchain.com/docs/how_to/document_loader_pdf/)）。

## text splitters：框架给了刀，切法归你

**为什么**：切片是检索质量的天花板——嵌入模型再好，喂它一段被腰斩的半截话，向量表达的就是半截语义（这句话的完整论证在 agent开发/04，不重复）。RecursiveCharacterTextSplitter 把手造版里“按段落切、超长再往下递归”的标准套路做成了组件：按分隔符递归切分，尽量保持段落完整，名字里的 Recursive 就是这个意思。

**怎么做**：两行。注意来源包是 `langchain_text_splitters`：

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter

text_splitter = RecursiveCharacterTextSplitter(chunk_size=1000, chunk_overlap=200)
all_splits = text_splitter.split_documents(docs)
```

参数直觉表，四个名字就够用：

| 参数 | 怎么理解 | 常见取法 |
|---|---|---|
| `chunk_size` | 每块目标长度，默认按字符数 | 经典教程用 1000；小文档做实验 100 也够 |
| `chunk_overlap` | 相邻块重叠长度，防句子被拦腰切断 | 经典教程用 200，约两成；设 0 则完全不重叠 |
| `add_start_index=True` | 把块在原文中的起始偏移写进 metadata 的 start_index | 要溯源“这段出自原文哪里”时开 |
| `from_tiktoken_encoder` | 长度改按 token 数算而非字符数 | 按 token 计费或限长时用，如 `CharacterTextSplitter.from_tiktoken_encoder(encoding_name="cl100k_base", chunk_size=100, chunk_overlap=0)` |

**怎么验证**：`len(all_splits)` 是否符合量级预期；随手翻两块看首尾，确认没有把一句话切成两半；开了 add_start_index 就抽查 `metadata["start_index"]` 是否真能指回原文位置。

刀给了，切法归你：按标题层级切还是按固定长度切、表格要不要单独处理、代码块怎么保完整——这些决定框架不替你做，文末细说。

## embedding models：两个方法分开离线与在线

**为什么**：接口就两个核心方法，却把一条纪律写死了——`embed_documents` 批量嵌文档，入库前离线跑；`embed_query` 单条嵌查询，检索时在线跑。为什么拆开？入库是批量慢活，查询是单条快活，节奏完全不同，有的模型两端甚至是不同端点。手造版一个 embed 函数包打天下，框架用两个方法名逼你区分这两个场景。

**怎么做**：

```python
from langchain_openai import OpenAIEmbeddings

embeddings_model = OpenAIEmbeddings(model="text-embedding-3-large")
vectors = embeddings_model.embed_documents(["a", "b", "c", "d", "e"])  # 形状 (5, 3072)
query_embedding = embeddings_model.embed_query("单个查询")             # 单条向量
```

**怎么验证**：看返回形状——条数对得上，维度对得上（3072 是 text-embedding-3-large 的维度）。另外记一句老话：换嵌入模型等于全库重嵌，选型想清楚再动手。

官方文档：[concepts/embedding_models](https://python.langchain.com/docs/concepts/embedding_models/)。

## vector stores：增删查三件套

**为什么**：向量库这层，手造版直接调具体客户端——Chroma 一套 API、别的库另一套，换库要改一片代码。LangChain 把最小面收敛成三个方法：`add_documents` 入库、`delete` 删除、`similarity_search` 相似搜索。接口定了，换库不动下游。

**怎么做**：起步用 InMemoryVectorStore，零部署先把链路跑通；要持久化换 Chroma（`pip install -qU "langchain-chroma>=0.1.2"`），初始化时给 `persist_directory="./chroma_langchain_db"` 指个目录，重启不丢：

```python
from langchain_core.vectorstores import InMemoryVectorStore

vector_store = InMemoryVectorStore(embeddings)
document_ids = vector_store.add_documents(documents=all_splits)  # 返回每块的 UUID 列表
hits = vector_store.similarity_search("什么是 Retriever？", k=4)  # k 不传默认就是 4
vector_store.delete(ids=["doc1"])                                # 按 id 删
```

`similarity_search` 的通用参数就三个：query、k（默认 4）、filter（dict，按 metadata 过滤）。回来的 Document 只带 `page_content` 和 `metadata` 两个属性，别指望更多字段。要相似度分数，Chroma 有 `similarity_search_with_score`，返回 (结果, 分数) 对。

**怎么验证**：add_documents 返回的 id 数应等于切块数；搜一个文中确有的词，看回来的内容是否相关；delete 之后再搜同一个词，确认真删掉了。

官方文档：[concepts/vectorstores](https://python.langchain.com/docs/concepts/vectorstores/)、[Chroma 集成](https://python.langchain.com/docs/integrations/vectorstores/chroma/)。

## retrievers：换库不动下游的关键抽象

**为什么**：五件套里最值钱的抽象。它只约定一件事：输入一个 query 字符串，输出一串 Document。就这一个约定，下游代码再也不关心检索背后是哪家向量库、单路还是混合——这就是“换向量库、加混合检索，下游代码不动”的落点。它还是个 runnable——LCEL（LangChain Expression Language，把组件用竖线拼成链的那套语法，03 篇的主角）拼出来的东西统称 runnable，天生自带 invoke / batch / stream 三个统一方法，retriever 白拿这套接口。

**怎么做**：向量库一步转 retriever：`vectorstore.as_retriever()`，然后 `retriever.invoke(query)`。

想换挑法就透传参数：`as_retriever(search_type="mmr", search_kwargs={"k": 1, "fetch_k": 5})`。mmr（Maximal Marginal Relevance，最大边际相关性）：先取 fetch_k 个候选，再在「相关」和「互相不像」之间权衡着挑出 k 个，免得四条结果说的都是同一件事。

要自己造，实现 `_get_relevant_documents(query: str)` 就是一个自定义 retriever。要混合检索，EnsembleRetriever 把 BM25（按关键词匹配打分的老牌检索算法）与向量两路按权重融合，底层用 Reciprocal Rank Fusion（倒数排名融合：两路各自排序，按排名的倒数加权合成一个总排序）：

```python
from langchain_community.retrievers import BM25Retriever
from langchain.retrievers import EnsembleRetriever

bm25_retriever = BM25Retriever.from_documents(all_splits)  # 关键词路：接着上文切好的 all_splits 构造
vector_store_retriever = vector_store.as_retriever()       # 向量路：就是前一步的向量库转 retriever

retriever = EnsembleRetriever(
    retrievers=[bm25_retriever, vector_store_retriever], weights=[0.5, 0.5]
)
```

**怎么验证**：`retriever.invoke(query)` 返回列表、元素带 page_content 和 metadata；再把底层从单路向量换成 EnsembleRetriever，下游一行不改——抽象就算立住了。

进阶一步：官方文档里还有 query analysis——先让模型把用户问题改写成检索 query 加过滤条件（`llm.with_structured_output(Search)`），再带着 filter 去查。口子框架留了，改写策略还是你的（[concepts/retrievers](https://python.langchain.com/docs/concepts/retrievers/)）。

## 完整最小 RAG：六步一条龙

![RAG 六站管道：loaders 到 generate 六站串成一条龙，三个决定点气泡标出框架替不了的位置](../assets/rag-components.png)

图解：loaders 到 vectorstores 离线建库一次写入，retrievers 与 generate 每次在线问答；框架替掉的是格式解析、递归切分、各家 API 差异这些脏活，替不掉的是切片策略、混合检索、评测闭环三个决定。

load → split → embed → store → retrieve → generate。前三步离线建库，后三步在线问答；下面这份 demo 沿用 v0.3 代际经典教程的 LangGraph 串法——现行官方教程已改走 Deep Agents 路线（create_deep_agent 编排加检索工具），但要看清六步组件怎么咬合，这段编排仍是最短的路径（编排的来龙去脉见下一篇）：

```python
# pip install -U langchain langchain-openai langchain-community langchain-text-splitters langgraph beautifulsoup4
# 运行前设置 OPENAI_API_KEY 环境变量
from typing import TypedDict

from langchain.chat_models import init_chat_model
from langchain_community.document_loaders import WebBaseLoader
from langchain_core.documents import Document
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.vectorstores import InMemoryVectorStore
from langchain_openai import OpenAIEmbeddings
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langgraph.graph import START, StateGraph

# 1) Load：抓一页官方文档
loader = WebBaseLoader(
    web_paths=("https://python.langchain.com/docs/concepts/retrievers/",),
)
docs = loader.load()

# 2) Split：递归切分，块 1000 字符、相邻重叠 200
text_splitter = RecursiveCharacterTextSplitter(chunk_size=1000, chunk_overlap=200)
all_splits = text_splitter.split_documents(docs)

# 3) Embed + 4) Store：向量化后存入内存向量库
embeddings = OpenAIEmbeddings(model="text-embedding-3-large")
vector_store = InMemoryVectorStore(embeddings)
document_ids = vector_store.add_documents(documents=all_splits)  # 返回每块的 UUID
print(f"切出 {len(all_splits)} 块，入库 {len(document_ids)} 条")

# 提示词与模型：提示词用本地内联模板（带 {context} / {question} 两个变量槽位），模型任选一家 chat 模型
prompt = ChatPromptTemplate([
    ("system", "你是文档问答助手。仅依据给定的上下文回答，上下文里没有的信息就如实说明。"),
    ("user", "上下文：\n{context}\n\n问题：{question}"),
])
llm = init_chat_model("gpt-4o-mini", model_provider="openai")

# 5) Retrieve + 6) Generate：两个节点，LangGraph 串成一条链
class State(TypedDict):
    question: str
    context: list[Document]
    answer: str

def retrieve(state: State):
    retrieved_docs = vector_store.similarity_search(state["question"])
    return {"context": retrieved_docs}

def generate(state: State):
    docs_content = "\n\n".join(doc.page_content for doc in state["context"])
    messages = prompt.invoke({"question": state["question"], "context": docs_content})
    response = llm.invoke(messages)
    return {"answer": response.content}

graph_builder = StateGraph(State).add_sequence([retrieve, generate])
graph_builder.add_edge(START, "retrieve")
graph = graph_builder.compile()

result = graph.invoke({"question": "什么是 Retriever？输入输出是什么？"})
print(result["answer"])
```

一处黑盒先拆掉。上面的 prompt 是本地内联模板：一条 system 定规则、一条 user 带 `{context}` 与 `{question}` 两个变量槽位——generate 里喂的那两个键，正是对它来的。

建图三行也别慌：add_sequence 负责「链上的先后」，add_edge(START, "retrieve") 只负责「告诉图从哪个节点进场」；retrieve 和 generate 各自返回只带一个字段的 dict，图会把它并进 State（怎么并——覆盖还是追加——下一篇细讲）。这等价于 add_node 加 add_edge 的分步写法，下一篇两种都会见到。

预期效果：终端先打印切块数与入库数（两数相等），再打印一段基于该页面内容作答的回答；检索步不传 k，默认取回 4 块。换个问题重跑 `graph.invoke` 即可，建库部分不用再来一遍。想看中间过程，把 invoke 换成 `graph.stream(..., stream_mode="updates")` 就能逐节点打印更新。

## 框架替不了的三件事

五组件认完脸，该说清边界了。三件事框架不替你做，照常按工程方法来：

1. **切片策略**。RecursiveCharacterTextSplitter 保证的是“递归切、有重叠”，不保证“语义完整”——按标题层级切还是按字数切、表格和代码块怎么处理，决定点在你。刀是它给的，怎么切是你的事。
2. **混合检索与重排**。EnsembleRetriever 给了融合管道，但两路权重怎么配、要不要加重排器、错误码这类精确词为什么搜不到——框架给的是管道，不给判断。
3. **评测闭环**。切片调了、检索换了，好不好怎么知道？没有评测集，一切优化都是自我感动。这一环框架几乎没有伸手，也最不该伸手。

这三件事的完整打法——四类切法对比、元数据怎么设计、评测集怎么建——全在 [agent开发/04 RAG 工程大章](../agent开发/04-RAG工程大章.md) 里，本篇不重复。两篇的关系一句话：工程篇讲决定怎么做，框架篇讲决定用什么做。

## 官方源

- LangChain 文档：https://python.langchain.com
- LangChain GitHub：https://github.com/langchain-ai/langchain
- LangGraph 文档：https://langchain-ai.github.io/langgraph
- LangGraph GitHub：https://github.com/langchain-ai/langgraph

## 关联篇目

- [05 从 AgentExecutor 到 LangGraph](./05-从AgentExecutor到LangGraph.md)：编排的进化。
- [04 RAG 工程大章](../agent开发/04-RAG工程大章.md)：切片策略、混合检索、评测闭环的完整打法。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
