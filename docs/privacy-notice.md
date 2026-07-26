# Privacy notice

Plain facts about where your data goes when you use this workspace. One screen; the Setup Interview links here and asks you to acknowledge it in one line.

## What this workspace holds

- Client records hold coaching context only, by contract: first name + last initial, Programs, Sessions, Homework, Metrics, and the personal color that makes a Client feel remembered. No contact details, no billing, no medical records — the record contract ([clients/CONTEXT.md](../clients/CONTEXT.md)) keeps those out even when a note volunteers them.
- Your Coach Profile — certifications, methodology, equipment, working hours, preferences — is a single file at the workspace root, on your machine.

## Where it goes

- Talking to the Assistant sends what the Assistant reads to the AI provider behind your harness — Anthropic, OpenAI, Google, xAI, whichever runs the model you subscribe to. Ask about a Client and that Client's record rides along in the conversation. That is how every AI assistant works, and it happens under your provider's terms, not this product's.
- Nothing else transmits anything. This workspace is plain files: no server behind it, no telemetry, no account, and it never contacts anyone on its own.

## What keeps exposure small

- Data minimalism is the default: the system records the minimum coaching context it needs and refuses whole categories — contact, billing, medical — outright.
- Git can't publish what it can't see: real Client folders and your Coach Profile are gitignored, so pushing your copy to GitHub ships neither. The fictional `demo-` Clients are committed on purpose. One tracked exception: `schedule.md` — once your real week replaces the demo Schedule, its rows (Client name slugs and Session times) sit in git like any tracked file, so if you push your copy anywhere, make it private.
- The judgment that remains is yours: don't put in a record what you wouldn't put in a conversation with your AI provider.

## The acknowledgment

The Setup Interview ends by asking you to acknowledge this notice in one line. It lands, dated, in your Coach Profile — a record that you read it, nothing more. No feature locks without it, and once it's on the record nobody asks again.
