# Arquitectura Monorepo y Workspaces 📐

El proyecto utiliza un patrón de **Monorepo** orquestado mediante **pnpm workspaces**, lo que permite una compartición eficiente de código, tipos y configuraciones entre distintas aplicaciones y servicios.

---

## 📁 Estructura del Árbol de Directorios

```
misak-dictionary/
├── apps/
│   ├── web-client/              # Aplicación Web Frontend (React 19 + Vite 7)
│   ├── backend-service/         # Servicio API Backend (Fastify 5 + Prisma 7)
│   └── prototypes/              # Prototipos interactivos y componentes experimentales
├── packages/
│   ├── shared-types/            # Contratos y tipos TypeScript compartidos (@packages/shared-types)
│   └── ui-components/          # Sistema de diseño y librería de UI compartida (futuro)
├── docs/                        # Especificaciones de diseño y arquitectura
├── scripts/                     # Scripts utilitarios (validación de gestor de paquetes)
├── pnpm-workspace.yaml          # Configuración principal de workspaces
├── package.json                 # Package raíz con scripts globales
└── biome.json                   # Configuración unificada de formateo y linting Biome v2
```

---

## 🔗 Ventajas de la Configuración

1. **Tipado End-to-End**: La aplicación cliente e infraestructura backend importan definiciones de tipos directamente desde `@packages/shared-types`, garantizando que cambios en la API se reflejen inmediatamente como errores de compilación en el frontend.
2. **Cero Duplicación de Código**: Utilidades comunes y esquemas Zod se reutilizan sin necesidad de publicar paquetes privados en registros externos.
3. **Comandos Orquestados**: Ejecución de scripts globales como `pnpm test`, `pnpm build:web` o `pnpm check` a través de todo el monorepo.
