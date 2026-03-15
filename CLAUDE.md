# CLAUDE.md — ThinkPad T14s Gen 1 Hackintosh EFI

This repository contains an OpenCore EFI for running macOS on a Lenovo ThinkPad T14s Gen 1. There is no build system or code to compile — all files are pre-built binaries (`.efi`, `.kext`, `.aml`) plus the main configuration file (`config.plist`). Changes here are hardware-specific bootloader configuration, not software development.

---

## Repository Structure

```
ThinkpadT14sGen1Hackintosh/
├── EFI/
│   ├── BOOT/
│   │   └── BOOTx64.efi          # OpenCore bootloader entry point
│   └── OC/
│       ├── config.plist          # Main OpenCore configuration (primary file to edit)
│       ├── ACPI/                 # Compiled SSDT patches (.aml)
│       ├── Drivers/              # UEFI drivers (.efi)
│       ├── Kexts/                # macOS kernel extensions (.kext)
│       └── Resources/            # Boot picker icons and labels
├── Screenshots/                  # Desktop and hardware photos
└── README.md                     # User-facing setup guide
```

---

## Hardware Profile

| Component   | Detail                            |
|-------------|-----------------------------------|
| Model       | Lenovo ThinkPad T14s Gen 1        |
| CPU         | Intel Core i7-10610U (Comet Lake) |
| GPU         | Intel UHD Graphics 620            |
| Audio       | Realtek ALC257                    |
| Storage     | NVMe SSD                          |
| Input       | PS2 Trackpad + TrackPoint         |
| SMBIOS      | MacBookPro16,3                    |
| Bootloader  | OpenCore 1.0.4                    |
| macOS       | Monterey 12.7.6 (tested)         |

---

## Key Configuration File: `EFI/OC/config.plist`

This is the only file that should be routinely edited. It is an XML plist controlling every aspect of the boot process. Key sections:

- **ACPI** — lists which `.aml` SSDTs are loaded
- **Booter/Quirks** — memory map patches (RebuildAppleMemoryMap, SetupVirtualMap, DevirtualiseMmio, ProtectUefiServices are all enabled)
- **DeviceProperties** — PCI device property injection:
  - `PciRoot(0x0)/Pci(0x2,0x0)` → GPU: `AAPL,ig-platform-id = 00009B3E`, `device-id = 9B3E0000` + framebuffer patches
  - `PciRoot(0x0)/Pci(0x1f,0x3)` → Audio: `layout-id = 0B000000` (decimal 11, for ALC257)
- **Kernel/Add** — lists all kexts to inject
- **Misc/Boot** — boot picker behavior, timeout, picker mode
- **Misc/Security** — `SecureBootModel = Default`
- **NVRAM** — boot args: `keepsyms=1 -igfxfw=2`
- **PlatformInfo** — SMBIOS spoof (`MacBookPro16,3`); serial/MLB/UUID fields must be user-generated

**Never commit real serial numbers or MLB values.** The `PlatformInfo/Generic` section should contain placeholder or blank values before pushing.

---

## ACPI SSDTs (`EFI/OC/ACPI/`)

These are pre-compiled binary patches. Do not edit `.aml` files directly — they require decompilation with `iasl`.

| File                        | Purpose                                       |
|-----------------------------|-----------------------------------------------|
| `SSDT-AWAC.aml`             | Fixes RTC clock on Comet Lake (required)      |
| `SSDT-EC-USBX-LAPTOP.aml`  | Embedded Controller rename + USB power props  |
| `SSDT-PLUG-DRTNIA.aml`      | CPU power management plugin injection         |
| `SSDT-PNLF.aml`             | Backlight/brightness control                  |
| `SSDT-XOSI.aml`             | OS compatibility shim (allows trackpad gestures via Windows path) |

---

## Drivers (`EFI/OC/Drivers/`)

UEFI drivers loaded before the OS. Do not remove unless you know what you're doing.

| Driver            | Purpose                              |
|-------------------|--------------------------------------|
| `OpenRuntime.efi` | Required — memory/boot patches       |
| `OpenHfsPlus.efi` | HFS+ filesystem support              |
| `OpenCanopy.efi`  | Graphical boot picker UI             |
| `AudioDxe.efi`    | Boot chime audio support             |

---

## Kexts (`EFI/OC/Kexts/`)

Kernel extensions injected by OpenCore. Load order matters — `Lilu` must load before kexts that depend on it.

| Kext                        | Purpose                                         |
|-----------------------------|-------------------------------------------------|
| `Lilu.kext`                 | Core patching framework (required first)        |
| `VirtualSMC.kext`           | Apple SMC emulation (required early)            |
| `WhateverGreen.kext`        | iGPU framebuffer patches (depends on Lilu)      |
| `AppleALC.kext`             | Audio patching for ALC257 (depends on Lilu)     |
| `SMCBatteryManager.kext`    | Battery percentage reporting                    |
| `SMCProcessor.kext`         | CPU temperature/frequency sensors               |
| `SMCSuperIO.kext`           | Fan and IO sensor monitoring                    |
| `VoodooPS2Controller.kext`  | Trackpad, keyboard, TrackPoint support          |
| `BrightnessKeys.kext`       | Fn key brightness control                       |
| `ECEnabler.kext`            | Extends EC register reads for battery           |
| `NVMeFix.kext`              | NVMe power management and compatibility         |
| `AirportItlwm.kext`         | Intel Wi-Fi (macOS-native integration)          |
| `BlueToolFixup.kext`        | Bluetooth stack patch (currently non-functional)|
| `IntelBluetoothFirmware.kext` | Intel BT firmware (currently non-functional)  |
| `USBInjectAll.kext`         | USB port injection (can be replaced by USBMap)  |

---

## Feature Status

### Working
- Boot into macOS Monterey
- Intel UHD 620 with full QE/CI acceleration
- Internal display and HDMI output
- PS2 Trackpad and TrackPoint with buttons
- Audio output (layout-id=11)
- Battery indicator
- Sleep/Wake
- USB ports
- Wi-Fi (AirportItlwm)
- iServices (iMessage, FaceTime, iCloud)

### Not Working
- Bluetooth (IntelBluetoothFirmware present but non-functional)
- Fingerprint sensor (no macOS driver, never will work)
- Internal microphone
- Webcam
- MicroSD card slot

---

## Making Changes

### Editing config.plist
Use a plist-aware editor such as:
- [ProperTree](https://github.com/corpnewt/ProperTree) (cross-platform, recommended)
- Xcode (macOS only)
- VSCode with a plist extension

Do **not** edit `config.plist` with a plain text editor — XML formatting errors will prevent booting.

After editing, run [OCValidate](https://github.com/acidanthera/OpenCorePkg/releases) to verify the config is valid for the OpenCore version in use.

### Updating Kexts or OpenCore
1. Download new versions from [Acidanthera releases](https://github.com/acidanthera)
2. Replace the `.kext` or `.efi` binary in the appropriate folder
3. Update `config.plist` if new entries or keys are required for the new version
4. Test with a USB drive before overwriting the installed EFI partition

### Adding/Modifying SSDTs
1. Get the `.dsl` source (from Dortania guides or decompile existing `.aml` with `iasl -d file.aml`)
2. Edit the `.dsl`
3. Compile: `iasl -o output.aml input.dsl`
4. Place compiled `.aml` in `EFI/OC/ACPI/`
5. Add the entry to `config.plist → ACPI → Add`

---

## Safety Rules

- **Always test changes on a USB drive** before writing to the internal EFI partition.
- **Keep a backup EFI** on a USB at all times in case a change breaks booting.
- **Do not commit real SMBIOS serials.** Generate personal serials with [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) locally.
- **NVRAM reset** is available from the OpenCore boot picker (press Space, select Reset NVRAM).
- macOS updates can break kexts — check for kext updates and OpenCore compatibility before updating macOS.

---

## Reference Resources

- [Dortania OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/) — canonical setup reference
- [OpenCore Comet Lake Desktop Guide](https://dortania.github.io/OpenCore-Install-Guide/config-laptop.plist/coffee-lake-plus.html) — laptop-specific quirks
- [Acidanthera GitHub](https://github.com/acidanthera) — all kext and OpenCore source
- [r/hackintosh](https://reddit.com/r/hackintosh) and [InsanelyMac](https://www.insanelymac.com/) — community support
