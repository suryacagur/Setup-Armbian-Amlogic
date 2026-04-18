<div align="center">

<img src="https://upload.wikimedia.org/wikipedia/commons/b/bf/Armbianlogo.png?_=20200602095254" width="200" alt="DeskApp Logo">

# **Armbian setup for STB HG680P**

[![Free](https://img.shields.io/badge/MadeWithLove-AllFree-ff0000.svg)](https://github.com/suryacagur/DeleteOpenClaw)

Before the HG680P STB can be used as a mini server with Armbian, there are several important steps that must be taken to ensure a smooth and risk-free installation. Many failures occur not during installation, but due to inadequate setup.

</div>

---

### IMPORTANT!!!

_Make sure you have created a bootable USB/Hard Drive for your mini server._
_And the device you are using is arch(arm v7) or arm64 (arm64/arm v8) architecture._

## Quick Start

### Choose the DTB that suits your device

Go to the `dtb` folder in your bootable device, select the `dtb` file name that matches your device's specifications. For example, for the `HG680P STB, I'll use `meson-gxl-s905x-p212.dtb`, copy and paste it into the root of your bootable device.

Then, rename it to `dtb.img`, and you're done.

### Change the FDT target location

Look for a file named `uEnv.txt` or `armbianEnv.txt` in the root of your bootable system.
Open it, and you'll see something like this:

![Example of FDT configuration](./content/fdt.png)

And change the location according to the DTB folder you selected in the stage [Choose the DTB that suits your device](#choose-the-dtb-that-suits-your-device), and the file name must also be the same as the `.dtb` format, not `.img` and you're done.

### (Optional) Force Linux kernel system resources to work in cgroup v1 (if you are using Docker, Podman, systemd)

**Information:** Since kernel 4.15, Linux has been using cgroup v2 (control groups version 2) not because the software doesn't support it, but because the system stack isn't really in a fully compatible state.

If you want to force the kernel system to work in cgroup v1 do the following steps:

1. Open the file `uEnv.txt` or `armbianEnv.txt` as in the step [Change the FDT target location](#change-the-fdt-target-location)

2. Add this configuration at the end of your line and make sure it is spaced 1 time:

```bash
systemd.unified_cgroup_hierarchy=0
```

Like mine the final line/code is `APPEND=root=UUID=bda3d9e2-121e-48c9-a953-8fe7fc0ab010 rootflags=data=writeback rw rootwait rootfstype=ext4 console=ttyAML0,115200n8 console=tty0 no_console_suspend consoleblank=0 fsck.fix=yes fsck.repair=yes net.ifnames=0 max_loop=128 cgroup_enable=cpuset cgroup_memory=1 cgroup_enable=memory swapaccount=1 video=HDMI-A-1:1920x1080@60e plymouth.enable=0` so I added `systemd.unified_cgroup_hierarchy=0` and it will be like this:
`APPEND=root=UUID=bda3d9e2-121e-48c9-a953-8fe7fc0ab010 rootflags=data=writeback rw rootwait rootfstype=ext4 console=ttyAML0,115200n8 console=tty0 no_console_suspend consoleblank=0 fsck.fix=yes fsck.repair=yes net.ifnames=0 max_loop=128 cgroup_enable=cpuset cgroup_memory=1 cgroup_enable=memory swapaccount=1 video=HDMI-A-1:1920x1080@60e plymouth.enable=0 systemd.unified_cgroup_hierarchy=0` and you're done.

---

## Closing

We hope this guide helped you set up Armbian on your HG680P STB more easily and safely. If you have any questions or issues, please return to the steps above and ensure all configuration files are correct.
