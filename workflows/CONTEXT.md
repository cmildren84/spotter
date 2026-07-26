# Workflows — the contract index

A Workflow is a canonical markdown contract describing how a named task is performed. These contracts are the product's behavior: the Assistant performs a ritual by opening the contract file in this folder and following it exactly. Harness skills, if a Coach ever adds any, are optional one-line shims pointing at these files — the contract here stays canonical (ADR-0001).

## Rules

- One ritual, one contract file: `workflows/<slug>.md`. Every contract file in this folder has a row in the index below.
- Interview-style Workflows accept a Dump as seed input and ask only for what's missing.
- If the Coach asks for a ritual with no contract in the index, say it isn't installed — never improvise a ritual.
- Every ritual reads the Coach Profile (`coach-profile.md`, workspace root) when it exists — certifications, methodology, equipment, working hours, preferences shade how a contract asks, drafts, and speaks. When it doesn't exist, run on the contract's defaults and never nag about Setup.
- Convening a Specialist is not a ritual and has no contract here: Specialist guidance routes through the Roster ([../specialists/CONTEXT.md](../specialists/CONTEXT.md)) under its ground rules.

## Index

| Workflow | Contract | The Coach says something like |
| --- | --- | --- |
| Morning Briefing | [morning-briefing.md](morning-briefing.md) | "What's on the agenda today?", "brief me", "what's my day look like?" |
| Log a Session | [log-session.md](log-session.md) | "log Sarah", "here's how today went…", "yesterday's Session never got logged — log it" |
| Wrap-up | [wrap-up.md](wrap-up.md) | "wrap up my day", "did everything get logged?", "how did today land?" |
| Schedule maintenance | [schedule-maintenance.md](schedule-maintenance.md) | "Mike cancelled Thursday", "new client Tuesdays at 7", "move Sarah to 8:00 from now on" |
| Program design | [program-design.md](program-design.md) | "design a Program for Alex", "Sarah's Phase 2 is wrapping up — what's next?", "her squat rule is +10 from now on" |
| Onboard a Client | [onboard-client.md](onboard-client.md) | "just signed a new client — Jamie R", "onboard Priya S, notes below", "new client starting Monday — set him up" |
| Show progress | [show-progress.md](show-progress.md) | "show me her squat progress", "chart Sarah's bodyweight", "how's Sarah progressing?" |
| Hire a Specialist | [hire-specialist.md](hire-specialist.md) | "hire a kettlebell specialist", "add a yoga coach to the Roster", "I want a calisthenics coach to bounce ideas off" |
| Train a Specialist | [train-specialist.md](train-specialist.md) | "train the strength coach on my methodology", "get these PN guidelines into the Nutrition Coach", "I'm an RD — upgrade the Nutrition Coach's scope" |
| Setup Interview | [setup-interview.md](setup-interview.md) | "set me up", "update my profile — I got my CSCS", "we moved gyms" |
| Remove demo data | [remove-demo-data.md](remove-demo-data.md) | "we're going live — remove the demo data", "clear out the demo clients", "done with the demo — clean it up" |
