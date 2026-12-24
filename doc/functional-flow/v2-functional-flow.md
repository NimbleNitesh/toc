# Occasion Canvas (TOC) — Functional Flow v2 (canonical v1 scope)

> Status: APPROVED scope — supersedes `v1-functional-flow.md` (kept for history). Clean consolidation of the v1 flow, the product gaps adoption (2026-12-22), and the chat/bot additions (D14/D15, 2026-12-25).
> Decision rationale lives in `doc/tech-decisions/decisions.md` (D1–D17) — this document states the flow, not the history.
> Anchor scenarios: *a son plans his parents' 25th anniversary*; *a couple plans their own wedding*.

## 1. Scope

**One registered host (optionally a co-host) creates and plans a private event end-to-end — guest list, per-guest invitations, attributable RSVPs, planning checklist, budget, day-of view — with two built-in chats, a suggest-only AI bot, and a shared event photo album.**

- **Promise:** "you will not lose the count." The host always knows who is coming, who hasn't replied, who hasn't opened — split into confirmed adults and children — on the day.
- **Free.** No pricing surfaces in v1.
- **Not in v1:** the canvas, the supplier directory, bot calls and booking, public discovery/feeds, payments, native apps. (Phase map, §8.)

## 2. Actors

| Actor | Account | Role |
|---|---|---|
| **Host** | Yes (email) | Creates and owns the event. Primary user. |
| **Co-host** | Yes | Co-manages one event (spouse, sibling). All powers except delete/transfer ownership. |
| **Guest** | **No account** | Identified by a per-guest invitation token. RSVPs on the guest page; joins Chat 2 via the same token; posts photos to the event album. |
| **Bot** | System participant (no account) | Lives in Chat 1. Drafts content, researches vendors, reports findings, receives work assignments. **Never calls, never books, never messages guests on its own.** |

## 3. Event lifecycle

```
CREATE → PLAN → INVITE → TRACK RSVPs → (day-of) RUN → WRAP UP
                          CHATS run alongside from CREATE (Chat 1) / first invite (Chat 2)
```

### 3.1 Create event
Host describes the occasion in **one line**; AI drafts the form (manual fill always available):
- Event name; event type (anniversary, wedding, birthday, party, other — drives checklist templates)
- **Language** — one per event; applies to card text and guest-page labels; host UI stays English
- **Headline date + ordered functions** (name, date, time, venue — e.g., mehndi / sangeet / wedding / reception); guests, budget and checklist stay at event level
- Venue (free-text name + address), visibility (**private** by default), optional budget and guest-count estimate

### 3.2 Plan — checklist
- **AI-generated checklist** (default): the full arrangement list drafted from the event description — regenerate, add, remove, edit.
- **Template checklist** (instant fallback): pre-seeded per event type.
- Item fields: title, status, owner (host/co-host), cost (optional), due date (optional), notes.
- **Co-host editing:** "last edited by <name>, <time>" on every item; conflicting saves keep both versions; removing a co-host reassigns their items. No realtime sync.

### 3.3 Guest list & invitations
- **Guests:** name + phone and/or email. AI parses messy pasted input into structured entries; **duplicates flagged at parse time** for merge (merge keeps the surviving guest's link and RSVP; editing a name never changes the token; deleting a duplicate kills its link).
- **Per-guest links** — every guest gets `event/g/<token>`; opens are recorded server-side. Host shares via a **copy-ready per-guest message** (text + link) into WhatsApp.
  - Guest states: **not opened / opened, no reply / replied**, plus a "not replied" filter.
  - **Revoke** any guest's link.
  - **Generic event link** for group posts: visitor picks their name (**names only**) and receives their personal link. Idempotent — re-selecting returns the same token.
- **Invitation card — two paths:**
  1. **Carousel** of ready templates per event type (instant).
  2. **AI-generated**: describe the vibe in one line → design + wording → regenerate/tweak.
- Export = **flat share image with a fixed footer: event short link + QR code**; a **web version** (guest page) and a **print-and-share version** are generated once per invitation, cached at CDN edge.
- **Uploaded photos:** render into the card only; host-private; deletable; never used for training; only the flat image is shared.
- **Sending is manual share.** No email/SMS to guests in v1.

### 3.4 Guest RSVP (no login)
Guest opens their personal link → fast mobile page: card, event details + function schedule, venue map link, countdown, **host notes** (dress code, parking, gates, who to call) with tap-to-call/WhatsApp-host.
- RSVP: Going / Can't come / Maybe + companions + optional one-line message.
- **RSVP-by date**: countdown on the guest page; after it, a soft "RSVPs closed, ask <host>" label; late replies still recorded.
- **Companions are named rows** (name + optional "child" tick), capped by an optional per-guest allowance (0/1/2/unlimited).
- **Privacy (absolute):** no guest data on any guest-facing page, ever. No "who is coming". One line asks guests not to forward. Links stop resolving a few days after the event.

**Performance budget:** first view ≤ ~200 KB; card ≤ ~120 KB (JPEG/WebP); interactive ≤ ~1.5 s on Fast 3G / regular 4G (on Slow 3G: RSVP form interactive before the card loads); works in WhatsApp's in-app browser; text renders before card; RSVP posts as a plain form without JavaScript.

### 3.5 Budget
- **INR only, whole rupees.** Cost lines support **quantity × rate** (e.g., 1,200 × 60 plates), quantity live-following the confirmed count.
- Roll-up: planned vs actual per item; event total; per-guest cost split **confirmed adults / confirmed children**.
- No payments, no vendor payouts.

### 3.6 Run (day-of)
- Dashboard: headcount (confirmed adults / confirmed children / unconfirmed), unresolved checklist items, full guest list with per-guest status, venue (tap → maps), function schedule, host notes.
- **"Print or copy as text"** for the guest list and unresolved checklist; the dashboard keeps working from already-loaded state when signal drops.
- Copyable in-app summary: "12 going, 4 not replied, 9 not opened".

### 3.7 Wrap up
- Host marks the event complete; checklist/budget become a record. The social phase later picks up from here (album, sharing).

### 3.8 The two chats (TOC's own web chat)
- **Chat 1 — planning (bot ↔ organizer(s)).** Opens at event creation. The bot drafts the card, checklist and guest messages; **researches vendors by budget and location from web/general knowledge — clearly labeled unverified** (no supplier directory exists in v1); reports findings; receives work assignments from the host (visible assignments queue). **It never calls, never books, and every money conversation stays on calls with humans.**
- **Chat 2 — guests (all guests + host, co-host, bot).** Opens when the first invitation goes out. **Announcements and simple surveys/polls** (no analytics), posted by host/co-host; the bot may draft them, the host reviews and sends. Guests participate via their per-guest token. Chat 2 shows **names only** — never phone/email/RSVP data. Chat 2 does not replace the invitation link (the per-guest link remains the RSVP path).

### 3.9 Event photo album
- **Posting:** guests (and hosts) post photos into Chat 2 as photo messages — the album's entry point. Uploads go directly to S3 via presigned URLs issued by toc-core; chat messages store only media references.
- **Gallery:** every event has a photo gallery view (screen 9) — all album photos for that event, viewable anytime, including long after the event date. Access is token-gated (guests) / host-JWT (management).
- **Ownership:** the host owns the album — can delete any photo. Same privacy rule as everywhere: photos are event-scoped, never public, names never attached by the system.

## 4. Screens

| # | Screen | Who | Purpose |
|---|---|---|---|
| 1 | Sign up / log in | Host | Email-based, minimal |
| 2 | My events dashboard | Host | Events with status + countdown; create |
| 3 | Create event wizard | Host | One-line description → AI-drafted form |
| 4 | Event workspace (Overview / Checklist / Guests / Budget) | Host, Co-host | Main planning surface |
| 5 | Invitation builder | Host, Co-host | Carousel or AI-generate; per-guest links; QR'd share image |
| 6 | Invitation / RSVP page | Guest | Performance-critical public page |
| 7 | Chat 1 — planning | Host, Co-host, Bot | Drafts, vendor research, work assignments |
| 8 | Chat 2 — guests | Guest (token), Host, Co-host | Announcements, surveys, photo posting; names only |
| 9 | Event photo gallery | Guest (token), Host | All album photos per event, viewable anytime; host moderates |

## 5. Standing rules

1. No guest data on guest-facing pages — ever.
2. No automated messaging to guests; invitations and announcements are host-sent.
3. INR only; no payments.
4. AI generates, the human decides (D5). The bot never calls, books, or messages guests unprompted (D12 phase A, D14/D15).
5. Guests have no accounts; the per-guest token is their identity.
6. Guest-page performance budget as specified in §3.4.

## 6. Assumptions

1. Chat-2 surveys show attributed responses (who answered, who didn't); analytics are out of v1 (D17).
2. Single language per event.
3. Single tenant web app; mobile web only (no native apps).
4. The supplier directory arrives in phase 3 by self-registration (D16); until then the bot's vendor research is web-based and labeled unverified.

## 7. Out of v1

Canvas (structured view = phase 2; free-form = later) · supplier directory (phase 3, self-registration) · bot calls and booking (gated on D12 phases B/C, may-commit decision, India telephony/consent compliance) · shared album (social phase) · public search, discovery, follows, feeds · payments · business accounts · native apps · automated guest messaging · any guest data on guest-facing pages.

## 8. Phase map

| Phase | Ships | Gate |
|---|---|---|
| **1 (this doc)** | Everything above | — |
| **2** | Structured canvas view over event records | — |
| **3** | Supplier directory v0 (self-registration; no booking) | — |
| **4** | Bot calls to gather prices → booking (ladder B/C) | D12 B/C + may-commit decision + India compliance |
| **5** | Social: discovery, follows, feeds (the album shipped in v1) | — |
