# llama.cpp 与 GGUF：文件格式、构建开关与 llama-server 逐参数手册

> 对照 llama.cpp 官方仓库 [tools/server/README.md](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md)、[docs/build.md](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md)、[docs/multimodal.md](https://github.com/ggml-org/llama.cpp/blob/master/docs/multimodal.md)、[examples/embedding](https://github.com/ggml-org/llama.cpp/tree/master/examples/embedding)、[examples/speculative](https://github.com/ggml-org/llama.cpp/tree/master/examples/speculative) 核实，核实日期 **2026-11-24**；版本以官方为准。

## 这一章管什么

Ollama、LM Studio 这类封装层，把推理引擎藏在后面。封装层够用时你不需要认识它；一旦要回答「32K 上下文为什么这么吃内存」「多模态为什么不起作用」「接口为什么不是 OpenAI 格式」，就得下到引擎层。这一章就是引擎层：GGUF 文件里有什么、怎么编译、`llama-server` 每个参数是干什么的、约束解码和多模态怎么跑通。

和相邻章节的分工：生产级 GPU 服务看 `./03-vLLM生产级部署.md`，引擎横评看 `./06-量化与推理引擎横评.md`，显存怎么算看 `./11-显存计算与硬件选型.md`，Mac 上的实操看 `./10-Apple-Silicon本地推理.md`。

读法说明：参数名、默认值、端点行为全部出自上面的官方文档。标了「机制」「经验」的段落是推导，不是官方承诺。这个仓库迭代极快，`--help` 与本文冲突时以 `--help` 为准。

## 1. GGUF 是什么

GGUF 是 llama.cpp 的模型容器格式。一个文件装下三样东西：推理要用的全部张量、分词器、以及「这个模型该怎么用」的元数据。它解决的问题很具体：原始模型仓库把权重分片、配置、分词器、对话模板拆成好几个文件，换一个加载器就得重新对一遍；GGUF 把它们序列化成一个自描述文件，加载器读完文件头就知道该建一张多大的网络。

### 1.1 文件布局

机制上，一个 GGUF 自上而下分四段：

| 段 | 内容 | 你什么时候会关心 |
|---|---|---|
| 文件头 | 魔数、格式版本、张量个数、元数据条数 | 加载器报「不是 GGUF」或版本不支持时 |
| 元数据 | 键值对列表，键是点分字符串，值带类型 | 对话模板、BOS / EOS 行为不对时 |
| 张量信息表 | 每个张量的名称、形状、元素类型、数据区偏移 | 用 `-ot` 按张量名指定设备时 |
| 张量数据 | 按类型分块存放的权重，前面有对齐填充 | 文件比预期大或小、加载慢时 |

字段级定义以官方规范为准。排障时你碰得最多的是元数据。比如 `tokenizer.ggml.add_bos_token` 和 `tokenizer.ggml.add_eos_token` 这两个布尔键，决定分词时是否自动加起止 token。转出来的模型如果这两项不对，表现是输出乱码或复读。修法不用改文件，启动时覆盖：

```bash
llama-server -m model.gguf \
  --override-kv tokenizer.ggml.add_bos_token=bool:false,tokenizer.ggml.add_eos_token=bool:false
```

`--override-kv` 的格式是 `KEY=TYPE:VALUE`，类型支持 `int`、`float`、`bool`、`str`，多项用逗号分隔。对话模板同样存在元数据里：`--chat-template` 的默认值就是「取模型元数据里的模板」。

### 1.2 张量与量化块

张量名是带层次的字符串。加载器按名字把张量分派到不同设备的 buffer 上，`-ot/--override-tensor` 就是按「张量名模式 = 缓冲类型」改默认分派。

量化不是把每个权重单独截成低比特。做法是把权重切成固定大小的块，每块存一份缩放系数（有的类型还存偏移），块内权重存成低比特整数。这条设计带来三个推论：

- 块越小，精度越高，系数开销越大。
- 体积由「每权重几个比特」决定，乘上参数量就是文件大小。
- 解码时每生成一个 token 都要把用到的权重读一遍，所以体积直接决定解码速度的上限（内存带宽 ÷ 每步要读的字节数）。

`llama-server` 的 KV cache 类型表里出现的 `f32`、`f16`、`bf16`、`f8_e4m3`、`q8_0`、`q4_0`、`q4_1`、`iq4_nl`、`q5_0`、`q5_1`，是同一套类型系统的子集。模型权重那边常见的是 `Q4_K_M`、`Q3_K_M`、`IQ2_M` 这类名字。命名读法（经验）：

| 片段 | 含义 |
|---|---|
| 数字 | 名义比特数：`Q4` 约 4 比特，`Q8` 约 8 比特 |
| `_0` / `_1` | 早期类型，块比较大、结构简单 |
| `_K` | K 量化：块内再分组，用「超块」存系数，同体积下精度更好 |
| `IQ` | I 量化：非线性映射，低比特下更稳，通常要配重要性矩阵 |
| 结尾 `_S` / `_M` / `_L` | 同一比特档里的小 / 中 / 大三档，越靠后越大、越准 |

`-hf` 不指定量化时默认取 `Q4_K_M`，仓库里没有这个文件就退回仓库的第一个文件。

## 2. 获取与构建

### 2.1 三种拿法

| 途径 | 命令 | 适合谁 |
|---|---|---|
| 包管理器 | `brew install llama.cpp`（macOS，装完全局有 `llama-server`） | 想立刻用，不追最新特性 |
| 容器 | `ghcr.io/ggml-org/llama.cpp:server`、`ghcr.io/ggml-org/llama.cpp:server-cuda` | 服务器、要隔离环境 |
| 源码 | `git clone` + CMake | 要改编译开关、追 master |

容器的官方跑法（端口映射和 `--port` 要对上）：

```bash
docker run -p 8080:8080 -v /path/to/models:/models ghcr.io/ggml-org/llama.cpp:server -m models/7B/ggml-model.gguf -c 512 --host 0.0.0.0 --port 8080

# 带 CUDA
docker run -p 8080:8080 -v /path/to/models:/models --gpus all ghcr.io/ggml-org/llama.cpp:server-cuda -m models/7B/ggml-model.gguf -c 512 --host 0.0.0.0 --port 8080 --n-gpu-layers 99
```

### 2.2 源码构建

```bash
git clone https://github.com/ggml-org/llama.cpp
cd llama.cpp

# 全量构建
cmake -B build
cmake --build build --config Release

# 只要 server，产物在 ./build/bin/llama-server
cmake -B build
cmake --build build --config Release -t llama-server
```

常用编译选项：

- 并行：加 `-j 8` 开 8 路并行，或换会自动并行的生成器（如 Ninja）。
- 重复编译：装 ccache。
- 调试版：单配置生成器（默认的 `Unix Makefiles`，它忽略 `--config`）用 `cmake -B build -DCMAKE_BUILD_TYPE=Debug`；多配置生成器（Visual Studio、Xcode）用 `cmake --build build --config Debug`。
- 静态链接：`-DBUILD_SHARED_LIBS=OFF`。

要 HTTPS / TLS 就装 OpenSSL 开发库。不装也能编译运行，只是没有 SSL 支持：

| 发行版 | 命令 |
|---|---|
| Debian / Ubuntu | `sudo apt-get install libssl-dev` |
| Fedora / RHEL / Rocky / Alma | `sudo dnf install openssl-devel` |
| Arch / Manjaro | `sudo pacman -S openssl` |

给 `llama-server` 带 SSL（用 OpenSSL 3）：

```bash
cmake -B build -DLLAMA_OPENSSL=ON
cmake --build build --config Release -t llama-server
```

### 2.3 后端编译开关总表

| 后端 | 开关 | 硬件 | 要点 |
|---|---|---|---|
| CPU | 默认 | 全部 | 主产物是 `llama` 库，C 风格接口在 `include/llama.h` |
| BLAS | `-DGGML_BLAS=ON -DGGML_BLAS_VENDOR=OpenBLAS` | CPU | 只在批大小高于 32 时对 prompt 处理有帮助（默认 512），不影响生成速度。macOS 的 Accelerate 默认已开；其它厂商用 `GGML_BLAS_VENDOR` 选，如 `AOCL_mt`、`Intel10_64lp` |
| Metal | macOS 默认开，`-DGGML_METAL=OFF` 关 | Apple GPU | 计算跑在 GPU 上 |
| CUDA | `-DGGML_CUDA=ON` | NVIDIA | 见 2.5 |
| Vulkan | `-DGGML_VULKAN=ON` | 跨厂商 GPU | 见 2.6 |
| HIP | `-DGGML_HIP=ON`，可加 `-DGPU_TARGETS=gfx1030` | AMD | `GPU_TARGETS` 可省，省了就按本机所有 GPU 编 |
| SYCL | 开关见官方 SYCL 文档 | Intel GPU | Data Center Max、Flex、Arc、核显 |
| CANN | `-DGGML_CANN=on` | 昇腾 NPU | 日志出现 `CANN model buffer size` 即生效 |
| MUSA | `-DGGML_MUSA=ON` | 摩尔线程 GPU | 多数 CUDA 编译选项可用，官方注明未充分测试 |
| ZenDNN | `-DGGML_ZENDNN=ON` | AMD EPYC CPU | 首次构建会自动下载并编译，约 5~10 分钟 |
| KleidiAI | `-DGGML_CPU_KLEIDIAI=ON` | Arm CPU | 只对 AArch64 / arm64 有效；运行时按 CPU 特性自动选内核 |
| OpenCL | `-DGGML_OPENCL=ON` | 较新的 Adreno GPU | 要先装 OpenCL 头文件和 ICD loader |
| OpenVINO | 构建见官方 OPENVINO.md | Intel CPU / GPU / NPU | 唯一支持 Intel NPU 的后端；运行时用 `GGML_OPENVINO_DEVICE` 选设备；会把 GGUF 量化权重重排或重新量化 |
| WebGPU | `-DGGML_WEBGPU=ON` | 支持 WebGPU 的设备与浏览器 | 依赖 Dawn |

### 2.4 Metal

macOS 上 Metal 默认开启，按 2.2 的常规命令编译即可。编译期关掉用 `-DGGML_METAL=OFF`；运行期不想走 GPU 用 `--n-gpu-layers 0`。Mac 上的完整实操放在 `./10-Apple-Silicon本地推理.md`。

### 2.5 CUDA

```bash
cmake -B build -DGGML_CUDA=ON
cmake --build build --config Release
```

常改的几处：

| 需求 | 做法 |
|---|---|
| 一个二进制拷到各种 CUDA 机器上跑 | 加 `-DGGML_NATIVE=OFF`；产物面向所有 CUDA GPU，可能需要即时编译 |
| `nvcc` 报 `Cannot find valid GPU for '-arch=native'` | 显式列架构：`-DCMAKE_CUDA_ARCHITECTURES="86;89"`，数字取自己 GPU 的 Compute Capability（如 RTX 4090 是 8.9，RTX 3080 Ti 是 8.6） |
| 机器上有多个 CUDA 版本 | `-DCMAKE_CUDA_COMPILER=/opt/cuda-11.7/bin/nvcc -DCMAKE_INSTALL_RPATH="/opt/cuda-11.7/lib64;\$ORIGIN" -DCMAKE_BUILD_WITH_INSTALL_RPATH=ON` |
| 指定 CCCL 版本 | `-DGGML_CUDA_CCCL_VERSION=vMAJOR.MINOR.PATCH`；CUB DeviceTopK 需要 3.4.3 以上，老版本走排序兜底 |

运行期环境变量：

| 变量 | 取值 | 作用 |
|---|---|---|
| `CUDA_VISIBLE_DEVICES` | 如 `-0` | 隐藏某个计算设备 |
| `CUDA_SCALE_LAUNCH_QUEUES` | 如 `4x` | 放大 CUDA 命令缓冲；多卡流水线并行时 prompt 处理吞吐提升明显 |
| `GGML_CUDA_CUBLAS_COMPUTE_TYPE` | `auto` / `f16` / `fp16` / `bf16` / `f32` / `fp32` | 覆盖 cuBLAS 默认的、面向速度优化的计算类型 |
| `GGML_CUDA_MMQ_PREC` | `auto` / `q8` / `q4` | NVFP4 / MXFP4 矩阵乘的激活精度。标成 W4A16 的层默认走 W4A8；设 `q4` 保留原生 W4A4，prompt 处理更快但牺牲精度 |
| `GGML_CUDA_ENABLE_UNIFIED_MEMORY` | `1` | Linux 上显存耗尽时换到系统内存，而不是崩溃；Windows 对应控制面板里的 System Memory Fallback |
| `GGML_CUDA_P2P` | 设置即开 | 多卡点对点访问，需驱动支持；某些主板 / BIOS（如开了 IOMMU）会崩溃或输出损坏 |

编译期性能选项：

| 选项 | 取值 | 默认 | 说明 |
|---|---|---|---|
| `GGML_CUDA_FORCE_MMQ` | Boolean | `false` | 没有 int8 tensor core 实现时也强制用自定义矩阵乘内核（影响 V100、CDNA、RDNA3+）；大批量更慢，显存更省 |
| `GGML_CUDA_FORCE_CUBLAS` | Boolean | `false` | 强制用 FP16 cuBLAS；可能数值溢出、显存更高；较新的数据中心卡上 prompt 处理可能更快 |
| `GGML_CUDA_FA_QUANTS` | `all` 或 `type_K-type_V;...` | `q4_0-q4_0;q8_0-q8_0;f16-f16;bf16-bf16` | 编译哪些 K/V 组合的 FlashAttention 内核；没编译的组合回退到 f16-f16 并告警。合法类型：`f16`、`bf16`、`q4_0`、`q4_1`、`q5_0`、`q5_1`、`q8_0`；f16-f16 总会编译 |
| `GGML_CUDA_FA_ALL_QUANTS` | Boolean | `false` | 已弃用，等价于 `GGML_CUDA_FA_QUANTS=all` |

AMD 走 HIP（Linux 示例，假设是 gfx1030 兼容的 GPU）：

```bash
HIPCXX="$(hipconfig -l)/clang" HIP_PATH="$(hipconfig -R)" \
    cmake -S . -B build -DGGML_HIP=ON -DGPU_TARGETS=gfx1030 -DCMAKE_BUILD_TYPE=Release \
    && cmake --build build --config Release -- -j 16
```

- 选卡用 `HIP_VISIBLE_DEVICES`。GPU 不在官方支持列表时，可设 `HSA_OVERRIDE_GFX_VERSION` 到相近型号（RDNA2 如 gfx1030 / gfx1031 / gfx1035 用 `10.3.0`，RDNA3 用 `11.0.0`），Windows 上不支持这个变量。
- 报 `cannot find ROCm device library` 时，在 `HIP_PATH` 下找含 `oclc_abi_version_400.bc` 的目录，设 `HIP_DEVICE_LIB_PATH=<该目录>` 后重新配置。

### 2.6 Vulkan

Linux：

```bash
# SPIRV-Headers 不一定随 Vulkan loader 的开发包带来，要单独装
sudo apt-get install libvulkan-dev glslc spirv-headers
vulkaninfo                        # 先确认无报错
cmake -B build -DGGML_VULKAN=1
cmake --build build --config Release
./build/bin/llama-cli -m "PATH_TO_MODEL" -p "Hi you how are you" -ngl 99
```

用 LunarG SDK 的注意：装完要在当前终端 `source` SDK 里的 `setup_env.sh`，否则构建失败，关掉终端后下次要重新 source。

Docker（不用自己装 SDK）：

```sh
docker build -t llama-cpp-vulkan --target light -f .devops/vulkan.Dockerfile .
docker run -it --rm -v "$(pwd):/app:Z" --device /dev/dri/renderD128:/dev/dri/renderD128 --device /dev/dri/card1:/dev/dri/card1 llama-cpp-vulkan -m "/app/models/YOUR_MODEL_FILE" -p "Building a website can be done in 10 simple steps:" -n 400 -e -ngl 33
```

Windows 三条路，最后一步都是 `cmake -B build -DGGML_VULKAN=ON` 加 `cmake --build build --config Release`：

| 环境 | 准备 |
|---|---|
| w64devkit | 装 Vulkan SDK；把 `glslc.exe`、`vulkan-1.lib`、`Include` 下的头文件拷进 w64devkit，并手写 `vulkan.pc` |
| Git Bash MINGW64 | Git、Visual Studio Community（勾 C++）、CMake、Vulkan SDK，全默认安装 |
| MSYS2 | UCRT 终端里 `pacman -S git mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-cmake mingw-w64-ucrt-x86_64-vulkan-devel mingw-w64-ucrt-x86_64-shaderc mingw-w64-ucrt-x86_64-spirv-headers` |

Mac 上的 Vulkan 是翻译层，两种驱动可用 `VK_ICD_FILENAMES` 热切换：MoltenVK 是 SDK 默认；KosmicKrisp 要在装 SDK 时勾选，再导出 `VK_ICD_FILENAMES=$VULKAN_SDK/share/vulkan/icd.d/libkosmickrisp_icd.json`（`VK_DRIVER_FILES` 同值）。构建时关掉 Metal：

```bash
cmake -B build -DGGML_VULKAN=1 -DGGML_METAL=OFF
cmake --build build --config Release
```

### 2.7 多后端共存的三条规则

- `-ngl 0` 不等于「完全不用 GPU」：部分计算仍可能走 GPU。彻底关用 `--device none`。
- 多数后端能同时编进去，比如 `-DGGML_CUDA=ON -DGGML_VULKAN=ON`。运行时用 `--device` 选设备，`--list-devices` 看清单。
- `GGML_BACKEND_DL` 把后端编成动态库、运行时加载，同一个二进制能跑在不同 GPU 的机器上。

## 3. 起一个服务并打通

```bash
./llama-server -m models/7B/ggml-model.gguf -c 2048
```

默认监听 `127.0.0.1:9931`，浏览器打开同一地址就是内置网页前端 Llama Chat。

```sh
curl --request POST \
    --url http://localhost:9931/completion \
    --header "Content-Type: application/json" \
    --data '{"prompt": "Building a website can be done in 10 simple steps:","n_predict": 128}'
```

容器里用环境变量代替命令行参数：

```yml
services:
  llamacpp-server:
    image: ghcr.io/ggml-org/llama.cpp:server
    ports:
      - 8080:8080
    volumes:
      - ./models:/models
    environment:
      LLAMA_ARG_MODEL: /models/my_model.gguf
      LLAMA_ARG_CTX_SIZE: 4096
      LLAMA_ARG_N_PARALLEL: 2
      LLAMA_ARG_ENDPOINT_METRICS: 1
      LLAMA_ARG_PORT: 8080
```

环境变量规则：

- 命令行和环境变量同时设置时，命令行优先。
- 布尔值接受 `true` / `1` / `on` / `enabled` 和 `false` / `0` / `off` / `disabled`。
- 字符串选项原样传值，如 `LLAMA_ARG_LOAD_MODE=mmap+mlock`。
- 走公司代理时，下载模型前 `export HTTPS_PROXY=http://proxy.example.com:8080`（以及 `HTTP_PROXY`）；`NO_PROXY` 里列的主机和回环地址直连。

## 4. llama-server 参数全表

共 14 组。`env` 列是该参数对应的环境变量，「—」表示官方文档没有给出。下面每组只给取值和取舍，完整原文看 `--help`。

### 4.1 模型加载

| 参数 | 默认值 | env | 说明与何时用 |
|---|---|---|---|
| `-m, --model FNAME` | 无 | `LLAMA_ARG_MODEL` | 本地 GGUF 路径 |
| `--ple, --shard FNAME,...` | 无 | `LLAMA_ARG_SHARD` | 额外的分片文件，逗号分隔、可多次给；路径可以不在同一个盘 |
| `-mu, --model-url URL` | 不用 | `LLAMA_ARG_MODEL_URL` | 从 URL 下载模型 |
| `-dr, --docker-repo [<repo>/]<model>[:quant]` | 不用 | `LLAMA_ARG_DOCKER_REPO` | 从 Docker Hub 拉模型；`repo` 默认 `ai/`，`:quant` 默认 `:latest` |
| `-hf, -hfr, --hf-repo <user>/<model>[:quant]` | 不用 | `LLAMA_ARG_HF_REPO` | 从 Hugging Face 拉。`quant` 不分大小写，默认 `Q4_K_M`；有 mmproj 会自动一起下，`--no-mmproj` 关掉。例：`ggml-org/GLM-4.7-Flash-GGUF:Q4_K_M` |
| `-hff, --hf-file FILE` | 不用 | `LLAMA_ARG_HF_FILE` | 指定仓库里的文件名，覆盖 `--hf-repo` 里的 quant |
| `-hft, --hf-token TOKEN` | 取 `HF_TOKEN` | `HF_TOKEN` | Hugging Face 访问令牌 |
| `--offline` | 关 | `LLAMA_ARG_OFFLINE` | 只用缓存、禁止联网 |
| `-lm, --load-mode MODE` | `auto` | `LLAMA_ARG_LOAD_MODE` | `auto`（设备不支持 mmap 就不特殊处理）/ `none` / `mmap` / `mlock`（锁在内存，不换出不压缩）/ `mmap+mlock` / `dio`（DirectIO，若可用） |
| `-lzm, --lazy-mode MODE` | `auto` | `LLAMA_ARG_LAZY_MODE` | 某些张量（如逐层 embedding）按需从磁盘读：`on` 需要 mmap；`auto` 只对大于 4 GiB 的张量生效；`off` 全部常驻 |
| `--check-tensors` | 关 | — | 加载时检查张量有没有非法值；转完模型先开一次 |
| `--override-kv KEY=TYPE:VALUE,...` | — | — | 覆盖模型元数据 |
| `-ot, --override-tensor <tensor name pattern>=<buffer type>,...` | — | `LLAMA_ARG_OVERRIDE_TENSOR` | 按张量名模式改 buffer 类型 |
| `--numa TYPE` | — | `LLAMA_ARG_NUMA` | `distribute`（均摊到所有节点）/ `isolate`（只在启动所在节点的 CPU 上开线程）/ `numactl`（用 numactl 给的 CPU 映射）。官方建议之前没开过就先清系统页缓存 |
| `--no-host` | 关 | `LLAMA_ARG_NO_HOST` | 绕过 host buffer，让额外的 buffer 可用 |
| `-cl, --cache-list` | — | — | 列出缓存里的模型 |
| `--lora FNAME` | — | — | LoRA 适配器，逗号分隔可多个 |
| `--lora-scaled FNAME:SCALE,...` | — | — | 带缩放系数加载 LoRA |
| `--lora-init-without-apply` | 关 | — | 只加载不应用，之后通过 `POST /lora-adapters` 应用 |
| `--control-vector FNAME` | — | — | 控制向量，可多个 |
| `--control-vector-scaled FNAME:SCALE,...` | — | — | 带缩放的控制向量 |
| `--control-vector-layer-range START END` | — | — | 控制向量作用的层范围，首尾都包含 |

### 4.2 GPU 卸载

| 参数 | 默认值 | env | 说明与何时用 |
|---|---|---|---|
| `-ngl, --gpu-layers, --n-gpu-layers N` | `auto` | `LLAMA_ARG_N_GPU_LAYERS` | 放进显存的最大层数：精确数字、`auto` 或 `all`。显存不够就调小，让一部分层留在内存 |
| `-dev, --device <dev1,dev2,..>` | — | `LLAMA_ARG_DEVICE` | 用哪些设备卸载，`none` 表示不卸载 |
| `--list-devices` | — | — | 打印可用设备后退出 |
| `-sm, --split-mode {none,layer,row,tensor}` | `layer` | `LLAMA_ARG_SPLIT_MODE` | `none` 只用一张卡；`layer` 按层切、KV 也分到各卡、流水线执行；`row` 按行切权重、并行执行；`tensor` 权重和 KV 都切、并行执行（实验性） |
| `-ts, --tensor-split N0,N1,N2,...` | — | `LLAMA_ARG_TENSOR_SPLIT` | 各卡承担的比例，如 `3,1` |
| `-mg, --main-gpu INDEX` | `0` | `LLAMA_ARG_MAIN_GPU` | `none` 模式下用哪张卡；`row` 模式下中间结果和 KV 放哪张卡 |
| `-fit, --fit [on\|off]` | `on` | `LLAMA_ARG_FIT` | 自动调整「没显式设置」的参数，让模型塞进设备内存 |
| `-fitt, --fit-target MiB0,MiB1,...` | `1024` | `LLAMA_ARG_FIT_TARGET` | `--fit` 给每张设备留的余量（MiB），单值广播到所有设备 |
| `-fitc, --fit-ctx N` | `4096` | `LLAMA_ARG_FIT_CTX` | `--fit` 能把上下文压到的最小值 |
| `-kvo, --kv-offload` / `-nkvo, --no-kv-offload` | 开 | `LLAMA_ARG_KV_OFFLOAD` | KV cache 放显存。显存紧、内存多时可以关 |
| `--repack` / `-nr, --no-repack` | 开 | `LLAMA_ARG_REPACK` | 权重重排 |
| `--op-offload` / `--no-op-offload` | 开 | — | host 上的张量运算卸载到设备 |
| `-cmoe, --cpu-moe` | 关 | `LLAMA_ARG_CPU_MOE` | MoE 的专家权重全部留在 CPU |
| `-ncmoe, --n-cpu-moe N` | — | `LLAMA_ARG_N_CPU_MOE` | 前 N 层的 MoE 专家权重留在 CPU |
| `--moe-cache-mib N` | `0`（关） | `LLAMA_ARG_MOE_CACHE_MIB` | 留在 CPU 的专家在 GPU 上的缓存大小（MiB）；多卡时按 `--tensor-split` 的比例分 |
| `--moe-cache-cpu-share F` | `0.00` | `LLAMA_ARG_MOE_CACHE_CPU_SHARE` | 缓存满了以后，缓存未命中的部分有多大比例由 CPU 直接算、不再上传 GPU，0~1 |
| `-ncffn, --n-cpu-ffn N` | — | `LLAMA_ARG_N_CPU_FFN` | 稠密模型前 N 层的 FFN 权重留在 CPU；MoE 用 `--n-cpu-moe` |
| `--rpc SERVERS` | — | `LLAMA_ARG_RPC` | RPC 服务器列表（`host:port`），把层分到远端机器 |

### 4.3 上下文、并行与缓存

| 参数 | 默认值 | env | 说明与何时用 |
|---|---|---|---|
| `-c, --ctx-size N` | `0`（取模型） | `LLAMA_ARG_CTX_SIZE` | 上下文长度。长上下文是 KV cache 膨胀的主因 |
| `-n, --predict, --n-predict N` | `-1`（不限） | `LLAMA_ARG_N_PREDICT` | 最大生成 token 数 |
| `-np, --parallel N` | `-1`（auto） | `LLAMA_ARG_N_PARALLEL` | 并发 slot 数。单人用保持 1，多 slot 会切分内存预算 |
| `-b, --batch-size N` | `2048` | `LLAMA_ARG_BATCH` | 逻辑最大批大小 |
| `-ub, --ubatch-size N` | `512` | `LLAMA_ARG_UBATCH` | 物理最大批大小。显存紧就调小 |
| `--keep N` | `0` | — | 超出上下文时保留多少初始 prompt token，`-1` = 全部 |
| `--swa-full` | 关 | `LLAMA_ARG_SWA_FULL` | 用全尺寸 SWA cache |
| `-kvu, --kv-unified` / `-no-kvu, --no-kv-unified` | slot 数为 auto 时开 | `LLAMA_ARG_KV_UNIFIED` | 所有序列共用一个 KV buffer |
| `--kv-unified-per-slot N` | 未设 | `LLAMA_ARG_KV_UNIFIED_PER_SLOT` | 每个并行 slot 的上下文上限。不带 `-c` 设置时，共享 KV 池按 `n_parallel*N` 分配 |
| `--cache-idle-slots` / `--no-cache-idle-slots` | 开 | `LLAMA_ARG_CACHE_IDLE_SLOTS` | 新任务到来时把空闲 slot 存进 prompt cache，用统一 KV 时再清掉；需要 `--cache-ram` |
| `-cram, --cache-ram N` | `8192` | `LLAMA_ARG_CACHE_RAM` | cache 最大容量（MiB）。官方原文：`0` 用于 decision models，`-1` 不限，`0` 关闭；`0` 有两处表述，以 `--help` 为准 |
| `-ctxcp, --ctx-checkpoints, --swa-checkpoints N` | `32` | `LLAMA_ARG_CTX_CHECKPOINTS` | 每个 slot 最多保存的上下文检查点数 |
| `-cms, --checkpoint-min-step N` | `8192` | `LLAMA_ARG_CHECKPOINT_MIN_SPACING_NT` | 检查点之间的最小 token 间隔，`0` = 无下限 |
| `-cb, --cont-batching` / `-nocb, --no-cont-batching` | 开 | `LLAMA_ARG_CONT_BATCHING` | 连续批处理（也叫动态批处理），多用户必开 |
| `--cache-prompt` / `--no-cache-prompt` | 开 | `LLAMA_ARG_CACHE_PROMPT` | prompt 缓存：只算与上次不同的后缀 |
| `--cache-reuse N` | `0` | `LLAMA_ARG_CACHE_REUSE` | 通过 KV 挪移复用缓存的最小块大小，需要开 prompt 缓存 |
| `-sps, --slot-prompt-similarity SIMILARITY` | `0.10` | — | 请求的 prompt 要和某个 slot 的 prompt 有多像才能复用该 slot，`0.0` = 关闭 |
| `--context-shift` / `--no-context-shift` | 关 | `LLAMA_ARG_CONTEXT_SHIFT` | 无限文本生成时是否做 context shift |
| `--slot-save-path PATH` | 关 | `LLAMA_ARG_SLOT_SAVE_PATH` | slot 的 KV cache 落盘路径 |
| `--warmup` / `--no-warmup` | 开 | — | 启动时空跑一次预热 |
| `--sleep-idle-seconds SECONDS` | `-1`（关） | — | 空闲多少秒后休眠，常驻机器上用来让出资源 |
| `-to, --timeout N` | `3600` | `LLAMA_ARG_TIMEOUT` | 服务读写超时（秒） |
| `--sse-ping-interval N` | `30` | `LLAMA_ARG_SSE_PING_INTERVAL` | SSE ping 间隔（秒），`-1` 关闭。长 prompt 处理期间靠它保持连接可观测 |
| `--rope-scaling {none,linear,yarn}` | 模型未指定则 `linear` | `LLAMA_ARG_ROPE_SCALING_TYPE` | RoPE 频率缩放方法 |
| `--rope-scale N` | — | `LLAMA_ARG_ROPE_SCALE` | 上下文按 N 倍扩展 |
| `--rope-freq-base N` | 取模型 | `LLAMA_ARG_ROPE_FREQ_BASE` | NTK-aware 缩放用的 RoPE 基频 |
| `--rope-freq-scale N` | — | `LLAMA_ARG_ROPE_FREQ_SCALE` | 上下文按 1/N 倍扩展 |
| `--yarn-orig-ctx N` | `0`（= 模型训练上下文） | `LLAMA_ARG_YARN_ORIG_CTX` | YaRN 的原始上下文长度 |
| `--yarn-ext-factor N` | `-1.00` | `LLAMA_ARG_YARN_EXT_FACTOR` | 外推混合系数，`0.0` = 完全插值 |
| `--yarn-attn-factor N` | `-1.00` | `LLAMA_ARG_YARN_ATTN_FACTOR` | 注意力幅度缩放 |
| `--yarn-beta-slow N` | `-1.00` | `LLAMA_ARG_YARN_BETA_SLOW` | 高维修正维度（alpha） |
| `--yarn-beta-fast N` | `-1.00` | `LLAMA_ARG_YARN_BETA_FAST` | 低维修正维度（beta） |

### 4.4 Flash Attention 与 KV cache 类型

| 参数 | 默认值 | env | 说明与何时用 |
|---|---|---|---|
| `-fa, --flash-attn [on\|off\|auto]` | `auto` | `LLAMA_ARG_FLASH_ATTN` | Flash Attention。长上下文时省内存、提速 |
| `-ctk, --cache-type-k TYPE` | `f16` | `LLAMA_ARG_CACHE_TYPE_K` | K cache 类型 |
| `-ctv, --cache-type-v TYPE` | `f16` | `LLAMA_ARG_CACHE_TYPE_V` | V cache 类型 |
| `--spec-draft-type-k, -ctkd, --cache-type-k-draft TYPE` | `f16` | `LLAMA_ARG_SPEC_DRAFT_CACHE_TYPE_K` | 草稿模型的 K cache 类型 |
| `--spec-draft-type-v, -ctvd, --cache-type-v-draft TYPE` | `f16` | `LLAMA_ARG_SPEC_DRAFT_CACHE_TYPE_V` | 草稿模型的 V cache 类型 |

允许值见第 5 节。

### 4.5 对话模板、Jinja、推理格式与上下文扩展

| 参数 | 默认值 | env | 说明与何时用 |
|---|---|---|---|
| `--jinja` / `--no-jinja` | 开 | `LLAMA_ARG_JINJA` | 用 Jinja 模板引擎渲染对话 |
| `--chat-template JINJA_TEMPLATE` | 模型元数据 | `LLAMA_ARG_CHAT_TEMPLATE` | 自定义模板，或内置模板名（见下表） |
| `--chat-template-file JINJA_TEMPLATE_FILE` | 模型元数据 | `LLAMA_ARG_CHAT_TEMPLATE_FILE` | 从文件读模板 |
| `--chat-template-kwargs STRING` | — | `LLAMA_ARG_CHAT_TEMPLATE_KWARGS` | 传给 JSON 模板解析器的额外参数，必须是合法 JSON 对象，如 `'{"key1":"value1","key2":"value2"}'` |
| `--skip-chat-parsing` / `--no-skip-chat-parsing` | 关 | `LLAMA_ARG_SKIP_CHAT_PARSING` | 强制用纯内容解析器：推理内容和工具调用原样留在 content 里，不做拆分 |
| `--reasoning-format FORMAT` | `auto` | `LLAMA_ARG_THINK` | `none`：思考留在 `message.content`；`deepseek`：放进 `message.reasoning_content`；`deepseek-legacy`：`content` 里保留 `<think>` 标签，同时填 `reasoning_content` |
| `-rea, --reasoning [on\|off\|auto]` | `auto`（从模板检测） | `LLAMA_ARG_REASONING` | 对话里是否启用思考 |
| `--reasoning-effort LEVEL` | `default` | `LLAMA_ARG_REASONING_EFFORT` | 传给对话模板的推理力度：`minimal`、`low`、`medium`、`high`、`xhigh`、`max` |
| `--reasoning-budget N` | `-1` | `LLAMA_ARG_THINK_BUDGET` | 思考 token 预算：`-1` 不限，`0` 立即结束，`N>0` 为预算 |
| `--reasoning-budget-message MESSAGE` | 无 | `LLAMA_ARG_THINK_BUDGET_MESSAGE` | 预算耗尽时注入到思考结束标签前的消息 |
| `--reasoning-preserve` / `--no-reasoning-preserve` | 开 | `LLAMA_ARG_REASONING_PRESERVE` | 在完整历史里保留推理轨迹，而不只是最后一条 assistant 消息；需模板声明 `supports_preserve_reasoning` |
| `--prefill-assistant` / `--no-prefill-assistant` | prefill 开启 | `LLAMA_ARG_PREFILL_ASSISTANT` | 最后一条消息是 assistant 时，把它当作回复的开头续写。官方原文另注明：设置该开关后末尾的 assistant 消息会被当成完整消息、不再 prefill。名字与说明读起来相反，行为以 `--help` 和实测为准 |
| `-sp, --special` | 关 | — | 输出特殊 token |
| `-e, --escape` / `--no-escape` | 开 | — | 处理转义序列（`\n`、`\r`、`\t`、`\'`、`\"`、`\\`） |
| `--spm-infill` | 关 | — | infill 用 Suffix/Prefix/Middle 模式，部分模型更认这个 |
| `-a, --alias STRING` | — | `LLAMA_ARG_ALIAS` | API 返回的模型别名，逗号分隔 |
| `--tags STRING` | — | `LLAMA_ARG_TAGS` | 模型标签，只做信息展示，不参与路由 |
| `--pooling {none,mean,cls,last,rank}` | 模型默认 | `LLAMA_ARG_POOLING` | embedding 的池化方式 |
| `--embd-normalize N` | `2` | — | `-1` 不归一化，`0` 最大绝对 int16，`1` taxicab，`2` euclidean，`>2` p-norm |
| `--embedding, --embeddings` | 关 | `LLAMA_ARG_EMBEDDINGS` | 只服务 embedding 场景，只能配专用 embedding 模型 |
| `--rerank, --reranking` | 关 | `LLAMA_ARG_RERANKING` | 开启重排端点 |
| `-r, --reverse-prompt PROMPT` | — | — | 交互模式下遇到该字符串就停 |
| `--tts-lang` | — | — | 语音合成的语言（ISO 639-1），按模型而定 |
| `--tts-voice` | — | — | 语音合成的音色，按模型而定 |

`--chat-template` 可用的内置模板名：`bailing`、`bailing-think`、`bailing2`、`chatglm3`、`chatglm4`、`chatml`、`command-r`、`deepseek`、`deepseek-ocr`、`deepseek2`、`deepseek3`、`exaone-moe`、`exaone3`、`exaone4`、`falcon3`、`gemma`、`gigachat`、`glmedge`、`gpt-oss`、`granite`、`granite-4.0`、`granite-4.1`、`grok-2`、`hunyuan-dense`、`hunyuan-moe`、`hunyuan-vl`、`kimi-k2`、`llama2`、`llama2-sys`、`llama2-sys-bos`、`llama2-sys-strip`、`llama3`、`llama4`、`megrez`、`minicpm`、`mistral-v1`、`mistral-v3`、`mistral-v3-tekken`、`mistral-v7`、`mistral-v7-tekken`、`monarch`、`openchat`、`orion`、`pangu-embedded`、`phi3`、`phi4`、`rwkv-world`、`seed_oss`、`smolvlm`、`solar-open`、`vicuna`、`vicuna-orca`、`yandex`、`zephyr`。

两条规则：默认只接受这些常用模板，除非把 `--jinja` 写在这个参数前面；指定了 suffix / prefix 时模板会被禁用。

### 4.6 语法与 JSON Schema 约束

| 参数 | 默认值 | env | 说明与何时用 |
|---|---|---|---|
| `--grammar GRAMMAR` | — | — | BNF 风格语法，样例在仓库 `grammars/` 目录。全局生效，所有请求都被约束 |
| `--grammar-file FNAME` | — | — | 从文件读语法 |
| `-j, --json-schema SCHEMA` | — | — | 全局 JSON Schema，如 `{"type": "object"}` |
| `-jf, --json-schema-file FILE` | — | — | 从文件读 Schema |

只要部分请求需要约束，别用这四个，改用 `/completion` 请求体里的 `grammar` / `json_schema`（见第 6 节）。

### 4.7 多模态投影

| 参数 | 默认值 | env | 说明与何时用 |
|---|---|---|---|
| `-mm, --mmproj FILE` | — | `LLAMA_ARG_MMPROJ` | 多模态投影器文件；用 `-hf` 时可省略 |
| `-mmu, --mmproj-url URL` | — | `LLAMA_ARG_MMPROJ_URL` | 投影器的下载 URL |
| `--mmproj-auto` / `--no-mmproj` / `--no-mmproj-auto` | 开 | `LLAMA_ARG_MMPROJ_AUTO` | 有投影器就用；配合 `-hf` 时最省事 |
| `--mmproj-offload` / `--no-mmproj-offload` | 开 | `LLAMA_ARG_MMPROJ_OFFLOAD` | 投影器卸载到 GPU |
| `-mmdev, --mmproj-device DEVICE` | 跟随 `--device` | `MTMD_BACKEND_DEVICE` | 投影器用哪个设备，`none` = 不卸载 |
| `--image-min-tokens N` | 取模型 | `LLAMA_ARG_IMAGE_MIN_TOKENS` | 每张图最少占多少 token，只对动态分辨率的视觉模型生效 |
| `--image-max-tokens N` | 取模型 | `LLAMA_ARG_IMAGE_MAX_TOKENS` | 每张图最多占多少 token，控制上下文预算 |
| `--mtmd-batch-max-tokens N` | `1024` | `LLAMA_ARG_MTMD_BATCH_MAX_TOKENS` | 编码图片时每批的图像 token 上限，内存紧就调小 |
| `--video-fps N` | `4.0` | `LLAMA_ARG_VIDEO_FPS` | 视频抽帧的目标帧率 |
| `--video-timestamp-interval N` | `5000` | `LLAMA_ARG_VIDEO_TIMESTAMP_INTERVAL` | 文本时间戳的间隔（毫秒） |
| `--video-ffmpeg-dir DIR` | 搜 `PATH` | `LLAMA_ARG_VIDEO_FFMPEG_DIR` | `ffmpeg` 和 `ffprobe` 所在目录 |
| `--media-path PATH` | 关 | — | 本地媒体目录，请求里可用 `file://` 相对路径引用 |
| `--media-allow-private-urls` | 关 | `LLAMA_ARG_MEDIA_ALLOW_PRIVATE_URLS` | 允许指向本地或私网地址的 http(s) 媒体 URL；默认只允许公网地址 |

### 4.8 投机解码

| 参数 | 默认值 | env | 说明与何时用 |
|---|---|---|---|
| `--spec-type <list>` | `none` | `LLAMA_ARG_SPEC_TYPE` | 逗号分隔的算法列表：`draft-simple`、`draft-eagle3`、`draft-mtp`、`draft-dflash`、`draft-dspark`、`draft-dflash2`、`draft-lilicorr`、`ngram-simple`、`ngram-map-k`、`ngram-map-k4v`、`ngram-mod`、`ngram-cache` |
| `--spec-draft-model, -md, --model-draft FNAME` | 不用 | `LLAMA_ARG_SPEC_DRAFT_MODEL` | 草稿模型 |
| `--spec-draft-hf, -hfd, -hfrd, --hf-repo-draft <user>/<model>[:quant]` | 不用 | `LLAMA_ARG_SPEC_DRAFT_HF_REPO` | 用法同 `--hf-repo`，对象是草稿模型 |
| `--spec-draft-n-max N` | `3` | `LLAMA_ARG_SPEC_DRAFT_N_MAX` | 每轮最多草拟几个 token |
| `--spec-draft-n-min N` | `0` | `LLAMA_ARG_SPEC_DRAFT_N_MIN` | 每轮最少草拟几个 token |
| `--spec-draft-n-ubatch N` | `0`（同 `--n-ubatch`） | `LLAMA_ARG_SPEC_DRAFT_N_UBATCH` | 草稿上下文的物理最大批大小，调小省显存 |
| `--spec-draft-p-split, --draft-p-split P` | `0.10` | `LLAMA_ARG_SPEC_DRAFT_P_SPLIT` | 投机解码的分裂概率 |
| `--spec-draft-p-min, --draft-p-min P` | `0.00` | `LLAMA_ARG_SPEC_DRAFT_P_MIN` | 投机的最小概率（贪心） |
| `--spec-draft-sampling {greedy,probabilistic}` | `greedy` | `LLAMA_ARG_SPEC_DRAFT_SAMPLING` | `greedy` 取 argmax；`probabilistic` 采样，由目标模型用拒绝采样验证 |
| `--spec-draft-backend-sampling` / `--no-spec-draft-backend-sampling` | 开 | `LLAMA_ARG_SPEC_DRAFT_BACKEND_SAMPLING` | 草稿采样卸载到后端 |
| `--spec-draft-ngl, -ngld, --gpu-layers-draft, --n-gpu-layers-draft N` | `auto` | `LLAMA_ARG_N_GPU_LAYERS_DRAFT` | 草稿模型的卸载层数：数字、`auto` 或 `all` |
| `--spec-draft-device, -devd, --device-draft <dev1,dev2,..>` | 跟随 `--device` | — | 草稿模型用哪些设备 |
| `--spec-draft-override-tensor, -otd, --override-tensor-draft` | — | — | 草稿模型的张量 buffer 覆盖 |
| `--spec-draft-threads, -td, --threads-draft N` | 同 `--threads` | — | 草稿模型生成时的线程数 |
| `--spec-draft-threads-batch, -tbd, --threads-batch-draft N` | 同 `--threads-draft` | — | 草稿模型批处理线程数 |
| `--spec-draft-cpu-moe, -cmoed, --cpu-moe-draft` | 关 | `LLAMA_ARG_SPEC_DRAFT_CPU_MOE` | 草稿模型的 MoE 权重留 CPU |
| `--spec-draft-n-cpu-moe, --spec-draft-ncmoe, -ncmoed, --n-cpu-moe-draft N` | — | `LLAMA_ARG_SPEC_DRAFT_N_CPU_MOE` | 草稿模型前 N 层的 MoE 权重留 CPU |
| `--spec-synth-len L` | — | `LLAMA_ARG_SPEC_SYNTH_LEN` | 目标平均合成接受长度（含目标 token），仅基准测试用 |
| `--spec-synth-rates P0,P1,...` | — | `LLAMA_ARG_SPEC_SYNTH_RATES` | 按位置给定的合成接受概率，仅基准测试用 |
| `--spec-default` | 关 | — | 启用默认的投机解码配置 |
| `-lcs, --lookup-cache-static FNAME` | — | — | 静态查找缓存，生成时不更新 |
| `-lcd, --lookup-cache-dynamic FNAME` | — | — | 动态查找缓存，生成时会更新 |

草稿模型的 CPU 亲和与优先级一族，默认都跟随主模型：`--spec-draft-cpu-mask, -Cd, --cpu-mask-draft M`、`--spec-draft-cpu-range, -Crd, --cpu-range-draft lo-hi`、`--spec-draft-cpu-strict, --cpu-strict-draft <0\|1>`、`--spec-draft-prio, --prio-draft N`（`0`，取值 0 到 3）、`--spec-draft-poll, --poll-draft <0\|1>`，以及对应的 batch 版本 `--spec-draft-cpu-mask-batch, -Cbd, --cpu-mask-batch-draft M`、`--spec-draft-cpu-strict-batch, --cpu-strict-batch-draft`、`--spec-draft-prio-batch, --prio-batch-draft N`、`--spec-draft-poll-batch, --poll-batch-draft`。

n-gram 类算法的三个旋钮（N 是查找用的 n-gram 长度，M 是草稿 m-gram 的长度）：

| 算法 | N | M | min-hits |
|---|---|---|---|
| `ngram-mod` | `--spec-ngram-mod-n-match N`，`24` | `--spec-ngram-mod-n-max N`，`64` | `--spec-ngram-mod-n-min N`，`48` |
| `ngram-simple` | `--spec-ngram-simple-size-n N`，`12` | `--spec-ngram-simple-size-m N`，`48` | `--spec-ngram-simple-min-hits N`，`1` |
| `ngram-map-k` | `--spec-ngram-map-k-size-n N`，`12` | `--spec-ngram-map-k-size-m N`，`48` | `--spec-ngram-map-k-min-hits N`，`1` |
| `ngram-map-k4v` | `--spec-ngram-map-k4v-size-n N`，`12` | `--spec-ngram-map-k4v-size-m N`，`48` | `--spec-ngram-map-k4v-min-hits N`，`1` |

### 4.9 采样参数

| 参数 | 默认值 | env | 说明与何时用 |
|---|---|---|---|
| `--samplers SAMPLERS` | `penalties;dry;top_n_sigma;top_k;typ_p;top_p;min_p;xtc;temperature` | — | 采样器的执行顺序，分号分隔 |
| `--sampler-seq, --sampling-seq SEQUENCE` | `edskypmxt` | — | 采样器顺序的简写 |
| `-s, --seed SEED` | `-1`（随机） | — | 固定种子才可复现 |
| `--temp, --temperature N` | `0.80` | `LLAMA_ARG_TEMPERATURE` | 温度。结构化输出调低 |
| `--top-k N` | `40` | `LLAMA_ARG_TOP_K` | 只从概率最高的 K 个里选，`0` 关闭 |
| `--top-p N` | `0.95` | `LLAMA_ARG_TOP_P` | 核采样，`1.0` 关闭 |
| `--min-p N` | `0.05` | `LLAMA_ARG_MIN_P` | 相对最高概率的最小阈值，`0.0` 关闭 |
| `--top-nsigma, --top-n-sigma N` | `-1.00` | — | `-1.0` 关闭 |
| `--xtc-probability N` | `0.00` | — | XTC 触发概率，`0.0` 关闭 |
| `--xtc-threshold N` | `0.10` | — | XTC 阈值，`1.0` 关闭 |
| `--typical, --typical-p N` | `1.00` | — | 局部典型采样，`1.0` 关闭 |
| `--repeat-last-n N` | `64` | — | 惩罚时回看的 token 数，`0` 关闭 |
| `--repeat-penalty N` | `1.00` | `LLAMA_ARG_REPEAT_PENALTY` | 重复惩罚，`1.0` 关闭 |
| `--presence-penalty N` | `0.00` | `LLAMA_ARG_PRESENCE_PENALTY` | 出现惩罚 |
| `--frequency-penalty N` | `0.00` | `LLAMA_ARG_FREQUENCY_PENALTY` | 频率惩罚 |
| `--dry-multiplier N` | `0.00` | — | DRY 乘数，`0.0` 关闭 |
| `--dry-base N` | `1.75` | — | DRY 基数 |
| `--dry-allowed-length N` | `2` | — | 重复序列超过这个长度才开始指数惩罚 |
| `--dry-penalty-last-n N` | `64` | — | DRY 回看的 token 数，`0` 关闭 |
| `--dry-sequence-breaker STRING` | 清空默认的 `'\n'`、`':'`、`'"'`、`'*'` | — | 追加序列断点；`none` 表示不用任何断点 |
| `--adaptive-target N` | `-1.00`（关） | — | adaptive-p：选概率靠近该值的 token，范围 0.0~1.0 |
| `--adaptive-decay N` | `0.90` | — | adaptive-p 的衰减率，范围 0.0~0.99；低则更敏感，高则更稳定 |
| `--dynatemp-range N` | `0.00` | — | 动态温度范围，最终温度落在 `[temperature - range, temperature + range]` |
| `--dynatemp-exp N` | `1.00` | — | 动态温度指数 |
| `--mirostat N` | `0` | — | `0` 关，`1` Mirostat，`2` Mirostat 2.0。开启后 top-k、top-p、typical 被忽略 |
| `--mirostat-lr N` | `0.10` | — | 学习率 eta |
| `--mirostat-ent N` | `5.00` | — | 目标熵 tau |
| `-l, --logit-bias TOKEN_ID(+/-)BIAS` | — | — | 抬高或压低某个 token，如 `15043+1`、`15043-1` |
| `--ignore-eos` | 关 | — | 忽略结束符继续生成（隐含把 EOS 的 logit 压到负无穷） |
| `-bs, --backend-sampling` | 关 | `LLAMA_ARG_BACKEND_SAMPLING` | 后端采样，实验性 |

注意默认值在两处文档里不一致：命令行表里 `--repeat-penalty` 默认 `1.00`，`/completion` 的说明里写 `1.1`。要行为确定就显式传参。

### 4.10 批处理与 CPU 亲和

| 参数 | 默认值 | env | 说明与何时用 |
|---|---|---|---|
| `-t, --threads N` | `-1` | `LLAMA_ARG_THREADS` | 生成阶段的 CPU 线程数 |
| `-tb, --threads-batch N` | 同 `--threads` | — | 批处理和 prompt 处理的线程数 |
| `-C, --cpu-mask M` | 空 | — | CPU 亲和掩码，任意长度的 16 进制 |
| `-Cr, --cpu-range lo-hi` | — | — | CPU 亲和范围，与 `--cpu-mask` 互补 |
| `--cpu-strict <0\|1>` | `0` | — | 严格 CPU 绑定 |
| `--prio N` | `0` | — | 进程 / 线程优先级：`-1` low、`0` normal、`1` medium、`2` high、`3` realtime |
| `--poll <0...100>` | `50` | — | 等待任务的轮询级别，`0` 不轮询 |
| `-Cb, --cpu-mask-batch M` | 同 `--cpu-mask` | — | 批处理阶段的亲和掩码 |
| `-Crb, --cpu-range-batch lo-hi` | — | — | 批处理阶段的亲和范围 |
| `--cpu-strict-batch <0\|1>` | 同 `--cpu-strict` | — | 批处理阶段的严格绑定 |
| `--prio-batch N` | `0` | — | 批处理阶段的优先级，0 到 3 |
| `--poll-batch <0\|1>` | 同 `--poll` | — | 批处理阶段是否轮询 |
| `--threads-http N` | `-1` | `LLAMA_ARG_THREADS_HTTP` | 处理 HTTP 请求的线程数 |

`-b` 与 `-ub` 见 4.3。逻辑批大小决定一次提交多少 token，物理批大小决定实际一次算多少；显存不够时降 `-ub`。

### 4.11 服务、鉴权与 CORS

| 参数 | 默认值 | env | 说明与何时用 |
|---|---|---|---|
| `--host HOST` | `127.0.0.1` | `LLAMA_ARG_HOST` | 监听地址，逗号分隔；也可以是以 `.sock` 结尾的 Unix socket 路径。给多个 TCP 地址时 `::` 只绑 IPv6；地址重叠的行为未定义 |
| `--port PORT` | `9931` | `LLAMA_ARG_PORT` | 端口 |
| `--reuse-port` | 关 | `LLAMA_ARG_REUSE_PORT` | 允许多个 socket 绑同一端口 |
| `--path PATH` | 空 | `LLAMA_ARG_STATIC_PATH` | 静态文件目录 |
| `--api-prefix PREFIX` | 空 | `LLAMA_ARG_API_PREFIX` | 路径前缀，不带结尾斜杠 |
| `--api-key KEY` | 无 | `LLAMA_API_KEY` | 鉴权 key，逗号分隔可多个 |
| `--api-key-file FNAME` | 无 | `LLAMA_ARG_API_KEY_FILE` | 从文件读 key，每行一个，`#` 开头是注释 |
| `--ssl-key-file FNAME` | — | `LLAMA_ARG_SSL_KEY_FILE` | PEM 编码的 SSL 私钥 |
| `--ssl-cert-file FNAME` | — | `LLAMA_ARG_SSL_CERT_FILE` | PEM 编码的 SSL 证书 |
| `--cors-origins ORIGINS` | `*` | `LLAMA_ARG_CORS_ORIGINS` | 允许的来源；特殊值 `localhost` 表示只允许同源（比如内置 UI） |
| `--cors-methods METHODS` | `GET, POST, DELETE, OPTIONS` | `LLAMA_ARG_CORS_METHODS` | 允许的方法 |
| `--cors-headers HEADERS` | `*` | `LLAMA_ARG_CORS_HEADERS` | 允许的头 |
| `--cors-credentials` / `--no-cors-credentials` | 开 | `LLAMA_ARG_CORS_CREDENTIALS` | 允许携带凭据。开启且来源是 `*` 时，会把请求的 Origin 原样回显并始终允许凭据 |
| `--ui, --webui` / `--no-ui, --no-webui` | 开 | `LLAMA_ARG_UI` | 内置聊天应用 Llama Chat。对外服务时关掉 |
| `--ui-config, --webui-config JSON` | — | `LLAMA_ARG_UI_CONFIG` | UI 的默认设置 |
| `--ui-config-file, --webui-config-file PATH` | — | `LLAMA_ARG_UI_CONFIG_FILE` | 从 JSON 文件读 UI 默认设置 |
| `--connect` | 关 | `LLAMA_ARG_CONNECT` | 实验性：用 llama-connect 开一条点对点隧道 |
| `--connect-code CODE` | 每次运行新生成 | `LLAMA_ARG_CONNECT_CODE` | 手动指定 40 个字符的连接码 |
| `--props` | 关 | `LLAMA_ARG_ENDPOINT_PROPS` | 允许通过 `POST /props` 修改全局属性 |
| `--models-dir PATH` | 关 | `LLAMA_ARG_MODELS_DIR` | router server 的模型目录 |
| `--models-preset PATH` | 关 | `LLAMA_ARG_MODELS_PRESET` | router server 的模型预设 INI 文件 |
| `--models-max N` | `4` | `LLAMA_ARG_MODELS_MAX` | router server 同时加载的模型数上限，`0` 不限 |
| `--models-memory-margin N` | `0`（关） | `LLAMA_ARG_MODELS_MEMORY_MARGIN` | 每张设备保留的显存（MiB）；新模型放不下就卸载最久未用的 |
| `--models-autoload` / `--no-models-autoload` | 开 | `LLAMA_ARG_MODELS_AUTOLOAD` | router server 自动加载模型 |

### 4.12 内置工具、MCP 与 Agent 模式

这一组都是实验性，官方反复提醒：不要在不可信环境里开。

| 参数 | 默认值 | env | 说明与何时用 |
|---|---|---|---|
| `--tools TOOL1,TOOL2,...` | 无 | `LLAMA_ARG_TOOLS` | 内置工具：`read_file`、`file_glob_search`、`grep_search`、`exec_shell_command`、`write_file`、`edit_file`、`get_info`；`all` 开全部 |
| `--tools-runtime OPTION` | `none`（宿主环境） | `LLAMA_ARG_TOOLS_RUNTIME` | 工具在哪跑：`docker:<image>`、`podman:<image>`（新建容器、全程复用、退出时清理）；`docker-container:<id>`、`podman-container:<id>`（用已有容器，退出时不停）；`ssh:<target>`（远程 POSIX 主机，需密钥认证和可信 host key） |
| `--allow-unauthenticated-tools` | 关 | `LLAMA_ARG_ALLOW_UNAUTHENTICATED_TOOLS` | 允许在非回环地址上不带 key 使用工具，只限可信网络 |
| `--mcp-servers-config PATH` | 无 | `LLAMA_ARG_MCP_SERVERS_CONFIG` | MCP 服务器定义文件（Cursor 兼容的 JSON） |
| `--mcp-servers-json JSON` | 无 | `LLAMA_ARG_MCP_SERVERS_JSON` | 内联的 MCP 服务器定义 JSON |
| `-ag, --agent` / `-no-ag, --no-agent` | 关 | `LLAMA_ARG_AGENT` | 一次打开 CORS 代理和全部内置工具 |
| `--ui-mcp-proxy, --webui-mcp-proxy` | 关 | `LLAMA_ARG_UI_MCP_PROXY` | MCP CORS 代理：让 Llama Chat 能访问不发 CORS 头的公网 MCP 服务器。默认拒绝本地和私网地址 |
| `--ui-mcp-proxy-allow-private-urls` | 关 | `LLAMA_ARG_UI_MCP_PROXY_ALLOW_PRIVATE_URLS` | 允许上面的代理访问本地或私网地址；能访问代理的人也就能访问你的内网 |

MCP 只支持 stdio 传输：服务器是子进程，从 stdin 读 JSON-RPC、往 stdout 写。启动方式：

```json
{
  "mcpServers": {
    "example": { "command": "/path/to/server", "args": [] }
  }
}
```

```sh
llama-server -m model.gguf --mcp-servers-config mcp.json
```

`mcpServers` 下每一项接受的键：

| 键 | 说明 |
|---|---|
| `command` | 要启动的可执行文件，必填；缺了该项会被跳过 |
| `args` | 参数数组 |
| `env` | 合并到父进程环境之上的环境变量 |
| `cwd` | 子进程工作目录 |
| `timeout_ms` | 单次工具调用的超时，默认 `30000` |

运行规则：每个服务器启动时拉起一次列出工具、随即停掉，有工具被调用时再按需拉起。工具以 `<server>_<tool>` 的名字暴露，和内置工具并列，在 Llama Chat 和 `GET /tools` 里都能看到。重名的工具被跳过。它和 `--tools` 相互独立，可以只有 MCP 工具。子进程和 server 同权限，只声明你信得过的命令。

CORS 的默认值随风险变：默认反射任意 Origin 并允许凭据；一旦开了 `--tools` 或 `--agent`（等于通过 API 暴露了文件读写），`--cors-origins` 默认改成 `localhost`。显式传 `--cors-origins` 可以覆盖这两种默认。

| 部署位置 | 官方建议 |
|---|---|
| 公网 | 设 API key，放到反向代理后面，`--cors-origins` 可选 |
| 局域网 | `--cors-origins` 设成前端的来源 |
| 同机 | `--cors-origins localhost` |

### 4.13 日志与指标

| 参数 | 默认值 | env | 说明与何时用 |
|---|---|---|---|
| `-h, --help, --usage` | — | — | 打印用法并退出 |
| `--version` | — | — | 显示版本和构建信息 |
| `--completion-bash` | — | — | 输出可 source 的 bash 补全脚本 |
| `--log-disable` | 关 | — | 关日志 |
| `--log-file FNAME` | — | `LLAMA_ARG_LOG_FILE` | 日志写文件 |
| `--log-jsonl` / `--no-log-jsonl` | 关 | `LLAMA_ARG_LOG_JSONL` | 每行一个 JSON 输出到 stdout，同时关闭彩色 |
| `--log-colors [on\|off\|auto]` | `auto` | `LLAMA_ARG_LOG_COLORS` | `auto` 在输出到终端时开彩色 |
| `-v, --verbose, --log-verbose` | — | — | 冗余度拉满，调试用 |
| `-lv, --verbosity, --log-verbosity N` | `3` | `LLAMA_ARG_LOG_VERBOSITY` | 高于该级别的消息被忽略：`0` 通用输出、`1` error、`2` warning、`3` info、`4` trace、`5` debug |
| `--log-prefix` / `--no-log-prefix` | — | `LLAMA_ARG_LOG_PREFIX` | 日志带前缀 |
| `--log-timestamps` / `--no-log-timestamps` | — | `LLAMA_ARG_LOG_TIMESTAMPS` | 日志带时间戳 |
| `--log-prompts-dir PATH` | 关 | — | prompt 落盘，仅调试用 |
| `--perf` / `--no-perf` | 关 | `LLAMA_ARG_PERF` | 打开 libllama 内部的性能计时 |
| `--metrics` | 关 | `LLAMA_ARG_ENDPOINT_METRICS` | Prometheus 兼容的指标端点 |
| `--slots` / `--no-slots` | 开 | `LLAMA_ARG_ENDPOINT_SLOTS` | slot 监控端点 |

### 4.14 一键预设

这些开关会联网下载权重，适合快速验证：

| 参数 | 使用的模型 |
|---|---|
| `--embd-gemma-default` | 默认的 EmbeddingGemma |
| `--fim-qwen-1.5b-default` | Qwen 2.5 Coder 1.5B |
| `--fim-qwen-3b-default` | Qwen 2.5 Coder 3B |
| `--fim-qwen-7b-default` | Qwen 2.5 Coder 7B |
| `--fim-qwen-7b-spec` | Qwen 2.5 Coder 7B 加 0.5B 草稿，投机解码 |
| `--fim-qwen-14b-spec` | Qwen 2.5 Coder 14B 加 0.5B 草稿，投机解码 |
| `--fim-qwen-30b-default` | Qwen 3 Coder 30B A3B Instruct |
| `--gpt-oss-20b-default` | gpt-oss-20b |
| `--gpt-oss-120b-default` | gpt-oss-120b |
| `--vision-gemma-4b-default` | Gemma 3 4B QAT |
| `--vision-gemma-12b-default` | Gemma 3 12B QAT |

## 5. KV cache 量化的取舍

KV cache 是上下文里每个 token 在每一层留下的 K、V 向量，大小与「层数 × 上下文长度 × KV 头数 × 每头维度」成正比，K 和 V 各占一半。f16 下每个元素 2 字节，长上下文时它常常比模型本身还占地方。

### 5.1 可选类型

`-ctk` 与 `-ctv` 允许的值（官方列表）：`f32`、`f16`、`bf16`、`f8_e4m3`、`q8_0`、`q4_0`、`q4_1`、`iq4_nl`、`q5_0`、`q5_1`。

| 类型 | 每元素比特（经验值） | 相对 f16 的体积 | 建议 |
|---|---|---|---|
| `f32` | 32 | 2 倍 | 只在排查精度问题时做对照 |
| `f16` / `bf16` | 16 | 1 倍 | 默认；内存够就别动 |
| `f8_e4m3`、`q8_0` | 8、约 8.5 | 约 1/2 | 基本无感，长上下文的第一步 |
| `q5_0`、`q5_1` | 约 6 | 约 3/8 | 折中档 |
| `iq4_nl` | 约 4 | 约 1/4 | 4 比特，非线性映射 |
| `q4_0`、`q4_1` | 约 4.5、约 5.5 | 约 3/10、约 1/3 | 最省。K、V 都用 `q4_0` 时，官方指南给的量级是比 f16 省约 75% |

量级参考（一份官方 Mac 指南的数据，9B 模型、128K 上下文）：f16 约 16 GB，`q8_0` 约 8 GB，`q4_0` 约 4 GB。

### 5.2 怎么取舍

- 先量化 K，再动 V。经验上 K 量化的损失远小于 V：K 用 `q8_0` 或 `q4_0` 基本无感，V 从 `q8_0` 起步，长上下文不够再试 `q4_0`。
- 量化 V 要配合 Flash Attention（经验上 V cache 的量化路径依赖 `-fa`），所以这两组参数一起给。
- CUDA 自建的用户注意：`GGML_CUDA_FA_QUANTS` 默认只编了部分 K/V 组合，用了没编的组合会回退 f16-f16 并告警，内存一点没省。
- 比特越低，长上下文里「捞针」类任务越容易掉准确率。上线前拿自己的长文档任务验证，不要只看聊天。

```bash
# 128K 上下文的省内存配置
llama-server -m model.gguf -ngl 99 -c 131072 -np 1 -fa on \
  --cache-type-k q4_0 --cache-type-v q4_0
```

| 场景 | 推荐 |
|---|---|
| 8K~32K 上下文，内存宽裕 | 保持 `f16` |
| 64K 以上，内存刚好 | K 用 `q8_0`，V 保持 `f16` 或 `q8_0` |
| 128K，内存紧 | K、V 都用 `q4_0`，`-np 1` |
| 输出质量可疑 | 先退回 `f16` 排除 KV 量化这个变量 |

## 6. 约束解码实操

约束解码的做法是：每一步采样前，把「按语法接下来不可能出现的 token」概率清零。模型于是只能输出合法结果。`llama-server` 提供两条路：BNF 风格的 grammar 和 JSON Schema。

请求级约束（推荐，只有需要的请求才付代价）：

```sh
curl --request POST \
  --url http://localhost:9931/completion \
  --header "Content-Type: application/json" \
  --data '{
    "prompt": "Extract the person as JSON.\nInput: Zhang San is 30 years old.\nOutput:",
    "json_schema": "{\"type\":\"object\",\"properties\":{\"name\":{\"type\":\"string\"},\"age\":{\"type\":\"integer\"}},\"required\":[\"name\",\"age\"]}",
    "n_predict": 128
  }'
```

三个写法（官方示例）：

| Schema | 含义 |
|---|---|
| `{}` | 任意合法 JSON |
| `{"type": "object"}` | 任意 JSON 对象 |
| `{"items": {"type": "string"}, "minItems": 10, "maxItems": 100}` | 10 到 100 个字符串的数组 |

规则与边界：

- Schema 的支持范围以仓库的 `tests/test-json-schema-to-grammar.cpp` 为准。用冷门关键字前先确认它被支持，不支持的关键字等于没写。
- 语法保证的是格式合法，不保证内容正确。Schema 约束下模型照样可能填错值，业务校验不能省。
- 候选被清空后概率在剩余 token 里重新归一。候选很少时温度基本不起作用，不用再调采样。
- 全局约束（4.6 的四个参数）对所有请求生效，混用聊天和其它任务时别开。
- OpenAI 兼容的对话路由里对应的是 schema 约束的 JSON response format，字段名以官方文档为准。
- 工具调用不在本文范围，见仓库 `docs/function-calling.md`；结构化输出的一般方法见 `../agent开发/08-结构化输出与流式.md`。

## 7. 多模态

多模态能力在 `libmtmd` 里，目前支持图像、音频、视频输入，官方标为实验性。支持的工具：`llama-cli`、`llama-server`（走 OpenAI 兼容的 `/chat/completions`）、`llama-mtmd-cli`（测试和开发用）。

两种加载方式：

```sh
# 用 -hf，投影器自动下载
llama-server -hf ggml-org/gemma-3-4b-it-GGUF

# 用本地文件，文本模型和投影器分开指定
llama-server -m gemma-3-4b-it-Q4_K_M.gguf --mmproj mmproj-gemma-3-4b-it-Q4_K_M.gguf

# 投影器不卸载到 GPU
llama-server -hf ggml-org/gemma-3-4b-it-GGUF --no-mmproj-offload

# 用 -hf 但不要多模态
llama-server -hf ggml-org/gemma-3-4b-it-GGUF --no-mmproj
```

要点：

- 投影器默认卸载到 GPU。
- 有的模型需要大上下文，比如 `-c 8192`。图片按 token 计费，上下文预算要把图像 token 算进去，上限由 `--image-max-tokens` 控制。
- OCR 模型对 prompt 和输入结构有专门要求（PaddleOCR-VL、GLM-OCR、Deepseek-OCR、Dots.OCR、HunyuanOCR），用法以各自的官方说明为准。
- 发多模态请求前，先查 `/models` 或 `/v1/models` 确认有 `multimodal` 能力。客户端不该在服务器没有该能力时发多模态字段。

原生 `/completion` 的多模态 prompt 是一个 JSON 对象：

```json
{ "prompt_string": "这张图里有什么？<__media__>", "multimodal_data": ["<base64>"] }
```

字符串里的媒体标记是占位符，数量必须和 `multimodal_data` 的元素数一致，数据按顺序替换进去。标记串（如 `<__media__>`）由 `libmtmd` 的默认标记函数给出。

预量化模型（默认多为 `Q4_K_M`，在 Hugging Face 的 ggml-org 页面）。把 `(tool_name)` 换成 `llama-server` 或 `llama-mtmd-cli`：

```sh
# 视觉
(tool_name) -hf ggml-org/gemma-3-4b-it-GGUF
(tool_name) -hf ggml-org/gemma-3-12b-it-GGUF
(tool_name) -hf ggml-org/gemma-3-27b-it-GGUF
(tool_name) -hf ggml-org/SmolVLM-Instruct-GGUF
(tool_name) -hf ggml-org/SmolVLM-256M-Instruct-GGUF
(tool_name) -hf ggml-org/SmolVLM-500M-Instruct-GGUF
(tool_name) -hf ggml-org/SmolVLM2-2.2B-Instruct-GGUF
(tool_name) -hf ggml-org/SmolVLM2-256M-Video-Instruct-GGUF
(tool_name) -hf ggml-org/SmolVLM2-500M-Video-Instruct-GGUF
(tool_name) -hf ggml-org/pixtral-12b-GGUF
(tool_name) -hf ggml-org/Qwen2-VL-2B-Instruct-GGUF
(tool_name) -hf ggml-org/Qwen2-VL-7B-Instruct-GGUF
(tool_name) -hf ggml-org/Qwen2.5-VL-3B-Instruct-GGUF
(tool_name) -hf ggml-org/Qwen2.5-VL-7B-Instruct-GGUF
(tool_name) -hf ggml-org/Qwen2.5-VL-32B-Instruct-GGUF
(tool_name) -hf ggml-org/Qwen2.5-VL-72B-Instruct-GGUF
(tool_name) -hf ggml-org/Mistral-Small-3.1-24B-Instruct-2503-GGUF   # IQ2_M 量化
(tool_name) -hf ggml-org/InternVL2_5-1B-GGUF
(tool_name) -hf ggml-org/InternVL2_5-4B-GGUF
(tool_name) -hf ggml-org/InternVL3-1B-Instruct-GGUF
(tool_name) -hf ggml-org/InternVL3-2B-Instruct-GGUF
(tool_name) -hf ggml-org/InternVL3-8B-Instruct-GGUF
(tool_name) -hf ggml-org/InternVL3-14B-Instruct-GGUF
(tool_name) -hf ggml-org/Llama-4-Scout-17B-16E-Instruct-GGUF
(tool_name) -hf ggml-org/moondream2-20250414-GGUF
(tool_name) -hf ggml-org/gemma-4-E2B-it-GGUF
(tool_name) -hf ggml-org/gemma-4-E4B-it-GGUF
(tool_name) -hf ggml-org/gemma-4-26B-A4B-it-GGUF
(tool_name) -hf ggml-org/gemma-4-31B-it-GGUF

# 音频
(tool_name) -hf ggml-org/ultravox-v0_5-llama-3_2-1b-GGUF
(tool_name) -hf ggml-org/ultravox-v0_5-llama-3_1-8b-GGUF
(tool_name) -hf ggml-org/Voxtral-Mini-3B-2507-GGUF
(tool_name) -hf ggml-org/Qwen3-ASR-0.6B-GGUF
(tool_name) -hf ggml-org/Qwen3-ASR-1.7B-GGUF

# 音视频混合输入
(tool_name) -hf ggml-org/Qwen2.5-Omni-3B-GGUF
(tool_name) -hf ggml-org/Qwen2.5-Omni-7B-GGUF
(tool_name) -hf ggml-org/Qwen3-Omni-30B-A3B-Instruct-GGUF
(tool_name) -hf ggml-org/Qwen3-Omni-30B-A3B-Thinking-GGUF
(tool_name) -hf ggml-org/gemma-4-E2B-it-GGUF
(tool_name) -hf ggml-org/gemma-4-E4B-it-GGUF
```

Qwen2-Audio 和 SeaLLM-Audio 没有预量化版本，官方给的理由是效果很差。

## 8. 投机解码

机制：一个小模型（草稿模型）先一口气猜 N 个 token，大模型用一次批量前向同时验证。猜对几个就一次多出几个 token，猜错的位次由大模型自己的输出顶替。贪心解码下最终结果和大模型单独生成一致，变的只是速度。

什么时候快：大模型解码一个 token 受内存带宽限制，算力有富余，多验证几个几乎不加时间。草稿模型越小、和主模型越同源、输出越有规律（代码、格式化文本、改写），接受率越高。什么时候别用：并发批很大、GPU 算力已经吃满时，验证的额外计算没有富余可用。

```bash
# 草稿模型路线
llama-server -m model.gguf --spec-type draft-simple -md draft.gguf --spec-draft-n-max 3

# 不用草稿模型，从上下文里找重复的 n-gram（适合摘要、改写、RAG 这类大量复述输入的任务）
llama-server -m model.gguf --spec-type ngram-simple

# 直接用官方配好的组合，会联网下载权重
llama-server --fim-qwen-7b-spec
```

调参顺序：先用默认的 `--spec-draft-n-max 3`；草稿模型小、接受率高再加大。显存紧就降 `--spec-draft-n-ubatch`。想知道理论收益，用 `--spec-synth-rates` 给定接受率做基准，不用真跑草稿模型。

## 9. 量化：类型选择、imatrix 与质量体积

### 9.1 类型选择

| 类型 | 每权重比特（经验值） | 相对 F16 体积 | 何时用 |
|---|---|---|---|
| F16 / BF16 | 16 | 100% | 做基线、测困惑度 |
| `Q8_0` | 约 8.5 | 约 53% | 几乎无损，内存够就要它 |
| `Q6_K` | 约 6.6 | 约 41% | 质量优先 |
| `Q5_K_M` | 约 5.7 | 约 36% | 质量和体积的折中 |
| `Q4_K_M` | 约 4.85 | 约 30% | 默认甜点，`-hf` 的默认档 |
| `Q3_K_M` | 约 3.9 | 约 24% | 内存吃紧时的退路 |
| `IQ2_M` | 约 2.7 | 约 17% | 极限压缩，需要重要性矩阵，质量损失开始明显 |

### 9.2 imatrix 流程

imatrix（重要性矩阵）是一份「哪些输入通道更要紧」的统计。低比特量化时每个权重只能分到很少的比特，按通道重要性来决定精度分配，比一律对待要准。I 量化（`IQ*`）通常都要它。流程四步：

1. 准备校准文本。和你实际用途同分布：代码助手用代码，中文对话用中文。量级上几百 KB 到几 MB 就够（经验）。
2. 生成矩阵。用量化工具的 imatrix 模式让模型把校准文本跑一遍，输出统计文件。
3. 带矩阵量化。量化时传入上一步的产物。
4. 验收。用困惑度对比不带矩阵的版本。

命令行和参数以仓库内量化工具的 README 为准，本文资料没有覆盖，不在这里列。

### 9.3 质量与体积对照

体积算例：文件大小 ≈ 参数量 × 每权重比特 ÷ 8。以 9B 模型为例：

| 量化 | 计算 | 体积 |
|---|---|---|
| F16 | 9 × 16 ÷ 8 | 约 18 GB |
| `Q8_0` | 9 × 8.5 ÷ 8 | 约 9.6 GB |
| `Q4_K_M` | 9 × 4.85 ÷ 8 | 约 5.5 GB |
| `Q3_K_M` | 9 × 3.9 ÷ 8 | 约 4.4 GB |
| `IQ2_M` | 9 × 2.7 ÷ 8 | 约 3.0 GB |

质量上的一般顺序（经验）：F16 ≈ `Q8_0` > `Q6_K` ≈ `Q5_K_M` > `Q4_K_M` > `Q3_K_M` > `IQ2_M`。7B 以上的模型，`Q4_K_M` 往往是性价比拐点；再往下每省 1 GB 都要拿质量换。体积不只影响能不能装下，还决定解码速度，见第 10 节。

## 10. 基准与困惑度怎么读

推理有两个阶段，读数时必须分开看：

| 阶段 | 干什么 | 瓶颈 | 谁在乎 |
|---|---|---|---|
| prompt 处理（prefill） | 把输入的 token 一次算完，填 KV cache | 算力，批越大越能跑满 | RAG、长文档、Agent 的首轮等待 |
| 生成（decode） | 一个一个往外吐 token | 内存带宽，每步要把权重读一遍 | 聊天、写作的出字速度 |

三个推论：

- 模型越小、量化越狠，decode 越快，因为每步读的字节更少。
- 上下文越长，decode 越慢，因为每步要多读 KV cache。
- 换更快的内存比换更强的算力更能提升 decode；prefill 则相反。

自己测的办法：

- 服务端：`/completion` 的响应里 `timings` 带生成速度（如 `predicted_per_second`），请求时设 `"timings_per_token": true` 可以每 token 都带。
- 启动加 `--perf` 打开内部计时，加 `--metrics` 暴露 Prometheus 兼容指标，接进看板的方式见 `../agent开发/11-可观测性与追踪.md`。
- 仓库自带的基准工具是 `llama-bench`。它分别报 prompt 处理和生成两类吞吐，并随批大小变化。参数以官方说明为准。读数时只对比同一台机器、同一模型、同一种量化的结果。

困惑度（PPL）是模型在校准文本上的平均负对数似然取指数，越低越好。用法：

- 只在同一模型的不同量化之间比，不跨模型比。
- 校准文本要贴近你的用途。
- 看的是相对变化：`Q4_K_M` 对 F16 的增幅很小就可以留，`IQ2` 档位的增幅才需要认真评估（经验）。评估工具的参数同样以官方说明为准。

## 11. 端点全表与 OpenAI 兼容

`llama-server` 是基于 httplib 和 nlohmann::json 的纯 C/C++ HTTP 服务，带一套 REST API 和内置聊天应用。能力清单：F16 与量化模型在 GPU / CPU 上推理、并行解码（多用户）、连续批处理、多模态、OpenAI 兼容的 chat completions / responses / embeddings 路由、Anthropic Messages API 兼容的对话、重排端点、监控端点、Schema 约束的 JSON 响应、assistant 消息预填（类似 Claude API）、面向几乎所有模型的函数调用、投机解码。

| 方法 | 路径 | 用途 | 备注 |
|---|---|---|---|
| `GET` | `/health`、`/v1/health` | 健康检查 | 公开，不校验 key。加载中返回 503 和 `{"error": {"code": 503, "message": "Loading model", "type": "unavailable_error"}}`；就绪返回 200 和 `{"status": "ok" }` |
| `POST` | `/completion` | 给 `prompt` 返回补全 | 非 OpenAI 格式，OpenAI 客户端用 `/v1/completions` |
| `POST` | `/tokenize` | 文本转 token | 入参 `content`（必填）、`add_special`（默认 `false`）、`parse_special`（默认 `true`）、`with_pieces`（默认 `false`） |
| `POST` | `/detokenize` | token 转文本 | 入参 `tokens` |
| `POST` | `/apply-template` | 只套对话模板，不推理 | 入参 `messages`，格式同 `/v1/chat/completions`；返回 `prompt` 字段。可以改写后再发给 `/completion` |
| `POST` | `/embedding` | 生成向量 | 非 OpenAI 格式，用 `/v1/embeddings`。入参 `content`、`embd_normalize`；支持多模态 |
| `POST` | `/reranking` | 重排 | 非 OpenAI 格式。别名 `/rerank`、`/v1/rerank`、`/v1/reranking` |
| `POST` | `/tts` | 文本转语音 | 返回原始音频字节，默认 `audio/wav` |
| `POST` | `/infill` | 代码填空 | 以流返回；接受 `/completion` 的全部选项 |
| `POST` | `/v1/chat/completions` | 对话 | OpenAI 兼容，多模态也走这里 |
| — | `/v1/models`、`/models` | 模型列表与能力 | 可查 `multimodal` 能力 |
| `POST` | `/props` | 修改全局属性 | 需要启动时开 `--props` |
| `POST` | `/lora-adapters` | 运行时应用 LoRA | 配合 `--lora-init-without-apply` |
| `GET` | `/tools` | 已注册的工具 | 内置工具和 MCP 工具都在 |
| — | slot 监控端点 | 各 slot 状态 | 默认开启，`--no-slots` 关 |
| — | metrics 端点 | Prometheus 兼容指标 | 需要开 `--metrics` |

模型路径用 `/props` 查；响应里的 `model` 是别名。

### 11.1 `/completion` 的请求字段

prompt 与控制：

| 字段 | 默认值 | 说明 |
|---|---|---|
| `prompt` | 必填 | 字符串、token 数组、混合数组，或含多模态数据的 JSON 对象；也接受数组形式的多条 prompt，结果也是数组 |
| `n_predict` | `-1` | 最多生成多少 token，`-1` 不限。`0` 时不生成，只把 prompt 算进缓存。最后一个 token 是残缺多字节字符时可能略超上限 |
| `n_indent` | `0` | 生成文本的最小行缩进，代码补全用 |
| `n_keep` | `0` | 超出上下文时保留多少 prompt token，不含 BOS；`-1` = 全部 |
| `n_cmpl` | — | 每个 prompt 生成几条补全 |
| `n_cache_reuse` | `0` | 通过 KV 挪移复用缓存的最小块大小 |
| `stream` | 关 | 用 SSE 逐 token 返回。流式模式下结束前只返回 `content`、`tokens`、`stop` |
| `stop` | `[]` | 停止词数组。停止词不会出现在结果里，下一轮要自己补回 prompt |
| `id_slot` | `-1` | 指定处理该任务的 slot，`-1` 分给空闲 slot |
| `cache_prompt` | `true` | 复用上次的 KV cache，只算不同的后缀。不同批大小下 logits 不保证逐位一致，开启后结果可能不确定 |
| `return_tokens` | `false` | 在 `tokens` 字段返回原始 token id |
| `timings_per_token` | `false` | 每个响应都带处理速度 |
| `return_progress` | `false` | 流式模式下带 prompt 处理进度 `prompt_progress`：`total`、`cache`、`processed`、`time_ms`。整体进度是 `processed/total`，计时进度是 `(processed-cache)/(total-cache)` |
| `sse_ping_interval` | 服务端设置 | 本请求的 SSE ping 间隔（秒），`-1` 关闭 |
| `response_fields` | — | 只返回指定字段；带斜杠的字段会被展开，如 `generation_settings/n_predict` |
| `lora` | — | 本请求应用的 LoRA 列表，每项含 `id` 和 `scale`，如 `[{"id": 0, "scale": 0.5}]`。没列出的适配器 scale 为 `0.0`。LoRA 配置不同的请求不会被合批 |
| `ignore_eos` | `false` | 忽略结束符 |
| `seed` | `-1` | `-1` 为随机 |
| `t_max_predict_ms` | `0` | 生成阶段的时间上限（毫秒），从第一个 token 起算，且已出现过换行才触发。FIM 场景用 |
| `grammar` / `json_schema` | 无 | 请求级约束 |
| `logit_bias` | `[]` | 如 `[[15043,1.0]]`；`[[15043,false]]` 表示禁止该 token；也可传字符串，如 `[["Hello, World!",-0.5]]`；兼容 OpenAI 的对象写法 |
| `n_probs` | `0` | 大于 0 时返回每步前 N 个 token 的概率 |
| `min_keep` | `0` | 大于 0 时强制采样器至少返回 N 个候选 |
| `post_sampling_probs` | — | 返回采样链之后、前 `n_probs` 个 token 的概率 |

BOS 的插入规则：prompt 是字符串，或数组首元素是字符串，并且模型的 `tokenizer.ggml.add_bos_token` 为 `true` 时，开头自动加 BOS。

采样字段（字段名与命令行同名，下列为端点说明里的默认值）：

| 字段 | 默认值 | 字段 | 默认值 |
|---|---|---|---|
| `temperature` | `0.8` | `repeat_penalty` | `1.1` |
| `dynatemp_range` | `0.0` | `repeat_last_n` | `64` |
| `dynatemp_exponent` | `1.0` | `presence_penalty` | `0.0` |
| `top_k` | `40` | `frequency_penalty` | `0.0` |
| `top_p` | `0.95` | `mirostat` / `mirostat_tau` / `mirostat_eta` | `0` / `5.0` / `0.1` |
| `min_p` | `0.05` | `dry_multiplier` / `dry_base` / `dry_allowed_length` / `dry_penalty_last_n` | `0.0` / `1.75` / `2` / `64` |
| `typical_p` | `1.0` | `dry_sequence_breakers` | `['\n', ':', '"', '*']` |
| `xtc_probability` / `xtc_threshold` | `0.0` / `0.1`（大于 `0.5` 即关闭 XTC） | `samplers` | `["dry", "top_k", "typ_p", "top_p", "min_p", "xtc", "temperature"]` |

`samplers` 是数组，按顺序执行；没列的采样器不生效，列了两次就执行两次。`dry_sequence_breakers` 只接受字符串数组，最多 64 个不同断点，重复的忽略。

响应字段：

| 字段 | 含义 |
|---|---|
| `content` | 补全文本，不含停止词；流式模式下是下一个 token |
| `tokens` | 原始 token id，`return_tokens` 或 `stream` 为真时填充 |
| `stop` | 布尔，流式模式下判断生成是否结束，和入参的 `stop` 数组无关 |
| `stop_type` | `none` 生成中；`eos` 遇到结束符；`limit` 达到 `n_predict`；`word` 遇到停止词 |
| `stopping_word` | 触发停止的词，没触发为空 |
| `timings` | 计时信息，含 `predicted_per_second` |
| `tokens_cached` | prompt 里复用了多少 token |
| `tokens_evaluated` | prompt 实际算了多少 token |
| `truncated` | 上下文是否被超出 |
| `generation_settings` | 实际生效的选项，含 `n_ctx`、`model`；可能和入参不同（非法值被过滤、字符串被转成 token） |
| `model`、`prompt` | 模型别名、处理后的 prompt（可能加了特殊 token） |
| `completion_probabilities` | `n_probs` 大于 0 时，每个 token 的 `top_logprobs`（最多 `n_probs` 项）。开了 `post_sampling_probs` 后 `logprob` 换成 `prob`，`top_logprobs` 换成 `top_probs`，项数可能少于 `n_probs` |

流式响应用 SSE，但浏览器的 `EventSource` 不支持 POST，得自己发请求。

### 11.2 向量与重排

独立命令行工具 `llama-embedding`，输出空格分隔的浮点数：

```bash
./llama-embedding -m ./path/to/model --pooling mean --log-disable -p "Hello World!" 2>/dev/null
```

| 参数 | 取值 | 说明 |
|---|---|---|
| `--embd-normalize` | `-1` 不归一化；`0` 最大绝对 int16；`1` taxicab；`2` euclidean（默认）；`>2` p-norm | 归一化方式 |
| `--embd-output-format` | `''`（默认）；`array`；`json`（OpenAI 风格）；`json+`（多一个余弦相似度矩阵）；`raw` | 输出格式 |
| `--embd-separator` | `"\n"`（默认），可自定义 | 一次输入多条文本时的分隔符 |

```bash
./llama-embedding -p 'Castle<#sep#>Stronghold<#sep#>Dog<#sep#>Cat' --pooling mean \
  --embd-separator '<#sep#>' --embd-normalize 2 --embd-output-format '' \
  -m './path/to/model.gguf' --n-gpu-layers 99 --log-disable 2>/dev/null
```

重排需要重排模型（如 `bge-reranker-v2-m3`），并加 `--embedding --pooling rank` 或 `--reranking`。文档放在哪个键决定格式：`texts` 是 TEI 格式，`documents` 支持 Jina 格式的多模态。

```shell
curl http://127.0.0.1:9931/v1/rerank \
    -H "Content-Type: application/json" \
    -d '{
        "query": "What is machine learning?",
        "texts": [
            "Machine learning is a subset of artificial intelligence.",
            "A python is a large snake."
        ],
        "return_text": true
    }' | jq
```

| 项 | TEI 格式（`query` + `texts`） | Jina 格式（`query` + `documents`） |
|---|---|---|
| 多模态 | 否 | 是。`query` 和每个文档可传 `{"text": string \| [strings], "image": url \| data-uri \| raw-base64 \| [urls]}`，所有键可选，纯字符串等于 `{"text": "..."}` |
| 选项 | `return_text: true` 回显原文 | `top_n`（默认全部）、`model`（回显） |
| 返回 | 裸数组 `[{index, score}]`，可带 `text` | 包了 `model`、`object`、`usage`、`results` 的对象；`usage.prompt_tokens` 是所有打分对的 `tokens_evaluated` 之和；`results` 为 `[{index, relevance_score}]` |

两种都按分数降序、截断到 `top_n`，分数是 `[0, 1]` 的匹配概率。图片不会出现在任何返回里。输入上限：双向编码器类的重排模型（如 `bge-reranker-v2-m3`）必须把整个 prompt 塞进 `--ubatch-size`，放不下就调大它；因果解码器类的重排模型（如 `Qwen3-VL-Reranker`）没有这个限制。

### 11.3 语音合成与代码填空

`/tts` 返回音频字节而不是 JSON：

```shell
curl -X POST http://127.0.0.1:9931/tts \
    -H "Content-Type: application/json" \
    -d '{"input": "Hello, this is a test."}' \
    -o output.wav

# 参考音频用 multipart 上传
curl -X POST http://127.0.0.1:9931/tts \
    -F "input=Hello, this is a test." \
    -F "speaker_ref=@/path/to/speaker-reference.wav;type=audio/wav" \
    -o output.wav
```

| 字段 | 说明 |
|---|---|
| `input` | 要读的文本，别名 `prompt` |
| `lang` | 语言代码（依模型，如 `en`、`zh`） |
| `raw_prompt` | 为 `true` 时 `input` 原样交给模型，跳过模板的文本预处理（如 Kokoro 直接吃音素串）。默认 `false` |
| `voice` | 音色，取 `GET /props` 列出的 `voices`。有预置音色的模型在不给 `voice` 和 `speaker_ref` 时用第一个 |
| `speaker_ref_b64` | base64 的参考音频，用于声音克隆。也可以用 `multipart/form-data` 传 `speaker_ref` 文件，两者都给时文件优先。没有音色编码器的模型会拒绝 |
| `speaker_ref_text` | 参考音频的文字稿，部分模型会放进 prompt |
| `top_k`、`top_p` | 骨干采样器和声码预测器的采样参数；`0` 或不传则沿用服务端的 `--top-k`、`--top-p` |
| `temperature` | `0` 为贪心；不传则骨干沿用 `--temp` |
| `repeat_penalty` | 整段生成上的重复惩罚，默认 `1.05`。不加的话骨干可能循环重复合成同一句 |
| `seed` | `-1` 为随机；固定它可复现 |
| `speed` | 相对语速，默认 `1.0` |
| `loudness` | 目标响度（LUFS），默认 `0.0` |
| `cfg_scale` | 音频码的无分类器引导强度，`1.0` 关闭，默认 `0.0` |
| `flow_steps` | flow-matching 求解器的步数，`1` 到 `1024`，默认 `0`。越少越快、越不准 |
| `n_predict` | 最多生成多少音频帧，多数模型上限 `512` |
| `response_format` | `wav`（默认）、`pcm`、`pcm16` |
| `stream` | 边生成边流式返回 |

`speed`、`loudness`、`cfg_scale`、`flow_steps` 只有部分模型支持，不支持的模型遇到非默认值返回 400。官方强烈建议总是提供参考音色，否则效果会下降。

`/infill` 的入参：`input_prefix`、`input_suffix`、`input_extra`（`{"filename": string, "text": string}` 对象数组，插在 FIM 前缀之前）、`prompt`（加在 `FIM_MID` 之后）。模型有 `FIM_REPO` 和 `FIM_FILE_SEP` token 时用仓库级模式：

```txt
<FIM_REP>myproject
<FIM_SEP>{chunk 0 filename}
{chunk 0 text}
<FIM_SEP>filename
<FIM_PRE>[input_prefix]<FIM_SUF>[input_suffix]<FIM_MID>[prompt]
```

没有这两个 token 时，额外上下文直接拼在最前面。

## 12. 从 HF 模型转 GGUF

先别急着转。`-hf` 能直接拉现成的 GGUF，`ggml-org` 页面下有大量预量化模型。自己转只在这两种情况：没有官方 GGUF 仓库，或者要自己控制量化档位和 imatrix。

流程（机制）：拉原始仓库，用官方转换脚本把权重和分词器写成 GGUF（先出高精度版本），再用量化工具压到目标类型。转换脚本和量化工具的参数本文资料没有覆盖，以仓库内对应的 README 为准。

转完必须做四项校验，都用得到前面的端点和参数：

| 检查 | 做法 | 不对时怎么修 |
|---|---|---|
| 张量数据 | 启动加 `--check-tensors` | 回到转换步骤，检查源权重是否完整 |
| 分词 | `POST /tokenize`，带 `"with_pieces": true`，看 token 切分和特殊 token | `--override-kv` 改 `tokenizer.ggml.add_bos_token`、`add_eos_token` |
| 对话模板 | `POST /apply-template`，看拼出来的 prompt | `--chat-template` 换内置模板名，或 `--chat-template-file` 指定自己的 |
| 上下文长度 | `-c` 默认 `0` 表示取模型元数据，核对日志里的实际值 | 显式传 `-c` |

```sh
curl -s http://localhost:9931/tokenize \
  -H "Content-Type: application/json" \
  -d '{"content": "你好，world", "with_pieces": true}'
```

返回的 `tokens` 数组元素是 `{"id": ..., "piece": ...}`；不是合法 Unicode 的片段用字节数组表示，比如输入 `á` 得到 `[195]` 和 `[161]` 两个 piece。

## 13. 与 Ollama 的关系

Ollama 负责的是「拿到模型并跑起来」这一层：模型仓库、拉取、常驻进程、自己的 API。本章讲的 GGUF、KV cache、采样、上下文，在 Ollama 那一层同样存在，只是能调的开关少。你在 Ollama 里调不动的参数（KV cache 类型、投机解码类型、张量级设备分派、端点行为），到 `llama-server` 这一层都能调。两者后端实现的关系以各自官方文档为准。

| 维度 | `llama-server` | Ollama |
|---|---|---|
| 你操作的对象 | 进程参数、GGUF 文件、HTTP 端点 | 模型名、拉取命令、自带的 API |
| 模型来源 | 自己找 GGUF，或 `-hf` 拉 | 它的模型仓库 |
| 可调项 | 全部暴露 | 收敛成少数选项 |
| 适合 | 要精确控制、排障、嵌进自己的系统 | 想最快跑起来 |
| 深入阅读 | 本章 | `./02-Ollama桌面级部署.md`、`./07-Ollama进阶.md` |

## 14. 踩坑

| 症状 | 原因 | 解法 |
|---|---|---|
| 客户端连不上，日志明明显示已监听 | 端口对不上。服务默认是 `9931`，容器示例映射的是 `8080` | 显式传 `--port`，并让端口映射和客户端地址一致。就绪的标志是日志出现 `server is listening` 和 `all slots are idle` |
| 设了 `-ngl 0`，GPU 仍有占用 | `-ngl 0` 不保证完全不走 GPU | 用 `--device none` 彻底关闭 |
| 设了 `--cache-type-k q5_0`，显存没降 | CUDA 构建默认没编译该 K/V 组合的 FlashAttention 内核，回退到 f16-f16 并告警 | 构建时设 `GGML_CUDA_FA_QUANTS` 覆盖需要的组合，或换用已编译的类型 |
| 开了 `--tools` 后网页前端跨域失败 | 开启工具类功能后，`--cors-origins` 出于安全默认收紧为 `localhost` | 显式传 `--cors-origins`；别在不可信环境里开 |
| 任何网页都能带凭据访问你的服务 | 默认 `--cors-origins *` 且凭据开启，服务会回显任意 Origin | 局域网部署把来源设成前端的地址，对外服务加 `--api-key` 和反向代理 |
| OpenAI SDK 调 `/completion` 报格式错误 | `/completion`、`/embedding`、`/reranking` 都不是 OpenAI 格式 | 改用 `/v1/completions`、`/v1/embeddings`、`/v1/rerank` |
| 同一个 prompt 两次结果不同 | `cache_prompt` 默认开启，复用缓存时批大小不同，logits 不保证逐位一致 | 要可复现就请求里设 `"cache_prompt": false`，并固定 `seed` |
| 停止词后面的内容丢了 | `stop` 里的词不会包含在结果里 | 下一轮把停止词补回 prompt |
| 生成到一半被截断 | 到了 `n_predict` 上限，或超出上下文（响应里 `truncated` 为真） | 调大 `-n` / `-c`，或用 `n_keep` 保住系统提示 |
| 重排请求报输入过大 | 双向编码器重排模型要把整个 prompt 放进 `--ubatch-size` | 调大 `--ubatch-size` |
| 投机解码的参数报「已移除」 | `--draft-max`、`--draft-min`、`--spec-ngram-size-n`、`--spec-ngram-size-m`、`--spec-ngram-min-hits` 都已被移除 | 改用 `--spec-draft-n-max`、`--spec-draft-n-min`，以及各自的 `--spec-ngram-*-size-n`、`-size-m`、`-min-hits` |
| `--tools` 起不来，或 MCP 服务器被跳过 | MCP 条目缺 `command`，或工具名和已注册的重名 | 补上 `command`；重名的工具会被跳过，改服务器名 |
| 以为 `--ui-mcp-proxy` 能连本地 MCP | 它只解决 Llama Chat 访问不带 CORS 头的公网 MCP 服务器，默认拒绝本地和私网地址 | 本地 MCP 用 `--mcp-servers-config`；确实要走代理就加 `--ui-mcp-proxy-allow-private-urls` |
| CUDA 编译报 `cospi` 异常规格不兼容 | 老 CUDA 配新 glibc | 按官方文档给 `math_functions.h` 里的六个声明补上 `noexcept (true)` |
| `nvcc warning : Cannot find valid GPU for '-arch=native'` | `nvcc` 检测不到 GPU | `-DGGML_NATIVE=OFF`，或 `-DCMAKE_CUDA_ARCHITECTURES` 显式指定 |
| Linux 上 Vulkan 构建找不到 SPIRV 头 | `spirv/unified1/spirv.hpp` 不随 loader 开发包带来 | 单独装 `spirv-headers` |
| x86 上设了 `GGML_CPU_KLEIDIAI=ON` 没效果 | 该选项只对 AArch64 / arm64 构建有效 | 去掉；Mac 和 arm64 Linux 本来就支持运行时特性检测 |
| 开了 `--numa` 后更慢 | 之前没开过就直接开，系统页缓存状态不对 | 按官方建议先清系统页缓存再启用 |
| 输出乱码或复读 | 模型元数据里的 BOS / EOS 设置不对 | `--override-kv` 覆盖 `tokenizer.ggml.add_bos_token`、`tokenizer.ggml.add_eos_token` |
| OCR 模型效果差 | OCR 模型对 prompt 和输入结构有固定要求 | 按该模型官方说明构造输入 |
| 多模态请求被拒 | 服务端没有 `multimodal` 能力 | 先查 `/v1/models`；用 `-hf` 时确认没加 `--no-mmproj`，或用 `--mmproj` 指定投影器 |
| 下载模型 401 / 404 | 模型是受限访问 | `huggingface-cli login` 后再下，或给 `-hft` 传令牌 |
| 需要 HTTPS 但构建失败 | 没装 OpenSSL 开发库 | 按 2.2 安装，再加 `-DLLAMA_OPENSSL=ON` |

## 15. 决策指引

| 问题 | 选 | 别选 |
|---|---|---|
| 只想本地跑起来 | Ollama | 自己编译 |
| 要控制 KV cache、投机解码、设备分派 | `llama-server` | 封装层 |
| 4 GB 到 8 GB 级显存 | 小模型加 `Q4_K_M`，上下文 8K 以内 | 大上下文 |
| 长上下文，内存紧 | KV 用 `q4_0`，`-np 1` | 多 slot |
| 多用户并发 | `-np` 大于 1 加连续批处理 | 单 slot |
| 显存放不下 | 调小 `-ngl`、`-ub`；MoE 模型把专家留在 CPU（`-cmoe`） | 直接换更小的模型 |
| 要严格的结构化输出 | 请求级 `json_schema` | 靠 prompt 求模型输出 JSON |
| 生成有规律、内存带宽富余 | 投机解码 | 并发很高时用 |
| 精度可疑 | 退回 `Q8_0` 和 f16 KV 排查 | 继续压量化 |

## 参考来源

- llama.cpp · tools/server/README.md（参数表、端点、CORS、MCP、构建）：<https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md>，2026-11-24
- llama.cpp · docs/build.md（各后端构建）：<https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md>，2026-11-24
- llama.cpp · docs/multimodal.md（多模态与预量化模型）：<https://github.com/ggml-org/llama.cpp/blob/master/docs/multimodal.md>，2026-11-24
- llama.cpp · examples/embedding/README.md（`llama-embedding`）：<https://github.com/ggml-org/llama.cpp/tree/master/examples/embedding>，2026-11-24
- llama.cpp · examples/speculative/README.md：<https://github.com/ggml-org/llama.cpp/tree/master/examples/speculative>，2026-11-24
- Hermes 官方文档 · Run Local LLMs on Mac（`brew install llama.cpp`、KV cache 内存量级；文档路径 `docs/guides/local-llm-on-mac.md`），2026-11-23

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
