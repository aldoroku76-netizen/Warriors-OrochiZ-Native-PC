# Warriors Orochi Z Super Launcher v1.0.0

Rilis perdana **Warriors Orochi Z Super Launcher (`v1.0.0`)** untuk Windows 10/11 (64-bit). Satu aplikasi portable mandiri berbasis **Tauri v2 + Rust** yang mengintegrasikan core setup engine **[Defiance4331/wozmod](https://github.com/Defiance4331/wozmod)** (GPL-3.0), paket **Lokalisasi Bahasa Indonesia 100%** (35/35 komponen terverifikasi SHA-256), studio grafis/FOV, preset controller pre-launch, live battle trainer ramah-`Almighty`, serta offline save editor 96 perwira.

## Preview Tipis-Tipis

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/aldoroku76-netizen/Warriors-OrochiZ-Native-PC/main/docs/previews/07-launcher-bahasa.png" alt="Tab Bahasa - Lokalisasi Indonesia 100%" width="100%"><br>
      <sub><b>Tab Bahasa</b> - Lokalisasi Indonesia 100%</sub>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/aldoroku76-netizen/Warriors-OrochiZ-Native-PC/main/docs/previews/08-launcher-display.png" alt="Tab Display - Resolusi 4K & Kamera FOV" width="100%"><br>
      <sub><b>Tab Display</b> - Resolusi 4K &amp; Kamera FOV</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/aldoroku76-netizen/Warriors-OrochiZ-Native-PC/main/docs/previews/09-launcher-setup.png" alt="Tab Setup - Pemasangan Mandiri 4 Langkah" width="100%"><br>
      <sub><b>Tab Setup</b> - Pemasangan Mandiri 4 Langkah</sub>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/aldoroku76-netizen/Warriors-OrochiZ-Native-PC/main/docs/previews/10-launcher-trainer.png" alt="Tab Trainer - Live Cheat & Save Editor" width="100%"><br>
      <sub><b>Tab Trainer</b> - Live Cheat &amp; Save Editor</sub>
    </td>
  </tr>
</table>

> **Penting:** Paket rilis ini **tidak menyertakan** file game komersial *Musou Orochi Z*, 3 berkas ISO, `xextool.exe`, maupun `pspdecrypt.exe`. Pengguna wajib menyiapkan berkas legal miliknya sendiri.

---

## Ringkasan Fitur

- **Built-in WOZMOD v0.3.1 Setup Engine (`engine/`):** Setup 4 langkah terintegrasi dari **[Defiance4331/wozmod](https://github.com/Defiance4331/wozmod)** (GPL-3.0) dengan validasi pre-flight otomatis (PE32, XDVDFS, ISO9660), Install / Reinstall / Uninstall satu klik, dan pembersihan otomatis sisa backup lokalisasi lama. Pengguna tidak perlu mengunduh `wozmod` secara terpisah.
- **Lokalisasi Bahasa Indonesia 100% (35/35 Komponen Terverifikasi SHA-256):** 23.388 entri terjemahan (`table.bin` + 31 `captions/*.bin`), layar Start kustom (`entries/4085.bin`), `hires.wozpatch` format **`WOZP2` v3 Full-Record Compressed** (56 record `HRS3`, warna dan font selaras 1:1 versi Inggris, 0 teks dobel, 0 clipping), serta backup atomik dan rollback satu klik ke English Original.
- **Display & Camera Studio:** Preset `4K Ultra 150% FOV`, `1080p 144Hz`, dan `Original`, borderless fullscreen, dan sinkronisasi `wozmod/settings.ini` + `save.dat`.
- **Pre-Launch Controller Lab:** Preset Xbox/XInput, PlayStation DualSense/DS4, dan Keyboard untuk mencegah crash menu *Option -> Controller* in-game.
- **Live Battle Trainer & Save Editor 96 Perwira:** Auto-attach real-time tersinkron dengan footer launcher, **Infinite Musou ramah-`Almighty`** (AOB no-drain hook membaca effective max aktual), **Freeze Battle Timer aman** (event tick dan spawn officer tetap normal), serta editor `save.dat` dengan checksum `0x25F24`.
- **UI AAA Frosted-Glass & Anti-Freeze:** Window frameless ikon PE Guo Jia (16px sampai 256px), layout fluid, Lenis smooth scroll on-demand, dan 26 command Rust asinkron (`async fn` + `spawn_blocking`).

---

## Cara Menggunakan Paket Portable

1. Unduh **`Warriors-Orochi-Z-Super-Launcher-v1.0.0-win64.zip`** dari aset rilis ini.
2. Verifikasi SHA-256 terhadap tabel di bawah atau berkas `SHA256SUMS.txt`.
3. Ekstrak seluruh isi arsip ke folder non-sistem (contoh: `D:\Tools\woz-launcher\`). **Jangan pisahkan** `woz-launcher.exe` dari folder `engine/` dan `lang-packs/`.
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
| `Warriors-Orochi-Z-Super-Launcher-v1.0.0-win64.zip` | 186.61 MB (`195,671,092` B) | `b7a9bc01091dbc03652d42ead536ec4a3db3d0069be54e952661207365ad88ec` |
| `woz-launcher.exe` | 3.60 MB (`3,775,488` B) | `24fb981093bb73c9f1d1affc36f1f6ad9213ae6330882490c4ad9b5672d81d4b` |
| `lang-packs/patches/hires.wozpatch` | 20.68 MB | `69f154e1c14b690a2e871c4c90bd99f0efdf45585832c7300d0f3155fe664118` |

---

## Kredit & Lisensi

- **Core Setup & Mod Runtime Engine:** **[WOZMOD v0.3.1 oleh Defiance4331](https://github.com/Defiance4331/wozmod)** (Lisensi **GPL-3.0**, salinan penuh ada di `engine/LICENSE` dan `engine/licenses/`).
- **Launcher Application & Indonesian Localization Pack:** Copyright (c) 2026 **Timotius** (lihat `LICENSE`).
- **Disclaimer:** Proyek fan independen, tidak berafiliasi dengan **KOEI TECMO GAMES CO., LTD.** atau **Omega Force**.
