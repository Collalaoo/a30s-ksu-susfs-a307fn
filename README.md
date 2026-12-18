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

**Prerequisites:** SM-A307FN/DS on stock `A307FNXXS4CWH1` (OneUI 3.1 / Android 11, bootloader v4), unlocked bootloader, TWRP / OrangeFox for A307FN, battery charged.

1. **Back up stock boot first** (in TWRP / OrangeFox: Backup -> Boot), or keep the stock boot image from the GitHub Release (`A307FNXXS4CWH1_stock_boot.img`, SHA256 `9902804c357e2279b57b489d657bd662d2fdbdbb91a524b54dfaa09fb669e7b0`) as your restore point.
2. Copy `A307FN-4.4.177-KSUNext-SUSFS-AnyKernel3.zip` to the phone and boot into TWRP / OrangeFox.
3. In TWRP / OrangeFox: **Install** -> select the zip -> **Swipe to confirm**. Do not interrupt power/USB during flashing.
4. Reboot to system. First boot can take several minutes — wait, do not force reboot unless it exceeds ~15 minutes.
5. Install a matching **KernelSU-Next Manager** (v3.x). For userspace SUSFS control, install a SUSFS module compatible with kernel-side **SUSFS v2.4.0**. Note: `TRY_UMOUNT` is disabled in this build (not implemented by the 4.4 SUSFS port).
6. **Restore on failure:** if the phone bootloops / will not start, flash back the stock boot image (TWRP / OrangeFox: Install -> Images -> `A307FNXXS4CWH1_stock_boot.img` -> Boot partition; or Odin with the stock AP tar / Heimdall with the raw stock boot.img (`heimdall flash --BOOT A307FNXXS4CWH1_stock_boot.img`)). Full stock firmware restore: flash BL/AP/CP/CSC from the official `A307FNXXS4CWH1` package.

Alternative (no TWRP / OrangeFox): repack your stock `boot.img` with the built `Image` + `dtb.img` (magiskboot/unpackbootimg) and flash the repacked boot image.

**Warnings:**

- Unlocking the bootloader trips Samsung **Knox (0x1)** irreversibly and may void warranty. Knox/Samsung Pay/Secure Folder will not work afterwards, even after returning to stock boot.
- Unlocking the bootloader wipes user data. Back up everything before starting.
- A wrong/interrupted flash can brick the device (bootloop or hard brick). Only flash on SM-A307FN/DS with the exact stock firmware above.

## Status / risks

- The GitHub Actions build is green (see Releases / Actions artifacts), but **boot on a real device has not been verified yet** — the first device flash is your test. Keep the stock boot backup above until the system boots normally and KernelSU-Next Manager works.
- Samsung 4.4 trees are sensitive to toolchain/config drift; if Actions fails, check `build-log` first.
- Rooting modifies system security; keep a known-good boot backup.

## Disclaimer

This repository and its releases are provided **"as is", for personal-owner experimentation only, without any warranty** — express or implied, including fitness for a particular purpose, merchantability, or non-infringement. The maintainer assumes **no liability** for any damage, data loss, bricked device, tripped Knox, warranty loss, or other consequences arising from building, flashing, or using this kernel/images, regardless of cause. You are solely responsible for backups, for checking your exact device/firmware identifiers, and for deciding whether to flash. If you do not accept these risks, do not flash. All trademarks belong to their respective owners; this is an unofficial community build, not affiliated with Samsung or the KernelSU-Next/SUSFS projects.

## Repositories / sources used

- Kernel base: https://github.com/topser9/kernel_samsung_universal7885 (`ae3bd5ae`, Linux 4.4.177)
- KernelSU-Next (`legacy-susfs-v2` branch): https://github.com/sidex15/KernelSU-Next (`d999a2af`)
- SUSFS 4.4 kernel patch source: https://github.com/JackA1ltman/NonGKI_Kernel_Build_2nd (`Patches/Patch/susfs_patch_to_4.4.patch`)
- AnyKernel3 template: https://github.com/osm0sis/AnyKernel3 (packaged at build time)

## License / compliance note

- This repository (workflow/patch packaging/docs) is distributed under the **GNU GPL v3.0** text in `LICENSE`.
- The upstream Linux kernel base is licensed under **GPL-2.0-only** (see its `COPYING`); upstream kernel files remain under their original licenses.
- KernelSU-Next declares **GPL-3.0**. Combining GPL-3.0 code with a GPL-2.0-only kernel creates a licensing compatibility question for the resulting binary distribution. **I cannot confirm this combination is legally redistributable as a compiled image;** this repo is provided as build scripts/patches for personal/device-owner use. Review licenses and consult appropriate counsel before redistribution.
