# Wiki de Teelagram Downloader

Bienvenido a la **Wiki oficial de Teelagram Downloader**, la base de conocimiento integral para usuarios, desarrolladores, administradores y mantenedores del proyecto.

---

## 📌 ¿Qué es Teelagram Downloader?

**Teelagram Downloader** es un sistema automatizado en Python diseñado para la detección, encolado, control de prioridad y descarga a alta velocidad de archivos de gran tamaño (**hasta 4 GB o más por archivo**) desde canales y grupos de Telegram. 

Combina:
1. **Cliente de Usuario MTProto (`Telethon`)**: Permite descargar archivos de gran volumen sin las restricciones de 20-50 MB impuestas por la API estándar de bots.
2. **Motor de Descargas Multiconexión**: Descarga en paralelo mediante múltiples conexiones concurrentes a los Data Centers de Telegram con reanudación segura de archivos parciales (`.part`).
3. **Persistencia Atómica con SQLite**: Control de cola, estados de ciclo de vida (`PENDIENTE`, `DESCARGANDO`, `COMPLETADO`, `ERROR`, `CANCELADO`), reintentos y prioridades en `data/downloads.db`.
4. **Bot de Administración Remoto**: Interfaz gráfica en Telegram Bot API con menús interactivos, barra de progreso en vivo y alertas automáticas.
5. **Integración Opcional con JDownloader 2**: Módulo desacoplado para reenviar enlaces web (`http`/`https`) al Linkgrabber de JDownloader 2 y controlarlo remotamente.

---

## 🧭 Mapa de Navegación de la Wiki

Explore la documentación organizada en las siguientes secciones:

### 🚀 Primeros Pasos e Instalación
* **[Guía de Inicio Rápido (Getting Started)](Getting-Started)**: Guía paso a paso para poner en marcha el proyecto desde cero.
* **[Instalación](Installation)**: Instrucciones detalladas de instalación en entorno local (`venv`) y despliegue contenerizado con Docker.
* **[Configuración](Configuration)**: Referencia completa de variables de entorno (`.env`), tipos, validaciones y valores por defecto.

### 💻 Operación y Uso
* **[Manual de Uso](Usage)**: Operación de la interfaz CLI (`main.py`) y del Bot de Administración de Telegram.
* **[Características y Funcionalidades](Features)**: Explicación profunda de las capacidades técnicas del sistema (MTProto, `.part`, multicolección, cola y prioridades).
* **[Integración Opcional con JDownloader 2](Integrations)**: Configuración de MyJDownloader, matriz de funciones, red Docker y volumen compartido.

### 🏗️ Arquitectura y Código
* **[Arquitectura del Sistema](Architecture)**: Diseño por capas, modelo de concurrencia asíncrono y diagramas Mermaid.
* **[Estructura del Proyecto](Project-Structure)**: Descripción detallada de directorios, módulos y archivos clave.
* **[Base de Datos y Persistencia](Database)**: Esquema relacional SQLite, máquina de estados y migraciones automáticas.

### 🛠️ Mantenimiento y Calidad
* **[Guía de Desarrollo](Development)**: Entorno de trabajo, flujo de contribución, convenciones y extensión del código.
* **[Testing y Pruebas Unitarias](Testing)**: Suite de tests automatizados con `unittest`, ejecución y estado de cobertura.
* **[Despliegue en Producción](Deployment)**: Buenas prácticas de despliegue con Docker Compose, persistencia y respaldos.
* **[Seguridad y Permisos](Security)**: Lista blanca de administradores, protección de sesiones MTProto y sanitización de rutas.
* **[Resolución de Problemas (Troubleshooting)](Troubleshooting)**: Diagnóstico y solución estructurada de incidencias comunes.
* **[Preguntas Frecuentes (FAQ)](FAQ)**: Respuestas a dudas técnicas y operativas habituales.
* **[Estado del Proyecto](Project-Status)**: Resumen del estado actual del código (implementado, parcial y mejoras propuestas).

---

## 📊 Resumen del Estado del Proyecto

| Componente | Estado | Descripción |
| :--- | :---: | :--- |
| **Descargas MTProto (Telethon)** | 🟢 **Implementado** | Streaming multiconexión paralelo (512 KB/chunk) con reanudación a 128 KB. |
| **Cola SQLite y Prioridad** | 🟢 **Implementado** | Gestión persistente con soporte para reintentos y prioridad dinámica (`/priority`). |
| **Bot de Administración** | 🟢 **Implementado** | Menú de comandos, botones inline, notificaciones y explorador paginado `/files`. |
| **Integración JDownloader 2** | 🟢 **Implementado (Opcional)** | Reenvío de URLs al Linkgrabber y panel interactivo `/jd` vía MyJDownloader API. |
| **Despliegue Docker** | 🟢 **Implementado** | Dockerfile y docker-compose con red externa compartida. |
| **Suite de Tests Unitarios** | 🟡 **Parcial** | 9 tests unitarios para `JDownloaderService`. Pendiente ampliar a otros módulos. |

---

> [!TIP]
> Si acaba de clonar el repositorio, comience por la **[Guía de Inicio Rápido (Getting Started)](Getting-Started)**.
