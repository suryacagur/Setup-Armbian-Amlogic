<div align="center">

<img src="https://upload.wikimedia.org/wikipedia/commons/b/bf/Armbianlogo.png?_=20200602095254" width="200" alt="DeskApp Logo">

# **适用于 STB HG680P 的 Armbian 设置**

[![Free](https://img.shields.io/badge/MadeWithLove-AllFree-ff0000.svg)](https://github.com/suryacagur/DeleteOpenClaw)

在将 HG680P STB 用作 Armbian 迷你服务器之前，需要采取若干重要步骤以确保安装顺利且无风险。许多失败不是发生在安装过程中，而是由于准备工作不足。

</div>

---

### 重要！！！

_确保您已为迷你服务器创建了可启动的 USB/硬盘。_
_并且您使用的设备为 arch(arm v7) 或 arm64 (arm64/arm v8) 架构。_

## 快速开始

### 选择适合您设备的 DTB

进入可启动设备中的 `dtb` 文件夹，选择与设备规格匹配的 `dtb` 文件名。例如，对于 `HG680P STB`，我将使用 `meson-gxl-s905x-p212.dtb`，将其复制并粘贴到可启动设备的根目录。

然后，将其重命名为 `dtb.img`，完成。

### 更改 FDT 目标位置

在可启动系统根目录中查找名为 `uEnv.txt` 或 `armbianEnv.txt` 的文件。
打开它，您将看到类似以下内容：

![Example of FDT configuration](../content/fdt.png)

并根据您在步骤 [选择适合您设备的 DTB](#选择适合您设备的-dtb) 中选择的 DTB 文件夹更改位置，文件名也必须与 `.dtb` 格式相同，而不是 `.img`，然后完成。

### （可选）强制 Linux 内核系统资源使用 cgroup v1（如果您正在使用 Docker、Podman、systemd）

**信息：** 自内核 4.15 起，Linux 已使用 cgroup v2（控制组版本 2），这不是因为软件不支持它，而是因为系统堆栈尚未完全兼容。

如果您想强制内核系统使用 cgroup v1，请执行以下步骤：

1. 打开文件 `uEnv.txt` 或 `armbianEnv.txt`，如步骤 [更改 FDT 目标位置](#更改-fdt-目标位置) 所述

2. 在该行末尾添加此配置，并确保仅用一个空格分隔：

```bash
systemd.unified_cgroup_hierarchy=0
```

例如我的最终行/代码是 `APPEND=root=UUID=bda3d9e2-121e-48c9-a953-8fe7fc0ab010 rootflags=data=writeback rw rootwait rootfstype=ext4 console=ttyAML0,115200n8 console=tty0 no_console_suspend consoleblank=0 fsck.fix=yes fsck.repair=yes net.ifnames=0 max_loop=128 cgroup_enable=cpuset cgroup_memory=1 cgroup_enable=memory swapaccount=1 video=HDMI-A-1:1920x1080@60e plymouth.enable=0`，因此我添加了 `systemd.unified_cgroup_hierarchy=0`，它将变为：`APPEND=root=UUID=bda3d9e2-121e-48c9-a953-8fe7fc0ab010 rootflags=data=writeback rw rootwait rootfstype=ext4 console=ttyAML0,115200n8 console=tty0 no_console_suspend consoleblank=0 fsck.fix=yes fsck.repair=yes net.ifnames=0 max_loop=128 cgroup_enable=cpuset cgroup_memory=1 cgroup_enable=memory swapaccount=1 video=HDMI-A-1:1920x1080@60e plymouth.enable=0 systemd.unified_cgroup_hierarchy=0`，完成。
