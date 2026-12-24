# Occasion Canvas (TOC) — Idea & Scope

> Status: DRAFT for review — updated for D14/D15 (chat + bot in v1)
> Owner: Nitesh (final approver). Author: Tech Lead.
> This document now describes the **whole product**, not only the v1 slice. v1 is the first phase of it, not a different product.
> Sources: `doc/product/vision.md` (the Owner's product vision, 2026-12-23), `doc/functional-flow/v1-feasibility.md` (Tech Lead's feasibility read), `doc/functional-flow/v1-functional-flow.md` (current v1 flow), `doc/tech-decisions/decisions.md` (D1–D15; D10, D12, D13, D14, D15 approved 2026-12-25; D11 rejected 2026-12-25).
> Diagrams (mermaid) deferred until the flow is complex enough to need them.

## 1. Vision

A one-shot destination for **organizing all sorts of events** — and, beyond organizing, a layer to **share and discover** those events: search them, post pictures, like, share, and follow people.

In the Owner's fuller vision, TOC is an **AI-native event canvas with a supplier network behind it**:

- A web app. Someone signs up, logs in, and sees the events they organize or co-host.
- An event is created, and a group is created with it, with a moderator bot in the group. Every event gets two chats and one Notion-style tracker.
- The host gets host-side tooling, not a form: trackers, reach into the host's contacts, calls that can be recorded and reviewed, shared location, and the ability to call the people who make the party happen — the hotel, the chef, the decorator.
- It is not only chat. It is a **canvas**: the host paints what the party will look like, and the invitation card can be generated or made in the canvas.
- Everyone in the event can add photos to **one shared album** per event, owned by the host, living on the event page.
- A link, a channel, and no dependence on the RSVP: bookings mostly happen in advance, or the bot calls and asks before booking.
- Booking is in the product, and the supply is TOC's own: suppliers are identified through TOC's network and suggested by distance, budget and fit.
- A second side for suppliers: hotels, restaurants, bands, decorators, even cleaning services register on the network side and can post there.

Said in one breath: **TOC is an event workspace with a bot inside it, a canvas where the party is designed, host-side trackers that act on the host's behalf, and a supply network behind the canvas that the booking comes from.** The organizer and the supplier meet inside one product.

**AI-first company**: minimum work from the user. Wherever the user would create something (event setup, checklists, invitation cards, vendor shortlists), AI generates and the user just selects from options or tweaks — carousel of ready options as the instant fallback, generation as the default path (D5).

## 2. The two promises

Stated plainly, because they are different products and must not be confused:

| | Promise | What it means | Where it lives |
|---|---|---|---|
| **v1** | **"You will not lose the count."** | The guest count is right, attributable per guest, and available on the day. Nothing about the count is lost between the invitation going out and the caterer being booked. | v1, as scoped in `v1-functional-flow.md`, now including both chats and the suggest-only bot (D14, D15) |
| **Full product** | **"You will not do the work."** | The calls, the follow-ups, the prices, the confirmations, the chasing — done on the host's behalf, with the host able to see and check it. | Later phases (canvas, supplier network, booking and calls) |

**Rule that follows from this:** the second promise must not leak into v1's scope line. v1 is judged on the count, not on the work. The full product is judged on the work, and only after the count is trustworthy. v1 now carries the suggest-only bot and both chats (D14, D15), but the bot calls nobody and books nothing, so "you will not do the work" still belongs to the later phases.

## 3. Problem

- Organizing an event is fragmented across many jobs: venue/hotel booking, decoration, bouquets, cake, return gifts, digital invitation cards, guest lists, guest travel — each handled separately via calls, shops, and chat apps.
- This friction causes people to **scale down or skip gatherings** (fewer guests, fewer parties).
- Institutions (schools, offices) and interest groups (tech, sports) organize events regularly but with ad-hoc tooling.
- After the event, photos and memories live scattered in personal galleries and social apps, disconnected from the event itself.

The vision adds the sharpest version of the same complaint: the host does not want to make the calls. The work that stops a party from happening is the boring middle — the calls, the follow-ups, the prices, the confirmations — not the choice of venue or decor.

## 4. What TOC is: four pillars, and the album on the event page

| Part | What it is | What it does for the host |
|---|---|---|
| **1. The group and its bot** | Two chats per event, created with the event, carried by **TOC's own web chat** (D14). Structure confirmed by the Owner (2026-12-25): **Chat 1 — planning**, between the bot and the organizer(s), where the bot reports what it found and the host assigns it work; **Chat 2 — guests**, all guests present, for announcements and surveys. | The operating room: announcements to guests, the bot's questions, the record of what was decided. |
| **2. The canvas** | A visual surface where the host paints how the party will look, and where the invitation card can be generated or drawn. | The design: the shape of the evening before anything is booked or sent. |
| **3. The host's trackers** | Host-side interfaces that reach the host's contacts, review calls, share location, and call hotels, chefs and other organizers. | The work done on the host's behalf, with the host able to see and check it. |
| **4. The supplier network** | A separate side where hotels, restaurants, bands, decorators and cleaning services register and post. | Supply that exists before the host asks, so the bot can suggest by distance, budget and fit. |

**On the same page, the album.** One album per event, open to every guest, owned by the host. It is not a fifth pillar: it belongs to the event page with the canvas and the invitation, because that is the one place the host and the guests are already both looking at the same event.

How they fit:

- **The canvas is what the host means; the network is what can be delivered.** Without the canvas, the network is a directory. Without the network, the canvas is a mood board.
- **The bot is the bridge.** It reads the canvas, searches the network, and either suggests or calls. That is why the supplier side has to be TOC's own: the bot can only reason over supply it can see, price and trust.
- **The chat carries the event through time.** The canvas is set once and adjusted; the chat is where announcements, decisions and the day-of run.
- **The trackers are the host's trust surface.** Reviewed calls and shared location are not conveniences; they are the reason a host would let a bot act for them.

## 5. Event types & audiences (raw list from discussion)

| Segment | Examples |
|---|---|
| Personal / family | Anniversaries, birthdays, parties |
| Institutional | School farewells, office parties |
| Interest / pro | Tech events, sports events |
| Visibility | **Public** (searchable, shareable) or **Private** (invite-only) |

## 6. Personas

- **Personal organizer** — e.g., a family member arranging an anniversary for ~30 guests. The v1 primary user.
- **Institutional organizer** — school admin, HR/office team.
- **Professional / semi-pro organizer** — tech meetup hosts, sports event organizers.
- **Guest / attendee** — receives invitation, joins Chat 2 via their per-guest link identity (no account), travels, posts pictures, adds to the shared album.
- **Supplier / business** — a hotel, restaurant, band, decorator, or cleaning service (e.g. Snaggit) that registers on the network side, posts what it offers, and needs real bookings to keep its listing current. This is the second side of the product: the host comes once a year, the supplier is on the network every week.
- **(Possible) Business account** — the B2B side: companies or professional organizers running events on TOC.

The supplier persona is not in v1. It is the reason the product is two-sided, and it is the persona that decides whether the network is worth building (see §8, phase 3).

## 7. Business angle

- User's instinct: a **B2B lean** may be better than pure B2C (institutions/professional organizers have recurring event needs and willingness to pay).
- Exact B2B shape (SaaS for organizers? vendor marketplace? both?) — TBD. The vision points at the supplier network as the strongest candidate shape, and D3 (free to start, ads later) still stands until the Owner says otherwise.

## 8. Phased roadmap

The order is the Tech Lead's, taken from `v1-feasibility.md` §2–3 and D10–D15. It is chosen so each phase can be tested on its own, and so the expensive and irreversible choices come after the cheap evidence.

| Phase | What ships | Promise it tests | Decisions | Gate |
|---|---|---|---|---|
| **1. v1 — with both chats and the suggest-only bot** | Account, event, guest list, per-guest links, fast guest page, RSVP count, checklist, budget, day-of view — **plus** **Chat 1** (bot ↔ organizer planning; the bot reports what it found, the host assigns it work), **Chat 2** (all guests; announcements, surveys), and the **suggest-only bot** (D12 phase A: drafts the card, checklist and guest messages; researches vendors from web/general knowledge, labeled unverified (D16); calls nobody, books nothing). No supplier network, no calls, no canvas. **The shared photo album is in v1** (D20/D21): photos posted in Chat 2, stored in S3, per-event gallery view. | "You will not lose the count." | D1–D8, D10, D12, D13, D14, D15 approved; D11 rejected | Buildable; chat and bot are in v1 by Owner decision (D14, D15) |
| **2. Canvas view** | A structured canvas over what v1 already holds: functions, checklist, budget, invitation card. Card generation belongs here. No new supply. | "The party has a shape." | — | Free-form painting is a much later, separate bet |
| **3. Supplier network v0** | **Supplier self-registration** — vendors create their own profiles as they wish (D16); no booking, no payments, no live availability. | "Supply builds itself." | D10 (approved): third backend domain; D16 (approved): self-registration, no hand-seeding | No supply-side gate. Launch/GTM focus (city, event type) is a marketing question, not a build gate |
| **4. Booking, with the bot calling** | Bot gathers price and availability; host approves with one tap. Bot may commit only after phases A and B prove out, and only with explicit per-event host authorization. Telephony, consent and recording compliance (India) scoped here. | "You will not do the work." | D12 phases B and C (approved) | **Gate: D12 B/C + the may-commit answer + India consent/telecom compliance** (§9) |
| **5. Social phase** | Public discovery, follow, feeds (the shared album shipped in v1 — D20/D21). | "The memory stays with the event." | — | Discovery/follows/feeds are the remaining social build |

**What is already settled for later phases:** D13 (approved 2026-12-25) pins D8's network profile, so the guest-page budget is testable. D11's neutral channel attachment point is no longer needed: chat is in v1 on TOC's own web chat (D14).

**What is cut from v1, and why that is safe:** canvas, supplier network, host-side trackers and the shared album are all deferrable without rework. Chat and the suggest-only bot are now in v1 (D14, D15); the bot's vendor suggestions come from web/general-knowledge research, labeled unverified, until the supplier directory exists (phase 3, self-registration per D16). Every v1 element — event record, per-guest links, fast guest page, RSVP count, checklist, budget, day-of — is a prerequisite the vision builds on. A canvas needs an event behind it; a bot that suggests vendors needs the event's date, city, guest count and budget; a booking needs a guest count. v1 is also the only phase that can be tested without any supply.

With self-registration (D16) there is no supply-seeding gate; the sequence stays cheap through phase 3 and expensive from phase 4 (calls and booking) onward.

## 9. Open questions (the Owner's)

From `doc/product/vision.md` §6. The chat question is fully answered; the remaining questions block phases 3–4, not v1.

1. ~~**"Which two chats?"**~~ — **Fully answered by the Owner (2026-12-25).**
   - **Structure:** two chats per event. **Chat 1 — planning:** between the **bot and the organizer(s)**; the bot reports what it found (vendors in budget, near the location), and the **host assigns work** to the bot here — make calls, find vendors, etc. **Chat 2 — guest chat:** where **all guests** are present; announcements, surveys, general communication happen here.
   - **Platform:** **TOC's own web chat** (D14). Guests participate via their per-guest link identity (no accounts).
2. ~~"Which city and which event type is the beachhead?"~~ — **Reframed by D16 (2026-12-25):** supply is self-registered, so there is no seeding gate. The city/event-type choice is now a launch/GTM question for the Owner, not a build gate.
3. ~~"TOC's own supplier network, or integrating existing ones?"~~ — **Answered by the Owner (2026-12-25):** build, with **supplier self-registration** — no hand-seeding, no aggregator integration now (D16); JustDial/Google-type integrations may be evaluated later.
4. ~~"May the bot call vendors and commit before he approves?"~~ — **Deferred by the Owner (2026-12-25):** start with v1 (suggest-only, D12 phase A); the commit question (phase C) is revisited with real usage data — threshold-based auto-commit if adopted. India consent/telecom rules get scoped when phase B (bot calls) is designed.

## 10. Decisions made (2026-12-07, updated 2026-12-25)

1. **Primary v1 user = personal organizer** (one human planning their own event — anniversary, wedding). Institutional/B2B later. → see `tech-decisions/decisions.md` D4
2. **Organizer-first; free to start.** Monetization later via advertising once the network grows. → D2, D3
3. **Architecture: two backend apps (organizer + social), shared frontend.** → D1. **Amended by D10 (approved 2026-12-25):** the supplier network is a third backend domain (supplier accounts, listings, moderation, later bookings).
4. **Performance is a requirement**: guest-facing pages must be really fast. → D2, quantified by D8 (approved), with its network profile pinned by D13 (approved 2026-12-25).
5. ~~**Vendors stay as checklist items in v1** — no marketplace/booking.~~ **Superseded by D10 (approved 2026-12-25).** The supplier network and booking are the product, not a later phase; v1 still ships without them, but they are now the roadmap's destination rather than a deferral.
6. **D5–D9 stand unchanged.** D5 (AI-first) is strengthened, not superseded, by the bot and the canvas. D6 (per-guest links) keeps its mechanism; what weakens is the claim that attribution is the product's core promise. D7 (functions) and D8 (weight budget, as amended by D13) still apply. D9 stays rejected.
7. **D11 was REJECTED (2026-12-25) and is superseded by D14 and D15.** D14 (approved 2026-12-25): two chats per event, carried by TOC's own web chat, in v1 — Chat 1 planning (bot ↔ organizer; the bot reports, the host assigns work) and Chat 2 guests (announcements, surveys). D15 (approved 2026-12-25): v1 includes both chats and the suggest-only bot (D12 phase A) — the bot drafts the card, checklist and guest messages, researches vendors from web/general knowledge (labeled unverified until the supplier directory opens, D16), and receives work assignments in Chat 1; it calls nobody and books nothing.

**Note on D4, for the Owner's call only:** the supplier persona reopens D4's sentence "Institutional/B2B comes later". D4's "one human planning their own event" half still holds — the host is still one person. D4's status is unchanged by this document.

**Decision status (as of 2026-12-25):** D10, D12, D13, D14 and D15 are approved; D11 is rejected. D1–D9 stand as recorded in `doc/tech-decisions/decisions.md`.

## 11. Explicitly deferred

- Mermaid/flow diagrams — add once flows get complex.
- Tech stack & architecture — captured in `doc/tech-decisions/`.
- Free-form painting canvas — a major frontend build on its own, much later than the structured canvas view.
- A Notion-grade tracker — judged as its own bet, not assumed as part of the canvas.
- Payments — unavoidable once booking exists, and not before.
- Public discovery, follow, feeds — the social phase, with the shared album as its first feature.
