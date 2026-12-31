# Third-party notices

Nyarchive itself is proprietary software under the end-user licence agreement in [EULA.txt](EULA.txt). The open-source components built into the app, with their full licence texts, are listed in [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt). Both files are also installed next to `nyarchive.exe`.

## Programs Nyarchive downloads on request
Nyarchive does not ship these programs or AI models. When you click Install in Settings, it downloads them directly from their publishers' release pages, checks the SHA-256, and unpacks them into `%LOCALAPPDATA%\app.nyarchive.desktop\models`. FFmpeg, Real-ESRGAN and RIFE run as separate programs, and Nyarchive does not link against them. SAM 2.1 and LaMa run on your PC through the bundled ONNX Runtime; your pictures stay there.

| Download | Licence | Downloaded from |
|---|---|---|
| FFmpeg N-128227-g4811625b5f (development build of 2026-10-31), FFmpeg-Builds "gpl-shared" build | GPL-3.0 (includes x264, x265 and other GPL components) | https://github.com/FFmpeg-Builds/FFmpeg-Builds/releases/tag/autobuild-2026-10-31-12-59 (source: https://github.com/FFmpeg/FFmpeg/commit/4811625b5f and https://github.com/FFmpeg-Builds/FFmpeg-Builds) |
| Real-ESRGAN ncnn-vulkan 0.2.5.0 | BSD-3-Clause | https://github.com/xinntao/Real-ESRGAN/releases/tag/v0.2.5.0 |
| RIFE ncnn-vulkan 20221029 with the RIFE 4.6 model | MIT | https://github.com/nihui/rife-ncnn-vulkan/releases/tag/20221029 |
| SAM 2.1 Hiera Base+ ONNX weights | Apache-2.0 | https://huggingface.co/vietanhdev/segment-anything-2.1-onnx-models (pinned archive revision: `4559cec`) |
| LaMa (big-lama) ONNX weights | Apache-2.0 | https://huggingface.co/Carve/LaMa-ONNX (pinned revision: `c3c0c9e`) |

The FFmpeg licence text is kept with the download (`models\ffmpeg\LICENSE.txt`). You can also use an FFmpeg you installed yourself (for example `winget install Gyan.FFmpeg`). If you redistribute Nyarchive *together with* an FFmpeg build, you must comply with that build's licence: provide its licence text and the corresponding source or a written offer.

## Fonts
The interface bundles **M PLUS Rounded 1c** (© The M+ Project Authors) and **Nunito** (© The Nunito Project Authors), both under the SIL Open Font License 1.1, via the Fontsource packages. Text clips in the Editor use fonts installed on your system.

## Pictures
Background pictures you choose are copied into `%APPDATA%\app.nyarchive.desktop\backgrounds` for your own use as wallpaper. Pictures found through the image search belong to their creators; Nyarchive does not redistribute them.
