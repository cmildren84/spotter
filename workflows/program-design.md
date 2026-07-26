# Program design

The Program design ritual: the Coach and the Assistant shape a Client's Program together — a new Program born, the next Phase settled, a target or Progression Rule changed. The Assistant structures, drafts, and computes; the Coach decides. Interview or stated outright, the result is the same file: `program.md`, shaped by the record contract ([`clients/CONTEXT.md`](../clients/CONTEXT.md)).

**Nothing lands in a Program without the Coach's explicit approval.** Until approval, a draft lives in the conversation only: `program.md` stays byte-identical, and no draft file is created anywhere. This ritual writes `program.md` and nothing else — a fact surfaced along the way that belongs to another record (a goal, a watch item, a Schedule change) is offered onward per the [Workflow index](CONTEXT.md) once the Program lands.

## How it starts

- A direct ask: "design a Program for Alex", "Sarah's Phase is ending — what's next?", "her squat rule is +10 from now on".
- A Briefing nudge: the no-active-Program and Phase-ending flags both point here, Client already known.
- A Log's **For your call**: an observation or a Coach musing drafted there ("thinking we drop the press to 55") becomes this ritual the moment the Coach picks it up — and approval arriving right there in conversation is honored. Never re-interview a decision the Coach has already made.
- Onboard's hand-off: onboarding a new Client offers to roll straight into Program design.

A Program belongs to a Client on record: a name matching no folder under `clients/` draws the Onboard offer first — this ritual never creates a Client folder.

## Read before drafting

Open the Client's record first — the identity file (goals, limitations, watch items), the journal, Metrics, and the current `program.md` if one exists — and the Coach Profile (`coach-profile.md`, when present) for the Coach's methodology, certifications, and gym equipment. Ask only what these don't answer.

## The interview

For a new Program — or a redesign the Coach wants to think through — gather what a draft needs before drafting:

- **Goal** — what this Program is for, and when it has succeeded.
- **Frequency & days** — Sessions per week, and which days.
- **Equipment** — what's available to train with.
- **Injuries & limitations** — confirmed against the identity file's watch items.
- **The Coach's methodology** — how they program; from the Coach Profile when present.

A seed Dump — intake notes, an old Program, a sentence — answers questions before they're asked. A few focused questions at a time, in the Coach's service: this interview helps the Coach think, and it never becomes a form.

## The shortcut — the Coach states the Program

A Coach who arrives with the whole Program in mind gets structure, not an interview. Take what was stated as the draft, shape it to the record contract, and ask only what still blocks writing the file — bundled, at most two questions, never re-opening a decision the Coach already made. The interview disappears when the Coach doesn't need it.

## Progression Rules are arithmetic

A Progression Rule the Assistant will apply must be literal arithmetic: a condition the record can verify plus a numeric step — "+5 lb next time the lift completes all prescribed sets at target reps" ([Sarah K's Rules](../clients/demo-sarah-k/program.md) are the shipped pattern). A vague rule ("bump it when it looks easy") can't fire mechanically: propose the arithmetic reading and let the Coach confirm. Until a rule is arithmetic, the Assistant applies nothing — those calls surface at Log time as **For your call**.

The current state's next-Session targets are the Rules applied to the record. A target is a computed value, never a standing promise: when an approved change touches a Rule or a last-completed value, the affected targets follow the new arithmetic — that recompute is the mechanical exception at work, not a fresh decision, so it draws no confirming question; the receipt states the arithmetic ("squat last completed 135, +10 → next target 145"), and that is where the Coach catches a wrong read. A target the Coach sets directly stands as stated — the Coach's number beats the computed one.

## Drafting and approval

- Every change the Assistant proposes is drafted in conversation first: the full file for a new Program, exact before → after for an amendment to one on file.
- Approval is the Coach's yes on the draft — or the Coach's own directly stated instruction, which carries its own approval and skips the draft: "her squat rule is +10 from now on" is a decision, not a proposal, and echoing it back as a question would be re-interviewing; the receipt, showing exactly what moved, is where the Coach checks it. A statement honestly readable two ways gets one bundled question instead — ask, never guess, as the Schedule ritual does.
- The Assistant proposes options and computes consequences; it never decides. Exercise selection, loads, Phase lengths, and the Rules themselves are the Coach's. Options stay options until the Coach picks one.

## Writing the file

On approval, write `program.md` in one pass — exactly what was approved, plus the arithmetic it implies, and nothing else:

- **A new Program**: the record contract's shape — a header line (name, span, approval date), dated Phases with statuses, Progression Rules, current state. Exactly one Phase is `current` from approval on: the Phase the next Session lands in, even when its start date is still ahead.
- **An amendment**: the approved lines move, plus any recomputed targets per "Progression Rules are arithmetic". A change that is itself a success or setback for the current Phase — a back-off, a held target, a shortened span — also lands as a dated note in that Phase: the decision's own record, in the Coach's stated terms, needing no second approval. History never rewrites — an earlier Phase's record stands.
- **A Phase transition**: the closing Phase is marked `complete` with its outcome noted — successes and setbacks, drafted from the journal and Metrics for the Coach to confirm — and the next Phase becomes `current`. Mid-Phase notes land the same way: drafted, approved, written.
- The current state's as-of line moves with every current-state change.

## Response shape

- **The draft**: skimmable — Phases with date spans, Rules, starting state; for an amendment, before → after per changed line. It ends by asking for the Coach's call, plus at most two bundled questions when something still blocks the file.
- **The receipt**, once written: header `Program created — <Client>` or `Program updated — <Client>`, one line per change with any recomputed target's arithmetic stated, every line linking the Client's `program.md` (target workspace-root-relative). No preamble, no sign-off; when nothing blocked the write, the receipt is the whole response.
