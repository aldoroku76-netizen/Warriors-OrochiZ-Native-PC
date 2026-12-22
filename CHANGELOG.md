# Changelog

All notable changes to **Warriors Orochi Z Super Launcher** are documented in
this file.

## [v1.0.0] - 2026-12-22

### Added
- **Standalone Super Launcher Architecture:** Integrated the core **WOZMOD
  v0.3.1** runtime engine by
  [Defiance4331/wozmod](https://github.com/Defiance4331/wozmod) (GPL-3.0)
  inside `engine/`, removing the need to install WOZMOD separately.
- **4-Step Game Setup Wizard (`Setup` tab):** Automated pre-flight verification
  for the `Musou Orochi Z` folder, 3 required ISO images (XDVDFS/ISO9660), and
  decryption tools (`xextool.exe`, `pspdecrypt.exe`), with one-click Install /
  Reinstall / Uninstall and automatic cleanup of stale localization backup
  folders.
- **100% Indonesian Localization Pack (35 Components, SHA-256 Verified):**
  - 23,388 translated entries across `table.bin` and 31 `captions/*.bin` files.
  - Custom Start screen lettering (`entries/4085.bin`).
  - `WOZP2` v3 full-record compressed HD texture patch (`hires.wozpatch`,
    56 `HRS3` records, 2x supersampled 3-layer bright interiors with color and
    font matching English textures, zero ghost pixels, zero clipping).
  - Atomic backup and one-click rollback to English Original.
- **Display and Camera Studio (`Display` tab):** Presets for 4K Ultra (150% FOV),
  1080p 144Hz, and Original, borderless fullscreen support, and synchronized
  writes to `wozmod/settings.ini` and `save.dat`.
- **Pre-Launch Controller Lab (`Controls` tab):** Ready-made Xbox/XInput,
  PlayStation DualSense/DS4, and Keyboard presets to avoid the in-game
  `Option -> Controller` crash, plus an advanced manual remap mode.
- **Live Battle Trainer and Offline Save Editor (`Trainer` tab):**
  - Auto-attach background watcher synced with the launcher footer status.
  - Real-time HP, Musou, Stage K.O., and Growth Points telemetry.
  - **Almighty-safe Infinite Musou** (AOB no-drain hook reading effective max
    Musou in battle so the `Almighty` weapon fusion skill stays active).
  - **Safe Freeze Battle Timer** (prevents time-up defeat without freezing the
    master battle event tick or blocking officer spawns).
  - Offline `save.dat` editor covering 96 officers with automatic backup and
    checksum recalculation (`0x25F24`).
- **Frosted-Glass AAA UI and Guo Jia Identity:** Custom frameless window,
  multi-resolution Guo Jia PE icon (16px to 256px), crisp hero cutout staging,
  fluid responsive grid, and on-demand Lenis smooth scroll.
- **Non-Blocking Async Backend:** All 26 Tauri commands execute via `async fn`
  + `spawn_blocking` with short-lived mutex locks, preventing Windows "Not
  Responding" freezes during tab switches.

### Attribution
- Built-in setup and runtime engine powered by
  [Defiance4331/wozmod](https://github.com/Defiance4331/wozmod) (GPL-3.0).
- Launcher application and Indonesian localization pack by Timotius.
