# 1. How this port was made

[Home](Home) · next: [Porting to the PS Vita](Porting-to-the-PS-Vita)

This chapter is the overview. The later chapters go into each part in depth.

## 1.1 What kind of port this is

There are three common ways to bring an old game to a new machine:

| Way | What it means | Why it was not (or was) chosen here |
|---|---|---|
| **Emulation** | Run the original Windows program on a pretend PC | The Vita is far too slow to pretend to be a Windows PC with Direct3D |
| **Rewrite from scratch** | Read the original program and write the game again | Already done, very well: that is **Rewooled** |
| **Port the rewrite** | Take an existing open-source rebuild of the game and make it run on the new machine | **This port.** Rewooled already runs on Windows, macOS and Linux; the Switch port showed it can run on a console |

So *Sheep, Dog 'n' Wolf reVITAlized* does not decompile anything itself. It is **Rewooled**, the SDW-Community's
open-source rebuild of the PC game's program, with a **PS Vita platform layer**, the **Switch port's OpenGL renderer**
and some additions on top. All of Rewooled's history is kept in the repository.

## 1.2 The ingredients

- **Rewooled** (SDW-Community): the PC game's program rebuilt as C and C++, function by function, with an SDL3 GPU
  renderer (Vulkan, Direct3D 12, Metal) and a launcher.
- **SheepDogWolf-NX** (adumah): the Nintendo Switch port of Rewooled. Its OpenGL ES 3 renderer and its build without a
  launcher were the starting point here; its SDL2 sound and Win32 pieces too.
- **sdw-decomp** (SDW-Community): a second, byte-matching decompilation of the same program, with a 3D level editor
  and a data mod format. Its level patcher was brought in for mods on the Vita.
- **VitaSDK**, **vitaGL** (OpenGL on the Vita's graphics chip), **SDL2** for the Vita, and the Vita homebrew tools.
- **A PAL PC copy of the game** (`SheepD3D.exe`), for testing. It never goes into git.

The rule from day one: **no game data goes into git**, and every player uses their own copy of the game.

## 1.3 The plan, and how it went

1. **The Switch renderer on the PC first.** The OpenGL renderer was added to Rewooled and made to run on Windows
   (`-DSDW_RENDER_GL=ON`), so it could be tested with a debugger before any Vita work.
2. **A 32-bit PC build.** The Vita is a 32-bit machine. Building Rewooled as 32-bit on Windows (`-A Win32`) found the
   places that assumed 64-bit pointers, on the PC, where they are easy to fix.
3. **The first Vita build.** A Vita platform layer (buttons, files, the log, settings), a vitaGL "host" for the
   renderer, the Switch port's SDL2 sound, and a `.vpk`. It ran in the Vita3K emulator first.
4. **The real Vita.** It crashed at start-up and froze after a while, neither of which Vita3K showed (see
   [Porting to the PS Vita](Porting-to-the-PS-Vita), 2.2). Once fixed, every level was started on the console.
5. **The movies, the LiveArea, the settings** (clock speeds, Screen Percent, `environment.txt`).
6. **Crashes found by playing:** leaving level 13, the slingshot in bonus level B1 (see [Level by level](Level-by-level)).
7. **Additions:** data mods, the MODS page, the level selector, trophies, language packs, a sharper font (see
   [What the port adds](What-the-port-adds)).

## 1.4 The shape of the code

The port's own work lives in a few places; the rest is Rewooled's:

| Path | What it is |
|---|---|
| `vita/vita.cmake` | the Vita build: compiler options, libraries, the `.vpk` (bubble, LiveArea, trophies) |
| `src/platform/vita/` | the platform layer: `platform_vita.cpp` (buttons, settings, clocks, log, freeze detector), `movie_vita.cpp`, `trophy_vita.cpp` |
| `src/platform/sdl2/` | sound, `.wav` files and Windows-style threads through SDL2 (from the Switch port) |
| `src/render/gl/` | the OpenGL ES renderer (from the Switch port) and its hosts: `gl_host_sdl3.cpp` (PC), `gl_host_vita.cpp` (vitaGL) |
| `src/engine/mods/` | data mods: sdw-decomp's level patcher and its connection to Rewooled |
| `src/engine/trophies.cpp`, `pause_menu.cpp` | trophies; the MODS page and the level selector |
| `tools/` | the trophy pack, the LiveArea pictures, `langtool`, the font enlarger, the mod tables |

Where the port changes Rewooled's own code, the change is small and marked with a comment saying why.

## 1.5 The working rules

- **The game's behaviour stays the original's.** Fixes are for crashes and for things that cannot work on the Vita;
  odd but harmless behaviour stays (Ralph's narrow collision box is the original's: `SDW_WALL_MARGIN` is optional and
  off by default).
- **The real Vita is the judge.** Something counts as working when it was seen on the console, not in Vita3K.
- **The PC build keeps working.** Every Vita change also builds and runs on the PC.
- **Nothing from the game in git.** Pictures for the bubble, LiveArea and trophies made from the game go in
  `vita/local/`, which git ignores; the public build has pictures of its own.
- **Write down what was learned**, in the commit messages, the code comments and this wiki.
