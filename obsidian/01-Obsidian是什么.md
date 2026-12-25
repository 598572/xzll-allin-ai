# Obsidian 是什么：AI 时代的本地知识库

> 配合 [obsidian.md](https://obsidian.md) / [help.obsidian.md](https://help.obsidian.md) 核实，核实日期 2026-08-27（当期公共版 1.13.x）。**2026-11-24 复核**：按官方 [changelog](https://obsidian.md/changelog/) 更新版本号与功能清单（页面标注已含到 Desktop v1.15.1）；按 [Sync](https://obsidian.md/sync)、[Publish](https://obsidian.md/publish)、[Pricing](https://obsidian.md/pricing) 当日页面重列价格；按帮助站 [Templates](https://help.obsidian.md/Plugins/Templates) 页补全核心概念。**2026-11-25 补核**：正文反引号里的命令、设置项、模板变量和示例，逐条对回 changelog、[Obsidian CLI](https://obsidian.md/cli) 与帮助页原文并留档；Catalyst、Commercial license 与 Sync 月付价在定价页、Sync 页对到原文；社区插件数按官方注册表的提交记录复算一致。文中仍标「上一轮口径」的，本轮没对到官方原文，以官方页面当日为准。

你大概经历过这一幕：笔记攒了三年，从 OneNote 迁到 Notion 再迁到语雀，每次搬家都要重学一套编辑器；某天听说某家笔记软件要涨价 / 转型，心里一咯噔——数据还锁在里面。Obsidian 就是来终结「笔记被云绑架」的：你的笔记是一个本地文件夹里的 `.md` 文件，想搬走？把文件夹拷走就行。

Obsidian 是一款**本地优先、纯 Markdown、完全离线可用**的知识库软件——你的笔记就是磁盘上的 `.md` 文件，不锁定、不依赖云、不绑定任何 AI 厂商；以 `[[双向链接]]`、YAML properties 和 graph/canvas 为组织骨架，通过插件系统无限扩展，是 AI 时代唯一让你**真正拥有数据主权**的个人知识中枢。

## ① 为什么 AI 时代需要 Obsidian

1. **数据主权不可让渡**：笔记是磁盘上的纯 Markdown，AI 厂商倒闭、API 涨价、模型换代，你的知识库毫发无损——大模型快速迭代的当下是稀缺资产。官方定价页 FAQ 的口径也是这句：数据存在你的设备上，应用不采集遥测、不卖用户数据（2026-11-24）。
2. **零迁移成本，天然 RAG 友好**：`.md` 是大模型预训练里出现频次最高的结构化文本之一，chunk 切分、向量化、上下文注入都不需要预处理，直接喂 embedding 模型。
3. **链接即上下文**：`[[]]` 双向链接 + YAML properties 提供现成的「知识图谱 + 元数据」，是 AI 做精准检索、子图召回、agentic 工作流的理想数据底座。
4. **端到端加密 + 本地优先 = 隐私底线**：Obsidian Sync 的 E2EE 可独立验证；官方 Sync 页写的是 AES-256 端到端加密、官方自己读不到内容（2026-11-24）。敏感知识放心积累，不必担心被拿去训练。
5. **插件系统 = 无限 AI 扩展面**：成熟 Plugin API（TypeScript）+ 官方注册表 10,816 个社区插件（2026-11-24 快照；上一轮 2026-08-27 为 6,994 个），任何新模型、新工作流都能以插件接入，Obsidian 本体不用动。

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

## ③ 核心概念：一张表 + 该懂的机制

先说结论：下面这些概念里，真正决定「AI 能不能用好你的库」的只有三样——**链接**（给检索一张关系网）、**属性**（给数据一张表头）、**纯 Markdown 文件**（给模型一份零预处理的语料）。图谱、Canvas、Bases、日记、模板是给人用的界面，它们写回磁盘的，还是这三样。

| 概念 | 是什么 | 落在哪 / 怎么写 | 官方链接 |
|---|---|---|---|
| **Vault（仓库）** | 一个本地文件夹就是一座 vault，里面所有 `.md` 构成知识库；可建多个独立 vault | 普通文件夹，配置在 `.obsidian/` | [help](https://help.obsidian.md/Extending+Obsidian/Obsidian+Vault) |
| **Note（笔记）** | 单个 Markdown 文件，纯文本、可被任意编辑器打开 | `.md` 文件 | [help](https://help.obsidian.md) |
| **Internal links（`[[ ]]`）** | 内部链接，`[[笔记名]]` 或 `[[笔记名\|显示文本]]`；重命名时链接自动更新 | 写在正文 | [links](https://obsidian.md/help/links) |
| **Backlinks（反向链接）** | 谁链接了当前笔记；没加括号的纯文本提及也能捞回来并转成链接 | 侧边栏 Backlinks 面板（核心插件） | — |
| **Aliases（别名）** | properties 的 `aliases` 字段给笔记定义多个名字，系统能识别未链接提及并转为链接 | properties | [aliases](https://obsidian.md/help/aliases) |
| **Tags（`#x` / `#a/b`）** | 标签，支持嵌套层级；可在正文或 properties 写 | 正文或 properties 的 `tags` 列表 | [tags](https://help.obsidian.md/Editing+and+formatting/Tags) |
| **Properties（属性）** | 笔记顶部 YAML frontmatter，原生可视化编辑；支持 Text / List / Number / Checkbox / Date 类型（上一轮口径） | 笔记顶部 | [properties](https://help.obsidian.md/Editing+and+formatting/Properties) |
| **Templates（模板）** | 把预定义的文本片段插进当前笔记，支持 `{{title}}` / `{{date}}` / `{{time}}` 变量 | 自己指定的模板文件夹 | [templates](https://help.obsidian.md/Plugins/Templates) |
| **Daily notes（日记）** | 核心插件，按日期自动建笔记，做时间戳日志 | 核心插件 | [daily-notes](https://obsidian.md/help/plugins/daily-notes) |
| **Bookmarks（书签）** | 核心插件，收藏任意「可定位对象」，跨 vault 导航中枢 | 核心插件 | [bookmarks](https://obsidian.md/help/plugins/bookmarks) |
| **Graph view（图谱）** | 核心插件，可视化笔记间链接关系网 | 核心插件 | [graph](https://obsidian.md/help/plugins/graph) |
| **Canvas（画布）** | 核心插件，无限白板，拖放笔记 / 图片 / 视频 / 音频，存为 `.canvas` 文件（开放的 JSON Canvas 格式，[jsoncanvas.org](https://jsoncanvas.org)，非私有格式）；**对全体用户免费** | `.canvas` 文件 | [canvas](https://help.obsidian.md/Plugins/Canvas) |
| **Bases（数据库视图）** | 核心插件，把一组笔记变成数据库；数据仍存本地 Markdown 与 properties，视图存为 `.base` 文件或嵌进笔记代码块 | `.base` 文件或笔记内代码块 | [bases](https://obsidian.md/help/bases) |
| **Workspace（工作区）** | 标签页、标签组、侧边栏、ribbon、状态栏、弹出窗口组成的界面布局 | 应用界面 | — |
| **Command palette（命令面板）** | `Cmd/Ctrl+P` 调出，模糊搜索并执行命令，每条命令可绑热键 | 应用界面 | — |
| **MOC（Map of Content）** | 社区流行的组织法（**非官方术语**）：用一个索引笔记汇聚某主题所有相关链接 | 一篇索引笔记 | 社区概念，官方 help 无专页 |

### Vault 与 Note：文件夹就是数据库

- **一个 vault = 一个本地文件夹**，里面所有 `.md` 构成知识库；想建几座建几座，彼此独立。
- **`.obsidian/` 是配置目录**：设置、外观、插件都存这里，社区插件在它下面的 `plugins/` 里。笔记可以随便同步，配置目录要小心——里面是会执行的插件代码。changelog 又把这条边界收紧了一格：安装社区插件时不再读取 vault 里预先带过来的设置，旧文件原样留成 `data.json.bak`（见 ⑥ 踩坑 3）。
- **删除的文件去哪**：设置项在 `Settings → Files and links → Deleted files`。桌面端选了移到系统回收站却移不进去时，现在直接报错，不再悄悄挪进 vault 的 `.trash`（CLI 的 `delete` 命令除外）；Android 没有系统回收站这个选项，删掉的文件进 vault 的 `.trash` 文件夹。

```text
my-vault/                  ← 整个文件夹就是 vault，拷走它 = 搬走知识库
├── .obsidian/             ← 配置目录：设置、外观、插件
│   └── plugins/           ← 社区插件（手动安装时放这里）
├── templates/             ← 模板文件夹（位置自己定）
├── daily/                 ← 日记
├── attachments/           ← 附件
└── projects/
    └── 需求梳理.md         ← 一篇笔记 = 一个 .md 文件
```

![Vault 解剖：一个本地文件夹就是一座仓库，里面是纯 Markdown 笔记、双向链接、.obsidian 配置目录与 attachments](../assets/vault-anatomy.png)

*图：Vault 解剖——一个文件夹即一座仓库，笔记不锁定、不依赖云、纯文本落盘。*

### 链接与反向链接：单向写，双向查

| 写法 | 作用 |
|---|---|
| `[[笔记名]]` | 链到一篇笔记；重命名时链接自动更新 |
| `[[笔记名\|显示文本]]` | 链接照常，显示的文字换成你指定的 |
| `[[Note#Heading]]` | 链到笔记里的某个标题（changelog 原文示例） |
| `![[笔记名]]` | 把一篇笔记嵌进当前笔记 |

机制就三句：

1. **链接是单向写、双向查**。你在 A 里写一个指向 B 的双链，磁盘上只是 A 多了一行文本；「B 的反链」不是存起来的字段，是打开 B 时从全库链接关系里反查出来的。所以 Backlinks 面板不用你维护，也不会和正文打架。
2. **没加括号的提及也捞得回来**。Backlinks 面板会把「提到了 B 的名字、但没加 `[[]]`」的笔记一并列出，点一下转成链接；B 在 `aliases` 里登记过别名，别名同样能被识别。这是「先随手写、后补链接」能成立的前提。
3. **索引没完成时反链会不全**。启动后 Obsidian 在后台建链接图，这期间面板上的 “No backlinks found.” 可能只是假象（changelog 已修掉它在启动时闪烁的问题）。拿反链喂 agent 之前，先让库启动完。

对 AI 来说，「链接即上下文」的具体做法是：检索命中一篇笔记后，顺着它的反链再取一层，就得到一张和问题直接相关的子图——比纯向量近邻多了「作者亲手标注过的关系」。

### 属性：给数据一张表头

- 笔记顶部的 YAML frontmatter，原生可视化编辑；上一轮核实的类型是 Text / List / Number / Checkbox / Date（完整类型以帮助页为准）。
- 属性值可以链笔记：在属性里敲 `[[` 会提示 “Type `[[` to link note”。
- `Show source` 可以把属性切到源码视图编辑。
- 机制：属性会在后台被重算成结构化数据（changelog 修过大库因后台重算属性造成输入卡顿的问题）。Bases 的列、搜索里的属性过滤，吃的都是这份结果——所以「该进表格的字段别写在正文里」。

```markdown
---
aliases:
  - 本地知识库
tags:
  - ai/tool
  - notes
topic: 知识管理
date: "2026-11-24"
status: active
---
```

`topic`、`date`、`tags` 三个字段名取自帮助页的模板示例，`aliases` 是官方的默认属性名，`status` 取自 CLI 页的搜索示例。字段名随你定，定了就别乱改——Bases 视图、搜索语法、agent 的检索条件都挂在它上面。

### 标签：随手打的分类

- 写法 `#标签`、嵌套 `#父/子`；正文和 properties 都能写（properties 里是 `tags:` 列表）。
- 搜索语法 `tag:#foo`（changelog 示例）；图谱视图也有 `tag:` 过滤器，配合 `Tags` 显示开关决定节点上画不画标签。
- 取舍：标签是「随手打的分类」，属性是「有类型、能进表格的字段」。同一份信息别两头都放——标签给 Tag pane 和图谱看，属性给 Bases 和脚本用。

### 书签、图谱、Canvas

- **书签（Bookmarks）**：收藏任意「可定位对象」的导航中枢。书签视图里的搜索匹配每一项的完整路径，`-Archive` 这种排除词会把命中的文件夹连同里面的一切一起藏掉；右键菜单的 `Reveal file in navigation` 依赖 Files 核心插件开着；iOS 的 Quick Capture 可以直接把速记写进一篇书签笔记。
- **图谱（Graph view）**：把全库链接关系画成网，是链接的自动投影，不用维护。有 `tag:` 过滤器和 `Tags` 显示开关；渲染靠 PIXI，首次打开图谱时才加载。它擅长回答「这一块是不是孤岛」，不擅长回答具体问题——找内容用搜索，看结构用图谱。
- **Canvas（画布）**：卡片可以缩到只显示某篇笔记的一个标题或一个块；空状态里直接有 “New canvas”。它适合梳理还没成文的思路，等关系稳定了，再落成笔记之间的链接。细节见 [09-Bases与Canvas](./09-Bases与Canvas.md)。

### Bases：官方给结构化笔记的正解

- 核心插件。把一组笔记变成数据库：Table / Cards / List 三种内置视图（changelog 逐个加入），后来又加了 **Kanban 视图**和 `Group` 菜单——选一个属性做分组，分组能重排、隐藏，在 table / cards / list 布局里可折叠。地图视图按 changelog 的说法是官方开源插件 Maps，要从社区插件目录单独安装，不算内置视图。
- 过滤器可以拖拽排序，能在 `All views` 和 `This view` 之间挪；`Display` 菜单里收纳 Groups / Sort / Properties / Results。
- 搜索结果被上限截断时会明说，比如 “Showing 10 of 40”；视图能导出 CSV；用 “Create new base” 新建的 base，第一个视图默认叫 “View”。
- 数据仍是本地 Markdown 与 properties，视图存为 `.base` 文件或嵌进笔记代码块。过滤表达式长这样（changelog 原例）：`file.hasLink("[[unresolved]]")`。语法细节见 [09-Bases与Canvas](./09-Bases与Canvas.md)。
- 老方案 Dataview 是社区插件，Bases 是原生的——新库直接上 Bases，少背一套查询语言。

### 日记与模板：固定格式的东西别手写

- **日记（Daily notes）**：核心插件，按日期自动建笔记，做时间戳日志。模板变量 `{{date}}` / `{{time}}` 在日记里同样可用；命令行有 `obsidian daily:append ...` 往今天的日记追加；移动端有 Daily note 小组件。对 agent 来说日记是最省事的「追加式日志」——不用想文件名，往今天那一篇后面写就行。
- **模板（Templates）**：核心插件，把预定义的文本片段插进当前笔记。

| 变量 | 含义 | 默认格式 | 自定义格式 |
|---|---|---|---|
| `{{title}}` | 当前笔记的标题 | — | — |
| `{{date}}` | 今天的日期 | `YYYY-MM-DD` | 冒号 + Moment.js 格式串，如 `{{date:YYYY-MM-DD}}` |
| `{{time}}` | 当前时间 | `HH:mm` | 同上；两者可互换，如 `{{time:YYYY-MM-DD}}` |

默认格式在 `Settings → Templates → Date format` 和 `Settings → Templates → Time format` 里改。四步跑通：

1. `Settings → Core plugins → Templates → Template folder location`，填模板文件夹。
2. 在该文件夹里建一篇笔记当模板。
3. 光标放进目标笔记，点 ribbon 的 `Insert template`（新 vault 默认不显示 ribbon：`Settings → Interface → Show ribbon`）。
4. 选模板，插到光标处。

```markdown
---
topic:
date: "{{date}}"
course:
tags:
  - studies
---
# {{title}}
## Key Concepts
## Important Details
## Examples
## Questions
-
## Summary
## Related Topics
- [[]]
```

这是帮助页的官方示例，原样复制就能用。帮助页把第 1 步标成 **Important**：没设模板文件夹，插入模板是用不了的。

### 工作区与命令面板

- **工作区（Workspace）**：标签页（可组成 tab group，标签能在组之间拖动）、左右侧边栏、ribbon（可选）、状态栏、弹出窗口，合起来就是工作区。三件事值得知道：启动时工作区先出来、索引进度放在状态栏；打开的标签页下次启动会恢复（changelog 修了退出前的改动偶尔被还原的问题）；手机上侧边栏原地淡入、设置以浮层打开，旧的 `Sliding sidebars` 设置已移除。
- **命令面板（Command palette）**：`Cmd/Ctrl+P` 调出，模糊搜索所有已启用的命令并执行，每条命令都能绑热键（含 chord 组合键）。changelog 起搜索忽略变音符号，`cafe` 能搜到 `café`。它是「不记快捷键也能用全 Obsidian」的兜底，也是给 agent 写操作说明时最稳的引用方式——引用命令名，比引用按钮位置耐用。

## ④ 功能清单（按 2026-11-24 changelog 更新）

**版本**：changelog 页首条目写的是 “Includes all new features and bug fixes up to Obsidian Desktop v1.15.1”（上一轮 2026-08-27 时为 1.13.x）。

**编辑**：Live Preview / Source Mode 双切换、命令面板（`Cmd/Ctrl+P`）、Quick switcher（`Cmd/Ctrl+O`）、自定义热键（含 chord 组合键）、多光标、折叠、嵌入笔记 `![[]]`、page preview、高亮颜色（在高亮开头加一个颜色 emoji，共六种，changelog 示例写法是 `==` 加颜色再加 `red highlight==`）。

**组织**：File explorer（changelog 里也写作 Files 核心插件）、Backlinks（反链）、Outgoing links（正链 + 潜在链接提示）、Tag pane、Search（正则 / 路径 / 属性过滤；新增 `Relevance` 排序，按最佳匹配给笔记排序）、Bookmarks、Graph、Canvas、Properties、Outline。

**数据库**：Bases——2025-08-18 随 v1.9.10 对全体用户免费开放的官方核心插件，表格 / 列表 / 卡片（现加看板；地图视图要另装官方 Maps 插件）当「活的数据库视图」用，公式字段能跨属性计算，是 AI 时代官方给结构化笔记的正解（老方案 Dataview 是社区插件，Bases 是原生的）。

> **免费边界一句话**：Bases 和 Canvas 都是官方**核心插件**、随本体一起免费（个人版不阉割），不是 Sync / Publish 那种订阅功能；唯一要花钱的是把 vault 同步或发布到云端。

**终端与网页入口**：

- **Obsidian CLI**：官方命令行（v1.12.0 引入，v1.12.4 于 2026-02-27 全量公开），Settings → General 开启并注册到 PATH 后直接操作 vault。
  - 安装路径：macOS 注册到 `/usr/local/bin/obsidian`、Linux 在 `~/.local/bin/obsidian`，Windows 靠装在 `Obsidian.exe` 旁边的 `Obsidian.com` 终端重定向器（GUI 应用接 CLI 的官方解法）。
  - 给 Claude Code 这类终端 agent 用时不用配 MCP，Bash 里就能调（[obsidian.md/cli](https://obsidian.md/cli)）；应用本体需在运行。
  - changelog 新增：往某个标题下 append / prepend 的命令（可控制前后换行）；`eval` 支持顶层 `await`；修了耗时命令从脚本里调用时不打印输出的问题。

| 命令 | 作用 | 什么时候用 |
|---|---|---|
| `obsidian search query="..."` | 搜笔记 | agent 找文件的第一步 |
| `obsidian search query="status::active" format=json` | 带属性过滤，输出 JSON | 要让脚本接着处理结果 |
| `obsidian read` | 读笔记 | 取正文喂模型 |
| `obsidian create name="..." template=...` | 套模板建笔记 | 把 agent 的产出落盘 |
| `obsidian daily:append ...` | 往今天的日记追加 | 流水日志、留痕 |
| `obsidian eval code="await app.vault.adapter.list('/')"` | 在应用里直接跑 JS | 没有现成命令时的兜底 |

  细节见 [07-Obsidian-CLI与URI](./07-Obsidian-CLI与URI.md)。

- **Web Clipper**：官方浏览器扩展，把任意网页剪存成 Markdown 笔记进 vault（[帮助](https://obsidian.md/help/) → Extend Obsidian）。
- **Web viewer**：核心插件（桌面端 1.8 就有，最新 changelog 的移动端条目写的是移动端也加入了它）。开着 `Open external links` 时，网页链接在应用内浏览器里打开（原文“从笔记上方滑出”说的是手机端）；`Settings → Web viewer` 里有 `Homepage` 和 `Search engine` 两项。

**给 agent 的三个入口，按侵入性从低到高**：官方 CLI（零插件，Bash 直接调）→ Local REST API with MCP（结构化读写、按标题 / 块精准改，见 [03-MCP与RAG知识库](./03-MCP与RAG知识库.md)）→ 在 Obsidian 里直接跑 agent（见 [02-AI插件全景](./02-AI插件全景.md)）。

**插件**：

- **Core plugins（核心插件）**：内置约 30 个（上一轮口径），Settings → Core plugins 开关。
- **Community plugins（社区插件）**：官方目录 [obsidian.md/plugins](https://obsidian.md/plugins)（现跳转 [community.obsidian.md](https://community.obsidian.md/)），需关 Restricted mode；官方注册表 2026-11-24 共 10,816 个。
- **Plugin API**：TypeScript `obsidian.d.ts`，[obsidianmd/obsidian-api](https://github.com/obsidianmd/obsidian-api)；起步模板 [obsidian-sample-plugin](https://github.com/obsidianmd/obsidian-sample-plugin)。
- **装法**：Settings → Community plugins → Browse → Install → Enable；高级可手动放 `.obsidian/plugins/`。
- **发布插件**：向 [obsidian-releases](https://github.com/obsidianmd/obsidian-releases) 提 PR，经安全审查后收录。

**同步**：

- **Obsidian Sync**（官方订阅）：AES-256 端到端加密、版本历史、跨设备；离线先写、联网后合并；可共享 vault 给团队实时协作；覆盖 Mac / Windows / Linux / iOS / Android，甚至服务器上 headless 运行。现在分两档，价格见 ⑤。
- **第三方**：iCloud、Git（Obsidian Git 插件）、Syncthing、Dropbox、坚果云——vault 就是普通文件夹，任何文件同步都能用。

**发布**：

- **Obsidian Publish**（官方订阅）：把选定笔记发布为公开网站（数字花园 / wiki / 文档站），按站点计费。站点自带悬停预览、图谱、堆叠页面、反链；主题可用 CSS 和 JavaScript 全定制；支持自定义域名、多组密码的密码保护；SEO 与移动端体验内置；分析工具可选。

**changelog 带来的变化，以及你要做的事**：

| 能力 | 变了什么 | 你要做的 |
|---|---|---|
| 搜索 | 新增 `Relevance` 排序；搜索和 Backlinks / Outline / Bookmarks 视图的过滤忽略重音符号；命中数千篇时出结果更快 | 依赖结果顺序的旧脚本要重测 |
| Bases | Kanban 视图、`Group` 菜单、可拖拽排序的过滤器、`Display` 菜单、结果截断提示 | 见 [09-Bases与Canvas](./09-Bases与Canvas.md) |
| 打开单个 Markdown 文件 | 可在 vault 之外打开单个 `.md`（命令 “Open file from outside the vault…”）；macOS 有 Quick Look 预览；`.md` / `.base` / `.canvas` 有文档图标 | 临时看文件不必建 vault；需要最新安装器 |
| Mermaid 与公式 | 图表改用官方的 Pele 库渲染，兼容 Mermaid 12.1.0 语法，跟随主题配色；`Show Mermaid diagrams in notes` 设置已移除；数学渲染换 MathJax 4.1.3 | 依赖旧 Mermaid 行为的笔记要重看 |
| URI / CLI | 新增往标题下 append / prepend 的命令；`obsidian://new` 带 `heading` 但没带 `append` / `prepend` 时，改为追加到该标题；CLI `eval` 支持顶层 `await` | 见 [07-Obsidian-CLI与URI](./07-Obsidian-CLI与URI.md) |
| 设置同步 | `Settings → Files and links → Allow URI callbacks`、Web viewer 的 `Homepage` / `Search engine`、基础字号都改为按设备保存 | 多台设备各设一次 |
| Sync 共享 vault | 被共享的 vault 首次连接时默认不再同步主设置、外观、主题、snippets、快捷键 | 要统一配置就手动设 |
| 安全 | 打开不受信任的 vault 时，弹窗期间主题和 snippets 临时禁用；从笔记链接用其他应用打开未知类型文件需确认；Windows 上在安装目录里建 / 移 vault 报错 | 别把 vault 放进安装目录 |
| 移动端 | iOS / Android 支持导出 PDF；iOS 26 的 Quick Capture 支持语音录制转写；Quick Capture 行为设为日记或指定笔记时支持模板 | — |
| 启动 | 工作区先出现，索引进度显示在状态栏 | — |

## ⑤ 商业模式与价格（2026-11-24 重列）

> **2025-02-20 官宣：商用免费**——Commercial license 改为可选，公司用 Obsidian 永久免费。官方原文：“Starting today, the Obsidian Commercial license is optional. Anyone can use Obsidian for work, for free.”（[官方博客](https://obsidian.md/blog/free-for-work/)）。批量采购 25+ licenses 的组织可上官网 Enterprise 页展示；官方称超 1 万家公司在用（含 Amazon、Google）；这两条 2026-11-25 对回博客原文。

| 项目 | 价格 | 说明 | 核实 |
|---|---|---|---|
| **Personal（个人）** | **永久免费** | 个人 / 教育 / 非营利；全平台无功能阉割。定价页标语：“Obsidian is free and 100% user-supported.” | 2026-11-24 |
| **Commercial license（可选）** | $50 / 用户 / 年 | 不强制。定价页 FAQ：在工作中使用不要求购买，但组织里用建议买，让 Obsidian 保持独立、100% 由用户支持 | 定价页 2026-11-25；FAQ 2026-11-24 |
| **Catalyst（一次性买断）** | $25（一次性付款） | 提前用 beta 版 + 社区里的专属徽章；纯支持性质，不退 | 定价页与 FAQ 2026-11-25 |
| **Obsidian Credit** | 按需购买 | 可以给别人买，用来支付任何 Obsidian license 或服务；不退 | 2026-11-24 |
| **Obsidian Sync Standard** | $4/月（年付，按用户） | 1 个同步 vault / 1 GB 存储 / 单文件 5 MB / 版本历史 1 个月 | 2026-11-24 |
| **Obsidian Sync Plus** | $8/月（年付，按用户） | 10 个同步 vault / 10 GB（可扩到 100 GB）/ 单文件 200 MB / 版本历史 12 个月 | 2026-11-24 |
| Sync 月付价 | Standard $5/月、Plus $10/月 | 定价页与 Sync 页同时列了年付、月付两个价 | 2026-11-25 |
| **Obsidian Publish** | $8/月（年付）或 $10/月（月付），按站点 | 站点托管最高 4 GB、优先邮件支持、可定制主题与域名、SEO 与移动端性能 | 2026-11-24 |

**折扣与退款**（定价页 FAQ，2026-11-24）：学生、教师、非营利员工可享 Sync 和 Publish 六折（40% off），结账前在官网申请；官方明说不提供其他折扣或促销。Sync / Publish 购后 7 天无理由退款；Catalyst license、Commercial license、Obsidian Credit 不退。

**怎么花钱最省**：一个人用，$0 就够——本体、Bases、Canvas 全免费，同步用 iCloud 或 Git 顶上。真正值得掏钱的是两种人：多设备且怕丢版本的（Sync 的版本历史 + 端到端加密省心），和要把笔记变成对外站点的（Publish 省掉自己搭站和维护）。

**多平台**：macOS / Windows / Linux / iOS / Android，**全平台免费、无功能阉割**。下载 [obsidian.md/download](https://obsidian.md/download)。移动端限制：社区插件需逐个开启「Allow on mobile」（上一轮口径）；Copilot 的 Agent 只在桌面可用（见 02）。

## ⑥ 踩坑：症状 → 原因 → 解法

| # | 症状 | 原因 | 解法 |
|---|---|---|---|
| 1 | 插入模板时列表是空的 | 没设模板文件夹。帮助页标了 **Important**：插入模板前必须先设 | `Settings → Core plugins → Templates → Template folder location` 指向模板文件夹 |
| 2 | 找不到 ribbon 上的 `Insert template` 按钮 | 新 vault 默认不显示 ribbon | `Settings → Interface → Show ribbon` 打开；或 `Cmd/Ctrl+P` 调命令面板执行 |
| 3 | 换设备或拿到别人的 vault，社区插件的设置是空的 | 安装插件时不再读取 vault 里预先带的 `data.json`，原文件留成 `data.json.bak` | 确认来源可信后手动把 `.bak` 改回，或重新配置 |
| 4 | 打开别人的 vault，主题和 CSS snippets 失效 | 不受信任的 vault 在「是否信任作者」弹窗期间被临时禁用主题和 snippets | 确认可信后点信任 |
| 5 | 升级后找不到「打开 vault 外的 Markdown 文件」或 Quick Look 预览 | 这些功能要求最新安装器，应用内更新不换安装器 | 重新下载安装器；`Settings → General` 会提示有新安装器可用 |
| 6 | 删除文件时报错 | 文件移不进系统回收站时现在直接报错，不再悄悄挪进 `.trash` | 检查系统回收站是否可用；Android 上删除的文件本来就进 vault 的 `.trash` |
| 7 | `Allow URI callbacks` 或 Web viewer 的 `Homepage` / `Search engine` 换设备后失效 | 这些设置改为按设备保存，不随 vault 同步 | 每台设备各开一次、各设一次 |
| 8 | Sync 共享 vault 之后，自己的外观、快捷键没「同步过去」 | 被共享的 vault 首次连接时默认不同步主设置、外观、主题、snippets、快捷键 | 需要统一就手动在各设备设置 |
| 9 | Windows 上把 vault 建在 Obsidian 安装目录里，升级后文件没了 | 安装器更新会清空该目录；现在建 / 移入会报错，已在列表里的会警告 | 把 vault 移出安装目录 |

第 3、4、9 条是同一类问题：**vault 是可以带着代码和配置到处跑的文件夹**。拿别人的 vault 先当不可信内容看——这和让 agent 读陌生仓库是同一个道理。

## ⑦ 决策指引

| 你想… | 用 | 别用 | 取舍 |
|---|---|---|---|
| 给笔记分类 | 标签（`#a/b`，随手打） | 属性 | 标签轻、快；需要「一列可筛选、能被 Bases 当字段」的信息，才上升为属性 |
| 给笔记加结构化元数据 | Properties | 写在正文里 | 属性有类型、能可视化编辑，Bases 和搜索的属性过滤都吃它 |
| 关联两篇笔记 | `[[内部链接]]` | 手写标题 | 链接重命名时自动更新；手写标题只是「未链接提及」，还得再点一次转链接 |
| 看关系全貌 | Graph view | Canvas | 图谱是链接关系的自动投影；Canvas 是你手摆的白板 |
| 管一类笔记（书单 / 项目 / 会议） | Bases | 手工维护索引笔记 | Bases 是活视图，属性一改结果就变 |
| 固定格式的笔记（纪要 / 周报） | Templates + Daily notes | 每次手写骨架 | 模板里 `{{date}}` / `{{time}}` 自动填 |
| 多设备同步 | Obsidian Sync | iCloud / Git / Syncthing | Sync 端到端加密、带版本历史，但按用户收费；vault 是普通文件夹，第三方同步零成本，版本历史和冲突要自己兜 |
| 对外发布 | Obsidian Publish | 自己搭静态站 | Publish 按站点收费，换来托管、主题、域名、密码保护一站式 |
| 让 AI agent 读写 vault | Obsidian CLI | 一上来就装插件 | CLI 零插件、Bash 直接调；要结构化读写再上 MCP，见 [03](./03-MCP与RAG知识库.md)、[06](./06-Local-REST-API实战与Agent-Client.md) |
| 扩展功能 | 核心插件优先 | 见插件就装 | 核心插件随官方维护；社区插件要先关 Restricted mode 才能装，每装一个都是一份信任 |

---

→ 继续看 [02-AI插件全景](./02-AI插件全景.md) · [03-MCP与RAG知识库](./03-MCP与RAG知识库.md) · [04-本地AI零云端](./04-本地AI零云端.md)

## 参考来源

- [Obsidian Changelog](https://obsidian.md/changelog/) — 2026-11-24、2026-11-25 读取（Desktop v1.15.1 条目）
- [Obsidian Sync](https://obsidian.md/sync) · [Obsidian Publish](https://obsidian.md/publish) · [Pricing](https://obsidian.md/pricing) — 2026-11-24、2026-11-25 读取
- [Templates — Obsidian Help](https://help.obsidian.md/Plugins/Templates) — 2026-11-24、2026-11-25 读取
- 社区插件计数：[obsidian-releases](https://github.com/obsidianmd/obsidian-releases) 官方注册表 — 2026-11-24 快照（2026-11-25 按提交记录复算）
- 2026-08-27 核实并沿用的官方页：[obsidian.md](https://obsidian.md) · [license](https://obsidian.md/license) · [商用免费官宣](https://obsidian.md/blog/free-for-work/) · [help.obsidian.md](https://help.obsidian.md) · [docs.obsidian.md](https://docs.obsidian.md) · [obsidian-api](https://github.com/obsidianmd/obsidian-api) · [manifest schema](https://docs.obsidian.md/Reference/Manifest) · [obsidian.md/plugins](https://obsidian.md/plugins) · [community.obsidian.md](https://community.obsidian.md/) · [Obsidian CLI](https://obsidian.md/cli) · [publish.obsidian.md](https://publish.obsidian.md) · [jsoncanvas.org](https://jsoncanvas.org)

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
