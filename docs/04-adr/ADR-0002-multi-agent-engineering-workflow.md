# ADR-0002: Arquitectura de Ingeniería Multi-Agente y Puertas de Calidad 📝

- **Estado**: Aceptada
- **Hito Asociado**: `Spec 001`

---

## 📌 Contexto
Para mantener una velocidad de entrega sostenida con estándares empresariales en un monorepo Full-Stack (Frontend PWA + Backend Clean Architecture + Base de Datos Relacional/Vectorial), se requería especializar los flujos de diseño, implementación, pruebas, revisión de código y operaciones.

## 💡 Decisión
Establecer una arquitectura de trabajo por roles especializados (**Arquitectura, Frontend, Backend, Testing, Revisión en Solo Lectura y DevSecOps**) gobernada por cuatro **Puertas de Calidad (*Gates*) obligatorias**:
1. **`version-gate`**: Verifica la consistencia de versiones y limpieza del árbol de trabajo antes de iniciar cualquier tarea.
2. **`gate-cultural`**: Asegura que cualquier modificación sobre nombres o categorías en lengua Namtrik cuente con respaldo documental del Equipo Lingüístico.
3. **`docs-gate`**: Garantiza que la documentación canónica y las métricas se actualicen en sincronía con el código.
4. **`merge-gate`**: Exige el paso del 100% de pruebas, análisis estático Biome v2, compilación limpia y commits firmados antes de promover cambios a la rama principal.

## ⚖️ Consecuencias
- **Positivas**: Cero regresiones en la rama principal, revisiones de arquitectura independientes en modo de solo lectura y paridad continua entre código y documentación.
