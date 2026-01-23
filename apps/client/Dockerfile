FROM node:20-alpine

WORKDIR /app

# Activar pnpm
RUN corepack enable

# Archivos base del monorepo
COPY package.json pnpm-lock.yaml turbo.json ./

# Package.json necesarios para workspaces
COPY apps/client/package.json apps/client/
COPY packages/*/package.json packages/*/

# Instalar SOLO dependencias del client
RUN pnpm install --filter client...

# Copiar el resto del código
COPY . .

# Puerto de Next.js
EXPOSE 3002

# Ejecutar Next.js en modo dev (turbopack)
CMD ["pnpm", "--filter", "client", "dev"]
