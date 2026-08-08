# ADR-003: Selección de PostgreSQL 18 + Prisma 7 ORM 📝

- **Estado**: Aceptado
- **Fecha**: 2025-09-01

---

## 📌 Contexto
Se requería un motor de base de datos relacional robusto con capacidades avanzadas de búsqueda de texto completo y manejo de variaciones léxicas en Namtrik y Español.

## 💡 Decisión
Seleccionar **PostgreSQL 18.1** enriquecido con extensiones `citext`, `pg_trgm`, `unaccent` y utilizar **Prisma 7.0** como el ORM de acceso a datos con `@prisma/adapter-pg`.

## ⚖️ Consecuencias

### Positivas
- Búsqueda difusa (*fuzzy search*) eficiente con trigramas en Namtrik.
- Esquema de base de datos completamente tipado en TypeScript.
- Migraciones declarativas gestionadas y auditadas.

### Negativas / Mitigaciones
- Prisma 7 requirió adaptar drivers nativos para compatibilidad completa con el motor de PostgreSQL 18, resuelto mediante el adaptador oficial `pg`.
