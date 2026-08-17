# Ventoy Linux Boot Configs
![Ventoy Version](https://img.shields.io/badge/Ventoy-1.0.99+-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Hardware--specific-orange)
![Compatibility](https://img.shields.io/badge/Linux-Fedora%20%7C%20Ubuntu-brightgreen)

[English](README.md) | [简体中文](README_zh.md)

This repository provides custom GRUB2 boot configurations for Ventoy Linux ISO booting.

It provides hardware-specific workarounds for Linux live boot problems,
including Intel VMD storage controllers, NVIDIA discrete graphics initialization,
PCIe ASPM power management, and IOMMU conflicts.

These profiles are troubleshooting templates, not universal boot configurations.

---

## Table of Contents

- [Supported ISO Versions](#supported-iso-versions)
- [Test Status](#test-status)
- [Available Boot Profiles](#available-boot-profiles)
- [Installation](#installation)
- [Boot Verification](#boot-verification)
- [Important Notices](#important-notices)
- [Kernel Parameter Reference](#kernel-para-reference)
- [Reference Documents](#reference-documents)
- [Metadata & License](#metadata-license)

---

## Supported ISO Versions <a id="supported-iso-versions"></a>

The following ISO versions have boot entries in the current configuration:

| Distribution | Configured Versions | ISO Filename |
| :--- | :--- | :--- |
| Fedora Workstation | 43, 44 | `Fedora-Workstation-Live-*.x86_64.iso` |
| Ubuntu Desktop | 22.04.5, 24.04.4 | `ubuntu-*-desktop-amd64.iso` |

> [!IMPORTANT]
> ISO filenames are hardcoded in the GRUB entries.
> Use the filenames specified inside each `.cfg` file, or update the corresponding paths before booting.

> [!NOTE]
> DiskGenius was used during configuration development to inspect the contents of
> the ISO images, including their directory layout and volume labels. This
> information was used to determine the kernel and initrd paths and, for Fedora,
> the `root=live:CDLABEL=...` value. DiskGenius is an inspection aid and is not
> required to use these Ventoy configurations.

---

## Test Status <a id="test-status"></a>

Boot success depends on the exact hardware, firmware settings, Ventoy version,
ISO build, and Secure Boot state. Record verified combinations here rather than
assuming that one successful boot applies to every machine.

| Hardware | Ventoy | ISO | Profile | Secure Boot | Result |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Add tested model | Add version | Add exact ISO | Add profile | On/Off | Add result |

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
   Copy the repository's `ventoy` directory to the root of the Ventoy data partition.

Example Ventoy USB drive layout:

```text
Ventoy/
├── Fedora-Workstation-Live-44-1.7.x86_64.iso
├── ubuntu-24.04.4-desktop-amd64.iso
└── ventoy/
    ├── grub/
    │   ├── ventoy_vmd-nvidia-aspm-off.cfg
    │   ├── ventoy_vmd-nvidia-off.cfg
    │   └── ventoy_vmd-off.cfg
    └── ventoy_grub.cfg
```

---

## Boot Verification <a id="boot-verification"></a>

After reaching a live environment or TTY, you can run the following commands to
check the booted image, applied kernel parameters, storage devices, and graphics
hardware:

```bash
cat /etc/os-release
cat /proc/cmdline
lsblk
lspci -nnk | grep -A3 -Ei 'VMD|VGA|3D|Non-Volatile'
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
> `ventoy_grub.cfg` and the profile files must use **UTF-8** encoding and LF line endings.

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
- **Version**：v1.0.1
- **License**：[MIT](LICENSE)
