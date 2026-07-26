# Demo data

A fresh install of this workspace already works: ten fictional Demo Clients live under `clients/` (every folder prefixed `demo-`), and the demo Schedule in [schedule.md](../schedule.md) books them across all seven days. Ask "what's on the agenda today?" the moment the template lands and the Briefing has something real to show. When the workspace goes into real use, the demo-data removal ritual clears all of it in one confirmed action.

**Everything here is fictional.** Every Demo Client, name, story, and number was invented for this product; any resemblance to a real person is coincidental. The Scan files under `clients/demo-*/scans/` are plain-text stand-ins for the vendor PDFs a real Coach would archive — shipped as text so the demo stays readable anywhere.

## The static-dates wart

Demo histories cluster in mid-July 2026 and their dates never move. That is a known, accepted wart — the alternative was demo content that rewrites itself, which this product deliberately never does. As real time passes the seams show, and they are seams, not bugs:

- The Briefing checks yesterday's Sessions against the journals; once real time passes the demo window, every scheduled Demo Client reads as unlogged-yesterday.
- Current Phases end on their written dates; once those lapse, the Briefing's Phase-ending nudge fires for them.
- Ask-abouts ("ask how the meet went") age past their moments.

The demo still demonstrates every ritual — the dates just stop pretending to be today. No shipped journal entry, status row, or Metrics row is dated after 2026-07-16.

## The fixture matrix

The Demo Clients are authored to cover a deliberate variety matrix — goals, Phase positions, adherence levels, with and without nutrition tracking and Scans — so that every ritual has something real to work on:

| Client | Goal | Program / Phase | Adherence | Nutrition | Scans | Slots |
| --- | --- | --- | --- | --- | --- | --- |
| [Sarah K](../clients/demo-sarah-k/CONTEXT.md) | Strength — first pull-up, bodyweight squat | Phase 2 of 3 — current | Good | Tracked | — | Tue/Thu 6:00 AM |
| [Ben A](../clients/demo-ben-a/CONTEXT.md) | Fat loss | Phase 2 of 3 — current | Mixed | Tracked | Evolt ×2 | Mon/Wed 7:00 AM |
| [Rosa M](../clients/demo-rosa-m/CONTEXT.md) | Marathon prep — race 2026-10-11 | Phase 2 of 4 — current | Excellent | — | — | Sat 8:00 AM |
| [Walt F](../clients/demo-walt-f/CONTEXT.md) | Senior mobility & independence | Phase 2 of 2 — current | Excellent | — | — | Mon/Thu 10:00 AM |
| [Nadia H](../clients/demo-nadia-h/CONTEXT.md) | Post-partum return | Phase 1 of 3 — current | Mixed, life-driven | Tracked | — | Fri 9:30 AM |
| [Dev P](../clients/demo-dev-p/CONTEXT.md) | Sport strength — soccer | Phase 1 of 3 — current, extended | Poor | — (declined) | — | Tue 7:00 PM |
| [Tasha R](../clients/demo-tasha-r/CONTEXT.md) | Powerlifting meet prep — 2026-12-05 | Phase 3 of 4 — current | Dialed in | Tracked | — | Wed/Fri 6:00 AM |
| [Hugo B](../clients/demo-hugo-b/CONTEXT.md) | General strength, travel-heavy | Phase 1 of 2 — current | Patchy | — | InBody ×1 | Sun 4:00 PM |
| [Cass D](../clients/demo-cass-d/CONTEXT.md) | Calisthenics — strict muscle-up | Phase 1 of 3 — current | Good | — | — | Fri 6:00 PM |
| [Ivy L](../clients/demo-ivy-l/CONTEXT.md) | General strength — just onboarded | **No Program** | — | — | — | Thu 5:00 PM |

Deliberate exhibits, so you can go looking for them:

- **Ivy L is the one Demo Client with no active Program** — just onboarded, nothing programmed yet. The Briefing's no-active-Program flag points at her out of the box, which is how you see that flag work without engineering it.
- **Dev P's extended Phase 1** is the setback exhibit: his Phase heading carries an extended span, and its note records the extension as the Coach's dated call. Programs that don't go to plan are recorded, not quietly rewritten.
- **Ben A and Hugo B carry Scans** (Evolt ×2 and InBody ×1), each with its matching dated body-composition row in `metrics.md` — the archived-original-plus-extracted-numbers shape.
- **Sarah K is the fullest record** — Program, nutrition, Homework, a running journal, Metrics with a squat progression — and the best Client to try the Log and progress rituals against first.

## Playing with the demo safely

Everything here is a copy on your own machine, so nothing you do to the Demo Clients affects anyone. Log Sessions against them, redesign their Programs, cancel their Schedule slots, chart their lifts. If you want a clean slate at any point and you cloned with git, `git checkout -- clients/ schedule.md` puts the demo back exactly as it shipped. When you're done playing, [the user guide](user-guide.md) covers going live.
