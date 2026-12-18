# Switchboard

Switchboard is a game-agnostic AutoHotkey v2 script: hold toggles, spam toggles, remaps and macros, with a click-through keystroke overlay and beep feedback. See `README.md` for what it does and how it's used. Open work lives in Gitea issues; items needing Ryan carry the `waiting-on-ryan` label (plus `decide` for questions).

## Toolchain

- AutoHotkey v2, Windows only. The whole program is one file, `switchboard.ahk`, with no external libraries.
- Claude's VM runs Linux and can't run it. AutoHotkey under Wine worked once in an earlier setup and later crashed, so don't rely on it; review changes by reading them.

## Layout

- `switchboard.ahk`: the whole program.
- `games.txt`: executables Switchboard acts in, one per line. Ryan's file.
- `profiles.ini`: saved mappings, one section per game executable. Ryan's file.
- `README.md`: user-facing documentation. Keep it in step with behavior changes.

## Testing

There are no automated tests. Every PR states what to test in-game.

## Ryan only

The script runs only on Ryan's Windows gaming PC, which Claude's VM can't reach. These are his:

- Updating the PC's clone after a merge. It pulls `main` from the public GitHub copy, so it never sees a `claude/*` branch: `git -C "$HOME\repos\games" pull --ff-only` in PowerShell (the folder becomes `switchboard` with `sheatsley/dotfiles` issue 13).
- Testing before a merge: he has to bring the branch's `switchboard.ahk` from Gitea to the PC himself. Give him the link to the file.
- Running `switchboard.ahk`, or **Reload Script** in its tray menu after an update, and reporting any AutoHotkey error.
- Testing in-game, sometimes over Sunshine/Moonlight streaming: key and mouse behavior, beeps, and how the overlay looks.
- Finding a game's executable with Window Spy, and editing `games.txt` and `profiles.ini`.

No API token is needed for this repo.

## Merging

Ryan merges with `prmerge switchboard <N>`. The default branch is `main`.

## Locked decisions

- `games.txt` and `profiles.ini` are Ryan's and tracked. Script changes never edit them.
- AutoHotkey names are case-insensitive, so globals and function names must not collide (`unbindKey` vs `UnbindKey` was a real bug).
- All sends use `{Blind}`.
- `UpdateLayeredWindow` blend settings are passed by pointer (`"UInt*", 0x01FF0000`).
- Keep `KeyWait(..., "T1")` before listening for a key; Sunshine streaming breaks physical key state.
- Command keys: `F2` hold, `F3` spam, `F4` remap, `F5` macro, `Delete` unbind, `Home` pause.
- Flag anything in a change that raises account risk compared with the old `hots.ahk` (`git show 4df7e79^:hots/hots.ahk`). Faster spam and macros are the risky parts in Blizzard games; plain toggles have never been flagged.
- Ideas beyond the ask go to Ryan as suggestions, as issues labeled `decide` and `waiting-on-ryan`; never build them unasked.
- 2026-12-08: renamed from Understudy to Switchboard, with the tool at the repo root. The older analyses and per-game scripts (`cats`, `darkscrape`, `whitescrape`, `hots`, `diablo`) were removed and remain in history.
- 2026-12-08: no coding or comment style is declared; code style is Claude's call.
- 2026-12-18: `ledger.md` retired, since Ryan's Reminders (Ledgerdemain 0.4.0) read the open `waiting-on-ryan` issues directly. Open work lives only in the issues; never recreate the ledger.
