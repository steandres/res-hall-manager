# Imagen base
FROM node:20-alpine

# Directorio de trabajo
WORKDIR /app

# Activar pnpm
RUN corepack enable

# Copiamos archivos raíz necesarios para pnpm + turbo
COPY package.json pnpm-lock.yaml turbo.json ./

# Copiamos los package.json necesarios para resolver workspaces
COPY apps/product-service/package.json apps/product-service/
COPY packages/*/package.json packages/*/

# Instalamos dependencias SOLO del product-service
RUN pnpm install --filter product-service...

# Copiamos el resto del código
COPY . .

# Exponemos el puerto del servicio
EXPOSE 8000

# Ejecutamos en modo dev (tsx + watch)
CMD ["pnpm", "--filter", "product-service", "dev"]
