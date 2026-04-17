# 02 — System Architecture

## High-level diagram

```
┌───────────────────────────────────────────────────────────────────────┐
│                     CLIENT (Expo + Expo Router)                       │
│   iOS · Android · macOS (react-native-macos) · Web (PWA)              │
│                                                                       │
│  ┌──────────────────────────────────────────────────────────────────┐ │
│  │  UI Layer — React 19, Reanimated 3 (UI thread), FlashList,      │ │
│  │  LegendList, expo-image                                          │ │
│  └──────────────────────────────────────────────────────────────────┘ │
│                               ▲                                       │
│                               │ reactive queries                      │
│  ┌──────────────────────────────────────────────────────────────────┐ │
│  │  Zero Client (SQLite on device + Incremental View Maintenance)  │ │
│  │  · optimistic mutations · keyset-paginated reads                │ │
│  │  · MMKV for hot KV (unread counts, draft messages, scroll pos)  │ │
│  └──────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────────────────────┘
                                ▲▼  persistent WebSocket
┌───────────────────────────────────────────────────────────────────────┐
│                        EDGE (Cloudflare)                              │
│                                                                       │
│  ┌────────────────────────┐    ┌────────────────────────────────────┐ │
│  │  Workers (HTTP / API)  │    │ Durable Objects                    │ │
│  │  · auth check          │    │ · one DO per conversation          │ │
│  │  · mutator dispatch    │    │ · WebSocket hub                    │ │
│  │  · signed-URL mint     │    │ · typing / presence                │ │
│  └────────────────────────┘    └────────────────────────────────────┘ │
│                                                                       │
│  ┌──────────────────────────────────────────────────────────────────┐ │
│  │  Zero Cache (authoritative sync)                                 │ │
│  │  · Postgres logical replication → IVM                            │ │
│  │  · serves per-user query subscriptions                           │ │
│  └──────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────────────────────┘
                                ▲▼
┌───────────────────────────────────────────────────────────────────────┐
│                       CORE (Fly.io or Railway)                        │
│                                                                       │
│  ┌─────────────────────┐  ┌──────────────────────┐  ┌──────────────┐  │
│  │  PMS Ingest Workers │  │  AI Summary Worker   │  │ Media Worker │  │
│  │  · webhooks         │  │  · Claude Haiku 4.5  │  │ · Tigris/R2  │  │
│  │  · pollers          │  │  · regex pre-scan    │  │ · EXIF strip │  │
│  │  · normalizers      │  │  · debouncer         │  │ · thumb gen  │  │
│  └─────────────────────┘  └──────────────────────┘  └──────────────┘  │
│         ▲                          ▲                                  │
│         │ jobs                     │ jobs                             │
│  ┌──────────────────────────────────────────────────────────────────┐ │
│  │  Inngest (durable jobs, retries, debouncing, cron)              │ │
│  └──────────────────────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────────────────────┘
                                ▲▼
┌───────────────────────────────────────────────────────────────────────┐
│          DATA                                EXTERNAL                 │
│  ┌──────────────────────┐     ┌────────────────────────────────────┐  │
│  │ Neon Postgres        │     │ Hostaway · Hospitable · Guesty     │  │
│  │ · system of record   │◀───▶│ (REST + webhooks)                  │  │
│  │ · branching per PR   │     │                                    │  │
│  └──────────────────────┘     │ Anthropic (Claude Haiku 4.5)       │  │
│  ┌──────────────────────┐     │ Clerk/WorkOS (auth)                │  │
│  │ Tigris / R2 (media)  │     │ Resend/Postmark (email)            │  │
│  └──────────────────────┘     │ Sentry · PostHog · Axiom (obs)    │  │
│                               └────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────────────┘
```

## Core subsystems

### 1. Ingest (PMS → Us)

Every supported PMS has two pipes:

- **Webhook receiver** (Cloudflare Worker) — receives `new_message`,
  `reservation_created`, `reservation_updated`, `review_posted` events.
  Signature-verifies, enqueues an Inngest job, returns 200 in &lt;100ms.
- **Poller** (Inngest cron) — per-integration, every 5 minutes, reconciles
  any events webhooks may have missed (all three Phase-1 PMSs have known
  delivery gaps at various points).

Jobs land in an **integration-agnostic normalizer** that maps foreign
records to our canonical schema (see [04-data-model.md](04-data-model.md)).

### 2. Egress (Us → PMS)

When an operator hits send, we:

1. Write the message locally (Zero client → SQLite) with `status: pending`.
   UI renders immediately. This is the Apple-smooth moment.
2. Zero ships the mutation to the server. Server validates, writes to
   Postgres, returns ack. Status becomes `sent`.
3. A job fires to the PMS send endpoint. PMS ack flips status to `delivered`.
4. If the PMS send fails, status flips to `failed` and we surface a retry
   pill inline in the chat. No silent loss.

### 3. Sync (Server ↔ Clients)

**Rocicorp Zero** is the sync engine. Key properties:

- Client holds **SQLite with IVM**. Queries like "last 50 messages for
  conversation X" stay live — no refetch on scroll.
- Server authoritative. Mutations rebased if they conflict.
- One persistent WebSocket per client; Zero multiplexes query
  subscriptions across it.
- Cold start: client first loads a **seed snapshot** (recent conversations
  + recent messages + all property cards for the org) then streams deltas.
  Target: &lt;1s cold start on a 100-property org over a 4G connection.

**Fallback**: if Zero's React Native SDK isn't stable for our ship window,
we swap in PowerSync. Data model and client code barely change.

### 4. Realtime channel (presence, typing, read receipts)

Cloudflare **Durable Objects**, one per conversation. Each client opens a
WebSocket to the DO for the conversation they're actively viewing; DO
broadcasts typing / read / presence to peers. Persistent DO state means a
reconnecting client sees the current state, not a stale one.

Zero handles message delivery. DOs handle the **ephemeral** bits. We
separate them because ephemeral state doesn't need Postgres durability
and we don't want it bloating the sync engine.

### 5. AI summary layer

Triggered by ingest events. Inngest debounces per-property (60-90s
window). Worker:

1. Runs regex safety pre-scan on new message content. Hit → force red +
   high urgency immediately.
2. Assembles context (last 10 messages, reservation state, last review).
3. Calls **Claude Haiku 4.5** with cached system prompt.
4. Writes `{summary, sentiment, urgency, urgency_reason}` to the
   `property_state` row.
5. Zero syncs the updated row to all clients subscribing to that org.

Full detail in [07-ai-layer.md](07-ai-layer.md).

### 6. Media pipeline

Photos/videos attached to messages:

1. Client uploads to a short-lived signed URL (Worker mints, Tigris/R2
   stores).
2. Media Worker strips EXIF, generates thumbnails, creates a BlurHash.
3. Attachment row lands in Postgres with URL + metadata.
4. When forwarding to the PMS (which usually requires inline attachment
   or a URL), we hand off the stored asset.

### 7. Auth & multi-tenant

- **Clerk or WorkOS** for auth (see open questions).
- **Org = tenant**. One org per operator company. Users belong to orgs
  via memberships with roles (owner, admin, agent).
- Every query scoped by `org_id`; Zero's authorization layer enforces
  this server-side so clients can't subscribe beyond their org.
- Each org has 1..N **integrations** (Hostaway API key, Hospitable
  OAuth, etc.).

### 8. Observability

- **Sentry** — client + server errors.
- **PostHog** — product analytics + feature flags + session replay
  (privacy-gated for message content).
- **Axiom** — structured logs, ingest job traces.
- **Grafana/Prometheus** on Fly for the core workers (optional v2).

## Data flow: incoming guest message

```
Hostaway    →  Webhook (Worker)  →  Inngest queue
                                         ↓
                                  Normalizer worker
                                         ↓
                               Postgres (Zero cache)
                                         ↓
           ┌────────────────────────────┴─────────────────────────┐
           ↓                                                      ↓
   Zero streams delta                                  Inngest: AI regen job
   to all connected clients                             (debounced 60-90s)
           ↓                                                      ↓
   UI updates in real time                               Claude Haiku 4.5
                                                                  ↓
                                                 update property_state row
                                                                  ↓
                                         Zero streams updated card to clients
```

## Data flow: operator sends a reply

```
User types → local SQLite insert (pending) → UI renders instantly
                                        ↓
                       Zero mutator → Worker → Postgres (sent)
                                        ↓
                           Inngest job → PMS send endpoint
                                        ↓
                           Update message.status = delivered
                                        ↓
                       Zero deltas → all operator's devices
```

## Non-goals of the architecture

- **No self-hosted option at launch.** Cloud-only to keep the stack
  tight.
- **No on-prem AI.** Claude Haiku via Anthropic API. Revisit only if a
  customer blocks the deal on data residency (at which point Bedrock is
  a drop-in).
- **No multi-region writes initially.** Neon primary + read replicas are
  enough. Postgres primary in `us-east` is the default.
- **No mobile offline composition longer than 24h.** Zero caches enough
  for a reasonable offline window; we don't try to be an offline-first
  email client.
