# Hoja de Ruta Estratégica (Roadmap) 🛣️

Este documento presenta el estado de avance real de **`Wamtɵrmarɵpik — Diccionario Misak`** al cierre de la versión consolidada **`v0.9.0`** (`Spec 001` – `Spec 023`) y las siguientes etapas planificadas junto al **Equipo Lingüístico Misak** y el **Cabildo Indígena del Resguardo de Guambia**.

---

## 🟢 Fase 1: Fundación Arquitectónica y Gobernanza SDD (Completada ✅)

- [x] **Monorepo Modular y Calidad Automatizada**: Node.js `24.15.0` LTS, `pnpm 10.20`, TypeScript `5.9.3` y **Biome `2.4.6`** (`518` archivos / `0` errores).
- [x] **Metodología Spec-Driven Development (`Spec 001`, `ADR-0001`, `ADR-0002`)**: Constitución del proyecto (`L0`), especificaciones EARS + Gherkin y `16` ADRs (`ADR-0001`..`ADR-0016`).
- [x] **Seguridad Institucional y RBAC (`Spec 002`, `Spec 008`, `ADR-0004`)**: Cifrado **Argon2id**, sesión híbrida en memoria con cookies `HttpOnly` y **6 roles institucionales**.

---

## 🟢 Fase 2: Corpus `v1` (`C1`–`C4`), Motor Híbrido y Gobierno Editorial (Completada ✅ — `v0.5.0`)

- [x] **Taxonomía Inicial y Modelo «Sentido + Formas» (`Spec 003`–`005`, `ADR-0003`)**: `65` nodos iniciales (`C1..C4`), `1.351` sentidos, `41` abreviaturas y modelo multiforma.
- [x] **Panel Administrativo, Medios e Identidad Inicial (`Spec 006`–`012`, `ADR-0005`–`0008`)**: Principio de 4 ojos, streaming `HTTP 206`, tarjetas 3D de símbolos Misak, buscador híbrido RRF, modal `<dialog>` + `FabAnchor` y *Deep Linking* anti-CLS.
- [x] **Endurecimiento RBAC, DAM RFC 9110, Scroll Raíz y GPU (`Spec 013`–`016`, `ADR-0009`–`0011`)**: `ADMIN_ROUTE_POLICIES`, códigos `409` tipados, `ETag`/`304`/`If-Range`, `<ScrollRestoration />` en `window`, píldora FLIP GPU, `resultKey` y ergonomía *landscape*.

---

## 🟢 Fase 3: Portada DAM, Nube `$0 USD`, Campos `C5`–`C6`, Resiliencia y `Andika` (Completada ✅ — `v0.6.0` → `v0.8.0`)

- [x] **Hero Multi-Imagen, Portadas Taxonómicas y Pipeline `sharp` WebP (`Spec 017`, `ADR-0012`)**: Stripping EXIF/GPS, bloqueo SVG en DAM, `4` perfiles WebP, consola `/admin/portada`, portadas en taxonomía y curación cruzada Taxonomía ↔ Hero.
- [x] **Despliegue Cloud a `` `$0 USD` `` (`Spec 018`, `ADR-0013`)**: `Cloudflare Pages + Pages Functions BFF` → `Render Docker` → `Neon PostgreSQL 18` + `Cloudflare R2` privado `<R2_MEDIA_BUCKET>`, `edgeProxyGuard`, contención en `512 MB RAM` y respaldo diario cifrado **AES-256-CBC** con retención de `30` días.
- [x] **Campos `C5`–`C6`, Ingesta No Destructiva y `46` Abreviaturas (`Spec 019`, `ADR-0014`)**: Extractor OOXML seguro (`.xlsm`), normalización UTS #39, códigos estables, consolidación `lexicon:consolidate`, reconciliación *in-place* de formas, **`C5` *Tusrmera*** (`143` términos directos) y **`C6` *Namui nu pirɵ*** (`9` subcampos, `175` términos) para **`76` nodos**, **`1.671` sentidos**, **`1.789` formas**, **`46` abreviaturas** y **`6` Home Slots** dinámicos extensibles a `N`.
- [x] **Resiliencia Admin, Streaming Mismo Origen y E2E WCAG 2.2 AA (`Spec 020`, `v0.7.1`, `ADR-0015`)**: Rotación CAS + `RefreshGraceStore` (`15 s`), `keepAlive` PG, entrega mismo origen `200`/`206` anti-SSRF, Workbox `image`-only, Lightbox `<dialog>` *top-layer*, `PUBLIC_ACCESS_ENABLED`, monitor *keep-warm* (`10 min`) y suite **`18/18` Playwright (`Slow 3G` + `axe-core`)**.
- [x] **Tipografía `Andika`, Cursivas, Espiral Polar `C¹` y Escudo Oficial (`Spec 021`, `ADR-0016`)**: `8/8` `.woff2` `Andika` (sustituyendo `ADR-0006`), `<NamtrikInlineText />` (`_texto_`, `Guambía` en redonda), `<ScientificName />` en `<i lang="la">`, título `Wamtɵrmarɵpik – Diccionario`, Espiral polar `C¹` Hermite (`0.0 px` desvío) y Escudo oficial sin recorte (`18 %` `maskable`).

---

## 🟢 Fase 4: Formato Inline Editorial y Seguridad en `7` Capas (Completada ✅ — `v0.9.0`)

- [x] **Motor Dual Inline, `TermRow` Móvil, Micro-Barra `/admin` y OOXML `<b/>`/`<i/>` (`Spec 022`)**: Soporte `**negrita**`, `_cursiva_` y `**_combinado_**` (`0` `dangerouslySetInnerHTML`, `0` WYSIWYG, **`0 B` extra** en `8` `.woff2` de `Andika` + `Noto Sans`), `stripInlineFormatting` en atributos accesibles, `TermRow.tsx` móvil (`Namtrik / Castellano >= 1.25×` + divisor horizontal), micro-barra accesible `CampoNamtrik` (`none | italic | full`, `role="toolbar"`, `>= 44px`, `Ctrl/Cmd+B`/`I`, `aria-live`), compatibilidad PG 18 con `0` migraciones SQL (`14/14` `searchRankingMisak`) y preservación de runs `<b/>`/`<i/>` en `.xlsm` para `C7`+.
- [x] **Defensa en `7` Capas, ClamAV Asíncrono en CI y Política [`SECURITY.md`](../../SECURITY.md) (`Spec 023`)**: Escaneo antimalware diario `.github/workflows/scan-media-r2.yml` (`clamav/clamav:stable`, `` `$0 USD` ``, `eicar-dry-run` sin literal en Git, cuarentena forense `quarantine/<TS>/` + `.forensic.json` previa `head-object`, `0` escrituras Neon), cierre del bypass BOM UTF-16LE en MP3 (`detectDangerousSignature` + MPEG Layer III `4` bytes), allowlist cerrada de `10` MIMEs + `415 INVALID_MEDIA_CONTENT_TYPE`, `nosniff`, cotas anti-*ZIP bomb* en `ooxmlWorkbookReader.ts` y reporte responsable vía **GitHub Security Advisories**.

---

## 🟡 Fase 5: Ratificación `C5`–`C6`, Apertura Pública y Campos `C7`+ (En Progreso 🔄)

- [ ] **Ratificación Cultural de `C5`–`C6` y Apertura de `PUBLIC_ACCESS_ENABLED`**:
  - Revisión y ratificación comunitaria de *Tusrmera* (`C5`) y *Namui nu pirɵ* (`C6`) en `/admin/revision`, carga progresiva de pronunciaciones e ilustraciones en `/admin/medios`, y transición controlada de `PUBLIC_ACCESS_ENABLED=true` junto con `VITE_ROBOTS_POLICY=allow` para apertura pública.
- [ ] **Identidad Visual Oficial del Equipo Lingüístico Misak**:
  - Diseño y ratificación del **Logo oficial del Equipo Lingüístico Misak** (según [`docs/00-ai-context/linguistic-team-brand-brief.md`](../00-ai-context/linguistic-team-brand-brief.md)) para la tercera tarjeta 3D en `/#simbolos`.
- [ ] **Ingesta Futura de `C7`+ (*Namui nu isuik*, *Srɵ wammera*) y Retiro Controlado de Tablas Heredadas**:
  - Incorporación de nuevos campos semánticos aprovechando la preservación OOXML de formato inline (`Spec 022`) sobre la arquitectura extensible a `N` slots, junto con la migración Prisma dedicada para retirar las tablas heredadas vacías (`Opción B` de `ADR-0007`) tras respaldo verificado.

---

## 🔵 Fase 6: Secciones Educativas Dinámicas y Expansión Semántica (Próxima Etapa 📅)

- [ ] **Módulo Educativo Infantil y Pedagógico 100 % Dinámico**:
  - Secciones interactivas para el aprendizaje escolar del Namtrik gobernadas desde el panel editorial.
- [ ] **Inferencia Semántica Local (`ONNX` en Contenedor Interno)**:
  - Activación de un modelo ligero multilingüe ejecutado 100 % en CPU local sobre `ISemanticEmbeddingProvider` y `pgvector` HNSW bajo los **Principios CARE**.
