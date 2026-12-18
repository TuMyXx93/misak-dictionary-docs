# Soberanía de Datos Indígenas (Principios CARE) y Postura de Seguridad 🛡️

La arquitectura de **`Wamtɵrmarɵpik — Diccionario Misak`** (`v0.9.0`) trata la seguridad informática y la soberanía cultural como una sola disciplina: proteger la plataforma significa proteger el patrimonio intelectual colectivo del **Pueblo Indígena Misak**. Consulta el detalle completo de controles y reporte responsable en **[`SECURITY.md`](../../SECURITY.md)**.

---

## 1. Implementación Arquitectónica de los Principios CARE

| Principio CARE | Significado Institucional | Materialización en la Arquitectura de `Wamtɵrmarɵpik` (`v0.9.0`) |
| :--- | :--- | :--- |
| **C — Collective Benefit**<br>*(Beneficio Colectivo)* | Los datos deben servir a la comunidad en su lengua y contexto territorial. | Organización en `6` Campos Semánticos Territoriales (`C1`–`C6`), jerarquía `Namtrik / Castellano >= 1.25×` con tipografía offline `Andika` (`0 B` extra con formato inline) y PWA rural (`81.28 kB`). |
| **A — Authority to Control**<br>*(Autoridad para Controlar)* | El pueblo indígena gobierna qué se ratifica, qué se publica y cuándo se abre el acceso. | Rol `cultural_reviewer`, separación de funciones (`409 SELF_RATIFICATION_FORBIDDEN`), banderas `PUBLIC_ONLY_RATIFIED` y **`PUBLIC_ACCESS_ENABLED`** (`503` + vista previa editorial `X-Misak-Preview: 1`), cuarentena inicial `borrador` → `404` público, y protección `409` en taxonomía y `46` abreviaturas. |
| **R — Responsibility**<br>*(Responsabilidad)* | Garantizar trazabilidad, calidad continua y preservación ante fallos o amenazas. | Bitácora `AuditLog` inmutable, **`1.539` unitarios + `14/14` PG 18 (`searchRankingMisak`) + `18/18` E2E Playwright WCAG 2.2 AA**, escaneo diario **ClamAV** en CI (`quarantine/<TS>/`, `0` escrituras Neon) y respaldos cifrados **AES-256-CBC** (`30` días). |
| **E — Ethics**<br>*(Ética y Privacidad)* | Evitar exfiltración y proteger la privacidad de personas y lugares sagrados. | Búsqueda híbrida y `pgvector` **100 % locales** (cero APIs comerciales externas de IA), desarme *CDR* con stripping EXIF/GPS/ICC/XMP vía `sharp`, bucket R2 privado `<R2_MEDIA_BUCKET>` y política **Zero-Leak**. |

---

## 2. Defensa en Profundidad (`7` Capas Activas — `Spec 023`)

1. **Perímetro, Sesiones CAS, RBAC y Control Público**: Argon2id (`ARGON2_MEMORY_KIB=19456`), JWT en memoria (`15m`), cookies `HttpOnly` (`misak_rt`/`misak_at`) con rotación atómica CAS + `RefreshGraceStore` (`15 s`, detección de reuso RFC 9700), micro-caché RBAC (`15 s`), `edgeProxyGuard` (`X-Misak-Edge-Secret` en tiempo constante + `X-Misak-Client-IP` vía `node:net` `isIP()`, eximiendo `GET /health`), bloqueo de cuentas suspendidas (`403 AUTH_ACCOUNT_SUSPENDED`) y `publicAccessGuard` (`503 PUBLIC_ACCESS_RESTRICTED`).
2. **Límites de Carga y Cotas Anti-*ZIP Bomb* (`ooxmlWorkbookReader.ts`)**: Topes por formato (`10 MiB` audio/imagen, `25 MiB` documento, hasta `100 MiB` video / `25 MiB` en staging) y lector OOXML puro que ignora `xl/vbaProject.bin`, valida offsets/firmas y bloquea *path traversal* (`maxTotalEntries: 5000`, `maxXmlEntries: 2000`, `25 MiB` por entrada / `64 MiB` totales, ratio `100×` desde `1 MiB`).
3. **Validación Binaria (*Magic Bytes*) y Cierre del Bypass UTF-16LE BOM**: `detectDangerousSignature` previo a `detectMimetype` (`MZ`, `\x7fELF`, Mach-O, `PK\x03\x04`, `#!`, `%PDF-`, BOM UTF-16 `FF FE`/`FE FF`, `<!doctype`, `<html`, `<script`, `<?php`, `<svg`), validación MPEG **Layer III** de `4` bytes en MP3 crudos, normalización `declaredMimetype`, retiro de `'svg'`/`'bin'` (`400` fail-closed) y saneado de `originalFilename`.
4. **Desarme *CDR* de Imágenes con `sharp`**: Re-codificación destructiva a WebP (`limitInputPixels: 40_000_000`, `.rotate()`), eliminando metadatos EXIF/GPS/ICC/XMP y *polyglots*.
5. **Cuarentena Editorial Previa a Ratificación**: Todo archivo subido nace en `borrador` dentro de `<R2_MEDIA_BUCKET>` devolviendo `HTTP 404` homogéneo en `/api/media/:uuid/stream` hasta su aprobación explícita.
6. **Frontera HTTP Edge/Backend Fail-Closed (`nosniff`, Allowlist `10` MIMEs y `415`)**: `X-Content-Type-Options: nosniff` en todas las respuestas (`proxy.ts`, `stream.ts`, backend), lista blanca cerrada de `10` MIMEs con rechazo `415 INVALID_MEDIA_CONTENT_TYPE` sin caché Edge ni redirects presignados, degradación segura (`CSP sandbox`, `private, no-store`), `Content-Disposition` saneado (`<= 180` chars), anti-SSRF en `Location` R2, CSP `font-src 'self'` y contenedores Docker `read_only: true` + `cap_drop: ALL`.
7. **Escaneo Antimalware Asíncrono Diario con ClamAV en CI (`scan-media-r2.yml`, `` `$0 USD` ``)**: Ejecución diaria por lotes en GitHub Actions con el contenedor oficial **`clamav/clamav:stable`** sobre `media/` de `<R2_MEDIA_BUCKET>` (nunca síncrono dentro del backend de `512 MB RAM`), prueba controlada `eicar-dry-run` sin literal en Git y cuarentena forense `quarantine/<TS>/` + `.forensic.json` previa verificación `head-object` (`90` días sugeridos en R2, `0` escrituras en Neon).

- **Reporte Responsable de Vulnerabilidades**: Exclusivamente mediante **GitHub Security Advisories** (`Security → Advisories → Report a vulnerability`, ver [`SECURITY.md`](../../SECURITY.md)).
