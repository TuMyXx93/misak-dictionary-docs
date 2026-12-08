# Informes Ejecutivos y Avances Laborales 📊

Esta sección consolida los **informes de progreso, evidencias visuales, métricas verificadas de ingeniería y trazabilidad de hitos funcionales** del proyecto **`Wamtɵrmarɵpik — Diccionario Misak`** (`v0.8.0`), estructurados para revisiones de dirección, presentaciones ante el Cabildo y el Equipo Lingüístico, y reportes laborales periódicos.

---

## 📑 Índice de Informes Ejecutivos

1. 📌 **[Estado Ejecutivo Actual (`v0.8.0`)](current-state.md)**
   - Resumen ejecutivo del ecosistema (`Spec 001`–`Spec 021`), `19` migraciones, operación `` `$0 USD` ``, control `PUBLIC_ACCESS_ENABLED`, tipografía `Andika` y Espiral polar `C¹`.
2. 🖼️ **[Galería Visual de Evidencias (`v0.8.0`)](visual-evidence-gallery.md)**
   - Catálogo visual con las `19` capturas verificadas de portada, taxonomía (`C1`–`C6`), buscador híbrido, lightbox *top-layer*, panel editorial (Claro/Oscuro) y móvil.
3. 🏛️ **[Bitácora de Hitos SDD (`Spec 001` a `Spec 021`)](sdd-milestones-log.md)**
   - Desglose cronológico y funcional de las **21 especificaciones y entregas** diseñadas, implementadas, probadas y auditadas bajo la metodología *Spec-Driven Development*.
4. 🧪 **[Indicadores de Calidad, Accesibilidad y Soberanía (KPIs)](quality-and-accessibility-kpis.md)**
   - Cobertura de pruebas (`1.491` unitarios + `5/5` PG 18 + `18/18` E2E Playwright WCAG 2.2 AA), bundle `81.30 kB` (`-65.65 %`), `8/8` `.woff2` `Andika`, Biome (`515` archivos / `0` errores) y **Principios CARE**.

---

## 📈 Panorama Rápido de Evolución (`v0.5.0-alpha.0` vs. `v0.8.0`)

| Indicador Clave (KPI) | Corte Anterior (`v0.5.0-alpha.0`) | Estado Consolidado (`v0.8.0`) | Variación / Logro |
| :--- | :---: | :---: | :--- |
| **Pruebas Unitarias (Vitest 4.1)** | `994` tests (`138` suites) | **`1.491` tests (`203` suites)** | **+497 tests (+50.0 %) · `100% PASS`** |
| **Pruebas de Integración en BD Real** | `1` suite (`13` tests) | **`5/5` suites PG 18 (`32` tests)** | `pgvector:pg18`, migraciones `0001`–`0019` |
| **Pruebas E2E & WCAG 2.2 AA** | No automatizada | **`18/18` E2E Playwright (`Slow 3G`)** | **`0` violaciones críticas/serias (`axe-core`)** |
| **Nodos Taxonómicos Persistidos (`v1`)** | `65` nodos (`C1..C4`) · `7` slots | **`76` nodos (`C1..C6`) · `6` Home Slots** | `+C5` (*Tusrmera*) y `+C6` (*Namui nu pirɵ*), extensibles a `N` |
| **Corpus Léxico Activo (`v1`)** | `1.351` sentidos · `1.451` formas | **`1.671` sentidos · `1.789` formas** | Reconciliación *in-place* preservando medios |
| **Matriz de Equivalencias Bilingüe** | `1.633` equivalencias | **`1.960` Neon (`2.055` dev local)** | Simetría semántica `Namtrik ↔ Castellano` |
| **Catálogo de Abreviaturas Oficiales** | `41` abreviaturas | **`46` abreviaturas oficiales** | `+5` en migración `0019`, cursiva accesible |
| **Especificaciones y ADRs** | `12` Specs · `8` ADRs | **`21` Specs · `16` ADRs (`0001..0016`)** | Tipografía `Andika` (`8/8` `.woff2`) + Cloud `` `$0 USD` `` |
