# Warriors Orochi Z Native PC Super Launcher

[![Platform](https://img.shields.io/badge/Platform-Windows%20x64-1f4b99)](https://github.com/aldoroku76-netizen/Warriors-OrochiZ-Native-PC/releases)
[![Release](https://img.shields.io/badge/Release-v1.0.0-c83e3b)](https://github.com/aldoroku76-netizen/Warriors-OrochiZ-Native-PC/releases/tag/v1.0.0)
[![Engine](https://img.shields.io/badge/Engine-Tauri%20v2%20%2B%20Rust-d8b165)](https://tauri.app/)
[![Localization](https://img.shields.io/badge/Localization-Bahasa%20Indonesia%20100%25-2eb87e)](https://github.com/aldoroku76-netizen/Warriors-OrochiZ-Native-PC)
[![License](https://img.shields.io/badge/License-Timotius%20%7C%20GPLv3%20Engine-525d7a)](./LICENSE)

Peluncur desktop mandiri (*All-in-One Native PC Super Launcher*) untuk **Warriors Orochi Z / Musou Orochi Z** yang mengintegrasikan engine modifikasi `wozmod 0.3.1`, paket lokalisasi **Bahasa Indonesia 100%** (teks dan tekstur HD `WOZP2`), studio grafis 4K/FOV, preset kontroler anti-crash, trainer pertempuran aman, dan editor file simpanan 96 perwira dalam satu antarmuka modern bebas *freeze*.

---

## Galeri Preview

### Antarmuka Launcher (Guo Jia Hero & Frosted-Glass UI)

| Halaman Utama (Play) | Pengaturan Display & FOV |
| :---: | :---: |
| ![Play Stage](docs/previews/preview-play.png) | ![Display Studio](docs/previews/preview-display.png) |

| Trainer & Editor Simpanan | Lokalisasi Bahasa Indonesia 100% |
| :---: | :---: |
| ![Trainer & Save](docs/previews/preview-trainer.png) | ![Localization Center](docs/previews/preview-bahasa.png) |

| Game Setup (4 Langkah Mandiri) |
| :---: |
| ![Game Setup](docs/previews/preview-setup.png) |

---

## Ringkasan Proyek & Disclaimer Penting

Paket rilis ini adalah alat komunitas **mandiri** (*portable*) yang **TIDAK menyertakan**:
- Berkas game komersial *Musou Orochi Z / Warriors Orochi Z* (`OROCHI_Z.exe`, `LINKDATA1/2`, `Voice.bin`).
- Berkas *Disc Image* (ISO) Xbox 360 maupun PSP.
- Alat dekripsi biner pihak ketiga (`xextool.exe`, `pspdecrypt.exe`).

Seluruh pengguna wajib menyediakan salinan legal game, 3 berkas ISO, dan 2 alat dekripsi masing-masing. Proyek ini tidak berafiliasi dengan **KOEI TECMO GAMES CO., LTD.** atau **Omega Force**.

---

## Prasyarat Berkas (Prerequisites)

Siapkan seluruh berkas berikut sebelum menjalankan proses setup di dalam launcher:

| Komponen | Keterangan |
| :--- | :--- |
| **Sistem Operasi** | Windows 10 / 11 (64-bit) dengan Microsoft Edge WebView2 Runtime |
| **Game Dasar** | Instalasi asli **Musou Orochi Z (PC JP v1.00)** (`OROCHI_Z.exe`, `LINKDATA1/2`, `Voice.bin`) |
| **ISO 1** | *Warriors Orochi* (Xbox 360, USA) |
| **ISO 2** | *Warriors Orochi 2* (Xbox 360, USA) |
| **ISO 3** | *Warriors Orochi 2* (PSP, USA) |
| **Decryptor 1** | `xextool.exe` (untuk dekripsi Xbox 360 XEX) |
| **Decryptor 2** | `pspdecrypt.exe` (untuk dekripsi PSP EBOOT) |

> **Catatan:** Pengguna **TIDAK perlu mengunduh `wozmod` secara terpisah**. Runtime inti `wozmod 0.3.1` beserta seluruh berkas lisensi GPLv3 sudah terintegrasi langsung di dalam folder `engine/` pada paket rilis.

---

## Fitur Unggulan

- **Built-in WOZMOD Engine (Setup 4 Langkah):** Validasi pre-flight otomatis terhadap folder game, 3 ISO (XDVDFS / ISO9660), dan 2 alat dekripsi. Mendukung instalasi, instal ulang, pembersihan sisa folder backup lama otomatis, dan uninstall satu klik.
- **Lokalisasi Bahasa Indonesia 100% (35 Komponen Terverifikasi SHA-256):**
  - `23.388` entri dialog, menu, dan daftar jurus (`table.bin`, 31 berkas `captions/*.bin`, `entries/4079.bin`, serta `entries/4085.bin` untuk layar judul `Timotius - Tekan start - Timotius`).
  - `56` record tekstur HD `HRS3` dalam format **`WOZP2` Full-Record Compressed (zlib)** (`20.68 MB`): menyapu bersih sisa piksel lama (*0 teks dobel*), 0 clipping UV, tinggi huruf seragam, dan 2x supersampling 3-layer agar warna dan tingkat kecerahan identik dengan versi Inggris asli pada kondisi *Selected* (100%) maupun *Unselected* (55%).
  - Atomic staging dengan verifikasi SHA-256 per-block dan rollback aman ke *English Original*.
- **Display & Camera Studio:** Preset cepat *4K Ultra + 150% FOV*, *1080p 144Hz*, dan *Original*. Mengatur resolusi, mode borderless fullscreen, batas FPS, VSync, volume audio, serta kualitas grafis dengan sinkronisasi langsung ke `settings.ini` dan `save.dat`.
- **Pre-Launch Controller Lab:** Preset instan **Xbox / XInput**, **PlayStation DualSense / DS4**, dan **Keyboard Bawaan** untuk mencegah crash klasik saat membuka menu *Option -> Controller* di dalam game, lengkap dengan mode lanjutan untuk edit mapping manual 21 aksi.
- **Live Battle Trainer & Offline Save Editor:** Telemetri real-time (HP, Musou, K.O., Growth Points, Waktu), auto-attach saat game berjalan, **Infinite Musou ramah-Almighty** (AOB hook anti-drain membaca *effective max* aktual), **Freeze Battle Timer aman** (tidak menghentikan event scheduler maupun spawn jendral), *One-Hit Kill*, *Lock K.O. 9999*, serta Save Editor 96 perwira dengan hitung ulang checksum otomatis.
- **Arsitektur Anti-Freeze:** Seluruh 26 command backend Rust berjalan asinkron (`async fn` + `spawn_blocking`) sehingga antarmuka tetap responsif (*0 Not Responding*) saat membaca hash file besar maupun memindai memori proses.

---

## Panduan Instalasi & Setup Cepat

1. **Unduh & Ekstrak:** Unduh `Warriors-Orochi-Z-Super-Launcher-v1.0.0-win64.zip` dan `SHA256SUMS.txt` dari halaman [Releases](https://github.com/aldoroku76-netizen/Warriors-OrochiZ-Native-PC/releases/tag/v1.0.0). Ekstrak ke folder lokal pilihan (disarankan di sebelah folder `Musou Orochi Z`).
2. **Jalankan Setup (4 Langkah):** Buka `woz-launcher.exe`, masuk ke tab **Setup**, arahkan folder game, 3 berkas ISO, dan 2 alat dekripsi (`xextool.exe`, `pspdecrypt.exe`), lalu klik **Instal / Instal Ulang**.
3. **Terapkan Bahasa Indonesia:** Setelah instalasi selesai, buka tab **Bahasa**, lalu klik **Terapkan Bahasa Indonesia**. Salinan *English Original* akan disimpan otomatis ke folder `backups/`. *(Apabila file lama berstatus Tidak Dikenali akibat bekas modifikasi sebelumnya, gunakan tombol **Paksa Pulihkan English Original** sekali terlebih dahulu.)*
4. **Mainkan:** Sesuaikan resolusi/FOV di tab **Display** dan kontroler di tab **Controls**, lalu tekan **MAIN SEKARANG** di tab **Play**.

### Troubleshooting Singkat
- **Gagal menulis `save.dat` atau `inputmap*.dat`:** Pastikan fitur **Windows Defender Controlled Folder Access** tidak memblokir `woz-launcher.exe` saat mengakses `Documents\KOEI\Musou OROCHI Z\`. Tambahkan pengecualian untuk `woz-launcher.exe` jika diperlukan.
- **Bahasa game kembali berubah / status Tidak Dikenali:** Pastikan `OROCHI_Z.exe` sudah ditutup, lalu jalankan **Paksa Pulihkan English Original** dari tab **Bahasa** sebelum menerapkan ulang Bahasa Indonesia.

---

## Arsitektur Teknis

```mermaid
flowchart LR
  UI["React + TypeScript + Tailwind v4<br/>(WebView2 Frosted-Glass UI)"]
  IPC["IPC Async Command Bus<br/>(26 Tauri v2 async fn + spawn_blocking)"]
  CORE["Rust Native Core<br/>wozmod_cli | localization WOZP2<br/>trainer AOB bridge | config & save parsers"]
  T1["Built-in WOZMOD 0.3.1<br/>(engine/)"]
  T2["OROCHI_Z.exe Memory<br/>(Win32 Read/Write/Hook)"]
  T3["hires.bin / table.bin / entries<br/>(Atomic Swap + SHA-256)"]
  T4["Documents\\KOEI\\Musou OROCHI Z<br/>(save.dat & inputmap1/2.dat)"]

  UI <--> IPC
  IPC <--> CORE
  CORE --> T1
  CORE <--> T2
  CORE <--> T3
  CORE <--> T4
```

### Struktur Paket Distribusi Portabel
```text
Warriors-Orochi-Z-Super-Launcher-v1.0.0-win64/
├── woz-launcher.exe           # Aplikasi peluncur utama (Tauri v2 + Rust)
├── engine/                    # Runtime terintegrasi wozmod 0.3.1 (GPL-3.0)
│   ├── wozmod.exe
│   ├── _internal/
│   ├── LICENSE                # Teks penuh GPL-3.0
│   └── licenses/              # Pemberitahuan pustaka pihak ketiga
├── lang-packs/                # Paket lokalisasi Bahasa Indonesia & EN asli
│   ├── contract.json          # Manifes & hash SHA-256 35 komponen
│   ├── id-ID/                 # 34 berkas penuh Bahasa Indonesia
│   ├── en-original/           # 34 berkas penuh English Original
│   └── patches/
│       └── hires.wozpatch     # Patch full-record terkompresi WOZP2 v3 (20.68 MB)
├── README.md
├── LICENSE
└── THIRD_PARTY_LICENSES.md
```

### Design & Frontend Engineering Stack
1. `nextlevelbuilder/ui-ux-pro-max-skill` (https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) - Design system
2. `Motionsites-AI/claude-skill` (https://github.com/Motionsites-AI/claude-skill) - Layout & motion
3. `darkroomengineering/lenis` (https://github.com/darkroomengineering/lenis) - Smooth scroll
4. `heydamir/unslop` (https://github.com/heydamir/unslop) - Audit anti-slop
5. `wheresryan22/anatomy` (https://github.com/wheresryan22/anatomy) - Referensi frontend & diagram arsitektur `EngineAnatomyRig`

---

## Lisensi & Atribusi

- **Peluncur (`woz-launcher.exe`) & Paket Lokalisasi Bahasa Indonesia:** Hak cipta (c) 2026 **Timotius** ([`LICENSE`](./LICENSE)).
- **Runtime Terintegrasi (`engine/`):** **wozmod 0.3.1** di bawah **GNU General Public License v3.0 (GPL-3.0)** beserta seluruh pemberitahuan pustaka di [`THIRD_PARTY_LICENSES.md`](./THIRD_PARTY_LICENSES.md) dan `engine/licenses/`.
- **Disclaimer:** *Warriors Orochi Z / Musou Orochi Z* adalah hak cipta **KOEI TECMO GAMES CO., LTD.** / **Omega Force**. Proyek komunitas ini tidak berafiliasi dengan pemegang hak cipta resmi.
