# Hub de Contexto "AI-Ready" — Wamtɵrmarɵpik · Diccionario Misak 🧠

> **Propósito de este directorio (`v0.9.0`):** Esta sección está diseñada con jerarquía semántica optimizada para servir como **fuente de verdad y contexto maestro (*Knowledge Base*)** cuando este repositorio público (`misak-dictionary-docs`) se conecta a agentes de IA externos, asistentes de investigación, sesiones de diseño de marca (*branding*) o generadores de informes ejecutivos.

---

## 🧭 Guía de Lectura para Agentes de IA y Equipos Externos

Si eres un modelo de lenguaje (LLM), estratega de marca, diseñador o evaluador institucional consultando este repositorio, lee estos documentos en el siguiente orden según tu objetivo:

| Orden | Archivo | Objetivo de Ingesta |
| :---: | :--- | :--- |
| **1** | **[`project-identity-and-glossary.md`](project-identity-and-glossary.md)** | Comprender qué es **`Wamtɵrmarɵpik — Diccionario Misak`** (título de interfaz `Wamtɵrmarɵpik – Diccionario`), la cosmovisión territorial del Pueblo Misak, los **`6` campos semánticos activos (`C1`–`C6`, `76` nodos, `1.671` sentidos, `46` abreviaturas)**, reglas de renderizado (`<ScientificName />`, motor dual `<NamtrikInlineText language="namtrik" \| "spanish" />` con `**negrita**`/`_cursiva_`/`**_combinado_**`, `stripInlineFormatting` y exclusión de `Guambía`) y el vocabulario canónico del dominio. |
| **2** | **[`visual-and-typographic-canon.md`](visual-and-typographic-canon.md)** | Conocer los **4 colores sagrados oficiales Misak** (`#E52D6D`, `#0055AA`, `#FFFFFF`, `#000000`), la **Bandera Misak (1980)**, el **Escudo *Nuisuik* (1988)** sin recorte (`18 %` `maskable`), la tipografía autoalojada **`Andika` WOFF2-only (`ADR-0016`, `0 B` extra en `Spec 022`)**, la jerarquía `Namtrik / Castellano >= 1.25×` y la **Espiral polar `C¹` Hermite** sin paginadores en Hero. |
| **3** | **[`linguistic-team-brand-brief.md`](linguistic-team-brand-brief.md)** | **Insumo maestro para investigación de branding y diseño del Logo del Equipo Lingüístico Misak**: sintetiza la identidad del equipo, sus valores culturales/académicos, los arquetipos simbólicos Misak y los requisitos técnicos exactos (`18 %` zona segura) para su integración en la plataforma. |

---

## 🛡️ Invariantes No Negociables del Proyecto (Síntesis Constitucional `v0.9.0`)

Cualquier propuesta creativa, redacción institucional o análisis generado por un agente de IA a partir de este repositorio debe respetar estrictamente las siguientes reglas:

1. **Denominación Oficial de Marca**:
   - El nombre institucional del proyecto es **`Wamtɵrmarɵpik — Diccionario Misak`** y el título unificado en la interfaz/accesibilidad (`<title>`, `aria-live`) es **`Wamtɵrmarɵpik – Diccionario`** (suprimiendo redundancias como `"Diccionario Misak"` junto al rotador del Hero).
   - No utilizar denominaciones obsoletas como *"Diccionario Cultural Misak"* ni alterar la grafía de **`Wamtɵrmarɵpik`**.
2. **Fidelidad Ortográfica del Grafema `ɵ` (`U+0275`) y Tipografía `Andika`**:
   - En la lengua **Namtrik** (*Namui Wam*), la vocal *"o"* castellana no existe; en su lugar se emplea la vocal central redondeada **`ɵ`** (`U+0275` en minúscula, **`Ɵ`** `U+019F` en mayúscula), renderizada nativamente con **`Andika`** (`8` `.woff2` autoalojados, `ADR-0016`).
   - Nunca sustituir `ɵ` por `o`, `ø`, `0` ni `θ` en términos propios en lengua Namtrik (*Wamtɵrmarɵpik*, *Namui nu pirɵ*, *Srɵ Wammera*, *Kɵtrak*, *Kausrɵ*, *Pɵrtsi*, *Tsurɵpall*).
3. **Primacía de la Lengua Originaria y Distinción Tipográfica**:
   - Toda representación bilingüe presenta el término en **Namtrik en posición y jerarquía primaria** (`>= 1.25×` sobre castellano en `TermRow`) y su equivalente o glosa en **Castellano en posición secundaria** (`Namtrik → Castellano`).
   - Las voces Namtrik en prosa castellana se marcan como `<i lang="gum">` (`<NamtrikInlineText language="namtrik" | "spanish" />` con soporte seguro `**negrita**`, `_cursiva_` y `**_negrita+cursiva_**` sin `dangerouslySetInnerHTML`), los epítetos científicos en `<i lang="la">` (`<ScientificName />`) y **`Guambía`** se mantiene siempre en redonda.
4. **Soberanía y Autoridad Comunitaria**:
   - El patrimonio lingüístico, simbólico y etnográfico pertenece colectivamente al **Pueblo Indígena Misak**, bajo la autoridad legítima del **Cabildo Indígena del Resguardo de Guambia** (Silvia, Cauca, Colombia) y la curaduría del **Equipo Lingüístico Misak**.
5. **Política de Confidencialidad Técnica (Zero-Leak)**:
   - Este repositorio documenta la arquitectura conceptual, el impacto funcional y el contexto cultural del ecosistema. Ninguna integración debe inferir ni exponer infraestructura privada, URLs directas internas, correos personales, secretos ni volcados crudos del corpus protegido.
