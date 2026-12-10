# NEXT — Cabox backlog

**Updated:** 2026-12-10

This is an existing storefront. Do not open a greenfield foundation pass unless the owner asks for one.

---

## Done

| Item | Artifact |
|------|----------|
| Plans moved out of `.ai/plans/` | `.work/plans/20260321_pwa_ecommerce_plan.md`, `.work/plans/20260322_*.md`, `.work/plans/20260417_departments.md` |
| Product reference moved | `.work/docs/reference/project-context.md` |
| Empty WhatsApp plan | Removed. The file had no content. WhatsApp code remains. |
| Quick start | `.work/docs/quickstart.md` |
| 2026-12-10 — session closed | Context move committed. Next thread is still departments schema apply. |

---

## Blocked on owner

| # | Item | Notes |
|---|------|-------|
| 1 | Production departments schema | `DATABASE_URL_DIRECT` must target Postgres. Then restart prd so `schema_changes.sql` and `schema_population.sql` run. |

---

## Recommended next

| Priority | Item | Notes |
|----------|------|-------|
| **0** | Departments database | See the current iteration. Detail: `.work/plans/20260417_departments.md` and `.work/context/HANDOFF.md`. |
| **1** | PWA service worker | Manifest exists. Service worker config still needs hardening. |
| **2** | Admin categories | Categories API exists. Confirm the admin UI. |
| **3** | Later | Stripe Connect, inventory variants UI. Not this iteration. |

---

## Current iteration — Departments schema apply

**Milestone ref:** Departments plan §14 phase P1 (migration). The later phases are not this iteration.
**Status:** in-progress
**Started:** 2026-04-20 (carried forward 2026-12-10)

### In scope

- Confirm `DATABASE_URL_DIRECT` and apply `app/prisma/schema_changes.sql` then `app/prisma/schema_population.sql`.

### Out of scope

- New department features beyond the SQL the app already expects.
- `@plan-foundation greenfield`.
- PWA service worker, admin categories UI, Stripe Connect.

### Tasks

| ID | Description | Files | Status | Notes |
|----|-------------|-------|--------|-------|
| D-T1 | Confirm production `DATABASE_URL_DIRECT` points at Postgres, not PgBouncer | `.env.prd` | pending | Owner action. Do not print the value. |
| D-T2 | Apply both SQL files via the prd entrypoint, or `psql` with `DATABASE_URL_DIRECT` | `app/prisma/schema_changes.sql`, `app/prisma/schema_population.sql`, `Dockerfile.prd`, `app/docker-entrypoint.sh` | pending | Scripts are idempotent. |
| D-T3 | Optional snapshot check | `app/scripts/preflight-departments-migration.sql` | pending | Only if the owner wants a dry look first. |

### Acceptance criteria

- [ ] Department relations and `Product.primaryCategoryId` exist in the target database.
- [ ] The P2021 / missing-relation errors from the handoff are gone.

### Validation steps

- [ ] Tests: `docker compose -f docker-compose.dev.yml exec app npm run test` when the change is code, not a production env confirm.
- [ ] Schema apply: the entrypoint or the `psql` command in `.work/docs/reference/project-context.md`.

### Owner blockers

- D-T1

### Done this iteration

| Task | Completed | Notes |
|------|-----------|-------|
| Context paths | 2026-12-10 | Handoff and this backlog no longer point at `.ai/`. |
