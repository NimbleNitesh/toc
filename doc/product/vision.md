# TOC Product Vision: the AI-native event canvas and the supplier network

> Status: DRAFT for review
> Decision-maker: Owner (Nitesh)
> Date: 2026-12-23 (revision 2: 2026-12-25, aligned with `doc/functional-flow/v2-functional-flow.md` and decisions D14 to D21)
> Author: Instinct (Chief of Staff)
> Source: the Owner's own message of 2026-12-23, 01:58 IST, in the app chat, after asking "What is the product".
>
> This is a product proposal. It needs the Owner's approval before anything is built from it. It is a product document only: it edits no functional flow and no technical document. `doc/functional-flow/` and `doc/tech-decisions/` are the Tech Lead's, and nothing here changes them.
>
> Ownership note: ownership is unchanged and this PR changes none of it. The functional flow stays the Tech Lead's, as `AGENTS.md`, `INSTINCT.md` and `doc/README.md` say. Product-side documents live in `doc/product/`, and this is one of them.

## 0. What changed since the first draft

The first draft was written on 2026-12-23 from the Owner's message, before the Tech Lead's v2 flow. Since then the Tech Lead published `doc/functional-flow/v2-functional-flow.md` as the approved v1 scope and logged D14 to D21, approved by the Owner on 2026-12-25. **Where this document and an approved decision disagree, the decision wins.** This table is the map of what moved; the body below has been edited to match it, so nothing here should be read as the current recommendation.

| What the first draft said | What is decided now | Where the body changed |
|---|---|---|
| The chat comes last; v1 has no chat, no group and no bot in a conversation (sections 3 and 4). | **D14, D15:** v1 has two chats per event on TOC's own web chat, Chat 1 planning (bot and organizers) and Chat 2 guests, and the suggest-only bot ships with them. | Sections 1, 3, 4 |
| The shared album waits for the social phase (section 3). | **D20, D21:** the album is in v1. Guests post photos into Chat 2; the photos live in S3 behind `toc-core`'s media domain and are viewable in a per-event gallery. | Sections 2, 3, 4 |
| Supply is seeded by hand, in one city, at TOC's cost (sections 4 and 7). | **D16:** suppliers self-register. No hand-seeding and no aggregator integration now. Listing freshness and fake listings are an accepted risk, disciplined by money conversations on calls and by public review reputation. | Sections 4, 6, 7 |
| The bot suggests, then calls, then books, and the sequence decides when (section 4). | **D12:** an autonomy ladder. Phase A, suggest-only, is v1. Phase B (bot calls to gather price and availability, host approves) and phase C (bot commits, per-event authorization) come after. The may-commit call stays open. | Sections 4, 6 |
| The supplier side is a second entity class that reopens D4 and D1 (section 5). | **D10, D18:** the supplier network is a domain of its own, `toc-network`, one of five apps. That is settled as architecture, not left as a product question. | Section 5 |

What did not change: the canvas as the place the party is designed, the bot eventually calling and booking, the supplier network as the supply behind the canvas, and the beachhead as a choice about where to launch. Those stay here as the product's longer-term direction.

## 1. What the product is, in his vision

His words:

> "See my vision is something like instinct app. So think like a person comes on our UI (web app). creates an account. logs in. Now he can organize or co-host events."

In plain language, this is what he described:

- **A web app.** Someone signs up, logs in, and sees the events they organize or co-host. That part is ordinary and it stays ordinary.
- **An event is created, and a group is created with it.** A moderator bot sits in the group. Every event gets two chats and one Notion-style tracker. The platform question the draft left open is now answered: TOC's own web chat carries both chats (D14).
- **The host gets host-side tooling, not a form.** He described "multiple interfaces, proper trackers, and everything", with reach into the host's contacts, the ability to record and review calls, to share location, and to call the people who make the party happen: the hotel, the chef, the decorator. He called this AI-native, and said it is "not exactly a personal assistant".
- **It is not only chat. It is a canvas.** The host paints what the party will look like. The invitation card can be generated, or made in the canvas. His example: someone wants a rooftop party, and the occasion canvas is the canvas where they paint how that party will look.
- **Everyone in the event can add photos to one shared album.** In his words, "in an event, everyone is able to share photos to a common cloud or folder". One album per event, any guest can add to it, and the host owns it. It lives on the event page, next to the canvas and the invitation, not in a separate product. This is in v1 (D20, D21): photos are posted into Chat 2 and collected in a per-event gallery, with the media owned by the core service.
- **A link, a channel, and no dependence on the RSVP.** The host shares a link, guests join, announcements happen in that channel. In his words he does "not care they come or not", because bookings mostly happen in advance, or the bot can call and ask before booking.
- **Booking is in the product, and the supply is TOC's own.** The people who provide services are identified through TOC's network, and the bot suggests them by distance, budget and similar.
- **A second side for suppliers.** Hotels, restaurants, bands, decorators, even Snaggit or cleaning services register on the network side and can post there.

Said in one breath: **TOC is an event workspace with a bot inside it, a canvas where the party is designed, host-side trackers that act on the host's behalf, and a supply network behind the canvas that the booking comes from.** The organizer and the supplier meet inside one product.

## 2. The four things it contains, and how they fit

| Part | What it is | What it does for the host |
|---|---|---|
| **1. The group and its bot** | A chat per event, created with the event, with a moderator bot in it. He said two chats per event. | The operating room: announcements to guests, the bot's questions, the record of what was decided. |
| **2. The canvas** | A visual surface where the host paints how the party will look, and where the invitation card can be generated or drawn. | The design: the shape of the evening before anything is booked or sent. |
| **3. The host's trackers** | Host-side interfaces that reach the host's contacts, review calls, share location, and call hotels, chefs and other organizers. | The work done on the host's behalf, with the host able to see and check it. |
| **4. The supplier network** | A separate side where hotels, restaurants, bands, decorators and cleaning services register and post. | Supply that exists before the host asks, so the bot can suggest by distance, budget and fit. |

**On the same page, the album.** He added that in an event everyone can share photos to a common cloud or folder: one album per event, open to every guest, owned by the host. It is not a fifth pillar. It belongs to the event page with the canvas and the invitation, because that is the one place the host and the guests are already both looking at the same event. D20 and D21 put it in v1: the guest chat is where photos enter, the gallery is where they stay, and the album is an event asset rather than a chat feature.

How they fit, in his own logic:

- **The canvas is what the host means; the network is what can be delivered.** The host paints the rooftop party; the network is the set of businesses that can make a rooftop party happen. Without the canvas, the network is a directory. Without the network, the canvas is a mood board.
- **The bot is the bridge.** It reads the canvas, searches the network, and either suggests or calls. That is why the supplier side has to be TOC's own: the bot can only reason over supply it can see, price and trust.
- **The chat carries the event through time.** The canvas is set once and adjusted; the chat is where announcements, decisions and the day-of run. That is the "two chats" instinct: the host's conversation and the guests' conversation are not the same room.
- **The trackers are the host's trust surface.** He asked for calls the host can review and location the host shares. Those are not conveniences. They are the reason a host would let a bot act for them.

## 3. What is genuinely different from the v1 in the repo

The comparison below is against the v1 this draft read. The approved v1 scope now lives in `doc/functional-flow/v2-functional-flow.md`, and the rows marked superseded below are already reflected there.

The repo's v1 as first drafted (`doc/functional-flow/v1-functional-flow.md`, with D1 to D8 approved) is a **private event planner with no chat, no vendors and no calls**. Its scope line is "one registered host (optionally with a co-host) creates and plans a private event end to end: guest list, per-guest digital invitations, attributable RSVP tracking, planning checklist, budget, day-of view", and its Out list names "vendor marketplace/booking" and "business accounts".

| | v1 as this draft read it | His vision |
|---|---|---|
| The guest channel | As first drafted: a per-guest invitation link to a fast guest page, no chat. **Superseded by D14/D15:** v1 now has two chats per event on TOC's own web chat, and guests join Chat 2 through their per-guest link. | A group with a moderator bot, guests join by link, announcements in the channel. |
| The plan | A checklist and a budget, per event. | A canvas the host paints, with the invitation card made in it. |
| Vendor side | Checklist items with a free-text name. No marketplace, no booking. | TOC's own supplier network, bot-suggested by distance and budget, and booking. |
| Host tooling | Screens and tabs. | Interfaces that act: contacts, reviewed calls, shared location, calls to hotels and chefs. |
| Accounts | Host and co-host only. Guests have no account. | Plus a supplier-side entity: hotels, restaurants, bands, decorators, cleaning services. |
| RSVP's role | The thing the product is measured on. | Useful, not load-bearing: bookings happen in advance. |
| Photos | As first drafted: out of v1, with photo posting and likes in the social phase. **Superseded by D20/D21:** the album is in v1, posted through the guest chat and collected in a per-event gallery. | One shared album per event that any guest can add to, with the host owning it. |
| The promise | "You will not lose the count." | "You will not do the work." |

**What v1 still is, and why it survives this.** The core of v1 is the same whatever else ships with it: an account, an event, a guest list, per-guest links, a guest page that loads fast, an RSVP count, a checklist, a budget, a day-of view. Every one of those is needed by his vision too. A canvas needs an event behind it. A bot that suggests vendors needs the event's date, city, guest count and budget, which is the v1 event record. A booking needs a guest count, which is v1's RSVP. **His vision does not replace v1. It builds on it, and v1 is the only part that can be tested without any supply.** The first draft put the album outside v1; D20 and D21 bring it in, so v1 now carries the two chats, the suggest-only bot and the album as well as the planner. What stays behind v1 is the canvas, the supplier directory and booking, in that order.

## 4. Where the sequence stands

**This section is a recommendation by Instinct, except where it states an approved decision. The decisions are marked and they win over the draft's order.**

The order below is chosen so that each step can be tested on its own, and so that the expensive and irreversible choices come after the cheap evidence.

1. **v1 (approved, D14/D15/D20/D21).** The v1 flow ships with the two chats, the suggest-only bot and the album, alongside the account, event, guest list, per-guest links, guest page, RSVP, checklist, budget and day-of view. Chat is no longer the last step; it is in the first release. The bot drafts the card, the checklist and the guest messages, proposes vendors from a hand-curated starter list, and takes work assignments in Chat 1. It calls nobody and books nothing.
2. **The canvas (next; still a recommendation).** A structured canvas view over what the event already holds: the functions, the checklist, the budget, the invitation card. This is where "paint how the party will look" becomes a screen. The v2 flow places it in phase 2, with the free-form canvas later.
3. **The supplier directory (approved as self-registration, D16; the timing is a recommendation).** Suppliers create their own profiles. The bot starts suggesting from the directory instead of the hand-curated list. No booking, no payments, no live availability.
4. **Booking, with the bot calling (approved as a ladder, D12).** Phase B has the bot gather price and availability and the host approve with one tap. Phase C, where the bot commits, waits on real usage, an explicit per-event authorization, and the India telephony and consent work.
5. **Social: discovery, follows, feeds (later).** The album is no longer part of this step; it shipped in v1.

What the first draft got right is the shape of the sequence: each step testable on its own, and the expensive, irreversible choices after the cheap evidence. What it got wrong is the chat. It treated chat as the costliest thing to defer, and D14 accepted that cost in v1 instead. That is the Owner's call, and it is made.

The beachhead question changed shape with D16. With self-registration there is no supply to seed, so which city and which event type to launch with is a go-to-market choice rather than a build dependency (section 6).

## 5. The decisions this draft raised, and where they landed

Read against `doc/tech-decisions/decisions.md` and the flow. This document changes none of them; the table records what the first draft raised and what the log now says. Where a decision has landed, it wins over the recommendation here.

| Decision | What it says today | What his vision does to it |
|---|---|---|
| **D4** (approved 2026-12-07) | "V1 = single organizer. Start with the easier product: one human creating and planning their own events... Institutional/B2B comes later." | **Settled by D10.** The supplier side is a backend domain of its own, approved. D4's "one human planning their own event" half still holds: the host is one person, and business accounts stay out of v1. The "B2B comes later" half is answered by the supplier domain existing as its own service, not by hosts getting business accounts. |
| **The vendor decision, recorded in `idea.md` under "Decisions made (2026-12-07)", item 5** | "Vendors stay as checklist items in v1, no marketplace/booking." Restated in the v1 flow §1 Out ("vendor marketplace/booking") and §6 ("vendor booking or marketplace"). | **Superseded, and logged.** D10 records that the supplier network reopens this line, and D16 fixes how suppliers get in: they register themselves. Booking itself is still ahead of v1, at D12 phases B and C. |
| **The v1 scope line** (v1 flow §1) | In: "one registered host (optionally with a co-host) creates and plans a **private** event end to end". Out (deferred): "public event search/discovery, follow, feeds, photo posting/likes (social app), vendor marketplace/booking, payments, business accounts." | **Superseded by the v2 flow.** `doc/functional-flow/v2-functional-flow.md` is the approved v1 scope: it carries the two chats, the suggest-only bot and the album, and keeps the supplier directory, booking and payments out as later phases. The "private event" half still holds. |
| **D1** (approved 2026-12-07) | "Two backend domains, one frontend": an organizer app and a social network app as separate services. | **Resolved by D10 and D18.** The supplier domain is a service of its own, and D18 fixes the five apps. No product question is left here. |
| **D6** (approved 2026-12-22) | Per-guest invitation links with attribution, open-tracking, per-guest revoke, a names-only generic group link, a QR footer on the share image. | **Reopened in importance, not in mechanism.** His vision says guests join a channel and that he does not depend on the RSVP because bookings happen in advance. Per-guest links are still the honest way to get a guest into the group, and D14/D15 keep that: the per-guest link is how a guest joins Chat 2. What weakens is the claim that attribution is the product's core promise. |
| **D5** (approved 2026-12-07) | The AI-first principle: AI generation is the default creation path, the user selects and tweaks. | **Not superseded. Strengthened.** The bot, the generated card and the canvas are D5 taken further than the flow takes it. Worth stating plainly because D5 is the row most easily mistaken for the vendor decision: **D5 is the AI-first principle, and the vendor decision is an `idea.md` line, not D5.** |
| **D2, D3, D7, D8** | Performance first; free to start with ads later; one event with multiple functions; the guest-page weight budget. | **Untouched.** His message says nothing about pricing, so D3 stands until he says otherwise. D7 (functions) and D8 (weight budget) still apply, and D8's caveat about a guest surface inside a chat app TOC does not control no longer applies now that the chat is TOC's own (D14). |

## 6. The questions the draft opened, and where they landed

Stated as questions, with the cost on each side. The first draft listed five; four have answers in the log now and one stays open. The reasoning behind each is kept, because the cost it describes is still being paid.

**1. Which platform carries the group: TOC's own chat, WhatsApp, or no chat at all and the event page only?**

**Answered: TOC's own web chat, two chats per event (D14).** What the draft got wrong was the sequencing, not the tradeoffs below.

- *Own chat:* every feature he described becomes buildable, including the bot's presence, announcements, the canvas dropping into the conversation, and calls made on the host's behalf. It is also the most expensive thing in the document, and it puts TOC in competition with the app the guests already live in, for a conversation that lasts a few weeks.
- *WhatsApp:* where India already is, so guests do not have to be moved, and the invitation reaches them where they read everything. But he is sceptical of WhatsApp as a company, and the bot's power is limited to what a business account allows: no custom canvas in the thread, templated messages, per-message costs, and rules that can change without notice.
- *Event page only:* no chat, no group, no platform dependency. The canvas, the trackers and the invitations all still work. What is lost is the room where announcements happen, and the sense that the event has a place.

**2. TOC's own supplier network, or integrating the ones that already exist?**

**Answered: TOC's own network, with suppliers registering themselves (D16).** Aggregator integration is deferred to a later evaluation, not ruled out.

- *Own network:* the bot can only suggest what it can see, price and trust. The draft's answer was a network curated by hand and paid for by TOC; D16 replaces that with self-registration, so the supply can exist without seeding, but nothing guarantees a listing is accurate.
- *Integrate existing ones:* supply on day one, no cold start. But coverage is uneven outside a few categories, prices and availability arrive as another company's data, the bot can only recommend who is listed, and the supplier relationship belongs to someone else. He said the supply is identified "through our network", which points at the first option, and that is a large commitment.

**3. Which city and which event type is the beachhead?**

**Reframed by D16 as a go-to-market choice, not a build gate.** With self-registration there is no supply to seed, so nothing in the build depends on the answer. It still decides where the first hosts come from, and which checklist templates, card designs and vendor categories are worth building first.

- A city decides where the first hosts and their suppliers are. An event type decides the checklist, the card, the budget shape and the vendors. The narrower both are, the sooner the product is genuinely useful; the broader they are, the more supply has to exist before the first host gets a good answer.
- His own example is a rooftop party. The repo's anchor scenarios are a parents' 25th anniversary and a couple's own wedding. Those three need different supply, and choosing one decides what the first release is optimized for.

**4. May the bot call vendors and commit before he approves?**

**Partly answered: D12 sets the ladder.** Phase A ships in v1, phase B (the bot calls, the host approves with one tap) comes next, and phase C (the bot commits, per-event authorization) is deferred until real usage exists. The phase C decision itself is still open.

- *May commit:* the host's real complaint ("I do not want to make the calls") is answered, and speed of booking becomes the product. But a wrong price, a wrong date or a wrong venue is committed in the host's name, with the host's money, before the host has seen it. Undoing it is a phone call the host now has to make, which is the work the product promised to remove.
- *May not commit:* the bot calls, gathers price and availability, and brings back options the host confirms with one tap. Slower by minutes, and the host stays the one who commits. This is the version that matches how the repo already handles every other irreversible step.

**5. Which two chats — answered by D14.** Chat 1 is planning, between the bot and the organizer(s). Chat 2 is guests, with announcements, surveys and photos. The draft's reading was right.

## 7. What would have to be true for this to work

Honestly, and in the order the risk sits.

**The two-sided supply problem.** This is the one that decides the company. A host comes once, for one event, and never comes back for a year. A hotel, a band or a decorator is on the network every week, and needs the network to send them real bookings or they stop maintaining their listing. So the supply side must be worth more to the supplier than the effort of keeping a listing current, before there are enough hosts to send them anything. D16 removes the hand-seeding answer: suppliers register themselves, and the freshness risk is accepted rather than solved. That sharpens the accountability question instead of closing it, which is why the bot's suggestions are labeled unverified and money is settled on calls with humans. The failure mode is quiet: stale listings, wrong prices, and a bot that confidently recommends a restaurant that stopped taking party bookings in March.

**The bot has to be right about money, not just helpful.** A wrong suggestion costs the host a moment. A wrong price, a wrong date or a wrong venue costs the host money and the supplier their reputation, and it happens in the host's name. That is a much higher bar than a card generator needs, and it is the reason calls and commitments belong at the end of the sequence rather than the start.

**Someone has to be accountable when a booking goes wrong.** If the bot calls the hotel and the hotel says the date was never confirmed, the host has nobody to argue with. Either TOC stands behind the booking, or the host confirms every commitment themselves. Both are legitimate; pretending neither is needed is not.

**Calls in India are a regulated surface, not a feature.** Recording and reviewing a host's calls, and a bot placing calls to businesses, both need consent that is explicit and per-person, and a bot calling at scale runs into telephony and unsolicited-communication rules. This is solvable, and it is a compliance and cost line that does not exist in the current plan. It is also the part of his vision most likely to be quietly dropped in build and most likely to be noticed by the host if it is.

**The host has to hand over the part they enjoy.** Choosing the venue and the decor is the fun part of planning a party for many hosts. A product that does it for them is only welcome if it is visibly better at the boring middle: the calls, the follow-ups, the prices, the confirmations. "AI-native, not exactly a personal assistant" is the right instinct, and it is also the hardest line to hold, because the easiest thing to build is an assistant.

**A Notion-grade tracker is a large build.** He named one per event. The v1 checklist and budget are the honest starting point, and a real tracker is a product of its own. It should be judged as its own bet, not assumed as part of the canvas.

**And the test that would falsify it:** if hosts, given a working canvas and a vendor list, still make their own calls and keep their own spreadsheet, then the bot is a nice-to-have and the supplier network is a directory. That is worth knowing before the directory is built out, and it is why v1 ships the chats and the suggest-only bot first.

## What this document does not do

It does not change any decision or edit any technical document. `doc/functional-flow/` and `doc/tech-decisions/` are unchanged, and this revision follows them. What remains open is the may-commit call (section 6, question 4) and the beachhead choice, which is now a go-to-market decision rather than a build gate.
