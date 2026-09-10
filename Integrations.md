# Integraciones Externas (JDownloader 2)

> [!NOTE]
> **JDownloader 2 es una integración estrictamente OPCIONAL.**
> Teelagram Downloader funciona de forma 100% autónoma para descargar archivos de Telegram sin necesidad de instalar, configurar ni ejecutar JDownloader 2.

Esta página describe la arquitectura, configuración y funcionamiento de la integración opcional con **JDownloader 2** implementada en [`src/services/jdownloader_service.py`](https://github.com/Teelakreiste/teelagram-downloader/blob/main/src/services/jdownloader_service.py).

---

## 1. Arquitectura Conceptual

```text
                    ┌─────────────────────────────────────────┐
                    │          Teelagram Downloader           │
                    └────────────────────┬────────────────────┘
                                         │
                                   funcionamiento
                                         │
                    ┌────────────────────▼────────────────────┐
                    │           Sin JDownloader 2             │
                    │                                         │
                    │  • Descargas MTProto (Telethon) 4 GB+   │
                    │  • Cola persistente y prioridades       │
                    │  • Reanudación de archivos .part        │
                    │  • Bot de administración interactivo    │
                    │  • Notificaciones y explorador /files   │
                    └────────────────────┬────────────────────┘
                                         │
                                         │ integración opcional
                                         │ (vía MyJDownloader API)
                                         ▼
                    ┌─────────────────────────────────────────┐
                    │              JDownloader 2              │
                    │                                         │
                    │  • Captura y envío de URLs web (/jd)    │
                    │  • Linkgrabber remoto                   │
                    │  • Control remoto (iniciar/pausar/stop) │
                    │  • Monitoreo de paquetes externos       │
                    └─────────────────────────────────────────┘
```

---

## 2. Matriz de Funcionalidades

| Funcionalidad | Sin JDownloader 2 (Básico) | Con JDownloader 2 (Opcional) |
| :--- | :---: | :---: |
| **Descargas de Telegram (MTProto/Telethon 4 GB+)** | ✅ **Disponible** | ✅ **Disponible** |
| **Reanudación segura de descargas (`.part`)** | ✅ **Disponible** | ✅ **Disponible** |
| **Gestión de cola y prioridades (`/priority`, `/queue`)** | ✅ **Disponible** | ✅ **Disponible** |
| **Escaneo de historial de chat (`/scan`, CLI `scan`)** | ✅ **Disponible** | ✅ **Disponible** |
| **Explorador y filtros de archivos (`/files`)** | ✅ **Disponible** | ✅ **Disponible** |
| **Control de descargas de Telegram (`/start_downloads`, etc.)** | ✅ **Disponible** | ✅ **Disponible** |
| **Reintento de errores de Telegram (`/retry`)** | ✅ **Disponible** | ✅ **Disponible** |
| **Notificaciones y progreso en vivo en Telegram** | ✅ **Disponible** | ✅ **Disponible** |
| **Envío de enlaces web (`http`/`https`) al Linkgrabber** | ❌ **No disponible** *(Informa que falta configuración)* | ✅ **Disponible** |
| **Panel y controles remotos de JDownloader (`/jd`, `/jd_start`, etc.)** | ❌ **No disponible** *(Informa que falta configuración)* | ✅ **Disponible** |
| **Listado de dispositivos vinculados (`/jd_devices`)** | ❌ **No disponible** *(Informa que falta configuración)* | ✅ **Disponible** |

---

## 3. Implementación Utilizada en las Pruebas

El desarrollo y las pruebas de la integración se han realizado utilizando la imagen de referencia:

* **Imagen**: [`jlesage/jdownloader-2`](https://github.com/jlesage/docker-jdownloader-2)
* **Repositorio**: [https://github.com/jlesage/docker-jdownloader-2](https://github.com/jlesage/docker-jdownloader-2)

> [!NOTE]
> Esta imagen es la **implementación de referencia utilizada en el desarrollo**. No es un requisito obligatorio ni es la única compatible: cualquier instalación de JDownloader 2 (Docker, Windows, Linux o macOS) conectada a [my.jdownloader.org](https://my.jdownloader.org) funcionará correctamente.

---

## 4. Configuración de Referencia (Docker Compose)

```yaml
services:
  jdownloader-2:
    image: jlesage/jdownloader-2
    container_name: jdownloader-2
    restart: unless-stopped

    ports:
      - "5800:5800"

    volumes:
      # Configuración de JDownloader
      - ./jdownloader-2/config:/config:rw

      # Misma carpeta física que utiliza Teelagram Downloader
      - /mnt/data-disk/downloads:/output:rw

    environment:
      - TZ=${TZ:-America/Bogota}

    networks:
      - jdownloader-network

networks:
  jdownloader-network:
    name: ${JDOWNLOADER_NETWORK:-teelagram-jdownloader}
    external: true
```

---

## 5. Directorio Compartido (`/output`)

En la configuración de referencia, el volumen:

```yaml
- /mnt/data-disk/downloads:/output:rw
```

hace que el directorio `/output` dentro de JDownloader 2 corresponda exactamente a la **misma ubicación física en disco** que utiliza Teelagram Downloader (`DOWNLOAD_DIR`).

```text
JDownloader 2
      │
      │ /output
      ▼
/mnt/data-disk/downloads
      ▲
      │ misma ubicación física
      │
Teelagram Downloader
```

---

## 6. Red Docker Compartida (`teelagram-jdownloader`)

* **Nombre por defecto**: `teelagram-jdownloader` (configurable vía `JDOWNLOADER_NETWORK`).
* **Carácter externo (`external: true`)**: Teelagram Downloader no administra el ciclo de vida de JDownloader 2; simplemente se acopla a la red compartida creada previamente.
* **Comandos de preparación**:
  ```bash
  docker network create teelagram-jdownloader
  docker network connect teelagram-jdownloader jdownloader-2
  ```

---

## 7. Configuración en `.env`

Para habilitar la integración, defina en `.env`:

```env
# Credenciales de MyJDownloader (https://my.jdownloader.org)
JDOWNLOADER_EMAIL=tu_cuenta@ejemplo.com
JDOWNLOADER_PASSWORD=tu_contrasena_myjdownloader

# Nombre del dispositivo en MyJDownloader (opcional si solo hay 1)
JDOWNLOADER_DEVICE_NAME=jdownloader-2

# Iniciar descargas automáticamente al encolar (true/false)
JDOWNLOADER_AUTOSTART=true

# Red Docker externa compartida
JDOWNLOADER_NETWORK=teelagram-jdownloader
```

---

## 8. Detección y Comportamiento ante Fallos

* **Detección de Disponibilidad**: Evaluada mediante `JDownloaderService.configured` (`bool(email and password)`).
* **Si no está configurado**:
  - `/start` muestra `🌐 JDownloader: ⚪ No configurado`.
  - Enviar enlaces o usar `/jd` muestra un mensaje explicativo con guía para activarlo.
  - El resto de las funciones de descarga de Telegram opera normalmente.
* **Si falla la conexión o credenciales**:
  - El error se captura como `JDownloaderError` y se notifica al usuario con un mensaje descriptivo sin interrumpir las descargas de Telegram ni el bot.
