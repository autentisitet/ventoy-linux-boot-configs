# Ventoy Linux 启动配置

[![Ventoy Version](https://img.shields.io/badge/Ventoy-1.0.99+-blue)](https://www.ventoy.net/)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Hardware--specific-orange)
![Compatibility](https://img.shields.io/badge/Linux-Fedora%20%7C%20Ubuntu-brightgreen)

[English](README.md) | [简体中文](README_zh.md)

本仓库提供用于通过 Ventoy 启动 Linux ISO 的自定义 GRUB2 启动配置。

这些配置主要为 Linux Live 系统启动时的特定硬件兼容性问题提供解决方案，
包括 Intel VMD 存储控制器、NVIDIA 独立显卡初始化、PCIe ASPM 电源管理和 IOMMU 冲突。

这些启动方案是故障排除模板，并非适用于所有设备的通用启动配置。

---

## 目录

- [支持的 ISO 版本](#supported-iso-versions)
- [测试状态](#test-status)
- [可用启动方案](#available-boot-profiles)
- [安装方法](#installation)
- [启动验证](#boot-verification)
- [已安装 Fedora：升级与回退](#installed-fedora-upgrade-and-recovery)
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

## 测试状态 <a id="test-status"></a>

启动结果取决于具体硬件、固件设置、Ventoy 版本、ISO 构建版本和 Secure Boot 状态。
应当在下表中记录经过验证的组合，而不应假定某台设备启动成功就代表所有设备均可使用。

| 硬件 | Ventoy | ISO | 启动方案 | Secure Boot | 结果 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 填写测试机型 | 填写版本 | 填写完整 ISO | 填写方案 | 开启/关闭 | 填写结果 |

---

## 可用启动方案 <a id="available-boot-profiles"></a>

| 配置文件 | 用途 |
| :--- | :--- |
| `vmd-off.cfg` | 最小化解决方案：禁用 Intel VMD，以处理存储设备检测问题 |
| `vmd-nvidia-off.cfg` | 禁用 Intel VMD 和 NVIDIA 独立显卡初始化 |
| `vmd-nvidia-aspm-off.cfg` | 最大兼容模式：禁用 VMD、NVIDIA 独立显卡和 PCIe ASPM |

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

## 已安装 Fedora：升级与回退 <a id="installed-fedora-upgrade-and-recovery"></a>

Ventoy `.cfg` 只启动 Live ISO；以下系统命令针对**已安装的 Fedora**。

### 检查配置、系统版本与内核

```bash
# 在仓库根目录检查 Ventoy 菜单与所选方案。
cat ventoy/ventoy_grub.cfg
cat ventoy/grub/ventoy_vmd-off.cfg

# 在已安装的 Fedora 中检查：
cat /etc/os-release
cat /etc/fedora-release
uname -r
rpm -q kernel-core
cat /proc/cmdline
grep '^GRUB_CMDLINE_LINUX=' /etc/default/grub
sudo grubby --default-kernel
sudo grubby --info=ALL | grep -E '^(kernel|args)='
```

`/etc/default/grub` 是模板；`grubby --info=ALL` 显示实际启动项，首项未必是默认项。

### 升级已安装的系统

先备份数据并核对[受支持的升级路径](https://docs.fedoraproject.org/en-US/quick-docs/upgrading-fedora-offline/)。
以下是回忆的 43 到 45 升级顺序，已规范命令拼写和 `sudo`：

```bash
sudo dnf upgrade --refresh
sudo reboot
# 重启后先确认原系统版本，再下载升级包。
cat /etc/fedora-release
sudo dnf system-upgrade download --releasever=45
sudo dnf system-upgrade reboot
```

只在目标版本受支持时替换 `45`；先审核 DNF 事务。升级后检查
`cat /etc/fedora-release`、`uname -r`、`sudo grubby --default-kernel` 和 `sudo dnf check`。

### 启动旧内核与恢复旧系统版本

通用参考（本次未执行）：开机从 GRUB 选择旧内核，或确认完整路径后设置默认项：

```bash
sudo grubby --set-default '/boot/vmlinuz-<retained-kernel-version>'
sudo grubby --default-kernel
sudo reboot
```

替换占位符为本机已有内核版本。**启动旧内核不等于回退系统版本**；恢复系统版本
需要升级前备份，或重装旧版本后恢复数据。

### 删除旧内核

保留运行中的内核和一套可用的回退内核。删除前检查版本：

```bash
uname -r
rpm -q kernel-core
```

本机删除 `7.2.15-100.fc43` 及对应 NVIDIA 模块的命令：

```bash
sudo dnf remove 'kernel*7.2.15-100.fc43*' 'kmod-nvidia-7.2.15-100.fc43*'
```

通用替代命令（本次未执行）：

```bash
sudo dnf remove --oldinstallonly --limit=2
```

确认删除清单不含需保留的内核或第三方模块；不要手动删 `/boot` 文件，
也不要按旧版本后缀全局卸载软件包。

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
- **版本**：v1.0.1
- **许可证**：[MIT](LICENSE)
