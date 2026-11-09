# Estado Ejecutivo del Proyecto — `v0.5.0-alpha.0` 📌

**Proyecto**: `Wamtɵrmarɵpik — Diccionario Misak`  
**Fecha de Corte**: Noviembre de 2026  
**Versión Consolidada**: `v0.5.0-alpha.0` (`Spec 001` – `Spec 012 v0.3.0` integradas en `dev` y `main`)  
**Estado Operativo**: Plataforma funcional de extremo a extremo (Exploración Pública Inmersiva + Buscador Global Híbrido Multinivel con Deep Linking Anti-CLS + Catálogo Dinámico de 41 Abreviaturas + Sistema Multimedia Escalonado + Panel de Gobierno Editorial RBAC).

---

## 1. Resumen Ejecutivo

**`Wamtɵrmarɵpik — Diccionario Misak`** ha completado la transición desde una base arquitectónica inicial hacia una **plataforma lexicográfica y cultural completa en producción interna**, gobernada por especificaciones formales (*Spec-Driven Development*) y alimentada con el corpus oficial del **Equipo Lingüístico Misak**.

Durante el ciclo `v0.4.0-alpha.0` → `v0.5.0-alpha.0`, el equipo de ingeniería y diseño ejecutó **12 especificaciones estructurales (`Spec 001` a `Spec 012 v0.3.0`)**, consolidando tanto la experiencia pública bilingüe para la comunidad como las herramientas administrativas de curaduría, ratificación y preservación patrimonial para el Cabildo de Guambia.

---

## 2. Los 9 Grandes Logros Consolidados en `v0.5.0-alpha.0`

### 1️⃣ Gobernanza SDD y Ecosistema de Ingeniería (`Spec 001`, `ADR-0001`, `ADR-0002`)
- Establecimiento de la **Constitución del Proyecto** (`L0`), contratos de requisitos en sintaxis **EARS** y criterios de aceptación **Gherkin** verificables por pruebas automatizadas.
- Implementación de puertas de calidad obligatorias (*Quality Gates*) previas a cada entrega: verificación de estado, validación documental, pruebas automatizadas, presupuesto de tamaño de bundle y firmas criptográficas de commits.

### 2️⃣ Seguridad Institucional, Autenticación Híbrida y RBAC (`Spec 002`, `Spec 008`, `ADR-0004`)
- Cifrado de contraseñas con **Argon2id** bajo parámetros de seguridad OWASP y migración transparente de credenciales previas.
- Modelo de sesión híbrida resistente a exfiltración XSS, rotación atómica de sesiones con coordinación *single-flight*, protección contra fuerza bruta, cambio obligatorio de contraseñas temporales y **6 roles institucionales** con permisos granulares.

### 3️⃣ Taxonomía Semántica Recursiva `v1` (`Spec 003`, `Spec 004`)
- Importación declarativa e idempotente de **`65` nodos taxonómicos oficiales** organizados en tres niveles jerárquicos con soporte recursivo:
  - **`4` Campos Semánticos activos**: *Ya* (La casa), *Ya tul* (La huerta), *Tra tul* (La huerta lejana) y *Kau ushamera* (Los animales originarios).
  - **`18` Subcampos Semánticos** y **`43` Microcampos** (incluyendo subniveles recursivos para dominios complejos como *Namui asru mɵrɵraik — Acciones y estados humanos*).
  - **`7` Espacios Semánticos en Portada (*Home Slots*)**: los 4 campos activos más los 3 campos proyectados (*Namui Nu Pirɵ*, *Namui Nu Isuik* y *Srɵ Wammera*).

### 4️⃣ Modelo Léxico Canónico `Sentido + Formas` (`Spec 005`, `ADR-0003`)
- Superación del modelo plano inicial mediante la separación entre significado semántico (**`1.351` sentidos léxicos activos**) y realizaciones formales (**`1.451` formas en lengua Namtrik**).
- Soporte nativo para múltiples variantes por sentido (`V. 1..3`), homónimos numerados, neologismos (`neol.`), nombres científicos taxonómicos (`nombreCientifico` en flora y fauna), estructuras dialógicas (pregunta-respuesta para saludos) y ubicación polimórfica en cualquier nivel del árbol (Campo, Subcampo, Microcampo o Subnivel).

### 5️⃣ Panel Administrativo y Gobierno Editorial (`Spec 006`, `ADR-0004`)
- Plataforma editorial aislada en un paquete de carga independiente (`admin` chunk) que no penaliza el peso de descarga para los usuarios públicos.
- Incluye: ** separación estricta de funciones** (quien edita no puede auto-ratificar su propio cambio), ratificación cultural individual y masiva por lote con control de concurrencia, papelera con retención de seguridad, gestión de usuarios, bitácora de auditoría inmutable y temas **Claro / Oscuro / Sistema** calibrados bajo **WCAG 2.2 AA**.

### 6️⃣ Medios Culturales Escalonados y Streaming Rural (`Spec 007`, `ADR-0005`)
- Arquitectura para grabaciones fonéticas de hablantes nativos e ilustraciones etnográficas con inspección estricta de firmas binarias (*magic bytes*), almacenamiento opaco seguro y **streaming parcial `HTTP 206 Partial Content`** para reproducción instantánea en redes rurales lentas.
- Reproductor de pronunciación accesible de instancia única (*single-instance*, evitando que dos audios suenen al mismo tiempo), visor modal accesible (*lightbox* WAI-ARIA) y almacenamiento en caché offline mediante Workbox.

### 7️⃣ Rediseño UX de Portada, Símbolos 3D y Armonización Tipográfica (`Spec 009`, `Spec 010`, `ADR-0006`)
- Portada *scrollytelling* con `HeroSection` de 3 zonas y constelación interactiva 2D libre de colisiones, cabecera pública condicional inteligente y tarjetas interactivas de los **Símbolos del pueblo Misak** con giro 3D y lectura asistida accesible.
- **Pila Tipográfica Compuesta (`Spline Sans` + `Noto Sans`)** con ajuste métrico `@font-face` (`unicode-range`, `size-adjust: 96%`) que garantiza un renderizado geométrico idéntico del grafema **`ɵ` (`U+0275`)** y de la marca **`Wamtɵrmarɵpik`** en todos los sistemas operativos.

### 8️⃣ Saneamiento Integral de Deuda Técnica y Contenedores de Producción (`Spec 011`, `ADR-0007`)
- Retiro de componentes y prototipos legados, regeneración binaria de iconos PWA con la paleta oficial Misak, alineación documental canónica y arquitectura contenedorizada multi-stage endurecida para despliegue seguro en mismo origen.

### 9️⃣ Matriz Bilingüe, Buscador Global Híbrido Multinivel, Abreviaturas y Gobierno Taxonómico (`Spec 012 v0.3.0`, `ADR-0008`)
- **Matriz Relacional de Equivalencias Bilingües**: **`1.633` equivalencias indexadas** que conectan sub-acepciones, núcleos nominales, raíces morfológicas (ej. matriz *pura* ↔ *maíz*) y afinidades culturales.
- **Buscador Global Híbrido Multinivel Semaforizado (`>= 1` carácter)**: Combina búsqueda léxica, matriz bilingüe, similitud por trigramas, texto completo y arquitectura vectorial local (`pgvector`) mediante **Reciprocal Rank Fusion (RRF)** bajo **Principios CARE de Soberanía de Datos Indígenas** (cero envío de datos a APIs externas).
- **UX de Búsqueda en Móvil y Desktop**: Modal nativo `<dialog>` (`⌘K` / `Ctrl+K` / `/`), suite **Keyboard Geek**, adaptación en tiempo real al teclado virtual móvil, **Lupa Flotante Arrastrable (`DraggableSearchTrigger`)** con persistencia canónica de posición entre rotaciones/rutas, y **Deep Linking Anti-CLS** (`#term-{id}`, `#subnivel-{slug}`) con resaltado accesible post-scroll.
- **Catálogo Dinámico de 41 Abreviaturas Gramaticales**: Ingesta del documento oficial del Equipo Lingüístico, componente interactivo `AbbreviationBadge` y gestión CRUD administrativa con protección `409 Conflict` ante uso activo.
- **Editor Multiforma y Módulo de Taxonomía**: Reconstrucción del editor editorial para múltiples formas/variantes y módulo interactivo de árbol taxonómico (`/admin/taxonomia`) con bloqueo estricto de borrado si existen elementos dependientes.

---

## 3. Resumen de Métricas Técnicas Verificadas

| Dimensión | Métrica Verificada en `v0.5.0-alpha.0` |
| :--- | :--- |
| **Suite Unitaria Frontend (`apps/web-client`)** | **`554` tests pasando** en **`77` archivos de prueba** (`100% PASS`) |
| **Suite Unitaria Backend (`apps/backend-service`)** | **`440` tests pasando** en **`61` archivos de prueba** (`100% PASS`) |
| **Total Pruebas Unitarias del Monorepo** | **`994` tests pasando** en **`138` suites** (`100% PASS`) |
| **Suite de Integración Base de Datos** | **`13` escenarios de ranking cultural Misak** contra PostgreSQL 18 real (`100% PASS`) |
| **Calidad Estática y Tipado** | TypeScript `5.9.3` (`0` errores) · Biome `2.4.6` (`0` errores / `0` advertencias en modo CI) |
| **Corpus Persistido (`v1`)** | `65` nodos taxonómicos · `7` Home Slots · `1.351` sentidos · `1.451` formas Namtrik · `1.633` equivalencias · `41` abreviaturas |
