# 03 — Tech Stack

Every pick with a one-line reason and what we considered and rejected.

## Client

| Concern | Pick | Why | Rejected |
|---|---|---|---|
| Framework | **Expo (React Native)** with new architecture (Fabric/JSI) | One TS codebase; native widgets on iOS/Android so it *feels* iOS on iOS; huge ecosystem | Flutter (non-native widgets, weak web/macOS), KMP+CMP (Kotlin-first teams win; we're TS), Native ×4 (kills velocity), Tauri (WebView on mobile = not Apple-smooth) |
| Router / universal | **Expo Router** | Same screens ship to iOS, Android, web PWA from one codebase | Next.js + separate RN app (two codebases) |
| macOS target | **react-native-macos** | Same components run as a real AppKit app | Catalyst (iOS-port, not a real Mac app), Tauri wrapper (WebView) |
| Chat list virtualization | **@legendapp/list (LegendList)** | Fabric + Reanimated native, handles dynamic-height chat bubbles better than FlashList, fewer blank flashes | FlashList (worse on variable heights), FlatList (not fast enough), SectionList |
| Card grid virtualization | **FlashList 2.0** | Uniform cards → recycler wins | LegendList (variable-height optimized, overkill), FlatList |
| Web list virtualization | **@tanstack/react-virtual** | The TS-native web standard | react-window (older), react-virtuoso (heavier) |
| State (reactive) | **Rocicorp Zero** (SQLite + IVM) | Query-the-server-like-local; reactive queries = no refetch loops | Replicache (maintenance mode), ElectricSQL (read-only Shapes now), PowerSync (great mobile — **our fallback**), Jazz (CRDT, Postgres lock-in risk), Firestore (cost + latency at scale), Turso embedded (no bidirectional sync — needs BYO mutation queue), TinyBase (ephemeral UI only) |
| Hot KV | **react-native-mmkv** | ~30× AsyncStorage, synchronous JSI | AsyncStorage (slow), SecureStore (only for secrets) |
| Images | **expo-image** | SDWebImage/Glide under the hood, blurhash built in, disk+memory cache | react-native-fast-image (unmaintained-ish; use only for known JPEG FPS bug) |
| Animations | **Reanimated 3** | Worklets on UI thread, no bridge cost | RN Animated (bridge-bound, janks) |
| Gestures | **react-native-gesture-handler** | Same maintainer as Reanimated, native gesture system | PanResponder (JS-thread, janky) |
| Haptics | **expo-haptics** | First-class on iOS; the "Apple feel" tax | — |
| Icons | **@expo/vector-icons** + custom SF-style set | Consistent across platforms | lucide-react-native (fine; watch bundle size) |
| Type-safety | **TypeScript** strict, tRPC or Zero-generated types | Shared schema client↔server | REST + hand-typed (drift) |

## Edge / Backend

| Concern | Pick | Why | Rejected |
|---|---|---|---|
| Edge runtime | **Cloudflare Workers** | Global, fast cold start, same network as Durable Objects | Vercel Edge (Edge Functions fine, no Durable Objects equivalent), AWS Lambda@Edge (cold start) |
| Realtime (presence, typing) | **Durable Objects** | One DO per conversation = WebSocket hub + persistent state, co-located with Workers | Supabase Realtime (centralized WS server), Ably/Pusher (extra vendor + cost; sync engine owns correctness), Pub/Sub alone (no persistent state) |
| Sync engine server | **Zero Cache** (official) | Matches Zero client; Postgres logical replication → IVM | PowerSync Cloud or self-host (fallback), ElectricSQL (write story weak), custom (not building a sync engine) |
| HTTP API | **Hono** on Workers | Tiny, fast, great TS ergonomics | Elysia (Bun-first), itty-router (minimal but less batteries), Express (not edge) |
| Auth | **Clerk** (primary) or **WorkOS** (if enterprise SSO drives early deals) | Orgs, SSO, RBAC, SDK across platforms | Supabase Auth (OK, but we're not on Supabase), Auth.js (DIY server work), Firebase Auth (lock-in) |
| Database | **Neon Postgres** | Serverless Postgres, HTTP driver works in Workers, branch-per-PR | Supabase (TCP-only limits Workers; great otherwise), Turso (not Postgres), PlanetScale (MySQL), RDS (ops) |
| Background jobs | **Inngest** | Durable steps, retries, debouncing, cron, signed webhook intake — all primitives we need for PMS ingest + AI regen | Trigger.dev (close call; Inngest wins on debouncing DX), Temporal (overkill), Vercel Queues (immature), raw SQS (undifferentiated heavy lifting) |
| Media storage | **Cloudflare R2** or **Tigris** | S3-compatible, no egress fees on R2 | S3 (egress cost), Uploadthing (good DX; R2 is cheaper at scale) |
| Media processing | **Cloudflare Images** or Worker + ImageMagick | Thumbs, EXIF strip, optional variants | Self-host (ops), Imgix (cost) |
| Email transactional | **Resend** | Best DX in 2026 for TS | Postmark, SES |
| Push notifications | **Expo Push** | Native to Expo; layers over APNs/FCM | Direct APNs/FCM (more work), OneSignal (3rd-party cost) |

## AI

| Concern | Pick | Why | Rejected |
|---|---|---|---|
| Summarization model | **Claude Haiku 4.5** | Sonnet-class nuance at $1/$5; prompt caching drops effective cost ~85% on the stable system prompt | Sonnet 4.6 (overkill), GPT-5-nano (weaker on tone nuance), Gemini 2.5 Flash-Lite (viable budget fallback), Llama 3.3 on Groq (use only if &lt;400ms p50 is a hard req) |
| Embeddings (v2 search) | **Voyage-3 or OpenAI text-embedding-3-small** | Decide later when we add semantic inbox search | — |
| Safety pre-scan | **Regex keyword list** (multilingual) | Deterministic red flag, LLM can upgrade but not downgrade | Pure-LLM (drifts), pure-keyword (misses paraphrase) |
| Structured output | **Anthropic tool-use mode** | Forces a valid enum and JSON shape; no regex-parse | JSON mode (Claude supports tools better for this) |

## Observability & quality

| Concern | Pick | Why |
|---|---|---|
| Errors | **Sentry** (client + server) | Replays, breadcrumbs, source maps |
| Product analytics | **PostHog** (EU self-host or cloud) | Feature flags + session replay + funnels |
| Logs / traces | **Axiom** | Cheap, structured, great TS SDK |
| Status page | **Better Stack** | Incidents + uptime |
| Secrets | **Doppler** or CF env vars | Env var sync across stages |
| Feature flags | **PostHog** flags | One vendor less |

## Dev tooling

| Concern | Pick |
|---|---|
| Package manager | **pnpm** |
| Monorepo | **Turborepo** (if needed — TBD in phase 1) |
| Lint / format | **Biome** (one tool, fast) or ESLint+Prettier |
| Testing (client) | **Vitest** + **React Native Testing Library** + **Maestro** (E2E) |
| Testing (server) | **Vitest** + **MSW** for PMS mocks |
| CI | **GitHub Actions** |
| Mobile builds | **Expo EAS** (cloud builds, OTA updates) |
| Deploys (web, Workers) | **Cloudflare Pages** + `wrangler deploy` via EAS/GHA |
| Deploys (core workers) | **Fly.io** or **Railway** (for Inngest, PMS workers, AI worker) |

## The one-line stack

> Expo · Zero · Neon · Cloudflare Workers + Durable Objects · Inngest · Claude Haiku 4.5

Every choice optimizes for the same thing: **clients render from local
SQLite, edge serves deltas, and one TS codebase ships to four platforms.**
That's how we beat Hostaway and Guesty on speed without matching their
headcount.

## What we explicitly are not adding in v1

- **No GraphQL.** Zero's query API + a few Hono endpoints cover it.
- **No Redis.** MMKV client-side, DO state server-side.
- **No Kafka.** Inngest is the event bus.
- **No Kubernetes.** Fly/Workers handle the fleet.
- **No separate search service.** Postgres full-text is enough until
  we prove we need Typesense/Meili.
- **No microservices.** Monolithic core worker per domain (ingest,
  AI, media) until profiling says otherwise.
