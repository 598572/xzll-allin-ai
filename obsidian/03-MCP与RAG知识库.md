# Obsidian + MCP + RAG：把 vault 变成 AI 知识库

> 配合各 MCP server 的 GitHub README + 官方文档核实，核实日期 2026-07。MCP 生态更新极快，配置以仓库 README 最新版为准。

本篇是 Obsidian 和本仓库的 OpenCode/Claude Code 章节的**最强连接点**：通过 MCP，让 CC/OC 直接读写你的 vault；通过 RAG，让 vault 变成可问答的 AI 知识库。

## ① 三个关键结论（先记住）

1. **Local REST API v4.0+ 自带 MCP 端点**——不再需要任何第三方 bridge。这是 2025 年以来的范式转移：过去所有「Obsidian MCP server」本质都是这个 REST API 的桥，现在桥被官方收编进了插件本体（[coddingtonbear/obsidian-local-rest-api](https://github.com/coddingtonbear/obsidian-local-rest-api)）。
2. **Copilot v4 原生集成 OpenCode / Claude Code / Codex**——Obsidian 不再只是「被 CC 读的客体」，而是 CC 的**宿主**。这是本仓库的 OpenCode/Claude Code 章节与 Obsidian 的天然桥梁。
3. **`mark3dlabs/obsidian-mcp` 不存在**——多路搜索（GitHub / smithery）查无此仓库，应为记忆错误。真正主流的 MCP server 见 ②。

## ② Obsidian MCP server 对比（核实存在性，2026-07）

| 仓库 / 形态 | 能力 | 前置 | 链接 |
|---|---|---|---|
| **coddingtonbear/obsidian-local-rest-api**（v4.0+，**官方 MCP 内置**） | 从 OpenAPI spec 动态生成 MCP tools：搜索/读/写 note、管理 tag、命令面板；16 个内置 tool | 无（插件本体，自签证书） | [GitHub](https://github.com/coddingtonbear/obsidian-local-rest-api) |
| **cyanheads/obsidian-mcp-server**（npm/bun，TS） | **14 Tools + 3 Resources**：读/写/精改 note、tag、frontmatter、BM25 Omnisearch、JSONLogic、命令面板、folder 权限、human-in-the-loop 删确认；STDIO + Streamable HTTP + Docker + JWT/OAuth | Local REST API 插件 v4.0+ | [GitHub](https://github.com/cyanheads/obsidian-mcp-server) |
| **MarkusPfundstein/mcp-obsidian**（uvx Python） | 7 个 tool：`list_files_in_vault/dir`、`get_file_contents`、`search`、`patch/append_content`、`delete_file` | Local REST API 插件 + API key | [GitHub](https://github.com/MarkusPfundstein/mcp-obsidian) |
| **aaronsb/obsidian-mcp-plugin**（社区插件 "Semantic Notes Vault MCP"） | **8 个语义 tool 组**：vault/edit/view/graph/workflow/dataview/bases/system；强调**知识图谱遍历**而非单文件；多 vault 端口隔离 | 无外部进程（插件内嵌 HTTP server） | [GitHub](https://github.com/aaronsb/obsidian-mcp-plugin) |
| **jacksteamdev/obsidian-mcp-tools**（社区插件） | vault 读、semantic search、Templater 模板执行 | Local REST API（必）；Smart Connections + Templater（推荐） | [GitHub](https://github.com/jacksteamdev/obsidian-mcp-tools) |

**选型**：
- **最快跑通** → Local REST API v4.0+（无 bridge，原生）
- **最全功能 + 企业级权限/审计** → `cyanheads/obsidian-mcp-server`（folder 权限、Omnisearch、Docker）
- **知识图谱语义导航** → `aaronsb/obsidian-mcp-plugin`（graph traversal）
- **已在用 Smart Connections + Templater** → `jacksteamdev/obsidian-mcp-tools`

## ③ MCP 配置示例（照 GitHub README）

### 路线 A：Local REST API v4.0+ 原生 MCP（推荐，最简）

前置：Obsidian 装 Local REST API 插件，复制 API key。

**Claude Code**：

```bash
claude mcp add --transport http obsidian https://127.0.0.1:27124/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```

**Cursor**（`~/.cursor/mcp.json`）：

```json
{
  "mcpServers": {
    "obsidian": {
      "url": "https://127.0.0.1:27124/mcp/",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

**Claude Desktop**：不支持原生 HTTP，用 `mcp-remote` 桥接（[README](https://github.com/coddingtonbear/obsidian-local-rest-api) 给了完整 JSON）。

> ⚠️ **自签证书**：HTTPS 端点用自签证书，**Claude Code 跑在 Bun 上、不读 macOS keychain**，必须信任证书：
> ```bash
> export NODE_EXTRA_CA_CERTS=/path/to/vault/.obsidian/plugins/.../certificates/default.crt
> launchctl setenv NODE_EXTRA_CA_CERTS /path/to/vault/.obsidian/plugins/.../certificates/default.crt
> ```
> **别用 `NODE_TLS_REJECT_UNAUTHORIZED=0`**——会全局关掉 TLS 校验。

### 路线 B：cyanheads/obsidian-mcp-server（功能最全，STDIO + npx）

```json
{
  "mcpServers": {
    "obsidian-mcp-server": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "obsidian-mcp-server@latest"],
      "env": {
        "MCP_TRANSPORT_TYPE": "stdio",
        "OBSIDIAN_API_KEY": "your-local-rest-api-key"
      }
    }
  }
}
```

HTTP 模式：`MCP_TRANSPORT_TYPE=http OBSIDIAN_API_KEY=... bun run start:http`（默认 `http://127.0.0.1:3010/mcp`）。

### 路线 C：MarkusPfundstein/mcp-obsidian（uvx，最简 Python）

```json
{
  "mcpServers": {
    "mcp-obsidian": {
      "command": "uvx",
      "args": ["mcp-obsidian"],
      "env": {
        "OBSIDIAN_API_KEY": "<your-key>",
        "OBSIDIAN_HOST": "127.0.0.1",
        "OBSIDIAN_PORT": "27124"
      }
    }
  }
}
```

> CC 和 Claude Desktop 共用 MCP 配置格式——本仓库讲 `.mcp.json` 的章节可直接拿 Obsidian server 当实战案例，读者改个 vault 路径/key 就能跑。

## ④ RAG / 向量方案对比

| 方案 | embedding 模型 | 本地/云 | 向量存储 | 链接 |
|---|---|---|---|---|
| **Smart Connections** | 默认本地（transformers.js / HuggingFace 经 `smart-embed-model` 适配器；可切 Jina-v2-small-2k） | 本地优先 | vault 内 `.smart-env/` 的 `.ajson`（可直接喂 ChatGPT） | [GitHub](https://github.com/brianpetro/obsidian-smart-connections) · [Smart Principles](https://smartconnections.app/smart-principles/) |
| **Copilot Vault QA** | Settings 选：OpenAI `text-embedding-3-small`（默认）/ Google / Cohere / **本地 Ollama / LM Studio**（任意兼容端点） | 云或本地 | 本地索引库（LangChain 向量抽象）；**切 embedding 模型必须重建索引**，否则维度不匹配报错 | [Vault QA 文档](https://www.obsidiancopilot.com/docs/vault-qa) |
| **Copilot Plus（付费）** | 同上 + 更强 RAG、agentic tool calling、多模态 | 混合 | Brevilabs 后端（仅 `@` 触发文件转换时上传，处理即弃） | [v4 页](https://www.obsidiancopilot.com/en/v4) |
| **Ollama 本地 embedding**（自建） | `nomic-embed-text`（768 维）/ `mxbai-embed-large`（1024 维，MTEB 更高）/ BGE-M3（中文常用） | 全本地 | 经 OpenAI 兼容 API 喂 Copilot / 自建 | [nomic-embed-text](https://ollama.com/library/nomic-embed-text) · [mxbai-embed-large](https://ollama.com/library/mxbai-embed-large) |

**全量 vault 向量化的权衡**（Vault QA 官方要点）：
- 大 vault 索引耗时，**付费 embedding 会产生费用**——Copilot 提供 "Count total tokens" 命令先估成本
- **本地 embedding（Ollama 等）省成本、护隐私，但更慢、召回质量略低**
- OpenAI 在召回质量上仍显著优于本地（社区共识），但本地零 API 费

## ⑤ 端到端架构

```
[Obsidian vault 本地 Markdown]
        │
        │ ① 插件层（三选一）
        ├─ Local REST API v4.0+        ─→ 内置 MCP @ :27124/mcp（推荐）
        ├─ aaronsb/obsidian-mcp-plugin ─→ 内置 HTTP MCP @ :3001/mcp（语义图谱）
        └─ Local REST API + 外挂 bridge ─→ cyanheads / MarkusPfundstein / jacksteamdev
        │
        │ ② MCP 传输（stdio / Streamable HTTP）
        │
[Claude Code / Claude Desktop / OpenCode]
        │  通过 .mcp.json 或 `claude mcp add` 注册
        │  拿到 obsidian_* tools：读/写/搜/改 note、tag、frontmatter
        │
        │ ③ RAG 增强层（两条路径）
        ├─ 路径 A：MCP server 自带搜索（cyanheads 支持 BM25 Omnisearch；aaronsb 支持语义搜索）
        └─ 路径 B：Obsidian 内跑 Smart Connections / Copilot Vault QA
                  预先 embedding 全 vault → CC 通过 MCP 拉笔记 → 当问答上下文
        │
        │ ④ 应用层
   "总结我上周的会议笔记" / "找出心理学和哲学笔记的关联" / "新建笔记链接我的 Y 想法"
```

**实战最小路径**（适合终端工作流读者）：
1. Obsidian 装 Local REST API（v4.0+），复制 key
2. `claude mcp add --transport http obsidian https://127.0.0.1:27124/mcp --header "Authorization: Bearer <key>"`（配 `NODE_EXTRA_CA_CERTS` 信自签证书）
3. 在 CC 里直接说「用 obsidian 工具搜我笔记里关于 X 的内容」→ CC 调 `obsidian_search_notes` → 拿原文当上下文 → 答

**RAG 升级路径**（笔记上千条时）：
- 在 Obsidian 里装 Copilot（Free），Vault QA 模式用 Ollama `nomic-embed-text` 离线 embedding 全 vault
- CC 仍走 MCP 读原文，但可让 CC 先调 Copilot 检索结果再深读 → 两段式召回

## ⑥ 与本仓库章节的连接（Obsidian 当 CC/OC 外挂知识库）

1. **CC + MCP 直读 vault**（最轻量）：CC 在做项目时能 `@obsidian` 拉你的笔记当上下文——**把个人知识库变成项目的「长期记忆」**。例如接手一个存量项目时，CC 能直接搜你过去的项目复盘笔记。

2. **Copilot v4 原生跑 CC/OC**（最强直连，2025 下半年起）：Copilot v4 把 **opencode、Claude Code、Codex** 当 agent 内嵌进 Obsidian，针对知识工作调优。来源：[obsidiancopilot.com/v4](https://www.obsidiancopilot.com/v4)、[Obsidian 论坛 Agent Client 插件](https://forum.obsidian.md/t/new-plugin-agent-client-bring-claude-code-codex-gemini-cli-inside-obsidian/108448)。

3. **Agent Client 插件**（社区，MIT）：把 Claude Code / Codex / Gemini CLI / **OpenCode** / Qwen Code 等 ACP 兼容 agent 装进 Obsidian，加新 agent 只需单文件——与 OpenCode 终端工作流直接呼应。

4. **`.mcp.json` 一致性**：CC 和 Claude Desktop 共用配置格式，本仓库讲 `.mcp.json` 的章节可直接用 Obsidian server 当实战案例。

## 参考来源

**MCP server**
- [coddingtonbear/obsidian-local-rest-api](https://github.com/coddingtonbear/obsidian-local-rest-api)（v4.0+ 原生 MCP）
- [cyanheads/obsidian-mcp-server](https://github.com/cyanheads/obsidian-mcp-server)
- [MarkusPfundstein/mcp-obsidian](https://github.com/MarkusPfundstein/mcp-obsidian)
- [aaronsb/obsidian-mcp-plugin](https://github.com/aaronsb/obsidian-mcp-plugin)
- [jacksteamdev/obsidian-mcp-tools](https://github.com/jacksteamdev/obsidian-mcp-tools)
- [MCP 协议官网](https://modelcontextprotocol.io) · [Smithery 目录](https://smithery.ai)

**RAG / 向量**
- [Copilot Vault QA 文档](https://www.obsidiancopilot.com/docs/vault-qa) · [Copilot v4](https://www.obsidiancopilot.com/en/v4)
- [Smart Connections](https://github.com/brianpetro/obsidian-smart-connections) · [Smart Principles](https://smartconnections.app/smart-principles/)
- [Ollama nomic-embed-text](https://ollama.com/library/nomic-embed-text) · [mxbai-embed-large](https://ollama.com/library/mxbai-embed-large)

**Agent 集成**
- [Obsidian 论坛：Agent Client 插件](https://forum.obsidian.md/t/new-plugin-agent-client-bring-claude-code-codex-gemini-cli-inside-obsidian/108448)

> 存疑：Copilot Vault QA 的具体向量库实现官方未点名（疑为 LangChain 本地 VectorStore，issue #1826 暗示 OpenAI 兼容抽象），本文表述为「本地索引库，基于 LangChain 向量抽象」；Local REST API v4.0 内置 MCP 的 tools 清单随版本变（从 OpenAPI spec 动态生成），连上看 `tools/list` 为准，不写死清单。
