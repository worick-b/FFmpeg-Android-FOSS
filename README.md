### `~Should I Stay or Should I Go — FOSS`

## Features

| Category | Details |
| :--- | :--- |
| **Offline & Ready** | **GPL** (`--enable-gpl`) with no proprietary blobs or network protocols (`--disable-network`).<br>Static libs `libffmpeg.so` and `libffprobe.so` |
| **Audio** | Enabled `libopus` (Opus), and `libmp3lame` (MP3) |
| **Video** | Enabled `libx264` (H.264 / AVC — with assembly/NEON enabled for `arm64-v8a`) and `libvpx` (VP8 and VP9 / WebM) |
| **Image** | Enabled `libwebp` (WEBP) |
| **It's** | `A personal project, don't expect a dev master blaster (12" Version)`. |

## License

| Component | License | Details |
| :--- | :--- | :--- |
| **FFmpeg & FFprobe Binaries** | **GNU General Public License v2.0+ (GPLv2+)** | Compiled with `--enable-gpl` and `libx264`, following the upstream [FFmpeg](https://ffmpeg.org) license terms. |
| **Bundled Libraries** | **Permissive & LGPL Licenses** | Includes `libopus` and `libvpx` (`BSD-3-Clause`), and `libmp3lame` (`LGPLv2+`). |
