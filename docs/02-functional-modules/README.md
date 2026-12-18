# Módulos Funcionales y Experiencia de Usuario ✨

Esta sección documenta el alcance funcional, los flujos de interacción y las capacidades de producto de **`Wamtɵrmarɵpik — Diccionario Misak`** (`v0.9.0`), divididos entre la **Experiencia Pública Comunitaria** y el **Sistema de Gobierno Editorial**, integrando evidencias visuales verificadas de la plataforma.

---

## 🗺️ Mapa de Módulos Funcionales

| Módulo Funcional | Documento Detallado | Ámbito | Resumen de Capacidades (`v0.9.0`) |
| :--- | :--- | :---: | :--- |
| **1. Taxonomía Semántica y Modelo Léxico** | **[`semantic-taxonomy-and-lexicon.md`](semantic-taxonomy-and-lexicon.md)** | Público & Editorial | Espiral polar `C¹` Hermite, `76` nodos (`C1`–`C6`), `6` *Home Slots* dinámicos, `1.671` sentidos / `1.789` formas, preservación OOXML `<b/>`/`<i/>` (`C7`+) y cotas anti-*ZIP bomb*. |
| **2. Buscador Global Híbrido y UX Multinivel** | **[`hybrid-search-and-ux.md`](hybrid-search-and-ux.md)** | Público & Editorial | Fusión RRF (`1.960`+ equiv.) compatible con formato inline (`0` migraciones SQL, GIN intactos), `<NamtrikInlineText language="namtrik" \| "spanish" />`, `stripInlineFormatting` y `TermRow` móvil (`>= 1.25×`). |
| **3. Catálogo Dinámico de Abreviaturas Gramaticales** | **[`abbreviations-and-grammar.md`](abbreviations-and-grammar.md)** | Público & Editorial | Las `46` abreviaturas oficiales del Equipo Lingüístico Misak en cursiva lexicográfica accesible (`AbbreviationBadge`) y gestión protegida `409`. |
| **4. Experiencia Multimedia y Modo Offline** | **[`cultural-media-experience.md`](cultural-media-experience.md)** | Público & Editorial | Límites por formato, `detectDangerousSignature` + MPEG Layer III (`4` bytes), CDR WebP `sharp`, allowlist `10` MIMEs + `415` fail-closed, Lightbox `<dialog>` *top-layer* y escaneo ClamAV diario en CI. |
| **5. Gobierno Editorial y Flujo de Ratificación** | **[`editorial-governance-workflow.md`](editorial-governance-workflow.md)** | Editorial (RBAC) | Portada `/admin/portada`, micro-barra editorial accesible (`CampoNamtrik` `none \| italic \| full`), `PUBLIC_ACCESS_ENABLED`, sesiones CAS (`15 s`) y gestión ante alertas ClamAV (`0` escrituras Neon). |

---

## 🔄 Flujo General de Valor en la Plataforma (`v0.9.0`)

```mermaid
flowchart LR
    subgraph Comunidad["🌍 Experiencia Pública (PWA Offline-First · Andika)"]
        Hero["Portada Limpia\n& Espiral Polar C¹"]
        Search["Buscador Global Híbrido\n(⌘K / Lupa Persistente)"]
        Tree["Exploración Territorial\n(C1..C6 · Portadas WebP)"]
        Card["Ficha Léxica Multiforma\n(Audio, Lightbox Top-Layer, Formato Inline)"]
    end

    subgraph Gobernanza["🏛️ Gobierno Editorial (Equipo Lingüístico & Cabildo)"]
        Editor["Edición Multiforma, Micro-Barra\n& Control Acceso Público"]
        Review["Ratificación Cultural\nIndependiente (4 Ojos / OCC)"]
        Audit["Trazabilidad Inmutable\n& Protección 7 Capas"]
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
