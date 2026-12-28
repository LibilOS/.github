# Guía de contribución a LibilOS

¡Gracias por tu interés en contribuir a **LibilOS**! Este proyecto es abierto y acepta mejoras en aplicaciones, Shell, compositor, herramientas de construcción, documentación y soporte para nuevos dispositivos.

## 1. Preparar el entorno

LibilOS está formado por múltiples repositorios gestionados con [`git-repo`](https://gerrit.googlesource.com/git-repo):

```bash
mkdir libilos && cd libilos
repo init -u https://github.com/LibilOS/manifest.git -b main
repo sync -j4
```

### Compilar paquetes con Docker o Podman (recomendado)

```bash
docker build -t libilos-builder -f build/image/Containerfile build/image
docker run --rm -v "$PWD:/trabajo/libilos" -w /trabajo/libilos libilos-builder \
  bash -c "cd apps/calculator && dpkg-buildpackage -b -us -uc"
```

También puedes usar un entorno Debian Trixie nativo con `build/image/entorno.sh` y `build/image/paquete.sh <ruta-repo>`.

## 2. Reglas importantes

* **Nunca subas blobs propietarios ni firmware:** todo firmware o calibración de sensores del fabricante debe extraerse del propio equipo del usuario al generar la imagen.
* **Nunca subas claves SSH, contraseñas ni archivos generados** (`.deb`, imágenes `.img`, `target/`, `.DS_Store`).
* **Pruebas:** ejecuta `cargo test` (o el script de pruebas del repositorio que modifiques) antes de abrir un Pull Request.
* **Licencias:** respeta la licencia del repositorio donde contribuyes (`GPL-3.0-or-later` en sistema/apps/build, `GPL-2.0-only` en kernel y `device/*`).

## 3. Portar un nuevo dispositivo

Para agregar soporte para un nuevo equipo:

1. Crea un repositorio `device-<fabricante>-<modelo>` (ubicado en `device/<fabricante>/<modelo>`).
2. Crea un archivo `device.conf` siguiendo el contrato de `device/xiaomi/miatoll/device.conf` con:
   * `DEVICE_NAME`, `DEVICE_VENDOR`, `DEVICE_MODEL`, `DEVICE_ARCH`, `DEVICE_SUITE`
   * `DEVICE_PACKAGES` (paquetes Debian específicos de ese hardware)
   * `DEVICE_KERNEL_CONFIG`, `DEVICE_KERNEL_DTB`, `DEVICE_DTB_NAME`, `DEVICE_KERNEL_PACKAGE`
   * `DEVICE_BOOT_TYPE`, `DEVICE_BOOT_DIR`, `DEVICE_BOOT_CMDLINE`
3. Incluye la configuración del kernel en `kernel/` y el empaquetado `debian/` del dispositivo (UCM de audio, reglas udev/initramfs, servicios específicos).
4. Abre un Issue usando la plantilla **Soporte para nuevo dispositivo** y un PR en `manifest` agregando tu repositorio.

## 4. Cómo enviar un Pull Request

1. Haz fork del repositorio correspondiente (por ejemplo `app-calculator` o `system-shell`).
2. Crea una rama descriptiva (`fix/teclado-rotacion`, `feat/device-pinephone`).
3. Haz commits pequeños y claros en español o inglés.
4. Abre el Pull Request explicando qué cambia, cómo lo probaste y en qué dispositivo o entorno virtual.
