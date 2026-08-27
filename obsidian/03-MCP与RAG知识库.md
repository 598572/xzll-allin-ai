# Obsidian + MCP + RAG：把 vault 变成 AI 知识库

> 配合各 MCP server 的 GitHub README + 官方文档核实，核实日期 2026-08-27。MCP 生态更新极快，配置以仓库 README 最新版为准。

你已经把 Obsidian 用起来了，现在想让 Claude Code / OpenCode 直接读你的笔记，甚至让整库能被问答——这是这篇要解决的。它是 Obsidian 和本仓库 OpenCode/Claude Code 章节的**最强连接点**：通过 MCP，让 CC/OC 直接读写你的 vault；通过 RAG，让 vault 变成可问答的 AI 知识库。

**这篇怎么读**：只想让 CC 读笔记，看 ③ 路线 A 抄配置就够（5 分钟跑通）；要对比所有 MCP server 再选型，看 ②；RAG 的 chunking / embedding 选型 / 索引格式 / 排错细节在 [05-RAG深度](./05-RAG深度.md)，这篇只给方案级结论，不重复展开。

## ① 三个关键结论（先记住）

1. **Local REST API 插件自带 MCP 端点**（v4.0 起内置，现版 **v5.1.0**，2026-08-01 发布）——不再需要任何第三方 bridge。这是 2025 年以来的范式转移：过去所有「Obsidian MCP server」本质都是这个 REST API 的桥，现在桥被官方收编进了插件本体（[coddingtonbear/obsidian-local-rest-api](https://github.com/coddingtonbear/obsidian-local-rest-api)）。注意版本配套：5.0.0/5.0.1 曾要求当时还是 catalyst 抢先版的 Obsidian 1.13.1，5.0.2 一度下探到 1.8.7；如今 Obsidian 1.13 已全量公开，当前 5.1.0 要求 ≥1.13.1，直接升本体即可。
2. **Copilot v4 原生集成 OpenCode / Claude Code / Codex**——Obsidian 不再只是「被 CC 读的客体」，而是 CC 的**宿主**。这是本仓库的 OpenCode/Claude Code 章节与 Obsidian 的天然桥梁。
3. **`mark3dlabs/obsidian-mcp` 不存在**——多路搜索（GitHub / smithery）查无此仓库，应为记忆错误。真正主流的 MCP server 见 ②。

## ② Obsidian MCP server 对比（核实存在性，2026-08）

| 仓库 / 形态 | 能力 | 前置 | 链接 |
|---|---|---|---|
| **coddingtonbear/obsidian-local-rest-api**（现版 v5.1.0，**官方 MCP 内置**，需 Obsidian ≥1.13.1） | 从 OpenAPI spec 动态生成 MCP tools：搜索/读/写 note、管理 tag、命令面板；16 个内置 tool（5.x 起：去掉 periodic notes 工具、新增 `vault_copy`）；开放扩展接口供其他插件挂自定义路由和 MCP tools | 无（插件本体，自签证书） | [GitHub](https://github.com/coddingtonbear/obsidian-local-rest-api) |
| **cyanheads/obsidian-mcp-server**（npm/bun，TS，现版 v3.5.0，Apache-2.0） | **14 Tools** + Resources：读/写/精改 note、tag、frontmatter、BM25 Omnisearch、JSONLogic、human-in-the-loop 删确认、正则 `replace_in_note`；STDIO + Streamable HTTP + Docker + JWT/OAuth；folder 级读写权限（`OBSIDIAN_READ_PATHS`/`WRITE_PATHS`、`OBSIDIAN_READ_ONLY` 总闸）。⚠️ 命令面板两个工具默认关，要 `OBSIDIAN_ENABLE_COMMANDS=true` 显式开。⚠️ 兼容 Local REST API v4.0.0–v5.x（v6 出来前别盲升前置）；跑它要 Bun ≥1.3 或 Node ≥24 | Local REST API 插件 | [GitHub](https://github.com/cyanheads/obsidian-mcp-server) |
| **MarkusPfundstein/mcp-obsidian**（uvx Python，注意拼写是 **Pfundstein**；Python ≥3.11） | 7 个 tool：`list_files_in_vault/dir`、`get_file_contents`、`search`、`patch_content`、`append_content`、`delete_file`。锁 `mcp` SDK `>=1.1.0,<2.0.0`（用的 1.x low-level Server API，装到 mcp 2.0 会 import 崩） | Local REST API 插件 + API key | [GitHub](https://github.com/MarkusPfundstein/mcp-obsidian) |
| **aaronsb/obsidian-mcp-plugin**（官方目录名 "Semantic Notes Vault MCP"，MIT，2026-08 目录页显示下载 1.9 万） | **8 个语义 tool 组**：vault/edit/view/graph/workflow/dataview/bases/system；强调**知识图谱遍历**而非单文件；多 vault 端口隔离 | 无外部进程（插件内嵌 HTTP server，HTTP `:3001` / 自签 HTTPS `:3443`） | [GitHub](https://github.com/aaronsb/obsidian-mcp-plugin) · [目录页](https://community.obsidian.md/plugins/semantic-vault-mcp) |
| **jacksteamdev/obsidian-mcp-tools**（社区插件） | ⚠️ **仓库已归档（archived），停止维护**——仅存量参考，不建议新装 | Local REST API（必）；Smart Connections + Templater（推荐） | [GitHub](https://github.com/jacksteamdev/obsidian-mcp-tools) |

**选型**：
- **最快跑通** → Local REST API 内置 MCP（无 bridge，原生）
- **最全功能 + 企业级权限/审计** → `cyanheads/obsidian-mcp-server`（folder 权限、Omnisearch、Docker）
- **知识图谱语义导航 / 把 Dataview、Bases 当 AI 接口** → `aaronsb/obsidian-mcp-plugin`（graph traversal + dataview/bases 工具组）

> 官方注册表里 MCP 相关新面孔还有一批（2026-08 查目录）：ebullient 的 **Vault as MCP**（vault-as-mcp）、Sébastien Dubois 的 **REST and MCP server**（cli-rest-mcp）、allexcd 的 **MCP Vault Bridge**（mcp-vault-bridge）等——质量参差，装前看仓库活跃度。

## ③ MCP 配置示例（照 GitHub README）

### 路线 A：Local REST API 内置 MCP（v5.x 现行版，推荐，最简）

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

> 这篇只给**方案级**选型结论；chunking 策略、embedding 选型大表、索引存储格式、召回调优与排错在 [05-RAG深度](./05-RAG深度.md)，两篇分开读、不重复。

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

> 图里「RAG 增强层」两条路径的具体落地（模型选择、Ollama 命令、完整实配、排错表）见 [05-RAG深度](./05-RAG深度.md)。

```
[Obsidian vault 本地 Markdown]
        │
        │ ① 插件层（三选一）
        ├─ Local REST API v5.x         ─→ 内置 MCP @ :27124/mcp（推荐）
        ├─ aaronsb/obsidian-mcp-plugin ─→ 内置 HTTP MCP @ :3001/mcp（语义图谱）
        └─ Local REST API + 外挂 bridge ─→ cyanheads（活跃）/ MarkusPfundstein
                                             （jacksteamdev 已归档，别再选）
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
1. Obsidian 升到 ≥1.13.1，装 Local REST API（v5.1.0），复制 key
2. `claude mcp add --transport http obsidian https://127.0.0.1:27124/mcp --header "Authorization: Bearer <key>"`（配 `NODE_EXTRA_CA_CERTS` 信自签证书）
3. 在 CC 里直接说「用 obsidian 工具搜我笔记里关于 X 的内容」→ CC 调 `obsidian_search_notes` → 拿原文当上下文 → 答

**RAG 升级路径**（笔记上千条时）：
- 在 Obsidian 里装 Copilot（Free），Vault QA 模式用 Ollama `nomic-embed-text` 离线 embedding 全 vault
- CC 仍走 MCP 读原文，但可让 CC 先调 Copilot 检索结果再深读 → 两段式召回

## ⑥ 与本仓库章节的连接（Obsidian 当 CC/OC 外挂知识库）

1. **CC + MCP 直读 vault**（最轻量）：CC 在做项目时能 `@obsidian` 拉你的笔记当上下文——**把个人知识库变成项目的「长期记忆」**。例如接手一个存量项目时，CC 能直接搜你过去的项目复盘笔记。

2. **Copilot v4 原生跑 CC/OC**（v4.0.0 于 2026-08-11 正式发布）：Copilot v4 把 **Claude Code、Codex、opencode** 当 agent 内嵌进 Obsidian；**Agent Mode 已进免费开源核心**（BYOK），Plus 只锁 multi-agent 协作和发布等增强。来源：[obsidiancopilot.com/v4](https://www.obsidiancopilot.com/v4)、[v4.0.0 release notes](https://github.com/logancyang/obsidian-copilot/releases/tag/4.0.0)。

3. **Agent Client 插件**（社区，Apache-2.0，官方注册表下载已 24 万+）：把 Claude Code / Codex / Gemini CLI / **OpenCode**（预设 agent，走 `opencode acp`）/ Qwen Code 等 ACP 兼容 agent 装进 Obsidian 侧边栏——与 OpenCode 终端工作流直接呼应，详见 [06](./06-Local-REST-API实战与Agent-Client.md)。

4. **Obsidian CLI 零插件方案**（1.12+）：不开任何 MCP、不装插件，CC 的 Bash 工具直接 `obsidian search query="..." format=json` 读 vault——适合只要「读笔记当上下文」的轻场景。详见 [01](./01-Obsidian是什么.md)。

5. **`.mcp.json` 一致性**：CC 和 Claude Desktop 共用配置格式，本仓库讲 `.mcp.json` 的章节可直接用 Obsidian server 当实战案例。

## 参考来源

**MCP server**
- [coddingtonbear/obsidian-local-rest-api](https://github.com/coddingtonbear/obsidian-local-rest-api)（v5.x 原生 MCP）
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

> 存疑：Copilot Vault QA 的具体向量库实现官方未点名（疑为 LangChain 本地 VectorStore，issue #1826 暗示 OpenAI 兼容抽象），本文表述为「本地索引库，基于 LangChain 向量抽象」；v4 重写后语义检索由自家本地引擎 Miyo 承担、内部参数仍未公开。Local REST API 内置 MCP 的 tools 清单随版本变（从 OpenAPI spec 动态生成），连上看 `tools/list` 为准，不写死清单。
