# ASSUMPTIONS

**Updated:** 2026-12-10

Label every entry: **Confirmed** | **Inference** | **Unverified** | **Rejected**

| ID | Assumption | Label | Source | Notes |
|----|------------|-------|--------|-------|
| A1 | Cabox is a bilingual storefront (default `es`) with an English-only admin | Confirmed | `.work/docs/reference/project-context.md` | |
| A2 | Dev workflow is Docker: `docker-compose.dev.yml`, `./bin/start.sh`, no host Node install | Confirmed | `.cursor/rules/rules.mdc`, `app/Dockerfile.dev` | |
| A3 | Schema changes are the idempotent pair `schema_changes.sql` then `schema_population.sql`, applied with `DATABASE_URL_DIRECT` | Confirmed | `app/package.json` `db:apply-schema`, project context | |
| A4 | Primary store Redis host port is 10379 | Confirmed | `.env.example` `REDIS_PORT`, `docker-compose.dev.yml` | |

## Rejected

| ID | Assumption | Reason |
|----|------------|--------|
| A0 | Cabox still needs a greenfield foundation (docs 01–04) before any work | The app is already in implementation. Those docs do not exist and are not the active thread. |

## Review log

| Date | Reviewer | Action |
|------|----------|--------|
| 2026-12-10 | context move | Replaced the unfilled bootstrap rows with Cabox facts. |
