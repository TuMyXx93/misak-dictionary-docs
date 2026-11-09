# Sistema Multimedia Escalonado y Experiencia Offline Rural 🔊

La revitalización de una lengua originaria de tradición oral como el **Namtrik** exige que cada término escrito pueda **escucharse en la voz auténtica de hablantes nativos del territorio** y contemplarse en su contexto visual real. El sistema multimedia de **`Wamtɵrmarɵpik — Diccionario Misak`** (`Spec 007`, `ADR-0005`) resuelve este desafío combinando rigor etnográfico, eficiencia en redes móviles rurales y seguridad binaria.

---

## 1. Propósitos Etnográficos de los Medios Culturales

Cada recurso audiovisual (`MedioCultural`) se asocia con precisión a un Sentido Léxico o a una Forma Namtrik específica bajo seis propósitos definidos:

1. **Pronunciación de Lema (`pronunciacion_lema`)**: Grabación clara de la forma léxica en Namtrik (incluyendo sus variantes `V. 1..3`).
2. **Oración de Contexto (`contexto_oracion`)**: Lectura hablada de la frase contextual en Namtrik que ejemplifica el uso real del término en la vida comunitaria.
3. **Diálogo — Pregunta / Saludo (`pregunta_dialogo`)**: Entonación nativa de la primera intervención en entradas dialógicas (*Kuel kuel wamap amɵnamelɵ*).
4. **Diálogo — Réplica / Respuesta (`respuesta_dialogo`)**: Entonación nativa de la respuesta comunitaria correspondiente.
5. **Ilustración Cultural (`ilustracion_cultural`)**: Representación gráfica de tejidos, utensilios, plantas medicinales o prácticas ancestrales.
6. **Fotografía de Territorio (`fotografia_territorio`)**: Registro visual de paisajes, especies originarias (*Kau ushamera*) y espacios de la casa y la huerta.

---

## 2. Reproducción Auditiva Accesible y Sin Cacofonías (`Single-Instance`)

En una página de microcampo que contiene decenas de términos con audio, reproducir varios archivos simultáneamente generaría confusión auditiva y consumo innecesario de datos móviles.

- **Orquestador Global de Instancia Única (`AudioPlayerContext`)**:
  - Gestiona un único canal de reproducción activo en toda la aplicación.
  - Cuando la persona usuaria pulsa el botón de pronunciación de un término, cualquier otro audio que estuviera sonando se detiene y libera automáticamente.
- **Controles Accesibles (`AudioPronunciationButton`)**:
  - Área táctil garantizada de al menos `48×48 px` para uso cómodo en teléfonos móviles.
  - Indicadores visuales y semánticos claros para los estados: *Inactivo*, *Cargando*, *Reproduciendo*, *Pausado* y *Error de red*.
  - Etiquetas `aria-label` bilingües descriptivas para lectores de pantalla.

---

## 3. Visor Etnográfico Accesible (`CulturalImageLightbox`)

Las ilustraciones y fotografías culturales se presentan mediante carga diferida optimizada (`LazyImage`) y cuentan con un visor modal de alta resolución:
- Cumple el patrón **WAI-ARIA Dialog** (`role="dialog"`, `aria-modal="true"`), atrapando el foco de teclado mientras está abierto y permitiendo el cierre inmediato con la tecla `Escape`.
- Muestra los **metadatos etnográficos y de autoría comunitaria**: nombre del hablante, autor o ilustrador, variante dialectal, descripción bilingüe (`Namtrik / Castellano`) y sello de licencia comunitaria del Pueblo Misak.

---

## 4. Streaming Parcial (`HTTP 206`) y Operación Offline en el Resguardo

Pensando en las escuelas rurales, veredas y zonas de montaña del Resguardo de Guambia donde la cobertura celular es intermitente:

1. **Streaming por Rangos de Bytes (`HTTP 206 Partial Content`)**:
   - El servidor multimedia entrega únicamente los fragmentos de bytes solicitados por el reproductor (`Range` / `Accept-Ranges`), permitiendo inicio instantáneo de la reproducción y avance/retroceso sin tiempos de espera ni *buffering* intermedio.
2. **Persistencia Automática Offline (PWA Workbox)**:
   - Una vez que un estudiante o docente escucha una pronunciación o visualiza una ilustración cultural, el Service Worker de la PWA almacena el recurso en la caché local del dispositivo (`misak-cultural-media-cache`), permitiendo volver a escucharlo en el aula o en el campo **sin conexión a internet**.
3. **Gobernanza y Validación Previa**:
   - Todo archivo cargado pasa por validación estricta de firmas binarias reales en el servidor y permanece en estado `borrador` hasta recibir la ratificación formal del revisor cultural (`cultural_reviewer`) antes de su exposición pública.
