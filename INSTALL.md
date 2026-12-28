# Installing UpScape 1.11

## Downloads and checksums

Download the installer for your operating system from the
[UpScape 1.11 release](https://github.com/WaveboSF/UpScape/releases/tag/v1.11).
Before running it, compare the SHA-256 hash from the command for your platform
below with the entry for that filename in the [checksum list](docs/SHA256SUMS-1.11.txt).

## Requirements

| Requirement | Windows | Linux | macOS |
|---|---|---|---|
| OS / architecture | Windows 10/11, x64; DirectML requires Windows 10 1903 or later | x86-64 distribution with glibc 2.43+ and libstdc++ providing GLIBCXX 3.4.22 | macOS 14 or later on Apple silicon (M1 or later) |
| Inference runtime | Included: ONNX Runtime 1.24.4 / DirectML | Included: ONNX Runtime 1.31.0, CPU and CUDA providers | Included: ONNX Runtime 1.31.0, CPU and CoreML |
| Mandatory runtime support | Microsoft Visual C++ Redistributable (x64), version 14.44.35211 or later, installed separately | System loader and graphical desktop support; the checker reads the actual ELF requirements | Nothing beyond macOS |
| Optional GPU for AI upscaling | Compatible DirectX 12 adapter and current driver | NVIDIA driver supporting CUDA 13, plus CUDA 13 and cuDNN 9 libraries | CoreML uses the Mac's GPU and Neural Engine where macOS chooses |
| OIDN3 denoiser | NVIDIA RTX with Vulkan | NVIDIA RTX with Vulkan | Apple silicon with bundled MoltenVK |
| AI upscaling models | Seven original weights and six prepared bundles included | Seven original weights and six prepared bundles included | Seven original weights and six prepared bundles included |
| Internet / Python | Neither required for the bundled baseline once the Visual C++ runtime is installed | Neither required for the bundled baseline | Neither required for the bundled baseline |

Available RAM and GPU memory determine usable image/tile sizes. Start with a
small image. GPU discovery alone does not prove that a model calculation works.
AI upscaling and the six classical resizing filters can run on the CPU.
The OIDN3 denoiser requires the GPU listed above. Its libraries and trained
models are included. See [OIDN3 credits and licences](LICENSES/OIDN/).
These builds do not provide Linux AMD/Intel GPU compute or Windows CUDA.

CPU execution reserves the scheduling capacity of two physical cores when
topology is known; otherwise it uses the logical count minus two, with at least
one worker. This limits threads; it cannot guarantee idle cores. CPU-only
Variants requires at least eight verified physical cores and confirmation
because it can run for a long time and stress memory and the system. An integrated
GPU shares system resources; older integrated graphics are not a general
replacement for a dedicated GPU. No future CPU generation is guaranteed here.

## Windows

1. Check the Windows installer's SHA-256 hash.

   ```powershell
   certutil -hashfile UpScape-1.11-windows-x64-setup.exe SHA256
   ```

2. Run `UpScape-1.11-windows-x64-setup.exe`. The installer is currently unsigned;
   Windows may display a SmartScreen warning. Verify the download before choosing
   to continue.
3. If UpScape is already registered, choose **Yes** to update it in its existing
   folder and installation mode, or **No** to close setup. For a first installation,
   setup installs **only for you** (`%LOCALAPPDATA%\Programs\UpScape`, no administrator
   rights) unless you choose **all users** (`Program Files`); use **Installation
   folder > Browse** to select a folder on any drive. Setup checks that the folder
   can be written before it changes anything, and waits while UpScape (or a batch
   job of its command line) is still running: close it, then choose **Retry**.
4. Setup checks the Microsoft Visual C++ runtime and points you to Microsoft if
   it is missing or outdated. Install the x64 redistributable separately before
   starting UpScape. [Microsoft Visual C++ Redistributable downloads](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist#latest-supported-redistributable-version)
5. Start UpScape from the Start menu or desktop shortcut. No first-use download
   is needed for the included baseline. The optional, initially unchecked release
   check quietly keeps the bundled version when offline or unsuccessful.

Keep all installed DLLs, data, models and notices together. Settings are under
`%APPDATA%\upscape`; downloaded weights/prepared optional models are under
`%LOCALAPPDATA%\upscape`. Use Apps & features or the Start-menu uninstaller for
removal. It asks before removing user settings and downloaded models.

## Linux

The setup installs UpScape for your account without administrator rights.

1. Check the Linux installer's SHA-256 hash.

   ```sh
   sha256sum UpScape-1.11-linux-x86_64-Setup.run
   ```

   If the hash matches, allow the file to run as a program in its properties
   or run this command.

   ```sh
   chmod +x UpScape-1.11-linux-x86_64-Setup.run
   ```

2. Start it (double-click, or `./UpScape-1.11-linux-x86_64-Setup.run`). Its window
   proposes `~/.local/opt/UpScape`; **Browse** chooses another folder. **Install**
   first checks every file of the setup against its checksum, unpacks UpScape,
   runs the read-only prerequisite check on that copy and only then puts it in
   place; nothing is changed when a check fails. It makes the menu entry and the
   desktop icon and, with an NVIDIA graphics card, links cuDNN 9 as `cuda-libs`
   (as `install-desktop-icon.sh` does). A file in the folder that the setup did
   not write is never replaced: choose another folder then.
3. Start the setup again to **Update / repair** (a newer setup updates in place;
   your settings and models are kept) or to **Uninstall**. Uninstalling removes
   exactly what the setup installed and asks before it removes your settings and
   models. On the command line: `--install-to FOLDER`, `--remove [--purge]`,
   `--status`, `--verify`, `--help`.

An earlier UpScape that you unpacked from an archive stays where it is; the new
menu entry starts the installed one. Remove the old folder when you no longer
need it.

Keep the files in the installation folder together, including `onnx/`, `weights/`,
the runtime, data and `LICENSES/`. This build requires glibc 2.43 or newer.
Settings are in `~/.config/upscape` and optional downloaded model data is in
`~/.local/share/upscape`.

For CUDA, install compatible NVIDIA driver/CUDA 13/cuDNN 9 components through
their supported distribution channels. UpScape does not install a driver or
change system libraries. `install-desktop-icon.sh` can link an existing cuDNN
installation as `cuda-libs` beside the launcher. You can name it explicitly:

```sh
./install-desktop-icon.sh --cudnn-dir /path/to/nvidia/cudnn/lib
```

`UPSCAPE_CUDA_LIBS` can also name library directories, separated by colons.
For AI upscaling, automatic selection can use the CPU and logs the reason.
Selecting an unavailable GPU explicitly produces an error. On Wayland use
**Open image** instead of drag-and-drop.

## macOS

1. Check the Mac installer's SHA-256 hash. If it matches, double-click the ZIP
   file to extract **UpScape Setup**.

   ```sh
   shasum -a 256 UpScape-1.11-macOS-arm64-Setup.zip
   ```

2. Open **UpScape Setup**. It is signed ad hoc, not by an identified developer:
   if macOS refuses to open it, choose **Done**, then **System Settings > Privacy &
   Security > Open Anyway** (Apple's
   [instructions](https://support.apple.com/guide/mac-help/mh40616/mac)).
3. The setup lists UpScape in **~/Applications** (your own Applications folder, no
   administrator password) and **/Applications**. Choose one and click **Install**,
   **Replace** or **Switch version**. It checks the bundled app first, never
   overwrites another app of that name, and asks you to quit UpScape (also a batch
   job running in Terminal) before it changes an installation. **Uninstall** asks
   before it removes your settings and models
   (`~/Library/Application Support/upscape`).

## Check the system after installation

**Info > System info** provides a fresh background snapshot and a table of
**Check / Required / Found / Status / Next step**. Refresh rechecks after a change;
Copy and Save report export it. Unreadable values stay unknown. The report checks
requirements and discovery; it does not run model inference.

## First image, Batch and Save

Open an image, choose an AI model or classical filter, set the factor and process
it. Compare the views and adjust Blend. **Variants** compares alternatives within
the hardware limits above. S1-S8 store reusable setups.

To reduce noise at the original size, select **OIDN3 denoiser** in **Classical
Mode**. Set **Final factor** to **1×** and **Blend** to **1.000**. Adjust
**Strength** from 50% to 100% in each pane. [How OIDN3 works](README.md#what-is-oidn3)

Batch processing reuses the prepared processing choices and selected files.
Choose the source/output folder, check the files, review settings and start.
Watermark and filename controls apply to the outputs. Closing its window keeps
a running batch active; Stop offers its existing stopping choices.

The **Save** button and **F10** follow the quick-save preference. **Ctrl+S** and
**File > Save as…** open the format and filename controls. Templates can include
`{name}`, `{filter}`, `{blend}`, `{factor}` and `{model}`. Original files remain
protected. The watermark editor provides installed fonts, font-size slider,
position, rotation, colors, opacity and an optional background box. ROI supports
selection, cropping and transparent cutouts; use a format supporting alpha when
saving transparency.

Press **F9** to save a numbered copy at the next free filename. When WebP is
the input, **Same as input** saves as PNG.

## Optional models and licences

The seven bundled weight files represent six standalone model choices, including
Fast 4x's denoise partner. All are verified against catalogue sizes and SHA-256.
Remacri and UltraSharp are CC-BY-NC-SA-4.0 (NonCommercial), absent from the
packages and disabled by default. Only an explicit in-app request after licence
confirmation fetches their weights and prepares their graph locally. Their
licence restrictions still apply. See [acknowledgements](LICENSES/ACKNOWLEDGEMENTS.md).

The Graphics Interchange Format(c) is the Copyright property of CompuServe Incorporated. GIF(sm) is a Service Mark property of CompuServe Incorporated.

## Troubleshooting and privacy

- If runtime or model files are missing, run the verified installer again to
  repair or replace the installation.
- If OIDN3 reports an unsupported GPU, check the OIDN3 row in the requirements
  table. The other classical filters remain available.
- Missing CUDA/cuDNN: select CPU, check System info and the log, and correct the
  optional system libraries before retrying GPU processing.

Images are processed locally. UpScape uploads no images and disables ONNX Runtime
telemetry before loading it. The Windows DirectML library retains Microsoft's
own licence and Windows tracing behavior. Optional release/model network access
uses the explicitly described request paths. Keep all original software and
model notices with the binary packages.
