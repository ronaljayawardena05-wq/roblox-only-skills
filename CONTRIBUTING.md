# Contributing

Suggestions and corrections are welcome. Open an issue or pull request that explains the Roblox game-making job the change improves, the source evidence behind technical claims, and the expected agent outcome.

## Proposing a skill

1. Search the [master index](MASTER-INDEX.md) and existing skills first. Extend or merge an existing job when that avoids duplicate coverage.
2. Propose a new skill only for a distinct, recurring job in Roblox game development. Include its intended users and why current skills do not cover it.
3. Keep the skill focused, procedural, and independently usable. Prefer a few deep skills over a collection of shallow variants.
4. Add its route to the root `SKILL.md` and its task mapping to `MASTER-INDEX.md`. Keep the router and index links valid.
5. Update `SOURCE-MANIFEST.md` and `LICENSES` for every upstream source whose material is used. Do not paste substantial upstream text without permission and compatible licensing.

## Required skill format

Every proposed `SKILL.md` must have valid YAML frontmatter (`name` and `description`) and these sections:

- **When to use / when not to use**
- **Procedure**, as numbered steps in the order the agent should follow, including decision points
- **Code or artifact patterns**, with real Luau, Roblox, or Blender examples relevant to the job
- **Numbers and limits**, with units and source context
- **Pitfalls**, each explaining symptom, cause, and fix
- **Before you finish**, a short checklist
- **Source files used**, with precise paths and any caveats

Verify every technical number against an identifiable source or label it **UNVERIFIED**. Never invent asset IDs, prices, quotas, limits, player counts, measurements, or test results. Date-sensitive Roblox values must be checked against current official documentation before being presented as current.

## Project rules

Keep server-owned state authoritative, use strict Luau for compatible new code, preserve existing work, and never publish or delete old scripts without Ronal's explicit approval. Change visuals only when Ronal requests visuals only. Station requirements must strictly increase. Report `CHANGED`, `TESTED`, and `NOT TESTED` accurately.
