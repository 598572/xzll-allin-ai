# Local REST API 实战踩坑 + Agent Client

> 配合 [coddingtonbear/obsidian-local-rest-api](https://github.com/coddingtonbear/obsidian-local-rest-api) README + CC issues 核实，核实日期 2026-07-07。

[03-MCP与RAG知识库](./03-MCP与RAG知识库.md) 讲了 MCP server 对比和架构。这篇深挖两个高价值点：**Local REST API 从装到 CC 真用的端到端踩坑**（含 CC v2.1.17+ 切 Bun runtime 后不读 macOS keychain 的证书链）+ **Agent Client 插件**（把 CC/OC/Codex 塞进 Obsidian）vs Copilot v4。

## ① Local REST API 端到端踩坑

### 装插件 + 拿 key + 证书

- 插件全名 **"Local REST API with MCP"**（Adam Coddington），当前 4.1.3，`minAppVersion: 1.4.0`
- 装：Settings → Community plugins → Browse → "Local REST API" → Install → Enable
- **桌面端独占**：`manifest.json` 里 `"isDesktopOnly": true`，**移动端装不了**
- API key：Settings → Local REST API 面板直接显示
- 自签证书：从 `https://127.0.0.1:27124/obsidian-local-rest-api.crt` 下载，或设置面板 "Download certificate"

### 端点表（注意尾斜杠）

| 用途 | 地址 |
|---|---|
| HTTPS REST | `https://127.0.0.1:27124/`（默认开，自签） |
| HTTP REST | `http://127.0.0.1:27123/`（**默认关**，要手动开） |
| HTTPS MCP | `https://127.0.0.1:27124/mcp/`（**带尾斜杠**） |
| HTTP MCP | `http://127.0.0.1:27123/mcp/` |
| 证书下载 | `https://127.0.0.1:27124/obsidian-local-rest-api.crt` |

README 所有示例都带 `/mcp/` 尾斜杠，照做最稳。

**16 个 MCP tools**：`vault_list/read/write/append/patch/delete/move`、`vault_get_document_map`、`active_file_get_path`、`periodic_note_get_path`、`search_query`（JsonLogic）、`search_simple`（全文）、`tag_list`、`command_list/execute`、`open_file`。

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

**验证接通**：`claude mcp list` 看 obsidian 状态非 failed；进会话 `/mcp` 看到工具列表。

### Claude Desktop 接（mcp-remote 桥）

Claude Desktop 不支持原生 HTTP MCP，用 [mcp-remote](https://github.com/geelen/mcp-remote) 桥。配置：macOS `~/Library/Application Support/Claude/claude_desktop_config.json`：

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
4. **patch frontmatter**：「把 `Inbox/` 下所有 `status: draft` 的笔记改成 `status: published`」→ `vault_list` + `search_query`（JsonLogic 筛 frontmatter）+ `vault_patch`（Target-Type: frontmatter, replace）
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

### Agent Client（RAIT-09，Apache-2.0）

基于 **ACP（Agent Client Protocol）**——Zed Industries 主导的开放标准（JSON-RPC 2.0 over stdin/stdout），类比「AI coding agent 的 LSP」。官网 [agentclientprotocol.com](https://agentclientprotocol.com/get-started/introduction)，2025-08 随 Gemini CLI 发布，9 月 Claude Code 接入。

**核心价值**：把 Claude Code / Codex / Gemini CLI / **OpenCode** / Qwen Code / Kiro 等 ACP 兼容 agent 装进 Obsidian 侧边栏，agent 天然理解 vault 结构、`@note` 引用笔记。

**装 + 加 agent**（[官方安装文档](https://rait-09.github.io/obsidian-agent-client/getting-started/)）：
- 三种装法：社区插件商店 / BRAT / 手动
- 前置 Node.js。加 agent：
  - **Claude Code**：`npm install -g @agentclientprotocol/claude-agent-acp`（填适配器路径**不是 `claude` 本体**）
  - **Codex**：`npm install -g @zed-industries/codex-acp`（⚠️ `@zed-industries` 不是 `@agentclientprotocol`；卡住锁版本 `@0.9.5`，[Issue #174](https://github.com/RAIT-09/obsidian-agent-client/issues/174)）
  - Gemini CLI / OpenCode / Qwen / Kiro：单文件配置

**能力**：Note Mentions（`@notename`）、Auto-Mention Mode、Image Attachments、Slash Commands、Tool Execution、Multi-Agent/Session、Chat Export（对话存成 markdown 笔记，聊天天然沉淀进 vault）、MCP Support（agent 用自己配的 MCP）。

**限制**：agent 跑本机需先装 CLI + ACP 适配器（命令行门槛）；文件系统访问跟 agent 走、**无 vault 沙箱**；移动端不支持（依赖 Node+CLI）。

### Copilot v4（Brevilabs，Plus $14.99/月）

v4 营销页原话："Copilot v4 is a complete revamp of agent mode. Run the most capable agents available — **opencode, Claude Code, or Codex** — natively inside your vault."

**招牌特性**：
- **Vault 沙箱**："Copilot limits each agent to your active vault before it starts. It can read and change notes there, and nothing else on your computer."
- **Diff Review 默认开**："Every write — create, rename, modify, delete — waits as a change you can read before it touches a note."
- Skill / MCP 一次配置三 agent 共享（opencode / CC / Codex）
- First-party 离线：指向本地 Ollama / LM Studio
- ⚠️ Anthropic 计费警告：通过 Copilot 跑 CC 会消耗你的 CC 额度

**价格**：Free $0（BYOK，仅 Markdown，**无 agent / 无 tool use**）/ **Plus $14.99/月** 或 $139.99/年 / Self-Host Supporter $349.99 终身。

### 对比 + 选型

| 维度 | Agent Client（社区） | Copilot v4（Brevilabs） |
|---|---|---|
| 收费 | **免费** Apache-2.0 | Free 受限 + **Plus $14.99/月** |
| 支持 agent | CC/Codex/Gemini/**OpenCode**/Qwen/Kiro/任意 ACP（最广） | opencode/CC/Codex（3 个） |
| 文件权限 | 跟 agent 走，无沙箱 | **vault-only 沙箱** |
| 写操作审核 | 看 agent | **强制 diff review 默认开** |
| Vault QA/RAG | 无（靠 agent） | **有**（Basic + Plus 高级） |
| 移动端 | ❌ 桌面 only | ✅ |
| MCP 配置 | agent 自带不重复 | 一次配三 agent 共享 |
| 目标用户 | hacker/开发者（已用 CC/Codex CLI） | 知识工作者/二脑党（要 RAG、要稳） |

**选型**：已有 CC/Codex 订阅、习惯终端、只想少切窗口 → **Agent Client**（免费、agent 全）；要 Vault QA / PDF / 联网 / diff review 省心 → **Copilot v4 Plus**；完全本地隐私 → Copilot v4 + Ollama，或 Agent Client + 本地 agent；企业/团队要沙箱 → Copilot v4 vault-only 模型更合规。

## 参考来源

- [coddingtonbear/obsidian-local-rest-api](https://github.com/coddingtonbear/obsidian-local-rest-api) · [API 文档](https://coddingtonbear.github.io/obsidian-local-rest-api/) · [manifest.json](https://raw.githubusercontent.com/coddingtonbear/obsidian-local-rest-api/main/manifest.json)
- CC Bun 证书链：[issue #24470](https://github.com/anthropics/claude-code/issues/24470) · [#20194](https://github.com/anthropics/claude-code/issues/20194) · [#72712](https://github.com/anthropics/claude-code/issues/72712)
- [geelen/mcp-remote](https://github.com/geelen/mcp-remote) · [issue #251](https://github.com/coddingtonbear/obsidian-local-rest-api/issues/251)（Windows SSE 断流）
- [RAIT-09/obsidian-agent-client](https://github.com/RAIT-09/obsidian-agent-client) · [安装文档](https://rait-09.github.io/obsidian-agent-client/getting-started/) · [ACP 官网](https://agentclientprotocol.com/get-started/introduction)
- [Copilot v4](https://www.obsidiancopilot.com/en/v4) · [定价](https://www.obsidiancopilot.com/en/pricing)
