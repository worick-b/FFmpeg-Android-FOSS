#### `~Should I Stay or Should I Go`

## ✨ Features

| Feature | The good stuff |
| :--- | :--- |
| **Offline & FOSS** | Straight-up LGPL, zero phone-home. Plays hard to get, stays totally offline. |
| **Architectures** | For Android 9+, `arm64-v8a` and `armeabi-v7a`, dressed to impress with 16 KB page alignment `Android 15+`). |
| **Audio Codecs** | `libopus` (Opus) and `libmp3lame` 4.1 (MP3) in `SDK`; just `libopus` keeping it minimal in `AudioOnly`. |
| **Video Codecs** | `libvpx` (VP8 / VP9) plus hardware MediaCodec encoders in `SDK` — smooth, fast, zero drama. |
| **SDK Profiles** | FFmpeg 8.1 shared libs (`include` + `lib/*.so`, no CLI bloat) in three moods: `SDK` (the full package), `AudioOnly` (`abuffer`, `abuffersink`, `atempo`), and `MuxDemux` (`file`, `matroska`/`mov`/`mp4`, `h264`/`hevc`/`opus` parsers, bitstream filters), plus `sha256sums` so you know it's legit. |
| **It's** | `A personal project, don't expect a dev master blaster (12" Version)`. |

## ⚖️ License

| Component | License | Notes |
| :--- | :--- | :--- |
| **FFmpeg 8.1** | **GNU LGPLv2.1+** | Built with `--disable-gpl`, `--enable-shared`, and `--disable-programs`, playing by upstream [FFmpeg](https://ffmpeg.org) rules. |
| **Bundled Libraries** | **BSD-3-Clause / LGPLv2+** | `libopus` and `libvpx` (`BSD-3-Clause`), plus `libmp3lame` (`LGPLv2+`), statically tucked right into the `.so` files. |
