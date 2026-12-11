# UpScape 1.10

**A desktop image upscaler for Windows, macOS and Linux.** Enlarge photos and other
images with AI or classical filters, blend their results, and compare alternatives
before saving. Microscopy and object images are among its uses.

**[Download UpScape 1.10](https://github.com/WaveboSF/UpScape/releases/tag/v1.10)**

![UpScape 1.10 compares a parrot photo in four panes in Classical Mode](docs/images/upscape-1.10-linux.png)

*UpScape 1.10 on Linux compares Nearest, Lanczos2 and Mitchell-Netravali with the original in Classical Mode.*

| Platform | Download | Checksum |
|---|---|---|
| Windows 10/11, x64 | [Installer](https://github.com/WaveboSF/UpScape/releases/download/v1.10/UpScape-1.10-windows-x64-setup.exe) | [SHA-256](https://github.com/WaveboSF/UpScape/releases/download/v1.10/UpScape-1.10-windows-x64-setup.exe.sha256) |
| Linux, x86-64, glibc 2.43+ | [Setup (.run)](https://github.com/WaveboSF/UpScape/releases/download/v1.10/UpScape-1.10-linux-x86_64-Setup.run) | [SHA-256](https://github.com/WaveboSF/UpScape/releases/download/v1.10/UpScape-1.10-linux-x86_64-Setup.run.sha256) |
| Linux, x86-64, glibc 2.43+ | [Portable archive (.tar.gz)](https://github.com/WaveboSF/UpScape/releases/download/v1.10/UpScape-1.10-linux-x86_64.tar.gz) | [SHA-256](https://github.com/WaveboSF/UpScape/releases/download/v1.10/UpScape-1.10-linux-x86_64.tar.gz.sha256) |
| macOS 14+, Apple silicon | [Setup (.zip)](https://github.com/WaveboSF/UpScape/releases/download/v1.10/UpScape-1.10-macOS-arm64-Setup.zip) | [SHA-256](https://github.com/WaveboSF/UpScape/releases/download/v1.10/UpScape-1.10-macOS-arm64-Setup.zip.sha256) |

Each download includes the program, its inference runtime, seven redistributable
original weight files and six prepared model bundles. The baseline works offline
once system prerequisites are met and runs without Python. Windows requires the separately available
Microsoft Visual C++ Redistributable (x64), version 14.44.35211 or later.
[Installation and requirements](INSTALL.md)

## Checksums

Verify your download against its `.sha256` file. The combined list covers all four packages. [SHA256SUMS](https://github.com/WaveboSF/UpScape/releases/download/v1.10/SHA256SUMS)

## Works with Ocellux

In Ocellux, press **F3** or use **Image > Enlarge with UpScape (AI)...** to open the picture in UpScape.
The handoff starts with neutral Image Adjustments and preserves your saved settings. In UpScape, press
**F3** or use the image menu to send a picture back. An unsaved result is saved as a numbered copy beside
the original first. [Ocellux](https://github.com/WaveboSF/Ocellux)

## Format limits

WebP is limited in this build for patent and licence reasons: WebP pictures open, but UpScape does not save as WebP.

## AI hardware and processing time

**AI mode places higher demands on your hardware than classical filters.**
Without a compatible GPU and working GPU acceleration, processing runs on the
CPU and can take many minutes or considerably longer, especially with large
images, demanding models, Variants or Batch jobs. Long calculation times on
such systems are expected; a GPU being present does not necessarily mean that
UpScape can use it. Check **Info > System info** and the processing log for the
available hardware and the backend actually used.

## Blend and Variants

**Blend** lets you mix the AI result with the original or a classical filter,
controlling how much of the processed image you keep. Compare the views and
adjust the share before saving.

**Variants** helps you compare model and blend choices for the same image.
It can require substantial processing time and memory. Without a usable GPU,
at least eight verified physical CPU cores are required and a warning is shown.

## What changed since 1.09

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

## Platform support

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
