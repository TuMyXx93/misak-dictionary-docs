# ADR-0004: Sesión Administrativa Híbrida y Separación de Funciones en Gobierno Editorial 📝

- **Estado**: Aceptada
- **Hitos Asociados**: `Spec 002`, `Spec 006`, `Spec 008`

---

## 📌 Contexto
El panel administrativo donde el Equipo Lingüístico y el Cabildo gestionan el patrimonio léxico requiere dos garantías críticas:
1. **Seguridad de Sesión contra XSS**: Almacenar tokens de larga duración en el almacenamiento local del navegador (`localStorage`) expone las sesiones administrativas si ocurriera una inyección de scripts.
2. **Integridad del Proceso de Ratificación Cultural**: Quien redacta o transcribe un borrador léxico no debe poder auto-aprobar su propio cambio sin la revisión independiente de la autoridad lingüística.

## 💡 Decisión
1. **Modelo de Sesión Híbrida en Memoria**: El token de acceso de corta duración se mantiene exclusivamente en la memoria volátil del cliente web, combinándose con renovación automática coordinada (*single-flight*) mediante cookies seguras `HttpOnly` de mismo origen y hashing de contraseñas con **Argon2id**.
2. **Separación de Funciones a Nivel de Dominio y Base de Datos**:
   - Cada nodo taxonómico y sentido léxico registra por separado al **último editor** y al **revisor que ratifica**.
   - El sistema bloquea cualquier intento de auto-ratificación: el rol `cultural_reviewer` valida ediciones realizadas por otros miembros del equipo.
   - Cualquier edición posterior sobre el contenido cultural de un término `ratificado` lo devuelve automáticamente al estado `borrador` para exigir una nueva revisión.
3. **Ratificación por Lote con Control de Concurrencia y Papelera Protegida**: La aprobación masiva por microcampo verifica instantáneas de versión para evitar aprobar ediciones concurrentes no revisadas, y la eliminación física exige retención previa en papelera y ausencia total de dependencias.

## ⚖️ Consecuencias
- **Positivas**: Resguardo institucional del patrimonio Misak, trazabilidad completa en bitácora de auditoría inmutable y protección robusta de las cuentas editoriales.
