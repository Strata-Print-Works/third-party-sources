# Strata Third-Party Corresponding Source Mirror

This repository hosts Strata Print Works' corresponding source code archives for third-party copyleft executables and runtime libraries bundled unmodified with Strata Server Linux packages.

Strata Server invokes bundled slicers strictly as separate command-line processes over files on disk.

## Release `linux-slicers-2026-12`

All archives are published as release assets on [`linux-slicers-2026-12`](https://github.com/Strata-Print-Works/third-party-sources/releases/tag/linux-slicers-2026-12) and verified by [`SHA256SUMS.txt`](SHA256SUMS.txt).

| Component | Version | License | Upstream Origin | Direct Download |
| --- | --- | --- | --- | --- |
| **OrcaSlicer** | `2.4.2` | AGPL-3.0 | `OrcaSlicer/OrcaSlicer` tag `v2.4.2` (official Linux AppImage, unpacked unmodified) | [`OrcaSlicer-v2.4.2.tar.gz`](https://github.com/Strata-Print-Works/third-party-sources/releases/download/linux-slicers-2026-12/OrcaSlicer-v2.4.2.tar.gz) |
| **PrusaSlicer** | `2.9.6` | AGPL-3.0 | `prusa3d/PrusaSlicer` tag `version_2.9.6` / Flathub `com.prusa3d.PrusaSlicer` commit `bf3534e4ffc6` (binary bundled unmodified, invoked via bundled dynamic loader) | [`PrusaSlicer-version_2.9.6.tar.gz`](https://github.com/Strata-Print-Works/third-party-sources/releases/download/linux-slicers-2026-12/PrusaSlicer-version_2.9.6.tar.gz) |
| **PrusaSlicer Flathub recipe & patches** | `2.9.6` | AGPL-3.0 / Flathub | `flathub/com.prusa3d.PrusaSlicer` + exact extracted `manifest.json` | [`flathub-com.prusa3d.PrusaSlicer-2.9.6.tar.gz`](https://github.com/Strata-Print-Works/third-party-sources/releases/download/linux-slicers-2026-12/flathub-com.prusa3d.PrusaSlicer-2.9.6.tar.gz), [`prusa-slicer-2.9.6-flathub-manifest.json`](https://github.com/Strata-Print-Works/third-party-sources/releases/download/linux-slicers-2026-12/prusa-slicer-2.9.6-flathub-manifest.json) |
| **GNU C Library (`glibc`)** | `2.42` | LGPL-2.1+ | GNU `glibc-2.42` (matches `libc.so.6`, `libm.so.6`, `ld-linux-x86-64.so.2` extracted from `org.gnome.Platform/x86_64/50` commit `ac43a2a40ddb`) | [`glibc-2.42.tar.xz`](https://github.com/Strata-Print-Works/third-party-sources/releases/download/linux-slicers-2026-12/glibc-2.42.tar.xz) |

## Verification

```sh
shasum -a 256 -c SHA256SUMS.txt
```
