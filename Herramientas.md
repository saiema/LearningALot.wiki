En esta sección se describe como instalar y configurar herramientas útiles.

# GIT

Git es una herramienta de código abierto para control de versiones, siguiendo un modelo distribuido (al contrario de herramientas como SVN que siguen un modelo cliente-servidor) y descentralizado. Al trabajar con Git se tienen repositorios locales que _pueden_ usar un repositorio remoto para sincronizar los cambios. En general, lo más común es tener algún repositorio remoto, en esta materia vamos a utilizar GitHub como repositorio remoto.

## Instalación en Linux/Unix

En Linux/Unix deberían poder utilizar el manejador de paquetes por defecto, `apt` o `snap` para distros basadas en _Debian_, `pacman` para distros basadas en _Arch_, entre otros. Por ejemplo, en _Ubuntu_ pueden utilizar:

```
sudo apt install git
```

## Instalación en Windows

En Windows pueden seguir las [instrucciones en esta página](https://git-scm.com/download/win); pueden instalar [Git para Windows](https://gitforwindows.org/); y otra opción es usar [SmartGit](https://www.syntevo.com/smartgit/) que es gratis para el ámbito educativo.

## Instalación en macOS

Para Mac OS X pueden seguir las [instrucciones en esta página](https://git-scm.com/download/mac).

# OpenSSH

Una de las dos opciones para trabajar con repositorios remotos en GitHub usando git, es mediante el protocolo ssh junto al uso de claves públicas y privadas. Esto es completamente opcional y se puede usar otra alternativa que, quizás no tan conveniente, funciona bien y no requiere instalar herramientas extra.

En Linux/Unix o al menos las distros más conocidas, el cliente ssh viene ya instalado. Para Mac OS X, el cliente ssh también viene instalado por defecto.

## Instalación en Windows

En Windows 10 y 11, OpenSSH (tanto el cliente como el server) es una característica opcional que puede ser instalada fácilmente sin tener que descargar una aplicación aparte. Las instrucciones para hacerlo está en [este link](https://docs.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse), se sugiere seguir las instrucciones relacionadas a la instalación mediante _Windows Settings_.