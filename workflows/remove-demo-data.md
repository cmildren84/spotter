# Remove demo data

The going-live ritual: one confirmed action clears every shipped Demo Client and the demo Schedule, and the workspace is clean for real use. The demo content exists so a fresh install demonstrates itself; when the demonstration is done — "we're going live", "clear out the demo clients", "remove the demo data" — this contract removes all of it in one pass. It is the only ritual that deletes, so it is the only ritual where the confirmation is the contract: show what will go, get one yes, then clear it.

## What counts as demo data

Everything that carries the `demo-` mark, plus the two things that exist only to describe it:

- **Every `clients/demo-*/` folder**, whole — identity file, Program, journal, Metrics, nutrition, `scans/` originals, all of it. Ten ship; whatever `demo-` folders exist at run time are the set.
- **Every demo row in [`schedule.md`](../schedule.md)** — any row, in either table, whose Client cell points at a `clients/demo-*/` folder.
- **The demo-seed disclaimer line** in `schedule.md` — the italic line above the tables noting the rows are seeds. With the seeds gone it has nothing left to disclaim.
- **`docs/demo-data.md`** — the Demo Client fixture matrix and disclaimer (named here in plain text: this contract outlives the file it removes). Every line of it describes content this ritual removes, so it goes too; a kept copy would be a page of dead links.

Nothing else is demo data. Real Client folders, [`clients/CONTEXT.md`](../clients/CONTEXT.md), real Schedule rows, the Specialists, the Workflow contracts, [`docs/user-guide.md`](../docs/user-guide.md), the privacy notice, [`AGENTS.md`](../AGENTS.md), and the Coach Profile are not demo data and never move here — however the ask is worded.

## The one confirmation

The ask is never the confirmation, even an emphatic one — deletion has no undo, so the yes always follows the list:

1. Take stock: the `demo-` folders present, the demo rows in each `schedule.md` table, the disclaimer line, `docs/demo-data.md`.
2. Show the Coach exactly what will go — the Client names, the row count per table, the disclaimer line, `docs/demo-data.md` — and ask for one confirmation, plainly. Nothing else rides along: no other questions, no other offers.
3. **While the confirmation is open, nothing is deleted.** A no, a maybe, or a changed subject leaves the workspace byte-for-byte untouched.

## The removal pass

On the Coach's yes, one pass, complete:

- Delete every `clients/demo-*/` folder and `docs/demo-data.md`.
- Clear the demo rows from `schedule.md` under the Schedule maintenance contract's table rules ([schedule-maintenance.md](schedule-maintenance.md)). Both tables keep their skeletons — never drop a table header. The Recurring week table keeps its header even when emptied. Once the Dated exceptions table's last demo row is gone it returns to the shipped empty shape exactly: the `| Date | Client | Change |` header and its `| --- | --- | --- |` separator, then a blank line, then the standalone italic line `*No exceptions on record.*` on its own line below the table — the placeholder is never a table row (never `| *No exceptions on record.* | | |`). Real rows — a Client already onboarded, a name still plain text — stay exactly where they are, and the disclaimer line above the tables goes.
- Touch nothing else: no other file changes anywhere, and the removal writes no new records — it only takes away.

## Response shape

- The receipt: header `Demo data removed`, then what went — the Demo Clients by name, the Schedule rows as a count per table, the disclaimer line, `docs/demo-data.md` — with a link to [`schedule.md`](../schedule.md), the one surviving file the pass edited. Removed files are named as plain text, never linked: a link to a deleted file would be born broken.
- One closing line of orientation, not ceremony: the workspace is ready for real Clients, and the Onboard ritual brings the first one in. Nothing about the guide, the rituals, or the Specialists changed — only the practice roster did.
- **Run again with nothing left**: when no `demo-` folder remains and `schedule.md` carries no demo row, say so plainly — the demo data is already gone, nothing to remove — with zero writes and no confirmation asked. There is nothing to confirm.
