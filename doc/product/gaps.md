# TOC v1: product gaps review

> Status: DRAFT for review (revision 2)
> Author: Instinct (Chief of Staff). Revision 1: 2026-12-21. Revision 2: 2026-12-22.
> Reviews: `doc/functional-flow/v1-functional-flow.md` at commit `1c1d3e9` (2026-12-22), read against `doc/functional-flow/idea.md`, `doc/tech-decisions/decisions.md` (D1-D9), `doc/status/tech-status.md` and `AGENTS.md`.
> Needs Owner review. This file edits no functional flow and no technical document.
> Supersedes revision 1, which was merged in PR #1 on 2026-12-21. No gap from revision 1 is dropped: each keeps its heading and states its status against the current flow.

## What changed since the first review

Revision 1 read a flow whose invitation was a single shareable event link, whose event had one date, and whose checklist carried no edit attribution. Two commits since then change that. `e8fa814` adopted the review into the flow and logged D6-D9 as proposed decisions. `1c1d3e9` records the Owner's answer, D6, D7 and D8 approved and D9 rejected, and updates the flow and the tech status.

The flow now carries most of revision 1's own smallest-answer list: per-guest links with opened-at tracking and a not-replied filter (§3.3), an RSVP-by date (§3.4), named companions with a child tick (§3.4), a QR and short link in the exported image (§3.3), a written performance budget (§3.4), co-host edit attribution (§3.2), one language per event (§3.1), INR with quantity times rate (§3.5), offline print and copy (§3.6), host notes (§3.4), photo handling (§3.3), and an ordered functions list in place of the single date (§3.1).

Where every gap stands now:

| Gap | First review | Now | What closed it, or what is left |
|---|---|---|---|
| B1 per-guest attribution | blocking | **Partly resolved** | §3.3 gives a per-guest token, opened-at, three states, a not-replied filter, revoke and a generic picker. No sent state, so never-sent still reads as ignored. |
| B2 clock and chase state | blocking | **Partly resolved** | §3.4 gives the RSVP-by date, countdown and soft label. No band or filter for "maybe", and no batch reminder copy. |
| B3 companions as people | blocking | **Resolved** | §3.4 named rows, child tick and allowance; §3.5 and §3.6 split adults from children. |
| B4 forwarded image | blocking | **Resolved, one line to write** | §3.3 bakes a short link and QR into a fixed footer. The flow does not say the footer carries the generic link rather than a personal one. |
| B5 single date | blocking | **Resolved** | D7 approved; §3.1 headline date plus functions; §3.4 and §3.6 show the schedule. |
| B6 guest-page weight | blocking | **Resolved** | D8 approved and written into §3.4 as numbers. |
| A1 co-host attribution | acceptable | **Resolved on checklist items** | §3.2 last-edited by, both versions on conflict, reassign on removal. Guest-list merges and deletes stay unattributed. |
| A2 guest-list privacy | acceptable | **Partly resolved, and now self-contradictory** | §3.4 and §6 say no guest data on any guest-facing page, ever. §3.3 publishes names on the generic picker. |
| A3 duplicates | acceptable | **Resolved** | §3.3 parse-time flag, merge keeps link and RSVP, rename keeps the token, delete kills the link. |
| A4 language | acceptable | **Resolved** | §3.1 one language per event, applied to card text and guest-page labels. |
| A5 day-of offline | acceptable | **Resolved as spec** | §3.6 print or copy as text, and the dashboard works from state it already loaded. |
| A6 host notes | acceptable | **Resolved** | §3.4 notes block plus tap-to-call or WhatsApp host. |
| A7 currency and plate rate | acceptable | **Resolved** | §3.5 INR only, quantity times rate, divisor split into adults and children. |
| A8 host notification | acceptable | **Closed by decision, not by feature** | D9 rejected on 2026-12-22. §6 carries the line, §3.6 has the copyable summary. |
| A9 photo handling | acceptable | **Resolved** | §3.3 states the photo rules before the upload is requested. |

Four gaps are new, created or exposed by the revised flow:

- **N1, blocking.** A per-guest message pasted into a group writes every RSVP to one guest, silently. §3.3 hands the host a per-guest message and a separate group link, and nothing stops the likely mistake.
- **N2.** The names-only picker dead-ends for a guest who is not on the list, which is exactly the forgotten guest the forwarded card was meant to reach.
- **N3.** "Maybe" is a reply, so it leaves the not-replied filter, and it is unconfirmed, so it stays in the headcount. It has no band or filter of its own.
- **N4.** With several functions, two places that say "the event date" no longer say which date: the guest-page countdown and the point where invitation links stop resolving.

Two doc-level notes, both in files this review does not own:

- §3.1, §3.3 and §3.4 still mark D6, D7 and D8 as "*(proposed)*", and `idea.md` still calls D8 proposed, while `decisions.md` records all three approved on 2026-12-22. Read on its own, the flow says those decisions are still open.
- §7 of the flow records A1-A7 and A9 as adopted "with named workarounds". A2 landed as a contradiction rather than a rule, and B2's chase state and batch reminder did not land at all. §7 and `tech-status.md` belong to the Tech Lead.

## What this is

A product read of v1, not a feature list. Every item below is something that threatens the promise v1 makes in its own scope line (§1): "One registered host (optionally with a co-host) creates and plans a **private** event end to end: guest list → per-guest digital invitations → attributable RSVP tracking → planning checklist → budget → day-of view."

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

Revision 1 closed with three decisions. All three have answers now: D7 for B5, D6 for B1 and B4, and D9 rejected for A8. What is left is in the last section.

## The six that blocked

Each entry states its status against the current flow, then what the first review saw and why it mattered, then what is still open.

### B1. The guest link has no identity, so nothing in the RSVP loop is attributable

**Status now: partly resolved.** §3.3 gives every guest a durable personal link `event/g/<guest-token>`, records "opened at" server-side, and puts three states on the Guests tab, not opened, opened with no reply, replied, with a "not replied" filter and a per-guest revoke. §1 now promises "attributable RSVP tracking" and §3.6 shows per-guest status. The generic event link covers the one-post-in-a-group case. D6 is approved.

**What the first review saw.** §3.3 gave the host one shareable link, so a per-guest status could only exist once an RSVP arrived already attached to a guest row, and the flow never said how that attachment happened. Three questions followed: who was reached, who opened and decided not to answer, and who was never sent the link at all.

**What is still open.** The first two questions are answered. The third is not. Sending is still manual (§3.3, §5.4), so the product never observes a send, and a guest the host never messaged sits in the same state as a guest who was messaged and ignored: "not opened". With 30 guests and a copy-paste loop, the three the host forgot look like the three who are ignoring them. The action happens to be the same, message them again, which is why this stays v1-acceptable, but the host cannot tell a delivery problem from a silence problem, and that distinction is what B1 was about.

**Smallest product answer, still inside scope.** One tick per guest, "mark as sent", or an automatic tick when the host copies that guest's message. No new screen, no guest account. The "not opened" filter then separates never-sent from sent-and-unopened.

**Where.** §3.3 (per-guest links, copy-ready message), §3.4 (guest page), §3.6 (per-guest status), screen 4 Guests tab.

### B2. The RSVP loop has no clock and no chase state

**Status now: partly resolved.** §3.4 has the RSVP-by date as one field on the event, shown as a countdown, with a soft label after it passes ("RSVPs closed, ask <host> if you are late") and late replies still recorded. §3.6 splits the headcount into confirmed adults, confirmed children and unconfirmed, so a "maybe" no longer inflates the number the host gives the caterer.

**What the first review saw.** Three RSVP options, no deadline, no definition of what "Maybe" counts as, and no chase state. The count never converges, and the chase becomes 30 manual messages with no record of who was asked or when.

**What is still open, two things.**

1. **"Maybe" has no home.** §3.4 keeps three answers, going, can't come, maybe. §3.3 has three guest states, not opened, opened with no reply, replied. A maybe guest is "replied", so the not-replied filter drops them, and "unconfirmed" in the §3.6 headcount keeps them, with no band or filter of their own. The chase loop therefore never surfaces the guests most likely to move, and the maybes are counted by hand on the day. This is N3 below.
2. **The batch reminder did not land.** Revision 1's answer was the per-guest copy-ready message plus a "copy all reminders" batch for the filtered set. The flow adopted the per-guest message and the filter, not the batch, so chasing 12 guests is still 12 separate copy-pastes. One button on the filtered list closes it, with no scheduler and no automated send.

**Where.** §3.3 (states, filter), §3.4 (RSVP-by date, answers), §3.6 (headcount, summary line), screen 4, screen 6.

### B3. Plus-ones and children are a number, not people

**Status now: resolved.** §3.4 collects companions as named rows with an optional "child" tick, capped by an optional per-guest allowance (0, 1, 2, no limit). §3.5 divides cost by confirmed adults and confirmed children shown separately. §3.6 shows the same split on the day.

**What the first review saw.** A bare count of accompanying people, against a guest list of named rows, and a budget divisor of "confirmed guests", where one confirmed guest with two companions is three plates.

**One accepted residue.** The third job the first review named for names was card wording ("Mr and Mrs Sharma and family"). v1 generates one card per event, so per-guest card text is out of scope, and the guest's name reaches them on the personal page instead. That is a fair trade at this size, and it should be stated rather than discovered.

**Where.** §3.4 (companions, allowance), §3.5 (divisor), §3.6 (headcount), screens 4 and 6.

### B4. The thing that actually gets forwarded carries no way back

**Status now: resolved, with one line to write.** §3.3 makes the exported artifact a flat share image with a fixed footer strip carrying the event's short link and a QR code, and splits generation into a web version for the guest page and a print-and-share version. D6 approved it.

**What the first review saw.** Only the link RSVPed. The image is what a family forwards, to cousins, to a group, to someone the host forgot, and an image with no clickable path creates a guest the product can never receive an RSVP from.

**What is still unstated.** Which link the footer carries. It has to be the generic event link, the one that opens the names-only picker, because a personal token baked into a forwarded JPEG would attribute a stranger's RSVP to whichever guest owned the token. §3.3 says "the event's short link", which reads as the generic one, but this is the single sentence D6's attribution rests on, and it should say so outright. One sentence, no new work.

**Where.** §3.3 (share image, footer strip), screen 5, screen 6.

### B5. A single date cannot carry one of the two stated anchor scenarios

**Status now: resolved.** D7 is approved: one headline date plus an ordered list of functions (name, date, time, venue) on §3.1, with checklist, budget, guests and RSVPs staying at event level. §3.4 shows the function schedule on the guest page, §3.6 on the dashboard, and §4 screen 3 names the functions list as part of the wizard. `idea.md` open question 5 is closed the same way.

**What the first review saw.** §3.1 said "single date in v1" while the flow's header promised the wedding scenario, and `tech-status.md` still listed the question as open. One date would either split a wedding into five unrelated events or fail the scenario the flow named first.

**New from this change, one consequence.** The functions list is now the only schedule, and two other places still say "the event date" in the singular: the guest-page countdown and the expiry of invitation links. See N4.

**Where.** §3.1, §3.4, §3.6, screen 3, `idea.md` open question 5.

### B6. No weight budget for the guest page, so D2 is unenforced

**Status now: resolved.** D8 is approved and §3.4 carries the numbers: first view under about 200 KB, card image under about 120 KB as compressed JPEG or WebP and never PNG, interactive under about 1.5 s on a throttled 3G profile, must work inside WhatsApp's in-app browser on low-end Android, invitation text renders before the card image, RSVP form posts as a plain form so it works without JavaScript.

**What the first review saw.** D2 made performance a first-class requirement and §3.4 asked for a "fast, mobile-first page" with no number attached, so the requirement would lose to whatever the card generator shipped.

**What is left.** Nothing on the product side. This one is now a test in the tech spec, and the card generator has a hard size target to hit.

**Where.** §3.4, §4 screen 6, D2, D8, screen 5 (card export).

## The v1-acceptable set

Each of these ships with a named tradeoff. None should be discovered later as a bug. Status against the current flow first, then what remains.

### A1. Two hosts, one checklist, no attribution

**Status now: resolved on checklist items.** §3.2 shows "last edited by <name>, <time>", keeps both versions when a save would overwrite a newer edit ("edited while you were typing"), and reassigns a removed co-host's items to the host. §5.2 records that co-host conflicts are handled by attribution rather than realtime sync.

**What remains, one place.** The rule covers checklist items only. The guest list is the other shared surface, and it now holds destructive actions: a duplicate merge keeps one guest's link and RSVP, and a delete kills a link. With two hosts, neither shows who merged or deleted what, and both are irreversible. One "last edited by" on guest rows, or a confirmation that names the other host's recent edit, is enough. Small, and worth doing before the wedding scenario is tested with two phones.

### A2. Guest-list privacy: the guest page must never become a directory

**Status now: partly resolved, and the flow now contradicts itself.** §3.4 and §6 state the rule as absolute: "no guest data appears on any guest-facing page, ever", and "any guest data on guest-facing pages" is listed as not in v1. §3.3 then gives the generic event link a picker that shows the visitor a list of guest names, described as "names only, never phone/email/RSVP data (A2)". The rule and the picker cannot both be read as written, and the personal page has to show a guest their own name and their own RSVP, which is guest data on a guest-facing page too.

**What landed from the first review.** Per-guest revoke, invitation links that stop resolving a few days after the event, and one line of copy asking guests not to forward. Those were the controls the first review asked for.

**Smallest fix.** Restate the rule as "no other guest's data": a guest sees their own name and their own RSVP, and no guest-facing page ever shows another guest's name, phone, email or answer, with the picker as the single deliberate exception. Then settle the exception itself, which is a policy call for the Owner: names listed, or a "type the name you were invited under" box that confirms a match without publishing the list. The second is barely more work and removes the only place v1 hands out a guest list to whoever holds a link.

**Where.** §3.3 (generic picker), §3.4 (privacy rule), §6, screen 6.

### A3. AI-parsed guest lists arrive with duplicates

**Status now: resolved.** §3.3 flags likely duplicates at parse time for the host to merge, a merge keeps the surviving guest's link and RSVP, editing a name never changes the token, and deleting a duplicate kills its link. That is the full answer revision 1 asked for.

### A4. Language is one field, and it decides the RSVP rate

**Status now: resolved.** §3.1 adds one language per event, chosen at creation and defaulting from the description, applied to card text and guest-page labels, with the host's own UI in English. A per-guest switcher stays v2.

### A5. Day-of has to survive a venue with bad signal

**Status now: resolved as a spec.** §3.6 adds a "print or copy as text" path for the guest list and the unresolved checklist, and requires the dashboard to keep working from already-loaded state when the network drops. The headcount line is split three ways, which is what the host reads to the caterer.

**What is left.** The concrete caching rule is the Tech Lead's to write into the spec. The product requirement is stated.

### A6. The guest page has no host notes

**Status now: resolved.** §3.4 adds a host notes block for dress code, parking, gates and who to call, plus a tap-to-call or WhatsApp link to the host. Still no guest-to-host messaging in v1.

### A7. Budget is unstated in currency and cannot express a plate rate

**Status now: resolved.** §3.5 sets INR only with whole rupees, no FX and no paise, adds an optional quantity times rate on a cost line that "can follow the confirmed count live", and fixes the per-guest divisor together with B3.

**What remains, one ambiguity.** With adults and children counted separately, a plate line has two candidate counts to follow, and caterers charge them differently. One clause should say which count drives the quantity, or let the host pick the count per line. Small, but it is the line the host re-multiplies by hand today, so it should not be left to the implementer.

### A8. The host hears about RSVPs only if they open the app

**Status now: closed by decision, not by feature.** The Owner rejected D9 on 2026-12-22: no email automation of any kind in v1. §6 now carries that line explicitly, and §3.6 gives the host an in-app summary line they can copy.

**What that means.** The first review's tradeoff stands as accepted: a host who does not open the app learns nothing about a reply, for the weeks a wedding is planned. The flow is now honest about it, which is what the review asked for. This is the one place where the product chose the smaller answer, and it is worth re-reading once the anniversary scenario is run with a real host.

**One small residue.** The example summary line in §3.6 reads "12 going, 4 not replied, 9 not opened", which has no bucket for "can't come" and no bucket for "maybe", against three RSVP answers and three guest states. The line should be spelled out as counts that add up to the guest list, or a host will read 25 of 30 and wonder about the other five.

### A9. Family photos enter the card generator with no stated handling

**Status now: resolved.** §3.3 states the rules before the upload is requested: photos render into the card only, are visible to the host alone, are deletable by the host, are never used for training, and only the flat image is shared, so the source photo never travels with the card.

## New since the flow changed

### N1. A per-guest message pasted into a group writes every RSVP to one guest

**v1-blocking.**

**What is missing.** §3.3 gives the host two artifacts: a copy-ready message per guest containing that guest's personal link, and a generic event link for the case where they post once in a family group. Nothing in the flow stops the host from pasting the per-guest message into the group. That is the likely mistake rather than the unlikely one: the per-guest message is the one carrying the card text, the host is already in WhatsApp, and the two artifacts sit next to each other on the same screen.

**Why it matters for this product.** When that happens, everyone who taps the link lands on one guest's invitation and every RSVP is written to that guest. One guest row collects everybody's answers, each overwriting the last, eight guests look like they never replied, the headcount is wrong in both directions, and nothing in the product signals that anything went wrong. D6 exists to make RSVPs attributable; this defeats it silently, which is worse than the single shared link it replaced, because at least that link failed honestly.

**Where.** §3.3 (per-guest message, generic link), §3.4 (guest page), screen 5.

**Smallest product answer, inside scope.** Two lines and no new screen. The personal page opens with "Ramesh's invitation" and one "is this you?" confirmation before the form accepts an RSVP, so a stranger sees the mismatch and stops. The share template carries one sentence: personal messages one to one, the group link for groups. That turns a silent corruption into a visible one, and it costs the guest one tap.

### N2. The names-only picker has no way out for a guest who is not on the list

**v1-acceptable, fix now.**

**What is missing.** B4's whole rationale was that the forwarded card reaches "someone the host forgot". §3.3 answers that forward with a generic link whose picker lists the guest names and hands out the personal link for the name chosen. A forgotten guest is by definition not on that list, so the page dead-ends exactly where the forward chain was supposed to deliver a new guest, and the host never learns that person tried.

**Why it matters for this product.** This is the case the QR footer was added for. Without an exit, the forward still produces no RSVP, which is the original B4 failure moved one step later.

**Where.** §3.3 (generic link), §3.4 (host contact link), screen 6.

**Smallest product answer.** One line under the list, "not on the list? message <host>", using the tap-to-call or WhatsApp link §3.4 already puts on the guest page, and the host adds them from the Guests tab. No new screen, no guest account, no automated message: the guest starts the conversation.

### N3. "Maybe" is a reply, so the chase filter drops it while the headcount needs it

**v1-acceptable, fix now.**

**What is missing.** Three RSVP answers (going, can't come, maybe) on §3.4, three guest states (not opened, opened with no reply, replied) on §3.3, and a headcount of confirmed adults, confirmed children and unconfirmed on §3.6. A maybe guest is replied, so the not-replied filter hides them, and unconfirmed, so they still sit in the number the host is trying to close, with no band or filter of their own. Revision 1 asked for exactly this and it did not land in the adoption.

**Why it matters for this product.** The maybes are the guests most likely to move with one message, and the chase loop is built to skip them. The host closes the count by scrolling the list and remembering who was a maybe, which is the manual work the product exists to remove, and the one number that has to be right on the day is the one being assembled by memory.

**Where.** §3.3 (states, filter), §3.4 (answers), §3.6 (headcount), screen 4.

**Smallest product answer.** A fourth band on the guest list, "maybe, unconfirmed", and one filter value that returns not-replied plus maybe for the chase. Two lines of spec, one column, no new screen.

### N4. With several functions, "the event date" no longer says which date

**v1-acceptable, fix now.**

**What is missing.** D7 replaced the single date with a headline date plus an ordered functions list (§3.1). Two other places still say "the event date" in the singular. The guest page shows a countdown (§3.4), and invitation links stop resolving "a few days after the event date" (§3.4). For a three-day wedding, or an anniversary with a pooja the evening before, neither sentence says which date it means.

**Why it matters for this product.** If the countdown targets the headline date, a guest who is coming only to the sangeet is shown a countdown to the wedding, and the page's most prominent number is the one they will misread. If the expiry counts from the first function, links die while guests are still replying to the last one, and the host loses the late replies that §3.4 promises to keep recording. Both are silent, and both land in the wedding scenario the flow names as an anchor.

**Where.** §3.1 (functions), §3.4 (countdown, link expiry), screen 3, screen 6.

**Smallest product answer.** Two sentences: the countdown targets the next function that has not passed, and link expiry counts from the last function's date. No new field, no new screen.

## v2, deliberately

- Guest accounts, cross-event history, a guest's own list of invitations.
- Automated reminders by WhatsApp, SMS or email at scale. This is what v1 buys its way out of, and it is the first real cost line. D9's rejection is the same decision applied to the host's side.
- Arrival check-in at the venue, seating plans, table assignment.
- A second function with its own guest list and budget, as opposed to D7's functions inside one event.
- Gifts and registry tracking, thank-you lists, a post-event photo album, which is the social app's half.
- Importing a guest list from the phone's contacts.
- Live multi-user editing with presence.
- Per-guest card wording ("Mr and Mrs Sharma and family"), which one card per event cannot carry.

## What I left out on purpose

Public events, discovery, follows, feeds, photo posting and likes (§1 Out, §6). Vendor marketplace and booking (§1 Out; D5 keeps vendors as checklist items). Payments (§1 Out, §3.5). Business accounts (§1 Out, D4). Native mobile apps (§6). These are decided, not missing, and re-litigating them would produce the wishlist this document is not meant to be.

## What still needs a decision

Revision 1 asked for three. All three are answered: D7 for B5, D6 for B1 and B4, D9 rejected for A8. What is left is much smaller.

1. **A2, the one policy call.** Does the generic picker list the guest names, or ask the visitor to type the name they were invited under and confirm a match? The flow currently says both "no guest data, ever" and "names only", and this is the only place v1 publishes a guest list to whoever holds a link. The Owner's call, one line in §3.3 and §3.4 either way.
2. **N1, the guardrail.** No scope change and no Owner gate: the "is this you?" line and the one-line share guidance fit inside D6. Worth a look because it is the one new failure that produces a wrong number with no signal, and because it is the cheapest item in this revision to close.

Everything else here is a field, a filter or a sentence inside decisions the Owner has already approved: B1's sent tick, B2's batch reminder, A1's guest-list attribution, A7's plate count, N2's escape line, N3's maybe band, N4's two dates. Those are the Tech Lead's to write into the flow, and none of them reopens a decision.
