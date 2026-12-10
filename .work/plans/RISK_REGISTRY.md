# RISK_REGISTRY

**Updated:** 2026-12-10

Status: **Open** | **Mitigated** | **Accepted** | **Closed**

| ID | Risk | Category | Likelihood | Impact | Mitigation | Status | Owner |
|----|------|----------|------------|--------|------------|--------|-------|
| R1 | Production Postgres is missing `Department` and the new product columns (P2021) | data | H | H | Apply `schema_changes.sql` then `schema_population.sql` with `DATABASE_URL_DIRECT` | Open | owner |
| R2 | An agent reports a gate pass without running the check | process | M | M | Axioms in `.cursorrules`; quote the command output | Open | eng |
| R3 | Secrets committed to git | security | L | H | Secrets stay in `.env.dev` / `.env.prd`; do not print them | Open | eng |
| R4 | `/sitemap.xml` returns 500 through Nginx while the app port works | ops | M | M | Compare `:8080` and `:3000`; fix the proxy path if it is the proxy | Open | eng |

## Review log

| Date | Reviewer | Action |
|------|----------|--------|
| 2026-12-10 | context move | Dropped the greenfield "scope creep before foundation" row. Added the departments and sitemap risks from the old handoff. |
