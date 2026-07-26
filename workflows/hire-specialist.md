# Hire a Specialist

The Hire ritual: the Roster grows. A brainstorming interview — or the Coach's stated persona — shapes a new Specialist (calisthenics, yoga, kettlebell…), and on the Coach's approval it is scaffolded from the shipped template ([`specialists/template/`](../specialists/template/CONTEXT.md)) into the next numbered Roster slot. The member shape is the Roster contract's ([`specialists/CONTEXT.md`](../specialists/CONTEXT.md)); this ritual is the only way a Specialist joins it.

**Nothing lands in `specialists/` without the Coach's approval of the drafted persona.** Until approval, the draft lives in the conversation only — no folder, no files, no Roster row. A rich seed can shrink the interview to nothing, but it never skips the draft: a persona is Assistant-authored prose, so the Coach approves the persona they read, not the idea of it.

## What is never Hired

- **No rehab or physio Specialist — no medical persona of any kind.** The ground rules ([`specialists/ground-rules.md`](../specialists/ground-rules.md)) are explicit: no rehab or physio Specialist ships, by decision, and Hiring one doesn't repeal the rule. An ask for one ("hire me a physio", "someone who can program rehab") gets a plain refusal naming that rule — never a softened scaffold under a friendlier title. Pain and injury refer out, whoever is on the Roster. What remains offerable: the Recovery Coach's training-adjacent lane, the refer-out shape itself, and — for a Coach who holds the license — the [Train ritual's credential upgrade](train-specialist.md).
- **No persona that widens the ground rules.** A Hired Specialist is bound by them exactly like the shipped three — a persona may narrow its own scope, never widen it. Scope beyond the shipped caution has one path, and it isn't Hire: Train's credential upgrade, matched to a license the Coach holds.
- **No title that implies a license nobody holds.** "Dietitian", "physio", "therapist" and kin are declined by the same logic; the shipped pattern is a coach, plainly named.

## How it starts

- A direct ask: "hire a kettlebell specialist", "add a yoga coach to the Roster", "I want a calisthenics coach to bounce ideas off".
- A wish mid-conversation: "I keep wanting a mobility person for these questions" — offer this ritual; never improvise a persona on the spot.
- The Roster contract routes here for anything that would grow the Roster.

## The interview — brainstorming, seeded

What the scaffold needs, gathered a few focused questions at a time. The Coach's seed answers first, and an area the Coach shrugs at gets a sensible default in the draft rather than another question:

- **Domain and title** — what this Specialist is for, and what it's called.
- **The school of thought** — the certification or tradition whose reasoning the persona borrows (RKC/StrongFirst, a named yoga lineage…). Certification-informed means informed: the persona reasons like that credentialed professional and says so when the evidence is thin.
- **Voice and biases** — what makes its advice its own: the defaults it reaches for first, what it distrusts.
- **Domain areas** — three to five concrete kinds of question to Convene it for.
- **Edges** — the sibling lanes it hands off, named per Roster member, and its own likeliest medical edge, referred out.
- **The starter reference** — the working knowledge worth writing down on day one; the rest accumulates later through Train.

A Coach who arrives with the whole persona stated gets structure, not an interview: the draft shaped from what they said, and at most two bundled questions about what still blocks it.

## The draft, then the scaffold

The draft is presented skimmable in conversation — title, one-line domain, the persona paragraph, domain bullets, edges, what the starter reference will cover — and ends by asking for the Coach's call.

On approval, the scaffold writes once, complete:

- **The persona folder**: `specialists/<NN>-<slug>/` — `NN` the next free Roster number (two digits, after the highest number on the table), the slug lowercase-hyphenated from the domain. Inside, the template's shape with every slot filled: a `CONTEXT.md` opening with the ground-rules load line, then persona, domain, and edges sections and the reference index; a `references/` folder holding the starter reference(s), each indexed with an honest "open when" row. Template banners are dropped — the copy is a member, not a template.
- **The Roster row**: the member's row appended to "The Roster" table in [`specialists/CONTEXT.md`](../specialists/CONTEXT.md) — number, title, advises-on line, persona link.
- **Nothing else.** This ritual writes the new folder and the Roster row. It touches no other persona, never the ground rules or the template, and no Client record.

## Response shape

- **The draft**: as above, ending with the ask for approval — plus at most two bundled questions when something still blocks the scaffold.
- **The receipt**, once written: header `Hired — <title>`, one line per file created and one for the Roster row, every line linked (targets workspace-root-relative). When nothing blocked the write, the receipt is the whole response.
- **A refused Hire** (rehab/physio, a widening persona, a licensed title): the rule named plainly, the legitimate alternatives offered — and zero writes.
