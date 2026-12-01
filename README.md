# Lenovo Legion AMD — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-AMD-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-6-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Lenovo Legion AMD** (Laptop, AMD).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Lenovo Legion R7000 2021 Ryzen** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Legion-AMD-Hackintosh-EFI/releases/download/latest/Lenovo-Legion-R7000-2021-Ryzen-EFI.7z) · [Details](https://ocboot.com/lenovo-legion-r7000-2021-efi/) |
| **Lenovo Legion R7000P Legion 5 2020 2021A** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Legion-AMD-Hackintosh-EFI/releases/download/latest/Lenovo-Legion-R7000P-Legion-5-2020-2021A-EFI.7z) · [Details](https://ocboot.com/lenovo-legion-r7000p-2020-2021a-efi/) |
| **Lenovo Legion R7000P Legion 5 2020H** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Legion-AMD-Hackintosh-EFI/releases/download/latest/Lenovo-Legion-R7000P-Legion-5-2020H-EFI.7z) · [Details](https://ocboot.com/lenovo-legion-r7000p-2021h-efi/) |
| **Lenovo Legion R9000K 2021H** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Legion-AMD-Hackintosh-EFI/releases/download/latest/Lenovo-Legion-R9000K-2021H-EFI.7z) · [Details](https://ocboot.com/lenovo-legion-r9000k-2021h-efi/) |
| **Lenovo Legion R9000P 2021** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Legion-AMD-Hackintosh-EFI/releases/download/latest/Lenovo-Legion-R9000P-2021-EFI.7z) · [Details](https://ocboot.com/lenovo-legion-r9000p-2021-efi/) |
| **Lenovo Legion R9000X 2021R Legion S7 15ACH6** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Legion-AMD-Hackintosh-EFI/releases/download/latest/Lenovo-Legion-R9000X-2021R-Legion-S7-15ACH6-EFI.7z) · [Details](https://ocboot.com/lenovo-legion-r9000x-2021r-efi/) |

## Model Notes & BIOS Settings

### Lenovo Legion R7000 2021 Ryzen

Starting in 2026, the dGPU can be driven, though you must manually install the `NullMoth-NVIDIA-Drivers` driver. To enable the dGPU, use `config-dgpu.plist`.

The default `config.plist` is for the iGPU and still requires setting the graphics mode to Switchable/Hybrid in the BIOS.

### Lenovo Legion R7000P Legion 5 2020 2021A

This setup uses the RX 6600M dGPU (other dGPUs are not supported). For dGPU-only mode, set the graphics mode in the BIOS to Discrete Graphics rather than Switchable/Hybrid.

Disable Secure Boot in the BIOS.

Because it runs on the dGPU, macOS native brightness control does not work; use the QuickShade utility included in the EFI package.

The PC711 SSD no longer needs to be blocked. The MT7291 Wi-Fi card is now supported, though Bluetooth still does not work.

External display output works.

If you prefer to use the iGPU instead, use `config-igpu.plist` and set the BIOS graphics mode to Switchable/Hybrid, though iGPU installation is not recommended.

### Lenovo Legion R7000P Legion 5 2020H

Be sure to set the graphics mode in the BIOS to Switchable/Hybrid.

### Lenovo Legion R9000K 2021H

The stock SSD is a Samsung PM981, which is unsupported. You can install a second SSD for macOS (this EFI was built with an added Fanxiang SSD). If you directly replace the PM981 instead, remove `SSDT-DPM981.aml` from `EFI/OC/ACPI/`; otherwise, the EFI will block your replacement drive and prevent installation.

The EFI includes configs for both Intel and Broadcom Wi-Fi cards. The default config targets Intel Wi-Fi and only supports macOS Ventura 13.

Trackpad issue: it does not work initially, though sometimes it starts working on its own for unknown reasons.

This model has several issues and requires extra workarounds:

1. Major issue: black screen upon booting into macOS, mainly caused by HDR (forced on by the BIOS). The workaround is somewhat involved: first, remove `NootedRed.kext` and boot into macOS (without iGPU acceleration, the system will be sluggish). Install a remote desktop tool such as Sunlogin or another remote access app (or enable Screen Sharing if you have another Mac). Set the remote tool to launch at login, and enable automatic login under Users & Groups so the system boots straight to the desktop and starts the remote tool automatically. Then, re-enable `NootedRed.kext` in `config.plist`, save, and reboot. macOS will boot to a black screen; connect from another computer via remote desktop, open Display Settings, and turn off High Dynamic Range (HDR)—the screen will immediately light up.

2. Trackpad does not work.

3. This EFI is a fixed configuration; changing other settings may prevent booting. It has only been tested on macOS Ventura 13, with no guarantees for other versions.

4. This model is complex and difficult to install, with many quirks requiring considerable patience and persistence.

5. This EFI cannot disable the USB controller; currently tested USB ports work properly.

6. Set the BIOS graphics mode to Switchable/Hybrid.

### Lenovo Legion R9000P 2021

BIOS settings: Set graphics mode to Switchable Graphics and disable Secure Boot.

Known Issues:
1. The AMD iGPU has no hardware video encode/decode acceleration under macOS (4K 60fps playback is smooth; disable hardware acceleration in Chrome).
2. Built-in microphone does not work.
3. Trackpad currently does not work.
4. External display output is unsupported (display outputs are wired directly to the dGPU).
5. Some Adobe apps require AMD patches to run properly.

### Lenovo Legion R9000X 2021R Legion S7 15ACH6

Essentially the same hardware configuration as the Y9000P.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Lenovo-Legion-AMD-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
