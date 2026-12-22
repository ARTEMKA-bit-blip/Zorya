<p align="center">
  <img src="assets/banner-steamos-en.svg" alt="ZORYA for SteamOS" width="100%">
</p>

<p align="center">English | <a href="README.ru.md">Русский</a></p>

<p align="center"><a href="https://github.com/ARTEMKA-bit-blip/Zorya">← Regular Linux version</a></p>

ZORYA runs the official Android Roblox client on Linux. No emulator, no container, no VM. This is the build for Steam Deck and other SteamOS devices: English interface, gamepad control in the launcher, and the libraries SteamOS doesn't have are packed inside.

> **Beta.** I haven't run it on a real Steam Deck yet, and Gaming Mode hasn't been tried at all. If you have a Deck and give it a go, please tell me in [Issues](https://github.com/ARTEMKA-bit-blip/Zorya/issues) what worked and what didn't.

<p align="center">
  <img src="assets/steamos/01-main.png" alt="ZORYA main window" width="880">
</p>

## What you need

- SteamOS 3.9
- A Roblox APK for x86_64. It isn't included. [Where to get it](#getting-the-roblox-apk)

## Install

1. Download `ZORYA-2.3.4-steamos-x86_64.zip` from [Releases](https://github.com/ARTEMKA-bit-blip/Zorya/releases/latest).
2. Switch to Desktop Mode and unpack the ZIP into your home folder.
3. Open Konsole in the unpacked folder and run:

```
python3 -I local_kit.py launch
```

4. Press **Install**. No password, no `sudo`.

ZORYA goes to `~/.local/opt/zorya/2.3.4` and shows up in the app menu. Profiles live in `~/.local/share/zorya/native`. Older versions and your data stay where they are.

**Log in to Roblox in Desktop Mode first.** The Roblox login window doesn't work in Gaming Mode.

## Getting the Roblox APK

Roblox doesn't give out the Android APK as a direct download, and the Play Store won't hand it to a PC. Most people take it from [APKMirror](https://www.apkmirror.com/apk/roblox-corporation/roblox/), which keeps the original files signed by Roblox.

1. Open the Roblox page on APKMirror and pick a recent version.
2. Choose the variant that has **x86_64** in its list of architectures. It's usually marked BUNDLE.
3. The file you get is an archive. Open it in Ark and pull out `base.apk` and `split_config.x86_64.apk` into the same folder.
4. In ZORYA press **Manage APK**, then **Choose APK…**, and pick `base.apk`.

ZORYA checks that the APK is signed by Roblox and won't take anything else. Don't use **Custom APK…** for files from the internet: that one skips the check.

## Gamepad in the launcher

| Button | What it does |
|---|---|
| Sticks, D-pad | Move between buttons, lists and fields |
| A | Press, open a list, open the on-screen keyboard on a text field |
| B | Close the dialog, go back |
| X | Play the selected profile |
| Y | Edit the profile, or make a new group on the Multi-launch page |
| L1 / R1 | Previous / next profile |
| View | Switch between Profiles and Multi-launch |
| Menu | Monitoring |

The buttons you can use right now are shown at the bottom of the window. If the keyboard doesn't open, press STEAM + X.

<p align="center">
  <img src="assets/steamos/03-editor.png" alt="Profile settings" width="430">
  <img src="assets/steamos/05-groups.png" alt="Multi-launch groups" width="430">
</p>

## Gamepad in the game

Roblox gets the sticks, triggers and buttons of any controller Linux sees as a gamepad. In Desktop Mode Steam makes the Deck's controls act like a mouse and keyboard. To switch to the gamepad layout, hold the Menu button (☰) for a few seconds. Hold it again to switch back.

Button pictures inside a game can show another brand of controller. The buttons themselves still work.

## What else is inside

Same launcher as the regular version: profiles, pinned Roblox versions, multi-launch, resource modes, monitoring and Discord status. More about all of that is on the [main page](https://github.com/ARTEMKA-bit-blip/Zorya).

<p align="center">
  <img src="assets/steamos/07-monitoring.png" alt="Monitoring" width="880">
</p>

The screenshots are from the real launcher window at about the size of the Deck's desktop, with test profiles. They weren't taken on a Deck.

## License and sources

GPL-3.0-or-later. Based on [Cordial](https://github.com/luohoa97/cordial) (game core), TuxBlox (Discord connection) and soblox-rpc by BlankHtmlPage (game name and icon, MIT). The full sources of ZORYA and of the Cordial revision it uses are attached to the release. Licenses of the bundled libraries are inside the ZIP in `lib/steamos`.

Not affiliated with or endorsed by Roblox Corporation or Valve.
