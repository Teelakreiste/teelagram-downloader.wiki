# Guía de Inicio Rápido (Getting Started)

Esta guía responde a la pregunta: **"Acabo de clonar este proyecto, ¿qué hago ahora?"**. Siga estos pasos secuenciales comprobados para poner en marcha Teelagram Downloader en pocos minutos.

---

## 📋 Flujo General de Inicio

```text
1. Obtener Credenciales de Telegram (API_ID, API_HASH)
                        ↓
2. Preparar Entorno Virtual e Instalar Dependencias
                        ↓
3. Configurar archivo .env con CHAT_ID y credenciales
                        ↓
4. Autenticar Telethon interactivamente (main.py auth)
                        ↓
5. Escanear chat origen (main.py scan)
                        ↓
6. Iniciar el servicio (main.py start)
```

---

## Paso 1: Obtener Credenciales de Telegram

1. Inicie sesión en [my.telegram.org](https://my.telegram.org) con su número de teléfono.
2. Vaya a **API development tools** y cree una nueva aplicación.
3. Copie su **`API_ID`** (número entero) y su **`API_HASH`** (cadena hexadecimal).
4. *(Opcional)* Si desea usar el bot de control remoto, cree un bot con [@BotFather](https://t.me/BotFather) en Telegram y copie el **`BOT_TOKEN`**.
5. *(Opcional)* Obtenga su ID numérico de Telegram con [@userinfobot](https://t.me/userinfobot) para definirlo en `ADMIN_USER_IDS`.

---

## Paso 2: Preparar el Entorno e Instalar Dependencias

Abra su terminal en la raíz del proyecto clonado:

**En Windows (PowerShell):**
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install -r requirements.txt
```

**En Linux / macOS:**
```bash
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

---

## Paso 3: Configurar el Archivo `.env`

Copie la plantilla de variables de entorno:

```bash
cp .env.example .env
```

Abra `.env` y complete los valores mínimos:

```env
# Telethon MTProto (Obligatorio)
API_ID=12345678
API_HASH=tu_api_hash_real_aqui
PHONE_NUMBER=+573001234567

# Chat de Telegram a monitorear (Obligatorio)
# Si no conoce el ID, use 0 temporalmente y ejecute el Paso 4.2
CHAT_ID=-1001234567890

# Bot de Administración (Opcional pero recomendado)
BOT_TOKEN=123456789:ABCdefGHIjklMNOpqrsTUVwxyz
ADMIN_USER_IDS=123456789
```

> [!NOTE]
> No es necesario configurar las variables de `JDOWNLOADER_*` para este inicio rápido; la integración con JDownloader 2 es opcional.

---

## Paso 4: Autenticar la Cuenta de Telegram

### 4.1. Ejecutar el Asistente de Autenticación
```bash
python main.py auth
```
- Ingrese el código de confirmación recibido en la app de Telegram.
- Si su cuenta tiene contraseña de doble factor (2FA), ingrésela en la consola.
- El archivo de sesión se guardará en `data/telegram_session.session`.

### 4.2. Obtener el `CHAT_ID` (si no lo conoce)
Si aún no conoce el ID del canal o grupo donde están los archivos:
```bash
python main.py list-chats
```
Copie el ID correspondiente (normalmente inicia con `-100` para supergrupos y canales) y colóquelo en su archivo `.env` como `CHAT_ID=-100...`.

---

## Paso 5: Escanear Archivos del Chat

Para indexar en la base de datos SQLite todos los archivos multimedia existentes en el historial del chat:

```bash
python main.py scan
```

Salida esperada:
```text
[ESCANEO FINALIZADO]
  Archivos multimedia detectados en chat: 45
  Nuevos archivos agregados a la cola:     45
  Ejecute 'python main.py start' para iniciar las descargas.
```

---

## Paso 6: Iniciar el Servicio Completo

Inicie el motor de descargas, el escuchador de mensajes en tiempo real y el Bot de Administración:

```bash
python main.py start
```

En la terminal verá el **Dashboard en tiempo real**:
```text
========================================
 TELEGRAM FILE DOWNLOADER
========================================

Chat: Archivos Multimedia
Estado de la Cola: 🟢 Activa

Archivos:
  Detectados:      45
  Pendientes:      44
  Descargando:      1
  Completados:      0
  Errores:          0

Descarga actual:
  Archivo:   Video_4K_Parte1.mkv
  Progreso:  24.5%
  Tamaño:    490.00 MB / 2.00 GB
  Velocidad: 18.50 MB/s
  ETA:       00:01:23

[Presione Ctrl+C para detener el servicio]
```

Si configuró el bot de Telegram, abra el chat con su bot y envíe `/start` para monitorear y controlar las descargas desde su teléfono o aplicación de escritorio.

---

## ⏭️ Siguientes Pasos

* Para conocer a fondo los comandos de terminal: **[Manual de Uso CLI](Usage#1-interfaz-de-línea-de-comandos-cli)**.
* Para aprender a usar el bot de Telegram: **[Manual del Bot](Usage#2-bot-de-administración-de-telegram)**.
* Para habilitar el reenvío de enlaces web a JDownloader: **[Integración con JDownloader 2](Integrations)**.
