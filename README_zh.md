# Ventoy Linux 启动配置

[![Ventoy Version](https://img.shields.io/badge/Ventoy-1.0.99+-blue)](https://www.ventoy.net/)
[![Validate configurations](https://github.com/autentisitet/ventoy-linux-boot-configs/actions/workflows/validate.yml/badge.svg)](https://github.com/autentisitet/ventoy-linux-boot-configs/actions/workflows/validate.yml)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Hardware--specific-orange)
![Compatibility](https://img.shields.io/badge/Linux-Fedora%20%7C%20Ubuntu-brightgreen)

[English](README.md) | [简体中文](README_zh.md)

本仓库提供用于通过 Ventoy 启动 Linux ISO 的自定义 GRUB2 启动配置。

这些配置主要为 Linux Live 系统启动时的特定硬件兼容性问题提供解决方案，
包括 Intel VMD 存储控制器、NVIDIA 独立显卡初始化、PCIe ASPM 电源管理和 IOMMU 冲突。

这些启动方案是故障排除模板，并非适用于所有设备的通用启动配置。

## 适用范围与目标读者 <a id="scope-and-audience"></a>

- **适用场景**：通过 Ventoy 启动 Fedora / Ubuntu Live ISO 时，因 Intel VMD、
  NVIDIA 独显、PCIe ASPM 或 IOMMU 导致无法启动、找不到硬盘或进不了桌面的机器，
  尤其是 Intel 核显 + NVIDIA 独显的笔记本。
- **适合谁**：需要在特定硬件上排障 Linux 启动问题的用户；能进入 Ventoy / GRUB
  菜单选择不同方案，并能在 TTY 中查看日志。
- **不保证**：这些是排障模板，不是通用配置。它们只修改当次 Live 启动的内核参数，
  不会写 BIOS、不会修改硬盘或已安装系统；在不适用的机器上可能启动失败，
  但不会造成永久损坏。

---

## 目录

- [适用范围与目标读者](#scope-and-audience)
- [支持的 ISO 版本](#supported-iso-versions)
- [扩展到其他 ISO 版本与架构](#extending)
- [可用启动方案](#available-boot-profiles)
- [NVIDIA 独显适配状态](#nvidia-dgpu-states)
- [安装方法](#installation)
- [启动验证](#boot-verification)
- [启动失败怎么办](#boot-recovery)
- [已安装系统：升级与回退](#installed-system-upgrade-and-recovery)
- [重要说明](#important-notices)
- [内核参数参考](#kernel-para-reference)
- [参考资料](#reference-documents)
- [项目元数据与许可证](#metadata-license)

---

## 支持的 ISO 版本 <a id="supported-iso-versions"></a>

当前配置为以下 ISO 版本提供了启动菜单项：

| 发行版 | 已配置版本 | ISO 文件名 |
| :--- | :--- | :--- |
| Fedora Workstation | 43、44 | `Fedora-Workstation-Live-*.x86_64.iso` |
| Ubuntu Desktop | 22.04.5、24.04.4 | `ubuntu-*-desktop-amd64.iso` |

> [!IMPORTANT]
> GRUB 菜单项中写死了 ISO 文件名。
> 请使用各 `.cfg` 文件中指定的文件名，或在启动前修改对应路径。

> [!NOTE]
> 配置开发过程中使用 DiskGenius 查看 ISO 镜像内部的目录结构和卷标。
> 这些信息用于确定 kernel、initrd 路径，以及 Fedora 的
> `root=live:CDLABEL=...` 参数值。DiskGenius 只是一种镜像检查工具，
> 使用这些 Ventoy 配置时不需要安装它。

---

## 扩展到其他 ISO 版本与架构 <a id="extending"></a>

当前仓库只维护以下组合：Fedora 43/44 与 Ubuntu 22.04.5/24.04.4 的
`x86_64` / `amd64` ISO。其他版本思路相同，按下面三处修改即可。

### 适配其他版本或发行版

以把 `vmd-nvidia-off.cfg` 中的 Fedora 44 改成另一个 Fedora 版本为例：

1. 更新 `search --set=root -f` 与 `loopback` 行里的 ISO 文件名。
2. 更新 `root=live:CDLABEL=...`，使其等于新 ISO 的卷标
   （`isoinfo -d -i <iso>` 或 DiskGenius 可查看）。
3. 核对 kernel / initrd 路径。现有配置中 Fedora 使用
   `/boot/x86_64/loader/linux` 与 `/boot/x86_64/loader/initrd`；
   Ubuntu 使用 `/casper/vmlinuz` 与 `/casper/initrd`。新版本如改布局，
   以 ISO 内实际路径为准。

其他发行版：先挂载或用镜像工具查看 ISO 内部结构，找到 kernel、initrd
路径和该发行版的 Live 启动参数，再套用 `search --set=root -f ...` +
`loopback ...` 的写法。`vmd.disable=1`、`rd.driver.pre=nvme` 等参数是否
适用，取决于该发行版是否使用 dracut 以及是否遇到 Intel VMD 问题。

### 架构支持

- 当前配置只针对 `x86_64` / `amd64`，未提供 `arm64`（aarch64）方案。
- `arm64` 的 kernel / initrd 路径与 x86 不同，且 `vmd.disable=1`、
  `intel_iommu=off`、`pcie_aspm=off` 等属于 Intel x86 平台概念，
  不能直接照搬到 ARM。
- 需要 ARM 时应按目标设备的启动方式（UEFI/ACPI、GRUB arm64 等）单独编写
  配置并逐项验证参数。

---

---

## 可用启动方案 <a id="available-boot-profiles"></a>

仅维护以下四种组合；其他开关组合出现概率过低，有意不提供。

| 配置文件 | 用途 |
| :--- | :--- |
| `vmd-off.cfg` | 最小化解决方案：禁用 Intel VMD，以处理存储设备检测问题 |
| `vmd-nvidia-off.cfg` | 禁用 Intel VMD 和 NVIDIA 独立显卡初始化（独显未适配时） |
| `vmd-nvidia-aspm-off.cfg` | 最大兼容模式：禁用 VMD、NVIDIA 独立显卡和 PCIe ASPM |
| `vmd-nvidia-dgpu.cfg` | NVIDIA 独显已适配：禁用 VMD、仅屏蔽 nouveau，允许 NVIDIA 驱动加载 |

---

## NVIDIA 独显适配状态 <a id="nvidia-dgpu-states"></a>

根据 NVIDIA 独立显卡驱动是否已经可用，选择不同的启动方案。
两套方案的公共前提是 BIOS 中已禁用 Intel VMD。

<details>
<summary>独显还没适配时（NVIDIA 驱动不可用或未安装）</summary>

**目标**：让系统用 Intel 核显启动，不让 NVIDIA 独立显卡参与初始化。

- 使用方案：`vmd-nvidia-off.cfg`，或最保守的 `vmd-nvidia-aspm-off.cfg`。
- 关键参数：
  - `rd.driver.blacklist=nouveau,nova_core,nvidia,nvidia_drm,nvidia_modeset,nvidia_uvm`
  - `modprobe.blacklist=vmd,nouveau,nvidia,nvidia_drm,nvidia_modeset,nvidia_uvm`
  - 行尾 `3`：进入多用户目标（TTY），避免 GUI 在显卡未适配时卡死。
- 进入 TTY 后验证：

```bash
cat /proc/cmdline
lspci -nnk | grep -A3 -Ei 'VGA|3D'
```

</details>

<details>
<summary>独显适配成功时（NVIDIA 驱动已安装并可用）</summary>

**目标**：只屏蔽 nouveau，让 NVIDIA 驱动加载并驱动独立显卡。

- 已安装 Fedora 的 `GRUB_CMDLINE_LINUX`（NVIDIA dGPU laptop + 620 series 验证）：

```bash
GRUB_CMDLINE_LINUX="rd.driver.blacklist=nouveau modprobe.blacklist=nouveau pci=noaer nvme_core.default_ps_max_latency_us=0 video=DP-1:d video=eDP-1:e 3"
```

> [!NOTE]
> 行尾 `3` 会启动到 TTY；需要直接进入桌面时去掉 `3`。
> `video=DP-1:d` / `video=eDP-1:e` 是本机显示输出配置，其他机型可按需删除。

- Live ISO 方案：`vmd-nvidia-dgpu.cfg`，仅屏蔽 nouveau，保留 NVIDIA 驱动加载机会。
- 验证：

```bash
nvidia-smi
```

</details>

---

## 安装方法 <a id="installation"></a>

- **找到 Ventoy 数据分区**
  将 Ventoy 安装到 U 盘后，第一个分区通常名为 `Ventoy`，用于存放 ISO 和配置文件。

- **复制配置文件**
  将本仓库中的 `ventoy` 目录复制到 Ventoy 数据分区根目录。

Ventoy U 盘目录结构示例：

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

## 启动验证 <a id="boot-verification"></a>

进入 Live 环境或 TTY 后，可以执行以下命令检查已启动的镜像、实际应用的内核参数、
存储设备和显卡硬件：

```bash
cat /etc/os-release
cat /proc/cmdline
lsblk
lspci -nnk | grep -A3 -Ei 'VMD|VGA|3D|Non-Volatile'
```

---

## 启动失败怎么办 <a id="boot-recovery"></a>

这些方案只影响当次 Live 启动；启动失败时不会损坏 BIOS 或硬盘。

1. 回到菜单重试：重启，回到 Ventoy 主菜单换一个方案，例如从
   `vmd-nvidia-dgpu.cfg` 换到 `vmd-nvidia-off.cfg`。
2. 进 TTY 看日志：方案末尾带 `3` 时会直接进入 TTY，可执行：

```bash
cat /proc/cmdline
journalctl -b -p warning --no-pager
journalctl -b -p err --no-pager
systemctl --failed
```

3. 按症状对照：

| 症状 | 可能原因 | 建议方案 |
| :--- | :--- | :--- |
| 找不到硬盘 / NVMe | VMD 未禁用 | `vmd-off.cfg` |
| 图形起不来 / 黑屏 | NVIDIA 独显未适配 | `vmd-nvidia-off.cfg` |
| 仍有 ASPM / PCIe 报错 | 电源管理冲突 | `vmd-nvidia-aspm-off.cfg` |
| 独显已装驱动但仍黑屏 | nouveau 抢占 | `vmd-nvidia-dgpu.cfg` |

---

## 已安装系统：升级与回退 <a id="installed-system-upgrade-and-recovery"></a>

Ventoy `.cfg` 只启动 Live ISO；以下系统命令针对**已安装的 Fedora 或 Ubuntu**，
而不是这些 Ventoy 方案。

### 检查配置、系统版本与内核

```bash
# 在仓库根目录检查 Ventoy 菜单与所选方案。
cat ventoy/ventoy_grub.cfg
cat ventoy/grub/ventoy_vmd-off.cfg

# 在已安装的系统中检查：
cat /etc/os-release
uname -r
cat /proc/cmdline
grep '^GRUB_CMDLINE_LINUX=' /etc/default/grub
```

<details>
<summary>Fedora 检查项</summary>

```bash
cat /etc/fedora-release
rpm -q kernel-core
sudo grubby --default-kernel
sudo grubby --info=ALL | grep -E '^(kernel|args)='
```

`/etc/default/grub` 是模板；`grubby --info=ALL` 显示实际启动项，首项未必是默认项。

</details>

<details>
<summary>Ubuntu 检查项</summary>

```bash
lsb_release -a
dpkg -l 'linux-image-*' | grep '^ii'
sudo update-grub
```

`/etc/default/grub` 由 `update-grub` 读取并重新生成 `/boot/grub/grub.cfg`。

</details>

### 升级已安装的系统

升级前先备份数据，并核对目标版本受支持的升级路径。

<details>
<summary>Fedora</summary>

```bash
sudo dnf upgrade --refresh
sudo reboot
# 重启后确认当前版本，再下载目标版本升级包。
cat /etc/fedora-release
sudo dnf system-upgrade download --releasever=<target>
sudo dnf system-upgrade reboot
```

把 `<target>` 替换为受支持的版本号（如 `45`）；执行前先审核 DNF 事务。
升级后检查 `cat /etc/fedora-release`、`uname -r`、
`sudo grubby --default-kernel` 和 `sudo dnf check`。

</details>

<details>
<summary>Ubuntu</summary>

```bash
sudo apt update
sudo apt full-upgrade
sudo reboot
# 重启后确认当前版本，再升级到下一版本。
lsb_release -a
sudo do-release-upgrade
```

`do-release-upgrade` 会升级到下一个受支持的版本。升级后检查
`lsb_release -a`、`uname -r` 和 `sudo apt -f install`。

</details>

### 启动旧内核与恢复旧系统版本

<details>
<summary>Fedora</summary>

```bash
sudo grubby --set-default '/boot/vmlinuz-<retained-kernel-version>'
sudo grubby --default-kernel
sudo reboot
```

替换占位符为本机已有内核版本。

</details>

<details>
<summary>Ubuntu</summary>

开机从 GRUB 菜单选择旧内核，或在 `/etc/default/grub` 中设置
`GRUB_DEFAULT` 后运行 `update-grub`：

```bash
grep -n '^GRUB_DEFAULT' /etc/default/grub
sudo nano /etc/default/grub
sudo update-grub
sudo reboot
```

将 `GRUB_DEFAULT` 设为完整启动项，例如
`"Advanced options for Ubuntu>Ubuntu, with Linux <version>-generic"`。

</details>

**启动旧内核不等于回退系统版本**；恢复系统版本需要升级前备份，
或重装旧版本后恢复数据。

### 删除旧内核

保留运行中的内核和一套可用的回退内核。删除前检查版本：

```bash
uname -r
```

<details>
<summary>Fedora</summary>

```bash
rpm -q kernel-core
```

删除指定旧版本（把 `<version>` 换成实际版本号，例如 `7.2.15-100.fc43`）：

```bash
sudo dnf remove 'kernel*<version>*'
# 如安装了第三方内核模块（如 kmod-nvidia），一并删除对应版本：
sudo dnf remove 'kmod-nvidia-<version>*'
```

或者让 DNF 只保留最近的 install-only 内核：

```bash
sudo dnf remove --oldinstallonly --limit=2
```

确认删除清单不含需保留的内核或第三方模块；不要手动删 `/boot` 文件，
也不要按旧版本后缀全局卸载软件包。

</details>

<details>
<summary>Ubuntu</summary>

```bash
dpkg -l 'linux-image-*' | grep '^ii'
```

删除指定旧版本（把 `<version>` 换成实际版本号，例如 `6.8.0-45`）：

```bash
sudo apt remove --purge 'linux-image-<version>-generic'
sudo apt autoremove --purge
```

保留运行中的内核和一个确认可用的回退内核；不要手动删 `/boot` 文件。

</details>

### 检查 TTY 启动警告和报错

```bash
journalctl --list-boots
journalctl -b -p warning --no-pager
journalctl -b -p err --no-pager
journalctl -b -k -p warning --no-pager
# 查看上一次启动（如果有日志）：
journalctl -b -1 -k -p warning --no-pager
systemctl --failed
```

日志权限不足时加 `sudo`；部分固件消息不会写入 journal。

---

## 重要说明 <a id="important-notices"></a>

> [!WARNING]
> 这些配置会修改内核启动参数，仅用于排查 Linux 启动失败问题。

> [!WARNING]
> 禁用 VMD 可能会影响现有 Windows 系统。
> 更改 BIOS 设置前，请备份 EFI 分区和 Windows 恢复信息。

> [!CAUTION]
> `ventoy_grub.cfg` 和启动方案文件必须使用 **UTF-8** 编码及 LF 换行。

> [!NOTE]
> 仅在默认模式出现问题时使用 `WIMBOOT mode`。
> `WIMBOOT` 只能用于启动官方 Windows ISO 和部分 WinPE ISO。

> [!NOTE]
> 仅在默认模式出现问题时使用 `GRUB2 mode`。
> `GRUB2 mode` 只能启动包含 GRUB2 配置文件的 Linux ISO，不能用于 `Windows/WinPE/Unix`。

---

## 内核参数参考 <a id="kernel-para-reference"></a>

| 参数 | 用途 |
| - | - |
| `vmd.disable=1` | 禁用 Intel VMD 驱动 |
| `rd.driver.pre=nvme` | 提前加载 NVMe 驱动 |
| `pcie_aspm=off` | 禁用 PCIe ASPM 电源管理 |
| `intel_iommu=off` | 禁用 IOMMU |
| `pci=noaer` | 禁用 PCIe 高级错误报告 |
| `pci=nocrs` | 忽略 PCI 资源限制 |
| `nvme_core.default_ps_max_latency_us=0` | 禁用激进的 NVMe 电源状态延迟设置 |
| `modprobe.blacklist=nvidia,nouveau` | 阻止加载 NVIDIA 相关内核模块 |
| `rd.driver.blacklist=nouveau` | 仅屏蔽 nouveau，允许 NVIDIA 驱动加载 |
| `modprobe.blacklist=nouveau` | 阻止 nouveau 自动加载（作用于模块加载阶段） |
| `video=DP-1:d` | 禁用 DP-1 显示输出 |
| `video=eDP-1:e` | 启用 eDP-1 显示输出 |

### 已弃用或无效的参数

以下参数**不要**写进启动配置。它们是在 TTY 模式启动时，通过
`journalctl -b -k -p warning` 检查到的：

| 参数 | 状态 |
| :--- | :--- |
| `i915.modeset=1` | 自 Linux 6.12（2024-11）起已弃用，会打印 `i915.modeset=1 is deprecated`；更早内核虽不警告，但默认已开启 modesetting，同样不需要 |
| `xe.modeset=1` | 从来不是 Xe 驱动的有效参数，所有版本都会打印 `xe: unknown parameter 'modeset' ignored` 并忽略 |

---

## 参考资料 <a id="reference-documents"></a>

- [双系统排障（中文）](docs/dual-boot-troubleshooting-CN.md)
- [双系统排障（英文）](docs/dual-boot-troubleshooting-EN.md)
- [Ventoy Global Control Plugin](https://www.ventoy.net/en/plugin_control.html)
- [VentoyPlugson](https://www.ventoy.net/en/plugin_plugson.html)
- [Fedora：离线系统升级](https://docs.fedoraproject.org/en-US/quick-docs/upgrading-fedora-offline/)
- [Fedora：GRUB2 启动配置](https://docs.fedoraproject.org/en-US/quick-docs/grub2-bootloader/)
- [DNF5：系统升级](https://dnf5.readthedocs.io/en/latest/commands/system-upgrade.8.html)
- [DNF5：删除软件包及旧 install-only 软件包](https://dnf5.readthedocs.io/en/latest/commands/remove.8.html)
- [systemd：journalctl](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html)
- [Ubuntu](https://ubuntu.com/download)

---

## 项目元数据与许可证 <a id="metadata-license"></a>

- **作者**：[@autentisitet](https://github.com/autentisitet)
- **版本**：v1.2.0
- **许可证**：[MIT](LICENSE)
