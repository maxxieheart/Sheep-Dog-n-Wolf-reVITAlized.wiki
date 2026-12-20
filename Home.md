# Sheep, Dog 'n' Wolf reVITAlized: what we learned

This wiki collects what was learned while porting *Sheep, Dog 'n' Wolf* (1999, *Sheep Raider* in North America), the
PC game in which Ralph Wolf tries to steal Sam Sheepdog's sheep, to the **PS Vita**. **Sheep, Dog 'n' Wolf
reVITAlized** is [Rewooled](https://github.com/SDW-Community/Sheep-Dog-n-Wolf-Rewooled), the SDW-Community's
open-source rebuild of the PC game, running natively on the Vita with the OpenGL renderer of
[the Switch port](https://github.com/adumah/SheepDogWolf-NX). It runs every level at 60 frames per second.

It is written for two kinds of readers:

- **players**, who want to install it, set it up, earn the trophies and try mods (chapters 7 to 12);
- **people who want to understand or work on the port** (or on a port like it), who need the details, the traps and
  the commands before they start changing things (chapters 1 to 6, 13 and 14).

**You need your own copy of the PC game.** The port contains no game data: no levels, pictures, sounds, music or
movies. It reads them from your copy at run time.

Each page is written to be read on its own. Plain words come first; the exact details (file names, commands,
measured numbers) follow. Paths like `src/platform/vita/platform_vita.cpp` are files in the repository.

**Just want to play?** Start with [Installing on the Vita](Installing-on-the-Vita).

## The chapters

| # | Page | What it covers |
|---|---|---|
| 1 | [How this port was made](How-this-port-was-made) | The big picture: what kind of port it is, the ingredients, the plan, the shape of the code, the rules |
| 2 | [Porting to the PS Vita](Porting-to-the-PS-Vita) | The machine: the real-hardware bugs, vitaGL and its traps, speed, threads, movies, input, packaging |
| 3 | [Testing on the Vita and in Vita3K](Testing-on-the-Vita) | The everyday loop: building, installing, starting in a level, the log, crash reports, the emulator's limits |
| 4 | [How the game works inside](How-the-game-works-inside) | The game's folders and files, objects and classes, and what was found hidden in them |
| 5 | [Level by level](Level-by-level) | Every level and its folder, and the bugs found with their causes |
| 6 | [What the port adds](What-the-port-adds) | Everything the original does not have: the menu additions, mods, trophies, languages, the sharper font |
| 7 | [Installing on the Vita](Installing-on-the-Vita) | What you need, the `.vpk`, your game files, the movies, `libshacccg.suprx`, the controls |
| 8 | [Settings](Settings) | `environment.txt`, Screen Percent, the level selector, languages and the font |
| 9 | [Trophies](Trophies) | The 20 trophies and the NoTrpDrm plugin they need |
| 10 | [Mods](Mods) | Data mods: where they go, the MODS page, what is supported, the level editor, the ACME box |
| 11 | [Building from source](Building-from-source) | VitaSDK, vdpm, building the `.vpk`, the pictures, Vita3K, the PC tools |
| 12 | [Troubleshooting](Troubleshooting) | `log.txt`, crash reports, the freeze detector, common problems |
| 13 | [Tips for developers](Tips-for-developers) | Rules, hunting crashes, freezes and slowness, what not to try again, one-liners |
| 14 | [Glossary](Glossary) | The words used everywhere in this wiki, explained |
| 15 | [Credits](Credits) | Who made what, the licences, the disclaimer |

## The five lessons that matter most

1. **Port a rebuild, not the original.** Rewooled had already turned the game into readable C and C++, and the Switch
   port had already shown it runs on a console. Building on both made a full port possible in weeks.
2. **The real Vita is the judge, not the emulator.** Vita3K hid a start-up crash, a freeze, the movie decoder's
   memory needs and the clock speeds. Confirm on the console before calling anything done.
3. **Try every change on the PC first.** The OpenGL renderer and a 32-bit build ran on Windows before the first Vita
   build, where a debugger makes problems quick to find.
4. **Make problems leave evidence.** The log, the freeze detector and the crash-report tool turned each real-Vita
   problem into a file that says where it happened (see [Troubleshooting](Troubleshooting)).
5. **Keep the original's behaviour, and keep the game out of git.** Fix what crashes or cannot work on the Vita; make
   everything else optional. Every player brings their own game, and pictures made from it stay in `vita/local/`.

## Where the rest is

- [Rewooled](https://github.com/SDW-Community/Sheep-Dog-n-Wolf-Rewooled): the PC game this port is built on, and its
  own documentation (`docs/` in the repository, for example `docs/language-packs.md`).
- [SheepDogWolf-NX](https://github.com/adumah/SheepDogWolf-NX): the Nintendo Switch port.
- [sdw-decomp](https://github.com/SDW-Community/sdw-decomp): the level editor and the mod format (`MODDING.md`).
- The repository's README, `NOTICE.md` and `docs/third-party.md`: what the port is, and what comes from whom.
