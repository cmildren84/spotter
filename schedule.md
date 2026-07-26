# Schedule

The Coach's appointment truth: a recurring weekly pattern plus dated exceptions, nothing else. The Assistant maintains this file from the Coach's plain-language asks through the Schedule maintenance ritual ([workflows/schedule-maintenance.md](workflows/schedule-maintenance.md)) — the Coach never hand-edits the tables. Any ritual that needs "today" resolves it fresh from the shell `date` command, never from memory.

*The rows below are Demo Client seeds so a fresh install demonstrates itself; the demo-data removal ritual clears them.*

## Recurring week

The standing pattern: one row per weekly Session slot, ordered by day then time.

| Day | Time | Client |
| --- | --- | --- |
| Monday | 7:00 AM | [Ben A](clients/demo-ben-a/CONTEXT.md) |
| Monday | 10:00 AM | [Walt F](clients/demo-walt-f/CONTEXT.md) |
| Tuesday | 6:00 AM | [Sarah K](clients/demo-sarah-k/CONTEXT.md) |
| Tuesday | 7:00 PM | [Dev P](clients/demo-dev-p/CONTEXT.md) |
| Wednesday | 6:00 AM | [Tasha R](clients/demo-tasha-r/CONTEXT.md) |
| Wednesday | 7:00 AM | [Ben A](clients/demo-ben-a/CONTEXT.md) |
| Thursday | 6:00 AM | [Sarah K](clients/demo-sarah-k/CONTEXT.md) |
| Thursday | 10:00 AM | [Walt F](clients/demo-walt-f/CONTEXT.md) |
| Thursday | 5:00 PM | [Ivy L](clients/demo-ivy-l/CONTEXT.md) |
| Friday | 6:00 AM | [Tasha R](clients/demo-tasha-r/CONTEXT.md) |
| Friday | 9:30 AM | [Nadia H](clients/demo-nadia-h/CONTEXT.md) |
| Friday | 6:00 PM | [Cass D](clients/demo-cass-d/CONTEXT.md) |
| Saturday | 8:00 AM | [Rosa M](clients/demo-rosa-m/CONTEXT.md) |
| Sunday | 4:00 PM | [Hugo B](clients/demo-hugo-b/CONTEXT.md) |

## Dated exceptions

Departures from the recurring week, one dated row each. The `Change` cell is exactly one of `Cancelled`, `Moved to <time>`, `Added at <time>` — plain text, written verbatim. Rows dated before yesterday are stale and trim away the next time the maintenance ritual touches this file; yesterday's rows stay, because the Briefing still resolves yesterday.

| Date | Client | Change |
| --- | --- | --- |

*No exceptions on record.*

## Resolving a date

To resolve any date's Sessions — the Briefing does this for today and yesterday:

1. Take the recurring rows whose Day matches that date's weekday.
2. Apply that date's exception rows: `Cancelled` removes the Client's slot, `Moved to` changes its time, `Added at` adds a one-off Session.
3. Sort by time. That list is the date's Sessions; if it is empty, the date is a free day — say so, don't guess.
