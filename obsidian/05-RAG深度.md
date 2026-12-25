# RAG 深度：把 vault 变成可问答知识库

> 配合 Smart Connections 源码 + Copilot 官方文档核实，核实日期 2026-08-27。部分内部参数官网未公开，已标存疑。
>
> **2026-11-24 复核**：嵌入调用层（Ollama `POST /api/embed` 的请求参数、默认值、返回结构）对照 Ollama 官方嵌入文档逐条重核，纠正 3 处漂移（见 §②′ 的纠偏表与 §⑥）。Smart Connections / Copilot 两侧的源码级细节，本轮资料无法支持重新抓取，沿用 2026-08-27 的核实结果并逐节标注「以插件现行文档为准」。版本以官方为准。

Obsidian 生态有两条 RAG 路：**Smart Connections**（block-level、本地 embedding、隐私优先）和 **Copilot Vault QA**（对话式、可选 hybrid 检索）。这篇把 chunking、embedding 选型、召回调优、索引存储讲到源码级，最后给一个完整「问自己笔记」的实配流程。

> **先记住五件事，再往下读**：
> 1. **Smart Connections 按 Markdown 结构切块**（heading / 段落），不是常见的 token 滑窗——这是它和网上大多数 RAG 教程不一样的地方。
> 2. **中文 vault 的 embedding 首选 BGE-M3**（8K 长上下文）；默认的 bge-micro-v2 是英文向的，中文召回差是普遍共识。
> 3. **索引和查询必须是同一个 embedding 模型**——Ollama 官方文档 Tips 的原话。Copilot 切换 embedding 模型后必须 Force Reindex，否则维度不匹配，召回直接崩。
> 4. **Ollama `/api/embed` 的 `truncate` 默认 `true`**：超出模型上下文窗口的输入被截断，不报错。长笔记的后半段就这么悄悄丢了。
> 5. **`/api/embed` 返回 L2 归一化的单位向量**：算 cosine 就是算点积，别拿来源不明的向量跟它混进同一张索引。
>
> 方案级对比（Smart Connections vs Copilot Vault QA vs 自建）在 [03](./03-MCP与RAG知识库.md) §④，这篇钻到源码和参数。

## ① Chunking 策略（Smart Connections 源码级）

> 本节的源码级参数（`min_chars`、截断策略、key 命名）来自 2026-08-27 对源码的核实，本轮未重新抓取。Smart Connections 迭代快，以插件现行文档与源码为准。

Smart Connections 按 **Markdown 结构切**（不按 token 滑窗、不按 sentence），源码：[smart-blocks/parsers/markdown.js](https://raw.githubusercontent.com/brianpetro/jsbrains/main/smart-blocks/parsers/markdown.js)。

| 单位 | 切分规则 | key 命名 |
|---|---|---|
| Frontmatter | `---` 到 `---` 整体 | `#---frontmatter---` |
| Heading | H1–H6 正则，维护 heading 栈 | `#H1##H2#{1}`（编码层级） |
| 重复同名 heading | 同级追加 `[2]`、`[3]` | `#Overview[2]` |
| 普通段落 | heading 下连续非空行 | `#{n}` |
| Code block | 三反引号内 `#` 不当 heading | 继承父 heading |

**关键参数与行为**：
- **粒度两档**：Sources（整篇 note，粗、快）/ Blocks（段落级，精、重，需 Smart Environment 配置）
- **`min_chars` 默认 300 字符**（非 token），低于 300 不 embed
- **chunk 无上限**——超长 block **截断**（OpenAI adapter 按比例从尾砍；transformers adapter 迭代砍 10%），**不是滑窗切第二块**
- **breadcrumb 技巧**：embed 时在 block 文本前拼 heading 路径 `Folder > Note > Heading > Subheading\n内容`，让模型知道这段在结构里的位置

**Copilot Vault QA 的 chunk**：官方未公开 chunk size/overlap，新版 UI 已**移除配置项**（[issue #2120](https://github.com/logancyang/obsidian-copilot/issues/2120)），Free 档实际是整篇塞 context 而非经典切块。v4 重写后语义检索改由自家本地索引引擎 **Miyo**（miyo.md）承担，检索质量提升但内部参数依旧不公开——调优空间集中在 embedding 选型和 Max Sources 上。（2026-08-27 的核实结果，以插件现行文档为准。）

> ⚠️ **纠偏**：网上流传的「1500–3000 tokens per chunk」来自历史上有过一个同名的独立原型（OpenSearch + e5-small-v2），与官方插件**无代码关系，只是同名**。引用时务必区分。

![两种切块对比：左侧按标题结构切块、每段语义完整，右侧固定滑窗按 token 数滑动、省事但可能切断语义](../assets/chunk-split-vs-window.png)

*图：结构切块保语义、滑窗省事但可能切断语义——两者就是这段的关键取舍。*

**三种粒度怎么选**：

| 粒度 | 代表 | 好处 | 代价 | 什么时候用 |
|---|---|---|---|---|
| 结构切块 | Smart Connections Blocks | 块边界就是 heading 边界，一块是一个完整的语义单元；key 自带层级，命中后能定位到小节 | 块长方差大：短块不到 `min_chars` 不 embed，长块被截断 | 笔记结构规整——大多数自己写的知识库 |
| 整篇 | Smart Connections Sources；Copilot 免费档 | 零切块配置，上下文最全 | 长笔记的向量被稀释；受 chat 模型窗口和 token 成本约束；只能答「哪篇」，答不了「哪一节」 | 短笔记为主（卡片盒），只要文件级召回 |
| token 滑窗 | 自建 RAG 的常见做法 | 长度均匀，好批量 embed、好估成本 | 会把一个意思切两半；窗口和 overlap 两个参数都得调 | 笔记基本没有 heading，或大段无结构文本（PDF、网页剪藏） |

**「一块太长」要挨两刀**。结构切块没解决「单块过长」。Smart Connections 的做法是截断——上面写的从尾砍、迭代砍 10%。走 Ollama 时还有第二刀：`/api/embed` 的 `truncate` 默认 `true`，超出模型上下文窗口的输入直接截掉（官方原文：If true, truncate inputs that exceed the context window. If false, returns an error.）。两刀都不报错，所以症状只有一个：那段内容怎么都搜不到。先按 heading 把长笔记拆短，再谈调参——这一步最容易漏。

## ② embedding 选型大表

| 模型 | 维度 | 上下文窗口 | 大小 | 中文 | 声称 MTEB | 本地/云 | 价格（$/1M） | 依据 |
|---|---|---|---|---|---|---|---|---|
| **TaylorAI/bge-micro-v2**（Smart Connections 默认） | 384 | 本轮未核实 | 小 | 一般 | 未公开 | 本地 | 免费 | [SC transformers.js](https://raw.githubusercontent.com/brianpetro/jsbrains/main/smart-embed-model/adapters/transformers.js) |
| **nomic-embed-text v1.5** | 768（可变 64–768） | 本轮未核实 | 274MB | 中 | ~62.3 | 本地（Ollama） | 免费 | [arxiv 2402.01613](https://arxiv.org/html/2402.01613v2) |
| **mxbai-embed-large v1** | 1024 | 512 token（2026-08-27 核实，以 Ollama 模型页为准） | 670MB | 中 | ~64.7（官方称 SOTA） | 本地（Ollama） | 免费 | [mixedbread](https://www.mixedbread.com/blog/mxbai-embed-large-v1) |
| **BGE-M3** | 1024 | 8K | ~567M | **强**（100+ 语言） | ~66+ 多语言 | 本地/云 | 免费（开源） | [HF BAAI/bge-m3](https://huggingface.co/BAAI/bge-m3) |
| **OpenAI text-embedding-3-small** | 1536 | 本轮未核实 | 闭源 | 中 | ~62.3 | 云 | $0.02 | Copilot 默认推荐 |
| **OpenAI text-embedding-3-large** | 3072 | 本轮未核实 | 闭源 | 中-强 | ~64.6 | 云 | $0.13 | — |
| **Cohere embed-v3 multilingual** | 1024/384 | 本轮未核实 | 闭源 | 中-强 | 未公开 | 云 | $0.10 | [Cohere](https://cohere.com/blog/introducing-embed-v3) |
| **Jina v2 base-zh**（Smart Connections 内置可选，源码里是 `Xenova/jina-embeddings-v2-base-zh`） | 768 | 8192 token | ~0.27GB | 中-强 | 未公开 | 本地 | 免费 | [HF](https://huggingface.co/jinaai/jina-embeddings-v2-base-zh) |
| **`andersonbcdefg/bge-small-4096`**（Smart Connections 内置目录） | 384 | 4096 token | 本轮未核实 | 本轮未核实 | 未公开 | 本地 | 免费 | [SC transformers.js](https://raw.githubusercontent.com/brianpetro/jsbrains/main/smart-embed-model/adapters/transformers.js) |
| **`onnx-community/embeddinggemma-300m-ONNX`**（Smart Connections 内置目录） | 768 | 2048 token | 本轮未核实 | 本轮未核实 | 未公开 | 本地 | 免费 | [SC transformers.js](https://raw.githubusercontent.com/brianpetro/jsbrains/main/smart-embed-model/adapters/transformers.js) |

**这张表是怎么核实的**：Ollama 官方嵌入文档的代码示例统一用 `embeddinggemma` 这个模型名，没有逐模型列维度和上下文窗口，只给了一句总括——向量长度取决于模型，通常 384–1024 维。所以上表里 nomic / mxbai 两行的数字、各家模型的窗口，沿用 2026-08-27 对模型卡与厂商页的核实结果；价格与「声称 MTEB」同理，下单前自己再看一眼官方页。装之前先量一遍维度，命令在 §②′。

**选型要点**：
- **中文 vault** → `BGE-M3`（多语言强、8K 长上下文）或 `Jina v2 base-zh`；默认的 bge-micro-v2 / all-MiniLM-L6-v2 都是英文为主，中文效果差是普遍共识（[Discussion #1004](https://github.com/brianpetro/obsidian-smart-connections/discussions/1004) 里中国大陆用户的反馈）
- **本地零成本** → Ollama `nomic-embed-text` 或 `mxbai-embed-large`（Copilot 官方推荐 mxbai 优于 nomic，但 mxbai 上下文仅 512 token，长笔记要切）
- **召回质量最优** → OpenAI `text-embedding-3-large`（社区共识 OpenAI 仍显著优于本地，但要花钱 + 笔记外发）
- **Smart Connections 内置目录两个隐藏选项**（[transformers.js 源码](https://raw.githubusercontent.com/brianpetro/jsbrains/main/smart-embed-model/adapters/transformers.js)）：`andersonbcdefg/bge-small-4096`（384 维、4096 token——本地模型里少见的 4K 上下文，长段落不用切）、`onnx-community/embeddinggemma-300m-ONNX`（768 维、2048 token）

**按情况选**：

| 你的情况 | 选 | 别选 | 理由 |
|---|---|---|---|
| 中文笔记为主 | BGE-M3、Jina v2 base-zh | 默认的 bge-micro-v2 | 英文向模型在中文上分不开近义词 |
| 笔记短、想零成本全本地 | Ollama `nomic-embed-text` | 云端模型 | 768 维，不花线也不出本机 |
| 单篇动辄几千字 | BGE-M3（8K）、Jina v2（8192 token）、bge-small-4096 | mxbai（512 token） | 窗口小的模型会把后半段截掉，而且不报错 |
| 要最好的召回、能接受笔记外发 | OpenAI `text-embedding-3-large` | 本地小模型 | 社区共识云端仍占优，代价是 $0.13/1M 和隐私 |
| 只想先跑起来 | 插件默认模型 | — | 先打通链路，确认召回差再换；换完记得重建索引 |

### ②′ 嵌入调用层：Ollama `/api/embed` 逐字段（2026-11-24 对照官方文档）

插件替你把切块送去 embedding，自建脚本则直接调 Ollama。这一层原文只写了「调 `/api/embed`」，这次对照官方文档补全，并纠正 3 处漂移：

| # | 原文说法 | 2026-11-24 官方文档 | 影响 |
|---|---|---|---|
| 1 | Ollama 长笔记失败的原因是「`/api/embed` 512 token 限制」 | 512 是 mxbai 这类模型的上下文窗口，不是接口上限；接口层 `truncate` 默认 `true`，超窗直接截断 | 真正的坑是「不报错地丢后半段」，排错表已改 |
| 2 | 只讲了「维度不匹配」，没讲向量本身长什么样 | `/api/embed` 返回 L2 归一化的单位向量；维度取决于模型（通常 384–1024），可用 `dimensions` 指定 | cosine 退化成点积；`dimensions` 两端不一致同样让召回崩 |
| 3 | 「batch size > 1 报错 → Embedding Batch Size = 1」 | Ollama 原生 `/api/embed` 的 `input` 接受字符串数组，批量是一等能力 | 报错的是不支持 batch 的 OpenAI 兼容端点，别一棍子打死 |

**四种调用方式**（官方示例，把 `embeddinggemma` 换成你实际 pull 的模型）：

```bash
ollama run embeddinggemma "Hello world"          # 输出一个 JSON 数组
echo "Hello world" | ollama run embeddinggemma   # 管道喂文本
```

```bash
curl -X POST http://localhost:11434/api/embed \
  -H "Content-Type: application/json" \
  -d '{
    "model": "embeddinggemma",
    "input": "The quick brown fox jumps over the lazy dog."
  }'
```

```python
import ollama

single = ollama.embed(
  model='embeddinggemma',
  input='The quick brown fox jumps over the lazy dog.'
)
print(len(single['embeddings'][0]))  # vector length
```

```javascript
import ollama from 'ollama'

const single = await ollama.embed({
  model: 'embeddinggemma',
  input: 'The quick brown fox jumps over the lazy dog.',
})
console.log(single.embeddings[0].length) // vector length
```

**请求参数全表**（`POST /api/embed`，服务地址 `http://localhost:11434`）：

| 字段 | 类型 | 必填 | 默认值 | 取值 | 何时用 |
|---|---|---|---|---|---|
| `model` | string | 是 | — | 模型名，如 `embeddinggemma` | 每次都带；索引端和查询端必须同名 |
| `input` | string 或 string[] | 是 | — | 单条文本，或文本数组 | 数组即批量；自建脚本建索引时一次送一批块 |
| `truncate` | boolean | 否 | `true` | `true`：截掉超出上下文窗口的输入；`false`：超窗返回错误 | 排查「长笔记搜不到」时设 `false`，让它报错 |
| `dimensions` | integer | 否 | 文档未给出 | 要生成的维度数，示例 `128` | 想压小向量体积时用；两端必须一致，改了要重建索引 |
| `keep_alive` | string | 否 | 文档未给出 | 模型保活时长 | 全量建索引前不想让模型被反复卸载（机制推导，见下文） |
| `options` | object（ModelOptions） | 否 | — | 见下表 | 需要带 `num_ctx` 等运行参数时 |

**`options` 子字段**（官方描述是「控制文本生成的运行时选项」，并注明允许额外字段）：

| 字段 | 类型 | 含义（官方描述） |
|---|---|---|
| `num_ctx` | integer | 上下文长度（token 数） |
| `seed` | integer | 随机种子，用于可复现输出 |
| `temperature` | float | 控制生成的随机性，越高越随机 |
| `top_k` | integer | 只从概率最高的 K 个 token 里选 |
| `top_p` | float | nucleus 采样的累积概率阈值 |
| `min_p` | float | token 选择的最小概率阈值 |
| `stop` | string 或 string[] | 停止序列 |
| `num_predict` | integer | 最多生成多少 token |

嵌入模型实际认其中哪些、`num_ctx` 能开到多大，以 Ollama 模型库页面为准。经验上，把 `num_ctx` 开到超过模型训练窗口，不会凭空换来得力的长文本能力——长笔记还是靠拆短或换长窗口模型。

**返回字段全表**：

| 字段 | 类型 | 含义 | 官方示例值 |
|---|---|---|---|
| `model` | string | 产生这些向量的模型 | `embeddinggemma` |
| `embeddings` | number 的二维数组 | 向量数组，每条输入对应一个向量 | — |
| `total_duration` | integer | 生成总耗时（纳秒） | 14143917 |
| `load_duration` | integer | 模型加载耗时（纳秒） | 1019500 |
| `prompt_eval_count` | integer | 为生成向量处理掉的输入 token 数 | 8 |

**一条 NOTE、两条 Tips，各自值多少钱**：

1. **NOTE：`/api/embed` 返回 L2 归一化（单位长度）的向量。** 对单位向量，cosine 就是点积，相似度计算省掉一次除模长；按点积排、按 cosine 排、按 L2 距离排，是同一个顺序。这条只管 Ollama 出来的向量——Smart Connections 自带的 transformers adapter 不走 Ollama，它的向量是否归一化以源码为准。
2. **Tips：多数语义检索场景用 cosine similarity。** 上面那条 NOTE 的直接推论：用 Ollama 时直接算点积即可。
3. **Tips：索引和查询用同一个 embedding 模型。** 不同模型的向量不在同一个空间里。维度不同还对不上、会报错；维度恰好相同更危险——比如 mxbai 和 BGE-M3 都是 1024 维，矩阵乘法照算不误，分数却没有意义。

**算例**：向量 `v = [3, 4]`，模长 5，归一化后是 `[0.6, 0.8]`。拿它和单位向量 `u = [1, 0]` 比：点积 `0.6 × 1 + 0.8 × 0 = 0.6`，这就是 cosine；L2 距离的平方是 `(0.6 − 1)² + 0.8² = 0.8 = 2 − 2 × 0.6`。两个排序只差一个单调变换，顺序自然一致。

**量维度、看排序：一段能跑的探针**：

```python
# embed_probe.py —— 量维度、看排序；字段名取自 Ollama 官方 /api/embed 文档
import ollama

MODEL = "nomic-embed-text"            # 换成你实际 pull 的嵌入模型
notes = [
    "增量同步的坑：mtime 没变的文件不会重新导入",
    "心流发生在挑战与技能平衡的时候",
    "周会纪要：下季度排期",
]
query = "哪篇笔记记过增量同步的坑"

batch = ollama.embed(model=MODEL, input=notes)                  # input 传数组 = 批量
qvec = ollama.embed(model=MODEL, input=query)["embeddings"][0]  # 查询用同一个模型

vecs = batch["embeddings"]
print(len(vecs), len(vecs[0]))                                  # 向量条数、维度

def cosine(a, b):                    # 已是单位向量，点积即 cosine
    return sum(x * y for x, y in zip(a, b))

for text, v in sorted(zip(notes, vecs), key=lambda t: cosine(t[1], qvec), reverse=True):
    print(f"{cosine(v, qvec):.4f}  {text}")
```

**探测截断：把 `truncate` 关掉一次**：

```bash
curl http://localhost:11434/api/embed -d '{
  "model": "embeddinggemma",
  "input": "Generate embeddings for this text",
  "truncate": false
}'
```

官方示例这一项写的是 `"truncate": true`。排查时改成 `false`：超窗会返回错误，你才知道这篇被截了；确认完按 heading 拆短。想压向量体积可以试 `"dimensions": 128`（同样是官方示例的写法），但索引端和查询端必须一致，而且改完要重建索引。

**索引慢，先看 `load_duration`**。`total_duration` 是总耗时，`load_duration` 是其中花在加载模型上的部分，单位都是纳秒。官方示例的响应里二者分别是 14143917 和 1019500——加载只占约 7%，这是模型已经在内存里的热状态。全量索引的第一批请求是冷启动，模型要从磁盘搬进内存，这个比例会倒过来（机制推导）。所以建索引前先打一发小请求预热，再触发全量；自建脚本可以用 `keep_alive` 让模型在两批之间别被卸载。

本地嵌入模型的部署、量化、reranker 与语音本地化在 [本地模型/08-嵌入重排与语音本地化](../本地模型/08-嵌入重排与语音本地化.md)，这里不重复。

## ③ 召回调优

| 手段 | Smart Connections | Copilot |
|---|---|---|
| **top-k** | Connections 视图默认 **20**（可调）；「Max Sources」是 Copilot 的叫法 | **Max Sources**（默认值未公开，可到 128） |
| **Rerank / 高级 scoring** | **Pro 才有**（feedback-weighted、key+frontmatter 加权、rerank model；Pro 还带 Bases 集成把检索结果喂进数据库视图） | **Plus 才有**（hybrid + rerank） |
| **Hybrid（BM25 + 向量）** | 免费档纯 Cosine；官方提醒「语义查询不等于纯文本搜索，含精确词的笔记可能不出现」 | Plus 才有 hybrid（full-text + vector） |

（本表为 2026-08-27 的核实结果，档位与默认值以插件现行文档为准。）

**先调哪个、后调哪个**（经验顺序；收益是作者的判断，不是官方结论）：

| 顺序 | 旋钮 | 代价 | 什么时候动它 |
|---|---|---|---|
| 1 | chunk 粒度 | 重算全库 | 语义被切碎或被稀释——这里不对，后面的旋钮都白调 |
| 2 | embedding 模型 | 重算全库，可能要换硬件 | 默认英文向模型还没换；中文召回明显差 |
| 3 | top-k / Max Sources | 查询期参数，零重建 | 先量：recall@k 曲线在哪个 k 饱和，就定在哪 |
| 4 | rerank | 每次查询多一轮打分 | 前面都对了还不够准——两家插件都把它放在付费档，自建见下 |
| 5 | hybrid（BM25 + 向量） | 多维护一路关键词索引 | 精确词（插件名、报错码）查不到时才上 |
| 6 | query 改写 / HyDE | 每次查询多一次 LLM 调用 | 问题的措辞和笔记差得很远时才值 |

**Hybrid 的另一条路——走 MCP server**（主流 Obsidian 插件免费档都没有 hybrid）：
- [cyanheads/obsidian-mcp-server](https://github.com/cyanheads/obsidian-mcp-server)：用 Omnisearch 插件的 BM25（2026-08-27 核实）
- 自建方案：BM25 + fuzzy title + 向量，用 RRF（Reciprocal Rank Fusion）融合
- 官方插件 Local REST API 内置的 MCP 也给了字面匹配这一路：`search_simple` 走 Obsidian 内置搜索，`search_query` 走 JsonLogic；接法与默认上限见 [06](./06-Local-REST-API实战与Agent-Client.md)

> Query 改写 / HyDE 在 Obsidian 主流插件生态**基本空白**，自建 RAG 才用得上。

### 自建 rerank：插件生态的空白正是自建的切口

上面的表读出一个信号：**重排（rerank）在两家插件里都是付费档功能**——而它恰恰是检索质量提升最大的一步（机制：bi-encoder 粗召回 + cross-encoder 精排的两层流水线，完整原理见 [agent开发/04 的重排器一节](../agent开发/04-RAG工程大章.md)）。自建的最小闭环比想象中轻：

**第一步：起一个 reranker 服务**。两条路任选：① Ollama——部分 reranker 模型可直接跑（模型可用性以 Ollama 模型库现行为准）；② HuggingFace 官方的 **TEI**（text-embeddings-inference，官方仓库：https://github.com/huggingface/text-embeddings-inference ）——专为 embedding/rerank 服务化设计，一行起服务：

```bash
docker run --gpus all -p 8080:80 ghcr.io/huggingface/text-embeddings-inference:latest \
  --model-id BAAI/bge-reranker-v2-m3        # rerank 端点：POST /rerank
```

**第二步：融合+精排脚本**（关键词 + 向量双路召回，RRF 融合，reranker 精排取 top5）：

```python
# rerank_pipeline.py —— Obsidian 笔记库的自建检索流水线（形状示意，端点按上一步实际部署改）
import json, urllib.request

def bm25_search(query, k=20):        # 路 1：关键词（Omnisearch/ripgrep 都行，返回标题列表）
    ...                              # 实现随你的库，返回 [{"path": ..., "text": ...}]

def vector_search(query, k=20):      # 路 2：语义（Smart Connections 的 .ajson 或自建向量库）
    ...

def rrf_fuse(list_a, list_b, k=60):  # 倒数排名融合：score = Σ 1/(k+rank)，量纲无关
    scores = {}
    for lst in (list_a, list_b):
        for rank, item in enumerate(lst, 1):
            scores[item["path"]] = scores.get(item["path"], 0) + 1.0 / (k + rank)
    return sorted(scores, key=scores.get, reverse=True)

def rerank(query, candidates, top=5):            # 精排：cross-encoder 逐对打分
    req = urllib.request.Request("http://localhost:8080/rerank",
        data=json.dumps({"query": query,
                         "texts": [c["text"][:2000] for c in candidates]}).encode(),
        headers={"Content-Type": "application/json"})
    results = json.load(urllib.request.urlopen(req))["results"]   # 按相关度降序
    return [candidates[r["index"]] for r in results[:top]]

query = "哪篇笔记记过增量同步的坑"
fused = rrf_fuse(bm25_search(query), vector_search(query))
final = rerank(query, fused)         # → 喂给 LLM 的最终 top5，每条带来源路径
```

预期效果：精确词（插件名、报错码）由 BM25 路兜住、语义相近段由向量路兜住、RRF 保证两路共识的高位、reranker 把「真正相关」排到最前——这正是两家插件付费档在幕后做的事，30 行脚本自己拥有。RRF 的妙处在量纲无关：BM25 的分和 cosine 的分没法直接相加，名次却可以。

### 检索质量评测：调优没有数字就是玄学

上面的每个旋钮（top-k、融合的 k、rerank 模型）都要有「改了之后变好没有」的裁判。最小评测三件套（方法论与 [agent开发/04 评测节](../agent开发/04-RAG工程大章.md)、[agent开发/05](../agent开发/05-评测与上线.md) 同源，笔记库特化版）：

1. **构造 QA 对**：从库里挑 30~50 条笔记，每条人工写一个「答案在这篇里」的问题（问题措辞别抄笔记原句——你就是想测语义匹配）。存成 `[{q, expect_path}]`。
2. **算指标**：三个由粗到细——**recall@k**（应命中篇进没进前 k：`命中数/总数`）、**MRR**（平均倒数排名：`mean(1/正确答案的排名)`，惩罚「在但很靠后」）、nDCG（可选，位置折损加权，笔记库场景一般 recall@5 + MRR 够用）。
3. **跑进脚本形成回归**：每次换 embedding 模型、调 top-k、上/下 reranker，全库跑一遍出分数对比——分数降了就不许改，这是把「我感觉准了点」变成工程的一步。

第 2、3 步落到 Ollama 上就是下面这段（形状示意：正式用把 `texts` 换成切块结果，QA 对补到 30~50 条）：

```python
# eval_recall.py —— recall@5 + MRR@5：换模型、调 top-k 前后各跑一遍，分数降了就不许改
import ollama

MODEL = "nomic-embed-text"
qa = [
    {"q": "哪篇笔记记过增量同步的坑", "expect_path": "notes/sync.md"},
    {"q": "心流需要什么条件", "expect_path": "books/心流.md"},
]
paths = sorted({item["expect_path"] for item in qa} | {"books/深度工作.md"})  # 被检索的候选
texts = [open(p, encoding="utf-8").read() for p in paths]   # 这里偷懒读整篇

docs = ollama.embed(model=MODEL, input=texts)["embeddings"]                 # 批量：一组向量
qs = ollama.embed(model=MODEL, input=[item["q"] for item in qa])["embeddings"]

def top_k(qv, k):
    # /api/embed 已 L2 归一化，点积即 cosine，不用再除模长
    order = sorted(range(len(docs)), key=lambda i: sum(a * b for a, b in zip(docs[i], qv)), reverse=True)
    return [paths[i] for i in order[:k]]

K = 5
hit, rr = 0, 0.0
for item, qv in zip(qa, qs):
    ranked = top_k(qv, K)
    if item["expect_path"] in ranked:
        hit += 1
        rr += 1.0 / (ranked.index(item["expect_path"]) + 1)
print(f"recall@{K}={hit / len(qa):.3f}  MRR@{K}={rr / len(qa):.3f}")
```

### 子图召回：Obsidian 双链的独特红利

通用 RAG 检索单位是「孤立的 chunk」；Obsidian 的 `[[双向链接]]` 让你的库天然是一张图——**命中一篇后，沿链接扩 1~2 跳把关联篇一起带进上下文**，这是插件生态（至今按 chunk 独立检索）没有兑现的方向（本目录的 [01](./01-Obsidian是什么.md) 和 README 反复提的「子图召回底座」即此）。最小实现思路：检索得 top5 → 对每篇沿 `[[出链]]`/`[[入链]]` 扩一跳 → 去重后按「检索分 + 链接热度」重排 → 一起注入。适合「概念 A 的笔记引用了概念 B，问题其实需要两者」的场景；与 GraphRAG 类方案的关系：双链是**人工标注的现成图**（免去了实体抽取管线），代价是图质量取决于你的链接习惯——两个方向详见 [agent开发/04 的进阶模式辨析](../agent开发/04-RAG工程大章.md)。

## ④ 索引存储与重建（源码级）

> Smart Connections 的目录结构与文件格式来自 2026-08-27 对源码的核实，本轮未重新抓取，以插件现行文档与源码为准。

**Smart Connections `.smart-env/`**（源码：[ajson_multi_file.js](https://raw.githubusercontent.com/brianpetro/jsbrains/main/smart-collections/adapters/ajson_multi_file.js)）：
- 目录：vault 根下 `.smart-env/multi/<safe_filename>.ajson`（每 source 一个；文件名 `notes/foo bar.md` → `notes_foo_bar.ajson`）
- **`.ajson` 是 append-only JSON log**（不是单个 JSON 对象）：每行 `"collection_key:item_key": data,`（带尾逗号）；删除 = value 为 `null`；加载时 `'{' + ajson.slice(0,-1) + '}'` 再 `JSON.parse`
- **向量是浮点数组**：每个分量 `Math.round(val * 1e8) / 1e8` 四舍五入到 1e-8 精度，存成 JS 数组经 JSON.stringify 写文本文件。**没有 float32/uint8 量化**。官方原话：「`.ajson` 文件含 metadata 和 embeddings，格式对 ChatGPT（和极客）都好解析」
- ⚠️ 网上传的 `multiline`/`tmp` 子目录源码里不存在，只有 `multi/`

**`.ajson` 真实行格式**（示例）：

```json
"notes_foo_bar:note": { "path": "notes/foo bar.md", "/embeddings": { "/vector": [0.01234, -0.04567, 0.08910, ...] } },
"notes_foo_bar:#H1##Overview": { "text": "概述段落...", "/embeddings": { "/vector": [0.02301, -0.01198, ...] } },
"notes_foo_bar:#H1##Overview[2]": null,
```

key 里 `#H1##Overview` 编码了 heading 层级，`[2]` 是同名 heading 的第二处，`null` 表示已删除——**chunk 边界和层级关系直接编码进 key**，这是 Smart Connections 区别于滑窗切块的根源。

**存多大的账**（量级估算，机制推导，非官方数字）：`.ajson` 里每个分量是十进制文本。按四舍五入到 1e-8 后每个数连逗号约 10 个字符估：

| 维度 | 文本存法（`.ajson`） | float32 | uint8 |
|---|---|---|---|
| 384 | ≈ 3.8 KB | 1.5 KB | 0.38 KB |
| 768 | ≈ 7.7 KB | 3.1 KB | 0.77 KB |
| 1024 | ≈ 10 KB | 4.1 KB | 1 KB |

1 万个块、768 维，就是约 77 MB 文本，对 float32 的 31 MB、uint8 的 7.7 MB。这是可读性换来的代价——文本谁都能打开看，调试时不用先写个解析器。个人 vault 的量级（几千到几万个块）完全扛得住；真到百万块再考虑换向量库，别为了省几十 MB 提前优化。

**Copilot 索引**：`<vault>/.obsidian/copilot-index-<hash>.json`，底层 **Orama 数据库** + ChunkedStorage（早期 PouchDB 已废弃，2.7.0 后迁移到 Orama 解锁移动端）。

**两家索引对照**：

| 维度 | Smart Connections | Copilot |
|---|---|---|
| 存储位置 | vault 根下 `.smart-env/multi/`，每个 source 一个 `.ajson` | `<vault>/.obsidian/copilot-index-<hash>.json` |
| 存储格式 | append-only JSON log，文本浮点数组，无量化 | Orama 数据库 + ChunkedStorage |
| 切 embedding 模型 | v4.7（Smart Environment v3）起不同模型的存量向量共存，切换激活模型不用删数据；新模型首次启用仍要对全 vault 重算一遍 | 切模型后 Force Reindex Vault |
| 清理入口 | Smart Env settings → Clear sources data → Reload sources | Force Reindex Vault |
| 增量 | 按文件 mtime 变了重新 import | Auto-Index Strategy：`ON MODE SWITCH`（推荐）/ `ON STARTUP` / `NEVER` |

**切 embedding 模型的索引处理**（向量维度不匹配会让召回雪崩）：
- Smart Connections：v4.7（Smart Environment v3）起**不同模型的存量向量共存，切换激活模型不用删数据**；但新模型首次启用仍要对全 vault 重算一遍 embedding。旧版或异常时：Smart Env settings → Clear sources data → Reload sources
- Copilot：切模型后 Force Reindex Vault（README FAQ 加粗警告「Don't switch embedding models after indexing — it can break the results」）

**什么改动要重建、什么不用**（由上面的机制推导）：

| 改了什么 | 要不要重建 | 为什么 |
|---|---|---|
| 换 embedding 模型 | 必须 | 换了向量空间；Copilot 要 Force Reindex，Smart Connections 要等新模型把全库算一遍 |
| 改影响向量的调用参数（如 `dimensions`） | 必须 | 同一个模型换了参数，新向量与旧向量不可比 |
| 改切块规则（heading 层级、`min_chars`、拆分或合并笔记） | 受影响的块要重算 | 块边界变了，旧向量对应的文本已经不存在 |
| 只改 top-k / Max Sources / 温度 / 提示词 | 不用 | 这些是查询期参数，不碰向量 |
| 只换 chat 模型 | 不用 | chat 模型不参与向量化 |
| 改了笔记正文 | 只重算变更的文件 | Smart Connections 看 mtime；Copilot 看 Auto-Index Strategy |

**增量索引**：Smart Connections 按文件 mtime 变了重新 import；Copilot **Auto-Index Strategy** 三档：`ON MODE SWITCH`（推荐）/ `ON STARTUP` / `NEVER`。

## ⑤ 完整「问自己笔记」实配（Copilot Vault QA + Ollama，零云端）

> Ollama 的 CORS / num_ctx 基础配置和各插件接法见 [04-本地AI零云端](./04-本地AI零云端.md) §⑥，这里直接引用，不再重复。

**第 0 步（2026-11-24 新增）：先在终端确认嵌入端点通、量出维度**，别在插件里盲调：

```bash
curl -X POST http://localhost:11434/api/embed \
  -H "Content-Type: application/json" \
  -d '{"model": "nomic-embed-text", "input": "The quick brown fox jumps over the lazy dog."}'
```

返回里 `embeddings` 是「向量的数组」，第一个向量的长度就是维度，记下来排错用；`load_duration` 很大说明模型刚加载，再发一次就热了。

1. 终端：`ollama pull nomic-embed-text` + `ollama pull qwen2.5`
2. 设 CORS + num_ctx：`OLLAMA_ORIGINS="app://obsidian.md*" ollama serve`；`ollama run qwen2.5` → `/set parameter num_ctx 32768` → `/save qwen2.5`
3. Obsidian 装 Copilot → Enable
4. Settings → Add Custom Model → 填 `qwen2.5`，Provider 选 `ollama` → Add（chat model）
5. QA settings → Embedding Models → Add → 填 `nomic-embed-text`，Provider 选 `ollama`（embedding model）
6. **Auto-Index Strategy = ON MODE SWITCH**（推荐）
7. 切到 Vault QA (Basic) → 触发首次全 vault 索引（等进度条）
8. 提问 → 答案末尾附 **Sources** 引用回原笔记
9. 调参：召回不全调高 Max Sources；要聚焦调低；温度 0.1–0.3 降幻觉；prompt 加 `only use the provided context`
10. 失败查 ⑥ 排错表

两点提醒。其一，第 3–7 步的界面路径是 2026-08-27 核实的 Vault QA (Basic) 流程；Copilot v4 起语义检索由 Miyo 承担，设置项的位置以插件现行文档为准。其二，第 2 步调的是 chat 模型的窗口；嵌入模型的窗口由模型本身决定，`/api/embed` 的 `options` 里虽然有 `num_ctx` 字段，能开到多大以 Ollama 模型页为准。

**真实问答示例**（Copilot Vault QA + 本地 Ollama，回答带 Sources 回链，可溯源降幻觉）：

```markdown
> 我读过的书里，哪些提到了「心流 / flow」？每本给出书名 + 作者关于心流的核心观点（1-2 句）+ 我做的 highlight。

根据你的读书笔记，以下 3 本涉及「心流」：

1. 《心流：最优体验心理学》— 米哈里·契克森米哈赖
   核心观点：心流发生在「挑战与技能平衡」时……
   你的 highlight：「当人全神贯注于一项可控又有难度的活动时……」
   [来源：books/心流.md]
2. 《深度工作》— 卡尔·纽波特
   核心观点：深度工作是稀缺技能，需主动训练……
   [来源：books/深度工作.md]
```

末尾 Sources 引用点击跳回原笔记——这是 Copilot Vault QA 区别于纯 LLM 幻觉的关键护栏。

## ⑥ 排错表

| 症状 | 原因 | 解法 | 依据 |
|---|---|---|---|
| 长笔记后半段怎么都搜不到，也不报错 | `/api/embed` 的 `truncate` 默认 `true`，超窗输入被截断；插件层对超长 block 也是截断 | 按 heading 拆短；换长窗口模型；排查时对单篇发 `"truncate": false`，超窗会直接报错 | Ollama API 参考（2026-11-24） |
| Ollama 长笔记失败（报错） | 模型上下文窗口不够（mxbai 仅 512 token，2026-08-27 核实）；`truncate` 为 `false` 时超窗返回错误 | 切短或换长窗口模型；别把 512 当成 `/api/embed` 的接口上限 | [issue #2120](https://github.com/logancyang/obsidian-copilot/issues/2120)；Ollama API 参考 |
| 切了 embedding 模型后结果全乱 | 索引和查询的向量不在同一个空间；官方 Tips：两端用同一个模型 | Copilot：Force Reindex Vault；Smart Connections：等新模型把全库算完再提问 | Ollama 文档 Tips；Copilot README FAQ |
| 维度不匹配（报错，或分数失真） | 切模型没重建；或一端带了 `dimensions` | 两端同模型、同参数；改了就重建索引 | Ollama API 参考；Copilot README FAQ |
| 维度探测错乱 | Copilot 用 sample 探测、不读 `/v1/models`，默认按 192 维 | 用命名内置 provider，确保输出维度稳定 | [issue #1826](https://github.com/logancyang/obsidian-copilot/issues/1826)（以插件现行文档为准） |
| batch size > 1 报错 | 部分 OpenAI 兼容端点不支持 batch | Embedding Batch Size = 1；Ollama 原生 `/api/embed` 的 `input` 支持数组批量，不走兼容层就没这个问题 | [issue #1784](https://github.com/logancyang/obsidian-copilot/issues/1784)；Ollama 文档 |
| 全量索引特别慢 | 每批请求都在付 `load_duration`，模型被卸载又加载（机制推导） | 索引前先发一发预热；自建脚本用 `keep_alive` 保活 | Ollama API 参考（字段含义） |
| 召回不准 | top-k 低 / chunk 截断 | 调高 Max Sources；长笔记拆短 | Copilot FAQ |
| 幻觉（编造没读过的笔记） | 上下文不够 / 温度高 | prompt 加 `only use context`；温度 0.1–0.3 | 通用 |
| `RangeError: invalid string length` | V8 ~512MB 上限 | 调高 Number of Partitions | [issue #834](https://github.com/logancyang/obsidian-copilot/issues/834) |

**三条最容易漏的，展开说**：

1. **长笔记后半段搜不到，也不报错**
   - 症状：问笔记后半段的内容，Vault QA 死活答不上，日志里一片干净。
   - 原因：`/api/embed` 的 `truncate` 默认 `true`，超出模型上下文窗口的输入被截断；插件层对超长 block 也是截断处理。两层都不报错。
   - 解法：按 heading 把长笔记拆短；中文长笔记选 8K 窗口的 BGE-M3，别选 512 token 窗口的 mxbai；排查时把 `truncate` 设成 `false`，让超窗直接报错。
2. **维度一样、模型不一样，分数算得出但没意义**
   - 症状：换了 embedding 模型没重建索引，查询照常返回结果，只是全不相关。
   - 原因：mxbai 和 BGE-M3 都是 1024 维，矩阵乘法不会报错；但两个模型的向量空间互不相干。官方 Tips 只有一句：索引和查询用同一个模型。
   - 解法：Copilot 切模型后 Force Reindex Vault；Smart Connections 切到没算过的模型时，等它把全库算完再提问。
3. **同一个索引里混了两种来源的向量**
   - 症状：排序被几条长笔记霸榜，或者分数挤在 1 附近分不开。
   - 原因：Ollama 返回的已是单位向量；从别处读来的向量是否归一化未知，模长越大点积越大。
   - 解法：一个索引只用一个模型、一套调用参数产出的向量。拿不准就先对每一行归一化再比——对单位向量来说，这一步是无害的恒等操作。

## 存疑（官网未公开或本轮资料无法支持，2026-11-24）

- Copilot 默认 chunk size / overlap（UI 已移除配置项，数值不暴露）
- Copilot Max Sources 默认值、Number of Partitions 推荐值
- 大 vault（1000+ notes）索引耗时的权威基准（两插件都没给；社区反馈的量级是 8400 篇的库里 1000 篇约 15 分钟，2026-08 快照，非官方数字）
- Ollama `keep_alive`、`dimensions` 的默认值（API 参考只给了类型与示例）
- Ollama 各嵌入模型的上下文窗口（API 文档未逐模型列出；mxbai 的 512 token 是 2026-08-27 的核实结果）
- Copilot v4 之后 Vault QA 的 embedding 设置路径（Miyo 接管语义检索后，§⑤ 第 5 步的入口是否不变）
- Smart Connections 的源码级参数（`min_chars`、截断比例、`.ajson` 目录结构）与 Copilot 的档位划分——本轮未重新抓取，全部沿用 2026-08-27 的结果

## 参考来源

- Ollama 官方文档：[Embeddings](https://docs.ollama.com/capabilities/embeddings) · [Generate embeddings（`POST /api/embed`）](https://docs.ollama.com/api/embed) · [文档索引](https://docs.ollama.com/llms.txt)，抓取 2026-11-23，复核 2026-11-24
- Smart Connections 源码（官方仓库）：[chunking](https://raw.githubusercontent.com/brianpetro/jsbrains/main/smart-blocks/parsers/markdown.js) · [embedding](https://raw.githubusercontent.com/brianpetro/jsbrains/main/smart-embed-model/adapters/transformers.js) · [.ajson 格式](https://raw.githubusercontent.com/brianpetro/jsbrains/main/smart-collections/adapters/ajson_multi_file.js)，核实 2026-08-27
- [Smart Connections settings](https://smartconnections.app/smart-connections/settings/) · [Smart Principles](https://smartconnections.app/smart-principles/)，核实 2026-08-27
- Copilot 官方文档：[Vault QA](https://www.obsidiancopilot.com/docs/vault-qa) · [Settings](https://www.obsidiancopilot.com/docs/settings) · [FAQ](https://www.obsidiancopilot.com/docs/faq) · [RELEASES.md（Orama 迁移）](https://github.com/logancyang/obsidian-copilot/blob/master/RELEASES.md)，核实 2026-08-27
- Copilot 官方仓库 issues：[#2120](https://github.com/logancyang/obsidian-copilot/issues/2120) / [#834](https://github.com/logancyang/obsidian-copilot/issues/834) / [#1826](https://github.com/logancyang/obsidian-copilot/issues/1826) / [#1784](https://github.com/logancyang/obsidian-copilot/issues/1784)，核实 2026-08-27
- 模型卡与厂商官方页：[BAAI/bge-m3](https://huggingface.co/BAAI/bge-m3) · [jina-embeddings-v2-base-zh](https://huggingface.co/jinaai/jina-embeddings-v2-base-zh) · [nomic-embed-text 论文 arXiv 2402.01613](https://arxiv.org/html/2402.01613v2) · [mxbai-embed-large-v1 发布文](https://www.mixedbread.com/blog/mxbai-embed-large-v1) · [Cohere embed v3 发布文](https://cohere.com/blog/introducing-embed-v3)，核实 2026-08-27
- [HuggingFace text-embeddings-inference 官方仓库](https://github.com/huggingface/text-embeddings-inference) · [cyanheads/obsidian-mcp-server](https://github.com/cyanheads/obsidian-mcp-server)，核实 2026-08-27

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
