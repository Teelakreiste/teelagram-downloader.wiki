# Base de Datos y Persistencia

Esta página documenta el sistema de persistencia basado en **SQLite**, el esquema relacional de la tabla `downloads`, la máquina de estados y las migraciones automáticas.

---

## 1. Archivo y Conexión

* **Ruta de Base de Datos**: `data/downloads.db` (ubicación parametrizable mediante `DATA_DIR` en `.env`).
* **Manejador**: Módulo nativo `sqlite3` de Python.
* **Configuración de Conexión**:
  - `timeout=30.0`: Previene bloqueos por operaciones concurrentes.
  - `conn.row_factory = sqlite3.Row`: Permite acceso a los campos por nombre de columna.

---

## 2. Esquema Relacional de la Tabla `downloads`

```sql
CREATE TABLE IF NOT EXISTS downloads (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    chat_id INTEGER NOT NULL,
    message_id INTEGER NOT NULL,
    file_name TEXT NOT NULL,
    file_path TEXT NOT NULL,
    file_size INTEGER NOT NULL,
    downloaded_size INTEGER DEFAULT 0,
    status TEXT NOT NULL CHECK(status IN ('PENDIENTE', 'DESCARGANDO', 'COMPLETADO', 'ERROR', 'CANCELADO')),
    date_detected TEXT,
    date_started TEXT,
    date_completed TEXT,
    last_error TEXT,
    retry_count INTEGER DEFAULT 0,
    mime_type TEXT,
    priority INTEGER DEFAULT 0,
    UNIQUE(chat_id, message_id)
);
```

### 2.1. Descripción de Columnas

| Columna | Tipo | Descripción |
| :--- | :--- | :--- |
| `id` | `INTEGER` | Identificador único autoincremental de la tarea. |
| `chat_id` | `INTEGER` | ID de Telegram del canal o supergrupo origen. |
| `message_id` | `INTEGER` | ID del mensaje en Telegram que contiene el archivo. |
| `file_name` | `TEXT` | Nombre sanitizado del archivo extraído de los metadatos. |
| `file_path` | `TEXT` | Ruta completa del archivo destino en disco. |
| `file_size` | `INTEGER` | Tamaño total del archivo en bytes. |
| `downloaded_size` | `INTEGER` | Bytes transferidos físicamente en disco. |
| `status` | `TEXT` | Estado actual del ciclo de vida (`DownloadState`). |
| `date_detected` | `TEXT` | Marca temporal (ISO 8601) de detección del mensaje. |
| `date_started` | `TEXT` | Marca temporal (ISO 8601) de inicio de la descarga. |
| `date_completed` | `TEXT` | Marca temporal (ISO 8601) de finalización y verificación. |
| `last_error` | `TEXT` | Mensaje descriptivo del último error ocurrido. |
| `retry_count` | `INTEGER` | Contador de reintentos consecutivos (máximo 5). |
| `mime_type` | `TEXT` | Tipo MIME del documento de Telegram. |
| `priority` | `INTEGER` | Nivel de prioridad en la cola (mayor valor = primero en cola). |

### 2.2. Unicidad e Idempotencia
La restricción `UNIQUE(chat_id, message_id)` garantiza que los escaneos repetidos (`main.py scan`) nunca dupliquen archivos existentes en la base de datos.

---

## 3. Máquina de Estados del Ciclo de Vida

```mermaid
stateDiagram-v2
    [*] --> PENDIENTE : Detección / Escaneo / Aprobación

    PENDIENTE --> DESCARGANDO : QueueManager inicia transferencia
    PENDIENTE --> CANCELADO : Usuario ignora desde el Bot

    DESCARGANDO --> COMPLETADO : Descarga y verificación exitosa
    DESCARGANDO --> ERROR : Fallo de red / disco / reintentos agotados
    DESCARGANDO --> CANCELADO : Cancelación por usuario (/cancel)

    ERROR --> PENDIENTE : /retry o /retry <ID>
    CANCELADO --> PENDIENTE : /retry o aprobación posterior

    COMPLETADO --> [*]
```

---

## 4. Migraciones Automáticas en Código

La clase [`Database`](https://github.com/Teelakreiste/teelagram-downloader/blob/main/src/database/database.py) incluye un sistema de migración automática al iniciar:

```python
existing_cols = [row[1] for row in cursor.execute("PRAGMA table_info(downloads)").fetchall()]
if "priority" not in existing_cols:
    cursor.execute("ALTER TABLE downloads ADD COLUMN priority INTEGER DEFAULT 0")
    logger.info("Migración DB: columna 'priority' agregada a la tabla downloads.")
```

Esto permite que bases de datos creadas con versiones anteriores del código se actualicen sin requerir scripts manuales.
