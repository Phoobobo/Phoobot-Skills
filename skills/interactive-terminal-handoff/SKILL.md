---
name: interactive-terminal-handoff
description: 在当前 Codex 对话所在窗格旁分屏，替用户输入需要手动交互的终端命令，待用户操作完成后回收本次分屏。
---

# 交互终端交接

## 1. 确认需要用户操作

只用在需要用户亲自操作的命令，例如登录、二次验证或交互确认。Agent 输入已获授权的命令，用户完成余下步骤。

## 2. 识别自己的终端

从当前对话的启动、恢复记录或宿主元数据，确认呈现该对话的活跃 TUI 及其所属终端。Herdr CLI 使用 `HERDR_ENV=1` 和 `HERDR_PANE_ID`，桌面 Herdr App + hc 使用 `HC_TERMINAL_ID` 和已绑定的 Core，Rex 使用 `REX_SESSION` 和 `REX_BLOCK`。核对同一线程关联，后台进程继承的变量和前台焦点仅是线索。无法验证时报告原因并暂停分屏。

## 3. 找到自己的窗格和标签页

按第 2 步验证的宿主执行一组。命令不匹配时查对应 CLI 的 `--help`。

**Herdr CLI**

```sh
info=$(herdr pane get "${HERDR_PANE_ID:?}")
parent=$(printf '%s\n' "$info" | jq -er '.result.pane.pane_id')
tab=$(printf '%s\n' "$info" | jq -er '.result.pane.tab_id')
```

**Herdr App + hc**

使用该对话已确认的 Core 和 App 窗口（包括其 `HC_SESSION` 和 `HERDR_APP_HOME`，如有）。按准确的 t-ID 和机器匹配 App 的 p-ID，要求唯一结果。

```sh
hc_socket=${HC_TERMINAL_SOCKET:-${HC_SOCKET:-}}
terminal=$(HC_SOCKET="$hc_socket" hc get --json "${HC_TERMINAL_ID:?}" |
  jq -er --arg t "$HC_TERMINAL_ID" 'select(.address == $t and .state == "live") | .address')
machine=
case "$terminal" in */*) machine=${terminal%/*} ;; esac
info=$(herdr-app ls | jq -ce --arg t "$terminal" --arg m "$machine" '
  [.spaces[] | select((.machine // "") == $m) |
   .tabs[] as $tab | $tab.terminals[] |
   select(.terminal == $t and (.pane | type == "string")) |
   {pane, tab: $tab.id}] | select(length == 1) | .[0]')
parent=$(printf '%s\n' "$info" | jq -er '.pane | select(length > 0)')
tab=$(printf '%s\n' "$info" | jq -er '.tab | select(length > 0)')
```

**Rex**

用第 2 步核实的完整 block ID。下面假设已确认 `REX_BLOCK` 属于当前对话；若对话宿主返回了不同的 ID，直接将第一行右侧换成那个完整 ID。

```sh
parent=${REX_BLOCK:?}
info=$(rex --autostart=false block inspect -s "$parent" "$parent" --json)
session=$(printf '%s\n' "$info" | jq -er '.session_id')
tab=$(printf '%s\n' "$info" | jq -er '.block.window_id')
```

## 4. 在原标签页分屏

找到并核实 `parent` 和 `tab` 后执行对应命令。确认新窗格紧邻原窗格。在当前对话中记下宿主、原标签页、原窗格和新窗格的 ID，供交接完成后回收。

**Herdr CLI**

```sh
child=$(herdr pane split "$parent" --direction right --cwd "$PWD" --no-focus |
  jq -er '.result.pane.pane_id')
child_shell_pid=$(herdr pane process-info --pane "$child" |
  jq -er '.result.process_info.shell_pid | numbers | select(. > 0 and . == floor)') || exit 1
herdr pane neighbor --pane "$parent" --direction right |
  jq -e --arg child "$child" --arg tab "$tab" '.result.neighbor | .neighbor_pane_id == $child and .layout.tab_id == $tab'
```

**Herdr App + hc**

```sh
split=$(herdr-app do pane.split --pane "$parent" --direction right)
child=$(printf '%s\n' "$split" | jq -er '.pane')
child_terminal=$(printf '%s\n' "$split" | jq -er '.terminal')
```

**Rex**

```sh
child=$(rex --autostart=false split -s "$session" -w "$tab" -b "$parent" \
  --split=right --focus=false --json | jq -er '.block_ids[0]')
rex --autostart=false session inspect "$session" --json |
  jq -e --arg t "$tab" --arg p "$parent" --arg c "$child" '
    .windows[] | select(.window_id==$t) | .layers[].layout | .. | objects |
    select(.split?.direction=="horizontal") |
    select(.split.before.block_id==$p and .split.after.block_id==$c) | true'
```

## 5. 输入命令并确认状态

把已按目标 shell 引用的命令放入 `command`，只发送到刚创建的窗格。若当前工作区要求通过指定工具访问 hc，遵守该入口。

**Herdr CLI**

```sh
herdr pane run "$child" "$command"
```

**Herdr App + hc**

发送给 shell 时清除调用方终端 ID，避免 Core 给命令加上发件人标记。保留本次连接的 socket。

```sh
env -u HC_TERMINAL_ID HC_SOCKET="$hc_socket" hc send "$child_terminal" -- "$command"
```

**Rex**

```sh
rex --autostart=false send -s "$session" -w "$tab" -b "$child" -- "$command" &&
  rex --autostart=false send-key -s "$session" -w "$tab" -b "$child" enter
```

核实新窗格的前台程序，只取名称和状态，例如 `herdr pane process-info --pane "$child" | jq '.result.process_info.foreground_processes | map(.name)'`、`HC_SOCKET="$hc_socket" hc get --json "$child_terminal" | jq '{state,foreground:.foreground.name}'` 或 `rex --autostart=false block call -s "$session" -w "$tab" -b "$child" process | jq '.foreground.name'`。若只能确认程序已启动，就告诉用户按窗格提示操作。验证码和口令留在用户自己的终端或浏览器。

## 6. 回原对话告知用户

说明在哪个方向的分屏、需要完成哪一步，以及完成后如何通知你。

## 7. 用户完成后回收分屏

用户告知完成，或命令已明确成功退出后，立即回查第 4 步记录的窗格。确认交接结果，且前台已退出或回到原 shell，然后按宿主关闭该窗格。用户已自行关闭时，直接继续原任务。身份无法核实、命令尚未结束或窗格已被用作其他工作时，保留窗格。

**Herdr CLI** 的窗格编号可能重排，用创建时记下的正整数 shell PID 和原标签页复核。创建后或回收时取不到有效 PID，就保留新窗格并说明原因。

```sh
[ "${child:?}" != "${parent:?}" ] &&
  herdr pane get "$child" | jq -e --arg t "$tab" '.result.pane.tab_id == $t' >/dev/null &&
  herdr pane process-info --pane "$child" |
  jq -e --arg pid "${child_shell_pid:?}" '.result.process_info.shell_pid | numbers | select(. > 0 and . == floor) | tostring == $pid' >/dev/null &&
  herdr pane close "$child"
```

**Herdr App + hc** 核对同一窗口、机器、标签页和终端，再关闭对应的 App 窗格。

```sh
[ "${child:?}" != "${parent:?}" ] &&
  herdr-app ls | jq -e --arg m "$machine" --arg tab "$tab" --arg p "$child" --arg t "${child_terminal:?}" '
  any(.spaces[] | select((.machine // "") == $m) | .tabs[] | select(.id == $tab) |
      .terminals[]; .pane == $p and .terminal == $t)' >/dev/null &&
  herdr-app do pane.close --pane "$child"
```

**Rex** 用完整的 session、window 和 block ID 关闭本次分出的 block。

```sh
[ "${child:?}" != "${parent:?}" ] &&
  rex --autostart=false block close -s "${session:?}" -w "${tab:?}" "$child"
```

关闭后核实原窗格仍在原标签页、本次临时窗格已消失，然后回到原任务。只回收本次分屏。
