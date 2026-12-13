# 双系统故障排除说明

本文档记录了 Ventoy + Linux 双系统安装过程中遇到的常见故障案例。

---

## 1. Intel VMD 阻止 Linux 安装

### 症状

Fedora 安装程序无法正常启动或无法检测到存储设备。

### 根本原因

笔记本电脑默认启用 Intel VMD。

在某些情况下，仅启用 Linux 启动参数可能不足以解决问题，

因为 VMD 会在 GRUB 解决方法生效之前初始化。

### 解决方案

在 BIOS 隐藏设置​​中禁用 Intel VMD。

### 预防措施

更改 VMD 设置前：

- 备份 Windows 恢复环境。

- 导出 Windows BCD。

- 记录当前的 BIOS 设置。

---

## 2. Fedora Live ISO 兼容性问题

### 症状

某些工具无法正确识别 Fedora 44 ISO。

受影响的工具：

- DiskGenius

- Ventoy ISO 检测

### 根本原因

较新的 Fedora ISO 镜像可能无法被旧版本的工具正确处理。

### 解决方案

使用经过测试的 Fedora 版本或更新相关工具。

### 已测试版本

- Fedora 43

- Fedora 44

---

## 3. NVIDIA 独立显卡阻止 Linux 图形界面启动

分两种情况处理：独显驱动尚未适配，以及独显驱动已适配。

### 3.1 独显尚未适配

#### 症状

Linux 内核启动，但图形界面无法加载。

#### 根本原因

NVIDIA 独立显卡在启动过程中过早初始化并接管图形堆栈的控制权。

Linux 无法自动回退到 Intel 集成显卡。

#### 解决方案

在启动参数中同时屏蔽 NVIDIA 与 nouveau 模块，让 Intel 核显驱动显示。
对应 Ventoy 方案：`vmd-nvidia-off.cfg`、`vmd-nvidia-aspm-off.cfg`。

### 3.2 独显已适配

#### 前提

已安装 NVIDIA 驱动并通过 `nvidia-smi` 验证。

#### 解决方案

只屏蔽 nouveau，保留 NVIDIA 驱动加载。对应 Ventoy 方案：
`vmd-nvidia-dgpu.cfg`；已安装 Fedora 的 `GRUB_CMDLINE_LINUX` 参考 README
「NVIDIA 独显适配状态」一节。

---

## 4. 禁用 VMD 后 Windows 启动失败

### 症状

禁用 VMD 后，Windows 启动管理器立即失败。

### 根本原因

Windows 存储配置仍然需要 VMD 控制器。

HKLM 下的注册表存储驱动程序配置可能仍然引用 VMD。

### 恢复

可能的恢复方法：

- 恢复 Windows 存储驱动程序配置。

- 修复 Windows 启动配置。

- 从备份恢复。

- 如果恢复失败，则重新安装 Windows 系统分区。

### 预防措施

禁用 VMD 之前：

- 备份 EFI 分区。

- 备份 Windows BCD。

- 创建 Windows 恢复介质。

---

## 5. 硬件关机问题

### 症状

按住电源按钮无法完全关闭计算机。

### 解决方法

断开电源适配器，然后再次按住电源按钮几秒钟。

---

## 备份清单

双系统安装前：

- [ ] Linux GRUB 配置

- [ ] EFI 分区

- [ ] Windows BCD

- [ ] Windows 恢复介质

- [ ] BIOS 设置
