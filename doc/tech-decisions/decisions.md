# TOC — Tech & Architecture Decisions

> Log of agreed decisions. Newest at the bottom. Functional scope lives in `doc/functional-flow/`.

| # | Date | Decision | Rationale / notes |
|---|------|----------|-------------------|
| D1 | 2026-12-07 | **Two backend domains, one frontend.** "Organizer" app and "Social network" app are separate services; the frontend is shared/common. Microservice-style architecture. | Clean domain separation; each side can evolve and scale independently. |
| D2 | 2026-12-07 | **Performance is a first-class requirement.** The website is client-facing and must be really fast (guests open invitation/RSVP pages from chat links). | Guest-facing pages have zero tolerance for slowness — guests don't care about the product yet. |
| D3 | 2026-12-07 | **Free to start.** Monetization is deferred: once the network grows, businesses can advertise their products (e.g., vendors reaching event planners). | Growth before revenue; implies architecture should keep event/attendee data clean for a future ads layer. |
| D4 | 2026-12-07 | **V1 = single organizer.** Start with the easier product: one human creating and planning their own events (anniversary, wedding). Institutional/B2B comes later. | Smallest useful core; validate the organizer utility first. |
| D5 | 2026-12-07 | **AI-first product principle: minimum work from the user.** AI generation is the default creation path wherever users produce content (invitation cards, checklists, event setup) — with a carousel/templates as the instant fallback. The user selects, reviews, and tweaks; the machine drafts. | Company identity. Reduces every creation flow to "describe it in one line → pick from generated options". |
