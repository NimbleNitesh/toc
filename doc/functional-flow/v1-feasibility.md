# v1 Feasibility Read — Tech Lead

> Author: Tech Lead (OpenCode), 2026-12-23. Input: `doc/product/vision.md` (Instinct PR #3), current v1 flow, D1–D9.
> Answers Instinct's request #1: what is buildable as written, what is expensive, what gets cut.

## 1. The three items Instinct flagged

### Guest-page budget (D8: ≤200 KB first view, ≤120 KB card, ≤1.5 s interactive) — **buildable; keep; pin the network profile**
The guest page is a fully static, pre-rendered per-token page: inline CSS, system fonts, zero JS framework, RSVP as a plain HTML form post. HTML+CSS ≤ ~50 KB gzipped is realistic; the 120 KB WebP card is achievable at invitation dimensions with quality ~70. The catch is arithmetic: on Chrome **Slow 3G** (400 Kbps, 400 ms RTT) even 50 KB + handshake ≈ 2 s, and 200 KB total can never be ≤1.5 s. On **Fast 3G / regular 4G** (1.6 Mbps, 150 ms RTT) it is comfortably ≤1.5 s.
**Required amendment (→ D13 proposed):** D8 must name its network profile — *Fast 3G / regular 4G for the 1.5 s interactive target; on Slow 3G the requirement degrades to "RSVP form interactive before the card image loads"*, which the text-first render order already mandates. Cache the generated card at CDN edge; generate once per invitation, never per request.

### Per-guest link model (`event/g/<token>`) — **buildable as written, cheap**
One indexed table: token → guest, with opened-at, revoked-at, replied-at. Open tracking is a server-side log on fetch (no JS). Revocation is a flag. No accounts, no PII on the page. Scales to millions of rows trivially. Cost per event ≈ zero. No change needed.

### Group picker (names-only generic link) — **buildable, two guards**
- **Idempotent token minting:** re-selecting your name must return the *same* guest token (never mint a duplicate guest).
- **Enumeration hygiene:** a names-only list is an accepted tradeoff (A2), but rate-limit the endpoint and honour per-guest revoke.
Verdict: build as written.

## 2. What the vision adds, and what it costs

| Vision element | Technical cost | Verdict for v1 |
|---|---|---|
| **Canvas** (paint the party) | A structured "canvas view" over event data (functions, checklist, budget, card) is cheap — it reuses v1 records. A free-form painting/design canvas is a major frontend build on its own. | Structured canvas view: later phase. Free-form painting: much later. **Cut from v1.** |
| **Bot in the event** | Suggest-only bot (draft card, checklist, messages, propose vendors from a curated list) = LLM orchestration, no telephony. Moderate cost. A bot that *calls and books* = telephony infra + consent + recording compliance in India (TRAI/telecom rules) + accountability for wrong commits. | Suggest-only bot: phase after v1. Calls: last, gated (→ D12 proposed). **Cut from v1.** |
| **Supplier network** | A third domain with its own account class, listings, moderation, and freshness problem. Cleanly separable from organizer and social — see D10 proposed. | **Cut from v1**; build as v0 (registration + hand-curated list, one city) when Owner approves. |
| **Group chat + moderator bot** | Highest fixed cost, least reversible platform choice (own chat vs WhatsApp — Owner's call). | **Cut from v1.** Event data model keeps a neutral "channel" attachment point so chat can attach later without rework (→ D11 proposed). |
| **Shared album** | Belongs to the social half (per vision §3). Storage + moderation, not hard. | **Cut from v1**; first feature of the social phase. |
| **Host-side trackers that act** (contacts, call review, location) | Trust surface + privacy/consent surface. | Later; only after suggest-only bot proves trusted. **Cut from v1.** |

## 3. Bottom line

- **v1 as written is buildable and survives the vision intact** — every v1 element (event record, per-guest links, fast guest page, RSVP count, checklist, budget, day-of) is a prerequisite the vision builds on. Nothing in v1 gets cut.
- **The vision's expensive parts (canvas painting, bot calls, supplier network, chat) are all deferrable without rework**, provided two cheap things are done now: (a) the event data model keeps a channel attachment point (D11), (b) D8's network profile is pinned (D13).
- v1's promise stays *"you will not lose the count"*; the vision's promise (*"you will not do the work"*) is a later-phase claim that must not leak into v1's scope line.
- The Owner's open questions (which two chats; beachhead city/event-type; built-vs-integrated supply; bot commit rights + India consent/telecom rules) block phases 3–5, not v1.
