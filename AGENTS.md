# AGENTS.md — 03-pokedex

API Pokédex con MongoDB, paginación y seed desde PokeAPI.

## Stack

- NestJS 11.0.1
- TypeScript 5.7.3
- RxJS 7.8.1
- Mongoose 8.15.1
- Axios 1.9.0
- Jest 29.7.0

## Comandos

Gestor de paquetes: `pnpm`.

| Comando | Ejecuta |
|---|---|
| `pnpm run build` | `nest build` |
| `pnpm run format` | `prettier --write "src/**/*.ts" "test/**/*.ts"` |
| `pnpm start` | `nest start` |
| `pnpm run start:dev` | `nest start --watch` |
| `pnpm run start:debug` | `nest start --debug --watch` |
| `pnpm run start:prod` | `node dist/main` |
| `pnpm run lint` | `eslint "{src,apps,libs,test}/**/*.ts" --fix` |
| `pnpm test` | `jest` |
| `pnpm run test:watch` | `jest --watch` |
| `pnpm run test:cov` | `jest --coverage` |
| `pnpm run test:debug` | `node --inspect-brk -r tsconfig-paths/register -r ts-node/register node_modules/.bin/jest --runInBand` |
| `pnpm run test:e2e` | `jest --config ./test/jest-e2e.json` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/pokemon/` | CRUD (Mongoose) |
| `src/seed/` | Importa desde PokeAPI |
| `src/common/` | Adapter HTTP (axios), PaginationDto, ParseMongoIdPipe |
| `src/config/` | Env y validación Joi |

## Arquitectura

- Prefijo global `api/v2`; estáticos desde `public/`.
- Axios detrás de la interfaz `HttpAdapter`.
- Dockerfile y compose de producción.

## Convenciones

- Un módulo por dominio: `*.module.ts`, `*.controller.ts`, `*.service.ts`, `dto/`, `entities/`.
- Validación con `class-validator` y `ValidationPipe` global (`whitelist`).
- Recurso nuevo: `nest g res <nombre>` y registrar en `app.module.ts`.

## Precauciones

- Seed: `GET /api/v2/seed`.
- Producción: `docker compose -f docker-compose.prod.yaml --env-file .env.prod up --build`.
- Variables de entorno: `MONGODB`, `PORT`, `DEFAULT_LIMIT`, `SECRET_KEY`, `JWT_SEED`. No versionar valores reales.

Más detalle en [README.md](./README.md).
