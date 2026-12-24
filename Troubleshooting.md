# 12. Troubleshooting

[Home](Home) · previous: [Building from source](Building-from-source) · next: [Tips for developers](Tips-for-developers)

## 12.1 The files that tell you what happened

| File | Where | What it is |
|---|---|---|
| `log.txt` | `ux0:data/sheepdogwolf/` | everything the game wrote while it ran: settings read, levels loaded, mods applied, errors |
| `log-previous.txt` | `ux0:data/sheepdogwolf/` | the log of the run before (each start renames the old `log.txt` to this) |
| `freeze.txt` | `ux0:data/sheepdogwolf/` | written by the freeze detector when the game stopped making pictures (12.3) |
| `psp2core-*.psp2dmp` | `ux0:data/` | the system's crash report, made when the game crashes (12.2) |

So **after a crash, look at `log.txt` before starting the game again**, or copy `log-previous.txt` instead.

To report a problem, copy these files to your PC with VitaShell (FTP or USB) and attach `log.txt` (and `freeze.txt`
if there is one) to the issue, with what you were doing. Crash reports (`.psp2dmp`) are large; attach them if asked.

## 12.2 Crash reports (psp2dmp)

When a homebrew program crashes, the Vita shows an error and writes a `psp2core-....psp2dmp` file to `ux0:data/`.
It holds where each part of the program was when it crashed. A developer can turn it into function names and source
lines with the script in the repository, using the `SheepD3D` file of **the same build** (from `build-vita/`):

```sh
python vita/tools/crash_where.py psp2core-....psp2dmp build-vita/SheepD3D
```

It needs VitaSDK's `arm-vita-eabi-addr2line` (in `$VITASDK/bin`). It handles the different load address on the
console and also walks the stack, so it shows which functions led to the crash.

## 12.3 The freeze detector

If the game shows **no new picture for 30 seconds** while it is running, it decides it is stuck:

1. it writes `freeze.txt` (after which frame it got stuck) and a line in `log.txt`;
2. it then stops itself on purpose, so that the system writes a crash report (12.2) that shows **where** it was stuck.

Waiting in the system's menu (PS button) or in sleep does not count. If something you do really takes longer than
30 seconds, raise the time with `SDW_FREEZE_SECONDS=60` in `environment.txt`, or turn the detector off with
`SDW_FREEZE_SECONDS=0` (see [Settings](Settings)).

## 12.4 Common problems

| What you see | What to check |
|---|---|
| Nothing is drawn at start; `log.txt` says `ur0:data/libshacccg.suprx is missing` | Put `libshacccg.suprx` in `ur0:data/` ([Installing](Installing-on-the-Vita), 7.5) |
| The game closes during start-up or at the first level | The five folders must be directly in `ux0:data/sheepdogwolf/` (`ux0:data/sheepdogwolf/Levels`, not `ux0:data/sheepdogwolf/SDW/Levels`); check that none is missing |
| The movies are skipped | The movies are not converted, or not in `Levels/Demos/` with the `.mp4` ending ([Installing](Installing-on-the-Vita), 7.4) |
| A setting in `environment.txt` does nothing | One `NAME=value` per line, no spaces around `=`, no `#` in front; restart the game |
| Slower than 60 fps | Screen Percent above 100, or `SDW_CPU_MHZ` / `SDW_GPU_MHZ` lowered ([Settings](Settings)) |
| The trophy set-up says "data is corrupt" (NP-10229-4) | The Vita keeps a hidden record of a trophy set whose folders were deleted by hand. Never delete trophy folders by hand; the port's id was changed once for this ([Trophies](Trophies), 9.4) |
| A mod does nothing | Look for `SheepD3D: mods:` in `log.txt` ([Mods](Mods), 10.5) |
| The bubble or LiveArea is white | A self-built `.vpk` with pictures that are not 8-bit indexed PNGs ([Building](Building-from-source), 11.3) |

## 12.5 Crashes that were found and fixed

For the curious, and for anyone who meets something like them:

- **Real Vita only: crash at start-up.** Reading the controller's settings as floating-point numbers from an address
  that is not a multiple of 4 is fine on a PC and in Vita3K, but stops the Vita's processor. The numbers are now
  copied out first.
- **The game froze after a while.** On the Vita, SDL2 never frees a finished thread, so every voice line left one
  behind until no more could be made. Finished threads are now freed by the port.
- **Crash leaving level 13.** The music loader thread was still running while the level freed its music. The game now
  waits for it.
- **Crash in bonus level B1 with the slingshot.** A short, weak pull made a number too large for its type; it wrapped
  round and read outside a table. It is now kept in range.
- **Crash when a mod removed an object** (fixed in 1.3). The level stopped loading the rest of its models after a
  removed one, and objects that pointed at the removed one used it without a check. Removed objects are now skipped,
  and one that something still needs is kept out of the world instead.
- **Crash at a geyser in Level 7** (fixed in 1.3). A lettuce or a sheep falling into an always-running jet made the
  geyser look at a passenger that was not there: a mistake already in the original PC game.
