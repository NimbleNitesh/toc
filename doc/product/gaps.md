# TOC v1: product gaps review

> Status: DRAFT for review
> Author: Instinct (Chief of Staff), 2026-12-21
> Reviews: `doc/functional-flow/v1-functional-flow.md` (DRAFT), read against `doc/functional-flow/idea.md` and `doc/tech-decisions/decisions.md`.
> Needs Owner review. This file edits no functional flow and no technical document.

## What this is

A product read of v1, not a feature list. Every item below is something that threatens the promise v1 makes in its own scope line (§1): "One registered host (optionally with a co-host) creates and plans a **private** event end to end: guest list, digital invitations, RSVP tracking, planning checklist, budget, day-of view."

One test applied to every candidate:

1. Does v1 still do what it says without this?
2. If it ships as the flow reads today, does the host end up with a wrong number, an unresolved guest, or a link that reached nobody?
3. Can the answer fit inside the existing six screens (§4), with no guest account, no payment, and no automated guest messaging?

Anything that failed only question 1 went to v2. Anything that survived question 1 but leaves visible manual work is marked v1-acceptable, with the workaround named so it is not discovered later as a bug.

The three buckets:

- **v1-blocking**: the promise breaks, or the host produces a number they cannot stand behind. Fix stays inside v1's existing scope.
- **v1-acceptable**: ship without it, but name the tradeoff and the manual workaround.
- **v2**: real, deliberately out of scope.

The flow header names two anchor scenarios that must be served perfectly: *a son plans his parents' 25th anniversary* and *a couple plans their own wedding*. Where I had to choose, I protected the anniversary: roughly 30 guests, family, WhatsApp, one host doing everything from a phone. It is the smaller and more certain case, and the wedding is where the scope questions concentrate (B5).

## The six that block

### B1. The guest link has no identity, so nothing in the RSVP loop is attributable

**What is missing.** §3.4 promises "Host sees live RSVP status per guest in the dashboard", and §3.3 gives the host one shareable link. A single link cannot tell the product which guest opened it, so a per-guest status can only exist once an RSVP arrives already attached to a guest row, and the flow never says how that attachment happens. Three things follow. The host cannot tell who was reached, who opened and decided not to answer, and who was never sent the link at all. A guest who loses the link has no way back in. The host has no way to revoke a link that reached the wrong person.

**Why it matters for this product.** One person plans the 30-guest anniversary over WhatsApp. Their real question on the Guests tab is not "who said no", it is "who have I not heard from", and the product cannot answer it. The flow's central claim (live per-guest status) becomes unfalsifiable in practice: a guest who never replied and a guest who never received anything look identical. A host who chases the wrong four people, or books 30 plates for 18 confirmed because 12 never got the link, blames the tool and not WhatsApp. This is the gap that decides whether the product is better than a group chat.

**Where.** §3.3 (shareable link, manual share), §3.4 (per-guest status), §4 screen 4 Guests tab, screen 6.

**Smallest product answer.** One durable link per guest instead of one link per event: `event/g/<guest-token>`. Opening it records "opened at" server side and shows that guest their own RSVP. Same manual share, same screens, no accounts. The Guests tab gains three states per guest (not opened, opened with no reply, replied), a "not replied" filter, and a copy-ready message per guest (text plus that guest's link) that the host pastes into WhatsApp themselves. A per-guest "revoke link" covers the wrong-person case. For the case where the host genuinely posts once in a family group, add a generic link that asks the visitor to find their own name and then hands them their personal link.

### B2. The RSVP loop has no clock and no chase state

**What is missing.** §3.4 has three RSVP options and no deadline. §3.6 needs a "confirmed guest count" on the day. Nothing defines what "Maybe" counts as, when the list closes, or what the host does about guests who have not answered. §6 rules out "notifications beyond in-app", which for a guest with no account means no reminder exists at all.

**Why it matters for this product.** An anniversary is booked against a caterer's plate count and a hall's capacity, and both need a number the host can defend on a date. Without a deadline the count never converges, and "Maybe" sits inside the total doing quiet damage. The obvious workaround, the host typing "please reply by the 10th" into their own WhatsApp message, leaves the product with no record of who was asked, when, or twice. The chase becomes 30 manual messages with no state, which is precisely the work the product exists to remove.

**Where.** §3.4 (RSVP options), §3.6 (confirmed guest count), §4 screen 4 Guests tab, screen 6.

**Smallest product answer.** One field on the event: an RSVP-by date, shown on the guest page as a countdown and enforced only as a label ("RSVPs closed, ask <host> if you are late"). Maybe counts as not confirmed, gets its own band on the guest list, and is treated as unresolved by the chase filter from B1. The reminder is the copy-ready message from B1 plus a "copy all reminders" batch. No scheduler, no SMS, no cost, manual share intact.

### B3. Plus-ones and children are a number, not people

**What is missing.** §3.4 collects "number of accompanying people" as a count. The guest list is name plus phone and/or email (§3.3), so accompanying people never become rows. §3.5 then divides total cost by "confirmed guests", where one confirmed guest with two companions is three people and three plates.

**Why it matters for this product.** Indian family events are the reason plus-ones exist, and the host needs the names for three jobs the flow already contains: catering headcount, return gifts (a checklist item named in §3.2), and the card wording ("Mr and Mrs Sharma and family"). A bare count of 2 sends the host back to WhatsApp to ask who, which is the phone call the product was meant to save. The budget divisor then errs in the direction that hurts, because the host budgets low per head.

**Where.** §3.4 (accompanying people), §3.2 (catering, return gifts as checklist items), §3.5 (per-guest cost), §4 screens 4 and 6.

**Smallest product answer.** Companions as named rows the guest fills in when adding one (name plus an optional "child" tick), capped by an optional per-guest allowance the host sets (0, 1, 2, no limit). No new screen: a field group on the RSVP form and a column on the guest list. The budget divisor becomes confirmed adults plus confirmed children, shown separately, because children price differently at every caterer.

### B4. The thing that actually gets forwarded carries no way back

**What is missing.** §3.3 gives two artifacts, a link and a share-as-image export. Only the link RSVPs. In practice the image is what a family forwards: to cousins, to a group, to someone the host forgot. An image has no clickable path, so every forward past the first hop creates a guest the product can never receive an RSVP from.

**Why it matters for this product.** The flow itself names WhatsApp as the primary channel ("designed to be pasted into WhatsApp"). In that channel the card image is the emotional artifact and the forward is the distribution mechanism. A v1 where the forward silently loses the RSVP path means the host's count is structurally incomplete, and the host has no way to know why.

**Where.** §3.3 (share-as-image export), §4 screen 5 Invitation builder, screen 6.

**Smallest product answer.** Bake the event's short link and a QR code into the exported image, in a fixed footer strip that cannot be accidentally cropped, and put the same link in the copy-ready share text. A QR is the one thing that survives printing, framing and a forwarded JPEG, and it needs no new screen.

### B5. A single date cannot carry one of the two stated anchor scenarios

**What is missing.** §3.1 says "Date & time (single date in v1)", while the flow's own header says the flow must serve "a couple plans their own wedding" perfectly. `idea.md` leaves the question open ("Multi-day events (e.g., weddings): single date in v1? **Confirm.**"), and `doc/status/tech-status.md` lists "single-vs-multi-day events" among the Owner decisions still pending.

**Why it matters for this product.** An Indian wedding is mehndi, haldi, sangeet, wedding and reception across two or three days and often two venues, and even the anniversary scenario often has a pooja the evening before. With one date the host either splits one event into five (five guest lists, five RSVPs from the same people, five budgets, no roll-up, which breaks §3.5 and §3.6) or the product fails the scenario it named first. This is the cheapest item on the list to settle now and the most expensive to change later, once the checklist, budget, invitation and day-of all assume a single date.

**Where.** §3.1, §3.3 (invitation details), §3.6 (day-of), `idea.md` open question 5, §4 screen 3.

**Smallest product answer.** This is a scope decision and not a defect, so it belongs to the Owner under the AGENTS.md gate. Two honest options:

- **A, confirm single date.** Keep §3.1 as written and drop the wedding from the promise: state that v1 serves single-day events and that the couple scenario is served by one event per function. Cheapest, and it turns a hidden limitation into a stated one.
- **B, one event with several functions.** The event keeps one headline date and gains an ordered list of functions (name, date, time, venue). The invitation and the day-of view show the schedule. Checklist, budget, guests and RSVP stay at event level. One repeater on screen 3, one section on screens 5 and 6, no second budget, no second guest list.

I would take B, given that the flow names both the anniversary and the wedding as anchor scenarios, and I would take it now.

### B6. No weight budget for the guest page, so D2 is unenforced

**What is missing.** D2 makes performance a first-class requirement, and §3.4 asks for a "fast, mobile-first page", but nothing sets a number. The page's heaviest asset is the AI-generated card from §3.3. Nothing in the flow says what the page must do inside WhatsApp's in-app browser, which is where essentially every Indian guest will open it, or on a low-end Android on a congested network.

**Why it matters for this product.** The guest is a stranger on a 2 to 4 GB Android phone, on mobile data, inside another app, with no reason to wait. If the first view takes four seconds because the card is a multi-megabyte PNG, the RSVP rate collapses, and the host sees a slow trickle of replies with no idea the page was the cause. This is the one requirement the team has already agreed on (D2) and the product side has left unquantified, so it will lose to whatever the card generator ships.

**Where.** §3.4, §4 screen 6, D2, §4 screen 5 (card export).

**Smallest product answer.** Three numbers and one rule, written into the spec: first view under about 200 KB, card under about 120 KB (compressed JPEG or WebP, not PNG), interactive under about 1.5 s on a throttled 3G profile. The invitation's text renders before the card image. The RSVP form posts as a plain form so it works without JavaScript. Card generation emits a web version and a print-and-share version rather than one large file serving both.

## The v1-acceptable set

Each of these ships with a named tradeoff. None should be discovered later as a bug.

### A1. Two hosts, one checklist, no attribution

§2 gives the co-host "same powers as host on that event", and §3.2 puts an owner and a cost on every checklist item. Two people editing the same wedding budget from two phones will silently overwrite each other, and neither will trust the number afterwards.

**Tradeoff if cut:** a lost edit the host has to notice, explain and re-enter.

**Smallest product answer:** show "last edited by <name>, <time>" on each item. On a save that would overwrite someone else's newer edit, keep both and show "edited while you were typing" instead of overwriting. Removing a co-host reassigns their items to the host rather than orphaning them. No realtime sync in v1.

### A2. Guest-list privacy: the guest page must never become a directory

The link is forwardable, so the invitation page shows event details and the venue to whoever holds it. The most natural next request, "show who is coming", would publish every guest's name and phone to anyone with the link. The host is also entering other people's numbers without their consent, which is a real obligation and a trust question, not only a policy one.

**Tradeoff if cut:** a forwarded link reaches an uninvited person. Accepted, with per-guest revocation (B1) as the control.

**Smallest product answer:** a written rule that no guest data appears on any guest-facing page, ever. No "who is coming" in v1, however often it is asked for. Per-guest revoke, and the invitation link stops resolving a few days after the event. For the surprise-party case, which the anniversary scenario invites, one line of copy on the guest page and in the share template asking guests not to forward.

### A3. AI-parsed guest lists arrive with duplicates

§3.3's parsing of pasted WhatsApp text is the most-used entry point, and it will produce the same person twice ("Ramesh uncle" and "Ramesh Sharma", or the same number pasted twice). Duplicates split an RSVP, send two links to one person, and inflate the headcount. Editing a guest's name after they replied must not lose the reply.

**Smallest product answer:** flag likely duplicates at parse time for the host to merge. A merge keeps the surviving guest's link and their RSVP. Editing a name never changes the token, and deleting a duplicate kills its link.

### A4. Language is one field, and it decides the RSVP rate

The anniversary scenario's guests are the host's parents' generation. An English-only card and page loses some of them to a phone call, which puts the host back in the loop the product was meant to remove. D5 makes the fix nearly free, and the risk is the default: a card generated from an English one-line description comes back in English unless the host says otherwise.

**Smallest product answer:** one language per event, chosen at creation, applied to card text and to the guest page's labels. The host's own interface stays English. Never force an English card on a host who described the event in Hindi. A per-guest language switcher is v2.

### A5. Day-of has to survive a venue with bad signal

§3.6 is a live dashboard read at a hall on a Saturday evening, often by whoever is holding the phone, not always the host. What the host actually needs in hand is a number to give the caterer and a list to show a coordinator.

**Tradeoff if cut:** the page may not load when it matters, and the host falls back to a screenshot taken at home.

**Smallest product answer:** a "print or copy as text" path for the guest list and the unresolved checklist. A headcount line split into confirmed adults, children and unconfirmed. The page keeps working from what it already loaded if the network drops.

### A6. The guest page has no host notes

§3.4 shows the card, details, a map link and a countdown, with no place for what guests actually ask: dress code, parking, which gate, who to call. Today those arrive as 30 private WhatsApp messages to the host.

**Smallest product answer:** one free-text notes block on the event, rendered on the guest page, plus a tap-to-call or WhatsApp link to the host. No guest-to-host messaging in v1.

### A7. Budget is unstated in currency and cannot express a plate rate

§3.5 gives planned versus actual per item and a per-guest figure, with no currency named and no quantity. The largest line in an Indian event budget is catering at a rate per plate, which the host has to pre-multiply by hand and then redo every time the count moves.

**Smallest product answer:** INR only, whole rupees, no FX and no paise in v1. An optional quantity times rate on a cost line, so "1,200 x 60" stays live and follows the confirmed count. The per-guest divisor is fixed together with B3.

### A8. The host hears about RSVPs only if they open the app

§6 rules out "notifications beyond in-app". Over the weeks a wedding is planned, a host who has to remember to check will let replies sit unseen, and the live-tracking value quietly decays.

**This is a doc conflict rather than only a gap:** §3.3's "no email/SMS automation" is about guests and deliverability cost, while §6 is broader. Either way it deserves an explicit line in the flow.

**Smallest product answer:** an in-app line the host can copy ("12 going, 4 not replied, 9 not opened"), and, if the Owner allows a single exception, a weekly digest email to the host's own address, which is not guest email and carries no deliverability risk.

### A9. Family photos enter the card generator with no stated handling

§3.3 invites "photo of mom & dad". A photo of a host's parents is a sensitive artifact, the product is free, and the host is being asked to trust a stranger's link with it. The handling should be stated before the upload is requested.

**Smallest product answer:** photos render the card only, are visible to the host alone, are deletable by the host, are never used to train anything, and the shared artifact is the flat image, so the source photo never travels with the card.

## v2, deliberately

- Guest accounts, cross-event history, a guest's own list of invitations.
- Automated reminders by WhatsApp, SMS or email at scale. This is what v1 buys its way out of, and it is the first real cost line.
- Arrival check-in at the venue, seating plans, table assignment.
- A second function with its own guest list and budget, as opposed to B5's functions inside one event.
- Gifts and registry tracking, thank-you lists, a post-event photo album, which is the social app's half.
- Importing a guest list from the phone's contacts.
- Live multi-user editing with presence.

## What I left out on purpose

Public events, discovery, follows, feeds, photo posting and likes (§1 Out, §6). Vendor marketplace and booking (§1 Out; D5 keeps vendors as checklist items). Payments (§1 Out, §3.5). Business accounts (§1 Out, D4). Native mobile apps (§6). These are decided, not missing, and re-litigating them would produce the wishlist this document is not meant to be.

## The three decisions this needs

1. **B5, single date.** Confirm single-day scope, or adopt functions inside one event. This blocks locking the flow.
2. **A8, host notification.** Keep §6 as written, or allow the host digest. One line in the flow either way.
3. **B1 and B4, the only two places this review adds something the flow does not already name** (a per-guest link form, and a QR footer on the exported image). Everything else here is a field, a filter or a rule on an existing screen. If v1 is to be held exactly to today's text, these are the two to argue about, and both argue back.
