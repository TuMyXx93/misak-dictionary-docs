# ADR-0010: Endurecimiento del Ecosistema DAM, Streaming RFC 9110 y Aislamiento de Cuotas 📝

- **Fecha**: 2026-04-12
- **Estado**: Aceptada
- **Hito Asociado**: `Spec 014` · Relacionada con [`ADR-0005`](ADR-0005-cultural-media-streaming-and-integrity.md), [`ADR-0009`](ADR-0009-rbac-hardening-and-editorial-state-machine.md)

---

## 📌 Contexto
La auditoría del ecosistema bidireccional de medios culturales (DAM) y los contratos HTTP entre PostgreSQL, Fastify 5, proxy inverso y React 19 detectó cuatro áreas críticas de mejora para redes rurales de conectividad limitada:
1. **Consistencia archivo-registro y vectores SVG**: La escritura en disco ocurría antes de persistir en PostgreSQL sin compensación explícita ante fallos, generando huérfanos, y se requería sanitización estricta de contenido activo en `image/svg+xml`.
2. **Brechas en semántica HTTP RFC 9110**: El streaming carecía de validación condicional `ETag` / `If-None-Match` (`304 Not Modified`) e `If-Range`, además de requerir `proxy_buffering off` y exposición CORS de `ETag` y `Retry-After`.
3. **Aislamiento de cuotas y consultas**: `PrismaPg` operaba sin topes explícitos de pool/timeout, faltaba caché compartida de ajustes en proceso, los conteos taxonómicos incluían registros con *soft-delete* y la papelera/auditoría requerían límites acotados.
4. **Accesibilidad WCAG 2.2 AA en UX móvil**: Faltaban regiones operables por teclado en tablas, `preload="none"` + relación de aspecto dinámica en video, `useDebounce` (`250 ms`), paginación bidireccional por cursor, retorno de foco al cerrar el cajón móvil y delegación limpia al elemento `<dialog>` nativo.

## 💡 Decisión
1. **Deduplicación CAS, Rollback de Huérfanos y Sanitización**: `UploadMediaUseCase` conserva deduplicación por SHA-256 y ejecuta `storageService.delete()` en `catch` ante fallos de base de datos; `sendMediaStream` fuerza `X-Content-Type-Options: nosniff` y CSP estricta sin scripts.
2. **Streaming Conforme a RFC 9110**: `GetMediaStreamUseCase` soporta `If-None-Match` (`304` sin leer bytes) e `If-Range` (entrega completa `200` si no coincide el `ETag`), evalúa permisos de borrador de forma perezosa únicamente cuando `estado === 'borrador'`, expone cabeceras RFC 9110 en CORS y desactiva *buffering* en proxy.
3. **Topes de Pool, Caché Compartida y Exclusión de Soft-Deletes**: `PrismaPg` fija topes de pool y timeout explícitos; `SystemSettingsService` consolida `sharedCache`; `authorizationMiddleware` unifica validación de cuenta activa y cambio de clave en una sola consulta; `ManageTaxonomiaUseCase` excluye `deleted_at IS NOT NULL`; y `PapeleraUseCase` acota listados con `take: 200`.
4. **Reproductor Singleton, `<dialog>` Nativo y WCAG 2.2 AA**: `CulturalVideoPlayer` usa `preload="none"`, exclusión mutua con audio (`misak:audio-play` / `misak:video-play`) y `aspectRatio` intrínseco; `AdminDialog` delega en `<dialog>` nativo con `overscroll-behavior: contain`; las tablas exponen `tabIndex={0}` y `role="region"`.

## ⚖️ Consecuencias
- **Positivas**: Cero archivos huérfanos en fallos transaccionales, reducción significativa de consumo de ancho de banda rural (`304`, `If-Range`, `preload="none"`), estabilidad predecible del pool PostgreSQL y conformidad WCAG 2.2 AA en controles y tablas.
- **Compromisos**: Las pruebas de interfaz para filtros con `useDebounce` requieren aserciones asíncronas (`waitFor`) y el callback de autorización de borradores se valida bajo demanda.
