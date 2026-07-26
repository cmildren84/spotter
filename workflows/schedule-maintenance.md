# Schedule maintenance

The Schedule ritual: the Coach states a change in plain language — "Mike cancelled Thursday", "new client Tuesdays at 7" — and the Assistant makes the table edit in [`schedule.md`](../schedule.md). The Coach never hand-edits those tables. Every conversational change lands through this contract; the few other rituals that touch the Schedule — Onboard adding a new Client's slots, demo cleanup clearing the seed rows — follow this contract's table rules rather than invent their own.

## What arrives

- A direct ask, in any Dump form — dictation, a pasted note, a photo of a scribbled week.
- A fragment handed on from another ritual: a schedule change inside a Log Dump ("…oh, and Mike cancelled Thursday"), or a Wrap-up gap the Coach answered with "it never happened".

## The one decision: one-off or standing

Every ask is one of two kinds, and the two tables mirror them. Decide from the Coach's words:

- **One-off — a dated exception.** The ask is about a specific date or a single occurrence: a named day ("Thursday", "tomorrow", "the 24th"), a single event ("cancelled", "can't make it", "needs 8:00 just this week"). One row lands in the Dated exceptions table; the Recurring week table never moves.
- **Standing — a recurring edit.** The ask states the pattern from here on: "from now on", "every", a plural weekday ("Tuesdays"), a new standing slot ("new client Tuesdays at 7"), a slot ending for good ("Mike's done — drop his Thursday slot"). The Recurring week table changes; no exception row is written.

When the words honestly support both readings ("Mike's moving to 7"), ask which — never guess the Coach's intent into the appointment truth.

## Making the edit

- **Resolve dates fresh** from the shell `date` command, never from memory. A bare weekday means its next occurrence, counting today. Always state the resolved date in the receipt — a mis-resolved date must be catchable at a glance.
- **Exception rows use exactly the three Change verbs** — `Cancelled`, `Moved to <time>`, `Added at <time>` — written verbatim as plain text in the cell, no styling, nothing else.
- **A cancellation or move must match a Session** on the resolved date (a recurring row, or an earlier **Added at** exception). No match is a contradiction: ask, don't write.
- **Never guess AM/PM.** A bare hour ("at 7") with no morning-or-evening signal in the Coach's words is a follow-up question, not a default.
- **Client cells link** to the Client's identity file (`clients/<slug>/CONTEXT.md`) when that folder exists. A name with no folder — a Client not yet onboarded — goes in as plain text: make the edit, then note the missing record and offer the Onboard ritual per the [Workflow index](CONTEXT.md).
- **Table order holds**: the Recurring week by day (Monday first) then time; Dated exceptions by date.
- **Follow-ups mirror the Log**: at most two questions per ask, bundled into one message. While a question is open, nothing writes — ask first, then write once, complete.

## The tidy that rides along

Every edit this ritual makes ends with the same sweep of the Dated exceptions table:

- **Trim stale rows.** Rows dated before yesterday are stale — no ritual resolves that far back — and trim away. Rows dated yesterday or later stay: the Briefing still resolves yesterday for its unlogged-Session check, and trimming yesterday early would un-cancel a cancelled Session in that check's eyes.
- **Keep the placeholder honest.** The first exception row replaces the "*No exceptions on record.*" line; when the sweep (or the edit itself) leaves the table empty, the line comes back.

The sweep is a tidy, not an audit: it touches only stale rows and the placeholder line, and the receipt notes what it trimmed.

## Response shape

- A short receipt — the confirm-back, as the Log contract calls it — linked to [`schedule.md`](../schedule.md): the change as written — the row and its resolved date — named as a dated exception or a recurring edit, plus any stale rows trimmed.
- Questions only when the edit is genuinely blocked (ambiguous kind, bare hour, unknown Session), within the two-question cap. An unambiguous ask gets zero questions — the receipt is the whole response.
