# Web 搜索与网络：搜索交给 provider，出站交给代理，项目外的内容交给附件与 References

> 对照 OpenCode 官方文档 [Web search](https://opencode.ai/docs/websearch)、[Network](https://opencode.ai/docs/network)、[Attachments](https://opencode.ai/docs/attachments)、[References](https://opencode.ai/docs/references) 与 [TUI](https://opencode.ai/docs/cli/tui) 核实，核实日期 **2026-11-24**；版本以官方为准。

OpenCode 默认是一个对着你的工作区干活的工具，但有四条通道把它和外面连起来。Web 搜索让模型拿到当前信息；网络配置决定它的进程怎么出站；附件把你点名的内容送进提示词；References 让它按名字访问项目之外的目录。

先把判断放前面：**搜索默认要你先点头，代理配了就必须排除回环地址，附件能不能到模型那里取决于格式和两边的限制，References 不附带任何权限。**

| 需求 | 用哪个能力 |
| --- | --- |
| 模型需要当前的信息 | Web 搜索 |
| 所有流量要走代理，或者遇到私有 CA、双向 TLS | Network |
| 把一个文件、一张图、一份 PDF 交给模型 | 附件 |
| 让模型读另一个仓库或目录，并且保持更新 | References |

## Web 搜索：五个 provider，一次授权

直接问它要当前的信息，它会搜索、读结果、在回答里带上来源链接：

```text
Find the latest Bun release and summarize the changes.
```

第一次搜索时，OpenCode 先问你准不准联网搜，并让你选一个 provider。你的选择会被记住，后面的会话不再问。

### 接入

OpenCode 内置五个搜索 provider。这张表解决的是「名字对不对」：配置里要填的 ID、环境变量叫什么，都以表里为准，写错一个字母就接不上。

| Provider | ID | 环境变量 |
| --- | --- | --- |
| Exa | `exa` | `EXA_API_KEY` |
| Firecrawl | `firecrawl` | `FIRECRAWL_API_KEY` |
| Parallel | `parallel` | `PARALLEL_API_KEY` |
| Tavily | `tavily` | `TAVILY_API_KEY` |
| TinyFish | `tinyfish` | `TINYFISH_API_KEY`（可选） |

两条路：在 TUI 里用 `/connect` 连接账号，或者在启动 OpenCode 之前设好 provider 的环境变量。

```bash
TAVILY_API_KEY=your-key opencode
```

表里的 ID 是给配置文件用的，`websearch.provider` 填的就是它；环境变量是给 key 用的，一家的 key 通过它自己那个变量传进去。

两条路的差别在「key 从哪来」。环境变量是从进程的环境里读的，所以官方强调要在启动 OpenCode 之前设好；它适合写进脚本，不依赖任何一次交互操作。`/connect` 是在 TUI 里走一遍连接账号的流程，适合个人机器上临时接入，不用去动 shell 配置。

环境变量这条路有一处要留意。这篇后面会讲，OpenCode 的终端客户端和后台服务是两个进程，shell 里 export 的变量只有在服务从这个 shell 启动时才传得过去。搜索请求由哪个进程发出、key 从哪个进程的环境里读，资料没有明说。稳妥的做法是设好变量之后再启动 OpenCode；拿不准，就用 `/connect`。

### 选择

在配置里写死 provider，就跳过选择提示：

```jsonc
// opencode.jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "websearch": { "provider": "tavily" }
}
```

写成 `"random"` 就是自动挑一个可用的。每个会话选定 provider 之后一直用它，直到它被限流。

```jsonc
{ "websearch": { "provider": "random" } }
```

### 限流

某个 provider 返回 HTTP 429 时，它进入冷却，等响应里的 `Retry-After` 时长；响应里没有有效的时长就等 60 秒。`random` 模式下，OpenCode 换另一个可用的 provider 重试：

```text
Exa returns HTTP 429
→ Exa enters cooldown
→ OpenCode retries with another provider
```

- 所有 provider 都在冷却，搜索立刻失败，不会排队等。
- 冷却在同一个工作区的会话之间共享，别的会话把额度打满，你这边也会被换 provider。
- 移动会话或重启它的 server，会清掉会话记住的 provider。

限流这一节的几个事实，连起来是一个很克制的设计。

provider 返回 HTTP 429，说明这一家的额度暂时用完了。OpenCode 不去猜要等多久，只认响应里的 `Retry-After`；响应里没有有效的时长，就按 60 秒算。这段时间里这一家处于冷却，`random` 模式换另一家可用的重试。

每个会话选定 provider 之后一直用它，直到它被限流。我的理解是，同一个会话里的搜索尽量出自同一家，只有撞上 429 才换。写死 provider 时没有别的 provider 可换，这一家在冷却，就没有备选。

所有 provider 都在冷却时，搜索立刻失败。我的理解是，搜索是 agent 循环里的一个工具调用，让它排队等上几十秒，整个会话就卡在那里；直接失败，模型能马上告诉你现在搜不了。

冷却在同一个工作区的会话之间共享，所以限流不是「我这个会话用多了」，而是「这个工作区用多了」。另外，移动会话或者重启它的 server，会清掉会话记住的 provider，下次重新选。

### 权限

搜索走 `websearch` 这个权限动作，**资源就是搜索查询本身**。没有被明确允许的搜索会先问你。

```jsonc
{
  "permissions": [
    { "action": "websearch", "resource": "*", "effect": "ask" }
  ]
}
```

配置里写死 provider，免掉的只是「选 provider」那一步，授权是另一件事。资源是查询文本，所以可以按查询内容写规则，匹配细节以官方 Permissions 页为准，规则的顺序和写法见 [Permission](./07-Permission.md)。

### 关闭

```jsonc
{ "websearch": false }
```

这会把 web 搜索工具从模型请求里整个拿掉，模型连「想搜」的选项都没有。V1 的写法是 `"tools": { "websearch": false }`，V2 里等价的权限规则是 `{ "action": "websearch", "resource": "*", "effect": "deny" }`，见 [V1 到 V2 迁移](./17-V1到V2迁移.md)。

写死 provider 和 `"random"` 怎么选，是这一节唯一的取舍。

写死 provider，搜索的来源确定，团队的查询只去一家，key 管一家就够。代价是没有备选：这一家被限流，搜索就失败。

`"random"` 在可用的 provider 里自动挑，某一家返回 429 就换另一家重试。代价有两个：每一家都得配好 key，否则谈不上可用；查询会发到不同的服务，合规上要求「数据只许去某一家」的团队用不了。

所以按约束来定：有合规约束，写死；没有约束、又不能接受搜索中途失败，用 `"random"` 并多配几个 key。

| 场景 | 建议 |
| --- | --- |
| 团队只允许用某一家搜索服务 | `websearch.provider` 写死 |
| 手里有多个 key，想自动绕开限流 | `"random"`，把各家的环境变量都配好 |
| 想让每次搜索都过目 | `websearch` 权限设为 `ask` |
| 离线环境，或不允许任何数据外发 | `websearch: false` |
| 只是嫌弹窗多 | 配置里写死 provider，别去动权限 |

### 走一遍：从第一次搜索到写进配置

**第一次搜。** 你问它某个库的最新版本，模型决定去搜。这时问你的是两件事：准不准联网搜，用哪一家 provider。前者是权限，后者是选择。允许并选好之后，这次搜索才发得出去，回答里带着来源链接。OpenCode 记住你的选择，后面的会话不再让你选。

**之后每次搜。** 搜索走 `websearch` 权限动作，资源是查询文本。没有被明确允许的搜索，仍然会先问。也就是说「记住你的选择」和「不再问权限」是两件事：前者省掉的是选 provider，后者取决于你的权限规则怎么写。

**写死 provider。** 不想靠选择，就在配置里写 `"provider": "tavily"`，对应的 key 用环境变量 `TAVILY_API_KEY` 提供，或者在 TUI 里用 `/connect` 连接账号。这样第一次搜索不再让你选。

**关掉。** `"websearch": false` 把搜索工具从模型请求里拿掉，模型连「可以搜」这个选项都看不到。

### 为什么资源是查询本身

一条权限规则由动作、资源、效果三部分组成。搜索这个动作的资源是查询文本，所以规则能表达的是「什么样的查询要问、什么样的放行」。写 `"resource": "*"` 配 `"effect": "ask"`，就是每次搜索都过目。

关掉搜索也有两种写法，效果并不一样。`"websearch": false` 是把工具从模型请求里移除，模型不知道有搜索这回事。权限规则写 `"effect": "deny"`，工具还在请求里，只是调用会被拒。前者更彻底，模型不会为了一个用不了的工具先试一次；后者适合「这个会话临时不许搜」，工具的定义还在，规则一改就能放开。离线环境、不允许数据外发，用 `false`。

## 网络：进程怎么出站

OpenCode 的终端客户端和后台服务之间走本地 HTTP。所以配了代理，就必须把回环地址排除掉，否则客户端到服务的连接也会被塞进代理：

```bash
export HTTP_PROXY=http://proxy.example.com:8080
export HTTPS_PROXY=http://proxy.example.com:8080
export NO_PROXY=localhost,127.0.0.1,::1

opencode
```

| 变量 | 作用 |
| --- | --- |
| `HTTP_PROXY` | HTTP 目标走的代理 |
| `HTTPS_PROXY` | HTTPS 目标走的代理。代理地址本身，两个变量都可以写 `http://` |
| `NO_PROXY` | 逗号分隔的主机和地址，直连不走代理 |

先说清楚为什么要排除回环地址。设了 `HTTP_PROXY` 或 `HTTPS_PROXY` 之后，发往各处的请求会被交给代理，其中也包括发给 `localhost` 的请求。而终端客户端和后台服务之间恰恰靠本地 HTTP 通信。代理一般够不到你机器上的回环地址，客户端到服务的请求被送进一个到不了的地方，表现为「配了代理之后客户端连不上后台服务」。`NO_PROXY` 列出的主机和地址直连，把回环地址写进去，这一段就绕开代理。

三个变量各管一件事：`HTTP_PROXY` 管 HTTP 目标，`HTTPS_PROXY` 管 HTTPS 目标。代理地址本身两个变量都可以写 `http://`，这是你到代理那一段用的协议，和代理替你访问的目标是不是 HTTPS 无关。

### 三个地方，三套环境

这是 Network 页最容易漏的一点：**同一个变量，设在哪个进程上，就只对哪个进程生效。**

| 进程 | 怎么拿到代理变量 |
| --- | --- |
| 终端客户端 | 读它所在 shell 的环境变量 |
| 托管的后台服务 | 读托管服务配置里持久化的变量；shell 里的 export 只有在服务从这个 shell 启动时才对它生效 |
| 前台进程：`opencode --standalone`、`opencode serve` | 用自己进程的环境，`opencode service set env` 管不到它们 |

后台服务的变量要持久化进托管服务配置，以后每次启动才用同一套网络设置：

```bash
opencode service set env HTTP_PROXY http://proxy.example.com:8080
opencode service set env HTTPS_PROXY http://proxy.example.com:8080
opencode service set env NO_PROXY localhost,127.0.0.1,::1
opencode service start
```

这几条命令的因果关系是：**环境变量在进程启动时就定下了，改它只能重启。** `service set env` 改完托管配置里的变量，会停掉正在运行的服务；`service start` 再用新的环境把它启起来。两条要连着执行，只做前一条，服务就是停着的。

`service get env` 只是查看，但它会把完整的值显示出来，包括代理地址里带着的凭据。

| 命令 | 作用 |
| --- | --- |
| `opencode service set env <名称> <值>` | 持久化一个变量，并且会停掉正在运行的服务 |
| `opencode service start` | 用新的环境把服务再启起来 |
| `opencode service unset env <名称>` | 删除一个持久化的变量 |
| `opencode service get env` | 查看持久化的变量，输出里带着完整的值 |

`NO_PROXY` 在 CLI 的 shell 里也要留着：托管服务的变量只作用于 server 进程，不作用于 CLI 进程。前台进程照同样的模式，把变量写在命令前面：

```bash
HTTP_PROXY=http://proxy.example.com:8080 \
HTTPS_PROXY=http://proxy.example.com:8080 \
NO_PROXY=localhost,127.0.0.1,::1 \
opencode --standalone
```

三种进程对应三种配法，选错的症状各不相同。

只在 shell 里 `export`，终端客户端能走代理。后台服务如果不是从这个 shell 启动的，它拿不到这些变量，表现是客户端到服务这一段正常，服务发往 provider 的请求却出不去，或者没有走代理。

只做了 `service set env`，后台服务走代理了，但终端客户端所在的 shell 里没有 `NO_PROXY`。如果这个 shell 设了代理，客户端到服务这一段又会被塞进代理。所以官方强调 `NO_PROXY` 在 CLI 的 shell 里也要留着。

用 `--standalone` 或 `serve` 跑在前台，`service set env` 管不到，变量要写在命令前面。

记法只有一句：**哪个进程发请求，就要在哪个进程的环境里配。** 终端客户端发的是到后台服务的本地请求，后台服务发的是到 provider 的出站请求，两个进程都要配，而 `NO_PROXY` 两边都不能少。

### 代理认证

代理接受 URL 里的凭据时，把用户名和密码写进每一个需要认证的代理地址。凭据里的 `@`、`:`、`/` 要做百分号编码：

```bash
export HTTPS_PROXY='http://user:p%40ssword@proxy.example.com:8080'
```

为什么要编码：这三个字符在 URL 里本身就是分隔符。`:` 把用户名和密码分开，`@` 把凭据和主机分开。密码里原样写一个 `@`，解析到它的时候会以为凭据到此为止，后面那段被当成代理的主机名，结果是凭据错了、主机也错了。例子里密码是 `p@ssword`，`@` 写成 `%40`。地址外面套单引号，是为了不让 shell 先对它做解释。

后台服务要持久化完整的地址。值存在私有的服务配置里，`opencode service get env` 会把它显示出来，所以**别把这条命令的输出分享出去**。

```bash
opencode service set env HTTPS_PROXY 'http://user:p%40ssword@proxy.example.com:8080'
```

### 私有 CA

代理或目标站点用的是私有 CA 签发的证书时，把 `NODE_EXTRA_CA_CERTS` 指向一个 PEM 文件。额外的 CA 在进程启动时加进运行时的信任库：

```bash
export NODE_EXTRA_CA_CERTS=/etc/company/ca.pem
opencode --standalone
```

后台服务一样是持久化路径，再重启：

```bash
opencode service set env NODE_EXTRA_CA_CERTS /etc/company/ca.pem
opencode service start
```

「进程启动时」这几个字决定了它的配法。信任库是启动那一刻装配的，之后改环境变量，已经在跑的进程不会重新读。所以前台进程把变量写在启动命令前面，后台服务先 `service set env` 再 `service start`，和代理变量是同一个道理。

### 杀毒软件与 HTTPS 检查

杀毒软件的「HTTPS 扫描」「加密连接扫描」，以及企业的 SSL 检查代理，会把服务器证书换成它们自己的。OpenCode 不认，请求失败，报错长这样：

```text
self signed certificate in certificate chain
SELF_SIGNED_CERT_IN_CHAIN
CERT_NOT_YET_VALID
CERT_SIGNATURE_FAILURE
```

两条路，选一条：

- 在杀毒软件里把 `opencode.ai` 和 `*.opencode.ai` 排除出 HTTPS 扫描。直连 provider 的话，把它的 API 主机也加上，比如 `api.anthropic.com`。
- 把检查设备的 CA 导出成 PEM 文件，用 `NODE_EXTRA_CA_CERTS` 信任它，写法见上一节。

这类错误为什么会出现：HTTPS 检查的原理是中间人。检查设备先用自己的证书冒充目标服务器，和你这边完成握手，解密流量、检查完，再去和真正的服务器建连接。冒充用的证书是检查设备自己的 CA 签的，这个 CA 默认不在 OpenCode 的信任库里，校验过不去，报出来的就是「证书链里有自签名证书」这一类。

两条路的取舍在范围。排除域名是逐个主机列的，列到的不再被检查，没列到的照样出问题，所以官方才提醒直连 provider 的话要把它的 API 主机也加上；这条路还要求你有权改杀毒软件的设置。信任检查设备的 CA 是一次性的，CA 加进信任库之后，凡是它签的证书都认，代价是信任面扩大到这台检查设备能碰到的所有连接。能改杀毒软件设置、要放行的主机不多，用排除；主机多，或者改不了设置，用信任 CA。

### 客户端证书

网关要求双向 TLS 时，在 provider 上设 `settings.tls`。这个 provider 的模型请求会出示证书；TLS 握手只在服务器索要时才发送它：

```jsonc
// opencode.jsonc
{
  "providers": {
    "company": {
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": {
        "baseURL": "https://llm.company.example/v1",
        "tls": {
          "cert": "{file:/etc/company/client.pem}",
          "key": "{file:/etc/company/client.key}",
          "passphrase": "{env:CLIENT_KEY_PASSPHRASE}"
        }
      }
    }
  }
}
```

| 字段 | 作用 |
| --- | --- |
| `tls.cert` | PEM 文本，用 `{file:...}` 从文件读。文件读不到时，整个 `tls` 保持未设置 |
| `tls.key` | PEM 文本，同样用 `{file:...}` 读 |
| `tls.passphrase` | 只有密钥加了密才需要，可以引用环境变量 |

边界：

- Bun 和 Node 构建都支持。跑在 Cloudflare Workers 上的 server 没法通过 `fetch` 出示客户端证书。
- 带客户端证书的请求不跟随重定向，证书不会被出示给别的主机。
- 该 provider 的每个模型请求都出示证书：chat、compaction、image 和 decision 模型。
- 配了 `tls` 的 provider 改用 HTTP，不用 WebSocket。
- webfetch、远程 MCP server、插件安装这类工具**不**出示它。

五条边界分三类看。

**哪里能用。** Bun 和 Node 构建都支持；Cloudflare Workers 上不行，因为那里的 `fetch` 出示不了客户端证书。

**用在哪。** 范围是「这个 provider 的模型请求」。同一次会话里，压缩请求也带着证书，因为压缩是模型请求；webfetch、远程 MCP、插件安装不是这个 provider 的模型请求，就不带。网关如果只对模型接口要求双向 TLS，没有影响；如果对所有出站流量都要求，这几样工具会被网关单独拒掉。

**代价。** 配了 `tls` 的 provider 改用 HTTP，失去 WebSocket 这条通道；请求不跟随重定向，为的是不让证书被出示给别的主机。

还有一个不易察觉的失败方式。`cert` 和 `key` 用 `{file:...}` 从文件读，文件读不到时整个 `tls` 保持未设置，不是报配置错误。也就是说配置照常加载，请求照样发得出去，只是没带证书，到网关那里才被拒。排查「配了 `tls` 还是认证失败」，先确认这两个文件在进程看到的路径上读得到。

注意这个例子里 `package` 写的是 `@opencode/ai/providers/openai-compatible`，而官方迁移页里 AI SDK 的包要加 `aisdk:` 前缀。两种写法都出自官方文档，哪种包用哪种写法，以官方 Providers 页为准。

### 验证

```bash
opencode api get /api/info
```

健康的响应只证明**本地客户端到后台服务**这一段通了。出站的代理和证书路径，要再发一次普通的 provider 请求来验证。

所以验证分两步，两步各管一段，失败在哪一步，问题就在哪一段。

| 检查 | 证明了哪一段 | 不通时先查什么 |
| --- | --- | --- |
| `opencode api get /api/info` 返回健康响应 | 终端客户端能连上后台服务 | CLI 所在 shell 有没有设代理；设了的话，`NO_PROXY` 里有没有回环地址 |
| 发一条普通的提示词，模型正常回复 | 后台服务能经代理和证书路径连到 provider | `service set env` 做了没有，之后 `service start` 跟了没有；私有 CA 的路径对不对 |

只做第一步就收工，是这一节最容易漏的地方。代理配了一半的机器，第一步往往是通的，因为客户端到服务走的是本地回环，不经过代理。问题要到模型请求发出去那一刻才暴露。

### 出站限制

官方 Network 页没有提供「出站域名白名单」这类内置配置。资料里能落到的限制手段是间接的：

| 要限制什么 | 用什么 |
| --- | --- |
| 能出站的网络路径 | 代理加 `NO_PROXY`，在网络层收口 |
| 能用哪些 provider | 策略（`policies`）：`enabled_providers` 是默认拒绝、列出的放行，`disabled_providers` 是对列出项的拒绝 |
| 模型能不能联网搜 | `websearch: false`，或把 `websearch` 权限设为 `deny` |
| 信任谁签发的证书 | `NODE_EXTRA_CA_CERTS` 只往信任库里加额外的 CA |

管理员要强制生效，写进 `policies`，别写成普通设置：覆盖一个普通设置，拦不住用户自己加 provider、MCP server、agent 或插件。有没有更细的出站管控，以官方为准。

## 附件：把内容送进提示词

### 怎么附

桌面端和网页端选 **Attach file**、粘贴文件，或者把文件拖进输入框：

```text
Summarize the attached README.md and list the required setup steps.
```

TUI 里输入 `@` 搜索文件，选中就把文件附到提示词上，路径后面可以带行或行范围：

```text
Explain @src/auth.ts#20-45
```

桌面端文件选择器一次选中的文件总量不超过 20 MiB，其它入口可能有更低的客户端限制。

**附图之前先选一个支持图片输入的模型。** OpenCode 能把支持的图片传给 provider，但格式、尺寸、数量、大小最终由 provider 和模型说了算，纯文本模型可能直接拒绝请求。

### 写法

V2 的提示词和 command 输入用一个对象描述附件：`uri` 必填，`name` 和 `description` 可选。

```json
{
  "uri": "file:///home/me/project/src/server.ts",
  "name": "server.ts",
  "description": "HTTP server entrypoint"
}
```

- 文件和目录用**绝对路径的 `file:` URL**，并且要 server 能访问到。文本文件可以用正的 `start` 和 `end` 参数选行，从 1 开始计：

```text
file:///home/me/project/src/server.ts?start=20&end=60
```

- 内容直接内联，用 `data:` URL：

```json
{
  "uri": "data:text/plain;base64,SGVsbG8sIE9wZW5Db2RlIQ==",
  "name": "greeting.txt"
}
```

- HTTP 和 HTTPS 地址不支持。

三种 `uri` 对应三种情况。文件和目录用 `file:`，前提是 **server 能访问到**。注意这句话的措辞：路径是相对 server 而言的，不是相对你正在打字的那台机器。内容不在磁盘上，或者不想依赖某个路径，用 `data:` URL 内联。网上的页面没有第三种写法，附件这条路给不了模型一个链接。

文本文件可以带 `start` 和 `end`，只送一段行范围，不送整份文件。两个参数都要是正数，行号从 1 开始计。

### 哪些内容模型看得见

客户端收下文件只是一道关，模型看不看得见是另一道关。这张表划的是第二道关：哪些输入能进模型请求，进去之后变成什么。表里没有的类型，就不进模型请求。

| 输入 | 模型收到 | 例子 |
| --- | --- | --- |
| UTF-8 文本文件 | 文件名和解码后的文本 | `README.md` |
| 目录 | 下一层文件和子目录的不递归列表 | `file:///home/me/` |
| PNG、JPEG、GIF、WebP | 图片媒体 | `diagram.png` |
| PDF | 文档媒体 | `report.pdf` |

- PDF 需要模型支持 PDF 输入。模型不支持某个附件的类型时，OpenCode 发一段简短的说明代替它。
- SVG 当文本处理。AVIF、BMP、音频、视频和其它二进制附件不进模型请求，先转成文本或支持的图片，比如把 BMP 转成 PNG。
- 文本附件不需要多模态模型，它作为提示词文本插入。

OpenCode 在接纳提示词之前先读每个附件，拒绝这几种：无效的 URL、读不到的路径、不是文件也不是目录的路径、解码后超过 20 MiB 的附件。媒体类型是从字节内容判断的，所以**改文件名或 `data:` URL 里的媒体类型，不会让一个不支持的二进制变得可见**。

目录那一行值得多看一眼。附一个目录，模型收到的只是下一层的不递归列表，不是里面的内容。后文 References 附上之后装的东西，同样是根目录下一层的不递归列表。两条路送到模型面前的东西是一样的，References 多出来的是登记、说明和刷新，不是内容。想知道目录里某个文件写了什么，要让 agent 用工具去读。

### 图片处理

图片的归一化在 `opencode.json` 或 `opencode.jsonc` 里配：

```jsonc
{
  "media": {
    "image": {
      "auto_resize": true,
      "max_width": 2000,
      "max_height": 2000,
      "max_base64_bytes": 5242880
    }
  }
}
```

| 字段 | 默认值 | 类型 | 行为 |
| --- | --- | --- | --- |
| `auto_resize` | `true` | 布尔 | 超过任一上限时缩放；为 `false` 时直接拒绝这张图 |
| `max_width` | `2000` | 正整数 | 最大宽度，像素 |
| `max_height` | `2000` | 正整数 | 最大高度，像素 |
| `max_base64_bytes` | `5242880` | 正整数 | Base64 编码后的图片最大字节数 |

`5242880` 是 Base64 的长度。Base64 每 4 个字符承载 3 个字节，所以它大约等于 3.75 MiB 的原始图片数据，这个换算是我算的。

想让超限的图被拒绝而不是缩放：

```jsonc
{
  "media": { "image": { "auto_resize": false, "max_width": 1200 } }
}
```

这些设置既作用于附在提示词上的图片，也作用于内置 `read` 工具返回的图片。

处理过程：

- `read` 工具按内容识别 PNG、JPEG、GIF、WebP，最多读 20 MiB 的源图片数据，再拿宽、高和 Base64 长度去比对配置的上限。
- `auto_resize: true` 时保持宽高比，缩到尺寸上限以内。然后逐个尝试更小的 PNG 和 JPEG 编码，直到满足 Base64 上限，所以输出的媒体类型可能变：

```text
Input:  4000 × 2000 WebP
Limits: 2000 × 2000
Output: 2000 × 1000 PNG or JPEG
```

- 没有一种编码能满足上限，处理失败。`auto_resize: false` 时，任何一项超限都原样失败；解不了码的图也失败。
- 图片缩放器不可用时，OpenCode 原样透传原图。所以**这些设置是处理上限，不是上传限制，也不是安全边界**。

`auto_resize` 开还是关，取决于你更在意「能送进去」还是「看得清」。开着，超限的图被等比缩小，4000 像素宽的截图缩到 2000，小字可能就糊了，模型照着一张看不清的图回答。关掉，超限的图直接失败，你收到的是明确的拒绝，自己去裁剪，或者只截要紧的那一块。要模型读截图里的文字和细节，宁可关掉；只是让它看个大概，开着省事。

处理分两步，先后不能反。先按宽高上限等比缩小，这一步定的是尺寸。再逐个尝试更小的 PNG 和 JPEG 编码，这一步定的是体积。所以最后交出去的格式可能和输入不一样，例子里输入是 WebP，输出是 PNG 或 JPEG。

### 各种上限

一张图或者一个文件，从你手里到模型手里要过好几道关，每道关的上限不是一回事。这张表把它们并排放出来，为的是出问题时能对上号：卡在哪一道，看哪一行。

| 上限 | 值或行为 | 例子 |
| --- | --- | --- |
| 直接附件 | 每个解码后 20 MiB；客户端可以更低 | 两个 12 MiB 的文件过得了单项上限 |
| 桌面端选择器 | 合计 20 MiB | 两个 12 MiB 的文件超了合计上限 |
| `max_base64_bytes` | 只算 Base64 编码本身，不含完整的 `data:` URL | `SGVsbG8=` 算 8 字节 |
| provider 的图片限制 | 在 OpenCode 处理之后才生效 | OpenCode 接受的图，provider 仍可能拒绝 |
| 文本附件的模型支持 | 不需要多模态模型 | `notes.txt` 作为提示词文本插入 |
| `read` 的文本上限 | 另有一套分页和截断限制 | 大日志分页读 |

客户端收下一个文件，不保证它的内容到了模型那里。附件得是模型可见的格式，并且同时满足 OpenCode 和 provider 两边的限制。

V1 里这个配置叫 `attachment`，V2 改名 `media`，内层 `image` 的字段名不变。工具本身的讲解见 [内置工具](./14-内置工具.md)。

## References：按名字引入项目外的目录

Reference 给 OpenCode 一个有名字的入口，去访问当前项目之外的目录。先在 `opencode.json` 或 `opencode.jsonc` 里登记，需要时在客户端把它的别名附上：

```jsonc
{
  "references": {
    "docs": {
      "path": "../product-docs",
      "description": "Use for product behavior and terminology"
    }
  }
}
```

附上 `docs` 之后，让 agent 去看具体的路径：

```text
Read the attached docs reference and summarize api/authentication.md.
```

适合放文档、共享库、示例，或者另一个仓库的源码。

### 字段

一个 reference 要么是本地目录，要么是 Git 仓库，两种只能选一种。表里的「必填」和「不可用」划的就是这条线：`path` 只属于本地，`repository` 只属于 Git，后面三个字段两种都能用。

| 字段 | 本地目录 | Git 仓库 | 说明 |
| --- | --- | --- | --- |
| `path` | 必填 | 不可用 | 本地目录 |
| `repository` | 不可用 | 必填 | 远程 Git 仓库 |
| `branch` | 不可用 | 可选 | 要拉取并检出的分支 |
| `description` | 可选 | 可选 | 告诉 agent 什么时候该用它 |
| `hidden` | 可选 | 可选 | 从交互式客户端的选择器里隐藏 |

本地目录用 `path`。路径的规则：相对路径从**配置文件所在目录**算起；绝对路径支持；`~/docs` 这样的 home 相对路径也支持。

「从配置文件所在目录算起」这一条要留心，因为配置文件不止一份，项目里可以有，全局也可以有。`"path": "../docs"` 写在项目配置里，指的是项目目录旁边的 `docs`；写在全局配置里，指的是全局配置文件所在目录旁边的 `docs`，两个位置通常差得很远。拿不准就写绝对路径，或者 `~/` 开头的路径。

远程仓库用 `repository`：

```jsonc
{
  "references": {
    "effect": { "repository": "Effect-TS/effect", "branch": "main" },
    "internal-sdk": {
      "repository": "git@gitlab.example.com:platform/sdk.git",
      "branch": "release/v2"
    }
  }
}
```

支持的远程写法：GitHub 的 `owner/repo` 简写、Git URL、`host/path` 形式、SCP 风格的远程地址。本地的 `file:` 仓库不支持。不写 `branch` 就检出并刷新远程的默认分支。分支名可以用字母、数字、`/`、`_`、`.`、`-`，但不能以 `-` 开头，也不能含 `..`。

`branch` 写不写，是一个取舍。不写，跟着远程的默认分支走，每次刷新都拿到最新的，适合看文档和示例。写了，钉在某一条分支上，看到的就是那条分支的内容，适合你的项目依赖的是一个已发布的版本、主线上的代码和你用的对不上。

分支名的两条限制，我的理解是来自它最终要交给 Git 去检出：`-` 开头的名字会被当成命令行选项，`..` 在路径里表示向上，两者都可能让检出的目标跑出预期的地方。

### 字符串简写的坑

不需要别的字段时可以只写一个字符串，但这个字符串怎么解释有讲究：

```jsonc
{
  "references": {
    "docs": "../docs",
    "shared": "~/work/shared",
    "effect": "Effect-TS/effect",
    "sdk": "gitlab.com/platform/sdk"
  }
}
```

**以 `.`、`/`、`~` 开头的字符串才是本地路径。** 写 `./docs`，别写 `docs`；光秃秃的 `docs` 会被当成一个 Git 仓库去克隆。

### 存在哪、何时刷新

远程仓库按「远程地址加分支」各存一份检出，放在全局数据目录下。不指定分支时路径是：

```text
opencode/repos/<host>/<repository-path>
```

典型的 Linux 安装上，`Effect-TS/effect` 存在：

```text
~/.local/share/opencode/repos/github.com/Effect-TS/effect
```

指定了分支，路径加一个编码过的 `@<branch>` 后缀：

```text
~/.local/share/opencode/repos/github.com/Effect-TS/effect@main
```

刷新的时机和规则：

- 仓库不存在时异步克隆。已有的检出在 reference 加载或重新加载时、以及在它的 Location 里接纳一条新的用户提示词之后，在后台检查一次。
- 上一次刷新尝试在 24 小时以前，或者从来没有记录过尝试，才够格刷新。刷新就是 fetch，然后重置到配置的分支或远程的默认分支。
- 时间戳跨服务重启保留；用同一份检出的 Location 共享这个时间戳。
- 失败的尝试记日志，同样受 24 小时的限制。
- Location 没人用的时候不做周期轮询。
- 一个 reference 克隆或刷新失败，不影响别的 reference 加载。

**提示词不等克隆或刷新。** 所以附件里的内容可能是旧的，哪怕后面一次工具读到的已经是更新后的检出；新建的 reference 也可能在检出就绪之前就出现在列表里：

```text
Attachment created → cached content
Background refresh completes → later tool read sees newer content
```

检出的缓存是共享的，agent 正在用的时候它也可能更新。**别在缓存出来的检出里改东西**，一次刷新就会把它重置掉。

这套规则里有三条，合起来决定了「内容可能是旧的」。

**提示词不等克隆或刷新。** 克隆一个大仓库要花时间，让提示词等着，第一次用到这个 reference 的那一轮就会卡住。官方的选择是不等，代价是刚登记的 Git reference 头一回用，拿到的可能还是旧的，新建的 reference 也可能还没就绪就出现在列表里。

**24 小时才够格刷新一次，时间戳还跨重启保留。** 重启服务不会让它变新。几个 Location 共用一份检出的话，也共用这个时间戳，一个刚刷过，另一个就不会再刷。

**没有周期轮询。** Location 没人用的时候，后台不会去动它。

三条合起来：Git reference 的新鲜度上限是一天，重启也换不来一次刷新。资料里没有给出强制刷新的办法。对时效敏感的内容，改用本地目录的 reference，什么时候更新由你自己控制。

### 让 agent 知道什么时候用

`description` 告诉 agent 这个 reference 什么时候相关。**带 `description` 的 reference 会连同别名和解析后的路径一起出现在 agent 的指令里。** 没有它的，客户端仍然能用，但不会自动推荐给 agent：

```jsonc
{
  "references": {
    "archive": { "path": "../archive" }
  }
}
```

所以定义了 reference 却发现 agent 从不主动去用，先补一句 `description`。

补的时候写成判断条件，别写成目录说明。`description` 的作用是告诉 agent 什么时候该用它，它会连同别名和解析后的路径一起出现在 agent 的指令里，等于一条常驻的提示。官方的例子都是这个句式：「用于产品行为和术语」「处理组件或设计 token 时使用」。写成「产品文档目录」，agent 知道有这么个东西，不知道该在什么时候想起它。

### 可见性与别名

`hidden` 设为 `true`，把它从交互式客户端的选择器里拿掉：

```jsonc
{
  "references": {
    "internal": {
      "path": "../internal",
      "description": "Use for internal service behavior",
      "hidden": true
    }
  }
}
```

`hidden` 只影响交互式可见性。它仍然在 reference API 里，带 `description` 的话也仍然出现在 agent 的指令里。

别名不能为空，不能含 `/`、`\`、空白、反引号和逗号：

```text
Valid:   docs
Invalid: product docs
Invalid: docs/api
```

### 附上之后发生了什么

客户端按根别名附上 reference，附件里装的是根目录下一层文件和子目录的不递归列表：

```text
Attached alias: docs
Ask: Inspect docs/guides/deployment.md and explain the deployment steps.
```

要看根目录以下的内容，就让 agent 去查具体的路径。

### References 不附带权限

**Reference 不授予任何额外的工具权限。** 访问活动 Location 之外的路径，照常走工具规则和 `external_directory` 权限；要编辑，还得有相应的 edit 权限。

```text
Read ../product-docs/api.md
```

这个请求只有在当前权限允许那次外部读取时才成功。V2 里 `external_directory` 默认是放行的，V1 会先问。想让读取项目外的 reference 也过目，加一条 `{ "action": "external_directory", "resource": "*", "effect": "ask" }`。

### 带着走一遍：登记一个远程仓库的 reference

把这一节的规则串起来，从零走一遍。目标是让 agent 对照另一个仓库的源码干活。

**登记。** 在 `opencode.jsonc` 里加一条，别名起个短名字，别带空格、斜杠和逗号。写上 `repository`，需要固定版本就再写 `branch`。

**克隆在后台发生。** 仓库不存在时，OpenCode 异步克隆到全局数据目录下。同一个远程和分支只存一份检出，别的项目登记同一个仓库，用的是同一份。

**附上。** 在客户端按别名附上。这一刻送进提示词的是根目录下一层的列表，不是文件内容。克隆还没完成的话，列表可能还不完整，提示词不会为此等待。

**让 agent 去读具体的路径。** 根目录以下的内容，要让 agent 用工具去读，比如让它查看某个具体的文件。这一步走的是正常的工具规则：读项目外的目录要看 `external_directory` 权限，要改里面的文件还要有相应的 edit 权限。reference 本身不给任何权限。

**用完别在里面改。** 这份检出是共享的缓存。在你的 Location 里接纳一条新的提示词之后，如果距上次刷新尝试已经满 24 小时，后台会 fetch 一次并重置到配置的分支。写在这份检出里的改动，一次刷新就没了。

### 附件还是 Reference

两者都能把项目外的内容交给模型，差别在「什么时候进上下文」和「会不会更新」。

附件是**一次性快照**。附上的那一刻，内容被读出来放进提示词；之后文件变了，提示词里的那一份不会跟着变。一个文件、一张图、一份 PDF，用附件。

Reference 是**一个带名字的入口**。附上的只是根目录下一层的列表，内容要等 agent 用工具去读，读到的是读那一刻的检出。文档、共享库、另一个仓库的源码，要反复查、要跟着上游更新的，用 Reference。

选错的代价：为一个文件建 reference，多了一层登记，拿到的却只是一份目录列表，还得再让 agent 去读一次。把一个要反复查的仓库每次当附件贴，每次都占一遍上下文，内容还是贴那一刻的版本。

Reference 内部还有一次选择。本地目录的 reference，内容由你自己维护；Git reference 的内容跟着远程走，刷新会重置检出。要改里面的东西，克隆一份自己的，别在缓存的检出里改。

## 踩坑

十三条里，有几条的根因和表面症状隔得比较远，单独说一下。

**附了图，模型说看不到。** 这一个症状背后有三道关，任何一道没过都是同一个表现。第一道是模型支不支持图片输入，不支持的话 OpenCode 发一段简短的说明代替图片，模型知道有附件，看不到内容。第二道是格式，AVIF、BMP 这类不进模型请求，媒体类型又是按字节内容判断的，改文件名没用。第三道在 provider 那边，OpenCode 处理完的图，provider 和模型仍有自己的格式、尺寸、数量和大小限制。按这个顺序查：先看模型，再看格式，最后看 provider。

**配了 `tls`，远程 MCP 没带上证书。** `tls` 设在 provider 上，作用范围就是这个 provider 的模型请求。远程 MCP server 不在其中。这不是漏配，是设计上的边界。

**reference 的内容是旧的。** 三个条件叠出来的：克隆和刷新都在后台，提示词不等；刷新要距上次尝试满 24 小时；时间戳跨重启保留。所以等一会儿、重启服务，都不会让它变新。

| 症状 | 原因 | 解法 |
| --- | --- | --- |
| 配了代理之后客户端连不上后台服务 | 回环地址没排除，本地连接也被送进代理 | `NO_PROXY=localhost,127.0.0.1,::1`，CLI 的 shell 里也要留 |
| `service set env` 之后服务停了 | 改托管的环境变量会停掉正在运行的服务 | 接着执行 `opencode service start` |
| 前台模式没走代理 | `--standalone` 和 `serve` 用自己进程的环境 | 把变量写在命令前面 |
| 报 `self signed certificate in certificate chain` 一类错误 | 杀毒软件的 HTTPS 扫描或 SSL 检查代理换了证书 | 排除 `opencode.ai` 等域名，或用 `NODE_EXTRA_CA_CERTS` 信任检查设备的 CA |
| 代理凭据正确却认证失败 | 密码里的 `@`、`:`、`/` 没做百分号编码 | 编码后写进每个需要认证的代理地址 |
| 配了 `tls`，远程 MCP 没带上客户端证书 | 证书只在该 provider 的模型请求上出示 | 预期行为，网关侧另行处理 |
| 搜索全部失败 | 所有 provider 都在冷却 | 至少等到 `Retry-After` 或 60 秒；给 `random` 多配几个 key |
| 附了图，模型说看不到 | 模型不支持图片输入；或者是 AVIF、BMP 这类不支持的格式 | 换支持图片输入的模型，先转成 PNG |
| 改了扩展名还是被拒 | 媒体类型按字节内容判断 | 把文件真正转成支持的格式 |
| `"docs": "docs"` 被当成仓库去克隆 | 字符串不以 `.`、`/`、`~` 开头就是 Git 仓库 | 写 `./docs` |
| reference 的内容是旧的 | 刷新最多 24 小时一次，提示词不等刷新 | 对时效敏感的内容改用本地目录，自己控制更新 |
| 在缓存的检出里改的代码没了 | 刷新会把检出重置到配置的分支 | 别改缓存检出，要改就克隆一份自己的 |
| agent 不去用定义好的 reference | 没有 `description`，不会出现在 agent 的指令里 | 补上 `description` |

## 决策指引

| 需求 | 用什么 | 别用 |
| --- | --- | --- |
| 让模型看一个文件、一张图、一份 PDF | 附件；TUI 里用 `@` | 为一个文件去建 reference |
| 让模型反复查另一个仓库或目录 | Reference | 每次手动附文件 |
| 外部内容要跟着上游更新 | Git reference | 本地目录 reference |
| 外部内容由你自己维护、频繁改 | 本地目录 reference | Git reference，刷新会重置检出 |
| 模型需要当前的信息 | Web 搜索 | 附件里贴过期的资料 |
| 企业网络 | 代理的两个变量加 `NO_PROXY`，三处进程都配 | 只在 shell 里 export，忘了后台服务 |
| 不允许任何数据外发 | `websearch: false`，并在网络层收口 | 指望配置里有域名白名单 |

## 接下来读什么

- 搜索的权限规则、`external_directory` 的匹配方式，在 [Permission](./07-Permission.md) 里讲；本文只用到这两个权限动作。
- 附件在 TUI 里靠 `@` 来带，其余的输入方式和按键见 [快捷键与 TUI](./15-快捷键与TUI.md)。
- `settings.tls` 挂在 provider 上，provider 配置的整体结构见 [Provider](./04-Provider.md)。
- `opencode service` 这组命令的完整用法见 [CLI 与 SDK](./16-CLI与SDK.md)。
- 普通设置和策略怎么区分、配置怎么分层，见 [配置详解](./13-配置详解.md)。

## 参考来源

- OpenCode 官方文档 · Web search：https://opencode.ai/docs/websearch（核实日期 2026-11-24）
- OpenCode 官方文档 · Network：https://opencode.ai/docs/network（核实日期 2026-11-24）
- OpenCode 官方文档 · Attachments：https://opencode.ai/docs/attachments（核实日期 2026-11-24）
- OpenCode 官方文档 · References：https://opencode.ai/docs/references（核实日期 2026-11-24）
- OpenCode 官方文档 · TUI：https://opencode.ai/docs/cli/tui（核实日期 2026-11-24）
- OpenCode 官方文档 · Migrate from V1：https://opencode.ai/docs/migrate-v1（核实日期 2026-11-24）

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
