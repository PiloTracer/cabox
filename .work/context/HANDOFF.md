# Cabox — Session handoff

> **Last updated**: 2026-12-10

## Session status

**Open:** -

**Updated:** 2026-12-10

**Closed:** 2026-12-10 — project memory now lives in `.work`; agent rules point there.

**Repository state:** Implementation. Departments schema apply is still the next thread. The database has not been updated in this session.

**Recommended pick-up file:** `.work/plans/NEXT.md`

**Lost or new?** Read `.ai/START_HERE.md` (thin-client: `$AGENT_OS_SOURCE/START_HERE.md`).

---

## Now

**Departments** — code and Prisma schema are in the repo. Postgres must match via the idempotent SQL run at app startup, or by a manual `psql`.

## Production issue (P2021 / missing columns)

**Symptoms:** `relation "public.Department" does not exist`, missing `Product.primaryCategoryId`, and the same class of error for the other new columns.

**Cause:** The app expects the departments schema. Postgres has not run the departments DDL/DML.

**Fix:** Set **`DATABASE_URL_DIRECT`** to Postgres (not a PgBouncer transaction pool). Redeploy the app image so the entrypoint runs **`app/prisma/schema_changes.sql`** then **`app/prisma/schema_population.sql`**, or run both with `psql`. The scripts are idempotent.

## Atomic next steps

1. Confirm **`.env.prd`** has **`DATABASE_URL_DIRECT`** pointing at the internal Postgres service (`postgresql://...@postgres:5432/...`).
2. Rebuild or restart the **prd** app so the entrypoint applies both SQL files.
3. Optional: run **`app/scripts/preflight-departments-migration.sql`** on a snapshot first.

## Pointers

| Topic | File |
|--------|------|
| Agent contract | `.cursor/rules/rules.mdc` and `.cursorrules` |
| Product, stack, Docker, API security | `.work/docs/reference/project-context.md` |
| Stack pins | `DOCS_TECH_STACK.md` |
| Backlog | `.work/plans/NEXT.md` |
| Departments plan | `.work/plans/20260417_departments.md` |
| Schema SQL | `app/prisma/schema_changes.sql`, `app/prisma/schema_population.sql` |
| Prod vs dev entrypoint | `Dockerfile.prd`, `app/docker-entrypoint.sh` |

## Known issues

1. **`DATABASE_URL_DIRECT`** wrong or missing — schema apply fails or hits the wrong database.
2. **`/sitemap.xml`** may 500 via Nginx `:8080` while `:3000` works — check the nginx proxy for that path.
3. **IDE TypeScript** “cannot find module” at repo root is often a false positive. Docker and the app build are the check that counts.
4. **`spawn_store.sh`** takes five arguments: store, app port, nginx port, db port, redis port. Redis for the primary store is **10379**.
5. **`npm install`** inside the app image may need **`--legacy-peer-deps`**. A broken `node_modules` may need a clean reinstall before `next build`.

## Repo

- **Remote**: `origin` → `github.com/PiloTracer/cabox`
- **Branch**: verify with `git branch` (often `master`)

---

## Fresh start

1. Read **`.cursorrules`** and **`.cursor/rules/rules.mdc`**.
2. Read **this file** through §Known issues, then §Open owner actions.
3. Read **`.work/plans/NEXT.md`**.
4. Read **`.work/plans/ASSUMPTIONS.md`**, **`RISK_REGISTRY.md`**, and **`UNKNOWNS.md`** only when the task is planning or risk.
5. Do not start `@plan-foundation greenfield`. The app already exists. Foundation docs 01–04 are not the active thread.

End with **`@session-control close`** only when a close is requested. Commit or push only when the same message asks for it.

### Conditional reads

| If the task touches… | Read first |
|----------------------|------------|
| Product, Docker, API security | `.work/docs/reference/project-context.md` |
| Stack pins | `DOCS_TECH_STACK.md` |
| Departments | `.work/plans/20260417_departments.md` |
| Storefront UI | `DOCS_UI_STACK.md`, then `.work.ui/context/HANDOFF_UI.md` |
| Local startup | `.work/docs/quickstart.md` |

---

## Open owner actions

| # | Action | Blocks | Owner |
|---|--------|--------|-------|
| 1 | Confirm `DATABASE_URL_DIRECT` in `.env.prd` points at Postgres, not PgBouncer | Departments schema apply | owner |
| 2 | Rebuild or restart the prd app so the entrypoint applies both SQL files | Departments in production | owner |

---

## What this cycle produced

| Date | Session | Artifacts |
|------|---------|-----------|
| 2026-12-10 | Context move | Real handoff kept. Greenfield skeleton removed from this file. Product reference moved to `.work/docs/reference/project-context.md`. Empty `.work/plans/20260322_whatsapp_plan.md` removed. `.cursorrules` bootstrap now points here. |
| 2026-12-10 | Session close | Whole-tree commit of the `.work` move, Redis port 10379, and the storefront hero logo. |

---

## Explicit unknowns

| ID | Summary | Blocks |
|----|---------|--------|
| U1 | Whether production `DATABASE_URL_DIRECT` is set and points at Postgres | Departments schema apply |
| U2 | Why `/sitemap.xml` may 500 through Nginx `:8080` | Sitemap via the proxy |

---

## Cross-LLM verification

- **Triggered:** no
- **Result:** -
- **Notes:** -

### UI layer

UI memory is in `.work.ui/`. Pick up at `.work.ui/plans/NEXT_UI.md`. No UI foundation docs yet.
