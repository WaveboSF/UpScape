# UpScape 1.09

UpScape is a desktop image upscaler for Windows, Linux and macOS. Blend combines AI, classical filters and the original;
Variants compares models and blends. See [installation and requirements](https://github.com/WaveboSF/UpScape/blob/main/INSTALL.md).

## New in 1.09

- **Enlarge from Ocellux.** The picture viewer Ocellux 0.24.9 hands a picture to UpScape's window (**Image > Enlarge with
  UpScape (AI)...**, its right-button menus and its Resize dialog); UpScape saves the result beside the original.
- **Numbered copy** beside the format in the Save dialog: the result is saved as name_001, name_002 ..., the next free
  number up to _999, never replacing a file and without a question - the same system as in Ocellux.
- **Setups after Ocellux's.**
  - **Linux:** `UpScape-1.09-linux-x86_64-Setup.run` installs UpScape for you, without administrator rights: it checks
    every file of the download and the system's prerequisites before it changes anything, makes the menu entry and the
    desktop icon, links cuDNN 9 when an NVIDIA card is present, and updates, repairs or removes exactly what it installed.
  - **Windows:** a new installation is only for you unless you choose all users; setup checks that the folder can be
    written and waits while UpScape is still running.
  - **macOS:** **UpScape Setup** installs, updates or removes UpScape.app in ~/Applications or /Applications.
- **macOS on Apple silicon**, macOS 14 or later: CPU and CoreML processing, the same models as on Windows and Linux.
- The interface uses each system's own font (San Francisco, Segoe UI Variable, the Linux desktop's font).

## Downloads

| Platform | File |
|---|---|
| Linux x86-64 | `UpScape-1.09-linux-x86_64-Setup.run` |
| Windows 10/11 x64 | `UpScape-1.09-windows-x64-setup.exe` |
| macOS 14+, Apple silicon | `UpScape-1.09-macOS-arm64-Setup.zip` |

Each file has a `.sha256` beside it, and `SHA256SUMS` lists them. Remacri and UltraSharp (NonCommercial) are not included,
as before.
