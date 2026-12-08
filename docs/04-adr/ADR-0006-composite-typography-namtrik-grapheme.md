# ADR-0006: Pila Tipográfica Compuesta y Armonización Métrica del Grafema Namtrik `ɵ` (`U+0275`) 📝

- **Estado**: **Sustituida por [`ADR-0016`](ADR-0016-andika-typography-and-misak-cosmovision-spiral.md)** *(aceptada originalmente en `Spec 010`)*
- **Hito Asociado**: `Spec 010` → sustituida en `Spec 021` (`v0.8.0`)

> [!NOTE]
> Este registro se conserva como referencia histórica de la primera solución tipográfica implementada para el grafema `ɵ`. En `v0.8.0` (`Spec 021`), la pila compuesta `Spline Sans` + `local('Noto Sans')` fue reemplazada por **`Andika` autoalojada WOFF2-only** con cobertura nativa para `ɵ` y `Ɵ` según lo documentado en **[`ADR-0016`](ADR-0016-andika-typography-and-misak-cosmovision-spiral.md)**.

---

## 📌 Contexto
La lengua **Namtrik** utiliza como carácter identitario central la vocal **`ɵ`** (`U+0275`, bloque *IPA Extensions*) y su mayúscula **`Ɵ`** (`U+019F`, bloque *Latin Extended-B*), presentes en el nombre oficial de la plataforma: **`Wamtɵrmarɵpik`**.

La fuente display seleccionada inicialmente para titulares (`Spline Sans`) carecía nativamente de los glifos `U+0275` y `U+019F`. En navegadores estándar, esto provocaba que solo la letra `ɵ` cayera a la fuente predeterminada del sistema operativo, generando asimetrías en altura-x y grosor de trazo.

## 💡 Decisión Histórica
1. **Pila Tipográfica Compuesta con `@font-face` y `unicode-range`**: Declarar reglas compuestas (`MisakNamtrikHarmony`) restringidas a `U+019F, U+0259, U+0268, U+0275, U+028A` delegadas a `Noto Sans` con `size-adjust: 96%` y `font-synthesis: none`.
2. **Componente Canónico de Marca `<MisakWordmark />`**: Centralizar la representación de **`Wamtɵrmarɵpik`** y el normalizador ortográfico hacia `ɵ` (`U+0275`) y `Ɵ` (`U+019F`).
3. **Jerarquía Cromática Semántica (`Opción A′`)**: Estandarizar los encabezados estructurales estáticos (`h1`, `h2`, `h3`) en **Blanco Puro (`#FFFFFF`, contraste `21:1` WCAG 2.2 AAA)**, reservando `#E52D6D` para elementos interactivos *(vigente en `v0.8.0`)*.

## ⚖️ Consecuencias
- Resolvió el salto visual inicial hasta `Spec 021`, momento en que `Andika` WOFF2-only (`ADR-0016`) eliminó las heurísticas métricas y dependencias externas tipográficas para el alfabeto Namtrik.
