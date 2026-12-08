# Buscador Global Híbrido Multinivel y UX (Mobile & Desktop) 🔍

El motor de búsqueda y la experiencia de lectura de **`Wamtɵrmarɵpik — Diccionario Misak`** (`Spec 009`, `Spec 012`, `Spec 015`, `Spec 016`, `Spec 020`, `Spec 021`) están diseñados para que estudiantes, sabedores e investigadores encuentren al instante **categorías territoriales**, **términos en Namtrik**, **equivalencias en castellano** y **especies biológicas** tanto en escritorio como en teléfonos móviles.

| Buscador Global Híbrido `<dialog>` Semaforizado | Ficha Léxica, Cursivas y Nombres Científicos |
| :---: | :---: |
| ![Buscador global nativo dialog con resultados multinivel semaforizados][shot-search] | ![Ficha de términos en Namtrik con tipografía Andika, cursivas lexicográficas y epítetos científicos][shot-terminos] |

---

## 1. Búsqueda Híbrida Multinivel Semaforizada (`>= 1` Carácter)

Desde el primer carácter (incluyendo monografemas como **`ú`** o **`u`** para *Ú — Flor*), el endpoint `GET /api/dictionary/words/search` jerarquiza simultáneamente **5 niveles** con insignias semaforizadas y clave compuesta determinista `resultKey` (`${tipoResultado}:${id}`, acotando los resultados taxonómicos a `page = 1` para evitar duplicaciones):

| Nivel Visual | Tipo de Resultado | Ejemplo de Consulta | Destino de Navegación |
| :---: | :--- | :--- | :--- |
| **Nivel 1** | **Campo Semántico** | `"ya"`, `"tusrmera"`, `"territorio"` | Vista del Campo (`/campos/:fieldSlug`) |
| **Nivel 2** | **Subcampo Semántico** | `"cocina"`, `"nakchak"`, `"aves"` | Vista del Subcampo (`/campos/:fieldSlug/:subfieldSlug`) |
| **Nivel 3** | **Microcampo Semántico** | `"chumbe"`, `"pɵrtsi"`, `"fogón"` | Vista del Microcampo (`.../microfieldSlug`) |
| **Nivel 4** | **Subnivel Recursivo** | `"emociones"`, `"fisiológicas"` | Anclaje directo al Subnivel (`#subnivel-{slug}`) |
| **Nivel 5** | **Término Léxico / Especie** | `"pura"`, `"maíz"`, `"Gastropoda"` | Anclaje profundo al término (`#term-{id}`) |

---

## 2. Matriz Bilingüe (`1.960`+ Equivalencias) y Fusión de Rankings (RRF)

- **Simetría Bilingüe (`Namtrik ↔ Castellano`)**: La matriz indexa **`1.960` equivalencias en Neon** (`2.055` en desarrollo local) conectando glosas directas, sub-acepciones, núcleos nominales, raíces morfológicas y nombres científicos biológicos sobre **PostgreSQL 18 + `pgvector`**.
- **Normalización Fonética Armónica y RRF ($k = 60$)**: Convierte variantes de teclado (`ø`, `θ`, `ə`, cirílico `\u04e9`) hacia `ɵ` (`U+0275`), ignora tildes (`corazon` ↔ `corazón`, `malo` ↔ `malɵ`), combina coincidencias exactas, prefijos, trigramas (`pg_trgm`), FTS y similitud vectorial local bajo **Principios CARE**, e informa el motivo de coincidencia (**Exacta**, **Prefijo**, **Equivalencia**, **En descripción**).

---

## 3. Tipografía `Andika`, Renderizado Lingüístico y Rendimiento (`Spec 021`)

- **Tipografía `Andika` WOFF2-Only y Jerarquía Móvil (`Namtrik > Castellano`)**:
  - Autoalojamiento estricto de `8` archivos `.woff2` (`@fontsource/andika`, cobertura nativa offline de `ɵ` `U+0275` y `Ɵ` `U+019F`) eliminando cualquier salto tipográfico en fichas (`TermRow`), buscador y vistas móviles.
  - En móvil y escritorio, el lema en Namtrik encabeza con mayor jerarquía visual frente a la glosa castellana.
- **`<ScientificName />` y `<NamtrikInlineText />`**:
  - `<ScientificName />` envuelve directamente `nombreCientifico` en `<i lang="la" className="italic">` sin listas cerradas.
  - `<NamtrikInlineText />` (`namtrikInlineTokenizer.ts`, `0` `dangerouslySetInnerHTML`) detecta palabras con `[ɵƟ]`, voces Namtrik del glosario puente `C1`–`C6` y marcado editorial `_texto_` (renderizando `<i lang="gum">` o `<i className="italic">` neutro según contenido), **excluyendo explícitamente `Guambía`** (siempre en redonda).
  - Las **`46` abreviaturas gramaticales** se muestran en cursiva lexicográfica accesible WCAG 2.2 AA.

---

## 4. UX Mobile/Desktop, Keyboard Geek, Optimización GPU y Deep Linking

- **Modal `<dialog>` y Lupa Flotante Persistente (`FabAnchor`)**: Acceso con `⌘K` / `Ctrl+K` / `/` o desde la lupa arrastrable (`DraggableSearchTrigger`) con persistencia proporcional de coordenadas y adaptación en tiempo real al teclado virtual (`--vvh >= 160 px`) y modo *landscape* (`safe-area-inset-*`, tap targets `>= 44px`/`48px`, hints por `@media (hover: hover) and (pointer: fine)`).
- **Optimización GPU (`Spec 016`, `Spec 020`)**: Supresión de `backdrop-filter` apilados y `animate-pulse`, pausa de animaciones de fondo mientras el `<dialog>` está abierto (`body:has(dialog.misak-search-dialog[open])`), `content-visibility: auto` en `TermList` y `<ScrollRestoration />` determinista en documento raíz.
- **Suite *Keyboard Geek* y Deep Linking Anti-CLS**: Navegación con `↑`/`↓`, `Ctrl+N/P`, `PageUp/Down`, `Ctrl+Home/End`, `Ctrl+Enter`, `Alt+O` (inserta `ɵ`), `Ctrl+U`, guardia IME en `Escape`, y anclaje estabilizado (`#term-{id}`, `#subnivel-{slug}`) con `MutationObserver` + `ResizeObserver`.

<details>
<summary><strong>📱 Evidencias Móviles Verificadas (<code>5</code> capturas — <code>v0.8.0</code>)</strong></summary>

| Portada Móvil (`Andika`) | Espiral Móvil Vertical | Buscador y Lupa Flotante |
| :---: | :---: | :---: |
| <img src="https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/movil1.webp?v=0.8.0" width="240" alt="Portada móvil de Wamtɵrmarɵpik con tipografía Andika y jerarquía visual Namtrik" /><br>[Ver tamaño completo][shot-movil1] | <img src="https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/movil2.webp?v=0.8.0" width="240" alt="Espiral de Cosmovisión Misak en pantalla móvil con etiquetas Namtrik legibles" /><br>[Ver tamaño completo][shot-movil2] | <img src="https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/movil3.webp?v=0.8.0" width="240" alt="Buscador global híbrido móvil adaptado a viewport y lupa flotante persistente" /><br>[Ver tamaño completo][shot-movil3] |

| Catálogo Semántico Móvil | Ficha Léxica y Audio Móvil | |
| :---: | :---: | :---: |
| <img src="https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/movil4.webp?v=0.8.0" width="240" alt="Exploración taxonómica en móvil con tap targets accesibles" /><br>[Ver tamaño completo][shot-movil4] | <img src="https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/movil5.webp?v=0.8.0" width="240" alt="Ficha léxica móvil con jerarquía Namtrik sobre Castellano, cursivas y audio" /><br>[Ver tamaño completo][shot-movil5] | *Todas las vistas móviles cumplen tap targets `≥ 48×48 px` y cero desbordamiento horizontal.* |

</details>

---

[shot-search]: https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/9.search.webp?v=0.8.0
[shot-terminos]: https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/10.terminos.webp?v=0.8.0
[shot-movil1]: https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/movil1.webp?v=0.8.0
[shot-movil2]: https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/movil2.webp?v=0.8.0
[shot-movil3]: https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/movil3.webp?v=0.8.0
[shot-movil4]: https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/movil4.webp?v=0.8.0
[shot-movil5]: https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/movil5.webp?v=0.8.0
