# WZMFORGE

Public release repository for **WZM 4.5.2 Offline** (`com.activision.callofduty.warzone`, `versionCode 3953`, Android `arm64-v8a`, `minSdk 33`).

> This repository hosts **compiled release packages only** (no source code).

## Downloads

Get the latest build from the **[Releases](https://github.com/Giannnxx/WZMFORGE/releases)** page.

## Highlights (`v22-stable`)

- **Accurate 1% Low Telemetry:** 512-frame rolling 5 s live 1% low HUD, per-30 s benchmark histograms (`p99 <= max_ms`), and separate active-combat metrics excluding spawn/death screens.
- **Zero Mid-Match Watchdog Jitter:** Eliminates recurring 15 s `lodScaleSkinned` watchdog writes and 400 ms verification stalls.
- **Android 16 ADPF (`PerformanceHintManager`):** Opt-in `OPTIONS → GRAPHICS → ADPF performance hint` running on a dedicated background thread (zero render-thread IPC, verified on `WZM_Main` & Vulkan render threads with 0 errors and 0 thermal penalty).
- **120 Hz Low-Latency Frame Pacing (`60 / 72 / 75 / 80 / 90 FPS`):**
  - `60 FPS (120Hz)` + ADPF: **`41.2–44.9 FPS` true 1% lows**, `p99 22–24 ms`, cool `28–36°C`
  - `72 FPS (120Hz)` + ADPF: **`72.7 FPS` avg / `40.4 FPS` 1% low** *(note: non-integer divisor on 120 Hz displays)*
- **Fast 3D Lobby (`<1 s` post-load reveal):** Event-driven 3D lobby boot with real-time operator, skin, and loadout sync.
- **Direct Match Flow:** Native `PLAY` button launch directly from the 3D lobby and no-restart return to lobby.
- **Built-in SAF Setup Importer & Performance HUD:** Zero root/Shizuku/PC setup, toggleable real-time HUD, byte-identical `libgame.so` and `resources.arsc`.

## Installation

1. Download the `.apks` bundle from **[Releases](https://github.com/Giannnxx/WZMFORGE/releases)**.
2. Install using **SAI (Split APKs Installer)** or another split-APK installer.
   - **Updating from a previous WZMFORGE build:** Install **in-place** (do **not** uninstall, or Android will delete your 13 GB game data in `Android/data`).
3. On first launch, use the built-in setup screen to select your WZM 4.5.2 data archive/folder.
4. Once verified, launch into the game. Tap the floating **WZ** button to open `OPTIONS → GRAPHICS` or toggle the performance HUD.

## Requirements

- Android 13+ (`minSdk 33`), `arm64-v8a`
- WZM 4.5.2 game data (~13 GB free storage)
