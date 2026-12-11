# UpScape 1.10

UpScape is a desktop image upscaler for Windows, Linux and macOS. Blend combines AI, classical filters and the original.
Variants compares models and blends. [Installation and requirements](https://github.com/WaveboSF/UpScape/blob/main/INSTALL.md)

## New in 1.10

- **F3 from Ocellux** opens an image with neutral Image Adjustments for the preview and the result, while preserving your
  saved adjustments. In UpScape, **F3** sends the result as shown, or the original if there is no result, back to Ocellux.
  An unsaved result gets a numbered copy beside the original first.
- **Numbered copies and safer automatic saves.** Press **F9** for the next free numbered copy, such as `photo_001.png`.
  Batch and command-line automatic names skip originals and other existing files. If a file appears at a free destination
  during processing, UpScape keeps the file and reports the collision.
- **More input formats.** Open GIF, ICO, PNM, TGA, QOI, supported DDS files and more JPEG and BMP variants. UpScape uses the
  first frame of an animation. Where the output format preserves colour profiles, RGB images marked Adobe RGB in EXIF
  receive a compatible profile if they have no embedded profile.
- **WebP is limited in this build for patent and licence reasons: WebP pictures open, but UpScape does not save as WebP.**
  **Same as input** uses PNG for WebP, and saved setups that used WebP output now use PNG.
- **Controls and shortcuts.** The top row has **Save** and **Reset** buttons. Function keys include **F1** for Guide,
  **F2** for Setup and **F10** for Save. The Blend slider highlights its endpoints. Opening and leaving a width or height
  field without editing it preserves the selected Factor.
- **File dialogs** fall back to Pictures or your home folder when the remembered location stops responding. UpScape
  opens one file dialog at a time.
- **Apple silicon.** The macOS package is built natively with Apple's tools. UpScape supports macOS 14 or later, with
  CPU and CoreML processing.
- **Windows** requires the separately available Microsoft Visual C++ Redistributable (x64), version 14.44.35211 or later.
  Setup checks the installed version and points you to Microsoft if it is missing or outdated.

## Downloads

| Platform | File |
|---|---|
| Linux x86-64 setup | `UpScape-1.10-linux-x86_64-Setup.run` |
| Linux x86-64 archive | `UpScape-1.10-linux-x86_64.tar.gz` |
| Windows 10/11 x64 | `UpScape-1.10-windows-x64-setup.exe` |
| macOS 14+, Apple silicon | `UpScape-1.10-macOS-arm64-Setup.zip` |

Each package has a matching `.sha256` file. `SHA256SUMS` lists all four hashes. Remacri and UltraSharp remain optional
NonCommercial models available as separate in-app downloads.
