# SukiSU-Nova 35207 (v3.0.1) + KPM + SUSFS v2.4.0 for iQOO Neo8 (PD2301)

适用于 vivo iQOO Neo8（型号 V2301A，代号 PD2301，SM8475）OriginOS 6 / Android 16，系统版本 `PD2301_A_16.3.17.0.W10.V000L1`。

## 版本信息

| 项目 | 版本 |
| --- | --- |
| 内核 | Linux 5.10.246-gki-g8c3d0d7851ff |
| 内核驱动 | SukiSU-Nova 35207（v3.0.1 builtin c776d8ab） |
| KPM | 已启用（CONFIG_KPM=y） |
| SUSFS | v2.4.0，内置内核 |

## 目录结构

- `AnyKernel3/`：AnyKernel3 刷机脚本模板，已适配 iQOO Neo8（`PD2301 / PD2301A / V2301A`）
- `manager-kernel/`：管理器内核端源码
- `susfs/`：SUSFS 内核补丁与源码
- `config/`：对应内核配置

## 说明

- 内核基于 vivo 官方 SM8475 Android 16 源码（16.3.17.0）。
- 管理器内核代码来自 SukiSU-Nova builtin 分支提交 `c776d8ab`，放在 `manager-kernel/`。
- SUSFS 源码位于 `susfs/kernel_patches/`，对应 `simonpunk/susfs4ksu` 的 `gki-android12-5.10` 分支。
- `config/pd2301_16.3.17.0.config` 是实际编译使用的完整内核配置。
- 已启用 KPM（CONFIG_KPM=y）与 SUSFS 内联钩子（CONFIG_KSU_SUSFS_INLINE_HOOK=y）。
- 开启的 SUSFS 功能：SUS_PATH、SUS_MOUNT、SUS_KSTAT、SUS_MAP、SPOOF_UNAME、SPOOF_CMDLINE_OR_BOOTCONFIG、OPEN_REDIRECT、HIDE_KSU_SUSFS_SYMBOLS。

## 构建提示

1. 准备 vivo `android_16.0_kernel_SM8475` 源码树。
2. 将 `manager-kernel/` 放入 `drivers/kernelsu`（或建立软链接）。
3. 应用 `susfs/kernel_patches/50_add_susfs_in_gki-android12-5.10.patch`，并复制 `susfs.c`、`susfs.h`、`susfs_def.h`。
4. 使用 `config/pd2301_16.3.17.0.config` 作为 `.config`，执行 `olddefconfig`。
5. 使用 Clang 12.0.5 / LLD 12.0.5 构建 `Image`，再把 `Image` 放入 `AnyKernel3/` 打包即可。

## 许可与致谢

- AnyKernel3：osm0sis 及贡献者（GPL-2.0）
- SukiSU-Nova：shirkneko/SukiSU（GPL-2.0）
- SUSFS：simonpunk/susfs4ksu（GPL-2.0）
- 本目录仅包含源码与脚本，不包含编译产物。
