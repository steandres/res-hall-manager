# ---------- BUILD ----------
FROM node:20-alpine AS builder

WORKDIR /app

# Archivos base del monorepo
COPY package.json pnpm-lock.yaml turbo.json ./
COPY packages ./packages
COPY apps/room-service ./apps/room-service

RUN npm install -g pnpm
RUN pnpm install --frozen-lockfile

# Build solo del servicio
RUN pnpm turbo run build --filter=room-service...

# ---------- PRODUCTION ----------
FROM node:20-alpine

WORKDIR /app
ENV NODE_ENV=production

COPY --from=builder /app/apps/room-service/dist ./dist
COPY --from=builder /app/apps/room-service/package.json ./

RUN npm install --production

EXPOSE 8000
CMD ["node", "dist/index.js"]
