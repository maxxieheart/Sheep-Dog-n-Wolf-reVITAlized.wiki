# 11. Building from source

[Home](Home) · previous: [Mods](Mods) · next: [Troubleshooting](Troubleshooting)

The port's code is on the repository's **`vita-port`** branch. It is Rewooled with the Vita's pieces added; the PC
builds of Rewooled still work from the same source.

Building does **not** need the game: the game's data is only read when the program runs.

## 11.1 What you need

- **[VitaSDK](https://vitasdk.org/)**, installed as its site describes, with the environment variable `VITASDK`
  pointing at it (for example `C:\vitasdk` or `/usr/local/vitasdk`).
- **CMake** 3.20 or newer and **Ninja**.
- These VitaSDK packages. Install them with `vdpm` (it comes with VitaSDK); it also installs what they depend on:

```sh
vdpm vitaGL        # also brings vitaShaRK, libmathneon, SceShaccCgExt, taihen
vdpm sdl2
vdpm libpng
vdpm zlib
```

On Windows the port was built in an **MSYS2 MINGW64** shell, with VitaSDK in `C:\vitasdk`.

## 11.2 Building the .vpk

From the repository's folder:

```sh
export VITASDK=/c/vitasdk                      # where VitaSDK is
export PATH=$VITASDK/bin:$PATH
cmake -S . -B build-vita -G Ninja -DCMAKE_TOOLCHAIN_FILE=$VITASDK/share/vita.toolchain.cmake
cmake --build build-vita -j8
```

The results are in `build-vita/`:

| File | What it is |
|---|---|
| `SheepD3D.vpk` | the package to install with VitaShell (title ID `SDWR00001`) |
| `eboot.bin` | the program alone: copy it over `ux0:app/SDWR00001/eboot.bin` to update an installed game quickly |

After the first time, only `cmake --build build-vita -j8` is needed.

## 11.3 The bubble and the LiveArea pictures

The `.vpk` has pictures of its own, with no game art in them: the project's knife-and-fork icon (by lu9) as the
bubble (`vita/sce_sys/icon0.png`), and a LiveArea with a sunny field, sheep and the title, with the same icon on the
start button (`vita/sce_sys/livearea/contents/bg.png` and `startup.png`, drawn by `python tools/vita_livearea.py`).

If you want pictures made from your own copy of the game instead, put them in **`vita/local/`** (this folder is
ignored by git, so they are never committed). The build uses them when they are there:

| File | Size | What it is |
|---|---|---|
| `vita/local/icon0.png` | 128 x 128 | the bubble |
| `vita/local/livearea/bg.png` | 840 x 500 | the LiveArea background |
| `vita/local/livearea/startup.png` | 280 x 158 | the start button's picture |

All of them must be **8-bit indexed PNG** (256 colours), or the Vita shows them white. The system draws its own
start gate over the top middle of `bg.png`. Run `cmake` again after adding or removing them.

**If you share a `.vpk`, build it without `vita/local/`**: pictures taken from the game must not be given away.

## 11.4 Testing in Vita3K

[Vita3K](https://vita3k.org/) runs the port too, which is quick for testing:

1. Install the `.vpk` in Vita3K once, then for each new build copy `build-vita/eboot.bin` to Vita3K's
   `ux0/app/SDWR00001/`.
2. Put the game files in Vita3K's `ux0/data/sheepdogwolf/` and `libshacccg.suprx` in its `ur0/data/`.
3. Start it: `Vita3K.exe --frontend sdl -r SDWR00001`. The game's log lines appear live in `vita3k.log`.

Vita3K is not the real Vita. Things learned the hard way:

- Reading a number from an address that is not a multiple of 4 crashes only on the real Vita.
- vitaGL's memory numbers in Vita3K are not real, and the clock settings do nothing there.
- The movie player needs its own video memory on the real Vita; Vita3K does not show that problem.

Always check a change on the real Vita before trusting it.

## 11.5 The PC builds

The same source builds Rewooled for Windows, macOS and Linux (see Rewooled's README). Two extra PC builds help with the
Vita:

| Build | How | What for |
|---|---|---|
| OpenGL renderer | add `-DSDW_RENDER_GL=ON` | the Vita's renderer, on the PC |
| 32-bit | add `-A Win32` (Visual Studio) | the Vita's pointer size: finds 32-bit problems on the PC |

The PC build also makes **`langtool`**, the launcher's disc installer and *Language Export* as a command (for making
language packs, see [Settings](Settings), 8.8):

```sh
langtool list <game folder or disc image>                     # the languages it has, numbered
langtool export <source> <n> <out folder> <name> [voices] [textures]   # language n as a language pack
langtool install <disc .bin> <out folder>                     # a disc installed as the launcher's Install does
```

Two Python tools for your own build: `tools/font_hd.py` makes the sharper font ([Settings](Settings), 8.8) and
`tools/sdw_trophies_art.py` a trophy pack with the game's pictures ([Trophies](Trophies), 9.4). Both work on your own
copy of the game, and what they make is never committed.

It also makes **`psxdav_convert`**, which converts a PlayStation picture file (`.DAV`) to the PC's layout (used
for the ACME box, see [Mods](Mods), 10.8).

Use them only on your own copies of the game.

**The installer** is built with `vita\installer\build_installer.ps1` (Python 3 with `pip install pyinstaller
pillow`). It packs `vita/installer/sdw_installer.py`, its font and the PC build's `langtool.exe` and
`psxdav_convert.exe` (from `build\Release`) into `build\installer\SheepDogWolfVitaInstaller.exe`.
`python vita/installer/sdw_installer.py` runs it without building.

## 11.6 Where the Vita's code is

| Path | What it is |
|---|---|
| `vita/vita.cmake` | the Vita build: compiler options, libraries, the `.vpk` |
| `vita/sce_sys/` | the bubble icon, the LiveArea (layout and pictures), the trophy pack |
| `vita/tools/crash_where.py` | turns a crash report into function names (see [Troubleshooting](Troubleshooting)) |
| `src/platform/vita/platform_vita.cpp` | buttons, `environment.txt`, clock speeds, the log, the freeze detector |
| `src/platform/vita/movie_vita.cpp` | the movies, with the Vita's video decoder |
| `src/platform/sdl2/` | sound, `.wav` files and threads through SDL2 |
| `src/render/gl/` | the OpenGL ES renderer from the Switch port; `gl_host_vita.cpp` is its Vita side (vitaGL) |
| `src/engine/mods/` | the data mod support |
| `src/engine/stream_loaders.cpp` | waits for the music loader thread before a level is freed (a crash fix) |

vitaGL in short: it only knows **GLSL 1.00** shaders; it has no `glTexStorage2D` or multisampled targets (`gl_api.h`
has stand-ins); its render targets are made once at start-up, because rebuilding them during the game crashed it.
