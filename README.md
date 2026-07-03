# tp-devops - DEMO

API REST de ejemplo para el Trabajo Práctico Integrador de DevOps.

Stack: **Node.js 22 · TypeScript · Fastify · Docker**.

## Requisitos

- Node.js >= 22
- pnpm 9 (se habilita con `corepack enable`)
- Docker y Docker Compose (solo para el flujo containerizado)

## Instalar dependencias

```bash
corepack enable
pnpm install --frozen-lockfile
```

## Levantar la app en modo desarrollo

```bash
pnpm dev
```

Arranca el servidor con `tsx watch` (hot reload). Por defecto escucha en `http://localhost:8080`.

Endpoints útiles:

- `GET /ping` — healthcheck
- `GET /v1/posts` — lista de posts
- `GET /docs` — Swagger UI

## Correr los tests

```bash
pnpm test
```

Ejecuta todos los archivos `*.test.ts` con el runner nativo de Node (`node:test`) vía `tsx`.

## Lint y formato

```bash
pnpm lint          # ESLint
pnpm format:check  # Prettier (solo chequea)
pnpm format        # Prettier (escribe cambios)
```

## Levantar con Docker Compose

Buildea la imagen y arranca el contenedor con healthcheck en `/ping`:

```bash
docker compose up --build
```

La app queda expuesta en `http://localhost:8080`.

Para frenar y limpiar:

```bash
docker compose down
```

