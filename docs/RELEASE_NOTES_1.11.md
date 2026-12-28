# UpScape 1.11

**Remove noise at the original size or before enlarging a photo.** Open an image in **Classical Mode** and select **OIDN3 denoiser** in a comparison pane. Set **Final factor** to **1×** to keep the original dimensions. At larger sizes, UpScape removes noise first and then scales the image with Lanczos.

## What is OIDN3?

[Intel Open Image Denoise 3 (OIDN 3)](https://github.com/RenderKit/oidn/tree/oidn3) is an open-source library that uses trained neural networks to reduce image noise. Intel developed it for ray-traced images. UpScape adapts the photo filter from [Ocellux 0.31AI](https://github.com/WaveboSF/Ocellux/releases/tag/v0.31AI), based on KI Denoiser 0.1.

Thanks to **Intel** for Open Image Denoise 3 (alpha) and its trained models, and to **ZDisket** for the [unofficial Vulkan port](https://github.com/ZDisket/oidn3-vulkan). The three installers include the libraries and models. Processing runs offline.

## Compare strengths

- All seven filters are visible in the three pane menus and under **2. Model**.
- Set **Strength** independently in each OIDN3 pane, from **50% to 100%**. The control under **2. Model** follows the selected pane. Existing setups open at full strength.
- For a side-by-side comparison, choose **50%, 75% and 100%** and set **Blend** to **1.000**. Strength controls denoising before scaling. Blend adjusts the result after scaling.
- Right-click a pane to save its result. UpScape scales transparency separately.

## Downloads

| Platform | Installer |
| --- | --- |
| Windows 10/11 x64 | [Windows setup](https://github.com/WaveboSF/UpScape/releases/download/v1.11/UpScape-1.11-windows-x64-setup.exe) |
| macOS 14+ on Apple silicon | [Mac setup](https://github.com/WaveboSF/UpScape/releases/download/v1.11/UpScape-1.11-macOS-arm64-Setup.zip) |
| Linux x86-64 with glibc 2.43+ | [Linux setup](https://github.com/WaveboSF/UpScape/releases/download/v1.11/UpScape-1.11-linux-x86_64-Setup.run) |

**OIDN3 hardware.** On Windows and Linux, the filter uses an NVIDIA RTX GPU with Vulkan. On Apple silicon it uses the included MoltenVK library. The six other classical filters work without OIDN3.

The Windows installer is unsigned and requires the Microsoft Visual C++ x64 runtime. The Mac setup is signed ad hoc. See [installation and requirements](https://github.com/WaveboSF/UpScape/blob/v1.11/INSTALL.md) and [OIDN3 credits and licences](https://github.com/WaveboSF/UpScape/tree/v1.11/LICENSES/OIDN).

## SHA-256

```text
5713e991f01f392ae0bb141225d3fa463a43aa433481cb8b1de49b08872feff3  UpScape-1.11-windows-x64-setup.exe
48b65638df9eab63c51456b671532ac8b428f5cd0b9bcfba640631054b441cbd  UpScape-1.11-macOS-arm64-Setup.zip
b85d021fdfd7d612f5780e6a6c390ae228e5566e92b3a4631c260a3780a44bb1  UpScape-1.11-linux-x86_64-Setup.run
```
