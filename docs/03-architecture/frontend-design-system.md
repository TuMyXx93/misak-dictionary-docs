# Arquitectura Frontend, Sistema de Diseño y PWA 🎨

La aplicación cliente (`apps/web-client`) es una **Progressive Web App (PWA)** desarrollada con **React 19.2**, **Vite 7.3**, **TailwindCSS 4.2** (`Lightning CSS`) y **Framer Motion 12.35**, diseñada bajo principios *mobile-first*, accesibilidad **WCAG 2.2 AA/AAA** y fidelidad cultural Misak.

---

## 1. Arquitectura de Capas y Aislamiento de Bundles en el Cliente

```mermaid
graph TD
    Router["Enrutador Declarativo (React Router 7)\n[Code Splitting por Ruta]"] --> PublicScope["Ámbito Público (.misak-public-scope)\nLienzo Territorial Oscuro #000000"]
    Router --> AdminScope["Ámbito Editorial (.misak-admin-scope)\nChunk 'admin' Aislado · Temas Claro/Oscuro/Sistema"]

    PublicScope --> Sections["Portada Scrollytelling\n(Hero 2D, Video, Metáfora, Símbolos 3D, Créditos)"]
    PublicScope --> Catalog["Explorador Taxonómico Multinivel\n(Campos → Subcampos → Microcampos → Subniveles)"]
    PublicScope --> GlobalSearch["Buscador Global Híbrido <dialog>\n+ Lupa Flotante Persistente (FabAnchor)"]
    PublicScope --> MediaUI["Reproductor Single-Instance\n+ Lightbox Etnográfico WAI-ARIA"]

    AdminScope --> SenseEditor["Editor Multiforma de Sentidos\n+ Gestor In-Situ de 41 Abreviaturas"]
    AdminScope --> TaxManager["Gestor de Árbol Taxonómico\n(Protección 409 Conflict)"]
    AdminScope --> GovernanceUI["Consola de Ratificación por Lote,\nPapelera, Usuarios y Auditoría"]
```

### Estrategia de Empaquetado y Rendimiento
- **Separación de Chunks (`vendor`, `animations`, `admin`)**: Todo el código del espacio administrativo (`/admin/*`) se compila en un paquete independiente y se excluye del precache del Service Worker. Un habitante o estudiante que consulta el diccionario desde su teléfono móvil jamás descarga el peso de las herramientas de administración.
- **Compilación CSS Unificada (`TailwindCSS 4` + `Lightning CSS`)**: Configuración *CSS-first* mediante directivas `@theme` compiladas directamente hacia la línea base de navegadores modernos (`BROWSER_BASELINE`), minimizando el tamaño de hojas de estilo.

---

## 2. Sistema de Diseño Cultural y Tokens Visuales

### 2.1 Ámbito Público Curado (`.misak-public-scope`)
Inspirado en los cuatro colores sagrados de la Bandera Misak (1980) y la indumentaria tradicional:
- **Primario / Interacción**: Magenta Misak (`#E52D6D` / hover accesible `#C41E58`).
- **Secundario / Estructura**: Azul Misak (`#0055AA`).
- **Jerarquía Tipográfica**: Blanco Puro (`#FFFFFF`, contraste `21:1` AAA para todos los títulos `h1`, `h2`, `h3` mediante el componente canónico `<SectionHeading />`).
- **Lienzo Territorial**: Negro Puro (`#000000`) con superficies elevadas `#07090D` y `#141820`.
- **Componentes de Identidad**: `<MisakWordmark />` (renderizado normativo de `Wamtɵrmarɵpik`), `<MisakBandStripe />` (cinta tejida cuatricolor) y `<MisakBrandEmblem />` (emblemas oficiales en WebP con respaldo PNG).

### 2.2 Ámbito Editorial Administrativo (`.misak-admin-scope`)
Pensado para jornadas extensas de trabajo lexicográfico por parte del Equipo Lingüístico:
- Soporta modos **Claro**, **Oscuro** y **Sincronizado con el Sistema**, con inicialización temprana antes del primer pintado de pantalla (*anti-FOUC*) y contraste validado según **WCAG 2.2 AA**.

### 2.3 Armonización Tipográfica Compuesta (`Spline Sans` + `Noto Sans`)
- **Titulares y Marca**: `Spline Sans` (`700 Bold`).
- **Cuerpo Lexicográfico**: `Noto Sans`.
- **Resolución del Grafema `ɵ` (`U+0275`)**: Mediante `@font-face` compuesto con `unicode-range: U+019F, U+0259, U+0268, U+0275, U+028A` y `size-adjust: 96%`, los glifos extendidos del alfabeto Namtrik se toman de `Noto Sans` ajustados exactamente a la geometría de `Spline Sans`, erradicando cualquier salto visual a fuentes del sistema operativo.

---

## 3. Arquitectura PWA Offline-First (Workbox 7)

- **Manifiesto Instalable**: Identidad oficial **`Wamtɵrmarɵpik — Diccionario Misak`** (`short_name: "Diccionario Misak"`), color de tema `#000000` e iconos binarios adaptativos (`any` y `maskable`) generados con la paleta oficial Misak.
- **Caché de Tipografías y Activos Estáticos (`CacheFirst`)**: Garantiza que la interfaz y las fuentes que contienen el grafema `ɵ` estén disponibles sin conexión desde la primera visita.
- **Caché de Medios Culturales (`misak-cultural-media-cache`)**: Almacena localmente hasta 150 grabaciones de pronunciación e ilustraciones culturales consultadas (incluyendo respuestas parciales de streaming `HTTP 206`), permitiendo su reproducción offline en zonas rurales.
