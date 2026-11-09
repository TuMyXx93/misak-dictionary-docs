# Hoja de Ruta Estratégica (Roadmap) 🛣️

Este documento presenta el estado de avance real de **`Wamtɵrmarɵpik — Diccionario Misak`** al cierre de la versión consolidada **`v0.5.0-alpha.0`** (`Spec 001` – `Spec 012 v0.3.0`) y las siguientes etapas planificadas junto al **Equipo Lingüístico Misak** y el **Cabildo Indígena del Resguardo de Guambia**.

---

## 🟢 Fase 1: Fundación Arquitectónica y Gobernanza SDD (Completada ✅)

- [x] **Monorepo Modular y Calidad Automatizada**: Configuración en `pnpm workspaces`, Node.js 24 LTS, TypeScript 5.9 y migración integral a **Biome v2.4**.
- [x] **Metodología Spec-Driven Development (`Spec 001`, `ADR-0001`, `ADR-0002`)**: Constitución del proyecto (`L0`), especificaciones EARS + Gherkin y puertas de calidad automatizadas.
- [x] **Seguridad Institucional y RBAC (`Spec 002`, `Spec 008`, `ADR-0004`)**: Cifrado **Argon2id**, sesión híbrida en memoria con rotación automática y **6 roles institucionales**.

---

## 🟢 Fase 2: Corpus Territorial `v1`, Motor Híbrido y Gobierno Editorial (Completada ✅ — `v0.5.0-alpha.0`)

- [x] **Taxonomía Semántica Recursiva `v1` (`Spec 003`, `Spec 004`)**: `65` nodos oficiales (`4` Campos Semánticos activos: *Ya*, *Ya tul*, *Tra tul*, *Kau ushamera*; `18` Subcampos; `43` Microcampos con subniveles recursivos) y `7` espacios en portada (*Home Slots*).
- [x] **Modelo Léxico Canónico «Sentido + Formas» (`Spec 005`, `ADR-0003`)**: Persistencia e ingesta gobernada de **`1.351` sentidos léxicos activos** y **`1.451` formas en lengua Namtrik** (variantes `V. 1..3`, homónimos, neologismos, nombres científicos y estructuras dialógicas).
- [x] **Panel Administrativo y Gobierno Editorial (`Spec 006`, `ADR-0004`)**: Separación estricta de funciones (bloqueo de auto-ratificación), ratificación individual y en lote, Editor Multiforma, Gestor Taxonómico con protección `409 Conflict`, Papelera, Bitácora de Auditoría y temas Claro/Oscuro WCAG 2.2 AA en chunk aislado.
- [x] **Sistema Multimedia Escalonado (`Spec 007`, `ADR-0005`)**: Validación de firmas binarias (*magic bytes*), streaming parcial `HTTP 206`, reproductor de pronunciación *single-instance*, visor etnográfico accesible y caché offline en la PWA.
- [x] **Identidad Visual Misak y Armonización del Grafema `ɵ` (`Spec 009`, `Spec 010`, `Spec 011`, `ADR-0006`, `ADR-0007`)**: Paleta oficial de los 4 colores sagrados (`#E52D6D`, `#0055AA`, `#FFFFFF`, `#000000`), tarjetas 3D de los Símbolos Misak, pila tipográfica compuesta (`Spline Sans` + `Noto Sans`) para el grafema `ɵ` (`U+0275`) y contenedores de producción endurecidos.
- [x] **Matriz Bilingüe, Buscador Global Híbrido Multinivel y 41 Abreviaturas (`Spec 012 v0.3.0`, `ADR-0008`)**: **`1.633` equivalencias bilingües**, búsqueda híbrida RRF con soberanía de datos CARE, modal `<dialog>` con suite *Keyboard Geek*, lupa flotante con persistencia canónica (`FabAnchor`), *Deep Linking* anti-CLS y catálogo dinámico de **41 abreviaturas gramaticales**.
- [x] **Suite de Calidad Consolidada**: **`994` pruebas unitarias pasando en `138` suites** + **suite de integración PostgreSQL 18 real (`13` tests)**.

---

## 🟡 Fase 3: Identidad del Equipo Lingüístico, Curaduría Multimedia y Campos `C5..C7` (En Progreso 🔄)

- [ ] **Identidad Visual Oficial del Equipo Lingüístico Misak**:
  - Investigación semiótica, diseño y ratificación del **Logo oficial del Equipo Lingüístico Misak** (basado en el dossier [`docs/00-ai-context/linguistic-team-brand-brief.md`](../00-ai-context/linguistic-team-brand-brief.md)) para su integración definitiva en la tercera tarjeta interactiva 3D de la sección «Símbolos del pueblo Misak».
- [ ] **Curaduría Progresiva de Voces Nativas e Ilustraciones Etnográficas**:
  - Carga y ratificación cultural de grabaciones de pronunciación de hablantes nativos e ilustraciones propias desde el módulo `/admin/medios`.
- [ ] **Ingesta de los Campos Semánticos `C5`, `C6` y `C7`**:
  - Activación de ***Namui Nu Pirɵ*** (*Nuestro Territorio*), ***Namui Nu Isuik*** (*Cosmovisión*) y ***Srɵ Wammera*** (*Neologismos*) a medida que el Equipo Lingüístico concluya la sistematización de sus matrices léxicas (la base de datos y la interfaz ya se encuentran 100% preparadas para recibirlos sin cambios estructurales).
- [ ] **Limpieza Definitiva de Esquema Transicional**:
  - Retiro físico programado de las tablas vacías de compatibilidad inicial una vez verificado el respaldo definitivo de producción.

---

## 🔵 Fase 4: Secciones Educativas Dinámicas y Expansión Pedagógica (Próxima Etapa 📅)

- [ ] **Módulo Educativo Infantil y Pedagógico 100% Dinámico**:
  - Creación de secciones interactivas para el aprendizaje escolar del Namtrik gobernadas dinámicamente desde el panel administrativo (sin depender de activos estáticos codificados en el cliente), permitiendo al Equipo Lingüístico publicar actividades, relatos y ejercicios fonéticos de forma autónoma.
- [ ] **Inferencia Semántica Local (`ONNX` en Contenedor Interno)**:
  - Activación opcional de un modelo ligero multilingüe ejecutado 100% en CPU local sobre el puerto `ISemanticEmbeddingProvider` y el índice `pgvector` HNSW ya desplegados, manteniendo intacta la soberanía de datos del Resguardo de Guambia.
