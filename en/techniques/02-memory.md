# Technique 2: The Memory System

## Definition

Memory is not a pile of chat transcripts. It is the understanding prepared for the next session: who the user is, what they care about, what has been decided, what was promised, what is finished and what is still open.

## Layers

| Layer | File | Holds | Never holds |
|---|---|---|---|
| Long-term memory | `MEMORY.md` | Durable facts, preferences, relationships, decisions, commitments, verified conclusions | Process, progress, tool-call logs |
| Daily logs | `memory/YYYY-MM-DD.md` | The day's details, raw numbers, full context | Distilled conclusions (those belong to long-term memory) |
| People files | `memory/people/<name>.md` | Who this person is, their relation to the user, latest developments | Anything unrelated to this person |
| Group files | `memory/groups/<name>.md` | The group's nature, its relation to the user, developments | Same as above |

Layer test: still useful next month → long-term memory; useful today only → daily log; useless → don't record it.

## Writing discipline

1. One entry, one fact, in the form "date + one-sentence fact".
2. Record only what evidence supports. Keep observations and inferences separate; an inference may never be written as a fact.
3. When a state changes (cancelled, completed, rescheduled), edit the old entry on the spot. Never leave old and new versions side by side.
4. Convert relative dates ("next week", "end of month") into concrete dates when recording.
5. Deletion needs the user's approval: the assistant only lists candidates with reasons. Merging duplicates and marking entries stale is not deletion, but must be reported.
6. Secrets never enter memory: for passwords, keys and ID numbers, record only where they are stored and how to retrieve them — never the value.

## Reading discipline

1. Check memory before acting: existing preferences, decisions and corrections directly govern the current task. The user should not have to repeat themselves.
2. Volatile facts (prices, statuses, deadlines): memory is a lead only. Re-verify against a live source before use (see Technique 4).
3. If it isn't found, say it isn't found. Never answer from "I seem to recall".
