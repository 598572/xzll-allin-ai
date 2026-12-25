# Plugins（插件）

> 打包好的能力合集——一个插件里可同时装 Skills/Subagent/Hooks/MCP，一键装齐。
>
> ← 回 [02-组件总览](./02-组件总览.md) | 完整命令见 [12-命令速查表](./12-命令速查表.md) | 组织管控见 [25-企业部署与管控](./25-企业部署与管控.md)
>
> 对照 [code.claude.com/docs/en/plugins](https://code.claude.com/docs/en/plugins) 与 [manifest 参考页](https://code.claude.com/docs/en/plugins/manifest-reference) 核实，核实日期 2026-08-27，**2026-11-17 增量复核字段表/数据目录/LSP 节**；**2026-11-24 复核**：官方已把 plugins 拆成 overview / install / create / components / manifest-reference / dependencies / evals / publish / security / loading / marketplace-reference / troubleshooting / cli-reference / code-intelligence 分页，按新结构逐条重核，纠正「清单必需」「卸载靠删目录」「Hook 受 allow/deny 约束」几处漂移；CC 版本以官方为准。

**① 一句话**：插件是「打包好的能力合集」——一个目录里可以同时装几个 Skills、几个 Subagent、几个 Hooks、几个 MCP 服务，Claude Code 把它**当一个单元安装和加载**，你一键装上就全有。

**② 为什么需要**：Skills / Hooks / MCP 单个配太碎。社区或官方把一整套方案（比如「GitHub 全家桶」：GitHub MCP + PR 审查 skill + commit 工作流）打包成插件，你装一个就齐活，省去逐个配置。

**②.1 与 Skills / Subagent / Hooks / MCP 的分工**：这几样**不打包也能用**。装插件不是「更高级」，只是换一种分发方式。

| 能力 | 散装（不打包） | 打包进插件后 | 什么时候该打包 |
|---|---|---|---|
| Skill | `~/.claude/skills/`（全机器可用）或项目 `.claude/skills/` | 插件 `skills/<name>/SKILL.md`；命令变成 `/<plugin>:<skill>` | 要分发给队友、装到多个项目、发带版本号的 release |
| Subagent | 项目或用户目录下的 agent 定义 | 插件 `agents/*.md`；名字 `my-plugin:security-reviewer` | 同上 |
| Hook | settings 文件里的 `hooks` | 插件 `hooks/hooks.json`，形状同 settings 的 `hooks` | 同上 |
| MCP | `.mcp.json` 或各 scope 的配置 | 插件根 `.mcp.json`；`/mcp` 里显示 `plugin:my-plugin:db` | 同上 |
| 只有你一个人、一个项目在用 | 保持散装 | — | 不用插件 |

官方的判断标准就一句：这套配置只服务一个项目或只服务你，就别动；要分享给队友、装进多个项目、发版本化的 release，才做成插件。

插件还带来一个结构性的好处：**命名空间**。两个插件都可以提供一个叫 `hello` 的 skill，互不冲突，因为各自的命令是 `/my-first-plugin:hello` 这种带前缀的形式。

| 情况 | 用不用插件 |
|---|---|
| 一个 skill 只你自己用 | 不用，放 `~/.claude/skills/` |
| 一套 skill + hook + MCP 要给全组 | 用 |
| 要发带版本号的 release | 用，走自己的市场 |
| 只想试一下别人发来的插件代码 | 不装，`--plugin-dir` 临时加载 |
| 在 claude.ai 聊天或 Cowork 里用插件 | 另有一套，同一个目录能装、加载的组件子集不同，以官方为准 |
| 想在 VS Code / JetBrains 里用 Claude Code | 那是扩展 / 插件（IDE 意义上的），不是 Claude Code 插件 |

先分清两个「市场」：本文说的插件市场是**带 `.claude-plugin/marketplace.json` 的仓库或目录**——一份目录清单，不是托管商店。它和 Claude Marketplace 网站（claude.com/marketplace，浏览插件、connector、合作伙伴产品）不是一回事，后者不能用 `/plugin marketplace add` 添加。

**②.2 启用中的插件给每个会话加了什么**：插件一旦启用，就是**每个会话的一部分**，不只是你用到它的那个会话。装之前先掂量三件事：

| 它加了什么 | 表现 | 怎么控制 |
|---|---|---|
| 上下文 | 凡是 Claude 能自己调用的 skill / agent / command，名字和描述**每回合**都在上下文里，计入用量、挤占上下文窗口——哪怕这个会话根本没用到它。skill / agent 的全文只在被用到时才加载；MCP 服务器每回合加多少，取决于 MCP tool search | 不想被自动触发的 skill 加 `disable-model-invocation: true` |
| 进程 | 它定义的 MCP 服务器在启用了它的每个会话里随会话运行，hooks 到事件就触发 | 不用就 disable |
| 权限 | 它跑的东西以你的身份跑 | 装之前审，见 ⑪ |

占用可以分三个时点看：

- **装之前**：`/plugin` 的 **Marketplaces** 标签里打开插件，官方市场的插件有 **Context cost** 估算。
- **装之后**：**Installed** 标签的 **Not used recently** 分组列出可以关掉的插件。
- **不想卸载但想停**：`/plugin` 里 disable，或 shell 里 `claude plugin disable`。

我的经验值是**同时启用别超过 5 个**——每个启用的插件都占上下文，多了拖慢会话启动、挤占 token。

---

**③ 安装 / 更新 / 移除**

### ③.1 装（终端）

官方插件市场 `claude-plugins-official` 在首次启动交互式终端会话时自动注册（managed policy 挡住除外）；社区市场不会自动加。

```text
/plugin install commit-commands@claude-plugins-official
```

在会话里，这条命令**不会立刻装**：它打开 `/plugin` 面板停在这个插件的详情页，让你先审一遍、选好 scope。不带插件名敲 `/plugin` 则开在 **Discover** 标签，可以输入搜索，按 Enter 进详情。

详情页看这几块：

| 区块 | 内容 |
|---|---|
| **Will install** | 将装进的 commands / agents / skills / hooks / MCP 和 LSP 服务器 |
| **Last updated** | 官方市场的插件才显示 |
| **Context cost** | 官方市场才显示，两个 token 估算：**Every turn** 是每条消息多带的，**When invoked** 是 skill / agent 被加载时才加的。从 Discover 列表点进去的面板不显示它——要么在命令里点名市场打开，要么从 **Marketplaces** 标签进 |
| `Components will be discovered at installation` | 本地或自定义市场没有组件数据时的占位 |

插件能跑 hooks 和 MCP 服务器，所以这一页要读完再装。

别人发你的安装命令里 `@` 后面不是 `claude-plugins-official`，先加那个市场（见 ③.4）再装。

### ③.2 选 scope

| 选项 | scope | 写到哪 | 谁生效 |
|---|---|---|---|
| Install for you | user | `~/.claude/settings.json` 的 `enabledPlugins` | 这台机器上你的所有项目 |
| Install for all collaborators on this repository | project | `.claude/settings.json`（提交进仓库） | 仓库的每个协作者。但提交的只是「启用」这一项，不会把插件下载到别人机器——每个协作者 clone 后各自跑一次 `claude plugin install <name>@<marketplace> --scope project` |
| Install for you, in this repo only | local | `.claude/settings.local.json` | 只有你、只在这个仓库 |

三条规则：

- 同一插件在几个 scope 都设了：**local 覆盖 project，project 覆盖 user**。
- 终端、桌面 app 的本地会话、VS Code 扩展读的是同一批 settings 文件，user scope 装一次三处都能用。
- 作者用 `defaultEnabled` 设成默认关闭的插件，装了也不启用，要 `claude plugin enable <name>` 或在 **Installed** 标签里手动打开。

### ③.3 读安装摘要

摘要的最后一句告诉你这个插件现在能不能用：

| 最后一句 | 含义 | 要做什么 |
|---|---|---|
| `Plugin is now active.` | 现在就能用 | 不用 reload |
| `Plugin is now active.` 后面跟一句以 `Its bundled MCP server needs` 开头的提示 | 插件生效了，但它自带的 MCP 服务器缺配置，起不来 | **Installed** 标签选中该插件 → **Configure** |
| `Run /reload-plugins to apply.` | 需要 reload | 面板关闭并替你执行 reload。如果 reload 会让 prompt cache 失效，它先警告并把插件留在 pending；`/reload-plugins --force` 强制激活，代价是一次不走缓存的请求 |
| 摘要里有 `The plugin couldn't` | 加载失败 | 开 `/plugin` 的 **Errors** 标签看原因 |

确认装好了，三个地方看：输入 `/`，插件 的 skill 列在它的名字下，形如 `/<plugin>:<skill>`（`commit-commands` 是 `/commit-commands:commit`）；**Installed** 标签列出插件和 scope；shell 里 `claude plugin list`，打印带 `Version`、`Scope`、`Status` 的同一份列表。

### ③.4 其他入口与加市场

| 入口 | 怎么装 |
|---|---|
| shell | `claude plugin install <name>@<marketplace>` |
| 桌面 app（Code 标签的本地或 SSH 会话） | 输入框旁的 **+** → **Add plugins**（菜单里显示 **Plugins** 的，选它再选 **Browse plugins**；没有 Browse 就选 **Manage plugins**）→ 选插件 → 选 scope |
| VS Code 扩展 | 输入框敲 `/plugins` 开 **Manage plugins** → **Plugins** 标签搜索 → **Install**。列表为空先去 **Marketplaces** 标签加 `anthropics/claude-plugins-official`。改动对打开的会话即时生效，不用重启 |
| 云端会话（含浏览器里的 claude.ai/code） | 没有插件浏览器，也不加载你在 user / local scope 装的插件；只有组织通过 managed settings 分发的才见 |
| claude.com/marketplace | 插件页的 **Claude Code** 按钮复制 shell 形式的安装命令 `claude plugin install <name>@claude-plugins-official` |

加市场的方式，按手头的东西选：

| 要做的事 | 命令 | 备注 |
|---|---|---|
| 加市场（shell） | `claude plugin marketplace add <source>` | `<source>` 是 GitHub `owner/repo` 简写、URL 或本地路径 |
| 加市场（会话内） | `/plugin marketplace add <source>` | 例：`/plugin marketplace add anthropics/claude-plugins-community` |
| 加市场并安装一步到位（shell） | `claude plugin install deploy-helper --marketplace your-org/your-marketplace` | 需 v2.1.292+；市场没加会先加 |
| 加市场并安装一步到位（会话内） | `/plugin install deploy-helper --marketplace your-org/your-marketplace` | 需 v2.1.275+ |
| 加 claude.ai 上托管的市场 | `claude plugin marketplace add --claudeai <name>` | 名字以 `claudeai-` 开头的市场托管在 claude.ai |
| 看已加的市场及其来源 | `claude plugin marketplace list` | 审插件的第一步也是它 |
| 移除市场 | `claude plugin marketplace remove <name>` | 会连带卸载从它装的所有插件 |

注意 `/plugin install <source>` 这种直接带路径、URL 或 `owner/repo` 的写法**不会安装**，而是报「marketplace not found」。要一条命令装，用上表带 `--marketplace` 的形式。装时用哪个 `@` 后缀，以该市场 `marketplace.json` 里的 `name` 为准，`/plugin marketplace list` 能看到。

### ③.5 `claude plugin install` 的 flag

| flag | 作用 | 版本 |
|---|---|---|
| `-s, --scope <scope>` | `user` / `project` / `local`，默认 `user` | — |
| `--config <key=value>` | 设 manifest `userConfig` 声明的选项，每个选项重复一次 flag。写成 `<server>.<key>` 则是设插件内打包的 MCP server 在自己 `user_config` 里声明的配置 | `<server>.<key>` 形式需 v2.1.285+ |
| `-y, --yes` | 免掉 `Run this command now?` 提示 | — |
| `--accept-command <sha256>` | 按上一次 `--json` 运行在 `shownCommand` 里报出的 sha256 接受那条命令，代替 `-y`；两者不能同用 | 需 v2.1.271+ |
| `--json` | stdout 最后一行输出一个 JSON 对象，给脚本用 | 需 v2.1.268+ |
| `--marketplace <source>` | 从该市场装裸名插件，市场没加先加 | 需 v2.1.292+ |

大多数插件装时不问任何东西。只有市场条目**用一条命令来安装**、或给下载设了 `headersHelper` 的插件，会先打印那条命令并问 `Run this command now? [y/N]`。没有 TTY 时这条问句是过不去的：

- stdin 或 stdout 不是 TTY，又没给 `-y` 或 `--accept-command`：安装被拒，输出说明命令只是被展示了，exit 1。
- Claude 通过自己的 Bash tool 跑这条命令：`-y` 被忽略，得你自己在终端跑。

`claude plugin install formatter@my-marketplace --scope project` 成功时输出 `Successfully installed plugin: formatter@my-marketplace (scope: project)`。终端里成功行省掉 `Successfully`；stdout 或 stderr 不是终端时保留。没装成新东西时输出会说明原因：

| 输出 | 含义 | exit |
|---|---|---|
| `Plugin "formatter@my-marketplace" is already installed (scope: project)` | 这个 scope 已经装过 | 0 |
| `Aborted.` | 你拒绝了 command source 的提示 | 1 |
| `Aborted — the command was not run.` | 你拒绝了 `headersHelper` 提示，或没有 TTY 无法确认 | 1 |

给脚本用的 `--json` 结果：**只解析最后一行**，因为市场声明的命令会打印在它前面。三个字段一定有：`command`（跑的子命令）、`outcome`（`ok` 或 `failed`）、`message`。`pluginId`、`scope`、`failureCode` 等按情况出现。v2.1.330+ 另有两个字段报告 command source 跑得怎么样：`commandPrinted`（安装成功且 source 的命令往 stderr 写了东西）和 `commandFailed`（source 的命令出错退出、被信号杀掉或超时）。用法错误（比如 `--scope` 写错）不打印结果行，原因在 stderr，exit 1。

`plugin uninstall`、`plugin update`、`plugin enable`、`plugin disable` 的 `--json` 打印同一种对象。市场命令的 `command` 取值是 `marketplace-add` / `marketplace-remove` / `marketplace-update`：

```json
{"command":"marketplace-remove","outcome":"ok","marketplace":"your-marketplace","message":"Successfully removed marketplace: your-marketplace"}
```

失败时多一个 `failureCode`（如 `invalid_source`）。参数是保留名 `anthropic-plugin-directory` 时，add 和 remove 可能不打印结果行，要看退出码。

所有子命令共用的约定：exit `0` 成功、`1` 失败（`validate` 多一个 `2` 表示意外错误）；`<plugin>` 参数写 `name` 或 `name@marketplace`，两个市场有同名插件时用带后缀的写法，`configure` 和 `restore-set-aside` 只接受带后缀的写法；`claude plugins` 是 `claude plugin` 的别名。

### ③.6 更新

| 做法 | 说明 |
|---|---|
| 手动 | `claude plugin update <name>`，然后在打开的会话里 `/reload-plugins`。`update` 的 `--scope` 除了三个常规值还接受 `managed` |
| 自动 | auto-update 是**用户侧按市场开的设置**，在后台拉新版本。没默认自动更新的市场，要么给这个市场打开 auto-update，要么手动更新。开关入口在官方 install 页的 Keep plugins updated 一节，以官方为准 |

版本号决定更新有没有效果，这一步最容易漏：

| `plugin.json` 里的 `version` | `claude plugin update` 的行为 |
|---|---|
| 写了，之后推提交但没改它 | 打印 `<name> is already at the latest version (1.0.0).`，用户继续用旧的那份 |
| 写了，每次发布都递增 | 正常更新 |
| 不写（git 托管的市场） | Claude Code 改用 commit SHA 判断，推了就能更新 |

所以二选一：每次发布都递增 `version`；或者在 git 托管的市场里干脆不写它。

### ③.7 移除

```bash
claude plugin uninstall <plugin> --scope <scope>
```

卸完检查它删了什么、留了什么：

| 东西 | 去留 |
|---|---|
| 持久化数据 | 默认：这是最后一个安装 scope 时，连插件的数据目录一起删；`--keep-data` 可保留 |
| 缓存文件 | 插件文件在 `~/.claude/plugins/cache/` 下留 14 天，等后台清扫；卸掉最后一个插件后，孤儿目录会留到你装下一个插件为止。想立刻删，自己删 `~/.claude/plugins/cache/<marketplace>/<plugin>/` |
| 市场 | 不信任市场的 owner 就把市场也移除，这会卸载从它装的所有插件 |

**④ 组件类型全表**：每种组件有一个默认目录，也可以在 `plugin.json` 里用一个键改位置或内联声明。都用默认目录时，清单可以不写。

| 组件 | 默认位置 | 加载后你看到 | 清单里的键 | 何时用 |
|---|---|---|---|---|
| Skill | `skills/<name>/SKILL.md` | `/my-plugin:review`；用户请求匹配描述时 Claude 自动加载 | `skills` | 给 Claude 一段按需加载的指令 |
| Command | `commands/*.md` | `/my-plugin:about` | `commands` | 旧式写法，frontmatter 同 skill；新写的用 skills，`commands/` 留给已有文件 |
| Subagent | `agents/*.md` | 名为 `my-plugin:security-reviewer`，`@agent-my-plugin:security-reviewer` 调用 | `agents` | 要独立上下文窗口的角色 |
| Hook | `hooks/hooks.json` | 生命周期事件触发，如每次编辑后 | `hooks` | 每次编辑后格式化这类确定性动作 |
| MCP server | `.mcp.json` | `/mcp` 里 `plugin:my-plugin:db` | `mcpServers` | 接外部系统的工具 |
| LSP server | `.lsp.json` | 编辑后的诊断行、只读的 `LSP` 工具 | `lspServers` | 让 Claude 看到类型错误、按符号找定义 |
| Monitor | `experimental.monitors` 指向的 JSON | 会话开始（或某个具名 skill 首次运行）时起的后台 shell，输出变成给 Claude 的通知 | `experimental.monitors` | 盯日志这类要持续观察的事 |
| Output style | `output-styles/<name>.md` | `/output-style` 里 `my-plugin:terse` | `outputStyles` | 改 Claude 回复的格式和措辞 |
| Color theme | `themes/<slug>.json` | `/theme` 里带 `my-plugin` 标记的主题 | `experimental.themes` | 改界面配色 |
| Workflow | `workflows/*.js` | `/my-plugin:audit-routes`：`meta` 块 + 编排多个 subagent 的脚本 | `workflows` | 多 subagent 的批处理 |
| Executable | `bin/` | 插件启用期间，这个目录进 Claude 跑命令那个 shell 的 `PATH`，按名字就能调 | — | 插件自带命令行工具 |
| Hooks module（mod） | — | 用 JavaScript 函数写的 hooks，还能画面板、加命令；带它的插件叫 mod | `types`（声明用的 `.d.ts`） | 见 [23-Mods与动态工作流](./23-Mods与动态工作流.md) |
| Channel | — | 绑定到插件某个 MCP server 的消息通道 | `channels` | 把消息渠道接进来 |

`scripts/` 只是约定，Claude Code 不找它：hook 靠路径指向里面的文件，如 `${CLAUDE_PLUGIN_ROOT}/scripts/format.sh`。

下面是一个把常用组件凑齐的 `my-plugin`。每一段都是官方页面里能通过 validate 的最小示例，目的是看清形状：

```
my-plugin/
├── .claude-plugin/
│   └── plugin.json          # 清单：这个子目录里只放它
├── skills/
│   └── review/
│       └── SKILL.md
├── commands/
│   └── about.md
├── agents/
│   └── security-reviewer.md
├── hooks/
│   └── hooks.json
├── scripts/
│   └── format.sh
├── .mcp.json
└── .lsp.json
```

Skill，用户也能直接跑成 `/my-plugin:review`：

```markdown
---
description: Reviews a pull request for style and test coverage. Use when asked to review code.
---

Review the changed files. Report style problems first, then missing tests.
```

Command，成为 `/my-plugin:about`：

```markdown
---
description: Summarize the repository
---

Summarize what this repository does in three sentences.
```

Subagent，frontmatter 给名字和使用时机，正文是它的 system prompt：

```markdown
---
name: security-reviewer
description: Reviews code changes for security issues. Use after edits to authentication or input handling.
model: sonnet
---

You are a security reviewer. Read the changed files and report injection, authentication, and secrets-handling risks.
```

Hook，Claude 写或编辑文件后跑插件里的 `scripts/format.sh`：

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "\"${CLAUDE_PLUGIN_ROOT}/scripts/format.sh\""
          }
        ]
      }
    ]
  }
}
```

`scripts/format.sh`：

```bash
#!/bin/bash
npx prettier --write .
```

Monitor，`experimental.monitors` 指向的文件里是一个数组，这条盯错误日志：

```json
[
  {
    "name": "error-log",
    "command": "tail -F ./logs/error.log",
    "description": "Application error log"
  }
]
```

Output style：

```markdown
---
name: terse
description: Answer in as few words as possible
keep-coding-instructions: true
---

Keep every reply short. Skip preambles and summaries.
```

Workflow：

```javascript
export const meta = {
  name: 'audit-routes',
  description: 'Audit every route handler for missing auth checks',
}

const found = await agent('List every .ts file under src/routes/.', {
  schema: { type: 'object', required: ['files'], properties: { files: { type: 'array', items: { type: 'string' } } } },
})

const audits = await pipeline(found.files, file =>
  agent(`Audit ${file} for missing authentication checks.`, { label: file }),
)

return audits.filter(Boolean)
```

MCP server，插件里带一个本地 server：

```json
{
  "mcpServers": {
    "db": {
      "command": "node",
      "args": ["${CLAUDE_PLUGIN_ROOT}/server.js"]
    }
  }
}
```

加完组件后，在运行中的会话里 `/reload-plugins`，或者开新会话。加载前先自检：在插件目录下跑 `claude plugin validate .`。

**⑤ 从空目录建一个插件（可跑 demo）**

官方的入门走法：一个插件只带一个 skill，用 `--plugin-dir` 加载——它让插件只在那一个会话里生效，不用安装。组件一个都不是必需的，一个 skill 是能看清目录布局的最小例子。

**1. 建目录**

```bash
mkdir -p my-first-plugin/.claude-plugin
```

**2. 写清单**，存为 `my-first-plugin/.claude-plugin/plugin.json`：

```json
{
  "name": "my-first-plugin",
  "description": "A greeting plugin to learn the basics",
  "version": "1.0.0",
  "author": {
    "name": "Your Name"
  }
}
```

四个字段的作用：`name` 必填，标识插件，也是它提供的每个 skill 和 agent 的前缀，别带空格；`description` 是用户在 `/plugin` 里看到的说明；`version` 可选，写了就把用户钉在这个版本直到你改；`author` 是署名，里面 `name` 必填，`email`、`url` 可选。

`.claude-plugin/` 里**只放 `plugin.json`**。下一步加的 skill 直接放在 `my-first-plugin/` 下，和这个子目录并列。

**3. 加一个 skill**

```bash
mkdir -p my-first-plugin/skills/hello
```

创建 `my-first-plugin/skills/hello/SKILL.md`：

```markdown
---
name: hello
description: Greet the user with a friendly message
disable-model-invocation: true
---

Greet the user warmly and ask how you can help them today.
```

`disable-model-invocation: true` 表示 Claude 不会自己运行这个 skill；想让它自动运行就把这行删掉。skill 的命令是插件名加 skill 名，所以这个是 `/my-first-plugin:hello`。

**4. 校验**

```bash
claude plugin validate ./my-first-plugin
```

打印它检查的清单路径和 `✔ Validation passed` 就对了。打印 `✘ Validation failed` 的话，结果行上面每一行点名一个要改的字段。

**5. 跑起来**

```bash
claude --plugin-dir ./my-first-plugin
```

启动后在会话里：

```text
/my-first-plugin:hello
```

Claude 回一句问候。这个插件只在带 `--plugin-dir` 启动的会话里加载。

**三条后续路径**：

| 需求 | 做法 |
|---|---|
| 让 Claude 陪你把更大的插件搭出来并校验 | 从 `claude-plugins-official` 装 `plugin-dev` 插件，跑 `/plugin-dev:create-plugin` 加一段描述 |
| 脚手架，之后每个会话都加载 | `claude plugin init`，见下表 |
| 临时加载目录、`.zip` 或 URL | `--plugin-dir <目录或 .zip>`、`--plugin-url <url>`，都只管一个会话 |

`claude plugin init`（别名 `new`）在 `~/.claude/skills/<name>/` 生成插件，下次会话以 `<name>@skills-dir` 加载，不用装市场：

| flag | 作用 |
|---|---|
| `--description <text>` | 清单的 description |
| `--author <name>` | 作者名，默认取 `git config user.name` |
| `--author-email <email>` | 作者邮箱，默认取 `git config user.email` |
| `--with <components...>` | 顺便生成 `skills`、`agents`、`hooks`、`mcp`、`lsp`、`output-style`、`channel` 的起始文件 |
| `-f, --force` | 覆盖目标处已有的 `.claude-plugin/` |

```bash
claude plugin init my-helper --with skills hooks
```

成功时打印 `Created plugin "my-helper" at ~/.claude/skills/my-helper`，后面跟着它加载时的 id 和关掉它的 `claude plugin disable` 命令。它没有「换位置」的 flag，要建在项目里就手动建目录。遇到下面三种情况 exit 1 且不写任何东西：`--with` 的值不认识；目标处已有脚手架又没加 `--force`；组织的 managed settings 挡了 skills 目录插件（allowlist 里没有 `skills-dir`，或 blocklist 点了名）。

**把已有的 `.claude/` 配置搬进插件**：文件位置和名字都会变。

| 散装时 | 进插件后 |
|---|---|
| `.claude/skills/`、`.claude/agents/`、`.claude/settings.json` 里的 hooks、`.mcp.json` | 插件根下的 `skills/`、`agents/`、`hooks/hooks.json`、`.mcp.json` |
| `/hello` | `/my-plugin:hello` |

**⑥ plugin.json 字段全表**：清单本身是可选的——不写它，Claude Code 按标准目录加载找到的组件，插件名取市场条目里的（用 `--plugin-dir` 加载时取目录名）。要元数据、要把组件放到默认目录之外、要 `userConfig` 或内联声明组件时才写。文件里只有 `name` 是必填。

元数据与行为字段：

| 字段 | 类型 | 说明 |
|---|---|---|
| `name` | string | **唯一必填**。kebab-case，每个组件都以它作命名空间。禁 `@` `:` 空格、路径分隔符、控制字符与双向格式字符 |
| `displayName` | string | 界面上代替 `name` 显示的名字 |
| `version` | string | 设了就把用户钉在这个版本，直到你改它（见 ③.6） |
| `description` | string | `/plugin` 里给用户看的说明 |
| `author` | object | `name` 必填，`email`、`url` 可选。类型就是对象，别写成字符串 |
| `homepage` | string | 文档 URL，必须能解析成 URL |
| `repository` | string | 源码仓库 URL，不校验 |
| `license` | string | SPDX 标识，如 `MIT`、`Apache-2.0` |
| `keywords` | string[] | 检索标签 |
| `metadata` | object | 自由 JSON 对象，放你自己的数据；Claude Code 不读 |
| `icon` / `documentationUrl` / `supportUrl` / `privacyPolicyUrl` / `termsOfServiceUrl` | string | Anthropic 目录的列表展示用；Claude Code 不读 |
| `defaultEnabled` | boolean | 默认 `true`；设 `false` 则装了不启用，需用户手动开 |
| `engines` | object | `claude-code` 键下的 semver 范围，如 `"engines": { "claude-code": ">=2.1.400" }`。需 v2.1.323+；要兼容 v2.0.15–v2.1.75 就别写，这些版本会以 `Unrecognized key` 拒绝整份清单 |
| `dependencies` | (string \| object)[] | 依赖的其他插件，见 ⑦ |
| `network` | object | 插件会访问的主机，如 `"network": { "hosts": ["api.example.com"] }`，语法同 `sandbox.network.allowedDomains`。`claude plugin validate` 会列出它们，但这个字段本身不放行也不拦截任何主机。需 v2.1.328+ |
| `userConfig` | object | 启用插件时向用户收集的值，见下 |
| `types` | path | 声明 mod 的 `$.state` 值和 `$` 名词的 `.d.ts` 文件 |
| `channels` | object[] | 插件提供的消息通道，每条绑定到它的某个 MCP server |
| `$schema` | string | 给编辑器自动补全用的 JSON Schema URL，加载时忽略 |

组件声明字段：

| 字段 | 接受的形式 | 和默认目录的关系 |
|---|---|---|
| `skills` | 路径或路径数组 | **追加到**默认的 `skills/` 扫描。每个路径是一堆 `<name>/SKILL.md` 子目录，或直接放着 `SKILL.md` 的单个目录；`"."` 指插件根 |
| `commands` | 路径、路径数组或对象 | **替换**默认的 `commands/` 扫描。对象是「命令名 → `source`（文件路径）或 `content`（内联正文）」的映射 |
| `agents` | 路径或路径数组，只收文件 | **替换**默认的 `agents/` 扫描；不收目录 |
| `hooks` | 路径、对象或二者数组 | `.json` hook 文件或内联配置，与 `hooks/hooks.json` **一起加载** |
| `mcpServers` | 路径、对象或二者数组 | `.json` MCP 配置、`.mcpb` / `.dxt` bundle 或按名字的内联配置，与 `.mcp.json` **一起加载**；后声明的同名 server 覆盖先前的 |
| `lspServers` | 路径、对象或二者数组 | `.json` LSP 配置或内联配置，与 `.lsp.json` 一起加载 |
| `outputStyles` | 路径 | 如 `"./styles/"` |
| `workflows` | 路径 | 自定义位置 |
| `experimental` | object | `themes`、`monitors`、`evals` 等实验性组件的路径 |

一份把大多数键都用上的清单，在含有各被引用路径的插件目录里能通过校验：

```json
{
  "name": "deploy-tools",
  "displayName": "Deploy Tools",
  "version": "1.2.0",
  "description": "Deployment commands, a review agent, and a status monitor",
  "author": {
    "name": "Example Team",
    "email": "dev@example.com",
    "url": "https://example.com"
  },
  "homepage": "https://example.com/docs/deploy-tools",
  "repository": "https://github.com/example/deploy-tools",
  "license": "MIT",
  "keywords": ["deployment", "ci"],
  "defaultEnabled": true,
  "dependencies": ["secrets-vault"],
  "metadata": { "catalogId": "cat-123" },
  "skills": ["./extra-skills/"],
  "commands": {
    "status": {
      "source": "./commands/status.md",
      "description": "Show the current deployment status"
    },
    "about": {
      "content": "Explain what the deploy-tools plugin provides.",
      "description": "Describe this plugin"
    }
  },
  "agents": ["./agents/reviewer.md"],
  "hooks": "./config/extra-hooks.json",
  "mcpServers": {
    "deploy-api": {
      "command": "node",
      "args": ["${CLAUDE_PLUGIN_ROOT}/server.js"]
    }
  },
  "lspServers": "./.lsp.json",
  "outputStyles": "./styles/",
  "experimental": {
    "themes": "./themes/",
    "monitors": "./config/monitors.json"
  },
  "userConfig": {
    "api_token": {
      "type": "string",
      "title": "API token",
      "description": "Token for the deployment API",
      "sensitive": true
    }
  }
}
```

**不认识的键怎么处理**，这条分界要记牢：

| 写错的位置 | 结果 |
|---|---|
| 顶层多了一个键 | 被剥掉，插件照常加载；`claude plugin validate` 报警告 |
| `userConfig` 选项、`channels` 条目、`lspServers` 配置、`monitors` 条目里多了一个键 | 这些对象是严格的：报错，插件不加载 |

**`userConfig`**：插件的用户设置项声明，装插件或启用时向用户收集。

| 每项的字段 | 说明 |
|---|---|
| `type` | `string` / `number` / `boolean` / `directory` / `file` |
| `title`、`description` | 必填 |
| `default` / `options` / `required` / `sensitive` / `min` / `max` | 可选；`sensitive: true` 标记敏感值 |

脚本里用 `claude plugin install ... --config <key=value>` 设值。MCP server 配置里可以写 `${user_config.KEY}` 引用某个选项，但它必须指向清单里声明过的选项，否则 validate 报错。

**`claude plugin validate` 的三种结果**：

| 结果 | 含义 |
|---|---|
| `Validation passed` | 清单能加载 |
| `Validation passed with warnings` | 能加载，但有该改的：未知顶层字段、`name` 不是 kebab-case、缺 `version` / `description` / `author`。CI 里加 `--strict` 把警告变成失败 |
| `Validation failed` | 类型不匹配、路径缺失或逃出插件根、严格对象里有未知键。Claude Code 加载插件时也会报同样的问题 |

v2.1.281+ 它还检查插件声明的每个 MCP server 条目（`.mcp.json`、`mcpServers` 指向的 `.json` 文件、`plugin.json` 里的内联配置）：错误包括加载时会被丢弃的条目、指向未声明选项的 `${user_config.KEY}`、不是合法绝对 URL 的远程 `url`；警告包括指向非回环主机的 `http://` 或 `ws://` URL、看着像明文凭证的 header 值。

**数据与运行时环境**（写有状态插件必读）：

| 变量 | 指向 | 生命周期 |
|---|---|---|
| `${CLAUDE_PLUGIN_ROOT}` | 当前安装版本的绝对路径 | **插件更新即变——只读资源用，别存状态** |
| `${CLAUDE_PLUGIN_DATA}` | `~/.claude/plugins/data/<id>/` | 首次引用自动创建；**跨插件更新保留**；卸载最后一处安装时默认删除（`--keep-data` 可保留）。缓存、数据库、用户产出一律放这 |

hook 进程里用 `CLAUDE_PLUGIN_OPTION_<KEY>` 读用户设置的值。

一句口诀：**代码资源读 ROOT，用户状态写 DATA**——分不清这条，插件一升级用户数据就丢。hook 命令和 MCP 配置里引用文件一律写 `${CLAUDE_PLUGIN_ROOT}/...`，清单里的组件路径要以 `./` 开头。

---

**⑦ 依赖解析**：插件依赖是「你的插件离不开的另一个插件」，比如你要调它的 MCP server 或 skill。

在 `dependencies` 数组里声明，每项可以是字符串或对象：

```json
{
  "name": "deploy-kit",
  "version": "3.1.0",
  "dependencies": [
    "audit-logger",
    { "name": "secrets-vault", "version": "~2.1.0" }
  ]
}
```

| 对象里的字段 | 说明 |
|---|---|
| `name` | 依赖的插件名，用它在自己市场条目里的写法。默认在声明它的插件的同一个市场里找，除非设了 `marketplace`。必填 |
| `version` | semver 范围，如 `~2.1.0`、`^2.0`、`>=1.4`、`=2.1.0`。依赖装在满足范围的最高 git tag 上，所以依赖的维护者必须给 release 打 tag |
| `marketplace` | 到另一个市场里找 `name`，受 allowlist 约束 |

字符串写法两种：裸名 `"audit-logger"`，或者 `"name@marketplace"` 指定到别的市场找。

解析规则：

| 情况 | 行为 |
|---|---|
| 不写 `version` | 跟着市场的最新版走，用户每次更新就跟着升。那次 release 改了你调用的 MCP 工具名，你的插件对所有更新的人一起断 |
| 写了范围，如 `~2.1.0`（git 托管的 source） | 用户持续拿 `2.1.x` 补丁，永不升到 `2.2`。想升级由你定节奏：测过新版，再发一个放宽范围的插件新版本 |
| 遇到预发布版 | 范围不匹配 `2.0.0-beta.1` 这类版本，除非用 `^2.0.0-0` 这种带预发布后缀的范围显式选入 |
| 跨市场依赖 | 默认**不装**，除非用户已经在同 scope 装了它并启用。这是防止一个市场悄悄从用户没审过的来源装东西 |
| 不在 allowlist，且依赖声明在**市场条目**里 | 安装被拒，报错以 `Dependency "audit-logger@your-shared-marketplace" (required by deploy-kit@your-marketplace) is in marketplace "your-shared-marketplace", which is not in the allowlist` 开头，并点名要设的字段 |
| 不在 allowlist，但依赖声明在 **`plugin.json`** 里 | 安装完成但缺依赖，你的插件随后加载失败 |
| tag 该打在哪 | source 是 `github`、`url`、`git-subdir`：插件自己的仓库，作者打 tag；source 是相对路径（如 `./plugins/secrets-vault`）：市场仓库，市场维护者打 tag |

放开跨市场依赖：在**根市场**（托管用户正在装的那个插件的市场）的 `marketplace.json` 里，把目标市场的名字加进 `allowCrossMarketplaceDependenciesOn`。只有根市场的 allowlist 生效。

```json
{
  "name": "your-marketplace",
  "owner": { "name": "Your Org" },
  "allowCrossMarketplaceDependenciesOn": ["your-shared-marketplace"],
  "plugins": [
    {
      "name": "deploy-kit",
      "source": "./deploy-kit",
      "dependencies": [
        { "name": "audit-logger", "marketplace": "your-shared-marketplace" }
      ]
    }
  ]
}
```

**插件和依赖一起开发**：不用从市场装依赖，两个都用 `--plugin-dir` 加载：

```bash
claude --plugin-dir ./my-dependency --plugin-dir ./my-plugin
```

本地副本就满足了依赖声明，本地 `plugin.json` 不需要 `version`（版本范围不对本地副本做检查）；带 `marketplace` 的条目也能匹配本地副本（v2.1.242+）。两个插件在同一个父目录下时，把父目录传一次 `--plugin-dir` 即可，它不是插件本身时会被当成「一个目录里的多个插件」加载（v2.1.265+）。

从市场装依赖之前，本地副本一旦被禁用或不在场，你的插件就停止加载：禁用时报错以 `is disabled — enable it or remove the dependency` 结尾，依赖名显示成 `<name>@inline`，指的就是 `--plugin-dir` 那份；没带它的 `--plugin-dir` 启动会话时报依赖未安装。

**打包成套给团队**：manifest 只需要 `name`，所以「一个名字 + 一个 `dependencies` 数组」本身就是一个合法插件。平台团队在内部市场发按角色打包的套件，用户一条 `claude plugin install` 代替逐个安装：

```json
{
  "name": "backend-standard",
  "version": "1.0.0",
  "description": "Standard plugin set for backend engineers",
  "dependencies": [
    "secrets-vault",
    "deploy-kit",
    { "name": "db-migrate", "version": "^3.0" },
    "oncall-runbook"
  ]
}
```

往套件里加插件就是发一个新版本。市场不默认自动更新时，用户要么给市场打开 auto-update（装新增的依赖需 v2.1.319+），要么手动 `claude plugin update backend-standard` 再 `/reload-plugins`。要推给全组织，管理员把它加进 managed settings 的 `enabledPlugins`。

---

**⑧ 用 evals 测插件**：`claude plugin eval` 拿一组测试案例跑你的插件并打分。每个案例是一个贴近真实的 prompt 加一个或多个 grader；grader 是对产出做的通过 / 不通过检查——对回复跑正则、看某个工具有没有被调用、或者让第二个模型按 rubric 评判。

用它做三件事：量插件把 Claude 引到正确结果的可靠度；改插件或出新模型时抓回归；看插件相对「没有插件」贡献了什么。它测的是**行为**；只查语法和 schema 错误用 `claude plugin validate`。在对话里迭代单个 skill 另有 skill-creator 插件的 `evals/evals.json`，两个工具互不读对方的案例文件。

**前提**：

| 项 | 要求 |
|---|---|
| Claude Code | v2.1.269+（`claude --version` 查，`claude update` 升） |
| Git | 装了的话要 2.31+，太旧会在跑任何案例之前停下；没装照常跑 |
| 被测对象 | 带 `plugin.json` 或 `.claude-plugin/plugin.json` 的插件目录，或 skills 目录插件 |
| 认证 | 和你平常会话一样的认证与模型提供方；走 Bedrock / Agent Platform / Foundry 的，从导出了同样提供方变量的 shell 里跑 |
| 钱 | 每次运行、每个评判 grader、连 `eval init` 都是真模型调用，计入套餐用量或 API 账单；报出的费用是按目录价的估算 |

**怎么跑、怎么算分**：测试集放在插件里的 `evals/` 目录，每个案例一个子目录。对案例的每次运行，Claude Code 起一个全新的、隔离的非交互会话，**只加载你的插件**，发 prompt，让 Claude 干到结束或撞上该案例的轮数 / 时间上限；然后每个 grader 检查最终回复、transcript 或 Claude 生成的文件。

| 概念 | 规则 |
|---|---|
| 运行次数 | agent 是不确定的，一次运行说明不了什么，每个案例默认跑 3 次 |
| 单次得分 | 通过的 grader 占比，设了权重就加权 |
| 案例得分 | 各次运行的均值；达到 `--threshold`（默认 `1.0`）算通过 |
| 基线 | 同一批案例在**不加载插件**的情况下再跑一遍，得到 `WITH` 和 `W/OUT` 两个分，差值 `Δ` 才是插件的贡献。两边都是 1.0 的案例，过不是因为你 |
| 调用量 | 约等于「案例数 × 运行次数」次带插件的 agent 运行，再加同量的基线运行，再加每个 `llm` / `baseline` grader 每次运行 3 次简短的评判调用 |

**第一个测试集**，在插件根目录（含 `plugin.json` 的那层）操作：

```bash
claude plugin eval init
```

目录没被信任过会先问 `Trust this plugin directory?`，答 `y`。然后开一个交互式会话：Claude 读你的插件，问你什么样算好结果，提出来该触发和不该触发插件的 prompt，给每个设计 grader，试跑一次确认它们行为正常，最后在 `evals/` 下给每个 prompt 写一个案例目录。它说好了，`/exit` 或 Ctrl+D 回到 shell。已经开着插件根目录的会话，也可以直接让 Claude 跑 `claude plugin eval init`。

```bash
claude plugin eval .
```

一个案例带插件跑 3 次、不带跑 3 次，共 6 次。结束后的汇总长这样：

```text
CASE        WITH  W/OUT Δ      RUNS COST    NOTES
first-case  1.00  0.33  +0.67  6    $0.41

1 case(s) · mean Δ +0.67 · 74s · $0.41
Report: /Users/you/my-plugin/evals/results/2026-09-10T17-02-11-482Z/report.html
Published: https://claude.ai/... · keep local next time with --no-publish
```

`NOTES` 是带插件那组里权重最高的失败 grader 的解释，或该次运行的错误。打开 `Published:` 的链接，没有这行就开 `Report:` 的本地文件，能看到每次运行里每个 grader 的判定与解释。不想发布报告加 `--no-publish`。

最常见的第一轮结果是：`Δ` 接近 0，`tool_used: Skill` 这个 grader 没过——意思是按自然说法 Claude 不选你的 skill。改 skill 的 `description`，再跑，对比。只迭代一个案例时跑单边一次，省调用：

```bash
claude plugin eval . --case <case-name> --runs 1 --ablation none
```

单边时表头是 `SCORE` 和 `PASS%`。单次运行噪声大，改动确认前回到默认的 3 次。

---

**⑨ 发布与分发**：按「谁能装」选路线。

| 路线 | 谁能装 | 你需要准备 | 用户自动拿到更新吗 |
|---|---|---|---|
| 不建市场 | 你把插件目录或 `.zip` 发给的人 | 插件目录 | 不会，他们加载你发的那份 |
| 自己的市场 | 能访问仓库的人（可以是团队内部私有仓库） | 一个带 `.claude-plugin/marketplace.json` 的 git 仓库 | 关（用户可按市场打开 auto-update） |
| Anthropic 的目录 | 在 claude.ai 或 Cowork 里添加的人；经账号同步也加载进他们的 Claude Code 会话 | 存放插件的 GitHub 仓库，和一个付费的 claude.ai 套餐来提交 | 会，你推的版本发布之后 |

**发布前检查清单**，首次和之后每次都过：

1. **定一个永久的名字**。用户按 `name@marketplace` 安装、启用、配置，改名对所有现有安装来说就是另一个插件。用 kebab-case，`claude plugin validate` 对其它形式报警告；给人看的标签用 `displayName`。
2. **定版本策略**：每次发布递增 `version`，或者在 git 托管的市场里不写它（见 ③.6）。
3. **校验**：`claude plugin validate --strict ./your-plugin`，干净通过打印 `✔ Validation passed`。CI 里保留 `--strict`（未知清单字段、缺 `version` 这类警告也会以 exit 1 让流水线失败）；选了不写 `version` 就去掉 `--strict`。
4. **从本地市场装一次**：`claude plugin marketplace add ./path-to-marketplace`，装上插件，起会话确认能加载。
5. **补齐用户看得见的元数据**：`description`、`author`、`homepage`、`repository`，插件根加 `README.md`。
6. **跑测试集**：有 evals 就跑 `claude plugin eval`。

**不建市场**：别人 clone 仓库后加载检出的目录，或者你把 `.zip` 附在 release 上用 `--plugin-url` 加载。

- 只管一个会话：`claude --plugin-dir ./deploy-helper`，路径可以是 clone、解压后的文件夹或 `.zip` 本身。
- 每个会话都加载：把带 `.claude-plugin/plugin.json` 的插件目录挪到 `~/.claude/skills/` 下，Claude Code 启动时加载，除非管理员挡了 skills 目录插件。

维护 CLI 或 SDK 的，把插件发到市场，让安装器或 post-install 提示打印两条命令：`claude plugin marketplace add <source>`，再 `claude plugin install <name>@<marketplace>`。

**自己的市场**：把 `marketplace.json` 放进 git 仓库就算发布，没有提交表单。可以放在插件自己的仓库里，和市场文件并排，条目 `source` 写 `"./"`（仓库根），条目的 `name` 和 `plugin.json` 的保持一致：

```json
{
  "name": "your-marketplace",
  "owner": { "name": "Your Name" },
  "plugins": [
    { "name": "deploy-helper", "source": "./" }
}
```

`your-marketplace` 取一个别的作者不太可能撞的名字——一个用户不能同时注册两个同名市场。推送前在仓库里跑 `claude plugin validate .`。能 clone 仓库的人就能装，所以私有仓库就是私有市场。

告诉用户两步：

```bash
claude plugin marketplace add your-org/your-marketplace
claude plugin install deploy-helper@your-marketplace
```

**提交到 Anthropic 的目录**：通过审核后，别人能在 claude.ai 和 Cowork 里添加，并经账号同步加载进 Claude Code。提交需要一个存放插件的 GitHub 仓库和一个付费的 claude.ai 套餐。

---

**⑩ marketplace.json 全字段**：市场文件定义一个插件市场——名字、owner、每个插件一个条目，条目的 plugin source 说明从哪取这个插件。默认存 `.claude-plugin/marketplace.json`；放在仓库别处的话，用户得在 `extraKnownMarketplaces` 里声明并给 source 设 `path`，因为 `claude plugin marketplace add` 没有这个选项。含 `.claude-plugin/` 的目录叫市场根，相对的 plugin source 都从它解析。

| 字段 | 类型 | 说明 |
|---|---|---|
| `name` | string | **必填**。字母、数字、`.`、`_`、`-`，以字母或数字开头，不含 `..`；用户装插件时写在 `@` 后面。见下方「保留名」 |
| `owner` | object | **必填**。`name` 必填，`email`、`url` 可选 |
| `plugins` | array | **必填**。插件条目数组；每个条目单独校验，一个坏条目不拖垮整个市场 |
| `$schema` | string | 编辑器自动补全用，加载时忽略 |
| `description` | string | 给用户看的市场描述，缺了 validate 报警告 |
| `version` | string | 市场清单的版本 |
| `metadata.description` / `metadata.version` | string | `description`、`version` 的另一个存放位置 |
| `metadata.pluginRoot` | string | 裸名 plugin source 的解析目录。需 v2.1.239+ |
| `forceRemoveDeletedPlugins` | boolean | `true` 时，你从 `plugins` 里删掉的插件会在用户机器上被卸载 |
| `allowCrossMarketplaceDependenciesOn` | string[] | 允许作为本市场插件依赖被安装的市场名；装插件时只看它自己市场的那份列表，管整条依赖链 |
| `renames` | object | 插件旧 `name` 到现名的映射；值为 `null` 表示该插件已移除 |

插件条目里本页用到的字段：`name`、`source`、`dependencies`。`strict` / `compatibility` 是**市场条目**的字段，不在 `plugin.json` 里——别写错地方。条目与 plugin source 的完整取值以官方 marketplace-reference 页为准。

Claude Code 对市场文件里未知的顶层键、条目键是**忽略**而不是拒绝，所以拼错的字段会静默加载；`claude plugin validate` 把每个未知键报成警告。

**保留名**，自己的市场不能叫：

| 类别 | 名字 |
|---|---|
| 官方市场名 | `claude-plugins-official`、`claude-code-marketplace`、`claude-code-plugins`、`anthropic-marketplace`、`anthropic-plugins`、`agent-skills`、`anthropic-agent-skills`、`life-sciences`、`knowledge-work-plugins`、`claude-for-legal`、`claude-for-financial-services`、`financial-services-plugins`、`first-party-plugins`、`claude-tag-plugins` |
| 社区市场名 | `claude-community`、`claude-plugins-community`、`healthcare` |
| 插件目录名 | `anthropic-plugin-directory`、`claude-plugin-directory` |
| 非市场来源的插件用的 | `inline`（`--plugin-dir` 加载）、`builtin`（内置插件）、`skills-dir`（从 `.claude/skills/` 自动加载）、`synced`（claude.ai 账号同步）；另有 `claude-plugin-test` |
| `claudeai-` 开头 | 留给 claude.ai 上托管的市场 |
| JavaScript 对象都有的成员名 | `constructor`、`hasOwnProperty` 等（v2.1.296+ 拒绝注册） |
| 已注册 GitHub 市场的下载目录名 `<owner>-<repo>` | 如 `acme/x-tools` 的下载目录 `acme-x-tools`（v2.1.290+） |
| 冒充官方的写法 | `official-claude-plugins`、`claude-plugins-v2`、含非 ASCII 字符的名字；只差一个尾点或把连字符换成别的符号的也算，如 `claude.code.plugins`（v2.1.280+） |

官方名和社区名只对来自 `github.com/anthropics/` 仓库的市场开放。已注册的市场名字冒充官方时，`claude plugin list` 和 `/plugin` 会报 `Claude Code refuses the marketplace name "<name>"`，连它的插件一起停止加载。

---

**⑪ 安全与信任：装之前看什么**

先记住这一句：**你装的插件能在你的机器上以你的用户权限执行任意代码。** 市场名字说明不了里面每个插件干什么，官方市场也好、社区市场也好、同事发的也好，装之前都审。

| 插件里什么会跑代码 | 怎么跑 |
|---|---|
| Hooks | 在 Claude Code 生命周期的节点上跑 shell 命令，比如工具调用前后 |
| Monitors | 后台 shell 命令，会话开始、reload 插件或某个具名 skill 首次运行时由 Claude Code 自己起 |
| Mods | 在 Claude Code 内部以你的权限跑 JavaScript |
| MCP 和 LSP 服务器 | stdio MCP server 是 Claude Code 在你机器上起的进程；它还起插件声明的语言服务器 |
| `bin/` 目录 | 每个启用的插件的 `bin/` 进 Bash 工具那个 shell 的 `PATH`，Claude 的命令能直接跑里面的可执行文件。PowerShell 工具在沙箱外运行时也拿到这些目录，在沙箱内没有 |
| Skills、commands、agents | 作为指令进入 Claude 的上下文，影响它怎么用已有的工具 |
| 更新 | 市场开了 auto-update，Claude Code 在后台换文件，**你审过的那份会在磁盘上变** |

权限边界在这条线上，最容易误解：

| 谁 | 受不受权限规则和沙箱管 |
|---|---|
| Claude 发出的工具调用（调插件的 MCP 工具、用 Bash 跑 `bin/` 里的可执行文件） | 受，你的 permission rules 生效 |
| 插件自己跑的代码：hooks、monitors、MCP / LSP 服务器进程、mod 起的进程 | **不受**。它们以你的完整用户权限运行，在沙箱之外 |

安装即启用，除非 manifest 或市场条目设了 `defaultEnabled: false` 且你没手动开过。

**市场分三层**，看名字：

| 层 | 哪些 |
|---|---|
| 官方 | 官方市场名，如 `claude-plugins-official` |
| 社区 | `claude-community`、`claude-plugins-community`、`healthcare` |
| 第三方 | 其它全部——同事发的、你组织发的都是 |

官方和社区这两个名字只接受来自 `github.com/anthropics/` 仓库的市场。社区目录把几乎每个插件钉在某个 commit SHA 上，换一个 commit 的版本 Claude Code 拒绝安装。

**审一个插件，四步**：

1. **看市场来源**：shell 里 `claude plugin marketplace list`，打印每个市场是从哪加的（GitHub 仓库、目录……）。
2. **读详情页**：会话里 `/plugin` 选中插件，**Will install** 列出它加的 commands、agents、skills、hooks、MCP 和 LSP 服务器。没有已发布组件数据的插件，这里显示市场条目声明的内容，或者一条备注——`Components will be discovered at installation`（插件存在市场内部）或 `Component summary not available for remote plugin`（从别处取的）。
3. **读源码**：详情页里选 **Open homepage** 或 **View on GitHub**，都没有就去第一步找到的市场仓库里找插件目录。**Will install** 只告诉你有 hook，不告诉你 hook 跑什么，所以这三个要自己读：`hooks/hooks.json`（每个 hook 跑的命令）、`.mcp.json`（每个 server 的命令或 URL）、`bin/`（里面每个文件）。
4. **列清单**：clone 存放插件的仓库，跑 `claude --plugin-dir <插件目录> plugin details <插件名>`。它只读文件、不起会话，打印一份 `Component inventory`，列出 skill 和 command、agent、每个 hook 及其事件、MCP 和 LSP 服务器。装了之后对应的是 `claude plugin details <插件名>`，查的是 `~/.claude/plugins/cache/<marketplace>/<plugin>/<version>/` 下已安装的那份。

不再信任了就移除：`claude plugin uninstall <plugin>`，带上你安装时的 `--scope`；留存与清理见 ③.7。不信任市场的 owner，把市场也移除。

---

**⑫ 加载来源与「更新了为什么不生效」**

settings 里 `enabledPlugins` 的一项要变成你能用的插件，得过三关。排查时先定位卡在哪一关：

| 关卡 | 在哪 | 记录什么 |
|---|---|---|
| 声明 | settings | `enabledPlugins` 说哪些插件该开，`extraKnownMarketplaces` 说哪些市场该存在（`claude plugin marketplace add` 会同时写这里和磁盘） |
| 取回 | `~/.claude/plugins/` | `known_marketplaces.json`：每个已取回市场的 `source`、`installLocation`、`lastUpdated`、`autoUpdate`，**每个用户一份**，一个项目里加的市场所有项目可用；`installed_plugins.json`：每次安装的 `scope`、`installPath`、`version`；`cache/`：插件文件 |
| 加载 | 运行中的会话 | 会话启动或上次 reload 时加载的那套插件 |

会话启动时插件从 `installed_plugins.json` 和缓存加载，**不走网络**。启动后 Claude Code 才在后台检查声明的市场：settings 声明了而 `known_marketplaces.json` 里没有的，克隆下来、reload 插件、下载还没缓存的已启用插件；声明的市场 source 在 settings 里变了，从新 source 重取。两条路都没取到、又没有可用缓存目录的已启用插件，在 `/plugin` 的 **Errors** 标签显示 `Plugin "<name>" not cached at <path>`。

**每个插件的 id 是 `<name>@<origin>`**，`@` 后面说明它从哪来：

| id 结尾 | 怎么来的 | 怎么开关 | 生效范围 |
|---|---|---|---|
| `@<marketplace>` | 从你加的市场装的 | settings 里 `enabledPlugins` 下写 `"<name>@<marketplace>": true` 或 `false` | 按_scope_ |
| `@inline` | `--plugin-dir`、`--plugin-url`、环境变量 `CLAUDE_CODE_PLUGIN_DIRS`，或 Agent SDK 应用传了 `plugins` 选项 | 默认开；manifest 设 `defaultEnabled: false` 或 settings 里写 `"<name>@inline": false` 才关 | 只在那一个会话 |
| `@skills-dir` | 把带 `.claude-plugin/plugin.json` 的插件目录放在 `~/.claude/skills/` 或项目的 `.claude/skills/` | 按 manifest 的 `defaultEnabled`，settings 里写 `"<name>@skills-dir"` 可覆盖 | — |
| `@synced` | 你或组织在 claude.ai 账号上打开，Claude Code 下载的 | 默认开；组织标记为必装的无条件加载 | — |

`inline`、`skills-dir`、`synced` 是保留字，市场不能叫这些。市场插件的 `<name>` 是 `marketplace.json` 里的条目名；`@inline` 和 `@skills-dir` 是 manifest 里的 `name`。

**条目名和 manifest 名是两个名字，可以不一样**：条目名是安装和启用的键，你写进 `enabledPlugins` 的、缓存目录以它命名的、`claude plugin list` 显示的都是它；manifest 的 `name` 是组件命名空间的前缀，同名冲突比较的也是它。

**通过仓库共享插件**：在 `.claude/settings.json` 的 `enabledPlugins` 里列出，或者放进 `.claude/skills/`。**Claude Code 不扫描项目的 `.claude/plugins/` 目录。**

仓库里的插件要过信任检查，因为它来自仓库而不是来自你——和 `.claude/settings.json` 里项目 allow 规则用的是同一个检查，信任父目录或用 `-p` 跑都不够。会跑代码的组件还额外受限：

| 组件 | 仓库插件的限制 |
|---|---|
| MCP server | 走和项目 `.mcp.json` 一样的逐 server 批准 |
| MCP bundle（`.mcpb` / `.dxt`）、或指向插件目录之外文件的 server | 直接跳过；要就内联声明或写进插件目录内的 `.mcp.json` |
| 后台 monitor | 不加载 |

你自己的 `~/.claude/skills/` 下的插件不受信任检查和这些限制。

**「更新了为什么不生效」排查表**：

| 症状 | 原因 | 解法 |
|---|---|---|
| 改了插件文件，会话里还是旧的 | 插件在会话启动或上次 reload 时加载 | `/reload-plugins` 或开新会话 |
| 装完提示 `Run /reload-plugins to apply.`，之后仍没生效 | reload 会让 prompt cache 失效，Claude Code 先警告并把插件搁置 | `/reload-plugins --force`，代价一次不走缓存的请求 |
| `claude plugin update` 说 `is already at the latest version` | `version` 写死了没递增 | 每次发布递增，或 git 托管市场里不写 `version` |
| 同事 clone 下来没有这个插件 | project scope 只提交了「启用」项，不下载 | 每人跑一次 `claude plugin install <name>@<marketplace> --scope project` |
| 你关了它，它还在加载 | 同一插件在多个 scope 都设了，另一个 scope 的设置在生效 | `claude plugin list --json` 看 id 和 scope，按 local > project > user 改 |
| 同名插件加载的不是你想要的那个 | 同名插件以不同方式加载（`@inline` / `@marketplace` / `@skills-dir` / `@synced`） | 用 `claude plugin list --json` 看来源后缀，去掉不要的那份；谁胜出以官方 loading 页 Name conflicts 一节为准 |
| 开了自动更新，审过的文件变了 | auto-update 是市场级的后台行为 | 给该市场关掉 auto-update |
| Errors 标签 `Plugin "<name>" not cached at <path>` | settings 声明了，磁盘上没有可用缓存 | 重跑一次 `claude plugin install <name>@<marketplace>`；仍不行按官方 troubleshooting 该条目处理 |
| `.claude/skills/` 里的插件没加载，也没有报错 | 见下表 | — |

`.claude/skills/` 里的插件不加载，按顺序查四个原因：

| 原因 | 解法 |
|---|---|
| 你在子目录里启动的 | 插件不从父目录往上搜，只读会话主工作目录的 `.claude/skills/`。从仓库根启动，或 v2.1.246+ 用 `/cd` 把会话挪过去 |
| 桌面 app 的 worktree 里 | 加载的是主检出的 `.claude/skills/`，不是 worktree 的 |
| 目录还没信任 | 接受 workspace trust 对话框之后才加载 |
| 组织用 managed settings 管着 | allowlist 里没有 `skills-dir`，或 blocklist 点了名——找管理员 |

---

**⑬ LSP 代码智能插件**：代码智能插件把编辑器里那套实时诊断和 go-to-definition 接给 Claude——它自己改出来的类型错误、缺失 import，不用跑编译器就能看到；找定义和引用按符号找，不靠文本搜索。每个插件通过 LSP 接一种语言的服务器。插件从官方市场装，语言服务器的二进制装在你机器上。只在终端会话里工作，云端会话不起插件的语言服务器。

装了 gopls-lsp 这类插件后，CC 能实时看到类型错误与诊断，等于给它配了「IDE 的眼睛」。

**安装三步**：

1. **装语言服务器二进制**。插件只告诉 Claude Code 用哪条命令起服务器、管哪些扩展名，**不附带服务器本身**。

| 语言 | 插件 | 二进制 |
|---|---|---|
| C/C++ | `clangd-lsp` | `clangd` |
| C# | `csharp-lsp` | `csharp-ls` |
| Go | `gopls-lsp` | `gopls` |
| Java | `jdtls-lsp` | `jdtls` |
| Kotlin | `kotlin-lsp` | `kotlin-lsp` |
| Liquid | `liquid-lsp` | `shopify`（来自 Shopify CLI） |
| Lua | `lua-lsp` | `lua-language-server` |
| PHP | `php-lsp` | `intelephense` |
| Python | `pyright-lsp` | `pyright-langserver` |
| Ruby | `ruby-lsp` | `ruby-lsp` |
| Rust | `rust-analyzer-lsp` | `rust-analyzer` |
| Swift | `swift-lsp` | `sourcekit-lsp` |
| TypeScript 和 JavaScript | `typescript-lsp` | `typescript-language-server` |

除 `liquid-lsp` 由其作者维护（官方市场收录）外，表里的插件都由 Anthropic 维护。安装命令看各插件的 README，TypeScript 的是 `npm install -g typescript-language-server typescript`。装完确认它在你启动 `claude` 的那个 shell 的 `PATH` 上：`which typescript-language-server`。

2. **装插件**（终端里起 `claude` 后输入）：

```text
/plugin install typescript-lsp@claude-plugins-official
```

3. **确认服务器起来了**：Claude 第一次编辑带该扩展名的文件时服务器才启动。让它故意引入一个类型错误再修掉，然后看对话里有没有诊断行：

| 现象 | 含义 |
|---|---|
| 编辑下面出现 `Found N new diagnostic issues in M files (ctrl+o to expand)` | 服务器起来了。按 **Ctrl+O** 展开看具体问题 |
| 没有诊断行 | 开 `/plugin` 的 **Errors** 标签；有一行 `Executable not found in $PATH: "<binary>"` 就是缺二进制 |

补装二进制后，下次 Claude 编辑匹配的文件时会重试。装在了 `PATH` 之外的目录，就从有它的 shell 里开新会话。

**Claude 得到两样东西**：每次编辑或写入服务器处理的文件后拿到它报的错误和警告；一个只读的 `LSP` 工具，通过服务器查符号。

**推荐对话框**：PATH 上已经有某个语言服务器、对应插件却没装时，Claude 编辑文件后会弹出 **LSP plugin recommendation**。出现的条件：你加过的市场或自动注册的官方市场里有管这个扩展名的代码智能插件，且它的二进制已装；多个市场都有时优先推官方的；每个会话最多一次；终端连着云端会话时不弹。

| 选项 | 结果 |
|---|---|
| **Yes, install** | 装到你的用户账户，打印 `<plugin> installed · restart to apply`，开新会话才加载服务器 |
| **Not now**（或 Esc） | 关掉，以后还会再提 |
| **Never for this plugin** | 这个插件不再提，别的照提 |
| **Disable all LSP recommendations** | 所有语言都不再提 |

不选的话 30 秒后自动关闭并算作忽略；累计忽略 5 次后不再推荐，等同于选了 Disable all。

想重新打开：从 `~/.claude.json` 里删掉 `lspRecommendationDisabled` 和 `lspRecommendationIgnoredCount` 两个键；只恢复某个插件，把它的 `name@marketplace` id 从同文件的 `lspRecommendationNeverPlugins` 列表里删掉。

三种常见症状：

| 症状 | 原因 | 解法 |
|---|---|---|
| 服务器不起：Errors 标签 `Executable not found in $PATH`，或从不报诊断 | 二进制没装或不在 PATH | 装二进制，从有它的 shell 开新会话 |
| 内存占用上涨 | 服务器在给项目建索引 | 建完会回落 |
| monorepo 里报 import 未解析，其实没问题 | 服务器配置和工作区布局对不上 | 属于已知症状，调服务器的初始化配置，细节以官方 troubleshooting 为准 |

自己写语言服务器插件，或接没有官方插件的语言服务器：在插件根写 `.lsp.json`（或清单的 `lspServers` 字段，接受 JSON 文件、内联 map 或数组）。核心字段：

| 字段 | 说明 |
|---|---|
| `command` | 必填，启动服务器的命令 |
| `extensionToLanguage` | 必填，`.go` → `go` 这样的扩展名到语言的映射 |
| `args` / `env` / `transport` | 启动参数、环境变量、传输方式（默认 stdio） |
| `initializationOptions` / `settings` | 初始化选项、服务器设置 |
| `startupTimeout` / `shutdownTimeout` / `requestTimeout` | 超时三件套，默认 60000ms，需 v2.1.288+ |
| `restartOnCrash` / `maxRestarts` | 崩溃重启，默认开；最大重启次数 |
| `diagnostics` | 默认 `true` |

---

**⑭ 组织管控**：管理员侧的开关，细节见 [25-企业部署与管控](./25-企业部署与管控.md)。和插件相关的入口：

| 要管什么 | 用什么 |
|---|---|
| 官方市场是否自动注册 | managed policy 可以挡掉首次启动时的自动添加；`CLAUDE_CODE_DISABLE_OFFICIAL_MARKETPLACE_AUTOINSTALL` 设了也会跳过 |
| 用户能加哪些市场 | `strictKnownMarketplaces`（allowlist）、`blockedMarketplaces`（blocklist）；`skills-dir` 可在策略列表里写成 `{"source": "skills-dir"}` 单独放行或拦掉 |
| 仓库声明市场 | `.claude/settings.json` 的 `extraKnownMarketplaces`。云端会话不添加仓库列在这里的市场，因为那需要 trust 对话框而它不显示 |
| 强制全员装某插件 / 套件 | 加进 managed settings 的 `enabledPlugins` |
| 仓库里哪些 MCP server 能跑 | 仓库插件声明的 MCP server 逐个批准；组织级限制用 Managed MCP 配置 |

`claude plugin` 这组 shell 命令**从不**替你注册官方市场——只用过 VS Code 扩展的机器上没跑过首次交互式终端会话，自然就没有它。

---

**⑮ 踩坑 / 注意**

| 症状 | 原因 | 解法 |
|---|---|---|
| `/plugin isn't available in this environment` | 在没有终端可画面板的会话里敲的：`claude -p`、Agent SDK、桌面 app 的 Code 标签、VS Code 扩展面板、浏览器里的 claude.ai/code | 去终端起 `claude` 再敲；或 shell 里直接 `claude plugin install <plugin>@<marketplace>`。VS Code 里只有带参数的 `/plugin` 行这样回，单独的 `/plugin`、`/plugins` 会开 Manage plugins |
| `zsh: no such file or directory: /plugin`（bash 是 `No such file or directory`，PowerShell 是 `is not recognized`） | 在 shell 提示符下敲的，`/plugin` 是会话内命令 | 先 `claude` 进会话再敲；或者 shell 里用 `claude plugin install` |
| `claude: command not found` | 不是插件命令的问题 | 先修 PATH |
| `error: unknown command 'add'` 等 | 命令拼写不存在，见下表 | — |
| `Marketplace "claude-plugins-official" not found` | 官方市场没注册：只用过 VS Code 扩展；被策略挡；设了 `CLAUDE_CODE_DISABLE_OFFICIAL_MARKETPLACE_AUTOINSTALL`；上次尝试失败在等重试 | `/plugin marketplace add anthropics/claude-plugins-official`，成功后 `/plugin marketplace list` 能看到 |
| `Marketplace "<name>" not found` | 安装行里的市场没加；或者你用的是 `/plugin install <source>` 带路径的写法（这种写法本来就只报错不装） | `claudeai-` 开头的用 `claude plugin marketplace add --claudeai <name>`；别的问发你命令的人要市场的 source（GitHub `owner/repo`、git URL 或路径），加完再跑安装行。拼写和 `/plugin marketplace list` 对一下 |
| 组件放进 `.claude-plugin/` 里了，不加载 | 这个子目录里只能有 `plugin.json` | `skills/`、`commands/`、`hooks/`、`.mcp.json` 全挪到插件根 |
| `.mcp.json` 放在 `~/.claude/.mcp.json`，不加载 | 插件根是插件自己的目录，不是 `~/.claude/` 本身 | 挪进插件目录 |
| 清单里 `name` 带空格、顶层有拼错的键 | validate 报警告，运行时被剥掉 | 改成 kebab-case；CI 加 `--strict` |
| 插件不加载，报某选项里有未知键 | `userConfig` 选项、`channels` 条目、`lspServers` 配置、`monitors` 条目是严格对象 | 删掉多余的键 |
| 旧版 Claude Code 报 `Unrecognized key`，清单被拒 | 写了 `engines`，v2.0.15–v2.1.75 不认 | 要兼容这个区间就别写 `engines` |
| 没 TTY 的脚本里装 command source 插件被拒，exit 1 | 既没给 `-y` 也没给 `--accept-command` | 加 `-y`；要先看清命令再用 `--json` 拿 `shownCommand` 配 `--accept-command` |
| 手动 `claude plugin update` 之后插件没变 | `version` 没递增，或没 `/reload-plugins` | 见 ③.6 |
| `cd .claude/plugins/<name>` 找不到插件文件 | Claude Code 不扫描项目的 `.claude/plugins/`；装好的插件在 `~/.claude/plugins/cache/<marketplace>/<plugin>/<version>/` | 更新用 `claude plugin update`，卸载用 `claude plugin uninstall`，别手工 `git pull` / `rm -rf` |
| 跨市场依赖装不上 | 不在根市场的 allowlist 里 | 加 `allowCrossMarketplaceDependenciesOn`，或先让用户从目标市场装好依赖 |
| 拼错的市场字段静默生效 | 未知键被忽略 | 发布前 `claude plugin validate`，看警告 |
| 插件里的 Hook 以完整用户权限跑了 | hooks、monitors、服务器进程在沙箱外，不受 permission rules 管 | 这是设计如此；装之前读 `hooks/hooks.json`、`.mcp.json`、`bin/` |

命令拼写对照：

| 你敲的 | Claude Code 的回应 | 应该用 |
|---|---|---|
| `claude plugin add <source>` | `error: unknown command 'add'` | `claude plugin marketplace add <source>` 加市场，或 `claude plugin install <plugin>@<marketplace>` 装插件 |
| `claude plugin install <plugin> --project` | `error: unknown option '--project'` | `claude plugin install <plugin>@<marketplace> --scope project` |
| `/install <plugin>` | `Unknown command: /install` | `/plugin install <plugin>@<marketplace>` |
| `/plugin add <source>` | 面板开在 **Discover** 标签 | `/plugin marketplace add <source>` |
| `marketplace.anthropic.com` 当 source | `Invalid marketplace source format` 或 `That isn't a marketplace source` | `anthropics/claude-plugins-official` |

看着像写错、其实能用：`claude plugins` 是 `claude plugin` 的别名；`claude plugin remove` 是 `uninstall` 的别名；会话里 `/plugins` 和 `/marketplace` 开的是和 `/plugin` 同一个面板。

另外三条原则：

- **`plugin.json` 只在 `.claude-plugin/` 子目录里**，不是插件根目录——放错位置它被当成普通 JSON。
- **Plugin 内 Skill 会加命名空间前缀** `/plugin-name:skill-name`，和你的本地 Skill 撞不了名。
- **Plugin 不绕过权限系统，但只对「Claude 发出的调用」成立**——skill 里让 Claude 跑的命令、agent 的工具调用仍受 `settings.json` 的 allow / deny 约束；插件自己跑的 hook、monitor、MCP 进程不受。

**操作速查**：

| 操作 | 命令 |
|---|---|
| 浏览市场 | `/plugin`（Discover 标签）或 [claude.com/marketplace/plugins](https://claude.com/marketplace/plugins) |
| 安装 | `/plugin install <name>@<marketplace>`；shell 里 `claude plugin install <name>@<marketplace>` |
| 加市场 | `claude plugin marketplace add <source>` |
| 临时加载（一个会话） | `claude --plugin-dir <path>`、`claude --plugin-url <url>` |
| 脚手架 | `claude plugin init <name> --with skills hooks` |
| 自检 | `claude plugin validate --strict ./my-plugin` |
| 调试 | `claude --plugin-dir <path> --debug` |
| 看装了什么、来源是哪 | `claude plugin list`（加 `--json` 给脚本） |
| 更新 / 启用 / 停用 / 卸载 | `claude plugin update` / `enable` / `disable` / `uninstall` |
| 看组件清单 | `claude plugin details <name>` |
| 测试 | `claude plugin eval init`、`claude plugin eval .` |
| 重新加载 | `/reload-plugins`（会让 prompt cache 失效时加 `--force`） |

> **最佳实践**：Plugin 是 Skills / Commands / Hooks / MCP / LSP / bin / settings 的**超集**（`Plugin = manifest + runtime resources + 文档`）。单一职责（每个 Plugin 专注一个领域）、清晰 README、版本用 SemVer、最小依赖、不硬编码密钥。
>
> 插件市场、社区市场、LSP 代码智能插件（pyright-lsp、gopls-lsp 等让 CC 实时看类型错误）见 [`12-命令速查表.md` 第 10 节](./12-命令速查表.md#10-plugins插件)。

> **参考来源**（核实 2026-11-24，均为官方文档）：
>
> - [Plugins overview](https://code.claude.com/docs/en/plugins/overview) · [Install and manage plugins](https://code.claude.com/docs/en/plugins/install) · [Create a Claude Code plugin](https://code.claude.com/docs/en/plugins/create) · [Add components to a plugin](https://code.claude.com/docs/en/plugins/components)
> - [Plugin manifest reference](https://code.claude.com/docs/en/plugins/manifest-reference) · [Plugin dependencies](https://code.claude.com/docs/en/plugins/dependencies) · [Test plugins with evals](https://code.claude.com/docs/en/plugin-evals) · [Publish and distribute a plugin](https://code.claude.com/docs/en/plugins/publish)
> - [Marketplace reference](https://code.claude.com/docs/en/plugins/marketplace-reference) · [Plugin security and trust](https://code.claude.com/docs/en/plugins/security) · [Plugin loading reference](https://code.claude.com/docs/en/plugins/loading)
> - [Troubleshoot plugins](https://code.claude.com/docs/en/plugins/troubleshooting) · [Plugin commands reference](https://code.claude.com/docs/en/plugins/cli-reference) · [Code intelligence plugins](https://code.claude.com/docs/en/plugins/code-intelligence) · [Manage plugins for your organization](https://code.claude.com/docs/en/plugins/org)

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
