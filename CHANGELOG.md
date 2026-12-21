# Changelog

Semua perubahan signifikan pada **Warriors Orochi Z Native PC Super Launcher (`woz-launcher`)** dicatat di dokumen ini.

## [1.0.0] - 2026-12-21

### Added
- **Built-in WOZMOD 0.3.1 Engine (Setup 4 Langkah):** Integrasi runtime mandiri di dalam paket distribusi sehingga pengguna tidak perlu mengunduh `wozmod` terpisah. Dilengkapi validasi pre-flight otomatis (PE32, XDVDFS, ISO9660), auto-cleanup folder peninggalan `.woz-localization-backup`, serta tombol Install / Reinstall / Uninstall satu klik.
- **Lokalisasi Bahasa Indonesia 100% (35 Komponen Terverifikasi SHA-256):**
  - `23.388` entri dialog, menu, dan daftar jurus (`table.bin`, 31 `captions/*.bin`, `entries/4079.bin`, serta `entries/4085.bin` untuk Layar Start `Timotius - Tekan start - Timotius`).
  - `56` record tekstur HD `HRS3` dalam format baru **`WOZP2` Full-Record Compressed (zlib)** (`20.68 MB`, turun dari `64.41 MB`), dengan 2x supersampling 3-layer (shadow/halo, pure outer stroke, solid bright `alpha=255` interior fill) yang menyamai warna, font, dan tingkat kecerahan tekstur Inggris asli pada kondisi *Selected (100%)* maupun *Unselected (55%)*.
  - Atomic staging, verifikasi SHA-256 per-block pasca-tulis (`sync_all()`), backup otomatis, serta tombol *Paksa Pulihkan English Original* untuk reset bersih.
- **Display & Camera Studio:** Preset 4K Ultra / 1080p 144Hz / Original, slider FOV hingga 150% dengan pratinjau horizon, kontrol borderless fullscreen, kualitas grafis stok game, dan sinkronisasi langsung ke `settings.ini` serta `save.dat`.
- **Pre-Launch Controller Lab:** Preset instan Xbox / XInput, PlayStation DualSense / DS4, dan Keyboard untuk mencegah crash klasik pada menu *Option -> Controller* in-game, disertai mode lanjutan untuk edit mapping manual 21 aksi.
- **Live Battle Trainer & Offline Save Editor:** Telemetri real-time (HP, Musou, K.O., GP, Timer), auto-attach background watcher, *Infinite Musou* ramah-Almighty (AOB hook anti-drain membaca *effective max* aktual), *Freeze Battle Timer* aman (tidak menghentikan event scheduler maupun spawn jendral), *One-Hit Kill*, *Lock K.O. 9999*, serta Save Editor 96 perwira dengan hitung ulang checksum otomatis.
- **Arsitektur Anti-Freeze & Antarmuka AAA:** Seluruh 26 command Tauri v2 berjalan asinkron (`async fn` + `spawn_blocking`) tanpa memblokir main thread (`0` *Not Responding* pada stress test UIA 14 klik), window frameless frosted-glass, hero tajam Guo Jia, dan ikon PE multi-resolusi (7/7 frame 16px-256px).
