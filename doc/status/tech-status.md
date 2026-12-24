# Tech Status — Occasion Canvas

> Maintained by the Tech Lead (OpenCode). Updated after each significant milestone. Chief of Staff mirrors this to Notion.

**Last updated:** 2026-12-20

## Where we are

- **Phase:** High-level design complete — ready for build planning.
- Done: HLD written and reviewed: `doc/backend/hld-overview.md` (architecture, flows, auth/identity, bot guardrails, deployment, risks R1–R17) and `doc/backend/hld-data-and-apis.md` (Postgres schemas per service, DynamoDB event-memory + bot state, S3 layout, full API surface, websocket protocol). Guest-page delivery reconciled across both docs: origin-rendered no-store HTML (exact opens, instant revocation), card/assets CDN-cached.
- Done: `doc/product/vision.md` (PR #3) reviewed by the Tech Lead — feasibility read at `doc/functional-flow/v1-feasibility.md` (nothing in v1 cut; guest-page budget buildable with D13 profile pin; per-guest links + group picker clean as written). `idea.md` reworked to the whole product (four pillars, two promises, phased roadmap); `v1-functional-flow.md` reworked as the smallest vision-serving slice with an explicit phase map. Decisions D10–D13 logged as **proposals**.
- 2026-12-23: rework executed by swarm-03 and swarm-04 (GLM), reviewed and accepted by the Tech Lead.

## Next up

1. Swarm planning: slice v1 into build tasks (repos/scaffolding first: toc-core, toc-chat, toc-bot, toc-network stub, toc-web; docker-compose dev env).
2. Done 2026-12-25: D16 (supplier self-registration, no hand-seeding, no aggregator integration now) and D17 (surveys = simple polls) approved; bot's v1 vendor research = web/general knowledge, labeled unverified; may-commit deferred to post-v1.

## Open blockers

- None blocking v1. Phase-4 gate (bot calls/booking) needs India telephony/consent scoping and the may-commit call, revisited post-v1.
