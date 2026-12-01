# CyanogenMod 10.1 · Android 4.2.2 · LG Optimus L5 E610 · QEMU 移植版

把官方 e610 的 CM10.1（安卓 4.2.2）移植进 QEMU 安卓模拟器，可正常开机并进入系统界面。

## 验收结果

| 验收项 | 结果 |
| --- | --- |
| 开机完成标志（sys.boot_completed） | 通过，值为 1 |
| 画面合成（SurfaceFlinger 可见层 + 正常交换） | 通过 |
| 截图出真图（CM 欢迎向导） | 通过 |
| 进程崩溃（无效指针 SIGSEGV） | 0 次 |

## 仓库结构

```
README.md                 本说明
docs/移植记录.md           实跑记录与关键坑位
boot/rd42c.img            可直接使用的启动镜像
scripts/00_unpack.sh      解包官方包、铺开系统树
scripts/10_fix_graphics.sh 换金鱼（goldfish）图形栈
scripts/20_rebuild_fs.sh  重建符号链接权限 + 生成 ext4 系统镜像
scripts/30_make_sdcard.py 生成 64MB FAT16 虚拟 SD 卡
scripts/40_run_emulator.sh 启动模拟器实例
scripts/mkfs_tree.py      按安装脚本重建符号链接与权限
screenshots/              CM 欢迎向导实拍
```

## 基础信息

- 源包：`cm-10.1-20130924-UNOFFICIAL-e610.zip`（139MB，AndroidFileHost）
- 系统版本：Android 4.2.2（Jelly Bean）
- 设备：LG Optimus L5（e610 / m4），ARMv7，480×320
- 运行内核：QEMU 金鱼 3.4.67（复用 CM10 4.1.2 的 api16 内核骨架）

## 三处关键差异（相对 4.1.2 的启动镜像）

### 1. 核心库清单多了两个包

4.2.2 的 BOOTCLASSPATH 含 `telephony-common.jar`、`mms-common.jar`。若沿用 4.1.2 的清单（这两项缺失），预编译进程会报 `Fatal error: java/lang/Object` 并直接中止，系统界面随后挂掉：

```
export BOOTCLASSPATH /system/framework/core.jar:/system/framework/core-junit.jar:/system/framework/bouncycastle.jar:/system/framework/ext.jar:/system/framework/framework.jar:/system/framework/telephony-common.jar:/system/framework/mms-common.jar:/system/framework/android.policy.jar:/system/framework/services.jar:/system/framework/apache-xml.jar
```

### 2. 预编译缓存目录的权限

4.2.2 会优先找 `/cache/dalvik-cache`。目录不存在或不可读时，预编译进程报 `Could not stat dex cache directory '/cache/dalvik-cache': Permission denied`，进而找不到核心类再次中止。启动脚本需要：

```
mkdir /cache/dalvik-cache 0777 system cache
chmod 0777 /cache
chmod 0777 /cache/dalvik-cache
```

### 3. 数据分区不能沿用旧版本

复用同一 AVD 会带上此前 4.3 的数据，设置库版本 98 无法降级到 95，系统服务起不来（`Can't downgrade database from version 98 to 95`）。换系统前必须清掉该 AVD 的 `userdata-qemu.img` 与 `cache.img`。

## 外部存储

4.2.2 同样采用「模拟存储」方案，需三个环境变量加 FUSE 守护进程：

```
export EXTERNAL_STORAGE /storage/sdcard0
export EMULATED_STORAGE_SOURCE /mnt/shell/emulated
export EMULATED_STORAGE_TARGET /storage/emulated
```

`on post-fs-data` 段启动 `/system/bin/sdcard /data/media /storage/sdcard0 1023 1023`，并由 `-sdcard` 挂一张 FAT16 镜像到 `/storage/sdcard1`。

## 图形栈改法

- `lib/egl` 整目录替换为金鱼 emulation 栈，补 `gralloc.goldfish.so` 与四个 enc 传输库
- 删除 `lib/hw/*msm7x27a*`、`copybit*`、`hwcomposer*`、`vendor-camera*`、`sensors.m4.so`
- 按安装脚本重建 280 条符号链接与 21 条权限

## 精简组件

模拟器无基带、无日历源、无 NFC 芯片，故移出 `Phone.apk`、`TelephonyProvider.apk`、`Mms.apk`、`CalendarProvider.apk`、`Nfc.apk`、`Tag.apk`、`Email2.apk`、`Exchange2.apk`，避免首启错误弹窗与广播重试。

## 运行

```
emulator64-arm -avd <avd名> \
 -sysdir <api16目录> -kernel kernel-qemu -ramdisk boot/rd42c.img \
 -system system.img -initdata userdata.img -sdcard sdcard.img \
 -partition-size 1024 -memory 1024 -port 5560 \
 -no-window -no-audio -gpu off -qemu -cpu cortex-a8
```

系统镜像 640MB 未随仓库分发，可用 `scripts/` 里的流程从官方包重建。

## 说明

本项目只做兼容性移植与存档，用于怀旧系统在模拟器上的研究与体验；固件版权归原厂与 CyanogenMod 项目所有。
