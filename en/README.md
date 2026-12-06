# agent-techniques

A method skeleton for giving an AI assistant rules, a memory, and reusable skills. Sanitized templates only — no real configuration.

中文版：[../README.md](../README.md)

## The problems it solves

- The same correction gets repeated, and the assistant makes the same mistake again;
- The assistant says "confirmed" or "done" without actually checking or doing it;
- Hard-won know-how is lost when the session ends.

## Skeleton overview

| Piece | Purpose | File |
|---|---|---|
| Charter | Write your requirements into a file as binding rules, loaded every session | [techniques/01-charter.md](techniques/01-charter.md) |
| Memory | Layered records: long-term facts / daily logs / people files | [techniques/02-memory.md](techniques/02-memory.md) |
| Skill sedimentation | Turn repeated work into reusable skill files | [techniques/03-skill-sedimentation.md](techniques/03-skill-sedimentation.md) |
| Verification discipline | A conclusion may never be stronger than its evidence | [techniques/04-verification.md](techniques/04-verification.md) |

## File list

- `en/techniques/`: the four methods in skeleton form (definition, structure, rules, acceptance criteria)
- `en/templates/`: five blank templates (charter / long-term memory / skill / daily log / person)
- Chinese originals live at the repo root (`../techniques/`, `../templates/`)
- `.gitignore` at the root excludes real configuration files

## Getting started

1. `templates/AGENTS.template.md` → rename to `AGENTS.md`, replace the placeholders with your own, put it at your workspace root;
2. `templates/MEMORY.template.md` → start your long-term memory file empty and grow it in use;
3. Run a fixed review rhythm: mistakes → into the charter; good practices → into skills;
4. After a month, check one metric: is the number of times you repeat yourself going down?

## Safety rule

A real, in-use `AGENTS.md` / `MEMORY.md` contains accounts, assets, business parameters and personal information. **Never publish those.** This repo contains only the method skeleton.

## License

MIT.
