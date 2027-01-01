---
name: roblox-final-quality-gate
description: Run a cross-discipline Roblox game quality gate and produce a truthful CHANGED/TESTED/NOT TESTED handoff.
---

# Final Quality Gate

## Checklist
- **Scope:** change matches the request; project evidence and assumptions are recorded.
- **Code:** Luau is strict where compatible; types and module boundaries are clear; diagnostics are addressed.
- **Authority/security:** server validates every valuable action; remotes reject malformed, repeated, stale, or unauthorized requests.
- **Progression/data:** every station gate strictly increases; saves and migrations are repeat-safe; no guessed IDs or prices.
- **Player experience:** map route, UI, input, readability, animation, VFX, lighting, and sound communicate the same state.
- **Assets:** source/license, dimensions, pivots, collision, textures, triangle count, and actual references are checked.
- **Performance:** repeatable worst case is measured on target hardware; 16.67 ms at 60 FPS is a source reference, not a promise.
- **Release:** policy and live configuration are checked; publish and irreversible actions have Ronal's explicit approval.
- **Playtest:** runtime path is observed in Studio with relevant clients/devices; console and saved results are checked.

## Report
```text
CHANGED
- What changed and where.
TESTED
- Exact commands, checks, Studio playtest setup, and observed outcomes.
NOT TESTED
- Missing checks, unavailable environment, and unresolved uncertainties.
```

Do not mark a box based on intent. If the work could not be playtested, state that plainly and give the user the shortest safe next check.

## When to use / when not to use
Use before handing off a feature, milestone, asset set, release candidate, or live update. Use only relevant discipline rows, but always inspect trust/data risks when valuable state or remotes are touched. Do not use this checklist as a substitute for actual tests or for Ronal’s approval. For documentation-only work, skip Roblox runtime playtest and say why.

## Ordered final review
1. **Scope and ownership.** Confirm requested outcome, changed paths/assets, owners, project instructions, and that no unrelated visual/system changes slipped in. If Ronal requested “visuals only,” verify no gameplay/code behavior changed.
2. **Luau and architecture.** For code changes, strict-check where toolchain supports it, read the full diff, verify API versions, module boundaries, cleanup, and no leaked `any`/secret. Existing conventions take precedence over introducing new syntax.
3. **Progression and economy.** Verify every station requirement is finite and strictly greater than its predecessor. Trace all currency/inventory writes to server-owned handlers, source/sinks to config, and purchase/reward grants to idempotent persistence.
4. **Security/networking.** Inventory remotes/ProximityPrompts/ClickDetectors. Validate type, range, ownership, current state, rate, and no-yield transaction. Confirm unreliable events carry only replaceable small cosmetics.
5. **Data.** Confirm `ready/locked/failed` distinction, session ownership, UpdateAsync transform purity/fencing, save cadence, shutdown, schema version, migration, receipt dedupe, and test store isolation.
6. **Player feel/art.** Check map route, UI safe-area/focus, icon silhouette, lighting fairness, animation marker timing, audio mix, VFX cleanup, and the actual camera/device. For Blender assets inspect scale, axes, pivots, normals, triangles, materials, and collision after import.
7. **Performance.** Use a baseline capture and device. Source 60 FPS/16.67 ms is a reference target, not a pass by itself. Inspect memory, overdraw, active NPCs, light/shadow cost, network and load. Report measured evidence only.
8. **Test.** Select the smallest relevant static/functional/integration/multiclient/device tests. Run the actual player flow in Studio if runtime code changed and Studio access exists. Review console and authoritative state. If unavailable, list it as `NOT TESTED`.
9. **Policy and release.** Verify current Creator Hub policy, asset rights, data readiness, purchase flows, audience and store claims. Publication, live settings, upload, deletion, and public communication require Ronal’s explicit OK.
10. **Handoff.** Report changed files, checks and observed results, gaps, unresolved assumptions, and the smallest next manual check. Never claim behavior you did not observe.

## Release blocking conditions
Mark `NOT READY` (not a percentage) if any high-consequence item is failed or unverified: client can grant/spend/damage; data can be lost/duped; purchase receipt can be acknowledged without durable grant; live/test stores can mix; schema rollback can erase data; an uploaded asset lacks rights/owner; supported input path cannot complete core action; or a public action has not been approved. Report the concrete evidence and next remediation.

## Evidence ledger
```markdown
Requirement:
Test method and environment:
Expected:
Observed:
Evidence path/log:
Status: PASS / FAIL / UNVERIFIED / NOT RUN
```
Use evidence that exists. A build result proves compilation only; a screenshot proves that one visible frame; a simulated fake store proves only its modeled failure cases.

## Common false passes
| False claim | What it actually proves | Missing evidence |
|---|---|---|
| “Luau built” | Syntax/type stage passed | Runtime logic, Studio hierarchy, replication, player flow |
| “Remote has a cooldown” | Some local guard exists | Server ownership, malformed inputs, race, replay, rate bucket |
| “DataStore call succeeded” | One request returned | Session lock, receipt idempotency, shutdown, future schema, recovery |
| “UI fits desktop” | One viewport looked acceptable | Notch, topbar, touch, keyboard, tablet, focus, localization |
| “Asset exported” | A file was written | Import orientation, scale, material, collision, ownership, live availability |
| “Event looked okay in Studio” | One local state rendered | Multi-server UTC, reconnect claims, expiry, analytics, live permission |

## Final checklist
- [ ] Scope, source evidence, and unknowns are explicit.
- [ ] Server owns truth; strict Luau/tool compatibility is respected.
- [ ] Every station requirement strictly increases.
- [ ] No unapproved deletion, publication, upload, paid action, or public change occurred.
- [ ] Runtime changes were playtested or the gap is explicit.
- [ ] Final response uses `CHANGED`, `TESTED`, and `NOT TESTED` without overstating evidence.

## Source files used
Consolidates checks from `roblox-playtest-qa/SKILL.md`, `roblox-release-check/SKILL.md`, `roblox-publish-checklist/SKILL.md`, `roblox-security-economy/SKILL.md`, `roblox-datastore-safety/SKILL.md`, and the pack-wide Ronal rules. Source location: `Roblox-AAA-Ultimate/skills`.
