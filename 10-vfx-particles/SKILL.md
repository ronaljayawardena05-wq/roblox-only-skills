---
name: roblox-vfx-particles
description: Create Roblox bursts, particle systems, beams, trails, and flipbooks with device-aware fill-rate control.
---

# VFX and Particles

## Workflow
1. Specify gameplay meaning, trigger, lifetime, attachment point, camera distance, and whether the effect is cosmetic or communicates an authoritative event.
2. Choose the smallest suitable primitive: `ParticleEmitter` for sprites, `Beam` between attachments, `Trail` for motion history, or a mesh for a deliberate silhouette.
3. For a one-shot particle burst set `Rate = 0`, then call `Emit(count)`. Parent point effects to an `Attachment`; surface/volume effects need an intentional emitter parent and direction.
4. Keep gameplay outcomes server-owned. Spawn cosmetic effects locally from validated results; pool frequently repeated effects rather than creating and destroying instances on every hit.
5. For flipbooks use a square texture and a matching `FlipbookLayout` (`Grid2x2`, `Grid4x4`, or `Grid8x8`). Check `ZOffset`, `LightEmission`, and `LightInfluence` in the target scene.
6. Inspect overdraw, transparency, simultaneous particle count, and readability on a low-end device; reduce screen fill before adding more glow.

## Lifecycle
Use a template with a bounded lifetime. Clean up the clone after the configured maximum lifetime; do not mutate a shared live emitter to service one effect. Record source texture/license for every imported VFX image and verify its asset reference before release.

## When to use / when not to use
Use for hit sparks, smoke, trails, beams, highlights, spell bursts, pickup glows, weather, and flipbook animation. Use the UI skill for screen-space/UI particles and animation/audio skill for synchronized cues. Do not use an emitter to decide damage or reward, do not add particles to hide an unclear animation, and do not upload a texture until the visual and rights are settled.

## Ordered effect procedure
1. **Define the communication.** State what event occurred, who sees it, where it originates, its duration, and whether it is gameplay-critical. A visual hint is cosmetic unless the server has confirmed the underlying outcome.
2. **Inspect lighting and camera.** Capture the effect at player distance, brightest/darkest scene, low graphics quality, and from expected camera angle. Decide if it must survive streaming or be parented to a character/attachment.
3. **Choose a primitive.** `ParticleEmitter` for sprites; `Beam` for a ribbon between two attachments; `Trail` for a swept path; `Highlight` for outline/fill; a mesh for a designed silhouette. Keep effects simple enough to tune independently.
4. **Plan layers and timing.** Use a clear silhouette, a restrained palette, dark/contrast support where needed, and a brightness curve that fits the scene. Record layers with trigger, delay, lifetime, and intended read. Do not assume “more particles” means more impact.
5. **Build a reusable template.** Store client templates in a replicated VFX folder. One-shot emitters use `Rate = 0` and `Emit(count)`; continuous emitters stop via `Enabled = false` and `Clear()` before reuse. Clone templates rather than mutating a shared active emitter.
6. **Replicate events, not heavy emitter state.** Server sends a compact effect key and transform after authoritative gameplay. Client looks up a known template and spawns locally. Use `UnreliableRemoteEvent` only for disposable high-frequency hints where loss is acceptable; never use it for damage or inventory.
7. **Pool frequent effects.** Pool shells/sparks/debris where repeated creation is measurable. Cap simultaneous effects based on measured worst case and device target; return instances to a safe reset state before reuse.
8. **Control texture and flipbook.** Flipbook source notes require square sheets and `Grid2x2`, `Grid4x4`, or `Grid8x8`. Validate layout/frame sequence. Check `ZOffset`, `LightEmission`, and `LightInfluence` in the real Lighting setup.
9. **Respect special caps.** Source skill documents a client cap of 255 simultaneous `Highlight` instances; disabled Highlights still count. Pool or destroy them deliberately and verify current docs if approaching the cap.
10. **Review frames and load.** Freeze/capture at 4–6 meaningful moments when tooling allows, plus a full-speed view. Check overdraw, overlapping transparent sprites, frame timing, low graphics quality degradation, and cleanup after character removal.

## Compact client event pattern
```luau
--!strict
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local event = ReplicatedStorage.Remotes.PlayCosmeticVFX :: RemoteEvent
local templates = ReplicatedStorage:WaitForChild("VFX")

event.OnClientEvent:Connect(function(effectName: unknown, worldCFrame: unknown)
	if typeof(effectName) ~= "string" or typeof(worldCFrame) ~= "CFrame" then return end
	local template = templates:FindFirstChild(effectName)
	if not template or not template:IsA("BasePart") then return end
	local effect = template:Clone()
	effect.CFrame = worldCFrame
	effect.Parent = workspace
	local emitter = effect:FindFirstChildWhichIsA("ParticleEmitter", true)
	local emitCount = effect:GetAttribute("EmitCount")
	local cleanupAfter = effect:GetAttribute("CleanupAfter")
	if typeof(emitCount) ~= "number" or emitCount < 0 or emitCount ~= emitCount or emitCount == math.huge or emitCount % 1 ~= 0 then
		effect:Destroy()
		return
	end
	if typeof(cleanupAfter) ~= "number" or cleanupAfter < 0 or cleanupAfter ~= cleanupAfter or cleanupAfter == math.huge then
		effect:Destroy()
		return
	end
	if emitter then emitter:Emit(emitCount) end
	task.delay(cleanupAfter, function()
		if effect.Parent then effect:Destroy() end
	end)
end)
```
`EmitCount` and `CleanupAfter` must be authored per effect from its actual asset/lifetime; do not fall back to guessed numeric defaults. Validate both attributes are finite non-negative numbers before use. For a one-shot template, configure `Rate = 0`; validate names against an allowlist and avoid letting a client ask the server to broadcast arbitrary effect keys.

## Blender flipbook/texture notes
Make a square atlas whose grid matches Roblox's layout and whose cells share consistent padding to avoid edge bleeding. Keep texture resolution justified by on-screen size; source pack general texture limit notes are separate from flipbook-specific design and can change, so verify current Creator Hub limits before upload. Preview locally before uploading. Store texture source, license, and eventual actual Roblox image ID in the project registry.

## Gotchas
| Symptom | Cause | Fix |
|---|---|---|
| Particles remain after effect ends | Continuous emitter left enabled or stale clone | Disable and `Clear()` before reuse; destroy one-shot clone after its maximum lifetime |
| Mobile effect becomes a bright rectangle | Too many overlapping transparent quads | Reduce overdraw and layer count; use fewer larger readable particles |
| Disabled Highlights still hit cap | Disabled instances still count toward 255 | Destroy or pool/reuse a bounded set; do not accumulate disabled objects |
| Beam/Trail does not appear | Missing/wrong attachments or lifetime configuration | Validate attachments, widths, texture, and enabled state in actual rig |
| FX disagrees with hit | Client predicted an unconfirmed outcome | Trigger impact cue from server-confirmed result; anticipation remains separate |
| Flipbook stutters or shows wrong cells | Sheet layout and `FlipbookLayout` mismatch | Validate square dimensions/grid and preview sequence |
| Effect is invisible in scene | `LightInfluence`, `LightEmission`, `ZOffset`, or background contrast | Tune against scene lighting and camera capture, not isolated template |

## Before you finish
- [ ] Effect meaning and authoritative trigger are clear.
- [ ] Correct primitive, attachment, lifetime, and cleanup are checked.
- [ ] High-frequency effects are pooled or measured; transparent overdraw is controlled.
- [ ] Flipbook grid/lighting settings and Highlight count are checked.
- [ ] Full-speed and low-device playtest observations are reported.

## Source files used
Adapted from `roblox-vfx/SKILL.md`, `references/particle-emitter-properties.md`, `references/shapes-flipbooks-and-advanced.md`, `roblox-vfx-animation/SKILL.md`, and `references/vfx-design.md`, `vfx-craft.md`, `vfx-textures.md`, `vfx-motion.md`, `vfx-camera-world.md`. Source location: `Roblox-AAA-Ultimate/skills`.
