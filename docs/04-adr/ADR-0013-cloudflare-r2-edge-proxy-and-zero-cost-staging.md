# ADR-0013: Adaptador Cloudflare R2 (S3), Proxy Edge en Pages Functions y Despliegue a `$0 USD` 📝

- **Fecha**: 2026-12-02
- **Estado**: Aceptada
- **Hito Asociado**: `Spec 018` · Relacionada con [`ADR-0004`](ADR-0004-editorial-governance-and-role-separation.md), [`ADR-0005`](ADR-0005-cultural-media-streaming-and-integrity.md), [`ADR-0010`](ADR-0010-dam-ecosystem-rfc9110-streaming-and-quota-isolation.md), [`ADR-0012`](ADR-0012-webp-image-pipeline-hero-taxonomy-media-and-cloud-storage.md)

---

## 📌 Contexto
Publicar un entorno cloud con HTTPS limpio a presupuesto fijo **`$0 USD/mes`** exigía resolver seis restricciones técnicas identificadas en auditoría:
1. **Almacenamiento sin egresos**: Se disponía de cuota gratuita en Cloudflare R2 (`10 GB` Standard, `0` egress), requiriendo habilitar `@aws-sdk/client-s3` y `@aws-sdk/s3-request-presigner` sobre `IStorageService`.
2. **Contenedores de `512 MB RAM`**: Riesgo de OOM con procesamiento paralelo de `sharp`, arenas glibc, Argon2id y cargas multipart grandes.
3. **Ancho de banda backend acotado (`5 GB/mes`)**: Hacer proxy de todo el binario multimedia desde el servidor API agotaría la cuota mensual, mientras un bucket R2 público rompería la gobernanza editorial de borradores.
4. **Cookies `HttpOnly` *cross-site* y payload de subida**: Sin mismo origen (`https://<PUBLIC_DOMAIN>`), ITP de Safari/iOS bloquea cookies de sesión entre orígenes distintos.
5. **Anti-spoofing de IP detrás de proxy y despertar en frío**: `trustProxy: true` permisivo permitiría falsificar `X-Forwarded-For` accediendo directamente a `<BACKEND_ORIGIN>`, y PostgreSQL *serverless* requiere tolerancia al despertar inicial.
6. **Paridad de cabeceras de seguridad y no-indexación reversible**: Replicar CSP/cachés de Nginx en el borde con `X-Robots-Tag: noindex` reversible para entornos de evaluación.

## 💡 Decisión
1. **Arquitectura A a `$0 USD/mes` y Portabilidad Docker**:
   - **Frontend + BFF Edge**: **Cloudflare Pages + Pages Functions** (`https://<PUBLIC_DOMAIN>`).
   - **Backend API**: **Render Docker** (`<BACKEND_SERVICE>` en `https://<BACKEND_ORIGIN>`, `512 MB RAM`, `node:24.15.0-slim`).
   - **Base de Datos**: **Neon Free PostgreSQL 18** con extensiones `pgvector`, `pg_trgm`, `unaccent`, `citext`, `btree_gin`, `btree_gist`, `uuid-ossp`, `pg_stat_statements`, `pgcrypto`.
   - **Almacenamiento**: **Cloudflare R2** (`<R2_MEDIA_BUCKET>`, `0` egress).
2. **`S3StorageAdapter` sobre `IStorageService` (`STORAGE_DRIVER=s3`)**:
   - Configurado con `S3_REGION=auto`, `S3_ENDPOINT=https://<CF_ACCOUNT_ID>.r2.cloudflarestorage.com` y `S3_FORCE_PATH_STYLE=true`; implementa `putObject`, `headObject`, `getObjectStream` (`Range`/`headOnly`), `deleteObjects` (lotes `<= 1.000`) y `getPresignedReadUrl` con firma SigV4 local.
3. **Bucket R2 100 % Privado y Modo `MEDIA_DELIVERY_MODE=redirect`**:
   - Public Access deshabilitado en `<R2_MEDIA_BUCKET>`, CORS estricto para `https://<PUBLIC_DOMAIN>` y reglas *lifecycle* (`1` día en multiparts incompletos y `30` días en `backups/db/`).
   - El backend valida `estado === 'ratificado'` (`404` en borradores), resuelve `HEAD` e `If-None-Match` (`304`) antes de firmar, y en `GET` estándar emite `302 Found` (`TTL = 300 s` público / `TTL = 60 s` admin `no-store`) o `Content-Disposition: attachment` en `?download=1`. *(Complementado en `Spec 020` / `ADR-0015` por streaming mismo origen en el BFF Edge).*
4. **Proxy Same-Origin y Anti-Spoofing (`edgeProxyGuard`)**:
   - `functions/_shared/proxy.ts` sanea `host`, cabeceras *hop-by-hop* y `x-misak-*` entrantes, preserva `Origin`/`Range`/`Cookie` y reenvía múltiples `Set-Cookie` vía `getSetCookie()`.
   - Fastify fija `TRUST_PROXY_HOPS=1` y valida `X-Misak-Edge-Secret` en tiempo constante (`crypto.timingSafeEqual`) en `/api/*`, `/auth/*` y `/health/ready` (`403 EDGE_PROXY_REQUIRED`, eximiendo únicamente `GET /health` como liveness puro sin tocar PostgreSQL), vinculando `X-Misak-Client-IP` (`node:net` `isIP()`) a rate limits y `AuditLog`.
5. **Contención de RAM, Pool Neon y No-Indexación Reversible**:
   - `sharp.cache(false)` + `sharp.concurrency(1)` secuencial, `MALLOC_ARENA_MAX=2`, `NODE_OPTIONS=--max-old-space-size=256`, `ARGON2_MEMORY_KIB=19456`, `MAX_VIDEO_UPLOAD_MB=25`, `PG_CONNECT_TIMEOUT_MS=15000`, `PG_POOL_MAX=8`.
   - `generate-edge-files.mjs` emite `dist/_headers` (CSP, seguridad y caché) y `dist/robots.txt`, inyectando `X-Robots-Tag: noindex, nofollow, noarchive` y `Disallow: /` únicamente cuando `VITE_ROBOTS_POLICY=noindex`.

## ⚖️ Consecuencias
- **Positivas**: Operación cloud completa a `$0 USD/mes`, cookies first-party estables, protección criptográfica en el salto BFF → Backend y portabilidad directa a VPS Docker.
- **Compromisos**: Límite práctico de video de `25 MB` en instancia de `512 MB` (parametrizable), *cold starts* fuera de ventanas de *keep-warm* (`GET /health` cada `10 min` sin despertar Neon) y necesidad de respaldo diario automatizado (`postgres:18-alpine` + `AES-256-CBC` hacia `backups/db/` en `<R2_MEDIA_BUCKET>`).
