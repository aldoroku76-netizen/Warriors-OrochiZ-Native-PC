# Third-Party Licenses and Upstream Attribution

This document lists upstream credits, third-party components, and open-source
licenses bundled with **Warriors Orochi Z Super Launcher (`v1.0.0`)**.

---

## Credits and Upstream Attribution

### WOZMOD v0.3.1 (Integrated Core Setup and Runtime Engine)

- **Author:** Defiance4331
- **Source Repository:** [https://github.com/Defiance4331/wozmod](https://github.com/Defiance4331/wozmod)
- **License:** GNU General Public License v3.0 (GPL-3.0)
- **Location in Release Archive:** `engine/`
- **Full License Texts:** `engine/LICENSE` and `engine/licenses/`
- **Role:** Core setup pipeline, XDVDFS/ISO9660 disc extraction, English asset
  conversion, and `d3d9.dll` runtime engine used by the built-in 4-step Game
  Setup wizard inside this launcher.

WOZMOD v0.3.1 is distributed as an intact, unmodified runtime component under
the terms of the GNU General Public License v3.0. Users do not need to download
WOZMOD separately when using the portable Super Launcher archive. Source code
for WOZMOD is available directly from the upstream repository linked above.

---

## Bundled Runtime Libraries (`engine/licenses/`)

The following notice and license files are preserved inside `engine/licenses/`
in every portable release archive:

| Component | License | Notice File in Release |
| :--- | :--- | :--- |
| WOZMOD v0.3.1 | GPL-3.0 | `engine/LICENSE` |
| FFmpeg | LGPL-2.1 | `engine/licenses/ffmpeg-LGPL-2.1.txt`, `FFMPEG-NOTICE.txt` |
| libsoxr | LGPL-2.1 | `engine/licenses/libsoxr-LGPL-2.1.txt`, `libsoxr-LICENCE.txt` |
| libvorbis | BSD-style | `engine/licenses/libvorbis-COPYING.txt` |
| libogg | BSD-style | `engine/licenses/libogg-COPYING.txt` |
| ONNX Runtime | MIT | `engine/licenses/ONNXRUNTIME-LICENSE.txt`, `ONNXRUNTIME-ThirdPartyNotices.txt` |
| BS-RoFormer | MIT | `engine/licenses/BS-ROFORMER-LICENSE.txt` |
| PocketSphinx | BSD-style | `engine/licenses/POCKETSPHINX-NOTICE.txt` |
| Python Runtime (3.14) | PSF License | `engine/licenses/PYTHON-RUNTIME-NOTICE.txt` |
| MSVC Runtime | Microsoft Redistributable | `engine/licenses/MSVC-RUNTIME-LICENSE.txt` |
| Audio Separator | MIT | `engine/licenses/SEPARATOR-NOTICE.txt` |
| Rust Crates (engine) | Apache-2.0 / MIT (per crate) | `engine/licenses/RUST-CRATES-NOTICE.txt` |

---

## Launcher Application Stack (`woz-launcher.exe`)

| Library / Framework | Version | License |
| :--- | :--- | :--- |
| Tauri v2 (`tauri`, `@tauri-apps/api`) | 2.x | Apache-2.0 / MIT |
| React & React DOM | 19.1.0 | MIT |
| Tailwind CSS | 4.1.4 | MIT |
| Lenis (`lenis`) | 1.3.4 | MIT |
| Lucide React (`lucide-react`) | 0.511.0 | ISC |
| TypeScript | 5.8.3 | Apache-2.0 |
| Vite | 6.3.2 | MIT |
| Rust `serde` / `serde_json` | 1.x | Apache-2.0 / MIT |
| Rust `flate2` | 1.x | Apache-2.0 / MIT |
| Rust `windows-sys` | 0.59 | Apache-2.0 / MIT |

---

## Non-Affiliation and Trademark Disclaimer

**Warriors Orochi Z Super Launcher** is an independent community project by
**Timotius** and is **not affiliated with, endorsed by, sponsored by, or
connected to KOEI TECMO GAMES CO., LTD. or Omega Force**.

*Musou Orochi Z*, *Warriors Orochi*, *Warriors Orochi 2*, and *Warriors Orochi
Z* are registered trademarks and copyrighted properties of **KOEI TECMO GAMES
CO., LTD.**. All game assets, characters, audio, and disc images must be
legally supplied by the end user. This repository and its release archives do
not contain any commercial game files, ISOs, `xextool.exe`, or `pspdecrypt.exe`.
