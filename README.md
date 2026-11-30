# 📝 OpenTodo: Gestor de tareas autoalojado, local-first y sin suscripción

[![GitHub release](https://img.shields.io/github/v/release/OpenTodoApp/OpenTodo?style=flat-square&logo=github)](https://github.com/OpenTodoApp/OpenTodo/releases/latest)
[![Docker Pulls](https://img.shields.io/docker/pulls/ghcr.io/opentodoapp/opentodo?style=flat-square&logo=docker)](https://github.com/OpenTodoApp/OpenTodo/pkgs/container/opentodo)
[![License](https://img.shields.io/github/license/OpenTodoApp/OpenTodo?style=flat-square)](https://github.com/OpenTodoApp/OpenTodo/blob/main/LICENSE)
[![Go Version](https://img.shields.io/badge/Go-1.27+-00ADD8?style=flat-square&logo=go)](https://go.dev/)
[![Architecture](https://img.shields.io/badge/arch-linux%2Famd64%20%7C%20linux%2Farm64-blue?style=flat-square&logo=linux)](https://github.com/OpenTodoApp/OpenTodo/pkgs/container/opentodo)

---

## 📋 Descripción general

**OpenTodo** es una aplicación de tareas de código abierto (AGPL-3.0) que ejecutas en tu propio servidor. Diseñada con arquitectura **local-first**: cada dispositivo mantiene una copia completa de los datos, permitiendo trabajar sin conexión y sincronizando cuando se restablece la conectividad mediante operaciones de campo (field-level CRDT).

No requiere suscripción, no incluye telemetría ni scripts de terceros, y ofrece **cifrado de extremo a extremo opcional** para que el servidor solo almacene texto cifrado. El proyecto es un binario Go único que incluye la PWA React integrada, usa SQLite (WAL) como única base de datos y consume ~20 MB en reposo —ideal para Raspberry Pi y entornos con recursos limitados.

> 🎥 **Vídeo tutorial**: [Mira la instalación completa en YouTube](https://www.youtube.com/@GENBYTE)

---

## ✨ Características principales

- **Captura en lenguaje natural**: Escribe tareas como las dices —«Llamar a Sara el miércoles que viene a las 3pm #trabajo p1»— y OpenTodo extrae fecha, hora, proyecto y prioridad. Soporta dictado, menú compartir del móvil, extensiones de navegador (Chrome, Firefox) y reenvío de correo.
- **Planificación visual con bloqueo de tiempo**: Vista *Today* con tareas vencidas y pendientes, estimaciones de duración y arrastre a calendario día/semana. Incluye modo foco con temporizadores Pomodoro, Flowtime o cuenta atrás que registran el tiempo en la tarea.
- **Proyectos compartidos con roles**: Comparte proyectos con familia o equipo como visor, editor o administrador. Permite asignar tareas, comentar y ver historial de cambios. Todos los miembros editan offline y los cambios se fusionan campo a campo al sincronizar.
- **Datos tuyos, portables y con copias de seguridad**: Todo vive en una carpeta del servidor. Exporta/importa en cualquier momento, programa copias cifradas a disco local, S3 o WebDAV. Importación asistida desde Todoist, TickTick, Things, Super Productivity, Microsoft To Do, Apple Reminders y más, con vista previa y deshacer.
- **Privacidad por defecto y cifrado opcional**: Sin analíticas, crash reporters, pings de actualización ni fuentes de terceros. Mapas y push web activados por defecto y desactivables. El cifrado E2EE hace que el servidor solo guarde texto cifrado; el registro de auditoría nunca almacena contenido de tareas.
- **IA opcional y extensible**: Asistente integrado en la app o conecta tu propio proveedor. Desactivado por defecto y cada cambio es reversible. Expone API REST, OpenAPI 3.1, CalDAV, webhooks, MCP y CLI para construir clientes propios.
- **Multiplataforma nativa**: PWA instalable en cualquier navegador, app nativa en App Store (iOS/iPadOS) y APK para Android (Google Play y F-Droid en camino). Funciona en 20+ plataformas de autoalojamiento documentadas: Docker, Umbrel, Unraid, Home Assistant, Kubernetes/Helm, PikaPods, Coolify, binario único, etc.

---

## 📋 Requisitos del sistema

- **Docker y Docker Compose** (recomendado para producción)
- **Go 1.26+ y Node 22+** para compilar desde fuente
- **Arquitecturas soportadas**: `linux/amd64` y `linux/arm64` (imagen multiarch)
- **Volumen persistente** para `/data` (SQLite + assets)
- **Puerto 8080 TCP** expuesto (configurable via `OPENTODO_PORT`)

---

## 🐳 Instalación

### Docker Compose (recomendado para producción)

```bash
git clone https://github.com/OpenTodoApp/OpenTodo.git
cd OpenTodo
docker compose up -d
```

Accede a `http://localhost:8080`. La primera visita crea la cuenta de propietario. Los datos persisten en el volumen `opentodo-data`.

**Detrás de proxy inverso** (ej. Traefik, Nginx Proxy Manager), define en `.env`:

```env
OPENTODO_BASE_URL=https://todo.ejemplo.com
OPENTODO_BIND=127.0.0.1
```

### Docker run rápido (prueba local)

```bash
docker run -d \
  -p 8080:8080 \
  -v opentodo-data:/data \
  ghcr.io/opentodoapp/opentodo:stable
```

### Binario único (Linux, macOS, Windows)

```bash
# Ejemplo Linux amd64
wget https://github.com/OpenTodoApp/OpenTodo/releases/latest/download/opentodo-linux-amd64
chmod +x opentodo-linux-amd64
./opentodo-linux-amd64
```

Sirve en puerto 8080 y guarda datos en `./data`.

### Compilar desde fuente

```bash
# Requiere Go 1.26+ y Node 22+
make build
./bin/opentodo
```

Genera el binario en `./bin/opentodo` con la PWA embebida.

---

## ⚙️ Configuración

1. **Variables de entorno principales** (todas opcionales, valores por defecto seguros). Se definen en `.env` junto a `docker-compose.yml` o en la UI del proveedor (Coolify, etc.):

   ```env
   # URL pública para cookies seguras y comprobación Origin
   OPENTODO_BASE_URL=https://todo.ejemplo.com
   # Publicar solo en localhost detrás de proxy
   OPENTODO_BIND=127.0.0.1
   # Registro abierto tras la primera cuenta (propietario)
   OPENTODO_ALLOW_SIGNUP=false
   # Token de 16+ chars para primera cuenta (opcional)
   OPENTODO_SETUP_TOKEN=
   # Código de configuración único desde logs (required/off)
   OPENTODO_SETUP_CODE=
   # Nivel de log: debug, info, warn, error
   OPENTODO_LOG_LEVEL=info
   # Límites de importación (MB)
   OPENTODO_IMPORT_MAX_MB=20
   # Días de retención en papelera (0 = manual)
   OPENTODO_TRASH_RETENTION_DAYS=30
   # Push web (on/off)
   OPENTODO_PUSH=on
   # CalDAV y MCP (true/false, off por defecto)
   OPENTODO_CALDAV=false
   OPENTODO_MCP=false
   ```

2. **SSO OIDC** (bloquea campos en Ajustes si se definen):

   ```env
   OPENTODO_OIDC_ISSUER=
   OPENTODO_OIDC_CLIENT_ID=
   OPENTODO_OIDC_CLIENT_SECRET=
   OPENTODO_OIDC_DISPLAY_NAME=
   OPENTODO_OIDC_SSO_ONLY=
   ```

3. **Email a tarea (IMAP)**:

   ```env
   OPENTODO_EMAIL_ADDRESS=
   OPENTODO_EMAIL_IMAP_HOST=
   OPENTODO_EMAIL_IMAP_USER=
   OPENTODO_EMAIL_IMAP_PASSWORD=
   OPENTODO_EMAIL_IMAP_MAILBOX=INBOX
   OPENTODO_EMAIL_POLL_SECONDS=60
   OPENTODO_EMAIL_PROCESSED=move:OpenTodo/Processed
   ```

4. **Backups programados** (preajustes de primer arranque; la UI en Ajustes → Backups prevalece tras el primer arranque):

   ```env
   OPENTODO_BACKUP_DESTINATION=local
   OPENTODO_BACKUP_SCHEDULE=daily
   OPENTODO_BACKUP_TIME=03:00
   OPENTODO_BACKUP_KEEP=7
   OPENTODO_BACKUP_PASSPHRASE_FILE=/run/secrets/opentodo_backup_passphrase
   ```

   Destinos: `local` (directorio), `s3` (compatible), `webdav`. Cifrado con frase de paso (`OPENTODO_BACKUP_PASSPHRASE` o archivo). Programación: `off`, `hourly`, `daily`, `weekly`. Retención por cuenta (`keep`) y edad máxima (`max_age_days`). Compresión opcional.

5. **Modo multi-inquilino (host mode)**: Un proceso sirve múltiples inquilinos por nombre de host. Requiere `OPENTODO_HOST_URL`, `OPENTODO_HOST_TOKEN` (32+ chars) y `OPENTODO_HOST_OPERATOR_ADDR` (default `127.0.0.1:8081`). Límites por defecto: 500 inquilinos abiertos, 10 min idle, 500 MB BD, 5000 ops/hora, 10 miembros. Documentado en `docs/self-hosting/host-mode.md`.

---

## 🚀 Primeros pasos

1. **Despliega** con Docker Compose o el método que prefieras.
2. **Accede** a `http://localhost:8080` (o tu `OPENTODO_BASE_URL`).
3. **Completa el asistente** de creación de la cuenta de propietario (no hay usuario/contraseña por defecto).
4. **Configura** tu zona horaria, idioma y preferencias de notificaciones.
5. **Invita miembros** desde Ajustes → Miembros (mantén `OPENTODO_ALLOW_SIGNUP=false` y envía enlaces de invitación).
6. **Instala la PWA** o las apps móviles (iOS App Store ID `6832200428`, Android APK desde GitHub Releases) e introduce la URL de tu servidor y credenciales.
7. **Genera tokens de API** en Ajustes → Integraciones → Tokens de API para usar la CLI `ot`, plugin Obsidian, nodos n8n, etc.

---

## 💡 Casos de uso

- **Gestión personal de tareas** con captura rápida, planificación diaria y modo foco.
- **Listas compartidas en familia**: compras, quehaceres, recordatorios con roles de edición.
- **Equipos pequeños**: proyectos colaborativos, asignación, comentarios, trabajo offline y sincronización al reconectar.
- **Migración desde Todoist, TickTick, Things, Super Productivity, Microsoft To Do o Apple Reminders** con importación asistida.
- **Automatización** via webhooks, CalDAV, email-a-tarea (IMAP) y MCP para asistentes de IA.
- **Entornos con requisitos de soberanía de datos**: sin telemetría, cifrado E2EE opcional, backups cifrados programados.

---

## 🔒 Acceso remoto seguro

- Usa **proxy inverso con TLS** (Traefik, Nginx Proxy Manager, Caddy) y define `OPENTODO_BASE_URL=https://todo.tudominio.com` + `OPENTODO_BIND=127.0.0.1`.
- Habilita **Authelia / Authelia Companion / OAuth2 Proxy** delante del proxy para 2FA y SSO.
- Para acceso ocasional sin exponer puertos: **Tailscale Funnel** o **Cloudflare Tunnel**.
- El contenedor incluye **healthcheck** (`CMD ["/opentodo", "healthcheck"]` cada 30s) expuesto en `/healthz`.

---

## 🛠️ Gestión y mantenimiento

### Actualizar versión

```bash
docker compose pull
docker compose up -d
```

Los datos persisten en el volumen `opentodo-data`. Migraciones de BD automáticas al arranque. Etiquetas de imagen: `:stable` (último release), `:1` (línea 1.x), `:1.5` (menor), `:1.5.0` (fijo), `:latest` (rama main). Actualizaciones desde 0.1.0 funcionan directo; estabilidad 1.x documentada en `docs/stability.md`.

### Backup manual y restauración

- **UI**: Ajustes → Backups → Crear backup ahora. Descarga el archivo `.zip.crypt` (si cifrado) o `.zip`.
- **Restaurar**: misma pantalla → Restaurar desde archivo.
- **CLI**: `ot backup` (programable via variables de entorno o cron).

### Logs y depuración

```bash
docker compose logs -f opentodo
```

Nivel de log configurable (`OPENTODO_LOG_LEVEL`). Salida stdout/stderr del contenedor. Auditoría de seguridad en `SECURITY.md` (qué se registra: **nunca contenido de tareas**).

### Gestión de usuarios

- Mantén `OPENTODO_ALLOW_SIGNUP=false` y envía enlaces de invitación desde Ajustes → Miembros.
- El propietario puede promover/revocar roles (visor, editor, admin).
- CLI `ot user` para operaciones en lote.

---

## 📝 Licencia

**AGPL-3.0** — [Ver licencia completa](https://github.com/OpenTodoApp/OpenTodo/blob/main/LICENSE)

---

## 📚 Referencias oficiales

- **Repositorio GitHub**: https://github.com/OpenTodoApp/OpenTodo
- **Sitio web y documentación**: https://open-todo.app/docs/
- **Demo online** (copia temporal): https://demo.open-todo.app
- **Releases y binarios**: https://github.com/OpenTodoApp/OpenTodo/releases/latest
- **Docker Hub / GHCR**: https://github.com/OpenTodoApp/OpenTodo/pkgs/container/opentodo
- **Guía de autoalojamiento (20 plataformas)**: https://github.com/OpenTodoApp/OpenTodo/tree/main/docs/self-hosting
- **Referencia de configuración**: https://github.com/OpenTodoApp/OpenTodo/blob/main/docs/self-hosting/configuration.md
- **API REST y OpenAPI**: https://github.com/OpenTodoApp/OpenTodo/blob/main/docs/api.md
- **Comunidad Discord**: https://discord.gg/mmSsuCRduD

---

> 📖 **Artículo original**: [OpenTodo: Gestor de tareas autoalojado, local-first y sin suscripción](https://genbyte.blogspot.com/2026/11/opentodo-gestor-de-tareas-autoalojado_0829285699.html)  
> 🎥 **Canal YouTube**: [GENBYTE](https://www.youtube.com/@GENBYTE)  
> ☕ **Apoya el proyecto**: [Ko-fi](https://ko-fi.com/genbyte) | [Newsletter](https://genbyte.blogspot.com/newsletter)

---

## 🧱 Stack técnico

| Componente | Tecnología |
|------------|------------|
| Backend | Go 1.27 (binario único, SQLite embebido) |
| Frontend | React 18 + TypeScript (PWA, Vite) |
| Almacenamiento local | IndexedDB (fuente de verdad local) |
| Sincronización | Operaciones de campo con reloj lógico híbrido |
| Base de datos servidor | SQLite (WAL) en `/data` (archivo único) |
| Imagen Docker | Distroless static-debian12 nonroot (~50 MB) |
| API | OpenAPI 3.1 generado desde código (estable en 1.x) |
| Protocolos extra | CalDAV, Webhooks, MCP, IMAP, S3, WebDAV |