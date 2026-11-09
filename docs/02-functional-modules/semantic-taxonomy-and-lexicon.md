# Taxonomía Semántica Recursiva y Modelo Léxico «Sentido + Formas» 🌿

A diferencia de los diccionarios alfabéticos convencionales, **`Wamtɵrmarɵpik — Diccionario Misak`** organiza el conocimiento siguiendo el orden natural y cosmogónico del territorio Misak, comenzando por el fuego del hogar (*Ya*) y abriéndose hacia la huerta cercana (*Ya tul*), la huerta de montaña (*Tra tul*) y los seres originarios del territorio (*Kau ushamera*).

---

## 1. Arquitectura de la Taxonomía Semántica (`v1` — 65 Nodos)

El árbol taxonómico oficial, elaborado y validado junto al **Equipo Lingüístico Misak**, se estructura en **cuatro niveles jerárquicos con soporte recursivo**:

```mermaid
graph TD
    Root["Cosmovisión Territorial Misak (7 Espacios en Portada)"] --> C1["C1 · Ya (La casa)"]
    Root --> C2["C2 · Ya tul (La huerta)"]
    Root --> C3["C3 · Tra tul (La huerta lejana)"]
    Root --> C4["C4 · Kau ushamera (Los animales originarios)"]
    Root -.-> C5_7["C5..C7 · Namui Nu Pirɵ · Namui Nu Isuik · Srɵ Wammera (En preparación)"]

    C1 --> S1["Subcampos (18 activos)\nEj. Nakchak (Cocina), Yaketa (Corredor)"]
    S1 --> M1["Microcampos (34 de 1.er nivel)\nEj. Nakkuk (Fogón), Pɵrtsi (El chumbe)"]
    M1 --> Sub["Subniveles Recursivos (9 activos)\nEj. Funciones fisiológicas, Emociones"]
```

### Distribución Oficial de Nodos Activos (`v1`)

| Campo Semántico Raíz | Nombre en Namtrik | Nombre en Castellano | Subcampos | Microcampos y Subniveles Destacados |
| :---: | :--- | :--- | :---: | :--- |
| **`C1`** | **Ya** | *La casa* | `6` subcampos (*Nakchak*, *Wallikatɵ*, *Yaketa*, *Yamenta*, *Ya chitɵtɵkaik kuik*, *Pek pek Misak*) | **37 microcampos** (incluye 21 microcampos en *Nakchak — Cocina* con 9 subniveles recursivos en *Namui asru mɵrɵraik — Acciones y estados humanos*, además de los tejidos en *Yaketa*: *Pasrɵntsik*, *Pɵrtsi*, *Upisha Isik Tamarɵp*, *Wasr srap*, *Kuari Marɵp*). |
| **`C2`** | **Ya tul** | *La huerta* | `5` subcampos (*Yatulyu ellmarik wammera*, *Partes de las plantas*, *Productos de pan coger*, *Mɵ tsilɵmera — Plantas medicinales*, *Ya ushamera — Animales domésticos*) | **2 microcampos** especializados en sonidos (*Ushamerai wam*) y acciones con animales domésticos (*Ushameran katɵrap*), más términos directos por subcampo. |
| **`C3`** | **Tra tul** | *La huerta lejana* | `1` subcampo (*Tusryu kuantrɵmera — Enfermedades de las plantas*) | Términos agrícolas de labranza de altura colgados tanto directamente del campo raíz `C3` como de su subcampo fitosanitario. |
| **`C4`** | **Kau ushamera** | *Los animales originarios* | `6` subcampos (*Illimera — Aves*, *Terrestres*, *Acuáticos*, *Anfibios*, *Pɵlɵmmera — Insectos*, *Kushimera — Vermes*) | **3 microcampos** de acciones y voces asociadas a aves, animales terrestres e insectos, más nomenclatura biológica (`nombreCientifico`) en cada subcampo. |

---

## 2. Modelo Léxico Canónico: «Sentido + Formas» (`1.351` Sentidos · `1.451` Formas)

El corpus real del Namtrik presenta una riqueza morfológica y dialectal que no cabe en una tabla plana `1 palabra = 1 traducción`. Por ello, la plataforma implementa el modelo **`Sentido + Formas`**:

### 2.1 Separación entre Concepto (`SentidoLexico`) y Realización (`FormaNamtrik`)
- **Un Sentido Léxico (`1.351` activos)** representa una unidad de significado única dentro de un contexto cultural, conteniendo:
  - **Glosa en castellano** y **explicación ampliada** opcional.
  - **Contexto de uso en lengua Namtrik** (oración o narrativa etnográfica).
  - **Nombre científico taxonómico** (`nombreCientifico`) cuando el término designa una especie botánica o zoológica (p. ej., *Gastropoda* ↔ *Milu kalik*).
  - **Estructura Dialógica** para saludos y fórmulas sociales (*Kuel kuel wamap amɵnamelɵ*), articulando el par **Pregunta / Saludo en Namtrik** y su **Réplica / Respuesta esperada**.
- **Múltiples Formas Namtrik (`1.451` activas)** se vinculan a ese mismo sentido con un orden explícito:
  - **Lema principal (`orden = 1`)** y sus **variantes fonéticas o dialectales (`V. 1`, `V. 2`, `V. 3`)**.
  - **Categoría gramatical** y **rasgos morfosintácticos** (`pl.`, `sing.`, `f.`, `m.`, `plac.`, `plaq.`, `plaqui.`, `plan.`).
  - **Marca de neologismo (`neol.`)** y **número de homónimo** (p. ej., *Sruutra 1*, *Sruutra 2*).

### 2.2 Ubicación Polimórfica Multinivel
En fidelidad al material lingüístico original, un sentido léxico no está forzado a pertenecer artificialmente a un microcampo hoja: puede habitar directamente en un **Campo** (`C3 Tra tul`), en un **Subcampo** (*Plantas medicinales*, *Animales acuáticos*), en un **Microcampo** (*El fogón*, *El chumbe*) o en un **Subnivel recursivo** (*Emociones y estados afectivos*). La interfaz pública renderiza de forma adaptativa tanto los términos directos del nivel actual como las tarjetas de navegación hacia sus subdivisiones hijas.
