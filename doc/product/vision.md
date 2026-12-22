# TOC Product Vision: the AI-native event canvas and the supplier network

> Status: DRAFT for review
> Decision-maker: Owner (Nitesh)
> Date: 2026-12-23
> Author: Instinct (Chief of Staff)
> Source: the Owner's own message of 2026-12-23, 01:58 IST, in the app chat, after asking "What is the product".
>
> This is a product proposal. It needs the Owner's approval before anything is built from it. It is a product document only: it edits no functional flow and no technical document. `doc/functional-flow/` and `doc/tech-decisions/` are the Tech Lead's, and nothing here changes them.
>
> Ownership note: ownership is unchanged and this PR changes none of it. The functional flow stays the Tech Lead's, as `AGENTS.md`, `INSTINCT.md` and `doc/README.md` say. Product-side documents live in `doc/product/`, and this is one of them.

## 1. What the product is, in his vision

His words:

> "See my vision is something like instinct app. So think like a person comes on our UI (web app). creates an account. logs in. Now he can organize or co-host events."

In plain language, this is what he described:

- **A web app.** Someone signs up, logs in, and sees the events they organize or co-host. That part is ordinary and it stays ordinary.
- **An event is created, and a group is created with it.** A moderator bot sits in the group. Every event gets two chats and one Notion-style tracker. Which platform carries the group is an open question he raised himself (section 6).
- **The host gets host-side tooling, not a form.** He described "multiple interfaces, proper trackers, and everything", with reach into the host's contacts, the ability to record and review calls, to share location, and to call the people who make the party happen: the hotel, the chef, the decorator. He called this AI-native, and said it is "not exactly a personal assistant".
- **It is not only chat. It is a canvas.** The host paints what the party will look like. The invitation card can be generated, or made in the canvas. His example: someone wants a rooftop party, and the occasion canvas is the canvas where they paint how that party will look.
- **Everyone in the event can add photos to one shared album.** In his words, "in an event, everyone is able to share photos to a common cloud or folder". One album per event, any guest can add to it, and the host owns it. It lives on the event page, next to the canvas and the invitation, not in a separate product.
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

**On the same page, the album.** He added that in an event everyone can share photos to a common cloud or folder: one album per event, open to every guest, owned by the host. It is not a fifth pillar. It belongs to the event page with the canvas and the invitation, because that is the one place the host and the guests are already both looking at the same event.

How they fit, in his own logic:

- **The canvas is what the host means; the network is what can be delivered.** The host paints the rooftop party; the network is the set of businesses that can make a rooftop party happen. Without the canvas, the network is a directory. Without the network, the canvas is a mood board.
- **The bot is the bridge.** It reads the canvas, searches the network, and either suggests or calls. That is why the supplier side has to be TOC's own: the bot can only reason over supply it can see, price and trust.
- **The chat carries the event through time.** The canvas is set once and adjusted; the chat is where announcements, decisions and the day-of run. That is the "two chats" instinct: the host's conversation and the guests' conversation are not the same room.
- **The trackers are the host's trust surface.** He asked for calls the host can review and location the host shares. Those are not conveniences. They are the reason a host would let a bot act for them.

## 3. What is genuinely different from the v1 in the repo

The repo's v1 (`doc/functional-flow/v1-functional-flow.md`, with D1 to D8 approved) is a **private event planner with no chat, no vendors and no calls**. Its scope line is "one registered host (optionally with a co-host) creates and plans a private event end to end: guest list, per-guest digital invitations, attributable RSVP tracking, planning checklist, budget, day-of view", and its Out list names "vendor marketplace/booking" and "business accounts".

| | v1 in the repo today | His vision |
|---|---|---|
| The guest channel | A per-guest invitation link to a fast guest page. No chat, no group. | A group with a moderator bot, guests join by link, announcements in the channel. |
| The plan | A checklist and a budget, per event. | A canvas the host paints, with the invitation card made in it. |
| Vendor side | Checklist items with a free-text name. No marketplace, no booking. | TOC's own supplier network, bot-suggested by distance and budget, and booking. |
| Host tooling | Screens and tabs. | Interfaces that act: contacts, reviewed calls, shared location, calls to hotels and chefs. |
| Accounts | Host and co-host only. Guests have no account. | Plus a supplier-side entity: hotels, restaurants, bands, decorators, cleaning services. |
| RSVP's role | The thing the product is measured on. | Useful, not load-bearing: bookings happen in advance. |
| Photos | Out of v1. Photo posting, likes and comments sit in the social phase (v1 flow §1 Out, §6). | One shared album per event that any guest can add to, with the host owning it. |
| The promise | "You will not lose the count." | "You will not do the work." |

**What v1 still is, and why it survives this.** The smallest slice that ships without chat, vendors or calls is exactly what the repo already has: an account, an event, a guest list, per-guest links, a guest page that loads fast, an RSVP count, a checklist, a budget, a day-of view. Every one of those is needed by his vision too. A canvas needs an event behind it. A bot that suggests vendors needs the event's date, city, guest count and budget, which is the v1 event record. A booking needs a guest count, which is v1's RSVP. **His vision does not replace v1. It builds on it, and v1 is the only part that can be tested without any supply.** The shared album is the one part of his vision that v1 deliberately leaves out, because photos sit in the social half; it changes nothing in v1, and it belongs to the event page when the social phase opens.

## 4. Recommended sequence

**This section is a recommendation by Instinct. It is not his decision, and nothing here has been agreed.**

The order below is chosen so that each step can be tested on its own, and so that the expensive and irreversible choices come after the cheap evidence.

1. **Ship v1 as scoped.** No chat, no vendors, no calls. It answers one question: does a host come back to the event workspace between creating the event and the day itself. Everything later depends on that answer.
2. **Add the canvas as a planning surface on the existing event.** The canvas starts as a view over what v1 already holds: the functions, the checklist, the budget, the invitation card. This is where "paint how the party will look" becomes a screen, without any new supply and without chat. Card generation already belongs to the canvas at this stage.
3. **Add the bot inside the event, in suggest-only mode.** It drafts the card, drafts the checklist, drafts the guest messages, and proposes vendors from a list TOC has curated by hand. It calls nobody and books nothing. This is where the host learns whether they trust the bot's judgement, at the cheapest possible cost.
4. **Supplier network v0: registration and a curated list, in one city.** Businesses can register and post. The bot suggests from it. No booking, no payments, no live availability. Supply is seeded by hand and the network is judged on whether the listings stay accurate.
5. **Booking, with the bot calling, and the host approving.** Only after 3 and 4: the bot can only commit safely against supply it can see and a host who has learned to trust it.
6. **The chat.** Last, deliberately. It is the piece with the highest fixed cost and the least reversible platform decision, and the canvas, the trackers and the network can all be delivered without it. His own instinct that a group is created with the event can be satisfied late by opening the group at the moment the host first needs to talk to guests, which is when the invitation goes out.

The single most useful thing to decide early is **which city and which event type the supply is built for** (section 6). The sequence above is cheap until step 4 and expensive after it.

## 5. The decisions this would supersede or reopen

Read against `doc/tech-decisions/decisions.md` and the flow. None of these is changed by this document. Each one is the Owner's call, and the row is named precisely so the Tech Lead can act on the answer.

| Decision | What it says today | What his vision does to it |
|---|---|---|
| **D4** (approved 2026-12-07) | "V1 = single organizer. Start with the easier product: one human creating and planning their own events... Institutional/B2B comes later." | **Reopened.** A supplier side where hotels, restaurants, bands, decorators and cleaning services register is a second entity class with its own accounts, in the first product, not later. D4's "B2B comes later" is the specific sentence his vision reverses. The "one human planning their own event" half still holds: the host is still one person. |
| **The vendor decision, recorded in `idea.md` under "Decisions made (2026-12-07)", item 5** | "Vendors stay as checklist items in v1, no marketplace/booking." Restated in the v1 flow §1 Out ("vendor marketplace/booking") and §6 ("vendor booking or marketplace"). | **Superseded.** This is the decision his vision is built against. Booking and a supplier network are the product, not a later phase. |
| **The v1 scope line** (v1 flow §1) | In: "one registered host (optionally with a co-host) creates and plans a **private** event end to end". Out (deferred): "public event search/discovery, follow, feeds, photo posting/likes (social app), vendor marketplace/booking, payments, business accounts." | **Partly superseded.** Vendor marketplace and booking move in. Business accounts move in, as the supplier side. Payments become unavoidable once booking exists. Discovery, follow and feeds stay out. The "private event" half still holds. |
| **D1** (approved 2026-12-07) | "Two backend domains, one frontend": an organizer app and a social network app as separate services. | **Reopened in shape, for the Tech Lead to judge.** A supplier network is a third domain with its own accounts, listings and (later) bookings, which is neither the organizer nor the social side. This is a technical consequence of his vision, not a product decision, and this document does not settle it. |
| **D6** (approved 2026-12-22) | Per-guest invitation links with attribution, open-tracking, per-guest revoke, a names-only generic group link, a QR footer on the share image. | **Reopened in importance, not in mechanism.** His vision says guests join a channel and that he does not depend on the RSVP because bookings happen in advance. Per-guest links are still the honest way to get a guest into the group, and the count is still what a caterer is booked against. What weakens is the claim that attribution is the product's core promise. |
| **D5** (approved 2026-12-07) | The AI-first principle: AI generation is the default creation path, the user selects and tweaks. | **Not superseded. Strengthened.** The bot, the generated card and the canvas are D5 taken further than the flow takes it. Worth stating plainly because D5 is the row most easily mistaken for the vendor decision: **D5 is the AI-first principle, and the vendor decision is an `idea.md` line, not D5.** |
| **D2, D3, D7, D8** | Performance first; free to start with ads later; one event with multiple functions; the guest-page weight budget. | **Untouched.** His message says nothing about pricing, so D3 stands until he says otherwise. D7 (functions) and D8 (weight budget) still apply, though D8 gets harder to guarantee if the guest surface moves inside a chat app he does not control. |

## 6. The open questions

Stated as questions, with the cost on each side. These are his to answer; nothing below is decided.

**1. Which platform carries the group: TOC's own chat, WhatsApp, or no chat at all and the event page only?**

- *Own chat:* every feature he described becomes buildable, including the bot's presence, announcements, the canvas dropping into the conversation, and calls made on the host's behalf. It is also the most expensive thing in the document, and it puts TOC in competition with the app the guests already live in, for a conversation that lasts a few weeks.
- *WhatsApp:* where India already is, so guests do not have to be moved, and the invitation reaches them where they read everything. But he is sceptical of WhatsApp as a company, and the bot's power is limited to what a business account allows: no custom canvas in the thread, templated messages, per-message costs, and rules that can change without notice.
- *Event page only:* no chat, no group, no platform dependency. The canvas, the trackers and the invitations all still work. What is lost is the room where announcements happen, and the sense that the event has a place.

**2. TOC's own supplier network, or integrating the ones that already exist?**

- *Own network:* the bot can only suggest what it can see, price and trust, and a hand-curated network is the only way to get that. It is also the two-sided problem in section 7, paid for by TOC.
- *Integrate existing ones:* supply on day one, no cold start. But coverage is uneven outside a few categories, prices and availability arrive as another company's data, the bot can only recommend who is listed, and the supplier relationship belongs to someone else. He said the supply is identified "through our network", which points at the first option, and that is a large commitment.

**3. Which city and which event type is the beachhead?**

- A city decides where supply is seeded and where the bot's suggestions are real. An event type decides the checklist, the card, the budget shape and the vendors. The narrower both are, the sooner the product is genuinely useful; the broader they are, the more supply has to exist before the first host gets a good answer.
- His own example is a rooftop party. The repo's anchor scenarios are a parents' 25th anniversary and a couple's own wedding. Those three need different supply. Choosing one is what makes step 4 in section 4 possible at all.

**4. May the bot call vendors and commit before he approves?**

- *May commit:* the host's real complaint ("I do not want to make the calls") is answered, and speed of booking becomes the product. But a wrong price, a wrong date or a wrong venue is committed in the host's name, with the host's money, before the host has seen it. Undoing it is a phone call the host now has to make, which is the work the product promised to remove.
- *May not commit:* the bot calls, gathers price and availability, and brings back options the host confirms with one tap. Slower by minutes, and the host stays the one who commits. This is the version that matches how the repo already handles every other irreversible step.

**5. A detail to confirm, not a decision:** he said every event gets **two** chats. Which two was not stated. A host-side chat and a guest-side chat is the natural reading, but it is a reading, and the answer changes what the bot does in each.

## 7. What would have to be true for this to work

Honestly, and in the order the risk sits.

**The two-sided supply problem.** This is the one that decides the company. A host comes once, for one event, and never comes back for a year. A hotel, a band or a decorator is on the network every week, and needs the network to send them real bookings or they stop maintaining their listing. So the supply side must be worth more to the supplier than the effort of keeping a listing current, before there are enough hosts to send them anything. That means supply is seeded by hand, in one city, in one or two categories, at TOC's cost, and it stays accurate only because someone is accountable for it. The failure mode is quiet: stale listings, wrong prices, and a bot that confidently recommends a restaurant that stopped taking party bookings in March.

**The bot has to be right about money, not just helpful.** A wrong suggestion costs the host a moment. A wrong price, a wrong date or a wrong venue costs the host money and the supplier their reputation, and it happens in the host's name. That is a much higher bar than a card generator needs, and it is the reason calls and commitments belong at the end of the sequence rather than the start.

**Someone has to be accountable when a booking goes wrong.** If the bot calls the hotel and the hotel says the date was never confirmed, the host has nobody to argue with. Either TOC stands behind the booking, or the host confirms every commitment themselves. Both are legitimate; pretending neither is needed is not.

**Calls in India are a regulated surface, not a feature.** Recording and reviewing a host's calls, and a bot placing calls to businesses, both need consent that is explicit and per-person, and a bot calling at scale runs into telephony and unsolicited-communication rules. This is solvable, and it is a compliance and cost line that does not exist in the current plan. It is also the part of his vision most likely to be quietly dropped in build and most likely to be noticed by the host if it is.

**The host has to hand over the part they enjoy.** Choosing the venue and the decor is the fun part of planning a party for many hosts. A product that does it for them is only welcome if it is visibly better at the boring middle: the calls, the follow-ups, the prices, the confirmations. "AI-native, not exactly a personal assistant" is the right instinct, and it is also the hardest line to hold, because the easiest thing to build is an assistant.

**A Notion-grade tracker is a large build.** He named one per event. The v1 checklist and budget are the honest starting point, and a real tracker is a product of its own. It should be judged as its own bet, not assumed as part of the canvas.

**And the test that would falsify it:** if hosts, given a working canvas and a curated list, still make their own calls and keep their own spreadsheet, then the bot is a nice-to-have and the supply network is a directory. That is worth knowing before the supplier side is built, and it is why v1 comes first.

## What this document does not do

It does not accept his vision, change any decision, or edit any technical document. `doc/functional-flow/` and `doc/tech-decisions/` are unchanged. It asks for his answers to the four questions in section 6, and for a decision on the rows in section 5.
