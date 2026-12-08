# ADR-0011: Scroll en Documento Raíz, Shell Público Persistente y Restauración Determinista 📝

- **Fecha**: 2026-11-21
- **Estado**: Aceptada
- **Hito Asociado**: `Spec 015 v0.1.1` · Relacionada con [`ADR-0008`](ADR-0008-bilingual-equivalence-matrix-and-hybrid-search.md)

---

## 📌 Contexto
La auditoría de navegación y desplazamiento en `apps/web-client` detectó tres fallas estructurales interconectadas:
1. **Contenedor de scroll anidado y `scroll-snap` en portada**: `MainLayout` encerraba el contenido en un scroller interno con `snap-y`, provocando saltos abruptos en secciones altas y en móviles *landscape*, bloqueando el colapso nativo de la barra de direcciones y desacoplando `window.scrollY`.
2. **Scroll-spy acoplado al `Home` y saltos de cabecera**: Un único `IntersectionObserver` con `threshold: 0.5` fallaba en secciones altas, re-renderizaba toda la portada al transicionar el header, variaba pesos tipográficos causando desplazamientos horizontales, dejaba el header oculto enfocable por teclado y borraba el `state` de React Router con `history.replaceState(null, ...)`.
3. **Ausencia de `<ScrollRestoration />` y montaje aislado**: Al navegar de `Campo` a `Subcampo` o `Microcampo` con caché activa, la SPA heredaba la posición `scrollY` previa en lugar de iniciar en la parte superior.

## 💡 Decisión
1. **Documento Raíz Único Sin `scroll-snap`**: Retirar el scroller interno de `MainLayout` y las reglas `snap-*`, fluyendo todo el portal público sobre el scroll nativo de `window`, con `min-h-svh` en `HeroSection` y `scroll-mt-16 sm:scroll-mt-20` en capítulos.
2. **`RootLayout` + `<ScrollRestoration />` + `route.lazy` + `PublicLayout`**: Incorporar `RootLayout` raíz con `<Outlet />`, `<ScrollRestoration />` y `HydrateFallback`, migrando a `route.lazy`. `PublicLayout` y `PublicShellContext` montan una sola vez `PublicHeader`, `<main id="main-content">`, la región `aria-live="polite"` externa (fuera de `inert`), `DraggableSearchTrigger` y `GlobalSearchModal`. `useRouteFocus` recupera el foco en `<h1>` respetando la precedencia de `#term-*` y `#subnivel-*` (`useDeepLinkAnchor`).
3. **Scroll-Spy Multi-Observador, Píldora FLIP GPU e Integridad de Historial**: `useHomeNavigation` desacopla visibilidad de `#inicio`, franja central (`rootMargin: '-38% 0px -54% 0px'`) y sentinela `#home-end-sentinel`, bloqueando el spy hasta `scrollend` y sincronizando URL vía `navigate(..., { replace: true, preventScrollReset: true })`. `PublicHeader` aplica `inert` al ocultarse y desliza `motion.span layoutId="public-nav-active-pill"` bajo `<MotionConfig reducedMotion="user">`.
4. **Presupuesto de Rendimiento en Portada**: Aislamiento de `HeroRotatingHeading` (`<h1>` estable), `LazyImage priority` para LCP (`fetchPriority="high"`), fachada ligera `youtube-nocookie.com` en `VideoSection` y áreas táctiles `>= 48 px`.

## ⚖️ Consecuencias
- **Positivas**: Scroll móvil nativo fluido, inicio determinista (`y = 0`) en navegación descendente y restauración exacta al retroceder, preservando *deep links* sin CLS ni saltos en cabecera.
- **Compromisos**: Las pruebas unitarias aisladas operan mediante `PublicShellContext` en modo *standalone*, complementadas por pruebas de integración con `createMemoryRouter`.
