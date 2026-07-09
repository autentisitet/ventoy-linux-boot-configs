# Ventoy Linux Boot Configs
![Ventoy Version](https://img.shields.io/badge/Ventoy-1.0.99+-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Tested-blue)
![Compatibility](https://img.shields.io/badge/OS-Windows%20%7C%20Linux-brightgreen)

This repository provides custom GRUB2 boot configurations for Ventoy Linux ISO booting.

It focuses on solving hardware compatibility issues during Linux live boot,
including Intel VMD storage controllers, NVIDIA discrete graphics initialization,
PCIe ASPM power management, and IOMMU conflicts.

---

## Table of Contents

- [Supported ISO Versions](#supported-iso-versions)
- [Available Boot Profiles](#available-boot-profiles)
- [Installation](#installation)
- [Important Notices](#important-notices)
- [Kernel Parameter Reference](#kernel-para-reference)
- [Reference Documents](#reference-documents)
- [Metadata & License](#metadata-license)

---

## Supported ISO Versions <a id="supported-iso-versions"></a>

The following ISO versions have been tested:

| Distribution | Tested Versions | ISO Filename |
| :--- | :--- | :--- |
| Fedora Workstation | 43, 44 | `Fedora-Workstation-Live-*.x86_64.iso` |
| Ubuntu Desktop | 22.04.5, 24.04.4 | `ubuntu-*-desktop-amd64.iso` |

> [!IMPORTANT]
> ISO filenames are hardcoded in the GRUB entries.
> Use the filenames specified inside each `.cfg` file, or update the corresponding paths before booting.

---

## Available Boot Profiles <a id="available-boot-profiles"></a>

| Configuration | Purpose |
| :--- | :--- |
| `vmd-off.cfg` | Minimal workaround: disable Intel VMD for storage detection issues |
| `vmd-nvidia-off.cfg` | Disable Intel VMD and NVIDIA dGPU initialization |
| `vmd-nvidia-aspm-off.cfg` | Maximum compatibility mode: disable VMD, NVIDIA dGPU, and PCIe ASPM |

---

## Installation <a id="installation"></a>

- **Locate the Ventoy data partition**
   After installing Ventoy to your USB drive, the first partition (usually labeled `Ventoy`) is where you place ISO files and configuration.

- **Copy configuration files**
   Copy the required configuration files from this repository to the root of the Ventoy partition.

Example Ventoy USB drive layout:

```text
Ventoy/
├── Fedora-Workstation-Live-44-1.7.x86_64.iso
├── ubuntu-24.04.4-desktop-amd64.iso
├── grub/
|   ├── ventoy_vmd-nvidia-aspm-off.cfg
|   ├── ventoy_vmd-nvidia-off.cfg
|   └── ventoy_vmd-off.cfg
└── ventoy_grub.cfg
```

---

## Important Notices <a id="important-notices"></a>

> [!WARNING]
> These configurations modify kernel boot parameters.
> They are intended for troubleshooting Linux boot failures.

> [!WARNING]
> Disabling VMD may affect existing Windows installations.
> Backup EFI partition and Windows recovery information before changing BIOS settings.

> [!CAUTION]
> `ventoy.json` and `ventoy_grub.cfg` must be in **UTF-8** encoding.

> [!NOTE]
> Use `WIMBOOT mode` only when you run into problem with the default mode.
> `WIMBOOT` can only be used to boot official Windows ISO files and some WinPE ISO files.

> [!NOTE]
> Use `GRUB2 mode` only when you run into problem with the default mode.
> `GRUB2 mode` can only be used to boot Linux ISO which contains grub2 configuration file and can not be used to boot `Windows/WinPE/Unix`.

---

## Kernel Parameter Reference <a id="kernel-para-reference"></a>

| Parameter | Purpose |
| - | - |
| `vmd.disable=1` | Disable Intel VMD driver |
| `rd.driver.pre=nvme` | Load NVMe driver early |
| `pcie_aspm=off` | Disable PCIe ASPM power management |
| `intel_iommu=off` | Disable IOMMU |
| `pci=noaer` | Disable PCIe Advanced Error Reporting |
| `pci=nocrs` | Ignore PCI resource constraints |
| `nvme_core.default_ps_max_latency_us=0` | Disable aggressive NVMe power state latency |
| `modprobe.blacklist=nvidia,nouveau` | Prevent NVIDIA-related kernel modules loading |

---

## Reference Documents <a id="reference-documents"></a>

- [Ventoy Global Control Plugin](https://www.ventoy.net/en/plugin_control.html)
- [VentoyPlugson](https://www.ventoy.net/en/plugin_plugson.html)
- [Fedora Linux](https://fedoraproject.org/)
- [Ubuntu](https://ubuntu.com/download)

---

## Metadata & License <a id="metadata-license"></a>

- **Author**：[@autentisitet](https://github.com/autentisitet)
- **Version**：v1.0
- **License**：[MIT](LICENSE)
