# Estructura del Proyecto

Esta página describe la organización de directorios, módulos y archivos del repositorio de **Teelagram Downloader**.

---

## 1. Árbol de Directorios y Archivos

```text
teelagram-downloader/
│
├── main.py              # Punto de entrada de línea de comandos (CLI) y orquestador
├── requirements.txt     # Dependencias de Python (Telethon, python-telegram-bot, etc.)
├── Dockerfile           # Imagen Docker oficial basada en python:3.12-slim
├── docker-compose.yaml  # Orquestación de contenedores y volúmenes persistentes
├── docker-notes.md      # Guía rápida de comandos Docker para administradores
├── .env.example         # Plantilla de variables de entorno con valores de ejemplo
├── LICENSE              # Licencia MIT del proyecto
├── README.md            # Documentación principal de inicio
│
├── assets/              # Recursos gráficos del proyecto
│   ├── banner.png       # Banner para el encabezado del README y documentación
│   └── icono.png        # Icono representativo del proyecto
│
├── docs/                # Documentación técnica modular del repositorio
│   ├── architecture.md  # Arquitectura detallada, capas y concurrencia
│   ├── configuration.md # Referencia de variables de entorno (.env)
│   ├── database.md      # Esquema relacional SQLite y ciclo de vida de estados
│   ├── installation.md  # Instalación básica y despliegue Docker
│   ├── jdownloader.md   # Integración opcional con JDownloader 2
│   ├── security.md      # Mecanismos de seguridad y lista blanca
│   ├── testing.md       # Framework de tests y casos de prueba
│   ├── troubleshooting.md # Problemas comunes, causas y soluciones
│   ├── usage-bot.md     # Manual completo del Bot de Administración
│   └── usage-cli.md     # Manual de la interfaz CLI
│
├── wiki/                # Base de conocimiento completa para GitHub Wiki
│   ├── Home.md          # Página principal e índice de la Wiki
│   ├── _Sidebar.md      # Menú de navegación lateral
│   ├── _Footer.md       # Pie de página común
│   └── ...              # Páginas temáticas de la Wiki
│
├── src/                 # Código fuente de la aplicación
│   ├── __init__.py
│   ├── bot/             # Módulo del Bot de Administración (Telegram Bot API)
│   │   ├── bot.py           # Ciclo de vida de python-telegram-bot y polling
│   │   ├── handlers.py      # Controladores de comandos (/start, /status, etc.)
│   │   ├── keyboards.py     # Constructores de teclados inline interactivos
│   │   └── notifications.py # Notificaciones y throttling de la barra de progreso
│   ├── config/          # Carga y validación de variables de entorno
│   │   ├── __init__.py
│   │   └── settings.py      # Dataclass Config y lógica de validación
│   ├── core/            # Entidades y tipos de dominio
│   │   ├── __init__.py
│   │   └── models.py        # DownloadItem y enum DownloadState
│   ├── database/        # Persistencia en base de datos SQLite
│   │   ├── __init__.py
│   │   ├── database.py      # Conexión SQLite, creación de tablas y migraciones
│   │   └── repository.py    # DownloadRepository (consultas, paginación, filtros)
│   ├── downloads/       # Motor de descargas MTProto y gestión de cola
│   │   ├── __init__.py
│   │   ├── downloader.py    # FileDownloader y ParallelFileTransferrer
│   │   └── queue_manager.py # QueueManager (bucle de procesamiento y dashboard)
│   ├── services/        # Servicios de negocio compartidos
│   │   ├── download_service.py # Control de cola, prioridades y reintentos
│   │   ├── jdownloader_service.py # Integración opcional con MyJDownloader API
│   │   ├── scan_service.py     # Escaneo histórico de mensajes
│   │   └── status_service.py   # Consolidación de métricas para la UI
│   ├── telegram/        # Cliente de usuario MTProto (Telethon)
│   │   ├── __init__.py
│   │   ├── client.py        # TelegramClientManager (autenticación y diálogos)
│   │   └── message_handler.py # Extracción de metadatos y eventos en vivo
│   └── utils/           # Utilidades auxiliares
│       ├── __init__.py
│       ├── filesystem.py    # Formateo de bytes, tiempo, nombres y chequeo de disco
│       └── logger.py        # Configuración de logging rotativo y consola
│
├── tests/               # Pruebas unitarias automatizadas
│   └── test_jdownloader_service.py # 9 casos de prueba con unittest
│
├── data/                # Carpeta local para persistencia (en .gitignore)
│   ├── downloads.db     # Base de datos SQLite
│   └── telegram_session.session # Archivo de sesión autenticada de Telethon
├── downloads/           # Carpeta local de archivos descargados (en .gitignore)
└── logs/                # Carpeta local de logs rotativos (en .gitignore)
```

---

## 2. Puntos de Entrada y Archivos Clave

* **`main.py`**: Contiene la función `main()` que analiza los argumentos de consola (`auth`, `list-chats`, `scan`, `start`, `status`) y arranca las corutinas correspondientes.
* **`Dockerfile`**: Define una imagen optimizada con `python:3.12-slim`, instala `requirements.txt`, copia el código y crea los directorios de datos.
* **`docker-compose.yaml`**: Declara el servicio `telegram-downloader`, el montaje de volúmenes persistentes (`./data`, `./downloads`, `./logs`) y la conexión a la red externa `teelagram-jdownloader`.
