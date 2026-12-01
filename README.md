# ASUS TUF Intel — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-4-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **ASUS TUF Intel** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **ASUS TUF FX503 FX63 Series** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-TUF-Intel-Hackintosh-EFI/releases/download/latest/ASUS-TUF-FX503-FX63-Series-EFI.7z) · [Details](https://ocboot.com/asus-tuf-fx503-fx63-series-efi/) |
| **ASUS TUF FX504 FX80 Series** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-TUF-Intel-Hackintosh-EFI/releases/download/latest/ASUS-TUF-FX504-FX80-Series-EFI.7z) · [Details](https://ocboot.com/asus-tuf-fx504-fx80-series-efi/) |
| **ASUS TUF FX505 FX86 FX95 Series** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-TUF-Intel-Hackintosh-EFI/releases/download/latest/ASUS-TUF-FX505-FX86-FX95-Series-EFI.7z) · [Details](https://ocboot.com/asus-tuf-fx505-fx86-fx95-series-efi/) |
| **ASUS TUF FX506 F15 Series** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-TUF-Intel-Hackintosh-EFI/releases/download/latest/ASUS-TUF-FX506-F15-Series-EFI.7z) · [Details](https://ocboot.com/asus-tuf-fx506-f15-series-efi/) |

## Model Notes & BIOS Settings

### ASUS TUF FX503 FX63 Series

Battery readout works.

Trackpad works.

External display output works, though booting with an external monitor connected may leave the internal display blank.

Audio is a major issue—sound quality is poor and there is static noise through headphones.

BIOS settings: set SATA Mode to AHCI and disable Secure Boot; DVMT Pre-Allocated is 64MB by default and does not need to be changed.

### ASUS TUF FX504 FX80 Series

ASUS TUF Gaming FX504GE / FX80GE

BIOS settings:

Set DVMT Pre-Allocated to 64MB.

If audio occasionally fails to initialize, shut down completely and cold-boot directly into macOS.

### ASUS TUF FX505 FX86 FX95 Series

CFG Lock can be disabled on this laptop.

The biggest issue on this model is that the fans run continuously and fan speed cannot be controlled.

The 8th-gen CPU has great compatibility, supporting everything from macOS 10.14 up to Sonoma and even macOS Sequoia.

Other features work normally (Bluetooth, trackpad, battery indicator, etc.).

In BIOS, set SATA Mode to AHCI, disable Fast Boot, and set DVMT Pre-Allocated to 64MB (usually default).

Confirmed working: iGPU, audio, Ethernet, Wi-Fi, Bluetooth, trackpad, battery readout, and three USB ports. External display output does not work (wired directly to the dGPU).

Note on TUF Gaming 7 (FX505/FX86/FX95): The fan issue has no workaround—fans spin at max speed upon booting into macOS.

### ASUS TUF FX506 F15 Series

ASUS TUF Gaming F15 (10th-gen top spec) Hackintosh; Wi-Fi works.

Overall installation is straightforward—ASUS laptops are relatively easy to Hackintosh.

External display output does not work because it is wired directly to the dGPU.

Most other features work properly.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/ASUS-TUF-Intel-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
