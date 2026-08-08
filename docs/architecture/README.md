# Índice de Arquitectura del Sistema 📐

Esta sección documenta la arquitectura técnica detallada del **Diccionario Cultural Misak**, incluyendo patrones de diseño, estructura de módulos y modelo de datos.

---

## 📄 Documentos de Arquitectura

- 📐 **[Estructura del Monorepo](monorepo.md)**: Organización de paquetes y aplicaciones con `pnpm workspaces`.
- ⚙️ **[Backend Clean Architecture](backend-clean-arch.md)**: Capas de dominio, aplicación, infraestructura y presentación en Fastify.
- 🎨 **[Arquitectura Frontend](frontend-architecture.md)**: Componentes React 19, manejo de estado y PWA.
- 🗄️ **[Esquema de Base de Datos](database-schema.md)**: Modelo relacional Prisma 7, PostgreSQL 18 e índices de búsqueda.

---

## 🏛️ Vista General de Componentes

```mermaid
graph TD
    Client["Client Web PWA (React 19)"] -->|HTTP / JSON| API["Fastify 5 API Gateway"]
    API --> AuthMiddleware["Auth & RBAC Guard"]
    AuthMiddleware --> UseCases["Application Use Cases"]
    UseCases --> Domain["Domain Entities & Rules"]
    UseCases --> Repositories["Infrastructure Repositories"]
    Repositories --> Prisma["Prisma ORM 7"]
    Prisma --> PG[(PostgreSQL 18)]
```
