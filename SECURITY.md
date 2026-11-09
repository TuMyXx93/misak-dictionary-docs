# Política de Seguridad y Salvaguarda Patrimonial 🛡️

La seguridad informática, la integridad editorial y la soberanía sobre el patrimonio lingüístico en **`Wamtɵrmarɵpik — Diccionario Misak`** constituyen una prioridad institucional de primer orden.

---

## 📋 Versiones Soportadas

| Versión | Estado de Soporte |
| :--- | :---: |
| **`v0.5.x`** (`v0.5.0-alpha.0`) | ✅ Soportada activamente |
| `< v0.5.0` | ❌ Obsoleta (actualizada por `Spec 001..012`) |

---

## 🔒 Reporte Responsable de Vulnerabilidades

Si identificas un posible riesgo de seguridad en la plataforma o en cualquiera de sus recursos asociados:

1. **NO abras un Issue público en GitHub** ni publiques detalles técnicos sensibles en canales abiertos.
2. Envía un reporte confidencial por correo electrónico a los canales institucionales:
   - `lingumisak@gmail.com`
   - `cabildoguambia@yahoo.es`
3. Incluye en tu comunicación:
   - Descripción clara del hallazgo y su impacto potencial.
   - Pasos reproducibles de forma ética y responsable.
   - Ámbito afectado (interfaz pública, flujo multimedia, panel editorial, etc.).

### Compromiso de Respuesta
- Acusaremos recibo de tu reporte en un plazo estimado de **24 a 48 horas hábiles**.
- Evaluaremos el hallazgo bajo nuestras puertas de seguridad (`version-gate` / `merge-gate`) y coordinaremos la remediación antes de cualquier divulgación.

---

## 🛡️ Pilares de Nuestra Postura de Seguridad (`ADR-0004`, `ADR-0005`, `ADR-0007`, `ADR-0008`)

1. **Criptografía y Sesión Híbrida Endurecida**:
   - Hashing de contraseñas con **Argon2id** bajo parámetros recomendados por OWASP.
   - Tokens de acceso efímeros mantenidos exclusivamente en memoria volátil (mitigación de exfiltración por XSS) y rotación automática de sesiones mediante cookies `HttpOnly` de mismo origen.
   - Protección contra fuerza bruta, bloqueo temporal automático ante intentos fallidos y cambio forzoso de contraseñas temporales.
2. **Gobernanza RBAC de 6 Roles y Principio de Cuatro Ojos**:
   - Separación estricta de funciones entre edición lexicográfica (`content_admin`) y ratificación cultural (`cultural_reviewer`), impidiendo la auto-ratificación a nivel de dominio y base de datos.
   - Bitácora de auditoría inmutable (`AuditLog`) para toda operación administrativa o editorial.
3. **Integridad Binaria Multimedia**:
   - Verificación estricta de firmas binarias reales (*magic bytes*) en servidor antes de aceptar cualquier audio o ilustración, almacenamiento opaco particionado y cabeceras de seguridad con Helmet (CSP, HSTS, `Cache-Control: no-store` en rutas protegidas).
4. **Soberanía de Datos Indígenas (Principios CARE) y Política Zero-Leak**:
   - Cero envío del corpus Namtrik a APIs externas comerciales de IA.
   - Separación estricta entre el repositorio privado de código fuente y este repositorio público de documentación conceptual y ejecutiva.
