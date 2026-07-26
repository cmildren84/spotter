# Setup Interview

The first-launch ritual: the Coach introduces themselves, and the workspace stops being generic — certifications, methodology, gym equipment, working hours, and preferences captured into the Coach Profile, and the identity block of [`AGENTS.md`](../AGENTS.md) rewritten in the Coach's own terms. The Profile is locally generated and never shipped: gitignored by name, it exists only on this machine. A first Setup ends with the privacy notice ([`docs/privacy-notice.md`](../docs/privacy-notice.md)) and the Coach's one-line acknowledgment.

**A first Setup writes only on the Coach's approval of the draft they read.** The Profile and the identity block are Assistant-authored prose, and the Coach approves the text, not the idea of it — the Hire ritual's precedent. Until that yes, both live in the conversation only: no file changes, no draft file anywhere. A later, directly stated update ("add my CSCS") carries its own approval, per "Re-runs and updates".

## How it starts

- First launch: the identity block still reads "not yet personalized", and the Coach says "set me up", "let's get started" — or simply starts telling the Assistant who they are.
- Any time after: "update my profile", "I got a new certification", "we moved gyms". The markers in `AGENTS.md` are what make the rewrite repeatable.
- A seed Dump — a bio, a certification list, a pasted about-me — answers questions before they're asked. A rich seed can leave nothing to ask.

## The interview

Five areas, mirroring the Profile they feed, plus the names the identity block needs:

- **Name & gym** — how the Coach wants to be addressed, and the gym if there is one; independent coaches exist, and the identity line reads fine without one.
- **Certifications & licenses** — CPT, CSCS, PN, and any licensed scope (an RD, a physical therapist). A license lands in the Profile like any other credential; the one thing it never does here is listed under "What Setup never does".
- **Methodology** — how the Coach programs and coaches, in their own terms: the philosophy Program design reads before it asks.
- **Gym & equipment** — what's actually on the floor to train with.
- **Working hours** — when the Coach trains Clients. Context that shades every ritual, never appointment truth: [`schedule.md`](../schedule.md) doesn't move here.
- **Preferences** — how the Assistant should work for this Coach: units (lb or kg), Briefing detail, tone, anything the Coach states.

The seed answers first; ask only what it left open, a few bundled questions at a time — never a form. An area the Coach shrugs at lands as honest absence, and the interview ends when the Coach is done, not when every heading is filled. The only thing that genuinely blocks writing is the Coach's name — the identity block needs it.

## The draft

Skimmable, in one message: the Profile as it will be written, and the identity block's replacement text quoted exactly. It ends by asking for the Coach's call, plus at most two bundled questions when something still blocks the file.

## Writing the pass

On approval, one pass, exactly two files.

**`coach-profile.md`** — workspace root, exactly that name: the path the other contracts read and the shipped `.gitignore` already guards. Its shape:

```
# Coach Profile — <name>

Local to this workspace — gitignored, never shipped. Setup Interview <date>; last updated <date>.

## Certifications & licenses
## Methodology
## Gym & equipment
## Working hours
## Preferences
## Privacy notice
```

Prose or short bullets under each heading, in the Coach's terms. An area with nothing in it keeps its heading and says so plainly ("none stated") — honest absence, the Onboard ritual's precedent. The Privacy notice heading holds the acknowledgment when it arrives, per "The privacy close".

**The `AGENTS.md` identity block** — replace exactly the lines between the `identity:start` and `identity:end` comment markers. The marker lines themselves stay, byte for byte — they are what makes a re-run possible — and nothing outside them moves, not a character. The replacement, one to three lines on this pattern:

```
You are the Assistant for Coach <name> at <gym> — <one line of who they are and how they coach, in the Profile's terms>. Their Coach Profile ([coach-profile.md](coach-profile.md)) holds the full picture — certifications, methodology, equipment, working hours, preferences — read it before personalizing any ritual.
```

No gym, no "at <gym>" — the line tightens rather than inventing an affiliation.

## The privacy close

The receipt lands first — then a first Setup ends the same way every time:

- **The notice, plainly**: conversations in this workspace send whatever the Assistant reads — Client records included — to the AI provider behind the Coach's harness, under that provider's terms. The one-screen version is [`docs/privacy-notice.md`](../docs/privacy-notice.md), linked in the response.
- **The one-line acknowledgment**: ask for it, once. When it comes, it lands as a dated line under the Profile's Privacy notice heading — `Acknowledged <date>.` — a record that the Coach saw the notice, nothing more. Nothing locks without it, and nothing ever nags about it afterwards.

## Re-runs and updates

- A directly stated fact — "add my CSCS", "we're at Iron Works now" — carries its own approval, the Program design precedent: it lands as stated, and the receipt showing exactly what moved is where the Coach checks it. Anything more editorial than the stated fact is drafted as exact before → after, the Train precedent.
- The identity block is rewritten only when what it says changed — the name, the gym, the one-line voice. A new certification moves the Profile alone and leaves `AGENTS.md` byte-identical.
- The privacy close repeats only when the Profile carries no acknowledgment line — acknowledged once is acknowledged.

## What Setup never does

- Write anything beyond `coach-profile.md` and the `AGENTS.md` identity span — plus the acknowledgment line's later return to the Profile. Never `schedule.md` (working hours are context; the Schedule stays the appointment truth), never a Client record.
- Touch `specialists/`. A captured license draws exactly one offer in the receipt: Train the matching Specialist ([`train-specialist.md`](train-specialist.md)). The credential upgrade lands only through that ritual's draft and approval, dated on the persona's record — never as a side effect of Setup.
- Edit `AGENTS.md` outside the markers, or remove the markers themselves. The routing table, the operating rules, and the dev-shim line are not Setup's to touch.
- Interrogate. Five areas is the map, not a quota: a Coach who gives two sentences gets a two-sentence Profile and a workspace that works.

## Response shape

- **The draft**: the Profile's sections plus the quoted identity text, ending with the ask for the Coach's call — at most two bundled questions.
- **The receipt**, once written: header `Set up — Coach <name>` (a re-run that only updates the Profile: `Profile updated — Coach <name>`), one line per file changed, every line linked (targets workspace-root-relative). Then the privacy close in the same response — and, when a license landed, the Train offer with it.
- **After the acknowledgment**: one line confirming it's on the record, linking the Profile. Nothing else — Setup is done.
