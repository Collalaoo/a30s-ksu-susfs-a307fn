# SM-A307FN (Galaxy A30s) — KernelSU-Next + SUSFS (GitHub Actions build)

Builds a flashable AnyKernel3 kernel zip for **Samsung Galaxy A30s SM-A307FN/DS** (OneUI 3 / Android 11, stock kernel `4.4.177-22825772`) with **KernelSU-Next (legacy-susfs branch)** and **SUSFS v2.4.0**. Build runs on GitHub Actions (no local Android toolchain / no root required).

## Target / specs

| Item | Value |
|---|---|
| Device | Samsung Galaxy A30s **SM-A307FN/DS** (exynos7904 / universal7885) |
| Stock ROM / Android | OneUI 3 / Android 11 (R), firmware `A307FNXXS4CWH1` (Aug 2023, bootloader v4) |
| Stock kernel version | `4.4.177-22825772` (`RP1A.200720.012.A307FNXXS4CWH1`) |
| Kernel base source | [`topser9/kernel_samsung_universal7885`](https://github.com/topser9/kernel_samsung_universal7885) @ `ae3bd5aef8fd81bff8c8807fa9a16ef47970b9c3` (4.4.177, R) |
| Defconfig | `arch/arm64/configs/exynos7885-a30s_oneui_defconfig` |
| Toolchain | Samsung gcc 4.9 prebuilts from the kernel tree (`prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9`, `CROSS_COMPILE=...aarch64-linux-android-`, `CC=ccache $(CROSS_COMPILE)gcc`) — not Clang |
| KSU driver | [`sidex15/KernelSU-Next`](https://github.com/sidex15/KernelSU-Next) `legacy-susfs-v2` @ `d999a2aff11575c6e2f520129ecffb7c6058fb02` (v3.4.0-legacy-susfs-v2, manual hooks) |
| SUSFS (kernel side) | [`JackA1ltman/NonGKI_Kernel_Build_2nd`](https://github.com/JackA1ltman/NonGKI_Kernel_Build_2nd) `Patches/Patch/susfs_patch_to_4.4.patch` (SUSFS v2.4.0 for Linux 4.4), vendored as `patches/a30s_177_susfs_ksu.patch` with Samsung 4.4.177 fixes |
| Hooks (manual) | `ksu_handle_execveat` (fs/exec.c), `ksu_handle_faccessat` (fs/open.c), `ksu_handle_vfs_read` (fs/read_write.c), `ksu_handle_stat` (fs/stat.c), plus SUSFS stat/fstat ret hooks |
| Output | `A307FN-4.4.177-KSUNext-SUSFS-AnyKernel3.zip` (AnyKernel3: `Image` + `dtb.img`) + build log artifact |

## What the patch does (Samsung 4.4.177 adaptations)

- Uses `fs/sdcardfs/r/sdcardfs.h` (Samsung versioned sdcardfs layout; `CONFIG_SDCARD_FS=y` on this tree).
- Adds SUSFS includes/defs for `fs/namespace.c` (`CL_COPY_MNT_NS`, KSU domain/zygote handling) and proc/super includes required by SUSFS v2.4.
- Adds `bypass_orig_flow` label path in `security/selinux/avc.c` for SUSFS AVC spoofing.
- Adds manual KSU hook callsites for this kernel's 4.4.177 VFS signatures.
- Enables `CONFIG_KSU*` / `CONFIG_KSU_SUSFS*` in `exynos7885-a30s_oneui_defconfig` and wires `drivers/kernelsu` into `drivers/Kconfig`/`drivers/Makefile`.
- Workflow removes `depends on THREAD_INFO_IN_TASK` from KSU Kconfig (Samsung 4.4 arm64 does not select it; SUSFS state is kept in `thread_info.flags`).

## How to build (GitHub Actions)

1. Push this repo to GitHub (branch `main`).
2. Open **Actions** → **Build A30s (SM-A307FN OneUI3 R) KSU-Next + SUSFS (4.4.177)** → run / wait for push run.
3. Download artifact `a30s-a307fn-ksu-susfs` (flashable zip + Image/dtb.img). Download `build-log` on failure.

## Flashing (on device, not in Termux)

- Requires unlocked bootloader and TWRP for SM-A307FN. **Back up your current boot image first.**
- Flash `A307FN-4.4.177-KSUNext-SUSFS-AnyKernel3.zip` in TWRP (Install → swipe) and reboot.
- Install a matching **KernelSU-Next Manager** (v3.x / legacy-susfs line) and a **SUSFS module** compatible with SUSFS v2.4.0 if you need userspace SUSFS control.
- Alternative (no TWRP): unpack your stock `boot.img` and repack with the built `Image` + `dtb.img` (magiskboot/unpackbootimg). Stock boot.img is not included here.

## Status / risks

- Patch applies cleanly to the pinned base (`git apply --check` verified locally). **No full compilation or boot test was performed in this environment**; the real build/boot validation is the GitHub Actions run and device test.
- Samsung 4.4 trees are sensitive to toolchain/config drift; if Actions fails, check `build-log` first (Kconfig deps, missing symbols, or Samsung-specific build quirks).
- SUSFS/KernelSU modify kernel attack surface; use at your own risk and keep a known-good boot backup.

## Repositories / sources used

- Kernel base: https://github.com/topser9/kernel_samsung_universal7885 (`ae3bd5ae`, Linux 4.4.177)
- GCC 4.9 prebuilts (as referenced by the kernel tree): https://github.com/donut6150/aarch64-linux-android-4.9
- KernelSU-Next (legacy SUSFS branch): https://github.com/sidex15/KernelSU-Next (`d999a2af`, v3.4.0-legacy-susfs-v2)
- SUSFS 4.4 kernel patch source: https://github.com/JackA1ltman/NonGKI_Kernel_Build_2nd (`Patches/Patch/susfs_patch_to_4.4.patch`)
- AnyKernel3 template: included in the kernel base source (`AnyKernel3/`)

## License / compliance note

- This repository (workflow/patch packaging/docs) is distributed under the **GNU GPL v3.0** text in `LICENSE`.
- The upstream Linux kernel base (`topser9/kernel_samsung_universal7885`) is licensed under **GPL-2.0-only** (see its `COPYING`: "the only valid version ... is 2"); upstream kernel files remain under their original licenses.
- KernelSU-Next and the SUSFS patch source repository declare **GPL-3.0**. Combining GPL-3.0 code with a GPL-2.0-only kernel creates a licensing compatibility question for the resulting binary distribution. **I cannot confirm this combination is legally redistributable as a compiled image;** this repo is provided as build scripts/patches for personal/device-owner use. Review licenses and consult appropriate counsel before redistribution.
