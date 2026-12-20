# 7. Installing on the Vita

[Home](Home) · previous: [What the port adds](What-the-port-adds) · next: [Settings](Settings)

**The easy way:** the installer, `SheepDogWolfVitaInstaller.exe` (Windows 10 or 11), does 7.3 and 7.4 for you from
your own copies of the game: choose your PC game (a CD image, the CD drive or a folder), and if you have them the
PlayStation Europe and USA discs and the downloaded `SheepD3D.vpk`, then press **Make**. Copy the `sheepdogwolf`
folder it makes into `ux0:data/` and install `SheepD3D.vpk`. You still need 7.5 (`libshacccg.suprx`). The steps below
are the same work by hand.

## 7.1 What you need

- A PS Vita (or PS TV) with homebrew enabled (HENkaku / Ensō) and **VitaShell**. The port was tested on firmware 3.60.
- **Your own copy of the PC game** *Sheep, Dog 'n' Wolf* (PAL PC version), installed on a Windows PC. The port was
  made and tested with the PAL CD version (`SheepD3D.exe`). Other PC versions may work but were not tested.
- **`libshacccg.suprx`** in `ur0:data/` (see 7.5).
- About 520 MB free on the memory card for the game files (most of it is the voices).
- Optional: **ffmpeg** on the PC, to convert the movies (7.4).
- Optional: the **NoTrpDrm** plugin, for the trophies (see [Trophies](Trophies)).

The port does not contain the game, and this wiki does not say where to get it: use a copy you own.

## 7.2 Install the bubble

1. Copy `SheepD3D.vpk` to the Vita (for example to `ux0:data/`), with VitaShell's FTP or USB mode.
2. In VitaShell, select the file and press Cross to install it. Accept the extended permissions question.
3. A bubble called *Sheep, Dog 'n' Wolf* appears on the home screen (title ID `SDWR00001`).

The `.vpk` holds only the port's program and its bubble icon. Installing a newer `.vpk` over an older one keeps your
saves: they are not in the bubble but in `ux0:data/sheepdogwolf/saves/`.

## 7.3 Copy your game files

On the PC, open the folder where the game is installed (the one with `SheepD3D.exe` in it). Copy these five folders
to the Vita, into **`ux0:data/sheepdogwolf/`** (make the folder if it is not there):

| Folder | What is in it |
|---|---|
| `Bonus` | the bonus level data |
| `Levels` | every level, the map screens, the movies (`Levels/Demos`) |
| `Musics` | the music |
| `References` | shared pictures, fonts and texts |
| `Voices` | the spoken lines |

You do not need `SheepD3D.exe`, the `.dll` files, `Indeo`, `Install` or `Extras`.

When you are done, the card looks like this:

```
ux0:data/sheepdogwolf/
    Bonus/
    Levels/
        Demos/
        Lvl-00/ ... Lvl-17/
        Scene/  Wheel/ ...
    Musics/
    References/
    Voices/
    environment.txt      (optional: the settings, see the Settings page)
    Mods/                (optional: data mods, see the Mods page)
    Languages/           (optional: language packs, see the Settings page)
    Font/                (optional: a sharper font, see the Settings page)
```

The game makes `saves/`, `log.txt` and `log-previous.txt` there itself.

## 7.4 The movies (optional)

The PC game's movies (`Levels/Demos/*.BVS`) are AVI files in the old *Indeo 5* format, which nothing on the Vita can
play. Converted once to **H.264 MP4** and put beside the originals, they play with the Vita's own video decoder.
Without them the movies are simply skipped and the game works as normal.

On the PC, in the game's `Levels\Demos` folder, run for each `.BVS` file (ffmpeg can read Indeo 5):

```powershell
ffmpeg -i intro0.BVS -c:v libx264 -profile:v main -level 3.1 -pix_fmt yuv420p -c:a aac -ar 48000 -ac 2 intro0.mp4
```

Do the same for every other `.BVS` file in that folder (`intro1`, `intro2`, `credits` ...), keeping each name and only
changing the ending to `.mp4`. Then copy the `.mp4` files to `ux0:data/sheepdogwolf/Levels/Demos/` on the Vita.

The movies are drawn 4:3 in the middle of the screen with black bars. **Start** or **Cross** skips a movie.

Keep the converted movies to yourself: they are made from your copy of the game.

## 7.5 libshacccg.suprx

The port draws with **vitaGL**, which compiles its shaders on the Vita at start-up. For that it needs the system's
shader compiler, `libshacccg.suprx`, in **`ur0:data/`**. Many other vitaGL homebrew games need the same file, so it may
already be there.

If it is not there, the usual way is to extract it from your own Vita's system files with the homebrew tool
**ShaRKF00D** (it puts the file in `ur0:data/` for you). Without it the game starts but cannot draw anything.

## 7.6 First start

Start the bubble. The first start takes a few seconds longer while the shaders are compiled. You should see the
intro movies (if converted), then the title screen.

If the game closes or freezes, look at [Troubleshooting](Troubleshooting): `ux0:data/sheepdogwolf/log.txt` usually
says why.

## 7.7 Controls

The Vita's buttons work like a PlayStation controller's (Cross, Circle, Square, Triangle, L, R, Select, Start, the
D-pad and the left stick), so the game plays as it does with a pad on the PC. In addition:

| Buttons | What they do |
|---|---|
| Start | the pause menu (with Rewooled's settings and the MODS page) |
| Select + L + R | show or hide the speed overlay |
| Start or Cross during a movie | skip it |
| PS button | the system's menu; the game pauses and carries on when you come back |

The buttons are fixed on the Vita: the PC's *Controller setting* page is left out of the pause menu. The one change
you can make is `SDW_SWAP_CROSS=1` in `environment.txt`, which swaps Cross and Circle (the Japanese layout), see
[Settings](Settings).
