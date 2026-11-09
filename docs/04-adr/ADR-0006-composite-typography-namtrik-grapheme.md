# ADR-0006: Pila Tipográfica Compuesta y Armonización Métrica del Grafema Namtrik `ɵ` (`U+0275`) 📝

- **Estado**: Aceptada
- **Hito Asociado**: `Spec 010`

---

## 📌 Contexto
La lengua **Namtrik** utiliza como carácter identitario central la vocal **`ɵ`** (`U+0275`, bloque *IPA Extensions*) y su mayúscula **`Ɵ`** (`U+019F`, bloque *Latin Extended-B*), presentes en el propio nombre oficial de la plataforma: **`Wamtɵrmarɵpik`**.

La fuente display geométrica seleccionada para titulares (`Spline Sans`) carece nativamente de los glifos `U+0275` y `U+019F`. En navegadores estándar, esto provocaba que solo la letra `ɵ` cayera a la fuente predeterminada del sistema operativo (`Segoe UI`, `Arial`, `DejaVu Sans`), generando una discrepancia visual evidente en altura de `x`, grosor de trazo y proporción dentro de una misma palabra.

## 💡 Decisión
1. **Pila Tipográfica Compuesta con `@font-face` y `unicode-range`**: Declarar reglas tipográficas compuestas para la familia `'Spline Sans'` restringidas al rango Unicode de los grafemas extendidos del Namtrik (`U+019F, U+0259, U+0268, U+0275, U+028A`), delegando su renderizado a **`Noto Sans`** con un factor de armonización métrica **`size-adjust: 96%`** y `font-synthesis: none`.
2. **Componente Canónico de Marca `<MisakWordmark />`**: Centralizar la representación de **`Wamtɵrmarɵpik`** y el normalizador ortográfico que convierte automáticamente cualquier variante de teclado (`ø`, `Ø`, `∅`, `θ`, `ə`, `ө`) hacia `ɵ` (`U+0275`) y `Ɵ` (`U+019F`).
3. **Jerarquía Cromática Semántica (`Opción A′`)**: Estandarizar todos los encabezados estructurales estáticos (`h1`, `h2`, `h3`) en **Blanco Puro (`#FFFFFF`, contraste `21:1` WCAG 2.2 AAA)**, reservando el Magenta Misak (`#E52D6D`) para la señalización de elementos interactivos.

## ⚖️ Consecuencias
- **Positivas**: Identidad tipográfica impecable y uniforme de `Wamtɵrmarɵpik` y del alfabeto Namtrik en cualquier pantalla o sistema operativo, acompañada de contraste de lectura AAA.
