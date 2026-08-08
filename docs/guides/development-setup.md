# Guía de Instalación y Setup de Desarrollo 🟢

Esta guía explica cómo configurar el entorno de desarrollo local para trabajar en el ecosistema del **Diccionario Cultural Misak**.

---

## 📋 Requisitos Previos

- **Node.js**: `24.15.0 LTS` (Gestionado mediante `fnm` usando el archivo `.node-version`).
- **pnpm**: `>= 10.20.0` (Gestor de paquetes **obligatorio**).
- **PostgreSQL**: `>= 18.1` (Con soporte para extensiones `pg_trgm`, `citext`).

---

## ⚡ Instalación Paso a Paso

```bash
# 1. Clonar el repositorio
git clone https://github.com/Tumi-dev/misak-dictionary.git
cd misak-dictionary

# 2. Configurar la versión de Node.js con fnm
fnm install
fnm use

# 3. Instalar dependencias con pnpm (NO usar npm ni yarn)
pnpm install

# 4. Configurar variables de entorno (.env)
cp apps/backend-service/.env.example apps/backend-service/.env

# 5. Generar cliente Prisma y ejecutar migraciones
pnpm prisma:generate
pnpm db:push

# 6. Iniciar servidores de desarrollo
pnpm dev:web      # Servidor Frontend (Vite)
pnpm dev:backend  # Servidor Backend (Fastify)
```
