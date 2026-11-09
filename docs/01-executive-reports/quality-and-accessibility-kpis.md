# Indicadores de Calidad, Accesibilidad y Soberanía (KPIs) 🧪

Este informe consolida las métricas objetivas de aseguramiento de calidad (*Quality Assurance*), accesibilidad universal, rendimiento web y soberanía de datos alcanzadas en **`Wamtɵrmarɵpik — Diccionario Misak`** (`v0.5.0-alpha.0`).

---

## 1. Cobertura y Crecimiento de Pruebas Automatizadas (Vitest 4)

Toda funcionalidad especificada bajo SDD cuenta con pruebas unitarias y de integración vinculadas directamente a sus escenarios de aceptación Gherkin (Invariante Constitucional `C2.3`).

### Distribución Actual de la Suite de Pruebas

| Paquete / Capa | Suites de Prueba | Tests Automatizados | Estado de Ejecución | Alcance Validado |
| :--- | :---: | :---: | :---: | :--- |
| **Frontend (`apps/web-client`)** | `77` archivos | **`554` tests** | ✅ `100% PASS` | Componentes UI, constelación semántica, buscador global `<dialog>`, lupa flotante persistente (`FabAnchor`), deep linking anti-CLS, badges de abreviaturas, reproductor de audio, rutas protegidas y vistas del panel editorial. |
| **Backend Unitario (`apps/backend-service`)** | `61` archivos | **`440` tests** | ✅ `100% PASS` | Casos de uso Clean Architecture, entidades de dominio, normalización fonética Namtrik-Español, controladores HTTP, guardas RBAC de 6 roles, validación binaria de medios y gobierno editorial. |
| **Total Unitario Monorepo** | **`138` archivos** | **`994` tests** | ✅ **`100% PASS`** | **Umbral de cobertura de ramas y líneas verificado en CI.** |
| **Integración en Base de Datos Real** | Suite `integration` | **`13` tests** | ✅ `100% PASS` | Ejecución contra motor **PostgreSQL 18 real** verificando la jerarquía de ranking cultural Misak, matriz de equivalencias bilingüe, expresiones regulares y fusión RRF. |

---

## 2. Accesibilidad Universal e Inclusión Digital (WCAG 2.2 AA / AAA)

La plataforma aplica como ley suprema los invariantes de accesibilidad de su Constitución (`C3.1` a `C3.4`):

1. **Contraste Cromático Verificado**:
   - En el ámbito público curado, todos los encabezados estructurales (`h1`, `h2`, `h3`) y textos primarios utilizan **Blanco Puro (`#FFFFFF`) sobre lienzo oscuro (`#000000` / `#07090D`)**, alcanzando el ratio máximo de **`21:1` (WCAG 2.2 Nivel AAA)**.
   - Los controles interactivos de acento aseguran ratios superiores a `5.7:1` (superando ampliamente el mínimo `4.5:1` de WCAG 2.2 AA).
   - En el panel administrativo (`.misak-admin-scope`), los temas **Claro**, **Oscuro** y **Sistema** están calibrados para lectura editorial intensiva sin fatiga visual ni parpadeo de carga (*anti-FOUC*).
2. **Operabilidad Táctil en Dispositivos Móviles (`Tap Targets ≥ 48×48 px`)**:
   - Ningún botón, enlace semántico, control de audio o gatillo de búsqueda baja de `48×48 px` en pantallas móviles (`360 px` de ancho), cumpliendo simultáneamente **WCAG 2.2 AAA**, Material Design (`48dp`) e iOS Human Interface Guidelines (`44pt`).
3. **Navegación «Teclado Primero» y Lectores de Pantalla (WAI-ARIA)**:
   - Soporte integral de teclado en toda la aplicación, incluyendo la suite **Keyboard Geek** en el buscador global (`⌘K`/`Ctrl+K`, `/`, flechas, `Ctrl+N/P`, `PageUp/Down`, `Ctrl+Home/End`, `Alt+O`, `Ctrl+U`, `Escape`) con guardia IME para teclados móviles y composición de caracteres.
   - Regiones semánticas `<section>` vinculadas mediante `aria-labelledby`, listas de resultados con patrón `combobox` / `listbox` y `aria-activedescendant`, y modales nativos `<dialog>` con gestión de foco y anuncios `aria-live="polite"`.
4. **Respeto al Movimiento Reducido (`prefers-reduced-motion`)**:
   - Toda animación en Framer Motion, giro 3D de tarjetas de símbolos, deriva de la constelación semántica y desplazamiento de *deep linking* detecta y respeta la preferencia del sistema operativo `prefers-reduced-motion: reduce`.

---

## 3. Rendimiento Web, Aislamiento de Bundles y PWA Rural

Pensado para funcionar tanto en equipos de escritorio como en teléfonos móviles dentro del Resguardo de Guambia bajo condiciones de conectividad intermitente:

- **Aislamiento Estricto del Bundle Administrativo**:
  - Todo el código del panel editorial (`/admin/*`) se empaqueta en un *chunk* diferido independiente (`admin`) y está excluido del precache del Service Worker público. La comunidad usuaria descarga únicamente los activos ligeros del portal público.
- **Caché Offline Inteligente (Workbox 7)**:
  - **Tipografías e Iconografía**: Estrategia `CacheFirst` para asegurar el renderizado perfecto del grafema `ɵ` (`Spline Sans` + `Noto Sans`) incluso sin conexión a internet.
  - **Medios Culturales Consultados**: Caché local dedicada (`misak-cultural-media-cache`) para pronunciaciones en audio e ilustraciones etnográficas previamente reproducidas, con soporte para respuestas `HTTP 200` y `HTTP 206 Partial Content`.
- **Estabilidad Visual (Anti-CLS en Deep Linking)**:
  - El sistema de anclaje profundo (`#term-{id}` y `#subnivel-{slug}`) supervisa la hidratación asíncrona de datos e imágenes mediante observadores de mutación y redimensionamiento durante una ventana de estabilización, garantizando que el desplazamiento aterrice exactamente en el término buscado con **Cumulative Layout Shift (CLS) cercano a `0`**.

---

## 4. Soberanía de Datos Indígenas (Principios CARE)

El diseño del motor semántico y del almacenamiento multimedia incorpora por arquitectura los **Principios CARE para la Gobernanza de Datos Indígenas** (*Collective Benefit, Authority to Control, Responsibility, Ethics*):

1. **Cero Exfiltración a APIs Comerciales de IA**:
   - El motor de búsqueda híbrido y el puerto de *embeddings* semánticos operan 100% de manera local. Ningún término en lengua Namtrik, oración contextual ni grabación de voz de hablantes nativos se envía a servicios externos de terceros para indexación o entrenamiento.
2. **Control Comunitario de Publicación (`PUBLIC_ONLY_RATIFIED`)**:
   - Las autoridades del proyecto disponen de control instantáneo sobre la visibilidad pública de los contenidos en estado `borrador` frente a los contenidos formalmente `ratificados` por el Equipo Lingüístico, mostrando insignias de transparencia editorial (*«En revisión»*) cuando corresponde.
3. **Trazabilidad y Protección contra Pérdida Patrimonial**:
   - Bloqueo automático (`HTTP 409 Conflict`) ante cualquier intento de eliminar un nodo taxonómico o una abreviatura gramatical que tenga términos activos asociados, más papelera con retención mínima de 30 días y bitácora de auditoría inmutable.
