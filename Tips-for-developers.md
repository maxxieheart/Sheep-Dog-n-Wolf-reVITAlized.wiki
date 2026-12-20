# 13. Tips for developers

[Home](Home) · previous: [Troubleshooting](Troubleshooting) · next: [Glossary](Glossary)

For anyone who wants to work on the port, or on a port like it.

## 13.1 Before you start

- Build and run **Rewooled on the PC** first, with your own copy of the game, and get to know it.
- Then the **OpenGL build** (`-DSDW_RENDER_GL=ON`) and the **32-bit build** (`-A Win32`): they behave like the Vita's
  renderer and pointer size, with a PC debugger.
- Read [Porting to the PS Vita](Porting-to-the-PS-Vita): most of the traps are listed there.

## 13.2 The rules the port follows

- Keep the original's behaviour; fix crashes and what cannot work on the Vita, and say why in a comment.
- Every change must still build and run on the PC.
- Nothing from the game in git: game-made pictures go in `vita/local/` (ignored by git), game files never.
- A change is done when it was seen on the **real Vita**.

## 13.3 Hunting a crash

1. Copy `log.txt` and the crash report (`ux0:data/psp2core-*.psp2dmp`) to the PC.
2. `python vita/tools/crash_where.py <dump> build-vita/SheepD3D` with the `SheepD3D` of the same build.
3. Look for the usual Vita causes first: a float or 64-bit value read from an address that is not a multiple of 4 or
   8; an index read outside its table (the PC has memory there, the Vita does not); a thread that outlives what it uses.

## 13.4 Hunting a freeze

The freeze detector writes `freeze.txt` and a crash report after `SDW_FREEZE_SECONDS` (30) without a new picture.
Read the report as for a crash: the thread that is stuck shows where it waits. A thread that cannot be created
(too many, or not enough memory) is a common cause.

## 13.5 Hunting a speed problem

Turn on the speed overlay (**Select + L + R**). Compare with Screen Percent 100 and the default clocks first; the
log's memory line every 600 frames shows whether vitaGL is running short.

## 13.6 Things not to try again

- Rebuilding render targets during the game (vitaGL's garbage collector crashed): make them once at start-up.
- Asking the trophy set-up dialog at start-up (it fails): ask once the screen runs.
- Deleting a trophy set's folders on the Vita (the set is refused for good): use a new trophy id.
- Trusting Vita3K for alignment, threads, the movie decoder or clock speeds.

## 13.7 Useful one-liners

```sh
cmake --build build-vita -j8                                   # build the .vpk and eboot.bin
python vita/tools/crash_where.py <dump> build-vita/SheepD3D    # where a crash happened
python tools/sdw_trophies.py --check <TROPHY.TRP>              # list and check a trophy pack
python tools/sdw_trophies.py                                   # rewrite the public trophy pack
python tools/vita_livearea.py                                  # redraw the public LiveArea pictures
python tools/war_objects.py Lvl-03                             # a level's objects and their numbers (for mods)
```

## 13.8 Keeping the notes useful

Write what was learned where the next person will look: the reason in the commit message, the trap in a comment next
to the code, and the lesson in this wiki.
