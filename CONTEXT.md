# Fitness Client Manager

A harness-agnostic, pure-markdown system that lets an individual fitness coach manage 50+ clients through an AI assistant — the system of record that replaces the notepad. This glossary is the canonical vocabulary for the product, its docs, and all development work.

## Language

### People & roles

**Coach**:
The human user of the system — a fitness professional managing their own client list. The sole authority over all programming and nutrition decisions.
_Avoid_: Trainer, PT, user

**Client**:
A person the Coach trains. Identified by first name + last initial; the system holds coaching context about them, never medical records or contact/billing data.
_Avoid_: Member, customer, athlete

**Assistant**:
The main agent persona the Coach converses with. It runs Workflows, maintains records, drafts for approval, and Convenes Specialists — it never makes coaching decisions.
_Avoid_: Bot, main agent, AI coach

**Specialist**:
A markdown persona with a defined domain expertise (e.g. strength & conditioning, nutrition) that the Assistant Convenes for guidance. Plain files, portable to any harness.
_Avoid_: Sub-agent, advisor, expert

**Nutrition Coach**:
The canonical title of the shipped nutrition Specialist — certification-informed (PN/NASM-CNC style), scope-aware. Chosen deliberately: "dietitian" is a legally protected title, "nutritionist" is unregulated and reads low-credibility.
_Avoid_: Dietitian, dietician, nutritionist

**Recovery Coach**:
The canonical title of the shipped recovery Specialist — training-adjacent recovery only: sleep, stress, deload and fatigue management, mobility, soreness. Pain and injury questions refer out per the Specialist ground rules; no rehab or physio persona ships, by decision.
_Avoid_: Physio, physical therapist, rehab coach

### Client record

**Program**:
A Client's training plan: its Phases, Progression Rules, and current state. Authored or approved by the Coach; the Assistant may draft but never changes a Program on its own.
_Avoid_: Routine, plan, workout plan

**Phase**:
A distinct block within a Program (e.g. base building, strength, peak). "Stage" is reserved for ICM pipeline stages and must not be used for Programs.
_Avoid_: Stage, block, cycle

**Progression Rule**:
A Coach-stated mechanical rule the Assistant applies when drafting the next Session's plan (e.g. "add 5 lbs when 3x5 is completed"). Arithmetic, not judgment.
_Avoid_: Auto-progression, algorithm

**Session**:
A single Coach–Client training appointment. Each logged Session becomes one dated journal entry.
_Avoid_: Workout, meeting, appointment

**Homework**:
Anything the Coach assigns a Client to do between Sessions, with its completion status tracked over time.
_Avoid_: Assignments, tasks

**Metrics**:
Dated measurements tracked per Client (lifts, bodyweight, body composition). The canonical record is tabular data; charts are disposable generated views.
_Avoid_: Stats, numbers

**Progression Chart**:
An on-demand generated visualization (mermaid) of a Client's Metrics. A view, never a source of truth.
_Avoid_: Graph, tracker

**Scan**:
A body-composition report (e.g. Evolt Active printout/PDF) archived as an original file per Client, with key numbers extracted into Metrics. Filed through the Log ritual like any Dump. Vendor-agnostic; optional per Client.
_Avoid_: Evolt (as a generic term), body scan report

### Rituals

**Workflow**:
A canonical markdown contract describing how a named task is performed (briefing, logging, onboarding…). Workflows are the product's behavior; harness skills are at most optional shims pointing at them.
_Avoid_: Skill (for product behavior), command

**Dump**:
The Coach's unstructured capture input — voice-to-text dictation, pasted notes, a photo of a notepad or Sheets export. The system's contract is: unstructured Dump in, structured record out.
_Avoid_: Brain dump (in docs), notes upload

**Log**:
The ritual of routing a Dump into a Client's structured record ("log Sarah"). May happen per-Session, at day's end, or mixed.
_Avoid_: Sync, update, capture

**Briefing**:
The read-only morning summary of today's Schedule: per Client, a linked ~4-liner — who + memory hook, today's plan, watch items, ask-abouts. Never mutates files.
_Avoid_: Agenda (as the canonical term), daily report

**Wrap-up**:
The end-of-day reconciliation: today's Schedule cross-checked against logged Sessions, prompting only for the gaps.
_Avoid_: EOD review, close-out

**Schedule**:
The Coach's appointment truth: a recurring weekly pattern plus dated exceptions, maintained conversationally by the Assistant, never hand-edited.
_Avoid_: Calendar, timetable

**Schedule maintenance**:
The ritual through which the Coach changes the Schedule in plain language. One-off changes land as dated exceptions, standing changes edit the recurring week, and stale exceptions trim away in passing.
_Avoid_: Rescheduling (as the ritual name), calendar management

**Program design**:
The ritual through which a Program is born or changed — an interview seeded by whatever the Coach brings, or the Coach's stated Program structured directly. The Assistant drafts and computes; the file changes only on the Coach's approval.
_Avoid_: Programming (as the ritual name), workout planning

**Onboard**:
The interview Workflow that brings a new Client into the system, seeded by whatever intake notes the Coach already has. Explicitly excludes medical screening (PAR-Q etc.).
_Avoid_: Intake (for the workflow), registration

**Show progress**:
The ritual that renders a Client's Progression Charts from their Metrics on demand ("show me her squat progress"). Read-only: the chart lives in the response, never in a file.
_Avoid_: Progress report, check-in

**Setup Interview**:
The first-launch interview that produces the Coach Profile.
_Avoid_: Onboarding (reserved for Clients)

**Coach Profile**:
The Coach's locally generated, never-shipped personalization: certifications, methodology, gym equipment, working hours, preferences. Read by all Workflows and Specialists.
_Avoid_: User profile, settings

### Specialist lifecycle

**Roster**:
The set of installed Specialists. Ships with three; grows as the Coach Hires more.
_Avoid_: Board, panel, team

**Convene**:
The Assistant loading a Specialist's persona and references to advise on a question — inline in any harness, or via native sub-agents where supported. Same files, same contract either way.
_Avoid_: Spawn, delegate, invoke

**Hire**:
Creating a new Specialist through a brainstorming interview that scaffolds it from the shipped template.
_Avoid_: Install, add specialist

**Train**:
Editing an existing Specialist's persona or references through an interview — e.g. teaching it a certification's guidelines or the Coach's own methodology. Not ML fine-tuning. Persona edits always require Coach approval.
_Avoid_: Fine-tune, re-train, customize

### Shipped content

**Demo Client**:
One of ten shipped fictional Clients (prefixed `demo-`) with varied histories, so the system demonstrates itself immediately after install. Removable in one confirmed action.
_Avoid_: Example client, sample data
