# ADR-001: Adopción de Monorepo con pnpm Workspaces 📝

- **Estado**: Aceptado
- **Fecha**: 2025-08-01

---

## 📌 Contexto
El proyecto Diccionario Misak involucra múltiples aplicaciones (Web Client PWA, Backend REST Service, Prototipos) y paquetes compartidos de tipos TypeScript. Mantener repositorios independientes generaba desincronización en las definiciones de API y duplicación de dependencias.

## 💡 Decisión
Se decidió unificar el desarrollo en una estructura de **Monorepo** administrada mediante **pnpm workspaces**.

## ⚖️ Consecuencias

### Positivas
- Reutilización instantánea de tipos TypeScript mediante el paquete `@packages/shared-types`.
- Instalación de dependencias eficiente y ultrarrápida gracias al almacenamiento por enlace simbólico (*hard-linking*) de `pnpm`.
- Ejecución de comandos y pruebas globales coordinadas en una sola llamada.

### Negativas / Mitigaciones
- Mayor complejidad inicial en la configuración de Git hooks y CI/CD (resuelto mediante scripts dedicados de validación en `scripts/check-package-manager.cjs`).
