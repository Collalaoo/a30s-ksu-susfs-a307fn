# SM-A307FN (Galaxy A30s) — KernelSU-Next + SUSFS (GitHub Actions build)

Builds a flashable AnyKernel3 kernel zip for **Samsung Galaxy A30s SM-A307FN/DS** (OneUI 3.1 / Android 11, stock kernel `4.4.177-22825772`) with **KernelSU-Next** (manual hooks) + **SUSFS v2.4.0**. Build runs on GitHub Actions.

## Target / specs

| Item | Value |
|---|---|
| Device | Samsung Galaxy A30s **SM-A307FN/DS** (exynos7904 / universal7885) |
| Stock ROM / Android | OneUI 3.1 / Android 11 (R), firmware `A307FNXXS4CWH1` (`RP1A.200720.012.A307FNXXS4CWH1`, bootloader v4, security patch 2023-08-01, CSC XEO) |
| Stock kernel version | `4.4.177-22825772 #1 Mon Aug 7 10:35:38 +07 2023` (SELinux Enforcing) |
| Kernel base source | [`topser9/kernel_samsung_universal7885`](https://github.com/topser9/kernel_samsung_universal7885) @ `ae3bd5aef8fd81bff8c8807fa9a16ef47970b9c3` (4.4.177, R) |
| Defconfig | `arch/arm64/configs/exynos7885-a30s_oneui_defconfig` |
| Toolchain | In-tree Samsung gcc 4.9 prebuilts (`prebuilts/gcc/linux-x86/aarch64/aarch64-linux-android-4.9`, `CC=ccache $(CROSS_COMPILE)gcc`) — not Clang |
| KSU driver | [`sidex15/KernelSU-Next`](https://github.com/sidex15/KernelSU-Next) `legacy-susfs-v2` @ `d999a2aff11575c6e2f520129ecffb7c6058fb02` (manual hooks) |
| SUSFS (kernel side) | [`JackA1ltman/NonGKI_Kernel_Build_2nd`](https://github.com/JackA1ltman/NonGKI_Kernel_Build_2nd) `susfs_patch_to_4.4.patch` (SUSFS v2.4.0 for Linux 4.4), vendored as `patches/a30s_177_susfs_ksu.patch` with Samsung 4.4.177 fixes (`TRY_UMOUNT` off — not implemented in the 4.4 SUSFS port) |
| Hooks (manual) | `ksu_handle_execveat` (fs/exec.c), `ksu_handle_faccessat` (fs/open.c), `ksu_handle_vfs_read` (fs/read_write.c), `ksu_handle_stat` (fs/stat.c), `ksu_handle_sys_reboot` (kernel/reboot.c) |
| Output | `A307FN-4.4.177-KSUNext-SUSFS-AnyKernel3.zip` (AnyKernel3: `Image` + `dtb.img`) + build log artifact |

## How to build (GitHub Actions)

1. Push this repo to GitHub (branch `main`).
2. Open **Actions** → **Build A30s (SM-A307FN OneUI3 R) KSU-Next + SUSFS (4.4.177)** → run / wait for push run.
3. Download artifact `a30s-a307fn-ksu-susfs` (flashable zip + Image/dtb.img). Download `build-log` on failure.

## Flashing (on device)

- Requires unlocked bootloader and TWRP for SM-A307FN. **Back up your current boot image first.**
- Flash `A307FN-4.4.177-KSUNext-SUSFS-AnyKernel3.zip` in TWRP and reboot.
- Install a matching **KernelSU-Next Manager** (v3.x) and, for userspace SUSFS control, a SUSFS module compatible with kernel-side SUSFS v2.4.0.
- Alternative (no TWRP): repack your stock `boot.img` with the built `Image` + `dtb.img` (magiskboot/unpackbootimg).

## Status / risks

- Patch applies cleanly to the pinned base (`git apply --check` verified locally). **No full compilation or boot test was performed in this environment**; real validation is the Actions run and device test.
- Samsung 4.4 trees are sensitive to toolchain/config drift; if Actions fails, check `build-log` first.
- Rooting modifies system security; keep a known-good boot backup.

## Repositories / sources used

- Kernel base: https://github.com/topser9/kernel_samsung_universal7885 (`ae3bd5ae`, Linux 4.4.177)
- KernelSU-Next (legacy-susfs branch): https://github.com/sidex15/KernelSU-Next (`d999a2af`)
- SUSFS 4.4 kernel patch source: https://github.com/JackA1ltman/NonGKI_Kernel_Build_2nd (`Patches/Patch/susfs_patch_to_4.4.patch`)
- AnyKernel3 template: https://github.com/osm0sis/AnyKernel3 (packaged at build time)

## License / compliance note

- This repository (workflow/patch packaging/docs) is distributed under the **GNU GPL v3.0** text in `LICENSE`.
- The upstream Linux kernel base is licensed under **GPL-2.0-only** (see its `COPYING`); upstream kernel files remain under their original licenses.
- KernelSU-Next declares **GPL-3.0**. Combining GPL-3.0 code with a GPL-2.0-only kernel creates a licensing compatibility question for the resulting binary distribution. **I cannot confirm this combination is legally redistributable as a compiled image;** this repo is provided as build scripts/patches for personal/device-owner use. Review licenses and consult appropriate counsel before redistribution.
