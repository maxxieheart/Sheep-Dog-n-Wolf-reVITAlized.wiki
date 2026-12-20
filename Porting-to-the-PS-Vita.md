# 2. Porting to the PS Vita

[Home](Home) · previous: [How this port was made](How-this-port-was-made) · next: [Testing on the Vita](Testing-on-the-Vita)

What the Vita is like to port to, and the traps met on the way.

## 2.1 The machine in one paragraph

The Vita has a 4-core ARM Cortex-A9 processor (normally 333 MHz, up to 444 MHz for homebrew), a PowerVR SGX543MP4+
graphics chip, 512 MB of main memory plus 128 MB of video memory (CDRAM), and a 960 × 544 screen. It is a **32-bit**
machine, and unlike a PC its processor is strict about where numbers sit in memory. Homebrew runs through HENkaku /
Ensō; games are installed as `.vpk` packages and keep their data in `ux0:data/`.

## 2.2 The two real-hardware bugs Vita3K did not show

- **A crash at start-up: numbers in the wrong place.** The game reads the controller's calibration as floating-point
  numbers straight out of a loaded file, at an address that is not a multiple of 4. A PC does not mind, and neither
  does Vita3K; the Vita's processor stops the program. The numbers are now copied out first (`input_mgr.cpp`), and two
  scratch buffers that structures are laid over are aligned to 16. A static check of every such cast followed.
- **A freeze after a while: threads that never ended.** The game starts a short thread for every voice line. On the
  Vita, SDL2's `SDL_DetachThread` does nothing, so every finished thread kept its memory until no new thread could be
  made and the game waited for ever. The port now frees finished threads itself (`win32_sdl2_compat.cpp`).

## 2.3 vitaGL and its traps

The renderer is the Switch port's OpenGL ES 3 renderer, run on vitaGL. What had to change:

- **Shaders in GLSL ES 1.00.** vitaGL compiles shaders on the console with the system's compiler
  (`libshacccg.suprx`), which takes GLSL ES 1.00 only, not 3.00.
- **Missing functions.** vitaGL has no `glTexStorage2D` and no multisampled targets; `gl_api.h` has stand-ins, and
  anti-aliasing is left out of the Vita's menu.
- **Render targets are made once.** Rebuilding them during the game (changing Screen Percent) crashed vitaGL's garbage
  collector on the console. They are now made at start-up, and a new Screen Percent is used from the next start.
- **Stale errors.** A GL error left behind by the movie player made the next level's textures fail; errors are now
  cleared before a texture is made.
- **`vglInit` sizes.** A non-zero answer from vitaGL's start-up means "fell back to a smaller size", not success.
- **Half a pixel.** OpenGL's pixels do not line up with Direct3D's the way the game expects, so the top row of the
  scene showed above the cut-scene bars. The bars now reach one pixel past the screen's edges.

## 2.4 Speed

At the default clocks (CPU 444 MHz, GPU 222 MHz) every level runs at **60 frames per second** at Screen Percent 100.
Measured on the console:

| Screen Percent | Frames per second |
|---|---|
| 100 | 60 |
| 125 | 55-60 |
| 150 | 30-40 |
| 200 | 19-30 |

With the system's normal clocks (333 / 166 or lower) the busy places drop to about 45-50.

## 2.5 Threads and loading

- The game loads music and voices on a loader thread. The Vita's memory card is slower than a PC's disk, which showed
  a bug the PC never hit: leaving level 13, the level freed its music while the loader was still opening a clip. The
  game now waits for running loaders (`stream_loaders.cpp`).
- Loader threads get 256 KB stacks.

## 2.6 Movies

The PC game's movies are AVI files in **Indeo 5**, which nothing on the Vita decodes. They are converted once on the
PC to **H.264 MP4** (ffmpeg) and played with the Vita's hardware decoder, **SceAvPlayer** (`movie_vita.cpp`):

- the decoded frames are shown without a copy, through a vitaGL texture pointed at each new frame, 4:3 with black bars;
- the sound goes to the system's music port from a thread of its own, beside the game's SDL2 sound;
- on the real Vita **the decoder needs its own video-memory blocks**: it gives no frames from vitaGL's pool, so vitaGL
  leaves 24 MB of CDRAM free for it (Vita3K did not show this);
- the AvPlayer handle is an address, and 0 means failure.

## 2.7 Sound and input

- Sound is the Switch port's SDL2 audio and `.wav` code, unchanged.
- The buttons are read with `SceCtrl` and given to the game as a PlayStation pad. Cross and Circle can be swapped
  (`SDW_SWAP_CROSS`). The PC's controller set-up page is left out on the Vita.
- **Select + L + R** shows the speed overlay; the PS button pauses the game and it carries on when you come back.

## 2.8 Packaging: VPK, bubble, LiveArea, trophies

- **Bubble and LiveArea pictures must be 8-bit indexed PNGs** (256 colours), or the home screen shows them white.
  The system draws its start gate over the top middle of the LiveArea background.
- The `.vpk` uses `vita/local/` pictures when they are there (your own, from the game), else the public ones.
- **Trophies** need the NoTrpDrm plugin and an unencrypted `TROPHY.TRP`. The system's trophy set-up dialog must run
  before any unlock, and it failed when asked at start-up (`0x80020436`): it now runs once the screen is up, with
  the frame loop letting the system draw it.
- **Never delete a trophy set's folders on the Vita.** The system keeps a hidden record and then refuses that set
  for good ("data is corrupt"). To change trophy pictures, use a new id (that is why the id is `NPWR97471`).

## 2.9 Design lessons

1. **Try it on the PC first, then in Vita3K, then on the Vita.** The OpenGL renderer and the 32-bit build were both
   made to work on the PC before the first Vita build.
2. **Vita3K is a help, not a judge.** Alignment faults, thread limits, decoder memory and clock speeds all behave
   differently on the console.
3. **Make problems leave evidence.** The log, the freeze detector and the crash-report tool turned every real-Vita
   problem into a file that says where it happened.
4. **Change as little of the game as possible.** Each fix touches the fewest lines that solve it, with a comment.
