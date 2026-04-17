# 01 — Market Research

All findings below are sourced. This is the evidence base; downstream docs
assume it.

## 1. PMS integration landscape

Ranked by **self-serve friendliness** for our use case (inbox-over-PMS):

| PMS | Public API | Messaging + webhooks | Access | Priority |
|---|---|---|---|---|
| **Hostaway** | Yes | `/conversations`, `/messages`, `new message received` webhook, Unified Webhooks | Self-serve (Account + Secret Key via dashboard) | **Phase 1** |
| **Hospitable** (ex-Smartbnb) | Yes (v2 Public API) | `message.created` webhook, messages API | Developer portal, OAuth partner app | **Phase 1** |
| **Guesty** | Yes (Open API) | `/communication/conversations`, `reservation.messageReceived/Sent` webhooks | Self-serve on paid plans; Marketplace track for partners | **Phase 1** |
| **OwnerRez** | Yes (OAuth) | Thread webhooks — **messaging API is partner-gated** (email required) | OAuth self-serve; messaging requires signed partner agreement | **Phase 2** |
| **Hostfully** | Yes (v3.2) | `NEW_INBOX_MESSAGE` webhook | Self-serve, contact api@hostfully.com | **Phase 2** |
| **Smoobu** | Yes (REST) | `/api/threads` + webhook events | Self-serve API key | **Phase 2** |
| **iGMS** (AirGMS) | Yes | New-message webhooks | Registration via support@igms.com | **Phase 2** |
| **Lodgify** | Yes (key-based) | Reservations/listings only; **no first-class inbox read/write** | Self-serve | **Phase 3 / skip** |
| **Uplisting** | Invite-only | **No messaging endpoints** in public API | Email gated | Skip for now |
| **Tokeet** | Partner API only | Messaging is partner-gated | BD contact | Skip for now |
| **RentalReady** | No public dev portal | Unknown | BD only | Skip |

**Reference list — what PriceLabs connects to:** 161 PMS integrations as of
2025 ([source](https://www.thehostreport.com/news/pricelabs-hits-161-pms-integrations)).
Serious-operator PMSs outside the top 11 include Track, Streamline, Escapia,
Barefoot, BookingSync, Beds24, Hostify, Rentals United, Avantio — all
candidates for later phases.

**Conclusion:** Phase 1 targets **Hostaway + Hospitable + Guesty**. These
three cover the 50-200-property operator tier, have self-serve or
light-approval access, and all expose messaging + webhooks.

## 2. Direct OTA messaging access

Short answer: **you cannot build this directly on Airbnb/Vrbo/Booking.** You
go through the PMS.

- **Airbnb Partner API** exists and covers messaging, but is **closed /
  invite-only as of 2026** — Airbnb approaches partners, does not accept
  applications ([partner portal](https://developer.withairbnb.com/)).
- **Booking.com Messaging API** — only for existing Connectivity Partners
  ([docs](https://developers.booking.com/connectivity/docs/messaging-api/understanding-the-messaging-api)).
- **Vrbo/Expedia** has a Messaging API for PMSCs but integrators routinely
  fall back to email-send because Vrbo host-conversation coverage is
  patchy ([Hostaway Vrbo msg flow](https://support.hostaway.com/hc/en-us/articles/9996470461979-Vrbo-Messaging-API-Flow)).

**Implication:** our moat is deeper PMS integration, not OTA integration.
Even if Airbnb opened its Partner API tomorrow, a PMS-first wedge gets us
shipping today.

## 3. Competitor inbox pain points (from reviews)

Quotes paraphrased from G2, Capterra, Trustpilot, BiggerPockets, Reddit.

**Hostaway**
- "messaging features are laggy"
- Notification delivery issues
- Vrbo messaging failures
- "Failed to Fetch" errors in the inbox
- Mobile app is noticeably worse than desktop
- **Hostaway themselves announced a "65% faster inbox" in June 2025** —
  the tell that it was too slow

**Guesty**
- "extremely slow on messages"
- "takes 24h to reply" on mobile
- "constantly crashes"
- Slow reservation-switching
- Long-standing unfixed bugs
- Vrbo sync failures causing near-double-bookings

**Hospitable**
- "Works slowly once you have more than 10 listings"
- Sync broke 3× per month causing overbookings
- 12h+ support response
- AI messaging is praised, inbox UX is not

**Lodgify**
- Full inbox outages documented on their own status page
- Mobile app logouts
- Vrbo sync delays
- Slow bug fixes

**What users consistently wish for**
- iMessage/WhatsApp-grade speed
- Better keyboard shortcuts
- Real push notifications
- Reliable Vrbo/Booking sync
- Faster property-switching
- Saved replies
- Message search that actually works
- Portfolio-level view, not just a conversation list

## 4. Prior art for the "skim layer"

There is **very little**. This is the gap we exploit.

Incumbents surface cross-portfolio state via:

- **KPI dashboards** — Hostfully's Key Data dashboard, Hostaway's
  "bird's-eye view" (occupancy/ADR/RevPar tiles). These are finance
  dashboards, not operational-state skims.
- **Filtered conversation lists** — Hostaway, Hostify, OwnerRez, Lodgify,
  Enso Connect. Still list-centric.
- **Ops-overlay tools** — Breezeway, Turno, Enso Connect, HostAI. Task- or
  automation-centric, not "here's what's happening" in one sentence.

**The property-card skim layer (cards, sentiment dot, one-sentence AI
summary) is not shipped by any competitor we found.** This is our
defensible product-design move.

## 5. Pricing benchmarks

What your target operator is already paying:

| Tool | Entry price | Model |
|---|---|---|
| Hostaway | ~$20–40/listing/mo + $100-500 setup | Custom, sales-led |
| Guesty | $27-39/listing (1-3 units); custom at scale | Per-listing, opaque at scale |
| Hospitable | $29–40/mo entry, declining per property | Per-property |
| OwnerRez | $40/mo for 1, $55 for 2 | Sliding scale |
| Lodgify | $16–59/listing/mo + 1.9% booking fee | Per-listing |
| Enso Connect (AI inbox add-on) | **$160+/mo** | Flat/tiered |
| Breezeway (ops add-on) | $19.99/property/mo (≤4) | Per-property |
| PriceLabs (pricing add-on) | $19.99/listing/mo | Per-listing, declining |

A 50-200-property operator is already spending **$1,000–$8,000/mo** on PMS,
plus $100-500/mo each on 2-5 add-on tools. Adding a $150-500/mo inbox
upgrade to that stack is a small ask.

**Our target pricing band:** $3–8/listing/mo, or flat tiers at $149, $299,
$499/mo for the 10/50/200-listing bands. Cheap enough to expense against
one avoided bad review; in-line with Enso/Breezeway; leaves room to add a
"Teams" tier later.

## 6. Known gaps in research

Flagging where we didn't find clean public answers:

- **RentalReady** has no discoverable public developer portal.
- **Lodgify**'s inbox read/write endpoints aren't in their public docs
  (they may not expose them at all).
- **Airbnb Partner API** current application status beyond "closed /
  invite-only."
- **Exact PriceLabs PMS list** — the integrations page returned 403 on
  fetch; press coverage and the KB confirm 161 total but the canonical
  list wasn't captured in this session.

## Sources

- Hostaway: [API docs](https://api.hostaway.com/documentation), [webhooks](https://support.hostaway.com/hc/en-us/articles/360009022653-Using-Hostaway-Web-hooks), [messages API](https://support.hostaway.com/hc/en-us/articles/360047965893-Hostaway-Public-API-Messages-API-update)
- Guesty: [Open API](https://open-api-docs.guesty.com/), [message webhooks](https://open-api-docs.guesty.com/docs/webhooks-messages)
- Hospitable: [developer portal](https://developer.hospitable.com/), [webhooks](https://help.hospitable.com/en/articles/10008203-webhooks-for-reservations-properties-messages-and-reviews)
- OwnerRez: [webhooks](https://www.ownerrez.com/support/articles/api-webhooks), [sandbox messaging](https://www.ownerrez.com/support/articles/api-sandbox-messaging)
- Lodgify: [docs](https://docs.lodgify.com/docs/getting-started-1), [status page](https://status.lodgify.com/)
- Hostfully: [dev hub](https://dev.hostfully.com/)
- Smoobu: [docs](https://docs.smoobu.com/)
- iGMS: [webhooks](https://www.igms.com/docs/airgms-api/webhooks.html)
- Uplisting: [API](https://support.uplisting.io/docs/api)
- Tokeet: [API](https://apidocs.tokeet.com/)
- OTA APIs: [Airbnb partner](https://developer.withairbnb.com/), [Booking Messaging](https://developers.booking.com/connectivity/docs/messaging-api/understanding-the-messaging-api), [Vrbo/Expedia Rapid](https://developers.expediagroup.com/docs/products/rapid/lodging/vacation-rentals/vrbo-integration-guide)
- Reviews: [Guesty G2](https://www.g2.com/products/guesty/reviews), [Hostaway Capterra](https://www.capterra.com/p/152433/Hostaway/reviews/), [Hospitable G2](https://www.g2.com/products/hospitable-com/reviews), [BiggerPockets Guesty thread](https://www.biggerpockets.com/forums/530/topics/1109321-guesty-for-hosts-frustrations), [Lodgify status incident](https://status.lodgify.com/incidents/01J940Z0RYVERPBFCANAKG8PZ4)
- Competitors: [Enso Connect](https://ensoconnect.com/), [Breezeway](https://www.breezeway.io/blog/guest-messaging-software), [Hostify](https://hostify.com/features/inbox), [HostAI](https://gethostai.com/)
- PriceLabs integrations: [161 milestone](https://www.thehostreport.com/news/pricelabs-hits-161-pms-integrations)
- Pricing: [Hostaway](https://www.hostaway.com/pricing/), [Guesty](https://www.guesty.com/pricing/), [Lodgify](https://get.lodgify.com/pricing)
