# ADR-002: Implementación de Clean Architecture en Backend 📝

- **Estado**: Aceptado
- **Fecha**: 2025-08-15

---

## 📌 Contexto
El servicio API backend requiere respaldar la lógica léxica y las reglas de gobernanza comunitaria con alta mantenibilidad y testabilidad independientemente del framework web o la base de datos subyacente.

## 💡 Decisión
Se estructuró el backend aplicando los 4 niveles de **Clean Architecture** (Dominio, Aplicación, Infraestructura y Presentación).

## ⚖️ Consecuencias

### Positivas
- Testabilidad excepcional: 246 pruebas automatizadas ejecutables sin levantar un servidor HTTP ni conectarse a una base de datos real.
- Desacoplamiento total: La lógica de negocio (`domain/`) no depende de Prisma ni de Fastify.

### Negativas / Mitigaciones
- Requiere escribir más código de boilerplate (interfaces y DTOs), lo cual se mitigó generando patrones claros reutilizables en los casos de uso.
