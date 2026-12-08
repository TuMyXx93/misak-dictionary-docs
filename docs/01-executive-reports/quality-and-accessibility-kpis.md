# Indicadores de Calidad, Accesibilidad y Soberanía (KPIs) 🧪

Este informe consolida las métricas objetivas de aseguramiento de calidad (*Quality Assurance*), accesibilidad universal, rendimiento web y soberanía de datos alcanzadas en **`Wamtɵrmarɵpik — Diccionario Misak`** (`v0.8.0`).

---

## 1. Cobertura y Pruebas Automatizadas (Vitest 4.1 + PG 18 + Playwright)

Toda funcionalidad especificada bajo SDD cuenta con pruebas unitarias, de integración y de extremo a extremo vinculadas a sus criterios de aceptación Gherkin (Invariante Constitucional `C2.3`).

### Distribución Verificada de Pruebas (`v0.8.0`)

| Paquete / Capa | Suites / Cobertura | Tests Automatizados | Estado | Alcance Validado |
| :--- | :---: | :---: | :---: | :--- |
| **Frontend (`apps/web-client`)** | `110` archivos | **`790` tests** | ✅ `100% PASS` | Espiral polar `C¹` (`misakSpiralLayout`), `<NamtrikInlineText />`, `<ScientificName />`, buscador `<dialog>`, `FabAnchor`, `AbbreviationBadge` cursivo, Lightbox `<dialog>` *top-layer*, `AudioPlayerContext`, `PublicRestrictedScreen`, chunks admin y flujos RBAC. |
| **Backend Unitario (`apps/backend-service`)** | `93` archivos | **`701` tests** | ✅ `100% PASS` | Clean Architecture, extractor OOXML seguro, normalización UTS #39, controladores HTTP (`400 INVALID_ID`/`INVALID_QUERY`), `edgeProxyGuard`, `publicAccessGuard`, rotación CAS + `RefreshGraceStore`, `sharp` WebP, `S3StorageAdapter` y RBAC de 6 roles. |
| **Total Unitario Monorepo** | **`203` archivos** | **`1.491` tests** | ✅ **`100% PASS`** | **Cobertura backend V8 `> 87 %` stmts / `> 88 %` lines verificada en CI.** |
| **Integración PostgreSQL 18 Real** | **`5/5` suites** | **`32` tests** | ✅ `100% PASS` | Motor **`pgvector/pgvector:pg18`** real con las `19` migraciones (`0001`–`0019`): ranking cultural Misak, matriz bilingüe, expresiones regulares, gobierno editorial y consolidación de corpus. |
| **E2E Playwright + `@axe-core/playwright`** | Chromium CDP `Slow 3G` + multi-viewport | **`18/18` pruebas** *(+ `10/10` matriz espiral)* | ✅ **`100% PASS`** | Flujos públicos y `/admin`, resiliencia `/auth/refresh` en red lenta, Espiral `C¹` en `6+` viewports (`0.0 px` desvío nodal), `Andika` + cursivas + Escudo, Lightbox `<dialog>` *top-layer*, `PUBLIC_ACCESS_ENABLED`, audio `Range 206` móvil y **WCAG 2.2 AA (`0` violaciones críticas/serias)**. |

---

## 2. Calidad Estática, Rendimiento Web y Aislamiento de Bundles

- **Análisis Estático Unificado**:
  - **TypeScript `5.9.3`**: `0` errores en `apps/web-client` y `apps/backend-service`.
  - **Biome `2.4.6`**: validación en verde sobre **`515` archivos** (`0` errores y `0` advertencias en `pnpm run ci`).
- **Compilación y Reducción de Bundle Inicial (`Vite 8.3` `Rolldown` + `Oxc`)**:
  - Bundle inicial `index-*.js` de **`81.30 kB`** (`24.41 kB` gzip), logrando una reducción de **`-65.65 %`** frente al baseline inicial de `236.67 kB`.
  - Todo el código administrativo se aísla en `4` chunks independientes (`admin`, `admin-editorial`, `admin-home`, `admin-media-governance`) excluidos del precache del Service Worker público.
- **Tipografía Autoalojada `Andika` WOFF2-Only (`ADR-0016`)**:
  - Empaquetado estricto en **`8/8` archivos `.woff2`** (`latin` + `latin-ext`, pesos `400`/`700` normal e itálica; **`0` archivos `.woff`**) con `408.08 KiB` en precache PWA (~`73 %` de ahorro frente al CSS completo de Fontsource), garantizando renderizado offline de `ɵ` (`U+0275`) y `Ɵ` (`U+019F`) bajo **CSP `font-src 'self'`**.
- **Operabilidad Rural, Streaming Mismo Origen y Caché Workbox (`ADR-0015`, `v0.7.1`)**:
  - **Workbox 7.4 filtrado**: caché de runtime restringida exclusivamente a `request.destination === 'image'` y `statuses: [200]`, con `cacheWillUpdate` rechazando respuestas `no-store`/`private` (nunca intercepta `HTTP 206` de audio/video ni vistas previas editoriales).
  - **Streaming mismo origen `200`/`206`**: `functions/api/media/[uuid]/stream.ts` entrega variantes WebP (`thumb_320`, `card_640`, `medium_1024`, `hero_1600`) con `ETag`/`304`, `content-visibility: auto` en `TermList` y eliminación de `backdrop-filter` apilados o bucles infinitos GPU en Hero y buscador.

---

## 3. Accesibilidad Universal e Inclusión Digital (WCAG 2.2 AA / AAA)

1. **Auditoría Automatizada `axe-core` en Verde**: **`0` violaciones críticas o serias** en flujos públicos y administrativos.
2. **Contraste Cromático y Jerarquía Namtrik > Castellano**:
   - En el ámbito público, los encabezados estructurales usan **Blanco Puro (`#FFFFFF`) sobre lienzo oscuro (`#000000` / `#07090D`)** alcanzando **`21:1` (WCAG 2.2 AAA)**, mientras los lemas en Namtrik (`Andika`) encabezan con mayor jerarquía visual que la glosa castellana.
   - El panel editorial (`.misak-admin-scope`) ofrece modos **Claro**, **Oscuro** y **Sistema** sin parpadeo (*anti-FOUC*).
3. **Operabilidad Táctil y Modo Landscape (`Tap Targets ≥ 44×44 px / 48×48 px`)**:
   - Controles de Hero (`3` botones sin paginadores), nodos de la Espiral `C¹` en *landscape*, reproductor de audio y lupa flotante (`FabAnchor`) cumplen umbrales táctiles WCAG 2.2 / Material / iOS sin desbordamientos horizontales.
4. **Teclado Primero, Lectores de Pantalla y Top-Layer**:
   - `<dialog>` nativo en *top-layer* tanto en el buscador global (`Ctrl+K` / `⌘K` / `/`, suite **Keyboard Geek**, guardia IME) como en `CulturalMediaLightbox` (`showModal()` + `createPortal` en `document.body`).
   - Etiquetas lingüísticas correctas (`<i lang="gum">` para Namtrik, `<i lang="la">` para epítetos científicos, abreviaturas en cursiva accesible y `Guambía` en redonda), regiones `aria-live` fuera de `<main>` y respeto integral a `prefers-reduced-motion`.

---

## 4. Soberanía de Datos Indígenas (Principios CARE)

El diseño de `Wamtɵrmarɵpik` materializa por arquitectura los **Principios CARE**:

1. **Cero Exfiltración a APIs Comerciales de IA**: Búsqueda híbrida (`1.960` equivalencias Neon / `2.055` local) y `pgvector` operan 100 % en infraestructura propia sin enviar voces ni léxico Namtrik a APIs externas de IA.
2. **Autoridad Comunitaria de Publicación y Acceso (`PUBLIC_ONLY_RATIFIED` + `PUBLIC_ACCESS_ENABLED`)**: Control editorial instantáneo sobre borradores y apertura pública del diccionario, con vista previa autenticada (`X-Misak-Preview: 1`) libre de caché.
3. **Privacidad Territorial y Protección Patrimonial**: Eliminación automática de metadatos EXIF/GPS/IPTC en todas las imágenes cargadas (`sharp`), almacenamiento privado en `<R2_MEDIA_BUCKET>`, protección `409 Conflict` en taxonomía y abreviaturas, papelera recuperable, bitácora de auditoría inmutable y respaldos diarios cifrados **AES-256-CBC** con retención de `30` días.
