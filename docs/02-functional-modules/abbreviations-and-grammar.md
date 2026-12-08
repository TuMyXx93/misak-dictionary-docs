# Catálogo Dinámico de Abreviaturas Gramaticales (46 Etiquetas Oficiales) 📖

Para reflejar con precisión la estructura morfosintáctica, los préstamos históricos de contacto lingüístico y los dominios de conocimiento de la lengua Namtrik, **`Wamtɵrmarɵpik — Diccionario Misak`** (`Spec 012`, `Spec 019`, `Spec 021`) integra el catálogo oficial de **46 abreviaturas gramaticales y temáticas** definidas por el **Equipo Lingüístico Misak** (migraciones `0015` y `0019`).

---

## 1. Experiencia Interactiva y Cursiva Lexicográfica (`AbbreviationBadge`)

En lugar de mostrar abreviaturas crípticas o estilizadas como código plano, cada ficha léxica y cada resultado de búsqueda transforma estas siglas en **insignias en cursiva lexicográfica real accesible (`WCAG 2.2 AA`)**:

- **En Lectura Pública (`Spec 021`)**: Las abreviaturas gramaticales se renderizan en cursiva tipográfica (`Noto Sans` italic) respetando la convención académica de diccionarios bilingües sin sacrificar legibilidad móvil.
- **En Escritorio y Pantallas Táctiles (`Spec 012`, `Spec 016`)**: Al pasar el cursor, enfocar con teclado o tocar una abreviatura en una ficha léxica, se despliega un *tooltip* flotante de alto contraste (renderizado en portal `position: fixed` con `MutationObserver` singleton y componente optimizado `StaticAbbreviationPill`) que muestra el **código oficial** y su **significado gramatical completo**.
- **En Listas de Búsqueda (`role="option"`)**: Dentro del desplegable del buscador global, las abreviaturas se renderizan como etiquetas semánticas `<abbr>` nativas de HTML5 para mantener intacta la acción de selección de un solo clic o toque hacia el término.

---

## 2. Las 46 Abreviaturas Oficiales del Diccionario Misak (`v1`)

El catálogo ratificado (incorporando las `5` nuevas categorías de la migración `0019`: `loc. adv.`, `entom.`, `polit.`, `gén.` y `s.c.`) se organiza funcionalmente en cinco familias lingüísticas:

### 2.1 Categorías Léxicas y Morfosintácticas Fundamentales (`13`)
| Abreviatura | Significado Completo |
| :---: | :--- |
| **`s.`** | Sustantivo |
| **`s.c.`** | Sustantivo compuesto *(incorporada en migración `0019`)* |
| **`v.`** | Verbo |
| **`v. pos.`** | Verbo posicional |
| **`VB.`** | Vesícula Biliar *(dominio anatómico específico en corpus)* |
| **`adj.`** | Adjetivo |
| **`cal.`** | Calificativo |
| **`adv. lugar`** | Adverbio de lugar |
| **`adv. c.`** | Adverbio de cantidad |
| **`cuant. nom.`** | Cuantificador nominal |
| **`interj.`** | Interjección |
| **`amb.`** | Ambiguo |
| **`símb.`** | Símbolo |

### 2.2 Sintagmas, Locuciones y Estructuras Oracionales Complejas (`13`)
| Abreviatura | Significado Completo |
| :---: | :--- |
| **`sn.`** | Sintagma Nominal |
| **`sv.`** | Sintagma verbal |
| **`loc.`** | Locución |
| **`loc. adv.`** | Locución adverbial *(incorporada en migración `0019`)* |
| **`loc. adv. l.`** | Locución adverbial de lugar |
| **`loc. nom.`** | Locución nominal |
| **`loc. verb.`** | Locución verbal |
| **`loc. conjunt. temp.`** | Locución conjuntiva temporal |
| **`loc. interj.`** | Locución interjectiva |
| **`O.E.A.`** | Oración enunciativa afirmativa |
| **`O. S. E. A. P. I.`** | Oración simple, enunciativa afirmativa, predicativa, activa e intransitiva |
| **`O.S.Adv. Tiem.`** | Oración subordinada adverbial de tiempo |
| **`orac. condic.`** | Oración condicional |

### 2.3 Género, Número y Variación Léxica (`8`)
| Abreviatura | Significado Completo |
| :---: | :--- |
| **`gén.`** | Género *(incorporada en migración `0019`)* |
| **`f.`** | Femenino |
| **`m.`** | Masculino |
| **`sing.`** | Singular |
| **`pl.`** | Plural |
| **`V. 1`** | Variante 1 |
| **`V. 2`** | Variante 2 |
| **`V. 3`** | Variante 3 |

### 2.4 Vitalidad Lingüística y Préstamos Etimológicos de Contacto (`5`)
| Abreviatura | Significado Completo |
| :---: | :--- |
| **`neol.`** | Neologismo |
| **`plac.`** | Préstamo léxico adaptado del castellano |
| **`plaq.`** | Préstamo léxico adaptado del quechua |
| **`plaqui.`** | Préstamo léxico adaptado del quichua |
| **`plan.`** | Préstamo léxico del Náhuatl |

*(Nota `Spec 019` / `ADR-0014`: el parser léxico distingue explícitamente entre `plac.`, `plaq.`, `plaqui.` y `plan.` evitando cualquier colapso semántico durante la ingesta).*

### 2.5 Dominios Especializados del Saber (`7`)
| Abreviatura | Significado Completo |
| :---: | :--- |
| **`bot.`** | Botánica |
| **`entom.`** | Entomología *(incorporada en migración `0019`)* |
| **`Zool.`** | Zoología |
| **`gast.`** | Gastronomía |
| **`educ.`** | Educación |
| **`polit.`** | Política *(incorporada en migración `0019`)* |
| **`ren.`** | Riñón humano |

---

## 3. Gobernanza Dinámica del Catálogo en el Panel Editorial

El catálogo de abreviaturas es **100 % dinámico y administrable por el Equipo Lingüístico** desde el panel editorial (`/admin/sentidos` y API `/api/admin/abbreviations`):

1. **Gestión In-Situ**: Al crear o editar un Sentido Léxico, los editores pueden seleccionar cualquiera de las `46` abreviaturas o abrir el gestor modal para registrar nuevas etiquetas gramaticales conforme avance la investigación de campos futuros (`C7`+).
2. **Protección de Integridad Referencial (`409 Conflict`)**: Si una abreviatura gramatical se encuentra asignada a una o más formas activas del diccionario, el sistema impide su eliminación accidental e informa exactamente cuántos términos dependen de ella, garantizando cero corrupción en las fichas léxicas publicadas.
