# Manual de Uso

Este manual describe el funcionamiento y la interacción con **Teelagram Downloader** a través de sus dos interfaces: la **Línea de Comandos (CLI)** y el **Bot de Administración de Telegram**.

---

## 1. Interfaz de Línea de Comandos (CLI)

El punto de entrada por terminal es `main.py`.

```bash
python main.py <comando>
```

### 1.1. `python main.py auth`
* **Objetivo**: Generar la sesión de usuario autenticada de Telethon MTProto.
* **Requisitos**: `API_ID` y `API_HASH` configurados en `.env`.
* **Proceso**:
  1. Conecta con los servidores de Telegram.
  2. Solicita el número telefónico (si no está en `PHONE_NUMBER`).
  3. Solicita el código de verificación recibido en Telegram.
  4. Si la cuenta posee contraseña de 2 pasos (2FA), la solicita interactivamente.
  5. Guarda la sesión en `data/telegram_session.session`.

### 1.2. `python main.py list-chats`
* **Objetivo**: Listar los últimos 50 diálogos de la cuenta para identificar el `CHAT_ID` del canal o grupo deseado.
* **Resultado**: Tabla formateada con `TYPE` (Canal, Supergrupo, Grupo, Usuario), `CHAT_ID` y `NAME`.

### 1.3. `python main.py scan`
* **Objetivo**: Escanear el historial completo de mensajes en el chat configurado (`CHAT_ID`) y registrar todos los archivos multimedia adjuntos en la base de datos SQLite con estado `PENDIENTE`.
* **Comportamiento**:
  - Evita duplicados mediante la restricción única `UNIQUE(chat_id, message_id)`.
  - Reporta en consola el total de mensajes revisados y los nuevos archivos agregados a la cola.

### 1.4. `python main.py start`
* **Objetivo**: Iniciar el servicio completo en segundo plano.
* **Componentes concurrentes que se activan**:
  - **Escuchador en tiempo real**: Detecta nuevos archivos subidos al chat mientras el bot está corriendo.
  - **Motor de descargas (QueueManager)**: Procesa secuencialmente los archivos en cola según su prioridad.
  - **Bot de administración**: Atiende comandos y solicitudes de administradores autorizados.
  - **Dashboard de consola**: Muestra velocidad en tiempo real, ETA, tamaño y porcentaje de avance.

### 1.5. `python main.py status`
* **Objetivo**: Consultar rápidamente la base de datos sin conectarse a la red para ver el resumen estadístico (`TOTAL`, `PENDIENTE`, `DESCARGANDO`, `COMPLETADO`, `ERROR`, `CANCELADO`) y los últimos 15 registros.

---

## 2. Bot de Administración de Telegram

El bot permite administrar todo el sistema desde la aplicación de Telegram en el teléfono o escritorio.

### 2.1. Panel Principal (`/start`)
Muestra el panel de control general con el estado de Telethon, el monitor de chat, la cola de descargas y métricas acumuladas, con botones de acceso directo.

### 2.2. Estado y Descarga Activa (`/status`)
Muestra los indicadores de conexión y la barra de progreso gráfica de la descarga activa:
```text
⬇️ Descarga Actual:
📄 Video_4K_Parte1.mkv

[██████░░░░] 62.4%

💾 Progreso: 1.25 GB / 2.00 GB
⚡ Velocidad: 14.80 MB/s
⏱️ ETA: 00:00:51
```

### 2.3. Explorador de Archivos (`/files`)
Interfaz paginada para navegar por todos los archivos indexados con filtros:
* `• Todos •`
* `• Pendientes •`
* `• Descargando •`
* `• Completados •`
* `• Errores •`

### 2.4. Control de la Cola de Descargas
* `/queue`: Muestra los primeros 10 archivos en espera y señala cuáles tienen prioridad máxima (`🔝`).
* `/start_downloads`: Inicia o reanuda la cola de descargas.
* `/stop_downloads`: Pausa la cola para que no comiencen nuevos archivos (la descarga actual continúa).
* `/cancel`: Cancela inmediatamente la descarga activa actual conservando el archivo `.part` para reanudarlo después.
* `/priority <ID>`: Mueve el archivo especificado al tope de la cola (`priority=1000`).
* `/priority <ID> 0`: Devuelve el archivo al orden normal de llegada (`priority=0`).
* `/retry`: Reinicia a `PENDIENTE` todos los archivos en estado `ERROR` o `CANCELADO`.
* `/retry <ID>`: Reinicia a `PENDIENTE` un archivo específico por su ID.

### 2.5. Flujo de Detección en Tiempo Real
Cuando se envía un nuevo archivo al canal monitoreado:
* **Si `AUTO_DOWNLOAD=false`**: El bot envía una alerta con los botones `[ 📥 Descargar ]` y `[ ❌ Ignorar ]`.
* **Si `AUTO_DOWNLOAD=true`**: El bot notifica que el archivo fue encolado automáticamente para descarga.

### 2.6. Comandos Opcionales de JDownloader 2
* `/jd`: Abre el panel interactivo de JDownloader 2 con estado del motor, paquetes activos y controles.
* `/jd <enlaces>` o mensaje con URLs: Envía las URLs al Linkgrabber de JDownloader 2.
* `/jd_devices`: Lista los dispositivos vinculados a la cuenta MyJDownloader.
* `/jd_start` / `/jd_stop` / `/jd_pause` / `/jd_clean`: Control remoto del motor de JDownloader.
