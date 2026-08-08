# Roadmap de Desarrollo y Hitos 🛣️

Este documento describe la hoja de ruta estratégica del **Diccionario Cultural Misak**, detallando las fases completadas y las metas futuras planificadas.

---

## 🟢 Fase 1: Fundación Enterprise (Completada — v0.4.0-alpha.0)

- [x] **Monorepo Workspaces**: Configuración con `pnpm` y estructura de paquetes compartidos.
- [x] **Frontend Web Client**:
  - Desarrollo de UI en React 19 + Vite 7 + TailwindCSS 4.
  - Implementación de 175 pruebas unitarias en Vitest (98.78% cobertura).
  - PWA Offline funcional con Service Workers.
- [x] **Backend API Service**:
  - Implementación de Clean Architecture (Domain, Application, Infrastructure, Presentation).
  - Configuración de Fastify 5 + Prisma 7 + PostgreSQL 18.
  - Sistema de Autenticación JWT con refresh tokens y RBAC de 5 roles.
  - 12 endpoints públicos de consulta léxica y 12 endpoints admin protegidos.
  - 246 pruebas integradas con threshold de cobertura del 80%.
- [x] **Tooling & Calidad**:
  - Migración exitosa de ESLint/Prettier a Biome v2.4.
  - Workflows automatizados de CI/CD en GitHub Actions.

---

## 🟡 Fase 2: Motor Semántico & Multimedia (Q3 2026 — En Progreso)

- [ ] **Búsqueda Vectorial Semántica**:
  - Integración de la extensión `pgvector` en PostgreSQL para búsqueda conceptual por contexto.
- [ ] **Infraestructura Multimedia**:
  - Gestión de archivos de audio HD con pronunciaciones nativas servidos mediante CDN Cloudinary/R2.
- [ ] **Workflow Avanzado de Gobernanza**:
  - Panel administrativo con interfaz visual para aprobación de términos en 3 etapas (`Borrador` → `Revisión Lingüística` → `Publicado`).
- [ ] **Especificación OpenAPI / Swagger**:
  - Generación automática de documentación OpenAPI v3 para la API pública.

---

## 🔵 Fase 3: Innovación Territorial & Experiencia Móvil (Q4 2026)

- [ ] **Mapas Territoriales Interactivos**:
  - Integración de visores geográficos interactivos que conectan términos Namtrik con los resguardos y zonas geográficas ancestrales.
- [ ] **Aplicación Móvil Nativa**:
  - Desarrollo del cliente móvil en React Native para iOS y Android con sincronización bidireccional.
- [ ] **Contribuciones Comunitarias**:
  - Portal público para que la comunidad Misak sugiera nuevos términos o grabaciones de audio desde teléfonos móviles.

---

## 🟣 Fase 4: Escalabilidad Multi-Comunidad (2027)

- [ ] **Arquitectura Multi-Tenant**:
  - Evolución del sistema para permitir la adaptación del modelo a otras lenguas indígenas de Colombia.
- [ ] **API Marketplace de Investigación**:
  - Acceso seguro para lingüistas e investigadoras universitarias mediante API Keys.
