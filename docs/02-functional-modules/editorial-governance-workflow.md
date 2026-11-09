# Gobierno Editorial, Flujo de Ratificación y Gestión Taxonómica 🏛️

El **Panel de Gobierno Editorial** (`Spec 006`, `Spec 008`, `Spec 012`, `ADR-0004`) dota al **Equipo Lingüístico Misak** y a las autoridades delegadas por el **Cabildo Indígena del Resguardo de Guambia** de una suite administrativa completa para gestionar el ciclo de vida del diccionario con autonomía técnica, seguridad institucional y trazabilidad histórica.

---

## 1. Separación Estricta de Funciones (Principio de Cuatro Ojos)

Para resguardar la pureza ortográfica, fonética y cultural del idioma Namtrik, la plataforma hace cumplir por arquitectura la separación entre **edición lexicográfica** y **ratificación cultural**:

```mermaid
stateDiagram-v2
    [*] --> Borrador: Creación por Editor (content_admin / admin)
    Borrador --> Borrador: Edición de formas, glosas, abreviaturas o medios
    Borrador --> Ratificado: Revisión y Ratificación Cultural (cultural_reviewer)\n[Autor != Último Editor]
    Ratificado --> Borrador: Cualquier modificación posterior sobre contenido cultural\n[Degradación automática para nueva revisión]
    Borrador --> Papelera: Envío a papelera (Soft Delete)
    Ratificado --> Papelera: Envío a papelera (Soft Delete)
    Papelera --> Borrador: Restauración íntegra
```

### Garantías del Flujo Editorial
1. **Prohibición de Auto-Ratificación**: Ningún editor puede aprobar ni ratificar un término cuyo último cambio haya sido realizado por él mismo. El sistema exige la intervención de un revisor cultural distinto (`cultural_reviewer`).
2. **Re-validación Automática ante Cambios**: Si un sentido que ya estaba `ratificado` recibe cualquier modificación en sus formas Namtrik, glosa, explicación, nombre científico o diálogo, su estado regresa automáticamente a `borrador` e incrementa su versión para que el comité lingüístico vuelva a auditarlo.
3. **Ratificación Masiva por Lote con Control de Concurrencia**: Los revisores culturales pueden auditar un microcampo completo mediante una lista de verificación de 4 dimensiones (ortografía `ɵ`, categorías gramaticales, glosas castellanas y nombres científicos). Si algún término cambió mientras el revisor leía la pantalla, el sistema detiene la aprobación en lote para evitar ratificar cambios no vistos.
4. **Modo Dual de Publicación (`PUBLIC_ONLY_RATIFIED`)**: La dirección del proyecto puede alternar en tiempo real entre mostrar únicamente los términos `ratificados` o permitir la visualización pública de términos en curaduría identificados con la insignia accesible **«En revisión»**.

---

## 2. Editor Multiforma de Sentidos Léxicos (`SentidoEditorPage`)

Reconstruido en la `Spec 012`, el editor editorial permite modelar toda la riqueza del corpus sin limitaciones técnicas:
- **Gestión Dinámica de Múltiples Formas (`1..N`)**: Adición, reordenamiento e identificación del lema principal y sus variantes (`V. 1`, `V. 2`, `V. 3`), homónimos, marcas de neologismo (`neol.`) y rasgos morfosintácticos.
- **Inserción Asistida del Grafema `ɵ`**: Controles dedicados y normalización automática para escribir en Namtrik con fluidez desde cualquier teclado físico o móvil.
- **Sección de Taxonomía Biológica**: Campo especializado para el registro y validación de nombres científicos (`nombreCientifico`) en entradas de botánica y zoología.
- **Modo Estándar y Modo Dialógico**: Soporte completo para entradas conversacionales de pregunta/saludo y respuesta con sus respectivas traducciones y audios.
- **Selector y Gestor In-Situ de Abreviaturas**: Vinculación directa con las 41 abreviaturas oficiales del diccionario.

---

## 3. Módulo de Gestión Taxonómica con Protección Patrimonial (`409 Conflict`)

El módulo `/admin/taxonomia` ofrece una vista interactiva del árbol de **Campos, Subcampos, Microcampos y Subniveles recursivos**:
- Permite crear nuevos nodos, editar sus nombres en Namtrik y Castellano, y reorganizar su orden de presentación a medida que el Equipo Lingüístico entrega nuevos avances (como la preparación de los Campos 5, 6 y 7).
- **Bloqueo Estricto contra Borrado Accidental**: Si un administrador intenta eliminar un Campo, Subcampo o Microcampo que contiene subniveles hijos o sentidos léxicos asociados, el sistema bloquea la operación (`HTTP 409 Conflict`) e informa con exactitud cuántas entidades dependen de ese nodo, impidiendo cualquier pérdida de patrimonio lingüístico.

---

## 4. Los 6 Roles Institucionales (RBAC) y Bitácora de Auditoría

| Rol Institucional | Responsabilidad Principal en el Ecosistema |
| :--- | :--- |
| **`super_admin`** | Custodia institucional suprema (Equipo Namtrik / Cabildo), configuración global de publicación y purga definitiva bajo salvaguardas. |
| **`admin`** | Administración operativa de cuentas de usuario, asignación de roles no-root, supervisión editorial y consulta de auditoría. |
| **`cultural_reviewer`** | **Autoridad Lingüística**: Evaluación, ratificación cultural y reversión de sentidos léxicos, nodos taxonómicos y recursos multimedia. |
| **`content_admin`** | Investigadores y lexicógrafos: creación y edición de sentidos, formas Namtrik, abreviaturas y asociación multimedia. |
| **`media_admin`** | Especialistas audiovisuales: carga, catalogación etnográfica y curaduría de grabaciones de pronunciación e ilustraciones. |
| **`analytics_viewer`** | Observadores institucionales: consulta en solo lectura de métricas de avance de ratificación, estado del corpus y bitácora. |

Toda acción de creación, edición, ratificación, reversión, cambio de rol o gestión de usuarios queda registrada de forma inmutable en la **Bitácora de Auditoría**, conservando el estado anterior y el nuevo estado para total transparencia comunitaria.
