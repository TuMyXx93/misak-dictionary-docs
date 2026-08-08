# ADR-004: Migración de Tooling a Biome v2 📝

- **Estado**: Aceptado
- **Fecha**: 2026-03-06

---

## 📌 Contexto
La pila de herramientas de calidad previa (ESLint 9 + Prettier 3) producía tiempos de verificación elevados en el monorepo y conflictos esporádicos entre las reglas de formateo y linting.

## 💡 Decisión
Reemplazar por completo ESLint y Prettier adoptando **Biome v2.4** como la herramienta unificada de formateo, linting y organización de imports.

## ⚖️ Consecuencias

### Positivas
- Reducción del tiempo de verificación de linting en CI de ~18 segundos a menos de **1.2 segundos**.
- Configuración centralizada única en `biome.json`.
- Formateo instantáneo integrado en el flujo de trabajo del desarrollador.

### Negativas / Mitigaciones
- Eliminación de algunas reglas experimentales específicas de plugins ESLint legados (reemplazadas por análisis de tipos estrictos en TypeScript).
