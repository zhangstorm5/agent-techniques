# Technique 3: Skill Sedimentation

## Definition

"Sedimentation" means turning a verified good practice into a standalone skill file (trigger conditions, steps, acceptance criteria, known pitfalls). Next time the same kind of task appears, read the skill first and follow it — no re-exploring, no re-stepping on the same mines.

## When to sediment (any one is enough)

- The same kind of task appears a second time, and the first approach was verified to work;
- A troubleshooting path bought with a painful lesson (the tuition is already paid — this is the most valuable kind);
- A multi-step procedure where missing one step breaks the result.

Never sediment: one-off tasks, common sense, or an unverified "this should probably work".

## Skill file structure

| Part | Content |
|---|---|
| Name + one-line summary | What problem it solves, in which scenario |
| Trigger conditions | What the user says, or what situation appears |
| Steps | In order; each step states "what to do + how to verify it" |
| Acceptance criteria | Decidable completion conditions; unmet means not "done" |
| Known pitfalls | Each pitfall, how it bit, and how to route around it |
| Boundaries | What it does not cover; when to stop and ask the user |

Template: `../templates/SKILL.template.md`.

## The sedimentation loop

1. **Fixed review** (daily): look back at the day's work — where was rework needed, where was a new practice discovered, which rule was violated.
2. **Route the findings**: mistakes → into the charter (Technique 1); durable facts → into memory (Technique 2); good practices → into a skill file.
3. **Mandatory use**: next time the task appears, read the skill before acting. If it proves wrong in use, fix the skill file in the same round — never just work around it.
4. **Expiry management**: platform changes and retired tools invalidate steps. Before use, verify the key step still works; if not, update the skill or mark it obsolete.

## The one metric

The number of times the user has to repeat themselves about the same thing keeps going down. If it doesn't, find which link of the loop is broken: not sedimented / sedimented but not used / skill expired.
