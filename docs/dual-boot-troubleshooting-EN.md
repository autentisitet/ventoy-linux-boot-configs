# Dual Boot Troubleshooting Notes

This document records common failure cases encountered during Ventoy + Linux dual boot setup.

---

## 1. Intel VMD prevents Linux installation

### Symptom

Fedora installer cannot boot normally or cannot detect storage devices.

### Root Cause

The laptop enables Intel VMD by default.

Linux boot parameters alone may not be sufficient in some cases,
because VMD is initialized before the GRUB workaround takes effect.

### Solution

Disable Intel VMD from BIOS hidden settings.

### Prevention

Before changing VMD:

- Backup Windows recovery environment.
- Export Windows BCD.
- Record current BIOS settings.

---

## 2. Fedora Live ISO compatibility issue

### Symptom

Fedora 44 ISO is not correctly recognized by some tools.

Affected tools:

- DiskGenius
- Ventoy ISO detection

### Root Cause

Newer Fedora ISO layouts may not be correctly handled by older versions of tools.

### Solution

Use a tested Fedora release or update related tools.

### Tested Versions

- Fedora 43
- Fedora 44

---

## 3. NVIDIA dGPU prevents Linux graphical boot

Handle two cases separately: the dGPU driver is not adapted yet, or the dGPU
driver is already adapted.

### 3.1 dGPU not adapted yet

#### Symptom

Linux kernel starts, but graphical interface fails to load.

#### Root Cause

The NVIDIA discrete GPU initializes early during boot and takes control of the graphics stack.

Linux cannot automatically fallback to Intel integrated graphics.

#### Solution

Blacklist both NVIDIA and nouveau modules in the boot parameters so the Intel
iGPU drives the display. Ventoy profiles: `vmd-nvidia-off.cfg`,
`vmd-nvidia-aspm-off.cfg`.

### 3.2 dGPU already adapted

#### Prerequisite

The NVIDIA driver is installed and verified with `nvidia-smi`.

#### Solution

Blacklist only nouveau and keep the NVIDIA driver loadable. Ventoy profile:
`vmd-nvidia-dgpu.cfg`; for the installed Fedora `GRUB_CMDLINE_LINUX`, see the
"NVIDIA dGPU Adaptation States" section in the README.

---

## 4. Windows boot failure after disabling VMD

### Symptom

Windows Boot Manager fails immediately after VMD is disabled.

### Root Cause

Windows storage configuration still expects the VMD controller.

The registry storage driver configuration under HKLM may still reference VMD.

### Recovery

Possible recovery methods:

- Restore Windows storage driver configuration.
- Repair Windows boot configuration.
- Restore from backup.
- Reinstall Windows system partition if recovery fails.

### Prevention

Before disabling VMD:

- Backup EFI partition.
- Backup Windows BCD.
- Create Windows recovery media.

---

## 5. Hardware shutdown issue

### Symptom

Holding the physical power button does not completely power off the machine.

### Workaround

Disconnect the power adapter, then hold the power button again for several seconds.

---

## Backup Checklist

Before dual boot installation:

- [ ] Linux GRUB configuration
- [ ] EFI partition
- [ ] Windows BCD
- [ ] Windows recovery media
- [ ] BIOS settings
