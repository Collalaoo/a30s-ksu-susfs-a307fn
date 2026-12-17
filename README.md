# A30s (SM-A307FN) — KernelSU-Next + SUSFS, збірка в GitHub Actions

Ціль: **SM-A307FN, OneUI 3 / Android 11 (R)**, ядро **Linux 4.4.302**.
Збірка відбувається тільки в GitHub Actions (твій Termux для цього не рутується і не потрібен).

## Як запустити

1. Створи на GitHub **пустий** репозиторій (напр. `a30s-ksu-susfs`).
2. Запуш туди файли з цієї папки:

   ```sh
   cd a30s-ksu-susfs
   git init && git add . && git commit -m "A30s KSU-Next + SUSFS build"
   git branch -M main
   git remote add origin https://github.com/<ТВІЙ_ЛОГІН>/a30s-ksu-susfs.git
   git push -u origin main
   ```

   Або на сторінці репо: *Add file → Upload files* — перетягни `.github/workflows/build.yml`,
   `patches/a30s_susfs_full.patch`, `README.md` (зберігаючи структуру папок).
3. Відкрий вкладку **Actions** → запуститься workflow *Build A30s KSU-Next + SUSFS*
   (або вручну: *Run workflow*). Тривалість ≈ 20–40 хв.
4. Після завершення скачай артефакти знизу сторінки рану:
   - `a30s-ksu-susfs` → `A30s_…-KSUNext-SUSFS.zip` (AnyKernel3, шиється з TWRP) і `Image`;
   - `build-log` — якщо збірка впала, дивись помилку там (перші suspects: `THREAD_INFO_IN_TASK`-dep у KSU Kconfig, сигнатури в `fs/*`).

## Що всередині / чому саме так

| Шар | Вибір | Чому |
|---|---|---|
| База ядра | `donut6150/kernel_samsung_universal7904` @ `a280263` | OneUI3 only, 4.4.302, defconfig `exynos7885-a30s_oneui_defconfig`, вже має manual hooks KSU і свій AnyKernel3; його workflow реально збирається в Actions |
| Компілятор | **gcc-4.9** із сабмодуля дерева (`prebuilts/gcc/.../aarch64-linux-android-4.9`, `Makefile: CROSS_COMPILE := …`) | Старі 4.4-дерева Samsung не люблять свіжий Clang; саме так збирає donut. Clang у workflow **не** викликається |
| KSU-драйвер | `sidex15/KernelSU-Next` гілка `legacy-susfs-v2` @ `d999a2a` | KSU-Next для non-GKI, SUSFS v2.x уже в драйвері, manual hooks (без kprobe) |
| SUSFS (kernel-side) | `patches/a30s_susfs_full.patch` | = `susfs_patch_to_4.4.patch` від JackA1ltman (SUSFS **v2.4.0**, саме під 4.4 — не 4.14/4.19) + ручні фікси під Samsung 4.4.302: `fs/namespace.c` (include + `CL_COPY_MNT_NS`), `fs/proc/base.c`, `fs/proc/task_mmu.c` (include `susfs_def.h`), `security/selinux/avc.c` (label `bypass_orig_flow:`), + `ksu_handle_newfstat_ret/fstat64_ret` у `fs/stat.c`, + `CONFIG_KSU_SUSFS=y` у defconfig |

Сигнатури VFS звірено по фактичних файлах дерева (не підставлено «з 4.14»):
`vfs_read(file, buf, count, pos)`, `vfs_getattr_nosec(path, kstat)`, `getattr(mnt, dentry, stat)`,
`generic_fillattr(inode, stat)`, `ksu_handle_vfs_read(struct file **, char __user **, size_t *, loff_t **)`,
`ksu_handle_execveat(int *, struct filename **, void *, void *, int *)` — збігаються з хуками дерева і драйвера sidex.

⚠️ Примітки по сумісності:
- У KSU `Kconfig` прибрано `depends on THREAD_INFO_IN_TASK` (Samsung 4.4 arm64 його не вибирає; SUSFS v2.4 тримає стан у `thread_info.flags` через `test_thread_flag`, що працює і на стеку). Якщо в логу будуть помилки саме там — це місце фіксити першим.
- `CONFIG_KSU_SUSFS` тягне майже всі SUSFS-фічи default-y. Якщо окремі не треба — прав defconfig у патчі (`SUS_PATH/SUS_MOUNT/SUS_KSTAT/TRY_UMOUNT/SPOOF_UNAME/SPOOF_CMDLINE_OR_BOOTCONFIG/HIDE_KSU_SUSFS_SYMBOLS/OPEN_REDIRECT`).

## Прошивка (на цільовому A307FN, не в Termux)

Потрібен TWRP під A307FN і розблокований завантажувач. Зроби бекап `boot`!

1. Завантаж **AnyKernel3-zip** на телефон, завантажся в TWRP.
2. *Install* → вибери zip → *Swipe*.
3. Перезавантаження в систему (перший бут довший).
4. Постав **KernelSU-Next Manager** (той самий, що й драйвер: релізи KernelSU-Next v3.x) і модуль **SUSFS for KernelSU** (sidex15/susfs4ksu-module або simonpunk ksu_module_susfs під v2) — для керування SUSFS з юзерспейсу.

Альтернатива без TWRP: стоковий `boot.img` перепакувати цим `Image`+`dtb.img`
(magiskboot/unpackbootimg). Сток для останньої R-прошивки:
**A307FNXXS4CWH1** (Android 11, secpatch 2023-08-01, CSC SEK/SER/OXM тощо),
AP `AP_A307FNXXS4CWH1_CL22825772_QB69045519_REV00_user_low_ship_meta_OS11.tar.md5` (~3.8 ГБ) — знімається з SamFw/SamFrew.
У цьому репо boot.img **не** постачається: AnyKernel3-варіант не потребує окремого boot.img
(перепаковує існуючий на пристрої).

## Статус перевірки

- ✅ Патч застосовується до свіжого дерева **без rejects** (перевірено локально на чистому клоні).
- ✅ Сумісність сигнатур VFS/хуків звірено статично (grep по дереву і драйверу).
- ⏳ Повна компіляція — тільки в Actions (у Termux немає x86-gcc-4.9/shebang-сумісності; root не потрібен ні там, ні тут). Перший ран покаже реальні помилки компілятора, якщо вони є.
