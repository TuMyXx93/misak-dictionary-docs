# Historial Ejecutivo de Cambios (Changelog)

Todos los avances significativos, especificaciones completadas y evoluciones arquitectónicas de **`Wamtɵrmarɵpik — Diccionario Misak`** están documentados en este archivo.

El formato se basa en [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) y el proyecto adhiere a [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [0.9.0] - 2026-12-13

### 🚀 Formato Inline Seguro, `TermRow` Móvil y Micro-Barra `/admin` (`Spec 022`)
- **Motor dual `<NamtrikInlineText language="namtrik" | "spanish" />`**:
  - Evolución de `namtrikInlineTokenizer.ts` (`0` `dangerouslySetInnerHTML`, `0` dependencias WYSIWYG) para soportar `**negrita**` (`font-bold` `700`), `_cursiva_` y `**_negrita+cursiva_**` usando únicamente los `8` `.woff2` de `Andika` + `Noto Sans` (**`0 B` adicionales en fuentes**).
  - Función `stripInlineFormatting` aplicada en atributos accesibles (`aria-label`, `alt`, `AudioPlayButton.lema`, `CulturalResourceRegistry`, `TaxonomyCoverImage`, `mediaUrl`).
- **Jerarquía móvil en `TermRow.tsx` y cobertura pública completa**:
  - Glosa castellana en `text-base sm:text-lg font-semibold` preservando proporción **`Namtrik / Castellano >= 1.25×`**, subordinación visual de contextos/explicaciones y divisor horizontal móvil en `1` columna (`border-t border-white/10 pt-3`) anulado en escritorio.
  - Cobertura `<NamtrikInlineText language="namtrik" />` en `TermRow`, `FieldHero`, `SubfieldCard`, `MicrofieldCard`, `MicrofieldSubnivel`, `CamposIndex` y `CulturalMediaLightbox`.
- **Micro-barra editorial accesible en `/admin` (`CampoNamtrik` `none | italic | full`)**:
  - Barra `role="toolbar"` (`inlineFormatEditor.ts`) con tap targets `>= 44px`, atajos `Ctrl/Cmd+B` y `Ctrl/Cmd+I`, preservación de foco táctil (`preventDefault`) y vista previa `aria-live`, integrada en `SentidoEditorPage`, `TaxonomiaAdminPage`, `AdminMediaUploadModal` y `AdminMediaEditModal`.
- **Búsqueda PostgreSQL 18 (`0` migraciones SQL) y extracción OOXML `.xlsm` (`C7`+)**:
  - `PalabraRepository.ts` y `ListSentidosAdminUseCase.ts` limpian `**` y `_` en `=`, `LIKE` y `~` sobre `espanol_glosa` manteniendo intactos `@@` (`tsvector`) y `similarity(...)` (`pg_trgm`) para preservar índices GIN.
  - `ooxmlWorkbookReader.ts` y `lexiconParser.ts` extraen runs inline `<b/>`/`<i/>` desde `.xlsm` para campos futuros (`C7`+) sin contaminar `nombreCientifico`, lemas ni `espanolGlosa`.

### 🛡️ Seguridad en `7` Capas, ClamAV Asíncrono en CI y Endurecimiento HTTP/OOXML (`Spec 023`)
- **Escaneo antimalware asíncrono diario R2 (`.github/workflows/scan-media-r2.yml`, `` `$0 USD` ``)**:
  - Ejecución diaria (`07:00 UTC`) y bajo demanda (`scan` | `eicar-dry-run`) por lotes en GitHub Actions con el contenedor oficial **`clamav/clamav:stable`** sobre el prefijo `media/` de `<R2_MEDIA_BUCKET>` (excluyendo `backups/*` y `quarantine/*`; nunca síncrono dentro del contenedor backend de `512 MB RAM`).
  - Prueba controlada `eicar-dry-run` ensamblada en runtime (`68` bytes sin cadena literal en Git) y cuarentena forense `quarantine/<TS>/<object_key>` + `.forensic.json` previa verificación `aws s3api head-object` antes de `aws s3 rm`, regla de ciclo de vida sugerida de `90` días y **`0` escrituras en Neon**.
- **Endurecimiento binario (`magic-byte-validator.ts`, `UploadMediaUseCase.ts`, `ooxmlWorkbookReader.ts`)**:
  - `detectDangerousSignature` previo al clasificador (`MZ`, `\x7fELF`, Mach-O, `PK\x03\x04`, `#!`, `%PDF-`, BOM UTF-16 `FF FE`/`FE FF`, marcado web) + validación MPEG **Layer III** de `4` bytes cerrando el bypass BOM UTF-16LE `0xFF 0xFE`; retiro de `'svg'`/`'bin'` con fallo cerrado `400` y saneado de `originalFilename`; límites por tipo (`10 MiB` audio/imagen, `25 MiB` documentos, hasta `100 MiB` video) y cotas anti-*ZIP bomb* + bloqueo de *path traversal* en `ooxmlWorkbookReader.ts`.
- **Frontera HTTP Edge/Backend (`nosniff`, allowlist `10` MIMEs y `415` fail-closed)**:
  - `X-Content-Type-Options: nosniff` en todas las respuestas (`proxy.ts`, `stream.ts`, `sendMediaStream.ts`, `mediaRoutes.ts`, `adminMediaRoutes.ts`), lista blanca cerrada de **`10` MIMEs**, rechazo fail-closed **`415 INVALID_MEDIA_CONTENT_TYPE`** sin caché Edge ni URLs presignadas, degradación segura (`CSP sandbox`, `private, no-store`) y `Content-Disposition` saneado (`<= 180` chars).
- **Política de Seguridad (`SECURITY.md`) y Métricas Verificadas**:
  - Documentación integral de las **`7` capas defensivas**, reporte responsable vía **GitHub Security Advisories**, **`1.539` pruebas unitarias/API** (`815` web en `111` suites + `724` backend en `94` suites), **`14/14` PG 18** (`searchRankingMisak`), **`18/18` E2E Playwright WCAG 2.2 AA**, Biome **`518` archivos** (`0` errores) y bundle inicial **`81.28 kB`** (`-65.66 %`).

---

## [0.8.0] - 2026-12-08

### 🚀 Funcionalidades e Identidad Tipográfica (`Spec 021`, `ADR-0016`)
- **Tipografía `Andika` autoalojada WOFF2-only (`ADR-0016`, sustituye `ADR-0006`)**:
  - Empaquetado estricto de `8` archivos `.woff2` (`@fontsource/andika`: `latin` + `latin-ext`, `400`/`700` normal e itálica, `0` `.woff`, `408.08 KiB` en precache PWA) con cobertura nativa para **`ɵ` (`U+0275`)** y **`Ɵ` (`U+019F`)** bajo CSP `font-src 'self'`.
  - Retiro de `Spline Sans` y de la regla compuesta `MisakNamtrikHarmony`; promoción de jerarquía visual móvil Namtrik > Castellano.
- **Renderizado lexicográfico, científico y título unificado**:
  - `<NamtrikInlineText />` (`namtrikInlineTokenizer.ts`, `0` `dangerouslySetInnerHTML`) para marcar `<i lang="gum">` (grafemas `[ɵƟ]`, voces puente `C1`–`C6` y marcado editorial `_texto_`) diferenciando cursivas neutras en prosa y manteniendo `Guambía` en redonda.
  - `<ScientificName />` en `<i lang="la" className="italic">` directo sin listas cerradas y abreviaturas gramaticales públicas en cursiva lexicográfica real accesible WCAG 2.2 AA.
  - Unificación de `<title>` y regiones `aria-live` a **`Wamtɵrmarɵpik – Diccionario`**, supresión de `"Misak"` en el rotador Hero y retiro de puntos paginadores conservando `3` controles accesibles y anuncio SR.
- **Espiral de Cosmovisión Misak Polar `C¹` y Escudo Oficial Sin Recorte**:
  - `misakSpiralLayout.ts` traza el recorrido horario `Ya → Ya tul → Tra tul → Kau ushamera → Tusrmera → Namui nu pirɵ` mediante interpolación polar `C¹` monótona (Hermite / Fritsch-Carlson sobre `ρ(θ)`, muestreo `~3.5°`, `0.0 px` de desvío nodal y moderación horizontal `rx <= 1.55 · ry`), conservando etiquetas Namtrik visibles en escritorio y móvil vertical e `icon-only` únicamente en *landscape* compacto.
  - Regeneración íntegra del Escudo oficial del Resguardo de Guambia sin recorte (`escudo-misak.{png,webp}`, `favicon.ico`, `apple-touch-icon.png` e íconos PWA `any` / `maskable` con `18 %` de zona segura, retirando `icon.svg`).

### 🔧 Correcciones y Saneamiento Documental
- **Almacenamiento local y audio móvil**: fallback de solo lectura hacia `uploads/media` en `LocalStorageAdapter` cuando usa `baseDir` por defecto, alineación del volumen Docker `media_data` hacia `storage/media`, y protección en `AudioPlayerContext` / `AudioPlayButton` para reproducción móvil resiliente.
- **Validación integral y política Zero-Leak**: matriz Playwright multi-viewport (`10/10` espiral + `18/18` E2E completo) y saneamiento documental Zero-Leak (OWASP / arc42 §7).

---

## [0.7.1] - 2026-12-06

### 🔧 Correcciones y Operación
- **Lightbox nativo `<dialog>` en *top-layer***: migración de `CulturalMediaLightbox` a `<dialog>` portaleado en `document.body` (`showModal()` + `overscroll-behavior: contain` sin mutar `body.style.overflow`), compatible con `content-visibility: auto` en `TermList`.
- **Control de Acceso Público (`PUBLIC_ACCESS_ENABLED`)**: interruptor en `/admin/ajustes` con vista previa editorial autenticada (`GET /api/public/status`, `503 PUBLIC_ACCESS_RESTRICTED` + `no-store` + `Retry-After: 3600` para público, `X-Misak-Preview: 1` + `private, no-store` para editores/revisores, bloqueo de caché en Edge `stream.ts`/`proxy.ts` y Workbox `cacheWillUpdate`, y pantalla institucional WCAG 2.2 AA).
- **Validación de entrada y monitor *keep-warm***: validación de enteros positivos en `DictionaryController` (`400 INVALID_ID` / `400 INVALID_QUERY`) y monitor *keep-warm* cada `10 min` sobre `GET /health` sin despertar Neon.

---

## [0.7.0] - 2026-12-06

### 🚀 Resiliencia Admin, Entrega Mismo Origen (`$0 USD`) y Suite E2E (`Spec 020`, `ADR-0015`)
- **Frente A — Sesiones `/admin` y PostgreSQL**: rotación atómica CAS de `refreshToken` dentro de `$transaction` + `RefreshGraceStore` en memoria (`15 s`, manteniendo detección de reuso RFC 9700), pool PG con `keepAlive` y mapeo unificado `503`, micro-caché RBAC de `15 s`, reintentos Edge `GET`/`HEAD` (`28_000 ms`) y resiliencia no destructiva cross-tab en `/admin` (`navigator.locks` + `BroadcastChannel`).
- **Frente B — Streaming mismo origen `200`/`206` y WebP progresivo**: entrega en el mismo origen desde Pages Function (`functions/api/media/[uuid]/stream.ts`) con validación anti-SSRF hacia R2, caché `ETag`/`304`, Workbox filtrado estrictamente a `request.destination === 'image'` y `statuses: [200]`, variantes WebP `&h=` y `content-visibility: auto`.
- **Frente C — Verificación E2E y WCAG 2.2 AA**: suite Playwright bajo perfil `Slow 3G` + `@axe-core/playwright` (`18/18` pruebas aprobadas con `0` violaciones críticas/serias).

---

## [0.6.0] - 2026-12-04

### 🚀 Campos `C5`–`C6`, Ingesta No Destructiva y `46` Abreviaturas (`Spec 019`, `ADR-0014`)
- **Extractor OOXML seguro y normalización UTS #39**: lectura de paquetes `.xlsm` ignorando macros VBA, preservación estable de `SentidoLexico.codigo` y mapeo de confusables Unicode hacia `ɵ`/`Ɵ`.
- **Migración `0019` e ingesta no destructiva**: consolidación idempotente de duplicados (`lexicon:consolidate`), reconciliación *in-place* de `FormaNamtrik` preservando `medios_culturales.forma_id`, guarda fail-closed contra URLs `-pooler.` de Neon y alta de `5` abreviaturas nuevas para un total de **`46` abreviaturas oficiales**.
- **Corpus `C5`–`C6` y `6` Home Slots dinámicos**: incorporación de `C5` *Tusrmera* (`143` términos directos sin subcampos) y `C6` *Namui nu pirɵ* (`9` subcampos, `175` términos), alcanzando **`76` nodos taxonómicos**, **`1.671` sentidos** y **`1.789` formas Namtrik**, `6` `HomeSlot`s extensibles a `N`, nuevos íconos SVG culturales y corrección `BACKUP_FILE` en el workflow de respaldo AES-256.

---

## [0.5.0] - 2026-12-04

### 🚀 Consolidación de Plataforma y Despliegue Staging `$0 USD` (`Spec 013`–`Spec 018`, `ADR-0009`–`ADR-0013`)
- **RBAC y máquina editorial (`Spec 013`, `ADR-0009`)**: fuente única `ADMIN_ROUTE_POLICIES`, propagación estricta de `version` optimista (`409 Conflict` tipado) y bloqueo de cuentas suspendidas (`403 AUTH_ACCOUNT_SUSPENDED`).
- **Ecosistema DAM RFC 9110 y scroll en documento raíz (`Spec 014`–`Spec 016`, `ADR-0010`–`ADR-0011`)**: rollback de archivos huérfanos, `ETag`/`304`/`If-Range`, `<ScrollRestoration />`, `PublicLayout` persistente, píldora FLIP GPU, clave compuesta `resultKey` y ergonomía *landscape*.
- **Pipeline `sharp` WebP, Hero administrable y Cloud `$0 USD` (`Spec 017`–`Spec 018`, `ADR-0012`–`ADR-0013`)**: 4 perfiles WebP sin metadatos EXIF/GPS, portadas taxonómicas (`taxonomia_medios`), consola `/admin/portada`, proxy Pages Functions con `edgeProxyGuard`, adaptador S3/R2 privado `<R2_MEDIA_BUCKET>`, contención en `512 MB RAM` y respaldos diarios cifrados AES-256.

---

## [0.5.0-alpha.0] - 2026-11-08

### 🌟 Hito Mayor: Consolidación de las Especificaciones `Spec 001` a `Spec 012 v0.3.0`
Cierre e integración completa en las ramas principales de los 12 hitos iniciales de *Spec-Driven Development (SDD)*, transformando la plataforma en un sistema lexicográfico bilingüe de extremo a extremo con corpus real ratificado, buscador global híbrido multinivel y gobierno editorial autónomo.

### 🚀 Nuevas Funcionalidades y Módulos
- **Matriz de Equivalencias Bilingüe y Búsqueda Híbrida RRF (`Spec 009`, `Spec 012`, `ADR-0008`)**:
  - Indexación de `1.633` equivalencias bilingües y buscador híbrido multinivel semaforizado desde `>= 1` carácter bajo **Principios CARE de Soberanía de Datos Indígenas**.
- **Experiencia de Búsqueda Global Mobile/Desktop y Deep Linking Anti-CLS (`Spec 012 v0.3.0`)**:
  - Modal global `<dialog>` con acceso rápido (`⌘K` / `Ctrl+K` / `/`), suite **Keyboard Geek**, lupa flotante arrastrable (`DraggableSearchTrigger`) con persistencia `FabAnchor` y anclaje determinista `#term-{id}` / `#subnivel-{slug}`.
- **Catálogo Dinámico de Abreviaturas Gramaticales (`Spec 012`)**:
  - Incorporación inicial de `41` abreviaturas oficiales del Equipo Lingüístico Misak y protección `409 Conflict` ante uso activo.
- **Taxonomía Semántica Recursiva `v1` y Modelo «Sentido + Formas» (`Spec 003`, `Spec 004`, `Spec 005`, `ADR-0003`)**:
  - Persistencia inicial de `65` nodos taxonómicos (`C1..C4`), `1.351` sentidos y `1.451` formas en Namtrik.
- **Panel Administrativo, Medios Culturales e Identidad (`Spec 001`–`Spec 011`, `ADR-0004`–`ADR-0007`)**:
  - Separación de funciones, ratificación por lote, auditoría inmutable, validación binaria (*magic bytes*), streaming `HTTP 206`, marca `Wamtɵrmarɵpik`, tarjetas 3D de símbolos Misak y armonización inicial del grafema `ɵ` (`ADR-0006`, posteriormente sustituida por `Andika` en `ADR-0016`).

### 🧪 Pruebas Automatizadas y Calidad
- Suite unitaria de `994` pruebas pasando en `138` suites (`554` en `web-client` y `440` en `backend-service`) + suite de integración PostgreSQL 18 real (`13` tests).

---

## [0.4.0-alpha.0] - 2026-03-06

### ⚠ Cambios Significativos
- **Consolidación de Tooling**: Migración integral de ESLint 9 + Prettier 3 hacia **Biome v2.4** como herramienta unificada de formateo y análisis estático en todo el monorepo.

### 🧪 Pruebas & Calidad
- Línea base de `421` pruebas automatizadas (`175` en frontend y `246` en backend) y alineación de pipelines de integración continua.

---

## [0.3.0-alpha] - 2025-10-20

### 🚀 Fundación Backend Clean Architecture
- Implementación inicial del servicio API en Fastify 5 y Prisma ORM sobre PostgreSQL 18 con arquitectura en 4 capas (Dominio, Aplicación, Infraestructura y Presentación).
- Primera versión de autenticación y endpoints iniciales de consulta y administración.

---

## [0.2.0-alpha] - 2025-10-11

### 🚀 Optimización Frontend, PWA y Accesibilidad Base
- Soporte inicial de Progressive Web App (PWA) con Service Worker Workbox, división de código por rutas (*code-splitting*), límites de error (*Error Boundaries*) y estados de carga.

---

## [0.1.0] - 2025-10-01

### 🚀 Lanzamiento Inicial del Monorepo
- Estructura base del monorepo con `pnpm workspaces` y prototipo inicial de secciones narrativas en React 19, TypeScript 5.9, Vite 7 y TailwindCSS 4.
