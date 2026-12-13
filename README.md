# Realmdeck

An Android launcher for World of Warcraft with official Battle.net play and the Classic Forever and Forever Plus private servers, plus graphics support for Mali/PanVK and Adreno/Turnip.

This is the public **documentation and releases** repository. Selected APK builds are published here.

## Downloads

**[Download Realmdeck 0.1.0 for Android ARM64](https://github.com/apazosg/Realmdeck-Android/releases/download/v0.1.0/Realmdeck-Android-0.1.0.apk)** (~177 MiB) · [Release notes](https://github.com/apazosg/Realmdeck-Android/releases/tag/v0.1.0) · [Website](https://realmdeck.fyi)

Each release describes its changes, version-specific instructions, and known limitations. New releases are published when we decide a version is ready to share.

See the [version numbering and release notes format](docs/releases.md). Starting with `0.0.1`, the app notifies you about new versions published here and lets you read their release notes and download updates. You can also check manually under **Settings → Check for app updates**, even if you have not installed the game.

## Features

- **In-app game installation**, with an initial client download and progressive game data downloads while you play.
- **Reuse an existing installation** by selecting its folder or copying its files from a computer.
- **Game client updates** directly from the launcher.
- **Mali/PanVK and Adreno/Turnip graphics support**, depending on device compatibility. No root required.
- **Account and saved credential management**, with passwords encrypted using Android Keystore and controls to set, update, or delete them.
- **Server selection** for official Battle.net, Classic Forever, and Forever Plus, with separate saved credentials for each.
- **Region selection and 720p or 1080p resolution**.
- **Realmdeck Go** adds a virtual joystick, a radial ability wheel and touch controls for spells, bags and quests. It is a GPLv3 fork of [ForeverGo](https://github.com/racha/ForeverGo) by [racha](https://github.com/racha) and contributors.
- **Voice-to-text chat** lets you review messages and choose a channel before sending. On-device recognition depends on your device and language.
- **Gamepads and the Android keyboard** remain available.
- **Performance overlay and diagnostic tools** accessible from the in-game menu.

The availability of a feature does not guarantee compatibility with every device or client version. Check the test results below and the release notes for the APK you install.

## Screenshots

### Game installation

![Game installation screen showing download progress and quick resolution settings](docs/images/instalacion.png)

## Requirements

- An **Android ARM64** device with a compatible GPU and drivers. On Mali devices, compatibility also depends on the kernel; having a Mali GPU alone is not enough.
- Sufficient free storage: allow around **60 GB for game data**, plus approximately **4 GB for the app and its runtime environment**. Initial usage is lower and grows as game data is downloaded progressively.
- An Internet connection; Wi-Fi is recommended for downloads.
- An account to access the game.

## Installation and getting started

### 1. Install the app

Download a published APK from [Releases](https://github.com/apazosg/Realmdeck-Android/releases) and install it on Android. If prompted, allow app installations from the app you use to open the APK.

To update, install the APK over your existing installation without uninstalling the app. If you already have 0.1.0 and want the corrected addon names, download the APK above manually. The version number has not changed.

The app is named **Realmdeck** and keeps the package name `app.wowforever.mali`.

### 2. Prepare the game files

Open the app and grant the requested **all files access** permission so it can manage the game folder.

- **New installation:** choose a location and tap **Download & Install**. The default folder is `/storage/emulated/0/WoW Forever/`. You do not need to download all game data before the first launch: the client downloads it as needed.
- **Existing installation:** use **Locate Existing Files** to select its folder. If you copy an installation from a computer, keep both the `Data/` folder and the hidden `.build.info` file at the root of the game folder.

### 3. Configure the app and play

1. Select official Battle.net, Classic Forever, or Forever Plus, then set up or update credentials for that server from the main screen. Credentials are separate and are not copied between servers.
2. Adjust the resolution using the quick settings and review **Settings** if needed.
3. Once the game files are ready, start the game from the launcher. The first launch sets up the runtime environment and may take a few minutes.

### 4. In-game controls and settings

- Press **Back** to open the side menu with keyboard, on-screen controls, performance, and exit options.
- In **Performance**, toggle frame generation (TFG), select 30, 45 or 60 FPS and compare original and visual FPS. TFG defaults to 45 FPS on supported configurations. It has been tested on selected Mali devices and remains experimental on Adreno.
- Gamepads use the game's built-in controller support.
- To return to configuration when the app starts the game automatically, press Back during the startup screen or hold **Start + Select + L2 + R2**.
- Enter additional authentication codes manually when required.

## Tested devices

| Device | Tested driver | Result |
| --- | --- | --- |
| **POCO X4 GT** | PanVK — Zenith 26.3.1 | Runs at low FPS (**<20**). |
| **POCO X8 Pro Max** | PanVK — Zenith 26.3.1 | Playable (**>30 FPS**). |
| **Google Pixel 10a** | Jim Vulkan R10 | User-tested: works perfectly at low settings (**>30 FPS**). |

## Reporting issues

Report bugs and errors through [GitHub Issues](https://github.com/apazosg/Realmdeck-Android/issues). To help us investigate, please include:

- The app version.
- Your device model and Android version.
- A description of the problem and the steps to reproduce it.
- What you expected to happen and what actually happened.
- Screenshots or logs, if available.

Unofficial community project, not affiliated with or endorsed by Blizzard Entertainment. This app's APKs do not include Blizzard game files.
