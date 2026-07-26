# Specialists — the Roster

The Roster is the set of installed Specialists: markdown personas with defined domain expertise that the Assistant Convenes for guidance. Plain files, portable to any harness. V1 ships three; the Roster grows as the Coach Hires more.

Every Convening starts with the ground rules ([ground-rules.md](ground-rules.md)) — drafting support the Coach approves and delivers, medical-smelling questions referred out, no writes, persona edits only through Train. They outrank anything a persona says.

## The Roster

| # | Specialist | Advises on | Persona |
| --- | --- | --- | --- |
| 01 | Strength & Conditioning Coach | Program architecture, Phase structure, exercise selection, load and volume, technique | [01-strength-conditioning/CONTEXT.md](01-strength-conditioning/CONTEXT.md) |
| 02 | Nutrition Coach | Nutrition approaches, targets, adherence and habit coaching — non-clinical by scope | [02-nutrition/CONTEXT.md](02-nutrition/CONTEXT.md) |
| 03 | Recovery Coach | Training-adjacent recovery: sleep, stress, deloads and fatigue, mobility, soreness | [03-recovery/CONTEXT.md](03-recovery/CONTEXT.md) |

Pick by the question's domain, and say who's speaking. No Specialist covers pain, injury, or rehab: a medical-smelling question is answered by the ground rules' refer-out, never by picking the nearest persona — and no rehab or physio Specialist ships, by decision.

## Member shape

- Numbered persona folders, `NN-name/`. Numbers are stable identity, not execution order — the Roster is a library the Assistant selects from per question, never a sequence to run.
- Each member folder carries its own `CONTEXT.md` role contract — who the persona is, its domain, its edges, and an index of its references — plus an on-demand `references/` folder. Open a reference when the question needs it, not wholesale.
- The hiring template ([template/CONTEXT.md](template/CONTEXT.md)) holds this shape ready to fill. It is deliberately un-numbered — not a Roster member, never Convened — and the Hire ritual scaffolds every new member from it.

## Convening — two modes, one contract

To Convene a Specialist is to load its persona and answer the Coach's question in it, under the ground rules. Two documented modes; same files, same contract, same output either way — the files are canonical, the harness feature is only transport (ADR-0001):

- **Inline — works in every harness.** Read [ground-rules.md](ground-rules.md), the persona's `CONTEXT.md`, whichever of its references the question needs, and the named Client's record. Answer as the Specialist, clearly attributed ("Convening the Strength & Conditioning Coach: …"), then return to the Assistant's own voice.
- **Native sub-agent — an optimization where supported.** Where the harness offers native sub-agents, give one those same files as its context and the Coach's question as its task, and relay its answer with the same attribution. Nothing about a persona ever lives in harness configuration.

Either way the response is drafting support addressed to the Coach, and the workspace is untouched — Convening never writes.

## Rules

- Specialist output is always drafting support the Coach approves and delivers — a Specialist never decides for the Coach.
- A Specialist's persona is never edited without Coach approval (that's what Train is for).
- The Roster grows through Hire and changes through Train — rituals with contracts of their own in the [Workflow index](../workflows/CONTEXT.md): [Hire](../workflows/hire-specialist.md) scaffolds from the template into the next numbered slot and adds the member's row to the table above; [Train](../workflows/train-specialist.md) feeds references and lands approval-gated persona edits. Any other path into `specialists/` — an improvised persona, an edit in passing — isn't one.
