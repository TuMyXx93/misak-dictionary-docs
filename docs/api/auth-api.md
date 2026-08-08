# API Autenticada & Control de Acceso (RBAC) 🔐

Los endpoints administrativos requieren la inclusión de una cabecera HTTP de autorización con un token JWT válido:
`Authorization: Bearer <access_token>`

---

## 🔑 Endpoints de Autenticación (`/api/v1/auth`)

### `POST /api/v1/auth/login`
Autentica un usuario administrativo y retorna un `accessToken` (expira en 15 minutos) y un `refreshToken` (expira en 7 días).

### `POST /api/v1/auth/refresh`
Renueva el `accessToken` activo enviando un `refreshToken` válido.

### `POST /api/v1/auth/logout`
Revoca la sesión activa e invalida los tokens en el servidor.

---

## ⚙️ Endpoints CRUD de Gestión Léxica (`/api/v1/admin`)

- `POST /api/v1/admin/words`: Registra un nuevo término léxico (Requiere rol `content_admin` o `super_admin`).
- `PUT /api/v1/admin/words/:id`: Actualiza la definición o atributos de un término.
- `DELETE /api/v1/admin/words/:id`: Realiza eliminación lógica (*soft delete*) marcando el campo `deletedAt`.
- `POST /api/v1/admin/words/:id/review`: Registra la aprobación cultural del Cabildo (Requiere rol `cultural_reviewer`).

---

## 🛡️ Matriz de Roles y Permisos (RBAC)

| Rol | Consultar | Sugerir | Editar | Validar Culturalmente | Administrar Usuarios |
|---|:---:|:---:|:---:|:---:|:---:|
| `public_guest` | ✅ | ❌ | ❌ | ❌ | ❌ |
| `analytics_viewer` | ✅ | ❌ | ❌ | ❌ | ❌ |
| `content_admin` | ✅ | ✅ | ✅ | ❌ | ❌ |
| `cultural_reviewer` | ✅ | ✅ | ❌ | ✅ | ❌ |
| `super_admin` | ✅ | ✅ | ✅ | ✅ | ✅ |
