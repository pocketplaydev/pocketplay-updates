<p align="center"><img src="images/banner.png" alt="Pocket Play: your own handheld games, on your Android phone" width="100%"></p>

<p align="center">
  <a href="https://github.com/pocketplaydev/pocketplay-updates/releases/latest"><img src="https://img.shields.io/github/v/release/pocketplaydev/pocketplay-updates?style=for-the-badge&label=Download&color=6a5be0" alt="Latest version"></a>
  <img src="https://img.shields.io/badge/Android-8.0%2B-2fa060?style=for-the-badge&logo=android&logoColor=white" alt="Android 8.0 or newer">
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/What's_new-Changelog-2f86d9?style=for-the-badge" alt="Changelog"></a>
</p>

Pocket Play is an Android app for the Game Boy, Game Boy Color, Game Boy Advance, Nintendo DS and Nintendo 3DS games you own. It is free, with no ads, no account and no tracking.

**It comes without games.** You add game files that you own.

[Download](#download) · [Highlights](#highlights) · [Screenshots](#screenshots) · [Requirements](#requirements) · [Getting started](#getting-started) · [Credits](#credits) · [Licences](#licences)

## Download

| | |
|---|---|
| **Newest version** | [Open the latest release](https://github.com/pocketplaydev/pocketplay-updates/releases/latest) and tap `PocketPlay-<version>.apk` under **Assets** |
| **Older versions** | [All releases](https://github.com/pocketplaydev/pocketplay-updates/releases) |
| **Already installed** | Tap the update button at the top of the game menu, then **Update** |

1. Open the downloaded file on your phone. If Android asks, allow your browser or file manager to install apps (**Install unknown apps**).
2. Tap **Install**, open Pocket Play and accept the terms.

Updating keeps your games and saves. **Don't uninstall the app to update it:** uninstalling deletes your games and saves. To be safe, make a backup in Settings → Saves & storage → **Back up**.

To check a download, compare its SHA-256 with the one in `latest.json` of the same release.

## Highlights

- **Five handhelds in one app**, each with its own look, screen layouts and controls.
- **Three menu styles** with animated 3D game pictures, folders, search, light and dark colours, and a choice of music.
- **Controls you can arrange:** move and resize every button, separately for portrait and landscape. 20 button styles, three D-pad shapes and a theme maker. Bluetooth and USB controllers work too.
- **Native mode for 3DS games:** games run as code made for your phone, faster and steadier than usual emulation.
- **Save states**, older versions of every save, and a backup of everything in one `.zip`.
- **Multiplayer over Wi-Fi** between phones: link cable, wireless adapter, DS wireless and 3DS local wireless. DS games can also play online through Wiimmfi.
- **Fast forward, slow motion, rewind, cheats and screen filters**, with settings per game.
- **Private:** your games and saves stay on your phone.

## Screenshots

<p align="center"><img src="images/menus.png" alt="The game menu in DS, DSi and 3DS style" width="100%"></p>
<p align="center"><img src="images/portrait.png" alt="Playing in portrait, and the settings" width="100%"></p>
<p align="center"><img src="images/landscape.png" alt="Playing in landscape" width="100%"></p>

**Seven app icons to choose from** (Settings → Look):

<p align="center"><img src="images/icons.png" alt="Classic, Midnight, Clamshell, Cartridge, Retro, Buttons and Pixel" width="100%"></p>

*The games in these pictures are invented and were drawn for this page.*

## Requirements

| | Needed |
|---|---|
| **Android** | 8.0 or newer |
| **Nintendo 3DS games** | A 64-bit phone, the faster the better. Phones with 4 GB of memory or less get lighter settings by themselves |
| **3DS native mode** | Android 11 or newer, 64-bit |
| **Space** | About 80 MB for the app, and room for your games |
| **Multiplayer** | Two phones on the same Wi-Fi |

Game files: `.gb`, `.gbc`, `.gba`, `.nds` and `.3ds`, also compressed as `.gz`, and game packs (`.ppack`). 3DS games must be decrypted; `.cia` files don't work.

## Getting started

1. Tap **Add games** and pick a game file on your phone, or open one from a file manager with **Open with → Pocket Play**.
2. Tap the game, then **Play**.
3. In a game, **☰** opens the menu: saves, display, controls, speed, cheats and multiplayer. **?** in it explains that console.
4. **Hold a game** and tap **Settings** to rename it, change its icon or performance, or import and export its save.

The full guide is in the app: Settings → Help → **How to play**.

## Help and contact

If a game doesn't start or closes by itself, open Settings → **Problem report** and email the report. For questions and ideas, write to supportpocketplay@gmail.com.

## Credits

Pocket Play is maintained by Anjo Alegre and built on the work of these open-source projects. Thank you to everyone who works on them.

### Emulators

| Project | Used for | Authors | Licence |
|---|---|---|---|
| [Gambatte](https://github.com/libretro/gambatte-libretro) | Game Boy, Game Boy Color | Sindre Aamås and contributors | GPL-2.0 |
| [mGBA](https://github.com/libretro/mgba) | Game Boy Advance | Jeffrey Pfau (endrift) and contributors | MPL-2.0 |
| [gpSP](https://github.com/libretro/gpsp) | Game Boy Advance multiplayer | Exophase and contributors | GPL-2.0 |
| [melonDS DS](https://github.com/JesseTG/melonds-ds) ¹ | Nintendo DS | Jesse Talavera and contributors | GPL-3.0 |
| [melonDS](https://github.com/melonDS-emu/melonDS) | Nintendo DS, the emulator inside melonDS DS | Arisotura and contributors | GPL-3.0 |
| [Azahar](https://github.com/azahar-emu/azahar) ¹ | Nintendo 3DS | The Azahar and Citra developers | GPL-3.0 |
| [Zakuro](https://github.com/fearkov/zakuro) and [3dsrecomp](https://github.com/fearkov/3dsrecomp) ¹ | Nintendo 3DS native mode | fearkov, with the additions of Pocket Native by whovian | MIT |
| [libretro](https://www.libretro.com/) | The interface between the emulators and the app | The RetroArch team | MIT |

¹ Changed for Pocket Play. The changes to melonDS DS and Azahar are in [source-changes](source-changes).

### Also used

- [Wiimmfi](https://wiimmfi.de/), the community server for DS online play.
- The open replacement for the 3DS system font from Citra and Azahar.
- [Symphonia](https://github.com/pdeljanov/Symphonia) (MPL-2.0) and other Rust libraries in the native mode. The app lists all of them under About → Licences.
- The Modern positions of the screens and buttons follow the arrangements in [Delta](https://github.com/rileytestut/Delta) by Riley Testut, [melonDS Android](https://github.com/rafaelvcaetano/melonDS-android), [Azahar](https://github.com/azahar-emu/azahar) and the [RetroArch overlays](https://github.com/libretro/common-overlays). No artwork or code of their layouts is used.

### Made with

| Tool | By |
|---|---|
| [Android SDK and NDK](https://developer.android.com/) | Google |
| [Eclipse Temurin](https://adoptium.net/) (Java) | Adoptium |
| [Python](https://www.python.org/) and [Pillow](https://python-pillow.github.io/) | Python Software Foundation; Jeffrey A. Clark and contributors |
| [Rust](https://www.rust-lang.org/) | The Rust project |
| [CMake](https://cmake.org/) and [Ninja](https://ninja-build.org/) | Kitware; Evan Martin and contributors |
| [Claude Code](https://claude.com/claude-code) | Anthropic. An AI coding assistant, used in the development |
| [Playwright](https://playwright.dev/) | Microsoft, for testing |

The app icons, menu music, chimes, fonts and basic game icons were made for Pocket Play.

## Licences

Each open-source part keeps its own licence, shown in the table above. The full texts are in the [licences](licences) folder and in the app under Settings → Help → About → **Licences**. For the source code of any of these parts, see the links above or write to supportpocketplay@gmail.com.

The app is free of charge, for private use, and may not be sold. These terms don't limit the rights that the open-source licences give you.

Pocket Play is not affiliated with or endorsed by Nintendo, The Pokémon Company or Game Freak. Game Boy, Nintendo DS, Nintendo 3DS and the names of games are trademarks of their owners, and are used only to say what the app works with.
