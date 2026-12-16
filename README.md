<p align="center">
  <img src="assets/banner-steamos-en.svg" alt="ZORYA for SteamOS" width="100%">
</p>

<p align="center">English | <a href="README.ru.md">Русский</a></p>

<p align="center"><a href="https://github.com/ARTEMKA-bit-blip/Zorya">← Regular Linux version</a></p>

ZORYA for Steam Deck and SteamOS 3.9. Same launcher as on Linux, just a separate build: it bundles libadwaita and WebKitGTK, which SteamOS doesn't ship.

> **Beta.** Tested on a copy of SteamOS 3.9.8: install, launcher, web window. Not yet tested on a real Steam Deck, with the game running, or in Game Mode. If you try it, tell me in Issues how it went.

<p align="center">
  <img src="assets/screenshot.png" alt="ZORYA window" width="880">
</p>

The interface is Russian only for now.

## What to download

`ZORYA-<version>-steamos-x86_64.zip` from [Releases](https://github.com/ARTEMKA-bit-blip/Zorya/releases/latest). The regular `linux-x86_64.zip` won't work on SteamOS.

The Roblox APK (x86_64) isn't included, you pick it yourself.

## Install

1. Switch to Desktop Mode.
2. Unzip into your home folder.
3. Open Konsole in that folder and run:

```
python3 -I local_kit.py launch
```

4. Press the install button in the window that opens.

No password, no `sudo`, no disabling the read-only system: everything lives in your home folder.

## Good to know

- The build expects the user `deck`, the default on Steam Deck.
- In Game Mode the game opens through X11, and on X11 Roblox web windows, including login, aren't available. Log in from Desktop Mode.
- Everything else (profiles, multi-launch, resource modes, monitoring, Discord) is the same as in the [regular version](https://github.com/ARTEMKA-bit-blip/Zorya/blob/main/README.md).

## License

GPL-3.0-or-later. Based on [Cordial](https://github.com/luohoa97/cordial). Bundled libraries come under their own licenses (LGPL-2.1 and others); their texts and source links are in the build under `lib/steamos`.

Not affiliated with or endorsed by Roblox Corporation or Valve.
