<div align="center">

<img src="https://upload.wikimedia.org/wikipedia/commons/b/bf/Armbianlogo.png?_=20200602095254" width="200" alt="DeskApp Logo">

# **Configuración de Armbian para STB HG680P**

[![Free](https://img.shields.io/badge/MadeWithLove-AllFree-ff0000.svg)](https://github.com/suryacagur/DeleteOpenClaw)

Antes de que el HG680P STB pueda usarse como un mini servidor con Armbian, hay varios pasos importantes que deben tomarse para asegurar una instalación fluida y sin riesgos. Muchas fallas ocurren no durante la instalación, sino debido a una preparación insuficiente.

</div>

---

### ¡IMPORTANTE!!!

_Asegúrate de haber creado un USB/Disco Duro booteable para tu mini servidor._
_Y el dispositivo que estás usando es de arquitectura arch(arm v7) o arm64 (arm64/arm v8)._

## Inicio rápido

### Elige el DTB que se adapte a tu dispositivo

Ve a la carpeta `dtb` en tu dispositivo booteable, selecciona el nombre del archivo `dtb` que coincida con las especificaciones de tu dispositivo. Por ejemplo, para el `HG680P STB`, usaré `meson-gxl-s905x-p212.dtb`, cópialo y pégalo en la raíz de tu dispositivo booteable.

Luego, cámbiale el nombre a `dtb.img`, y habrás terminado.

### Cambia la ubicación de destino de FDT

Busca un archivo llamado `uEnv.txt` o `armbianEnv.txt` en la raíz de tu sistema booteable.
Ábrelo, y verás algo como esto:

![Example of FDT configuration](../content/fdt.png)

Y cambia la ubicación según la carpeta DTB que seleccionaste en la etapa [Elige el DTB que se adapte a tu dispositivo](#elige-el-dtb-que-se-adapte-a-tu-dispositivo), y el nombre del archivo también debe ser el mismo que el formato `.dtb`, no `.img`, y listo.

### (Opcional) Forzar que los recursos del sistema del kernel Linux trabajen en cgroup v1 (si estás usando Docker, Podman, systemd)

**Información:** Desde el kernel 4.15, Linux ha estado usando cgroup v2 (control groups versión 2) no porque el software no lo admita, sino porque la pila del sistema no está realmente en un estado totalmente compatible.

Si deseas forzar que el sistema del kernel trabaje en cgroup v1, haz lo siguiente:

1. Abre el archivo `uEnv.txt` o `armbianEnv.txt` como en el paso [Cambia la ubicación de destino de FDT](#cambia-la-ubicacion-de-destino-de-fdt)

2. Agrega esta configuración al final de tu línea y asegúrate de que tenga un solo espacio:

```bash
systemd.unified_cgroup_hierarchy=0
```

Como el mío, la línea/código final es `APPEND=root=UUID=bda3d9e2-121e-48c9-a953-8fe7fc0ab010 rootflags=data=writeback rw rootwait rootfstype=ext4 console=ttyAML0,115200n8 console=tty0 no_console_suspend consoleblank=0 fsck.fix=yes fsck.repair=yes net.ifnames=0 max_loop=128 cgroup_enable=cpuset cgroup_memory=1 cgroup_enable=memory swapaccount=1 video=HDMI-A-1:1920x1080@60e plymouth.enable=0` así que añadí `systemd.unified_cgroup_hierarchy=0` y quedará así:
`APPEND=root=UUID=bda3d9e2-121e-48c9-a953-8fe7fc0ab010 rootflags=data=writeback rw rootwait rootfstype=ext4 console=ttyAML0,115200n8 console=tty0 no_console_suspend consoleblank=0 fsck.fix=yes fsck.repair=yes net.ifnames=0 max_loop=128 cgroup_enable=cpuset cgroup_memory=1 cgroup_enable=memory swapaccount=1 video=HDMI-A-1:1920x1080@60e plymouth.enable=0 systemd.unified_cgroup_hierarchy=0` y ya está.
