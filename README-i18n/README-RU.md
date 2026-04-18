<div align="center">

<img src="https://upload.wikimedia.org/wikipedia/commons/b/bf/Armbianlogo.png?_=20200602095254" width="200" alt="DeskApp Logo">

# **Настройка Armbian для STB HG680P**

[![Free](https://img.shields.io/badge/MadeWithLove-AllFree-ff0000.svg)](https://github.com/suryacagur/DeleteOpenClaw)

Прежде чем HG680P STB можно будет использовать в качестве мини-сервера с Armbian, необходимо выполнить несколько важных шагов, чтобы установка прошла гладко и без риска. Многие сбои происходят не во время установки, а из-за недостаточной подготовки.

</div>

---

### ВАЖНО!!!

_Убедитесь, что вы создали загрузочный USB/жесткий диск для вашего мини-сервера._
_И устройство, которое вы используете, имеет архитектуру arch(arm v7) или arm64 (arm64/arm v8)._

## Быстрый старт

### Выберите DTB, подходящий для вашего устройства

Перейдите в папку `dtb` на вашем загрузочном устройстве, выберите имя файла `dtb`, которое соответствует спецификациям вашего устройства. Например, для `HG680P STB` я буду использовать `meson-gxl-s905x-p212.dtb`, скопируйте и вставьте его в корень вашего загрузочного устройства.

Затем переименуйте его в `dtb.img`, и всё готово.

### Измените целевое расположение FDT

Найдите файл с именем `uEnv.txt` или `armbianEnv.txt` в корне вашей загрузочной системы.
Откройте его, и вы увидите что-то вроде этого:

![Example of FDT configuration](../content/fdt.png)

И измените расположение в соответствии с папкой DTB, которую вы выбрали на этапе [Выберите DTB, подходящий для вашего устройства](#выберите-dtb-подходящий-для-вашего-устройства), и имя файла должно также быть в формате `.dtb`, а не `.img`, и вы готовы.

### (Необязательно) Принудительно заставить ресурсы системы ядра Linux работать в cgroup v1 (если вы используете Docker, Podman, systemd)

**Информация:** С ядра 4.15 Linux использует cgroup v2 (контрольные группы версии 2) не потому, что программное обеспечение не поддерживает его, а потому, что стек системы ещё не полностью совместим.

Если вы хотите принудительно заставить систему ядра работать в cgroup v1, выполните следующие действия:

1. Откройте файл `uEnv.txt` или `armbianEnv.txt`, как в шаге [Измените целевое расположение FDT](#измените-целевое-расположение-fdt)

2. Добавьте эту конфигурацию в конец вашей строки и убедитесь, что она отделена одним пробелом:

```bash
systemd.unified_cgroup_hierarchy=0
```

У меня, например, окончательная строка/код выглядит так: `APPEND=root=UUID=bda3d9e2-121e-48c9-a953-8fe7fc0ab010 rootflags=data=writeback rw rootwait rootfstype=ext4 console=ttyAML0,115200n8 console=tty0 no_console_suspend consoleblank=0 fsck.fix=yes fsck.repair=yes net.ifnames=0 max_loop=128 cgroup_enable=cpuset cgroup_memory=1 cgroup_enable=memory swapaccount=1 video=HDMI-A-1:1920x1080@60e plymouth.enable=0`, поэтому я добавил `systemd.unified_cgroup_hierarchy=0`, и это будет выглядеть так:
`APPEND=root=UUID=bda3d9e2-121e-48c9-a953-8fe7fc0ab010 rootflags=data=writeback rw rootwait rootfstype=ext4 console=ttyAML0,115200n8 console=tty0 no_console_suspend consoleblank=0 fsck.fix=yes fsck.repair=yes net.ifnames=0 max_loop=128 cgroup_enable=cpuset cgroup_memory=1 cgroup_enable=memory swapaccount=1 video=HDMI-A-1:1920x1080@60e plymouth.enable=0 systemd.unified_cgroup_hierarchy=0` и всё готово.
