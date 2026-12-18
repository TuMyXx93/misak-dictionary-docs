# Informes Ejecutivos y Avances Laborales 📊

Esta sección consolida los **informes de progreso, evidencias visuales, métricas verificadas de ingeniería y trazabilidad de hitos funcionales** del proyecto **`Wamtɵrmarɵpik — Diccionario Misak`** (`v0.9.0`), estructurados para revisiones de dirección, presentaciones ante el Cabildo y el Equipo Lingüístico, y reportes laborales periódicos.

---

## 📑 Índice de Informes Ejecutivos

1. 📌 **[Estado Ejecutivo Actual (`v0.9.0`)](current-state.md)**
   - Resumen ejecutivo del ecosistema (`Spec 001`–`Spec 023`), `19` migraciones (`0` nuevas), operación `` `$0 USD` ``, formato inline seguro (`Spec 022`) y seguridad en `7` capas (`Spec 023`).
2. 🖼️ **[Galería Visual de Evidencias (`v0.9.0`)](visual-evidence-gallery.md)**
   - Catálogo visual con las `19` capturas verificadas de portada, taxonomía (`C1`–`C6`), buscador híbrido, lightbox *top-layer*, panel editorial (Claro/Oscuro) y móvil.
3. 🏛️ **[Bitácora de Hitos SDD (`Spec 001` a `Spec 023`)](sdd-milestones-log.md)**
   - Desglose cronológico y funcional de las **23 especificaciones y entregas** diseñadas, implementadas, probadas y auditadas bajo la metodología *Spec-Driven Development*.
4. 🧪 **[Indicadores de Calidad, Accesibilidad y Soberanía (KPIs)](quality-and-accessibility-kpis.md)**
   - Cobertura de pruebas (`1.539` unitarios + `14/14` PG 18 `searchRankingMisak` + `18/18` E2E Playwright WCAG 2.2 AA), bundle `81.28 kB` (`-65.66 %`), `8/8` `.woff2` `Andika` (`0 B` extra), Biome (`518` archivos / `0` errores) y **Principios CARE**.

---

## 📈 Panorama Rápido de Evolución (`v0.8.0` vs. `v0.9.0`)

| Indicador Clave (KPI) | Corte Anterior (`v0.8.0`) | Estado Consolidado (`v0.9.0`) | Variación / Logro |
| :--- | :---: | :---: | :--- |
| **Pruebas Unitarias/API (Vitest 4.1)** | `1.491` tests (`203` suites) | **`1.539` tests (`205` suites)** | **+48 tests (`815` web + `724` backend) · `100% PASS`** |
| **Integración PostgreSQL 18 (`searchRankingMisak`)** | Suite PG 18 base (`0001..0019`) | **`14/14` escenarios PG 18 (`PASS`)** | Incluye formato inline `Spec 022` con `0` migraciones SQL |
| **Pruebas E2E & WCAG 2.2 AA** | `18/18` E2E Playwright | **`18/18` E2E Playwright (`Slow 3G`)** | **`0` violaciones críticas/serias (`axe-core`)** |
| **Calidad Estática (Biome 2.4.6)** | `515` archivos (`0` errores) | **`518` archivos (`0` errores)** | Reglas estáticas y cobertura inline/seguridad |
| **Bundle Inicial y Tipografía `Andika`** | `81.30 kB` (`-65.65 %`) · `8` `.woff2` | **`81.28 kB` (`-65.66 %`) · `8` `.woff2`** | **`0 B` extra** en fuentes al sumar `**negrita**`/`_cursiva_` |
| **Formato Editorial y Seguridad** | Tokenizador `_texto_` · R2 BFF | **Motor dual + Micro-barra + `7` capas + ClamAV CI** | `Spec 022` + `Spec 023` (`$0 USD`, `0` escrituras Neon) |
| **Especificaciones y ADRs** | `21` Specs · `16` ADRs | **`23` Specs · `16` ADRs (`0001..0016`)** | `Spec 022` y `Spec 023` integradas en `main` |
