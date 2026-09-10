# Configuración y Variables de Entorno

Toda la configuración de **Teelagram Downloader** se gestiona mediante variables de entorno cargadas automáticamente desde un archivo `.env` en la raíz del proyecto.

---

## 1. Tabla de Parámetros de Configuración

| Variable | Tipo | Obligatorio | Valor por Defecto | Descripción |
| :--- | :--- | :---: | :--- | :--- |
| `API_ID` | `int` | **Sí** | *(Ninguno)* | ID numérico de aplicación obtenido en [my.telegram.org](https://my.telegram.org). |
| `API_HASH` | `str` | **Sí** | *(Ninguno)* | Hash hexadecimal de la aplicación en [my.telegram.org](https://my.telegram.org). |
| `PHONE_NUMBER` | `str` | No | `""` | Número telefónico de la cuenta con prefijo internacional (ej. `+573001234567`). |
| `CHAT_ID` | `int` | Condicional | `0` | ID del canal, supergrupo o chat origen (generalmente inicia con `-100`). Obligatorio para `scan` y `start`. |
| `BOT_TOKEN` | `str` | No | `None` | Token del Bot de administración obtenido en [@BotFather](https://t.me/BotFather). |
| `ADMIN_USER_IDS` | `list[int]` | No | `[]` | Lista de IDs numéricos de Telegram autorizados para usar el bot, separados por comas (ej. `123456789,987654321`). |
| `AUTO_DOWNLOAD` | `bool` | No | `false` | Si es `true`, los archivos nuevos detectados en vivo se agregan automáticamente a la cola. Si es `false`, el bot solicita aprobación manual. |
| `BOT_PROGRESS_UPDATE_INTERVAL` | `float` | No | `2.0` | Intervalo mínimo en segundos entre ediciones consecutivas del mensaje de progreso en el bot (mínimo 1.0s). |
| `MAX_CONCURRENT_DOWNLOADS` | `int` | No | `1` | Cantidad máxima de archivos descargados simultáneamente por la cola. |
| `PARALLEL_CONNECTIONS` | `int` | No | `4` | Conexiones paralelas concurrentes por archivo para acelerar la descarga MTProto (mínimo 1, recomendado 4-8). |
| `MIN_DISK_SPACE_GB` | `float` | No | `5.0` | Espacio libre mínimo en gigabytes requerido en el disco antes de autorizar una descarga. |
| `DOWNLOAD_DIR` | `str` | No | `./downloads` | Carpeta de destino de los archivos descargados. |
| `DATA_DIR` | `str` | No | `./data` | Carpeta para la base de datos `downloads.db` y la sesión `telegram_session.session`. |
| `LOG_DIR` | `str` | No | `./logs` | Carpeta para los registros de `downloader.log`. |
| `JDOWNLOADER_EMAIL` | `str` | No | `None` | Correo de la cuenta en [my.jdownloader.org](https://my.jdownloader.org) (para integración opcional). |
| `JDOWNLOADER_PASSWORD` | `str` | No | `None` | Contraseña de la cuenta en [my.jdownloader.org](https://my.jdownloader.org). |
| `JDOWNLOADER_DEVICE_NAME` | `str` | No | `None` | Nombre del dispositivo en MyJDownloader (ej. `jdownloader-2`). Si se omite, usa el primero disponible. |
| `JDOWNLOADER_AUTOSTART` | `bool` | No | `true` | Si es `true`, inicia automáticamente las descargas enviadas a JDownloader. |
| `JDOWNLOADER_NETWORK` | `str` | No | `teelagram-jdownloader` | Nombre de la red Docker compartida con JDownloader 2. |

---

## 2. Plantilla de Configuración Completa (`.env`)

```env
# ========================================================
# 1. CREDENCIALES TELETHON (MTProto - Cuenta de Usuario)
# ========================================================
API_ID=12345678
API_HASH=0123456789abcdef0123456789abcdef
PHONE_NUMBER=+573001234567

# ========================================================
# 2. CHAT DE ORIGEN
# ========================================================
CHAT_ID=-1001234567890

# ========================================================
# 3. BOT DE ADMINISTRACIÓN (Telegram Bot API)
# ========================================================
BOT_TOKEN=123456789:ABCdefGHIjklMNOpqrsTUVwxyz
ADMIN_USER_IDS=123456789,987654321

# ========================================================
# 4. COMPORTAMIENTO DE DESCARGA Y COLA
# ========================================================
AUTO_DOWNLOAD=false
BOT_PROGRESS_UPDATE_INTERVAL=2.0
MAX_CONCURRENT_DOWNLOADS=1
PARALLEL_CONNECTIONS=4
MIN_DISK_SPACE_GB=5.0

# ========================================================
# 5. DIRECTORIOS Y RUTAS
# ========================================================
DOWNLOAD_DIR=./downloads
DATA_DIR=./data
LOG_DIR=./logs

# ========================================================
# 6. INTEGRACIÓN OPCIONAL CON MYJDOWNLOADER
# ========================================================
JDOWNLOADER_EMAIL=usuario@ejemplo.com
JDOWNLOADER_PASSWORD=contrasena_segura
JDOWNLOADER_DEVICE_NAME=jdownloader-2
JDOWNLOADER_AUTOSTART=true
JDOWNLOADER_NETWORK=teelagram-jdownloader
```

---

## 3. Validaciones de Arranque en Código

Al ejecutarse, la clase [`Config.load()`](https://github.com/Teelakreiste/teelagram-downloader/blob/main/src/config/settings.py) aplica las siguientes reglas estrictas:

1. **Credenciales Vacías o de Ejemplo**: Si `API_ID` o `API_HASH` no están definidos, o si `API_HASH` contiene el valor por defecto `"your_api_hash_here"`, el programa se detiene de inmediato informando el error.
2. **Límites de Seguridad**:
   - `PARALLEL_CONNECTIONS`: Si es menor a 1, se fuerza a 1.
   - `BOT_PROGRESS_UPDATE_INTERVAL`: Si es menor a 1.0 segundos, se fuerza a 1.0 para proteger la cuenta contra sanciones de Telegram.
3. **Creación Automática de Carpetas**: Se invocan llamadas a `os.makedirs(..., exist_ok=True)` para asegurar que las carpetas de datos, descargas y logs existan físicamente antes de iniciar los servicios.
