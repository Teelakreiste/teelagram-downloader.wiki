# Arquitectura del Sistema

Esta página detalla la arquitectura interna, los patrones de diseño, los flujos de datos y el modelo de concurrencia de **Teelagram Downloader**.

---

## 1. Diseño por Capas

El proyecto está organizado en 8 capas desacopladas con responsabilidades bien delimitadas:

```mermaid
flowchart TB
    subgraph UI_Layer [Capa de Interfaces]
        CLI[Consola CLI - main.py]
        BotAPI[Telegram Bot API]
    end

    subgraph Bot_Layer [Capa del Bot de Administración]
        ABM[AdminBotManager]
        BH[BotHandlers]
        BN[BotNotifier]
    end

    subgraph Services_Layer [Capa de Servicios de Negocio]
        SS[ScanService]
        DS[DownloadService]
        STS[StatusService]
        JDS[JDownloaderService\n(Opcional)]
    end

    subgraph Core_Layer [Capa de Dominio]
        Models[DownloadItem / DownloadState]
    end

    subgraph Downloads_Layer [Capa de Descarga MTProto]
        QM[QueueManager]
        FD[FileDownloader]
        PFT[ParallelFileTransferrer]
    end

    subgraph Telegram_Layer [Capa de Conectividad Telegram]
        TCM[TelegramClientManager]
        TMH[TelegramMessageHandler]
    end

    subgraph Data_Layer [Capa de Persistencia]
        Repo[DownloadRepository]
        DB[Database SQLite]
    end

    CLI --> TCM
    CLI --> QM
    BotAPI <--> ABM
    ABM --> BH
    BH --> SS
    BH --> DS
    BH --> STS
    BH -.-> JDS
    BN -.-> BotAPI

    SS --> TCM
    SS --> Repo
    DS --> QM
    DS --> Repo
    STS --> Repo
    STS --> QM

    QM --> FD
    QM --> Repo
    QM -.-> BN
    FD --> PFT
    PFT <--> Telegram_Layer

    Repo --> DB
    TMH --> Repo
```

---

## 2. Responsabilidades por Módulo

### 2.1. Capa de Configuración (`src/config/settings.py`)
- Dataclass `Config` con validación de tipos, rangos de seguridad y valores por defecto.
- Carga centralizada con `python-dotenv`.

### 2.2. Capa de Dominio (`src/core/models.py`)
- **`DownloadState`**: Enum con los 5 estados: `PENDIENTE`, `DESCARGANDO`, `COMPLETADO`, `ERROR`, `CANCELADO`.
- **`DownloadItem`**: Dataclass representativa de una tarea de descarga con campos para identificación de mensaje, rutas físicas, tamaños, fechas, reintentos y prioridad.

### 2.3. Capa de Persistencia (`src/database/`)
- **`database.py`**: Gestión de la conexión a `data/downloads.db`, creación de tabla con restricción `UNIQUE(chat_id, message_id)`, bloqueo de concurrencia y migración automática de esquema (columna `priority`).
- **`repository.py`**: Patrón Repositorio (`DownloadRepository`) para consultas, paginación con filtros (`ALL`, `PENDIENTE`, `DESCARGANDO`, `COMPLETADO`, `ERROR`, `CANCELADO`), inserción idempotente y actualización de progreso.

### 2.4. Capa de Conectividad Telegram (`src/telegram/`)
- **`client.py`**: `TelegramClientManager` gestiona el ciclo de vida de Telethon, autenticación interactiva (con soporte 2FA) y escaneo histórico de mensajes.
- **`message_handler.py`**: `TelegramMessageHandler` extrae metadatos de documentos adjuntos, sanitiza nombres de archivo y escucha eventos en vivo `events.NewMessage`.

### 2.5. Capa de Motor de Descargas (`src/downloads/`)
- **`downloader.py`**:
  - `ParallelFileTransferrer`: Mantiene un pool de conexiones `MTProtoSender` concurrentes hacia el Data Center (DC) correspondiente al archivo.
  - `FileDownloader`: Descarga por bloques de 512 KB con alineación obligatoria de 128 KB para permitir reanudación de archivos parciales (`.part`), verificación de espacio en disco, renovación de `FileReferenceExpiredError` y detección de archivos comprimidos multivolumen.
- **`queue_manager.py`**:
  - `QueueManager`: Bucle asíncrono continuo `process_queue_loop()` que procesa las tareas según `priority DESC, id ASC`, gestiona el límite de reintentos (máximo 5), notifica eventos y renderiza el dashboard de terminal.

### 2.6. Capa de Servicios Compartidos (`src/services/`)
- **`scan_service.py`**: Coordinación de escaneo histórico de mensajes.
- **`download_service.py`**: Operaciones de control de cola (iniciar, pausar, cancelar, aprobar, ignorar, priorizar, reintentar).
- **`status_service.py`**: Métricas de estado, conexiones y archivos paginados formateados para la UI.
- **`jdownloader_service.py` [Opcional]**: Extracción de URLs y comunicación con la API de MyJDownloader.

### 2.7. Capa del Bot de Administración (`src/bot/`)
- **`bot.py`**: Inicialización del framework `python-telegram-bot`, configuración de comandos en UI (`set_my_commands`) y polling en segundo plano.
- **`handlers.py`**: Controladores de comandos y eventos de botones con validación de lista blanca (`ADMIN_USER_IDS`).
- **`keyboards.py`**: Teclados inline (`InlineKeyboardMarkup`) para navegación, paginación y confirmaciones.
- **`notifications.py`**: Envío de alertas y actualización periódica de la barra de progreso con control de frecuencia (*rate limiting*).

---

## 3. Flujo de Descarga y Reanudación

```mermaid
sequenceDiagram
    autonumber
    participant TG as Telegram Data Centers
    participant TMH as Message Handler
    participant DB as SQLite DB
    participant Bot as Admin Bot
    participant QM as Queue Manager
    participant FD as File Downloader
    participant FS as Almacenamiento Local

    TG->>TMH: Nuevo archivo detectado en chat
    TMH->>DB: Inserción atómica (Estado: PENDIENTE)
    
    QM->>DB: Extraer siguiente tarea (priority DESC, id ASC)
    DB-->>QM: DownloadItem
    
    QM->>FD: Iniciar download_item()
    FD->>FS: check_disk_space()
    
    alt Archivo .part existe en disco
        FD->>FS: Calcular offset alineado a 128 KB
        FD->>DB: update_status(DESCARGANDO, offset)
    else Nueva descarga
        FD->>FS: Crear archivo .part
        FD->>DB: update_status(DESCARGANDO, 0)
    end

    loop Chunks de 512 KB en paralelo
        FD->>TG: Petición GetFileRequest a DC
        TG-->>FD: Datos binarios del bloque
        FD->>FS: Escritura secuencial en .part
        FD->>DB: update_progress() [cada 3s]
        FD->>Bot: update_progress_notification() [con throttling]
    end

    alt Descarga exitosa y verificada
        FD->>FS: Renombrar .part a archivo final
        FD->>DB: update_status(COMPLETADO)
        FD->>Bot: Notificar completado
    else Error / Cancelación
        FD->>FS: Preservar .part
        FD->>DB: update_status(ERROR o CANCELADO)
        FD->>Bot: Notificar error
    end
```

---

## 4. Modelo de Concurrencia y Sincronización

1. **Bucle Asíncrono Principal (`asyncio`)**:
   - `main.py` lanza concurrentemente en el mismo bucle de eventos:
     - El bucle de cola `QueueManager.process_queue_loop()`.
     - El escuchador de mensajes en vivo de Telethon.
     - El polling del bot de administración (`Application.updater.start_polling()`).
2. **Descarga Multiconexión**:
   - `ParallelFileTransferrer` crea hasta `PARALLEL_CONNECTIONS` instancias de `MTProtoSender`.
   - Una cola `asyncio.Queue` distribuye los números de parte entre los trabajadores paralelos.
   - Una corutina de escritura secuencial (`writer_loop`) utiliza `asyncio.Condition` para garantizar que los bloques se escriban en disco en el orden estricto correspondiente.
3. **Persistencia Segura en SQLite**:
   - Conexiones de corta duración con `timeout=30.0` y transacciones atómicas por operación.
4. **Integración con MyJDownloader (Opcional)**:
   - Dado que la librería `myjdapi` es sincrónica/bloqueante, todas sus llamadas se delegan a hilos del sistema mediante `asyncio.to_thread` para no bloquear el bucle de eventos principal de la aplicación.
