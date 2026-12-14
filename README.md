<div align="center">

![NeoKernel banner](assets/banner.jpg)

# NeoKernel, A custom kernel for the **Samsung Galaxy S22.** (Snapdragon 8 Gen 1)

KernelSU Next and SuSFS Built-in.

![Linux](https://img.shields.io/badge/Linux-5.10.260-orange?style=flat-square)
![Android](https://img.shields.io/badge/Android-16_–_17-3ddc84?style=flat-square)
![SoC](https://img.shields.io/badge/Snapdragon-8_Gen_1-d32f2f?style=flat-square)
![KernelSU-Next](https://img.shields.io/badge/KernelSU--Next-3.4.2-black?style=flat-square)
![SuSFS](https://img.shields.io/badge/SuSFS-2.3.0-6a1b9a?style=flat-square)
![License](https://img.shields.io/badge/license-GPLv2-blue?style=flat-square)

</div>

---

## 💬 About NeoKernel
> 🇺🇸 NeoKernel is a custom kernel i built for **my own Galaxy S22** which i thought it would be a good idea to make it public so anyone could try it. Due to it being a personal project, **don't** be surprised if this repository ever get **archived, deleted or stop receiving updates in an near or far future.** Any feedback or issue reported are welcome, but **don't** expect it to be fixed fast or be actually fixed.

> 🇧🇷 O NeoKernel é um custom kernel que eu compilei para o **meu Galaxy S22** que achei que seria uma boa ideia fazer do projeto público para que qualquer pessoa pudesse testar no seu S22. Por conta de ser um projeto pessoal, **não fique surpreso se esse repositório for arquivado, apagado ou parar de receber atualizações em um futuro próximo ou distante.** Qualquer feedback ou bug reportado é bem vindo, mas **não** espere que o problema seja resolvido rapidamente ou que realmente seja corrigido.

> [!WARNING]
> **DISCLAIMER:**
>Flashing a custom kernel requires an **unlocked bootloader**,
>Make a backup if you're doing it for the first time. You do this at your own risk:
>
> * Your warranty is now void.
> * I am not responsible for bricked devices, dead SD cards,
>   thermonuclear war, or you getting fired because the alarm app failed. Please
>   do some research if you have any concerns about doing this to your device.
> * **YOU** are choosing to make these modifications, and if
>   you **point the finger at me** for messing up your device, I will laugh at you.

---

## ✨ Features

### 🔐 Built-in root + hiding
✅ **KernelSU-Next `3.4.2`** (GKI) — root built into the kernel, no boot image patching needed
✅ **SuSFS `2.3.0`** — built into the kernel, ready from the first boot with nothing extra to install (`sus_path`, `sus_mount`, `sus_kstat`, `try_umount`, `uname` spoofing...). Works with the [SuSFS Manager](https://github.com/sidex15/susfs4ksu-module) WebUI
✅ **Baseband Guard** — an LSM that blocks writes to critical partitions (modem, EFS, bootloaders) from userspace, while `boot` stays flashable

### 🌡️ Thermal
✅ **Throttling releases when the CPU cools down** — on the 8 Gen 1 the nine gold/prime temperature sensors share one cooling device, and the stock step-wise governor could only lower it to "the highest of the others minus one". After the first throttle at 85 °C, gold/prime stayed capped at **1324 / 1728 MHz** even with the CPU back at 50 °C, until a reboot. Each zone now releases from its own state, so full clocks come back as soon as the SoC cools
✅ **Throttling itself is untouched** — the 85 °C trip, the emergency trips (110–125 °C) and the hardware limits (LMH) are stock

### 💾 Storage & Memory
✅ **F2FS tuning** — shorter I/O congestion timeout, shorter urgent GC sleeps, larger fsync batches
✅ **Lower dentry/inode cache pressure** — `vfs_cache_pressure` `100 → 50`, so file metadata stays cached longer

### 🔋 Battery & Power
✅ **Right-sized alarm wakelocks** — the wakeup event lasts as long as the timer actually needs, instead of a flat 2 s
✅ **Faster freeze / thaw** — app suspend transitions no longer wait up to 20 s
✅ **Fewer PCIe PME wakeups** — power-management polling backed off 4× (the S22's modem and Wi-Fi sit on PCIe)
✅ **No redundant s2idle wakes** — suspend-to-idle is only woken on the transition that matters

### 🚀 Inherited from ZeroX
NeoKernel is built on top of **ZeroX** (its `5.10.260` tree, with ZeroX v1.1's config), so it keeps everything that kernel brought over stock:

✅ **BORE scheduler** (Burst-Oriented Response Enhancer) — favours interactive, bursty tasks
✅ **TCP BBRv3** by default
✅ **Multi-gen LRU** enabled
✅ **Boeffla wakelock blocker** (blocks nothing by default)
✅ **ThinLTO**-built image

### 🧹 Build & Image
✅ **Kernel-only installer** — only the `Image` inside the `boot` partition is replaced; `vendor_boot`, `dtbo` and the vendor modules stay stock
✅ **Same compiler as ZeroX** — Samsung/AOSP clang 12 (`r416183b`), on ZeroX v1.1's own config

---

### ⚙️ Additional patches

A subset of the **WildKernels** patch set, the same eleven NeoKernel ships on the Galaxy S10.
Individually small, aimed at latency and cache behaviour rather than throughput.

| Patch | Purpose | Touches |
|---|---|---|
| `file_struct_8bytes_align` | Align file structures for better cache locality | `include/linux/fs.h` |
| `reduce_cache_pressure` | Lower dentry/inode reclaim pressure | `fs/dcache.c` |
| `minimise_wakeup_time` | Alarm wakelock sized to the real timer, not a flat 2 s | `kernel/time/alarmtimer.c` |
| `reduce_gc_thread_sleep_time` | Shorter urgent GC sleeps for smoother UI | `fs/f2fs/gc.h` |
| `f2fs_reduce_congestion` | Lower F2FS write contention | `fs/f2fs/f2fs.h` |
| `f2fs_enlarge_min_fsync_blocks` | Larger fsync batches | `fs/f2fs/segment.h` |
| `reduce_freeze_timeout` | Faster app freeze/unfreeze transitions | `kernel/power/process.c` |
| `increase_sk_mem_packets` | Larger socket buffers for high-throughput networking | `include/net/sock.h` |
| `reduce_pci_pme_wakeups` | Fewer PCIe power-management wakeups | `drivers/pci/pci.c` |
| `avoid_extra_s2idle_wake_attempts` | Skip redundant suspend-to-idle wakes | `drivers/base/power/wakeup.c` |
| `silence_irq_cpu_logspam` | Quieter dmesg on CPU hotplug | `kernel/irq/cpuhotplug.c` |

---

> [!WARNING]
> **Made for One UI 8 – 9.0** (Android 16 – 17). **AOSP-based ROMs are untested**:
> try them only if you know how to recover from a bootloop.

---

## 📱 Supported devices

| Device | Model | Codename | Status |
|---|---|---|---|
| Galaxy S22 (Snapdragon) | SM-S901E | `r0q` | ✅ **Tested, working** (One UI 9, Android 17) |
| Galaxy S22 (Snapdragon) | SM-S901N / SM-S9010 | `r0q` | Should work, not tested yet. |

> ⚠️ **Not supported:**
> Galaxy S22 **Exynos** (SM-S901B), S22+ and S22 Ultra, and the US/Canada models
> (SM-S901U / U1 / W), whose bootloader can't be unlocked.

---

## 📦 Installation

**Requirements**
- A Galaxy S22 Snapdragon (`r0q`) with an **unlocked bootloader**, on One UI 8 – 9.0.
- A custom recovery (e.g. OrangeFox or TWRP).

**Steps**
1. Download `NeoKernel-<version>-r0q.zip` from the [Releases](../../releases) page.
2. Reboot into your custom recovery and **back up the `boot` partition**.
3. Flash the kernel zip through **ADB sideload**, or through **Install** in the recovery.
4. Reboot to system.
5. Install the [**KernelSU-Next Manager `3.4.2`**](https://github.com/KernelSU-Next/KernelSU-Next/releases/tag/v3.4.2) app to manage root.
6. *(Optional)* Install the [SuSFS Manager](https://github.com/sidex15/susfs4ksu-module/releases/latest) module to configure SuSFS from a WebUI.

> [!NOTE]
> Coming from **1.0 Beta**? SuSFS is now part of the kernel: uninstall the old
> **NeoKernel SuSFS loader** module from the KernelSU-Next manager.

> [!NOTE]
> If you get stuck on a bootloop, restore the `boot` backup from step 2 in your
> recovery. Then open an issue with your **exact model**, **firmware** and what
> happened. That goes for any problem, not just bootloops. ROM-related issues will
> **not** be considered.

## 🧱 Built from source

NeoKernel is a set of patches on top of the ZeroX kernel tree:

- **Base:** [Yoro1836/android_kernel_samsung_sm8450](https://github.com/Yoro1836/android_kernel_samsung_sm8450) (ZeroX, Samsung's S22 kernel merged with `android12-5.10-lts` up to `5.10.260`)
- **Toolchain:** Samsung/AOSP clang 12 `r416183b` (`LLVM=1 LLVM_IAS=1`)

Every change made on top of the base is summarized in
[Features](#-features) above; the full release history is in
[`docs/CHANGELOG.md`](docs/CHANGELOG.md).

The flashable zip is produced with [AnyKernel3](https://github.com/osm0sis/AnyKernel3)
(the customized installer lives in [`installer/`](installer/)).

The full, GPL-compliant kernel source, with the build script, lives in its own **[repository](https://github.com/dusklteee/android_kernel_samsung_sm8450/tree/neokernel-s22)**.

---

## 📦 Credits

- [**Yoro1836 / ZeroX**](https://github.com/Yoro1836/android_kernel_samsung_sm8450_s22) — the kernel base.
- [**Samsung Open Source**](https://opensource.samsung.com) — the S22 kernel source.
- [**KernelSU-Next**](https://github.com/KernelSU-Next/KernelSU-Next) — root solution.
- [**simonpunk/susfs4ksu**](https://gitlab.com/simonpunk/susfs4ksu) — SuSFS.
- [**sidex15/susfs4ksu-module**](https://github.com/sidex15/susfs4ksu-module) — SuSFS Manager.
- [**vc-teahouse/Baseband-guard**](https://github.com/vc-teahouse/Baseband-guard) — partition write protection.
- [**firelzrd/bore-scheduler**](https://github.com/firelzrd/bore-scheduler) — BORE scheduler.
- [**WildKernels/kernel_patches**](https://github.com/WildKernels/kernel_patches) — the low-level patch set.
- [**osm0sis/AnyKernel3**](https://github.com/osm0sis/AnyKernel3) — installer framework.

---

## 📄 License

NeoKernel is derived from the Linux kernel and is released under the
**GNU General Public License v2.0** — see [`LICENSE`](LICENSE).
