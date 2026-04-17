# 10 — Open Questions

Decisions that need your input before we write code. Grouped by urgency.

## 🔴 Blocks Phase 1 kickoff

### Q1. Codename / product name

Repo is `Cowboy-tester-123123123123`. You said keep the repo name. But
we need a **product codename** for the app itself (app icon label,
package names, domain, etc.).

Candidates (no attachment — pick or propose your own):

- **Skim** — after the hero feature.
- **Perch** — a place you watch your portfolio from.
- **Lighthouse** — operators scanning properties like a lighthouse sweep.
- **Cove** — calm inbox, small and focused.
- **Bunker** — ops-flavored, no-nonsense.
- **Loom** — threads woven together.
- **Dispatch** — operator / command feel.
- **Concierge** — on-brand but crowded namespace.

We'll need a matching domain and brand direction. Name first, design
language follows.

### Q2. First PMS to ship

Recommendation: **Hostaway**. Self-serve key, strongest public API, well-
documented webhooks, very public slowness complaints (clear positioning
proof).

Alternatives:

- **Hospitable** — cleaner API design but OAuth partner approval adds a
  week of calendar time.
- **Guesty** — biggest customer base; their own inbox is the loudest
  complaint, so the demo lands hardest. But API access differs by plan.

Which do you want first? (We can do all three in Phase 1.5, but we ship
the MVP against one to keep scope tight.)

### Q3. Launch pricing strategy

Recommendation: flat-tier ($49 / $149 / $349 / custom) with a 14-day
free trial. Reasoning in [09-roadmap.md](09-roadmap.md).

Alternative: per-listing ($3-5/listing/mo). Maps cleanly to value but
makes the ceiling feel higher; scares small operators off early.

Or: freemium (first 5 listings free). Best for adoption, worst for
revenue predictability.

### Q4. Auth vendor — Clerk vs WorkOS

**Clerk** — best DX, great org/team primitives, priced reasonably for
startups. We recommend this.

**WorkOS** — better for enterprise (SSO, SCIM from day one). Only
matters if we're selling to 500+ property operators who need SSO
early — possible in STR but not typical.

Pick Clerk unless you already sense enterprise / SSO will drive early
deals.

### Q5. Data residency / EU customers

Are any design-partner operators EU-based? If yes we need:

- EU-located Neon region + EU-located R2 bucket.
- DPA doc ready at launch.
- Clarity on whether message content crosses to Anthropic (US).

If no EU operators in beta, default US-only and revisit.

---

## 🟡 Blocks Phase 1 launch (not kickoff)

### Q6. Sentiment color-blind defaults

Default color semantics: green/yellow/red. Roughly 8% of men are
red-green color blind. Options:

- Keep dots; add shape variation (circle / triangle / diamond) as
  default not opt-in.
- Use icons instead of dots (✓ / ⚠ / ! ).
- Keep dots, optional shape toggle in settings (current spec).

Recommend we ship the optional toggle in v1 and audit with design
partners.

### Q7. Notification granularity

Should red-sentiment cards trigger a different push sound / channel
than yellow? Could be very useful for on-call operators; could also be
annoying. Default: off; per-user setting in onboarding.

### Q8. Billing integration — Stripe or Lago/Paddle?

Stripe is fine for simple flat-tier. Lago for complex per-listing +
usage metering. Recommend **Stripe** in Phase 1.5, revisit if pricing
model gets hairy.

### Q9. Multi-PMS accounts per org

Some large operators run two PMSs (migrating, or using one per
portfolio). Should one org allow multiple integrations of the **same
type** (e.g., two Hostaway accounts)?

Data model supports it. UX is the question: how do we show the same
property listed in two PMSs? Recommend we allow it but only surface
when an operator hits the edge — not in the first-run UX.

### Q10. Mobile-first or desktop-first operator personas

Our research suggests both: phone for glance + chat, desktop for
batch/keyboard-driven work. Who do we optimize for first in Phase 1?

Recommend **mobile-first** for MVP — it's where the "feels slow"
complaint is loudest, and shipping keyboard shortcuts is a Phase 2
item anyway.

---

## 🟢 Nice to resolve, not blocking

### Q11. Team size / contractor model

Who builds this? Solo? Small team? Contractor shop for design /
mobile? This changes the velocity estimates in
[09-roadmap.md](09-roadmap.md).

### Q12. Open source any components?

The PMS normalizer layer could be a decent OSS contribution (helps
other devs integrate with STR PMSs, sits above product). Not urgent;
flag for post-Phase-2.

### Q13. Card alt-layouts — which to ship in v1?

Spec calls for card grid + stack list in v1. Map view, timeline, saved
views deferred to Phase 3. OK to defer?

### Q14. AI regen budget cap

Do we want a soft cap per org/day as a cost guardrail early on? E.g.
5000 regens/day/org. Protects margin at small scale; revisit at
bigger scale.

### Q15. Voice / video attachment support at launch

Incoming: we must display them (Airbnb etc. let guests send). Outgoing:
voice record is a nice touch, video is rare. Recommend inbound-only in
v1; outbound voice in Phase 2.

### Q16. Internationalization

English-only v1. When first non-English paying operator arrives, we
i18n the UI. Summary prompt and regex safety list already multilingual-
aware in spec. OK?

### Q17. Analytics for operators

Light response-time metrics in Phase 1.5 (vanity: "avg response 12
min"). Deeper analytics Phase 3. OK to defer?

---

## The shortest path to shipping

If answering all 17 is overwhelming, answer these **four** and we're
unblocked for Phase 1:

1. **Codename** (Q1)
2. **First PMS** (Q2) — Hostaway unless you say otherwise
3. **Auth vendor** (Q4) — Clerk unless you need enterprise SSO
4. **Mobile-first or desktop-first for MVP** (Q10) — recommend mobile

The rest we can answer as we build.
