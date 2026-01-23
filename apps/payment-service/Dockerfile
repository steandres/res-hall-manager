FROM node:20-alpine

WORKDIR /app

# Activar pnpm
RUN corepack enable

# Archivos base del monorepo
COPY package.json pnpm-lock.yaml turbo.json ./

# Package.json necesarios para resolver workspaces
COPY apps/payment-service/package.json apps/payment-service/
COPY packages/*/package.json packages/*/

# Instalar solo dependencias del payment-service
RUN pnpm install --filter payment-service...

# Copiar el resto del código
COPY . .

# Puerto del servicio
EXPOSE 8002

# Ejecutar en modo dev (tsx)
CMD ["pnpm", "--filter", "payment-service", "dev"]
