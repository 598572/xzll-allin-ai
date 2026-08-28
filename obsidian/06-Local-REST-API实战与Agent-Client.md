# Local REST API 实战踩坑 + Agent Client

> 配合 [coddingtonbear/obsidian-local-rest-api](https://github.com/coddingtonbear/obsidian-local-rest-api) README + 官方文档 + CC issues 核实，核实日期 2026-08-27。

你在 [03-MCP与RAG知识库](./03-MCP与RAG知识库.md) 里配好了 MCP，满心以为能用——结果 Claude Code 一调 Obsidian 报 `UNABLE_TO_GET_ISSUER_CERT`，卡在证书上，一度想放弃。这篇就是为这种「配置都对了却不通」的时刻准备的：把 Local REST API 的坑一个个趟平，再把两个「把 coding agent 搬进 Obsidian」的方案讲透。

[03](./03-MCP与RAG知识库.md) 讲了 MCP server 对比和架构。这篇深挖两个高价值点：**Local REST API 从装到 CC 真用的端到端踩坑**（含 CC v2.1.17+ 切 Bun runtime 后不读 macOS keychain 的证书链）+ **Agent Client 插件**（把 CC/OC/Codex 塞进 Obsidian）vs Copilot v4。

## ① Local REST API 端到端踩坑

### 装插件 + 拿 key + 证书

- 插件全名 **"Local REST API with MCP"**，当前 **v5.1.0**（2026-08-01），`minAppVersion` 提到 **1.13.1**（Obsidian 1.13 已全量公开，先升本体再升插件；旧本体用户装不上时看 release notes 的版本配套说明）
- 装：Settings → Community plugins → Browse → "Local REST API" → Install → Enable
- **桌面端独占**：`manifest.json` 里 `"isDesktopOnly": true`，**移动端装不了**
- API key：Settings → Local REST API 面板直接显示（5.1 起 key、授权头、连接 URL 都带复制按钮）
- 自签证书：从 `https://127.0.0.1:27124/obsidian-local-rest-api.crt` 下载，或设置面板下载

### 端点表（注意尾斜杠）

| 用途 | 地址 |
|---|---|
| HTTPS REST | `https://127.0.0.1:27124/`（默认开，自签） |
| HTTP REST | `http://127.0.0.1:27123/`（**默认关**，要手动开） |
| HTTPS MCP | `https://127.0.0.1:27124/mcp/`（**带尾斜杠**） |
| HTTP MCP | `http://127.0.0.1:27123/mcp/` |
| 证书下载 | `https://127.0.0.1:27124/obsidian-local-rest-api.crt` |

README 所有示例都带 `/mcp/` 尾斜杠，照做最稳。

**16 个 MCP tools**：`vault_list/read/write/append/patch/delete/move/copy`、`vault_get_document_map`、`active_file_get_path`、`search_query`（JsonLogic）、`search_simple`（全文）、`tag_list`、`command_list/execute`、`open_file`。（5.x 起 `periodic_note_get_path` 移除——周期笔记改由作者的配套插件 **Local REST API - Periodic Notes**（官方目录在架）恢复；新增 `vault_copy`。tools 清单随版本会动，以连接后 `tools/list` 为准。MCP 端点同时服务 stateless `2026-07-28` 协议修订和 `2024-10-07`~`2025-11-25` 的 sessionful 修订，新老客户端都能连。）

### Claude Code 接

```bash
claude mcp add --transport http obsidian https://127.0.0.1:27124/mcp/ \
  --header "Authorization: Bearer YOUR_API_KEY"
```

### ⚠️ 核心踩坑：CC v2.1.17+ 切 Bun runtime，不读 macOS keychain

这是一条硬核踩坑链：

- **CC v2.1.17 起从 npm/Node 切到 native + Bun runtime**（[issue #24470](https://github.com/anthropics/claude-code/issues/24470) 原话："The SSL certificate issue was introduced in v2.1.17, which is when Claude Code switched from the npm/Node.js build to the native installer using the Bun runtime. Last working version was v2.1.16."）
- **Bun 不读 macOS keychain**（[issue #20194](https://github.com/anthropics/claude-code/issues/20194) "Native Claude Code not using system certs on MacOS"，open）
- **`NODE_EXTRA_CA_CERTS` 在 Bun 上不可靠**（[issue #72712](https://github.com/anthropics/claude-code/issues/72712) 实测：设了日志显示 "Appended extra certificates" 但仍 `UNABLE_TO_GET_ISSUER_CERT`）

**两条出路（按推荐度）**：

**出路 1（README 官方推荐，最稳）—— 改用 HTTP 端点**：
```
Settings → Local REST API → Enable non-encrypted (HTTP) server
CC 里 URL 改成 http://127.0.0.1:27123/mcp/
```
README 原话："If trusting a self-signed certificate is not possible in your environment, you can connect insecurely using http://127.0.0.1:27123/mcp/"。代价：API key 走明文，但 127.0.0.1 本机回环暴露面很小。

**出路 2（强制 HTTPS）—— `NODE_EXTRA_CA_CERTS` + `NODE_OPTIONS=--use-openssl-ca`，对 Node 版 CC 有效，native/Bun 不保证**：
```bash
curl -k -o ~/.obsidian-local-rest-api.crt https://127.0.0.1:27124/obsidian-local-rest-api.crt
echo 'export NODE_EXTRA_CA_CERTS="$HOME/.obsidian-local-rest-api.crt"' >> ~/.zshrc
echo 'export NODE_OPTIONS="--use-openssl-ca"' >> ~/.zshrc
launchctl setenv NODE_EXTRA_CA_CERTS "$HOME/.obsidian-local-rest-api.crt"
launchctl setenv NODE_OPTIONS "--use-openssl-ca"
```
源 [issue #24470](https://github.com/anthropics/claude-code/issues/24470) body："The Claude Code CLI (v2.1.37) works fine after setting NODE_EXTRA_CA_CERTS and NODE_OPTIONS='--use-openssl-ca' in .zshrc. However, Cowork (launched from the Claude desktop app) does not respect these."

**为什么别用 `NODE_TLS_REJECT_UNAUTHORIZED=0`**：核弹级开关，**全局关掉整个 CC 进程的 TLS 校验**——不只 Obsidian 一个连接，调 Anthropic API、WebFetch、其它 MCP 全不验证，任何中间人都能伪造证书劫持。CC issue 区无人推荐此开关。金句：**「为了修一扇窗把整栋楼的门锁都卸了」**。

![本地 REST API 证书问题决策树：遇到 UNABLE_TO_GET_ISSUER_CERT 时两条出路——装系统根证书信任链（首选）或禁用证书校验（仅限本地），红线是别全局关 TLS](../assets/cert-decision-tree.png)

*图：证书问题两条出路——装根证书信任链是首选，禁校验只兜底本地，全局关 TLS 是红线。*

**验证接通**：`claude mcp list` 看 obsidian 状态非 failed；进会话 `/mcp` 看到工具列表。

### Claude Desktop 接（mcp-remote 桥）

Claude Desktop 不支持原生 HTTP MCP，用 [mcp-remote](https://github.com/punkpeye/mcp-remote) 桥（仓库已转移，npm 包名不变）。配置：macOS `~/Library/Application Support/Claude/claude_desktop_config.json`：

```json
{
  "mcpServers": {
    "obsidian": {
      "command": "npx",
      "args": ["mcp-remote@latest", "https://127.0.0.1:27124/mcp/", "--header", "Authorization: Bearer YOUR_API_KEY"]
    }
  }
}
```

**Windows 踩坑**（mcp-remote README）：args 里带空格的 `Authorization: Bearer xxx` 被 npx mangle，用 env 绕：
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

### 在 CC 里真用（5 个用法 prompt）

1. **搜笔记**：「搜 vault 里所有提到 'spaced repetition' 的笔记，列前 10 条」→ `search_simple`
2. **读笔记当上下文**：「读 `Projects/example-project/im-design.md`，基于内容回答它用了哪几个状态管理方案」→ `vault_read`
3. **新建笔记**：「把我们讨论的 Obsidian+MCP 方案整理成笔记存到 `AI/MCP/接入笔记.md`，frontmatter 加 tags 和 created」→ `vault_write`
4. **patch frontmatter**：「把 `Inbox/` 下所有 `status: draft` 的笔记改成 `status: published`」→ `vault_list` + `search_query`（JsonLogic 筛 frontmatter）+ `vault_patch`。v5.0 起 PATCH 指令是一个 JSON body：`{ "targetType": "frontmatter", "target": ["status"], "operation": "replace", "content": "published" }`；旧的请求头拼法仍兼容但已弃用，计划 6.0 移除，新脚本直接写 JSON
5. **跨笔记串联**：「分析 `Concepts/Agent.md` 和 `Concepts/MCP.md` 的关联，给双链建议」→ `vault_read` 两篇 + `tag_list` + `vault_get_document_map` + `vault_patch`（append 双链）

### 踩坑大表（8 条）

| # | 坑 | 症状 | 根因/解法 | 源 |
|---|---|---|---|---|
| 1 | 证书信任 | `UNABLE_TO_GET_ISSUER_CERT` | 见上，首选 HTTP 端点 | [#24470](https://github.com/anthropics/claude-code/issues/24470) |
| 2 | 端口占用 | 27124/27123 连不上 | `lsof -i :27124` | [#238](https://github.com/coddingtonbear/obsidian-local-rest-api/issues/238) |
| 3 | API key 复制错 | 401 | 核长度，去首尾空格；Windows 用 env 绕 | mcp-remote README |
| 4 | CC Bun 不读 keychain | 同 #1 | native 版通病 | [#20194](https://github.com/anthropics/claude-code/issues/20194) |
| 5 | Obsidian 没开/插件没 enable | 拒连 | 先 `curl -k https://127.0.0.1:27124/` 确认服务在 | README |
| 6 | 移动端连不到 | 装不了插件 | `isDesktopOnly: true` | manifest.json |
| 7 | HTTP 要手动开 | 连 27123 不通 | Settings → Enable non-encrypted server | README |
| 8 | URL 漏尾斜杠 | 握手异常 | 一律 `/mcp/` 带斜杠 | README |

## ② Agent Client 插件 vs Copilot v4

两者都把 coding agent（CC/OC/Codex）搬进 Obsidian，但路线不同。

### Agent Client（Apache-2.0，当前 0.12.1）

基于开放标准 **ACP（Agent Client Protocol）**（JSON-RPC 2.0 over stdin/stdout），类比「AI coding agent 的 LSP」。官网 [agentclientprotocol.com](https://agentclientprotocol.com/get-started/introduction)，2025-08 随 Gemini CLI 发布，9 月 Claude Code 接入。社区热度很高：官方注册表下载 24 万+（2026-08 快照）。

**核心价值**：把 Claude Code / Codex / Gemini CLI / **OpenCode**（已是预设 agent）/ Qwen Code / Kiro 等 ACP 兼容 agent 装进 Obsidian 侧边栏，agent 天然理解 vault 结构、`@note` 引用笔记。要求 **Obsidian ≥1.11.4**（Keychain 存 API key）；Node.js **只在跑 npm 系 agent 时才需要**，独立二进制 agent 免装。

**装 + 加 agent**（[官方安装文档](https://rait-09.github.io/obsidian-agent-client/getting-started/)）：
- 三种装法：社区插件商店 / BRAT / 手动
- 加 agent：
  - **Claude Code**：`npm install -g @agentclientprotocol/claude-agent-acp`（填适配器路径 `claude-agent-acp`，**不是 `claude` 本体**）。要用订阅登录得先装 CLI 并在终端跑一次 `claude` 完成登录——**Claude Desktop 登录态不作数**，它有自己的一套 auth；API key 档则直接填 key
  - **Codex**：`npm install -g @agentclientprotocol/codex-acp`（⚠️ 旧包 `@zed-industries/codex-acp` 已在 npm 废弃，先 `npm uninstall -g @zed-industries/codex-acp` 再装新包，两个包会抢同一个 `codex-acp` 命令；老的「锁版本 @0.9.5」建议随换包作废）
  - **OpenCode**：预设 agent，无需任何适配器包——插件直接拉起 `opencode acp`；凭据由 OpenCode 自己管（TUI 里 `/connect` 或命令行 `opencode auth login`，存 `~/.local/share/opencode/auth.json`）
  - **Gemini CLI**：注意 Google 定了 2026-06-18 切断账号登录（Pro/Ultra/免费档都受影响，整体转向 Antigravity CLI），之后只有**付费 API key** 这条路还通
  - Qwen / Kiro / Mistral Vibe / Hermes：官方文档均有单页说明，自定义 agent 支持单文件接入

**能力**：Note Mentions（`@notename`）、Auto-Mention Mode、Image Attachments、Slash Commands、Tool Execution、Multi-Agent/Session、Chat Export（对话存成 markdown 笔记，聊天天然沉淀进 vault）、MCP Support（agent 用自己配的 MCP）。**近期版本**：v0.12（2026-08）新增 `` ```agent-client `` 内嵌聊天代码块、一键唤起按钮、`@` 提及的 wikilink 解析和 OpenCode/Mistral Vibe/Kiro/Hermes 预设；v0.11 新增 Session Manager 侧栏、API key 迁入 Obsidian Keychain。

**限制**：跑 npm 系 agent 需先装 CLI + ACP 适配器（命令行门槛）；文件系统访问跟 agent 走、**无 vault 沙箱**；移动端不支持。

### Copilot v4（免费核心 + 付费增强）

v4.0.0（2026-08-11）正式发布，release 原话：frontier agents——**Claude Code、Codex 和 opencode——现在原生跑在 Obsidian 里**。"Copilot is free and open source — bring your own AI."

**招牌特性**：
- **Agent Mode 免费档就有**：多 tab 多 agent 并行、Project Mode（每项目一份 `AGENTS.md`）、Quick Ask 就地内联提问；移动端 Agent 缺席但 Quick Chat / Commands / Quick Ask 都能用
- **Miyo 本地语义搜索**：免费，索引全在本机，PDF/EPUB 本地解析
- **Vault 沙箱 + Diff Review**（[v4 页](https://www.obsidiancopilot.com/en/v4) 原话）："Copilot limits each agent to your active vault… and nothing else on your computer."；每次写入都先以变更形式等你确认
- Skill / MCP 一次配置，opencode / CC / Codex 三 agent 共享
- ⚠️ Anthropic 计费警告：通过 Copilot 跑 CC 消耗你的 CC 额度

**价格**（[定价页](https://www.obsidiancopilot.com/en/pricing)，2026-08 核实）：Free $0（BYOK 含 Agent Mode）/ Lite $7.99/月（托管模型跑 opencode，有配额）/ **Plus $14.99/月 或 $139.99/年**（multi-agent 协作 `@claude @codex @opencode`、Symposium 发布、YouTube/X 技能）/ Self-Host Supporter $349.99 终身。和旧版最大区别：**agent 不再是付费墙后面的功能**。

### 对比 + 选型

| 维度 | Agent Client（社区） | Copilot v4 |
|---|---|---|
| 收费 | **免费** Apache-2.0 | Free（含 Agent Mode BYOK）；Plus $14.99/月 解锁 multi-agent 等 |
| 支持 agent | CC/Codex/Gemini/**OpenCode 预设**/Qwen/Kiro/任意 ACP（最广） | opencode/CC/Codex（3 个） |
| 文件权限 | 跟 agent 走，无沙箱 | **vault-only 沙箱** |
| 写操作审核 | 看 agent | **diff review 默认开** |
| Vault QA/RAG | 无（靠 agent 自搜或外接 MCP） | **有**（Vault QA + Miyo 本地语义搜索） |
| 移动端 | ❌ 桌面 only | 部分 ✅（Agent Mode 仅桌面，Quick Chat 可用） |
| MCP 配置 | agent 自带不重复 | 一次配三 agent 共享 |
| 目标用户 | hacker/开发者（已用 CC/Codex CLI） | 知识工作者/二脑党（要 RAG、要稳） |

**选型**：已有 CC/Codex 订阅、习惯终端、只想少切窗口 → **Agent Client**（免费、agent 全）；要 Vault QA / PDF / 联网 / diff review 省心 → **Copilot v4**（这些增强在 Plus）；只想要本地语义搜索 + 免费 agent → Copilot v4 Free 就够起步；企业/团队要沙箱 → Copilot v4 vault-only 模式更合规。

## 参考来源

- [coddingtonbear/obsidian-local-rest-api](https://github.com/coddingtonbear/obsidian-local-rest-api) · [API 文档](https://coddingtonbear.github.io/obsidian-local-rest-api/) · [manifest.json](https://raw.githubusercontent.com/coddingtonbear/obsidian-local-rest-api/main/manifest.json)
- CC Bun 证书链：[issue #24470](https://github.com/anthropics/claude-code/issues/24470) · [#20194](https://github.com/anthropics/claude-code/issues/20194) · [#72712](https://github.com/anthropics/claude-code/issues/72712)
- [punkpeye/mcp-remote](https://github.com/punkpeye/mcp-remote) · [issue #251](https://github.com/coddingtonbear/obsidian-local-rest-api/issues/251)（Windows SSE 断流）
- [RAIT-09/obsidian-agent-client](https://github.com/RAIT-09/obsidian-agent-client) · [安装文档](https://rait-09.github.io/obsidian-agent-client/getting-started/) · [ACP 官网](https://agentclientprotocol.com/get-started/introduction)
- [Copilot v4.0.0 release notes](https://github.com/logancyang/obsidian-copilot/releases/tag/4.0.0) · [v4 页](https://www.obsidiancopilot.com/en/v4) · [定价](https://www.obsidiancopilot.com/en/pricing)
- Agent Client 各 agent 官方配置页：[Claude Code](https://rait-09.github.io/obsidian-agent-client/agent-setup/claude-code.html) / [Codex（含旧包迁移）](https://rait-09.github.io/obsidian-agent-client/agent-setup/codex.html) / [OpenCode](https://rait-09.github.io/obsidian-agent-client/agent-setup/opencode.html) / [Gemini CLI 停服公告](https://rait-09.github.io/obsidian-agent-client/announcements/gemini-cli-deprecation.html)

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
