# Requisitos — Bucamun 1.2.4

Bucamun es una aplicación de escritorio para Linux. Los paquetes RPM, DEB y
AppImage **incluyen la aplicación, pero no un runtime completo de Python/Qt**:
usan el Python, PySide6, D-Bus, FFmpeg, `yt-dlp` y el runtime JavaScript del
sistema. Esta página reúne todo lo necesario para que funcione en un equipo
limpio.

> Repositorio de paquetes y descargas:
> <https://github.com/JonathanDevHurtado/Bucamun-Packages>  
> Este repositorio distribuye paquetes listos para usar; no incluye el código
> fuente.

## 1. Entorno probado (referencia)

Configuración donde se construyó y verificó la versión 1.2.4 (2026-12-26):

| Componente | Versión probada | Origen |
| :--- | :--- | :--- |
| Sistema | Fedora Linux 45 (KDE Plasma Desktop) | — |
| Python | 3.15.3 | `python3` (dnf5) |
| PySide6 (Qt 6) | 6.12.1 | `python3-pyside6` (dnf5) |
| dbus-python | 1.5.1 | `python3-dbus` (dnf5) |
| FFmpeg | 9.0.3 | `ffmpeg` (dnf5) |
| yt-dlp | 2026.12.12 | `pip install --user` |
| yt-dlp-ejs | 0.9.0 | `pip install --user` |
| Node.js | v24.19.0 | nvm (también sirve `nodejs` de dnf5/apt o `deno`) |

> En Fedora 45, `yt-dlp` y `yt-dlp-ejs` se instalan con `pip --user`; no son
> paquetes RPM del sistema. El RPM y el DEB los declaran como recomendación.

## 2. Requisitos mínimos

- **Linux de escritorio** con sesión gráfica X11 o Wayland. La versión 1.2.4 se
  probó en Fedora 45 KDE Plasma (Wayland). El AppImage es `x86_64`; RPM y DEB
  son `noarch`/`all` (la aplicación es independiente de la arquitectura, pero
  las dependencias deben ser de la arquitectura del equipo).
- **Python 3** con los módulos:
  - `PySide6` (Qt 6: `QtCore`, `QtGui`, `QtWidgets`, `QtNetwork` y `QtSvg`).
  - `dbus-python` (`dbus`) para leer MPRIS por D-Bus.
- **FFmpeg** en `PATH` para convertir el audio descargado a `.opus`.
- **yt-dlp** y **yt-dlp-ejs** instalados en el Python que ejecuta la aplicación.
- **Un runtime JavaScript** (`node`, `deno`, `bun` o `quickjs`) accesible en
  `PATH`. `yt-dlp` lo usa para resolver los retos de YouTube; sin él las
  descargas pueden fallar o quedarse sin formato de audio.
- **D-Bus de sesión** y al menos un reproductor que exponga MPRIS
  (`org.mpris.MediaPlayer2.*`). Ejemplos: Elisa, VLC, Strawberry, Rhythmbox,
  Audacious, o un navegador con la casilla de navegadores activada.
- **Conexión a Internet** para buscar y descargar en YouTube. No se necesita
  cuenta de YouTube, clave de API ni suscripción.
- **Bandeja del sistema** (StatusNotifier/AppIndicator en KDE Plasma) y
  servidor de notificaciones para aprovechar la bandeja y los avisos. La ventana
  principal funciona aunque el escritorio no ofrezca bandeja.

## 3. Instalar dependencias en Fedora

```bash
sudo dnf5 install -y python3 python3-pyside6 python3-dbus ffmpeg
python3 -m pip install --user -U yt-dlp yt-dlp-ejs
```

Runtime JS, elige una opción:

```bash
# Opción A: Node.js del sistema
sudo dnf5 install -y nodejs

# Opción B: si ya usas nvm, basta con tener node en el PATH
# (Bucamun también busca en ~/.nvm/versions/node/*/bin/node)
```

Si `pip` rechaza la instalación por el entorno gestionado por el sistema
(`externally-managed-environment`), añade `--break-system-packages`: instala
solo en `~/.local` y no toca los paquetes del sistema.

```bash
python3 -m pip install --user --break-system-packages -U yt-dlp yt-dlp-ejs
```

## 4. Instalar dependencias en Debian / Ubuntu

Paquetes del sistema (en Ubuntu, `universe` debe estar habilitado):

```bash
sudo apt update
sudo apt install -y python3 python3-dbus ffmpeg python3-pip \
  python3-pyside6.qtwidgets python3-pyside6.qtnetwork python3-pyside6.qtsvg
sudo apt install -y nodejs      # o deno
```

`yt-dlp` y `yt-dlp-ejs`:

```bash
python3 -m pip install --user -U yt-dlp yt-dlp-ejs
# En sistemas con PEP 668 (Debian 12 / Ubuntu 23.04+):
# python3 -m pip install --user --break-system-packages -U yt-dlp yt-dlp-ejs
```

Si tu Debian/Ubuntu es más antiguo y no tiene los paquetes modulares
`python3-pyside6.*`, instala PySide6 con `pip --user` (PySide6 publica ruedas
para Linux) o usa un entorno con PySide6 6.x:

```bash
python3 -m pip install --user --break-system-packages -U PySide6
```

> El AppImage también usa el Python del sistema, por lo que en Debian/Ubuntu
> necesitas estas mismas dependencias. No es un binario autocontenido.

## 5. Comprobar que todo está instalado

Con el paquete ya instalado (RPM, DEB) o el AppImage descargado:

```bash
bucamun --version                          # Bucamun 1.2.4 (RPM/DEB)
./Bucamun-1.2.4-x86_64.AppImage --version  # Bucamun 1.2.4 (AppImage)

ffmpeg -version | head -1
yt-dlp --version
node --version || deno --version
```

Comprueba los módulos Python:

```bash
python3 - <<'PY'
import PySide6, dbus, yt_dlp
from importlib.metadata import version
print("PySide6", PySide6.__version__)
print("dbus-python", version("dbus-python"))
print("yt-dlp", yt_dlp.version.__version__)
print("yt-dlp-ejs", version("yt-dlp-ejs"))
PY
```

Debe mostrar las versiones sin errores. `node --version` (o `deno --version`)
debe devolver una versión; sin un runtime JS las descargas de YouTube pueden
fallar con `HTTP Error 403`.

## 6. Otros requisitos y notas

- **Reproductor MPRIS**: Bucamun solo actúa cuando el reproductor está en
  estado `Playing`. Para navegadores (Zen, Brave, Firefox, Chrome, Chromium,
  Edge, Vivaldi, Opera, LibreWolf, Waterfox, Floorp…), activa la casilla
  **«Permitir detección desde navegadores»**; viene desactivada por defecto.
- **Carpeta de música**: por defecto `<carpeta de música XDG>/Bucamun`
  (`$XDG_MUSIC_DIR/Bucamun`, normalmente `~/Música/Bucamun`). Se crea al
  arrancar. No se usa `~/Music` como destino.
- **Dependencias de escritorio**: `QSystemTrayIcon` y las notificaciones
  dependen del escritorio (KDE Plasma las ofrece de serie; en GNOME pueden
  requerir una extensión de bandeja).
- **Permisos**: la aplicación se ejecuta como usuario normal. No necesita
  `sudo` para funcionar; solo para instalar el RPM/DEB a nivel de sistema.
- **Espacio en disco**: la aplicación ocupa menos de 1 MB; cada canción en
  `.opus` suele ocupar entre 2 y 6 MB.
- **Sin nube**: el historial (`~/.local/share/bucamun/history.json`) y la
  configuración (`~/.config/Bucamun/Bucamun.conf`) son locales.

## 7. Solución rápida de problemas de dependencias

| Síntoma | Causa probable | Solución |
| :--- | :--- | :--- |
| `ModuleNotFoundError: No module named 'PySide6'` | Falta PySide6 o está en otro Python | `sudo dnf5 install python3-pyside6` o `sudo apt install python3-pyside6.qtwidgets python3-pyside6.qtnetwork python3-pyside6.qtsvg` |
| `ModuleNotFoundError: No module named 'dbus'` | Falta dbus-python | `sudo dnf5 install python3-dbus` / `sudo apt install python3-dbus` |
| `yt-dlp no está instalado` | `yt-dlp` no está en el Python de la app | `python3 -m pip install --user -U yt-dlp yt-dlp-ejs` |
| `FFmpeg no está disponible en PATH` | Falta FFmpeg | `sudo dnf5 install ffmpeg` / `sudo apt install ffmpeg` |
| `HTTP Error 403: Forbidden` intermitente | `yt-dlp` desactualizado o sin runtime JS | Actualiza `yt-dlp`/`yt-dlp-ejs` y asegúrate de tener `node` o `deno` en `PATH` |
| No detecta lo que suena en el navegador | La casilla de navegadores está desactivada | Actívala en la ventana de Bucamun |
| No aparece la bandeja | El escritorio no soporta StatusNotifier | Usa la ventana principal o instala un applet compatible |
