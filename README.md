# Configuración de NixOS

Configuración declarativa de NixOS y Home Manager para el usuario `jupamohi`, basada en flakes y pensada para máquinas con arquitectura `x86_64-linux`.

El repositorio centraliza la configuración del sistema, los perfiles de hardware, los módulos de GNOME y Zsh, y los dotfiles de Neovim, Kitty y Powerlevel10k.

## Hosts

La salida `flake.nix` define tres configuraciones:

| Host | Uso | Particularidades |
| --- | --- | --- |
| `laptopVM` | Máquina virtual de portátil | Usa su propio hardware generado por NixOS |
| `maicolVM` | Máquina virtual | Usa su propio hardware generado por NixOS |
| `nitro` | Equipo físico Acer Nitro | Dual boot con Windows, arranque UEFI con XBOOTLDR, NVIDIA con PRIME offload y soporte NTFS |

Todos los hosts comparten `configuration.nix`, `paquetes.nix`, los módulos de GNOME y LinOffice, Home Manager y la configuración de usuario. `nitro.nix` añade ajustes específicos para el equipo físico; las configuraciones VM comparten únicamente los módulos generales y su hardware específico.

## Contenido

- `flake.nix`: entrada de nixpkgs, Home Manager y Zen Browser; salida de los hosts.
- `configuration.nix`: sistema base, zona horaria, usuario, idioma, PipeWire, Bluetooth, impresión, Flatpak, libvirt, KVM, ZRAM, PostgreSQL y otros servicios.
- `paquetes.nix`: aplicaciones y herramientas de escritorio, desarrollo, terminal y multimedia.
- `home.nix`: configuración de Home Manager y vinculación de dotfiles.
- `hosts/`: configuraciones de hardware y ajustes específicos por equipo.
- `modules/nixos/`: módulos de GNOME/GDM y servicios adicionales como Podman y LinOffice.
- `modules/home/`: integración de Zsh con Oh My Zsh, Powerlevel10k y complementos.
- `dotfiles/`: configuración de Neovim, Kitty y Zsh.
- `new-host.sh`: ayuda a agregar un nuevo host y copiar el hardware detectado.

## Características principales

- NixOS 26.05 con flakes y el comando `nix` habilitados.
- GNOME con GDM y extensiones configuradas mediante dconf.
- Zen Browser, Brave y Firefox.
- Zsh con Powerlevel10k, Oh My Zsh, autosuggestions y syntax highlighting.
- Neovim, Kitty, VS Code, LazyGit y Git configurados por Home Manager.
- PipeWire, Bluetooth, libvirt/QEMU, Podman, Flatpak y soporte para impresión.
- PostgreSQL, GameMode, Steam hardware, drivers de dispositivos y ZRAM.
- LocalSend, Whatsie, Discord, Teams y otras aplicaciones de comunicación.
- Herramientas de terminal y desarrollo como btop, nvtop, eza, bat, gitleaks y lazygit.

## Requisitos

- NixOS con flakes habilitados.
- Arquitectura `x86_64-linux`.
- Acceso a `sudo` para aplicar la configuración.
- Nixpkgs 26.05 y Home Manager 26.05.

## Aplicar la configuración

Desde la raíz del repositorio:

```bash
sudo nixos-rebuild switch --flake .#laptopVM
sudo nixos-rebuild switch --flake .#maicolVM
sudo nixos-rebuild switch --flake .#nitro
```

También es posible usar los aliases configurados en Zsh:

```bash
nrsl
nrsm
nrsn
```

## Agregar un nuevo host

Ejecuta desde el directorio del repositorio:

```bash
./new-host.sh
```

El script solicita el nombre del host, valida la entrada, copia `/etc/nixos/hardware-configuration.nix` dentro de `hosts/hardware-<nombre>/`, agrega el host a `flake.nix` y permite ejecutar inmediatamente `nixos-rebuild switch`.

## Actualizar inputs

```bash
nix flake update
sudo nixos-rebuild switch --flake .#<host>
```

Para actualizar el perfil desde el script o alias sin ejecutar un rebuild manual, revisa `~/.local/bin/update-system.sh` en tu entorno local.

## Licencia

El contenido de este repositorio está disponible bajo la licencia MIT. Consulta `LICENSE` para el texto completo.
