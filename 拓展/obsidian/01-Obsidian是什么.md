# Obsidian 是什么：AI 时代的本地知识库

> 配合 [obsidian.md](https://obsidian.md) / [help.obsidian.md](https://help.obsidian.md) 核实，核实日期 2026-07。价格/功能以官网最新为准。

Obsidian 是一款**本地优先、纯 Markdown、完全离线可用**的知识库软件——你的笔记就是磁盘上的 `.md` 文件，不锁定、不依赖云、不绑定任何 AI 厂商；以 `[[双向链接]]`、YAML properties 和 graph/canvas 为组织骨架，通过插件系统无限扩展，是 AI 时代唯一让你**真正拥有数据主权**的个人知识中枢。

## ① 为什么 AI 时代需要 Obsidian

1. **数据主权不可让渡**：笔记是磁盘上的纯 Markdown，AI 厂商倒闭、API 涨价、模型换代，你的知识库毫发无损——大模型快速迭代的当下是稀缺资产。
2. **零迁移成本，天然 RAG 友好**：`.md` 是大模型预训练里出现频次最高的结构化文本之一，chunk 切分、向量化、上下文注入都不需要预处理，直接喂 embedding 模型。
3. **链接即上下文**：`[[]]` 双向链接 + YAML properties 提供现成的「知识图谱 + 元数据」，是 AI 做精准检索、子图召回、agentic 工作流的理想数据底座。
4. **端到端加密 + 本地优先 = 隐私底线**：Obsidian Sync 的 E2EE 可独立验证，敏感知识放心积累，不必担心被拿去训练。
5. **插件系统 = 无限 AI 扩展面**：成熟 Plugin API（TypeScript）+ 2000+ 社区插件，任何新模型、新工作流都能以插件接入，Obsidian 本体不用动。

## ② 核心概念

| 概念 | 是什么 | 官方链接 |
|---|---|---|
| **Vault（仓库）** | 一个本地文件夹就是一座 vault，里面所有 `.md` 构成知识库；可建多个独立 vault | [help](https://help.obsidian.md/Extending+Obsidian/Obsidian+Vault) |
| **Note（笔记）** | 单个 Markdown 文件，纯文本、可被任意编辑器打开 | [help](https://help.obsidian.md) |
| **Internal links（`[[ ]]`）** | 双向链接，`[[笔记名]]` 或 `[[笔记名\|显示文本]]`；重命名时链接自动更新 | [links](https://obsidian.md/help/links) |
| **Aliases（别名）** | properties 的 `aliases` 字段定义笔记多个名字，系统能识别未链接提及并转为链接 | [aliases](https://obsidian.md/help/aliases) |
| **Tags（`#x` / `#a/b`）** | 标签，支持嵌套层级；可在正文或 properties 写 | [tags](https://help.obsidian.md/Editing+and+formatting/Tags) |
| **Properties（属性）** | 笔记顶部 YAML frontmatter，原生可视化编辑；支持 Text / List / Number / Checkbox / Date 类型 | [properties](https://help.obsidian.md/Editing+and+formatting/Properties) |
| **MOC（Map of Content）** | 社区流行的组织法（**非官方术语**）：用一个索引笔记汇聚某主题所有相关链接 | 社区概念，官方 help 无专页 |
| **Graph view（图谱）** | 核心插件，可视化笔记间链接关系网 | [graph](https://obsidian.md/help/plugins/graph) |
| **Canvas（画布）** | 核心插件，无限白板，拖放笔记/图片/视频/音频，存为 `.canvas` 文件 | [canvas](https://help.obsidian.md/Plugins/Canvas) |
| **Daily notes（日记）** | 核心插件，按日期自动建笔记，做时间戳日志 | [daily-notes](https://obsidian.md/help/plugins/daily-notes) |
| **Bookmarks（书签）** | 核心插件，收藏任意「可定位对象」，跨 vault 导航中枢 | [bookmarks](https://obsidian.md/help/plugins/bookmarks) |

## ③ 功能清单

**编辑**：Live Preview / Source Mode 双切换、命令面板（`Cmd/Ctrl+P`）、Quick switcher（`Cmd/Ctrl+O`）、自定义热键（含 chord 组合键）、多光标、折叠、嵌入笔记 `![[]]`、page preview。

**组织**：File explorer、Backlinks（反链）、Outgoing links（正链 + 潜在链接提示）、Tag pane、Search（正则 / 路径 / 属性过滤）、Bookmarks、Graph、Canvas、Properties。

**插件**：
- **Core plugins（核心插件）**：内置约 30 个，Settings → Core plugins 开关
- **Community plugins（社区插件）**：官方目录 [obsidian.md/plugins](https://obsidian.md/plugins)，需关 Restricted mode，总量 2000+
- **Plugin API**：TypeScript `obsidian.d.ts`，[obsidianmd/obsidian-api](https://github.com/obsidianmd/obsidian-api)；起步模板 [obsidian-sample-plugin](https://github.com/obsidianmd/obsidian-sample-plugin)
- **装法**：Settings → Community plugins → Browse → Install → Enable；高级可手动放 `.obsidian/plugins/`
- **发布插件**：向 [obsidian-releases](https://github.com/obsidianmd/obsidian-releases) 提 PR，经安全审查后收录

**同步**：
- **Obsidian Sync**（官方订阅）：端到端加密（E2EE，可独立验证）、版本历史、跨设备。Plus 档：10 vault / 10GB / 单文件 200MB / 12 个月版本历史
- **第三方**：iCloud、Git（Obsidian Git 插件）、Syncthing、Dropbox、坚果云——vault 就是普通文件夹，任何文件同步都能用

**发布**：
- **Obsidian Publish**（官方订阅）：把选定笔记发布为公开网站（数字花园 / wiki / 文档站），支持自定义域名、主题、密码保护

## ④ 商业模式与价格（截至 2026-07）

> **2025-02 官宣：商用免费**——Commercial license 改为可选，公司用 Obsidian 永久免费。原文："Starting today, the Obsidian Commercial license is optional. Anyone can use Obsidian for work, for free."（[博客](https://obsidian.md/blog/free-for-work/)）

| 项目 | 价格 | 说明 |
|---|---|---|
| **Personal（个人）** | **永久免费** | 个人 / 教育 / 非营利 |
| **Commercial（可选）** | $50 / 用户 / 年 | 现为**自愿购买**支持开发，不再强制 |
| **Catalyst（一次性买断）** | Insider $25 / Supporter $50 / VIP $100 | 内测版访问权 + 社区徽章，纯支持性质 |
| **Obsidian Sync** | $4/月（年付）或 $8/月（月付），按用户 | E2EE + 版本历史，10GB 起 |
| **Obsidian Publish** | $8/月（年付）或 $10/月（月付），按站点 | 发布为公开网站 |

**多平台**：macOS / Windows / Linux / iOS / Android，**全平台免费、无功能阉割**。下载 [obsidian.md/download](https://obsidian.md/download)。移动端唯一限制：社区插件需逐个开启「Allow on mobile」。

## 官方链接

- 主站 / 定价：[obsidian.md](https://obsidian.md) · [pricing](https://obsidian.md/pricing) · [商用免费官宣](https://obsidian.md/blog/free-for-work/) · [license](https://obsidian.md/license)
- 用户手册：[help.obsidian.md](https://help.obsidian.md)
- 开发者：[docs.obsidian.md](https://docs.obsidian.md) · [obsidian-api](https://github.com/obsidianmd/obsidian-api) · [manifest schema](https://docs.obsidian.md/Reference/Manifest)
- 插件：[obsidian.md/plugins](https://obsidian.md/plugins) · [obsidian-releases](https://github.com/obsidianmd/obsidian-releases)
- Sync / Publish：[obsidian.md/sync](https://obsidian.md/sync) · [publish.obsidian.md](https://publish.obsidian.md)

---

→ 继续看 [02-AI插件全景](./02-AI插件全景.md) · [03-MCP与RAG知识库](./03-MCP与RAG知识库.md)
