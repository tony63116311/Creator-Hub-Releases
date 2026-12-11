# Third-party components

## FFmpeg and ffprobe

LinkCut and Clipko include the separate FFmpeg 9.0 essentials Windows executables from Gyan.dev. These binaries are distributed under GPL version 3 or later. This release provides the matching FFmpeg source snapshot and a copy of the license from the original distribution.

- [FFmpeg source snapshot](https://github.com/tony63116311/Creator-Hub-Releases/releases/download/v0.3.0/ffmpeg-9.0-corresponding-source.tar.gz) at upstream commit `d32b387f2b0a484599d4587d651891f0c63c4238`.
- [GPL license](https://github.com/tony63116311/Creator-Hub-Releases/releases/download/v0.3.0/FFmpeg-COPYING.txt).
- [Original Windows distribution](https://github.com/GyanD/codexffmpeg/releases/tag/9.0) and [components with upstream project links](https://www.gyan.dev/ffmpeg/builds/#libraries).

The Windows binaries were matched byte-for-byte to the upstream Windows archive. SHA-256 for FFmpeg is `227af0691433b703ffc5725e47f7d06eefc34b4a72e7870e73d30e2cda483ecf`. SHA-256 for ffprobe is `901f0efe4793cbb0f017101e3427f816e8fbf9a407bd585f49df30f4325cfd88`. The complete build configuration remains available from each executable's `-version` output.

## Clipko image decoders

Clipko uses libheif 1.23.6 for HEIC and HEIF images. Its HEVC decoder uses libde265 1.1.3 with a small change that preserves the colour information stored in the image. The uncompressed HEIF decoder includes zlib 1.3.2 and Brotli 1.2.1. LibRaw 0.22.2 reads camera RAW images. [libheif source](https://github.com/strukturag/libheif/releases/download/v1.23.6/libheif-1.23.6.tar.gz), [libde265 source](https://github.com/strukturag/libde265/archive/refs/tags/v1.1.3.tar.gz), [zlib source](https://zlib.net/fossils/zlib-1.3.2.tar.gz), [Brotli source](https://github.com/google/brotli/archive/refs/tags/v1.2.1.tar.gz), [LibRaw source](https://www.libraw.org/data/LibRaw-0.22.2.tar.gz).

The downloadable archive includes the libde265 source patch, license texts for the image decoders and their dependencies, Node.js and yt-dlp notices, the egui and ICC notices, and FFmpeg's reported build configuration. [Download Clipko third-party notices](https://github.com/tony63116311/Creator-Hub-Releases/releases/download/v0.3.0/clipko-third-party-notices.zip).

## Other runtimes

- Electron tools carry Electron's license and Chromium third-party notices in their portable runtime.
- Pixel Peep uses the installed Microsoft Edge WebView2 Runtime with the [Microsoft WebView2 .NET SDK](https://www.nuget.org/packages/Microsoft.Web.WebView2).
- yt-dlp and Node.js are independently distributed command-line tools. [yt-dlp](https://github.com/yt-dlp/yt-dlp#license) and [Node.js](https://github.com/nodejs/node/blob/main/LICENSE) provide their notices and source.
- Pixel Peep tutorial footage uses [Earth Views from the International Space Station](https://images.nasa.gov/details/Earth%20Views%20from%20the%20International%20Space%20Station), courtesy of NASA.

## Clipko 0.2.0 document and model previews

Clipko includes LibreOffice 26.8.3 for document previews and Blender 5.3.0 for model previews. Their license texts and notices are included with the respective runtimes. The Blender MAX reader comes from io_scene_max at commit 6030f28430de432cf34354fc62c189d64e271e99.

- [LibreOffice source releases](https://download.documentfoundation.org/libreoffice/src/26.8.3/)
- [Blender 5.3.0 source](https://projects.blender.org/blender/blender/src/tag/v5.3.0)
- [MAX reader source and license](https://github.com/nrgsille76/io_scene_max/tree/6030f28430de432cf34354fc62c189d64e271e99)
