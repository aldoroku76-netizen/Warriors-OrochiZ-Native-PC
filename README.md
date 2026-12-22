# Warriors Orochi Z Super Launcher

![Platform](https://img.shields.io/badge/Platform-Windows%20x64-1d4ed8?style=flat-square)
![Release](https://img.shields.io/badge/Release-v1.0.0-b91c1c?style=flat-square)
![Powered by WOZMOD](https://img.shields.io/badge/Powered%20by-Defiance4331%2Fwozmod-d4a94a?style=flat-square)
![Stack](https://img.shields.io/badge/Built%20with-Tauri%20v2%20%2B%20Rust-0f172a?style=flat-square)
![Localization](https://img.shields.io/badge/Bahasa%20Indonesia-100%25%20(35%2F35)-15803d?style=flat-square)
![License](https://img.shields.io/badge/License-Timotius%20%2F%20GPLv3%20Engine-334155?style=flat-square)

All-in-One native PC Super Launcher untuk **Warriors Orochi Z (Musou Orochi Z)** yang mengintegrasikan core setup engine **[Defiance4331/wozmod](https://github.com/Defiance4331/wozmod)**, **Lokalisasi Bahasa Indonesia 100%** (teks + tekstur HD `WOZP2` v3), Display & Camera Studio (4K / 150% FOV), preset controller pre-launch, live battle trainer ramah-`Almighty`, serta offline save editor 96 perwira dalam satu paket portable berbasis **Tauri v2 + Rust**.

## Hero Showcase

<p align="center">
  <img src="docs/previews/01-launcher-play.jpg" alt="Warriors Orochi Z Super Launcher - Play Stage Hero Guo Jia" width="100%">
</p>

## Preview Tipis-Tipis In-Game (Bahasa Indonesia HD)

<table>
  <tr>
    <td align="center" width="33%">
      <img src="docs/previews/02-ingame-main-menu.jpg" alt="Menu Utama HD Bahasa Indonesia" width="100%"><br>
      <sub><b>Menu Utama</b> (Tekstur HD)</sub>
    </td>
    <td align="center" width="33%">
      <img src="docs/previews/03-ingame-camp.jpg" alt="Markas / Camp" width="100%"><br>
      <sub><b>Markas / Camp</b></sub>
    </td>
    <td align="center" width="33%">
      <img src="docs/previews/04-ingame-character.jpg" alt="Pilih Karakter" width="100%"><br>
      <sub><b>Pilih Karakter</b></sub>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="docs/previews/05-ingame-briefing.jpg" alt="Briefing & Teks Indonesia" width="100%"><br>
      <sub><b>Briefing &amp; Teks Indonesia</b></sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/previews/06-ingame-battle.jpg" alt="Pertempuran In-Game" width="100%"><br>
      <sub><b>Pertempuran In-Game</b></sub>
    </td>
  </tr>
</table>

> **Disclaimer & Kredit Upstream:**
> - Repositori dan paket rilis ini **TIDAK menyertakan** berkas game komersial *Musou Orochi Z*, 3 berkas ISO, `xextool.exe`, maupun `pspdecrypt.exe`.
> - Setup engine dan runtime mod terintegrasi di dalam `engine/` sepenuhnya menggunakan **[WOZMOD v0.3.1 oleh Defiance4331](https://github.com/Defiance4331/wozmod)** berlisensi **GNU General Public License v3.0 (GPL-3.0)**. Pengguna **tidak perlu** mengunduh `wozmod` secara terpisah.

---

## Berkas Wajib yang Harus Disiapkan Pengguna (Prerequisites)

| Komponen | Keterangan | Disertakan di Rilis? |
| :--- | :--- | :---: |
| **Sistem Operasi** | Windows 10 / 11 (64-bit) dengan Microsoft Edge WebView2 Runtime | Bawaan Windows |
| **Folder Game Asli** | *Musou Orochi Z* PC JP v1.00 (`OROCHI_Z.exe`, `LINKDATA1/2`, `Voice.bin`) | Tidak (milik pengguna) |
| **ISO 1** | *Warriors Orochi* (Xbox 360 - USA) | Tidak (milik pengguna) |
| **ISO 2** | *Warriors Orochi 2* (Xbox 360 - USA) | Tidak (milik pengguna) |
| **ISO 3** | *Warriors Orochi 2* (PSP - USA) | Tidak (milik pengguna) |
| **Tool Dekripsi X360** | `xextool.exe` | Tidak (disediakan sendiri) |
| **Tool Dekripsi PSP** | `pspdecrypt.exe` | Tidak (disediakan sendiri) |
| **WOZMOD v0.3.1 Engine** | Terintegrasi di dalam `engine/` ([Defiance4331/wozmod](https://github.com/Defiance4331/wozmod)) | **Ya (Built-in)** |

---

## Fitur Unggulan

- **Built-in WOZMOD Setup (4 Langkah):** Validasi pre-flight otomatis untuk folder game (PE32), 3 berkas ISO (XDVDFS / ISO9660), dan decryptor, dilengkapi Install / Reinstall / Uninstall satu klik serta pembersihan otomatis sisa backup lokalisasi lama.
- **Lokalisasi Bahasa Indonesia 100% (35/35 Komponen Terverifikasi SHA-256):** 23.388 entri terjemahan (`table.bin` + 31 `captions/*.bin`), layar Start kustom (`entries/4085.bin`), patch tekstur HD `hires.wozpatch` format **`WOZP2` v3 Full-Record Compressed** (56 record `HRS3`, warna dan font selaras 1:1 dengan versi Inggris asli, 0 teks dobel, 0 clipping), serta *atomic rollback* ke English Original.
- **Display & Camera Studio (4K / 150% FOV):** Preset `4K Ultra 150% FOV`, `1080p 144Hz`, dan `Original`, borderless fullscreen, serta sinkronisasi ke `wozmod/settings.ini` dan `save.dat`.
- **Pre-Launch Controller Lab (Anti-Crash):** Preset instan Xbox/XInput, PlayStation DualSense/DS4, dan Keyboard untuk mencegah crash klasik menu *Option -> Controller* di dalam game, plus mode remap manual lanjutan.
- **Live Battle Trainer & Save Editor 96 Perwira:** Auto-attach real-time tersinkron ke footer launcher, telemetri HP/Musou/K.O./GP, **Infinite Musou ramah-`Almighty`** (AOB no-drain hook membaca effective max aktual di battle), **Freeze Battle Timer aman** (event tick dan spawn officer tetap normal), serta editor `save.dat` dengan checksum `0x25F24`.
- **Arsitektur Anti-Freeze (26 Async Commands):** Seluruh command Rust dijalankan asinkron (`async fn` + `spawn_blocking`) dengan penguncian `Mutex` singkat agar perpindahan tab tetap mulus tanpa *Not Responding*.

---

## Panduan Instalasi & Setup Cepat

1. Unduh `Warriors-Orochi-Z-Super-Launcher-v1.0.0-win64.zip` dari halaman **GitHub Releases (`v1.0.0`)**.
2. Ekstrak seluruh isi ZIP ke folder non-sistem (contoh: `D:\Tools\woz-launcher\`). **Jangan pisahkan** `woz-launcher.exe` dari folder `engine/` dan `lang-packs/`.
3. Jalankan `woz-launcher.exe`.
4. Buka tab **Setup (4 Langkah)**, pilih folder `Musou Orochi Z`, 3 berkas ISO, `xextool.exe`, dan `pspdecrypt.exe`, lalu klik **Install / Reinstall**.
5. Buka tab **Bahasa**, klik **Terapkan Bahasa Indonesia** (35/35 komponen terverifikasi SHA-256).
6. Sesuaikan resolusi/FOV di tab **Display** dan preset kontrol di tab **Controls**.
7. Kembali ke tab **Play** dan tekan **MAIN SEKARANG**.

> **Catatan Windows Defender (Controlled Folder Access):**
> Jika akses tulis ke `Documents\KOEI\` diblokir saat menyimpan pengaturan atau backup `save.dat`, izinkan `woz-launcher.exe` melalui menu *Allow an app through Controlled folder access*.

---

## Arsitektur Teknis Launcher

```mermaid
flowchart LR
    UI["React + TypeScript<br/>(WebView2)"] <--> IPC["Tauri v2 Async IPC<br/>(26 commands + spawn_blocking)"]
    IPC <--> CORE["Rust Native Core<br/>(wozmod_cli, WOZP2 engine,<br/>Win32/AOB bridge, save/inputmap/settings)"]
    CORE <--> TARGET["Target Layer<br/>(Built-in Defiance4331/wozmod,<br/>OROCHI_Z.exe, hires.bin/table.bin,<br/>Documents\\KOEI)"]
```

```text
Warriors-Orochi-Z-Super-Launcher-v1.0.0-win64/
├── woz-launcher.exe              # Aplikasi launcher utama (Tauri v2 + Rust)
├── engine/                       # Runtime terintegrasi Defiance4331/wozmod v0.3.1 (GPL-3.0)
│   ├── LICENSE                   # Salinan penuh GPL-3.0
│   └── licenses/                 # 14 file pemberitahuan lisensi pihak ketiga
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

### Design & Frontend Engineering Stack

1. [`nextlevelbuilder/ui-ux-pro-max-skill`](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill): Design system *Wei Sapphire / Abyssal Indigo / Imperial Gold / Lacquer Vermilion*, kontras tinggi, tipografi tegas, dan geometri *chamfered*.
2. [`Motionsites-AI/claude-skill`](https://github.com/Motionsites-AI/claude-skill): Struktur hero *full-bleed* Guo Jia, navigasi rail ramping, dan micro-motion khusus GPU (`transform`, `opacity`).
3. [`darkroomengineering/lenis`](https://github.com/darkroomengineering/lenis): Smooth scroll on-demand (`autoRaf: false`) dengan `data-lenis-prevent` pada daftar internal dan kepatuhan `prefers-reduced-motion`.
4. [`heydamir/unslop`](https://github.com/heydamir/unslop): Audit anti-slop 9-pass (`0` pelanggaran) pada antarmuka dan copy dokumentasi.
5. [`wheresryan22/anatomy`](https://github.com/wheresryan22/anatomy): Referensi frontend dan komponen `EngineAnatomyRig` pada tab **System** yang membaca status real-time proses, mod runtime, save data, dan lokalisasi.

---

## Credits & Lisensi

- **Launcher & Lokalisasi Bahasa Indonesia:** Copyright (c) 2026 **Timotius** (lihat [LICENSE](LICENSE)).
- **Core Setup & Mod Runtime Engine:** **[Defiance4331/wozmod](https://github.com/Defiance4331/wozmod)** (WOZMOD v0.3.1, lisensi **GPL-3.0**; lihat [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md), `engine/LICENSE`, dan `engine/licenses/`).
- **Disclaimer:** Proyek independen non-komersial dan **tidak berafiliasi** dengan **KOEI TECMO GAMES CO., LTD.** maupun **Omega Force**.
