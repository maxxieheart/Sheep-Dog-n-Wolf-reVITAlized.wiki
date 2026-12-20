# 15. Credits

[Home](Home) · previous: [Glossary](Glossary)

This port stands on the work of many people. Thank you all.

## The game this port runs

- **[Sheep, Dog 'n' Wolf: Rewooled](https://github.com/SDW-Community/Sheep-Dog-n-Wolf-Rewooled)** by the
  SDW-Community and the Rewooled decompilation contributors (MIT): the decompiled game, which is most of the code. The
  decompilation was done with Claude and Codex coordinating via an MCP mailbox server; in-game testing and knowledge
  of the game's inner workings came from the Sheep Raider community.
- **[sdw_re_stuff](https://github.com/uhwot/sdw_re_stuff)** by uhwot (MIT): the research into the game's asset formats
  (WAR, DAV, SND and others) that Rewooled builds on.
- **lu9**: the project's icon, also used for the Vita's bubble and its LiveArea start button.
- **The whole Sheep Raider Discord community**, for helping crack this game open.

## The Nintendo Switch port

- **[SheepDogWolf-NX](https://github.com/adumah/SheepDogWolf-NX)** by adumah (MIT): the OpenGL ES 3 renderer and the
  build without a launcher, the starting point of the Vita's.

## Mods

- **[sdw-decomp](https://github.com/SDW-Community/sdw-decomp)** by the SDW-Community (MIT): the data mod format and its
  level patcher (used almost unchanged in `src/engine/mods/levelpatch.c`), the 3D level editor and `make_model.py`
  that make the mods, and the example mods Crate and Windmill.

## Vita homebrew

- **[VitaSDK](https://vitasdk.org/)** by the VitaSDK team: the compilers and libraries for the Vita.
- **[vitaGL](https://github.com/Rinnegatamante/vitaGL)** by Rinnegatamante (LGPL): OpenGL on the Vita (with its
  vitaShaRK and math-neon parts).
- **[SDL2](https://www.libsdl.org/)** by the SDL team and the Vita port's maintainers (zlib licence): sound and threads.
- **[NoTrpDrm](https://github.com/Rinnegatamante/NoTrpDrm)** by Rinnegatamante: lets the Vita take the port's own
  (unsigned) trophy pack.
- **Vita TRP Builder** by withLogic: the trophy pack format that `tools/sdw_trophies.py` writes.
- **[ShaRKF00D](https://github.com/Rinnegatamante/ShaRKF00D)** by Rinnegatamante: extracts the shader compiler vitaGL
  needs from your own Vita.
- **[VitaShell](https://github.com/TheOfficialFloW/VitaShell)** by TheFloW, and HENkaku / Ensō: installing and running
  homebrew.
- **[Vita3K](https://vita3k.org/)**: the Vita emulator used for testing on the PC.

## Libraries and tools

- **The Independent JPEG Group's JPEG library** (IJG licence). This software is based in part on the work of the
  Independent JPEG Group.
- **The OpenGL ES headers** by the Khronos Group (MIT).
- **[libpng](http://www.libpng.org/)** and **[zlib](https://zlib.net/)**: linked into the Vita build.
- **[SDL3](https://www.libsdl.org/)** and **[Dear ImGui](https://github.com/ocornut/imgui)**: Rewooled's PC build.
- **[FFmpeg](https://ffmpeg.org/)**: converts the game's movies for the Vita; the installer downloads it from
  [BtbN's FFmpeg builds](https://github.com/BtbN/FFmpeg-Builds) (GPL).
- **[Lilita One](https://fonts.google.com/specimen/Lilita+One)** by Juan Montoreano (SIL Open Font License): the
  installer's lettering.
- **[PyInstaller](https://pyinstaller.org/)**: makes the installer one program.
- **[MSYS2](https://www.msys2.org/)**, **[CMake](https://cmake.org/)**, **Python** with **Pillow**: the build and the
  tools.

The Vita port itself (the platform layer, the vitaGL host, the movie player, the crash fixes and the mod support) was
made with Claude (Anthropic).

## The game

*Sheep, Dog 'n' Wolf* (*Sheep Raider* in North America) was made by **Infogrames Sheffield House** and published by
**Infogrames** in 1999. Its characters belong to **Warner Bros.** (Looney Tunes).

## Licence

The project's own code is released under the **MIT licence**, as Rewooled's (`LICENSE`, `NOTICE.md`). Parts that come
from others keep their own licences (`docs/third-party.md`). The licence covers only the code in the repository. It
gives no rights to the game, its data or its trademarks.

## Disclaimer

This is a fan project made for preservation and study. It is not affiliated with, endorsed by or sponsored by
Infogrames, Atari, Warner Bros., the SDW-Community or Sony. All trademarks belong to their owners. No game data or
copyrighted assets are distributed here; you must supply your own legally owned copy of the game.
