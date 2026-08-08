# Documentación de API RESTful 🌐

El backend del **Diccionario Cultural Misak** expone un conjunto de 27 endpoints HTTP orientados a recursos estructurados en dos grandes grupos: **API Pública** y **API Administrativa & Auth**.

---

## 📌 Grupos de Endpoints

| Documento | Descripción | Endpoints | Autenticación |
|---|---|---|---|
| 🔓 **[API Pública](public-api.md)** | Consulta léxica, detalles de términos y jerarquía semántica | 12 | No requerida |
| 🔐 **[API Autenticada & RBAC](auth-api.md)** | Autenticación JWT, refresh tokens y CRUD administrativo | 15 | Requerida (JWT Bearer) |

---

## 🚦 Formato de Respuestas Estándar

Todas las respuestas de la API siguen una estructura JSON consistente:

### Respuesta Exitosa (`200 OK`, `201 Created`)
```json
{
  "success": true,
  "data": { ... },
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 150
  }
}
```

### Respuesta de Error (`400 Bad Request`, `401 Unauthorized`, `404 Not Found`)
```json
{
  "success": false,
  "error": {
    "code": "INVALID_INPUT",
    "message": "El término en Namtrik es requerido",
    "details": []
  }
}
```
