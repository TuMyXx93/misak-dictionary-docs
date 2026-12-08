# ADR-0015: Resiliencia de Sesiones Admin, Streaming Edge Mismo Origen (`$0 USD`) y Suite E2E 📝

- **Fecha**: 2026-12-06
- **Estado**: Aceptada
- **Hito Asociado**: `Spec 020` (y evolución `v0.7.1`) · Relacionada con [`ADR-0004`](ADR-0004-editorial-governance-and-role-separation.md), [`ADR-0005`](ADR-0005-cultural-media-streaming-and-integrity.md), [`ADR-0009`](ADR-0009-rbac-hardening-and-editorial-state-machine.md), [`ADR-0010`](ADR-0010-dam-ecosystem-rfc9110-streaming-and-quota-isolation.md), [`ADR-0012`](ADR-0012-webp-image-pipeline-hero-taxonomy-media-and-cloud-storage.md), [`ADR-0013`](ADR-0013-cloudflare-r2-edge-proxy-and-zero-cost-staging.md)

---

## 📌 Contexto
Durante pruebas grupales con conectividad inestable y varios editores compartiendo red NAT/Wi-Fi, surgieron tres cuellos de botella operativos:
1. **Pérdida abrupta de sesiones `/admin`**: La rotación del *refresh token* ejecutaba revocación y creación fuera de transacción sin tolerar respuestas HTTP perdidas ni coordinar múltiples pestañas, el cliente cerraba sesión ante errores transitorios `502`/`503`/`504`, el pool PG carecía de `keepAlive` tras *scale-to-zero* y `/auth/me` compartía cuota `'global'` por IP.
2. **Carga lenta de imágenes públicas**: Las respuestas `302` (`max-age=240`) hacia URLs prefirmadas rotativas invalidaban la caché cada `4` minutos y ejecutaban múltiples joins SQL por miniatura.
3. **Falta de cobertura automatizada en red lenta y accesibilidad**: Se requería verificación Playwright bajo perfil `Slow 3G` y auditoría `axe-core` **WCAG 2.2 AA** manteniendo **`$0 USD`**, `0` cambios en `data/` y `0` migraciones SQL nuevas.

## 💡 Decisión
1. **Rotación Atómica CAS + `RefreshGraceStore` (`15 s`) y Mapeo `503`**:
   - `ISessionRepository.rotateSession()` ejecuta CAS atómico (`WHERE revoked_at IS NULL`) dentro de `$transaction`, combinado con `RefreshGraceStore` en memoria (deduplicación *in-flight* + ventana idempotente de `15 s` acotada a `512` entradas con purga inmediata por `familyId`/`userId` en logout, cambio de clave y suspensión, manteniendo detección de reuso RFC 9700).
   - `PrismaPg` incorpora `keepAlive: true` y hooks de error; errores transitorios de pool/BD se mapean uniformemente a `503 SERVICE_UNAVAILABLE`; `/auth/me`, `/auth/logout` y `/auth/change-password` salen del bucket `'global'` hacia llave por actor, y se añade micro-caché RBAC de `15 s`.
2. **Cliente `/admin` No Destructivo y Proxy Edge Tolerante a *Cold Starts***:
   - Coordinación cross-tab con `navigator.locks` + `BroadcastChannel`, refresh proactivo (~`12 min`), conservación de formularios abiertos ante fallos transitorios y cierre de sesión únicamente ante `401` definitivo o `403` de bloqueo.
   - `functions/_shared/proxy.ts` usa `AbortSignal.timeout(28_000)` y reintentos acotados únicamente en `GET`/`HEAD` idempotentes.
3. **Streaming Público Mismo Origen (`200`/`206`) Anti-SSRF y Workbox `image`-Only**:
   - `functions/api/media/[uuid]/stream.ts` entrega `200`/`206` en el mismo origen validando anti-SSRF en `Location` (solo `https:`, sin credenciales ni puertos personalizados, sufijo `.r2.cloudflarestorage.com` o allowlist explícita, sin reenviar cookies ni secretos de borde), usando `caches.default` exclusivamente para `GET` `200` `image/*` sin `Range`, `download=1` ni `X-Misak-Preview: 1`.
   - Workbox filtra `runtimeCaching` estrictamente a `request.destination === 'image'` y `statuses: [200]`; el backend reduce lecturas mediante `findByUuidForStream()`, `RatifiedMediaMetaCache` (`60 s`) y proyección pública sin `objectKey`.
   - *(Evolución `v0.7.1`)*: `CulturalMediaLightbox` migra a `<dialog>` nativo *top-layer* (`createPortal` + `showModal()`) compatible con `content-visibility: auto`, y `publicAccessGuard` gobierna `PUBLIC_ACCESS_ENABLED` (`503 PUBLIC_ACCESS_RESTRICTED` + vista previa editorial sin caché `X-Misak-Preview: 1`).
4. **Suite E2E Playwright (`Slow 3G`) + `axe-core` WCAG 2.2 AA**:
   - Verificación local contra PostgreSQL 18 (`localDbGuard.ts` *fail-closed* anti-Neon) y workflow CI en PRs hacia `main`.

## ⚖️ Consecuencias
- **Positivas**: Costo fijo `$0 USD`, cero migraciones SQL adicionales, fin de expulsiones falsas en `/admin`, caché estable de imágenes públicas sin exponer borradores ni habilitar SSRF, y cobertura E2E + WCAG 2.2 AA verificable (`18/18` PASS).
- **Compromisos**: Las cachés en memoria (`RefreshGraceStore`, micro-caché RBAC y metadatos de medios) asumen topología de instancia única en `<BACKEND_SERVICE>`; una eventual escala horizontal requeriría caché compartida externa.
