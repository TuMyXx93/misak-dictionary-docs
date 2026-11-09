# ADR-0001: Adopción de Spec-Driven Development (SDD) 📝

- **Estado**: Aceptada
- **Hito Asociado**: `Spec 001`

---

## 📌 Contexto
El desarrollo de una plataforma lexicográfica bilingüe para el Pueblo Indígena Misak exige que ningún término cultural sea alterado arbitrariamente y que cada funcionalidad cuente con criterios de aceptación verificables antes de escribir código. Los flujos informales basados en tareas sueltas producen deriva entre los acuerdos con el Equipo Lingüístico y el software desplegado.

## 💡 Decisión
Adoptar **Spec-Driven Development (SDD)** estructurado en tres niveles de autoridad:
1. **Nivel L0 (Constitución y Steering)**: Invariantes supremos de dominio cultural (ratificación comunitaria obligatoria, primacía del Namtrik), calidad técnica (TDD, Biome) y accesibilidad universal (WCAG 2.2 AA/AAA, áreas táctiles `≥ 48×48 px`, respeto a `prefers-reduced-motion`).
2. **Nivel L1 (ADRs)**: Registro formal de decisiones arquitectónicas.
3. **Nivel L2 (Especificaciones Ejecutables)**: Cada nueva funcionalidad requiere una especificación aprobada con requisitos en notación **EARS** (*Easy Approach to Requirements Syntax*), escenarios de aceptación en formato **Gherkin**, plan técnico y tareas atómicas trazables.

## ⚖️ Consecuencias
- **Positivas**: Alineación total entre acuerdos lingüísticos, documentación, código y pruebas automatizadas (`994` tests unitarios + `13` de integración vinculados a escenarios Gherkin).
- **Mitigaciones**: El rigor previo de especificación se agiliza mediante plantillas estandarizadas y puertas de validación automatizadas.
