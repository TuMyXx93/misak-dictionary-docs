# Sistema Multimedia Escalonado, Pipeline WebP, Streaming Mismo Origen y Seguridad 🔊

La revitalización de una lengua originaria de tradición oral como el **Namtrik** exige que cada término escrito pueda **escucharse en la voz auténtica de hablantes nativos del territorio** y contemplarse en su contexto visual real. El sistema multimedia de **`Wamtɵrmarɵpik — Diccionario Misak`** (`Spec 007`, `Spec 014`, `Spec 017`, `Spec 018`, `Spec 020`, `Spec 021`, `v0.7.1`, `Spec 023`) combina privacidad territorial, eficiencia en redes móviles rurales, defensa en `7` capas y operación a `` `$0 USD` ``.

---

## 1. Propósitos Etnográficos, Límites de Carga y Desarme `WebP` (*CDR*)

Cada recurso audiovisual (`MedioCultural`) se asocia a un Sentido Léxico, una Forma Namtrik, un nodo taxonómico (`TaxonomiaMedio`) o el carrusel de portada (`HeroSlide`), cubriendo seis propósitos (`pronunciacion_lema`, `contexto_oracion`, `pregunta_dialogo`, `respuesta_dialogo`, `ilustracion_cultural`, `fotografia_territorio`).

### Validación Binaria Estricta y Re-codificación Destructiva (`Spec 017`, `Spec 023`)
- **Límites por formato (`MedioCultural.ts`)**: **`10 MiB`** para audio e imagen, **`25 MiB`** para documentos y hasta **`100 MiB`** configurable vía `MAX_VIDEO_UPLOAD_MB` para video (`25 MiB` en entornos de `512 MB RAM`).
- **Inspección de *Magic Bytes* y cierre del bypass UTF-16LE BOM (`magic-byte-validator.ts`)**:
  - `detectDangerousSignature` se ejecuta antes que `detectMimetype`, rechazando firmas ejecutables, archivos empaquetados/documentos activos y marcado web (`MZ`, `\x7fELF`, Mach-O, `PK\x03\x04`, `#!`, `%PDF-`, BOM UTF-16 `FF FE`/`FE FF`, `<!doctype`, `<html`, `<script`, `<?php`, `<svg`).
  - Los archivos MP3 crudos exigen validación de cabecera MPEG **Layer III** de `4` bytes, cerrando el bypass con payloads BOM UTF-16LE (`0xFF 0xFE`).
  - `UploadMediaUseCase.ts` normaliza `declaredMimetype`, retira `'svg'` y el respaldo `'bin'` (fallo cerrado `400`) y sanea `originalFilename`.
- **Re-codificación *CDR* `sharp` hacia `WebP`**: Toda imagen raster (`JPEG`, `PNG`, `WebP`) pasa por `ImageProcessingService` (`limitInputPixels: 40_000_000`, `.rotate()`), eliminando metadatos **EXIF/GPS/ICC/XMP** (neutralizando *polyglots* y protegiendo ubicaciones territoriales) y generando hasta `4` perfiles WebP (`thumb_320`, `card_640`, `medium_1024`, `hero_1600`, `quality: 82`, `withoutEnlargement: true`).

---

## 2. Almacenamiento Privado, Frontera HTTP Fail-Closed y Streaming Mismo Origen (`200`/`206`)

- **Adaptador Agnóstico (`IStorageService`, `ADR-0013`)**: En desarrollo local/Docker, `LocalStorageAdapter` usa `storage/media/` (con fallback de solo lectura hacia `uploads/media` únicamente con `baseDir` por defecto). En cloud, `S3StorageAdapter` opera sobre el bucket privado **`<R2_MEDIA_BUCKET>`** (`0` egress, sin acceso público directo), donde todo archivo nace en cuarentena editorial (`borrador` → **`HTTP 404`** en `/api/media/:uuid/stream` hasta su ratificación en `/admin`).
- **Streaming Mismo Origen Anti-SSRF y Allowlist Cerrada de `10` MIMEs (`Spec 020`, `Spec 023`)**:
  - Lista blanca cerrada de **`10` tipos MIME**: `audio/mpeg`, `audio/ogg`, `audio/wav`, `audio/webm`, `image/webp`, `image/jpeg`, `image/png`, `video/mp4`, `video/webm`, `video/ogg`.
  - La Pages Function `functions/api/media/[uuid]/stream.ts` (y `proxy.ts`) emite **`X-Content-Type-Options: nosniff`** en todas las respuestas (incluidos errores y *pass-through*), valida anti-SSRF en `Location` de R2 (solo `https:`, sin credenciales/puerto, `.r2.cloudflarestorage.com` o allowlist explícita) y bloquea con **`415 INVALID_MEDIA_CONTENT_TYPE`** (sin caché Edge) cualquier respuesta `200`/`206` fuera de la lista blanca.
  - En backend (`sendMediaStream.ts`, `mediaRoutes.ts`, `adminMediaRoutes.ts`), se bloquea con `415` la redirección prefirmada fuera de lista, se aplica degradación segura (`application/octet-stream`, `attachment`, `Content-Security-Policy: default-src 'none'; sandbox`, `private, no-store`) y se sanea `Content-Disposition` (máximo `180` caracteres).

---

## 3. Reproductor Auditivo, Lightbox `<dialog>` Top-Layer y ClamAV Asíncrono en CI

- **Reproductor Auditivo Resiliente (`AudioPlayerContext` + `AudioPlayButton`)**: Orquestador *single-instance*, áreas táctiles `>= 48×48 px`, `safeResetCurrentTime`, cancelación de carga, `stripInlineFormatting` en `AudioPlayButton.lema` (`Spec 022`) y región `aria-live` externa.
- **Lightbox Etnográfico Nativo `<dialog>` en *Top-Layer* (`v0.7.1`, `Spec 022`)**: `CulturalMediaLightbox` renderiza mediante `<dialog>` nativo portaleado a `document.body` (`showModal()`, `closedby="any"`, `overscroll-behavior: contain`), escapando `content-visibility: auto` de `TermList` y renderizando textos culturales mediante `<NamtrikInlineText language="namtrik" />` y `stripInlineFormatting` en `alt`.

![Visor multimedia etnográfico CulturalMediaLightbox en top-layer dialog mostrando ilustración WebP y metadatos comunitarios][shot-imagen]

- **Caché Offline Workbox Filtrada**: Restringida a `request.destination === 'image'` y `statuses: [200]`, rechazando `private` o `no-store` en `cacheWillUpdate` y excluyendo streaming `206` y previews editoriales.
- **Escaneo Antimalware Asíncrono Diario con ClamAV en CI (`Spec 023`)**: El workflow `.github/workflows/scan-media-r2.yml` (`` `$0 USD` ``) analiza diariamente (`07:00 UTC`) el prefijo `media/` de `<R2_MEDIA_BUCKET>` usando el contenedor oficial **`clamav/clamav:stable`** (en CI por lotes, no síncrono dentro del backend de `512 MB RAM`), soporta `eicar-dry-run` (sin literal en Git) y aísla detecciones en `quarantine/<TS>/` + `.forensic.json` verificando `head-object` antes de `rm`, con regla sugerida de `90` días y **`0` escrituras en Neon**.

---

[shot-imagen]: https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/11.imagen.webp?v=0.9.0
