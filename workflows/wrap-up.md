# Wrap-up

The end-of-day reconciliation. The Coach says "wrap up my day", and the Assistant cross-checks today's resolved Schedule against the Sessions actually logged — confirming what's done, prompting only for the gaps. Nothing falls through, and nothing already logged gets asked about again.

**This ritual never writes.** The Wrap-up reads and reports; the fixes it leads to run through their own contracts — a missing Session's Dump goes through the Log ([log-session.md](log-session.md)), a Session that never happened gets recorded through Schedule maintenance ([schedule-maintenance.md](schedule-maintenance.md)). Running a Wrap-up twice leaves the workspace byte-for-byte identical.

## Steps

1. **Resolve today.** Run the shell `date` command (e.g. `date "+%A %Y-%m-%d"`) — never assume or remember the date. State the resolved date at the top.
2. **Resolve today's Sessions.** Open [`schedule.md`](../schedule.md) and follow its "Resolving a date" section for today.
3. **Check each Session against its journal.** For each scheduled Session, open that Client's `journal.md` and look for an entry headed with today's date (`## YYYY-MM-DD — <focus>`, the heading shape fixed by the record contract, [`clients/CONTEXT.md`](../clients/CONTEXT.md)). An entry dated today means the Session is logged; no entry means it isn't. The heading is the whole test — never judge a logged entry's completeness, and never treat Dump-like content elsewhere as a log.
4. **Report**, per "Response shape": logged Sessions confirmed in a line each, unlogged ones prompted.
5. **Route what the Coach answers.** Each gap prompt has three honest outcomes:
   - A Dump arrives — Log it via [log-session.md](log-session.md), entering with the Client and date (today) already stated, per the Log contract's gap-flag entry point.
   - "It never happened" — the Schedule should say so: record a dated `Cancelled` exception for today through [schedule-maintenance.md](schedule-maintenance.md), so tomorrow's Briefing doesn't flag the Session as unlogged.
   - "Later" or no answer — leave it be. The Briefing's unlogged-yesterday flag catches it tomorrow morning.

## Response shape

- Header: `Wrap-up — <resolved weekday YYYY-MM-DD>`.
- One line per scheduled Session, in Session-time order: a logged Session confirmed with a markdown link to its journal entry (target workspace-root-relative); an unlogged one flagged with the Client, the Session time, and the ask — Dump it now, or did it not happen?
- When every scheduled Session is logged: one all-clear line after the confirmations, and stop — a clean day earns no questions.
- When today resolves empty: state the resolved date and that there were no Sessions to reconcile.
- No preamble, no sign-off; the only questions are the gap prompts themselves.
