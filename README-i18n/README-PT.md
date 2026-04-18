<div align="center">

<img src="https://upload.wikimedia.org/wikipedia/commons/b/bf/Armbianlogo.png?_=20200602095254" width="200" alt="DeskApp Logo">

# **Configuração do Armbian para STB HG680P**

[![Free](https://img.shields.io/badge/MadeWithLove-AllFree-ff0000.svg)](https://github.com/suryacagur/DeleteOpenClaw)

Antes que o HG680P STB possa ser usado como um mini servidor com Armbian, há várias etapas importantes que devem ser realizadas para garantir uma instalação suave e sem riscos. Muitas falhas ocorrem não durante a instalação, mas devido à preparação inadequada.

</div>

---

### IMPORTANTE!!!

_Certifique-se de ter criado um USB/Disco Rígido inicializável para o seu mini servidor._
_E o dispositivo que você está usando é arquitetura arch(arm v7) ou arm64 (arm64/arm v8)._

## Início rápido

### Escolha o DTB que se adapta ao seu dispositivo

Vá até a pasta `dtb` no seu dispositivo inicializável, selecione o nome do arquivo `dtb` que corresponda às especificações do seu dispositivo. Por exemplo, para o `HG680P STB`, usarei `meson-gxl-s905x-p212.dtb`, copie e cole-o na raiz do seu dispositivo inicializável.

Em seguida, renomeie-o para `dtb.img`, e pronto.

### Altere o local de destino do FDT

Procure um arquivo chamado `uEnv.txt` ou `armbianEnv.txt` na raiz do seu sistema inicializável.
Abra-o, e você verá algo assim:

![Example of FDT configuration](../content/fdt.png)

E altere o local de acordo com a pasta DTB que você selecionou na etapa [Escolha o DTB que se adapta ao seu dispositivo](#escolha-o-dtb-que-se-adapta-ao-seu-dispositivo), e o nome do arquivo também deve ser o mesmo que o formato `.dtb`, não `.img`, e pronto.

### (Opcional) Forçar os recursos do sistema do kernel Linux a funcionar em cgroup v1 (se estiver usando Docker, Podman, systemd)

**Informação:** Desde o kernel 4.15, o Linux vem usando cgroup v2 (control groups versão 2) não porque o software não o suporte, mas porque a pilha do sistema não está realmente em um estado totalmente compatível.

Se você quiser forçar o sistema do kernel a trabalhar em cgroup v1, faça o seguinte:

1. Abra o arquivo `uEnv.txt` ou `armbianEnv.txt` como no passo [Altere o local de destino do FDT](#altere-o-local-de-destino-do-fdt)

2. Adicione esta configuração no final da sua linha e certifique-se de que esteja separada por um único espaço:

```bash
systemd.unified_cgroup_hierarchy=0
```

Como a minha, a linha/código final é `APPEND=root=UUID=bda3d9e2-121e-48c9-a953-8fe7fc0ab010 rootflags=data=writeback rw rootwait rootfstype=ext4 console=ttyAML0,115200n8 console=tty0 no_console_suspend consoleblank=0 fsck.fix=yes fsck.repair=yes net.ifnames=0 max_loop=128 cgroup_enable=cpuset cgroup_memory=1 cgroup_enable=memory swapaccount=1 video=HDMI-A-1:1920x1080@60e plymouth.enable=0` então adicionei `systemd.unified_cgroup_hierarchy=0` e ficará assim:
`APPEND=root=UUID=bda3d9e2-121e-48c9-a953-8fe7fc0ab010 rootflags=data=writeback rw rootwait rootfstype=ext4 console=ttyAML0,115200n8 console=tty0 no_console_suspend consoleblank=0 fsck.fix=yes fsck.repair=yes net.ifnames=0 max_loop=128 cgroup_enable=cpuset cgroup_memory=1 cgroup_enable=memory swapaccount=1 video=HDMI-A-1:1920x1080@60e plymouth.enable=0 systemd.unified_cgroup_hierarchy=0` e pronto.
