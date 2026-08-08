# API Pública de Diccionario 🔓

Los endpoints públicos permiten consultar el diccionario, realizar búsquedas bilingües y explorar la taxonomía semántica sin necesidad de autenticación.

---

## 🔍 Endpoints Léxicos

### `GET /api/v1/dictionary/words`
Obtiene un listado paginado de palabras registradas en el diccionario.

- **Query Parameters**:
  - `query` *(optional)*: Texto a buscar (Namtrik o Español).
  - `lang` *(optional)*: Idioma prioritario (`namtrik` | `espanol`). Default: `namtrik`.
  - `categoryId` *(optional)*: Filtrar por ID de categoría semántica.
  - `page` *(optional)*: Número de página. Default: `1`.
  - `limit` *(optional)*: Elementos por página. Default: `20`.

### `GET /api/v1/dictionary/words/:id`
Obtiene los detalles completos de una palabra específica, incluyendo fonética IPA, pronunciación en audio y ejemplos de uso.

### `GET /api/v1/dictionary/search`
Realiza una búsqueda avanzada de texto completo utilizando trigramas y tolerancia a acentos.

---

## 🌲 Jerarquía Semántica

### `GET /api/v1/dictionary/categories`
Retorna el árbol completo de Campos Semánticos culturales (Naturaleza, Territorio, Familia, Arte, Medicina Ancestral).

### `GET /api/v1/dictionary/subcategories/:id`
Retorna los Subcampos y Microcampos asociados a una categoría semántica específica.
