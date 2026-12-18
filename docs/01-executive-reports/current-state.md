# Estado Ejecutivo del Proyecto — `v0.9.0` 📌

**Proyecto**: `Wamtɵrmarɵpik — Diccionario Misak` *(Título público: `Wamtɵrmarɵpik – Diccionario`)*  
**Fecha de Corte**: 2026-12-13  
**Versión Consolidada**: `v0.9.0` (`Spec 001` – `Spec 023` + hotfix `v0.7.1`, `19` migraciones Prisma `0001..0019` con `0` migraciones nuevas, `16` ADRs)  
**Estado Operativo**: Plataforma funcional de extremo a extremo en desarrollo local (Docker) y entorno cloud `` `$0 USD` `` (`Cloudflare Pages + Pages Functions BFF` → `Render Docker` → `Neon PostgreSQL 18 + pgvector` + `Cloudflare R2` privado `<R2_MEDIA_BUCKET>`), con **`6` campos semánticos reales (`C1`–`C6`)**, **Espiral de Cosmovisión Misak polar `C¹`**, tipografía autoalojada **`Andika` WOFF2-only** con **formato inline seguro (`Spec 022`)**, **defensa en profundidad en `7` capas + escaneo ClamAV asíncrono en CI (`Spec 023`)**, búsqueda híbrida multinivel, panel editorial RBAC resiliente, interruptor `PUBLIC_ACCESS_ENABLED` y entrega multimedia mismo origen `200`/`206` con validación anti-SSRF.

---

## 1. Resumen Ejecutivo

**`Wamtɵrmarɵpik — Diccionario Misak`** consolida en **`v0.9.0`** dos entregas orientadas a la calidad tipográfica editorial y al endurecimiento integral de seguridad a costo operativo `` `$0 USD` ``, alcanzando **23 especificaciones SDD (`Spec 001`–`Spec 023`)** y **16 ADRs (`ADR-0001`..`ADR-0016`)**.

👉 Explora el registro visual de la plataforma en la **[Galería Visual de Evidencias (`v0.9.0`)](visual-evidence-gallery.md)**, la arquitectura de despliegue en **[Arquitectura de Despliegue y Operación (`$0 USD`)](../03-architecture/deployment-and-operations.md)** y la política defensiva en **[`SECURITY.md`](../../SECURITY.md)**.

---

## 2. Hitos Consolidados hasta `v0.9.0`

### 1️⃣ Gobernanza SDD y Puertas de Calidad (`Spec 001`, `ADR-0001`, `ADR-0002`)
- Contratos formales **EARS + Gherkin**, trazabilidad por commits y validación continua sobre **`518` archivos** con **Biome `2.4.6`** (`0` errores) y **TypeScript `5.9.3`** (`0` errores).

### 2️⃣ Seguridad Institucional, Sesiones Resilientes y RBAC (`Spec 002`, `Spec 008`, `Spec 013`, `Spec 020`, `ADR-0004`, `ADR-0009`, `ADR-0015`)
- Hashing **Argon2id** calibrado para `512 MB RAM` (`ARGON2_MEMORY_KIB=19456`), JWT `15m` en memoria y cookies `HttpOnly` (`misak_rt`/`misak_at`) con rotación atómica **CAS** dentro de `$transaction` + ventana idempotente en memoria `RefreshGraceStore` (`15 s`) preservando detección de reuso RFC 9700.
- Fuente única de rutas (`ADMIN_ROUTE_POLICIES`), códigos tipados `409 Conflict`, bloqueo en tiempo real de cuentas suspendidas (`403 AUTH_ACCOUNT_SUSPENDED`), coordinación multi-pestaña (`navigator.locks` + `BroadcastChannel`), micro-caché RBAC de `15 s` y preservación de formularios abiertos ante fallos transitorios de red o *cold starts*.

### 3️⃣ Taxonomía Semántica `v1` (`C1`–`C6`) y Home Slots Dinámicos (`Spec 003`, `Spec 004`, `Spec 019`, `ADR-0014`)
- **`76` nodos recursivos**: **`6` Campos Semánticos activos** (*Ya*, *Ya tul*, *Tra tul*, *Kau ushamera*, *Tusrmera* con `143` términos directos sin subcampos, y *Namui nu pirɵ* con `9` subcampos `C6.S1..C6.S9` y `175` términos), **`27` subcampos** y **`43` microcampos** (`34` de primer nivel + `9` subniveles).
- **`6` *Home Slots* activos 1:1** extensibles dinámicamente a `N` campos futuros (`Namui nu isuik` y `Srɵ wammera` quedan diferidos hasta contar con corpus lingüístico).

### 4️⃣ Corpus Léxico `Sentido + Formas`, Ingesta No Destructiva y `46` Abreviaturas (`Spec 005`, `Spec 012`, `Spec 019`, `ADR-0003`, `ADR-0014`)
- **`1.671` sentidos léxicos activos** y **`1.789` formas Namtrik** reconciliadas *in-place* preservando `medios_culturales.forma_id`, con extractor OOXML seguro (`.xlsm` sin ejecutar macros VBA), normalización Unicode UTS #39 y preservación estable de códigos de negocio.
- **`1.960` equivalencias bilingües** en Neon (`2.055` en desarrollo local) y **`46` abreviaturas gramaticales oficiales** (migraciones `0015` y `0019`) renderizadas en cursiva lexicográfica accesible.

### 5️⃣ Pipeline WebP, Portada Administrable (`/admin/portada`) y Streaming Mismo Origen (`Spec 007`, `Spec 014`, `Spec 017`, `Spec 018`, `Spec 020`, `v0.7.1`)
- Consola `/admin/portada` para slides Hero (`HeroSlide` con unicidad activa `uq_hero_slides_medio_active`) y curación bidireccional Taxonomía ↔ Hero (`TaxonomiaMedio`).
- Entrega multimedia mismo origen `200`/`206` en `functions/api/media/[uuid]/stream.ts` con validación anti-SSRF hacia `<R2_MEDIA_BUCKET>` (R2 privado, `0` egress), caché `ETag`/`304`, Workbox filtrado exclusivamente a `request.destination === 'image'` y `statuses: [200]`, y **Lightbox `<dialog>` nativo en *top-layer*** (`createPortal` + `showModal()`, compatible con `content-visibility: auto`).

### 6️⃣ Arquitectura Cloud `` `$0 USD` `` y Control de Acceso Público (`Spec 018`, `Spec 020`, `v0.7.1`, `ADR-0013`)
- **Cloudflare Pages + Pages Functions BFF** (`https://<PUBLIC_DOMAIN>`) → **Render Docker** (`<BACKEND_SERVICE>` en `https://<BACKEND_ORIGIN>`) → **Neon PostgreSQL 18** (`pgvector`) + **Cloudflare R2** (`<R2_MEDIA_BUCKET>`).
- Guardia de borde `edgeProxyGuard` (`X-Misak-Edge-Secret` + `X-Misak-Client-IP`), monitor *keep-warm* (`GET https://<BACKEND_ORIGIN>/health` cada `10 min`, `744 h/mes <= 750 h/mes`, liveness puro sin consultar PostgreSQL ni despertar Neon) y respaldos diarios cifrados **AES-256-CBC** con retención de `30` días.
- Interruptor **`PUBLIC_ACCESS_ENABLED`** desde `/admin/ajustes` (`publicAccessGuard`): devuelve `503 PUBLIC_ACCESS_RESTRICTED` + `Cache-Control: no-store` + `Retry-After: 3600` al público anónimo y habilita vista previa editorial (`X-Misak-Preview: 1`, `private, no-store`) para sesiones editoriales activas.

### 7️⃣ Tipografía `Andika`, Espiral Polar `C¹` y Escudo Oficial (`Spec 021`, `ADR-0016`)
- **`Andika`** autoalojada WOFF2-only (`8` `.woff2`, `408.08 KiB` precache, `0` `.woff`, CSP `font-src 'self'`), `<ScientificName />` en `<i lang="la">`, título unificado **`Wamtɵrmarɵpik – Diccionario`** y retiro de paginadores Hero conservando `3` controles + anuncio accesible.
- **Espiral de Cosmovisión Misak polar `C¹` Hermite** (`Ya → Ya tul → Tra tul → Kau ushamera → Tusrmera → Namui nu pirɵ`, `0.0 px` de desvío nodal) y regeneración completa del **Escudo oficial** sin recorte (`18 %` zona segura `maskable`).

### 8️⃣ Formato Inline Seguro, `TermRow` Móvil, Micro-Barra `/admin` y OOXML `.xlsm` (`Spec 022`)
- **Motor dual `<NamtrikInlineText language="namtrik" | "spanish" />`** (`namtrikInlineTokenizer.ts`): soporta `**negrita**` (`font-bold` `700`), `_cursiva_` y `**_negrita+cursiva_**` con **`0` `dangerouslySetInnerHTML`**, **`0` dependencias WYSIWYG** y **`0 B` extra en fuentes** sobre los `8` `.woff2` de `Andika` + `Noto Sans`, aplicando `stripInlineFormatting` en atributos accesibles (`aria-label`, `alt`, `AudioPlayButton.lema`).
- **Refinamiento móvil en `TermRow.tsx`**: glosa castellana en `text-base sm:text-lg font-semibold` preservando proporción **`Namtrik / Castellano >= 1.25×`** y divisor horizontal en `1` columna móvil anulado en escritorio, con cobertura `<NamtrikInlineText language="namtrik" />` en `TermRow`, `FieldHero`, `SubfieldCard`, `MicrofieldCard`, `MicrofieldSubnivel`, `CamposIndex` y `CulturalMediaLightbox`.
- **Micro-barra editorial accesible en `/admin`**: `CampoNamtrik` (`none | italic | full`, `role="toolbar"`, tap targets `>= 44px`, atajos `Ctrl/Cmd+B`/`I`, preservación de foco táctil y vista previa `aria-live`).
- **Búsqueda PostgreSQL 18 (`0` migraciones SQL) y OOXML `C7`+**: `PalabraRepository.ts` y `ListSentidosAdminUseCase.ts` limpian `**`/`_` en `=`, `LIKE` y `~` sobre `espanol_glosa` manteniendo intactos `@@` (`tsvector`) y `similarity(...)` (`pg_trgm`) para preservar índices GIN; `ooxmlWorkbookReader.ts` y `lexiconParser.ts` extraen runs `<b/>`/`<i/>` desde `.xlsm` para futuros campos (`C7`+) sin contaminar `nombreCientifico` ni lemas.

### 9️⃣ Seguridad en `7` Capas, Antimalware R2 en CI y Endurecimiento HTTP/OOXML (`Spec 023`)
- **Defensa en profundidad en `7` capas ([`SECURITY.md`](../../SECURITY.md))**: (1) RBAC/rate-limit/`edgeProxyGuard`/`publicAccessGuard`; (2) límites por formato (`10 MiB` audio/imagen, `25 MiB` documentos, hasta `100 MiB` video) y cotas anti-*ZIP bomb* + bloqueo de *path traversal* en `ooxmlWorkbookReader.ts`; (3) validación *magic bytes* (`detectDangerousSignature` + MPEG **Layer III** de `4` bytes cerrando bypass BOM UTF-16LE `0xFF 0xFE`, retiro `'svg'`/`'bin'`); (4) CDR WebP `sharp` sin EXIF/GPS; (5) cuarentena editorial inicial `borrador` → `404` público; (6) frontera HTTP `X-Content-Type-Options: nosniff`, allowlist cerrada de `10` MIMEs, rechazo fail-closed `415 INVALID_MEDIA_CONTENT_TYPE` y `Content-Disposition` saneado; (7) **escaneo antimalware asíncrono diario en CI** (`.github/workflows/scan-media-r2.yml`, `` `$0 USD` ``) usando el contenedor oficial **`clamav/clamav:stable`** (no síncrono dentro del backend de `512 MB RAM`) con modo `eicar-dry-run` (sin literal en Git), cuarentena forense `quarantine/<TS>/` + `.forensic.json` previa verificación `head-object`, ciclo de vida sugerido de `90` días y **`0` escrituras en Neon**.

---

## 3. Resumen de Métricas Técnicas Verificadas (`v0.9.0`)

| Dimensión | Métrica Verificada en `v0.9.0` |
| :--- | :--- |
| **Suite Unitaria Frontend (`apps/web-client`)** | **`815` tests pasando** en **`111` archivos** (`100% PASS`) |
| **Suite Unitaria Backend (`apps/backend-service`)** | **`724` tests pasando** en **`94` archivos** (`100% PASS`) |
| **Total Pruebas Unitarias/API (Vitest 4.1)** | **`1.539` tests pasando** en **`205` suites** (`100% PASS`) |
| **Integración PostgreSQL 18 Real** | **`14/14` pruebas (`searchRankingMisak`, incl. formato inline `Spec 022`)** contra `pgvector/pgvector:pg18` (`0001`–`0019`, `0` migraciones nuevas) |
| **E2E Playwright + `@axe-core/playwright`** | **`18/18` pruebas (`100% PASS`)** (`Slow 3G`, Espiral multi-viewport, `Andika` + formato inline, Lightbox, `PUBLIC_ACCESS_ENABLED`, audio `206` móvil, **WCAG 2.2 AA `0` violaciones críticas/serias**) |
| **Bundle Inicial y Tipografía** | `index-*.js` = **`81.28 kB`** (`83.23 kB` SI / `24.40 kB` gzip, **`-65.66 %`** vs `236.67 kB`) · **`8/8` `.woff2` `Andika`** (`0` `.woff`, **`0 B` extra** en `Spec 022`) |
| **Calidad Estática y Runtime** | Node.js `24.15.0` LTS · pnpm `10.20.0` · TypeScript `5.9.3` (`0` errores) · Biome `2.4.6` (**`518` archivos / `0` errores**) |
| **Corpus Persistido (`v1`)** | `76` nodos (`6` campos `C1..C6`, `27` subcampos, `43` microcampos) · `6` Home Slots · `1.671` sentidos · `1.789` formas · `1.960` equivalencias Neon (`2.055` local) · `46` abreviaturas |
