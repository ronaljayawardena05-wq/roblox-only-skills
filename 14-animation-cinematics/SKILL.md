---
name: roblox-animation-cinematics
description: Plan Roblox rigging, animation states, combat timing, camera work, and cutscenes.
---

# Animation and Cinematics

## When to use / when not to use
Use for player/NPC animation, rigs, attack clips, locomotion, animation markers, camera motion, emotes, and cutscenes. Use the VFX skill for particle design and audio skill for sound mixing, while coordinating cues through shared event names. Do not drive server damage from a client marker, and do not hand-rig a standard avatar if supported Avatar Setup can safely do it. Do not replace published animations or upload new ones without explicit approval.

## Ordered animation procedure
1. **Identify rig and constraints.** Inspect R6/R15/custom rig, joint names, AnimationController/Humanoid, scale, root, attachments, current animation state machine, and actual character in the place. Confirm who owns the rig and whether it may be edited.
2. **Write a motion brief.** State gameplay purpose, start/end pose, direction, root displacement, duration from design, cancel/blend rules, camera distance, and required marker names. Duration is not a universal fixed number; measure it to game feel and movement speed.
3. **Prepare rig in Blender/Studio.** For Roblox avatar/rig export, source notes require frozen joint transforms (scale 1,1,1; rotation 0,0,0), root at origin, maximum 4 bone influences per vertex, and no root influence. Confirm current Avatar/animation importer rules before delivery.
4. **Animate readable silhouette.** Block key poses first (anticipation, contact, follow-through, recovery), then add arcs and secondary motion. Keep hands/weapon clear of body and camera; check pose from gameplay view, not only modeling camera.
5. **Export/preview in batch.** If using the source animation workflow, verify rig choice first, create a pose sheet/contact sheet, inspect generated keyframes, then preview on a dummy in Studio before integrating. Keep Blender source and exported clip reproducible.
6. **Load through supported animator.** Load tracks through an `Animator` under a `Humanoid` or `AnimationController`; set `AnimationTrack.Priority` deliberately. Keep track ownership in one controller and stop/fade superseded tracks.
7. **Use markers correctly.** Use `AnimationTrack:GetMarkerReachedSignal("Impact")` for a cue. A keyframe’s name is not a marker. Marker triggers can coordinate VFX/audio or ask for a server action; only the server validates damage, hit range, target, and cooldown.
8. **Handle state/cancellation.** Stop or blend tracks on death, respawn, stun, tool unequip, cutscene skip, and character replacement. Disconnect marker connections. For complex graphs, follow the project's existing state machine/Animation Graph setup instead of adding manual track races.
9. **Tune camera/cutscene.** Keep player view predictable, provide skip/return behavior, and avoid sudden FOV/camera shake that obscures gameplay or causes discomfort. Restore camera/input state on every exit path.
10. **Playtest at full speed.** Check timing, markers, root motion, blend, latency, mobile camera, sound, and VFX. A static pose sheet cannot prove the clip works in runtime.

## Marker pattern
```luau
--!strict
local function connectImpact(track: AnimationTrack, requestHit: () -> ()): RBXScriptConnection
	return track:GetMarkerReachedSignal("Impact"):Connect(function()
		requestHit()
	end)
end
```
`requestHit` must route to server validation; do not apply Humanoid damage in this marker callback. Store the returned connection and disconnect it when the track/character is retired.

## Rig/export checklist values
For general Roblox mesh constraints, source notes state up to 20,000 triangles per mesh. Avatar setup has separate tighter rules; one source excerpt reports 10,742 triangles for its avatar input recipe, a humanoid in A/T pose facing Blender `-Z`, watertight geometry, no accessories, and included textures. These values are dated and asset-type-specific; verify the current avatar submission docs before treating them as live limits. Never apply general prop limits to an avatar body.

## Pitfalls
| Symptom | Cause | Fix |
|---|---|---|
| Impact FX and hit disagree | Marker trusted as outcome or cue timing is off | Server confirms damage; marker only cues presentation; inspect at real speed |
| Clip never plays | Wrong rig/Animator, bad permission, or missing actual asset ID | Verify rig, load result, ownership, and real returned ID in Studio |
| Character twists on import | Rest pose/joint transform mismatch | Freeze transforms and verify root/axes with a test export |
| Animation snaps during blend | Priority/track transitions conflict | Centralize track state and set explicit priority/fade timing |
| Old attack hits after respawn | Marker listener/task remains connected | Disconnect and cancel on character lifecycle change |
| Cutscene leaves camera locked | Skip/error path does not restore state | Use one cleanup/finalizer for normal, skip, death, and abort paths |
| Fine motion vanishes at gameplay distance | Detail judged close-up only | Review silhouette at actual camera scale and target device |

## Before you finish
- [ ] Rig and current state machine are known; permissions/ownership are valid.
- [ ] Poses, markers, priorities, blending, and cancellation are explicit.
- [ ] Server retains authority over damage and valuable outcomes.
- [ ] Root, axes, bone influence count, mesh budget, and importer constraints are checked.
- [ ] Full-speed runtime preview was played or reported `NOT TESTED`.

## Source files used
Adapted from `roblox-animation-production/SKILL.md`, `roblox-animations/SKILL.md`, `roblox-animation/SKILL.md`, `roblox-animation-audio-feedback/SKILL.md`, `roblox-vfx-animation/SKILL.md`, and `roblox-blender-export/SKILL.md` rig notes. Source location: `Roblox-AAA-Ultimate/skills`.

## Workflow
1. Identify rig type, target device, action purpose, required root motion, gameplay state, and whether the animation is reusable or cinematic.
2. Prepare and test a clean rig in Blender or Roblox's animation tools. Keep pivots/joints intentional and use the supported rig/export path.
3. Define animation states and legal transitions before wiring tracks: idle, locomotion, action, interruption, recovery, and death as applicable.
4. Keep gameplay timing authoritative. Animation markers may signal presentation or a request, but must not grant damage, currency, or completion by themselves.
5. Blend or stop tracks deliberately; handle character replacement, respawn, cancellation, and track cleanup. Test camera motion for comfort and control.
6. Review timing at actual game speed, camera distance, and device scale. Pair important actions with consistent sound and VFX cues.

## Cutscene handoff
Write a beat sheet with camera framing, actor pose, trigger, duration source, skip/interrupt rule, and return-to-game state. Do not lock player input without an explicit design requirement. Export only requested assets and never replace the user's existing animations without approval.
