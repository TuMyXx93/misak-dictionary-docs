# Módulos Funcionales y Experiencia de Usuario ✨

Esta sección documenta el alcance funcional, los flujos de interacción y las capacidades de producto de **`Wamtɵrmarɵpik — Diccionario Misak`** (`v0.5.0-alpha.0`), divididos entre la **Experiencia Pública Comunitaria** y el **Sistema de Gobierno Editorial**.

---

## 🗺️ Mapa de Módulos Funcionales

| Módulo Funcional | Documento Detallado | Ámbito | Resumen de Capacidades |
| :--- | :--- | :---: | :--- |
| **1. Taxonomía Semántica y Modelo Léxico** | **[`semantic-taxonomy-and-lexicon.md`](semantic-taxonomy-and-lexicon.md)** | Público & Editorial | Navegación territorial por `65` nodos recursivos (`C1..C4`), `7` Home Slots y modelo canónico `Sentido + Formas` (`1.351` sentidos y `1.451` formas Namtrik). |
| **2. Buscador Global Híbrido y UX Multinivel** | **[`hybrid-search-and-ux.md`](hybrid-search-and-ux.md)** | Público & Editorial | Búsqueda instantánea (`>= 1` carácter) con fusión RRF, matriz de `1.633` equivalencias, modal `<dialog>`, lupa flotante persistente, modo *Keyboard Geek* y *Deep Linking* anti-CLS. |
| **3. Catálogo Dinámico de Abreviaturas Gramaticales** | **[`abbreviations-and-grammar.md`](abbreviations-and-grammar.md)** | Público & Editorial | Las `41` abreviaturas oficiales del Equipo Lingüístico Misak, insignias interactivas accesibles (`AbbreviationBadge`) y gestión dinámica protegida. |
| **4. Experiencia Multimedia y Modo Offline** | **[`cultural-media-experience.md`](cultural-media-experience.md)** | Público & Editorial | Pronunciaciones en audio nativo (*single-instance*), streaming adaptativo para zonas rurales, visor etnográfico accesible y caché PWA offline. |
| **5. Gobierno Editorial y Flujo de Ratificación** | **[`editorial-governance-workflow.md`](editorial-governance-workflow.md)** | Editorial (RBAC) | Separación de funciones, editor multiforma, ratificación individual y en lote, árbol taxonómico protegido, papelera y auditoría inmutable. |

---

## 🔄 Flujo General de Valor en la Plataforma

```mermaid
flowchart LR
    subgraph Comunidad["🌍 Experiencia Pública (PWA Offline-First)"]
        Hero["Portada Scrollytelling\n& Constelación 2D"]
        Search["Buscador Global Híbrido\n(⌘K / Lupa Persistente)"]
        Tree["Exploración Territorial\n(Campos → Subcampos → Microcampos)"]
        Card["Ficha Léxica Multiforma\n(Audio, Abreviaturas, Variantes)"]
    end

    subgraph Gobernanza["🏛️ Gobierno Editorial (Equipo Lingüístico & Cabildo)"]
        Editor["Edición Multiforma\n& Curaduría Multimedia"]
        Review["Revisión y Ratificación\nCultural Independiente"]
        Audit["Trazabilidad Inmutable\n& Protección Patrimonial"]
    end

    Editor --> Review
    Review -->|"Contenido Ratificado"| Tree
    Review -->|"Indexación Híbrida"| Search
    Hero --> Tree
    Search -->|"Deep Linking Anti-CLS"| Card
    Tree --> Card
    Review --> Audit
```
