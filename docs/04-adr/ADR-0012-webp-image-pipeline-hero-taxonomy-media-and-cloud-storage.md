# ADR-0012: Pipeline de Imágenes (`sharp` WebP), Entidades de Colocación y `IStorageService` Cloud-Ready 📝

- **Fecha**: 2026-12-01
- **Estado**: Aceptada
- **Hito Asociado**: `Spec 017` · Relacionada con [`ADR-0005`](ADR-0005-cultural-media-streaming-and-integrity.md), [`ADR-0009`](ADR-0009-rbac-hardening-and-editorial-state-machine.md), [`ADR-0010`](ADR-0010-dam-ecosystem-rfc9110-streaming-and-quota-isolation.md), [`ADR-0011`](ADR-0011-root-document-scroll-and-deterministic-restoration.md)

---

## 📌 Contexto
Escalar el DAM desde fichas léxicas hacia un Hero multi-imagen administrable y portadas fotográficas en toda la jerarquía taxonómica exigía resolver cinco limitaciones:
1. **Falta de saneamiento y derivados responsivos**: Imágenes crudas conservaban metadatos **EXIF/GPS** (riesgo de privacidad territorial) y se descargaban en tamaño original; además, `image/svg+xml` dependía de una lista de denegación insuficiente frente a riesgos XSS/XXE.
2. **Acoplamiento 1:N en `medios_culturales`**: Imposibilidad de reutilizar una fotografía entre Hero y Taxonomía sin duplicar binarios, contaminación multi-FK en ancestros y pérdida silenciosa de medios al recrear formas.
3. **Almacenamiento acoplado a disco local y caché PWA**: Rutas absolutas en `IStorageService` y riesgo de caché de borradores en Workbox.
4. **Activos externos en portada y falta de gobierno**: Hotlinks externos en Hero/Galería, ausencia de controles accesibles multi-slide y falta de portadas fotográficas taxonómicas.

## 💡 Decisión
1. **Incorporación de `sharp` (solo `WebP`) y Bloqueo Estricto de SVG en DAM**:
   - Todo binario raster validado por *magic bytes* pasa por `ImageProcessingService` (`limitInputPixels: 40_000_000`, `.rotate()`, **eliminación completa de EXIF/GPS/IPTC**, extracción de `anchoPx`/`altoPx` y generación de `4` perfiles `WebP` `quality: 82` con `withoutEnlargement: true`: `thumb_320`, `card_640`, `medium_1024`, `hero_1600`, persistidos en `medios_variantes`).
   - Se bloquea `image/svg+xml` en cargas del DAM y se rechazan tipos no autorizados por defecto; la identidad vectorial permanece versionada en código.
2. **Desacoplamiento `MedioCultural` (DAM) ↔ `HeroSlide` / `TaxonomiaMedio`**:
   - **`hero_slides`** (migraciones `0016`/`0017`): referencia `medio_id`, índice único parcial `uq_hero_slides_medio_active`, punto focal separado escritorio/móvil, *scrim*, vigencia y `version` OCC, más `HOME_HERO_CONFIG` en `system_settings`.
   - **`taxonomia_medios`**: garantiza exactamente un nodo destino (`CHECK (num_nonnulls(...) = 1)`), `rol IN ('portada', 'galeria')` e índices únicos parciales que limitan a una sola portada activa por nodo.
   - Estandarización de concurrencia optimista (`409 VERSION_CONFLICT` enriquecido) y limpieza de variantes/binarios en purga de papelera.
3. **Refactor Cloud-Ready de `IStorageService` y Canales Separados**:
   - `IStorageService` adopta claves lógicas POSIX (`objectKey`) vía `StorageFactory`.
   - Previews admin restringidas a `/api/admin/medios/:id/stream` (`private, no-store`); canal público `/api/media/:uuid/stream` restringido a `ratificado` (`404` homogéneo en borradores) con `?v=`/`?h=`, `ETag` y `cacheWillUpdate` anti-`no-store` en Workbox.
4. **UX Pública Limpia y RBAC Reutilizado**:
   - Retiro de enlaces externos en Hero/Galería, controles de carrusel visibles únicamente cuando `slides.length > 1` sin afectar a `HeroRotatingHeading`, exclusión de emblemas SVG en taxonomía cuando existe portada fotográfica (`TaxonomyCoverImage`), consola `/admin/portada` reutilizando `media:write`/`settings:manage`/`taxonomy:ratify`, y acceso a papelera de medios para `media_admin`.

## ⚖️ Consecuencias
- **Positivas**: Protección de privacidad territorial (sin EXIF/GPS), descarga ligera en redes rurales, cero duplicación binaria entre Hero y Taxonomía y base lista para almacenamiento S3/R2 sin refactor de dominio.
- **Compromisos**: Dependencia nativa `sharp`/`libvips` en imagen Docker Linux y almacenamiento controlado de hasta 4 derivados WebP por imagen.
