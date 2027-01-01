---
name: roblox-world-level-design
description: Plan readable Roblox maps, route flow, landmarks, encounter spaces, and streaming-aware world content.
---

# World and Level Design

## Workflow
1. Establish player spawn, destination, routes, return paths, encounter zones, safe areas, and progression gates on a simple blockout.
2. Make the next useful destination readable through silhouette, color grouping, lighting, motion, and landmarks; verify from player camera height and approach angles.
3. Place gameplay before decoration. Check collision, jump/drive paths, sightlines, cover, spawn safety, and space for UI/camera behavior.
4. Add detail in hierarchy: primary forms first, navigational landmarks next, local dressing last. Remove detail that obscures the route or target.
5. If streaming is enabled, make each client interaction tolerate missing distant instances. Keep authoritative world state on the server and use stable IDs where appropriate.
6. Walk the map on supported device classes; profile dense views and test transitions between streamed areas.

## Review map
Capture a top-down route map and representative player views. For each landmark, record its purpose, approach direction, interaction, and visibility blockers. A map is not complete when it only looks good in an editor camera; routes, affordances, and collision must work in play.

## When to use / when not to use
Use for map blockout, hubs, zones, biomes, obbies, arenas, exploration, spawn design, objectives, sightlines, social spaces, and traversal. Use Blender/modeling skill for asset construction and lighting skill for mood. Do not add decoration before the player path works, or use text signs to compensate for an unreadable space.

## Ordered world-design procedure
1. **Set constraints.** Record map dimensions in studs, camera, player movement, supported platforms, streaming settings, target sight distance, and core loop. Identify spawn, goal, exits, return loop, safe area, and challenge area.
2. **Block out route.** Use simple anchored parts or terrain. Show spawn facing the first objective/landmark; make first useful action reachable within the source’s 10–30 second onboarding target. This is a source target, not a guaranteed retention rule; measure it in the playtest.
3. **Create spatial hierarchy.** Give zones distinct silhouettes and color identity. Use one or more landmarks visible from needed decision points. Important interactables must visually outrank decoration; enemies, pickups, and exits must stay readable at the intended range.
4. **Place gameplay beats.** Put objectives where players naturally look/move, rewards immediately after effort, shops near return points, social spaces where progress can be shown, and secrets off the onboarding path. Place bosses only after clear preparation cues.
5. **Check traversability.** Walk/run/jump/drive every route from actual player camera height. Verify ledges, collision, spawn overlap, camera clipping, route width, cover, line of sight, and vehicle turn space. Keep a backup route if a one-way drop can strand players.
6. **Tune for multiplayer.** Check congestion at spawn, shared interaction ownership, enemy aggro overlap, and visibility when other avatars stand at the objective. Separate social loitering from critical traversal when needed.
7. **Design for streaming.** Stage distant content and handle missing client-side instances. Keep critical objectives and their prompts consistent when streamed out/in. Test crossings at boundaries; avoid local-only assumptions for server-owned progress.
8. **Add detail by priority.** Build primary forms, navigation cues, then local dressing. Avoid dense prop clusters in the first playable area. Reduce transparent layers, physics clutter, heavy lights, and long-view detail after profiling.
9. **Playtest and revise.** Use Studio Play mode and actual player navigation. Record time-to-first-action, wrong turns, skipped objectives, collisions, and performance in the worst camera view.

## Route measurement table
Use one row per decision point:

| Point | Player sees | Intended action | Landmark/cue | Alternate route | Failure recovery |
|---|---|---|---|---|---|
| Spawn | First objective and safe space | Reach first interactable | Silhouette + color/light | Return path | Respawn/reset route |
| Gate | Requirement and next goal | Earn or unlock | Visible future zone | Side activity | Explain unmet requirement |
| Reward | Reward and route back | Claim/continue | Shape and sound | Social display | Server-confirmed retry |

## Pitfalls
| Symptom | Cause | Fix |
|---|---|---|
| Players wander at spawn | Spawn faces scenery or landmarks compete | Rotate/reframe spawn; simplify competing silhouettes |
| Objective disappears in crowd | Placement and sightline only tested empty | Test with multiple avatars and reserve a clear interaction view |
| Player reaches a dead end | Shortcut/drop lacked return plan | Add loopback, safe respawn, or explicit one-way warning |
| Map feels like a corridor of signs | Spatial cues do not communicate goal | Use shape, color, lighting, motion, and landmark alignment |
| Distant zone breaks client logic | Assumed streamed instance exists | Use server-owned state/stable identifiers and test stream-in/out |
| First area performs badly | Too many props, lights, particles, or physics objects | Profile worst view and simplify in order of measured cost |

## Before you finish
- [ ] Spawn-to-first-action route is readable and observed in playtest.
- [ ] Every zone has a purpose, landmark identity, and route/recovery.
- [ ] Objective, enemy, pickup, and exit visibility survives the device floor.
- [ ] Collision and multiplayer congestion were checked from player view.
- [ ] Streaming and worst-view performance risks are recorded.

## Source files used
Adapted from `roblox-world-level-design/SKILL.md`, `roblox-world-building/SKILL.md`, and `roblox-map-building/SKILL.md`. Source location: `Roblox-AAA-Ultimate/skills`.

## Additional layout checks
For repeated structures, test navigation with collision and camera enabled rather than judging only a top-down blockout. Keep decorative collision disabled only if the player camera and traversal do not need it; source Blender/import notes warn that default camera behavior may ignore non-colliding parts. Do not use `CanCollide = false` on a wall/ceiling/stair solely as an optimization without a player-camera test. Reserve a clear path to the first objective and test it with at least one other avatar present; use any player-count beyond that only when the project's actual server target is known.
