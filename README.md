# WZMFORGE

Public release repository for **WZM 4.5.2 Offline** (`com.activision.callofduty.warzone`, `versionCode 3953`, Android `arm64-v8a`, `minSdk 33`).

> This repository hosts **compiled release packages only** (no source code).

## Downloads

Get the latest build from the **[Releases](https://github.com/Giannnxx/WZMFORGE/releases)** page.

## Highlights (`v21-stable`)

- **Built-in SAF Setup Importer:** Import the 13 GB game data directly from storage without root, Shizuku, or PC.
- **Fast 3D Lobby:** Event-driven 3D lobby boot with sub-second post-load reveal (`<1 s`) and real-time operator/skin/loadout sync.
- **Direct Match Flow:** Native `PLAY` button launch directly from the 3D lobby and no-restart return to lobby.
- **Snapdragon 8 Gen 2 / Adreno 740 Optimization Presets:**
  - `8G2 540p Max FPS` / `8G2 540p Ultra FPS` (native DRS preserved, CAS & FSR disabled, crisp Aniso 16x + mipBias -0.5)
  - `8G2 540p 60 Low-Lag` (120 Hz low-latency frame pacer locking flat 60 FPS with reduced GPU load & heat)
  - 1-tap `Disable all shadows` toggle
- **Built-in Real-Time Performance Overlay:** Toggleable HUD (`HUD: ON/OFF`) with FPS, 1% lows, frame time graph, GPU busy %, RAM, and battery temperature.
- **Clean Production Build:** Zero diagnostic Vulkan profiler hooks; byte-identical `libgame.so` and `resources.arsc`.

## Installation

1. Download the `.apks` bundle from **[Releases](https://github.com/Giannnxx/WZMFORGE/releases)**.
2. Install using **SAI (Split APKs Installer)** or another split-APK installer.
   - **Updating from a previous WZMFORGE build:** Install **in-place** (do **not** uninstall, or Android will delete your 13 GB game data in `Android/data`).
3. On first launch, use the built-in setup screen to select your WZM 4.5.2 data archive/folder.
4. Once verified, launch into the game. Tap the floating **WZ** button to open `OPTIONS → GRAPHICS` or toggle the performance HUD.

## Requirements

- Android 13+ (`minSdk 33`), `arm64-v8a`
- WZM 4.5.2 game data (~13 GB free storage)
