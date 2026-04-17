# 04 — Data Model

Canonical Postgres schema. We normalize PMS-specific quirks into this
shape at ingest. Client SQLite mirrors a subset (scoped to the org).

## Entities

```
organization
  └── membership ──── user
  └── integration (pms_account)
        └── property
              └── reservation
                    └── conversation
                          └── message
                                └── attachment
              └── property_state (one row; AI summary + sentiment live here)
  └── team        (v2)
  └── label       (v2)
```

## SQL schema (Postgres, abridged)

```sql
-- ─── tenancy ──────────────────────────────────────────────────────────

create table organization (
  id              uuid primary key default gen_random_uuid(),
  name            text not null,
  slug            text unique not null,
  plan            text not null default 'trial',
  created_at      timestamptz not null default now()
);

create table app_user (
  id              uuid primary key default gen_random_uuid(),
  email           citext unique not null,
  display_name    text,
  avatar_url      text,
  created_at      timestamptz not null default now()
);

create table membership (
  organization_id uuid not null references organization(id) on delete cascade,
  user_id         uuid not null references app_user(id) on delete cascade,
  role            text not null check (role in ('owner','admin','agent','read_only')),
  created_at      timestamptz not null default now(),
  primary key (organization_id, user_id)
);

-- ─── integrations (PMS accounts) ──────────────────────────────────────

create table integration (
  id              uuid primary key default gen_random_uuid(),
  organization_id uuid not null references organization(id) on delete cascade,
  provider        text not null check (provider in (
                    'hostaway','hospitable','guesty','ownerrez','hostfully',
                    'smoobu','igms','lodgify')),
  status          text not null default 'active',
  display_name    text,
  credentials     jsonb not null,          -- encrypted at rest (KMS)
  scopes          text[],
  last_synced_at  timestamptz,
  created_at      timestamptz not null default now()
);

create index on integration (organization_id);

-- ─── properties + external identity mapping ───────────────────────────

create table property (
  id                uuid primary key default gen_random_uuid(),
  organization_id   uuid not null references organization(id) on delete cascade,
  integration_id    uuid not null references integration(id) on delete cascade,
  external_id       text not null,                  -- PMS native ID
  nickname          text not null,
  address           text,
  city              text,
  country           text,
  timezone          text,
  thumbnail_url     text,
  cover_url         text,
  bedrooms          int,
  bathrooms         numeric(3,1),
  max_guests        int,
  archived_at       timestamptz,
  created_at        timestamptz not null default now(),
  unique (integration_id, external_id)
);

create index on property (organization_id);
create index on property (organization_id) where archived_at is null;

-- ─── reservations ─────────────────────────────────────────────────────

create table reservation (
  id               uuid primary key default gen_random_uuid(),
  organization_id  uuid not null references organization(id) on delete cascade,
  property_id      uuid not null references property(id) on delete cascade,
  integration_id   uuid not null references integration(id),
  external_id      text not null,
  channel          text not null,                    -- airbnb|vrbo|booking|direct|other
  channel_reservation_id text,                       -- Airbnb HMXXXX etc.
  status           text not null,                    -- inquiry|pending|confirmed|checked_in|checked_out|cancelled
  guest_id         uuid references guest(id),
  check_in         date,
  check_out        date,
  num_guests       int,
  total_price_cents bigint,
  currency         text,
  created_at       timestamptz not null default now(),
  updated_at       timestamptz not null default now(),
  unique (integration_id, external_id)
);

create index on reservation (property_id, check_in);
create index on reservation (organization_id, status);

-- ─── guests ──────────────────────────────────────────────────────────

create table guest (
  id               uuid primary key default gen_random_uuid(),
  organization_id  uuid not null references organization(id) on delete cascade,
  integration_id   uuid references integration(id),
  external_id      text,
  display_name     text,
  first_name       text,
  last_name        text,
  email            citext,
  phone            text,
  avatar_url       text,
  channel_profile_url text,
  created_at       timestamptz not null default now()
);

create index on guest (organization_id);
create index on guest (organization_id, phone);
create index on guest (organization_id, email);

-- ─── conversations (threads) ──────────────────────────────────────────

create table conversation (
  id               uuid primary key default gen_random_uuid(),
  organization_id  uuid not null references organization(id) on delete cascade,
  integration_id   uuid not null references integration(id),
  property_id      uuid references property(id),
  reservation_id   uuid references reservation(id),
  guest_id         uuid references guest(id),
  channel          text not null,                   -- airbnb|sms|email|whatsapp|direct|other
  external_id      text not null,                   -- PMS thread ID
  subject          text,
  last_message_at  timestamptz,
  last_message_preview text,
  unread_count     int not null default 0,
  snoozed_until    timestamptz,
  resolved_at      timestamptz,
  created_at       timestamptz not null default now(),
  unique (integration_id, external_id)
);

create index on conversation (organization_id, last_message_at desc);
create index on conversation (property_id, last_message_at desc);
create index on conversation (organization_id)
  where resolved_at is null and snoozed_until is null;

-- ─── messages ─────────────────────────────────────────────────────────

create table message (
  id               uuid primary key default gen_random_uuid(),
  organization_id  uuid not null references organization(id) on delete cascade,
  conversation_id  uuid not null references conversation(id) on delete cascade,
  external_id      text,                             -- PMS message ID (null on our outbound pending)
  direction        text not null check (direction in ('in','out')),
  author_type      text not null check (author_type in ('guest','operator','system')),
  author_user_id   uuid references app_user(id),
  body             text,
  body_html        text,
  status           text not null default 'sent'
    check (status in ('pending','sent','delivered','read','failed')),
  failure_reason   text,
  sent_at          timestamptz not null,
  received_at      timestamptz,
  client_nonce     text,                             -- idempotency for optimistic sends
  created_at       timestamptz not null default now(),
  unique (conversation_id, external_id)
);

-- CRITICAL: keyset-pagination index
create index on message (conversation_id, sent_at desc, id desc);
create index on message (organization_id, sent_at desc);

create table attachment (
  id               uuid primary key default gen_random_uuid(),
  message_id       uuid not null references message(id) on delete cascade,
  kind             text not null check (kind in ('image','video','audio','file')),
  url              text not null,
  thumb_url        text,
  blurhash         text,
  mime_type        text,
  width            int,
  height           int,
  size_bytes       bigint,
  duration_ms      int,
  created_at       timestamptz not null default now()
);

-- ─── property state (the card) ────────────────────────────────────────

create table property_state (
  property_id      uuid primary key references property(id) on delete cascade,
  organization_id  uuid not null references organization(id) on delete cascade,
  summary          text,                             -- one sentence (≤90 chars typical)
  sentiment        text check (sentiment in ('green','yellow','red')),
  urgency          text check (urgency in ('low','medium','high')),
  urgency_reason   text,
  active_reservation_id uuid references reservation(id),
  nights_remaining int,
  next_event       text,                             -- e.g. 'checkout in 3h'
  updated_at       timestamptz not null default now(),
  last_regen_input_hash text,                        -- dedup guard
  last_regen_at    timestamptz
);

create index on property_state (organization_id, sentiment, urgency);
create index on property_state (organization_id, updated_at desc);

-- ─── events (audit + ingest trace) ────────────────────────────────────

create table integration_event (
  id               bigserial primary key,
  integration_id   uuid not null references integration(id) on delete cascade,
  kind             text not null,                    -- webhook|poll|send
  payload          jsonb not null,
  processed_at     timestamptz,
  error            text,
  created_at       timestamptz not null default now()
);

create index on integration_event (integration_id, created_at desc);
```

## Client (Zero / SQLite) subset

Zero syncs a **view** scoped to the signed-in user's org. Client schema
mirrors server except:

- No `credentials` jsonb.
- No `integration_event` rows.
- Messages older than 90 days are not eagerly synced; lazy-loaded on
  demand via keyset pagination.
- Per-device MMKV state holds: `draft_by_conversation`, `scroll_by_screen`,
  `unread_badges`, `last_seen_by_conversation`.

## Indexing strategy notes

- Every inbox scroll query uses `(conversation_id, sent_at desc, id desc)` —
  keyset, never OFFSET.
- Card grid reads `property_state` joined to `property` with
  `where organization_id = $1 and archived_at is null` — covered by
  `property (organization_id) where archived_at is null`.
- Conversation list is `conversation (organization_id, last_message_at desc)`.
- Partial indexes keep hot lookups tight (unresolved conversations, active
  properties).

## Naming / external ID policy

- Canonical IDs are our UUIDs. PMS IDs live in `external_id` columns,
  namespaced by `integration_id`.
- Unique constraints on `(integration_id, external_id)` prevent duplicate
  ingest if a webhook retries.
- **Client-nonce on outbound messages** gives exactly-once semantics
  across network retries.

## Reserved for v2

- `label` / `label_link` for tags on conversations (e.g. "VIP").
- `team`, `team_member`, `assignment` for multi-agent routing.
- `saved_reply` for quick replies.
- `rule` for simple automation triggers (no AI decisions).
- `search_index` (v2.5 — semantic search).

## Sizing estimate

At 1,000 organizations averaging 100 properties, 5 reservations/property/month,
10 messages/reservation: ~5M messages/month inserted, ~60M/year. Postgres
on Neon handles this easily on a small plan. Cold table scan never
happens because every query is org-scoped and indexed.
