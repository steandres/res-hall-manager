# ---------- BUILD ----------
FROM node:20-alpine AS builder

WORKDIR /app

# Archivos base del monorepo
COPY package.json pnpm-lock.yaml turbo.json ./
COPY packages ./packages
COPY apps/payment-service ./apps/payment-service

RUN npm install -g pnpm
RUN pnpm install --frozen-lockfile

# Build solo del payment-service
RUN pnpm turbo run build --filter=payment-service...

# ---------- PRODUCTION ----------
FROM node:20-alpine

WORKDIR /app
ENV NODE_ENV=production

COPY --from=builder /app/apps/payment-service/dist ./dist
COPY --from=builder /app/apps/payment-service/package.json ./

RUN npm install --production

EXPOSE 8002

CMD ["node", "dist/index.js"]
