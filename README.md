# cmux-skill

A portable agent skill that teaches agents how to control the `cmux` terminal multiplexer through its Unix-socket CLI.

## What it provides

- `cmux/SKILL.md` — the skill entry point with usage guidance and common workflows.
- `cmux/references/cli-reference.md` — detailed command reference for windows, workspaces, panes, surfaces, tabs, browser automation, terminal I/O, notifications, and status/progress commands.

## Purpose

Agents can use this skill when they need to inspect terminal output, send commands or keystrokes, manage splits and workspaces, drive browser surfaces, update sidebar status, or coordinate multi-pane development workflows in a cmux session.

## Rough stack

- Agent skill format (`SKILL.md` plus references)
- `cmux` CLI over a Unix socket, defaulting to `/tmp/cmux.sock`
- Optional JSON output for scripted parsing

## Getting started

Install or expose this skill through the agent's skill-loading mechanism, then invoke it when working inside a cmux environment. The core CLI pattern is:

```bash
cmux [--json] <command> [options]
```

Inside cmux terminals, `CMUX_WORKSPACE_ID` and `CMUX_SURFACE_ID` are usually set automatically, so commands such as `cmux read-screen` and `cmux send "npm test\n"` target the current surface by default.
