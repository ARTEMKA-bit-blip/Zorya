<p align="center">
  <img src="assets/banner-en.svg" alt="ZORYA" width="100%">
</p>

<p align="center">English | <a href="README.ru.md">Русский</a></p>

<p align="center">
  <a href="#install"><img src="assets/btn-linux.svg" alt="Linux" width="300"></a>
  <a href="https://github.com/ARTEMKA-bit-blip/Zorya/tree/steamos"><img src="assets/btn-steamos-en.svg" alt="SteamOS" width="300"></a>
</p>

ZORYA runs the official Android Roblox client on Linux and Steam Deck (SteamOS). No emulator, no container, no VM.

## Why

There's no proper Roblox client for Linux. ZORYA takes the Android version, runs it directly on the system and puts a normal launcher on top. It's mostly built around multiple accounts: profiles, group launch, joining the right server, and keeping memory under control when several windows are open.

It's for people who play Roblox on Linux, mainly on KDE Plasma.

<p align="center">
  <img src="assets/screenshot.png" alt="ZORYA 2.3.0 window" width="880">
</p>

The interface is Russian only for now.

## Features

### Profiles
Every account gets its own profile with its own login, Roblox version and settings. Window size, graphics quality (1 to 10) and resource mode are set per profile. You can archive a profile you don't need. Its data stays and you can bring it back later.

### Multiple accounts
Launch a group of profiles with one button. Clients start one by one with a 3 second pause. Send the whole group to one server or let each profile keep its own address. If you might run out of memory, the launcher warns you.

### Joining a game
Roblox menu, Place ID, a game link or a VIP server link. The address is saved in the profile.

### Roblox versions
The version is pinned to the profile and doesn't update by itself. Official builds get their Roblox signature checked on import. You can pick your own APK too, but its signature isn't checked, so only use one you trust.

### Resources
- Balance: normal play.
- Performance: the game gets more CPU and disk priority.
- Memory saving: for several windows, memory gets freed earlier.

In Balance and Performance the active game stays out of swap as long as there's enough memory. In Balance and Memory saving, inactive windows slowly push unused memory to swap when RAM gets low.

Background FPS: 30 (default), 15, unlimited, or paused rendering (still experimental). In the game window you can go up to 240.

### Monitoring
FPS, smoothness and stutters, RAM, swap, CPU, VRAM (NVIDIA), history of the last 100 launches.

### Discord
Shows launch stage, game name and icon, session time. Off by default. If you switch Discord accounts, the status comes back on its own. Your Roblox account, server and links are not sent to Discord.

### Install and data
No `sudo`. Each version goes into its own folder and the old one stays. You log in inside Roblox itself.

## How it works

Roblox for Android has an x86-64 build, the same CPU type as a regular PC. So the game code runs directly, not through emulation. The Android functions the game needs come from the compatibility layer in [Cordial](https://github.com/luohoa97/cordial). The Roblox engine file on disk isn't modified.

| From Cordial | Made in ZORYA |
|---|---|
| Running the Android client on Linux | The launcher and the whole UI |
| Window, graphics, sound, input | Profiles, groups, launching one by one |
| Roblox account login | APK version management |
| APK signature check | Resource modes and background FPS limit |
| | Monitoring and launch history |
| | Discord status |
| | Core changes: FPS menu in the game window, more stable joining by link |

Cordial can run two accounts and join private servers on its own too.

## Requirements

- Linux x86-64, systemd
- Python 3.11+
- Qt 6.5+
- WebKitGTK 6.0

I build and test it on CachyOS with KDE Plasma (Wayland). Haven't tested other systems.

## Install

### Steam Deck (SteamOS)

The SteamOS build is out as a beta: English interface, gamepad control in the launcher, and the libraries SteamOS lacks are packed inside. Download `ZORYA-2.3.4-steamos-x86_64.zip` from [Releases](https://github.com/ARTEMKA-bit-blip/Zorya/releases/latest).

How to install it, the gamepad buttons and where to get the Roblox APK are on the [Steam Deck page](https://github.com/ARTEMKA-bit-blip/Zorya/tree/steamos).

### Regular Linux

Soon.

## Limitations

- The project is experimental.
- After a long break the first join by link takes 5-6 seconds instead of about 2.
- The regular Linux build is Russian only for now. The Steam Deck build is in English.
- The Steam Deck build hasn't been run on a real Deck yet, and Gaming Mode is untested.
- The Roblox APK isn't included.

## Numbers

One PC, 16 GB RAM, median of 3 launches in a row.

| | |
|---|---:|
| Launcher opens | 0.4 s |
| From "Play" to Roblox menu | 1.8 s |
| Roblox in menu | 846 MB |
| Roblox minimized for 2 minutes | 633 MB |

## Thanks

- [Cordial](https://github.com/luohoa97/cordial): game core, GPL-3.0-or-later
- TuxBlox: Discord connection, GPL-3.0-or-later
- soblox-rpc, BlankHtmlPage: game name and icon, MIT

## License

GPL-3.0-or-later.

Not affiliated with or endorsed by Roblox Corporation.
