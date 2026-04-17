# 08 — UI / UX Spec

This is a product where the design IS the moat. Every tap, every
animation, every empty state must feel like Apple built it.

## Design principles

1. **Skimmable over comprehensive.** The card grid is designed for a
   10-second scan of 50 properties, not a 10-minute audit.
2. **Instant over fancy.** If a transition takes longer than 200ms, it's
   wrong. Subtle beats dramatic.
3. **One primary action per screen.** Reduce cognitive load. Operators
   are stressed; don't add to it.
4. **Native over custom.** Platform-native controls where they exist
   (swipe gestures, sheet modals, keyboard shortcuts). Custom only
   where native is worse.
5. **Readable from a distance.** Operators glance at their phone
   between tasks. High contrast, no tiny text, clear iconography.

## Core screens

### A. Home — the card grid

**The hero screen.** One card per property, grid layout.

```
┌───────────────────────────────────────────────────────────────┐
│  Inbox       🔍 search                  [filter] [sort] [+]   │
├───────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │ 🟢           │  │ 🟡           │  │ 🔴           │         │
│  │ [cover img]  │  │ [cover img]  │  │ [cover img]  │         │
│  │              │  │              │  │              │         │
│  │ Sunset Villa │  │ Downtown 4B  │  │ Lake House 2 │         │
│  │ Guest        │  │ Wifi issue,  │  │ Ceiling leak │         │
│  │ checked in,  │  │ needs pw     │  │ in bathroom, │         │
│  │ all good     │  │ help          │  │ urgent       │         │
│  │              │  │              │  │              │         │
│  │ Airbnb · 3n  │  │ Vrbo · 5n    │  │ Airbnb · 2n  │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
│  ...                                                          │
└───────────────────────────────────────────────────────────────┘
```

**Card anatomy** (top → bottom):

- **Sentiment dot** top-left, 10pt, filled. Green / yellow / red.
- **Unread badge** top-right if unread messages (number inside a pill).
- **Channel icon** corner strip (Airbnb red, Vrbo blue, Booking blue,
  direct grey) — top-right under badge.
- **Cover photo** — 16:9, blurhash placeholder while loading.
- **Property nickname** — bold, one line, truncates at ~18 chars.
- **Summary** — regular, 2 lines max, ellipsis beyond. Font size
  calibrated for readability at arm's length.
- **Meta row** — channel name · nights · next event ("check-out in 3h")
  — muted, small, one line.

**Card interactions**:

- **Tap** → open the chat (straight into conversation; no intermediate
  property detail).
- **Long-press** → property detail sheet (reservation info, all linked
  conversations, photos, quick actions).
- **Swipe left** → snooze (pick 1h / 4h / until check-out / custom).
- **Swipe right** → mark resolved (clears to green if not green already).
- **Pull to refresh** → force sync + force summary regen.

**Grid layout**:

- iOS / Android phone: 2 columns portrait, 3 columns landscape.
- iPad / macOS / web wide: auto 3-5 columns based on width.
- iPad / macOS / web compact list mode (toggle in header): denser row
  layout for power users with 200+ properties.

**Sort modes**:

- Default: **urgency desc, then last_message_at desc** — red first,
  yellow next, green last. Within color, most-recent-activity first.
- Alphabetical (for navigation)
- By next event (check-ins today, check-outs today, etc.)
- Custom saved views (v2)

**Filters**:

- Sentiment: All / Needs attention (yellow+red)
- Channel: Airbnb / Vrbo / Booking / Direct / All
- Assigned to me (teams, v2)
- Snoozed: hide / show

**Empty states**:

- First sync: "Loading your properties from Hostaway — X of Y done"
  with a progress bar and live-updating card count.
- No properties: link to integrations setup.
- All green: "Everything looks good." No more noise.

**Alternative layouts** (open to iteration, per user note):

- **Card grid** (default, above).
- **Stack list** — single column of larger cards with more summary
  context; better for 5-20 properties, phone-only.
- **Map view** — properties as pins colored by sentiment. For operators
  with geographically-clustered portfolios (v2).
- **Timeline** — horizontal scroll of today's check-ins/outs with
  per-unit state. v2.

We ship **card grid + stack list** in v1 (toggle persisted per device).

### B. Conversation list (secondary nav)

Not the hero, but essential. Modeled on what Airbnb/Hostaway do well —
operators know these patterns — plus speed we own.

```
┌──────────────────────────────────────────┐
│  ← Inbox   [All][Unread][@me][Snoozed]   │
├──────────────────────────────────────────┤
│  [avatar] Sarah · Sunset Villa  🟢   ⋯   │
│  Checked in, thanks so much!    2m       │
├──────────────────────────────────────────┤
│  [avatar] Mark · Downtown 4B    🟡  (2)  │
│  The wifi password isn't...    12m       │
├──────────────────────────────────────────┤
│  [avatar] Lena · Lake House 2   🔴  (5)  │
│  There's water dripping...     now       │
└──────────────────────────────────────────┘
```

Row = guest name + property nickname + channel + sentiment dot +
preview + time-since.

Tabs at top match what hosts know: **All / Unread / Mentioned / Snoozed
/ Resolved**.

### C. Chat — the message view

Modeled explicitly on iMessage / WhatsApp / Telegram, not Hostaway's
inbox.

```
┌──────────────────────────────────────────┐
│  ← [avatar] Sarah · Sunset Villa    ⓘ   │
├──────────────────────────────────────────┤
│                                          │
│                          [outbound bubble]│
│  [inbound bubble]                         │
│                          [outbound bubble]│
│                                  2:14 pm │
│  [inbound bubble]                         │
│  [image thumbnail]                        │
│                                          │
│                                          │
├──────────────────────────────────────────┤
│  [＋] [gif] [msg input ──────────] [send]│
└──────────────────────────────────────────┘
```

**Requirements**:

- **Typing is 0-frame-drop** even on a Pixel 4a. Input is native,
  backed by MMKV drafts.
- **Send is optimistic**: bubble appears same frame user hits return.
- **Status indicators** under outbound bubbles: • sending · sent ✓ ·
  delivered ✓✓ · read ✓✓ (subtle).
- **Attachments**: images, video, files. Thumbnails with BlurHash.
  Long-press to save / forward / open full.
- **Reactions** (v1.5) — double-tap for heart, long-press for picker.
- **Quick replies** (v1.5) — canned snippets, keyboard-first, accessible
  via `/` on macOS/web.
- **Keyboard shortcuts** (macOS/web): `j/k` to move between messages,
  `e` to mark resolved, `s` to snooze, `/` to open quick replies,
  `cmd+k` for command palette.
- **No typing indicator from guests** on most channels (they don't send
  it) but we show when our operator is typing to other operators in a
  multi-agent thread (v2).
- **Never show loading spinners on message list** — the list is always
  present from local cache. If there's a sync lag, a tiny subtle banner
  at top says "syncing…".

### D. ⓘ Info panel (the tap on the top-right icon)

Slides in from right on tablet/web, sheet from bottom on phone.

Contents, in order of operator priority:

**1. Reservation**

- Check-in · check-out · nights · guests
- Channel (Airbnb / Vrbo / Booking / direct) + channel reservation ID
- Status (confirmed / checked in / checked out / cancelled)
- Total price + commission breakdown (from PMS)
- Special requests (from PMS)

**2. Guest contact**

- Full name
- Phone (tap-to-call, tap-to-SMS, tap-to-copy)
- Email (tap-to-copy, tap-to-mail)
- Channel profile (tap-to-open Airbnb profile)
- Previous stays with you (count + link)
- Government ID verification status (if provided by channel)

**3. Property**

- Nickname + photos (swipe)
- Address (tap-to-copy, tap-to-navigate)
- Lockbox / check-in instructions (if stored in PMS)
- Wifi credentials (if stored)
- House manual link (if stored)

**4. Quick actions**

- Mark resolved
- Snooze
- Forward to teammate (v2)
- Open in PMS (deep link to Hostaway/etc.)
- Call PMS support for this reservation (v2)

Everything in this panel is copy-able or tap-actionable. Operators are
juggling — never make them retype a phone number.

### E. Property detail (long-press card)

Similar to ⓘ panel but scoped to the property, not the active reservation.
Shows:

- Next 5 reservations timeline
- All recent conversations across reservations
- Property photos (swipeable)
- Property details (address, wifi, lockbox)
- Issues log (v2) — things operators noted: "fix the leak", "replace
  kettle"

### F. Settings

- Organization: members, roles, plan.
- Integrations: connected PMSs, reconnect, disconnect, sync health.
- Notifications: per-channel and per-urgency level.
- Appearance: light / dark / system, font size, density.
- Keyboard shortcuts reference.
- Audit log (v1.5).

## Visual language

- **Type**: SF Pro on Apple, Inter on Android/web. Sizes follow
  Apple's HIG (17pt body, 15pt secondary).
- **Color**: system-driven. Sentiment uses semantic colors:
  - green `#34C759` · yellow `#FFCC00` · red `#FF3B30` (iOS defaults)
  - Dark mode uses `#30D158` / `#FFD60A` / `#FF453A`.
- **Spacing**: 4pt grid. 8 / 12 / 16 / 24 predominant.
- **Corner radii**: 14pt cards, 22pt for chat bubbles, 10pt for
  buttons.
- **Elevation**: subtle shadows only on iOS/macOS. Android uses
  Material 3 elevation tokens.
- **Motion**: 250ms default; ease-out for appearing, ease-in for
  disappearing. Springs for drag release.

## Accessibility

- Full VoiceOver / TalkBack labels on every card (reads summary +
  sentiment + property name).
- Sentiment dot has an accompanying shape-or-label for color-blind
  users (enable via settings).
- Dynamic Type respected up to XXL.
- Minimum contrast AA everywhere; AAA for the summary text.
- Keyboard navigable end-to-end on macOS + web.

## Haptics

- Sending a message: light tap.
- Successfully delivered: lighter tap.
- Failed send: sharp warning.
- Swipe to snooze: medium selection tick.
- Card long-press: medium tap.
- Urgent red card pull-to-refresh lands: double tap (feel the weight).

Haptics are the texture layer that makes an app feel alive. Tune them
carefully, don't overdo.

## Edge cases that we design for

- First sync with 200 properties: don't lock the UI. Stream cards in as
  they come.
- PMS offline: show banner; writes queue locally; sync when restored.
- Offline-offline (no network): read-only works; send queues.
- New org with zero properties: helpful onboarding screen.
- Operator switches orgs: Zero re-scopes the sync, cards re-render, no
  app restart.
- Multi-device: read/unread status syncs. Typing on phone shows "typing
  on another device" on laptop (v1.5).

## What we will NOT ship in v1

- No calendar view. Operators have a PMS for that.
- No booking creation. Operators create bookings in their PMS.
- No financial reports. Not our lane.
- No guest portal / self-check-in. Enso owns that.
- No house manual editor. Too deep.

Stay narrow. Own the inbox.
