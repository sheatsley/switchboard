# Switchboard

Switchboard is a game-agnostic AutoHotkey v2 script: hold toggles, spam toggles, remaps and macros, with a click-through keystroke overlay and beep feedback. See `README.md` for what it does and how it's used. Open work lives in Gitea issues; items needing Ryan carry the `waiting-on-ryan` label (plus `decide` for questions).

## Toolchain

- AutoHotkey v2, Windows only. The whole program is one file, `switchboard.ahk`, with no external libraries.
- Claude's VM runs Linux, but its Windows 11 guest runs the script (see Testing). AutoHotkey under Wine worked once in an earlier setup and later crashed; don't use it.

## Layout

- `switchboard.ahk`: the whole program.
- `games.txt`: executables Switchboard acts in, one per line. Ryan's file.
- `profiles.ini`: saved mappings, one section per game executable. Ryan's file.
- `README.md`: user-facing documentation. Keep it in step with behavior changes.

## Testing

There are no automated tests. Test every change to `switchboard.ahk` in the Windows guest before asking Ryan to test it in-game (Ryan's rule, 2026-12-19), and say in the PR what passed there. Every PR still states what to test in-game.

The guest is `~/windows-sandbox` in Claude's VM: Windows 11, shared with the D&D Companion project, which made it (`docs/guests.md` in `sheatsley/dnd_companion` says how to make it again). `start.sh` starts it, `ssh.sh COMMAND` runs PowerShell, `put.sh FILE... DIR/` copies files in, and `python3 ctl.py shot FILE.png | key q | click X Y` drives its 1280x800 screen. Don't stop it while a D&D thread is using it.

In the guest, AutoHotkey 2.0.35 (the GitHub release zip, sha256 checked) is in `~\switchboard-tools\ahk`, and `~\switchboard-test` holds a copy of the script with a test `games.txt` (`notepad.exe`), a test `profiles.ini` and `run.ps1`, which starts Notepad and the script with errors written to `errors.txt`. ssh has no desktop, so start it there with `powershell -ExecutionPolicy Bypass -File switchboard-test\gui.ps1 C:\Users\builder\switchboard-test\run.ps1`. Then:

- `errors.txt` empty means the script loaded without an AutoHotkey error.
- `ctl.py click` on Notepad focuses it; `ctl.py shot` shows the overlay in the bottom-left corner (crop and enlarge with `convert`).
- `ctl.py key` presses real keys, so mappings can be checked against what Notepad receives.
- Writing the guest's `profiles.ini` reloads it within a few seconds.
- When done, stop what you started: `Get-Process AutoHotkey64, Notepad | Stop-Process`.

The guest can't show beeps, games, exclusive fullscreen, streaming or account risk; those stay Ryan's.

## Ryan only

Claude's VM can't reach Ryan's Windows gaming PC. These are his:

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
- 2026-12-19: script changes are tested in the D&D project's shared Windows guest before Ryan's in-game test, rather than in a separate VM for Switchboard (Ryan's choice; issue #11).
