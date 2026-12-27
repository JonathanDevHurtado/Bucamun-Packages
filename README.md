<div align="center">
  <img src="assets/banner.png" alt="Bucamun" width="100%">
</div>

<h1 align="center">Bucamun</h1>

<p align="center">
  <strong>Convierte en música local lo que suena en tu reproductor.</strong><br>
  Aplicación de escritorio para Linux que detecta la música que estás escuchando y la descarga en <code>.opus</code> de máxima calidad.
</p>

<p align="center">
  <a href="https://github.com/JonathanDevHurtado/Bucamun-Packages/releases/latest"><strong>⬇️ Descargar última versión</strong></a>
  ·
  <a href="#qué-es-y-para-qué-sirve">Qué es</a>
  ·
  <a href="#instalación-rápida">Instalación</a>
  ·
  <a href="INSTALACION.md">Guía completa</a>
  ·
  <a href="REQUISITOS.md">Requisitos</a>
</p>

---

## ¿Qué es y para qué sirve?

**Bucamun** es una aplicación para Linux de escritorio que funciona como un
«descargador automático» de la música que escuchas en tu ordenador.
Mientras usas tu reproductor musical habitual o un navegador, Bucamun observa
el título de lo que está sonando; si detecta una canción que todavía no tienes,
la busca en YouTube y la guarda en tu biblioteca local como un archivo
**`.opus` de la máxima calidad disponible**.

En resumen, Bucamun sirve para:

- **Guardar automáticamente** la música que descubres o escuchas, sin tener que
  buscarla y descargarla a mano.
- **Evitar duplicados**: si la canción ya está en tu carpeta de música o en la
  memoria de descargas de Bucamun, no vuelve a descargarla.
- **Mantener tu música en local**, ordenada en tu carpeta de música y sin
  suscripciones, cuentas ni nube.
- **Comprobar si ya tienes un tema** mediante su buscador integrado.

> [!IMPORTANT]
> Este repositorio distribuye **paquetes listos para usar y su documentación**.
> No contiene código fuente.

---

## Características principales

- **Detección automática por MPRIS/D-Bus**: funciona con reproductores que
  exponen el estándar MPRIS (Elisa, VLC, Strawberry, Rhythmbox, Audacious y
  muchos otros).
- **Soporte opcional de navegadores**: puede detectar lo que suena en Zen,
  Brave, Firefox, Chrome, Chromium, Edge, Vivaldi, Opera, LibreWolf, Waterfox
  o Floorp. Esta opción está desactivada por defecto y se activa con una casilla.
- **Descarga en `.opus` de máxima calidad** usando `yt-dlp` + FFmpeg.
- **Detección inteligente de duplicados**: compara títulos normalizados
  (acentos, etiquetas de YouTube, `feat.`, formato `Artista - Título`…)
  conservando variantes legítimas como `(Rock Version - Slowed)`.
- **Memoria persistente de descargas**: recuerda qué canciones ya se
  descargaron, aunque el archivo tenga otro nombre.
- **Buscador integrado**: comprueba al instante si un título ya está en tu
  música y muestra su ruta y procedencia.
- **Interfaz cuidada en español**: tema ruby azulado con textura cristalina,
  botones de madera lisa, barra de progreso, registro de actividad y panel de
  estado.
- **Bandeja del sistema**: mostrar la ventana, pausar o reanudar el monitoreo,
  abrir la última descarga, abrir la carpeta de destino o salir.
- **Notificaciones**: avisos al iniciar una descarga, al completarla (con la
  ruta del archivo) y si algo falla.
- **Instancia única sensible**: abrir Bucamun dos veces no duplica descargas;
  la segunda ventana avisa a la que ya está abierta y se cierra.
- **Sin nube, sin cuentas, sin telemetría**: todo se guarda en tu equipo.

---

## Captura

<p align="center">
  <img src="assets/main-window.png" alt="Ventana principal de Bucamun 1.2.4" width="720">
</p>

---

## Cómo funciona

1. **Observa** los reproductores que exponen MPRIS en tu sesión. Cuando uno
   está en estado `Playing`, lee su título.
2. **Comprueba** si esa canción ya existe en tu carpeta de destino, en las
   carpetas de música configuradas o en su memoria de descargas.
3. **Busca y descarga** solo cuando no la encuentra: consulta YouTube y
   convierte el audio a `.opus` con `yt-dlp` y FFmpeg.
4. **Guarda** el archivo en tu carpeta de destino y anota la descarga para no
   repetirla en el futuro.

El monitor de reproducción lee el estado cada **2,5 segundos**, por lo que las
canciones que suenan menos de un ciclo de sondeo pueden pasar inadvertidas. Si
una búsqueda falla repetidamente, se aplica un tiempo de espera de **300 s** por
título antes de reintentarlo.

---

## Descarga

La última versión estable es **v1.2.4** (2026-12-26).

- **[Ver la release v1.2.4](https://github.com/JonathanDevHurtado/Bucamun-Packages/releases/tag/v1.2.4)**
- **[Descargar la última versión](https://github.com/JonathanDevHurtado/Bucamun-Packages/releases/latest)**

### Paquetes disponibles

| Archivo | Formato | Pensado para | Instalación |
| :--- | :--- | :--- | :--- |
| [`bucamun-1.2.4-1.fc45.noarch.rpm`](dist/bucamun-1.2.4-1.fc45.noarch.rpm) | RPM | Fedora 45 | `sudo dnf5 install ./bucamun-1.2.4-1.fc45.noarch.rpm` |
| [`bucamun_1.2.4_all.deb`](dist/bucamun_1.2.4_all.deb) | DEB | Debian / Ubuntu | `sudo apt install ./bucamun_1.2.4_all.deb` |
| [`Bucamun-1.2.4-x86_64.AppImage`](dist/Bucamun-1.2.4-x86_64.AppImage) | AppImage | Cualquier Linux `x86_64` | `chmod +x` y ejecutar |
| [`SHA256SUMS`](dist/SHA256SUMS) | Sumas SHA-256 | Verificación | `sha256sum -c SHA256SUMS` |

También puedes descargar los archivos por terminal:

```bash
gh release download v1.2.4 \
  -R JonathanDevHurtado/Bucamun-Packages \
  -p '*' -D bucamun-1.2.4
cd bucamun-1.2.4
```

### Verificación de integridad

Comprueba siempre las sumas SHA-256 antes de instalar:

```bash
sha256sum -c SHA256SUMS
```

Resultado esperado:

```text
./bucamun-1.2.4-1.fc45.noarch.rpm: La suma coincide
./bucamun_1.2.4_all.deb: La suma coincide
./Bucamun-1.2.4-x86_64.AppImage: La suma coincide
```

| Archivo | SHA-256 |
| :--- | :--- |
| `bucamun-1.2.4-1.fc45.noarch.rpm` | `e61fd582512e5d5f8324c2455a11e50853a215d09c2c59f709b55f3d5a553f69` |
| `bucamun_1.2.4_all.deb` | `d860fa26da18c7e24935affd1693e3f82bfa13826134c329e442700264daa5c7` |
| `Bucamun-1.2.4-x86_64.AppImage` | `348bb2e1ddf1e41b28aacfb4e2ad2a4a5530eb0504776421bce39c513561eff4` |

---

## Requisitos

Bucamun incluye la aplicación, pero **no empaqueta su propio runtime de Python
ni Qt**: utiliza los componentes del sistema. Para funcionar necesitas:

- Linux de escritorio con sesión gráfica **X11 o Wayland**.
- **Python 3** con **PySide6 (Qt 6)** y **`dbus-python`**.
- **FFmpeg** disponible en `PATH`.
- **`yt-dlp`** y **`yt-dlp-ejs`** instalados en el Python del sistema
  (normalmente con `python3 -m pip install --user -U yt-dlp yt-dlp-ejs`).
- Un **runtime JavaScript** (`node`, `deno`, `bun` o `quickjs`) para que
  `yt-dlp` resuelva los retos de YouTube.
- Reproductor con soporte **MPRIS** (o un navegador con la casilla de
  navegadores activada).
- Conexión a Internet para buscar y descargar en YouTube.
- Opcional: bandeja del sistema (StatusNotifier/AppIndicator) y servidor de
  notificaciones del escritorio.

Instalación rápida de dependencias:

```bash
# Fedora
sudo dnf5 install -y python3 python3-pyside6 python3-dbus ffmpeg nodejs
python3 -m pip install --user -U yt-dlp yt-dlp-ejs

# Debian / Ubuntu (con universe habilitado)
sudo apt update
sudo apt install -y python3 python3-dbus ffmpeg python3-pip nodejs \
  python3-pyside6.qtwidgets python3-pyside6.qtnetwork python3-pyside6.qtsvg
python3 -m pip install --user -U yt-dlp yt-dlp-ejs
```

Entorno probado y detalle por distribución: **[`REQUISITOS.md`](REQUISITOS.md)**.

---

## Instalación rápida

### Fedora (RPM)

```bash
sudo dnf5 install ./bucamun-1.2.4-1.fc45.noarch.rpm
bucamun --version    # Bucamun 1.2.4
```

### Debian / Ubuntu (DEB)

```bash
sudo apt install ./bucamun_1.2.4_all.deb
bucamun --version    # Bucamun 1.2.4
```

> **Nota:** el paquete DEB se construyó y revisó en Fedora 45 (sin `dpkg`/`apt`);
> su estructura y metadatos son válidos, pero la instalación con `apt` no se ha
> probado todavía en un sistema Debian/Ubuntu real. Si tu distribución no
> resuelve las dependencias, usa el AppImage.

### Cualquier Linux `x86_64` (AppImage)

```bash
chmod +x Bucamun-1.2.4-x86_64.AppImage
./Bucamun-1.2.4-x86_64.AppImage --version    # Bucamun 1.2.4
./Bucamun-1.2.4-x86_64.AppImage
```

El AppImage es portable: puedes moverlo donde quieras y ejecutarlo desde ahí.
También usa las dependencias del sistema (Python, PySide6, `yt-dlp`, FFmpeg).

Guía detallada con verificación, primera ejecución, autoarranque y
desinstalación: **[`INSTALACION.md`](INSTALACION.md)**.

---

## Primeros pasos

1. Instala las dependencias y el paquete que prefieras.
2. Ejecuta **Bucamun** desde el menú de aplicaciones o con `bucamun`.
3. La carpeta de destino por defecto es **`~/Música/Bucamun`** (según tu
   configuración XDG) y se crea automáticamente si no existe.
4. Si escuchas música en un **navegador**, activa **«Permitir detección desde
   navegadores»**. Viene desactivada por defecto.
5. Pulsa play en tu reproductor y deja que Bucamun haga el resto.

La interfaz muestra el estado del monitoreo, la pista actual, la carpeta de
destino, la tarjeta de búsqueda, la barra de progreso y el registro de
actividad.

---

## Uso

### Controles de la ventana

| Control | Qué hace |
| :--- | :--- |
| **Pausar / Reanudar** | Activa o desactiva el monitoreo automático. El botón cambia de color según el estado. |
| **Abrir última descarga** | Abre el último archivo `.opus` descargado; si aún no hay ninguno, abre la carpeta de destino. Recuerda la última descarga entre reinicios. |
| **Elegir…** | Cambia la carpeta de destino. Se crea si no existe y los audios que contenga se incorporan a la memoria. |
| **Abrir** | Abre la carpeta de destino en tu gestor de archivos. |
| **Accesos rápidos** | Cambian la carpeta de destino con un clic a las ubicaciones predefinidas. |
| **Buscar en tu música** (`Ctrl+F`) | Busca un título en tu biblioteca y en la memoria de descargas; muestra ruta y estado. |
| **Limpiar registro** | Vacía el panel de actividad. |

### Bandeja del sistema

Si tu escritorio ofrece bandeja del sistema (KDE Plasma la incluye de serie),
el icono de Bucamun permite mostrar la ventana, pausar o reanudar el monitoreo,
abrir la última descarga, abrir la carpeta y salir. Hacer clic en una
notificación también abre la carpeta de la descarga.

### Línea de comandos

```bash
bucamun --version      # muestra la versión instalada
bucamun --minimized    # arranca minimizado en la bandeja del sistema
bucamun                # arranque normal
```

---

## Dónde guarda Bucamun tus datos

| Ruta | Contenido |
| :--- | :--- |
| `~/Música/Bucamun/` (según XDG) | Canciones descargadas en formato `.opus`. |
| `~/.local/share/bucamun/history.json` | Memoria de descargas y búsquedas: título, artista, vídeo y ruta. |
| `~/.local/share/bucamun/history.json.lock` | Bloqueo que evita corromper la memoria entre procesos. |
| `~/.local/share/bucamun/bucamun.lock` | Bloqueo de instancia única. |
| `~/.config/Bucamun/Bucamun.conf` | Preferencias de la interfaz: carpeta, casilla de navegadores y última descarga. |

### Privacidad

- **Todo es local**: la biblioteca, la memoria de descargas y las preferencias
  se guardan en tu equipo.
- Bucamun **no** envía estadísticas, no usa cuentas y no requiere suscripción.
- Solo usa la red para consultar YouTube y descargar el audio que falta; no se
  necesita cuenta de YouTube, clave de API ni token.
- Si borras un archivo `.opus` de tu biblioteca, la memoria detectará que ya no
  existe y podrá volver a descargarlo si lo escuchas de nuevo.

---

## Límites y comportamiento conocido

- Solo actúa cuando el reproductor está en estado **`Playing`**.
- Los **navegadores** requieren activar su casilla; por defecto se ignoran.
- La detección de duplicados se hace por **título normalizado**, no por letra
  ni por artista; variantes legítimas como `(Rock Version - Slowed)` se
  conservan, pero canciones distintas con el mismo título podrían tratarse como
  duplicadas.
- Algunas transmisiones parecidas a podcasts o programas se descartan mediante
  una heurística conservadora.
- Las canciones que suenan menos de un ciclo de sondeo (2,5 s) pueden no
  detectarse.
- Youtube puede cambiar sus mecanismos anti-bot; mantener `yt-dlp`, `yt-dlp-ejs`
  y el runtime JavaScript actualizados reduce los errores `HTTP Error 403`.
- Bucamun **no** elude DRM ni licencias: enlaza audio público de YouTube con
  `yt-dlp`, igual que lo haría una descarga manual.
- El paquete DEB no se ha instalado todavía con `apt` en un Debian/Ubuntu real.

---

## Preguntas frecuentes

**¿Necesito una cuenta de YouTube o alguna clave de API?**
No. Solo necesitas conexión a Internet y `yt-dlp` actualizado.

**¿Dónde van las canciones descargadas?**
A `~/Música/Bucamun` por defecto (según tu carpeta de música XDG). Puedes
cambiarla en la ventana con **Elegir…** o los accesos rápidos.

**¿Por qué no detecta lo que suena en mi navegador?**
Porque la casilla **«Permitir detección desde navegadores»** viene desactivada
por defecto. Actívala en la ventana principal.

**¿Por qué no aparece el icono en la bandeja?**
Tu escritorio o entorno puede no ofrecer StatusNotifier/AppIndicator. La ventana
principal funciona igualmente; en GNOME suele hacer falta una extensión de
bandeja.

**¿Se puede usar sin instalar en el sistema?**
Sí, con el AppImage: `chmod +x` y ejecutar. Aun así necesita las dependencias
del sistema.

**¿Bucamun borra o modifica mis canciones existentes?**
No. Solo añade archivos nuevos a la carpeta de destino y no borra tu música.
La desinstalación tampoco elimina tu biblioteca.

**¿Por qué el `.deb` figura como no probado en Debian/Ubuntu?**
Porque se empaquetó en Fedora 45, donde no hay `dpkg`/`apt`; se verificaron el
contenido, los metadatos, las sumas y la estructura, pero falta una prueba real
en Debian/Ubuntu.

---

## Solución de problemas

| Síntoma | Causa probable | Solución |
| :--- | :--- | :--- |
| `No module named 'PySide6'` | Falta PySide6 o está en otro Python | `sudo dnf5 install python3-pyside6` o `sudo apt install python3-pyside6.qtwidgets python3-pyside6.qtnetwork python3-pyside6.qtsvg` |
| `No module named 'dbus'` | Falta `dbus-python` | `sudo dnf5 install python3-dbus` / `sudo apt install python3-dbus` |
| `yt-dlp no está instalado` | Falta `yt-dlp` en el Python de la app | `python3 -m pip install --user -U yt-dlp yt-dlp-ejs` |
| `FFmpeg no está disponible en PATH` | Falta FFmpeg | `sudo dnf5 install ffmpeg` / `sudo apt install ffmpeg` |
| `HTTP Error 403: Forbidden` intermitente | `yt-dlp` desactualizado o sin runtime JS | Actualiza `yt-dlp` y `yt-dlp-ejs`; comprueba que `node --version` o `deno --version` funcionan |
| No detecta lo que suena en el navegador | Casilla de navegadores desactivada | Actívala en la ventana de Bucamun |
| No aparece la bandeja | El escritorio no soporta StatusNotifier | Usa la ventana principal o instala un applet compatible |
| No detecta una canción del reproductor | El reproductor no expone MPRIS o está en pausa | Prueba un reproductor MPRIS compatible y reproduce la pista |

Más detalles en **[`REQUISITOS.md`](REQUISITOS.md#7-solución-rápida-de-problemas-de-dependencias)**.

---

## Documentación

| Documento | Contenido |
| :--- | :--- |
| [`REQUISITOS.md`](REQUISITOS.md) | Entorno probado, requisitos mínimos, dependencias en Fedora y Debian/Ubuntu, comprobación y problemas típicos |
| [`INSTALACION.md`](INSTALACION.md) | Descarga, verificación SHA-256, instalación RPM/DEB/AppImage, primera ejecución, uso, autoarranque y desinstalación |
| [`CHANGELOG.md`](CHANGELOG.md) | Historial de versiones de Bucamun |
| [`LICENSE`](LICENSE) | Licencia MIT |

---

## Licencia

Distribuido bajo licencia **MIT**. Consulta [`LICENSE`](LICENSE).

---

<p align="center">
  <sub>Bucamun · Aplicación de escritorio para Linux · v1.2.4</sub>
</p>
