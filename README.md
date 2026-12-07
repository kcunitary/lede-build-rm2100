# lede-build-rm2100

Redmi AC2100（RM2100）自编译 OpenWrt 构建配置，用 GitHub Actions 出包，本机不参与编译。

## 这是什么

只存**构建配置**，不存源码：

- `.config` —— 完整的 menuconfig 结果（323 KB，已展开所有默认值）
- `patches/` —— 需要打进源码树的本地补丁
- `.github/workflows/build.yml` —— 云端编译流程

源码在 workflow 里按**固定 commit** 拉取 `coolsnowwolf/lede`，6 个 feeds 也在
`Pin feeds` 步骤里钉死到已知可用的 commit。原因：feeds 更新后同一符号会出现
两份定义（`nfs-utils` 2 个、`libxml2` 3 个），`make defconfig` 会把 `.config` 里
显式写的 `=y` 悄悄改成 `not set`，包数 259→243，NFS  userspace 全部丢失。

## 方案定义（D2 精简版）

| 项目 | 选择 |
|---|---|
| 目标 | ramips / mt7621 / `xiaomi_redmi-router-ac2100` |
| 内核 | 6.18（关掉 `KERNEL_DEBUG_INFO` / `BTF` 才装得进 4 MiB kernel 分区） |
| 无线 | 开源 mt76（`kmod-mt7603` + `kmod-mt7615e` + `kmod-mt7615-firmware`） |
| 硬件加速 | `kmod-mediatek-hnat`（mt7621 子目标默认） |
| 闭源无线 | 全部关闭（`kmod-mt7603e` / `kmod-mt7615d` / `mt_wifi` / `luci-app-mtwifi`） |
| 界面 | LuCI + 简体中文 + 默认主题 `luci-theme-bootstrap` |
| 拨号 | 保留完整 PPPoE（`ppp` / `ppp-mod-pppoe` / `luci-proto-ppp`） |
| TLS 库 | 只用 mbedTLS（`libustream-mbedtls` + `wpad-basic-mbedtls`），不装 OpenSSL |
| 不含 | **全套代理栈**（`xray-core` / `luci-app-ssr-plus` / `microsocks` / `dns2tcp` / `ipt2socks` / `nping`）、iptables 旧栈、DDNS、UPnP、vsftpd、vlmcsd、WOL、ARP 绑定、定时重启、第三方主题、BPF/XDP 模块 |
| 保留 | `nlbwmon`（按主机流量统计）、`ethtool` / `htop` / `tcpdump-mini`（排障）、`ip-tiny`、`ubi-utils`（sysupgrade 必需） |
| NFS 客户端 | `kmod-fs-nfs` + `kmod-fs-nfs-v3` + `kmod-fs-nfs-v4` + `nfs-utils` + `rpcbind`（含 v3 的 portmap），可挂 NAS 共享 |

默认包集在 `patches/171-lean-default-packages.patch` 里改：lede 的
`include/target.mk` 把整套 luci 应用 + `iptables` + `ipset` + `curl` + `kmod-sched-*`
写进了 `DEFAULT_PACKAGES.router`，光在 `.config` 里写 `not set` 会被 `make defconfig`
原样加回来（实测 73 个 `not set` 被拉回 32 个），必须改默认包列表。

`dnsmasq` 用 `nftset`（`dnsmasq_full_nftset=y`）而不是 `ipset`；`luci-lib-nixio`
选 `notls` 变体。两条都为了甩掉 iptables/ipset/openssl 依赖链。

### 体积（实测，依据上一次构建产物）

| 组成 | D1（原配置） | D2（精简） |
|---|---|---|
| kernel | 3,849,379 B（3.67 MiB） | 3,829,248 B（3.65 MiB） |
| rootfs squashfs | 23,137,280 B（22.07 MiB） | 9,984,000 B（9.52 MiB） |
| sysupgrade tar | 26.99 MB | 13,825,109 B（13.19 MB） |

D1 的 rootfs 里 `xray-core` 一个包就占 11.61 MiB（整体 53%），且熵 8.00 压不动——这是这次精简的唯一主因。
D2 实测 238 包，解包合计 35.0 MiB；相对 D1 的 25.74 MiB 总镜像省了 12.6 MiB（-49%），
相对 Padavan 15.39 MB 小 14%。`nfs-utils` 与 `mount.nfs` 已在 manifest 和 squashfs 里核实。
剩余大头是 `libopenssl3` 5.23 MiB + `libstdcpp6` 2.02 MiB（解包），还能再省约 1.8 MiB。

对比现有 Padavan `RM2100_3.4.3.9-099_20261022.trx`：15.39 MB（kernel 3.83 + rootfs 14.01，
其中闭源无线驱动 5.5 MiB、samba/aria2/minidlna 约 2.2 MiB；tailscaled 不在镜像里，在 RWFS）。

## 补丁说明

`patches/170-ghs-no-header-in-bootstrap.patch`（注入 `tools/cmake/patches/`）

修 cmake 3.31 bootstrap 的一个 guard 缺失：`Source/cmake.cxx` 里
`cmGlobalGhsMultiGenerator` 的注册代码被 `#if !defined(CMAKE_BOOTSTRAP)` 排除，
但它的 `#include` 只判了 `__linux__`。头文件里的 `NewFactory()` 是 inline 定义，
会把 `cmGlobalGeneratorSimpleFactory<...>` 实例化出来，于是链接期
`undefined reference to cmGlobalGhsMultiGenerator::...`。
补丁把 include 条件补成 `... && !defined(CMAKE_BOOTSTRAP)`。

`patches/171-lean-default-packages.patch`（`git apply` 到 lede 根）

把 `include/target.mk` 的 `DEFAULT_PACKAGES.router` 裁成：

```
dnsmasq-full firewall4 nftables-json ppp ppp-mod-pppoe odhcp6c odhcpd-ipv6only
block-mount kmod-tun default-settings luci luci-proto-ipv6 luci-app-nlbwmon ca-certificates nfs-utils rpcbind kmod-fs-nfs kmod-fs-nfs-v3 kmod-fs-nfs-v4
```

NFS 也直接写进 `DEFAULT_PACKAGES.router`：只靠 `.config` 里的 `=y` 不可靠，CI 上会被
`defconfig` 悄悄改成 `not set`（实测从未解释清楚，但默认包列表是稳定的注入路径）。

`patches/172-nfs-utils-disable-nfsdctl.patch`

nfs-utils 2.8.3 默认开启 `nfsdctl`（NFS **服务端**控制工具），configure 无条件要求
`readline` 和 `libnl-3.0` 的 pkg-config 文件，而 lede 树里没有 `readline` 包 →
编译在 `configure: error: Package requirements (readline) were not met` 挂掉。
补丁给 **target** 的 `CONFIGURE_ARGS` 加 `--disable-nfsdctl`（host 参数本来就有），
客户端 `mount.nfs` 不受影响。对应上游 Makefile 行：`feeds/packages/net/nfs-kernel-server/Makefile`。

## 用法

1. Actions → `build-rm2100` → `Run workflow`（可填别的 lede commit SHA）
2. 约 1.5 小时后，在 run 页面下载 artifact `rm2100-images-N`
3. 首次安装要的是这一对：
   - `*-squashfs-kernel1.bin`
   - `*-squashfs-rootfs0.bin`
   之后的升级用 `*-squashfs-sysupgrade.bin`

构建自带的门禁（任一不过直接失败）：

- 目标板 / HNAT / `kmod-mt7615e` 必须为 `y`，闭源无线必须为关
- `KERNEL_DEBUG_INFO` / `_BTF` 必须为 `not set`（否则 kernel 超 4 MiB）
- `xray-core` / `luci-app-ssr-plus` / `luci-theme-design` 必须为关，
  `ppp` / `ppp-mod-pppoe` / `luci-proto-ppp` / `luci-theme-bootstrap` / `libustream-mbedtls` 必须为 `y`
- 产物 rootfs 必须 < 12 MiB，manifest 里不许出现代理包
- 每次构建打印 kernel/rootfs 实际字节数与最大的 15 个包

## 离线验证（2026-12-07 实测）

在 x86_64 宿主机上用 `qemu-user-static` + chroot 对 D2 镜像做了两层验证，均通过：

- **L0 静态**：uImage header/data CRC 一致；UBI 86 个 PEB（79 数据 + 2 layout + 5 预留）连续；
  `sha256sums` 9 项全对；238 包依赖闭包 0 未解析；405 个 ELF 的 `NEEDED` 库 0 缺失；
  board.d 里 ac2100 的 WAN/LAN 口划分正确；`mtkhnat.ko`/`mt76*.ko`/`nfs.ko` 齐全；无代理残留。
- **L2 功能**：宿主机起 NFS server，在 chroot 里用**镜像自己的** `/sbin/mount.nfs`（MIPS 二进制）
  分别以 `vers=4` 和 `vers=3` 挂载 `127.0.0.1:/srv/nfstest`，都成功读到测试文件内容，
  挂完已清理，宿主 `/etc/exports` 与 nfs-server/rpcbind 已恢复原状。

验证脚本：`~/.hermes/cache/scratch/verify_l0.py`（scratch 会被清理，长期保留请另存）。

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

## 后续可选

- Tailscale 不进镜像：`opkg install tailscale`（`tailscaled` 24.86 MiB 原始 / xz 6.22 MiB），
  装进 overlay（rootfs 缩小后可写区约 110 MiB）
- 要路由侧代理再单独装 `mihomo`，走 nft tproxy，不重新引入 iptables
