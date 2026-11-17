# 03 vLLM 生产级部署

> 对照本篇各官方来源核实于 2026-08-27；工具更新较快，遇不一致以官方为准。

## 这一篇解决什么问题

当“本机自己玩”升级成“团队共享一个推理服务”，Ollama 就到站下车了。信号很好认：几个同事共用一个服务，请求开始排队；或者把模型接进编码工具，项目上下文一长，显存先报警。这时候要的不再是“能跑”，而是“能扛”。

vLLM 是当前开源世界吞吐优先的默认选择。这篇讲清楚三件事：它跟 Ollama 的分界线在哪、上生产前要算清哪几笔资源账、把它当一个正经微服务来运维需要配齐什么。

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

观点先行：vLLM 能扛并发，不是玄学，是把两件老道理做到极致——**显存别浪费，请求别打散。**

**显存别浪费：PagedAttention。** 官方首页能力清单里明写着它：高效管理注意力的 key/value 显存。直觉版：操作系统用分页管理内存，按需分配、碎片极小；vLLM 把同一套思路搬到显存上，把每个请求的上下文缓存切成小块按需分配。传统做法按最大长度给每个请求预留一整块连续显存，实际大多用不满，浪费掉的部分本可以多服务几个请求。

**请求别打散：连续批处理（continuous batching）。** 静态批处理要等一批请求全部做完才接下一批，先完成的干等着；连续批处理是随到随拼车——谁完成谁下车，新请求随时上车，显卡几乎不空转，吞吐可以有数量级的提升。官方首页能力句里还点名了两个搭档：chunked prefill（长提示词切块算）与 prefix caching（相同前缀只算一次）。

顺手还有两样：自带的 OpenAI 兼容 API server（另支持 Anthropic Messages API 与 gRPC），以及对 HuggingFace 上 200+ 模型架构的支持。

名字不用背，记住“显存不浪费、请求不打散”就够。想深挖原理，官方有一篇 Paged Attention 设计文档（导航 design/paged_attention/）；顺带提醒：连续批处理在官方文档里并没有专门页面，别找错地方。

## 最小可用服务

前置条件官方只写了两行：Linux 操作系统，Python 3.10 到 3.13。显存要求通篇没提——不是官方疏漏，是这事没有标准答案，得按后面的三笔账自己算。

NVIDIA 卡的门槛是算力 7.5 及以上（T4、RTX 20 系、A100、L4、H100、B200 都在此列）。安装走官方推荐的 uv 方式，三条命令从零到可用服务：

```bash
# 1) 建独立环境并安装（官方 Quickstart 推荐方式）
uv venv --python 3.12 --seed
uv pip install vllm --torch-backend=auto

# 2) 起一个 OpenAI 兼容服务（首次运行需从 HuggingFace 拉取模型权重）
vllm serve Qwen/Qwen2.5-1.5B-Instruct --port 8000

# 3) 另开终端验证：请求形状与 OpenAI 接口一致
curl http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "Qwen/Qwen2.5-1.5B-Instruct", "messages": [{"role": "user", "content": "用一句话介绍你自己"}]}'
```

> 预期效果：第三步返回一段 JSON，`choices` 里带着模型回复——OpenAI 兼容服务已就绪，任何 OpenAI SDK 改个 base_url 就能接（接口细节以官方文档为准）。

服务起来后先做三个确认：日志报模型加载完成、显存被吃掉约第一笔账的量、第三步的 curl 能通。三个都过，才算“最小可用”。

不想建环境还有免安装玩法：`uv run --with vllm` 直接跑。生产上更常见的 Docker 路线，官方示例原样如下：

```bash
docker run --runtime nvidia --gpus all \
  -v ~/.cache/huggingface:/root/.cache/huggingface \
  --env "HF_TOKEN=$HF_TOKEN" -p 8000:8000 --ipc=host \
  vllm/vllm-openai:latest --model Qwen/Qwen3-0.6B
```

> 预期效果：容器内拉起一个 0.6B 模型的 OpenAI 兼容服务，宿主机 8000 端口直接可访问。

不是 NVIDIA 的卡也有路：AMD ROCm 走专用安装源（wheels.vllm.ai/rocm/），TPU 装 vllm-tpu 包，昇腾 NPU 走社区插件 vLLM Ascend，另有 ROCm 与 XPU 的 nightly 镜像。全量清单以官方安装索引页为准。

CUDA 与驱动的版本对齐值得单独一提：官方预编译二进制对应 CUDA 12.9，另有 12.8 与 13.0 变体可选；Blackwell（B200/GB200）最低要 CUDA 12.8；CUDA 13 要求 R580 及更新的驱动；宿主驱动偏老（R535/R570）可设 `VLLM_ENABLE_CUDA_COMPATIBILITY=1` 走兼容模式。**上生产前先对一遍驱动版本，能省掉大半“服务起不来”的排查时间。**

## 资源三笔账

生产部署的核心前置不是装，是算账。三笔账算清，买多大卡、扛多少并发才有底。先给总览：

| 账目 | 是什么 | 怎么变 | 主导因素 |
|------|--------|--------|----------|
| 第一笔 权重 | 模型本身占的显存 | 固定不变 | 参数量 × 数值精度 |
| 第二笔 KV 缓存 | 每个进行中请求的“上下文现场” | 随并发与上下文线性涨 | 并发数 × 上下文长度 |
| 第三笔 余量 | 峰值、长尾与框架开销 | 弹性缓冲 | 业务波动 |

**第一笔：模型权重——固定成本。** 口头公式：显存 ≈ 参数量 × 每参数字节数。FP16/BF16 每参数 2 字节，INT8 砍半，INT4 再砍半。代入示意：7B 模型 FP16 约 7 × 2 = 14 GB。这笔账固定，跟有多少人用没关系。

**第二笔：KV 缓存——随并发线性涨的主力变量。** 每个进行中的请求都攥着一份“上下文现场”：已经算过的每个 token 的 key/value 向量都留着，生成下一个词直接复用，不用重算。请求越多、上下文越长，这块涨得越快。

做过 Spring Boot 的对这种东西应该有肌肉记忆：每个登录用户一份会话状态堆在服务端内存里，在线人数一涨堆内存线性涨，压垮服务的往往不是业务代码，是会话堆积。**KV 缓存就是大模型世界的会话内存**——这是 Java 老兵看它一眼就懂的原因。

但它比 HttpSession 更不讲道理：Java 会话放不下，还能序列化进 Redis 换个地方待着；KV 缓存离了显卡没法干活，必须常驻显存——放不下就只能排队或拒绝请求，没有“挪去 Redis”这个选项。

口头公式：总 KV ≈ 并发数 × 单请求上下文长度 × 每 token KV 大小；其中每 token KV ≈ 2（K、V 各一份）× 层数 × 每层维度 × 每参数字节数。代入示意，拿典型的 7B 结构（32 层、每层维度 4096、FP16）算：

- 每 token ≈ 2 × 32 × 4096 × 2 字节 ≈ 0.5 MB
- 单个 4K 上下文请求 ≈ 0.5 MB × 4096 ≈ 2 GB
- 32 路并发全部打满 4K 上下文 ≈ 64 GB，比权重本身大四倍多

（以上是示意演算，非实测；层数与维度各模型不同，实际以模型配置和压测为准。）结论很直白：**扩容的主力变量是“并发数 × 上下文长度”，不是模型大小。** 长上下文业务比短对话费卡得多，账要分开算。

**第三笔：余量——留给峰值的。** 权重是死的，KV 是活的，峰值并发、长尾长请求、推理框架自身开销都落在这格里。常见做法是按第二笔账的峰值再留两三成余量，最终以压测校准（经验值，非官方数字）。

多数翻车都出在只算第一笔：卡装得下模型，装不下三十二个人同时问长问题。

### 放不下之后：三条出路

第二笔账算出「64 GB」而手里只有 80 GB 单卡装完权重后余量不足时，出路按「先便宜后贵」排：

1. **砍 `--max-model-len`**：业务真实上下文用不到 4K 就别给 32K——KV 账按配置上限预留，直接按业务分布砍到 P95 + 余量。最便宜的杠杆，先动它。
2. **量化**：第一笔账直接砍半或砍到四分之一（`--quantization`，见下文量化节与 [06 量化与推理引擎横评](./06-量化与推理引擎横评.md)）；KV 缓存本身也能量化（`--kv-cache-dtype fp8`，KV 账约省一半，精度影响独立于权重量化需单独评测）。
3. **多卡并行**：单卡物理放不下，上 `--tensor-parallel-size` 切分——下一节展开。

另有两条辅助路：`--cpu-offload-gb N` 把部分权重挪到内存（官方口径把它当「虚拟扩显存」：24 GB 卡 + 10 = 当 34 GB 用，代价是每次前向都要 CPU→GPU 搬数据，要求快互联，吞吐明显下降——救急可以，常态不推荐）；`--gpu-memory-utilization`（默认 0.9）在卡上还有别的进程时往下调，给邻居留地。

## 多卡并行：TP / PP / DP / EP 四把刀

模型放不进一张卡，或吞吐要横向扩，就要切。vLLM 四种并行策略（参数与默认值对照官方 engine args 页，2026-11-17 核实）：

| 策略 | 参数 | 切什么 | 直觉 | 什么时候用 |
|---|---|---|---|---|
| **张量并行 TP** | `--tensor-parallel-size, -tp`（默认 1） | 把**每层权重矩阵**切成 N 份，N 张卡各算一片再通信汇总 | 「一件事 N 人分工干」 | **默认首选**：切完每张卡都参与每个请求，延迟低；要求卡间带宽高（NVLink 同机最佳） |
| **流水线并行 PP** | `--pipeline-parallel-size, -pp`（默认 1） | 把**层**切成 N 段，各卡管一段，请求像流水线穿过 | 「N 道工序接力」 | TP 切不动时的补充（超深模型）；单请求延迟不降反升，通信少但利用率有气泡 |
| **数据并行 DP** | `--data-parallel-size, -dp`（默认 1） | 不切模型，起 N 个副本各接各的请求 | 「N 个窗口各自营业」 | **扩吞吐**而不是放大模型：模型装得下单卡，扛不住请求量时加副本 |
| **专家并行 EP** | `--enable-expert-parallel`（默认 False） | MoE 模型按**专家**分组放卡 | 「专科医生分诊」 | MoE 专用：专家比层更好切，避免专家权重冗余复制 |

两条组合纪律：①**TP 优先、PP 兜底、DP 扩量**——单机多卡直接 `-tp N`；跨机多机 TP 受网络拖累时再考虑 PP/DP 混合；②总并行度 = tp × pp ≤ GPU 数时 vLLM 走单机多进程（mp 后端），超出或跨机自动切 Ray（`--distributed-executor-backend` 可显式指定 ray/mp/uni）。

两卡跑 70B 的完整实例（权重 AWQ 4bit 约 40 GB，2×A100 80G 从容装下 + 大 KV 余量）：

```bash
vllm serve Qwen/Qwen2.5-72B-Instruct-AWQ \
  --tensor-parallel-size 2 \
  --quantization awq \
  --max-model-len 32768 \
  --gpu-memory-utilization 0.92 \
  --served-model-name qwen72b \
  --port 8000
# 预期效果：两张卡各加载一半权重（nvidia-smi 可见），OpenAI 请求打 --served-model-name 的名字
```

决策顺序总结成一句话：**先砍长度、再上量化、最后切卡**——每一步都比下一步便宜，能不动 GPU 拓扑就别动。

## 核心启动参数全表

按「容量—性能—功能」分组，参数名与默认值以官方 engine args 文档为准（2026-11-17 核实；`--flag/--no-flag` 形式表示可开关）：

| 组 | 参数 | 默认 | 作用与什么时候动它 |
|---|---|---|---|
| 容量 | `--max-model-len` | 从模型 config 推导 | 上下文上限，支持 `32k` 写法。KV 账的总闸——按业务 P95 砍，第一省钱杠杆 |
| 容量 | `--gpu-memory-utilization` | 0.9 | 实例可用显存比例（per-instance）。卡上有邻居时下调；独占可到 0.92+ |
| 容量 | `--kv-cache-dtype` | auto（=模型精度） | 设 `fp8` 把 KV 缓存量化，KV 账约省一半；独立于权重量化，需单独评测掉点 |
| 容量 | `--swap-space` | 4（GiB/GPU） | KV 溢出到 CPU 的交换区；抢占模式下用 |
| 容量 | `--cpu-offload-gb` | 0 | 权重挪 CPU 的量，「虚拟扩显存」；吞吐明显受损，救急用 |
| 容量 | `--block-size` | 引擎定 | KV 块大小（8/16/32/64/128），CUDA 上限 32；一般不动 |
| 并行 | `--tensor-parallel-size, -tp` | 1 | 权重切 N 卡，默认首选并行 |
| 并行 | `--pipeline-parallel-size, -pp` | 1 | 层切 N 段，TP 的兜底 |
| 并行 | `--data-parallel-size, -dp` | 1 | N 副本扩吞吐（不放大单模型容量） |
| 并行 | `--enable-expert-parallel` | False | MoE 专家并行 |
| 调度 | `--max-num-seqs` | 按上下文定 | 单轮最大并发序列数——并发闸门，按三笔账的安全并发设 |
| 调度 | `--max-num-batched-tokens` | 按上下文定 | 单轮迭代最多处理的 token 数；配合 chunked prefill 控长提示词的延迟 |
| 调度 | `--enable-chunked-prefill` | 引擎默认 | 长提示词切块算，避免一条长 prefill 堵住整批解码 |
| 缓存 | `--enable-prefix-caching` | **V1 引擎默认启用** | 相同前缀（系统提示、多轮历史）只算一次，Agent 场景的吞吐命脉；V0 才需要手动开 |
| 精度 | `--dtype` | auto | auto 按 checkpoint 定；AWQ 权重官方推荐配 `half` |
| 精度 | `--quantization, -q` | None（读模型 config） | 权重量化格式：awq/gptq/fp8/nvfp4/marlin/gguf/bitsandbytes/compressed-tensors/torchao 等；模型自带量化配置时可省 |
| 性能 | `--enforce-eager` | False（默认 CUDA graph 混合） | 关闭图捕获纯 eager，排障用（慢但行为可预期） |
| 性能 | `--compilation-config, -O` | 0 | torch.compile 优化级；官方口径 level 3 为生产推荐 |
| 功能 | `--served-model-name` | =模型路径 | API 里暴露的名字，多别名时 metrics 取第一个 |
| 功能 | `--enable-lora` + `--max-loras`/`--max-lora-rank`/`--max-cpu-loras` | 16 / 1 | 挂 LoRA 适配器在线服务（见下节） |
| 功能 | `--speculative-config` | 无 | 投机解码（见下节） |
| 功能 | `--guided-decoding-backend` | auto | 约束解码后端：outlines / lm-format-enforcer / xgrammar——[prompt工程/03](../prompt工程/03-结构化提示词模式.md) 的 structured output 在引擎侧的落点 |
| 功能 | `--enable-reasoning` + `--reasoning-parser` | 无 | 把 R1 类模型的思考内容解析进 OpenAI 格式的 reasoning_content（parser 现有 deepseek_r1/granite） |

## 投机解码与多 LoRA：两个生产力附加件

**投机解码（speculative decoding）**：小模型（draft）先猜 K 个 token，大模型（target）一次前向同时验证这 K 个——猜对的部分直接采纳，猜错才回退重算。小模型与大模型同 tokenizer 才能配对（官方常见组合是同系列大小杯）。收益形态：**解码阶段从「逐 token 串行」变成「一批批验证」，延迟显著降**；代价是 draft 与 target 不匹配时接受率低、反而不划算。vLLM 用 `--speculative-config` 的 JSON 开启，字段与方法（draft/ngram/medusa/eagle 等）以官方 speculative decoding 文档现行为准。适合：单请求延迟敏感（在线对话）而非纯吞吐场景——吞吐场景 continuous batching 已经把卡喂饱了。

**多 LoRA 服务**：一个基模 + N 个轻量适配器，按请求路由（请求里带 adapter 名），显存远小于 N 个完整模型。`--enable-lora` 开启，`--max-loras`（单批内最多几个，默认 1）、`--max-lora-rank`（默认 16，按你训练的 rank 调）、`--max-cpu-loras`（内存里缓存几个热换）配套。微调多风格/多租户场景的标准解，微调本身不在本目录范围。

## 服务化配套十条

把推理服务当一个正经微服务对待，Spring Boot 那套运维经验全部适用。再进一步：它是个**有状态**微服务，显存里的 KV 缓存就是状态。把长连接服务当有状态服务做容量规划、探活与过载保护，这套方法是我在维护 XZLL-IM 即时通讯项目时趟出来的，迁移到推理服务上几乎无缝（架构拆解见文末掘金专栏）。十条清单，条条给做法与验证：

1. **对外只发 OpenAI 兼容接口。** vLLM 自带，客户端生态直接复用，不必自造私有协议。验证：现成 OpenAI SDK 改个 base_url 即通。
2. **服务必须加鉴权。** 推理算力是稀缺资源，裸奔的服务会被扫到白嫖。启动时配 `--api-key` 或环境变量 `VLLM_API_KEY`。验证：不带 key 的请求应被拒。
3. **监听地址显式声明。** 用 `--host`/`--port` 明确监听范围，只对本机用就绑 127.0.0.1，别依赖默认值想当然。验证：预期之外的机器访问不通。
4. **并发上限与排队想清楚。** 无节制并发等于把显存往死里打，最终所有人一起超时。按三笔账估出安全并发，超出的排队或拒绝，具体控制参数以官方文档为准。验证：压到上限时服务只是变慢或拒绝，不崩。
5. **健康检查与进程守护。** 推理服务一挂全团队断粮，不能靠人盯。探活与自动重启交给 systemd 或容器编排，健康检查路径以官方文档为准。验证：kill 掉进程，守护方自动拉起。
6. **日志与显卡监控。** 没有度量的容量规划是玄学。请求量、延迟、显存水位三样必须看得见，`nvidia-smi` 起步，接进现有监控体系。验证：制造一波并发，显存与延迟曲线都动。
7. **镜像与模型版本固化。** 官方示例镜像挂 latest 标签，生产用它等于把升级时机交给别人。自己打固定 tag，模型版本与启动参数一并入库记录。验证：按记录回滚上一版本，一键复原。
8. **模型缓存目录持久化。** Docker 部署不挂缓存目录，每次重启都要重新下载模型。把 HuggingFace 缓存目录挂载出来（官方 Docker 示例即如此）。验证：重启容器，日志里没有重新下载。
9. **上线前按三笔账压测。** 演算只是估算，真实流量的长短分布才是真相。拿生产流量回放校准第二笔账，换模型、换业务后重测。验证：峰值流量下延迟与拒绝率在预期内。
10. **和调用方约定过载语义。** 过载时的超时、重试、退避若不提前对齐，客户端的 retry 风暴会把小故障放大成雪崩。验证：人为打满并发，客户端按约定降级而不是雪崩。

十条不必一次配齐，但第 2、4、9 条是底线——鉴权、并发上限、压测，缺一个都别接真实流量。

## 量化再出场

生产场景下，量化是"用一点质量换数倍容量"的杠杆：第一笔账直接砍半甚至砍到四分之一，省出来的显存全让给 KV 缓存，并发容量跟着涨。但它是杠杆不是免费午餐——必须拿评测集验证掉点在业务可接受范围内，评测怎么做见 [agent开发/05](../agent开发/05-评测与上线.md)。一句话：别拍脑袋上量化，也别一票否决，让评测说话。

vLLM 加载量化模型的三种姿势（以官方文档为准，2026-11-17 核实）：

```bash
# ① 用现成的量化权重（HF 上带 AWQ/GPTQ 后缀的仓库）——最省事，量化配置已写进模型 config，
#    --quantization 可省；dtype 官方建议 AWQ 配 half
vllm serve Qwen/Qwen2.5-72B-Instruct-AWQ --dtype half

# ② 显式指定量化方法（weights 在手、config 没写或想覆盖时）
vllm serve <model> --quantization awq        # 可选：awq / gptq / fp8 / gptq_marlin / bitsandbytes …

# ③ 在线 FP8 量化：原始 BF16 权重直接压成 FP8 跑（Hopper 及以上卡收益最大，需 --calculate-kv-scales 可选算 KV scale）
vllm serve <model> --quantization fp8
```

量化格式的原理、各家格式的选型矩阵与「格式 × 引擎」支持表，独立成篇见 [06 量化与推理引擎横评](./06-量化与推理引擎横评.md)——本篇只管「怎么在 vLLM 里用」。

## 与本仓其他篇目的关系

部署完去 [05 接入编码工具](./05-接入编码工具.md) 把它接进 Claude Code / OpenCode；量化验证依赖的评测方法在 [agent开发/05](../agent开发/05-评测与上线.md)；引擎怎么选、量化怎么选，[06 量化与推理引擎横评](./06-量化与推理引擎横评.md) 展开。

## 官方源

- vLLM 官方文档首页：https://docs.vllm.ai （顶部若标注 developer preview，切到稳定版 https://docs.vllm.ai/en/stable/）
- Quickstart（安装与启动）：https://docs.vllm.ai/en/latest/getting_started/quickstart.html
- GPU 安装（驱动版本与 Docker）：https://docs.vllm.ai/en/latest/getting_started/installation/gpu.html
- **Engine arguments（本篇参数全表与默认值出处）**：https://docs.vllm.ai/en/latest/serving/engine_args.html （2026-11-17 核实）
- 支持硬件平台总览：https://docs.vllm.ai/en/latest/getting_started/installation.html
- Paged Attention 设计文档：官方导航 design/paged_attention/ 页

以上均为官方页面；本篇所有命令、参数与版本号仅出自这些来源，未混入二手教程。

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
