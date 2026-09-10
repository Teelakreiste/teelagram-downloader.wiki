# Guía para Desarrolladores

Esta guía está dirigida a desarrolladores y colaboradores que deseen modificar, extender o mantener el código de **Teelagram Downloader**.

---

## 1. Preparación del Entorno de Desarrollo

1. **Clonar el repositorio**:
   ```bash
   git clone https://github.com/Teelakreiste/teelagram-downloader.git
   cd teelagram-downloader
   ```

2. **Crear y activar entorno virtual**:
   ```bash
   # Windows (PowerShell)
   python -m venv venv
   .\venv\Scripts\Activate.ps1

   # Linux / macOS
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Instalar dependencias**:
   ```bash
   pip install --upgrade pip
   pip install -r requirements.txt
   ```

4. **Configurar `.env` de desarrollo**:
   Copie `.env.example` a `.env` con credenciales de prueba.

---

## 2. Convenciones y Estándares del Código

* **Versión de Python**: Python 3.10+ (código probado en Python 3.12 y 3.14).
* **Tipado estático**: Uso extensivo de *type hints* del módulo `typing` (`Optional`, `List`, `Dict`, `Tuple`, `Callable`, `Awaitable`).
* **Modelos**: Uso de `dataclasses.dataclass` para entidades de dominio como `DownloadItem` y `Config`.
* **Asincronía**: Uso nativo de `async` / `await` (`asyncio`). Cuando se invocan funciones bloqueantes de librerías externas sincrónicas (como `myjdapi`), deben envolverse con `await asyncio.to_thread(...)`.
* **Manejo de Errores**: Captura explícita de excepciones (`FloodWaitError`, `FileReferenceExpiredError`, `SessionPasswordNeededError`, `JDownloaderError`) registrando mensajes informativos mediante `logger.py`.

---

## 3. Guía para Extender Funcionalidades

### 3.1. Cómo Agregar un Nuevo Comando al Bot
1. **Definir el método en `src/bot/handlers.py`**:
   ```python
   async def cmd_nuevo(self, update: Update, context: ContextTypes.DEFAULT_TYPE):
       if not await self._check_auth(update):
           return
       await update.message.reply_text("Hola mundo!", parse_mode="HTML")
   ```
2. **Registrar el handler en `src/bot/bot.py`**:
   - Agregue el comando a la lista `commands` en `_setup_bot_commands()` para que aparezca en el menú autocompletado de Telegram.
   - Registre el handler en `initialize()`:
     ```python
     self.app.add_handler(CommandHandler("nuevo", self.handlers.cmd_nuevo))
     ```

### 3.2. Cómo Agregar Métodos al Repositorio SQLite
1. Agregue la consulta en [`src/database/database.py`](https://github.com/Teelakreiste/teelagram-downloader/blob/main/src/database/database.py).
2. Exponga el método de acceso de alto nivel en [`src/database/repository.py`](https://github.com/Teelakreiste/teelagram-downloader/blob/main/src/database/repository.py).
3. Asegúrese de utilizar transacciones atómicas dentro de `with self.db._get_connection() as conn:`.

### 3.3. Cómo Agregar un Nuevo Servicio de Negocio
1. Cree el archivo en `src/services/` (ej. `src/services/nuevo_service.py`).
2. Instáncielo en `main.py` pasando las dependencias necesarias (`config`, `repo`, `client_mgr`).
3. Inyéctelo a `AdminBotManager` si el bot necesita interactuar con dicho servicio.

---

## 4. Validación de Cambios

Antes de enviar cambios o realizar un commit:

1. **Ejecutar la suite de pruebas unitarias**:
   ```bash
   python -m unittest discover -s tests
   ```
2. **Probar la sintaxis e imports de la aplicación**:
   ```bash
   python main.py --help
   python main.py status
   ```
3. **Verificar que no existan secretos ni archivos de sesión en git**:
   Asegúrese de que `git status` no muestre archivos `.env`, `*.session` o `.db` sin rastrear.
