# 02 Ollama 桌面级部署

> 对照本篇各官方来源核实于 2026-08-27；工具更新较快，遇不一致以官方为准。

## 这一篇解决什么问题

想在 Mac / Linux / Windows 上十分钟拥有一个本机大模型，Ollama 是默认答案。官网首页写着 “Get up and running in less than two minutes”，敢这么写是因为路径确实短：三平台各一条安装命令、一条拉模型命令，就能见到模型回话。

但「装上」只是开始。装完之后真正决定你用不用得下去的，是三件事：模型怎么挑档位、量化是什么直觉、以及那个最重要的万能插口——OpenAI 兼容端点。这篇按这个顺序讲透，每个论点照例给齐三件套：为什么、怎么做、怎么验证。先把核心判断立住：Ollama 的价值是「体验成本几乎为零」，它是极好的开发与个人使用工具，但不是为多人并发服务设计的——那是下一篇 vLLM 的事。

## 定位：体验成本几乎为零

**为什么这么说。** 官方仓库（[github.com/ollama/ollama](https://github.com/ollama/ollama)）给三平台的安装方式拢共两行命令：macOS 与 Linux 用 `curl -fsSL https://ollama.com/install.sh | sh`，Windows 用 `irm https://ollama.com/install.ps1 | iex`。不爱命令行也有手动安装包——macOS 的 Ollama.dmg、Windows 的 OllamaSetup.exe，Linux 手动安装与 Docker 官方镜像（`ollama/ollama`）各有官方路径。一条命令的安装成本，换来 CLI、模型库、服务端接口同一入口全给齐，这就是「体验成本几乎为零」的含义。

推理引擎的口径也要心里有数：GGUF 模型走 llama-server 执行（上游引擎即 llama.cpp），Apple Silicon 另有 MLX 引擎。它的强项是把社区主流模型「跑起来」，而不是把吞吐调到极限——后者是生产级引擎的主场，定位决定了两者不该放在一起比。

**怎么验证这个定位。** 看两个信号就够了。其一，官网首页连一条 pull/run 命令示例都不放，只有指向下载页的通用按钮——它默认你自己就能跑起来；其二，首页那句 “Launch Claude Code, Codex, and more with one command” 说明它的主场是单机开发者工具链。哪天你要多人共用、并发打满，直接翻[下一篇 vLLM](./03-vLLM生产级部署.md)，别在 Ollama 上硬拧。

## 四步上手：从装到用

命令全部取自官方仓库与官方 CLI 文档，可直接复制。示例统一用 `llama3.2`（官方兼容文档也拿它举例），换任何模型同理。

**第一步：安装。**

```bash
# macOS / Linux
curl -fsSL https://ollama.com/install.sh | sh

# Windows（PowerShell）
irm https://ollama.com/install.ps1 | iex
```

预期效果：命令跑完 Ollama 装好；想图形化安装就改下官方手动包（Ollama.dmg / OllamaSetup.exe）。

**第二步：拉模型。**

```bash
ollama pull llama3.2   # 拉模型到本地
ollama ls              # 列出本地已有模型（拼写是 ls，不是 list）
```

预期效果：进度条走完后 `ollama ls` 能看到该模型和它的体积。

**第三步：跑对话。**

```bash
ollama run llama3.2
>>> 用一句话解释什么是模型量化
```

预期效果：终端直接进入对话并流式输出回答；要一次贴入多行内容，用三引号把整段包起来。

**第四步：用 OpenAI 兼容端点。**

```bash
# 若接口不通，先手动把服务端跑起来
ollama serve

# 客户端视角：Base URL 即官方示例地址，API key 填 ollama（官方标注 required but ignored）
curl http://localhost:11434/v1/models \
  -H "Authorization: Bearer ollama"

curl http://localhost:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ollama" \
  -d '{"model": "llama3.2", "messages": [{"role": "user", "content": "用一句话解释什么是模型量化"}]}'
```

预期效果：第一条 curl 返回本地模型清单，第二条返回一轮标准对话 JSON——你的机器从此就是一个 OpenAI 形状的服务端。请求体是 OpenAI Chat Completions 的标准形状，完整字段以官方 API 文档为准。

## 模型库怎么读：芯片、热度与标签

**为什么值得单讲。** 选型踩坑大多死在读不懂模型库。ollama.com/library 的信息分三层，逐层拆：

第一层，模型卡上的「芯片」——能力标记加裸参数量简写直接印在卡面：`llama3.1` 印着 `tools 8b 70b 405b`，`gemma3` 印着 `vision 270m 1b 4b 12b 27b`，`qwen2.5` 印着 `tools 0.5b 1.5b 3b 7b 14b 32b 72b`。tools、vision 是能力标记，数字是可选参数档；MoE 模型用 `x` 记法（`mixtral` 的 `8x7b 8x22b`），`gemma4` 还出现了 `e2b`、`e4b` 这类缩写档。

第二层，热度。按 Pulls 排，前几名是 llama3.1（118.9M）、deepseek-r1（92M）、nomic-embed-text（83.6M，一个 embedding 模型，别拉错）、llama3.2（81.4M），其后是 gemma3、qwen2.5、qwen3、mistral、gemma4、qwen3.5 等。热度不等于适合你，但它是「社区用海量下载验证过的下限」。

第三层，tags 页——量化信息只在这里，列表页不出现任何量化后缀。标签形状是「模型名:参数量[-it][-格式]」，拿 gemma4 的实测样本看：`gemma4:e2b`、`gemma4:12b`、`gemma4:12b-it-q8_0`、`gemma4:31b-it-q4_K_M`、`gemma4:e4b-it-bf16`、`gemma4:e2b-it-qat`、`gemma4:12b-mlx-bf16`、`gemma4:26b-mxfp8`、`gemma4:31b-nvfp4`、`gemma4:cloud`。

后缀速读表（精确规格以各模型 tags 页为准）：

| 后缀 | 一句话读法 |
|---|---|
| q4_K_M | 4bit 系经典量化档，体积与质量的常见平衡点 |
| q8_0 | 8bit 系量化，更贴近原精度、体积也更大 |
| qat | 量化感知训练（QAT）版本，量化动作前移到了训练环节 |
| bf16 | bfloat16 浮点，原精度存档，未做低比特量化 |
| mxfp8 / nvfp4 | 面向特定硬件生态的低比特浮点格式 |

两个值得专门记住的细节。其一，`latest` 不是玄学：gemma4 的 latest 徽标落在 `e4b` 条目上，其哈希（c6eb396dbd59）与 `gemma4:latest` 完全一致——9.6GB、128K 上下文窗口。也就是说 latest 只是某个具体 tag 的别名，pull 之前去 tags 页看一眼它到底指向谁。其二，MoE 的读法：`gemma4:26b-a4b-it-qat` 里的 `a4b` 指约 40 亿激活参数——内存预算按总参数（26b）准备，速度体感则更靠近激活参数那一档。

**怎么验证。** 挑定模型后做三个动作：在 tags 页抄下目标 tag 的体积数字，对自己的内存/显存预算；pull 完用 `ollama ls` 核对体积；跑起来后用 `ollama ps` 确认加载状态。

## 量化直觉三角

**为什么是三角。** 质量、占用、速度三者互相牵制，单看任何一角都会做错决定：模型越大质量越好，量化越狠占用越小——你拧的不是两个独立旋钮，是一对连杆。

| 旋钮 | 往哪拧 | 得到什么 | 付出什么 |
|---|---|---|---|
| 参数量 | 调大 | 质量上限抬升 | 占用上涨、速度变慢 |
| 量化档 | 调狠 | 体积骤降，机器跑得动 | 质量有损，档位越深损得越多 |
| 上下文长度 | 调大（Modelfile 的 PARAMETER num_ctx） | 塞得进更长文档 | 内存开销随之上涨 |

挑选思路一句话：从显存/内存预算倒推能跑的最大参数量，再在这一档里选口碑最好的量化版本。宁可跑小一档稳定输出，也不要挤到大一档疯狂换页——内存不够时系统换页（swap）会让生成速度断崖，体感还不如小一半的模型流畅。

**怎么验证。** 别信纸面推演。把候选 tag 各拉下来，用你自己的真实任务各跑十次：既比答得好不好，也比每秒出字的速度感——两项都过关的那一档，才是你的档。

![量化直觉三角：速度、精度、体积三端互斥，中间按用途选](../assets/quant-intuition-triangle.png)

> 图：三端互斥没有免费午餐——越量化越小越快越糙；对话选大点、批量选小点。

## 参数档位体感

下表是社区口碑向的粗略共识，随模型版本快速演进，只当起点，最终以你的自测为准：

| 档位 | 体感 | 适合任务 | 库内可见的代表参数档 |
|---|---|---|---|
| 个位数 B | 快、糙，答得利索但经不起追问 | 分类、改写、打标、简单问答、补全 | qwen2.5 的 0.5b~7b、gemma3 的 4b、llama3.2 |
| 十几 B | 开始像个正经助手 | 摘要、单文件代码解释、受限范围问答 | gemma3 的 12b、qwen2.5 的 14b |
| 几十 B | 编码与复杂推理的分水岭——同时也是消费级机器的分水岭 | 代码生成、多步推理、Agent 演练 | gemma3 的 27b、qwen2.5 的 32b/72b、llama3.1 的 70b |
| 旗舰与 MoE | 旗舰质感，硬件门槛同步抬升 | 预算充足时的本地旗舰体验 | llama3.1 的 405b、mixtral 的 8x7b/8x22b、gemma4 的 26b-a4b |

**怎么验证档位够不够。** 拿自己的任务建一个十来条的小回归集（怎么建见[04 国产模型横评](./04-国产模型横评.md)），候选档各跑一遍——测出来的排名才是给你用的排名。

## OpenAI 兼容端点：万能插口

**为什么说它是万能插口。** Ollama 官方文档（[docs.ollama.com/openai](https://docs.ollama.com/openai)）提供 OpenAI 兼容层：Base URL 就是 `http://localhost:11434/v1/`，API key 填 `ollama` 即可（官方标注 required but ignored——要填，但不校验）。这意味着下游一切生态——第三方客户端、你自己写的脚本、乃至 OpenCode 的 provider 层——都能即插即用，换引擎不改代码。这也是我把多家引擎接进同一个编码工作流的基本盘，动态切换思路详见新书《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》（清华大学出版社签约，编写中）所讲的动态工作流。

兼容端点的覆盖面（以官方页为准）：

| 端点 | 说明 |
|---|---|
| /v1/chat/completions | 对话主力；支持 streaming、JSON mode、vision、tools、reasoning_effort/reasoning.effort（high/medium/low/max/none） |
| /v1/completions | 老式文本补全 |
| /v1/models、/v1/models/{model} | 模型发现 |
| /v1/embeddings | 向量化 |
| /v1/responses | v0.13.3 新增；仅支持非状态化请求，没有 previous_response_id/会话续接 |

边界同样要背下来：不支持 Logprobs，也不支持 tool_choice、logit_bias、user、n 这几个字段——下游代码用到这些特性，接过来之前先过一遍；`/v1/responses` 的状态化能力也没给，别按云端习惯写。

两个实战技巧。其一，模型别名：`ollama cp llama3.2 gpt-3.5-turbo`——把本地模型复制成一个老工具硬编码的模型名，不认新名字的下游代码直接被「骗」过去。其二，上下文长度：兼容端点改不了它，得用 Modelfile 的 `PARAMETER num_ctx` 创建一个新模型来调，且使用前先 `ollama pull`。

**怎么验证。** `curl http://localhost:11434/v1/models` 能列出模型，插口就是通的；再拿任意一个 OpenAI SDK 把 base_url 指过来发一轮对话，链路即算接通。另外注意 Ollama 还有自己的原生 REST API（示例地址 `http://localhost:11434/api/chat`，参考 [docs.ollama.com/api](https://docs.ollama.com/api)），两套并存：对接生态走 /v1，自己写脚本两套都行。

## Modelfile：把配置固化成模型

**为什么需要它。** 系统提示词、温度、上下文长度反复调，每次重敲不现实。Modelfile（官方参考页 [docs.ollama.com/modelfile](https://docs.ollama.com/modelfile)，现役机制，页面无任何弃用警示）把这些固化成一个新模型名，`ollama run` 随叫随到。十行内的自定义示例（官方最小示例就是 FROM + PARAMETER + SYSTEM 三件套）：

```text
# 文件名：Modelfile
FROM llama3.2
PARAMETER temperature 1
PARAMETER num_ctx 4096
SYSTEM 你是代码评审助手。回答保持简短：先给结论，再给理由。
```

创建并运行：

```bash
ollama create reviewer -f ./Modelfile
ollama run reviewer
```

预期效果：`ollama ls` 多出一个 `reviewer`，run 进去后人设与参数已生效——等于有了一个预配置的专属模型。

指令全景（以官方参考页为准）：FROM（必需）、PARAMETER（temperature / num_ctx / stop / top_k / top_p 等）、TEMPLATE、SYSTEM、ADAPTER（挂 LoRA）、LICENSE、MESSAGE、REQUIRES（指定最低版本，如 0.14.0）。官方还写明两个使用细节：Modelfile 不区分大小写，指令顺序任意——怎么顺手怎么写。

**怎么验证。** create 成功后 `ollama ls` 出现新名字；进去问一句「你是谁」，确认 SYSTEM 人设生效。

## 命令速查

拉模型、跑对话、暴露端口三类命令覆盖九成日常（全部来自官方 CLI 文档）：

| 命令 | 干什么 |
|---|---|
| ollama pull <model> | 拉模型 |
| ollama run <model> | 跑对话 |
| ollama ls | 列本地模型（不是 list） |
| ollama ps | 看运行中的模型 |
| ollama stop <model> | 停止运行中的模型 |
| ollama rm <model> | 删除模型 |
| ollama serve | 启动服务端 |
| ollama create <name> -f ./Modelfile | 按 Modelfile 创建自定义模型 |
| ollama cp <源> <别名> | 复制出别名模型 |
| ollama launch claude --model qwen3.5 | 一条命令拉起集成工具（官方还有 launch openclaw 等示例） |
| ollama signin / ollama signout | 账号登录、登出 |

两个容易踩的点。多行输入：对话里用三引号包裹多行内容，贴长文档专用。环境变量：官方 FAQ 给出了清单（2026-11-17 核实），高频项全表如下：

| 变量 | 作用 | 默认 |
|---|---|---|
| `OLLAMA_HOST` | 服务监听地址/端口（局域网访问就改它） | 127.0.0.1:11434 |
| `OLLAMA_MODELS` | 模型存储目录（系统盘紧张时挪到大盘） | macOS `~/.ollama/models`；Linux `/usr/share/ollama/.ollama/models`；Windows `C:\Users\%username%\.ollama\models` |
| `OLLAMA_CONTEXT_LENGTH` | 默认上下文窗口（token 数）——长文档场景必动它 | 4096 |
| `OLLAMA_NUM_PARALLEL` | 每模型并行请求数；**内存按 并行数 × 上下文长度 的乘积增长**，调大前先算账 | 1 |
| `OLLAMA_MAX_LOADED_MODELS` | 同时常驻的模型数上限 | 3 × GPU 数（纯 CPU 为 3） |
| `OLLAMA_KEEP_ALIVE` | 模型驻留内存时长（`5m`/秒数/`-1` 永久/`0` 用完即卸） | 5 分钟 |
| `OLLAMA_FLASH_ATTENTION` | Flash Attention 开关 | 支持时自动启用 |
| `OLLAMA_KV_CACHE_TYPE` | KV 缓存量化（全局）：`f16` 精度高内存大 / `q8_0` 省一半、损失极小（非 f16 时的官方推荐）/ `q4_0` 省四分之三、长上下文损失较明显——与 [03 篇](./03-vLLM生产级部署.md) vLLM 的 `--kv-cache-dtype fp8` 是同一件事的桌面版 | f16 |
| `OLLAMA_MAX_QUEUE` | 排队请求上限 | 512 |
| `OLLAMA_ORIGINS` | 额外允许的跨域来源（浏览器直连 API 时配） | 127.0.0.1、0.0.0.0 |
| `OLLAMA_NO_CLOUD` | 设 1 禁用云功能（云模型与网页搜索） | — |
| `HTTPS_PROXY` | 拉模型的代理；官方明确**不建议**设 `HTTP_PROXY`（拉取只走 HTTPS） | — |

三个最常救命的变量：`OLLAMA_HOST`（共享服务）、`OLLAMA_MODELS`（挪盘）、`OLLAMA_NUM_PARALLEL` + `OLLAMA_CONTEXT_LENGTH`（并发内存账——这两个是乘积关系，只调一个看不见全貌）。GGUF 量化档位的深讲（Q4_K_M 里 K 和 M 的含义、K-quant 体系与 AWQ/GPTQ/FP8 的关系）独立成篇见 [06 量化与推理引擎横评](./06-量化与推理引擎横评.md)，本篇速读表够日常用。

**怎么验证。** 新机器上按「pull → ls → run → ps」四连跑一遍，四条输出都对得上，环境就没问题。

## 边界与去向

一句话收束定位：Ollama 负责让你用最低成本拥有「本机有个模型」，舒适区是单机、单人、低并发。三个信号出现时该挪窝：多人同时用，搬去 [03 vLLM 生产级部署](./03-vLLM生产级部署.md)，吞吐与并发是它的主场；要给编码工具换引擎，看[05 接入编码工具](./05-接入编码工具.md)；拿不准该选哪个国产模型，先读[04 国产模型横评](./04-国产模型横评.md)再回来拉 tag。

动手前自检三步：预算核对（目标 tag 的体积数字对内存/显存）、四步上手跑通、用你自己的回归集给候选档位排出名次。三步齐了，这台机器上的本地模型才算真正部署完。

## 官方源

- Ollama GitHub 仓库（安装命令、手动包、CLI 示例）：https://github.com/ollama/ollama
- Ollama 官网（下载入口与集成工具列表）：https://ollama.com
- CLI 文档（命令清单、环境变量入口、多行输入）：https://docs.ollama.com/cli
- OpenAI 兼容层文档（端点清单与支持/不支持项）：https://docs.ollama.com/openai
- Modelfile 参考（指令全景与最小示例）：https://docs.ollama.com/modelfile
- 模型库（芯片记法与 Pulls 热度）：https://ollama.com/library
- gemma4 tags 页（标签形状、量化后缀与 latest 指向样本）：https://ollama.com/library/gemma4/tags

## 关联篇目

- 还没想好要不要本地化：[01 为什么要本地化](./01-为什么要本地化.md)
- 多人并发、吞吐优先：[03 vLLM 生产级部署](./03-vLLM生产级部署.md)
- 编码工具换引擎：[05 接入编码工具](./05-接入编码工具.md)

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
