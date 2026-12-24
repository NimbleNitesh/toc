# TOC v1 — High-Level Design: Data Model & API Surface

> Status: DRAFT for review — Tech Lead (OpenCode), 2026-12-25.
> Scope: the canonical v1 flow (`doc/functional-flow/v2-functional-flow.md` §3.1–3.8) under decisions D1–D21 (`doc/tech-decisions/decisions.md`). **Album-lite is in v1 (D20/D21, approved 2026-12-25):** guests post photos into Chat 2; photos live in S3 behind toc-core's media domain and are viewable anytime as a per-event gallery. This supersedes the v2-flow §7 line that put the shared album in the social phase.
> Architecture per D18/D19: `toc-core` (Rust/axum/sqlx — hosts, events, guests, tokens, invitations, checklist, budget, bot assignments, **event media**, event memory, access control), `toc-chat` (Rust — two chats per event, websockets, message persistence, media **references only**), `toc-bot` (Python/LangGraph — suggest-only, D12 phase A), `toc-network` (Rust — supplier self-registration, STUB in v1, D16), `toc-web` (Next.js). Stores: PostgreSQL per service + DynamoDB (flexible event-kind memory, bot state) + S3-compatible storage behind a CDN. **No Redis in v1 (D19).**
> Companion `hld-overview.md` (parallel worker) was absent when this was written; this document is designed standalone and stays consistent with D18–D21.

---

## 1. Store map

| Store | Owner | Holds |
|---|---|---|
| `toc-core` PostgreSQL | toc-core | Relational truth: hosts, events, functions, guests, tokens, invitations, RSVPs, companions, checklist, budget, bot assignments, **media (event album, D21)** |
| `toc-chat` PostgreSQL | toc-chat | conversations, participants, messages (incl. media **references**), surveys, responses |
| `toc-network` PostgreSQL | toc-network | suppliers (stub; self-registration only, D16) |
| DynamoDB `toc-event-memory` | toc-core (event-derived slices) + toc-bot (research artifacts) | Flexible per-event context for the bot (D19) |
| DynamoDB `toc-bot-session-state` | toc-bot | LangGraph checkpoints |
| S3 (`toc-media`) + CDN | toc-core (cards, source photos, event media) | Versioned card assets (web + print), host-private source photos, and event media: photos posted into Chat 2 and shown in the per-event gallery (D20/D21, in v1) |

Rule of thumb: **Postgres holds the truth; DynamoDB holds bot-facing projections and framework state; S3 holds bytes; toc-chat never holds bytes.** Nothing in DynamoDB is the only copy of a user-visible fact.

---

## 2. toc-core — PostgreSQL schema

Types: `uuid` (PK/FK), `timestamptz`, `bigint` for INR (whole rupees only, A7), `smallint`, `numeric` for quantities, `citext` for emails.

```sql
-- hosts (email signup, minimal)
CREATE TABLE hosts (
  id            uuid PRIMARY KEY,
  email         citext NOT NULL UNIQUE,
  password_hash text   NOT NULL,              -- argon2id
  display_name  text   NOT NULL,
  created_at    timestamptz NOT NULL DEFAULT now(),
  updated_at    timestamptz NOT NULL DEFAULT now()
);

-- events (one event, multiple functions per D7)
CREATE TABLE events (
  id                   uuid PRIMARY KEY,
  host_id              uuid NOT NULL REFERENCES hosts(id),
  name                 text NOT NULL,
  event_type           text NOT NULL CHECK (event_type IN ('anniversary','wedding','birthday','party','other')),
  language             text NOT NULL DEFAULT 'en',   -- one per event (A4); host UI stays English
  headline_date        timestamptz NOT NULL,
  venue_name           text,
  venue_address        text,
  visibility           text NOT NULL DEFAULT 'private' CHECK (visibility IN ('private')),
  total_budget_inr     bigint,
  guest_count_estimate smallint,
  rsvp_by_date         timestamptz,                 -- B2; soft label only, late replies recorded
  host_notes           text,                        -- A6: dress code, parking, gates, who to call
  short_code           text NOT NULL UNIQUE,        -- /e/{short_code} generic link; QR footer target
  status               text NOT NULL DEFAULT 'active' CHECK (status IN ('active','completed')),
  created_at           timestamptz NOT NULL DEFAULT now(),
  updated_at           timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX events_host_idx ON events (host_id, status);

CREATE TABLE event_co_hosts (
  event_id    uuid NOT NULL REFERENCES events(id),
  co_host_id  uuid NOT NULL REFERENCES hosts(id),
  added_at    timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (event_id, co_host_id),
  CHECK (co_host_id <> (SELECT host_id FROM events WHERE id = event_id))  -- enforced in app layer
);

CREATE TABLE event_functions (
  id             uuid PRIMARY KEY,
  event_id       uuid NOT NULL REFERENCES events(id) ON DELETE CASCADE,
  position       smallint NOT NULL,             -- ordered list (D7)
  name           text NOT NULL,
  starts_at      timestamptz NOT NULL,
  venue_name     text,
  venue_address  text,
  UNIQUE (event_id, position)
);

-- guests (no accounts; token is identity)
CREATE TABLE guests (
  id                    uuid PRIMARY KEY,
  event_id              uuid NOT NULL REFERENCES events(id) ON DELETE CASCADE,
  name                  text NOT NULL,
  phone                 text,                   -- E.164-normalized
  email                 citext,
  companion_allowance   smallint,               -- NULL = unlimited; host sets 0/1/2 (B3)
  merged_into_guest_id  uuid REFERENCES guests(id),
  is_active             boolean NOT NULL DEFAULT true,   -- false after merge/delete
  created_at            timestamptz NOT NULL DEFAULT now(),
  updated_at            timestamptz NOT NULL DEFAULT now(),
  CHECK (phone IS NOT NULL OR email IS NOT NULL)
);
CREATE INDEX guests_event_idx ON guests (event_id) WHERE is_active;
CREATE INDEX guests_event_name_idx ON guests (event_id, lower(name)) WHERE is_active;  -- generic-link picker

-- guest_tokens (D6; open tracking, revoke; one live token per guest)
CREATE TABLE guest_tokens (
  id          uuid PRIMARY KEY,
  guest_id    uuid NOT NULL REFERENCES guests(id) ON DELETE CASCADE,
  token_hash  bytea NOT NULL UNIQUE,            -- sha-256 of the 128-bit url-safe token; plaintext never stored
  minted_via  text NOT NULL CHECK (minted_via IN ('invite','generic')),
  opened_at   timestamptz,                      -- first server-side fetch of the link
  open_count  smallint NOT NULL DEFAULT 0,
  revoked_at  timestamptz,
  created_at  timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX guest_tokens_guest_idx ON guest_tokens (guest_id);
CREATE UNIQUE INDEX guest_tokens_one_live ON guest_tokens (guest_id) WHERE revoked_at IS NULL;  -- idempotent minting

-- invitations (per event; web + print artifacts, CDN keys; one row per version)
CREATE TABLE invitations (
  id               uuid PRIMARY KEY,
  event_id         uuid NOT NULL REFERENCES events(id),
  version          smallint NOT NULL,
  design_path      text NOT NULL CHECK (design_path IN ('template','ai')),
  template_id      text,
  ai_prompt        text,
  web_key          text NOT NULL,   -- S3/CDN key, e.g. events/{eid}/invitations/v3/card-web.webp
  print_key        text NOT NULL,   -- flat share image with QR + short-link footer (D6/B4)
  created_by       uuid NOT NULL REFERENCES hosts(id),
  created_at       timestamptz NOT NULL DEFAULT now(),
  UNIQUE (event_id, version)
);
CREATE INDEX invitations_current_idx ON invitations (event_id, version DESC);  -- current = max(version)

-- RSVPs (attributable via token → guest)
CREATE TABLE invitations_rsvp (
  id          uuid PRIMARY KEY,
  guest_id    uuid NOT NULL UNIQUE REFERENCES guests(id) ON DELETE CASCADE,
  event_id    uuid NOT NULL REFERENCES events(id),   -- denormalized for roll-ups
  response    text NOT NULL CHECK (response IN ('going','maybe','not')),
  message     text,                              -- optional one-liner
  replied_at  timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX rsvp_event_response_idx ON invitations_rsvp (event_id, response);

-- companions (named rows, child flag — B3)
CREATE TABLE companions (
  id          uuid PRIMARY KEY,
  guest_id    uuid NOT NULL REFERENCES guests(id) ON DELETE CASCADE,
  name        text NOT NULL,
  is_child    boolean NOT NULL DEFAULT false,
  created_at  timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX companions_guest_idx ON companions (guest_id);

-- checklist (3.2)
CREATE TABLE checklist_items (
  id                    uuid PRIMARY KEY,
  event_id              uuid NOT NULL REFERENCES events(id) ON DELETE CASCADE,
  title                 text NOT NULL,
  status                text NOT NULL DEFAULT 'todo' CHECK (status IN ('todo','in_progress','done')),
  owner_host_id         uuid REFERENCES hosts(id),          -- host or co-host; NULL = unassigned
  budget_entry_id       uuid REFERENCES budget_entries(id), -- optional link (see below)
  cost_quantity         numeric,                            -- qty × rate
  cost_rate_inr         bigint,
  due_date              date,
  notes                 text,
  position              smallint NOT NULL DEFAULT 0,
  last_edited_by_host_id uuid NOT NULL REFERENCES hosts(id), -- A1 attribution
  last_edited_at        timestamptz NOT NULL DEFAULT now(),
  created_at            timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX checklist_event_idx ON checklist_items (event_id, position);

-- conflicting saves keep BOTH versions (A1): loser stored as a revision, winner untouched
CREATE TABLE checklist_item_revisions (
  id                uuid PRIMARY KEY,
  item_id           uuid NOT NULL REFERENCES checklist_items(id) ON DELETE CASCADE,
  edited_by_host_id uuid NOT NULL REFERENCES hosts(id),
  edited_at         timestamptz NOT NULL DEFAULT now(),
  reason            text NOT NULL CHECK (reason IN ('conflict','history')),
  snapshot          jsonb NOT NULL
);
CREATE INDEX checklist_rev_item_idx ON checklist_item_revisions (item_id, edited_at DESC);

-- budget (3.5)
CREATE TABLE budget_entries (
  id                     uuid PRIMARY KEY,
  event_id               uuid NOT NULL REFERENCES events(id) ON DELETE CASCADE,
  title                  text NOT NULL,
  category               text,
  planned_fixed_inr      bigint,                -- direct amount …
  planned_quantity      numeric,               -- … or qty × rate
  planned_rate_inr       bigint,
  follow_confirmed_count boolean NOT NULL DEFAULT false,   -- qty tracks live confirmed headcount
  count_basis            text CHECK (count_basis IN ('confirmed_total','confirmed_adults','confirmed_children')),
  actual_amount_inr      bigint,
  notes                  text,
  position               smallint NOT NULL DEFAULT 0,
  last_edited_by_host_id uuid NOT NULL REFERENCES hosts(id),
  updated_at             timestamptz NOT NULL DEFAULT now(),
  created_at             timestamptz NOT NULL DEFAULT now(),
  CHECK (planned_fixed_inr IS NOT NULL OR (planned_quantity IS NOT NULL AND planned_rate_inr IS NOT NULL)),
  CHECK (follow_confirmed_count = false OR count_basis IS NOT NULL)
);
CREATE INDEX budget_event_idx ON budget_entries (event_id, position);

-- bot assignments — the Chat-1 work queue (3.8, D12 phase A)
CREATE TABLE bot_assignments (
  id                  uuid PRIMARY KEY,
  event_id            uuid NOT NULL REFERENCES events(id) ON DELETE CASCADE,
  assigned_by_host_id uuid NOT NULL REFERENCES hosts(id),
  instruction         text NOT NULL,
  status              text NOT NULL DEFAULT 'queued' CHECK (status IN ('queued','in_progress','reported','cancelled')),
  result_text         text,
  result_refs         jsonb,          -- links/refs the bot gathered (unverified label lives in presentation)
  reported_at         timestamptz,
  created_at          timestamptz NOT NULL DEFAULT now(),
  updated_at          timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX assignments_queue_idx ON bot_assignments (event_id, status, created_at);

-- media — the event album (D20/D21, in v1). Photos enter via Chat 2; the album is an event asset.
-- toc-core owns bytes+lifecycle; toc-chat stores only the media_id reference.
CREATE TABLE media (
  id                uuid PRIMARY KEY,               -- also names the S3 key (unguessable)
  event_id          uuid NOT NULL REFERENCES events(id) ON DELETE CASCADE,
  uploader_type     text NOT NULL CHECK (uploader_type IN ('host','cohost','guest')),
  uploader_host_id  uuid REFERENCES hosts(id),      -- set when uploader_type IN ('host','cohost')
  uploader_token_id uuid REFERENCES guest_tokens(id), -- set when uploader_type = 'guest' (the token is the identity)
  s3_key            text NOT NULL UNIQUE,           -- events/{event_id}/media/{id}.{ext}
  content_type      text NOT NULL,                  -- needed to render the gallery and to presign
  status            text NOT NULL DEFAULT 'active' CHECK (status IN ('active','deleted')),
  created_at        timestamptz NOT NULL DEFAULT now(),
  CHECK (
    (uploader_type IN ('host','cohost') AND uploader_host_id IS NOT NULL AND uploader_token_id IS NULL)
    OR
    (uploader_type = 'guest' AND uploader_token_id IS NOT NULL AND uploader_host_id IS NULL)
  )
);
CREATE INDEX media_event_idx ON media (event_id, status, created_at);   -- gallery feed
```

Key constraints, in words:

- **One live token per guest** — partial unique index; everything else in §9.1 follows from it.
- **One RSVP per guest** — `guests` is 1:1 with `invitations_rsvp`; companions hang off the guest, not the event, so merges move them for free.
- **Companion cap** is application-enforced against `guests.companion_allowance` (NULL = unlimited) on every companions write.
- **Money is integer INR only**; `numeric` appears solely as a quantity. Roll-up (planned vs actual, per-guest indicative split into confirmed adults/children) is computed from `invitations_rsvp` × `companions.is_child` at read time — no denormalized counters to corrupt.
- **`checklist_items.owner_host_id` reassignment on co-host removal** is a single UPDATE; the revisions table preserves the audit trail.

---

## 3. toc-chat — PostgreSQL schema

Cross-service references (`event_id`, `guest_id`) are **not** foreign keys — they are uuid references validated against toc-core at write time (§7 internal APIs). Integrity is maintained by toc-core lifecycle notifications, not by the database.

```sql
-- conversations: exactly two per event (D14)
CREATE TABLE conversations (
  id          uuid PRIMARY KEY,
  event_id    uuid NOT NULL,                     -- ref: toc-core events.id
  type        text NOT NULL CHECK (type IN ('planning','guests')),
  opened_at   timestamptz NOT NULL DEFAULT now(),
  closed_at   timestamptz,
  UNIQUE (event_id, type)
);

-- participants: who is in the room; guests appear here as name-only entries
CREATE TABLE participants (
  id               uuid PRIMARY KEY,
  conversation_id uuid NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
  actor_type      text NOT NULL CHECK (actor_type IN ('host','cohost','bot','guest')),
  actor_ref       uuid NOT NULL,                 -- hosts.id / guests.id; bot = fixed sentinel
  display_name    text NOT NULL,                 -- guests: their guest name ONLY — never phone/email
  joined_at       timestamptz NOT NULL DEFAULT now(),
  revoked_at      timestamptz,                  -- set when a guest token is revoked
  UNIQUE (conversation_id, actor_type, actor_ref)
);
CREATE INDEX participants_conv_idx ON participants (conversation_id) WHERE revoked_at IS NULL;

-- messages: text, media reference, or survey — persist BEFORE fan-out (§8)
-- No blobs in the chat DB: a photo message stores only media_id, owned by toc-core (D21).
CREATE TABLE messages (
  id               bigserial PRIMARY KEY,
  conversation_id  uuid NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
  seq              bigint NOT NULL,              -- per-conversation monotone; assigned in the insert tx
  sender_type      text NOT NULL CHECK (sender_type IN ('host','cohost','guest','bot')),
  sender_ref       uuid,                        -- hosts.id / guests.id / NULL for bot
  display_name     text NOT NULL,               -- denormalized snapshot (privacy: names only)
  body             text,
  media_id         uuid,                        -- ref: toc-core media.id (photo messages, D20)
  survey_id        bigint REFERENCES surveys(id),
  drafted_by_type  text,                         -- provenance when the bot drafted and a human sent
  drafted_by_ref   uuid,
  created_at       timestamptz NOT NULL DEFAULT now(),
  CHECK (body IS NOT NULL OR media_id IS NOT NULL OR survey_id IS NOT NULL),
  UNIQUE (conversation_id, seq)
);
CREATE INDEX messages_history_idx ON messages (conversation_id, seq DESC);

-- surveys: simple polls, Chat 2 only (D17)
CREATE TABLE surveys (
  id                bigserial PRIMARY KEY,
  conversation_id   uuid NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
  question          text NOT NULL,
  options           jsonb NOT NULL,              -- string[]
  created_by_host_id uuid NOT NULL,             -- ref: toc-core hosts.id
  is_anonymous      boolean NOT NULL DEFAULT false,  -- reserved; attributed is the v1 default (D17)
  closed_at         timestamptz,
  created_at        timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX surveys_conv_idx ON surveys (conversation_id);

-- one vote per guest, re-votable (last write wins)
CREATE TABLE survey_responses (
  id            bigserial PRIMARY KEY,
  survey_id     bigint NOT NULL REFERENCES surveys(id) ON DELETE CASCADE,
  guest_id      uuid NOT NULL,                  -- ref: toc-core guests.id (token-derived identity)
  option_index  smallint NOT NULL,
  responded_at  timestamptz NOT NULL DEFAULT now(),
  UNIQUE (survey_id, guest_id)
);
CREATE INDEX survey_responses_survey_idx ON survey_responses (survey_id);
```

Key constraints, in words:

- **`UNIQUE (event_id, type)`** — one planning and one guest conversation per event; no other conversation types exist, which structurally forbids guest-to-guest DMs in v1.
- **`participants.display_name`** is the only guest attribute toc-chat ever stores. The internal participants feed (§7) returns names only; toc-chat physically cannot leak phone/email/RSVP state it never received (A2).
- **`messages.seq`** is assigned in the insert transaction (`max(seq)+1` per conversation, single-node §8); it drives reconnect catch-up (`?after=`) and makes fan-out loss recoverable.
- **Surveys are bound to a conversation**; the application rejects survey creation on the planning chat.
- **`messages.media_id` is a cross-service reference**, validated against toc-core at post time (same event, `status='active'` — §7.4); deleting media in toc-core leaves the chat reference dangling and the message renders as "photo removed". toc-chat never stores or serves bytes (D21).

---

## 4. toc-network — PostgreSQL schema (STUB, D16)

Self-registration only. No bookings, no payments, no moderation queue, no bot integration in v1 — the bot's vendor research in v1 is web/general knowledge, labeled unverified (v2-flow §3.8), and does **not** read this service.

```sql
CREATE TABLE suppliers (
  id             uuid PRIMARY KEY,
  business_name  text NOT NULL,
  category       text NOT NULL,               -- e.g. venue/catering/decor/photography/music/other
  contact_name   text,
  phone          text,
  email          citext,
  city           text NOT NULL,
  description    text,
  listing        jsonb,                       -- free-form, supplier-authored
  status         text NOT NULL DEFAULT 'active' CHECK (status IN ('active','flagged')),
  created_at     timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX suppliers_city_cat_idx ON suppliers (city, category, status);
```

---

## 5. DynamoDB tables (per D19)

### 5.1 `toc-event-memory` — flexible per-event context for the bot

**Why not Postgres alone (the honest justification, per D19):** the event-kind memory schema is explicitly *not settled* — a wedding's memory (mehndi/sangeet sequence, gift customs) has a different shape from a birthday's or a corporate offsite's, and D19 separates that flexible layer from relational truth. Putting it in Postgres means either (a) a `jsonb` column on `events` that grows unbounded bot research artifacts into the OLTP schema, its backups and its migration churn, or (b) a per-kind migration treadmill for content that is not relational. The bot's read pattern is key-based, single-table, large-document, no joins — DynamoDB's exact shape. Crucially, **event-derived slices are projections**: Postgres remains the source of truth and the memory is rebuildable; the bot's research artifacts have no relational home at all (they are unstructured, per-event-shaped, and disposable).

| | |
|---|---|
| PK | `event_id` (S, uuid string) |
| SK | `sk` (S), format `{memory_type}#{subkey}` |
| Item attrs | `payload` (document — shape varies by `memory_type`), `schema_version` (N), `written_by` (S: `toc-core` \| `toc-bot`), `written_at` (S ISO-8601), optional `ttl` (N, epoch) |

Slice catalogue (SK examples):

- `event_profile#latest` — normalized event facts (name, type, language, headline date, venues, budget, headcount) for prompt composition. Written by toc-core on every event/function/budget mutation (post-commit, best-effort, with a reconciliation job).
- `functions#latest` — the ordered function schedule summary.
- `guests#snapshot#{iso_date}` — periodic RSVP-state snapshot (counts only — no guest PII in the bot layer).
- `preferences#latest` — host style/language preferences the bot has learned.
- `vendor_research#{topic}#{run_id}` — append-only bot research artifacts (web/general knowledge, unverified). TTL = event end + 60 days.
- `assignment_context#{assignment_id}` — gathered context for a specific Chat-1 assignment.

Access patterns (explicit):

1. **GetItem** `(event_id, "event_profile#latest")` and `(event_id, "preferences#latest")` — the bot's standard 2-read prompt prologue; single-digit-ms, no scan.
2. **Query** `PK = event_id, SK begins_with "vendor_research#decorators#"` — research history for a topic, `ScanIndexForward = false, Limit = N` for the newest runs.
3. **Query** `PK = event_id, SK begins_with "guests#snapshot#"`, descending, `Limit 1` — latest headcount snapshot.
4. **PutItem / UpdateItem** upsert of `#latest` slices on toc-core writes; append-only PutItem for research runs and assignment context.
5. **TTL** on research and snapshot items; **DeleteItem** on event completion (right-to-forget per event).

Access control (D18): toc-core owns event-derived slices; toc-bot owns research/context slices. Credentials are per-service, per-table, issued through toc-core (§7 internal APIs).

### 5.2 `toc-bot-session-state` — LangGraph checkpoints

| | |
|---|---|
| PK | `thread_id` (S) — one per Chat-1 bot conversation (i.e., per event) |
| SK | `checkpoint_id` (S) — LangGraph checkpoint UUID |
| Item attrs | `checkpoint` (blob — opaque serialized LangGraph state), `parent_checkpoint_id`, `pending_writes`, `created_at`, `ttl` (idle expiry) |

Attribute names deliberately mirror the LangGraph checkpointer contract so `langgraph-checkpoint-dynamodb` stays a thin adapter.

Access patterns: **GetItem** latest checkpoint per thread (resume); **Query** `PK = thread_id, SK descending, Limit 1` for the head; **Query** full thread for replay/rewind; **PutItem** on every super-step; **TTL** on idle sessions.

**Why not Postgres:** checkpoints are framework-owned opaque state — LangGraph owns the serialization and changes it across versions; writes are high-frequency and small; there is zero relational integrity to gain. Letting framework churn become sqlx migrations is exactly what D19 rejects.

---

## 6. S3 layout & CDN strategy

Single bucket `toc-media` (S3-compatible) behind the CDN; policy splits by prefix.

```
events/{event_id}/invitations/v{N}/card-web.webp     # guest-page card, ≤120 KB target (D8) — PUBLIC via CDN, immutable
events/{event_id}/invitations/v{N}/card-print.jpg     # flat share image, QR + short-link footer (D6) — PUBLIC via CDN, immutable
events/{event_id}/card-source/{photo_id}.jpg          # host-uploaded source photo — PRIVATE, never CDN-fronted (A9)
events/{event_id}/guest-page/{lang}/base.css          # the tiny static guest-page assets — PUBLIC via CDN
events/{event_id}/media/{media_id}.{ext}              # event album photos (D20/D21, in v1) — PUBLIC via CDN, unguessable keys
```

Policies:

- `invitations/` and `guest-page/` prefixes: public-read through the CDN, `Cache-Control: public, max-age=31536000, immutable`. Immutable versioned keys mean no purge API is ever needed (§9.3).
- `card-source/`: private — only toc-core can GET; renders into the card only; host-deletable; never used for training; the flat image is the only thing that leaves (A9).
- `media/`: public-read through the CDN with unguessable keys (`media_id` is a uuid), `Cache-Control: public, max-age=86400` — a full day's edge caching for "viewable anytime", short enough that a host's delete disappears from the edge within a day (the gallery drops it immediately; the orphan CDN URL is the accepted tail). Objects are written by **presigned PUT** issued by toc-core; the row in `media` is created on upload confirmation (§7.1), so a client that abandons an upload leaves at most an orphaned S3 key, never a ghost gallery entry. Lifecycle: reap `media/` objects at event end + 90 days.

---

## 7. API surface

### 7.0 Auth model

| Principal | Credential | Verification |
|---|---|---|
| Host / co-host | JWT (RS256, short TTL) issued by toc-core | All services verify via toc-core JWKS (`GET /api/.well-known/jwks.json`) — no introspection round-trip |
| Guest | raw per-guest token in the URL (`event/g/{token}`) | toc-core: hash lookup in `guest_tokens`; toc-chat: internal validate call (§7.4) |
| Service → service | static service token, private network | env-injected; never internet-routable |
| toc-bot ↔ DynamoDB | scoped credentials minted by toc-core (D18 access control) | per-table, per-service |

### 7.1 toc-core — public REST

| Method | Path | Auth | Purpose |
|---|---|---|---|
| POST | `/api/auth/signup` | — | email signup (argon2id) |
| POST | `/api/auth/login` | — | email + password → JWT |
| GET | `/api/.well-known/jwks.json` | — | JWT public keys for other services |
| POST | `/api/events/draft` | host | one-line description → AI-drafted event form (D5; manual fill always available) |
| GET / POST | `/api/events` | host | list own / create (create also ensures Chat 1) |
| GET / PATCH | `/api/events/{id}` | host/co-host | read / update; `status=completed` is wrap-up (3.7) |
| PUT | `/api/events/{id}/functions` | host/co-host | replace the ordered functions list (D7) |
| GET / POST | `/api/events/{id}/guests` | host/co-host | list / add guests |
| POST | `/api/events/{id}/guests/parse` | host/co-host | messy pasted input → structured entries + duplicate flags (A3) |
| POST | `/api/events/{id}/guests/merge` | host/co-host | merge duplicate — token/RSVP semantics in §9.2 |
| PATCH / DELETE | `/api/events/{id}/guests/{gid}` | host/co-host | edit (name edits never touch the token) / delete |
| POST | `/api/events/{id}/guests/{gid}/token` | host/co-host | mint link — idempotent (§9.1); returns copy-ready share message |
| DELETE | `/api/events/{id}/guests/{gid}/token` | host/co-host | revoke link |
| POST | `/api/events/{id}/invitation/generate` | host/co-host | AI card path: vibe line → design + wording |
| POST | `/api/events/{id}/invitation/template` | host/co-host | carousel path: template → fill |
| POST | `/api/events/{id}/invitation/regenerate` | host/co-host | new version; §9.3 cache semantics |
| GET / POST / PATCH / DELETE | `/api/events/{id}/checklist[/{item_id}]` | host/co-host | checklist CRUD; conflicting save → 409 with both versions (A1) |
| GET / POST / PATCH / DELETE | `/api/events/{id}/budget[/{entry_id}]` | host/co-host | budget entries CRUD |
| GET | `/api/events/{id}/budget/rollup` | host/co-host | planned vs actual, event total, per-guest indicative split confirmed adults/children (3.5) |
| GET / POST | `/api/events/{id}/assignments` | host/co-host | bot assignments queue (3.8) |
| PATCH | `/api/events/{id}/assignments/{aid}` | host/co-host | host-side status change (e.g. cancel) |
| GET | `/api/events/{id}/dayof` | host/co-host | day-of dashboard payload (3.6) |
| GET | `/api/events/{id}/dayof.txt` | host/co-host | print/copy-as-text (A5) |
| POST | `/api/events/{id}/media/upload-url` | host/co-host JWT **or guest token** | album upload (D20/D21): `{content_type, bytes}` → `{media_id, presigned_put_url, s3_key}`; uploader_type derived from the credential |
| POST | `/api/events/{id}/media` | host/co-host JWT **or guest token** | upload confirmation: activates the `media` row (idempotent on `media_id`) — the object exists and the gallery lists it |
| GET | `/api/events/{id}/media` | host/co-host JWT **or guest token** | per-event photo gallery, newest first, `status='active'` only — **token-authorized for guests**, host JWT for manage |
| DELETE | `/api/events/{id}/media/{mid}` | host/co-host JWT | host manage/delete: sets `status='deleted'`; gallery drops it immediately, chat messages render "photo removed" |
| GET | `/e/{short_code}` | public | generic link: **names-only** picker page (A2, rate-limited) |
| POST | `/e/{short_code}/claim` | public (plain form) | pick name → personal link; idempotent (§9.1) |
| GET | `/event/g/{token}` | public (token) | pre-rendered guest page; logs `opened_at` on first fetch; HTML from origin (no-store), card/assets from CDN |
| POST | `/event/g/{token}/rsvp` | public (token, **plain form post**) | RSVP + companions + message; 303 redirect back; works without JavaScript (D8) |

Guest-page performance notes (D8/D13): the HTML is server-rendered and served from toc-core origin — it must reach origin anyway to log `opened_at` — at ~≤50 KB gzipped, `Cache-Control: private, no-store`; the heavy card and static assets come from the CDN with immutable keys; the RSVP form is a classic form POST, no JS anywhere on the page.

### 7.2 toc-chat — REST (plus WS §8)

| Method | Path | Auth | Purpose |
|---|---|---|---|
| POST | `/api/ws-tickets` | host JWT **or** guest token | one-time, 60 s WS connect ticket (§8.1) |
| GET | `/ws` (upgrade) | ws ticket | websocket connection |
| GET | `/api/conversations/{id}/messages?before=&after=` | participant | history page / reconnect catch-up (`after=` seq) |
| POST | `/api/conversations/{id}/messages` | participant | post message (text or `media_id`) — same write path as WS; survives bad signal; guests only in Chat 2 |
| POST | `/api/conversations/{id}/surveys` | host/co-host (Chat 2) | create poll (D17) |
| POST | `/api/surveys/{sid}/vote` | guest token | vote / re-vote — `UNIQUE (survey_id, guest_id)` |
| GET | `/api/surveys/{sid}/results` | host/co-host | attributed results (D17 default; analytics out of v1) |

The per-event photo gallery lives in **toc-core** (`GET /api/events/{id}/media`, §7.1), not here — chat is where photos enter, the album is an event asset (D21).

### 7.3 toc-network — stub REST

| Method | Path | Auth | Purpose |
|---|---|---|---|
| POST | `/api/suppliers` | public | supplier self-registration (D16) |
| GET | `/api/suppliers?city=&category=` | public | list suppliers |

No internal callers in v1; the bot does not read this service yet.

### 7.4 Internal (service-to-service, private network, service tokens)

| From → To | Method | Path | Purpose |
|---|---|---|---|
| toc-chat → toc-core | GET | `/internal/events/{id}/summary` | existence, status, language |
| toc-chat → toc-core | GET | `/internal/events/{id}/participants` | hosts, co-hosts, active-token guests — **names only** |
| toc-chat → toc-core | POST | `/internal/guest-tokens/validate` | `{token}` → `{valid, guest_id, event_id, name}` — the token gate for Chat 2 |
| toc-chat → toc-core | GET | `/internal/media/{id}/summary` | `{event_id, status}` — validate a `media_id` before persisting a photo message (same event, active) |
| toc-core → toc-chat | POST | `/internal/conversations/ensure` | `{event_id, type}` — Chat 1 at CREATE; Chat 2 at first invitation send |
| toc-core → toc-chat | POST | `/internal/events/{id}/completed` | freeze conversations at wrap-up |
| toc-core → toc-chat | POST | `/internal/participants/revoke` | guest token revoked → drop Chat 2 access |
| toc-core → toc-bot | POST | `/internal/bot/draft` | `{kind: event_form\|checklist\|card\|guest_parse\|announcement, payload}` — the D5 default creation path |
| toc-core → toc-bot | POST | `/internal/bot/assignments/{aid}/dispatch` | new assignment in the queue |
| toc-bot → toc-core | PATCH | `/internal/assignments/{aid}` | report: status, result_text, result_refs |
| toc-bot → toc-core | GET | `/internal/events/{id}/context` | grounding facts (name, type, language, functions, budget, venue, headcount) |
| toc-bot → toc-core | POST | `/internal/bot/credentials/{event_id}` | scoped DynamoDB credentials for event-memory access (D18 access control) |
| toc-bot → toc-chat | POST | `/internal/chat/conversations/{id}/messages` | bot posts into Chat 1 (sender_type=bot); reads Chat 1 history for context |

Standing rule enforced at this layer: **no internal endpoint ever returns guest phone/email to toc-chat or toc-bot.** The only cross-service guest projection is `{guest_id, name}`.

---

## 8. WebSocket protocol (toc-chat)

### 8.1 Connect auth

Browsers cannot set `Authorization` headers on a WS handshake, so connection auth is a two-step ticket exchange:

1. Client `POST /api/ws-tickets` with either `Authorization: Bearer <host JWT>` or `{guest_token}`. toc-chat validates the JWT locally (JWKS) or calls toc-core `/internal/guest-tokens/validate`. Success → one-time ticket (128-bit random, 60 s TTL, in-memory only), bound to the participant context: `{conversation_id, actor_type, actor_ref, display_name}`.
2. Client connects `wss://…/ws?ticket=…`. The ticket is consumed on upgrade (single use, deleted from memory). Invalid/expired ticket → close code `4401`.

Hosts may hold tickets for both conversations; guests can only obtain a ticket for the event's guest conversation, and only while their token is live (revocation → `/internal/participants/revoke` also drops their socket with close code `4403`).

### 8.2 Message envelope

One JSON envelope shape, versioned:

```json
{
  "v": 1,
  "type": "message.new",
  "cid": "b1c3…",                       // conversation id
  "seq": 184,                           // per-conversation monotone (messages.seq)
  "ts": "2026-12-25T18:30:05Z",
  "actor": { "type": "host", "ref": "…", "name": "Nitesh" },
  "data": { }
}
```

Client → server (`data` shapes):

| type | data | who may send |
|---|---|---|
| `message.send` | `{"client_ref": "…", "body": "…", "media_id": null}` — exactly one of `body` / `media_id`; for photos the client has already completed the presigned upload flow (§7.1) and holds a `media_id` | host/co-host (both chats); guest (Chat 2 only); bot never — bots post via the internal REST path |
| `survey.create` | `{"question": "…", "options": ["Sat", "Sun"]}` | host/co-host, Chat 2 |
| `survey.vote` | `{"survey_id": 12, "option_index": 1}` | guest, Chat 2 |
| `catchup` | `{"after": 179}` | any — server replays messages with seq > after |

Server → client:

| type | data | notes |
|---|---|---|
| `message.ack` | `{"client_ref": "…", "id": 10231, "seq": 184}` | confirms the sender's own send |
| `message.new` | `{"id": 10231, "body": "…", "media_id": null, "survey_id": null, "drafted_by": null or {"type":"bot"}}` | fanned out to all live participants of the conversation; photo rendering resolves `media_id` against the toc-core gallery/CDN URL |
| `survey.new` | `{"survey_id": 12, "question": "…", "options": […]}` | |
| `assignment.update` | `{"assignment_id": "…", "status": "reported"}` | Chat 1: bot reported |
| `presence.join` / `presence.leave` | `{"actor": …}` | |
| `error` | `{"code": "forbidden", "message": "…"}` | |

No live vote tallies are broadcast in v1 (D17: no analytics); hosts read attributed results via REST. Bot provenance travels in `drafted_by` — in Chat 2 the sender is always the human who sent it, with the bot credited as drafter; the bot never appears as sender in Chat 2.

### 8.3 Fan-out without Redis (D19) — and the honest limitation

**Persistence-first:** every message is committed to PostgreSQL (seq assigned in the insert tx) **before** any fan-out. The database is the source of truth; pushes are an optimization.

**In-process fan-out:** each toc-chat node keeps `HashMap<ConversationId, Vec<WsSender>>` behind a tokio `RwLock`; broadcast sends to live sockets and prunes dead ones. No pub/sub layer exists between persistence and fan-out in v1.

**Honest limitation:** this only works while all participants of a conversation are connected to the *same node*. With more than one toc-chat replica, participants on different replicas would miss each other's pushes. v1 resolution: **run exactly one toc-chat replica** — acceptable at v1 scale (private events, hundreds of concurrent conversations, chat traffic is light), and it also makes per-conversation `seq` assignment trivial (no coordination). If load grows past one node, the interim fix is LB stickiness by conversation id.

**Migration path (no protocol change):** the seam is between commit and fan-out. Step 1 without Redis: Postgres `LISTEN/NOTIFY` — the insert tx commits `NOTIFY conv_{id}, '{message_id}'`; each node subscribes, fetches the committed row, and fans out locally (NOTIFY payloads are size-capped, hence id-by-reference). Step 2 if that saturates: Redis pub/sub or NATS in the same seam. The envelope, the seq protocol, and the `?after=` catch-up are unchanged either way; clients cannot tell which path a push took.

---

## 9. Key sequence notes

### 9.1 Token minting idempotency

1. Generate 128 bits from CSPRNG, encode url-safe base64 (22 chars). Store only `sha-256(token)` (`token_hash`); lookups go through the unique hash index. Plaintext exists only in the URL and the copy-ready share message.
2. **Mint = `INSERT … ON CONFLICT DO NOTHING` against the partial unique index** `guest_tokens_one_live` (`UNIQUE (guest_id) WHERE revoked_at IS NULL`), then `SELECT` the live token for that guest. Any number of concurrent mints converge on one row; a loser of the race hits the unique violation and re-selects the winner. Never a duplicate guest, never two live links — this is the feasibility guard, and it is what makes the generic-link name-picker idempotent (re-selecting your name returns the same link).
3. **Re-mint after revoke:** the revoked row no longer satisfies the partial index, so a fresh token row inserts cleanly; the old row stays for audit and the old URL stops resolving at lookup (`revoked_at IS NOT NULL` → 410).
4. `/e/{short_code}/claim`: resolve picked name → guest → step 2. The names-only list is rate-limited (enumeration hygiene, per the feasibility read).

### 9.2 Duplicate-merge preserving token + RSVP

Parse (A3) flags *probable* duplicates; only the host confirms a merge. One transaction, survivor S and duplicate D:

1. `UPDATE guests SET is_active = false, merged_into_guest_id = S.id WHERE id = D.id`
2. `UPDATE guest_tokens SET revoked_at = now() WHERE guest_id = D.id AND revoked_at IS NULL` — D's link dies immediately; Chat 2 access is dropped via `/internal/participants/revoke`.
3. RSVP: if D replied and S did not → `UPDATE invitations_rsvp SET guest_id = S.id WHERE guest_id = D.id` — companions rows follow automatically (they key on `guest_id`). If both replied, S's RSVP wins and D's row is flagged superseded for the host to review; if neither replied, nothing to move.
4. **Name never keys the token.** `guest_tokens` joins on `guest_id` alone, so editing either guest's name before or after the merge touches nothing — the surviving link keeps working.

Deleting an unmerged duplicate is steps 1–2 with no RSVP move.

### 9.3 Invitation regeneration & CDN invalidation

1. **Assets are immutable and versioned:** `events/{eid}/invitations/v{N}/card-web.webp`. Regeneration writes `v{N+1}` objects, then flips the pointer row (`invitations` new row, higher `version`, new `web_key`/`print_key`) in one tx, then re-renders the guest-page HTML to reference `v{N+1}`.
2. **No CDN purge API is ever called.** New keys are cold (one origin fill); old keys keep serving in-flight pages until lifecycle reaps them — nothing 404s mid-party. Every asset carries `Cache-Control: public, max-age=31536000, immutable`. The guest-page HTML — the only cacheable unit whose reference *changes* — is tiny and served from toc-core origin with `Cache-Control: private, no-store`, so it is always current.
3. Old versions are reaped by an S3 lifecycle rule (`invitations/v{<current}/**` expire at event end + 30 days).
4. This preserves the D13 invariant exactly: **generate once per version, cache at the edge, never per request.**

---

## 10. Standing data-layer rules (from v2-flow §5, amended by D20/D21)

1. No guest phone/email/RSVP state ever reaches toc-chat or toc-bot — enforced structurally (names-only internal projections, §7.4) and not by convention. Guest-**contributed photos** are content, not data fields: the album shows what guests uploaded (`media` rows), never who they are beyond a name.
2. No automated guest messaging exists in the data model: announcements and surveys are host/co-host-originated rows; the bot is never a Chat 2 sender.
3. INR integers only; no payment tables anywhere in v1.
4. The bot cannot call or book: `bot_assignments` has no vendor-contact or booking semantics — results are text/refs only (D12 phase A).
5. Guests have no `hosts` row; the token is the identity, everywhere — including album uploads (`media.uploader_token_id`) and gallery access.
6. **Album (D20/D21, in v1):** photos enter through Chat 2 as `media_id` references, are stored once in S3 under toc-core's presigned flow, and are viewable anytime via the token-authorized gallery. The host can delete any photo; chat keeps the reference and degrades gracefully ("photo removed"). toc-chat stores no image bytes, and if media volume ever demands it, the `media` domain can split out of toc-core without touching chat's schema (D21).
