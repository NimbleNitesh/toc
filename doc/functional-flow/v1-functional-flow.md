# Occasion Canvas (TOC) v1 — Functional Flow (Personal Event Organizer)

> Status: DRAFT for review — reworked to serve doc/product/vision.md as its smallest shippable slice
> Companion to `idea.md` and `doc/functional-flow/v1-feasibility.md`. The 2026-12-22 update adopted the product gaps review (`doc/product/gaps.md`); this 2026-12-23 rework keeps every approved v1 mechanic intact (D6, D7, D8) and makes every vision addition explicitly deferred with a phase and a gate.
> Scenario this must serve perfectly: *a son plans his parents' 25th anniversary*; *a couple plans their own wedding*.

## 1. Scope of v1

**In:** One registered host (optionally with a co-host) creates and plans a **private** event end-to-end: guest list → per-guest digital invitations → attributable RSVP tracking → planning checklist → budget → day-of view.

**The v1 promise: "you will not lose the count."** v1 is judged on whether the host always knows the count — who has not replied, who is coming, confirmed adults and children separately — and can act on it on the day.

**The vision's promise — "you will not do the work" (`doc/product/vision.md` §3) — is a later-phase claim and must not leak into v1's scope.** Nothing in v1 is done *for* the host by an agent: AI drafts and the host selects, reviews and tweaks (D5). Bot suggestions, bot calls, the supplier network, chat and the canvas are all deferred — see "How v1 serves the vision" and "Explicitly deferred (phase map)" below.

**Out (deferred):** public event search/discovery, follow, feeds, photo posting/likes (social app), vendor marketplace/booking, payments, business accounts, group chat, the occasion canvas, the supplier network, bot calls, the shared album.

**Business model in v1:** free. No pricing surfaces anywhere.

## How v1 serves the vision

`doc/product/vision.md` describes an AI-native event canvas, host-side trackers that act on the host's behalf, and a supplier network behind the canvas. None of it is cut because it is disliked; it is deferred because **v1 is the smallest slice that ships without any of it, and every v1 element is a prerequisite the vision builds on:**

- **The event record** — name, type, language, headline date, ordered functions, venue, budget (§3.1) — is what the bot will later read to draft the card, the checklist and vendor suggestions. A canvas needs an event behind it.
- **The guest count** — per-guest links with attribution, named companions (§3.3/3.4) — is what a caterer or venue is booked against. The vision's "bookings happen in advance" still rests on the count; a booking without a count is a guess.
- **Card generation** — AI-first, D5 (§3.3) — is the seed of the canvas. The invitation card the vision says "can be generated, or made in the canvas" is already generated in v1.
- **The fast guest page** (D8, §3.4) — is where the link resolves. Whatever channel carries announcements later, the invitation link still has to load fast on a low-end phone inside WhatsApp's browser.
- **The checklist and budget** (§3.2/3.5) are the honest starting point of the vision's "Notion-style tracker"; the day-of view (§3.6) is the run room.

**v1 is the only part testable without supply.** No suppliers, no telephony, no chat-platform decision, no consent surface. It answers one question — *does a host come back to the event workspace between creating the event and the day itself?* — and every later phase depends on that answer.

Two cheap things are noted now so the vision can be added later without rework (per `doc/functional-flow/v1-feasibility.md`): the event data model reserves a neutral **channel/participant attachment point** (proposed — D11), and the guest-page **network profile is pinned** so the D8 budget is testable (proposed — D13, reflected in §3.4). Neither adds a v1 surface. Both remain proposals until the Owner approves them.

## 2. Actors

| Actor | Account? | Description |
|---|---|---|
| **Host** | Yes (email signup) | Creates and owns the event. The v1 primary user. |
| **Co-host** | Yes | Invited by host to co-manage one event (e.g., spouse, sibling). Same powers as host on that event, except deleting/transferring ownership. |
| **Guest** | **No account in v1** | Opens a **personal invitation link**, RSVPs on a fast guest-facing page. |

## 3. Event lifecycle

```
CREATE → PLAN → INVITE → TRACK RSVPs → (day-of) RUN → WRAP UP
   (stages overlap; host moves freely between PLAN and INVITE/TRACK)
```

### 3.1 Create event
AI-first and low-effort. Host describes the occasion in **one line** (e.g., "Parents' 25th wedding anniversary party for ~30 guests at a hotel on Dec 20") — AI fills the form as a draft:
- Event name (e.g., "Sharma 25th Anniversary")
- Event type → drives the default checklist template (anniversary, wedding, birthday, party, other)
- **Language** — one per event, chosen at creation (defaults from the description); applies to card text and guest-page labels. Host's own UI stays English. (A4)
- Date & time — single headline date, **plus an ordered list of functions** (name, date, time, venue — e.g., mehndi / sangeet / wedding / reception). Checklist, budget, guests, and RSVPs stay at event level. *(D7, approved 2026-12-22)*
- Venue: free-text name + address (no vendor booking — just a place to write it)
- Visibility: **private by default** (public events are a later, social-app feature)
- Optional: total budget, guest count estimate

Everything is editable; the host can also skip AI and fill the form manually.

### 3.2 Plan — checklist
Two ways, user picks whichever is less work:
- **AI-generated checklist** (default): from the event description, AI proposes the full arrangement list (venue booking, decoration, cake, bouquets, return gifts, invitation card, guest travel, photography…) with sensible suggested items. Host regenerates, adds, removes, edits.
- **Template checklist** (fallback/instant): pre-seeded by event type.

Each checklist item: title, status (todo / in progress / done), owner (host or co-host), cost (optional, see 3.5), due date (optional), notes.
**Co-host editing (A1):** items show "last edited by <name>, <time>"; a save that would overwrite a newer edit keeps both versions ("edited while you were typing") instead of overwriting; removing a co-host reassigns their items to the host. No realtime sync in v1.

### 3.3 Guest list & invitations
- Host adds guests: name + phone and/or email. **AI parses messy pasted input** — paste WhatsApp text, a rough list, or shorthand ("Ramesh uncle 98xxx") and it becomes structured guest entries to confirm. **Likely duplicates are flagged at parse time** for the host to merge; a merge keeps the surviving guest's link and RSVP; editing a name never changes the token; deleting a duplicate kills its link. (A3)
- **Per-guest invitation links (B1)** *(D6, approved 2026-12-22)*: every guest gets a durable personal link `event/g/<guest-token>`. Opening it is recorded server-side ("opened at"). The host shares from a **copy-ready message per guest** (text + that guest's link) pasted into WhatsApp themselves.
  - Guests tab states per guest: **not opened / opened, no reply / replied** + a "not replied" filter — the host's real question ("who have I not heard from") is answerable.
  - **Revoke link** per guest for wrong-person cases.
  - **Generic event link** for one-post-in-the-family-group cases: visitor picks their name from a list, then receives their personal link. The list shows **names only** — never phone/email/RSVP data (A2).
- **Digital invitation — two paths (AI-first):**
  1. **Carousel**: pick from ready-made template designs per event type → fill details. Instant, zero wait.
  2. **Generate your own**: describe the vibe in one line ("elegant golden anniversary card, photo of mom & dad") → AI generates card design + wording → host regenerates or tweaks (text/colors/layout) until happy.
- The exported artifact is a **flat share image with a fixed footer strip containing the event's short link and a QR code** — the QR survives forwarding/printing, so the forward chain never loses the RSVP path. Card generation emits a **web version** (guest page) and a **print-and-share version** (image). (B4) *(QR/link-in-image — D6, approved 2026-12-22)*
- **Uploaded photos (A9)**: render into the card only; visible to the host alone; deletable by the host; never used for training; only the flat image is shared — the source photo never travels with the card.
- Sending is manual share (no email/SMS to guests in v1 — no deliverability/cost complexity).

### 3.4 Guest RSVP (no login)
Guest opens their personal link → **fast, mobile-first page** (see budget below) showing the card, event details + function schedule, venue map link, countdown, **host notes block** (dress code, parking, gates, who to call — A6) and a tap-to-call/WhatsApp-host link.
- RSVP options: Going / Can't come / Maybe, plus number of accompanying people, plus an optional one-line message.
- **RSVP-by date (B2)**: one field on the event; shown on the guest page as a countdown; after it passes the page shows a soft label ("RSVPs closed, ask <host> if you are late") — late replies still recorded.
- **Companions are named rows (B3)**: guest adds companions (name + optional "child" tick), capped by an optional per-guest allowance the host sets (0 / 1 / 2 / no limit).
- **Privacy rule (A2, absolute)**: no guest data appears on any guest-facing page, ever. No "who is coming" in v1. One line of copy asks guests not to forward (surprise-party case). Invitation links stop resolving a few days after the event date.

**Guest-page performance budget (B6)** *(D8, approved 2026-12-22; network profile amended per proposed D13)*: first view ≤ ~200 KB; card image ≤ ~120 KB (compressed JPEG/WebP, never PNG); **interactive ≤ ~1.5 s on Fast 3G / regular 4G**; on **Slow 3G** the requirement degrades to "RSVP form interactive before the card image loads" (the text-first render order already mandates this); must work inside WhatsApp's in-app browser on low-end Android; invitation text renders before the card image; the RSVP form posts as a plain form so it works without JavaScript. The card is **generated once per invitation and cached at CDN edge** — never per request.

### 3.5 Budget
- **INR only, whole rupees** — no FX, no paise in v1. (A7)
- Cost lines support an optional **quantity × rate** (e.g., "1,200 × 60 plates") where the quantity can follow the confirmed count live.
- Roll-up: planned vs actual per item, total per event, and per-guest indicative cost with the divisor split into **confirmed adults and confirmed children, shown separately** (children price differently at caterers). (B3)
- No payments, no vendor payouts in v1.

### 3.6 Run (day-of)
- Event dashboard shows: **headcount line split into confirmed adults / confirmed children / unconfirmed**, unresolved checklist items, full guest list with per-guest status (B1), venue address (tap → maps), function schedule, and any notes.
- **"Print or copy as text"** path for the guest list and unresolved checklist — the dashboard must survive a venue with bad signal and keep working from already-loaded state. (A5)
- Host sees an in-app summary line they can copy: "12 going, 4 not replied, 9 not opened". (A8)

### 3.7 Wrap up
- Host marks the event complete; checklist/budget become a record.
- v1 stops here. *(Social app will later pick up from here: photo album, sharing.)*

## 4. Core screens

| # | Screen | Who | Purpose |
|---|---|---|---|
| 1 | Sign up / log in | Host | Email-based, minimal |
| 2 | My events dashboard | Host | List of events with status + countdown; "Create event" |
| 3 | Create event wizard | Host | One-line description → AI-drafted form; language; functions list (3.1) |
| 4 | Event workspace (tabs: Overview / Checklist / Guests / Budget) | Host, Co-host | The main planning surface (3.2–3.6) |
| 5 | Invitation builder | Host, Co-host | Carousel **or** AI-generate → per-guest links, copy-ready messages, QR'd share image (3.3) |
| 6 | **Invitation / RSVP page (public, guest-facing)** | Guest | The performance-critical page (3.4) |

## 5. Assumptions made (confirm or correct)

1. **Guests never sign up in v1** — the per-guest invitation link is everything. Accounts are only needed once posting/liking (social app) exists.
2. **Co-host sharing is in v1** — "couple plans their wedding" implies two people managing one event; co-host conflicts resolved by last-edited attribution, not realtime sync (A1).
3. **Checklist templates per event type** remain as the instant fallback; **AI generation is the default** path for event setup, checklists, invitation design, and guest-list parsing (AI-first principle, D5).
4. **Invitation sending = manual share** (copy-ready per-guest messages + QR'd image), not automated email/SMS to guests.
5. Public events, search, and the entire social app (with the shared album) are the **final phase** — see the phase map below.
6. **INR only** in v1 (A7).

## 6. Explicitly not in v1

Public search & discovery · following · feeds · photo posting, likes, comments · **the occasion canvas (structured or free-form)** · **group chat, moderator bot, any bot in a chat** · **the supplier network — registration, listings, booking** · **bot calls to vendors or anyone** · **the shared photo album (one per event, guest-contributed)** · vendor booking or marketplace · payments · guest-facing messaging or automated guest reminders · mobile native apps (web only) · B2B/business accounts · **any guest data on guest-facing pages** ("who is coming" is v2 at the earliest).

Each cut vision element keeps a phase and a gate — see "Explicitly deferred (phase map)" below.

*Host-side notification (A8) decided 2026-12-22 (D9 rejected): in-app summary line only — no email automation of any kind in v1.*

## Explicitly deferred (phase map)

Every element of the vision (`doc/product/vision.md`) has a phase and a gate. Nothing below is cancelled; nothing below is in v1. Phase order follows `doc/product/vision.md` §4 and `doc/functional-flow/v1-feasibility.md` §2.

| Vision element | Phase | Gate (what must be true before it starts) |
|---|---|---|
| **Structured canvas view** over v1 records — functions, checklist, budget and the invitation card as one visual planning surface on the existing event | Phase 2 | None — cheap; reuses v1 records. (Free-form painting canvas is much later still.) |
| **Suggest-only bot** — drafts the card, the checklist, the guest messages; proposes vendors from a hand-curated list; calls nobody, books nothing | Phase 3 | None — the cheapest possible place to learn whether hosts trust the bot's judgement. |
| **Supplier network v0** — supplier registration + a hand-curated list in **one beachhead city**; no booking, no payments, no live availability | Phase 4 | D10 approval (supplier network as a third backend domain) **and** the Owner's beachhead answer (which city, which event type). |
| **Bot calls to gather prices, then booking** — the bot calls vendors for price/availability, host approves with one tap; commit rights only per the ladder | Phase 5 | D12 approval (bot autonomy ladder) **and** the Owner's may-commit answer **and** India telephony/consent compliance scoped (per-call consent, recording, unsolicited-communication rules). |
| **Group chat + moderator bot** — two chats per event: **Chat 1 (planning): bot ↔ organizer(s)**, the bot reports findings (vendors by budget/location) and the host assigns work (calls, vendor hunting); **Chat 2 (guests): everyone**, announcements, surveys, communication | Phase 6 | D11 approval (defer chat, keep the channel attachment point) **and** the Owner's platform choice (own chat vs WhatsApp vs event page only). Chat structure confirmed by the Owner 2026-12-25. |
| **Shared album** — one album per event, any guest adds to it, host owns it, lives on the event page | Social phase | The social app opens (photo posting, likes and comments are social features — §1 Out; the album joins the event page when that phase arrives). |

Two structural notes from the feasibility read: free-form painting on the canvas is a major frontend build of its own and sits later than phase 2's structured view; host-side trackers that act (contacts, call review, shared location) come only after the suggest-only bot has proven trusted. The Owner's open questions (beachhead city/event type; may-commit; platform choice; which two chats) block phases 4–6 — not v1, and not phases 2–3.

## 7. Product review adoption record

Source: `doc/product/gaps.md` (Instinct, 2026-12-21). Adopted into this flow:
- **B1–B4, B6** (v1-blocking): per-guest links & attribution (3.3/3.4), RSVP-by date (3.4), named companions (3.4), QR'd share image (3.3), guest-page performance budget (3.4).
- **A1–A7, A9** (v1-acceptable, integrated with named workarounds): co-host edit attribution, guest-list privacy rules, duplicate merging, event language, offline day-of + copy-as-text, host notes, INR/quantity×rate budget, photo handling.
- **A8** (host digest email): **rejected** (D9) — in-app summary line only.
- **B5** (single date vs functions): adopted as functions-in-one-event (D7, approved).
