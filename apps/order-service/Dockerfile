FROM node:20-alpine

WORKDIR /app

# Activar pnpm
RUN corepack enable

# Archivos base del monorepo
COPY package.json pnpm-lock.yaml turbo.json ./

# Package.json necesarios para workspaces
COPY apps/order-service/package.json apps/order-service/
COPY packages/*/package.json packages/*/

# Instalar SOLO dependencias del order-service
RUN pnpm install --filter order-service...

# Copiar el resto del código
COPY . .

# Puerto del servicio
EXPOSE 8001

# Ejecutar en modo dev (tsx)
CMD ["pnpm", "--filter", "order-service", "dev"]
