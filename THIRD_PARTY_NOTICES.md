# Third-party notices

TuxCheck's own code is proprietary (see `LICENSE`). The AppImage also contains the third-party
components below. Each stays under its own license; the full texts are in the `licenses/` folder
(inside the AppImage: `usr/licenses/`).

| Component | Used for | License | Text |
|---|---|---|---|
| Exiled Exchange 2 data and search logic (c) 2020 Alexander Drozdov | `data/stats_map.json`, `data/bases.json`, filter rules | MIT | `licenses/Exiled-Exchange-2-MIT.txt` |
| Python 3.12 (python-build-standalone build) | runtime | PSF License 2.0 | `licenses/Python-PSF-2.0.txt` |
| OpenSSL 3 (in Python) | HTTPS | Apache-2.0 | `licenses/OpenSSL-Apache-2.0.txt` |
| libffi, expat, ncurses (in Python) | Python internals | MIT / MIT-X11 | `licenses/libffi-MIT.txt`, `expat-MIT.txt`, `ncurses-MIT.txt` |
| zlib, bzip2, xz/liblzma, SQLite (in Python) | compression, Python internals | zlib / bzip2 / 0BSD + public domain / public domain | `licenses/zlib.txt`, `bzip2.txt`, `xz.txt` |
| mpdecimal, libedit, libuuid (in Python) | Python internals | BSD-2-Clause / BSD-3-Clause / BSD-3-Clause | `licenses/mpdecimal-BSD-2-Clause.txt`, `libedit-BSD-3-Clause.txt`, `libuuid-BSD-3-Clause.txt` |
| Pillow 13 and its bundled libraries (FreeType under the FreeType License, libjpeg-turbo, libpng, libtiff, libwebp, lcms2, OpenJPEG, HarfBuzz, Brotli, libavif, dav1d, AOM, zstd, xz, libxcb, libXau) | drawing the popup | MIT-CMU (Pillow) and each library's own permissive license | `licenses/Pillow-and-bundled-libraries.txt` |
| jeepney 0.9 | D-Bus (KDE portals, tray) | MIT | `licenses/jeepney-MIT.txt` |
| AppImage type2 runtime | starting the AppImage | MIT | `licenses/AppImage-runtime-MIT.txt` |
| libfuse (static, inside the AppImage runtime) | mounting the AppImage | LGPL-2.1 | `licenses/libfuse-LGPL-2.1.txt` |
| squashfuse (inside the AppImage runtime) | reading the AppImage | BSD-2-Clause | `licenses/squashfuse-BSD-2-Clause.txt` |
| Tux penguin by Larry Ewing (lewing@isc.tamu.edu), created with The GIMP | app icon | free use with credit | (credit above) |

The AppImage runtime is an unmodified, separate program from <https://github.com/AppImage/type2-runtime>,
and the libfuse source is at <https://github.com/libfuse/libfuse>. You may replace the runtime: extract
the AppImage with `--appimage-extract` and repackage it with any AppImage runtime.

Item icons are loaded from Grinding Gear Games' servers at run time and are not part of TuxCheck.
