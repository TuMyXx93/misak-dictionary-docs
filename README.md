# Wamtɵrmarɵpik — Diccionario Misak 🌄

<p align="center">
  <a href="https://github.com/TuMyXx93/misak-dictionary-docs">
    <img src="https://img.shields.io/badge/Status-v0.5.0--alpha.0-brightgreen?style=for-the-badge&logo=github" alt="Status v0.5.0-alpha.0" />
  </a>
  <a href="docs/03-architecture/README.md">
    <img src="https://img.shields.io/badge/Architecture-Clean_Architecture_+_SDD-0055AA?style=for-the-badge&logo=diagramsdotnet" alt="Architecture" />
  </a>
  <a href="docs/01-executive-reports/quality-and-accessibility-kpis.md">
    <img src="https://img.shields.io/badge/Tests-994_Unit_+_13_Integration_PASS-E52D6D?style=for-the-badge&logo=vitest" alt="Tests" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/Patrimonio-Pueblo_Misak_(Guambia)-000000?style=for-the-badge" alt="Patrimonio Colectivo Misak" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-5.9-3178C6.svg?style=flat-square&logo=typescript" alt="TypeScript 5.9" />
  <img src="https://img.shields.io/badge/React-19.2-61DAFB.svg?style=flat-square&logo=react" alt="React 19.2" />
  <img src="https://img.shields.io/badge/Vite-7.3-646CFF.svg?style=flat-square&logo=vite" alt="Vite 7.3" />
  <img src="https://img.shields.io/badge/TailwindCSS-4.2-06B6D4.svg?style=flat-square&logo=tailwindcss" alt="TailwindCSS 4.2" />
  <img src="https://img.shields.io/badge/Fastify-5.8-000000.svg?style=flat-square&logo=fastify" alt="Fastify 5.8" />
  <img src="https://img.shields.io/badge/Prisma-7.4-2D3748.svg?style=flat-square&logo=prisma" alt="Prisma 7.4" />
  <img src="https://img.shields.io/badge/PostgreSQL-18.6_+_pgvector-4169E1.svg?style=flat-square&logo=postgresql" alt="PostgreSQL 18.6" />
  <img src="https://img.shields.io/badge/Node.js-24.15_LTS-339933.svg?style=flat-square&logo=nodedotjs" alt="Node 24.15 LTS" />
  <img src="https://img.shields.io/badge/pnpm-10.20-F69220.svg?style=flat-square&logo=pnpm" alt="pnpm 10.20" />
  <img src="https://img.shields.io/badge/Biome-2.4-60A5FA.svg?style=flat-square&logo=biome" alt="Biome 2.4" />
</p>

> **Plataforma digital bilingüe (`Namtrik – Castellano`) dedicada a la preservación lingüística, la navegación semántica territorial y el gobierno editorial soberano del patrimonio léxico y audiovisual del Pueblo Indígena Misak (Resguardo de Guambia, Cauca, Colombia).**

---

## 📌 Propósito de Este Repositorio Público (`misak-dictionary-docs`)

> [!NOTE]
> Este repositorio aloja la **documentación ejecutiva oficial, informes de avance laboral, especificaciones funcionales, registros de decisiones arquitectónicas (`ADR-0001`..`ADR-0008`) y el Hub de Contexto "AI-Ready"** de **`Wamtɵrmarɵpik — Diccionario Misak`**.  
> El código fuente propietario, la infraestructura interna y los volcados brutos del corpus se gestionan en un repositorio privado bajo estricta política de confidencialidad (**Zero-Leak Policy**) y salvaguarda del patrimonio colectivo del **Pueblo Misak**.

---

## 📸 Vista Previa de la Plataforma

<p align="center">
  <b>🖥️ Portada Territorial Scrollytelling y Constelación Semántica Namtrik</b>
</p>
<p align="center">
  <img src="https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/1.home.webp" width="85%" alt="Wamtɵrmarɵpik — Diccionario Misak - Vista Principal" />
</p>

---

## 📊 Indicadores Consolidados del Ecosistema (`v0.5.0-alpha.0`)

| Dimensión del Proyecto | Indicador Verificado | Detalle Ejecutivo |
| :--- | :--- | :--- |
| **Taxonomía Semántica (`v1`)** | **`65` nodos recursivos + `7` Home Slots** | `4` Campos Semánticos activos (*Ya*, *Ya tul*, *Tra tul*, *Kau ushamera*), `18` Subcampos y `43` Microcampos/Subniveles + `3` campos en preparación (*Namui Nu Pirɵ*, *Namui Nu Isuik*, *Srɵ Wammera*). |
| **Corpus Léxico Canónico (`v1`)** | **`1.351` sentidos · `1.451` formas Namtrik** | Modelo **`Sentido + Formas`** (`ADR-0003`) con variantes (`V. 1..3`), homónimos, neologismos, nombres científicos biológicos y entradas dialógicas. |
| **Matriz de Equivalencias Bilingüe** | **`1.633` equivalencias indexadas** | Conexión simétrica `Namtrik ↔ Castellano` por glosa directa, sub-acepción, núcleo nominal, raíz morfológica y afinidad cultural (`ADR-0008`). |
| **Catálogo Gramatical Oficial** | **`41` abreviaturas lingüísticas** | Normalizadas desde el documento oficial del **Equipo Lingüístico Misak**, con insignias interactivas accesibles y gestión dinámica protegida. |
| **Pruebas Automatizadas (Vitest 4)** | **`994` tests unitarios (`138` suites) + `13` integración** | `554` tests frontend (`77` suites) + `440` tests backend (`61` suites) + suite PostgreSQL 18 real de ranking cultural (`100% PASS`). |
| **Especificaciones SDD Completadas** | **`12` Specs (`Spec 001` – `Spec 012 v0.3.0`)** | Requisitos en sintaxis EARS, aceptación Gherkin, 8 ADRs canónicos y puertas de calidad automatizadas. |
| **Identidad Visual y Accesibilidad** | **WCAG 2.2 AA / AAA (`21:1` en titulares)** | Paleta oficial de los 4 colores sagrados Misak (`#E52D6D`, `#0055AA`, `#FFFFFF`, `#000000`) y pila tipográfica compuesta para el grafema **`ɵ` (`U+0275`)**. |

---

## 🧭 Arquitectura Documental del Repositorio

Explora cada sección según tu rol o necesidad (informes ejecutivos, evaluación funcional, arquitectura de sistemas o integración con agentes de IA):

### 1. 🧠 [Hub de Contexto "AI-Ready" e Identidad del Equipo Lingüístico](docs/00-ai-context/README.md)
*(Insumo estructurado para conectar con otros chats de IA y sesiones de investigación de marca)*
- 📖 **[Identidad del Proyecto, Cosmovisión y Glosario Canónico](docs/00-ai-context/project-identity-and-glossary.md)** — Significado de *Wamtɵrmarɵpik*, *Namui Wam*, *Nupirau*, *Nuisuik* y los 7 campos semánticos.
- 🎨 **[Canon Visual, Simbólico y Tipográfico Oficial](docs/00-ai-context/visual-and-typographic-canon.md)** — Los 4 colores sagrados Misak, historia de la Bandera (1980) y el Escudo *Nuisuik* (1988), y armonización del grafema `ɵ` (`U+0275`).
- 🎯 **[Dossier Estratégico: Creación del Logo del Equipo Lingüístico Misak](docs/00-ai-context/linguistic-team-brand-brief.md)** — Brief integral (valores, semiótica en espiral, tejido *pɵrtsi*, grafema `ɵ` y especificaciones técnicas) para diseñar el tercer emblema de la galería oficial.

### 2. 📊 [Informes Ejecutivos y Avances Laborales](docs/01-executive-reports/README.md)
- 📌 **[Estado Ejecutivo Consolidado (`v0.5.0-alpha.0`)](docs/01-executive-reports/current-state-v0.5.0.md)** — Los 9 grandes logros en operación y resumen de métricas.
- 🏛️ **[Bitácora de Hitos SDD (`Spec 001` a `Spec 012 v0.3.0`)](docs/01-executive-reports/sdd-milestones-log.md)** — Trazabilidad ejecutiva de cada especificación entregada.
- 🧪 **[Indicadores de Calidad, Accesibilidad y Soberanía (KPIs)](docs/01-executive-reports/quality-and-accessibility-kpis.md)** — Cobertura de pruebas, WCAG 2.2, PWA rural y Principios CARE.

### 3. ✨ [Módulos Funcionales y Experiencia de Usuario](docs/02-functional-modules/README.md)
- 🌿 **[Taxonomía Semántica Recursiva y Modelo «Sentido + Formas»](docs/02-functional-modules/semantic-taxonomy-and-lexicon.md)** — Organización territorial de los `65` nodos y `1.351` sentidos.
- 🔍 **[Buscador Global Híbrido Multinivel y UX Mobile/Desktop](docs/02-functional-modules/hybrid-search-and-ux.md)** — Fusión RRF, modal `<dialog>`, lupa flotante con persistencia canónica (`FabAnchor`), suite *Keyboard Geek* y *Deep Linking* anti-CLS.
- 📖 **[Catálogo Dinámico de las 41 Abreviaturas Gramaticales](docs/02-functional-modules/abbreviations-and-grammar.md)** — Clasificación lingüística oficial e insignias interactivas.
- 🔊 **[Sistema Multimedia Escalonado y Experiencia Offline Rural](docs/02-functional-modules/cultural-media-experience.md)** — Pronunciación nativa *single-instance*, streaming parcial y caché Workbox.
- 🏛️ **[Gobierno Editorial, Ratificación Cultural y Gestión Taxonómica](docs/02-functional-modules/editorial-governance-workflow.md)** — Flujo de 4 ojos, editor multiforma, protección `409 Conflict` y 6 roles RBAC.

### 4. 🏗️ [Arquitectura Conceptual del Sistema](docs/03-architecture/README.md)
- 🌐 **[Topología del Sistema, Monorepo y Clean Architecture](docs/03-architecture/system-topology.md)**
- 🗄️ **[Modelo Conceptual de Dominio](docs/03-architecture/domain-model-conceptual.md)**
- 🎨 **[Arquitectura Frontend, Sistema de Diseño y PWA](docs/03-architecture/frontend-design-system.md)**
- 🛡️ **[Soberanía de Datos Indígenas (CARE) y Postura de Seguridad](docs/03-architecture/data-sovereignty-and-security.md)**

### 5. 💡 [Registros de Decisiones Arquitectónicas (`ADR-0001` – `ADR-0008`)](docs/04-adr/README.md)
- 📝 [ADR-0001: Adopción de Spec-Driven Development (SDD)](docs/04-adr/ADR-0001-spec-driven-development.md)
- 📝 [ADR-0002: Arquitectura de Ingeniería Multi-Agente y Puertas de Calidad](docs/04-adr/ADR-0002-multi-agent-engineering-workflow.md)
- 📝 [ADR-0003: Modelo Léxico Canónico «Sentido + Formas» y Ubicación Multinivel](docs/04-adr/ADR-0003-canonical-lexicon-sense-and-forms.md)
- 📝 [ADR-0004: Sesión Administrativa Híbrida y Separación de Funciones en Gobierno Editorial](docs/04-adr/ADR-0004-editorial-governance-and-role-separation.md)
- 📝 [ADR-0005: Almacenamiento Seguro de Medios Culturales, Validación Binaria y Streaming Parcial](docs/04-adr/ADR-0005-cultural-media-streaming-and-integrity.md)
- 📝 [ADR-0006: Pila Tipográfica Compuesta y Armonización Métrica del Grafema Namtrik `ɵ` (`U+0275`)](docs/04-adr/ADR-0006-composite-typography-namtrik-grapheme.md)
- 📝 [ADR-0007: Saneamiento Integral de Deuda Técnica, Unificación de Marca y Despliegue Endurecido](docs/04-adr/ADR-0007-technical-debt-sanitization-and-canonical-docs.md)
- 📝 [ADR-0008: Matriz de Equivalencias Bilingüe, Búsqueda Híbrida RRF y Soberanía de Datos Indígenas](docs/04-adr/ADR-0008-bilingual-equivalence-matrix-and-hybrid-search.md)

### 6. 🛣️ [Hoja de Ruta Estratégica (`Roadmap`)](docs/05-roadmap/roadmap.md) & [Historial de Versiones (`CHANGELOG.md`)](CHANGELOG.md)

---

## 🏛️ Créditos Institucionales y Soberanía Patrimonial

- **Entidad Titular**: **Cabildo Indígena del Resguardo de Guambia** (Cauca, Colombia)
  - *Máma*, Liliana Pechené Muelas — Gobernadora
  - *Taita*, Esteban Ussa Tombé — Vicegobernador
- **Investigación y Curaduría Lingüística**: **Equipo Lingüístico Misak** (`lingumisak@gmail.com` · `cabildoguambia@yahoo.es`)
- **Propiedad Intelectual Colectiva**: Todo el contenido lingüístico, simbólico, taxonómico y audiovisual en lengua **Namtrik** pertenece de manera inalienable al patrimonio colectivo del **Pueblo Indígena Misak**. La documentación técnica de este repositorio se publica con fines informativos, académicos y de transparencia institucional.

---

<p align="center">
  <b>Wamtɵrmarɵpik — Diccionario Misak</b> · Preservación digital y soberanía lingüística del <b>Pueblo Indígena Misak</b>.
</p>
