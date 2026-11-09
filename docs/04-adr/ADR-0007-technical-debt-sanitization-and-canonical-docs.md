# ADR-0007: Saneamiento Integral de Deuda Técnica, Unificación de Marca y Despliegue Endurecido 📝

- **Estado**: Aceptada
- **Hito Asociado**: `Spec 011`

---

## 📌 Contexto
Tras completar las primeras diez especificaciones del sistema, coexistían en el repositorio elementos transicionales de las fases iniciales (componentes previos al modelo `Sentido + Formas`, denominaciones dispares del proyecto e iconos preliminares de la PWA). Se requería consolidar una línea base limpia, unificar la marca institucional y asegurar una topología contenedorizada de producción bajo estándares de seguridad modernos.

## 💡 Decisión
1. **Retiro de Código Legado y Estrategia de Reproducibilidad de Esquema**: Eliminar del código de aplicación todos los componentes y rutas de administración heredados, manteniendo la reproducibilidad lineal e íntegra del historial de migraciones de base de datos.
2. **Unificación Institucional de Marca**: Estandarizar en toda la plataforma, manifiesto PWA, metadatos y documentación canónica la denominación oficial **`Wamtɵrmarɵpik — Diccionario Misak`** (y **`Diccionario Misak`** en formato corto), junto con los iconos binarios oficiales en los cuatro colores sagrados (`#E52D6D`, `#0055AA`, `#FFFFFF`, `#000000`).
3. **Topología Contenedorizada Multi-Stage de Mismo Origen**: Estructurar el despliegue productivo con imágenes mínimas sin dependencias de desarrollo, ejecución sin privilegios (`non-root`), sistema de archivos en solo lectura y un único punto de entrada HTTP mediante proxy reverso de mismo origen con soporte para streaming multimedia sin *buffering*.

## ⚖️ Consecuencias
- **Positivas**: Cero código muerto en los paquetes de producción, coherencia total de marca y superficie de red mínima en despliegue.
