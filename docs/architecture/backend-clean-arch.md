# Backend Clean Architecture & DDD ⚙️

El servicio backend (`apps/backend-service`) implementa estrictamente **Clean Architecture** (Arquitectura Limpia) combinada con principios de **Domain-Driven Design (DDD)**.

---

## 🏛️ Las 4 Capas del Sistema

```
apps/backend-service/src/
├── domain/                      # Capa 1: Entidades y reglas de negocio puras
├── application/                 # Capa 2: Casos de uso y DTOs
├── infrastructure/              # Capa 3: Implementación técnica (Prisma DB, repositorios)
└── presentation/                # Capa 4: Controladores HTTP, rutas Fastify y middlewares
```

```mermaid
graph TD
    Presentation["Presentation Layer (Fastify Controllers & Routes)"] --> Application["Application Layer (Use Cases & DTOs)"]
    Application --> Domain["Domain Layer (Entities & Rules)"]
    Infrastructure["Infrastructure Layer (Prisma, Database)"] -. Implements .-> Application
    Infrastructure -. Implements .-> Domain
```

---

## 🔍 Descripción por Capa

### 1. Capa de Dominio (`domain/`)
- **Propósito**: Contiene el modelo de negocio central sin dependencias de frameworks externos.
- **Componentes**: Entidades de dominio (`Word`, `SemanticCategory`, `User`), Objetos de Valor (*Value Objects*) e interfaces de repositorios (`WordRepositoryInterface`).

### 2. Capa de Aplicación (`application/`)
- **Propósito**: Implementa la lógica de los casos de uso del sistema.
- **Componentes**: `CreateWordUseCase`, `SearchWordsUseCase`, `LoginUseCase`, esquemas Zod de validación de entrada/salida y DTOs.

### 3. Capa de Infraestructura (`infrastructure/`)
- **Propósito**: Proporciona las implementaciones concretas para bases de datos, hashing y servicios externos.
- **Componentes**: `PrismaWordRepository`, `BcryptHasherService`, `JwtTokenService`.

### 4. Capa de Presentación (`presentation/`)
- **Propósito**: Expone los casos de uso a través de la API REST de Fastify.
- **Componentes**: Controladores HTTP, esquemas de serialización, formateadores de errores y middleware de autorización RBAC.
