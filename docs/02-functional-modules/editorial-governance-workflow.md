# Gobierno Editorial, Micro-Barra Inline, Acceso Público y Flujo de Ratificación 🏛️

El **Panel de Gobierno Editorial** (`Spec 006`, `Spec 008`, `Spec 012`–`014`, `Spec 017`, `Spec 020`, `v0.7.1`, `Spec 022`, `Spec 023`) dota al **Equipo Lingüístico Misak** y a las autoridades del **Cabildo Indígena del Resguardo de Guambia** de una suite administrativa aislada en `4` chunks independientes (`admin`, `admin-editorial`, `admin-home`, `admin-media-governance`) con temas **Claro**, **Oscuro** y **Sistema** validados bajo **WCAG 2.2 AA**.

| Acceso Seguro al Panel (`/admin/login`) | Tablero Editorial — Tema Claro | Tablero Editorial — Tema Oscuro |
| :---: | :---: | :---: |
| ![Pantalla de acceso al panel editorial de Wamtɵrmarɵpik][shot-login] | ![Tablero administrativo de Wamtɵrmarɵpik en tema Claro WCAG 2.2 AA][shot-dashboard-light] | ![Tablero administrativo de Wamtɵrmarɵpik en tema Oscuro WCAG 2.2 AA][shot-dashboard-dark] |

---

## 1. Separación Estricta de Funciones y Concurrencia Optimista (`409`)

```mermaid
stateDiagram-v2
    [*] --> Borrador: Creación por Editor (content_admin / admin)
    Borrador --> Borrador: Edición de formas, glosas, abreviaturas o medios
    Borrador --> Ratificado: Ratificación Cultural (cultural_reviewer, autor != último editor)
    Ratificado --> Borrador: Edición posterior sobre contenido (degrada a revisión)
    Borrador --> Papelera: Envío a papelera (Soft Delete)
    Ratificado --> Papelera: Envío a papelera (Soft Delete)
    Papelera --> Borrador: Restauración íntegra
```

### Garantías del Flujo Editorial (`Spec 013`, `ADR-0009`)
1. **Prohibición de Auto-Ratificación y Versión Real**: Ningún editor puede ratificar un registro cuyo último cambio haya sido suyo (`409 SELF_RATIFICATION_FORBIDDEN`). La ratificación individual y por lote (`snapshot`) propaga siempre `version: number`, desambiguando `VERSION_CONFLICT`, `ALREADY_RATIFIED`, `INVALID_EDITORIAL_STATE` y `BATCH_RATIFICATION_CONFLICT`.
2. **Fuente Única RBAC (`ADMIN_ROUTE_POLICIES`)**: El router, la barra lateral y `canAccessAdminPath` consumen un contrato único, evitando falsas pantallas de «Sin permiso» post-login y bloqueando de inmediato cuentas suspendidas (`403 AUTH_ACCOUNT_SUSPENDED`).
3. **Resiliencia de Sesión en Redes Inestables (`Spec 020`, `ADR-0015`)**: `SessionRepository.rotateSession()` opera atómicamente con **CAS** dentro de `$transaction` + `RefreshGraceStore` (`15 s`), coordinado en el navegador mediante `navigator.locks` + `BroadcastChannel`, refresh proactivo cada `12 min` y banner no destructivo que conserva formularios abiertos ante errores transitorios `502`/`503`/`504`.

---

## 2. Micro-Barra Editorial Accesible (`/admin`) y Editor Multiforma (`Spec 022`)

- **Micro-Barra `CampoNamtrik` (`inlineFormatEditor.ts`, `Spec 022`)**:
  - Integrada en `SentidoEditorPage`, `TaxonomiaAdminPage`, `AdminMediaUploadModal` y `AdminMediaEditModal` con modos `formatting="none" | "italic" | "full"` (`0` dependencias WYSIWYG externas).
  - Implementa `role="toolbar"` con `flex-wrap`, tap targets **`>= 44 px`**, `preventDefault` para preservar el foco táctil en móvil, atajos **`Ctrl/Cmd + B`** (`**negrita**`) y **`Ctrl/Cmd + I`** (`_cursiva_`), inserción centrada cuando no hay selección y vista previa en tiempo real en región **`aria-live`**.
- **Editor Multiforma (`SentidoEditorPage`)**: gestión in-place de múltiples formas (`1..N`, `V. 1..3`), homónimos, neologismos, taxonomía biológica (`nombreCientifico`), modo dialógico, inserción asistida de `ɵ` y gestor in-situ de las **`46` abreviaturas oficiales**.

---

## 3. Portada Administrable (`/admin/portada`), Cuarentena y Control de Acceso

- **Consola `/admin/portada` (`Spec 017`, `ADR-0012`)**: `HeroSlidesManager` (filtro *"Desde Taxonomía"*, badges de origen, puntos focales escritorio/móvil, *scrim*, vigencia y unicidad `uq_hero_slides_medio_active`), `HomeSlotsManager`, `HeroConfigForm` (`HOME_HERO_CONFIG` con OCC `version`), curación bidireccional `TaxonomyMediaSection` (*"Mostrar en Hero"* / *"Quitar del Hero"*) y cola de **Slides del Hero** en `/admin/revision`.
- **Cuarentena Multimedia y Alertas ClamAV (`Spec 023`)**: Todo recurso recién subido nace en `borrador` (`404` público) hasta su ratificación en `/admin`. Cuando el escaneo asíncrono diario en CI detecta una amenaza y la mueve a `quarantine/<TS>/` (sin escribir en PostgreSQL/Neon), el equipo editorial gestiona el rechazo o retiro definitivo desde `/admin` dejando traza en `AuditLog`.
- **Control de Acceso Público (`PUBLIC_ACCESS_ENABLED`, `v0.7.1`)**: Interruptor desde `/admin/ajustes` (`SystemSettingsService` + auditoría `settings:manage`); cuando está desactivado, `publicAccessGuard` responde **`503 PUBLIC_ACCESS_RESTRICTED`** (`Cache-Control: no-store`, `Retry-After: 3600`, pantalla `PublicRestrictedScreen` WCAG 2.2 AA) y habilita vista previa editorial sin caché (`X-Misak-Preview: 1`, `private, no-store`).

---

## 4. Árbol Taxonómico, Papelera y 6 Roles RBAC

- **Árbol Taxonómico (`/admin/taxonomia`) y Papelera (`/admin/papelera`)**: protección `HTTP 409 Conflict` frente a borrado de nodos con dependencias; papelera recuperable (habilitada para `media_admin` acotada a `nivel === 'medio'`) con limpieza de objetos en almacenamiento al purgar (`super_admin`) y bitácora `AuditLog` inmutable.

| Rol Institucional | Responsabilidad Principal en el Ecosistema |
| :--- | :--- |
| **`super_admin`** | Custodia institucional suprema, ajustes globales y purga definitiva bajo código de seguridad. |
| **`admin`** | Administración de cuentas de usuario, asignación de roles no-root, ajustes (`settings:manage`) y auditoría. |
| **`cultural_reviewer`** | **Autoridad Lingüística**: ratificación y reversión cultural (`taxonomy:ratify` / `taxonomy:revert`) de sentidos, nodos, medios y Hero slides. |
| **`content_admin`** | Investigadores y lexicógrafos: creación y edición de sentidos, formas Namtrik, abreviaturas y vinculación multimedia. |
| **`media_admin`** | Especialistas audiovisuales: carga `sharp` WebP, metadatos etnográficos, portada/galería y papelera de medios (`media:delete`). |
| **`analytics_viewer`** | Observadores institucionales: consulta en solo lectura de progreso, diccionario, medios y bitácora. |

---

[shot-login]: https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/12.login.webp?v=0.9.0
[shot-dashboard-light]: https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/13.dashboard-light.webp?v=0.9.0
[shot-dashboard-dark]: https://pub-f4bbdbcc77a049858b71eaebcbec7e58.r2.dev/screenshots/14.dashboard-dark.webp?v=0.9.0
