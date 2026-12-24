# 10. Mods

[Home](Home) · previous: [Trophies](Trophies) · next: [Building from source](Building-from-source)

The port reads **data mods** in the format of [sdw-decomp](https://github.com/SDW-Community/sdw-decomp), the
SDW-Community's other decompilation of the game, which also has a 3D level editor for making them. A data mod is a
folder of text files (and sometimes models or replacement files): it changes what is in a level, not the game's
program. That is why it can work on the Vita.

**Code mods (`.dll` files) cannot run on the Vita** (see 10.6).

## 10.1 Where mods go

| Where | Folder |
|---|---|
| On the Vita | `ux0:data/sheepdogwolf/Mods/<ModName>/` |
| On the PC (Rewooled, and where the level editor saves) | `<your game folder>\Mods\<ModName>\` |

A mod folder can hold:

```
<ModName>/
    mod.txt                  optional: the mod's name and description
    levels/<Level>.txt       changes to one level (Lvl-00 ... Lvl-17, Scene, Wheel ...)
    files/<path>             files used instead of the game's own, e.g. files/Levels/Lvl-03/Lvl-03.SND
    <model>.WAR ...          the mod's own models, if it has any (made by make_model.py, see 10.4)
```

Mods are applied in the alphabetical order of their folder names. When two mods replace the same file, the last one
wins.

## 10.2 Switching mods on and off: Start → MODS

In the game, press **Start**, choose **MODS** (just below Rewooled Settings). There is one row per mod folder, with
the levels each mod changes. Press **Left** or **Right** on a row: **YES** = on, **NO** = off.

- The level you are playing keeps what it loaded: the choice is used **from the next level you start**.
- Switching a mod off renames its folder so that the name starts with a dot (`MyMod` → `.MyMod`). You can do the same
  by hand in VitaShell, or move the folder out of `Mods`, or delete it.
- The page shows at most 12 mods. With none it says *No mods in the Mods folder*.
- The page's texts are in English only.

## 10.3 What is supported

The port supports sdw-decomp's level patch lines in two stages:

**Stage 1: changes inside a level**

| Line | What it does |
|---|---|
| `<res> pos / move / rot ...` | place, move or turn an object |
| `<res> model <res>` | show another model of the same level |
| `<res> prop <NAME> <value>` | change an object's setting (for example a signpost's `TEXTNUM`) |
| `<res> remove` | leave the object out. One that others still need (a switch's gate, an actor of a cut-scene) leaves the world but stays known to them; Ralph cannot be removed (since 1.3; in 1.0 it crashed the level) |
| `new <name> from <res>` | a copy of an object of the same level |
| `text <class> "..."` | a class's name and help text on the map screen |
| `text <class> <n> "..."` | a sign's text |
| `files/...` | replacement sounds, music, voices, textures or level files |

**Stage 2: things from elsewhere**

| Line | What it does |
|---|---|
| `import <name> from <Level> <res>` | a model of another level, with its textures and animations |
| `import <name> from mod:<file> <res>` | a model of the mod's own (made from an `.obj` file); show it with `<obj> model <name>` |
| `new <name> from <Level> <res>` | a whole object of another level: its model, the animations the characters need with it (for example Ralph hiding in a bush), its sounds, the extra models it needs (Ralph in the bush) and its name and help on the map screen |

**Not yet supported:** `sound <id> from <Level>`, and the inventory picture of an item that comes from another level.
Lines the port cannot apply are skipped and named in `log.txt` (see 10.5).

## 10.4 Making a mod with the level editor

The level editor belongs to sdw-decomp and runs on the PC (in your web browser). In short:

1. Get [sdw-decomp](https://github.com/SDW-Community/sdw-decomp) and follow its own `GETTING_STARTED.md` and
   `MODDING.md`. It needs Python and **your own copy of the game**.
2. Start the editor (`SDW Level Editor.bat` in sdw-decomp). It opens in your browser.
3. Pick a level and *A new mod...*, give the mod a name, and open it.
4. Move, copy, change or remove objects, or change a sign's text. Save with **Ctrl+S**.
5. Try it on the PC (Rewooled or sdw-decomp read the same `Mods` folder), then copy the mod's folder to
   `ux0:data/sheepdogwolf/Mods/` on the Vita.

Your own 3D models: sdw-decomp's `tools/make_model.py` turns an `.obj` file into a model file the mod can `import`
with `mod:<file>`. sdw-decomp's example mods **Crate** and **Windmill** (both for level 3) are made this way and work
on the Vita.

**A tip about heights.** In these files the height axis points **down** (a smaller number is higher), and an object
that drops to the ground looks for the ground *below* itself. Give such an object a height a little above the
ground (for example `-100`), or it falls through and is not seen.

## 10.5 If a mod does not work

Open `ux0:data/sheepdogwolf/log.txt` after playing the level and look for lines that start with
`SheepD3D: mods:`. For each level a patch says how many changes it applied, and for each line it could not apply,
which line and why. Things to check:

- Is the folder in `ux0:data/sheepdogwolf/Mods/`, and does its name **not** start with a dot (Start → MODS shows YES)?
- Is the level file named after the level's folder (`levels/Lvl-03.txt`, not `Level 3.txt`)?
- Did you start a **new** level after switching it on?
- Is the object really where you think (see the height tip above)?

## 10.6 What cannot work on the Vita

- **Code mods.** Some sdw-decomp mods (for example *SpeedHoney* or *InfiniteRocket*) come with a `.dll`: a piece of
  Windows program that changes the game's code. The Vita cannot load Windows programs, so these mods do nothing
  there. Only their data part, if they have one, is used.
- The few patch lines in 10.3 that are "not yet supported".

## 10.7 How it works inside (for developers)

- `src/engine/mods/levelpatch.c` is sdw-decomp's level patcher (MIT licence, see `LICENSE-sdw-decomp.txt` beside it),
  almost unchanged. `mods.cpp` connects it to Rewooled: it finds the mods, makes room for the patches when a level's
  `.WAR` file is loaded, redirects file opens to `files/`, and runs the patch before the level starts.
- Rewooled keeps the links inside a level file as offsets from the start of the loaded file. So an `import`ed model
  from another level is read **into** the level's own loaded block (after the room for the patches), and its links
  are moved to match.
- Imported meshes are built from the other level's file, and their texture pages are added to the level's own.
- Sounds of objects from other levels are found from tables made from the source code (`tools/mod_sounds.py`,
  `tools/mod_exports.py`, `tools/mod_props.py` make the `.inc` files in `src/engine/mods/`).

## 10.8 Example: the ACME training box from the PlayStation hub

The PlayStation (USA) version's hub has something the PC hub lacks: a box at the start, the **ACME training box**,
with a door inside it back to Level 0 (the ACME Training Zone), so the tutorial can be replayed. The mod
**AcmeTraining** brings the box (three pieces of the PS1 hub's scenery) and its door into the PC hub. It works on the
Vita.

**The mod cannot be shared as a download**, because its model file is the PlayStation hub's own file. Each player
makes it from **their own** PS1 USA disc. **The installer does it for you**: give it your *Sheep Raider* (PlayStation,
USA) disc image and it makes `Mods/AcmeTraining` (see [Installing on the Vita](Installing-on-the-Vita)). The steps
below are the same work by hand, for someone at ease with a hex editor or a small script.

1. **Get the PS1 hub's files.** With the PC build's `langtool` (see [Building from source](Building-from-source),
   5.5): `langtool install <your PS1 USA disc .bin> <a new folder>`. Among the levels it copies is the hub,
   `Levels/Scene/Scene.WAR` and `Scene.DAV`.
2. **The model file.** Copy that `Scene.WAR` to `Mods/AcmeTraining/models/ps1scene.WAR`. In its resource table, the
   32-bit entry of resource *n* is at `0x10 + 4 × n`. For resources **301, 133 and 143**, change the type in the top
   byte from `0x0B` to `0x43` and keep the lower 24 bits (the offset) as they are.
3. **The textures.** Convert the PlayStation picture file to the PC's layout with the PC build's `psxdav_convert`:
   `psxdav_convert <the PS1 Scene.DAV> Mods/AcmeTraining/models/ps1scene.DAV`.
4. **The box itself (resource 301 only).**
   - Its points are stored around the hub's origin. Move them to the box's own centre: subtract **x -733** and
     **z 1740** from every point. The point table's offset is the record's word 0, the number of points is a 16-bit
     value at +8, and each point is 8 bytes.
   - Give it something solid to stand against (the PC hub's ground has none there): at the end of the file, at a
     4-byte boundary, append a box list `u32 1`, `u32 0` (flags), `s16 -187, -312, -22` (minimum x, y, z),
     `s16 188, 0, 194` (maximum), which is the PS1 hub's own collision for the box. Write the offset of that list into the
     record's word 3 (at +0x0C).
5. **The level patch**, `Mods/AcmeTraining/levels/Scene.txt`:

```
import acmebox from mod:models/ps1scene 301
import acmemark1 from mod:models/ps1scene 133
import acmemark2 from mod:models/ps1scene 143
new box from Lvl-03 114
box model acmebox
box pos -733 0 1740
box rot 0 0 0
new mark1 from Lvl-03 114
mark1 model acmemark1
mark1 pos 0 0 0
mark1 rot 0 0 0
new mark2 from Lvl-03 114
mark2 model acmemark2
mark2 pos 0 0 0
mark2 rot 0 0 0
new door0 from 16
door0 prop LEVELNUMBER 0
door0 pos -736 0 1704
door0 rot 0 0 0
```

What the lines do: the three pieces are imported from the mod's own file. Each is shown by a copy of a plain scenery
object (object 114 of Level 3). The box stands at its centre and the floor markings at the hub's origin. Then a copy
of hub door 16 is set to lead to Level 0 and placed inside the box. The PS1 hub has that door too, but the game never
draws it.

6. Copy the `AcmeTraining` folder to `ux0:data/sheepdogwolf/Mods/`, start the hub, and walk into the box. If you have
   finished the training zone before, going back in earns the trophy *Back to School*.

**Keep the mod to yourself**: `ps1scene.WAR` and `.DAV` are the PlayStation game's files.
