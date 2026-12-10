# Front-end stack — Cabox

**Updated:** 2026-12-10

Storefront and admin share one Next.js app. Brand values are in `app/src/app/globals.css`.

## Runtime

| Item | Value |
|------|-------|
| Framework | React 19 + Next.js 15 (App Router) |
| Language | TypeScript 5.7+ |
| Styling | Tailwind CSS v4, shadcn/ui, Radix UI |
| Icons / motion | Lucide React, Embla Carousel |
| Package manager | npm, inside the `app` container |
| i18n | `next-intl` — `/es` (default), `/en`. Admin is English and not under `[locale]` |
| Client state | Zustand (cart) |
| Forms | React Hook Form + Zod |
| Charts (admin) | Recharts 2 |

## Brand

| Token | Value |
|-------|-------|
| Primary | `#8B5E3C` |
| Accent | `#C75B7A` |
| Background | `#FAF3EB` |
| Text | `#3A2A1A` |
| Display font | Playfair Display |
| Body font | Inter |

## Tooling

Commands run in the `app` container (`docker compose -f docker-compose.dev.yml exec app …`).

| Check | Command |
|-------|---------|
| Unit tests | `npm run test` |
| Lint | `npm run lint` |
| Typecheck | `npx tsc --noEmit` |
| E2E | `npm run test:e2e` (Playwright) |
| Visual regression | not configured |
| Accessibility script | not configured |

## Paths

| Item | Path |
|------|------|
| App root | `app/` |
| Components | `app/src/components/` |
| Screens | `app/src/app/` |
| Tokens | `app/src/app/globals.css` |
| Storybook | n/a |

## Docker

| Service | Workdir |
|---------|---------|
| `app` | `/app` |

## Design references

- UI session: `.work.ui/`
- Screen SPECs: `.work.ui/screens/` (none yet)
- Framework standards: `$AI_UI_SOURCE/standards/` (`AI_UI_SOURCE` in `.cursorrules`)
