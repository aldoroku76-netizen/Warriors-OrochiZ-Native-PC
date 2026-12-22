# Warriors Orochi Z Super Launcher v1.0.0

Rilis perdana **Warriors Orochi Z Super Launcher (`v1.0.0`)** untuk Windows 10/11 (64-bit). Satu aplikasi portable mandiri berbasis **Tauri v2 + Rust** yang mengintegrasikan core setup engine **[Defiance4331/wozmod](https://github.com/Defiance4331/wozmod)** (GPL-3.0), paket **Lokalisasi Bahasa Indonesia 100%** (35/35 komponen terverifikasi SHA-256), studio grafis/FOV, preset controller pre-launch, live battle trainer ramah-`Almighty`, serta offline save editor.

> **Penting:** Paket rilis ini **tidak menyertakan** file game komersial *Musou Orochi Z*, 3 berkas ISO, `xextool.exe`, maupun `pspdecrypt.exe`. Pengguna wajib menyiapkan berkas legal miliknya sendiri.

---

## Ringkasan Fitur

- **Built-in WOZMOD v0.3.1 Setup Engine (`engine/`):** Setup 4 langkah terintegrasi dari **[Defiance4331/wozmod](https://github.com/Defiance4331/wozmod)** (GPL-3.0) dengan validasi pre-flight otomatis (PE32, XDVDFS, ISO9660), Install / Reinstall / Uninstall satu klik, dan pembersihan otomatis sisa backup lokalisasi lama. Pengguna tidak perlu mengunduh `wozmod` secara terpisah.
- **Lokalisasi Bahasa Indonesia 100% (35/35 Komponen Terverifikasi SHA-256):**
  - 23.388 entri terjemahan di `table.bin` dan 31 berkas `captions/*.bin`.
  - Tekstur layar Start kustom (`entries/4085.bin`).
  - `hires.wozpatch` format **`WOZP2` v3 Full-Record Compressed** (56 record `HRS3`, render 2x supersampled 3-layer dengan warna interior cerah dan font serasi versi Inggris, 0 teks dobel, 0 clipping).
  - Backup atomik dan rollback satu klik ke English Original.
- **Display & Camera Studio:** Preset `4K Ultra 150% FOV`, `1080p 144Hz`, dan `Original`, borderless fullscreen, dan sinkronisasi `wozmod/settings.ini` + `save.dat`.
- **Pre-Launch Controller Lab:** Preset Xbox/XInput, PlayStation DualSense/DS4, dan Keyboard untuk mencegah crash menu *Option -> Controller* in-game.
- **Live Battle Trainer & Offline Save Editor:** Auto-attach real-time yang tersinkron dengan indikator footer launcher, **Infinite Musou ramah-`Almighty`** (AOB no-drain hook membaca effective max aktual), **Freeze Battle Timer aman** (event tick dan spawn officer tetap berjalan normal), serta editor `save.dat` dengan checksum `0x25F24`.
- **UI AAA Frosted-Glass & Anti-Freeze:** Window frameless dengan ikon PE Guo Jia multi-resolusi (16px sampai 256px), layout fluid, Lenis smooth scroll on-demand, dan seluruh command Rust berjalan asinkron (`async fn` + `spawn_blocking`).

---

## Cara Menggunakan Paket Portable

1. Unduh **`Warriors-Orochi-Z-Super-Launcher-v1.0.0-win64.zip`** dari aset rilis ini.
2. Verifikasi SHA-256 terhadap tabel di bawah atau berkas `SHA256SUMS.txt`.
3. Ekstrak seluruh isi arsip ke folder non-sistem (contoh: `D:\Tools\woz-launcher\`).
4. Pastikan Anda sudah memiliki:
   - Instalasi asli *Musou Orochi Z* (PC JP v1.00)
   - *Warriors Orochi* (Xbox 360 - USA ISO)
   - *Warriors Orochi 2* (Xbox 360 - USA ISO)
   - *Warriors Orochi 2* (PSP - USA ISO)
   - `xextool.exe` dan `pspdecrypt.exe`
5. Jalankan `woz-launcher.exe`, buka tab **Setup** untuk instalasi mod, lalu tab **Bahasa** untuk mengaktifkan Bahasa Indonesia 100%.

---

## Checksum SHA-256 Resmi

| Berkas | Ukuran | SHA-256 |
| :--- | :---: | :--- |
| `Warriors-Orochi-Z-Super-Launcher-v1.0.0-win64.zip` | 186.61 MB (`195,671,539` B) | `b4bbade98e63c4d812c7e7ec8d020bcf5ffe0acfe5e441ddd91f8ea6bd8c041b` |
| `woz-launcher.exe` | 3.60 MB (`3,775,488` B) | `24fb981093bb73c9f1d1affc36f1f6ad9213ae6330882490c4ad9b5672d81d4b` |
| `lang-packs/patches/hires.wozpatch` | 20.68 MB | `69f154e1c14b690a2e871c4c90bd99f0efdf45585832c7300d0f3155fe664118` |

---

## Kredit & Lisensi

- **Core Setup & Mod Runtime Engine:** **[WOZMOD v0.3.1 oleh Defiance4331](https://github.com/Defiance4331/wozmod)** (Lisensi **GPL-3.0**, salinan penuh ada di `engine/LICENSE` dan `engine/licenses/`).
- **Launcher Application & Indonesian Localization Pack:** Copyright (c) 2026 **Timotius** (lihat `LICENSE`).
- **Disclaimer:** Proyek fan independen, tidak berafiliasi dengan **KOEI TECMO GAMES CO., LTD.** atau **Omega Force**.
