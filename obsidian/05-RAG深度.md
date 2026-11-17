# RAG 深度：把 vault 变成可问答知识库

> 配合 Smart Connections 源码 + Copilot 官方文档核实，核实日期 2026-08-27。部分内部参数官网未公开，已标存疑。

Obsidian 生态有两条 RAG 路：**Smart Connections**（block-level、本地 embedding、隐私优先）和 **Copilot Vault QA**（对话式、可选 hybrid 检索）。这篇把 chunking、embedding 选型、召回调优、索引存储讲到源码级，最后给一个完整「问自己笔记」的实配流程。

> **先记住三件事，再往下读**：
> 1. **Smart Connections 按 Markdown 结构切块**（heading / 段落），不是常见的 token 滑窗——这是它和网上大多数 RAG 教程不一样的地方。
> 2. **中文 vault 的 embedding 首选 BGE-M3**（8K 长上下文）；默认的 bge-micro-v2 是英文向的，中文召回差是普遍共识。
> 3. **Copilot 切换 embedding 模型必须 Force Reindex**，否则维度不匹配，召回直接崩。
> 方案级对比（Smart Connections vs Copilot Vault QA vs 自建）在 [03](./03-MCP与RAG知识库.md) §④，这篇钻到源码和参数。

## ① Chunking 策略（Smart Connections 源码级）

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

**Copilot Vault QA 的 chunk**：官方未公开 chunk size/overlap，新版 UI 已**移除配置项**（[issue #2120](https://github.com/logancyang/obsidian-copilot/issues/2120)），Free 档实际是整篇塞 context 而非经典切块。v4 重写后语义检索改由自家本地索引引擎 **Miyo**（miyo.md）承担，检索质量提升但内部参数依旧不公开——调优空间集中在 embedding 选型和 Max Sources 上。

> ⚠️ **纠偏**：网上流传的「1500–3000 tokens per chunk」来自历史上有过一个同名的独立原型（OpenSearch + e5-small-v2），与官方插件**无代码关系，只是同名**。引用时务必区分。

![两种切块对比：左侧按标题结构切块、每段语义完整，右侧固定滑窗按 token 数滑动、省事但可能切断语义](../assets/chunk-split-vs-window.png)

*图：结构切块保语义、滑窗省事但可能切断语义——两者就是这段的关键取舍。*

## ② embedding 选型大表

| 模型 | 维度 | 大小 | 中文 | 声称 MTEB | 本地/云 | 价格($/1M) | 来源 |
|---|---|---|---|---|---|---|---|
| **TaylorAI/bge-micro-v2**（SC 默认） | 384 | 小 | 一般 | 未公开 | 本地 | 免费 | [SC transformers.js](https://raw.githubusercontent.com/brianpetro/jsbrains/main/smart-embed-model/adapters/transformers.js) |
| **nomic-embed-text v1.5** | 768（可变 64–768） | 274MB | 中 | ~62.3 | 本地(Ollama) | 免费 | [arxiv 2402.01613](https://arxiv.org/html/2402.01613v2) |
| **mxbai-embed-large v1** | 1024 | 670MB | 中 | ~64.7（官方称 SOTA） | 本地(Ollama) | 免费 | [mixedbread](https://www.mixedbread.com/blog/mxbai-embed-large-v1) |
| **BGE-M3** | 1024 | ~567M | **强**（100+ 语言） | ~66+ 多语言 | 本地/云 | 免费(开源) | [HF BAAI/bge-m3](https://huggingface.co/BAAI/bge-m3)（3199 likes） |
| **OpenAI text-embedding-3-small** | 1536 | 闭源 | 中 | ~62.3 | 云 | $0.02 | Copilot 默认推荐 |
| **OpenAI text-embedding-3-large** | 3072 | 闭源 | 中-强 | ~64.6 | 云 | $0.13 | — |
| **Cohere embed-v3 multilingual** | 1024/384 | 闭源 | 中-强 | 未公开 | 云 | $0.10 | [Cohere](https://cohere.com/blog/introducing-embed-v3) |
| **Jina v2 base-zh**（SC 内置可选，源码里是 `Xenova/jina-embeddings-v2-base-zh`，8192 token 上下文） | 768 | ~0.27GB | 中-强 | 未公开 | 本地 | 免费 | [HF](https://huggingface.co/jinaai/jina-embeddings-v2-base-zh) |

**选型要点**：
- **中文 vault** → `BGE-M3`（多语言强、8K 长上下文）或 `Jina v2 base-zh`；默认的 bge-micro-v2 / all-MiniLM-L6-v2 都是英文为主，中文效果差是普遍共识（[Discussion #1004](https://github.com/brianpetro/obsidian-smart-connections/discussions/1004) 中国大陆用户反馈）
- **本地零成本** → Ollama `nomic-embed-text` 或 `mxbai-embed-large`（Copilot 官方推荐 mxbai 优于 nomic，但 mxbai 上下文仅 512 token，长笔记要切）
- **召回质量最优** → OpenAI `text-embedding-3-large`（社区共识 OpenAI 仍显著优于本地，但要花钱 + 笔记外发）
- **SC 内置目录两个隐藏选项**（[transformers.js 源码](https://raw.githubusercontent.com/brianpetro/jsbrains/main/smart-embed-model/adapters/transformers.js)）：`andersonbcdefg/bge-small-4096`（384 维、4096 token——本地模型里少见的 4K 上下文，长段落不用切）、`onnx-community/embeddinggemma-300m-ONNX`（768 维、2048 token）

## ③ 召回调优

| 手段 | Smart Connections | Copilot |
|---|---|---|
| **top-k** | Connections 视图默认 **20**（可调）；叫「Max Sources」概念在 Copilot | **Max Sources**（默认值未公开，可到 128） |
| **Rerank / 高级 scoring** | **Pro 才有**（feedback-weighted、key+frontmatter 加权、rerank model；Pro 还带 Bases 集成把检索结果喂进数据库视图） | **Plus 才有**（hybrid + rerank） |
| **Hybrid（BM25 + 向量）** | 免费档纯 Cosine；官方提醒「语义查询不等于纯文本搜索，含精确词的笔记可能不出现」 | Plus 才有 hybrid（full-text + vector） |

**Hybrid 的另一条路——走 MCP server**（主流 Obsidian 插件免费档都没有 hybrid）：
- [cyanheads/obsidian-mcp-server](https://github.com/cyanheads/obsidian-mcp-server)：用 Omnisearch 插件的 BM25
- 自建方案：BM25 + fuzzy title + 向量，用 RRF（Reciprocal Rank Fusion）融合
- Vault Search（mcpmarket）：BM25 + fuzzy + 本地 ONNX 向量，无需 API key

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

预期效果：精确词（插件名、报错码）由 BM25 路兜住、语义相近段由向量路兜住、RRF 保证两路共识的高位、reranker 把「真正相关」排到最前——这正是两家插件付费档在幕后做的事，30 行脚本自己拥有。

### 检索质量评测：调优没有数字就是玄学

上面的每个旋钮（top-k、融合的 k、rerank 模型）都要有「改了之后变好没有」的裁判。最小评测三件套（方法论与 [agent开发/04 评测节](../agent开发/04-RAG工程大章.md)、[agent开发/05](../agent开发/05-评测与上线.md) 同源，笔记库特化版）：

1. **构造 QA 对**：从库里挑 30~50 条笔记，每条人工写一个「答案在这篇里」的问题（问题措辞别抄笔记原句——你就是想测语义匹配）。存成 `[{q, expect_path}]`。
2. **算指标**：三个由粗到细——**recall@k**（应命中篇进没进前 k：`命中数/总数`）、**MRR**（平均倒数排名：`mean(1/正确答案的排名)`，惩罚「在但很靠后」）、nDCG（可选，位置折损加权，笔记库场景一般 recall@5 + MRR 够用）。
3. **跑进脚本形成回归**：每次换 embedding 模型、调 top-k、上/下 reranker，全库跑一遍出分数对比——分数降了就不许改，这是把「我感觉准了点」变成工程的一步。

### 子图召回：Obsidian 双链的独特红利

通用 RAG 检索单位是「孤立的 chunk」；Obsidian 的 `[[双向链接]]` 让你的库天然是一张图——**命中一篇后，沿链接扩 1~2 跳把关联篇一起带进上下文**，这是插件生态（至今按 chunk 独立检索）没有兑现的方向（本目录 01/README 反复提的「子图召回底座」即此）。最小实现思路：检索得 top5 → 对每篇沿 `[[出链]]`/`[[入链]]` 扩一跳 → 去重后按「检索分 + 链接热度」重排 → 一起注入。适合「概念 A 的笔记引用了概念 B，问题其实需要两者」的场景；与 GraphRAG 类方案的关系：双链是**人工标注的现成图**（免去了实体抽取管线），代价是图质量取决于你的链接习惯——两个方向详见 [agent开发/04 的进阶模式辨析](../agent开发/04-RAG工程大章.md)。

## ④ 索引存储与重建（源码级）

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

**Copilot 索引**：`<vault>/.obsidian/copilot-index-<hash>.json`，底层 **Orama 数据库** + ChunkedStorage（早期 PouchDB 已废弃，2.7.0 后迁移到 Orama 解锁移动端）。

**切 embedding 模型的索引处理**（向量维度不匹配会让召回雪崩）：
- Smart Connections：v4.7（Smart Environment v3）起**不同模型的存量向量共存，切换激活模型不用删数据**；但新模型首次启用仍要对全 vault 重算一遍 embedding。旧版或异常时：Smart Env settings → Clear sources data → Reload sources
- Copilot：切模型后 Force Reindex Vault（README FAQ 加粗警告「Don't switch embedding models after indexing — it can break the results」）

**增量索引**：SC 按文件 mtime 变了重新 import；Copilot **Auto-Index Strategy** 三档：`ON MODE SWITCH`（推荐）/ `ON STARTUP` / `NEVER`。

## ⑤ 完整「问自己笔记」实配（Copilot Vault QA + Ollama，零云端）

> Ollama 的 CORS / num_ctx 基础配置和各插件接法见 [04-本地AI零云端](./04-本地AI零云端.md) §⑥，这里直接引用，不再重复。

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

| 症状 | 根因 | 解决 | 来源 |
|---|---|---|---|
| 召回不准 | top-k 低 / chunk 截断 | 调高 Max Sources；长笔记拆短 | FAQ |
| 幻觉（编造没读过的笔记） | 上下文不够 / 温度高 | prompt 加 `only use context`；温度 0.1–0.3 | 通用 |
| `RangeError: invalid string length` | V8 ~512MB 上限 | 调高 Number of Partitions | [issue #834](https://github.com/logancyang/obsidian-copilot/issues/834) |
| Ollama 长笔记失败 | `/api/embed` 512 token 限制 | 切短或换端点 | [issue #2120](https://github.com/logancyang/obsidian-copilot/issues/2120) |
| batch size > 1 报错 | 部分 OpenAI 兼容端点不支持 batch | Embedding Batch Size = 1 | [issue #1784](https://github.com/logancyang/obsidian-copilot/issues/1784) |
| 维度不匹配 | 切模型没重建 | Force Reindex Vault | README FAQ |
| 维度探测错乱 | Copilot 用 sample 探测、不读 `/v1/models`，默认按 192 维 | 用命名内置 provider，确保输出维度稳定 | [issue #1826](https://github.com/logancyang/obsidian-copilot/issues/1826) |

## 存疑（官网未公开，核实日期 2026-07）

- Copilot 默认 chunk size / overlap（UI 已移除配置项，数值不暴露）
- Copilot Max Sources 默认值、Number of Partitions 推荐值
- 大 vault（1000+ notes）索引耗时权威基准（两插件都没给；社区 Smart Connections 数据：8400-note vault 上 1000 notes 约 15 分钟）

## 参考来源

- Smart Connections 源码：[chunking](https://raw.githubusercontent.com/brianpetro/jsbrains/main/smart-blocks/parsers/markdown.js) · [embedding](https://raw.githubusercontent.com/brianpetro/jsbrains/main/smart-embed-model/adapters/transformers.js) · [.ajson 格式](https://raw.githubusercontent.com/brianpetro/jsbrains/main/smart-collections/adapters/ajson_multi_file.js)
- [Smart Connections settings](https://smartconnections.app/smart-connections/settings/) · [Smart Principles](https://smartconnections.app/smart-principles/)
- [Copilot Vault QA](https://www.obsidiancopilot.com/docs/vault-qa) · [Settings](https://www.obsidiancopilot.com/docs/settings) · [FAQ](https://www.obsidiancopilot.com/docs/faq) · [RELEASES.md（Orama 迁移）](https://github.com/logancyang/obsidian-copilot/blob/master/RELEASES.md)
- Copilot issues：[#2120](https://github.com/logancyang/obsidian-copilot/issues/2120) / [#834](https://github.com/logancyang/obsidian-copilot/issues/834) / [#1826](https://github.com/logancyang/obsidian-copilot/issues/1826) / [#1784](https://github.com/logancyang/obsidian-copilot/issues/1784)
- [cyanheads/obsidian-mcp-server](https://github.com/cyanheads/obsidian-mcp-server)

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
