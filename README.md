# LogBeamLink for Arch Linux

**English** · [Português](#português) · [Español](#español) · [Français](#français)

The `PKGBUILD` of [LogBeamLink](https://github.com/octaviofilipepereira/LogBeamLink), the client for the EchoLink® network, for Arch Linux (`x86_64`). Until the package is in the AUR, it is installed from here, in the same way as an AUR helper does it: `makepkg` downloads the code of the release from GitHub, checks its SHA-256, builds it, runs the tests and installs the package with pacman.

**Requirements:** Arch Linux (`x86_64`) with `base-devel` and `git`.

**Install:**

```bash
git clone https://github.com/octaviofilipepereira/logbeamlink-arch.git
cd logbeamlink-arch && makepkg -si
```

**Update** (when LogBeamLink tells you there is a new version):

```bash
cd logbeamlink-arch && git pull && makepkg -si
```

**Remove:** `sudo pacman -R logbeamlink`. The settings stay in `~/.config/logbeamlink`, the history in `~/.local/share/logbeamlink` and the activity log in `~/.local/state/logbeamlink`.

The manual, the screenshots and the other packages (`.deb`, `.rpm`, Windows) are on the [LogBeamLink page](https://logbeam.org/logbeamlink/) and in the [main repository](https://github.com/octaviofilipepereira/LogBeamLink).

---

## Português

O `PKGBUILD` do [LogBeamLink](https://github.com/octaviofilipepereira/LogBeamLink), o cliente da rede EchoLink®, para Arch Linux (`x86_64`). Enquanto o pacote não está no AUR, é instalado a partir daqui, da mesma forma que um gestor do AUR o faz: o `makepkg` descarrega o código da versão publicada no GitHub, confirma o seu SHA-256, constrói-o, corre os testes e instala o pacote com o pacman.

**Requisitos:** Arch Linux (`x86_64`) com `base-devel` e `git`.

**Instalar:**

```bash
git clone https://github.com/octaviofilipepereira/logbeamlink-arch.git
cd logbeamlink-arch && makepkg -si
```

**Actualizar** (quando o LogBeamLink avisar que há uma versão nova):

```bash
cd logbeamlink-arch && git pull && makepkg -si
```

**Remover:** `sudo pacman -R logbeamlink`. As definições ficam em `~/.config/logbeamlink`, o histórico em `~/.local/share/logbeamlink` e o registo de actividade em `~/.local/state/logbeamlink`.

O manual, as imagens e os outros pacotes (`.deb`, `.rpm`, Windows) estão na [página do LogBeamLink](https://logbeam.org/logbeamlink/) e no [repositório principal](https://github.com/octaviofilipepereira/LogBeamLink).

---

## Español

El `PKGBUILD` de [LogBeamLink](https://github.com/octaviofilipepereira/LogBeamLink), el cliente de la red EchoLink®, para Arch Linux (`x86_64`). Mientras el paquete no esté en el AUR, se instala desde aquí, de la misma forma que lo hace un gestor de AUR: `makepkg` descarga el código de la versión publicada en GitHub, comprueba su SHA-256, lo compila, ejecuta las pruebas e instala el paquete con pacman.

**Requisitos:** Arch Linux (`x86_64`) con `base-devel` y `git`.

**Instalar:**

```bash
git clone https://github.com/octaviofilipepereira/logbeamlink-arch.git
cd logbeamlink-arch && makepkg -si
```

**Actualizar** (cuando LogBeamLink avise de que hay una versión nueva):

```bash
cd logbeamlink-arch && git pull && makepkg -si
```

**Desinstalar:** `sudo pacman -R logbeamlink`. Los ajustes quedan en `~/.config/logbeamlink`, el historial en `~/.local/share/logbeamlink` y el registro de actividad en `~/.local/state/logbeamlink`.

El manual, las imágenes y los otros paquetes (`.deb`, `.rpm`, Windows) están en la [página de LogBeamLink](https://logbeam.org/logbeamlink/) y en el [repositorio principal](https://github.com/octaviofilipepereira/LogBeamLink).

---

## Français

Le `PKGBUILD` de [LogBeamLink](https://github.com/octaviofilipepereira/LogBeamLink), le client du réseau EchoLink®, pour Arch Linux (`x86_64`). Tant que le paquet n’est pas dans l’AUR, il s’installe d’ici, de la même façon qu’un assistant AUR : `makepkg` télécharge le code de la version publiée sur GitHub, vérifie son SHA-256, le compile, lance les tests et installe le paquet avec pacman.

**Prérequis :** Arch Linux (`x86_64`) avec `base-devel` et `git`.

**Installer :**

```bash
git clone https://github.com/octaviofilipepereira/logbeamlink-arch.git
cd logbeamlink-arch && makepkg -si
```

**Mettre à jour** (quand LogBeamLink annonce une nouvelle version) :

```bash
cd logbeamlink-arch && git pull && makepkg -si
```

**Désinstaller :** `sudo pacman -R logbeamlink`. Les paramètres restent dans `~/.config/logbeamlink`, l’historique dans `~/.local/share/logbeamlink` et le journal d’activité dans `~/.local/state/logbeamlink`.

Le manuel, les captures d’écran et les autres paquets (`.deb`, `.rpm`, Windows) sont sur la [page de LogBeamLink](https://logbeam.org/logbeamlink/) et dans le [dépôt principal](https://github.com/octaviofilipepereira/LogBeamLink).

---

EchoLink® is a registered trademark of Synergenix Interactive, LLC; this project isn’t affiliated with or endorsed by it. Licence: [GPL-3.0-or-later](LICENSE).
