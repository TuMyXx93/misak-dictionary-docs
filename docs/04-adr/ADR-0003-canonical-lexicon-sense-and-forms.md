# ADR-0003: Modelo Léxico Canónico «Sentido + Formas» y Ubicación Multinivel 📝

- **Estado**: Aceptada
- **Hitos Asociados**: `Spec 004`, `Spec 005`

---

## 📌 Contexto
Al contrastar el prototipo inicial del diccionario (que asumía una relación plana `1 palabra = 1 traducción` vinculada únicamente a microcampos finales) con el corpus real entregado por el **Equipo Lingüístico Misak** (`1.351` entradas activas a través de los Campos 1 a 4), se identificaron cuatro realidades lingüísticas fundamentales:
1. Un mismo concepto o sentido semántico agrupa múltiples formas en lengua Namtrik (`1..N` variantes `V. 1..3`, homónimos, neologismos y rasgos morfosintácticos).
2. Las entradas de flora y fauna requieren distinguir el **nombre científico biológico** de la glosa en castellano.
3. Los saludos e interacciones sociales requieren una **estructura dialógica** (par pregunta/saludo y réplica/respuesta).
4. Los términos pueden ubicarse directamente en un **Campo Semántico**, en un **Subcampo**, en un **Microcampo** o en un **Subnivel recursivo**.

## 💡 Decisión
Adoptar el modelo de dominio canónico **«Sentido + Formas»**:
1. **`SentidoLexico` (`1.351` activos)**: Entidad raíz que representa la unidad conceptual única (estándar o dialógica), su glosa castellana, explicación, contexto en Namtrik y nombre científico opcional.
2. **`FormaNamtrik` (`1.451` activas)**: Entidad hija (`1:N`) que modela cada realización formal en Namtrik (lema principal y variantes ordenadas, categoría gramatical y marca de neologismo) sin duplicar la definición semántica.
3. **`SentidoUbicacion`**: Asignación polimórfica que vincula cada sentido a su contenedor exacto en cualquier nivel del árbol taxonómico (`65` nodos recursivos).

## ⚖️ Consecuencias
- **Positivas**: Fidelidad del 100% al trabajo lexicográfico del Equipo Lingüístico Misak para los Campos `C1..C4` actuales y preparación estructural completa para los Campos `C5..C7`.
