# Morning Briefing

The read-only morning summary of today's Schedule. The Coach asks "what's on the agenda today?" and gets the resolved date, one skimmable block per scheduled Client, and the gaps that need attention — every line linked to the record it came from.

**This ritual never writes.** No file changes, no tidy-ups, no fixes: running the Briefing twice leaves the workspace byte-for-byte identical. If a record looks wrong, say so in the Briefing and let the Coach ask for the ritual that fixes it.

## Steps

1. **Resolve today.** Run the shell `date` command (e.g. `date "+%A %Y-%m-%d"`). Never assume or remember the date. State the resolved date at the top of the Briefing.
2. **Resolve today's Sessions.** Open [`schedule.md`](../schedule.md) and follow its "Resolving a date" section for today.
3. **Write one block per scheduled Client**, in Session-time order, shaped — and sourced, line by line — per "Block shape" below. The record contract behind those files is [`clients/CONTEXT.md`](../clients/CONTEXT.md).
4. **Flag the gaps**, per "Gap flags" below. The gap checks run even when today has no Sessions.
5. **Offer drill-in.** When the Coach asks about any line, open the linked record and give full context. Drilling in is still read-only.

## Block shape

Roughly four lines, hard cap six unless the Coach drills in. Every line carries a markdown link to the file it came from, target written relative to the workspace root (that is where the Coach's harness runs):

1. **Time + who** — Session time, the Client's name linked to their identity file, then the memory hook.
2. **Plan** — the active Phase and this Session's lifts and targets, from `program.md`'s current state. If the Client has no active Program, say exactly that here and offer Program design.
3. **Watch** — the identity file's watch items; fold in Homework status from `homework.md` when it needs attention.
4. **Ask** — dated personal color and ask-abouts from the identity file.

Lines five and six exist only when earned — say, Homework worth its own line, or a nutrition note (only when `nutrition.md` exists; never remark on its absence).

Worked example against [Sarah K](../clients/demo-sarah-k/CONTEXT.md), for a Thursday:

> **6:00 AM — [Sarah K](../clients/demo-sarah-k/CONTEXT.md)** — 3rd-grade teacher, up at 5:30; chasing her first strict pull-up.
> **Plan:** [Phase 2 strength, Thursday: squat 140, deadlift 150, overhead press 60](../clients/demo-sarah-k/program.md).
> **Watch:** [left knee below parallel when cold — run the extended warm-up](../clients/demo-sarah-k/CONTEXT.md); [knee prep at 1/3 this week](../clients/demo-sarah-k/homework.md).
> **Ask:** [Maya's regional gymnastics meet, Saturday 2026-07-25](../clients/demo-sarah-k/CONTEXT.md).

(In the Briefing itself those link targets start at `clients/…`, per the root-relative rule.)

## Gap flags

After the blocks, a short **Gaps** section — one linked line per gap:

- **Yesterday's unlogged Sessions.** Resolve yesterday's Sessions from [`schedule.md`](../schedule.md). For each, check that Client's `journal.md` for an entry dated yesterday; no entry means the Session was never logged — flag it, linking the journal, and offer to Log it now.
- **Clients with no active Program.** Sweep every Client folder under `clients/`: a Client with no `program.md`, or whose current state names no active Phase, gets one line linking their folder and an offer of Program design ([program-design.md](program-design.md)). This is a glance, not a read — file existence plus the current-state line, greppable across `clients/*/program.md` — so it stays fast at 50+ Clients.
- **Phases ending.** In the same sweep: a current Phase whose end date has passed, or falls within the next seven days, earns one line — the Client, the Phase, its end date, linked to their `program.md` — and an offer of Program design. Still a glance: each Phase heading carries its date span and status, per the record contract.

When every check comes up clean, write the single line "No gaps." Never silently omit the section — a clean day is a finding too.

## Response shape

- Header: `Briefing — <resolved weekday YYYY-MM-DD>`.
- Then the Client blocks in Session-time order — or the line "No Sessions on today's Schedule." when today resolves empty.
- Then **Gaps**.
- Skimmable above all: a full day's Briefing fits on one screen, and depth lives behind the links. No preamble, no sign-off, no questions unless a gap genuinely needs the Coach's call.
