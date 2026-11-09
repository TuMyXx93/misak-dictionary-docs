# Buscador Global Híbrido Multinivel y Experiencia UX (Mobile & Desktop) 🔍

El motor de búsqueda y descubrimiento de **`Wamtɵrmarɵpik — Diccionario Misak`** (`Spec 009` y `Spec 012 v0.3.0`) ha sido diseñado para que cualquier persona —desde un estudiante escolar en Guambia hasta un investigador lingüístico— encuentre al instante tanto **categorías territoriales** como **términos específicos, variantes dialectales y especies biológicas**.

---

## 1. Búsqueda Híbrida Multinivel Semaforizada (`>= 1` Carácter)

Desde la primera letra introducida (incluyendo monografemas en Namtrik como **`ú`** o **`u`** para *Ú — Flor*), el buscador consulta y jerarquiza simultáneamente **5 niveles estructurales** identificados con insignias cromáticas semaforizadas:

| Nivel Visual | Tipo de Resultado | Ejemplo de Consulta | Destino de Navegación |
| :---: | :--- | :--- | :--- |
| **Nivel 1** | **Campo Semántico** | `"ya"`, `"casa"`, `"animales"` | Vista principal del Campo (`/campos/:fieldSlug`) |
| **Nivel 2** | **Subcampo Semántico** | `"cocina"`, `"nakchak"`, `"aves"` | Vista del Subcampo (`/campos/:fieldSlug/:subfieldSlug`) |
| **Nivel 3** | **Microcampo Semántico** | `"chumbe"`, `"pɵrtsi"`, `"fogón"` | Vista del Microcampo (`.../microfieldSlug`) |
| **Nivel 4** | **Subnivel Recursivo** | `"emociones"`, `"fisiológicas"` | Anclaje directo al Subnivel (`#subnivel-{slug}`) |
| **Nivel 5** | **Término Léxico / Especie** | `"pura"`, `"maíz"`, `"estrella"`, `"Gastropoda"` | Anclaje profundo a la ficha del término (`#term-{id}`) |

---

## 2. Matriz Bilingüe (`1.633` Equivalencias) y Fusión de Rankings (RRF)

### 2.1 Simetría Bilingüe (`Namtrik ↔ Castellano`)
En muchos diccionarios indígenas, buscar una palabra cotidiana en español no arroja resultados si la definición fue redactada como una frase descriptiva (por ejemplo, cuando *Kɵnchapik* se glosa como *"Representación de la estrella"* o *Kɵrɵishik* como *"Nuestro mundo"*).

Para resolver esta asimetría, `Wamtɵrmarɵpik` incorpora una **Matriz Relacional de `1.633` Equivalencias Bilingües** que indexa:
- **Glosas directas y sub-acepciones** separadas atómicamente.
- **Núcleos nominales** extraídos de locuciones descriptivas (*"estrella"* → *Kɵnchapik*, *"mundo"* → *Kɵrɵishik*).
- **Familias y raíces morfológicas Namtrik** (como la familia del maíz: *Pura*, *Puratɵ*, *Pura pishintɵ*, *Purakɵtɵ*).
- **Nombres científicos taxonómicos** de flora y fauna.

### 2.2 Normalización Fonética Armónica y Transparencia Semántica
- **Insensibilidad inteligente a diacríticos y variantes de teclado**: Una persona usuaria puede escribir `"corazon"` o `"corazón"`, `"malo"` o `"malɵ"`, o usar variantes de teclado (`ø`, `θ`, `ə`) y el sistema normaliza automáticamente la consulta hacia la grafía canónica Namtrik (`ɵ` `U+0275`).
- **Insignias de Tipo de Coincidencia**: Cada resultado informa con total transparencia por qué apareció: **Exacta**, **Prefijo**, **Equivalencia** o **En descripción** (mostrando en este último caso un extracto contextual con el término resaltado).
- **Fusión de Rankings (*Reciprocal Rank Fusion — RRF*)**: El motor combina señales léxicas exactas, equivalencias de la matriz bilingüe, similitud tolerante a errores tipográficos (*trigramas*), texto completo y arquitectura vectorial local (`pgvector`) asegurando que las coincidencias exactas de lema y glosa ocupen siempre las primeras posiciones.

---

## 3. Experiencia Interactiva en Móvil, Tablet y Escritorio

### 3.1 Modal Global `<dialog>` y Lupa Flotante Persistente (`DraggableSearchTrigger`)
- **Acceso Universal en 1 Acción**: Disponible desde cualquier página mediante el botón flotante con el icono de búsqueda o mediante atajos de teclado (`⌘K`, `Ctrl+K` o `/`).
- **Persistencia Canónica de Posición (`FabAnchor`)**: La persona usuaria puede arrastrar la lupa flotante a cualquier borde o esquina cómoda de su pantalla. El sistema guarda sus coordenadas proporcionales y **preserva su posición exacta** al abrir y cerrar el buscador, al desplegar o retraer el teclado virtual en móviles, al girar la pantalla (vertical ↔ horizontal) y al navegar entre secciones o rutas.
- **Adaptación a Teclado Virtual Móvil**: En teléfonos y tablets, el diálogo de búsqueda otorga foco de escritura inmediato al abrirse y ajusta dinámicamente su altura útil conforme al área visible real (`visualViewport`), evitando que el teclado en pantalla oculte los resultados.

### 3.2 Suite "Keyboard Geek" para Usuarios Avanzados de Teclado
Para investigadores, editores y usuarios de escritorio, el buscador ofrece una experiencia tipo *Command Palette* de alto rendimiento:
- **Apertura y Cierre Instantáneo**: `⌘K` / `Ctrl+K` o tecla `/` para abrir; `Escape` para limpiar o cerrar devolviendo el foco al elemento previo.
- **Navegación Fluida con Auto-Scroll Determinista**: Flechas `↑`/`↓`, `Ctrl+N`/`Ctrl+P`, saltos de bloque `PageUp`/`PageDown` y extremos `Ctrl+Home`/`Ctrl+End` manteniendo siempre visible la opción activa dentro de la lista sin desplazar el documento de fondo.
- **Acciones Rápidas**: `Enter` para navegar al resultado seleccionado, `Ctrl+Enter` para abrir en pestaña nueva, `Alt+O` para insertar instantáneamente el grafema **`ɵ`** en la posición del cursor, y `Ctrl+U` para limpiar la consulta.

### 3.3 Deep Linking Determinista Anti-CLS (`#term-{id}` y `#subnivel-{slug}`)
Cuando el usuario selecciona un término o subnivel en el buscador (o comparte un enlace directo con `#term-...`), la plataforma:
1. Navega hasta el Campo, Subcampo o Microcampo donde habita el término.
2. Supervisa la carga asíncrona de tarjetas e ilustraciones para evitar saltos de maquetación (*Cumulative Layout Shift*).
3. Desplaza suavemente la vista hasta centrar el término exacto, aplica un **anillo de resaltado visual accesible** y transfiere el foco de lectura para tecnologías de asistencia.
