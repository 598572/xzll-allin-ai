# Claude Code Skills + MCP 亲测精选速查表

> 作者爆款精选，整理自作者博客《别再裸用 Claude Code 了！32 个亲测 Skills + 8 个 MCP，开发效率直接拉满》（蝎子莱莱爱打怪，首发 2026-03-23）。

> 你是不是也有这种感觉：Claude Code 装好了、也会聊天了，但干起活来总差一口气——画个图、写个文档、审个代码，好像得反复解释。问题多半不在 Claude Code 本身，而在你没给它「趁手的工具」。这篇就从作者亲测的 32 个 Skills + 8 个 MCP 里挑出精华：哪些值得装、怎么装才不报错、装完能替你干嘛，一次讲清。

**版本提醒（重要）**：skill / mcp 生态变化快。本文所有安装命令已在 **2026-08-27 用真实 `npx skills` CLI 逐个复核并修正**（下表仓库与技能名以实测为准），但生态仍在漂移——**装之前永远先跑 `npx skills find <name>` 确认**，以官方技能市场 <https://skills.sh/> 与各仓库最新状态为准。本表只做「先装哪些起步」的速查，不做 Skill / MCP 开发教学。

> **2026-08-27 全面复查结论**：32 个 skill 所属仓库（obra/superpowers ≈278k stars、shubhamsaboo/awesome-llm-apps ≈134k、wshobson/agents ≈39k、vercel-labs/agent-skills ≈30k 等）均存活且活跃；`npx skills` 命令行工具本身是 Vercel 维护的 [vercel-labs/skills](https://github.com/vercel-labs/skills)（当前 v1.5.x）。**但 8 个 MCP 里有 2 个翻车：`web_reader` 的 npm 包和 `4_5v_mcp` 在 npm 上已检索不到（404），对应安装配置不要直接抄**，见下方条目内的警告与替代方案。neural-memory 改用 PyPI 安装（2026-08 更新至 v4.62.0，活跃），官方 npm 版不存在。**另外实测 `npx skills` CLI：`add` 必须带仓库全路径，裸短名（如 `frontend-design`）会克隆失败报「仓库不存在」**；指定单个 skill 的正确写法就是 `owner/repo@skill`（即 `npx skills find` 输出的格式），本文安装命令已全部按此修正。

---

## 安装必读（先看再装）

### Skill 安装两条铁律

1. **先 `find` 再 `add`，而且必须用 find 返回的全路径**——这是硬规矩：`add` 只认「仓库」或 `owner/repo@skill`，**裸短名（如 `frontend-design`）会直接克隆失败报「仓库不存在」**：

   ```bash
   # 第一步：搜索，find 返回带安装量的全路径（如 anthropics/skills@frontend-design）
   npx skills find frontend-design

   # 第二步：用 find 返回的全路径安装（-y 跳过确认，-g 装到用户级）
   npx skills add anthropics/skills@frontend-design -y -g
   ```

2. **加 `-g` 装到用户级**（`~/.claude/skills/`）跨项目生效——只装进某个项目的 `.claude/skills/` 就只有那个项目能用；**装完必须重启 Claude Code** 才能生效。

### 装之前先问自己三个问题（省得装完就后悔）

1. **这个需求官方内置能力覆盖了吗？** `/init`、`/plan`、`/rewind`、`/compact` 这些先学熟，别用 skill 去补「没学会基础命令」的坑。
2. **`npx skills find <名字>` 确认过仓库还活着、拿到全路径了吗？** skill 生态换仓改名是常态，直接抄旧命令大概率 404。
3. **一次装少一点、装完立刻试。** 冗余技能会拖慢响应、占上下文——下面「新手推荐顺序」给的起步 10 个已经够用很久。

### Skill 管理命令

| 命令 | 用途 |
|------|------|
| `npx skills find <关键词>` | 搜索社区技能，返回 `owner/repo@skill` 全路径与安装量 |
| `npx skills add <owner/repo@skill> -y -g` | 安装（`-g` 用户级必加） |
| `npx skills list -g` | 查看已装技能 |
| `npx skills check` | 检查更新（未列入 `--help`，实测可用） |
| `npx skills update` | 更新全部已装技能 |
| `ls ~/.claude/skills/` | 命令行查看技能目录 |
| `/`（Claude Code 内） | 唤起技能列表，点击手动触发 |

### MCP 配置

配置文件：项目级 `.mcp.json`（团队共享，进 Git）、用户级写进 `~/.claude.json`（个人全局，包含密钥的别进 Git）。改完**必须重启 Claude Code**。下表每个 MCP 给出可直接复制的 JSON 片段，可粘进项目根的 `.mcp.json`，或用 `claude mcp add-json <名> '<json>'` 加到对应作用域。

---

## Skills vs MCP 一句话区别

- **Skills**：给 Claude 的「操作手册」——封装好的提示词 / 标准化工作流，让 Claude「更懂怎么干」（类比：给实习生一份 SOP）。`npx skills add` 一键装。
- **MCP 服务器**：给 Claude 接的「真工具」——本地运行的能力接口，让 Claude「真的能去干」（读文件、开浏览器、调 API）（类比：给实习生一把螺丝刀）。改 `mcp.json` 配置。

---

## 32 个亲测 Skill 速查（按用途分 8 类）

### ① 必装入口（1 个）

| 名称 | 用途 | 安装命令 |
|------|------|----------|
| find-skills | 社区技能搜索引擎，找/推荐技能的「应用商店」，所有新手第一个必装 | `npx skills add vercel-labs/skills@find-skills -y -g` |

### ② 前端开发全栈（9 个）

> Vercel 官方仓 [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills)（2026-08-27 实测，≈30k stars）现提供 9 个 skills：vercel-react-best-practices、web-design-guidelines、vercel-composition-patterns、vercel-react-native-skills、vercel-optimize、writing-guidelines、vercel-react-view-transitions、deploy-to-vercel、vercel-cli-with-tokens。一键全装：`npx skills add vercel-labs/agent-skills`。技能目录名和博客发布时已不同（如 react-native 现名 `vercel-react-native-skills`），以 `npx skills find` 返回的实际名为准。

| 名称 | 用途 | 安装命令 |
|------|------|----------|
| frontend-design | 网页 / Dashboard / 落地页设计，React/Vue 组件生成，现代风格适配（官方 anthropics/skills 仓） | `npx skills add anthropics/skills@frontend-design -y -g` |
| web-artifacts-builder | 带路由 / 状态管理 / 组件库（Tailwind、shadcn/ui）的复杂 SPA 构建 | `npx skills add anthropics/skills@web-artifacts-builder -y -g` |
| canvas-design | 架构图、流程图、技术示意图、海报封面，导出 PNG/PDF | `npx skills add anthropics/skills@canvas-design -y -g` |
| theme-factory | 10+ 预设主题，统一文档 / PPT / HTML 视觉风格 | `npx skills add anthropics/skills@theme-factory -y -g` |
| vercel-react-best-practices | React 代码规范、性能优化、组件模式、Hooks 最佳实践（Vercel 官方） | `npx skills add vercel-labs/agent-skills@vercel-react-best-practices -y -g` |
| web-design-guidelines | 网页设计规范、UI 优化、可访问性（Vercel 官方） | `npx skills add vercel-labs/agent-skills@web-design-guidelines -y -g` |
| vercel-composition-patterns | 组件组合模式、复用策略、compound components（Vercel 官方） | `npx skills add vercel-labs/agent-skills@vercel-composition-patterns -y -g` |
| shadcn | shadcn/ui 组件库专属支持 | `npx skills add shadcn/ui@shadcn -y -g` |
| vercel-react-native-skills | React Native / Expo 移动端开发指导（Vercel 官方） | `npx skills add vercel-labs/agent-skills@vercel-react-native-skills -y -g` |

### ③ 文档与办公处理（6 个）

| 名称 | 用途 | 安装命令 |
|------|------|----------|
| technical-writer | 标准化 README、API 文档、技术教程、用户指南、中英翻译 | `npx skills add shubhamsaboo/awesome-llm-apps@technical-writer -y -g` |
| doc-coauthoring | 长文档协作：RFC、系统设计文档、团队规范打磨 | `npx skills add anthropics/skills@doc-coauthoring -y -g` |
| docx | Word 文档创建、编辑、格式转换 | `npx skills add anthropics/skills@docx -y -g` |
| pptx | PPT 演示文稿生成与编辑 | `npx skills add anthropics/skills@pptx -y -g` |
| pdf | PDF 合并 / 拆分 / OCR / 水印 | `npx skills add anthropics/skills@pdf -y -g` |
| xlsx | Excel / CSV 数据处理、公式、图表 | `npx skills add anthropics/skills@xlsx -y -g` |

### ④ 架构设计与代码质量（5 个）

> 来源仓库活跃度（2026-08-27 核实）：[obra/superpowers](https://github.com/obra/superpowers) ≈278k stars、支持 Claude Code / OpenCode / Codex 等十余种 harness；[wshobson/agents](https://github.com/wshobson/agents) ≈39k stars，本身就是插件市场，也可整体接入：`/plugin marketplace add wshobson/agents`；[shubhamsaboo/awesome-llm-apps](https://github.com/shubhamsaboo/awesome-llm-apps) ≈134k stars（条目位置会随版本调整，装前先 find 确认全路径）。

| 名称 | 用途 | 安装命令 |
|------|------|----------|
| planning-with-files | 复杂任务自动拆解，生成 task_plan.md / progress.md，支持会话恢复 | `npx skills add othmanadi/planning-with-files@planning-with-files -y -g` |
| project-planner | 项目需求梳理、架构设计、开发计划、里程碑拆解 | `npx skills add shubhamsaboo/awesome-llm-apps@project-planner -y -g` |
| architecture-patterns | 架构模式推荐、架构设计指导（Clean / Hexagonal / DDD） | `npx skills add wshobson/agents@architecture-patterns -y -g` |
| architecture-decision-records | ADR 架构决策记录生成与维护 | `npx skills add wshobson/agents@architecture-decision-records -y -g` |
| requesting-code-review | 专业代码审查与质量优化建议 | `npx skills add obra/superpowers@requesting-code-review -y -g` |

### ⑤ 记忆与上下文管理（3 个）

> memory-* 三件套实测来自第三方小仓库 nhadaututtheky/neural-memory（安装量仅三位数、活跃度一般）；要长期记忆优先用下方 neural-memory MCP，装前务必 `npx skills find` 核对。

| 名称 | 用途 | 安装命令 |
|------|------|----------|
| memory-intake | 经验、踩坑、项目规范结构化录入记忆库 | `npx skills add nhadaututtheky/neural-memory@memory-intake -y -g` |
| memory-audit | 记忆库健康检查，清理无效 / 过期内容 | `npx skills add nhadaututtheky/neural-memory@memory-audit -y -g` |
| memory-evolution | 基于真实使用优化记忆库，做整合 / 裁剪 / 关联 | `npx skills add nhadaututtheky/neural-memory@memory-evolution -y -g` |

### ⑥ 测试与自动化（2 个）

| 名称 | 用途 | 安装命令 |
|------|------|----------|
| webapp-testing | 用 Playwright 做 E2E 测试，验证前端功能、抓 console、截图 | `npx skills add anthropics/skills@webapp-testing -y -g` |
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
| audit-website | 网站 SEO / 性能 / 安全 / 无障碍等 260+ 审计规则、21 类目全站体检（仓库 2026-08-27 口径；社区小项目 ≈90 stars，可用但更新节奏一般） | `npx skills add squirrelscan/skills@audit-website -y -g` |
| skill-creator | 创建自己的 Skill，封装团队工作流 | `npx skills add anthropics/skills@skill-creator -y -g` |

> 32 个分类小计：1 + 9 + 6 + 5 + 3 + 2 + 4 + 2 = **32**。

---

## 8 个亲测 MCP 速查

> 配置前先装好对应依赖（`pip install` 或 `npm install -g`），再粘贴 JSON 到 `mcp.json`，重启 Claude Code。仅 `figma-developer-mcp` 明确需要 API Key。

| # | 名称 | 用途 | 是否需 Key |
|---|------|------|-----------|
| 1 | neural-memory | 跨会话 / 跨项目长期记忆，模仿人脑结构，本地 SQLite 存储（PyPI 活跃维护中） | 否 |
| 2 | playwright | 浏览器自动化、E2E 测试、表单 / 导航操作、网络拦截 | 否 |
| 3 | filesystem | 本地文件系统访问、批量文件操作 | 否 |
| 4 | sequential-thinking | 复杂问题拆成多步结构化推理，推理链可视化 | 否 |
| 5 | web_reader ⚠️ | 原 npm 包已检索不到（2026-08-27 核实），下面 JSON 已换成官方 fetch 替代 | 否 |
| 6 | figma-developer-mcp | 读 Figma 设计稿、提样式、生成代码（GLips/Figma-Context-MCP，npm 持续更新至 v0.13.x） | 是（Figma Token） |
| 7 | supercharged-figma | Figma 画布实时编辑、批量设计操作（需装 Figma 插件；npm 活跃，v1.0.10 @ 2026-05） | 否（插件配对） |
| 8 | 4_5v_mcp ⚠️ | npm 包已检索不到（2026-08-27 核实），安装来源无法核实，建议跳过 | 视实现而定 |

### MCP 配置 JSON（直接复制）

**1. neural-memory**（先装依赖：`pip install neural-memory`——只发 PyPI，官方没有 npm 版；2026-08 仍活跃迭代，当前 v4.62.0；官方文档里 MCP 的命令是 `nmem-mcp`，不是包名）

```json
{
  "mcpServers": {
    "neural-memory": {
      "command": "nmem-mcp"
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

**5. web_reader**（⚠️ 原 `web-reader-mcp` npm 包 2026-08-27 在 registry 已检索不到，原配置大概率拉不下来。网页抓取转 Markdown 换成官方 fetch MCP——Anthropic 维护、PyPI 活跃，需本机有 `uvx`（装 uv 即得）：）

```json
{
  "mcpServers": {
    "fetch": {
      "command": "uvx",
      "args": ["mcp-server-fetch"]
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

**8. 4_5v_mcp**（⚠️ 2026-08-27 核实：npm 上已检索不到这个包，安装来源无法核实，原配置不放了。有图片分析、UI 组件识别需求的，先用 `npx skills find` 找替代 skill，或等作者博客更新推荐。）

---

## 作者新手推荐安装顺序

1. 先装 `find-skills`，等于装了"应用商店"。
2. 装新手入门 10 个：`find-skills` + `frontend-design` + `technical-writer` + `docx` + `pptx` + `pdf` + `requesting-code-review` + `brainstorming` + `systematic-debugging`（+ 任选其一凑 10）。
3. 配 `neural-memory` MCP，解决跨会话记忆丢失的核心痛点。
4. 按自己的开发场景按需补齐 32 个与对应 MCP。
5. 用 `skill-creator` 开发自己的专属 Skill。

**一句话**：新手先这 10 个 + neural-memory MCP，实打实跑一个月，卡在具体场景再按需补——skill 是「按需加」不是「多多益善」，装得多不如用得顺。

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
- skills CLI 仓库：<https://github.com/vercel-labs/skills>
- 第三方仓库与 npm/PyPI 包存活状态复核日期：**2026-08-27**（方式：逐一访问 GitHub 主页与 npm/PyPI registry）

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
