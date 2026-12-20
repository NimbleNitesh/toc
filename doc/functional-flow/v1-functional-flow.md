# TOC v1 — Functional Flow (Personal Event Organizer)

> Status: DRAFT for review. Companion to `idea.md`.
> Scenario this must serve perfectly: *a son plans his parents' 25th anniversary*; *a couple plans their own wedding*.

## 1. Scope of v1

**In:** One registered host (optionally with a co-host) creates and plans a **private** event end-to-end: guest list → digital invitations → RSVP tracking → planning checklist → budget → day-of view.

**Out (deferred):** public event search/discovery, follow, feeds, photo posting/likes (social app), vendor marketplace/booking, payments, business accounts.

**Business model in v1:** free. No pricing surfaces anywhere.

## 2. Actors

| Actor | Account? | Description |
|---|---|---|
| **Host** | Yes (email signup) | Creates and owns the event. The v1 primary user. |
| **Co-host** | Yes | Invited by host to co-manage one event (e.g., spouse, sibling). Same powers as host on that event, except deleting/transferring ownership. |
| **Guest** | **No account in v1** | Receives an invitation link, RSVPs via a fast guest-facing page. |

## 3. Event lifecycle

```
CREATE → PLAN → INVITE → TRACK RSVPs → (day-of) RUN → WRAP UP
   (stages overlap; host moves freely between PLAN and INVITE/TRACK)
```

### 3.1 Create event
AI-first and low-effort. Host describes the occasion in **one line** (e.g., "Parents' 25th wedding anniversary party for ~30 guests at a hotel on Dec 20") — AI fills the form as a draft:
- Event name (e.g., "Sharma 25th Anniversary")
- Event type → drives the default checklist template (anniversary, wedding, birthday, party, other)
- Date & time (single date in v1)
- Venue: free-text name + address (no vendor booking — just a place to write it)
- Visibility: **private by default** (public events are a later, social-app feature)
- Optional: total budget, guest count estimate

Everything is editable; the host can also skip AI and fill the form manually.

### 3.2 Plan — checklist
Two ways, user picks whichever is less work:
- **AI-generated checklist** (default): from the event description, AI proposes the full arrangement list (venue booking, decoration, cake, bouquets, return gifts, invitation card, guest travel, photography…) with sensible suggested items. Host regenerates, adds, removes, edits.
- **Template checklist** (fallback/instant): pre-seeded by event type.

Each checklist item: title, status (todo / in progress / done), owner (host or co-host), cost (optional), due date (optional), notes.

### 3.3 Guest list & invitations
- Host adds guests: name + phone and/or email. **AI parses messy pasted input** — paste WhatsApp text, a rough list, or shorthand ("Ramesh uncle 98xxx") and it becomes structured guest entries to confirm.
- **Digital invitation — two paths (AI-first):**
  1. **Carousel**: pick from ready-made template designs per event type → fill details. Instant, zero wait.
  2. **Generate your own**: describe the vibe in one line ("elegant golden anniversary card, photo of mom & dad") → AI generates card design + wording → host regenerates or tweaks (text/colors/layout) until happy.
- Host gets:
  - a **shareable link** (the primary channel — designed to be pasted into WhatsApp)
  - a share-as-image export
- Sending is manual share (no email/SMS automation in v1 — avoids deliverability/cost complexity).

### 3.4 Guest RSVP (no login)
Guest opens the invitation link → **fast, mobile-first page** showing the card, event details, venue map link, and a countdown.
- RSVP options: Going / Can't come / Maybe, plus number of accompanying people, plus an optional one-line message.
- No account, minimal taps, page works great on a phone over mobile data.
- Host sees live RSVP status per guest in the dashboard.

### 3.5 Budget
- Simple roll-up: planned vs actual cost per checklist item, total per event, plus a per-guest indicative cost (total ÷ confirmed guests).
- No payments, no vendor payouts in v1.

### 3.6 Run (day-of)
- Event dashboard shows: confirmed guest count, unresolved checklist items, full guest list with RSVP status, venue address (tap → maps), and any notes.

### 3.7 Wrap up
- Host marks the event complete; checklist/budget become a record.
- v1 stops here. *(Social app will later pick up from here: photo album, sharing.)*

## 4. Core screens

| # | Screen | Who | Purpose |
|---|---|---|---|
| 1 | Sign up / log in | Host | Email-based, minimal |
| 2 | My events dashboard | Host | List of events with status + countdown; "Create event" |
| 3 | Create event wizard | Host | One-line description → AI-drafted form (3.1) |
| 4 | Event workspace (tabs: Overview / Checklist / Guests / Budget) | Host, Co-host | The main planning surface (3.2–3.6) |
| 5 | Invitation builder | Host, Co-host | Carousel of templates **or** AI-generate your own → link/image (3.3) |
| 6 | **Invitation / RSVP page (public, guest-facing)** | Guest | The performance-critical page (3.4) |

## 5. Assumptions made (confirm or correct)

1. **Guests never sign up in v1** — the invitation link is everything. Accounts are only needed once posting/liking (social app) exists.
2. **Co-host sharing is in v1** — "couple plans their wedding" implies two people managing one event.
3. **Checklist templates per event type** remain as the instant fallback; **AI generation is the default** path for event setup, checklists, invitation design, and guest-list parsing (AI-first principle, D5).
4. **Invitation sending = manual share** (link/image), not automated email/SMS.
5. Public events, search, and the entire social app are phase 2.

## 6. Explicitly not in v1

Public search & discovery · following · feeds · photo posting, likes, comments · vendor booking or marketplace · payments · notifications beyond in-app · mobile native apps (web only) · B2B/business accounts.
