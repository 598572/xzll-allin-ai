# Local REST API 实战踩坑 + Agent Client

> 配合 [coddingtonbear/obsidian-local-rest-api](https://github.com/coddingtonbear/obsidian-local-rest-api) README + 官方文档 + CC issues 核实，核实日期 2026-08-27。
>
> **2026-11-24 复核**：Local REST API 的端点、鉴权、证书、PATCH 指令与 MCP tools 对照官方 README 逐条重核，纠正 6 处漂移（见 §① 开头的纠偏表）；作者亲测的踩坑链原样保留。Agent Client / Copilot v4 一节本轮资料无法支持重新抓取，沿用 2026-08-27 的核实结果，版本与价格以官方为准。

你在 [03-MCP与RAG知识库](./03-MCP与RAG知识库.md) 里配好了 MCP，满心以为能用——结果 Claude Code 一调 Obsidian 报 `UNABLE_TO_GET_ISSUER_CERT`，卡在证书上，一度想放弃。这篇就是为这种「配置都对了却不通」的时刻准备的：把 Local REST API 的坑一个个趟平，再把两个「把 coding agent 搬进 Obsidian」的方案讲透。

[03](./03-MCP与RAG知识库.md) 讲了 MCP server 对比和架构。这篇深挖两个高价值点：**Local REST API 从装到 CC 真用的端到端踩坑**（含自签证书的信任链：CC 默认信任自带的 Mozilla CA 和操作系统证书库，自签证书要显式信任）+ **Agent Client 插件**（把 CC/OC/Codex 塞进 Obsidian）vs Copilot v4。中间补一张「REST API 还是 CLI」的决策表。

## ① Local REST API 端到端踩坑

### 本轮纠偏（2026-11-24 对照官方 README）

| # | 原文说法 | 2026-11-24 官方 README | 你要做的事 |
|---|---|---|---|
| 1 | 16 个 MCP tools | 20 个：新增 `vault_read_binary`、`vault_get_download_url`、`vault_get_upload_url`、`events_get_listener_url` | 附件可以让模型「看图」了；三个新工具依赖签名 URL（默认开） |
| 2 | 开 HTTP 的开关叫 `Enable non-encrypted (HTTP) server` | **Settings → Local REST API → Enable HTTP server** | 按旧名字找不到开关的，照新名字找 |
| 3 | 「自签证书」 | 插件首次运行时生成自己的 CA，服务证书由它签发；下载到的 `.crt` 是 CA 证书；这个 CA 受名称约束 | 信任它的风险比「信任一张不受限的自签证书」小得多，见「证书链为什么会断」 |
| 4 | PATCH frontmatter 写成 `"target": ["status"]` + `"content": "published"` | 官方示例：`{"targetType":"frontmatter","target":"status","operation":"replace","value":"done"}` | frontmatter 的取值走 `value`，`target` 是字符串 |
| 5 | 端口占用 = 别的进程占了端口 | 端口是 per-vault 设置，每个 vault 的默认值都是 27124 / 27123；同时开第二个 vault，它的服务起不来 | 看 Settings → Server status；在其中一个 vault 里改端口 |
| 6 | 当前 v5.1.0、`minAppVersion` 1.13.1 | README 不列版本号，只明确两套旧写法将在 6.0 移除 | 版本以 release 页与 `manifest.json` 现值为准 |

### 装插件 + 拿 key + 证书

- 插件全名 **Local REST API with MCP**（README 标题）。2026-08-01 核实的版本是 **v5.1.0**，`minAppVersion` 提到 **1.13.1**（Obsidian 1.13 已全量公开，先升本体再升插件；旧本体用户装不上时看 release notes 的版本配套说明）。本轮 README 未列版本号，以官方 release 页与 `manifest.json` 现值为准
- 装：Settings → Community plugins → Browse → "Local REST API" → Install → Enable
- **桌面端独占**：`manifest.json` 里 `"isDesktopOnly": true`（2026-08-27 核实），**移动端装不了**
- API key 和证书：装好启用后打开 **Settings → Local REST API**，两样都在这（README 原文）。2026-08 核实时 5.1 起 key、授权头、连接 URL 都带复制按钮，界面以现行为准
- 证书下载地址：`https://127.0.0.1:27124/obsidian-local-rest-api.crt`

### 端点全表（注意尾斜杠）

| 用途 | 地址 |
|---|---|
| HTTPS REST | `https://127.0.0.1:27124/`（默认开，本地 CA 签发） |
| HTTP REST | `http://127.0.0.1:27123/`（**默认关**，要手动开：Settings → Local REST API → Enable HTTP server） |
| HTTPS MCP | `https://127.0.0.1:27124/mcp/`（**带尾斜杠**） |
| HTTP MCP | `http://127.0.0.1:27123/mcp/` |
| 证书下载 | `https://127.0.0.1:27124/obsidian-local-rest-api.crt` |

README 所有示例都带 `/mcp/` 尾斜杠，照做最稳。

**REST 端点**（官方 API overview 原表，外加事件流一节里的订阅端点）：

| 端点 | 方法 | 作用 |
|---|---|---|
| `/vault/{path}` | GET、PUT、PATCH、POST、DELETE | 读、写、删 vault 里的任意文件 |
| `/active/` | GET、PUT、PATCH、POST、DELETE | 操作当前打开的文件 |
| `/search/simple/` | POST | 全库全文搜索 |
| `/search/` | POST | JsonLogic 结构化搜索 |
| `/commands/` | GET | 列出可用的 Obsidian 命令 |
| `/commands/{commandId}/` | POST | 执行一条命令 |
| `/tags/` | GET | 列出全库 tag 及使用次数 |
| `/open/{path}` | POST | 在 Obsidian 界面里打开文件 |
| `/` | GET | 服务状态与鉴权检查 |
| `/mcp/` | GET、POST | 内置 MCP server |
| `/events/<emitter>/<event>/` | POST | 订阅一个 Obsidian 事件，返回事件流地址（见「事件流」） |

最快的体检三连（官方 Quick start）：

```bash
# 确认服务在跑（不需要鉴权）
curl -k https://127.0.0.1:27124/

# 列出 vault 根目录的文件
curl -k -H "Authorization: Bearer <your-api-key>" \
  https://127.0.0.1:27124/vault/

# 读一篇笔记
curl -k -H "Authorization: Bearer <your-api-key>" \
  https://127.0.0.1:27124/vault/path/to/note.md
```

**MCP tools 共 20 个**。官方 NOTE 的大意：既有的第三方 Obsidian MCP server 已经没必要了——插件内置的 MCP server 跑在 Obsidian 里，直接拿到 vault 的实时元数据、活动文件和命令面板。

常驻 17 个：

| 工具 | 作用（README 描述） |
|---|---|
| `vault_list` | 列出 vault 目录下的文件和子目录 |
| `vault_read` | 读文本文件的内容、frontmatter、tags 和 stat；不是合法 UTF-8 的一律拒绝 |
| `vault_write` | 创建或覆盖文本文件；扩展名指向二进制类型的路径一律拒绝 |
| `vault_append` | 在 vault 文件末尾追加内容 |
| `vault_patch` | 修改指定的 heading、block 引用或 frontmatter 字段 |
| `vault_delete` | 删除 vault 文件（默认移到回收站） |
| `vault_move` | 移动（重命名）vault 文件到新路径 |
| `vault_copy` | 把 vault 文件复制到新路径 |
| `vault_get_document_map` | 列出文件里的 heading、block 引用和 frontmatter 字段 |
| `vault_read_binary` | 读附件：图片作为模型可见的 image block，其它作为下载链接或内嵌字节 |
| `active_file_get_path` | 返回 Obsidian 当前打开文件的 vault 路径 |
| `search_query` | 用 JsonLogic 查询笔记元数据 |
| `search_simple` | 用 Obsidian 内置搜索做全文检索 |
| `tag_list` | 列出全库 tag 及使用次数 |
| `command_list` | 列出所有已注册的 Obsidian 命令 |
| `command_execute` | 按 ID 执行一条 Obsidian 命令 |
| `open_file` | 在 Obsidian 界面里打开文件 |

随签名 URL 出现的 3 个（签名 URL 默认开）：

| 工具 | 作用（README 描述） |
|---|---|
| `vault_get_download_url` | 签发一个带签名、会过期的下载链接，使用时不需要 API key |
| `vault_get_upload_url` | 签发一个带签名、一次性的链接，用 `PUT` 上传文件 |
| `events_get_listener_url` | 订阅一个 Obsidian 事件，并签发其事件流的签名链接 |

另有 2 个 resources：

| URI | 内容 |
|---|---|
| `obsidian://local-rest-api/openapi.yaml` | 这套 REST API 的完整 OpenAPI 规格，含扩展描述的路由 |
| `obsidian://local-rest-api/status` | 带鉴权的 `GET /` 文档：版本、已装扩展、`state`；从不缓存，可以轮询 |

（5.x 起 `periodic_note_get_path` 移除——周期笔记改由作者的配套插件 **Local REST API - Periodic Notes**（官方目录在架）恢复；`vault_copy` 为 5.x 新增。这段是 2026-08-27 的核实结果，以官方为准。tools 清单随版本会动，以连接后 `tools/list` 为准。）

**协议修订**：MCP 端点同时服务 stateless `2026-07-28` 修订和 `2024-10-07`~`2025-11-25` 的 sessionful 修订，按请求选择，新老客户端都能连。发 `initialize` 的客户端按协商到的 sessionful 修订服务：握手返回 `Mcp-Session-Id`，`GET /mcp/` 打开该会话的通知流，`DELETE /mcp/` 结束会话。`2026-07-28` 修订没有握手也没有会话：每个请求在 `params._meta` 里自带协议版本和客户端身份，并在 `MCP-Protocol-Version`、`Mcp-Method`、`Mcp-Name` 头里重复一遍，可以调 `server/discover` 先问清支持的修订和能力。

### 鉴权与安全边界

#### 证书链为什么会断，为什么信任它是安全的

机制分四步：

1. 插件首次运行时生成自己的证书颁发机构（CA）。
2. 用这个 CA 签发服务证书。HTTPS 端点出示的是这张服务证书。
3. 客户端收到服务证书，要在自己的信任库里找到「给它签名的那个 CA」。找不到，就报 `UNABLE_TO_GET_ISSUER_CERT`——这个错误码的意思就是「拿不到签发者」。
4. 所以修法只有三类：把 CA 放进客户端的信任库；或者让客户端不校验；或者干脆不走 TLS。

下载到的 `.crt` 是 **CA 证书**，不是服务证书。README 给的用法有三种：信任进 OS 或浏览器；或者让 HTTP 客户端直接指向它（`curl --cacert obsidian-local-rest-api.crt ...`）；或者改用 HTTP 端点。

**为什么信任它是安全的**：这个 CA 受名称约束（name-constrained），只能为 `127.0.0.1`、`localhost`、你配置的绑定主机、以及设置里 **Subject alternative names** 下列出的主机名作保。信任它，并不会让它（或拿到它私钥的人）冒充别的网站。这和随手信任一张不受限的自签证书不是一回事。

#### Bearer 鉴权与限流

每个请求带 `Authorization: Bearer <your-api-key>`。三个细节最容易吃亏：

- **`GET /` 不带 key 也返回 200**。它是「服务状态与鉴权检查」端点：不带 key 能答；key 错时回的是 `200` 加 `authenticated: false`，不是 401。别拿 200 当鉴权通过——看响应体里的 `authenticated`，或者直接用一条需要鉴权的 `GET /vault/` 去验。
- **错 10 次锁一分钟**。同一来源一分钟内提交 10 次错误凭证（错 key，或无效、过期、已用掉的签名 URL），之后的错误凭证一律 `429`（错误码 `42901`）并带 `Retry-After`，直到这一分钟结束。适用于所有要鉴权的路由，`/mcp/` 也算。
- **对的、不带的不算**。带正确 key 或有效签名 URL 的请求永不计数、也不被拖慢；完全不带凭证的请求不计数，直接 `401`。计数器按来源地址存在内存里，插件重载即清零。

带对 key 的 `GET /` 比不带多给三样：`certificateInfo`、已安装的 API 扩展列表、`state`。`state` 是给客户端判断「现在能不能往下走」的观察量，服务端不下结论：

```json
{
  "status": "OK",
  "authenticated": true,
  "state": {
    "metadataCache": {
      "listeningSince": "2026-10-03T14:02:11.408Z",
      "lastResolvedAt": null,
      "lastActivityAt": "2026-10-03T14:02:13.951Z"
    }
  }
}
```

#### 配置目录禁入

API 拒绝读写 Obsidian 配置目录（`app.vault.configDir`，通常是 `.obsidian`）里的任何文件——REST 和 MCP 一样，读和写一样。这类请求在 REST 层被 `403`（错误码 `40321`）拒绝，MCP 工具则报路径错误。

原因很直接：那个目录里是插件代码和各插件的 `data.json`，包括本插件自己存 API key 的那份。往里写等于远程代码执行，因为 Obsidian 会运行已启用插件的 `main.js`；从里读等于泄露这些密钥。拦下它，是为了让一个只声明为「访问 vault 文件」的凭证不会悄悄变成更多（官方安全公告 GHSA-66m9-r757-qvq7）。

检查的是路径在磁盘上的落点，不只是写法：Windows 8.3 短名（`OBSIDI~1`）、大小写不同的拼写、指向配置目录的符号链接，一律拒。搜索和 tag 列表也会跳过住在那里的已索引笔记，符号链接的文件夹没法从另一条路把内容递出去。

确实要用 API 管理 Obsidian 配置的，打开 **Settings → Local REST API → Advanced settings → Allow access to the configuration directory**。它默认关；开了之后，每个持有你 API key 的人都有这份权限。

#### 签名 URL：把文件递给别的程序，不必递出 key

让 agent 把一个文件交给不是 MCP 客户端的东西——浏览器标签页、`<img>` 标签、shell 里的 `curl`——又不把 API key 一起交出去。默认开启；在 **Settings → Local REST API → Advanced settings → Enable signed URLs** 关掉，有效期也在这里设，默认 300 秒。

开着时，这几个工具会签发：

- `vault_get_download_url`：返回指向 `GET /vault/<path>?sig=…&exp=…&n=…` 的 `resource_link`，外加一个 markdown 链接给只会渲染文本的客户端。链接到期前可反复使用；加 `&download=1` 让浏览器保存而不是打开。
- `vault_get_upload_url`：返回 `PUT /vault/<path>?sig=…&exp=…&n=…` 地址和一条可直接运行的 `curl` 命令，文件名已按 POSIX shell 规则加引号，含 `$`、反引号或空格的名字粘进终端也不会被展开。链接被第一个成功的请求消费掉——在鉴权环节就认领，并发兑换不可能都通过；请求没以 2xx 结束则释放。签名上传时 `Content-Type` 只是参考信息，字节按发来的原样存。
- `vault_read_binary`：非图片文件用下载链接；带 `as: "link"` 时任何文件都用。
- `events_get_listener_url`：登记一个事件流订阅，返回 `GET /events/<emitter>/<event>/<id>/?sig=…&exp=…&n=…` 地址和一条 `curl -N` 命令。`POST /events/<emitter>/<event>/` 返回同类 URL。

三条边界：

- **只授权整文件写**。签名 URL 授权的是对它所指路径的整文件写入，仅此而已：请求若同时带 `Target-Type` / `Target` 头，或路径延伸到 `/heading`、`/block`、`/frontmatter`，会被拒绝，而不是悄悄变成对一份链接从未指明的文档的局部修改。局部修改请用 API key。
- **怎么签的**。签名是对方法、规范化 vault 路径、过期时间、以及一个每次签发随机的 nonce（放在 `n` 里）做的 HMAC，密钥在插件每次加载时重新生成、只存在内存里。所以一个链接只对一个文件、一个方法、一个时间窗口有效，而且活不过一次 Obsidian 重启。主机名不在签名里，客户端用证书上的哪个主机名访问都行。
- **两个实务提醒**。聊天客户端会不会把链接里的图片内嵌显示，取决于客户端，眼下多数不会，但点开一定能看；HTTPS 端口上的链接需要打开它的那一方信任插件证书——走 HTTP 端口可以绕开这一点。

### 接客户端

#### Claude Code

Claude Code 原生支持 HTTP MCP。README 给了两条路。一是 CLI 一条命令：

```bash
claude mcp add --transport http obsidian https://127.0.0.1:27124/mcp/ \
  --header "Authorization: Bearer <your-api-key>"
```

二是手写 `.mcp.json` 放在项目根（项目级）；要配成用户级，用 `claude mcp add --scope user`：

```json
{
  "mcpServers": {
    "obsidian": {
      "type": "http",
      "url": "https://127.0.0.1:27124/mcp/",
      "headers": {
        "Authorization": "Bearer <your-api-key>"
      }
    }
  }
}
```

#### ⚠️ 核心踩坑：自签证书没有被 Claude Code 显式信任

成因以官方文档为准：Claude Code 默认信任自带的 Mozilla CA 证书和操作系统的证书库，插件的本地 CA 两边都不在，必须显式信任才连得上。作者当时遇到的就是这个现象，不是 CC 不读 keychain。下面的 issue 只作现象记录（状态本轮未重抓），不用来下结论：

- **现象记录：v2.1.17 起出现 SSL 证书错误**（[issue #24470](https://github.com/anthropics/claude-code/issues/24470) 报告 "Last working version was v2.1.16"，并把成因归到从 npm/Node 构建切到 native 安装包的 Bun runtime；这是报告者的归因，官方文档没有这条版本记载）
- **现象记录：有用户报告 native 版没用到 macOS 系统证书**（[issue #20194](https://github.com/anthropics/claude-code/issues/20194) "Native Claude Code not using system certs on MacOS"，2026-08 核实时为 open）。这和官方文档相反：官方写的是原生安装包始终能读操作系统证书库，以官方为准。
- **现象记录：设了 `NODE_EXTRA_CA_CERTS` 仍报 `UNABLE_TO_GET_ISSUER_CERT`**（[issue #72712](https://github.com/anthropics/claude-code/issues/72712) 报告者的实测：日志显示 "Appended extra certificates" 但仍连不上）。`NODE_EXTRA_CA_CERTS` 正是官方文档给出的信任自签 CA 的做法，遇到这种情况先用 `claude --debug` 确认证书文件真的被加载。

对着上面的机制看就明白了：出路本来有三类。按官方文档，「信任库」这一类对 Claude Code 是通的——`NODE_EXTRA_CA_CERTS` 和系统证书库都认；上面的 issue 记录的是没生效的现象，遇到了先按官方文档排查。

**三条出路（按作者的推荐度排）**：

**出路 1（README 明示的兜底，作者亲测最稳）—— 改用 HTTP 端点**：

```text
Settings → Local REST API → Enable HTTP server
CC 里 URL 改成 http://127.0.0.1:27123/mcp/
```

README 的 WARNING 给了三个选项：信任本地 CA；或把客户端配成对 `127.0.0.1` 跳过 TLS 校验；或走 HTTP。原话："If trusting a locally generated certificate is not possible in your environment, you can connect insecurely using `http://127.0.0.1:27123/mcp/` instead of `https://127.0.0.1:27124/mcp/` if you have enabled the HTTP endpoint under **Settings → Local REST API → Enable HTTP server**." 代价：API key 走明文，但 127.0.0.1 本机回环暴露面很小。

**出路 2（要 HTTPS）—— 信任插件的 CA**。非 CC 的客户端：把下载的 `.crt` 信任进 OS 或浏览器，或者让 HTTP 客户端直接指向它（`curl --cacert obsidian-local-rest-api.crt ...`）。CC 的官方做法：用 `NODE_EXTRA_CA_CERTS` 指向这张 CA 证书；运行时能读系统证书库的话（原生安装包始终能读），把它加进系统证书库也行（下面 `NODE_OPTIONS` 两行出自 issue 里的记录，官方文档没提）：

```bash
curl -k -o ~/.obsidian-local-rest-api.crt https://127.0.0.1:27124/obsidian-local-rest-api.crt
echo 'export NODE_EXTRA_CA_CERTS="$HOME/.obsidian-local-rest-api.crt"' >> ~/.zshrc
echo 'export NODE_OPTIONS="--use-openssl-ca"' >> ~/.zshrc
launchctl setenv NODE_EXTRA_CA_CERTS "$HOME/.obsidian-local-rest-api.crt"
launchctl setenv NODE_OPTIONS "--use-openssl-ca"
```

源 [issue #24470](https://github.com/anthropics/claude-code/issues/24470) body："The Claude Code CLI (v2.1.37) works fine after setting NODE_EXTRA_CA_CERTS and NODE_OPTIONS='--use-openssl-ca' in .zshrc. However, Cowork (launched from the Claude desktop app) does not respect these."

**出路 3（README 同样明示，实验性）—— 让客户端只对 `127.0.0.1` 跳过 TLS 校验**。关键在「只对这一个地址」。你的客户端有没有这个粒度的开关，以客户端官方文档为准。

**为什么别用 `NODE_TLS_REJECT_UNAUTHORIZED=0`**：核弹级开关，**全局关掉整个 CC 进程的 TLS 校验**——不只 Obsidian 一个连接，调 Anthropic API、WebFetch、其它 MCP 全不验证，任何中间人都能伪造证书劫持。CC issue 区无人推荐此开关。金句：**「为了修一扇窗把整栋楼的门锁都卸了」**。

![本地 REST API 证书问题决策树：遇到 UNABLE_TO_GET_ISSUER_CERT 时两条出路——装系统根证书信任链（首选）或禁用证书校验（仅限本地），红线是别全局关 TLS](../assets/cert-decision-tree.png)

*图：证书问题两条出路——装根证书信任链是首选，禁校验只兜底本地，全局关 TLS 是红线。*

图里的「首选」对应出路 2，「仅限本地」对应出路 3。作者把 HTTP 端点排到第 1 位，是因为出路 2 在 CC 上不保证生效（见上面的现象记录）；成因是自签证书没有被显式信任，不是 CC 不读系统证书库。

**验证接通**：`claude mcp list` 看 obsidian 状态非 failed；进会话 `/mcp` 看到工具列表。

#### Claude Desktop 接（mcp-remote 桥）

Claude Desktop 不原生支持远程 HTTP MCP server，用 `mcp-remote` 桥（需要 Node.js；[npm 包页](https://www.npmjs.com/package/mcp-remote)，仓库已转移，npm 包名不变）。配置文件：macOS `~/Library/Application Support/Claude/claude_desktop_config.json`，Windows `%APPDATA%\Claude\claude_desktop_config.json`。保存后重启 Claude Desktop。

```json
{
  "mcpServers": {
    "obsidian": {
      "command": "npx",
      "args": [
        "mcp-remote@latest",
        "https://127.0.0.1:27124/mcp/",
        "--header",
        "Authorization: Bearer <your-api-key>"
      ]
    }
  }
}
```

**Windows 踩坑**（mcp-remote README，2026-08-27 核实）：args 里带空格的 `Authorization: Bearer xxx` 被 npx mangle，用 env 绕：

```jsonc
{
  "mcpServers": {
    "obsidian": {
      "command": "npx",
      "args": ["-y", "mcp-remote@latest", "https://127.0.0.1:27124/mcp/", "--header", "Authorization:${AUTH_HEADER}"],
      "env": { "AUTH_HEADER": "Bearer YOUR_API_KEY" }
    }
  }
}
```

（`Authorization:${AUTH_HEADER}` 冒号后**不能有空格**）

#### Cursor 与其它客户端

Cursor 支持 Streamable HTTP MCP 传输，配置放 `~/.cursor/mcp.json`（全局）或 `.cursor/mcp.json`（项目级）：

```json
{
  "mcpServers": {
    "obsidian": {
      "url": "https://127.0.0.1:27124/mcp/",
      "headers": {
        "Authorization": "Bearer <your-api-key>"
      }
    }
  }
}
```

其它客户端：只要支持 Streamable HTTP 传输，连 `https://127.0.0.1:27124/mcp/` 并带 `Authorization: Bearer <your-api-key>` 即可，配置格式看各自文档。

### 写入的正确姿势：PATCH、定位、条件写

**PATCH 是这个 API 最值钱的方法**（官方 README 的说法：one of the most useful features）——局部改，不重写整篇。发一个 JSON 指令：对一个**目标**（heading、block 引用或 frontmatter 键）的某个**范围**做一种**操作**。

| 字段 | 类型 | 取值 | 说明 |
|---|---|---|---|
| `operation` | string | `replace`、`prepend`、`append`、`delete` | 做什么 |
| `targetType` | string | 示例里出现 `heading`、`frontmatter` | 目标类型；目标还可以是 block 引用，写法以交互式文档为准 |
| `target` | string 或 string[] | heading：自顶向下的标题文本数组，如 `["My Section"]`；frontmatter：键名，如 `"status"` | 目标是谁 |
| scope | — | `content`、`marker`、`markerAndContent`、`parent` | 操作落在目标的哪一部分 |
| `content` | string | 正文载荷（heading、block） | 其中的标题层级**相对目标**而言：开头的 `#` 是目标的直接子级 |
| `value` | JSON | frontmatter 值的载荷 | 改 frontmatter 用它，不用 `content` |
| `destination` | — | heading 移动的目的地 | 搬标题时用 |
| `within` | integer | 0 起算的 section 顶层正文块索引；负数从末尾数，`-1` 是最后一块 | 接着已有的块续写，而不是另起一块 |
| `ifMatch` | string | 文档地图或笔记 JSON 里的 `version` | 乐观并发，见下 |

三个官方示例：

```bash
# 改一个 frontmatter 字段的值
curl -k -X PATCH \
  -H "Authorization: Bearer <your-api-key>" \
  -H "Content-Type: application/json" \
  --data '{"targetType":"frontmatter","target":"status","operation":"replace","value":"done"}' \
  https://127.0.0.1:27124/vault/path/to/note.md

# 在某个 heading 下追加一行
curl -k -X PATCH \
  -H "Authorization: Bearer <your-api-key>" \
  -H "Content-Type: application/json" \
  --data '{"targetType":"heading","target":["My Section"],"operation":"append","content":"New line of content"}' \
  https://127.0.0.1:27124/vault/path/to/note.md

# 给 "Log" 下最后一个列表加一项（开头的 \n 表示接着这个块写）
curl -k -X PATCH \
  -H "Authorization: Bearer <your-api-key>" \
  -H "Content-Type: application/json" \
  --data '{"targetType":"heading","target":["Log"],"within":-1,"operation":"append","content":"\n- new item"}' \
  https://127.0.0.1:27124/vault/path/to/note.md
```

四条规则：

- **空白归库管**。你的内容会被裁成规范的修剪形态（首尾空行没有意义）；插入的正文与已有正文相接时，API 自己补空行，所以 `append` / `prepend` 总是独立成块，绝不并进已有段落。标题行、已有的空行、每篇文档的空行风格原样保留。要接着写（比如给列表加项），加 `within`，并且 `content` 以 `\n` 开头；`within` 是按字面拼接，接缝归你管。
- **`within` 是位置索引**。先读文档地图再下手，并且配上 `ifMatch`。在 `markerAndContent` 范围下，`prepend` / `append` 改为在被索引的那一块旁边插入一个新块。
- **警告在响应头里**。诸如「标题被重定基到 6 级以上」这类提示，以百分号编码的 JSON 放在 `Markdown-Patch-Warnings` 响应头里——先 `decodeURIComponent` 再解析。
- **模板化内容走 raw-content 模式**。客户端把 markdown 模板进请求体时（Shortcuts、Tasker、模板生成的 curl），把内容 JSON 转义进指令很脆。raw-content 模式把目标挪到 URL（或放进带 `Markdown-Patch-Version: 2` 的 `Target-Type` / `Target` 头）、操作挪到请求头，请求体就是裸载荷：

```bash
# 在 heading 下追加一行模板内容——全程没有 JSON 转义
curl -k -X PATCH \
  -H "Authorization: Bearer <your-api-key>" \
  -H "Operation: append" \
  -H "Content-Type: text/markdown" \
  --data "- $TEMPLATED_CONTENT" \
  https://127.0.0.1:27124/vault/notes/daily.md/heading/Log
```

`text/*` 的请求体当 `content`，`application/json` 的请求体当 `value`，没有请求体就什么都不带（`delete`，或靠 `Destination` 头的移动）。`Target-Scope`、`Within`（整数，如 `-1`）、`Create-Target-If-Missing`、`Reject-If-Content-Preexists`、`If-Match` 这几个头补全指令。

**两套旧写法，6.0 移除**：

| 旧写法 | 现状 | 怎么升 |
|---|---|---|
| header 驱动的 PATCH（指令散在请求头里） | 已弃用；发 `Markdown-Patch-Version: 1` 可临时退回，响应对应带 `Deprecation: true; sunset-version="6.0"` | 去掉这个头，把每个头搬进 JSON body；交互式文档有逐字段对照表 |
| header 定位（`Target-Type`、`Target`、`Target-Delimiter`，外加 `Target-Scope` / `Trim-Target-Whitespace`） | 同上，只在带 `Markdown-Patch-Version: 1` 时才处理 | 改用 URL 路径定位 |

升级时有一个坑（官方点名的）：内容里带标题的话，要调 `#` 的数量——1.x 按字面写层级，2.x 起按相对目标的层级理解。

**定位：`/<target-type>/<target>` 接在文件名后面**。每层嵌套标题是独立的一段路径，所以标题里有 `::` 也不用转义。支持的目标类型是 `heading`、`block`、`frontmatter`，对 GET、PUT、POST、PATCH 都生效（PATCH 走的就是上面的 raw-content 模式，加 `Operation` 头）。

```bash
# 读某个 heading 下的内容
curl -k -H "Authorization: Bearer <your-api-key>" \
  https://127.0.0.1:27124/vault/path/to/note.md/heading/My%20Section

# 读嵌套标题（一层一段）
curl -k -H "Authorization: Bearer <your-api-key>" \
  https://127.0.0.1:27124/vault/path/to/note.md/heading/Work/Meetings

# 读一个 frontmatter 字段
curl -k -H "Authorization: Bearer <your-api-key>" \
  https://127.0.0.1:27124/vault/path/to/note.md/frontmatter/status

# 读整个小节（含标题行），改完可以直接写回
curl -k -H "Authorization: Bearer <your-api-key>" \
  -H "Target-Scope: markerAndContent" \
  https://127.0.0.1:27124/vault/path/to/note.md/heading/My%20Section
```

三个细节：

- 定位 URL 本身有歧义：`/vault/notes/log.md/heading/Today` 既可能是 `notes/log.md` 的 `Today` 小节，也可能是一个真叫 `notes/log.md/heading/Today` 的文件。服务端从后往前找，直到找到真实文件，并在 `Content-Location` 响应头里报告它最终认定的那个；路径各段单独做百分号编码，可以原样贴回请求 URL。
- GET 上的 `Target-Scope` 头决定返回目标的哪一部分，与 PATCH 的范围对应：`content`（默认）、`marker`（标签本身——标题的原始文本、block 的裸 id、frontmatter 的键）、`markerAndContent`（整个节点，形状正好是 PATCH 在该范围下 `replace` 所需的）。
- 旧式 header 定位与新式并存的后果：不带 `Markdown-Patch-Version: 1` 却发了那些定位头，返回 `400`；URL 路径定位和 header 定位同时出现，返回 `422`。

**条件写：别让后写的盖掉先写的**。两个客户端读了同一篇笔记、各自改完写回，第一个人的修改会无声丢失。每次写入可以带一个前置条件，不满足就失败而不是覆盖：

```bash
# 读笔记；ETag 响应头就是它当前的版本
curl -i -H "Authorization: Bearer $KEY" https://127.0.0.1:27124/vault/notes/todo.md
# => ETag: "a1b2c3"

# 没人动过才写回
curl -X PUT -H "Authorization: Bearer $KEY" -H 'If-Match: "a1b2c3"' \
     -H "Content-Type: text/markdown" --data-binary @todo.md \
     https://127.0.0.1:27124/vault/notes/todo.md
# => 204，新的版本号在 ETag 里；笔记变了则是 412，什么都没写

# 仅当笔记不存在时才创建
curl -X PUT -H "Authorization: Bearer $KEY" -H "If-None-Match: *" \
     -H "Content-Type: text/markdown" --data-binary @new.md \
     https://127.0.0.1:27124/vault/notes/new.md
```

规则：

- `If-Match` 对所有写操作生效：`/vault/{path}` 和 `/active/` 上的 `PUT`、`POST`、`PATCH`、`DELETE`，`/vault/{path}` 上的 `MOVE` 和 `COPY`，以及指向 heading、block、frontmatter 字段的写入。
- 令牌有三个来处，是同一个东西：`GET` 的 `ETag`、文档地图或笔记 JSON 里的 `version`、上一次写操作响应里的 `ETag`。传列表则任一项匹配即通过，`*` 匹配任何已存在的文件。
- **别用错 ETag**：笔记的 HTML 渲染和笔记 JSON 自带的 `ETag` 不是这个令牌（它们还依赖别的文件），要读笔记 JSON 的 `version` 字段。
- 前置条件失败是 `412`（错误码 `41200`），消息里写明文件当前的版本。经 API 的写入按文件排队，所以两个拿着同一版本的客户端不可能都通过检查。
- MCP 侧同理：写工具收 `ifMatch` 参数（`vault_write` / `vault_append` 另收 `ifNoneMatch: "*"`），`vault_read` 返回 `version`，写工具返回新的。

**响应头别漏看**。好几个端点把关键信息放在响应头而不是响应体里：`ETag`（版本）、`Content-Location`（定位或 `/active/` 请求实际落到哪个文件）、`Markdown-Patch-Warnings`、`Deprecation`（某种格式要下线）、`Mcp-Session-Id`。浏览器端脚本默认读不到这些头，所以 API 发 `Access-Control-Expose-Headers: *`，用 `response.headers.get(...)` 都能读；Safari 从 15.4 起才认这个通配，更老的浏览器只能看到 CORS 安全列表内的头。带 `credentials: "include"` 的请求不支持——API 用 bearer token 鉴权、发的是 `Access-Control-Allow-Origin: *`，浏览器会拒绝带凭证的这类请求。

### 搜索、事件流、服务状态

**搜索有两副面孔**：

| | `POST /search/simple/`（REST） | `search_simple`（MCP 工具） |
|---|---|---|
| 语法 | `?query=your+terms` | 走 Obsidian 内置搜索 |
| 默认返回上限 | 无 | 最多 20 个得分最高的文件，每个文件前 10 处 |
| 可调参数 | `maxResults`（限文件数，保留得分最高的）、`maxMatchesPerFile`（限每文件的命中数） | 同名两个参数 |
| 上下文片段长度 | 不限制 | 最多 500 字符 |
| 截断提示 | 每条结果的 `totalMatches` 与 `Total-Results` 响应头说明少了多少 | 第二个文本块以 `[Search results limited:` 开头，说明少了多少、怎么看更多 |

机制：Obsidian 内置搜索对查询里的每个词分别匹配，一个常见词就能命中上千次；而 MCP 的结果通常直接进模型上下文，所以 MCP 侧才设了上限。REST 侧默认不设限——调 REST 时自己带 `maxResults`，别把几 MB 的结果拉回来。

**结构化搜索**：`POST /search/` 接受 JsonLogic 表达式（内容类型 `application/vnd.olrapi.jsonlogic+json`），对每篇笔记的元数据（frontmatter、tags、path、content）求值。

**事件流（Server-Sent Events）分两步**：先为一个 Obsidian 事件登记订阅（可带 JsonLogic 过滤），再打开返回的 URL：

```bash
# 1. 订阅 journal/ 下被修改的笔记
curl -X POST -H "Authorization: Bearer <your-api-key>" \
  -H "Content-Type: application/vnd.olrapi.jsonlogic+json" \
  -d '{"glob": ["journal/*", {"var": "path"}]}' \
  https://127.0.0.1:27124/events/vault/modify/
# => {"id": "…", "url": "https://127.0.0.1:27124/events/vault/modify/…/?sig=…&exp=…&n=…", …}

# 2. 跟踪这个流；开了签名 URL 时，这个 URL 不需要 API key
curl -N "<url>"
```

分两步是因为浏览器的 `EventSource` 只能发 `GET`，没有请求体来带过滤器。

能订阅的只有 Obsidian 自带的这些事件：

| Emitter | Events |
|---|---|
| `vault` | `create`、`modify`、`delete`、`rename` |
| `metadataCache` | `changed`、`deleted`、`resolve`、`resolved` |
| `workspace` | `file-open`、`active-leaf-change`、`layout-change` |

四条规则：

- 负载由每个事件自己的序列化代码决定：路径、文件的 NoteJson（`/search/` 求值用的同一形状）、少量事件专属字段（如 rename 的 `oldPath`）。只有过滤器读了 `file.content`，才发送笔记内容。
- 负载是按键、剪贴板或 UI 对象的事件（`editor-change`、`quick-preview`、`editor-paste`、菜单事件等）不能流式传输。
- 要对 frontmatter 变化做反应，用 `metadataCache` 的 `changed`：`vault` 的 `modify` 在 Obsidian 重读文件元数据之前就触发了。
- 不重放。每条消息的 `id` 是 `<epoch>-<counter>`，出现新的 epoch 或 counter 跳号，就意味着丢了事件。流 URL 在签名 URL 有效期（或 `?ttl=<seconds>`）后过期，但此前打开的流保持打开。同时最多 16 条流。持有签名流 URL 的人能看到过滤器命中的每个事件的路径和元数据，按笔记本身对待。

**服务状态：Obsidian 索引完没有**。笔记的 `links`、`backlinks`、`unresolvedLinks` 来自 Obsidian 全库的链接图，启动后还在索引时它们可能是不全的，而笔记本身看不出任何异常。官方对「什么时候索引完」没有信号，插件只能报告它观察得到的：

| 字段 | 含义 |
|---|---|
| `listeningSince` | 插件何时开始监听（即它加载的时刻） |
| `lastResolvedAt` | 最近一次听到缓存 `resolved` 事件是何时（Obsidian 的解析队列每排空一次触发一次）；加载后从未发生则为 `null` |
| `lastActivityAt` | 最近一次听到任何索引活动是何时（`changed`、`resolve` 或 `resolved`） |

官方给的经验规则：`lastResolvedAt` 为 `null` 且 `listeningSince` 很近，等；或者 `lastActivityAt` 很近，等。「很近」的阈值按你 vault 的索引耗时定。插件在一个已经索引完的 vault 里被启用时什么都听不到，所以才需要 `listeningSince`：「从没 resolved，但已经监听了一会儿」等同于索引完。不想轮询的，改看 `metadataCache` 事件流：`resolve` 每个文件触发一次，`resolved` 每次排空触发一次。

`state` 下的其它键是各扩展插件的 id（读不出来时为 `null`）。读取预算在 **Settings → Local REST API → Advanced settings → Extension state read budget**，默认 100 ms。MCP 客户端从 `obsidian://local-rest-api/status` 资源拿到同一份文档。

### 附件与二进制

REST 侧一直都处理二进制：`GET /vault/<path>` 返回原始字节（`Content-Type` 按扩展名推断），`PUT /vault/<path>` 接受任意内容类型、逐字节存储。两者都没有实际大小限制。

MCP 工具不一样，因为参数和结果都要经过模型：

- **文本工具拒绝二进制**：`vault_read` 遇到不是合法 UTF-8 的文件直接拒；`vault_write` 和 `vault_append` 拒绝扩展名指向图片（SVG 除外，它是文本）、音频、视频、字体、PDF 或压缩包的路径。把附件当文本读出来再写回去，正是毁掉附件的那种错误，现在两半都被拦下了。
- **附件用 `vault_read_binary`**，返回什么取决于文件：
  - 位图：作为 MCP `image` 内容块返回，长边缩到 1568px 以内，另附一小段文本说明路径、MIME 类型、大小和尺寸。模型真能看图，而且按像素而不是字节计费——一张几 MB 的照片只花几千 token。缩放后仍超过 512 KiB 的（本来就是 1568px 以内的大图，没得缩），改为返回下载链接；签名 URL 关着又给不出链接时，直接拒绝并指向 REST 端点。
  - SVG：原样作为源文本放在 `resource` 块里。矢量图就是 XML，模型直接读，不做栅格化也不缩放。
  - 其它：签名 URL 开着时返回指向签名下载地址的 `resource_link`，字节不进对话；关着时，512 KiB 以下的文件以 base64 内嵌为 `resource` 块，更大的拒绝并指向 REST 端点。
- **`as` 参数可以改默认行为**：`as: "bytes"` 内嵌原始字节（512 KiB 以下）；`as: "link"` 返回签名链接，根本不读文件。

512 KiB 这条线不只是为了省 token：一个带 1 MB 上下 base64 的工具结果会直接搞崩 Obsidian 的 Electron 渲染进程，连插件的 HTTP 服务一起带走，所以上限设得比观察到出事的点低不少。

**没有让字节经过模型的上传工具**——让模型输出 base64，超过几 KB 就不现实。agent 的宿主机上本来就有这个文件，用 `PUT` 走 REST 上传，带 API key 或带签名上传链接都行。

**想给自己的插件挂路由**：其它插件可以在这台服务器上登记自己的鉴权路由、公开路由、MCP 工具、事件流和状态。公开路由在检查 API key 之前应答，所以不能挂在这个插件自己用的前缀下（`/vault/`、`/active/`、`/search/`、`/commands/`、`/events/`、`/mcp/`、`/open/`、`/tags/`，以及 `/`、OpenAPI 文档、证书），`addPublicRoute` 登记这些会直接抛错——公开路由请用你自己的字面量前缀开头，比如插件 id。类型化入口：`npm install --save-dev obsidian-local-rest-api`，用 `getAPI(this.app, this.manifest, 2)` 拿到运行中的宿主插件，宿主版本太旧会抛 `ApiVersionUnsupportedError`；该包把 `obsidian`、`zod`、`@types/express` 声明为 peer 依赖，自己锁版本的话要保持可解析，缺了它们 TypeScript 会悄悄把相关位置放宽成 `any`。

### 在 CC 里真用（7 个用法 prompt）

1. **搜笔记**：「搜 vault 里所有提到 'spaced repetition' 的笔记，列前 10 条」→ `search_simple`。它默认最多回 20 个得分最高的文件、每个文件前 10 处；要更多，让 agent 带上 `maxResults`。
2. **读笔记当上下文**：「读 `Projects/example-project/im-design.md`，基于内容回答它用了哪几个状态管理方案」→ `vault_read`
3. **新建笔记**：「把我们讨论的 Obsidian+MCP 方案整理成笔记存到 `AI/MCP/接入笔记.md`，frontmatter 加 tags 和 created」→ `vault_write`
4. **patch frontmatter**：「把 `Inbox/` 下所有 `status: draft` 的笔记改成 `status: published`」→ `vault_list` + `search_query`（JsonLogic 筛 frontmatter；字段在表达式里的变量名以交互式文档的笔记 JSON 形状为准）+ `vault_patch`。指令是一个 JSON body：

   ```json
   { "targetType": "frontmatter", "target": "status", "operation": "replace", "value": "published" }
   ```

   旧的请求头拼法仍兼容但已弃用，6.0 移除，新脚本直接写 JSON。
5. **跨笔记串联**：「分析 `Concepts/Agent.md` 和 `Concepts/MCP.md` 的关联，给双链建议」→ `vault_read` 两篇 + `tag_list` + `vault_get_document_map` + `vault_patch`（append 双链）
6. **给列表续项**：「在 `Journal/2026-11-24.md` 的 `Log` 标题下、最后一个列表里加一项 `fixed cert`」→ `vault_get_document_map`（确认标题在、拿到 `version`）+ `vault_patch`（`within: -1`，`content` 以 `\n` 开头）。不带 `within` 的 `append` 会另起一块，接不上列表。
7. **并发安全地改**：「改之前先读，改的时候带上版本号」→ `vault_read` 返回 `version`，`vault_patch` 带 `ifMatch`。被别的 agent 抢先会拿到 `412`（`41200`），重新读一遍再改。

### 踩坑大表（20 条）

| # | 坑 | 症状 | 原因 | 解法 | 依据 |
|---|---|---|---|---|---|
| 1 | 证书信任 | `UNABLE_TO_GET_ISSUER_CERT` | 客户端信任库里没有插件的本地 CA；CC 默认只信自带的 Mozilla CA 和操作系统证书库，插件的 CA 要显式信任 | 见「三条出路」，作者亲测首选 HTTP 回环端点 | README WARNING；Claude Code 官方文档「企业网络配置」页；CC issue #24470（现象记录） |
| 2 | 端口冲突 | 27124 / 27123 连不上；或第二个 vault 的服务起不来 | 端口是 per-vault 设置，默认值全一样；也可能是别的进程占了端口 | `lsof -i :27124`；Settings → Server status 看原因；在一个 vault 里改端口（插件不会自己改） | README；Local REST API issue #238 |
| 3 | API key 复制错 | 401；或一阵狂重试后变 429 | key 带了首尾空格；一分钟内 10 次错凭证触发限流（`42901`） | 核 key、去空格；按 `Retry-After` 等；Windows 用 env 绕 | README；mcp-remote README |
| 4 | CC 不认插件的 CA | 同 #1 | CC 默认只信自带的 Mozilla CA 和操作系统证书库，自签 CA 必须显式信任，不是「Bun 不读 keychain」 | 设 `NODE_EXTRA_CA_CERTS` 或把 CA 加进系统证书库；不行走 #1 | Claude Code 官方文档「企业网络配置」页；CC issue #20194（现象记录） |
| 5 | Obsidian 没开 / 插件没 enable | 拒连 | 服务跑在 Obsidian 进程里 | 先 `curl -k https://127.0.0.1:27124/` 确认服务在 | README |
| 6 | 移动端连不到 | 装不了插件 | `isDesktopOnly: true` | 桌面端用 | manifest.json（2026-08-27） |
| 7 | HTTP 要手动开 | 连 27123 不通 | 默认关 | Settings → Local REST API → Enable HTTP server | README |
| 8 | URL 漏尾斜杠 | 握手异常 | — | 一律 `/mcp/` 带斜杠，照抄 README 示例 | README |
| 9 | 把 200 当鉴权通过 | key 错也返回 200 | 根路由不要 key 也能答；key 错时是 `200` + `authenticated: false` | 看响应体的 `authenticated`；或用带鉴权的 `GET /vault/` 验 | README |
| 10 | 改 `.obsidian/` 下的文件被拒 | `403`，错误码 `40321`；MCP 工具报路径错误 | 配置目录默认禁入，读写皆拒，含符号链接、8.3 短名、大小写变体 | 别开；确需则 Advanced settings → Allow access to the configuration directory | README |
| 11 | 两个 agent 互覆 | 后写的把先写的盖掉，且无提示 | 无条件写 | 写入带 `If-Match`（MCP 用 `ifMatch`）；被抢先返回 `412`（`41200`），重新读再改 | README |
| 12 | PATCH 后标题层级错乱 | `#` 数量不对 | 旧的 header 驱动写法（1.x）按字面写层级，2.x 起相对目标 | 升级到 JSON body，并调整内容里的 `#` 数量；看 `Markdown-Patch-Warnings` | README |
| 13 | 想给列表加一项，结果另起一段 | append 永远独立成块 | 空白由库接管 | 加 `within`（如 `-1`），`content` 以 `\n` 开头 | README |
| 14 | 附件写坏 | 图片、PDF 打不开 | 用文本工具读附件再写回（UTF-8 编解码有损） | `vault_read` / `vault_write` 现在直接拒绝；读用 `vault_read_binary`，传用 REST `PUT` | README |
| 15 | MCP 搜不全 | 只回 20 个文件 | `search_simple` 默认上限，防大结果撑爆上下文 | 设 `maxResults` / `maxMatchesPerFile`，或走 REST | README |
| 16 | 定位写法冲突 | `400` 或 `422` | 不带 `Markdown-Patch-Version: 1` 却传 `Target-Type` 等头（`400`）；URL 定位与 header 定位同时出现（`422`） | 只用 URL 路径定位 `/heading/…`、`/frontmatter/…` | README |
| 17 | 签名链接重启后失效 | 401 | 签名密钥每次插件加载重生成，只存内存 | 重新签发；要长期访问用 API key | README |
| 18 | SSE 丢事件 | 回调没触发 | 事件不重放；`id` 为 `<epoch>-<counter>`，新 epoch 或 counter 跳号即丢 | 自己对账；同时最多 16 条流 | README |
| 19 | 启动后 `links` / `backlinks` 不全 | agent 据此下的结论是错的 | Obsidian 还在索引 | 读 `GET /` 的 `state.metadataCache`，或看 `metadataCache` 事件流 | README |
| 20 | frontmatter 变更没反应 | 订阅了 `vault` 的 `modify`，读到的元数据是旧的 | `vault` 的 `modify` 在 Obsidian 重读元数据之前触发 | 改订阅 `metadataCache` 的 `changed` | README |

**三条最容易漏的，展开说**：

1. **key 明明对了，MCP 客户端却连不上**
   - 症状：`curl -k https://127.0.0.1:27124/` 返回 200，插件设置里 key 也核对过，CC 里 obsidian 还是 failed。
   - 原因：根路由不需要鉴权，200 只证明「服务在跑」，不证明 key 对；而 key 真错时，连错 10 次就被 `429` 拦一分钟，越急越连不上。
   - 解法：用带鉴权的 `GET /vault/` 单独验 key；被限流了按 `Retry-After` 等，别狂重试。
2. **agent 改 `.obsidian/` 下的配置，报 403**
   - 症状：让 agent 顺手改一下某插件的 `data.json`，REST 报 `403`（`40321`），MCP 工具报路径错误。
   - 原因：配置目录默认禁入，读写皆拒，符号链接和短名绕不过去。那里有插件代码和 API key，写进去等于远程代码执行。
   - 解法：这不是 bug，别为了省事打开「Allow access to the configuration directory」。配置就该在 Obsidian 界面里改。
3. **两个 agent 同时写一篇笔记，丢了一次修改**
   - 症状：A 改完 frontmatter，B 整篇写回，A 的修改不见了，谁都没报错。
   - 原因：默认写入没有前置条件，后写覆盖先写。
   - 解法：读的时候记下 `version`，写的时候带 `ifMatch`；被抢先会拿到 `412`，重新读再改。多个 agent 并行时这一步是必配项。

## REST API 还是 CLI：什么时候用哪个

同一个 vault，既能用 Local REST API 读写，也能用命令行工具操作（CLI 与 URI 的安装、命令表见 [07-Obsidian-CLI与URI](./07-Obsidian-CLI与URI.md)）。选错的代价不是「不能用」，而是多绕一圈：想让 agent 读到「当前打开的是哪篇」，却给了它一个碰不到 Obsidian 实时状态的通道。

先划清这条线：Local REST API 是**常驻在 Obsidian 进程里的一个 HTTP 服务**，所以它拿得到「此刻的 Obsidian」——当前文件、命令面板、在界面里打开文件、全库链接图、事件流。CLI 一侧的能力边界本篇不展开，以 [07](./07-Obsidian-CLI与URI.md) 与官方文档为准；下表只对 REST API 这一侧的字段负责。

| 维度 | Local REST API（含内置 MCP） | CLI |
|---|---|---|
| 调用形态 | 常驻 HTTP 服务：一个端口、一把 API key，请求一次答一次 | 终端里一条命令一次调用 |
| 运行前提 | Obsidian 开着、插件已启用（服务跑在 Obsidian 里面） | 见 07 |
| 「此刻的 Obsidian」 | 拿得到：`/active/`、`/commands/`、`/open/`、事件流、`links` / `backlinks` | 见 07 |
| 典型调用方 | MCP 客户端、浏览器扩展、Shortcuts / Tasker 这类自动化、任何能发 HTTP 的脚本 | 人、shell 脚本 |
| 写入护栏 | Bearer 鉴权、HTTPS、配置目录禁入（`40321`）、错凭证限流（`42901`）、`If-Match` 乐观并发（`41200`）、PATCH 局部改 | 见 07 |
| 结果体量 | REST 侧无实际限制；MCP 工具侧有上限（搜索 20 个文件、附件 512 KiB） | 见 07 |

**判断顺序**（经验法则）：

| 场景 | 用 | 理由 |
|---|---|---|
| 调用方是 coding agent 或 MCP 客户端 | Local REST API 的 `/mcp/` | 工具自带描述，agent 自己挑；官方明说内置 MCP 直接拿到实时元数据、活动文件和命令面板 |
| 需要 Obsidian 的实时状态（当前文件、执行命令、打开到界面、订阅事件） | REST API | 只有跑在 Obsidian 里的服务看得到这些 |
| 多个 agent 或脚本会同时写同一篇笔记 | REST API，带 `If-Match` | 「读同一篇、各改各的、各自写回」会让第一次写入无声丢失，这是官方 README 点名的场景 |
| 浏览器扩展、Shortcuts / Tasker 这类自动化 | REST API | 它们只会发 HTTP，起不了子进程 |
| 人在终端里做一次性操作 | CLI | 一条命令的事，不必先起服务、管 key（命令表见 07） |
| 不需要 Obsidian 实时状态的离线批处理 | CLI 或直接处理文件 | 走 REST 反而多一跳，还要 Obsidian 开着 |

两者不互斥：要碰「此刻的 Obsidian」、要写入护栏的交给 REST API，其余的按 07 走 CLI。

**都走 Local REST API 时，MCP 还是 REST**：

| 要做的事 | 用 `/mcp/`（MCP 工具） | 用 REST 端点 |
|---|---|---|
| 对话式地让 agent 读写笔记 | 首选：工具自带描述，agent 自己挑 | 要手写请求 |
| 全文搜索要全 | `search_simple` 默认 20 个文件、每文件 10 处 | `POST /search/simple/` 默认无上限 |
| 大附件 | `vault_read_binary` 有 512 KiB 上限（防 Electron 渲染进程崩） | `GET` / `PUT /vault/<path>` 字节级、无实际大小限制 |
| 订阅事件 | `events_get_listener_url`（需签名 URL 开） | `POST /events/<emitter>/<event>/` 加 `curl -N` |
| 脚本、定时任务 | 要说 MCP 协议 | `curl` 就行 |

## ② Agent Client 插件 vs Copilot v4

> 本节为 2026-08-27 的核实结果，本轮资料无法支持重新抓取；版本号、价格、支持的 agent 与功能档位以官方页面为准。

两者都把 coding agent（CC/OC/Codex）搬进 Obsidian，但路线不同。

### Agent Client（Apache-2.0，2026-08 核实为 0.12.1）

基于开放标准 **ACP（Agent Client Protocol）**（JSON-RPC 2.0 over stdin/stdout），类比「AI coding agent 的 LSP」。官网 [agentclientprotocol.com](https://agentclientprotocol.com/get-started/introduction)，2025-08 随 Gemini CLI 发布，9 月 Claude Code 接入。社区热度很高：官方注册表下载 24 万+（2026-08 快照）。

**核心价值**：把 Claude Code（经适配器）/ Codex / Gemini CLI / **OpenCode**（已是预设 agent）/ Qwen Code / Kiro 等 ACP 兼容 agent 装进 Obsidian 侧边栏，agent 天然理解 vault 结构、`@note` 引用笔记。要求 **Obsidian ≥1.11.4**（Keychain 存 API key）；Node.js **只在跑 npm 系 agent 时才需要**，独立二进制 agent 免装。

**装 + 加 agent**（[官方安装文档](https://rait-09.github.io/obsidian-agent-client/getting-started/)）：
- 三种装法：社区插件商店 / BRAT / 手动
- 加 agent：
  - **Claude Code**：`npm install -g @agentclientprotocol/claude-agent-acp`（填适配器路径 `claude-agent-acp`，**不是 `claude` 本体**）。要用订阅登录得先装 CLI 并在终端跑一次 `claude` 完成登录——**Claude Desktop 登录态不作数**，它有自己的一套 auth；API key 档则直接填 key
  - **Codex**：`npm install -g @agentclientprotocol/codex-acp`（旧包 `@zed-industries/codex-acp` 已在 npm 废弃，先 `npm uninstall -g @zed-industries/codex-acp` 再装新包，两个包会抢同一个 `codex-acp` 命令；老的「锁版本 @0.9.5」建议随换包作废）
  - **OpenCode**：预设 agent，无需任何适配器包——插件直接拉起 `opencode acp`；凭据由 OpenCode 自己管（TUI 里 `/connect` 或命令行 `opencode auth login`，V2 存进服务端 SQLite 库，常规位置 `~/.local/share/opencode/opencode.db`）
  - **Gemini CLI**：注意 Google 定了 2026-06-18 切断账号登录（Pro/Ultra/免费档都受影响，整体转向 Antigravity CLI），之后个人开发者只剩**付费 API key / Vertex key** 这条路，组织账号另走 Code Assist 许可证
  - Qwen / Kiro / Mistral Vibe / Hermes：官方文档均有单页说明，自定义 agent 支持单文件接入

**能力**：Note Mentions（`@notename`）、Auto-Mention Mode、Image Attachments、Slash Commands、Tool Execution、Multi-Agent/Session、Chat Export（对话存成 markdown 笔记，聊天天然沉淀进 vault）、MCP Support（agent 用自己配的 MCP）。**2026-08 时的近期版本**：v0.12 新增 `` ```agent-client `` 内嵌聊天代码块、一键唤起按钮、`@` 提及的 wikilink 解析和 OpenCode/Mistral Vibe/Kiro/Hermes 预设；v0.11 新增 Session Manager 侧栏、API key 迁入 Obsidian Keychain。

**限制**：跑 npm 系 agent 需先装 CLI + ACP 适配器（命令行门槛）；文件系统访问跟 agent 走、**无 vault 沙箱**；移动端不支持。

### Copilot v4（免费核心 + 付费增强）

v4.0.0（2026-08-11）正式发布，release 原话：frontier agents——**Claude Code、Codex 和 opencode——现在原生跑在 Obsidian 里**。"Copilot is free and open source — bring your own AI."

**招牌特性**：
- **Agent Mode 免费档就有**：多 tab 多 agent 并行、Project Mode（每项目一份 `AGENTS.md`）、Quick Ask 就地内联提问；移动端 Agent 缺席但 Quick Chat / Commands / Quick Ask 都能用
- **Miyo 本地语义搜索**：免费，索引全在本机，PDF/EPUB 本地解析
- **Vault 沙箱 + Diff Review**（[v4 页](https://www.obsidiancopilot.com/en/v4) 原话）："Copilot limits each agent to your active vault… and nothing else on your computer."；每次写入都先以变更形式等你确认
- Skill / MCP 一次配置，opencode / CC / Codex 三 agent 共享
- Anthropic 计费警告：通过 Copilot 跑 CC 消耗你的 CC 额度

**价格**（[定价页](https://www.obsidiancopilot.com/en/pricing)，2026-08 核实）：Free $0（BYOK 含 Agent Mode）/ Lite $7.99/月（托管模型跑 opencode，有配额）/ **Plus $14.99/月 或 $139.99/年**（multi-agent 协作 `@claude @codex @opencode`、Symposium 发布、视频与社交平台技能）/ Self-Host Supporter $349.99 终身。和旧版最大区别：**agent 不再是付费墙后面的功能**。

### 对比 + 选型

| 维度 | Agent Client（社区） | Copilot v4 |
|---|---|---|
| 收费 | **免费** Apache-2.0 | Free（含 Agent Mode BYOK）；Plus $14.99/月 解锁 multi-agent 等 |
| 支持 agent | CC/Codex/Gemini/**OpenCode 预设**/Qwen/Kiro/任意 ACP（最广） | opencode/CC/Codex（3 个） |
| 文件权限 | 跟 agent 走，无沙箱 | **vault-only 沙箱** |
| 写操作审核 | 看 agent | **diff review 默认开** |
| Vault QA/RAG | 无（靠 agent 自搜或外接 MCP） | **有**（Vault QA + Miyo 本地语义搜索） |
| 移动端 | 不支持，桌面 only | 部分支持（Agent Mode 仅桌面，Quick Chat 可用） |
| MCP 配置 | agent 自带不重复 | 一次配三 agent 共享 |
| 目标用户 | hacker/开发者（已用 CC/Codex CLI） | 知识工作者/二脑党（要 RAG、要稳） |

**选型**：已有 CC/Codex 订阅、习惯终端、只想少切窗口 → **Agent Client**（免费、agent 全）；要 Vault QA / PDF / 联网 / diff review 省心 → **Copilot v4**（这些增强在 Plus）；只想要本地语义搜索 + 免费 agent → Copilot v4 Free 就够起步；企业/团队要沙箱 → Copilot v4 vault-only 模式更合规。

第三条路是本篇前半段的 Local REST API：agent 不必搬进 Obsidian，留在自己的终端里，通过内置 MCP 够到 vault。要「agent 就住在侧边栏」选上面两个，要「agent 留在原地、只给一个带护栏的通道」选 REST API。

## 参考来源

- [coddingtonbear/obsidian-local-rest-api README](https://raw.githubusercontent.com/coddingtonbear/obsidian-local-rest-api/main/README.md)，抓取 2026-11-24 · [交互式 API 文档](https://coddingtonbear.github.io/obsidian-local-rest-api/) · [Obsidian 社区插件页](https://community.obsidian.md/plugins/obsidian-local-rest-api/) · [安全公告 GHSA-66m9-r757-qvq7](https://github.com/coddingtonbear/obsidian-local-rest-api/security/advisories/GHSA-66m9-r757-qvq7)
- [manifest.json](https://raw.githubusercontent.com/coddingtonbear/obsidian-local-rest-api/main/manifest.json)，核实 2026-08-27
- CC Bun 证书链（Claude Code 官方仓库 issue）：[#24470](https://github.com/anthropics/claude-code/issues/24470) · [#20194](https://github.com/anthropics/claude-code/issues/20194) · [#72712](https://github.com/anthropics/claude-code/issues/72712)，核实 2026-08-27
- [mcp-remote（npm 包）](https://www.npmjs.com/package/mcp-remote) · [punkpeye/mcp-remote](https://github.com/punkpeye/mcp-remote) · Local REST API issue [#238](https://github.com/coddingtonbear/obsidian-local-rest-api/issues/238) · [#251](https://github.com/coddingtonbear/obsidian-local-rest-api/issues/251)（Windows SSE 断流），核实 2026-08-27
- [RAIT-09/obsidian-agent-client](https://github.com/RAIT-09/obsidian-agent-client) · [安装文档](https://rait-09.github.io/obsidian-agent-client/getting-started/) · [ACP 官网](https://agentclientprotocol.com/get-started/introduction)，核实 2026-08-27
- [Copilot v4.0.0 release notes](https://github.com/logancyang/obsidian-copilot/releases/tag/4.0.0) · [v4 页](https://www.obsidiancopilot.com/en/v4) · [定价](https://www.obsidiancopilot.com/en/pricing)，核实 2026-08-27
- Agent Client 各 agent 官方配置页：[Claude Code](https://rait-09.github.io/obsidian-agent-client/agent-setup/claude-code.html) / [Codex（含旧包迁移）](https://rait-09.github.io/obsidian-agent-client/agent-setup/codex.html) / [OpenCode](https://rait-09.github.io/obsidian-agent-client/agent-setup/opencode.html) / [Gemini CLI 停服公告](https://rait-09.github.io/obsidian-agent-client/announcements/gemini-cli-deprecation.html)，核实 2026-08-27

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
