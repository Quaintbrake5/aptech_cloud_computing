# AGENTS.md — Cloud Computing (Aptech) Backend

## Quick Context
Node.js/TypeScript + Express 5 + Prisma 7.9 + PostgreSQL. Prisma Client is **generated locally** to `src/generated/prisma` (not from `@prisma/client`). Entry point: `src/server.ts` (currently empty — needs Express app).

## Commands (exact, non-obvious)

| Task | Command |
|------|---------|
| Generate Prisma Client | `npx prisma generate --schema=prisma/schema.prisma` |
| Run migrations | `npx prisma migrate dev --schema=prisma/schema.prisma --name init` |
| Push schema (no migration) | `npx prisma db push --schema=prisma/schema.prisma` |
| Prisma Studio | `npx prisma studio --schema=prisma/schema.prisma` |
| Type-check (no build) | `npx tsc --noEmit` |
| Compile TS | `npx tsc` |
| Run dev (needs nodemon) | `npx ts-node src/server.ts` |

## Critical Architecture Facts

- **Prisma 7+**: `datasource db { provider = "postgresql" }` in schema — **no `url = env("DATABASE_URL")`** (causes P1012). URL is set in `prisma.config.ts` via `process.env.DATABASE_URL`.
- **Generator output**: `../src/generated/prisma` (relative to schema). Import in code: `import { PrismaClient } from '../generated/prisma/client'`.
- **DB Adapter**: `@prisma/adapter-pg` in `src/config/db.config.ts` — uses connection pooling.
- **Global singleton**: `db.config.ts` declares `global.prisma` to prevent duplicate instances on hot reload.
- **Environment**: Both `prisma.config.ts` and `db.config.ts` import `dotenv/config`.

## Common Pitfalls (from HANDOFF.md)

- ❌ Don't add `url = env("DATABASE_URL")` to schema datasource (Prisma 7+ doesn't support it).
- ❌ Don't change `prisma.config.ts` import to `"prisma"` — must be `"prisma/config"`.
- ✅ Always run `npx prisma generate` after schema changes.

## Key Files

| File | Purpose |
|------|---------|
| `prisma/schema.prisma` | Source of truth for DB schema (7 models, 2 enums) |
| `prisma.config.ts` | Prisma CLI config (migrations path, datasource URL) |
| `src/config/db.config.ts` | PrismaClient singleton with pg adapter |
| `src/utils/bcrypt.utilities.ts` | Password hash/compare helpers |
| `.env` | `DATABASE_URL` (port 5433), `PORT=3010` |

## Immediate Next Steps (from HANDOFF.md)

1. Implement Express server in `src/server.ts` (add cors, json, routes, listen on `PORT`)
2. Add npm scripts to `package.json` (dev, build, start, prisma:*)
3. Run migrations: `npx prisma migrate dev --schema=prisma/schema.prisma --name init`

## Environment

- PostgreSQL: `localhost:5433`, database `cloud_aptech`, user `postgres`
- Node.js + TypeScript (ts-node for dev)
- Express 5.x, Prisma 7.9.0