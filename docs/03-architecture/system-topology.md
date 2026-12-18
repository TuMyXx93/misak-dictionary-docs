# Topología del Sistema, Monorepo y Clean Architecture 🌐

**`Wamtɵrmarɵpik — Diccionario Misak`** (`v0.9.0`) está construido sobre una arquitectura moderna, tipada de extremo a extremo y desacoplada, optimizada para operar tanto en contenedores Docker locales/VPS como en entorno cloud a `` `$0 USD` `` (`ADR-0013`, `ADR-0015`, `Spec 023`).

---

## 1. Topología General del Ecosistema

```mermaid
flowchart LR
    subgraph Usuarios["👥 Personas Usuarias"]
        PublicUser["Comunidad Misak · Estudiantes · Investigadores"]
        EditorialTeam["Equipo Lingüístico · Autoridades Cabildo"]
    end

    subgraph Edge["🌐 Capa de Entrega (Mismo Origen)"]
        Gateway["BFF Edge (Cloudflare Pages Functions)\no Nginx Reverse Proxy (Docker)"]
        PWA["Web Client PWA (React 19 + Vite 8 + Andika)\n[Bundle Público 81.28 kB / 4 Chunks Admin Aislados]"]
    end

    subgraph Core["⚙️ Núcleo de Aplicación (Clean Architecture)"]
        API["Servicio API HTTP (Fastify 5 + Node 24)\n[Dominio · Aplicación · Infraestructura · Presentación]"]
    end

    subgraph Persistencia["🗄️ Persistencia Soberana y Almacenamiento"]
        DB[("PostgreSQL 18.6 + pgvector\n(Trigramas + RRF + 19 Migraciones)")]
        MediaStore[("IStorageService POSIX\n(storage/media en Docker · R2_MEDIA_BUCKET en Cloud)")]
    end

    PublicUser --> Gateway
    EditorialTeam --> Gateway
    Gateway --> PWA
    Gateway -->|"/api/* · /auth/* (X-Misak-Edge-Secret)"| API
    Gateway -->|"/api/media/:uuid/stream (200/206 anti-SSRF + 415)"| MediaStore
    API --> DB
    API --> MediaStore
```

### Principios de las Fronteras Arquitectónicas
1. **Despliegue Unificado de Mismo Origen (*Same-Origin*)**: Tanto la PWA como `/api/*`, `/auth/*` y el streaming de medios (`/api/media/:uuid/stream`) operan bajo un único origen (`https://<PUBLIC_DOMAIN>` en cloud mediante Pages Functions `proxy.ts` + `stream.ts`, o Nginx en Docker), preservando cookies `HttpOnly` en Safari/iOS y aplicando `X-Content-Type-Options: nosniff` + allowlist cerrada de `10` MIMEs (`415 INVALID_MEDIA_CONTENT_TYPE` fail-closed).
2. **Separación Estricta Cliente-Servidor**: El cliente web consume únicamente contratos HTTP validados y flujos de streaming multimedia; toda regla de negocio, normalización UTS #39, validación de *magic bytes* (incluyendo detección de firmas peligrosas y MPEG Layer III) y control RBAC reside en el servidor.
3. **Aislamiento de Carga Pública vs. Administrativa**: El espacio editorial se divide en `4` chunks independientes (`admin`, `admin-editorial`, `admin-home`, `admin-media-governance`) excluidos del precache Workbox, reduciendo el bundle público inicial a **`81.28 kB`** (`-65.66 %`).

---

## 2. Organización Modular del Monorepo (`pnpm Workspaces`)

El ecosistema se gestiona como un monorepo gobernado por **Node.js `24.15.0` LTS**, **pnpm `10.20.0`** y **TypeScript `5.9.3`** con verificación estática unificada en **Biome `2.4.6`** (`518` archivos / `0` errores):

```text
misak-dictionary/
├── apps/
│   ├── web-client/             # PWA (React 19.2 + Vite 8.3 Rolldown/Oxc + TailwindCSS 4.2 + Framer Motion 12)
│   │   └── functions/          # Cloudflare Pages Functions BFF (proxy.ts + stream.ts anti-SSRF + allowlist 10 MIMEs)
│   └── backend-service/        # API HTTP (Fastify 5.8 + Prisma 7.4 + PostgreSQL 18.6, Clean Architecture)
├── data/
│   ├── taxonomy/v1/            # Taxonomía declarativa oficial (76 nodos C1..C6 + 6 Home Slots dinámicos)
│   └── lexicon/v1/             # Corpus curado (1.671 sentidos, 1.789 formas Namtrik y 46 abreviaturas)
├── docker/                     # Contenedores multi-stage de desarrollo y producción endurecida (media_data)
├── docs/                       # Documentación maestra del código fuente (project.md, CURRENT-STATE.md)
├── scripts/                    # Guardas de runtime, presupuesto de bundle y sincronización de agentes
└── specs/                      # Especificaciones SDD (Constitución L0, Steering, ADR-0001..0016 y Specs 001..023)
```

---

## 3. Clean Architecture en el Servicio Backend

El servidor (`apps/backend-service`) implementa **Clean Architecture** combinada con **Domain-Driven Design (DDD)**:

```mermaid
graph TD
    Pres["Capa de Presentación y API\n(Controladores HTTP, edgeProxyGuard, publicAccessGuard, RBAC, 415)"] --> App["Capa de Aplicación\n(Casos de Uso Puros, Orquestación y Esquemas Zod)"]
    App --> Dom["Capa de Dominio\n(Entidades Léxicas/Taxonómicas/DAM y Puertos I*Repository / I*Service)"]
    Infra["Capa de Infraestructura\n(Prisma 7 PG 18, Argon2id, sharp CDR WebP, MagicBytes, Local/S3StorageAdapter)"] -.->|"Implementa Puertos"| Dom
    Infra -.->|"Provee Servicios"| App
```

- **Dominio (`domain/`)**: Define entidades puras (`SentidoLexico`, `FormaNamtrik`, `CampoSemantico`, `EquivalenciaBilingue`, `AbreviaturaGramatical`, `MedioCultural`, `HeroSlide`, `TaxonomiaMedio`, `User`) y puertos (`IStorageService`, `ISemanticEmbeddingProvider`).
- **Aplicación (`application/`)**: Casos de uso puros (búsqueda híbrida RRF compatible con formato inline, ratificación con OCC `version`, consolidación idempotente de duplicados `lexicon:consolidate`, carga multimedia fail-closed `UploadMediaUseCase`, gestión taxonómica `409`, auditoría transaccional).
- **Infraestructura (`infrastructure/` & `shared/`)**: Adaptadores Prisma sobre PostgreSQL 18, Argon2id, `sharp` CDR WebP, extractor OOXML endurecido (`ooxmlWorkbookReader.ts` con runs `<b/>`/`<i/>` y cotas anti-*ZIP bomb*), `detectDangerousSignature` + validación MPEG Layer III, `LocalStorageAdapter` / `S3StorageAdapter` (`<R2_MEDIA_BUCKET>`), `RefreshGraceStore` (`15 s`), `rbacMicroCache` (`15 s`), `RatifiedMediaMetaCache` (`60 s`) y `SystemSettingsService`.
- **Presentación y API (`presentation/` & `api/`)**: Rutas `/auth/*`, `/api/dictionary/*`, `/api/public/status`, `/api/media/*` y `/api/admin/*` protegidas por `edgeProxyGuard`, `publicAccessGuard`, validación de enteros positivos, allowlist `10` MIMEs (`415`), `Content-Disposition` saneado (`<= 180` chars) y cabeceras `nosniff` / `no-store`.

👉 Consulta la vista física de despliegue en nube en **[Arquitectura de Despliegue y Operación (`$0 USD`)](deployment-and-operations.md)**.
