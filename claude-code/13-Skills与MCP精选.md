# Claude Code Skills + MCP 亲测精选速查表

> 作者爆款精选，整理自作者博客《别再裸用 Claude Code 了！32 个亲测 Skills + 8 个 MCP，开发效率直接拉满》（蝎子莱莱爱打怪，首发 2026-03-23）。

**版本提醒（重要）**：skill / mcp 生态变化快，下表的安装命令对应作者博客发布时（2026-03）的版本。**安装前请先用 `npx skills find <name>` 核对仓库是否仍可用**，以官方技能市场 <https://skills.sh/> 与各 MCP 仓库的最新状态为准。本表只做"先装哪些起步"的速查，不做 Skill / MCP 开发教学。

---

## 安装必读（先看再装）

### Skill 安装两条铁律

1. **先 `find` 再 `add`**（作者 3-31 补充，原文 npm 命令可能漏前缀仓）：

   ```bash
   # 第一步：搜索，确认仓库归属
   npx skills find <skill-name>

   # 第二步：用 find 返回的全路径安装（-y 跳过确认，-g 全局必加）
   npx skills add <owner/repo>@<skill-name> -y -g
   # 没有仓库前缀的官方/社区短名可直接：
   npx skills add <skill-name> -y -g
   ```

2. **必须加 `-g` 全局安装**，否则 Claude Code 识别不到；**装完必须重启 Claude Code** 才能生效。

### Skill 管理命令

| 命令 | 用途 |
|------|------|
| `npx skills find <关键词>` | 搜索社区技能 |
| `npx skills add <owner/repo@skill> -y -g` | 安装（必须 `-g`） |
| `npx skills list -g` | 查看已装技能 |
| `npx skills check` | 检查更新 |
| `npx skills update` | 更新全部已装技能 |
| `ls ~/.claude/skills/` | 命令行查看技能目录 |
| `/`（Claude Code 内） | 唤起技能列表，点击手动触发 |

### MCP 配置

配置文件：项目级 `.mcp.json`（团队共享，进 Git）、用户级写进 `~/.claude.json`（个人全局，包含密钥的别进 Git）。改完**必须重启 Claude Code**。下表每个 MCP 给出可直接复制的 JSON 片段，可粘进项目根的 `.mcp.json`，或用 `claude mcp add-json <名> '<json>'` 加到对应作用域。

---

## Skills vs MCP 一句话区别

- **Skills**：封装好的提示词 / 标准化工作流，让 Claude「更懂怎么干」，`npx skills add` 一键装。
- **MCP 服务器**：本地运行的工具能力，让 Claude「真的能去干」（访问文件、浏览器、API），改 `mcp.json` 配置。

---

## 32 个亲测 Skill 速查（按用途分 8 类）

### ① 必装入口（1 个）

| 名称 | 用途 | 安装命令 |
|------|------|----------|
| find-skills | 社区技能搜索引擎，找/推荐技能的"应用商店"，所有新手第一个必装 | `npx skills add find-skills -y -g` |

### ② 前端开发全栈（9 个）

| 名称 | 用途 | 安装命令 |
|------|------|----------|
| frontend-design | 网页 / Dashboard / 落地页设计，React/Vue 组件生成，现代风格适配 | `npx skills add frontend-design -y -g` |
| web-artifacts-builder | 带路由 / 状态管理 / 组件库（Tailwind、shadcn/ui）的复杂 SPA 构建 | `npx skills add web-artifacts-builder -y -g` |
| canvas-design | 架构图、流程图、技术示意图、海报封面，导出 PNG/PDF | `npx skills add canvas-design -y -g` |
| theme-factory | 10+ 预设主题，统一文档 / PPT / HTML 视觉风格 | `npx skills add theme-factory -y -g` |
| vercel-react-best-practices | React 代码规范、性能优化、组件模式、Hooks 最佳实践（Vercel 官方） | `npx skills add vercel-labs/agent-skills@vercel-react-best-practices -y -g` |
| web-design-guidelines | 网页设计规范、UI 优化、可访问性（Vercel 官方） | `npx skills add vercel-labs/agent-skills@web-design-guidelines -y -g` |
| vercel-composition-patterns | 组件组合模式、复用策略、compound components（Vercel 官方） | `npx skills add vercel-labs/agent-skills@vercel-composition-patterns -y -g` |
| shadcn | shadcn/ui 组件库专属支持 | `npx skills add shadcn/ui@shadcn -y -g` |
| vercel-react-native-skills | React Native / Expo 移动端开发指导（Vercel 官方） | `npx skills add vercel-labs/agent-skills@vercel-react-native-skills -y -g` |

### ③ 文档与办公处理（6 个）

| 名称 | 用途 | 安装命令 |
|------|------|----------|
| technical-writer | 标准化 README、API 文档、技术教程、用户指南、中英翻译 | `npx skills add technical-writer -y -g` |
| doc-coauthoring | 长文档协作：RFC、系统设计文档、团队规范打磨 | `npx skills add doc-coauthoring -y -g` |
| docx | Word 文档创建、编辑、格式转换 | `npx skills add docx -y -g` |
| pptx | PPT 演示文稿生成与编辑 | `npx skills add pptx -y -g` |
| pdf | PDF 合并 / 拆分 / OCR / 水印 | `npx skills add pdf -y -g` |
| xlsx | Excel / CSV 数据处理、公式、图表 | `npx skills add xlsx -y -g` |

### ④ 架构设计与代码质量（5 个）

| 名称 | 用途 | 安装命令 |
|------|------|----------|
| planning-with-files | 复杂任务自动拆解，生成 task_plan.md / progress.md，支持会话恢复 | `npx skills add planning-with-files -y -g` |
| project-planner | 项目需求梳理、架构设计、开发计划、里程碑拆解 | `npx skills add shubhamsaboo/awesome-llm-apps@project-planner -y -g` |
| architecture-patterns | 架构模式推荐、架构设计指导（Clean / Hexagonal / DDD） | `npx skills add wshobson/agents@architecture-patterns -y -g` |
| architecture-decision-records | ADR 架构决策记录生成与维护 | `npx skills add wshobson/agents@architecture-decision-records -y -g` |
| requesting-code-review | 专业代码审查与质量优化建议 | `npx skills add obra/superpowers@requesting-code-review -y -g` |

### ⑤ 记忆与上下文管理（3 个）

| 名称 | 用途 | 安装命令 |
|------|------|----------|
| memory-intake | 经验、踩坑、项目规范结构化录入记忆库 | `npx skills add memory-intake -y -g` |
| memory-audit | 记忆库健康检查，清理无效 / 过期内容 | `npx skills add memory-audit -y -g` |
| memory-evolution | 基于真实使用优化记忆库，做整合 / 裁剪 / 关联 | `npx skills add memory-evolution -y -g` |

### ⑥ 测试与自动化（2 个）

| 名称 | 用途 | 安装命令 |
|------|------|----------|
| webapp-testing | 用 Playwright 做 E2E 测试，验证前端功能、抓 console、截图 | `npx skills add webapp-testing -y -g` |
| test-driven-development | TDD 流程引导：先写失败测试，再写实现 | `npx skills add obra/superpowers@test-driven-development -y -g` |

### ⑦ 开发提效（4 个）

| 名称 | 用途 | 安装命令 |
|------|------|----------|
| brainstorming | 任何写代码前的意图 / 需求 / 设计探索 | `npx skills add obra/superpowers@brainstorming -y -g` |
| systematic-debugging | bug / 测试失败 / 异常行为出现时，先定位再改 | `npx skills add obra/superpowers@systematic-debugging -y -g` |
| writing-plans | 多步任务动代码前先写实施计划 | `npx skills add obra/superpowers@writing-plans -y -g` |
| executing-plans | 把写好的实施计划在独立会话里带检查点执行 | `npx skills add obra/superpowers@executing-plans -y -g` |

### ⑧ 安全审计与自定义（2 个）

| 名称 | 用途 | 安装命令 |
|------|------|----------|
| audit-website | 网站 SEO / 性能 / 安全 / 技术 / 内容 230+ 规则全站审计 | `npx skills add squirrelscan/skills@audit-website -y -g` |
| skill-creator | 创建自己的 Skill，封装团队工作流 | `npx skills add skill-creator -y -g` |

> 32 个分类小计：1 + 9 + 6 + 5 + 3 + 2 + 4 + 2 = **32**。

---

## 8 个亲测 MCP 速查

> 配置前先装好对应依赖（`pip install` 或 `npm install -g`），再粘贴 JSON 到 `mcp.json`，重启 Claude Code。仅 `figma-developer-mcp` 明确需要 API Key。

| # | 名称 | 用途 | 是否需 Key |
|---|------|------|-----------|
| 1 | neural-memory | 跨会话 / 跨项目长期记忆，模仿人脑结构，本地 SQLite 存储 | 否 |
| 2 | playwright | 浏览器自动化、E2E 测试、表单 / 导航操作、网络拦截 | 否 |
| 3 | filesystem | 本地文件系统访问、批量文件操作 | 否 |
| 4 | sequential-thinking | 复杂问题拆成多步结构化推理，推理链可视化 | 否 |
| 5 | web_reader | 抓任意公开网页内容，自动转 Markdown，过滤广告 | 否 |
| 6 | figma-developer-mcp | 读 Figma 设计稿、提样式、生成代码 | 是（Figma Token） |
| 7 | supercharged-figma | Figma 画布实时编辑、批量设计操作（需装 Figma 插件） | 否（插件配对） |
| 8 | 4_5v_mcp | AI 图片分析、UI 组件识别 | 视实现而定 |

### MCP 配置 JSON（直接复制）

**1. neural-memory**（先装依赖：`pip install neural-memory` 或 `npm install -g neural-memory`）

```json
{
  "mcpServers": {
    "neural-memory": {
      "command": "neural-memory",
      "args": ["--mcp"]
    }
  }
}
```

**2. playwright**

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["-y", "@playwright/mcp@latest"]
    }
  }
}
```

**3. filesystem**（路径换成你的开发工作区，**严禁授权系统根目录**）

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/Users/你的用户名/开发工作区路径"]
    }
  }
}
```

**4. sequential-thinking**

```json
{
  "mcpServers": {
    "sequential-thinking": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-sequential-thinking"]
    }
  }
}
```

**5. web_reader**

```json
{
  "mcpServers": {
    "web_reader": {
      "command": "npx",
      "args": ["-y", "web-reader-mcp"]
    }
  }
}
```

**6. figma-developer-mcp**（Token 获取：Figma → Settings → Personal Access Tokens → Generate new token）

```json
{
  "mcpServers": {
    "figma-developer-mcp": {
      "command": "npx",
      "args": ["-y", "figma-developer-mcp", "--stdio"],
      "env": {
        "FIGMA_API_KEY": "你的 Figma Personal Access Token"
      }
    }
  }
}
```

**7. supercharged-figma**（先在 Figma 装 supercharged-figma 插件并启动，插件会生成 Channel Code）

```json
{
  "mcpServers": {
    "supercharged-figma": {
      "command": "npx",
      "args": ["-y", "supercharged-figma-mcp", "--local", "--relay-host", "127.0.0.1", "--relay-port", "8888"]
    }
  }
}
```

**8. 4_5v_mcp**

```json
{
  "mcpServers": {
    "4_5v_mcp": {
      "command": "npx",
      "args": ["-y", "4_5v_mcp"]
    }
  }
}
```

---

## 作者新手推荐安装顺序

1. 先装 `find-skills`，等于装了"应用商店"。
2. 装新手入门 10 个：`find-skills` + `frontend-design` + `technical-writer` + `docx` + `pptx` + `pdf` + `requesting-code-review` + `brainstorming` + `systematic-debugging`（+ 任选其一凑 10）。
3. 配 `neural-memory` MCP，解决跨会话记忆丢失的核心痛点。
4. 按自己的开发场景按需补齐 32 个与对应 MCP。
5. 用 `skill-creator` 开发自己的专属 Skill。

---

## 安全红线（作者踩坑提醒）

- **filesystem MCP 严禁开放系统根目录**，只授权你的开发工作区。
- 第三方 Skill / MCP 优先选官方、社区热门的开源项目。
- 涉及 API Key 的配置不要泄露到公开场景（仓库、截图、聊天）。
- 不要给 Claude 过高的系统权限（`bypassPermissions` 仅限隔离容器）。
- 一次别装超过 20 个冗余技能，会拖慢响应、占上下文。

---

## 参考来源

- 作者博客原文：《别再裸用 Claude Code 了！32 个亲测 Skills + 8 个 MCP，开发效率直接拉满》（蝎子莱莱爱打怪，2026-03-23，掘金 <https://juejin.cn/post/7620060655607857178>）
- 官方技能市场：<https://skills.sh/>
