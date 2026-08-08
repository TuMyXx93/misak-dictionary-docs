# Arquitectura Frontend & UI 🎨

La aplicación cliente (`apps/web-client`) está diseñada para ofrecer una experiencia interactiva de alto impacto estético, accesible y completamente optimizada para dispositivos móviles y escritorio.

---

## 🏗️ Organización de Componentes

```
apps/web-client/src/
├── components/
│   ├── ui/                      # Componentes base atómicos (Button, Input, LazyImage)
│   ├── layouts/                 # Plantillas de estructura (MainLayout, Header, Footer)
│   ├── sections/                # Secciones narrativas (Hero, CulturalGallery, WordDetails)
│   └── features/                # Módulos de funcionalidad (SearchFilter, AudioPlayer)
├── pages/                       # Componentes de página / rutas (Home, NotFound)
├── hooks/                       # Custom React Hooks (useAudio, usePwa, useWordSearch)
├── utils/                       # Funciones auxiliares de formateo y estilos (cn, classnames)
└── constants/                   # Assets y constantes del sistema
```

---

## 🎨 Sistema de Diseño y Animaciones

- **TailwindCSS v4**: Configuración de tokens de color inspirados en los textiles e indumentaria tradicional Misak (Azul Cobalto, Rojo Carmín, Blanco y Negro).
- **Framer Motion 12**: Animaciones impulsadas por el scroll para una inmersión completa (*scrollytelling*), permitiendo descubrir términos Namtrik a medida que el usuario explora.
- **Micro-interacciones**: Feedback táctil en botones y reproductores de audio para enriquecer la experiencia de aprendizaje.

---

## 📶 Estrategia PWA Offline-First

- **Service Workers**: Gestionados mediante `vite-plugin-pwa` con Workbox.
- **Cache Strategy**: Cache-first para assets estáticos y Stale-While-Revalidate para datos léxicos del diccionario.
- **Almacenamiento Local**: Cacheado de respuestas API en IndexedDB/LocalStorage para consulta en zonas sin señal.
