# AGENTS.md — 本仓库维护指南

> 给 Claude / Codex / OpenCode 等 AI 开发工具的本仓库维护说明。

## 这是什么仓库

AI 开发工具中文指南：Claude Code / OpenCode / Codex / Gemini CLI / Hermes / OpenClaw / Obsidian / Loop Engineering / 开源项目，外加 Prompt 工程 / 本地模型 / Agent 开发 / Agent 框架（LangChain 与 LangGraph）四个进阶主题。工具文档独立成篇、互相链接。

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
- **外部参考只进不出（2026-08-27 定稿）**：内部可以参考、学习任何人、任何文章的内容与文风，怎么学都行；但一切公开产物——正文、**commit message**、配图内文字、README/issue/PR 文案——不得出现任何第三方来源的痕迹：不写人名、称呼、流派名，不写「参考」「对标」「借鉴」「翻译自」某人/某文章的字样。官方文档是唯一允许点名的引用对象。git 历史永久公开，commit message 与正文按同一标准自查后方可提交。
- 新增工具指南前，先确认它与现有工具的关系（互补 / 替代 / 迁移），在对应位置补链接。

## 配图与作者信息规范

与 CLAUDE.md 同名两节保持一致，要点：

- 配图走 drawio 手绘风（sketch=1 抖边框 + pastel 多彩配色 + 弯曲箭头），源码 assets/src/*.drawio 入库，CLI 导出 PNG 到 assets/；本仓库非出版物，不受书稿白底黑字约束。
- 根 README「关于作者」完整名片（含清华社签约作者 / 掘金主页 / XZLL-IM / 公众号）是刻意引流的合法内容，不要清理；正文篇目不堆砌营销话术。
