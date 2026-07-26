# Show progress

The Show progress ritual: the Coach asks for a Client's progress ("show me her squat progress") and gets a Progression Chart — a mermaid xychart rendered from the Client's Metrics. The dated tables in `metrics.md` are the canonical record, per the record contract ([`clients/CONTEXT.md`](../clients/CONTEXT.md)); a chart is a disposable view of them, regenerated from the tables on every ask.

**This ritual never writes.** The chart lives in the response and nowhere else — never saved as a file, never pasted into the record, never cached for next time. A stored chart would be a second source of truth, and the tables are the truth. Asking twice renders twice; the workspace stays byte-for-byte identical.

## What arrives

- A Client and a measurement — "show me her squat progress", "chart Mike's bodyweight" — that measurement's chart.
- A Client alone — "how's Sarah progressing?" — one chart per measurement family in `metrics.md` with enough data to draw, in the file's own order.
- A name matching no folder under `clients/` is a follow-up question, never a guess.

## Steps

1. **Open the Client's `metrics.md`.** Metrics tables are one dated table per measurement family; the asked measurement may be a whole table (bodyweight) or one column of a wider one (squat inside working weights).
2. **Take the points straight from the table**: one point per dated row that carries a value for the measurement, in date order, in the table's own units. A `—` cell means not measured that day — skip it; never interpolate, never invent a point. The chart plots exactly what the table states.
3. **Render the Progression Chart**, per "Chart shape" below.
4. **Read it back in a line or two** — the span and the movement ("115 → 135 over five Sessions since 2026-07-02") — and link the source table: the chart is the view, `metrics.md` is the record.

## Chart shape

One fenced `mermaid` block per measurement, `xychart-beta`:

- **title** — the Client, the measurement, and the table's own convention and unit (the table heading names them; keep them).
- **x-axis** — the plotted rows' dates as labels, abbreviated alike (month-day within one year; keep the year when the span crosses one).
- **y-axis** — the unit, ranged to keep the movement visible (padded a little around min and max, not forced from zero).
- **line** — the values, one per plotted date.

Worked example — the squat column of [Sarah K's Metrics](../clients/demo-sarah-k/metrics.md) as shipped:

```mermaid
xychart-beta
    title "Sarah K — squat, top completed 3×5 (lb)"
    x-axis ["07-02", "07-07", "07-09", "07-14", "07-16"]
    y-axis "lb" 110 --> 140
    line [115, 120, 125, 130, 135]
```

## When it can't chart

- **One value or none.** A single dated value has no trajectory: state it plainly ("one bodyweight on file: 168.0 lb, 2026-06-09") and render no chart. An empty `metrics.md` gets a plain sentence — nothing tracked yet; Metrics accumulate from logged Dumps ([the Log ritual](log-session.md)).
- **The asked measurement isn't tracked.** Say what the record does track and let the Coach pick — never chart a substitute measurement unasked.
- Either way, no nagging: sparse Metrics and absent Scans are normal, not gaps to flag. This ritual reports what exists.

## Response shape

- Header: `Progress — <Client>`.
- Per measurement: the chart, then its one-or-two-line reading linking into the Client's `metrics.md` (target workspace-root-relative).
- Nothing else rides along: no advice, no Program changes. A trajectory question that needs coaching judgment ("should we push the squat harder?") is the Coach's — Program design or a Specialist is a mention away, per the [Workflow index](CONTEXT.md).
- Zero file changes, always.
