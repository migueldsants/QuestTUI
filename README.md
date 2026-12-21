<div align="center">

# ◆ QuestTUI

**Your everyday to-do list, written like a quest log.**

A terminal task manager inspired by 16-bit adventure games: split tasks into steps,
track the one that matters, and get a small celebration every time you finish something.

[![Go](https://img.shields.io/badge/Go-1.27-00ADD8?logo=go&logoColor=white)](https://go.dev)
[![Bubble Tea](https://img.shields.io/badge/built%20with-Bubble%20Tea-ff5fa2)](https://github.com/charmbracelet/bubbletea)
[![License: MIT](https://img.shields.io/badge/license-MIT-f8d038)](LICENSE)
![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20WSL-58c848)

<img src="docs/images/hero.gif" alt="QuestTUI: completing the steps of a quest" width="900">

</div>

---

## Contents

- [Features](#features)
- [A tour](#a-tour)
- [Installation](#installation)
- [Getting started](#getting-started)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Command line](#command-line)
- [Configuration](#configuration)
- [Recording the demos](#recording-the-demos)

## Features

| | |
|---|---|
| **Quests with steps** | Main quests and side quests, broken into steps. `space` completes the current objective and moves on to the next one, like a real quest log. |
| **Due dates in plain words** | `today`, `tomorrow 14h`, `friday`, `+3d`, `20/11 14:00`. Overdue quests turn red. |
| **Calendar** | Press `w` for the month at a glance: every deadline marked on its day, overdue ones in red. Pick a day to see its quests, jump to one, create a new quest already due that day, or write a note for the day in the same markdown editor (vim mode and `$EDITOR` included). |
| **Priority and manual order** | Push urgent quests to the top and reorder the rest with `shift ↑ ↓`. |
| **Tracked quest** | Pin the quest you are working on; it gets the spotlight everywhere. |
| **Vigil mode** | A screensaver-like clock that shows what is left to do, with a focus timer. |
| **Markdown notes** | A built-in editor with live preview, formatting shortcuts, list continuation, a vim mode, and an escape hatch to your real `$EDITOR`. |
| **Achievements** | Streaks, best days, weekly charts and medals, all from your own history. |
| **Reminders** | Native notifications on Windows (through WSL) or Linux, even with the journal closed. |
| **Made to look good** | Fourteen themes for dark and light terminals, Nerd Font icons, animated borders, particles, fireworks, optional sound effects. |
| **Two languages** | English and Portuguese, switchable at any time with `^L`. |

## A tour

### The journal

Quests on the left, with the ones you finished today kept at the bottom; the selected quest on the right: its steps,
the current objective, its due date and your notes.

<img src="docs/images/journal.png" alt="The journal" width="900">

### Every action has its own effect

Creating a quest, tracking it, abandoning it: each one gets its own banner and particles.

<img src="docs/images/celebrations.gif" alt="New quest, tracked quest and abandoned quest animations" width="900">

### Clear the board, get fireworks

Finish the last pending quest and the whole screen celebrates.

<img src="docs/images/finale.gif" alt="Fireworks after completing every quest" width="900">

### Vigil mode

Press `z`, or just leave the journal idle. A big clock, the date, the tracked quest with its progress,
everything still left to do, a running focus timer, and a sky that slowly drifts (watch for shooting stars).

<img src="docs/images/vigil.gif" alt="Vigil mode with the clock and the focus timer" width="900">

### Notes with a real editor

Press `o` to write notes in markdown. The preview updates as you type, lists and checkboxes continue on
`enter`, and `alt` shortcuts handle formatting. Prefer vim? Press `^T` for a built-in vim mode, or `^E`
to open the note in your own editor.

<img src="docs/images/notes.gif" alt="The markdown notes editor with live preview and vim mode" width="900">

### Calendar

Press `w` for the month at a glance. Every deadline sits on its day (red when it is late), and the side
panel lists the selected day's quests. `enter` jumps to one in the journal, `n` creates a quest already due
that day, and `o` writes a note for the day in the same markdown editor.

<img src="docs/images/calendar.gif" alt="The calendar with deadlines and a note for the day" width="900">

### Themes

Pick one with `t`, or [make your own](#custom-themes).

**For dark terminals:** `heroi`, `reino`, `sombrio`, `masmorra` and `cristal`.

<img src="docs/images/themes.gif" alt="Switching between the dark themes" width="900">

**Inspired by the 16-bit console** (also dark): `controle` (the four colored buttons), `lavanda`
(the gray console with purple buttons), `cartucho` (gray cartridge, red label, gold contacts) and
`modo7` (Mode 7 sunset skies).

<img src="docs/images/themes-retro.gif" alt="Switching between the themes inspired by the 16-bit console" width="900">

**For light terminals:** `alvorada`, `pergaminho` and `nuvem`. The notes and the markdown preview
switch to a light style with them.

<img src="docs/images/themes-light.gif" alt="Switching between the light themes" width="900">

`torra` follows Omarchy's Ristretto theme: dark coffee, coral, yellow and lilac.

`mono` uses your terminal's own colors and works on any background.

### Achievements

<img src="docs/images/achievements.png" alt="The achievements screen" width="900">

<details>
<summary><b>More screenshots</b></summary>

<br>

**Editing a quest**

<img src="docs/images/form.png" alt="The quest form" width="900">

**Completed quests, grouped by day**

<img src="docs/images/completed.png" alt="The completed tab" width="900">

**The calendar, with today's quests and note**

<img src="docs/images/calendar.png" alt="The calendar screen" width="900">

**Built-in help**

<img src="docs/images/help.png" alt="The shortcuts screen" width="900">

</details>

## Installation

You need [Go 1.27+](https://go.dev/dl/) and a terminal with a [Nerd Font](https://www.nerdfonts.com/)
(the icons fall back to plain Unicode or ASCII if you don't have one: press `i`).

```bash
git clone https://github.com/migueldsants/QuestTUI.git
cd QuestTUI
go build -o quest .
```

Then put `quest` somewhere on your `PATH`, for example `~/.local/bin`.

> **Windows:** QuestTUI runs inside [WSL](https://learn.microsoft.com/windows/wsl/). Build and run it from
> your Linux distribution; reminders still show up as native Windows notifications.

## Getting started

```bash
quest                                   # open the journal
quest add "Buy groceries" --due today   # quick capture
quest add "Ship the site" --main --priority --due "fri 18:00"
quest list                              # pending quests
quest done 3                            # complete quest #3
```

In the journal: `n` creates a quest, `a` adds steps, `space` advances, `r` tracks, `o` opens the notes, and `?` (or `F1`) shows every shortcut, always one key away in the bottom-right corner.

## Keyboard shortcuts

### Journal

| Key | Action |
|---|---|
| `↑ ↓` / `j k` | move |
| `shift ↑ ↓` / `K J` | reorder the quest or step |
| `space` | complete the current objective, then the quest |
| `u` | go back one step / reopen |
| `tab` | switch between the list and the steps |
| `n` / `e` | new quest / edit |
| `a` | add steps |
| `o` | notes |
| `d` | delete |
| `r` | track |
| `p` | high priority |
| `f` / `F` | focus timer: start or pause / stop |
| `s` | achievements |
| `w` | calendar |
| `c` / `1` `2` | active and completed tabs |
| `/` | filter |
| `z` | vigil mode |
| `t` | themes |
| `i` | icons: Nerd Font, Unicode, ASCII |
| `m` | sound on or off |
| `^L` | English / Portuguese |
| `?` / `F1` | every shortcut in the app, in one scrollable screen |
| `q` | quit |

### Calendar

| Key | Action |
|---|---|
| `← →` / `h l` | previous / next day |
| `↑ ↓` / `k j` | previous / next week |
| `[ ]` / `H L` | previous / next month |
| `{ }` | previous / next year |
| `.` | back to today |
| `enter` | open the day's quest in the journal |
| `tab` | choose among the day's quests |
| `space` | advance the chosen quest |
| `n` | new quest due on the selected day |
| `o` | note for the selected day, in the notes editor |
| `esc` / `w` | back to the journal |

### Notes editor

| Key | Action |
|---|---|
| `^S` | save |
| `^Q` / `esc` | close (saves) |
| `^P` | live preview |
| `^F` | full screen |
| `^T` | vim mode |
| `^E` | open in `$EDITOR` |
| `^G` | shortcuts panel |
| `^Z` / `^Y` | undo / redo |
| `^K` / `^U` | cut line / paste |
| `alt+b` `alt+i` `alt+s` | bold, italic, strikethrough |
| `alt+c` / `alt+k` | code / link |
| `alt+1` `2` `3` | heading |
| `alt+l` / `alt+t` | list / task (toggle done) |
| `alt+q` | quote |

**Vim mode:** normal, insert and visual modes; `hjkl w b e 0 ^ $ gg G { }`; `d c y` with motions;
`dd yy cc p P x D C J ~ r`; `u` and `^R`; `/` search with `n N`; counts like `3j` and `2dd`;
and `:w`, `:q`, `:wq`, `:q!`, `:<line>`.

## Command line

| Command | |
|---|---|
| `quest` | open the journal (`--vigil` starts in vigil mode) |
| `quest add <title>` | create a quest: `--due`, `--main`, `--priority`, `--note` |
| `quest list` | list pending quests |
| `quest done <id>` | complete a quest |
| `quest lang <en\|pt>` | switch the language |
| `quest reminders` | send pending due-date notifications |
| `quest reminders --install` | on Windows/WSL, check every 15 minutes even with the journal closed |
| `quest reminders --test` | show a test notification |

Every option also accepts its Portuguese name (`--prazo`, `--principal`, ...).

## Configuration

Settings live in `~/.config/questtui/config.toml` and are saved as you change them in the app.

```toml
theme = "heroi"           # dark: heroi, reino, sombrio, masmorra, cristal,
                          #       controle, lavanda, cartucho, modo7, torra
                          # light: alvorada, pergaminho, nuvem · any: mono
icons = "nerd"            # nerd, unicode, ascii
lang = "en"               # en, pt
idle_minutes = 5          # open vigil mode after this many idle minutes (0 = never)
clock_24h = true
sound = false             # sound effects (Windows/WSL)
reminders = true          # due-date notifications while the journal is open
focus_minutes = 25
break_minutes = 5
editor_mode = "padrao"    # "padrao" (standard) or "vim"
external_editor = ""      # used by ^E; defaults to $VISUAL, $EDITOR or vim
notes_preview = true
```

### Custom themes

Drop a `.toml` file in `~/.config/questtui/themes/` and it shows up in the theme picker (`t`).
Missing fields are taken from the default theme. A theme with dark text (`fg`) is treated as a light
theme, and the notes switch to a light markdown style with it.

```toml
name = "midnight"
fg = "#e6e1cf"
muted = "#5c6773"
accent = "#ffb454"
accent2 = "#59c2ff"
accent3 = "#c2d94c"
border_color = "#273747"
done = "#91b362"
danger = "#f07178"
selection = "#1a2433"
border = "double"         # rounded, normal, thick, double, hidden
```

Your quests are stored in a local SQLite database next to the config (`quests.db`).

## Recording the demos

Every image in this README is generated with [VHS](https://github.com/charmbracelet/vhs) from the tapes in
[`docs/demo`](docs/demo), on a sample journal built by [`docs/demo/seed.go`](docs/demo/seed.go):

```bash
docs/demo/record.sh              # every tape
docs/demo/record.sh hero vigil   # just some of them
```

## License

[MIT](LICENSE) © 2026 Miguel dos Santos Miranda
