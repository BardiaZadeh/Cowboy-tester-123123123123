# 05 — Performance Plan

The product is speed. This doc is how we guarantee it.

## The targets (non-negotiable)

| Metric | Target |
|---|---|
| p95 tap-to-paint on any interaction | &lt; 100 ms |
| p99 tap-to-paint | &lt; 250 ms |
| Cold app open → first useful screen | &lt; 1 s (warm), &lt; 2.5 s (cold) |
| Chat open → render 50 messages | &lt; 50 ms from local SQLite |
| Type-to-paint when composing | 0 frames dropped at 120Hz |
| Card grid scroll (100 cards) | 0 dropped frames, 60 fps on mid-tier Android |
| Inbound message latency (PMS → visible in app) | &lt; 2s p50, &lt; 5s p95 |
| Outbound send → local optimistic paint | &lt; 16 ms (one frame) |

If we don't hit these, we don't have a product.

## How we get there

### 1. Render from local SQLite. Always.

Every screen in the app reads from the on-device Zero SQLite cache. The
network never sits between a tap and a paint. This is the single biggest
perceived-latency lever — it's why Linear and Superhuman feel the way they
feel.

Consequence: the sync engine must be rock-solid. We bought that by picking
Zero (IVM-backed, server-authoritative with mutator rebase) over rolling
our own.

### 2. Virtualize everything

- **Chat message list** → LegendList. Variable-height aware, Fabric + worklets.
- **Property card grid** → FlashList 2.0 with `masonry`/`numColumns`.
  Recycler mode since cards are uniform size.
- **Conversation list** → FlashList.
- **Web** → TanStack Virtual for all three.

Never render more than ~2× viewport of rows in the tree. Benchmark
target: 10k messages scrolled at 60fps on an iPhone 12 / Pixel 6.

### 3. Keyset pagination. Never OFFSET.

Chat history loads the most recent 50 messages on conversation open
(&lt;50ms from SQLite). Scroll-up prefetches the next page when the list
is 10 rows from the top, keyed on `(sent_at, id)`. Infinite scroll up and
down, always O(1) per page.

### 4. Optimistic mutations with local echo

Send flow:

1. User hits return → SQLite insert with `status=pending`, `client_nonce` set.
2. UI paints the message **same frame** (we're back in React before the
   promise chain completes).
3. Zero mutator ships to server; server writes to Postgres, returns ack.
4. Status flips to `sent`, then `delivered` when PMS confirms.
5. On failure, status flips to `failed`; UI shows inline retry pill.

The local-echo frame is the "Apple-smooth" moment. Everything else is
theater around it.

### 5. Images — `expo-image` + BlurHash

- Every image has a pre-computed BlurHash (32-char) that paints while the
  asset downloads. Zero pop-in.
- Disk + memory cache tuned per-platform.
- Thumbnail URLs for card covers; full URLs only on detail open.
- Lazy decode: off-screen images don't allocate until in viewport.

### 6. MMKV for hot KV

AsyncStorage is slow. MMKV is synchronous JSI and ~30× faster. We put
the things we read on every render here:

- Unread counts per conversation
- Draft messages per conversation
- Scroll positions per screen
- Last-seen IDs
- User preferences

This dodges the "tap → AsyncStorage lookup → frame drop" failure mode.

### 7. Animations off the JS thread

Every animation is a Reanimated 3 worklet. Gestures use
`react-native-gesture-handler`. The JS thread does data, never
animation frames. Even on a Pixel 4a with data loading in flight, the
card-grid scroll must not drop a frame.

### 8. Cold-start budget

Cold-start plan (iOS, a 100-property org):

| Phase | Budget |
|---|---|
| App process boot + JS bundle | 400 ms |
| Zero hydrates SQLite (prior session state) | 100 ms |
| UI first paint (grid of cards with blurhashes) | 100 ms |
| Zero connects WS + streams deltas | 300 ms (in parallel) |
| First data-complete paint | **&lt;1.5 s total** |

On second launch (warm): 300 ms.

### 9. Network discipline

- One persistent WebSocket per client. Zero multiplexes.
- Durable Object WS only opens on conversation detail screens, closes on
  exit. Don't keep 100 WS open.
- All API calls gzip+brotli.
- HTTP/3 on Cloudflare by default.
- Images served from Cloudflare Images (close to user).

### 10. Server hot-path budget

Edge Worker (reply send):

| Stage | Budget |
|---|---|
| Auth check (Clerk JWT verify) | 5 ms |
| Zero mutator Postgres write | 20 ms |
| Return ack | 5 ms |
| **Total edge RTT** | **&lt;50 ms** from a nearby region |

PMS send is out-of-band (Inngest job). Operator doesn't wait for it.

### 11. AI is never in the hot path

Summary generation is **backgrounded**. Operators never wait for Haiku.
The card shows the last known summary (which may be stale by seconds
while a new one is computing) and updates when the regen lands. This
means even a 2-second AI call doesn't slow any UI interaction.

### 12. Ingest scale

At 1,000 orgs × 100 properties × ~30 messages/day per property = 3M
messages/day = ~35/second average, with bursty peaks 5-10×. Cloudflare
Workers eat this trivially. Inngest handles backpressure.

### 13. Benchmarks we commit to running

Part of our definition of done for v1:

- `perf/chat-scroll.ts` — Maestro scroll-through 10k-message fixture,
  must maintain 60fps (120fps on ProMotion devices).
- `perf/grid-scroll.ts` — 500-card fixture, same.
- `perf/cold-start.ts` — measured via Sentry tracing in CI on a Pixel 6.
- `perf/zero-sync.ts` — synthetic 1000-message burst, first-paint ≤ 200ms.

## What we will *not* do for speed

- No server-side rendering on the native app (pointless).
- No aggressive client prefetching beyond 2× viewport + next-page-on-scroll.
- No Redis layer for "hot cache" — MMKV client-side + Postgres + Zero's IVM
  is enough until profiling says otherwise.
- No eager global sync of 10M messages to every client — lazy paginate
  history, keep recent 90d hot.

## How we measure in production

- **Sentry performance** — transaction traces on app open, conversation
  open, send, grid scroll start/end.
- **PostHog** events — tap-to-paint custom events, grouped by device tier.
- **Web Vitals** on the PWA.
- **Public perf page** (v2) — we publish p50/p95 numbers to reinforce the
  "we are the fast one" positioning.

## Perf bugs → stop-ship

Any regression of &gt;20% on any target metric blocks a release. CI runs
the perf benchmark suite on every PR with Expo EAS + a Firebase Test Lab
device matrix.
