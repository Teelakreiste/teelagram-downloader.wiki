# Preguntas Frecuentes (FAQ)

Esta página responde a las dudas técnicas y operativas más frecuentes sobre **Teelagram Downloader**.

---

## 1. Preguntas Generales

### ¿Por qué este proyecto utiliza Telethon (MTProto) en lugar de la API estándar de Bots para descargar?
La API de bots de Telegram impone un límite estricto de **20 MB** (descarga) y **50 MB** (subida) por archivo. Al conectarse con **Telethon** como un cliente de usuario MTProto nativo, el sistema puede descargar archivos de **hasta 4 GB o más** (el límite máximo soportado por Telegram) a velocidad máxima multicolección.

### ¿El proyecto requiere JDownloader 2 para funcionar?
**No.** La integración con JDownloader 2 es completamente **opcional**. Teelagram Downloader funciona de forma autónoma para descargar cualquier archivo multimedia desde canales o grupos de Telegram sin necesidad de instalar o ejecutar JDownloader 2.

### ¿Qué ocurre si se apaga el servidor o se interrumpe una descarga grande a la mitad?
El sistema guarda los archivos en progreso con la extensión `.part` y registra el avance en `data/downloads.db`. Al reiniciar el servicio o ejecutar `/start_downloads`, el motor reanuda la descarga exactamente desde el último bloque descargado (alineado a 128 KB), sin perder los datos previamente transferidos.

---

## 2. Configuración y Operación

### ¿Cómo obtengo mi `API_ID` y `API_HASH`?
Debe iniciar sesión con su número de teléfono en [https://my.telegram.org](https://my.telegram.org), acceder a la sección *API development tools* y crear una aplicación. Telegram le proporcionará inmediatamente un `API_ID` numérico y un `API_HASH` alfanumérico.

### ¿Cómo puedo saber cuál es el `CHAT_ID` del canal que quiero monitorear?
Ejecute el comando `python main.py list-chats`. La consola listará los últimos 50 diálogos de su cuenta con sus respectivos IDs numéricos (normalmente inician con `-100` para supergrupos y canales).

### ¿Por qué el bot me responde *"Acceso denegado"* cuando le envío un comando?
Su ID de usuario de Telegram no está incluido en la lista `ADMIN_USER_IDS` de su archivo `.env`. Obtenga su ID numérico hablando con [@userinfobot](https://t.me/userinfobot) en Telegram y agréguelo a `ADMIN_USER_IDS` (separado por comas si hay varios administradores).

---

## 3. Integración con JDownloader 2

### ¿Qué funciones aporta la integración con JDownloader 2?
Permite que los administradores envíen enlaces web ordinarios (`http://` o `https://`) al chat con el bot de Telegram o usen el comando `/jd <URLs>`. El bot extraerá y enviará esos enlaces directamente al Capturador de Enlaces (*Linkgrabber*) de su JDownloader 2, y permitirá monitorear la velocidad y controlar las descargas remotamente con `/jd`.

### ¿Qué versión o imagen de JDownloader 2 debo usar?
El desarrollo y pruebas se realizaron utilizando la imagen de referencia `jlesage/jdownloader-2`. No obstante, cualquier instalación de JDownloader 2 que esté vinculada a una cuenta de [my.jdownloader.org](https://my.jdownloader.org) es compatible.
