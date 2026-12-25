# LangSmith 观测与评测：把每次运行记下来、判出好坏、比出进步

> 对照 LangSmith 官方文档 Evaluation（https://docs.langchain.com/langsmith/evaluation）及其评测概念、快速上手、评测器、实验、在线评测、标注队列、花费上限等页面核实，核实日期 **2026-11-24**；版本以官方为准。

## 先说结论

- 评测由三样东西组成：数据集、目标函数、评测器。缺一样都跑不起来。
- 评测分离线和在线。离线对着有参考答案的数据集，上线前跑；在线对着没有参考答案的生产 trace，上线后跑。
- 追踪是评测的地基。给已有实验加评测器，靠的是 trace；在线评测器直接挂在 trace 上。
- 评测器分四类：人、代码、LLM 判官、成对比较。能写成断言的别找模型。
- 在线评测器一跑，trace 的保留期自动升级；判官按条调用模型。上线前把过滤条件、采样率、花费上限配好。
- 三处资料没覆盖，本文不写：run 类型的完整清单与 splits、数据集切分、告警规则的配置细节。文中都标了「以官方为准」。

## 1. LangSmith 在开发生命周期里的位置

LangSmith 的测试工具做三件事：量化 Agent 质量、迭代提示词、在线调试。评测是其中的核心：按数据集和标准给输出打分，用来对比版本、发现回归、跟踪质量变化。一句官方的话点明了它的价值：把真实 trace 加进数据集，一次见过的失败就变成每次都要跑的测试。

LLM 的输出不确定，提示词、模型、输入的一点改动都可能明显影响结果。评测是把这个「不确定」变成可比数字的手段。

| | 离线评测 | 在线评测 |
|---|---|---|
| 什么时候 | 上线前 | 上线后 |
| 对什么跑 | 数据集里的样本，带参考输出 | 追踪产生的 run 和 thread，没有参考输出 |
| 能回答什么 | 答案对不对 | 质量模式、安全、真实表现 |
| 用途 | 基准对比、回归测试、单元测试、回测 | 实时监控、异常检测、把线上问题收进离线数据集 |

目标不同，决定了能评什么：离线能对着期望答案查对错；在线看的是质量模式、安全和真实行为。

生命周期是一个圈：开发和测试阶段用离线评测验证功能；首次部署后用在线评测监控生产行为；两者一起形成循环，在线评测暴露的问题变成离线用例，离线评测验证修复，在线评测确认线上确实变好了。

```text
追踪 ─→ 数据集 ─→ 评测器 ─→ 实验（对比基线）─→ 上线
  ↑                                                      │
  └──────── 在线评测 + 标注队列：把线上失败收回来 ←────────┘
```

两条流程：

离线：

1. 建数据集。样本来自手工整理、历史生产 trace、合成数据。
2. 定义评测器：人工、代码规则、LLM 判官、成对比较。
3. 跑实验。配置重复次数、并发、缓存。
4. 分析：基准对比、单元测试、回归测试、回测。

在线：

1. 部署。每次交互产生一个 run，没有参考输出。
2. 配置在线评测器：安全检查、格式校验、质量启发式、无参考的 LLM 判官。用过滤条件和采样率控成本。
3. 实时监控。评测器自动跑在 run 或 thread 上。
4. 建立反馈闭环。把失败的生产 trace 加进数据集，写针对性的评测器，用离线实验验证修复，再部署。

先评什么：把系统拆成关键组件（LLM 调用、检索步骤、工具调用、输出格式化），给每一块定质量标准。然后从手工样本起步，每个关键组件先写 5 到 10 个「好」的例子：

- RAG：好的检索（相关文档）、好的回答（准确、完整）。
- Agent：正确的工具选择、正确的参数格式、走过的轨迹。
- 聊天机器人：有帮助、符合品牌调性、回应了用户意图。

定义不出完美的参考输出也没关系，评测是迭代出来的。

## 2. 追踪：先把每一步记下来

### 2.1 账号与准备

- 注册：smith.langchain.com，不需要信用卡。Google、GitHub、邮箱都能登录。
- 建 API key：Settings page > **API Keys** > **Create API Key**，复制保存好。
- 跑评测要三样：LangSmith 账号、LangSmith API key、模型提供方的 API key。官方教程以 OpenAI 为例，LangSmith 可以配任何模型。

### 2.2 trace 是什么

一次请求在 LangSmith 里是一条 trace，trace 由 run 组成。run 上挂着输入、输出、中间步骤，还可能挂着反馈、元数据、错误状态。流水线的中间步骤以子 run 的形式挂在根 run 下面。

| 术语 | 含义 |
|---|---|
| run | 一次执行记录，含输入、输出、中间步骤 |
| thread | 相关 run 的集合，组成一段多轮对话 |
| trace | 一次请求产生的记录，由根 run 和它的子 run 构成 |
| feedback | 挂在 run 上的分数和值，来自人、代码评测器或判官 |
| Agent 环境 | run 归属的容器；评测器挂在某个 Agent 的环境上 |

### 2.3 接入方式一：SDK 的装饰器与包装器

Python：

```python
from langsmith import traceable, wrappers
from openai import OpenAI

# 包一层 OpenAI 客户端，所有模型调用自动进 trace
oai_client = wrappers.wrap_openai(OpenAI())

# 给函数加 traceable，输入输出进 trace
@traceable
def toxicity_classifier(inputs: dict) -> dict:
    instructions = (
      "Please review the user query below and determine if it contains any form of toxic behavior, "
      "such as insults, threats, or highly negative comments. Respond with 'Toxic' if it does "
      "and 'Not toxic' if it doesn't."
    )
    messages = [
        {"role": "system", "content": instructions},
        {"role": "user", "content": inputs["text"]},
    ]
    result = oai_client.chat.completions.create(
        messages=messages, model="gpt-5.4-mini", temperature=0
    )
    return {"class": result.choices[0].message.content}
```

TypeScript：

```typescript
import { OpenAI } from "openai";
import { wrapOpenAI } from "langsmith/wrappers";
import { traceable } from "langsmith/traceable";

// 包一层 OpenAI 客户端，所有模型调用自动进 trace
const oaiClient = wrapOpenAI(new OpenAI());

// 给函数加 traceable，输入输出进 trace
const toxicityClassifier = traceable(
  async (text: string) => {
    const result = await oaiClient.chat.completions.create({
      messages: [
        {
          role: "system",
          content: "Please review the user query below and determine if it contains any form of toxic behavior, such as insults, threats, or highly negative comments. Respond with 'Toxic' if it does, and 'Not toxic' if it doesn't.",
        },
        { role: "user", content: text },
      ],
      model: "gpt-5.4-mini",
      temperature: 0,
    });

    return result.choices[0].message.content;
  },
  { name: "toxicityClassifier" }
);
```

| 工具 | 作用 |
|---|---|
| `@traceable` | 记下这个函数的输入和输出，成为一个 run |
| `@traceable(run_type="retriever")` | 给 run 标类型。检索步骤这样标，trace 里一眼能分出检索和生成 |
| `wrappers.wrap_openai`（JS：`wrapOpenAI`） | 包住 OpenAI 客户端，异步客户端 `AsyncOpenAI()` 同样能包 |
| `{ name: "..." }`（JS） | 给 run 起名 |

完整的 run 类型清单，本轮资料没有覆盖，以官方为准。

### 2.4 接入方式二：LangGraph

官方的 LangGraph 评测教程里，图就是普通的 `workflow.compile()`，没有任何追踪代码。教程只设了三个环境变量：

```bash
export LANGSMITH_TRACING="true"
export LANGSMITH_API_KEY="<Your LangSmith API key>"
export OPENAI_API_KEY="<Your OpenAI API key>"
```

模型走 `init_chat_model(...)` 这类 LangChain 接口，trace 自动产生。评测时把编译后的图交给 `evaluate()`（5.2 节）。图本身怎么写，在 `./07-用LangGraph造Agent.md`。

### 2.5 接入方式三：OpenTelemetry

应用已经用 OpenTelemetry 埋点、又不想用 LangSmith SDK 的 `evaluate()` 时，把 trace 路由到一个实验会话。四步：

1. 在 LangSmith 里建实验会话。
2. 把 OpenTelemetry 配置成往 LangSmith 发 trace。
3. 加特定的 span 属性，把 trace 关联到实验和数据集样本。
4. 对数据集里的每个样本跑一遍应用。

相关的包，Python 是 `langsmith`、`opentelemetry-sdk`、`opentelemetry-exporter-otlp`；JS/TS 是 `langsmith`、`@opentelemetry/api`、`@opentelemetry/sdk-trace-node`、`@opentelemetry/sdk-trace-base`、`@opentelemetry/exporter-trace-otlp-http`、`@opentelemetry/resources`。

```bash
LANGSMITH_ENDPOINT="https://api.smith.langchain.com"
LANGSMITH_API_KEY="<your-langsmith-api-key>"
OTEL_EXPORTER_OTLP_ENDPOINT="https://api.smith.langchain.com/otel/"
```

`LANGSMITH_ENDPOINT` 是你的 LangSmith API 地址，`OTEL_EXPORTER_OTLP_ENDPOINT` 是这个地址加 `/otel`。自托管部署的 API 地址带 `/api/v1`，比如 `https://<host>/api/v1`。

建实验会话，它把这次评测的 trace 归到一起：

```python
from langsmith import Client

client = Client()

experiment_name = "my-agent-experiment"
dataset_id = "<your-dataset-id>"  # 在界面或 SDK 里能找到

project = client.create_project(
    project_name=experiment_name,
    reference_dataset_id=dataset_id,
)

experiment_id = str(project.id)
```

```typescript
import { Client } from "langsmith";

const client = new Client({ apiKey: process.env.LANGSMITH_API_KEY });

const project = await client.createProject({
  projectName: "my-agent-experiment",
  referenceDatasetId: "your-dataset-id",
});

const experimentId = project.id;
```

在界面里建好并绑定到数据集的评测器，会自动跑在实验 trace 上。第 3 步用到的 span 属性名，在本轮资料的截断部分之外，以官方页为准。

### 2.6 接入方式四：不在 LangChain 体系里的 SDK

官方的 OpenTelemetry 评测教程用的示例 Agent 不来自 LangChain，并说明这套做法适用于任何 OpenTelemetry 埋点的应用。所以不在 LangChain / LangGraph 里的框架，官方给的路径是 OpenTelemetry。针对具体第三方 SDK 的追踪包装器清单，本轮资料没有覆盖，以官方为准。

### 2.7 元数据、标签、splits

本轮资料对这三样的覆盖有限，只写能确认的：

- **元数据**：用来筛。在线评测器的过滤条件可以按元数据匹配，比如 trace 上带了 `plan_type`，只对来自企业客户的 trace 跑评测。成对比较的实验也能用 `metadata` 参数挂元数据。
- **标签、splits**：筛选器和评测器用的是同一套字段与运算符，但标签和 splits 的写入 API，本轮资料没有覆盖，以官方为准。

### 2.8 怎么读一条 trace

拿到一条 trace，按这个顺序看：

1. **先看根 run 的输入和输出。** 问题出在输入本身（用户问错了、缺信息），还是出在输出，先分清。
2. **看有没有错误。** 实验里可以按 `has_error=False` 把成功的挑出来，剩下的就是失败的。
3. **沿子 run 往下钻。** 模型调用、检索、工具调用各是一个子 run。`load_nested=False` 时评测器只拿到根 trace，要看中间步骤就把它打开。
4. **看反馈。** 人工标注、在线评测器的分数都挂在 run 上，复合分数也以反馈的形式出现。
5. **看它属于哪个 thread。** 多轮对话的每一轮是一个独立的 run，靠共享的 thread ID 归到同一个 thread。

通用的追踪原理和 OpenTelemetry 的来龙去脉在 `../agent开发/11-可观测性与追踪.md`。

## 3. 数据集

### 3.1 建之前想清楚三件事

| 问题 | 官方建议 |
|---|---|
| 样本长什么样 | 至少有输入。能有参考输出最好。schema 可以任意定义，比如 RAG 期望召回的文档、Agent 期望走的步骤 |
| 要多少个 | 没有硬性规定，覆盖住要防的边界情况就行。10 到 50 个样本已经很有价值，之后持续加 |
| 从哪来 | 新项目先手工标 10 到 20 个。数据集是活的，看到真实用法和痛点后持续生长；合成数据可以用来扩充，起步阶段先不管 |

### 3.2 来源一：手工写

```python
from langsmith import Client

ls_client = Client()
dataset = ls_client.create_dataset("weather agent")
ls_client.create_examples(
    inputs=[{"question": q} for q in questions],
    outputs=[{"answer": a} for a in answers],
    dataset_id=dataset.id,
)
```

另一种参数形态，带数据集名和 `examples` 列表：

```python
ideas = ["universal basic income", "nuclear fusion", "hyperloop", "nuclear powered rockets"]
dataset = ls_client.create_dataset("research ideas")
ls_client.create_examples(
    dataset_name=dataset.name,
    examples=[{"inputs": {"idea": i}} for i in ideas],
)
```

`create_examples` 的两种写法在官方例子里都出现过：`inputs` 加 `outputs` 加 `dataset_id`；或者 `examples` 加 `dataset_name`。

### 3.3 来源二：生产 trace

把真实 trace 加进数据集，一次见过的失败就变成每次都要跑的测试。在线评测暴露的问题就这样收进离线数据集。标注队列里的条目可以用 **Add to Dataset** 直接导出；从已有 run 加样本时，附件可以选择性地一起带过去。

回测用的是同一个思路：把生产日志转成数据集，新版本在上面跑一遍。新模型发布时常用这招，拿最近的生产运行去测，再和当时的线上结果比。

### 3.4 来源三：合成

官方提到合成数据生成可以扩充数据集，但起步的建议是手工标 10 到 20 个。合成样本的生成工具和用法，本轮资料没有覆盖，以官方为准。

### 3.5 切分

数据集切分的界面和 API，本轮资料没有覆盖，以官方为准。

### 3.6 多模态样本：用附件，别用 base64

图片、音频、文档可以 base64 编码后塞进样本，但编码后的数据比原文件还大，传得慢，界面上也没有针对文件类型的展示。附件的好处是上传下载快、界面能预览。

界面上两种加法：从已有 run 添加时选择性地带附件；或者在数据集的 **Examples** 标签里点 **+ Example**，再用 **Upload Files** 上传。

提示词和评测器里引用附件：

| 写法 | 含义 |
|---|---|
| `{{attachment.file_name}}` | 引用附件列表里文件名为 `file_name` 的那一个 |
| `{{attachments}}` | 引用全部附件 |

评测器用的模型必须同时支持该输入模态和结构化输出。音频附件目前只有 Gemini 支持；图片和 PDF 用任何支持结构化输出的视觉模型。多模态输入本身的处理在 `../agent开发/14-多模态与文档理解.md`。

## 4. 评测器

### 4.1 有哪几类

| 类型 | 谁来判断 | 适合 | 成本 |
|---|---|---|---|
| 代码 | 规则 | 能写成断言的东西：代码能否编译、JSON 能否解析、长度、是否调了预期的工具 | 几乎为零 |
| LLM 判官 | 模型 | 没有唯一正确答案的文本：有帮助、相关、语气 | 每条一次模型调用 |
| 成对比较 | 模型 | 主观任务里判断 A 好还是 B 好 | 每对样本一次模型调用 |
| 决策模型 | 模型 | 要带类型的答案：概率、选项、分数 | 每个问题一次调用 |
| 复合 | 公式 | 多个分数合成一个总分 | 不调模型 |
| 人 | 标注员 | 判官判不准的、要定标准的 | 人工 |

官方列出的实现还有摘要（summary）评测器，本轮资料只见到名字，以官方为准。

### 4.2 LLM 判官：SDK 写法

需要 `langsmith>=0.2.0`。一个 LLM 判官评测器由三部分组成：

| 组成 | 含义 |
|---|---|
| 评测器函数 | 收到样本的输入和应用输出，用 LLM 打分。返回布尔、数字、字符串，或带分数信息的字典 |
| 目标函数 | 被评的应用逻辑，用 `@traceable` 包起来 |
| 数据集与 `evaluate()` | 在每个样本上跑目标函数，再跑评测器 |

```python
from langsmith import evaluate, traceable, wrappers, Client
from openai import OpenAI
from pydantic import BaseModel

# 包一层 OpenAI 客户端，所有 LLM 调用自动进 trace
oai_client = wrappers.wrap_openai(OpenAI())

# 1. 评测器函数
def valid_reasoning(inputs: dict, outputs: dict) -> bool:
    """用 LLM 判断推理和答案是否一致。"""
    instructions = """
Given the following question, answer, and reasoning, determine if the reasoning
for the answer is logically valid and consistent with the question and the answer."""

    # 结构化输出，直接拿布尔分数
    class Response(BaseModel):
        reasoning_is_valid: bool

    msg = f"Question: {inputs['question']}\nAnswer: {outputs['answer']}\nReasoning: {outputs['reasoning']}"

    response = oai_client.beta.chat.completions.parse(
        model="gpt-6.1-sol",
        messages=[{"role": "system", "content": instructions}, {"role": "user", "content": msg}],
        response_format=Response,
    )

    return response.choices[0].message.parsed.reasoning_is_valid

# 2. 目标函数
@traceable
def dummy_app(inputs: dict) -> dict:
    return {"answer": "hmm i'm not sure", "reasoning": "i didn't understand the question"}

# 3. 数据集
ls_client = Client()
dataset = ls_client.create_dataset("big questions")
examples = [
    {"inputs": {"question": "how will the universe end"}},
    {"inputs": {"question": "are we alone"}},
]
ls_client.create_examples(dataset_id=dataset.id, examples=examples)

# 4. 跑评测
results = evaluate(
    dummy_app,
    data=dataset,
    evaluators=[valid_reasoning],
)
```

用结构化输出拿布尔分数，判官就不用解析自由文本。

样本带参考答案时，评测器函数加一个 `reference_outputs` 参数（JS/TS 是 `referenceOutputs`），LangSmith 自动把样本的参考输出传给声明了这个参数的评测器。

要快速起步，官方指了一条路：`openevals` 提供现成的 LLM 判官评测器。

### 4.3 LLM 判官：界面写法

离线评测的 LLM 判官也可以在界面上配。入口有三个：**Evaluators** 页面、数据集的 **Evaluators** 标签、Agent 环境在 **Tracing** 页的 **Online Evaluators** 标签。都是点 **+ Evaluator**，在 **Create from scratch** 下选 **LLM-as-a-Judge Evaluator**；或者 **Create from a template**，从现成模板改。

配置两步：写判官的指令；选把输入、输出、参考输出里的哪些部分传给判官。

模板按类别组织。**Recommended** 区放常用模板，其余分组：Security、Safety、Quality、Conversation、Trajectory、Image Evaluations、Voice Evaluation。

一个省事的联动：数据集样本如果是用标注队列里的断言（assertions）建的，LLM 判官可以读 `example.outputs["assertions"]`，逐条对照应用输出打分。

用 SDK 建的评测器和界面建的在界面上看起来一样。决策模型评测器例外，只能界面建。

### 4.4 代码评测器：能写成规则的别找模型

```python
def concise(inputs: dict, outputs: dict) -> bool:
    return len(outputs["output"]) < 3 * len(inputs["idea"])
```

代码评测器的典型用途是校验结构或统计属性。它也能挂到线上，在 LangSmith 里直接写 Python 或 JavaScript。命名要注意：这个名字既是你代码里引用评测器的名字，也是它产生的反馈的名字。

### 4.5 决策模型评测器

决策模型回答关于文本的结构化问题，返回带类型的答案（概率、选项、分数），不是自由文本。用它当判官，每个问题的答案记在各自的反馈键下，不用写输出 schema，也不用解析自由文本的推理。

| 模型 | 提供方 | 准备 |
|---|---|---|
| `gpt-6-luna` | OpenAI | OpenAI API key 存为工作区 secret，默认名 `OPENAI_API_KEY` |
| Jev | TypeSafe | TypeSafe API key 存为工作区 secret，默认名 `TYPESAFE_API_KEY` |

要经别的提供方或自己的服务器调用，用 OpenAI-Decisions 兼容或 TypeSafe 兼容的端点。

| 问题类型 | 返回 | 用在哪 |
|---|---|---|
| Predicate（TypeSafe 叫 Noul） | 0 到 1 的概率。接近 1 是，接近 0 否，接近 0.5 不确定 | 是非判断，比如输出里有没有个人信息。指令写成是非问句，可以说明真和假各指什么 |
| Choice | 从固定的无序列表里选一项 | 分类，比如用户是在提问、提请求，还是都不是。每项给名字，名字不自解释就加描述 |
| Score | 有序等级上的分，可以落在两级之间 | 程度，比如用户有多沮丧。等级从 0 开始按顺序定义 |

| 限制 | 取值范围 |
|---|---|
| 每个 Choice 问题的选项数 | 2 到 255 |
| 每个 Score 问题的等级数 | 2 到 10 |

两个细节：OpenAI Decisions API 没有存放真假描述的字段，所以 OpenAI 模型和兼容端点上，LangSmith 把这两段描述拼进问题的指令里。决策模型评测器只能在界面建，SDK 还不支持。

### 4.6 成对比较

有些任务判断「A 比 B 好」比给各自打分容易。摘要就是：问「哪段更清楚简洁」比给清晰度打分简单。成对比较评的是**已有的**两个实验，不重跑应用。

需要 `langsmith>=0.2.0`（Python）或 `langsmith>=0.2.9`（JS）。超过两个实验用 `evaluate_comparative()`。

| 参数 | 含义 | 默认值 |
|---|---|---|
| `target` | 要比较的两个已有实验，uuid 或实验名 | 必填 |
| `evaluators` | 成对评测器列表 | 必填 |
| `randomize_order`（JS：`randomizeOrder`） | 是否每次评测随机调换两个输出的顺序，减轻位置偏差 | `False` |
| `experiment_prefix`（JS：`experimentPrefix`） | 成对实验名的前缀 | `None` |
| `description` | 实验描述 | `None` |
| `max_concurrency`（JS：`maxConcurrency`） | 最大并发评测数 | `5` |
| `client` | 使用的 LangSmith 客户端 | `None` |
| `metadata` | 挂在成对实验上的元数据 | `None` |
| `load_nested`（JS：`loadNested`） | 是否加载实验的全部子 run。`False` 时评测器只拿到根 trace | `False` |

位置偏差主要靠提示词工程解决，`randomize_order` 是另一层可选的缓解。

成对评测器就是参数名固定的函数，可以取下面参数的任意子集：

| 参数 | 类型 | 含义 |
|---|---|---|
| `inputs` | `dict` | 一个样本的输入 |
| `outputs` | `list[dict]` | 两项，两个实验在该输入上的输出 |
| `reference_outputs`（JS：`referenceOutputs`） | `dict` | 该样本的参考输出，有才给 |
| `runs` | `list[Run]` | 两项，两个实验在该样本上的完整 `Run` 对象。需要中间步骤或元数据时用 |
| `example` | `Example` | 完整的数据集样本，含输入、输出、元数据 |

多数场景只用 `inputs`、`outputs`、`reference_outputs`。

返回值二选一：

- 字典：`key` 是反馈键；`scores` 是从 run ID 到分数的映射；`comment` 是字符串，通常放模型的推理。
- 两项的分数列表（仅 Python）：顺序和 `runs` / `outputs` 一致，反馈键用评测器函数名。

```python
from langsmith import evaluate, wrappers
from openai import OpenAI
from pydantic import BaseModel

oai_client = wrappers.wrap_openai(OpenAI())


class Verdict(BaseModel):
    better_index: int


def pairwise_clarity(inputs: dict, outputs: list[dict]) -> list[int]:
    """判断两段摘要哪段更清楚简洁。返回两项分数，顺序同 outputs。"""
    instructions = (
        "You are comparing two summaries of the same text. "
        "Decide which summary is clearer and more concise. "
        "Use 0 for the first and 1 for the second."
    )
    msg = (
        f"Text:\n{inputs['text']}\n\n"
        f"Summary A:\n{outputs[0]['output']}\n\n"
        f"Summary B:\n{outputs[1]['output']}"
    )
    response = oai_client.beta.chat.completions.parse(
        model="gpt-6.1-sol",
        messages=[{"role": "system", "content": instructions}, {"role": "user", "content": msg}],
        response_format=Verdict,
    )
    verdict = response.choices[0].message.parsed
    return [1, 0] if verdict.better_index == 0 else [0, 1]


evaluate(
    ["summary-v1", "summary-v2"],  # 换成你的两个实验名或 uuid
    evaluators=[pairwise_clarity],
    randomize_order=True,
)
```

函数名 `pairwise_clarity` 就是反馈键。官方建议成对比较的反馈键和普通反馈区分开，加 `pairwise_` 或 `ranked_` 前缀。

### 4.7 复合评测器

把多个评测器的分数合成一个。界面上可以算加权平均或加权求和，权重可配。

步骤：选 Agent，进 **Tracing**，选环境，点 **Online Evaluators** 标签，点 **+ Evaluator**，在 **Create from scratch** 下点 **Composite Score**。命名，选聚合方式，加要纳入的反馈键，设权重，点 **Create**。权重默认相等。

| 聚合方式 | 公式 |
|---|---|
| Average | ∑(weight × score) / ∑(weight) |
| Sum | ∑(weight × score) |

算例。`correctness` 得 0.8、权重 3，`helpfulness` 得 0.6、权重 1：

- Average = (3 × 0.8 + 1 × 0.6) / (3 + 1) = 3.0 / 4 = **0.75**
- Sum = 3 × 0.8 + 1 × 0.6 = **3.0**

四条要知道的：

- 分数以反馈的形式挂在 run 上。可以按复合分数、或者复合分数过某个阈值来筛 run，也能建图表看它随时间的变化。
- 权重建完之后还能改。改完，所有挂了这个评测器的 run 的分数一起更新。
- **任何一个成分评测器没挂在某个 run 上，这个 run 的复合分数就不会计算。**
- 复合评分评测器只属于单个 tracing 项目和数据集，不出现在 **Evaluators** 表里。

### 4.8 LangChain Tuned Evaluators（beta）

LangChain 托管的专用判官。提示词和判官模型由 LangChain 编写、测试、版本化、维护，你只管用反馈找问题、修 Agent。目前资料里写明的一个是 Perceived Error (Tuned)：检测对话里有没有 Agent 犯错、误解请求、把方向带偏的证据，返回 `true` 或 `false`。证据包括用户纠正、重复请求、拒绝动作、矛盾回应、承认错误、持续误解、问题没解决。

它的用处：

- 找出没有产生系统错误、也没有用户评分的失败。
- 筛出要查的对话，对着原始交互看评测器的解释。
- 对比被标记的 thread，找出反复出现的失败模式。
- 把有用的 thread 加进评测数据集，或者把拿不准的送给人审。
- 拿 traced 失败里抽出来的样本，测 Agent 的改动。

用它的前提：

- 组织管理员在 **Settings** 里选 **Tuned evaluators**，打开 **Enable LangChain Tuned evaluators** 并接受条款。打开后组织里所有工作区可用，Workspace Admin 和 Workspace Editor 能把它挂到 Agent 环境上。评测数据用 LangChain 托管的 API key 处理。
- 来源必须是用了 threads 的 Agent 环境。它不能跑在单个 run 上。
- thread 的 trace里要有受支持的消息列表：至少一条非空的用户消息后面跟一条非空的助手消息。
- 每个 thread 至少两条 trace。

挂上去：**Tracing** 页的 **Online Evaluators** 标签，点 **+ Evaluator**，在 **LangChain Tuned** 下选 **Perceived Error (Tuned)**，可选配过滤和采样率，点 **Save**。创建前 LangSmith 会检查环境里最近的 thread；环境没有 thread，或者最近的 thread 都没有兼容的消息结构，会被拦住。

关掉开关会暂停已挂的 Tuned 评测器，配置保留，再打开时恢复。这类评测器的接口和行为在正式发布前可能变化。

### 4.9 给评测器的花费设上限

每个评测器可以设每周 LLM 花费上限，防止一个评测器吃掉预算。LangSmith 记录本周至今的评测器花费，周一 12AM UTC 重置。上限可以是一个组织级的默认值，也可以在某个挂载的 Agent 环境或数据集上单独覆盖。

| 上限类型 | 在哪设 | 谁能看、谁能改 |
|---|---|---|
| 组织默认上限 | 组织 **Settings** > **Usage Configuration** | 查看和修改都要 `organization:manage` |
| 单个评测器的覆盖值 | 编辑评测器 > **Advanced** > **Spend limit** | 所有人能看，修改要 `organization:manage` |

怎么生效：每次评测器跑完记一笔，从周一 12AM UTC 累计到现在。总额到了上限，LangSmith 在那个挂载的环境或数据集上暂停这个评测器。在途的运行可能让总额略微超出。Agent 和 trace 不受影响，只是评测器停止出分，等到重置，或者有人手动调高上限。

一条要先确认的：设置花费上限只支持 OpenAI、Anthropic、Gemini 的模型，而且只对在 LangSmith 里配了定价的模型生效。设了上限之后，不支持的模型不能再用于评测器。依赖上限之前，先确认模型定价已配置。界面上把本周至今这个窗口标成 **this week**。

LangSmith 另有按 trace、按模型的成本追踪和追踪用量限制，本文资料没有展开。

### 4.10 管理评测器

评测器是工作区级资源。一个评测器可以挂到多个 trace 容器和数据集上，不用每次重建。它挂在某个 Agent 的环境上。只挂 **Production**，就只给生产流量打分，不给你本地的 run 打分。

左侧栏 **Evaluators** 页的表格：

| 列 | 含义 |
|---|---|
| Name | 评测器名 |
| Type | **LLM as a judge** 或 **Code** |
| Feedback Key | 评测器产生的反馈键 |
| Environments & Datasets | 挂在哪些 Agent 环境和数据集上 |
| Evaluator Trace Count (this week) | 过去一周跑过的 trace 数。只在开启花费追踪时显示；代码评测器或没挂规则的评测器显示 **–** |
| Spend (this week) | 过去一周的估算美元花费。显示条件同上 |
| Spend Status | **Under limits**、**Unlimited**，或者已触到一个或多个上限。只在开启花费追踪时显示；代码评测器显示 **–** |
| Created By | 创建者 |
| Updated At | 最后修改时间 |
| Created At | 创建时间 |

界面建评测器的三条路：

- **Create from scratch**：LLM-as-a-Judge、Decision Model 或 Code 评测器。
- **Add a LangChain Tuned Evaluator**：不用配提示词、模型、API key。
- **Create from a template**：从现成模板起步。

从 Agent 环境或数据集那一侧进，还能 **attach an existing evaluator**，或者建复合评测器。

评测器分数是 LangSmith Engine 的高优先级信号：它挑 trace 来分析时会优先拉低分 trace。给环境挂上评测器，Engine 在这个环境里找到的问题就更准。

## 5. 实验

### 5.1 目标函数：评多大范围

目标函数是被评的那部分应用：一次带新提示词的 LLM 调用、一个模块、或者整条工作流。范围越小，结果越好定位；范围越大，越接近用户的真实体验。

Python 里大的评测任务官方推荐用异步版 `aevaluate()`，参数和 `evaluate()` 相同，只是目标函数要是异步的。JS/TS 的 `evaluate()` 本身就是异步的。任务大的时候配 `max_concurrency` / `maxConcurrency`，把数据集拆到多个线程上并行。

### 5.2 评测 LangGraph 图

图的一次调用可能包含很多次 LLM 调用，调哪些还取决于前面的输出。官方把图评测拆成三种：

| 类型 | 评什么 | 输入 | 输出 |
|---|---|---|---|
| Final Response | 最终回答对不对，把 Agent 当黑盒 | 用户输入，可选工具列表 | 最终回复 |
| Single step | 单独一步对不对，比如有没有选对工具 | 这一步的输入 | 这一步的输出 |
| Trajectory | 走的路径对不对，比如工具调用序列 | 任务描述 | 实际走过的轨迹 |

最常见的是端到端：对每个样本评图的最终输出。写法上是把编译后的图或者单个图节点传给 `evaluate()` / `aevaluate()`。官方强调这部分与框架无关。

只评最终回答有三个代价：跑得慢；Agent 内部发生的事没被评到，失败时难定位；合适的指标有时很难定义。常见做法是三种一起用。

一个端到端的例子。被评的图：

```python
from typing import Annotated, Literal, TypedDict

from langchain.chat_models import init_chat_model
from langchain.tools import tool
from langgraph.graph import END, START, StateGraph
from langgraph.graph.message import add_messages
from langgraph.prebuilt import ToolNode


class State(TypedDict):
    messages: Annotated[list, add_messages]


@tool
def search(query: str) -> str:
    """Call to surf the web."""
    # 假的搜索，只是占位
    if "sf" in query.lower() or "san francisco" in query.lower():
        return "It's 60 degrees and foggy."
    return "It's 90 degrees and sunny."


tools = [search]
tool_node = ToolNode(tools)
model = init_chat_model("claude-sonnet-4-6").bind_tools(tools)


def should_continue(state: State) -> Literal["tools", END]:
    last_message = state["messages"][-1]
    if last_message.tool_calls:
        return "tools"
    return END


def call_model(state: State):
    response = model.invoke(state["messages"])
    return {"messages": [response]}


workflow = StateGraph(State)
workflow.add_node("agent", call_model)
workflow.add_node("tools", tool_node)
workflow.add_edge(START, "agent")
workflow.add_conditional_edges("agent", should_continue)
workflow.add_edge("tools", "agent")
app = workflow.compile()
```

数据集、目标函数、评测器、运行：

```python
from langsmith import Client, evaluate

questions = [
    "what's the weather in sf",
    "what's the weather in san fran",
    "what's the weather in tangier",
]
answers = [
    "It's 60 degrees and foggy.",
    "It's 60 degrees and foggy.",
    "It's 90 degrees and sunny.",
]

ls_client = Client()
dataset = ls_client.create_dataset("weather agent")
ls_client.create_examples(
    inputs=[{"question": q} for q in questions],
    outputs=[{"answer": a} for a in answers],
    dataset_id=dataset.id,
)


def target(inputs: dict) -> dict:
    return app.invoke({"messages": [{"role": "user", "content": inputs["question"]}]})


def ends_with_answer(inputs: dict, outputs: dict) -> bool:
    # Final Response 的最低要求：最后一条消息是回答，不是又一次工具调用
    return not outputs["messages"][-1].tool_calls


results = evaluate(
    target,
    data=dataset,
    evaluators=[ends_with_answer],
    max_concurrency=2,
)
```

官方页在数据集之后截断了，没给出目标函数怎么写。这里的 `target` 是按官方另一个例子里 `messages` 的字典写法补的桥接。

### 5.3 评测中间步骤

RAG 要分开评两件事：检索有没有召回正确的文档；生成有没有基于召回的文档给出正确答案。官方的例子里，前一件用自定义评测器，后一件用 LLM 评测器。做法是让评测器遍历 `run` / `rootRun` 参数，一个 `Run` 对象，装着流水线的中间步骤。

被评的流水线，检索那一步标了类型：

```python
import wikipedia as wp
from openai import OpenAI
from langsmith import traceable, wrappers

oai_client = wrappers.wrap_openai(OpenAI())

@traceable
def generate_wiki_search(question: str) -> str:
    """Generate the query to search in wikipedia."""
    instructions = (
        "Generate a search query to pass into wikipedia to answer the user's question. "
        "Return only the search query and nothing more. "
        "This will passed in directly to the wikipedia search engine."
    )
    messages = [
        {"role": "system", "content": instructions},
        {"role": "user", "content": question}
    ]
    result = oai_client.chat.completions.create(
        messages=messages,
        model="gpt-5.4-mini",
        temperature=0,
    )
    return result.choices[0].message.content

@traceable(run_type="retriever")
def retrieve(query: str) -> list:
    """Get up to two search wikipedia results."""
    results = []
    for term in wp.search(query, results = 10):
        try:
            page = wp.page(term, auto_suggest=False)
            results.append({
                "page_content": page.summary,
                "type": "Document",
                "metadata": {"url": page.url}
            })
        except wp.DisambiguationError:
            pass
        if len(results) >= 2:
            return results

@traceable
def generate_answer(question: str, context: str) -> str:
    """Answer the question based on the retrieved information."""
    instructions = f"Answer the user's question based ONLY on the content below:\n\n{context}"
    messages = [
        {"role": "system", "content": instructions},
        {"role": "user", "content": question}
    ]
    result = oai_client.chat.completions.create(
        messages=messages,
        model="gpt-5.4-mini",
        temperature=0
    )
    return result.choices[0].message.content

@traceable
def qa_pipeline(question: str) -> str:
    """The full pipeline."""
    query = generate_wiki_search(question)
    context = "\n\n".join([doc["page_content"] for doc in retrieve(query)])
    return generate_answer(question, context)
```

依赖：`pip install -U langsmith langchain[openai] wikipedia`，需要 `langsmith>=0.3.13`。

评测器的骨架只到参数名为止：

```python
def retrieval_evaluator(inputs: dict, outputs: dict, run) -> bool:
    # run（JS/TS 里叫 rootRun）里是这条 trace 的中间步骤
    ...
```

`Run` 对象里中间步骤的字段结构，本轮资料在评测器代码之前截断了，以官方的 run 数据格式页为准。所以这里不给遍历代码。

### 5.4 实验配置：重复、并发、缓存

| 配置 | 参数 | 作用 |
|---|---|---|
| 重复 | `num_repetitions` | 整个实验跑几遍。LLM 输出不确定，多跑几遍估得更准。每一遍都重跑目标函数和全部评测器 |
| 并发 | `max_concurrency` | `evaluate()`：跑目标函数和评测器的最大并发线程数。`aevaluate()`：用信号量限制，每个样本一个任务，参数是最大并发样本数 |
| 缓存 | 环境变量 `LANGSMITH_TEST_CACHE` | 设成一个有写权限的目录。之后的实验遇到完全相同的 API 调用，直接复用磁盘上的结果 |

算例：50 个样本、`num_repetitions=3`，目标函数跑 150 次，每个评测器也跑 150 次。

### 5.5 异步：`aevaluate()`

需要 `langsmith>=0.3.13`。参数和 `evaluate()` 相同，目标函数换成异步的，评测器同步异步都行。也可以写成 `from langsmith import aevaluate`。

```python
from langsmith import wrappers, Client, traceable
from openai import AsyncOpenAI

oai_client = wrappers.wrap_openai(AsyncOpenAI())

@traceable
async def researcher_app(inputs: dict) -> str:
    instructions = """You are an excellent researcher. Given a high-level research idea, \
list 5 concrete questions that should be investigated to determine if the idea is worth pursuing."""

    response = await oai_client.chat.completions.create(
        model="gpt-5.4-mini",
        messages=[
            {"role": "system", "content": instructions},
            {"role": "user", "content": inputs["idea"]},
        ],
    )
    return response.choices[0].message.content

def concise(inputs: dict, outputs: dict) -> bool:
    return len(outputs["output"]) < 3 * len(inputs["idea"])

ls_client = Client()
ideas = ["universal basic income", "nuclear fusion", "hyperloop", "nuclear powered rockets"]
dataset = ls_client.create_dataset("research ideas")
ls_client.create_examples(
    dataset_name=dataset.name,
    examples=[{"inputs": {"idea": i}} for i in ideas],
)

results = await ls_client.aevaluate(
    researcher_app,
    data=dataset,
    evaluators=[concise],
    max_concurrency=2,
    experiment_prefix="gpt-5.4-mini-baseline",  # 不写则随机
)
```

### 5.6 给已有实验加评测器

改了评测标准，或者加了新评测器，不想重跑应用。把实验名或 ID 传给 `evaluate()` / `aevaluate()`，代替目标函数，评测器跑在原实验已有的 trace 上，能读到输入、输出和记录下来的中间步骤。只有 Python SDK 支持。

```python
from langsmith import evaluate

def always_half(inputs: dict, outputs: dict) -> float:
    return 0.5

experiment_name = "my-experiment:abc"  # 换成实际的实验名或 ID

evaluate(experiment_name, evaluators=[always_half])
```

这一步依赖 trace。目标函数追踪不到，就没得复用。

### 5.7 只重跑失败的样本

大数据集上总有一小撮样本因为限流、网络或其他瞬时错误失败。重跑整个实验浪费钱。做法是用 `error_handling='ignore'` 跳过记录出错的 run，再挑出没成功的样本重跑。只有 Python SDK 支持。

第一步，初跑：

```python
from langsmith import Client

client = Client()

results = await client.aevaluate(
    target,
    data="dataset",
    evaluators=[your_evaluators],
    error_handling='ignore',
)
```

第二步，找出没成功的样本：

```python
experiment = client.read_project(project_name=results.experiment_name)
successful_example_ids = {
    run.reference_example_id
    async for run in client.runs.query(
        project_ids=[str(experiment.id)],
        min_start_time=experiment.start_time,
        is_root=True,
        has_error=False,
        selects=["REFERENCE_EXAMPLE_ID"],
    )
}
unsuccessful_examples = [
    e for e in client.list_examples(dataset_name="dataset") if str(e.id) not in successful_example_ids
]
```

第三步，只重跑这些，写回同一个实验：

```python
results_retry = await client.aevaluate(
    target,
    unsuccessful_examples,
    evaluators=[your_evaluators],
    experiment=results.experiment_name,
    error_handling='ignore',
)
```

### 5.8 和基线比

| 评测类型 | 回答什么 | 怎么做 |
|---|---|---|
| 基准对比 | 几个版本里哪个最好 | 数据集带金标准参考输出，配设计好的对比指标 |
| 单元测试 | 单个组件对不对 | 规则断言，期望稳定通过 |
| 回归测试 | 新版本有没有把原来对的弄错 | 和基线比。对比视图里回归标红、改进标绿 |
| 回测 | 新版本在过去的数据上表现如何 | 生产日志转成数据集，新版本跑一遍 |

回归测试一般在改动会影响用户体验时跑，比如换模型、改架构。

两个例子：RAG 问答用数据集加 LLM 判官，检查实际答案和参考答案的语义等价；ReAct Agent 用数据集加启发式评测器，检查预期的工具调用是否都发生了。

### 5.9 放进 CI

单元测试期望每次都稳定通过，适合放进 CI；CI 里跑要开缓存，减少 LLM 调用和费用。据此排出四步：

1. 规则类的检查写成代码评测器，当作单元测试。
2. 用 pytest 或 Vitest / Jest 接 LangSmith。官方各有单独的页面，本文资料没有展开接法。
3. 设 `LANGSMITH_TEST_CACHE`。
4. LLM 判官的分数有波动，别单独拿它当 CI 门禁；要挡合并，用规则断言，判官分数用来看趋势。

## 6. 在线评测与标注队列

### 6.1 在线评测器的种类

| 评测器 | 评什么 | 粒度 |
|---|---|---|
| LLM 判官 | 质量模式、安全 | 单个 run |
| 代码 | 结构、统计属性 | 单个 run |
| 决策模型 | 带类型的判断 | 单个 run |
| 复合 | 多个分数的加权汇总 | 单个 run |
| 多轮评测器 | 整段对话 | 整个 thread |
| LangChain Tuned | 用户是否察觉 Agent 出错 | 整个 thread |

### 6.2 添加步骤

1. 选 Agent，进 **Tracing**，选环境。
2. 点 **Online Evaluators** 标签。
3. 点 **+ Evaluator**，打开 **Add Evaluator** 面板。
4. 选一种：**Create from scratch**；**Attach an existing evaluator**（复用工作区里已有的）；**Create from a template**。
5. 命名。

### 6.3 过滤：只评该评的

| 过滤依据 | 例子 |
|---|---|
| 用户留了反馈 | 标记了回答不满意的 run |
| 调了某个工具 | 只评调了某个工具调用的 run |
| 元数据 | trace 带 `plan_type`，只评企业客户的 |
| 另一个评测器的分数 | `correctness` 低于 `0.5` 的 run |

过滤用的是筛选器构建器，字段和运算符与 trace 筛选一致。配过滤时可以同时检查 run：面板开着的时候，你在 run 表格上加的过滤条件会自动同步到评测器上。

两条细节：

- 要接着前一个评测器的反馈跑，就按反馈键过滤，分数从 `run["feedback"]` 读；或者打开 extended stats，从 `run["feedback_stats"]` 读。比如 `eq(feedback_key, "answer_usefulness")` 表示 `answer_usefulness` 这条反馈存在时才跑。过滤看的是反馈键，不是产出它的评测器，任何来源的同名反馈都会触发。
- 同一个项目上还有 webhook 自动化规则、并且希望载荷里带上这个评测器的分数时，在 webhook 规则上加反馈过滤，别依赖规则的执行顺序。

### 6.4 采样率与回填

采样率控制被过滤出来的 run 里有多大比例触发评测。只评 10% 的 trace，采样率设成 `0.1`。

算例：每天 10 万条 trace，加上「用户留了差评」的过滤后剩 2000 条，采样率 `0.1`，每天约 200 次判官调用。

**Apply to past runs**：创建规则时可以打开，填一个 **Backfill from** 日期，对过去的 run 也跑。只能在创建时设。回填是后台任务，结果不会立刻出现；进度在该评测器那一行的 **Logs** 里看，日志形式和自动化规则的日志类似。

最后点 **Apply Evaluator**。

### 6.5 保留期会被自动延长

在线评测器在一条 trace 的任何 run 上跑过，这条 trace 就自动升级到 extended data retention。目的是让符合你评测条件的 trace 留得久一点，方便回查。

多轮评测器默认也会延长保留期，配置时可以选退出，让 trace 保持 Agent 环境的默认保留档。如果别的动作显式延长了保留期，或者环境本身用的就是延长保留，trace 仍然会升级。

### 6.6 多轮在线评测器

评的是人和 Agent 之间的整段对话，不是单次交互。能量三样：

| 维度 | 含义 |
|---|---|
| Semantic Intent | 用户想做什么 |
| Semantic Outcome | 实际发生了什么，任务成没成 |
| Trajectory | 对话怎么展开的，包括工具调用的轨迹 |

生命周期：

1. **trace 写入。** 对话的每一轮是一个独立的 run，用共享的 thread ID 关联到同一个 thread。
2. **空闲检测。** thread 的最后一条 trace 写入后，等配置的空闲时间过去，认为会话结束、可以评测。
3. **消息组装。** 收集 thread 里每条 trace 的 `messages`，拼成一份对话历史。每条 trace 只带最新消息，就跨轮拼接；带的是完整历史，就直接用。相邻的 trace 经常重发之前的历史，LangSmith 会去重，让每条消息只出现一次。结果是一份 OpenAI chat 格式的消息列表（`{"role": ..., "content": ...}`），对应提示词里的 `all_messages` 变量。
4. **LLM 判官评测。** 组装好的对话交给判官提示词，按你的标准给整个 thread 打分。
5. **反馈记录。** 结果用你配的反馈键写回 LangSmith，关联到 thread。

所以多轮评测器是**每个完成的 thread 跑一次**，不是每条 trace 跑一次。要按 trace 评，用 run 级的在线评测器。

前提：

- Agent 环境用了 threads。
- thread 里每条 trace 的顶层输入和输出都要有 `messages` 键，值是消息列表。支持 LangChain、OpenAI Chat Completions、Anthropic Messages 三种消息格式。

trace 不符合这个格式，thread 级评测器就不工作。先改追踪方式。

想用自己的 Python 或 JavaScript 代码、而不是 LLM 给 thread 打分，用高级代码评测器。

### 6.7 标注队列：把人的判断收进来

trace 可以随手在界面上标注。标注队列多了三样：把 run 或 thread 归到一起、规定评分细则（rubric）、追踪评审进度。评整个 thread 能看出单个 run 看不出的多轮质量。队列也能用 SDK 管理，适合放进 CI/CD，或者跨环境复制评测配置。

两种队列：

| 队列样式 | 一次看什么 | 审阅者做什么 |
|---|---|---|
| 单条标注队列 | 一个条目，run 或 thread | 按你配的 rubric 提交反馈 |
| 成对标注队列（PAQ） | 并排两个 run | 按细则判断哪个更好，或是否等价 |

单条队列里可以混放 run 条目和 thread 条目。两者支持的能力不同：

| 能力 | Run 条目 | Thread 条目 |
|---|---|---|
| Rubric 反馈 | 支持 | 支持 |
| 审阅者备注 | 支持 | 不支持 |
| 断言（Assertions） | 仅 Engine 提议的 run | 不支持 |
| Add to Dataset | 支持 | 支持 |
| 默认数据集 | 支持 | 不支持 |
| 自动化规则 | 支持 | 支持 |

建单条队列：左侧栏 **Annotation Queues**，点左上角 **+ Annotation Queue**。填名字和描述，可选 Agent，可选默认数据集。默认数据集让导出过的 run 进数据集更省事，只对 run 条目生效。

然后建 rubric。rubric 是有序的条目列表，每项用一个反馈标签，加上队列专属的说明、是否必填、以及基于前面答案的可选条件。**好的回答长什么样，就在 rubric 里定义**，每个审阅者按同一套标准打分。

1. 写给标注员的总体说明，每个条目的侧栏都会显示。
2. 点 **Add rubric item**，选一个反馈标签。菜单先列 **Used in other queues** 的标签，再列 **All tags**；可以搜，也可以点 **+ Create new** 新建。每个条目显示标签的类型，比如 **Categorical · 2 options**；用了多选标签的条目还会带 **Multi-select** 标记。
3. 给每一项加描述。

改已有队列的 rubric：打开队列，点右上角 **Rubric**，只有能编辑这个队列的人才看得到这个按钮。

版本门槛：rubric 条件、rubric 复制、多选反馈标签、共享的审阅者备注，LangSmith Cloud 和自托管 v0.18 及以上才有，更早的自托管版本没有。

### 6.8 用 SDK 管理反馈配置和 rubric

人工反馈分三层：

| 层 | 是什么 | 作用域 |
|---|---|---|
| 反馈配置（feedback config） | 反馈键的定义，规定这个指标怎么打分 | 整个工作区 |
| 标注队列的 rubric 条目 | 这个队列里审阅者必须填哪些反馈配置，外加说明、是否必填、条件 | 单个队列 |
| 反馈（feedback） | 审阅者在具体 run 上提交的分数和值 | 单个 run |

```python
from langsmith import Client

client = Client()

# 连续分
client.create_feedback_config(
    "accuracy",
    feedback_config={"type": "continuous", "min": 0, "max": 1},
    is_lower_score_better=False,
)

# 分类
client.create_feedback_config(
    "correctness",
    feedback_config={
        "type": "categorical",
        "categories": [
            {"value": 1, "label": "Pass"},
            {"value": 0, "label": "Fail"},
        ],
    },
)

# 自由文本
client.create_feedback_config("notes", feedback_config={"type": "freeform"})
```

| 类型 | 字段 | 用在哪 |
|---|---|---|
| `continuous` | `min`、`max`，另有 `is_lower_score_better` 表示是不是分越低越好 | 打分尺度、百分比指标 |
| `categorical` | `categories`，每项有 `value`（用于打分和统计）和 `label`（给标注员看） | 二选一、多分类 |
| `freeform` | 无 | 定性观察、解释 |

用同一个 key 调 `create_feedback_config`，配置完全相同就返回已有的配置；同一个 key 已经存在不同的配置，报 400。

```typescript
import { Client } from "langsmith";

const client = new Client();

// 连续分
await client.createFeedbackConfig({
  feedbackKey: "accuracy",
  feedbackConfig: { type: "continuous", min: 0, max: 1 },
  isLowerScoreBetter: false,
});
```

## 7. 监控看板与告警

本轮资料能确认的有三处：

- **自定义图表。** 复合分数可以建图表，看它随时间的变化。
- **评测器花费看板。** **Evaluators** 页顶部是工作区的周视图：
  - **Daily evaluator spend**：按天、按评测器拆分的堆叠柱状图。
  - **Evaluator spend this week**：所有评测器的美元总花费，带与上周的变化。
  - **Evaluator traces this week**：评测器跑的 trace 总数，带与上周的变化。
  - **Weekly evaluator spend limits**：按花费排序的列表。每行是一个评测器和它挂载的环境或数据集，带「已花 / 上限」的进度条。表头统计已触顶（**Limit hit**）和按节奏即将触顶（**On pace to hit limit**）的数量。
  - 用页头的 **Prev week** / **Next week** 切换周。
  - 同样的组件也出现在数据集在 **Datasets & Experiments** 里的 **Evaluators** 标签，和 Agent 环境的 **Online Evaluators** 标签里，范围限定在那一个数据集或环境。
- **webhook 自动化规则。** 可以在规则上加反馈过滤，比如 `eq(feedback_key, "answer_usefulness")`，保证 webhook 在分数产生之后才触发。

官方把在线评测的用途写成实时监控、异常检测、告警。告警规则的配置界面、阈值字段、通知渠道，本轮资料没有覆盖，以官方为准。

## 8. 提示词管理

Playground 用来跑不同的提示词、新模型、不同的模型配置。评测快速上手的流程全在界面上：

1. **存工作区 secret。** **Settings** > **Integrations** > **Provider secrets**，点 **+ Secret**，在 **Provider** 下选提供方。LangSmith 用该提供方期望的环境变量名给 secret 命名，比如 `OPENAI_API_KEY`。列表里没有你的提供方，Provider 留 **Custom**，自己填 **Key** 和 **Value**。提供方用 OAuth2 `client_credentials` 认证的，凭据配在模型配置上，不需要工作区 secret。
2. **建提示词。** 左侧栏点 **Playground**，把 system 提示词改成目标内容，Human 消息留 `{question}`。
3. **建数据集。** 点 **Set up Evaluation**，页面底部出现 **New Experiment** 表格。在下拉里点 **+ New**，加样本，点 **Save** 并命名。
4. **加评测器。** 点 **+ Evaluator**，从 **Prebuilt Evaluator** 里选 **Correctness**，保存。
5. **跑。** 点右上角 **Start**，产生一个实验。

提示词的版本管理、工程化做法在 `../prompt工程/07-提示词工程化与版本管理.md`，评测怎么反哺提示词迭代在 `../prompt工程/06-Prompt评测与迭代.md`，这里不重复。

## 9. 隐私、采样与成本

| 关注点 | 机制 | 操作 |
|---|---|---|
| 判官调用太多 | 采样率 | 只评 10% 就设 `0.1` |
| 评了不该评的 | 过滤 | 按反馈、工具调用、元数据、其他评测器的分数筛 |
| 评测器花超 | 每周花费上限 | 组织设默认值，单个评测器可覆盖 |
| 本地 run 也被评 | 评测器挂载的环境 | 只挂 **Production** |
| CI 反复调 API | 缓存 | 设 `LANGSMITH_TEST_CACHE` |
| 数据保留期变长 | 在线评测器触发自动升级 | 知道它会升；多轮的可以选退出 |
| 多模态样本传输慢 | 附件 | 别用 base64 |
| Tuned 评测器的数据 | 用 LangChain 托管的 API key 处理 | 开之前由组织管理员确认 |
| 实验结果不稳 | 重复次数 | `num_repetitions` 调大，成本按倍数涨 |

## 10. 与 OpenTelemetry 通用方案、Langfuse 的对照

| | LangSmith SDK 追踪 | OpenTelemetry 进 LangSmith | OpenTelemetry 通用方案 |
|---|---|---|---|
| 怎么接 | `@traceable`、`wrap_openai` 这类包装器；LangChain / LangGraph 设环境变量 | 现成的 OTel 埋点，`OTEL_EXPORTER_OTLP_ENDPOINT` 指向 LangSmith | 现成的 OTel 埋点，后端自选 |
| 数据集、评测器、实验 | 一体，`evaluate()` 直接跑 | 有。评测时把 trace 路由到实验会话 | 要另配评测工具 |
| 只重跑评测器 | 支持 | 走实验会话 | 取决于所配工具 |
| 在线评测、标注队列、花费上限 | 有 | trace 进了 LangSmith 就有 | 取决于所配工具 |
| 适合 | 以 LangChain / LangGraph 为主，想追踪和评测一体 | 已有 OTel 体系，不想引 LangSmith SDK 的埋点 | 要厂商中立、后端自选 |

Langfuse：本轮核实的官方资料里没有它的内容，上表不给它列具体能力，以免写错。选型时把它当候选，按同一张清单逐项对：追踪怎么接、数据集、评测器种类、实验对比、在线监控、花费控制，以 Langfuse 官方文档为准。

判断顺序：已经在用 LangChain / LangGraph，直接用 LangSmith 的 SDK 追踪，少一层映射。已经有一套 OpenTelemetry，优先走 OTel 进 LangSmith，追踪代码不动。后端必须自选，走 OpenTelemetry 通用方案，评测工具单配。

## 11. 上线三问

这三问是我对「观测与评测该做到什么程度」的拆法，每一问配操作。通用的上线 checklist 在 `../agent开发/05-评测与上线.md`。

### 问 1：出了问题，能不能定位到是哪一步？

操作：

1. 每个关键组件一个 run：LLM 调用、检索、工具调用、输出格式化，各用 `@traceable` 标出来。
2. 模型客户端用包装器包一层，模型调用成为子 run。
3. 检索步骤标 `@traceable(run_type="retriever")`。
4. 设 `LANGSMITH_TRACING=true` 和 `LANGSMITH_API_KEY`。
5. 多轮对话的每一轮用同一个 thread ID，trace 才能归到一个 thread。

达标线：任取一条失败 trace，能从根 run 钻到出错的那一步。

### 问 2：能不能自动判断一次输出是好是坏？

操作：

1. 先上代码评测器，能写成断言的先拦住。
2. 写不出断言的用 LLM 判官。离线用 SDK 或界面建，线上挂到 **Production** 环境。
3. 判官判不准的进标注队列，由人按 rubric 判。
4. 把人的标准沉淀成反馈配置（`create_feedback_config`），评测器和队列共用同一套 key。
5. 需要整体指标时建复合评测器，先确认成分评测器都挂在 run 上。

达标线：一个新版本的得分能自动算出来，不用人逐条看。

### 问 3：改了提示词、换了模型，怎么证明变好了？

操作：

1. 把线上失败的 trace 加进数据集。
2. 跑实验，在对比视图里和基线比：回归标红，改进标绿。
3. 主观任务加一轮成对比较，开 `randomize_order`。
4. 规则类的检查放进 CI，开 `LANGSMITH_TEST_CACHE`。
5. 上线后挂在线评测器，配过滤、采样率、每周花费上限。
6. 失败的样本用 `error_handling='ignore'` 加定向重跑补齐，别整批重跑。

达标线：一次改动的效果有基线对比，有线上分数，失败样本可追溯。

## 12. 决策指引

| 情况 | 用 | 别用 |
|---|---|---|
| 输出能写成断言 | 代码评测器 | LLM 判官 |
| 没有唯一正确答案 | LLM 判官 | 精确匹配 |
| 两个版本二选一 | 成对比较 | 各自打绝对分 |
| 多个指标要一个总分 | 复合评测器 | 只盯一个指标 |
| 要非黑即白的概率 | 决策模型的 Predicate | 让 LLM 写一段理由再解析 |
| 整段对话的质量 | 多轮评测器 | run 级评测器 |
| 不想配模型和提示词 | LangChain Tuned（beta） | 从零写判官 |
| 大数据集、少量瞬时失败 | `error_handling='ignore'` 加定向重跑 | 整批重跑 |
| 只改了评测标准 | 给已有实验加评测器 | 重跑应用 |
| Python 里跑大任务 | `aevaluate()` 加 `max_concurrency` | 同步 `evaluate()` |
| 应用已用 OTel 埋点 | trace 路由到实验会话 | 再加一层 SDK 埋点 |

离线评测在哪跑：

| 方式 | 适合 |
|---|---|
| 客户端，用 SDK | 要在自己的代码里控制目标函数和评测器 |
| 服务端，用 Playground | 在界面上比提示词和模型 |
| 服务端，把评测器绑到数据集 | 实验一产生就自动评 |

## 13. 踩坑

1. **SDK 跑了评测，LangSmith 里看不到 trace。** 原因：没开追踪，官方教程都先设 `LANGSMITH_TRACING=true` 和 `LANGSMITH_API_KEY`。解法：补上这两个环境变量；在界面里跑则先存好工作区 secret。
2. **想只重跑评测器，原实验里没有可复用的 trace。** 原因：目标函数没被追踪。解法：目标函数加 `@traceable`，模型客户端用包装器包一层。
3. **thread 级评测器不工作。** 原因：trace 顶层的输入或输出没有 `messages` 键。解法：改追踪方式，让每条 trace 顶层有消息列表；格式用 LangChain、OpenAI Chat Completions、Anthropic Messages 三种之一。
4. **多轮评测迟迟不触发。** 原因：它按 thread 跑，要等最后一条 trace 之后的空闲时间过去。解法：空闲时间配成符合业务会话节奏的值；要按条评就用 run 级评测器。
5. **大数据集评测被限流打散，少数样本没有结果。** 原因：瞬时错误。解法：`error_handling='ignore'` 初跑，再只把没成功的样本重跑并写回同一个实验。
6. **改了评测标准，重跑了一遍应用。** 解法：把实验名或 ID 传给 `evaluate()`，只跑评测器（仅 Python SDK）。
7. **CI 每次跑单测都在调 API。** 原因：同样的调用反复发。解法：设 `LANGSMITH_TEST_CACHE`，指向有写权限的目录。
8. **复合分数没算出来。** 原因：有一个成分评测器没挂在这个 run 上。解法：补齐成分评测器。
9. **本地调试的 run 也被打了分。** 原因：评测器挂的环境太宽。解法：只挂 **Production**。
10. **设了花费上限，评测器报模型不可用。** 原因：上限只支持 OpenAI、Anthropic、Gemini，且要求模型在 LangSmith 里配了定价。解法：先确认定价已配置；不支持的模型不要用在设了上限的评测器里。
11. **webhook 触发时分数还没出来。** 原因：依赖了规则的执行顺序。解法：在 webhook 规则上加反馈过滤，比如 `eq(feedback_key, "answer_usefulness")`。
12. **成对比较总偏向其中一边。** 原因：位置偏差，判官偏向某个位置的回答。解法：主要靠提示词工程，另加 `randomize_order=True`。
13. **成对比较的分数和普通反馈混在一起。** 原因：反馈键重名。解法：成对的反馈键加 `pairwise_` 或 `ranked_` 前缀。
14. **`create_feedback_config` 报 400。** 原因：同一个 key 已经有另一个不同的配置。解法：配置完全相同会返回已有的；要改类型就换 key。
15. **自托管上找不到 rubric 条件、rubric 复制、多选反馈标签。** 原因：这些功能要自托管 v0.18 或更高。解法：升级，或者改用 LangSmith Cloud。
16. **Perceived Error (Tuned) 建不了。** 原因：组织管理员没启用；环境没有 thread；最近的 thread 没有兼容的消息结构；thread 不足两条 trace。解法：逐条对照前提，先让环境用上 threads。
17. **想用 SDK 建决策模型评测器。** 原因：SDK 不支持。解法：在界面里建。
18. **OpenTelemetry 的 trace 没归到实验里。** 原因：没建实验会话，或者没把 span 属性关联到实验和数据集样本。解法：按四步走；span 属性名以官方页为准。
19. **被评测的 trace 保留期变长了。** 原因：在线评测器触发后自动升级到 extended data retention。解法：知道它会升；多轮评测器可以在配置时选退出。
20. **多模态样本又慢，界面上又看不了预览。** 原因：用了 base64。解法：改用附件。
21. **带音频附件的评测器跑不起来。** 原因：模型不同时支持该模态和结构化输出；音频目前只有 Gemini。解法：换支持的模型；图片和 PDF 用任何支持结构化输出的视觉模型。
22. **回填开启了却看不到结果。** 原因：回填是后台任务。解法：到 **Online Evaluators** 标签里该评测器那一行点 **Logs** 看进度。

## 参考来源

- LangSmith 官方文档 Evaluation：<https://docs.langchain.com/langsmith/evaluation>（2026-11-24）
- LangSmith 官方文档 Evaluation concepts：<https://docs.langchain.com/langsmith/evaluation-concepts>（2026-11-24）
- LangSmith 官方文档 Evaluation quickstart：<https://docs.langchain.com/langsmith/evaluation-quickstart>（2026-11-24）
- LangSmith 官方文档 Evaluation types：<https://docs.langchain.com/langsmith/evaluation-types>（2026-11-24）
- LangSmith 官方文档 How to evaluate agents：<https://docs.langchain.com/langsmith/evaluate-llm-application>（2026-11-24）
- LangSmith 官方文档 How to evaluate a graph：<https://docs.langchain.com/langsmith/evaluate-graph>（2026-11-24）
- LangSmith 官方文档 How to evaluate an application's intermediate steps：<https://docs.langchain.com/langsmith/evaluate-on-intermediate-steps>（2026-11-24）
- LangSmith 官方文档 Application-specific evaluation approaches：<https://docs.langchain.com/langsmith/evaluation-approaches>（2026-11-24）
- LangSmith 官方文档 How to evaluate with OpenTelemetry：<https://docs.langchain.com/langsmith/evaluate-with-opentelemetry>（2026-11-24）
- LangSmith 官方文档 Experiment configuration：<https://docs.langchain.com/langsmith/experiment-configuration>（2026-11-24）
- LangSmith 官方文档 How to run an evaluation asynchronously：<https://docs.langchain.com/langsmith/evaluation-async>（2026-11-24）
- LangSmith 官方文档 How to add evaluators to an existing experiment：<https://docs.langchain.com/langsmith/evaluate-existing-experiment>（2026-11-24）
- LangSmith 官方文档 How to retry failed runs in experiments：<https://docs.langchain.com/langsmith/evaluate-with-retry>（2026-11-24）
- LangSmith 官方文档 How to define an LLM-as-a-judge evaluator（SDK）：<https://docs.langchain.com/langsmith/llm-as-judge-sdk>（2026-11-24）
- LangSmith 官方文档 How to define an LLM-as-a-judge evaluator（UI）：<https://docs.langchain.com/langsmith/llm-as-judge>（2026-11-24）
- LangSmith 官方文档 How to run a pairwise evaluation：<https://docs.langchain.com/langsmith/evaluate-pairwise>（2026-11-24）
- LangSmith 官方文档 Set up LLM-as-a-judge online evaluators：<https://docs.langchain.com/langsmith/online-evaluations-llm-as-judge>（2026-11-24）
- LangSmith 官方文档 Set up online code evaluators：<https://docs.langchain.com/langsmith/online-evaluations-code>（2026-11-24）
- LangSmith 官方文档 Set up composite online evaluators：<https://docs.langchain.com/langsmith/online-evaluations-composite>（2026-11-24）
- LangSmith 官方文档 Set up decision model online evaluators：<https://docs.langchain.com/langsmith/online-evaluations-decision-models>（2026-11-24）
- LangSmith 官方文档 Set up multi-turn online evaluators：<https://docs.langchain.com/langsmith/online-evaluations-multi-turn>（2026-11-24）
- LangSmith 官方文档 Set up LangChain Tuned Evaluators：<https://docs.langchain.com/langsmith/tuned-evaluators>（2026-11-24）
- LangSmith 官方文档 Manage evaluators：<https://docs.langchain.com/langsmith/evaluators>（2026-11-24）
- LangSmith 官方文档 Track and limit evaluator spend：<https://docs.langchain.com/langsmith/evaluator-spend>（2026-11-24）
- LangSmith 官方文档 Use annotation queues：<https://docs.langchain.com/langsmith/annotation-queues>（2026-11-24）
- LangSmith 官方文档 Manage feedback & annotation queues programmatically：<https://docs.langchain.com/langsmith/annotation-queues-sdk>（2026-11-24）
- LangSmith 官方文档 Run an evaluation with multimodal content：<https://docs.langchain.com/langsmith/evaluate-with-attachments>（2026-11-24）
- LangSmith 官方文档 Evaluate a chatbot：<https://docs.langchain.com/langsmith/evaluate-chatbot-tutorial>（2026-11-24）

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。