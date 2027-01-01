# Roblox Only Skills

**The only Roblox game making skills you will ever need.**

A merged, deduplicated, rewritten skill pack for AI coding agents (Codex, Claude Code, OpenCode, Cursor) covering the whole job of shipping a Roblox game, from planning and Luau to art, security, testing, and launch.

![MIT License](https://img.shields.io/badge/license-MIT-2ea44f?style=flat-square) ![29 skills](https://img.shields.io/badge/skills-29-6f42c1?style=flat-square) ![Agent agnostic](https://img.shields.io/badge/agents-agnostic-0969da?style=flat-square) ![Made for Roblox](https://img.shields.io/badge/made%20for-Roblox-111111?style=flat-square)

## Why this exists

Hundreds of overlapping public skills were consolidated into 29 deep, job-focused skills. Each one gives an agent a repeatable procedure, practical code or art patterns, source-backed numbers where available, failure fixes, and a finish checklist. The pack also carries Ronal's project rules: server authority, strict Luau, careful edits, explicit publishing approval, and honest playtest reporting.

## What is inside

### Plan and design

| Skill | Covers |
|---|---|
| [01 · Intake and planning](01-intake-planning/SKILL.md) | Turn a brief into scope, constraints, milestones, and acceptance checks. |
| [02 · Game design and progression](02-game-design-progression/SKILL.md) | Build the core loop, goals, pacing, and strictly increasing station gates. |
| [09 · World and level design](09-world-level-design/SKILL.md) | Shape routes, landmarks, encounters, and streaming-aware maps. |

### Code

| Skill | Covers |
|---|---|
| [03 · Project architecture](03-project-architecture/SKILL.md) | Place client and server responsibilities and define service boundaries. |
| [04 · Strict Luau](04-strict-luau/SKILL.md) | Use typed Luau, small modules, and safe Roblox APIs. |
| [20 · Security and remotes](20-security-remotes/SKILL.md) | Validate requests, rate-limit actions, and defend server-owned state. |
| [21 · Multiplayer networking](21-multiplayer-networking/SKILL.md) | Handle replication, streaming, matchmaking, and teleport safety. |
| [22 · Performance budgets](22-performance-budget/SKILL.md) | Profile frame time, memory, network, and rendering cost. |
| [23 · Testing and playtest QA](23-testing-playtest-qa/SKILL.md) | Plan checks, Studio playtests, regression coverage, and honest reports. |

### Art and feel

| Skill | Covers |
|---|---|
| [10 · VFX and particles](10-vfx-particles/SKILL.md) | Build readable, performant particle, beam, trail, and burst effects. |
| [11 · Lighting and atmosphere](11-lighting-atmosphere/SKILL.md) | Set lighting, mood, visibility, and device-aware scene states. |
| [12 · Blender modeling and materials](12-blender-modeling-materials/SKILL.md) | Model stylized game assets with useful topology, UVs, and materials. |
| [13 · Blender export and assets](13-blender-export-assets/SKILL.md) | Prepare scale, pivots, FBX export, import, and asset provenance. |
| [14 · Animation and cinematics](14-animation-cinematics/SKILL.md) | Build rigs, animation states, timing, camera work, and cutscenes. |
| [15 · Audio and sound](15-audio-sound/SKILL.md) | Design music, ambience, spatial sound, and gameplay feedback. |
| [16 · UI design and implementation](16-ui-design-implementation/SKILL.md) | Create responsive layouts, clear hierarchy, and wired interaction states. |
| [17 · HUD, icons, and store art](17-hud-icons-store-art/SKILL.md) | Design HUD elements, readable icons, thumbnails, and store artwork. |
| [18 · Input, accessibility, localization](18-input-accessibility-localization/SKILL.md) | Support devices, accessible communication, and translated UI. |

### Systems

| Skill | Covers |
|---|---|
| [05 · Simulator and economy](05-simulator-economy/SKILL.md) | Balance income and costs and process economy transactions on the server. |
| [06 · RNG, collection, inventory](06-rng-collection-inventory/SKILL.md) | Implement weighted rolls, grants, duplicate rules, and inventory integrity. |
| [07 · Combat and game feel](07-combat-game-feel/SKILL.md) | Validate hits and cooldowns and connect combat to player feedback. |
| [08 · Enemies and NPC AI](08-enemies-npc-ai/SKILL.md) | Build NPC states, sensing, pathfinding, and boss phases. |
| [19 · Data saving and recovery](19-data-saving-recovery/SKILL.md) | Save player data, migrate schemas, retry safely, and recover failures. |
| [24 · Analytics instrumentation](24-analytics-instrumentation/SKILL.md) | Define privacy-aware events, funnels, and useful interpretations. |
| [25 · Live ops and community](25-liveops-community/SKILL.md) | Plan events, operations, communication, and rollback paths. |
| [26 · Monetization and compliance](26-monetization-compliance/SKILL.md) | Implement purchase flows and review fairness and platform policies. |

### Shipping

| Skill | Covers |
|---|---|
| [27 · Launch and publishing](27-launch-publishing/SKILL.md) | Check release readiness, metadata, access, and explicit publish approval. |
| [28 · Live game updates](28-live-game-updates/SKILL.md) | Plan compatible updates, staged rollout, monitoring, and rollback. |
| [29 · Final quality gate](29-final-quality-gate/SKILL.md) | Run the integrated release checklist and prepare the handoff. |

## Install

Copy the complete `Roblox-Only-Skills` directory to the indicated skills folder. Keep the root `SKILL.md`, `MASTER-INDEX.md`, and numbered skill directories together. Choose a new folder name if the destination already exists; do not merge into another skill.

**Codex (global):** `%USERPROFILE%\.agents\skills\roblox-only-skills\`  
**OpenCode (global):** `%USERPROFILE%\.config\opencode\skills\roblox-only-skills\`  
**Claude Code (user):** `%USERPROFILE%\.claude\skills\roblox-only-skills\`  
**Cursor (project):** `<your-game-project>\.cursor\skills\roblox-only-skills\` (Cursor project skills live in the project; use the equivalent user skills location if configured by your Cursor version.)

PowerShell example for Codex, run from the directory containing the pack:

```powershell
$destination = Join-Path $env:USERPROFILE '.agents\skills\roblox-only-skills'
Copy-Item -LiteralPath '.\Roblox-Only-Skills' -Destination $destination -Recurse
```

## How an agent uses it

Start with the root [router](SKILL.md), follow its route into the [master index](MASTER-INDEX.md), then load the two to five specialist skills that match the task. Add architecture, security, data, and QA skills when the change crosses those boundaries. Finish with the quality gate for consequential work.

Example: a server-validated purchase flow routes to architecture, strict Luau, security/remotes, data saving, monetization, and QA. A source pattern used in the security skill validates the player and numeric request before changing state:

```lua
--!strict
local function isValidAmount(value: unknown): boolean
    return typeof(value) == "number"
        and value == value -- rejects NaN
        and value ~= math.huge
        and value ~= -math.huge
        and value >= 1
        and value % 1 == 0
end
```

The server must still check ownership, affordability, request frequency, and current game state before applying a transaction; client input alone never proves a purchase or reward is valid.

## Verification and credits

Roblox limits, quotas, APIs, and policy rules can change. Date-sensitive values and values without current official confirmation are marked **UNVERIFIED** in the skills; recheck them against current Roblox Creator Hub documentation before relying on them.

See [SOURCE-MANIFEST.md](SOURCE-MANIFEST.md) for upstream source attribution and [LICENSES](LICENSES) for known license details. Some upstream sources had no clear license; check before commercial reuse of material derived from those sources. The consolidated writing is available under the [MIT License](LICENSE).

**Author:** Ronal Jayawardena, AVARLEN.
