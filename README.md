# FanchmWrt-SG350H（ZWRT + FanchmWrt FCM 补丁）

面向 **星网锐捷 SG350H**（中兴 ZX279133，XG-PON 光猫；兼容 SG351 / SG350 v1.1）的 OpenWrt 系固件源码树：

- 基础：`fxfall/ZWRT` `next`（ImmortalWrt `openwrt-25.12` + **Linux 7.3.9**，提交 `83c8ddb`）
- 功能：合入 [FanchmWrt](https://github.com/fanchmwrt/fanchmwrt) 的 FCM 补丁集（做法参考 [destan19/zwrt-g100s-fcm](https://github.com/destan19/zwrt-g100s-fcm)）
- 构建：GitHub Actions 自动编译（`.github/workflows/build-sg350h-fcm.yml`）

> 说明：FanchmWrt 官方仓库本身不含 ZTE / SG350H 平台，所以本仓库是「ZWRT 的 SG350H 支持 + FanchmWrt 功能包」的合入产物，与社区 G100S 的 FCM 做法一致。
> 上游 ZWRT 的完整说明（硬件加速架构、全机型列表等）保留在 [README.ZWRT.md](README.ZWRT.md)。

---

## 固件特性

### FanchmWrt 功能（FCM 补丁）
- 内核/用户态引擎：`fwxd`、`kmod-fwx`（fwx.ko）、`libfwx_common`
- 15 个 LuCI 应用：`luci-app-fwx-appfilter`（应用过滤）、`dashboard`、`dashboard-setting`、`feature`、`mac-blacklist`、`macfilter`、`network`、`record`、`record-whitelist`、`resources`、`session-stat`（会话数统计）、`system`、`traffic-stat`（流量统计）、`user`（终端管理）、`user-record`
- `luci-theme-fanchmwrt` 主题、`luci-app-harbor-file` 文件管理（源码已打包，默认未选装）
- 默认主机名 / 默认 SSID：`zwrt-fcm`

### ZWRT 原生能力（SG350H / ZX279133）
- NPU 硬件加速：`nf_flow_table → fnoffload → npu` 三层卸载、`kmod-npu-tun`（TUN XDP 直通）
- 原生 PON 管理：`luci-app-zte-pon` + `zte-pon-tools`（O1–O5 状态、光功率 DDM、BOSA 校准、OMCI、LOID/注册密码、**PON SN 修改**、**PON MAC 修改**）
- NPU Smart SQM：`npu-qos`、`sqm-npu-policy`、`luci-app-zte-sqm`（应用识别/限速/配额）
- `zte-core`、`zx-sec-ctl`、BTTL SEC 硬件加解密等
- 中文界面（`luci-i18n-*-zh-cn`），359 个软件包

---

## 下载固件

**方式 1：Releases**（推荐）—— 本仓库 Releases 页直接下载固件附件。

**方式 2：Actions Artifacts** —— Actions → 最近一次成功的 `Build FanchmWrt-SG350H (ZWRT + FCM)` → Artifacts → `fanchmwrt-sg350h-<run号>.zip`（保留 30 天）。

产物说明（`bin/targets/zte/zx279133/`）：

| 文件 | 说明 |
|---|---|
| `zwrt-zte-zx279133-star_sg350h-squashfs-sysupgrade.bin` | **正式固件**，`sysupgrade` 刷写（32 MiB FIT kernel 槽 + 211 MiB 共享 UBI） |
| `zwrt-zte-zx279133-star_sg350h-initramfs.itb` | RAM 启动镜像，首次从原厂固件刷入时经 TFTP 引导 |
| `zwrt-zte-zx279133-rootfs.cpio.gz` | 根文件系统 cpio |
| `zwrt-zte-zx279133-star_sg350h.manifest` | 已装软件包清单 |
| `sha256sums` / `SHA256SUMS.txt` | 校验值 |

已发布固件 SHA256：

```
46ce9add2c4ed99247d3c34a5d1a3fcf1ef3a15706ef834624077fad186ae15b  zwrt-zte-zx279133-star_sg350h-squashfs-sysupgrade.bin
90686d7cb89d1790e4396cfd9f079b661556201db7c0d4eeb97ed2ac4d0d96b2  zwrt-zte-zx279133-star_sg350h-initramfs.itb
```

---

## 从源码构建

### GitHub Actions（推荐）
- 在 Actions 页手动 **Run workflow**（`workflow_dispatch`），或 push 到 `main` 自动触发；
- 工作流：`.github/workflows/build-sg350h-fcm.yml`；`ubuntu-latest` 4 核，实测约 60–70 分钟；
- 工作流已内置：释放磁盘空间、安装全部编译依赖、`feeds update/install`、修正 mosquitto 2.0.23 过期 `PKG_HASH`、写入 `star_sg350h` 配置、`make download`、`make -j4`、上传 Artifacts。

### 本地 Linux（Debian / Ubuntu）
```bash
# 1) 安装依赖（同 ZWRT README 的依赖列表）
sudo apt update && sudo apt install -y ack antlr3 asciidoc autoconf automake autopoint binutils bison \
  build-essential bzip2 ccache clang cmake cpio curl device-tree-compiler ecj fastjar flex gawk gettext \
  gcc-multilib g++-multilib git gnutls-dev gperf haveged help2man intltool lib32gcc-s1 libc6-dev-i386 \
  libelf-dev libglib2.0-dev libgmp3-dev libltdl-dev libmpc-dev libmpfr-dev libncurses-dev libpython3-dev \
  libreadline-dev libssl-dev libtool libyaml-dev libz-dev lld llvm lrzsz mkisofs msmtp nano ninja-build \
  p7zip p7zip-full patch pkgconf python3 python3-pip python3-ply python3-docutils python3-pyelftools \
  qemu-utils re2c rsync scons squashfs-tools subversion swig texinfo uglifyjs upx-ucl unzip vim wget \
  xmlto xxd zlib1g-dev zstd

# 2) 拉取 feeds，并修正 mosquitto 过期 hash
./scripts/feeds update -a
./scripts/feeds install -a
sed -i 's/47d66fc98d9f8714bdc700dfe690dbe80c9fbe93c00a21b04dc61d00e1667b34/dc815cbd9f27db2fa7fcb06390f7ec1d65b5300827f4c1c7402e62ce9cfd5660/' \
  feeds/packages/net/mosquitto/Makefile

# 3) 配置机型并编译
cat > .config <<'EOF'
CONFIG_TARGET_zte=y
CONFIG_TARGET_zte_zx279133=y
CONFIG_TARGET_zte_zx279133_DEVICE_star_sg350h=y
EOF
make defconfig
make download -j$(nproc)
make -j$(nproc)
# 产物：bin/targets/zte/zx279133/
```

---

## 刷机提示（SG350H / ZX279133）

1. **原厂 → 本固件**：拆机接 3.3V TTL（115200 8N1，**不接 VCC**）→ 开机打断 U-Boot → 电脑网卡设为 `192.168.1.100` → 从 2.5G 网口 TFTP 加载 `initramfs.itb` 启动到内存 → 进入 RAM 系统后用 `sysupgrade` 刷入 `squashfs-sysupgrade.bin`。
2. **已是 ZWRT / 本固件**：直接 `sysupgrade` 升级。
3. 分区红线与详细教程以 ZWRT 仓库 `docs/README.md` 的 SG350H 章节为准；刷机有风险，请先确认硬件版本（SG350H / SG351 / SG350 v1.1）。
4. SN / MAC 修改：LuCI → **网络 → PON Access → Parameters**（PON Serial Number / PON MAC Address，留空使用出厂值）。

---

## 本仓库相对上游 ZWRT `next` 的改动

- 新增 `package/fcm/`：`fwx`、`fwxd`、`libfwx_common`、`luci-app-harbor-file`、`luci-theme-fanchmwrt`
- 新增 `target/linux/zte/patches-7.3/953-nf-contrack-fwx.patch`（`struct nf_conn` 扩展 `fwx_data` 及 conntrack 钩子）
- `feeds.conf.default` 增加 `fanchmwrt-packages` 源（pin `59c6b96`）
- `include/target.mk`：`DEFAULT_PACKAGES.router` 增加 FanchmWrt 相关包与常用 LuCI 插件
- `target/linux/zte/Makefile`：`DEVICE_TYPE:=basic` → `router`（使 `DEFAULT_PACKAGES.router` 对 ZTE 生效）
- `package/base-files`：主机名 `zwrt-fcm`、sysupgrade 保留 `/etc/fwxd` 等、apk 源过滤
- `package/network/...`：默认 SSID `zwrt-fcm`、uhttpd 并发/超时放宽、firewall4 默认流卸载开关
- 新增 `.github/workflows/build-sg350h-fcm.yml`；移除原 ZWRT 的 CI 工作流
- CI 内修正 mosquitto 2.0.23 过期 `PKG_HASH`

---

## 致谢与许可

- 基础：[fxfall/ZWRT](https://github.com/fxfall/ZWRT)、[ImmortalWrt](https://github.com/immortalwrt/immortalwrt)、[OpenWrt](https://openwrt.org/)
- FanchmWrt 功能：[fanchmwrt/fanchmwrt](https://github.com/fanchmwrt/fanchmwrt)、[fanchmwrt/fanchmwrt-packages](https://github.com/fanchmwrt/fanchmwrt-packages)
- 合入参考：[destan19/zwrt-g100s-fcm](https://github.com/destan19/zwrt-g100s-fcm)
- 许可：GPL-2.0（及各组件原始许可）
