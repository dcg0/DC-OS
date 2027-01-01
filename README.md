# DC-OS

Sistema live/instalable para equipos amd64, basado en Debian 13.

## Descarga de DC-OS 1.0 r3

La ISO supera el límite por archivo de GitHub Releases y se distribuye en dos partes. Descarga **ambas partes** y `SHA256SUMS` desde [Releases](https://github.com/dcg0/DC-OS/releases), colócalas en el mismo directorio y reconstruye la imagen:

```sh
cat DC-OS-1.0-Debian13-amd64-r3.iso.part00 DC-OS-1.0-Debian13-amd64-r3.iso.part01 > DC-OS-1.0-Debian13-amd64-r3.iso
sha256sum -c SHA256SUMS
```

No grabes las partes por separado. Graba la ISO reconstruida con tu herramienta habitual de medios de instalación.

## SSH en r3

SSH está desactivado y enmascarado por defecto; UFW no permite TCP/22. Si se habilita manualmente, la configuración solo acepta claves públicas, prohíbe el acceso SSH de root y la autenticación por contraseña. Las instrucciones están en `/opt/dc-os/docs/SSH-MANUAL.txt` dentro del sistema.

## Alcance y verificación

r3 es una remasterización binaria de r2 limitada a los ajustes de SSH. Este repositorio aún no contiene las fuentes ni los scripts de construcción, por lo que r3 no es una compilación reproducible desde este repositorio. Se verificaron la configuración SSH empaquetada, el hash de la ISO reconstruida y la presencia de arranque BIOS/UEFI híbrido. No se ejecutó una prueba completa de arranque en una máquina virtual o hardware.
