# Imagen base
FROM node:20-alpine

# Directorio de trabajo
WORKDIR /app

# Activar pnpm
RUN corepack enable

# Copiamos archivos de configuración del monorepo
COPY package.json pnpm-lock.yaml turbo.json ./

# Copiamos todo el workspace para que pnpm workspace funcione
COPY apps apps
COPY packages packages

# Instalamos dependencias solo del product-service
RUN pnpm install --filter product-service...


# Copiamos el resto del código
COPY . .

# Exponemos el puerto del servicio
EXPOSE 8000

# Ejecutamos en modo dev (tsx + watch)
CMD ["pnpm", "--filter", "product-service", "dev"]
