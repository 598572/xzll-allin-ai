# 快捷键与 TUI 操作（Keybinds）

> OpenCode TUI 的 **Leader key 机制 + 完整快捷键表 + tui.json 自定义**。配置在独立 `tui.json`（不在 opencode.json，见 [13-配置详解](./13-配置详解.md)）。
>
> 对照 [opencode.ai/docs/zh-cn/keybinds](https://opencode.ai/docs/zh-cn/keybinds) 核实，核实日期 2026-07-09。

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

- **禁用单个快捷键**：设为 `"none"`（如 `"theme_list": "none"` 关掉主题切换）
- 自定义绑定语法：`"ctrl+x"` 或 `"<leader>n"`（leader 占位）

## 四、Which Key 系统

`ctrl+alt+k` 切 which-key 面板——可视化的快捷键浏览器/分组导航，忘了绑定随时查。`ctrl+alt+shift+k` 切布局。

## 参考来源

- [快捷键 keybinds](https://opencode.ai/docs/zh-cn/keybinds)
