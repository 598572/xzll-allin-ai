# 快捷键与 TUI 操作（Keybinds）

> OpenCode TUI 的 **Leader key 机制 + 完整快捷键表 + `cli.json` 自定义**。键位配在全局 `cli.json`（只管终端客户端，不在 `opencode.json`，见 [13-配置详解](./13-配置详解.md)）。
>
> 对照 [opencode.ai/docs/zh-cn/keybinds](https://opencode.ai/docs/zh-cn/keybinds) 核实，核实日期 2026-08-27。
>
> 2026-11-24 复核：按 OpenCode **V2** 官方文档逐条重核（文档抓取 2026-11-23）——[Keybinds](https://opencode.ai/docs/cli/keybinds)、[TUI](https://opencode.ai/docs/cli/tui)、[Settings](https://opencode.ai/docs/cli/config)、[Migrate from V1](https://opencode.ai/docs/migrate-v1)。主要更正：配置文件由分层的 `tui.json(c)` 变为一个全局 `cli.json`；命令 ID 从下划线式（`new_session`）改为点号式（`session.new`）；`<leader>t` 现在是终端面板开关，主题列表默认没有键位；agent 循环是 `shift+tab`。

## 一、键位配在哪：`cli.json`

CLI 设置只管终端客户端（TUI 和 `opencode mini`），和 `opencode.json(c)` 里的服务器 / 项目设置是两套。V2 只有一个全局文件：

```text
~/.config/opencode/cli.json
# 设了 $XDG_CONFIG_HOME 时：
$XDG_CONFIG_HOME/opencode/cli.json
```

没有项目级的 CLI 设置文件——键位是「这台机器、这个人」的事，不跟着仓库走。加上 schema 让编辑器替你报错：

```json
{
  "$schema": "https://opencode.ai/v2/cli.json"
}
```

- 合法的改动在 TUI 运行中就会热加载；不认识的设置项被忽略，所以留着 `$schema`，让编辑器标出写错的值。
- 不想动文件，用环境变量临时覆盖：`OPENCODE_CLI_CONFIG_CONTENT='{"tabs":{"mode":"off"}}' opencode`。内联设置叠在全局 `cli.json` 之上——嵌套对象合并，数组和标量直接替换；变量还在，内联值就一直说了算。
- TUI 里按 `ctrl+p` 选 **Open settings** 能改常用项。

V1 的分层 `tui.json(c)` 在 V2 里被自动迁移到这个文件。本文上一版的 `tui.json` 写法和 `"$schema": "https://opencode.ai/tui.json"` 都不要再用。

## 二、Leader key 机制

终端能区分的组合键有限，`ctrl` 加字母早就被 shell 和编辑器的惯例占满了。OpenCode 的解法是 **Leader key**：先按一个前导键、松开，再按下一个键——两段式组合，等于凭空多出一整个键位命名空间，还避开了和终端自身的冲突。

- 默认 leader 是 `ctrl+x`，配在 `cli.json` 的 `keybinds.leader`。
- 其它绑定里写 `<leader>` 就引用这个键：`"session.new": "<leader>n"` 表示「`ctrl+x`，再按 `n`」。
- `leader.timeout`：按完 leader 之后等多久，单位毫秒，正整数，默认 `2000`。超过这个时长还没按下一个键，leader 状态就过期。

> 下文 `<leader>` 代表 `ctrl+x`。

换 leader 的写法：

```json
{
  "keybinds": {
    "leader": "ctrl+space",
    "model.list": "<leader>m"
  },
  "leader": {
    "timeout": 2000
  }
}
```

默认绑定里凡是写成 `<leader>x` 的，都跟着 `keybinds.leader` 走，换 leader 不用逐条改。反过来，你自己写死的 `"ctrl+x"` 不会跟随——自定义绑定里一律用 `<leader>` 占位。

`<leader>1` 到 `<leader>0` 默认已经有主：`session.quick_switch.N` 和 `session.tab.select.N` 都登记在这十个键上，另作他用前先把它们关掉或改键。另外，官方默认表里 `<leader>q` 同时出现在 `app.exit` 和 `session.queued_prompts` 两行，实际触发哪个以你安装的版本为准。

## 三、先记这 6 个就够用

`<leader>n` 新建会话、`<leader>a` 切 agent、`<leader>m` 切模型、`shift+tab` 在 agent 之间循环（Build、Plan 等）、`<leader>u` 撤销消息、`ctrl+p` 命令面板。其他的记不住没关系——按 `ctrl+alt+k` 开 which-key，它会按一个键弹一个快捷键小抄。

## 四、TUI 页面上的交互功能

### 启动与第一句话

```bash
cd ~/code/my-project
opencode
```

输入请求，按 **Enter** 发送。换行用 **Shift+Enter**、**Ctrl+Enter**、**Alt+Enter** 或 **Ctrl+J**。OpenCode 正在干活时，**Enter** 的含义变成「引导当前会话」（steer）；想让它稍后再处理，按 **Ctrl+X** 再按 **Enter**，把这条 prompt 排队。

### `@`：把文件带进上下文

输入 `@` 搜索文件，选中即附到 prompt；继续敲字可以缩小结果。路径后面还能带行号或范围：

```text
Review @src/auth.ts for error handling problems
Explain @src/auth.ts#20-45
```

### `!`：shell 模式

空 prompt 开头输入 `!` 进入 shell 模式，敲命令按 **Enter** 执行；按 **Esc** 不执行直接退出。

```text
!git status
```

命令在会话的工作目录里跑，输出留在会话里。

### `/`：斜杠命令与命令面板

输入 `/` 列出斜杠命令，继续输入过滤，按 **Enter** 执行选中的命令。常用的有 `/new`、`/sessions`、`/models`、`/agents`、`/undo`、`/redo`、`/editor`。**Ctrl+P** 打开命令面板，当前视图里能做的操作都在里面。

更新之后，OpenCode 会在主屏把新版本的亮点弹一次；`/highlights` 可以再看，或在 `cli.json` 里设 `"highlights": false` 关掉自动弹出。

### `/btw`：旁路提问

```text
/btw why did the test in step 2 fail?
```

对到目前为止的对话问一个快问题。回答用的是会话上下文和当前模型，但**不进对话**，不影响后面的 prompt。运行时 prompt 脚注有 `/btw` 标记，回答开在对话框里，按 **C** 复制。

### 切模型、切 agent

| 操作 | 键位 | 等价命令 |
|---|---|---|
| 选模型 | `ctrl+x` 再 `m` | `/models` |
| 循环最近用过的模型 | `f2` | |
| 选 agent | `ctrl+x` 再 `a` | `/agents` |
| 循环 agent | `shift+tab` | |

### 会话与标签页

| 操作 | 键位 | 等价命令 |
|---|---|---|
| 新建会话 | `ctrl+x` 再 `n` | `/new` |
| 回到已有会话 | `ctrl+x` 再 `l` | `/sessions` |
| 打开最近的会话和项目 | `ctrl+o` | |
| 下一个 / 上一个标签页 | `ctrl+tab` / `ctrl+shift+tab` | |
| 关闭当前标签页 | `ctrl+x` 再 `w` | |
| 重新打开最近关闭的标签页 | `ctrl+shift+t` | |

标签页默认开启。

### 历史与外部编辑器

- **撤销**：`ctrl+x` 再 `u`，或 `/undo`——回退最近一条用户消息和它之后的工作；被回退的 prompt 回到输入框，可以改了再发。
- **重做**：`ctrl+x` 再 `r`，或 `/redo`——恢复被回退的工作。改成发一条新 prompt，就等于接受这次回退、从这个点继续。
- **外部编辑器**：设好 `VISUAL` 或 `EDITOR`，按 `ctrl+x` 再 `e`，或 `/editor`，在编辑器里改当前 prompt；保存退出后文本回到输入框，按 **Enter** 发送。

```bash
export EDITOR="nvim"
opencode
```

### diff 视图（`/diff`）

| 操作 | 键位 |
|---|---|
| 选审查范围 / 比较分支 | `d`（**All**、**Committed**、**Uncommitted**、**Last turn**，或选 **Base** 改比较分支） |
| 上一个 / 下一个文件 | `p` 或 `alt+up` / `n` 或 `alt+down` |
| 上一个 / 下一个 diff 块 | `[` / `]` |
| 标记已审阅（折叠补丁体）/ 取消标记 | `m` |
| 开关文件树、单补丁视图、分栏 / 合并、全屏 | `b` / `s` / `v` / `f` |
| 更多快捷键 | `?` |
| 关闭 | `escape` 或 `q` |

- 视图里选的范围只记到 TUI 退出，不改 `cli.json`；初始范围用 `diffs.source` 设。
- 滚动、翻页、首尾快捷键永远作用于 diff，**没有「键盘焦点切换」这回事**。文件用鼠标点开，文件夹点击展开 / 折叠，文件树用滚轮滚动。
- diff 视图里的 Alt 快捷键是「切文件」，不是「切会话标签页」。
- 单文件视图里标记已审阅会自动跳到下一个文件，到最后一个为止、不回头；取消标记从不跳转。右键侧边栏里的文件或它的 diff 标题选 **Mark complete** / **Mark incomplete**，改的是同一份审阅状态，但不会切走你正在读的文件。

### shell 输出查看器

在 **Shell** 标签页选中一条运行中的命令按 **Enter**（或直接点它），查看捕获的 stdout 和 stderr。**↑/↓**、**Page Up/Down**、**Home** 滚动，**End** 跟随新输出，**Esc** 返回而不中止命令。查看器只显示最近的输出，命令退出后仍保持打开；重定向到文件的输出不在里面。

## 五、默认键位全表

下表是 V2 的全部默认绑定，`none` 表示默认没有键位。同一格里的逗号表示多个备选键。

### 应用

| ID | 默认 | 说明 |
|---|---|---|
| `leader` | `ctrl+x` | Leader 键，供其它绑定以 `<leader>` 引用 |
| `app.exit` | `ctrl+c,ctrl+d,<leader>q` | 退出应用 |
| `app.debug` | `none` | 切换调试面板 |
| `app.console` | `none` | 切换控制台 |
| `app.scrap` | `none` | 打开 scrap 屏幕 |
| `app.toggle.animations` | `none` | 切换动画 |
| `app.toggle.file_context` | `none` | 切换文件上下文 |
| `app.toggle.diffwrap` | `none` | 切换 diff 换行 |
| `app.toggle.paste_summary` | `none` | 切换粘贴摘要 |
| `command.palette.show` | `ctrl+p` | 列出可用命令 |
| `help.show` | `none` | 打开帮助对话框 |
| `docs.open` | `none` | 打开文档 |
| `opencode.settings` | `none` | 打开设置 |
| `server.pair` | `none` | 配对设备 |
| `service.restart` | `none` | 重启后台服务 |
| `location.reload` | `none` | 重新加载配置 |

### Mini

| ID | 默认 | 说明 |
|---|---|---|
| `app.clear` | `ctrl+l` | 清屏并重画 prompt，终端的回滚缓冲保留；只在 `opencode mini` 里生效 |

### diff 视图

| ID | 默认 | 说明 |
|---|---|---|
| `diff.open` | `none` | 打开 diff 视图 |
| `diff.close` | `escape,q` | 关闭 diff 视图 |
| `diff.down` | `j,down` | 向下移动 |
| `diff.up` | `k,up` | 向上移动 |
| `diff.page.down` | `pagedown,ctrl+f` | 向下翻页 |
| `diff.page.up` | `pageup,ctrl+b` | 向上翻页 |
| `diff.half_page.down` | `ctrl+d` | 向下滚半页 |
| `diff.half_page.up` | `ctrl+u` | 向上滚半页 |
| `diff.first` | `gg,home` | 跳到开头 |
| `diff.last` | `shift+g,end` | 跳到结尾 |
| `diff.next_hunk` | `]` | 下一个 diff 块 |
| `diff.previous_hunk` | `[` | 上一个 diff 块 |
| `diff.next_file` | `n,alt+down` | 下一个文件 |
| `diff.previous_file` | `p,alt+up` | 上一个文件 |
| `diff.toggle_file_tree` | `b` | 开关文件树 |
| `diff.single_patch` | `s` | 切换单补丁视图 |
| `diff.switch_source` | `d` | 选择审查范围 |
| `diff.toggle_view` | `v` | 切换分栏 / 合并视图 |
| `diff.toggle_fullscreen` | `f` | 切换全屏 |
| `diff.mark_reviewed` | `m` | 标记 / 取消标记已审阅 |
| `diff.help` | `?,shift+?,shift+/` | 显示更多 diff 快捷键（带 shift 的备选键给「按 `?` 会上报 Shift 修饰键」的终端用） |

### 外观与导航

| ID | 默认 | 说明 |
|---|---|---|
| `prompt.editor` | `<leader>e` | 打开外部编辑器 |
| `theme.switch` | `none` | 列出可用主题 |
| `theme.switch_mode` | `none` | 明暗主题模式切换 |
| `theme.mode.lock` | `none` | 锁定 / 解锁主题模式 |
| `session.sidebar.toggle` | `<leader>b` | 切换侧边栏 |
| `pane.focus.left` | `<leader>left` | 聚焦会话面板 |
| `pane.focus.right` | `<leader>right` | 聚焦右侧面板 |
| `terminal.select` | `<leader>down` | 选择终端 |
| `terminal.toggle` | `<leader>t` | 开关终端面板 |
| `terminal.close` | `<leader>up` | 关闭终端面板 |
| `session.toggle.scrollbar` | `none` | 切换会话滚动条 |
| `opencode.status` | `<leader>s` | 查看状态 |
| `opencode.debug` | `none` | 查看调试信息 |

### 会话

| ID | 默认 | 说明 |
|---|---|---|
| `session.export` | `<leader>x` | 导出会话到编辑器 |
| `session.copy` | `none` | 复制会话记录 |
| `session.copy.id` | `none` | 复制会话 ID |
| `session.move` | `none` | 移动会话 |
| `session.new` | `<leader>n` | 新建会话 |
| `session.list` | `<leader>l` | 列出所有会话 |
| `open.menu` | `ctrl+o` | 打开最近的会话和项目 |
| `session.tab.next` | `ctrl+tab,alt+down` | 切到下一个会话标签页 |
| `session.tab.previous` | `ctrl+shift+tab,alt+up` | 切到上一个会话标签页 |
| `session.tab.history.back` | `none` | 标签页历史后退 |
| `session.tab.history.forward` | `ctrl+i` | 标签页历史前进 |
| `session.tab.next_unread` | `alt+shift+down` | 切到下一个未读标签页 |
| `session.tab.previous_unread` | `alt+shift+up` | 切到上一个未读标签页 |
| `session.tab.close` | `<leader>w` | 关闭当前标签页 |
| `session.tab.reopen` | `ctrl+shift+t` | 重新打开最近关闭的标签页 |
| `session.timeline` | `<leader>g` | 显示会话时间线 |
| `session.fork` | `none` | 从某条消息分叉会话 |
| `session.rename` | `ctrl+r` | 重命名会话 |
| `session.delete` | `ctrl+d` | 删除会话 |
| `session.interrupt` | `escape` | 中断当前会话 |
| `session.background` | `ctrl+b` | 把阻塞中的会话工具转入后台 |
| `session.compact` | `<leader>c` | 压缩会话 |
| `session.aside` | `none` | 问一个旁路问题 |
| `session.cd` | `none` | 切换工作目录 |
| `session.queued_prompts` | `<leader>q` | 管理排队中的 prompt |
| `queued_prompt.undo` | `ctrl+u` | 撤销排队的 prompt |
| `queued_prompt.delete` | `ctrl+d` | 删除排队的 prompt |
| `session.toggle.exploration_grouping` | `none` | 切换相关工具调用的分组显示 |
| `session.verbosity.cycle` | `none` | 循环切换记录的详细程度 |
| `session.child.first` | `down` | 开关子代理选择器 |
| `session.child.next` | `right` | 下一个子会话 |
| `session.child.previous` | `left` | 上一个子会话 |
| `session.parent` | `up` | 回到父会话 |
| `session.pin.toggle` | `ctrl+f` | 在会话列表里置顶 / 取消置顶 |
| `session.quick_switch.1` … `session.quick_switch.9` | `<leader>1` … `<leader>9` | 切到快捷槽位 1–9 的会话 |
| `session.tab.select.1` … `session.tab.select.9` | `<leader>1` … `<leader>9`，另加 `ctrl+1` … `ctrl+9` | 切到第 1–9 个标签页 |
| `session.tab.select.10` | `<leader>0,ctrl+0` | 切到第 10 个标签页 |

子 agent 被派活后会开子会话，用方向键在会话树里上下跳——这是最容易忽略的一组快捷键，别只在主会话里打转。

### 模型与 agent

| ID | 默认 | 说明 |
|---|---|---|
| `stash.delete` | `ctrl+d` | 删除暂存条目 |
| `model.dialog.provider` | `ctrl+a` | 在模型对话框里打开 provider 列表 |
| `model.dialog.favorite` | `ctrl+f` | 切换模型收藏 |
| `model.dialog.usage` | `ctrl+u` | 在模型对话框里打开用量限额 |
| `model.list` | `<leader>m` | 列出可用模型 |
| `model.cycle_recent` | `f2` | 下一个最近使用的模型 |
| `model.cycle_recent_reverse` | `shift+f2` | 上一个最近使用的模型 |
| `model.cycle_favorite` | `none` | 下一个收藏模型 |
| `model.cycle_favorite_reverse` | `none` | 上一个收藏模型 |
| `mcp.list` | `none` | 列出 MCP 服务器 |
| `usage.show` | `none` | 查看用量限额 |
| `provider.connect` | `none` | 连接集成 |
| `agent.list` | `<leader>a` | 列出 agent |
| `agent.cycle` | `shift+tab` | 下一个 agent |
| `agent.cycle.reverse` | `none` | 上一个 agent |
| `variant.cycle` | `ctrl+t` | 循环模型 variant |
| `variant.list` | `none` | 列出模型 variant |

### 会话滚动

| ID | 默认 | 说明 |
|---|---|---|
| `session.page.up` | `pageup,ctrl+alt+b` | 消息上翻一页 |
| `session.page.down` | `pagedown,ctrl+alt+f` | 消息下翻一页 |
| `session.line.up` | `ctrl+alt+y` | 消息上滚一行 |
| `session.line.down` | `ctrl+alt+e` | 消息下滚一行 |
| `session.half.page.up` | `ctrl+alt+u` | 消息上滚半页 |
| `session.half.page.down` | `ctrl+alt+d` | 消息下滚半页 |
| `session.first` | `ctrl+g,home,alt+home` | 跳到第一条消息 |
| `session.last` | `ctrl+alt+g,end` | 跳到最后一条消息 |
| `session.message.next` | `none` | 下一条消息 |
| `session.message.previous` | `none` | 上一条消息 |
| `session.message.user.next` | `none` | 下一条用户消息 |
| `session.message.user.previous` | `none` | 上一条用户消息 |
| `session.messages_last_user` | `alt+end` | 跳到最后一条用户消息 |
| `messages.copy` | `<leader>y` | 复制消息 |
| `session.undo` | `<leader>u` | 撤销消息 |
| `session.redo` | `<leader>r` | 重做消息 |
| `session.toggle.thinking` | `none` | 切换 thinking 块的显示 |

### prompt 命令

| ID | 默认 | 说明 |
|---|---|---|
| `prompt.submit` | `none` | 提交 prompt |
| `prompt.queue` | `<leader>return` | 把 prompt 排队 |
| `prompt.editor_context.clear` | `none` | 清除编辑器上下文 |
| `prompt.images.view` | `<leader>i` | 查看图片附件 |
| `prompt.skills` | `none` | 打开 skill 选择器 |
| `prompt.stash` | `none` | 暂存 prompt |
| `prompt.stash.pop` | `none` | 弹出暂存的 prompt |
| `prompt.stash.list` | `none` | 列出暂存的 prompt |

### 输入编辑

| ID | 默认 | 说明 |
|---|---|---|
| `prompt.clear` | `ctrl+c` | 清空输入框 |
| `prompt.paste` | `ctrl+v`（对象绑定，`preventDefault: false`） | 粘贴 |
| `input.submit` | `return` | 提交输入 |
| `input.newline` | `shift+return,ctrl+return,alt+return,ctrl+j` | 输入里换行 |
| `input.move.left` | `left,ctrl+b` | 光标左移 |
| `input.move.right` | `right,ctrl+f` | 光标右移 |
| `input.move.up` | `up` | 光标上移 |
| `input.move.down` | `down` | 光标下移 |
| `input.select.left` | `shift+left` | 向左选 |
| `input.select.right` | `shift+right` | 向右选 |
| `input.select.up` | `shift+up` | 向上选 |
| `input.select.down` | `shift+down` | 向下选 |
| `input.line.home` | `ctrl+a` | 行首 |
| `input.line.end` | `ctrl+e` | 行尾 |
| `input.select.line.home` | `ctrl+shift+a` | 选到行首 |
| `input.select.line.end` | `ctrl+shift+e` | 选到行尾 |
| `input.visual.line.home` | `alt+a` | 视觉行首 |
| `input.visual.line.end` | `alt+e` | 视觉行尾 |
| `input.select.visual.line.home` | `alt+shift+a` | 选到视觉行首 |
| `input.select.visual.line.end` | `alt+shift+e` | 选到视觉行尾 |
| `input.buffer.home` | `none` | 缓冲区开头 |
| `input.buffer.end` | `none` | 缓冲区结尾 |
| `input.select.buffer.home` | `shift+home` | 选到缓冲区开头 |
| `input.select.buffer.end` | `shift+end` | 选到缓冲区结尾 |
| `input.delete.line` | `ctrl+shift+d` | 删除整行 |
| `input.delete.to.line.end` | `ctrl+k` | 删到行尾 |
| `input.delete.to.line.start` | `ctrl+u` | 删到行首 |
| `input.backspace` | `backspace,shift+backspace` | 退格 |
| `input.delete` | `ctrl+d,delete,shift+delete` | 向前删一个字符 |
| `input.undo` | `ctrl+-,super+z` | 输入撤销 |
| `input.redo` | `ctrl+.,super+shift+z` | 输入重做 |
| `input.word.forward` | `alt+f,alt+right,ctrl+right` | 下一个词 |
| `input.word.backward` | `alt+b,alt+left,ctrl+left` | 上一个词 |
| `input.select.word.forward` | `alt+shift+f,alt+shift+right` | 向前选一个词 |
| `input.select.word.backward` | `alt+shift+b,alt+shift+left` | 向后选一个词 |
| `input.delete.word.forward` | `alt+d,alt+delete,ctrl+delete` | 向前删一个词 |
| `input.delete.word.backward` | `ctrl+w,ctrl+backspace,alt+backspace` | 向后删一个词 |
| `input.select.all` | `super+a` | 全选 |
| `prompt.history.previous` | `up` | 上一条历史 |
| `prompt.history.next` | `down` | 下一条历史 |

### Composer

| ID | 默认 | 说明 |
|---|---|---|
| `composer.subagent.up` | `up` | 上一个子代理 |
| `composer.subagent.down` | `down` | 下一个子代理 |
| `composer.subagent.select` | `return` | 进入子代理 |
| `composer.subagent.interrupt` | `ctrl+d` | 中断子代理 |
| `composer.shell.up` | `up` | 上一条 shell |
| `composer.shell.down` | `down` | 下一条 shell |
| `composer.shell.select` | `return` | 查看 shell 输出 |
| `composer.shell.kill` | `ctrl+d` | 终止 shell 命令 |
| `composer.terminal.up` | `up,k` | 上一个终端 |
| `composer.terminal.down` | `down,j` | 下一个终端 |
| `composer.terminal.select` | `return` | 选择终端 |

### 对话框与自动补全

| ID | 默认 | 说明 |
|---|---|---|
| `dialog.select.prev` | `up,ctrl+p` | 上一项 |
| `dialog.select.next` | `down,ctrl+n` | 下一项 |
| `dialog.select.page_up` | `pageup` | 上翻一页 |
| `dialog.select.page_down` | `pagedown` | 下翻一页 |
| `dialog.select.home` | `home` | 第一项 |
| `dialog.select.end` | `end` | 最后一项 |
| `dialog.select.submit` | `return` | 提交选中项 |
| `dialog.prompt.submit` | `return` | 提交对话框里的 prompt |
| `dialog.integration.rename` | `ctrl+r` | 重命名集成账号 |
| `dialog.integration.delete` | `ctrl+d` | 删除集成账号 |
| `dialog.integration.copy` | `tab` | 复制授权链接 |
| `dialog.worktree.generate` | `tab` | 生成 worktree 名称 |
| `dialog.move_session.new` | `ctrl+a` | 新建 worktree |
| `dialog.move_session.move` | `ctrl+m` | 把会话移到 worktree |
| `dialog.move_session.delete` | `ctrl+d` | 删除 worktree |
| `dialog.move_session.refresh` | `ctrl+r` | 刷新 worktree |
| `prompt.autocomplete.prev` | `up,ctrl+p` | 上一个自动补全项 |
| `prompt.autocomplete.next` | `down,ctrl+n` | 下一个自动补全项 |
| `prompt.autocomplete.hide` | `escape` | 隐藏自动补全 |
| `prompt.autocomplete.select` | `return` | 选中补全项 |
| `prompt.autocomplete.complete` | `tab` | 补全当前项 |
| `permission.prompt.fullscreen` | `ctrl+f` | 切换权限提示的全屏 |
| `plugins.toggle` | `return` | 开关插件 |
| `dialog.mcp.toggle` | `space` | 开关 MCP 服务器 |
| `dialog.plugins.error` | `space` | 查看插件错误 |
| `dialog.plugins.update` | `ctrl+u` | 从插件对话框更新插件 |
| `dialog.plugins.check` | `ctrl+r` | 检查插件更新 |

### 终端与插件

| ID | 默认 | 说明 |
|---|---|---|
| `terminal.suspend` | `ctrl+z` | 挂起终端 |
| `terminal.title.toggle` | `none` | 切换终端标题 |
| `plugins.list` | `none` | 打开插件管理对话框 |

## 六、自定义键位：按命令 ID 覆盖

`keybinds` 里写的是**命令 ID → 绑定值**，只写要改的那几条。绑定值有四种写法，外加两种禁用写法：

| 写法 | 示例 | 何时用 |
|---|---|---|
| 字符串（单个键） | `"command.palette.show": "ctrl+k"` | 最常见 |
| 字符串，逗号分隔备选 | `"app.exit": "ctrl+c,ctrl+d"` | 一个命令多个键 |
| 数组 | `"app.exit": ["ctrl+c", "ctrl+d", "<leader>q"]` | 同上，更易读 |
| 对象 | `"prompt.paste": { "key": "ctrl+v", "event": "press", "preventDefault": false, "fallthrough": false }` | 要控制事件行为 |
| 禁用 | `"app.debug": "none"` 或 `"help.show": false` | 关掉某个键 |

对象的字段：

| 字段 | 类型 / 取值 | 作用 |
|---|---|---|
| `key` | 键名字符串或描述符 | 选哪个键 |
| `event` | `press` 或 `release` | 限定在按下或松开时触发 |
| `preventDefault` | 布尔 | 是否阻止终端对这个键的默认行为 |
| `fallthrough` | 布尔 | 是否让更低优先级的处理器也收到同一个事件 |

相关的设置项：

| 设置 | 取值 | 作用 |
|---|---|---|
| `keybinds.leader` | 绑定值 | 设定 `<leader>` 指代的键 |
| `keybinds.<command>` | 绑定值 | 覆盖某个命令 ID 的绑定 |
| `leader.timeout` | 正整数 | leader 之后等待的毫秒数 |

**命令 ID 写错不会报错，只会被忽略**。本文上一版用的 `new_session`、`command_list`、`theme_list`、`input_paste`、`input_undo`、`agent_cycle_reverse`、`model_cycle_recent_reverse` 是 V1 的下划线 ID，V2 里全部换成点号 ID：

| V1 ID | V2 ID |
|---|---|
| `new_session` | `session.new` |
| `command_list` | `command.palette.show` |
| `theme_list` | `theme.switch` |
| `input_paste` | `prompt.paste` |
| `input_undo` | `input.undo` |
| `agent_cycle_reverse` | `agent.cycle.reverse` |
| `model_cycle_recent_reverse` | `model.cycle_recent_reverse` |

一份完整的自定义示例：

```json
{
  "keybinds": {
    "leader": "ctrl+x",
    "app.exit": ["ctrl+c", "ctrl+d", "<leader>q"],
    "prompt.paste": {
      "key": "ctrl+v",
      "event": "press",
      "preventDefault": false,
      "fallthrough": false
    },
    "help.show": false
  },
  "leader": {
    "timeout": 2000
  }
}
```

三个默认没有键位、值得自己绑的命令（下面选的 leader 后缀在默认表里都没被占用）：

```json
{
  "keybinds": {
    "theme.switch": "<leader>h",
    "agent.cycle.reverse": "<leader>j",
    "session.aside": "<leader>o"
  }
}
```

## 七、Which Key 系统

`ctrl+alt+k` 切 which-key 面板——可视化的快捷键浏览器，按分组列出全部绑定，忘了随时查。`ctrl+alt+shift+k` 切布局，`ctrl+alt+shift+p` 开关「待定预览」（按下一个前缀键之后，提示后面还能接哪些键）。面板里的操作全部挂在 `ctrl+alt` 上：

| ID | 默认 | 说明 |
|---|---|---|
| `which-key.toggle` | `ctrl+alt+k` | 开关 which-key 面板 |
| `which-key.layout.toggle` | `ctrl+alt+shift+k` | 切换 which-key 布局 |
| `which-key.pending.toggle` | `ctrl+alt+shift+p` | 开关待定预览 |
| `which-key.group.previous` | `ctrl+alt+left,ctrl+alt+[` | 上一个分组 |
| `which-key.group.next` | `ctrl+alt+right,ctrl+alt+]` | 下一个分组 |
| `which-key.scroll.up` | `ctrl+alt+up,ctrl+alt+p` | 向上滚动 |
| `which-key.scroll.down` | `ctrl+alt+down,ctrl+alt+n` | 向下滚动 |
| `which-key.page.up` | `ctrl+alt+pageup` | 向上翻页 |
| `which-key.page.down` | `ctrl+alt+pagedown` | 向下翻页 |
| `which-key.home` | `ctrl+alt+home` | 跳到第一个绑定 |
| `which-key.end` | `ctrl+alt+end` | 跳到最后一个绑定 |

## 八、`cli.json` 里决定 TUI 行为的设置

键位只是一半，另一半是这些开关——它们决定同一个按键在不同场景下的表现。

### 外观

```json
{
  "theme": { "name": "tokyonight", "mode": "system" },
  "animations": true,
  "cursor": { "style": "block", "blinking": true }
}
```

| 设置 | 取值 | 说明 |
|---|---|---|
| `theme.name` | string | 选内置、自定义或终端推导的主题 |
| `theme.mode` | `system` / `dark` / `light` | 跟随终端外观，或锁定一种 |
| `animations` | boolean | 界面动画 |
| `cursor.style` | `block` / `underline` / `line` / `default` | 光标形状；`default` 保留终端自己的 |
| `cursor.blinking` | boolean | 光标闪烁；`style` 为 `default` 时无效 |

### 输入

```json
{
  "mouse": true,
  "scroll": { "speed": 3, "acceleration": false },
  "prompt": { "editor": true, "paste": "compact", "image_preview": false }
}
```

| 设置 | 取值 | 说明 |
|---|---|---|
| `mouse` | boolean | 终端鼠标捕获 |
| `scroll.speed` | number，至少 `0.001` | 每次滚动的固定距离 |
| `scroll.acceleration` | boolean | 连续滚动加速；开启时优先于 `speed` |
| `prompt.editor` | boolean | 把活动编辑器的文件或选区作为 prompt 上下文 |
| `prompt.paste` | `compact` / `full` | 大段粘贴显示成占位或全文 |
| `prompt.image_preview` | boolean | 输入框上方显示图片附件预览 |

### 会话

```json
{
  "session": {
    "sidebar": "auto",
    "scrollbar": false,
    "submit_scroll": "bottom",
    "thinking": "hide",
    "grouping": "auto",
    "image_preview": false,
    "tps": true,
    "markdown": "rendered",
    "new_location": "launch",
    "permissions": "prompt"
  }
}
```

| 设置 | 取值 | 说明 |
|---|---|---|
| `session.sidebar` | `auto` / `hide` | 有空间就显示侧边栏，或始终隐藏 |
| `session.scrollbar` | boolean | 对话滚动条 |
| `session.submit_scroll` | `bottom` / `keep` | 发送后跳到最新消息，或保持当前位置 |
| `session.thinking` | `show` / `hide` | 默认显示 / 隐藏模型推理 |
| `session.grouping` | `auto` / `none` | 相关条目分组，或逐条渲染 |
| `session.image_preview` | boolean | 对话里显示用户附件和工具结果的图片 |
| `session.tps` | boolean | 助手消息脚注显示每秒输出 token 数 |
| `session.markdown` | `source` / `rendered` | 显示 Markdown 标记，或渲染后隐藏 |
| `session.new_location` | `launch` / `inherit` | 新会话从 TUI 启动目录开始，或继承当前会话的位置 |
| `session.permissions` | `prompt` / `autoaccept` | 权限请求弹窗，或全部自动接受 |

`session.permissions: "autoaccept"` 等于把 `ask` 全部点成同意，但配置里的 `deny` 仍然拦得住——放开之前先把 `deny` 规则写全（见 [07-Permission](./07-Permission.md)）。

### 标签页

```json
{
  "tabs": { "mode": "auto", "scope": "cwd", "layout": "horizontal", "indicators": "status" }
}
```

| 设置 | 取值 | 说明 |
|---|---|---|
| `tabs.mode` | `auto` / `on` / `off` | 自动、始终、从不；`auto` 在 Herdr 里隐藏 |
| `tabs.scope` | `cwd` / `global` | 每个工作目录一套标签页，或全局共享 |
| `tabs.layout` | `horizontal` / `vertical` | 横条或竖栏 |
| `tabs.indicators` | `status` / `numbers` | 状态图标，或始终显示编号 |

旧的布尔项 `tabs.enabled` 仍然支持（`true` 即 `on`，`false` 即 `off`），OpenCode 读它但不改写配置文件。编号指示器保留状态颜色和背景动画；两种指示器模式下 `ctrl+数字` 都能切标签页。

### diff

```json
{
  "diffs": { "source": "branch", "wrap": "word", "tree": true, "single": false, "view": "auto" }
}
```

| 设置 | 取值 | 说明 |
|---|---|---|
| `diffs.source` | `branch` / `committed` / `working` / `turn` | 初始审查范围 |
| `diffs.wrap` | `word` / `none` | 长行按词换行，或不换 |
| `diffs.tree` | boolean | 显示 diff 文件树 |
| `diffs.single` | boolean | 只显示选中文件的补丁 |
| `diffs.view` | `auto` / `split` / `unified` | 布局；`auto` 按可用宽度选 |

`branch` 是**All**（分支与本地改动），`committed` 只有分支上的提交，`working` 是暂存、未暂存、未跟踪的改动。`turn` 是**Last turn**——会话最新一轮改过的文件，每轮结束后刷新；不是从会话里打开 `/diff` 时退回 `branch`。

### 提醒

```json
{
  "attention": {
    "notifications": true,
    "sound": true,
    "volume": 0.4,
    "sound_pack": "opencode.default",
    "sounds": { "permission": "/home/me/sounds/permission.wav" }
  },
  "highlights": false
}
```

| 设置 | 取值 | 说明 |
|---|---|---|
| `attention.notifications` | boolean | 系统通知，通常在终端未聚焦时 |
| `attention.sound` | boolean | 提示音 |
| `attention.volume` | `0` 到 `1` 的数 | 音量 |
| `attention.sound_pack` | string | 音效包 ID |
| `attention.sounds` | object | 覆盖 `default`、`question`、`permission`、`error`、`done`、`subagent_done` 的音效文件 |
| `highlights` | boolean | 更新后自动弹一次新版本亮点；`false` 关闭 |

音效覆盖无效或读不到时，退回该事件的内置音效。

### 终端

| 设置 | 取值 | 说明 |
|---|---|---|
| `terminal.title` | boolean | 更新终端窗口标题 |
| `terminal.copy` | `manual` / `select` | 手动复制，或选中即复制；平台默认 Windows 为 `manual`，其它为 `select` |

### Mini

`mini` 组管 `opencode mini` 这个极简界面：

| 设置 | 取值 | 说明 |
|---|---|---|
| `mini.thinking` | `show` / `hide` | 模型推理 |
| `mini.tools` | `show` / `hide` | 工具调用及其前面的助手文本 |
| `mini.shell_output` | `show` / `hide` | 原始 shell 工具输出 |
| `mini.turn_summary` | `show` / `hide` | 回滚缓冲里 agent、模型、时长的摘要 |
| `mini.footer` | `show` / `hide` | 常驻的活动、模型、用量、上下文信息 |
| `mini.splash` | `show` / `hide` | 进入和退出的启动横幅 |
| `mini.work_spinner` | spinner ID | 脚注里的工作动画 |
| `mini.mono` | boolean | 单色 ASCII 输出 |
| `mini.replay` | boolean | 恢复会话和终端缩放时重放历史 |
| `mini.replay_limit` | 正整数，默认 `200` | 只重放最新的多少条消息 |

```text
block-soft-slide  block-soft-sweep  block-low-comet  block-low-duet
block-shuttle     block-bridge      block-squeeze    small-toggle
square-toggle     grow-shrink       quadrant-orbit   crosshatch
density-wave      seed
```

命令行的 `mini` replay 标志对当次调用优先于这些设置。

### 插件与调试

| 设置 | 取值 | 说明 |
|---|---|---|
| `plugins` | array | 有序的启用指令与外部插件（仅终端生效的插件） |
| `plugins[].package` | string | 包名、本地路径或 file URL |
| `plugins[].options` | object | 传给插件的选项 |
| `debug.devtools` | boolean | 显示 DevTools 调试条 |
| `debug.timing` | boolean | 调试条里显示首帧耗时诊断 |
| `debug.turn_tokens` | boolean 或 `verbose` | 每轮 token 用量；`verbose` 还包含工具调用输入 |
| `experimental` | object（feature ID → boolean） | 实验开关；只用 TUI **Experiments** 对话框里列出的 ID，未知的没有效果 |

```json
{
  "plugins": [
    "-opencode.notifications",
    { "package": "./plugins/status", "options": { "compact": true } }
  ],
  "debug": { "devtools": false, "timing": false, "turn_tokens": "verbose" }
}
```

## 九、TUI 的会话机制（键位背后的数据模型）

键位表是壳，会话数据模型是核——排查「会话丢了 / 撤销没生效 / 子会话在哪」都要靠它。

**会话是棵树，不是平铺列表**。在 API 层，创建会话时带 `parentID`，就在父会话所在的位置上建一个关联的子会话；列会话时也能按 `parentID` 过滤。TUI 里子 agent 被派活后开的就是子会话：`down` 调出子代理选择器，`right` / `left` 在兄弟子会话之间走，`up` 回父会话。`session.fork`（默认无键位）对应「从某条消息分叉会话」。

**撤销回退的是对话，不只是文件**。`/undo` 回退最近一条用户消息**和它之后的工作**，被回退的 prompt 回到输入框；`/redo` 恢复。回退之后别顺手发新 prompt——发了就等于接受这次回退。文件改动怎么恢复属于快照与回滚机制，见 [18-会话快照与压缩](./18-会话快照与压缩.md)，和这里的对话回退是两套东西。

**TUI 背后是一个服务器**。给 TUI 供数的那个服务器同时带着 Web 界面（默认开启、有密码保护），默认只监听 localhost：macOS、Linux、WSL 上端口是 `49374`，Windows 上是 `28894`。`opencode service status` 打印当前地址；`opencode serve` 是把同一个服务器放到前台跑，不经过共享的后台服务。客户端用 `opencode --server <url>` 连过去。

```bash
opencode service status
opencode service set port 49374     # 改设置会停掉后台服务器
opencode service start              # 再启动一次才生效
```

TUI 里对应的命令 `server.pair`、`service.restart`、`location.reload` 默认都没有键位，要用就自己绑，或走 `ctrl+p` 命令面板。

**命令行侧的会话操作**（与 TUI 同源）：

```bash
opencode run --continue "接着上次的做"            # 续最近一个会话
opencode run --session ses_4f2a1c "检查边界情况"  # 续指定会话
opencode session list --max-count 20 --format json
opencode session delete ses_9c1b08                # 连同子会话一起删
opencode debug paths db                           # 打印数据库路径
```

本文上一版提到的 `--attach`，在 V2 里是 `opencode --server <url>`；`/tui` 系列远程驱动端点、`revert` / `unrevert` 的路由写法不在本次核对的 V2 文档里，现行接口以 [20-Server与API](./20-Server与API.md) 为准。Web 模式与配对见 [16-CLI与SDK](./16-CLI与SDK.md)。

## 十、踩坑

| 症状 | 原因 | 解法 |
|---|---|---|
| 改了键位文件不生效 | 还在改 V1 的 `tui.json`；V2 只读全局 `~/.config/opencode/cli.json` | 改 `cli.json`；合法改动在 TUI 运行中热加载 |
| 键位写了没反应，也不报错 | 命令 ID 写错，或用了 V1 的下划线 ID；未知命令 ID 被静默忽略 | 对照第五节的 ID 表，用点号式 ID |
| 按 `<leader>t` 开的是终端面板，不是主题列表 | V2 里 `<leader>t` 是 `terminal.toggle`；`theme.switch` 默认 `none` | 给 `theme.switch` 绑一个没被占用的键，或走 `ctrl+p` 命令面板 |
| 按 `tab` 不切 agent 了 | V2 的 agent 循环是 `shift+tab`（`agent.cycle`），反向循环默认没有键位 | 用 `shift+tab`；要反向就绑 `agent.cycle.reverse` |
| 换了 leader 之后，部分自定义键失效 | 自定义绑定里写死了 `ctrl+x`，没跟着 `keybinds.leader` 走 | 绑定里统一用 `<leader>` 占位 |
| diff 视图里 `alt+down` 没切会话标签页 | diff 视图没有键盘焦点切换，Alt 快捷键在这里是切文件 | 先退出 diff（`escape` 或 `q`）再切标签页 |
| 旧配置里的 `diff.toggle`、`diff.expand` 等不起作用 | `diff.toggle`、`diff.expand`、`diff.expand_all`、`diff.collapse`、`diff.switch_focus` 已退役，仍被接受但不再注册快捷键 | 换成第五节里的现役 `diff.*` 命令 |
| 撤销之后做不回去 | 撤销后直接发了新 prompt，等于接受回退 | 要重做先按 `ctrl+x` 再 `r`，别先发新 prompt |
| 工作中途按 Enter，本意是排队，结果改了当前方向 | 工作进行中 Enter 是引导当前会话 | 排队用 `ctrl+x` 再 `return`（`prompt.queue`） |
| `/btw` 的回答在后面对话里找不到 | 设计如此：旁路回答不进对话 | 需要模型记住的内容，走正常 prompt |
| Windows 上 `ctrl+z` 没有撤销输入 | 本文上一版的说明是 V1 口径；V2 键位表里 `input.undo` 是 `ctrl+-,super+z`，`ctrl+z` 是 `terminal.suspend`，未注明平台差异 | 用 `ctrl+-`；以官方和 which-key 面板为准 |

## 参考来源

- [Keybinds](https://opencode.ai/docs/cli/keybinds) · 2026-11-24
- [TUI](https://opencode.ai/docs/cli/tui) · 2026-11-24
- [Settings](https://opencode.ai/docs/cli/config) · 2026-11-24
- [Migrate from V1](https://opencode.ai/docs/migrate-v1) · 2026-11-24
- [CLI commands](https://opencode.ai/docs/cli) · 2026-11-24
- [Web](https://opencode.ai/docs/cli/web) · 2026-11-24

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
