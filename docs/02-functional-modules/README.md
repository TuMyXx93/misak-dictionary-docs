# Módulos Funcionales y Experiencia de Usuario ✨

Esta sección documenta el alcance funcional, los flujos de interacción y las capacidades de producto de **`Wamtɵrmarɵpik — Diccionario Misak`** (`v0.8.0`), divididos entre la **Experiencia Pública Comunitaria** y el **Sistema de Gobierno Editorial**, integrando evidencias visuales verificadas de la plataforma.

---

## 🗺️ Mapa de Módulos Funcionales

| Módulo Funcional | Documento Detallado | Ámbito | Resumen de Capacidades (`v0.8.0`) |
| :--- | :--- | :---: | :--- |
| **1. Taxonomía Semántica y Modelo Léxico** | **[`semantic-taxonomy-and-lexicon.md`](semantic-taxonomy-and-lexicon.md)** | Público & Editorial | Espiral polar `C¹` Hermite, `76` nodos recursivos (`C1`–`C6`), `6` *Home Slots* dinámicos y `1.671` sentidos / `1.789` formas Namtrik reconciliadas *in-place*. |
| **2. Buscador Global Híbrido y UX Multinivel** | **[`hybrid-search-and-ux.md`](hybrid-search-and-ux.md)** | Público & Editorial | Fusión RRF con `1.960`+ equivalencias, `resultKey`, tipografía `Andika` (`Namtrik > Castellano`), `<NamtrikInlineText />`, `<ScientificName />` y vistas móviles. |
| **3. Catálogo Dinámico de Abreviaturas Gramaticales** | **[`abbreviations-and-grammar.md`](abbreviations-and-grammar.md)** | Público & Editorial | Las `46` abreviaturas oficiales del Equipo Lingüístico Misak en cursiva lexicográfica accesible (`AbbreviationBadge`) y gestión protegida `409`. |
| **4. Experiencia Multimedia y Modo Offline** | **[`cultural-media-experience.md`](cultural-media-experience.md)** | Público & Editorial | Pipeline `sharp` WebP sin EXIF/GPS, streaming mismo origen `200`/`206` anti-SSRF, Lightbox `<dialog>` *top-layer*, audio móvil resiliente y Workbox `image`-only. |
| **5. Gobierno Editorial y Flujo de Ratificación** | **[`editorial-governance-workflow.md`](editorial-governance-workflow.md)** | Editorial (RBAC) | Portada `/admin/portada`, interruptor `PUBLIC_ACCESS_ENABLED`, sesiones CAS resilientes (`15 s`), ratificación con OCC `version` y temas Claro/Oscuro. |

---

## 🔄 Flujo General de Valor en la Plataforma (`v0.8.0`)

```mermaid
flowchart LR
    subgraph Comunidad["🌍 Experiencia Pública (PWA Offline-First · Andika)"]
        Hero["Portada Limpia\n& Espiral Polar C¹"]
        Search["Buscador Global Híbrido\n(⌘K / Lupa Persistente)"]
        Tree["Exploración Territorial\n(C1..C6 · Portadas WebP)"]
        Card["Ficha Léxica Multiforma\n(Audio, Lightbox Top-Layer, Cursivas)"]
    end

    subgraph Gobernanza["🏛️ Gobierno Editorial (Equipo Lingüístico & Cabildo)"]
        Editor["Edición Multiforma, Portada\n& Control Acceso Público"]
        Review["Ratificación Cultural\nIndependiente (4 Ojos / OCC)"]
        Audit["Trazabilidad Inmutable\n& Protección 409 Conflict"]
    end

    Editor --> Review
    Review -->|"Contenido Ratificado"| Tree
    Review -->|"Slides Ratificados"| Hero
    Review -->|"Indexación Híbrida"| Search
    Hero --> Tree
    Search -->|"Deep Linking Anti-CLS"| Card
    Tree --> Card
    Review --> Audit
```
