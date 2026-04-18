<div align="center">

<img src="https://upload.wikimedia.org/wikipedia/commons/b/bf/Armbianlogo.png?_=20200602095254" width="200" alt="DeskApp Logo">

# **Configuration d'Armbian pour STB HG680P**

[![Free](https://img.shields.io/badge/MadeWithLove-AllFree-ff0000.svg)](https://github.com/suryacagur/DeleteOpenClaw)

Avant que le HG680P STB puisse être utilisé comme mini serveur avec Armbian, plusieurs étapes importantes doivent être suivies pour garantir une installation fluide et sans risque. De nombreux échecs ne se produisent pas pendant l'installation, mais en raison d'une préparation insuffisante.

</div>

---

### IMPORTANT !!!

_Assurez-vous d'avoir créé une clé USB/disque dur amorçable pour votre mini serveur._
_Et que l'appareil que vous utilisez est de l'architecture arch(arm v7) ou arm64 (arm64/arm v8)._

## Démarrage rapide

### Choisissez le DTB qui convient à votre appareil

Allez dans le dossier `dtb` de votre périphérique amorçable, sélectionnez le nom de fichier `dtb` qui correspond aux spécifications de votre appareil. Par exemple, pour le `HG680P STB`, j'utiliserai `meson-gxl-s905x-p212.dtb`, copiez-le et collez-le à la racine de votre périphérique amorçable.

Ensuite, renommez-le en `dtb.img`, et c'est fini.

### Modifiez l'emplacement cible du FDT

Recherchez un fichier nommé `uEnv.txt` ou `armbianEnv.txt` à la racine de votre système amorçable.
Ouvrez-le, et vous verrez quelque chose comme ceci :

![Example of FDT configuration](../content/fdt.png)

Et modifiez l'emplacement en fonction du dossier DTB que vous avez sélectionné à l'étape [Choisissez le DTB qui convient à votre appareil](#choisissez-le-dtb-qui-convient-à-votre-appareil), et le nom du fichier doit également être le même que le format `.dtb`, pas `.img`, puis c'est fait.

### (Optionnel) Forcer les ressources système du noyau Linux à fonctionner en cgroup v1 (si vous utilisez Docker, Podman, systemd)

**Information :** Depuis le noyau 4.15, Linux utilise cgroup v2 (control groups version 2) non pas parce que le logiciel ne le supporte pas, mais parce que la pile système n'est pas encore vraiment dans un état totalement compatible.

Si vous souhaitez forcer le système du noyau à fonctionner en cgroup v1, procédez comme suit :

1. Ouvrez le fichier `uEnv.txt` ou `armbianEnv.txt` comme dans l'étape [Modifiez l'emplacement cible du FDT](#modifiez-lemplacement-cible-du-fdt)

2. Ajoutez cette configuration à la fin de votre ligne et assurez-vous qu'elle est séparée par un seul espace :

```bash
systemd.unified_cgroup_hierarchy=0
```

Comme la mienne, la ligne/le code final est `APPEND=root=UUID=bda3d9e2-121e-48c9-a953-8fe7fc0ab010 rootflags=data=writeback rw rootwait rootfstype=ext4 console=ttyAML0,115200n8 console=tty0 no_console_suspend consoleblank=0 fsck.fix=yes fsck.repair=yes net.ifnames=0 max_loop=128 cgroup_enable=cpuset cgroup_memory=1 cgroup_enable=memory swapaccount=1 video=HDMI-A-1:1920x1080@60e plymouth.enable=0` donc j'ai ajouté `systemd.unified_cgroup_hierarchy=0` et cela donnera :
`APPEND=root=UUID=bda3d9e2-121e-48c9-a953-8fe7fc0ab010 rootflags=data=writeback rw rootwait rootfstype=ext4 console=ttyAML0,115200n8 console=tty0 no_console_suspend consoleblank=0 fsck.fix=yes fsck.repair=yes net.ifnames=0 max_loop=128 cgroup_enable=cpuset cgroup_memory=1 cgroup_enable=memory swapaccount=1 video=HDMI-A-1:1920x1080@60e plymouth.enable=0 systemd.unified_cgroup_hierarchy=0` et c'est fini.
