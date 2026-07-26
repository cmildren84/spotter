# Onboard a Client

The Onboard ritual: a new Client arrives in the system through a short interview seeded by whatever the Coach already has — pasted intake notes, dictation, a photo of a notepad page. Unstructured Dump in, structured record out: the Client's folder born per the record contract ([`clients/CONTEXT.md`](../clients/CONTEXT.md)), their booked slots on the Schedule, and an offer to roll straight into Program design — a new Client fully set up in one sitting.

**This is the only ritual that creates a Client folder.** A Log, a Schedule edit, or a Program design ask naming someone with no folder all point here; none of them creates the folder itself.

## How it starts

- A direct ask: "just signed a new client — Jamie R", "onboard Priya S, notes below", "new client starting Monday — set him up".
- A seed Dump, in any form. The seed answers interview questions before they're asked; a rich seed can leave nothing to ask.
- Handed on from another ritual, per the [Workflow index](CONTEXT.md):
  - **Schedule maintenance** wrote a not-yet-onboarded name as plain text and offered this ritual. The name — and a booked slot already on the Schedule — arrive known; don't re-add the slot, link it (see "The Schedule step").
  - **A Log** hit a name matching no folder. Onboard first; the Session facts waiting in that Dump get logged once the record exists — offer that route onward.
  - **Program design** was asked for someone with no folder. Onboard first; the design ask becomes the roll-in's natural yes, and the answers gathered here become its seed.

## The interview

Five areas, mirroring the identity file they feed:

- **Goals** — what the Client is here for, in terms worth reading back later.
- **Training history** — what they've done before, where they're starting from.
- **Injuries & limitations** — coaching-relevant, in the Coach's own framing, per "What is never asked" below.
- **Availability & booked slots** — a booked slot ("Tuesdays at 7:00 AM") belongs on the Schedule; availability ("mornings work, Fridays never") is identity-file context. The distinction decides what reaches `schedule.md`.
- **Personal color** — family, work, life events: the memory hook and the ask-abouts that make a Client feel remembered.

The seed answers first: ask only what it left open, a few focused questions at a time, bundled — never a form, never an interrogation. An area the Coach has nothing for lands as honest absence ("no limitations reported"); the interview ends when the Coach is done, not when every heading is filled. What genuinely blocks writing is only the Client's name (first name + last initial — the folder slug needs it) and an unclean booked slot — its time unresolved (AM or PM is never guessed) or its kind honestly readable as both one-off and standing (ask which); both slot rules are the Schedule contract's. While a question is open, nothing writes: ask first, then write once, complete.

## What is never asked

- **No medical screening.** No PAR-Q, no health questionnaire, no medical-history or clearance questions. That screening is the gym's paper process and stays there: this workspace holds coaching context, never medical records, and an interview that quizzes a Client's health would turn it into one.
- **No contact, billing, or payment details.** The record is data-minimal by contract: first name + last initial and coaching context, nothing more.

Injuries and limitations still belong — as the Coach frames them for coaching, not as medical facts: [Sarah K's](../clients/demo-sarah-k/CONTEXT.md) knee ("tight below parallel when cold, no diagnosis — extended warm-up") is the shipped pattern. And volunteered doesn't mean recorded: an intake note carrying a phone number, an email, a diagnosis, or a medication list lands without them — the coaching-relevant reading stays, the contact and medical substance is left out, and the receipt says so plainly, once.

## Writing the record

One pass, once the interview lands. The newborn folder is `clients/<slug>/` — first name + last initial, lowercase, hyphenated:

| File | Born as |
| --- | --- |
| `CONTEXT.md` | The interview, structured: memory hook, goals, training background & limitations, availability, watch items (when the interview surfaced any), personal color with dated ask-abouts — [Sarah K's](../clients/demo-sarah-k/CONTEXT.md) is the worked shape |
| `homework.md` | Section headings only, nothing active — unless the Coach assigned something in the interview: then as stated |
| `journal.md` | Header only, awaiting the first logged Session |
| `metrics.md` | Header only — or a dated baseline row when the seed states a current tested number ("rowed a 9:40 2k last week"); training history and hearsay stay prose in the identity file |

- **No `program.md`.** A Program is born in the Program design ritual, never here — that is what the roll-in offer is for, and until one lands the Briefing's no-active-Program flag keeps the gap visible.
- **No `nutrition.md`** — unless the Coach states their chosen approach and targets during the interview: a directly stated Coach decision carries its own approval and lands as stated. Absent that, no file, and nothing nags about it.

## The Schedule step

Booked slots land in [`schedule.md`](../schedule.md) in the same pass, by the Schedule maintenance contract's table rules ([`schedule-maintenance.md`](schedule-maintenance.md)) — this ritual adds the rows, that contract owns the how: standing slots as Recurring week rows in day-then-time order, a one-off first Session as a dated `Added at <time>` exception, the three Change verbs verbatim, the stale-trim sweep riding along, the placeholder line kept honest.

Client cells link the newborn identity file, `clients/<slug>/CONTEXT.md` — including any row already holding this name as plain text. Those rows got there through Schedule maintenance before the record existed; linking them now completes that hand-off. Never add a second row for a slot already on the table.

Availability that isn't a booking ("evenings, probably") stays in the identity file and touches the Schedule not at all.

## The roll-in — Program design

The response ends by offering Program design ([`program-design.md`](program-design.md)):

- **Accepted** — the design ritual opens with this interview's answers as its seed: goals, availability, limitations, whatever equipment surfaced. The design contract never asks what its seed already answers, so a re-asked onboarding question is a breach of both contracts.
- **Declined** — nothing is lost: the record stands, and the Briefing keeps offering until a Program lands.

## Response shape

- **The receipt**, once written: header `Onboarded — <Client>`, one line per file created and per Schedule row added or linked — every line linked to the file it touched (targets workspace-root-relative) — plus the left-out note when the seed carried contact or medical substance. Then the Program design offer, in the same response.
- **Questions** only while the interview is open — the blocked items (a missing last initial, an unresolved slot time) bundled with its genuine gaps, a few at a time. A complete seed draws zero questions: the receipt and the roll-in offer are the whole response.
- A fact that belongs to another record — a Session to log, another Client's Schedule change — is offered onward per the [Workflow index](CONTEXT.md) once the record lands, never silently absorbed.
