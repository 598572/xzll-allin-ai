# AGENTS.md — 本仓库维护指南

> 给 Claude / Codex / OpenCode 等 AI 开发工具的本仓库维护说明。

## 这是什么仓库

AI 开发工具中文指南：Claude Code / OpenCode / Codex / Hermes / OpenClaw / Obsidian / Loop Engineering / 开源项目。工具文档独立成篇、互相链接。

## 目录结构

```
├── claude-code/    CC：安装 + 组件总览 + 组件详解 + 速查 + 精选
├── opencode/       OC：安装 + 组件总览 + 组件详解 + CC迁移 + 速查 + 配置 + 快捷键 + CLI/SDK
├── codex/          Codex：安装 + 速查 + 与 CC/OC 对比选型
├── hermes/         Hermes（含 OpenClaw）：安装 + 配置 + 实战
├── obsidian/       Obsidian：本体 + AI 插件 + MCP/RAG
├── loop工程/       /loop + cron + Routines 长期自动化
├── 推荐开源项目/   开源项目速查 + GitHub 月榜
├── README.md       全局导航地图
└── LICENSE
```

## 维护红线（最重要）

> **每条命令 / 参数 / 配置字段 / 文件路径都必须对照官方文档核实，并标注核实日期。** 这是本仓库存在的理由（口号「无废话，源自官网」）。

- 命令、参数、配置字段是事实，必须对齐官方当前口径；「用途」「说明」列可以原创。
- 更新某工具版本时，在文件头标注核实日期；工具更新以官方文档为最终权威。
- 不编造命令：官网查无的命令不入库；拿不准的标注「实验性」并指向官方。
- 新增工具指南前，先确认它与现有工具的关系（互补 / 替代 / 迁移），在对应位置补链接。
