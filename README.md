# Sonic Pocket Redux Android Port

**An Android port of Sonic Pocket Redux.**

[![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)](https://www.android.com/)
[![Language](https://img.shields.io/badge/Language-C++-00599C?logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![Graphics](https://img.shields.io/badge/SDL-Powered-blue)](https://www.libsdl.org/)
[![Build](https://img.shields.io/badge/Build-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)](https://github.com/features/actions)

---

## About

Sonic Pocket Redux Android Port is an unofficial Android adaptation of **Sonic Pocket Adventure Recompilation Redux**.

The project brings the Sonic Pocket Redux experience to Android devices using C++ and SDL.

It is based on the work of the original Sonic Pocket recompilation and the subsequent Redux project.

### Project Links

- **Android Port:** [Sonic Pocket Redux Android Port](https://github.com/MahdiKabirian2011/SonicPocketRedux-Android-Port-by-MahdiKabirian2011)
- **Original Sonic Pocket Redux:** [pastamania/sonicpocketredux](https://github.com/pastamania/sonicpocketredux)
- **Original Recompilation:** [GLITCHKISS/Sonic-Pocket](https://github.com/GLITCHKISS/Sonic-Pocket)

---

## Features

- Android-compatible application.
- C++-based implementation.
- SDL-powered rendering and application framework.
- ROM import support.
- Android APK distribution.
- Automated APK builds using GitHub Actions.
- Based on Sonic Pocket Redux.

---

## Installation

### 1. Download the APK

Visit the [Releases](../../releases) page and download the latest Android APK.

### 2. Install the application

1. Open the downloaded APK on your Android device.
2. Follow Android's installation instructions.
3. Launch Sonic Pocket Redux Android Port.

### 3. Import your game ROM

The game requires a compatible Sonic Pocket Adventure cartridge image.

1. Obtain your own legally acquired copy of the game.
2. Make sure the cartridge image is compatible with the original Sonic Pocket Redux project. (WARNING: You have to rename your ROM to "Sonic The Hedgehog - Pocket Adventure (World) (En,Ja).ngc")
3. Open the Android application.
4. Use the application's **Import ROM** option to select your cartridge image.
5. Wait for the import process to finish.
6. Launch the game.

### Supported ROM formats

- `.ngc` — Neo Geo Pocket Color cartridge image.
- `.zip` — ZIP archive containing a compatible cartridge image.

The original Redux project validates the supported World cartridge using its expected size and CRC-32.

**Important:** Do not rename or modify the cartridge image unless necessary. Use the original compatible file. ("Sonic The Hedgehog - Pocket Adventure (World) (En,Ja).ngc")

### ROM Storage

After importing a ROM, the Android application stores the selected game file in its application-specific private storage.

The ROM does not need to be manually copied into the APK or source-code directory.

Android may restrict access to the application's private storage through ordinary file managers.

**Recommended method:** Always use the in-app ROM import functionality instead of manually creating storage folders.

---

## Save Data

The game supports persistent save data through its underlying runtime.

Save data is managed by the application.

The exact Android save-data location depends on the Android port's storage implementation.

Avoid deleting application data or uninstalling the application if you want to preserve your progress.

---

## Building from Source

The project includes its source archive:

`SonicPocketRedux-Android-Fixed-Source.zip`

### Requirements

The Android build environment may require:

- Android SDK
- Android NDK
- C++ toolchain
- SDL development libraries
- CMake
- Java Development Kit
- Gradle

Use the project's supplied build configuration and GitHub Actions workflow.

### Build with GitHub Actions

1. Open the repository's **Actions** tab.
2. Select the Android APK build workflow.
3. Run the workflow if manual execution is enabled.
4. Wait for the build to complete successfully.
5. Open the completed workflow run.
6. Download the generated APK from its Artifacts section.

The exact build configuration is maintained in:

`.github/workflows/`

---

## Project Structure

```text
SonicPocketRedux-Android-Port/
│
├── .github/
│   └── workflows/
│       └── Android build workflow
│
├── SonicPocketRedux-Android-Fixed-Source.zip
│
└── README.md
```

---

## Credits & Acknowledgements

This Android port is made possible by the original developers, contributors, and technologies behind Sonic Pocket Adventure and Sonic Pocket Redux.

### Original Game

- **SNK** — Original developer of Sonic the Hedgehog: Pocket Adventure.
- **SEGA** — Publisher and owner of the Sonic the Hedgehog franchise.
- **Sonic Team** — Supervised the original game's production.
- **Yuji Naka** — Original game's supervisor and producer.

### Sonic Pocket Recompilation Projects

- **[GlitchKiss](https://github.com/GLITCHKISS)** — Creator of the original Sonic Pocket recompilation.
- **[pastamania](https://github.com/pastamania)** — Developer of Sonic Pocket Adventure Recompilation Redux, building upon GlitchKiss's work.

### Android Port

- **Mahdi Kabirian** — Developer and maintainer of Sonic Pocket Redux Android Port.

### Technologies

- **[C++](https://isocpp.org/)** — Core programming language.
- **[SDL](https://www.libsdl.org/)** — Cross-platform multimedia development library.
- **[GitHub Actions](https://github.com/features/actions)** — Automated build and CI workflow.

Special thanks to everyone who contributed to the original projects and open-source technologies that made this Android adaptation possible.

---

## Disclaimer

Sonic Pocket Redux Android Port is an unofficial, fan-made project.

It is not affiliated with, endorsed by, or sponsored by SEGA, SNK, Sonic Team, or the original Sonic Pocket Redux developers.

Sonic the Hedgehog, Sonic Pocket Adventure, related characters, trademarks, artwork, and game assets belong to their respective copyright and trademark owners.

This repository does not intend to distribute copyrighted commercial game ROMs.

Users are responsible for obtaining and using game files in accordance with applicable laws and the rights of their respective owners.

---

## License

The licensing terms of the original Sonic Pocket Redux project and all included third-party components must be respected.

No independent license is granted to copyrighted Sonic or SNK game assets.

A separate license for this Android port should only be added after verifying the redistribution rights of all included source components.

---

## Repository

**Sonic Pocket Redux Android Port**

Developed and maintained by **Mahdi Kabirian**.

[View Source Code](https://github.com/MahdiKabirian2011/SonicPocketRedux-Android-Port-by-MahdiKabirian2011) · [Download Releases](../../releases)

**Bringing Sonic Pocket Redux to Android!**
