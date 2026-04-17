# The Fastest Inbox for Serious STR Operators

> A blazing-fast, unified messaging inbox that sits on top of your existing PMS
> (Hostaway, Guesty, Hospitable, etc.) and gives you an iMessage-grade chat
> experience plus a property-card **skim layer** so 50–200+ property operators
> can see what's happening across their portfolio in seconds.

**We are not another AI responder.** That market is crowded and commoditized.
We compete on **speed + skim**: the fastest inbox you can use and a one-sentence
per-property summary so you know where to spend your next minute of attention.

---

## What this repo is (right now)

This branch (`claude/plan-app-architecture-UVf36`) is the **planning phase**.
No code yet. The `docs/` folder contains the full technical plan, grounded in
research on PMS APIs, competitor pain points, and 2026 local-first sync tech.

## Read in this order

| # | Doc | What it covers |
|---|---|---|
| 00 | [Vision & positioning](docs/00-vision.md) | What we're building, for whom, and why the skim layer is the hero |
| 01 | [Market research](docs/01-market-research.md) | PMS landscape, competitor UX pain, pricing benchmarks |
| 02 | [System architecture](docs/02-architecture.md) | End-to-end data flow, components, sequence diagrams |
| 03 | [Tech stack](docs/03-tech-stack.md) | Every pick, with rationale and rejected alternatives |
| 04 | [Data model](docs/04-data-model.md) | Core entities, normalized schema, indexes |
| 05 | [Performance plan](docs/05-performance.md) | How we deliver &lt;50ms perceived latency at 100+ properties |
| 06 | [PMS integrations](docs/06-pms-integrations.md) | Which PMSs, phase order, auth, webhooks, rate limits |
| 07 | [AI summary layer](docs/07-ai-layer.md) | Model choice, prompt, cost, urgency detection |
| 08 | [UI/UX spec](docs/08-ui-ux.md) | Card grid, chat, info panel, keyboard shortcuts |
| 09 | [Roadmap](docs/09-roadmap.md) | MVP → v1 → v2, go-to-market, pricing |
| 10 | [Open questions](docs/10-open-questions.md) | Decisions that need your input before we build |

## The one-paragraph pitch

You have 50–200 short-term rentals across Airbnb, Vrbo, Booking, direct. Your
PMS (Hostaway/Guesty/Hospitable) technically shows all your messages in one
place — but the app is slow, the mobile experience is laggy, the list is
overwhelming, and you can't tell at a glance which property needs you right
now. Our app plugs into your PMS read/write API, renders from a local SQLite
cache so every interaction feels instant, and shows you a grid of property
cards with a one-sentence AI summary and a green/yellow/red sentiment dot. Tap
a card, jump straight into a native-feel chat. Tap **ⓘ**, see reservation and
guest contact info. That's it. It's the inbox you wish Hostaway was.

## Target stack (summary)

```
Client:   Expo + Expo Router + react-native-macos  (iOS, Android, macOS, web PWA)
Lists:    LegendList (chat) · FlashList (cards) · TanStack Virtual (web)
State:    Rocicorp Zero (local SQLite + IVM, reactive queries)  [fallback: PowerSync]
KV:       MMKV           Images: expo-image       Animations: Reanimated 3
Edge:     Cloudflare Workers + Durable Objects (presence, typing)
DB:       Neon Postgres  (HTTP driver, branching)
AI:       Claude Haiku 4.5 with prompt caching + regex safety pre-scan
Queue:    Inngest (PMS webhooks, AI regen jobs)
Auth:     Clerk or WorkOS (SSO, orgs/teams)
```

See [docs/03-tech-stack.md](docs/03-tech-stack.md) for the full rationale.

## Status

- **Phase 0 — Planning**: in progress (this branch)
- **Phase 1 — MVP prototype**: not started
- **Phase 2 — Private beta with 5 design partners**: not started

## Next actions (for you)

1. Read [docs/10-open-questions.md](docs/10-open-questions.md) and answer the
   handful of questions that gate implementation (codename, pricing, first
   PMS target, etc.).
2. Approve the stack in [docs/03-tech-stack.md](docs/03-tech-stack.md) or
   redirect.
3. Give us the first 2-3 PMS API sandbox credentials so we can prove the
   ingest layer end-to-end before building UI.
