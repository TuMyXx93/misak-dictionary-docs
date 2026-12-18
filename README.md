# Wamtɵrmarɵpik — Diccionario Misak 🌄

<p align="center">
  <a href="https://github.com/TuMyXx93/misak-dictionary-docs">
    <img src="https://img.shields.io/badge/Status-v0.9.0-brightgreen?style=for-the-badge&logo=github" alt="Status v0.9.0" />
  </a>
  <a href="docs/03-architecture/README.md">
    <img src="https://img.shields.io/badge/Architecture-Clean_Architecture_+_SDD-0055AA?style=for-the-badge&logo=diagramsdotnet" alt="Architecture" />
  </a>
  <a href="docs/01-executive-reports/quality-and-accessibility-kpis.md">
    <img src="https://img.shields.io/badge/Tests-1.539_Unit_+_14_PG18_+_18_E2E_PASS-E52D6D?style=for-the-badge&logo=vitest" alt="Tests" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/Patrimonio-Pueblo_Misak_(Guambia)-000000?style=for-the-badge" alt="Patrimonio Colectivo Misak" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-5.9-3178C6.svg?style=flat-square&logo=typescript" alt="TypeScript 5.9" />
  <img src="https://img.shields.io/badge/React-19.2-61DAFB.svg?style=flat-square&logo=react" alt="React 19.2" />
  <img src="https://img.shields.io/badge/Vite-8.3-646CFF.svg?style=flat-square&logo=vite" alt="Vite 8.3" />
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
> Este repositorio aloja la **documentación ejecutiva oficial, informes de avance laboral, especificaciones funcionales, registros de decisiones arquitectónicas (`ADR-0001`..`ADR-0016`), postura de seguridad en `7` capas ([`SECURITY.md`](SECURITY.md)) y el Hub de Contexto "AI-Ready"** de **`Wamtɵrmarɵpik — Diccionario Misak`** (`TuMyXx93`).  
> El código fuente propietario, la infraestructura privada y los volcados brutos del corpus se gestionan en un repositorio privado bajo estricta política de confidencialidad (**Zero-Leak Policy**) y salvaguarda del patrimonio colectivo del **Pueblo Misak**.

---

## 📸 Vistazo Visual de la Plataforma (`v0.9.0`)

| Escritorio — Portada y Espiral Polar `C¹` | Móvil — Portada Responsiva (`Andika`) |
| :---: | :---: |
| ![Portada principal en escritorio de Wamtɵrmarɵpik con Espiral de Cosmovisión Misak C¹ de 6 nodos][shot-home] | ![Portada móvil responsiva de Wamtɵrmarɵpik con tipografía Andika y jerarquía Namtrik][shot-movil1] |

👉 Explora las `19` capturas verificadas de escritorio, catálogo taxonómico, panel editorial y móvil en la **[Galería Visual de Evidencias (`v0.9.0`)](docs/01-executive-reports/visual-evidence-gallery.md)**.

---

## 📊 Indicadores Consolidados del Ecosistema (`v0.9.0`)

| Dimensión del Proyecto | Indicador Verificado | Detalle Ejecutivo |
| :--- | :--- | :--- |
| **Taxonomía Semántica (`v1`)** | **`6` campos (`C1..C6`) · `76` nodos · `6` Home Slots** | *Ya*, *Ya tul*, *Tra tul*, *Kau ushamera*, *Tusrmera* (`143` términos directos) y *Namui nu pirɵ* (`9` subcampos, `175` términos), con `27` subcampos y `43` microcampos/subniveles recursivos, extensibles dinámicamente a `N` campos. |
| **Corpus Léxico Canónico (`v1`)** | **`1.671` sentidos · `1.789` formas Namtrik** | Modelo **`Sentido + Formas`** (`ADR-0003`) reconciliado *in-place* (`ADR-0014`) con variantes (`V. 1..3`), homónimos, neologismos, formato inline seguro (`Spec 022`) y preservación OOXML `<b/>`/`<i/>` desde `.xlsm` para `C7`+. |
| **Matriz de Equivalencias Bilingüe** | **`1.960` en Neon (`2.055` en dev local)** | Conexión simétrica `Namtrik ↔ Castellano` con limpieza de delimitadores en búsqueda (`0` migraciones SQL, índices GIN `tsvector`/`pg_trgm` intactos) y búsqueda híbrida RRF (`ADR-0008`). |
| **Catálogo Gramatical Oficial** | **`46` abreviaturas lingüísticas** | Normalizadas desde el corpus del **Equipo Lingüístico Misak** (migraciones `0015` y `0019`), renderizadas en cursiva lexicográfica accesible y protegidas ante borrado con `409 Conflict`. |
| **Pruebas Automatizadas** | **`1.539` unitarios · `14/14` PG 18 · `18/18` E2E** | `815` web (`111` suites) + `724` backend (`94` suites) en Vitest 4.1, `14/14` escenarios de integración PG 18 (`searchRankingMisak`, incl. formato inline `Spec 022`) y `18/18` E2E Playwright (`Slow 3G` + `axe-core` WCAG 2.2 AA con `0` violaciones críticas/serias). |
| **Gobernanza SDD y Calidad Estática** | **`23` Specs (`Spec 001`–`023`) · `16` ADRs · `518` Biome** | Requisitos EARS, aceptación Gherkin, `19` migraciones Prisma (`0001..0019`, `0` nuevas), Biome `2.4.6` (`518` archivos / `0` errores) y `16` ADRs canónicos. |
| **Identidad Visual, Bundle y Seguridad** | **`Andika` (`8/8` `.woff2`) · `81.28 kB` (`-65.66 %`) · `7` Capas** | Tipografía `Andika` (`0 B` extra en `Spec 022`), Espiral polar `C¹` Hermite, Escudo sin recorte, defensa en `7` capas con escaneo diario **ClamAV** en CI sobre `<R2_MEDIA_BUCKET>` (`$0 USD`) y streaming mismo origen `200`/`206`. |

---

## 🧭 Arquitectura Documental del Repositorio

Explora cada sección según tu rol o necesidad (informes ejecutivos, evaluación funcional, arquitectura de sistemas y despliegue, seguridad o integración con agentes de IA):

### 1. 🧠 [Hub de Contexto "AI-Ready" e Identidad del Equipo Lingüístico](docs/00-ai-context/README.md)
*(Insumo estructurado para conectar con otros chats de IA y sesiones de investigación de marca)*
- 📖 **[Identidad del Proyecto, Cosmovisión y Glosario Canónico](docs/00-ai-context/project-identity-and-glossary.md)** — Título `Wamtɵrmarɵpik – Diccionario`, corpus `C1..C6`, `<ScientificName />` en `<i lang="la">`, motor dual `<NamtrikInlineText language="namtrik" | "spanish" />` (`**negrita**`, `_cursiva_`, `**_combinado_**`) y exclusión de `Guambía`.
- 🎨 **[Canon Visual, Simbólico y Tipográfico Oficial](docs/00-ai-context/visual-and-typographic-canon.md)** — Los 4 colores sagrados Misak, Bandera (1980), Escudo *Nuisuik* (1988) sin recorte (`18 %` `maskable`), tipografía **`Andika` WOFF2-only (`ADR-0016`)**, formato inline sin peso extra en fuentes y **Espiral polar `C¹` Hermite**.
- 🎯 **[Dossier Estratégico: Creación del Logo del Equipo Lingüístico Misak](docs/00-ai-context/linguistic-team-brand-brief.md)** — Brief integral (valores, semiótica en espiral, tejido *pɵrtsi*, grafema `ɵ` y especificaciones técnicas) para diseñar el tercer emblema de la galería oficial.

### 2. 📊 [Informes Ejecutivos y Avances Laborales](docs/01-executive-reports/README.md)
- 📌 **[Estado Ejecutivo Consolidado (`v0.9.0`)](docs/01-executive-reports/current-state.md)** — Panorama operativo `Spec 001`–`023`, `19` migraciones, arquitectura `` `$0 USD` ``, control `PUBLIC_ACCESS_ENABLED`, motor dual inline (`Spec 022`) y seguridad en `7` capas (`Spec 023`).
- 🖼️ **[Galería Visual de Evidencias (`v0.9.0`)](docs/01-executive-reports/visual-evidence-gallery.md)** — Catálogo ejecutivo con las `19` capturas verificadas de escritorio, taxonomía, búsqueda, panel editorial y móvil.
- 🏛️ **[Bitácora de Hitos SDD (`Spec 001` a `Spec 023`)](docs/01-executive-reports/sdd-milestones-log.md)** — Trazabilidad ejecutiva completa de cada especificación entregada hasta `v0.9.0`.
- 🧪 **[Indicadores de Calidad, Accesibilidad y Soberanía (KPIs)](docs/01-executive-reports/quality-and-accessibility-kpis.md)** — `1.539` unitarios, `14/14` PG 18 (`searchRankingMisak`), `18/18` E2E Playwright WCAG 2.2 AA (`0` críticas/serias), `81.28 kB` (`-65.66 %`), `8/8` `.woff2` y Biome (`518` archivos / `0` errores).

### 3. ✨ [Módulos Funcionales y Experiencia de Usuario](docs/02-functional-modules/README.md)
- 🌿 **[Taxonomía Semántica Recursiva y Modelo «Sentido + Formas»](docs/02-functional-modules/semantic-taxonomy-and-lexicon.md)** — `6` campos (`C1..C6`), `76` nodos, `6` *home-slots* dinámicos, espiral polar `C¹`, preservación OOXML `<b/>`/`<i/>` (`C7`+) y cotas anti-*ZIP bomb*.
- 🔍 **[Buscador Global Híbrido Multinivel y UX Mobile/Desktop](docs/02-functional-modules/hybrid-search-and-ux.md)** — Búsqueda híbrida PG 18 compatible con formato inline (`0` migraciones SQL), `<NamtrikInlineText language="namtrik" | "spanish" />`, `stripInlineFormatting`, `TermRow.tsx` móvil (`>= 1.25×` + divisor horizontal) y capturas en escritorio/móvil.
- 📖 **[Catálogo Dinámico de las 46 Abreviaturas Gramaticales](docs/02-functional-modules/abbreviations-and-grammar.md)** — Clasificación lingüística oficial en cursiva lexicográfica accesible e insignias interactivas.
- 🔊 **[Sistema Multimedia Escalonado y Experiencia Offline Rural](docs/02-functional-modules/cultural-media-experience.md)** — Límites por formato, validación *magic bytes* + MPEG Layer III (`4` bytes), CDR WebP, streaming `200`/`206` con allowlist `10` MIMEs + `415` fail-closed, Lightbox `<dialog>` *top-layer* y escaneo ClamAV diario en CI.
- 🏛️ **[Gobierno Editorial, Ratificación Cultural y Gestión Taxonómica](docs/02-functional-modules/editorial-governance-workflow.md)** — Hero/DAM (`Spec 017`), micro-barra editorial accesible en `/admin` (`CampoNamtrik` `none | italic | full`), `PUBLIC_ACCESS_ENABLED`, sesiones resilientes y auditoría inmutable.

### 4. 🏗️ [Arquitectura Conceptual y Despliegue del Sistema](docs/03-architecture/README.md)
- 🌐 **[Topología del Sistema, Monorepo y Clean Architecture](docs/03-architecture/system-topology.md)**
- 🚀 **[Arquitectura de Despliegue y Operación (`$0 USD` — arc42 §7)](docs/03-architecture/deployment-and-operations.md)**
- 🗄️ **[Modelo Conceptual de Dominio](docs/03-architecture/domain-model-conceptual.md)**
- 🎨 **[Arquitectura Frontend, Sistema de Diseño y PWA](docs/03-architecture/frontend-design-system.md)**
- 🛡️ **[Soberanía de Datos Indígenas (CARE) y Postura de Seguridad](docs/03-architecture/data-sovereignty-and-security.md)** & **[Política de Seguridad (`SECURITY.md`)](SECURITY.md)**

### 5. 💡 [Registros de Decisiones Arquitectónicas (`ADR-0001` – `ADR-0016`)](docs/04-adr/README.md)
- 📝 [ADR-0001: Adopción de Spec-Driven Development (SDD)](docs/04-adr/ADR-0001-spec-driven-development.md)
- 📝 [ADR-0002: Arquitectura de Ingeniería Multi-Agente y Puertas de Calidad](docs/04-adr/ADR-0002-multi-agent-engineering-workflow.md)
- 📝 [ADR-0003: Modelo Léxico Canónico «Sentido + Formas» y Ubicación Multinivel](docs/04-adr/ADR-0003-canonical-lexicon-sense-and-forms.md)
- 📝 [ADR-0004: Sesión Administrativa Híbrida y Separación de Funciones en Gobierno Editorial](docs/04-adr/ADR-0004-editorial-governance-and-role-separation.md)
- 📝 [ADR-0005: Almacenamiento Seguro de Medios Culturales, Validación Binaria y Streaming Parcial](docs/04-adr/ADR-0005-cultural-media-streaming-and-integrity.md)
- 📝 [ADR-0006: Pila Tipográfica Compuesta *(Sustituida por ADR-0016)*](docs/04-adr/ADR-0006-composite-typography-namtrik-grapheme.md)
- 📝 [ADR-0007: Saneamiento Integral de Deuda Técnica, Unificación de Marca y Despliegue Endurecido](docs/04-adr/ADR-0007-technical-debt-sanitization-and-canonical-docs.md)
- 📝 [ADR-0008: Matriz de Equivalencias Bilingüe, Búsqueda Híbrida RRF y Soberanía de Datos Indígenas](docs/04-adr/ADR-0008-bilingual-equivalence-matrix-and-hybrid-search.md)
- 📝 [ADR-0009: Endurecimiento RBAC, Política Unificada de Rutas y Códigos de Conflicto Editorial](docs/04-adr/ADR-0009-rbac-hardening-and-editorial-state-machine.md)
- 📝 [ADR-0010: Endurecimiento del Ecosistema DAM, Streaming RFC 9110 y Aislamiento de Cuotas](docs/04-adr/ADR-0010-dam-ecosystem-rfc9110-streaming-and-quota-isolation.md)
- 📝 [ADR-0011: Scroll en Documento Raíz, Shell Público Persistente y Restauración Determinista](docs/04-adr/ADR-0011-root-document-scroll-and-deterministic-restoration.md)
- 📝 [ADR-0012: Pipeline de Imágenes WebP, Portadas Taxonómicas, Hero y Almacenamiento Cloud](docs/04-adr/ADR-0012-webp-image-pipeline-hero-taxonomy-media-and-cloud-storage.md)
- 📝 [ADR-0013: Adaptador Cloudflare R2, Proxy Edge en Pages Functions y Despliegue a `$0 USD`](docs/04-adr/ADR-0013-cloudflare-r2-edge-proxy-and-zero-cost-staging.md)
- 📝 [ADR-0014: Ingesta Léxica No Destructiva, Códigos Estables y Home Slots Dinámicos](docs/04-adr/ADR-0014-nondestructive-lexicon-ingestion-stable-codes-and-dynamic-slots.md)
- 📝 [ADR-0015: Resiliencia de Sesiones Admin, Streaming Mismo Origen y Suite E2E WCAG 2.2 AA](docs/04-adr/ADR-0015-admin-session-resilience-same-origin-edge-stream-and-e2e.md)
- 📝 [ADR-0016: Tipografía `Andika` Autoalojada WOFF2-Only y Espiral de Cosmovisión Misak Polar `C¹`](docs/04-adr/ADR-0016-andika-typography-and-misak-cosmovision-spiral.md)

### 6. 🛣️ [Hoja de Ruta Estratégica (`Roadmap`)](docs/05-roadmap/roadmap.md) & [Historial de Versiones (`CHANGELOG.md`)](CHANGELOG.md)

---

## 🏛️ Créditos Institucionales y Soberanía Patrimonial

- **Entidad Titular**: **Cabildo Indígena del Resguardo de Guambia** (Cauca, Colombia)
  - *Máma*, Liliana Pechené Muelas — Gobernadora
  - *Taita*, Esteban Ussa Tombé — Vicegobernador
- **Investigación y Curaduría Lingüística**: **Equipo Lingüístico Misak** (canales institucionales del Cabildo y repositorio oficial `TuMyXx93`; reportes de vulnerabilidades exclusivamente mediante **GitHub Security Advisories**, ver [`SECURITY.md`](SECURITY.md)).
- **Propiedad Intelectual Colectiva**: Todo el contenido lingüístico, simbólico, taxonómico y audiovisual en lengua **Namtrik** pertenece de manera inalienable al patrimonio colectivo del **Pueblo Indígena Misak**. La documentación técnica de este repositorio se publica con fines informativos, académicos y de transparencia institucional.

---

<p align="center">
  <b>Wamtɵrmarɵpik — Diccionario Misak</b> · Preservación digital y soberanía lingüística del <b>Pueblo Indígena Misak</b>.
</p>

[shot-home]: https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/1.home.webp?v=0.9.0
[shot-movil1]: https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/movil1.webp?v=0.9.0
