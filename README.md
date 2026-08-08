# Diccionario Cultural Misak · Plataforma Enterprise 🌄

<p align="center">
  <a href="https://github.com/TuMyXx93/misak-dictionary-docs">
    <img src="https://img.shields.io/badge/Status-v0.4.0--alpha.0-brightgreen?style=for-the-badge&logo=github" alt="Status" />
  </a>
  <a href="https://github.com/TuMyXx93/misak-dictionary-docs">
    <img src="https://img.shields.io/badge/Architecture-Clean_Architecture_+_DDD-blue?style=for-the-badge&logo=diagramsdotnet" alt="Architecture" />
  </a>
  <a href="https://github.com/TuMyXx93/misak-dictionary-docs">
    <img src="https://img.shields.io/badge/Monorepo-pnpm_Workspaces-yellow?style=for-the-badge&logo=pnpm" alt="Monorepo" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TypeScript-5.9-blue.svg?style=flat-square&logo=typescript" alt="TypeScript 5.9" />
  <img src="https://img.shields.io/badge/React-19.2-61DAFB.svg?style=flat-square&logo=react" alt="React 19" />
  <img src="https://img.shields.io/badge/Fastify-5.6-000000.svg?style=flat-square&logo=fastify" alt="Fastify 5" />
  <img src="https://img.shields.io/badge/Prisma-7.0-2D3748.svg?style=flat-square&logo=prisma" alt="Prisma 7" />
  <img src="https://img.shields.io/badge/PostgreSQL-18.1-4169E1.svg?style=flat-square&logo=postgresql" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/pnpm-10.20-F69220.svg?style=flat-square&logo=pnpm" alt="pnpm 10.20" />
  <img src="https://img.shields.io/badge/Node.js-24.15_LTS-339933.svg?style=flat-square&logo=nodedotjs" alt="Node 24" />
  <img src="https://img.shields.io/badge/Biome-v2.4-60A5FA.svg?style=flat-square&logo=biome" alt="Biome v2" />
</p>

> **Plataforma Enterprise de Preservación Cultural Digital para el Pueblo Indígena Misak (Guambiano) de Colombia.**  
> Sistema de diccionario bilingüe Namtrik-Español diseñado con Clean Architecture, React 19, Fastify 5, PostgreSQL 18 y un sistema de validación comunitaria.

---

## 📌 Repositorio de Documentación y Especificaciones

> [!NOTE]
> Este repositorio público contiene la **documentación técnica oficial, especificaciones de arquitectura, ADRs (Architecture Decision Records), guías de desarrollo y contratos de API** del proyecto **Diccionario Cultural Misak**. El código fuente de la aplicación se mantiene en un repositorio privado por razones de protección de propiedad intelectual y salvaguarda del patrimonio cultural digital.

---

## 📸 Vista Previa del Sistema

<p align="center">
  <b>🖥️ Interfaz Principal y Búsqueda Inmersiva en Namtrik (Modo Oscuro & Claro)</b>
</p>
<p align="center">
  <img src="https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/1.1.home-hero-dark.webp" width="48%" alt="Diccionario Misak Hero Dark Mode" />
  <img src="https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/1.2.home-hero-light.webp" width="48%" alt="Diccionario Misak Hero Light Mode" />
</p>

<p align="center">
  <b>📚 Exploración por Campos Semánticos y Detalle Multimedia Cultural</b>
</p>
<p align="center">
  <img src="https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/2.1.dictionary-search-dark.webp" width="48%" alt="Búsqueda Semántica de Palabras Namtrik" />
  <img src="https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/2.2.dictionary-detail-dark.webp" width="48%" alt="Detalle de Palabra y Fonética" />
</p>

<p align="center">
  <b>⚙️ Panel Administrativo y Gestión de Contenido Cultural (RBAC)</b>
</p>
<p align="center">
  <img src="https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/3.1.admin-dashboard-dark.webp" width="48%" alt="Panel Administrativo General" />
  <img src="https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/3.2.admin-words-management.webp" width="48%" alt="Gestión de Léxico y Validación" />
</p>

<p align="center">
  <b>📱 Experiencia PWA Offline y Dispositivos Móviles</b>
</p>
<p align="center">
  <img src="https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/4.1.mobile-pwa-view.webp" width="30%" alt="Experiencia PWA Móvil" />
</p>

---

## 📋 Tabla de Contenidos

- [📖 Descripción General y Misión](#-descripción-general-y-misión)
- [🛡️ Pilares del Sistema](#️-pilares-del-sistema)
- [🛠️ Stack Tecnológico](#️-stack-tecnológico)
- [🏗️ Arquitectura del Monorepo](#️-arquitectura-del-monorepo)
- [📊 Cobertura y Métricas de Calidad](#-cobertura-y-métricas-de-calidad)
- [🌐 Resumen de la API RESTful](#-resumen-de-la-api-restful)
- [🚦 Fases del proyecto y Roadmap](#-fases-del-proyecto-y-roadmap)
- [📚 Índice Completo de Documentación](#-índice-completo-de-documentación)
- [📄 Licencia](#-licencia)

---

## 📖 Descripción General y Misión

El **Pueblo Misak** (Guambiano) habita principalmente en el departamento del Cauca, Colombia. Su lengua materna, el **Namtrik** (*Namuiwam*), representa la piedra angular de su cosmovisión, memoria ancestral y organización territorial.

El **Diccionario Cultural Misak** es una plataforma pionera diseñada para la salvaguarda digital de la lengua y cultura Misak mediante tecnología web enterprise:

* **Diccionario Bilingüe Interactivo**: Consulta léxica Namtrik - Español con pronunciación en audio, ejemplos de uso y taxonomía lingüística.
* **Jerarquía Semántica Territorial**: Clasificación de conceptos ligada al territorio (Campos Semánticos, Subcampos y Microcampos).
* **Storytelling Inmersivo**: Narrativas interactivas con animaciones sincronizadas al scroll (*scrollytelling*) que integran contexto histórico y cultural.
* **PWA Offline-First**: Acceso asegurado en zonas rurales de baja conectividad mediante Service Workers y Workbox.
* **Validación Comunitaria**: Contenidos supervisados y avalados por las autoridades del **Cabildo Indígena del Resguardo de Guambía**.

---

## 🛡️ Pilares del Sistema

### 📱 1. Web Client (Frontend)
- **Framework**: React 19.2 + Vite 7.2 + TypeScript 5.9 + TailwindCSS 4.1
- **PWA**: Soporte offline completo con `vite-plugin-pwa` (66 KB gzipped total bundle size).
- **Animaciones**: Framer Motion 12 para transiciones culturales fluidas.
- **Calidad**: 175 tests automatizados con Vitest (98.78% coverage).

### ⚙️ 2. Backend Service (API REST)
- **Framework**: Fastify 5.6 + Prisma 7.0 + PostgreSQL 18.1
- **Patrón**: Clean Architecture (Domain, Application, Infrastructure, Presentation) + DDD.
- **Seguridad**: Autenticación JWT (access 15m + refresh 7d) con Bcrypt y RBAC de 5 roles.
- **Calidad**: 246 tests automatizados con Vitest (threshold de cobertura 80%).

### 🏛️ 3. Gobernanza Cultural
- Proceso formal de revisión de término por el comité lingüístico (`cultural_reviewer`).
- Trazabilidad y auditoría completa de modificaciones de términos (Event Sourcing audit patterns).

---

## 🛠️ Stack Tecnológico

| Dominio | Tecnología | Versión | Propósito |
|---|---|---|---|
| **Runtime** | Node.js | `24.15.0 LTS` | Entorno de ejecución servidor y tooling |
| **Package Manager** | pnpm | `10.20.0` | Gestión monorepo y workspaces ultrarrápidos |
| **Linter / Formatter** | Biome | `v2.4+` | Toolchain unificada de análisis de código |
| **Frontend Framework** | React | `19.2` | Interfaz declarativa de usuario |
| **Build Tool** | Vite | `7.2` | Bundle y dev server ultrarrápido |
| **Styles** | TailwindCSS | `4.1` | Motor de utilidades CSS |
| **Backend Framework** | Fastify | `5.6` | HTTP server de alto rendimiento y bajo overhead |
| **ORM** | Prisma | `7.0` | Mapeo objeto-relacional y migraciones tipadas |
| **Database** | PostgreSQL | `18.1` | Base de datos relacional con extensiones `citext`, `pg_trgm`, `pgvector` |
| **Testing** | Vitest | `4.0` | Suite de pruebas unitarias e integración |
| **CI/CD** | GitHub Actions | Standard | Pipelines automáticos de Test, Lint y Build |

---

## 🏗️ Arquitectura del Monorepo

```
misak-dictionary/
├── apps/
│   ├── web-client/              # Client PWA React 19 + Vite 7 (175 tests)
│   │   ├── src/                 # UI components, layout, sections, hooks
│   │   └── docs/                # Documentación del cliente
│   ├── backend-service/         # REST API Fastify 5 + Prisma 7 (246 tests)
│   │   ├── src/                 # Clean Arch: domain, application, infrastructure, presentation
│   │   └── prisma/              # Migraciones y esquema PostgreSQL
│   └── prototypes/              # Prototipos interactivos de laboratorio
├── packages/
│   └── shared-types/            # Contratos de TypeScript compartidos entre Frontend y Backend
├── docs/                        # Especificaciones maestras y guías
├── scripts/                     # Scripts de automatización y verificación pnpm
└── biome.json                   # Configuración global de formateo y linting
```

---

## 📊 Cobertura y Métricas de Calidad

| Proyecto / App | Tests Pasar | Test Files | Cobertura | Build Size / Metrics |
|---|---|---|---|---|
| **Frontend (`web-client`)** | 175 / 175 (100%) | 16 archivos | **98.78%** | 66.37 KB (gzipped bundle) |
| **Backend (`backend-service`)** | 246 / 246 (100%) | 24 archivos | **> 80.0%** | 27 endpoints (12 públicos, 12 CRUD admin, 3 auth) |
| **Total Ecosistema** | **421 tests** | 40 archivos | **High Baseline** | Zero-leak linting con Biome v2 |

---

## 🌐 Resumen de la API RESTful

El backend expone 27 endpoints estructurados en dos bloques:

1. **API Pública Diccionario (12 endpoints)**:
   - `GET /api/v1/dictionary/words` — Búsqueda paginada y filtrado por idioma (Namtrik / Español).
   - `GET /api/v1/dictionary/words/:id` — Detalle completo de palabra con multimedia y fonética.
   - `GET /api/v1/dictionary/categories` — Jerarquía semántica de campos culturales.
   - `GET /api/v1/dictionary/search` — Búsqueda full-text trigram.

2. **API Administrativa & Auth (15 endpoints)**:
   - `POST /api/v1/auth/login` — Autenticación JWT de administradores.
   - `POST /api/v1/auth/refresh` — Renovación de access token.
   - `POST /api/v1/auth/logout` — Revocación de sesión.
   - `POST/PUT/DELETE /api/v1/admin/words` — Gestión CRUD protegida por roles (`super_admin`, `content_admin`, `cultural_reviewer`).

---

## 🚦 Fases del proyecto y Roadmap

- [x] **Fase 1: Fundación Enterprise (v0.1.0 - v0.4.0)** ✅
  - Setup de Monorepo modular pnpm workspaces.
  - Implementación del Web Client React 19 con PWA y 175 tests (98.78% coverage).
  - Implementación del Backend Service Fastify 5 con Prisma 7 y 246 tests.
  - Migración exitosa de linters a Biome v2.4.
- [ ] **Fase 2: Motor Semántico & Multimedia (Q3 2026)** 🔄
  - Motor de búsqueda con Vector Embeddings / ElasticSearch para búsqueda conceptual.
  - Integración de CDN multimedia Cloudinary para clips fonéticos de audio.
  - Panel Admin avanzado con workflow de aprobación de 3 pasos.
- [ ] **Fase 3: Innovación Territorial & Móvil (Q4 2026)** 📅
  - Mapas interactivos 3D del territorio Guambía vinculados al léxico.
  - Lanzamiento de App Móvil nativa con React Native / Expo.

---

## 📚 Índice Completo de Documentación

Para explorar en detalle la arquitectura y guías del proyecto, ingresa a la carpeta [`docs/`](docs/):

### 📌 Documentos Principales
- 📖 [Visión General del Proyecto](docs/overview.md) — Objetivos culturales y alcance.
- 🛠️ [Stack Tecnológico](docs/tech-stack.md) — Especificación de librerías y componentes.
- 🚀 [Roadmap de Desarrollo](docs/roadmap.md) — Hitos y entregables por fases.

### 🏗️ Arquitectura (`docs/architecture/`)
- 📐 [Monorepo & Workspaces](docs/architecture/monorepo.md) — Configuración y comandos pnpm.
- ⚙️ [Backend Clean Architecture](docs/architecture/backend-clean-arch.md) — Capas DDD y patrones.
- 🎨 [Frontend Architecture](docs/architecture/frontend-architecture.md) — Diseño atómico y estado.
- 🗄️ [Esquema de Base de Datos](docs/architecture/database-schema.md) — Diagrama relacional y migraciones Prisma.

### 🌐 Especificación de API (`docs/api/`)
- 📖 [Índice de API](docs/api/README.md) — Overview de comunicación HTTP.
- 🔓 [Endpoints Públicos](docs/api/public-api.md) — Diccionario y búsquedas.
- 🔐 [Endpoints Autenticados & RBAC](docs/api/auth-api.md) — Autenticación y administración.

### 💡 Registros de Decisiones de Arquitectura (`docs/adr/`)
- 📝 [ADR-001: Adopción de Monorepo con pnpm Workspaces](docs/adr/ADR-001-monorepo-pnpm.md)
- 📝 [ADR-002: Implementación de Clean Architecture en Backend](docs/adr/ADR-002-clean-architecture.md)
- 📝 [ADR-003: Selección de PostgreSQL 18 + Prisma 7](docs/adr/ADR-003-postgresql-prisma.md)
- 📝 [ADR-004: Migración de Tooling a Biome v2](docs/adr/ADR-004-biome-over-eslint.md)
- 📝 [ADR-005: Modelo de Gobernanza y Validación Cultural](docs/adr/ADR-005-cultural-preservation-approach.md)

### 💻 Guías y Runbooks (`docs/guides/` & `docs/runbook/`)
- 🟢 [Setup de Desarrollo Local](docs/guides/development-setup.md)
- 🧪 [Estrategia de Testing & Calidad](docs/guides/testing-strategy.md)
- 🏛️ [Proceso de Validación con Cabildo Misak](docs/guides/cultural-validation.md)
- 🔄 [Pipelines CI/CD GitHub Actions](docs/runbook/ci-cd.md)
- ☁️ [Estrategia de Despliegue](docs/runbook/deployment.md)

---

## 📄 Licencia

Este proyecto está bajo la Licencia **MIT**. Consulta el archivo [`LICENSE`](LICENSE) para obtener más detalles.

---

<p align="center">
  Desarrollado con ❤️ para la preservación del patrimonio lingüístico del <b>Pueblo Indígena Misak</b>.
</p>
