# UpScape 1.11

**Enlarge photos and reduce noise on Windows, macOS and Linux.** Compare three
results with the original before you save. UpScape works offline with the
included models and needs no Python installation.

## Download UpScape 1.11

| Platform | Installer |
| --- | --- |
| Windows 10/11 x64 | [Windows setup](https://github.com/WaveboSF/UpScape/releases/download/v1.11/UpScape-1.11-windows-x64-setup.exe) |
| macOS 14+ on Apple silicon | [Mac setup](https://github.com/WaveboSF/UpScape/releases/download/v1.11/UpScape-1.11-macOS-arm64-Setup.zip) |
| Linux x86-64 with glibc 2.43+ | [Linux setup](https://github.com/WaveboSF/UpScape/releases/download/v1.11/UpScape-1.11-linux-x86_64-Setup.run) |

[Installation and requirements](INSTALL.md) · [SHA-256 checksums](docs/SHA256SUMS-1.11.txt) · [Release notes](https://github.com/WaveboSF/UpScape/releases/tag/v1.11)

Windows requires the Microsoft Visual C++ Redistributable (x64), version
14.44.35211 or later. Each installer includes the OIDN3 libraries and models,
seven original weights for AI upscaling and six prepared model bundles.

## What is OIDN3?

[Intel Open Image Denoise 3 (OIDN 3)](https://github.com/RenderKit/oidn/tree/oidn3)
is an open-source library that uses trained neural networks to reduce image
noise. Intel originally developed it for ray-traced images. UpScape brings the
photo filter from [Ocellux 0.31AI](https://github.com/WaveboSF/Ocellux/releases/tag/v0.31AI)
to **Classical Mode**. The filter is based on KI Denoiser 0.1.

Thanks to **Intel** for Open Image Denoise 3 (alpha) and its trained models,
and to **ZDisket** for the [unofficial Vulkan port](https://github.com/ZDisket/oidn3-vulkan).
[Credits and licences](LICENSES/OIDN/)

### Try the denoiser

1. Open a photo in **Classical Mode**. All seven filters are visible in each
   comparison menu and under **2. Model**. Choose **OIDN3 denoiser**.
2. Set **Final factor** to **1×** to keep the original dimensions. At larger
   sizes UpScape reduces noise first, then enlarges the image with Lanczos.
3. For a side-by-side comparison, choose OIDN3 in all three panes. Set
   **Strength** to **50%**, **75%** and **100%** and leave **Blend** at
   **1.000**. Look at fine details in each result next to the original.

Each pane has its own **Strength** setting from 50% to 100% (default 100%).
The control under **2. Model** follows the selected pane. **Blend** adjusts the
result after scaling. Right-click a pane to save its result.

**Hardware for OIDN3** — The filter requires an NVIDIA RTX GPU with Vulkan on
Windows and Linux. On Apple silicon it uses the included MoltenVK library.
The other six classical filters work without OIDN3.

![UpScape 1.10 compares a parrot photo in four panes in Classical Mode](docs/images/upscape-1.10-linux.png)

*UpScape 1.10 on Linux compares Nearest, Lanczos2 and Mitchell-Netravali with the original in Classical Mode.*

## Works with Ocellux

In Ocellux, press **F3** or use **Image > Enlarge with UpScape (AI)...** to open the picture in UpScape.
The handoff starts with neutral Image Adjustments and preserves your saved settings. In UpScape, press
**F3** or use the image menu to send a picture back. An unsaved result is saved as a numbered copy beside
the original first. [Ocellux](https://github.com/WaveboSF/Ocellux)

## Format limits

UpScape opens WebP pictures. Saving as WebP is disabled in this build for patent and licence reasons.

## AI hardware and processing time

AI upscaling can run on the CPU when GPU acceleration is unavailable.
Large images, demanding models, Variants and Batch jobs can then take many
minutes or longer. Check **Info > System info** and the processing log to see
which hardware UpScape detected and which backend it used.

## Blend and Variants

**Blend** lets you mix the AI result with the original or a classical filter,
controlling how much of the processed image you keep. Compare the views and
adjust the share before saving.

**Variants** helps you compare model and blend choices for the same image.
It can require substantial processing time and memory. Without a usable GPU,
at least eight verified physical CPU cores are required and a warning is shown.

## Changes in 1.10

- **F9** saves a numbered copy using the next free name, such as `photo_001.png`.
  Batch and command-line automatic naming protect originals and other existing files.
- Open more image formats, including GIF, ICO, PNM, TGA, QOI and supported DDS files.
  Results that retain colour profiles preserve EXIF-tagged Adobe RGB through a compatible profile.
- File dialogs fall back to Pictures or your home folder when the remembered folder stops responding.
  The main window has **Save** and **Reset** buttons and function-key shortcuts.
- The macOS package is built natively on Apple silicon with Apple's tools and retains CPU and CoreML processing.

See the release notes for [1.10](docs/RELEASE_NOTES_1.10.md) and [1.09](docs/RELEASE_NOTES_1.09.md).

## Changes in 1.08 (since 1.01)

- Complete offline baseline and expanded library licence texts and model credits.
- Improved GPU handling, DirectML fixes, CPU thread limits that leave capacity
  for the OS/UI, and hardware prerequisites under **Info > System info**.
- Automatic Tile adapts GPU tiles to available memory and remembers successful sizes.
- Eight saved setups, S1-S8, and a clearer Batch workbench with thumbnails,
  selected files and reusable processing settings.
- Easier ROI selection, cropping and transparent cutouts; more flexible Save
  formats and filename templates.
- A larger watermark editor with installed fonts, size/position/rotation controls,
  color palettes and direct manipulation; improved window-state handling.
- Improved Image Adjustments with synchronized previews and a Color tune switch.
- Setup updates an existing installation.
- Exact output width and height with AR on/off, within 1–4× of the current
  image or crop; one optional pixel target for all Batch files.
- Batch previews for images up to 128 megapixels, with the current Classical,
  AI or Compare view preserved when opening and starting Batch.
- Save, Save as and Copy toolbar icons, with reliable loaded-image access.
- A smaller, more responsive factor slider and a separate System info window
  with readable tables that adapt to the window width.

See the [1.08 release notes](docs/RELEASE_NOTES_1.08.md).

## AI upscaling support

| Platform | CPU processing | Optional GPU processing |
|---|---|---|
| Windows x64 | Included | DirectML with a compatible DirectX 12 adapter and driver; NVIDIA, AMD or Intel |
| Linux x86-64 | Included | NVIDIA CUDA 13 with cuDNN 9; these optional system libraries are required for CUDA |
| macOS 14+, Apple silicon | Included | CoreML: the GPU and Neural Engine as macOS assigns them |

Linux AMD/Intel GPU execution and Windows CUDA are not provided by these builds.
On Wayland, use **Open image**; drag-and-drop remains limited.

## Contributors

UpScape is built and maintained by [S.F. / WaveboSF](https://github.com/WaveboSF),
with plenty of help from [**Anthropic Claude**](https://github.com/claude) and [**OpenAI Codex**](https://github.com/codex).
These advanced coding tools are part of the daily toolbox—from turning ideas
into code to tracking down stubborn bugs, testing and writing the docs. The
maintainer sets the direction, decides what ships—and occasionally says,
“No, that’s not what I meant,” because otherwise we’d hit an iceberg.

## Models, licences and acknowledgements

Intel Open Image Denoise and its network weights © Intel Corporation.
Vulkan additions © 2026 ZDisket. See the [Apache 2.0 licence](LICENSES/OIDN/LICENSE.txt),
[network weights licence](LICENSES/OIDN/weights/LICENSE.txt) and
[Ocellux MIT licence](LICENSES/OIDN/Ocellux-MIT.txt).

The Graphics Interchange Format(c) is the Copyright property of CompuServe Incorporated. GIF(sm) is a Service Mark property of CompuServe Incorporated.

The baseline includes Real-ESRGAN/Real-ESRNet models by Xintao Wang and
contributors (BSD-3-Clause), and HFA2k by helaman / Philip Hofmann (CC-BY-4.0).
**Remacri and UltraSharp are optional NonCommercial models** (CC-BY-NC-SA-4.0).
Their weights and graphs are absent from every download and disabled by default.
An explicit in-app request and licence confirmation are required; downloading
does not remove their NonCommercial restrictions.

Thanks to the Upscayl team and contributors for publishing model information that
helped UpScape's early research, and to all model authors. Original licence texts
and copyright notices accompany the binary packages. [Full model acknowledgements](LICENSES/ACKNOWLEDGEMENTS.md)

This repository distributes binary packages, user documentation and notices.
Application source code is maintained privately. GitHub's automatically generated
source archives contain this public documentation repository, not the UpScape
application source. UpScape's own licence is [MIT](LICENSE); third-party
software and models retain their respective licences.
