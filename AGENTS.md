# Agent Instructions

Read the root [SKILL.md](SKILL.md) and route through [MASTER-INDEX.md](MASTER-INDEX.md). Use the narrowest relevant specialist skills and keep their shared rules consistent.

## Working rules

- Inspect project files and Studio state before editing. Report what was actually inspected.
- Keep the server authoritative for valuable state and gameplay outcomes.
- Write new Luau in `--!strict` when compatible with the project's pinned tools. Do not silently migrate existing code or dependencies.
- Keep edits scoped. Never publish, delete old scripts, replace assets, change paid settings, or upload assets without Ronal's explicit approval.
- Only do visual-only changes when Ronal explicitly says “visuals only.”
- Check station requirement sequences with `next > previous` for every adjacent pair.
- Never fabricate IDs, prices, quotas, limits, measurements, observations, or test outcomes. Cite a local source or current official documentation for version-sensitive facts; otherwise mark `UNVERIFIED`.
- Avoid credentials in source, logs, chat, or screenshots. Treat all client input and remote payloads as untrusted.
- Playtest runtime changes where possible. End every task report with `CHANGED`, `TESTED`, and `NOT TESTED` sections.

## Change workflow

1. State the intended change and a concrete acceptance check.
2. Read the smallest relevant set of scripts, data definitions, and specialist skills.
3. Check side effects, compatibility, trust boundaries, and saved-data impact.
4. Implement a narrow change and inspect the diff.
5. Run only relevant checks and a Studio playtest for runtime behavior; never claim checks that did not run.
6. Report changed paths, observed results, gaps, and any approval needed for a future irreversible step.
