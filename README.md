#### `~Should I Stay or Should I Go — FOSS`

| Worick B. — FFmpeg 8.1 Android (FOSS) |
| :--- |
| Precompiled, static `libffmpeg.so` and `libffprobe.so` binaries for Android with `libx264`, `libvpx`, `libopus`, `libmp3lame`, and `libwebp` enabled. |

## ✨ Features

| Feature | What it does |
| :--- | :--- |
| **Offline & FOSS** | Self-contained GPL binaries (`--enable-gpl`) with no proprietary blobs and networking disabled (`--disable-network`). |
| **Audio Codecs** | `libopus` (Opus) and `libmp3lame` (MP3). |
| **Video Codecs** | `libx264` (H.264 / AVC with NEON assembly for `arm64-v8a`) and `libvpx` (VP8 / VP9 / WebM). |
| **Image Codec** | `libwebp` (WebP). |
| **Disclaimer** | `A personal project, don't expect a dev master blaster (12" Version)`. |

## ⚖️ License

| Component | License | Notes |
| :--- | :--- | :--- |
| **FFmpeg & FFprobe** | **GNU GPLv2+** | Built with `--enable-gpl` and `libx264`, following upstream [FFmpeg](https://ffmpeg.org) terms. |
| **Bundled Libraries** | **BSD-3-Clause / LGPLv2+** | `libopus`, `libvpx`, and `libwebp` (`BSD-3-Clause`); `libmp3lame` (`LGPLv2+`). |
