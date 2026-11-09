# Topología del Sistema, Monorepo y Clean Architecture 🌐

**`Wamtɵrmarɵpik — Diccionario Misak`** está construido sobre una arquitectura moderna, tipada de extremo a extremo y desacoplada, optimizada para ofrecer máxima velocidad de respuesta en consulta pública y rigor transaccional en el gobierno editorial.

---

## 1. Topología General del Ecosistema

```mermaid
flowchart LR
    subgraph Usuarios["👥 Personas Usuarias"]
        PublicUser["Comunidad Misak · Estudiantes · Investigadores"]
        EditorialTeam["Equipo Lingüístico · Autoridades Cabildo"]
    end

    subgraph Edge["🌐 Capa de Entrega (Mismo Origen)"]
        Gateway["Servidor Web Estático + Proxy Reverso"]
        PWA["Web Client PWA (React 19)\n[Bundle Público / Chunk Admin Aislado]"]
    end

    subgraph Core["⚙️ Núcleo de Aplicación (Clean Architecture)"]
        API["Servicio API HTTP (Fastify 5)\n[Dominio · Aplicación · Infraestructura · Presentación]"]
    end

    subgraph Persistencia["🗄️ Persistencia Soberana Local"]
        DB[("Motor Relacional & Vectorial\n(PostgreSQL 18 + Trigramas + RRF)")]
        MediaStore[("Almacenamiento Multimedia Validado\n(Streaming Parcial HTTP 206)")]
    end

    PublicUser --> Gateway
    EditorialTeam --> Gateway
    Gateway --> PWA
    Gateway -->|"/api/* · /auth/*"| API
    API --> DB
    API --> MediaStore
```

### Principios de las Fronteras Arquitectónicas
1. **Despliegue Unificado de Mismo Origen (*Same-Origin*)**: En producción, tanto la aplicación web progresiva (PWA) como las rutas de datos y autenticación se sirven bajo un único origen a través de un proxy reverso endurecido, eliminando fricciones de red y reforzando la seguridad de las sesiones.
2. **Separación Estricta Cliente-Servidor**: El cliente web consume exclusivamente contratos HTTP validados y flujos de streaming multimedia; toda regla de negocio, normalización lingüística y control de permisos reside en el servidor.
3. **Aislamiento de Carga Pública vs. Administrativa**: El código del panel administrativo se empaqueta en un módulo diferido independiente, garantizando que el usuario público en zonas rurales descargue únicamente los recursos esenciales de consulta.

---

## 2. Organización Modular del Monorepo (`pnpm Workspaces`)

El ecosistema se gestiona como un monorepo gobernado por **Node.js 24 LTS**, **pnpm 10** y **TypeScript 5.9** con verificación estática unificada en **Biome 2.4**:

```text
misak-dictionary/
├── apps/
│   ├── web-client/             # Aplicación Web Progresiva (React 19 + Vite 7 + TailwindCSS 4 + Framer Motion 12)
│   └── backend-service/        # Servicio API HTTP (Fastify 5 + Prisma 7 + PostgreSQL 18, Clean Architecture)
├── data/
│   ├── taxonomy/v1/            # Manifiestos declarativos de la taxonomía territorial y slots de portada
│   └── lexicon/v1/             # Corpus curado (Sentidos, Formas Namtrik, Equivalencias y 41 Abreviaturas)
├── docker/                     # Definiciones de contenedores multi-stage de desarrollo y producción endurecida
├── docs/                       # Documentación maestra de arquitectura y estado del proyecto
├── scripts/                    # Guardas de calidad, validación de entorno y sincronización de herramientas
└── specs/                      # Especificaciones SDD (Constitución L0, Steering, ADRs L1 y Features EARS/Gherkin L2)
```

---

## 3. Clean Architecture en el Servicio Backend

El servidor (`apps/backend-service`) implementa **Clean Architecture** combinada con **Domain-Driven Design (DDD)**, donde las dependencias apuntan estrictamente hacia el núcleo de dominio:

```mermaid
graph TD
    Pres["Capa de Presentación y API\n(Controladores HTTP, Middlewares RBAC, Rutas Modulares)"] --> App["Capa de Aplicación\n(Casos de Uso Puros, Orquestación y Esquemas DTO)"]
    App --> Dom["Capa de Dominio\n(Entidades Léxicas/Taxonómicas, Reglas Culturales y Puertos I*Repository / I*Service)"]
    Infra["Capa de Infraestructura\n(Adaptadores de Persistencia, Criptografía Argon2id, Validador Binario y Streaming)"] -. Implementa Puertos .-> Dom
    Infra -. Provee Servicios .-> App
```

- **Dominio (`domain/`)**: Define las entidades puras (`SentidoLexico`, `FormaNamtrik`, `CampoSemantico`, `EquivalenciaBilingue`, `AbreviaturaGramatical`, `MedioCultural`, `User`) y los contratos de puerto (incluyendo `ISemanticEmbeddingProvider` para soberanía de IA local), sin depender de ningún framework.
- **Aplicación (`application/`)**: Ejecuta los casos de uso del negocio (búsqueda híbrida, ratificación cultural con bloqueo de auto-ratificación, gestión taxonómica con validación de dependencias, auditoría transaccional).
- **Infraestructura (`infrastructure/`)**: Implementa los repositorios optimizados sobre PostgreSQL 18, el motor de ranking híbrido RRF, el cifrado Argon2id y el validador de firmas binarias (*magic bytes*) para medios culturales.
- **Presentación y API (`presentation/` & `api/`)**: Expone las rutas públicas y administrativas con validación estricta de esquemas en tiempo de ejecución (Zod 4), control de frecuencia (*rate limiting*) y cabeceras de seguridad.
