# Sonic and the Secret Rings - Controller Patch

Play **Sonic and the Secret Rings** (Wii) with a **GameCube controller** or a **Classic
Controller** instead of tilting and waving a Wii Remote sideways. Supports story mode and
all game modes across the USA (`RSRE8P`), European (`RSRP8P`) and Japanese (`RSRJ8P`, *Sonic to Himitsu no Ring*) releases.

The patches are applied to your own copy of the game: drop a clean `.wbfs`, `.iso`, or `main.dol`
onto the patcher and play the result on a Wii (USB loader) or in Dolphin. Gecko codes and
Riivolution patches are also included.

![Sonic and the Secret Rings](assets/logo.png)

## Features

- **GameCube Controller Support**: GameCube Controller controls (the port matching the player's Wii Remote, so Port 1 for player 1) for story mode.
  Left Control Stick steers Sonic and adjusts jump pitch, with full button mappings.
- **Classic Controller Support**: Full Classic Controller and Classic Controller Pro support
  via Wii Remote extension port with Left Stick steering and pitch.
- **Story Mode & Party Mode**: Party mode native GC support is preserved while story mode
  now supports GameCube & Classic Controllers seamlessly.
- **Cross-Region Support**: USA (`RSRE8P`), Europe (`RSRP8P`) and Japan (`RSRJ8P`).
- **No Wii Remote needed**: a GameCube Controller works on its own. If a Wii Remote is connected too, its buttons still work and its tilt is ignored while you use the pad. A Classic Controller needs its Wii Remote.

## Controls

### GameCube Controller

| Input | Wii Remote Equivalent | Action |
| --- | --- | --- |
| **Control Stick (Left / Right)** | Tilt Left / Right | Steer Sonic |
| **Control Stick (Forward / Back)** | Tilt Forward / Back | Adjust pitch / flight angle in air |
| **A** | Button 2 | Jump / Accelerate |
| **B** | Button 1 | Brake / Backstep |
| **X** | Button A | Speed Break |
| **Y** | Button B + thrust | Time Break; Homing Attack / Jump Dash in mid-air |
| **C-Stick** | Shake | Shake (rub the ring, Speed Break) |
| **L** | D-Pad Up | Step Left |
| **R** | D-Pad Down | Step Right |
| **D-Pad** | Sideways D-Pad | Menu Navigation |
| **Start** | Plus (+) | Pause |
| **Z** | Minus (-) | Back / Map / Info |

### Classic Controller / Classic Controller Pro

| Input | Wii Remote Equivalent | Action |
| --- | --- | --- |
| **Left Stick (Left / Right)** | Tilt Left / Right | Steer Sonic |
| **Left Stick (Forward / Back)** | Tilt Forward / Back | Adjust pitch / flight angle in air |
| **A** | Button 2 | Jump / Accelerate |
| **B** | Button 1 | Brake / Backstep |
| **X** | Button A | Speed Break |
| **Y** | Button B + thrust | Time Break; Homing Attack / Jump Dash in mid-air |
| **Right Stick** | Shake | Shake (rub the ring, Speed Break) |
| **L / ZL** | D-Pad Up | Step Left |
| **R / ZR** | D-Pad Down | Step Right |
| **D-Pad** | Sideways D-Pad | Menu Navigation |
| **Plus (+)** | Plus (+) | Pause |
| **Minus (-)** | Minus (-) | Back / Map / Info |
| **Home** | Home | Wii Home Menu |

## Using the Patcher

### Desktop GUI Patcher
Run the GUI patcher with Python 3:
```bash
python3 tools/gui.py
```
1. Drag and drop your `Sonic and the Secret Rings` disc image (`.wbfs` / `.iso`) or `main.dol`.
2. Choose your preferred controller mode:
   - **Classic & GameCube Controller Suite (Recommended)**
   - **Classic Controller Support Only**
   - **GameCube Controller Support Only**
3. Click **Apply Patches**. The disc image will be patched and a backup copy (`.bak`) created.

### Command-line Patcher
You can also patch `main.dol` files directly:
```bash
python3 tools/patcher.py /path/to/main.dol /path/to/patched_main.dol --combo
```

## Gecko Codes & Riivolution

- **Gecko Codes**: Ready-to-use cheat codes for Dolphin (`codes/*.ini`) and USB Loaders (`codes/*.txt`).
- **Riivolution**: XML patch included in `riivolution/SonicSecretRings.xml`.

## Building the patch

The prebuilt definitions in `tools/prebuilt/` are generated from `src/pad/` with devkitPPC:
```bash
python3 tools/build.py --dol RSRE01=usa/main.dol --dol RSRP01=pal/main.dol --dol RSRJ01=jpn/main.dol
python3 tools/build_codes.py
```

## License

MIT License. See [LICENSE](LICENSE) for details.

Copyright (c) 2026-2027 quatric


---

## Contact

- Discord: https://discord.gg/GDsUqK498S

## Crash reports

If the patcher crashes or shows an error message, an anonymous report goes to the developer's [Sentry](https://sentry.io) so the problem can be fixed: what went wrong and where in the program, this build's name, the operating system and Python versions, and the last lines of the window's log. Disc image names are kept; folders, user names, addresses and anything you typed are not. Sentry's servers note the country and city a report comes from; the address itself is not stored. Nothing is sent while everything works.

It uses only Python's standard library, runs in the background and gives up after a few seconds, so it can't get in the way of patching. To switch it off, set the environment variable `DO_NOT_TRACK=1` (or `NO_CRASH_REPORT=1`) before opening the patcher, or create an empty file called `.wii-patches-no-crash-report` in your home folder. The code is `tools/crash_report.py`.
