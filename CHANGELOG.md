# Historial de versiones — Bucamun

Cambios visibles para el usuario en cada versión publicada.

## 1.2.4 — 2026-12-26

- **Nuevo tema visual**: fondo ruby azulado con textura cristalina, tarjetas
  translúcidas, botones de madera lisa con estados claros y barra de progreso
  ruby→azul.
- **Pausar y reanudar sin errores**: si se reanuda el monitoreo justo mientras
  se estaba deteniendo, el estado queda correcto y no se pierde el
  seguimiento.
- **Abrir última descarga**: ahora abre el archivo `.opus` real (antes abría la
  carpeta), recuerda la última descarga entre reinicios y también está
  disponible en el menú de la bandeja.
- **Carpeta de destino**: los botones **Elegir…** y los accesos rápidos crean la
  carpeta si no existe, avisan si hay un error y añaden a la memoria las
  canciones que ya contenga.
- **Buscador**: resultado seleccionable y copiable, indicación visual de
  encontrado/no encontrado, contador de memoria actualizado y atajo `Ctrl+F`.
- **Limpiar registro**: se desactiva automáticamente cuando el registro está
  vacío.
- **Bandeja y notificaciones**: menú de bandeja completo y aviso si la carpeta
  no se puede abrir.
- Se amplió la batería de pruebas automatizadas y se verificó la interfaz real.

## 1.2.3 — 2026-12-26

- **Carpeta de destino por defecto en tu música**: ahora es `~/Música/Bucamun`
  (o `<carpeta de música XDG>/Bucamun`), en lugar de una carpeta concreta de
  `~/Music`.
- La carpeta de destino se **crea automáticamente** al arrancar.
- Los accesos rápidos y la etiqueta de la interfaz muestran primero la carpeta
  `Bucamun`.
- Las carpetas antiguas de `~/Music` se siguen consultando para evitar
  duplicados.
- Verificación de la resolución de carpetas XDG.

## 1.2.2 — 2026-12-26

- **Búsqueda tolerante a emojis y símbolos**: una consulta con caracteres
  especiales en el artista ya no hace que YouTube devuelva cero resultados.
- Si la búsqueda con el artista no encuentra nada, se reintenta solo con el
  título y después con el título normalizado.

## 1.2.1 — 2026-12-26

- **Instancia única**: abrir Bucamun dos veces ya no duplica descargas; la
  segunda instancia avisa a la ventana abierta y se cierra.
- **Memoria segura entre procesos**: la memoria de descargas se protege con
  bloqueo para no perder entradas.
- **Sincronización inicial**: al arrancar se incorporan a la memoria los audios
  que ya existían antes de la memoria persistente, sin pisar datos conocidos.

## 1.2.0 — 2026-12-26

- **Memoria persistente de descargas**: cada canción descargada se registra con
  título, artista, vídeo y ruta. Si el archivo se borra, se detecta y puede
  volver a descargarse.
- **Detección de duplicados reforzada**: se consultan los archivos locales y la
  memoria antes de descargar, y se reconoce un vídeo ya descargado aunque el
  nombre del archivo no coincida con el título mostrado por el reproductor.
- **Buscador «Buscar en tu música»**: comprueba si una canción ya está en tu
  biblioteca o en la memoria, mostrando ruta y origen.
- Contador de canciones recordadas en la interfaz.

## 1.1.0 — 2026-12-26

- **Nueva interfaz**: tema oscuro, tarjetas de estado, carpeta y opciones, barra
  de progreso, accesos rápidos y registro de actividad.
- **Bandeja del sistema** con pausar/reanudar, abrir carpeta y salir; las
  notificaciones abren la última descarga al hacer clic.
- **Persistencia** de la carpeta de destino y de la preferencia de navegadores.
- **Cola de descargas** en segundo plano para que la ventana no se bloquee.
- **Filtro de navegadores ampliado** y procesamiento solo de reproductores en
  estado `Playing`.
- **Emparejamiento de títulos mejorado**: sin acentos, etiquetas de YouTube,
  `feat.`, formato `Artista - Título` y sin falsos positivos por subcadenas.
- **Descargas más robustas**: reintentos, progreso, cancelación, detección del
  `.opus` resultante y mensajes de error claros.
- **Mitigación del error 403 intermitente de YouTube**: detección de runtime
  JavaScript y reintento con clientes alternativos.
- Heurística para descartar podcasts o programas evidentes.
- **Icono propio** y lanzador `bucamun` para repositorio, RPM, DEB y AppImage.
- **Paquetes reales**: RPM `noarch`, AppImage `x86_64` y DEB `all`, con
  `SHA256SUMS`.

## 1.0.0 — 2026-12-26

- Primera versión de Bucamun: monitoreo MPRIS, filtro de navegadores,
  comparación de títulos y descarga en `.opus` de máxima calidad con
  `yt-dlp` + FFmpeg.
- Empaquetado inicial en RPM.
