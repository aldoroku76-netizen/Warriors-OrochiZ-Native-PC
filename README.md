# Warriors Orochi Z Super Launcher

![Platform](https://img.shields.io/badge/Platform-Windows%20x64-1d4ed8?style=flat-square)
![Release](https://img.shields.io/badge/Release-v1.0.0-b91c1c?style=flat-square)
![Powered by WOZMOD](https://img.shields.io/badge/Powered%20by-Defiance4331%2Fwozmod-d4a94a?style=flat-square)
![Stack](https://img.shields.io/badge/Built%20with-Tauri%20v2%20%2B%20Rust-0f172a?style=flat-square)
![Localization](https://img.shields.io/badge/Bahasa%20Indonesia-100%25%20(35%2F35)-15803d?style=flat-square)
![License](https://img.shields.io/badge/License-Timotius%20%2F%20GPLv3%20Engine-334155?style=flat-square)

All-in-One native PC Super Launcher untuk **Musou Orochi Z / Warriors Orochi Z** yang menggabungkan setup engine **[Defiance4331/wozmod](https://github.com/Defiance4331/wozmod)**, **Lokalisasi Bahasa Indonesia 100%** (teks + tekstur HD `WOZP2` v3), studio grafis/FOV, preset controller pre-launch, live battle trainer ramah-`Almighty`, serta offline save editor dalam satu aplikasi ringan berbasis **Tauri v2 + Rust**.

> **Catatan Penting (Zero Game Files Included):**
> Repositori dan arsip rilis ini **HANYA** berisi aplikasi launcher, dokumentasi, dan runtime mod open-source. **TIDAK ADA** file game komersial *Musou Orochi Z*, file ISO, `xextool.exe`, maupun `pspdecrypt.exe` yang disertakan.

> **Kredit Engine Utama:**
> Setup engine dan runtime mod terintegrasi di dalam folder `engine/` sepenuhnya menggunakan karya **[WOZMOD v0.3.1 oleh Defiance4331](https://github.com/Defiance4331/wozmod)** berlisensi **GNU General Public License v3.0 (GPL-3.0)**. Pengguna **tidak perlu** mengunduh `wozmod` secara terpisah.

---

## Galeri Preview Launcher

| Play Stage (Hero Guo Jia) | Display & Camera Studio |
| :---: | :---: |
| ![Play Stage](docs/previews/preview-play.png) | ![Display Studio](docs/previews/preview-display.png) |

| Live Battle Trainer & Save Editor | Lokalisasi Bahasa Indonesia 100% |
| :---: | :---: |
| ![Trainer & Save](docs/previews/preview-trainer.png) | ![Bahasa Indonesia](docs/previews/preview-bahasa.png) |

| Game Setup 4 Langkah (Built-in WOZMOD) |
| :---: |
| ![Game Setup](docs/previews/preview-setup.png) |

---

## Berkas Wajib yang Harus Disiapkan Pengguna (Prerequisites)

Sebelum menjalankan instalasi mod pertama kali, pastikan Anda memiliki:

| Komponen | Keterangan | Disertakan di Rilis? |
| :--- | :--- | :---: |
| **Sistem Operasi** | Windows 10 / 11 (64-bit) dengan Microsoft Edge WebView2 Runtime | Bawaan Windows |
| **Folder Game Asli** | *Musou Orochi Z* PC JP v1.00 (`OROCHI_Z.exe`, `LINKDATA1/2`, `Voice.bin`) | Tidak (wajib milik sendiri) |
| **ISO 1** | *Warriors Orochi* (Xbox 360 - USA) | Tidak (wajib milik sendiri) |
| **ISO 2** | *Warriors Orochi 2* (Xbox 360 - USA) | Tidak (wajib milik sendiri) |
| **ISO 3** | *Warriors Orochi 2* (PSP - USA) | Tidak (wajib milik sendiri) |
| **Tool Dekripsi X360** | `xextool.exe` | Tidak (disediakan sendiri) |
| **Tool Dekripsi PSP** | `pspdecrypt.exe` | Tidak (disediakan sendiri) |
| **WOZMOD v0.3.1 Engine** | Terintegrasi di dalam `engine/` ([Defiance4331/wozmod](https://github.com/Defiance4331/wozmod)) | **Ya (Built-in)** |

---

## Fitur Utama

- **Built-in WOZMOD Setup (4 Langkah):** Validasi pre-flight otomatis untuk folder game (PE32), 3 ISO (XDVDFS / ISO9660), dan tool dekripsi, diikuti tombol satu klik Install / Reinstall / Uninstall yang otomatis membersihkan sisa backup lokalisasi lama sebelum eksekusi.
- **Lokalisasi Bahasa Indonesia 100% (35/35 Komponen Terverifikasi SHA-256):**
  - 23.388 string terjemahan pada `table.bin` dan 31 berkas `captions/*.bin`.
  - Tekstur layar Start kustom (`entries/4085.bin`).
  - `hires.wozpatch` format **`WOZP2` v3 Full-Record Compressed** (56 record `HRS3`, render 2x supersampled 3-layer dengan warna interior cerah dan font meniru versi Inggris asli, 0 teks dobel, 0 clipping).
  - *Atomic backup* & *one-click rollback* ke English Original.
- **Display & Camera Studio:** Preset cepat `4K Ultra 150% FOV`, `1080p 144Hz`, dan `Original`, kontrol borderless fullscreen, serta sinkronisasi langsung ke `wozmod/settings.ini` dan `save.dat`.
- **Pre-Launch Controller Lab:** Preset instan **Xbox / XInput**, **PlayStation DualSense / DS4**, dan **Keyboard** untuk menghindari crash klasik menu *Option -> Controller* di dalam game, dilengkapi mode pemetaan manual lanjutan.
- **Live Battle Trainer & Offline Save Editor:**
  - Auto-attach watcher otomatis yang tersinkron dengan indikator status di footer launcher.
  - Telemetri real-time HP, Musou, Stage K.O., dan Growth Points.
  - **Infinite Musou ramah-`Almighty`:** AOB no-drain hook yang membaca nilai *effective max* aktual saat pertempuran (termasuk bonus level/Focus/senjata) agar efek elemen skill fusion `Almighty` tetap aktif.
  - **Freeze Battle Timer aman:** Mencegah kalah karena batas waktu habis tanpa menghentikan master battle tick atau mengganggu kemunculan jendral/officer.
  - Editor `save.dat` dengan backup otomatis dan kalkulasi ulang checksum `0x25F24`.
- **Arsitektur Anti-Freeze:** Seluruh command Rust dijalankan asinkron (`async fn` + `spawn_blocking`) dengan penguncian `Mutex` mikrodetik sehingga perpindahan tab tetap responsif tanpa *Not Responding*.

---

## Panduan Cepat Instalasi & Penggunaan

1. Unduh berkas `Warriors-Orochi-Z-Super-Launcher-v1.0.0-win64.zip` dari halaman **GitHub Releases (`v1.0.0`)**.
2. Verifikasi integritas berkas menggunakan `SHA256SUMS.txt` (opsional, disarankan):
   ```powershell
   Get-FileHash -Algorithm SHA256 .\Warriors-Orochi-Z-Super-Launcher-v1.0.0-win64.zip
   ```
3. Ekstrak seluruh isi ZIP ke folder pilihan Anda (hindari folder sistem seperti `C:\Program Files\`).
4. Jalankan `woz-launcher.exe`.
5. Buka tab **Setup**, arahkan folder game *Musou Orochi Z*, 3 berkas ISO, `xextool.exe`, dan `pspdecrypt.exe`, lalu klik **Install / Reinstall**.
6. Setelah setup selesai, buka tab **Bahasa** dan klik **Terapkan Bahasa Indonesia** (35/35 komponen terverifikasi SHA-256).
7. Atur resolusi/FOV di tab **Display** dan pilih preset kontrol di tab **Controls**.
8. Kembali ke tab **Play** dan tekan **MAIN SEKARANG**.

> **Catatan Windows Defender / Controlled Folder Access:**
> Jika Windows memblokir akses baca/tulis ke folder `Documents\KOEI\` saat menyimpan konfigurasi atau backup `save.dat`, tambahkan `woz-launcher.exe` ke daftar pengecualian (*Allow an app through Controlled folder access*).

---

## Arsitektur Sistem

```mermaid
flowchart LR
    UI["Frontend React 19 + Tailwind v4<br/>(Frameless Frosted-Glass UI)"] --> IPC["Tauri v2 Async IPC<br/>(spawn_blocking)"]
    IPC --> SETUP["Setup Orchestrator<br/>(Built-in WOZMOD v0.3.1 Engine)"]
    IPC --> LOC["Localization Engine<br/>(WOZP2 v3 Full-Record + SHA-256)"]
    IPC --> CFG["Config & Save Engine<br/>(settings.ini, save.dat, inputmap)"]
    IPC --> TRN["Live Trainer Bridge<br/>(Win32 AOB / Auto-Attach)"]
    SETUP --> GAME["Musou Orochi Z<br/>(OROCHI_Z.exe + d3d9.dll)"]
    LOC --> GAME
    CFG --> GAME
    TRN --> GAME
```

---

## Struktur Paket Portable (`v1.0.0`)

```text
Warriors-Orochi-Z-Super-Launcher-v1.0.0-win64/
├── woz-launcher.exe              # Aplikasi launcher utama (Tauri v2 + Rust)
├── engine/                       # Runtime terintegrasi Defiance4331/wozmod v0.3.1 (GPL-3.0)
│   ├── LICENSE                   # Salinan penuh GPL-3.0
│   └── licenses/                 # 14 file pemberitahuan lisensi pustaka pihak ketiga
├── lang-packs/                   # Paket Lokalisasi Bahasa Indonesia 100%
│   ├── contract.json             # Manifest SHA-256 35 komponen
│   ├── id-ID/                    # 34 berkas Bahasa Indonesia
│   ├── en-original/              # 34 berkas English Original (rollback)
│   └── patches/
│       └── hires.wozpatch        # Patch tekstur HD WOZP2 v3 (56 record HRS3)
├── README.md
├── LICENSE
└── THIRD_PARTY_LICENSES.md
```

---

## Design & Frontend Engineering Stack

Pengembangan UI/UX, layout, ilustrasi arsitektur, smooth scroll, dan audit kualitas frontend mengikuti pipeline 5 repositori secara berurutan:

1. **`nextlevelbuilder/ui-ux-pro-max-skill`**: Kunci design system *Wei Sapphire / Abyssal Indigo / Imperial Gold / Lacquer Vermilion*, tipografi tegas, kontras tinggi, dan geometri *chamfered*.
2. **`Motionsites-AI/claude-skill`**: Struktur hero *full-bleed* Guo Jia, navigasi rail samping ala launcher AAA, serta koreografi micro-motion khusus GPU (`transform`, `opacity`).
3. **`darkroomengineering/lenis`**: Smooth scroll on-demand (`autoRaf: false`) pada panel konfigurasi panjang dengan `data-lenis-prevent` pada daftar internal dan kepatuhan `prefers-reduced-motion`.
4. **`heydamir/unslop`**: Audit anti-slop 9-pass untuk membersihkan pola generik, teks debug mentah, emoji sebagai ikon, dan elemen tanpa fungsi (`0` pelanggaran).
5. **`wheresryan22/anatomy`**: Komponen diagram arsitektur `EngineAnatomyRig` pada tab **System** yang terhubung ke status real-time proses, mod runtime, save data, dan paket lokalisasi.

---

## Kredit, Lisensi & Disclaimer

- **Launcher & Paket Lokalisasi Bahasa Indonesia:** Copyright (c) 2026 **Timotius** (lihat [LICENSE](LICENSE)).
- **Core Setup & Mod Runtime Engine:** **[WOZMOD v0.3.1](https://github.com/Defiance4331/wozmod)** oleh **Defiance4331**, berlisensi **GNU General Public License v3.0 (GPL-3.0)** (lihat [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) serta `engine/LICENSE` dan `engine/licenses/`).
- **Disclaimer:** Proyek ini bersifat independen dan **tidak berafiliasi** dengan **KOEI TECMO GAMES CO., LTD.** maupun **Omega Force**. Seluruh merek dagang dan aset game *Musou Orochi Z / Warriors Orochi Z* adalah hak milik pemegang hak cipta resminya.
