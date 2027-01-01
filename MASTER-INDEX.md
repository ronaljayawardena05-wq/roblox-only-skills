# Master Index

This index maps jobs to the pack's 29 rewritten skills. The source library had 319 curated skills; the new pack consolidates their overlapping job coverage into these units. See [SOURCE-MANIFEST.md](SOURCE-MANIFEST.md) for source sets and [LICENSES](LICENSES) for provenance and license cautions.

Each specialist now includes use/not-use boundaries, a sequenced procedure, concrete code/artifact patterns, source-backed numbers where found, failure symptoms and fixes, a finish checklist, and a per-skill source-file list. Numbers in the mapping below are not assumed defaults unless the source skill explicitly identifies them as starting guidance.

| # | Job | Skill | Main coverage |
|---:|---|---|---|
| 1 | Start and plan | [01-intake-planning](01-intake-planning/SKILL.md) | Brief, constraints, scope, acceptance, milestones |
| 2 | Design loop and progression | [02-game-design-progression](02-game-design-progression/SKILL.md) | Core loop, pacing, goals, strictly increasing station gates |
| 3 | Architecture | [03-project-architecture](03-project-architecture/SKILL.md) | Client/server placement, service/module seams, lifecycle |
| 4 | Luau | [04-strict-luau](04-strict-luau/SKILL.md) | `--!strict`, types, safe APIs, small modules |
| 5 | Simulator and economy | [05-simulator-economy](05-simulator-economy/SKILL.md) | Income, costs, offline cap, big-number display, server transactions |
| 6 | RNG and collection | [06-rng-collection-inventory](06-rng-collection-inventory/SKILL.md) | Weights, grants, duplicate rules, inventory integrity |
| 7 | Combat and feel | [07-combat-game-feel](07-combat-game-feel/SKILL.md) | Hit authority, cooldowns, feedback, combat state |
| 8 | Enemies | [08-enemies-npc-ai](08-enemies-npc-ai/SKILL.md) | NPC state, sensing, pathfinding, boss phases |
| 9 | World and maps | [09-world-level-design](09-world-level-design/SKILL.md) | Spatial flow, landmarks, encounter layout, streaming |
| 10 | VFX | [10-vfx-particles](10-vfx-particles/SKILL.md) | ParticleEmitter, Beam, Trail, flipbooks, pooling |
| 11 | Lighting | [11-lighting-atmosphere](11-lighting-atmosphere/SKILL.md) | Lighting tech, atmosphere, states, device readability |
| 12 | Blender art | [12-blender-modeling-materials](12-blender-modeling-materials/SKILL.md) | Stylized forms, mesh budgets, UV, palette, validation |
| 13 | Asset pipeline | [13-blender-export-assets](13-blender-export-assets/SKILL.md) | Stud scale, FBX settings, import, pivots, provenance |
| 14 | Animation | [14-animation-cinematics](14-animation-cinematics/SKILL.md) | Rig, animation states, timing, camera, cutscenes |
| 15 | Audio | [15-audio-sound](15-audio-sound/SKILL.md) | Mix hierarchy, spatial audio, music, SFX, asset checks |
| 16 | UI | [16-ui-design-implementation](16-ui-design-implementation/SKILL.md) | Responsive layout, hierarchy, components, state wiring |
| 17 | HUD and art | [17-hud-icons-store-art](17-hud-icons-store-art/SKILL.md) | HUD, icon readability, thumbnails, store-art workflow |
| 18 | Input and inclusion | [18-input-accessibility-localization](18-input-accessibility-localization/SKILL.md) | Cross-device controls, text, contrast, localization |
| 19 | Data | [19-data-saving-recovery](19-data-saving-recovery/SKILL.md) | DataStore lifecycle, retries, schema version, recovery |
| 20 | Security | [20-security-remotes](20-security-remotes/SKILL.md) | Validation, rate limits, ownership, abuse review |
| 21 | Multiplayer | [21-multiplayer-networking](21-multiplayer-networking/SKILL.md) | Replication, streaming, matchmaking, teleport safety |
| 22 | Performance | [22-performance-budget](22-performance-budget/SKILL.md) | 16.67 ms frame target, profiling, memory, draw cost |
| 23 | QA | [23-testing-playtest-qa](23-testing-playtest-qa/SKILL.md) | Unit/integration checks, Studio playtests, regressions |
| 24 | Analytics | [24-analytics-instrumentation](24-analytics-instrumentation/SKILL.md) | Event schemas, funnels, privacy, interpretation |
| 25 | Live ops | [25-liveops-community](25-liveops-community/SKILL.md) | Event calendar, operations, communication, rollback |
| 26 | Monetization | [26-monetization-compliance](26-monetization-compliance/SKILL.md) | Product flow, purchase receipts, fairness, policy review |
| 27 | Launch | [27-launch-publishing](27-launch-publishing/SKILL.md) | Readiness, metadata, access, explicit publish approval |
| 28 | Updates | [28-live-game-updates](28-live-game-updates/SKILL.md) | Compatibility, staged rollout, monitoring, rollback plan |
| 29 | Quality gate | [29-final-quality-gate](29-final-quality-gate/SKILL.md) | Integrated checklist and honest handoff |

## Upstream skill files by job

These are the local source files named inside each specialist’s `Source files used` section. They are attribution pointers, not copied dependencies; check the final section of the linked skill for the precise use and any date/verification warning.

| Job | Main source files |
|---|---|
| Intake and planning | `roblox-project-intake`, `create-roblox-game`, `roblox-game-development-lifecycle` |
| Game design and progression | `roblox-progression-design`, `roblox-incremental-game-design`, `roblox-quest-progression-systems`, `roblox-game-loop-design` |
| Project architecture | `roblox-luau-architecture`, `roblox-project-scaffold`, `roblox-server-authority` |
| Strict Luau | `roblox-modern-luau`, `roblox-luau`, `references/modern-luau-types.luau`, `references/server-service.luau` |
| Simulator economy | `roblox-simulator-economy`, `references/formulas.md`, `references/server-patterns.md`, `scripts/economy_math.luau`, `scripts/test_economy_math.luau` |
| RNG/collection | `roblox-rng-engineering`, `roblox-collection-systems`, `roblox-inventory-system`, `roblox-simulator-economy` |
| Combat/game feel | `roblox-combat-systems`, `roblox-anime-combat`, `roblox-animation-audio-feedback`, `roblox-secure-remotes` |
| Enemies/NPCs | `roblox-npcs`, `references/pathfinding-service-details.md`, `references/npc-behavior-patterns.md`, `references/modifiers-links-and-streaming.md`, `roblox-npc-and-boss-ai` |
| World/level design | `roblox-world-level-design`, `roblox-world-building`, `roblox-map-building` |
| VFX/particles | `roblox-vfx`, `references/particle-emitter-properties.md`, `references/shapes-flipbooks-and-advanced.md`, `roblox-vfx-animation` |
| Lighting/atmosphere | `roblox-lighting-atmosphere`, `roblox-performance-budget` |
| Blender modeling/materials | `roblox-blender-export`, `blender-modeling`, `blender-materials`, `blender-game-assets` |
| Blender export/assets | `roblox-blender-export`, `blender-export`, `blender-export-pipelines`, `roblox-asset-pipeline` |
| Animation/cinematics | `roblox-animation-production`, `roblox-animations`, `roblox-animation`, `roblox-animation-audio-feedback`, `roblox-vfx-animation`, `roblox-blender-export` |
| Audio/sound | `roblox-sound-design`, `roblox-sound-effects`, `roblox-sfx`, `roblox-animation-audio-feedback` |
| UI design/implementation | `roblox-user-interfaces`, `roblox-ui-layout`, `roblox-ui-mobile`, `roblox-ui-input`, `roblox-ui-implementation` |
| HUD/icons/store art | `roblox-ui-hud`, `roblox-ui-mobile`, `roblox-ui-art-pipeline`, `roblox-store-art-pack`, `roblox-blender-export`, `roblox-pitfalls` |
| Input/accessibility/localization | `roblox-input`, `roblox-input-and-controls`, `roblox-localization-accessibility`, `roblox-ui-mobile`, `roblox-ui-layout` |
| Data saving/recovery | `roblox-datastore-safety`, `roblox-player-data`, `roblox-persistence-engineering`, `roblox-save-chaos` |
| Security/remotes | `roblox-secure-remotes`, `roblox-networking`, `roblox-security-economy`, `roblox-remote-fuzz` |
| Multiplayer/networking | `roblox-networking`, `roblox-replication`, `roblox-streaming-safe`, `roblox-teleport-matchmaking`, `roblox-server-authority` |
| Performance | `roblox-performance-budget`, `roblox-performance-engineering`, `roblox-performance-audit`, `roblox-net-budget`, `roblox-ui-performance` |
| Testing/QA | `roblox-playtest-qa`, `roblox-testing`, `roblox-testing-and-ci`, `roblox-mobile-playtest`, `roblox-save-chaos` |
| Analytics | `roblox-analytics-instrumentation`, `roblox-analytics-liveops`, `roblox-analytics-retention`, `roblox-monetisation-liveops/references/measurement.md` |
| Live ops/community | `roblox-liveops-roadmap`, `roblox-analytics-liveops`, `roblox-monetisation-liveops/references/liveops.md`, `references/journeys.md`, `references/diagnosis.md` |
| Monetization | `roblox-monetisation-liveops`, `references/implementation.md`, `references/pricing.md`, `references/monetisation.md`, `references/evidence.md`, `roblox-player-data`, `roblox-purchase-check`, `roblox-monetization-compliance` |
| Launch/publishing | `roblox-release-check`, `roblox-release-operations`, `roblox-publish-checklist`, `roblox-publishing-discovery`, `roblox-release-automation` |
| Live game updates | `roblox-release-operations`, `roblox-release-automation`, `roblox-datastore-safety`, `roblox-save-chaos`, `roblox-liveops-roadmap` |
| Final quality gate | `roblox-playtest-qa`, `roblox-release-check`, `roblox-publish-checklist`, `roblox-security-economy`, `roblox-datastore-safety` |

## Game archetype routes

- **Simulator/tycoon:** 01, 02, 03, 04, 05, 06, 09, 16, 19, 20, 22, 23, 24, 26.
- **RNG/collection:** 02, 05, 06, 10, 15, 16, 17, 19, 20, 23, 24, 26.
- **Action/combat:** 03, 04, 07, 08, 09, 10, 11, 14, 15, 18, 20, 21, 22, 23.
- **Social/multiplayer:** 02, 03, 09, 16, 18, 19, 20, 21, 23, 24, 25, 26.
- **Any release or live change:** 01, 20, 22, 23, 27, 28, 29.

## Router rules

Start with root [SKILL.md](SKILL.md). Select by the requested job, not by filename similarity. If one change crosses a trust boundary, always add skills 03, 20, and 23 as relevant. If a change touches saved shape, add 19. If it changes visual or audio output, add the corresponding craft skill and a device playtest. Publication remains blocked until Ronal explicitly approves it.
