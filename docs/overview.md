# Visión General del Proyecto — Diccionario Misak 🌄

## Resumen Ejecutivo

El **Diccionario Cultural Misak** es una plataforma tecnológica de vanguardia diseñada para la salvaguarda, enseñanza y consulta del idioma **Namtrik** (*Namuiwam*), hablado por el Pueblo Indígena Misak en el sudoeste de Colombia.

Integrando una arquitectura empresarial de software (*Clean Architecture*, React 19, Fastify 5, PostgreSQL 18) con principios de gobernanza comunitaria, el proyecto transforma la noción tradicional de un diccionario impreso en una experiencia digital interactiva, bilingüe e inmersiva.

---

## 🎯 Objetivos Estratégicos

### 1. Preservación Cultural Digital
- Registrar y sistematizar el léxico Namtrik con su respectiva traducción al Español.
- Preservar la pronunciación fonética mediante grabaciones de audio nativo.
- Documentar el contexto sociocultural y la taxonomía del pensamiento ancestral Misak.

### 2. Innovación Tecnológica y Accesibilidad
- Ofrecer una Progressive Web App (PWA) de alto rendimiento funcional en zonas rurales con conectividad limitada.
- Proporcionar tiempos de carga inferiores a 1 segundo (bundle ultra-optimizado de 66 KB gzipped).
- Garantizar una experiencia responsiva tanto en ordenadores como en dispositivos móviles.

### 3. Gobernanza Comunitaria
- Integrar a las autoridades del **Cabildo Indígena del Resguardo de Guambía** en el flujo de validación de contenidos.
- Establecer roles de usuario y permisos específicos para la edición, revisión y publicación léxica.

---

## 🏛️ Contexto Territorial y Jerarquía Semántica

A diferencia de los idiomas occidentales cuyos diccionarios se ordenan alfabéticamente de manera plana, el pensamiento Misak concibe la lengua ligada al **Territorio** (*Kwetprak*).

El sistema organiza el vocabulario en una estructura jerárquica tridimensional:

```mermaid
graph TD
    A["Territorio / Cosmovisión Misak"] --> B["Campo Semántico (e.g., Naturaleza y Medicina)"]
    B --> C["Subcampo Semántico (e.g., Plantas Sagradas)"]
    C --> D["Microcampo Semántico (e.g., Uso en Limpias)"]
    D --> E["Término Léxico en Namtrik"]
```

---

## 🌟 Diferenciadores Clave

| Característica | Diccionario Convencional | Diccionario Misak Enterprise |
|---|---|---|
| **Estructura** | Listado alfabético plano | Jerarquía semántica basada en el territorio |
| **Soporte Offline** | No aplicable | PWA con almacenamiento local |
| **Audio y Fonética** | Transcripción IPA estática | Audio HD grabado por hablantes nativos |
| **Narrativa** | Definiciones de texto | Storytelling inmersivo (*Scrollytelling*) |
| **Validación** | Revisión editorial estándar | Workflow de gobernanza del Cabildo Guambía |
| **Arquitectura** | Monolítica / Estática | Monorepo modular con Clean Architecture |
