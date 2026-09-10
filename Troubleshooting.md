# Resolución de Problemas (Troubleshooting)

Esta página contiene soluciones estructuradas para las incidencias y errores verificables en **Teelagram Downloader**.

---

## 1. Error de Configuración de API (`API_ID` / `API_HASH`)

### Síntoma
La aplicación finaliza de inmediato al ejecutar `python main.py <comando>` mostrando en consola:
`[CONFIG ERROR] API_ID y API_HASH deben estar configurados en su archivo .env.`

### Causa
El archivo `.env` no existe o las variables `API_ID` y `API_HASH` no tienen valores válidos (o conservan el texto por defecto `your_api_hash_here`).

### Solución
1. Copie `.env.example` a `.env`.
2. Ingrese su `API_ID` numérico y `API_HASH` obtenidos en [my.telegram.org](https://my.telegram.org).

### Prevención
Asegúrese de validar que `.env` esté correctamente configurado antes de iniciar el servicio.

---

## 2. Solicitud de Contraseña 2FA (`SessionPasswordNeededError`)

### Síntoma
Al ejecutar `python main.py auth`, la consola solicita una contraseña tras ingresar el código de verificación:
`Su cuenta tiene autenticación en dos pasos (2FA). Ingrese su contraseña:`

### Causa
La cuenta de Telegram tiene activada la autenticación en dos pasos (2FA).

### Solución
Ingrese la contraseña de 2FA que configuró en los ajustes de seguridad de su app de Telegram.

### Prevención
Tener a mano la contraseña de 2FA al realizar la autenticación inicial.

---

## 3. Límite de Frecuencia de Telegram (`FloodWaitError`)

### Síntoma
Mensaje en logs o consola: `Límite de frecuencia de Telegram (FloodWait). Esperando X segundos...`

### Causa
Telegram impone un tiempo de espera temporal cuando se realizan demasiadas peticiones MTProto seguidas (por ejemplo, al escanear un historial muy extenso o descargar bloques a alta velocidad).

### Solución
El sistema maneja este evento de forma automática: pausará la ejecución por los segundos solicitados por Telegram y reanudará la tarea de manera transparente.

### Prevención
Mantener `MAX_CONCURRENT_DOWNLOADS=1` y `PARALLEL_CONNECTIONS` entre 4 y 8 en `.env`.

---

## 4. Referencia de Archivo Expirada (`FileReferenceExpiredError`)

### Síntoma
Durante la descarga de un archivo de gran tamaño, aparece en los logs:
`FileReferenceExpiredError en chunk X. Refrescando referencia de archivo...`

### Causa
Telegram invalida las referencias de archivo (*file references*) de MTProto tras un tiempo determinado.

### Solución
`FileDownloader` cuenta con renovación automática: re-consulta el mensaje a través de Telethon, obtiene una nueva referencia y reanuda la transferencia sin reiniciar desde cero.

### Prevención
No requiere acción manual; el mecanismo de auto-recuperación está integrado en el código.

---

## 5. Espacio Insuficiente en Disco

### Síntoma
La descarga pasa a estado `ERROR` con el mensaje:
`Espacio insuficiente en disco. Disponible: X, Necesario: Y`

### Causa
El volumen o disco donde apunta `DOWNLOAD_DIR` no tiene suficiente espacio libre para el tamaño total del archivo o viola el margen `MIN_DISK_SPACE_GB`.

### Solución
1. Libere espacio en el disco de destino.
2. Si cuenta con poco espacio, reduzca `MIN_DISK_SPACE_GB` en `.env` (ej. `2.0`).
3. Reintente el archivo en el bot enviando `/retry <ID>`.

### Prevención
Monitorear el almacenamiento del servidor y configurar un `DOWNLOAD_DIR` en una partición con capacidad adecuada.

---

## 6. Archivo en Estado `ERROR` tras 5 Intentos

### Síntoma
La cola omite un archivo y muestra en logs: `Límite máximo de reintentos (5) alcanzado`.

### Causa
El archivo experimentó fallos repetidos (cortes de red, falta de espacio en disco o mensaje borrado en Telegram) alcanzando el límite de seguridad de `QueueManager`.

### Solución
1. Solucione la causa raíz (espacio o red).
2. En el bot de Telegram, ejecute `/retry <ID>` para resetear el contador de reintentos a 0 y regresar el archivo a `PENDIENTE`.
3. O envíe `/retry` para resetear todos los archivos en error.

### Prevención
Revisar periódicamente los logs en `logs/downloader.log` o el comando `/files` con filtro de errores en el bot.

---

## 7. Red Docker Externa no Encontrada (`teelagram-jdownloader`)

### Síntoma
Al ejecutar `docker compose up`, Docker falla indicando:
`network teelagram-jdownloader declared as external, but could not be found`

### Causa
El archivo `docker-compose.yaml` declara la red `teelagram-jdownloader` como externa y requiere que exista previamente en el host.

### Solución
Cree la red antes de levantar el contenedor:
```bash
docker network create teelagram-jdownloader
docker compose up -d
```

### Prevención
Crear siempre la red compartida como paso previo al despliegue inicial.

---

## 8. Error de Autenticación en MyJDownloader (`MYJDAuthFailedException`)

### Síntoma
Al enviar URLs al bot o usar `/jd`, responde:
`❌ Error al enviar a JDownloader: Credenciales de MyJDownloader incorrectas.`

### Causa
`JDOWNLOADER_EMAIL` o `JDOWNLOADER_PASSWORD` en `.env` no coinciden con la cuenta de [my.jdownloader.org](https://my.jdownloader.org).

### Solución
Verifique que puede iniciar sesión en la web de MyJDownloader con esas credenciales y actualice su `.env`.

### Prevención
Asegurarse de usar las credenciales de la cuenta en la nube de MyJDownloader, no la contraseña de la interfaz web local o VNC.
