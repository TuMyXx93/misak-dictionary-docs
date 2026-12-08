# Arquitectura de Despliegue y Operación (`$0 USD` — arc42 §7) 🚀

Este documento describe la vista de despliegue (*Deployment View*, **arc42 §7** / **Modelo C4**) y la guía operativa (**Diátaxis**) de **`Wamtɵrmarɵpik — Diccionario Misak`** (`v0.8.0`), operando en nube pública a costo fijo **`` `$0 USD` `` / mes** (`ADR-0013`, `ADR-0015`, `v0.7.1`) con portabilidad íntegra hacia Docker (`docker/compose.yml` y `docker/compose.prod.yml`).

> **Política Zero-Leak:** Todos los servicios, dominios, endpoints y depósitos de almacenamiento privados se expresan mediante placeholders canónicos (`https://<PUBLIC_DOMAIN>`, `https://<BACKEND_ORIGIN>`, `<BACKEND_SERVICE>`, `<R2_MEDIA_BUCKET>`, `<CF_ACCOUNT_ID>`).

---

## 1. Modelo de Despliegue C4 (Entorno Cloud `$0 USD`)

```mermaid
flowchart TB
    User["Usuario / PWA Offline-First\n(Navegador Móvil / Escritorio)"]
    Pages["Cloudflare Pages + Pages Functions BFF\n(https://PUBLIC_DOMAIN · proxy.ts + stream.ts anti-SSRF)"]
    Backend["Render Docker (BACKEND_SERVICE)\n(https://BACKEND_ORIGIN · Fastify 5 + Node 24 LTS · 512 MB RAM)"]
    Neon[("Neon PostgreSQL 18 + pgvector\n(Pool -pooler en runtime · Directo para CLI/Dump)")]
    R2Priv[("Cloudflare R2 Privado (R2_MEDIA_BUCKET)\n(0 egress · WebP / Audio / Video + backups/db/)")]
    GHA["GitHub Actions\n(CI Biome/Tests/E2E + Backup diario AES-256)"]
    KeepWarm["Monitor Keep-Warm\n(GET /health cada 10 min · sin despertar Neon)"]
    R2Docs[("Bucket Público Exclusivo de Documentación\n(bucket-misakdictionary-docs · solo capturas PNG/WebP)")]

    User -->|"HTTPS Mismo Origen"| Pages
    Pages -->|"/api/* · /auth/* (X-Misak-Edge-Secret)"| Backend
    Pages -->|"/api/media/:uuid/stream (200/206 anti-SSRF)"| R2Priv
    Backend -->|"Prisma 7 + SSL (PG_POOL_MAX=8)"| Neon
    Backend -->|"S3 SigV4 (S3_FORCE_PATH_STYLE=true)"| R2Priv
    KeepWarm -->|"Liveness puro (exento de edgeProxyGuard)"| Backend
    GHA -->|"pg_dump 18 + AES-256-CBC -> .dump.enc"| R2Priv
    GHA -.->|"Solo evidencias visuales públicas de docs"| R2Docs
```

---

## 2. Decisiones Arquitectónicas a `$0 USD` / Mes (`ADR-0013`, `ADR-0015`)

### 2.1 Contención Estricta de Memoria en `512 MB RAM`
Para operar de forma estable dentro del contenedor gratuito de Render (`<BACKEND_SERVICE>`, `512 MB RAM`, `750 h/mes`):
- **Heap y asignador Linux**: `NODE_OPTIONS=--max-old-space-size=256` y `MALLOC_ARENA_MAX=2` en `apps/backend-service/Dockerfile`, evitando retención excesiva de arenas glibc.
- **Procesamiento secuencial de imágenes (`sharp`)**: `sharp.cache(false)` y `sharp.concurrency(1)`, generando los `4` perfiles WebP (`thumb_320`, `card_640`, `medium_1024`, `hero_1600`) de forma secuencial con `limitInputPixels: 40_000_000`.
- **Argon2id y cargas**: `ARGON2_MEMORY_KIB=19456` (`timeCost: 3`, `parallelism: 1`, mínimo OWASP vigente) y límite `MAX_VIDEO_UPLOAD_MB=25` en staging de `512 MB`.
- **Pool PostgreSQL resiliente**: `PG_POOL_MAX=8`, `PG_CONNECT_TIMEOUT_MS=15000` (tolerante al despertar *scale-to-zero* de Neon Free) y `keepAlive: true` con mapeo unificado de fallos transitorios a `503 SERVICE_UNAVAILABLE`.

### 2.2 Entrega Edge en Mismo Origen (`200`/`206`), Caché y Workbox `image`-Only
- **Proxy BFF + Streaming anti-SSRF**: `functions/_shared/proxy.ts` reenvía `/api/*` y `/auth/*` con `AbortSignal.timeout(28_000)` y reintentos breves solo en `GET`/`HEAD`. Para medios públicos, `functions/api/media/[uuid]/stream.ts` resuelve la redirección `302` hacia R2 validando estrictamente `Location` (solo `https:`, sin credenciales/puerto, sufijo `.r2.cloudflarestorage.com` o allowlist explícita), reenvía únicamente `Range`/`If-Range`/`If-None-Match` y entrega `200`/`206` en el mismo origen sin almacenar el cuerpo en RAM y sin consumir ancho de banda saliente de Render (`5 GB/mes`).
- **Caché multinivel filtrada**:
  - En el borde (activa con dominio propio), `caches.default` cachea únicamente respuestas `GET` `200` de `image/*` sin `Range`, `download=1` ni `X-Misak-Preview: 1`.
  - En el cliente PWA, **Workbox 7.4** limita su `runtimeCaching` estrictamente a `request.destination === 'image'` y `statuses: [200]` (`CacheFirst` con `&h=`, `StaleWhileRevalidate` sin `&h=`), bloqueando respuestas `private`/`no-store` vía `cacheWillUpdate` y excluyendo por completo los chunks `admin*`.

### 2.3 Operación *Keep-Warm* Sin Despertar Neon (`cron-job.org`)
- **Liveness vs. Readiness**: `GET /health` está exento de `edgeProxyGuard` y responde `200 { "status": "ok" }` sin consultar PostgreSQL; `GET /health/ready` ejecuta `SELECT 1` pero exige `X-Misak-Edge-Secret`.
- **Frecuencia controlada**: Monitor programado cada **`10 minutos`** (`*/10 * * * *`, `America/Bogota`, `24/7`, `744 h/mes <= 750 h/mes`), timeout `30 s` y alertas tras `3` fallos consecutivos, manteniendo caliente `<BACKEND_SERVICE>` sin consumir `CU-hours` de Neon Free.

### 2.4 Respaldos Cifrados AES-256, No-Indexación Reversible y Paridad Docker
- **Respaldo diario automático (`.github/workflows/backup-db.yml`)**: Contenedor `postgres:18-alpine` ejecuta `pg_dump --format=custom --no-owner --no-privileges` sobre la conexión directa sin `-pooler`, cifra el volcado con **`OpenSSL AES-256-CBC`** (`-pbkdf2 -iter 600000 -salt`), genera firma `.sha256`, elimina el archivo plano y sube `.dump.enc` + `.sha256` a `<R2_MEDIA_BUCKET>/backups/db/`, donde una regla *lifecycle* de R2 expira los respaldos tras **`30` días** (complementado por espejo semanal con `rclone`).
- **No-indexación reversible (`generate-edge-files.mjs`)**: `VITE_ROBOTS_POLICY=noindex` inyecta `X-Robots-Tag: noindex, nofollow, noarchive` en `dist/_headers` y emite `Disallow: /` en `dist/robots.txt`; cambiar a `allow` habilita la indexación pública sin tocar código fuente.
- **Paridad Docker local/VPS**: `docker/compose.yml` y `docker/compose.prod.yml` montan el volumen persistente `media_data` sobre `storage/media` (con fallback de solo lectura hacia `uploads/media` en `LocalStorageAdapter` cuando usa `baseDir` por defecto) detrás de Nginx con `read_only: true` y `cap_drop: ALL`.

---

## 3. Contrato de Variables de Entorno (Solo Placeholders)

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

### 3.3 GitHub Actions — Respaldos Cifrados (`backup-db.yml`)

| Secreto GitHub | Placeholder Canónico | Uso |
| :--- | :--- | :--- |
| `NEON_DIRECT_DATABASE_URL` | `postgresql://<USER>:<PASSWORD>@<PG_DIRECT_HOST>/<DB>?sslmode=require` | `pg_dump` 18 sin PgBouncer |
| `BACKUP_ENCRYPTION_PASSPHRASE` | `<BACKUP_PASSPHRASE>` | Cifrado `AES-256-CBC` PBKDF2 |
| `R2_ENDPOINT` | `https://<CF_ACCOUNT_ID>.r2.cloudflarestorage.com` | Endpoint S3 R2 |
| `R2_BUCKET` | `<R2_MEDIA_BUCKET>` | Depósito privado destino (`backups/db/`) |
| `R2_BACKUP_ACCESS_KEY_ID` / `SECRET` | `<R2_BACKUP_KEY>` / `<R2_BACKUP_SECRET>` | Token acotado para carga de respaldos |
