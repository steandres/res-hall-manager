# ---------- Base ----------
FROM node:20-alpine AS base

WORKDIR /app

# Habilitar pnpm
RUN corepack enable && corepack prepare pnpm@latest --activate

# ---------- Dependencies ----------
FROM base AS deps

COPY pnpm-lock.yaml package.json ./
COPY apps/admin/package.json apps/admin/package.json
COPY packages ./packages

RUN pnpm install --frozen-lockfile

# ---------- Build ----------
FROM deps AS build

COPY apps/admin ./apps/admin

WORKDIR /app/apps/admin

RUN pnpm build

# ---------- Runner ----------
FROM node:20-alpine AS runner

WORKDIR /app

ENV NODE_ENV=production

# Copiamos solo lo necesario para runtime
COPY --from=build /app/apps/admin/.next ./.next
COPY --from=build /app/apps/admin/public ./public
COPY --from=build /app/apps/admin/package.json ./package.json
COPY --from=deps /app/node_modules ./node_modules

EXPOSE 3003

CMD ["pnpm", "start"]
