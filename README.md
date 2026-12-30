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

---

Ubuntu is a trademark of Canonical Ltd. Rockchip is a trademark of Fuzhou Rockchip Electronics Co., Ltd. The Ubuntu Rockchip project is not affiliated with Canonical Ltd or Fuzhou Rockchip Electronics Co., Ltd. All other product names, logos, and brands are property of their respective owners. The Ubuntu name is owned by [Canonical Limited](https://ubuntu.com/).
