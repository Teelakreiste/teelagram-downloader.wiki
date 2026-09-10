# Despliegue en Producción

Esta página documenta los procedimientos recomendados para desplegar y operar **Teelagram Downloader** de forma continua en servidores y entornos de producción.

---

## 1. Despliegue con Docker Compose (Recomendado)

El método recomendado para producción es utilizar **Docker Compose**, ya que aísla las dependencias del sistema operativo, garantiza el reinicio automático tras caídas del servidor y desacopla la persistencia de datos mediante volúmenes del host.

### 1.1. Estructura de `docker-compose.yaml`
```yaml
services:
  telegram-downloader:
    build: .
    container_name: telegram-downloader

    restart: unless-stopped

    command: ["python", "main.py", "start"]

    env_file:
      - .env

    volumes:
      - ./data:/app/data
      - ./downloads:/app/downloads
      - ./logs:/app/logs

    networks:
      - jdownloader-network

networks:
  jdownloader-network:
    name: ${JDOWNLOADER_NETWORK:-teelagram-jdownloader}
    external: true
```

### 1.2. Pasos de Despliegue en Producción

1. **Crear la red Docker externa**:
   ```bash
   docker network create teelagram-jdownloader
   ```

2. **Configurar el archivo `.env` de producción**:
   Asegúrese de definir rutas absolutas seguras o utilizar las rutas por defecto mapeadas a los volúmenes del host.

3. **Autenticar Telethon interactivamente**:
   ```bash
   docker compose run --rm telegram-downloader python main.py auth
   ```

4. **Construir e iniciar el contenedor**:
   ```bash
   docker compose up -d --build
   ```

5. **Verificar estado y logs**:
   ```bash
   docker compose ps
   docker compose logs -f telegram-downloader
   ```

---

## 2. Gestión de Persistencia y Volúmenes

En producción, los datos críticos se mantienen fuera del ciclo de vida del contenedor en el host:

| Directorio Host | Directorio Contenedor | Contenido Crítico |
| :--- | :--- | :--- |
| `./data/` | `/app/data` | `downloads.db` (base de datos) y `telegram_session.session` (claves MTProto). |
| `./downloads/` | `/app/downloads` | Archivos descargados y fragmentos `.part` activos. |
| `./logs/` | `/app/logs` | `downloader.log` (rotativo con 5 respaldos de 10 MB). |

---

## 3. Estrategia de Respaldo (Backups)

Para garantizar la continuidad del servicio en caso de migración o fallo de hardware, respalde periódicamente:

1. **Base de Datos SQLite (`data/downloads.db`)**:
   - Puede realizar copias de seguridad en caliente utilizando el comando `sqlite3 data/downloads.db ".backup data/backup_$(date +%F).db"`.
2. **Sesión de Telegram (`data/telegram_session.session`)**:
   - Contiene la autorización criptográfica. Si se pierde este archivo, se deberá ejecutar nuevamente `main.py auth`.
3. **Archivo de Configuración (`.env`)**:
   - Almacena las claves y configuraciones del entorno.

---

## 4. Actualización del Servicio

Para actualizar la aplicación con una nueva versión del código en el servidor:

```bash
git pull origin main
docker compose build --no-cache
docker compose up -d
```
Los archivos de base de datos, sesiones y descargas previas se conservarán intactos gracias a los volúmenes del host.
