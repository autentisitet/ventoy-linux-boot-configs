# Ventoy Linux Boot Configs
![Ventoy Version](https://img.shields.io/badge/Ventoy-1.0.99+-blue)
[![Validate configurations](https://github.com/autentisitet/ventoy-linux-boot-configs/actions/workflows/validate.yml/badge.svg)](https://github.com/autentisitet/ventoy-linux-boot-configs/actions/workflows/validate.yml)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Hardware--specific-orange)
![Compatibility](https://img.shields.io/badge/Linux-Fedora%20%7C%20Ubuntu-brightgreen)

[English](README.md) | [简体中文](README_zh.md)

This repository provides custom GRUB2 boot configurations for Ventoy Linux ISO booting.

It provides hardware-specific workarounds for Linux live boot problems,
including Intel VMD storage controllers, NVIDIA discrete graphics initialization,
PCIe ASPM power management, and IOMMU conflicts.

These profiles are troubleshooting templates, not universal boot configurations.

## Scope & Target Audience <a id="scope-and-audience"></a>

- **When to use**: booting Fedora / Ubuntu Live ISOs through Ventoy on machines
  that fail to start, cannot detect storage, or cannot reach the desktop because
  of Intel VMD, an NVIDIA dGPU, PCIe ASPM, or IOMMU conflicts — especially
  laptops with Intel iGPU + NVIDIA dGPU.
- **Who it is for**: users troubleshooting Linux boot issues on specific
  hardware; you should be able to pick a profile from the Ventoy / GRUB menu and
  read logs from a TTY.
- **No guarantees**: these are troubleshooting templates, not universal
  configurations. They only change kernel parameters for that one live boot;
  they do not write to the BIOS, disks, or any installed system. On unsuitable
  hardware the boot may fail, but no permanent damage occurs.

---

## Table of Contents

- [Scope & Target Audience](#scope-and-audience)
- [Supported ISO Versions](#supported-iso-versions)
- [Extending to Other ISO Versions and Architectures](#extending)
- [Available Boot Profiles](#available-boot-profiles)
- [NVIDIA dGPU Adaptation States](#nvidia-dgpu-states)
- [Installation](#installation)
- [Boot Verification](#boot-verification)
- [When Boot Fails](#boot-recovery)
- [Installed System: Upgrade and Recovery](#installed-system-upgrade-and-recovery)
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

## Extending to Other ISO Versions and Architectures <a id="extending"></a>

This repository currently maintains only Fedora 43/44 and Ubuntu
22.04.5/24.04.4 `x86_64` / `amd64` ISOs. Other versions follow the same
pattern; adjust the three spots below.

### Adapting to other versions or distributions

Example: change the Fedora 44 entry in `vmd-nvidia-off.cfg` to another Fedora
release.

1. Update the ISO filename in the `search --set=root -f` and `loopback` lines.
2. Update `root=live:CDLABEL=...` to the new ISO's volume label
   (`isoinfo -d -i <iso>` or DiskGenius can show it).
3. Verify the kernel / initrd paths. In the current profiles Fedora uses
   `/boot/x86_64/loader/linux` and `/boot/x86_64/loader/initrd`; Ubuntu uses
   `/casper/vmlinuz` and `/casper/initrd`. If a new release changes the layout,
   follow the actual paths inside the ISO.

For other distributions: mount or inspect the ISO, find its kernel / initrd
paths and live boot parameters, then reuse the `search --set=root -f ...` +
`loopback ...` pattern. Whether parameters such as `vmd.disable=1` or
`rd.driver.pre=nvme` apply depends on whether the distribution uses dracut and
whether it hits the Intel VMD issue.

### Architecture support

- Current profiles target `x86_64` / `amd64` only; no `arm64` (aarch64)
  profiles are provided.
- `arm64` kernel / initrd paths differ from x86, and parameters such as
  `vmd.disable=1`, `intel_iommu=off`, and `pcie_aspm=off` are Intel x86
  platform concepts that do not map to ARM.
- For ARM, write separate configurations for the target device's boot method
  (UEFI/ACPI, GRUB arm64, etc.) and verify each parameter.

---

---

## Available Boot Profiles <a id="available-boot-profiles"></a>

Only these four combinations are maintained; other on/off combinations are
low-probability cases and are intentionally not provided.

| Configuration | Purpose |
| :--- | :--- |
| `vmd-off.cfg` | Minimal workaround: disable Intel VMD for storage detection issues |
| `vmd-nvidia-off.cfg` | Disable Intel VMD and NVIDIA dGPU initialization (dGPU not adapted) |
| `vmd-nvidia-aspm-off.cfg` | Maximum compatibility mode: disable VMD, NVIDIA dGPU, and PCIe ASPM |
| `vmd-nvidia-dgpu.cfg` | NVIDIA dGPU adapted: disable VMD, blacklist only nouveau so the NVIDIA driver can load |

---

## NVIDIA dGPU Adaptation States <a id="nvidia-dgpu-states"></a>

Choose the boot profile based on whether the NVIDIA discrete GPU driver is
already available. Both paths assume Intel VMD is disabled in BIOS.

<details>
<summary>dGPU not adapted yet (NVIDIA driver unavailable or not installed)</summary>

**Goal**: boot with the Intel iGPU and keep the NVIDIA dGPU out of the graphics
stack.

- Profiles: `vmd-nvidia-off.cfg`, or the most conservative `vmd-nvidia-aspm-off.cfg`.
- Key parameters:
  - `rd.driver.blacklist=nouveau,nova_core,nvidia,nvidia_drm,nvidia_modeset,nvidia_uvm`
  - `modprobe.blacklist=vmd,nouveau,nvidia,nvidia_drm,nvidia_modeset,nvidia_uvm`
  - Trailing `3`: enter the multi-user target (TTY) so the GUI does not hang
    while the GPU is not adapted.
- Verify from the TTY:

```bash
cat /proc/cmdline
lspci -nnk | grep -A3 -Ei 'VGA|3D'
```

</details>

<details>
<summary>dGPU adapted (NVIDIA driver installed and working)</summary>

**Goal**: blacklist only nouveau so the NVIDIA driver loads and drives the dGPU.

- Installed Fedora `GRUB_CMDLINE_LINUX` (verified on NVIDIA dGPU laptop + 620 series):

```bash
GRUB_CMDLINE_LINUX="rd.driver.blacklist=nouveau modprobe.blacklist=nouveau pci=noaer nvme_core.default_ps_max_latency_us=0 video=DP-1:d video=eDP-1:e 3"
```

> [!NOTE]
> The trailing `3` boots to a TTY; remove it to boot directly to the desktop.
> `video=DP-1:d` / `video=eDP-1:e` are machine-specific display output settings
> and can be removed on other hardware.

- Live ISO profile: `vmd-nvidia-dgpu.cfg` blacklists only nouveau and keeps the
  NVIDIA driver loadable.
- Verify:

```bash
nvidia-smi
```

</details>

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
    │   ├── ventoy_vmd-nvidia-dgpu.cfg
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

## When Boot Fails <a id="boot-recovery"></a>

These profiles only affect that one live boot; a failed boot does not damage
the BIOS or disks.

1. Retry from the menu: reboot and choose another profile in the Ventoy menu,
   for example switch from `vmd-nvidia-dgpu.cfg` to `vmd-nvidia-off.cfg`.
2. Read logs from a TTY: profiles ending in `3` drop you into a TTY, where you
   can run:

```bash
cat /proc/cmdline
journalctl -b -p warning --no-pager
journalctl -b -p err --no-pager
systemctl --failed
```

3. Match symptoms to profiles:

| Symptom | Likely cause | Suggested profile |
| :--- | :--- | :--- |
| Storage / NVMe not detected | VMD not disabled | `vmd-off.cfg` |
| GUI hangs / black screen | NVIDIA dGPU not adapted | `vmd-nvidia-off.cfg` |
| ASPM / PCIe errors remain | Power-management conflict | `vmd-nvidia-aspm-off.cfg` |
| dGPU driver installed but black screen | nouveau grabs the GPU | `vmd-nvidia-dgpu.cfg` |

---

## Installed System: Upgrade and Recovery <a id="installed-system-upgrade-and-recovery"></a>

The Ventoy `.cfg` files boot Live ISOs; the following commands apply to an
**installed Fedora or Ubuntu system**, not those profiles.

### Check configurations, release, and kernels

```bash
# In the repository: inspect the Ventoy menu and selected profile.
cat ventoy/ventoy_grub.cfg
cat ventoy/grub/ventoy_vmd-off.cfg

# On the installed system:
cat /etc/os-release
uname -r
cat /proc/cmdline
grep '^GRUB_CMDLINE_LINUX=' /etc/default/grub
```

<details>
<summary>Fedora-specific checks</summary>

```bash
cat /etc/fedora-release
rpm -q kernel-core
sudo grubby --default-kernel
sudo grubby --info=ALL | grep -E '^(kernel|args)='
```

`/etc/default/grub` is a template; `grubby --info=ALL` shows actual entries.
The first entry listed need not be the default.

</details>

<details>
<summary>Ubuntu-specific checks</summary>

```bash
lsb_release -a
dpkg -l 'linux-image-*' | grep '^ii'
sudo update-grub
```

`/etc/default/grub` is read by `update-grub`, which regenerates
`/boot/grub/grub.cfg`.

</details>

### Upgrade the installed system

Back up data and review the supported upgrade path for your release before
starting.

<details>
<summary>Fedora</summary>

```bash
sudo dnf upgrade --refresh
sudo reboot
# After reboot, verify the current release before downloading the upgrade.
cat /etc/fedora-release
sudo dnf system-upgrade download --releasever=<target>
sudo dnf system-upgrade reboot
```

Replace `<target>` with a supported release number (for example `45`); review
the DNF transaction first. After upgrading, check `cat /etc/fedora-release`,
`uname -r`, `sudo grubby --default-kernel`, and `sudo dnf check`.

</details>

<details>
<summary>Ubuntu</summary>

```bash
sudo apt update
sudo apt full-upgrade
sudo reboot
# After reboot, verify the current release before upgrading to the next one.
lsb_release -a
sudo do-release-upgrade
```

`do-release-upgrade` upgrades to the next supported release. After upgrading,
check `lsb_release -a`, `uname -r`, and `sudo apt -f install`.

</details>

### Boot an older kernel or restore the release

<details>
<summary>Fedora</summary>

```bash
sudo grubby --set-default '/boot/vmlinuz-<retained-kernel-version>'
sudo grubby --default-kernel
sudo reboot
```

Replace the placeholder with an installed kernel version.

</details>

<details>
<summary>Ubuntu</summary>

Select an older kernel from the GRUB menu, or set `GRUB_DEFAULT` in
`/etc/default/grub` and run `update-grub`:

```bash
grep -n '^GRUB_DEFAULT' /etc/default/grub
sudo nano /etc/default/grub
sudo update-grub
sudo reboot
```

Set `GRUB_DEFAULT` to a full entry such as
`"Advanced options for Ubuntu>Ubuntu, with Linux <version>-generic"`.

</details>

**An older kernel does not roll back the release**; restoring the release
requires a pre-upgrade backup or reinstalling the old release and restoring
data.

### Remove old kernels

Keep the running kernel and a working fallback. Inspect versions first:

```bash
uname -r
```

<details>
<summary>Fedora</summary>

```bash
rpm -q kernel-core
```

Remove a specific old version (replace `<version>` with the actual version,
for example `7.2.15-100.fc43`):

```bash
sudo dnf remove 'kernel*<version>*'
# If third-party kernel modules are installed (for example kmod-nvidia),
# remove the matching version too:
sudo dnf remove 'kmod-nvidia-<version>*'
```

Or keep only the most recent install-only kernels:

```bash
sudo dnf remove --oldinstallonly --limit=2
```

Review the removal list for third-party modules before confirming. Do not
manually delete `/boot` files or remove all packages with an old release suffix.

</details>

<details>
<summary>Ubuntu</summary>

```bash
dpkg -l 'linux-image-*' | grep '^ii'
```

Remove a specific old version (replace `<version>` with the actual version,
for example `6.8.0-45`):

```bash
sudo apt remove --purge 'linux-image-<version>-generic'
sudo apt autoremove --purge
```

Keep the running kernel and a known-good fallback. Do not manually delete
`/boot` files.

</details>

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
| `rd.driver.blacklist=nouveau` | Blacklist only nouveau, allowing the NVIDIA driver to load |
| `modprobe.blacklist=nouveau` | Prevent nouveau from auto-loading at module load time |
| `video=DP-1:d` | Disable the DP-1 display output |
| `video=eDP-1:e` | Enable the eDP-1 display output |

### Deprecated or invalid parameters

Do **not** put these in boot configurations. They were found by inspecting a
TTY-mode boot with `journalctl -b -k -p warning`:

| Parameter | Status |
| :--- | :--- |
| `i915.modeset=1` | Deprecated since Linux 6.12 (2024-11), which prints `i915.modeset=1 is deprecated`; older kernels do not warn, but modesetting is already the default |
| `xe.modeset=1` | Never a valid Xe driver parameter; every version prints `xe: unknown parameter 'modeset' ignored` and ignores it |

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
- **Version**：v1.2.0
- **License**：[MIT](LICENSE)
