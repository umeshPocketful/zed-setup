# Zed Editor — Distraction-Free Setup

Personal config reference. Two files: `settings.json` and `keymap.json`.

---

## Theme & Visual

| Setting | Value | Effect |
|---|---|---|
| Theme | `Aura Dark` | Dark purple-toned base |
| Icon Theme | `Warm Charmed Icons` | File icons in project panel |
| UI Font | `.ZedMono` @ 18px | Monospace UI |
| Buffer Font | 16px, line height 2 | Comfortable reading |
| Cursor | Block, no blink | Vim-style |

### Theme Overrides (Aura Dark)
- Background unified to `#15141b` across tab bar, title bar, panels, status bar — no contrast seams
- Document highlight backgrounds cleared (`#00000000`) — no distracting selection halos
- Cursor color: `#bd9dff` (soft purple)
- Comments rendered in *italic*

---

## Distraction-Free Tweaks

Everything non-essential is hidden. Quick reference for what's off and where to re-enable:

### Hidden UI Elements
| What | Setting | Re-enable |
|---|---|---|
| Scrollbars | `scrollbar.show: "never"` | Change to `"auto"` |
| Indent guides | `indent_guides.enabled: false` | Flip to `true` |
| Inlay hints | `inlay_hints.enabled: false` | Flip to `true` |
| Inline code actions | `inline_code_actions: false` | Flip to `true` |
| Current line highlight | `current_line_highlight: "none"` | Try `"gutter"` or `"line"` |
| Breadcrumbs | `toolbar.breadcrumbs: false` | Flip to `true` |
| Search button | `search.button: false` | Flip to `true` |
| Diagnostics button | `diagnostics.button: false` | Flip to `true` |
| Status bar items | Various `false`/`"disabled"` under `status_bar` | Flip individually |
| Agent/AI button | `agent.button: false` | Flip to `true` |
| Collaboration panel | `collaboration_panel.button: false` | Flip to `true` |
| Branch status icon | `title_bar.show_branch_status_icon: false` | Flip to `true` |

### Still Visible
- **Git status in tabs** — `tabs.git_status: true`
- **Git status in project panel** — `project_panel.git_status: true`
- **Git inline blame** — `git.inline_blame.enabled: true`
- **Git gutter** — `git.git_gutter: "tracked_files"` (shows changed lines)
- **Git panel button** — `git_panel.button: true`
- **Outline panel git status** — `outline_panel.git_status: true`
- **Tab bar** — `tab_bar.show: true`, tab bar buttons visible
- **Project panel** — starts open, docked right, width 400px, button visible
- **Terminal button** — `terminal.button: true`
- **Diagnostics in panel** — `project_panel.show_diagnostics: "errors"` (errors only)
- **Fold controls** in gutter — `gutter.folds: true`

---

## Layout

```
Left                    Center (Editor)             Right
─────                   ───────────────             ─────
Outline Panel           Buffer                      Project Panel (400px)
(git status on)         soft wrap @ 80ch            Terminal (docked)
```

- `project_panel.dock: "right"` — file tree on the right
- `terminal.dock: "right"` — terminal on the right
- `outline_panel.dock: "left"` — symbols/outline on the left
- `soft_wrap: "editor_width"` with `preferred_line_length: 80`
- Autosave after **1000ms** of inactivity

---

## Keymap Reference

### Remapped Movement (Colemak-style HJKL)

> Standard Vim `hjkl` is remapped. New movement keys in normal/visual mode:

| Key | Action |
|---|---|
| `j` | ← Left |
| `k` | ↑ Up |
| `l` | ↓ Down |
| `;` | → Right |

This applies in `vim_mode == normal` and `vim_mode == visual`.

In menus (`!Editor` context):
| Key | Action |
|---|---|
| `k` | Select previous item |
| `l` | Select next item |
| `o` | Open file permanently |

---

### Insert Mode Escape

| Key | Action |
|---|---|
| `j j` | Exit insert → normal mode |
| `j k` | Exit insert → normal mode |

---

### Workspace Navigation (Pane Focus)

| Key | Context | Action |
|---|---|---|
| `ctrl-h` | Workspace | Focus left pane |
| `ctrl-k` | Workspace | Focus pane up |
| `ctrl-l` | Workspace | Focus pane down |
| `ctrl-u` | Workspace | Focus right pane |
| `ctrl-j` | Normal mode | Focus left pane |
| `ctrl-k` | Normal mode | Focus pane up |
| `ctrl-l` | Normal mode | Focus pane down |
| `ctrl-o` | Normal mode | Focus right pane |

---

### Terminal

| Key | Action |
|---|---|
| `` ctrl-` `` | New terminal |
| `ctrl-shift-`` ` | Toggle terminal panel |
| `ctrl-' ctrl-enter` | Toggle terminal panel (alt) |

> Note: `` ctrl-` `` and `ctrl-shift-`` ` have their defaults swapped from Zed's built-in.

---

### File & Search

| Key | Action |
|---|---|
| `shift shift` | File finder (fuzzy open) |
| `ctrl-\\` | Toggle project panel |
| `ctrl-shift-b` | Toggle left dock (full editor mode) |

---

### Editor Actions (Normal Mode — `space` leader)

| Key | Action |
|---|---|
| `space f` | Format file |
| `space i` | Organize imports |
| `space j` | Go to next diagnostic |
| `space '` | Go to previous diagnostic |
| `space p` | Command palette |
| `space e` | Focus project panel |
| `space \\` | Collapse all entries in panel |
| `space o` | Toggle outline panel |
| `space w` | Close current tab |
| `space q a` | Close all tabs |
| `space h` | Hover (type info / docs) |
| `space m` | Toggle preview tab |
| `space v` | Split right |
| `space s` | Split down |
| `space ;` | Toggle right dock |
| `space c l` | Toggle centered layout |

---

### Editor Actions (General)

| Key | Action |
|---|---|
| `ctrl-shift-/` | Show completions |
| `ctrl-shift-r` | Split pane right |
| `ctrl-shift-d` | Duplicate line down |
| `ctrl-]` | Fold |
| `ctrl-[` | Unfold lines |
| `ctrl-alt-]` | Fold all |
| `ctrl-alt-[` | Unfold all |

---

### Other

| Key | Action |
|---|---|
| `U` | Redo (normal mode) |
| `'` | Repeat find (normal mode) |
| `g n` | Select all matches |
| `alt-s` | Open settings file |
| `alt-k` | Open keymap file |
| `alt-shift-v` | Toggle Vim mode on/off |

---

## LSP & Language Features

- **TypeScript/JavaScript**: `vtsls` with auto-update imports on file move
- **Prettier**: allowed (runs on format)
- **LSP tasks**: enabled
- **Diagnostics**: LSP pull diagnostics on, errors shown in project panel
- **Completions**: show on input, no documentation popup
- **Hover popover**: enabled

---

## Quick Tweaks Cheatsheet

**Hide git status in file tree:**
```json
"project_panel": { "git_status": false }
"tabs": { "git_status": false }
```

**Show scrollbar:**
```json
"scrollbar": { "show": "auto" }
```

**Switch theme:**
```json
"theme": { "dark": "One Dark Pro" }
```

**Disable vim mode:**
```json
"vim_mode": false
```
Or press `alt-shift-v` to toggle without editing config.

**Change terminal position:**
```json
"terminal": { "dock": "bottom" }
```
