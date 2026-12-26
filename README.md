<p align="center"><img src="docs/banner.svg" alt="The Force Unleashed II, from the Wii to Windows" width="100%"></p>

<p align="center">
  <a href="https://github.com/philippberk3l-ops/tfu2-wii-pc-port/releases/latest"><img src="https://img.shields.io/github/v/release/philippberk3l-ops/tfu2-wii-pc-port?label=latest%20version&color=2f81f7" alt="Latest version"></a>
  <a href="https://github.com/philippberk3l-ops/tfu2-wii-pc-port/releases"><img src="https://img.shields.io/github/downloads/philippberk3l-ops/tfu2-wii-pc-port/total?label=downloads&color=2ea043" alt="Total downloads"></a>
  <img src="https://img.shields.io/badge/Windows-64--bit-555" alt="For 64-bit Windows">
</p>

<p align="center">
  <b><a href="https://github.com/philippberk3l-ops/tfu2-wii-pc-port/releases/latest">Download</a></b> ·
  <a href="#play-in-three-steps">Install</a> ·
  <a href="#controls">Controls</a> ·
  <a href="#something-not-working">Help</a> ·
  <a href="CHANGELOG.txt">What's new</a>
</p>

# TFU2 Wii PC Port

Play the Wii version of **Star Wars: The Force Unleashed II** as a native Windows program. You don't need an emulator or a Wii Remote. It's a work in progress: it's playable, but not every part has been played through yet.

> [!IMPORTANT]
> **You need your own copy of the game.** No game files are included, and none will ever be provided.

## Play in three steps

1. **Extract your own disc** with [Dolphin](https://dolphin-emu.org): right-click the game > Properties > Filesystem > right-click the disc > *Extract Entire Disc*.
2. **Put [TFU2PC.exe](https://github.com/philippberk3l-ops/tfu2-wii-pc-port/releases/latest) in that folder**, the one with `sys\main.dol` in it.
3. **Double-click it and press LAUNCH** (or START on a controller).

The first start builds the game on your PC. That takes about 10 minutes or more. After that it starts in seconds.

| You need | |
|---|---|
| Game | The US Wii version (SFUE64) |
| Processor | One with AVX2: Intel Core 4th generation (2013) or newer, AMD from 2015 on, every Ryzen |
| Disk | A few GB free |
| Anything else | No, the exe brings the rest |

## What you get

- **Controls.** Keyboard and mouse, or an Xbox, PlayStation or Switch controller, with a button for each Force power.
- **Several players on one PC.** Join a multiplayer match with a second controller, or with the keyboard and mouse.
- **Duel bots.** Up to three duel bots join your multiplayer matches and pick their own characters.
- **Cheats.** Open costumes, crystals, levels, multiplayer characters and more in the launcher's Settings, Cheats. All off by default.
- **Working saves and movies.**
- **Sharper pictures**, if you like: [make an HD texture pack](#good-to-know) from your own copy.

## Controls

Press **F1** in the game to show or hide the help bar with your buttons.

| Action | Xbox | PlayStation |
|---|---|---|
| Jump (twice: double jump) | A | Cross |
| Attack | X | Square |
| Force push | B | Circle |
| Force lightning (hold) | Y | Triangle |
| Force grip (hold, let go to throw) | RT | R2 |
| Block (hold) | LT | L2 |
| Force dash | LB | L1 |
| Saber throw | LT + X | L2 + Square |
| Force repulse | LT + B | L2 + Circle |
| Mind trick | LT + Y | L2 + Triangle |
| Move / camera | Left / right stick | Left / right stick |

Switch controllers use the buttons in the same places. On the keyboard, move with WASD, strike with the left mouse button and block with the right one. The console window lists every key when the game starts. **F11** switches full screen.

**More players:** whoever presses first is player 1. Others join with **Back + Start** together on a controller, or **left click + Space** on the keyboard and mouse. With duel bots on, a new player takes a bot's place.

## Something not working?

**The window closed and came back by itself.** That's normal up to version 0.1.3. The game reached code that wasn't translated yet, so the port is building it in. Leave TFU2PC.exe open and it starts the game again.

**The picture is black.** Get the [latest version](https://github.com/philippberk3l-ops/tfu2-wii-pc-port/releases/latest): this was fixed in 0.1.2.

**It's slow.** 3D scenes are drawn by the processor, so big scenes can be slow on some PCs. The Intel graphics setting can be even slower.

**Windows warns about an unknown program.** The exe isn't signed. All of its code is in this repository, it never connects to the internet, and [SECURITY.md](SECURITY.md) shows how to check it.

Still stuck? [Open an issue](https://github.com/philippberk3l-ops/tfu2-wii-pc-port/issues) and add `native_report.txt` from the game's folder. Please never attach game files.

One thing nobody has checked yet: whether every arena is open on the arena page. If you know, please open an issue.

## Good to know

<details>
<summary><b>Duel bots: choose how many, and who</b></summary>

Set the number (none to 3) in the launcher's Settings. They pick random characters. For fixed ones, write their names in the `character:` line of `native_bots.txt` (`vader`, `kota` and so on, one per bot).

</details>

<details>
<summary><b>Make an HD texture pack</b></summary>

1. Make the folder `TFU2PC_textures\dump` next to the game and play. Every picture the game shows is saved there once.
2. Get [`hdpack.py`](tools/hdpack.py) from this repository. It needs Python and NumPy (`python -m pip install numpy`).
3. Run `python tools\hdpack.py <the game's folder>`. It makes the pictures 4 times as big (at most 1024 pixels a side) and puts them in `TFU2PC_textures`, where the game uses them instead of its own. It leaves out video frames and pictures you made yourself. Run it again after playing more: only new pictures are made.
4. To undo it, `python tools\hdpack.py <the game's folder> --remove` takes out only the pictures it made.

It uses Real-ESRGAN (`realesrgan-ncnn-vulkan`, on the graphics card) when it finds it, and otherwise Lanczos with a light sharpening.

The pack is made from the game's data: keep it to yourself, and don't share it or add it to this repository.

</details>

<details>
<summary><b>How it works</b></summary>

This is a static recompilation, not an emulator. `dol2c.py` reads the game's own `main.dol` from **your** extracted disc and translates its PowerPC code into C. It also writes the C code that stands in for the Wii hardware: graphics, sound, the Wii Remote and Nunchuk over emulated Bluetooth, the disc and the save memory. The Zig C compiler turns all of that into a Windows program on your PC.

When the game reaches code that wasn't translated yet, a small interpreter runs it at once, and the program saves the address (`native_learned.txt`) or the code it loaded while running (`native_modules\`). When you close the game, the launcher builds it in for the next time. So the port keeps learning the game as you play it. (Up to version 0.1.3, the game closes and starts again instead.)

</details>

<details>
<summary><b>Build it from the source</b></summary>

You need Python 3.12 or newer, [Zig](https://ziglang.org) on the PATH, and a processor with AVX2 and FMA (x86-64-v3).

Put this folder, as `TFU2PC_update`, next to the extracted disc's `sys` and `files` folders. Then run:

```
python TFU2PC_update\tools\launcher.py
```

It builds the game, starts it, and builds again whenever the game learns new code. `--build` only builds, and `--clean` builds everything again from scratch.

What's in `tools/`:

- `launcher.py`: builds the port and keeps it learning.
- `menu.c`: the launcher window for both Wii ports (`-DGAME_TFU2` for this one).
- `make_release.py`: builds the window and adds the packed `launcher.py`, so a release is one exe.
- `hdpack.py`: makes an HD texture pack. The Lightsaber Duels port uses it too.
- The other scripts are helpers for bots, button icons and texture atlases. They read your own game files and write only to your own folders.

</details>

## More ports

- [The Clone Wars - Lightsaber Duels](https://github.com/philippberk3l-ops/lightsaber-duels-pc-port) (Wii)
- [The Force Unleashed](https://github.com/philippberk3l-ops/force-unleashed-psp-pc-port) (PSP)
- [Lethal Alliance](https://github.com/philippberk3l-ops/lethal-alliance-pc-port) (PSP)

## Credits

- **[Wastelander121](https://github.com/Wastelander121/tfu2-wii-pc-port)**: working saves and movies, the Xbox 360 style controller layout, running new code without a restart, several players on one PC, the new camera, costumes in the pause menu, anti-aliasing, faster drawing, and many of the launcher's settings.
- **SMAA** (one of the anti-aliasing choices) by Jorge Jimenez, Jose I. Echevarria, Belen Masia, Fernando Navarro and Diego Gutierrez, MIT licence. Its text is in `dol2c.py`.
- **[xbenjames](https://github.com/xbenjames/SWBF3-PC)**: the launcher's look, the release layout and the version numbers follow their Star Wars Battlefront III PC port. No code from it is used.
- **The Dolphin emulator project**: the documentation of the Wii hardware, and `TFU2PC_font_western.bin`, its free stand-in for the Wii system font.
- **Zig** (the C compiler that builds the game on your PC; the release exe carries it, MIT licence) and **PyInstaller** (which packs the launcher into an exe).

## Legal

This is an unofficial fan project. It is not affiliated with, endorsed by or sponsored by Lucasfilm, LucasArts, Disney, Nintendo or any other rights holder. Star Wars, The Force Unleashed and all related names and marks belong to their owners. Wii is a trademark of Nintendo.

This repository holds only original source code: the translator, the runtime it writes and the build tools. It contains no game code, no game data and no assets from the game, and it gives no way to get them. To use it, you must own the game and extract it from your own disc yourself. Do not ask for game files, and do not share them in this repository's issues or pull requests.

The port is provided as it is, with no warranty of any kind.
