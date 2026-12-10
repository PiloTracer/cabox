# HANDOFF_UI — UI design session boundary

> **Path:** `<repo-root>/.work.ui/context/HANDOFF_UI.md` · Maintained by **`ui-*` skills**. This repo has no local `.ai/`. `@session-control` loads from `AGENT_OS_SOURCE`. `.work.ui/` session verbs go through **`@ui-session`**.

**Status:** Draft · **Needs:** fill UI pins from the existing app before foundation work

## Session status

**Open:** -

**Updated:** 2026-12-10

**Closed:** 2026-12-10

**UI layer state:** Thin-client scaffold only. The repo already has an app under `app/`. No UI foundation docs or screen specs in `.work.ui/`.

**Recommended pick-up:** `.work.ui/plans/NEXT_UI.md`

**Lost or new?** Read `.ai.ui/START_HERE.md`

---

## UI readiness

| State | Value | Date |
|-------|-------|------|
| ui-foundation-complete | no | |
| screen-spec-ready | no | |
| ui-implementation-ready | no | |

## Active UI milestone

- **Milestone:** (none)
- **NEXT_UI:** [.work.ui/plans/NEXT_UI.md](../plans/NEXT_UI.md)

---

## Fresh start — first actions (UI)

1. **`@session-control start`** (skill loads from `AGENT_OS_SOURCE`).
2. Read **`.cursorrules`** (UI block or full UI template).
3. Read **this file** and `.work.ui/plans/NEXT_UI.md`.
4. If foundation missing: **`@ui-design-foundation greenfield`**.
5. Close with **`@session-control close`** (optional commit).

### Conditional reads

| If the task touches… | Read first |
|----------------------|------------|
| Tokens / theme | `.work.ui/plans/foundation/*-02-design-tokens.md` |
| Screen map | `.work.ui/plans/foundation/*-04-screen-map.md` |
| Building UI | Approved `.work.ui/screens/<slug>/*-SCREEN-SPEC.md` |
| API behaviour | `.work/features/<slug>/*-SPEC.md` (link only) |
| Stack / commands | `DOCS_UI_STACK.md` |
| Charts / data viz | Foundation doc 03, `resources/control-platforms.md`, SPEC §14 |

---

## Open owner actions (UI)

| # | Action | Blocks | Owner |
|---|--------|--------|-------|
| - | (none) | | |

---

## What this cycle produced (UI)

| Date | Session | Artifacts |
|------|---------|-----------|
| 2026-12-10 | `@ui-deploy-basic update` | Thin client. `AI_UI_SOURCE=/mnt/work/Projects/pilo.ai.ui.logicbison`. UI block appended to `.cursorrules`. |
| 2026-12-10 | Context cleanup | UI pins filled in `.cursorrules` and `DOCS_UI_STACK.md`. Placeholder rows removed from the UI registries. |

---

## Repository UI state

- **Token file:** `app/src/app/globals.css`
- **Chart library:** Recharts 2 (admin). Recorded here until a foundation doc exists.
- **Catalog:** `.work.ui/design-system/CATALOG.md`
- **Last visual verify:** -
- **Last a11y audit:** -
- **ADR location:** `.work.ui/decisions/` (default)

---

## Cross-link (Agent OS)

Keep **### UI layer** in `.work/context/HANDOFF.md` in sync when milestones close.

---

## Next action

`@ui-session start` — open the next UI session
