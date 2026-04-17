# CLAUDE.md

Guidance for future Claude Code sessions working on this repo.

## What this is

A new product: **the fastest unified messaging inbox for short-term
rental operators**. Sits on top of existing PMSs (Hostaway, Hospitable,
Guesty, etc.). Competes on speed and the property-card skim layer, not
AI auto-replies.

**The positioning:** "the fastest inbox for serious operators." Not an
AI responder (that market is crowded). Not a PMS replacement. An
add-on inbox that plugs into whatever PMS the operator already uses.

## Read before coding

The full plan is in `docs/`. Read in order:

1. `docs/00-vision.md` — what and why
2. `docs/01-market-research.md` — PMS + competitor facts
3. `docs/02-architecture.md` — system overview
4. `docs/03-tech-stack.md` — every pick with rationale
5. `docs/04-data-model.md` — canonical schema
6. `docs/05-performance.md` — the perf targets (non-negotiable)
7. `docs/06-pms-integrations.md` — phase-ordered integration plan
8. `docs/07-ai-layer.md` — the narrow AI scope
9. `docs/08-ui-ux.md` — screens, interactions, visual language
10. `docs/09-roadmap.md` — phases
11. `docs/10-open-questions.md` — decisions not yet made

## Non-negotiables

- **Speed.** p95 tap-to-paint &lt; 100ms. Everything else is details.
- **No AI auto-replies.** The AI does exactly one thing: the
  one-sentence card summary + sentiment + urgency. That's it.
- **Local-first.** Clients render from on-device SQLite via the sync
  engine. Network never sits between tap and paint.
- **One codebase.** Expo + Expo Router + react-native-macos ships
  iOS/Android/macOS/web.

## Stack at a glance

```
Client:   Expo + Expo Router + react-native-macos
Lists:    LegendList (chat) · FlashList (cards) · TanStack Virtual (web)
State:    Rocicorp Zero (SQLite + IVM)     [fallback: PowerSync]
KV:       MMKV          Images: expo-image      Anim: Reanimated 3
Edge:     Cloudflare Workers + Durable Objects (presence)
DB:       Neon Postgres
Jobs:     Inngest
Auth:     Clerk (recommended) or WorkOS
AI:       Claude Haiku 4.5 with prompt caching + regex safety pre-scan
Media:    Cloudflare R2 / Tigris
Obs:      Sentry · PostHog · Axiom
```

## Branch & commit conventions

- Development branch for planning phase:
  `claude/plan-app-architecture-UVf36`
- Feature branches off `main` once we start implementation.
- Conventional-ish commits. Keep messages concrete.
- Never push to `main` directly; PRs only once code exists.
- Pre-commit hooks not set up yet — do it when the first package
  lands.

## What not to do without asking

- Rename the repo (owner said keep current name).
- Change the product positioning ("speed + skim, not AI responder").
- Add AI auto-reply functionality without explicit user approval.
- Add a PMS to scope that isn't in `docs/06-pms-integrations.md`.
- Introduce a new major dependency outside `docs/03-tech-stack.md`.

## Status

Phase 0 (planning) is complete on this branch. Phase 1 (MVP) has not
started. Open questions in `docs/10-open-questions.md` must be
resolved before code.
