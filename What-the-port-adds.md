# 6. What the port adds

[Home](Home) · previous: [Level by level](Level-by-level) · next: [Installing on the Vita](Installing-on-the-Vita)

Everything the original PC game does not have. Rewooled's own additions (its settings page, language packs, sharper
renderers) are there too; this page is about what the Vita port adds on top.

## 6.1 Playing on a handheld

- The Vita's buttons as a PlayStation pad, with Cross and Circle swappable (`SDW_SWAP_CROSS`).
- **60 frames per second** at the default settings, with **Screen Percent** for a sharper picture at some speed.
- **Clock settings** (`SDW_CPU_MHZ`, `SDW_GPU_MHZ`) to save battery.
- The **movies** on the Vita's own video decoder.
- Sleep and resume, and the PS button, work as in any Vita game.
- Options that do nothing on the Vita (speaker mode, control device, controller set-up page, anti-aliasing) are left
  out of its menu.

See [Settings](Settings).

## 6.2 In the pause menu

- **MODS**: switch each data mod on or off (see [Mods](Mods)).
- **Go to**: go straight to the hub, any level, the bonus levels, Planet X, or the intro, finale and ending, without
  changing your saved progress (see [Settings](Settings), 8.7).

## 6.3 Data mods

sdw-decomp's data mods work on the Vita: moving, copying, removing and changing objects, new sign texts, replacement
files, models imported from other levels or made from `.obj` files, and whole objects brought from other levels with
their animations and sounds. Code mods (`.dll`) cannot run on the Vita. See [Mods](Mods).

## 6.4 Trophies

20 trophies of the port's own, with the NoTrpDrm plugin, with badge pictures drawn by the port. For a personal build,
a trophy pack with pictures from your own game's bonus gallery can be made. See [Trophies](Trophies).

## 6.5 Languages and the font

- **Language packs** (Rewooled's), in `ux0:data/sheepdogwolf/Languages/`.
- **French, German and Dutch with their own voices**, made from your own PlayStation PAL disc.
- The language wheel starts on **English**, with the packs first.
- An optional **sharper font**, four times larger, for every language.

See [Settings](Settings), 8.8.

## 6.6 Optional choices

- **Ralph and walls** (`SDW_WALL_MARGIN`): in the original, part of Ralph goes into walls. An optional wider collision
  box keeps him further away, but not while he climbs, so climbing works as before. Off by default.
- **No Gallery page.** A gallery of the music, the unused voice lines and the movies was made, then left out of the
  menu; its code is kept.

## 6.7 The installer

`SheepDogWolfVitaInstaller.exe` makes the Vita's whole data folder from your own copies: the PC game's data, the
movies converted to MP4, the default settings and the Brazilian voice file's name fixed; with the PlayStation Europe
disc the French, German and Dutch packs and the sharper font; with the PlayStation USA disc the ACME box mod; and with
the downloaded `.vpk` your own copy with the game's pictures. See [Installing on the Vita](Installing-on-the-Vita).

## 6.8 Packaging

- The bubble is called **Sheep, Dog 'n' Wolf reVITAlized** (title id `SDWR00001`).
- The public `.vpk` has pictures of its own, with no game art: lu9's knife-and-fork icon as the bubble, and a LiveArea
  with a sunny field, sheep and the title. Your own build can use pictures from your game instead (`vita/local/`).
- A **freeze detector** and a **crash-report tool** (see [Troubleshooting](Troubleshooting)).
