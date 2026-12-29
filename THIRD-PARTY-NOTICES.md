# Third-party notices

## Lumen

The video editor copies `src/video/encoders.ts` and `src/video/codec-strings.ts` from Lumen follows its project model and edit rules in `src/video/model.ts`, and copies its filmstrip, waveform and snapping code into `src/video/strips.ts`.
Source: https://github.com/Mas-inx/lumen-ai-video-editor

MIT License

Copyright (c) 2026 Mas-Inx

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## Google MediaPipe

`vendor/mediapipe/` holds Google's MediaPipe Tasks Vision 1.5.0 and three of its models: the selfie segmenter, the face landmarker and BlazeFace. The video editor uses them on this computer, to cut a person out of a video and to keep the person who talks in the frame of a short. Apache License 2.0, Copyright The MediaPipe Authors. The [licence](vendor/mediapipe/LICENSE) and [notices](vendor/mediapipe/NOTICE) are beside the files. `vision_bundle.mjs` was changed: it no longer sends usage counts to Google. [What was changed](vendor/mediapipe/README.md).

## HyperFrames

The ideas of the forty ready-made graphics in `src/video/graphics/` come from the catalogue of HyperFrames (https://github.com/heygen-com/hyperframes, Apache License 2.0). Each was drawn anew for NexZeus. No code, picture or font of HyperFrames is part of it.

## WeftCut

`src/video/strips.ts` copies WeftCut's safe-area geometry (`apps/desktop/src/renderer/preview/safeAreaGeometry.ts`).
`src/video/model.ts` takes the numbers of its ready-made movement shapes (`curves`) from WeftCut's preset table (`apps/desktop/src/shared/easing.ts`).
Source: https://github.com/WeftCut/WeftCut

MIT License

Copyright (c) 2026 UncleChair

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## mediabunny

Used unchanged as a package for reading and writing video files. Licence: MPL-2.0. Source: https://github.com/Vanilagy/mediabunny

## FFmpeg

This software uses FFmpeg (https://ffmpeg.org), run unchanged as a separate program from the `ffmpeg` folder beside NexZeus. NexZeus is not linked to it, and works without it: the extra video formats then do not show. FFmpeg is a trademark of Fabrice Bellard, originator of the FFmpeg project.

- Licence: GNU Lesser General Public License, version 3 (this build was configured with `--enable-version3` and without any GPL part). The text is `ffmpeg/LICENSE.txt`, shipped beside the programs.
- Build: `ffmpeg-n9.1-latest-win64-lgpl-shared-9.1`, version `n9.1-55-g7b14643730-20261221`, from https://github.com/BtbN/FFmpeg-Builds
- Source of FFmpeg: https://github.com/FFmpeg/FFmpeg at commit 7b14643730. The build scripts and the list of libraries built into it, each with its own source and licence: https://github.com/BtbN/FFmpeg-Builds
- You may replace the files with your own build. NexZeus runs only the files whose digests are in `src-tauri/src/movie.rs`, so a changed build needs those digests changed and NexZeus built again.

## lopdf, image and ort

Used unchanged as packages in the Toolbox. `lopdf` 0.48.0 reads and writes PDFs (MIT, https://github.com/J-F-Liu/lopdf). `image` 0.25.10 reads and writes JPG, PNG and WebP pictures (MIT or Apache-2.0, https://github.com/image-rs/image). `ort` 2.0.0-rc.15 runs picture models (MIT or Apache-2.0, https://github.com/pykeio/ort).

## ONNX Runtime

Microsoft's ONNX Runtime 1.31 is built into NexZeus through `ort`, which fetches the ready-built library when NexZeus is built. Licence: MIT. Source: https://github.com/microsoft/onnxruntime

## BiRefNet and ViTMatte

The picture models of Remove background are not part of NexZeus. A person downloads them from the release page of rembg (https://github.com/danielgatis/rembg, MIT), or NexZeus uses the copies rembg already keeps on the PC. BiRefNet (https://github.com/ZhengPeng7/BiRefNet): MIT. ViTMatte (https://github.com/hustvl/ViTMatte): MIT. The sums of Remove background follow rembg and PyMatting (https://github.com/pymatting/pymatting, MIT), written anew.

## Dockview

Used unchanged as a package (`dockview` 8.11.1) for the video editor's panels that resize and move. Its stylesheet is bundled into the app script. Licence: MIT. Source: https://github.com/mathuo/dockview

## Story Skills, ink and Yarn Spinner

Ideas only, in `src/video/story.ts` and `src/video/quick.ts`. No program or file of theirs is part of NexZeus.

- Story Skills, https://github.com/danjdewhurst/story-skills: the craft of a short picture story, taken from its guides and written anew. MIT License, Copyright (c) 2026 Daniel Dewhurst.
- ink, https://github.com/inkle/ink: choices that come back together, and words that change each time. MIT License, Copyright (c) 2025 inkle Ltd.
- Yarn Spinner, https://github.com/YarnSpinnerTool/YarnSpinner: offering the best of what was seen least. The MIT License, Copyright (c) Yarn Spinner Pty. Ltd., Secret Lab Pty. Ltd., and Yarn Spinner contributors.

## What the setup and NexZeus bring to a new PC

The one-click setup is made with [NSIS](https://nsis.sourceforge.io) (zlib licence). It holds NexZeus, the FFmpeg helper named above, and four files of the Microsoft Visual C++ runtime (msvcp140, msvcp140_1, vcruntime140, vcruntime140_1), which Microsoft allows to be placed beside a program.

The following is not part of NexZeus or its setup. NexZeus fetches it on the user's PC from the place where its makers give it out, checks every byte and runs it as a separate program. The addresses are in `src-tauri/src/storage/ai/helper/parts.rs`.

| What | From | Licence |
|---|---|---|
| Ollama | github.com/ollama/ollama | MIT |
| Qwen 3.5, 4B | registry.ollama.ai | Apache 2.0, its text comes with the model |
| Python 3.11 | nuget.org, by the Python Software Foundation | PSF |
| faster-whisper, CTranslate2, ONNX Runtime | pypi.org | MIT |
| faster-whisper-medium, a conversion of OpenAI Whisper | huggingface.co/Systran | MIT |
| PyAV, with FFmpeg and x264 and x265 inside | pypi.org | BSD, and GPL for the parts inside |
| NumPy, Pillow, Tokenizers, tqdm | pypi.org | BSD, MIT-CMU, Apache 2.0, MPL 2.0 and MIT |
| Microsoft Visual C++ runtime | pypi.org, msvc-runtime | Microsoft |
| yt-dlp | github.com/yt-dlp/yt-dlp | Unlicense, with GPL parts in the Windows program |
| Deno | github.com/denoland/deno | MIT |
