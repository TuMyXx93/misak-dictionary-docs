# Política de Seguridad y Salvaguarda Patrimonial 🛡️

La seguridad informática, la integridad editorial y la soberanía sobre el patrimonio lingüístico en **`Wamtɵrmarɵpik — Diccionario Misak`** constituyen una prioridad institucional de primer orden. Este documento describe de forma verificable las **`7` capas defensivas activas**, el alcance exacto del escaneo antimalware asíncrono en CI y el canal para reportar vulnerabilidades.

---

## 📋 Versiones Soportadas

| Versión | Estado de Soporte |
| :--- | :---: |
| **`v0.9.x`** (`v0.9.0`) | ✅ Soportada activamente |
| `< v0.9.0` | ❌ Obsoleta (superada por `Spec 001`–`Spec 023`) |

---

## 🔒 Reporte Responsable de Vulnerabilidades

Si identificas un posible riesgo de seguridad en la plataforma o en cualquiera de sus recursos asociados, **NO abras un Issue público** ni incluyas credenciales, URLs firmadas ni datos sensibles en comentarios abiertos:

1. Utiliza **GitHub Security Advisories** en la pestaña **Security → Advisories → Report a vulnerability** de este repositorio (`TuMyXx93/misak-dictionary-docs`).
2. Incluye pasos mínimos y éticos de reproducción, el componente afectado (interfaz pública, flujo multimedia, panel editorial, etc.) y el impacto observado.
3. Evita pruebas destructivas o contra instancias y depósitos de almacenamiento de terceros.

### Compromiso de Respuesta
- Acusaremos recibo de tu reporte en un plazo estimado de **24 a 48 horas hábiles**.
- Evaluaremos el hallazgo bajo nuestras puertas de seguridad (`version-gate` / `merge-gate`) y coordinaremos la remediación antes de cualquier divulgación.

---

## 🛡️ Arquitectura de Defensa en Profundidad (`7` Capas Activas — `Spec 023`)

1. **Perímetro, RBAC, `edgeProxyGuard` y Control Público (`publicAccessGuard`)**:
   - Hashing de contraseñas con **Argon2id** (`ARGON2_MEMORY_KIB=19456` en entornos de `512 MB RAM`), access tokens JWT (`15m`) exclusivamente en memoria volátil y cookies `HttpOnly` (`SameSite=Lax`, `misak_rt`/`misak_at`) con rotación atómica CAS + ventana idempotente `RefreshGraceStore` (`15 s`) manteniendo detección de reuso RFC 9700.
   - Control de acceso basado en **`6` roles institucionales**, separación estricta de funciones (`content_admin` vs. `cultural_reviewer`), bitácora de auditoría inmutable (`AuditLog`) y bloqueo inmediato de cuentas suspendidas (`403 AUTH_ACCOUNT_SUSPENDED`).
   - Limitación de tasa en rutas públicas, `/auth` y `/admin`; `TRUST_PROXY_HOPS` acotado; validación en tiempo constante (`crypto.timingSafeEqual`) de `X-Misak-Edge-Secret` en `/api/*`, `/auth/*` y `/health/ready` (`403 EDGE_PROXY_REQUIRED`, eximiendo `GET /health` como liveness puro sin despertar Neon); validación `X-Misak-Client-IP` vía `node:net` `isIP()`; e interruptor `PUBLIC_ACCESS_ENABLED` (`503 PUBLIC_ACCESS_RESTRICTED` + `no-store` + `Retry-After: 3600` con vista previa editorial `X-Misak-Preview: 1` libre de caché).
2. **Límites Estrictos de Carga Útil y Cotas Anti-*ZIP Bomb* (`ooxmlWorkbookReader.ts`)**:
   - Topes por formato en subidas multimedia: **`10 MiB`** en audio e imagen, **`25 MiB`** en documentos y hasta **`100 MiB`** configurable vía `MAX_VIDEO_UPLOAD_MB` en video (`25 MiB` en staging `512 MB RAM`), junto con validación multipart estricta.
   - Lector OOXML puro (`.xlsm`/`.xlsx`) que inspecciona únicamente entradas `.xml`/`.rels` (ignorando `xl/vbaProject.bin` y macros/binarios) bajo cotas anti-*ZIP bomb* (`maxTotalEntries: 5000`, `maxXmlEntries: 2000`, `maxEntryUncompressedBytes: 25 MiB`, `maxTotalUncompressedBytes: 64 MiB`, `maxCompressionRatio: 100` desde `1 MiB`, `inflateRawSync(..., { maxOutputLength })`), validación de offsets/firma local y bloqueo de *path traversal* (`../`, `\`, `\0`).
3. **Validación Binaria (*Magic Bytes*), Bloqueo de Firmas Peligrosas y Cierre del Bypass UTF-16LE BOM**:
   - Ejecución temprana de `detectDangerousSignature` antes de `detectMimetype` (`magic-byte-validator.ts`), rechazando firmas ejecutables, empaquetados/documentos activos y marcado web (`MZ` `4D 5A`, `\x7fELF`, Mach-O, `PK\x03\x04`, `#!`, `%PDF-`, BOM UTF-16 `FF FE`/`FE FF`, `<!doctype`, `<html`, `<script`, `<?php`, `<svg`).
   - Validación de cabecera MPEG **Layer III** de `4` bytes en archivos MP3 crudos, cerrando el bypass mediante payloads con BOM UTF-16LE (`0xFF 0xFE`).
   - Normalización de `declaredMimetype` (eliminando parámetros `; charset=...`) y fallo cerrado `400` en `UploadMediaUseCase` tras retirar extensiones `'svg'` y respaldo `'bin'`, más saneado de `originalFilename`.
4. **Re-codificación y Desarme de Imágenes (*CDR*) con `sharp`**:
   - Todas las imágenes raster admitidas pasan por re-codificación destructiva hacia **`WebP`** (`limitInputPixels: 40_000_000`, `.rotate()`), eliminando metadatos **EXIF/GPS/ICC/XMP** y neutralizando *polyglots*.
5. **Cuarentena Editorial Previa a Ratificación (`borrador` → `404` Público)**:
   - Todo recurso multimedia recién cargado nace en estado `borrador` dentro del bucket privado `<R2_MEDIA_BUCKET>` (o `storage/media/` fuera del árbol web público) y devuelve **`HTTP 404`** homogéneo en `/api/media/:uuid/stream` hasta recibir ratificación cultural (`ratificado`) en `/admin`.
6. **Frontera HTTP Edge/Backend Fail-Closed (`nosniff`, Allowlist `10` MIMEs y `415`)**:
   - Lista blanca cerrada de **`10` tipos MIME** multimedia (`audio/mpeg`, `audio/ogg`, `audio/wav`, `audio/webm`, `image/webp`, `image/jpeg`, `image/png`, `video/mp4`, `video/webm`, `video/ogg`).
   - El proxy Edge (`functions/_shared/proxy.ts` y `functions/api/media/[uuid]/stream.ts`) emite **`X-Content-Type-Options: nosniff`** en todas las respuestas (incluidos errores JSON y *pass-through*), valida anti-SSRF en `Location` de R2 (`https:`, sin credenciales/puerto, dominio `.r2.cloudflarestorage.com` o allowlist explícita) y bloquea con **`415 INVALID_MEDIA_CONTENT_TYPE`** (sin cachear en Edge) cualquier respuesta `200`/`206` fuera de la lista blanca.
   - En backend (`sendMediaStream.ts`, `mediaRoutes.ts`, `adminMediaRoutes.ts`), se bloquean con `415` redirects prefirmados fuera de lista, se aplica degradación segura (`application/octet-stream`, `attachment`, `Content-Security-Policy: default-src 'none'; sandbox`, `private, no-store`), se sanea `Content-Disposition` (`<= 180` caracteres) y se aplica CSP con `font-src 'self'` (tipografía `Andika` local) y `Cache-Control: no-store` en rutas sensibles.
7. **Escaneo Antimalware Asíncrono Diario en GitHub Actions con ClamAV (`` `$0 USD` ``)**:
   - El workflow `.github/workflows/scan-media-r2.yml` se ejecuta diariamente (`07:00 UTC`) y bajo demanda (`workflow_dispatch`) con permisos mínimos `contents: read`, sincronizando únicamente el prefijo validado `media/` (`^media/([A-Za-z0-9/_-]*)$`, excluyendo `backups/*` y `quarantine/*`) hacia almacenamiento efímero del runner y analizando con el contenedor oficial **`clamav/clamav:stable`**.
   - **Alcance honesto:** el escaneo con ClamAV opera de forma **asíncrona por lotes en CI** (y **no** de forma síncrona dentro del contenedor backend de `512 MB RAM`), complementando en diferido las capas binarias y HTTP síncronas (capas 2–6).

---

## 🔍 Procedimiento de Cuarentena Forense en R2 (`quarantine/`) y Respaldos AES-256

- **Cuarentena forense ante detecciones (`mode: scan`, `quarantine_infected: true`)**:
  1. Copia el objeto comprometido hacia `quarantine/<UTC_TIMESTAMP>/<object_key>` dentro de `<R2_MEDIA_BUCKET>`.
  2. Sube el manifiesto `<object_key>.forensic.json` (`keyOriginal`, `keyQuarantine`, `sha256`, `sizeBytes`, `signature`, `detectedAtUtc`, `runId`, `runAttempt`).
  3. Verifica ambos objetos en destino mediante **`aws s3api head-object`** antes de ejecutar `aws s3 rm` sobre la ruta activa en `media/`.
  4. Realiza **`0` escrituras en PostgreSQL/Neon**; el job falla (`::error::`) para alertar al equipo editorial y gestionar el retiro definitivo desde `/admin`.
  5. Regla recomendada de ciclo de vida en Cloudflare R2 sobre `quarantine/`: expiración automática a **`90` días**.
- **Prueba controlada (`eicar-dry-run`)**: ensambla en runtime el archivo estándar de prueba (`68` bytes, **sin almacenar la cadena literal en Git**) y valida la detección positiva de `clamscan` (`exit 1`) sin conectarse a R2 ni a Neon.
- **Respaldos cifrados y Soberanía CARE**: `pg_dump --format=custom` diario (`postgres:18-alpine`) cifrado con **AES-256-CBC** (`PBKDF2`, `600.000` iteraciones) + `.sha256` hacia `<R2_MEDIA_BUCKET>/backups/db/` con retención de `30` días, cero exfiltración del corpus Namtrik a APIs externas de IA y política estricta **Zero-Leak**.
