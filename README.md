# Lafz

Video captions on your own Windows computer: Hindi, Hinglish, Punjabi, Punjabi-English and English.

## Install

1. Open the [latest release](https://github.com/sudospade/lafz-releases/releases/latest) and download `Lafz-Setup-<version>.exe` (about 300 MB).
2. Run it. If Windows shows "Windows protected your PC", choose **More info**, then **Run anyway** (the setup file is not code-signed).
3. On a computer with an NVIDIA RTX or GTX 16 series card (or newer), the setup asks whether to use it, and then downloads `Lafz-GPU-<version>.exe` (about 1.8 GB) by itself.
4. The first time you generate captions, the speech model is downloaded (up to about 1.5 GB).
5. Speaker and sound captions (Caption with Intention) need one more download of about 217 MB the first time.

Needs Windows 10 or 11 (64-bit), about 5 GB of free space (8 GB with a graphics card) and Microsoft Edge WebView2, which is part of Windows 11. An NVIDIA graphics card makes it much faster.

Installed copies offer new versions inside the app. The other files in a release (`latest.json`, `latest.sig`, `lafz-app-*.zip`) are those updates; you do not need to download them. `clap_listener.torchscript` (in release v1.0.4) is a listening model the app downloads by itself; its licence note is beside it.

## Licences

Lafz includes FFmpeg (GNU GPL version 3, source at https://ffmpeg.org/download.html), PyTorch, openai-whisper and other software. The full list is in the `licenses` folder of the installed program.
