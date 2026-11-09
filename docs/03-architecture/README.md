# Arquitectura Conceptual del Sistema 🏗️

Esta sección presenta la arquitectura técnica de alto nivel de **`Wamtɵrmarɵpik — Diccionario Misak`** (`v0.5.0-alpha.0`), detallando sus principios de ingeniería, la separación de responsabilidades en el monorepo, el modelo conceptual de dominio y la estrategia de soberanía y seguridad.

> **Nota de Gobernanza y Seguridad (Zero-Leak Policy):** Los documentos de esta sección describen la arquitectura desde una perspectiva conceptual y de diseño de sistemas. Los detalles de infraestructura interna, esquemas físicos de seguridad y código fuente propietario se mantienen resguardados en el repositorio privado de desarrollo.

---

## 📐 Índice de Documentos de Arquitectura

1. 🌐 **[Topología del Sistema y Monorepo](system-topology.md)**
   - Arquitectura general cliente-servidor de mismo origen, organización modular del monorepo (`pnpm workspaces`) y capas de **Clean Architecture** en el backend.
2. 🗄️ **[Modelo Conceptual de Dominio](domain-model-conceptual.md)**
   - Diagrama conceptual de las entidades lingüísticas, taxonómicas, matriciales, gramaticales, multimedia y de gobierno editorial.
3. 🎨 **[Arquitectura Frontend, Sistema de Diseño y PWA](frontend-design-system.md)**
   - Organización del cliente React 19, aislamiento de bundles (`public` vs. `admin`), tokens cromáticos Misak, pila tipográfica compuesta (`Spline Sans` + `Noto Sans`) y estrategia offline Workbox.
4. 🛡️ **[Soberanía de Datos Indígenas (CARE) y Postura de Seguridad](data-sovereignty-and-security.md)**
   - Implementación arquitectónica de los Principios CARE, defensa en profundidad, sesión híbrida en memoria y control de acceso basado en roles (RBAC).
