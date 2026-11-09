# Soberanía de Datos Indígenas (Principios CARE) y Postura de Seguridad 🛡️

La arquitectura de **`Wamtɵrmarɵpik — Diccionario Misak`** trata la seguridad informática y la soberanía cultural como una sola disciplina: proteger la plataforma significa proteger el patrimonio intelectual colectivo del **Pueblo Indígena Misak**.

---

## 1. Implementación Arquitectónica de los Principios CARE

El proyecto adopta los **Principios CARE para la Gobernanza de Datos Indígenas** (*Global Indigenous Data Alliance*) directamente en el diseño de su software:

| Principio CARE | Significado Institucional | Materialización en la Arquitectura de `Wamtɵrmarɵpik` |
| :--- | :--- | :--- |
| **C — Collective Benefit**<br>*(Beneficio Colectivo)* | Los datos deben diseñarse para servir a la comunidad titular en su lengua y contexto territorial. | Organización por **Campos Semánticos Territoriales** (*Ya*, *Ya tul*, *Tra tul*, *Kau ushamera*), primacía del Namtrik sobre el castellano y operación **PWA Offline-First** para escuelas y veredas de Guambia. |
| **A — Authority to Control**<br>*(Autoridad para Controlar)* | El pueblo indígena tiene el derecho soberano de gobernar, aprobar y decidir qué se publica. | Rol institucional exclusivo `cultural_reviewer` (Equipo Lingüístico / Cabildo), bloqueo de auto-ratificación, bandera global de publicación (`PUBLIC_ONLY_RATIFIED`) y protección `409 Conflict` contra borrado de nodos o abreviaturas en uso. |
| **R — Responsibility**<br>*(Responsabilidad)* | Quienes desarrollan y custodian el sistema deben garantizar trazabilidad, calidad y formación. | Bitácora de auditoría inmutable (`AuditLog`) en cada cambio, especificaciones auditables (SDD) y **994+13 pruebas automatizadas** que impiden regresiones sobre los términos ratificados. |
| **E — Ethics**<br>*(Ética y Cero Exfiltración)* | Minimizar daños y evitar que el patrimonio indígena sea explotado por terceros sin consentimiento. | **Arquitectura de Búsqueda Híbrida 100% Local**: el puerto de *embeddings* semánticos (`ISemanticEmbeddingProvider`) y el motor `pgvector` operan sin enviar jamás textos en Namtrik ni voces nativas a APIs comerciales externas de IA. |

---

## 2. Defensa en Profundidad y Seguridad de Aplicaciones

### 2.1 Criptografía de Contraseñas y Ciclo de Sesión Híbrido
- **Hashing Criptográfico Moderno**: Las credenciales administrativas se protegen mediante **Argon2id** (algoritmo ganador de la *Password Hashing Competition* y recomendado por OWASP), con migración transparente automática para cuentas previas.
- **Mitigación de Exfiltración XSS**: El token de acceso de corta duración se mantiene **exclusivamente en la memoria volátil** de la aplicación cliente (nunca en `localStorage` ni `sessionStorage`), acompañado de renovación automática coordinada (*single-flight refresh*) mediante cookies seguras `HttpOnly` de mismo origen.
- **Protección contra Fuerza Bruta y Ciclo de Claves**: Control de frecuencia estricto en el inicio de sesión, bloqueo temporal automático ante intentos fallidos consecutivos y flujo obligatorio de cambio de contraseña cuando un administrador genera una clave temporal.

### 2.2 Seguridad en Carga y Streaming de Medios Culturales
- **Inspección Binaria (*Magic Bytes*)**: Antes de almacenar cualquier grabación de voz o imagen cultural, el servidor inspecciona los primeros bytes binarios reales del archivo para verificar que correspondan exactamente a formatos de audio o imagen autorizados, rechazando archivos ejecutables o extensiones falsificadas.
- **Almacenamiento Opaco y Aislado**: Los archivos se persisten fuera del árbol web público utilizando identificadores únicos opacos (UUIDv4), previniendo ataques de recorrido de directorios (*Path Traversal*).

### 2.3 Endurecimiento de Infraestructura Contenedorizada
- **Principio de Mínimo Privilegio**: Los contenedores de producción se ejecutan con usuarios sin privilegios de superusuario (`non-root`), sistemas de archivos raíz en **modo solo lectura (`read_only`)**, eliminación de capacidades de kernel innecesarias (`cap_drop: ALL`) y aislamiento de la base de datos en una red interna sin puertos expuestos al exterior.
- **Cabeceras de Seguridad y No-Almacenamiento en Caché**: Implementación de políticas de seguridad de contenido (CSP) con Helmet y cabeceras estrictas `Cache-Control: no-store` en todas las respuestas de autenticación y administración.
