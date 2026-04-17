# 06 — PMS Integrations

Concrete plan per PMS, in phase order.

## Phase gate: pick integrations by friction × coverage

We order by **self-serve friendliness** (can we ship without a BD call?)
and **customer coverage** (how many target operators does it unlock?).

## Phase 1 — Ship with these three

### Hostaway

- **Status**: public API, self-serve key generation in-dashboard.
- **Auth**: Account ID + Secret Key → exchange for Bearer token.
  Long-lived, not OAuth.
- **Scope of what we use**:
  - `GET /listings` → properties
  - `GET /reservations` (+ filters) → reservations
  - `GET /conversations` + `GET /messages` → threads & messages
  - `POST /messages` → send outbound
  - **Webhooks**: Unified Webhooks, subscribe to `new message received`,
    `reservation created/updated`, `review posted`
- **Rate limits**: documented per-key; we'll page with server-side
  cursors and respect 429s via Inngest retry policy.
- **Quirks / gotchas**:
  - Users have reported `new message received` webhook delivery gaps —
    we run a 5-minute safety poll alongside.
  - Vrbo message flow is indirect (see Hostaway's Vrbo flow doc); we'll
    route per Hostaway's normalized thread model and surface channel
    icons from metadata.
- **Dev resources**:
  - [API docs](https://api.hostaway.com/documentation)
  - [Webhooks guide](https://support.hostaway.com/hc/en-us/articles/360009022653-Using-Hostaway-Web-hooks)
  - [Messages API update](https://support.hostaway.com/hc/en-us/articles/360047965893-Hostaway-Public-API-Messages-API-update)
  - [Vrbo messaging flow](https://support.hostaway.com/hc/en-us/articles/9996470461979-Vrbo-Messaging-API-Flow)
- **Time to integrate estimate**: 2–3 weeks for end-to-end read/write + webhooks + normalization.

### Hospitable (formerly Smartbnb)

- **Status**: public Developer API (v2); OAuth partner app.
- **Auth**: OAuth 2.0 (partner app). Apply via developer portal.
- **Scope**:
  - Properties, reservations, messages endpoints.
  - **Webhooks**: `message.created` (guest & host), reservation events, review events.
  - Historical message retrieval limited beyond 12h — we use webhooks as
    primary source of truth for new messages, and the messages API for
    initial backfill only.
- **Quirks**:
  - OAuth app approval can take days. Start early.
  - Good docs, clean API, strong webhook design.
- **Dev resources**:
  - [Developer portal](https://developer.hospitable.com/)
  - [Webhook docs](https://help.hospitable.com/en/articles/10008203-webhooks-for-reservations-properties-messages-and-reviews)
- **Time to integrate**: 2 weeks after OAuth approval.

### Guesty

- **Status**: Open API (REST), public docs, self-serve on paid Guesty plans.
- **Auth**: Client credentials OAuth2.
- **Scope**:
  - `GET /listings`, `GET /reservations`
  - `GET /communication/conversations`, `GET /communication/conversations/{id}/messages`
  - `POST /communication/conversations/{id}/messages`
  - **Webhooks**: `reservation.messageReceived`, `reservation.messageSent`, reservation events
- **Quirks**:
  - API access can differ between "Guesty For Hosts" (small) and
    "Guesty" (pro) — some endpoints behind plan gates. Document this
    during onboarding.
  - Marketplace/Channel track is separate from general Open API.
  - Review quotes indicate Guesty's own messaging UX is slow — we have
    a deep advantage once integrated.
- **Dev resources**:
  - [Open API root](https://open-api-docs.guesty.com/)
  - [Message webhooks](https://open-api-docs.guesty.com/docs/webhooks-messages)
- **Time to integrate**: 2–3 weeks.

### Phase-1 exit criteria

- End-to-end flow proven on all three: webhook → Postgres → Zero
  → client paint → outbound send → PMS ack.
- Canonical schema validated against three different PMS message shapes.
- At least one design-partner operator in beta on each integration.
- Ingest lag p95 &lt; 5s from webhook to client paint.

## Phase 2 — Next to add (est. 2-3 months post-launch)

### OwnerRez

- OAuth self-serve for read; **messaging API requires a signed partner
  agreement** (email partnerhelp@ownerrez.com).
- Plan: start the partner paperwork in Phase 1 so it's ready when we
  implement.
- [API/webhooks](https://www.ownerrez.com/support/articles/api-webhooks)
  · [sandbox messaging](https://www.ownerrez.com/support/articles/api-sandbox-messaging)

### Hostfully

- v3.2 API, self-serve with `api@hostfully.com` contact.
- Webhook: `NEW_INBOX_MESSAGE`. Thread-per-reservation model.
- [dev.hostfully.com](https://dev.hostfully.com/)

### Smoobu

- REST API, self-serve API key.
- `/api/threads` + webhook events.
- [docs.smoobu.com](https://docs.smoobu.com/)

### iGMS

- API access via emailing `support@igms.com`.
- New-message webhooks per thread.
- [AirGMS API webhooks](https://www.igms.com/docs/airgms-api/webhooks.html)

## Phase 3 — Opportunistic

### Lodgify

- Has a public API with reservations/listings but **no first-class inbox
  read/write**. We'd have to template/send via their automation layer
  which defeats the whole product.
- **Deprioritize** unless a big design partner demands it and Lodgify
  opens real inbox endpoints.

### Uplisting

- Invite-only API, no messaging endpoints in public docs.
- **Skip** until messaging is exposed.

### Tokeet

- Partner API only; messaging partner-gated.
- **Skip** until we have BD capacity.

### Longer-tail (on demand)

- Track, Streamline, Escapia, Barefoot, BookingSync, Beds24, Hostify,
  Rentals United, Avantio. All reachable via BD; added when a prospect
  requires it.

## Direct OTA integration — when (if ever)

- **Airbnb Partner API** is invite-only. We pursue it after we have
  10+ paying customers and a track record of reliable PMS integrations.
  Airbnb curates partners heavily; a track record helps.
- **Booking.com Messaging API** requires Connectivity Partner status —
  multi-year effort. Skip until clearly justified.
- **Vrbo/Expedia Rapid** — same; through PMSs for now.

## Normalization layer (internal)

Every PMS has its own thread model, message shape, status semantics. We
normalize at ingest:

```
provider-specific shape → normalizer → canonical `message` + `conversation`
```

Normalizer lives in `packages/ingest/src/<provider>/normalize.ts`. It:

- Maps provider message IDs to our UUIDs via `external_id`.
- Infers `channel` (airbnb, vrbo, booking, direct, sms, whatsapp, email).
- Normalizes timestamps to UTC.
- Ensures attachment URLs are re-hosted on R2 if the PMS uses
  short-lived URLs.

Per-provider failures go into `integration_event.error` for triage.

## Ingest resilience

- **Webhook signature verification** per provider.
- **Idempotency** via `(integration_id, external_id)` unique constraints.
- **Dead-letter queue** in Inngest for repeatedly-failing normalizations
  — we alert on >1% DLQ rate.
- **5-minute reconciliation poll** per integration to catch webhook gaps.
- **Exponential backoff** on provider rate-limits (429); Inngest handles
  this cleanly.

## Operator-facing connection UX

Connecting a PMS must take &lt;5 minutes:

1. Operator picks provider → modal explains what we'll access
   (listings, messages, webhooks).
2. For OAuth providers: redirect, approve, callback.
3. For key-based providers: paste-and-validate form that checks the
   credentials against the PMS before saving.
4. Background sync kicks off; operator sees a progress bar "loaded
   X of Y properties."
5. First property cards appear within 30 seconds.

This is a conversion-critical surface; we'll polish it hard.

## Security posture

- Credentials encrypted at rest (Neon + KMS).
- Credentials never returned to the client; operators re-enter to rotate.
- Per-integration audit log (`integration_event`) retained 90 days.
- Webhook endpoints are unique per integration (path-includes UUID) and
  signature-verified.
- Rate-limit our own send endpoint per integration to avoid us DoSing
  the PMS when operators fat-finger.
