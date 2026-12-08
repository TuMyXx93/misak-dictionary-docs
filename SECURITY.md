# Política de Seguridad y Salvaguarda Patrimonial 🛡️

La seguridad informática, la integridad editorial y la soberanía sobre el patrimonio lingüístico en **`Wamtɵrmarɵpik — Diccionario Misak`** constituyen una prioridad institucional de primer orden.

---

## 📋 Versiones Soportadas

| Versión | Estado de Soporte |
| :--- | :---: |
| **`v0.8.x`** (`v0.8.0`) | ✅ Soportada activamente |
| `< v0.8.0` | ❌ Obsoleta (superada por `Spec 001`–`Spec 021`) |

---

## 🔒 Reporte Responsable de Vulnerabilidades

Si identificas un posible riesgo de seguridad en la plataforma o en cualquiera de sus recursos asociados:

1. **NO abras un Issue público en GitHub** ni publiques detalles técnicos sensibles en canales abiertos.
2. Envía un reporte confidencial por correo electrónico a los canales institucionales:
   - `lingumisak@gmail.com`
   - `cabildoguambia@yahoo.es`
3. Incluye en tu comunicación:
   - Descripción clara del hallazgo y su impacto potencial.
   - Pasos reproducibles de forma ética y responsable.
   - Ámbito afectado (interfaz pública, flujo multimedia, panel editorial, etc.).

### Compromiso de Respuesta
- Acusaremos recibo de tu reporte en un plazo estimado de **24 a 48 horas hábiles**.
- Evaluaremos el hallazgo bajo nuestras puertas de seguridad (`version-gate` / `merge-gate`) y coordinaremos la remediación antes de cualquier divulgación.

---

## 🛡️ Pilares de Nuestra Postura de Seguridad (`ADR-0004`, `ADR-0005`, `ADR-0007`–`ADR-0016`)

1. **Criptografía y Sesión Híbrida Resiliente**:
   - Hashing de contraseñas con **Argon2id** bajo parámetros OWASP (calibrados a memoria acotada en entornos de `512 MB RAM`).
   - Tokens de acceso JWT (`15m`) mantenidos exclusivamente en memoria volátil (mitigación de exfiltración por XSS) y cookies `HttpOnly`, `SameSite=Lax` (`misak_rt` / `misak_at`) con rotación atómica CAS dentro de `$transaction` y ventana idempotente `RefreshGraceStore` (`15 s`) preservando la detección de reuso RFC 9700.
   - Protección contra fuerza bruta por `IP + identificador`, bloqueo temporal automático ante intentos fallidos, cambio forzoso de contraseñas temporales y bloqueo en tiempo real de cuentas suspendidas (`403 AUTH_ACCOUNT_SUSPENDED`).
2. **Protección de Borde y Acceso Público Gobernable (`edgeProxyGuard` + `publicAccessGuard`)**:
   - Configuración estricta de `TRUST_PROXY_HOPS` numérico y validación en tiempo constante (`crypto.timingSafeEqual`) del secreto de borde `X-Misak-Edge-Secret` en `/api/*`, `/auth/*` y `/health/ready` (`403 EDGE_PROXY_REQUIRED`, eximiendo únicamente `GET /health` como liveness puro), junto con validación de `X-Misak-Client-IP` vía `node:net` `isIP()`.
   - Interruptor `PUBLIC_ACCESS_ENABLED` gobernado desde `/admin/ajustes`: cuando se restringe el acceso público, responde `503 PUBLIC_ACCESS_RESTRICTED` con `Cache-Control: no-store` y `Retry-After: 3600` al público anónimo, mientras habilita vista previa editorial (`X-Misak-Preview: 1`, `Cache-Control: private, no-store`) únicamente a sesiones editoriales válidas (excluida de caché Edge y Workbox).
3. **Integridad Binaria Multimedia y Anti-SSRF en Streaming R2**:
   - Verificación estricta de firmas binarias reales (*Magic Bytes*), bloqueo absoluto de `image/svg+xml` en cargas del DAM y saneamiento con `sharp` (`limitInputPixels: 40_000_000`, auto-rotación y eliminación completa de metadatos EXIF/GPS/IPTC).
   - Almacenamiento privado en `<R2_MEDIA_BUCKET>` (acceso público deshabilitado en producción/staging) o en `storage/media/` fuera del árbol web público; aislamiento de borradores con respuesta `404` homogénea en `/api/media/:uuid/stream`.
   - Entrega multimedia mismo origen en Pages Function (`functions/api/media/[uuid]/stream.ts`) con validación **anti-SSRF** sobre `Location` (solo `https:`, sin credenciales embebidas ni puerto personalizado, restringido al sufijo `.r2.cloudflarestorage.com` o allowlist explícita, reenviando únicamente `Range`/`If-Range`/`If-None-Match` y nunca cookies ni secretos de borde).
4. **Política de Seguridad de Contenidos (CSP) y Tipografía Local**:
   - Cabeceras endurecidas (`Content-Security-Policy` con **`font-src 'self'`** soportando la tipografía **`Andika`** autoalojada WOFF2-only, `object-src 'none'`, `frame-ancestors 'self'`, `X-Content-Type-Options: nosniff`, `Permissions-Policy` restrictiva) y `Cache-Control: no-store` en `/auth/*`, `/api/admin/*` y `/api/public/status`.
5. **Gobernanza RBAC, Respaldos Cifrados AES-256 y Política Zero-Leak**:
   - Separación de funciones entre edición (`content_admin`) y ratificación cultural (`cultural_reviewer`) sobre 6 roles RBAC, bitácora de auditoría inmutable (`AuditLog`) y protección `409 Conflict` contra borrado de nodos o abreviaturas en uso.
   - Respaldos diarios automatizados de PostgreSQL 18 (`postgres:18-alpine`, `pg_dump --format=custom`) cifrados con **AES-256-CBC** (`PBKDF2`, `600.000` iteraciones) y verificación `.sha256` hacia `<R2_MEDIA_BUCKET>/backups/db/` con expiración a `30` días.
   - Cero envío del corpus Namtrik a APIs externas comerciales de IA (**Principios CARE**) y política estricta **Zero-Leak** en toda la documentación pública.
