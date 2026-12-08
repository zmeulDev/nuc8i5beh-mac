# nuc8i5beh-mac

OpenCore EFI for the **Intel NUC8i5BEH** running **macOS Sequoia 15.8.3**.

> ⚠️ The serial numbers have been removed from `config.plist` (`REPLACE_ME`). Generate your own before booting — see [SMBIOS](#smbios).

## Hardware

| Component | Model | Status |
|---|---|---|
| CPU | Intel Core i5-8259U (Coffee Lake) | ✅ native power management (CPUFriend) |
| iGPU | Intel Iris Plus 655 | ✅ Metal 3, 3440x1440@60 over HDMI |
| Wi-Fi | Intel Wireless-AC 9560 (CNVi) | ✅ native Wi-Fi menu via AirportItlwm |
| Bluetooth | Intel AC 9560 (USB 8087:0AAA, internal port HS10) | ✅ Classic (headphones etc.) / ❌ BLE pairing |
| Ethernet | Intel I219-V | ✅ IntelMausi |
| Audio | Realtek ALC235 | ✅ jack + HDMI (layout-id 14) |
| NVMe | Plextor PX-256M9PeG | ✅ TRIM on (NVMeFix disabled) |
| Card reader | Realtek | ❌ disabled |

## Versions

- macOS Sequoia 15.8.3 (24H241)
- OpenCore 1.0.1
- SMBIOS: `Macmini8,1`
- SIP: **enabled** (`csr-active-config = 00000000`)
- boot-args: `keepsyms=1 igfxonln=1 revpatch=sbvmm`

### Kexts

| Kext | Version | Enabled |
|---|---|---|
| Lilu | 1.7.3 | ✅ |
| VirtualSMC + SMCProcessor + SMCSuperIO | 1.3.8 | ✅ |
| WhateverGreen | 1.6.7 | ✅ |
| AppleALC | 1.9.1 | ✅ |
| IntelMausi | 1.0.7 | ✅ |
| USBPorts (custom map, includes HS10 for BT) | 1.0 | ✅ |
| CPUFriend | 1.2.6 | ✅ |
| RestrictEvents | 1.1.4 | ✅ |
| FeatureUnlock | 1.1.6 | ✅ |
| BlueToolFixup | 2.7.3 | ✅ |
| IntelBluetoothFirmware + IntelBTPatcher | 2.5.0 | ✅ |
| AirportItlwm (Sequoia build) | 2.4.0 | ✅ |
| NVMeFix | 1.1.1 | ❌ |
| RealtekCardReader + Friend | 0.9.7 / 1.0.4 | ❌ |
| AMFIPass | 1.4.1 | ❌ (not needed with SIP on) |

ACPI: `SSDT-NUC8-BC.aml`, `SSDT-NUC8-TBT.aml`
Drivers: `HfsPlus.efi`, `OpenRuntime.efi`, `OpenCanopy.efi`, `ResetNvramEntry.efi`

## BIOS settings

- Bluetooth: **On**, WLAN: **On**
- Secure Boot: **Off**
- Fast Boot: **Off**
- VT-d: **Off**

## SMBIOS

Generate a serial, MLB and SystemUUID for `Macmini8,1` with [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS), then fill them in under `PlatformInfo → Generic`:

- `SystemSerialNumber`, `MLB`, `SystemUUID` — currently `REPLACE_ME`
- `ROM` — currently `000000000000`; use the MAC address of the Ethernet port (en0) without the colons

## Important notes

### Bluetooth on Sequoia
- With BlueToolFixup ≤ 2.6.8, `bluetoothd` picked the UART transport and BT stayed Off (Address NULL). Fixed with **BlueToolFixup 2.7.3** plus the NVRAM variables in the config (`bluetoothExternalDongleFailed = 00`, `bluetoothInternalControllerInfo = 14×00`).
- The internal BT is on USB port **HS10** — it has to be in the USB map (`USBPorts.kext`).
- BLE pairing (Logitech MX Master 3S / MX Keys) does not work; I use a Logi Bolt receiver instead.
- Sometimes BT comes up Off after boot; toggle it On manually.

### Fan always on / PerfPowerServices at 100% CPU
VirtualSMC < 1.3.6 makes `PerfPowerServices` (PLSMCMetricsAgent) hang on macOS 15.4+, with high CPU and the fan running constantly. Fixed with **VirtualSMC 1.3.8**.

### Recommended power settings (pmset)
```sh
sudo pmset -a hibernatemode 0 standby 0 powernap 0 proximitywake 0
sudo rm -f /private/var/vm/sleepimage
```

### Updates
Automatic download and install of macOS updates is turned off:
```sh
sudo defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticDownload -bool false
sudo defaults write /Library/Preferences/com.apple.SoftwareUpdate AutomaticallyInstallMacOSUpdates -bool false
```
Before upgrading to macOS 26 (Tahoe): update OpenCore and the kexts (especially AirportItlwm and the BT kexts) and test by booting from a USB stick.

## Credits

- [acidanthera](https://github.com/acidanthera) — OpenCore, Lilu, VirtualSMC, WhateverGreen, AppleALC, BrcmPatchRAM (BlueToolFixup)
- [OpenIntelWireless](https://github.com/OpenIntelWireless) — AirportItlwm, IntelBluetoothFirmware
- [zearp/Nucintosh](https://github.com/zearp/Nucintosh) — reference for Sequoia on the NUC8
- [Jiangmenghao/NUC8i5BEH](https://github.com/Jiangmenghao/NUC8i5BEH) — the original EFI this one was built from
