<div align="center">

# Sonic Pocket Redux — Android

**An unofficial Android port of *Sonic the Hedgehog: Pocket Adventure* (Neo Geo Pocket Color) with widescreen, high refresh rates, touch controls and gamepad support.**

![Platform](https://img.shields.io/badge/platform-Android%205.0%2B-3DDC84?logo=android&logoColor=white)
![Version](https://img.shields.io/badge/version-1.0.0-blue)
![Engine](https://img.shields.io/badge/runtime-SDL3%20%2F%20C%2B%2B20-orange)
![ROM](https://img.shields.io/badge/ROM-not%20included-red)

**Android port by [Mahdi Kabirian](https://github.com/MahdiKabirian2011)**  
Based on **Sonic Pocket Redux** by [pastamania](https://github.com/pastamania/sonicpocketredux) and the original recompilation by [GLITCHKISS](https://github.com/GLITCHKISS/Sonic-Pocket)  
Game by **SEGA / Sonic Team** · Console by **SNK**

![Main menu](docs/images/menu.jpg)

</div>

---

## About

*Sonic the Hedgehog: Pocket Adventure* is a 1999 platformer for SNK's Neo Geo Pocket Color, made under licence from SEGA. **Sonic Pocket Redux** is an enhanced build of a native recompilation of that game. This repository brings it to Android as a normal app: you install the APK, point it at your own copy of the game, and play.

The app runs the game on a small Neo Geo Pocket Color runtime (CPU, video chip, sound chips, timers, save flash and BIOS) written in C++ and drawn with SDL3. **It contains no game data.** You supply your own legally obtained cartridge image.

## Features

**Game enhancements (from Sonic Pocket Redux)**

- **Widescreen**: 16:9, 16:10 or the original 160×152 picture. In levels, the view shows the level itself beyond the original screen's edges.
- **High refresh rates**: 60, 90 or 120 Hz presentation with sub-pixel placement of the level and sprites, so scrolling stays smooth.
- **Drop Dash**: optional, as in *Sonic Mania*: jump, press jump again in the air and keep it held. Off by default.
- Persistent save data, as on the real cartridge.
- Accurate audio (T6W28 sound chip and Z80 sound CPU).

**Android port**

- **ROM import with validation**: pick the cartridge (`.ngc`, or a `.zip` that holds it) with Android's file picker. The app checks its size and CRC-32 and keeps a private copy. No storage permission is requested.
- **App menu**: START GAME, SETTINGS and a controls editor.
- **On-screen controls drawn by code**: D-pad, A, B and OPTION, in a simple translucent style. No image files, so they stay sharp at any size.
- **Controls editor**: move and resize every control, then Apply to save or Restore to go back to the defaults.
- **Gamepad support**: Xbox, PlayStation, Switch Pro and other controllers that Android recognises, also when connected before the app starts. Menus can be used with the gamepad too.
- Landscape layout, Android Back key support, and a fixed signing key so updates install over each other.
- ABIs: `arm64-v8a`, `armeabi-v7a`, `x86_64`.

## Requirements

- Android 5.0 (API 21) or newer; a 64-bit phone or tablet is recommended.
- Your own copy of the game:

  | | |
  |---|---|
  | Game | *Sonic The Hedgehog - Pocket Adventure* (World) (En,Ja) |
  | File name (usually) | `Sonic The Hedgehog - Pocket Adventure (World) (En,Ja).ngc` |
  | Size | 2,097,152 bytes |
  | CRC-32 | `8bd22145` |
  | MD5 | `6123e8a783b146bdcdc6a9fa95abb0bd` |
  | SHA-1 | `5a881d8124d902b4a98d76362ad62566a86f0aba` |

  Other releases and modified ROMs are rejected. The file may be a `.zip` that contains the cartridge under any name.

> **This project does not provide, link to or support obtaining ROM files.** Please dump your own cartridge.

## Installation

1. Download `SonicPocketRedux-v1.0.0.apk` from the [Releases](../../releases) page.
2. Open it on your device. Android will ask you to allow installation from your browser or file manager ("Install unknown apps").
3. Start **Sonic Pocket Redux**. On first launch tap **Import ROM** and choose your cartridge file. After it has been verified it is kept inside the app, and later launches go straight to the menu.
4. Tap **START GAME**.

If you installed an earlier build that was signed with a different key, Android will refuse to install over it: uninstall the old app once and install this one. From now on, updates install over each other, and your saves are kept.

The APK is a *debug* build signed with a fixed, public key (see [Security notes](#security-notes)). Verify the download against the `SHA256SUMS.txt` that comes with each release.

## How to play

### Touch controls

| Control | Action |
|---|---|
| D-pad | Move, look up, duck, roll |
| **A** | Action button A (jump), as on the Neo Geo Pocket Color |
| **B** | Action button B |
| **OPTION** | The console's Option button (pause) |

The controls are most visible while you touch them and fade to a faint hint when idle. They fade out completely while a gamepad is connected.

### Gamepad

| Action | Gamepad |
|---|---|
| Move | D-pad or left stick |
| A | South button (A / Cross) |
| B | East button (B / Circle) |
| OPTION | Start |
| Open the app menu | Back / Select |

In the app menu: **D-pad** moves, **A** selects, **B** goes back, **Start** starts the game. In the controls editor: **left/right** choose a control, **up/down** resize it, the **left stick** moves it, **A** applies, **X** restores the defaults and **B** cancels.

### The app menu

Press the Android **Back** key (or the gamepad's Back button) during a game to open the menu.

- **START GAME** continues where you were. Pressing Back again on the first page quits the app.
- **Settings → Edit Controls** opens the editor: drag a control to move it, tap it to select it, use **+** / **−** to change its size (hold to repeat), **APPLY** to save, **RESTORE** for the default layout. Leaving with Back discards unsaved changes.

### Widescreen, refresh rate and Drop Dash

There are no hotkeys on a phone, so these options live in the game's own **Game Option** screen: *title menu → Go To Room → Game Option*. They sit under Difficulty, Time Out and Player:

- **Drop Dash**: on or off
- **Frame Rate**: 60, 90 or 120 Hz
- **Aspect**: 16:9, 16:10 or Original

Left/Right (or A) change a row, and the change applies at once and is remembered.

### Saves

Save data (`flash_save.bin`) and settings (`settings.txt`) are kept in the app's private storage. They are removed when you uninstall the app. The imported cartridge is stored there too.

## Building from source

The simplest way is GitHub Actions; nothing needs to be installed locally.

1. Fork or clone this repository.
2. Open the **Actions** tab, choose **Build Sonic Pocket Redux Android**, and press **Run workflow**.
3. When it finishes, download the APK from the run's *Artifacts*.

To publish a release, push a tag that starts with `v`:

```sh
git tag v1.0.0
git push origin v1.0.0
```

The workflow then builds the APK and attaches it, with a checksum file, to a new GitHub Release (using [`.github/RELEASE_NOTES.md`](.github/RELEASE_NOTES.md) as its text).

**Local build** (Android SDK 36, NDK `28.2.13676358`, CMake 3.31.6, JDK 17 and Gradle 8.11.1 installed):

```sh
git clone --depth 1 --branch release-3.4.8 https://github.com/libsdl-org/SDL.git android/SDL
gradle -p android assembleDebug
# APK: android/app/build/outputs/apk/debug/app-debug.apk
```

## Repository layout

| Path | Contents |
|---|---|
| `android/` | The Android project (Gradle, Java activity, manifest, menu pictures, icons) |
| `src/apps/sonic_pocket.cpp` | The player: SDL3 front end, app menu, input |
| `src/apps/touch_art.h` | The on-screen controls, drawn by code |
| `src/ngpc/`, `src/cpu/`, `src/recomp_rt/` | The Neo Geo Pocket Color machine and the runtime |
| `config/rom.json` | The cartridge release that is accepted (size and hashes) |
| `docs/` | Technical notes; [`docs/README-recomp.md`](docs/README-recomp.md) is the README of the underlying recompilation |
| `NOTICE.txt` | Licences of the third-party code |

## Known issues

- In the final level, Eggman disappears before reaching the right edge in widescreen mode (inherited from Sonic Pocket Redux).
- This is a first release. It has not been tested on every device. Please report what you find, with your device model and Android version, in [Issues](../../issues).
- The release is a debug-signed APK, so Google Play Protect may show a warning.
- The picture is always presented in landscape.

## Troubleshooting

**"This is not the right cartridge."** Only the World (En,Ja) release with the CRC-32 above is accepted. Check the file with a hash tool. A `.zip` is fine if it holds exactly that file.

**The app does not install ("App not installed").** An older build signed with a different key is on the device. Uninstall it and try again.

**My gamepad is not recognised.** Connect it, then reopen the app. Make sure Android itself sees the controller (it should move the cursor in a game that supports controllers). Controllers that Android does not treat as gamepads are ignored.

**The controls are in the wrong place or too big.** Settings → Edit Controls → **RESTORE**, then **APPLY**.

## Credits

This port stands on the work of many people. Thank you to:

### Android port

- **[Mahdi Kabirian](https://github.com/MahdiKabirian2011)**, creator of this Android port: the Android app, the on-screen controls and their editor, the app menu, gamepad support, ROM import flow and packaging.

### Sonic Pocket Redux and the original recompilation

- **[pastamania](https://github.com/pastamania/sonicpocketredux)**, author of **Sonic Pocket Redux**: 16:9 / 16:10 widescreen, 60/90/120 Hz and the Drop Dash. This port is built on it.
- **[GLITCHKISS](https://github.com/GLITCHKISS/Sonic-Pocket)**, author of the original static recompilation and runtime that Redux is built on.
- **ValleyBell**, for the *Sonic Pocket Adventure* disassembly and tools that the routine tables are derived from.

### The game and the console

- **SEGA** and **Sonic Team**, creators of *Sonic the Hedgehog* and its characters. *Sonic the Hedgehog: Pocket Adventure* and all related names, artwork and music are theirs.
- **SNK**, makers of the **Neo Geo Pocket Color**, the console the game was made for and the publisher of the cartridge.

### Open-source components

- The **MAME** team, for the TLCS-900/H CPU, K2GE video and T6W28 sound emulation this runtime is adapted from (BSD-3-Clause), including Wilbert Pol and Felipe Sanches.
- **Nicolas Allemand** ([superzazu/z80](https://github.com/superzazu/z80), MIT), for the Z80 core.
- **SDL** ([libsdl.org](https://libsdl.org)), whose SDL3 library provides the window, input, audio and Android glue.
- The **BizHawk** and **Mednafen** projects, whose Neo Geo Pocket cores served as the reference the machine was checked against.

The look of the on-screen controls was inspired by the touch controls of *Sonic 3 A.I.R.*; no artwork or code from it is used.

### How this was made

The underlying recompilation was developed with substantial AI assistance, as its original authors state, and so was this Android port. Because of that, a few rough edges are to be expected, and corrections are welcome.

## Legal

This is an **unofficial, non-commercial fan project**. It is not affiliated with, sponsored by or endorsed by SEGA, Sonic Team or SNK. *Sonic the Hedgehog*, *Neo Geo Pocket Color* and all related names, characters, logos and artwork are trademarks or copyrights of their respective owners.

This repository and the APK contain **no ROM data, BIOS, or other part of the game**. The cartridge is supplied by the user and is only read, verified and played on their own device. Do not use this software with ROMs you do not own. The title artwork in the menu and the app icon are shown for identification only; if a rights holder objects, they will be removed.

Third-party code keeps its own licences; see [`NOTICE.txt`](NOTICE.txt). The software is provided **"as is"**, without warranty of any kind.

### Security notes

Release APKs are signed with the debug key stored in `android/app/debug.keystore` (password `android`). That key is public, so it proves nothing about who built an APK: download only from this repository's Releases and check the checksums.
