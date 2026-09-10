# Guía de Instalación

Esta página detalla los procedimientos de instalación para **Teelagram Downloader** tanto en entornos locales con entorno virtual (`venv`) como en despliegues contenerizados con **Docker**.

---

## 1. Requisitos del Sistema

### 1.1. Requisitos Obligatorios
* **Python**: Versión 3.10 o superior (compatible con Python 3.10, 3.11, 3.12, 3.13, 3.14). La imagen Docker oficial utiliza `python:3.12-slim`.
* **Conexión a Internet**: Acceso saliente a los servidores MTProto de Telegram (puertos 443/80/5222) y a la API de Telegram Bot (`api.telegram.org:443`).
* **Espacio en Disco**: Suficiente para almacenar los archivos descargados más el margen de seguridad configurado en `MIN_DISK_SPACE_GB` (por defecto 5.0 GB).

### 1.2. Requisitos Opcionales
* **Docker y Docker Compose**: Si se prefiere un despliegue aislado en contenedores.
* **Instancia de JDownloader 2**: Solo si se desea utilizar la integración de captura y reenvío de enlaces web externos ([ver Integraciones](Integrations)).

---

## 2. Dependencias del Proyecto (`requirements.txt`)

El proyecto utiliza 5 dependencias principales de Python:

| Paquete | Versión Mínima | Propósito |
| :--- | :--- | :--- |
| `telethon` | `>=1.34.0` | Cliente asíncrono para el protocolo MTProto de Telegram. Permite descargas directas como cuenta de usuario superando el límite de 20-50 MB del Bot API. |
| `cryptg` | `>=0.6.0` | Acelerador C opcional pero altamente recomendado para el cifrado y descifrado rápido de paquetes MTProto. |
| `python-dotenv` | `>=1.0.0` | Carga de variables de configuración desde el archivo local `.env`. |
| `python-telegram-bot` | `>=20.0` | Framework asíncrono para el Bot de Administración en Telegram Bot API. |
| `myjdapi` | `==1.1.10` | Cliente de conexión con la API en la nube de MyJDownloader (usado solo si se configuran credenciales). |

---

## 3. Instalación Básica en Entorno Local

```bash
# 1. Clonar el repositorio
git clone https://github.com/Teelakreiste/teelagram-downloader.git
cd teelagram-downloader

# 2. Crear entorno virtual
python -m venv venv

# 3. Activar entorno virtual
# En Windows (PowerShell):
.\venv\Scripts\Activate.ps1
# En Linux / macOS:
source venv/bin/activate

# 4. Instalar dependencias
pip install --upgrade pip
pip install -r requirements.txt

# 5. Copiar y configurar .env
cp .env.example .env

# 6. Autenticar Telethon
python main.py auth
```

---

## 4. Instalación y Despliegue con Docker

El proyecto incluye soporte listo para producción con [`Dockerfile`](https://github.com/Teelakreiste/teelagram-downloader/blob/main/Dockerfile) y [`docker-compose.yaml`](https://github.com/Teelakreiste/teelagram-downloader/blob/main/docker-compose.yaml).

### 4.1. Preparar la Red de Docker
El archivo `docker-compose.yaml` declara una red externa `teelagram-jdownloader`. Créela una sola vez en el host:

```bash
docker network create teelagram-jdownloader
```

### 4.2. Construir la Imagen
```bash
docker compose build
```

### 4.3. Autenticación Inicial en Docker
Debido a que Telethon requiere ingresar interactivamente por terminal el código de verificación enviado por Telegram, ejecute:

```bash
docker compose run --rm telegram-downloader python main.py auth
```

Esto generará el archivo `data/telegram_session.session` en la máquina anfitrión mediante el volumen mapeado `./data:/app/data`.

### 4.4. Iniciar el Servicio
```bash
docker compose up -d
```

### 4.5. Gestión del Contenedor
```bash
# Ver logs en vivo
docker compose logs -f

# Detener el contenedor
docker compose down

# Reiniciar el contenedor
docker compose restart
```

---

## 5. Estructura de Volúmenes y Persistencia

Tanto en local como en Docker, la persistencia se gestiona en 3 carpetas principales:

```text
teelagram-downloader/
├── data/                  # Persistencia crítica
│   ├── downloads.db       # Base de datos SQLite (cola, estados, historial)
│   └── telegram_session.session # Sesión autorizada de Telegram MTProto
├── downloads/             # Archivos físicos descargados (.part y finales)
└── logs/                  # Registro de eventos rotativos (downloader.log)
```

En `docker-compose.yaml`, estas carpetas se mapean como volúmenes:
- `./data:/app/data`
- `./downloads:/app/downloads`
- `./logs:/app/logs`
