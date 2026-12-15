## PrismFlow XL 1.0.12

**Already installed?** Use **Check for updates** on your panel. Your saved dashboard layouts carry over.

**First installation** · [Windows x64](https://github.com/AlphaStudioDE/PrismFlow/releases/download/SnapScreen_1.0.12_firmware/PrismFlow-XL-Windows-x64-1.0.12-Dual-P4.zip) · [macOS Apple Silicon](https://github.com/AlphaStudioDE/PrismFlow/releases/download/SnapScreen_1.0.12_firmware/XL-macOS-arm64-1.0.11.zip) · [macOS Intel](https://github.com/AlphaStudioDE/PrismFlow/releases/download/SnapScreen_1.0.12_firmware/XL-macOS-x86_64-1.0.11.zip) · [Checksums](https://github.com/AlphaStudioDE/PrismFlow/releases/download/SnapScreen_1.0.12_firmware/SHA256SUMS.txt)

Extract the entire archive. The USB wizard detects the ESP32-P4 revision. Choose **PrismFlow → Network** for the current firmware. The Windows ZIP also includes both P4 versions for offline SD installation. SnapScreen is free. PrismFlow requires activation. The macOS installers are not notarized by Apple.

### 1.0.12

PrismFlow now lets the calibration worker finish CFS Nano parking after insertion. Wait for parking to complete after each filament. The free panel continues to use native U1 controls. The macOS 1.0.11 launcher downloads the latest firmware through Network.

### Previous dashboard improvements

- Larger dashboard widgets show more information about print progress, temperatures, files, macros and motion.
- SnapScreen shows the four native U1 spools and a dedicated Filaments console. PrismFlow adds external changer controls.
- Satin Ribbon icons and improved guidance for empty dashboards and interrupted installations.

Both hardware builds and desktop installer checks passed. Physical testing of 1.0.12 is pending.

---

# PrismFlow

## Touchscreen control and filament changer integration for Snapmaker U1

PrismFlow brings printer controls, configurable dashboards, live monitoring,
file browsing, G-code previews, camera viewing, macros and filament changer
integration to a dedicated ESP32-P4 touchscreen beside the printer.

The current beta connects Snapmaker U1 with up to four Creality CFS Nano units,
providing up to 16 filament inputs. It communicates with the printer over the
local network without requiring a modification of the printer firmware.
Hardware assembly and ongoing beta testing are part of this DIY project.

## PrismFlow and the free SnapScreen panel

**This is the original project repository, renamed from SnapScreen to PrismFlow.**
Its history, releases, issues and stars remain with this repository.

**PrismFlow** includes filament changer integration and retains the existing
device activation system. Existing device tickets remain valid; the repository
rename does not change activation keys, device identity or the licence service.

**[SnapScreen](https://github.com/AlphaStudioDE/SnapScreen)** is the separate,
free printer-panel product. It needs no activation payment or ticket. Changer
controls are grey and inactive in SnapScreen, while normal printer-native tool
selection remains available. Its panel-only build does not require the external
changer hardware.

The two products share a maintained codebase, with hardware-specific builds.
Free distribution does not imply an open-source licence. This public repository
contains public project information and signed distribution assets, not private
firmware source, signing keys or personal activation tickets.

## Hardware and downloads

The currently distributed dual-P4 XL firmware targets the supported GUITION
JC1060P470 M3/ETH carrier and 7-inch 1024 × 600 capacitive display combination.
Older P4 and new P4 v3.x require distinct images and SDK/panel configurations.
The automatic USB helper selects the CPU family; CPU revision detection does
not identify arbitrary LCD panel variants.

[Browse current public firmware releases](https://github.com/AlphaStudioDE/PrismFlow/releases/latest).
PrismFlow uses `firmwarexl.ssota` for older P4 and `firmwarexl-p4v3.ssota` for the
new family. Signed `.ssota` application packages are not raw USB boot images.
Use the correct complete installer and guide, not guessed flash offsets.

Historical release tags retain their `SnapScreen_...` names for compatibility.
Their asset bytes and release identities were preserved during the rename.
The latest public release remains the existing 1.0.7 distribution, which retains
1.0.6 application images for older P4 and 1.0.7 images for new P4.

The [historical tester installer 1.0.4](https://github.com/AlphaStudioDE/PrismFlow/releases/tag/SnapScreen_Tester_Installer)
is retained for existing links. **It is not the new dual-P4 installer and must
not be used on P4 v3.x.** Beta testers should use the complete dual-P4 kit provided
through the tester channels, with its matching instructions and hashes.

## Existing installations and download links

Already-installed firmware may contain the former `AlphaStudioDE/SnapScreen`
download address. Because that name now belongs to the free SnapScreen product,
selected previously public release assets are also mirrored there byte-for-byte
as legacy compatibility downloads. They do not bypass PrismFlow activation.

Future builds route PrismFlow updates to this repository and free SnapScreen
updates to its separate repository. Existing installed firmware does not change
its embedded addresses merely because a repository was renamed.

Never use `--force`, erase NVS to bypass a refusal, or use another board's flash
backup. Preserve the verified private backup created by the installer. Do not
publish full dumps, credentials or personal device tickets in public issues.

## Project status and community

PrismFlow is an independent DIY beta project by Damian Borkowski. Hardware,
filament changer integration and individual workflows require testing on the
actual setup. No official endorsement by a printer or changer manufacturer is
implied. Follow the PrismFlow community and tester channels for current assembly
instructions, supported configurations and release guidance.
