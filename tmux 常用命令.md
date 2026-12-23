---
title: tmux 常用命令
tags:
  - 工具
  - 终端
  - tmux
---

# tmux 常用命令

tmux 管理可持续运行的终端会话。一个会话可以包含多个窗口，各窗口可分别运行 CodeBuddy 等程序。关闭终端标签后，tmux 会话通常仍在后台运行；重启电脑后，进程不会保留。

## 查看会话和进程

```bash
# 列出当前用户的所有 tmux 会话
tmux ls
tmux list-sessions

# 查看所有会话中的窗口
tmux list-windows -a

# 查看所有会话中的 pane、进程和当前命令
tmux list-panes -a -F '#{session_name}:#{window_index}.#{pane_index} pid=#{pane_pid} cmd=#{pane_current_command} title=#{pane_title}'

# 查看指定会话的详细信息
tmux display-message -p -t ai '#{session_name}: windows=#{session_windows} attached=#{session_attached}'
```

`tmux ls` 显示的是会话数量。一个会话可以包含多个窗口，一个窗口又可以包含多个 pane。使用 grouped session 时，多个会话名可能指向同一组窗口，因此统计 CodeBuddy CLI 等实际进程时，应结合 `list-panes` 的 PID 去重。

## 创建和恢复会话

在普通终端中执行：

```bash
# 查看版本
tmux -V

# 创建名为 ai 的会话，并进入
tmux new -s ai

# 列出当前会话
tmux list-sessions

# 重新连接已有的 ai 会话
tmux attach -t ai
```

进入会话后，可以像平时一样启动 CLI，例如 `codebuddy`。如果 `ai` 已存在，应使用 `attach`，不要重复创建同名会话。

## 暂时离开会话

在 tmux 窗口里先按住 **Control（⌃）** 并按 `b`，松开两个键，再按 `d`。不需要按回车。成功后显示 `[detached (from session ai)]`，会话和其中的程序继续在后台运行。

也可以关闭终端标签，再通过 `tmux attach -t ai` 恢复。如果快捷键没有效果，先点击终端确认焦点；若右上角出现 `[0/1]` 等滚动查看标记，按 `q` 退出查看模式后再试。

## 窗口切换

以下操作都在 tmux 内执行：先按前缀键 `Control + b`（Mac 上是 Control 键 + b，不是 Command），松开后再按第二个键。

| 第二个键 | 作用 |
| --- | --- |
| `c` | 创建新窗口，可在其中运行另一个 CLI |
| `0`、`1` 等数字 | 切换到对应编号的窗口 |
| `n` | 切换到下一个窗口 |
| `p` | 切换到上一个窗口 |
| `d` | 从会话分离，让程序继续运行 |

## Pane 操作

以下快捷键都先按 `Control + b`，松开后再按第二个键。

| 第二个键 | 作用 |
| --- | --- |
| `%` | 左右分割当前窗口 |
| `"` | 上下分割当前窗口 |
| `o` | 切换到下一个 pane |
| 方向键 | 切换到对应方向的 pane |
| `;` | 切回上一次所在的 pane |
| `x` | 关闭当前 pane |
| `z` | 放大或恢复当前 pane |
| `q` | 短暂显示 pane 编号 |

也可以在普通终端中执行：

```bash
# 向指定 pane 发送一条命令并回车
tmux send-keys -t ai:0.0 'codebuddy' C-m

# 读取指定 pane 当前可见内容
tmux capture-pane -p -t ai:0.0

# 读取指定 pane 最近 200 行内容
tmux capture-pane -p -S -200 -t ai:0.0
```

## 会话和窗口管理

```bash
# 创建会话但不进入
tmux new-session -d -s ai

# 创建指定工作目录的会话
tmux new-session -s ai -c /path/to/project

# 在已有会话中创建窗口
tmux new-window -t ai -n work

# 重命名当前窗口
tmux rename-window work

# 关闭指定窗口
tmux kill-window -t ai:1

# 关闭所有 tmux 会话
tmux kill-server
```

`kill-window` 会终止窗口中的程序，`kill-session` 会终止会话中的所有窗口和程序，`kill-server` 会终止当前 tmux 服务管理的全部会话。执行前先用 `tmux ls` 确认目标。

## CodeBuddy 多会话工具

本机提供 `codebuddy-dual-tmux` 工具，用 tmux 启动独立的 CodeBuddy 会话。`~/.zshrc` 里加了同名 `tmux` 函数，提供短入口 `tmux cb`；除 `cb` 外，其余 `tmux` 参数照常透传给真实 tmux。

- `dsf*` 使用 `deepseek-v4.1-flash`。
- `hyf*` 使用 `hy4flash-free`。
- 不带参数默认创建 `dsf1 dsf2 dsf3 dsf4 hyf1 hyf2 hyf3` 七个会话。
- 角色分工：
  - `hyf1`、`hyf2`：固定做测试任务，编写测试用例、运行测试并提交测试结果给派遣方，不修改产品源代码。Codex 会话里可以编写测试用例，但真正执行测试必须交给 `hyf1`/`hyf2`。
  - `hyf3`：接替原 `dsf4Git`，负责所有 Git 上传、全局规范修改与提交、知识库更新、文档修改以及专门派遣任务；旧的 `dsf4Git` 会话可暂留但不再派工。
  - `dsf2`、`dsf3`、`dsf4`：默认作为其他模型派遣任务的接收方，具体职责由外部调度模型定义（例如 Codex 可同时把不同子任务派给 `dsf2` 和 `dsf3`）。
  - `dsf1`：默认不接受任务派遣，主要由 Lei 主动手动调用。

```bash
# 创建默认七个会话
tmux cb -s

# 创建指定名称的会话
tmux cb -s dsf2 dsf3

# 查看状态
tmux cb -l

# 连接指定会话
tmux cb -a dsf1

# 停止全部或指定会话
tmux cb -x
tmux cb -x dsf1
```

等价的长命令是 `codebuddy-dual-tmux start|status|attach|stop`。`start` 只创建不存在的会话，不会覆盖正在运行的 CodeBuddy。每个会话是独立 tmux 会话，可在不同 Terminal 标签分别 attach。工具脚本位于 `~/.local/bin/codebuddy-dual-tmux`，并通过 `~/.codebuddy/bin/codebuddy-dual-tmux` 提供 PATH 内的命令。

## 彻底关闭会话

在普通终端中执行：

```bash
# 结束 ai 会话及其中运行的进程
tmux kill-session -t ai
```

这会终止该会话里的 CodeBuddy 等进程，之后不能再通过 `attach` 恢复。只想暂时离开时使用分离，不要执行此命令。

## Codex 与 CLI 协作

在 tmux 会话中运行 CodeBuddy 后，Codex 可以向指定面板发送任务并读取输出，你也可以通过连接同一个会话查看。每个 CLI 是独立进程；多个 CLI 同时修改同一项目文件时，需要协调任务范围。

本机已安装 tmux 3.8，程序位于 `~/.codebuddy/bin/tmux`。版本可用 `tmux -V` 查看。

## 鼠标模式

本机 tmux 3.8 默认 `mouse on`，鼠标事件由 tmux 接管。好处是滚轮能滚动 tmux 的回滚缓冲；代价是在 VS Code 集成终端里，单击文字会把光标定位到输入行，拖拽选字必须按 `Option` 绕过且变成列选择，复制会带出多余文字。

当前保持默认 `mouse on`（`~/.tmux.conf` 里只开启了下面的扩展键，未改鼠标模式），因为上下滚动历史比选字复制更常用。

```bash
# 查看当前状态
tmux show -g mouse

# 临时关闭（当前 server 立即生效）
tmux set -g mouse off

# 恢复
tmux set -g mouse on
```

写入 `~/.tmux.conf` 的 `set -g mouse off` 可持久化关闭，但有副作用：**滚轮交给 VS Code 终端后滚不到 tmux 的回滚缓冲**（tmux 把内容画在 pane 里，VS Code 只看到当前屏幕）。若确实要关闭又需要翻历史，可用 `前缀键 + [` 进入复制模式后按 PageUp/PageDown 滚动。

## 多行粘贴

本机 tmux 3.8 默认 `extended-keys off`，从 VS Code 的 txt 复制多行文本粘贴到 tmux 内的 CLI 输入框时，换行会被当成回车提交，导致内容被截断或变形。已在 `~/.tmux.conf` 写入 `set -g extended-keys on` 解决。

```bash
# 查看当前状态
tmux show -g extended-keys

# 运行时开启（立即生效）
tmux set -g extended-keys on
```

已存在的 pane 可能要 `前缀键 + d` 分离后重新 `tmux attach`，或重开终端标签，才会重新协商终端能力。多行长文本也可以写到文件，在输入框用 `@文件路径` 引用，完全绕开终端粘贴。
