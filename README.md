# ZORYA sources

<p align="center">English | <a href="README.ru.md">Русский</a></p>

Here's how to get the ZORYA source code and build it yourself. What ZORYA is and how to install a ready build is on the [main page](https://github.com/ARTEMKA-bit-blip/Zorya).

<p align="center">
  <img src="assets/screenshot-steamos.png" alt="ZORYA 2.3.3 for SteamOS" width="880">
</p>

## Where to get them

The sources come with each release, next to the app:

- `ZORYA-2.3.3-source.tar.xz`: all of ZORYA, including the scripts that build the SteamOS ZIP.
- `cordial-521f327460e8edbd49de2cb755f2b0e58eede1e3-source.tar.xz`: Cordial at the exact revision the game core is built from, with its submodules.

Download them from [Releases](https://github.com/ARTEMKA-bit-blip/Zorya/releases/latest).

## Build

You need git, clang, Rust 1.89+, pkgconf and the development packages for Qt 6, GTK 4, libadwaita and WebKitGTK 6.0. Then:

```
bash setup.sh
```

The script downloads Cordial and the Cargo libraries by itself. You can also run `build-and-install.desktop`.

Handy commands:

| What | Command |
|---|---|
| Check without installing | `bash run.sh --check` |
| Run from the folder | `bash run.sh` |
| Run without the intro animation | `bash run.sh --no-intro` |
| Tests | `python3 -m unittest discover -s tests` |
| Build the SteamOS ZIP | `python3 -I tools/steamos_kit.py <file.zip>` |

There's also a package recipe for Arch in `packaging/aur/PKGBUILD`.

## What's where

- `ui/`: the interface in QML. Colors and fonts in `Theme.qml`, intro animation in `StarIntro.qml`.
- `src/main.cpp`: the `bin/zorya` shell on Qt. `run.sh` rebuilds it by itself when the file changes.
- `control.py`: profiles, APK and game sessions.
- `steamos/`: everything that makes the SteamOS build different: English text, gamepad, version number. It's applied on top of a copy of the files.
- `bin/remix-client`, `bin/remix-runtime`: the game core, built from Cordial. The revision is in `bin/upstream.sha`, hashes in `bin/runtime.json`.
- `branding/`: the icon. Source `zorya.svg`, generator `mkicon.py` and PNG in every size.

## The game core

The core is Cordial at revision 521f327460e8edbd49de2cb755f2b0e58eede1e3. ZORYA's changes to it are made during the build by `tools/window_brand.py` and the `tools/*.rs` files. `build-runtime.sh` swaps the home folder for `/build` and the project folder for `/build/zorya` in the finished files, so no paths from the build computer end up inside.

## Versions

The version is in `VERSION`, the history in `CHANGELOG.md` (in Russian). Right now there are two builds: regular Linux 2.3.2 in Russian and SteamOS 2.3.3 in English. The SteamOS number is set in `steamos/adapt.py`.

## License

GPL-3.0-or-later. If you share a build, share the sources, the build scripts and all your changes with it, and keep Cordial's authorship. License texts are in `LICENSE` and `third_party/`.

Thanks to [Cordial](https://github.com/luohoa97/cordial) (game core, GPL-3.0-or-later), TuxBlox (Discord connection, GPL-3.0-or-later) and soblox-rpc by BlankHtmlPage (game name and icon, MIT).

Not affiliated with or endorsed by Roblox Corporation.
