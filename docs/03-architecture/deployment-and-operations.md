# Arquitectura de Despliegue y Operación (`$0 USD` — arc42 §7) 🚀

Este documento describe la vista de despliegue (*Deployment View*, **arc42 §7** / **Modelo C4**) y la guía operativa (**Diátaxis**) de **`Wamtɵrmarɵpik — Diccionario Misak`** (`v0.9.0`), operando en nube pública a costo fijo **`` `$0 USD` `` / mes** (`ADR-0013`, `ADR-0015`, `v0.7.1`, `Spec 023`) con portabilidad íntegra hacia Docker (`docker/compose.yml` y `docker/compose.prod.yml`).

> **Política Zero-Leak:** Todos los servicios, dominios, endpoints y depósitos de almacenamiento privados se expresan mediante placeholders canónicos (`https://<PUBLIC_DOMAIN>`, `https://<BACKEND_ORIGIN>`, `<BACKEND_SERVICE>`, `<R2_MEDIA_BUCKET>`, `<R2_PUBLIC_DOCS_BUCKET>`, `<CF_ACCOUNT_ID>`).

---

## 1. Modelo de Despliegue C4 (Entorno Cloud `$0 USD`)

```mermaid
flowchart TB
    User["Usuario / PWA Offline-First\n(Navegador Móvil / Escritorio)"]
    Pages["Cloudflare Pages + Pages Functions BFF\n(https://PUBLIC_DOMAIN · proxy.ts + stream.ts anti-SSRF + 415)"]
    Backend["Render Docker (BACKEND_SERVICE)\n(https://BACKEND_ORIGIN · Fastify 5 + Node 24 LTS · 512 MB RAM)"]
    Neon[("Neon PostgreSQL 18 + pgvector\n(Pool -pooler en runtime · Directo para CLI/Dump)")]
    R2Priv[("Cloudflare R2 Privado (R2_MEDIA_BUCKET)\n(0 egress · media/, backups/db/, quarantine/)")]
    GHA["GitHub Actions\n(CI Biome/Tests/E2E · Backup AES-256 · ClamAV R2 Scan)"]
    KeepWarm["Monitor Keep-Warm\n(GET /health cada 10 min · sin despertar Neon)"]
    R2Docs[("Bucket Público Exclusivo de Documentación\n(R2_PUBLIC_DOCS_BUCKET · solo capturas WebP)")]

    User -->|"HTTPS Mismo Origen"| Pages
    Pages -->|"/api/* · /auth/* (X-Misak-Edge-Secret)"| Backend
    Pages -->|"/api/media/:uuid/stream (200/206 anti-SSRF + 10 MIMEs)"| R2Priv
    Backend -->|"Prisma 7 + SSL (PG_POOL_MAX=8)"| Neon
    Backend -->|"S3 SigV4 (S3_FORCE_PATH_STYLE=true)"| R2Priv
    KeepWarm -->|"Liveness puro (exento de edgeProxyGuard)"| Backend
    GHA -->|"pg_dump 18 + AES-256-CBC -> backups/db/"| R2Priv
    GHA -->|"ClamAV clamav/clamav:stable sobre media/"| R2Priv
    GHA -.->|"Solo evidencias visuales públicas de docs"| R2Docs
```

---

## 2. Decisiones Arquitectónicas a `$0 USD` / Mes (`ADR-0013`, `ADR-0015`, `Spec 023`)

### 2.1 Contención Estricta de Memoria en `512 MB RAM`
Para operar de forma estable dentro del contenedor gratuito de Render (`<BACKEND_SERVICE>`, `512 MB RAM`, `750 h/mes`):
- **Heap y asignador Linux**: `NODE_OPTIONS=--max-old-space-size=256` y `MALLOC_ARENA_MAX=2` en `apps/backend-service/Dockerfile`, evitando retención excesiva de arenas glibc.
- **Procesamiento secuencial de imágenes (`sharp`)**: `sharp.cache(false)` y `sharp.concurrency(1)`, generando los `4` perfiles WebP (`thumb_320`, `card_640`, `medium_1024`, `hero_1600`) de forma secuencial con `limitInputPixels: 40_000_000` y stripping EXIF/GPS/ICC/XMP (*CDR*).
- **Argon2id y cargas**: `ARGON2_MEMORY_KIB=19456` (`timeCost: 3`, `parallelism: 1`, mínimo OWASP vigente) y topes por formato (`10 MiB` audio/imagen, `25 MiB` documentos y `MAX_VIDEO_UPLOAD_MB=25` en staging de `512 MB`, hasta `100 MiB` configurable).
- **Pool PostgreSQL resiliente**: `PG_POOL_MAX=8`, `PG_CONNECT_TIMEOUT_MS=15000` (tolerante al despertar *scale-to-zero* de Neon Free) y `keepAlive: true` con mapeo unificado de fallos transitorios a `503 SERVICE_UNAVAILABLE`.

### 2.2 Frontera Edge en Mismo Origen (`nosniff`, Allowlist `10` MIMEs, `415`) y Workbox
- **Proxy BFF + Streaming anti-SSRF**: `functions/_shared/proxy.ts` reenvía `/api/*` y `/auth/*` con `AbortSignal.timeout(28_000)` y emite `X-Content-Type-Options: nosniff` incluso en respuestas de error JSON. En `functions/api/media/[uuid]/stream.ts`, el borde valida anti-SSRF en `Location` hacia R2 (solo `https:`, sin credenciales/puerto, `.r2.cloudflarestorage.com` o allowlist explícita), impone lista blanca cerrada de **`10` MIMEs** (`audio/mpeg`, `audio/ogg`, `audio/wav`, `audio/webm`, `image/webp`, `image/jpeg`, `image/png`, `video/mp4`, `video/webm`, `video/ogg`), bloquea con **`415 INVALID_MEDIA_CONTENT_TYPE`** (sin caché Edge) respuestas fuera de lista y entrega `200`/`206` sin consumir ancho de banda saliente de Render (`5 GB/mes`).
- **Caché multinivel filtrada**: En el borde (con dominio propio), `caches.default` cachea únicamente respuestas `GET` `200` válidas de `image/*` sin `Range`, `download=1` ni `X-Misak-Preview: 1`. En la PWA, **Workbox 7.4** limita `runtimeCaching` a `request.destination === 'image'` y `statuses: [200]`, bloqueando `private`/`no-store` y excluyendo chunks `admin*`.

### 2.3 Operación *Keep-Warm* Sin Despertar Neon (`cron-job.org`)
- **Liveness vs. Readiness**: `GET https://<BACKEND_ORIGIN>/health` está exento de `edgeProxyGuard` y responde `200 { "status": "ok" }` sin consultar PostgreSQL; `GET /health/ready` ejecuta `SELECT 1` pero exige `X-Misak-Edge-Secret`.
- **Frecuencia controlada**: Monitor programado cada **`10 minutos`** (`*/10 * * * *`, `America/Bogota`, `24/7`, `744 h/mes <= 750 h/mes`), timeout `30 s` y alertas tras `3` fallos consecutivos, manteniendo caliente `<BACKEND_SERVICE>` sin consumir `CU-hours` de Neon Free.

### 2.4 Respaldos Cifrados AES-256 y Escaneo Antimalware Asíncrono ClamAV en CI (`Spec 023`)
- **Respaldo diario automático (`.github/workflows/backup-db.yml`)**: Contenedor `postgres:18-alpine` ejecuta `pg_dump --format=custom --no-owner --no-privileges` sobre la conexión directa sin `-pooler`, cifra el volcado con **`OpenSSL AES-256-CBC`** (`-pbkdf2 -iter 600000 -salt`), genera `.sha256` y sube ambos artefactos a `<R2_MEDIA_BUCKET>/backups/db/`, con regla *lifecycle* de expiración a **`30` días**.
- **Escaneo antimalware diario ClamAV en CI (`.github/workflows/scan-media-r2.yml`, `` `$0 USD` ``)**:
  - Ejecución diaria (`07:00 UTC`) y `workflow_dispatch` (`mode: scan | eicar-dry-run`, `quarantine_infected`, `prefix`) con `permissions: { contents: read }`.
  - Opera de forma **asíncrona por lotes en GitHub Actions** usando el contenedor oficial **`clamav/clamav:stable`** (no síncrono dentro del backend de `512 MB RAM`), sincronizando únicamente el prefijo validado `^media/([A-Za-z0-9/_-]*)$` (excluyendo `backups/*` y `quarantine/*`).
  - El modo **`eicar-dry-run`** ensambla en runtime el archivo de prueba de `68` bytes (sin cadena literal en Git) y verifica detección positiva sin conectarse a R2 ni a Neon.
  - Ante detecciones reales con `quarantine_infected=true`, copia el objeto a `quarantine/<UTC_TIMESTAMP>/<object_key>` y sube `<object_key>.forensic.json` (`sha256`, `sizeBytes`, `signature`, `runId`), verifica ambos con **`aws s3api head-object`** antes de ejecutar `aws s3 rm` sobre `media/`, deja **`0` escrituras en Neon** y falla (`::error::`) para revisión en `/admin`. Se recomienda regla *lifecycle* de **`90` días** en R2 para `quarantine/`.
- **No-indexación reversible (`generate-edge-files.mjs`) y Paridad Docker**: `VITE_ROBOTS_POLICY=noindex|allow` controla `dist/_headers` y `dist/robots.txt`; localmente, `docker/compose.yml` y `docker/compose.prod.yml` montan `media_data` en `storage/media` detrás de Nginx endurecido (`read_only: true`, `cap_drop: ALL`).

---

## 3. Contrato de Variables de Entorno y Secretos CI (Solo Placeholders)

### 3.1 Cloudflare Pages & Pages Functions (`apps/web-client`)

| Ámbito | Variable | Valor / Placeholder Canónico | Propósito |
| :--- | :--- | :--- | :--- |
| Build | `NODE_VERSION` | `24.15.0` | Fija Node 24 LTS en compilación Vite 8 |
| Build | `VITE_API_URL` | `""` *(vacío)* | Garantiza llamadas en mismo origen |
| Build | `VITE_ROBOTS_POLICY` | `noindex` \| `allow` | Emisión condicional de `dist/_headers` y `dist/robots.txt` |
| Runtime | `BACKEND_ORIGIN` | `https://<BACKEND_ORIGIN>` | Destino privado del BFF `proxy.ts` / `stream.ts` |
| Runtime | `EDGE_PROXY_SECRET` | `<EDGE_PROXY_SECRET>` | Secreto compartido de autenticación de borde |
| Runtime | `MEDIA_ALLOWED_REDIRECT_HOSTS` | *(opcional CSV)* | Allowlist adicional de hosts S3/R2 permitidos |

### 3.2 Backend Render Docker (`<BACKEND_SERVICE>`)

| Categoría | Variable | Valor / Placeholder Canónico | Propósito |
| :--- | :--- | :--- | :--- |
| Runtime | `NODE_ENV` · `PORT` · `HOST` | `production` · `3000` · `0.0.0.0` | Ejecución HTTP en contenedor |
| Memoria | `NODE_OPTIONS` · `MALLOC_ARENA_MAX` | `--max-old-space-size=256` · `2` | Contención en `512 MB RAM` |
| Red / Borde | `TRUST_PROXY_HOPS` · `CORS_ORIGIN` | `1` · `https://<PUBLIC_DOMAIN>` | Confianza de salto único y origen CORS exacto |
| Red / Borde | `EDGE_PROXY_ENFORCE` · `EDGE_PROXY_SECRET` | `true` · `<EDGE_PROXY_SECRET>` | Bloqueo `403 EDGE_PROXY_REQUIRED` fuera del BFF |
| Base de Datos | `DATABASE_URL` | `postgresql://<USER>:<PASSWORD>@<PG_POOLER_HOST>/<DB>?sslmode=require` | Cadena *pooled* para Fastify (`PG_POOL_MAX=8`, `PG_CONNECT_TIMEOUT_MS=15000`) |
| CLI / Migraciones | `NEON_DIRECT_DATABASE_URL` | `postgresql://<USER>:<PASSWORD>@<PG_DIRECT_HOST>/<DB>?sslmode=require` | Cadena directa **sin `-pooler.`** exigida por `assertDirectDatabaseUrl()` |
| Auth / Argon2 | `JWT_SECRET` · `JWT_REFRESH_SECRET` | `<SECRET_32B_HEX>` | Firma de access/refresh tokens (`15m` / `7d`) |
| Auth / Argon2 | `ARGON2_MEMORY_KIB` · `ARGON2_TIME_COST` | `19456` · `3` | Hashing Argon2id seguro en `512 MB RAM` |
| Storage R2 | `STORAGE_DRIVER` · `MEDIA_DELIVERY_MODE` | `s3` · `redirect` | Adaptador `S3StorageAdapter` + URL prefirmada (`TTL=300s`/`60s`) |
| Storage R2 | `S3_ENDPOINT` · `S3_BUCKET` · `S3_REGION` | `https://<CF_ACCOUNT_ID>.r2.cloudflarestorage.com` · `<R2_MEDIA_BUCKET>` · `auto` | Bucket privado R2 con `S3_FORCE_PATH_STYLE=true` |
| Storage R2 | `S3_ACCESS_KEY_ID` · `S3_SECRET_ACCESS_KEY` | `<R2_RUNTIME_KEY>` · `<R2_RUNTIME_SECRET>` | Credenciales acotadas al bucket del entorno |

### 3.3 GitHub Actions — Respaldos (`backup-db.yml`) y Escaneo Antimalware (`scan-media-r2.yml`)

| Workflow | Secreto GitHub | Placeholder Canónico | Uso |
| :--- | :--- | :--- | :--- |
| `backup-db.yml` | `NEON_DIRECT_DATABASE_URL` | `postgresql://<USER>:<PASSWORD>@<PG_DIRECT_HOST>/<DB>?sslmode=require` | `pg_dump` 18 sin PgBouncer |
| `backup-db.yml` | `BACKUP_ENCRYPTION_PASSPHRASE` | `<BACKUP_PASSPHRASE>` | Cifrado `AES-256-CBC` PBKDF2 |
| Ambos | `R2_ENDPOINT` · `R2_BUCKET` | `https://<CF_ACCOUNT_ID>.r2.cloudflarestorage.com` · `<R2_MEDIA_BUCKET>` | Endpoint S3 y depósito privado R2 |
| `backup-db.yml` | `R2_BACKUP_ACCESS_KEY_ID` / `SECRET` | `<R2_BACKUP_KEY>` / `<R2_BACKUP_SECRET>` | Token acotado para respaldos |
| `scan-media-r2.yml` | `R2_ACCESS_KEY_ID` / `R2_SECRET_ACCESS_KEY` | `<R2_SCAN_KEY>` / `<R2_SCAN_SECRET>` | Token `Object Read & Write` (o `Read only`) para escaneo ClamAV y `quarantine/` |
