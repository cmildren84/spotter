# Changelog

All notable changes to Spotter are recorded here. This project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Because Spotter is distributed as a GitHub template, an existing copy does not update itself — your workspace is yours, and nothing reaches in to change it. This file is here so you can see what's changed if you ever want to bring something forward by hand.

## [0.1.0] — 2026-07-21

First public release. Everything below is new.

### The daily loop

- **Briefing** — ask "what's on the agenda today?" and get today's Sessions in time order, roughly four lines per Client, every line linked to the record it came from. Read-only and repeatable. Flags yesterday's unlogged Sessions, Clients with no active Program, and Phases about to end.
- **Log** — file a Dump in your own words, however messy, into the journal, Metrics, Homework, and personal notes at once. Accepts dictation, pasted text, and photographed notes. Never infers an unstated number or date; asks instead.
- **Wrap-up** — cross-checks today's Schedule against what got logged and prompts only for the gaps.
- **Schedule maintenance** — conversational changes to a Schedule modeled as a recurring week plus dated exceptions. The Coach never hand-edits a table.
- **Show progress** — Progression Charts rendered on demand from accumulated Metrics; never stored as truth.

### Clients and Programs

- **Client records** — current truth (Program, Homework, nutrition) held separately from accumulating history (journal, Metrics), so daily operations stay fast at 50+ Clients. Extensible with new record types.
- **Onboard** — a short interview seeded by existing intake notes, creating the Client folder, adding Schedule slots, and offering Program design. Never asks medical-screening questions.
- **Program design** — interview-style co-design, or state your own Program and have it structured as written. Programs run in Phases with targets. Nothing lands without Coach approval.
- **Progression Rules** — Coach-authored arithmetic, applied mechanically when drafting the next Session.
- **Scans** — body-composition reports from any vendor archived per Client, with key numbers extracted into Metrics.

### Specialists

- **Roster** of three: Strength & Conditioning Coach, Nutrition Coach, Recovery Coach. Advisory only — Convening never writes.
- **Hire** a new Specialist through a brainstorming interview; **Train** any of them on your own methodology or a certification's guidelines, including a credential upgrade for a licensed Coach.
- **Refer-out rule** — pain, injury, and rehab questions are referred to a qualified professional, from any persona, however the question is phrased. No rehab or physio Specialist ships, by decision.

### Setup and data

- **Setup Interview** writes a Coach Profile (local only, never shipped) and personalizes the workspace identity; ends with a plain-language privacy notice and a one-line acknowledgment.
- **Ten Demo Clients** and a seven-day demo Schedule, so a fresh copy demonstrates itself immediately.
- **Remove demo data** — one confirmed action clears every Demo Client and demo Schedule row. Nothing deletes while the confirmation is open.
- **Data minimization** — Clients are identified by first name and last initial. No contact, billing, or medical data is collected by default.

### Docs

- Coach-facing [README](README.md), [user guide](docs/user-guide.md), [privacy notice](docs/privacy-notice.md), and [demo data guide](docs/demo-data.md).
- MIT licensed.

### Known limitations

- Progression Charts use mermaid and will appear as code in agents that don't render it.
- Demo Client histories carry fixed mid-2026 dates and will visibly age; the Briefing's gap flags become chatty about them over time. This is disclosed rather than fixed — Spotter deliberately never rewrites records to look current.
- No integrations. Capture is manual; Scans arrive as files.

[0.1.0]: https://github.com/wekoodo/spotter/releases/tag/v0.1.0
