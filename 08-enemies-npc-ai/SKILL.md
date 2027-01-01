---
name: roblox-enemies-npc-ai
description: Build server-owned NPC sensing, state machines, navigation, boss phases, and predictable cleanup.
---

# Enemies and NPC AI

## Workflow
1. Define an explicit state model such as Idle, Patrol, Investigate, Chase, Attack, Recover, and Dead. Specify allowed transitions and termination.
2. Keep decision state and damage on the server. Send compact state/target identifiers to clients; do not stream a full decision tree through remotes.
3. Separate sensing, planning, movement, and attack. Use `PathfindingService` when navigation needs obstacle-aware paths; handle blocked paths, missing characters, and failed computations.
4. Throttle expensive sensing and path recalculation using measured scene needs. Do not run a path computation every frame.
5. Stop work and disconnect listeners when an NPC is removed. Handle streamed or destroyed targets without assuming an instance remains available.
6. Test stuck routes, target loss, crowding, respawn, path failure, and simultaneous NPC updates on the weakest supported device.

## State rule
Only one state owns movement/attack at a time. Transitions should cancel or supersede prior work, and yielded tasks must verify that their state generation is still current before applying results. Boss phases should be data-driven and telegraphed, with server validation at every damage step.

## When to use / when not to use
Use for hostile NPCs, bosses, patrols, target selection, aggro, pets following a player, or pathfinding stalls. Do not use expensive pathfinding for a pet that only needs a simple follow offset; do not run NPC decisions on a LocalScript. Static moving scenery does not need the full AI state machine.

## Ordered NPC procedure
1. **Inspect rig and world.** Read the model dimensions, Humanoid/root arrangement, collision, streaming settings, target space, doors/links, and existing ownership. Set Pathfinding agent dimensions to match the actual rig.
2. **Define states and ownership.** Use a state record such as Idle, Patrol, Chase, Attack, Stunned, Dead. Define transition guards (distance, LOS, health, timers), entry/exit actions, and cleanup. Server decides targets and damage; clients render animation/VFX.
3. **Choose sensing cost.** Define aggro range and line-of-sight raycast. For many NPCs, use spatial queries such as `workspace:GetPartBoundsInRadius()` and stagger scans rather than scanning every player on every Heartbeat.
4. **Compute paths safely.** Call `CreatePath` with radius/height/jump/climb/costs that match the rig. Wrap `ComputeAsync` with `pcall`, then require `Path.Status == Enum.PathStatus.Success`. Source gotcha: do not request routes over 3,000 studs; split long routes because no solver-timeout property exists on `Path`.
5. **Follow waypoints.** Process `Jump` and `Custom` waypoint actions explicitly. A `PathfindingLink` between two Attachments can represent a ladder, ledge, or teleporter. A `PathfindingModifier` part must be Anchored and non-colliding; material cost keys must match enum names exactly.
6. **Handle blockage and stuck state.** Listen to `path.Blocked` and recompute only if the blocked index is at/after the current waypoint. Pair each `Humanoid:MoveTo` with an explicit timeout and cancel on arrival, stop, or death. Source notes cite the built-in MoveToFinished timeout as 8 seconds; do not wait that long when combat needs faster reaction.
7. **Throttle updates.** Source notes suggest examples around 0.3–1.0 seconds and target displacement as recompute triggers; another source suggests 1–2 seconds. Treat both as tuning references, stagger agents, and measure in the actual NPC count. Pathfinding every frame is a known anti-pattern.
8. **Make boss phases visible.** Define phase thresholds and transitions in config. Source examples use 50% and 20% health as illustrative phase boundaries, not universal design rules. Telegraph new abilities before damage and synchronize phase VFX after server state changes.
9. **Own physics and cleanup.** For authoritative NPCs set server network ownership with `rootPart:SetNetworkOwner(nil)` where appropriate. Disconnect path/MoveTo/update connections on death/model removal; discard stale async results using a generation token.
10. **Stress and playtest.** Source AI guidance suggests 20–30 active NPCs as a starting cap; validate the actual intended count on target devices. Test blocked door, long route, target lost, respawn, streamed boundary, crowded path, and simultaneous abilities.

## Server path pattern
```luau
--!strict
local PathfindingService = game:GetService("PathfindingService")
local function computeWaypoints(startPosition: Vector3, goalPosition: Vector3): {PathWaypoint}?
	if (goalPosition - startPosition).Magnitude > 3000 then return nil end
	local path = PathfindingService:CreatePath({AgentRadius = 2, AgentHeight = 5, AgentCanJump = true})
	local ok = pcall(function()
		path:ComputeAsync(startPosition, goalPosition)
	end)
	if not ok or path.Status ~= Enum.PathStatus.Success then return nil end
	return path:GetWaypoints()
end
```
The sample dimensions are examples only and must be replaced with measured rig dimensions. Use this function on the server and do not call it per frame.

## Gotchas
| Symptom | Cause | Fix |
|---|---|---|
| NPC walks into a wall after path computed | Path became blocked or map changed | Check Blocked index against current waypoint and recompute selectively |
| NPC falls at streaming edge | Client owns physics or boundary instances are absent | Keep authoritative NPC network ownership server-side and test streamed transitions |
| NPC waits too long at a failed MoveTo | Built-in completion timeout is too slow for combat | Add a shorter project-tuned timeout and cancel stale movement |
| Doors cannot be planned through | Modifier/link config is wrong | Anchor/non-collide modifier, set PassThrough where intended, verify `Costs` spelling and links |
| Server spikes with many NPCs | Per-frame path requests and synchronized scans | Throttle, stagger, spatially filter, and measure worst case |
| Boss skips a phase | Health threshold crossed over a check | Evaluate all crossed phases in order and make transitions one-shot |
| Dead NPC keeps moving/attacking | Connections/tasks outlive rig | Cancel on death/removal and invalidate stale async callbacks |

## Before you finish
- [ ] Server owns target selection, AI state, damage, and rewards.
- [ ] Path agent dimensions match the rig; failures and blocked routes recover.
- [ ] Route length, update cadence, and active NPC count are measured/tuned.
- [ ] Boss attacks telegraph and phase boundaries handle skipped thresholds.
- [ ] Cleanup, streamed edges, and load with intended NPC count are playtested.

## Source files used
Adapted from `roblox-npcs/SKILL.md`, `references/pathfinding-service-details.md`, `references/npc-behavior-patterns.md`, `references/modifiers-links-and-streaming.md`, and `roblox-npc-and-boss-ai/SKILL.md`. Source location: `Roblox-AAA-Ultimate/skills`.
