# Occasion Canvas (TOC) v1 — Functional Flow (Personal Event Organizer)

> Status: DRAFT for review. Companion to `idea.md`. Updated 2026-12-22 to adopt the product gaps review (`doc/product/gaps.md`).
> Scenario this must serve perfectly: *a son plans his parents' 25th anniversary*; *a couple plans their own wedding*.

## 1. Scope of v1

**In:** One registered host (optionally with a co-host) creates and plans a **private** event end-to-end: guest list → per-guest digital invitations → attributable RSVP tracking → planning checklist → budget → day-of view.

**Out (deferred):** public event search/discovery, follow, feeds, photo posting/likes (social app), vendor marketplace/booking, payments, business accounts.

**Business model in v1:** free. No pricing surfaces anywhere.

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
- Date & time — single headline date, **plus an ordered list of functions** (name, date, time, venue — e.g., mehndi / sangeet / wedding / reception). Checklist, budget, guests, and RSVPs stay at event level. *(proposed — D7)*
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
- **Per-guest invitation links (B1)** *(proposed — D6)*: every guest gets a durable personal link `event/g/<guest-token>`. Opening it is recorded server-side ("opened at"). The host shares from a **copy-ready message per guest** (text + that guest's link) pasted into WhatsApp themselves.
  - Guests tab states per guest: **not opened / opened, no reply / replied** + a "not replied" filter — the host's real question ("who have I not heard from") is answerable.
  - **Revoke link** per guest for wrong-person cases.
  - **Generic event link** for one-post-in-the-family-group cases: visitor picks their name from a list, then receives their personal link. The list shows **names only** — never phone/email/RSVP data (A2).
- **Digital invitation — two paths (AI-first):**
  1. **Carousel**: pick from ready-made template designs per event type → fill details. Instant, zero wait.
  2. **Generate your own**: describe the vibe in one line ("elegant golden anniversary card, photo of mom & dad") → AI generates card design + wording → host regenerates or tweaks (text/colors/layout) until happy.
- The exported artifact is a **flat share image with a fixed footer strip containing the event's short link and a QR code** — the QR survives forwarding/printing, so the forward chain never loses the RSVP path. Card generation emits a **web version** (guest page) and a **print-and-share version** (image). (B4) *(QR/link-in-image proposed — D6)*
- **Uploaded photos (A9)**: render into the card only; visible to the host alone; deletable by the host; never used for training; only the flat image is shared — the source photo never travels with the card.
- Sending is manual share (no email/SMS to guests in v1 — no deliverability/cost complexity).

### 3.4 Guest RSVP (no login)
Guest opens their personal link → **fast, mobile-first page** (see budget below) showing the card, event details + function schedule, venue map link, countdown, **host notes block** (dress code, parking, gates, who to call — A6) and a tap-to-call/WhatsApp-host link.
- RSVP options: Going / Can't come / Maybe, plus number of accompanying people, plus an optional one-line message.
- **RSVP-by date (B2)**: one field on the event; shown on the guest page as a countdown; after it passes the page shows a soft label ("RSVPs closed, ask <host> if you are late") — late replies still recorded.
- **Companions are named rows (B3)**: guest adds companions (name + optional "child" tick), capped by an optional per-guest allowance the host sets (0 / 1 / 2 / no limit).
- **Privacy rule (A2, absolute)**: no guest data appears on any guest-facing page, ever. No "who is coming" in v1. One line of copy asks guests not to forward (surprise-party case). Invitation links stop resolving a few days after the event date.

**Guest-page performance budget (B6)** *(proposed — D8)*: first view ≤ ~200 KB; card image ≤ ~120 KB (compressed JPEG/WebP, never PNG); interactive ≤ ~1.5 s on a throttled 3G profile; must work inside WhatsApp's in-app browser on low-end Android; invitation text renders before the card image; the RSVP form posts as a plain form so it works without JavaScript.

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
5. Public events, search, and the entire social app are phase 2.
6. **INR only** in v1 (A7).

## 6. Explicitly not in v1

Public search & discovery · following · feeds · photo posting, likes, comments · vendor booking or marketplace · payments · guest-facing messaging or automated guest reminders · mobile native apps (web only) · B2B/business accounts · **any guest data on guest-facing pages** ("who is coming" is v2 at the earliest).

*Host-side notification (A8) is pending an Owner decision (D9): either in-app summary only, or in-app + a weekly digest email to the host's own address (never guests).*

## 7. Product review adoption record

Source: `doc/product/gaps.md` (Instinct, 2026-12-21). Adopted into this flow:
- **B1–B4, B6** (v1-blocking): per-guest links & attribution (3.3/3.4), RSVP-by date (3.4), named companions (3.4), QR'd share image (3.3), guest-page performance budget (3.4).
- **A1–A7, A9** (v1-acceptable, integrated with named workarounds): co-host edit attribution, guest-list privacy rules, duplicate merging, event language, offline day-of + copy-as-text, host notes, INR/quantity×rate budget, photo handling.
- **A8** (host digest email): pending Owner decision (D9).
- **B5** (single date vs functions): proposed as functions-in-one-event (D7), pending Owner decision.
