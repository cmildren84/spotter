# Clients — the record library

One folder per Client, slug-named: first name + last initial, lowercase and hyphenated (`sarah-k`). Demo Clients carry a `demo-` prefix (`demo-sarah-k`). Client folders are deliberately not number-prefixed — Clients churn and carry no curated order. A Client folder is born in the Onboard ritual ([`workflows/onboard-client.md`](../workflows/onboard-client.md)) — no other ritual creates one.

A Client's folder is that Client's record — the system of record every Workflow reads and writes. Current truth and accumulating history live in distinct files: daily rituals read a handful of short current-truth files and never page through years of entries, so the system stays fast at 50+ Clients.

## The record, file by file

Every Client folder follows this shape. Files marked *optional* exist only once the Coach has something to put in them. `program.md` arrives with the Client's first approved Program, in the Program design ritual — a newly onboarded Client lacks it, and that absence is a gap the Briefing flags, not an option.

| File | Holds | Kind |
| --- | --- | --- |
| `CONTEXT.md` | Identity & personal context — the memory that powers Briefing hooks and ask-abouts | Current truth |
| `program.md` | The Program: Phases, Progression Rules, current state | Current truth |
| `homework.md` | Homework: what's assigned now and its completion status | Current truth |
| `nutrition.md` *(optional)* | The Coach's chosen nutrition approach, targets, and adherence | Current truth |
| `metrics.md` | Metrics: dated tables of measurements (lifts, bodyweight, body composition) | History — appends |
| `journal.md` | The Session journal: one dated entry per logged Session, newest first | History — appends |
| `scans/` *(optional)* | Scan archive: original files as received, date-prefixed | History — archive |

### `CONTEXT.md` — identity & personal context

Who this Client is, at a glance: a one-line memory hook, goals, training background and coaching-relevant limitations, availability, current watch items, and personal color (family, life events) with dated ask-abouts. This file is what makes a Client feel remembered — the Log ritual keeps it current from the Coach's Dumps. Data-minimal: coaching context only, never contact, billing, or medical records.

### `program.md` — the Program

The Client's training plan: its Phases, the Coach's Progression Rules, and current state (active Phase, next-Session working weights). Each Phase is headed with its date span and a status — `complete`, `current`, or `upcoming`; an active Program has exactly one current Phase — with successes and setbacks noted per Phase. Design and state are separate sections with separate mutation rules — see below. A Program is born and changed in the Program design ritual ([`workflows/program-design.md`](../workflows/program-design.md)); a Log moves only the current state, and only by Progression Rule arithmetic.

### `homework.md` — Homework

What the Coach currently has the Client doing between Sessions, with per-week completion status, plus a short list of retired Homework and how each item ended. The Coach assigns and retires Homework; the Assistant records both and keeps status current. Status tables cover a recent window — roughly the active Phase — and older rows trim away as new ones land, since the journal keeps the day-by-day story. The *why* behind a good or bad week belongs in the journal too.

### `nutrition.md` — nutrition *(optional per Client)*

The Coach's chosen approach, current targets, and dated adherence notes. Optional by design: a Client without this file simply has no nutrition tracking, and no ritual should nag about its absence. Adherence rows cover the same recent window as Homework status — older rows trim away as new ones land.

### `metrics.md` — Metrics

Dated markdown tables, one per measurement family (working weights, bodyweight, body composition…). The tabular data is the canonical record; Progression Charts are disposable views generated from it on demand, never stored as truth. Numbers arriving in Dumps or extracted from Scans append here.

### `journal.md` — the Session journal

One dated entry per logged Session, **newest first**, headed `## YYYY-MM-DD — <focus>`. An entry records what the Coach reported: what happened, Homework check, personal notes. At the first entry of a new year, the previous year's entries move to `journal-<YYYY>.md` in the same folder, keeping the live file short.

### `scans/` — Scan archive

Original Scan files (any vendor, PDF or photo) named `YYYY-MM-DD-<source>.<ext>`, e.g. `2026-07-01-evolt.pdf`: the date is the Scan's own, as the report states it; `<source>` is the vendor, lowercased, read from the report or the Coach's words (`scan` when neither names one); the extension stays as the file arrived. Originals are never modified; key numbers are extracted into `metrics.md` when a Scan is filed.

## Who may write what

The Coach is the sole authority over coaching decisions; the Assistant maintains the record. Concretely:

- **The Assistant writes without asking**: journal entries, Metrics rows, Homework completion status, identity/personal-context updates, nutrition adherence notes, a Scan's filing (the archived original and its extracted Metrics row) — all routed from the Coach's own Dumps. Recording what the Coach said is never a coaching decision. That covers new and retired Homework too: assigning it is the Coach's call, stated in a Dump or outright; the Assistant records it, never invents it.
- **Coach approval required before any edit**: Program design — Phases, exercise selection, targets, and the Progression Rules themselves — and the nutrition approach and its targets. The Assistant drafts; the Coach approves; only then does the file change.
- **The one mechanical exception**: the Assistant applies Coach-stated Progression Rules to the Program's current state on its own — arithmetic only (e.g. completed 3×5 at 135 with a "+5 lb" rule → next-Session target 140). Anything a rule doesn't literally cover goes to the Coach as a draft.
- **History is append-only**: journal entries and Metrics rows are never rewritten after the fact; a correction happens only when the Coach states one.

## Extra files

A Client folder may hold extra files beyond this contract — payments, progress photos, intake documents, whatever the Coach's practice needs. Read them if relevant to the ask. Create a new record type only when the Coach asks for one; never invent files speculatively.

## Rules

- Data-minimal by default: a Client record holds coaching context only — never contact, billing, or medical data. Clients are identified by first name + last initial, nothing more.
- Real Client folders never leave this machine: everything under `clients/` except `demo-*` folders and this file is gitignored (ADR-0002).
