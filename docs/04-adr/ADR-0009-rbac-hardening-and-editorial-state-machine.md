# ADR-0009: Endurecimiento RBAC, Política Unificada de Rutas y Códigos de Conflicto Editorial 📝

- **Fecha**: 2026-11-11
- **Estado**: Aceptada
- **Hito Asociado**: `Spec 013` · Relacionada con [`ADR-0004`](ADR-0004-editorial-governance-and-role-separation.md)

---

## 📌 Contexto
Las pruebas integrales con roles editoriales reales identificaron tres brechas arquitectónicas en el flujo de gobierno editorial:
1. **Fragmentación de autorización en el cliente**: Las reglas de acceso administrativo estaban duplicadas en el enrutador, la barra lateral y la lógica de redirección post-login, sin validar `location.state.from`. Al cambiar entre usuarios de distinto rango, aparecían pantallas falsas de «Sin permiso».
2. **Pérdida de versión optimista y opacidad en `409 Conflict`**: Las mutaciones de ratificación y reversión admitían `version` opcional con respaldo `?? 1` y `AppError` carecía de un `code` estructurado para distinguir colisiones de concurrencia, auto-ratificación y estados inválidos.
3. **Asimetrías de permisos en servidor**: Rutas de borrado/papelera, reversión taxonómica, ajustes (`settings:manage`) y medios (`user.userId`) presentaban desalineaciones respecto a la matriz RBAC institucional, además de requerir bloqueo inmediato para cuentas suspendidas (`isActive: false`).

## 💡 Decisión
1. **Fuente Única de Verdad (`ADMIN_ROUTE_POLICIES`)**: Centralizar en `adminRoutes.ts` cada ruta administrativa, su permiso y elegibilidad de redirección (`canAccessAdminPath`, `firstAllowedRoute`), limpiando `location.state` en `handleLogout` y alineando `/admin/dashboard` a `dictionary:read`.
2. **Tipado Estricto de `version` y Semántica RFC 9110 (`AppError.code`)**: Exigir `version: number` obligatorio en ratificación/reversión individual o por lote (`snapshot`), diferenciando en `409 Conflict` los códigos `VERSION_CONFLICT`, `SELF_RATIFICATION_FORBIDDEN`, `ALREADY_RATIFIED`, `INVALID_EDITORIAL_STATE` y `BATCH_RATIFICATION_CONFLICT`; reservar `403` para `PERMISSION_DENIED`, `PASSWORD_CHANGE_REQUIRED` y `AUTH_ACCOUNT_SUSPENDED`.
3. **Alineación de Permisos y Lotes por Código**: Exigir `dictionary:delete` en `DELETE` y papelera (`requireSuperAdmin` en purga física), `taxonomy:revert` en `/revertir`, `settings:manage` en `/api/admin/settings*` (habilitando a `admin` y `super_admin`), validar pertenencia del `snapshot` por código jerárquico (`C1`, `C1.S1`) y unificar identidad `user.userId` en rutas multimedia.

## ⚖️ Consecuencias
- **Positivas**: Cero bloqueos falsos post-login, integridad estricta del flujo Editor → Revisor (`4` ojos), principio de menor privilegio efectivo y verificación por test de contrato entre políticas, permisos y roles.
- **Compromisos**: Las suites de pruebas y clientes deben enviar siempre la propiedad `version` real en mutaciones editoriales.
