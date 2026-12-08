# Sistema Multimedia Escalonado, Pipeline WebP y Streaming Mismo Origen 🔊

La revitalización de una lengua originaria de tradición oral como el **Namtrik** exige que cada término escrito pueda **escucharse en la voz auténtica de hablantes nativos del territorio** y contemplarse en su contexto visual real. El sistema multimedia de **`Wamtɵrmarɵpik — Diccionario Misak`** (`Spec 007`, `Spec 014`, `Spec 017`, `Spec 018`, `Spec 020`, `Spec 021`, `v0.7.1`) combina privacidad territorial, eficiencia en redes móviles rurales y operación a `` `$0 USD` ``.

---

## 1. Propósitos Etnográficos y Pipeline `WebP` (`sharp`)

Cada recurso audiovisual (`MedioCultural`) se asocia con precisión a un Sentido Léxico, una Forma Namtrik, un nodo taxonómico (`TaxonomiaMedio`) o el carrusel de portada (`HeroSlide`), cubriendo seis propósitos definidos:

1. **Pronunciación de Lema (`pronunciacion_lema`)**: Grabación clara de la forma léxica en Namtrik (incluyendo sus variantes `V. 1..3`, preservadas durante reingestas mediante reconciliación *in-place* de `FormaNamtrik`).
2. **Oración de Contexto (`contexto_oracion`)**: Lectura hablada de la frase contextual en Namtrik.
3. **Diálogo — Pregunta / Saludo (`pregunta_dialogo`)** y **Réplica (`respuesta_dialogo`)**.
4. **Ilustración Cultural (`ilustracion_cultural`)** y **Fotografía de Territorio (`fotografia_territorio`)**.

### Procesamiento Seguro de Imágenes (`Spec 017`, `ADR-0012`)
- **Validación Binaria y Bloqueo SVG**: `MagicByteValidator` verifica cabeceras binarias reales en el servidor y bloquea explícitamente `image/svg+xml` en cargas del DAM.
- **Saneamiento `sharp` WebP**: Toda imagen raster (`JPEG`, `PNG`, `WebP`) se normaliza con `limitInputPixels: 40_000_000`, auto-rotación `.rotate()`, **eliminación completa de metadatos EXIF/GPS/IPTC** (protegiendo ubicaciones comunitarias) y generación secuencial de hasta **4 perfiles WebP** (`thumb_320`, `card_640`, `medium_1024`, `hero_1600`, `quality: 82`, `withoutEnlargement: true`) sin ampliar imágenes pequeñas.

---

## 2. Almacenamiento Agnóstico (`storage/media` y R2 Privado) y Streaming Mismo Origen (`200`/`206`)

- **Adaptador Agnóstico (`IStorageService`, `ADR-0013`)**:
  - En desarrollo local / Docker, `LocalStorageAdapter` persiste los activos por claves POSIX UUIDv4 bajo `storage/media/` (con fallback de solo lectura hacia `uploads/media` únicamente cuando usa `baseDir` por defecto, alineado al volumen Docker `media_data`).
  - En despliegue cloud, `S3StorageAdapter` opera sobre el bucket privado **`<R2_MEDIA_BUCKET>`** en Cloudflare R2 (`0` egress, sin acceso público directo).
- **Streaming en Mismo Origen Anti-SSRF (`functions/api/media/[uuid]/stream.ts`, `ADR-0015`)**:
  - `GET /api/media/:uuid/stream` sirve exclusivamente medios en estado `ratificado` (`404` homogéneo para borradores o papelera), apoyado en la consulta liviana `findByUuidForStream()` y `RatifiedMediaMetaCache` (`60 s`).
  - La Pages Function en el borde resuelve las redirecciones `302` hacia R2 validando anti-SSRF en `Location` (solo `https:`, sin credenciales ni puertos personalizados, sufijo `.r2.cloudflarestorage.com` o allowlist explícita), reenviando únicamente `Range`/`If-Range`/`If-None-Match` (nunca cookies ni secretos de borde) y entregando **`HTTP 200` / `206 Partial Content`** en el mismo origen con variantes `?v=<perfil>` y `?h=<hash8>` (`ETag`/`304`).

---

## 3. Reproductor Auditivo Móvil, Lightbox `<dialog>` Top-Layer y Workbox

- **Reproductor Auditivo Resiliente (`AudioPlayerContext` + `AudioPlayButton`)**:
  - Orquestador *single-instance* (al pulsar un audio detiene cualquier otro en reproducción), áreas táctiles `>= 48×48 px`, gestión segura de `safeResetCurrentTime` y cancelación de carga en móviles, manejo explícito de promesas `play()` y región `aria-live` externa.
- **Lightbox Etnográfico Nativo `<dialog>` en *Top-Layer* (`v0.7.1`)**:
  - `CulturalMediaLightbox` renderiza mediante `<dialog>` nativo portaleado a `document.body` (`showModal()`, `closedby="any"`, `overscroll-behavior: contain` sin mutar `document.body.style.overflow`), escapando de la contención `content-visibility: auto` de `TermList` y mostrando el recurso (`medium_1024` / `hero_1600`) junto con su autoría y licencia comunitaria Misak.

![Visor multimedia etnográfico CulturalMediaLightbox en top-layer dialog mostrando ilustración WebP y metadatos comunitarios][shot-imagen]

- **Caché Offline Rural Filtrada (Workbox 7.4)**:
  - Las reglas de runtime se restringen exclusivamente a `request.destination === 'image'` y `statuses: [200]` (`CacheFirst` con `&h=` y `StaleWhileRevalidate` sin `&h=`), con `cacheWillUpdate` rechazando cualquier respuesta `private` o `no-store` y excluyendo de raíz el streaming de audio/video `206` y los previews editoriales (`/api/admin/medios/*/stream`).

---

[shot-imagen]: https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/11.imagen.webp?v=0.8.0
