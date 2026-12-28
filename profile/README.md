# LibilOS

Sistema operativo móvil libre basado en **Debian** con interfaz **Mosaico** (Qt 6 / QML), servicios y compositor Wayland en **Rust** (Smithay), y aplicaciones nativas empaquetadas como `.deb`.

## Arquitectura de repositorios

LibilOS se organiza en repositorios modulares coordinados mediante [`manifest`](https://github.com/LibilOS/manifest) y `git-repo`:

| Carpeta | Repositorios | Descripción |
| :--- | :--- | :--- |
| `manifest/` | `manifest` | Definición de repositorios (`default.xml`) |
| `system/` | `system-base`, `system-compositor`, `system-shell`, `system-session`, `system-telephony`, `system-packages` | Compositor Wayland, Shell Mosaico, servicios base, telefonía y gestor de paquetes |
| `libs/` | `lib-ui-kit` | Biblioteca compartida en Rust y componentes QML para las apps |
| `apps/` | `app-*` | 19 aplicaciones nativas (Teléfono, Mensajes, Cámara, Navegador, Ajustes, etc.) |
| `build/` | `build-image` | Scripts y `Containerfile` para compilar `.deb`, kernel e imágenes arrancables |
| `device/` | `device-<fabricante>-<modelo>` | Perfiles, UCM, módulos y configuración de hardware por dispositivo |
| `kernel/` | `linux` | Árbol del kernel Linux con parches para los dispositivos soportados |

## Descargar el código fuente

```bash
mkdir libilos && cd libilos
repo init -u https://github.com/LibilOS/manifest.git -b main
repo sync -j4
```

> **Nota:** Las aplicaciones dependen de `libs/ui-kit` por ruta relativa (`../../libs/ui-kit/rust`), por lo que recomendamos descargar el árbol completo con `repo`.

## Dispositivos soportados

| Dispositivo | Nombre clave | Estado | Repositorio |
| :--- | :--- | :--- | :--- |
| Xiaomi Redmi Note 9 Pro (Global / Huaxing) | `xiaomi/miatoll` (`joyeuse`) | En desarrollo activo | `device-xiaomi-miatoll` |

¿Quieres portar LibilOS a otro dispositivo? Consulta nuestra [guía de contribución](../CONTRIBUTING.md#portar-un-nuevo-dispositivo).

## Licencia

- Aplicaciones, sistema, biblioteca UI y herramientas de construcción: **GPL-3.0-or-later**
- Árboles de dispositivo y módulos de kernel: **GPL-2.0-only**
- **Sin blobs propietarios:** el firmware específico de cada equipo se extrae del dispositivo del usuario y nunca se distribuye en estos repositorios.
