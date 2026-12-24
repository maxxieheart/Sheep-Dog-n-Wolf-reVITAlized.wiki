# 5. Level by level

[Home](Home) · previous: [How the game works inside](How-the-game-works-inside) · next: [What the port adds](What-the-port-adds)

Every level was started and played on the real Vita. This page lists the levels with their folders, and the bugs
found in them with their causes.

## 5.1 The levels and their folders

| Level | Folder | On the Vita |
|---|---|---|
| Level 0: the ACME Training Zone | `Lvl-00` | works |
| Levels 1-4 | `Lvl-01` ... `Lvl-04` | work |
| Bonus level B1 | `Lvl-05` | works (crash fixed, 5.3) |
| Levels 5-8 | `Lvl-06` ... `Lvl-09` | work (crash in Level 7 fixed, 5.4) |
| Bonus level B2 | `Lvl-10` | works |
| Levels 9-12 | `Lvl-11` ... `Lvl-14` | work |
| Level 13 | `Lvl-15` | works (crash on leaving fixed, 5.2) |
| Level 14 | `Lvl-16` | works |
| Planet X | `Lvl-17` | works |
| The hub (the studio) | `Scene` | works; the ACME box can be added as a mod |
| Intro, finale, ending, credits | `Intro`, `Fend`, `Ending`, `Demos` | work (movies converted to MP4) |

## 5.2 Level 13: a crash when leaving it

**What happened:** leaving level 13 for the hub, the game stopped with a crash.

**The cause:** the game loads music and voice clips on a loader thread. When a level ends, it frees its music player.
On the Vita the memory card is slower than a PC's disk, so the loader thread was sometimes still opening a clip at
that moment, and then used the player that had just been freed. The original game never waits for its loader
threads; on a PC the timing simply never went wrong.

**The fix:** a count of running loader threads (`src/engine/stream_loaders.cpp`); the music player waits until it is 0
before it is freed.

## 5.3 Bonus level B1: a crash with the slingshot

**What happened:** pulling the elastic band only a little and letting go crashed the game.

**The cause:** the launch keeps `0x800000 ÷ distance` in a 16-bit number. For a short pull (a distance of 256 or less)
that number is too big and wraps round to a negative value, so the launch read its sine table *before* the table's
start. On a PC that memory exists and the jump was just a little odd; on the Vita it is not mapped, and the game
crashed.

**The fix:** the number is kept unsigned and capped, a distance of 0 is safe, and the table index is kept inside the
table (`src/objects/elastic.cpp`).

## 5.4 Level 7: a crash at a geyser

**What happened:** a lettuce or a sheep that fell into the jet of an always-running geyser crashed the game.

**The cause:** a geyser remembers its passenger only when a vortex hands it over; for anything else it looked at a
passenger that was not there. This mistake was already in the original PC game.

**The fix:** without a passenger there is no camera to give back, so nothing is asked (`src/objects/geyserout.cpp`).
The camera's glide also no longer divides by 0 when a second camera is asked for while it runs
(`src/objects/camera.cpp`). Fixed in version 1.3.

## 5.5 Level 3 and the mods

Level 3 is where most test mods were tried (the Crate, the Windmill, a bush brought from level 2). Its ground is not
at height 0: an object placed at height 0 is under the ground there, and an object that snaps to the ground then finds
none and disappears. Place such objects a little above the ground (for example height -100, since heights point down).

## 5.6 Everywhere: cut-scene bars

In every cut-scene the top row of the scene showed above the top black bar, because OpenGL lines up its pixels half a
pixel differently from Direct3D. The bars now reach one pixel past the screen's edges.
