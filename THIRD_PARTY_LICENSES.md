# Third-Party Licenses & Notices

**Warriors Orochi Z Native PC Super Launcher (`woz-launcher` v1.0.0)** dikembangkan sebagai proyek komunitas tidak resmi oleh **Timotius**. Dokumen ini merinci seluruh komponen pihak ketiga beserta lisensi aslinya.

---

## 1. Bundled Core Engine (`engine/`)

Paket rilis portabel menyertakan runtime inti **wozmod 0.3.1** di dalam subfolder `engine/` agar pengguna tidak perlu mengunduh `wozmod` secara terpisah.

- **wozmod 0.3.1**
  - **Lisensi:** **GNU General Public License v3.0 (GPL-3.0)**
  - **Teks Lisensi Penuh:** Tersedia di `engine/LICENSE` dalam paket rilis portabel.
  - **Catatan & Atribusi Pustaka Runtime (`engine/licenses/`):**
    - **FFmpeg 8.1.3** (`ffmpeg-LGPL-2.1.txt`, `FFMPEG-NOTICE.txt`): LGPL-2.1
    - **libsoxr** (`libsoxr-LGPL-2.1.txt`, `libsoxr-LICENCE.txt`): LGPL-2.1
    - **libvorbis & libogg** (`libvorbis-COPYING.txt`, `libogg-COPYING.txt`): BSD-style Xiph.Org license
    - **ONNX Runtime** (`ONNXRUNTIME-LICENSE.txt`, `ONNXRUNTIME-ThirdPartyNotices.txt`): MIT License
    - **BS-RoFormer / Vocal Separator** (`BS-ROFORMER-LICENSE.txt`, `SEPARATOR-NOTICE.txt`)
    - **PocketSphinx** (`POCKETSPHINX-NOTICE.txt`)
    - **Python 3.14 Runtime & MSVC Runtime** (`PYTHON-RUNTIME-NOTICE.txt`, `MSVC-RUNTIME-LICENSE.txt`)
    - **wozmod_native Rust module & crates** (`RUST-CRATES-NOTICE.txt`)

Komponen di dalam `engine/` tetap tunduk pada lisensi GPL-3.0 dan pemberitahuan masing-masing di atas, terpisah dari lisensi `woz-launcher` di berkas `LICENSE`.

---

## 2. Launcher Application Stack

- **Tauri v2** (framework aplikasi desktop): Apache-2.0 / MIT
- **Rust & Crates** (`serde`, `serde_json`, `flate2`, `windows-sys`): Apache-2.0 / MIT
- **React 18 / TypeScript / Tailwind CSS v4**: MIT
- **Lenis** (`darkroomengineering/lenis`, smooth scroll engine): MIT
- **Lucide Icons**: ISC

---

## 3. Non-Affiliation & Trademark Disclaimer

*Warriors Orochi Z* / *Musou Orochi Z* serta seluruh merek dagang, karakter, dan aset game aslinya adalah hak milik **KOEI TECMO GAMES CO., LTD.** dan **Omega Force**.

Peluncur ini dan paket lokalisasi Bahasa Indonesia merupakan proyek penggemar independen oleh **Timotius**, dan **tidak berafiliasi dengan, didukung oleh, maupun disponsori oleh KOEI TECMO GAMES CO., LTD. atau Omega Force**. Tidak ada berkas game komersial, ISO konsol, atau alat dekripsi yang disertakan dalam repositori maupun paket rilis ini.
