# Modelo Conceptual de Dominio 🗄️

El modelo de datos de **`Wamtɵrmarɵpik — Diccionario Misak`** (`v0.8.0`) ha sido diseñado a partir de la estructura real del pensamiento y la lengua **Namtrik**, evolucionando a lo largo de **`19` migraciones Prisma (`0001`–`0019`)** sobre **PostgreSQL 18.6 (`pgvector`)** y **Prisma 7.4**.

---

## 1. Diagrama Conceptual de Entidades del Dominio

```mermaid
erDiagram
    CAMPO_SEMANTICO ||--o{ SUBCAMPO_SEMANTICO : "contiene (27 activos)"
    CAMPO_SEMANTICO ||--o| HOME_SLOT : "se proyecta en portada (6 activos → N)"
    SUBCAMPO_SEMANTICO ||--o{ MICROCAMPO : "contiene (34 de 1.er nivel)"
    MICROCAMPO ||--o{ MICROCAMPO : "anida recursivamente (9 subniveles)"

    SENTIDO_LEXICO ||--|{ FORMA_NAMTRIK : "se realiza en (1..N in-place)"
    SENTIDO_LEXICO ||--o{ SENTIDO_UBICACION : "se ubica en (multinivel)"
    SENTIDO_LEXICO ||--o{ EQUIVALENCIA_BILINGUE : "indexa matriz (1.960+ rel.)"
    SENTIDO_LEXICO ||--o{ MEDIO_CULTURAL : "ilustra / pronuncia"
    FORMA_NAMTRIK ||--o{ MEDIO_CULTURAL : "pronuncia variante (forma_id)"
    ABREVIATURA_GRAMATICAL ||--o{ FORMA_NAMTRIK : "clasifica (46 oficiales)"

    MEDIO_CULTURAL ||--o{ MEDIO_VARIANTE : "genera derivados WebP (4 perfiles)"
    MEDIO_CULTURAL ||--o{ HERO_SLIDE : "presenta en portada (uq activo)"
    MEDIO_CULTURAL ||--o{ TAXONOMIA_MEDIO : "portada unica o galeria"

    CAMPO_SEMANTICO ||--o{ TAXONOMIA_MEDIO : "asocia portada/galeria"
    SUBCAMPO_SEMANTICO ||--o{ TAXONOMIA_MEDIO : "asocia portada/galeria"
    MICROCAMPO ||--o{ TAXONOMIA_MEDIO : "asocia portada/galeria"

    USUARIO_INSTITUCIONAL ||--o{ SENTIDO_LEXICO : "edita / ratifica (4 ojos + OCC)"
    USUARIO_INSTITUCIONAL ||--o{ BITACORA_AUDITORIA : "genera trazabilidad"
```

---

## 2. Los Cinco Subdominios del Sistema

### 2.1 Subdominio de Taxonomía Territorial Recursiva (`76` Nodos)
- **Campos Semánticos (`CampoSemantico` — `6` activos)**: *Ya* (`C1`), *Ya tul* (`C2`), *Tra tul* (`C3`), *Kau ushamera* (`C4`), *Tusrmera* (`C5`, sin subcampos) y *Namui nu pirɵ* (`C6`, `9` subcampos).
- **Espacios de Portada (`HomeSlot` — `6` activos extensibles a `N`)**: Vinculación 1:1 dinámica con `C1..C6` (`posicion`, `clave`, `etiqueta`), migrados de `7` slots fijos a lista extensible `.min(1)` en `Spec 019`.
- **Subcampos (`27`) y Microcampos (`43`: `34` nivel 1 + `9` subniveles recursivos)**: Jerarquía con prevención de ciclos, protección `409 Conflict` ante dependencias y conteo exclusivo de registros activos (`deleted_at IS NULL`).

### 2.2 Subdominio Léxico, Matricial y Gramatical
- **Sentido Léxico (`SentidoLexico` — `1.671` activos)**: Identificado por `codigo` de negocio estable e inmutable (desacoplado de `posicion` y fila Excel, `ADR-0014`), tipo (`estandar` | `dialogico`), glosa, explicación, contexto, `nombreCientifico`, vector `pgvector`, estado (`borrador` | `ratificado`), `version` OCC y borrado lógico `deletedAt`.
- **Forma Namtrik (`FormaNamtrik` — `1.789` activas)**: Variantes ordenadas (`orden = 1` lema principal, `V. 1..3`, homónimos, `esNeologismo`), reconciliadas *in-place* por `orden` para preservar `medios_culturales.forma_id`.
- **Ubicación Polimórfica (`SentidoUbicacion`)**, **Matriz Bilingüe (`EquivalenciaBilingue` — `1.960` en Neon / `2.055` en local)** y **Catálogo de Abreviaturas (`AbreviaturaGramatical` — `46` oficiales)** con protección `409 Conflict`.

### 2.3 Subdominio Multimedia DAM, WebP y Colocación Visual (`Spec 017`)
- **Medio Cultural (`MedioCultural`)**: Recurso multimedia con clave lógica POSIX (`objectKey`), SHA-256 (deduplicación CAS), `altText`, `consentimientoComunitario`, `licenciaComunitaria`, estado editorial y `version` OCC.
- **Variantes WebP (`MedioVariante` — `medios_variantes`)**: Derivados generados con `sharp` sin EXIF/GPS (`thumb_320`, `card_640`, `medium_1024`, `hero_1600`).
- **Diapositivas Hero (`HeroSlide` — `hero_slides`)**: Referencia a `medio_id` con índice único parcial `uq_hero_slides_medio_active`, punto focal separado escritorio/móvil (`focal_x/y`, `mobile_focal_x/y`), *scrim*, vigencia y `version` OCC.
- **Medios Taxonómicos (`TaxonomiaMedio` — `taxonomia_medios`)**: Vínculo con exactamente un nodo taxonómico mediante `CHECK (num_nonnulls(...) = 1)`, `rol IN ('portada', 'galeria')` e índices únicos parciales que garantizan a lo sumo una portada activa por nodo.

### 2.4 Subdominio de Gobernanza, Configuración y Auditoría
- **Usuarios, Roles, Permisos y Sesiones (`RBAC` + CAS)**: 6 roles institucionales y `Session` con rotación atómica CAS (`revoked_at IS NULL`).
- **Ajustes Gobernados (`SystemSetting`)**: Almacena `PUBLIC_ONLY_RATIFIED`, `PUBLIC_ACCESS_ENABLED` (default `true`, `v0.7.1`) y `HOME_HERO_CONFIG` (validado por Zod con `version` OCC).
- **Bitácora de Auditoría (`AuditLog`)**: Registro inmutable de acciones editoriales, administrativas y consolidaciones (`LEXICON_DEDUPLICATE`, `settings:manage`, `MEDIA_UPLOAD`, `MEDIA_UPDATE`, `ratify_batch`).

> **Nota sobre Esquema Transicional (`ADR-0007`):** Las tablas heredadas vacías (`PalabraModelo1`, `PalabraModelo2`, `PalabraM1Microcampo`, `PalabraM2Microcampo`, `PasswordReset`) permanecen en `prisma/schema.prisma` sin filas activas para garantizar la reproducibilidad lineal de las migraciones `0001`–`0019` hasta su retiro físico programado.
