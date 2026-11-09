# Modelo Conceptual de Dominio 🗄️

El modelo de datos de **`Wamtɵrmarɵpik — Diccionario Misak`** ha sido diseñado a partir de la estructura real del pensamiento y la lengua **Namtrik**, superando las limitaciones de los esquemas planos tradicionales mediante una arquitectura relacional, recursiva y matricial sobre **PostgreSQL 18** y **Prisma 7**.

---

## 1. Diagrama Conceptual de Entidades del Dominio

```mermaid
erDiagram
    CAMPO_SEMANTICO ||--o{ SUBCAMPO_SEMANTICO : "contiene (18 activos)"
    CAMPO_SEMANTICO ||--o| HOME_SLOT : "se proyecta en portada (7 slots)"
    SUBCAMPO_SEMANTICO ||--o{ MICROCAMPO : "contiene (34 de 1.er nivel)"
    MICROCAMPO ||--o{ MICROCAMPO : "anida recursivamente (Subniveles)"

    SENTIDO_LEXICO ||--|{ FORMA_NAMTRIK : "se realiza en (1..N variantes)"
    SENTIDO_LEXICO ||--o{ SENTIDO_UBICACION : "se ubica en (multinivel)"
    SENTIDO_LEXICO ||--o{ EQUIVALENCIA_BILINGUE : "indexa matriz (1.633 rel.)"
    SENTIDO_LEXICO ||--o{ MEDIO_CULTURAL : "ilustra / pronuncia"
    FORMA_NAMTRIK ||--o{ MEDIO_CULTURAL : "pronuncia variante"
    ABREVIATURA_GRAMATICAL ||--o{ FORMA_NAMTRIK : "clasifica (41 oficiales)"

    CAMPO_SEMANTICO ||--o{ SENTIDO_UBICACION : "alberga términos directos"
    SUBCAMPO_SEMANTICO ||--o{ SENTIDO_UBICACION : "alberga términos directos"
    MICROCAMPO ||--o{ SENTIDO_UBICACION : "alberga términos"

    USUARIO_INSTITUCIONAL ||--o{ SENTIDO_LEXICO : "edita / ratifica (4 ojos)"
    USUARIO_INSTITUCIONAL ||--o{ BITACORA_AUDITORIA : "genera trazabilidad"
```

---

## 2. Los Cuatro Subdominios del Sistema

### 2.1 Subdominio de Taxonomía Territorial Recursiva
- **Campos Semánticos (`CampoSemantico`)**: Las raíces temáticas de primer nivel (*Ya*, *Ya tul*, *Tra tul*, *Kau ushamera*).
- **Espacios de Portada (`HomeSlot`)**: Los 7 puntos de entrada de la constelación principal, que desacoplan la visualización de los 7 campos cosmológicos respecto del estado de avance de su ingesta documental.
- **Subcampos (`SubcampoSemantico`) y Microcampos (`Microcampo`)**: Permiten organizar el léxico en niveles progresivos de especificidad. La entidad `Microcampo` soporta **recursividad controlada** (relación padre-hijo con nivel de profundidad y prevención de ciclos) para representar subniveles temáticos sin límite artificial.

### 2.2 Subdominio Léxico, Matricial y Gramatical
- **Sentido Léxico (`SentidoLexico` — `1.351` activos)**: Núcleo conceptual de cada entrada. Almacena su código estable dentro del árbol, tipo (`estandar` o `dialogico`), glosa en castellano, explicación ampliada, oración de contexto en Namtrik, nombre científico biológico (`nombreCientifico`), campos de réplica dialógica, estado editorial (`borrador` | `ratificado`) y representación vectorial opcional para búsqueda semántica local.
- **Forma Namtrik (`FormaNamtrik` — `1.451` activas)**: Modela cada variante ortográfica, fonética o dialectal del sentido (`orden = 1` como lema principal, `V. 1..3` como variantes), junto con su marca de neologismo (`esNeologismo`), número de homónimo y categoría gramatical.
- **Ubicación Polimórfica (`SentidoUbicacion`)**: Permite asociar un sentido exactamente a un contenedor de nivel Campo, Subcampo o Microcampo/Subnivel con orden de aparición determinista.
- **Matriz de Equivalencias Bilingüe (`EquivalenciaBilingue` — `1.633` indexadas)**: Conecta cada sentido con sus términos clave en castellano y raíces en Namtrik clasificados por tipo de relación (`glosa_directa`, `sub_acepcion`, `nucleo_nominal`, `raiz_morfologica`, `sinonimo_es`, `hiperonimo`, `afinidad_cultural`) y ponderados por peso semántico.
- **Catálogo de Abreviaturas (`AbreviaturaGramatical` — `41` oficiales)**: Entidad gobernada que centraliza los códigos lingüísticos oficiales (`adj.`, `v. pos.`, `neol.`, `plac.`, `plaq.`, `Zool.`, etc.) y protege su integridad referencial frente a eliminaciones en uso.

### 2.3 Subdominio de Medios Culturales
- **Medio Cultural (`MedioCultural`)**: Representa grabaciones de voz de hablantes nativos e ilustraciones/fotografías etnográficas identificadas por UUID público opaco, con validación de integridad criptográfica (SHA-256), metadatos de hablante/autor, variante dialectal, licencia comunitaria Misak y estado de ratificación propio.

### 2.4 Subdominio de Gobernanza, Identidad y Auditoría
- **Usuarios, Roles y Permisos (`RBAC`)**: Modela los 6 roles institucionales y sus permisos granulares.
- **Trazabilidad Editorial (`4 Ojos`)**: Cada entidad cultural registra por separado quién realizó la última edición y quién ejecutó la ratificación cultural, haciendo cumplir a nivel de motor relacional la invariante de que ningún registro puede figurar como `ratificado` sin fecha y autoridad verificada.
- **Bitácora de Auditoría (`AuditLog`)**: Registro histórico inmutable de todas las operaciones administrativas y editoriales con instantáneas del estado anterior y posterior.
