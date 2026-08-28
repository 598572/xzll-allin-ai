# Obsidian 是什么：AI 时代的本地知识库

> 配合 [obsidian.md](https://obsidian.md) / [help.obsidian.md](https://help.obsidian.md) 核实，核实日期 2026-08-27（当期公共版 1.13.x）。价格/功能以官网最新为准。

你大概经历过这一幕：笔记攒了三年，从 OneNote 迁到 Notion 再迁到语雀，每次搬家都要重学一套编辑器；某天听说某家笔记软件要涨价 / 转型，心里一咯噔——数据还锁在里面。Obsidian 就是来终结「笔记被云绑架」的：你的笔记是一个本地文件夹里的 `.md` 文件，想搬走？把文件夹拷走就行。

Obsidian 是一款**本地优先、纯 Markdown、完全离线可用**的知识库软件——你的笔记就是磁盘上的 `.md` 文件，不锁定、不依赖云、不绑定任何 AI 厂商；以 `[[双向链接]]`、YAML properties 和 graph/canvas 为组织骨架，通过插件系统无限扩展，是 AI 时代唯一让你**真正拥有数据主权**的个人知识中枢。

## ① 为什么 AI 时代需要 Obsidian

1. **数据主权不可让渡**：笔记是磁盘上的纯 Markdown，AI 厂商倒闭、API 涨价、模型换代，你的知识库毫发无损——大模型快速迭代的当下是稀缺资产。
2. **零迁移成本，天然 RAG 友好**：`.md` 是大模型预训练里出现频次最高的结构化文本之一，chunk 切分、向量化、上下文注入都不需要预处理，直接喂 embedding 模型。
3. **链接即上下文**：`[[]]` 双向链接 + YAML properties 提供现成的「知识图谱 + 元数据」，是 AI 做精准检索、子图召回、agentic 工作流的理想数据底座。
4. **端到端加密 + 本地优先 = 隐私底线**：Obsidian Sync 的 E2EE 可独立验证，敏感知识放心积累，不必担心被拿去训练。
5. **插件系统 = 无限 AI 扩展面**：成熟 Plugin API（TypeScript）+ 约 7000 社区插件，任何新模型、新工作流都能以插件接入，Obsidian 本体不用动。

## ② Obsidian vs 云笔记：一句结论

| 维度 | Obsidian | Notion / 语雀 / FlowUs |
|---|---|---|
| 数据存放 | 本地 `.md` 文件，可完全离线 | 云端数据库，没网只读（甚至打不开） |
| 数据主权 | 文件即知识，随手拷走 | 导出格式要等官方施舍 |
| 编辑体验 | Markdown 快捷键，纯文本轻快 | 块编辑器拖拽爽，但复杂排版慢 |
| 协作 | 靠 Sync / Publish 或第三方同步 | 原生多人实时协作（碾压级） |
| 结构化 | Bases / Dataview（properties 驱动） | 数据库 / 关系表更顺手 |
| 学习曲线 | 概念少但自由度极高，自己搭 | 模板多，开箱即用 |
| 一句话 | 适合长期沉淀、要数据主权、要接 AI | 适合团队协作、重度表格 / 看板 |

**我的结论**：团队协作、表格看板重度用户，继续用 Notion / 语雀，别硬迁；只要「笔记是自己的」这件事重要——哪怕只是一个人长期积累——Obsidian 都值得迁。它不是要取代云笔记，而是给你一个「云服务随时可以下线」的兜底。

## ③ 核心概念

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
| **Canvas（画布）** | 核心插件，无限白板，拖放笔记/图片/视频/音频，存为 `.canvas` 文件（开放的 JSON Canvas 格式，[jsoncanvas.org](https://jsoncanvas.org)，非私有格式）；**对全体用户免费** | [canvas](https://help.obsidian.md/Plugins/Canvas) |
| **Bases（数据库视图）** | 核心插件，把一组笔记变成数据库：Table / List / Cards / Map 四种视图 + 公式和过滤器；数据仍存本地 Markdown 与 properties，视图存为 `.base` 文件或嵌进笔记代码块 | [bases](https://obsidian.md/help/bases) |
| **Daily notes（日记）** | 核心插件，按日期自动建笔记，做时间戳日志 | [daily-notes](https://obsidian.md/help/plugins/daily-notes) |
| **Bookmarks（书签）** | 核心插件，收藏任意「可定位对象」，跨 vault 导航中枢 | [bookmarks](https://obsidian.md/help/plugins/bookmarks) |

![Vault 解剖：一个本地文件夹就是一座仓库，里面是纯 Markdown 笔记、双向链接、.obsidian 配置目录与 attachments](../assets/vault-anatomy.png)

*图：Vault 解剖——一个文件夹即一座仓库，笔记不锁定、不依赖云、纯文本落盘。*

## ④ 功能清单

**编辑**：Live Preview / Source Mode 双切换、命令面板（`Cmd/Ctrl+P`）、Quick switcher（`Cmd/Ctrl+O`）、自定义热键（含 chord 组合键）、多光标、折叠、嵌入笔记 `![[]]`、page preview。

**组织**：File explorer、Backlinks（反链）、Outgoing links（正链 + 潜在链接提示）、Tag pane、Search（正则 / 路径 / 属性过滤）、Bookmarks、Graph、Canvas、Properties。

**数据库**：Bases——2025-08-18 随 v1.9.10 对全体用户免费开放的官方核心插件，表格/列表/卡片/地图四种视图当「活的数据库视图」用，公式字段能跨属性计算，是 AI 时代官方给结构化笔记的正解（老方案 Dataview 是社区插件，Bases 是原生的）。

> **免费边界一句话**：Bases 和 Canvas 都是官方**核心插件**、随本体一起免费（个人版不阉割），不是 Sync / Publish 那种订阅功能；唯一要花钱的是把 vault 同步或发布到云端。

**终端与网页入口**：
- **Obsidian CLI**：官方命令行（v1.12.0 引入，v1.12.4 于 2026-02-27 全量公开），Settings → General 开启并注册到 PATH 后直接操作 vault
  - 常用命令：`obsidian search query="..."`、`obsidian read`、`obsidian create name="..." template=...`、`obsidian daily:append ...`；带 TUI 自动补全，也支持脚本化输出 JSON（如 `search query="status::active" format=json`）
  - 安装路径：macOS 注册到 `/usr/local/bin/obsidian`、Linux 在 `~/.local/bin/obsidian`，Windows 靠装在 `Obsidian.exe` 旁边的 `Obsidian.com` 终端重定向器（GUI 应用接 CLI 的官方解法）
  - 给 Claude Code 这类终端 agent 用时不用配 MCP，Bash 里就能调（[obsidian.md/cli](https://obsidian.md/cli)）；应用本体需在运行，Headless Sync 模式则依赖付费的 Obsidian Sync
- **Web Clipper**：官方浏览器扩展，把任意网页剪存成 Markdown 笔记进 vault（[帮助](https://obsidian.md/help/) → Extend Obsidian）

**插件**：
- **Core plugins（核心插件）**：内置约 30 个，Settings → Core plugins 开关
- **Community plugins（社区插件）**：官方目录 [obsidian.md/plugins](https://obsidian.md/plugins)（现跳转 [community.obsidian.md](https://community.obsidian.md/)），需关 Restricted mode，总量约 7000（2026-08-27 抓取注册表为 6,994 个）
- **Plugin API**：TypeScript `obsidian.d.ts`，[obsidianmd/obsidian-api](https://github.com/obsidianmd/obsidian-api)；起步模板 [obsidian-sample-plugin](https://github.com/obsidianmd/obsidian-sample-plugin)
- **装法**：Settings → Community plugins → Browse → Install → Enable；高级可手动放 `.obsidian/plugins/`
- **发布插件**：向 [obsidian-releases](https://github.com/obsidianmd/obsidian-releases) 提 PR，经安全审查后收录

**同步**：
- **Obsidian Sync**（官方订阅）：端到端加密（E2EE，可独立验证）、版本历史、跨设备。**现在分两档**：Standard $4/月（年付，1 个 vault / 1GB / 单文件 5MB / 版本历史 1 个月）；Plus $8/月（年付）或 $10/月（月付），10 个 vault / 10GB（可扩容至 100GB）/ 单文件 200MB / 版本历史 12 个月
- **第三方**：iCloud、Git（Obsidian Git 插件）、Syncthing、Dropbox、坚果云——vault 就是普通文件夹，任何文件同步都能用

**发布**：
- **Obsidian Publish**（官方订阅）：把选定笔记发布为公开网站（数字花园 / wiki / 文档站），按站点计费，$8/月（年付）或 $10/月（月付），含最高 4GB 站点托管；支持自定义域名、密码保护、CSS/JS 全定制主题、图谱和全文搜索

## ⑤ 商业模式与价格（截至 2026-08-27）

> **2025-02-20 官宣：商用免费**——Commercial license 改为可选，公司用 Obsidian 永久免费。官方原文："Starting today, the Obsidian Commercial license is optional. Anyone can use Obsidian for work, for free."（[官方博客](https://obsidian.md/blog/free-for-work/)）。批量采购 25+ licenses 的组织可上官网 Enterprise 页展示；官方称超 1 万家公司在用（含 Amazon、Google）

| 项目 | 价格 | 说明 |
|---|---|---|
| **Personal（个人）** | **永久免费** | 个人 / 教育 / 非营利；全平台无功能阉割 |
| **Commercial（可选）** | $50 / 用户 / 年 | 现为**自愿购买**支持开发，不再强制；可成为 featured organization |
| **Catalyst（一次性买断）** | $25 起 | 内测版（catalyst 渠道）早期访问 + 社区徽章 + 专属频道，纯支持性质，不退 |
| **Obsidian Sync Standard** | $4/月（年付）或 $5/月（月付），按用户 | 1 vault / 1GB / 单文件 5MB / 版本历史 1 个月 |
| **Obsidian Sync Plus** | $8/月（年付）或 $10/月（月付），按用户 | 10 vault / 10GB 可扩 100GB / 单文件 200MB / 版本历史 12 个月 |
| **Obsidian Publish** | $8/月（年付）或 $10/月（月付），按站点 | 发布为公开网站，含最高 4GB 托管 |

**折扣**：学生、教师、非营利员工可享 Sync 和 Publish 六折（40% off），结账前在官网申请。Sync / Publish 购后 7 天无理由退款；Catalyst / Commercial license / Obsidian Credit 不退。

**多平台**：macOS / Windows / Linux / iOS / Android，**全平台免费、无功能阉割**。下载 [obsidian.md/download](https://obsidian.md/download)。移动端唯一限制：社区插件需逐个开启「Allow on mobile」。

## 官方链接

- 主站 / 定价：[obsidian.md](https://obsidian.md) · [pricing](https://obsidian.md/pricing) · [商用免费官宣](https://obsidian.md/blog/free-for-work/) · [license](https://obsidian.md/license)
- 用户手册：[help.obsidian.md](https://help.obsidian.md)
- 开发者：[docs.obsidian.md](https://docs.obsidian.md) · [obsidian-api](https://github.com/obsidianmd/obsidian-api) · [manifest schema](https://docs.obsidian.md/Reference/Manifest)
- 插件：[obsidian.md/plugins](https://obsidian.md/plugins) · [obsidian-releases](https://github.com/obsidianmd/obsidian-releases)
- 终端入口：[Obsidian CLI](https://obsidian.md/cli)（1.12+ 内置，Settings 开启）
- Sync / Publish：[obsidian.md/sync](https://obsidian.md/sync) · [publish.obsidian.md](https://publish.obsidian.md)

---

→ 继续看 [02-AI插件全景](./02-AI插件全景.md) · [03-MCP与RAG知识库](./03-MCP与RAG知识库.md)

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
