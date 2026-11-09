# Historial Ejecutivo de Cambios (Changelog)

Todos los avances significativos, especificaciones completadas y evoluciones arquitectónicas de **`Wamtɵrmarɵpik — Diccionario Misak`** están documentados en este archivo.

El formato se basa en [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) y el proyecto adhiere a [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [0.5.0-alpha.0] - 2026-11-08

### 🌟 Hito Mayor: Consolidación de las Especificaciones `Spec 001` a `Spec 012 v0.3.0`
Cierre e integración completa en las ramas principales de los 12 hitos de *Spec-Driven Development (SDD)*, transformando la plataforma en un sistema lexicográfico bilingüe de extremo a extremo con corpus real ratificado, buscador global híbrido multinivel y gobierno editorial autónomo.

### 🚀 Nuevas Funcionalidades y Módulos
- **Matriz de Equivalencias Bilingüe y Búsqueda Híbrida RRF (`Spec 009`, `Spec 012`, `ADR-0008`)**:
  - Indexación de **`1.633` equivalencias bilingües** (glosa directa, sub-acepción, núcleo nominal, raíz morfológica y afinidad cultural).
  - Buscador híbrido multinivel semaforizado desde `>= 1` carácter (incluyendo monografemas como `"ú"` → *Ú — Flor*), combinando normalización fonética armónica (`ɵ` ↔ `o` e insensible a tildes), trigramas, texto completo y arquitectura vectorial local (`pgvector`) bajo **Principios CARE de Soberanía de Datos Indígenas**.
- **Experiencia de Búsqueda Global Mobile/Desktop y Deep Linking Anti-CLS (`Spec 012 v0.3.0`)**:
  - Modal global nativo `<dialog>` con acceso rápido (`⌘K` / `Ctrl+K` / `/`), suite de comandos **Keyboard Geek**, auto-foco síncrono móvil y adaptación dinámica a teclado virtual (`visualViewport`).
  - **Lupa Flotante Arrastrable (`DraggableSearchTrigger`)** con persistencia canónica de coordenadas (`FabAnchor`) a través de aperturas de modal, rotaciones de pantalla, retracción de teclado móvil y cambios de ruta.
  - **Deep Linking Determinista Anti-CLS** (`#term-{id}` y `#subnivel-{slug}`) con estabilización de maquetación y resaltado accesible post-scroll.
- **Catálogo Dinámico de 41 Abreviaturas Gramaticales (`Spec 012`)**:
  - Incorporación de las **`41` abreviaturas oficiales** del Equipo Lingüístico Misak, componente interactivo accesible (`AbbreviationBadge`) y gestión administrativa con bloqueo `409 Conflict` ante uso activo.
- **Taxonomía Semántica Recursiva `v1` y Modelo «Sentido + Formas» (`Spec 003`, `Spec 004`, `Spec 005`, `ADR-0003`)**:
  - Persistencia de **`65` nodos taxonómicos recursivos** (`4` Campos Semánticos activos: *Ya*, *Ya tul*, *Tra tul*, *Kau ushamera*; `18` Subcampos; `43` Microcampos y Subniveles) y **`7` Home Slots** de portada.
  - Ingesta gobernada de **`1.351` sentidos léxicos activos** y **`1.451` formas en lengua Namtrik** con variantes (`V. 1..3`), homónimos, neologismos, nombres científicos biológicos y entradas dialógicas.
- **Panel Administrativo, Gobierno Editorial y Gestión Taxonómica (`Spec 002`, `Spec 006`, `Spec 008`, `Spec 012`, `ADR-0004`)**:
  - Separación estricta de funciones (bloqueo de auto-ratificación), ratificación individual y en lote con control de concurrencia, Editor Multiforma de Sentidos, Gestor de Árbol Taxonómico con protección `409 Conflict`, Papelera con retención de seguridad, Bitácora de Auditoría inmutable y **6 roles RBAC**.
  - Aislamiento completo en el chunk diferido `admin` y soporte de temas **Claro / Oscuro / Sistema** bajo **WCAG 2.2 AA**.
- **Sistema Multimedia Escalonado (`Spec 007`, `ADR-0005`)**:
  - Validación de firmas binarias reales (*magic bytes*), streaming parcial `HTTP 206 Partial Content`, reproductor de pronunciación *single-instance*, visor etnográfico accesible WAI-ARIA y caché offline en la PWA.
- **Identidad Visual Misak y Armonización Tipográfica del Grafema `ɵ` (`Spec 001`, `Spec 009`, `Spec 010`, `Spec 011`, `ADR-0006`, `ADR-0007`)**:
  - Estandarización de la marca **`Wamtɵrmarɵpik — Diccionario Misak`** (`<MisakWordmark />`) y de los **4 colores sagrados Misak** (`#E52D6D`, `#0055AA`, `#FFFFFF`, `#000000`).
  - Pila tipográfica compuesta (`Spline Sans` + `Noto Sans`) con `@font-face` y `size-adjust: 96%` para el grafema `ɵ` (`U+0275`).
  - Tarjetas interactivas de los **Símbolos del pueblo Misak** con giro 3D y lectura progresiva accesible.

### 🧪 Pruebas Automatizadas y Calidad
- Crecimiento de la suite unitaria de `421` a **`994` pruebas automatizadas pasando (`100% PASS`) en `138` suites** (`554` en `web-client` y `440` en `backend-service`), más **suite de integración PostgreSQL 18 real (`13` tests)** para validación del ranking cultural.

---

## [0.4.0-alpha.0] - 2026-03-06

### ⚠ Cambios Significativos
- **Consolidación de Tooling**: Migración integral de ESLint 9 + Prettier 3 hacia **Biome v2.4** como herramienta unificada de formateo y análisis estático en todo el monorepo.

### 🧪 Pruebas & Calidad
- Línea base de `421` pruebas automatizadas (`175` en frontend y `246` en backend) y alineación de pipelines de integración continua.

---

## [0.3.0-alpha] - 2025-10-20

### 🚀 Fundación Backend Clean Architecture
- Implementación inicial del servicio API en Fastify 5 y Prisma ORM sobre PostgreSQL 18 con arquitectura en 4 capas (Dominio, Aplicación, Infraestructura y Presentación).
- Primera versión de autenticación y endpoints iniciales de consulta y administración.

---

## [0.2.0-alpha] - 2025-10-11

### 🚀 Optimización Frontend, PWA y Accesibilidad Base
- Soporte inicial de Progressive Web App (PWA) con Service Worker Workbox, división de código por rutas (*code-splitting*), límites de error (*Error Boundaries*) y estados de carga.

---

## [0.1.0] - 2025-10-01

### 🚀 Lanzamiento Inicial del Monorepo
- Estructura base del monorepo con `pnpm workspaces` y prototipo inicial de secciones narrativas en React 19, TypeScript 5.9, Vite 7 y TailwindCSS 4.
