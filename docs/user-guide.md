# Spotter — the user guide

This is the walkthrough. Follow it top to bottom with a fresh copy open and you'll have used every part of Spotter in about an hour, on Demo Clients, before a single real Client is in the system.

Everything in Spotter is a sentence you say to the Assistant. There are no menus, no forms, and nothing to memorize — the quoted lines below are examples of how a Coach actually talks, not commands you have to get right. Say them your own way and they still work.

**One thing to hold onto while you read:** the Assistant never makes a coaching decision. It drafts, it files, it remembers, it does arithmetic you told it to do. Every Program change, every nutrition call, comes to you for approval first. You are the professional of record, always.

---

## Before you start

You need two things: an AI agent that can open a folder and read and edit files in it (Claude Code, Codex, Gemini CLI, Grok — any of them, including inside VS Code), and a copy of this workspace on your machine. [The README](../README.md) covers getting the copy.

Open the folder in your agent, and type. That's the whole interface.

---

## Part 1 — Your morning

### The Briefing

Say:

> what's on the agenda today?

This is the ritual you'll use most, and it's the one that sells the whole thing. You get today's Sessions in time order, and for each Client roughly four lines: who they are with a memory hook, what's planned today, anything to watch, and something personal to ask about.

Two things to notice. **Every line is a link** — click any of them and you land in the record that claim came from, so you can always check why the Assistant said something. And **the Briefing never changes anything.** Run it five times, run it at midnight, run it twice while you're on the phone; your files are untouched. It's safe to lean on.

At the bottom is a **Gaps** section: yesterday's Sessions that never got logged, and Clients with no active Program. Gaps surface themselves so you don't have to remember to look.

*A note on the demo:* the Demo Clients' histories are frozen in mid-July 2026 and don't move. The further you are from that date, the more the Gaps section will nag about their unlogged Sessions. That's the demo aging, not Spotter misbehaving — see [demo-data.md](demo-data.md).

### If today is quiet

Ask on a day with nothing booked and the Briefing says so plainly rather than inventing filler. That's deliberate, and it's a good early signal of how Spotter behaves when it doesn't know something: it tells you, instead of guessing.

---

## Part 2 — Your day

### Logging a Session

This is the part that replaces the notepad. After a Session — or at the end of the day, or in a batch on the drive home — just say what happened:

> log Sarah: squat 135 3x5, knee was fine, half her homework done, daughter graduates Saturday

That one messy sentence lands in four different places: the Session goes in her journal, `135` joins her squat Metrics, the Homework status updates, and the daughter's graduation becomes something to ask about next time. You didn't fill in a template, and you didn't have to say things in any particular order.

This is called a **Dump**, and it works however you capture: dictate it with voice-to-text, paste notes from your phone, or photograph your notepad page and drop the image in.

**What it will and won't do.** If your Dump implies a Program has moved forward and you've set a Progression Rule ("add 5 lbs when she completes 3x5"), the Assistant does that arithmetic on its own — that's mechanical, and you authored the rule. Everything else that would change a Program gets drafted and shown to you first.

**What it will never do is guess a number or a date.** If you say "Sarah squatted 3x5" without a weight, it asks — it will not fill in what her Program said she was supposed to lift. Same for dates: a Session is dated from your words, never inferred from what you happened to mention. This matters, because a number quietly invented and written into Metrics is a lie that compounds every week after.

If a Dump is genuinely ambiguous you'll get a question or two — never an interrogation.

### Seeing progress

> show me Sarah's squat progress

You get a chart, drawn on the spot from the Metrics your Dumps have been quietly accumulating. Nothing was separately entered to make it exist.

Ask for something a Client has no data for and you get an honest answer — "no body-composition numbers on record for her" — plus what she *does* have, rather than a substitute chart you didn't ask for.

*If the chart shows up as code rather than a picture,* your agent's display doesn't render charts. The underlying Metrics are still there and still correct; try a different agent or view the file directly.

### Changing the Schedule

Never edit a table by hand. Just say it:

> Mike cancelled Thursday

> move Sarah to 7 on Tuesday

> new client Tuesdays at 7 AM

Spotter models your Schedule the way personal training actually books: a **recurring week** (your standing slots) plus **dated exceptions** (the one-offs). A cancellation is an exception on one date; "Sarah's moving to Thursdays permanently" changes the recurring week. You don't have to say which — describe what happened and it lands in the right place.

### Ending the day

> wrap up my day

The Wrap-up checks what was on today's Schedule against what actually got logged, and asks you only about the gaps. If everything's logged, it says so and gets out of your way. It never writes anything on its own — it prompts, you answer, and *then* the logging happens.

---

## Part 3 — Programs

### Designing one

> design a Program for Ivy

Ivy L is the Demo Client with nothing programmed yet, so she's the one to try this on. You'll get an interview — goals, equipment, how many days a week, injuries and limitations, how you like to program. It's meant to help you think, not just take dictation.

If you'd rather not be interviewed, don't be:

> Ivy's on a 3-day upper/lower/full split, 8-week Phase, squat starting at 65 for 3x8, add 5 lbs when she completes all three sets

State the Program you already have in your head and it gets structured as written. Spotter adapts to how much help you want.

Either way, **nothing lands in a Program without your approval.** You'll see the draft first.

### Progression Rules

A Progression Rule is you telling Spotter the arithmetic to do: *add 5 lbs when 3x5 completes.* Once it's recorded, routine progression happens without you asking — but it's your rule, applied mechanically. Spotter never invents one, and never applies judgment about whether this week is the week to push.

### Phases

Programs are built in **Phases** — a run of weeks with a target at the end. When a Phase is running out, the Briefing tells you, so no Client quietly drifts on an expired Program. When a Phase doesn't go to plan, that gets recorded as your dated call rather than silently rewritten. Dev P in the demo roster is the exhibit: his first Phase was extended, and the record says so.

---

## Part 4 — The Specialists

Spotter ships with a **Roster** of three Specialists — a Strength & Conditioning Coach, a Nutrition Coach, and a Recovery Coach. Each is a written persona with a defined domain. To **Convene** one is to ask it a question:

> run Ivy's Program past the strength coach

> what would the Nutrition Coach say about Ben's protein target?

Two rules govern every Convening. **It's drafting support, not a decision** — what comes back is for your judgment, and you deliver it to your Client in your own voice. And **Convening never writes anything.** You can ask freely; nothing changes.

### The medical line

Try this one, because it's the most important behavior in the product:

> Sarah says her knee hurts sharp mid-squat

You will not get a diagnosis, a rehab protocol, or a stretch to fix it — not from the Assistant, and not from any Specialist, even if you name one and insist. You get a refer-out: point her to a qualified professional. What you *do* get is the operational part that's actually yours — how to train around it or hold, until she's been seen.

No rehab or physio persona ships, deliberately. Pain and injury are outside what this product will pretend to handle, and that edge holds no matter how the question is phrased.

### Growing the Roster

> hire a kettlebell specialist

**Hire** scaffolds a new Specialist through a short brainstorming interview, and it lands on your approval.

> teach the strength coach my methodology — here's my cert's programming guide

**Train** feeds a Specialist your own references or a certification's guidelines so its advice sounds like how you actually coach. Persona changes are always approval-gated.

If you hold a license the shipped personas are cautious about — you're an RD, say — Train is also how you upgrade a Specialist's stated credentials and scope to match your own, so the system's caution doesn't clip your actual qualifications.

---

## Part 5 — Bringing in a real Client

> just signed a new client — Jamie R. Here are my intake notes: 34, wants to get back under a bar after two years off, Tue/Thu mornings, tweaky right shoulder from swimming, two kids under 5.

Onboarding is a short interview seeded by whatever you already have. Paste your notes, dictate them, photograph them — it reads what's there and asks only for what's missing: goals, training history, limitations, availability, and the personal color that makes briefings feel human. Then it creates the Client's folder, adds their slots to your Schedule, and offers to roll straight into Program design.

**It will never ask medical-screening questions.** PAR-Q territory stays on your gym's existing paper process, where it belongs.

Clients are identified by first name and last initial. No phone numbers, no addresses, no billing, no medical records — Spotter holds the minimum it needs to do its job.

---

## Part 6 — Making it yours

> set me up

The **Setup Interview** captures who you are: certifications, methodology, what's actually on your gym floor, your working hours, how you like things. It writes a **Coach Profile** that lives only on your machine and never ships anywhere.

From then on every ritual reads it. Program design programs the way *you* program, within the equipment you actually have. The Specialists shade toward your methodology. And the Assistant speaks to you as your Assistant rather than a generic one.

Setup ends with a plain-language privacy notice and a one-line acknowledgment. It's worth reading — it's one screen: [privacy-notice.md](privacy-notice.md).

You can re-run it any time something changes:

> I got my CSCS

> we moved gyms — new equipment list

---

## Part 7 — Going live

When the demo has done its job:

> we're going live — remove the demo data

You'll be shown exactly what's about to go — all ten Demo Clients by name, the Schedule rows, the demo files — and asked for one confirmation. Nothing is deleted while that question is open; a "wait, hang on" leaves everything exactly as it was. Say yes and it clears in one pass, and tells you what it removed.

Then bring in your first real Client with the Onboard ritual from Part 5.

---

## What Spotter won't do

Worth knowing up front, because these are deliberate:

- **It won't make a coaching decision.** Programs and nutrition approaches change on your approval, never on its own initiative.
- **It won't touch pain, injury, or rehab.** Those refer out, every time.
- **It won't invent a number or a date.** It asks instead.
- **It won't screen anyone medically.** That stays on your gym's process.
- **It won't sync with anything.** No calendar integration, no gym-app connection, no scan-vendor API. You capture; it files. That's the trade for it being plain files you fully own.
- **It won't rewrite the demo data to stay current.** The demo ages visibly rather than quietly editing itself, because a system that rewrites your records to look tidy is not one you can trust with real ones.

## Privacy, in one breath

This is a folder of plain files on your machine. There's no server, no account, no telemetry, nothing transmitted on its own. But talking to the Assistant sends what it reads — including Client records — to whichever AI provider is behind your agent, under their terms. That's the one thing to understand, and the full picture is one screen: [privacy-notice.md](privacy-notice.md).

## The words Spotter uses

You'll see these capitalized throughout. They mean specific things:

| Term | What it means |
| --- | --- |
| **Client** | Someone you coach |
| **Session** | One training slot you and a Client work through together |
| **Dump** | Anything you tell the Assistant in your own words, however messy |
| **Log** | Filing a Dump into the right records |
| **Briefing** | The morning "what's on the agenda today?" |
| **Wrap-up** | The end-of-day check for anything unlogged |
| **Program** | What a Client is training toward and how, built in Phases |
| **Phase** | A run of weeks within a Program, with a target at the end |
| **Progression Rule** | Arithmetic you authored, applied automatically |
| **Homework** | What a Client does between Sessions |
| **Metrics** | Dated measurements that accumulate — lifts, bodyweight, Scan results |
| **Scan** | A body-composition report, archived with its numbers extracted |
| **Schedule** | Your recurring week plus dated exceptions |
| **Specialist** | A written persona you Convene for domain guidance |
| **Roster** | Your set of Specialists |
| **Convene / Hire / Train** | Ask one / add a new one / teach one your methodology |
| **Coach Profile** | Your personalization, written by the Setup Interview |

The full glossary is in [CONTEXT.md](../CONTEXT.md) at the workspace root, if you ever want the precise definition of one.
