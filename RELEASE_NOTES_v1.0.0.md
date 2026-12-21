# v1.0.0 - Warriors Orochi Z Native PC Super Launcher

Rilis perdana **All-in-One Native PC Super Launcher** untuk **Warriors Orochi Z / Musou Orochi Z** (Windows 64-bit).

---

## Sorotan Rilis

- **Built-in WOZMOD 0.3.1 Engine (Setup 4 Langkah):** Tidak perlu mengunduh `wozmod` secara terpisah. Validasi pre-flight otomatis (PE32, XDVDFS, ISO9660), auto-cleanup sisa `.woz-localization-backup`, dan Install / Reinstall / Uninstall satu klik.
- **Lokalisasi Bahasa Indonesia 100% (35 Komponen Terverifikasi SHA-256):**
  - `23.388` entri dialog, menu, dan daftar jurus (`table.bin`, 31 `captions/*.bin`, `entries/4079.bin`, dan `entries/4085.bin` Layar Start `Timotius - Tekan start - Timotius`).
  - `56` record tekstur HD `HRS3` dalam format **`WOZP2` Full-Record Compressed (zlib)** (`20.68 MB`): 0 teks dobel, 0 clipping UV, tinggi huruf seragam, dan 2x supersampling 3-layer sehingga warna/kecerahan identik dengan versi Inggris asli di kondisi *Selected (100%)* maupun *Unselected (55%)*.
  - Atomic staging + verifikasi SHA-256 per-block + rollback aman ke *English Original*.
- **Display & Camera Studio:** Preset *4K Ultra + 150% FOV*, *1080p 144Hz*, dan *Original*; borderless fullscreen; sinkronisasi langsung ke `settings.ini` dan `save.dat`.
- **Pre-Launch Controller Lab:** Preset instan **Xbox / XInput**, **PlayStation DualSense / DS4**, dan **Keyboard Bawaan** untuk mencegah crash menu *Option -> Controller* in-game.
- **Live Battle Trainer & Offline Save Editor:** Telemetri real-time, auto-attach, **Infinite Musou ramah-Almighty**, **Freeze Battle Timer aman** (event & spawn jendral tetap normal), *One-Hit Kill*, *Lock K.O. 9999*, dan Save Editor 96 perwira dengan hitung ulang checksum otomatis.
- **Arsitektur Anti-Freeze & Frosted-Glass UI:** 26 command Tauri v2 asinkron (`spawn_blocking`), 0 *Not Responding*, hero tajam Guo Jia, dan ikon PE multi-resolusi (7/7 frame 16-256px).

---

## Verifikasi Integritas (SHA-256)

Unduh `Warriors-Orochi-Z-Super-Launcher-v1.0.0-win64.zip` dan `SHA256SUMS.txt` lalu cocokkan hash berikut:

| Berkas | Ukuran | SHA-256 |
| :--- | :---: | :--- |
| `Warriors-Orochi-Z-Super-Launcher-v1.0.0-win64.zip` | `186.61 MB` (`195,670,517 B`) | `b76573dbdff025a2c8abb8ac75613a2793dfc5a10d4ef4252d4376ce286bc447` |
| `woz-launcher.exe` | `3.60 MB` (`3,775,488 B`) | `24fb981093bb73c9f1d1affc36f1f6ad9213ae6330882490c4ad9b5672d81d4b` |
| `lang-packs/patches/hires.wozpatch` | `20.68 MB` | `69f154e1c14b690a2e871c4c90bd99f0efdf45585832c7300d0f3155fe664118` |

---

## Kebutuhan Berkas (Tidak Disertakan dalam Paket)

Pengguna wajib menyediakan sendiri:
1. Instalasi asli **Musou Orochi Z (PC JP v1.00)** (`OROCHI_Z.exe`, `LINKDATA1/2`, `Voice.bin`).
2. **3 berkas ISO legal:** *Warriors Orochi* (X360 USA), *Warriors Orochi 2* (X360 USA), dan *Warriors Orochi 2* (PSP USA).
3. **2 alat dekripsi:** `xextool.exe` dan `pspdecrypt.exe`.

---

## Panduan Cepat

1. Ekstrak `Warriors-Orochi-Z-Super-Launcher-v1.0.0-win64.zip` ke folder lokal (disarankan di sebelah folder `Musou Orochi Z`).
2. Jalankan `woz-launcher.exe` -> tab **Setup** -> pilih folder game, 3 ISO, dan 2 decryptor -> klik **Instal / Instal Ulang**.
3. Buka tab **Bahasa** -> klik **Terapkan Bahasa Indonesia** *(gunakan **Paksa Pulihkan English Original** sekali jika status sebelumnya Tidak Dikenali)*.
4. Atur Display / Controller bila diperlukan -> klik **MAIN SEKARANG**.

---

## Lisensi & Atribusi

- **`woz-launcher.exe` & Lokalisasi Bahasa Indonesia:** Hak cipta (c) 2026 **Timotius** (`LICENSE`).
- **Runtime `engine/` (`wozmod 0.3.1`):** **GNU General Public License v3.0 (GPL-3.0)** (`engine/LICENSE`, `engine/licenses/`, `THIRD_PARTY_LICENSES.md`).
- *Warriors Orochi Z / Musou Orochi Z* adalah hak cipta **KOEI TECMO GAMES CO., LTD. / Omega Force**. Proyek ini tidak berafiliasi dengan pemegang hak cipta resmi.
