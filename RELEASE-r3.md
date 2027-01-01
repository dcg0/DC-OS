# DC-OS 1.0 — Debian 13 amd64 (r3)

## Alcance

r3 parte de la ISO r2 y cambia únicamente la configuración relacionada con SSH. El original r2 se conserva intacto. No se modificaron deliberadamente los demás ajustes del sistema.

## Cambios de SSH

- SSH queda desactivado por defecto: se retiró su selección automática del perfil del instalador y se enmascararon `ssh.service` y `ssh.socket`.
- Se eliminó la regla UFW de entrada TCP/22 para IPv4 e IPv6.
- Se añadió `/etc/ssh/sshd_config.d/00-dc-os-secure.conf`: `PermitRootLogin no`, `PubkeyAuthentication yes`, `PasswordAuthentication no`, `KbdInteractiveAuthentication no` y `AuthenticationMethods publickey`.
- Se añadió `/opt/dc-os/docs/SSH-MANUAL.txt` con pasos para habilitar SSH manualmente y abrir el puerto solo si el usuario lo decide.
- La imagen no contiene claves privadas SSH de host. Las claves usadas durante la prueba de sintaxis se generaron temporalmente y se eliminaron antes de reconstruir el SquashFS.

## Verificación

- `sshd -t` pasó en el rootfs con claves de host desechables; `sshd -T` mostró que root y contraseñas están prohibidos y que se exige autenticación con clave pública.
- `systemctl --root=... is-enabled` informó `masked` para `ssh.service` y `ssh.socket`.
- No quedan reglas activas ni anotaciones TCP/22 en las reglas UFW IPv4/IPv6.
- Se reconstruyó el SquashFS y se verificó su coincidencia byte a byte con la copia integrada en la ISO.
- `xorriso` confirmó arranque El Torito BIOS y UEFI, así como el formato híbrido MBR/GPT.
- La ISO se dividió en dos activos menores de 2 GiB y se comprobó que concatenarlos reproduce exactamente la ISO r3.

No se pudo hacer una prueba de arranque completa en máquina virtual o hardware en este entorno. El repositorio no contiene las fuentes ni el flujo de build; por ello, este artefacto es una remasterización del binario r2 y no una compilación reproducible desde el repositorio.

## Descarga y verificación

Descarga ambos activos `.part00` y `.part01`, además de `SHA256SUMS`, desde el release. Reconstruye y valida:

En una terminal Bash, pega este bloque. Busca las partes y el manifiesto en `~/Downloads` o `~/Descargas`, reconstruye la ISO y verifica sus hashes:

```sh
FILE='DC-OS-1.0-Debian13-amd64-r3.iso'
DIR="$HOME/Downloads"
if [ ! -f "$DIR/$FILE.part00" ] || [ ! -f "$DIR/$FILE.part01" ]; then DIR="$HOME/Descargas"; fi
cd "$DIR" &&
cat "$FILE.part00" "$FILE.part01" > "$FILE" &&
sha256sum -c SHA256SUMS
```

El manifiesto incluye hashes para la ISO reconstruida y para cada parte.

## Procedencia y hashes

- ISO de entrada r2 (preservada): `61b34591dfdd0cce7c4bca29369d00a0e564c7458962705c8bef1ddd4fcdb7d6`
- ISO r3 ensamblada: `c4e172f129a038bc399096b49d90f032a86bd293c875b7f65d4a7123c76610b4`
- `r3.iso.part00`: `f6682a3036f6eb7f99926ea836e8482c2c35fd43f157f4e3bfd9e66cd4588513`
- `r3.iso.part01`: `ae5bfee2e6b71e6e37d064b5fb8d20415f78ef3447026a0133cf7efbe085d826`
