# OpenCode Server 与 API：TUI 背后那个服务端，拆开自己接

> 对照 OpenCode 官方文档 API 页（https://opencode.ai/docs/api）以及 Build 组的 Client、Effect SDK、Cloudflare、Plugin RPC、Effect plugin RPC 各页和 Web 页（链接见文末参考来源）核实，核实日期 **2026-11-24**；版本以官方为准。

> 2026-11-26 增补讲解；Event、RPC 两组路由按 API 页（`event.subscribe`、`rpc.call` 与相关 schema）补核，Effect 版 RPC 的代码按官方 Effect plugin RPC 页补回。

你在终端里敲的 TUI、浏览器里开的 Web UI、脚本里调的 HTTP API，背后是同一个 server：官方说 Web UI 由「the same server that powers the TUI」提供，默认开启，带密码保护。所以这一章讲的是把 OpenCode 的运行时从终端里解耦之后，你手上多了什么：一个能被脚本和 CI 驱动的会话引擎，一条只推实时事件的事件流，一套让插件对外暴露方法和事件的 RPC 机制。

先把预期钉住。API 页给自己的定性是「Experimental HttpApi surface for selected instance routes」：实验性，只覆盖选定的一部分路由，共 178 个操作、527 个 schema，底稿是一份 OpenAPI 3.1.0 文档（`/docs/openapi.json`）。字段级细节以那份文档为准。

## 1 全景

API 页按 tag 分 33 组，本文核实到内容的只有 Server、Location、Agent、Plugin、Session 五组，外加 Client 页和 Plugin RPC 页里出现过的事件与 RPC；其余分组只核实到存在，不猜字段。三个结构性事实：会话路由和插件路由整组标了实验性，别当稳定契约；Agent 和 Plugin 两组的多数路由带一个可选的查询参数 `location`（类型 object）；成功响应大量是裸 `object`，要精确字段去看 schema 或 OpenAPI 文档。

2026-11-26 补核了 Event、RPC 两组，各只有一个操作，分别放在第 6 节和第 11 节。

「实验性」三个字要变成你手上的动作，不然等于没看见。它意味着路由、字段、事件名都可能变。先做三件事：

- **记下 server 的版本。** `GET /api/info` 的响应类型 `ServerInfo` 有六个字段：`version`、`pid`、`hostname`、`urls`、`paths`、`capabilities`。客户端库的类型和方法又是从同一份契约生成的，所以升级 OpenCode 之后，先打一次 `/api/info` 对上版本，再跑你的脚本。
- **别把业务押在响应体的字段上。** 成功响应大量是裸 `object`，字段一变你的解析就断。更稳的做法是只认状态码，状态变化从事件流和会话日志里拿。
- **把调用收拢到一层。** 别在业务代码里散落几十个 `fetch`。`@opencode/client` 本身就是这一层；用裸 HTTP 时自己包一组薄函数，接口变了只改一处。

178 个操作不用全学，按调用方的疑问分组记就够：Server 组回答「你是谁、怎么连」，Location 组回答「在哪个目录干活」，Session 组是主战场，Event 和 RPC 两组负责「变了怎么知道」。其余分组用到时再查 API 页。

## 2 认证：密码、配对码、Bearer

服务器默认只监听 localhost，而且有密码，凭据不对一律 `401 UnauthorizedError`。凭据有四条来路：

- **服务器密码**：默认自动生成，`opencode serve` 启动时打印；环境变量 `OPENCODE_PASSWORD` 可固定它。其它 HTTP 客户端走 Basic auth，用户名永远是 `opencode`。
- **配对链接**：`opencode pair` 打印，一次性，5 分钟过期。
- **会话 cookie**：浏览器打开配对链接后写入，会话 30 天；改服务器密码则全部登出。
- **会话 token**：接受 JSON 的客户端兑换配对码时得到，当密码用。

下面这张表解决的问题是：调用方怎么从「知道服务器地址」走到「带着能用的凭据发请求」。`server.pair` 签发票据，`server.connect` 兑换票据，`server.info` 是不依赖任何业务对象的探活入口。

| 操作 ID | 方法与路径 | 作用 |
| --- | --- | --- |
| `server.pair` | `POST /api/pair` | 签发短时、一次性的配对码，用于 `/auth/connect/:code` 链接 |
| `server.connect` | `GET /auth/connect/{code}` | 兑换配对码：浏览器得到会话 cookie 并跳转到 Web 应用，接受 JSON 的请求得到会话 token |
| `server.info` | `GET /api/info` | 返回服务器身份、连接 URL、路径和就绪状态，适合做健康检查 |

```bash
curl -u opencode:a-long-secret http://127.0.0.1:4096/api/info
```

四条来路各管一类调用方，别混用：

- **脚本和 CI 用服务器密码。** 用户名固定是 `opencode`，只有密码能改，所以 `-u` 后面永远是 `opencode:` 加密码。本机调试时密码是自动生成、启动时打印的；CI 里要固定，给 server 进程设 `OPENCODE_PASSWORD`（见第 7 节）。
- **人用浏览器时走配对链接。** `POST /api/pair` 的响应类型 `PairingCode` 只有两个字段：`code` 和 `expires_in`。短时、一次性，是为了链接被转发到群里、留在终端滚动缓冲里时，损失被限制在五分钟和一次之内。
- **浏览器拿到的是 cookie。** 打开 `/auth/connect/{code}`，浏览器被写入会话 cookie 并跳转到 Web 应用。
- **程序拿到的是 token。** 同一个地址，请求声明接受 JSON，响应类型 `PairingSession` 里只有一个 `token` 字段，之后把它当密码用。

第一次对接按这个顺序走：

1. 先确认 server 在哪。`opencode service status` 打印当前地址，默认端口按平台不同，别背。
2. 用上面那条 `curl` 打 `/api/info`。返回 `200` 说明地址和密码都对；`401` 说明密码不对；连接被拒说明 server 没起来，或者没监听这个地址。
3. 把凭据换进程序客户端的 `headers`。官方示例是 `authorization` 放 `Bearer ${process.env.OPENCODE_TOKEN}`，token 从环境变量读，不写进代码。

这里有一条因果要记住：**改服务器密码等于所有人登出**。官方规定改了服务器密码，所有会话全部失效，包括 30 天的 cookie 会话。所以轮换密码是「设备丢了，把所有浏览器踢下线」的手段；只是想换掉自己这一台浏览器的登录，重新配对就行，别动密码。

程序客户端把凭据放进 `OpenCode.make` 的 `headers`，官方示例用的是 Bearer token。

## 3 Location：一个 server 管多个工作目录

Location 是 server 里按工作目录划出来的隔离单位，agent、插件这些路由都按 location 取，客户端建会话时要指明目录：

```ts
const session = await client.session.create({
  location: { directory: "/workspace" },
})
```

为什么要有这一层：一个 server 进程可以同时服务好几个项目目录，而 agent、插件这些是跟着目录的配置走的。在甲目录列出 agent 和在乙目录列出 agent 可能不是一份结果，所以这些路由都带一个可选的查询参数 `location`。schema 里位置引用 `Location.Ref` 只有 `directory`（必填）和 `workspaceID`（可选）两个字段；`GET /api/location` 返回的 `Location.PublicInfo` 是 `directory` 加 `project`。

不传 `location` 时，`location.get` 的说法是「解析请求的位置，没传就用服务器默认位置」。插件 RPC 那里官方写明了兜底顺序：先看基础 client 的 location headers，再看 server 的工作目录（见 11.3）。单项目使用可以一直不传；一个 server 服务多个目录时，每次调用都显式传，别去猜默认值落在哪。

Agent 组已核实的路由是 `GET /api/agent`、`GET /api/agent/{agentID}`；Plugin 组是 `GET /api/plugin`、`GET /api/plugin/gui`、`POST /api/plugin/check`、`POST /api/plugin/update`，其中 `plugin.gui` 读插件预构建的 CommonJS `./gui-experimental` bundle，`plugin.update` 并发更新包插件并通知活跃的 location 重载，任何一个失败整体失败。

下面这张表解决的问题是：怎么知道当前的请求落在哪个位置，以及改了配置之后怎么让所有位置生效。Location 组只有两个操作，一读一写：

| 操作 ID | 方法与路径 | 作用 |
| --- | --- | --- |
| `location.get` | `GET /api/location` | 解析请求的位置，没传就用服务器默认位置 |
| `location.reload` | `POST /api/location/reload` | 关闭并重建所有已加载的位置 |

`location.reload` 的副作用逐句读：待处理的权限请求和表单会被取消，正等你点「允许」的那一条重建后没了；正在跑的会话不中断，到下一个 step 边界换用新的服务；重建前先发 `location.shutdown` 事件，给客户端做恢复。

`location.reload` 的时间点逐个看，能读出官方为什么这么设计：

- **重建之前**发 `location.shutdown`。客户端收到它就知道这个位置上的东西要换一批，之前拿到的待处理状态不能再信。
- **重建当下**，待处理的权限请求和表单被取消。它们属于被关掉的旧服务。所以别在 agent 正等人点「允许」的时候 reload，那一条请求会没有下文；要 reload，先把手上的权限和表单答复完。
- **重建之后**，正在跑的会话不中断，到下一个 step 边界才换用新的服务。这是为了不让一次配置刷新把跑到一半的工具调用截断。

全部重建完成才返回 `204`，服务不可用时返回 `503`。它的用途是改了配置之后让所有位置生效，不用重启进程。

## 4 会话接口全表

这一节是查表用的：先知道有哪条路由，第 5 节再讲它们怎么配合。会话是 OpenCode 的工作单位，一次对话的消息、工具调用和花费都挂在它上面。schema 里 `Session.Info` 的字段能看出它管哪些事：`id`、`parentID`、`fork` 管树形关系，`projectID`、`subpath`、`location` 管在哪个项目，`agent`、`model` 管谁来干，`cost`、`tokens`、`time` 管花了多少，`outcome` 记结果是 `succeeded`、`failed` 还是 `interrupted`，另有 `title`、`metadata`、`permissions`、`revert`。下面的表按「建和删、喂活和干预、排队、读历史、旁路生成」的顺序排。

路径里的 `S` 代表 `/api/session/{sessionID}`，`E` 代表 `/api/experimental/session/{sessionID}`。多数写操作返回 `204` 无内容；`prompt`、`compact`、`fork`、`interrupt`、`generate` 等返回 `200`。

### 4.1 生命周期

这张表回答：会话怎么出生、怎么消失、怎么搬家。三个容易混的点先说清：

- `session.list` 和 `session.active` 不是一回事。前者按条件列出会话，能按目录、项目、是否归档、关键词过滤；后者返回的是本进程当前持有的前台会话，不在结果里的一律不活跃。想知道「现在有什么在跑」，用后者。
- `parentID` 把会话连成树。`create` 带 `parentID` 建的是挂在父会话位置上的子会话；`remove` 连子会话一起删，删之前想清楚。
- `import` 和 `export` 成对。`export` 导出完整的会话记录，可选 `sanitize`；`import` 接受更早版本导出的记录，冲突时返回 `409 ConflictError`。必须先父后子，因为带 `parentID` 时父会话要已经存在。

| 操作 ID | 方法与路径 | 作用 |
| --- | --- | --- |
| `session.list` | `GET /api/session` | 按请求顺序列会话，跨页保序，用 `cursor.next` 或 `cursor.previous` 翻页 |
| `session.create` | `POST /api/session` | 在请求的位置建会话；带 `parentID` 则建挂在父会话位置上的子会话 |
| `session.get` | `GET S` | 按 ID 取会话 |
| `session.update` | `PATCH S` | 更新可变属性 |
| `session.remove` | `DELETE S` | 删除会话，连同子会话 |
| `session.active` | `GET /api/session/active` | 列出本进程当前持有的前台会话；不在结果里的不活跃 |
| `session.fork` | `POST S/fork` | 复制某条消息之前的投影历史建子会话；不传 `before` 就复制全部 |
| `session.move` | `POST S/move` | 在指定的投递边界把会话挪到另一个项目目录 |
| `experimental.session.import` | `POST /api/experimental/session/import` | 导入会话记录；带 `parentID` 时父会话必须已存在 |
| `experimental.session.export` | `GET E/export` | 导出完整会话记录，`sanitize` 可选 |
| `experimental.session.stats` | `GET /api/experimental/session/stats` | 按时间范围汇总会话活动、用量和工具可靠性 |

`session.list` 的查询参数全是可选项：`limit`（string）、`order`（`"asc"` 或 `"desc"`）、`search`、`parentID`（`Session.ID` 或 `"null"`）、`archived`（`"true"` 或 `"false"`）、`directory`、`project`、`subpath`、`cursor`。`stats` 的参数 `from`、`to`、`timezone`、`project` 和 `tools`（`none`、`summary`、`detail`）也都可选。

`session.list` 的翻页靠 `cursor`。schema 对 `SessionsCursor` 的说明是「上一页响应里 `cursor.previous` 或 `cursor.next` 带回的不透明游标」；响应类型 `SessionsResponse` 是 `data`（`Session.Info` 数组）加 `cursor`。不透明就别解析、别自己拼，原样带回。带了坏的 cursor，返回的是 `400 InvalidCursorError`，不是普通的 `InvalidRequestError`。翻页期间别改过滤条件：`session.message.list` 明确要求每页带同样的 `type` 过滤，`session.list` 同理。

`stats` 的 `tools` 参数有三个取值，`none`、`summary`、`detail`，从名字看是不统计工具、只给汇总、给明细。先按 `summary` 试，不够再加细。

### 4.2 输入与执行控制

这张表回答：怎么把活交给会话，跑起来之后怎么干预。按用途分三类看：

- **喂输入**：`prompt` 是用户消息，`synthetic` 是程序代写的消息，两者都先持久化接收再调度执行；`skill` 是追加一条 skill 消息并恢复执行。
- **直接执行**：`command` 立即执行一个斜杠命令的回调，`shell` 在会话工作目录执行一条命令。inbox 里只有 user、synthetic、compaction、move 四类，这两个不进队列。
- **干预节奏**：`compact` 压缩，`interrupt` 中断，`background` 把前台阻塞的工具挪到后台，`switchAgent` 和 `switchModel` 换人、换模型。

| 操作 ID | 方法与路径 | 作用 |
| --- | --- | --- |
| `session.prompt` | `POST S/prompt` | 持久化接收一条会话输入并调度 agent 循环，除非 `resume` 为 false |
| `session.synthetic` | `POST S/synthetic` | 同上，写入的是合成消息 |
| `session.command` | `POST S/command` | 立即执行一个斜杠命令的回调 |
| `session.shell` | `POST S/shell` | 在会话工作目录执行一条 shell 命令，前后发 `shell.started`、`shell.ended` 事件 |
| `session.compact` | `POST S/compact` | 持久化接收一次压缩请求；默认走 steering，在下一个 step 边界执行，不排在队列里的 prompt 后面 |
| `session.interrupt` | `POST S/interrupt` | 中断本进程持有的执行，空闲时是空操作；`resume=true` 时接着跑待处理的 steering 输入和控制项，排队的 prompt 继续等 |
| `session.background` | `POST S/background` | 把前台正在跑的、可后台化的工具挪到后台观察；空闲时是空操作 |
| `experimental.session.skill` | `POST E/skill` | 追加一条 skill 消息并恢复执行，为会话激活 skill |
| `experimental.session.wait` | `POST E/wait` | 等会话的 agent 循环进入空闲 |
| `session.switchAgent` | `POST S/agent` | 切换后续 provider 轮次使用的 agent |
| `session.switchModel` | `POST S/model` | 切换后续 provider 轮次使用的模型 |

`session.shell` 有一个细节必须先知道，否则你会以为接口坏了。它返回 `204` 无内容，输出不在响应里。官方的说法是执行前发 `shell.started` 事件，执行后发带合并输出的 `shell.ended` 事件。所以拿输出只有一条路：**先订阅事件流，再调 `shell`**。顺序反了，事件在你订阅之前就发完了，而事件流不回放。

`interrupt` 的返回类型 `SessionInterruptResponse` 只有一个布尔字段 `interrupted`：确实中断了正在跑的执行返回 true，会话本来就空闲返回 false。写重试或清理逻辑时用它区分「是我打断的」和「它自己早就结束了」。查询参数 `resume` 设为 `true` 时，待处理的 steering 输入和控制项（手动压缩、move）接着跑，排队里的 prompt 继续等。

`compact` 和 `prompt` 都可能返回 `409 ConflictError`。收到它说明状态冲突，先用 `E/wait` 等会话空闲再发，别连着重试。

### 4.3 队列：inbox

这张表回答：排着队还没执行的活，能不能看、能不能改。能。`prompt` 默认是排队投递，排队的每一项在 inbox 里都有一条记录，按入队顺序列出，共 user、synthetic、compaction、move 四类。

一个典型场景：一个长任务在跑，你连发了三条补充，发到一半发现第二条说错了。

1. `GET S/inbox`，列出还没投递的项。
2. 找到说错的那条，`DELETE S/inbox/{inboxID}`。对已经不可用的项这是空操作，不报错。
3. 第三条如果其实是「马上改方向」而不是「排着等」，用 `PATCH S/inbox/{inboxID}` 把它的投递模式改成 steering。官方的说法是 steering 会唤醒会话执行，它就不排在队列后面了。

| 操作 ID | 方法与路径 | 作用 |
| --- | --- | --- |
| `session.inbox.list` | `GET S/inbox` | 列出已入队、尚未投递的工作项，按入队顺序；含 user、synthetic、compaction、move 四类 |
| `session.inbox.update` | `PATCH S/inbox/{inboxID}` | 改一个待投递项的投递模式；改成 steering 会唤醒会话执行 |
| `session.inbox.cancel` | `DELETE S/inbox/{inboxID}` | 取消一个还没投递的项；对不可用的项是空操作 |

`inboxID` 的类型是 `Session.Message.ID`，入队项和消息共用一套标识。

### 4.4 上下文、历史与回退

这张表回答：同一个会话的历史有几种看法，分别拿来干什么。

- `S/context` 是**模型此刻看到的**，即上次压缩之后的全部消息。想知道模型「还记得什么」看它，不是看完整历史。
- `S/message/{messageID}` 是**投影后的单条消息**，投影是把底层事件整理成消息视图的结果。
- `S/diff` 是**文件层面的变化**，按 turn 切。
- `revert` 三件套把文件改动退回某个边界：先 `stage` 暂存，可选同时应用它的文件改动，再 `commit` 提交或者 `clear` 放弃。拆成两步是为了让你先看一眼再决定。
- `E/log` 是**事件层面的流水**，持久化，可以补读。
- `instructions/entries` 是挂在会话上的持久指令，由 API 管理。

| 操作 ID | 方法与路径 | 作用 |
| --- | --- | --- |
| `session.context` | `GET S/context` | 取当前生效的上下文消息：上次压缩之后的全部消息 |
| （单条消息读取） | `GET S/message/{messageID}` | 取一条属于该会话的投影消息 |
| `session.diff` | `GET S/diff` | 返回一个 turn 改动过的文件的逐文件结构化 diff |
| `session.revert.stage` | `POST S/revert/stage` | 暂存或移动一个可回退的会话边界，可选同时应用它的文件改动 |
| `session.revert.clear` | `DELETE S/revert` | 清掉暂存的回退 |
| `session.revert.commit` | `POST S/revert/commit` | 提交暂存的回退 |
| `experimental.session.log` | `GET E/log` | 读持久化的会话事件日志：从某个排他的聚合序号之后读起，`follow=true` 时继续推实时事件 |
| `experimental.session.instructions.entry.list` | `GET E/instructions/entries` | 列出挂在会话上的、由 API 管理的指令条目 |
| `experimental.session.instructions.entry.put` | `PUT E/instructions/entries/{key}` | 新增或替换一条持久的指令条目；变更在下一个 step 边界告知模型 |
| `experimental.session.instructions.entry.remove` | `DELETE E/instructions/entries/{key}` | 删除一条指令条目；同样在下一个 step 边界告知模型 |

`session.diff` 的查询参数 `from`、`to`（`Session.Message.ID`）和 `context` 都可选。一个 turn 从「会话上次空闲之后的第一个 prompt」起到下一个空闲标记止，所以会话忙碌时 steering 进来的 prompt 算同一个 turn；比较的是范围首尾两份记录快照；跨越位置变更的范围会被拒绝。`session.log` 的参数是 `after`（排他的聚合序号）和 `follow`。

`session.diff` 另有三条规则，上面那段没有展开。`to` 可以把范围延到更晚的 turn；活动会话里还有一步在跑的话，这一步直接和工作区里的实际文件比；会话里一个空闲标记都没有时，一个 prompt 的 turn 一直延到下一条用户消息。

指令条目适合放整段会话都要遵守的约束，比如「改动只许落在某个子目录」，而不是一次性的话。三个要点：

- 键名只能用小写字母、数字和 `.`、`_`、`-`，这是 schema 对 `InstructionEntry.Key` 的规定。按命名空间起名，如 `team.scope`，免得和别的条目撞。
- 值是一个 JSON 值，太大会被拒：`413 InstructionEntryValueTooLargeError`，响应里带 `actualBytes` 和 `maxBytes`，照着砍。
- 增、删、改都不立刻生效，变更在下一个 step 边界告知模型。所以 `PUT` 返回 `204` 之后，模型这一步仍按旧指令在跑。这是设计，不是延迟。

补核了几条和读消息、等答复相邻的路由，放在同一张表里，第 5 节的示例会用到：

| 操作 ID | 方法与路径 | 作用 |
| --- | --- | --- |
| `session.message.list` | `GET S/message` | 列出投影消息，可按 `type` 过滤；跨页保序，每页带同样的 `type` 过滤 |
| `session.permission.list` | `GET S/permission` | 列出该会话持有的待处理权限请求 |
| `session.permission.reply` | `POST S/permission/{requestID}/reply` | 答复一个待处理的权限请求，返回 `204` |
| `session.form.list` | `GET S/form` | 列出该会话的待处理表单 |
| `session.form.reply` | `POST S/form/{formID}/reply` | 提交对一张待处理表单的回答，返回 `204` |
| `session.form.cancel` | `DELETE S/form/{formID}` | 取消一张待处理表单，可用查询参数 `message` 说明原因 |
| `session.environment` | `PUT S/environment` | 替换该会话本地 shell 命令使用的进程环境变量 |
| `session.view` | `POST S/view` | 把查看者观察到的那次空闲转换标记为已查看 |

`session.message.list` 的 `type` 取值是 `agent-switched`、`model-switched`、`location-switched`、`user`、`synthetic`、`system`、`skill`、`shell`、`assistant`、`compaction`、`idle`，响应类型 `SessionMessagesResponse` 带 `info` 和 `messages`。权限请求的类型 `Permission.Request` 有 `id`、`sessionID`、`action`、`resources`、`message` 等字段；答复 `Permission.Reply` 只有三个值：`once`、`always`、`reject`。表单的字段有字符串、数字、整数、布尔、多选和外部字段六种；回答不合法返回 `400 FormInvalidAnswerError`，表单已经处理过再操作返回 `409 FormAlreadySettledError`。

### 4.5 不落历史的生成

这一组只有一个操作，解决的是「问一句，但别让它进历史」：

| 操作 ID | 方法与路径 | 作用 |
| --- | --- | --- |
| `session.generate` | `POST S/generate` | 基于当前会话上下文生成一段临时文本，不改会话历史；但 token 和成本计入会话总量 |

基于现有上下文回答一个旁路问题用它，别往会话里塞 prompt：塞进去的会成为历史的一部分，下次压缩前一直占着窗口。

### 4.6 错误码

`404` 按对象区分，有 `SessionNotFoundError`、`MessageNotFoundError`、`LocationNotFoundError`、`CommandNotFoundError` 等；状态冲突返回 `409 ConflictError`，回退三件套在会话忙时返回 `SessionBusyError`；服务暂不可用返回 `503 ServiceUnavailableError`。

把状态码翻译成脚本里的分支：

| 状态码 | 错误类型 | 通常意味着 | 脚本该怎么办 |
| --- | --- | --- | --- |
| `400` | `InvalidRequestError`，翻页时是 `InvalidCursorError` | 请求体或参数不合法 | 改请求，别重试 |
| `401` | `UnauthorizedError` | 凭据缺失或不对 | 检查密码或 token |
| `404` | `SessionNotFoundError`、`MessageNotFoundError`、`LocationNotFoundError`、`CommandNotFoundError` 等 | 对象不存在，或位置不对 | 先核对 ID 和 `location` |
| `409` | `ConflictError`、`SessionBusyError`、`FormAlreadySettledError` | 状态冲突：会话正忙、表单已处理等 | 等空闲再试，或改用 steering |
| `413` | `InstructionEntryValueTooLargeError` | 指令条目的值过大 | 按 `maxBytes` 砍 |
| `500` | `UnknownError`、`CommandExecutionError`、`RpcInternalError` | server 侧出错 | 可以带退避重试，并记下响应 |
| `503` | `ServiceUnavailableError` | 依赖的服务暂不可用 | 稍后重试 |

两个提醒。第一，`404` 不一定是「ID 写错了」，位置不对也是 `404`，多目录场景下先怀疑 `location`。第二，只有 `500` 和 `503` 值得重试；`400`、`404`、`413` 重试多少次结果都一样。

## 5 机制：先落盘，再调度

会话接口的描述里反复出现「durably admit」，持久化接收。拆成三步：

1. **先落盘。** `prompt`、`synthetic`、`compact` 都先把工作项写进会话的 inbox，写完请求就可以返回。连接断了、客户端崩了，工作项还在。
2. **再调度。** 落盘之后才安排 agent 循环执行。`resume` 为 false 时只入队、不调度。
3. **在 step 边界生效。** 压缩、指令条目的增删改、`location.reload` 之后换新服务，都发生在两个 step 之间，不会插进模型正在跑的工具调用。

由此推出四条判断：

- 别用「POST 返回了」判断「做完了」。`prompt` 返回 `200` 只说明输入被接收，等结束用 `E/wait` 或订阅事件流。
- 急事走 steering。默认投递是排队，排在已有 prompt 后面。
- 中断不等于丢弃。`interrupt` 配 `resume=true` 时待处理的 steering 输入和控制项接着跑，排队的 prompt 仍然停着。
- 会话是树。`fork` 和带 `parentID` 的 `create` 产生子会话，`remove` 连子会话一起删，`import` 必须先父后子。

### 5.1 走一遍：用接口跑完一次会话

把上面的规则串起来。目标：让 agent 在 `/workspace` 里审一遍当前改动，全程不碰 TUI。路径简写同第 4 节。

1. **探活。** `GET /api/info`，确认 `version` 和地址。连不上就回第 7 节把 server 起起来。
2. **建会话。** `POST /api/session`，请求体带 `location: { directory: "/workspace" }`，记下返回的会话 ID。位置在建会话时就定了，后面每一条 `S/...` 都用这个 ID。
3. **先订阅，再发活。** 用 `client.event.subscribe` 按 `types` 过滤出这一趟关心的事件：

   ```ts
   for await (const event of client.event.subscribe({
     types: ["session.step.started", "session.tool.called", "permission.asked", "session.idle"],
   })) {
     // event.type 是上面四种之一，或者 "server.connected"
   }
   ```

   顺序不能反。事件流只有实时、不回放，先 `prompt` 再订阅，开头几步就漏了。
4. **发消息。** `POST S/prompt`，请求体带 `text`。返回 `200` 只说明输入被持久化接收并调度了。
5. **处理两件会卡住的事。** agent 要改文件或跑命令时，权限规则可能要求人点头。事件流里出现 `permission.asked`，就用 `GET S/permission` 列出待处理请求，用 `POST S/permission/{requestID}/reply` 答复，`once`、`always`、`reject` 三选一。不答复，会话就停在这一步等人。表单同理：`form.created` 之后，用 `GET S/form` 查看、`POST S/form/{formID}/reply` 提交。
6. **等结束。** 省事的办法是 `POST E/wait`，会话的 agent 循环空闲才返回，返回 `204`。自己管连接的，盯第 3 步的订阅，看到 `session.idle`。
7. **读结果。** 回答本身看 `GET S/message`，按 `type: "assistant"` 过滤；改了哪些文件看 `GET S/diff`；想知道模型最后记得多少，看 `GET S/context`。
8. **断线了。** 重新订阅，会先收到 `server.connected`。然后 `GET /api/session/active` 看会话还在不在跑，再 `GET E/log?after=<你记下的最后一个序号>` 把断线期间的事件补回来。

走到第 5 步就能体会「先落盘，再调度」的好处：连接断了、脚本退了，工作项还在 inbox 里，`GET S/inbox` 看得到，会话照常往下跑。你的客户端只是一个可以随时离开、随时回来的观察者。

## 6 事件流：一条连接，只给实时

`@opencode/client` 把流式端点包装成异步可迭代对象。只关心某几类事件就传 `types`，类型跟着收窄；`server.connected` 永远会送过来，让你知道何时该重新同步：

```ts
for await (const event of client.event.subscribe({ types: ["config.updated"] })) {
  // event.type is "config.updated" | "server.connected"
}
```

订阅前先看六条规则，每一条都会在你写第一个消费者时遇上：

| 规则 | 对你的影响 |
| --- | --- |
| 惰性建连：开始消费才建事件连接 | 不消费就不占连接 |
| 每个 client 一条共享连接，原生订阅和 RPC 订阅共用 | 中断一个迭代器只结束它自己；最后一个订阅者离开才关连接 |
| 共享源要等所有活跃订阅者接收每个事件 | 先把事件放进缓冲区，再做慢活 |
| live-only，不回放，不自动重连 | 断线期间的事件拿不回来；源失败后要重新订阅 |
| 晚加入的原生订阅者只收到当前的 `server.connected` | 收到它就去对账 |
| 事件订阅只接受本地取消，用基础 client 的 headers | 不能给单个订阅单独传 headers |

全局事件流不回放，会话自己却有持久化日志可以补：`E/log` 从 `after` 之后读起，`follow=true` 时接着推。重连后先重新订阅，再按最后读到的序号把会话维度漏掉的事件捞回来。先记住常用的事件名：`server.connected`、`config.updated`、`shell.started`、`shell.ended`、`location.shutdown`；`types` 参数列出的全部 99 个事件名，按家族整理的清单见本节后面（2026-11-26 对照 API 页补全）。

Event 分组只有一个操作：

| 操作 ID | 方法与路径 | 作用 |
| --- | --- | --- |
| `event.subscribe` | `GET /api/event` | 订阅所有 server 位置上的原生事件和插件 RPC 事件；查询参数 `types` 可选，只收某几类 |

官方对这条路由的说明里有两个词要记住：volatile（易失）和 overflow（溢出）。订阅是易失的，消费太慢的订阅者会溢出并使流失败，断线期间的事件就丢了。这是上表「先把事件放进缓冲区，再做慢活」那条规则的来源：共享源要等每个活跃订阅者接收每一个事件，你在循环里直接做慢活，拖的是整条连接，拖到最后它失败。

还有一点容易误解：`types` 的过滤发生在客户端内部、共享连接上。线路上跑的仍然是全部事件，过滤省的是你这一侧的处理量。

`types` 参数把全部原生事件名列了出来，共 99 个，其中 `session.*` 占 54 个。按家族整理如下，省得你在一个几百词的枚举里找：

| 家族 | 事件名 |
| --- | --- |
| 会话身份（10） | `session.created`、`session.deleted`、`session.forked`、`session.moved`、`session.renamed`、`session.archived`、`session.unarchived`、`session.metadata.updated`、`session.viewed`、`session.permissions` |
| 会话选择（2） | `session.agent.selected`、`session.model.selected` |
| 队列（4） | `session.inbox.enqueued`、`session.inbox.delivered`、`session.inbox.cancelled`、`session.inbox.delivery.changed` |
| 执行状态（6） | `session.execution.started`、`session.execution.succeeded`、`session.execution.failed`、`session.execution.interrupted`、`session.status`、`session.idle` |
| 步（6） | `session.step.started`、`session.step.first-token`、`session.step.streamed`、`session.step.ended`、`session.step.failed`、`session.retry.scheduled` |
| 文本与推理（6） | `session.text.started`、`session.text.delta`、`session.text.ended`、`session.reasoning.started`、`session.reasoning.delta`、`session.reasoning.ended` |
| 工具（7） | `session.tool.input.started`、`session.tool.input.delta`、`session.tool.input.ended`、`session.tool.called`、`session.tool.progress`、`session.tool.success`、`session.tool.failed` |
| 压缩（4） | `session.compaction.started`、`session.compaction.delta`、`session.compaction.ended`、`session.compaction.failed` |
| 回退（3） | `session.revert.staged`、`session.revert.cleared`、`session.revert.committed` |
| 其它会话事件（6） | `session.shell.started`、`session.shell.ended`、`session.synthetic`、`session.skill.activated`、`session.instructions.updated`、`session.usage.updated` |
| 需要人答复（5） | `permission.asked`、`permission.replied`、`form.created`、`form.replied`、`form.cancelled` |
| 目录与文件（5） | `filesystem.changed`、`reference.updated`、`project.updated`、`worktree.updated`、`worktree.resolved` |
| 配置与位置（2） | `config.updated`、`location.shutdown` |
| 模型与凭据（6） | `models-dev.refreshed`、`provider.updated`、`model.updated`、`credential.updated`、`credential.switched`、`integration.updated` |
| agent 与扩展（7） | `agent.updated`、`plugin.updated`、`skill.updated`、`command.updated`、`mcp.status.changed`、`mcp.resources.changed`、`experimental.mcp.event` |
| 终端进程（10） | `pty.created`、`pty.updated`、`pty.exited`、`pty.deleted`、`persistent-pty.added`、`persistent-pty.removed`、`persistent-pty.updated`、`shell.created`、`shell.exited`、`shell.deleted` |
| 搜索、产物与安装（6） | `websearch.updated`、`artifact.updated`、`experimental.job.updated`、`vcs.branch.updated`、`installation.updated`、`installation.update-available` |
| TUI（4） | `tui.prompt.append`、`tui.command.execute`、`tui.toast.show`、`tui.session.select` |

不同客户端各取所需，不必全订。做界面的订「文本与推理」「工具」「步」，用来流式渲染和显示进度；做自动化编排的订「执行状态」「需要人答复」，前者决定什么时候可以发下一条，后者决定什么时候要把人拉进来。`session.shell` 的输出要从 `session.shell.ended` 里拿，第 4.2 节说过。

再对照 schema 里持久化会话日志的条目清单 `Session.Event.Durable`，共 48 个。流里有、日志里没有的是八个：逐段增量的 `session.text.delta`、`session.reasoning.delta`、`session.tool.input.delta`、`session.compaction.delta`，工具进度 `session.tool.progress`，以及 `session.usage.updated`、`session.status`、`session.idle`。日志里多出两个：`session.usage.recorded` 和 `session.message.content.updated`。所以断线补读能补回「哪一步开始、调了哪个工具、成功还是失败、用量记了多少」，补不回 token 级的增量。增量本来就是流给前端渲染的，丢了就从消息接口重拉一次最终文本。

日志条目的类型 `SessionLogItem` 是 `Session.Event.Durable` 或 `EventLog.Synced`。后者是个标记，schema 的说明是：读操作追上它当时记下的水位时发一次，到此序号为止的事件读者已经全部拿到。带 `follow=true` 读日志时，看到 `log.synced` 就知道历史补完了，后面都是实时事件。

事件的信封类型是 `V2Event`：RPC 事件带 `id`、`created`、`metadata`、`type`、`location`、`data`；`server.connected` 的 `type` 固定为 `"server.connected"`，`location` 可以为空。

## 7 自托管与访问方式

server 有两种跑法。默认是共享后台服务：只监听 localhost，端口随平台（macOS、Linux、WSL 是 `49374`，Windows 是 `28894`，因为 Windows 从 49152 起保留了一段端口，WSL 的镜像网络又保留了另一段），改配置用 `opencode service set`。另一种是 `opencode serve`，在前台跑同一个 server，自己定 `--hostname`、`--port`，适合共享或常驻主机、放进 systemd 或 Docker、要一个专用 server 的场景。

```bash
opencode service status                 # 打印当前地址，别背端口号
opencode pair                           # 本机：一次性链接，5 分钟过期
ssh -L 49374:127.0.0.1:49374 my-server  # SSH：server 只听 localhost 时转发端口
opencode pair --remote                  # 公网：经 OpenTunnel 的远程地址配对
```

`--remote` 第一次开启会先征求同意：这会把 server 暴露到互联网，流量端到端加密，访问需要服务器密码。非交互终端里不传 `--yes` 它直接失败；同意过一次后，即使用 `opencode service set remote false` 关过远程访问，再跑也不再询问。

四种访问方式对应四种网络位置，选之前先问一句：客户端和 server 之间隔着什么。

- **同一台机器**：什么都不用配，`opencode pair` 打印链接。
- **隔着 SSH**：server 仍然只听 localhost，用 `ssh -L` 把端口转到本机，再在本机打开链接。服务器上不用为 OpenCode 另开端口。
- **隔着公网**：`opencode pair --remote` 经 OpenTunnel 配对，流量端到端加密，访问要服务器密码。
- **自己管进程**：`opencode serve --hostname … --port …` 在前台跑，想听哪个网卡自己定。

默认只听 localhost 不是偷懒。这个 server 能读写你工作目录里的文件、能执行命令，把它直接暴露出去等于把 shell 暴露出去。所以公网访问走加密隧道；把 `hostname` 设成 `0.0.0.0`，是你主动放弃了这层保护。

下面这张表解决的问题是：后台 server 的监听地址、端口、密码、跨域和进程环境变量在哪里改。答案是同一个命令 `opencode service set <键> <值>`。

| `opencode service set` 的键 | 示例 | 作用 |
| --- | --- | --- |
| `hostname` | `0.0.0.0` | 监听所有网卡 |
| `port` | `49374` | 用固定端口 |
| `password` | `"a-long-secret"` | 替换自动生成的密码 |
| `cors` | `https://app.example.com,https://other.example.com` | 允许从别的源加载的 Web 客户端 |
| `env` | `OPENCODE_LOG_LEVEL DEBUG` | 给 server 进程传环境变量 |

**改任何一项都会停掉后台 server**，要让新配置生效必须再跑 `opencode service start`。

原因很直接：这些是 server 进程的启动参数，改了只有重启才生效。官方只替你做了「停掉」这一步，「启动」留给你自己跑。

独立进程用 `OPENCODE_PASSWORD` 固定密码，客户端用 `opencode --server <url>` 连，同一个变量把密码交给客户端。把 `hostname` 设成 `0.0.0.0` 之前想清楚：之后挡在外面的只剩密码和一次性配对链接。

`opencode serve` 什么时候用，官方给了四种情况，翻成判断句：

- OpenCode 要跑在共享的、常驻的或远程的主机上，客户端用 `opencode --server <url>` 连过来。
- 要为单个进程自己控制 hostname、port 和 CORS 来源。
- 要跑在 systemd、Docker 这类监管器下面，它们要的是一个前台进程。
- 要一个专用的 server，不用共享的后台服务。

客户端用 `--server` 连过去之后，密码同样从 `OPENCODE_PASSWORD` 读。于是 CI 里只要两样东西：地址和这把密码。

## 8 客户端：`@opencode/client`

应用通过网络连一个 OpenCode server 时用它，类型和方法由与 API 页相同的契约生成。`bun add @opencode/client` 之后，一个最小闭环是建会话、发消息：

```ts
import { OpenCode } from "@opencode/client"

const client = OpenCode.make({
  baseUrl: "http://localhost:4096",
})

const session = await client.session.create({
  location: { directory: "/workspace" },
})

await client.session.prompt({
  sessionID: session.id,
  text: "Review the current changes",
})
```

请求选项的位置是统一约定：默认凭据、应用级 header 和自定义 `fetch` 放进 `OpenCode.make`；`AbortSignal` 或单次请求的 headers 作为每个操作的最后一个参数，如 `client.session.list(undefined, { signal: AbortSignal.timeout(10_000) })`。事件订阅是例外，见第 6 节。

主入口是浏览器兼容的，不管本机进程。Node 应用想「没有 server 就拉一个」，从子路径 `@opencode/client/service` 导入 `Service`：

```ts
const endpoint = await Service.ensure()
const client = OpenCode.make({
  baseUrl: endpoint.url,
  headers: Service.headers(endpoint),
})
```

下面这张表解决的问题是：不想自己管 server 进程时，谁负责找到它、起它、停它。四个方法的分工如下：

| 方法 | 作用 |
| --- | --- |
| `Service.discover()` | 返回一个健康的、已注册的端点，不启动进程 |
| `Service.ensure()` | 返回一个兼容的服务，需要时才启动 |
| `Service.stop()` | 停掉那个确切的、已注册的服务实例 |
| `Service.headers(endpoint)` | 生成客户端要用的认证 headers |

`Service.ensure()` 可选 `file`（注册文件路径）、`version`（精确值或兼容性谓词）、`command`、`onStart` 四项，全不传就用标准注册路径和 `opencode serve --service` 命令。

四个选项各有用处，官方的完整示例：

```ts
const endpoint = await Service.ensure({
  file: "/var/run/opencode/service.json",
  version: (version) => version.startsWith("2."),
  command: ["opencode", "serve", "--service"],
  onStart(reason, previousVersion) {
    console.log(reason, previousVersion)
  },
})
```

- `file`：注册文件的路径，已注册的服务从这里找。
- `version`：接受精确值，也接受一个谓词。已注册的服务版本不满足，就不算兼容，`ensure()` 会另起一个。API 是实验性的，客户端和 server 之间最好有这层校验。
- `command`：用什么命令拉起服务。
- `onStart`：服务被启动时回调，参数是原因和上一个版本。

`ensure()` 和 `discover()` 的区别只在一处：前者返回一个兼容的服务，没有就启动；后者只返回一个健康的、已注册的端点，不启动进程。想「有就用，没有也别替我起」用 `discover()`。`stop()` 停的是那个确切的、已注册的服务实例，不是把机器上所有 opencode 进程都杀掉。

## 9 服务端嵌入：`@opencode/sdk/effect`

前面都是「连到一个已有的 server」。反过来把 server 嵌进自己的进程，用 `@opencode/sdk`（`bun add @opencode/sdk effect@4.0.1`）。本文核实到它的两个入口，先讲 Effect 版：`@opencode/sdk/effect` 是 Effect 原生的嵌入式 SDK，操作返回带类型的 Effect 和 Stream，关闭所属的 Scope 时 router、Location 服务、fiber 和插件注册一并释放。

```ts
const program = Effect.scoped(
  Effect.gen(function* () {
    const opencode = yield* OpenCode.create()
    const session = yield* opencode.sessions.create({
      location: Location.Ref.make({ directory: AbsolutePath.make("/workspace") }),
    })
    yield* opencode.sessions.prompt({
      sessionID: session.id,
      text: "Review the current changes",
    })
    return session
  }),
)
```

三个细节：host 必须建在 `Effect.scoped` 里；路径要过 `AbsolutePath.make`，再用 `Location.Ref.make` 包成位置引用；方法按 API 分组命名，`sessions` 是别名。事件流是 Effect 的 `Stream`，用 `Effect.forkScoped` 放到后台跑；定制行为靠 `@opencode/plugin/effect` 的 `Plugin.define`，用 `opencode.plugin(plugin)` 挂上去。其余入口和用法以官方 Build 文档为准。

事件订阅的官方示例，消费者 fork 进 host 的 Scope，Scope 关闭时它跟着停：

```ts
import { Effect, Stream } from "effect"

yield* opencode.events.subscribe().pipe(
  Stream.runForEach((event) => Effect.logInfo("OpenCode event", { type: event.type })),
  Effect.forkScoped,
)
```

定制行为是在 host 上挂插件。下面的官方示例改了 `build` agent 的描述：

```ts
import { Plugin } from "@opencode/plugin/effect"
import { Effect } from "effect"

const plugin = Plugin.define({
  id: "customize-agent",
  effect: (ctx) =>
    Effect.gen(function* () {
      const agent = ctx.agent
      yield* agent.transform((agents) => {
        agents.update("build", (agent) => {
          agent.description = "Builds features and fixes bugs for our team"
        })
      })
    }),
})

yield* opencode.plugin(plugin)
```

如果嵌入式 host 在你的应用里是一个长期服务，用 `OpenCode.layer()` 把它做成 Layer，业务代码只依赖 `OpenCode.Service`：

```ts
import { OpenCode } from "@opencode/sdk/effect"
import { Effect } from "effect"

const program = Effect.gen(function* () {
  const opencode = yield* OpenCode.Service
  return yield* opencode.server.info()
})

const health = await Effect.runPromise(program.pipe(Effect.provide(OpenCode.layer())))
```

嵌入式 host 和 `@opencode/client/effect` 用的是同一套 schema 值、声明的错误、请求选项和 Stream，所以在两者之间搬家，调用代码基本不用动。插件的钩子和转换见 [Plugin](./10-Plugin.md)。

## 10 Cloudflare 部署：`@opencode/sdk/workerd`

同一个包换一个入口（`@opencode/sdk/workerd`），就能跑在 Cloudflare Durable Object 里。这个 profile 用 Durable Object 自带的 SQLite 存储持久化事件，被驱逐后能恢复，并替换掉 workerd 里拿不到的本地文件系统和进程服务：

```ts
export class OpenCodeDO {
  private readonly opencode: Promise<OpenCodeWorkerd.Interface>

  constructor(state: DurableObjectState) {
    this.opencode = state.blockConcurrencyWhile(() =>
      OpenCodeWorkerd.create({
        storage: state.storage,
        config: { default_agent: "build" },
        plugins: [myPlugin],
      }),
    )
  }

  async fetch() {
    const opencode = await this.opencode
    return Response.json(await opencode.server.info())
  }
}
```

`wrangler.jsonc` 里按官方示例加上 `"compatibility_flags": ["nodejs_compat"]`；Wrangler 通过包的 `workerd` 条件选用对 workerd 安全的实现。四条约束：一个实例只建一个 host，别每个请求建一个；用 `state.blockConcurrencyWhile` 包住创建，host 就绪前挡住所有事件，初始化失败时重置对象；把返回的 Promise 存成字段，请求处理器直接拿同一个 host；正确性不能依赖 `close()` 被调用，因为 Cloudflare 可能不跑清理就直接驱逐。

传 `fetch` 可以接管出站请求（Console 配置、模型请求、网页抓取与搜索、well-known 配置、远程 MCP server），比如走 Service Binding；Code Mode 里的 agent 代码仍然用 `globalThis.fetch`。`OpenCodeWorkerd.create` 的参数是 `storage`、`config`、`plugins`、`fetch`。

`fetch` 的官方示例，把发往某一个主机名的请求转给 Service Binding，其余照常：

```ts
OpenCodeWorkerd.create({
  storage: state.storage,
  fetch: (input, init) => {
    const request = new Request(input, init)
    return new URL(request.url).hostname === "console.example.com" ? env.CONSOLE.fetch(request) : fetch(request)
  },
})
```

`plugins` 的用法和 Effect 版一样，下面是官方示例，同样改 `build` agent 的描述：

```ts
import { Plugin } from "@opencode/plugin"
import { OpenCodeWorkerd } from "@opencode/sdk/workerd"

const plugin = Plugin.define({
  id: "customize-agent",
  async setup(ctx) {
    await ctx.agent.transform((agents) => {
      agents.update("build", (agent) => {
        agent.description = "Builds features and fixes bugs for our team"
      })
    })
  },
})

await OpenCodeWorkerd.create({
  storage: state.storage,
  config: { default_agent: "build" },
  plugins: [plugin],
})
```

四条约束里最容易漏的是后两条。把创建的 Promise 存成字段，是因为每个请求都可能打进来，没有这个字段就只能每次重新 `create`，等于每个请求建一个 host。不依赖 `close()`，是因为被驱逐是 Cloudflare 那边的决定，你的清理代码没有机会跑；能靠的只有已经写进 `storage` 的事件。

## 11 插件与 RPC：给 server 加自己的方法和事件

插件能暴露在 server 上运行的自定义方法，供其它插件或客户端调用。四种入口：`@opencode/plugin`（Promise 风格，`async setup(ctx)`）、`@opencode/plugin/effect`（`effect: (ctx) => Effect…`）、`@opencode/plugin/tui`、`@opencode/plugin/gui`。

先想清楚它解决什么问题。插件里有一个函数，想让它被浏览器、TUI 或另一个插件调到，还希望调用方有类型、服务端有校验、顺带能推事件。RPC 把这几件事绑成一份契约：方法、错误、事件写在一起，服务端用它做校验，客户端用它推类型。

### 11.1 定义

`Rpc.define` 列出一个 RPC 的方法、错误和事件。契约单独成文件，服务端和客户端共用（下面的 schema 是官方示例的紧凑写法，去掉了 `additionalProperties: false`）：

```ts title="src/rpc.ts"
import { Rpc } from "@opencode/plugin/rpc"

export const Acme = Rpc.define({
  id: "acme",
  methods: {
    search: {
      input: { type: "object", properties: { query: { type: "string" } }, required: ["query"] },
      output: { type: "object", properties: { text: { type: "string" } }, required: ["text"] },
      errors: {
        not_found: { type: "object", properties: { query: { type: "string" } }, required: ["query"] },
      },
    },
  },
  events: {
    updated: {
      schema: {
        type: "object",
        properties: { itemID: { type: "string" }, text: { type: "string" } },
        required: ["itemID", "text"],
      },
    },
  },
})
```

- `id` 是 RPC 的 ID，`methods` 是方法表。方法内的 `input`、`output` 是参数和返回值的 schema，没有就省略；`errors` 是预期失败的表，每个键成为错误的 `type`，schema 定义错误的 `data`。
- 顶层 `events` 是事件表。事件数据必须是对象，标量、数组、`null`、`undefined` 都不合法；错误名不能以 `rpc.` 开头，那是 OpenCode 保留的。
- schema 可以是 JSON Schema（无依赖，但 TypeScript 侧是 `unknown`）、任何 Standard Schema 兼容的校验器（自动推导类型），或 Effect Schema（必须配 Effect 客户端）。

### 11.2 实现

```ts title="src/index.ts"
import { Plugin } from "@opencode/plugin"
import { Acme } from "./rpc.js"

export default Plugin.define({
  id: "acme-plugin",
  async setup(ctx) {
    const registration = await ctx.rpc.register(Acme, {
      search: async (input, context) => {
        const { query } = input as { query: string }
        const text = await findText(query, { signal: context.signal })
        if (!text) return context.error("not_found", "Result not found", { query })
        return { text }
      },
    })

    const acme = ctx.rpc(Acme)
    const result = await acme.search({ query: "hello" })

    await registration.events.emit("updated", { itemID: "item-1", text: "ready" })
  },
})
```

实现函数的第二个参数带 `signal`（取消）和 `context.error(...)`（声明过的错误），错误可以 return 也可以 throw。一个插件可以注册多个 RPC，销毁注册对象就移除它。

### 11.3 调用与订阅

HTTP 客户端用 `client.rpc(Acme)` 建子 client，`acme.search({ query: "hello" })` 直接调；TUI 和 GUI 插件用现成的 `context.client.rpc(Acme)`。`ctx.client` 要在调用的地方现读：server 重启后它会变，不可达期间每次调用都 reject。没有类型定义的裸 HTTP 走通用路由 `POST /api/rpc/{rpcID}/{method}`，请求体 `{ "input": ... }`，响应体 `{ "output": ... }`，两个字段省略表示没有值。

方法的第二个可选参数与插件定义的入参分开，放 `location`、`signal`、`headers`，如 `acme.search({ query: "hello" }, { location: { directory: "/workspace" } })`。不传 `location` 时，先看基础 client 的 location headers，再看 server 的工作目录。

API 页的 RPC 分组只有一个操作，裸 HTTP 调用的就是它：

| 操作 ID | 方法与路径 | 作用 |
| --- | --- | --- |
| `rpc.call` | `POST /api/rpc/{rpcID}/{method}` | 把一个方法调用派发给请求的位置上当前注册的那个 RPC |

路径参数 `rpcID`、`method` 都是必填的 string，查询参数 `location` 可选。请求体类型 `Rpc.Input` 只有一个可选字段 `input`，响应类型 `Rpc.Output` 只有一个可选字段 `output`，省略即表示没有值。状态码分四层。`400` 是 `RpcError` 或 `InvalidRequestError`；`RpcError` 的结构是 `type`、`message`、`data`，而定义里 `errors` 表的每个键就是错误的 `type`，所以方法自己声明的失败走的是这一层。`404` 是 `LocationNotFoundError`，位置不对。`500` 是 `RpcInternalError`，`type` 只有 `rpc.internal` 和 `rpc.invalid_output` 两种，后者从名字就能读出含义：实现返回的值不符合声明的 `output` schema。`401` 照例是没通过认证。

「请求的位置上当前注册的那个 RPC」有两个限定。**当前注册的**：导入定义不算，server 端插件必须已配置且 `ctx.rpc.register` 已经执行。**请求的位置**：派发按位置走，所以路径之外还有一个可选的 `location` 查询参数。

订阅之前先看四条规则，前两条决定订阅代码怎么写，后两条决定事件到了之后怎么处理：

| 订阅规则 | 说明 |
| --- | --- |
| 用本地名订阅，如 `events.on("updated", (event) => …)` 或 `events.subscribe("updated")` | 收到的事件类型带前缀，如 `rpc.acme.updated` |
| 事件必带 `data` 和 `location` | 外部客户端收到所有位置的事件，要自己按 `event.location` 过滤 |
| 只有实时 | 断开的订阅者会漏事件；插件卸载即关闭订阅 |
| `events.on` 返回取消函数 | 异步回调按顺序等待；回调或源失败会被记录并结束该监听器 |

Effect 版把 schema 换成 `Schema.Struct(...)`，实现写在插件的 `effect` 里，声明错误用 `Effect.fail(context.error(...))`，调用方用 `@opencode/client/effect` 并提供 `FetchHttpClient.layer`，事件是 Stream，用 `Effect.forkScoped` 跑。Promise 客户端不在本地跑 schema 解析器，服务端返回的已经是解析过的值。

Promise 客户端怎么对待错误，也值得写清楚。方法声明过的错误，和其它接口的错误一样以 reject 的形式抛出，捕获到的错误没有类型；通用的 HTTP RPC 错误包装会被带类型的子 client 剥掉；保留的 `rpc.*` 框架级失败仍然是普通的 RPC 失败；和 RPC 无关的认证、传输、协议错误，保持它们各自原来的样子。

Effect 版的完整写法如下，四段都出自官方 Effect plugin RPC 页。

定义（`src/rpc.ts`）：

```ts
import { Rpc } from "@opencode/plugin/rpc"
import { Schema } from "effect"

export const Acme = Rpc.define({
  id: "acme",
  methods: {
    search: {
      input: Schema.Struct({ query: Schema.String }),
      output: Schema.Struct({ text: Schema.String }),
      errors: {
        not_found: Schema.Struct({ query: Schema.String }),
      },
    },
  },
  events: {
    updated: {
      schema: Schema.Struct({ itemID: Schema.String, text: Schema.String }),
    },
  },
})
```

实现（`src/index.ts`）：

```ts
import { Plugin } from "@opencode/plugin/effect"
import { Effect } from "effect"
import { Acme } from "./rpc.js"

export default Plugin.define({
  id: "acme-effect-plugin",
  effect: (ctx) =>
    Effect.gen(function* () {
      const registration = yield* ctx.rpc.register(Acme, {
        search: ({ query }, context) =>
          findText(query).pipe(
            Effect.flatMap((text) =>
              text
                ? Effect.succeed({ text })
                : Effect.fail(context.error("not_found", "Result not found", { query })),
            ),
          ),
      })

      const acme = ctx.rpc(Acme)
      const result = yield* acme.search({ query: "hello" })

      yield* registration.events.emit("updated", { itemID: "item-1", text: result.text })
    }).pipe(Effect.orDie),
})
```

HTTP 调用：

```ts
import { OpenCode } from "@opencode/client/effect"
import { Effect } from "effect"
import { FetchHttpClient } from "effect/http"
import { Acme } from "opencode-acme-plugin/rpc"

const program = Effect.gen(function* () {
  const client = yield* OpenCode.make({ baseUrl: "http://localhost:4096" })
  const acme = client.rpc(Acme)
  return yield* acme.search({ query: "hello" })
})

const result = await Effect.runPromise(program.pipe(Effect.provide(FetchHttpClient.layer)))
```

订阅。RPC 事件是 Stream，按事件名订阅，放进 scoped fiber 里跑：

```ts
import { Effect, Stream } from "effect"

const acme = ctx.rpc(Acme)

yield* acme.events.subscribe("updated").pipe(
  Stream.runForEach((event) => Effect.logInfo(event.data.text)),
  Effect.forkScoped,
)
```

和 Promise 版逐项对照，差别只有四处。schema 从 JSON Schema 换成 `Schema.Struct`，类型由 Effect Schema 推导，所以实现里直接解构 `query`，不用再断言成 `{ query: string }`。注册写在插件的 `effect` 里，返回的是 Effect。声明错误用 `Effect.fail(context.error(...))`，`errors` 表会成为每个方法 Effect 的错误类型。调用方必须是 `@opencode/client/effect`，并提供 `FetchHttpClient.layer`。订阅同样只有实时，Stream 停止消费时连接关闭。

## 12 踩坑清单

按「症状 → 原因 → 解法」排，每条都能回溯到上文的某条规则。

| # | 症状 | 原因 | 解法 |
| --- | --- | --- | --- |
| 1 | `opencode service set` 改完没反应 | 改任何配置都会停掉后台 server | 再跑 `opencode service start` |
| 2 | 脚本或 CI 里跑 `opencode pair --remote` 直接失败 | 首次开启远程访问要交互确认 | 加 `--yes` |
| 3 | 事件订阅断线重连后状态对不上 | 订阅只有实时 | 收到 `server.connected` 就重新拉状态，会话事件用 `E/log` 按 `after` 补 |
| 4 | `prompt` 返回了，读结果却还没做完 | `prompt` 只保证输入被持久化接收并调度 | 用 `E/wait` 等空闲，或订阅事件流 |
| 5 | 调用插件 RPC 找不到方法 | 导入定义不等于注册，server 端插件没配置或没实现 | 确认插件已配置且 `ctx.rpc.register` 已执行 |
| 6 | RPC 事件发不出去，或声明 `rpc.` 开头的错误名 | 事件数据是数组、标量或 `null`；`rpc.` 是保留前缀 | 把数据包成对象，错误名换掉 |
| 7 | `S/shell` 返回了，却拿不到命令输出 | 响应是 `204` 无内容，输出在 `shell.ended` 事件里，而事件流不回放 | 先订阅 `shell.ended`，再调 `S/shell` |
| 8 | 事件流跑着跑着自己断了 | 订阅是易失的，消费太慢会溢出并使流失败 | 循环里只做入队，慢活交给别处；断了重新订阅并对账 |
| 9 | reload 之后，agent 等着的那条「允许」不见了 | `location.reload` 会取消所有待处理的权限请求和表单 | reload 前先把待处理的权限和表单答复完 |
| 10 | `session.list` 翻到第二页报 `400` | 游标被改写，或者和上一页的过滤条件对不上 | 游标原样回传，翻页期间不改过滤条件 |
| 11 | 写指令条目返回 `413` | 值超过了上限 | 按响应里的 `maxBytes` 和 `actualBytes` 删减 |
| 12 | 改了 server 密码，所有人的浏览器都被登出 | 改密码会让全部会话失效 | 这是轮换密码的预期效果；只想换自己这台的登录，重新配对 |
| 13 | 调 RPC 返回 `500`，`type` 是 `rpc.invalid_output` | 实现返回的值不符合声明的 `output` schema | 对照契约修返回值 |
| 14 | 插件明明注册了，调 RPC 却返回 `404` | 位置不对，返回的是 `LocationNotFoundError` | 多目录场景下调用时显式带 `location` |

几条的因果再展开。

第 3 条为什么要「对账」而不能只靠重连：事件流不回放，重连之后你手上的状态停在断线那一刻，server 那边可能已经跑完了一步、调了两个工具。`server.connected` 的意思就是「连接是新的，状态是旧的」。对账按这个顺序：先 `GET /api/session/active` 看哪些会话还在跑；再对每个关心的会话 `GET E/log`，从你记下的最后一个序号之后读；最后重拉配置类的状态，如 `GET /api/agent`、`GET /api/config`。

第 1 条为什么骗过了很多人：`opencode service set` 返回成功，看起来像生效了，其实它只负责停。养成习惯，`set` 之后紧跟一个 `start`，再用 `status` 看一眼。

第 8 条和第 3 条是一回事的两面：慢消费导致断流，断流之后要重新订阅，重新订阅之后要对账。所以写消费者的第一步不是写 `for await` 循环，而是先把「收到 `server.connected` 之后怎么恢复状态」写出来。

## 13 怎么选

下面这张表解决的问题是：五种常见的接入需求，各自最省事、最不容易踩坑的那条路。判据只有一条，你的代码和 server 之间隔了几层。

| 你的场景 | 用这个 | 别用 |
| --- | --- | --- |
| CI 脚本、监控探活，只要几个接口 | 裸 HTTP + Basic auth，先打 `/api/info` | 为此引入 SDK |
| TypeScript 应用要驱动会话、订阅事件 | `@opencode/client` | 手写请求和重连 |
| Node 应用想在本机自动拉起 server | `Service.ensure()` | 自己管进程 |
| 把 OpenCode 嵌进 Effect 应用，或部署到 Cloudflare | `@opencode/sdk/effect`、`@opencode/sdk/workerd` | 再起一个独立 server |
| 插件要给外部暴露方法或事件 | Plugin RPC，契约单独成文件 | 私造 HTTP 路由 |

几组相邻选项的推理过程：

- **裸 HTTP 还是 `@opencode/client`。** 只调三五个接口、放在 shell 脚本或 CI 的 `curl` 里，裸 HTTP 最轻，认证只是 `-u opencode:密码`。一旦要订阅事件，就别手写了：共享连接、按 `types` 过滤、类型收窄、RPC 子 client，这些自己实现一遍不值。选错的代价是手写重连和解析，而 API 是实验性的，字段一变全得跟着改。
- **`Service.ensure()` 还是自己管进程。** 自己起 `opencode serve` 再去连，进程的生死归你管，适合服务端和常驻任务；`ensure()` 适合工具类应用，用户没起 server 也能用。它比手写多出来的是版本校验（`version` 谓词），这对实验性 API 很要紧。
- **`@opencode/client/effect`、`@opencode/sdk/effect`、`@opencode/sdk/workerd`。** 第一个是连已有的 server，后两个是把 server 嵌进你的进程。嵌入之后 OpenCode 的生命周期和你的应用绑在一起，`Effect.scoped` 一关全部释放。跑在 Cloudflare 上只能选 `workerd` 入口，因为那里没有本地文件系统和进程。
- **插件 RPC 还是私造路由。** 要让外部调到你插件里的方法，官方给的途径是 RPC：契约有 schema、客户端有类型、事件能订阅、调用按 location 派发。

## 14 Console API：只指路

本文讲的是你自己跑起来的 server。OpenCode Console 是另一套东西：官方托管的模型网关，管模型调用、工作区、预算和账单，入口在 `https://opencode.ai/inference/…`。见 [Console 与企业版](./21-Console与企业版.md)；命令行侧的用法见 [CLI 与 SDK](./16-CLI与SDK.md)。

读完这篇之后的路线：

- 想给 server 加自己的能力，改 agent、加工具、挂钩子，看 [Plugin](./10-Plugin.md)。本文的 RPC 只是插件能力里「对外暴露」的那一面。
- 会话为什么能落盘、压缩和快照怎么工作，看 [会话快照与压缩](./18-会话快照与压缩.md)。本文的 `compact`、`revert`、`E/log` 都建立在它之上。
- 权限请求从哪来、规则怎么配，看 [Permission](./07-Permission.md)。事件流里的 `permission.asked` 只是它的出口。
- 嵌入式 host 里 agent 的配置项，看 [Agent](./09-Agent.md) 和 [配置详解](./13-配置详解.md)；`location.reload` 重载的正是这些配置。

## 参考来源

以下均为 OpenCode 官方文档，2026-11-23 抓取，2026-11-24 核实：

- API：https://opencode.ai/docs/api
- Web：https://opencode.ai/docs/cli/web
- Client：https://opencode.ai/docs/build/client
- Effect SDK：https://opencode.ai/docs/build/sdk/effect
- Cloudflare：https://opencode.ai/docs/build/sdk/cloudflare
- Plugin RPC：https://opencode.ai/docs/build/plugins/rpc
- Effect plugin RPC：https://opencode.ai/docs/build/plugins/effect/rpc

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
