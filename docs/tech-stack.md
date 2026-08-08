# Especificación del Stack Tecnológico 🛠️

Este documento detalla todas las decisiones tecnológicas, herramientas y librerías que conforman el ecosistema del **Diccionario Cultural Misak**.

---

## 💻 Frontend (`apps/web-client`)

- **React 19.2**: Utilizado para la construcción de interfaces de usuario declarativas y reactivas con el nuevo compilador de React.
- **Vite 7.2**: Build tool y servidor de desarrollo ultrarrápido con soporte nativo para ES Modules.
- **TypeScript 5.9**: Verificación de tipos estática estricta en todo el código cliente.
- **TailwindCSS 4.1**: Framework CSS utilitario de última generación con compilador integrado en Rust/Vite.
- **Framer Motion 12.23**: Motor de animaciones fluidas para narrativas interactivas y componentes UI.
- **vite-plugin-pwa 1.2 + Workbox 7.4**: Configuración PWA para funcionamiento offline completo y Service Workers.
- **Vitest 4.0 + React Testing Library**: Suite de pruebas unitarias e integración en el cliente.

---

## ⚙️ Backend (`apps/backend-service`)

- **Node.js 24.15.0 LTS**: Entorno de ejecución en servidor (gestionado con `fnm`).
- **Fastify 5.6**: Framework web enfocado en la máxima velocidad de respuesta y menor consumo de memoria.
- **Prisma ORM 7.0**: Mapeador objeto-relacional con `adapter-pg` para PostgreSQL.
- **PostgreSQL 18.1**: Base de datos relacional robusta enriquecida con extensiones:
  - `citext`: Consultas case-insensitive nativas.
  - `pg_trgm`: Búsquedas por similitud de trigramas.
  - `unaccent`: Búsqueda insensible a acentos o caracteres especiales.
  - `pgvector`: Soporte para búsqueda vectorial / embeddings de IA (fase 2).
- **Zod 4.1**: Validación de esquemas y DTOs en tiempo de ejecución.
- **JWT + Bcrypt**: Sistema de autenticación de tokens y cifrado de contraseñas de administradores.

---

## 🧰 Herramientas de Calidad & Monorepo

- **pnpm 10.20.0**: Gestor de paquetes y orquestador de workspaces del monorepo.
- **Biome v2.4**: Toolchain unificado en Rust que sustituye ESLint y Prettier para formateo y análisis estático de código instantáneo.
- **Husky 9.1 + lint-staged 16.2**: Git hooks para validación automática antes de commits y pushes.
- **GitHub Actions**: Automatización de CI/CD para compilación, linting y ejecución de pruebas.

---

## 📊 Matriz Tecnológica Comparativa

```mermaid
graph LR
    subgraph Frontend["Frontend (web-client)"]
        React["React 19.2"]
        Vite["Vite 7.2"]
        Tailwind["TailwindCSS 4.1"]
        Motion["Framer Motion 12"]
    end
    
    subgraph Backend["Backend (backend-service)"]
        Fastify["Fastify 5.6"]
        Prisma["Prisma ORM 7.0"]
        Postgres["PostgreSQL 18.1"]
        Zod["Zod 4.1"]
    end

    subgraph Infrastructure["Calidad & Tooling"]
        PNPM["pnpm 10.20"]
        Biome["Biome v2.4"]
        Node["Node.js 24 LTS"]
        GHA["GitHub Actions"]
    end

    Frontend --> Backend
    Infrastructure --> Frontend
    Infrastructure --> Backend
```
