# Seguridad y Permisos

Esta página documenta los mecanismos de seguridad, control de acceso, protección de secretos y precauciones implementadas en **Teelagram Downloader**.

---

## 1. Control de Acceso por Lista Blanca (`ADMIN_USER_IDS`)

* **Ubicación**: [`src/bot/handlers.py`](https://github.com/Teelakreiste/teelagram-downloader/blob/main/src/bot/handlers.py).
* **Mecanismo**:
  - Antes de ejecutar cualquier comando de administración (`/start`, `/scan`, `/files`, `/cancel`, `/retry`, `/jd`, etc.) o procesar eventos de botones interactivos (`CallbackQuery`), el método `_check_auth(update)` valida el ID numérico del usuario de Telegram (`update.effective_user.id`).
  - Si el usuario no está en la lista `ADMIN_USER_IDS`, la petición se rechaza de inmediato con el mensaje:
    > ⛔ *Acceso denegado: No tienes autorización para utilizar este bot.*
  - **Recomendación de seguridad**: Defina siempre `ADMIN_USER_IDS` con los IDs de los administradores en entornos de producción.

---

## 2. Protección de la Sesión MTProto (`telegram_session.session`)

* **Ubicación**: `data/telegram_session.session`.
* **Naturaleza e Impacto**:
  - El archivo binario de sesión contiene las claves criptográficas `auth_key` y credenciales de la cuenta de usuario de Telegram.
  - **Acceso equivalente**: Quien posea este archivo tiene acceso completo a la cuenta de Telegram con los mismos privilegios del usuario.
* **Precauciones obligatorias**:
  - Tanto `.gitignore` como `.dockerignore` excluyen la carpeta `data/` para impedir que la sesión sea subida al repositorio de Git.
  - En servidores Linux, asegúrese de restringir los permisos del archivo a nivel de sistema operativo:
    ```bash
    chmod 600 data/telegram_session.session
    ```

---

## 3. Sanitización de Nombres de Archivo y Protección Path Traversal

* **Ubicación**: [`src/utils/filesystem.py`](https://github.com/Teelakreiste/teelagram-downloader/blob/main/src/utils/filesystem.py).
* **Mecanismo**:
  - La función `sanitize_filename()` elimina de forma preventiva caracteres reservados y peligrosos para los sistemas de archivos (`< > : " / \ | ? *`).
  - Esto evita ataques de escape de directorio (*Path Traversal*) o corrupción del sistema de archivos mediante nombres maliciosos enviados en mensajes de Telegram.

---

## 4. Protección contra Sanciones de Telegram (*Rate Limiting*)

* **Telethon MTProto**:
  - Captura automática de excepciones `FloodWaitError` en escaneos y descargas, pausando la ejecución por los segundos requeridos por Telegram antes de reanudar.
* **Telegram Bot API**:
  - Throttling en `BotNotifier.update_progress_notification` regulado por `BOT_PROGRESS_UPDATE_INTERVAL` (por defecto 2.0s) y captura de excepciones `RetryAfter` para evitar que Telegram suspenda el token del bot por exceso de ediciones de mensajes.

---

## 5. Limitaciones Conocidas

1. **Sin Roles Granulares**: Todos los IDs incluidos en `ADMIN_USER_IDS` tienen los mismos privilegios totales (cancelar descargas, escanear chats y enviar comandos a JDownloader).
2. **Base de Datos SQLite en Reposo**: `data/downloads.db` no está cifrada a nivel de archivo; la seguridad física depende de los permisos del servidor o contenedor.
