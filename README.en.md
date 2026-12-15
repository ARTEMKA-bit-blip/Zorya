<p align="center">
  <img src="assets/banner.svg" alt="ZORYA" width="100%">
</p>

<p align="center"><a href="README.md">Русский</a> · <b>English</b></p>

**ZORYA** is a launcher that runs the official Android version of Roblox on Linux, with no emulator, container or virtual machine.

## Why

There is no official Roblox client for Linux. ZORYA runs the Android Roblox client directly on the system and gives it a regular graphical launcher. The focus is on multiple accounts: profiles, group launch, joining the right server, and saving memory when several windows are open.

It is made for Roblox players on Linux, primarily on KDE Plasma.

<p align="center">
  <img src="assets/screenshot.png" alt="ZORYA 2.3.0 window with demo profiles" width="880">
</p>

## Features

**Profiles.** Each account has its own profile with its own login, Roblox version and settings: window size, graphics quality from 1 to 10, resource mode. A profile you don't need can be archived and restored later; its data is kept.

**Multiple accounts.** A group of profiles starts with one button; clients launch one after another with a 3-second pause. A group can be sent to one server, or each profile can keep its own address. If free memory may run short, the launcher warns you.

**Joining a game.** Roblox menu, Place ID, a game link or a VIP server link. The address is saved in the profile.

**Roblox versions.** A version is pinned to a profile and doesn't change on its own. Official builds have their Roblox signature checked on import. You can also pick your own APK, but its signature isn't checked, so only use one from a source you trust.

**Resources.**
- "Balance" — for normal play.
- "Performance" — the game gets higher CPU and disk priority.
- "Memory saving" — for several windows; memory is freed earlier.

In "Balance" and "Performance" the active game is protected from being swapped out while there is enough memory. In "Balance" and "Memory saving", unused memory of inactive windows gradually moves to swap when RAM runs low. In the background: 30 FPS (default), 15 FPS, unlimited, or paused rendering (experimental). In the game window the limit goes up to 240 FPS.

**Monitoring.** FPS, smoothness and stutters, RAM, swap, CPU, video memory (NVIDIA), history of the last 100 launches.

**Discord.** Launch stage, game name and icon, session time. Off by default. After switching Discord accounts the status comes back on its own. Your Roblox account, server and links are not sent to Discord.

**Installation and data.** No `sudo` needed. Each version installs to its own folder; the old one stays. You sign in inside Roblox itself.

## How it works

Roblox for Android comes in an x86-64 build, for the same processor type as a regular PC. So the game code runs directly instead of being emulated. The Android functions the game needs come from the compatibility layer of the [Cordial](https://github.com/luohoa97/cordial) project. The Roblox engine file on disk is not modified.

| From Cordial | Made in ZORYA |
|---|---|
| Running the Android client on Linux | The launcher and its whole interface |
| Window, graphics, sound, input | Profiles, groups, launching in turn |
| Roblox account sign-in | APK version management in the interface |
| APK signature check | Resource modes and background FPS limit |
| | Monitoring and launch history |
| | Discord status |
| | Core improvements: FPS menu in the game window, more reliable joining by link |

Cordial itself can also run two accounts and join private servers.

## Requirements

- Linux x86-64, systemd
- Python 3.11+
- Qt 6.5+
- WebKitGTK 6.0

Developed and tested on CachyOS with KDE Plasma (Wayland). Not tested on other systems.

## Installation

Coming soon.

## Limitations

- The project is experimental.
- After a long break, the first join by link takes 5–6 s instead of about 2 s.
- The interface is Russian-only for now.
- The Roblox APK is not included.

## Measurements

One PC, 16 GB RAM, median of 3 launches in a row.

| | |
|---|---:|
| Launcher opens | 0.4 s |
| From "Play" to the Roblox menu | 1.8 s |
| Roblox in the menu | 846 MB |
| Roblox minimized for 2 minutes | 633 MB |

## Credits

- [Cordial](https://github.com/luohoa97/cordial) — game core, GPL-3.0-or-later.
- TuxBlox — Discord connection code, GPL-3.0-or-later.
- soblox-rpc, BlankHtmlPage — fetching game name and icon, MIT.

## License

ZORYA is licensed under GPL-3.0-or-later.

This project is not affiliated with or endorsed by Roblox Corporation.
