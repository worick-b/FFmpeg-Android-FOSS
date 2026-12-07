### `~Should I Stay or Should I Go — FOSS`

## Features

| Category | Details |
| :--- | :--- |
| **Offline & Ready-to-Package** | Compiled under **GPL** (`--enable-gpl`) with no proprietary blobs or network protocols (`--disable-network`). Static binaries packaged as `libffmpeg.so` and `libffprobe.so` (`arm64-v8a` and `armeabi-v7a`, API 28+). |
| **Audio** | Native FFmpeg **AAC** encoder (`aac`), `libopus` (Opus), and `libmp3lame` (MP3). |
| **Video** | `libx264` (H.264 / AVC — with assembly/NEON enabled for `arm64-v8a`) and `libvpx` (VP8 and VP9 / WebM). |
| **Native Filters and Formats** | Native decoding for H.265 (HEVC), AV1, AVIF, WebP, MKV, MP4, AVI, OGV, FLAC, WAV, OGG, and WMA. Native video and audio filters (`scale`, `aresample`, `crop`, `fps`, etc.). |
| **It's** | `A personal project, don't expect a dev master blaster (12" Version)`. |

## License

| Component | License | Details |
| :--- | :--- | :--- |
| **FFmpeg & FFprobe Binaries** | **GNU General Public License v2.0+ (GPLv2+)** | Compiled with `--enable-gpl` and `libx264`, following the upstream [FFmpeg](https://ffmpeg.org) license terms. |
| **Bundled Libraries** | **Permissive & LGPL Licenses** | Includes `libopus` and `libvpx` (`BSD-3-Clause`), and `libmp3lame` (`LGPLv2+`). |
