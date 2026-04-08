# claude-in-color

> Terminal.app tab color as a Claude Code status indicator — see at a glance whether Claude is thinking, done, or blocked.

A single shell script that changes your macOS Terminal.app tab background color from any subprocess — including tools like Copilot CLI that allocate their own PTY and break naive `tty` lookups.

```
black  → idle / default
blue   → Claude is working
green  → success / done
orange → needs attention
red    → error / blocked
purple → custom state
```

---

## The Problem It Solves

When Claude Code (or any CLI agent) runs a long task, your Terminal tab looks identical whether it's thinking hard or waiting for you. `claude-in-color` fixes that by letting Claude set the tab color as part of its workflow — so you can glance at your Dock or Mission Control and immediately know the state.

The tricky part: tools like Copilot CLI and Claude Code spin up their own PTY (pseudo-terminal). A naive `tty` call returns the *tool's* TTY, not the Terminal.app tab you opened. This script walks the process tree, collects all TTYs seen, and uses AppleScript to identify which one actually belongs to a visible Terminal tab.

---

## Usage

```bash
# Basic
term-color.sh black
term-color.sh blue
term-color.sh green
term-color.sh orange
term-color.sh red
term-color.sh purple
term-color.sh reset     # same as black
```

### With Claude Code Hooks

Add to your Claude Code `settings.json` to color the tab automatically:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "",
        "hooks": [{ "type": "command", "command": "/path/to/term-color.sh blue" }]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "",
        "hooks": [{ "type": "command", "command": "/path/to/term-color.sh black" }]
      }
    ],
    "Stop": [
      {
        "matcher": "",
        "hooks": [{ "type": "command", "command": "/path/to/term-color.sh green" }]
      }
    ]
  }
}
```

---

## How It Works

```mermaid
flowchart TD
    A["term-color.sh COLOR"] --> B["Walk process tree\nup to 20 levels"]
    B --> C["Collect unique TTY devices\nfrom each PID"]
    C --> D{How many TTYs?}
    D -- "1 TTY" --> E["Use it directly\n(fast path)"]
    D -- "multiple TTYs" --> F["osascript: ask Terminal.app\nwhich TTYs are real tabs"]
    F --> G["Match against\nknown Terminal tabs"]
    E --> H["osascript: set background color\nof matching tab"]
    G --> H
```

The color values are 16-bit RGB (0–65535) as expected by AppleScript's Terminal dictionary.

---

## Installation

```bash
git clone https://github.com/wmarkus/claude-in-color
chmod +x claude-in-color/term-color.sh

# Optional: put it on your PATH
ln -s "$(pwd)/claude-in-color/term-color.sh" /usr/local/bin/term-color
```

**Requirements:** macOS, Terminal.app (not iTerm2 — AppleScript API differs).

---

## Architecture

See [ARCHITECTURE.md](ARCHITECTURE.md).
