# ---------- Base ----------
FROM node:20-alpine AS base

WORKDIR /app

# Habilitar pnpm
RUN corepack enable && corepack prepare pnpm@latest --activate

# ---------- Dependencies ----------
FROM base AS deps

# Copiamos archivos necesarios del monorepo
COPY pnpm-lock.yaml package.json ./
COPY apps/client/package.json apps/client/package.json
COPY packages ./packages

RUN pnpm install --frozen-lockfile

# ---------- Build ----------
FROM deps AS build

COPY apps/client ./apps/client

WORKDIR /app/apps/client

RUN pnpm build

# ---------- Runner ----------
FROM node:20-alpine AS runner

WORKDIR /app

ENV NODE_ENV=production

# Solo lo necesario para correr Next
COPY --from=build /app/apps/client/.next ./.next
COPY --from=build /app/apps/client/public ./public
COPY --from=build /app/apps/client/package.json ./package.json
COPY --from=deps /app/node_modules ./node_modules

EXPOSE 3000

CMD ["pnpm", "start"]
