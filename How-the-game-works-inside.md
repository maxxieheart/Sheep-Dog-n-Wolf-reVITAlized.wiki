# 4. How Sheep, Dog 'n' Wolf works inside

[Home](Home) · previous: [Testing on the Vita](Testing-on-the-Vita) · next: [Level by level](Level-by-level)

A short tour of the game's files and engine, as far as the port and the mods need it. Rewooled's own documentation and
[sdw_re_stuff](https://github.com/uhwot/sdw_re_stuff) go much further.

## 4.1 The game's folders

| Folder | What is in it |
|---|---|
| `Levels/` | one folder per level (`Lvl-00` ... `Lvl-17`), the hub (`Scene`), the language wheel (`Wheel`), the intro, finale and ending, and the movies (`Demos`) |
| `Musics/`, `Voices/` | the music, and the spoken lines in each language |
| `References/` | shared pictures, fonts and texts |
| `Bonus/` | the bonus gallery's pictures (`.sdw` files, JPEG pictures inside) |

The level **folder** numbers are not the numbers the game shows: the bonus levels sit between the others (folder 5 is
B1, folder 10 is B2), so folder 6 is Level 5, folder 16 is Level 14 and folder 17 is Planet X.

## 4.2 A level's files

| File | What it holds |
|---|---|
| `.WAR` | the level: a table of resources (objects, models, animations, collision), each with a type and an offset |
| `.DAV` | its textures, in pages |
| `.SND` | its sound bank |
| `.MLT` | its texts (signs, map-screen names and help), in every language |

Rewooled keeps the links inside a loaded `.WAR` as 32-bit **offsets from the start of the file**, not as addresses.
This matters for mods: a model imported from another level must be copied into the level's own loaded block, so its
links can be moved to match (see [Mods](Mods), 10.7).

## 4.3 Objects and classes

Every object in a level is a record with a **class** (Ralph, Sam, a sheep, a signpost, a bush, a door ...) and
**designer properties**: the settings the level designers gave it, such as a signpost's text number (`TEXTNUM`) or a
door's level (`LEVELNUMBER`). There are 1,189 named properties in all; `tools/mod_props.py` lists them for mods.

Some classes snap to the ground when the level loads: they look for the ground **below** themselves. In the level
files the height axis points down, so such an object must start a little above the ground, or it falls through.

## 4.4 Things found in the files

Reading the files and both decompilations turned up things the game has but never uses:

- **43 dubbed voice lines** in every language that nothing plays (cut scene lines, second takes).
- **Unused models and animations**: a folding screen, a tree-stump platform, a pipe cannon, a cage, a palm tree; Sam
  skiing, Ralph squashed and frozen, sheep that sleep. A data mod can show the models with `import`.
- **14 object classes with working code that no level uses** (torches, water mines, lava, sign tips, a balance ...).
- **Sign texts no sign shows**, and a level-skip cheat that also works on the Vita.
- **On the PlayStation version**: an ACME training box in the hub with a door back to the tutorial (see
  [Mods](Mods), 10.8), and six voice languages on the disc where its wheel offers four (see [Settings](Settings), 8.8).
- **A bug in the PC game's files**: one Brazilian Portuguese voice file has a space before `.wav`, so one of
  Marvin's lines on Planet X is silent. Renaming the file fixes it.

There are no hidden levels, no debug menu and no password system.
