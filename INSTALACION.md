# Instalación y primera ejecución — Bucamun 1.2.4

- Repositorio de paquetes y descargas:
  <https://github.com/JonathanDevHurtado/Bucamun-Packages>
- Release `v1.2.4`:
  <https://github.com/JonathanDevHurtado/Bucamun-Packages/releases/tag/v1.2.4>

Antes de empezar, instala las dependencias descritas en
[`REQUISITOS.md`](REQUISITOS.md).

> Este repositorio distribuye paquetes listos para usar y su documentación. El
> código fuente no forma parte de esta distribución.

## 1. Descargar la versión 1.2.4

Los tres paquetes y sus sumas SHA-256 están publicados como *assets* de la
release `v1.2.4` y también en la carpeta `dist/`.

Desde el navegador: **Releases → v1.2.4 → Assets**.

Desde terminal con GitHub CLI:

```bash
gh release download v1.2.4 \
  -R JonathanDevHurtado/Bucamun-Packages \
  -p '*' -D bucamun-1.2.4
cd bucamun-1.2.4
```

Comprueba la integridad **siempre** antes de instalar:

```bash
sha256sum -c SHA256SUMS
# ./bucamun-1.2.4-1.fc45.noarch.rpm: La suma coincide
# ./bucamun_1.2.4_all.deb: La suma coincide
# ./Bucamun-1.2.4-x86_64.AppImage: La suma coincide
```

Sumas de la versión 1.2.4:

| Archivo | SHA-256 |
| :--- | :--- |
| `bucamun-1.2.4-1.fc45.noarch.rpm` | `e61fd582512e5d5f8324c2455a11e50853a215d09c2c59f709b55f3d5a553f69` |
| `bucamun_1.2.4_all.deb` | `d860fa26da18c7e24935affd1693e3f82bfa13826134c329e442700264daa5c7` |
| `Bucamun-1.2.4-x86_64.AppImage` | `348bb2e1ddf1e41b28aacfb4e2ad2a4a5530eb0504776421bce39c513561eff4` |

## 2. Elegir método de instalación

### A. RPM en Fedora (recomendado en Fedora 45)

```bash
sudo dnf5 install ./bucamun-1.2.4-1.fc45.noarch.rpm
```

Verificar:

```bash
rpm -q bucamun                 # bucamun-1.2.4-1.fc45.noarch
rpm -V bucamun                 # sin salida = archivos OK
bucamun --version              # Bucamun 1.2.4
```

Desinstalar:

```bash
sudo dnf5 remove bucamun
```

### B. AppImage (portable, cualquier distribución con las dependencias)

```bash
chmod +x Bucamun-1.2.4-x86_64.AppImage
./Bucamun-1.2.4-x86_64.AppImage --version    # Bucamun 1.2.4
./Bucamun-1.2.4-x86_64.AppImage
```

El AppImage se puede mover a cualquier carpeta (por ejemplo
`~/Aplicaciones/`) y ejecutar desde ahí. No instala lanzador de menú ni icono
por sí solo; si lo quieres, crea un `.desktop` apuntando al AppImage. Recuerda
que usa el Python y las dependencias del sistema.

### C. DEB en Debian / Ubuntu

Antes de instalar el paquete, asegúrate de tener las dependencias de
[`REQUISITOS.md`](REQUISITOS.md) (el `.deb` declara PySide6 modular
`python3-pyside6.qtwidgets`, `.qtnetwork` y `.qtsvg`, además de `python3`,
`python3-dbus` y `ffmpeg`).

```bash
sudo apt install ./bucamun_1.2.4_all.deb
```

Verificar:

```bash
dpkg -l bucamun                # ii  bucamun  1.2.4  all
bucamun --version              # Bucamun 1.2.4
```

Desinstalar:

```bash
sudo apt remove bucamun
```

> **Nota:** el DEB se construyó y revisó en Fedora 45 (sin `dpkg`/`apt`); su
> contenido y metadatos son válidos (`control`, `md5sums` y `SHA256SUMS`
> verificados), pero la instalación con `apt` no se ha probado en un sistema
> Debian/Ubuntu real. Si tu distribución no resuelve las dependencias, usa el
> AppImage o instala PySide6 con `pip --user` (ver [`REQUISITOS.md`](REQUISITOS.md)).

## 3. Primera ejecución y configuración

1. Ejecuta `bucamun` desde el menú de aplicaciones o desde terminal (o el
   AppImage).
2. La ventana muestra la carpeta de destino y el estado del monitor. La carpeta
   por defecto es `$XDG_MUSIC_DIR/Bucamun` (normalmente `~/Música/Bucamun`) y
   se crea automáticamente.
3. Si escuchas música en un **navegador**, marca **«Permitir detección desde
   navegadores (Zen, Brave, Firefox, Chrome…)»**. Sin esa casilla, Bucamun
   ignora los reproductores de navegador.
4. Si quieres cambiar el destino, usa **Elegir…** o los accesos rápidos. La
   carpeta se crea si no existe y los audios que ya contenga se incorporan a la
   memoria.
5. Cierra la ventana o déjala en la bandeja si tu escritorio la soporta.

### Datos que guarda Bucamun

| Ruta | Contenido |
| :--- | :--- |
| `$XDG_MUSIC_DIR/Bucamun/` (`~/Música/Bucamun/`) | Canciones descargadas en `.opus` |
| `~/.local/share/bucamun/history.json` | Memoria de descargas (título, título real, artista, `video_id`, URL y ruta) |
| `~/.local/share/bucamun/history.json.lock` | Bloqueo entre procesos para escribir la memoria |
| `~/.local/share/bucamun/bucamun.lock` | Bloqueo de instancia única |
| `~/.config/Bucamun/Bucamun.conf` | Preferencias de la interfaz (carpeta, casilla de navegadores, última descarga) |

Abrir Bucamun dos veces no duplica la aplicación: la segunda instancia avisa a
la ventana abierta y se cierra.

## 4. Uso básico

- **Monitoreo automático**: cuando un reproductor MPRIS está en `Playing`,
  Bucamun comprueba si el título ya existe (por archivo o en la memoria). Si no
  existe, lo encola y lo descarga en `.opus` de máxima calidad.
- **Pausar / Reanudar**: botón de la ventana o de la bandeja. El botón cambia de
  color según el estado (ruby cuando monitoriza, miel cuando está en pausa).
- **Abrir última descarga**: abre directamente el último `.opus` descargado; si
  no hay ninguno, abre la carpeta de destino. La última descarga se recuerda
  entre reinicios.
- **Buscar en tu música**: escribe un título y pulsa el botón (o `Ctrl+F` para
  enfocar el campo). Muestra si ya lo tienes, en qué ruta y en qué estado.
- **Limpiar registro**: borra el panel de actividad; se desactiva cuando está
  vacío.
- **Bandeja del sistema**: mostrar, pausar/reanudar, abrir última descarga,
  abrir carpeta y salir.
- `bucamun --minimized` arranca solo en la bandeja si el escritorio la ofrece.

## 5. Autoarranque opcional (KDE Plasma / escritorios XDG)

Si quieres que Bucamun arranque minimizado al iniciar sesión, crea
`~/.config/autostart/bucamun.desktop`:

```ini
[Desktop Entry]
Type=Application
Name=Bucamun
Exec=bucamun --minimized
Icon=bucamun
Terminal=false
X-GNOME-Autostart-enabled=true
```

## 6. Desinstalación y limpieza

```bash
# RPM
sudo dnf5 remove bucamun

# DEB
sudo apt remove bucamun

# AppImage: simplemente borra el archivo
rm -f Bucamun-1.2.4-x86_64.AppImage

# Datos y configuración (opcional; borra también la memoria de descargas)
rm -rf ~/.local/share/bucamun ~/.config/Bucamun
```

La carpeta de música (`~/Música/Bucamun`) **no** se borra al desinstalar. Si
quieres eliminar también tus canciones descargadas, bórrala manualmente y bajo
tu responsabilidad.

## 7. Verificación de la release

- `sha256sum -c SHA256SUMS` → 3/3 sumas correctas.
- `rpm -q bucamun` → `bucamun-1.2.4-1.fc45.noarch`.
- `rpm -V bucamun` → sin diferencias (`rc=0`).
- `bucamun --version` → `Bucamun 1.2.4`.
- `./Bucamun-1.2.4-x86_64.AppImage --version` → `Bucamun 1.2.4`.
- `rpm -ql bucamun` incluye `/usr/bin/bucamun`,
  `/usr/share/bucamun/src/main.py`, `/usr/share/bucamun/assets/check.svg` y
  `/usr/share/applications/bucamun.desktop`.
