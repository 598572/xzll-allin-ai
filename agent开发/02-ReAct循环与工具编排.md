# 02 ReAct 循环与工具编排

> 对照本篇各官方来源核实于 2026-08-27；**2026-11-24 复核**：按 Anthropic「Tool use」系列文档（概览、How tool use works、Handle tool calls、Troubleshooting）与 OpenAI「Function calling」「Production best practices」指南，重核并行调用的边界、结果回传格式与错误回传，并补齐循环预算、退避、超时分层与幂等键；工具更新较快，遇不一致以官方为准。

[01 最小可用 Agent](./01-最小可用Agent.md) 把循环跑通了：五十行，模型出意图、你的代码动手、结果喂回去。但那个循环只能干玩具任务——真实任务是十几步的链条，中间要并行、要重试、要在第三十步防止死循环。这篇是循环骨架的工程强化篇：六个强化点，每个都按「为什么 → 怎么做 → 怎么验证」铺开，全部不增加一分「智能」，但缺任何一样，任务一长就现原形。

## 这一篇解决什么问题

最小循环和能上生产的 Agent 之间，差的不是「更聪明的提示词」，而是四样工程设施、一对兜底设施加一样前置设施：让长链条稳定的轨迹结构（ReAct）、让延迟降下来的并行调度、让单点失败不至于全盘崩掉的重试阶梯、让失控有底的循环预算；保证「重试不出事」的超时分层与幂等键；以及排在最前面的 trace。缺它们的症状都很具体：任务一长就慢得没人用，一遇网络抖动就整单作废，重试一次重复下一单，出错时不知道卡在哪一步，半夜悄悄烧光预算。下面逐个补齐。

## 一、ReAct 为什么有效：踩着自己的中间结论走

**为什么**。一步到位式出答案，等于要求模型在外部世界完全未知的情况下一次押对所有中间步骤；ReAct 把「思考轨迹」显式写进输出流——思考（Thought）→ 行动（Action）→ 观察（Observation）交替出现——模型每一步决策都踩在自己刚得出的中间结论上，长链任务的稳定性显著优于一次押注。这也是为什么 agent 产品里你总能看到它在「念叨」：那不是废话，是把推理过程铺在明面上，给自己下一步用，也给你复盘用。

**怎么做**。好消息是上一篇的最小循环本身就是一个 ReAct 循环：消息列表里每一轮「模型意图 + 工具结果」就是天然的轨迹，不需要额外框架。要做的只有两件事：一是在系统提示词里约定先想一句再动手的输出格式；二是别在压缩历史时把中间结论剪掉——轨迹的价值恰恰在那些「查到过什么」上，压缩的细账见 [04-上下文预算管理](../prompt工程/04-上下文预算管理.md)。

一个三轮的完整轨迹长这样（任务：查这个项目连的什么数据库、配置在哪个文件）：

```text
【第 1 轮】
思考：项目结构还没看过，配置文件一般藏在根目录或 config/，先列根目录。
行动：list_files(path=".")
观察：README.md  app/  config/  scripts/

【第 2 轮】
思考：上一轮看到有 config/ 目录，数据库配置八成在里面，读一下。
行动：read_file(path="config/app.yaml")
观察：db_url: postgresql://localhost:5432/orders

【第 3 轮】
思考：两轮已拿到答案——PostgreSQL，配置在 config/app.yaml，可以交卷。
回答：项目连接 PostgreSQL（订单库），连接配置在 config/app.yaml 的 db_url 字段。
```

注意第 2 轮的思考以「上一轮看到有 config/ 目录」开头——它踩着的正是第 1 轮观察得出的中间结论。把历史里的观察抹掉再问它「为什么读这个文件」，它就答不上来了，这就是轨迹在起作用的直接证据。

压缩有一条官方划出的红线：**最新那条** assistant 消息里的 `thinking` 块不能改。续对话时若报 400 `invalid_request_error`，消息里带 `thinking` or `redacted_thinking` blocks in the latest assistant message cannot be modified，就是你的应用在回传前动了模型的 thinking 块。正确做法是整条 assistant 消息原样回传，再追加 `tool_result`。换句话说，压缩只能裁你自己追加的内容，模型这一轮的回复要原样留在历史里（压缩策略的展开见 [10 上下文工程](./10-上下文工程.md)）。

**怎么验证**：同一个多步任务跑两遍，一遍要求「直接给答案、不许分步」，一遍走标准 ReAct 轨迹，对比成功率和中途改口次数；再把历史里的观察替换成「（已省略）」重跑，看第 N 轮的决策质量掉多少。两个实验做完，你不会再怀疑轨迹的价值。

## 二、并行工具调用：一轮多发，延迟立减

**为什么**。真实任务里一堆调用其实互不依赖：查三个城市的天气、在五个文件里各搜一个关键词。串行循环一轮只发一个，延迟按调用次数线性叠加；并行是让模型在**同一轮**同时发起多个调用意图，端到端延迟立减。一轮发几个由模型判断：官方示例把这项控制写成 `tool_choice={"type": "auto", "disable_parallel_tool_use": True}`，注释是「Ask for at most one tool call in each turn」。不传时由模型自己决定是否并行（`auto` 为默认值：2026-08-27 核实，本轮缓存未含 Define tools 页该节原文，以官方为准）；要禁就显式禁。

**怎么做**。两个要点。声明侧几乎不用做事，独立工具照常声明即可；真要限制单轮只调一个（比如工具会改共享状态），Anthropic 侧给请求加 `disable_parallel_tool_use: true`。执行侧才是重点：必须真的并发跑——模型一轮发来三个意图、你却用 for 循环挨个执行，收益全耗在自己的串行上。开并行的底线是互不依赖：A 的参数不依赖 B 的结果、B 的参数不依赖 A 的结果，才允许同轮；两个调用要写同一个文件、改同一个键，并行就是亲手制造竞态。

用一段谁都能跑的 shell 把这个原理钉死：

```bash
# 把「三个互不依赖的工具调用」抽象成三次 1 秒的睡眠，直接复制到终端跑
$ time (sleep 1; sleep 1; sleep 1)           # 串行：一轮一个，排队执行
real    0m3.01s
$ time (sleep 1 & sleep 1 & sleep 1; wait)   # 并行：一轮三个，同时执行
real    0m1.01s
# 预期效果：同样三个任务，串行约 3 秒、并行约 1 秒——模型侧省的是来回对话的轮次，
# 执行侧省的是真并发（线程池 / asyncio 任选），两头叠满才是完整收益。
```

### 并行的边界

并行不是「开了就快」，下面几种情况要先判断：

| 场景 | 能不能并行 | 怎么做 |
|---|---|---|
| 多个只读查询，参数互不依赖 | 能 | 真并发执行，并发数设上限 |
| 后一个调用的参数来自前一个的结果 | 不能 | 让模型分两轮发，别在一轮里凑 |
| 两个调用写同一个文件、改同一个键 | 不能 | 开 `disable_parallel_tool_use: true`，或把写操作收成一个工具 |
| 一轮里出现完全相同的调用 | 去重 | 同一轮按指纹只执行一次，结果复用 |
| 和服务端工具混在同一组并行调用里 | 控制权会先回到你手上 | 回一条只含客户端 `tool_result` 的 user 消息，`tools` 数组保持不变 |
| 下游有限流 | 慎用 | 并发会把限流打满：配并发上限，外加第三节的退避 |

最后第二行值得展开一句。服务端工具（`web_search` 这类）本该由官方的服务器执行，但如果模型把它和你自己的工具放进同一组并行调用，API 会先把控制权交回给你：响应的 `stop_reason` 是 `"tool_use"`，里面有一个 `server_tool_use` 块，但还没有结果块。你回传客户端工具的结果之后，API 才去跑那个服务端工具，下一次响应开头带着它的结果。这时 user 消息里**只能有** `tool_result` 块——在结果后面加文字会提前结束这一轮；对模型直接调用的服务端工具，请求还会报一个点名该工具的 400。

还有一条时机坑：`disable_parallel_tool_use` 必须设在「返回 `tool_use` 的那次请求」上。设在下一次请求上，对之前已经发出的调用没有任何影响。

### 工具结果的顺序与部分失败

回传有四条官方硬要求（[Handle tool calls](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls)，2026-11-24 复核）：

1. 一个 `tool_use` 对一条 `tool_result`，**工具失败也要回**。
2. 全部放进**同一条** user 消息。官方故障表写得很直接：模型本该并行却总是串行，原因是「消息历史格式」——你把每个结果拆成了一条单独的 user 消息。
3. `tool_result` 块排在 `content` 数组最前面，文本只能放在所有结果之后；assistant 的调用消息和 user 的结果消息之间不能插别的消息。
4. 下一轮请求带和第一轮相同的 `tools` 数组。

顺序问题：官方的关联依据是 `tool_use_id`，不是位置。为了排查方便，按 `tool_use` 出现的原顺序回填——这是经验做法，不是强制。

部分失败：一个批次三个调用，一个超时。另两个的结果照常回传，失败的那个带 `"is_error": true`，内容写清出了什么错、下一步该试什么。别因为一个失败就把整批丢掉重跑——那会把两次成功的调用再执行一遍，写操作就是事故。模型看到失败后，可能换一个新的 `tool_use` 块把同一个工具再调一次，所以循环必须限制重试次数（预算在第四节）。

瞬时错误不用急着回传：在执行器里先按第三节的退避重试，预算用完再带 `is_error` 回去。接 01 篇的 `minimal_agent.py`，用下面的 `run_batch` 替换原来逐个回传的那两行：

```python
from concurrent.futures import ThreadPoolExecutor

def run_batch(blocks):
    """blocks：同一轮响应里的全部 tool_use 块；返回按原顺序排好的 tool_result 列表"""
    def one(block):
        if block.name not in ALLOWED:                              # 护栏不因为并行就丢了
            return {"content": f"工具 {block.name} 未授权，已拒绝", "is_error": True}
        try:
            return {"content": REGISTRY[block.name](**block.input)}
        except Exception as e:                                     # 部分失败：失败的也照样回传
            return {"content": f"{type(e).__name__}: {e}", "is_error": True}
    with ThreadPoolExecutor(max_workers=4) as pool:                # 并发上限，别把下游打爆
        outputs = list(pool.map(one, blocks))                      # pool.map 保持输入顺序
    return [{"type": "tool_result", "tool_use_id": b.id, **out} for b, out in zip(blocks, outputs)]

# 循环里的用法：
#   messages.append({"role": "assistant", "content": resp.content})        # 先原样回填模型这条回复
#   calls = [b for b in resp.content if b.type == "tool_use"]
#   messages.append({"role": "user", "content": run_batch(calls)})         # 整批结果放进同一条 user 消息
```

**怎么验证**：打印每轮响应里 `tool_use` 块（OpenAI Responses API 则是 `output` 数组里 `function_call` 条目）的数量——模型开始一轮发多个，说明它判定这些调用彼此独立；再给自己的执行端计时，确认一轮多调用的总耗时接近最慢那一个，而不是全部之和。最后故意让批次里一个调用抛异常，确认另外两个的结果仍然回了模型、失败的那个带着 `is_error`。

## 三、失败重试的三层设计：各管一段，别糊在一起

**为什么**。把所有失败塞进一个「失败就重试」，是新手 Agent 最常见的翻车点：网络抖动重试能救，参数填错重试一万次还是错的，权限不足重试只会把错误刷屏。三层各管一段，边界清晰，混在一起就是糊：

| 层 | 认哪种失败 | 处理方式 | 重试预算（经验值） |
|---|---|---|---|
| 一层：工具瞬时错误 | 超时、连接重置、限流 | 指数退避自动重试 | 2~3 次 |
| 二层：参数错误 | schema 校验不过、业务校验拒绝 | 报错原文退回模型重新填参 | 1~2 轮 |
| 三层：逻辑性失败 | 权限不足、资源不存在、前置条件不成立 | 终止循环，带进展向人求助 | 不重试 |

**层一**的判据是「错误类别可自动恢复」。退避要同时有指数和抖动：

```python
import random, time

def backoff_sleep(attempt, retry_after=None, base=0.5, cap=30.0):
    if retry_after is not None:                    # 服务端明确说了等多久，听它的
        time.sleep(retry_after)
        return
    delay = min(cap, base * 2 ** attempt)          # 指数：0.5s / 1s / 2s / 4s …，封顶 30s
    time.sleep(delay * random.uniform(0.5, 1.0))   # 抖动：在实际值的一半到全额之间随机
```

- **指数**：每次失败后等待翻倍，`0.5s / 1s / 2s / 4s`，设上限封顶。前三次重试的等待加起来最多 7.5 秒（算上抖动最少 3.75 秒）。只加指数不加抖动的后果是：一批任务同时被限流，同时退避，又在同一时刻一起重试，第二波尖峰照样被打回来。抖动把它们错开。
- **`Retry-After`**：限流响应如果明确告诉你要等多久，它优先于你自己算出来的退避值。HTTP 有一个标准的 `Retry-After` 响应头，给秒数或日期；各家 API 是否返回、放在响应头还是错误正文里，以其官方限流文档为准（OpenAI 的限流说明见 [Rate limits](https://developers.openai.com/api/docs/guides/rate-limits)）。Anthropic 官方给的示例是把提示写进错误正文：`Rate limit exceeded. Retry after 60 seconds.`——这句话本身就是为了让你照着做。
- **预算**：重试 2~3 次。烧完预算就不是瞬时错误了，带着错误回传，交上层定夺。写操作重试前先看第五节的幂等键。

**层二**最值钱也最容易被做糊：参数错了退回模型重新填，但必须**带上报错原文**，比笼统说「失败了」有效一个数量级——模型看到「city 字段要求字符串，收到的是 null」会立刻改对，看到「失败了」只能换个姿势再错一遍。回传通道就是 01 篇拆过的结果消息：Anthropic 侧塞进 `tool_result` 块的 `content`，并设 `"is_error": true`，官方给的示例是 `Error: Missing required 'location' parameter`；OpenAI 侧追加 `function_call_output` 输入项。官方文档另有一条容易漏的提醒——对推理模型回传工具输出时，要一并回传响应中的 reasoning items，别把思维链弄丢。

```text
try:
    校验schema(参数)                     # 先本地校验，明显错的参数别发给工具
    return 执行工具(参数)
except 参数错误 as e:
    结果 = f"参数错误：{e}。请修正后重试"  # 报错原文一个字都别吞
    回传给模型(结果, is_error=true)        # tool_result / function_call_output，形状见 01 篇
    继续                                  # 同一轮循环继续，模型自己重填
```

层二有两个省力的入口。其一，官方说，无效的工具调用通常意味着信息不够模型正确使用这个工具，开发阶段最好的办法是回去把工具定义里的 `description` 写得更细。其二，要彻底消灭无效调用，在工具定义上加 `strict: true`，它保证入参永远严格匹配 schema（schema 需在官方支持的子集内）。工具怎么写到这个程度，见 [09 工具设计](./09-工具设计.md)。

还有一条容易撞上的边界：错误信息要「有指导性」，但你自己的指令不能写进工具结果。官方故障表里有一项「Claude flags tool results as prompt injection」：模型拒绝按工具结果行动，或者反复请你确认来自工具结果的指令——原因是你的指令被放进了 `tool_result` 的内容里，而模型被训练成把工具结果里的指令当作不可信的第三方内容。做法是：工具结果里只放数据，指令放到 `tool_result` 块之后的 user 轮次里。

**层三**的纪律是「重试无意义就停手」：权限不足、目标资源不存在，这类失败重试只是放大噪音。终止并求助，把决策权交还给人——Agent 的体面，包括知道自己什么时候该认输。

```text
try:
    return 执行工具(参数)
except 逻辑性失败 as e:                  # 权限不足 / 资源不存在 / 前置不成立
    留痕(已完成步骤, 卡在哪, e)           # trace 先落盘，见第六节
    return 向人求助(问题 + 已尝试 + 建议) # 终止循环，不许静默吞掉
```

**怎么验证**：写三个桩工具故意各抛一类异常，跑同一个任务：层一应看到「失败—等待—成功」的日志且任务不死；层二应看到模型第二次就填对了参数；层三应看到程序带着进展摘要停下来向你提问，而不是重试到触顶。

![图：失败重试的三层阶梯与兜底护栏](../assets/react-retry-ladder.png)
*图：三层各管一段——重试同一工具、换参数重试、换策略上报，一层救不回来就降一层，最底层换策略后带进展向人求助；底部死循环防护兜底。*

## 四、循环预算：三道闸缺一不可

**为什么**。失控有三种形态，对应三道闸，缺一道线上就多一种事故：没有步数硬顶，模型「换着花样失败」，每步换个新错误参数、永远差一点；没有重复检测，模型原地打转，「同样的调用 + 同样的参数」反复出现；没有 token 预算硬顶，前两道闸的漏网之鱼由账单替你感知。上一篇装了步数这一道，这里把三道补齐。

**怎么做**。三道闸都是纯本地逻辑，几行写完，关键是数值心里有谱。下表数值全部是经验值区间、不是标准，按任务类型和成本预算自己调：

| 闸门 | 建议参数 | 经验值区间（非标准） | 触顶动作 | 缺了它的事故形态 |
|---|---|---|---|---|
| 步数硬顶 | 最大轮数 | 简单查询 5~10；多步工具链 15~30；深度研究 40~60 | 返回进展摘要，不许静默 | 换着花样失败没完没了 |
| 重复熔断 | 同指纹连续出现阈值 | 连续 2~3 次即断；指纹 = 工具名 + 归一化参数 + 结果摘要 | 熔断并说明卡在哪 | 原地打转白烧预算 |
| 预算硬顶 | 单任务 token 上限 | 5 万~20 万（按模型窗口与单价定） | 停止并汇报消耗明细 | 账单替你发现失控 |
| 墙钟硬顶 | 单任务超时 | 交互场景 2~5 分钟；批处理 10~30 分钟 | 停止并保留现场 | 任务挂死没人发现 |

表中第四道「墙钟硬顶」是补充闸：前三道管消费量，它管「挂死没人发现」这种挂起事故——所以正文仍按核心三道闸讲，下面的演示内核也只实现前三道；它和其它超时的关系放在第五节。

### 闸一：轮数

最便宜的一道闸，一行代码。别只盯自己这边的循环：服务端工具的内部循环同样有迭代上限，触顶时响应带 `stop_reason: "pause_turn"`，意思是活没干完——把对话连同这条被暂停的响应原样重发，模型从断点接着做。把 `pause_turn` 当成「任务结束」是常见误判。

### 闸二：重复动作检测的算法

分四步：

1. **归一化**。先把 `input` 当对象处理：参数按 key 排序，字符串去首尾空白、统一小写。别对序列化后的原文做字符串匹配——官方故障表专门列了这一条：不同模型版本的 Unicode 与正斜杠转义不一样，一律用 `json.loads()` / `JSON.parse()` 解析后再比。不做归一化，模型把「上海」写成 `shanghai` 就绕过了检测。
2. **算指纹**。`指纹 = hash(工具名 + 归一化参数 + 结果摘要)`。把结果摘要也放进去，是为了区分「死循环」和「轮询」：同调用、同结果，说明这一轮没带来任何新信息；同调用、不同结果，是在等一个状态变化，不该熔断。
3. **连续计数**。和上一轮指纹相同就加一，不同就归一；到阈值（连续 2~3 次）熔断。
4. **窗口周期检测**。连续计数抓不到「A、B 两个调用来回振荡」——每次指纹都在变，计数永远是 1。补一道：把最近 W 轮的指纹序列看成一个窗口（W 取 4），同一个窗口第二次出现，就判定进入了周期。

### 闸三：成本，按累计值算

预算闸要算**累计值**而不是单轮值——单轮都合规、累计烧穿才是常态。原因在循环的结构里：以 Anthropic Messages API 为例，API 不替你保存对话，每一轮都要把整段历史重发一遍。算一笔账：底座（系统提示词加工具定义）记 b，每轮新增（一次调用加一次结果）记 g，跑 n 轮的累计输入是 `n × b + g × n × (n - 1) / 2`。取 b = 2000、g = 1000：

| 轮数 n | 累计输入 token | 相对 10 轮 |
|---|---|---|
| 10 | 65,000 | 1 倍 |
| 20 | 230,000 | 约 3.5 倍 |
| 30 | 495,000 | 约 7.6 倍 |

轮数翻倍，账单涨 3.5 倍——这就是为什么步数闸同时是最便宜的成本闸。按模型单价折成金额即可，单价以官方定价页为准。

数字从哪来：OpenAI 侧读响应的 `usage` 字段，例如 `response.usage.total_tokens`；官方提醒，模型会为消息格式多消耗 token，只数文本得不到完整的输入 token 数，Responses API 请求可以先用输入 token 计数接口在发请求前算好。Anthropic 侧响应同样带用量信息，字段名以官方 API 参考为准。

还有两处悄悄吃掉预算的缓存问题，出自官方故障表的「Cache keeps invalidating」：

| 症状 | 原因 | 解法 |
|---|---|---|
| 每次请求都是缓存未命中 | `tool_choice`、thinking 配置或 `output_config.effort` 在请求之间变动 | 保持 `tool_choice` 稳定，或把 `cache_control` 断点放在变动点之前 |
| 对话中途加工具，缓存失效 | 新工具被插到了 `tools` 数组前面 | 从第一次请求起就用 `defer_loading: true` 声明它，让 tool search 按需加载 |

### 三道闸的最小可运行内核

纯本地、无需任何模型 API，直接复制运行：

```python
# loop_guard.py —— 循环预算三道闸的最小内核
# 运行：python3 loop_guard.py
import hashlib, json

MAX_STEPS    = 8       # 闸一：步数硬顶（经验值，见上表）
DUP_LIMIT    = 3       # 闸二：同一指纹连续出现 3 次即熔断（经验值）
WINDOW       = 4       # 闸二补充：最近 4 轮的指纹序列再次出现，判定为周期性打转（经验值）
TOKEN_BUDGET = 1000    # 闸三：token 预算硬顶，按累计值算（演示用小值）

A = {"name": "get_weather", "input": {"city": "上海"}}
B = {"name": "get_weather", "input": {"city": "北京"}}

def stuck(step):        # 事故一：前两轮换参数试探，第 3 轮起原地打转
    return {"name": "get_weather", "input": {"city": f"上海_v{step}"} if step < 3 else "上海"}}

def oscillate(step):    # 事故二：两个调用来回振荡——连续计数抓不到，要靠窗口检测
    return [A, B][(step - 1) % 2]

def fingerprint(name, args, result):
    # 归一化：先当对象处理，key 排序、字符串去空白并统一小写；结果摘要也进指纹
    norm = json.dumps({k.lower(): str(v).strip().lower() for k, v in sorted(args.items())}, sort_keys=True)
    return hashlib.md5((name + norm + result).encode()).hexdigest()

def guard(model):
    used, last, run, history, seen_window = 0, None, 0, [], set()
    for step in range(1, MAX_STEPS + 1):
        intent = model(step)
        used += 90                                             # 假设每轮消耗 90 token，累计
        if used > TOKEN_BUDGET:
            print(f"第 {step} 轮：预算耗尽（{used}>{TOKEN_BUDGET}），停止并汇报消耗明细"); return
        fp = fingerprint(intent["name"], intent["input"], "晴 26°C")
        run = run + 1 if fp == last else 1                     # 指纹一变，连续计数归 1
        last = fp
        history.append(fp)
        window = tuple(history[-WINDOW:])
        if len(window) == WINDOW:
            if window in seen_window:                          # 最近 4 轮的动作序列以前出现过
                print(f"第 {step} 轮：最近 {WINDOW} 轮动作序列重复，判定周期性打转，熔断"); return
            seen_window.add(window)
        if run >= DUP_LIMIT:
            print(f"第 {step} 轮：同一调用连续第 {run} 次出现，熔断并说明卡点"); return
        print(f"第 {step} 轮：执行 {intent['name']}({intent['input']})")
    print("步数触顶，返回进展摘要")

guard(stuck)
guard(oscillate)

# 预期效果：
# stuck     → 第 1~4 轮正常执行，第 5 轮被「重复熔断」拦下（同一调用连续第 3 次）；
#             没有这道闸，循环会一路空转到第 8 轮才被步数硬顶收走。
# oscillate → 连续计数始终是 1、抓不到，第 6 轮被窗口检测拦下。
# 把 TOKEN_BUDGET 改成 300 再跑：两种事故都在第 4 轮被预算闸先拦下（360>300）——谁先越线谁拦。
```

**怎么验证**：跑上面的脚本看熔断点；再把三个闸的数值分别调成必触发的量级，确认每一道都能独立拦住对应的失控形态——各自单独演练过，才敢说线上有底。

## 五、超时分层与幂等键：让重试不出事

重试有一个前提：重试必须安全。一个写操作超时了，你不知道它是没执行，还是执行了但响应没回来。直接重试，就是重复下单。这一节先把超时分层理清，再给幂等键。

### 超时分层

至少五层，从内到外。原则只有一条：内层的预算之和必须小于外层。

| 层 | 管什么 | 经验值 | 触发了算哪类失败 |
|---|---|---|---|
| 连接超时 | 建连与握手 | 几秒 | 瞬时（层一） |
| 单次模型请求 | 一次模型调用 | 给足。官方给的延迟直觉：提示词 token 几乎不增加延迟，大头在逐个生成 token | 瞬时；只读场景可直接重试 |
| 单次工具调用 | 一个工具函数或一次下游请求 | 按工具定：查询类短，批处理类长 | 读工具归层一；写工具先对账再定 |
| 单轮 | 模型请求加并行工具里最慢的那个（含重试与退避） | 大于前两者之和 | 记 trace；整轮重来前先查幂等键 |
| 任务墙钟 | 整个任务 | 交互 2~5 分钟；批处理 10~30 分钟 | 停止并保留现场 |

约束写成式子：`外层超时 > 内层超时 ×（1 + 重试次数）+ 退避等待总和`。算例：工具超时 5 秒、重试 3 次、退避 0.5 + 1 + 2 = 3.5 秒，最坏耗时 5 × 4 + 3.5 = 23.5 秒；再加模型请求 60 秒，单轮超时至少给 90 秒才留得出余量。内层比外层大的后果是外层先到点，内层的重试、清理、留痕全都来不及执行。

流式帮不上这个忙。官方说明：`stream: true` 让模型一有 token 就开始返回，降低的是首 token 时间，不改变拿齐全部 token 的总时长（流式的用法见 [08 结构化输出与流式](./08-结构化输出与流式.md)）。

### 幂等键

给有副作用的调用发一张「身份证」，让下游认得出「这是同一次请求」。

- **怎么算**：`key = sha256(任务 ID + 轮次 + 工具名 + 归一化参数)`。和重复检测用同一套归一化，但用途不同：指纹只读，用来发现循环；幂等键要随请求发给下游，用来防止重复执行。
- **两处用**：本地存一张「键 → 上次返回值」的表，重试时先查，命中就直接返回，不再调用；同时把键随请求带给下游，由下游去重——超时后重发，下游认出同一个键，返回第一次的结果，而不是再执行一遍。
- **什么时候必须**：写、发、扣这类不可重复的操作。超时后的重试尤其危险，因为请求可能已经成功。

```python
import hashlib, json

def idempotency_key(task_id, step, name, args):
    norm = json.dumps(args, sort_keys=True, ensure_ascii=False)
    return hashlib.sha256(f"{task_id}:{step}:{name}:{norm}".encode()).hexdigest()

results = {}                                   # 本地结果表：键 -> 上次的返回值

def call_write_tool(task_id, step, block, send):
    key = idempotency_key(task_id, step, block.name, block.input)
    if key in results:                         # 重试先查本地，命中就不重复执行
        return results[key]
    out = send(block, idempotency_key=key)     # 键随请求带给下游，由下游去重
    results[key] = out
    return out
```

两个要点。其一，轮次要进键：同一个工具、同一份参数，在任务里的第 3 轮和第 7 轮各调一次，是两次合法调用；重试第 3 轮的那一次才是重复。其二，下游是否支持幂等键、放在哪个请求头或参数里，以该服务的官方文档为准——HTTP 没有标准化的幂等键请求头，属于约定俗成。

**怎么验证**：把下游工具换成一个「收到后先执行、再睡到超时才返回」的桩，跑一次超时重试：不带幂等键，下游的执行次数是 2；带上以后是 1。

## 六、可观测先于智能：没有 trace 的 Agent 是黑盒

**为什么**。Agent 出问题时，你最需要的不是更聪明的模型，而是知道它此刻在干什么。没有 trace 的 Agent 出了问题，你连它在干什么都不知道：调过哪些工具、卡在哪一步、钱花在哪，复盘全靠猜。所以我把它排在智能前面——先能看，再谈优化。

**怎么做**。每一步都落一条 trace 记录，五个字段起步：输入、意图、耗时、结果摘要、消耗。

| trace 字段 | 记什么 | 出事时的用法 |
|---|---|---|
| step / 时间戳 | 第几轮、什么时刻 | 定位卡死的轮次，还原时间线 |
| 意图 | 想调什么工具、什么参数（敏感值脱敏） | 复盘决策为什么偏 |
| 耗时 | 模型推理与工具执行各占多少毫秒 | 找慢在哪一环 |
| 结果 | 结果摘要 + 成功/失败标记 | 还原现场 |
| 消耗 | 本轮 token 与累计值 | 对账预算闸 |

一行 JSONL 就够起步，别急着上观测平台：

```json
{"step":3,"ts":"2026-08-27T21:04:11+08:00","intent":"read_file(config/app.yaml)","model_ms":812,"tool_ms":15,"ok":true,"tokens_round":412,"tokens_total":1730}
```

这套思路不是 Agent 的新发明——它就是分布式系统的链路追踪，我把做分布式 IM 链路追踪实战的那套原样搬了过来：一条消息从接入层到存储要跨五六个服务，没有 traceId 串起来，排障就是盲人摸象；一个 Agent 任务跨几十次模型调用和工具执行，结构一模一样，每轮记一条、用任务 ID 串成链。IM 链路怎么串的，展开见 XZLL-IM 即时通讯项目的真实工程经验（仓库开源前的拆解先看掘金这篇：[万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。

并行之后 trace 要多记两样：一轮里每个调用各自的 `tool_use_id` 和它对应的 `is_error`。不然三个并行调用里一个失败，你只知道「这一轮出错了」，不知道是哪一个。

**怎么验证**：故意跑一个会失败的任务（比如把工具地址改错），然后只看 trace 文件回答三个问题：它一共走了几步、第几步开始不对、失败前最后一次成功调用是什么——三个问题都能在两分钟内从记录里答出来，可观测就及格了。从一行 JSONL 到成体系的追踪，见 [11 可观测性与追踪](./11-可观测性与追踪.md)。

## 七、踩坑：症状、原因、解法

前七条和最后一条对应官方 Handle tool calls 与 Troubleshooting 页里的原文（2026-11-24 复核）；中间三条（幂等键、抖动、累计预算）是由循环机制推导的，资料里没有对应原文：

| 症状 | 原因 | 解法 |
|---|---|---|
| 明明互不依赖，模型却总是串行调用 | 每个工具结果单独发了一条 user 消息 | 所有 `tool_result` 块放进同一条 user 消息 |
| `disable_parallel_tool_use` 像没生效 | 设晚了 | 设在返回 `tool_use` 的那次请求上；之后的请求对之前的调用没有影响 |
| 400：`tool_use ids were found without tool_result blocks immediately after` | 漏回了某个 `tool_use` 的结果；或 `tool_result` 不在 user 消息 `content` 的最前面 | 每个调用回一条结果；`tool_result` 块排在任何文本之前 |
| 400：`was found without a corresponding ... block` | 上一轮混着服务端工具，它在等你的客户端结果，而你的 user 消息在 `tool_result` 后面还带了别的 | 只发 `tool_result` 块，`tools` 数组保持不变 |
| 400：最新 assistant 消息的 `thinking` 块不能修改 | 回传前改动了模型的 thinking 块 | 整条 assistant 消息原样回传，再追加 `tool_result` |
| 同一个参数错误反复出现 | 工具描述太略，或没开 strict | 回去补 `description`；schema 在支持子集内就加 `strict: true` |
| 模型拒绝按工具结果行动，或反复请你确认工具结果里的指令 | 你把自己的指令写进了 `tool_result` 的内容 | 工具结果只放数据；指令放到 `tool_result` 之后的 user 轮次 |
| 超时后重试，下游多了一笔重复记录 | 写操作没有幂等键 | 带幂等键重试，本地和下游各去重一次 |
| 一批任务被限流后同时重试，再次被限流 | 退避没有抖动 | 指数加抖动；服务端给了等待时间就照做 |
| 预算闸没拦住，账单还是超了 | 只算了单轮消耗 | 按累计值算，见闸三的算例 |
| 对 tool input 原文做字符串匹配，换模型版本后失效 | 不同模型版本的 Unicode 与正斜杠转义不一样 | 解析之后再比，别拿序列化原文硬比 |

## 八、决策指引

| 场景 | 用 | 别用 | 理由 |
|---|---|---|---|
| 多个互不依赖的读操作 | 同轮并行 | 逐个串行的 for 循环 | 一轮的总耗时接近最慢的那个，而不是全部之和 |
| 写共享状态的操作 | `disable_parallel_tool_use: true`，或串成两轮 | 并行 | 竞态是亲手制造的 |
| 网络抖动、限流 | 层一：指数退避加抖动 | 把错误丢回模型让它重填参数 | 模型改不了网络 |
| 参数填错 | 层二：报错原文回传 | 原样重试同一份参数 | 重试一万次还是错的 |
| 权限不足、资源不存在 | 层三：停下来求助 | 重试 | 只会放大噪音 |
| 有副作用的工具 | 幂等键 | 裸重试 | 超时后的重试可能重复执行 |
| 只需要「模型能调几个函数」 | SDK 的 tool runner | 手写循环 | 官方划的线：需要自定义执行控制时才自己写；tool runner 代管循环、结果格式化和重试 |
| 省钱的第一刀 | 砍轮数 | 先换小模型 | 轮数翻倍账单涨 3.5 倍，累计成本对轮数是平方关系 |

## 关联篇目

多轮之间的记忆与状态怎么传，见 [03 记忆与状态管理](./03-记忆与状态管理.md)——本文的轨迹是「单任务内」的承接，跨任务、跨会话的记忆是另一套工程。上线前的最后一道防线，见 [05 评测与上线](./05-评测与上线.md)。不想自己造闸门和留痕，Claude Code 把事件门禁做成了现成能力，见 [07-Hooks](../claude-code/07-Hooks.md)。

三个相邻的专章：工具的声明、描述和 schema 怎么写，见 [09 工具设计](./09-工具设计.md)；留痕怎么做成完整的追踪体系，见 [11 可观测性与追踪](./11-可观测性与追踪.md)；模型输出怎么保证形状、流式怎么用，见 [08 结构化输出与流式](./08-结构化输出与流式.md)。

## 参考来源

- Anthropic · Tool use with Claude（概览）：https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview （2026-11-23；`disable_parallel_tool_use` 的写法、服务端工具与客户端工具同组调用时的行为出于此）
- Anthropic · How tool use works：https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works （2026-11-24；循环的规范形状、`pause_turn` 出于此）
- Anthropic · Handle tool calls：https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls （2026-11-24；`tool_result` 格式硬要求、`is_error`、有指导性的错误信息出于此）
- Anthropic · Troubleshooting tool use：https://platform.claude.com/docs/en/agents-and-tools/tool-use/troubleshooting-tool-use （2026-11-24；并行调用、缓存失效、thinking 块、转义差异各条出于此）
- OpenAI · Function calling：https://developers.openai.com/api/docs/guides/function-calling （2026-11-23；`function_call` / `function_call_output` 结构、推理模型回传 reasoning items 的提醒出于此）
- OpenAI · Production best practices：https://developers.openai.com/api/docs/guides/production-best-practices （2026-11-23；延迟来源与流式的作用出于此）
- OpenAI · Advanced usage：https://developers.openai.com/api/docs/guides/advanced-usage （2026-11-23；`usage` 字段与输入 token 计数出于此）
- OpenAI · Rate limits：https://developers.openai.com/api/docs/guides/rate-limits （2026-11-23；正文未缓存，仅作入口）

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
