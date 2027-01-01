---
name: roblox-performance-budget
description: Measure and improve Roblox frame time, memory, load, networking, particles, and UI performance.
---

# Performance Budget

## When to use / when not to use
Use when FPS/stutter, load time, memory, battery, network traffic, NPC count, UI/rendering cost, or a new expensive feature is in question. Do not optimize a hypothetical bottleneck before measuring, and do not claim a change is faster unless the same repeatable capture shows it.

## Ordered measurement procedure
1. **Set the budget.** Record target device class, scene, target FPS, max memory/load time from project requirements, server/player load, and worst action. If no product target is given, mark it `UNVERIFIED` rather than inventing a memory/device cap.
2. **Reproduce on floor device.** Use the weakest supported device/preset and the densest real player view. Source says Roblox defaults to 60 FPS, which is a 16.67 ms frame; it also cites server heartbeat at 60 FPS. Treat those as source-reported default references, not guarantees for all platforms.
3. **Capture the bottleneck.** Open MicroProfiler/Developer Console Stats, reproduce and capture a 5-second worst-case window (source workflow). Note whether cost is render, physics, script, server heartbeat, network, or memory. Use `Shift+Ctrl+F1` to `F5` source notes for debug stats overlays if available in the installed Studio build.
4. **Inspect one layer at a time.** Check view instance density, texture memory/load, transparency overdraw, dynamic lights, physics/constraints, active Humanoids/pathfinding, event connections, large tables/strings, replication bytes, and DataStore calls in hot paths.
5. **Choose smallest measured fix.** Cache descendant lists instead of scanning every frame; stagger NPC updates; reduce simultaneous transparent sprites/large light ranges; stream distant content when suitable; cache formatted UI text. Do not merge meshes/parts unless the measured bottleneck is addressed and collision/triangle cost is checked.
6. **Change one variable.** Keep before state/capture. Implement one targeted change; rerun same camera, scene, player count, graphics setting, and duration. If the bottleneck bar does not move, revert or explain why it is still required.
7. **Check memory over time.** Compare instance/connection/memory counts at start and after a repeatable session. Rising count points to leaks or unbounded cache; a single snapshot cannot prove stability.
8. **Build regression scene.** Source suggests a fixed camera and scripted 20-second run with the same capture. Keep the setup repeatable, but do not treat that 20 seconds as a platform benchmark.
9. **Review server independently.** Client FPS does not prove server health. Inspect heartbeat, script time, physics, queueing, and remote fan-out separately.
10. **Monitor after approved release.** Use Creator Dashboard trends after an authorized release; distinguish actual observed live stats from local estimates.

## Measurement snippet
```luau
--!strict
local Stats = game:GetService("Stats")
local RunService = game:GetService("RunService")
local elapsed = 0
local frames = 0
local started = os.clock()
local connection: RBXScriptConnection?
connection = RunService.RenderStepped:Connect(function(deltaTime)
	elapsed += deltaTime
	frames += 1
	if os.clock() - started >= 5 then
		if connection then connection:Disconnect() end
		print(string.format("avg %.2f ms/frame, %.1f FPS", elapsed / frames * 1000, frames / elapsed))
		print(string.format("client memory %.0f MB", Stats:GetTotalMemoryUsageMb()))
	end
end)
```
This is an in-client sample, not a profiler replacement; run it in a stable test scenario and compare equivalent runs. Do not run on the server as written because `RenderStepped` is client-only.

## Source-backed cost signals
- **Frame:** 60 FPS corresponds to 16.67 ms; source notes say a server step over this is a server issue.
- **Transparency:** many large transparent layers/particle sprites stacked in front of the camera create fill-rate cost.
- **Lighting:** Future/Realistic local shadows are heavier; ShadowMap/Soft is a common lower-cost alternative. Profile both, don’t assume.
- **Meshes/unions:** triangle count, skinning, and collision may exceed cost of original parts. Measure, then compare.
- **Humanoids:** many active NPC Humanoids and per-frame pathfinding can be expensive; NPC source offers 20–30 active as initial test range, not a universal safe cap.
- **Network:** server-to-client broadcast cost scales with payload bytes × recipients. Measure bytes/frequency and filter interest.
- **DataStore:** never call per click/tick; save dirty state on deliberate cadence and leave/shutdown.

## Pitfalls
| Symptom | Cause | Fix |
|---|---|---|
| FPS drops while server metrics look normal | Client rendering/fill-rate cost | Profile render/overdraw, lights, textures, and device quality |
| FPS fine but actions arrive late | Server step/remote queue/bandwidth | Inspect server heartbeat and remote frequency/bytes |
| 10-minute session degrades | Connection/instance/cache leak | Count lifecycle resources over time and clean them on leave |
| Union made frame worse | Triangle/collision cost rose | Compare evaluated triangles, collision, and profile against original |
| “Optimized” code has no effect | Wrong bar was targeted | Revert; change the measured bottleneck only |
| Mobile crashes despite good FPS | Memory pressure was ignored | Track total memory and streaming/texture footprint on floor device |

## Before you finish
- [ ] Baseline and result use the same repeatable scene/device/settings.
- [ ] Client, server, memory, and network are not conflated.
- [ ] Bottleneck is identified by a capture before code is changed.
- [ ] Improvement is measured; unrun device/scenario is marked `NOT TESTED`.
- [ ] Project budgets are sourced from requirements, not invented.

## Source files used
Adapted from `roblox-performance-budget/SKILL.md`, `roblox-performance-engineering/SKILL.md`, `roblox-performance-audit/SKILL.md`, `roblox-net-budget/SKILL.md`, and `roblox-ui-performance/SKILL.md`. Source location: `Roblox-AAA-Ultimate/skills`.

## Workflow
1. Name target device, scene, workload, and the symptom. Write a measurable budget using project requirements rather than assumptions.
2. Source notes use 60 FPS as the default target, equivalent to a 16.67 ms frame, and describe server heartbeat at 60 FPS. Confirm current platform behavior and project target.
3. Capture Studio Stats and MicroProfiler during the worst repeatable moment. Source workflow suggests a 5-second capture window; compare the same scenario before and after.
4. Check client render/fill rate, physics, instance count, memory, server step, network traffic, and load separately. Avoid blaming a server issue on client FPS.
5. Inspect large transparent layers, dynamic lights, particle overdraw, excessive listeners, repeated allocations, and DataStore calls in hot paths.
6. Change one measured bottleneck, repeat the capture, and run a regression scenario. Test the lowest supported device, not only the editor workstation.

## Report
Record device, scene, tool, capture duration, baseline/result, and remaining constraint. Do not claim an improvement without comparable measurements. A union or mesh is not automatically cheaper than the parts it replaces.
