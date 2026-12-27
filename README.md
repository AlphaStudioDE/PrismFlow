# PrismFlow

## Touchscreen control and filament changer integration for Snapmaker U1

PrismFlow brings printer controls, configurable dashboards, live monitoring,
file browsing, G-code previews, camera viewing, macros and filament changer
integration to a dedicated ESP32-P4 touchscreen beside the printer.

The current beta connects Snapmaker U1 with up to four Creality CFS Nano units,
providing up to 16 filament inputs. It communicates with the printer over the
local network without requiring a modification of the printer firmware.
Hardware assembly and ongoing beta testing are part of this DIY project.

## PrismFlow XL 1.2.0

**Hardware testing is pending.** Both P4 builds passed local checks. This release has not been tested on physical panels. Real CFS filament changes still need verification. Supervise the first changes and check the purge and actual extrusion.

On an idle PrismFlow XL panel, open **Settings → Check for updates** and confirm **1.2.0** after restart. Existing installations can update without USB. This release does not update the C6.

| Use case | Downloads |
| --- | --- |
| First setup on Windows | [Windows x64, both P4 families](https://github.com/AlphaStudioDE/PrismFlow/releases/download/SnapScreen_1.2.0_firmware/PrismFlow-XL-Windows-x64-1.2.0-Dual-P4.zip) |
| First setup on macOS | [Apple Silicon](https://github.com/AlphaStudioDE/PrismFlow/releases/download/SnapScreen_1.2.0_firmware/XL-macOS-arm64-1.0.11.zip) · [Intel](https://github.com/AlphaStudioDE/PrismFlow/releases/download/SnapScreen_1.2.0_firmware/XL-macOS-x86_64-1.0.11.zip) |
| SD update for an installed XL panel | [P4 v1](https://github.com/AlphaStudioDE/PrismFlow/releases/download/SnapScreen_1.2.0_firmware/PrismFlow-XL-1.2.0-P4-v1-SD.zip) · [P4 v3](https://github.com/AlphaStudioDE/PrismFlow/releases/download/SnapScreen_1.2.0_firmware/PrismFlow-XL-1.2.0-P4-v3-SD.zip) |
| Verification and feedback | [SHA-256 checksums](https://github.com/AlphaStudioDE/PrismFlow/releases/download/SnapScreen_1.2.0_firmware/SHA256SUMS.txt) · [Tester checklist](https://github.com/AlphaStudioDE/PrismFlow/releases/download/SnapScreen_1.2.0_firmware/PrismFlow-1.2.0-Tester-Checklist-EN.txt) |

For a first installation, extract the complete ZIP. Select **PrismFlow** in the installer. Existing activation stays with the device. Keep your backup and ticket private. Choose **Network** for the current firmware. The Windows ZIP also includes the offline SD files. Both macOS network launchers retain version 1.0.11 and are not notarized by Apple.

[Release notes](https://github.com/AlphaStudioDE/PrismFlow/releases/tag/SnapScreen_1.2.0_firmware) · [Tester downloads](https://github.com/AlphaStudioDE/PrismFlow/releases/tag/SnapScreen_Tester_Installer) · [Previous release](https://github.com/AlphaStudioDE/PrismFlow/releases/tag/SnapScreen_1.1.11_firmware)

### What changed

- A pending CFS change is checked against the current print, file, connection and operation before it runs.
- Retry loading checks the same paused job, slot, calibration and filament state. A fresh empty-head reading is required. A successful retry requests one resume.
- The 14 mm assist, brake behavior, withdrawal distances and purge settings are unchanged. If material stops flowing, stop the test and note the error code and step.
- If Klipper restarts, the panel discards pending commands and waits for fresh printer data.
- The panel rechecks the print session before starting a file. It also checks for filament operations before a print or update.
- Preview colors keep their tool positions, including repeated colors and empty entries. The G-code palette takes priority.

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

## Existing installations and download links

Already-installed firmware may contain the former `AlphaStudioDE/SnapScreen`
download address. Because that name now belongs to the free SnapScreen product,
selected previously public release assets are also mirrored there byte-for-byte
as legacy compatibility downloads. They do not bypass PrismFlow activation.

Current builds route PrismFlow updates to this repository and free SnapScreen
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
