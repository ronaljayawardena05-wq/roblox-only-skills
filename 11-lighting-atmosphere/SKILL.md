---
name: roblox-lighting-atmosphere
description: Set Roblox mood, time-of-day, atmosphere, post effects, local lights, and mobile-safe readability.
---

# Lighting and Atmosphere

## Workflow
1. Gather the map palette, target mood, time/weather states, target device, important gameplay silhouettes, and existing lighting settings.
2. Choose a lighting technology based on style and measured device cost. `Future` can cost more; `ShadowMap` is a common lower-cost starting point. Confirm the current Studio options.
3. Set sun direction and base environment first. Use `Atmosphere` for depth and aerial perspective rather than stacking opaque fog planes.
4. Add post-processing one effect at a time. Capture before/after views and remove effects that reduce contrast or hide interactive targets.
5. Add local lights only where they support navigation or a focal point. Coordinate intensity, range, shadows, and color with the whole scene.
6. Test day/night and zone transitions on target devices, including UI and character readability. Measure before selecting a more expensive technology.

## Handoff
Record each lighting state, transition trigger, key properties, and a screenshot from player eye level. Mark property values as tuning starting points, not engine guarantees. Keep state changes centralized so zones do not fight over global Lighting settings.

## When to use / when not to use
Use for base time of day, Sky, Atmosphere, weather states, indoor lighting, color grading, readability, lighting lag, or a scene that looks flat/washed out. Do not use this to build geometry (world skill), author particles (VFX skill), copy another game's exact property values, or conceal gameplay unfairly in darkness.

## Ordered lighting procedure
1. **Collect inputs.** Get 3–8 mood references if available, one “not this” reference, map size in studs, sight distance required by gameplay, outdoor/interior mix, state transition needs, weakest device, palette, visible objectives, and local-light count. If absent, write a provisional direction and mark it.
2. **Select the ceiling.** Inspect actual Studio properties and Creator Hub docs. Older projects expose `Lighting.Technology`; newer Studio may use `LightingStyle` and `PrioritizeLightingQuality`. Source comparison: Future/Realistic gives more local-light shadow features but is heavier; ShadowMap/Soft is often broader-device; Voxel/Compatibility is flatter/lighter. Verify actual platform names.
3. **Set base light before post.** Tune `ClockTime`, `GeographicLatitude`, `Brightness`, `Ambient`, `OutdoorAmbient`, `GlobalShadows`, `ShadowSoftness`, and environment diffuse/specular. Source examples use `ClockTime` 16.5 for late afternoon, 6.5 for dawn, and 0 for midnight; these are mood examples. Ensure Sky and sun agree.
4. **Add Atmosphere for depth.** Tune `Density`, `Offset`, `Color`, `Decay`, `Haze`, and `Glare` against the longest gameplay sightline. Source preset uses `Density ~0.3`, `Offset ~0.25`, and low Haze/Glare as a gentle start; this is not a prescribed final setting. Avoid making Atmosphere and classic Fog fight each other.
5. **Add post one at a time.** Put effects under Lighting and capture before/after each. Use ColorCorrection for grade, Bloom for brights, SunRays for a motivated sun, DepthOfField for cutscene/menu use, Blur for transitions. Keep Bloom threshold high enough that only true highlights bloom.
6. **Build local rigs deliberately.** Choose PointLight, SpotLight, or SurfaceLight and set Color/Brightness/Range/Angle for purpose. Source notes: Neon glows visually but does not illuminate the room; pair with a real light when world illumination is expected. Reserve shadows for hero fixtures; avoid many overlapping shadowed large-range lights.
7. **Define state ownership.** A global day/night cycle is server-synchronized; a per-player cave or menu state should tween locally so one player cannot change another’s world. Tween ClockTime/Atmosphere/Ambient/grade together; do not snap on zone entry.
8. **Check fairness and fallback.** At lowest graphics quality, verify enemies, pickups, exits, UI, and telegraphs remain readable. Avoid gameplay information only available at high graphics quality. Check HUD over the brightest sky and darkest scene.
9. **Measure worst case.** Profile the busiest interior/night state on the weakest supported device. Remove shadow casting or reduce light ranges/counts in measured cost order. Capture all intended states and record untested ones.

## Preset data pattern
```luau
--!strict
type LightingPreset = {clockTime: number, brightness: number, atmosphereDensity: number}
local PRESETS: {[string]: LightingPreset} = {
	-- Populate from the project's reviewed lighting sheet; no default numbers are assumed.
}

local function applyPreset(preset: LightingPreset)
	local Lighting = game:GetService("Lighting")
	Lighting.ClockTime = preset.clockTime
	Lighting.Brightness = preset.brightness
	local atmosphere = Lighting:FindFirstChildOfClass("Atmosphere")
	if atmosphere then atmosphere.Density = preset.atmosphereDensity end
end
```
The preset table intentionally contains no invented property values. Source mood examples include ClockTime 16.5 for late afternoon, 6.5 for dawn, 0 for midnight, and a gentle Atmosphere Density around 0.3/Offset around 0.25; they are starting points only. For per-player states, run presentation changes locally; for authoritative event timing, derive transition time from server state and keep replication purposeful.

## Symptoms, causes, fixes
| Symptom | Likely cause | Fix |
|---|---|---|
| Milky/washed frame | Bloom threshold too low, haze too high, Ambient washing shadows | Raise Bloom threshold, reduce haze, then adjust Ambient one at a time |
| Noon scene feels flat | High sun angle and little shadow shape | Test morning/late afternoon; source example 16.5 is a starting point |
| Neon sign glows but room stays dark | Neon does not light surrounding geometry | Add a motivated Point/Spot/SurfaceLight and measure it |
| Interior frame rate falls | Many overlapping large-range lights casting shadows | Remove shadows from fill lights, reduce ranges, profile again |
| Sky looks wrong for the sun | Skybox and ClockTime disagree | Align the sky appearance and sun position |
| Night hides exits on low graphics | Tuned only on a high-quality workstation | Add readable cues and retest lowest graphics/device; darkness remains fair |
| Zone entry flashes | Snap or competing global writers | Centralize ownership and tween coherent presets |

## Before you finish
- [ ] Direction, device floor, sightlines, and gameplay reads are written down.
- [ ] Technology/property names were checked in the installed Studio version.
- [ ] Base sun/sky/exposure is correct before post-processing.
- [ ] Atmosphere, Bloom, and local lights preserve gameplay fairness.
- [ ] Worst state and HUD contrast were checked on the device floor.

## Source files used
Adapted from `roblox-lighting-atmosphere/SKILL.md`, its lighting sheet/rubric and its version-sensitive property notes; cross-checked against `roblox-performance-budget/SKILL.md`. Source location: `Roblox-AAA-Ultimate/skills`.
