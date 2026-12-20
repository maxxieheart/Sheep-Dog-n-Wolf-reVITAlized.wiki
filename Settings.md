# 8. Settings

[Home](Home) · previous: [Installing on the Vita](Installing-on-the-Vita) · next: [Trophies](Trophies)

The Vita has no command line and no launcher, so the port's own settings are read from a small text file,
**`ux0:data/sheepdogwolf/environment.txt`**, each time the game starts. The game's normal options (sound, music,
language ...) are in its menus as usual, and Rewooled's extra options are in the pause menu
(Start → Rewooled Settings).

## 8.1 environment.txt

The file is optional: without it, every setting has its default. Write one setting per line as `NAME=value`.
A line that starts with `#` is a comment and is ignored. Edit the file with VitaShell's text editor, or on the PC and
copy it back. A change is used from the next start of the game.

An example with every setting at its default:

```
# Settings for Sheep, Dog 'n' Wolf on the PS Vita. One NAME=value per line; # starts a comment.

# The speed overlay (frame times): 0 = hidden at the start. Select + L + R shows or hides it while you play.
SDW_PERF_OVERLAY=0

# Processor speed in MHz: 444 (fastest, the default) or 333 (the Vita's normal speed: longer battery life).
SDW_CPU_MHZ=444

# Graphics chip speed in MHz: 222 (fastest, the default), 166 or 111 (longer battery life).
SDW_GPU_MHZ=222

# 1 = Circle is the game's Cross and Cross its Circle (the Japanese layout).
SDW_SWAP_CROSS=0

# Extra options, e.g. start straight in a level:
# SDW_ARGS="--level=3"

# The freeze detector: no new picture for this many seconds = stop with a crash report. 0 = off.
SDW_FREEZE_SECONDS=30

# Keep Ralph further from walls: his collision box this many percent wider. 0 = the original game.
SDW_WALL_MARGIN=0
```

## 8.2 The settings one by one

| Setting | Values | Default | What it does |
|---|---|---|---|
| `SDW_PERF_OVERLAY` | 0 / 1 | 0 | 1 shows the speed overlay (frame times) from the start. **Select + L + R** shows or hides it at any time. |
| `SDW_CPU_MHZ` | 444 / 333 | 444 | The processor's speed. 333 is the Vita's normal speed and saves battery. |
| `SDW_GPU_MHZ` | 222 / 166 / 111 | 222 | The graphics chip's speed. Lower values save battery. |
| `SDW_SWAP_CROSS` | 0 / 1 | 0 | 1 swaps Cross and Circle (the Japanese layout). |
| `SDW_ARGS` | text in quotes | (none) | Extra start options, as on the PC's command line, e.g. `SDW_ARGS="--level=3"`. |
| `SDW_FREEZE_SECONDS` | seconds, 0 = off | 30 | The freeze detector, see [Troubleshooting](Troubleshooting). |
| `SDW_WALL_MARGIN` | 0-100 (percent) | 0 | Keeps Ralph further from walls (see 8.4). |

**About the clock speeds.** At the defaults (444 / 222) every level runs at 60 frames per second. With lower speeds
the quiet levels still reach 60, but busy places drop to about 45-50.

## 8.3 Starting in a level: SDW_ARGS

`SDW_ARGS="--level=N"` skips the title and starts in level folder `Lvl-NN`. This is handy for testing a mod.
The number is the **folder** number, which is not always the level number shown in the game:

| `--level=` | What it is |
|---|---|
| 0 | the tutorial |
| 5 | bonus level B1 |
| 10 | bonus level B2 |
| 17 | Planet X |
| -1 | the title screen |
| -2 | the intro |

The full list (the same as the level selector's, 8.7):

| Folder | Level | Folder | Level | Folder | Level |
|---|---|---|---|---|---|
| 0 | Level 0 (tutorial) | 6 | Level 5 | 12 | Level 10 |
| 1 | Level 1 | 7 | Level 6 | 13 | Level 11 |
| 2 | Level 2 | 8 | Level 7 | 14 | Level 12 |
| 3 | Level 3 | 9 | Level 8 | 15 | Level 13 |
| 4 | Level 4 | 10 | Bonus B2 | 16 | Level 14 |
| 5 | Bonus B1 | 11 | Level 9 | 17 | Planet X |

Remove the line (or put `#` in front of it) to start normally again. To change level while you play, the level
selector (8.7) is easier.

## 8.4 SDW_WALL_MARGIN

In the original game Ralph's collision box (the invisible box that stops him at walls) is narrower than his drawn
body, so part of him goes into walls. That is how the PC game behaves too, so by default nothing changes.

`SDW_WALL_MARGIN` makes the box wider by that many percent, so he stops a little earlier. **Try 20 to 50.** Too wide
can make narrow gaps or tight jumps harder; set it back to 0 if that happens. While Ralph climbs (trees, climbing
zones), the original box is kept so that climbing works as before.

## 8.5 Screen Percent

The pause menu's **Rewooled Settings** have a **Screen Percent** option: the size of the picture the game draws,
compared with the Vita's screen (960 x 544). Above 100 the game draws a larger picture and shrinks it, which looks a
little sharper but costs speed. **The new value is used from the next start of the game.**

| Screen Percent | Frames per second (measured on a Vita at the default clocks) |
|---|---|
| **100** (recommended) | 60 |
| 125 | 55-60, slightly sharper |
| 150 | 30-40 |
| 200 | 19-30 |

## 8.6 What is not in the Vita's pause menu

A few PC options make no sense on the Vita and are hidden there:

- the speaker mode;
- the control device (there is no keyboard to switch to);
- the **Controller setting** page: the Vita's buttons are fixed (`SDW_SWAP_CROSS` swaps Cross and Circle, 8.2);
- anti-aliasing (vitaGL has no multisampling).

Everything else (fog, texture filtering, outlines, Screen Percent ...) is there.

## 8.7 The level selector: Go to

The pause menu (**Start**) has a row **Go to: <level>**, below MODS. It takes you straight to any part of the game:

1. Press **Left** or **Right** on the row to choose: the **Hub**, **Level 0** to **Level 14**, **Bonus B1**,
   **Bonus B2**, **Planet X**, and the story scenes: the **Intro**, the **Finale** and the **Ending**.
2. Press **Cross**. The game asks *are you sure?*; say yes.
3. The game leaves the current level, as *Exit* does, and loads the chosen one.

Your **saved progress does not change**: going to a level does not unlock or complete anything. It is handy for
replaying a favourite level or for trying a mod.

## 8.8 Languages

The port has Rewooled's **language packs**: a pack adds a language to the game, or replaces one, without changing the
game's files. A pack is a folder of text files (and, if it has them, voices, a font and pictures).

- Put a pack's folder in **`ux0:data/sheepdogwolf/Languages/`** (make the folder if it is not there).
- Choose the language on the language wheel at the start of the game, or in the pause menu under **Rewooled
  Settings**: **Text Language** (used from the next level) and **Voice Language** (straight away; *Same as text*
  uses the voices that go with the text).

Packs are made on the PC from **your own copy of the game**, with the Rewooled launcher's *Language Export* or with
`langtool` (see [Building from source](Building-from-source), 11.5). How to make and translate one is in Rewooled's
[docs/language-packs.md](https://github.com/SDW-Community/Sheep-Dog-n-Wolf-Rewooled/blob/main/docs/language-packs.md).

A pack made from the game has the game's texts and often its voices in it: keep it to yourself, like the game.

### French, German and Dutch with their own voices

The PC game has French, German and Dutch **texts** but not their voices. The **PlayStation PAL (Europe) disc** has
the voices: its `VOICES.XA` holds six languages, of which channel 0 is French, channel 4 German and channel 5 Dutch
(its own language wheel shows only four of them). **The installer makes these packs for you** from your own PS1 PAL
disc image, with the wheel pictures redrawn and the sharper font (see [Installing on the Vita](Installing-on-the-Vita)).
By hand, with the PC build's `langtool`:

1. **Install the disc:** `langtool install <your PS1 PAL disc .bin> <a new folder>`. It installs the disc as the
   launcher would, with the voices of every language decoded to WAV files in `Voices/`.
2. **Name the two unknown voice folders.** The tool cannot tell what channels 4 and 5 are: rename
   `Voices/ch04_unknown` to `german` and `Voices/ch05_unknown` to `dutch`. The channels are in the order of the game's
   text languages: 0 French, 1 English, 2 Spanish, 3 Italian, 4 German, 5 Dutch.
3. **Export each language** from that folder: `langtool export <that folder> <n> <Languages/Name> <Name> voices`,
   with `n` = **0** for French, **4** for German, **5** for Dutch (`langtool list <that folder>` shows the numbers).
   The text comes from the PS1 files and is the same as the PC's. Each pack gets 104 voice files. The 43 lines that
   the game never plays are not on the PS1 disc, and that does not matter.
4. **Two fix-ups:**
   - The pack's name in `language.txt` must be saved as **UTF-8**. A name like *Français* typed in a command window
     can end up in another encoding: open the file in Notepad and save it as UTF-8.
   - The pack's `wheel.png` comes from the PS1's language wheel, which has 60-degree slices instead of the PC's
     90-degree ones, so the sheep look stretched. Redraw it to the PC's shape in a picture editor (the installer
     does this itself).
5. Copy the packs to `ux0:data/sheepdogwolf/Languages/` and choose them as above.

These packs are made entirely from your own copies of the games: never share them.

### The language wheel

The language wheel at the start of the game lists the packs first, then the game's own languages. It starts on
**English**: that is the language you get if you just let it go.

### A sharper font

The game's letters are small pictures, which look blocky on the Vita's screen. The port can use a **sharper font**,
four times larger, for every language, the game's own included:

1. Get the game's font as a language pack has it: export any language (8.8, or the launcher's *Language Export*)
   and take `font/font.png` and `font/characters.txt` from the pack.
2. On the PC: `python tools/font_hd.py font.png <a new folder>/font.png`. It enlarges the letters four times with
   Scale2x, a pixel-art enlarger that smooths diagonal edges without blurring.
3. Put the new `font.png` and the same `characters.txt` in **`ux0:data/sheepdogwolf/Font/`**.

Without that folder the game's own font is used. The font is made from your copy of the game: keep it to yourself.
