# Bitácora Ejecutiva de Hitos SDD (`Spec 001` – `Spec 012 v0.3.0`) 🏛️

El desarrollo de **`Wamtɵrmarɵpik — Diccionario Misak`** se rige por la metodología **Spec-Driven Development (SDD)**: ninguna funcionalidad se codifica sin antes contar con una especificación formal aprobada (requisitos en notación **EARS** + criterios de aceptación en formato **Gherkin**), un plan técnico respaldado por **ADRs** y una lista de tareas atómicas verificables.

A continuación se presenta el registro ejecutivo de las **12 especificaciones completadas** que conforman la versión `v0.5.0-alpha.0`:

---

## Mapa General de Especificaciones Completadas

| Spec ID | Nombre del Hito | Dominio Principal | ADR Vinculado | Estado |
| :---: | :--- | :--- | :---: | :---: |
| **`Spec 001`** | Campos Semánticos Responsivos y Fundación SDD | Frontend UX / Gobernanza | `ADR-0001`, `ADR-0002` | ✅ Completada y Archivada |
| **`Spec 002`** | Autenticación Segura y Control de Acceso Basado en Roles (RBAC) | Seguridad / Backend | `ADR-0004` | ✅ Completada y Archivada |
| **`Spec 003`** | Integración Vertical de Vistas Semánticas sobre API Viva | Full-Stack | — | ✅ Completada y Archivada |
| **`Spec 004`** | Diseño de Esquema de Contenido y Taxonomía Recursiva `v1` | Base de Datos / Dominio | `ADR-0003` | ✅ Completada y Archivada |
| **`Spec 005`** | Modelo Léxico Canónico «Sentido + Formas» e Ingesta del Corpus | Dominio Lingüístico | `ADR-0003` | ✅ Completada y Archivada |
| **`Spec 006`** | Panel Administrativo y Gobierno Editorial del Léxico | Full-Stack / Gobernanza | `ADR-0004` | ✅ Completada y Archivada |
| **`Spec 007`** | Medios Culturales Escalonados, Validación Binaria y Streaming | Multimedia / PWA | `ADR-0005` | ✅ Completada y Archivada |
| **`Spec 008`** | Gobierno de Usuarios, Sesiones Híbridas y Flujo de Claves | Seguridad / Admin UI | `ADR-0004` | ✅ Completada y Archivada |
| **`Spec 009`** | Rediseño UX de Portada, Navegación Condicional y Búsqueda Vectorizada | Frontend UX / Búsqueda | `ADR-0008` | ✅ Completada y Archivada |
| **`Spec 010`** | Estandarización Tipográfica, Armonización del Grafema `ɵ` y Marca `Wamtɵrmarɵpik` | Identidad Visual / UI | `ADR-0006` | ✅ Completada y Archivada |
| **`Spec 011`** | Auditoría, Saneamiento de Deuda Técnica y Alineación Documental/Docker | Arquitectura / DevSecOps | `ADR-0007` | ✅ Consolidada en `main` |
| **`Spec 012`** | Matriz de Equivalencias Bilingüe, Búsqueda Híbrida Multinivel (`v0.3.0`), Deep Linking y Abreviaturas | Motor Semántico / Admin | `ADR-0008` | ✅ Consolidada en `main` |

---

## Detalle Ejecutivo de Entregables por Especificación

### 🔹 `Spec 001` — Campos Semánticos Responsivos y Fundación SDD
- **Problema resuelto**: Necesidad de una interfaz *mobile-first* accesible para los 7 campos semánticos en la portada y establecimiento de reglas de ingeniería verificables.
- **Logros clave**:
  - Creación de la **Constitución del Proyecto** (invariantes culturales, técnicos, de accesibilidad WCAG 2.2 y de proceso).
  - Ratificación comunitaria de los 7 nombres en Namtrik (*Ya*, *Ya Tul*, *Tra Tul*, *Kau Ushamera*, *Namui Nu Pirɵ*, *Namui Nu Isuik*, *Srɵ Wammera*).
  - Diseño responsivo con áreas táctiles mínimas de `48×48 px` y respeto estricto a `prefers-reduced-motion`.

### 🔹 `Spec 002` — Autenticación Endurecida y RBAC Institucional
- **Problema resuelto**: Proteger la gestión del patrimonio lingüístico con estándares criptográficos modernos y trazabilidad de sesiones.
- **Logros clave**:
  - Adopción de **Argon2id** como algoritmo primario de hashing de contraseñas.
  - Rotación atómica de sesiones con detección de reutilización y revocación en cascada.
  - Definición de roles y permisos granulares con registro transaccional en bitácora de auditoría.

### 🔹 `Spec 003` y `Spec 004` — Integración Vertical y Taxonomía Semántica Recursiva `v1`
- **Problema resuelto**: Modelar con fidelidad el documento estructural entregado por el Equipo Lingüístico para los Campos 1 a 4, incluyendo subniveles anidados sin límite artificial de profundidad.
- **Logros clave**:
  - Creación del manifiesto declarativo e importador idempotente para los **65 nodos taxonómicos** (`4` campos, `18` subcampos y `43` microcampos/subniveles) y **7 slots de portada**.
  - Prevención de ciclos jerárquicos a nivel de base de datos y navegación profunda por *slugs* semánticos en el cliente web (`/campos/:fieldSlug/:subfieldSlug/:microfieldSlug`).

### 🔹 `Spec 005` — Modelo Léxico Canónico «Sentido + Formas»
- **Problema resuelto**: El corpus real del Equipo Lingüístico agrupa múltiples variantes en Namtrik bajo una misma acepción, incluye entradas dialógicas (saludos de pregunta y respuesta), nombres científicos biológicos y términos ubicados directamente en Campos o Subcampos.
- **Logros clave**:
  - Implementación de las entidades canónicas **`SentidoLexico` (`1.351` registros activos)**, **`FormaNamtrik` (`1.451` formas con orden y variantes `V. 1..3`)** y **`SentidoUbicacion`** (asignación multinivel polimórfica).
  - Pipeline determinista de extracción, validación ortográfica (`ɵ`) e ingesta auditable.

### 🔹 `Spec 006` y `Spec 008` — Panel Administrativo, Gobierno Editorial y Gestión de Usuarios
- **Problema resuelto**: Dotar al Equipo Lingüístico y al Cabildo de un entorno seguro, accesible y auditable para editar, revisar y ratificar el diccionario sin intervención de desarrolladores.
- **Logros clave**:
  - Separación de funciones garantizada por sistema: quien edita un término (`content_admin`) no puede auto-ratificarlo; la ratificación requiere revisión independiente (`cultural_reviewer`).
  - Ratificación individual y por lote con verificación de concurrencia (*snapshot* de versiones) y lista de chequeo lingüístico de 4 dimensiones.
  - Módulo completo de **Gobierno de Usuarios** (bloqueo automático ante intentos fallidos, desbloqueo administrativo, generación de claves temporales con cambio forzoso en el primer ingreso) y **Papelera** con salvaguardas de restauración y purga.
  - Aislamiento completo del panel en un chunk diferido (`admin`) y soporte de temas **Claro / Oscuro / Sistema** bajo **WCAG 2.2 AA**.

### 🔹 `Spec 007` — Medios Culturales Escalonados y Streaming Eficiente
- **Problema resuelto**: Incorporar grabaciones de voz de hablantes nativos e ilustraciones culturales garantizando seguridad binaria y reproducción fluida en zonas rurales con baja señal móvil.
- **Logros clave**:
  - Validador de firmas binarias reales (*magic bytes*) en servidor y almacenamiento particionado opaco.
  - Soporte de **streaming parcial `HTTP 206 Partial Content`** para reproducción inmediata sin descargas completas.
  - Reproductor global de instancia única (`AudioPlayerContext`), visor de imágenes etnográficas accesible (`CulturalImageLightbox`) y caché offline automática en la PWA.

### 🔹 `Spec 009` y `Spec 010` — Rediseño UX de Portada, Símbolos 3D y Armonización del Grafema `ɵ`
- **Problema resuelto**: Perfeccionar la experiencia visual de la portada, la navegación entre secciones y la uniformidad tipográfica del carácter identitario Namtrik `ɵ` (`U+0275`).
- **Logros clave**:
  - Constelación interactiva de 8 botones en el Hero (7 campos + Catálogo General) libre de colisiones en cualquier resolución.
  - Tarjetas interactivas de los **Símbolos del pueblo Misak** con giro 3D (`SymbolFlipCard`) y lectura progresiva accesible de la historia de la Bandera (1980) y el Escudo *Nuisuik* (1988).
  - **Pila Tipográfica Compuesta (`Spline Sans` + `Noto Sans`)** con `@font-face` y `size-adjust: 96%` para el grafema `ɵ` (`U+0275`), junto al componente canónico de marca `<MisakWordmark />`.

### 🔹 `Spec 011` — Saneamiento de Deuda Técnica y Alineación Productiva
- **Problema resuelto**: Eliminar código heredado de fases tempranas, unificar la marca **`Wamtɵrmarɵpik — Diccionario Misak`** y endurecer la infraestructura contenedorizada.
- **Logros clave**:
  - Limpieza integral de componentes y rutas obsoletas.
  - Regeneración de activos e iconos binarios de la PWA con los 4 colores sagrados Misak.
  - Contenedores multi-stage endurecidos (ejecución sin privilegios, sistema de archivos en solo lectura y proxy reverso de mismo origen).

### 🔹 `Spec 012` (`v0.1.0` – `v0.3.0`) — Matriz Bilingüe, Búsqueda Híbrida Multinivel, Deep Linking y Abreviaturas
- **Problema resuelto**: Lograr simetría total en búsquedas `Namtrik ↔ Castellano`, navegación directa sin saltos visuales hacia cualquier término o subnivel, experiencia móvil/teclado de primer nivel y catalogación dinámica de abreviaturas gramaticales.
- **Logros clave**:
  - **Matriz de Equivalencias Bilingüe (`1.633` relaciones)** y motor de búsqueda híbrido con **Reciprocal Rank Fusion (RRF)** y arquitectura `pgvector` soberana (Principios CARE).
  - **Buscador Global Multinivel Semaforizado (`>= 1` carácter)** en modal nativo `<dialog>` con atajos **Keyboard Geek**, auto-foco móvil síncrono y **Lupa Flotante Arrastrable (`DraggableSearchTrigger`)** con persistencia canónica de posición (`FabAnchor`).
  - **Deep Linking Anti-CLS** (`#term-{id}` y `#subnivel-{slug}`) con estabilización de scroll y resaltado visual accesible.
  - **Catálogo Dinámico de 41 Abreviaturas Gramaticales** del Equipo Lingüístico con componente `AbbreviationBadge` responsivo y gestión administrativa protegida (`409 Conflict`).
  - **Editor Multiforma de Sentidos** y **Módulo de Gestión Taxonómica** con protección contra borrado de nodos con dependencias.
