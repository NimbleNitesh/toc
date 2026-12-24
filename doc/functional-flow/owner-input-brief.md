# Owner Input Brief — decisions waiting on Nitesh, with full context

> Author: Tech Lead, 2026-12-25. Purpose: every open question is explained — what it means, the options, the tradeoffs, the recommendation — so the Owner can decide without a meeting. Answers get logged in `decisions.md` and reflected in the flow.

## Resolution log

- **2026-12-25 — Build vs integrate (§2):** **Answered.** Build, via **supplier self-registration** (D16) — vendors create their own profiles as they wish; that is the networking-site concept. No hand-seeding; aggregator integrations (JustDial/Google) evaluated later. Freshness/fake-data risk accepted: v1 money conversations happen on calls with humans, and review reputation (Google Maps etc.) disciplines suppliers.
- **2026-12-25 — May-commit (§3):** **Deferred.** Start with v1 (suggest-only, D12 phase A); revisit phase C with real usage data, threshold-based if adopted.
- **2026-12-25 — Surveys (§4):** **Clarified (D17).** Chat-2 surveys are simple polls; response analytics ignored for v1; attribution detail deferred (attributed stays the default).
- **2026-12-25 — Beachhead (§1):** **Reframed.** With self-registration there is no supply-seeding gate; city/event-type becomes a launch/GTM question, not a build gate. The recommendations below remain on file as GTM input.

The original brief is preserved below for reference.

---

## 1. Beachhead — which city, which event type?

**Why this decision exists.** The supplier network v0 (D10, approved) is seeded **by hand, at TOC's cost**. A city decides where that seed supply physically lives; an event type decides which checklist templates, card designs, budget shapes and vendor categories get built first. The bot's Chat-1 suggestions are only as good as the supply behind them — a bot that suggests vendors it cannot verify is worse than no bot.

**The city decision.**
- **Your own city** (recommended): you can visit vendors, judge quality personally, seed the first 20–30 listings yourself, and hold someone accountable for freshness. Zero travel cost to validating the model.
- Any other city: nothing but cost until the model is proven.

**The event-type decision.** The three candidates from our discussions:

| Option | Supply needed | Pros | Cons |
|---|---|---|---|
| **Family celebration** (anniversary / birthday / house party, ~30–100 guests) — **recommended** | Catering, decoration, cake, photography, return gifts | Matches v1's anchor scenario; widest vendor pool; year-round demand; simplest supply (1–2 functions, one venue) | Lower ticket size per event |
| **Wedding** (multi-function) | Everything above at 10× scale + venues, bands, makeup, travel | Highest spend, most willingness to pay for help | Most crowded with incumbent planners; supply is the most complex; long planning cycles |
| **Rooftop / curated party** (your example) | Venue with view, decor, F&B, music | Trendy, small, easy supply | Narrow recurring demand; hosts are one-time experimenters |

**Recommendation:** your city + family celebrations. Weddings come later with the same supply categories at higher spend.

## 2. Build the supplier network, or integrate existing ones?

**What the choice is.** *Build* = TOC's own supplier database: businesses register (or you register them), listings stay in our structured format. *Integrate* = pull supplier data from existing platforms (aggregators, directory apps).

**The tradeoff that decides it:** the bot can only *reason* over supply it can **see, price and trust** (vision.md §2). Aggregators don't expose structured prices, capacities or availability; their data is another company's to change; and the supplier relationship belongs to them. Building means we own structured fields (price range, location, capacity, categories) — but we accept the cold start and the freshness problem: **stale listings are the quiet failure mode** (a bot confidently recommending a restaurant that stopped taking bookings in March).

**Recommendation:** **build, but seed opportunistically** — hand-curate v0 in the beachhead city (2 categories, ~20–30 suppliers), and let listing data be enriched from public sources by us, not scraped live from aggregators. Registration for suppliers opens at v0.

## 3. May the bot commit a booking? (D12 phase C)

**Where this sits.** The ladder (D12, approved): **A** suggest-only (in v1) → **B** bot calls vendors to gather price/availability, **host approves with one tap** → **C** bot commits by itself. Phase B is already shaped: the host assigns "find vendors in budget near the venue" in Chat 1, the bot calls, comes back with options.

**What phase C actually risks:** a bot-committed booking happens **in the host's name, with the host's money**. A wrong price, date or venue costs real money and the supplier's trust — and undoing it is a phone call the host must make, which is exactly the work the product promises to remove. There's also the accountability question (vision.md §7): when a bot-made booking goes wrong, who does the host argue with? Either TOC stands behind bookings (support cost, policy) or the host confirms everything (safer, slower).

**The options:**
1. **Never commit** — every booking is one-tap-approved. Safest; costs the host minutes per booking.
2. **Commit with per-event authorization** — host flips a switch once per event ("you may book up to ₹X per item"); bot acts inside it. Fast; riskier.
3. **Threshold-based** (hybrid) — auto-commit only small, low-risk items (e.g., under ₹5,000: cake delivery, bouquet); everything else needs one tap.

**Recommendation:** ship phase B, gather real usage, then decide C — and if C, make it threshold-based (option 3). Nothing blocks development of B on this answer.

## 4. Chat-2 surveys: attributed or anonymous? (flagged assumption in the flow)

**What it is.** In Chat 2 the host posts announcements and simple surveys/polls ("How many are bringing kids?"). The flow currently assumes **attributed** — the host sees who answered and, more importantly, *who hasn't answered*, which is the same "who have I not heard from" question the RSVP dashboard answers.

**The tradeoff.** Attributed = the count stays complete and chaseable (matches the product's core promise), but guests may hold back on sensitive polls (e.g., "surprise party yes/no?"). Anonymous = more honest answers, but the host loses the not-replied list, and a name-showing guest list is already visible in the group-picker, so true anonymity is partially fictional anyway.

**Recommendation:** **attributed by default** (it protects the count); add an "anonymous poll" option per survey later if hosts ask — cheap to add, and the surprise-party use case is real.

---

**Nothing here blocks the technical spec** — these gate phases 3–4 (supplier network, bot calls). The spec for v1 (organizer + chat + bot) proceeds regardless.
