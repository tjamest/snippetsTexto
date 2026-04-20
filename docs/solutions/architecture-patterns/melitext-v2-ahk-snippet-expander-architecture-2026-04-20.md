---
title: MeliText v2 — System-wide Snippet Expander Architecture with AutoHotkey v2
date: 2026-04-20
category: docs/solutions/architecture-patterns/
module: melitext-v2
problem_type: architecture_pattern
component: tooling
severity: high
applies_when:
  - Designing a system-wide text automation tool on Windows
  - Migrating a browser-only feature to OS-level scope
  - Evaluating AutoHotkey v2 as a scripting backbone for desktop utilities
  - Storing user-defined content in portable flat-file formats instead of browser storage
tags: [autohotkey, snippet-expansion, windows-desktop, json-storage, global-hotkeys, melitext, tooling-decision]
---

# MeliText v2 — System-wide Snippet Expander Architecture with AutoHotkey v2

## Context

MeliText v1 was a single-file browser-based rich text editor (`MeliText.html`) with snippet expansion scoped entirely to that HTML page. The trigger mechanism (`/atalho` + Tab, inspired by Text Blaze) worked well inside the editor, but snippets were stored in browser `localStorage` — inaccessible from any tool outside the browser, and cleared when browser data is wiped.

The user needed snippet expansion to work system-wide on Windows — in VS Code, Notepad, Chrome/Edge, and any other application — without requiring technical knowledge to manage. This constraint made the entire v1 architecture obsolete: no browser-based solution can intercept keystrokes in an external application.

The full pivot to AutoHotkey v2 was decided in a single brainstorm session on 2026-04-20, documented in `docs/brainstorms/melitext-v2-requirements.md`.

## Guidance

Build MeliText v2 as a single AutoHotkey v2 script with the following architecture:

**Runtime:** A single `.ahk` file runs silently in the background as a Windows system tray process. No visible window on startup. The script monitors all keystrokes globally and intercepts trigger sequences regardless of which application is in focus.

**Trigger mechanism:** `/shortcut` + Tab — consistent with v1 behavior (session history). The AHK script detects the typed trigger string followed by Tab in any active window, deletes the trigger text, and types the expanded content in its place. The Tab-confirmation step prevents accidental expansions.

**Storage:** Snippets are persisted in a `snippets.json` file in the same directory as the `.ahk` script. AHK v2 provides native JSON parsing — no external libraries needed. Both the AHK expansion engine and the management GUI read and write the same file.

**GUI:** A native AHK GUI opens from the system tray icon or a global shortcut. It must allow: add snippet (shortcut key + expanded text), list all snippets, remove snippets, and a Save action that writes the updated JSON and triggers an immediate snippet reload in the running AHK process.

**Distribution:** A single `.ahk` file plus `snippets.json`. Optional auto-start via Windows Startup folder shortcut.

## Why This Matters

The core constraint is that snippet expansion must cross application boundaries — something no browser-based solution can achieve. Alternatives evaluated:

| Option | Decision | Reason |
|---|---|---|
| Browser extension | Rejected | Browser-only — same limitation as v1 |
| Python daemon | Rejected | Runtime dependency, install friction for non-technical users |
| Electron/Tauri | Rejected | Heavy install footprint, overkill for text substitution |
| AHK v1 | Rejected | No native JSON support |
| **AHK v2** | **Chosen** | Native JSON, native GUI, no extra runtime, global keyboard hook |
| `localStorage` | Rejected | Browser-only, AHK cannot read it |
| **`snippets.json`** | **Chosen** | Readable by both AHK and GUI, portable, inspectable |

Keeping storage as a plain JSON file means the data is portable: the user can copy, back up, or move the folder without a separate installer or migration step.

## When to Apply

- The user needs input automation that works across all Windows applications, not just one.
- The target users are non-developers who cannot be expected to install runtimes, run terminal commands, or edit config files manually.
- The deliverable must be self-contained — a folder they can copy or move without a dependency step.
- The trigger behavior must be unambiguous and deliberate (confirmation keystroke required before expansion fires).

## Examples

**Before (v1 — browser-scoped):**
```
User types /greeting + Tab inside MeliText.html in Chrome.
→ Expansion happens only inside that editor.
→ Snippets stored in browser localStorage — lost on browser data wipe, inaccessible from any other app.
```

**After (v2 — system-wide):**
```
User types /greeting + Tab in VS Code, Notepad, Chrome, or any Windows app.
→ AHK script intercepts, deletes trigger string, types expanded text into the active application.
→ Snippets stored in snippets.json — portable, inspectable, backed up with the project.
```

**Session history — what didn't work:**
- `localStorage` as snippet store: browser-scoped, AHK cannot read it. Dead end for system-wide use. (session history)
- `contenteditable` + `keydown` listener: only fires while the user is inside the HTML editor. Cannot expand in VS Code or Notepad. (session history)
- Dynamic variables (`{data}`, `{cursor}`) were stubbed in v1 but never implemented — explicitly deferred to v3+. (session history)

## Known Gaps (requirements review, 2026-04-20)

The requirements document was reviewed and identified 22 findings not yet resolved. Critical items before implementation:

1. **Hot reload mechanism** — R6/R10 require reloading snippets without restarting AHK. Options: `Reload` (simple, briefly drops tray icon) vs. in-process `Hotstring()` teardown + re-register. Not yet decided.

2. **AHK install burden** — The "no technical knowledge required" success criterion conflicts with requiring a manual AHK v2 installation. Evaluate compiling to `.exe` via Ahk2Exe to eliminate the runtime dependency.

3. **JSON write safety** — Concurrent access (GUI writing, AHK reading on reload) can corrupt `snippets.json`. Requires: write to temp file → atomic NTFS rename; AHK to retain last valid state on parse error.

4. **GUI interaction states** — Empty state, delete confirmation, save feedback, and input validation rules (duplicate shortcuts, character restrictions) are not specified.

5. **Privileged window limitation** — AHK at user privilege cannot inject keystrokes into elevated processes (Task Manager, admin apps). Must document as known limitation or mitigate via Task Scheduler elevated launch.

6. **Multiline/special-char bodies** — AHK's `Send` interprets `{` and `}` as special keys. Snippet bodies with braces or newlines require `SendText` to avoid misinterpretation.

See `docs/brainstorms/melitext-v2-requirements.md` for the full requirements and open questions.

## Related

- Requirements document: `docs/brainstorms/melitext-v2-requirements.md`
- MeliText v1 source: `MeliText.html` (single-file browser editor — reference implementation for trigger UX)
