# Pipelines de CI/CD (GitHub Actions) 🔄

El repositorio privado cuenta con automatizaciones continuas configuradas en `.github/workflows/`.

---

## ⚙️ Workflows Configurados

1. **`test.yml`**: Ejecuta las suites de Vitest para Frontend (175 tests) y Backend (246 tests) en cada *Push* y *Pull Request*.
2. **`lint.yml`**: Ejecuta `pnpm ci` mediante **Biome v2** para verificar la calidad del código, formateo e importación de dependencias.
3. **`build.yml`**: Valida la compilación de producción del Web Client React (`pnpm build:web`) y del Backend Service (`pnpm build:backend`).
