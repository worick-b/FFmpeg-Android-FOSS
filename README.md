#### `~Should I Stay or Should I Go`

> **FFmpeg 8.1 - Precompiled SDK.**

## ✨ Features

| Feature | What it does |
| :--- | :--- |
| **Offline & FOSS** | Self-contained GPL with no proprietary blobs and networking. |
| **Architectures** | API 28+ `arm64-v8a` and `armeabi-v7a` with NEON & 16 KB page-size alignment. |
| **Audio Codecs** | Enable `libopus` (Opus) and `libmp3lame` (MP3). |
| **Video Codecs** | Enable `libx264` (H.264 / AVC) and `libvpx` (VP8 / VP9 / WebM). |
| **SDK** | Includes SDK packages (`include` headers + `.a` libraries). |
| **It's** | `A personal project, don't expect a dev master blaster (12" Version)`. |

## ⚖️ License

| Component | License | Notes |
| :--- | :--- | :--- |
| **FFmpeg & FFprobe** | **GNU GPLv2+** | Built with `--enable-gpl` and `libx264`, following upstream [FFmpeg](https://ffmpeg.org) terms. |
| **Bundled Libraries** | **BSD-3-Clause / LGPLv2+** | `libopus` and `libvpx` (`BSD-3-Clause`); `libmp3lame` (`LGPLv2+`). |
