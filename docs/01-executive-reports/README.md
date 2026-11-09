# Informes Ejecutivos y Avances Laborales 📊

Esta sección consolida los **informes de progreso, métricas verificadas de ingeniería y trazabilidad de hitos funcionales** del proyecto **`Wamtɵrmarɵpik — Diccionario Misak`**, estructurados para revisiones de dirección, presentaciones ante el Cabildo y el Equipo Lingüístico, y reportes laborales periódicos.

---

## 📑 Índice de Informes Ejecutivos

1. 📌 **[Estado Ejecutivo Actual (`v0.5.0-alpha.0`)](current-state-v0.5.0.md)**
   - Resumen ejecutivo del ecosistema, capacidades en operación de extremo a extremo, métricas del corpus lingüístico (`v1`) y estado del aseguramiento de calidad.
2. 🏛️ **[Bitácora de Hitos SDD (`Spec 001` a `Spec 012 v0.3.0`)](sdd-milestones-log.md)**
   - Desglose cronológico y funcional de las **12 especificaciones mayores** diseñadas, implementadas, probadas y auditadas bajo la metodología *Spec-Driven Development*.
3. 🧪 **[Indicadores de Calidad, Accesibilidad y Soberanía (KPIs)](quality-and-accessibility-kpis.md)**
   - Evolución cuantitativa de pruebas automatizadas (`421` → `994` unitarias + `13` integración), cumplimiento **WCAG 2.2 AA/AAA**, rendimiento **PWA Offline-First** y cumplimiento de los **Principios CARE**.

---

## 📈 Panorama Rápido de Evolución (`v0.4.0-alpha.0` vs. `v0.5.0-alpha.0`)

| Indicador Clave (KPI) | Corte Anterior (`v0.4.0-alpha.0`) | Estado Consolidado (`v0.5.0-alpha.0`) | Variación / Logro |
| :--- | :---: | :---: | :--- |
| **Pruebas Unitarias Automatizadas** | `421` tests (`40` suites) | **`994` tests (`138` suites)** | **+573 tests (+136.1%) · 100% PASS** |
| **Pruebas de Integración en BD Real** | `0` suites dedicadas | **Suite PostgreSQL 18 Real (`13` tests)** | Validación de ranking cultural en vivo |
| **Nodos Taxonómicos Persistidos (`v1`)** | Esquema inicial sin corpus oficial | **`65` nodos recursivos + `7` Home Slots** | `4` Campos · `18` Subcampos · `43` Microcampos |
| **Corpus Léxico Activo (`v1`)** | Datos de demostración | **`1.351` sentidos · `1.451` formas Namtrik** | Modelo canónico `Sentido + Formas` |
| **Matriz de Equivalencias Bilingüe** | No implementada | **`1.633` equivalencias indexadas** | Simetría semántica `Namtrik ↔ Castellano` |
| **Catálogo de Abreviaturas Oficiales** | No implementado | **`41` abreviaturas gramaticales dinámicas** | Normalizadas desde el documento oficial PDF |
| **Especificaciones SDD Completadas** | `0` (Pre-SDD) | **`12` Specs (`001` a `012 v0.3.0`)** | Trazabilidad total requisito → código → test |
| **Decisiones Arquitectónicas (ADRs)** | `5` preliminares | **`8` ADRs canónicos (`ADR-0001..0008`)** | Alineados 100% con la plataforma productiva |
