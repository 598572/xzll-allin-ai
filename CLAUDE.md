# CLAUDE.md — 本仓库维护指南

> 给 Claude Code 的本仓库维护说明。工具文档维护以本文件为准。

## 这是什么仓库

AI 开发工具中文指南：Claude Code / OpenCode / Codex / Gemini CLI / Hermes / OpenClaw / Obsidian / Loop Engineering / 开源项目，外加 Prompt 工程 / 本地模型 / Agent 开发 / Agent 框架（LangChain 与 LangGraph）四个进阶主题。工具文档独立成篇、互相链接，读者可直接按路径取用。

## 目录结构

```
├── claude-code/    CC：安装 + 组件总览 + 组件详解 + 速查 + 精选
├── opencode/       OC：安装 + 组件总览 + 组件详解 + CC迁移 + 速查 + 配置 + 快捷键 + CLI/SDK
├── codex/          Codex：安装 + 速查 + 与 CC/OC 对比选型
├── gemini-cli/     Gemini CLI（企业 Code Assist 用户）+ Antigravity CLI（个人用户）：安装认证 + GEMINI 与记忆 + 配置沙箱 + Skills + MCP/Hooks + Headless + Antigravity 迁移
├── hermes/         Hermes（含 OpenClaw）：安装 + 配置 + 实战
├── obsidian/       Obsidian：本体 + AI 插件 + MCP/RAG
├── loop工程/       /loop + cron + Routines 长期自动化
├── prompt工程/     Prompt/上下文工程：记忆设计 + 结构化模式 + 预算管理 + 反模式
├── 本地模型/       Ollama/vLLM + 国产模型横评 + 接入编码工具
├── agent开发/      Agent 应用开发：循环 + 工具编排 + RAG + 评测上线
├── agent框架/      LangChain 与 LangGraph：组件 + 图编排 + 多 Agent + 持久化 + Agentic RAG
├── 推荐开源项目/   开源项目速查 + GitHub 月榜
├── README.md       全局导航地图
└── LICENSE
```

## 维护红线（最重要）

> **每条命令 / 参数 / 配置字段 / 文件路径都必须对照官方文档核实，并标注核实日期。** 这是本仓库存在的理由（口号「无废话，源自官网」）。

- 命令、参数、配置字段是事实，必须对齐官方当前口径；「用途」「说明」列可以原创。
- 更新某工具版本时，在文件头标注核实日期；工具更新以官方文档为最终权威。
- 不编造命令：官网查无的命令不入库；拿不准的标注「实验性」并指向官方。
- **外部参考只进不出（2026-08-27 定稿）**：内部可以参考、学习任何人、任何文章的内容与文风，怎么学都行；但一切公开产物——正文、**commit message**、配图内文字、README/issue/PR 文案——**不得出现任何第三方来源的痕迹**：不写人名、称呼、流派名，不写「参考」「对标」「借鉴」「翻译自」某人/某文章的字样。官方文档是唯一允许点名的引用对象。git 历史永久公开，commit message 与正文按同一标准自查后方可提交。

## 配图规范（本仓库专用，2026-08-27 定稿）

> 本仓库是个人开源项目，不是出版物——**不受出版社「白底黑字工程风」约束**。配图追求好看、手绘感、有个性。书稿仓（书籍写作）的白底黑字规则只适用于书稿配图，禁止带进本仓库。

- **风格**：drawio 手绘风——`sketch=1` 抖动边框 + `arcSize=10~14` 圆角 + 节点微旋转 ±2° 错落感 + `curved=1;sketch=1` 弯曲箭头；配色走 tailwind pastel 系（浅色填充 + 同族描边 + 更深同色系文字），颜色大胆用，跟工程风的克制说再见。
- **管线**：源码 `assets/src/*.drawio` 入库 → CLI 导出 `assets/*.png`（在 `assets/src` 下执行：`ELECTRON_DISABLE_GPU=1 /Applications/draw.io.app/Contents/MacOS/draw.io -x -f png -s 2 源.drawio -o ../输出.png`），渲染完必须 Read 目检（中文可读、无交叠、字号够大）。
- **不用 mermaid 出正式配图**（工程流水线味与本仓气质不符）。
- 图片嵌入对应 md 小节旁，子目录引用用 `../assets/`。

## 作者信息与引流（固化素材，2026-08-27 定）

根 README「关于作者」节保留完整作者名片——**这是刻意的个人品牌阵地，不属于去痕范围**：

- 网名/公众号：**蝎子莱莱爱打怪**
- 8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库），持续学习与分享
- 稀土掘金技术社区优秀作者：https://juejin.cn/user/1239904847403927/posts
- XZLL-IM 即时通讯开源项目作者
- 清华大学出版社签约作者，AI 应用相关新书编写中

引流集中放在根 README 名片与各目录 README 结尾一句话导流；正文篇目保持事实性内容，不堆砌营销话术。
