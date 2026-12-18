# Arquitectura Frontend, Sistema de Diseño y PWA 🎨

La aplicación cliente (`apps/web-client`) es una **Progressive Web App (PWA)** desarrollada con **React `19.2`**, **Vite `8.3` (`Rolldown` + `Oxc`)**, **TailwindCSS `4.2` (`Lightning CSS`)**, **React Router `7.13`** y **Framer Motion `12.35`**, diseñada bajo principios *mobile-first*, accesibilidad **WCAG 2.2 AA/AAA** y fidelidad cultural Misak (`v0.9.0`).

---

## 1. Arquitectura de Capas, Scroll en Documento Raíz y Chunks Aislados

```mermaid
graph TD
    Root["RootLayout + ScrollRestoration + route.lazy"] --> PublicScope["PublicLayout (.misak-public-scope)\nScroll nativo en window · Lienzo #000000"]
    Root --> AdminScope["AdminLayout (.misak-admin-scope)\n4 Chunks Admin Aislados · Temas Claro/Oscuro/Sistema"]

    PublicScope --> Sections["Portada en Flujo Documental\n(Hero Limpio, Espiral Polar C¹, Video, Símbolos 3D, Créditos)"]
    PublicScope --> Catalog["Explorador Taxonómico C1..C6\n(Portadas WebP + TermList content-visibility: auto)"]
    PublicScope --> GlobalSearch["Buscador Global dialog nativo + FabAnchor\n(NamtrikInlineText dual + ScientificName)"]
    PublicScope --> MediaUI["AudioPlayerContext + CulturalMediaLightbox\n(dialog Top-Layer createPortal)"]

    AdminScope --> PortadaAdmin["/admin/portada & /admin/taxonomia\n(HeroSlides, HomeSlots, Curación Cruzada)"]
    AdminScope --> EditorialAdmin["/admin/sentidos, /admin/medios & /admin/revision\n(Micro-barra CampoNamtrik, 46 Abreviaturas, Cola Hero)"]
    AdminScope --> GovAdmin["/admin/usuarios, /admin/papelera, /admin/ajustes\n(PUBLIC_ACCESS_ENABLED, Auditoría Inmutable)"]
```

### Estrategia de Empaquetado y Navegación (`ADR-0011`, `ADR-0015`)
- **Bundle Inicial Optimizado (`81.28 kB` / `24.40 kB` gzip, `-65.66 %`)**: `rolldownOptions.output.codeSplitting.groups` separa `vendor`, `animations` y `4` chunks administrativos independientes (`admin`, `admin-editorial`, `admin-home`, `admin-media-governance`), excluidos del precache Workbox.
- **Scroll Único y Píldora GPU**: Sin *scroll-snap* ni contenedores internos scrollable; `PublicHeader` usa `inert` al ocultarse y desliza una píldora activa FLIP (`layoutId`) sin CLS horizontal, mientras `HomeHeader` aísla el scroll-spy multi-observador sin re-renderizar secciones.

---

## 2. Sistema de Diseño Cultural, Tipografía `Andika`, Formato Inline y Espiral `C¹`

### 2.1 Paleta Oficial, Escudo Sin Recorte y Hero Limpio (`Spec 017`, `Spec 021`)
- **4 Colores Sagrados**: Magenta `#E52D6D`, Azul `#0055AA`, Blanco `#FFFFFF` (`21:1` AAA en titulares) y Negro `#000000` (con `#07090D` y `#141820`), y temas Claro/Oscuro/Sistema *anti-FOUC* en `.misak-admin-scope`.
- **Escudo Oficial Sin Recorte**: Activos regenerados en `escudo-misak.{png,webp}`, `favicon.ico`, `apple-touch-icon.png` e íconos PWA (`any` y `maskable` con `18 %` de zona segura, retirando `icon.svg`).
- **Hero Minimalista y Título Unificado**: `<title>` y regiones `aria-live` usan `Wamtɵrmarɵpik – Diccionario`, suprimiendo `"Misak"` en el rotador del Hero y retirando los puntos paginadores para conservar únicamente `3` controles accesibles (*Anterior*, *Pausar/Reanudar*, *Siguiente*) + anuncio SR cuando `slides.length > 1`.

### 2.2 Tipografía `Andika` WOFF2-Only y Motor Dual Inline (`ADR-0016`, `Spec 022`)
- **Cero dependencias externas y `0 B` extra en fuentes**: Retiro de `Spline Sans` y de `MisakNamtrikHarmony`; autoalojamiento estricto de **`8` archivos `.woff2`** de **`Andika`** (`@fontsource/andika`: `latin` + `latin-ext`, `400`/`700` normal e itálica, `408.08 KiB` en precache, `0` `.woff`, CSP `font-src 'self'`) con cobertura nativa para `ɵ` (`U+0275`) y `Ɵ` (`U+019F`).
- **Motor Dual `<NamtrikInlineText language="namtrik" | "spanish" />` (`Spec 022`)**: Renderiza `**negrita**` (`font-bold` `700`), `_cursiva_` (`italic`) y `**_negrita+cursiva_**` (`0` `dangerouslySetInnerHTML`, `0` dependencias WYSIWYG), distinguiendo `<i lang="gum">` (con `Guambía` en redonda) y limpiando delimitadores vía `stripInlineFormatting` en atributos accesibles (`aria-label`, `alt`, `AudioPlayButton.lema`).
- **Refinamiento `TermRow.tsx` Móvil y Micro-Barra `/admin`**: `TermRow.tsx` presenta la glosa castellana en `text-base sm:text-lg font-semibold` preservando proporción `Namtrik / Castellano >= 1.25×` y divisor horizontal en `1` columna móvil anulado en escritorio; `/admin` integra `CampoNamtrik` (`none | italic | full`, `role="toolbar"`, `>= 44px`, `Ctrl/Cmd+B`/`I`, vista previa `aria-live`). `<ScientificName />` envuelve `nombreCientifico` en `<i lang="la">`.

### 2.3 Espiral de Cosmovisión Misak Polar `C¹` (`misakSpiralLayout.ts`)
- Trazado horario desde el centro hacia afuera (`Ya → Ya tul → Tra tul → Kau ushamera → Tusrmera → Namui nu pirɵ`, extensible a `N > 6`) por interpolación polar `C¹` monótona (Hermite / Fritsch-Carlson sobre `ρ(θ)`, muestreo `~3.5°`, `0.0 px` de desvío nodal, `rx <= 1.55 · ry`) sin bucles GPU infinitos.

---

## 3. PWA Workbox Filtrada, Top-Layer y Pantallas de Contingencia

- **Workbox 7.4 `image`-only (`ADR-0015`, `v0.7.1`)**: `runtimeCaching` opera únicamente sobre `request.destination === 'image'` y `statuses: [200]` (`CacheFirst` con `&h=`, `StaleWhileRevalidate` sin `&h=`), con `cacheWillUpdate` rechazando `private`/`no-store` y excluyendo streaming audio/video `206`, `/api/admin/*` y `X-Misak-Preview: 1`.
- **Lightbox `<dialog>` *Top-Layer* (`v0.7.1`)**: `CulturalMediaLightbox` se portalea a `document.body` (`showModal()`, `overscroll-behavior: contain`) coexistiendo sin recortes con `content-visibility: auto` en `TermList`.
- **Acceso Público Restringido**: Ante `503 PUBLIC_ACCESS_RESTRICTED`, `PublicRestrictedScreen` presenta un estado institucional accesible **WCAG 2.2 AA** con opción de vista previa editorial autenticada.
