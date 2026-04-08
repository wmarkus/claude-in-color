# claude-in-color — Architecture

## Overview

A single 100-line bash script (`term-color.sh`) that sets the background color of the current macOS Terminal.app tab. The interesting architectural challenge is TTY resolution: when run as a subprocess of a tool that allocates its own PTY (like Claude Code or Copilot CLI), the standard `tty` command returns the wrong device.

---

## The TTY Problem

```mermaid
flowchart LR
    subgraph Terminal ["Terminal.app"]
        TAB["Tab\n/dev/ttys003"]
    end

    subgraph Shell ["Login shell (bash/zsh)"]
        SH["PID 1234\ntty = /dev/ttys003"]
    end

    subgraph Tool ["Claude Code / Copilot CLI"]
        TOOL["PID 5678\nallocates own PTY"]
        HOOK["Hook subprocess\nPID 9012\ntty = /dev/ttys007 ← WRONG"]
    end

    TAB --> SH --> Tool
    TOOL --> HOOK
```

A naive `tty` call in the hook subprocess returns `/dev/ttys007` — the tool's PTY — not `/dev/ttys003`, which is the tab we need to color.

---

## Solution: Process Tree Walk

```mermaid
flowchart TD
    A["Start at $$\n(current PID)"] --> B["Get tty via ps"]
    B --> C["Add to SEEN_TTYS if valid"]
    C --> D["Get parent PID via ps -o ppid="]
    D --> E{PID = 0 or 1?}
    E -- No --> A
    E -- Yes --> F["Done collecting"]

    F --> G{Count of SEEN_TTYS}
    G -- "= 1" --> H["Use directly\n(fast path — no osascript needed)"]
    G -- "> 1" --> I["osascript: get all tab TTYs\nfrom Terminal.app windows"]
    I --> J["Find intersection:\nSEEN_TTYS ∩ Terminal_tab_TTYs"]
    J --> K["Use matched TTY"]

    H --> L["osascript: set background color\nof tab with matching TTY"]
    K --> L
```

The walk goes up at most 20 levels (sufficient for any realistic subprocess depth) and deduplicates TTY devices as it goes.

---

## Color Encoding

Terminal.app's AppleScript dictionary expects 16-bit RGB values (0–65535):

| Name | R | G | B | Hex equivalent |
|------|---|---|---|----------------|
| black / reset | 2570 | 2570 | 2570 | ~#0A0A0A |
| blue | 3341 | 15163 | 26214 | ~#0D3B66 |
| green | 6939 | 24158 | 8224 | ~#1B5E20 |
| red | 39835 | 0 | 8995 | ~#9B0023 |
| orange | 65535 | 28013 | 0 | #FF6D00 |
| purple | 15677 | 0 | 26214 | ~#3D0066 |

---

## AppleScript Integration

Two AppleScript calls are made at most per invocation:

1. **Tab discovery** (only when multiple TTYs found): iterates all Terminal windows and tabs, returns their TTY paths.
2. **Color set**: iterates windows/tabs again, sets `background color` on the matching tab.

Both are fire-and-forget with `2>/dev/null` suppression — a failure to color the tab is not a fatal error.

---

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Runtime | bash |
| Process introspection | `ps -p PID -o tty=` / `ps -p PID -o ppid=` |
| Terminal control | AppleScript via `osascript` |
| Color space | 16-bit RGB (Terminal.app AppleScript API) |
| Platform | macOS, Terminal.app only |

---

## Limitations

- **Terminal.app only** — iTerm2 uses a different AppleScript dictionary (`background_color` property differs).
- **No SSH session support** — remote TTYs won't match local Terminal tabs.
- **One tab colored at a time** — if multiple tabs share a process ancestry (unlikely but possible), the last match wins.
- **osascript latency** — the multi-TTY path adds ~50ms for the AppleScript round-trip. The single-TTY fast path avoids this entirely.
