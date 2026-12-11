#### `~Should I Stay or Should I Go — FOSS`

| Worick B. — FFmpeg 8.1 Android (FOSS) |
| :--- |
| Precompiled, static `libffmpeg.so` and `libffprobe.so` binaries (plus static SDK archives) for Android with `libx264`, `libvpx`, `libopus`, and `libmp3lame` enabled. |

## ✨ Features

| Feature | What it does |
| :--- | :--- |
| **Offline & FOSS** | Self-contained GPL binaries (`--enable-gpl`) with no proprietary blobs and networking disabled (`--disable-network`). |
| **Architectures** | Built for `arm64-v8a` (API 28+, with NEON assembly) and `armeabi-v7a` (API 28+), with 16 KB page-size alignment. |
| **Audio Codecs** | `libopus` (Opus) and `libmp3lame` (MP3). |
| **Video Codecs** | `libx264` (H.264 / AVC) and `libvpx` (VP8 / VP9 / WebM). |
| **Artifacts & SDK** | Includes both ready-to-use `libffmpeg.so` / `libffprobe.so` binaries and static SDK packages (`include` headers + `.a` libraries), verified with SHA256 checksums and GitHub Attestations. |
| **Disclaimer** | `A personal project, don't expect a dev master blaster (12" Version)`. |

## ⚖️ License

| Component | License | Notes |
| :--- | :--- | :--- |
| **FFmpeg & FFprobe** | **GNU GPLv2+** | Built with `--enable-gpl` and `libx264`, following upstream [FFmpeg](https://ffmpeg.org) terms. |
| **Bundled Libraries** | **BSD-3-Clause / LGPLv2+** | `libopus` and `libvpx` (`BSD-3-Clause`); `libmp3lame` (`LGPLv2+`). |
