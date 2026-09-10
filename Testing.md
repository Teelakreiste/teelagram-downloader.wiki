# Testing y Pruebas Unitarias

Esta página describe el framework de pruebas, la suite de tests existente y las instrucciones para ejecutar las pruebas automatizadas del proyecto.

---

## 1. Framework y Herramientas de Test

* **Framework Base**: Módulo estándar de Python [`unittest`](https://docs.python.org/3/library/unittest.html).
* **Pruebas Asíncronas**: `unittest.IsolatedAsyncioTestCase` para la ejecución aislada de corutinas `async`/`await`.
* **Mocks y Aislamiento**: `unittest.mock.MagicMock` y `unittest.mock.patch` para simular llamadas a la API de MyJDownloader sin requerir conexión a internet ni cuentas reales.

---

## 2. Suite de Tests Existente (`tests/test_jdownloader_service.py`)

El archivo [`tests/test_jdownloader_service.py`](https://github.com/Teelakreiste/teelagram-downloader/blob/main/tests/test_jdownloader_service.py) contiene **9 casos de prueba unitarios**:

| Caso de Prueba | Tipo | Comportamiento Validado |
| :--- | :--- | :--- |
| `test_extracts_and_deduplicates_multiple_links` | Síncrono | Extrae URLs `http`/`https` de texto plano, elimina duplicados y limpia signos de puntuación finales. |
| `test_sends_multiple_links_to_selected_device` | Asíncrono | Verifica la conexión, resolución de dispositivo y envío de enlaces al Linkgrabber. |
| `test_reports_jdownloader_unavailable` | Asíncrono | Valida que fallos de red (`OSError`) se transformen en excepciones `JDownloaderError` claras. |
| `test_reports_invalid_myjdownloader_credentials` | Asíncrono | Valida la captura de `MYJDAuthFailedException` ante credenciales inválidas. |
| `test_reports_unknown_device` | Asíncrono | Verifica el manejo adecuado de `MYJDDeviceNotFoundException` cuando el dispositivo no existe. |
| `test_check_connection_success` | Asíncrono | Comprueba la verificación de conexión exitosa y metadatos del dispositivo activo. |
| `test_list_devices` | Asíncrono | Valida el listado de dispositivos y el marcado del dispositivo objetivo como `is_active`. |
| `test_get_overview` | Asíncrono | Verifica la obtención de velocidad global, estado del motor y lista de paquetes. |
| `test_remote_controls` | Asíncrono | Comprueba las llamadas remotas para iniciar (`start_downloads`), detener (`stop_downloads`), pausar (`pause_downloads`) y limpiar (`cleanup_finished`). |

---

## 3. Ejecución de las Pruebas

### 3.1. Ejecución en Entorno Local (con `venv`)

Asegúrese de activar el entorno virtual donde están instaladas las dependencias:

**En Windows (PowerShell):**
```powershell
.\venv\Scripts\Activate.ps1
python -m unittest discover -s tests
```

**En Linux / macOS:**
```bash
source venv/bin/activate
python -m unittest discover -s tests
```

### 3.2. Ejecución con Salida Detallada (`-v`)
```bash
python -m unittest discover -s tests -v
```

Salida esperada:
```text
test_check_connection_success (tests.test_jdownloader_service.JDownloaderServiceTests.test_check_connection_success) ... ok
test_extracts_and_deduplicates_multiple_links (tests.test_jdownloader_service.JDownloaderServiceTests.test_extracts_and_deduplicates_multiple_links) ... ok
test_get_overview (tests.test_jdownloader_service.JDownloaderServiceTests.test_get_overview) ... ok
test_list_devices (tests.test_jdownloader_service.JDownloaderServiceTests.test_list_devices) ... ok
test_remote_controls (tests.test_jdownloader_service.JDownloaderServiceTests.test_remote_controls) ... ok
test_reports_invalid_myjdownloader_credentials (tests.test_jdownloader_service.JDownloaderServiceTests.test_reports_invalid_myjdownloader_credentials) ... ok
test_reports_jdownloader_unavailable (tests.test_jdownloader_service.JDownloaderServiceTests.test_reports_jdownloader_unavailable) ... ok
test_reports_unknown_device (tests.test_jdownloader_service.JDownloaderServiceTests.test_reports_unknown_device) ... ok
test_sends_multiple_links_to_selected_device (tests.test_jdownloader_service.JDownloaderServiceTests.test_sends_multiple_links_to_selected_device) ... ok

----------------------------------------------------------------------
Ran 9 tests in 0.088s

OK
```

---

## 4. Estado de Cobertura y Pruebas Pendientes

* **Áreas con cobertura automatizada**: Módulo de servicio de JDownloader (`src/services/jdownloader_service.py`).
* **Áreas pendientes de pruebas unitarias**: Módulos de descarga MTProto (`downloader.py`), cola de descarga (`queue_manager.py`), base de datos (`repository.py`), controladores del bot (`handlers.py`) y utilidades de sistema de archivos (`filesystem.py`).
