# Esquema de Base de Datos & ORM 🗄️

El modelo de persistencia del sistema está construido sobre **PostgreSQL 18.1** utilizando **Prisma ORM 7.0** con drivers relacionales optimizados (`@prisma/adapter-pg`).

---

## 📊 Diagrama Entidad-Relación (Simplificado)

```mermaid
erDiagram
    WORD ||--o{ WORD_MEDIA : contains
    WORD }|--|| SEMANTIC_SUBCATEGORY : belongs_to
    SEMANTIC_CATEGORY ||--|{ SEMANTIC_SUBCATEGORY : contains
    SEMANTIC_SUBCATEGORY ||--o{ SEMANTIC_MICROCATEGORY : contains
    USER ||--o{ AUDIT_LOG : generates
    USER }|--|| ROLE : assigned

    WORD {
        string id PK
        string term_namtrik
        string term_spanish
        string phonetic_ipa
        string description
        string subcategory_id FK
        datetime created_at
        datetime updated_at
        datetime deleted_at
    }

    SEMANTIC_CATEGORY {
        string id PK
        string name_namtrik
        string name_spanish
        string icon_slug
    }

    USER {
        string id PK
        string email
        string password_hash
        string role_id FK
        boolean active
    }
```

---

## ⚡ Extensiones e Índices PostgreSQL

Para maximizar el rendimiento de búsqueda en textos bilingües, el esquema aplica extensiones nativas de PostgreSQL:

1. `citext`: Permite comparaciones e búsquedas insensibles a mayúsculas/minúsculas sin costo adicional en CPU.
2. `pg_trgm`: Habilita la creación de **Índices GIN trigram** para tolerar pequeñas variaciones tipográficas en búsquedas Namtrik.
3. `unaccent`: Remueve tildes y caracteres especiales dinámicamente en consultas de texto completo.

### Índices Destacados
- **GIN Index sobre `term_namtrik`**: Permite autocompletado instantáneo en búsquedas en Namtrik.
- **GIN Index sobre `term_spanish`**: Autocompletado optimizado en Español.
- **B-Tree Index sobre `subcategory_id`**: Filtrado rápido por jerarquía semántica.
