FROM node:20-alpine

WORKDIR /app

# Activar pnpm
RUN corepack enable

# Archivos base del monorepo
COPY package.json pnpm-lock.yaml turbo.json ./

# Package.json necesarios para workspaces
COPY apps/admin/package.json apps/admin/
COPY packages/*/package.json packages/*/

# Instalar SOLO dependencias del admin
RUN pnpm install --filter admin...

# Copiar el resto del código
COPY . .

# Puerto de Next.js
EXPOSE 3003

# Ejecutar Next.js en modo dev (turbopack)
CMD ["pnpm", "--filter", "admin", "dev"]
