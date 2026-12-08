# ADR-0016: Tipografía `Andika` Autoalojada WOFF2-Only y Geometría Paramétrica de la Espiral Cosmovisión Misak 📝

- **Fecha**: 2026-12-06 *(actualizada 2026-12-07)*
- **Estado**: Aceptada *(Sustituye a [`ADR-0006`](ADR-0006-composite-typography-namtrik-grapheme.md))*
- **Hito Asociado**: `Spec 021` · Relacionada con [`ADR-0011`](ADR-0011-root-document-scroll-and-deterministic-restoration.md), [`ADR-0014`](ADR-0014-nondestructive-lexicon-ingestion-stable-codes-and-dynamic-slots.md)

---

## 📌 Contexto
1. El [`ADR-0006`](ADR-0006-composite-typography-namtrik-grapheme.md) compensaba la falta de `ɵ` (`U+0275`) y `Ɵ` (`U+019F`) en `Spline Sans` mediante una regla `@font-face` compuesta (`local('Noto Sans')`, `size-adjust: 96%`) con descarga externa.
2. `@fontsource/andika` (SIL International, `OFL-1.1`) ofrece diseño optimizado para alfabetización y lenguas originarias con soporte nativo para `ɵ`, `Ɵ`, vocales acentuadas y `ñ`/`Ñ`, compatible 100 % offline con PWA y CSP `font-src 'self'`, aunque importar sus CSS genéricos arrastraría subconjuntos ajenos y `.woff` pesados (`> 1.5 MB`).
3. En la portada (`/`), la constelación flotante previa ejecutaba animaciones continuas (`misakNodeDrift`) sobre nodos con doble lectura visible, apartándose de la geometría horaria de crecimiento de la cosmovisión Misak y exigiendo unificar título, controles del Hero y renderizado lingüístico.

## 💡 Decisión
1. **Autoalojamiento Estricto WOFF2-Only de `Andika` (`latin` + `latin-ext`)**:
   - Declarar `8` reglas `@font-face` explícitas importando únicamente `@fontsource/andika/files/andika-{latin,latin-ext}-{400,700}-{normal,italic}.woff2` (`408.08 KiB` totales en precache PWA, `~73 %` de ahorro frente a CSS completo y `0` archivos `.woff`), retirando `Spline Sans` y la regla `MisakNamtrikHarmony`.
   - Conservar `Noto Sans` para prosa castellana, abreviaturas en cursiva accesible y epítetos latinos; definir `.font-namtrik` con `font-synthesis: none` y promover jerarquía visual móvil `Namtrik > Castellano`.
2. **Espiral de Cosmovisión Misak (Interpolación Polar `C¹` Hermite) y Hero Limpio**:
   - `misakSpiralLayout.ts` ubica los campos en sentido horario desde el centro hacia afuera (`Ya → Ya tul → Tra tul → Kau ushamera → Tusrmera → Namui nu pirɵ`, extensible a `N > 6`) mediante interpolación polar `C¹` monótona (Hermite / Fritsch-Carlson sobre `ρ(θ)`, muestreo `~3.5°`, **`0.0 px` de desvío nodal**, `rx <= 1.55 · ry`) sobre un único `<svg aria-hidden="true">`, sin animaciones perpetuas GPU.
   - Los nodos muestran ícono + etiqueta Namtrik (`lang="gum"`) en escritorio y móvil vertical, degradando a `icon-only` (`>= 48×48 px`) únicamente en *landscape* bajo.
   - Unificación de `<title>` y `aria-live` a `Wamtɵrmarɵpik – Diccionario`, retiro de `"Misak"` redundante en el rotador del Hero, retiro de puntos paginadores conservando `3` controles + anuncio SR, y regeneración íntegra del Escudo oficial sin recorte (`18 %` zona segura `maskable`, retirando `icon.svg`).
3. **Renderizado Científico Directo (`<ScientificName />`) y Tokenizador `<NamtrikInlineText />`**:
   - `<ScientificName />` envuelve directamente `value.trim()` en `<i lang="la" className="italic">` sin listas cerradas.
   - `namtrikInlineTokenizer.ts` (`0` `dangerouslySetInnerHTML`) diferencia `<i lang="gum">` (grafemas `[ɵƟ]`, glosario puente `C1`–`C6` y marcado editorial `_texto_` cultural) frente a `<i className="italic">` neutro (p. ej. `_Verbena officinalis_`), excluyendo explícitamente **`Guambía`** en redonda y preparando el camino para preservar `<r><rPr><i/></rPr>` como `_texto_` desde `ooxmlWorkbookReader.ts` y `/admin` en `C7`+.

## ⚖️ Consecuencias
- **Positivas**: Cero *per-character fallback* en `ɵ`/`Ɵ`, cumplimiento estricto CSP `font-src 'self'` offline, reducción de carga GPU en portada, `0.0 px` de desvío en la espiral multi-viewport (`10/10`) y precisión lingüística en cursivas y taxonomía biológica.
- **Compromisos**: Nuevos pesos tipográficos en `Andika` deben declararse explícitamente en reglas `.woff2` dedicadas; la etiqueta solo Namtrik en los nodos de portada mantiene `aria-label` bilingüe completo y doble lectura visible en `/campos` y fichas.
