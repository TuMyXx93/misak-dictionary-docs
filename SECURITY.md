# Política de Seguridad 🛡️

La seguridad y privacidad de los datos en la plataforma del **Diccionario Cultural Misak** es una prioridad fundamental, especialmente en lo relativo al resguardo de información y la integridad de los sistemas.

---

## 📋 Versiones Respaldadas

Actualmente proporcionamos actualizaciones de seguridad y correcciones para las siguientes versiones:

| Versión | Soportada |
|---|---|
| `v0.4.x` | Yes ✅ |
| `< v0.4.0` | No ❌ |

---

## 🔒 Reporte de Vulnerabilidades

Si descubres un problema o vulnerabilidad de seguridad en cualquier componente del ecosistema Diccionario Misak:

1. **NO** abras un Issue público en GitHub.
2. Envía un correo electrónico directo con los detalles técnicos a: `security@tumi-dev.org` o `lingumisak@gmail.com`.
3. Incluye en tu reporte:
   - Descripción detallada de la vulnerabilidad.
   - Pasos para reproducir el problema o PoC (Proof of Concept).
   - Componente o servicio afectado (`web-client`, `backend-service`, autenticación JWT, etc.).

### Tiempo de Respuesta
- Agradeceremos la recepción de tu reporte en un plazo máximo de **24 a 48 horas**.
- Proporcionaremos un tiempo estimado de resolución y te mantendremos informado sobre el avance del parche.

---

## 🛡️ Medidas de Seguridad Implementadas

- **Autenticación JWT**: Algoritmos seguros de firmas de tokens con rotación de refresh tokens.
- **Protección de Enlaces HTTP**: Inserción de cabeceras de seguridad con Helmet (HSTS, CSP, X-Frame-Options).
- **Control de Frecuencia (Rate Limiting)**: Prevención de ataques de fuerza bruta y denegación de servicio.
- **Validación de Entradas**: Sanitización estricta de todos los payloads HTTP usando schemas Zod.
