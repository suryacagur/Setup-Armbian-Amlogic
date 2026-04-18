<div align="center">

<img src="https://upload.wikimedia.org/wikipedia/commons/b/bf/Armbianlogo.png?_=20200602095254" width="200" alt="DeskApp Logo">

# **Penyiapan Armbian untuk STB HG680P**

[![Free](https://img.shields.io/badge/MadeWithLove-AllFree-ff0000.svg)](https://github.com/suryacagur/DeleteOpenClaw)

Sebelum HG680P STB dapat digunakan sebagai mini server dengan Armbian, ada beberapa langkah penting yang harus dilakukan untuk memastikan instalasi berjalan lancar dan bebas risiko. Banyak kegagalan terjadi bukan saat instalasi, tetapi karena persiapan yang tidak memadai.

</div>

---

### PENTING!!!

_Pastikan Anda telah membuat USB/Hard Drive yang dapat di-boot untuk mini server Anda._
_Dan perangkat yang Anda gunakan adalah arsitektur arch(arm v7) atau arm64 (arm64/arm v8)._

## Mulai Cepat

### Pilih DTB yang sesuai dengan perangkat Anda

Masuk ke folder `dtb` di perangkat bootable Anda, pilih nama file `dtb` yang sesuai dengan spesifikasi perangkat Anda. Misalnya, untuk `HG680P STB`, saya akan menggunakan `meson-gxl-s905x-p212.dtb`, salin dan tempel ke root perangkat bootable Anda.

Kemudian, ganti namanya menjadi `dtb.img`, dan selesai.

### Ubah lokasi target FDT

Cari file bernama `uEnv.txt` atau `armbianEnv.txt` di root sistem bootable Anda.
Buka file tersebut, dan Anda akan melihat sesuatu seperti ini:

![Example of FDT configuration](../content/fdt.png)

Dan ubah lokasinya sesuai dengan folder DTB yang Anda pilih dalam tahap [Pilih DTB yang sesuai dengan perangkat Anda](#pilih-dtb-yang-sesuai-dengan-perangkat-anda), dan nama file juga harus sama dengan format `.dtb`, bukan `.img` lalu selesai.

### (Opsional) Memaksa sumber daya sistem kernel Linux bekerja di cgroup v1 (jika Anda menggunakan Docker, Podman, systemd)

**Informasi:** Sejak kernel 4.15, Linux telah menggunakan cgroup v2 (control groups versi 2) bukan karena perangkat lunak tidak mendukungnya, tetapi karena tumpukan sistem belum benar-benar dalam keadaan yang sepenuhnya kompatibel.

Jika Anda ingin memaksa sistem kernel bekerja di cgroup v1 lakukan langkah-langkah berikut:

1. Buka file `uEnv.txt` atau `armbianEnv.txt` seperti pada langkah [Ubah lokasi target FDT](#ubah-lokasi-target-fdt)

2. Tambahkan konfigurasi ini di akhir baris Anda dan pastikan dipisahkan dengan satu spasi:

```bash
systemd.unified_cgroup_hierarchy=0
```

Seperti milik saya baris/kode akhirnya adalah `APPEND=root=UUID=bda3d9e2-121e-48c9-a953-8fe7fc0ab010 rootflags=data=writeback rw rootwait rootfstype=ext4 console=ttyAML0,115200n8 console=tty0 no_console_suspend consoleblank=0 fsck.fix=yes fsck.repair=yes net.ifnames=0 max_loop=128 cgroup_enable=cpuset cgroup_memory=1 cgroup_enable=memory swapaccount=1 video=HDMI-A-1:1920x1080@60e plymouth.enable=0` jadi saya menambahkan `systemd.unified_cgroup_hierarchy=0` dan akan menjadi seperti ini:
`APPEND=root=UUID=bda3d9e2-121e-48c9-a953-8fe7fc0ab010 rootflags=data=writeback rw rootwait rootfstype=ext4 console=ttyAML0,115200n8 console=tty0 no_console_suspend consoleblank=0 fsck.fix=yes fsck.repair=yes net.ifnames=0 max_loop=128 cgroup_enable=cpuset cgroup_memory=1 cgroup_enable=memory swapaccount=1 video=HDMI-A-1:1920x1080@60e plymouth.enable=0 systemd.unified_cgroup_hierarchy=0` dan selesai.
