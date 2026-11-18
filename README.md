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
- [Installed Fedora: Upgrade and Recovery](#installed-fedora-upgrade-and-recovery)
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

## Installed Fedora: Upgrade and Recovery <a id="installed-fedora-upgrade-and-recovery"></a>

The Ventoy `.cfg` files boot Live ISOs; the following commands apply to an
**installed Fedora system**, not those profiles.

### Check configurations, release, and kernels

```bash
# In the repository: inspect the Ventoy menu and selected profile.
cat ventoy/ventoy_grub.cfg
cat ventoy/grub/ventoy_vmd-off.cfg

# On the installed Fedora system:
cat /etc/os-release
cat /etc/fedora-release
uname -r
rpm -q kernel-core
cat /proc/cmdline
grep '^GRUB_CMDLINE_LINUX=' /etc/default/grub
sudo grubby --default-kernel
sudo grubby --info=ALL | grep -E '^(kernel|args)='
```

`/etc/default/grub` is a template; `grubby --info=ALL` shows actual entries.
The first entry listed need not be the default.

### Upgrade the installed system

Back up data and check the [supported upgrade path](https://docs.fedoraproject.org/en-US/quick-docs/upgrading-fedora-offline/).
Reported 43-to-45 sequence (spelling and `sudo` normalized):

```bash
sudo dnf upgrade --refresh
sudo reboot
# After reboot, verify the source release before downloading the upgrade.
cat /etc/fedora-release
sudo dnf system-upgrade download --releasever=45
sudo dnf system-upgrade reboot
```

Replace `45` only with a supported target release; review the DNF transaction.
After upgrading, check `cat /etc/fedora-release`, `uname -r`,
`sudo grubby --default-kernel`, and `sudo dnf check`.

### Boot an older kernel or restore the release

General reference (not performed during this upgrade): select a retained kernel
in GRUB, or set it as default after checking its exact path:

```bash
sudo grubby --set-default '/boot/vmlinuz-<retained-kernel-version>'
sudo grubby --default-kernel
sudo reboot
```

Replace the placeholder with an installed kernel version. **An older kernel
does not roll back the release**; restoring the release requires a pre-upgrade
backup or reinstalling the old release and restoring data.

### Remove old kernels

Keep the running kernel and a working fallback. Inspect versions first:

```bash
uname -r
rpm -q kernel-core
```

Command used for this machine's `7.2.15-100.fc43` cleanup:

```bash
sudo dnf remove 'kernel*7.2.15-100.fc43*' 'kmod-nvidia-7.2.15-100.fc43*'
```

General alternative (not performed here):

```bash
sudo dnf remove --oldinstallonly --limit=2
```

Review the removal list for third-party modules before confirming. Do not
manually delete `/boot` files or remove all packages with an old release suffix.

### Inspect boot-time TTY warnings and errors

```bash
journalctl --list-boots
journalctl -b -p warning --no-pager
journalctl -b -p err --no-pager
journalctl -b -k -p warning --no-pager
# Previous boot (if available):
journalctl -b -1 -k -p warning --no-pager
systemctl --failed
```

Use `sudo` if journal access is restricted; not all firmware messages are logged.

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

- [Dual-boot troubleshooting (English)](docs/dual-boot-troubleshooting-EN.md)
- [Dual-boot troubleshooting (Chinese)](docs/dual-boot-troubleshooting-CN.md)
- [Ventoy Global Control Plugin](https://www.ventoy.net/en/plugin_control.html)
- [VentoyPlugson](https://www.ventoy.net/en/plugin_plugson.html)
- [Fedora: Offline system upgrade](https://docs.fedoraproject.org/en-US/quick-docs/upgrading-fedora-offline/)
- [Fedora: GRUB2 bootloader](https://docs.fedoraproject.org/en-US/quick-docs/grub2-bootloader/)
- [DNF5: System Upgrade](https://dnf5.readthedocs.io/en/latest/commands/system-upgrade.8.html)
- [DNF5: Remove, including old install-only packages](https://dnf5.readthedocs.io/en/latest/commands/remove.8.html)
- [systemd: journalctl](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)
- [Ubuntu](https://ubuntu.com/download)

---

## Metadata & License <a id="metadata-license"></a>

- **Author**：[@autentisitet](https://github.com/autentisitet)
- **Version**：v1.0.1
- **License**：[MIT](LICENSE)
