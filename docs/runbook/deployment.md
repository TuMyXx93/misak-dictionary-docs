# Guía y Estrategia de Despliegue ☁️

---

## 🚀 Despliegue del Frontend (Web Client)

- **Plataforma**: Vercel / Cloudflare Pages.
- **Comando de Build**: `pnpm build:web`
- **Output Directory**: `apps/web-client/dist`
- **Headers PWA**: Configuración de cabeceras `Cache-Control` y Service Worker `sw.js`.

---

## ⚙️ Despliegue del Backend Service

- **Plataforma**: Render / AWS ECS / VPS dedicado.
- **Runtime**: Node.js 24 LTS.
- **Base de datos**: Managed PostgreSQL 18 (Supabase / AWS RDS).
- **Comando de Inicio**: `pnpm build:backend && pnpm start:backend`
