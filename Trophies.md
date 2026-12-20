# 9. Trophies

[Home](Home) · previous: [Settings](Settings) · next: [Mods](Mods)

The port has **20 trophies** of its own, earned as you play and shown by the Vita's own trophy system (the little note
in the corner, and the Trophies app).

## 9.1 What you need: NoTrpDrm

The Vita normally takes trophies only from signed games. Homebrew trophies need Rinnegatamante's
**[NoTrpDrm](https://github.com/Rinnegatamante/NoTrpDrm)** plugin:

1. Copy `NoTrpDrm.suprx` to `ux0:tai/` on the Vita.
2. In `ux0:tai/config.txt`, add the line `ux0:tai/NoTrpDrm.suprx` under the `*main` section (follow the plugin's own
   instructions if they say otherwise).
3. Reboot the Vita.

The first time the game starts with the plugin, the system shows its trophy set-up for a moment. Without the plugin
the game plays as normal, only without trophies (`log.txt` says so once).

## 9.2 The trophies

| Grade | Trophy | How to earn it |
|---|---|---|
| Platinum | Master Sheep Thief | Earn every other trophy. |
| Bronze | Welcome to ACME | Finish the ACME Training Zone. |
| Bronze | First Steal | Finish Level 1. |
| Silver | Halfway There | Finish Level 7. |
| Gold | The Last Sheep | Finish Level 14. |
| Gold | Lost in Space | Finish Planet X. |
| Silver | Secret Passage | Finish the secret level B1. |
| Silver | Another Secret | Finish the secret level B2. |
| Silver | Against the Clock | Beat 5 bonus clocks. |
| Gold | Master of Time | Beat all 16 bonus clocks. |
| Bronze | Bushwhacker | Hide in a bush. |
| Bronze | Wolf in Sheep's Clothing | Wear the sheep costume. |
| Bronze | What's Up, Doc? | Wear the rabbit costume. |
| Bronze | Spooky | Wear the ghost costume. |
| Bronze | Lift-Off | Ride a rocket. |
| Bronze | Patron of the Arts | Buy something in the bonus shop. |
| Silver | Big Spender | Buy everything in the bonus shop. |
| Bronze | That's All, Folks! | Watch the credits. |
| Silver | Outran Gossamer | Beat Gossamer at the end of Level 10. |
| Bronze | Back to School | Return to the ACME Training Zone after finishing it. |

## 9.3 Good to know

- Earned trophies are also kept in `ux0:data/sheepdogwolf/trophies.txt` and sent to the system again at every start,
  so none is lost if the system could not take one at the time (for example before NoTrpDrm was installed).
- Trophies earned with the level selector (Start → Go to) count too.
- On the PC, trophies are only written in the log.

## 9.4 For developers

- `src/engine/trophies.cpp` decides when a trophy is earned and keeps `trophies.txt`; the ids **must stay in their
  order**. `src/platform/vita/trophy_vita.cpp` hands them to the system on a thread of its own; the system's set-up
  dialog runs once the screen is running (asked at start-up it failed) while the frame loop lets the system draw it.
- `tools/sdw_trophies.py` writes the pack `vita/sce_sys/trophy/NPWR97471_00/TROPHY.TRP` (an unencrypted version-2
  TRP, in the layout of withLogic's Vita TRP Builder) with the names, the tasks and the badge pictures, which the script draws
  itself: there is no game art in the pack. `python tools/sdw_trophies.py --check <TRP>` lists a pack and checks it.
  Rebuild the `.vpk` afterwards.
- The communication id `NPWR97471` is made up, not a real PSN title's.
- For a **personal** build, `python tools/sdw_trophies_art.py <your game folder>` makes a trophy pack with pictures
  from your own copy's bonus gallery (`Bonus/*.sdw`), each framed in its trophy's colour. It writes
  `vita/local/trophy/TROPHY.TRP`, which the build uses instead of the badges when it is there. Like everything in
  `vita/local/`, it is never committed and must not be shared.
- The id was `NPWR97470` before. It was changed because a Vita on which that set's trophy folders had been deleted
  kept a hidden record of it and refused to set it up again ("data is corrupt", NP-10229-4).
