FROM oven/bun:1.5.0-alpine AS builder
WORKDIR /app

COPY package.json bun.lock ./
RUN bun install --frozen-lockfile

COPY . .
ENV NEXT_TELEMETRY_DISABLED=1
# bun compile cannot cross-compile: build on the same libc (musl) as the runner.
RUN bun run build:binary

FROM alpine:3.22 AS runner
# The musl build of Bun links libstdc++ dynamically.
RUN apk add --no-cache libstdc++ && adduser -S -u 1001 nextjs
COPY --from=builder /app/.next/adh-dashboard /usr/local/bin/adh-dashboard

ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1
ENV PORT=3000
ENV HOSTNAME="0.0.0.0"
USER nextjs
EXPOSE 3000
CMD ["adh-dashboard"]
