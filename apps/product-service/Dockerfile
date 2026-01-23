# =========================
# Base
# =========================
FROM node:20-alpine

WORKDIR /app

# Habilitar pnpm
RUN corepack enable

# =========================
# Copiamos config del monorepo
# =========================
COPY package.json pnpm-lock.yaml turbo.json ./

# Copiamos TODO el workspace (clave para pnpm workspaces)
COPY apps apps
COPY packages packages

# =========================
# Instalamos dependencias del servicio
# =========================
RUN pnpm install --filter product-service...

# =========================
# Exponemos el puerto
# =========================
EXPOSE 8000

# =========================
# Comando dummy (para CI)
# =========================
CMD ["node", "-e", "console.log('product-service image built successfully')"]
