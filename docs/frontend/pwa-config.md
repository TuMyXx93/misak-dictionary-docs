# Configuración Progressive Web App (PWA) 📶

La aplicación web funciona como una **Progressive Web App** completa que permite instalarse en dispositivos móviles Android/iOS y funcionar en áreas rurales de Guambía con baja o nula cobertura celular.

---

## ⚡ Configuración de Workbox

Integrado mediante `vite-plugin-pwa` en `vite.config.ts`:

- **Estrategia Cache-First**: Aplica para fuentes web (Google Fonts), íconos SVG e imágenes estáticas.
- **Estrategia Stale-While-Revalidate**: Aplica para consultas de la API léxica (`/api/v1/dictionary/*`), entregando la respuesta guardada en caché inmediatamente mientras actualiza los datos en segundo plano.
- **Service Worker Auto-Update**: Prompt automático para notificar al usuario cuando una nueva versión del diccionario está lista.
