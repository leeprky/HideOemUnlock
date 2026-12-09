# Hide OEM Unlock

A minimal Magisk / KernelSU / BakaSU module that hides the **OEM unlocking** toggle in **Developer Options** without disabling the underlying hardware bootloader unlock-ability (`get_unlock_ability: 1`).

## Why?

When running a rooted custom ROM with a **locked bootloader** (e.g., via [`avbroot`](https://github.com/chenxiaolong/avbroot)), keeping **OEM unlocking** enabled is strongly recommended as a recovery safety net in case a module causes a bootloop.

This module sets `ro.oem_unlock_supported` to `0` in memory at boot via `resetprop`, hiding the toggle from Settings while leaving the hardware unlock flag untouched.

## Installation

1. Download `HideOemUnlock-v1.0.zip` from Releases (or zip the module files).
2. Flash in **Magisk / KernelSU / BakaSU** -> **Modules** -> **Install**.
3. Reboot.

## Verify Safety Net is Still Active

Boot into bootloader mode (`adb reboot bootloader`) and run:

```bash
fastboot flashing get_unlock_ability
```

It should still return `1`.
