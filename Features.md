# Características y Funcionalidades

Esta página describe las características técnicas implementadas en **Teelagram Downloader**, basadas en el código fuente del proyecto.

---

## 1. Descargas de Gran Tamaño con MTProto (4 GB+)

* **Problema resuelto**: La API estándar de bots de Telegram impone un límite estricto de 20 MB (descarga) o 50 MB (subida) por archivo.
* **Implementación**: Teelagram Downloader utiliza la librería `Telethon` para conectarse a Telegram como un cliente de usuario real (`TelegramClient`). Esto permite descargar cualquier archivo soportado por la plataforma (hasta 4 GB o más en cuentas Telegram Premium o estándares) directamente desde los Data Centers de Telegram.

---

## 2. Descarga Paralela Multiconexión (`ParallelFileTransferrer`)

* **Ubicación**: [`src/downloads/downloader.py`](https://github.com/Teelakreiste/teelagram-downloader/blob/main/src/downloads/downloader.py).
* **Mecanismo**:
  - Abre un pool de hasta `PARALLEL_CONNECTIONS` conexiones de transporte (`MTProtoSender`) concurrentes hacia la dirección IP del Data Center (DC) donde reside el archivo.
  - Divide el archivo en bloques de **512 KB** (`CHUNK_SIZE = 512 * 1024`) y los distribuye entre los canales paralelos mediante una cola `asyncio.Queue`.
  - Un hilo de escritura secuencial (`writer_loop`) ensambla los bloques en orden en el archivo local utilizando variables de condición `asyncio.Condition`.
  - Si el pool paralelo no puede establecerse tras 3 intentos, el sistema cambia automáticamente a un modo secuencial de respaldo (`_download_sequential`).

---

## 3. Reanudación Segura de Descargas (`.part`) y Alineación de Bloques

* **Ubicación**: [`src/downloads/downloader.py`](https://github.com/Teelakreiste/teelagram-downloader/blob/main/src/downloads/downloader.py).
* **Mecanismo**:
  - Mientras la descarga está activa, el archivo se guarda temporalmente con la extensión `.part` (ej. `video.mkv.part`).
  - Al iniciar o reanudar una descarga, se verifica el tamaño del archivo `.part` existente y se alinea hacia abajo a un múltiplo exacto de **128 KB** (`ALIGNMENT_SIZE = 128 * 1024`), que es el requisito estricto de offset de MTProto.
  - La descarga continúa exactamente desde el byte alineado sin necesidad de descargar nuevamente los datos previos.
  - Al completar la transferencia, se verifica el tamaño final contra los metadatos del documento y se renombra atómicamente a su nombre definitivo (`os.replace`).

---

## 4. Renovación Automática de Referencias de Archivo Expiradas

* **Ubicación**: [`src/downloads/downloader.py`](https://github.com/Teelakreiste/teelagram-downloader/blob/main/src/downloads/downloader.py).
* **Mecanismo**:
  - En descargas largas de archivos voluminosos, Telegram puede invalidar la referencia del archivo emitiendo `telethon.errors.FileReferenceExpiredError`.
  - El descargador captura esta excepción, invoca el callback `refresh_media_callback()` para re-consultar el mensaje original a través de Telethon, obtiene una referencia de archivo fresca y reanuda la transferencia sin reiniciar desde cero.

---

## 5. Control de Cola Persistente y Prioridades Dinámicas

* **Ubicación**: [`src/downloads/queue_manager.py`](https://github.com/Teelakreiste/teelagram-downloader/blob/main/src/downloads/queue_manager.py) y [`src/database/repository.py`](https://github.com/Teelakreiste/teelagram-downloader/blob/main/src/database/repository.py).
* **Mecanismo**:
  - Las tareas se ordenan mediante `ORDER BY priority DESC, id ASC`.
  - Los administradores pueden enviar `/priority <ID>` para mover un archivo inmediatamente al primer lugar de la cola (`priority=1000`).
  - Al finalizar una descarga, se toma automáticamente el siguiente archivo con mayor prioridad.
  - Límite de seguridad: cada archivo tiene un contador de reintentos (`retry_count`). Si falla 5 veces consecutivas, se marca en estado `ERROR` y la cola continúa con el siguiente para evitar bloqueos infinitos.

---

## 6. Verificación Previa de Espacio en Disco

* **Ubicación**: [`src/utils/filesystem.py`](https://github.com/Teelakreiste/teelagram-downloader/blob/main/src/utils/filesystem.py).
* **Mecanismo**:
  - Antes de escribir en disco, `check_disk_space()` calcula el espacio libre disponible mediante `shutil.disk_usage`.
  - Si el espacio libre es menor a los bytes faltantes para completar la descarga, la tarea se detiene de inmediato, pasa a estado `ERROR` y se notifica al administrador en Telegram, evitando que el disco se llene por completo.

---

## 7. Detección de Conjuntos Comprimidos Multivolumen

* **Ubicación**: [`src/downloads/downloader.py`](https://github.com/Teelakreiste/teelagram-downloader/blob/main/src/downloads/downloader.py).
* **Mecanismo**:
  - Al finalizar la descarga de un archivo, la función `check_split_archive_group` evalúa si el nombre corresponde a un archivo dividido multivolumen (ej. `.part01.rar`, `.part02.rar` o `.7z.001`, `.zip.002`).
  - Si todas las partes están descargadas en el directorio, emite una alerta informativa en los registros indicando que el conjunto está completo y listo para ser descomprimido.

---

## 8. Notificaciones en Tiempo Real y Throttling Adaptativo

* **Ubicación**: [`src/bot/notifications.py`](https://github.com/Teelakreiste/teelagram-downloader/blob/main/src/bot/notifications.py).
* **Mecanismo**:
  - Edición en vivo del mensaje de Telegram con barra de progreso gráfica (`render_progress_bar`), porcentaje, velocidad y tiempo estimado restante (ETA).
  - Respeta el intervalo `BOT_PROGRESS_UPDATE_INTERVAL` (mínimo 1.0s, por defecto 2.0s) y captura excepciones `RetryAfter` para evitar que la API de Telegram sancione al bot por exceso de peticiones.
