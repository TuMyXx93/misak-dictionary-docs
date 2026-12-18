# Indicadores de Calidad, Accesibilidad y Soberanía (KPIs) 🧪

Este informe consolida las métricas objetivas de aseguramiento de calidad (*Quality Assurance*), accesibilidad universal, rendimiento web, postura defensiva y soberanía de datos alcanzadas en **`Wamtɵrmarɵpik — Diccionario Misak`** (`v0.9.0`).

---

## 1. Cobertura y Pruebas Automatizadas (Vitest 4.1 + PG 18 + Playwright)

Toda funcionalidad especificada bajo SDD cuenta con pruebas unitarias, de integración y de extremo a extremo vinculadas a sus criterios de aceptación Gherkin (Invariante Constitucional `C2.3`).

### Distribución Verificada de Pruebas (`v0.9.0`)

| Paquete / Capa | Suites / Cobertura | Tests Automatizados | Estado | Alcance Validado |
| :--- | :---: | :---: | :---: | :--- |
| **Frontend (`apps/web-client`)** | `111` archivos | **`815` tests** | ✅ `100% PASS` | Motor dual `<NamtrikInlineText language="namtrik" \| "spanish" />`, `stripInlineFormatting`, micro-barra `/admin` (`CampoNamtrik`), `TermRow` móvil, Espiral polar `C¹`, `<ScientificName />`, buscador `<dialog>`, `FabAnchor`, `AbbreviationBadge`, Lightbox `<dialog>` *top-layer*, `AudioPlayerContext`, `PublicRestrictedScreen` y RBAC. |
| **Backend Unitario (`apps/backend-service`)** | `94` archivos | **`724` tests** | ✅ `100% PASS` | Clean Architecture, extractor OOXML seguro (runs `<b/>`/`<i/>` + cotas anti-*ZIP bomb*), `detectDangerousSignature` + MPEG Layer III (`4` bytes), fronteras `nosniff`/`415`/allowlist `10` MIMEs, `edgeProxyGuard`, `publicAccessGuard`, rotación CAS + `RefreshGraceStore`, `sharp` CDR WebP y RBAC de `6` roles. |
| **Total Unitario/API Monorepo** | **`205` archivos** | **`1.539` tests** | ✅ **`100% PASS`** | **Cobertura backend V8 `> 87 %` stmts / `> 88 %` lines verificada en CI.** |
| **Integración PostgreSQL 18 Real** | `searchRankingMisak` | **`14/14` tests** | ✅ `100% PASS` | Motor **`pgvector/pgvector:pg18`** real con las `19` migraciones (`0001`–`0019`, **`0` migraciones nuevas**): ranking cultural Misak, matriz bilingüe, expresiones regulares, compatibilidad de formato inline `Spec 022` conservando índices GIN `tsvector`/`pg_trgm`. |
| **E2E Playwright + `@axe-core/playwright`** | Chromium CDP `Slow 3G` + multi-viewport | **`18/18` pruebas** | ✅ **`100% PASS`** | Flujos públicos y `/admin`, resiliencia `/auth/refresh` en red lenta, Espiral `C¹` en `6+` viewports (`0.0 px` desvío nodal), `Andika` + formato inline + Escudo, Lightbox `<dialog>` *top-layer*, `PUBLIC_ACCESS_ENABLED`, audio `Range 206` móvil y **WCAG 2.2 AA (`0` violaciones críticas/serias)**. |

---

## 2. Calidad Estática, Rendimiento Web y Aislamiento de Bundles

- **Análisis Estático Unificado**:
  - **TypeScript `5.9.3`**: `0` errores en `apps/web-client` y `apps/backend-service`.
  - **Biome `2.4.6`**: validación en verde sobre **`518` archivos** (`0` errores y `0` advertencias en `pnpm run ci`).
- **Compilación y Reducción de Bundle Inicial (`Vite 8.3` `Rolldown` + `Oxc`)**:
  - Bundle inicial `index-*.js` de **`81.28 kB`** (`83.23 kB` SI / `24.40 kB` gzip), logrando una reducción de **`-65.66 %`** frente al baseline inicial de `236.67 kB`.
  - Todo el código administrativo se aísla en `4` chunks independientes (`admin`, `admin-editorial`, `admin-home`, `admin-media-governance`) excluidos del precache del Service Worker público.
- **Tipografía Autoalojada `Andika` WOFF2-Only (`ADR-0016` + `Spec 022`)**:
  - Empaquetado estricto en **`8/8` archivos `.woff2`** (`latin` + `latin-ext`, pesos `400`/`700` normal e itálica; **`0` archivos `.woff`**) con `408.08 KiB` en precache PWA y **`0 B` extra** en fuentes al incorporar `**negrita**`, `_cursiva_` y `**_combinado_**` (`0` dependencias WYSIWYG externas), garantizando renderizado offline de `ɵ` (`U+0275`) y `Ɵ` (`U+019F`) bajo **CSP `font-src 'self'`**.
- **Operabilidad Rural, Streaming Mismo Origen y Caché Workbox (`ADR-0015`, `v0.7.1`, `Spec 023`)**:
  - **Workbox 7.4 filtrado**: caché de runtime restringida exclusivamente a `request.destination === 'image'` y `statuses: [200]`, con `cacheWillUpdate` rechazando respuestas `no-store`/`private` (nunca intercepta `HTTP 206` de audio/video ni vistas previas editoriales).
  - **Streaming mismo origen `200`/`206`**: `functions/api/media/[uuid]/stream.ts` aplica `X-Content-Type-Options: nosniff`, validación anti-SSRF hacia `<R2_MEDIA_BUCKET>`, allowlist cerrada de `10` MIMEs con bloqueo `415 INVALID_MEDIA_CONTENT_TYPE` sin caché Edge y entrega variantes WebP (`thumb_320`, `card_640`, `medium_1024`, `hero_1600`) con `ETag`/`304` y `content-visibility: auto` en `TermList`.

---

## 3. Accesibilidad Universal e Inclusión Digital (WCAG 2.2 AA / AAA)

1. **Auditoría Automatizada `axe-core` en Verde**: **`0` violaciones críticas o serias** en flujos públicos y administrativos.
2. **Contraste Cromático, Formato Inline y Jerarquía `Namtrik / Castellano >= 1.25×`**:
   - En el ámbito público, los encabezados estructurales usan **Blanco Puro (`#FFFFFF`) sobre lienzo oscuro (`#000000` / `#07090D`)** alcanzando **`21:1` (WCAG 2.2 AAA)**; en `TermRow.tsx` móvil y escritorio, los lemas en Namtrik (`Andika`) conservan proporción `>= 1.25×` sobre la glosa castellana (`text-base sm:text-lg font-semibold`), con divisor horizontal en `1` columna móvil.
   - `stripInlineFormatting` asegura que los lectores de pantalla y textos alternativos (`aria-label`, `alt`, `AudioPlayButton.lema`) nunca lean delimitadores crudos `**` ni `_`.
   - En `/admin`, la micro-barra `CampoNamtrik` (`role="toolbar"`, tap targets `>= 44px`, atajos `Ctrl/Cmd+B`/`I`, preservación de foco táctil y vista previa `aria-live`) permite editar formato con accesibilidad plena.
3. **Operabilidad Táctil, Top-Layer y Movimiento Reducido**:
   - Controles de Hero (`3` botones sin paginadores), nodos de la Espiral `C¹` en *landscape*, reproductor de audio y lupa flotante (`FabAnchor`) cumplen umbrales táctiles WCAG 2.2 / Material / iOS.
   - `<dialog>` nativo en *top-layer* en buscador global y `CulturalMediaLightbox` (`showModal()` + `createPortal`), etiquetas lingüísticas (`<i lang="gum">`, `<i lang="la">`, `Guambía` en redonda) y respeto a `prefers-reduced-motion`.

---

## 4. Defensa en `7` Capas y Soberanía de Datos Indígenas (CARE)

- **Principios CARE y Cero Exfiltración**: Búsqueda híbrida (`1.960` equivalencias Neon / `2.055` local) y `pgvector` operan 100 % en infraestructura propia sin enviar voces ni léxico Namtrik a APIs externas de IA.
- **Seguridad Verificable (`Spec 023`)**: `7` capas defensivas activas (`SECURITY.md`), cierre de bypass BOM UTF-16LE en MP3, cotas anti-*ZIP bomb* en `.xlsm`, stripping EXIF/GPS con `sharp`, escaneo antimalware asíncrono diario **ClamAV** (`clamav/clamav:stable`) en GitHub Actions sobre `media/` con modo controlado `eicar-dry-run` y cuarentena forense `quarantine/<TS>/` (`0` escrituras en Neon), más respaldos diarios cifrados **AES-256-CBC** (`30` días).
