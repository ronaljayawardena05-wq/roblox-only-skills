---
name: ronal-roblox-only
description: Master router for designing, building, testing, securing, art-directing, and operating Roblox games with Ronal's project-safety rules.
---

# Roblox Game Making — Master Router

Use this pack as the complete task map. Read only the specialist skill(s) for the task, then the final quality gate for consequential changes. For work spanning systems, route to each affected area; do not create duplicate parallel implementations.

## Non-negotiable project rules

1. **Server owns truth.** Clients may request actions and predict presentation; the server validates and owns currency, inventory, damage, progression, purchases, and saved state.
2. **Use strict Luau for new code** when the project's toolchain supports it. Match the existing project's conventions when changing existing code; do not convert a whole project without authorization.
3. **Never invent asset IDs, prices, quotas, player counts, test results, or project facts.** Read the project or current official docs; label unresolved claims `UNVERIFIED`.
4. **Never publish or delete old scripts without Ronal's explicit OK.** Inspect and preserve existing work; make narrow, reversible changes.
5. **Change visuals only when Ronal says “visuals only.”** Otherwise keep scope aligned to his request and do not silently redesign.
6. **Every station requirement must be strictly increasing.** When implementing station/upgrade requirements, assert each next requirement is greater than the prior one; reject duplicates or decreases.
7. **Playtest and report exactly under `CHANGED`, `TESTED`, and `NOT TESTED`.** Do not describe an unrun check as tested.
8. Confirm before irreversible, paid, public, or account-changing actions. A local build or tool call is not permission to upload, publish, spend, or replace assets.

## Route by job

| Task | Skill |
|---|---|
| Intake, constraints, milestones | [01-intake-planning/SKILL.md](01-intake-planning/SKILL.md) |
| Core loop, progression, station requirements | [02-game-design-progression/SKILL.md](02-game-design-progression/SKILL.md) |
| Service boundaries and project structure | [03-project-architecture/SKILL.md](03-project-architecture/SKILL.md) |
| Strict Luau, types, refactors | [04-strict-luau/SKILL.md](04-strict-luau/SKILL.md) |
| Simulator math and economy | [05-simulator-economy/SKILL.md](05-simulator-economy/SKILL.md) |
| RNG, collectibles, inventory | [06-rng-collection-inventory/SKILL.md](06-rng-collection-inventory/SKILL.md) |
| Combat, hit validation, feel | [07-combat-game-feel/SKILL.md](07-combat-game-feel/SKILL.md) |
| Enemies, bosses, navigation | [08-enemies-npc-ai/SKILL.md](08-enemies-npc-ai/SKILL.md) |
| Maps, routes, landmarks | [09-world-level-design/SKILL.md](09-world-level-design/SKILL.md) |
| Particles, beams, trails, bursts | [10-vfx-particles/SKILL.md](10-vfx-particles/SKILL.md) |
| Roblox lighting and atmosphere | [11-lighting-atmosphere/SKILL.md](11-lighting-atmosphere/SKILL.md) |
| Blender modeling, materials, budgets | [12-blender-modeling-materials/SKILL.md](12-blender-modeling-materials/SKILL.md) |
| Export, import, pivots, assets | [13-blender-export-assets/SKILL.md](13-blender-export-assets/SKILL.md) |
| Rigging, animation, camera, cutscenes | [14-animation-cinematics/SKILL.md](14-animation-cinematics/SKILL.md) |
| Music, ambience, SFX | [15-audio-sound/SKILL.md](15-audio-sound/SKILL.md) |
| Menus, layout, interaction UI | [16-ui-design-implementation/SKILL.md](16-ui-design-implementation/SKILL.md) |
| HUD, icons, thumbnails, store art | [17-hud-icons-store-art/SKILL.md](17-hud-icons-store-art/SKILL.md) |
| Input, accessibility, localization | [18-input-accessibility-localization/SKILL.md](18-input-accessibility-localization/SKILL.md) |
| Persistence, migrations, recovery | [19-data-saving-recovery/SKILL.md](19-data-saving-recovery/SKILL.md) |
| Trust boundaries, remotes, exploits | [20-security-remotes/SKILL.md](20-security-remotes/SKILL.md) |
| Replication, matchmaking, multiplayer | [21-multiplayer-networking/SKILL.md](21-multiplayer-networking/SKILL.md) |
| Frame, memory, network budgets | [22-performance-budget/SKILL.md](22-performance-budget/SKILL.md) |
| Test design, Studio playtests, QA | [23-testing-playtest-qa/SKILL.md](23-testing-playtest-qa/SKILL.md) |
| Events, funnels, telemetry | [24-analytics-instrumentation/SKILL.md](24-analytics-instrumentation/SKILL.md) |
| Live operations, community, cadence | [25-liveops-community/SKILL.md](25-liveops-community/SKILL.md) |
| Offers, purchases, policy checks | [26-monetization-compliance/SKILL.md](26-monetization-compliance/SKILL.md) |
| Release readiness and publishing | [27-launch-publishing/SKILL.md](27-launch-publishing/SKILL.md) |
| Safe updates and rollback | [28-live-game-updates/SKILL.md](28-live-game-updates/SKILL.md) |
| Final review and handoff | [29-final-quality-gate/SKILL.md](29-final-quality-gate/SKILL.md) |

## Execution protocol

1. Inspect the target place/project, relevant scripts, existing conventions, and current tool/API versions before proposing edits.
2. Identify the smallest applicable skills in [MASTER-INDEX.md](MASTER-INDEX.md); separate requested scope from optional recommendations.
3. Write an acceptance check before implementation. Use source-backed values and explicit units; mark any unconfirmed values `UNVERIFIED`.
4. Implement the narrowest change. Preserve old scripts and assets; ask before deletion, replacement, upload, or publication.
5. Run the smallest meaningful local check, then playtest when the change affects runtime behavior. If Studio is unavailable, state that clearly.
6. Handoff with `CHANGED`, `TESTED`, `NOT TESTED`, and any user decision needed.
