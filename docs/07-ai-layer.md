# 07 — AI Summary Layer

The AI in this product does exactly one thing, and it does it well:
**generate the one-sentence property card summary and a sentiment dot.**

That's it. We are explicit about this because "not an AI responder" is
central to the positioning. No auto-reply. No AI drafting. No AI
decisions. A tiny, narrow AI use that makes the skim layer work.

## What the AI outputs

A single structured JSON object per property:

```json
{
  "summary": "Active ceiling leak in bathroom, guest needs help before 2pm flight",
  "sentiment": "red",
  "urgency": "high",
  "urgency_reason": "Water leak, time-sensitive"
}
```

- **`summary`** — one sentence, ≤90 characters, present tense,
  operator-facing. Leads with the situation, not pleasantries. No guest
  names (operators with many properties don't remember every name; the
  situation is the important part).
- **`sentiment`** — `green` | `yellow` | `red`. Drives the dot.
  - **green**: smooth. "Guest checked in, all good." "Stay in progress,
    no recent contact."
  - **yellow**: friction. "Wifi issue, guest asked for password help."
    "Late check-in requested."
  - **red**: angry / urgent / safety. "Ceiling leak." "Guest demanding
    refund for cleanliness." "Lockout."
- **`urgency`** — `low` | `medium` | `high`. Independent of sentiment
  because some red cards aren't time-sensitive (e.g. a two-star review
  posted yesterday — red for sentiment, low for urgency) and some green
  cards are time-sensitive (e.g. "Check-out in 20 minutes, no contact"
  — yellow+medium).
- **`urgency_reason`** — short string (≤60 chars). Drives a tooltip and
  screen-reader context.

The summary can be **slightly longer** than 90 chars for situations that
genuinely require it — safety events, multi-issue situations. We cap
soft at 90 and hard at 140 to keep the card readable.

## When we regenerate

**Event-driven, debounced.** A summary exists for every active property;
we only regenerate when something changes.

Triggers:

- New inbound guest message on that property.
- Reservation event webhook (check-in, check-out, cancellation, review).
- Operator marks the card "resolved" (force regen to reflect cleared state).
- 24-hour max-staleness floor (inactive properties refresh once a day to
  stay honest).

**Debounce window: 60–90 seconds per property.** If 5 messages arrive in
2 minutes, Inngest coalesces them into one regen. This is the difference
between 5× spend and 1× spend on active conversations.

**Dedup guard.** We hash the input (recent messages + reservation
snapshot). If the hash matches the last regen, skip. This catches the
case where a non-material event fires (e.g. guest edits their message).

**Scheduled polling: no.** Scheduled regen thrashes spend for no benefit.

## Model choice

**Primary: Claude Haiku 4.5.** $1/M input, $5/M output. Sonnet-class
nuance on short tone-sensitive text, which is what we need ("the AC is
still broken" is negative without any negative words). Prompt caching on
the stable system prompt cuts ~85% of our input cost.

**Budget fallback: Gemini 2.5 Flash-Lite** ($0.10/M input, $0.40/M
output). We can route here for green-sentiment properties in steady
state (cheap confirm-it's-still-fine) and keep Haiku for yellow/red. This
routing alone saves ~60% of LLM spend with minimal quality loss.

**Rejected:**

- Sonnet 4.6 — overkill; 3× the cost for no measurable lift on this task.
- GPT-5-nano — tempting on price but weaker on tone nuance in our
  spot-checks; would raise false-green rate.
- Llama 3.3 on Groq — wall-clock fast but we aren't latency-gated (AI is
  never in the user hot path).

See [research notes](../research/ai-layer.md) for the full cost table
(to be archived from the original agent output into the repo when we
commit).

## Hybrid urgency detection

Pure keyword lists miss paraphrase ("water coming through the light
fixture" = leak). Pure LLM can drift or miss obvious safety words.
**We run both.**

1. **Regex safety pre-scan** on every incoming message. Multilingual
   patterns for:
   - Physical safety: `leak|flood|fire|smoke|gas|CO|carbon monoxide`
   - Access: `lockout|locked out|can't get in|broken lock|break[- ]?in`
   - Medical: `bleeding|ambulance|hospital|911|emergency|SOS`
   - Climate critical: `no heat|no AC|freezing|too hot` (weather-gated)
   - Escalation: `chargeback|refund|Airbnb support|BBB|small claims`
   Any hit → **force `urgency: "high"`** and surface the red dot
   immediately, before the LLM call returns.
2. **LLM in the same call** still outputs urgency; it can *upgrade* a
   medium/low to high, but cannot downgrade a regex hit.
3. **Time-decay**: urgency auto-drops after N hours without new messages
   unless the operator pins it.

This guarantees red dots on obvious safety keywords even when the
model mis-classifies, and catches semantic cases that regex misses.

## Prompt

### System prompt (cached — ~800 tokens)

```
You summarize the current state of one short-term rental property for
an operator's inbox card. Input: recent guest messages + reservation
state. Output JSON ONLY matching the schema.

Rules:
- summary: ONE sentence, ≤90 chars (hard max 140), present tense,
  operator-facing. Lead with the situation, not pleasantries. No guest
  names. No "the guest said that ...". State the situation directly.
  Examples:
    GOOD: "Ceiling leak in bathroom, urgent"
    GOOD: "Late check-in requested for 11pm tonight"
    GOOD: "Stay smooth, no recent contact"
    BAD:  "The guest said there was a problem with the bathroom"
- sentiment:
    green  = smooth / no friction / positive
    yellow = minor friction, question, logistics request, ETA slippage
    red    = angry, safety, service failure, refund demand,
             chargeback, negative review
- urgency:
    high   = ONLY for safety (leak, fire, gas, lockout, injury,
             break-in), time-critical access issues, or guest
             threatening chargeback/lawsuit/mass-complaint escalation
    medium = issue that should be addressed today
    low    = routine or no action needed
- urgency_reason: ≤60 chars, required if urgency != low, else "".
- If conflicting signals, prefer the most recent message.
- If no messages in last 48h and stay is active, summary = "Stay in
  progress, no recent contact"; sentiment=green; urgency=low.
- If no active reservation and no unresolved messages, summary=
  "No active reservation"; sentiment=green; urgency=low.
- Never invent facts. If unsure, keep the summary vague rather than
  fabricate specifics.
```

### User prompt (per call)

Assembled from:

- Property nickname + timezone.
- Active reservation (dates, channel, guest count).
- Last 10 messages (timestamp, sender, body).
- Last review (if recent, ≤14 days).
- Previous summary (for continuity, so "still has a leak" doesn't
  regress to "everything fine" on a quiet message).

### Output schema (tool-use forced)

```json
{
  "type": "object",
  "required": ["summary", "sentiment", "urgency", "urgency_reason"],
  "properties": {
    "summary":        { "type": "string", "maxLength": 140 },
    "sentiment":      { "enum": ["green","yellow","red"] },
    "urgency":        { "enum": ["low","medium","high"] },
    "urgency_reason": { "type": "string", "maxLength": 60 }
  }
}
```

## Cost estimate

Assumed workload: 1,000 orgs × 100 active properties × ~2.5 real regens/day
per property after debouncing = **250k calls/day**. Per call: 800 tokens
cached system + 700 tokens dynamic input + 40 tokens output.

| Model | $/day at 250k | $/month |
|---|---|---|
| Claude Haiku 4.5 (with cache) | ~$245 | ~$7,350 |
| Haiku (no cache) | ~$425 | ~$12,750 |
| Gemini 2.5 Flash-Lite | ~$42 | ~$1,250 |
| **Hybrid (Haiku yellow+red, Flash-Lite green)** | **~$120** | **~$3,600** |

Batch API (50% off) can drop the nightly idle-property refresh further.

**Realistic landing: $3–5k/month at the 100k-active-properties scale.**
At MVP scale (say 50 orgs × 100 properties), it's ~$250/month. A
rounding error.

## Integration points in the app

- **`property_state` table** holds the most recent summary. The card
  reads from here. No LLM call in the hot path.
- **Inngest `summary-regen` function** debounces triggers, calls
  Anthropic, writes the row, lets Zero sync it to clients.
- **Client** shows the card with the last-known summary. When a fresh
  one lands (via Zero sync), the card cross-fades to the new state —
  subtle, non-disruptive, never blocks the user.
- **"Why this summary?"** affordance on a card long-press (v1.5): shows
  the last 3 messages that drove the summary, so operators trust it.

## What the AI does NOT do

- **No auto-replies.** Ever. Not in v1, not in v2. If we add AI drafts
  (considered for v2+), they are operator-in-the-loop and disabled by
  default.
- **No scoring guests.** No "guest quality" ratings, no blacklists.
- **No automated escalation.** A red dot is a signal for the operator.
  We do not page anyone, auto-refund, or contact Airbnb support on
  behalf of the operator.
- **No training on guest messages.** We use Anthropic's API with no-train
  defaults and will ship a DPA path for operators who need it.

This narrowness is a feature. It's how we keep the product's story
tight: "we made your inbox fast and skimmable." Not "we made another
AI agent you have to trust."

## Evaluation

- **Offline eval set** — curated 500 examples, labeled for
  sentiment/urgency, with expected summary themes. Run on every
  prompt change. Gate merges on ≥95% sentiment accuracy and ≥90%
  urgency accuracy.
- **Online eval** — operator feedback thumbs-up/down on a card summary
  (hidden unless operator long-presses); fed into a weekly review to
  catch regressions.
- **Kill-switch** — feature flag to disable AI summaries and fall back
  to a rule-based template ("3 new messages; last: 'hi, can we check in
  late?'") if Anthropic has an outage.
