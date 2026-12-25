# 04 RAG 工程大章

> 对照本篇各官方来源核实于 2026-08-27；工具更新较快，遇不一致以官方为准。
> 2026-11-24 复核：嵌入模型现行型号、维度、上下文上限（Voyage AI、OpenAI、Gemini）与 Anthropic Files API、search results、Citations、OpenAI File search 已按官方页面逐条重核，新增「现行型号全表」与「官方 RAG 原生支持」两节；Qdrant quickstart 的代码形状沿用 2026-08-27 的核实结果，本轮未重新抓取。

## 这一篇解决什么问题

RAG 是被教程写烂但落地成功率奇低的重灾区：demo 五分钟，生产五个月。教程教你把向量库跑通，没教你每个环节真正决定成败的那一个选择——于是跑通容易，答准很难。本篇按工程链路走一遍，五件套每环讲透一个决定点。只想在 Obsidian 里给自己的笔记配 RAG、不碰代码的，走使用视角：方案级对比见 [obsidian/03](../obsidian/03-MCP与RAG知识库.md)，切片与嵌入选型的源码级实测见 [obsidian/05](../obsidian/05-RAG深度.md)；本篇是工程视角，讲自己从零搭。

## 先立主线：五件套与每环的决定点

朴素 RAG 五件套：切片 → 向量化 → 入库 → 检索 → 生成。链路本身没有任何秘密，demo 到生产的距离，藏在每一环的一个具体决定里：

| 环节 | 那个决定点 | 做错的典型症状 |
|---|---|---|
| 切片 | 按什么边界切 | 检索回来的段落单看读不懂；或一段混五个主题，精度稀释 |
| 向量化 | 选哪个嵌入模型 | 「退款」搜不回「把钱退回来」；换模型等于全库重嵌 |
| 入库 | payload 带哪些元数据 | 想按时间、来源、权限过滤时，无据可滤 |
| 检索 | 单路向量还是混合 | 错误码、类名这类精确词怎么都搜不到 |
| 生成 | 检索结果怎么注入 | 明明检索对了，答案还是错、还是漏 |

后面五节逐环展开，每节都按「为什么、怎么做、怎么验证」收口。五件套之外还有一道总开关——整条链路托管给平台，还是自己搭。它不改变每一环的决定点，只决定决定点归谁，放在「官方 RAG 原生支持」一节。

![图：RAG 五件套管道与每环决定点](../assets/rag-pipeline.png)
*图：前三环离线写入、后两环在线查询；五件套每环一个决定点，其中切片策略、混合检索、评测闭环是 demo 到生产之间最值得花时间的三个。*

## 环节一 切片：检索质量的天花板

**为什么它是天花板**：切片决定检索的基本单位，也就决定了后续所有环节的上限——嵌入模型再好，喂给它一段被腰斩的半截话，向量表达的就是半截语义。核心矛盾一句话：**语义完整性 vs 大小均匀**。切小了，一条 chunk 表达不了完整语义，上下文丢了；切大了，一条 chunk 混进多个主题，向量取平均之后跟谁都差点意思，检索精度被稀释。这个矛盾几乎没有平局——语义完整性通常应该赢，这就是为什么按文档结构（标题层级、段落边界）切，通常优于无脑按字数切。

四类主流切法，按工程上的优先级排：

| 切法 | 怎么切 | 优点 | 代价 | 适用 |
|---|---|---|---|---|
| 按字符 | 固定长度硬切，可带重叠窗 | 实现一行，大小绝对均匀 | 语义腰斩重灾区，表格代码必碎 | 只够跑原型 |
| 递归字符 | 按分隔符优先级（段落→句子→字）逐级降级切 | 兼顾大小与较完整语义，通用默认 | 边界仍是标点，不是语义 | 无结构的纯文本 |
| 按结构 | 按标题层级、段落、代码块、表格等文档结构切 | 语义完整性最好，天然带层级信息 | 依赖文档本身有结构；块可能超长需二次切 | Markdown、HTML、有规范的文档库 |
| 语义切 | 按句向量相似度的突变换切点 | 切点即话题边界 | 要先跑一遍嵌入，成本高、结果不稳 | 高价值长文，成本不敏感时 |

两个必须专门定规则的特例：**表格**被拦腰切开就是废数据——行头丢了，谁也看不懂，要么整表一条 chunk，要么按行拆但每行复制表头；**代码块**按语法边界（函数、类）切，别按行数。这两类东西在真实文档库里占比不高，但坏起来拉垮整条链路，因为它们恰恰是最高价值的检索目标。

还有一条单位问题，最容易被跳过：**量切片要用 token，别用字数**。嵌入模型的上下文上限是按 token 计的（下一节的表里全是 token），切片大小却常按「多少字」拍板，两边单位对不上，超限就在不知不觉中发生。OpenAI 官方的网站问答教程把工序排得很清楚：抓取 → 整理成表 → 分词计数 → 切长文本 → 画出每个切片的 token 直方图 → 建嵌入 → 问答。「计数」排在「切」前面，「直方图」用来在花钱建嵌入之前先看切片大小的分布。照这个顺序做，超长切片第一步就暴露，不用等检索结果莫名其妙时再回头查。

**怎么验证**：随机抽二十条切好的 chunk，每条问三句——单看这条能懂吗？关键词还全吗？表格和代码完整吗？三个「是」占八成以上，切片基本及格；不及格先别动模型，回去改切法。

## 环节二 向量化：一次选型，长期还债

**为什么说还债**：嵌入模型决定了整个向量空间的「三观」——什么算近、什么算远，全由它说了算。它一旦选定就成了库的地基：换嵌入模型等于全库重嵌、全量重建，数据量大了之后是一次伤筋动骨的迁移。所以这一环值得花的时间，比写十遍检索代码都多。

三条原则先立住：

- **语言匹配**：中文语料优先验证中文召回，英文向的模型处理中文普遍拉胯——使用视角的实测结论在 [obsidian/05](../obsidian/05-RAG深度.md)，那里连插件源码都翻到了。
- **上下文上限要大于切片大小**：切片八百字、模型上限五百字，超出的部分被静默截断——不报错、悄悄丢，比报错恶劣得多。这也是上一节切片大小不能拍脑袋定的另一个原因。
- **维度与成本一起看**：维度越高区分度通常越好，但存储和计算成本同步上涨；同预算下先比召回质量，再比维度。

### 现行型号全表（2026-11-24 复核）

先记一条容易想当然的事实：**Anthropic 不出自家的嵌入模型**。官方嵌入指南直接把你指向 Voyage AI by MongoDB，同时提醒多评估几家供应商。下面的数字照官方页面抄录；页面没给价格的写「以官方定价页为准」，别拿本文当报价单。

**Voyage AI 最新一代文本嵌入**

| 型号 | 上下文（token） | 维度 | 定位 |
|---|---|---|---|
| `voyage-4-large` | 32,000 | 1024（默认）、256、512、2048 | 通用与多语言检索质量最好 |
| `voyage-4` | 32,000 | 1024（默认）、256、512、2048 | 通用与多语言检索，质量与效率兼顾 |
| `voyage-4-lite` | 32,000 | 1024（默认）、256、512、2048 | 为延迟和成本优化 |
| `voyage-code-4` | 32,000 | 1024（默认）、256、512、2048 | 为代码检索与 Agent 编码场景优化 |
| `voyage-4-nano` | 32,000 | 2048（默认）、256、512、1024 | 开放权重（Apache 2.0 许可），下载下来自己跑；不通过 Atlas API 提供 |

上一代与领域型：`voyage-3-large`、`voyage-3.5`、`voyage-3.5-lite`、`voyage-code-3`（都是 32,000 token，1024 默认，可选 256、512、2048）；`voyage-finance-2`（32,000 token，1024 维，金融）；`voyage-law-2`（16,000 token，1024 维，法律）。哪个已进入生命周期末期、官方推荐换成哪个，以 MongoDB 文档的模型生命周期页为准。

**Voyage AI 的另外两类嵌入**（调用入口和 `embed()` 不同）：

| 类别 | 型号 | 上下文（token） | 维度 | 入口 |
|---|---|---|---|---|
| 多模态 | `voyage-multimodal-3.5` | 32,000 | 1024（默认）、256、512、2048 | `multimodal_embed()` |
| 多模态 | `voyage-multimodal-3` | 32,000 | 1024 | `multimodal_embed()` |
| 上下文化 chunk 嵌入 | `voyage-context-4` | 120,000 | 1024（默认）、256、512、2048 | `contextualized_embed()` |
| 上下文化 chunk 嵌入 | `voyage-context-3` | 120,000 | 1024（默认）、256、512、2048 | `contextualized_embed()` |

上下文化模型产出的 chunk 向量自带全文上下文，不用再手工给每个 chunk 补元数据。它的 120,000 token 上限有前提：`enable_auto_chunking` 设为 `true`；不设，则所有输入的 token 总数不能超过 32,000。

**Voyage AI 重排器**（入口是 `rerank()`）：

| 型号 | 上下文（token） | 定位 |
|---|---|---|
| `rerank-3` | 32,000 | 精度最高，官方推荐多数应用使用 |
| `rerank-3-lite` | 32,000 | 为延迟和成本优化 |
| `rerank-2.5`、`rerank-2.5-lite` | 32,000 | 上一代 |

**OpenAI**

| 型号 | 默认维度 | 最大输入（token） | 每美元约多少页（按每页约 800 token） | 官方文档列的 MTEB 得分 |
|---|---|---|---|---|
| `text-embedding-3-small` | 1536 | 8192 | 62,500 | 62.3% |
| `text-embedding-3-large` | 3072 | 8192 | 9,615 | 64.6% |
| `text-embedding-ada-002` | 官方页未给 | 8192 | 12,500 | 61.0% |

按输入 token 计费。把「每美元页数」换算成每百万 token 的单价（算例）：small 是 62,500 × 800 = 5,000 万 token 每美元，约 $0.02 每百万 token；large 是 9,615 × 800 ≈ 769 万 token 每美元，约 $0.13；ada-002 约 $0.10。large 的单价是 small 的约 6.5 倍，官方表上的得分差 2.3 个百分点——值不值，拿你自己的评测集说话。最终价格以官方定价页为准。

**Gemini**

| 型号 | 能力 | 备注 |
|---|---|---|
| `gemini-embedding-2` | 最新型号；Gemini API 里第一个多模态嵌入模型，把文本、图片、视频、音频、文档映到同一个嵌入空间，支持 100 种以上语言 | 多条输入只产出一个聚合向量；要一次拿到多个向量走 Batch API |
| `gemini-embedding-001` | 纯文本 | 仍然可用；可以对一组字符串逐条出向量 |

Gemini 的维度、上下文上限、价格，本轮抓取的页面正文没有列出，以官方页面为准。

**降维是第二个成本旋钮**。OpenAI 用 `dimensions` 参数缩短向量，官方的说法是不损失概念表达能力；Voyage 是在型号内直接选 256、512、1024、2048。维度不只是精度问题，也是存储账（算例）：原始 float32 每维 4 字节，100 万条向量在 1024 维下是 100 万 × 1024 × 4 ≈ 4.1 GB，降到 256 维是 ≈ 1.0 GB，还没算索引。先在小评测集上看降维掉多少召回，再决定。

### 怎么调：入参与返回

| 提供方 | 调用 | 入参 | 返回 |
|---|---|---|---|
| Voyage（Python） | `vo.embed(texts, model=..., input_type=...)` | `texts`：字符串列表；`model`；`input_type`：入库侧官方示例用 `"document"` | `result.embeddings`：向量列表，`voyage-4` 每条 1024 个浮点数 |
| Voyage（HTTP） | `POST https://ai.mongodb.com/v1/embeddings` | `input`、`model`、`input_type` | `data[].embedding`、`usage.total_tokens` |
| OpenAI（Python） | `client.embeddings.create(input=..., model=...)` | `input`：字符串或字符串数组；`model`；`dimensions`（可选）；`encoding_format`（示例用 `"float"`） | `data[].embedding`、`usage.total_tokens` |
| Gemini（Python） | `client.models.embed_content(model=..., contents=...)` | `model`；`contents` | `result.embeddings` |

Voyage 的接入：在 MongoDB Atlas 的项目导航栏选 AI Model APIs → Create model API key，起名后 Create；`export VOYAGE_API_KEY="<your model API key>"`。Python 包 `pip install -U voyageai`，要用 Atlas 的 key 需要 0.3.7 及以上版本；`voyageai.Client()` 自动读环境变量。TypeScript 客户端把 `environment` 选项设成 `https://ai.mongodb.com/v1`。限于某个地域的 key 用该地域的端点。

Gemini 有一道别的家没有的工序：**任务前缀**。官方强烈建议纯文本任务把任务指令按固定格式拼进输入，查询侧和文档侧格式不同，而且必须前后一致——文档按某种任务格式嵌入，查询也得按同一格式。

```text
# 非对称（检索类）：查询侧加任务前缀，文档侧带标题
查询：task: search result | query: {content}
      task: question answering | query: {content}
      task: fact checking | query: {content}
      task: code retrieval | query: {content}
文档：title: {title} | text: {content}        # 没有标题就写 title: none

# 对称（分类、聚类、语义相似）：查询与文档用同一个格式
task: classification | query: {content}
task: clustering | query: {content}
task: sentence similarity | query: {content}   # 只用来算文本相似度，官方明说别拿它做检索
```

### 能跑的 demo：嵌入入库再查

```python
# rag_embed_demo.py —— 官方嵌入模型 + Qdrant：切片入库、按查询检索
# Voyage 调用形状出自 Anthropic 官方嵌入指南，库操作形状出自 Qdrant quickstart
import math

import voyageai
from qdrant_client import QdrantClient
from qdrant_client.models import Distance, PointStruct, VectorParams

vo = voyageai.Client()                      # 自动读环境变量 VOYAGE_API_KEY

chunks = [
    ("网关 502 先查上游服务是否存活", "faq", 2026),
    ("账单可在个人中心按月导出", "faq", 2025),
]
result = vo.embed([c[0] for c in chunks], model="voyage-4", input_type="document")
vectors = result.embeddings                 # 每条 1024 个浮点数


def normalize(v):                           # 归一化之后，点积才等价于余弦
    norm = math.sqrt(sum(x * x for x in v))
    return [x / norm for x in v]


client = QdrantClient(url="http://localhost:6333")
client.create_collection(                   # 维度照嵌入模型的真实维度来，建库时一次定死
    collection_name="docs",
    vectors_config=VectorParams(size=len(vectors[0]), distance=Distance.DOT),
)
client.upsert(
    collection_name="docs",
    wait=True,
    points=[
        PointStruct(id=i, vector=normalize(v), payload={"text": text, "type": kind, "year": year})
        for i, ((text, kind, year), v) in enumerate(zip(chunks, vectors), start=1)
    ],
)

# 查询侧：把用户问题嵌成向量再检索（input_type 查询侧的取值以官方文档为准）
query = vo.embed(["网关报 502 怎么办"], model="voyage-4", input_type="query").embeddings[0]
hits = client.query_points(
    collection_name="docs",
    query=normalize(query),
    with_payload=True,
    limit=2,
).points
print([(h.id, h.payload["text"]) for h in hits])
```

预期效果：第一条命中是「网关 502 先查上游服务是否存活」。demo 里入库前先自己归一化，不赌模型输出——原因见下文「等价性陷阱」。

OpenAI 与 Gemini 的最小调用：

```python
from openai import OpenAI

client = OpenAI()
response = client.embeddings.create(input="Your text string goes here", model="text-embedding-3-small")
print(len(response.data[0].embedding))      # 默认 1536
```

```python
from google import genai


def prepare_query(query):
    return f"task: search result | query: {query}"


def prepare_document(content, title=None):
    if title is None:
        title = "none"
    return f"title: {title} | text: {content}"


client = genai.Client()
result = client.models.embed_content(
    model="gemini-embedding-2",
    contents=prepare_query("What is the meaning of life?"),
)
print(result.embeddings)
```

**怎么验证**：准备几组「同义不同词」的查询对——「退款」对「把钱退回来」、「报错」对「运行失败了」——分别当查询跑检索，看应命中的段落排第几。这一步五分钟，能避免一次全库重嵌的事故。

本地跑嵌入与重排是另一条路，适合数据不出内网或想把单次检索成本压到电费的场景：开放权重的模型怎么选、怎么部署，见 [本地模型/08 嵌入重排与语音本地化](../本地模型/08-嵌入重排与语音本地化.md)。Voyage 也放了开放权重的 `voyage-4-nano`（Apache 2.0 许可），走的就是这条路——代价是它不通过 Atlas API 提供，运维归你。

### 检索的度量底座：三种距离与一个等价性陷阱

向量检索的「相似」最终落到一个距离函数上。三种主流度量，公式和直觉都值得记：

| 度量 | 公式直觉 | 衡量什么 | 典型适用 |
|---|---|---|---|
| **余弦相似度**（cosine） | 两向量夹角的 cos 值，只看**方向**不看长度 | 语义方向是否一致 | 文本 embedding 的默认选择 |
| **点积**（DOT / inner product） | 对应位相乘再求和，方向×长度一起算 | 余弦与长度的合成 | 归一化后的向量；推荐/打分场景 |
| **欧氏距离**（L2） | 两点间直线距离 | 空间中的绝对远近 | 聚类分析；embedding 场景少用 |

**等价性陷阱（能救命的一条）**：向量**归一化后**（长度缩放到 1），点积与余弦**完全等价**——长度恒为 1，点积只剩方向分量。但**未归一化时两者不等价**：一个长度很大的向量即使方向不太齐，点积也可能大于一个方向完美但很短的向量。本文 Qdrant demo 里 `distance=Distance.DOT` 成立的前提是所用 embedding 模型输出已归一化（多数现代模型如此，但**以你所用模型的官方文档为准**）——模型不归一化却选了 DOT，检索结果会**系统性偏向「向量范数大」的文档**，而且这种错不报错、只表现为「排序莫名不对」，极难排查。选型三问：模型输出归一化吗？库里配置的度量和模型匹配吗？换模型时度量要不要跟着换？——三个答案都写进选型记录。拿不到第一问的答案，就像上面的 demo 那样自己归一化，把不确定项消掉。

## 环节三 入库：元数据要写入时就想好

**为什么单独算一环**：入库决定的不只是「存哪」，还有「每条数据随行带什么」。后面要讲的元数据过滤能不能用起来，完全取决于写入时有没有把时间、来源、文档类型、权限标签这些字段随点写进去——查询时才想起来补，就得全库重写一遍。元数据是写入时的事，不是查询时的事。

payload 里放什么，写入前过一遍这张表（字段名是本文 demo 自己起的，按业务改）：

| 类别 | demo 里的字段 | 为什么现在就要有 |
|---|---|---|
| 原文 | `text` | 重排要读、注入要用 |
| 文档类型 | `type` | 按类型过滤 |
| 时间 | `year` | 时效过滤、冷热分层 |
| 来源 | 路径或 URL | 答案要带出处；官方 search results 的 `source` 字段吃的就是它 |
| 权限标签 | 自定 | 权限要在检索层解决，见下文「过滤」 |

向量库横评不是本篇主题，直接用 Qdrant 演示最小闭环，代码形状全部来自官方 quickstart（来源：[Qdrant Quickstart](https://qdrant.tech/documentation/quickstart/)，2026-08-27 核实）。[01 篇](./01-最小可用Agent.md)里见过它的检索内核，这里补全从建库到查询的整条链：

```python
# rag_min_demo.py —— 建库、写入、查询的最小闭环（形状来自 Qdrant 官方 quickstart）
# 前置是 Docker 而不是 pip：docker pull qdrant/qdrant 起服务端，
# 映射 6333/6334 端口，并把宿主机目录挂到容器 /qdrant/storage——数据就落在挂载目录里
from qdrant_client import QdrantClient
from qdrant_client.models import Distance, VectorParams, PointStruct

client = QdrantClient(url="http://localhost:6333")        # 连本地 Docker 服务端

client.create_collection(                                  # 维度与距离度量，建库时一次定死
    collection_name="docs",
    vectors_config=VectorParams(size=4, distance=Distance.DOT),
)

client.upsert(                                             # 写入：点是 id / vector / payload 三字段
    collection_name="docs",
    wait=True,                                             # 等操作完成再返回
    points=[
        PointStruct(id=1, vector=[0.9, 0.1, 0.1, 0.4],
                    payload={"text": "网关 502 先查上游服务是否存活", "type": "faq", "year": 2026}),
        PointStruct(id=2, vector=[0.1, 0.8, 0.2, 0.3],
                    payload={"text": "账单可在个人中心按月导出", "type": "faq", "year": 2025}),
    ],
)

hits = client.query_points(                                # 检索入口是 query_points——旧教程里的 search 已不是 quickstart 口径
    collection_name="docs",
    query=[0.85, 0.2, 0.1, 0.3],                           # 演示用手造向量；真实场景换成嵌入模型对问题的输出
    with_payload=True,
    limit=2,
).points

print([(h.id, h.payload["text"]) for h in hits])
# 预期效果：打印最相近的 2 个点的 id 与文本；upsert 返回的 operation_info.status 为 COMPLETED 即写入成功
```

示例里的向量是手造的四维演示值，真实接入时替换成你选的嵌入模型的输出，接入方式以该模型的官方文档为准。顺带一句实话：quickstart 连删除操作都没有覆盖，生产要用的边界能力，逐项以官方文档为准去核——这正是本仓「无废话，源自官网」存在的理由。

**怎么验证**：upsert 后确认返回 `status=<UpdateStatus.COMPLETED>`；再拿一条已知数据当查询，确认它自己能被自己搜回来——这句听起来像废话，真实事故里救过很多次命。

## 环节四 检索：混合检索是标配，不是优化项

**为什么纯向量不够**：向量检索度量的是语义相似，而有一类查询要的不是「语义相近」，是「字面精确」——错误码、类名、函数名、专有名词。这类 token 在嵌入空间里几乎没有独立位置：10021 和 10022 的向量距离，可能跟它和一句无关闲聊的距离差不多。

拿我自己维护的开源 IM 项目 XZLL-IM 举一个亲历场景（对话内容脱敏虚构，场景是真的）：想在历史消息库里检索用户反馈过的一个连接错误码「10021」，纯向量检索返回的前几名全是聊「登不上」「一直转圈」的消息——语义确实相近，但没有一条真含这个码；真正含 10021 的那几条关键消息排得很靠后，甚至没进候选。换成关键词检索（如 BM25）这一路，一搜一个准。所以那句话的完整版是：**纯向量检索对精确词近乎失明；关键词检索 + 向量召回两路合并、再统一重排序，是对话质量立竿见影的一步——它属于标配，不属于锦上添花。**

这不是我一个人的判断：OpenAI 的托管 File search 工具，官方对它的描述就是「语义加关键词搜索」——平台自己做的检索也是混合的。

两路合并的检索流水线，文字时序走一遍：

```text
用户问「错误码 10021 怎么处理」
→ ① 查询准备：原句直接用——关键词路吃「10021」这个精确词，向量路吃整句语义
→ ② 范围收窄：按权限/时间/文档类型先过滤（见下节），约束在召回时下推，不是检索完再筛
→ ③ 双路并行召回，各取 top 20：
     ├→ 关键词路（BM25）：凡含「10021」的段落，一个不漏
     └→ 向量路（embedding）：没写 10021、但讲同一类故障的段落也召回来
→ ④ 融合：两路结果用排名融合（如 RRF）合成一张去重候选表——两路分数量纲不同，比排名才公平
→ ⑤ 重排：重排模型对候选逐条精算相关度，取 top 5——精算更准但更慢，所以只排在候选上
→ ⑥ 注入：top 5 连同各自来源进提示词，交给生成环节
```

**怎么验证**：攒一份「精确词探针清单」——把业务里的错误码、类名、产品专名各挑几个，逐个当查询，要求两路合并后必进前 3。这份清单顺手就是下一节评测集的第一批种子。

### 混合检索的三个机制件：BM25、RRF、重排器

上面时序图里的 ④⑤ 两步各自有值得展开的机制：

**BM25（关键词路的主力算法）**。它是 TF-IDF 的进化版，打分直觉一句话：**一个词在这篇文档出现得越多越相关（TF 项），但边际递减；这个词在全体文档里越稀有越值钱（IDF 项）；长文档天然词多，要打折（长度归一）**。两个可调参数决定曲线形状：`k1`（默认约 1.2）控制词频饱和速度——调大则重复出现更加分；`b`（默认 0.75）控制长度归一强度——b=0 完全不看长度，b=1 全额打折。RAG 场景极少需要动默认值，但要知道**它为什么对错误码、函数名这类稀有精确词一搜一个准**：这类 token 的 IDF 极高，几乎由它主导整篇得分。

**RRF（排名融合的默认答案）**。两路分数量纲不同（BM25 是无界分、余弦是 [-1,1]），直接加权平均就是灾难。RRF（Reciprocal Rank Fusion）绕开分数只看排名：

```text
RRF_score(d) = Σ_每一路  1 / (k + rank_i(d))      # k 常取 60
```

直觉：每一路给文档的排名越靠前贡献越大；`k=60` 的作用是把第 1 名和第 10 名的贡献差距压平（1/61 vs 1/70），避免单路霸榜——**两路都说「还行」的文档，大概率好过只有一路说「第一」的**。零参数拟合、对分数分布不敏感，是工程默认。要调的只有 k：调小放大头部权重，调大更平均。

**重排器（reranker）**。召回用的双塔（bi-encoder）把 query 和文档**分别**编码再算相似——两边的向量可以离线预计算，百万库毫秒级检索，代价是「两边没见过面」，精细语义交互全被压缩进单个向量。重排器用交叉编码器（cross-encoder）：**把 query 和文档拼在一起送进模型**，注意力层里每个词都能看见对方——精度高一截，代价是**每对 (query, doc) 都要跑一次完整前向**，百万库直接重排等于线性扫全库。所以流水线是「双塔粗召回 top 50~100 → 交叉精排取 top 5」：**用便宜的先缩小战场，用贵的在战场上找最优**。商用 API 的现行型号在环节二的表里：Voyage 的 `rerank-3` 官方推荐多数应用使用，上下文 32,000 token，入口是 `rerank()`，嫌慢换 `rerank-3-lite`。开源可自部署的以 bge-reranker 系列为代表（官方仓库可查）；本地怎么跑，见 [本地模型/08](../本地模型/08-嵌入重排与语音本地化.md)。

| 组件 | 结构 | 精度 | 速度 | 位置 |
|---|---|---|---|---|
| bi-encoder（双塔） | 分别编码 + 相似度 | 中 | 快（可预计算） | 召回层 |
| cross-encoder（交叉） | 拼接送模型 | 高 | 慢（逐对前向） | 重排层，只处理候选 |

### ANN 索引：百万级库检索不崩的秘密

库里只有一万条时，暴力扫（flat，逐条算距离）又准又快；到百万条，每条查询都要线性扫全库，延迟撑不住。**ANN（近似最近邻）索引**用「允许极少比例漏召回」换「数量级的提速」，两条主流路线：

| 路线 | 直觉 | 关键参数 | 权衡 |
|---|---|---|---|
| **HNSW**（分层小世界图） | 多层「跳表式」图：上层稀疏长边快速跨域、下层稠密短边精确定位；查询从顶层入口逐层下钻 | `M`（每节点连接数，默认 16，越大越准越占内存）、`ef_search`（搜索时候选队列长度，运行时可调） | 内存占用大；纯 RAM；查询快且稳，**当前默认首选** |
| **IVF**（倒排文件） | 先聚类把空间切成 `nlist` 个桶，查询只扫最近的 `nprobe` 个桶 | `nlist`（桶数，常取 √N 量级）、`nprobe`（扫的桶数） | 内存省、可配合 PQ 压缩；桶边界两侧易漏（查询向量在桶边缘时目标可能在邻桶） |

再叠加 **PQ（乘积量化）**：把向量切段、每段用码本压缩成几比特——内存降一个数量级，代价是距离计算变成查表近似，召回进一步打折。工程选型速查：**10 万级以下 flat（精确检索，别过度设计）；百万级 HNSW（默认）；亿级或内存吃紧 IVF+PQ（换来的召回损失用「提高召回数再重排」补回来）**。各向量库的参数名略有差异，以所用库的官方文档为准（Qdrant 的 HNSW 配置项即以官方文档口径为准）。

**调优的公共套路**：先固定一套「查询-应命中」探针集，然后只动一个参数看 recall 变化——HNSW 提 `ef_search`（几乎免费的精度）；IVF 提 `nprobe`（成比例增加延迟）；都不够就加召回量（top 20 → top 50）把漏的捞回来交给重排层。ANN 的召回损失不是缺陷，是**预算旋钮**——你要的最终指标是「重排后 top5 命中率」，不是索引层 recall@100。

## 过滤：先收窄范围，再谈相似度

**为什么是被低估的杠杆**：时间、来源、权限、文档类型，这些字段能把检索范围先收窄一个量级，比「检索完再祈祷模型自己挑对」靠谱得多。尤其企业场景里「谁有权限看这条」必须**在检索层解决，而不是生成层遮挡**——生成层遮挡的本质，是你已经把不该给的内容送进了上下文，只是求模型别说出口，这在安全上是裸奔。

过滤的写法延续上面的 demo，形状同样出自 quickstart：

```python
from qdrant_client.models import Filter, FieldCondition, MatchValue

hits = client.query_points(
    collection_name="docs",
    query=[0.85, 0.2, 0.1, 0.3],
    query_filter=Filter(must=[                              # 过滤随召回一起在库内执行
        FieldCondition(key="type", match=MatchValue(value="faq")),
    ]),
    limit=3,
).points
# 预期效果：只在 type 为 faq 的点里做向量检索——范围先收窄，再谈相似度
```

**怎么验证**：同一个查询，带过滤与不带过滤各跑一次，肉眼比对候选差异；再用一个「只有过滤后才该出现」的冷门文档做探针，确认过滤真的把窄门打开了。

多租户还有一层边界在文件存储而不在向量库：Anthropic Files API 的文件按 workspace 隔离、不按用户隔离，见下文——权限体系要一并想。

## 环节五 生成：检索的尽头是上下文预算

**为什么**：前四环把「捞得准」做完了，最后一环是「用得上」——检索回来十条、塞进去八条重复的，或者全部糊进窗口把问题本身挤到注意力边缘，前面全白干。注入策略本质是上下文预算问题：留几条、按什么顺序、带不带来源、超预算砍谁。

做法上是三个决定：**排序即重要度**，重排分高的放前面，别按检索距离原样倒；**来源必须随行**，每条注入内容都带来源——2026-11-24 复核后这一条的做法变了：别再在提示词里让模型自己报出处，用官方的 `search_result` 块加 citations，引用由 API 给出、指针保证有效，见下一节；**宁缺毋滥**，候选质量不行时，五条扯后腿的比两条靠谱的更糟。预算账怎么算，[prompt工程/04](../prompt工程/04-上下文预算管理.md) 是主场，那里展开。

**怎么验证**：顺着引用链查——这一步现在有硬指针可用，不用再靠模型自报。引用的原文就是错的，是检索问题；原文对、答案错，是注入或生成问题。一分钟定位。

## 官方 RAG 原生支持：Files API、search results、Citations、File search

自建五件套之外，各家官方都给了「少写几环」的原生件。它们不替你做决策——切片粒度、过滤字段、留几条仍然要你定——但把「把内容送进模型、并让答案指回出处」这一段做成了正式接口。按用处分三件：传文件的、给引用的、整条托管的。

### Files API：上传一次，按 `file_id` 引用（stable）

**机制**：create-once, use-many-times。文件传到 Anthropic 的存储，拿到一个 `file_id`；之后在 Messages 请求里用 `file_id` 引用，不必每次重传。模型侧，所有支持该文件类型的模型都能引用 `file_id`——图片所有现行模型都支持，PDF 与其它类型看对应页面的模型支持表。

| 步骤 | 做法 | 关键字段 |
|---|---|---|
| 上传 | `POST https://api.anthropic.com/v1/files` | 响应里的 `id` 就是 `file_id` |
| 引用 | 请求里放一个 `document` 块 | `{"type": "document", "source": {"type": "file", "file_id": ...}}` |
| 管理 | list、retrieve、delete | — |

```python
uploaded = client.files.upload(
    file=("document.pdf", open("/path/to/document.pdf", "rb"), "application/pdf"),
)
file_id = uploaded.id

response = client.messages.create(
    model="claude-opus-5-5",
    max_tokens=1024,
    messages=[
        {
            "role": "user",
            "content": [
                {"type": "text", "text": "Please summarize this document for me."},
                {"type": "document", "source": {"type": "file", "file_id": file_id}},
            ],
        }
    ],
)
print(response)
```

上传响应里有 `filename`、`mime_type`、`size_bytes`、`created_at`、`downloadable`、`expires_at`。`downloadable` 对你自己上传的文件是 `false`——只有 skills 或代码执行工具生成的文件才能下载。

**官方 WARNING，逐字理解**：上传的文件对整个 workspace 可见，不按终端用户、对话或会话隔离。能访问某个 workspace 的任意一把 API key，都能读该 workspace 下的任意文件。所以两条铁律：永远不要接受终端用户或其它不可信来源传来的 `file_id`——用户给一个别人的文件 ID，就能读到别人上传的内容；`file_id` 只当服务端引用，「用户 ↔ 文件」的映射表放在你的应用里。多租户的做法官方给了：一个租户一个 workspace，workspace 就是文件的隔离边界，每个组织默认最多 1,000 个 workspace。

另外两条限制：官方元数据里 Files API 不属于 ZDR eligible，文件会保留到被显式删除或到达配置的过期时间；单次请求最多 600 张图片或 600 页 PDF（200k 窗口的模型是 100），图片多、文档大时可能先撞上请求大小限制，而不是 token 上限。

### search results 与 Citations：让答案自带可核对的引用（stable）

**机制**：`search_result` 内容块让你自己的内容获得和网页搜索结果一样的引用待遇——每条引用带上你提供的来源与标题。两种给法：工具返回（动态 RAG，工具在运行时取内容）；直接放在 `user` 消息里（预取或缓存的内容）。开了 citations 后 Claude 自动引用，不需要任何特殊提示词。

| 字段 | 类型 | 必填 | 取值与限制 |
|---|---|---|---|
| `type` | string | 是 | 固定 `"search_result"` |
| `source` | string | 是 | 来源。任何稳定字符串都行：URL，或内部标识如 `kb://article-1234` |
| `title` | string | 是 | 标题 |
| `content` | array | 是 | 文本块数组，每块 `{"type": "text", "text": ...}`，`text` 非空。只支持文本，图片和其它媒体不行 |
| `citations` | object | 否 | `{"enabled": true}` 或 `{"enabled": false}`。**默认是关的**，官方页面每个示例都显式写了 `"enabled": true`；同一请求里所有 search result 的设置必须一致 |
| `cache_control` | object | 否 | 缓存设置，如 `{"type": "ephemeral"}` |

```python
from anthropic import Anthropic
from anthropic.types import (
    MessageParam,
    SearchResultBlockParam,
    TextBlockParam,
    ToolResultBlockParam,
)

client = Anthropic()

knowledge_base_tool = {
    "name": "search_knowledge_base",
    "description": "Search the company knowledge base for information",
    "input_schema": {
        "type": "object",
        "properties": {"query": {"type": "string", "description": "The search query"}},
        "required": ["query"],
    },
}


def search_knowledge_base(query):
    # 这里换成你的混合检索；返回的每一条都要带 source 和 title
    return [
        SearchResultBlockParam(
            type="search_result",
            source="https://docs.company.com/product-guide",
            title="Product Configuration Guide",
            content=[
                TextBlockParam(
                    type="text",
                    text="To configure the product, navigate to Settings > Configuration. "
                         "The default timeout is 30 seconds, but can be adjusted between 10-120 seconds.",
                )
            ],
            citations={"enabled": True},
        ),
    ]


messages: list[MessageParam] = [{"role": "user", "content": "How do I configure the timeout settings?"}]
response = client.messages.create(
    model="claude-opus-5",
    max_tokens=1024,
    tools=[knowledge_base_tool],
    tool_choice={                                  # 强制调用：检索这一步每次都跑
        "type": "tool",
        "name": "search_knowledge_base",
        "disable_parallel_tool_use": True,
    },
    messages=messages,
)

tool_use = next((block for block in response.content if block.type == "tool_use"), None)
if tool_use is not None:
    messages.append({"role": "assistant", "content": response.content})
    messages.append(
        {
            "role": "user",
            "content": [
                ToolResultBlockParam(
                    type="tool_result",
                    tool_use_id=tool_use.id,
                    content=search_knowledge_base(tool_use.input["query"]),   # 检索结果放这里
                )
            ],
        }
    )
    final_response = client.messages.create(model="claude-opus-5", max_tokens=1024, messages=messages)
    print(final_response)
```

预期效果：回答里引用到「默认 30 秒、可调 10 到 120 秒」的那句话，并带上 `Product Configuration Guide` 这个标题和对应来源。`tool_use` 块不一定是回复里的第一个块，所以官方示例是遍历去找，别取下标 0。

两条官方口径：提示词只要 JSON，回复里的引用可能很少甚至没有——要「结构化数据加每个值带引用」，看官方 Citations 页的专门小节；Managed Agents 上 `search_result` 只能放在工具结果里，不能放进 `user.message` 事件。

**为什么别再用提示词让模型自己标引用**。官方拿 citations 功能和提示词法做了对比：

| 对比项 | 提示词法（让模型输出引用） | Citations |
|---|---|---|
| 成本 | 让模型输出直接引文，花的是输出 token | `cited_text` 不计入输出 token |
| 可靠性 | 模型可能编造指向 | API 把引用解析成固定格式、直接抽取 `cited_text`，保证指针指向真实提供的文档 |
| 质量 | — | 官方评测里，显著更可能引用文档里最相关的片段 |

内容不多、不需要工具时，直接给 `document` 块开 citations 最省事（所有现行模型都支持）：

```python
response = client.messages.create(
    model="claude-opus-5-5",
    max_tokens=1024,
    messages=[
        {
            "role": "user",
            "content": [
                {
                    "type": "document",
                    "source": {"type": "text", "media_type": "text/plain", "data": "The grass is green. The sky is blue."},
                    "title": "My Document",
                    "context": "This is a trustworthy document.",
                    "citations": {"enabled": True},
                },
                {"type": "text", "text": "What color is the grass and sky?"},
            ],
        }
    ],
)
print(response)
```

### OpenAI File search：整条检索托管

**机制**：Responses API 里的托管工具。建 vector store、把文件传进去，模型需要时自己调这个工具取内容，你不用写检索代码。官方对它的描述是 semantic and keyword search——语义加关键词，和我们上一节的判断一致：平台自己做的也是混合检索。

三步（Python）：

```python
from openai import OpenAI

client = OpenAI()

# 1. 上传到 File API
with open("customer_policies.txt", "rb") as file_content:
    file_id = client.files.create(file=file_content, purpose="assistants").id

# 2. 建 vector store
vector_store = client.vector_stores.create(name="knowledge_base")

# 3. 把文件挂进 store，轮询到索引完成
result = client.vector_stores.files.create_and_poll(
    vector_store_id=vector_store.id,
    file_id=file_id,
)
if result.status != "completed":
    raise RuntimeError(f"File indexing ended with status: {result.status}")
print(result)
```

预期效果：状态到 `completed` 才算可用；官方页面把「查状态、循环到完成」单列成一步，别挂上文件就查。本文按 Python 示例取 `purpose="assistants"`。

Gemini 文档同样指向一个托管件：File Search 工具，官方的说法是让 RAG 更容易管理、更省成本；本篇不展开，细节以其官方页面为准。

### 托管还是自建

| | 托管（File search 一类） | 自建五件套 |
|---|---|---|
| 你少写的 | 切片、嵌入、入库、混合检索 | — |
| 你交出去的 | 切片粒度、索引参数、过滤字段的控制权；切片、嵌入、索引都在平台内部完成，能调到多细以官方检索指南为准 | — |
| 适合 | 文档量中小、要最快上线、没有检索调优的人力 | 精确词多、权限过滤复杂、要自己选嵌入模型与重排器、要自托管 |
| 折中 | Files API 传整份文档，自建检索做召回，`search_result` 做引用 | — |

我的判断：先用托管件把业务问题验真——有没有人问、答案有没有用；等「答不准」的具体 badcase 攒出来，再按上面五环的决定点逐个自建。反着来，容易在没人用的库上花三个月调索引。

## 进阶检索模式辨析：五件套之外的增强件

五件套跑通、评测集就位之后，这些进阶模式才值得逐个评估——每一个都是「解决某个具体失败模式」的专用件，不是通用升级：

| 模式 | 解决什么失败模式 | 做法 | 代价 | 何时值得 |
|---|---|---|---|---|
| **ParentDocument / small-to-big** | 小块检索准、但小块上下文不够答 | 用**小块**做检索单元，命中后回填其**父块**（整节/整页）进上下文 | 索引结构复杂一倍（两套粒度） | 检索准但答案缺上下文——最常见的下一步升级 |
| **多查询扩展** | 单一问法与文档措辞错位 | 模型先把 query 改写成 3~5 个变体，各查一路再融合 | 每次查询 ×N 倍检索成本 + 一次额外 LLM 调用 | 用户问法口语化、与文档语域差距大 |
| **HyDE** | query 与文档的「文体不对称」：问题是问句、文档是陈述 | 让模型先**虚构一篇假设答案**，拿假设答案的 embedding 去检索（答案与文档同文体，向量更近） | 一次 LLM 调用；假设答案跑偏会带偏检索 | 技术文档类语料效果显著；闲聊语料没必要 |
| **late chunking** | 先切块再嵌入，跨块的指代关系（「它」「该方法」）被腰斩 | **先过一遍长上下文 embedding 模型拿到 token 级表征，再按结构边界切池**——每块拿到的是「看过全文」的表征 | 自建：需要支持长上下文的 embedding 模型，工程改造深；托管：换一个调用入口 | 语料长、指代密集（论文、法律、规范类） |
| **GraphRAG / 图增强** | 多跳问题：答案需要跨文档拼接事实（A 的事实 + B 的事实 → 结论） | 离线抽取实体关系建图，检索时沿图扩展多跳子图 | 离线抽取管线贵；图质量决定上限 | 跨文档推理型问答；普通问答用不上 |
| **RAPTOR**（树状摘要索引） | 细节问题搜底层原文、总结性问题（「这批文档讲了什么」）只搜原文会漏 | 对文档**分层递归摘要**建树（原文 → 段落摘要 → 主题摘要），查询按问题粒度命中不同层 | 索引构建成本高；摘要层可能失真 | 语料量大且查询粒度混杂 |

表里的 late chunking 在 2026-11-24 复核时多了一个托管选项：Voyage 的 `voyage-context-4` 用 `contextualized_embed()` 直接产出带全文上下文的 chunk 向量，官方的说法是不用再手工给每个 chunk 补元数据。它解决的是同一个失败模式，代价从「改自己的嵌入管线」降到「换调用入口、全库重新嵌入」。

选型纪律与五件套时代一致：**每个模式都对应一种可复现的失败案例才引入**——拿评测集里的 badcase 对照表诊断，而不是看到新词就上。多数系统的真实路径是：五件套 → 混合检索 + 重排 → ParentDocument，然后停在这里；图增强和分层索引是真正的重武器，只在多跳/粒度混杂的明确需求下才动。Agentic RAG——让模型自己决定检索几轮、查什么——是另一条升级线，见 [agent框架/10 Agentic-RAG 与部署](../agent框架/10-Agentic-RAG与部署.md)。

## 评测：没有评测集，一切优化都是自我感动

**为什么是生死线**：改切片策略、换嵌入模型、加重排——每一项改完，体感都会说「好像好点了」。体感在工程上一文不值：它受最近一次对话影响、受问题难易影响、甚至受你当天心情影响。没有评测集，你就无法判断任何一次「优化」是真提升还是自我感动。所以评测集先于一切调参动作，这是本篇五件套之外唯一一件必须最先做的事。

评测集的建法很朴素：**真实问题清单 + 人工标好的应命中文档对**，每次改切片或换模型都跑一遍。落成五步模板：

1. **攒问题**：从真实使用记录里攒五十条用户原话——客服工单、同事日常提问、群里的求助。自己坐在工位上编的问题是最毒的毒药，因为它们总是恰好命中原有的切片方式。
2. **标命中**：每条问题人工标出「应该命中的文档（或 chunk）」。全流程唯一重人工的环节，五十条约半天，一次投入长期复用。
3. **定指标**：检索侧看命中率与排名，最常用 top-3 命中率（应命中文档进前三算过）；生成侧先抽样人工看，不急着自动化。
4. **脚本化**：评测跑进脚本，一条命令出分数、输出每条用例的命中排名。跑不进脚本的评价体系，两周后必死。
5. **进流程**：每次改切片、换模型、加重排，先跑评测再合并——分数降了就不许上，没有例外。

模板文件本身可以只是一份带格式的清单：

```yaml
# eval/rag-eval.yaml —— 一条一个用例，文件本身就是评测集
- id: "001"
  q: "错误码 10021 是什么意思"              # 真实问题原话，不润色
  expect_docs: ["docs/faq/error-codes.md"]  # 人工标注：应命中的文档
  must_hit_top: 3                           # 进前 3 算命中
```

预期效果：任何一次针对 RAG 的改动，跑一遍脚本就能拿到 top-3 命中率的前后对比——这份对比，是你在评审会上唯一的硬通货。

本篇的评测集只管检索侧的离线命中，往下的事在别的篇：

| 事项 | 在哪 |
|---|---|
| 评测集怎么攒、top-k 命中率怎么算、换模型前的回归 | 本篇 |
| 生成侧的忠实度与相关性怎么评、上线后怎么灰度、护栏怎么设 | [05 评测与上线](./05-评测与上线.md) |
| 线上把每次检索与生成串成一条调用链 | [11 可观测性与追踪](./11-可观测性与追踪.md) |

三处共用同一批真实问题：本篇的评测集就是 05 篇的输入，别各攒一份。

## 踩坑速查

| 症状 | 原因 | 解法 |
|---|---|---|
| 排序莫名偏向长文档，不报错 | 模型输出没归一化，库里却配了 `Distance.DOT` | 入库前自己归一化，或把度量换成余弦 |
| 中文语料召回差 | 选了没在中文上验证过的模型 | 先用「同义不同词」探针跑一遍再定型号 |
| 多租户下 A 用户读到 B 用户的文件 | 接受了用户传来的 `file_id`；文件只按 workspace 隔离 | 一租户一 workspace；`file_id` 只当服务端引用 |
| 答案里一条引用都没有 | citations 默认关闭，或提示词只要 JSON | 每条 `search_result` 显式写 `"enabled": true`，同请求内设置一致 |
| Gemini 一次传多条文本只回来一个向量 | `gemini-embedding-2` 对多输入做聚合 | 逐条调用，或走 Batch API |
| Gemini 检索质量差 | 没加任务前缀，或查询与文档的前缀不一致 | 按官方格式拼前缀，并保持一致 |
| File search 搜不到刚上传的文件 | 索引还没到 `completed` | 轮询状态到完成再查 |
| 上下文化嵌入报 token 超限 | 没开 `enable_auto_chunking`，总量却按 120,000 估 | 不开时所有输入的 token 总数不超过 32,000 |
| 换了嵌入模型后检索全乱 | 两个模型的向量空间不通 | 全库重嵌，度量跟着复核 |

## 关联篇目

- [05 评测与上线](./05-评测与上线.md)：本篇评测闭环之后的生成侧评测、放量与护栏主场。
- [本地模型/08 嵌入重排与语音本地化](../本地模型/08-嵌入重排与语音本地化.md)：嵌入与重排的本地部署。
- [10 上下文工程](./10-上下文工程.md)、[prompt工程/04 上下文预算管理](../prompt工程/04-上下文预算管理.md)：生成环节注入策略的上游，预算怎么算。
- [03 记忆与状态管理](./03-记忆与状态管理.md)：长期记忆的检索侧就是一套小型 RAG。
- [14 多模态与文档理解](./14-多模态与文档理解.md)：图片、PDF 这类非文本内容的理解。
- [07 Agent 安全](./07-Agent安全.md)：检索层权限过滤之上的 Agent 整体安全。
- [agent框架/04 RAG 全家桶实战](../agent框架/04-RAG全家桶实战.md)、[agent框架/10 Agentic-RAG 与部署](../agent框架/10-Agentic-RAG与部署.md)：框架视角的 RAG 实现与升级线。
- [obsidian/03 MCP 与 RAG 知识库](../obsidian/03-MCP与RAG知识库.md)：使用视角，在 Obsidian 里配插件的方案级对比。
- [obsidian/05 RAG 深度](../obsidian/05-RAG深度.md)：使用视角的源码级深挖，切片与嵌入选型实测。

## 参考来源

- Anthropic · Embeddings：https://platform.claude.com/docs/en/build-with-claude/embeddings （2026-11-24）
- Anthropic · Files API：https://platform.claude.com/docs/en/build-with-claude/files （2026-11-24）
- Anthropic · Search results：https://platform.claude.com/docs/en/build-with-claude/search-results （2026-11-24）
- Anthropic · Citations：https://platform.claude.com/docs/en/build-with-claude/citations （2026-11-23）
- Anthropic · Context windows：https://platform.claude.com/docs/en/build-with-claude/context-windows （2026-11-23）
- MongoDB · Voyage AI 模型生命周期：https://www.mongodb.com/docs/voyageai/models/lifecycle/ （2026-11-24）
- OpenAI · Vector embeddings：https://developers.openai.com/api/docs/guides/embeddings （2026-11-23）
- OpenAI · File search：https://developers.openai.com/api/docs/guides/tools-file-search （2026-11-23）
- OpenAI · Web QA with embeddings：https://developers.openai.com/api/docs/tutorials/web-qa-embeddings （2026-11-23）
- Gemini · Embeddings：https://aistudio.google.com/docs/embeddings （2026-11-24）
- Qdrant · Quickstart：https://qdrant.tech/documentation/quickstart/ （2026-08-27）

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
