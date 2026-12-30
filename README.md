# 概述

面向 Rockchip RK3576 / RK3588 系列板卡的 Ubuntu 体验，提供预制服务器版与桌面版镜像，开机即用。

支持的硬件：

- **RK3576**：LubanCat-3、LubanCat-3IO
- **RK3588**：LubanCat-4、LubanCat-4IO、LubanCat-5、LubanCat-5-V2、LubanCat-5IO

## 主要特性

- **系统**：Ubuntu 26.04（resolute）
- **内核**：Linux 6.1.172（Rockchip BSP，PREEMPT_RT）
- **桌面**：GNOME + GDM3，默认启用 Wayland 会话，内置中文语言包
- **图形**：Mesa 26.2.3（Panfrost / PanVK），OpenGL ES 与 Vulkan 硬件加速
- **视频**：Rockchip MPP 硬解；Chromium 流畅播放 4K YouTube，MPV / GStreamer 4K 播放
- **NPU**：内置 RKNPU2 Runtime 2.3.0、`rknn_common_test` 及 RK3576/RK3588 模型
- **系统信息**：内置 `ebf-config`，一键查看板卡、SoC、内核、GPU/CPU/NPU/VPU、MPP、RKMPP、RKRGA、Chromium、eMMC、网络等状态

# 获取与校验

1. 从发布页或提供的下载源获取对应版本的镜像（桌面版/服务器版）。
2. 镜像文件名格式为：`ubuntu-<版本>-<desktop|server>-arm64-lubancat-generic-<rk3576|rk3588>.img.xz`。
3. 下载后可校验 SHA256：
   ```bash
   sha256sum -c ubuntu-26.04-desktop-arm64-lubancat-generic-rk3576.img.xz.sha256
   ```

# 安装

> 以下以 RK3576 镜像 `ubuntu-26.04-desktop-arm64-lubancat-generic-rk3576.img.xz` 为例；RK3588 请替换为 `lubancat-generic-rk3588` 对应镜像。

## SD 卡

1. 推荐使用 Rufus（免安装、小体积）。其他版本可从 https://rufus.ie/zh/ 获取。
2. 打开 Rufus，选择 SD 卡与镜像（可直接选择 `.xz`），开始写入，等待完成。
3. 也可以使用命令行写入：
   ```bash
   xz -dc ubuntu-26.04-desktop-arm64-lubancat-generic-rk3576.img.xz \
     | sudo dd of=/dev/sdX bs=4M status=progress
   sync
   ```
   请用 `lsblk` 确认 `/dev/sdX` 为目标 SD 卡设备。

## eMMC 启动

1. 用 RKDevTool 进入 maskrom 模式。
2. 选择“下载镜像”：`boot` 选择对应 SoC 的 `MiniLoaderAll.bin`（RK3576 或 RK3588）；`system` 选择解压后的 `.img`。
3. 勾选“强制按地址写”，点击执行，等待完成。

## NVMe 启动

- 方案 A（先从 SD 卡启动系统，再写入 NVMe）：
  ```bash
  xz -dc ubuntu-26.04-desktop-arm64-lubancat-generic-rk3576.img.xz \
    | sudo dd of=/dev/nvme0n1 bs=4M status=progress
  sync
  ```
  如需从 NVMe 启动，还需保证 eMMC 上有引导程序（以 RK3576 为例，实际设备请用 `lsblk` 确认）：
  ```bash
  sudo u-boot-install /dev/mmcblk0
  ```
- 方案 B（从已启动系统直接写 NVMe，流程同上）。
- 停止 NVMe 启动（清除分区）：
  ```bash
  sudo dd if=/dev/zero of=/dev/nvme0n1 bs=8M count=1
  ```

# 登录信息

- 预设账户：用户 `cat` / 密码 `temppwd`
- 支持 HDMI 与串口登录。

# 查看系统信息

板端内置 `ebf-config` 命令，可在终端或 SSH 中直接运行，查看当前系统与硬件状态：

```bash
ebf-config
```

输出内容包括：

- 板卡型号、SoC、Ubuntu 版本、内核版本及构建日期
- 设备树、GPU/Mesa 版本
- CPU/GPU/NPU/MPP/DDR 当前频率与最大频率
- MPP 版本、VPU 硬件与负载、NPU 驱动版本
- FFmpeg 版本、RKMPP 编解码能力、RKRGA 滤镜支持
- Chromium 版本及 RKMPP 支持情况
- eMMC 容量与根分区使用率、网口连接状态与速率

示例输出（RK3576 LubanCat-3IO）：

```text
板卡型号:     EmbedFire LubanCat-3IO
SoC:          RK3576
Ubuntu 版本:  26.04 (resolute)
内核版本:     6.1.172
设备树:       rk3576-lubancat-3io.dtb
GPU:          Mali-G52 MC3 (Panfrost)
Mesa 版本:    26.2.3
CPU 频率:     A53×4  2016 MHz（最大 2016 MHz）
              A72×4  2208 MHz（最大 2208 MHz）
GPU 频率:     900 MHz（最大 900 MHz）
NPU 频率:     950 MHz（最大 950 MHz）
DDR 频率:     528 MHz（最大 1848 MHz）
MPP 版本:     1.5.0
VPU 硬件:     RKVDEC / RKJPEGD / RKVENC / RKJPEGE / IEP2
NPU 驱动:     0.9.8
RKMPP 解码:   av1 h263 h264 hevc mjpeg mpeg1 mpeg2 mpeg4 vp8 vp9
RKMPP 编码:   h264 hevc mjpeg
RKRGA 滤镜:   overlay scale vpp
浏览器版本:   Chromium 151.0.7922.169（支持 rkmpp）
eMMC:         29.3G，根分区已用 40%（11G / 29G）
网口:         2 个
```

# 编译

## 分支说明

仓库提供以下分支，按目标系统和内核类型选择：

| 分支 | 系统 | 说明 |
| --- | --- | --- |
| `26.04-panfrost` | Ubuntu 26.04 | 标准内核 |
| `26.04-panfrost-rt63` | Ubuntu 26.04 | PREEMPT_RT 6.3 实时内核 |
| `24.04-panfrost` | Ubuntu 24.04 | 标准内核 |
| `24.04-panfrost-rt63` | Ubuntu 24.04 | PREEMPT_RT 6.3 实时内核 |
| `22.04-panfrost` | Ubuntu 22.04 | 标准内核 |
| `22.04-panfrost-rt63` | Ubuntu 22.04 | PREEMPT_RT 6.3 实时内核 |

## 安装依赖

```bash
sudo apt-get install -y build-essential gcc-aarch64-linux-gnu bison \
qemu-user-static qemu-system-arm u-boot-tools binfmt-support python-is-python3 \
fdisk debootstrap flex libssl-dev bc rsync kmod cpio xz-utils fakeroot parted \
udev dosfstools uuid-runtime git-lfs device-tree-compiler python3
```

### 配置 ARM64 跨架构构建环境

在 x86_64/amd64 主机上构建 ARM64 rootfs 前，需要启用 QEMU binfmt：

```bash
sudo update-binfmts --enable qemu-aarch64
update-binfmts --display qemu-aarch64
```

确认输出中包含 `qemu-aarch64 (enabled)`，构建脚本会通过 binfmt 执行 ARM64 程序。

## 获取源码

```bash
git clone -b 26.04-panfrost-rt63 https://github.com/erd-yunmu/ubuntu-ebf-rk3588.git
cd ubuntu-ebf-rk3588
git lfs fetch && git lfs checkout
```

## 构建镜像

### 选择目标平台

首次使用先交互式选择板卡平台，结果保存在 `build/.board`，之后构建不用再指定：

```bash
sudo ./build.sh config
```

界面会列出 `config/boards/` 下所有平台配置：

```
可选的板卡配置：
  1) [rk3576] lubancat-generic-rk3576 (LubanCat RK3576 Universal)
  2) [rk3588] lubancat-generic-rk3588 (LubanCat RK3588 Universal)
请选择板卡 [1-2] (q/exit 退出):
```

输入编号回车即保存；输入 `q` 或 `exit` 取消并退出。

### 构建

```bash
sudo ./build.sh all          # 全量构建：内核 + U-Boot + rootfs + 镜像
sudo ./build.sh kernel       # 仅编译内核
sudo ./build.sh uboot        # 仅编译 U-Boot
sudo ./build.sh clean        # 删除 build 目录
```

也可以跳过 `config`，直接指定平台：

```bash
sudo ./build.sh -b lubancat-generic-rk3576
sudo ./build.sh -b lubancat-generic-rk3588
```

常用命令（等价短选项写在同一行）：

| 命令 | 说明 |
| --- | --- |
| `board, -b <BOARD>` | 指定目标平台 |
| `config` | 列出并保存目标平台（写入 `build/.board`） |
| `all` | 全量构建 |
| `clean, -c` | 删除 `build` 目录 |
| `kernel, -k` | 仅编译内核 |
| `uboot, -u` | 仅编译 U-Boot |
| `server, -so` | 仅构建服务器版镜像 |
| `desktop, -do` | 仅构建桌面版镜像 |
| `help, -h` | 显示帮助 |

可选平台：`lubancat-generic-rk3576`、`lubancat-generic-rk3588`。

未配置平台时执行构建会提示：

```
错误：尚未配置目标板，请先执行: sudo ./build.sh config
```

产物位于仓库根目录的 `images/`，例如：

```
images/ubuntu-26.04-desktop-arm64-lubancat-generic-rk3576.img.xz
images/ubuntu-26.04-desktop-arm64-lubancat-generic-rk3576.img.xz.sha256
```

# 单独安装内核和 U-Boot

如果只需要更新内核或 U-Boot，不必重新烧录整包镜像，可以编译出 deb 包后在板端安装。

## 编译产物

```bash
sudo ./build.sh kernel   # 生成 build/linux-image-*.deb、build/linux-headers-*.deb
sudo ./build.sh uboot    # 生成 build/u-boot-lubancat-generic-<平台>_*.deb
```

例如 RK3576：

```text
build/linux-image-6.1.172_6.1.172-1_arm64.deb
build/linux-headers-6.1.172_6.1.172-1_arm64.deb
build/u-boot-lubancat-generic-rk3576_*_arm64.deb
```

RK3588 的 U-Boot 包名为 `u-boot-lubancat-generic-rk3588_*_arm64.deb`。

## 安装内核

把编译出的内核包拷贝到板子并安装：

```bash
scp build/linux-image-*.deb build/linux-headers-*.deb cat@<板卡IP>:/tmp/

ssh cat@<板卡IP>
sudo apt install /tmp/linux-image-*.deb /tmp/linux-headers-*.deb
sudo reboot
```

安装时，`/etc/initramfs/post-update.d/zz-update-firmware` 会自动完成：

- 把 `/boot/vmlinuz-<版本>` 复制到 `/boot/firmware/vmlinuz`
- 把 `/boot/initrd.img-<版本>` 复制到 `/boot/firmware/initrd.img`
- 把 `/usr/lib/linux-image-<版本>/` 下的设备树复制到 `/boot/firmware/dtbs/`
- 把 `dtbs/rockchip/overlay` 移动到 `/boot/firmware/dtb/overlay`

如果自动更新没有生效，可在板端手动复制（`<版本>` 替换为实际内核版本）：

```bash
VER=$(ls /boot/vmlinuz-* | sort -V | tail -n1 | sed 's|.*/vmlinuz-||')
sudo cp /boot/vmlinuz-$VER /boot/firmware/vmlinuz
sudo cp /boot/initrd.img-$VER /boot/firmware/initrd.img
sudo rm -rf /boot/firmware/dtbs
sudo mkdir -p /boot/firmware/dtbs
sudo cp -r /usr/lib/linux-image-$VER/. /boot/firmware/dtbs/
if [ -d /boot/firmware/dtbs/rockchip/overlay ]; then
    sudo rm -rf /boot/firmware/dtb/overlay
    sudo mkdir -p /boot/firmware/dtb
    sudo mv /boot/firmware/dtbs/rockchip/overlay /boot/firmware/dtb/overlay
fi
sync
sudo reboot
```

## 安装 U-Boot

以 RK3576 为例，先安装 deb 包，再写入引导介质：

```bash
scp build/u-boot-lubancat-generic-rk3576_*_arm64.deb cat@<板卡IP>:/tmp/

ssh cat@<板卡IP>
sudo dpkg -i /tmp/u-boot-lubancat-generic-rk3576_*_arm64.deb
sudo u-boot-install /dev/mmcblk0
sudo reboot
```

说明：

- `dpkg -i` 只会把新文件安装到 `/usr/lib/u-boot/`，不会自动写入磁盘，必须再执行 `u-boot-install`。
- `u-boot-install /dev/mmcblk0` 会把 `idbloader.img` 写到 32KB 偏移、把 `u-boot.itb` 写到 8MB 偏移；请先用 `lsblk` 确认 `/dev/mmcblk0` 是实际启动的 SD/eMMC 设备。
- 从 NVMe 启动、引导程序放在 eMMC 上时，同样对 eMMC 设备执行 `u-boot-install`。
- 从 SPI NOR 启动时改用：
  ```bash
  sudo u-boot-install-mtd /dev/mtdblock0
  ```
- 建议刷写前备份原 U-Boot 区域：
  ```bash
  sudo dd if=/dev/mmcblk0 of=/home/cat/uboot-backup.img bs=1M count=16
  ```

## 验证

重启后检查：

```bash
uname -a
ls -l /boot/firmware/vmlinuz /boot/firmware/initrd.img
cat /proc/cmdline
ebf-config
```

- `uname -a` 应显示新内核版本和编译时间；
- `ebf-config` 可快速查看当前内核版本、设备树及硬件状态；
- `/boot/firmware/vmlinuz` 的修改时间应与本次安装一致；
- `/proc/cmdline` 中如包含 `androidboot.fwver`，可确认 DDR/BL31/U-Boot 版本已更新；
- 系统启动、屏幕显示、网络、音频等功能正常。

> 如需一次性同时更新内核、U-Boot 和 rootfs，仍建议执行 `sudo ./build.sh all` 生成完整镜像后按“安装”章节重新烧录。

---

Ubuntu is a trademark of Canonical Ltd. Rockchip is a trademark of Fuzhou Rockchip Electronics Co., Ltd. The Ubuntu Rockchip project is not affiliated with Canonical Ltd or Fuzhou Rockchip Electronics Co., Ltd. All other product names, logos, and brands are property of their respective owners. The Ubuntu name is owned by [Canonical Limited](https://ubuntu.com/).
