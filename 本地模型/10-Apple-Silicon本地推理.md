# Apple Silicon 本地推理：统一内存、llama.cpp Metal 与 MLX 全路线

> 对照 mlx-lm 官方仓库 [README](https://github.com/ml-explore/mlx-lm) 及源码 [generate.py](https://github.com/ml-explore/mlx-lm/blob/main/mlx_lm/generate.py)、[server.py](https://github.com/ml-explore/mlx-lm/blob/main/mlx_lm/server.py)、[convert.py](https://github.com/ml-explore/mlx-lm/blob/main/mlx_lm/convert.py)、[lora.py](https://github.com/ml-explore/mlx-lm/blob/main/mlx_lm/lora.py)、Hermes 官方文档《Run Local LLMs on Mac》、Ollama 官方文档 [macOS](https://docs.ollama.com/macos) 核实，核实日期 **2026-11-24**；版本以官方为准。

## 这一章管什么

Mac 是少数「买一台机器，本地大模型就能认真用」的消费级设备，原因只有一个：统一内存。这一章先把统一内存的边界讲清，再给两条路线：llama.cpp（Metal）和 MLX（`mlx-lm`），最后给按内存选模型的决策表。

和相邻章节的分工：GGUF 与 `llama-server` 的逐参数手册在 `./09-llama.cpp与GGUF.md`，显存与内存的通用算法在 `./11-显存计算与硬件选型.md`，微调在 `./12-微调入门.md`。

读法说明：字段、默认值、行为出自上面的官方资料。标了「机制」「经验」的段落是推导，不是官方承诺。

## 1. 统一内存意味着什么

### 1.1 显存即内存

机制上，传统 PC 的 CPU 用内存、GPU 用显存，各存一份数据，靠 PCIe 来回搬。Apple Silicon 把 CPU 和 GPU 接在同一块内存上，GPU 直接访问同一批地址。三个后果：

| 传统独立显卡 | Apple Silicon |
|---|---|
| 模型必须塞进显存，8 GB 就是 8 GB | 上限是整机内存，模型文件多大、常驻就多大 |
| 放不下就分层卸载，传输成为瓶颈 | 没有拷贝，CPU 和 GPU 可以分摊同一批权重而不搬数据 |
| 显存是专属资源 | 内存和系统、浏览器、IDE 共用 |

所以 Mac 上选模型只看一件事：模型体积 + KV cache + 系统占用，要小于整机内存，并且落在 GPU 能钉住的范围内。

这张表要连起来读，三行说的是同一件事的三个面：地址合了，容量的约束就整个挪到整机内存上，而这块内存不再是模型独占的。

先说快在哪里。机制上，生成阶段每出一个 token，都要把全部权重从内存读一遍，所以出字速度的上限由内存带宽决定，不是由算力决定。权重不用在 CPU 和 GPU 之间来回搬，省掉的正是传统架构上最贵的一段。由此有两条推论：量化在 Mac 上不只是省内存，体积减半就是每步要读的字节数减半，直接换成速度；模型大到读不快的时候，算力再强也用不上。

再说约束为什么是「整机」。显存即内存，意思是模型能用的上限从显存变成了整机内存，代价是这块内存要和系统、浏览器、IDE 分。官方给的经验规则只有一句：内存占用 ≈ 模型体积 + KV cache。这两项都随你的选择变化，系统占用却是固定的底噪，所以「刚好装下」从来不是刚好。

最后说分层卸载。传统机器上它决定多少层要走 PCIe，是速度和容量的折中；Mac 上没有这段传输，`-ngl 99` 只剩一个用处：让所有层都由 GPU 算，别留几层给 CPU 拖后腿。

### 1.2 驻留上限：wired limit

macOS 不允许 GPU 无限制占住内存。GPU 能钉死（wired，不可换出）的内存有一个推荐上限，MLX 把它暴露在 `mx.device_info()` 的 `max_recommended_working_set_size` 里。查自己机器的值：

```bash
python -c "import mlx.core as mx; d = mx.device_info(); print(d['architecture']); print(d['max_recommended_working_set_size'] / 2**30, 'GiB')"
```

`mlx-lm` 的三条规则（出自 `generate.py`）：

| 规则 | 内容 |
|---|---|
| 何时告警 | 模型字节数超过推荐上限的 0.9 倍，打印 `[WARNING] Generating with a model that requires ... MB which is close to the maximum recommended size of ... MB. This can be slow.` |
| 生成时怎么做 | 调用 `maybe_set_recommended_wired_limit()` 临时抬高上限；生成结束先 `mx.synchronize`，再用 `mx.set_wired_limit` 恢复原值 |
| 前提 | 需要 macOS 15 或更高版本 |

看到警告的解法：

```bash
sudo sysctl iogpu.wired_limit_mb=N
```

`N` 是兆字节数，要比模型体积大、比整机内存小。官方另有一条提醒：异步求值进行中不要改这个上限。

三条规则背后是一套两级的安排。第一级是自动的：生成期间 `mlx-lm` 调 `maybe_set_recommended_wired_limit()`，把驻留上限临时抬高，生成结束再还原。第二级才是手动的 `sysctl`：推荐值也不够时，你自己把上限往上提。

为什么还原前要先同步？机制上，MLX 是惰性求值，Python 这边走到「生成结束」时，GPU 上排队的计算可能还没跑完。此刻把上限压回去，等于在计算还在用那块内存的时候撤掉它的驻留保证。所以 `generate.py` 里的顺序是固定的：先 `mx.synchronize`，等流上的计算全部落地，再 `mx.set_wired_limit` 恢复旧值。官方那句「异步求值进行中不要改这个上限」说的就是这件事，自己写生成循环时照这个顺序来。

为什么 `N` 要卡在模型体积和整机内存之间？被钉住的内存不能换出。`N` 比模型体积还小，模型装不进可驻留的范围，等于白调；`N` 逼近整机内存，系统和别的程序就没有可换出的余量，整机照样卡。中间留出的那一段，就是给 KV cache 和系统底噪的。

还有一点容易漏：那条警告只数权重。`generate.py` 用 `model_bytes` 把模型里所有数组的字节数加起来，和推荐上限的 0.9 倍比较，KV cache 和中间结果不在内。所以上下文一长，没看到警告也可能已经过线。判断的依据是第 7 节的自测命令，不是有没有警告。

### 1.3 什么时候开始换页

两道门槛，碰到哪一道都慢：

| 门槛 | 触发条件 | 表现 |
|---|---|---|
| GPU 驻留上限 | 模型加 KV cache 超过 wired limit | 超出部分钉不住，速度断崖式下跌，但不报错 |
| 整机内存 | 模型 + KV cache + 其它程序超过物理内存 | 系统开始压缩内存、往内置硬盘换页；整机卡顿，生成速度掉到零点几 token 每秒 |

经验做法：给系统留 4~6 GB，KV cache 按上下文长度单独算，别把模型买到「刚好装下」。

还有一个容易误判的现象。MLX 是惰性求值，操作先建计算图，`mx.eval` 时才真正执行；中间结果放在 MLX 自己的缓冲池里，不马上还给系统。所以切换模型后，活动监视器里的内存不会立刻降，这是正常的。`mlx_lm.server` 的处理是先丢掉旧模型的引用，再执行 `gc.collect()` 和 `mx.clear_cache()`，把缓冲池清掉，免得加载新模型时旧模型还占着位置。

两道门槛为什么表现不同？机制上，第一道说的是 GPU 能钉住多少：物理内存还够，只是超出推荐上限的那部分拿不到驻留保证，GPU 访问这些页要多绕一层，所以是速度断崖。第二道才是物理内存真的用完：系统先压缩内存，再往内置硬盘换页；权重每出一个 token 都要读一遍，读到的却可能在硬盘上，于是整机一起卡。调优的顺序也由此而来：先保证不换页，再谈驻留上限。前者伤的是整台机器，后者伤的只是这一个模型的速度。

### 1.4 一张算例

16 GB 的机器，9B 模型 Q4 量化约 5.3 GB（官方指南给的量级）：

| 上下文 | KV cache 类型 | KV 占用 | 合计 | 结论 |
|---|---|---|---|---|
| 128K | f16（默认） | 约 16 GB | 约 21 GB | 放不下 |
| 128K | `q8_0` | 约 8 GB | 约 13 GB | 勉强，系统没有余量 |
| 128K | `q4_0` | 约 4 GB | 约 9 GB | 可行 |
| 32K | f16 | 约 4 GB | 约 9 GB | 可行（按线性关系推算） |

同一模型在 8 GB 机器上：5.3 GB 的模型加约 4 GB 的 128K KV cache，合计约 9.3 GB，放不下。只能缩上下文，或者换更小的模型。MLX 版的参考量级：`mxfp4` 量化约 5 GB，128K 上下文时整机占用约 12 GB。

这张表的用法是先看最后一列，再回头改前面的列。算例里不能动的是模型体积，能动的是上下文长度和 KV cache 的精度。从第一行往下，每一步都是拿一样东西换内存：`q8_0` 换掉一半 KV 占用，`q4_0` 再换掉一半，位宽越低精度损失越大；缩上下文换得最干脆，但长文档直接放不下。`q8_0` 那一行标「勉强」，是因为合计约 13 GB 之后系统只剩 3 GB 左右，低于 1.3 节留的 4~6 GB 余量，账面装得下，跑起来照样换页。

两条路线在内存上的差别也在这组数里：同一个 9B 模型跑 128K 上下文，官方给的内存需求是 GGUF 加量化 KV cache 约 10 GB，MLX 版约 12 GB。

KV cache 的精确算法在 `./11-显存计算与硬件选型.md`。那一篇是按显卡机器讲的，公式在 Mac 上同样成立，只是上限从显存换成了整机内存。

## 2. 路线一：llama.cpp + Metal

### 2.1 安装与起服务

```bash
brew install llama.cpp
```

装完全局就有 `llama-server`。macOS 上它默认用 Metal 做 GPU 加速。只针对 Apple Silicon（M1 及以后）；Intel Mac 能跑 llama.cpp，但没有 GPU 加速，会慢很多。

下载模型（以 Qwen3.5-9B 的 `Q4_K_M` 为例，`<user>` 换成模型的发布方）：

```bash
brew install huggingface-cli
huggingface-cli download <user>/Qwen3.5-9B-GGUF Qwen3.5-9B-Q4_K_M.gguf --local-dir ~/models
```

受限模型要先 `huggingface-cli login`，否则报 401 或 404。更省事的办法是让服务自己拉：`llama-server -hf ggml-org/gemma-3-4b-it-GGUF`。

起服务：

```bash
llama-server -m ~/models/Qwen3.5-9B-Q4_K_M.gguf \
  -ngl 99 \
  -c 131072 \
  -np 1 \
  -fa on \
  --cache-type-k q4_0 \
  --cache-type-v q4_0 \
  --host 0.0.0.0
```

这条命令要解决的是「一个人、一台机器、尽量长的上下文」。七个参数分三组：`-ngl` 管谁来算；`-c`、`-fa` 和两个 `--cache-type` 管内存怎么花；`-np` 和 `--host` 管服务给谁用。配的时候记住一条：这条命令里真正决定跑不跑得起来的，是上下文长度乘上 KV cache 的精度。

| 参数 | 作用 |
|---|---|
| `-ngl 99` | 全部层卸载到 GPU（Metal）。给个大数，确保没有层留在 CPU |
| `-c 131072` | 128K 上下文。内存不够就调小 |
| `-np 1` | 并行 slot 数。单人用保持 1，多 slot 会切分内存预算 |
| `-fa on` | Flash Attention，省内存，长上下文提速 |
| `--cache-type-k q4_0` | K cache 量化到 4 比特，最省内存的一项 |
| `--cache-type-v q4_0` | V cache 量化到 4 比特。和上一项一起用，KV cache 比 f16 省约 75% |
| `--host 0.0.0.0` | 监听所有网卡。不需要局域网访问就用 `127.0.0.1` |

就绪的标志是日志里出现：

```text
main: server is listening on http://0.0.0.0:8080
srv  update_slots: all slots are idle
```

这一步最容易漏的是端口。`llama-server` 默认监听 `127.0.0.1:9931`，上面这条命令没写 `--port`，服务会起在 9931。官方指南后面的测试命令是按 8080 写的，那是把服务配在 8080 时的写法。要么启动时加 `--port 8080`，要么按 9931 访问。

### 2.2 验证

```bash
curl -s http://localhost:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Qwen3.5-9B-Q4_K_M.gguf",
    "messages": [{"role": "user", "content": "Hello!"}],
    "max_tokens": 50
  }' | jq .choices[0].message.content

curl -s http://localhost:8080/v1/models | jq '.data[].id'
```

两个后端都暴露 OpenAI 兼容的 `/v1/chat/completions`，把客户端的 base URL 指过来就行。

### 2.3 内存不够时的调整顺序

1. KV cache 换成 `q4_0`。官方把它列为受限机器上最重要的一项优化。
2. 降上下文。
3. 换更小的量化档，比如 `Q3_K_M` 代替 `Q4_K_M`。
4. 换更小的模型。

128K 上下文、9B 模型的 KV cache 量级：

| KV cache 类型 | 占用 |
|---|---|
| f16（默认） | 约 16 GB |
| `q8_0` | 约 8 GB |
| `q4_0` | 约 4 GB |

官方给的容量结论：8 GB 机器用 `q4_0` KV cache，并选一个装得下的小模型；16 GB 机器可以从容跑 128K 上下文；32 GB 以上可以上更大的模型，或者开多个并行 slot。27B、35B 这一级需要 32 GB 以上的统一内存。

调整顺序不是随手排的，每一级的代价不一样：

1. **KV cache 换 `q4_0`**：付的是 KV 的精度，模型权重一点没动。128K 上下文下 KV cache 从约 16 GB 降到约 4 GB，是唯一一项「不换模型、不砍功能」就省下十几 GB 的调整，所以排第一。
2. **降上下文**：模型质量不受影响，代价是装得下的材料变少。它有下限，Hermes 要求至少 64K 上下文，低于这个数 Agent 工具就接不上。
3. **换更小的量化档**：到这里是在拿每一次回答的质量换内存，而且省的只有权重那一块，远少于前两步。
4. **换更小的模型**：能力直接降一档，放最后。

官方命令里 `-fa on` 和两个 `--cache-type` 是一起给的。机制上，Flash Attention 省的是注意力计算途中的中间结果，KV cache 量化省的是已经存下来的 K 和 V，两者管的不是同一块内存，不能互相替代。这两个参数更多的取值和逐项说明在 `./09-llama.cpp与GGUF.md`。

## 3. 路线二：MLX

MLX 是 Apple 为 Apple Silicon 的统一内存架构做的机器学习框架。`mlx-lm` 是建在它上面的 Python 包，负责大模型的生成、量化、微调和服务。四项能力：接 Hugging Face Hub，一条命令用上千个模型；量化并上传模型；支持量化模型的低秩和全参数微调；用 `mx.distributed` 做分布式推理和微调。

### 3.1 安装

```sh
pip install mlx-lm
# 或
conda install -c conda-forge mlx-lm
```

### 3.2 生成与对话

```bash
# 一条命令生成
mlx_lm.generate --prompt "How tall is Mt Everest?"

# 对话 REPL，上下文在 REPL 的生命周期内保留
mlx_lm.chat

# 指定模型
mlx_lm.generate --model mistralai/Mistral-7B-Instruct-v0.3 --prompt "hello"

# 查某个命令的全部参数
mlx_lm.generate -h
```

生成和对话的默认模型是 `mlx-community/Llama-3.2-3B-Instruct-4bit`。任何 MLX 兼容的模型都能用 `--model` 指定，Hugging Face 上的 MLX Community 组织下有很多现成的各种量化版本。

部分模型的分词器要开 `--trust-remote-code`。不显式给，运行时会在终端询问。

### 3.3 Python API 与流式

```python
from mlx_lm import load, generate

model, tokenizer = load("mlx-community/Mistral-7B-Instruct-v0.3-4bit")

messages = [{"role": "user", "content": "Write a story about Einstein"}]
prompt = tokenizer.apply_chat_template(
    messages, add_generation_prompt=True,
)

text = generate(model, tokenizer, prompt=prompt, verbose=True)
```

流式用 `stream_generate`，每次产出一个生成响应对象：

```python
from mlx_lm import load, stream_generate

repo = "mlx-community/Mistral-7B-Instruct-v0.3-4bit"
model, tokenizer = load(repo)

messages = [{"role": "user", "content": "Write a story about Einstein"}]
prompt = tokenizer.apply_chat_template(
    messages, add_generation_prompt=True,
)

for response in stream_generate(model, tokenizer, prompt, max_tokens=512):
    print(response.text, end="", flush=True)
print()
```

这张表解决的是「流式输出时，每个响应对象里能拿到什么」。写界面只用 `text` 和 `finish_reason`；做监控看 `prompt_tps`、`generation_tps` 和 `peak_memory` 三项，它们是边生成边累计的：`prompt_tps` 是 prompt 的 token 数除以「到第一个 token 出现为止」的耗时，`generation_tps` 是已生成的 token 数除以「第一个 token 之后」的耗时，`peak_memory` 是 MLX 记录到的峰值内存除以 `1e9`，单位是十进制的 GB。`text` 可能是空串，因为一个词被拆成两个 token 时，前半个解不出文字。

响应对象的字段：

| 字段 | 含义 |
|---|---|
| `text` | 这一段解码出的文本，可能是空串 |
| `token` | 这一步的 token |
| `logprobs` | 对数概率向量 |
| `from_draft` | 这个 token 是否由草稿模型生成 |
| `prompt_tokens` | prompt 的 token 数 |
| `prompt_tps` | prompt 处理速度 |
| `generation_tokens` | 已生成的 token 数 |
| `generation_tps` | 生成速度 |
| `peak_memory` | 到目前为止的峰值内存（GB） |
| `finish_reason` | 结束原因：`length`、`stop` 或 `None` |

采样定制：`generate` 和 `stream_generate` 接受 `sampler` 和 `logits_processors` 两个关键字参数。sampler 是任何「接收一批 logits、返回采样出的 token」的可调用对象。`logits_processors` 是可调用对象的列表，每个接收 token 历史和当前 logits、返回处理后的 logits，按顺序执行。现成的实现在 `mlx_lm.sample_utils`。

分词器选项在 Python API 里这样给：

```python
model, tokenizer = load(
    "qwen/Qwen-7B",
    tokenizer_config={"eos_token": "<|endoftext|>", "trust_remote_code": True},
)
```

### 3.4 生成参数全表

这张表要解决的问题是：同一个模型，为什么别人跑得又快又稳，你的又慢又断。答案多半在这些开关里，先按四类抓主干：`--temp` 到 `--min-tokens-to-keep` 管怎么采样；`--system-prompt` 到 `--chat-template-config` 管 prompt 怎么拼成模型认识的格式；`--max-kv-size` 到 `--quantized-kv-start` 管内存怎么省；`--adapter-path`、`--draft-model`、`--num-draft-tokens` 管挂载和加速。其余是输入输出本身，比如 `--prompt`、`--max-tokens`、`--seed`、`--verbose`。不写就取默认值，默认值偏向可复现、省资源：温度 0.0 是贪心解码，同样的输入必得同样的输出；默认只生成 100 个 token。

`mlx_lm.generate` 的命令行参数（出自 `generate.py`）：

| 参数 | 默认值 | 说明 |
|---|---|---|
| `--model` | `mlx-community/Llama-3.2-3B-Instruct-4bit` | 本地模型目录或 Hugging Face 仓库 |
| `--prompt, -p` | `hello` | 提示词；`-` 表示从标准输入读 |
| `--max-tokens, -m` | `100` | 最多生成多少 token |
| `--temp` | `0.0` | 温度，默认是贪心解码 |
| `--top-p` | `1.0` | |
| `--min-p` | `0.0` | |
| `--top-k` | `0` | |
| `--xtc-probability` | `0.0` | 每步触发 XTC 采样的概率 |
| `--xtc-threshold` | `0.1` | XTC 候选的概率阈值 |
| `--min-tokens-to-keep` | `1` | min-p 采样最少保留多少 token |
| `--seed` | 无 | 随机数种子 |
| `--system-prompt` | 无 | 对话模板用的系统提示 |
| `--prefill-response` | 无 | 对话模板用的 prefill 回复 |
| `--ignore-chat-template` | 关 | 用原始 prompt，不套分词器的对话模板 |
| `--use-default-chat-template` | 关 | 用默认对话模板 |
| `--chat-template-config` | 无 | 传给 `apply_chat_template` 的额外配置，JSON 可解码的字符串字典 |
| `--image` | 无 | prompt 里图片占位符对应的图片文件，按顺序 |
| `--extra-eos-token` | 无 | 追加到 EOS 列表、用来停止生成的 token |
| `--trust-remote-code` | 关 | 信任分词器的远程代码 |
| `--verbose` | `True` | 打印 token 和计时；`False` 只打印回复 |
| `--max-kv-size` | 无 | 滚动 KV cache 的大小上限 |
| `--prefill-step-size` | `2048` | 每次处理多少 prompt token |
| `--prompt-cache-file` | 无 | 保存好的 KV cache 文件 |
| `--quantize-activations, -qa` | 关 | 用对应层相同的量化配置量化激活 |
| `--kv-bits` | 无（不量化） | KV cache 量化的位宽 |
| `--kv-group-size` | `64` | KV cache 量化的分组大小 |
| `--quantized-kv-start` | `5000` | 设了 `--kv-bits` 时，从这一步起开始量化 |
| `--adapter-path` | 无 | 训练好的适配器权重和配置 |
| `--draft-model` | 无 | 投机解码的草稿模型 |
| `--num-draft-tokens` | `3` | 投机解码每轮草拟多少 token |

`--verbose True` 时 `generate` 末尾打印的统计，就是你的基准数据：

```text
==========
……
==========
Prompt: 128 tokens, 512.340 tokens-per-sec
Generation: 100 tokens, 24.100 tokens-per-sec
Peak memory: 3.200 GB
```

上面的数字是格式示意，不是任何机器的实测。仓库还带一个 `mlx_lm.benchmark`，它和 `mlx_lm.generate`、`mlx_lm.chat`、`mlx_lm.server` 一样接受 `--prefill-step-size`，其余参数以 `-h` 为准。

### 3.5 服务

`mlx_lm.server` 把生成能力包成 HTTP 服务，基于 Python 标准库的 `ThreadingHTTPServer`。请求和响应的结构对齐 OpenAI 风格的对话接口；路由路径和启动参数以 `mlx_lm.server --help` 与官方说明为准。

数据结构（出自 `server.py`）：

| 结构 | 字段 |
|---|---|
| 模型描述 | `model`、`draft`、`adapter` |
| 采样参数 | `temperature`、`top_p`、`top_k`、`min_p`、`xtc_probability`、`xtc_threshold` |
| logits 处理参数 | `logit_bias`、`repetition_penalty`、`repetition_context_size`、`presence_penalty`、`presence_context_size`、`frequency_penalty`、`frequency_context_size` |
| 生成参数 | 模型描述、采样参数、logits 处理参数、`stop_words`、`max_tokens`、`num_draft_tokens`、`logprobs`、`top_logprobs`、`seed`、`chat_template_kwargs` |
| 请求 | `request_type`（`chat` 或 `text`）、`prompt`、`messages`、`tools`、`role_mapping` |
| 响应 | `text`、`token`、`logprob`、`finish_reason`、`top_tokens` |

这张表解决的是「服务端和命令行行为不一样时，去哪找原因」。服务端为了并发和缓存，比 `mlx_lm.generate` 多做了一层调度：请求进不进批、缓存怎么切、换模型怎么办。读的时候抓住一条主线：凡是影响「多条序列能不能合在一起算」的限制，都会让请求退回单条服务。

行为规则：

| 规则 | 内容 |
|---|---|
| 模型常驻 | 按需加载，在整个进程生命周期内保持。换模型时丢掉旧模型并清缓冲池 |
| 进批的条件 | 没有草稿模型；模型的全部 cache 支持合并；请求没指定 `seed`；服务端没开 KV cache 量化（`kv_bits`）；请求不带图片 |
| 图片请求 | 串行服务，不进批 |
| 换模型 | 来了一个和当前批不同模型的请求，先把当前批排空再处理 |
| 调度 | 当前批每跑约 0.5 秒就回头检查一次有没有新请求（`TimeBudget` 默认 0.5 秒） |
| 并发度 | 启动配置里的 `decode_concurrency` 限制同时解码的序列数，`prompt_concurrency` 限制同时处理 prompt 的序列数；命令行写法以 `--help` 为准 |
| prompt 缓存 | LRU 缓存，按「最近的前缀」取用。对话请求切成系统提示段、用户段、思考尾部段（最多 11 个 token），分别缓存 |
| 缓存上限 | `prompt_cache_bytes` 给出总量，正在批里活动的部分会被扣掉 |
| 工具调用 | 模型不支持工具调用却收到 `tools`，记一条警告。工具调用文本解析失败的那一条被丢弃并记警告，通常是生成中途被截断 |
| 图片格式 | 内容部分的类型可以是 `image_url`、`input_image`、`image`。图片必须是 data URL 或 http(s) URL，http(s) 的会在服务端取回后转成 data URL |
| 文本内容 | 除图片外，内容部分只能是 `text` |
| 没有 chat template 的模型 | 走一套默认的角色映射拼接，见下表 |
| 分布式 | 分布式模式下不支持适配器和草稿模型 |

默认角色映射：

| 角色 | 拼接方式 |
|---|---|
| 系统提示 | `A chat between a curious user and an artificial intelligence assistant. The assistant follows the given rules no matter what.` |
| `system` | 前缀 `ASSISTANT's RULE: ` |
| `user` | 前缀 `USER: ` |
| `assistant` | 前缀 `ASSISTANT: ` |
| 分隔 | 换行 |

服务会报告一个系统指纹：`mlx-lm 版本-MLX 版本-平台-GPU 架构`。

带着走一遍，从零起一个 OpenAI 兼容服务。

**第 1 步：起服务。**

```bash
mlx_lm.server --model mlx-community/Mistral-7B-Instruct-v0.3-4bit
```

按 `server.py` 的参数定义，不写 `--host` 和 `--port` 时监听 `127.0.0.1:8080`。日志里会有一行 `Starting httpd at 127.0.0.1 on port 8080...`，另外还有一条警告：`mlx_lm.server is not recommended for production as it only implements basic security checks.` 这条警告是认真的，第 4 步说原因。给了 `--model`，模型在启动时就加载，之后常驻，直到有请求换了别的模型；不给也能起，模型等到第一个请求到来时按请求里的 `model` 加载。默认端口 8080 和 2.2 节测试命令用的端口相同，两个服务别同时占着它。

**第 2 步：确认服务活着。**

```bash
curl -s http://127.0.0.1:8080/health
curl -s http://127.0.0.1:8080/v1/models | jq '.data[].id'
```

`/health` 在生成线程还活着时返回 200 和 `{"status": "ok"}`，线程死了返回 503。`/v1/models` 列出本机 Hugging Face 缓存里已经下载的 MLX 模型；启动时 `--model` 给的是本地路径的话，也一并列出。

**第 3 步：发一个对话请求。**

```bash
curl -s http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "mlx-community/Mistral-7B-Instruct-v0.3-4bit",
    "messages": [{"role": "user", "content": "Hello!"}],
    "max_tokens": 50
  }' | jq '.choices[0].message.content'
```

请求进来之后，`server.py` 按这个顺序处理：

1. **校验**。`model` 不写就是 `default_model`；启动时给了 `--model`，它会映射到那个模型。参数的类型和范围不对直接返回 400，比如 `max_tokens` 小于 1、`top_p` 超出 0 到 1；JSON 本身不合法也是 400。模型加载失败（比如名字写错）返回的是 404，错误信息在 `error` 字段里。
2. **拼 prompt**。有对话模板的模型，`messages` 经 `apply_chat_template` 变成 token。请求里的 `chat_template_kwargs` 会盖在启动参数 `--chat-template-args` 上面。
3. **切段、查缓存**。对话请求被切成最多三段，拿去 LRU 缓存里找最近的前缀，命中的部分不再计算。
4. **进批或串行**。满足进批条件的请求进批处理，否则走单条服务。
5. **回传**。`"stream": true` 时返回 `text/event-stream`，每段是 `data: {...}`，最后是 `data: [DONE]`。不加 `stream` 时 `usage` 里有 `prompt_tokens`、`completion_tokens`、`total_tokens`，命中缓存的部分单列在 `prompt_tokens_details.cached_tokens`。

**第 4 步：知道边界在哪。**

- **没有鉴权**。`server.py` 里没有 API key 的校验，启动时那条警告说的就是这件事。默认只绑 `127.0.0.1`，是它唯一的一道防线。
- **跨域默认全开**。`--allowed-origins` 默认是 `*`，响应头里带 `Access-Control-Allow-Origin: *`。按浏览器的跨域规则，任意网页的脚本都被允许读取这个服务的响应。要放开到局域网，前面放反向代理，并用 `--allowed-origins` 收紧来源。
- **路由只有这几个**。POST 认 `/v1/completions`、`/v1/chat/completions`、`/chat/completions`；GET 认 `/v1/models` 和 `/health`。其余一律 404，没有向量接口。

其余启动参数的默认值：`--temp` 0.0、`--top-p` 1.0、`--top-k` 0、`--min-p` 0.0、`--max-tokens` 512、`--decode-concurrency` 32、`--prompt-concurrency` 8、`--prompt-cache-size` 10、`--log-level` INFO。请求里带了同名字段，以请求为准。

### 3.6 量化转换：位宽与分组

什么时候需要自己转。`mlx-community` 组织下已经有大量现成的量化版，先找现成的。三种情况才自己动手：模型太新，还没有量化版；要一个特定的位宽或分组；要一份混合比特的配方。转换做的事是把 Hugging Face 格式的权重存成 MLX 的格式，顺手把权重压到指定的比特数。

命令行：

```bash
# 量化 Mistral 7B
mlx_lm.convert --model mistralai/Mistral-7B-Instruct-v0.3 -q

# 量化并上传
mlx_lm.convert \
    --model mistralai/Mistral-7B-Instruct-v0.3 \
    -q \
    --upload-repo mlx-community/my-4bit-mistral
```

Python：

```python
from mlx_lm import convert

repo = "mistralai/Mistral-7B-Instruct-v0.3"
upload_repo = "mlx-community/My-Mistral-7B-Instruct-v0.3-4bit"

convert(repo, quantize=True, upload_repo=upload_repo)
```

这样得到一个 4 比特量化的 Mistral 7B，默认存到 `mlx_model` 目录，同时上传到指定仓库。不想自己跑脚本，可以在 Hugging Face 上的 `mlx-community/mlx-my-repo` Space 里直接转。

| 参数 | 默认值 | 说明 |
|---|---|---|
| `--hf-path, --model` | 必填 | 本地路径或 Hugging Face 仓库 |
| `--mlx-path` | `mlx_model` | 保存路径，已存在会报错 |
| `-q, --quantize` | 关 | 生成量化模型 |
| `--q-group-size` | 无 | 量化的分组大小 |
| `--q-bits` | 无 | 每个权重的比特数 |
| `--q-mode` | `affine` | `affine`、`mxfp4`、`nvfp4`、`mxfp8` |
| `--quant-predicate` | 无 | 混合比特配方：`mixed_2_6`、`mixed_3_4`、`mixed_3_6`、`mixed_4_6` |
| `--dtype` | 取配置里的 `torch_dtype` | 未量化参数的保存类型：`float16`、`bfloat16`、`float32` |
| `--upload-repo` | 无 | 上传到的 Hugging Face 仓库 |
| `-d, --dequantize` | 关 | 把一个已量化的模型反量化 |
| `--trust-remote-code` | 关 | 加载分词器时信任远程代码 |

位宽与分组：`--q-bits` 决定每个权重占几个比特，`--q-group-size` 决定多少个权重共用一组缩放参数。机制上，分组越小越准，体积略大。

混合比特配方把敏感的层留高比特、其余用低比特。规则：靠前 1/8 和靠后 1/8 的层、以及中间每隔三层的那些层，把 `v_proj` 和 `down_proj` 用高比特；`lm_head` 始终用高比特；其余用低比特。

| 配方 | 低比特 | 高比特 |
|---|---|---|
| `mixed_2_6` | 2 | 6 |
| `mixed_3_4` | 3 | 4 |
| `mixed_3_6` | 3 | 6 |
| `mixed_4_6` | 4 | 6 |

```bash
mlx_lm.convert --model mistralai/Mistral-7B-Instruct-v0.3 -q --quant-predicate mixed_3_4
```

四条规则：

- `--quant-predicate` 只支持 `affine` 模式，配其它 `--q-mode` 会报错。
- `quantize` 和 `dequantize` 只能选一个。
- 混合配方要求模型里有 `down_proj`，否则报错。
- `python -m mlx_lm.convert ...` 的直接调用方式已弃用，改用 `mlx_lm.convert ...` 或 `python -m mlx_lm convert ...`。

配方为什么长这样。`convert.py` 里 `mixed_quant_predicate` 的注释说，这些取舍和 llama.cpp 的 `Q4_K_M` 是同一类做法：不是所有权重对量化一样敏感，平均用力等于把比特花在不敏感的地方。经验上，靠前的层直接处理输入的表示，靠后的层直接决定输出，这两段的误差更容易被放大；`lm_head` 是最后一道投影，误差直接进到下一个 token 的概率里。所以这几个位置留高比特，中间每三层照顾一层，其余用低比特把体积压下来。选配方看内存差多少：`mixed_4_6` 最稳、体积最大，`mixed_2_6` 最省、最激进，另外两个在中间。

带着走一遍，从一份原始权重到能用的小模型。

**第 1 步：只转格式，先确认链路通。**

```bash
mlx_lm.convert --model mistralai/Mistral-7B-Instruct-v0.3
```

不带 `-q` 就不量化。屏幕上先出现 `[INFO] Loading`；模型的配置里写了 `torch_dtype` 的话，接着是 `[INFO] Using dtype:` 那一行，告诉你未量化的参数按什么精度保存。这一步确认三件事：模型能下载、分词器能加载、输出目录写得进去。产物是未压缩的，7B 模型是十几 GB（估算），磁盘紧可以跳过。

**第 2 步：量化。** 输出目录默认是 `mlx_model`，它已经存在的话先删掉：`convert` 一开头就检查这个目录，存在直接报错，不会覆盖。然后：

```bash
mlx_lm.convert --model mistralai/Mistral-7B-Instruct-v0.3 -q
```

多了 `-q`，流程里就多一行 `[INFO] Quantizing`。不给 `--q-bits` 时，官方对这个例子的说法是得到一个 4 比特量化的模型。

**第 3 步：跑起来确认。** `--model` 接受本地目录：

```bash
mlx_lm.generate --model mlx_model --prompt "hello"
```

能出字，再用第 7 节的命令看 `Peak memory`，和第 1 节的算例对一对。

**第 4 步（可选）：上传。** 加上 `--upload-repo`，转换完直接推到 Hugging Face。之后在任何机器上 `--model` 写仓库名就能拉下来，不必再转。

量化的通用原理和各家引擎的对照在 `./06-量化与推理引擎横评.md`，GGUF 那一侧的量化类型在 `./09-llama.cpp与GGUF.md`。

### 3.7 KV cache 量化

这张表解决的是「上下文长了以后，KV cache 比模型还占内存」。办法是把存下来的 K 和 V 压到更低的比特数。三个参数分别回答：压到几比特、多少个值共用一组参数、从第几个 token 开始压。

| 参数 | 默认值 | 说明 |
|---|---|---|
| `--kv-bits` | 不量化 | KV cache 的位宽 |
| `--kv-group-size` | `64` | 量化的分组大小 |
| `--quantized-kv-start` | `5000` | 从这一步起开始量化 |

机制：cache 的长度到了 `quantized_kv_start` 才转成量化形式，之前保持原精度。短对话不受影响，长上下文的后半段才开始省内存。两点注意：开了 KV cache 量化，服务端就不做批处理；投机解码路径同样接受这三个参数。

「从第 5000 个 token 开始」是怎么落实的：`generate.py` 里的 `maybe_quantize_kv_cache` 在每次前向之后检查每一层的 cache，`offset`（这一层 cache 已经存到的位置）到了 `quantized_kv_start`，这一层才被换成量化形式，没到的不动。为什么不在一开始就压？量化有精度代价，短 prompt 根本不缺那点内存，没必要付；长上下文才是 KV cache 占大头的时候。所以短对话从头到尾不碰量化，长上下文是过了这个长度之后才开始省内存，上下文不到 5000 个 token 时这个开关等于没开。启动参数 `--kv-bits` 的说明里也写明了它的代价：会让请求一个一个服务。

和提示缓存一起用要对上参数。用 `--prompt-cache-file` 载入的缓存如果是量化过的 KV，`--kv-bits`、`--kv-group-size` 和缓存里的设置不一致，`generate` 会直接报错，不会悄悄按新的设置算。

### 3.8 提示缓存

同一份长上下文要反复提问时，把 prompt 算一次、存下来：

```bash
cat prompt.txt | mlx_lm.cache_prompt \
  --model mistralai/Mistral-7B-Instruct-v0.3 \
  --prompt - \
  --prompt-cache-file mistral_prompt.safetensors

mlx_lm.generate \
    --prompt-cache-file mistral_prompt.safetensors \
    --prompt "\nSummarize the above text."
```

两条规则：缓存的 prompt 被当作新 prompt 的前缀；用缓存时模型从缓存里读，不必再指定。

Python API 里也能用，多轮对话或跨请求复用同一上下文时不用重算。`make_prompt_cache` 建缓存，`load_prompt_cache` 读缓存；传进去的 `prompt_cache` 会被原地更新。仓库的 `examples/chat.py` 是完整示例。

这张表解决的是「prompt 很长、内存不够把它一次读完」。两个旋钮，一个管存量，一个管流量：`--max-kv-size` 限制 KV cache 总共留多少个 token，`--prefill-step-size` 限制一次读多少个 token 进模型。

长 prompt 的另外两个旋钮：

| 参数 | 默认值 | 说明 |
|---|---|---|
| `--max-kv-size` | 无 | 滚动 KV cache，固定大小。`512` 这类小值很省内存但质量差；`4096` 或更大更吃内存、质量更好。机制上旧的条目会被覆盖，只有开头 4 个 token 保留 |
| `--prefill-step-size` | `2048` | 长 prompt 分步读。步长小，读 prompt 时峰值内存低，处理速度慢一些 |

### 3.9 投机解码：草稿模型

```bash
mlx_lm.generate --model <主模型> --draft-model <草稿模型> --num-draft-tokens 3 --prompt "..."
```

机制（出自 `speculative_generate_step`）：

1. 草稿模型连续生成 `num_draft_tokens` 个 token。
2. 主模型把「当前 token 加草稿 token」一次前向，同时给出 `num_draft_tokens + 1` 个位置的输出。
3. 从头逐个比对，一致的就接受，标 `from_draft=True`。
4. 到第一个不一致处，输出主模型自己的 token，后面的草稿丢弃。
5. 两个模型的 cache 回退掉没被接受的 token。全部接受时，最后一个草稿 token 带进下一轮草稿。

这张表解决的是「投机解码报错或者不见效时，缺了哪个前提」。最要紧的前提是两条：草稿模型和主模型用同一套分词器，说的是同一种「语言」；主模型的 cache 能按 token 裁剪，没被接受的草稿才退得掉。

约束：

| 约束 | 表现 |
|---|---|
| 草稿模型必须和主模型用同一个分词器 | 服务端检测到词表大小不一致时警告：投机解码可能不按预期工作 |
| 主模型的 cache 必须可裁剪 | 否则报 `Speculative decoding requires a trimmable prompt cache` |
| 不支持输入 embedding | 报 `Speculative decoding does not support input embeddings.` |
| 不走滚动 cache 和进度回调 | 这两个参数在投机路径里被丢弃 |
| 服务端 | 有草稿模型的模型不参与批处理 |

### 3.10 LoRA 适配器加载

推理时挂适配器：

```bash
mlx_lm.generate --model <基座模型> --adapter-path adapters --prompt "..."
```

服务端的模型描述里单独有 `adapter` 字段，请求可以指定适配器。分布式模式不支持适配器。

### 3.11 微调入口

`mlx_lm.lora` 支持 LoRA、DoRA 和全参数微调，量化模型也能训。

```bash
mlx_lm.lora --model <模型> --train --data <数据> --fine-tune-type lora \
  --num-layers 8 --batch-size 4 --iters 1000 --adapter-path adapters
```

这张表解决的是「第一次微调，哪些参数必须自己定」。要出活，必须自己定的只有 `--model` 和 `--data`；另外 `--train` 或 `--test` 至少给一个，两个都不给，`lora` 不知道该训练还是评估，直接报错。其余的默认值是一个很小的演示配置：默认模型 `Qwen/Qwen3-0.6b`，默认数据 `mlx-community/WikiSQL`，默认训 1000 步。它的用途是确认流程跑得通。`--num-layers` 的默认值 16 也要留心：它比模型实际的层数还多就会报错，小模型上先看层数，或者直接给 `-1`。

| 参数 | 默认值 | 说明 |
|---|---|---|
| `--model` | `Qwen/Qwen3-0.6b` | 本地目录或 Hugging Face 仓库 |
| `--train` | — | 训练 |
| `--test` | — | 在测试集上评估 |
| `--data` | `mlx-community/WikiSQL` | 含 `{train, valid, test}.jsonl` 的目录，或 Hugging Face 数据集名 |
| `--fine-tune-type` | `lora` | `lora`、`dora`、`full` |
| `--num-layers` | `16` | 微调多少层，`-1` 为全部 |
| `--mask-prompt` | 关 | 训练时在损失里屏蔽 prompt |
| `--batch-size` | `4` | 批大小 |
| `--iters` | `1000` | 训练多少步 |
| `--val-batches` | `25` | 验证批数，`-1` 用整个验证集 |
| `--learning-rate` | `1e-5` | 学习率 |
| `--optimizer` | `adam` | `adam`、`adamw`、`muon`、`sgd`、`adafactor` |
| `--steps-per-report` | `10` | 每多少步报一次损失 |
| `--steps-per-eval` | `200` | 每多少步验证一次 |
| `--grad-accumulation-steps` | `1` | 累积多少步做一次参数更新 |
| `--resume-adapter-file` | 无 | 从已有的微调权重续训 |
| `--adapter-path` | `adapters` | 权重的保存和加载路径 |
| `--save-every` | `100` | 每多少步保存一次 |
| `--test-batches` | `500` | 测试批数，`-1` 用整个测试集 |
| `--max-seq-length` | `2048` | 最大序列长度 |
| `-c, --config` | 无 | YAML 配置文件。命令行给过的参数优先于配置文件 |
| `--grad-checkpoint` | 关 | 梯度检查点，降内存 |
| `--clear-cache-threshold` | `0` | 分配器缓存长到多大时在步间清理 |
| `--report-to` | 无 | 上报日志的服务：`wandb`、`swanlab`，或 `wandb,swanlab` |
| `--project-name` | 根目录名 | 日志里的项目名 |
| `--seed` | `0` | 随机数种子 |
| `--trust-remote-code` | 关 | 加载分词器和模型时信任远程代码 |

配置文件里还有两个键：`lr_schedule`（学习率调度，默认无）和 `lora_parameters`（默认 `rank: 8`、`dropout: 0.0`、`scale: 20.0`）。

规则：

- `--train` 和 `--test` 至少给一个。
- `--num-layers` 超过模型实际的层数会报错。
- 产物是 `adapters.safetensors` 和 `adapter_config.json`，落在 `--adapter-path` 里。
- `--test` 结束时打印测试损失和困惑度，困惑度是损失的指数。
- 只评估不训练时，`--adapter-path` 传空串可以不加载适配器。
- `python -m mlx_lm.lora...` 的直接调用方式同样已弃用。

数据格式和训练策略见 `./12-微调入门.md`。

### 3.12 mlx-vlm 与 mlx-whisper

同一家族还有两个包：`mlx-vlm` 负责视觉语言模型，`mlx-whisper` 负责语音转写。本章核对的官方资料只覆盖了 `mlx-lm`，这两个包的命令和参数以各自仓库的 README 为准，这里不展开。可以确认的是：`mlx_lm.generate` 已经有 `--image` 参数，服务端也能处理带图片内容的消息，轻量的看图需求可以先试 `mlx-lm` 本身。

## 4. 两条路线怎么选

Hermes 官方文档在 M5 Max（128 GB 统一内存）上做过对照：同一个 Qwen3.5-9B，GGUF 用 `Q4_K_M`，MLX 用 `mxfp4`，五条不同的 prompt、每条跑三次，两个后端先后测试以避免资源争抢。

| 指标 | llama.cpp（`Q4_K_M`） | MLX（`mxfp4`） | 领先方 |
|---|---|---|---|
| 首 token 延迟，平均 | 67 ms | 289 ms | llama.cpp，快 4.3 倍 |
| 首 token 延迟，p50 | 66 ms | 286 ms | llama.cpp，快 4.3 倍 |
| 生成速度，平均 | 70 tok/s | 96 tok/s | MLX，快 37% |
| 生成速度，p50 | 70 tok/s | 96 tok/s | MLX，快 37% |
| 512 token 总耗时 | 7.3 s | 5.5 s | MLX，快 25% |

这是一台顶级芯片上的数，别拿来当自己机器的预期。可信的是相对关系：

- llama.cpp 强在 prompt 处理：Flash Attention 加量化 KV cache，首 token 出得快。交互式应用（聊天、自动补全）受益。
- MLX 强在出字：长文生成、批处理、总完成时间比首字延迟更重要的任务，MLX 更早结束。
- 两个后端都很稳定，多次运行的方差可以忽略。

下面这张表把相对关系落到场景上。读法是先看你的任务卡在哪个指标：卡在「等多久看到第一个字」，选 llama.cpp；卡在「整件事多久做完」，选 MLX。

| 场景 | 选 |
|---|---|
| 交互式对话、低延迟工具 | llama.cpp |
| 长文生成、批量处理 | MLX |
| 内存紧（8~16 GB） | llama.cpp，量化 KV cache 无可替代 |
| 同时服务多个模型 | 带多模型管理能力的 MLX 服务层 |
| 要跨平台（Linux 上也跑同一套） | llama.cpp |
| 要在 Mac 上微调、量化、自己写生成逻辑 | MLX |

选错的代价，按场景说（延迟和速度的数都出自上面那组官方对照）：

- **交互式工具选了 MLX**：多等的是每个请求的首 token，289 ms 对 67 ms。单次感觉不出来，但补全这类一秒钟触发好几次的场景，每次都多等，手感是实的。
- **批量任务选了 llama.cpp**：出字速度只有 MLX 的七成多，70 对 96 tok/s，几千条任务累计出来是整段等待时间。并发也开不大，`-np` 每加一个 slot 就多切走一份内存预算。
- **内存紧选了 MLX**：MLX 也有 KV cache 量化，但官方的判断是 llama.cpp 的量化 KV cache 在这件事上无可替代。同一个 9B 模型跑 128K 上下文，MLX 版整机要约 12 GB，GGUF 加 `q4_0` KV cache 约 10 GB。
- **要微调、要自己写生成逻辑却选了 llama.cpp**：`llama-server` 给的是一组启动参数，能改的是参数范围之内的东西。MLX 那边是 Python 函数，`sampler`、`logits_processors`、`prompt_cache` 都是参数，能改的是函数本身。
- **要跨平台却选了 MLX**：官方把「兼容性（Linux 上也要跑）」这一项判给了 llama.cpp，理由是它是最可移植的本地运行时；MLX 是专为 Apple Silicon 的统一内存架构做的框架。

## 5. LM Studio 的定位

LM Studio 是图形界面的本地模型管理器：下载模型、按机器配置挑模型、起本机服务。它的价值是不用碰命令行；代价是引擎层的开关被界面收窄。本章核对的资料没有覆盖它的官方文档，菜单和参数这里不写，以官方文档为准。原则只有一条：要精确控制 KV cache、投机解码、服务鉴权这类开关，回到 `llama-server` 或 `mlx_lm.server`。

## 6. Ollama 在 Mac 上的要点

这张表解决的是「在 Mac 上装 Ollama 要满足什么、装完之后东西放在哪」。后面的文件位置和卸载命令都按这张表来。

| 项 | 官方要求或做法 |
|---|---|
| 系统要求 | macOS Sonoma（v14）或更新 |
| 芯片 | Apple M 系列（CPU 和 GPU 支持），或 x86（仅 CPU） |
| 安装 | 挂载 `ollama.dmg`，把 Ollama 拖进系统级的 `Applications` 文件夹 |
| CLI | 启动时检查 `ollama` 是否在 `PATH` 里，不在就请求许可，在 `/usr/local/bin` 建一个链接 |
| 磁盘 | 模型可能占几十到几百 GB。家目录不够，可以换程序安装位置和模型存储位置 |
| 换安装位置 | 把应用放到别处，保证 `Ollama.app/Contents/Resources/ollama` 或它的软链接能在 `PATH` 里找到。首次启动时拒绝「移到应用程序」的请求 |

文件位置：

| 路径 | 内容 |
|---|---|
| `~/.ollama` | 模型和配置 |
| `~/.ollama/logs` | 日志。`app.log` 是图形应用最近的日志，`server.log` 是最近的服务日志 |
| `<安装位置>/Ollama.app/Contents/Resources/ollama` | CLI 二进制 |

官方给的卸载命令：

```bash
sudo rm -rf /Applications/Ollama.app
sudo rm /usr/local/bin/ollama
rm -rf "~/Library/Application Support/Ollama"
rm -rf "~/Library/Saved Application State/com.electron.ollama.savedState"
rm -rf ~/Library/Caches/com.electron.ollama/
rm -rf ~/Library/Caches/ollama
rm -rf ~/Library/WebKit/com.electron.ollama
rm -rf ~/.ollama
```

照抄有个坑：第三、四两条的路径在官方原文里带双引号，引号里的 `~` 不会展开，这两条实际删不到东西。执行时去掉引号。

部署与进阶见 `./02-Ollama桌面级部署.md` 和 `./07-Ollama进阶.md`。

## 7. 按内存容量选模型

原则只有一条：模型体积 + KV cache + 系统占用 < 整机内存，并留余量。

| 整机内存 | 舒服的范围（Q4 量化） | 上下文与 KV cache | 路线 |
|---|---|---|---|
| 8 GB | 3B 到 9B；9B 是甜点，但上下文要压 | KV cache 必须 `q4_0` | llama.cpp |
| 16 GB | 7B 到 9B | 128K 上下文可行，KV cache 要量化 | 两条都行 |
| 32 GB | 14B 到 27B | 27B、35B 这一级从这里起步；可以开多个并行 slot | 两条都行 |
| 64 GB 以上 | 30B 以上和更大的 MoE | 宽裕 | 长文生成选 MLX，首字延迟选 llama.cpp |

体积怎么估（算例）：Q4 量化每个权重约 4.8 比特，模型体积 ≈ 参数量 × 4.8 ÷ 8。7B 约 4.2 GB，14B 约 8.4 GB，27B 约 16 GB，70B 约 42 GB。

相对预期（机制推导，不是实测数字）：

- 生成速度和每步要读的字节数成反比。模型体积减半，出字大约快一倍。
- 上下文变长，生成变慢；首 token 的等待和 prompt 长度成正比。
- 投机解码只在草稿模型猜得准时才加速。
- 超过 GPU 驻留上限是断崖，不是线性变慢。

自己测，三条命令：

```bash
# MLX：看末尾的 Prompt / Generation / Peak memory 三行
mlx_lm.generate --model <repo> --prompt "讲一下统一内存" --max-tokens 512 --verbose True

# llama.cpp：让每个响应都带速度
curl -s http://localhost:9931/completion -H "Content-Type: application/json" \
  -d '{"prompt": "讲一下统一内存", "n_predict": 512, "timings_per_token": true}' | jq '.timings'

# 查 MLX 眼里的推荐驻留上限
python -c "import mlx.core as mx; print(mx.device_info()['max_recommended_working_set_size'] / 2**30, 'GiB')"
```

测试纪律：同一台机器、同一个模型、同一量化档；两个后端先后跑，不要同时跑；每条跑三次；先跑几分钟热身再记数。

## 8. 散热、电源与常驻服务

### 8.1 散热

机制上，CPU 和 GPU 共用一个散热预算，持续的大段 prompt 处理最容易把温度顶上去；无风扇机型降频更早。表现是刚开机测的数据很好，跑十分钟后掉一截。做法：

- 比较两个后端时先后跑，别同时跑。官方基准也是这么做的。
- 要稳态数据，就先跑几分钟热身再记。
- 常驻服务把上下文设小一点，空闲时让它休眠（`--sleep-idle-seconds`）。

### 8.2 电源

合盖和系统休眠会让服务停摆。要长期在线就插电，并在系统设置里关掉自动休眠；具体选项以系统设置为准。本地模型的 prefill 是持续高负载，用电池跑时速度和续航都难看。

### 8.3 常驻服务

这张表解决的是「把本地模型挂成常驻服务时，两个后端各自缺什么」。左边一列是能力项，右边两列里空着或者写着「交给反向代理」的，就是要你自己补的。

| 项 | `llama-server` | `mlx_lm.server` |
|---|---|---|
| 监听 | `--host`（默认 `127.0.0.1`）、`--port`（默认 `9931`） | 启动参数以 `--help` 为准 |
| 鉴权 | `--api-key` 或 `--api-key-file` | 本章核对的 `server.py` 片段里没有 key 校验逻辑。按「无鉴权」对待：只绑回环地址，要上局域网就放反向代理后面 |
| 空闲释放 | `--sleep-idle-seconds` | — |
| 保活 | `--sse-ping-interval`（默认 30 秒） | — |
| 监控 | `--metrics` 和 slot 监控端点 | 日志里有 prompt cache 的序列数与占用 |
| 多模型 | `--models-dir` 路由模式，`--models-max` 默认 4 | 请求里指定模型；换模型时排空当前批 |
| TLS | `--ssl-key-file`、`--ssl-cert-file`，需要带 SSL 的构建 | 交给反向代理 |

## 9. 接入 Agent 工具时的超时

Agent 类工具每次调用都带上系统提示和工具定义，本地模型在首轮 prefill 期间可能几分钟没有输出。这是 prefill，不是卡死。以 Hermes 的官方文档为例：

| 超时 | 默认 | 面对本地端点的自动调整 | 环境变量 |
|---|---|---|---|
| 流读取（socket 级） | 120 s | 放宽到 1800 s | `HERMES_STREAM_READ_TIMEOUT` |
| 停滞流检测 | 180 s | 直接关闭 | `HERMES_STREAM_STALE_TIMEOUT` |
| 非流式 API 调用 | 1800 s | 不变 | `HERMES_API_TIMEOUT` |

Hermes 自动识别本地端点（localhost、局域网 IP）并放宽流超时。仍然超时，就在 `.env` 里设 `HERMES_STREAM_READ_TIMEOUT=1800`。

接入步骤：运行 `hermes model`，选 Custom endpoint，填 base URL 和模型名。桌面版在 Settings → Providers → Local Models 里可以一键安装和管理本地 llama.cpp 服务，模型下载、内存适配、上下文大小都代劳。Hermes 要求本地模型至少 64K 上下文，8 GB 机器上要在这个下限之上缩上下文。缓解首轮慢的办法：让模型保持加载，用 `hermes prompt-size` 精简固定提示。

相关章节：`../hermes/08-执行后端.md`；通用的接入方法：`./05-接入编码工具.md`。

## 10. 踩坑

这张表按「症状 → 原因 → 解法」排。先照症状搜到那一行；表后面按根因分了几类，讲每个坑是怎么来的。

| 症状 | 原因 | 解法 |
|---|---|---|
| `[WARNING] Generating with a model that requires ...` | 模型体积超过推荐驻留上限的 0.9 倍 | macOS 15 以上设 `sudo sysctl iogpu.wired_limit_mb=N`，`N` 在模型体积和整机内存之间 |
| 设了 `iogpu.wired_limit_mb` 没效果 | 这项优化需要 macOS 15 或更高 | 先升级系统 |
| 速度突然掉一个量级，但不报错 | 超过 GPU 驻留上限，或整机开始换页 | 换更小的量化或模型，缩上下文，KV cache 换 `q4_0` |
| 切换模型后活动监视器的内存不降 | MLX 把释放的缓冲留在自己的池里，没还给系统 | 正常现象。自己写服务时切模型后调 `gc.collect()` 和 `mx.clear_cache()` |
| `Speculative decoding requires a trimmable prompt cache` | 开了滚动 KV cache（`--max-kv-size`），草稿回退需要可裁剪的 cache | 去掉 `--max-kv-size` |
| `Draft model tokenizer does not match model tokenizer` | 草稿模型和主模型词表不一致 | 换同一个分词器的草稿模型 |
| 服务端吞吐上不去，请求一个一个来 | 不满足进批条件：指定了 `seed`、开了 `kv_bits`、带草稿模型、请求带图片 | 逐项排查，把不需要的限制去掉 |
| 工具调用丢了一条，日志有 `Failed to parse tool call` | 工具调用文本多半在生成中途被截断 | 调大 `max_tokens` |
| `Cannot save to the path mlx_model as it already exists` | 转换的输出目录已存在 | 删掉旧目录，或用 `--mlx-path` 换一个 |
| `Choose either quantize or dequantize, not both` | 同时给了量化和反量化 | 二选一 |
| `Quant predicates only support 'affine' quantization.` | 混合配方配了别的 `--q-mode` | `--q-mode` 保持 `affine` |
| `python -m mlx_lm.convert ...` 提示已弃用 | 调用方式变了 | 用 `mlx_lm.convert ...` 或 `python -m mlx_lm convert ...` |
| `Must provide at least one of --train or --test` | 微调命令什么都没指定 | 至少给一个 |
| `Requested to train N layers but the model only has M layers` | `--num-layers` 超过模型层数 | 调小，或用 `-1` |
| `Maximum number of tokens must be non-zero` | `max_tokens` 传了 0 | 传正数，不限就传 `-1` |
| 客户端连不上 `llama-server` | 默认端口是 `9931`，不是教程里的 8080 | 显式加 `--port`，并和客户端对上 |
| 下载模型报 401 或 404 | 模型是受限访问 | `huggingface-cli login` 后再下 |
| `Images must be data URLs or http(s) URLs.` | 图片 URL 的协议不对 | 改成 data URL 或 http(s) URL |
| `Only 'text' content type is supported.` | 消息里混了图片和其它类型的内容部分 | 除图片外的内容部分只留 `text` |
| 首轮几分钟没反应 | prefill 在跑，不是卡死 | 放宽流读取超时；让模型保持加载；精简系统提示 |
| Intel Mac 上极慢 | 没有 GPU 加速，只有 CPU | 换 Apple Silicon，或接受 CPU 速度 |
| 卸载 Ollama 后残留文件 | 官方命令里有两条的 `~` 在引号内，没有展开 | 去掉引号再执行那两条 |

表里「原因」一列写的是直接原因。下面按根因分成几类，讲清楚每个坑是怎么产生的。

**内存类的根因是两个上限，而它们都不报错。** 驻留上限那条警告只数权重、不数 KV cache，所以上下文一长，没警告也可能慢；`iogpu.wired_limit_mb` 设了没效果，是因为抬高驻留上限依赖的系统接口在 macOS 15 才有，低版本上 `maybe_set_recommended_wired_limit()` 拿不到旧上限，`generate.py` 里整段逻辑直接跳过；「速度掉一个量级但不报错」是因为两道门槛都是性能约束，不是正确性约束，没有任何一步会拒绝你，先查是不是过了驻留上限，再打开活动监视器看内存压力和交换。

**cache 类的根因是「不同功能的 cache 是不同的实现」。** 普通 KV cache、滚动 KV cache（`--max-kv-size`）、量化 KV cache 各是一套，功能之间并不都兼容。投机解码每轮结束要裁掉没被接受的草稿，所以要求 cache 可裁剪，而滚动 cache 的做法是覆盖旧的条目；它还要求草稿模型和主模型读同一串 token 编号，所以词表必须一致。同一个错误在两个入口的后果不一样：词表对不上，命令行直接报错停下，服务端只记一条警告继续跑，所以服务端要自己看日志。

**服务端类的根因是「限制是为了正确性」。** 吞吐上不去、请求一个一个来，是因为指定 `seed` 之后随机数状态是全局的，并批会让结果依赖请求到达的顺序，服务端只能让这类请求单独走。工具调用丢一条，是因为模型把工具调用写成一段固定格式的文本，`max_tokens` 不够就只写了一半，解析器读到半截只能丢弃。图片 URL 的协议不对、内容部分的类型不对，是因为服务端要把 http(s) 图片取回、转成 data URL 再交给处理器，除 `text` 之外的其它内容部分它不知道怎么拼进 prompt。

**转换类的根因是「有冲突就报错，不替你猜」。** `Choose either quantize or dequantize`，是一个要压缩、一个要还原，两个开关同时给了；`Quant predicates only support 'affine' quantization.`，是混合配方内部写死了 `affine` 这一种量化方式，和 `--q-mode` 给的别的格式对不上；`Cannot save to the path mlx_model`，是 `convert` 拒绝覆盖已有的目录，不让上一次的产物被悄悄冲掉。

**命令类的根因是「默认值和别处的写法对不上」。** 客户端连不上 `llama-server`，是默认端口和教程里写的不同；下载报 401 或 404，是模型设了访问限制，没登录时 Hub 就这样回应；`python -m mlx_lm.convert ...` 提示已弃用，是调用入口的写法变了；卸载 Ollama 后有残留，是 shell 不展开双引号里的 `~`，那两条命令删的是一个名字里带波浪号的、并不存在的路径；`Maximum number of tokens must be non-zero`，是 `max_tokens` 传了 0，0 不是「不限」，不限要传 `-1`。这一类的共同解法是先确认事实再动手：用 `/v1/models` 或 `/health` 看服务到底起在哪，照报错原文去查。

**环境类的根因在机器本身。** 首轮几分钟没反应，是因为 Agent 工具每次调用都带上系统提示和工具定义，prefill 要先把这一大段读完才有第一个 token，读的期间没有任何输出；Intel Mac 上极慢，是因为没有 Metal 可用，全部计算落在 CPU 上，调参数救不回来。

## 11. 决策指引

这张表是全章的选择题速查，每行一句话给答案，展开的推理在上面各节。

| 问题 | 选 | 别选 |
|---|---|---|
| 8 GB 机器 | llama.cpp，小模型，KV cache `q4_0` | 128K 上下文，大模型 |
| 交互式聊天、代码补全 | llama.cpp（Metal） | — |
| 长文生成、批量任务 | MLX | — |
| 要在 Mac 上微调、量化、写生成逻辑 | MLX（`mlx-lm`） | 只靠封装层 |
| 要精确控制 KV cache、鉴权、多模型 | `llama-server` | 图形界面工具 |
| 只想最快跑起来 | Ollama 或图形界面工具 | 自己编译 |
| 内存刚够 | 量化 KV cache，`-np 1`，缩上下文 | 开多 slot |
| 草稿模型词表不一致 | 放弃投机解码 | 硬上 |
| 同一份长文档反复提问 | 提示缓存 | 每次重算 |

读完这篇往哪走：`llama-server` 每个开关的依据和 GGUF 的量化类型，看 `./09-llama.cpp与GGUF.md`；KV cache 的精确算法和显卡机器怎么选，看 `./11-显存计算与硬件选型.md`；把本地服务接进编码工具，看 `./05-接入编码工具.md`；单机内存不够、要做多人同时用的服务端，看 `./03-vLLM生产级部署.md`；把 `mlx_lm.lora` 的数据格式和训练策略跑通，看 `./12-微调入门.md`。

## 参考来源

- mlx-lm · README：<https://github.com/ml-explore/mlx-lm>，2026-11-24
- mlx-lm · generate.py：<https://github.com/ml-explore/mlx-lm/blob/main/mlx_lm/generate.py>，2026-11-24
- mlx-lm · server.py：<https://github.com/ml-explore/mlx-lm/blob/main/mlx_lm/server.py>，2026-11-24
- mlx-lm · convert.py：<https://github.com/ml-explore/mlx-lm/blob/main/mlx_lm/convert.py>，2026-11-24
- mlx-lm · lora.py：<https://github.com/ml-explore/mlx-lm/blob/main/mlx_lm/lora.py>，2026-11-24
- Hermes 官方文档 · Run Local LLMs on Mac（文档路径 `docs/guides/local-llm-on-mac.md`；macOS 安装、KV cache 内存量级、基准、超时），2026-11-23
- Ollama 官方文档 · macOS：<https://docs.ollama.com/macos>，2026-11-23

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
