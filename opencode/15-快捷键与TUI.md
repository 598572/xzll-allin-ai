# 快捷键与 TUI 操作（Keybinds）

> OpenCode TUI 的 **Leader key 机制 + 完整快捷键表 + tui.json 自定义**。配置在独立 `tui.json`（不在 opencode.json，见 [13-配置详解](./13-配置详解.md)）。
>
> 对照 [opencode.ai/docs/zh-cn/keybinds](https://opencode.ai/docs/zh-cn/keybinds) 核实，核实日期 2026-08-27。

## 一、Leader key 机制

OpenCode 用 **Leader key** 避开终端快捷键冲突：

- 默认 leader = `ctrl+x`（配在 `tui.json` 的 `keybinds.leader`）
- 操作：按 `ctrl+x` 松开，**再按下一个键**（如 `ctrl+x` 然后 `n` = 新建会话）
- `leader_timeout`（默认 2000ms）：leader 后等待下一个键的时长

> 下文 `<leader>` 代表 `ctrl+x`。

## 二、完整快捷键表（默认绑定）

### 全局 / 会话

| 功能 | 绑定 |
|---|---|
| leader（前导键）| `ctrl+x` |
| 退出 app | `ctrl+c` / `ctrl+d` / `<leader>q` |
| 命令面板 | `ctrl+p` |
| 外部编辑器 | `<leader>e` |
| 主题列表 | `<leader>t` |
| 侧边栏开关 | `<leader>b` |
| 状态视图 | `<leader>s` |
| **新建会话** | `<leader>n` |
| 会话列表 | `<leader>l` |
| 会话时间线 | `<leader>g` |
| **导出会话** | `<leader>x` |
| 重命名会话 | `ctrl+r` |
| 删除会话 | `ctrl+d` |
| 中断会话 | `escape` |
| **压缩会话** | `<leader>c` |

### 模型 / Agent

| 功能 | 绑定 |
|---|---|
| **模型列表** | `<leader>m` |
| model provider 列表 | `ctrl+a` |
| 收藏模型开关 | `ctrl+f` |
| 循环最近模型 | `f2` / `shift+f2` |
| **variant 循环（推理强度）**| `ctrl+t` |
| **agent 列表** | `<leader>a` |
| **agent 循环（Build↔Plan）**| `tab` / `shift+tab` |

### 消息 / 输入

| 功能 | 绑定 |
|---|---|
| **撤销消息** | `<leader>u` |
| **重做消息** | `<leader>r` |
| 复制消息 | `<leader>y` |
| 切换隐藏内容 | `<leader>h` |
| 提交输入 | `return` |
| 新行 | `shift+return` / `ctrl+return` / `alt+return` / `ctrl+j` |
| 消息翻页 | `pageup` / `pagedown` |

### 其他

| 功能 | 绑定 |
|---|---|
| which-key 面板 | `ctrl+alt+k` |
| which-key 布局切换 | `ctrl+alt+shift+k` |
| 终端挂起 | `ctrl+z` |

> Windows 注意：POSIX 终端挂起不可用，`ctrl+z` 在那里默认绑给了「撤销输入」（`input_undo`）。

### 子 agent 会话导航（无 leader 前缀）

| 功能 | 绑定 |
|---|---|
| 前进到子会话 | `right` |
| 返回子会话 | `left` |
| 回到父会话 | `up` |
| 跳到第一个子会话 | `<leader>down` |

> 子 agent 被派活后会开子会话，用方向键在会话树里上下跳——这是最容易忽略的一组快捷键，别只在主会话里打转。

### 模型 / Agent 反向循环

| 功能 | 绑定 |
|---|---|
| 反向切 agent | `shift+tab`（`agent_cycle_reverse`）|
| 反向循环最近模型 | `shift+f2`（`model_cycle_recent_reverse`）|

## 三、tui.json 自定义

`keybinds` 与内置默认**合并**（不用全写，只改要改的）：

```json
{
  "$schema": "https://opencode.ai/tui.json",
  "keybinds": {
    "leader": "ctrl+x",
    "command_list": "ctrl+p",
    "new_session": "<leader>n"
  }
}
```

- **禁用单个快捷键**：设为 `"none"` 或 `false`（如 `"theme_list": "none"` 关掉主题切换）
- 一个键多个快捷键：字符串逗号分隔（`"ctrl+r,ctrl+e"`），或用数组（`["<leader>y", "ctrl+shift+c"]`）
- 高级写法：对象带 `key` / `event` / `preventDefault` / `fallthrough`（如 `"input_paste": { "key": "ctrl+v", "preventDefault": false }`）
- 自定义绑定语法：`"ctrl+x"` 或 `"<leader>n"`（leader 占位）

## 四、Which Key 系统

`ctrl+alt+k` 切 which-key 面板——可视化的快捷键浏览器/分组导航，忘了绑定随时查。`ctrl+alt+shift+k` 切布局。

## 五、先记这 6 个就够用

`<leader>n` 新建会话、`<leader>a` 切 agent、`<leader>m` 切模型、`tab` 在 Build↔Plan 之间切、`<leader>u` 撤销消息、`ctrl+p` 命令面板。其他的记不住没关系——按 `ctrl+alt+k` 开 which-key，它会按一个键弹一个快捷键小抄。

## 六、TUI 的会话机制（键位背后的数据模型）

键位表是壳，会话数据模型是核——排查「会话丢了/撤销没生效/子会话在哪」都要靠它（对照官方 server 文档的会话 API 语义整理，2026-11-17 核实；本地存储路径以 `opencode db path` 输出与官方 storage 文档为准）：

**会话树的形状**。会话不是平铺列表，是**树**：`POST /session` 可带 `parentID` 建子会话，`GET /session/:id/children` 列子会话，`POST /session/:id/fork`（可选 `messageID`）在任意消息处**分叉出新会话**——TUI 里子代理/分支会话上下钻取，走的就是这棵树。键位 `<leader>` 系列的会话导航就是在树上移动。

**撤销的真实语义**。`/undo`（`<leader>u`）在 API 层是 `POST /session/:id/revert`——**消息级回退**（body 指定 `messageID`），配套 `unrevert` 恢复全部已回退消息。注意它是「标记回退」不是物理删除：被 revert 的消息还在存储里，`unrevert` 能捞回来。速查表里「撤销依赖 Git 快照」的说法指**文件改动的恢复**走 Git——消息树回退与文件回滚是两套机制，一个管对话、一个管磁盘。

**TUI 与 server 是同一个进程的两面**。官方口径：跑 `opencode` 时**同时**起了 TUI 和一个 server（TUI 是它的客户端）；`opencode serve` 起的是**另一个独立** headless 服务器，并不会自动连上已在跑的那个。想让外部客户端（IDE 插件等）连 TUI 这台服务器，用 `--hostname`/`--port` 固定地址；`/tui` 系列端点还能远程驱动 TUI（append-prompt/submit-prompt 等）——IDE 集成就是这么实现的。两个独立 server 实例之间**不共享内存态**，会话共享靠同一份本地存储。

**命令行侧的会话操作**（与 TUI 同源）：`opencode run -c` 续最近会话、`-s/--session <id>` 指定会话、`--attach` 连到运行中的实例；会话的 list/export/import 子命令以 [12 篇速查表](./12-命令速查表.md)现行口径为准（OpenCode 迭代快，这组命令有过「有→无→有」的反复，用前 `opencode --help` 现查）。

## 参考来源

- [快捷键 keybinds](https://opencode.ai/docs/zh-cn/keybinds)

---

> ✍️ **写在最后**：我是蝎子莱莱爱打怪，8 年+ 资深全栈开发（AI、Flutter、Java、运维、数据库）。本文所属系列与我的新书**《驾驭存量项目：Claude Code + OpenCode 实现 AI 全链路开发》**（清华大学出版社签约，编写中——出版后这里会更新对应章节导读）一脉相承。同时在维护开源即时通讯项目 **XZLL-IM**（实战拆解见[掘金专栏 · 万字拆解分布式 IM 架构](https://juejin.cn/post/7648926496766296114)）。公众号「蝎子莱莱爱打怪」、[掘金主页](https://juejin.cn/user/1239904847403927/posts)，欢迎来聊。
