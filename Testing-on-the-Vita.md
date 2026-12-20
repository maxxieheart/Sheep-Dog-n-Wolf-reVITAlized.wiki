# 3. Testing on the Vita and in Vita3K

[Home](Home) · previous: [Porting to the PS Vita](Porting-to-the-PS-Vita) · next: [How the game works inside](How-the-game-works-inside)

The everyday loop: build, install, play, read the log, fix, repeat.

## 3.1 Building

In an MSYS2 MINGW64 shell, from the repository's folder:

```sh
export VITASDK=/c/vitasdk PATH=/c/msys64/mingw64/bin:/c/vitasdk/bin:$PATH
cmake --build build-vita -j8      # -> build-vita/SheepD3D.vpk and build-vita/eboot.bin
```

The first time, configure it with
`cmake -S . -B build-vita -G Ninja -DCMAKE_TOOLCHAIN_FILE=$VITASDK/share/vita.toolchain.cmake`
(see [Building from source](Building-from-source)).

## 3.2 Installing a test build

| What changed | How to install it |
|---|---|
| Only the program | Copy `build-vita/eboot.bin` over `ux0:app/SDWR00001/eboot.bin` (VitaShell, FTP or SSH) |
| The bubble, LiveArea or trophy pack | Install the new `SheepD3D.vpk` with VitaShell (your saves in `ux0:data` stay) |
| Settings for one test | Edit `ux0:data/sheepdogwolf/environment.txt`; take the test lines out afterwards |

## 3.3 Starting straight in a level

`SDW_ARGS="--level=N"` in `environment.txt` skips the title and starts in level folder `Lvl-NN`. The folder
numbers are not the level numbers shown in the game: 5 is bonus B1, 10 is bonus B2, 17 is Planet X (the full list is in
[Settings](Settings), 8.3). In the game itself, **Start → Go to** does the same without a restart.

The first check of the port was simple: every level started once on the console, walked around for a minute or two,
the pause menu opened and an item used.

## 3.4 Reading the log

The game writes `ux0:data/sheepdogwolf/log.txt` while it runs (the run before is kept as `log-previous.txt`). It shows:

- the settings read from `environment.txt`, and the clock speeds asked for and given;
- every level and scene loaded;
- vitaGL's memory and the frame count every 600 frames;
- what each mod applied (`SheepD3D: mods:`), and each line it could not;
- the trophies sent to the system.

**In Vita3K** the same lines appear live in `vita3k.log`, because the port also writes them with `sceClibPrintf`
(Vita3K writes the game's own `log.txt` only when it closes).

## 3.5 Crash reports and freezes

- A crash leaves `ux0:data/psp2core-*.psp2dmp`. `python vita/tools/crash_where.py <dump> build-vita/SheepD3D`
  turns it into function names and source lines for every thread, with the functions that led there. Use the
  `SheepD3D` file of **the same build**.
- A freeze is turned into a crash on purpose: after 30 seconds with no new picture the **freeze detector** writes
  `freeze.txt` and stops the game, so the crash report shows where it was stuck.
- For a register's value at the crash, a small script can read the dump's thread register notes (r0-r12).

## 3.6 Vita3K

[Vita3K](https://vita3k.org/) is quick for a first look:

1. Install the `.vpk` in Vita3K once; for each new build copy `build-vita/eboot.bin` into Vita3K's
   `ux0/app/SDWR00001/`.
2. The game files go in Vita3K's `ux0/data/sheepdogwolf/`, and `libshacccg.suprx` in its `ur0/data/`.
3. Start it with `Vita3K.exe --frontend sdl -r SDWR00001`.

What Vita3K does **not** show: alignment faults, the SDL2 thread leak, the movie decoder's memory needs, the clock
speeds (not emulated), and vitaGL's real memory numbers. Always check on the console.

## 3.7 What to check before calling something done

- It works on the **real Vita**, with sound, from a normal start (not only with `SDW_ARGS`).
- The **PC build** still builds and runs.
- `log.txt` has no new errors.
- For a mod: the log line says how many changes it applied, and the change is seen in the game.
