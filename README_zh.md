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

- [Ventoy Global Control Plugin](https://www.ventoy.net/en/plugin_control.html)
- [VentoyPlugson](https://www.ventoy.net/en/plugin_plugson.html)
- [Fedora Linux](https://fedoraproject.org/)
- [Ubuntu](https://ubuntu.com/download)

---

## 项目元数据与许可证 <a id="metadata-license"></a>

- **作者**：[@autentisitet](https://github.com/autentisitet)
- **版本**：v1.0.1
- **许可证**：[MIT](LICENSE)
