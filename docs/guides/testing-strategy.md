# Estrategia de Testing y Calidad 🧪

El proyecto implementa una batería de pruebas automatizadas con **Vitest 4.0** asegurando un umbral de calidad riguroso antes de cada despliegue.

---

## 📊 Distribución de Pruebas

```
Pruebas Totales: 421 Tests Pasando (100%)
├── Frontend (apps/web-client): 175 Tests (98.78% Cobertura)
└── Backend (apps/backend-service): 246 Tests (Threshold 80% Cobertura)
```

---

## 🛠️ Comandos de Ejecución de Pruebas

```bash
# Ejecutar todas las pruebas del monorepo
pnpm test

# Modo interactivo UI para pruebas en Frontend
pnpm test:ui

# Generar reporte de cobertura global
pnpm test:coverage

# Ejecutar verificación de linter y formateo con Biome
pnpm check
pnpm ci
```
