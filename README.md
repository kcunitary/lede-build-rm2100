# lede-build-rm2100

Redmi AC2100（RM2100）自编译 OpenWrt 构建配置，用 GitHub Actions 出包，本机不参与编译。

## 这是什么

只存**构建配置**，不存源码：

- `.config` —— 完整的 menuconfig 结果（323 KB，已展开所有默认值）
- `patches/` —— 需要打进源码树的本地补丁
- `.github/workflows/build.yml` —— 云端编译流程

源码在 workflow 里按**固定 commit** 拉取 `coolsnowwolf/lede`，保证可复现。

## 方案定义（D1）

| 项目 | 选择 |
|---|---|
| 目标 | ramips / mt7621 / `xiaomi_redmi-router-ac2100` |
| 内核 | 6.18 |
| 无线 | 开源 mt76（`kmod-mt7603` + `kmod-mt7615e` + `kmod-mt7615-firmware`） |
| 硬件加速 | `kmod-mediatek-hnat`（`CONFIG_NET_MEDIATEK_HNAT=m`，mt7621 子目标默认） |
| 闭源无线 | 全部关闭（`kmod-mt7603e` / `kmod-mt7615d` / `mt_wifi` / `luci-app-mtwifi`） |
| 界面 | LuCI + 简体中文 |
| 附工具 | `ethtool` `tcpdump-mini` `htop` `curl` `iwinfo` |

## 补丁说明

`patches/170-ghs-no-header-in-bootstrap.patch`

修 cmake 3.31 bootstrap 的一个 guard 缺失：`Source/cmake.cxx` 里
`cmGlobalGhsMultiGenerator` 的注册代码被 `#if !defined(CMAKE_BOOTSTRAP)` 排除，
但它的 `#include` 只判了 `__linux__`。头文件里的 `NewFactory()` 是 inline 定义，
会把 `cmGlobalGeneratorSimpleFactory<...>` 实例化出来，于是链接期
`undefined reference to cmGlobalGhsMultiGenerator::...`。
补丁把 include 条件补成 `... && !defined(CMAKE_BOOTSTRAP)`。

## 用法

1. Actions → `build-rm2100` → `Run workflow`（可填别的 lede commit SHA）
2. 约 1.5–2.5 小时后，在 run 页面下载 artifact `rm2100-images-N`
3. 首次安装要的是这一对：
   - `*-squashfs-kernel1.bin`
   - `*-squashfs-rootfs0.bin`
   之后的升级用 `*-squashfs-sysupgrade.bin`

## 刷机前提

RM2100 在 Padavan 下的分区是 `Kernel` / `RootFS` / `Firmware_Stub`，
**没有** `kernel1` / `rootfs0`。所以不能从 Padavan 直接刷，
必须先回小米官方固件 → 开 SSH → `mtd write kernel1` → `mtd -r write rootfs0`。
详见 `~/.hermes/firmware/rm2100/PLAN-D-build.md`。

## 刷完的验证

```sh
lsmod | grep mtkhnat
dmesg | grep -i hnat
mount -t debugfs none /sys/kernel/debug
cat /sys/kernel/debug/hnat/hnat_stats
cat /sys/kernel/debug/hnat/all_entry      # 打流时应增长
cat /sys/kernel/debug/hnat/whnat_interface
```
