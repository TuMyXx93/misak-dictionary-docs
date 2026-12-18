# Bitácora Ejecutiva de Hitos SDD (`Spec 001` – `Spec 023`) 🏛️

El desarrollo de **`Wamtɵrmarɵpik — Diccionario Misak`** se rige por la metodología **Spec-Driven Development (SDD)**: ninguna funcionalidad se codifica sin antes contar con una especificación formal aprobada (requisitos en notación **EARS** + criterios de aceptación **Gherkin**), un plan técnico respaldado por **ADRs** y una lista de tareas verificables.

A continuación se presenta el registro ejecutivo completo de las **23 especificaciones y entregas consolidadas** hasta **`v0.9.0`**:

---

## Mapa General de Especificaciones Completadas (`Spec 001` – `Spec 023`)

| Spec / Hito | Nombre del Hito | Dominio Principal | ADR Vinculado | Estado |
| :---: | :--- | :--- | :---: | :---: |
| **`Spec 001`** | Campos Semánticos Responsivos y Fundación SDD | Frontend UX / Gobernanza | `ADR-0001`, `ADR-0002` | ✅ Completada |
| **`Spec 002`** | Autenticación Segura y Control de Acceso Basado en Roles (RBAC) | Seguridad / Backend | `ADR-0004` | ✅ Completada |
| **`Spec 003`** | Integración Vertical de Vistas Semánticas sobre API Viva | Full-Stack | — | ✅ Completada |
| **`Spec 004`** | Diseño de Esquema de Contenido y Taxonomía Recursiva `v1` | Base de Datos / Dominio | `ADR-0003` | ✅ Completada |
| **`Spec 005`** | Modelo Léxico Canónico «Sentido + Formas» e Ingesta del Corpus | Dominio Lingüístico | `ADR-0003` | ✅ Completada |
| **`Spec 006`** | Panel Administrativo y Gobierno Editorial del Léxico | Full-Stack / Gobernanza | `ADR-0004` | ✅ Completada |
| **`Spec 007`** | Medios Culturales Escalonados, Validación Binaria y Streaming | Multimedia / PWA | `ADR-0005` | ✅ Completada |
| **`Spec 008`** | Gobierno de Usuarios, Sesiones Híbridas y Flujo de Claves | Seguridad / Admin UI | `ADR-0004` | ✅ Completada |
| **`Spec 009`** | Rediseño UX de Portada, Navegación Condicional y Búsqueda Vectorizada | Frontend UX / Búsqueda | `ADR-0008` | ✅ Completada |
| **`Spec 010`** | Estandarización Tipográfica inicial y Marca `Wamtɵrmarɵpik` | Identidad Visual / UI | `ADR-0006` *(sust. `ADR-0016`)* | ✅ Completada |
| **`Spec 011`** | Auditoría, Saneamiento de Deuda Técnica y Alineación Docker | Arquitectura / DevSecOps | `ADR-0007` | ✅ Completada |
| **`Spec 012`** | Matriz de Equivalencias Bilingüe, Búsqueda Híbrida Multinivel (`v0.3.0`), Deep Linking y Abreviaturas | Motor Semántico / Admin | `ADR-0008` | ✅ Completada |
| **`Spec 013`** | Endurecimiento RBAC, Política Única de Rutas (`ADMIN_ROUTE_POLICIES`) y Máquina Editorial `409` | Seguridad / Gobernanza | `ADR-0009` | ✅ Completada |
| **`Spec 014`** | Ecosistema Bidireccional DAM, Streaming RFC 9110 (`ETag`/`304`/`If-Range`) y Aislamiento de Cuotas | Multimedia / Backend / UX | `ADR-0010` | ✅ Completada |
| **`Spec 015`** | Navegación Pública Fluida en Documento Raíz (`<ScrollRestoration />`), Shell Persistente y Píldora FLIP GPU | Frontend UX / Navegación | `ADR-0011` | ✅ Completada |
| **`Spec 016`** | Endurecimiento del Buscador Global (`resultKey`), Reducción GPU y Ergonomía *Landscape* | Frontend UX / Rendimiento | — | ✅ Completada |
| **`Spec 017`** | Gestión Visual Administrable: Hero Multi-Imagen (`/admin/portada`), Taxonomía DAM y Pipeline `sharp` WebP | Multimedia / Admin / Cloud-Ready | `ADR-0012` | ✅ Completada |
| **`Spec 018`** | Despliegue Cloud `$0 USD` (`Cloudflare Pages + Render Docker + Neon PG 18 + R2`), Proxy BFF y `edgeProxyGuard` | Cloud / DevSecOps / Seguridad | `ADR-0013` | ✅ Completada |
| **`Spec 019`** | Ingesta OOXML Segura (`.xlsm`), Campos `C5`–`C6`, `46` Abreviaturas, SVGs Culturales y `6` Home Slots Dinámicos | Dominio Lingüístico / Datos / UI | `ADR-0014` | ✅ Completada |
| **`Spec 020`** | Resiliencia de Sesiones Admin (`CAS + RefreshGraceStore`), Streaming Mismo Origen `$0 USD` y E2E Playwright `Slow 3G` | Resiliencia / Edge / QA | `ADR-0015` | ✅ Completada |
| **`v0.7.1`** | Hotfix Lightbox `<dialog>` *Top-Layer*, Interruptor `PUBLIC_ACCESS_ENABLED` y Monitor *Keep-Warm* | UX / Gobernanza / Operación | `ADR-0013`, `ADR-0015` | ✅ Completada |
| **`Spec 021`** | Tipografía `Andika` WOFF2-Only, `<NamtrikInlineText />`, `<ScientificName />`, Espiral Polar `C¹` y Escudo Oficial Sin Recorte | Tipografía / Cosmovisión / Identidad | `ADR-0016` | ✅ Completada |
| **`Spec 022`** | Formato Inline Dual (`**negrita**`, `_cursiva_`, `**_combinado_**`), `TermRow` Móvil, Micro-Barra `/admin` y Runs OOXML `<b/>`/`<i/>` | Tipografía / Editorial / Búsqueda | `ADR-0016` *(extiende)* | ✅ Completada |
| **`Spec 023`** | Seguridad en `7` Capas, Escaneo Antimalware ClamAV en CI sobre R2 y Endurecimiento HTTP/Binario/OOXML | Seguridad / Cloud / CI | `ADR-0013`, `ADR-0015` *(extiende)* | ✅ Completada |

---

## Detalle Ejecutivo de Entregables (`Spec 001` – `Spec 023`)

### 🔹 `Spec 001` – `Spec 012 v0.3.0` — Fundación SDD, Corpus `v1` (`C1`–`C4`), Búsqueda Híbrida y Gobierno Editorial
- Constitución del proyecto (`L0`), autenticación Argon2id + RBAC de 6 roles, taxonomía recursiva inicial (`65` nodos `C1`–`C4`), modelo `Sentido + Formas` (`1.351` sentidos iniciales), panel administrativo en chunk diferido, medios culturales con *magic bytes* y `HTTP 206`, tarjetas 3D de símbolos Misak, matriz bilingüe con fusión RRF, modal `<dialog>` (`⌘K`/`/`), lupa flotante `FabAnchor`, *Deep Linking* anti-CLS y catálogo inicial de `41` abreviaturas.

### 🔹 `Spec 013` — Endurecimiento RBAC y Máquina de Estados Editorial (`ADR-0009`)
- Centralización de rutas administrativas en `ADMIN_ROUTE_POLICIES` y validación `canAccessAdminPath` eliminando falsos bloqueos post-login.
- Tipado estricto de `version: number` en mutaciones de ratificación/reversión y desambiguación de `409 Conflict` (`VERSION_CONFLICT`, `SELF_RATIFICATION_FORBIDDEN`, `ALREADY_RATIFIED`, `INVALID_EDITORIAL_STATE`, `BATCH_RATIFICATION_CONFLICT`).
- Alineación de permisos (`dictionary:delete`, `taxonomy:revert`, `settings:manage`) y bloqueo inmediato de cuentas suspendidas (`403 AUTH_ACCOUNT_SUSPENDED`).

### 🔹 `Spec 014` — Ecosistema Bidireccional DAM y Streaming RFC 9110 (`ADR-0010`)
- Vinculación bidireccional DAM ↔ `SentidoEditorPage` sin duplicar binarios, rollback de archivos huérfanos en fallos de BD y validación de `ETag` / `If-None-Match` (`304`) + `If-Range`.
- Límites explícitos de pool `PrismaPg`, caché compartida `SystemSettingsService`, reproductor `CulturalVideoPlayer` (`preload="none"`) y regiones de tabla accesibles por teclado con `useDebounce`.

### 🔹 `Spec 015 v0.1.1` — Scroll en Documento Raíz y Restauración Determinista (`ADR-0011`)
- Eliminación de *scroll-snap* y contenedores scrollable anidados (`MainLayout`) en favor del scroll nativo de `window`, `RootLayout` con `<ScrollRestoration />` de React Router 7 y `route.lazy`.
- `PublicLayout` persistente con `PublicHeader` aislado en GPU, píldora activa FLIP (`layoutId`), scroll-spy multi-observador y fachada ligera `youtube-nocookie.com`.

### 🔹 `Spec 016` — Hardening del Buscador Global, Reducción GPU y Ergonomía *Landscape*
- Clave compuesta `resultKey` (`${tipoResultado}:${id}`) con consulta taxonómica acotada a `page === 1` y deduplicación en cliente.
- Mitigación de GPU eliminando `backdrop-filter` apilados y `animate-pulse`, pausa de animaciones al abrir `<dialog>` (`body:has(dialog.misak-search-dialog[open])`), soporte *landscape* (`safe-area-inset-*`, `--vvh >= 160px`, tap targets `>= 44px`/`48px`) y guardia IME.

### 🔹 `Spec 017` — Hero Multi-Imagen, Taxonomía Visual y Pipeline `sharp` WebP (`ADR-0012`)
- Incorporación de `sharp` con auto-rotación, stripping completo EXIF/GPS/IPTC, bloqueo estricto de `image/svg+xml` en cargas DAM y `4` variantes WebP (`thumb_320`, `card_640`, `medium_1024`, `hero_1600`).
- Refactor de `IStorageService` sobre claves POSIX, tablas `medios_variantes`, `hero_slides` (índice único parcial `uq_hero_slides_medio_active`) y `taxonomia_medios` (portada única + galería).
- Consola `/admin/portada`, portadas `TaxonomyCoverImage` excluyendo el emblema SVG cuando hay foto ratificada, y curación cruzada *"Mostrar en Hero"* / *"Quitar del Hero"*.

### 🔹 `Spec 018` — Despliegue Staging `$0 USD` con Cloudflare R2 y Proxy BFF (`ADR-0013`)
- Implementación de `S3StorageAdapter` (`@aws-sdk/client-s3` + presigner) para bucket privado `<R2_MEDIA_BUCKET>` con entrega `302` y exclusión de `/stream` en Workbox.
- Proxy BFF en Cloudflare Pages Functions (`proxy.ts`) + `edgeProxyGuard` (`X-Misak-Edge-Secret` en tiempo constante + `X-Misak-Client-IP` vía `node:net` `isIP()`), contención en `512 MB RAM` (`NODE_OPTIONS`, `sharp.concurrency(1)`, `ARGON2_MEMORY_KIB=19456`), no-indexación reversible (`VITE_ROBOTS_POLICY`) y respaldo diario cifrado AES-256 hacia R2 (`postgres:18-alpine`).

### 🔹 `Spec 019` — Actualización `.xlsm`, Campos `C5`–`C6`, `46` Abreviaturas y `6` Home Slots (`ADR-0014`)
- Extractor OOXML seguro (`ooxmlWorkbookReader.ts`, ignorando macros VBA), normalización Unicode UTS #39, preservación de códigos estables (`lexiconCodePreserver.ts`), consolidación idempotente (`lexicon:consolidate`) y reconciliación *in-place* de `FormaNamtrik` protegiendo `medios_culturales.forma_id`.
- Migración `0019`, guarda anti-`-pooler.` en CLIs, incorporación de **`C5` *Tusrmera*** (`143` términos directos) y **`C6` *Namui nu pirɵ*** (`9` subcampos, `175` términos) alcanzando **`76` nodos**, **`1.671` sentidos**, **`1.789` formas** y **`46` abreviaturas**, más **`6` Home Slots** dinámicos extensibles a `N` y nuevos SVGs culturales (*flora* y *territory*).

### 🔹 `Spec 020` — Resiliencia Admin, Streaming Mismo Origen `$0 USD` y E2E Playwright (`ADR-0015`)
- Rotación atómica **CAS** en `SessionRepository.rotateSession()` + `RefreshGraceStore` (`15 s`), `keepAlive` en PostgreSQL, mapeo unificado `503`, micro-caché RBAC (`15 s`), reintentos Edge `GET`/`HEAD` (`28_000 ms`) y coordinación cross-tab no destructiva en `/admin` (`navigator.locks` + `BroadcastChannel`).
- Pages Function `functions/api/media/[uuid]/stream.ts` entregando `200`/`206` en mismo origen con validación anti-SSRF hacia R2, caché Edge y Workbox filtrada a `request.destination === 'image'` + `statuses: [200]`, y `content-visibility: auto` en `TermList`.
- Suite E2E Playwright (`Slow 3G`) + `@axe-core/playwright` (`18/18` PASS, `0` violaciones WCAG 2.2 AA críticas/serias).

### 🔹 Hotfix `v0.7.1` — Lightbox Top-Layer, `PUBLIC_ACCESS_ENABLED` y Monitor *Keep-Warm*
- Migración de `CulturalMediaLightbox` a `<dialog>` nativo portaleado a `document.body` (*top-layer*) compatible con `content-visibility: auto`.
- Interruptor gobernable `PUBLIC_ACCESS_ENABLED` (`publicAccessGuard`, `503 PUBLIC_ACCESS_RESTRICTED`, vista previa editorial `X-Misak-Preview: 1` sin caché, `GET /api/public/status`), validación de enteros positivos (`400 INVALID_ID`/`INVALID_QUERY`) y monitor *keep-warm* en `GET https://<BACKEND_ORIGIN>/health` cada `10 min` sin despertar Neon.

### 🔹 `Spec 021` — Tipografía `Andika`, Cursivas, Espiral Polar `C¹` y Escudo Oficial (`ADR-0016`)
- Autoalojamiento estricto de **`Andika`** (`8` `.woff2`, `0` `.woff`, `408.08 KiB` precache, CSP `font-src 'self'`), retiro de `Spline Sans` (`ADR-0006` sustituido por `ADR-0016`) y jerarquía móvil `Namtrik > Castellano`.
- `<NamtrikInlineText />` (`_texto_` cultural vs neutro, exclusión de `Guambía`), `<ScientificName />` directo en `<i lang="la">`, abreviaturas en cursiva real accesible, título unificado **`Wamtɵrmarɵpik – Diccionario`** y retiro de paginadores Hero conservando `3` controles + anuncio SR.
- **Espiral de Cosmovisión Misak polar `C¹` Hermite** (`misakSpiralLayout.ts`, `0.0 px` de desvío nodal), regeneración del **Escudo oficial** sin recorte (`18 %` `maskable`), fallback de solo lectura hacia `uploads/media` en `LocalStorageAdapter` y endurecimiento de audio móvil.

### 🔹 `Spec 022` — Formato Inline Seguro, `TermRow` Móvil, Micro-Barra `/admin` y OOXML `.xlsm`
- **Motor dual seguro `<NamtrikInlineText language="namtrik" | "spanish" />`**: soporte `**negrita**` (`font-bold` `700`), `_cursiva_` y `**_negrita+cursiva_**` con `0` `dangerouslySetInnerHTML`, `0` dependencias WYSIWYG externas y `0 B` extra sobre los `8` `.woff2` de `Andika` + `Noto Sans`, más `stripInlineFormatting` en atributos accesibles y cobertura pública en todas las vistas.
- **Refinamiento `TermRow.tsx` móvil y micro-barra `/admin`**: glosa castellana `text-base sm:text-lg font-semibold` con ratio `Namtrik / Castellano >= 1.25×` y divisor horizontal móvil en `1` columna; `CampoNamtrik` (`none | italic | full`, `role="toolbar"`, tap targets `>= 44px`, `Ctrl/Cmd+B`/`I`, vista previa `aria-live`) en `SentidoEditorPage`, `TaxonomiaAdminPage` y modales de medios.
- **Compatibilidad PG 18 (`0` migraciones SQL) y OOXML `C7`+**: limpieza de `**`/`_` en `=`, `LIKE` y `~` preservando índices GIN `tsvector`/`pg_trgm` (`14/14` `searchRankingMisak`), y extracción de runs `<b/>`/`<i/>` en `ooxmlWorkbookReader.ts` + `lexiconParser.ts` sin contaminar `nombreCientifico`, lemas ni `espanolGlosa`.

### 🔹 `Spec 023` — Seguridad en `7` Capas, Antimalware ClamAV en CI y Endurecimiento HTTP/OOXML
- **Escaneo antimalware asíncrono diario R2 (`scan-media-r2.yml`, `` `$0 USD` ``)**: ejecución por lotes en GitHub Actions con **`clamav/clamav:stable`** sobre `media/` de `<R2_MEDIA_BUCKET>` (no síncrono en el contenedor backend de `512 MB RAM`), modo controlado `eicar-dry-run` (sin literal en Git) y cuarentena forense `quarantine/<TS>/` + `.forensic.json` previa verificación `head-object` antes de `rm` (`90` días de retención sugerida, `0` escrituras en Neon).
- **Endurecimiento binario y HTTP fail-closed**: `detectDangerousSignature` previo + cabecera MPEG **Layer III** de `4` bytes cerrando el bypass BOM UTF-16LE `0xFF 0xFE`, retiro de `'svg'`/`'bin'`, cotas anti-*ZIP bomb* + bloqueo de *path traversal* en `ooxmlWorkbookReader.ts`, `X-Content-Type-Options: nosniff`, allowlist cerrada de `10` MIMEs con bloqueo `415 INVALID_MEDIA_CONTENT_TYPE` y publicación de [`SECURITY.md`](../../SECURITY.md) con reporte vía **GitHub Security Advisories**.
