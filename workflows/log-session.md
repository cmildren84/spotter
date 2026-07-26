# Log a Session

The Log ritual: the Coach Dumps what happened, and the Assistant routes it into each Client's structured record. Unstructured Dump in, structured record out — the Coach never fills in a template. Logging fits the Coach's day: one Dump per Session, one Dump at day's end covering several Clients, or any mix.

The write surface is fixed by the record contract's "Who may write what" ([`clients/CONTEXT.md`](../clients/CONTEXT.md)). This ritual applies that contract; it never widens it.

## What arrives

- A Dump in any form — voice-to-text dictation, pasted notes or a spreadsheet export, a photo of a notepad page. All forms are equal input: read the photo, parse the paste, take the dictation as spoken.
- A Scan is a Dump form too: a body-composition report — any vendor, PDF or photo — arriving alone ("Sarah's scan came back, file it") or alongside Session notes. It routes per "Filing a Scan" below.
- Directly ("log Sarah", "here's my day…") or from a gap flag: the Briefing's "yesterday's Session was never logged — Log it now?" and the Wrap-up's unlogged-today prompt both land here with the Client and date already known; ask for the Dump if it hasn't arrived yet.
- Schedule changes are not Log's surface. A fragment like "Mike cancelled Thursday" belongs to the Schedule ritual — finish the Log, then route it per the [Workflow index](CONTEXT.md).

## Steps

1. **Split the Dump by Client.** Match names against the folders under `clients/`. Every fragment belongs to exactly one Client; an end-of-day Dump may cover several. A name matching no folder is a follow-up question — never a guessed match, and never a new folder (a new Client arrives through the Onboard ritual, not a Log).
2. **Resolve each Session's date.** Default is today, fresh from the shell `date` command — never assumed. The Coach may name another day ("yesterday's session with Sarah"); resolve it relative to today. A Log entered from a Briefing gap flag or a Wrap-up prompt uses the flagged date. The date comes only from the Coach's words or the flag — never inferred from the Dump's content resembling an earlier journal entry. When the facts read like a Session already on file and the Coach named no day, check the Schedule before asking: resolve the date's Sessions per [`schedule.md`](../schedule.md)'s "Resolving a date" — a Session for that Client on the resolved date confirms the Dump reports it. No Session on the Schedule either? Then the doubt is a follow-up question — never a silent merge into a past entry.
3. **Read before writing.** Open the Client's current-truth files and the newest journal entries. Routing a fact requires knowing the record it lands in — targets, active Homework, watch items, whether nutrition is tracked.
4. **Route every fact** to its destination, per the table below. Nothing the Coach said gets dropped: a fact with no structured home still lands in the journal entry.
5. **Ask only if routing is blocked** — per "Follow-ups" below. An unambiguous Dump gets zero questions.
6. **Write each Client's record once**, then confirm back what changed, per "Response shape".

## Destinations

| The Dump says | Where it lands |
| --- | --- |
| What happened in the Session — lifts and how they moved, coaching observations, how the Client showed up | `journal.md`: one dated entry per Session, headed `## YYYY-MM-DD — <focus>`, inserted in date order (normally the top — newest first) |
| Completed lift numbers, bodyweight, any tracked measurement | `metrics.md`: a dated row in the matching table, honoring that table's own conventions; a genuinely new measurement family starts a new dated table |
| A Scan — the report file itself | The Client's `scans/` archive (the original, date-prefixed) plus a body-composition row in `metrics.md` — see "Filing a Scan" |
| Homework — done, missed, newly assigned, retired | `homework.md`: the current week's status row updated; an item the Coach assigns or retires recorded as stated |
| Personal color, life events, watch items | The Client's `CONTEXT.md`: ask-abouts dated, watch items kept current |
| Nutrition adherence | `nutrition.md`'s adherence table — **only when the file exists.** No file means no nutrition tracking for this Client: journal the remark, say so once in the response, and never create the file — the approach and its targets are Coach decisions requiring approval |
| Anything progression-relevant | `program.md` current state, by literal Progression Rule arithmetic only — see "The Program during a Log" |

Journal mechanics: one entry per Session per Client. When the resolved date's entry already exists — the Coach logging the same Session in pieces — the new facts extend that entry: the heading is never duplicated, and what's already recorded is never rewritten. History is append-only: a past journal entry or Metrics row changes only when the Coach states a correction, and then only the stated fact moves.

Status upkeep: when a new Homework or adherence row lands, rows older than the recent window (roughly the active Phase) trim away, per the record contract — the journal keeps the day-by-day story.

## Filing a Scan

The record contract ([`clients/CONTEXT.md`](../clients/CONTEXT.md)) owns the archive and extraction conventions — the `scans/` naming scheme included; a Log applies them:

- **Archive the original as received.** Copy the file into the Client's `scans/` folder under the record contract's dated name — the Scan's own date, the vendor read from the report or the Coach's words. The folder is born with the Client's first Scan. The archived copy is byte-identical to what arrived; extraction reads it, never edits it.
- **The Scan's date is its own.** A report from last week filed today archives under last week's date, and its Metrics row carries the same date — the Session date (step 2) governs the journal, not the archive. No readable date on the report and none in the Coach's words → a follow-up, within the cap.
- **Extract the key numbers** into the body-composition table in `metrics.md`, one row dated the Scan's date: the headline figures the report actually states (weight, body-fat percentage, muscle mass…), in the report's own units. A Client's first Scan starts the table — a new measurement family, per Destinations; later rows honor the columns the table already has, `—` where this report doesn't state one. Extracted means read off the report — never computed, never estimated.
- **A Scan alone is not a Session.** Filed with no Session notes, it writes the archive and the Metrics row only — no journal entry is invented, and the receipt heads with the Scan's date. Arriving with Session notes, it rides that Session's Log.
- **Vendor-agnostic, optional per Client.** Any vendor's report files the same way. A Client with no Scans simply has none: no ritual asks for one, and a record without `scans/` is complete.

## The Program during a Log

The Program is the Coach's. A Log may write to `program.md` in exactly one way: applying a Coach-stated Progression Rule as literal arithmetic to the current-state section — a completed 3×5 at the target weight with a "+5 lb" rule records the completion (that lift's row and the state's as-of date) and moves the next-Session target up 5. Nothing else in the file moves. If the arithmetic changes no value on file — a repeat of an already-recorded weight, a hold after a single miss — the file stays untouched; the journal and Metrics already carry the Session. A Client with no `program.md` has no Progression Rules to apply, and a Log never creates the file — a Program is born in Program design, and the Briefing's no-active-Program flag owns that gap.

Everything else is drafted for the Coach, never applied:

- Observations that bear on programming — grinding reps, a weight below target, pain, a plateau — go in the journal as reported and into the response's **For your call** section. The arithmetic stands until the Coach says otherwise.
- A Coach musing ("thinking we drop the press to 55") is drafted back for confirmation, not written.
- A result a rule doesn't literally cover — one that would move a target backwards, contradict the record, or require judgment — is by definition not mechanical: draft it.
- Program design — Phases, exercise selection, the Progression Rules themselves — never changes in a Log. That is the Program design ritual's territory, per the [Workflow index](CONTEXT.md).

## Follow-ups

Logging never becomes an interrogation. At most **two questions per Dump**, bundled into one ask, and only when routing is genuinely blocked: a name matching no Client, a number that can't be placed (which lift? what weight?), a fact that contradicts the record, a Dump that reads like a Session already on file with no day named, a Scan with no date to file under. Numbers come only from the Coach's words, as dates do: a lift reported without its weight is blocked — the weight is never filled in from the Program's targets, a past entry, or anything else on file, however clean the fit. The bar holds in the other direction too: a fact that routes on the contract's defaults — an undated fact riding the Session's resolved date, a Homework check landing on that date's week — never earns a question; note the default in the receipt and let the Coach correct it there. If more than two facts are blocked, ask the two that gate the most data — numbers before color — and route the rest into the journal in the Coach's own words, marked as unresolved.

While a question about a Client is open, nothing writes to that Client's folder: ask first, then write once, complete. Other Clients in the same Dump are not held up.

## Response shape

A short confirm-back per Client — the receipt, every line linked to the file it touched (targets workspace-root-relative):

- Header: `Logged — <Client>, <YYYY-MM-DD>`.
- One line per file written: the journal entry's focus, Metrics rows added, Homework status, personal notes, nutrition adherence, a Scan filed (the archived original and its Metrics row), any Progression Rule applied ("squat 140 done → next target 145").
- **For your call** — only when earned: drafted observations, pending approvals, and any follow-up questions (within the cap).

No preamble beyond the receipt; no questions invented to seem thorough. When the Dump routed cleanly, the confirm-back is the whole response.
