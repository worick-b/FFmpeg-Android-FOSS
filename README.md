#### `~Should I Stay or Should I Go`

## ✨ Features

| Feature | What's inside |
| :--- | :--- |
| **Offline & FOSS** | Pure LGPL and no networking. |
| **Architectures** | API 28+ `arm64-v8a` and `armeabi-v7a`, suporte Android 15+. |
| **Audio Codecs** | `libopus` (Opus) and `libmp3lame` 4.1 (MP3) in `SDK`; just `libopus` in `AudioOnly`. |
| **Video Codecs** | `libvpx` (VP8 / VP9) and MediaCodec encoders in `SDK`. |
| **SDK Profiles** | FFmpeg shared libs (`include` + `lib/*.so`, no CLI tools) split into `SDK`, `AudioOnly` (`abuffer`, `abuffersink`, `atempo`), and `MuxDemux` (`file`, `matroska`/`mov`/`mp4`, `h264`/`hevc`/`opus` parsers, bitstream filters), with `sha256sums` included. |
| **It's** | `A personal project, don't expect a dev master blaster (12" Version)`. |

## ⚖️ License

| Component | License | Notes |
| :--- | :--- | :--- |
| **FFmpeg 8.1** | **GNU LGPLv2.1+** | Built with `--disable-gpl`, `--enable-shared`, and `--disable-programs`, per upstream [FFmpeg](https://ffmpeg.org) terms. |
| **Bundled Libraries** | **BSD-3-Clause / LGPLv2+** | `libopus` and `libvpx` (`BSD-3-Clause`), plus `libmp3lame` (`LGPLv2+`), statically linked into the `.so` files. |
