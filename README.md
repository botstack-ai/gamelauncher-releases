<img src="assets/nexa.png" width="72" alt="Nexa app icon">

# Nexa

Nexa is a local-first desktop game launcher for Windows and Linux. It brings games from multiple storefronts into one library, tracks playtime as you play, and adds achievements that work across your collection.

[Download the latest release](https://github.com/botstack-ai/gamelauncher-releases/releases/latest) · [Browse all releases](https://github.com/botstack-ai/gamelauncher-releases/releases)

## What Nexa does

- **One library.** Import supported games from Steam, Epic Games, GOG, and itch.io, or add games manually. Store detection varies by platform.
- **Playtime tracking.** Track sessions automatically and see how much time you spend in each game.
- **Achievements.** Unlock Nexa achievements, earn XP, and see an in-game notification when you reach a milestone.
- **Custom artwork.** Nexa fills in Steam artwork and metadata automatically. You can edit game details and choose your own covers and backgrounds.
- **Works offline.** The library, playtime, and achievements are stored locally. Signing in enables optional sync across devices.

Nexa uses **Rust** and **Tauri 2** for the desktop app, **React** and **Vite** for the interface, and **SQLite** for local data.

## Install

1. Open the [latest release](https://github.com/botstack-ai/gamelauncher-releases/releases/latest) and expand **Assets**.
2. On **Windows x64**, download and run the `GameLauncher_<version>_x64-setup.exe` installer. The file keeps the original GameLauncher name, and the app appears as **Nexa** in the Start menu. The Windows installer is currently unsigned, so SmartScreen may show a warning.
3. On **Linux x86_64**, download the `GameLauncher_<version>_amd64.AppImage`, mark it as executable, and launch it.

Once installed, open **Settings → Updates** to check for new versions. This repository distributes the desktop installers and the files used by the in-app updater.
