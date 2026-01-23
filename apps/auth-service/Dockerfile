FROM node:20-alpine

WORKDIR /app

# Activar pnpm
RUN corepack enable

# Archivos base del monorepo
COPY package.json pnpm-lock.yaml turbo.json ./

# Package.json necesarios para resolver workspaces
COPY apps/auth-service/package.json apps/auth-service/
COPY packages/*/package.json packages/*/

# Instalar SOLO dependencias del auth-service
RUN pnpm install --filter auth-service...

# Copiar el resto del código
COPY . .

# Puerto del servicio
EXPOSE 8003

# Ejecutar en modo dev (tsx)
CMD ["pnpm", "--filter", "auth-service", "dev"]
