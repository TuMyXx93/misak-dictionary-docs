# Soberanía de Datos Indígenas (Principios CARE) y Postura de Seguridad 🛡️

La arquitectura de **`Wamtɵrmarɵpik — Diccionario Misak`** (`v0.8.0`) trata la seguridad informática y la soberanía cultural como una sola disciplina: proteger la plataforma significa proteger el patrimonio intelectual colectivo del **Pueblo Indígena Misak**.

---

## 1. Implementación Arquitectónica de los Principios CARE

| Principio CARE | Significado Institucional | Materialización en la Arquitectura de `Wamtɵrmarɵpik` (`v0.8.0`) |
| :--- | :--- | :--- |
| **C — Collective Benefit**<br>*(Beneficio Colectivo)* | Los datos deben servir a la comunidad en su lengua y contexto territorial. | Organización en `6` Campos Semánticos Territoriales (`C1`–`C6`), jerarquía visual `Namtrik > Castellano` con tipografía offline `Andika` y operación PWA rural optimizada (`81.30 kB`). |
| **A — Authority to Control**<br>*(Autoridad para Controlar)* | El pueblo indígena gobierna qué se ratifica, qué se publica y cuándo se abre el acceso. | Rol `cultural_reviewer`, separación de funciones (`409 SELF_RATIFICATION_FORBIDDEN`), banderas `PUBLIC_ONLY_RATIFIED` y **`PUBLIC_ACCESS_ENABLED`** (`503` + vista previa editorial `X-Misak-Preview: 1`), y protección `409` en taxonomía y `46` abreviaturas. |
| **R — Responsibility**<br>*(Responsabilidad)* | Garantizar trazabilidad, calidad continua y preservación ante fallos. | Bitácora `AuditLog` inmutable, **`1.491` unitarios + `5/5` PG 18 + `18/18` E2E Playwright WCAG 2.2 AA**, y respaldos diarios cifrados **AES-256-CBC** con retención de `30` días. |
| **E — Ethics**<br>*(Ética y Privacidad)* | Evitar exfiltración y proteger la privacidad de personas y lugares sagrados. | Búsqueda híbrida y `pgvector` **100 % locales** (cero APIs comerciales externas de IA), stripping automático de **EXIF/GPS/IPTC** con `sharp`, bucket R2 privado `<R2_MEDIA_BUCKET>` y política **Zero-Leak**. |

---

## 2. Defensa en Profundidad y Controles Vigentes

### 2.1 Criptografía, Sesiones CAS y Resiliencia
- **Argon2id**: Hashing primario calibrado a memoria acotada (`ARGON2_MEMORY_KIB=19456` en entornos `512 MB RAM`).
- **Ciclo de Sesión Híbrido Atómico (`ADR-0015`)**: `accessToken` JWT (`15m`) en memoria volátil (Zustand) y cookies `HttpOnly`, `SameSite=Lax` (`misak_rt`/`misak_at`) con rotación **CAS** dentro de `$transaction` + ventana idempotente en memoria `RefreshGraceStore` (`15 s`) manteniendo detección de reuso RFC 9700, micro-caché RBAC (`15 s`), coordinación multi-pestaña (`navigator.locks` + `BroadcastChannel`) y bloqueo inmediato de cuentas suspendidas (`403 AUTH_ACCOUNT_SUSPENDED`).

### 2.2 Seguridad de Borde (`edgeProxyGuard`), Control Público (`publicAccessGuard`) y Anti-SSRF
- **Validación de Borde (`ADR-0013`)**: `TRUST_PROXY_HOPS` acotado, verificación en tiempo constante (`crypto.timingSafeEqual`) de `X-Misak-Edge-Secret` en `/api/*`, `/auth/*` y `/health/ready` (`403 EDGE_PROXY_REQUIRED`, eximiendo `GET /health`), y validación de `X-Misak-Client-IP` vía `node:net` `isIP()`.
- **Control de Acceso Público (`v0.7.1`)**: `publicAccessGuard` protege `/api/dictionary/*` y `/api/media/*` devolviendo `503 PUBLIC_ACCESS_RESTRICTED` (`Cache-Control: no-store`, `Retry-After: 3600`) cuando `PUBLIC_ACCESS_ENABLED=false`, permitiendo vistas previas editoriales sin caché (`X-Misak-Preview: 1`, `private, no-store`).
- **Anti-SSRF en Streaming R2 (`ADR-0015`)**: `functions/api/media/[uuid]/stream.ts` valida estrictamente la cabecera `Location` (`https:`, sin usuario/contraseña/puerto, dominio `.r2.cloudflarestorage.com` o allowlist explícita), sin reenviar cookies ni secretos de borde hacia almacenamiento y manteniendo `404` homogéneo en borradores.

### 2.3 Integridad Multimedia, CSP y Endurecimiento de Infraestructura
- **Saneamiento Binario**: Inspección de *Magic Bytes*, bloqueo estricto de `image/svg+xml` en cargas DAM, `sharp` con `limitInputPixels: 40_000_000` y stripping EXIF/GPS/IPTC, más almacenamiento privado en `<R2_MEDIA_BUCKET>` o `storage/media/` fuera del árbol web público.
- **CSP y Cabeceras HTTP**: `font-src 'self'` soportando `Andika` autoalojada, `object-src 'none'`, `frame-ancestors 'self'`, `X-Content-Type-Options: nosniff`, `Cache-Control: no-store` en `/auth/*`, `/api/admin/*` y `/api/public/status`, y contenedores Docker con `read_only: true`, usuario no-root y `cap_drop: ALL`.
- **Respaldos Cifrados AES-256**: `pg_dump --format=custom` sobre `postgres:18-alpine` cifrado con `AES-256-CBC` (`PBKDF2`, `600.000` iteraciones) + `.sha256` en `<R2_MEDIA_BUCKET>/backups/db/` con expiración a `30` días.
