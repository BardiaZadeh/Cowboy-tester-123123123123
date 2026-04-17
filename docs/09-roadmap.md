# 09 — Roadmap

A staged plan to ship the fastest STR inbox, validate with real
operators, and compound the skim-layer advantage into a defensible
position.

## Phase 0 — Planning (this branch)

**Goal:** shared understanding, no code yet.

- [x] Wipe repo, reset.
- [x] Market + tech research (PMS landscape, sync engines, AI layer).
- [x] Architecture + tech stack docs.
- [x] Data model.
- [x] Performance plan.
- [x] AI layer spec.
- [x] UI/UX spec.
- [ ] Answer open questions (see [10-open-questions.md](10-open-questions.md)).
- [ ] Pick codename (currently "the app").
- [ ] Lock phase-1 PMS (recommend: Hostaway first because it's
      self-serve; Hospitable and Guesty follow).

**Exit**: owner approves the stack + open-question answers.
**Duration**: ~1 week from here.

---

## Phase 1 — MVP (6–8 weeks from kickoff)

**Goal:** one operator with 50+ Hostaway properties can use the product
as their primary inbox every day. Speed must measurably beat Hostaway's
own app.

**In scope**:

- Expo universal app shell (iOS, Android, macOS, web PWA) — one codebase.
- Auth + org + membership (Clerk).
- Hostaway integration — webhook ingest, poll reconcile, normalize,
  outbound send.
- Core data model in Neon Postgres.
- Zero (or PowerSync fallback) sync engine end-to-end.
- Home screen card grid with AI summary + sentiment dot + unread badge +
  channel icon + cover photo.
- Conversation list screen with filters.
- Chat screen with text + image send, optimistic local echo, status
  indicators.
- ⓘ info panel with reservation + guest contact + property basics.
- Settings: org, integrations, notifications.
- Push notifications (Expo Push) for unread messages.
- Basic observability (Sentry, PostHog, Axiom).

**Out of scope**:

- Teams / multi-agent.
- Saved replies.
- Labels.
- Map view.
- Voice/video attachments beyond display.
- Advanced search.
- Other PMSs (Hospitable and Guesty follow in Phase 1.5).

**Success metrics**:

- p95 tap-to-paint &lt; 100ms on iPhone 12.
- Cold start &lt; 2.5s.
- End-to-end inbound message latency (Hostaway webhook → card update):
  p95 &lt; 5s.
- One design partner uses it daily for 14 days without rage-quitting
  back to Hostaway.

**Risks**:

- Zero's React Native SDK isn't stable enough → PowerSync fallback.
  Mitigation: start the integration scaffold with an adapter interface
  so we can swap in a week.
- AI summary quality dips on edge cases → ship with a "show last 3
  messages" affordance so operators can verify.
- Hostaway webhook delivery gaps → safety poller already planned.

---

## Phase 1.5 — Expand PMS coverage (weeks 8–14)

**Goal:** any operator on the top-3 PMSs can install.

- Hospitable integration.
- Guesty Open API integration.
- Operator-facing connection flow polish (&lt;5 min setup).
- Side-by-side PMS support for operators running two.
- First payment: billing via Stripe, per-seat + per-listing hybrid
  pricing.
- Onboarding flow: connect PMS → see progress bar → first card
  within 30 seconds.
- Basic analytics: unread/resolved counts, response time.

**Exit**: paying customers on all three PMSs; pricing validated.

---

## Phase 2 — Depth & teams (weeks 14–24)

**Goal:** serious operators (50+ properties, multiple agents) choose us
over Hostaway/Guesty inboxes.

- Teams: users, roles, assignment, mentions.
- Saved replies + keyboard shortcuts on macOS/web.
- Labels / tags on conversations.
- Rules engine (non-AI): auto-assign, auto-label based on simple
  triggers (channel, property group, keywords).
- Reactions on messages.
- Multi-device read sync + "typing on another device".
- OwnerRez + Hostfully integrations (Phase-2 PMS tier).
- Enhanced search (Postgres full-text).
- Audit log.
- Per-integration sync health page.

**Exit**: 50+ paying orgs; NPS ≥ 60 from beta cohort.

---

## Phase 3 — Skim layer depth & polish (weeks 24–36)

**Goal:** the skim layer becomes a reason operators switch stacks.

- Map view (properties as pins by sentiment).
- Timeline view (today's check-ins/outs).
- Custom saved views ("Red today", "Check-outs this morning").
- "Why this summary?" affordance.
- Per-property health history (past 30 days of sentiment).
- Insights: "Property X has been yellow 3× this week — attention".
- Smoobu + iGMS integrations.
- Stripe billing sophistication: tiers, annual discounts.
- Referral program (operators talk).

---

## Phase 4 — v2 experiments (weeks 36+)

Opt-in experiments. Ship what works, kill what doesn't.

- **AI drafts (operator-in-the-loop only)** — pre-filled reply boxes that
  the operator reviews and sends. Never auto-send.
- **Voice note transcription** — guest voice messages to text.
- **Semantic search** ("find all messages about broken dishwashers").
- **Cross-property intel** — "3 guests in the past month mentioned the
  sidewalk light is out at Sunset Villa."
- **Translation** — realtime inbound/outbound translation for hosts
  renting to international guests.
- **Apple Watch + widget surface** — glanceable sentiment counts.

## Go-to-market plan

**Design partner phase** (Phase 1):

- Recruit 5 operators, 50-150 properties each, 1 per PMS target.
- Free during beta, 50% off forever for case-study rights.
- Slack channel, weekly 1:1s, aggressive feedback loop.

**Beta waitlist** (Phase 1.5):

- Landing page early: show the card grid screenshot + "we ship speed".
- Reddit r/airbnb_hosts, r/ShortTermRentals, BiggerPockets — post
  comparison videos against Hostaway/Guesty.
- Hostaway/Guesty users complaining on public reviews get a personal DM.

**Launch** (Phase 2):

- ProductHunt + Indie Hackers.
- Guest post on The Host Report, Get Paid For Your Pad, STR-adjacent
  podcasts.
- Partnership outreach to PMS directories (PMSs will list us; we sit on
  top, not compete).

**Pricing at launch** (see [01-market-research.md](01-market-research.md)
for benchmarks):

- **Starter** (1-10 listings) — $49/mo flat.
- **Pro** (11-50 listings) — $149/mo flat.
- **Operator** (51-200 listings) — $349/mo flat.
- **Enterprise** (200+) — custom, starts ~$4/listing/mo.
- 14-day free trial. No credit card required until day-7 reminder.

## Non-goals for the first 18 months

- **No white-label.** We keep the brand.
- **No resell motion.** No affiliate reselling to agencies.
- **No international-first.** English-only UI in v1, i18n arrives with
  first non-EN-speaking paying operator.
- **No standalone web app (only).** Native apps are the thesis. Web PWA
  is nice-to-have not lead.
- **No API for operators.** Save that engineering energy until there's
  demand.

## When do we pivot or sunset?

**Kill criteria** (after 6 months of paid):

- Fewer than 20 paying orgs at $150+ ARPU.
- NPS &lt; 30 from active users.
- &gt;50% churn within 3 months.

If any two of those, we reassess. The market is real; the execution bar
is high; we'll know in 6 months if we're on it.
