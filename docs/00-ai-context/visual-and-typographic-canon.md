# Canon Visual, Simbólico y Tipográfico Oficial 🎨

> **Propósito:** Especificar con exactitud matemática y simbólica la identidad visual vigente de **`Wamtɵrmarɵpik — Diccionario Misak`** (`v0.9.0`). Este documento sustituye las referencias preliminares basadas en `Spline Sans` (`ADR-0006`, sustituido por `ADR-0016`) y constituye la norma obligatoria para diseño UI, material gráfico e investigación de marca.

---

## 1. Paleta Cromática Oficial Misak (Los 4 Colores Sagrados)

La interfaz pública de **`Wamtɵrmarɵpik`** se fundamenta exclusivamente en los **cuatro colores sagrados de la Bandera y el tejido tradicional del Pueblo Misak** (Resguardo de Guambia):

| Color Oficial | Valor Hexadecimal | Rol en el Sistema Digital | Significado Ancestral y Simbólico (Bandera y Escudo Misak) |
| :--- | :---: | :--- | :--- |
| **Magenta / Fucsia Misak** | `#E52D6D`<br>*(Hover/Acento WCAG: `#C41E58`)* | **Color Primario de Interacción**: Botones de acción principal, estados activos, indicadores de foco e insignias de énfasis cultural. | Representa la **armonía y el respeto hacia nuestros antepasados**, siguiendo la línea ideológica de la vida indígena guambiana, así como la fuerza vital de la sangre y la comunidad. |
| **Azul Misak (*Piurek*)** | `#0055AA` | **Color Secundario y Estructural**: Bordes de tarjetas territoriales, anillos de enfoque accesible, navegación secundaria y resplandores ambientales. | Representa **nuestro vestido tradicional de hoy** (tanto de hombre como de mujer), la identidad comunitaria, las lagunas sagradas y el **aire puro que respiramos en las montañas**. |
| **Blanco Puro** | `#FFFFFF` | **Jerarquía Tipográfica Primaria**: Todos los encabezados estructurales (`h1`, `h2`, `h3`) y textos principales sobre lienzo oscuro (contraste máximo `21:1` WCAG 2.2 AAA). | Representa la **pureza, fidelidad y cumplimiento de todos los actos**, la alegría del matrimonio y el ***Pishintɵ waramik*** (*la paz y la armonía*). |
| **Negro Puro (*Nupirau*)** | `#000000`<br>*(Superficies: `#07090D`, `#141820`)* | **Lienzo Territorial Base**: Fondo principal de la experiencia pública curada, proporcionando profundidad y realce a los emblemas culturales. | Representa a **nuestra Madre Tierra**, porque allí nacemos, en ella trabajamos mientras vivimos y, cuando expiramos, nos abriga para siempre en su seno. |

### Regla Arquitectónica de Jerarquía Cromática (`Opción A′`)
En el ámbito público de `Wamtɵrmarɵpik` rige el principio:
> **«El blanco jerarquiza, el color señala, los componentes estructurales identifican.»**
- Los títulos estáticos de sección (`h1`, `h2`, `h3`) se renderizan siempre en **Blanco Puro (`#FFFFFF`)** para garantizar legibilidad AAA y sobriedad editorial.
- El **Magenta Misak (`#E52D6D`)** y el **Azul Misak (`#0055AA`)** se reservan para controles interactivos, estados de selección y la **cinta cuatricolor Misak** (`MisakBandStripe`) presente en la cabecera, tarjetas y modales.

---

## 2. Historia y Simbología de los Emblemas Oficiales

En la sección pública **«Símbolos del pueblo Misak»** (`/#simbolos`), la plataforma exhibe tres emblemas institucionales en tarjetas interactivas con giro 3D:

### 2.1 La Bandera del Pueblo Misak (Creada en 1980)
- **Origen Histórico**: Creada en **1980** con raíz en las luchas de **recuperación de tierras**. Su concepción nació del **Taita Vicente Tombé**, residente en la vereda Ñimbe, a partir de un sueño revelador, los colores del atuendo tradicional del hombre y de la mujer Misak, las faenas del campo y el sistema de gobierno propio.
- **Composición**:
  - Cuatro franjas horizontales principales (**Fucsia/Magenta, Azul, Blanco y Negro**).
  - En el borde inferior de la franja negra lleva una **lista multicolor** que simboliza el intercambio de ideas, la cooperación en el trabajo colectivo (*minga*) y la combinación de saberes.
  - Incluye una lista pequeña **blanca y roja**, donde el rojo representa la sangre pura del indígena guambiano.
  - Su acabado artesanal honra el espíritu del trabajo y la maestría textil de la **mujer guambiana**.
- **El Asta y el Bastón de Mando**:
  - La bandera se iza sobre un **bastón de mando** que sirve de asta, coronado en su parte superior por un **machete con mango verde selva** (símbolo de las faenas diarias de la agricultura).
  - Se asegura al asta mediante un **cordón trenzado a mano** terminado en **dos borlas** con los colores sagrados.

### 2.2 El Escudo del Pueblo Misak — *Nuisuik* (Creado en 1988)
- **Origen Histórico**: Creado en **1988** mediante un concurso comunitario dirigido a maestros y estudiantes del resguardo, bajo las pautas filosóficas trazadas por los **taitas y el Cabildo de 1988**.
- **Significado Filosófico (*Nuisuik*)**: El escudo encarna el ***Nuisuik*** (*«nuestro pensamiento filosófico y nuestras luchas en todos los tiempos»*), conformado por 12 dimensiones indivisibles: **política, territorio, autoridad, lengua, educación, salud, justicia, identidad, cultura, pensamiento, ciclo de vida y cosmovisión**.
- **Elementos Iconográficos del Escudo**:
  1. **Fondo azul claro (*Kɵtrak*)**: El páramo sagrado.
  2. **Cerro del Purayatun en verde oscuro (*Kausrɵ*)**: La alta montaña tutelar.
  3. **Las huellas de los antepasados**: Representan la dualidad y la historia que camina adelante siendo nuestro pasado guía.
  4. **Verde claro (*Wampik*)**: El caminar por el valle grande, en contraste de verdes que revela la profundidad del paisaje natural.
  5. **La Bandera *Tsurɵpall***: Abraza y da la vuelta al mundo guambiano, al territorio grande, simbolizando las luchas del pasado, del presente y del futuro.
  6. **El Bastón de Mando con Machete**: El bastón representa la autoridad legítima y el machete la laboriosidad constante y milenaria del pueblo Misak.
- **Integridad Gráfica e Iconografía PWA (`Spec 021`)**:
  - El **Escudo oficial del Resguardo de Guambia** fue regenerado íntegramente **sin recorte** en `escudo-misak.{png,webp}`, `favicon.ico`, `apple-touch-icon.png` e íconos PWA (`any` y `maskable` con **`18 %` de zona segura**), retirando el icono vectorial provisional `icon.svg`.

### 2.3 El Tercer Emblema: Logo del Equipo Lingüístico Misak
- **Ubicación en la Plataforma**: Ocupa la **tercera tarjeta de honor** en la sección «Símbolos del pueblo Misak», junto a la Bandera (1980) y el Escudo (1988).
- **Estado Actual**: Cuenta con un espacio reservado con título **«Logo del equipo lingüístico Misak»** y subtítulo **«Investigación comunitaria Namtrik – Castellano»** (actualmente representado por un ícono temporal de libro abierto en `#E52D6D` a la espera del emblema definitivo).
- **Ver dossier completo para su diseño en**: [`linguistic-team-brand-brief.md`](linguistic-team-brand-brief.md).

---

## 3. Canon Tipográfico: `Andika` WOFF2-Only (`ADR-0016`)

### 3.1 Migración desde `Spline Sans` (`ADR-0006`) hacia `Andika` (`ADR-0016`)
El alfabeto **Namtrik** emplea de forma intensiva la vocal central **`ɵ`** (`U+0275`, bloque *IPA Extensions*) y su mayúscula **`Ɵ`** (`U+019F`, bloque *Latin Extended-B*).
- **Situación previa (`ADR-0006`, sustituido)**: `Spline Sans` carecía de `ɵ`/`Ɵ` y dependía de una regla sintética `@font-face` (`MisakNamtrikHarmony`) con `local('Noto Sans')` y `size-adjust: 96%` además de descarga externa.
- **Norma vigente (`Spec 021`, `ADR-0016`)**: Se retira definitivamente `Spline Sans` y la regla sintética `MisakNamtrikHarmony`, adoptando **`Andika`** (`@fontsource/andika`, SIL International, licencia `OFL-1.1`) como tipografía oficial para la lengua **Namtrik** y titulares principales:
  - **Autoalojamiento estricto WOFF2-only**: `8` archivos `.woff2` (`latin` y `latin-ext`, pesos `400` y `700` en variantes `normal` e `italic`, `0` archivos `.woff`), con un peso total empaquetado de `408.08 KiB` en precache PWA (~`73 %` menos que importar CSS completos de Fontsource) y cumplimiento estricto de **CSP `font-src 'self'`**.
  - **Cobertura nativa e idempotente**: Incluye glifos nativos de alta legibilidad para **`ɵ` (`U+0275`)**, **`Ɵ` (`U+019F`)**, vocales acentuadas y `ñ`/`Ñ` con `font-synthesis: none`, erradicando cualquier *per-character fallback*.
  - **Tipografía complementaria (`Noto Sans`)**: Se conserva para prosa en castellano, abreviaturas gramaticales (`AbbreviationBadge`), epítetos científicos (`<i lang="la">`) y el panel editorial administrativo.

### 3.2 Jerarquía Visual `Namtrik > Castellano` y Formato Inline Seguro (`Spec 021`, `Spec 022`)
- **Primacía visual `Namtrik / Castellano >= 1.25×`**: En fichas léxicas (`TermRow.tsx`, glosa castellana en `text-base sm:text-lg font-semibold`, contextos Namtrik `text-white/85` y explicaciones `text-white/75` con divisor horizontal móvil en `1` columna anulado en escritorio), resultados de búsqueda (`SearchBox`), cabeceras de campos (`FieldHero`) y tarjetas semánticas, el lema en **Namtrik** (`Andika`) encabeza con mayor jerarquía tipográfica respecto a la glosa en castellano.
- **Motor dual seguro `<NamtrikInlineText language="namtrik" | "spanish" />` (`0 B` extra en fuentes)**:
  - Soporta **`**negrita**`** (`font-bold`, peso `700`), **`_cursiva_`** (`italic`) y **`**_negrita+cursiva_**`** sobre los mismos `8` archivos `.woff2` de `Andika` + `Noto Sans`, con **`0` `dangerouslySetInnerHTML`** y **`0` dependencias WYSIWYG externas**.
  - En prosa castellana (`language="spanish"`), distingue `<i lang="gum" className="font-namtrik italic">` (grafemas `[ɵƟ]`, voces puente `C1`–`C6` y marcado `_texto_` cultural) frente a `<i className="italic">` neutro; la palabra **`Guambía`** permanece explícitamente en redonda.
  - `stripInlineFormatting` limpia delimitadores `**` y `_` en atributos accesibles (`aria-label`, `alt`, `AudioPlayButton.lema`).
- **Nombres científicos y abreviaturas**:
  - `<ScientificName />` envuelve directamente `nombreCientifico` en `<i lang="la" className="italic">`.
  - Las `46` abreviaturas gramaticales se muestran en cursiva tipográfica real accesible (`WCAG 2.2 AA`) en las fichas públicas.

---

## 4. Geometría de Portada: Espiral Polar `C¹` Hermite y Hero Limpio (`Spec 021`)

### 4.1 Espiral de Cosmovisión Misak (`misakSpiralLayout.ts`)
Sustituyendo la constelación flotante previa con animaciones continuas GPU (`misakNodeDrift`), la portada traza el recorrido cosmogónico en **sentido horario desde el centro hacia afuera**:
> **`Ya` → `Ya tul` → `Tra tul` → `Kau ushamera` → `Tusrmera` → `Namui nu pirɵ`** *(extensible dinámicamente a `N > 6` campos futuros).*

- **Precisión matemática**: Interpolación polar **`C¹` monótona** (Hermite / Fritsch-Carlson sobre `ρ(θ)` muestreada cada `~3.5°`) sobre un único `<svg aria-hidden="true">` (`fill="none"`, `vector-effect="non-scaling-stroke"`), pasando por el centro exacto de cada nodo con **`0.0 px` de desvío** y moderación de excentricidad horizontal (`rx <= 1.55 · ry`).
- **Legibilidad adaptativa**: Los nodos mantienen visibles ícono + etiqueta Namtrik (`lang="gum"`) en escritorio y móvil vertical (`375×667`, `390×800`, `390×844`, etc.), degradando a `icon-only` (`>= 48×48 px`) únicamente en *landscape* compacto donde las etiquetas colisionarían.

### 4.2 Hero Limpio, Título Unificado y Controles de Carrusel
- **Identidad unificada**: `<title>` raíz y regiones `aria-live` usan **`Wamtɵrmarɵpik – Diccionario`**, suprimiendo la redundancia `"Misak"` junto a `"Diccionario"` en el rotador del Hero.
- **Controles minimalistas sin paginadores**: Se retiran los puntos paginadores del Hero, conservando únicamente los **`3` controles accesibles** (*Anterior*, *Pausar/Reanudar*, *Siguiente*, todos `>= 48×48 px`) acompañados de un anuncio accesible para lectores de pantalla cuando `slides.length > 1`.
