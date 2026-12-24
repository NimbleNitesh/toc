# Occasion Canvas (TOC) v1 — Functional Flow (Personal Event Organizer)

> **SUPERSEDED by `v2-functional-flow.md` (2026-12-25)** — kept for history. Do not update this file; the canonical v1 flow lives in v2.
> Companion to `idea.md` and `doc/functional-flow/v1-feasibility.md`. The 2026-12-22 update adopted the product gaps review (`doc/product/gaps.md`); the 2026-12-23 rework made every vision addition explicitly deferred; this 2026-12-25 update moves **two chats per event (TOC's own web chat, D14)** and the **suggest-only bot (D12 phase A, D15)** into v1, per the Owner's decisions with D11 rejected.
> Scenario this must serve perfectly: *a son plans his parents' 25th anniversary*; *a couple plans their own wedding*.

## 1. Scope of v1

**In:** One registered host (optionally with a co-host) creates and plans a **private** event end-to-end: guest list → per-guest digital invitations → attributable RSVP tracking → planning checklist → budget → day-of view — **plus two chats per event carried by TOC's own web chat (D14, approved 2026-12-25)**: **Chat 1 (planning)** — bot ↔ organizer(s), the bot reports findings and the host assigns work; **Chat 2 (guests)** — all guests, announcements and surveys; **plus the suggest-only bot (D15; D12 phase A, approved 2026-12-25)**. Guests join chat via their **per-guest link identity — still no accounts**.

**The v1 promise stays "you will not lose the count."** v1 is judged on whether the host always knows the count — who has not replied, who is coming, confirmed adults and children separately — and can act on it on the day.

**The vision's promise — "you will not do the work" (`doc/product/vision.md` §3) — is still a later-phase claim and must not leak into v1's scope.** The bot now drafts and proposes inside Chat 1, but the host assigns, decides and sends (D5); **the bot calls nobody and books nothing in v1 (D12 phase A)** — money conversations stay on calls with humans (D16). Bot calls, booking, the supplier network and the canvas remain deferred — see "How v1 serves the vision" and "Explicitly deferred (phase map)" below.

**Out (deferred):** public event search/discovery, follow, feeds, photo posting/likes (social app), vendor marketplace/booking, payments, business accounts, the occasion canvas, the supplier network, bot calls, the shared album.

**Business model in v1:** free. No pricing surfaces anywhere.

## How v1 serves the vision

`doc/product/vision.md` describes an AI-native event canvas, host-side trackers that act on the host's behalf, and a supplier network behind the canvas. Two of its pieces — **the two chats (D14)** and **the suggest-only bot (D12 phase A, D15)** — are now in v1; the rest is cut not because it is disliked but because **v1 is the smallest slice that ships without it, and every v1 element is a prerequisite the vision builds on:**

- **The event record** — name, type, language, headline date, ordered functions, venue, budget (§3.1) — is what the bot reads to draft the card, the checklist and vendor suggestions in Chat 1. A canvas needs an event behind it.
- **The guest count** — per-guest links with attribution, named companions (§3.3/3.4) — is what a caterer or venue is booked against. The vision's "bookings happen in advance" still rests on the count; a booking without a count is a guess.
- **Card generation** — AI-first, D5 (§3.3) — is the seed of the canvas. The invitation card the vision says "can be generated, or made in the canvas" is already generated in v1.
- **The fast guest page** (D8, §3.4) — is where the link resolves; Chat 2 carries announcements, but the invitation link still has to load fast on a low-end phone inside WhatsApp's browser.
- **The two chats** (§3.8) — the vision's "operating room", now attached to the event in v1 via TOC's own web chat: the bot's findings and the host's assignments in Chat 1, announcements and surveys to guests in Chat 2.
- **The checklist and budget** (§3.2/3.5) are the honest starting point of the vision's "Notion-style tracker"; the day-of view (§3.6) is the run room.

**v1 is the only part testable without supply.** No suppliers, no telephony, no consent surface — the bot researches vendors via web knowledge, labeled unverified, and never calls (D12 phase A; D16). It now answers two questions — *does a host come back to the event workspace between creating the event and the day itself, and do they trust the bot's drafting enough to assign it work in Chat 1?* — and every later phase depends on those answers.

Decisions made alongside this update keep the rest of the vision addable without rework (per `doc/functional-flow/v1-feasibility.md`): **D13 (approved 2026-12-25)** pins the guest-page **network profile** so the D8 budget is testable (§3.4), and **D10 (approved 2026-12-25)** settles the supplier network as a **third backend domain**, so the bot's vendor suggestions can move from web/general-knowledge research to the real supplier directory later without model rework (self-registration, D16). **D11 (defer chat) was rejected** — chat is in v1, carried by TOC's own web.

## 2. Actors

| Actor | Account? | Description |
|---|---|---|
| **Host** | Yes (email signup) | Creates and owns the event. The v1 primary user. |
| **Co-host** | Yes | Invited by host to co-manage one event (e.g., spouse, sibling). Same powers as host on that event, except deleting/transferring ownership. |
| **Guest** | **No account in v1** | Opens a **personal invitation link**, RSVPs on a fast guest-facing page; joins **Chat 2** through the same per-guest token. |
| **Bot** | No account — a system participant | Sits in **Chat 1** as the suggest-only planner (D15; D12 phase A): drafts, researches vendors from the web and general knowledge (clearly labeled unverified — no supplier directory exists yet, see phase map), reports findings, takes work assignments. **It calls nobody and books nothing; money discussions stay on calls with humans (D16).** |

## 3. Event lifecycle

```
CREATE → PLAN → INVITE → TRACK RSVPs → (day-of) RUN → WRAP UP
   (stages overlap; host moves freely between PLAN and INVITE/TRACK)
   (Chat 1 opens at CREATE; Chat 2 opens when the first invitation goes out — §3.8)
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
**Co-host editing (A1):** items show "last edited by <name>, <time>"; a save that would overwrite a newer edit keeps both versions ("edited while you were typing") instead of overwriting; removing a co-host reassigns their items to the host. No realtime sync on the planning tabs in v1 — the chats (§3.8) are the realtime surfaces, not the checklist/budget tabs.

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

**Guest-page performance budget (B6)** *(D8, approved 2026-12-22; network profile amended per D13, approved 2026-12-25)*: first view ≤ ~200 KB; card image ≤ ~120 KB (compressed JPEG/WebP, never PNG); **interactive ≤ ~1.5 s on Fast 3G / regular 4G**; on **Slow 3G** the requirement degrades to "RSVP form interactive before the card image loads" (the text-first render order already mandates this); must work inside WhatsApp's in-app browser on low-end Android; invitation text renders before the card image; the RSVP form posts as a plain form so it works without JavaScript. The card is **generated once per invitation and cached at CDN edge** — never per request.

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

### 3.8 The two chats — TOC's own web chat (D14, D15, approved 2026-12-25)

Every event gets **two chats, carried by TOC's own web chat** — no WhatsApp dependency, no third-party platform (D11 rejected). The bot participates suggest-only (D12 phase A).

**Chat 1 — planning (bot ↔ organizer(s)):**
- The bot drafts the invitation card, the checklist and the guest messages, and **researches vendors by budget and location from the web and general knowledge, clearly labeled unverified**. There is no supplier directory yet; it arrives as phase 3 via supplier self-registration (D16). In v1 every money conversation stays on calls with humans.
- The bot **reports findings** ("three decorators in your budget near the venue") and the host **assigns work** in reply ("find a DJ under ₹15k", "check parking at the venue"). The host's **assignments queue is visible** in the workspace: each assignment shows open / in progress / reported.
- **The bot cannot call or book (D12 phase A).** It may propose a vendor, draft the message to send them, and remind the host — the host makes every contact themselves.
- Host and co-host are both present; every bot output is labeled as a draft — the host selects, reviews, tweaks (D5).

**Chat 2 — guests (all guests, host, co-host, bot):**
- **Announcements and simple surveys/polls, posted by host or co-host.** Surveys are simple polls — no analytics in v1 (D17). The bot may draft them; the host reviews and sends — **the bot never posts to guests on its own.**
- **Guests participate through their per-guest token — no accounts.** The token is the same one as their invitation link: a revoked link revokes chat access too. One chat participant per guest token (companions don't exist in chat).
- **Privacy rule (A2, absolute — unchanged):** no guest data on guest-facing surfaces. The guest chat shows **names only — never phone/email**, no RSVP state, no "who is coming". Guests cannot see each other's contact details; no guest-to-guest private messaging in v1.
- Chat 2 does not replace the invitation link — the per-guest link remains the RSVP path (D6).

**Real-time infrastructure note:** TOC's own chat means **websockets and message persistence** in v1 — the significant new infrastructure cost the Owner accepted with D14. The **guest-page performance budget (D8, amended by D13) still applies to the invitation/RSVP page**; chat pages are **separate surfaces** with their own ordinary web-app budgets, so the invitation page keeps its static, zero-JS-framework, CDN-cached shape. Chat 1 sits behind the host's session and Chat 2 behind the per-guest token — neither is a public surface.

## 4. Core screens

| # | Screen | Who | Purpose |
|---|---|---|---|
| 1 | Sign up / log in | Host | Email-based, minimal |
| 2 | My events dashboard | Host | List of events with status + countdown; "Create event" |
| 3 | Create event wizard | Host | One-line description → AI-drafted form; language; functions list (3.1) |
| 4 | Event workspace (tabs: Overview / Checklist / Guests / Budget) | Host, Co-host | The main planning surface (3.2–3.6) |
| 5 | Invitation builder | Host, Co-host | Carousel **or** AI-generate → per-guest links, copy-ready messages, QR'd share image (3.3) |
| 6 | **Invitation / RSVP page (public, guest-facing)** | Guest | The performance-critical page (3.4) |
| 7 | **Planning chat — Chat 1 (bot ↔ organizer(s))** | Host, Co-host, Bot | Bot drafts, proposes vendors, reports findings; host assigns work; visible assignments queue (3.8) |
| 8 | **Guest chat / announcements — Chat 2 (token-gated)** | Guest (via per-guest token), Host, Co-host | Announcements and surveys; names only, A2 privacy rules (3.8) |

## 5. Assumptions made (confirm or correct)

1. **Guests never sign up in v1** — the per-guest invitation link is everything, **including chat identity: a guest's Chat 2 identity is their per-guest token (D6 + D14)**. Accounts are only needed once posting/liking (social app) exists.
2. **Co-host sharing is in v1** — "couple plans their wedding" implies two people managing one event; co-host conflicts resolved by last-edited attribution, not realtime sync (A1).
3. **Checklist templates per event type** remain as the instant fallback; **AI generation is the default** path for event setup, checklists, invitation design, and guest-list parsing (AI-first principle, D5).
4. **Invitation sending = manual share** (copy-ready per-guest messages + QR'd image), not automated email/SMS to guests.
5. Public events, search, and the entire social app (with the shared album) are the **final phase** — see the phase map below.
6. **INR only** in v1 (A7).
7. **Chat 2 surveys are simple polls with attributed responses** — host sees who answered what (D17); response analytics are out of v1; an anonymous per-survey option may be added later if hosts ask.

## 6. Explicitly not in v1

Public search & discovery · following · feeds · photo posting, likes, comments · **the occasion canvas (structured or free-form)** · **the supplier network — registration, listings, booking** · **bot calls to vendors or anyone, and booking (v1 is D12 phase A only)** · **the shared photo album (one per event, guest-contributed)** · vendor booking or marketplace · payments · **automated guest messaging — the bot never posts to guests on its own; email/SMS automation stays out** · mobile native apps (web only) · B2B/business accounts · **any guest data on guest-facing pages** ("who is coming" is v2 at the earliest; the guest chat shows names only).

Each cut vision element keeps a phase and a gate — see "Explicitly deferred (phase map)" below.

*Host-side notification (A8) decided 2026-12-22 (D9 rejected): in-app summary line only — no email automation of any kind in v1.*

## Explicitly deferred (phase map)

Every element of the vision (`doc/product/vision.md`) has a phase and a gate. **Two former rows — the suggest-only bot and the two chats — moved into v1 per D15 and D14 (Owner, 2026-12-25; D11 rejected).** Nothing below is cancelled; nothing below is in v1. Phase order follows `doc/product/vision.md` §4 and `doc/functional-flow/v1-feasibility.md` §2, compacted after the moves.

| Vision element | Phase | Gate (what must be true before it starts) |
|---|---|---|
| **Structured canvas view** over v1 records — functions, checklist, budget and the invitation card as one visual planning surface on the existing event | Phase 2 | None — cheap; reuses v1 records. (Free-form painting canvas is much later still.) |
| **Supplier network v0** — supplier **self-registration**: vendors create their own profiles (D16); no booking, no payments, no live availability, no hand-seeding | Phase 3 | D10 and D16 approved. No supply-side gate remains; launch/GTM focus (city, event type) is a marketing question, not a build gate. Until the directory exists, the bot's Chat 1 suggestions run on web/general knowledge, labeled unverified (§3.8). |
| **Bot calls to gather prices, then booking** — the bot calls vendors for price/availability, host approves with one tap (D12 phase B); commit rights only per D12 phase C | Phase 4 | The **D12 ladder** (approved) proving out through phase B, **and** the Owner's **may-commit** answer, **and** India telephony/consent compliance scoped (per-call consent, recording, unsolicited-communication rules). |
| **Shared album** — one album per event, any guest adds to it, host owns it, lives on the event page | Social phase | The social app opens (photo posting, likes and comments are social features — §1 Out; the album joins the event page when that phase arrives). |

Two structural notes from the feasibility read: free-form painting on the canvas is a major frontend build of its own and sits later than phase 2's structured view; host-side trackers that act (contacts, call review, shared location) come only after the v1 suggest-only bot has proven trusted in Chat 1. The Owner's remaining open questions (beachhead city/event type; may-commit) gate the supplier network and bot-call phases — **not v1, which now ships with both chats and the suggest-only bot.**

## 7. Product review adoption record

Source: `doc/product/gaps.md` (Instinct, 2026-12-21). Adopted into this flow:
- **B1–B4, B6** (v1-blocking): per-guest links & attribution (3.3/3.4), RSVP-by date (3.4), named companions (3.4), QR'd share image (3.3), guest-page performance budget (3.4).
- **A1–A7, A9** (v1-acceptable, integrated with named workarounds): co-host edit attribution, guest-list privacy rules, duplicate merging, event language, offline day-of + copy-as-text, host notes, INR/quantity×rate budget, photo handling.
- **A8** (host digest email): **rejected** (D9) — in-app summary line only.
- **B5** (single date vs functions): adopted as functions-in-one-event (D7, approved).
