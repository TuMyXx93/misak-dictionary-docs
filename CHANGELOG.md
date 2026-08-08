# Historial de Cambios (Changelog)

Todos los cambios notables del proyecto Diccionario Cultural Misak están documentados en este archivo.

El formato se basa en [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
y el proyecto adhiere a [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [0.4.0-alpha.0] - 2026-03-06

### ⚠ Cambios Significativos
- **Tooling Consolidation**: Migración completa de ESLint 9 + Prettier 3 a Biome v2.4. Se eliminaron configuraciones duplicadas para lograr una verificación de linter/formatter unificada y ultrarrápida.

### 🚀 Funcionalidades
- **Ecosistema Full-Stack**: Integración consolidada de Web Client (React 19) y Backend Service (Fastify 5) en un monorepo pnpm modular.
- **Configuración de CI/CD**: Workflows de GitHub Actions alineados con Biome (`pnpm ci`, `pnpm build:web`, `pnpm test`).

### 🐛 Correcciones
- **Backend Service**: Corrección de tipos en objetos mock para tests del `LoginUseCase`.
- **Backend Service**: Corrección de index signatures en dot notation y casteo seguro de tipos `parseFloat`.

### 📚 Documentación
- Actualización de guías de desarrollo y orchestración de agentes (`AGENTS.md`) ajustadas a Biome v2.

### 🧪 Pruebas & Calidad
- **Backend Core Test Suite**: Implementación de 246 pruebas unitarias e integración alcanzando el 80% de cobertura mínima requerida para el backend service.
- **Frontend Test Suite**: 175 pruebas unitarias mantenidas con 98.78% de cobertura en componentes React y PWA hooks.

---

## [0.3.0-alpha] - 2025-10-20

### 🚀 Funcionalidades Backend Core
- **Sprint 1 (Backend Foundation)**: Configuración del servidor HTTP Fastify 5.6 con plugins de seguridad (Helmet, CORS, Rate Limiting) y ORM Prisma 7 con driver adapter para PostgreSQL 18.
- **Sprint 2 (Auth System)**: Autenticación basada en JWT con rotación de refresh tokens y control de acceso basado en roles (RBAC) con 5 roles distintos (`super_admin`, `content_admin`, `media_admin`, `cultural_reviewer`, `analytics_viewer`).
- **Sprint 3 (Dictionary API Público)**: 12 endpoints públicos sin autenticación para consulta léxica, búsqueda full-text y navegación por jerarquía semántica (Campo → Subcampo → Microcampo).
- **Sprint 4 (Admin API Protegido)**: 12 endpoints protegidos para operaciones CRUD sobre palabras, campos semánticos y eliminación lógica (*soft delete*).

---

## [0.2.0-alpha] - 2025-09-15

### 🚀 Funcionalidades Frontend & UX
- **Storytelling Inmersivo**: Desarrollo de componentes interactivos con Framer Motion para narrativa visual sobre la cultura Misak.
- **Soporte PWA Offline**: Integración de Service Workers vía `vite-plugin-pwa` y estrategias de almacenamiento en caché Workbox para visualización sin internet.
- **Optimizaciones de Rendimiento**: Code-splitting con React Lazy y compresión de assets logrando un bundle gzipped de 66 KB.

---

## [0.1.0-alpha] - 2025-08-01

### 🚀 Lanzamiento Inicial
- **Estructura Inicial Monorepo**: Creación de la arquitectura base con `pnpm workspaces`.
- **Diseño del Esquema de Datos**: Primer borrador del modelo relacional en Prisma para conceptos en Namtrik y Español.
