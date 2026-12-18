# Taxonomía Semántica Recursiva, Espiral Polar `C¹` y Modelo «Sentido + Formas» 🌿

A diferencia de los diccionarios alfabéticos convencionales, **`Wamtɵrmarɵpik — Diccionario Misak`** organiza el conocimiento siguiendo el orden cosmogónico del territorio Misak, comenzando por el fuego del hogar (*Ya*) y expandiéndose en espiral hacia la huerta cercana (*Ya tul*), la huerta de montaña (*Tra tul*), los animales originarios (*Kau ushamera*), las plantas (*Tusrmera*) y el territorio grande (*Namui nu pirɵ*).

---

## 1. Arquitectura de la Taxonomía Semántica (`v1` — `76` Nodos y `6` Home Slots)

El árbol taxonómico oficial (`Spec 004`, `Spec 019`, `ADR-0014`) integra **`76` nodos** organizados en **cuatro niveles jerárquicos con soporte recursivo** más **`6` `HomeSlot`s activos 1:1** (extensibles dinámicamente a `N` campos futuros):

```mermaid
graph TD
    Root["Espiral Cosmovisión Misak (6 Home Slots Activos 1:1 → N)"] --> C1["C1 · Ya (La casa)"]
    Root --> C2["C2 · Ya tul (La huerta)"]
    Root --> C3["C3 · Tra tul (La huerta lejana)"]
    Root --> C4["C4 · Kau ushamera (Animales originarios)"]
    Root --> C5["C5 · Tusrmera (Las plantas · 143 directos)"]
    Root --> C6["C6 · Namui nu pirɵ (Nuestro territorio · 9 subcampos)"]

    C1 --> S1["Subcampos (27 activos en C1..C4, C6)\nEj. Nakchak, Yaketa, Illimera, Pimera"]
    S1 --> M1["Microcampos (34 de 1.er nivel)\nEj. Nakkuk (Fogón), Pɵrtsi (Chumbe)"]
    M1 --> Sub["Subniveles Recursivos (9 activos)\nEj. Funciones fisiológicas, Emociones"]
```

### Distribución Oficial de los `6` Campos Semánticos Activos (`v1`)

| Campo | Nombre en Namtrik | Castellano | Subcampos | Alcance y Particularidades (`v0.9.0`) |
| :---: | :--- | :--- | :---: | :--- |
| **`C1`** | **Ya** | *La casa* | `6` | *Nakchak*, *Wallikatɵ*, *Yaketa*, *Yamenta*, *Ya chitɵtɵkaik kuik*, *Pek pek Misak*; incluye `37` microcampos (con `9` subniveles recursivos en *Namui asru mɵrɵraik*). |
| **`C2`** | **Ya tul** | *La huerta* | `5` | Terminología agrícola, partes de las plantas, pan coger, plantas medicinales (*Mɵ tsilɵmera*) y animales domésticos (*Ya ushamera*, `2` microcampos). |
| **`C3`** | **Tra tul** | *La huerta lejana* | `1` | Labranza de altura (términos directos en `C3`) y enfermedades de las plantas (*Tusryu kuantrɵmera*). |
| **`C4`** | **Kau ushamera** | *Los animales originarios* | `6` | Aves (*Illimera*), terrestres, acuáticos, anfibios, insectos (*Pɵlɵmmera*) y vermes (*Kushimera*), `3` microcampos y nomenclatura científica (`nombreCientifico`). |
| **`C5`** | **Tusrmera** | *Las plantas* | `0` *(plano)* | **`143` términos directos** colgados del campo raíz sin subcampos intermedios, habilitados vía `_count.sentidosUbicacion` y SVG cultural de flora (*Muin tusr* + *Pinpur*). |
| **`C6`** | **Namui nu pirɵ** | *Nuestro territorio* | `9` (`C6.S1..S9`) | **`175` términos** distribuidos en: Relieve, Rocas y minerales, Pisos térmicos, Las aguas, Recursos hídricos, Horizontes del suelo, Tipos de suelo, Toponimias y Actores armados dentro del territorio; SVG territorial (*Cordillera Tun*, *Pientamu*/*Ñimpisu*, *Pirɵ*). |

*(Los campos proyectados **Namui nu isuik** y **Srɵ wammera** permanecen diferidos hasta contar con corpus lingüístico ratificable).*

---

## 2. Espiral Polar `C¹` Hermite, Portadas y Formato en Cabeceras (`Spec 017`, `Spec 021`, `Spec 022`)

- **Espiral de Cosmovisión Misak (`misakSpiralLayout.ts`, `ADR-0016`)**: Posiciona los `6` campos activos en sentido horario desde el centro hacia afuera (**`Ya` → `Ya tul` → `Tra tul` → `Kau ushamera` → `Tusrmera` → `Namui nu pirɵ`**) mediante interpolación polar `C¹` monótona (Hermite / Fritsch-Carlson sobre `ρ(θ)` con muestreo `~3.5°` y **`0.0 px` de desvío nodal**), preservando etiquetas Namtrik visibles en escritorio y móvil vertical e `icon-only` en *landscape* bajo.
- **Portadas y Renderizado Seguro (`TaxonomyCoverImage`, `Spec 022`)**: En `/campos` y niveles derivados, la fotografía WebP ratificada (`taxonomia_medios`) excluye el emblema SVG de respaldo; los títulos y descripciones de `CamposIndex`, `FieldHero`, `SubfieldCard`, `MicrofieldCard` y `MicrofieldSubnivel` usan `<NamtrikInlineText language="namtrik" />`, limpiando delimitadores en `alt` con `stripInlineFormatting`.

---

## 3. Modelo Léxico Canónico (`1.671` Sentidos) y Extracción OOXML Endurecida (`Spec 022`, `Spec 023`)

- **Sentido Léxico (`1.671` activos)** con código de negocio estable (`ADR-0014`) y **Formas Namtrik (`1.789` activas)** reconciliadas *in-place* por `orden` para preservar `medios_culturales.forma_id` (`V. 1..3`, homónimos, `neol.`, `46` abreviaturas).
- **Preservación de Runs Inline OOXML para `C7`+ (`Spec 022`)**: `ooxmlWorkbookReader.ts` y `lexiconParser.ts` extraen runs inline `<r><rPr><b/>/<i/></rPr>` desde libros `.xlsm` (ignorando `styles.xml`) hacia sintaxis `**negrita**`/`_cursiva_` en campos futuros (`C7`+) sin contaminar `nombreCientifico`, lemas ni `espanolGlosa` con `**`.
- **Cotas Anti-*ZIP Bomb* y Bloqueo de *Path Traversal* (`Spec 023`)**: El lector OOXML puro solo lee entradas `.xml`/`.rels` (ignorando `xl/vbaProject.bin` y macros) aplicando límites estrictos (`maxTotalEntries: 5000`, `maxXmlEntries: 2000`, `maxEntryUncompressedBytes: 25 MiB`, `maxTotalUncompressedBytes: 64 MiB`, `maxCompressionRatio: 100` desde `1 MiB`, `inflateRawSync(..., { maxOutputLength })`), validación de offsets/firma local y bloqueo de `../`, `\`, `\0`.

<details>
<summary><strong>🧭 Evidencias de Navegación Taxonómica <code>C1</code>–<code>C6</code> (<code>6</code> capturas — <code>v0.9.0</code>)</strong></summary>

| Campo `C1 · Ya` (Cabecera y Fotografía) | Campo `C1 · Ya` (Subcampos Territoriales) |
| :---: | :---: |
| ![Vista superior del campo C1 Ya con fotografía de referencia y jerarquía bilingüe][shot-cs1-a] | ![Listado de subcampos de C1 Ya en tarjetas accesibles con contraste WCAG 2.2 AAA][shot-cs1-b] |

| Subcampo `C1.S1 · Nakchak` (Parte 1) | Subcampo `C1.S1 · Nakchak` (Parte 2) |
| :---: | :---: |
| ![Subcampo C1.S1 Nakchak (Cocina) con contextualización etnográfica][shot-cs1-ss1-a] | ![Microcampos internos de C1.S1 Nakchak para navegación profunda][shot-cs1-ss1-b] |

| Microcampo `C1.S1.M1 · Wammera` | Índice General (`C1`–`C6`) |
| :---: | :---: |
| ![Microcampo C1.S1.M1 Wammera mostrando lemas Namtrik en tipografía Andika y abreviaturas en cursiva][shot-cs1-ss1-ms1] | ![Índice general de los 6 campos semánticos C1 a C6 con portadas WebP y emblemas Misak][shot-cs] |

</details>

---

[shot-cs1-a]: https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/3.CS1.webp?v=0.9.0
[shot-cs1-b]: https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/4.CS1.webp?v=0.9.0
[shot-cs1-ss1-a]: https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/5.CS1-SS1.webp?v=0.9.0
[shot-cs1-ss1-b]: https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/6.CS1-SS1.webp?v=0.9.0
[shot-cs1-ss1-ms1]: https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/7.CS1-SS1-MS1.webp?v=0.9.0
[shot-cs]: https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/8.CS.webp?v=0.9.0
