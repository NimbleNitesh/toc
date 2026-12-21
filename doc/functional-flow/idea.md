# Occasion Canvas (TOC) — Idea & Scope

> Status: DRAFT — raw idea organized. Functional flows to be defined next.
> Diagrams (mermaid) deferred until the flow is complex enough to need them.

## Vision

A one-shot destination for **organizing all sorts of events** — and, beyond organizing, a layer to **share and discover** those events: search them, post pictures, like, share, and follow people.

**AI-first company**: minimum work from the user. Wherever the user would create something (event setup, checklists, invitation cards), AI generates and the user just selects from options or tweaks — carousel of ready options as the instant fallback, generation as the default path (D5).

## Problem

- Organizing an event is fragmented across many jobs: venue/hotel booking, decoration, bouquets, cake, return gifts, digital invitation cards, guest lists, guest travel — each handled separately via calls, shops, and chat apps.
- This friction causes people to **scale down or skip gatherings** (fewer guests, fewer parties).
- Institutions (schools, offices) and interest groups (tech, sports) organize events regularly but with ad-hoc tooling.
- After the event, photos and memories live scattered in personal galleries and social apps, disconnected from the event itself.

## What TOC combines (two products in one)

1. **Organizer** — plan and run an event: guest list, invitations, checklist of arrangements, coordination.
2. **Social / discovery** — events (public ones) are searchable; attendees post pictures; others like, share, and follow people/events.

## Event types & audiences (raw list from discussion)

| Segment | Examples |
|---|---|
| Personal / family | Anniversaries, birthdays, parties |
| Institutional | School farewells, office parties |
| Interest / pro | Tech events, sports events |
| Visibility | **Public** (searchable, shareable) or **Private** (invite-only) |

## Personas (tentative)

- **Personal organizer** — e.g., a family member arranging an anniversary for ~30 guests.
- **Institutional organizer** — school admin, HR/office team.
- **Professional / semi-pro organizer** — tech meetup hosts, sports event organizers.
- **Guest / attendee** — receives invitation, travels, posts pictures.
- **(Possible) Business account** — the B2B side: companies or professional organizers running events on TOC.

## Business angle

- User's instinct: a **B2B lean** may be better than pure B2C (institutions/professional organizers have recurring event needs and willingness to pay).
- Exact B2B shape (SaaS for organizers? vendor marketplace? both?) — TBD.

## Feature areas (raw, unorganized)

- Event creation with public/private visibility
- Digital invitation cards
- Guest list management + RSVP
- Planning checklist per event (venue, decor, cake, gifts, travel, bouquets…)
- Photo posting per event; like & share
- Search events; follow people
- (B2B) Business/organizer accounts

## Explicitly deferred

- Mermaid/flow diagrams — add once flows get complex.
- Tech stack & architecture — capture decisions later in `doc/tech-decisions/`.

## Decisions made (2026-12-07)

1. **Primary v1 user = personal organizer** (one human planning their own event — anniversary, wedding). Institutional/B2B later. → see `tech-decisions/decisions.md` D4
2. **Organizer-first; free to start.** Monetization later via advertising once the network grows. → D2, D3
3. **Architecture: two backend apps (organizer + social), shared frontend.** → D1
4. **Performance is a requirement**: guest-facing pages must be really fast. → D2, quantified by D8 (proposed)
5. **Vendors stay as checklist items in v1** — no marketplace/booking.

## Open questions (remaining)

1. ~~Who is the primary user for v1~~ → decided (personal organizer)
2. ~~Which half is the product~~ → decided (organizer-first, free, ads later)
3. Guests need accounts? → *decided: no* — per-guest link-based RSVP, accounts only when the social phase begins (D6, proposed).
4. ~~Vendors in v1~~ → decided (checklist items only)
5. Multi-day events → *decided*: one event with multiple functions (D7, approved 2026-12-22).
