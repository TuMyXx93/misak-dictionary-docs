# ADR-0005: Arquitectura de Medios Culturales, Validación Binaria y Streaming Parcial 📝

- **Estado**: Aceptada
- **Hito Asociado**: `Spec 007`

---

## 📌 Contexto
La incorporación de grabaciones fonéticas de hablantes nativos de Guambia e ilustraciones etnográficas plantea cuatro retos simultáneos: garantizar que ningún archivo no ratificado se publique prematuramente, permitir reproducción instantánea en zonas rurales con conectividad móvil limitada, prevenir la carga de archivos maliciosos con extensiones falsas y mantener liviano el paquete inicial de la PWA.

## 💡 Decisión
1. **Entidad `MedioCultural` con Ciclo de Ratificación**: Cada audio o imagen se vincula al sentido o variante correspondiente, almacena metadatos etnográficos (hablante/autor, variante dialectal, licencia comunitaria Misak) e inicia obligatoriamente en estado `borrador` hasta su ratificación cultural.
2. **Validación Binaria Estricta (*Magic Bytes*) y Almacenamiento Opaco**: El servidor verifica las firmas binarias reales de cada archivo antes de aceptarlo y lo almacena fuera del árbol público bajo identificadores UUIDv4 opacos.
3. **Streaming Parcial (`HTTP 206 Partial Content`)**: Los recursos de audio se sirven por rangos de bytes bajo demanda, permitiendo reproducción inmediata sin descargar archivos completos.
4. **Reproductor *Single-Instance* y Caché Offline**: El cliente web gestiona una única instancia de audio activa (evitando superposición de voces), un visor modal accesible WAI-ARIA y almacenamiento en caché local mediante Workbox para consulta sin internet.

## ⚖️ Consecuencias
- **Positivas**: Experiencia auditiva nativa fluida en conexiones rurales, soberanía sobre el almacenamiento multimedia y funcionamiento offline automático de los términos ya consultados.
