# cmux CLI Reference

## Global Options

| Flag | Description |
|------|-------------|
| `--socket PATH` | Override Unix socket path (default: `/tmp/cmux.sock`) |
| `--window WINDOW` | Target window |
| `--password PASSWORD` | Socket auth password |
| `--json` | JSON output |
| `--id-format refs\|uuids\|both` | Output format for IDs (default: refs) |

## Environment Variables

| Variable | Description |
|----------|-------------|
| `CMUX_WORKSPACE_ID` | Auto-set in cmux terminals. Default `--workspace` for all commands. |
| `CMUX_TAB_ID` | Optional alias for `tab-action`/`rename-tab` default `--tab`. |
| `CMUX_SURFACE_ID` | Auto-set in cmux terminals. Default `--surface`. |
| `CMUX_SOCKET_PATH` | Override default socket path (`/tmp/cmux.sock`). |
| `CMUX_SOCKET_PASSWORD` | Socket auth password (lower priority than `--password`). |

## ID Formats

Most commands accept UUIDs, short refs, or indexes:
- Short refs: `window:1/workspace:2/pane:3/surface:4`
- `tab-action` also accepts `tab:<n>` in addition to `surface:<n>`

## Commands by Category

### Connection & Info

- `ping` — Check socket connectivity.
- `version` — Print cmux version.
- `capabilities` — List supported features.
- `identify [--workspace] [--surface] [--no-caller]` — Identify the current workspace/surface context.
- `help` — Print help.

### Windows

- `list-windows` — List all windows.
- `current-window` — Get the focused window.
- `new-window` — Create a new window.
- `focus-window --window <id>` — Focus a window.
- `close-window --window <id>` — Close a window.
- `rename-window [--workspace] <title>` — Rename a window.
- `next-window` / `previous-window` / `last-window` — Navigate windows.
- `find-window [--content] [--select] <query>` — Search windows.

### Workspaces

- `list-workspaces` — List all workspaces.
- `current-workspace` — Get the active workspace.
- `new-workspace [--command <text>]` — Create a workspace, optionally running a command.
- `select-workspace --workspace <id|ref>` — Switch to a workspace.
- `close-workspace --workspace <id|ref>` — Close a workspace.
- `rename-workspace [--workspace] <title>` — Rename a workspace.
- `workspace-action --action <name> [--workspace] [--title]` — Run a named workspace action.
- `move-workspace-to-window --workspace <id|ref> --window <id|ref>` — Move workspace to another window.
- `reorder-workspace --workspace <id|ref|index> (--index <n> | --before <id> | --after <id>) [--window]` — Reorder workspace position.

### Panes

- `list-panes [--workspace]` — List panes in a workspace.
- `list-pane-surfaces [--workspace] [--pane]` — List surfaces (tabs) within a pane.
- `focus-pane --pane <id|ref> [--workspace]` — Focus a pane.
- `new-pane [--type terminal|browser] [--direction left|right|up|down] [--workspace] [--url]` — Create a pane.
- `resize-pane --pane <id|ref> [--workspace] (-L|-R|-U|-D) [--amount <n>]` — Resize a pane.
- `swap-pane --pane <id|ref> --target-pane <id|ref> [--workspace]` — Swap two panes.
- `break-pane [--workspace] [--pane] [--surface] [--no-focus]` — Break pane into its own workspace.
- `join-pane --target-pane <id|ref> [--workspace] [--pane] [--surface] [--no-focus]` — Join pane into another.
- `last-pane [--workspace]` — Switch to the last active pane.

### Surfaces (Tabs within Panes)

- `new-surface [--type terminal|browser] [--pane] [--workspace] [--url]` — Create a surface.
- `close-surface [--surface] [--workspace]` — Close a surface.
- `move-surface --surface <id|ref|index> [--pane] [--workspace] [--window] [--before] [--after] [--index] [--focus]` — Move a surface.
- `reorder-surface --surface <id|ref|index> (--index <n> | --before <id> | --after <id>)` — Reorder surface.
- `drag-surface-to-split --surface <id|ref> <left|right|up|down>` — Drag surface to create a split.
- `refresh-surfaces` — Refresh all surfaces.
- `surface-health [--workspace]` — Check surface health.
- `trigger-flash [--workspace] [--surface]` — Trigger visual flash on a surface.

### Tabs

- `tab-action --action <name> [--tab] [--surface] [--workspace] [--title] [--url]` — Run a tab action.
- `rename-tab [--workspace] [--tab] [--surface] <title>` — Rename a tab.

### Splits

- `new-split <left|right|up|down> [--workspace] [--surface] [--panel]` — Create a split.

### Panels

- `list-panels [--workspace]` — List panels.
- `focus-panel --panel <id|ref> [--workspace]` — Focus a panel.

### Terminal I/O

- `read-screen [--workspace] [--surface] [--scrollback] [--lines <n>]` — Read terminal screen content.
- `send [--workspace] [--surface] <text>` — Send text to a terminal.
- `send-key [--workspace] [--surface] <key>` — Send a keypress.
- `send-panel --panel <id|ref> [--workspace] <text>` — Send text to a panel.
- `send-key-panel --panel <id|ref> [--workspace] <key>` — Send keypress to a panel.
- `capture-pane [--workspace] [--surface] [--scrollback] [--lines <n>]` — Alias for `read-screen`.
- `clear-history [--workspace] [--surface]` — Clear scrollback.
- `pipe-pane --command <shell-command> [--workspace] [--surface]` — Pipe pane output to a shell command.
- `respawn-pane [--workspace] [--surface] [--command <cmd>]` — Restart a pane.

### Copy/Paste Buffers

- `set-buffer [--name <name>] <text>` — Set buffer content.
- `list-buffers` — List all buffers.
- `paste-buffer [--name <name>] [--workspace] [--surface]` — Paste buffer to terminal.

### Notifications

- `notify --title <text> [--subtitle] [--body] [--workspace] [--surface]` — Send a notification.
- `list-notifications` — List notifications.
- `clear-notifications` — Clear notifications.

### Sidebar Metadata

- `set-status <key> <value> [--icon <name>] [--color <#hex>] [--workspace]` — Set sidebar status.
- `clear-status <key> [--workspace]` — Clear a status key.
- `list-status [--workspace]` — List all status entries.
- `set-progress <0.0-1.0> [--label <text>] [--workspace]` — Set progress bar.
- `clear-progress [--workspace]` — Clear progress bar.
- `log [--level] [--source] [--workspace] [--] <message>` — Log a sidebar message.
- `clear-log [--workspace]` — Clear log.
- `list-log [--limit <n>] [--workspace]` — List log entries.
- `sidebar-state [--workspace]` — Get sidebar state.

### Hooks & Keys

- `set-hook [--list] [--unset <event>] | <event> <command>` — Manage hooks.
- `bind-key` / `unbind-key` — Manage key bindings.
- `copy-mode` — Enter copy mode.

### Signals

- `wait-for [-S|--signal] <name> [--timeout <seconds>]` — Wait for or send a named signal.

### App Focus

- `set-app-focus <active|inactive|clear>` — Set app focus state.
- `simulate-app-active` — Simulate app becoming active.

### Display

- `display-message [-p|--print] <text>` — Display or print a message.
- `popup` — Show a popup.

### Claude Integration

- `claude-hook <session-start|stop|notification> [--workspace] [--surface]` — Trigger Claude lifecycle hooks.

### Browser Automation

All browser commands use `cmux browser [--surface <id>] <subcommand>`.

#### Navigation
- `browser open [url]` — Open browser split in caller's workspace.
- `browser open-split [url]` — Open browser in a new split.
- `browser goto|navigate <url> [--snapshot-after]` — Navigate to URL.
- `browser back|forward|reload [--snapshot-after]` — Navigate history.

#### Page Info
- `browser url|get-url` — Get current URL.
- `browser get <url|title|text|html|value|attr|count|box|styles> [...]` — Get page properties.
- `browser snapshot [--interactive|-i] [--cursor] [--compact] [--max-depth <n>] [--selector <css>]` — Take accessibility snapshot.
- `browser is <visible|enabled|checked> <selector>` — Check element state.

#### Interaction
- `browser click|dblclick|hover|focus|check|uncheck|scroll-into-view <selector> [--snapshot-after]` — Interact with elements.
- `browser type <selector> <text> [--snapshot-after]` — Type into element.
- `browser fill <selector> [text] [--snapshot-after]` — Fill input (empty text clears).
- `browser press|keydown|keyup <key> [--snapshot-after]` — Keyboard events.
- `browser select <selector> <value> [--snapshot-after]` — Select dropdown value.
- `browser scroll [--selector <css>] [--dx <n>] [--dy <n>] [--snapshot-after]` — Scroll.
- `browser find <role|text|label|placeholder|alt|title|testid|first|last|nth> ...` — Find elements.
- `browser highlight <selector>` — Highlight an element.

#### Waiting
- `browser wait [--selector <css>] [--text <text>] [--url-contains <text>] [--load-state <interactive|complete>] [--function <js>] [--timeout-ms <ms>]` — Wait for conditions.

#### JavaScript & Styles
- `browser eval <script>` — Execute JavaScript.
- `browser addinitscript <script>` — Add init script.
- `browser addscript <script>` — Add script.
- `browser addstyle <css>` — Add stylesheet.

#### Frames & Dialogs
- `browser frame <selector|main>` — Switch frame.
- `browser dialog <accept|dismiss> [text]` — Handle dialogs.

#### Storage & Cookies
- `browser cookies <get|set|clear> [...]` — Manage cookies.
- `browser storage <local|session> <get|set|clear> [...]` — Manage storage.

#### Tabs
- `browser tab <new|list|switch|close|<index>> [...]` — Manage browser tabs.

#### Console & Errors
- `browser console <list|clear>` — View/clear console.
- `browser errors <list|clear>` — View/clear errors.

#### Downloads
- `browser download [wait] [--path <path>] [--timeout-ms <ms>]` — Handle downloads.

#### Advanced
- `browser viewport <width> <height>` — Set viewport size.
- `browser geolocation|geo <lat> <lon>` — Set geolocation.
- `browser offline <true|false>` — Toggle offline mode.
- `browser trace <start|stop> [path]` — Trace.
- `browser network <route|unroute|requests> [...]` — Network interception.
- `browser screencast <start|stop>` — Screencast.
- `browser input <mouse|keyboard|touch>` — Input simulation.
- `browser state <save|load> <path>` — Save/load browser state.
- `browser identify [--surface]` — Identify browser surface.
