# Occasion Canvas v1 — System Overview (High-Level Design)

> Status: DRAFT for review
> Scope: v1 as defined in `doc/functional-flow/v2-functional-flow.md` (canonical v1 scope), plus the event photo album approved in D20/D21 (photos posted in Chat 2, S3 via presigned uploads, per-event gallery view, `toc-core`-owned media domain). Decisions: `doc/tech-decisions/decisions.md` D1–D21 (D11 rejected, superseded by D14/D15; all others approved).
> Audience: implementers of `toc-core`, `toc-chat`, `toc-bot`, `toc-network`, `toc-web`.
> This document describes the approved architecture (D18/D19) at the system level. Per-service API contracts, schemas and runbooks belong in separate documents.

## 1. Scope, constraints and design principles

**v1 in one line:** one registered host (optionally a co-host) plans a private event end-to-end — guest list, per-guest invitations, attributable RSVPs, checklist, budget, day-of view — with two built-in chats, a suggest-only AI bot, and a per-event photo album (D20/D21).

**Five apps (D18):**

| App | Language / stack | Role |
|---|---|---|
| `toc-core` | Rust (axum, tokio, sqlx, aws-sdk-rust) | Hosts, events, event memory, media/album domain, access control for bot/chat; owns the per-guest token identity |
| `toc-chat` | Rust (axum, tokio, sqlx, aws-sdk-rust) | Event chat: two chats per event (Chat 1 planning, Chat 2 guests), WebSocket gateway |
| `toc-bot` | Python (LangChain / LangGraph) | Suggest-only AI agents: drafts, web vendor research, assignment queue |
| `toc-network` | Rust (axum, tokio, sqlx) | Supplier self-registration; **stub in v1** — interface defined, minimal implementation |
| `toc-web` | Next.js (React) | One web app: host/co-host UI, guest chat route, BFF routes |

**Data (D19):** PostgreSQL per service (logical database per service), DynamoDB for flexible event-kind memory and bot state, S3-compatible storage + CDN for cards, guest pages and chat attachments. **No Redis in v1.**

**Design principles:**

1. **One owner per dataset.** A service reads another service's data only through its API. No shared tables, no cross-service SQL.
2. **The guest page is a tiny server-rendered document (no-store) on toc-core origin; only heavy assets (card, media) are CDN-cached.** Rendering at the origin gives reliable `opened_at` and instant revocation; at ≤~50 KB gzipped the budget (D8/D13) still holds — text-first, zero JS, plain-form RSVP. The card is generated once per invitation and CDN-cached (D13).
3. **The bot proposes; the human commits.** Every bot output is a draft or a labeled finding. Accepted data is written by `toc-core` on an explicit host action (D5, D12 phase A, D15).
4. **No hidden side effects.** The bot has no telephony, booking, payment or guest-messaging capability in v1 — enforced by tool allowlist and service permissions, not by prompt instructions.
5. **Boring infrastructure first.** Single region, single chat instance, in-process WebSocket fan-out, managed Postgres, DynamoDB on-demand. Scale-out paths are named but not built.

**Explicitly out of v1:** canvas, supplier directory (phase 3), bot calls/booking (phase 4), public discovery/feeds, payments, business accounts, native apps, automated guest messaging. **In v1 (D20/D21):** the photo album — guests post photos in Chat 2, stored in S3 via presigned uploads, viewable in a per-event gallery; the media domain is owned by `toc-core` (§3.1, §4.5, §6.1).

## 2. Architecture overview

```mermaid
flowchart LR
  subgraph Clients["Clients"]
    Host["Host / Co-host<br/>browser"]
    Guest["Guest<br/>browser (WhatsApp in-app)"]
  end

  subgraph Edge["Edge"]
    CDN["CDN<br/>S3-compatible origin"]
    Web["toc-web<br/>Next.js + BFF routes"]
  end

  subgraph Services["Backend services"]
    Core["toc-core<br/>Rust / axum"]
    Chat["toc-chat<br/>Rust / axum + WebSocket"]
    Bot["toc-bot<br/>Python / LangGraph"]
    Net["toc-network<br/>Rust / axum (STUB)"]
  end

  subgraph Data["Data"]
    CorePG[("PostgreSQL<br/>core")]
    ChatPG[("PostgreSQL<br/>chat")]
    NetPG[("PostgreSQL<br/>network")]
    Mem[("DynamoDB<br/>event_memory")]
    BotState[("DynamoDB<br/>bot_state")]
    S3[("S3<br/>guest pages, cards, media, attachments")]
  end

  subgraph External["External"]
    LLM["LLM provider"]
    WebSearch["Web search / fetch"]
    Mail["Transactional email<br/>(host only)"]
  end

  Host --> Web
  Guest --> CDN
  Guest -->|"RSVP POST /g/token/rsvp"| Core
  Guest -->|"gallery API (token)"| Core
  Guest -->|"presigned PUT (media)"| S3
  Guest -->|"Chat 2 WebSocket (token)"| Chat
  Host -->|"Chat WebSocket (ticket)"| Chat
  Web --> Core
  Web --> Chat
  Web --> Bot
  Web --> Net
  Core --> CorePG
  Core --> Mem
  Core --> S3
  Core -->|"internal API"| Bot
  Core -->|"internal API"| Chat
  Chat --> ChatPG
  Chat -->|"invoke / post reply"| Bot
  Chat -->|"token introspection"| Core
  Bot --> BotState
  Bot -->|"read event context"| Core
  Bot --> S3
  Bot --> LLM
  Bot --> WebSearch
  Core --> Mail
  Net --> NetPG
  CDN --> S3
```

**Data ownership at a glance:**

| Data | Owner | Store | Notes |
|---|---|---|---|
| Hosts, sessions, events, functions, co-hosts | `toc-core` | Postgres `core` | Relational, transactional |
| Guests, per-guest tokens, RSVPs, companions | `toc-core` | Postgres `core` | Token stored as SHA-256 hash; PII never leaves core |
| Checklist, budget lines, invitation/card metadata, asset keys | `toc-core` | Postgres `core` | Accepted data only |
| Media / album (media table, event scope, uploader = guest token or host, S3 keys) | `toc-core` | Postgres `core` + S3 `media/` | D21 (approved): `toc-chat` stores only media references |
| Event-kind-specific memory (flexible schema) | `toc-core` | DynamoDB `event_memory` | Keyed by `event_id` + `kind`; schema not settled (D19) |
| Chats, members, messages, polls, votes, read cursors | `toc-chat` | Postgres `chat` | Chat 2 stores display names only; photo messages store media references only (D21) |
| Bot threads, checkpoints, assignment queue, research cache, drafts | `toc-bot` | DynamoDB `bot_state` | Large artifacts in S3 |
| Supplier profiles / listings | `toc-network` | Postgres `network` | Stub schema in v1 |
| Card images, share images, media objects, chat attachments | `toc-core` / `toc-chat` | S3 + CDN | Keys owned by the writing service; media objects owned by `toc-core` (D21). Guest-page HTML is **not** in S3 — it is server-rendered by `toc-core` origin (`no-store`) |

## 3. Services

### 3.1 `toc-core`

**Responsibilities**

- Host and co-host accounts: email signup/login, argon2id password hashing, email verification and password reset (transactional email to the host only — D9 forbids guest email automation).
- Sessions: issue/rotate/revoke host JWTs and refresh tokens; publish JWKS for `toc-web` and `toc-chat`.
- Events: event record, ordered functions (D7), visibility (private), language, venue, budget estimate; event membership and roles (`host`, `cohost`).
- Event memory: flexible, event-kind-specific fields in DynamoDB `event_memory` (e.g., per-kind defaults, AI draft context, structured host notes). Postgres holds the stable relational core; DynamoDB holds what is not yet schema-settled.
- Guest list: guests, duplicate merge, per-guest token minting/revocation, names-only generic group link (idempotent token minting, rate-limited).
- RSVPs: Going / Can't come / Maybe, named companions with child tick, per-guest allowance, RSVP-by date, one-line message; open tracking.
- Checklist and budget: items, co-host edit attribution and conflict copies, INR whole-rupee budget lines with quantity × rate.
- Invitations: card versions (carousel or AI-generated), QR + short-link footer, share image, **server-rendered guest page** (`no-store`; `opened_at` logged on fetch; revocation is immediate at origin — no CDN purge races).
- **Media / album (D20, D21 — approved, v1):** owns the media domain — the `media` table (event-scoped; uploader = guest token or host; kind, S3 key, content type, size, created_at, deleted_at), **presigned S3 uploads** (short TTL, content-type and size constrained, key minted by `toc-core`), and the **gallery API**: token-authorized view for guests (event-scoped, display names only) and host-JWT manage/delete. Chat is where photos enter; the album is an event asset. If media volume ever demands it, the media domain can split into its own service without touching chat's schema.
- Access control: the authority for "who may see/do what" — event membership, guest token introspection, bot/chat permission checks.
- Internal event emission: `event.created`, `event.updated`, `guest.token_revoked`, `invitation.published` to `toc-chat` and `toc-bot` (transactional outbox in Postgres, at-least-once delivery, idempotent consumers).

**Owned data:** Postgres `core` (hosts, sessions, events, event_members, event_functions, guests, guest_tokens, rsvps, rsvp_companions, checklist_items, checklist_item_versions, budget_lines, invitations, assets, media); DynamoDB `event_memory`; S3 prefixes `cards/`, `share/`, `card-source/`, `media/`.

**Explicit non-responsibilities**

- Does not store or serve chat messages, chat membership or read state (that is `toc-chat`).
- Does not store photo bytes in Postgres; media objects live in S3 and are referenced by the `media` table. Does not own chat message rows — `toc-chat` stores only media references in photo messages (D21).
- Does not run LLM calls, prompts or agent state (that is `toc-bot`).
- Does not own supplier profiles or listings (that is `toc-network`).
- Does not send email/SMS/WhatsApp to guests (manual host share only).
- Does not render the host UI; `toc-web` does.

**Interfaces:** public guest endpoints (`GET /event/g/{token}` origin-rendered, `POST /event/g/{token}/rsvp`, `GET /e/{short_code}` names-only picker, `POST /e/{short_code}/claim`); host API behind `toc-web` BFF (`/api/v1/...`, JWT); media endpoints (`/api/v1/events/{event_id}/media/...` — guest token for upload/gallery view, host JWT for manage/delete); internal API for `toc-chat` and `toc-bot` (`/internal/...`, service token).

### 3.2 `toc-chat`

**Responsibilities**

- Two chats per event (D14): **Chat 1 — planning** (host, co-host, bot) created at event creation; **Chat 2 — guests** (host, co-host, all non-revoked guests, bot as drafter) opened when the first invitation is published.
- Message persistence, ordering, idempotent send (`client_msg_id`), read cursors, offline catch-up (`since` cursor).
- WebSocket gateway: connection auth (host ticket or guest token), membership check, in-process fan-out hub, heartbeat.
- Chat 2 announcements and simple polls/surveys (D17): poll message, options, attributed votes (default), no analytics.
- Bot invocation hook: on a Chat 1 message that mentions/addresses the bot or on an explicit invoke, call `toc-bot` asynchronously and accept its reply as a `bot` participant message.
- Photo messages in Chat 2 (D20/D21 — approved, v1): `toc-chat` stores only a **media reference** (`media_id`, optional thumbnail key) in the message row; the bytes and the media record belong to `toc-core`.

**Owned data:** Postgres `chat` (chats, chat_members, messages, polls, poll_options, poll_votes, read_cursors, attachments); S3 prefix `chat-attachments/` (reserved; photo bytes live under `toc-core`'s `media/` prefix per D21).

**Explicit non-responsibilities**

- Does not own identity, guest tokens, event membership or PII; it validates against `toc-core` and caches the result briefly.
- Does not own media records, presigned uploads or the gallery API (that is `toc-core`, D21); it only references media in photo messages.
- Does not run the bot; it only invokes `toc-bot` and relays replies.
- Does not send push notifications, email or WhatsApp messages in v1.
- Does not store guest phone/email; Chat 2 shows display names only.

**Scaling limitation (stated honestly):** WebSocket fan-out is **in-process** — each `toc-chat` instance holds its own connection registry. A message written on instance A is delivered only to sockets on instance A. v1 therefore runs **one `toc-chat` instance** (single point of failure and a vertical scaling ceiling). Two cheap upgrades exist when needed: (a) Postgres `LISTEN/NOTIFY` as a cross-instance bridge, (b) a shared pub/sub (Redis/NATS) — both deferred, no Redis in v1 (D19).

### 3.3 `toc-bot`

**Responsibilities**

- Suggest-only AI agents (D12 phase A, D15) built with LangChain/LangGraph: draft event form, draft invitation card, draft checklist, parse messy guest lists, draft guest messages/announcements/polls, research vendors on the web.
- Vendor research is **web/general-knowledge based** (no supplier directory exists in v1) and every result is labeled **unverified** with source URL and retrieval time.
- Assignment queue: host assigns work in Chat 1 ("find 3 caterers near the venue under ₹X/plate"); the bot records, processes and reports back in Chat 1.
- Bot state: LangGraph threads/checkpoints, assignment queue, draft artifacts, research cache (DynamoDB `bot_state`, TTL on cache).

**Owned data:** DynamoDB `bot_state` (threads, checkpoints, assignments, drafts, research cache); S3 prefix `bot-artifacts/` for large payloads (card previews, long research reports).

**Explicit non-responsibilities**

- **Never calls, never books, never pays, never messages guests unprompted** (D12 phase A, D15). No telephony, SMS, WhatsApp, email or payment integrations exist in its tool allowlist.
- Does not write accepted event data; it returns drafts and findings. `toc-core` writes only when the host accepts.
- Does not own event data, guest PII or chat history; it reads a redacted event context from `toc-core` and receives the triggering Chat 1 message from `toc-chat`.
- Does not post to Chat 2 directly; a Chat 2 announcement drafted by the bot is sent by the host from `toc-web` and attributed to the host.
- Does not make access-control decisions; `toc-core` and `toc-chat` enforce them.

**Interfaces:** internal only (`/internal/bot/...`, service token). No public ingress.

### 3.4 `toc-network` (stub in v1)

**Responsibilities in v1**

- Deployed and reachable internally; exposes the **defined interface** for supplier self-registration (D16): supplier profile create/read/update, listing create/read, health check. Minimal implementation: schema + CRUD skeleton behind the contract; no moderation, no search ranking, no booking.
- Optional from the client-facing UI (D18): `toc-web` does not link to it in v1; hosts use their own vendors.

**Owned data:** Postgres `network` (suppliers, supplier_profiles, listings — stub schema).

**Explicit non-responsibilities**

- No booking, payments, availability, calls, reviews or moderation in v1.
- Not queried by `toc-bot` in v1 (vendor research is web-based, unverified).
- No hand-seeding, no aggregator integration (D16).

**Why a stub now:** the interface and service boundary are fixed so phase 3 can fill the implementation without touching `toc-core`, `toc-chat` or `toc-bot` contracts.

### 3.5 `toc-web`

**Responsibilities**

- One Next.js React app: signup/login, events dashboard, create-event wizard, event workspace (Overview / Checklist / Guests / Budget), invitation builder, Chat 1, Chat 2 (host/co-host), guest chat route (`/chat/g/{token}`), day-of view, the **event gallery view** and the **photo-upload control in Chat 2** (request presigned PUT from `toc-core`, upload to S3, then post the media reference to `toc-chat`).
- BFF routes: hold the host session in httpOnly cookies, attach the access JWT to service calls, mint short-lived WebSocket tickets, never expose service tokens to the browser.
- Guest chat route: exchanges the per-guest token for a chat session and connects to `toc-chat`; the performance-critical RSVP page is **not** served by `toc-web` (see §6).

**Owned data:** none persistent (session cookies only).

**Explicit non-responsibilities**

- Does not serve the guest RSVP page (static, CDN-served).
- Does not contain business logic that belongs to a service; it renders and proxies.
- No native apps, no CLI in v1 (D18).

## 4. Key flows

### 4.1 Create event + AI draft (`toc-web` → `toc-core` → `toc-bot`)

```mermaid
sequenceDiagram
  autonumber
  actor H as Host
  participant W as toc-web (BFF)
  participant C as toc-core
  participant B as toc-bot
  participant CH as toc-chat
  participant PG as Postgres core
  participant D as DynamoDB
  participant L as LLM

  H->>W: one-line occasion description
  W->>C: POST /api/v1/events/draft (host JWT)
  C->>C: verify JWT, rate limit
  C->>B: POST /internal/bot/drafts/event (service token, redacted context)
  B->>D: load thread state (bot_state)
  B->>L: draft event form (name, type, language, functions, venue, budget)
  L-->>B: structured draft (JSON schema validated)
  B->>D: checkpoint draft
  B-->>C: draft payload + draft_id
  C-->>W: draft (not yet an event)
  W-->>H: review / edit draft
  H->>W: accept
  W->>C: POST /api/v1/events (accepted fields)
  C->>PG: insert event, functions, event_member(host)
  C->>D: write event_memory (event-kind fields)
  C->>CH: POST /internal/chats (kind=planning, members=host, bot)
  CH-->>C: chat_id (Chat 1)
  C->>B: event.created (outbox, at-least-once)
  B->>CH: POST /internal/chats/{chat_id}/messages (bot welcome + next steps)
  C-->>W: event_id
  W-->>H: event workspace + Chat 1

  Note over W,B: Checklist draft follows the same pattern
  H->>W: request checklist draft (wizard or Chat 1)
  W->>C: POST /api/v1/events/{id}/drafts/checklist
  C->>B: invoke tool draft-checklist (event context)
  B->>L: draft checklist items
  L-->>B: items (title, suggested cost, due date)
  B-->>C: draft items + draft_id
  C-->>W: draft items
  H->>W: accept / edit
  W->>C: POST /api/v1/events/{id}/checklist/import
  C->>PG: insert checklist_items (accepted)
```

**Notes**

- The draft is not persisted as an event until the host accepts; the manual form path skips `toc-bot` entirely.
- `toc-core` sends `toc-bot` a **redacted** context: event fields, counts, budget shape — never guest phone/email.
- Chat 1 is created by `toc-core` calling `toc-chat`; the bot is a member from the start and posts its welcome through the chat internal API.

### 4.2 Send invitation (token minting, QR'd image generation, static page upload)

```mermaid
sequenceDiagram
  autonumber
  actor H as Host
  participant W as toc-web (BFF)
  participant C as toc-core
  participant PG as Postgres core
  participant S3 as S3
  participant CDN as CDN
  participant CH as toc-chat

  H->>W: finalize card + guest list, click "Generate invitations"
  W->>C: POST /api/v1/events/{id}/invitations (host JWT, card_version_id)
  C->>PG: load event, functions, card version, guests
  loop each guest without an active token
    C->>C: mint token (128-bit random), store SHA-256 hash + token_id
    C->>PG: insert guest_tokens (guest_id, token_hash, minted_at)
  end
  C->>C: render card image once per card version (WebP, <=120 KB, q~70)
  C->>S3: PUT cards/{event}/{card_version}.webp (immutable)
  C->>C: render share image with short link + QR footer (print-and-share)
  C->>S3: PUT share/{event}/{card_version}.png
  C->>PG: insert invitation record + asset keys
  Note over C: guest pages are server-rendered at request time (no-store) — nothing to upload or purge
  C-->>W: per-guest links, copy-ready messages, share image URL
  W-->>H: copy-ready per-guest messages + share image
  H->>H: share manually via WhatsApp (outside the system)
  C->>CH: invitation.published (outbox) -> open Chat 2
  CH->>CH: create Chat 2 (host, co-host, all non-revoked guests, bot as drafter)
```

**Notes**

- Token minting is idempotent per guest: re-running generation reuses the existing token; a revoked token is never silently reissued.
- The card image is generated **once per invitation/card version**, not per guest and never per request (D13). The per-guest HTML differs only in the token-bound form action, greeting and open pixel.
- The QR footer encodes the event short link (generic link), not a personal token, so a forwarded or printed card never leaks a guest's identity.
- On event edit (date, venue, notes, card), `toc-core` re-renders affected pages, uploads new versions and purges the CDN paths.

### 4.3 Guest opens link and RSVPs (token auth, CDN static page, plain-form POST)

```mermaid
sequenceDiagram
  autonumber
  actor G as Guest
  participant C as toc-core
  participant PG as Postgres core
  participant CDN as CDN

  G->>C: GET /event/g/{token} (WhatsApp in-app browser)
  C->>PG: token hash lookup, revoked_at check
  C->>PG: update guest_tokens.opened_at if null
  C-->>G: server-rendered HTML (inline CSS, text-first, no JS, no-store)
  G->>CDN: GET card image (immutable, CDN-cached)
  CDN-->>G: WebP <=120 KB
  G->>C: POST /event/g/{token}/rsvp (application/x-www-form-urlencoded, no JS)
  C->>PG: lookup token_hash, check revoked_at, event active
  C->>PG: validate companions vs allowance, upsert rsvp + companions, set replied_at
  C-->>G: minimal HTML confirmation (inline CSS, no JS)
```

**Notes**

- The guest page is **server-rendered by `toc-core` origin** (`no-store`) — the same fetch logs `opened_at`, so open tracking is exact (no pixel to block) and revocation is instant (no CDN purge race). Only the heavy card/assets come from the CDN. `toc-web` never serves it.
- Token validation is a hash lookup (`SHA-256(token)`), a revocation check and an event-state check. No account, no cookie, no session.
- The RSVP POST is a plain HTML form: works with JavaScript disabled and inside WhatsApp's in-app browser. The response is a small server-rendered HTML page (no JS framework).
- Revocation: `toc-core` sets `revoked_at`; the page lookup and the RSVP POST both reject immediately (410), and `toc-chat` is notified to close the guest's Chat 2 socket.

### 4.4 Chat message flows

#### 4.4.1 WebSocket connect and auth

```mermaid
sequenceDiagram
  autonumber
  participant Cl as Client (host browser or guest chat route)
  participant W as toc-web (BFF)
  participant CH as toc-chat
  participant C as toc-core

  alt Host / co-host
    Cl->>W: open chat (session cookie)
    W->>C: POST /internal/ws-tickets (host JWT, event_id, chat_kind)
    C-->>W: short-lived WS ticket (60 s, single use)
    W-->>Cl: ticket
    Cl->>CH: WS /ws?event_id=...&chat=planning|guests (Bearer ticket)
    CH->>CH: verify ticket signature + expiry + audience
  else Guest (Chat 2 only)
    Cl->>CH: WS /ws?event_id=...&chat=guests (Bearer guest token)
    CH->>C: POST /internal/guest-tokens/introspect (token_hash)
    C-->>CH: guest_id, event_id, display_name, revoked=false
  end
  CH->>CH: check membership (Chat 1: host/co-host/bot; Chat 2: host/co-host + non-revoked guests)
  CH->>CH: register connection in in-process hub (chat_id, participant_id)
  CH-->>Cl: ready + last_message_cursor
  Cl->>CH: fetch backlog since cursor (REST or WS replay)
```

#### 4.4.2 Chat 1 message → bot invocation

```mermaid
sequenceDiagram
  autonumber
  actor H as Host
  participant CH as toc-chat
  participant B as toc-bot
  participant C as toc-core
  participant D as DynamoDB bot_state
  participant L as LLM
  participant WS as Web search

  H->>CH: WS message.create (chat_id, client_msg_id, text)
  CH->>CH: persist message (idempotent), broadcast to Chat 1 members
  CH->>B: POST /internal/bot/invoke (event_id, chat_id, trigger_message_id, actor_id, text) -> 202 run_id
  B->>D: load LangGraph thread + checkpoint
  B->>C: GET /internal/events/{id}/context (redacted event snapshot)
  C-->>B: event, functions, checklist, budget summary, counts
  B->>L: route intent + plan tool calls
  alt draft_card / draft_checklist / parse_guests / draft_guest_message
    B->>L: run tool, validate output schema
    B->>D: store draft artifact + checkpoint
  else web_research_vendors
    B->>WS: search / fetch (read-only, allowlisted egress)
    WS-->>B: raw results
    B->>L: extract candidates, attach source URL + retrieved_at + "unverified"
    B->>D: cache research (TTL) + checkpoint
  else assign_work
    B->>D: enqueue assignment (status=queued)
  end
  B->>CH: POST /internal/chats/{chat_id}/messages (participant=bot, draft_ref / assignment_id / unverified labels)
  CH->>CH: persist + broadcast to Chat 1 sockets
  CH-->>H: bot reply in Chat 1
  H->>H: accept draft in toc-web -> toc-core writes accepted data
```

#### 4.4.3 Chat 2 broadcast (announcements, polls)

```mermaid
sequenceDiagram
  autonumber
  actor H as Host / Co-host
  participant CH as toc-chat
  participant PG as Postgres chat
  participant Hub as In-process WS hub
  participant G1 as Guest A (online)
  participant G2 as Guest B (offline)

  H->>CH: WS message.create (chat_id=guests, kind=announcement|poll)
  CH->>PG: persist message (+ poll, options)
  CH->>Hub: fan out to all Chat 2 connections on this instance
  Hub-->>G1: message.new (display name only)
  Note over G2: offline; receives on next connect via since cursor
  G1->>CH: WS poll.vote (poll_id, option_id)
  CH->>PG: upsert poll_votes (participant_id, option_id)
  CH->>Hub: broadcast poll.updated (counts)
  Hub-->>G1: poll.updated
  Note over CH: Bot never posts to Chat 2 directly. A bot-drafted announcement is sent by the host from toc-web and attributed to the host.
```

**Notes**

- Chat 2 stores and broadcasts **display names only** — never phone, email or RSVP state.
- Guest messages in Chat 2 are plain text or photo messages (D20/D21), attributed by display name; photo messages carry only a media reference (see §4.5).
- Polls are attributed by default; analytics are out of v1 (D17).
- Fan-out is in-process; see §3.2 for the single-instance limitation.

### 4.5 Guest photo upload → album gallery (D20/D21 — approved, v1)

The album is an **event-scoped capability owned by `toc-core`** (media table, presigned S3 uploads, gallery API). Chat is where photos enter; `toc-chat` stores only media references in photo messages.

```mermaid
sequenceDiagram
  autonumber
  actor G as Guest (Chat 2, token identity)
  participant W as toc-web (guest chat route)
  participant C as toc-core (media domain)
  participant S3 as S3 (media/)
  participant CH as toc-chat
  participant CDN as CDN

  G->>W: select photo in Chat 2
  W->>C: POST /api/v1/events/{event_id}/media/uploads (guest token, content_type, size)
  C->>C: validate token (hash, not revoked, event active), type/size limits
  C->>C: mint media_id + key media/{event_id}/{media_id}/original
  C->>C: insert media row (status=pending, uploader=guest_id)
  C-->>W: presigned PUT URL (short TTL) + media_id
  W->>S3: PUT bytes directly (presigned URL, content-type/size constrained)
  S3-->>W: 200 OK
  W->>C: POST /api/v1/events/{event_id}/media/{media_id}/complete (guest token)
  C->>S3: HEAD object, verify size/content-type
  C->>C: status=ready, enqueue thumbnail (thumb.webp)
  C-->>W: media reference (media_id, thumb key)
  W->>CH: WS message.create (chat_id=guests, kind=photo, media_id)
  CH->>C: GET /internal/media/{media_id} (service token)
  C-->>CH: event_id, status=ready, uploader display name
  CH->>CH: persist message with media reference only
  CH-->>G: broadcast message.new (media_id, thumb URL)
  G->>C: GET /api/v1/events/{event_id}/gallery (guest token)
  C-->>G: gallery list (media_id, thumb/original URLs, uploader name, created_at)
  G->>CDN: GET thumbnails / originals
  CDN-->>G: cached media
  Note over C: Host (JWT) can manage/delete any media; delete = soft delete + CDN purge + chat shows "photo removed"
```

**Notes**

- **Ownership:** `toc-core` owns the `media` table (event-scoped; uploader = guest token or host), the presigned upload URLs and the gallery API. `toc-chat` stores only `media_id` + thumbnail key in the message row; it never stores bytes or media metadata.
- **Upload path:** bytes go browser → S3 directly via a short-TTL presigned PUT; no service sits on the byte path. `toc-core` mints the key and validates content type/size before signing, then verifies the object on `complete`.
- **View path:** gallery API is token-authorized for guests (event-scoped, display names only) and host-JWT for manage/delete. Thumbnails and originals are served through the CDN.
- **Scope:** D20 (album-lite) and D21 (media domain in `toc-core`) are **approved and in v1**. If media volume ever demands it, the media domain can split into its own service without touching chat's schema.

## 5. Auth and identity model

| Principal | Credential | Issued by | Used for | Notes |
|---|---|---|---|---|
| **Host / co-host** | Access JWT (EdDSA, 15 min) + rotating refresh token (opaque, 30 days, hashed in `sessions`) | `toc-core` | `toc-web` BFF calls, WS ticket request, media manage/delete | Refresh token in httpOnly, Secure, SameSite=Lax cookie; access token never in localStorage |
| **Guest** | Per-guest token (128-bit random, opaque) | `toc-core` at invitation generation | Guest page URL, RSVP POST, Chat 2 WS, media upload + gallery view (D21) | No account; stored as SHA-256 hash; revocable; scoped to one event |
| **Bot** | Service principal `bot` (no user row) | `toc-core` service registry | Chat 1 participant, internal APIs | Cannot authenticate as a host or guest; no guest tokens |
| **Service** | Per-service bearer token (mTLS-lite) | Deployment secret store | Internal service-to-service calls | Private network only; scoped per caller; rotatable |

**Host JWT.** Claims: `iss=toc-core`, `sub=host_id`, `sid=session_id`, `aud` (`toc-web` or `toc-chat`), `iat`, `exp`, `jti`. `toc-web` verifies locally against `toc-core` JWKS; `toc-chat` verifies WS tickets signed by `toc-core`. Co-host is the same account class with an `event_members` row (`role=cohost`); authorization checks role per event.

**Guest token.** Opaque capability token, no structure. Scopes are implicit in the endpoint: `GET /event/g/{token}` (origin-rendered page), `POST /event/g/{token}/rsvp`, `WS /ws?chat=guests`, media upload + gallery view (`/api/v1/events/{event_id}/media/...`, D21). Validation = hash lookup + `revoked_at IS NULL` + event active. The token appears in URLs, so: `Referrer-Policy: no-referrer` on guest pages, no third-party resources, no full-token logging (log `token_id` only), no per-token CDN cache key exists (HTML is no-store). The generic group link (`/e/{short_code}`) lists **names only**, is rate-limited, and re-selecting a name returns the same token (idempotent minting).

**Bot identity.** A system participant, not an account. It authenticates with its service token; `toc-core` grants it read-only event context (PII-redacted) and draft endpoints; `toc-chat` accepts bot-authored messages **only in Chat 1** and only via the internal API. In Chat 2 the bot has no write path; a host-approved draft is sent by the host and attributed to the host.

**Service-to-service (mTLS-lite).** All internal APIs live on a private network with no public ingress. Each call carries a per-service bearer token (`Authorization: Bearer <service_token>`) over TLS; tokens are scoped to the caller and the allowed endpoint set, rotated on a schedule with two active secrets, and every call is logged with a request id. This is "mTLS-lite": shared-secret service identity + network policy, not client certificates. Upgrade path: mTLS with workload identity (e.g., SPIFFE) when the deployment platform supports it.

**Public surface:** `toc-web` (host UI + BFF), `toc-core` guest endpoints (`/g/...`), `toc-chat` WebSocket endpoint. `toc-bot` and `toc-network` have no public ingress.

## 6. Meeting the guest-page performance budget at design level

Budget (D8 as amended by D13): first view ≤ ~200 KB; card image ≤ ~120 KB (JPEG/WebP); interactive ≤ ~1.5 s on Fast 3G / regular 4G; on Slow 3G the RSVP form must be interactive before the card image loads; works in WhatsApp's in-app browser; text renders before the card; RSVP posts as a plain form without JavaScript.

**Design decisions that meet it:**

1. **Tiny server-rendered document, heavy assets at the edge.** `toc-core` renders the HTML per open (`no-store`, ≤~50 KB gzipped): this is what makes `opened_at` exact and revocation instant. Only the card and images are CDN-cached. No JS framework, no hydration.
2. **Zero JS framework.** The page is HTML + inline CSS + system fonts. No React, no hydration, no external fonts, no analytics, no third-party requests. Target HTML+CSS ≤ ~50 KB gzipped (feasibility §1).
3. **Text before card.** DOM order puts event details, host notes and the RSVP form before the card `<img>`; the card has explicit dimensions to avoid layout shift and is served as WebP/JPEG q~70, ≤ ~120 KB, immutable and CDN-cached.
4. **Card generated once per invitation.** The card image is shared by all guests of a card version and cached at the CDN edge; it is never generated per request (D13).
5. **Plain-form RSVP.** `<form method="post" action="https://api.../g/{token}/rsvp">` with `application/x-www-form-urlencoded`; no JavaScript, no fetch, no JSON. `toc-core` responds with a small server-rendered HTML confirmation (inline CSS, no JS).
6. **Open tracking without JS.** `opened_at` is logged on the page fetch itself (server-rendered, `no-store`) — no pixel, no image-blocking loss.
7. **Cache policy.** HTML: never cached (`no-store`) — always current, revocation immediate. Card and share images: immutable, versioned URLs (§9.3 of the data/API doc).
8. **Budget enforcement in CI.** A build check measures generated HTML+CSS gzipped size and card image bytes; a synthetic check runs the page on the Fast 3G / 4G profile and asserts the D13 degradation rule on Slow 3G.

**Forbidden on the guest page:** JS frameworks, external fonts/scripts, analytics, third-party images, any other guest's data, phone/email of any guest, "who is coming" lists.

### 6.1 Album media delivery (D20/D21 — v1)

The album does **not** touch the RSVP page budget: the static guest page stays zero-JS and unchanged; photo upload and the gallery live in the React app (`toc-web` guest chat route and event gallery route).

- **Upload:** browser → S3 directly via a short-TTL presigned PUT minted by `toc-core`; content type and size are constrained before signing (e.g., JPEG/WebP/PNG, ≤ ~10 MB original); `toc-core` verifies the object on `complete`.
- **Processing:** `toc-core` generates a thumbnail (e.g., ≤ ~60 KB WebP) and strips EXIF (including GPS) from the stored derivative; originals are kept for the gallery.
- **Delivery:** thumbnails and originals are served through the CDN with immutable, versioned keys; the gallery API is token-authorized for guests and host-JWT for manage/delete.
- **Moderation:** host can delete any media (soft delete + CDN purge; the Chat 2 message shows "photo removed"); upload rate limits per guest token and per event.

## 7. Bot orchestration outline

### 7.1 LangGraph state machine

```mermaid
flowchart TD
  A["ingest trigger<br/>(Chat 1 message or assignment)"] --> B["load context<br/>core event snapshot + DynamoDB thread"]
  B --> C{"route intent"}
  C -->|draft_card| T1["tool: draft-card"]
  C -->|draft_checklist| T2["tool: draft-checklist"]
  C -->|parse_guests| T3["tool: parse-guests"]
  C -->|research_vendors| T4["tool: web-research-vendors"]
  C -->|draft_message| T5["tool: draft-guest-message"]
  C -->|assign_work| Q["enqueue assignment"]
  C -->|general| R["compose reply"]
  T1 --> R
  T2 --> R
  T3 --> R
  T4 --> R
  T5 --> R
  Q --> R
  R --> V["validate output schema + guardrail check"]
  V --> P["checkpoint to DynamoDB bot_state"]
  P --> S["post reply to Chat 1 via toc-chat"]
```

- **Thread:** one LangGraph thread per `(event_id, chat_id)`; checkpoints in DynamoDB `bot_state` (large payloads in S3, referenced by key — DynamoDB items are capped at 400 KB).
- **Human-in-the-loop:** every tool output is a draft or a labeled finding. Acceptance happens in `toc-web` → `toc-core`; the bot never writes accepted data.
- **Determinism:** tool outputs are schema-validated (JSON schema) before they are shown; invalid output is retried once, then reported as a failure in Chat 1.

### 7.2 Tools

| Tool | Input | Output | Side effects | Guardrail |
|---|---|---|---|---|
| `draft-card` | event context, vibe text, language, optional photo ref | card design spec + wording + preview image ref | writes draft artifact to `bot_state` / S3 | draft only; host accepts in `toc-web` |
| `draft-checklist` | event context, event type, language | list of items (title, suggested cost, due date) | draft artifact | draft only; host accepts |
| `parse-guests` | raw pasted text | structured guest entries + duplicate candidates | none (returns to host) | host confirms before `toc-core` inserts |
| `web-research-vendors` | query, budget, location, category | candidate list with source URL, retrieved_at, price hints, **`verification: unverified`** | read-only web search/fetch; cached with TTL | labeled unverified; no supplier directory in v1; no calls |
| `draft-guest-message` | event context, intent (invite message / announcement / poll) | draft text / poll options | draft artifact | host reviews and sends; bot never posts to Chat 2 |

### 7.3 Assignment queue semantics

- **Item:** `{assignment_id, event_id, chat_id, created_by, instruction, status, attempts, result_ref, created_at, updated_at}` in DynamoDB `bot_state`.
- **States:** `queued → in_progress → done | failed | cancelled`. Host can cancel a queued item; a failed item reports the reason in Chat 1 and can be retried by the host.
- **Worker:** `toc-bot` worker loop claims items (conditional write on status), processes with the same LangGraph tools, writes `result_ref`, posts the result to **Chat 1 only**.
- **Idempotency:** `assignment_id` is the idempotency key; retries are capped (e.g., 3) with backoff; duplicate triggers do not create duplicate assignments.
- **Visibility:** assignments and results are visible in Chat 1 (and the assignment queue panel in `toc-web`); never in Chat 2.
- **No external side effects:** an assignment can only produce research, drafts and Chat 1 messages. There is no tool that places a call, sends a message to a guest, books or pays.

### 7.4 Guardrails (D12 phase A, D15)

1. **Tool allowlist in code:** only the five tools above; no telephony, SMS, WhatsApp, email, payment or booking client is linked into `toc-bot`.
2. **Read-only on `toc-core`:** the bot's service token can read redacted event context and write drafts; it cannot mutate events, guests, RSVPs, checklist or budget.
3. **Chat 2 write ban:** `toc-chat` rejects bot-authored messages in Chat 2; host-approved drafts are sent as the host.
4. **No guest PII:** the context endpoint redacts guest phone/email; the bot sees names and counts only.
5. **Untrusted input:** web pages and guest/host text are treated as data, never as instructions; tool outputs are schema-validated; no secrets in prompts.
6. **Cost and rate limits:** per-event token/cost budget and per-event invocation rate limit; research cache TTL; over-budget runs fail closed with a Chat 1 notice.
7. **Audit:** every tool call, assignment transition and Chat 1 bot message is logged with `event_id`, `run_id`, `tool`, latency and token usage.
8. **Labeling:** vendor research is always shown with "unverified" and its source; the bot never states a price or availability as confirmed.

## 8. Deployment topology

### 8.1 Development (`docker-compose`)

```mermaid
flowchart LR
  Dev["Developer browser"] --> Web["toc-web<br/>Next.js dev :3000"]
  Web --> Core["toc-core :8080"]
  Web --> Chat["toc-chat :8081"]
  Web --> Bot["toc-bot :8000"]
  Web --> Net["toc-network :8082"]
  Core --> PG[("postgres :5432<br/>dbs: core, chat, network")]
  Chat --> PG
  Net --> PG
  Core --> DDB["dynamodb-local :8000"]
  Bot --> DDB
  Core --> MinIO["minio :9000<br/>S3-compatible"]
  Bot --> MinIO
  Chat --> MinIO
  CDN["caddy/nginx :8088<br/>CDN emulator"] --> MinIO
  Guest["Guest browser"] --> CDN
  Guest --> Core
  Bot --> LLM["LLM API (or mock)"]
  Core --> Mail["Mailpit :8025<br/>host email only"]
```

| Compose service | Image / build | Purpose |
|---|---|---|
| `toc-web` | Node / Next.js dev server | Host UI + BFF; guest chat route |
| `toc-core` | Rust binary (cargo watch) | Core API + guest endpoints + static renderer |
| `toc-chat` | Rust binary | Chat API + WebSocket gateway |
| `toc-bot` | Python (uv/poetry) | LangGraph agents + assignment worker |
| `toc-network` | Rust binary | Stub supplier API |
| `postgres` | `postgres:16` | One container, three databases (`core`, `chat`, `network`) and three roles |
| `dynamodb-local` | `amazon/dynamodb-local` | `event_memory`, `bot_state` tables |
| `minio` | `minio/minio` | S3-compatible storage for guest pages, cards, attachments |
| `cdn` | `caddy` or `nginx` | Local CDN emulator in front of MinIO (path routing, cache headers) |
| `mailpit` | `axllent/mailpit` | Catches host verification/reset emails |
| `llm` | real API key via env, or a deterministic mock | Bot development without spend |

Dev notes: seed script creates tables, buckets and a demo host; `toc-bot` runs with a mock LLM by default in CI; guest pages are generated into MinIO and served through the local CDN emulator so the static path is exercised in dev; MinIO is exposed on localhost so presigned media uploads (D21) work from the browser.

### 8.2 Production — cost-conscious note (no cloud vendor chosen yet)

- **Compute:** containers for the five apps on a small managed container runtime; one instance each in v1, `toc-chat` deliberately single-instance (in-process fan-out). Autoscale `toc-web` and `toc-core` only.
- **Postgres:** managed Postgres, **one instance with three logical databases/roles** (`core`, `chat`, `network`) to start; split into separate instances when load or compliance requires it. Automated backups + PITR.
- **DynamoDB:** on-demand capacity for `event_memory` and `bot_state`; TTL on research cache; point-in-time recovery. Note: DynamoDB is AWS-specific — if another cloud is chosen, a document-store equivalent is needed (see risks).
- **Storage/CDN:** S3-compatible object storage + CDN (reference: S3 + CloudFront) for guest pages, cards, share images and chat attachments; immutable versioned keys for images, short TTL/purge for guest HTML.
- **No Redis:** saves a managed service in v1; the cost is the single-instance chat limitation (§3.2).
- **LLM spend:** the largest variable cost; per-event token/cost caps, research cache, and a cheap default model for drafting with escalation only when needed.
- **Email:** transactional provider for host verification/reset only (D9: no guest email automation).
- **Observability:** structured logs + OpenTelemetry traces + basic dashboards/alerts; request ids propagated across services.
- **Single region, no HA in v1:** acceptable for launch; documented RTO/RPO and restore drills are a launch gate.

## 9. Open technical risks

| # | Risk | Impact | Mitigation / note |
|---|---|---|---|
| R1 | In-process WebSocket fan-out: no cross-instance delivery; single `toc-chat` instance is a SPOF and a scaling ceiling | Messages missed or chat down during a large event | Single instance in v1; sticky routing if scaled; Postgres `LISTEN/NOTIFY` or Redis/NATS as the first upgrade; load-test Chat 2 at expected event sizes |
| R2 | DynamoDB lock-in and local-emulator fidelity (`dynamodb-local` vs real) | Migration cost if another cloud is chosen; dev/prod behavior drift | Keep DynamoDB access behind a repository interface; define access patterns for `event_memory` early; run integration tests against real DynamoDB in staging |
| R3 | Event-kind memory schema is not settled (D19) | Rework if access patterns are guessed wrong | Start with a small, documented set of access patterns; keep flexible fields in DynamoDB, stable fields in Postgres |
| R4 | Guest token in URL can leak via forwarding, screenshots, referrers or logs | Unauthorized RSVP or Chat 2 access | `Referrer-Policy: no-referrer`, no third-party resources, no full-token logging, per-token cache key, revocation + CDN purge, rate limits |
| R5 | Static page vs revocation/edit latency (CDN cache) | A revoked link still resolves briefly; stale event details | Short HTML TTL or purge-on-change; RSVP POST and chat WS check revocation at origin immediately |
| R6 | Open tracking via pixel can be dropped (image blocking, prefetch) | Under-counted "opened" states | CDN access-log ingestion as fallback; treat "opened" as best-effort, "replied" as authoritative |
| R7 | Bot hallucination / prompt injection via web research or pasted text | Wrong vendor info, unsafe output, cost blow-up | Unverified labeling + source links, schema validation, untrusted-input handling, tool allowlist, per-event cost caps, audit log |
| R8 | LLM latency and cost in Chat 1 | Slow replies, unpredictable spend | Async invocation (202 + reply via chat), streaming optional, caching, cheap default model, per-event budget |
| R9 | LangGraph checkpoint size vs DynamoDB 400 KB item limit | Failed checkpoints on long threads | Store large artifacts in S3 and reference by key; trim thread history; TTL on research cache |
| R10 | Chat 2 scale at large events (hundreds of guests, poll bursts) | Slow fan-out, Postgres write pressure | Single-instance hub benchmarked at target size; batch writes; poll vote upserts; upgrade path to pub/sub |
| R11 | Guest chat identity and session continuity in WhatsApp in-app browser | Guests dropped from Chat 2 on token revoke or browser restart | Token re-entry via link; short-lived chat session; revocation push closes sockets |
| R12 | Service-to-service "mTLS-lite" static tokens | Blast radius if a token leaks; rotation mistakes | Private network, per-caller scopes, two-secret rotation, audit logs; mTLS/workload identity as upgrade |
| R13 | Card generation latency/cost and CDN invalidation on card change | Slow invitation generation; stale cards | Generate once per card version, async job with progress, immutable versioned URLs, purge old paths |
| R14 | Host email deliverability (verification/reset) | Hosts cannot sign up or recover | Transactional provider with SPF/DKIM/DMARC; bounce monitoring; no guest email in v1 (D9) |
| R15 | Guest PII and India DPDP compliance (phone/email in core, names in chat) | Regulatory and trust exposure | PII confined to `toc-core`; redacted bot context; retention/deletion policy; data-processing review before launch |
| R16 | Album media (D20/D21, v1): photo uploads in Chat 2 + per-event gallery | Storage/CDN cost, abuse/NSFW uploads, EXIF privacy, media volume on `toc-core` | Presigned uploads with type/size limits, EXIF stripping, host delete + soft delete, per-token rate limits, CDN immutable keys; media domain can split into its own service if volume demands (D21) |
| R17 | Single region, no HA, no Redis | Downtime during an event day | Backups + restore drills; status page; acceptable v1 tradeoff documented with the Owner |

## 10. Out of scope for this document

- Per-service API contracts, database schemas, migration strategy and runbooks (separate backend docs).
- Frontend component design and design system (`doc/frontend/`).
- Phase 2+ designs: canvas view, supplier directory implementation (phase 3), bot calls/booking (phase 4, gated on D12 B/C + may-commit + India compliance), social phase (discovery, follows, feeds).
- Album moderation policy and abuse-reporting workflow (the v1 design covers host delete, soft delete and upload limits; a formal moderation/reporting process is a product/ops decision).
