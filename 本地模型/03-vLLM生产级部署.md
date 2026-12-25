# 03 vLLM 生产级部署

> 对照本篇各官方来源核实于 2026-08-27；**2026-11-24 复核**（vLLM 官方文档 Quickstart、Engine Arguments、Server Arguments、Optimization and Tuning、Parallelism and Scaling、LoRA Adapters、Speculative Decoding、Reasoning Outputs、Metrics、KV Offloading、Quantization 各页）；工具更新较快，遇不一致以官方为准。

## 这一篇解决什么问题

当「本机自己玩」升级成「团队共享一个推理服务」，Ollama 就到站下车了。信号很好认：几个同事共用一个服务，请求开始排队；或者把模型接进编码工具，项目上下文一长，显存先报警。这时候要的不再是「能跑」，而是「能扛」。

vLLM 是当前开源世界吞吐优先的默认选择。这篇讲清楚三件事：它跟 Ollama 的分界线在哪、上生产前要算清哪几笔资源账、把它当一个正经微服务来运维需要配齐什么。

这轮复核对照的是 docs.vllm.ai 的 latest 版（页面顶部标着 developer preview），生产环境请切到稳定版 `https://docs.vllm.ai/en/stable/` 再对一遍。读过旧版的先看这张表，都是这轮改掉的漂移：

| 旧说法 | 现行口径 |
|---|---|
| Python 3.10 到 3.13 | Python 3.11 到 3.14 |
| `--gpu-memory-utilization` 默认 0.9 | CUDA / ROCm 上默认 1.0（可扩展 KV cache），其它平台与回退路径默认 0.92 |
| 优化级别默认 0，生产推荐 3 | `-O2` 是默认档，`-O3` 目前等同 `-O2` |
| 思考内容在 `reasoning_content` | 字段已改名 `reasoning`，客户端要同步改 |
| KV 缓存只能常驻显存 | 已算完的块可以下沉到 CPU 内存和二级存储，命中再搬回 |
| 量化方法名里有 `nvfp4`、`marlin` | 方法名表里没有这两个名字，NVFP4 走 `modelopt_fp4` 或在线简写 |

## Ollama 与 vLLM 的分界线

一句话：**单机低频体验选 Ollama；多用户、高并发、追求显卡利用率时换 vLLM。** 判断信号也直白——显卡空转等请求、用户排队等显卡，任一出现就该认真考虑迁移。

| 维度 | Ollama | vLLM |
|------|--------|------|
| 定位 | 本机体验优先 | 吞吐与服务化优先 |
| 擅长 | 单人低频、快速试模型 | 多用户并发、团队共享服务 |
| 心智成本 | 一条命令即用 | 要懂环境、驱动与资源账 |
| 典型位置 | 开发机 | 服务器 |

反过来也一样：如果只是自己写代码时随手问两句，Ollama 更省心，别为了用 vLLM 而用 vLLM。两者不是替代关系，完全可以共存——开发机上 Ollama 起草、本地验证，服务器里 vLLM 做正式服务，各守各的边界。

![Ollama 与 vLLM 分工对比：左桌面低频体验，右并发生产服务](../assets/ollama-vs-vllm.png)

> 图：左边一条命令试模型，右边正经微服务扛并发；中间三个升格信号任一出现，就该认真考虑迁移。

## 吞吐从哪里来

观点先行：vLLM 能扛并发，不是玄学，是把三件老道理做到极致——**显存别浪费，请求别打散，前缀别重算。**

**显存别浪费：PagedAttention。** 操作系统用分页管理内存，按需分配、碎片极小；vLLM 把同一套思路搬到显存上，把每个请求的上下文缓存切成块、按需分配。传统做法按最大长度给每个请求预留一整块连续显存，实际大多用不满，浪费掉的部分本可以多服务几个请求。

**请求别打散：连续批处理（continuous batching）。** 静态批处理要等一批请求全部做完才接下一批，先完成的干等着；连续批处理是随到随拼车——谁完成谁下车，新请求随时上车。V1 的调度规则官方写得很具体：每一轮先把待处理的 decode 请求全部排进批，再用 `max_num_batched_tokens` 剩下的预算排 prefill，一条 prefill 塞不进预算就自动切块（chunked prefill）。道理是 prefill 吃算力、decode 吃显存带宽，两者拼进同一批利用率更高，decode 也不会被一条长提示词卡住。V1 里 chunked prefill 默认尽可能启用。

**前缀别重算：prefix caching。** 相同前缀（系统提示、多轮历史、同一份长文档）只算一次。实现是哈希：每个块的哈希由父块哈希、本块 token、附加哈希（LoRA ID、多模态输入的哈希、`cache_salt`）拼出来，所以从第一个 token 起完全相同的块才命中，并且**只缓存满块**——最后一个没填满的块不进缓存。v0.11 起默认算法是 `sha256`，可以用 `--prefix-caching-hash-algo` 换：

| 取值 | 序列化方式 | 什么时候用 |
|---|---|---|
| `sha256`（默认） | Python `pickle` | 默认即可；跨 Python / vLLM 版本不保证哈希可复现 |
| `sha256_cbor` | `cbor2` | 要跨环境、跨语言得到确定性哈希时 |
| `xxhash` | `pickle` + xxHash（128 位） | 更快的非加密哈希，要装可选包 `xxhash`；官方提醒多租户环境里碰撞风险理论上更高 |
| `xxhash_cbor` | CBOR + xxHash | 可复现且快，同样要装 `xxhash` |

多租户部署再加一道保险：请求里带 `cache_salt`，它会注入第一个块的哈希，只有 salt 相同的请求才能复用彼此的 KV。官方说明它防的是计时侧信道——攻击者靠延迟差异推断别人缓存过什么。

```json
{
  "messages": [
    {"role": "system", "content": "You are a helpful assistant."},
    {"role": "user", "content": "Here is a document with details about the world series: ..."},
    {"role": "user", "content": "Who won the world series in 2020?"}
  ],
  "cache_salt": "your-cache-salt"
}
```

**混合注意力模型要单独算账。** gpt-oss、Gemma 2/3 这类模型同时有全注意力层和滑动窗口层：全注意力层给所有 token 留位置，滑动窗口层只给最近 `sliding_window_size` 个 token 留。同一个模型里不同层的「每 token KV」并不相同，套下面的公式前先看模型的 config。官方对这个机制标注了「仍在早期阶段」。

名字不用背，记住「显存不浪费、请求不打散、前缀不重算」就够。想深挖原理，官方有一篇 Paged Attention 设计文档（导航 design/paged_attention/）；连续批处理没有专门页面，机制写在 Optimization and Tuning 的 Chunked Prefill 一节。模型架构支持面上一轮核实的口径是 HuggingFace 上 200+ 种，确切清单看官方 supported models 页；除 OpenAI 兼容接口外另有 Anthropic Messages 接口，gRPC 入口以官方为准。

## 最小可用服务

前置条件官方只写了两行：Linux 操作系统，Python 3.11 到 3.14。显存要求通篇没提——不是官方疏漏，是这事没有标准答案，得按后面的三笔账自己算。macOS 现在也有路：Apple Silicon 用 vLLM-Metal 加速。

安装走官方推荐的 uv 方式：

```bash
# 1) 建独立环境并安装（官方 Quickstart 推荐方式）
uv venv --python 3.14 --seed
source .venv/bin/activate
uv pip install vllm --torch-backend=auto

# 2) 预取预编译 kernel
vllm download-kernels

# 3) 起 OpenAI 兼容服务，默认监听 http://localhost:8000，首次运行从 HuggingFace 拉权重
vllm serve Qwen/Qwen2.5-1.5B-Instruct

# 4) 另开终端验证：请求形状与 OpenAI 接口一致
curl http://localhost:8000/v1/models
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "Qwen/Qwen2.5-1.5B-Instruct", "messages": [{"role": "user", "content": "用一句话介绍你自己"}]}'
```

三处别漏。第一，`--torch-backend=auto` 让 uv 按机器上装的 CUDA 驱动版本自动选 PyTorch 的 index，要钉死某个后端就写成 `--torch-backend=cu126`（或环境变量 `UV_TORCH_BACKEND`）。第二，`vllm download-kernels` 把预编译 kernel 提前装好；不跑它，这些 kernel 要到首次启动才下载和编译，官方说法是 Hopper 及更新的卡上会多等几分钟。第三，一个 `vllm serve` 进程只托管一个模型，地址用 `--host` 和 `--port` 显式给。

> 预期效果：第四步返回一段 JSON，`choices` 里带着模型回复。任何 OpenAI SDK 改个 `base_url` 就能接。

服务起来后别只看 curl 通不通，除了确认模型加载完成，日志里还有两行是第二笔账的答案：

```text
INFO 07-23 13:56:04 [kv_cache_utils.py:775] GPU KV cache size: 643,232 tokens
INFO 07-23 13:56:04 [kv_cache_utils.py:779] Maximum concurrency for 40,960 tokens per request: 15.70x
```

第一行是 KV cache 池一共能放多少 token，第二行是「每个请求都用满 `max_model_len`（这里是 40,960）时能并发几个」。这两个数低于你的吞吐要求，就加卡。

不想建环境：`uv run --with vllm vllm --help`，不留下任何永久环境。参数多起来以后别堆命令行，写进 YAML：

```yaml
# config.yaml：键名用参数的长形式
model: meta-llama/Llama-3.1-8B-Instruct
host: "127.0.0.1"
port: 8000
uvicorn-log-level: "info"
```

```bash
vllm serve --config config.yaml
```

优先级是「命令行 > 配置文件 > 默认值」：`vllm serve SOME_MODEL --config config.yaml` 里命令行给的 `SOME_MODEL` 会盖掉文件里的 `model`。JSON 类参数除了整段传，还能用点号拆开传，列表用 `+` 追加：`--json-arg.key1 value1 --json-arg.key4+ value3`。

生产上更常见的 Docker 路线（2026-08-27 核实的官方示例，本轮资料未含该页）：

```bash
docker run --runtime nvidia --gpus all \
  -v ~/.cache/huggingface:/root/.cache/huggingface \
  --env "HF_TOKEN=$HF_TOKEN" -p 8000:8000 --ipc=host \
  vllm/vllm-openai:latest --model Qwen/Qwen3-0.6B
```

> 预期效果：容器内拉起一个 0.6B 模型的 OpenAI 兼容服务，宿主机 8000 端口直接可访问。

不是 NVIDIA 的卡也有路：

| 硬件 | 路线 | 要点 |
|---|---|---|
| AMD ROCm | `uv pip install vllm --extra-index-url https://wheels.vllm.ai/rocm/` | 目前支持 Python 3.14、ROCm 7.0、`glibc >= 2.35`；nightly 镜像 `vllm/vllm-openai-rocm:nightly` |
| Intel GPU | XPU 后端 | 官方 Docker 镜像自 v0.26.0 起随版本发布，nightly 为 `vllm/vllm-openai-xpu:nightly`；预编译 wheel 官方说法是「即将提供」 |
| Google TPU | `uv pip install vllm-tpu` | 独立的包 |
| 昇腾 NPU | vLLM Ascend 插件 | 社区维护的硬件插件，依赖 NPU 型号与 CANN 版本 |
| Apple Silicon | vLLM-Metal | 计算后端是 MLX 而不是 PyTorch，要用 MLX 优化过的模型（HF 上的 `mlx-community`） |

NVIDIA 侧的 CUDA 与驱动版本对齐（2026-08-27 核实的口径，以官方 GPU 安装页为准）：卡的算力门槛 7.5 及以上；预编译二进制对应 CUDA 12.9，另有 12.8 与 13.0 变体；Blackwell（B200 / GB200）最低要 CUDA 12.8；CUDA 13 要求 R580 及更新的驱动；宿主驱动偏老（R535 / R570）可设 `VLLM_ENABLE_CUDA_COMPATIBILITY=1` 走兼容模式。**上生产前先对一遍驱动版本，能省掉大半「服务起不来」的排查时间。**

离线批处理走 `LLM` 类，不经过 HTTP：

```python
from vllm import LLM, SamplingParams

llm = LLM(model="Qwen/Qwen2.5-1.5B-Instruct")
outputs = llm.chat(
    [[{"role": "user", "content": "用一句话介绍你自己"}]],
    SamplingParams(temperature=0.8, top_p=0.95),
)
print(outputs[0].outputs[0].text)
```

这一步最容易漏两件事。其一，`llm.generate` **不会**自动套 chat template，Instruct 模型直接喂裸文本会答非所问——要么先用 tokenizer 的 `apply_chat_template` 转一道，要么就像上面用 `llm.chat` 传消息列表。其二，只要模型仓库里有 `generation_config.json`，vLLM 默认就用模型作者推荐的采样参数；想改用 vLLM 自己的默认值，离线传 `generation_config="vllm"`，在线传 `--generation-config vllm`。模型在 ModelScope 而不在 HuggingFace，设 `VLLM_USE_MODELSCOPE=True`。

## 资源三笔账

生产部署的核心前置不是装，是算账。三笔账算清，买多大卡、扛多少并发才有底。先给总览：

| 账目 | 是什么 | 怎么变 | 主导因素 |
|------|--------|--------|----------|
| 第一笔 权重 | 模型本身占的显存 | 固定不变 | 参数量 × 数值精度 |
| 第二笔 KV 缓存 | 每个进行中请求的「上下文现场」 | 随并发与上下文线性涨 | 并发数 × 上下文长度 |
| 第三笔 余量 | 峰值、长尾与框架开销 | 弹性缓冲 | 业务波动 |

**第一笔：模型权重——固定成本。** 口头公式：显存 ≈ 参数量 × 每参数字节数。FP16 / BF16 每参数 2 字节，INT8 砍半，INT4 再砍半。代入示意：7B 模型 FP16 约 7 × 2 = 14 GB。这笔账固定，跟有多少人用没关系。量化后别按名义位数算：scale 也要占地方，带 b bit 元素、每 g 个元素共享一个 s bit scale 的格式，每参数约 `b + s / g` bit——官方给的数是 MXFP4 约 4.25、NVFP4 约 4.5（各格式的细账见 [06 量化与推理引擎横评](./06-量化与推理引擎横评.md)）。

**第二笔：KV 缓存——随并发线性涨的主力变量。** 每个进行中的请求都攥着一份「上下文现场」：已经算过的每个 token 的 key / value 向量都留着，生成下一个词直接复用，不用重算。请求越多、上下文越长，这块涨得越快。

做过 Spring Boot 的对这种东西应该有肌肉记忆：每个登录用户一份会话状态堆在服务端内存里，在线人数一涨堆内存线性涨，压垮服务的往往不是业务代码，是会话堆积。**KV 缓存就是大模型世界的会话内存**——这是 Java 老兵看它一眼就懂的原因。

但它比 HttpSession 挑地方：Java 会话放不下，序列化进 Redis 就行；KV 缓存参与计算时必须在显存里。旧版说它「没有挪去 Redis 这个选项」，这轮要修正：已经算完的块可以下沉到 CPU 内存甚至文件系统，命中后再搬回显存（见下一节 KV 卸载）。能挪的是「存」，不能挪的是「算」。

**第二笔的公式，按 config.json 算。** 旧版的示意按「层数 × 每层维度」估，默认每个注意力头都各存一份 K / V。不少主流模型用 GQA（分组查询注意力），K / V 的头数远少于查询头数，照旧公式会高估好几倍。正确的拆法：

```text
每 token KV 字节数 = 2 × num_hidden_layers × num_key_value_heads × head_dim × 每元素字节数
                  └ K、V 各一份 ┘└──── 层数 ────┘└──── K/V 头数 ────┘└─ 每头维度 ─┘
总 KV ≈ 并发数 × 单请求上下文长度 × 每 token KV 字节数
```

以 `meta-llama/Llama-3.1-8B-Instruct` 为例（结构数值是示例，字段名和数值都以你模型仓库的 `config.json` 为准）：

| config.json 字段 | 示例值 | 进了哪个因子 |
|---|---|---|
| `num_hidden_layers` | 32 | 层数 |
| `num_key_value_heads` | 8 | 每层 K / V 头数 |
| `head_dim` | 128 | 每头维度（没写这个字段的模型按 `hidden_size` 除以 `num_attention_heads` 算） |
| 权重精度 | BF16 | 每元素 2 字节 |

代入：

- 每 token ≈ 2 × 32 × 8 × 128 × 2 字节 = 131072 字节 = 128 KiB
- 单个 4K 上下文请求 ≈ 128 KiB × 4096 = 512 MiB
- 32 路并发全部打满 4K ≈ 16 GiB；单路打满 32K ≈ 4 GiB
- 对照：如果它是 32 个头的 MHA，每 token 是 512 KiB，GQA 把 KV 账砍到了四分之一

再往下推一步就是选卡：8B 权重 BF16 约 16 GB，24 GB 的卡装完权重后假设还剩 6 GiB 给 KV，KV 池约 4.9 万 token（6 × 1024 × 1024 ÷ 128 KiB）——按 4K 一路算是 12 路，按 8K 一路只剩 6 路。启动日志里那两行 `GPU KV cache size` 与 `Maximum concurrency` 做的就是这道算术：算例用来定方向，日志用来定数。

（以上是示意演算，非实测。）结论很直白：**扩容的主力变量是「并发数 × 上下文长度」，不是模型大小。** 长上下文业务比短对话费卡得多，账要分开算。

**第三笔：余量——留给峰值的。** 权重是死的，KV 是活的，峰值并发、长尾长请求、推理框架自身开销都落在这格里。容量规划上常见做法是按第二笔账的峰值再留两三成余量（经验值，非官方数字），最终以压测校准。flag 层面这轮不用手算了：CUDA / ROCm 上 vLLM 在 CUDA graph 捕获和 warmup 之后实测空闲显存，把量到的临时开销加安全边距留下，其余才划给 KV cache（官方叫可扩展 KV cache，`--enable-extensible-kv-cache`）。所以 `--gpu-memory-utilization` 默认是 1.0，官方的建议是「别设，除非要留余地」——显式值是整个实例的硬上限，低于 1.0 的部分直接从 KV cache 里扣。

多数翻车都出在只算第一笔：卡装得下模型，装不下三十二个人同时问长问题。

### 放不下之后：按便宜的先来

| 顺序 | 出路 | 动哪个参数 | 代价 |
|---|---|---|---|
| 1 | 砍上下文上限 | `--max-model-len`，按业务 P95 加余量给 | 超过上限的长请求没法正常服务 |
| 2 | 压 KV 缓存 | `--kv-cache-dtype fp8` | KV 账约省一半；精度影响独立于权重量化，要单独评测 |
| 3 | 压权重 | `--quantization`，见下文量化一节 | 第一笔账砍半或砍到四分之一，要过评测集 |
| 4 | 卡住并发 | `--max-num-seqs`、`--max-num-batched-tokens` | 同批请求变少，排队变长 |
| 5 | 加卡 | `--tensor-parallel-size` 等，见下节 | 花钱，还有通信开销 |
| 兜底 | 权重挪内存 | `--cpu-offload-gb N` † | 每次前向都要 CPU 到 GPU 搬数据，吞吐明显下降；救急可以，常态不推荐 |

`--max-model-len` 还接受 `-1` 或 `auto`：引擎自己挑显存装得下的最大长度。它挑的是「装得下」，不是「业务用得到」，定容量还是自己给数。

带 † 的默认值与口径沿用 2026-08-27、2026-11-17 两轮核实，本轮资料页没覆盖到，动手前以官方 Engine Arguments 页为准。下文同。

### KV 卸载：把「挪出去存」这个选项补上

`OffloadingConnector` 是 prefix caching 的延伸：请求算完的 KV 块顺手拷到更大但更慢的层（CPU 内存，可再加二级存储），下次命中再按需搬回 GPU。GPU 与 CPU 之间的传输走 DMA（`cudaMemcpyAsync`），和模型计算异步并行，CPU 与 GPU 核心的额外开销很小。目前只支持 CUDA、ROCm、XPU。

单层（只卸载到 CPU 内存）：

```bash
vllm serve <model> \
  --kv-transfer-config '{
    "kv_connector": "OffloadingConnector",
    "kv_role": "kv_both",
    "kv_connector_extra_config": {
      "block_size": 64,
      "cpu_bytes_to_use": 1000000000
    }
  }'
```

多层（CPU 主层加文件系统二级层）：

```bash
vllm serve <model> \
  --kv-transfer-config '{
    "kv_connector": "OffloadingConnector",
    "kv_role": "kv_both",
    "kv_connector_extra_config": {
      "spec_name": "TieringOffloadingSpec",
      "cpu_bytes_to_use": 10737418240,
      "block_size": 16,
      "eviction_policy": "lru",
      "secondary_tiers": [
        {"type": "fs", "root_dir": "/mnt/kv_cache", "n_read_threads": 32, "n_write_threads": 16}
      ]
    }
  }'
```

`kv_connector_extra_config` 里最常动的字段：

| 字段 | 默认 | 含义 |
|---|---|---|
| `spec_name` | `CPUOffloadingSpec` | 设成 `TieringOffloadingSpec` 开多层 |
| `cpu_bytes_to_use` | 必填 | 所有 worker 加起来给 CPU 层预留的宿主内存字节数，不是每个 worker 各一份 |
| `block_size` | 等于 GPU 块大小 | 一个卸载块含多少 token，必须是 GPU 块大小的整数倍 |
| `blocks_per_chunk` | `1` | 按「多少个 GPU 块」定义卸载块，和 `block_size` 互斥 |
| `eviction_policy` | `lru` | CPU 层淘汰策略，内置 `lru` / `arc` |
| `offload_prompt_only` | `true` | 只卸载 prefill 的块，decode 产生的块跳过 |

只有 CPU 主层能直接访问 GPU，二级层的数据都要经 CPU 中转。单请求还能控制从卸载层加载多少 token：请求体带 `"kv_transfer_params": {"max_load_tokens": 0}` 就关掉这个请求的外部加载（官方标注为实验性）。

| 情况 | 用不用 |
|---|---|
| 显存里的 KV 池装不下工作集，但同一批长文档、多轮历史会被反复问到 | 用。GPU 池只留热点，其余下沉 |
| GPU KV 池本来就够 | 别用，白占宿主内存还多一跳 |
| worker 跨多个节点的引擎想用二级层 | 不支持，启动就失败 |

## 多卡并行：TP / PP / DP / EP 四把刀

模型放不进一张卡，或吞吐要横向扩，就要切。四种策略：

| 策略 | 参数 | 切什么 | 直觉 | 什么时候用 |
|---|---|---|---|---|
| **张量并行 TP** | `--tensor-parallel-size`（默认 1） | 把每层权重矩阵切成 N 份，各卡算一片再通信汇总 | 一件事 N 人分工干 | 默认首选：模型单卡放不下；或单卡放得下但想给 KV cache 腾地方 |
| **流水线并行 PP** | `--pipeline-parallel-size`（默认 1） | 把层切成 N 段，各卡管一段，请求像流水线穿过 | N 道工序接力 | TP 切到头还要往下分、要跨节点、卡数不整除模型、卡间没有 NVLink |
| **数据并行 DP** | `--data-parallel-size`（默认 1） | 不切模型，起 N 个副本各接各的请求 | N 个窗口各自营业 | 模型单卡放得下，只是请求量扛不住 |
| **专家并行 EP** | `--enable-expert-parallel`（默认 False） | MoE 模型按专家分组放卡，专家层用它代替 TP | 专科医生分诊 | MoE 模型，并行度跟随 TP |

官方的选型顺序只有三条：模型单卡放得下，别折腾分布式；单机多卡放得下，用 TP（4 卡机就 `--tensor-parallel-size 4`）；单机放不下，TP 加 PP——TP 取每节点卡数，PP 取节点数。两个边界情况值得记住：卡数不整除模型时，PP 按层切、支持不均匀切分，此时设 `--tensor-parallel-size 1`、PP 取卡数；节点内没有 NVLink（官方举的例子是 L40S），用 PP 比 TP 吞吐更高、通信更少。

三条组合纪律：

1. **TP 优先、PP 兜底、DP 扩量。** 加 TP 能给每张卡腾出更多 KV cache 空间，但会引入同步开销；加 PP 能降低每卡的权重占用，但可能带来延迟惩罚。
2. **默认后端：跨节点 Ray，单节点 Python `multiprocessing`。** 用 `--distributed-executor-backend` 显式指定 `mp` 或 `ray`。Ray 是可选依赖，用前 `pip install ray`。跨节点也可以不走 Ray：每个节点各起一个进程，用 `--nnodes N --node-rank i --master-addr <HEAD_NODE_IP>` 拼起来，非首节点加 `--headless`。
3. **MoE 的并行度看乘积。** DP 可以和其它并行组合，MoE 层按 TP 与 DP 的乘积切分；EP 的并行度等于 TP。大规模 MoE 官方支持「注意力走 DP、MoE 层走 EP 或 TP」的组合。

两卡跑 72B 的完整实例（权重 AWQ 4bit 约 40 GB，2 张 80G 卡装得下并留大块 KV 余量）：

```bash
vllm serve Qwen/Qwen2.5-72B-Instruct-AWQ \
  --tensor-parallel-size 2 \
  --dtype half \
  --max-model-len 32768 \
  --served-model-name qwen72b \
  --port 8000
# 预期效果：两张卡各加载一半权重（nvidia-smi 可见），OpenAI 请求打 --served-model-name 的名字
```

`--quantization` 不用给——这个仓库的量化配置写在模型 config 里，引擎自己会读；AWQ 权重官方建议配 `--dtype half`；`--gpu-memory-utilization` 也别给，理由见上一节。

跨节点部署的三条硬经验，都出自官方 Parallelism and Scaling 页：

- **网络是 TP 的命门。** TP 需要高速节点间通信，最好是 InfiniBand；容器要追加 `--privileged -e NCCL_IB_HCA=mlx5` 这类参数，具体问系统管理员。确认办法：`NCCL_DEBUG=TRACE vllm serve ...`，日志里出现 `[send] via NET/IB/GDRDMA` 说明走的是 InfiniBand 加 GPUDirect RDMA（高效）；出现 `[send] via NET/Socket` 说明走的是裸 TCP socket，对跨节点 TP 来说不够快。
- **GPUDirect RDMA 要给容器权限。** 容器加 `IPC_LOCK` 能力锁住内存页，并挂载 `/dev/shm` 供进程间通信：

  ```bash
  docker run --gpus all \
      --ipc=host \
      --shm-size=16G \
      -v /dev/shm:/dev/shm \
      vllm/vllm-openai
  ```

- **集群别裸奔在公网。** `VLLM_HOST_IP` 要设到私网段：这条链路上的流量不加密，端点交换的数据格式在攻击者拿到网络访问权后可以被用来执行任意代码。官方的 `examples/ray_serving/run_cluster.sh` 是前台脚本，开着它的 shell 一关，集群就没了；节点齐不齐用 `ray status` 和 `ray list nodes` 确认。模型提前下到每个节点的相同路径（或放共享文件系统），别让 N 个节点启动时各拉一遍。

决策顺序总结成一句话：**先砍长度、再上量化、最后切卡**——每一步都比下一步便宜，能不动 GPU 拓扑就别动。

## 核心启动参数全表

离线推理时这些是 `LLM` 类的参数，在线服务时是 `vllm serve` 的参数，名字一致。不带 † 的为本轮对照官方各文档页核实。

| 组 | 参数 | 默认 | 取值 | 何时动它 |
|---|---|---|---|---|
| 模型 | `--model` | `Qwen/Qwen3-0.6B` | HF 仓库名或本地路径 | 必给。未设 `--served-model-name` 时它也是指标里的 `model_name` 标签 |
| 模型 | `--revision` | 仓库默认版本 | 分支名、tag 或 commit id | 生产上把模型钉死到具体版本 |
| 模型 | `--dtype` | `auto` | `auto` / `bfloat16` / `float16`（即 `half`）/ `float32`（即 `float`） | `auto` 对 BF16 模型用 BF16，其余用 FP16；AWQ 权重官方推荐 `half` |
| 模型 | `--seed` | `0` | 0 到 2 的 32 次方减 1 | 要可复现时设。全局种子必须统一，否则各 TP worker 采出的 token 不一致 |
| 模型 | `--trust-remote-code` | `False` | 开关 | 模型仓库带自定义代码时才开 |
| 容量 | `--max-model-len` | 从模型 config 推导 | 整数，或 `32k` 这类写法（`1k` 是 1000，`1K` 是 1024）；`-1` / `auto` | KV 账的总闸，按业务 P95 砍 |
| 容量 | `--gpu-memory-utilization` | CUDA / ROCm 上 1.0，其它 0.92 | 0 到 1 | 默认不设；只给引擎量不到的显存留地时才下调 |
| 容量 | `--kv-cache-dtype` | `auto` | `auto` / `fp8` / `fp8_e4m3` / `fp8_e5m2` | KV cache 压到 FP8 |
| 容量 | `--kv-cache-dtype-skip-layers` | 无 | 层序号或层类型名 | 敏感层保持原精度 |
| 容量 | `--kv-transfer-config` | 无 | JSON：`kv_connector` / `kv_role` / `kv_connector_extra_config` | KV 卸载、PD 分离 |
| 容量 | `--cpu-offload-gb` † | 0 | GB 数 | 权重挪到内存，救急 |
| 容量 | `--swap-space` † | 4（GiB / GPU） | GiB 数 | V1 默认抢占模式是重算不是换出，一般不动 |
| 容量 | `--block-size` † | 引擎决定 | 8 / 16 / 32 / 64 / 128，CUDA 上限 32 | 一般不动 |
| 并行 | `--tensor-parallel-size` | 1 | 整数 | 单卡放不下，或要给 KV cache 腾地方 |
| 并行 | `--pipeline-parallel-size` | 1 | 整数 | TP 切到头、跨节点、卡数不整除、无 NVLink |
| 并行 | `--data-parallel-size` | 1 | 整数 | 模型放得下，请求量扛不住 |
| 并行 | `--enable-expert-parallel` | `False` | 开关 | MoE 模型 |
| 并行 | `--distributed-executor-backend` | 单节点 `mp`，跨节点 `ray` | `mp` / `ray` | 显式指定执行后端 |
| 并行 | `--nnodes` / `--node-rank` / `--master-addr` / `--headless` | 单节点 | 整数 / 整数 / IP / 开关 | 跨节点且不走 Ray 时按节点填 |
| 调度 | `--max-num-seqs` † | 按上下文定 | 整数 | 并发闸门。KV 不够、频繁抢占时先降它 |
| 调度 | `--max-num-batched-tokens` † | 按上下文定 | 整数 | TTFT 与 ITL 的跷跷板 |
| 调度 | `--enable-chunked-prefill` | V1 尽可能启用 | 开关 | 保持默认；关掉后上一项必须大于 `--max-model-len` |
| 调度 | `--disable-log-stats` | `False` | 开关 | 保持默认，日志里才有统计与累计抢占数 |
| 缓存 | `--enable-prefix-caching` † | V1 默认启用 | 开关 | 多轮、共享系统提示的场景别关 |
| 缓存 | `--prefix-caching-hash-algo` | `sha256` | `sha256` / `sha256_cbor` / `xxhash` / `xxhash_cbor` | 跨环境要确定性哈希用 `sha256_cbor` |
| 性能 | `-O0` / `-O1` / `-O2` / `-O3` | `-O2` | 优化级别 | 见调优一节 |
| 性能 | `--enforce-eager` | `False` | 开关 | 同时关掉 `torch.compile` 与 CUDA graph，开发排障用 |
| 性能 | `--kv-cache-memory` | 不设 | 字节数 | 跳过启动时的显存探测，见调优一节 |
| 精度 | `--quantization`（`-q`） | `None`，读模型 config 的 `quantization_config` | 方法名或在线简写 | 现成量化权重不用给，在线量化才给 |
| 精度 | `--quantization-config` | 无 | JSON | 按层类型（`linear`、`moe`）指定 `weight` / `activation` 格式 |
| 服务 | `--host` / `--port` | `localhost` / `8000` | 地址 / 端口 | 显式声明监听范围 |
| 服务 | `--api-key`（或环境变量 `VLLM_API_KEY`） | 无 | 一个或多个 key | 多个 key 任一通过即可，用于轮换 |
| 服务 | `--served-model-name` † | 等于 `--model` | 字符串 | API 里暴露的名字 |
| 服务 | `--generation-config` | 读模型仓库的 `generation_config.json` | `vllm` 表示改用 vLLM 默认采样参数 | 采样结果与模型官方示例对不上时查它 |
| 服务 | `--config` | 无 | YAML 文件路径 | 参数入文件，随代码入库 |
| 服务 | `--api-server-count` | 单进程 | 整数 | 大于 1 进多进程指标模式，Python / 进程级指标不可用 |
| 服务 | `--max-logprobs` | `20` | 整数，`-1` 为不设上限 | 不设上限时返回量是输出长度乘词表大小，可能 OOM |
| 功能 | `--enable-lora` + `--lora-modules` | 关 | `name=path` 或 JSON | 多 LoRA 服务 |
| 功能 | `--speculative-config` | 无 | JSON | 投机解码 |
| 功能 | `--reasoning-parser` | 无 | 解析器名 | 推理模型 |
| 功能 | `--default-chat-template-kwargs` / `--reasoning-effort-map` | 无 | JSON | 服务端统一定思考开关、改写推理强度 |
| 功能 | `--guided-decoding-backend` † | `auto` | `outlines` / `lm-format-enforcer` / `xgrammar` | 约束解码后端，现行参数以官方 Structured Outputs 页为准 |
| 功能 | `--allowed-local-media-path` / `--allowed-media-domains` | 空 / 不限 | 目录 / 域名 | 多模态输入的安全闸 |
| 其它 | `--shutdown-timeout` / `--aggregate-engine-logging` | 0 / `False` | 秒 / 开关 | 关机等待时间；DP 多引擎时打聚合统计 |

## 调优：编译级别、启动速度、调度

### 编译级别：默认 `-O2`，不用动

vLLM 用 `-O0` 到 `-O3` 四个级别让你在启动时间和性能之间换：

| 级别 | 做什么 | 启动 | 稳态性能 |
|---|---|---|---|
| `-O0` | 不做优化 | 最快 | 最低 |
| `-O1` | 简单编译、快速融合、分段式（PIECEWISE）CUDA graph | 快 | 中 |
| `-O2`（默认） | 更多编译范围与融合，整体加分段式（FULL_AND_PIECEWISE）CUDA graph | 慢 | 高 |
| `-O3` | 目前等同 `-O2` | 同 `-O2` | 官方说明将来可能加入更耗时的优化 |

同一组「模型 + 配置 + 硬件」反复启动时，有三个加速开关：

1. **复用编译缓存。** `torch.compile` 的产物存在 `VLLM_CACHE_ROOT`（默认 `~/.cache/vllm`），这个目录可以拷到别的机器，也可以烘进容器镜像。设 `VLLM_FORCE_AOT_LOAD=1` 后缓存没命中会直接报错，而不是静默重编译。模型、配置、相关的 `VLLM_*` 环境变量、torch 构建、GPU 型号任一变化都会让缓存失效。
2. **跳过显存探测：`--kv-cache-memory`。** 启动日志会打印一个能复现当前分配的精确值，下次启动带回去，就省掉显存探测和 CUDA graph 显存估算。它有代价：KV cache 按给定值定死，给保守了会压低批并发和吞吐，给乐观了会在分配时失败；这个值只对同一块 GPU、同样的初始空闲显存有效，换了硬件或同卡多了邻居之后 OOM，就把它去掉重新探测。在 CUDA 和 ROCm 上它还会关掉可扩展 KV cache。
3. **`--enforce-eager`。** 同时跳过编译和 CUDA graph 捕获，启动最快，代价是稳态 decode 性能。适合开发循环，也适合量一下启动时间里有多少花在编译和捕获上。它等价于 `-cc.mode=none -cc.cudagraph_mode=none`。

### 调度：`max_num_batched_tokens` 是一块跷跷板

| 取值 | 偏向 | 原因 |
|---|---|---|
| 小（官方举例 2048） | token 间延迟（ITL）更稳 | 每轮排进的 prefill 少，decode 不被拖慢 |
| 大 | 首 token 延迟（TTFT）更好 | 一轮能处理更多 prefill token |
| 吞吐优先 | 官方建议大于 8192，尤其是大卡上跑小模型 | 批打得满 |
| 等于 `max_model_len` | 约等于 V0 的默认调度策略 | 区别是仍然 decode 优先 |

离线写法：`LLM(model="meta-llama/Llama-3.1-8B-Instruct", max_num_batched_tokens=16384)`。关掉 chunked prefill 时有一条硬约束：`max_num_batched_tokens` 必须大于 `max_model_len`，否则服务可能在启动时崩。

### 抢占：KV 不够时引擎的自保

自回归生成的过程中，KV cache 可能不够同时放下批里所有请求，这时引擎会抢占一部分请求，把它们的 KV 让出来，等有空间了再重算。日志长这样：

```text
WARNING 05-09 00:49:33 scheduler.py:1057 Sequence group 0 is preempted by PreemptionMode.RECOMPUTE mode because there is not enough KV cache space. This can affect the end-to-end performance. Increase gpu_memory_utilization or tensor_parallel_size to provide more KV cache memory. total_cumulative_preemption_cnt=1
```

机制保证了服务不崩，但抢占加重算会伤端到端延迟。频繁看到就按下面排查。V1 的默认抢占模式是 RECOMPUTE 而不是 SWAP，官方说法是重算在 V1 架构里开销更低：

| 动作 | 参数 | 注意 |
|---|---|---|
| 给 KV cache 更多显存 | `--gpu-memory-utilization` 不设或调大 | 可扩展 KV cache 下默认已是 1.0 |
| 减少同批并发 | 降 `--max-num-seqs` 或 `--max-num-batched-tokens` | 直接减少 KV 需求，最先试 |
| 加 TP | `--tensor-parallel-size` | 权重分摊到多卡，每卡留给 KV 的更多；同步开销会涨 |
| 加 PP | `--pipeline-parallel-size` | 每卡权重占用下降；有延迟惩罚 |

抢占次数可以进 Prometheus 指标；`--disable-log-stats` 保持默认的 `False`，日志里也会有累计抢占数。

## 投机解码与多 LoRA：两个生产力附加件

**投机解码（speculative decoding）。** 小模型（draft）先猜 K 个 token，大模型（target）一次前向把 K 个一起验证——猜对的部分直接采纳，猜错才回退。解码从「逐 token 串行」变成「一批批验证」，所以官方给的定位很明确：**在中低 QPS、受显存带宽限制的负载下降低 token 间延迟**。

vLLM 现在的方法不止一种，官方的定性对照：

| 方法 | 低 QPS（延迟优先） | 高 QPS（吞吐优先） | 备注 |
|---|---|---|---|
| EAGLE | 高收益 | 中到高 | 通用的模型法里最强 |
| MTP | 高收益 | 中到高 | target 模型原生支持 MTP 时最佳 |
| Draft model | 高收益 | 中 | 需要单独的 draft 模型 |
| N-gram | 低到中 | 中 | 轻量，开起来最容易 |
| Suffix decoding | 低到中 | 中 | 不要额外 draft 模型，还会匹配历史回复 |
| Dynamic Speculative Decoding | 高收益 | 高于基础方法 | RL 或 QPS 波动大的负载 |
| Adaptive Verification | 高收益 | 高于基础方法 | 按预估接受率给每个请求定验证长度 |

模型类方法（EAGLE、MTP、draft model）降延迟最狠；n-gram、suffix 这类轻量方法提速有限，但高峰期不增加负载。真实收益取决于模型家族、流量形态、硬件和采样设置，官方给了离线基准脚本 `examples/features/speculative_decoding/spec_decode_offline.py` 供复现。

统一入口是 `--speculative-config`，值是一个 JSON：

```bash
# 独立 draft 模型
vllm serve <target-model> \
  --speculative-config '{
    "method": "draft_model",
    "model": "<draft-model>",
    "num_speculative_tokens": 5
  }'
```

离线写法是 `LLM(..., speculative_config={...})`，键名相同。常用键：

| 键 | 含义 |
|---|---|
| `method` | 方法名，如 `draft_model`；EAGLE、n-gram 等各自的取值以官方各方法子页为准 |
| `model` | draft 模型，不需要 draft 的方法可省 |
| `num_speculative_tokens` | 每轮猜几个 token |
| `draft_sample_method` | draft 的采样方式，默认 `greedy`，可设 `probabilistic` |
| `enable_adaptive_verification` | 设 `true` 开自适应验证 |

什么时候别用：draft 与 target 不匹配时接受率低，验证的算力白花（经验法则：两者要共享词表，最省事的是同系列的大小杯）；卡已经被大批量 decode 喂饱的高 QPS 场景，收益要打折，先量后上。

**多 LoRA 服务。** 一个基模加 N 个轻量适配器，按请求路由，显存远小于 N 个完整模型。适配器只对实现了 `SupportsLoRA` 的模型可用，按请求加载的额外开销很小。在线服务的最小配置：

```bash
vllm serve meta-llama/Llama-3.2-3B-Instruct \
    --enable-lora \
    --lora-modules sql-lora=<你的适配器路径>
```

请求时把适配器名当模型名用：

```bash
curl http://localhost:8000/v1/completions \
    -H "Content-Type: application/json" \
    -d '{"model": "sql-lora", "prompt": "San Francisco is a", "max_tokens": 7, "temperature": 0}'
```

`curl localhost:8000/v1/models` 能看到基模和适配器并列。同一批里适配器请求可以和基模请求并行，也能和别的适配器请求并行——前提是 `max_loras` 给够。`max_loras`、`max_lora_rank`、`max_cpu_loras` 三个参数服务端都接受，对所有后续请求生效（默认值 †：`max_loras` 1、`max_lora_rank` 16）。`--lora-modules` 还能写 JSON，多带一个 `base_model_name`：`'{"name": "sql-lora", "path": "<路径>", "base_model_name": "meta-llama/Llama-3.2-3B-Instruct"}'`。

**运行时热插拔，生产慎开。** 设 `VLLM_ALLOW_RUNTIME_LORA_UPDATING=True` 后，可以用 `POST /v1/load_lora_adapter`（请求体带 `lora_name`、`lora_path`）和 `POST /v1/unload_lora_adapter` 动态增删；请求体加 `"load_inplace": true` 可以用同名新权重原地替换。官方对它的定性是「有安全风险，除非是隔离的、完全可信的环境，否则不要在生产用」。同类还有 `LoRAResolver` 插件：请求里出现没加载过的适配器名时，自动去本地目录或 HF 仓库拉，同样要先开上面那个环境变量，其中远程下载那条路官方明说不安全、不面向生产。微调多风格、多租户场景这是标准解，适配器怎么练见 [12 微调入门](./12-微调入门.md)。

## 推理模型：思考内容怎么取

DeepSeek R1 这类推理模型的输出分两段：推理过程和最终结论。开了推理解析器后，响应里会多一个 `reasoning` 字段装推理步骤，`content` 只装结论。

```bash
vllm serve deepseek-ai/DeepSeek-R1-Distill-Qwen-1.5B \
    --reasoning-parser deepseek_r1
```

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:8000/v1", api_key="EMPTY")
model = client.models.list().data[0].id
response = client.chat.completions.create(
    model=model,
    messages=[{"role": "user", "content": "9.11 and 9.8, which is greater?"}],
)
print("reasoning:", response.choices[0].message.reasoning)
print("content:", response.choices[0].message.content)
```

> 预期效果：`reasoning` 是一段比较过程，`content` 是最终答案。

**升级后读不到思考内容，先查字段名。** `reasoning` 以前叫 `reasoning_content`，客户端不改，会静默读到空的 `reasoning_content`，哪怕 `reasoning` 里明明有内容。流式输出里它在 `delta.reasoning`；OpenAI Python 客户端没有正式支持这个属性，用 `getattr(chunk.choices[0].delta, "reasoning", None)` 取，先判空再访问。

解析器按模型选，常用的几行（全表见官方 Reasoning Outputs 页）：

| 模型系列 | `--reasoning-parser` | 默认是否思考 | 怎么开关（`chat_template_kwargs`） | 工具调用 |
|---|---|---|---|---|
| Qwen3 系列 | `qwen3` | 开 | `enable_thinking=False` 关 | 支持 |
| DeepSeek R1 系列 | `deepseek_r1` | 文档未给开关 | 以官方为准 | 不支持 |
| QwQ-32B | `deepseek_r1` | 文档未给开关 | 以官方为准 | 支持 |
| DeepSeek-V3.1 | `deepseek_v3` | 关 | `thinking=True` 开 | 非思考模式下支持 |
| GLM-4.5 系列 | `glm45` | 文档未给开关 | 以官方为准 | 支持 |
| IBM Granite 3.2 | `granite` | 关 | `thinking=True` 开 | 不支持 |
| IBM Granite 4.2 | `granite_thinking_parser` | 开 | `enable_thinking=False` 关 | 支持 |
| Gemma 4 系列 | `gemma4` | 关 | `enable_thinking=True` 开，或设 `reasoning_effort` | 支持 |
| MiniMax-M2 | `minimax_m2_append_think` | 文档未给开关 | 以官方为准 | 支持 |

除了 Granite 3.2，这些解析器都支持 `json` 与 `regex` 两种结构化输出。

**思考开关可以在服务端统一定。** `--default-chat-template-kwargs` 给所有请求一个默认值，不用每个客户端自己带：

```bash
# Qwen3 默认开思考，服务端统一关掉
vllm serve Qwen/Qwen3-8B \
    --reasoning-parser qwen3 \
    --default-chat-template-kwargs '{"enable_thinking": false}'

# Granite 3.2 默认关思考，服务端统一打开
vllm serve ibm-granite/granite-3.2-2b-instruct \
    --reasoning-parser granite \
    --default-chat-template-kwargs '{"thinking": true}'
```

请求级的 `chat_template_kwargs` 永远压过服务端默认值：服务端关了思考，某个请求照样可以用 `extra_body={"chat_template_kwargs": {"enable_thinking": True}}` 单独打开。

**客户端发来的推理强度模型不认，用 `--reasoning-effort-map` 改写。** 不同 chat template 认的 `reasoning_effort` 不一样，有的遇到不认识的值会静默退到另一档。比如模板只认 `low`、`high`、`max`：

```bash
vllm serve <model> \
    --reasoning-effort-map '{"minimal": "low", "medium": "low", "xhigh": "max"}'
```

映射对 Chat Completions 的 `reasoning_effort`、Responses 的 `reasoning.effort`、Anthropic Messages 的 `output_config.effort` 三个接口都生效；没列出的档位原样透传；键只能是 `none`、`minimal`、`low`、`medium`、`high`、`xhigh`、`max` 之一，映射到 `none` 会给遵守 `enable_thinking` 的模板关掉思考。推理模型为什么这么设计，见 [agent开发/01.5 推理模型与思维链](../agent开发/01.5-推理模型与思维链.md)。

## 结构化输出与工具调用

**结构化输出。** 它和推理解析器有交叉：约束从第一个 token 起生效，官方在 Ripple 条目下写明「被约束的回答不经推理直接给答案」——想先思考再输出结构化结果，别指望同一次请求里两者兼得。结构化输出的后端选择、语法写法有专门的官方文档页，本篇不展开；`--guided-decoding-backend` † 的现行参数以官方 Structured Outputs 页为准。提示词侧的写法见 [prompt工程/03 结构化提示词模式](../prompt工程/03-结构化提示词模式.md)，接口侧见 [agent开发/08 结构化输出与流式](../agent开发/08-结构化输出与流式.md)。

**工具调用。** 推理解析器和工具调用同时开时，`reasoning` 照常返回；工具调用只从 `content` 里解析函数，不从 `reasoning` 里解析。

```python
tools = [{
    "type": "function",
    "function": {
        "name": "get_weather",
        "description": "Get the current weather in a given location",
        "parameters": {
            "type": "object",
            "properties": {
                "location": {"type": "string", "description": "City and state, e.g., 'San Francisco, CA'"},
                "unit": {"type": "string", "enum": ["celsius", "fahrenheit"]},
            },
            "required": ["location", "unit"],
        },
    },
}]
response = client.chat.completions.create(
    model=model,
    messages=[{"role": "user", "content": "What's the weather like in San Francisco?"}],
    tools=tools,
    tool_choice="auto",
)
print(response.choices[0].message.reasoning)
print(response.choices[0].message.tool_calls[0].function)
```

上一节表里的「工具调用」列，就是各模型系列在 vLLM 里配合解析器能不能做工具调用。工具调用解析器的启用参数与可选名字本轮资料未覆盖，以官方 Tool Calling 页为准；工具怎么设计见 [agent开发/09 工具设计](../agent开发/09-工具设计.md)。

## 多模态输入

请求形状与 OpenAI 一致，`content` 从字符串换成数组：

```json
{
  "messages": [
    {"role": "user", "content": [
      {"type": "text", "text": "What's in this image?"},
      {"type": "image_url", "image_url": {"url": "<图片地址>"}}
    ]}
  ]
}
```

服务端两个参数都和安全有关，别顺手开：

| 参数 | 默认 | 作用 |
|---|---|---|
| `--allowed-local-media-path` | 空 | 允许请求读服务器本地目录里的图片 / 视频。官方原话是「有安全风险，只在可信环境开启」 |
| `--allowed-media-domains` | 不限 | 设了以后，多模态输入只接受属于这个域名的 URL |

图片和 prefix caching 能配合：图片在提示词里会被换成占位 token，前端图像处理器算出的图片哈希进了块哈希，所以同一张图能复用、不同的图不会串缓存。多模态支持因模型而异——官方说明 GLM-5.3-Flash 的多模态输入需要 Rust 前端，Python 前端只支持纯文本推理。每张图占多少 token、数量上限等参数本轮资料未覆盖，以官方 Multimodal Inputs 页为准；应用侧的玩法见 [agent开发/14 多模态与文档理解](../agent开发/14-多模态与文档理解.md)。

## KV 连接器与 PD 分离

KV 卸载用的 `--kv-transfer-config` 是一个通用入口，三个字段：`kv_connector`（连接器名）、`kv_role`（角色）、`kv_connector_extra_config`（连接器自己的配置）。卸载场景里角色是 `kv_both`，既存又取。

PD 分离（prefill 与 decode 分开部署）走同一个入口、换连接器：prefill 吃算力、decode 吃显存带宽，拆成两组实例各按自己的负载配卡，prefill 算完的 KV 经连接器传给 decode 实例。代价是多一跳传输和一套运维，值不值取决于提示词有多长、decode 占比有多高。资料里能确认的连接器有 LMCache 的多进程连接器、NIXL、Mooncake、MoRIIO（ROCm）和 HF3FS；各连接器的名字、角色取值和启动参数本轮资料未覆盖，以官方 Disaggregated Prefill 页为准。

有一条和三笔账直接相关：带上这些连接器后，`--gpu-memory-utilization` 的行为会变。会让 vLLM 回退到估算式定容的（LMCache 多进程连接器、ROCm 上的 NIXL / Mooncake / MoRIIO、没有 IMEX 通道的主机内 NIXL），默认值回到 0.92；自己另分配 device buffer 的连接器（如 HF3FS 的拷贝缓冲），要把 `--gpu-memory-utilization` 设到 1.0 以下给它留地方。同理，同卡还有别的进程（尤其是 vLLM 启动后才分配显存的）、统一内存设备（DGX Spark 的 GB10、Jetson）、强化学习场景的权重更新，也都要设到 1.0 以下——引擎只在 warmup 之后量一次空闲显存，量不到后来的占用。

## 服务化配套十条

把推理服务当一个正经微服务对待，Spring Boot 那套运维经验全部适用。再进一步：它是个**有状态**微服务，显存里的 KV 缓存就是状态。把长连接服务当有状态服务做容量规划、探活与过载保护，这套方法是我在维护 XZLL-IM 即时通讯项目时趟出来的，迁移到推理服务上几乎无缝（架构拆解见文末掘金专栏）。十条清单，条条给做法与验证：

1. **对外只发 OpenAI 兼容接口。** vLLM 自带，客户端生态直接复用；Anthropic Messages 接口也有。验证：现成 OpenAI SDK 改个 `base_url` 即通。
2. **服务必须加鉴权。** 推理算力是稀缺资源，裸奔的服务会被扫到白嫖。启动时配 `--api-key` 或环境变量 `VLLM_API_KEY`。`--api-key` 后面可以跟多个 key，任一通过即接受——换 key 时把新旧两个一起挂上，轮换不断流。验证：不带 key 的请求应被拒。
3. **监听地址显式声明。** 用 `--host` / `--port` 明确监听范围，只对本机用就绑 `127.0.0.1`，别依赖默认值想当然。验证：预期之外的机器访问不通。
4. **并发上限与排队想清楚。** 无节制并发等于把显存往死里打。按三笔账估出安全并发，用 `--max-num-seqs` 卡住，超出的排队。验证：压到上限时服务只是变慢或拒绝，不崩。
5. **健康检查与进程守护。** 推理服务一挂全团队断粮，不能靠人盯。探活与自动重启交给 systemd 或容器编排，健康检查路径以官方文档为准。验证：kill 掉进程，守护方自动拉起。
6. **日志与指标接进现有监控。** vLLM 在 `/metrics` 暴露 Prometheus 格式指标，官方还给了 Prometheus 加 Grafana 的参考看板；显卡侧 `nvidia-smi` 起步。验证：制造一波并发，下一节的延迟与 KV 水位指标都动。
7. **镜像与模型版本固化。** 官方示例镜像挂 `latest` 标签，生产用它等于把升级时机交给别人。自己打固定 tag；模型用 `--revision` 钉到具体 tag 或 commit；启动参数写进 YAML 一起入库；编译缓存目录可以烘进镜像，省掉每次启动的编译。验证：按记录回滚上一版本，一键复原。
8. **模型缓存目录持久化。** Docker 部署不挂缓存目录，每次重启都要重新下载模型。把 HuggingFace 缓存目录挂载出来；多节点时每个节点下到相同路径，或放共享文件系统。验证：重启容器，日志里没有重新下载。
9. **上线前按三笔账压测。** 演算只是估算，真实流量的长短分布才是真相。拿生产流量回放校准第二笔账，换模型、换业务后重测。验证：峰值流量下延迟与拒绝率在预期内。
10. **和调用方约定过载语义。** 过载时的超时、重试、退避若不提前对齐，客户端的 retry 风暴会把小故障放大成雪崩。验证：人为打满并发，客户端按约定降级而不是雪崩。

十条不必一次配齐，但第 2、4、9 条是底线——鉴权、并发上限、压测，缺一个都别接真实流量。

另有四个开关，开着方便、出事很贵，上生产前逐个确认：

| 开关 | 风险 | 怎么对待 |
|---|---|---|
| `--trust-remote-code`（默认 `False`） | 下载模型和 tokenizer 时信任并执行远程代码 | 只对信得过的仓库开 |
| `--allowed-local-media-path` | 请求能读服务器本地的图片 / 视频 | 仅限可信环境 |
| `VLLM_ALLOW_RUNTIME_LORA_UPDATING` | 运行时任意加载适配器 | 生产不用，除非完全隔离的可信环境 |
| `--prefix-caching-hash-algo xxhash` | 非加密哈希，多租户下有碰撞与信息泄露的理论风险 | 权衡安全容忍度与性能后再开 |

## 监控：看哪几个指标

`curl http://<host>:8000/metrics` 拿到的是 Prometheus 格式、`vllm:` 前缀的指标。官方的心智模型是：服务级指标（Gauge / Counter）用来解释请求级指标（Histogram）为什么变了。做容量规划盯这些就够：

| 指标 | 类型 | 看什么 |
|---|---|---|
| `vllm:time_to_first_token_seconds` | Histogram | 首 token 延迟（TTFT），prefill 排队与长度直接反映在这里 |
| `vllm:inter_token_latency_seconds` | Histogram | 流式输出相邻两次的间隔（ITL），每个输出事件记一次 |
| `vllm:request_time_per_output_token_seconds` | Histogram | 请求级 TPOT =（端到端延迟 − TTFT）/（输出 token 数 − 1），每个请求记一次 |
| `vllm:e2e_request_latency_seconds` | Histogram | 端到端延迟 |
| `vllm:request_queue_time_seconds` | Histogram | 排队时间，涨了就是并发闸门在起作用 |
| `vllm:num_requests_running` / `_waiting` / `_swapped` | Gauge | 运行中、等待、被换出的请求数 |
| `vllm:kv_cache_usage_perc` | Gauge | 已用 KV 块占比（0 到 1），第二笔账的水位表 |
| `vllm:prefix_cache_queries` / `vllm:prefix_cache_hits` | Counter | 两者相除是前缀命中率，Agent 负载的灵魂指标 |
| `vllm:admission_rejections_total` | Counter | 因队列上限被拒的请求数，按原因分 |
| `vllm:prompt_tokens_total` / `vllm:generation_tokens_total` | Counter | 输入输出吞吐 |
| `vllm:request_success_total` | Counter | 完成的请求数，按结束原因分 |

ITL 和 TPOT 别混用：一次输出里打包了多个 token（开了投机解码时常见），两者就会分叉。要请求级 TPOT 看后者，要输出间隔分布看前者。`--api-server-count` 大于 1 时指标进入多进程模式，`python_` 和 `process_` 开头的 Python / 进程级指标不再暴露，别拿它们配告警。可观测性的通用做法见 [agent开发/11 可观测性与追踪](../agent开发/11-可观测性与追踪.md)。

## 量化再出场

生产场景下，量化是「用一点质量换数倍容量」的杠杆：第一笔账直接砍半甚至砍到四分之一，省出来的显存全让给 KV 缓存，并发容量跟着涨。但它是杠杆不是免费午餐——必须拿评测集验证掉点在业务可接受范围内，评测怎么做见 [agent开发/05 评测与上线](../agent开发/05-评测与上线.md)。一句话：别拍脑袋上量化，也别一票否决，让评测说话。

vLLM 里加载量化模型有四种姿势：

```bash
# ① 现成的量化权重：方法写在模型 config.json 的 quant_method 里，--quantization 不用给
vllm serve Qwen/Qwen2.5-72B-Instruct-AWQ --dtype half

# ② 显式指定方法名：config 没写或想覆盖时
vllm serve <model> --quantization awq

# ③ 在线量化：加载未量化的权重时直接压
vllm serve <model> --quantization fp8_per_tensor

# ④ 按层类型细指定：MoE 层权重压 MXFP4、激活压 MXFP8
vllm serve <model> --quantization online \
    --quantization-config '{"moe":{"weight":"mxfp4","activation":"mxfp8"}}'
```

旧文里在线量化的写法 `--quantization fp8` † 本轮未复核：现行文档里 `fp8` 是方法名，在线量化的入口是 `fp8_per_tensor` 这类简写。

**先分清四个词**，官方全部量化页面都建立在这四个词上：

| 词 | 是什么 | 在哪指定 |
|---|---|---|
| 方法（Method） | 加载一个量化模型的实现，多数以写出它的工具箱命名 | 模型 `config.json` 的 `quant_method`，或 `--quantization` |
| 在线量化（Online quantization） | 模型加载时把全精度权重压掉 | `--quantization <简写>`、`--quantization-config` |
| 格式（Scheme） | 一个张量的数值格式：数据格式、scale 格式、谁共享一个 scale | `--quantization-config` 的 `weight` / `activation` 字段 |
| 内核（Kernel） | 按权重和激活格式跑某一层的代码 | `--linear-backend`、`--moe-backend` |

`W4A16` 是 4 bit 权重配 16 bit 激活，`W4A4` 两边都压。只压权重的方案省的是显存，矩阵乘仍在 16 位下跑，速度基本不变。

`--quantization` 认的方法名有 `awq` / `awq_marlin` / `auto_awq`、`auto_gptq` / `gptq` / `gptq_marlin`、`fp8`、`compressed-tensors`、`modelopt` 系列、`mxfp8` / `mxfp4` / `gpt_oss_mxfp4`、`torchao`、`inc`、`quark`、`humming`、`online` 等，同一行的名字互为别名。已弃用的方法（如 `fbgemm_fp8`）要加 `--allow-deprecated-quantization`；`fp_quant` 方法和 QuTLASS 后端已移除，改用 compressed-tensors 的 checkpoint。名字表里没有 `nvfp4` 和 `marlin`：NVFP4 走 `modelopt_fp4` 方法或 `nvfp4_weight_only` / `nvfp4_per_token` 在线简写，Marlin 是内核不是方法。方法名、在线简写、格式名的全表见 [06 量化与推理引擎横评](./06-量化与推理引擎横评.md)。

**量化实现 × 硬件代际兼容表**（官方 Quantization 页；Volta 是 SM 7.0，Turing 7.5，Ampere 8.0 / 8.6，Ada 8.9，Hopper 9.0）：

| 实现 | Volta | Turing | Ampere | Ada | Hopper | AMD GPU | Intel GPU | x86 CPU | Arm CPU |
|---|---|---|---|---|---|---|---|---|---|
| AWQ | ✗ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓ | ✓ | ✗ |
| GPTQ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✓ | ✓ | ✗ |
| Marlin（GPTQ / AWQ / FP8 / FP4） | ✗ | ✓ ※ | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ |
| llm-compressor INT8（W8A8） | ✗ | ✓ | ✓ | ✓ | ✓ | ✗ | ✗ | ✓ | ✓ |
| llm-compressor INT8（W4A8） | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✗ | ✓ |
| llm-compressor FP8（W8A8） | ✗ | ✗ | ✗ | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ |
| bitsandbytes | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ |
| DeepSpeedFP | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ |
| GGUF | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✗ | ✗ | ✗ |

※ Turing 不支持 Marlin MXFP4。✓ 为支持，✗ 为不支持。

读这张表有一个坑：「平台」和它是两回事。方法名表里的「平台」指启动时接受这个名字——CUDA 和 CPU 接受所有名字，ROCm 和 XPU 只接受白名单上的——接受了也可能没有对应设备的内核。AWQ 在方法名表里写着 ROCm，这张表里 AMD GPU 那一格却是 ✗，以这张表为准。旧文说 FP8「Hopper 起才有收益」也不准确：FP8 W8A8 从 Ada（SM 8.9）起就支持，AMD GPU 也支持，Ampere 及更早不支持。

**激活量化会悄悄回退。** checkpoint 要求的是权重加激活的方案（如 FP8 W8A8、NVFP4 W4A4），而设备上没有跑这种激活量化的内核时，vLLM 默认回退到只压权重的内核：W8A8 实际按 W8A16 跑，W4A4 按 W4A16。官方说这不损失精度，但它不是 checkpoint 校准和跑分时的方案，日志里会告警一次。想禁止，设 `VLLM_STRICT_QUANT_SCHEME=1`（默认 `0`）：禁止后内核选择可能落到更慢的内核上，一个可用的都不剩时启动失败并给出原因。回退的识别、Marlin 内核的变化和对应的踩坑清单见 [06 量化与推理引擎横评](./06-量化与推理引擎横评.md)。

**KV 缓存自己也能量化。** `--kv-cache-dtype` 的取值：

| 取值 | 支持平台 | 说明 |
|---|---|---|
| `auto` | — | 用模型默认数据类型 |
| `fp8` | 以官方为准 | 不做校准，所有 scale 都是 1.0 |
| `fp8_e4m3` | CUDA 11.8+、ROCm | E4M3 格式 |
| `fp8_e5m2` | CUDA 11.8+ | E5M2 格式 |

不校准时所有 scale 都是 1.0；官方推荐用 llm-compressor 拿数据集校准（做法见 06 篇），还能启用按注意力头的量化，后者只支持 Flash Attention 后端。对量化敏感的层可以单独跳过，比如滑窗注意力层：

```bash
vllm serve <model> \
  --kv-cache-dtype fp8 \
  --kv-cache-dtype-skip-layers sliding_window
```

跳过后 KV cache 成了混合精度，vLLM 会在使用前自动清空新分配的注意力块，流水线并行下各个 stage 协同处理。另外，Flash Attention 3 后端配 FP8 KV cache 时，注意力运算也在量化域里做，query 会被一并量化到 FP8。旧流程里让引擎加载时自己估算 KV scale 的开关 † 本轮资料未覆盖，用前以官方 Quantized KV Cache 页为准。

量化格式的原理、各家格式的选型矩阵与「格式 × 引擎」支持表，独立成篇见 [06 量化与推理引擎横评](./06-量化与推理引擎横评.md)——本篇只管「怎么在 vLLM 里用」。

## 踩坑清单

| 症状 | 原因 | 解法 |
|---|---|---|
| 首次启动卡好几分钟，像死机 | 预编译 kernel 到首次启动才下载和编译，Hopper 及更新的卡上尤其久 | 装完先跑 `vllm download-kernels` |
| 关掉 chunked prefill 后服务启动即崩 | 此时 `max_num_batched_tokens` 必须大于 `max_model_len` | 保持 chunked prefill 默认开启，或把 `max_num_batched_tokens` 调到 `max_model_len` 以上 |
| 用了 `--kv-cache-memory`，换卡或同卡加邻居后启动 OOM | 这个值只对同一块 GPU、同样的初始空闲显存有效 | 去掉它重新探测，再用新日志里打印的值 |
| 日志刷抢占告警，延迟抖动 | KV cache 不够同批请求用 | 降 `--max-num-seqs` / `--max-num-batched-tokens`，或加卡 |
| 设了高于 0.7 的 `--gpu-memory-utilization`，启动时有告警 | 这个值是硬上限，有闲置显存没进 KV cache | 独占整卡就删掉这个参数 |
| 离线 `llm.generate` 喂 Instruct 模型，答非所问 | 没套 chat template | 用 `llm.chat`，或先 `apply_chat_template` |
| 采样结果和模型官方示例不一样 | 默认读了模型仓库的 `generation_config.json` | 在线 `--generation-config vllm`，离线 `generation_config="vllm"` |
| 升级后客户端读不到思考内容 | 字段从 `reasoning_content` 改成了 `reasoning` | 改客户端，流式用 `getattr` 取 |
| 跨节点 TP 很慢 | NCCL 走了 TCP socket | `NCCL_DEBUG=TRACE` 确认，上 InfiniBand 与 GPUDirect RDMA |
| Ray 集群莫名解散 | 启动脚本 `run_cluster.sh` 的 shell 被关了 | 保持 shell 开着，或改用 KubeRay |
| `--api-server-count` 调大后 Python / 进程级指标没了 | 多进程模式不暴露 `python_` / `process_` 指标 | 换引擎级指标配告警 |

## 与本仓其他篇目的关系

部署完去 [05 接入编码工具](./05-接入编码工具.md) 把它接进 Claude Code / OpenCode；引擎怎么选、量化怎么选，[06 量化与推理引擎横评](./06-量化与推理引擎横评.md) 展开；硬件怎么挑、更多模型的结构参数见 [11 显存计算与硬件选型](./11-显存计算与硬件选型.md)；Apple Silicon 上的路线见 [10 Apple Silicon 本地推理](./10-Apple-Silicon本地推理.md)。

## 参考来源

以下均为 vLLM 官方文档页，2026-11-24 复核（页面抓取于 2026-11-23，对照的是 latest / developer preview 版）：

- Quickstart（安装、启动、离线推理）：https://docs.vllm.ai/en/latest/getting_started/quickstart/
- Server Arguments（YAML 配置与优先级）：https://docs.vllm.ai/en/latest/configuration/serve_args/
- Engine Arguments（参数全表出处）：https://docs.vllm.ai/en/latest/configuration/engine_args/
- Optimization and Tuning（优化级别、显存利用、抢占、chunked prefill、并行策略）：https://docs.vllm.ai/en/latest/configuration/optimization/
- Parallelism and Scaling（分布式部署、Ray、GPUDirect RDMA）：https://docs.vllm.ai/en/latest/serving/parallelism_scaling/
- LoRA Adapters：https://docs.vllm.ai/en/latest/features/lora/
- Speculative Decoding：https://docs.vllm.ai/en/latest/features/speculative_decoding/
- Reasoning Outputs：https://docs.vllm.ai/en/latest/features/reasoning_outputs/
- Metrics（设计说明）：https://docs.vllm.ai/en/latest/design/metrics/
- KV Offloading Usage Guide：https://docs.vllm.ai/en/latest/features/kv_offloading_usage/
- Automatic Prefix Caching（设计说明）：https://docs.vllm.ai/en/latest/design/prefix_caching/
- Hybrid KV Cache Manager（设计说明）：https://docs.vllm.ai/en/latest/design/hybrid_kv_cache_manager/
- Quantization（格式清单、激活回退、硬件兼容表）：https://docs.vllm.ai/en/latest/features/quantization/
- Methods and Schemes（方法名、在线简写、格式名）：https://docs.vllm.ai/en/latest/features/quantization/formats/
- Quantized KV Cache：https://docs.vllm.ai/en/latest/features/quantization/quantized_kvcache/
- GPU 安装（2026-08-27 核实，本轮未复核）：https://docs.vllm.ai/en/latest/getting_started/installation/gpu/
- 稳定版入口：https://docs.vllm.ai/en/stable/

本篇所有命令、参数与版本号仅出自这些来源，未混入二手教程；带 † 的条目为上一轮核实口径。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
