# ADR-0008: Matriz de Equivalencias Bilingüe, Búsqueda Híbrida RRF y Soberanía de Datos Indígenas 📝

- **Estado**: Aceptada
- **Hitos Asociados**: `Spec 009`, `Spec 012 v0.1.0 – v0.3.0`

---

## 📌 Contexto
El perfeccionamiento del motor de búsqueda y descubrimiento de **`Wamtɵrmarɵpik — Diccionario Misak`** enfrentó tres retos fundamentales:
1. **Simetría Semántica `Namtrik ↔ Castellano`**: Muchas glosas del corpus están redactadas como locuciones descriptivas (ej. *"Representación de la estrella"* para *Kɵnchapik* o *"Nuestro mundo"* para *Kɵrɵishik*). Un buscador meramente literal no conectaba consultas cotidianas en español (*"estrella"*, *"mundo"*) ni agrupaba familias morfológicas en Namtrik (como la matriz del maíz: *Pura*, *Puratɵ*, *Pura pishintɵ*).
2. **Soberanía de Datos Indígenas frente a APIs Externas de IA**: Utilizar servicios comerciales en la nube para generar *embeddings* vectoriales implicaría transmitir el patrimonio lingüístico del Pueblo Misak a servidores de terceros, vulnerando la Constitución del proyecto y los **Principios CARE**.
3. **Experiencia de Navegación Multinivel en Móvil y Escritorio**: Las personas usuarias necesitaban buscar desde un solo carácter (`>= 1`, incluyendo `"ú"` → *Ú — Flor*), distinguir visualmente entre categorías taxonómicas (`Nivel 1..4`) y términos (`Nivel 5`), contar con el catálogo oficial de **41 abreviaturas gramaticales** y aterrizar exactamente en el término seleccionado sin saltos visuales (*Anti-CLS Deep Linking*).

## 💡 Decisión
1. **Matriz Relacional de Equivalencias Bilingües (`1.633` relaciones indexadas)**: Construir una matriz determinista y curada que indexa glosas directas, sub-acepciones, núcleos nominales, raíces morfológicas Namtrik y afinidades culturales.
2. **Búsqueda Híbrida Multinivel con Fusión RRF (*Reciprocal Rank Fusion*) y Soberanía CARE**: Combinar coincidencia léxica normalizada (`ɵ` ↔ `o` e insensible a tildes), matriz de equivalencias, similitud por trigramas, texto completo y arquitectura vectorial local (`pgvector` de 384 dimensiones gobernada por un puerto local que garantiza **cero llamadas a APIs externas**).
3. **UX de Búsqueda Global `<dialog>`, Lupa Persistente (`FabAnchor`) y Deep Linking Anti-CLS**: Implementar el buscador global con soporte *Keyboard Geek*, adaptación a teclado virtual móvil, botón flotante arrastrable con persistencia proporcional de coordenadas y anclaje profundo estabilizado (`#term-{id}`, `#subnivel-{slug}`).
4. **Catálogo Dinámico de 41 Abreviaturas y Protección Taxonómica (`409 Conflict`)**: Incorporar las 41 abreviaturas gramaticales oficiales del Equipo Lingüístico con insignias interactivas accesibles y bloquear el borrado de abreviaturas o nodos taxonómicos que posean elementos dependientes.

## ⚖️ Consecuencias
- **Positivas**: Descubrimiento instantáneo y simétrico en ambos idiomas, respeto absoluto a la soberanía de datos del Pueblo Misak y experiencia móvil/escritorio de nivel mundial.
