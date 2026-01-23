FROM node:20-alpine

WORKDIR /app

# Activar pnpm
RUN corepack enable

# Archivos base del monorepo
COPY package.json pnpm-lock.yaml turbo.json ./

# Package.json necesarios para resolver workspaces
COPY apps/email-service/package.json apps/email-service/
COPY packages/*/package.json packages/*/

# Instalar SOLO dependencias del email-service
RUN pnpm install --filter email-service...

# Copiar el resto del código
COPY . .

# No expone puertos (consumer Kafka)
# EXPOSE no es necesario

# Ejecutar en modo dev (tsx)
CMD ["pnpm", "--filter", "email-service", "dev"]
