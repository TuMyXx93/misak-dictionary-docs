# Estado Ejecutivo del Proyecto — `v0.8.0` 📌

**Proyecto**: `Wamtɵrmarɵpik — Diccionario Misak` *(Título público: `Wamtɵrmarɵpik – Diccionario`)*  
**Fecha de Corte**: 2026-12-08  
**Versión Consolidada**: `v0.8.0` (`Spec 001` – `Spec 021` + hotfix `v0.7.1`, `19` migraciones Prisma `0001..0019`, `16` ADRs)  
**Estado Operativo**: Plataforma funcional de extremo a extremo en desarrollo local (Docker) y entorno cloud `` `$0 USD` `` (`Cloudflare Pages + Pages Functions BFF` → `Render Docker` → `Neon PostgreSQL 18 + pgvector` + `Cloudflare R2` privado `<R2_MEDIA_BUCKET>`), con **`6` campos semánticos reales (`C1`–`C6`)**, **Espiral de Cosmovisión Misak polar `C¹`**, tipografía autoalojada **`Andika` WOFF2-only**, búsqueda híbrida multinivel, panel editorial RBAC resiliente, interruptor gobernable `PUBLIC_ACCESS_ENABLED` y entrega multimedia mismo origen `200`/`206` con validación anti-SSRF.

---

## 1. Resumen Ejecutivo

**`Wamtɵrmarɵpik — Diccionario Misak`** ha evolucionado desde su consolidación inicial hacia una **plataforma lexicográfica bilingüe (`Namtrik – Castellano`) lista para evaluación comunitaria en la nube a costo operativo `` `$0 USD` ``**, gobernada por **21 especificaciones SDD** (`Spec 001`–`Spec 021`), **16 ADRs** (`ADR-0001`..`ADR-0016`) y el corpus ratificable del **Equipo Lingüístico Misak**.

👉 Explora el registro visual de la plataforma en operación en la **[Galería Visual de Evidencias (`v0.8.0`)](visual-evidence-gallery.md)** y la topología cloud sanitizada en **[Arquitectura de Despliegue y Operación (`$0 USD`)](../03-architecture/deployment-and-operations.md)**.

---

## 2. Hitos Consolidados hasta `v0.8.0`

### 1️⃣ Gobernanza SDD y Puertas de Calidad (`Spec 001`, `ADR-0001`, `ADR-0002`)
- Contratos formales **EARS + Gherkin**, trazabilidad por commits y validación continua sobre `515` archivos con **Biome `2.4.6`** (`0` errores) y **TypeScript `5.9.3`** (`0` errores).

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
- Validación de *magic bytes*, bloqueo estricto de `image/svg+xml` en cargas DAM, stripping completo EXIF/GPS/IPTC con `sharp` y generación de `4` variantes WebP (`thumb_320`, `card_640`, `medium_1024`, `hero_1600`).
- Consola `/admin/portada` para slides Hero (`HeroSlide` con unicidad activa `uq_hero_slides_medio_active`) y curación bidireccional Taxonomía ↔ Hero (`TaxonomiaMedio`).
- Entrega multimedia mismo origen `200`/`206` en `functions/api/media/[uuid]/stream.ts` con validación anti-SSRF hacia `<R2_MEDIA_BUCKET>` (R2 privado, `0` egress), caché `ETag`/`304`, Workbox filtrado exclusivamente a `request.destination === 'image'` y `statuses: [200]`, y **Lightbox `<dialog>` nativo en *top-layer*** (`createPortal` + `showModal()`, compatible con `content-visibility: auto`).

### 6️⃣ Arquitectura Cloud `` `$0 USD` `` y Control de Acceso Público (`Spec 018`, `Spec 020`, `v0.7.1`, `ADR-0013`)
- **Cloudflare Pages + Pages Functions BFF** (`https://<PUBLIC_DOMAIN>`) → **Render Docker** (`<BACKEND_SERVICE>` en `https://<BACKEND_ORIGIN>`) → **Neon PostgreSQL 18** (`pgvector`) + **Cloudflare R2** (`<R2_MEDIA_BUCKET>`).
- Guardia de borde `edgeProxyGuard` (`X-Misak-Edge-Secret` + `X-Misak-Client-IP`), monitor *keep-warm* (`GET /health` cada `10 min`, `744 h/mes <= 750 h/mes` sin despertar Neon) y respaldos diarios cifrados **AES-256-CBC** con retención de `30` días.
- Interruptor **`PUBLIC_ACCESS_ENABLED`** desde `/admin/ajustes` (`publicAccessGuard`): devuelve `503 PUBLIC_ACCESS_RESTRICTED` + `Cache-Control: no-store` + `Retry-After: 3600` al público anónimo y habilita vista previa editorial (`X-Misak-Preview: 1`, `private, no-store`) para sesiones editoriales activas.

### 7️⃣ Tipografía `Andika`, Cursivas Lexicográficas, Espiral Polar `C¹` y Escudo Oficial (`Spec 021`, `ADR-0016`)
- Migración de `Spline Sans` (`ADR-0006`, sustituido) a **`Andika`** autoalojada WOFF2-only (`8` `.woff2`, `408.08 KiB` precache, `0` `.woff`, CSP `font-src 'self'`) con jerarquía móvil `Namtrik > Castellano`.
- `<NamtrikInlineText />` (`_texto_` cultural vs neutro, exclusión de `Guambía`), `<ScientificName />` en `<i lang="la">`, título unificado **`Wamtɵrmarɵpik – Diccionario`** y retiro de paginadores Hero conservando `3` controles + anuncio accesible.
- **Espiral de Cosmovisión Misak polar `C¹` Hermite** (`Ya → Ya tul → Tra tul → Kau ushamera → Tusrmera → Namui nu pirɵ`, `0.0 px` de desvío nodal) y regeneración completa del **Escudo oficial** sin recorte (`18 %` zona segura `maskable`).

---

## 3. Resumen de Métricas Técnicas Verificadas (`v0.8.0`)

| Dimensión | Métrica Verificada en `v0.8.0` |
| :--- | :--- |
| **Suite Unitaria Frontend (`apps/web-client`)** | **`790` tests pasando** en **`110` archivos** (`100% PASS`) |
| **Suite Unitaria Backend (`apps/backend-service`)** | **`701` tests pasando** en **`93` archivos** (`100% PASS`) |
| **Total Pruebas Unitarias (Vitest 4.1)** | **`1.491` tests pasando** en **`203` suites** (`100% PASS`) |
| **Integración PostgreSQL 18 Real** | **`5/5` suites (`32` tests)** contra `pgvector/pgvector:pg18`, migraciones `0001`–`0019` (`100% PASS`) |
| **E2E Playwright + `@axe-core/playwright`** | **`18/18` pruebas (`100% PASS`)** (`Slow 3G`, Espiral multi-viewport `10/10`, `Andika`, Lightbox, `PUBLIC_ACCESS_ENABLED`, audio `206` móvil, **WCAG 2.2 AA `0` violaciones críticas/serias**) |
| **Bundle Inicial y Tipografía** | `index-*.js` = **`81.30 kB`** (`24.41 kB` gzip, **`-65.65 %`** vs `236.67 kB`) · **`8/8` `.woff2` `Andika`** (`0` `.woff`) |
| **Calidad Estática y Runtime** | Node.js `24.15.0` LTS · pnpm `10.20.0` · TypeScript `5.9.3` (`0` errores) · Biome `2.4.6` (**`515` archivos / `0` errores**) |
| **Corpus Persistido (`v1`)** | `76` nodos (`6` campos `C1..C6`, `27` subcampos, `43` microcampos) · `6` Home Slots · `1.671` sentidos · `1.789` formas · `1.960` equivalencias Neon (`2.055` local) · `46` abreviaturas |
