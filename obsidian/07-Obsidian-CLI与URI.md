# 07 Obsidian CLI 与 URI：让 Agent 直接操作你的 vault

> 对照 Obsidian 官方帮助文档（[Obsidian CLI](https://help.obsidian.md/cli)、[Obsidian URI](https://help.obsidian.md/uri)、[Obsidian Headless](https://help.obsidian.md/headless)、[Headless Sync](https://obsidian.md/help/sync/headless)）核实，核实日期 **2026-11-24**；版本以官方为准。

Obsidian CLI 是一个命令行接口，让你在终端里控制 Obsidian，用来写脚本、做自动化、对接外部工具。官方的口号很直接：凡是能在 Obsidian 里做的事，都能从命令行做。它还带了开发者命令，可以打开开发者工具、检查元素、截图、重载插件。

Obsidian URI 是另一条路：一个 `obsidian://` 自定义协议，从别的应用和脚本里触发动作，比如打开一篇笔记、新建一篇笔记。它不依赖终端，但只负责「触发」，不负责「读取」。

两条路解决的是同一个问题：让程序和 Agent 不碰界面，也能用上你的知识库。Bases 与 Canvas 这两类文件的读写见 [Bases 与 Canvas](./09-Bases与Canvas.md)，MCP 与 RAG 的做法见 [MCP 与 RAG 知识库](./03-MCP与RAG知识库.md)。

## 一、CLI 是什么，怎么装

### 1.1 两个前提

- **安装器版本要够。** 使用 CLI 需要 Obsidian 1.12 安装器，官方要求升级到 1.12.7 及以上。注意这里说的是安装器版本，更新方式见官方的安装器更新指南。
- **Obsidian 必须在运行。** CLI 连接的是正在运行的 Obsidian 实例。如果没运行，你执行的第一条命令会把它启动起来。想不开桌面应用就同步 vault，走第六节的 Obsidian Headless。

### 1.2 开启

1. 打开 Settings → General。
2. 启用 Command line interface。
3. 按提示完成 CLI 的注册。

### 1.3 三个系统分别落在哪

| 系统 | 注册做了什么 | 要知道的背景 |
| --- | --- | --- |
| Windows | 把 Obsidian 加入当前用户的 PATH 变量 | Obsidian 是图形界面程序，与 Windows 的终端输出不兼容，所以安装 1.12.7 及以上时，会在 `Obsidian.exe` 所在的文件夹里放一个终端重定向器 `Obsidian.com`，负责把它正确接到标准输入输出上 |
| macOS | 在 `/usr/local/bin/obsidian` 创建一个符号链接，指向应用内置的 CLI 二进制 | 需要管理员权限，会弹出系统对话框 |
| Linux | 把 CLI 二进制复制到 `~/.local/bin/obsidian` | 有些安装方式运行在临时目录里，无法持久地建符号链接，所以改成复制 |

PATH 变更要重开终端才生效。这一步最常被漏掉：注册成功了，当前这个终端窗口却还是找不到命令。

手动检查与修复。macOS 先确认符号链接存在并指向正确的二进制，不存在就手动建：

```shell
ls -l /usr/local/bin/obsidian
sudo ln -sf /Applications/Obsidian.app/Contents/MacOS/obsidian-cli /usr/local/bin/obsidian
```

Linux 先确认 `~/.local/bin` 在 PATH 里，再确认二进制存在，缺了就从安装目录复制：

```shell
export PATH="$PATH:$HOME/.local/bin"
ls -l ~/.local/bin/obsidian
cp /path/to/Obsidian/obsidian-cli ~/.local/bin/obsidian
chmod 755 ~/.local/bin/obsidian
```

macOS 上还有一条：用旧版本注册过 CLI 的话，`~/.zprofile` 里可能留有一行 PATH 配置。新的注册流程会自动清掉；如果还在，可以放心删除以 `# Added by Obsidian` 开头的那几行。

### 1.4 排障表

| 症状 | 原因 | 解法 |
| --- | --- | --- |
| 提示找不到命令 | 安装器低于 1.12.7 | 升级到最新的安装器版本 |
| 刚从旧版本升级，CLI 就不能用了 | 旧注册残留 | 关掉 CLI 设置再打开，允许 Obsidian 自动完成 PATH 注册 |
| 注册成功，当前终端仍然找不到 | PATH 变更尚未生效 | 重启终端 |
| 命令连不上应用 | Obsidian 没有运行 | 把 Obsidian 跑起来；CLI 只连接运行中的实例 |

## 二、两种用法：单命令与 TUI

CLI 支持两种形态。**单命令**不打开交互界面，直接执行一条命令；**TUI** 是终端用户界面，带交互帮助和自动补全。

### 2.1 单命令

```shell
# 运行帮助命令
obsidian help
```

### 2.2 TUI

输入 `obsidian` 进入界面，之后的命令不必再带 `obsidian` 前缀：

```shell
# 打开 TUI，然后运行 help
obsidian
help
```

TUI 支持自动补全、命令历史和反向搜索。按 `Ctrl+R` 搜索历史命令。

| 类别 | 操作 | 快捷键 |
| --- | --- | --- |
| 移动光标 | 左移 | `←` 或 `Ctrl+B` |
| 移动光标 | 右移；在行尾表示接受建议 | `→` 或 `Ctrl+F` |
| 移动光标 | 跳到行首 | `Ctrl+A` |
| 移动光标 | 跳到行尾 | `Ctrl+E` |
| 移动光标 | 左移一个词 | `Alt+B` |
| 移动光标 | 右移一个词 | `Alt+F` |
| 编辑 | 删到行首 | `Ctrl+U` |
| 编辑 | 删到行尾 | `Ctrl+K` |
| 编辑 | 删除前一个词 | `Ctrl+W` 或 `Alt+Backspace` |
| 补全 | 进入建议模式；接受选中的建议 | `Tab` |
| 补全 | 退出建议模式 | `Shift+Tab` |
| 补全 | 从空输入进入建议模式 | `↓` |
| 补全 | 接受第一个或选中的建议，需在行尾 | `→` |
| 历史 | 上一条历史；在建议列表里上移 | `↑` 或 `Ctrl+P` |
| 历史 | 下一条历史；在建议列表里下移 | `↓` 或 `Ctrl+N` |
| 历史 | 反向搜索，输入即过滤，再按轮换结果 | `Ctrl+R` |
| 其他 | 执行命令，或接受建议 | `Enter` |
| 其他 | 撤销补全、退出建议模式、清空输入 | `Escape` |
| 其他 | 清屏 | `Ctrl+L` |
| 其他 | 退出 | `Ctrl+C` 或 `Ctrl+D` |

给 Agent 用，只走单命令。TUI 是给人的，脚本和 Agent 进不了交互界面，也不需要进。

### 2.3 官方给的两组例子

日常使用：

```shell
# 打开今天的日记
obsidian daily

# 往日记里加一条任务
obsidian daily:append content="- [ ] Buy groceries"

# 搜索 vault
obsidian search query="meeting notes"

# 读取当前文件
obsidian read

# 列出日记里的全部任务
obsidian tasks daily

# 用模板新建一篇笔记
obsidian create name="Trip to Paris" template=Travel

# 列出全库标签及数量
obsidian tags counts

# 比较一个文件的两个版本
obsidian diff file=README from=1 to=3
```

面向开发者。官方的说法是，这些命令让编码类工具可以自动测试和调试：

```shell
# 打开开发者工具
obsidian devtools

# 重载你正在开发的社区插件
obsidian plugin:reload id=my-plugin

# 给应用截一张图
obsidian dev:screenshot path=screenshot.png

# 在应用控制台里执行 JavaScript
obsidian eval code="app.vault.getFiles().length"
```

## 三、参数与 flag 的写法

大多数命令不需要任何参数或 flag；必填项在官方文档里标着 `required`。

| 概念 | 写法 | 说明 |
| --- | --- | --- |
| 参数 | `parameter=value` | 带值。值里有空格要用引号包住 |
| flag | 直接写名字，如 `open`、`overwrite` | 布尔开关，没有值，写上就是打开 |
| 换行与制表符 | `\n`、`\t` | 用在内容参数里 |
| 指定 vault | `vault=<name>` 或 `vault=<id>` | 必须放在命令之前，是第一个参数 |
| 指定文件 | `file=<name>` | 按内部链接的同一套规则解析，匹配文件名，不需要完整路径和扩展名 |
| 指定文件 | `path=<path>` | 需要从 vault 根目录出发的精确路径，如 `folder/note.md` |
| 复制输出 | `--copy` | 加在任何命令后面，把输出复制到剪贴板 |

三段官方示例，把三种情况都覆盖了：

```shell
# 用默认的 Untitled 名字新建一篇笔记
obsidian create

# 新建名为 Note 的笔记，内容为 Hello world
obsidian create name=Note content="Hello world"

# 新建笔记并打开它，已存在则覆盖
obsidian create name=Note content="Hello" open overwrite

# 多行内容
obsidian create name=Note content="# Title\n\nBody text"
```

### 3.1 目标 vault 怎么定

规则有两条，按顺序判断：

1. 终端的当前工作目录是一个 vault 文件夹，就用它。
2. 否则，用当前激活的那个 vault。

要指定别的 vault，把 `vault=` 放在最前面。在 TUI 里切换 vault 用 `vault:open`。

```shell
obsidian vault=Notes daily
obsidian vault="My Vault" search query="test"
```

对 Agent 来说，「当前激活的 vault」是个不确定因素。多 vault 的机器上，每条命令都显式带上 `vault=`。

### 3.2 目标文件怎么定

很多命令接受 `file` 和 `path`。两个都不给，命令就作用于激活的文件。只有一篇同名文件时，下面两条等价：

```shell
obsidian read file=Recipe
obsidian read path="Templates/Recipe.md"
```

`file=` 省事，但 vault 里有重名文件时就有歧义。Agent 写文件时一律用 `path=`，把歧义从源头上去掉。

## 四、子命令全表

下面按用途分十组。参数一栏里，标「必填」的是官方标记的必填项；其余参数都可省略。

### 4.1 元信息与 vault

| 命令 | 作用 | 参数与 flag |
| --- | --- | --- |
| `help` | 列出所有可用命令 | `<command>`：查看某条命令的帮助 |
| `version` | 显示 Obsidian 版本 | 无 |
| `vault` | 显示 vault 信息 | `info` 取 `name`、`path`、`files`、`folders`、`size`，只返回该项 |
| `vaults` | 列出已知的 vault | flag：`total` 返回数量；`verbose` 带上各 vault 的路径 |
| `vault:open` | 切换到另一个 vault，仅 TUI 可用 | `name` 必填 |

### 4.2 读取内容与结构

文件与文件夹：

| 命令 | 作用 | 参数与 flag |
| --- | --- | --- |
| `file` | 显示文件信息，默认激活文件 | `file`、`path` |
| `files` | 列出 vault 里的文件 | `folder` 按文件夹过滤；`ext` 按扩展名过滤；flag：`total` |
| `folder` | 显示文件夹信息 | `path` 必填；`info` 取 `files`、`folders`、`size`，只返回该项 |
| `folders` | 列出 vault 里的文件夹 | `folder` 按父文件夹过滤；flag：`total` |
| `read` | 读取文件内容，默认激活文件 | `file`、`path` |
| `outline` | 显示文件的标题 | `file`、`path`；`format` 取 `tree`、`md`、`json`，默认 `tree`；flag：`total` |
| `wordcount` | 统计词数与字符数，默认激活文件 | `file`、`path`；flag：`words` 只返回词数，`characters` 只返回字符数 |
| `daily:path` | 获取日记的路径；文件还没创建，也会返回预期的路径 | 无 |
| `daily:read` | 读取日记内容 | 无 |
| `random:read` | 随机读一篇笔记，输出里带路径 | `folder` 限定范围 |

标签、属性、别名：

| 命令 | 作用 | 参数与 flag |
| --- | --- | --- |
| `tags` | 列出 vault 里的标签；用 `active` 或 `file`、`path` 只看某个文件 | `file`、`path`；`sort=count` 按数量排序，默认按名称；flag：`total`、`counts`、`active`；`format` 取 `json`、`tsv`、`csv`，默认 `tsv` |
| `tag` | 查看某个标签的信息 | `name` 必填；flag：`total` 返回出现次数，`verbose` 带文件列表和数量 |
| `aliases` | 列出 vault 里的别名；用 `active` 或 `file`、`path` 只看某个文件 | `file`、`path`；flag：`total`、`verbose` 带文件路径、`active` |
| `properties` | 列出 vault 里的属性；用 `active` 或 `file`、`path` 只看某个文件 | `file`、`path`；`name` 取某个属性的数量；`sort=count` 按数量排序，默认按名称；`format` 取 `yaml`、`json`、`tsv`，默认 `yaml`；flag：`total`、`counts`、`active` |
| `property:read` | 读取某个属性的值，默认激活文件 | `name` 必填；`file`、`path` |

链接关系：

| 命令 | 作用 | 参数与 flag |
| --- | --- | --- |
| `backlinks` | 列出指向某个文件的反向链接，默认激活文件 | `file`、`path`；flag：`counts` 带链接数、`total` 返回数量；`format` 取 `json`、`tsv`、`csv`，默认 `tsv` |
| `links` | 列出某个文件的出链，默认激活文件 | `file`、`path`；flag：`total` |
| `unresolved` | 列出 vault 里没有对应文件的链接 | flag：`total`、`counts`、`verbose` 带来源文件；`format` 取 `json`、`tsv`、`csv`，默认 `tsv` |
| `orphans` | 列出没有任何入链的文件 | flag：`total` |
| `deadends` | 列出没有任何出链的文件 | flag：`total` |

任务与模板：

| 命令 | 作用 | 参数与 flag |
| --- | --- | --- |
| `tasks` | 列出任务；用 `active` 或 `file`、`path` 只看某个文件 | `file`、`path`；`status="<字符>"` 按状态字符过滤；flag：`total`、`done` 只看已完成、`todo` 只看未完成、`verbose` 按文件分组并带行号、`active`、`daily` 只看日记；`format` 取 `json`、`tsv`、`csv`，默认 `text` |
| `templates` | 列出模板 | flag：`total` |
| `template:read` | 读取模板内容 | `name` 必填；`title` 用于变量解析；flag：`resolve` 解析 `{{date}}`、`{{time}}`、`{{title}}` 变量 |

版本历史，只读部分：

| 命令 | 作用 | 参数与 flag |
| --- | --- | --- |
| `diff` | 列出或比较本地文件恢复与 Sync 里的版本；版本号从新到旧编号 | `file`、`path`；`from` 起始版本号；`to` 结束版本号；`filter` 取 `local` 或 `sync` |
| `history` | 只列出本地文件恢复的版本 | `file`、`path` |
| `history:list` | 列出所有带本地历史的文件 | 无 |
| `history:read` | 读取一个本地历史版本 | `file`、`path`；`version` 默认 `1` |
| `sync:history` | 列出某个文件的 Sync 版本历史，默认激活文件 | `file`、`path`；flag：`total` |
| `sync:read` | 读取一个 Sync 版本，默认激活文件 | `file`、`path`；`version` 必填 |
| `sync:deleted` | 列出 Sync 里已删除的文件 | flag：`total` |
| `sync:status` | 显示同步状态与用量 | 无 |

Bases：

| 命令 | 作用 | 参数与 flag |
| --- | --- | --- |
| `bases` | 列出 vault 里所有 `.base` 文件 | 无 |
| `base:views` | 列出当前 base 文件的视图 | 无 |

插件、主题、片段，只读部分：

| 命令 | 作用 | 参数与 flag |
| --- | --- | --- |
| `plugins` | 列出已安装的插件 | `filter` 取 `core` 或 `community`；flag：`versions` 带版本号；`format` 取 `json`、`tsv`、`csv`，默认 `tsv` |
| `plugins:enabled` | 列出已启用的插件 | 同 `plugins` |
| `plugin` | 查看插件信息 | `id` 必填 |
| `themes` | 列出已安装的主题 | flag：`versions` |
| `theme` | 显示当前主题，或查看某个主题的信息 | `name` |
| `snippets` | 列出已安装的 CSS snippets | 无 |
| `snippets:enabled` | 列出已启用的 CSS snippets | 无 |

界面状态：

| 命令 | 作用 | 参数与 flag |
| --- | --- | --- |
| `workspace` | 显示工作区树 | flag：`ids` 带工作区项的 ID |
| `workspaces` | 列出已保存的工作区 | flag：`total` |
| `tabs` | 列出打开的标签页 | flag：`ids` 带标签页 ID |
| `recents` | 列出最近打开的文件 | flag：`total` |
| `bookmarks` | 列出书签 | flag：`total`、`verbose` 带书签类型；`format` 取 `json`、`tsv`、`csv`，默认 `tsv` |
| `publish:site` | 显示发布站点信息，即 slug 与 URL | 无 |
| `publish:list` | 列出已发布的文件 | flag：`total` |
| `publish:status` | 列出待发布的改动 | flag：`total`；`new`、`changed`、`deleted` 各只看一类 |

### 4.3 检索

| 命令 | 作用 | 参数与 flag |
| --- | --- | --- |
| `search` | 在 vault 里搜索文本，返回匹配的文件路径 | `query` 必填；`path` 限定文件夹；`limit` 限制文件数；`format` 取 `text`、`json`，默认 `text`；flag：`total` 返回匹配数、`case` 区分大小写 |
| `search:context` | 搜索并返回命中行的上下文 | 参数与 flag 同 `search` |
| `base:query` | 查询 base 并返回结果 | `file`、`path`、`view`；`format` 取 `json`、`csv`、`tsv`、`md`、`paths`，默认 `json` |

`search:context` 的输出是 grep 风格的 `path:line: text`。这是全文检索里对 Agent 最友好的一种：行号和内容一次给全。

`base:query` 走的是 Bases，查的是属性而不是正文。条件复杂、或者要的是结构化结果时用它，详见 [Bases 与 Canvas](./09-Bases与Canvas.md)。

### 4.4 写入与修改

| 命令 | 作用 | 参数与 flag |
| --- | --- | --- |
| `create` | 创建或覆盖文件 | `name`、`path`、`content`、`template`；flag：`overwrite` 文件已存在时覆盖、`open` 创建后打开、`newtab` 在新标签页打开 |
| `append` | 在文件末尾追加内容，默认激活文件 | `content` 必填；`file`、`path`；`heading` 追加到该标题之下；flag：`inline` 不换行 |
| `prepend` | 在 frontmatter 之后插入内容，默认激活文件 | 同 `append` |
| `daily:append` | 在日记末尾追加内容 | `content` 必填；`heading`；`paneType` 取 `tab`、`split`、`window`；flag：`inline`、`open` |
| `daily:prepend` | 在日记里前插内容 | 同 `daily:append` |
| `move` | 移动或重命名文件，默认激活文件 | `file`、`path`；`to` 必填，目标文件夹或路径 |
| `rename` | 重命名文件，默认激活文件；新名字省略扩展名时自动保留原扩展名 | `file`、`path`；`name` 必填 |
| `delete` | 删除文件，默认激活文件；默认进回收站 | `file`、`path`；flag：`permanent` 跳过回收站，直接永久删除 |
| `property:set` | 设置属性，默认激活文件 | `name`、`value` 必填；`type` 取 `text`、`list`、`number`、`checkbox`、`date`、`datetime`；`file`、`path` |
| `property:remove` | 删除属性，默认激活文件 | `name` 必填；`file`、`path` |
| `task` | 查看或更新一条任务 | `ref` 形如 `path:line`；或 `file`、`path` 加 `line`；`status="<字符>"` 设置状态字符；flag：`toggle` 切换、`done` 标记完成、`todo` 标记未完成、`daily` 作用于日记 |
| `template:insert` | 把模板插入当前文件 | `name` 必填 |
| `unique` | 创建一篇唯一笔记 | `name`、`content`；`paneType` 取 `tab`、`split`、`window`；flag：`open` |
| `base:create` | 在 base 里新建条目；不指定文件时作用于当前激活的 base 视图 | `file`、`path`、`view`、`name`、`content`；flag：`open`、`newtab` |
| `bookmark` | 添加书签 | `file`；`subpath` 文件内的标题或块；`folder`；`search`；`url`；`title` |

四个要点：

- **`create` 的 `overwrite` 是 flag。** 不写它，命令不会去覆盖已存在的文件；写上才会。
- **`delete` 默认进回收站。** `permanent` 才是真的删。
- **`move` 与 `rename` 会改链接。** 如果 vault 设置里打开了自动更新内部链接，它们会一并把内部链接改掉。这依赖设置，不是命令本身的能力。
- **`prepend` 的位置是 frontmatter 之后。** 它不会把内容插到属性前面。

任务的写法，官方给了成套示例：

```shell
# 查看任务信息
task file=Recipe line=8
task ref="Recipe.md:8"

# 切换任务的完成状态
task ref="Recipe.md:8" toggle

# 切换日记里的一条任务
task daily line=3 toggle

# 设置任务状态
task file=Recipe line=8 done      # → [x]
task file=Recipe line=8 todo      # → [ ]
task file=Recipe line=8 status=-  # → [-]
task daily line=3 done            # 把日记里的任务标记为完成
```

任务的筛选：

```shell
# 列出全库任务
tasks

# 只看未完成
tasks todo

# 某个文件里已完成的任务
tasks file=Recipe done

# 今天日记里的任务，以及任务数
tasks daily
tasks daily total

# 带文件路径和行号
tasks verbose

# 按自定义状态字符过滤，特殊字符要加引号
tasks 'status=?'
```

注意 `tasks` 的定位靠行号。文件一改，行号就可能变。Agent 先用 `tasks verbose` 拿到当前的行号，紧接着更新，中间不要插入别的写操作。

### 4.5 恢复与回滚

| 命令 | 作用 | 参数与 flag |
| --- | --- | --- |
| `history:restore` | 恢复一个本地历史版本 | `file`、`path`；`version` 必填 |
| `sync:restore` | 恢复一个 Sync 版本，默认激活文件 | `file`、`path`；`version` 必填 |

`diff` 的用法：

```shell
# 列出激活文件的全部版本
diff

# 列出某个文件的全部版本
diff file=Recipe

# 把最新版本与当前文件比较
diff file=Recipe from=1

# 比较两个版本
diff file=Recipe from=2 to=1

# 只看 Sync 的版本
diff filter=sync
```

版本号从新到旧编号，`1` 是最新的历史版本。这是让 Agent 放手改东西的底气：改坏了有版本可看、可恢复。

### 4.6 打开与界面

| 命令 | 作用 | 参数与 flag |
| --- | --- | --- |
| `open` | 打开文件 | `file`、`path`；flag：`newtab` |
| `daily` | 打开日记 | `paneType` 取 `tab`、`split`、`window` |
| `random` | 打开一篇随机笔记 | `folder`；flag：`newtab` |
| `search:open` | 打开搜索界面 | `query` 作为初始搜索词 |
| `history:open` | 打开文件恢复界面 | `file`、`path` |
| `sync:open` | 打开 Sync 历史，默认激活文件 | `file`、`path` |
| `publish:open` | 在已发布的站点上打开文件，默认激活文件 | `file`、`path` |
| `tab:open` | 打开一个新标签页 | `group` 标签组 ID；`file`；`view` 视图类型 |
| `web` | 在 Web viewer 里打开 URL | `url` 必填；flag：`newtab` |
| `devtools` | 切换 Electron 开发者工具 | 无 |
| `command` | 执行一条 Obsidian 命令 | `id` 必填 |
| `reload` | 重载应用窗口 | 无 |
| `restart` | 重启应用 | 无 |

`command` 是万能钥匙：命令面板里能做的，它都能触发，包括插件注册的命令。先记两条配套命令：`commands` 列出命令 ID，`hotkeys` 列出快捷键。

这一组会改变你眼前的工作区。Agent 在后台跑这些命令，人的界面会跟着跳。能不碰界面就不碰。

### 4.7 配置与环境

| 命令 | 作用 | 参数与 flag |
| --- | --- | --- |
| `plugins:restrict` | 切换或检查受限模式 | `on` 启用；`off` 关闭 |
| `plugin:enable` | 启用插件 | `id` 必填；`filter` 取 `core` 或 `community` |
| `plugin:disable` | 停用插件 | 同 `plugin:enable` |
| `plugin:install` | 安装社区插件 | `id` 必填；flag：`enable` 装完即启用 |
| `plugin:uninstall` | 卸载社区插件 | `id` 必填 |
| `plugin:reload` | 重载插件，面向开发者 | `id` 必填 |
| `theme:set` | 设置当前主题 | `name` 必填，留空表示默认主题 |
| `theme:install` | 安装社区主题 | `name` 必填；flag：`enable` 装完即启用 |
| `theme:uninstall` | 卸载主题 | `name` 必填 |
| `snippet:enable` | 启用 CSS snippet | `name` 必填 |
| `snippet:disable` | 停用 CSS snippet | `name` 必填 |
| `workspace:save` | 把当前布局存为工作区 | `name` |
| `workspace:load` | 载入已保存的工作区 | `name` 必填 |
| `workspace:delete` | 删除已保存的工作区 | `name` 必填 |
| `sync` | 暂停或恢复同步 | `on` 恢复；`off` 暂停 |
| `publish:add` | 发布文件，默认激活文件 | `file`、`path`；flag：`changed` 发布所有有改动的文件 |
| `publish:remove` | 取消发布，默认激活文件 | `file`、`path` |

`sync` 这一组控制的是运行中的桌面应用里的同步。不开桌面应用也要同步，用 Headless Sync，见第六节。

### 4.8 命令与快捷键

| 命令 | 作用 | 参数与 flag |
| --- | --- | --- |
| `commands` | 列出可用的命令 ID，包括插件注册的命令 | `filter` 按 ID 前缀过滤 |
| `hotkeys` | 列出所有命令的快捷键 | flag：`total`、`verbose` 显示是否为自定义；`format` 取 `json`、`tsv`、`csv`，默认 `tsv` |
| `hotkey` | 查看某条命令的快捷键 | `id` 必填；flag：`verbose` 显示是自定义还是默认 |

### 4.9 开发者命令

这些命令服务于插件和主题的开发。官方的原话是，它们让编码类工具能够自动测试和调试。

| 命令 | 作用 | 参数与 flag |
| --- | --- | --- |
| `devtools` | 切换 Electron 开发者工具 | 无 |
| `dev:debug` | 附加或分离 Chrome DevTools Protocol 调试器 | `on` 附加；`off` 分离 |
| `dev:cdp` | 执行一条 CDP 命令 | `method` 必填；`params` 为 JSON 格式的方法参数 |
| `dev:errors` | 显示捕获到的 JavaScript 错误 | flag：`clear` 清空错误缓冲区 |
| `dev:screenshot` | 截图，返回 base64 编码的 PNG | `path` 输出文件的路径 |
| `dev:console` | 显示捕获到的控制台消息 | `limit` 最多显示的条数，默认 `50`；`level` 取 `log`、`warn`、`error`、`info`、`debug`；flag：`clear` |
| `dev:css` | 检查 CSS，带来源位置 | `selector` 必填；`prop` 按属性名过滤 |
| `dev:dom` | 查询 DOM 元素 | `selector` 必填；`attr` 取属性值；`css` 取 CSS 属性值；flag：`total` 返回元素数量、`text` 返回文本内容、`inner` 返回 innerHTML 而非 outerHTML、`all` 返回全部匹配而非第一个 |
| `dev:mobile` | 切换移动端模拟 | `on` 启用；`off` 关闭 |
| `eval` | 执行 JavaScript 并返回结果 | `code` 必填 |

插件开发的完整流程见 [插件开发入门](./08-插件开发入门.md)。这一组里，`eval` 和 `dev:cdp` 的权限最大，第十节会专门说。

## 五、输出格式与 `format=json`

### 5.1 哪些命令支持哪些格式

| 命令 | 可选格式 | 默认值 |
| --- | --- | --- |
| `base:query` | `json`、`csv`、`tsv`、`md`、`paths` | `json` |
| `search`、`search:context` | `text`、`json` | `text` |
| `tasks` | `json`、`tsv`、`csv` | `text` |
| `outline` | `tree`、`md`、`json` | `tree` |
| `properties` | `yaml`、`json`、`tsv` | `yaml` |
| `tags` | `json`、`tsv`、`csv` | `tsv` |
| `bookmarks` | `json`、`tsv`、`csv` | `tsv` |
| `hotkeys` | `json`、`tsv`、`csv` | `tsv` |
| `backlinks` | `json`、`tsv`、`csv` | `tsv` |
| `unresolved` | `json`、`tsv`、`csv` | `tsv` |
| `plugins`、`plugins:enabled` | `json`、`tsv`、`csv` | `tsv` |

注意默认值不统一。`base:query` 默认就是 `json`，其余带 `json` 选项的命令默认都是文本类格式。Agent 要结构化输出，就得每条命令显式写 `format=json`。

### 5.2 官方给出形状的只有文本输出

官方文档没有定义 `format=json` 返回的字段结构，那部分以官方为准。写解析代码之前，先在小 vault 上跑一条看实际输出，不要凭猜测取字段。

文档里明确写了形状的是这两处。`file` 命令的输出：

```text
path       Notes/Recipe.md
name       Recipe
extension  md
size       1024
created    1700000000000
modified   1700001000000
```

每行是一个键值对。示例里 `created` 与 `modified` 是 13 位整数，形如毫秒级时间戳，解析时不要当成秒。

`search:context` 的输出是 `path:line: text`，每一行是一条命中。

### 5.3 配合输出的 flag

| flag | 作用 | 支持的命令 |
| --- | --- | --- |
| `total` | 不列明细，只返回数量 | `search`、`tasks`、`tags`、`tag`、`files`、`folders`、`backlinks`、`links`、`unresolved`、`orphans`、`deadends`、`outline`、`bookmarks`、`properties`、`aliases`、`templates`、`vaults`、`workspaces`、`recents`、`publish:list`、`publish:status`、`sync:history`、`sync:deleted` |
| `counts` | 带上出现次数 | `tags`、`properties`、`backlinks`、`unresolved` |
| `verbose` | 带上更多信息，各命令不同 | `tasks` 带文件路径和行号；`unresolved` 带来源文件；`tag` 带文件列表；`vaults` 带 vault 路径；`bookmarks` 带类型；`hotkeys`、`hotkey` 显示是否自定义 |
| `sort=count` | 按数量排序 | `tags`、`properties` |
| `limit` | 限制结果数量 | `search`、`search:context` 限制文件数；`dev:console` 限制消息条数 |
| `--copy` | 把输出复制到剪贴板 | 任何命令 |

要数量就用 `total`，不要让 Agent 自己数行。数行既费 token，又容易数错。

### 5.4 给编码 Agent 的九条注意事项

1. **只用单命令模式。** 一条 `obsidian <命令>` 对应一次调用，输出走标准输出。
2. **每条命令显式指定 vault 和文件。** 默认值是「当前激活的」，而激活状态对 Agent 来说不可控。
3. **`vault=` 必须是第一个参数。** 放到命令后面不会被当成 vault 参数。
4. **带空格的值加引号。** 特殊字符也要引，官方的例子是 `tasks 'status=?'`。
5. **多行内容用 `\n`。** 制表符用 `\t`。
6. **要结构化就显式写 `format`。** 默认值不统一。
7. **文件用 `path=`。** `file=` 按文件名解析，重名时有歧义。
8. **先探路再动手。** `version` 确认连得上，`vaults verbose` 确认 vault 叫什么，`files` 或 `base:query format=paths` 确认目标在不在。
9. **写操作走可恢复的路径。** 不加 `permanent`，不加 `overwrite`，改之前用 `diff` 看一眼有没有历史版本。

## 六、无头模式：Obsidian Headless

### 6.1 它和 CLI 不是一回事

Obsidian Headless 目前是公开测试版，是 Obsidian 各项服务的无头客户端。官方的区分很清楚：

> Obsidian CLI 用终端控制 Obsidian 桌面应用。Obsidian Headless 是一个独立客户端，自己运行，不需要桌面应用。

官方列出的使用理由有五条，其中一条直接点到了 Agent：

- 自动做远程备份。
- 自动发布网站。
- 让 Agent 类工具访问一个 vault，而不必访问你的整台电脑。
- 把一个团队共享的 vault 同步到服务器，再喂给其他工具。
- 跑定时自动化，比如把日记汇总成周报、自动打标签。

目前它提供两项服务：Headless Sync 与 Headless Publish。本节只讲官方页面里有详细命令的 Headless Sync。

### 6.2 安装与登录

要求 Node.js 22 或更高版本：

```shell
npm install -g obsidian-headless
```

```shell
# 登录
ob login

# 登出并清除已存的凭据
ob logout
```

`ob login` 的完整形式：

```shell
ob login [--email <email>] [--password <password>] [--mfa <code>]
```

已登录时再执行 `ob login` 会显示账号信息。要换账号，带上 `--email` 或 `--password` 重新登录。所有选项省略时都是交互式的：邮箱和密码会提示输入，账号开了两步验证则自动要求验证码。

### 6.3 Headless Sync 快速开始

```shell
# 登录
ob login

# 列出远端 vault
ob sync-list-remote

# 把一个本地 vault 接到同步
cd ~/vaults/my-vault
ob sync-setup --vault "My Vault"

# 跑一次同步
ob sync

# 持续同步，监听变化
ob sync --continuous
```

开始之前有三件事必须知道：

- **先备份。** 官方的原话是，开始前一定要备份数据，以防意外。
- **一台设备只用一种同步方式。** 不要在同一台设备上同时用桌面应用的 Sync 和 Headless Sync，官方说这会导致数据冲突。
- **需要有效的 Obsidian Sync 订阅。** Headless Sync 与桌面应用用同一套加密和隐私保护，包括端到端加密。

### 6.4 命令全表

| 命令 | 作用 |
| --- | --- |
| `ob sync-list-remote` | 列出账号下所有可用的远端 vault，包括共享的 |
| `ob sync-list-local` | 列出本地已配置的 vault 及其路径 |
| `ob sync-create-remote` | 新建一个远端 vault |
| `ob sync-setup` | 把一个本地 vault 接到一个远端 vault |
| `ob sync` | 对已配置的 vault 执行同步 |
| `ob sync-config` | 查看或修改某个 vault 的同步设置；不带选项时显示当前配置 |
| `ob sync-status` | 显示某个 vault 的同步状态与配置 |
| `ob sync-unlink` | 断开某个 vault 的同步，并清除已存的凭据 |

各命令的选项：

| 命令 | 选项 |
| --- | --- |
| `ob sync-create-remote` | `--name` vault 名称，必填；`--encryption` 取 `standard` 托管加密或 `e2ee` 端到端加密；`--password` 端到端加密密码，省略则提示输入；`--region` 服务器区域，省略则自动 |
| `ob sync-setup` | `--vault` 远端 vault 的 ID 或名称，必填；`--path` 本地目录，默认当前目录；`--password` 端到端加密密码，省略则提示输入；`--device-name` 在同步版本历史里显示的设备名；`--config-dir` 配置目录名，默认 `.obsidian` |
| `ob sync` | `--path` 本地 vault 路径，默认当前目录；`--continuous` 持续运行，监听变化 |
| `ob sync-config` | `--path` 同上；`--mode` 同步模式，默认 `bidirectional`，另有 `pull-only` 只下载、忽略本地改动，`mirror-remote` 只下载、回退本地改动；`--conflict-strategy` 取 `merge` 或 `conflict`；`--file-types` 要同步的附件类型，可选 `image`、`audio`、`video`、`pdf`、`unsupported`，逗号分隔，留空则清空；`--configs` 要同步的配置类别，可选 `app`、`appearance`、`appearance-data`、`hotkey`、`core-plugin`、`core-plugin-data`、`community-plugin`、`community-plugin-data`，逗号分隔，留空则关闭配置同步；`--excluded-folders` 排除的文件夹，逗号分隔，留空则清空；`--device-name` 在同步版本历史里标识本客户端的设备名；`--config-dir` 配置目录名，默认 `.obsidian` |
| `ob sync-status` | `--path` 本地 vault 路径 |
| `ob sync-unlink` | `--path` 本地 vault 路径 |

给 Agent 用的时候留意两个模式。`pull-only` 只下载并忽略本地改动，适合「只让 Agent 读」的场景；`mirror-remote` 会把本地改动回退掉，Agent 在这个 vault 里写的东西保不住。

### 6.5 原生模块

Obsidian Headless 内置一个预编译的原生扩展，用来在 Windows 和 macOS 上设置文件的创建时间。这样从服务器下载文件时，原始的创建时间得以保留。

| 事项 | 说明 |
| --- | --- |
| 接口版本 | N-API 第 3 版，编译产物在不同 Node.js 版本间二进制稳定，无需重新编译 |
| Linux | 不支持创建时间，不含这个扩展，同步照常进行 |
| 预编译平台 | `win32-x64`、`win32-arm64`、`win32-ia32`、`darwin-x64`、`darwin-arm64` |

## 七、实战：让编码 Agent 直接用 CLI

### 7.1 原理只有一句

CLI 就是一个 shell 命令。凡是能执行 shell 命令的编码 Agent 都能调用它，差别只在于规则写在哪里。Claude Code、OpenCode、Codex 各自的说明文件写法见对应章节：[Claude Code 的项目说明](../claude-code/03-CLAUDE.md)、[OpenCode 的 AGENTS.md](../opencode/03-AGENTS.md)、[Codex 的 AGENTS 与记忆](../codex/04-AGENTS与记忆.md)。

把下面这段规则放进你在用的工具里，按需删改：

```text
操作 Obsidian vault 一律用 Obsidian CLI，单命令模式，每条命令形如：
  obsidian vault=<vault名> <命令> ...

规则：
1. 每条命令都带 vault=，并且放在最前面。
2. 每条命令都显式指定目标文件，优先 path=<vault根起的路径>；不要依赖「当前激活的文件」。
3. 读内容用 read；先看结构用 outline format=md。
4. 找文件按用途选：全文检索用 search:context；按属性筛选用 base:query format=paths；要数量用 total。
5. 写入只用 append、prepend、property:set、create（不带 overwrite）。
6. 不用 delete、eval、dev:*、command；确有需要，先停下来问我。
7. 改动已有文件之前，先跑 diff 看有没有可恢复的版本。
8. 值里有空格或特殊字符，用引号包住；多行内容用 \n。
```

### 7.2 先确认连得上

```shell
obsidian version
obsidian vaults verbose
```

Agent 的 shell 环境里的 PATH 未必和你终端里的一样。这两条跑通了，后面才有可能。

### 7.3 读笔记

```shell
obsidian vault=Notes read path="Projects/计划.md"
obsidian vault=Notes outline path="Projects/计划.md" format=md
```

长笔记先看大纲，再决定读哪一段，比整篇读省得多。

### 7.4 检索

```shell
# 要命中行的上下文
obsidian vault=Notes search:context query="meeting notes" path="Projects"

# 只要知道有多少处命中
obsidian vault=Notes search query="meeting notes" total

# 未完成的任务，带文件和行号
obsidian vault=Notes tasks todo verbose

# 按属性查，只要路径
obsidian vault=Notes base:query file=Projects view=进行中 format=paths
```

### 7.5 建笔记

```shell
# 带属性的新笔记
obsidian vault=Notes create path="Inbox/想法.md" content="---\ntags:\n  - inbox\n---\n\n# 想法\n"

# 用模板建
obsidian vault=Notes create name="Trip to Paris" template=Travel
```

属性写在文件开头，用两行 `---` 包住。

### 7.6 追加内容

```shell
# 追加到文件末尾
obsidian vault=Notes append path="Inbox/日志.md" content="- 新的一条"

# 追加到某个标题之下
obsidian vault=Notes append path="Inbox/日志.md" heading="下一步" content="- [ ] 回访"

# 追加到今天的日记
obsidian vault=Notes daily:append content="- [ ] Buy groceries"
```

### 7.7 改属性与收任务

```shell
# 回写状态
obsidian vault=Notes property:set path="Projects/计划.md" name=status value=doing type=text

# 看当前行号，再标记完成
obsidian vault=Notes tasks file=Plan verbose
obsidian vault=Notes task ref="Plan.md:8" done
```

### 7.8 插件开发的自测回路

```shell
# 改完代码重载插件
obsidian plugin:reload id=my-plugin

# 看有没有报错
obsidian dev:errors
obsidian dev:console level=error

# 截图留证
obsidian dev:screenshot path=screenshot.png
```

「重载、看错误、截图」三步是一个闭环。Agent 改完插件代码，不用人去点界面，就能知道这次改动有没有把应用弄坏。

## 八、Obsidian URI

### 8.1 格式与编码

```text
obsidian://action?param1=value&param2=value
```

所有值都要正确做 URI 编码。斜杠编码成 `%2F`，空格编码成 `%20`。这一步不能省：保留字符没编码，整条 URI 的解析都可能被破坏。

打开笔记里的某个标题或某个块也靠编码：`Note%23Heading` 跳到名为 Heading 的标题，`Note%23%5EBlock` 跳到名为 Block 的块。其中 `%23` 是 `#`，`%5E` 是 `^`。

### 8.2 动作全表

| 动作 | 作用 | 前提 |
| --- | --- | --- |
| `open` | 打开一个 vault，或打开 vault 里的文件 | 无 |
| `new` | 新建笔记，或往已有笔记里追加内容 | 无 |
| `daily` | 新建或打开今天的日记 | 启用 Daily notes 插件 |
| `unique` | 新建一篇唯一笔记 | 启用 Unique note creator 插件 |
| `search` | 打开搜索，可以顺带执行一次搜索 | 无 |
| `choose-vault` | 打开 vault 管理器 | 无 |

官方文档里还有一个为第三方应用集成保留的回调动作 `hook-get-address`，参数见 8.6。

### 8.3 `open`：打开

| 参数 | 含义 |
| --- | --- |
| `vault` | vault 名称，或 vault ID |
| `file` | 文件名，或从 vault 根目录出发的路径。扩展名是 `md` 时可以省略 |
| `path` | 文件的绝对路径。会覆盖 `vault` 和 `file`：应用去找包含这个路径的最具体的 vault，路径的剩余部分顶替 `file` 参数 |
| `paneType` | 可选，决定在哪里打开。不写则替换最后激活的标签页；`tab` 新标签页；`split` 新标签组；`window` 独立窗口，仅桌面端 |

```text
# 打开名为 my vault 的 vault；已打开则聚焦到它的窗口
obsidian://open?vault=my%20vault

# 按 vault ID 打开
obsidian://open?vault=ef6ca3e3b524d22f

# 打开 my note.md
obsidian://open?vault=my%20vault&file=my%20note

# 按绝对路径定位 vault 和文件
obsidian://open?path=%2Fhome%2Fuser%2Fmy%20vault%2Fpath%2Fto%2Fmy%20note
```

vault ID 是分配给 vault 的 16 位随机码，同一台电脑上每个文件夹一个。获取方法：打开 vault 切换器，在目标 vault 的右键菜单里选 Copy vault ID。

### 8.4 `new`：新建与追加

| 参数 | 含义 |
| --- | --- |
| `vault` | 同 `open` |
| `name` | 要创建的文件名。指定后，文件位置按「新笔记的默认位置」偏好决定 |
| `file` | vault 内的路径，含文件名。指定后覆盖 `name` |
| `path` | 全局绝对路径。行为同 `open` 的 `path`，覆盖 `vault` 和 `file` |
| `paneType` | 同 `open` |
| `content` | 笔记内容 |
| `clipboard` | 用剪贴板的内容代替 `content` |
| `silent` | 带上它，就不打开新建的笔记 |
| `append` | 文件已存在时追加，并合并属性 |
| `prepend` | 文件已存在时前插，并合并属性 |
| `heading` | 把内容加到该标题之下，而不是整个文件。需要 `append` 或 `prepend` |
| `spacing` | 新内容与已有内容如何分隔。需要 `append` 或 `prepend`：`auto` 是默认值，中间留一个空行；`newline` 另起一行；`inline` 不换行 |
| `overwrite` | 文件已存在时覆盖。仅当既没设 `append` 也没设 `prepend` 时生效 |
| `x-success` | 回调地址，见 8.7 |

```text
# 在 my vault 里新建 my note
obsidian://new?vault=my%20vault&name=my%20note

# 在指定路径新建
obsidian://new?vault=my%20vault&file=path%2Fto%2Fmy%20note

# 往 my note 的 Tasks 小节末尾加一句 Buy milk
obsidian://new?vault=my%20vault&file=my%20note&append=true&heading=Tasks&content=Buy%20milk
```

`daily` 动作接受与 `new` 相同的参数：

```text
obsidian://daily?vault=my%20vault
obsidian://daily?vault=my%20vault&append=true&heading=Log&content=Called%20Sam
```

### 8.5 `unique`、`search` 与 `choose-vault`

| 动作 | 参数 | 示例 |
| --- | --- | --- |
| `unique` | `vault`；`paneType`；`content`；`clipboard`；`x-success` | `obsidian://unique?vault=my%20vault` |
| `unique` | 同上 | `obsidian://unique?vault=my%20vault&content=Hello%20World` |
| `search` | `vault`；`query` 可选，要执行的搜索词 | `obsidian://search?vault=my%20vault` |
| `search` | 同上 | `obsidian://search?vault=my%20vault&query=Obsidian` |
| `choose-vault` | 无 | `obsidian://choose-vault` |

### 8.6 `hook-get-address`

| 参数 | 含义 |
| --- | --- |
| `vault` | 可选，vault 名称或 ID。不提供则用当前或最后聚焦的 vault |
| `x-success` | 回调地址，见 8.7 |
| `x-error` | 出错时的回调地址 |

定义了 `x-success`，Obsidian 就把它当作回调地址使用。没定义的话，Obsidian 会把当前聚焦笔记的 Markdown 链接复制到剪贴板，链接是一个 `obsidian://open` 地址。

### 8.7 x-callback-url

部分动作接受 `x-success` 和 `x-error`。提供了 `x-success` 时，Obsidian 会回传三项：

| 回传参数 | 含义 |
| --- | --- |
| `name` | 文件名，不含扩展名 |
| `url` | 该文件的 `obsidian://` 地址 |
| `file` | 该文件的 `file://` 地址，仅桌面端 |

Obsidian 收到带 `x-success=myapp://x-callback-url` 的请求后，回调形如 `myapp://x-callback-url?name=...&url=obsidian%3A%2F%2Fopen...&file=file%3A%2F%2F...`。

这是 URI 唯一的「返回值」。它告诉你刚才操作的是哪个文件，仅此而已，不返回笔记内容。

### 8.8 两种简写

| 简写 | 等价于 |
| --- | --- |
| `obsidian://vault/my vault/my note` | `obsidian://open?vault=my%20vault&file=my%20note` |
| `obsidian:///absolute/path/to/my note` | `obsidian://open?path=%2Fabsolute%2Fpath%2Fto%2Fmy%20note` |

注意第二种是三个斜杠。

### 8.9 复制现成的 Obsidian URL

Obsidian 能为当前笔记生成 `open` 动作的地址，官方称之为 Obsidian URL，里面包含 vault 名称和笔记路径。三种取法：

- 命令面板里选 Copy Obsidian URL for current file。
- 在笔记里选 More options，再选 Copy path → as Obsidian URL。
- 桌面端在文件管理器里右键文件，选 Copy path → as Obsidian URL。

### 8.10 从浏览器唤起

URI 是一个链接，网页里的 `<a>` 就能触发：

```html
<a href="obsidian://new?vault=Notes&file=Inbox%2FIdeas&append=true&content=Hello%20World">往 Ideas 追加一句</a>
```

点一下，Obsidian 往 `Inbox/Ideas` 的末尾追加 Hello World。从终端唤起同理：任何能把一个 URL 交给操作系统的程序都行，由系统按协议注册把请求转给 Obsidian，具体命令用你所装系统的默认打开方式。

### 8.11 协议没注册上怎么办

Windows 和 macOS 上，把应用运行一次，通常就足以注册 `obsidian://` 协议。Linux 上要麻烦一些：

- 确保创建了 `obsidian.desktop` 文件。
- 确保这个桌面文件里的 `Exec` 字段写成 `Exec=executable %u`。`%u` 用来把 `obsidian://` 地址传给应用。
- 如果用的是 AppImage 安装包，可能需要先用 `Obsidian-x.y.z.AppImage --appimage-extract` 解包，并让 `Exec` 指向解包后的可执行文件。

## 九、几条通道的对照与选型

把 vault 交给程序和 Agent，除了 CLI 与 URI，还有 Headless，以及本书前面讲过的 MCP 与 Local REST API。下表只比较官方文档能支撑的维度；MCP 与 Local REST API 的具体接口见各自章节。

| 维度 | CLI | URI | Headless | MCP | Local REST API |
| --- | --- | --- | --- | --- | --- |
| 需要桌面应用运行 | 需要；没运行时第一条命令会启动它 | 需要应用处理这个协议 | 不需要 | 以接入的服务为准 | 以对应插件的文档为准 |
| 能否读取内容 | 能，读文件、搜索、查属性 | 不能，官方动作里没有读取和查询 | 当前公开的服务是 Sync 与 Publish | 取决于服务端提供了哪些工具 | 取决于插件提供的接口 |
| 有无返回值 | 有，输出到标准输出，多种格式 | 只有回调里的文件名与地址 | 命令行输出 | 有 | 有 |
| 覆盖面 | 最广：文件、搜索、属性、任务、插件、主题、工作区、开发者工具 | 最窄：打开、新建、日记、唯一笔记、搜索、切换 vault | 目前是同步与发布 | 以服务为准 | 以插件为准 |
| 门槛 | 1.12.7 及以上的安装器，并在设置里启用 | 系统注册了协议即可 | Node.js 22 及以上；Sync 需要订阅 | 见对应章节 | 见对应章节 |
| 典型使用者 | 终端、脚本、编码 Agent | 浏览器、自动化工具、其他应用 | CI 流水线、Agent、定时自动化 | 支持 MCP 的 Agent 客户端 | 自己写的程序 |
| 细节与踩坑 | 本文 | 本文 | 本文 | [MCP 与 RAG 知识库](./03-MCP与RAG知识库.md) | [Local REST API 实战与 Agent-Client](./06-Local-REST-API实战与Agent-Client.md) |

怎么选，按顺序问三个问题。

1. **要不要返回数据？** 要，URI 直接出局。它是单向触发。
2. **这台机器能不能开桌面应用？** 能，用 CLI；不能，或者不想给 Agent 整台电脑的访问权，看 Headless。
3. **Agent 客户端支持什么？** 已经接了 MCP，就复用现成的工具；自己在写程序，再评估 Local REST API。

三条经验：

- **CLI 能做的，不要绕 URI。** URI 能做的 CLI 基本都能做，反过来不成立。
- **URI 的真正舞台在应用之外。** 网页里的一个链接、系统级的自动化，这些场景给不了你终端，只给得了你一个 URL。
- **Headless 解决的是「有没有桌面应用」，不是「命令多不多」。** 它目前的服务面很窄，别拿它当 CLI 的替代品。

## 十、安全：CLI 能改整个 vault，怎么限权

先把事实摆清楚。官方页面的口号是「凡是能在 Obsidian 里做的，都能从命令行做」，没有给出按命令、按目录或按文件划分的权限模型。也就是说，一旦启用 CLI，拿到它的进程就能触达这个 vault 的一切，包括其他已知 vault。权限模型如果将来有变化，以官方为准。

几条命令要单独点名：

| 命令 | 风险 |
| --- | --- |
| `delete` 加 `permanent` | 跳过回收站，直接永久删除 |
| `eval` | 在应用里执行任意 JavaScript |
| `dev:cdp` | 执行任意 Chrome DevTools Protocol 命令 |
| `command` | 执行任意命令 ID，包括插件注册的命令 |
| `create` 加 `overwrite` | 覆盖已有文件 |
| `move`、`rename` | 批量改动链接关系 |
| `plugin:install`、`theme:install` | 安装并可以顺带启用社区代码 |

在这个前提下，能做的是把风险面收小。下面都是由此推导的做法，不是官方规定的功能。

| 手段 | 做法 | 性质 |
| --- | --- | --- |
| 不用就关 | CLI 是设置里的一个开关。不需要时关掉 Command line interface | 硬边界：通道不存在 |
| 单独的 vault | 把给 Agent 用的内容放进一个专门的 vault，规则里强制 `vault=` 指向它 | 约定，不是硬边界：CLI 能列出所有已知 vault |
| 默认进回收站 | 规则里禁用 `permanent`，让每一次删除都可撤销 | 把不可逆变成可逆 |
| 先留后路 | 改动前用 `diff` 查看版本，出问题用 `history:restore` 或 `sync:restore` 恢复 | 可恢复 |
| 禁掉高危命令 | 在给 Agent 的规则里明确列出 `eval`、`dev:*`、`command`、`plugin:install` 不可用 | 约定，靠 Agent 遵守 |
| 物理隔离 | 在一台没有敏感 vault 的机器或系统用户上跑 Agent | 硬边界 |
| 换用 Headless | 官方把它列为使用理由之一：让 Agent 类工具访问一个 vault，而不必访问整台电脑 | 隔离，但服务面有限 |

最后强调一点。规则文本里写「不许用 `eval`」，靠的是 Agent 自觉；真正的硬边界只有三个：关闭 CLI、物理隔离、操作系统层面的权限。高价值数据，至少要占住其中一个。

## 十一、踩坑

**1. 提示找不到 `obsidian` 命令。** 原因有三：安装器低于 1.12.7；注册后没重开终端；符号链接或二进制缺失。解法：先升级安装器，再重开终端；macOS 用 `ls -l /usr/local/bin/obsidian` 查符号链接，Linux 用 `ls -l ~/.local/bin/obsidian` 查二进制，缺了按 1.3 节手动补。

**2. 升级 Obsidian 之后 CLI 突然失效。** 原因：旧版本的注册残留。解法：把 CLI 设置关掉再打开，让 Obsidian 重新完成 PATH 注册，然后重开终端。

**3. 命令作用的不是你想要的那篇笔记。** 原因：大多数文件类命令在不指定目标时，默认作用于「当前激活的文件」。人在界面上点来点去，激活文件一直在变。解法：每条命令显式写 `file=` 或 `path=`。

**4. `file=` 找到的文件不对。** 原因：`file=` 按内部链接的规则解析，按文件名匹配，不需要路径和扩展名；vault 里有重名文件时就有歧义。解法：改用 `path=`，给出从 vault 根目录出发的完整路径。

**5. `vault=` 写了却不生效。** 原因：它必须是命令之前的第一个参数。解法：写成 `obsidian vault=Notes daily`，把 `vault=` 放在最前面。

**6. 带空格的值被截断。** 原因：值的解析以空格为界。解法：用引号包住整个值；`?` 这类特殊字符同样要引，如 `tasks 'status=?'`。

**7. 文件被删掉了，回收站里也找不到。** 原因：命令带了 `permanent`。解法：日常不要用它；已经发生的话，用 `history:list` 找有本地历史的文件，再用 `history:restore` 恢复，Sync 用户还可以看 `sync:deleted`。

**8. 移动或重命名之后，链接断了。** 原因：`move` 和 `rename` 是否自动更新内部链接，取决于 vault 设置里有没有打开对应选项。解法：先确认设置；没打开就先别批量移动。

**9. Agent 在自己的环境里找不到 `obsidian`。** 原因：Agent 执行命令的 shell，其 PATH 未必与你的终端一致。解法：让 Agent 先跑 `obsidian version` 探路，并把 CLI 所在目录加进它的 PATH。

**10. 任务状态改错了行。** 原因：`task` 靠行号定位，文件一改行号就变。解法：用 `tasks verbose` 取到行号后立刻更新，中间不要夹杂其他写操作；更稳妥的是用 `ref` 加完整路径。

**11. 解析 `format=json` 的输出时报错。** 原因：官方没有公布字段结构，凭猜测取字段必然出问题。解法：先在小 vault 上跑一条，按实际输出写解析；结构以官方为准。

**12. 把 `history` 当成了 Sync 的历史。** 原因：`history` 只列本地文件恢复的版本。解法：要看两边，用 `diff` 配合 `filter=local` 或 `filter=sync`；Sync 的版本用 `sync:history`。

**13. Headless Sync 与桌面端的 Sync 同时跑，出现冲突。** 原因：官方明确说同一台设备只能用一种同步方式。解法：每台设备只保留一种；开始接 Headless Sync 之前先备份。

**14. `ob` 命令装不上，或登录后同步不可用。** 原因：Headless 要求 Node.js 22 或更高版本，Headless Sync 还要求有效的 Obsidian Sync 订阅。解法：先核对这两项。

**15. URI 里的空格和斜杠没有编码。** 症状：链接打不开，或者打开了错误的位置。原因：未编码的保留字符会破坏 URI 的解析。解法：空格写 `%20`，斜杠写 `%2F`；跳转标题和块时，`#` 写 `%23`，`^` 写 `%5E`。

**16. `daily` 或 `unique` 动作没有反应。** 原因：它们各自依赖对应的插件，Daily notes 与 Unique note creator。解法：先启用插件。

**17. Linux 上点击 `obsidian://` 链接没有反应。** 原因：协议没有注册。解法：确认有 `obsidian.desktop` 文件，且 `Exec` 字段是 `Exec=executable %u`；用 AppImage 的话先解包，让 `Exec` 指向解包后的可执行文件。

**18. Agent 一跑 CLI，界面就乱跳。** 原因：`open`、`daily`、`search:open`、`tab:open` 这类命令会改变当前工作区。解法：给 Agent 的规则里只保留读写类命令，打开类命令留给人。

## 参考来源

- [Obsidian CLI](https://help.obsidian.md/cli)，Obsidian 官方帮助，核实于 2026-11-24
- [Obsidian URI](https://help.obsidian.md/uri)，Obsidian 官方帮助，核实于 2026-11-24
- [Obsidian Headless](https://help.obsidian.md/headless)，Obsidian 官方帮助，公开测试版，核实于 2026-11-24
- [Headless Sync](https://obsidian.md/help/sync/headless)，Obsidian 官方帮助，核实于 2026-11-24

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
