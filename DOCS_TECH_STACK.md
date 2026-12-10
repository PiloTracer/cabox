# Technology stack — Cabox

**Status:** Pinned from the running app and `.work/docs/reference/project-context.md`.

**Updated:** 2026-12-10

Narrative, Docker operations, and API security invariants stay in `.work/docs/reference/project-context.md`. This file is pins only.

---

## 1. Summary

| Layer | Choice | Version (pin) | Notes |
|-------|--------|---------------|-------|
| Language | TypeScript | 5.7+ | Strict |
| HTTP / app | Next.js App Router, React | Next.js 15+, React 19 | Server Components by default. Code under `app/` |
| Database | PostgreSQL + Prisma | Postgres 16, Prisma 6 | Schema via `schema_changes.sql` then `schema_population.sql` |
| Cache / queue | Redis | 7 | Host port **10379**. Rate limit via `@upstash/ratelimit` |
| Frontend | shadcn/ui, Tailwind, Radix | Tailwind CSS v4 | See `DOCS_UI_STACK.md` |
| Auth | NextAuth.js | v5 | Admin only, JWT, `ADMIN` / `SUPER_ADMIN` |
| i18n | next-intl | 3.20+ | `/en`, `/es`; default `es`. Admin is outside `[locale]` |
| Hosting | Docker Compose | `.dev` / `.prd` files | Nginx in front. Multi-store via `spawn_store.sh` |
| Payments | Stripe, PayPal, SINPE, bank, cash | | SINPE, bank, and cash are admin-confirmed |
| Storage | Supabase Storage | | Product images, references, invoice PDFs |
| Email | SendGrid + React Email | | |
| Monitoring | Sentry | `@sentry/nextjs` | |

---

## 2. Repository layout

| Path | Purpose |
|------|---------|
| `app/` | Next.js application |
| `app/prisma/` | `schema.prisma`, `schema_changes.sql`, `schema_population.sql` |
| `app/src/` | App Router, components, lib, messages |
| `.work/` | Plans, handoff, project reference |
| `.work.ui/` | UI session memory |
| `DOCS_TECH_STACK.md` | This file |
| `DOCS_UI_STACK.md` | UI pins |

There is no local `.ai/` directory. Framework skills resolve from `AGENT_OS_SOURCE` in `.cursorrules`.

---

## 3. Local development

| Item | Value |
|------|-------|
| Dev stack script | `./bin/start.sh` |
| Compose file | `docker-compose.dev.yml` (production: `docker-compose.prd.yml`) |
| App service | `app` |
| In-container workdir | `/app` |
| Test | `docker compose -f docker-compose.dev.yml exec app npm run test` |
| E2E | `docker compose -f docker-compose.dev.yml exec app npm run test:e2e` |
| Lint | `docker compose -f docker-compose.dev.yml exec app npm run lint` |
| Type check | `docker compose -f docker-compose.dev.yml exec app npx tsc --noEmit` |
| Schema apply | `npm run db:apply-schema` inside `app`, requires `DATABASE_URL_DIRECT` |
| Scope check | `bash /mnt/work/Projects/pilo.ai.logicbison/scripts/touch-scope-verify.sh` |
| Blast radius | `bash /mnt/work/Projects/pilo.ai.logicbison/scripts/blast-radius-check.sh` |

Do not install Node, Postgres, or Redis on the host.

---

## 4. CI/CD

| Item | Status |
|------|--------|
| Platform | Not recorded in this file. Do not invent a CI provider. |
| Deploy targets | Docker `.prd` stack |

---

## 5. Open decisions

Tracked in `.work/plans/UNKNOWNS.md`.

| ID | Topic | Owner |
|----|-------|-------|
| U1 | Production `DATABASE_URL_DIRECT` | owner |
| U2 | Sitemap via Nginx | eng |

---

## 6. ADR cross-reference

Decisions live in `.work/decisions/`. This file holds pins only.
