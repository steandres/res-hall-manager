# ---------- BUILD ----------
FROM node:20-alpine AS builder

WORKDIR /app

# Archivos base del monorepo
COPY package.json pnpm-lock.yaml turbo.json ./
COPY packages ./packages
COPY apps/booking-service ./apps/booking-service

RUN npm install -g pnpm
RUN pnpm install --frozen-lockfile

# Build solo del booking-service
RUN pnpm turbo run build --filter=booking-service...

# ---------- PRODUCTION ----------
FROM node:20-alpine

WORKDIR /app
ENV NODE_ENV=production

COPY --from=builder /app/apps/booking-service/dist ./dist
COPY --from=builder /app/apps/booking-service/package.json ./

RUN npm install --production

EXPOSE 8001

CMD ["node", "dist/index.js"]
