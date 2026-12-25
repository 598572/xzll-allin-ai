# 17 Agent Server 部署：把 LangGraph 图变成可运维的服务

> 对照 LangChain 官方文档 [Agent Server](https://docs.langchain.com/langsmith/agent-server)、[LangGraph CLI](https://docs.langchain.com/langsmith/cli)、[Local development & testing](https://docs.langchain.com/langsmith/local-dev-testing)、[Deploy on Cloud](https://docs.langchain.com/langsmith/deploy-to-cloud) 核实，核实日期 **2026-11-24**；版本以官方为准。

前几章把图写出来了：持久化与人机协同在 [09](./09-持久化与人机协同.md)，流式在 [14](./14-流式与前端集成.md)，Durable Execution 在 [15](./15-Durable-Execution.md)。那些代码都跑在你自己的进程里。这一章解决另一半问题：怎么把图变成一个别人能调的服务——重启不丢状态、能水平扩容、能鉴权、能定时触发、能被 MCP 客户端当工具用。

官方给这个运行时起的名字是 **LangSmith Agent Server**。动手之前先把三件最容易过时的事说清楚：

1. **名字**。官方页面原话："LangSmith Deployment is now **LangSmith Agent Server**"。很多早期资料把它叫 LangGraph Platform；这个旧名在本轮核到的官方页面正文里已经不出现，沿革以官方为准。旧前缀倒是到处都在：配置文件叫 `langgraph.json`，CLI 包叫 `langgraph-cli`，基础镜像叫 `langchain/langgraph-api`。看到 `langgraph` 字样，别以为是另一个产品。
2. **命令前缀是 `langgraph`**，不是 `langchain`。Python 装完命令名就是 `langgraph`；JS 用 `npx @langchain/langgraph-cli`，全局装了以后叫 `langgraphjs`。
3. **`langgraph up` 不是部署**。它在你本机用 Docker 起一套近似生产的栈。真正推到云上的是 `langgraph deploy`。

## 1. Agent Server 是什么

官方定义：Agent Server 是一套"创建和管理 agent 应用的 API"，建立在 assistant 概念之上，自带持久化和任务队列，"supports a wide range of agentic application use cases, from background processing to real-time interactions"。

部署上去之后，一切围绕三个原语转：

| 原语 | 一句话 | 管什么 |
| --- | --- | --- |
| **Assistant** | 配置 | 模型、提示词、工具——决定图怎么跑 |
| **Thread** | 状态 | 一次会话的容器，跨多次 run 保留历史 |
| **Run** | 工作负载 | 一次执行，等于一个 assistant 配一个 thread，也可以不带 thread |

图是部署的代码，是 assistant 的"蓝图"（官方用词 "blueprint"）。同一个图可以挂多个 assistant，改配置不用改图、不用重新部署。

### 1.1 一次部署到底部署了什么

官方说得很直接："you are deploying one or more graphs, a database for persistence, and a task queue"。拆开看是三块。

**第一块，三类持久化数据**，默认全在 PostgreSQL：

| 数据 | 内容 | 能换吗 |
| --- | --- | --- |
| 核心资源数据 | assistants、threads、runs、cron jobs | 不能，"Always stored in PostgreSQL" |
| Checkpoint（短期记忆） | 图每一步的状态快照；worker 中断后从这里续跑 | 可以换 MongoDB 或自定义实现 |
| Store（长期记忆） | 跨 thread 的记忆 | 可以换成自定义实现 |

Checkpoint 的写入频率由 durability mode 控制：`async`（默认）每步之后写，`exit` 只存最终状态。

**第二块，两类容器**，用同一个镜像构建：

- **API server**：接请求——建 run、读 thread 状态、推流。它自己不执行 agent 代码。
- **Queue worker**：执行引擎。监听任务队列，跑你的图代码，写 checkpoint。

容器无状态但常驻。官方的硬性要求：任何时刻至少要有 1 个 queue worker 在监听队列，否则 run 会成为孤儿。

**第三块，一次 run 的生命周期**，五步：

1. 客户端请求 API server，API server 在持久任务队列里建一条 pending 的 run。
2. 一个 queue worker 领走它、拿到租约（lease）、加载图、开始执行。队列保证**同一个 thread 同一时刻最多只有 1 个 run 在跑**，后面讲的 double texting 就源于此。
3. 图执行过程中，worker 按 durability mode 写 checkpoint，并通过 pubsub 广播流式事件。
4. 客户端如果开着 `/stream` 连接，API server 订阅 pubsub 频道，用 SSE 把事件转给客户端。
5. 执行结束，worker 更新 run 状态，释放名额。

Redis 在这里只做信令：唤醒 worker、传取消、给流式事件做 pubsub。官方明确："It stores only ephemeral data—no user or run data persists in Redis"。run 数据永远读写 PostgreSQL。

每个 worker 并发执行的上限是 `N_JOBS_PER_WORKER`（默认 10）。它限制的是**同时在跑的 run 数**，不是 API server 能同时接多少请求。这两件事分开扩，后面第 12 节还会用到。

### 1.2 三种运行时模式

| 模式 | 怎么跑 | 什么时候用 |
| --- | --- | --- |
| Single host | API server 直接管任务队列，没有独立的 queue worker | 自托管的默认值；开发和低流量 |
| Split API and queue | 独立的 queue worker 在别的主机上跑 run | 自托管下配 `queue.enabled: true` 开启；两层各自扩——API 看请求数，worker 看待跑 run 数 |
| Distributed runtime | API 与队列分进程，编排和执行再拆开 | 高并发、大规模 |

### 1.3 哪些能力只有部署了才有

有些能力是部署层才有的。官方点名了两样，原话："Assistants are a LangSmith Deployment concept. They are not available in the open source LangGraph library"；"Double texting is a feature of LangSmith Deployment. It is not available in the LangGraph open source framework"。cron jobs、webhook、`/mcp` 端点同样由 Agent Server 提供，官方表述是 "LangSmith Deployment supports cron jobs"、"The MCP endpoint is available at `/mcp` on Agent Server"。所以这些别指望在本地脚本里试，至少先 `langgraph dev`。

### 1.4 图不一定非要用 LangGraph 写

官方的要求是"应用得是一个 LangGraph 图"，但节点里可以是任意代码。于是部署任何框架的路径是：用 `StateGraph` 搭最小结构，把已有逻辑塞进节点，compile。官方的最小包装：

```python
from langgraph.graph import StateGraph, START, END
from typing import TypedDict

# 你已有的业务逻辑，用什么框架都行
from app_logic import process_data
from app_logic import fetch_data

class State(TypedDict):
    input: str
    result: str

def my_app_node(state: State) -> State:
    """Node containing arbitrary framework code."""
    raw_data = fetch_data(state["input"])
    processed = process_data(raw_data)
    return {"result": processed}

graph = StateGraph(State)
graph.add_node("process", my_app_node)
graph.add_edge(START, "process")
graph.add_edge("process", END)

app = graph.compile()
```

更进一步，官方部署总览页写明 "Agent Server is framework-agnostic"，可以直接部署的还有 Google ADK（经 `deployments-wrap-sdk`），以及 Claude Agent SDK、Strands、CrewAI、AutoGen 等（经 Functional API 或 `deployments-wrap-sdk`）。

两条写图时的规矩，官方加粗强调过：

- **导出已编译的图**，除非你确实需要每次 run 换图。编译好的图在容器启动时加载一次；工厂函数每次调用都要跑一遍。需要按 assistant 配置换模型、换工具时才用工厂函数，并保持它轻量。
- **不要在图代码里配 checkpointer 和 memory store**。服务端会在运行时自动注入，它要靠这两样做别的操作。Cloud 页面原话："Any checkpointer configured for a graph is replaced by the one that is automatically configured"。

## 2. 部署形态全表与选型

先分清两个独立的选择：**agent 跑在哪**（Agent Server 托管）和 **LangSmith 自己跑在哪**（观测、评测、提示词管理）。官方把后者称为 "a separate choice"。本节说的是前者。

### 2.1 六种形态

| 形态 | 控制面 | 数据面（Agent Server 与数据库） | 套餐要求 | 适合 |
| --- | --- | --- | --- | --- |
| Cloud · Serverless | LangChain | LangChain 的云 | Plus 或以上 | 后台任务、能容忍延迟的 agent、开发测试预览 |
| Cloud · Dedicated | LangChain | LangChain 的云，独享库、自动备份、高可用 | Plus 或 Enterprise | 关键路径上的生产负载 |
| BYOC | LangChain 的云 | 你自己的云环境，LangChain 负责运维、扩容、升级 | Enterprise | 数据必须留在自己云里，但不想自己运维基础设施 |
| Hybrid | LangChain 的云 | 你的 VPC | Enterprise | 要托管的部署流程，但负载和客户数据留在 VPC |
| 自托管 + 控制面 | 你 | 你（Kubernetes 集群） | Enterprise 加 license key | 数据驻留、合规、自定义网络、气隙环境 |
| 独立服务器 | 没有 | 只有 Agent Server 容器，加你自己的 PostgreSQL、Redis | 生产使用需 license key | 嵌进现有基础设施、气隙运行、只要运行时 |

几点补充，都是官方页面上的硬信息：

- **Cloud 的两种类型一旦创建不能改**。原话："Once a deployment is created, the deployment type cannot be changed. You can still change its size." 选类型前想清楚。
- Serverless 会缩到零，"the first request after scale-down takes longer to respond while the deployment starts"。缩到零目前是 beta，且 "initially available only for deployments on the new usage-based pricing"。空闲期也计费："Compute is billed while resources are provisioned, including during idle time"。
- Serverless 跑在 "shared, multi-tenant infrastructure" 上。
- 旧套餐口径还在过渡："Organizations still on previous pricing continue to create Development and Production deployments until October 1, 2026"。
- Cloud 按资源计费："billed on the compute and database resources that each Agent Server requests"。

### 2.2 Cloud 的规格

| 资源 | Serverless S | Serverless M | Serverless L | Dedicated S | Dedicated M | Dedicated L |
| --- | --- | --- | --- | --- | --- | --- |
| Runtime compute (vCPU) | 1 | 2 | 4 | 3 | 5 | 10 |
| Runtime memory (GiB) | 2 | 5 | 9 | 6 | 12 | 24 |
| Database compute (vCPU) | — | — | — | 1 | 2 | 4 |
| Database memory (GiB) | — | — | — | 4 | 8 | 16 |
| Storage | Shared | Shared | Shared | Auto-scaling | Auto-scaling | Auto-scaling |

扩缩规则记住一条：自动扩缩只改副本数，**每个副本的 CPU 和内存由规格定死**。持续吃紧就升规格，升规格 "rolls out as a new revision with no downtime"。

Cloud 的其它硬限制：数据区域只有 US 和 EU，创建后不能迁移；单请求载荷上限 25 MB，超了返回 `413 Payload Too Large`；没有直连数据库的通道，"All access to the database occurs through the Agent Server"。

### 2.3 自托管的三种拓扑

官方列了三种，区别是"设置复杂度换控制面功能"：

- **完整平台**：控制面 UI 和 API、数据面 listener、观测、评测、部署管理，全在你网络里。
- **Hybrid**：LangChain 托管控制面，数据面在你那里。
- **独立服务器**：最轻，只有 Agent Server 容器，"No control plane, no managed UI"。

自托管意味着下面这些全归你：

| 事项 | 谁管 | 在哪跑 |
| --- | --- | --- |
| LangSmith platform (UI, APIs, datastores) | 你 | 你的基础设施 |
| Agent Server runtime | 你 | 你的基础设施 |
| PostgreSQL 和 Redis | 你 | 你的基础设施 |
| CI/CD for your apps | 你 | 你的 CI 环境 |
| Upgrades, scaling, and backups | 你 | 你的基础设施 |

### 2.4 怎么选

| 你的情况 | 选 | 别选 |
| --- | --- | --- |
| 刚起步、想最快上线 | Cloud Serverless | 一上来就 Dedicated，空闲也计费 |
| 面向客户、延迟敏感 | Cloud Dedicated | Serverless，冷启动有延迟 |
| 客户数据不能出 VPC，但想要托管的部署流程 | Hybrid | 纯 Cloud |
| 气隙、完全离线 | 独立服务器 | 任何带 LangChain 控制面的形态 |
| 只要运行时，已有 Kubernetes 和数据库 | 独立服务器 | 为此买整套平台 |

Hybrid 有一个容易漏的前提：数据面要出公网轮询控制面，trace 也走这条路。官方原话："AWS/Azure PrivateLink or GCP Private Service Connect is currently not supported. This traffic will go over the internet." 网络团队不接受，就别选 Hybrid。

## 3. `langgraph.json` 配置参考

CLI 默认读当前目录的 `langgraph.json`。官方定义：它 "specifies the dependencies, graphs, environment variables, and other settings required to deploy an application"。完整 schema 在官方仓库的 `libs/cli/schemas/schema.json`。

### 3.1 字段总表（Python）

| 键 | 必填 | 默认值 | 取值 | 何时用 |
| --- | --- | --- | --- | --- |
| `dependencies` | 是 | — | `"."`；目录路径如 `"./local_package"`；Python 包名 | 总是要。告诉 CLI 去哪找代码 |
| `graphs` | 是 | — | graph ID 映射到 `路径:变量`、`路径:工厂函数`，或带 `path`、`description` 的对象 | 总是要。声明要部署哪些图 |
| `env` | 否 | — | `.env` 文件路径，或"变量名到值"的映射 | 本地开发放密钥 |
| `auth` | 否 | — | `{"path": "./auth.py:auth"}` | 自定义认证与多租户 |
| `dockerfile_lines` | 否 | — | 字符串数组，接在父镜像之后 | 要装系统库 |
| `store` | 否 | — | `index`（`embed`、`dims`、`fields`）；`ttl`（`refresh_on_read`、`default_ttl`、`sweep_interval_minutes`） | 长期记忆要语义检索或过期 |
| `checkpointer` | 否 | `backend` 为 `"default"` | `backend`、`path`、`ttl`、`serde` | checkpoint 换 MongoDB 或自定义后端 |
| `http` | 否 | — | `app`、`cors`、`configurable_headers`、`logging_headers`、`middleware_order`、`enable_custom_route_auth`、一组 `disable_*`、`mount_prefix` | CORS、裁剪端点、日志脱敏、自定义路由 |
| `webhooks` | 否 | — | `env_prefix`、`headers`、`url` | 出站 webhook 加头、限目的地 |
| `base_image` | 否 | `langchain/langgraph-api` 或 `langchain/langgraphjs-api` | 镜像名，可带版本 tag | 钉住服务端版本 |
| `image_distro` | 否 | `"debian"` | `"debian"`、`"wolfi"`、`"bookworm"`、`"bullseye"` | 换基础镜像发行版（`langgraph-cli>=0.2.11`） |
| `python_version` | 否 | `3.11` | `3.11`、`3.12`、`3.13` | 指定 Python 版本 |
| `node_version` | 否 | — | `20` | 用 LangGraph.js |
| `pip_config_file` | 否 | — | 路径 | 走私有源 |
| `pip_installer` | 否 | 自 v0.3 起默认走 `uv pip` | `"auto"`、`"pip"`、`"uv"` | uv 处理不了依赖时回退 `"pip"` |
| `keep_pkg_tools` | 否 | `pip`、`setuptools`、`wheel` 三个全卸载 | `true`、`false`、`list[str]` | 镜像里要保留打包工具 |
| `ui` | 否 | — | 名称映射到 JS/TS 文件 | agent 产出 UI 组件 |
| `api_version` | 否 | 最新 | 如 `"0.3"` | 锁服务端语义版本 |

`$schema` 没有列在这张表里，但官方多个示例的第一行都是 `"$schema": "https://langgra.ph/schema.json"`，建议加上，编辑器能校验。JS 应用的键是 `graphs`、`env`、`store`、`node_version`、`dockerfile_lines`、`checkpointer`，语义与上表一致。

### 3.2 最小可跑的配置

Python：

```json
{
  "dependencies": ["."],
  "graphs": {
    "my_agent": "./my_agent/agent.py:graph"
  },
  "env": "./.env"
}
```

JS 只是把入口换成 `.js`：

```json
{
  "dependencies": ["."],
  "graphs": {
    "my_agent": "./my_agent/agent.js:graph"
  },
  "env": "./.env"
}
```

`env` 也可以内联成映射，比如 `"env": {"OPENAI_API_KEY": "secret-key"}`。这种写法只适合本地，密钥别进仓库。

### 3.3 `dependencies`：写什么、别写什么

三种合法写法：

1. `"."`，找本地 Python 包。
2. 目录路径，该目录下得有 `pyproject.toml`、`setup.py` 或 `requirements.txt`。在根目录就写 `"./"`，在子目录就写 `"./local_package"`。官方特别提醒："Do not specify the string `"requirements.txt"` itself."
3. 包名，带版本，如 `"my-package==1.0.0"`（JS 是 `"my-package@1.0.0"`）。第三方包也可以直接列在这里，官方示例里有 `"dependencies": ["langchain_openai", "./your_package"]`。

两个文件各管一件事。`langgraph.json` 说代码在哪，包配置文件说要装什么。CLI 解析依赖分四步：

| 步骤 | 做什么 |
| --- | --- |
| 1 | 读 `langgraph.json` 的 `dependencies`，定位代码目录 |
| 2 | 在该目录找包配置文件：`pyproject.toml`、`requirements.txt` 或 `package.json` |
| 3 | 从包配置文件里读出依赖列表 |
| 4 | 用对应语言的包管理器安装：Python 是 `uv` 或 `pip`，JS 是 `npm` |

`langgraph dev` 直接在你本机环境里跑你的代码，`langgraph up` 则是构建 Docker 容器后在容器里跑。两边读的是同一份依赖声明，所以依赖写全了，本地测的才等于部署的。

### 3.4 `graphs`

`graphs` 是"graph ID 到路径"的映射，值有三种形态：

| 形态 | 写法 | 说明 |
| --- | --- | --- |
| 已编译的图（推荐） | `./your_package/your_file.py:variable` | `variable` 是 `CompiledStateGraph` 实例 |
| 工厂函数 | `./your_package/your_file.py:make_graph` | 接收一个 config 字典（`RunnableConfig`），返回 `StateGraph` 或 `CompiledStateGraph` |
| 带描述的对象 | `{"path": "./my_agent/agent.py:graph", "description": "..."}` | `description` 会成为 MCP 工具的描述，见第 8 节 |

部署时 Agent Server 会给每个图自动建一个**默认 assistant**，用的是图的默认配置。一个部署里有几个图，就有几个默认 assistant。

### 3.5 `env`

本地开发把变量放在 `env` 里就行。官方对生产的建议是 "you will typically want to configure the environment variables in the deployment environment"——Cloud 上可以在部署设置里配，也可以配成 secret。

### 3.6 `dockerfile_lines` 与镜像相关键

需要系统库时，用 `dockerfile_lines` 往生成的 Dockerfile 里追加指令。官方的例子是为了用 Pillow 补系统包：

```json
{
  "dependencies": ["."],
  "graphs": {
    "openai_agent": "./openai_agent.py:agent"
  },
  "env": "./.env",
  "dockerfile_lines": [
    "RUN apt-get update && apt-get install -y libjpeg-dev zlib1g-dev libpng-dev",
    "RUN pip install Pillow"
  ]
}
```

这些行接在 "the import from parent image" 之后。想换父镜像就用 `base_image`，比如钉到 `"langchain/langgraph-server:0.2"`。

### 3.7 `http`

`http` 是最容易漏的一节，它管 CORS、认证与中间件的先后、端点裁剪：

| 字段 | 作用 |
| --- | --- |
| `app` | 自定义 Starlette/FastAPI 应用的路径，如 `"./src/agent/webapp.py:app"` |
| `cors` | 字段有 `allow_origins`、`allow_methods`、`allow_headers`、`allow_credentials`、`allow_origin_regex`、`expose_headers`、`max_age` |
| `configurable_headers` | 用 `includes` / `excludes` 把指定请求头暴露成 configurable 值 |
| `logging_headers` | 结构同上，用来决定哪些头进日志（见第 10 节） |
| `middleware_order` | `middleware_first`（默认）先跑你的中间件；`auth_first` 先跑认证 |
| `enable_custom_route_auth` | 给 `app` 里加的路由也套上认证 |
| `mount_prefix` | 路由挂载前缀，如 `"/my-deployment/api"` |

端点开关：

| 开关 | 关掉什么 |
| --- | --- |
| `disable_meta` | `/`、`/info`、`/metrics`、`/docs`、`/openapi.json`；`/ok` 保留 |
| `disable_assistants` | `/assistants/*` |
| `disable_runs` | `/runs/*` |
| `disable_threads` | `/threads/*` |
| `disable_store` | `/store/*` |
| `disable_ui` | `/ui/*` |
| `disable_mcp` | `/mcp` |
| `disable_a2a` | `/a2a/*` |
| `disable_webhooks` | run 结束后的 webhook 投递，官方注明 "not a route toggle" |

一个 CORS 加裁剪的例子（字段名来自官方，具体取值类型以 schema 为准）：

```json
{
  "http": {
    "cors": {
      "allow_origins": ["https://app.example.com"],
      "allow_methods": ["GET", "POST"],
      "allow_headers": ["x-api-key", "content-type"],
      "allow_credentials": true
    },
    "disable_mcp": true,
    "disable_webhooks": true
  }
}
```

### 3.8 `store`

`store` 给内置的 BaseStore 加两样能力：

| 子键 | 字段 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `index` | `embed`、`dims`、可选 `fields` | — | 语义检索索引 |
| `ttl` | `refresh_on_read` | `true` | 布尔值，语义以官方为准 |
| | `default_ttl` | 不过期 | float，单位是**分钟**；只作用于新建条目，已有条目不变 |
| | `sweep_interval_minutes` | 不清扫 | 多久检查一次过期条目 |

### 3.9 `checkpointer`

| 取值 | 默认 | 说明 |
| --- | --- | --- |
| `backend` | `"default"` | `"default"`（PostgreSQL）、`"mongo"`、`"custom"` |
| `path` | — | 自定义 checkpointer 工厂的路径，`backend` 为 `"custom"` 时用 |
| `ttl` | — | 含 `strategy`、`sweep_interval_minutes`、`default_ttl`、`sweep_limit`（Agent server v0.8+） |
| `serde` | — | 含 `allowed_json_modules` 和 `pickle_fallback`（Agent server v0.5+） |

三个后端的定位：

| Backend | 存储 | 怎么配 | 适用 |
| --- | --- | --- | --- |
| `default` | PostgreSQL | 不用配 | 标准部署 |
| `mongo` | MongoDB | `langgraph.json` 或环境变量 `LS_DEFAULT_CHECKPOINTER_BACKEND` | 已有 MongoDB 基础设施的团队 |
| `custom` | 你自己提供 | `langgraph.json` | 自定义存储后端 |

切到 MongoDB 的写法：

```json
{
  "dependencies": ["."],
  "graphs": {
    "agent": "./agent.py:graph"
  },
  "checkpointer": {
    "backend": "mongo",
    "ttl": {
      "strategy": "delete",
      "default_ttl": 43200,
      "sweep_interval_minutes": 10
    }
  }
}
```

MongoDB 这条路有四个前提，缺一个都跑不起来：

- 版本：Agent Server v0.7.64 或更高。
- 必须是**副本集**（replica set），单机 `mongod` 不支持。
- 连接串的路径里要带库名，如 `/langgraph`，用环境变量 `LS_MONGODB_URI` 给出。
- PostgreSQL 仍然必须有。官方原话："PostgreSQL is still required for all other server data."

两种配置方式的优先级：环境变量 `LS_DEFAULT_CHECKPOINTER_BACKEND` 只是给"没在 `langgraph.json` 里指定 backend"的服务设默认值；`langgraph.json` 里写了 `backend`，以它为准。

### 3.10 `webhooks`

出站 webhook 的配置，见第 7 节。

## 4. 本地开发与 Studio 调试

### 4.1 `langgraph dev` 还是 `langgraph up`

| Feature | `langgraph dev` | `langgraph up` |
| --- | --- | --- |
| Docker required | No | Yes |
| Installation | `pip install langgraph-cli[inmem]` | `pip install langgraph-cli` |
| Primary use case | Rapid development & testing | Production-like validation |
| State persistence | In-memory & pickled to local directory | PostgreSQL |
| Hot reloading | Yes (default) | Optional (`--watch` flag) |
| Default port | `2024` | `8123` |
| Resource usage | Lightweight | Heavier |
| IDE Debugging | Built-in DAP support | Regular container debugging |
| Custom auth | Yes | Yes (with license key) |

判断很简单：日常写代码用 `dev`，上线前用 `up` 验一遍。官方给的推荐流程也是这个顺序：

1. **Daily development**：`langgraph dev` 快速迭代。
2. **Periodic validation**：大改动用 `langgraph up` 测。
3. **Pre-deployment check**：`langgraph up --recreate` 做一次全新构建。
4. **Deploy**：经 LangSmith UI、Control Plane API 或 `langgraph deploy` 上线。

### 4.2 从零跑起来

前置只有两样：一个 LangSmith API key（注册免费），以及 Python 的 `uv` 或 TypeScript 的 `npx`。CLI 目前只支持 Python 3.11 及以上。

```shell
# 建项目
uvx --from langgraph-cli@latest langgraph new path/to/your/app --template new-langgraph-project-python

# 装依赖
cd path/to/your/app
uv sync --dev -U

# 启动
uv run langgraph dev
```

JS 对应的是 `npx @langchain/langgraph-cli new path/to/your/app --template new-langgraph-project-js`、`yarn install`、`npx @langchain/langgraph-cli dev`。不带 `--template` 执行 `langgraph new` 会出交互菜单让你选模板。

如果不是在项目虚拟环境里跑，而是直接装 CLI，`dev` 命令要求装上 inmem 这个 extra：

```shell
pip install -U "langgraph-cli[inmem]"
langgraph --help
```

启动成功的输出：

```text
> Ready!
>
> - API: http://localhost:2024
>
> - Docs: http://localhost:2024/docs
>
> - Studio Web UI: https://smith.langchain.com/studio/?baseUrl=http://127.0.0.1:2024
```

能确认的系统路由就这几条：`/`、`/info`、`/ok`、`/docs`、`/openapi.json`、`/metrics`。接口文档在 `/docs`，健康检查是 `GET /ok`。你在别处可能见过 `/discovery` 这样的"发现"端点，本轮核到的官方页面里没有它的说明，以官方为准。

不建 thread、直接发一条消息试试（官方示例）：

```python
from langgraph_sdk import get_client
import asyncio

client = get_client(url="http://localhost:2024")

async def main():
    async for chunk in client.runs.stream(
        None,  # Threadless run
        "agent",  # Name of assistant. Defined in langgraph.json.
        input={
            "messages": [{
                "role": "human",
                "content": "What is LangGraph?",
            }],
        },
    ):
        print(f"Receiving new event of type: {chunk.event}...")
        print(chunk.data)
        print("\n\n")

asyncio.run(main())
```

先 `pip install langgraph-sdk`。等价的 curl：

```shell
curl -s --request POST \
  --url "http://localhost:2024/runs/stream" \
  --header 'Content-Type: application/json' \
  --data '{"assistant_id": "agent", "input": {"messages": [{"role": "human", "content": "What is LangGraph?"}]}, "stream_mode": "messages-tuple"}'
```

### 4.3 `langgraph dev` 的参数

| Option | Default | Description |
| --- | --- | --- |
| `-c, --config FILE` | `langgraph.json` | 配置文件路径 |
| `--host TEXT` | `127.0.0.1` | 绑定的主机 |
| `--port INTEGER` | `2024` | 绑定的端口 |
| `--no-reload` | | 关掉自动重载 |
| `--n-jobs-per-worker INTEGER` | `1` | 每个 worker 的最大并发 job 数 |
| `--debug-port INTEGER` | | 调试器监听的端口 |
| `--wait-for-client` | `False` | 等调试器连上调试端口后再启动服务 |
| `--no-browser` | | 启动时不自动开浏览器 |
| `--studio-url TEXT` | `https://smith.langchain.com` | 要连接的 Studio 实例地址 |
| `--allow-blocking` | `False` | 不对代码里的同步阻塞 I/O 报错（`0.2.6` 新增） |
| `--tunnel` | `False` | 经公网隧道暴露本地服务，给远程前端访问用 |
| `--help` | | 显示命令文档 |

三个用得最多的：

- **CI 里或没显示器的机器上**：`langgraph dev --no-browser`。
- **断点调试**：`--debug-port` 配合 IDE 调试器，可以在图里下断点。
- **默认会对同步阻塞报错**。这是好事，生产里同步阻塞会拖慢事件循环。真要临时放行才用 `--allow-blocking`。

### 4.4 `langgraph up`

先 `docker ps` 确认 Docker 在跑，再执行：

```shell
langgraph up
```

服务起在 `http://localhost:8123`，带完整的持久化存储。上线前用 `langgraph up --recreate` 做一次全新构建，能抓住"依赖在容器里解析失败"这类问题。

官方给的上线前检查清单，用 `langgraph up` 逐项过：

- 所有依赖能在容器里正确安装。
- 应用启动无报错。
- 图能成功执行。
- 所有环境变量生效。
- 认证与授权符合预期。

| Option | Default | Description |
| --- | --- | --- |
| `--wait` | | 等服务启动后再返回，隐含 `--detach` |
| `--base-image TEXT` | `langchain/langgraph-api` | 基础镜像，可用版本 tag 钉住 |
| `--image TEXT` | | 直接用这个镜像，跳过构建 |
| `--postgres-uri TEXT` | Local database | 数据库的 Postgres URI |
| `--watch` | | 文件变化时重启 |
| `--api-url TEXT` | `http://127.0.0.1:[PORT]` | Studio 访问 API 用的地址 |
| `--studio-url TEXT` | `https://smith.langchain.com` | 要连接的 Studio 实例 |
| `--verbose` | | 输出更多服务端日志 |
| `-c, --config FILE` | `langgraph.json` | 配置文件路径 |
| `-d, --docker-compose FILE` | | 附加服务的 docker-compose.yml 路径 |
| `-p, --port INTEGER` | `8123` | 暴露的端口，如 `langgraph up --port 8000` |
| `--pull / --no-pull` | `pull` | 拉最新镜像；`--no-pull` 用本地构建的镜像 |
| `--recreate / --no-recreate` | `no-recreate` | 即使配置和镜像没变也重建容器 |

`--debugger-base-url` 已废弃，官方还留着它作为 `--api-url` 的隐藏别名，新代码用 `--api-url`。

### 4.5 Studio

Studio 是官方的 "specialized agent IDE"，能对实现了 Agent Server API 协议的系统做可视化、交互和调试。它既能连部署在 LangSmith 上的图，也能连本地 `langgraph dev` 起的图，所以本地调试的主入口就是启动输出里那个 Studio Web UI 地址。

功能清单：看图结构、跑 agent、管理 assistants、管理 threads、迭代提示词、在数据集上跑实验、管理长期记忆、用 time travel 调试状态、一键部署到 LangSmith Cloud。

两种模式：

| 模式 | 特点 | 适合 |
| --- | --- | --- |
| Graph mode | 功能全集，能看到走过的节点、中间状态，以及 LangSmith 集成（官方举例是 "adding to datasets and playground"） | 开发者排查执行细节 |
| Chat mode | 更简单的聊天界面 | 业务同学验证整体行为；只支持状态包含或扩展 `MessagesState` 的图 |

### 4.6 本地排障

先记一个原则，官方原话："Production deployment might succeed even when `langgraph up` fails on your local machine." 本地 Docker 的问题不一定影响生产。

| 症状 | 原因 | 解法 |
| --- | --- | --- |
| `langgraph up` 起不来 | Docker 没装或没运行 | `docker ps` 检查；装 Docker，或改用 `langgraph dev` |
| 起不来，报端口占用 | `langgraph up` 要用 `8123`、`5432`、`6379` | `lsof -i :8123`、`lsof -i :5432`、`lsof -i :6379` 查冲突；停掉冲突服务，或用 `--port` |
| 机器很卡或起不来 | 要同时跑 PostgreSQL、Redis、API server 三个容器 | 释放资源，或用 `langgraph dev` |
| 容器网络异常 | VPN、防火墙、公司代理 | 用 `langgraph dev` 对比，或临时关掉 VPN 和防火墙定位 |

## 5. 部署与更新：CLI 命令全表

### 5.1 命令总览

| Command | 作用 |
| --- | --- |
| `langgraph dev` | 轻量本地开发服务器，不需要 Docker |
| `langgraph build` | 构建 LangGraph API server 的 Docker 镜像 |
| `langgraph deploy` | 一步完成构建并部署到 LangSmith |
| `langgraph dockerfile` | 按配置生成 Dockerfile，供自定义构建 |
| `langgraph up` | 在本地 Docker 里启动 LangGraph API server；本地开发需 LangSmith API key，生产需 license |

用法是 `langgraph [OPTIONS] COMMAND [ARGS]`。

### 5.2 部署到 Cloud 的两条路

| 路 | 怎么走 | 特点 |
| --- | --- | --- |
| LangSmith UI | 连 GitHub 仓库 | 支持 push 自动部署 |
| `langgraph deploy` | 本机直接构建并推送 | 不经过 GitHub |

前提两条：Plus 或以上套餐；**先确认 `langgraph dev` 能跑通**。官方原话："If the API does not run successfully (i.e., `langgraph dev`), deploying to LangSmith will fail as well."

UI 路线的步骤：左侧导航进 **Deployments**，右上角 **+ New Deployment**，然后填：

1. **Import from GitHub**，走 OAuth 授权 `hosted-langserve` 这个 GitHub app。这一步要组织 owner 或管理员来做，每个 workspace 做一次。
2. 部署名。
3. **Git Branch**。部署绑定在分支上，新修订部署的就是该分支的代码。
4. 配置文件路径，在根目录就写 `langgraph.json`。
5. 勾不勾 **Automatically update deployment on push to branch**。
6. Deployment Type：Serverless 或 Dedicated。
7. **Shareable through Studio**。不勾，只有持本 workspace 有效 API key 的人能访问；勾了，任何 LangSmith 用户都能通过 Studio 访问。
8. 环境变量和 secrets。敏感值如 `OPENAI_API_KEY` 要设成 secret。

提交后部署进入排队供应，同时会自动建一个与部署同名的 tracing project。

CLI 路线三步：

```shell
# 1. 装 CLI
uv tool install langgraph-cli

# 2. 项目根目录的 .env 里写 LangSmith API key
# LANGSMITH_API_KEY=...

# 3. 在项目目录执行
langgraph deploy
```

`langgraph deploy` 目前是 **beta**。它要本机有 Docker 并在运行；Apple Silicon（M1/M2/M3）还要装 Docker Buildx，因为要交叉编译到 `linux/amd64`。默认建一个以项目目录名命名的 Serverless 部署：

```shell
langgraph deploy --agent-server-type dedicated   # 建 Dedicated
langgraph deploy --agent-server-id abc123        # 更新已有部署
LANGSMITH_DEPLOYMENT_NAME=my-agent langgraph deploy
LANGGRAPH_HOST_URL=https://eu.api.host.langchain.com langgraph deploy   # 部署到 EU
```

### 5.3 `langgraph deploy` 参数

| Option | Default | Description |
| --- | --- | --- |
| `--api-key TEXT` | | API key。也可用环境变量 `LANGGRAPH_HOST_API_KEY`、`LANGSMITH_API_KEY`、`LANGCHAIN_API_KEY` 或 `.env` |
| `--name TEXT` | 当前目录名 | Agent Server 名字。也可用 `LANGSMITH_DEPLOYMENT_NAME` |
| `--agent-server-id TEXT` | | 要更新的 Agent Server 的 ID。省略时按 `--name` 查找或创建 |
| `--agent-id TEXT` | | 部署到某个 agent，需配 `--agent-environment`，不能与 `--name`、`--agent-server-id` 同用（`langgraph-cli>=0.4.32`） |
| `--agent-environment TEXT` | | `development`、`staging`、`production`（`langgraph-cli>=0.4.32`） |
| `--agent-server-type TEXT` | `serverless` | 新建时的类型；`dedicated` 表示常驻。旧的 `dev`、`prod` 也接受 |
| `--remote / --no-remote` | | 强制远程或本地构建。默认本机没有 Docker 就走远程构建 |
| `--push-to TEXT` | | 推到你自己的 registry 仓库再部署。自托管 LangSmith、以及经自有集群 listener 部署的 Cloud workspace 必须用（除非改用 `--image-uri`） |
| `--image TEXT` | | 用已有的本地镜像而不构建，必须面向 `linux/amd64` |
| `-t, --tag TEXT` | `latest` | 推送镜像的 tag |
| `--image-uri TEXT` | | 部署已在你的 registry 里的镜像，不构建、不改 tag、不推送。必须带 digest |
| `--listener-id TEXT` | | 由哪个 listener 运行这个 Agent Server |
| `--k8s-namespace TEXT` | | listener 部署到哪个 Kubernetes namespace |
| `--image-pull-secret TEXT` | | 从私有 registry 拉镜像用的 secret 名，可重复 |
| `--no-wait` | `False` | 推送后不等部署状态 |
| `--verbose` | `False` | 显示 Docker 构建和推送的详细日志 |

参数有两套拼写，这是眼下最容易踩的坑。新的叫 `--agent-server-id`、`--agent-server-type`；旧的叫 `--deployment-id`、`--deployment-type`，现在作为隐藏兼容别名保留。官方的说法是：你装的版本如果不认新的，就用旧写法，或者升级；以 `langgraph deploy --help` 列出的为准。

还有一条版本相关的默认值：`langgraph-cli>=0.4.37` 起默认建 Serverless，更早的版本默认建旧的 `dev` 类型。

`deploy` 还接受所有 `build` 的参数（`--platform`、`-t`、`--pull`、`--no-pull`、`-c`）。

### 5.4 `deploy` 的子命令

| 子命令 | 作用 | 主要参数 |
| --- | --- | --- |
| `langgraph deploy list` | 列出 Agent Server | `--name-contains`：只显示名字包含该值的 |
| `langgraph deploy listeners list`（Beta） | 列出本 workspace 可用的 listener 及其集群、namespace | `--json`：输出 JSON 数组，方便脚本 |
| `langgraph deploy revisions list <AGENT_SERVER_ID>`（Beta） | 列出某个 Agent Server 的修订 | `--limit`，默认 `10` |
| `langgraph deploy delete <AGENT_SERVER_ID>` | 删除 | `--force`：不弹确认 |
| `langgraph deploy logs` | 取日志 | 见下表 |

| `deploy logs` 的 Option | Default | Description |
| --- | --- | --- |
| `-f, --follow` | `False` | 持续轮询新日志 |
| `--start-time TEXT` | | ISO8601 起始时间 |
| `--end-time TEXT` | | ISO8601 结束时间 |
| `-q, --query TEXT` | | 搜索串 |
| `--limit INTEGER` | `100` | 最多取多少条 |
| `--level` | | 按 `DEBUG`、`INFO`、`WARNING`、`ERROR`、`CRITICAL` 过滤 |
| `--revision-id TEXT` | | 指定修订；看构建日志时默认最新修订 |
| `--type` | `deploy` | `deploy` 是运行时日志，`build` 是远程构建日志 |
| `--agent-server-id TEXT` | | Agent Server ID；省略时用 `--name` 找 |
| `--name TEXT` | 当前目录名 | Agent Server 名字 |

几个直接能用的：

```shell
langgraph deploy logs                      # 运行时日志
langgraph deploy logs --type build         # 构建日志
langgraph deploy logs --follow             # 持续跟踪
langgraph deploy logs --start-time 2026-03-01T00:00:00Z --level ERROR
```

### 5.5 更新与回滚的规则

- **新建修订**：UI 走 **+ New Revision**；CLI 在项目目录重跑 `langgraph deploy`，它按名字找到已有部署并建一个新修订。
- **自动更新的触发范围**：只有 push 到**已存在的分支**才触发。分支和 tag 的创建、删除不触发。
- **连续 push**：后续更新会排队，当前构建完成后只构建最新那个提交，中间排队的构建会被跳过。
- **CLI 只能更新自己建的部署**。官方原话："`langgraph deploy` can only update deployments that were originally created by `langgraph deploy`. Deployments created through the LangSmith UI or GitHub integration cannot be updated with this command." CLI 参考页的表述更细：能不能用 CLI 更新取决于 Agent Server 的来源和构建模式，"Do not assume every Agent Server created through the UI or GitHub integration supports every CLI build mode"。
- **来源不能切换**：用 `--push-to` 建的 Agent Server 属于 `external_docker` 来源；没用 `--push-to` 建的不能切过去，想换就起个新 `--name`。
- **监听器、namespace、拉取密钥创建后固定**，在已有 Agent Server 上传这些参数会被拒绝。之后的修订只需要 `--push-to`。
- **中断修订是未定义行为**。官方原话 "Interrupted revisions have undefined behavior"，只在修订卡住时才用。

### 5.6 部署到自托管或自己的 registry

自托管 LangSmith，以及经自有集群 listener 部署的 Cloud workspace，镜像放在你管理的 registry 里，用 `--push-to`：

```shell
# 先登录 registry，例如 AWS ECR
aws ecr get-login-password | docker login --username AWS --password-stdin 123456789.dkr.ecr.us-east-1.amazonaws.com

# 自托管：把 CLI 指向你的 LangSmith 实例
LANGSMITH_ENDPOINT=https://langsmith.example.com/api \
langgraph deploy --push-to 123456789.dkr.ecr.us-east-1.amazonaws.com/agents/my-agent
```

控制面地址默认从 `LANGSMITH_ENDPOINT` 推导，要覆盖就设 `LANGGRAPH_HOST_URL`，自托管实例上要带 `/api-host`。

CI/CD 里构建和部署分在两个 job 时，用 `--image-uri` 直接部署已经在 registry 里的镜像：

```shell
langgraph deploy --image-uri 123456789.dkr.ecr.us-east-1.amazonaws.com/agents/my-agent@sha256:1a2b3c4d...
```

`--image-uri` 必须带 digest，可变 tag 会被拒绝。原因官方写得很清楚：Kubernetes 会按 tag 缓存镜像，同一个 tag 重新部署可能悄悄还在跑旧镜像。digest 可以这样取：

```shell
docker buildx imagetools inspect <repository>:<tag> --format '{{json .Manifest.Digest}}'
```

自托管实例上，CLI 只有在你传了 `--listener-id` 或 `--k8s-namespace` 时才去查 listener。脚本里先查再传：

```shell
listener_id=$(langgraph deploy listeners list --json | jq -r '.[0].id')
langgraph deploy --push-to 123456789.dkr.ecr.us-east-1.amazonaws.com/agents/my-agent \
  --listener-id "$listener_id" --k8s-namespace agents
```

私有 registry 要先建 `kubernetes.io/dockerconfigjson` 类型的 secret（例如 `kubectl create secret docker-registry`），再用 `--image-pull-secret regcred` 传名字。

自托管带控制面的整体流程是：`langgraph dev` 或 Studio 本地测，`langgraph build` 构建镜像，推到集群能访问的 registry，再在 LangSmith UI 里部署。

### 5.7 `langgraph build` 与 `langgraph dockerfile`

| `build` 的 Option | Default | Description |
| --- | --- | --- |
| `-t, --tag TEXT` | | **必填**。镜像 tag，如 `langgraph build -t my-image` |
| `--platform TEXT` | | 目标平台，如 `langgraph build --platform linux/amd64,linux/arm64` |
| `--pull / --no-pull` | `--pull` | 用最新远程镜像构建；`--no-pull` 用本地镜像 |
| `-c, --config FILE` | `langgraph.json` | 配置文件路径 |
| `--build-command TEXT` | | 构建命令，在 `langgraph.json` 所在目录执行。仅 JS 有效 |
| `--install-command TEXT` | | 安装命令，在调用 `build` 的目录执行。仅 JS 有效 |

`langgraph dockerfile -c langgraph.json Dockerfile` 按配置生成一份 Dockerfile，Python 版开头是 `FROM langchain/langgraph-api:3.11`，JS 版是 `FROM langchain/langgraphjs-api:20`。注意它是**一次性翻译**：改了 `langgraph.json` 必须重新生成，否则改动不会体现在构建里。

## 6. 运行时 API：Assistants、Threads、Runs、Store

下面统一用 Python SDK，`client` 的来历是 `get_client(url=<部署地址>)`。

### 6.1 Assistants

Assistant 把配置和图的逻辑分开：图是同一份，不同 assistant 用不同的模型、提示词、工具。官方列的典型用法有五类：按用户个性化、按客户或组织区分配置、区分开发/预发/生产环境、A/B 实验、同一通用 agent 的领域变体。

调用时两种指定方式：

| 传什么 | 效果 |
| --- | --- |
| **graph ID**，如 `"agent"` | 用该图的默认 assistant |
| **assistant ID**（UUID） | 用某个特定配置 |

版本规则四条，最后一条是坑：

- 每次更新都会产生一个新版本。
- 任何版本都可以提升为当前生效版本。
- 回滚就是把旧版本设为生效，所有版本都保留。
- **更新时要传完整配置**。官方原话："The update endpoint creates new versions from scratch and does not merge with previous versions."漏了字段就丢了。

### 6.2 Threads

Thread 是"持久会话容器"。没有它，每次 run 都是无状态的。创建、复制、查看：

```python
thread = await client.threads.create()

# 复制：得到一个历史与原线程此刻完全相同的独立线程
copied_thread = await client.threads.copy(thread["thread_id"])

# 搜索：按状态
print(await client.threads.search(status="idle", limit=1))
# 搜索：按元数据
print(await client.threads.search(metadata={"graph_id": "agent"}, limit=1))

# 查看状态与历史
print(await client.threads.get_state(thread["thread_id"]))
history = await client.threads.get_history(thread_id=thread["thread_id"], limit=10)
```

| 操作 | SDK | REST |
| --- | --- | --- |
| 新建空线程 | `client.threads.create()` | `POST /threads`，body 为 `{}` |
| 复制 | `client.threads.copy(id)` | `POST /threads/{thread_id}/copy` |
| 搜索 | `client.threads.search(status=..., metadata=..., limit=...)` | `POST /threads/search` |
| 读取 | `client.threads.get(id)` | `GET /threads/{thread_id}` |
| 当前状态 | `client.threads.get_state(id, checkpoint_id=...)` | `GET /threads/{thread_id}/state` |
| 历史 | `client.threads.get_history(id, limit=...)` | `POST /threads/{thread_id}/history` |

线程状态有四种：`idle`、`busy`、`interrupted`、`error`。排序用 `sort_by` 和 `sort_order`，可按 `thread_id`、`status`、`created_at`、`updated_at`。

可以过滤的元数据键：

| 键 | 含义 |
| --- | --- |
| `graph_id` | 线程属于哪个图 |
| `assistant_id` | 在该线程上建 run 的 assistant |
| `langgraph_auth_user_id` | 拥有该线程的已认证用户，启用自定义认证后自动写入 |
| `cron_id` | 在该线程上建 run 的定时任务 |

创建时还能用 `supersteps` 预置状态，官方列的用途：带入已有对话历史、从别的系统迁移会话、搭测试场景、从上次会话恢复。

一条最佳实践，官方加粗的：追踪线程里的 run 时，**父子 run 都要设 `thread_id`**。线程过滤、token 计数、线程级评测都依赖它。

### 6.3 Runs：新建、后台、等待

后台 run 的完整闭环，适合长任务：

```python
assistant_id = "agent"
input = {"messages": [{"role": "user", "content": "what's the weather in sf"}]}

# 建 run，立刻返回
run = await client.runs.create(thread["thread_id"], assistant_id, input=input)
print(await client.runs.get(thread["thread_id"], run["run_id"]))   # status=pending

# 等它结束
await client.runs.join(thread["thread_id"], run["run_id"])
print(await client.runs.get(thread["thread_id"], run["run_id"]))   # status=success

# 取最终状态
final_result = await client.threads.get_state(thread["thread_id"])
```

`client.runs.list(thread["thread_id"])` 列出线程上的 run。对应的 REST 是 `POST /threads/{thread_id}/runs`、`GET /threads/{thread_id}/runs/{run_id}`、`GET /threads/{thread_id}/runs/{run_id}/join`。

"等结果"还有一条路：`client.runs.wait(...)`，对应 `POST /threads/{thread_id}/runs/wait`。一次调用建 run 并等到输出。

### 6.4 Runs：流式

| stream mode | 给你什么 | 什么时候用 |
| --- | --- | --- |
| `values` | 每一步之后的**完整状态** | 要看全量状态演变 |
| `updates` | 每一步之后**被更新的那部分状态** | 只关心变化，数据量小 |
| `messages-tuple` | LLM 逐 token 输出，元素是 `(message_chunk, metadata)` | 打字机效果 |
| `custom` | 你自己定义的数据 | 推进度、推中间结果 |
| `events` | 全部事件，含图状态 | 需要完整事件流 |

逐 token 流式的写法：

```python
async for chunk in client.runs.stream(
    thread_id,
    assistant_id,
    input={"topic": "ice cream"},
    stream_mode="messages-tuple",
):
    if chunk.event != "messages":
        continue
    message_chunk, metadata = chunk.data
    if message_chunk["content"]:
        print(message_chunk["content"], end="|", flush=True)
```

两个细节：

- 即使节点里 LLM 是用 `invoke` 而不是 `stream` 调的，`messages-tuple` 也会发出消息事件。
- 只想看某些节点的 token，用 `stream_mode="messages"`，再按元数据里的 `langgraph_node` 字段过滤。

REST 是 `POST /threads/{thread_id}/runs/stream`。

**线程流和 run 流不是一回事。** 线程流是一条长连接，推这个线程上**所有** run 的输出：

| | Thread streaming | Run streaming |
| --- | --- | --- |
| SDK method | `client.threads.join_stream()` | `client.runs.stream()` |
| REST endpoint | `GET /threads/{thread_id}/stream` | `POST /threads/{thread_id}/runs/stream` |
| Scope | 线程上的所有 run | 单个 run |
| Connection lifetime | 一直开着 | run 结束就关 |
| Creates a run | No | Yes |
| Use case | 监控线程上的持续活动 | 执行并流式看一次交互 |

线程流自己有三种模式：`run_modes`（默认，等价于 `client.runs.stream()` 的输出）、`lifecycle`（只有 run 的开始和结束）、`state_update`（只有状态更新）。断线续传靠 `Last-Event-ID` 头：把最后收到的事件 ID 传回去就能接着收，传 `"-"` 从头回放。

加入一个已经在跑的后台 run：`client.runs.join_stream(thread_id, run_id)`。**它的输出不缓冲**，加入之前产生的输出收不到。

### 6.5 Runs：取消

只有 `pending` 和 `running` 状态的 run 能取消，别的状态取消会报错。两种动作：

| 动作 | 发生什么 | 之后 |
| --- | --- | --- |
| `interrupt`（默认） | 停掉 worker，run 标为 `interrupted` | 什么都不删。run 记录、所有 checkpoint 都保留，可以从 checkpoint 续跑或检查 |
| `rollback` | 停掉 run，然后把它和它的 checkpoint 从存储里移除 | run 不再出现在列表里，线程状态回到 run 开始前，不能再恢复或检查 |

```python
run = await client.runs.create(
    thread["thread_id"], assistant_id,
    input={"messages": [{"role": "user", "content": "Long task"}]},
)

# 默认 interrupt：停下来，但留着现场
await client.runs.cancel(thread["thread_id"], run["run_id"], wait=True)

# 换成 rollback：彻底丢弃
# await client.runs.cancel(thread["thread_id"], run["run_id"], action="rollback", wait=True)

# 批量：按状态，跨线程
# await client.runs.cancel_many(status="running")
```

三个要点：

- **取消默认是异步的**。请求返回时取消才刚发起，马上查状态可能还是 `pending` 或 `running`。要等取消完成，用 `wait=True`，或者之后 `client.runs.join(...)`。
- **批量取消**按状态时可选 `pending`、`running`、`all`，作用范围是整个部署。JS SDK 不支持批量取消。
- **断连即取消**：`on_disconnect="cancel"`，客户端断开就取消 run，适合用户关页面、断网的场景。`client.runs.wait`、`client.runs.stream`、`client.runs.join`、`client.runs.join_stream` 都支持。REST 对应 `?on_disconnect=cancel`（流式和 wait）与 `?cancel_on_disconnect=cancel`（join 和 join_stream）。JS SDK 的 `runs.join` 不支持这个选项。

别把"取消"和"中断（interrupt）"混了。取消是让 run 停止执行；interrupt 是让 run 暂停、之后能带着新输入恢复。

### 6.6 Double texting：用户连发两条消息怎么办

同一个 thread 同一时刻只能跑一个 run，那第一条还没跑完又来了第二条呢？官方把这叫 double texting，给了四种策略：

| 策略 | 行为 | 代价 |
| --- | --- | --- |
| **Enqueue**（官方称默认） | 等当前 run 跑完，再按顺序执行排队的输入 | 第二条要等 |
| Reject | 当前 run 进行中时，拒绝新的 run | 用户的消息被丢 |
| Interrupt | 停掉当前执行，保留到中断点为止的进度，插入新输入，从该状态继续 | 图要处理半截的副作用，比如发起了但没完成的工具调用 |
| Rollback | 停掉当前执行，回退**包括第一条输入在内**的全部进度，新输入从头开始 | 第一条输入的结果没了 |

在创建 run 时用 `multitask_strategy` 指定，比如 `client.runs.create(..., multitask_strategy="enqueue")`。

有一处官方页面之间对不上：概念页写 "Enqueue is the default"，但后台 run 示例的输出里是 `"multitask_strategy": "reject"`。默认值以官方为准，生产代码里显式传 `multitask_strategy`，别赌默认。

### 6.7 Store

Store 是跨线程的长期记忆，官方说明每个部署都自带一个 Postgres 支撑的 store。在图的节点里这样用：

```python
from langgraph.store.base import BaseStore

async def save_preference(state: State, *, store: BaseStore):
    await store.aput(
        ("memories", "preferences"),  # 逻辑 namespace
        "settings",
        {"theme": "dark"},
    )

async def load_preference(state: State, *, store: BaseStore):
    item = await store.aget(
        ("memories", "preferences"),
        "settings",
    )
    return item.value if item else {}
```

`State` 是你的图状态类型。数据按 **namespace 元组加 key** 组织，比如 `("memories", "preferences")` 加 `"settings"`。通过 SDK 直接读写是 `client.store.put_item(["memories"], key="note", value={...})` 和 `client.store.get_item(["memories"], key="note")`。

Store 默认所有调用方共享 namespace。按用户隔离的做法见第 9 节。

### 6.8 端点速查

| 操作 | 方法 | 端点 |
| --- | --- | --- |
| 健康检查 | GET | `/ok` |
| 新建 thread | POST | `/threads` |
| 复制 thread | POST | `/threads/{thread_id}/copy` |
| 搜索 threads | POST | `/threads/search` |
| 读 thread | GET | `/threads/{thread_id}` |
| 读 thread 状态 | GET | `/threads/{thread_id}/state` |
| thread 历史 | POST | `/threads/{thread_id}/history` |
| 线程长连接流 | GET | `/threads/{thread_id}/stream` |
| 搜索 assistants | POST | `/assistants/search` |
| 新建 run（后台） | POST | `/threads/{thread_id}/runs` |
| 列出 run | GET | `/threads/{thread_id}/runs` |
| 读 run | GET | `/threads/{thread_id}/runs/{run_id}` |
| 流式新建 run | POST | `/threads/{thread_id}/runs/stream` |
| 加入已有 run 的流 | GET | `/threads/{thread_id}/runs/{run_id}/stream` |
| 等 run 结束 | GET | `/threads/{thread_id}/runs/{run_id}/join` |
| 建 run 并等待 | POST | `/threads/{thread_id}/runs/wait` |
| 取消 run | POST | `/threads/{thread_id}/runs/{run_id}/cancel` |
| 批量取消 | POST | `/runs/cancel` |
| 无状态流式 | POST | `/runs/stream` |
| 无状态等待 | POST | `/runs/wait` |
| 新建无状态 cron | POST | `/runs/crons` |
| 新建线程 cron | POST | `/threads/{thread_id}/runs/crons` |
| 删除 cron | DELETE | `/runs/crons/{cron_id}` |
| MCP 端点 | — | `/mcp` |

取消的两个写法：`POST /threads/{thread_id}/runs/{run_id}/cancel?wait=true` 是默认的 interrupt，加 `?action=rollback` 变成回滚。批量取消的 body 是 `{"thread_id": "...", "run_ids": [...]}` 或 `{"status": "running"}`。

官方还有两个专题页值得接着看：服务端的人机协同（"Human-in-the-loop using server API"）和 time travel（"Time travel using the server API"），以及用 RemoteGraph 把部署好的图当本地编译图来调用。

## 7. 定时任务与 Webhook

### 7.1 Cron jobs

定时任务的机制很简单：你给出**调度表达式、一个 assistant、一段输入**，到了时间服务端就新建一个 thread，把这段输入发过去。官方提醒："Note that this sends the same input to the thread every time."

```python
# 绑定线程的定时任务：每天 15:27 UTC
cron_job = await client.crons.create_for_thread(
    thread["thread_id"],
    assistant_id,
    schedule="27 15 * * *",
    input={"messages": [{"role": "user", "content": "What time is it?"}]},
)

# 无状态定时任务：每次执行新建一个 thread
cron_job_stateless = await client.crons.create(
    assistant_id,
    schedule="27 15 * * *",
    input={"messages": [{"role": "user", "content": "Daily report"}]},
    on_run_completed="keep",
)

# 用完一定删
await client.crons.delete(cron_job["cron_id"])
```

| 要点 | 说明 |
| --- | --- |
| 时区 | 所有 cron 表达式按 **UTC** 解释，北京时间要自己换算 |
| 两种挂法 | `create_for_thread` 固定一个线程；`create` 每次新建线程 |
| REST | `POST /threads/{thread_id}/runs/crons`；`POST /runs/crons`；`DELETE /runs/crons/{cron_id}` |
| 线程清理 | 无状态 cron 的 `on_run_completed`：`"delete"`（默认）跑完删线程；`"keep"` 保留，清理由你负责 |
| 版本要求 | 线程清理功能要 LangGraph API 0.5.18+、Python SDK 0.3.2+ 或 JS SDK 1.4.0+ |
| 取回结果 | `await client.runs.search(metadata={"cron_id": cron_job["cron_id"]})` |

两个坑官方都写了感叹号。一是不用的 cron 一定要删，"Otherwise you could rack up unwanted API charges to the LLM!" 二是选了 `keep` 就要自己清线程，官方推荐的做法是配置 TTL。

### 7.2 Webhook

Webhook 是"run 结束后回调你的服务"。很多创建 run 的端点都接受一个 `webhook` 参数。SDK 没有专门封装，直接当参数传：

```python
async for chunk in client.runs.stream(
    thread_id=thread["thread_id"],
    assistant_id=assistant_id,
    input={"messages": [{"role": "user", "content": "Hello!"}]},
    stream_mode="events",
    webhook="https://my-server.app/my-webhook-endpoint",
):
    pass
```

支持 `webhook` 的端点：Create Run、Create Thread Cron、Stream Run、Wait Run、Create Cron、Stream Run Stateless、Wait Run Stateless。注意官方这张表里路径写的是单数 `/thread/{thread_id}/...`，其它页面都是 `/threads/...`，以官方为准。

回调收到的就是一个 Run 对象，多了三个字段：`values`（线程最新 checkpoint 的状态值，仅有状态的 run 才有）、`webhook_sent_at`、`error`（仅失败时出现，含 `error` 类型和 `message`）。其余字段还有 `run_id`、`thread_id`、`assistant_id`、`status`、`created_at`、`updated_at`、`run_started_at`、`run_ended_at`、`metadata`、`kwargs`、`multitask_strategy`。

安全上分三层：

**第一层，验证回调方。** 官方建议在 URL 上带一个 token，服务端取出并校验后再处理：

```text
https://my-server.app/my-webhook-endpoint?token=YOUR_SECRET_TOKEN
```

**第二层，给出站请求加头**（`langgraph-api>=0.5.36`）。在 `langgraph.json` 里配：

```json
{
  "webhooks": {
    "headers": {
      "Authorization": "Bearer ${{ env.LG_WEBHOOK_TOKEN }}"
    }
  }
}
```

模板里默认只能引用 `LG_WEBHOOK_` 开头的环境变量，防止误泄别的变量。要换前缀用 `"env_prefix": "MY_APP_`"。缺了必需的环境变量，服务会启动失败，官方说这是为了不让你带着残缺配置上线。

**第三层，限制目的地**：

```json
{
  "webhooks": {
    "url": {
      "allowed_domains": ["*.mycompany.com", "api.trusted-service.com"],
      "require_https": true
    }
  }
}
```

| 选项 | 作用 |
| --- | --- |
| `allowed_domains` | 主机名白名单，支持子域通配符 |
| `require_https` | 为 `true` 时拒绝 `http://` |
| `allowed_ports` | 端口白名单，默认 443（https）和 80（http） |
| `disable_loopback` | 为 `true` 时禁止相对 URL，即内部回环调用 |
| `max_url_length` | URL 最大长度 |

不用 webhook 就关掉（`langgraph-api>=0.2.78`）：`"http": {"disable_webhooks": true}`。官方说这个开关 "primarily intended for self-hosted deployments"，目的是防止不可信的载荷被发往内部端点。

## 8. 把图暴露成 MCP server

Agent Server 自带 MCP 端点，路径是 `/mcp`，用 Streamable HTTP 传输。部署上去的每个 agent 自动成为一个 MCP 工具，任何支持 Streamable HTTP 的 MCP 客户端都能调。

| 组成 | 来自 |
| --- | --- |
| Tool name | agent 的名字 |
| Tool description | agent 的描述 |
| Tool input schema | agent 的输入 schema |

描述写在 `langgraph.json` 里：

```json
{
  "graphs": {
    "my_agent": {
      "path": "./my_agent/agent.py:graph",
      "description": "A description of what the agent does"
    }
  },
  "env": ".env"
}
```

版本要求：`langgraph-api >= 0.2.3`、`langgraph-sdk >= 0.1.61`。部署在 LangSmith 上的，新建一个修订就会自动升级。本地需要的话：

```shell
pip install "langgraph-api>=0.2.3" "langgraph-sdk>=0.1.61"
```

客户端连接（Python，先 `pip install langchain-mcp-adapters`）：

```python
from mcp import ClientSession
from mcp.client.streamable_http import streamablehttp_client
from langchain_mcp_adapters.tools import load_mcp_tools

server_params = {
    "url": "http://localhost:2024/mcp",   # 换成你的 Agent Server 地址
    "headers": {"X-Api-Key": "<你的 API key>"},
}

async with streamablehttp_client(**server_params) as (read, write, _):
    async with ClientSession(read, write) as session:
        await session.initialize()
        tools = await load_mcp_tools(session)
        # 之后把 tools 交给你的 agent 即可
```

**输入输出 schema 要收窄。** 默认的 `MessagesState` 用的是 `AnyMessage`，对 LLM 暴露太宽泛。官方建议为要暴露成工具的 agent 定义显式类型的输入输出结构：

```python
from langgraph.graph import StateGraph, START, END
from typing_extensions import TypedDict

class InputState(TypedDict):
    question: str

class OutputState(TypedDict):
    answer: str

class OverallState(InputState, OutputState):
    pass

def answer_node(state: InputState):
    return {"answer": "bye", "question": state["question"]}

builder = StateGraph(OverallState, input_schema=InputState, output_schema=OutputState)
builder.add_node(answer_node)
builder.add_edge(START, "answer_node")
builder.add_edge("answer_node", END)
graph = builder.compile()
```

四条使用须知，都来自官方：

- **无会话**。官方原话："The current LangGraph MCP implementation does not support sessions. Each `/mcp` request is stateless and independent."
- **认证与其它 API 相同**。
- **可以关**：`"http": {"disable_mcp": true}`。
- **用户级工具**：配了自定义认证后，节点里从 `config["configurable"]` 取 `langgraph_auth_user`，拿其中的凭据去调用户自己的 MCP server。注意 MCP 只支持给 `streamable_http` 和 `sse` 两种传输的服务器加请求头。

同样的思路还有 A2A 端点（`/a2a/*`），官方描述是让 agent 之间用 A2A 协议通信。MCP 是"把你的 agent 给别人当工具"，A2A 是"agent 之间互相对话"，协议细节见 [MCP 协议原理](../agent开发/06-MCP协议原理.md)。

## 9. 鉴权与多租户

### 9.1 两个概念，两套 handler

| 概念 | 回答什么 | 怎么跑 | 用哪个 handler |
| --- | --- | --- | --- |
| Authentication（AuthN） | 你是谁 | 每个请求都过一遍中间件 | `@auth.authenticate` |
| Authorization（AuthZ） | 你能做什么 | 按资源校验权限和角色 | `@auth.on` |

默认安全模型分两种部署：

| 部署 | 默认 |
| --- | --- |
| LangSmith | 默认用 LangSmith API key，请求头 `x-api-key` 必须带有效 key；所有套餐都支持自定义认证 |
| Self-hosted | **没有默认认证**，完全由你实现 |

自托管没有默认认证，这一条要在上线清单里画重点。

三个参与方：认证提供方（IdP，发 token）、Agent Server（资源服务器，验 token，不直接存用户凭据）、客户端应用（前端）。

### 9.2 最小实现：单 owner 隔离

`auth.py`：

```python
from langgraph_sdk import Auth

auth = Auth()

@auth.authenticate
async def authenticate(headers: dict) -> Auth.types.MinimalUserDict:
    api_key = headers.get(b"x-api-key")
    if not api_key or not is_valid_key(api_key):
        raise Auth.exceptions.HTTPException(
            status_code=401,
            detail="Invalid API key"
        )
    return {
        "identity": "user-123",            # 必填：唯一用户标识
        "is_authenticated": True,          # 可选，默认就是 True
        "permissions": ["read", "write"],  # 可选，给权限模式用
    }

@auth.on
async def add_owner(ctx: Auth.types.AuthContext, value: dict) -> dict:
    # 把 owner 写进资源元数据，同时返回过滤器
    filters = {"owner": ctx.user.identity}
    metadata = value.setdefault("metadata", {})
    metadata.update(filters)
    return filters
```

`is_valid_key` 是你自己的校验逻辑。然后在 `langgraph.json` 里登记，`auth` 对象必须是 `langgraph_sdk.Auth` 的实例：

```json
{
  "dependencies": ["."],
  "graphs": {
    "agent": "./agent.py:graph"
  },
  "env": ".env",
  "auth": {
    "path": "./auth.py:auth"
  }
}
```

这个 handler 做两件事：创建资源时把 `owner` 写进 `metadata`，读取、搜索时返回 `{"owner": 当前用户}` 当过滤器。于是 threads、assistants、crons、runs 都只能看到自己的。

为什么非得写自定义认证？官方原话："Without a custom `@auth.authenticate` handler, LangGraph sees only the API-key owner (usually the developer), so requests aren't scoped to individual end-users."

客户端调用时带上凭据：

```python
from langgraph_sdk import get_client

my_token = "your-token"  # 实际由你的认证提供方签发
client = get_client(
    url="http://localhost:2024",
    headers={"Authorization": f"Bearer {my_token}"},
)
threads = await client.threads.search()
```

`@auth.authenticate` 可以按名字接收这些参数，需要哪个写哪个：`request`（原始 ASGI 请求）、`path`、`method`、`path_params`、`query_params`、`headers`（`dict[bytes, bytes]`）、`authorization`（Authorization 头的值）。

### 9.3 授权 handler 的三级与过滤器

| 级别 | 写法 | 匹配范围 |
| --- | --- | --- |
| Global | `@auth.on` | 所有资源、所有动作 |
| Resource | `@auth.on.threads`、`@auth.on.assistants`、`@auth.on.crons` | 某个资源的所有动作 |
| Action | `@auth.on.threads.create`、`@auth.on.threads.read` | 某个资源的某个动作 |

规则：**最具体的 handler 生效**，它一旦注册，更通用的就不会被这个"资源加动作"调用。

支持的动作：threads 的 create、read、update、delete、search，外加 `create_run`；assistants 的 create、read、update、delete、search；crons 同样五个；store 的 `@auth.on.store` 以及 put、get、search、delete、list_namespaces。

run 的权限跟着 thread 走。官方说明除了创建以外的 run 操作都由 thread 的 handler 控制，创建 run 有单独的 `create_run`，因为它能看到的参数更多。

handler 的返回值有三种：

| 返回 | 含义 |
| --- | --- |
| `None` 或 `True` | 放行所有底层资源 |
| `False` | 全部拒绝，抛 403 |
| 过滤器字典 | 按元数据限制可见范围 |

过滤器支持三种写法：直接写值是精确匹配；`$eq` 也是精确匹配；`$contains` 是列表成员或子集判断。多个键之间是逻辑 AND。例如 `{"owner": org_id, "allowed_users": {"$contains": user_id}}` 表示 owner 是该组织，且允许列表里包含该用户。

常见的另一种模式是按权限：认证时返回 `permissions`，比如 `"threads:write"`、`"threads:read"`，handler 里检查 `ctx.permissions`，没有就抛 403。

### 9.4 让 agent 代用户行事

认证通过后，你返回的字段会进入 run 的配置，图里这样取：

```python
def my_node(state, config):
    user_config = config["configurable"].get("langgraph_auth_user")
    token = user_config.get("github_token", "")
```

于是 agent 能拿着用户的凭据去调外部系统。两条注意：

- **凭据从安全的 secret store 取，别存进 graph state。** 官方原话："Storing secrets in graph state is not recommended."
- 配置键两页说法不一：认证总览页写 `config["configuration"]["langgraph_auth_user"]`，自定义认证页和代码示例都是 `config["configurable"]`。以代码示例为准，存疑。

### 9.5 Store 的按用户隔离

Store 的授权和 thread 不一样。thread 靠元数据过滤器；store 的 namespace 是你的应用自己定义的，所以 handler 要**改写 `value["namespace"]`**，而不是返回过滤器。`value` 是可变的，改了就直接生效。

两种模式：

| 模式 | 谁加用户前缀 | 适合 |
| --- | --- | --- |
| 显式 namespace 加拒绝 | 应用代码把 `user_id` 放在每个 namespace 第一段 | 已经把用户身份传进图代码，或希望 namespace 反映完整存储路径 |
| 自动前缀改写 | auth handler 把 `ctx.user.identity` 前置到逻辑 namespace 上 | 想让 agent 代码更简单，在 API 层透明隔离 |

推荐第二种，图代码不用关心隔离：

```python
@auth.on.store
async def scope_store(
    ctx: Auth.types.AuthContext,
    value: Auth.types.on.store.value,
):
    """Isolate store data per user by rewriting namespaces."""
    namespace = tuple(value["namespace"]) if value.get("namespace") else ()
    if not namespace or namespace[0] != ctx.user.identity:
        namespace = (ctx.user.identity, *namespace)
    value["namespace"] = namespace
```

用户 A 往逻辑 namespace `("memories", "preferences")` 写，实际落在 `("user-a", "memories", "preferences")`；用户 B 的请求到不了那里。不带前缀的 `list_namespaces` 会被当成 `(ctx.user.identity,)`，用户只看到自己的。

三条提醒：

- **隔离层只能选一个。** 官方原话："Pick one scoping layer: auth rewriting **or** application-level namespaces, not both."两边都加前缀会双重限定，读不回来。
- 用了全局 `@auth.on` 拒绝未处理请求的，要显式注册 `@auth.on.store`，否则 store 操作会被拒。
- 多用户 agent 要**同时**配线程隔离和 store 隔离：前者管会话历史，后者管跨线程的记忆和偏好。

### 9.6 Studio 与授权

加了资源级授权后，Studio 里的操作默认也受同样的限制。想区别对待已登录的 Studio 用户，用 `is_studio_user(ctx.user)`，放行时返回 `{}`。`is_studio_user` 在 `langgraph-sdk` 0.1.73 加入，更早的版本用 `isinstance(ctx.user, StudioUser)`。官方限定了用途：只在你想让开发者访问托管在 LangChain SaaS 上的图时才用。

## 10. 可观测与日志

| 你想要的 | 在哪 |
| --- | --- |
| Trace | 部署时自动建一个与部署同名的 tracing project；观测细节见 [16](./16-LangSmith观测与评测.md) |
| 运行日志和构建日志 | UI 的 **Server** / **Build** 标签页，或 `langgraph deploy logs` |
| 指标 | 部署的 **Monitoring** 标签页；自托管另有 OpenTelemetry 指标参考页 |
| 服务端调试日志 | 自托管加环境变量 `LOG_LEVEL=DEBUG` |
| 请求头进日志 | `http.logging_headers` |
| 跨服务串成一条 trace | 分布式追踪 |

### 10.1 日志

UI 里选中修订后，**Build** 标签页是构建日志，**Server** 标签页是服务端日志，后者要修订部署完才有。

**日志里默认没有 HTTP 头**，官方理由是隐私。要记录 request id、关联 id 这类头，在 `langgraph.json` 里开：

```json
{
  "http": {
    "logging_headers": {
      "includes": ["request-id", "x-purchase-id", "*-trace-*"],
      "excludes": ["authorization", "x-api-key", "x-organization-id", "x-user-id"]
    }
  }
}
```

规则三条：`includes` 和 `excludes` 接受精确头名或 `*` 通配，不区分大小写；出于安全，不支持其它模式；**excludes 优先于 includes**。比如 include 了 `*-id` 又 exclude 了 `x-user-id`，后者不会被记录。

**转发到 Datadog**：在部署上同时设两个环境变量或 secret，`DD_API_KEY` 和 `DD_LOGS_ENABLED=true`。要让日志和 trace 关联，再加 `DD_LOGS_INJECTION=true`。

**自托管开调试日志**，分三种情况：

- 控制面或数据面出问题：重装 Helm chart 时加 `LOG_LEVEL=DEBUG`，即在 `values.yaml` 里加 `extraEnv`，其下 `name: LOG_LEVEL`、`value: DEBUG`。
- 单个 Agent Server 出问题：UI 的 Agent Servers 页进 **+ New Revision**，加环境变量 `LOG_LEVEL` 设为 `DEBUG`。也可以在 Agent Server 视图点 **Server Logs**，把日志级别下拉从 Info 改成 Debug。
- 不知道哪出问题：全开。

然后 `kubectl logs -f <pod_name>` 看。健康的标志是 listener 每隔约 10 秒打一行 `Reconciling projects...`，operator 周期性打 `Starting reconciliation`。

### 10.2 分布式追踪

别的服务调用你部署的 Agent Server 时，可以把 trace 上下文传过去，整条请求在 LangSmith 里就是一条完整的 trace。机制是两头的事：

1. 客户端从当前 run 推断 trace 上下文，放进 HTTP 头。
2. 服务端读出头，写进 run 的 config，作为 `langsmith-trace` 和 `langsmith-project` 两个 configurable 值。

用到的头是 `langsmith-trace`（trace 的点分顺序）和 `baggage`（项目及可选的 tag、元数据）。**客户端和服务端都要选择加入。**

服务端的写法是导出一个工厂函数，在 `langgraph.json` 里登记 `"graphs": {"agent": "./src/agent.py:graph"}`：

```python
import contextlib
import langsmith as ls
from langgraph.graph import StateGraph, MessagesState

builder = StateGraph(MessagesState)
# ... 加节点和边 ...
my_graph = builder.compile()

@contextlib.contextmanager
async def graph(config):
    configurable = config.get("configurable", {})
    parent_trace = configurable.get("langsmith-trace")
    parent_project = configurable.get("langsmith-project")
    metadata = configurable.get("langsmith-metadata")
    tags = configurable.get("langsmith-tags")
    with ls.tracing_context(parent=parent_trace, project_name=parent_project, metadata=metadata, tags=tags):
        yield my_graph
```

客户端用 RemoteGraph 时初始化加 `distributed_tracing=True`，官方说明这会自动在所有请求上传播 trace 头。

这里有一条官方的 WARNING，值得原文照录："Distributed-tracing headers (`langsmith-trace`, `baggage`) are consumed as trusted tracing context."它只该用于被可信内部服务调用的部署。Agent Server 如果直接接收来自不可信第三方或公网的请求，**不要**把这些头传播进追踪上下文，在网关或代理上剥掉。信任外部调用方的 `baggage`，等于让对方影响你的 run 被记录的方式。

## 11. LLM Gateway 与 Tool Gateway 在产品线里的位置

先定位：**Agent Server 管 agent 在哪跑，两个 Gateway 管 agent 往外发的调用。** 一个管模型调用，一个管工具调用。两者目前都是 beta。

| | LLM Gateway | Tool Gateway |
| --- | --- | --- |
| 管什么 | agent 和应用发往模型提供商的调用 | agent 发往 MCP server 的工具调用 |
| 官方定位 | "the control layer between the agents and applications you run and the model providers your workspace has configured" | "a managed layer in LangSmith that sits between your agents and the MCP servers they call" |
| 解决的问题 | 没有它，每个应用、每个部署各自持有提供商 key，可靠性、花费、数据控制要按提供商账户分别配 | 没有它，每个团队在每个 agent 里各做一遍工具认证，token 硬编码在代码里，每个 agent 能到服务器上的每个工具，也没人知道哪个工具替谁跑过 |
| 提供什么 | 模型 fallback、花费上限、限流、数据策略 | 访问（每个 MCP server 注册一次，统一经一个 MCP URL 调用）、控制（拦截或要求审批的策略）、可见性（每次工具调用一条 trace） |
| 请求格式 | 接受 OpenAI Chat Completions、Anthropic Messages、OpenAI Responses；请求格式与提供商无关 | — |
| 接入方式 | 用 LangSmith API key 认证；LangChain chat model 和 Deep Agents 通过环境变量 `LANGSMITH_GATEWAY` 接入 | — |
| 可用范围 | beta | beta；Plus 和 Enterprise 套餐；Cloud 的 GCP US、GCP EU、GCP APAC、AWS US 区域（Azure US 不可用）；BYOC 和自托管要求 LangSmith v0.18 或更高 |

它们和 Agent Server 的关系可以这样看：

```text
你的 agent（跑在 Agent Server 上）
   │ 模型调用
   ▼
LLM Gateway ──► 各模型提供商
   │ 工具调用（MCP）
   ▼
Tool Gateway ──► 各 MCP server
```

Tool Gateway 处理一次工具调用的五步：识别调用方（用户、agent 或 profile）；命中拒绝策略就拦下；附上调用方为该服务器存的凭据，或请调用方先连接；命中审批策略就请调用方批准；转发给 MCP server，开了追踪就记一条 trace。

有了 Gateway，提供商 key 留在 LangSmith 里，各项策略作用于范围内每一次调用。fallback 触发或策略拦截时，trace 里能看到每次尝试和每次策略检查，违规还会进 LangSmith Engine 供分诊。

所以规划产品线时这么分：**部署和运行时选 Agent Server；模型侧的治理找 LLM Gateway；工具侧的治理找 Tool Gateway。** 前者是必需的运行底座，后两者是可选的治理层，而且还在 beta，细节以官方为准。

## 12. 自托管与生产加固要点

这一节按"上线前逐条过"来写。每条都来自官方页面的 NOTE、WARNING 或明确要求。

### 12.1 认证与信任边界

- **自托管默认没有认证。** 不写自定义认证就上线，等于把 API 裸露。照第 9 节加 `auth.path`。
- **Hybrid 的数据面流量走公网。** 数据面用 LangSmith API key 向控制面认证，传输是 HTTPS 加密的，但不支持 PrivateLink 或 Private Service Connect。可能还要放行一批出口 IP。
- **分布式追踪的头只在可信内部调用时采纳**，公网入口处在网关剥掉。
- **Webhook 限制目的地。** 用 `webhooks.url` 设域名白名单、强制 HTTPS、按需 `disable_loopback`；不用就 `disable_webhooks`。
- **用户凭据放 secret store**，不要进 graph state。

### 12.2 裁剪攻击面

用 `http.disable_*` 关掉用不到的端点组。比如前端只走流式对话，就可以关掉 `disable_mcp`、`disable_a2a`、`disable_ui`、`disable_webhooks`。关 `disable_meta` 时记得 `/ok` 仍然可用，探活不受影响。

`middleware_order` 默认是 `middleware_first`。如果你的中间件依赖已认证的用户信息，改 `auth_first`。自己加的路由默认是否认证要留意，需要时开 `enable_custom_route_auth`。

### 12.3 密钥与配置

- 生产的环境变量配在部署环境里，不写进 `langgraph.json`。敏感值设成 secret。
- webhook 请求头用 `${{ env.VAR }}` 模板引用环境变量。
- 日志里的请求头按需开，`excludes` 把 `authorization`、`x-api-key` 这类挡住。
- 用 `base_image` 或 `api_version` 钉住服务端版本，避免基础镜像悄悄漂移。`keep_pkg_tools` 默认会把 `pip`、`setuptools`、`wheel` 从最终镜像里卸载，需要时才保留。

### 12.4 数据层

- **PostgreSQL 无论如何都要有**，换 checkpoint 后端也换不掉它。
- 自定义实例用 `POSTGRES_URI_CUSTOM`、`REDIS_URI_CUSTOM`。多个部署可以共享一个实例，但规则很硬："The same database cannot be used for separate deployments"；Redis 是同一个库号不能给不同部署共用。Redis Cluster 只有 0 号库，要共享就换单机 Redis 加不同库号。
- 数据库不直连。Cloud 上数据库随部署删除才删除。
- 过期策略：Store 条目用 `store.ttl`；checkpoint 用 `checkpointer.ttl`；官方另有 TTL 配置专页。
- 数据库和 Redis 改用云负载身份认证，见 "Configure IAM authentication for data stores"；静态数据加密见 "Encryption at rest"（内置 AES 或自定义 handler）。

### 12.5 扩容

先把两种并发分清，这是调优的前提：

| 并发 | 含义 | 怎么扩 |
| --- | --- | --- |
| Request concurrency | 同时服务多少 API 请求 | 加 API server 副本，水平扩 |
| Run concurrency | 同时执行多少 run | 上限等于 queue worker 数乘 `N_JOBS_PER_WORKER` |

建 run 是一个很快的写请求：API server 持久化一条 pending run 就立刻返回，不等执行。run 槽位全忙时，多出来的 run 在队列里等。所以**调高 `N_JOBS_PER_WORKER` 或加 worker 只提升 run 吞吐，不改变能同时服务的请求数**。

`N_JOBS_PER_WORKER` 默认 10，怎么调看 agent 的性质：

| agent 类型 | 怎么调 |
| --- | --- |
| CPU 受限 | 10 大概率够；worker CPU 过高或 run 执行变慢就调低 |
| 内存受限，或 worker 接近内存上限 | 调低 |
| IO 受限 | 调高 |

它没有上限，但别乱调。worker 取任务是贪心的，会一口气把空余槽位全占上开始执行。官方提醒，突发流量下调得过高会导致 worker 负载不均、run 执行时间变长、worker 内存高企。

另外三件事：

- **代码里避免同步阻塞，优先异步。** 长时间的同步操作会阻塞事件循环，拉长请求和 run 的执行时间，甚至超时。`langgraph dev` 默认对同步阻塞报错，就是在帮你提前抓这个。
- **用 `/join` 而不是轮询**来等 run 结束。
- 需要拆分时配 `queue.enabled: true`，让 API 层和 worker 层各自扩。

### 12.6 独立服务器的部署

生产用 Kubernetes 加官方 Helm chart，官方说这是 "the recommended setup for production standalone server deployments"。Docker 和 Docker Compose 两种方式官方都注明只给本地开发和测试用。

Docker 方式：

```shell
docker run \
  --env-file .env \
  -p 8123:8000 \
  -e REDIS_URI="..." \
  -e DATABASE_URI="..." \
  -e LANGSMITH_API_KEY="..." \
  my-image
```

`my-image` 换成你用 `langgraph build` 构建出来的镜像名。Docker Compose 方式：

```yaml
volumes:
  langgraph-data:
    driver: local

services:
  langgraph-redis:
    image: redis:6
    healthcheck:
      test: redis-cli ping
      interval: 5s
      timeout: 1s
      retries: 5

  langgraph-postgres:
    image: postgres:16
    ports:
      - "5432:5432"
    environment:
      POSTGRES_DB: postgres
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    volumes:
      - langgraph-data:/var/lib/postgresql/data
    healthcheck:
      test: pg_isready -U postgres
      start_period: 10s
      timeout: 1s
      retries: 5
      interval: 5s

  langgraph-api:
    image: ${IMAGE_NAME}
    ports:
      - "8123:8000"
    depends_on:
      langgraph-redis:
        condition: service_healthy
      langgraph-postgres:
        condition: service_healthy
    env_file:
      - .env
    environment:
      REDIS_URI: redis://langgraph-redis:6379
      LANGSMITH_API_KEY: ${LANGSMITH_API_KEY}
      DATABASE_URI: postgres://postgres:postgres@langgraph-postgres:5432/postgres?sslmode=disable
```

同目录执行 `docker compose up`，服务起在 `8123` 端口。验证：

```shell
curl --request GET --url 0.0.0.0:8123/ok
# {"ok":true}
```

这份示例里的数据库口令是 `postgres`，只适合本机。上生产前换掉，并且记住任何时刻至少 1 个 queue worker 要在监听。

### 12.7 自托管排障的顺序

官方给的自托管诊断流程，开头几步：

1. **先看清部署了什么**：`kubectl get deployments`、`kubectl get pods`、`kubectl get services`、`kubectl get lgps`。`lgps` 资源在创建了 Agent Server 之后才会出现。注意 namespace，要么先切过去，要么用 `-n`，如 `kubectl get deployments -n langsmith`。
2. **开调试日志**：见 10.1。
3. **看日志**：`kubectl logs -f <pod_name>`，对照前面说的健康标志。

认识这几个组件，日志才知道往哪看：`langsmith-frontend`（控制面 UI）、`langsmith-host-backend`（控制面，接收前端请求并持久化部署请求）、`langsmith-listener`（数据面，轮询控制面看有哪些部署要增改删）、`langsmith-redis`（listener 的任务队列）、`langsmith-operator`（调和 `lgps` 资源对应的底层 Kubernetes 资源）。

## 13. 与 Claude Managed Agents、OpenAI Agents API 的对照

先说一个前提：它们不是互斥选项。官方部署总览页把 Claude Agent SDK 列为可以直接部署到 Agent Server 的框架之一。也就是说，用 Claude Agent SDK 写的 agent 可以把 Agent Server 当运行时。

怎么对照？我建议看下面这些维度，这些恰恰是"一个 agent 要变成服务"必须回答的问题。右列是 Agent Server 在本轮核实到的答案，另外两家的具体能力、命令和定价本章没有核实，**以各家官方为准**，长时任务和持久化的通用原理见 [长时任务与持久化](../agent开发/13-长时任务与持久化.md)。

| 维度 | 要问的问题 | Agent Server 的答案 |
| --- | --- | --- |
| 部署位置 | 能不能跑在自己的云或气隙环境 | Cloud、BYOC、Hybrid、自托管、独立服务器 |
| 持久化模型 | 状态怎么存，存在哪 | PostgreSQL 默认存全部；checkpoint 可换 MongoDB 或自定义 |
| 中断恢复 | worker 挂了从哪续 | 从最后一个 checkpoint 续跑，受 durability mode 影响写入频率 |
| 配置与代码分离 | 换模型、换提示词要不要重新部署 | assistants，带版本，回滚是切版本 |
| 并发输入 | 用户连发消息怎么办 | double texting 四种策略 |
| 流式 | 支持什么粒度 | 状态、更新、逐 token、自定义数据、全事件；线程流可断线续传 |
| 触发方式 | 除了用户请求还能怎么启动 | cron、webhook、MCP、A2A |
| 取消语义 | 取消之后数据还在不在 | interrupt 保留现场，rollback 彻底清除 |
| 多租户 | 资源怎么按用户隔离 | 认证加授权两级 handler；线程靠元数据过滤，store 靠 namespace 改写 |
| 扩容模型 | 哪一层按什么指标扩 | API 层看 CPU 和内存，worker 层看待跑 run 数 |

对照时我的建议是：先拿这十个问题去问另外两家的官方文档，能答清楚的再放进候选。答不清"中断恢复"和"多租户"这两条的，面向客户的生产场景要谨慎。

## 14. 踩坑

按"症状、原因、解法"整理，全部来自官方页面的提醒或由其机制直接推出。

1. **`langgraph dev` 提示缺依赖。** 原因：`dev` 需要 inmem 这个 extra，基础包不带。解法：`pip install -U "langgraph-cli[inmem]"`。
2. **CLI 在旧 Python 上不被支持。** 原因：CLI 目前只支持 Python 3.11 及以上。解法：换用 3.11 或更高的解释器。
3. **`langgraph up` 起不来，但 `langgraph dev` 正常。** 原因：`8123`、`5432`、`6379` 被占，或 Docker 没运行，或资源不够，或 VPN 和代理干扰容器网络。解法：`lsof` 查端口，`--port` 换端口，`docker ps` 确认 Docker；官方提醒，本地 `up` 失败不代表生产会失败。
4. **依赖在容器里装不上，本机却正常。** 原因：自 v0.3 起默认用 `uv pip`，少数依赖图或 `pyproject.toml` 结构它处理不了。解法：`langgraph.json` 里设 `"pip_installer": "pip"`，再 `langgraph up --recreate`。
5. **依赖找不到。** 原因：`dependencies` 里写了 `"requirements.txt"`。解法：写目录，根目录写 `"./"`。
6. **上线后发现 checkpointer 不是自己配的那个。** 原因：服务端会注入并接管 checkpointer 和 store。解法：图代码里不要配，去掉即可。
7. **部署失败。** 原因：本地就没跑通。官方原话，`langgraph dev` 跑不起来，部署也会失败。解法：先让 `langgraph dev` 通过。
8. **`langgraph deploy` 报参数不认识。** 原因：参数有新旧两套拼写，且 `deploy` 在 beta 期改动频繁。解法：`langgraph deploy --help` 看当前版本支持哪些，必要时升级 CLI。
9. **`langgraph deploy` 更新不了某个部署。** 原因：它只能更新自己建的部署，UI 和 GitHub 集成建的不行。解法：换一种更新方式，或用新的 `--name` 建。
10. **`--image-uri` 被拒绝。** 原因：传的是可变 tag。解法：带 digest，`@sha256:<digest>`。
11. **改了 `langgraph.json`，`langgraph dockerfile` 生成的镜像没变化。** 原因：生成的 Dockerfile 是配置的一次性翻译。解法：重新执行 `langgraph dockerfile`。
12. **用户第二条消息被拒绝或排队。** 原因：同一线程同时只能跑一个 run，受 double texting 策略约束。解法：按场景选 `multitask_strategy`；官方页面间对默认值说法不一，显式传。
13. **账单莫名上涨。** 原因：忘了删 cron job。解法：`client.crons.delete(...)`；另外 cron 按 UTC 解释，时间不对先查时区。
14. **无状态 cron 跑久了线程堆积。** 原因：`on_run_completed="keep"` 之后没人清。解法：保持默认的 `"delete"`，或配置 TTL。
15. **`langgraph dev` 一启动就报同步阻塞错误。** 原因：`dev` 默认对同步 I/O 阻塞操作报错。解法：把代码改成异步；只是临时验证才用 `--allow-blocking`。
16. **加入了后台 run 的流，前面的输出没有。** 原因：`join_stream` 的输出不缓冲。解法：需要完整输出就用线程流加 `Last-Event-ID`，或者结束后读线程状态。
17. **取消了 run，马上查状态还是 `running`。** 原因：取消是异步的。解法：`wait=True`，或 `client.runs.join(...)` 等取消完成。
18. **回滚之后 run 查不到了。** 原因：`rollback` 会删除 run 记录和它的 checkpoint。解法：想保留现场用默认的 `interrupt`。
19. **Studio 里资源全都 403。** 原因：自定义授权默认同样作用于 Studio。解法：handler 里用 `is_studio_user(ctx.user)` 区别处理。
20. **Store 隔离没生效，或者数据读不回来。** 原因：auth 层和应用层都加了用户前缀，双重限定。解法：只留一层；用了全局拒绝 handler 的，记得显式注册 `@auth.on.store`。
21. **配置 webhook 头之后服务起不来。** 原因：模板引用的环境变量不存在。解法：补上变量，注意默认只认 `LG_WEBHOOK_` 前缀。
22. **按文档调 webhook 端点返回 404。** 原因：官方 webhook 页的表格写的是 `/thread/...`，其它页面是 `/threads/...`。解法：以你的服务 `/docs` 里列出的实际路径为准。
23. **MCP 工具调用效果差。** 原因：把默认的 `MessagesState` 直接暴露给了 LLM，输入 schema 太宽泛。解法：给 agent 定义显式类型的输入输出 schema。
24. **自托管接口未授权就能访问。** 原因：自托管没有默认认证。解法：上线前配好 `auth.path`。
25. **换了一版代码，线上还在跑旧镜像。** 原因：部署时用的是可变 tag，Kubernetes 按 tag 缓存。解法：CI 里传 digest，用 `--image-uri`。
26. **多个部署共用一个数据库后行为异常。** 原因：同一个数据库、同一个 Redis 库号不能给不同部署共用。解法：按部署分库或分库号。

## 参考来源

以下均为 LangChain 官方文档（`docs.langchain.com`），核实日期 2026-11-24；版本以官方为准。

- Agent Server（运行时）：https://docs.langchain.com/langsmith/agent-server
- Agent Server 总览：https://docs.langchain.com/langsmith/agent-server-overview
- Application structure：https://docs.langchain.com/langsmith/application-structure
- LangGraph CLI（命令与配置文件参考）：https://docs.langchain.com/langsmith/cli
- Local development & testing：https://docs.langchain.com/langsmith/local-dev-testing
- LangSmith Studio：https://docs.langchain.com/langsmith/studio
- Deploy agents：https://docs.langchain.com/langsmith/deploy-overview
- Deploy to Cloud：https://docs.langchain.com/langsmith/deploy-to-cloud-overview
- Deploy on Cloud：https://docs.langchain.com/langsmith/deploy-to-cloud
- Cloud platform features：https://docs.langchain.com/langsmith/cloud-platform-features
- Deploy to self-hosted：https://docs.langchain.com/langsmith/deploy-to-self-hosted-overview
- Hybrid：https://docs.langchain.com/langsmith/hybrid
- Self-host standalone servers：https://docs.langchain.com/langsmith/deploy-standalone-server
- Deploy with control plane：https://docs.langchain.com/langsmith/deploy-with-control-plane
- Bring Your Own Cloud (BYOC)：https://docs.langchain.com/langsmith/byoc
- Set up LangSmith：https://docs.langchain.com/langsmith/platform-setup
- Self-hosted platform features：https://docs.langchain.com/langsmith/self-hosted-platform-features
- Configure Agent Server for scale：https://docs.langchain.com/langsmith/agent-server-scale
- Troubleshooting for self-hosted deployments：https://docs.langchain.com/langsmith/diagnostics-self-hosted
- Authentication & access control：https://docs.langchain.com/langsmith/auth
- Add custom authentication：https://docs.langchain.com/langsmith/custom-auth
- Isolate store data per user：https://docs.langchain.com/langsmith/store-auth
- Assistants：https://docs.langchain.com/langsmith/assistants
- Use threads：https://docs.langchain.com/langsmith/use-threads
- Runs：https://docs.langchain.com/langsmith/runs
- How to kick off background runs：https://docs.langchain.com/langsmith/background-run
- How to cancel a run：https://docs.langchain.com/langsmith/cancel-run
- Double texting：https://docs.langchain.com/langsmith/double-texting
- Streaming API：https://docs.langchain.com/langsmith/streaming
- Use cron jobs：https://docs.langchain.com/langsmith/cron-jobs
- Use webhooks：https://docs.langchain.com/langsmith/use-webhooks
- MCP endpoint in Agent Server：https://docs.langchain.com/langsmith/server-mcp
- Configure checkpointer backend：https://docs.langchain.com/langsmith/configure-checkpointer
- How to customize the Dockerfile：https://docs.langchain.com/langsmith/custom-docker
- Include HTTP headers in server logs：https://docs.langchain.com/langsmith/configurable-logs
- Distributed tracing with Agent Server：https://docs.langchain.com/langsmith/agent-server-distributed-tracing
- LLM Gateway：https://docs.langchain.com/langsmith/llm-gateway
- Tool Gateway：https://docs.langchain.com/langsmith/tool-gateway

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
