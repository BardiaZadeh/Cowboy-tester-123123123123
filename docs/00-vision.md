# 00 — Vision &amp; Positioning

## The thesis in one line

**The fastest inbox for serious STR operators, with a property-card skim
layer that makes a 100-property portfolio feel manageable.**

## The pain (validated by research)

Every major STR PMS has a messaging inbox. Every one of them has public
complaints about speed, reliability, and portfolio-level UX.

- **Hostaway** shipped a "65% faster inbox" backend fix in **June 2025** —
  that's the vendor itself admitting it was slow. Users still report
  "Failed to Fetch" errors, mobile lag, missed notifications.
- **Guesty** reviews describe it as "extremely slow on messages,"
  "constantly crashes," "takes 24h to reply on mobile."
- **Hospitable** users report the product "works slowly once you have
  more than 10 listings" and sync breaks multiple times per month.
- **Lodgify** has had full inbox outages documented on their own
  status page.

See [01-market-research.md](01-market-research.md) for the full set of
quotes and sources.

**The demand is proven**: unified inbox + faster replies are features the
incumbents themselves are selling against each other. We don't have to
create demand. We have to execute better.

## Why not just build another AI responder?

Enso Connect, HostAI, Besty AI, Hostify, and Hospitable's own AI already
play that game. It's crowded. It's a race to the bottom on reply accuracy
and it's capped by how much of your guest communication you're willing to
automate (operators we respect automate little).

**Our angle is sharper and more defensible:** incumbents compete on
"AI replies." We compete on "you will never again wait for your inbox to
load." That's a product quality play, not a feature checklist play.
Product quality is harder to copy than a new LLM call.

## The hero feature: the skim layer

A grid of property cards, one per house, each showing:

- Property nickname + thumbnail
- **One AI-generated sentence** describing the current state
  - *"Check-in smooth, guest settled"*
  - *"Guest reporting ceiling leak, needs response now"*
  - *"Cleaner running late, arrival in 2 hours"*
- A **sentiment dot**: green (all good), yellow (friction), red (urgent)
- Current reservation status, nights remaining, channel icon
- Unread count (if any)

Tap a card → chat. Long-press card → info panel. Swipe → quick actions
(snooze, mark resolved, assign to teammate).

**Why this is defensible:** no competitor ships this today. Hostfully has
a "bird's-eye" tile dashboard. Hostaway has filters on the conversation
list. Neither gives you the "scan 50 properties in 10 seconds" UX this
card grid does. It's a product design insight, and it's the thing users
will remember.

Even for a 2-property operator, the card grid collapses to two cards and
still feels good. It doesn't break at the low end.

## Ideal customer profile

- **Sweet spot**: operators with **50–200 properties** managing across
  Airbnb, Vrbo, Booking.com, direct.
- **Already run a PMS** (Hostaway, Guesty, Hospitable, OwnerRez). We
  don't replace it, we sit on top of it.
- **Already pay for tools** (PriceLabs $30-80/mo, Breezeway $20/unit/mo,
  Enso $160+/mo). Budget is not the objection; friction is.
- **Also works for** 2-50 property operators — they get the same speed,
  less of the skim-layer benefit, but the UX still wins.

## What we are not

- **Not a PMS.** We don't own listings, calendars, pricing, bookings.
- **Not an AI responder.** We don't auto-reply. If we add AI-suggested
  drafts later (v2), they're operator-in-the-loop only.
- **Not a CRM.** Guest records live in the PMS. We cache what we need
  for the inbox view.
- **Not an ops/cleaning tool.** Breezeway, Turno, etc. own that.

This scoping matters. It's what makes us shippable as an *add-on* the
operator installs in 15 minutes, not a platform migration.

## Competitive landscape (one-screen summary)

| Tool | Play | Speed | Skim UX | Where we win |
|---|---|---|---|---|
| Hostaway inbox | PMS-native | Slow (they admit it) | None | Speed, skim |
| Guesty inbox | PMS-native | Slow | None | Speed, skim |
| Hospitable inbox | PMS-native + AI | Degrades &gt;10 units | None | Speed at scale, skim |
| Enso Connect | AI add-on | OK | None | Skim, speed, price |
| HostAI | AI add-on | OK | None | Skim, speed |
| Breezeway | Ops add-on | OK | Task-centric, not inbox | Different lane |

We sit in the "add-on inbox" lane that nobody owns well today.

## Success metrics for this product

1. **Perceived latency**: p95 of every tap &lt; 100ms. p99 &lt; 250ms.
2. **Inbox open to first useful action** (reading a summary): &lt; 1 second
   from cold start, instant from warm.
3. **"This feels different" reaction** on first card-grid view. We will
   know when we've shipped it.
4. **Time saved per operator per day**: target 30–60 minutes for a
   100-property operator (self-reported baseline vs. our app).

## The one-sentence vision

> *Open the app. Scan 100 properties in 10 seconds. Tap the one red dot.
> Reply. Done.*
